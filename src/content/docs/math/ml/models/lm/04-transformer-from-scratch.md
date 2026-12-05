---
title: 04 · Transformer 与 GPT（从零实现）
description: 从缩放点积注意力到多头、Block 与完整 GPT，产出可训练的 model.py
tags: [ML, LLM, tutorial]
---

# 04 · Transformer 与 GPT（从零实现）

[← 上一章：分词器](./03-tokenization.md) · [下一章：训练循环 →](./05-training-loop.md)

现在把第 2 章的注意力直觉写成真正的神经网络。我们实现的是 GPT（Decoder-only Transformer）：输入 token 序列，输出每个位置的「下一个 token 概率」。

## 1. 缩放点积注意力

$$
\text{Attention}(Q,K,V) = \text{softmax}\!\left(\frac{QK^\top}{\sqrt{d_k}} + M\right) V
$$

其中 $M$ 是因果掩码：上三角为 $-\infty$，保证第 $t$ 个位置只能看到 $1\dots t$。

```mermaid
flowchart LR
    X["输入 x (B,T,C)"] --> QKV["一个 Linear 同时算出 Q,K,V"]
    QKV --> SCORE["QKᵀ / √d + 因果掩码"]
    SCORE --> SOFT["softmax → 注意力权重 (B,H,T,T)"]
    SOFT --> OUT["权重 @ V → (B,H,T,d)"]
    OUT --> PROJ["拼回头 + 输出投影"]
```

关键实现技巧：

- 用一个 `nn.Linear(C, 3C)` 一次算出 Q/K/V（更快）；
- 用 PyTorch 内置的 `F.scaled_dot_product_attention(..., is_causal=True)`，它包含 FlashAttention 优化，且自动处理 $-\infty$ 掩码；
- 算完把多个头 `transpose + contiguous().view()` 拼回 $(B,T,C)$。

## 2. 多头注意力 + Block

$$
\begin{aligned}
\text{MHA}(x) &= \text{Concat}(\text{head}_1,\dots,\text{head}_H) W_O \\
\text{head}_i &= \text{Attention}(xW_Q^i, xW_K^i, xW_V^i)
\end{aligned}
$$

我们采用 **Pre-LN** 结构（GPT-2/GPT-3 风格），残差连接让深层网络可训练：

$$
x \leftarrow x + \text{MHA}(\text{LN}(x)), \qquad
x \leftarrow x + \text{MLP}(\text{LN}(x))
$$

MLP 就是 `Linear(C → 4C) → GELU → Linear(4C → C)`。

## 3. 完整代码：`model.py`

保存为 `lm-tiny/model.py`：

