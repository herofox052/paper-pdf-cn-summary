## 总体概括

这篇文章的大致领域是 post-quantum cryptography (PQC) 迁移中的 hybrid cryptographic combiners，具体聚焦 authenticated key encapsulation mechanisms (AKEMs) 的 confidentiality、authenticity 与 sender deniability。

它要解决的问题是：现有从 classical protocol 迁移到 post-quantum protocol 的方案通常采用 hybrid 设计，但可能丢失 deniability。典型例子是 X3DH 具有 deniability，而 PQXDH 因 ephemeral key 上的签名牺牲了 deniability；Apple iMessage 的 PQ3 分析也明确不把 deniability 作为目标（来源：正文，Section 1）。

研究动机是：PQC 标准化只是迁移的开始，真实系统需要长期 hybrid deployment 来同时抵御 classical assumption 被量子计算破坏、以及 post-quantum assumption 或实现被新密码分析破坏的风险；同时 secure messaging 等场景仍需要 sender 可以否认自己发送过特定 ciphertext（来源：正文，Section 1.1-1.2）。

作者的核心方法有两条：第一，给出一个 black-box generic AKEM combiner，它能在 confidentiality 和 authenticity 上满足“只要一个底层 AKEM 安全则组合安全”的 hybrid 目标，但 deniability 需要两个底层 AKEM 都 deniable；第二，提出非 black-box 的 S HADOWFAX，把 classical NIKE、post-quantum KEM、post-quantum ring signature、symmetric encryption 和 split-key PRFs 交织起来，使 deniability 在 dishonest receiver 与 honest receiver 两种模型下都可证明（来源：Figure 8；Figure 9；正文，Section 3-4）。

重要成果包括：S HADOWFAX 达到 Ins-CCA confidentiality、Out-Aut authenticity、HR-Den 与 DR-Den deniability，并同时依赖 pre-Q 与 post-Q assumptions；标准化组件实例 X25519 + ML–KEM + G ANDALF[FALCON,FALCON] 的 public key 为 1,728 bytes、ciphertext 为 2,076 bytes；更紧凑的 X25519 + BAT + G ANDALF[A NTRAG,M ITAKA] 为 public key 1,449 bytes、ciphertext 1,781 bytes（来源：Table 3）。在 Apple M1 Pro Firestorm core 3GHz 上，标准化组件 S HADOWFAX 的 Gen/Enc/Dec 分别为 12,569/1,792/674 kcycles，即 4.18/0.59/0.22 ms（来源：Table 4）。

## 1. Introduction

论文从 PQC 迁移的现实问题出发：NIST 已选择并发布若干 post-quantum 标准，但将大量协议迁移到 PQC 预计会持续很长时间。X3DH 已演化到 PQXDH，Apple iMessage 使用 PQ3，TLS 也出现了 post-quantum KEM-based 更新；这些系统性迁移通常带来更大的 keys/ciphertexts，并且可能丢失 deniability（来源：正文，Section 1）。

作者强调 hybrid approach 的必要性：pre-Q classical schemes 有长期分析积累，post-Q schemes 相对较新；ANSSI 与 BSI 都建议或要求量子安全方法与 classical 方法 hybrid 使用（来源：正文，Section 1）。

### 1.1 Combiners

这一节定义 combiner/hybrid scheme 的目标：组合两个组件，使得只要至少一个组件保持安全，整体就安全。传统 generic combiner 往往针对某个 security notion 做二元安全组合，例如 PRG 输出 XOR，或 KEM 用 `H(k1,k2,c1,c2)` 合成 shared key（来源：正文，Section 1.1）。

作者认为，PQC 迁移的主要目标不是抽象 security notion 的最强 generic combiner，而是 assumption failure risk mitigation。因此他们提出更贴近迁移目标的形式：`Assumption_pre-Q ∨ Assumption_post-Q => Π`，即只要 classical 或 post-quantum assumption 中有一个未被攻破，协议安全就成立（来源：正文，Section 1.1）。

### 1.2 AKEM

AKEM 与 KEM 接口类似，但 encapsulation 需要 sender secret key 来证明 sender authenticity，decapsulation 用 sender public key 验证身份，因此同时包含 confidentiality 与 authenticity。AKEM 已进入 HPKE 标准语境，也和 signcryption、split-KEM、secure messaging 有关（来源：正文，Section 1.2）。

