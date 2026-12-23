---
title: 王小云的十年“解码”启示录
tags:
  - 密码学
status: new
---


<!-- ![image](https://s1.imagehub.cc/images/2025/05/08/95791bc65fa16772f50c98c3540d5878.png){.img1} -->
<!-- ![image.png](https://i.imgant.com/v2/1JyxLQU.png) -->

![image.png](https://wsrv.nl/?url=https%3A%2F%2Fi.mij.rip%2F2026%2F09%2F14%2F6af3f8fbd9e9203f26b914ad2e3258e3.png&default=https%3A%2F%2Fi.mij.rip%2F2026%2F09%2F14%2F6af3f8fbd9e9203f26b914ad2e3258e3.png)

我会持续更新<mark>密码学系列文章</mark>，欢迎有兴趣的同学与我交流🙂

建议按下方学习路径顺序阅读，也可按卡片分类跳读；各篇文章文末有「延伸阅读（本系列）」或相关链接，便于串起整条线。

## 密码学系列文章

<div class="grid cards" markdown>

-   :octicons-book-16:{ .lg .middle } __基础理论__

    ---
    
    - [第1章 密码学引言](../Cryptography/Introduction.md)
    - [数论基础](../Cryptography/Numbertheory.md)
    - [密码学家王小云](../Cryptography/WXY.pdf)

-   :octicons-key-16:{ .lg .middle } __对称密码学__

    ---

    - [第2章 流密码](../Cryptography/Symmetriccryptography.md)
    - [第3章 分组密码](../Cryptography/Groupcipher.md)

-   :octicons-shield-lock-16:{ .lg .middle } __非对称密码学__

    ---

    - [第4章 非对称密码](../Cryptography/Asymmetriccryptography.md)

-   :octicons-verified-16:{ .lg .middle } __消息认证与完整性__

    ---

    - [第5章 消息认证与哈希函数](../Cryptography/HashAndMAC.md)
    - [BLAKE3 原理详解：从文件指纹到并行哈希](blake3.md)
    - [Merkle 树与包含证明：怎样只用三个摘要验证一条记录](merkle-tree.md)
    - [密码学承诺：如何先锁定一个值，之后再公开](cryptographic-commitment.md)

-   :octicons-pencil-16:{ .lg .middle } __数字签名与认证__

    ---

    - [第6章 数字签名与认证协议](../Cryptography/DigitalSignatureAndAuth.md)

-   :simple-bitcoin:{ .lg .middle } __区块链与加密货币__

    ---

    - [比特币体系：从零开始理解加密货币](../Cryptography/Bitcoin.md)

-   :octicons-tools-16:{ .lg .middle } __应用与实践__

    ---

    - [密码协议与应用](../Cryptography/ProtocolAndApplication.md)
    - [现代密码学发展](../Cryptography/ModernCryptography.md)
    - [后量子密码学：ML-KEM 与 ML-DSA 原理详解](post-quantum-ml-kem-ml-dsa.md)
    - [Anthropic crypto-notes 技术解读：比特币与 Zcash 的后量子化边界](crypto-notes-post-quantum.md)
    - [zk-SNARK 原理详解：从直觉到可运行实现](../Cryptography/zkSNARK.md)
    - [Groth16 动手入门：用 Go 生成并验证第一份证明](groth16-gnark.md)
    - [Poseidon2 原理详解：从有限域运算到哈希置换](poseidon2.md)
    - [图像零知识证明：如何证明图片经过了可信且合规的处理](../Cryptography/ImageZeroKnowledgeProof.md)
    - [KZG 多项式承诺：原理、构造与研究进展](../Cryptography/KZG.md)
    - [IPA 多项式承诺与 R1CS：原理、关系及代码实验](../Cryptography/IPA-R1CS.md)
    - [可验证计算的本质：用数学代替重做来建立信任](../Cryptography/VerifiableComputation.md)

</div>

## 学习路径建议

1. **入门阶段**：从[密码学引言](../Cryptography/Introduction.md)开始，了解基本概念
2. **数学基础**：学习[数论基础](../Cryptography/Numbertheory.md)，掌握必要的数学工具
3. **对称密码**：依次学习[流密码](../Cryptography/Symmetriccryptography.md)和[分组密码](../Cryptography/Groupcipher.md)
4. **非对称密码**：深入理解[非对称密码](../Cryptography/Asymmetriccryptography.md)的原理和应用
5. **消息认证**：学习[消息认证与哈希函数](../Cryptography/HashAndMAC.md)，掌握数据完整性和认证机制
6. **数字签名与认证**：学习[第6章 数字签名与认证协议](../Cryptography/DigitalSignatureAndAuth.md)，理解 EUF-CMA 安全模型、RSA-PSS/ECDSA/EdDSA 与挑战-响应、Kerberos 等认证协议
7. **实际应用**：通过[比特币体系](../Cryptography/Bitcoin.md)了解密码学在现实世界的应用
8. **协议与前沿**：学习[密码协议与应用](../Cryptography/ProtocolAndApplication.md)（TLS、SSH 等）与[现代密码学发展](../Cryptography/ModernCryptography.md)（后量子、同态加密、零知识证明），理解密码学在协议与前沿方向的应用
9. **可验证计算深入**：从[可验证计算的本质](../Cryptography/VerifiableComputation.md)建立整体视角，再用[zk-SNARK 原理详解](../Cryptography/zkSNARK.md)建立直觉，用[KZG 多项式承诺](../Cryptography/KZG.md)理解承诺层，最后以[IPA 多项式承诺与 R1CS](../Cryptography/IPA-R1CS.md)对照无陷门路线与 R1CS→QAP 的编译
