---
title: Merkle 树与包含证明：怎样只用三个摘要验证一条记录
date: 2026-12-08
status: new
tags:
  - 密码学
  - 数据完整性
---

# Merkle 树与包含证明：怎样只用三个摘要验证一条记录

假设一个透明日志已经登记了八条记录，你想核对其中第六条。管理员给你记录本身和三个摘要，你手里还有一份事先通过可信渠道取得的日志根。三个摘要到底各代表什么？验证时为什么可以只看这一条记录？

## 摘要

本文用八条虚构日志，从叶子到根构建一棵二叉 Merkle 树，再生成和验证一条包含证明。节点的计算采用 [RFC 9162 第 2.1 节](https://www.rfc-editor.org/rfc/rfc9162.html#section-2.1) 的规则，并选用 SHA-256。

**关键词**　Merkle 树、包含证明、兄弟节点、SHA-256

## 一、八条日志怎样变成一个根

八条记录依次为 `entry-0` 到 `entry-7`，每条都是没有换行的 ASCII 字节串。令 $H$ 表示 SHA-256，$\parallel$ 表示字节拼接。

- **叶节点**用 $H(\mathtt{0x00}\parallel\text{记录字节})$ 计算。
- **内部节点**用 $H(\mathtt{0x01}\parallel\text{左摘要}\parallel\text{右摘要})$ 计算。

两个前缀都是单个字节，用来区分两类输入。拼接时使用每个摘要的原始 32 字节。十六进制字符串只用于显示。

先得到八个叶摘要。把相邻叶子两两合并，得到覆盖 `[0,1]`、`[2,3]`、`[4,5]`、`[6,7]` 的四个节点。再得到覆盖 `[0,3]` 和 `[4,7]` 的两个节点，最后将这两个摘要按左右顺序合成根。八条记录对应 **8 个叶节点、7 个内部节点、15 次哈希**。

## 二、从第六条记录算回树根

第六条记录的零基索引是 5。先哈希 `entry-5` 得到当前摘要，再连续向上走三层。每一层还缺一个输入，由提供证明的一方从原树取出该层的兄弟摘要。

| 向上走到 | 当前摘要前缀 | 兄弟节点覆盖的记录 | 兄弟摘要前缀 | 兄弟摘要放在哪边 |
| --- | --- | --- | --- | --- |
| `[4,5]` | `514158527515` | `[4]` | `194bb5a2d5bd` | 左 |
| `[4,7]` | `4a136a70087b` | `[6,7]` | `d44805935460` | 右 |
| `[0,7]` | `5b6680e3035d` | `[0,3]` | `256b9e8825e5` | 左 |

例如，最后一步的父节点原本就只读两个摘要。`[0,3]` 里的四条记录已经在建树时合成一个摘要，验证时直接把这个摘要放在左边即可。表格只显示前缀，实际证明携带完整的三个 32 字节摘要，共 96 字节，另需知道树大小和待验证索引。

## 三、用 Python 跑一遍

下面的代码专门演示八条记录的完整二叉树。验证器依据索引的奇偶性判断当前节点位于左右哪一侧，再将索引整除 2 得到父节点索引。RFC 9162 对任意长度的列表另有递归分割规则。

```python
from hashlib import sha256


def leaf(record):
    return sha256(b"\x00" + record).digest()


def parent(left, right):
    return sha256(b"\x01" + left + right).digest()


def verify(record, index, siblings, trusted_root):
    if not 0 <= index < 8 or len(siblings) != 3:
        return False
    if any(len(sibling) != 32 for sibling in siblings):
        return False

    node = leaf(record)
    for sibling in siblings:
        if index % 2 == 0:
            node = parent(node, sibling)
        else:
            node = parent(sibling, node)
        index //= 2
    return node == trusted_root


records = [f"entry-{i}".encode("ascii") for i in range(8)]
levels = [[leaf(record) for record in records]]
while len(levels[-1]) > 1:
    level = levels[-1]
    levels.append([parent(level[i], level[i + 1])
                   for i in range(0, len(level), 2)])

siblings = [levels[0][4], levels[1][3], levels[2][0]]
# 在真实日志中，验证者通过可信渠道取得对应树大小的根。
trusted_root = bytes.fromhex(
    "dfcc13b9b0ca932c68de3d59eaaa8fe266a9c8091c0300e8405ebfeb0d0e5832"
)
assert levels[-1][0] == trusted_root
assert verify(records[5], 5, siblings, trusted_root)
assert not verify(b"modified", 5, siblings, trusted_root)
assert not verify(records[5], 4, siblings, trusted_root)
print("原记录通过，改内容或索引均失败")
```

## 四、这条证明回答了什么

给定可信的树大小和根，包含证明将记录字节绑定到该版本日志中的指定位置。根如果也由对方临时提供，对方完全可以为另一份日志建树，再给出与那个根自洽的证明。RFC 9162 的证书透明度协议使用签名的树头来认证树大小和根，并另用一致性证明检查两个版本之间的追加关系。

对于有 $n$ 条记录且 $n$ 为 2 的幂的完整二叉树，建树要处理 $2n-1$ 个节点。一条证明只经过 $\log_2 n$ 层，验证成本为一次叶哈希加 $\log_2 n$ 次父节点哈希。

## 延伸阅读

- [RFC 9162：Certificate Transparency Version 2.0](https://www.rfc-editor.org/rfc/rfc9162.html)
- [消息认证与哈希函数](HashAndMAC.md)

**版权声明：**

Wcowin原创 未经允许不得擅自转载 否则一律追究责任
