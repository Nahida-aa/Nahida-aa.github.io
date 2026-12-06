---
title: 专题 01 · 为什么是误差平方和：似然、噪声假设与正则项
description: 从「真实值围绕预测值按概率分布散落」推导最小二乘，再用先验推导出 L1/L2 正则
tags: [ML, deep-dive, probability]
---

# 专题 01 · 为什么是误差平方和：似然、噪声假设与正则项

[← 返回专题索引](./index.md) · [返回教程总目录](../readme.md)

> [!NOTE]
> 这篇按「概率视角」组织：真实值 = 理想线性关系 + 噪声，于是损失函数由噪声分布决定，正则项由参数先验决定。这套镜头不只适用于线性回归，神经网络、决策树、聚类也都可以用「似然 + 先验」去理解它们的设计选择。

> [!NOTE]
> 适合在读完 [01b 前置基础](../01b-prerequisites.md) 的「损失函数」一节后选读。主线只需要知道「MSE 能衡量差距」；这里回答「凭什么是平方，而不是绝对值或四次方」。

> [!NOTE]
> 配图截图来自 Artem Kirsanov 的视频 [What Textbooks Don't Tell You About Curve Fitting](https://www.youtube.com/watch?v=q7seckj1hwM)，图注标注了时间戳；文字推导与代码是本教程自己写的。

![竖直残差与「Why squares?」之问](./assets/hook-why-squares.webp)

*图 1：熟悉的最小二乘画面——竖直残差与「为什么是平方？」，指数上的 2 被高亮。视频 00:25。*

## 1. 直觉：真实值散落在预测值周围

把这一直觉写精确：

> 模型的预测 $\hat y = f_w(x)$ 是「最可能的值」；真实观测 $y$ 不会精确落在它上面，而是带着随机噪声 $\varepsilon$ 散落在附近：
>
> 为与视频统一，全文把截距并入 $w$：给 $x$ 补一个常数维度 1，写作 $f_w(x)=w^\top x$；此时 $w_0$ 就是截距（相当于 $x_0=1$ 时的权重），代码也统一只用一个向量 $w$。
> $$y = f_w(x) + \varepsilon,\qquad \varepsilon \sim \mathcal{N}(0,\sigma^2)$$

**为什么噪声是高斯？** 因为 $\varepsilon$ 汇总了无数微小、彼此独立的影响：没记录进来的变量、测量误差、市场波动、人的行为……中心极限定理告诉我们，大量独立随机变量**相加**之后，无论各自原本是什么分布，其和都趋近高斯分布（钟形曲线）。这就是「高斯」在这里的来历——它是一个关于「未知因素如何叠加」的假设，不是随便选的漂亮函数。

![许多独立噪声来源叠加趋近高斯钟形](./assets/clt-gaussian.webp)

*图 2：许多形状各异的独立噪声叠加后趋近高斯钟形（中心极限定理）。视频 03:48。*

```mermaid
flowchart LR
    A["预测 ŷ = f(x)"] --> B["噪声 ε ~ 高斯"]
    B --> C["真实值 y 落在 ŷ 附近"]
    C --> D["调整 w，让所有观测点处的概率密度最大"]
```

给定 $x$，观测到 $y$ 的概率密度是：

$$
p(y \mid x, w) = \mathcal{N}(y;\, f_w(x),\,\sigma^2)
= \frac{1}{\sqrt{2\pi\sigma^2}}
\exp\!\left(-\frac{(y-f_w(x))^2}{2\sigma^2}\right)
$$

指数里的 $(y-\hat y)^2$ 就是**误差平方**——它从「真实值离预测值有多远」自然冒出来了。

![高斯不确定性云：抽样噪声的概率即观测到数据点的概率](./assets/single-point-likelihood.webp)

*图 3：：以 $w^\top x$ 为中心的高斯「不确定性云」：观测值 $y$ 与它相差 $\varepsilon_i$；把这个噪声代入高斯密度，得到「抽样出这份噪声」的概率，也就是观测到 $(x_i,y_i)$ 的似然。视频 05:15。*

### 关键一步：单个数据点的概率就是噪声密度

给定一组候选权重 $w$，第 $i$ 个样本对应的噪声量是 $\varepsilon_i = y_i - w^\top x_i$。把这个噪声代入高斯密度，就得到「恰好抽样出这份噪声」的概率密度：

$$
p(y_i \mid x_i, w)
= \mathcal{N}(\varepsilon_i;\,0,\sigma^2)
= \frac{1}{\sqrt{2\pi}\sigma}
\exp\!\left(-\frac{(y_i-w^\top x_i)^2}{2\sigma^2}\right)
$$

这正是观测到第 $i$ 个数据点的概率（严格说是概率密度；连续变量用密度值做最大似然，不影响推导）。**这一步是整个推导的关键转折**：它把「某条直线看起来拟合得好不好」翻译成了「在这条直线下，观测到这组数据有多可能」。上图的左右两侧正是同一个量的两种写法。

### 从单点概率到整份数据：连乘与「哪个 w 更好」

上一步只处理了一个样本。数据点彼此独立时，整份数据的概率就是各点概率的**乘积**——画面上每个残差 $\varepsilon_i$ 都对应一次独立的「抽样」，像一串骰子结果：

![独立事件概率连乘：每个残差对应一次抽样](./assets/multiply-likelihood.webp)

*图 4：：每个样本的贡献 $P_w[(x_i,y_i)]$ 独立，整份数据的概率是它们的乘积。视频 05:36。*

有了这个量，比较两个候选 $w$ 就有了统一标准：让观测点落在高斯密度**较高**位置的 $w$，连乘起来的概率更大；让点落在尾部的 $w$ 则很小。于是最优权重就是使整份数据概率最大的那个：

![高 P_w[Data] 与低 P_w[Data] 的对比](./assets/high-vs-low-likelihood.webp)

*图 5：：绿色曲线让各观测点落在其密度的高处，$P_w[\text{Data}]$ 高；红色曲线把点留在尾部，$P_w[\text{Data}]$ 低。视频 05:55。*

## 2. 最大似然 → 最小二乘

把上面的直觉写成公式：整份数据的**似然**是这些单点概率的乘积。

$$
\mathcal{L}(w) = \prod_{i=1}^{n} p(y_i \mid x_i,w)
$$

![最大似然：连乘所有数据点的概率](./assets/likelihood-product.webp)

*图 6：好的 $w$ 应该让整份数据的联合概率最大；画面同时给出了下一步——对连乘取对数。视频 06:10。*

取负对数（把乘积变求和、数值更稳）：

$$
-\log\mathcal{L}(w)
= \frac{n}{2}\log(2\pi\sigma^2) + \frac{1}{2\sigma^2}\sum_{i=1}^{n}(y_i - f_w(x_i))^2
$$

![展开高斯概率后取对数，常数项被丢弃](./assets/nll-to-sse.webp)

*图 7：把高斯密度代入并取对数；$1/\sqrt{2\pi\sigma^2}$ 与 $w$ 无关，作为常数删掉，$\log e^{-a}=-a$ 留下带负号的平方误差和。视频 06:50。*

第一项与 $w$ 无关。于是：

$$
\arg\max_w \mathcal{L}(w)
= \arg\min_w \sum_{i=1}^{n}(y_i-\hat y_i)^2
$$

**最小二乘 = 高斯噪声假设下的最大似然估计（MLE）。**「让真实值落在预测值附近的概率更高」这一直觉，形式化后就是最小化平方误差和。

![最小二乘目标 = 让噪声模式最可能被抽样出来](./assets/least-squares-summary.webp)

*图 8：最小二乘目标与「抽样出这串噪声的概率最大」是同一件事：蓝色虚线是假设的 $w^\top x$，观测点 $y$ 与它的竖直距离就是噪声 $\varepsilon$。视频 16:52。*

> [!IMPORTANT]
> 严格说是「所有观测点的密度**乘积**最大」，不是「某一个点密度最高」。因为密度乘积里每一项都带 $\exp(-e_i^2/2\sigma^2)$，取负对数后就得到平方和。

代码验证：高斯负对数似然与 SSE 的梯度只差一个正的常数因子 $1/(2\sigma^2)$，所以**优化方向完全一致**。

```python
import torch

# X 的第一列全为 1，对应偏置项 w0；不再单独设 b
X = torch.tensor([[1.0, 1.0], [1.0, 2.0], [1.0, 3.0]])
y = torch.tensor([3.0, 5.0, 7.0])
w = torch.tensor([0.0, 0.5], requires_grad=True)   # w[0]=截距，w[1]=斜率

sigma2 = 1.0
sse = ((X @ w - y) ** 2).sum()
nll = 0.5 / sigma2 * sse + len(y) * 0.5 * torch.log(torch.tensor(2 * torch.pi * sigma2))

g_sse = torch.autograd.grad(sse, [w], retain_graph=True)
g_nll = torch.autograd.grad(nll, [w])
print("SSE 梯度:", g_sse[0])
print("NLL 梯度:", g_nll[0])
print("成比例:", all(torch.allclose(a, 2 * sigma2 * c) for a, c in zip(g_sse, g_nll)))
```

## 3. 换一种噪声假设，就换一种损失

损失函数不是「好用就行」，它**声明了模型对误差分布形状的假设**：

| 噪声分布 | 负对数似然对应的损失 | 特性 |
| --- | --- | --- |
| 高斯 $\mathcal{N}(0,\sigma^2)$ | $\sum e^2$（MSE / L2） | 对大误差惩罚极重，异常值影响大 |
| 拉普拉斯 $\text{Laplace}(0,s)$ | $\sum \lvert e\rvert$（MAE / L1） |  penalize 线性增长，抗异常值 |
| Student-t（重尾） | 类 Huber / 鲁棒损失 | 大误差影响有界 |
| 伯努利 / 类别分布 | **交叉熵** | Classification / 语言模型用的就是这个 |
| 泊松 | Poisson NLL | 计数数据 |

> [!WARNING]
> 高斯假设并非永远成立：如果噪声是**相关的**（如时间序列相邻点的误差互相牵连）或**乘性的**（噪声幅度随价格本身变大），就不再是简单的最小二乘。要么换一个更贴近数据的似然模型，要么用加权/鲁棒损失。

用一个带异常点的例子直观对比：MSE 会被那个离群点拽偏，MAE 基本无视它。

```python
import torch

x = torch.linspace(0, 1, 10)
X = torch.stack([torch.ones_like(x), x], dim=1)   # 常数 1 列吸收截距
y = 2 * x + 1
y[7] += 20                      # 注入一个异常点

def fit(loss_fn, steps=3000, lr=0.05):
    w = torch.tensor([0.0, 0.0], requires_grad=True)  # [截距, 斜率]
    opt = torch.optim.SGD([w], lr=lr)
    for _ in range(steps):
        loss = loss_fn(X @ w)
        opt.zero_grad(); loss.backward(); opt.step()
    return [round(v, 2) for v in w.detach().tolist()]

print("真值 [截距, 斜率]:", [1.0, 2.0])
print("MSE(高斯假设) :", fit(lambda p: ((p - y) ** 2).mean()))
print("MAE(拉普拉斯) :", fit(lambda p: (p - y).abs().mean()))
```

> [!TIP]
> 所以「该用哪个损失」取决于数据里噪声的形状：误差大致钟形就用 MSE；标注里常有离群错误就用 MAE/Huber。这不是审美问题，是建模假设问题。

## 4. 加入先验假设 → 正则项

### 先看一个硬币例子：为什么需要「先验」

抛一枚偏见未知的硬币（正面概率为 $\theta$），观测 5 次里 4 次正面。只看数据、做最大似然，会得到 $\hat\theta = 4/5 = 0.8$——这枚硬币「最可能」如此。

![只看数据时 MLE 给出 θ=0.8](./assets/coin-mle.webp)

*图 9：只看 4/5 正面这组数据，似然在 $\theta=0.8$ 处达到最大。视频 10:22。*

但经验告诉我们：大多数硬币接近公平，$\theta$ 应该在 0.5 附近，顶多略微偏一点。MLE 完全没考虑这份**先验信念**。

![先验信念集中在 0.5](./assets/coin-prior.webp)

*图 10：硬币例子的完整画面：只看数据得到 $\theta_{\text{best}}=0.8$，但先验信念集中在 0.5 附近。视频 10:30（硬币段约 09:45–10:40）。*

贝叶斯的做法是把先验也乘进来：$\theta$ 的先验集中在 0.5 附近（例如 Beta(10,10)），似然把它往 0.8 拉，两者折中后的后验均值是 $(10+4)/(10+10+5)=0.56$。

![两个解释数据同样好的模型](./assets/equal-likelihood.webp)

*图 11：若两个模型的 $P(\text{Data})$ 相同，数据本身无法区分它们——这时候先验才有发言权。视频 09:38。*

回归里同理：如果两个 $w$ 解释数据的概率一样好，可以偏好那个更符合「权重应该长什么样」常识的。这个偏好就是先验，它进入目标函数后叫**正则项**。

### 从 MAP 推导正则项

贝叶斯视角把参数也看成随机变量。这里求的不是单一的最优 $w$，而是后验分布：

$$
p(w \mid D) \propto p(D \mid w)\,p(w)
$$

取负对数：**后验目标 = 负对数似然 + 负对数先验**

$$
-\log p(w\mid D)
= \underbrace{\frac{1}{2\sigma^2}\sum_i (y_i-f_w(x_i))^2}_{\text{数据项}}
\;+\;
\underbrace{(-\log p(w))}_{\text{先验项}}
+ \text{const}
$$

![似然 × 先验：联合概率取对数后得到数据项加先验项](./assets/joint-likelihood-prior.webp)

*图 12：最大化 $P(\text{Data})\cdot P(w)$ 取对数后变成两项相加——第一项是已推导的高斯似然，第二项是权重先验。正则项由此自然出现。视频 13:20。*

### 高斯先验 → L2（岭回归 / Ridge，也叫权重衰减）

为什么假设权重服从零中心高斯？因为**随机挑一个特征，它多半与目标无关**，系数应接近 0，只有少数特征权重明显；同时系数本身也是许多未观测因素叠加的结果，再次触发中心极限定理。

![零中心高斯权重先验](./assets/gaussian-prior.webp)

*图 13：每个权重服从零中心高斯，越接近 0 越可能。视频 12:46。*

设 $w_j \sim \mathcal{N}(0,\tau^2)$：

$$
-\log p(w) = \frac{1}{2\tau^2}\sum_j w_j^2 + \text{const}
$$

乘上 $2\sigma^2$ 消去公共系数，得到经典形式：

$$
\sum_i (y_i-\hat y_i)^2 \;+\; \underbrace{\frac{\sigma^2}{\tau^2}}_{\lambda}\sum_j w_j^2
$$

- $\tau$ 越小（先验越相信权重接近 0），$\lambda$ 越大，权重被压得越小；
- $\sigma$ 越大（数据越吵），$\lambda$ 越大——因为我们更该信先验而不是 noisy 数据。

### 拉普拉斯先验 → L1（LASSO，稀疏）

如果我们相信「大多数权重**恰好为 0**，只有少数真正在起作用」，高斯先验就不合适——它在 0 附近太圆滑，只会轻推权重变小。我们需要一个在 0 处**更尖**、尾部更厚的分布：拉普拉斯分布。

![0 处更尖的拉普拉斯先验](./assets/laplace-prior.webp)

*图 14：拉普拉斯先验在 0 处尖锐、尾部更厚，偏爱大量接近 0 的权重。视频 15:25。*

这种稀疏假设在科学数据里特别自然：基因组学里上千个基因只有少数影响某个性状；神经科学里只有稀疏的一小群神经元编码某个特征。

设 $w_j \sim \text{Laplace}(0,s)$，其密度 $\propto e^{-|w_j|/s}$：

$$
-\log p(w) = \frac{1}{s}\sum_j |w_j| + \text{const}
$$

于是目标里出现 $\lambda \sum_j |w_j|$。L1 在 0 处不可导且「尖」，最优解往往把不重要权重**恰好压成 0**——这就是稀疏性。

![从拉普拉斯先验推导 L1 目标](./assets/l1-derivation.webp)

*图 15：先验项取对数后变成 $-\frac{1}{s}\sum_k |w_k|$（视频里把这个尺度参数记作 $b$），与数据项合并、去掉公共常数，得到 $\lambda=\sigma^2/s$ 的 L1 目标。视频 15:46。*

![高斯先验的稠密权重 vs 拉普拉斯先验的稀疏权重](./assets/sparse-vs-dense.webp)

*图 16：高斯先验给出稠密的小权重；拉普拉斯先验让许多权重恰好为 0。视频 14:44。*

```mermaid
flowchart LR
    A["参数先验 p(w)"] --> B["高斯: 钟形, 0 附近平滑"]
    A --> C["拉普拉斯: 尖端在 0, 尾部厚"]
    B --> D["L2: 权重整体缩小"]
    C --> E["L1: 部分权重恰好为 0"]
```

### 代码看差别

真实权重只有第一个维度非零；比较无正则、L2、L1 的结果：

```python
import torch

torch.manual_seed(0)
X = torch.randn(200, 3)
y = X @ torch.tensor([3.0, 0.0, 0.0]) + 0.01 * torch.randn(200)

def train(l1=0.0, weight_decay=0.0, steps=1500, lr=0.1):
    w = torch.nn.Parameter(torch.zeros(3))
    opt = torch.optim.SGD([w], lr=lr, weight_decay=weight_decay)
    for _ in range(steps):
        loss = ((X @ w - y) ** 2).mean()
        if l1:
            loss = loss + l1 * w.abs().sum()
        opt.zero_grad(); loss.backward(); opt.step()
    return [round(v, 3) for v in w.detach().tolist()]

print("真值     :", [3.0, 0.0, 0.0])
print("无正则   :", train())
print("L2 正则  :", train(weight_decay=1.0))
print("L1 正则  :", train(l1=0.5))
```

输出显示：无正则时权重约 `[3.0, 0, 0]`；L2 把第一个权重从 3 压到约 2（等比缩小）；L1 把无关维度压到接近 0。

> [!NOTE]
> 普通 SGD 下 L1 往往在 0 附近抖动而不是严格等于 0：因为 PyTorch 在 $w=0$ 处取次梯度为 0，数据的微小梯度会把它推离 0。想要**精确稀疏**，用近端梯度（ISTA）：每步更新后执行 `w.copy_(torch.sign(w) * torch.clamp(w.abs() - lr*l1, min=0))`，这就是 L1 的软阈值算子。

> [!NOTE]
> **点估计 vs 完整贝叶斯**：加正则求的是后验众数（MAP）。完整贝叶斯会保留 $p(w\mid D)$ 这整个分布（拉普拉斯近似、MCMC、变分推断），不确定性本身也变成可用的信息。深度学习里通常只做 MAP，因为完整后验太贵。
>
> 另外，PyTorch `AdamW` 的 `weight_decay` 是 **decoupled weight decay**（直接乘衰减因子），与经典「在损失里加 L2 项再用 Adam」并不完全等价；但动机相同：别让权重跑太远。

## 5. 同一视角看交叉熵：接回主线

第 2 章的交叉熵，用完全一样的最大似然逻辑就能推出来。分类任务的模型输出 $p_w(y\mid x)$（softmax 后的概率），似然是：

$$
\mathcal{L}(w) = \prod_i p_w(y_i \mid x_i)
$$

取负对数：

$$
-\log\mathcal{L}(w) = -\sum_i \log p_w(y_i \mid x_i)
$$

这正是**交叉熵**。语言模型里每个位置都是一次 $V$ 分类，所以：

$$
\mathcal{L}_{\text{LM}}(w) = -\sum_{t}\log p_w(x_t \mid x_{<t})
$$

也就是第 2 章那条公式。一句话总结：

| 主线里的损失 | 概率假设 | MLE 推导结果 |
| --- | --- | --- |
| MSE | 高斯噪声的回归 | 误差平方和 |
| 交叉熵 | 类别分布的下一个 token | 负对数似然 |

**损失函数 = 模型对数据生成过程的假设。** 理解这一点后，「为什么语言模型用交叉熵」和「为什么回归用平方误差」就是同一个答案。

## 6. 常见误解

| 误解 | 澄清 |
| --- | --- |
| 「高斯假设总是成立」 | 不一定；中心极限定理给出近似理由，但重尾噪声很常见，此时用 MAE/Huber |
| 「正则化是防止过拟合的魔法」 | 它是一个先验假设；过拟合只是「数据不足时先验更有价值」的表现 |
| 「L1 一定比 L2 好」 | L1 稀疏、L2 稳定；取决于对权重分布的假设：稀疏还是密集小值 |
| 「$\sigma$ 被丢掉说明它不重要」 | 固定 $\sigma$ 时确实是常数；若建模异方差，$\sigma(x)$ 本身也要学习 |
| 「MAP 就是贝叶斯」 | MAP 只给单点；贝叶斯给分布 |

## 小结

1. 预测值附近的高斯噪声密度，取负对数后自然得到**误差平方和**——最小二乘就是高斯 MLE。
2. 换噪声分布就换损失：拉普拉斯 → MAE，类别分布 → 交叉熵。
3. 参数先验进入负对数目标就是正则项：高斯先验 → L2（缩小），拉普拉斯先验 → L1（稀疏），强度由 $\lambda=\sigma^2/\tau^2$ 控制。
4. 主线里的交叉熵也是 MLE；损失函数始终在编码「我相信数据怎么生成」。
5. 这套「似然 + 先验」的镜头不限于线性回归：神经网络、决策树、聚类模型的设计选择也都能这样理解。

[← 返回专题索引](./index.md) · [返回 01b 前置基础](../01b-prerequisites.md)
