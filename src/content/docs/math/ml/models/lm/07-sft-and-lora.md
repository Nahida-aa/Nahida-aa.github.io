---
title: 07 · 指令微调与 LoRA
description: SFT 数据格式、loss mask、LoRA 原理与 DPO 概念
tags: [ML, LLM, tutorial]
---

# 07 · 指令微调与 LoRA

[← 上一章：跑通预训练](./06-pretraining-run.md) · [下一章：评估与解码 →](./08-evaluation-and-decoding.md)

预训练得到的是**基座模型（Base Model）**：它擅长续写文本，但不会「回答问题」。你问「法国的首都是哪里？」，它可能续写「？德国的首都是哪里？」——因为在文档里这更像下一句。

**指令微调（SFT, Supervised Fine-Tuning）** 就是在「指令 → 理想回答」的数据上继续训练，让模型学会助手这种行为模式。

## 1. 数据格式与 chat template

一条样本通常是 JSONL 的一行：

```json
{"prompt": "请解释什么是交叉熵。", "response": "交叉熵衡量两个概率分布的差异，在语言模型中等于每个真实 token 的负对数概率的平均值。"}
```

关键：定义一套固定的**模板**，训练和推理必须完全一致：

```
<bos>User: 请解释什么是交叉熵。
Assistant: 交叉熵衡量两个概率分布...<eos>
```

> [!WARNING]
> 模板不一致是最常见的「微调后模型不会说话」原因：训练时见的是 `User:` 前缀，推理时却只发裸问题，模型会当成续写任务。把模板写成一个函数，训练和推理共用。

## 2. Loss mask：只对回答负责

如果连 prompt 部分也算 loss，模型会浪费容量学习「怎么复述问题」。做法是把 prompt 位置的标签设为 `-100`（PyTorch 的 `cross_entropy` 默认 `ignore_index=-100`）：

```python
# 伪代码：构造一条样本
p = tok.encode(prompt, bos=True)
r = tok.encode(response, eos=True)
ids    = (p + r)[:block_size]              # 输入
labels = ([-100] * len(p) + r)[:block_size] # 标签：prompt 不参与 loss

# 因为第 t 个位置的 logits 预测第 t+1 个 token，所以再次错位：
x = ids[:-1]
y = labels[1:]
```

示意图：

```
ids:    [ U, s, e, r, :,  什, 么, ..., A, s, s, ..., eos ]
labels: [-100,-100,...,-100, -100, 什, 么, ..., eos ]
                                  ↑ 只有回答部分计算 loss
```

## 3. SFT 数据管线与训练脚本

保存为 `lm-tiny/sft.py`（依赖第 3～5 章文件）：

```python
"""在预训练 checkpoint 上做指令微调：python sft.py"""
import json
import torch
from torch import nn

from tokenizer import BPETokenizer
from model import GPT, GPTConfig

# ---------------- 超参数 ----------------
ckpt_path   = "ckpt.pt"
data_path   = "sft.jsonl"
block_size  = 128
batch_size  = 8
max_iters   = 300
lr          = 1e-5          # 微调学习率远小于预训练
warmup      = 20
device      = "cuda" if torch.cuda.is_available() else "cpu"
torch.manual_seed(1337)

def format_example(prompt, response):
    # 训练和推理必须共用这个模板
    return f"User: {prompt}\nAssistant: {response}"

# ---------------- 加载基座 ----------------
ckpt = torch.load(ckpt_path, map_location="cpu", weights_only=True)
tok = BPETokenizer.from_state_dict(ckpt["tokenizer"])
model = GPT(GPTConfig(**ckpt["config"])).to(device)
model.load_state_dict(ckpt["model"])

# ---------------- 构造数据 ----------------
examples = []
with open(data_path, encoding="utf-8") as f:
    for line in f:
        row = json.loads(line)
        full = format_example(row["prompt"], row["response"])
        head = format_example(row["prompt"], "")       # "User: ...\nAssistant: "
        p = tok.encode(head, bos=True)
        r = tok.encode(full[len(head):], eos=True)
        ids = (p + r)[:block_size]
        labels = ([-100] * len(p) + r)[:block_size]
        # 至少保留两个可学习 token；否则整条样本的 loss 为 -100 掩码，会变成 nan
        if sum(1 for t in labels if t != -100) < 2:
            continue
        pad = block_size - len(ids)
        examples.append((ids + [tok.pad_id] * pad,
                         labels + [-100] * pad))
assert examples, "没有可用的 SFT 样本"

g = torch.Generator().manual_seed(1337)
def next_batch():
    pick = torch.randint(0, len(examples), (batch_size,), generator=g)
    xs = torch.tensor([examples[i][0] for i in pick])
    ys = torch.tensor([examples[i][1] for i in pick])
    return xs[:, :-1].to(device), ys[:, 1:].to(device)

# ---------------- 微调 ----------------
optimizer = torch.optim.AdamW(model.parameters(), lr=lr, weight_decay=0.0)
model.train()
for step in range(max_iters):
    x, y = next_batch()
    _, loss = model(x, y)
    optimizer.zero_grad(set_to_none=True)
    loss.backward()
    nn.utils.clip_grad_norm_(model.parameters(), 1.0)
    if step < warmup:
        for pg in optimizer.param_groups:
            pg["lr"] = lr * (step + 1) / warmup
    optimizer.step()
    if step % 50 == 0:
        print(f"step {step:4d} loss {loss.item():.4f}")

torch.save({"model": model.state_dict(), "config": vars(model.config),
            "tokenizer": tok.state_dict()}, "sft_ckpt.pt")
```

