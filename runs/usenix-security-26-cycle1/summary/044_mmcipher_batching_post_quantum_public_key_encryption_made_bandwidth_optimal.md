## 总体概括

这篇文章的大致领域是 post-quantum cryptography 中的 multi-message multi-recipient Public Key Encryption/KEM，即在一次广播中向多个独立接收者发送多个独立消息或封装密钥。

它要解决的问题是：已有 post-quantum mmPKE 要么只能批处理连续相同消息、会泄露 message vector 结构，要么退化为逐个加密；而后量子 PKE/KEM 的 ciphertext 通常显著大于 plaintext，使多接收者场景的带宽成本成为瓶颈（来源：Figure 1，正文 Section 1）。

研究动机来自 secure group communication、MLS/SGM、Bluetooth mesh messaging、confidential transactions 等场景。这些场景需要同时降低发送方计算成本和公告板/链上 ciphertext 大小，并且要求 full CPA security，即不仅保护消息语义，也不能泄露哪些接收者收到相同消息（来源：正文，Section 1）。

作者的核心方法是提出 `extended reproducible PKE (XR-PKE)`，在传统 reproducible PKE 的 reproduction 机制中加入 `hint`，并定义给定 hints 后仍安全的 `IND-ATK^XR` 安全模型；随后基于标准 `MLWE` 和 `Matrix Hint-MLWE` 构造 lattice-based XR-PKE/XR-KEM，再通过 generic compiler 得到 `mmCipher-PKE` 和 `mmCipher-KEM`（来源：Figure 3、Figure 4、Figure 5、Figure 6）。

重要成果包括：在 `N = 1024`、每个 message/key 为 256 bits 的设置下，`mmCipher-KEM` 的 ciphertext 为 33/34/35 KB，对应 128/192/256-bit PQ security，相比 CPA-secure Kyber/ML-KEM baseline 的 768/1088/1568 KB，带宽改进为 23.1×/31.6×/44.7×；`mmCipher-PKE` 的 ciphertext 为 65/66/67 KB，改进为 11.8×/16.4×/23.3×（来源：Table 1）。同一设置下，`mmCipher-KEM` ciphertext 只比 plaintext optimal size 大 4% 到 9%，并且 encryption/encapsulation 计算成本降低约 3× 到 5×（来源：正文 Section 1.1，Figure 7，Figure 8）。

## 1. Introduction

论文首先说明 PKE/KEM 是 Zoom、Signal、WhatsApp 等安全通信系统的基础，而向 post-quantum cryptography 迁移后，Kyber/ML-KEM 等 lattice-based 方案的 ciphertext 更大，因此在 `N >= 10` 这样的中等多接收者场景中，减少通信成本已经具有实际意义（来源：正文，Section 1）。

作者定义并解释 `mmPKE`：输入 `N` 个 public keys 和 `N` 个 messages，输出一个 multi-recipient ciphertext，任何第三方可从中提取每个接收者的 individual ciphertext。其安全目标比普通 PKE 更强，因为 adversary 可能控制部分接收者，仍不能学习其他接收者的 message，也不能从 ciphertext 中推断 message vector 结构（来源：正文，Section 1）。

论文指出已有 post-quantum mmPKE [6] 只能批处理连续相同消息，因此会泄露哪些相邻消息相同；当消息独立时，其效率接近逐个使用 Kyber/ML-KEM 加密。相比之下，本文方案能批处理所有消息且不泄露结构（来源：Figure 1）。

### 1.1 Contribution

第一项贡献是提出 `XR-PKE` 及从 XR-PKE 到 mmPKE 的 generic construction。XR-PKE 在 reproduction algorithm 中引入 `hint`，并提供 `HintGen`，安全模型要求 adversary 即使拿到与 challenge ciphertext 相关的 hints，也不能破坏 semantic security（来源：Figure 3，Figure 4）。

第二项贡献是给出第一个基于标准 `MLWE` 的 full CPA-secure lattice-based mmPKE/mmKEM，即 `mmCipher-PKE` 和 `mmCipher-KEM`。作者利用 lattice decryption error 作为 hint，并通过 `Matrix Hint-MLWE` 分析 hints 对 MLWE security 的影响；同时将 Matrix Hint-MLWE 推广到 non-square matrix 情形，并补充 prior reduction 中缺失的 sampleability condition（来源：正文 Section 1.1，Theorem 5.2）。

