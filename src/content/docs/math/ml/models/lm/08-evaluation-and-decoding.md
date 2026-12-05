---
title: 08 · 评估与解码
description: 困惑度、生成质量判断，以及 greedy/temperature/top-k/top-p 采样
tags: [ML, LLM, tutorial]
---

# 08 · 评估与解码

[← 上一章：指令微调与 LoRA](./07-sft-and-lora.md) · [下一章：走向规模化 →](./09-scaling-and-next.md)

模型训完了，怎么知道它好不好？分两层：**定量指标**（loss / 困惑度 / benchmark）和**解码策略**（把概率变成文本的方式，极大影响观感）。

## 1. 困惑度（Perplexity）

在留出（held-out）验证集上计算平均交叉熵 $\mathcal{L}$，然后：

$$
\text{PPL} = e^{\mathcal{L}}
$$

它是「模型每一步等效在几个候选 token 中随机猜」的直观度量。$V=1000$ 的随机模型 PPL≈1000；训练后若 loss 降到 1.5，则 PPL≈4.5。

`evaluate.py`：

```python
import math
import torch
from tokenizer import BPETokenizer
from model import GPT, GPTConfig
from data import DataLoader

ckpt = torch.load("ckpt.pt", map_location="cpu", weights_only=True)
tok = BPETokenizer.from_state_dict(ckpt["tokenizer"])
cfg = GPTConfig(**ckpt["config"])
model = GPT(cfg)
model.load_state_dict(ckpt["model"])
model.eval()

text = open("data.txt", encoding="utf-8").read()
tokens = tok.encode(text)
split = int(0.9 * len(tokens))
loader = DataLoader(tokens[split:], batch_size=16, block_size=cfg.block_size)

@torch.no_grad()
def evaluate(n_batches=50):
    total = 0.0
    for _ in range(n_batches):
        x, y = loader.next_batch()
        _, loss = model(x, y)
        total += loss.item()
    loss = total / n_batches
    return loss, math.exp(loss)

loss, ppl = evaluate()
print(f"val loss = {loss:.4f}, PPL = {ppl:.2f}")
```

> [!WARNING]
> PPL 只能在**同分词器、同语料分布**的验证集之间比较。换分词器后 PPL 数字不可比；训练集上算出来的 PPL 也没有意义（那是记忆程度）。

## 2. 解码策略：从概率到文本

模型每个位置给出的是整张词表的概率分布。怎么选下一个 token，决定了输出的风格：

| 策略 | 做法 | 特点 |
| --- | --- | --- |
| Greedy | 永远取 argmax | 确定、安全，但容易重复、死循环 |
| Temperature | logits 除以 $T$ 再 softmax | $T<1$ 更尖锐保守；$T>1$ 更平坦随机 |
| Top-k | 只保留概率最高的 k 个 | 截断长尾，避免怪词 |
| Top-p（nucleus） | 保留累积概率刚超过 p 的最小集合 | 候选数动态，比 top-k 更自然 |
| Repetition penalty | 降低已出现 token 的 logits | 缓解复读 |

```mermaid
flowchart LR
    L[logits] --> T["÷ temperature"]
    T --> K[top-k 过滤]
    K --> P[top-p 过滤]
    P --> S[softmax → 概率]
    S --> N[multinomial 采样]
```

### Top-p 的实现

```python
import torch

def top_p_filter(logits, p=0.9):
    """保留累积概率达到 p 的最小候选集合；支持任意 batch 维度。"""
    sorted_logits, sorted_idx = torch.sort(logits, descending=True, dim=-1)
    probs = torch.softmax(sorted_logits, dim=-1)
    cumulative = torch.cumsum(probs, dim=-1)
    remove = cumulative > p
    remove[..., 0] = False                # 至少保留概率最高的那个
    filtered_sorted = sorted_logits.masked_fill(remove, -float("inf"))
    filtered = torch.full_like(logits, -float("inf"))
    filtered.scatter_(-1, sorted_idx, filtered_sorted)
    return filtered
```

### 完整采样脚本：`sample.py`