`sft.jsonl` 示例：

```json
{"prompt": "用一句话解释梯度下降。", "response": "梯度下降是沿着损失函数梯度的反方向逐步更新参数，以最小化损失的优化方法。"}
{"prompt": "中国的首都是哪里？", "response": "中国的首都是北京。"}
```

> [!TIP]
> 数据量少时，**几十到几百条高质量样本**就能让小模型学会模板和语气；不要指望它学会新知识——知识来自预训练。SFT 教的是「怎么回答」。

> [!IMPORTANT]
> 推理时的 prompt 必须用**同一套编码方式**：先 `tok.encode(format_example(prompt, ""), bos=True)` 作为前缀，再让模型续写。如果你在推理时只发裸问题，就训练和推理不一致，效果会大幅下降。另外要确保 `block_size` 足够容纳完整回答——被截断或被全部 mask 的样本应跳过，否则 loss 会变成 `nan`。

## 4. LoRA：只训练很小的增量

全量微调要更新所有参数，成本高，还容易**灾难性遗忘**（把预训练知识冲掉）。**LoRA（Low-Rank Adaptation）** 的核心假设：微调时的参数变化 $\Delta W$ 是低秩的，可以分解成两个小矩阵：

$$
W' = W + \frac{\alpha}{r} B A,\qquad B\in\mathbb{R}^{d_{\text{out}}\times r},\; A\in\mathbb{R}^{r\times d_{\text{in}}}
$$

冻结 $W$，只训练 $A,B$。参数量从 $d_{\text{in}} d_{\text{out}}$ 降到 $r(d_{\text{in}}+d_{\text{out}})$，通常 <1%。

最小实现（帮助理解原理）：

```python
import torch
from torch import nn

class LoRALinear(nn.Module):
    def __init__(self, base: nn.Linear, r=8, alpha=16):
        super().__init__()
        self.base = base
        self.base.weight.requires_grad_(False)
        if self.base.bias is not None:
            self.base.bias.requires_grad_(False)
        self.A = nn.Parameter(torch.randn(r, base.in_features) * 0.01)
        self.B = nn.Parameter(torch.zeros(base.out_features, r))
        self.scale = alpha / r

    def forward(self, x):
        return self.base(x) + (x @ self.A.T) @ self.B.T * self.scale
```

实际项目推荐用 Hugging Face `peft`，它处理了模块替换、权重加载和适配器保存：

```python
from peft import LoraConfig, get_peft_model

lora_config = LoraConfig(
    r=16,
    lora_alpha=32,
    lora_dropout=0.05,
    target_modules=["c_attn", "c_proj", "c_fc"],  # 对应我们 model.py 的层名
)
model = get_peft_model(model, lora_config)
model.print_trainable_parameters()
# 典型输出: trainable params: 393,216 || all params: 1,326,208 || 29.6%

# 训练循环不变；保存时只存适配器
model.save_pretrained("lora_adapter")
```

推理时加载基座 + 适配器即可，不同任务可以各存一份几 MB 的 adapter，随时切换。

## 5. 更进一步：偏好对齐（RLHF / DPO）

SFT 之后模型会答题，但可能啰嗦、有害或不会拒绝。对齐阶段用**人类偏好数据**：

```
prompt: "如何制作危险物品？"
chosen:  "抱歉，我不能提供这类帮助。"
rejected: "步骤如下：..."
```

DPO 直接优化偏好概率差，无需训练奖励模型：

$$
\mathcal{L}_{\text{DPO}} = -\log \sigma\!\left(
\beta \log \frac{\pi_\theta(y_w|x)}{\pi_{\text{ref}}(y_w|x)}
-\beta \log \frac{\pi_\theta(y_l|x)}{\pi_{\text{ref}}(y_l|x)}
\right)
$$

直觉：提高被选中回答 $y_w$ 的相对概率，压低被拒绝回答 $y_l$ 的相对概率；$\pi_{\text{ref}}$ 是冻结的参考模型，防止跑偏。

> [!NOTE]
> 本教程的迷你模型不建议做 RLHF/DPO——它还没学到足够知识，偏好优化收益很小。先把 SFT 闭环跑通。

## 6. 微调常见坑

| 症状 | 原因 |
| --- | --- |
| 模型开始「复读」prompt | loss mask 写错，prompt 也参与了 loss |
| 不会按模板回答 | 训练/推理模板不一致 |
| 忘掉预训练知识 | 学习率太大或全量微调轮数太多 → 用 LoRA 或降 lr |
| 回答很短就 `<eos>` | 训练数据里回答本身很短；数据分布问题 |
| 输出乱码 | 微调时换了 tokenizer，或没加载预训练权重 |

下一章：量化「模型到底好不好」并掌握解码策略——[08 · 评估与解码](./08-evaluation-and-decoding.md)。
