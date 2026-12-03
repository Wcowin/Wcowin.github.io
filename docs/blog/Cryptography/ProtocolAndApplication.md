---
title: 密码协议与应用
tags:
  - 密码学
---

# 密码协议与应用

密码协议（Cryptographic Protocol）是在多方之间、按照预定步骤使用密码学原语完成某一安全目标的交互规则。本章在前期对称密码、非对称密码与消息认证的基础上，介绍典型协议（如密钥交换、认证与安全通信）及其在现实中的应用（如 TLS、SSH、VPN）。

## 什么是密码协议

### 定义与目标

**密码协议**通常具备以下特征：

- **多方参与**：两个或多个参与方（人、设备或服务）按顺序执行步骤
- **使用密码学原语**：加密、签名、哈希、MAC、随机数等
- **明确的安全目标**：如保密性、完整性、认证、不可否认性、公平性等

常见协议目标包括：

| 目标         | 含义                                   |
|--------------|----------------------------------------|
| 密钥建立     | 在不安全信道上协商出仅参与方可知的密钥 |
| 实体认证     | 一方或双方向对方证明自己的身份         |
| 消息认证     | 验证消息来自声称的发送方且未被篡改     |
| 不可否认性   | 防止发送方事后否认已发送的消息         |
| 匿名与隐私   | 在不暴露身份的前提下完成交易或通信     |

### 协议与算法的区别

- **密码算法**：如 AES、RSA、SHA-256，定义“如何对数据做一次运算”（加密、签名、哈希等）。
- **密码协议**：定义“谁在何时向谁发送什么、如何用算法处理”，是多轮消息交换与算法组合的规则。

协议若设计不当（如缺少认证、重放防护、随机数复用），即使所用算法安全，整体仍可能被攻击。

## 典型密码协议

### 密钥交换与协商

在不安全信道上，双方需要协商出一个只有他们知道的**共享密钥**，用于后续对称加密或 MAC。

**Diffie-Hellman 密钥交换（DH）**

- 双方公开约定大素数 $p$ 和生成元 $g$。
- Alice 选私钥 $a$，计算 $A = g^a \bmod p$ 发给 Bob；Bob 选私钥 $b$，计算 $B = g^b \bmod p$ 发给 Alice。
- Alice 计算 $K = B^a \bmod p$，Bob 计算 $K = A^b \bmod p$，得到相同的 $K = g^{ab} \bmod p$，作为共享密钥材料。
- 窃听者只有 $g, p, A, B$，在离散对数困难假设下无法算出 $K$。

**注意**：原始 DH 不提供身份认证，易受中间人攻击，实际中应与认证结合（如 TLS 中的 DHE/ECDHE + 证书）。下图中箭头表示双方交换公钥 $A$、$B$ 后各自计算共享密钥 $K$。

```mermaid
flowchart LR
    A["Alice: 选 a, 发 A=g^a"] --> B["Bob: 选 b, 发 B=g^b"]
    B --> A
    A --> K1["Alice: K=B^a"]
    B --> K2["Bob: K=A^b"]
    K1 & K2 --> S["共享密钥 K"]
    style S fill:#e8f5e9
```

### 认证与密钥建立

在建立密钥的同时验证对方身份，可结合：

- **公钥证书**：由 CA 签名的“身份–公钥”绑定，用于 TLS、S/MIME 等。
- **预共享密钥（PSK）**：双方事先共享密钥或口令，用于 WiFi WPA2、部分 TLS 模式等。
- **密钥分发中心（KDC）**：如 Kerberos，由可信第三方为双方生成会话密钥。

### 安全通信协议概览

| 协议/应用   | 主要用途           | 常用密码学组件                     |
|-------------|--------------------|------------------------------------|
| TLS/HTTPS   |  Web 安全、API     | 对称加密、DH/ECDH、证书、HMAC      |
| SSH         | 远程登录与文件传输 | 密钥交换、主机与用户认证、对称加密 |
| IPsec/VPN   | 网络层加密与隧道   | IKE 密钥交换、ESP 加密与认证       |
| PGP/S/MIME  | 邮件加密与签名     | 公钥加密、数字签名、证书           |
| Signal/OTR   | 即时通信端到端加密 | 双棘轮、前向保密                   |