第三项贡献是实现和评测。对 `N = 1024`，`mmCipher-KEM` 在 128/192/256-bit security 下 ciphertext size 为 33/34/35 KB，encryption/encapsulation time 为 12/16/17 ms；`mmCipher-PKE` 为 65/66/67 KB，time 为 13/16/18 ms；baseline Kyber/ML-KEM 为 768/1088/1568 KB，time 为 36/58/87 ms（来源：Table 1）。

第四项贡献是给出去除 `KOSK assumption` 的 NIZK compiler，以及将 CPA-secure mmPKE 转换为 adaptive corruption/CCA secure mmPKE 的 generic construction（来源：Remark 4.5，Appendix B，Appendix D）。

## 2. Technical Overview

本节以高层方式解释 mmCipher 的技术路线。传统 reproducible PKE 要求使用相同 randomness 时，能够把一个 ciphertext 复现为另一个 public key/message 下的 ciphertext；这在 ElGamal 等 discrete-log-based encryption 中自然成立，但在 lattice-based PKE 中不可直接成立，因为 ciphertext 中的 fresh noise/error 对安全性必要，不能完全复用（来源：正文，Section 2）。

作者将 encryption 拆成 public-key-independent ciphertext `ct0` 和 public-key-dependent ciphertext `ct_i`。mmCipher 只复用生成 `ct0` 的 randomness `r0`，而每个接收者仍有自己的 fresh dependent randomness `r̂_i`。为使安全归约能够“复现” ciphertext，XR-PKE 增加 hint：在 lattice instantiation 中，hint 是解密误差形式的信息，用于从已有 ciphertext 复现新接收者的 key-dependent ciphertext（来源：正文，Section 2）。

对 lattice-based XR-PKE，作者从 Kyber-like 结构出发：public parameter 是随机矩阵 `A`，public key 形如 `b = A^T s + e`，ciphertext 包含 key-independent part `c = Ar + e_u` 和 key-dependent part。解密误差 `h` 可由 recipient secret key、复用 randomness 和 fresh error 计算，并用于 reproduction（来源：正文，Section 2）。

安全难点是 hints 泄露了关于 reused randomness 的线性信息。作者用 `Matrix Hint-MLWE` 描述这种泄露，并选择 discrete Gaussian distributions `D_{σ0}`、`D_{σ1}` 来满足从 standard MLWE 到 Matrix Hint-MLWE 的 reduction 条件（来源：正文，Section 2，Theorem 5.2）。

## 3. Preliminaries

本节给出符号、MLWE 问题和 mmPKE 定义，为后续 XR-PKE compiler 和 lattice instantiation 提供形式基础。

### 3.1 Notation

论文定义 security parameter `λ`、recipient index set、ring `R_q = Z_q[X]/(X^d + 1)`、bounded polynomial set `S_ν`、uniform distribution `U(S)`、negligible functions、rounding notation、vector/matrix norm，以及 polynomial/vector/matrix 到 negacyclic matrix 的映射 `Γ(·)`（来源：正文，Section 3.1）。

### 3.2 Lattice Preliminaries

论文定义标准 `MLWE` problem：给定随机矩阵 `A`，区分 `(A, [I_m | A]r)` 和 `(A, u)`，其中 secret/error vector `r` 来自分布 `χ`，`u` 为均匀随机。后续 XR-PKE 和 Matrix Hint-MLWE 的安全性都归约到该问题或其变体（来源：Definition 3.1）。

### 3.3 Multi-Message Multi-Recipient Public Key Encryption

作者形式化 decomposable mmPKE，包括 `mmSetup`、`mmKGen`、`mmEnc`、`mmExt`、`mmDec`。`mmEnc` 输出由 `ct0` 和每个接收者的 `ct_i` 组成的 multi-recipient ciphertext；`mmExt` 根据 index 提取 individual ciphertext（来源：正文，Section 3.3）。

安全模型采用 `mmIND-CPA^KOSK`，允许 adversary 控制部分 public keys/messages，并要求其不能区分 honest recipients 的 challenge message vector。该模型显式保护 full CPA security，而不要求两个 challenge vectors 具有相同结构（来源：Figure 2）。

## 4. Extended Reproducible Public Key Encryption

本节定义 `XR-PKE`。与普通 PKE 相比，XR-PKE 的 ciphertext 分为 `Enci` 生成的 key-independent part 和 `Encd` 生成的 key-dependent part，并额外提供 `HintGen` 和 `Rep`。`HintGen` 输入复用 randomness `r0`、一组 public-private key pairs 和 dependent randomness，输出 hints；`Rep` 使用原 ciphertext、新 message、新 key pair 和对应 hint 复现新 ciphertext（来源：Definition 4.1）。