```python
import torch
from tokenizer import BPETokenizer
from model import GPT, GPTConfig

ckpt = torch.load("ckpt.pt", map_location="cpu", weights_only=True)
tok = BPETokenizer.from_state_dict(ckpt["tokenizer"])
cfg = GPTConfig(**ckpt["config"])
model = GPT(cfg)
model.load_state_dict(ckpt["model"])
model.eval()

def top_p_filter(logits, p):
    sorted_logits, sorted_idx = torch.sort(logits, descending=True, dim=-1)
    cumulative = torch.cumsum(torch.softmax(sorted_logits, -1), -1)
    remove = cumulative > p
    remove[..., 0] = False
    filtered_sorted = sorted_logits.masked_fill(remove, -float("inf"))
    out = torch.full_like(logits, -float("inf"))
    out.scatter_(-1, sorted_idx, filtered_sorted)
    return out

@torch.no_grad()
def generate(prompt, n_tokens=150, temperature=0.8, top_k=40, top_p=0.9):
    idx = torch.tensor([tok.encode(prompt, bos=True)], dtype=torch.long)
    for _ in range(n_tokens):
        logits, _ = model(idx[:, -cfg.block_size:])
        logits = logits[:, -1, :] / temperature
        if top_k is not None:
            v, _ = torch.topk(logits, min(top_k, logits.size(-1)))
            logits = logits.masked_fill(logits < v[:, [-1]], -float("inf"))
        if top_p is not None:
            logits = top_p_filter(logits, top_p)
        probs = torch.softmax(logits, dim=-1)
        idx = torch.cat([idx, torch.multinomial(probs, 1)], dim=1)
    return tok.decode(idx[0].tolist())

if __name__ == "__main__":
    print(generate("once upon a time"))
```

参数选择经验：

- **创意写作**：`T=0.9, top_k=0（关闭）, top_p=0.9`
- **稳定问答/代码**：`T=0.2~0.5, top_k=20~40`
- **贪心基线**：`T→0`（直接 argmax），用于调试和复现

> [!TIP]
> 同一个模型「看起来变笨」常常只是解码参数不合适：greedy 会复读，温度过高会胡言乱语。先调解码，再怀疑训练。

## 3. 定性评估清单

小模型跑 benchmark 意义不大，按这几条人工检查更有价值：

- [ ] **上下文一致**：前文提到的人名/概念，后文是否还一致？
- [ ] **重复退化**：是否陷入 「the the the」或整句复读？（用 repetition penalty 或提高 top_p）
- [ ] **格式遵循**：SFT 后是否始终以 `Assistant:` 风格回答、正确结束 `<eos>`？
- [ ] **局部语法**：短语层面是否通顺？小模型通常有局部语法、无全局逻辑。
- [ ] **事实性**：把事实错误当作预期行为，不要据小模型输出下结论。

## 4. 大模型时代的评测

当模型规模上来后，常用：

| 能力 | 基准 |
| --- | --- |
| 综合知识/推理 | MMLU、ARC、HellaSwag |
| 数学 | GSM8K、MATH |
| 代码 | HumanEval、MBPP |
| 对话/指令 | MT-Bench、AlpacaEval、Chatbot Arena |
| 安全 | TrustLLM、SafetyBench |

注意**数据污染**：很多基准题目可能已进入训练语料，分数虚高。严谨做法是去污染（n-gram 过滤）并同时报告多个基准。

## 5. 解码与评估的坑

| 症状 | 原因 / 处理 |
| --- | --- |
| 输出无限重复 | temperature 太低或模型过小；提高 T、用 repetition penalty |
| 输出随机乱码 | T 太高、top_p 关闭；降 T、开 top_p |
| 生成到一半截断 | 达到 `max_new_tokens` 或 `block_size`；分段续写 |
| PPL 变好但生成变差 | 过拟合 biomarkers；以人工评估为准 |
| 评测分数虚高 | 验证集与训练集重叠；去污染 |

核心闭环到这里已经完整。最后一步：理解从本教程的迷你模型走向真正可用的模型，需要什么——[09 · 走向规模化](./09-scaling-and-next.md)。