本节指出 deniability 是若干 AKEM construction 的重要性质：sender 即使能被 receiver 验证，也应能 plausibly deny 发送过某个 ciphertext。已有 classical 与 post-quantum AKEM，但作者声称此前没有 known hybrid AKEM，因此提出核心问题：“Can hybrid AKEMs efficiently preserve deniability?”（来源：正文，Section 1.2）。

### 1.3 Technical Overview

本节概述 AKEM 的三类目标：confidentiality、authenticity 和 sender deniability。Deniability 通过 simulator `Sim` 定义：模拟出的 `(c,k)` 应与真实 `Enc` 输出不可区分。Dishonest receiver 模型中 simulator 得到 receiver secret key；honest receiver 模型中 simulator 只得到 public material（来源：正文，Section 1.3）。

#### 1.3.1 Black-Box Construction

作者先讨论自然的 parallel KEM/AKEM combiner：分别运行两个 AKEM，ciphertext 为 `(c1,c2)`，key 为包含两个 shared keys、sender/receiver public keys 与 ciphertext 的 hash/KDF 输出。加入 public keys 是为了满足 strong insider CCA security（来源：正文，Section 1.3.1；Figure 8）。

该 black-box construction 的结果是：confidentiality 与 authenticity 只需一个底层 AKEM 满足相应安全性；但 deniability 只能在两个底层 AKEM 都 deniable 时证明。原因是 simulator 必须同时模拟两个 ciphertext components，如果某个底层 AKEM 没有 deniability，就存在区分真实与模拟输出的 adversary（来源：正文，Section 1.3.1；Theorem 2-5）。

#### 1.3.2 S HADOWFAX

S HADOWFAX 的 post-quantum component 使用 post-quantum KEM、post-quantum ring signature、symmetric encryption 与 PRF/KDF。KEM 对 receiver public key encapsulate 得到 `kct` 和 KEM key；sender 用 ring signature 对 `(kct, receiver KEM public key)` 签名，ring 包含 sender 与 receiver 的 signing public keys。Ring signature 的 anonymity 支撑 dishonest receiver deniability（来源：Figure 1；正文，Section 1.3.2）。

为了处理 honest receiver deniability，signature 不公开暴露，而是用由 KEM key 派生的 symmetric key 加密，因为公开可验证 signature 会让 adversary 在 receiver honest 时推断 signature 来自 sender。S HADOWFAX 进一步加入 classical NIKE：ephemeral NIKE 提供 confidentiality，static NIKE 提供 implicit authentication，并把 NIKE-derived keys 与 KEM-derived keys 一起输入 KDF，使 confidentiality、authenticity 与 honest receiver deniability 都具有 hybrid assumption 保障（来源：Figure 1；正文，Section 1.3.2）。

### 1.4 Contributions

论文贡献分三类。第一，black-box construction：组合两个 AKEM，证明 confidentiality/authenticity 满足 combiner 风格安全，但 deniability 需要两个底层方案都 deniable（来源：正文，Section 1.4；Figure 8）。

第二，non-black-box construction：提出 S HADOWFAX，基于 classical NIKE、post-quantum KEM 和 post-quantum ring signature。Dishonest receiver deniability 依赖 NIKE correctness 与 ring signature anonymity；honest receiver deniability 依赖 ephemeral NIKE 或 KEM 中至少一个安全（来源：正文，Section 1.4；Figure 9）。

第三，实现贡献：提供 portable implementations，包括 G ANDALF ring signature、[39] 的 post-quantum AKEM 和 S HADOWFAX。作者报告其 G ANDALF 实现相对 concurrent work key generation 快 1.29×、signing 快 1.63×；标准化组件实例在 Apple M1 Pro 上 encapsulation 约 1.8M cycles、decapsulation 约 675k cycles（来源：正文，Section 1.4；Table 4）。

## 2. Preliminaries

本节给出后续证明所需的 notation、security games 与 cryptographic primitives 定义。论文主要采用 code-based security games，并用 game hopping 与 main difference lemma 进行证明（来源：正文，Section 2）。

### 2.1 Notations

作者定义随机采样、有限集合、算法运行、oracle access、support 等记号。Security games 以 adversary 与 implicit challenger 交互为形式，输出 bit 表示 adversary 是否赢得实验（来源：正文，Section 2.1）。

### 2.2 AKEM

AKEM 定义为 `(Gen, Enc, Dec)`：`Gen` 生成 key pair；`Enc(sks,pkr)` 输出 ciphertext 与 shared key；`Dec(pks,skr,c)` 输出 shared key 或 `⊥`。正确性要求诚实 encapsulation 后 decapsulation 得到相同 key，错误概率记为 `δ_AKEM`（来源：正文，Section 2.2）。

