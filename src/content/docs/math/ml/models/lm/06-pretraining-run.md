---
title: 06 · 跑通预训练
description: 准备语料、选择配置、监控 loss，并从 checkpoint 生成文本
tags: [ML, LLM, tutorial]
---

# 06 · 跑通预训练

[← 上一章：训练循环](./05-training-loop.md) · [下一章：指令微调 →](./07-sft-and-lora.md)

这一章把前几章的零件拼起来，完成一次**完整实验**。重点不是生成质量，而是：数据 → 训练 → 保存 → 加载 → 生成 → 分析的闭环。

## 1. 准备语料

`data.txt` 可以是任何纯文本。建议先小后大：

```bash
# 选项 A：英文经典小语料（字符级数据集，我们照常用字节 BPE）
curl -L https://raw.githubusercontent.com/karpathy/char-rnn/master/data/tinyshakespeare/input.txt -o data.txt

# 选项 B：任意中文文本（小说、百科、技术文档……），保存为 UTF-8 的 data.txt
# wc -c data.txt 看大小
```

语料处理建议：

- **先清洗**：去掉 HTML 标签、乱码、大量重复空白；
- **去重**：重复文本会被模型背下来，浪费容量；
- **文档边界**：多篇文章拼接时，在每篇末尾插入 `<eos>`，让模型学会「到哪里结束」：

```python
from tokenizer import BPETokenizer

docs = ["第一篇文档内容...", "第二篇文档内容..."]
tok = BPETokenizer().train("\n".join(docs), vocab_size=1000)
tokens = []
for doc in docs:
    tokens += tok.encode(doc, eos=True)   # 每篇独立加 eos
```

> [!NOTE]
> L1 级别建议 1～20 MB 文本；数据太少时模型会快速过拟合（train loss 继续降、val loss 回升）。

## 2. 按设备选配置

修改 `train.py` 顶部的超参数：

| 场景 | `n_layer / n_head / n_embd` | `block_size / batch_size` | `max_iters` | 大致耗时 |
| --- | --- | --- | --- | --- |
| CPU 快速冒烟 | `2 / 2 / 64` | `64 / 8` | `300` | 1～3 分钟 |
| CPU 跑通闭环 | `4 / 4 / 128` | `128 / 32` | `2000` | 几分钟～十几分钟 |
| 普通 GPU (8～12GB) | `6 / 6 / 384` | `256 / 16` | `5000` | 5～15 分钟 |
| 大 GPU (24GB+) | `12 / 12 / 768` | `512 / 8` | `20000+` | 数小时 |

显存不够时优先调小 `batch_size`，再用 `grad_accum` 补回来（有效批量 = `batch_size × grad_accum`）。

## 3. 训练并读懂 loss

```bash
python train.py
```

训练会经历三个阶段：

| 阶段 | loss 范围 | 现象 |
| --- | --- | --- |
| 随机初始化 | $\approx \ln V$（如 6.9） | 输出完全随机 |
| 记 n-gram | 3～5 | 开始出现常见词、标点、重复模式 |
| 学结构 | 1～3 | 语法片段、专名、局部连贯 |
| 过拟合 | val loss 回升 | 开始背训练集，生成会复现原文 |

> [!WARNING]
> 小数据 + 大模型的 val loss **一定会回升**。这不是 bug。解决顺序：减小模型 → 增加数据 → 早停（选 val loss 最低的 checkpoint）。

建议做个实验记录表：

| run | 数据量 | 参数量 | 配置 | 最终 train/val loss | 备注 |
| --- | --- | --- | --- | --- | --- |
| 1 | 50 KB | 0.1M | 2层/64维 | 1.4 / 1.8 | 基线 |
| 2 | 2 MB | 0.9M | 4层/128维 | 1.1 / 1.5 | 更连贯 |
| 3 | 2 MB | 4M | 6层/256维 | 0.7 / 1.7 | 明显过拟合 |

## 4. 生成文本：`generate.py`

保存为 `lm-tiny/generate.py`：

```python
"""从 ckpt.pt 加载模型并采样：python generate.py"""
import torch

from tokenizer import BPETokenizer
from model import GPT, GPTConfig

ckpt = torch.load("ckpt.pt", map_location="cpu", weights_only=True)
tok = BPETokenizer.from_state_dict(ckpt["tokenizer"])
model = GPT(GPTConfig(**ckpt["config"]))
model.load_state_dict(ckpt["model"])
model.eval()

prompt = input("prompt> ")
idx = torch.tensor([tok.encode(prompt, bos=True)], dtype=torch.long)

with torch.no_grad():
    out = model.generate(idx, max_new_tokens=200, temperature=0.8, top_k=40)

print(tok.decode(out[0].tolist()))
```

运行：

```bash
echo "once upon a time" | python generate.py
```

> [!IMPORTANT]
> checkpoint 里必须同时有 `model`、`config`、`tokenizer` 三份数据。缺了 tokenizer 的 merges，模型权重再对也无法把 id 还原成文本；缺了 config，连模型都搭不起来。

参数含义（第 8 章详解）：`temperature` 越小越保守，越大越随机；`top_k=40` 表示只在概率最高的 40 个 token 里采样。

## 5. 预期输出与心理建设

小模型在几 MB 文本上训练后的典型输出：

```
once upon a time, the little world was a little girl who had been
the same and the little girl and the little girl was a good thing to
...
```

它会**重复短语、语法松散、语义混乱**——这是正常的。要清醒认识两件事：

1. **机制正确**：loss 下降 + 能生成当时的上下文相关片段，说明训练闭环完全打通。
2. **规模决定质量**： fluency 来自 token 数量与参数量的匹配（第 9 章的 Chinchilla 法则），不来自某个「秘技」。

想快速获得「看起来像样」的模型，最直接的办法是使用 `nanoGPT` 配置在更大的语料上训练（见第 9 章资源），而不是在本教程的迷你模型上调参。

## 6. 常见问题排查

| 症状 | 可能原因 | 处理 |
| --- | --- | --- |
| loss 不降，一直是 $\ln V$ | 标签没错位；学习率太小；mask 错误 | 检查 `x=block[:,:-1], y=block[:,1:]` |
| 生成全是同一个 token | 过拟合 / temperature 太低 / 模型太小 | 调大 temperature，减少 iters |
| 中文输出是乱码 | 分词器不匹配；解码用了错误 bytes | 确认 checkpoint 里的 merges；`decode` 用 `errors='replace'` 兜底 |
| `index out of range` | token id ≥ `vocab_size` | 模型 config 要用 `tok.vocab_size` |
| GPU 显存溢出 | batch/block 太大 | 减小 `batch_size`，加 `grad_accum` |

## 7. 实验闭环清单

完成后你应该能回答：

- [ ] 训练数据有多少 token？词表多大？
- [ ] 初始 loss 和最终 loss 各是多少？是否接近 $\ln V$ 起步？
- [ ] val loss 有没有回升？如果有，在哪个 step 最低？
- [ ] 同一个 prompt，不同 temperature 的输出有什么差异？
- [ ] 删除 `BOS` 再生成，行为有变化吗？

下一步：让基座模型学会「听指令」——[07 · 指令微调与 LoRA](./07-sft-and-lora.md)。
