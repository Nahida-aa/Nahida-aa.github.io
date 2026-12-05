---
title: 09 · 走向规模化
description: 算力与显存估算、分布式训练、架构演进、学习资源与 FAQ
tags: [ML, LLM, tutorial]
---

# 09 · 走向规模化

[← 上一章：评估与解码](./08-evaluation-and-decoding.md) · [返回总目录](./readme.md)

你现在已经掌握了完整的训练闭环。剩下的差距主要是**规模**：更多数据、更大模型、更聪明的工程。这一章给你一张地图。

## 1. 计算预算：训练要花多少算力

Transformer 训练的标准近似（前向+反向）：

$$
C \approx 6\,N\,D
$$

其中 $N$ 是参数量，$D$ 是训练 token 数。推理每个 token 约 $2N$ FLOPs。

**Chinchilla 法则**：在固定算力下，参数与数据应大约按 **1 参数 : 20 token** 配比。例如：

| 参数量 | 建议 token 数 | 计算量 $6ND$ | 单卡 H100（按 ~4×10¹⁴ FLOP/s 有效算力） |
| --- | --- | --- | --- |
| 0.1B | 2B | $1.2\times10^{18}$ | ~50 分钟 |
| 1B | 20B | $1.2\times10^{20}$ | ~3.5 天 |
| 7B | 140B | $8.4\times10^{20}$ | ~24 天 |
| 70B | 1.4T | $8.4\times10^{21}$ | ~240 天（需多卡并行） |

> [!NOTE]
> 这就是「小模型训练久一点，不如大模型配足够数据」的量化依据。本教程的迷你模型严重**数据受限**——它有 100 万参数，却只喂了几百万 token，远未达到 Chinchilla 配比。

## 2. 显存估算

AdamW + fp32 训练时，每参数需要：

```
参数 4B + 梯度 4B + 一阶动量 4B + 二阶动量 4B = 16 字节
```

再叠加激活值（与 batch、序列长度、层数成正比）：

$$
M \approx 16N + \text{激活}
$$

所以 7B 模型即使不算激活也要 112 GB——单张 80GB 卡装不下，必须优化：

| 技术 | 作用 |
| --- | --- |
| bf16 / fp16 混合精度 | 权重与激活减半，配合 fp32 主权重 |
| 梯度检查点（recompute） | 用重算换显存，激活占用可降一个量级 |
| ZeRO-1 / 2 / 3（FSDP） | 把优化器状态、梯度、参数分片到多卡 |
| 8-bit Adam / 量化 | 优化器状态压到 1～2 字节/参数 |
| LoRA / QLoRA | 只训练少量参数，冻结主干 |

```python
# PyTorch 梯度检查点（包住每个 block 即可）
from torch.utils.checkpoint import checkpoint
x = checkpoint(block, x)   # 前向不存中间激活，反向时重算
```

## 3. 分布式训练入门

| 并行方式 | 切什么 | 何时用 |
| --- | --- | --- |
| DDP | 数据切分，每卡完整模型 | 模型能放进单卡 |
| ZeRO / FSDP | 参数/梯度/优化器状态切分 | 模型放不进单卡 |
| 张量并行 (TP) | 把矩阵乘法切到多卡 | 单机多卡、超大层 |
| 流水线并行 (PP) | 按层切分 | 多机、超深模型 |
| 序列并行 | 切长序列 | 超长上下文 |

实用顺序：**DDP → 梯度累积 → FSDP/ZeRO → TP/PP**。大多数团队到 FSDP 就够了；Megatron-LM 这类框架才需要后两者。

```bash
# 单机多卡 DDP（torchrun 自动设置 RANK）
torchrun --nproc_per_node=4 train.py
```

注意：全局批量 = `batch_size × grad_accum × world_size`，学习率通常要随全局批量按比例放大（或按 sqrt 缩放）。

## 4. 模型架构的演进

我们的 GPT 是 GPT-2 风格。现代模型做了这些改进：

| 组件 | 本教程（GPT-2 风格） | 现代做法（Llama/Qwen/DeepSeek 等） |
| --- | --- | --- |
| 归一化 | Pre-LN LayerNorm | RMSNorm（去掉均值中心，更快） |
| 位置编码 | 可学习 `wpe` | RoPE（旋转位置编码，长度外推更好） |
| 激活 | GELU | SwiGLU（门控线性单元） |
| 注意力 | MHA | GQA（分组共享 K/V，省 KV cache） |
| 前馈网络 | 单条 MLP | MoE（稀疏专家，参数多但计算少） |
| 上下文 | 固定 block_size | 几十万 token（配合位置插值等） |