安全性包括 insider CCA confidentiality、outsider CCA confidentiality、outsider authenticity，以及 dishonest receiver deniability / honest receiver deniability。Figure 2-5 分别给出相关 games（来源：Figure 2；Figure 3；Figure 4；Figure 5）。

### 2.3 Pseudorandom Function

论文定义 keyed PRF 与 split-key PRF。Split-key PRF 用于把多个来源的 secret/key material 组合成 pseudorandom output，是 generic construction 与 S HADOWFAX KDF 设计的关键工具（来源：Figure 6；Figure 7；正文，Section 2.3）。

### 2.4 Non-Interactive Key Exchange (NIKE)

NIKE 定义为 `(Stp, Gen, Sdk)`：setup 生成参数，`Gen` 生成 key pair，`Sdk(sk,pk)` 输出 shared key 或 `⊥`。正确性要求双方用各自 secret key 与对方 public key 得到相同 shared key（来源：正文，Section 2.4）。

### 2.5 Key Encapsulation Mechanism

KEM 定义为 `(Gen, Enc, Dec)`：encapsulation 只用 receiver public key 输出 ciphertext 与 shared key，decapsulation 用 secret key 恢复 shared key 或 `⊥`。该 primitive 在 S HADOWFAX 中承担 post-quantum confidentiality source（来源：正文，Section 2.5）。

### 2.6 Ring Signatures

Ring signature 定义为 `(Stp, Gen, Sgn, Ver)`。Signer 在 ring `ρ={pk1,...,pkk}` 中用自己的 secret key 对 message 签名，verification 只确认签名来自 ring 中某个成员，而不暴露具体 signer。S HADOWFAX 需要 ring size 2，即 sender 与 receiver 的 signing keys（来源：正文，Section 2.6；Figure 9）。

### 2.7 Symmetric Encryption

Symmetric encryption 定义为 deterministic `(Enc, Dec)`，要求 perfect correctness。S HADOWFAX 用它加密 ring signature，避免 publicly verifiable signature 破坏 honest receiver deniability（来源：正文，Section 2.7；Section 4）。

## 3. Generic Construction

本节提出 generic deniable AKEM combiner `AKEM[AKEM1, AKEM2, H]`。`Gen` 生成两个 AKEM key pairs 并拼接；`Enc` 分别运行两个 AKEM encapsulations 得到 `(c1,k1)` 与 `(c2,k2)`，ciphertext 为 `(c1,c2)`，最终 key 为 `H(k1,k2,sender public keys,receiver public keys,c)`；`Dec` 对两个 components decapsulate 后用相同 KDF 生成 key（来源：Figure 8）。

正确性方面，如果两个底层 AKEM 的 correctness errors 分别为 `δ1` 和 `δ2`，组合错误不超过 `δ1+δ2`（来源：Lemma 1）。

Confidentiality 方面，Theorem 2 证明只要 `AKEM1` 或 `AKEM2` 之一满足 Ins-CCA，加上 `H` 的 PRF 安全性，组合 AKEM 就满足 Ins-CCA（来源：Theorem 2）。

Authenticity 方面，Theorem 3 证明只要某个底层 AKEM 满足 Out-Aut，并结合该底层的 Out-CCA 与 `H` 的 PRF 安全性，就可得到组合的 Out-Aut。这里额外需要 confidentiality 是因为 adversary 可能复用 encapsulation oracle 产生的 ciphertext component（来源：Theorem 3；正文，Section 3）。

Deniability 方面，Theorem 4 与 Theorem 5 分别说明：DR-Den 和 HR-Den 都需要两个底层 AKEM 都具备相应 deniability，组合 simulator 由两个底层 simulators 组合而来。这一结论说明 black-box combiner 在 deniability 上达不到理想 hybrid 目标（来源：Theorem 4；Theorem 5）。

## 4. Hybrid Construction: S HADOWFAX

本节给出 S HADOWFAX 的 concrete non-black-box AKEM construction。它由 NIKE、KEM、RSig、Sym、两个 split-key PRFs `H1` 与 `H2` 构成，其中 `H1` 有两个输入，`H2` 有六个输入；RSig setup 的最大 ring size 为 2（来源：Figure 9；正文，Section 4）。

在 `Gen` 中，每个用户生成三组 key：NIKE key、KEM key、RSig key。Public key 是三者 public keys 的组合，secret key 是三者 secret keys 的组合（来源：Figure 9）。

