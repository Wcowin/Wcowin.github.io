---
title: 密码学承诺：如何先锁定一个值，之后再公开
date: 2026-12-08
status: new
tags:
  - 密码学
---

# 密码学承诺：如何先锁定一个值，之后再公开

一个俱乐部拿出一件纪念品做密封竞价。大家今天提交报价，明天同时公开。主办方今天只能看到每个人交来的一串字符，明天却能用这串字符检查报价有没有被换过。密码学承诺把这种先提交、后公开的过程变成了可计算的规则。

## 摘要

本文用虚构竞价解释承诺的正确性、绑定性和隐藏性，演示为什么直接哈希低熵报价会泄露金额，以及随机化哈希承诺如何生成和验证开口。

**关键词**　密码学承诺、隐藏性、绑定性、开口、随机预言机

## 一、提交和公开分别交什么

投标人选择金额 $m$，另外生成秘密随机量 $r$。承诺算法根据二者计算承诺值 $c$。投标人今天只交 $c$，把 $m$ 和 $r$ 留到明天。明天交出的 $(m,r)$ 是一组**开口数据**。主办方用同样的规则重算承诺，再与昨天保存的 $c$ 比较。

- **正确性**要求按规则生成的开口能通过验证。
- **绑定性**要求提交者难以找到两个不同的金额，让两组开口都能打开同一个承诺。
- **隐藏性**要求观察者在公开前，难以区分给出的承诺对应两个候选金额中的哪一个。

竞价还需要保存每个提交者在截止时间前交来的承诺，并规定未按时公开的处理方式。这些规则由竞价协议负责。

## 二、直接哈希为什么藏不住金额

假设金额只允许取 1 到 100 的整数。如果承诺就是 `SHA256(金额字节)`，旁观者只需把这一百个候选逐个编码并哈希，就能用结果和收到的承诺做比较。报价空间只有一百项，SHA-256 的摘要即使有 256 位，猜测的工作也仍然只有一百次左右。

下面的教学构造使用固定用途标签、4 字节无符号大端金额和 32 字节独立随机量。固定长度使每段字段的边界唯一。提交时随机量保持秘密，每次承诺重新生成。

$$
c=\operatorname{SHA256}(\text{用途标签}\parallel\text{金额编码}\parallel r).
$$

如果两个不同金额都能通过核验，就得到了两份编码不同、SHA-256 输出却相同的输入。因此这里的绑定性依赖抗碰撞性。隐藏性需要另外讨论。在随机预言机模型中，可以把固定标签下的哈希视为理想随机函数。想通过猜测某个候选金额来检验承诺，还需要猜中它的秘密随机量。在经典模型中，对理想函数做 $q$ 次尝试，命中均匀 256 位随机量对应输入的概率至多为 $q/2^{256}$。把 SHA-256 用在这里是对理想模型的具体实例化，抗碰撞性本身无法推出这项隐藏性。

## 三、完整演示一次

```python
from hashlib import sha256
from hmac import compare_digest
from secrets import token_bytes

LABEL = b"bid-demo-v1\x00"


def amount_bytes(amount):
    if not 1 <= amount <= 100:
        raise ValueError("金额必须在 1 到 100 之间")
    return amount.to_bytes(4, "big")


def digest(amount, randomness):
    if len(randomness) != 32:
        raise ValueError("随机量必须为 32 字节")
    return sha256(LABEL + amount_bytes(amount) + randomness).digest()


def verify(commitment, amount, randomness):
    return compare_digest(commitment, digest(amount, randomness))


amount = 57
plain = sha256(amount_bytes(amount)).digest()
guess = next(i for i in range(1, 101)
             if sha256(amount_bytes(i)).digest() == plain)
print(f"直接哈希可以枚举出金额：{guess}")

randomness = token_bytes(32)
commitment = digest(amount, randomness)
changed_randomness = bytes([randomness[0] ^ 1]) + randomness[1:]

assert verify(commitment, 57, randomness)
assert not verify(commitment, 58, randomness)
assert not verify(commitment, 57, changed_randomness)
print("正确开口通过，改金额或随机量均失败")
```

把正确金额与正确随机量交给验证者，就能重算出昨天提交的值。改金额或随机量都会改变哈希输入。代码中的三次断言检验的是这一次演示的行为，安全性质则来自上面的构造与假设。

## 延伸阅读

- [Dan Boneh 和 Victor Shoup，A Graduate Course in Applied Cryptography](https://crypto.stanford.edu/~dabo/cryptobook/)，参见承诺方案与随机预言机相关章节。
- [Stanford CS355：Commitment Schemes](https://cs355.stanford.edu/schedule/foundations/lecture-4/)

**版权声明：**

Wcowin原创 未经允许不得擅自转载 否则一律追究责任
