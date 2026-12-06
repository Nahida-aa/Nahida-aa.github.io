---
title: 01b · 前置基础（从线性回归理解「训练」）
description: 不懂线性回归也能看懂：用房价预测讲清损失、梯度下降、反向传播，再过渡到分类与语言模型
tags: [ML, tutorial, prerequisite]
---

# 01b · 前置基础（从线性回归理解「训练」）

[← 上一章：全景路线图](./01-overview.md) · [下一章：数学与直觉 →](./02-math-and-intuition.md)

> [!NOTE]
> 这一章是给「没有机器学习基础」的读者准备的桥梁。如果你已经熟悉 `MSE`、`梯度下降`、`backward()`，可以直接跳到第 7 节看它怎么映射到语言模型。

「训练模型」听起来神秘，但它的最小版本只需要三个概念：**模型是什么、差距怎么衡量、参数怎么改**。线性回归是讲清这三件事最简单的例子。

## 1. 一个具体例子：面积预测房价

假设我们知道三套房子的面积和价格：

| 面积 $x$ | 价格 $y$ |
| --- | --- |
| 1 | 3 |
| 2 | 5 |
| 3 | 7 |

一眼看出规律是 $y = 2x + 1$。但**模型不知道**，它只能猜一个公式：

$$
\hat{y} = w x + b
$$

$w$（斜率）和 $b$（截距）是**参数**，训练就是找到合适的 $w, b$。

```mermaid
flowchart LR
    A["输入 x=面积"] --> B["模型 ŷ = wx + b"]
    B --> C["预测值 ŷ"]
    C --> D["和真实价格 y 比较 → 损失 L"]
    D -->|"调整 w, b"| B
```

## 2. 第 1 件事：损失——「猜得有多差」

最直观的衡量方式：预测值和真实值差的平方，再取平均（**均方误差 MSE**）：

$$
L = \frac{1}{n}\sum_{i=1}^{n}(\hat y_i - y_i)^2
$$

- 平方让误差恒为正，差得越远惩罚越大；
- 取平均让损失不随样本数变化。

如果 $w=0, b=0$，三个预测都是 0，损失 $=\frac{9+25+49}{3}=27.7$（很差）。
如果 $w=2, b=1$，损失 $=0$（完美）。

**所以「训练」就是：找一个让损失最小的 $w, b$。**

> [!TIP]
> 为什么偏偏用**平方**？因为在「真实值 = 预测值 + 高斯噪声」的假设下，最大似然估计恰好等价于最小化平方误差和；换成拉普拉斯噪声就会得到绝对误差。详见可选专题 [为什么是误差平方和](./deep-dives/01-sse-and-priors.md)。

## 3. 第 2 件事：梯度下降——「往哪边改参数」

把损失 $L$ 看成 $w, b$ 的函数：它像一个碗，碗底是最优解。我们站在碗壁上，怎么找到碗底？

**梯度** $\frac{\partial L}{\partial w}$ 告诉我们「$w$ 增大时损失是升还是降、升多快」：

- 梯度为正 → 增大 $w$ 会让损失变大 → 应该**减小** $w$；
- 梯度为负 → 增大 $w$ 会让损失变小 → 应该**增大** $w$。

所以更新规则是：

$$
w \leftarrow w - \eta \frac{\partial L}{\partial w},\qquad
b \leftarrow b - \eta \frac{\partial L}{\partial b}
$$

$\eta$ 叫**学习率**：步子迈多大。太大跳过碗底来回震荡，太小走得慢。

### 梯度怎么算：链式法则

预测值 $\hat y = wx+b$，损失 $L=(\hat y - y)^2$。把 $L$ 对 $w$ 的导数拆成两步：

$$
\underbrace{\frac{\partial L}{\partial w}}_{\text{总变化}}
=
\underbrace{\frac{\partial L}{\partial \hat y}}_{2(\hat y-y)}
\cdot
\underbrace{\frac{\partial \hat y}{\partial w}}_{x}
=
2(\hat y - y)\,x
$$