在 `Enc` 中，sender 生成 ephemeral NIKE key pair，用 static NIKE 与 receiver public key 得到 authentication-related key `nk`，用 ephemeral NIKE 得到 `nk1||nk2`；同时对 receiver KEM public key 运行 KEM encapsulation 得到 `kct` 与 `kk1||kk2`。Sender 用 RSig 对 message `(kct,kpkr)` 在 ring `{sender signing pk, receiver signing pk}` 上签名，再用 `H1(nk1,kk1)` 派生 symmetric key 加密 signature，最后用 `H2(nk,nk2,kk2,c,sender pk,receiver pk)` 生成 AKEM shared key（来源：Figure 9）。

在 `Dec` 中，receiver 用自己的 NIKE secret key 与 sender static NIKE public key、ephemeral NIKE public key 分别恢复 `nk` 与 `nk1||nk2`，用 KEM secret key decapsulate `kct` 得到 `kk1||kk2`，解密 signature，并验证 ring signature。验证失败返回 `⊥`，成功则计算相同 `H2` output（来源：Figure 9）。

正确性方面，如果 NIKE、KEM、RSig 的 correctness errors 分别为 `δ_NIKE`、`δ_KEM`、`δ_RSig`，且 Sym perfectly correct，则 S HADOWFAX 的 correctness error 不超过三者之和（来源：Lemma 6）。

Confidentiality 方面，Theorem 7 证明 S HADOWFAX 的 Ins-CCA security 可由 ephemeral NIKE 的 CKS security 与 `H1` PRF 安全性，或 KEM 的 IND-CCA security 之一来支撑，再通过 `H2` 的 PRF 安全性得到 hybrid shared key 的 pseudorandomness（来源：Theorem 7）。

Authenticity 方面，Theorem 8 证明 authenticity 可由 static NIKE 的 CKS security 或 RSig 的 UF-CRA1 unforgeability 支撑；同时仍需 KEM IND-CCA 防止 adversary 复用部分 encapsulation output 构造 fresh valid ciphertext（来源：Theorem 8；正文，Section 4）。

Dishonest receiver deniability 方面，Theorem 9 证明 simulator 由于获得 receiver secret key，可以模拟 NIKE 部分；安全性主要归约到 NIKE correctness 与 RSig 的 message-conditioned anonymity (MC-Ano)。作者强调这些性质可用 statistical security arguments 实例化（来源：Theorem 9；正文，Section 4）。

Honest receiver deniability 方面，Theorem 10 证明由于 ring signature 被 symmetric encryption 隐藏，adversary 要验证 signature 必须破坏由 NIKE key 与 KEM key 经 `H1` 派生出的 encryption key。因此 HR-Den 可在 NIKE CKS 或 KEM IND-CPA 至少一个成立时保持，并结合 Sym IND-CPA 与 PRF 安全性完成证明（来源：Theorem 10；Figure 9）。

## 5. Implementation

作者实现了 G ANDALF ring signature、[39] 的 post-quantum AKEM，以及本文的 S HADOWFAX，并提供多个 post-quantum KEM 与 trapdoor sampler 选择。实现目标是 portability、public key/ciphertext compactness，以及在部分实例中使用 standardized components（来源：正文，Section 5）。

实现使用 C 语言。若优化 compactness，作者选择 BAT、A NTRAG、M ITAKA 与最新 NTRU solver；若偏好标准化组件，则选择 ML–KEM 与 FALCON 的 fast Fourier sampler 实现（来源：正文，Section 5；Table 1；Table 2）。

Table 1 给出尺寸：G ANDALF ring signature 的 public key 为 896 bytes，signature 为 1,276 bytes；BAT KEM public key/ciphertext 为 521/473 bytes，ML–KEM 为 800/768 bytes；S HADOWFAX 使用 Curve25519 NIKE public key 32 bytes。S HADOWFAX 最紧凑实例 X25519 + BAT + G ANDALF 的 public key/ciphertext 为 1,449/1,781 bytes；标准化组件实例 X25519 + ML–KEM + G ANDALF[FALCON,FALCON] 为 1,728/2,076 bytes（来源：Table 1）。

Table 2 指定参数集：BAT 使用 `bat-257-512`，ML–KEM 使用 `mlkem-512`，FALCON 使用 `falcon-512`（来源：Table 2）。

### 5.1 Instantiation