## TLS：Web 安全基石

TLS（Transport Layer Security）是 HTTPS、邮件、即时通讯等应用层协议常用的安全传输层协议，提供机密性、完整性与对服务器（及可选客户端）的认证。

### TLS 1.3 握手简析

TLS 1.3（RFC 9846，取代 RFC 8446）删除了静态 RSA 和静态 DH，密钥交换只保留（EC）DHE 或 PSK；使用（EC）DHE 时默认具备前向保密。完整证书握手如下：

1. **ClientHello**：客户端发送 `supported_versions`、`key_share`（X25519 或 X25519MLKEM768 等）、`signature_algorithms`、SNI 和随机数。
2. **ServerHello**：服务端选定版本、密码套件和自己的 `key_share`。
3. **EncryptedExtensions**：此后所有握手消息都在握手密钥保护下发送。
4. **Certificate / CertificateVerify**：服务端发送证书链，并用叶证书私钥签署握手记录摘要。
5. **Finished（服务端）**：用握手密钥对转录哈希做 MAC。
6. **Finished（客户端）**：客户端验证服务端 Finished 后，回送自己的 Finished。
7. **应用数据**：双方用应用密钥保护记录层。

```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 服务器
    C->>S: ClientHello (key_share, sig_algs, SNI)
    S->>C: ServerHello (key_share, cipher_suite)
    Note over C,S: 各自用 ECDHE/KEM 算出共享秘密
    S->>C: EncryptedExtensions
    S->>C: Certificate
    S->>C: CertificateVerify
    S->>C: Finished
    C->>S: Finished
    C->>S: Application Data (AEAD)
    S->>C: Application Data (AEAD)
```

**密钥计划：**

TLS 1.3 不直接使用 ECDHE/KEM 的输出，而是把它作为 HKDF 的输入，逐层派生：

$$
\begin{aligned}
&\text{Early Secret} &&= \text{HKDF-Extract}(0,\ \text{PSK})\\
&\text{Handshake Secret} &&= \text{HKDF-Extract}(\text{Derived(Early)},\ \text{DHE})\\
&\text{Master Secret} &&= \text{HKDF-Extract}(\text{Derived(Handshake)},\ 0)
\end{aligned}
$$

每个阶段的密钥再用

$$
\text{HKDF-Expand-Label}(\text{Secret},\ \text{Label},\ \text{TranscriptHash},\ \text{Length})
$$

派生出客户端/服务端握手密钥、应用密钥和 IV。这里的 Context 在派生握手/应用流量密钥时是转录哈希，派生 key/iv 时为空。

**记录层：**

每条记录用 AEAD 加密，nonce 由

$$
\mathrm{nonce}=\mathrm{IV}\oplus\mathrm{seq},
$$

其中 `seq` 是 64 位序号，每发一条记录递增。接收方用同一序号还原 nonce，因此同一密钥下不会重复使用 nonce。

**转录哈希：**

从 ClientHello 到 Finished 的所有握手消息都进入 transcript hash，CertificateVerify 和 Finished 都覆盖它。这样任何一条握手消息被篡改，后续的签名或 MAC 校验都会失败。

### 重要概念

- **前向保密（Forward Secrecy）**：使用 DHE 或 ECDHE 时，会话密钥不依赖服务器长期私钥，即使日后私钥泄露，过去的会话仍不可解密。
- **证书链与 CA**：浏览器信任的根 CA 签发中间 CA，中间 CA 再签发站点证书；客户端逐级验证直至信任的根。
- **HSTS**：通过 HTTP 头强制浏览器仅用 HTTPS 访问，降低协议降级与中间人劫持风险。

**TLS 与后量子：**

TLS 1.3 已支持与后量子密钥封装（如 NIST 标准 ML-KEM）结合使用（混合模式：传统 ECDH + PQC KEM），部分浏览器与密码库正在逐步支持；未来将向“纯 PQC”或“PQC 优先”演进。详见[现代密码学发展](ModernCryptography.md)。

## SSH：安全远程访问

SSH（Secure Shell）用于远程登录、文件传输（SCP/SFTP）和隧道，默认基于 TCP 22 端口。

### 工作流程概览