同理 $\frac{\partial L}{\partial b} = 2(\hat y-y)$。

**手算一步**：取 $x=1, y=3$，初始 $w=0, b=0$。

$$
\hat y = 0,\quad \frac{\partial L}{\partial w} = 2(0-3)\times 1 = -6
$$

取 $\eta = 0.05$：

$$
w \leftarrow 0 - 0.05\times(-6) = 0.3
$$

$w$ 从 0 变成正的，方向正确（真实答案是 2）。重复几百次就收敛到 $w=2, b=1$。

> [!TIP]
> **反向传播**不是什么新算法，它就是「从损失出发，用链式法则把梯度一层层往前传」的自动化工程。上面的两步拆分就是最小版本的反向传播。

## 4. 第 3 件事：让 PyTorch 自动算梯度

不需要手推导数。`requires_grad=True` 让 PyTorch 记录计算图，`loss.backward()` 自动算出所有参数的梯度：

```python
import torch

x = torch.tensor([1.0, 2.0, 3.0])
y = torch.tensor([3.0, 5.0, 7.0])

w = torch.tensor(0.0, requires_grad=True)
b = torch.tensor(0.0, requires_grad=True)
lr = 0.1

for step in range(200):
    yhat = w * x + b                     # 1. 前向：预测
    loss = ((yhat - y) ** 2).mean()      # 2. 算损失
    loss.backward()                      # 3. 反向：自动算 w.grad / b.grad
    with torch.no_grad():                # 4. 更新参数（不记录到计算图）
        w -= lr * w.grad
        b -= lr * b.grad
        w.grad.zero_()                   # 5. 清空梯度，否则会累加
        b.grad.zero_()
    if step % 40 == 0:
        print(f"step {step:3d} loss {loss.item():.4f} w {w.item():.3f} b {b.item():.3f}")

print(f"最终: w={w.item():.3f}, b={b.item():.3f}, "
      f"预测 x=4 -> {float(w.detach()*4+b.detach()):.3f}")
```

输出大致是（代码里用了更大的学习率 0.1，所以收敛更快）：

```
step   0 loss 27.6667 w 2.267 b 1.000
step  40 loss  0.0002 w 2.016 b 0.963
step  80 loss  0.0000 w 2.006 b 0.986
...
最终: w=2.000, b=0.999, 预测 x=4 -> 9.001
```

记住这 5 个步骤——**第 5 章的训练循环只是它的放大版**：

```
前向 → 损失 → backward → 更新参数 → 清空梯度
```

> [!WARNING]
> 最容易忘的是第 5 步 `zero_()`。PyTorch 的梯度是**累加**的（这是为了支持梯度累积，见第 5 章），不清零会让第二次更新的梯度变成两次之和。

## 5. 批量与矩阵：一次处理多个样本

上面的循环把 $x$ 写成了一个张量，其实已经用了向量化。标准写法是用 `nn.Linear`：

```python
import torch
from torch import nn

X = torch.tensor([[1.0], [2.0], [3.0]])
y = torch.tensor([[3.0], [5.0], [7.0]])

model = nn.Linear(1, 1)                       # 内部就是 w 和 b
optimizer = torch.optim.SGD(model.parameters(), lr=0.1)

for step in range(200):
    pred = model(X)                           # 前向
    loss = ((pred - y) ** 2).mean()
    optimizer.zero_grad()                     # 清空梯度
    loss.backward()                           # 反向
    optimizer.step()                          # 更新

print(f"w={model.weight.item():.3f}, b={model.bias.item():.3f}")
```

看到熟悉的结构了吗？`zero_grad → backward → step` 正是第 5、7 章训练脚本里的三行。

## 6. 从「回归」到「分类」：交叉熵从哪来

线性回归输出一个**任意实数**（价格）。但预测下一个词是**分类问题**：输出词表里每个词的**概率**。两处要改：

