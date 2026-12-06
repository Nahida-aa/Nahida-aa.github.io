---
title: 01 · 全景路线图
description: 语言模型在做什么，以及从文本到模型的完整链路
tags: [ML, LLM, tutorial]
---

# 01 · 全景路线图

[← 返回总目录](./readme.md) · [下一章：前置基础 →](./01b-prerequisites.md)

## 语言模型到底在做什么

一句话：**语言模型是一个条件概率分布** $p(x_t \mid x_{<t})$，给定前面的 token，预测下一个 token。

训练时，我们给它一段文本的token序列 $x_1, x_2, \dots, x_T$，让它反复做同一件事：

```
输入:  "今天 天气 很"
输出:  词表中每个 token 的概率，例如 "好" 0.21, "热" 0.13, "糟糕" 0.02, ...
```

把这个概率分布和「真正的下一个 token」比较，得到损失；再用反向传播调整参数，让下次预测得更准。**整个训练过程就是在一张巨大的文本语料上重复这个动作几十亿次。**

这个看似简单的目标（next-token prediction）之所以能涌现出对话、推理、翻译等能力，是因为要预测下一个 token，模型被迫学会语法、事实、逻辑以及世界的结构。

## 完整链路

```mermaid
flowchart TD
    A[原始文本语料] -->|清洗/去重/过滤| B[干净语料]
    B -->|BPE 分词| C[token id 序列]
    C -->|切块 batch| D[预训练 Pretraining]
    D --> E[基座模型 Base Model]
    E -->|指令-回答数据 + SFT| F[指令模型 SFT Model]
    F -->|偏好数据 + RLHF/DPO 可选| G[对齐模型]
    G -->|解码策略| H[实际应用]
    D --> I[困惑度/下游任务评测]
    F --> I
```

每个阶段对应本教程的一章：

1. **分词**（第 3 章）：把字符串变成整数序列，建立词表。
2. **架构**（第 4 章）：Transformer/GPT，把 token 序列变成「下一个 token 的概率」。
3. **预训练**（第 5、6 章）：在大规模文本上优化交叉熵损失，得到基座模型。
4. **指令微调**（第 7 章）：用「指令 → 回答」数据让模型学会遵循人类指令。
5. **解码与评估**（第 8 章）：把概率变成文本，并衡量模型好坏。

## 三个目标层级

不要一上来就训练 Llama。按这个顺序循序渐进：

| 层级 | 参数量 | 数据 | 你能观察到什么 |
| --- | --- | --- | --- |
| L0：字符级玩具模型 | ~10 万 | 一首诗 / 几 KB | loss 稳定下降，输出出现词形 |
| L1：迷你 GPT（本教程主线） | ~100 万 | 几 MB 文本 | 学会语料风格、语法片段、名称 |
| L2：nanoGPT 规模 | 10M～124M | 几十 MB～几百 MB | 能生成连贯段落（英文莎士比亚等） |

> [!TIP]
> L1 的价值不在生成质量，而在**闭环**：你能看到 loss 从 7 降到 2，能看到 checkpoint 被加载、文本被生成。这个闭环打通后，规模化只是改配置和加数据。

## 需要的数学

不用先啃完三本教材，遇到时再查即可：

- **线性代数**：向量、矩阵乘法、张量形状。嵌入查表本质就是 `one_hot @ W`。
- **概率**：条件概率、softmax、最大似然估计。
- **微积分**：导数、链式法则。反向传播就是链式法则的工程化。
- **信息论（可选）**：交叉熵、困惑度。第 2 章会讲清楚。

## 工具栈

| 用途 | 工具 |
| --- | --- |
| 深度学习框架 | PyTorch（本教程唯一依赖） |
| 数值计算 | NumPy |
| 分词（进阶） | tiktoken / sentencepiece / transformers |
| 数据处理（进阶） | datasets、Hugging Face Hub |
| 加速 | CUDA、混合精度（bf16/fp16）、梯度检查点 |
| 分布式（进阶） | DDP / FSDP / DeepSpeed |

## 算力与显存直觉

训练显存粗略估算（AdamW + fp32）：

```
显存 ≈ 参数量 × (4 字节参数 + 4 字节梯度 + 8 字节优化器状态) + 激活
     ≈ 参数量 × 16 字节 + 激活
```

例如 1 亿参数模型：约 1.6 GB 状态 + 几百 MB 激活，8～12 GB 显卡足够。用 bf16 + 梯度检查点还能再降。

训练计算量常用近似：**$C \approx 6ND$**（$N$ 参数量，$D$ token 数）。这就是为什么数据和参数要匹配——Chinchilla 的经验法则是每个参数大约训练 20 个 token。

> [!NOTE]
> 第 9 章会展开这些估算和分布式训练。现在你只需要知道：本教程的迷你模型在 CPU 上也能跑。

## 术语速查

| 术语 | 含义 |
| --- | --- |
| token | 文本的基本单位，可能是词、子词或字节 |
| vocab / 词表 | token ↔ 整数 id 的映射 |
| embedding | 把 token id 映射成稠密向量 |
| logits | 未经归一化的「分数」，softmax 后变成概率 |
| cross entropy | 衡量预测分布与真实 token 的差距 |
| perplexity | $\exp(\text{loss})$，直观理解为「平均每步在几个候选里猜」 |
| transformer block | attention + MLP + residual + LayerNorm 的组合 |
| pretraining / SFT | 预训练 / 监督式指令微调 |

## 环境安装

```bash
mkdir lm-tiny && cd lm-tiny
pip install torch numpy
python -c "import torch; print(torch.__version__, torch.cuda.is_available())"
```

没有机器学习基础？先读 [01b · 前置基础](./01b-prerequisites.md)；已有基础则直接进入 [02 · 数学与直觉](./02-math-and-intuition.md)。
