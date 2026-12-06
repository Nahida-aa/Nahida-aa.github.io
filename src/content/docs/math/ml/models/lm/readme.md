---
title: 从零训练语言模型
description: 一份从概率直觉、分词、Transformer 到预训练与指令微调的完整实战教程
tags: [ML, LLM, tutorial]
---

# 从零训练语言模型

这是一份**从 0 开始、以代码为主线**的语言模型训练教程。目标不是调包调用 API，而是让你亲手把「一堆文本」变成「一个会 next-token prediction 的模型」，并理解每一步背后的数学原理。

学完之后你将能够：

- 说清语言模型在数学上到底在拟合什么（自回归概率 + 交叉熵）；
- 自己实现字节级 BPE 分词器；
- 从 `nn.Linear` 开始写出一个可训练的 GPT（注意力 / 多头 / residual / LayerNorm）；
- 写出完整的训练循环（损失、优化器、学习率调度、梯度累积、checkpoint）；
- 完成一次迷你 GPT 的预训练与采样，并做指令微调（SFT / LoRA）；
- 知道从「玩具模型」走向「真正有用的模型」还差哪些东西。

## 适合谁

- 懂一点 Python，会写基本的 NumPy / PyTorch 代码；
- 见过矩阵乘法和导数，但不要求熟悉 Transformer 论文；
- 想真正理解大模型，而不是只会调用 `transformers` 的 `pipeline()`。

## 学习路线

| 章节 | 主题 | 你会得到的代码 |
| --- | --- | --- |
| [01 · 全景路线图](./01-overview.md) | 语言模型是什么、完整训练链路、硬件与工具 | 环境安装命令 |
| [01b · 前置基础](./01b-prerequisites.md) | **零基础友好**：用线性回归讲清损失 / 梯度下降 / 反向传播 | 线性回归训练 + 最小分类器 |
| [02 · 数学与直觉](./02-math-and-intuition.md) | 自回归概率、交叉熵、梯度下降、注意力直觉 | 手写 softmax / 交叉熵 / 梯度检查 |
| [03 · 分词器](./03-tokenization.md) | 字节级 BPE 原理与实现 | `tokenizer.py` |
| [04 · Transformer 与 GPT](./04-transformer-from-scratch.md) | 注意力 → 多头 → Block → GPT | `model.py` |
| [05 · 训练循环](./05-training-loop.md) | 数据管线、损失、优化器、调度、checkpoint | `data.py` + `train.py` |
| [06 · 跑通预训练](./06-pretraining-run.md) | 端到端训练一个迷你 GPT | `generate.py` + 训练配置 |
| [07 · 指令微调](./07-sft-and-lora.md) | SFT、loss mask、LoRA、DPO 概念 | SFT 训练脚本 + LoRA 代码 |
| [08 · 评估与解码](./08-evaluation-and-decoding.md) | 困惑度、greedy/temperature/top-k/top-p | 采样与评测代码 |
| [09 · 走向规模化](./09-scaling-and-next.md) | 算力估算、分布式训练、架构演进、资源 | 练习清单与 FAQ |

```mermaid
flowchart LR
    A[文本语料] --> B[分词 BPE]
    B --> C[token id 序列]
    C --> D[GPT 预训练]
    D --> E[基座模型 Base]
    E --> F[指令微调 SFT/LoRA]
    F --> G[对话/助手模型]
    G --> H[解码与评估]
```

## 约定与准备

教程里的代码按文件组织，每章的「完整代码」块可以直接保存为对应文件。最终目录长这样：

```
lm-tiny/
├── data.txt          # 你的训练语料（任意纯文本）
├── tokenizer.py      # 第 3 章
├── model.py          # 第 4 章
├── data.py           # 第 5 章
├── train.py          # 第 5 章
├── generate.py       # 第 6 / 8 章
├── ckpt.pt           # 训练产物
└── sft.py            # 第 7 章
```

环境（Python 3.10+）：

```bash
pip install torch numpy
# 可选：更快的分词器与数据处理（学完本教程后再用也无妨）
pip install tiktoken datasets transformers
```

检查 GPU 是否可用：

```python
import torch
print(torch.__version__, torch.cuda.is_available())
```

> [!NOTE]
> 没有 GPU 也能学完整个流程，只是把参数调小（`n_layer=2, n_embd=64, max_iters=500`），几分钟内就能看到 loss 下降。

> [!WARNING]
> 用小数据训练出来的模型**输出会是乱码或机械重复**，这是正常的。本教程的目标是让你掌握训练机制与工程闭环； fluency 来自数据规模和算力，不来自某个神秘技巧。

## 深入专题（可选）

主线追求「一条线跑通闭环」。想深挖某个「为什么」时，可以去 [深入专题](./deep-dives/index.md) 自选阅读。第一篇讲透「为什么最小二乘用误差平方和，以及先验假设如何变成 L1/L2 正则项」。

## 怎么读

1. 没有机器学习基础就先读 [01b · 前置基础](./01b-prerequisites.md)，再读第 1、2 章建立心智模型，不要急着抄代码。
2. 第 3～6 章必须动手：每个文件都自己敲一遍，跑通 shapes 和 loss 下降。
3. 第 7～9 章按需选读：想做微调读第 7 章，想理解大模型工程读第 9 章。

接下来：[01 · 全景路线图](./01-overview.md)。