XR-PKE 的 extended reproducibility game 要求：给定一个 ciphertext 和 `N` 个新 key/message/randomness，`Rep` 生成的 ciphertext 与直接 `Enc` 生成的 ciphertext 完全一致（来源：Figure 3）。

安全模型 `IND-ATK^XR` 覆盖 CPA 和 CCA：adversary 先得到 challenge ciphertext，再提交 `N` 个 key pairs 查询 hints，最后仍不能区分 challenge bit。这个模型刻画了 hints 对 ciphertext semantic security 的影响（来源：Figure 4）。

### 4.1 Generic Construction of mmPKE from XR-PKE

作者给出 `Comp_mmPKE[PKE]` compiler：`mmSetup/mmKGen/mmDec` 基本继承 XR-PKE；`mmEnc` 先生成一次 `ct0 = Enci(pp; r0)`，然后对每个 recipient 生成 `ct_i = Encd(pp, pk_i, m_i; r0, r̂_i)`；`mmExt` 仅取出共享 `ct0` 与对应的 `ct_i`（来源：Figure 5）。

Theorem 4.4 说明：若底层 XR-PKE 是 `IND-ATK^XR secure` 且满足 extended reproducibility，则 compiler 输出的 mmPKE 是 `mmIND-ATK^KOSK secure`（来源：Theorem 4.4）。

Remark 4.5 进一步说明可用 multi-proof extractable NIZK 去除 KOSK assumption；完整 construction 和 proof 放在 Appendix B（来源：Remark 4.5）。

## 5. Lattice-Based XR-PKE

本节给出 lattice-based XR-PKE。整体思路是把 decryption error 作为 hint，使 reproduction 成立；同时用 refined Matrix Hint-MLWE 证明 hints 不会破坏安全性（来源：正文，Section 5）。

### 5.1 Refined Matrix Hint-MLWE Assumption

作者定义 generalized `Matrix Hint-MLWE`：给定 hint `h = Rr + y`，其中 `R` 可由 adversary 选择、`r` 是 MLWE secret、`y` 是 Gaussian mask，要求 `[I | A]r` 仍与 uniform 难以区分。与 prior work 相比，本文允许 `R` 是 non-square matrix（来源：Definition 5.1）。

Theorem 5.2 给出从 standard MLWE 到 Matrix Hint-MLWE 的 refined reduction，并显式列出 sampleability condition 和 convolution condition。作者指出这是 prior Matrix Hint-MLWE parameter instantiation 中缺失的条件（来源：Theorem 5.2）。

在 XR-PKE instantiation 中，hint matrix `R` 由每个 recipient 的 secret key `(s_i, e_i)` 构成，hint 形式对应解密误差的线性项加 Gaussian mask。作者给出 `R` 的 norm bound `B = l(m+n)(dν)^2`，并据此选择参数（来源：正文，Section 5.1）。

### 5.2 Construction of XR-PKE

Construction 5.3 给出 lattice-based XR-PKE。`Setup` 采样 `A ∈ R_q^{m×n}`；`KGen` 采样 bounded secret `(s,e)` 并设 `b = A^T s + e`；`Enci` 生成 `c = Ar + e_u`；`Encd` 生成 key-dependent ciphertext `u`，并进行 bit-dropping compression；`Dec` 用 secret `s` 从 `(c,u)` 恢复 message（来源：Figure 6）。

`HintGen` 对每个 recipient 计算 `h_i = <r, e_i> - <e_u, s_i> + y_i`；`Rep` 使用 `h_i` 和新 public/private key 复现 key-dependent ciphertext。Theorem 5.4 证明该 construction 满足 extended reproducibility（来源：Figure 6，Theorem 5.4）。

Correctness 由 decryption error 的 infinity norm bound 控制，作者在参数选择中令 correctness failure probability `ζ <= 2^-128`（来源：Theorem 5.5，Table 3）。

Security 方面，Theorem 5.6 说明 Construction 5.3 在 `MLWE` 和 `Matrix Hint-MLWE` assumption 下满足 `IND-CPA^XR security`（来源：Theorem 5.6）。

Remark 5.7 指出通过 reconciliation mechanism 可得到 lattice-based XR-KEM/mmKEM，并将 key-dependent ciphertext 压缩到 encapsulated key 长度，例如 256 bits，从而实现 asymptotically bandwidth-optimal mmKEM（来源：Remark 5.7）。

### 5.3 Parameter Setting