这些改动不难，都是「替换模块」级别；本教程学完后再读它们的代码会很顺畅。

## 5. 数据工程才是真正的护城河

规模上来后，瓶颈往往不是模型而是数据：

1. **来源混合**：网页、书籍、代码、论文、多语言，按配比采样；
2. **清洗**：去 HTML、去导航文字、语言识别、低质量过滤；
3. **去重**：MinHash / SimHash 去除近似重复，防止「背语料」；
4. **minhash 去重 + 规则过滤** 往往比调架构收益更大；
5. **packing**：把多条文档拼满 block_size，减少 padding 浪费；
6. **数据配比与课程**：先通用后专项，微调阶段混入少量预训练数据防遗忘。

## 6. 从玩具到生产的阶梯

| 阶段 | 项目 | 你会学到 |
| --- | --- | --- |
| 1 | 本教程 | 完整训练闭环与数学原理 |
| 2 | karpathy/nanoGPT | 生产级最小 GPT、真实数据集、分布式训练 |
| 3 | karpathy/llama2.c | Llama 架构与纯 C 推理 |
| 4 | Hugging Face Trainer + PEFT | 标准化微调、LoRA/QLoRA |
| 5 | DeepSpeed / FSDP |  ZeRO、混合精度、大规模训练 |
| 6 | Megatron-LM | TP/PP、超大集群训练 |

## 7. 学习资源

| 资源 | 链接 | 用途 |
| --- | --- | --- |
| Attention Is All You Need | https://arxiv.org/abs/1706.03762 | Transformer 原始论文 |
| GPT-2 论文 | https://cdn.openai.com/better-language-models/language_models_are_unsupervised_multitask_learners.pdf | 自回归 LM 的多任务视角 |
| Chinchilla | https://arxiv.org/abs/2204.02311 | 参数与数据配比 |
| Kaplan Scaling Laws | https://arxiv.org/abs/2001.08361 | 规模法则 |
| Llama | https://arxiv.org/abs/2302.13971 | 现代架构参考 |
| DPO | https://arxiv.org/abs/2305.18290 | 偏好对齐 |
| nanoGPT | https://github.com/karpathy/nanoGPT | 最佳「下一站」代码 |
| Karpathy 从零讲 GPT | https://github.com/karpathy/ng-video-lecture | 配套视频与代码 |
| Hugging Face LLM Course | https://huggingface.co/learn/llm-course | 系统化进阶 |
| tiktoken | https://github.com/openai/tiktoken | 生产级 BPE |
| FlashAttention | https://arxiv.org/abs/2205.14135 | 高效注意力 |

## 8. FAQ

| 问题 | 回答 |
| --- | --- |
| 为什么我的 loss 降不到很低？ | 检查数据规模/配比、学习率、模型容量；小语料上过拟合是常态 |
| 需要多少数据才有「涌现能力」？ | 没有神奇阈值；能力随规模平滑增长，不要期待突变 |
| CPU 能训练有用的模型吗？ | 能学完教程；要有用至少需要 GPU 和百万级 token |
| 从预训练还是微调开始？ | 领域任务优先微调开源基座；从零预训练只在有独特数据/需求时做 |
| 中文效果差怎么办？ | 用中文占比高的语料与合适的词表；token 效率很关键 |
| 生成重复怎么解决？ | 先调解码参数（top_p/repetition penalty），再查数据与过拟合 |

## 9. 结业自检

- [ ] 能说清 $C \approx 6ND$ 和 Chinchilla 配比的含义
- [ ] 能估算一个模型的显存与训练时间
- [ ] 能解释 RMSNorm / RoPE / GQA 各自解决什么问题
- [ ] 能用自己的话描述 DDP 与 FSDP 的区别
- [ ] 能独立复现本教程的完整链路并迁移到新数据集

恭喜你走完了从 0 到训练语言模型的全程。下一步最好的选择就是打开 nanoGPT，把它的代码和本教程逐行对照——你会发现每个模块都眼熟。

[← 返回总目录](./readme.md)