1. **版本协商**：客户端与服务器交换 SSH 协议版本。
2. **算法协商**：双方各自列出支持的 KEX、主机密钥、加密、MAC 算法，按客户端顺序取第一个共同项。
3. **密钥交换**：常用 `curve25519-sha256`、`diffie-hellman-group14-sha256`；OpenSSH 9.x 起还支持 `sntrup761x25519-sha512` 这类“传统 ECDH + 后量子 KEM”的混合组。
4. **主机密钥验证**：客户端用 `known_hosts` 中缓存的主机公钥核对服务器身份；首次连接时要求用户确认指纹，防止中间人。
5. **用户认证**：支持口令认证或公钥认证（推荐公钥，可配合口令保护私钥）。
6. **会话**：后续流量使用协商出的对称密钥加密与 MAC（或 AEAD）保护。

**会话密钥派生：**

SSH 先由 KEX 得到共享秘密 $K$，再计算

$$
H=\mathrm{Hash}(V_C\Vert V_S\Vert I_C\Vert I_S\Vert K_S\Vert e\Vert f\Vert K),
$$

其中 $V_C,V_S$ 是版本串，$I_C,I_S$ 是双方 KEXINIT 载荷，$K_S$ 是服务器主机公钥，$e,f$ 是双方 KEX 公钥。加密密钥、IV、MAC 密钥都从 $H$（及后续哈希）派生，且两个方向使用不同的密钥。

### 公钥认证

- 用户本地生成密钥对，将公钥放入服务器 `~/.ssh/authorized_keys`。
- 登录时服务器用该公钥挑战，用户用私钥应答，证明身份而不暴露私钥。
- 服务器只保存公钥，私钥始终留在客户端；推荐给私钥加口令，或使用硬件令牌/`ssh-agent`。

## IPsec 与 VPN

IPsec 在网络层保护 IP 包，常用于站点到站点 VPN 和远程接入。

- **IKEv2**：第一阶段建立 IKE_SA（用 DH 协商密钥并认证对端），第二阶段建立 CHILD_SA（实际保护数据的 ESP/AH 安全联盟）。
- **ESP**：提供加密与可选认证，支持传输模式（保护上层载荷）和隧道模式（整个 IP 包再封装，常用于 VPN）。
- **AH**：只提供完整性与认证，不加密，实际部署较少。
- **WireGuard**：更轻量的现代 VPN，使用 Noise_IK 握手、Curve25519、ChaCha20-Poly1305 和 BLAKE2s，配置简单、性能好。

## 协议设计中的常见陷阱

- **缺少认证**：仅做密钥交换而不验证身份，易遭中间人攻击。
- **重放攻击**：旧消息被再次注入；应对措施包括时间戳、nonce、序列号等。
- **随机数质量**：弱随机数会导致密钥或 nonce 可预测，进而破坏协议安全。
- **降级攻击**：攻击者迫使双方使用弱算法；应对措施包括禁止弱套件、使用 TLS 1.2+ 等。

## 小结

密码协议把对称/非对称密码与消息认证组合成多步交互，实现密钥建立、认证与安全通信。TLS 与 SSH 是日常中最常见的两类协议；理解其大致流程与“认证 + 密钥交换 + 加密/MAC”的结构，有助于在应用中正确配置与排查问题。后续可结合[比特币体系](Bitcoin.md)与[消息认证与哈希函数](HashAndMAC.md)进一步理解协议在区块链与完整性校验中的用法；TLS/SSH 与后量子算法的结合正在推进，参见[现代密码学发展](ModernCryptography.md)。

---

## 参考资料

- [RFC 8446 - TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446)
- [RFC 4251 - SSH 架构](https://www.rfc-editor.org/rfc/rfc4251)
- [Wikipedia: Diffie–Hellman key exchange](https://en.wikipedia.org/wiki/Diffie%E2%80%93Hellman_key_exchange)

**本文作者：** [<span class="author-avatar-wrapper"><img class="author-avatar" src="https://s1.imagehub.cc/images/2025/12/06/28380affd86b014a6dcaf082fcc97064.png" width="28" height="28" alt="Wcowin" /><span class="author-name-popover">王科文</span></span>](https://github.com/Wcowin)

**版权声明：**

Wcowin原创 未经允许不得擅自转载 否则一律追究责任