| | 回归 | 分类 |
| --- | --- | --- |
| 输出 | 一个数 $\hat y$ | $K$ 个分数（logits） |
| 转成概率 | 不需要 | softmax |
| 损失 | MSE | 交叉熵 |

神经网络就是把很多层「线性变换 + 非线性激活」叠起来：

$$
\text{输入} \;\to\; W_1 x + b_1 \;\to\; \text{激活} \;\to\; W_2 h + b_2 \;\to\; \cdots \;\to\; \text{输出}
$$

一个最小的分类器（顺便复习交叉熵）：

```python
import torch
from torch import nn
from torch.nn import functional as F

X = torch.tensor([[0., 0.], [0., 1.], [1., 0.], [1., 1.]])
y = torch.tensor([0, 1, 1, 0])                 # 异或：相同为 0，不同为 1

model = nn.Sequential(nn.Linear(2, 8), nn.ReLU(), nn.Linear(8, 3))
optimizer = torch.optim.Adam(model.parameters(), lr=0.05)

for step in range(300):
    logits = model(X)                          # 还没归一化的分数
    loss = F.cross_entropy(logits, y)          # 内部 = log-softmax + 负对数
    optimizer.zero_grad()
    loss.backward()
    optimizer.step()

print("预测:", torch.softmax(model(X), -1).argmax(-1).tolist())
print("真实:", y.tolist())
```

> [!NOTE]
> `F.cross_entropy(logits, y)` 替你做了 softmax 和 $-\log p_{\text{真实类别}}$。它数值上比「先 softmax 再手动取对数」更稳定。第 2 章会拆开讲它的公式。

## 7. 映射到语言模型

现在把三件事对上号：

| | 线性回归 | 分类 | 语言模型 |
| --- | --- | --- | --- |
| 输入 | 面积 $x$ | 特征向量 | 前文的 token id 序列 |
| 模型 | $wx+b$ | 几层 Linear | embedding + 注意力 + MLP |
| 输出 | 一个数 | $K$ 个概率 | 词表 $V$ 个概率（每位置一份） |
| 损失 | MSE | 交叉熵 | 每个位置的交叉熵取平均 |
| 训练 | 梯度下降 | 梯度下降 | 梯度下降（完全一样） |

**语言模型就是一个超大规模的分类器**：在每个位置，让模型从 $V$ 个候选词里挑出真正的下一个词；损失是「猜错程度的平均」；训练依然只是：

```
前向 → 交叉熵 → backward → optimizer.step()
```

第 4 章写模型、第 5 章写训练循环，本质上就是把上面那个 10 行的线性回归例子换成 GPT 和数据管线。

## 8. 常见疑问

| 疑问 | 回答 |
| --- | --- |
| 线性代数为啥够用？ | 一层 Linear 就是矩阵乘法 $Wx+b$；张量只是多维数组 |
| 梯度下降会不会卡在局部最优？ | 理论上会，但高维神经网络里更常见的是鞍点；实践中它工作得很好 |
| 学习率怎么选？ | 从小往大试；loss 震荡就调小，下降太慢就调大 |
| 为什么不直接解方程求最优？ | 线性回归可以，但几层非线性网络没有闭式解，只能迭代 |
| 需要先把数学学完吗？ | 不需要。先跑通代码，遇到公式再回来查，是本教程推荐的顺序 |

## 小结

1. **模型** = 带参数的公式；**损失** = 衡量预测和真实的差距；**训练** = 用梯度下降把损失降下来。
2. 反向传播 = 链式法则自动算梯度；训练循环 = 前向 → 损失 → backward → step（→ 清零）。
3. 语言模型 = 在每个位置做一次 $V$ 分类，损失用交叉熵；其他都是规模问题。

准备好了就进入 [02 · 数学与直觉](./02-math-and-intuition.md)，把这里的直觉写成公式。
