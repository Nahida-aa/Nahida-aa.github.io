---
title: 05 · 训练循环
description: 数据管线、损失计算、优化器、学习率调度与 checkpoint
tags: [ML, LLM, tutorial]
---

# 05 · 训练循环

[← 上一章：Transformer 与 GPT](./04-transformer-from-scratch.md) · [下一章：跑通预训练 →](./06-pretraining-run.md)

模型已经写好了，现在让它真正学习。训练循环的所有要素：

```
取出 batch (x, y) → 前向算 loss → 反向求梯度 → 梯度裁剪 → 优化器更新 → 重复
                    ↑ 定期在验证集上评估、保存 checkpoint、调整学习率
```

## 1. 标签错位：模型在学什么

GPT 的输入和标签是**同一段 token 序列，错开一位**：

```
tokens:  [ 今, 天, 天, 气, 很, 好 ]
x    :  [ 今, 天, 天, 气, 很 ]      ← 喂给模型
y    :  [ 天, 天, 气, 很, 好 ]      ← 每个位置要预测的下一个 token
```

模型在位置 $t$ 输出的 logits 预测的就是 $y_t = x_{t+1}$。代码里 `block[:, :-1]` 和 `block[:, 1:]` 完成这个错位。

## 2. 数据管线：`data.py`

保存为 `lm-tiny/data.py`：

```python
"""从 token id 列表中随机采样训练块。"""
import torch


class DataLoader:
    def __init__(self, tokens, batch_size, block_size, seed=1337):
        self.data = torch.tensor(tokens, dtype=torch.long)
        assert len(self.data) > block_size + 1, "语料太短，请增加文本"
        self.batch_size = batch_size
        self.block_size = block_size
        self.generator = torch.Generator().manual_seed(seed)

    def next_batch(self):
        B, T = self.batch_size, self.block_size
        # 有放回地随机采样 B 个起点
        starts = torch.randint(0, len(self.data) - T - 1, (B,), generator=self.generator)
        idx = starts[:, None] + torch.arange(T + 1)[None, :]
        block = self.data[idx]                     # (B, T+1)
        return block[:, :-1], block[:, 1:]         # x, y 各 (B, T)
```

> [!NOTE]
> 这是最简版：每次随机采样起点，不保证一个 epoch 内覆盖所有数据。生产级做法是把语料切成不重叠块、打乱顺序、逐 epoch 遍历（第 9 章会提）。对本教程足够。

## 3. 学习率调度

训练 Transformer 几乎都用 **warmup + cosine decay**：

```python
import math

def get_lr(step, max_iters, warmup_iters, lr, min_lr):
    if step < warmup_iters:                       # 线性预热
        return lr * (step + 1) / warmup_iters
    if step > max_iters:
        return min_lr
    ratio = (step - warmup_iters) / (max_iters - warmup_iters)
    coeff = 0.5 * (1 + math.cos(math.pi * ratio)) # 余弦衰减
    return min_lr + coeff * (lr - min_lr)
```

为什么 warmup？训练初期参数是随机的，梯度方向噪声大，一上来就用大学习率容易把模型推到坏区域；先小后大再缓慢衰减是经验上最稳的方案。

## 4. 完整训练脚本：`train.py`

保存为 `lm-tiny/train.py`（依赖第 3、4、5 章的文件）：

