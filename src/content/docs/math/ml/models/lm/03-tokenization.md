---
title: 03 · 分词器（BPE 从零实现）
description: 字节级 BPE 的原理与完整实现，产出可复用的 tokenizer.py
tags: [ML, LLM, tutorial]
---

# 03 · 分词器（BPE 从零实现）

[← 上一章：数学与直觉](./02-math-and-intuition.md) · [下一章：Transformer 与 GPT →](./04-transformer-from-scratch.md)

神经网络只认数字。把字符串变成整数序列的过程叫**分词（tokenization）**。这一步的质量直接决定模型能学多快。

## 为什么不是「按字符」或「按空格分词」

| 方案 | 问题 |
| --- | --- |
| 按字符 | 序列太长，英文一个词十几个字符，注意力成本 $O(T^2)$ 爆炸 |
| 按空格分词 | 词表巨大且开放，遇到新词只能 `<unk>`；中文没有空格 |
| 子词（BPE） | 折中：常见词整体保留，罕见词拆成子词，词表固定、无 `<unk>` |

**BPE（Byte-Pair Encoding，字节对编码）** 的思路非常朴素：

1. 先把文本按 UTF-8 拆成**字节**（初始词表 256 个，任何文本都能表示）；
2. 统计相邻字节对出现频率；
3. 把最高频的一对合并成一个新 token，加入词表；
4. 重复直到词表达到目标大小。

因为起点是字节，所以**任意字符都能编码**（包括 emoji 和中文），不需要 `<unk>`。

```mermaid
flowchart LR
    A["'hello' 的字节"] --> B["h e l l o"]
    B --> C["统计相邻对: 'l','l' 最高频"]
    C --> D["合并 ll → 新 token"]
    D --> E["h e ll o → 继续合并 he, llo ..."]
```

## 完整代码：`tokenizer.py`

把下面代码保存为 `lm-tiny/tokenizer.py`：

```python
"""字节级 BPE 分词器：零依赖，可直接训练与序列化。"""
from collections import Counter


class BPETokenizer:
    def __init__(self):
        self.merges = []            # 合并规则列表 [(bytes_a, bytes_b), ...]
        self._rebuild_vocab()

    # ---------- 词表 ----------
    def _rebuild_vocab(self):
        # 0~255 是原始字节；之后按 merge 顺序分配新 id
        self.vocab = {bytes([i]): i for i in range(256)}
        for a, b in self.merges:
            token = a + b
            if token not in self.vocab:
                self.vocab[token] = len(self.vocab)
        self.id_to_token = {v: k for k, v in self.vocab.items()}
        # 特殊 token 放在词表尾部
        self.pad_id = len(self.vocab)
        self.bos_id = self.pad_id + 1
        self.eos_id = self.pad_id + 2
        self.vocab_size = self.eos_id + 1

    # ---------- 训练 ----------
    def train(self, text: str, vocab_size: int = 1000, verbose: bool = False):
        assert vocab_size >= 259, "词表至少要容纳 256 字节 + 3 个特殊 token"
        data = text.encode("utf-8")
        tokens = [bytes([b]) for b in data]   # 每个字节作为一个 token
        target = vocab_size - 3               # 预留 3 个特殊 token

        while len(self.vocab) < target:
            pairs = Counter(zip(tokens, tokens[1:]))
            if not pairs:
                break
            best = max(pairs, key=pairs.get)  # 频率最高的相邻对
            a, b = best
            merged = a + b

            # 把文本中所有该相邻对合并（简单直观的 BPE 变体）
            new_tokens = []
            i = 0
            while i < len(tokens):
                if i + 1 < len(tokens) and tokens[i] == a and tokens[i + 1] == b:
                    new_tokens.append(merged)
                    i += 2
                else:
                    new_tokens.append(tokens[i])
                    i += 1
            tokens = new_tokens

            self.merges.append(best)
            if merged not in self.vocab:
                self.vocab[merged] = len(self.vocab)
            if verbose and len(self.merges) % 50 == 0:
                print(f"merges={len(self.merges):4d} vocab={len(self.vocab):4d}")

        self._rebuild_vocab()
        return self

    # ---------- 编码 / 解码 ----------
    def encode(self, text: str, bos: bool = False, eos: bool = False):
        tokens = [bytes([b]) for b in text.encode("utf-8")]
        # 按训练时学到的顺序应用合并规则
        for a, b in self.merges:
            new = []
            i = 0
            while i < len(tokens):
                if i + 1 < len(tokens) and tokens[i] == a and tokens[i + 1] == b:
                    new.append(a + b)
                    i += 2
                else:
                    new.append(tokens[i])
                    i += 1
            tokens = new
        ids = [self.vocab[t] for t in tokens]
        if bos:
            ids.insert(0, self.bos_id)
        if eos:
            ids.append(self.eos_id)
        return ids

    def decode(self, ids):
        pieces = [
            self.id_to_token[i]
            for i in ids
            if i not in (self.pad_id, self.bos_id, self.eos_id)
        ]
        return b"".join(pieces).decode("utf-8", errors="replace")

    # ---------- 与 checkpoint 一起保存 ----------
    def state_dict(self):
        return {"merges": self.merges}

    @classmethod
    def from_state_dict(cls, state):
        tok = cls()
        tok.merges = [tuple(m) for m in state["merges"]]
        tok._rebuild_vocab()
        return tok
```

