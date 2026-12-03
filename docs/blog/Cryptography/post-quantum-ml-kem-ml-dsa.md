---
title: "后量子密码学：ML-KEM 与 ML-DSA 原理详解"
date: 2026-12-03
status: new
tags:
  - 密码学
  - 后量子密码
---

# 后量子密码学：ML-KEM 与 ML-DSA 原理详解

打开一个 HTTPS 网站时，浏览器要完成两件事。第一件事是和服务器建立一份只有双方知道的秘密，后面的数据就用从这份秘密派生的密钥加密。第二件事是确认和自己交换密钥的确实是要访问的服务器。迁移到后量子密码时，这两件事要分别处理。**ML-KEM 负责建立共享秘密，ML-DSA 负责签名和验签。**

两者的 ML 都指 Module-Lattice（模格）。ML-KEM 是模格密钥封装机制，源自 CRYSTALS-Kyber，由 FIPS 203 规定。ML-DSA 是模格数字签名算法，源自 CRYSTALS-Dilithium，由 FIPS 204 规定。KEM 的输出是封装密文和共享秘密，签名算法的输出是可以随消息公开的签名。 [FIPS 203](https://doi.org/10.6028/NIST.FIPS.203) · [FIPS 204](https://doi.org/10.6028/NIST.FIPS.204) · [NIST 后量子标准化项目](https://csrc.nist.gov/Projects/Post-Quantum-Cryptography/Post_Quantum_Cryptography-Standardization)

## 摘要

2026 年 11 月 30 日，Anthropic 公开了有关格密码的研究。12 月 2 日，美国国家安全局（NSA）敦促国家安全系统加快迁移，OpenAI 等八家科技公司也发表了联合声明。本文先梳理这些事件和 NIST 的迁移时间表，再从多项式环与模格出发，手算 ML-KEM 的加解密与 ML-DSA 的签名验签，最后把两个算法放回 TLS 1.3，具体看客户端发什么、服务器回什么，以及哪些字节参与加密和认证。

**关键词**

后量子密码、ML-KEM、ML-DSA、模格、Module-LWE、密钥封装、数字签名、TLS 1.3

## 一、后量子密码的标准化与迁移背景

### 1. 公开密钥密码为什么要迁移

| 时间 | 事件 |
| --- | --- |
| 1977–1978 年 | Rivest、Shamir 和 Adleman 于 1977 年在 MIT 技术备忘录中描述 RSA，期刊论文发表于 1978 年。分解 RSA 公钥中的模数，可以恢复生成私钥所需的信息。 |
| 1985–1987 年 | 椭圆曲线密码学在 1980 年代中期由 Victor Miller 和 Neal Koblitz 独立提出。Miller 的工作见 CRYPTO ’85，Koblitz 的论文发表于 1987 年。椭圆曲线密码依赖从公开点关系中反求秘密标量的困难性。 |
| 1994 年 | Peter Shor 给出多项式时间量子因数分解和离散对数算法。足够强的量子计算机可以用这条路线威胁 RSA。应用到椭圆曲线群上的离散对数，也威胁 ECDH、ECDSA 和 EdDSA。 |
| 2016 年 12 月 20 日 | NIST 发布正式征集，启动面向后量子公钥算法的公开标准化流程。 |
| 2024 年 8 月 13 日 | NIST 正式发布 FIPS 203、204、205，分别规定 ML-KEM、ML-DSA 和基于哈希的无状态数字签名 SLH-DSA。 |
| 2026 年 10 月 27 日 | NIST 发布 IR 8547 正式版，明确其标准和指南下相关量子脆弱公钥算法的迁移窗口。 |

[RSA 的 MIT 备忘录](https://dspace.mit.edu/entities/publication/a2e09fea-6f05-48a5-9ce9-5073dfcde567) · [RSA 期刊论文](https://people.csail.mit.edu/rivest/pubs/RSA78.pdf) · [Miller 论文](https://doi.org/10.1007/3-540-39799-X_31) · [Koblitz 论文](https://doi.org/10.1090/S0025-5718-1987-0866109-5) · [Shor 原始工作](https://archive.dimacs.rutgers.edu/TechnicalReports/abstracts/1994.sav/94-37.html) · [Shor 算法在椭圆曲线群上的实现分析](https://arxiv.org/abs/quant-ph/0301141) · [NIST 标准化时间线](https://csrc.nist.gov/Projects/post-quantum-cryptography/workshops-and-timeline)

如果只能用经典计算机，目前已知方法对部署在合理参数下的这些难题需要大量计算资源。Shor 的结果改变了量子计算模型下的复杂度。要把理论变成针对实际密钥的攻击，还需要具备足够逻辑量子比特、可执行足够深电路的容错量子计算机。后量子密码（PQC）使用可以运行在普通计算机上的算法，设计目标是同时抵抗经典和量子对手。 [Shor 的量子算法](https://doi.org/10.1137/S0097539795293172) · [椭圆曲线离散对数的量子资源估计](https://arxiv.org/abs/1706.06752) · [NIST 后量子标准公告](https://csrc.nist.gov/news/2024/postquantum-cryptography-fips-approved)

IR 8547 正式版给出的通用时间线是 **2030 年之后弃用，2035 年之后在 NIST 标准和指南所述用途下停止允许使用**。表 2 涉及 RSA、ECDSA、EdDSA 等签名，表 4 涉及 RSA、有限域及椭圆曲线上的 DH、MQV 等密钥建立机制。弃用阶段仍可能在风险评估后继续使用。美国行政命令 14412 对联邦高价值资产和高影响系统另列迁移期限，密钥建立为 **2030 年 12 月 31 日**，数字签名为 **2031 年 12 月 31 日**。这些日期描述标准及有关系统的迁移要求。 [NIST IR 8547 §4、表 2 和表 4](https://csrc.nist.gov/pubs/ir/8547/final) · [行政命令 14412 §4(b)](https://www.govinfo.gov/content/pkg/FR-2026-06-25/pdf/2026-12909.pdf)

### 2. 11 月 30 日的成果和 12 月 2 日的声明

**11 月 30 日，Anthropic 发布格密码研究，密码学事件审查小组（Cryptography Incident Review Group，CIRG）同日公开初步评估。** Anthropic 在 11 月 16 日向部分研究人员分享了结果。公开工作中，一项量子算法针对某些结构化格问题，包括部分 Ring-LWE 和 Module-LWE 实例。对固定模秩，随着环次数增大，算法的渐近时间为准多项式级别。CIRG 估算，对现行最小参数 ML-KEM-512 和 ML-DSA-44，即使采用有利于攻击者的假设，$2^{1000}$ 次量子操作也远低于该算法所需的量。现行标准的各档参数保持环次数 $n=256$，主要靠增加模秩或矩阵尺寸提高安全强度。因此，渐近结果具体改变的是对**沿某些方向扩大参数时，攻击成本怎样增长**的认识。CIRG 建议继续迁移，同时研究这些方法能否降低现行参数的攻击成本。 [Anthropic 原始论文和形式化材料](https://github.com/anthropics/formal-math/blob/main/lattices/README.md) · [CIRG 初步评估及脚注](https://cirg.org/statements/1/)

**12 月 2 日，NSA 向美国国家安全系统（NSS）的所有者、运营方和供应商发出迁移通告。** 新闻稿称，前沿 AI 公司通过负责任披露告知美国政府，一些发现影响部分正在使用的密码系统。NSA 要求加快迁移，并强调密码依赖清点、长期保密数据、固件签名和硬件信任根。美国国家网络总监办公室（ONCD）、NSA 和美国网络安全与基础设施安全局（CISA）的同日声明称，现有评估是近期进展尚未形成即时且广泛的威胁。公开声明没有列出受影响算法、参数和攻击成本，也没有说明这些发现与 11 月 30 日公开结果之间的关系。 [NSA 新闻稿](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) · [美国政府联合声明](https://www.whitehouse.gov/briefings-statements/2026/12/joint-statement-on-recent-advances-in-cryptographic-and-cybersecurity-capabilities/)

**同日，Amazon、Anthropic、Apple、Cloudflare、Google、Microsoft、OpenAI 和 Oracle 发声。** 八家公司支持尽快迁移到 NIST 的后量子标准，并表示会协助组织和政府实施。联合声明的公开内容集中在迁移立场。 [OpenAI 刊载的八家公司联合声明](https://openai.com/index/joint-statement-post-quantum-cryptography/)  

![f9441aab85ac18835a2c1d9411477348.png](https://i.imgant.com/v2/L3uMXwD.png)

**Filippo Valsorda 根据通告措辞作了进一步推断。** 他从通告里的算法盘点项目和证书根的过渡建议，推测 P-256、X25519、Ed25519 等约 256 位曲线相关方案可能比原先估计的更弱，也猜测有关发现可能涉及经典攻击。这里的 P-256 是一条曲线，X25519 用于密钥交换，Ed25519 用于签名。旧版 CNSA 证书配置已将 RSA-3072、RSA-4096 和 P-384 列为允许的参数。两项参数出现在这次过渡建议里，也可能只是沿用既有配置。判断推断能否成立，还要看披露是否给出具体受影响参数、资源估算和独立验证。 [Valsorda 原文及通告引文](https://words.filippo.io/nsa-advisory/) · [2019 年 CNSA 证书配置 RFC 8603](https://www.rfc-editor.org/rfc/rfc8603.html)

这里涉及两个时间尺度。一个是能运行实用量子密码分析的硬件何时出现。另一个是 AI 辅助研究会多快找出新的数学弱点，以及这些结果能否降低**实际部署参数**的攻击成本。对长期保密数据，攻击者可以先把传输密文和握手录下来，等将来能恢复会话密钥再解密。对签名系统，长寿命设备若固化了难以升级的验证公钥或验证算法，风险会延续到设备的整个使用周期。 [NIST IR 8547 §2、§3](https://csrc.nist.gov/pubs/ir/8547/final) · [NSA 新闻稿](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)

## 二、模格和带误差方程

### 1. 从整数组合到多项式向量

给定若干线性无关的向量 $\mathbf b_1,\ldots,\mathbf b_d$，把它们做任意**整数**线性组合，得到的点集叫格。例如在二维平面里，基向量 $(2,0)$、$(1,3)$ 生成所有 $(2a+b,3b)$，其中 $a,b$ 是整数。在高维格中寻找很短的向量、或者从带误差的样本中恢复秘密，属于不同的计算问题。

两个标准在带有代数结构的多项式环上工作。共同形式是

$$
R_q=(\mathbb Z/q\mathbb Z)[X]/(X^{256}+1).
$$

每个元素可写成 $a_0+a_1X+\cdots+a_{255}X^{255}$。系数计算后模 $q$，次数太高时用 $X^{256}=-1$ 折回。例如 $X^{255}\cdot X^2=X^{257}=-X$。把多个这样的多项式排成向量，运算仍然按矩阵乘法的规则进行，只是每次标量乘法换成环上的多项式乘法。两项标准都用数论变换（NTT）加速这些乘法。ML-KEM 的 $q=3329$，ML-DSA 的 $q=8380417$，各自的 NTT 参数和算法也分别规定。 [FIPS 203 §2.4、§4.3](https://doi.org/10.6028/NIST.FIPS.203) · [FIPS 204 §2.3、§7.5](https://doi.org/10.6028/NIST.FIPS.204)

### 2. 公开值里为什么要有误差

用粗体表示多项式矩阵和向量。以 ML-KEM-768 为例，公开矩阵 $\mathbf A$ 是 $3\times3$，秘密向量 $\mathbf s$ 和误差向量 $\mathbf e$ 各有 3 个多项式。每个多项式有 256 个系数。公钥包含能重新生成 $\mathbf A$ 的种子和由下式算出的向量的编码：

$$
\mathbf t=\mathbf A\mathbf s+\mathbf e.
$$

这里的“小”是指把系数写成靠近零的有符号代表值时，其绝对值较小。若没有 $\mathbf e$，且 $\mathbf A$ 可逆，从公开 $\mathbf t$ 乘上逆矩阵就能得到 $\mathbf s$。加上未知误差后，同样的逆运算会多出 $\mathbf A^{-1}\mathbf e$，直接解线性方程这条路就失效了。Module-LWE（模格带误差学习问题）考察的正是这种样本。**搜索版本**要找出秘密，**判定版本**要区分带误差的样本与均匀随机值。正式安全分析依赖对指定分布和参数的难度估计。 [FIPS 203 §3](https://doi.org/10.6028/NIST.FIPS.203) · [Kyber 原始设计与安全分析](https://pq-crystals.org/kyber/resources.shtml)

ML-DSA 的密钥关系也有类似形状，写作 $\mathbf t=\mathbf A\mathbf s_1+\mathbf s_2$。抗伪造还涉及模格上的短整数解问题。以 Module-SIS 为例，给定公开矩阵 $\mathbf B$，要找一个非零短向量 $\mathbf u$，使得 $\mathbf B\mathbf u=\mathbf 0$，并且 $\mathbf u$ 的系数绝对值满足指定上界。这个上界把问题从寻找任意线性相关关系变成寻找满足长度约束的关系。Dilithium 的安全分析还会用到 SelfTargetMSIS，其中目标与哈希有关。第四节的短响应检查可以帮助理解，为什么验签要同时检查代数关系和长度界。 [Dilithium 原始设计](https://pq-crystals.org/dilithium/resources.shtml) · [关于 SelfTargetMSIS 的 EUROCRYPT 2024 论文](https://www.nist.gov/publications/evaluating-security-crystals-dilithium-quantum-random-oracle-model)

## 三、ML-KEM 从生成公钥到得到同一份秘密

### 1. 先手算底层加密 K-PKE

Alice 生成密钥对，Bob 使用她的公钥封装。先用整数代替多项式，用 1 个比特代替标准里的 32 字节，省略密文压缩。设模数 $q=17$，把比特 0 编码为 0，比特 1 编码为 9。以下数值都可用纸笔复算。

| 步骤 | 谁计算 | 输入与计算 | 得到什么 |
| --- | --- | --- | --- |
| 生成密钥 | Alice | 取公开值 $a=5$、秘密 $s=3$、小误差 $e=1$，算 $t=as+e=16$ | 公开 $(a,t)=(5,16)$，保留 $s=3$ |
| 形成第一部分密文 | Bob | 选临时值 $y=2$ 和小误差 $e_1=1$，算 $u=ay+e_1=11$ | $u=11$ |
| 形成第二部分密文 | Bob | 选小误差 $e_2=0$，将比特 1 编码为 $m_q=9$，算 $v=ty+e_2+m_q=41\equiv7\pmod{17}$ | 发送 $(u,v)=(11,7)$ |
| 解密 | Alice | 算 $v-su=7-3\cdot11=-26\equiv8\pmod{17}$ | $8$ 离编码点 9 更近，解出比特 1 |

Alice 为什么能从 7 和 11 得到 Bob 想传的 1？把两段密文代回去，主要项 $asy$ 抵消，留下消息编码和一个小误差。

$$
v-su=(as+e)y+e_2+m_q-s(ay+e_1)
=m_q+\underbrace{ey+e_2-se_1}_{2+0-3=-1}.
$$

### 2. 从手算推广到标准中的多项式矩阵

在 FIPS 203 中，$\mathbf y$ 是每次加密从随机性派生的短向量，$\mathbf e_1$ 是短误差向量，$e_2$ 是单个短误差多项式。$m_q$ 表示将 32 字节的 $m$ 展开为 256 个比特，再逐位编码为多项式系数。对于 $q=3329$，比特 0 映射为 0，比特 1 映射为 1665。用普通多项式表示来写，压缩前的密文两部分为

$$
\mathbf u=\mathbf A^{\mathsf T}\mathbf y+\mathbf e_1,
\qquad v=\mathbf t^{\mathsf T}\mathbf y+e_2+m_q.
$$

接收方算 $v-\mathbf s^{\mathsf T}\mathbf u$。展开后，$\mathbf s^{\mathsf T}\mathbf A^{\mathsf T}\mathbf y$ 抵消，剩余的是 $m_q+\mathbf e^{\mathsf T}\mathbf y+e_2-\mathbf s^{\mathsf T}\mathbf e_1$。标准还会对 $\mathbf u,v$ 分别压缩，接收方先解码、解压，再消项和逐系数舍入。以 ML-KEM-768 为例，$\mathbf u$ 的 $3\times256$ 个系数各占 10 比特，$v$ 的 256 个系数各占 4 比特，密文正好是 $(3\cdot256\cdot10+256\cdot4)/8=1088$ 字节。

假设 $v$ 中有一个系数为 1,000。用 4 比特压缩时，先把它缩到以 16 为周期的离散刻度。$1000\cdot16/3329\approx4.81$，四舍五入后只传编号 5。接收方把编号放回原刻度，算 $5\cdot3329/16\approx1040.31$，舍入得 1,040。这个系数多出 40，说明解压只能得到近似值。采样噪声和压缩误差叠加后，偶尔会使正确封装的密文跨过解码边界。FIPS 203 表 1 给出的 ML-KEM-768 解封装失败率为 $2^{-164.8}$，指正常封装与解封装产生不同共享秘密的概率。K-PKE 是 FIPS 203 的内部组件，标准只批准它作为 ML-KEM 的子程序使用。 [FIPS 203 §3.2–3.3、§4.2.1、§5，表 1–3](https://doi.org/10.6028/NIST.FIPS.203)

### 3. KEM 怎样从这层加密得到共享秘密

手算例子中的 1 对应底层加密的输入，完整封装还要做派生和重加密。以下省略 NTT 和字节打包细节，保留封装、解封装的标准数据流。记 $\parallel$ 为字节串拼接，$H$ 在 FIPS 203 中是 SHA3-256，$G$ 是把 SHA3-512 输出分成两段的方法，每段 32 字节。

1. **生成密钥。** Alice 运行 KeyGen，公开封装公钥 $ek$，保存解封装私钥 $dk$。$dk$ 包含底层解密密钥、$ek$、$H(ek)$ 和独立生成的 32 字节秘密 $z_{\mathrm{rej}}$。
2. **封装。** Bob 随机抽取 32 字节 $m$，算出 $(K,r)=G(m\parallel H(ek))$。$K$ 是要保留的共享秘密，$r$ 是底层加密的随机性。用 $ek,r$ 加密 $m$，发出密文 $C$。
3. **解封装。** Alice 解密 $C$ 得到 $m'$，重算 $(K',r')=G(m'\parallel H(ek))$，再用 $ek,r'$ 加密 $m'$ 得到 $C'$。合法封装在正确解密后满足 $m'=m$，因此 $K'=K$、$r'=r$，重加密得到的 $C'$ 也等于 $C$。
4. **隐式拒绝。** 对通过外层输入检查的密文，内部算法在 $C'\ne C$ 时输出备用值 $J(z_{\mathrm{rej}}\parallel C)$，其中 $J$ 是输出 32 字节的 SHAKE256。本来合法的路径还是输出 $K'$。这样外部接口拿到的仍是 32 字节结果，密文比对的标志保留在内部。

重加密与隐式拒绝是 Fujisaki–Okamoto 类变换在这里的关键步骤，用于获得针对自适应选择密文攻击的安全性（IND-CCA）。上层协议可以把 $K$ 交给密钥派生函数，派生实际的对称加密密钥。通信双方的身份由上层认证机制建立。 [FIPS 203 §4.1、§6–7，算法 16–18](https://doi.org/10.6028/NIST.FIPS.203) · [NIST SP 800-227](https://csrc.nist.gov/pubs/sp/800/227/final)

## 四、ML-DSA 从签名生成到验签

### 1. 公钥、临时掩码与挑战

假设厂商发布固件。厂商持有签名私钥，设备已经信任厂商公钥。给定固件字节 $M$，厂商要生成可随文件分发的签名 $\sigma$。设备拿到 $M,\sigma$ 后用已信任的公钥验签。验签结果针对签名覆盖的实际字节和签名公钥，因此公钥来源也属于信任链的一环。 [FIPS 204 §1、§5](https://doi.org/10.6028/NIST.FIPS.204)

以 ML-DSA-65 为例，矩阵 $\mathbf A$ 有 6 行、5 列。密钥生成时产生短向量 $\mathbf s_1\in R_q^5$、$\mathbf s_2\in R_q^6$，计算 $\mathbf t=\mathbf A\mathbf s_1+\mathbf s_2$。公钥保存矩阵种子 $\rho$ 和 $\mathbf t$ 的高位 $\mathbf t_1$。低位 $\mathbf t_0$ 随私钥保留，满足 $\mathbf t=2^{13}\mathbf t_1+\mathbf t_0$（按模 $q$ 理解）。 [FIPS 204 §4、§6.1](https://doi.org/10.6028/NIST.FIPS.204)

对每个候选签名，签名者先生成临时掩码 $\mathbf y$，计算 $\mathbf w=\mathbf A\mathbf y$，取高位 $\mathbf w_1=\operatorname{HighBits}(\mathbf w)$。签名者由公钥哈希和经过上下文格式化的消息得到代表值 $\mu$，再计算挑战哈希 $\tilde c=H(\mu\parallel\operatorname{Encode}(\mathbf w_1))$。这里的 $H$ 是 SHAKE256，ML-DSA-65 取 48 字节挑战哈希，再把它展开成挑战多项式 $c$。256 个系数中恰有 49 个是 $1$ 或 $-1$，其余为 0。响应为 $\mathbf z=\mathbf y+c\mathbf s_1$。这种用哈希从承诺和消息生成挑战的方式属于 Fiat–Shamir 转换。 [FIPS 204 §3.7、§4、§5.2、§6.2](https://doi.org/10.6028/NIST.FIPS.204) · [Dilithium 设计说明](https://pq-crystals.org/dilithium/resources.shtml)

### 2. 手算一次签名与验签

这个例子用小整数代替多项式，用“最接近的 12 的倍数的编号”模拟高位。签名者和验证者都知道 $a=7$。签名者持有 $s_1=3$、$s_2=-1$。生成密钥时算得 $t=7\cdot3-1=20$，先假设验证者拿到完整的 $t$。

| 步骤 | 计算 | 结果 |
| --- | --- | --- |
| 签名者选临时掩码 | $y=9,\ w=ay=7\cdot9=63$ | 63 靠近 $5\cdot12=60$，高位编号为 5 |
| 签名者形成挑战和响应 | 对消息代表值与编号 5 的编码做哈希。假设导出的玩具挑战为 $c=1$，计算 $z=y+cs_1=9+3$ | $z=12$，签名携带挑战哈希和响应 |
| 验证者重建高位 | 从签名中的挑战哈希导出同一个 $c$，算 $az-ct=7\cdot12-1\cdot20=64$ | 64 也靠近 60，重建出编号 5 |
| 验证者核对哈希 | 对自己收到的消息代表值及重建的编号 5 重新做哈希 | 哈希与签名所带的挑战哈希一致时通过该项检查 |

展开算式后，含 $s_1$ 的两项正好抵消。

$$
az-ct=a(y+cs_1)-c(as_1+s_2)=ay-cs_2.
$$

手算中 $ay=63$、$-cs_2=1$，所以验证者得到 64。恰好这两个数落在同一舍入区间。假如先只改消息，验证者重建出的编号仍可为 5，但它会用新消息计算代表值，并据此核对挑战哈希。这个检查把签名绑定到消息。这里把哈希当作确定的函数演示数据依赖，$c=1$ 只是教学假设。 [FIPS 204 §6.2–6.3](https://doi.org/10.6028/NIST.FIPS.204)

### 3. 公钥压缩为什么需要提示位

假设这个例子的公钥仅保存 $t=20$ 的近似值 16，也就是舍去了低位 $t_0=4$。验证者算出的近似值变成 $az-c\cdot16=68$。68 离 $6\cdot12=72$ 更近，所以它会先读出编号 6，比签名者的编号 5 大一档。

签名者知道低位 4，可以预判从 68 减去 $ct_0=4$ 会跨回上一档，就在签名中带上一个提示位 $h=1$。验证者把 68 拆成 $6\cdot12-4$，看见提示位和负余数，便把 6 下调为 5。正式算法的 $\operatorname{MakeHint}$ 和 $\operatorname{UseHint}$ 按系数做这个判断，并处理模 $q$ 的回绕情形。

对应到 FIPS 204，验证者用 $\mathbf t_1$ 算 $\mathbf w'=\mathbf A\mathbf z-c\,2^{13}\mathbf t_1$，用提示向量 $\mathbf h$ 恢复要参与哈希的高位。最后检查签名编码、$\mathbf z$ 的系数界、提示向量中为 1 的位置数是否超出上限（ML-DSA-65 最多 55 处），以及重算的挑战哈希是否一致。签名的原始编码就是 $(\tilde c,\mathbf z,\mathbf h)$。 [FIPS 204 §6.2–6.3、§7.4](https://doi.org/10.6028/NIST.FIPS.204)

### 4. 为什么签名有时要重算

若直接公开所有 $\mathbf z=\mathbf y+c\mathbf s_1$，其出现范围会随秘密偏移。用一个独立的小例子看，假设 $y$ 均匀取自 $[-5,5]$，秘密偏移量只可能是 $1$ 或 $-1$。当偏移是 1，$z$ 的支持集为 $[-4,6]$。当偏移是 $-1$，支持集为 $[-6,4]$。如果只接受共同区间 $[-4,4]$ 的值，两种情况下条件分布相同。实际的 ML-DSA 还必须处理消息派生的挑战、低位稳定性和提示大小，因此有更精确的边界检查。候选不满足要求时，签名者生成下一组掩码，重新计算 $\mathbf w$、挑战和响应。这就是 Dilithium 采用的 Fiat–Shamir with aborts（带拒绝的 Fiat–Shamir）构造。 [FIPS 204 §3.1、§6.2，算法 7](https://doi.org/10.6028/NIST.FIPS.204) · [Dilithium 原始规范](https://pq-crystals.org/dilithium/resources.shtml)

## 五、参数大小和 TLS 握手里的字节

### 1. 六组参数的大小

| 参数集 | NIST 安全类别 | 公钥（B） | 私钥（B） | 密文或签名（B） |
| --- | ---: | ---: | ---: | --- |
| ML-KEM-512 | 1 | 800 | 1,632 | 密文 768 |
| **ML-KEM-768** | **3** | **1,184** | **2,400** | **密文 1,088** |
| ML-KEM-1024 | 5 | 1,568 | 3,168 | 密文 1,568 |
| ML-DSA-44 | 2 | 1,312 | 2,560 | 签名 2,420 |
| ML-DSA-65 | 3 | 1,952 | 4,032 | 签名 3,309 |
| ML-DSA-87 | 5 | 2,592 | 4,896 | 签名 4,627 |

表里列的是标准的原始编码长度。ML-KEM 的共享秘密始终为 32 字节，512、768、1024 分别是模秩 $2$、$3$、$4$ 乘上每个多项式的 256 个系数。ML-DSA 的 44、65、87 指矩阵形状 $4\times4$、$6\times5$、$8\times7$。安全类别参照 NIST 定义的攻击资源基准。如果 ML-DSA-44 所用的批准随机数生成器提供的安全强度低于 192 比特，IR 8547 将其归入第 1 类。FIPS 203 默认推荐 ML-KEM-768，而面向美国 NSS 的 CNSA 2.0 对这两种算法分别指定 ML-KEM-1024 和 ML-DSA-87。 [FIPS 203 §8，表 2–3](https://doi.org/10.6028/NIST.FIPS.203) · [FIPS 204 §4，表 1–2](https://doi.org/10.6028/NIST.FIPS.204) · [IR 8547 表 3 注](https://csrc.nist.gov/pubs/ir/8547/final) · [NSA CNSA 2.0 FAQ](https://www.nsa.gov/Portals/75/documents/CNSA%20Suite%20documents%2009-2026/CSI_CNSA_2.0_FAQ_.pdf)

### 2. TLS 1.3 怎样组合 X25519 和 ML-KEM

RFC 10024 定义了 X25519MLKEM768 等混合密钥交换组。以这个组的完整证书握手为例，只列出与两项算法最相关的消息：

~~~mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 服务器
    C->>S: ClientHello 携带 ML-KEM 公钥和 X25519 临时公钥
    S->>C: ServerHello 携带 ML-KEM 密文和 X25519 临时公钥
    Note over C,S: 各自计算两份共享秘密并派生握手密钥
    S->>C: Certificate 提供服务器证书及支持证书
    S->>C: CertificateVerify 签署握手记录
    S->>C: Finished 验证握手完整性与密钥
    C->>S: Finished
~~~

客户端的 ML-KEM-768 封装公钥长 1,184 字节，拼接 32 字节 X25519 临时公钥后，客户端的组内份额是 **1,216 字节**。服务器对收到的封装公钥执行 Encaps，把 1,088 字节的密文与自己的 32 字节 X25519 临时公钥拼接，组内份额是 **1,120 字节**。客户端解封装得到同一份 ML-KEM 共享秘密，双方还各自计算一份 X25519 共享秘密。按 RFC 指定的顺序将 **ML-KEM 的 32 字节放在前面**，再接 X25519 的 32 字节，把 64 字节结果输入 TLS 的 HKDF 密钥计划。仅计算两个份额的内容，相较于单独使用 X25519，增加 $1184+1088=2272$ 字节。 [RFC 10024 §4–5](https://www.rfc-editor.org/rfc/rfc10024.html#section-4) · [TLS 1.3 RFC 9846 §7](https://www.rfc-editor.org/rfc/rfc9846.html#section-7)

如果会话确实协商并正确实现了这个混合组，且只有 X25519 一项失守，仍然保密的 ML-KEM 部分可以维持该混合密钥交换对被动录流量者的保护。后续业务数据由 TLS 的对称 AEAD 密钥保护。前面的 2,272 字节也描述了迁移为何会影响握手大小，证书链、TLS 封装和传输层开销还需要按实际连接单独计算。 [RFC 10024 §6](https://www.rfc-editor.org/rfc/rfc10024.html#section-6) · [NIST SP 800-227 §4.6](https://csrc.nist.gov/pubs/sp/800/227/final)

### 3. ML-DSA 在认证链上的位置

在证书认证握手中，浏览器检查证书与域名的绑定和证书链签名。服务器还要用叶证书公钥对应的私钥签署由握手记录摘要和 TLS 上下文构成的数据，签名放在 CertificateVerify 里。证书链由签发者逐级背书，CertificateVerify 则由服务器当场生成，证明这个连接的对端掌握该私钥。ML-DSA 可用于这些签名中的相应用途，但算法标准、证书编码和 TLS 协商是不同层面的规范。截至 **2026 年 12 月 3 日**，IETF 的单独 ML-DSA TLS 1.3 用法仍为 Internet-Draft。 [TLS 1.3 RFC 9846 §4.5](https://www.rfc-editor.org/rfc/rfc9846.html#section-4.5) · [IETF ML-DSA TLS 草案](https://datatracker.ietf.org/doc/draft-ietf-tls-mldsa/)

举例说，浏览器可以和服务器用 X25519MLKEM768 建立会话密钥，同时用 ECDSA 验证服务器的握手签名。如果服务器切换到 ML-DSA 握手签名，实际可信路径仍要看签发链和本地信任锚如何配置。**密钥交换**关系到被录下的连接将来能否解密。**握手签名和证书信任路径**关系到主动对手能否冒充服务器建立新连接。查看握手时，可以分别读出协商的密钥交换组、CertificateVerify 的签名算法，以及实际信任路径上的证书签名算法。 [TLS 1.3 RFC 9846 §4.3、§4.5](https://www.rfc-editor.org/rfc/rfc9846.html) · [RFC 10024 §4](https://www.rfc-editor.org/rfc/rfc10024.html#section-4)

## 六、中国如何建立自己的后量子密码防线

写到这里，我更关心的是，面对日新月异的技术变化，中国可以先做些什么。我觉得，**中国也应该建起自己的密码学防线**。我们要有能力自己判断算法的安全性，自己验证软硬件实现，也要能在新研究改变安全判断时，把关键系统平稳迁到另一套方案。

**把候选算法放到公开、可复现的评估中。** 国内已经有了具体的工作基础。商用密码标准研究院发布了新一代商用密码征集活动的公钥算法提交要求，国家密码科学基金的申报指南也列出了抗量子密码理论、协议和芯片实现等研究方向。我希望我们把公开评估做深，让不同团队用同一组参数和测试向量复核安全性假设、性能和实现边界。除了模格方案，也应持续评估基于编码的密钥封装、基于哈希的签名等具有不同数学基础的路线。自主研发和国际同行评审可以同时推进。 [公钥密码算法提交要求](https://www.niccs.org.cn/symmbzyjy/tzgg/1976155884915003392/EQACUSlX.pdf#page=8) · [国家密码管理局第 55 号公告](https://nca.gov.cn/sca/xwdt/2026-01/30/content_1061322.shtml) · [CIRG 初步评估](https://cirg.org/statements/1/)

**先弄清哪些系统最难换、哪些数据等不起。** 我们可以从政务、金融、通信和工业控制的代表性系统入手，把 TLS、证书链、密码设备、软件更新和固件验证里的公钥算法列出来，记录数据需要保密多久、谁负责更换证书，以及设备在使用期间能否更新验证算法。保密期很长的通信数据要优先评估密钥建立，服役期很长的设备要在采购和设计时预留更新固件验证算法及信任锚的能力。 [NIST IR 8547](https://csrc.nist.gov/pubs/ir/8547/final)

**把迁移放到真实链路上试。** 前面算过，在 TLS 1.3 里从单独的 X25519 换到 X25519MLKEM768，两端的密钥交换份额合计增加 2,272 字节。到了弱网或资源受限的终端，握手时延、峰值内存、证书长度和跨厂商兼容性都值得单独测。试点可以把密钥交换和认证分开验收，跑通客户端、服务端和证书系统的互操作，再演练证书轮换和算法替换，为后续标准落地准备可复用的工具和测试用例。 [RFC 10024 §4](https://www.rfc-editor.org/rfc/rfc10024.html#section-4) · [NIST 密码敏捷性指南](https://doi.org/10.6028/NIST.CSWP.39-upd1)

对我们做密码学研究的学生来说，有些事现在就能开始。挑一个公开方案跑通测试，在服务器和设备上量一量开销，把代码和结果整理好。遇到新的密码分析消息，先弄清它影响什么、对实际系统意味着什么。我希望以后再读到类似消息时，我们能有自己判断，知道哪些系统该先换、换到哪里、怎么确认换好了。

希望下一轮的密码学革命，中国能够做到预警、领先、主导。

## 参考资料与延伸阅读

- [FIPS 203](https://doi.org/10.6028/NIST.FIPS.203)、[FIPS 204](https://doi.org/10.6028/NIST.FIPS.204) 和 [FIPS 205](https://doi.org/10.6028/NIST.FIPS.205)。对照 ML-KEM 时可先看算法 13–18，对照 ML-DSA 时可先看算法 6–8 及 35–40。
- [Kyber 提案和参考实现](https://pq-crystals.org/kyber/resources.shtml)、[Dilithium 提案和参考实现](https://pq-crystals.org/dilithium/resources.shtml)。了解设计动机时可读原提案，核对标准算法及编码则以 FIPS 为准。
- [NIST IR 8547](https://csrc.nist.gov/pubs/ir/8547/final) 和 [NIST SP 800-227](https://csrc.nist.gov/pubs/sp/800/227/final)。分别介绍迁移时间表，以及 KEM 的使用与混合方式。
- [Anthropic 格研究](https://github.com/anthropics/formal-math/blob/main/lattices/README.md)、[CIRG 初评](https://cirg.org/statements/1/)、[NSA 技术通告](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF)、[八家公司联合声明](https://openai.com/index/joint-statement-post-quantum-cryptography/) 和 [Valsorda 的工程解读](https://words.filippo.io/nsa-advisory/)。
- 本系列的 [非对称密码](Asymmetriccryptography.md)、[数字签名与认证协议](DigitalSignatureAndAuth.md)、[密码协议与应用](ProtocolAndApplication.md) 和 [现代密码学发展](ModernCryptography.md)。

**本文作者：** [<span class="author-avatar-wrapper"><img class="author-avatar" src="https://s1.imagehub.cc/images/2025/12/06/28380affd86b014a6dcaf082fcc97064.png" width="28" height="28" alt="Wcowin" /><span class="author-name-popover">王科文</span></span>](https://github.com/Wcowin)

**版权声明：**

Wcowin原创 未经允许不得擅自转载 否则一律追究责任