```python
"""训练一个迷你 GPT：python train.py"""
import math
import time
import torch

from tokenizer import BPETokenizer
from model import GPT, GPTConfig
from data import DataLoader

# ---------------- 超参数 ----------------
text_path     = "data.txt"
vocab_size    = 1000
block_size    = 128
batch_size    = 32
max_iters     = 2000
eval_interval = 200
eval_iters    = 20
learning_rate = 3e-4
min_lr        = 3e-5
warmup_iters  = 100
weight_decay  = 0.1
grad_clip     = 1.0
grad_accum    = 4
n_layer, n_head, n_embd = 4, 4, 128
seed          = 1337

torch.manual_seed(seed)
device = "cuda" if torch.cuda.is_available() else "cpu"
print(f"device = {device}")

# ---------------- 数据 ----------------
text = open(text_path, encoding="utf-8").read()
tok = BPETokenizer().train(text, vocab_size=vocab_size)
tokens = tok.encode(text, eos=True)
split = int(0.9 * len(tokens))
train_loader = DataLoader(tokens[:split], batch_size, block_size, seed=seed)
val_loader = DataLoader(tokens[split:], batch_size, block_size, seed=seed + 1)
print(f"tokens: {len(tokens)}, vocab: {tok.vocab_size}")

# ---------------- 模型与优化器 ----------------
cfg = GPTConfig(tok.vocab_size, block_size, n_layer, n_head, n_embd)
model = GPT(cfg).to(device)
print(f"parameters: {sum(p.numel() for p in model.parameters())/1e6:.3f} M")
optimizer = model.configure_optimizer(
    weight_decay, learning_rate, (0.9, 0.95), device
)

def get_lr(step):
    if step < warmup_iters:
        return learning_rate * (step + 1) / warmup_iters
    if step > max_iters:
        return min_lr
    ratio = (step - warmup_iters) / (max_iters - warmup_iters)
    coeff = 0.5 * (1 + math.cos(math.pi * ratio))
    return min_lr + coeff * (learning_rate - min_lr)

@torch.no_grad()
def estimate_loss():
    out = {}
    model.eval()
    for name, loader in (("train", train_loader), ("val", val_loader)):
        losses = []
        for _ in range(eval_iters):
            x, y = loader.next_batch()
            _, loss = model(x.to(device), y.to(device))
            losses.append(loss.item())
        out[name] = sum(losses) / len(losses)
    model.train()
    return out

# ---------------- 训练 ----------------
model.train()
t0 = time.time()
for step in range(max_iters):
    lr = get_lr(step)
    for group in optimizer.param_groups:
        group["lr"] = lr

    if step % eval_interval == 0 or step == max_iters - 1:
        losses = estimate_loss()
        print(f"step {step:5d} | train {losses['train']:.4f} "
              f"| val {losses['val']:.4f} | lr {lr:.2e} "
              f"| {time.time()-t0:.1f}s")

    optimizer.zero_grad(set_to_none=True)
    for _ in range(grad_accum):
        x, y = train_loader.next_batch()
        _, loss = model(x.to(device), y.to(device))
        (loss / grad_accum).backward()          # 梯度累积

    torch.nn.utils.clip_grad_norm_(model.parameters(), grad_clip)
    optimizer.step()

# ---------------- 保存 ----------------
torch.save({
    "model": model.state_dict(),
    "config": vars(cfg),
    "tokenizer": tok.state_dict(),
    "step": max_iters,
}, "ckpt.pt")
print("saved ckpt.pt")
```

运行：

```bash
echo "hello world. hello world. the world is hello." > data.txt
python train.py
```

典型的输出（数值取决于语料）：

```
device = cpu
tokens: 1234, vocab: 1000
parameters: 0.933 M
step     0 | train 6.9123 | val 6.9087 | lr 3.00e-06 | 0.8s
step   200 | train 2.1045 | val 2.3102 | lr 2.97e-04 | 24.3s
step  1000 | train 1.2134 | val 1.5501 | lr 1.62e-04 | 118.7s
step  1999 | train 0.8921 | val 1.4203 | lr 3.00e-05 | 231.5s
saved ckpt.pt
```

看到 train loss 明显下降、val loss 同步下降（但略高），就说明训练闭环正确。

## 5. 各组件为什么这样设计

| 组件 | 作用 | 不做的后果 |
| --- | --- | --- |
| 梯度裁剪 `clip_grad_norm_` | 限制梯度范数 ≤ 1.0 | 偶发大 batch 让参数一步跳飞，loss 变 NaN |
| 权重衰减分组 | 只衰减矩阵权重，不衰减 bias/LayerNorm | 破坏 LN 的缩放能力，效果变差 |
| 梯度累积 | 显存不够时模拟大 batch | batch 太小，梯度噪声大、训练不稳 |
| warmup + cosine | 先稳后降 | 初期发散或后期收敛不足 |
| 定期评估 | 监控过拟合 | 不知道该什么时候停 |

> [!WARNING]
> 如果 loss 变成 `nan`：先检查学习率（CPU 上 3e-4 没问题，混合精度训练可降到 1e-4）、梯度裁剪是否生效、数据里是否有非法 token id。

## 6. 可复现性

- 固定 `torch.manual_seed`，以及 DataLoader 的 `seed`；
- 保存 checkpoint 时同时存 **模型权重 + 配置 + 分词器 merges**，三者缺一不可；
- CUDA 上可加 `torch.backends.cudnn.deterministic = True`（会变慢）。

下一章把训练好的 checkpoint 加载出来生成文本，并完成一次完整实验：[06 · 跑通预训练](./06-pretraining-run.md)。