作者给出 128/192/256-bit security 的参数。三组参数均取 `N = 2^10`、`d = 256`、`log q = 25`；`m,n` 分别为 `(4,4)`、`(7,7)`、`(9,9)`；private key bound `ν = 1`，128-bit 使用 ternary support `ν̄ = 3`，192/256-bit 使用 binary support `ν̄ = 2`；compression bits `(d_u,d_v)` 分别为 `(10,2)`、`(11,2)`、`(11,2)`；`σ0 = 15.9`，`σ1` 分别约为 `368459`、`488797`、`554941`（来源：Table 3）。

参数选择目标包括：`MLWE` hardness 达到 128/192/256-bit；`Matrix Hint-MLWE` 经 reduction 后仍满足对应安全级别；correctness failure probability `ζ <= 2^-128`。作者使用 Lattice Estimator，并以 root Hermite factor 约 `1.0045/1.0029/1.0023` 对应 128/192/256-bit security（来源：正文，Section 5.3）。

理论比较显示，mmCipher-KEM 相对 Kyber512/Kyber768/Kyber1024 的 asymptotic compactness improvement 为 `24×/34×/49×`，mmCipher-PKE 为 `12×/17×/24.5×`（来源：正文，Section 5.3）。

## 6. Implementations and Benchmarks

作者实现了 portable C 版本的 `mmCipher-PKE` 和 `mmCipher-KEM`，baseline 是 CPA-secure Kyber/ML-KEM reference C implementation，参数为 ML-KEM-512/768/1024，对应 128/192/256-bit security。测试平台是 AMD Ryzen 7 4850U Linux laptop，3.3 GHz，overclocking disabled，运行 1000 次取平均 timing（来源：正文，Section 6）。

主要 bandwidth 结果是：对 `N = 1024`，`mmCipher-KEM` 在 128/192/256-bit security 下每 recipient ciphertext 约 33/34/35 bytes，接近 32-byte plaintext optimal size；`mmCipher-PKE` 约 65/66/67 bytes；而 ML-KEM baseline 为 768/1088/1568 bytes per recipient（来源：Figure 7，Table 1）。

计算性能方面，`N = 1024` 时，`mmCipher-KEM-128/192/256` 相对对应 ML-KEM encapsulation 约快 `3.61×/4.86×/5.25×`，`mmCipher-PKE-128/192/256` 约快 `2.78×/3.56×/2.86×`；当 `N >= 4` 时，mmCipher 已快于 baseline（来源：Figure 8，正文 Section 6）。

作者解释性能收益来自 amortization：生成 key-independent ciphertext 是最昂贵操作，而 mmCipher 将该成本在所有 recipients 上共享（来源：正文，Section 6）。

## Ethical Considerations

作者认为该工作提升 post-quantum multi-recipient encryption 的效率，有利于大规模安全通信和隐私保护，但也承认更强加密能力具有 dual-use 风险，可能被用于隐藏恶意活动（来源：正文，Ethical Considerations）。

实验只使用 synthetic data，在 isolated environments 中进行，没有接触真实用户、外部系统或生产网络。作者认为发布该工作有助于 cryptographic design 的透明性和 post-quantum secure system development（来源：正文，Ethical Considerations）。

## Open Science

作者提供 artifact，包含 self-contained Python 和 portable C implementations、用于生成 benchmarks 的代码、基于 LaZer Library 的 ZK proof experiments，以及 security parameter selection 和 decryption failure probability 计算脚本（来源：正文，Open Science）。

## A. Construction of XR-KEM

Appendix A 给出 lattice-based `XR-KEM`。它使用 reconciliation mechanism，将 key-dependent ciphertext 压缩为辅助恢复 shared key 的短值；其 `Setup`、`KGen`、`Enci` 和 `HintGen` 与 Construction 5.3 相同（来源：Figure 9）。

XR-KEM 的 `Encap` 输出 ciphertext 和 key；`Decap` 通过 `rec` 函数从 ciphertext 和 secret key 恢复 key。作者说明 extended reproducibility 与 XR-PKE 类似，security proof 也基本沿用 XR-PKE，只是 encapsulated key 在 `(Matrix Hint-)MLWE` assumption 下统计上接近随机（来源：Appendix A）。

Correctness 由 reconciliation error bound 控制，Theorem A.2 给出 decapsulation failure probability `ζ` 的表达式；参数选择使其满足目标 failure bound（来源：Theorem A.2，Table 3）。

## B. Removing the KOSK Assumption

Appendix B 给出去除 `KOSK assumption` 的 compiler。核心思想是让每个 public key 携带一个 NIZK proof，证明存在对应 secret key，即 relation `R_Π = {(pk; sk) | (pk, sk) ∈ K}`；`mmEnc` 在为某个 public key 生成 ciphertext 前验证该 proof（来源：Figure 10）。