Hash/KDF 方面，BAT 自带 BLAKE2b；ML–KEM 的 32-byte shared key 用 shake256 扩展到 64 bytes；ring signature 中用 shake128 将 message hash 到 polynomial；NIKE 使用 SHA3-512；Figure 9 中的 `H1` 与 `H2` 使用 SHA3-256/HMAC-SHA3-256 实例化。`H2` 由三次 HMAC-SHA3-256 调用组成，以符合 split-key PRF 证明结构（来源：正文，Section 5.1；Figure 9）。

Symmetric encryption 使用 AES-128 CTR mode。NIKE 使用 Curve25519 Diffie-Hellman，基于 supercop-20240716 的 ref10 `crypto_scalarmult/curve25519`，raw DH shared secret 再经 SHA3-512 派生 NIKE shared key。Post-quantum KEM 选项包括 ML–KEM 与 BAT（来源：正文，Section 5.1）。

作者还将最新 NTRU solver 集成到 BAT 与 A NTRAG，用于求解相关 NTRU equation，以支持 trapdoor generation（来源：正文，Section 5.1）。

#### 5.1.1 Ring Signature

Ring signature 选择 G ANDALF，因为其在 ring size 2 时 signature size 最小，适合 AKEM construction。作者考虑两种实例：一是 FALCON components，二是 A NTRAG + M ITAKA（来源：正文，Section 5.1.1）。

对 M ITAKA 实现的修改包括：将可在整数上完成的计算拉回整数域，以便使用 FALCON round-3 submission 的 signature compression；这比原 G ANDALF proposal 增加 40 bytes，但得到本工作中所有 G ANDALF 实例 1,276-byte signature，其中包含 24-byte nonce（来源：正文，Section 5；Section 5.1.1；Table 1）。

### 5.2 Performance

Benchmark 环境为 Apple M1 Pro 的 Firestorm core，macOS Sonoma 14.6.1，3GHz；作者为保持 portability，没有使用 dedicated cryptographic extension。程序用 GCC 13.3.0 与 `-O3` 编译（来源：正文，Section 5.2）。

Ring signature 性能方面，作者实现的 G ANDALF[FALCON,FALCON] 为 Gen 12,283 kcycles、Sgn 911 kcycles、Ver 84 kcycles，即 4.04 ms、0.30 ms、0.03 ms；G ANDALF[A NTRAG,M ITAKA] 为 13,441/1,137/85 kcycles，即 4.45/0.38/0.03 ms。对比 Raptor 的 71,420/7,980/505 kcycles，G ANDALF 明显更快（来源：Table 4）。

AKEM 性能方面，DH-AKEM[X25519] 为 Gen/Enc/Dec 227/679/457 kcycles；PQ-AKEM[ML–KEM,G ANDALF[FALCON,FALCON]] 为 13,483/1,337/233 kcycles；S HADOWFAX 标准化组件实例为 12,569/1,792/674 kcycles，即 4.18/0.59/0.22 ms（来源：Table 4）。

作者的性能结论是：ciphertext size 的主要成本来自 post-quantum ring signature，其次是 post-quantum KEM ciphertext；public key size 压力较小，pre-quantum AKEM 部分的额外开销很小。因此，在需要 post-quantum AKEM 的场景中，加入 hybrid component 的尺寸与性能成本相对低，应被优先考虑（来源：正文，Section 5.2；Table 1；Table 4）。

## Ethical Considerations

作者说明该研究关注 cryptographic combiners 与 deniable AKEM 的理论和可行实现。潜在受益者包括需要隐私保护的个人、营利和非营利组织，以及 messaging services 等大规模服务。Deniability 可能被犯罪者滥用来否认参与过 incriminating conversation，但作者认为对社会和个人隐私的收益更大，因此结果应当公开（来源：正文，Ethical Considerations）。

## Open Science

作者提供 portable implementations 作为 artifact，包含 GitHub repository Shadowfax 与 Zenodo archive。Artifact 需要 `gcc`、`make`、`bash`，benchmark 环境包括 Apple M1 Pro Sonoma 14.6.1、GCC 13.3.0、GNU Make 3.81、GNU bash 3.2.57；还在 Apple clang、Ubuntu GCC/clang、Intel MacBook Pro 等环境测试（来源：正文，Open Science）。

作者强调 artifact 目标是展示 compact ring signatures 与 reasonable performance 的可行性，而不是提供针对个人计算设备深度优化的实现；后者需要大量平台相关 assembly、内存/寄存器资源与 instruction scheduling 优化（来源：正文，Open Science）。