---
title: 02 · 数学与直觉
description: 自回归概率、交叉熵、梯度下降与注意力的直觉，并用小代码验证
tags: [ML, LLM, tutorial]
---

# 02 · 数学与直觉

[← 上一章：前置基础](./01b-prerequisites.md) · [下一章：分词器 →](./03-tokenization.md)

只需要三件事：**概率**（模型输出什么）、**交叉熵**（怎么衡量对错）、**梯度下降**（怎么改进）。注意力则只是一个「可学习的加权平均」。

> [!NOTE]
> 如果你不熟悉「损失 / 梯度下降 / `loss.backward()`」，请先读 [01b · 前置基础](./01b-prerequisites.md)：它用线性回归把这三个概念讲清楚，本章会直接沿用这些词。

## 1. 语言模型 = 自回归概率分解

一段文本 $x = (x_1,\dots,x_T)$ 的联合概率可以链式分解：

$$
P(x_1,\dots,x_T) \;=\; \prod_{t=1}^{T} P(x_t \mid x_1,\dots,x_{t-1}) \;=\; \prod_{t=1}^{T} P(x_t \mid x_{<t})
$$

语言模型的任务就是用一个神经网络 $p_\theta$ 去逼近这个条件概率。训练目标（最大似然）等价于最小化负对数似然：

$$
\mathcal{L}(\theta) \;=\; -\sum_{t=1}^{T} \log p_\theta(x_t \mid x_{<t})
$$

网络直接输出的是 **logits**（任意实数向量 $z$），经过 softmax 变成概率：

$$
p_i = \frac{e^{z_i}}{\sum_j e^{z_j}}
$$

> [!NOTE]
> 为什么用 softmax？因为我们需要一个「非负、和为 1」的分布；softmax 把任意分数转成分布，且指数保证正数。

数值稳定的 softmax 必须先减最大值（防止 $e^{z}$ 溢出）：

```python
import numpy as np

def softmax(x, axis=-1):
    x = x - np.max(x, axis=axis, keepdims=True)   # 关键：平移不变
    e = np.exp(x)
    return e / e.sum(axis=axis, keepdims=True)

print(softmax(np.array([2.0, 1.0, 0.1])))
# [0.66524096 0.24472847 0.09003057]
```

## 2. 交叉熵：让「真实 token」的概率尽量大

单个 token 的损失是：

$$
\ell_t = -\log p_\theta(x_t \mid x_{<t})
$$

一句话的平均损失就是所有位置 $\ell_t$ 的平均。这正是 PyTorch 的 `F.cross_entropy(logits, target)` 做的事——它内部把 log-softmax 和负对数合并，数值上更稳定：

$$
\text{cross\_entropy}(z, y) = \log\sum_j e^{z_j} - z_y
$$

手动验证一下：

```python
import numpy as np

def cross_entropy(logits, target):
    p = softmax(logits, axis=-1)
    return -np.log(p[target])

logits = np.array([2.0, 1.0, 0.1])
print(cross_entropy(logits, 0))  # 0.4076
```

> [!TIP]
> 交叉熵不是凭空选的：它就是分类任务的**负对数似然**。从「概率视角」把 MSE 和交叉熵统一推出来的过程，见可选专题 [为什么是误差平方和](./deep-dives/01-sse-and-priors.md)。

**困惑度（perplexity, PPL）** 是损失的指数：

$$
\text{PPL} = e^{\mathcal{L}}
$$

直觉：PPL≈10 表示模型每一步大约在 10 个候选词里「犹豫」。PPL 越低越好。第 8 章会用它做评测。

## 3. 梯度下降与反向传播

梯度 $\nabla_\theta \mathcal{L}$ 指向损失增长最快的方向，所以参数沿反方向更新：

$$
\theta \leftarrow \theta - \eta \nabla_\theta \mathcal{L}
$$

反向传播就是**链式法则的工程化**：把每个局部导数沿计算图乘起来。我们不需要手推所有梯度，PyTorch 的 autograd 会做；但要知道 softmax + 交叉熵的梯度有非常简洁的形式：

$$
\frac{\partial \ell}{\partial z} = \text{softmax}(z) - \text{one\_hot}(y)
$$

用 autograd 和有限差分同时验证：