## 跑一下：验证可逆性

```python
from tokenizer import BPETokenizer

text = "hello hello world! 你好世界 🌍"
tok = BPETokenizer().train(text, vocab_size=300, verbose=True)

ids = tok.encode(text, bos=True, eos=True)
print("原始字节数:", len(text.encode("utf-8")))
print("token 数  :", len(ids))
print("vocab_size:", tok.vocab_size)
print("解码一致  :", tok.decode(ids) == text)   # True

# 长文本上压缩更明显
long_text = ("the quick brown fox jumps over the lazy dog. " * 200)
tok2 = BPETokenizer().train(long_text, vocab_size=500)
print(len(long_text.encode()), "->", len(tok2.encode(long_text)))
```

你应该看到：重复文本被压缩到原始字节数的几分之一；`decode(encode(x)) == x` 恒成立（这是字节级 BPE 最重要的保证）。

## 几个关键细节

### 特殊 token 与词表大小

我们在词表尾部预留了 `<pad>` / `<bos>` / `<eos>`，所以 `train(vocab_size=1000)` 实际得到 997 个合并 token + 3 个特殊 token = 1000。模型的 embedding 层大小必须传入 **`tok.vocab_size`**，否则会索引越界。

- `<pad>`：把不同长度样本补齐到同一长度。
- `<bos>` / `<eos>`：标记序列开头/结尾；预训练时可选，生成时很有用。

### 为什么按「字节」起步

UTF-8 中一个汉字占 3 字节，一个 emoji 占 4 字节。按字节起步意味着：

- 任何文本都能编码，没有 OOV（out-of-vocabulary）问题；
- BPE 会自然学到「常用汉字/词的字节组合」，词表效率对多语料更友好；
- GPT-2 的 tiktoken、Llama 的 SentencePiece 本质上都是这个思路的工程增强版。

### 与真实分词器的差距

我们的实现是**教学版**：每次合并全文本所有出现位置，没有优先级队列优化，大语料上会很慢；也没有正则预切分、ByteLevel 映射等预处理。生产环境请直接用 `tiktoken` / `tokenizers`：

```python
# 进阶：真正的高速分词器
import tiktoken
enc = tiktoken.get_encoding("gpt2")
ids = enc.encode("hello world")
print(ids, enc.decode(ids))
```

但要理解它做了什么——你现在已经会了。

> [!WARNING]
> 分词器和模型必须成对保存。换分词器而不重新训练模型，等于换了语言，输出必然乱码。第 6 章会把 `tok.state_dict()` 和模型权重一起存进 checkpoint。

## 练习

1. 把 `vocab_size` 从 100 调到 2000，观察同一段文本的 token 数变化，画出「词表大小 vs 序列长度」曲线。
2. 给 `encode` 加上 `max_length` 截断和左/右 padding，支持批量输入。
3. 对比你的分词器和 `tiktoken` 对同一段中文的 token 数，思考差异来源。

下一章：把 token id 变成会预测下一个 token 的神经网络——[04 · Transformer 与 GPT](./04-transformer-from-scratch.md)。