```python
"""从零实现的 GPT（Decoder-only Transformer）。"""
import math
import torch
import torch.nn as nn
from torch.nn import functional as F


class GPTConfig:
    def __init__(self, vocab_size=1000, block_size=128, n_layer=4,
                 n_head=4, n_embd=128, dropout=0.1):
        self.vocab_size = vocab_size
        self.block_size = block_size
        self.n_layer = n_layer
        self.n_head = n_head
        self.n_embd = n_embd
        self.dropout = dropout


class CausalSelfAttention(nn.Module):
    def __init__(self, config):
        super().__init__()
        assert config.n_embd % config.n_head == 0, "n_embd 必须能被 n_head 整除"
        self.n_head = config.n_head
        self.head_size = config.n_embd // config.n_head
        self.dropout_p = config.dropout
        # 一次线性变换同时产出 Q、K、V
        self.c_attn = nn.Linear(config.n_embd, 3 * config.n_embd, bias=False)
        self.c_proj = nn.Linear(config.n_embd, config.n_embd, bias=False)
        self.resid_dropout = nn.Dropout(config.dropout)

    def forward(self, x):
        B, T, C = x.shape
        qkv = self.c_attn(x)                       # (B, T, 3C)
        q, k, v = qkv.split(C, dim=2)              # 各 (B, T, C)

        # 拆成多头: (B, T, C) -> (B, H, T, C/H)
        q = q.view(B, T, self.n_head, self.head_size).transpose(1, 2)
        k = k.view(B, T, self.n_head, self.head_size).transpose(1, 2)
        v = v.view(B, T, self.n_head, self.head_size).transpose(1, 2)

        y = F.scaled_dot_product_attention(
            q, k, v,
            dropout_p=self.dropout_p if self.training else 0.0,
            is_causal=True,                        # 自动加上三角因果掩码
        )                                          # (B, H, T, C/H)

        # 拼回头: (B, H, T, d) -> (B, T, C)
        y = y.transpose(1, 2).contiguous().view(B, T, C)
        return self.resid_dropout(self.c_proj(y))


class MLP(nn.Module):
    def __init__(self, config):
        super().__init__()
        self.c_fc = nn.Linear(config.n_embd, 4 * config.n_embd)
        self.gelu = nn.GELU(approximate="tanh")
        self.c_proj = nn.Linear(4 * config.n_embd, config.n_embd)
        self.dropout = nn.Dropout(config.dropout)

    def forward(self, x):
        return self.dropout(self.c_proj(self.gelu(self.c_fc(x))))


class Block(nn.Module):
    def __init__(self, config):
        super().__init__()
        self.ln_1 = nn.LayerNorm(config.n_embd)
        self.attn = CausalSelfAttention(config)
        self.ln_2 = nn.LayerNorm(config.n_embd)
        self.mlp = MLP(config)

    def forward(self, x):
        x = x + self.attn(self.ln_1(x))            # 残差 1
        x = x + self.mlp(self.ln_2(x))             # 残差 2
        return x


class GPT(nn.Module):
    def __init__(self, config):
        super().__init__()
        self.config = config
        self.transformer = nn.ModuleDict(dict(
            wte=nn.Embedding(config.vocab_size, config.n_embd),
            wpe=nn.Embedding(config.block_size, config.n_embd),
            drop=nn.Dropout(config.dropout),
            h=nn.ModuleList([Block(config) for _ in range(config.n_layer)]),
            ln_f=nn.LayerNorm(config.n_embd),
        ))
        self.lm_head = nn.Linear(config.n_embd, config.vocab_size, bias=False)
        # 权重共享：输入 embedding 与输出投影是同一个矩阵
        self.lm_head.weight = self.transformer.wte.weight

        self.apply(self._init_weights)
        # 残差路径上的投影按 1/√(2L) 缩放初始化，深层训练更稳
        for name, p in self.named_parameters():
            if name.endswith("c_proj.weight"):
                nn.init.normal_(p, mean=0.0, std=0.02 / math.sqrt(2 * config.n_layer))

    @staticmethod
    def _init_weights(module):
        if isinstance(module, nn.Linear):
            nn.init.normal_(module.weight, mean=0.0, std=0.02)
            if module.bias is not None:
                nn.init.zeros_(module.bias)
        elif isinstance(module, nn.Embedding):
            nn.init.normal_(module.weight, mean=0.0, std=0.02)

    def forward(self, idx, targets=None):
        B, T = idx.shape
        assert T <= self.config.block_size, \
            f"序列长 {T} 超过 block_size {self.config.block_size}"

        pos = torch.arange(T, device=idx.device)
        x = self.transformer.wte(idx)              # (B,T,C)
        x = x + self.transformer.wpe(pos)          # 加可学习位置编码
        x = self.transformer.drop(x)
        for block in self.transformer.h:
            x = block(x)
        x = self.transformer.ln_f(x)
        logits = self.lm_head(x)                   # (B,T,V)

        loss = None
        if targets is not None:
            loss = F.cross_entropy(
                logits.reshape(-1, logits.size(-1)), targets.reshape(-1)
            )
        return logits, loss

    @torch.no_grad()
    def generate(self, idx, max_new_tokens, temperature=1.0, top_k=None):
        """自回归采样。idx: (B, T0) -> (B, T0+max_new_tokens)"""
        for _ in range(max_new_tokens):
            idx_cond = idx[:, -self.config.block_size:]
            logits, _ = self(idx_cond)
            logits = logits[:, -1, :] / temperature   # 只看最后一个位置
            if top_k is not None:
                v, _ = torch.topk(logits, min(top_k, logits.size(-1)))
                logits[logits < v[:, [-1]]] = -float("inf")
            probs = F.softmax(logits, dim=-1)
            next_id = torch.multinomial(probs, num_samples=1)
            idx = torch.cat((idx, next_id), dim=1)
        return idx

    def configure_optimizer(self, weight_decay, learning_rate, betas, device_type):
        """只给矩阵参数权重衰减；bias/LayerNorm 不衰减。"""
        decay, no_decay = [], []
        for name, p in self.named_parameters():
            (decay if p.ndim >= 2 else no_decay).append(p)
        groups = [
            {"params": decay, "weight_decay": weight_decay},
            {"params": no_decay, "weight_decay": 0.0},
        ]
        kwargs = dict(lr=learning_rate, betas=betas)
        if device_type == "cuda":
            kwargs["fused"] = True
        return torch.optim.AdamW(groups, **kwargs)
```

## 4. 自检：跑通 shapes

```python
import torch
from model import GPT, GPTConfig

torch.manual_seed(1337)
cfg = GPTConfig(vocab_size=1000, block_size=128, n_layer=4, n_head=4, n_embd=128)
model = GPT(cfg)

n = sum(p.numel() for p in model.parameters())
print(f"参数量: {n/1e6:.3f} M")

idx = torch.randint(0, cfg.vocab_size, (2, 16))
logits, loss = model(idx, idx)
print(logits.shape, loss.item())   # torch.Size([2, 16, 1000]) 标量

out = model.generate(idx[:, :1], max_new_tokens=20, temperature=0.8, top_k=40)
print(out.shape)                   # torch.Size([2, 21])
```

参数量可以用公式快速估算（$d$=嵌入维度，$L$=层数，$V$=词表，$T$=最大长度）：

$$
N \approx (V + T)d + L\,(12d^2 + 4d)
$$

代入 $V=1000,T=128,d=128,L=4$ 得约 93 万参数，与代码打印值一致。

> [!TIP]
> **权重共享（weight tying）** 让 `lm_head.weight` 和 `wte.weight` 是同一个矩阵：语义相近的 token 在 embedding 空间里也接近，既省参数又提升效果。GPT-2、Llama 都用这个技巧。

> [!WARNING]
> 位置编码 `wpe` 的大小固定为 `block_size`。推理时超过这个长度会报错——第 8 章会讲截断和 RoPE 的扩展方案。

## 5. 本层容易踩的坑

| 症状 | 原因 |
| --- | --- |
| `shape mismatch` | `view/transpose` 后忘了 `.contiguous()` |
| loss 一直是 `ln(vocab)` 附近不降 | 忘了因果掩码，或数据/标签没错位 |
| 显存爆、速度慢 | `block_size` 或 batch 太大；注意力是 $O(T^2)$ |
| 初始化后 loss 爆炸 | 残差投影没做 $1/\sqrt{2L}$ 缩放 |

下一章给这个模型接上数据、优化器和训练循环：[05 · 训练循环](./05-training-loop.md)。