```python
import torch
import torch.nn.functional as F

def loss_fn(z):
    return F.cross_entropy(z.unsqueeze(0), torch.tensor([0]))

z = torch.tensor([2.0, 1.0, 0.1], requires_grad=True)
loss = loss_fn(z)
loss.backward()
print("autograd:", z.grad)              # [-0.3358,  0.2447,  0.0900]

def numeric_grad(f, x, eps=1e-4):
    g = torch.zeros_like(x)
    for i in range(len(x)):
        xp = x.detach().clone(); xm = x.detach().clone()
        xp[i] += eps; xm[i] -= eps
        g[i] = (f(xp) - f(xm)) / (2 * eps)
    return g

print("numeric :", numeric_grad(loss_fn, z))
# 两者应几乎一致
```

> [!TIP]
> 当你日后怀疑某段自定义梯度写错时，用有限差分做 `gradcheck` 是标准调试手段。

## 4. 线性代数直觉：embedding 就是查表

一个词表大小为 $V$、向量维度为 $d$ 的 embedding 矩阵 $W \in \mathbb{R}^{V \times d}$，取第 $i$ 个 token 的向量，数学上等于：

$$
\text{embed}(i) = \text{one\_hot}(i)\, W = W[i]
$$

```python
import torch
import torch.nn.functional as F

W = torch.randn(5, 4)             # 5 个 token，每个 4 维
idx = torch.tensor([1, 3])
emb = F.one_hot(idx, num_classes=5).float() @ W
print(emb.shape)                  # torch.Size([2, 4])
print(torch.allclose(emb, W[idx]))  # True
```

在代码里我们直接用 `W[idx]`（更快），但要知道它背后的数学身份。

## 5. 注意力的直觉：可学习的加权平均

不看 Transformer 论文，先理解一个操作：给定一个**查询向量** $q$，和一组 (key, value) 对 $(k_i, v_i)$，输出是 value 的加权平均，权重由 $q$ 与 $k_i$ 的相似度决定：

$$
\text{out} = \sum_i \underbrace{\frac{e^{q \cdot k_i / \sqrt{d}}}{\sum_j e^{q \cdot k_j / \sqrt{d}}}}_{\text{attention weight}} v_i
$$

```python
import torch

torch.manual_seed(0)
q = torch.randn(4)                 # query
K = torch.randn(6, 4)              # 6 个 key
V = torch.randn(6, 4)              # 6 个 value

scores = K @ q / (4 ** 0.5)        # 相似度 / 缩放
weights = torch.softmax(scores, dim=-1)
out = weights @ V                  # 加权平均
print(weights.shape, out.shape)    # torch.Size([6]) torch.Size([4])
```

三个关键点：

1. **缩放 $\sqrt{d}$**：点积随维度增大而变大，会把 softmax 推向 one-hot，梯度变小；除以 $\sqrt{d}$ 稳住方差。
2. **自回归掩码（causal mask）**：预测第 $t$ 个 token 时不能看到 $t$ 及其之后的位置，否则就是作弊。把未来位置的注意力分数设成 $-\infty$，softmax 后权重为 0。
3. **多头**：把 $d$ 拆成多组，每组独立做上述操作，让模型在不同子空间里关注不同关系。

第 4 章会把这些直觉变成完整代码。

## 6. 形状速查表（贯穿后续章节）

记 $B$=batch 大小，$T$=序列长度，$C$=嵌入维度，$V$=词表大小，$H$=头数：

| 张量 | 形状 | 含义 |
| --- | --- | --- |
| `idx` | $(B, T)$ | token id 输入 |
| `tok_emb` | $(B, T, C)$ | token embedding |
| `q, k, v` | $(B, H, T, C/H)$ | 拆头后的注意力张量 |
| attention 分数 | $(B, H, T, T)$ | 每个位置对每个位置的权重 |
| `logits` | $(B, T, V)$ | 每个位置的词表分数 |
| `loss` | 标量 | 对 $(B\times T)$ 个预测求平均 |

> [!WARNING]
> 90% 的 Transformer 代码 bug 是形状错误。写代码时随手 `print(x.shape)`，比盯着公式有用得多。

## 小结

- 训练目标：最大化 $\prod_t p_\theta(x_t|x_{<t})$，等价于逐 token 最小化交叉熵 $-\log p$。
- 输出 logits → softmax → 概率；数值稳定靠「减最大值 + logsumexp」。
- 反向传播自动完成；牢记 softmax+CE 的梯度是 `p - one_hot(y)`。
- 注意力 = 用相似度加权的 value 平均，加因果掩码就不能偷看未来。

下一章我们把文本变成 token id：[03 · 分词器](./03-tokenization.md)。