Theorem B.2 说明：如果输入 mmPKE 是 `mmIND-ATK^KOSK secure`，且 NIZK 满足 correctness、multi-proof extractability 和 zero knowledge，则 compiler 输出的 mmPKE 是不依赖 KOSK 的 `mmIND-ATK secure`（来源：Theorem B.2）。

Remark B.3 说明实际部署中可将 public-key proof 的生成与验证放在 recipient registration 阶段，并委托 server 验证，因此不会增加每次 encryption 的 bandwidth 和 computation 成本（来源：Remark B.3）。

### B.1 NIZK Instantiations in KOSK Compiler

作者建议使用 Schnorr-like lattice-based protocols，证明 private key `(s_i,e_i)` 满足 `|| (s_i,e_i) ||_∞ <= 1` 以及线性关系 `A^T s_i + e_i = b_i`。为获得 multi-proof extractability，可应用 Katsumata Transform；实现评估使用 LaZer library 中的 LNP22 作为 proof-of-concept（来源：正文，Appendix B.1）。

NIZK proof 实验结果显示：`mmCipher-128` proof size 为 26,473 B，proof generation 0.078 s，verification 0.040 s；`mmCipher-192` 为 25,261 B、0.075 s、0.042 s；`mmCipher-256` 为 28,022 B、0.105 s、0.056 s。作者指出 proofs 未针对大小或安全级别优化，但均小于 30 KB，且只需一次性验证（来源：Table 4）。

## C. Implementation and Benchmarking Details

Appendix C 详细说明实现细节。mmCipher 面向大量 recipients 的 unique messages/shared secrets batch encryption；参数支持 `2^10` recipients，并使用较大的 modulus `q = 2^25 - 2^12 + 1`，因此 NTT 在 32-bit elements 上运行，而 Kyber 的 `q = 3329` 使用 16-bit elements（来源：正文，Appendix C）。

实现使用 SHAKE XOF；128-bit security 使用 SHAKE-128，192/256-bit security 的其他 samplers 和 hashes 使用 SHAKE-256。secret keys 来自 narrow uniform distribution，而非 ML-KEM 的 Centered Binomial Distribution；128-bit ternary sampler 的 rejection rate 约为 `1 - 243/256 ≈ 5%`（来源：正文，Appendix C）。

ephemeral randomness 来自 discrete Gaussian distributions `D_{σ0}` 和 `D_{σ1}`；实现中固定 `σ0 = 15.90`，`σ1 = 368459.34/488797.36/554941.07`，分别支持 128/192/256-bit security 且最多 `2^10` recipients（来源：正文，Appendix C）。

其他操作 cycle counts 显示：`mmSetup()` 为 188,755/543,640/916,016 cycles；`mmKGen()` 为 58,815/78,383/106,504；`mmDec()` 为 43,511/68,072/85,872；`mmDecap()` 为 43,246/67,705/85,323。对应 ML-KEM KeyGen 为 99,145/170,323/262,044 cycles，ML-KEM Decaps 为 168,358/259,511/372,644 cycles（来源：Table 5）。

Appendix C 还指出，对 `N = 1024`，mmCipher public key sizes 相比 baseline 多 2.4/4.3/5.5 KB，individual ciphertext 相比 baseline 多 0.5/1.4/1.6 KB；这些额外成本是一次性或每接收者局部成本，作者认为对目标用例影响较小（来源：正文，Appendix C）。

## D. Our Adaptively Secure mmPKE

Appendix D 给出从 CPA-secure mmPKE 到 adaptively secure mmPKE 的 generic construction。作者将 Naor-Yung paradigm 推广到 mmPKE：为每个 recipient 生成两份 key-dependent ciphertext，并用 NIZK proof 证明二者加密同一 message；同时通过共享一个 key-independent ciphertext 来减少传统 double encryption 的开销（来源：Figure 11，Appendix D）。

Construction D.1 输出 `mmIND-CCA^Cor secure` mmPKE。其 key generation 生成两组 public/private keys；encryption 随机选择 bit `β_i`，对两组 public keys 交叉生成 ciphertext，并附加 NIZK proof；decryption 用 secret key 中的选择 bit 提取对应 ciphertext（来源：Figure 11）。

Remark D.2 指出，如果去掉 NIZK component，可得到 adaptive corruption compiler，相当于把 double encryption technique 推广到 mmPKE setting（来源：Remark D.2）。