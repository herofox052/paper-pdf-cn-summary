## 总体概括

这篇文章的大致领域是 privacy-preserving communication / privacy-preserving blockchain 中的 receiver-privacy，核心对象是 Oblivious Message Retrieval (OMR)。

它要解决的问题是：采用 public bulletin board 的 receiver-private 系统要求客户端扫描所有 payload 才能发现发给自己的消息，这对 light client、private messaging 和 privacy-preserving blockchain 都造成很重的 UX 与计算负担。

研究动机是：已有 HE-based OMR 可以把扫描安全外包给 untrusted Detector，但上一代 state-of-the-art PerfOMR 的 Digest 仍被 homomorphic compression 阶段拖慢，尤其是 hashing-based compression 不能充分利用 BFV 的 SIMD slot 结构。

作者提出 SophOMR，其核心方法是把 OMR 的瓶颈重新表述为 SIMD-aware homomorphic compression：避免 PerfOMR 的 PVUnpack / SlotToCoeff / oblivious expansion，把压缩转化为 homomorphic matrix-vector multiplication，并用 stacking matrices 支持多 slot payload；同时加入 ring-switching、hybrid key-switching 和 BSGS-style MatMul 优化。

主要结果是：在 `N = 2^16 = 65536`、`k = 50`、每个 payload 为 `612 bytes` 的单线程实验中，SophOMR 相比 PerfOMR 的 Digest runtime 从 `541s` 降到 `157s`，digest size 从 `567KB` 降到 `263KB`，detection key 从 `171MB` 降到 `114MB`；SophOMD 的 Digest runtime 从 `493s` 降到 `107s`，compression 阶段达到 `479x` speedup（来源：Table 4，Figure 2，正文 Section 5）。

## 1. Introduction

论文指出，end-to-end encryption 只能保护 message-privacy，不能隐藏通信双方、时间和频率等 metadata。Zcash、Aztec、Monero、ERC-5564 Stealth Address 等系统采用 public bulletin board 思路来保护 receiver identity，但代价是接收者必须扫描所有 payload（来源：正文，Section 1）。

早期 OMR 将扫描过程用 Homomorphic Encryption (HE) 安全外包，但最初方案处理 `2^19` payload 需要超过 `20 hours`，约 `155 ms/payload`；PerfOMR 后续实现了约 `15x` 加速（来源：正文，Section 1）。

### 1.1 Our Contribution

SophOMR 的贡献包括：将 OMR 的主要瓶颈定位为 homomorphic compression；提出基于 Cheon-Lee-Park-Yeo 的 SIMD-aware homomorphic compression；把压缩复杂度从 PerfOMR 的 `O(N)` homomorphic rotations 和 `2` 层 multiplicative depth 降到 `O(sqrt(N))` rotations 和 `1` 层 depth（来源：Table 1，正文 Section 1.1）。

在主要设置下，SophOMR 单线程处理 `2^16` payload 少于 `3 minutes`，约 `2.5 ms/payload`；相比 PerfOMR，runtime、digest size、key size 分别降低 `3.4x`、`2.2x`、`1.5x`。作者强调该比较偏向 PerfOMR，因为 PerfOMR 参数只有 `94-bit security` 和 `18-bit completeness`，SophOMR 参数达到 `128-bit security` 和 `30-bit completeness`（来源：正文 Section 1.1，Section 5，Table 4，Table 7）。

### 1.2 System Model

OMR 包含四步：Receiver 生成 `sk, pksig, pkdet`；Sender 生成 `sig` 并把 `(sig, x)` 发到 bulletin board；Detector 用 `pkdet` 把 bulletin board 压缩成 digest `D`；Receiver 用 `sk` 解码出 pertinent payloads（来源：Figure 1）。

Detector 先 homomorphically detect signals，得到 encrypted sparse binary Pertinency Vector (PV)，再用 PV mask payloads。由于 Detector 不能看到哪些位置为 0，不能直接丢弃无关 payload，因此需要 homomorphic compression 把长度随 bulletin board 增长的密文稀疏向量压缩成长度依赖于 pertinent payload 上界 `k` 的 digest（来源：正文 Section 1.2）。

威胁模型是 passive adversary：攻击者可看 public bulletin board、public keys 和通信内容，并可与除目标 sender/receiver 之外的任意参与方串通，目标是把消息链接到 receiver（来源：正文 Section 1.2）。

### 1.3 Technical Overview

PerfOMR 使用 hashing-based compression，需要先把 packed PV 的每个 slot 解包成单独 ciphertext；其中 oblivious expansion 需要 `O(N)` rotations，成为 Digest bottleneck。SophOMR 使用 SIMD-aware compression，把 compression 变成一次 MatMul，减少 rotations、plaintext-ciphertext multiplications 和 multiplicative depth，并且 compression 是 deterministic，不引入额外 failure probability（来源：Table 1，正文 Section 1.3）。

为支持 `612 bytes` 这类 multi-slot payload，SophOMR 引入 precomputation 和 stacking：不是对每个 payload slot 分别压缩，而是把多个 MatMul 堆叠成一个更大的 MatMul，从而相对 naive 方法在 slot 数维度上减少 rotations（来源：正文 Section 1.3，Section 4.1）。

### 1.4 Related Work

OMR 相关工作包括原始 OMR、PerfOMR、Group OMR 和 DoS-resistant OMR。非 HE receiver-privacy 方案包括 Fuzzy Message Detection (FMD)、HomeRun、Scalable Private Signaling 等；其中 HomeRun 和 Scalable Private Signaling 可快约两个数量级，但分别依赖 non-colluding servers 或 trusted hardware 等更强假设（来源：正文 Section 1.4）。

## 2. Preliminaries

### 2.1 Notations

论文定义了向量、矩阵、Hadamard product、inner product、rotation、security parameter `λ`、negligible function，以及 `ct(m)` 表示加密消息的密文（来源：正文 Section 2.1）。

### 2.2 Homomorphic Encryption

HE 被定义为 `(KeyGen, Enc, Dec, Eval)`，需要 correctness 和 semantic security。SophOMR 依赖 HE 在密文上执行检测、矩阵乘和压缩，而不向 Detector 暴露 receiver secret 或 pertinent indices（来源：正文 Section 2.2）。

#### 2.2.1 BFV Scheme

论文采用 BFV scheme，原因是它支持 `Z_p` 上的 homomorphic SIMD arithmetic 和 homomorphic rotations。BFV ring dimension `n` 为 2 的幂，plaintext modulus `p` 满足 `p = 1 mod 2n`，这样 plaintext slots 可用于 SIMD packing（来源：正文 Section 2.2.1）。

#### 2.2.2 Sparse Packing

Sparse Packing / Repetitive Slot Packing 将短向量重复填入 BFV plaintext slots，使 rotation structure 保持可用。这是后续 MatMul 和 Affine Transform 优化的基础（来源：正文 Section 2.2.2）。

### 2.3 Homomorphic Matrix Multiplication

SophOMR 的核心操作是 homomorphic matrix-vector multiplication (MatMul)：用 plaintext matrix 乘 encrypted vector。论文采用 BFV-adapted PEGASUS / BSGS-style MatMul，通过 diagonal packing 和 baby-step-giant-step 复用 rotations（来源：正文 Section 2.3）。

在 wide case `N = s*n, k < n` 下，Algorithm 1 的成本为 `s*k` 次 plaintext multiplication、`s*b̃ + g̃ + log(n/k)` 次 rotation、至多 `2 + log(n/k)` 个 rotation key，rotation 数在 `g̃ ≈ sqrt(s*k)` 时最小（来源：Table 2，正文 Section 2.3）。

### 2.4 Homomorphic Compression

Homomorphic compression 的目标是把 encrypted sparse vector 压缩为更短密文，之后 receiver 解密并恢复 sparse entries。论文回顾的 SIMD-aware compression 来自 [21]，其优势是适配 HE SIMD operations（来源：正文 Section 2.4）。

#### 2.4.1 Index Compression

Index compression 处理 sparse binary vector。它使用 Newton’s identity，把 power sum encoding 看成 Vandermonde-like matrix `C` 与 encrypted vector 的 MatMul；解压时用 Newton’s identity 建 polynomial，再找根恢复 non-zero indices（来源：正文 Section 2.4.1）。

#### 2.4.2 Payload Compression

Payload compression 先得到与 payload 非零位置一致的 binary hint vector，再分别压缩 indices 和 payload values。解压时先恢复 indices，再对 `C` 的对应子矩阵解线性方程恢复 payload（来源：正文 Section 2.4.2）。

### 2.5 OMR and OMD

#### 2.5.1 Oblivious Message Retrieval (OMR)

OMR 被形式化为 `(ParamGen, KeyGen, Signal, Digest, Decode)`。Correctness 要求当 `k` 不小于真实 pertinent payload 数时，Decode 输出完整 payload list；Receiver-Privacy 要求不同 receiver 的 signals 对没有对应 secret key 的攻击者不可区分（来源：正文 Section 2.5.1）。

#### 2.5.2 Oblivious Message Detection (OMD)

OMD 是 OMR 的变体，只返回 pertinent indices，不返回 payload。OMD 可与 Private Information Retrieval (PIR) 组合成 OMR-like 功能，但需要额外一轮通信（来源：正文 Section 2.5.2）。

## 3. Review: PerfOMR [46]

### 3.1 RLWE-based Private Signaling Scheme

PerfOMR 使用 Private Signaling (PS) 作为 OMR building block，使 sender 生成只有目标 receiver 能检测的 signal。构造基于 Ring Learning with Errors (RLWE)，因为 LWE/RLWE 解密电路主要是小模数线性代数，适合 HE 计算（来源：正文 Section 3.1）。

#### 3.1.1 Private Signaling

PS 包含 `(ParamGen, KeyGen, Signal, Detect)`，安全性包括 completeness、soundness 和 receiver-privacy。Detect 判断 signal 是否由对应 public key 生成（来源：正文 Section 3.1.1）。

#### 3.1.2 Construction

PerfOMR 的 PS 构造可视为专门加密 0 的 RLWE-based PKE：`Signal` 生成 `(a, b)`，`Detect` 计算 `d = b - <Neg_i(a), sk>` 并检查每个分量是否落在 `[-r, r]` 内；soundness 通过 repetition parameter `ℓ` 控制（来源：正文 Section 3.1.2）。

### 3.2 Setup

PerfOMR 的 setup 将 PS 和 BFV 结合：Receiver 生成 PS key 和 BFV key，并把 PS secret key 加密为 `ctsk = BFV.Enc(skPS)` 放入 `pkdet`。Detector 后续只在密文状态下使用 receiver secret（来源：正文 Section 3.2）。

### 3.3 Detection

Digest 的 detection phase 输出 encrypted Pertinency Vector (PV)。它包括 Affine Transform 和 Range Check：前者把多个 signal detection 的线性部分堆成 MatMul，后者用多项式在密文中判断范围并得到 0/1 PV（来源：Algorithm 6，正文 Section 3.3）。

### 3.4 Compression

PerfOMR 的 compression phase 先压缩 PV，再用 PV 作为 hint 解码压缩后的 payload。这里是 SophOMR 主要改进的对象（来源：正文 Section 3.4）。

#### 3.4.1 Unpacking the Pertinency Vector

PerfOMR 必须先做 PVUnpack，把 PV 的 slots 展开为单独 ciphertexts。PVUnpack 依赖 SlotToCoeff 和 oblivious expansion，成本高，成为 Digest 瓶颈（来源：正文 Section 3.4.1）。

#### 3.4.2 Hashing-based Index Compression

PerfOMR 把 index 随机 hash 到 buckets 中，计算每个 bucket 的计数和加权 index；若 bucket collision 发生，decoding 会失败，因此需要足够多 buckets 和重复（来源：正文 Section 3.4.2）。

#### 3.4.3 Payload Compression with Random Linear Codes

PerfOMR 使用 random linear codes 压缩 masked payload vector，即乘以随机 `K x N` 矩阵；若 `K` 足够大，receiver 在知道 pertinent indices 后可用 Gaussian elimination 恢复 payload（来源：正文 Section 3.4.3）。

#### 3.4.4 Bundling: Runtime/Digest-Size Trade-off

PerfOMR 用 bundling 参数 `v` 同时处理多个 indices，降低 PVUnpack runtime，但 receiver 只能知道某个 bundle 含有 pertinent index，因此需要取回整个 bundle 的 indices 和 payloads，增加 digest size（来源：正文 Section 3.4.4）。

### 3.5 Optimizations

PerfOMR 使用 modulus-switching 降低 ciphertext modulus，以减少密文尺寸和同态操作成本；同时管理 rotation keys，在高 modulus 层更激进地减少 key 数量，因为 rotation key size 随 modulus 增大（来源：正文 Section 3.5）。

## 4. Our Scheme: SophOMR

SophOMR 沿用 PerfOMR 的高层结构，但替换 compression phase，并加入 ring-switching、hybrid key-switching、BSGS-style Affine Transform 三类优化（来源：正文 Section 4）。

### 4.1 SIMD-Aware Digest Compression

SophOMR 用 SIMD-aware homomorphic compression 直接压缩 encrypted PV，避免 PVUnpack。对 multi-slot payload，设每个 payload 占 `t` 个 HE slots，naive 方法需要对 PV 和每个 payload slot 各做一次 `k x N` MatMul，共 `t+1` 次（来源：正文 Section 4.1）。

作者的 stacking matrices 方法先明文预计算 `D_i = C * diag(PL_i)`，再把 `C, D_1, ..., D_t` 堆成一个大矩阵，只做一次 MatMul。rotation 数从 naive 的 `O((t+1)*sqrt(k))` 变为 `O(sqrt((t+1)*k))`，约减少 `sqrt(t+1)` 倍（来源：正文 Section 4.1）。

### 4.2 Further Compression with Ring-Switching

Ring-switching 把 HE ciphertext 的 ring degree `n` 降到更小值，从而减少 digest size。由于压缩后的结果只占 `(t+1)*k` slots，通常小于原 BFV ring dimension，降低 ring dimension 可减少未用 slots 带来的浪费；OMD 中该优化更明显，因为只需存 indices（来源：正文 Section 4.2）。

### 4.3 Key Size Reduction through Hybrid Key-Switching Optimization

SophOMR 调整 hybrid key-switching 参数，在 bit-decomposition 和 special-modulus 两类方案之间折中。PerfOMR 因采用一个极端设置导致 key size 大；SophOMR 通过折中显著降低 detection key size（来源：正文 Section 4.3）。

### 4.4 Affine Transform with BSGS-MatMul

SophOMR 在 Detect 的 Affine Transform 阶段采用 BSGS-style MatMul，以两个 rotation keys 换取更少 rotations。成本比较显示 PerfOMR 使用 `s*k` plaintext multiplications、`k` rotations、`1` 个 rotation key；SophOMR 使用同样 `s*k` plaintext multiplications，但 rotations 为 `b̃ + s*g̃`，rotation keys 为 `2`（来源：Table 3）。

#### 4.4.1 PerfOMR’s Approach: MatMul with Single Key

PerfOMR 因 Affine Transform 发生在最早、最大 modulus 层，rotation keys 较大，所以选择只用一个 rotation key，放弃 BSGS-style optimization（来源：正文 Section 4.4.1）。

#### 4.4.2 Our Approach: MatMul with Two Keys

SophOMR 通过 hybrid key-switching 降低大 modulus 层 rotation key size，因此即使用两个 keys，整体 key size 仍小于 PerfOMR；BSGS 将 rotations 从 `O(k)` 降到 `O(sqrt(k))`（来源：正文 Section 4.4.2，Table 3）。

### 4.5 Security of SophOMR

Correctness 来自 BFV correctness、Private Signaling completeness/soundness，以及 SophOMR deterministic digest compression。Receiver-Privacy 来自 BFV semantic security 和 PS receiver-privacy，因为 `pkdet` 中与 PS secret 相关的部分是 `BFV.Enc(skPS)`，不会泄露 `skPS`（来源：正文 Section 4.5）。

### 4.6 OMD Variant

SophOMR 可直接变成 SophOMD：因为 OMD 只需要 pertinent indices，不需要 payload compression，所以只压缩 `C * PV`，无需 Section 4.1 的 payload stacking。这带来更大的 compression speedup（来源：正文 Section 4.6，Section 5）。

## 5. Evaluation

实验实现为 C++ library，SophOMR 使用 OpenFHE 和 NTL，PerfOMR 使用其原实现中的 PALISADE、SEAL；两者都用 HEXL 加速。实验在 Google Compute Cloud `n2-standard-8`、Intel Ice Lake 上单线程运行，每个实验重复 5 次并报告平均值（来源：正文 Section 5）。

参数方面，SophOMR 使用 `n = 2^16`、`p = 786433`、`logQ = 1140`、`logPQ = 1740`、`λ = 128.6`；PerfOMR 使用 `n = 2^15`、`p = 65537`、`logQ = 857`、`logPQ = 917`、`λ = 120.9`（来源：Table 5）。PS 参数中 PerfOMR 的安全性为 `λ = 94.0`、`ρ = 21.4`、`ν = 17.6`，SophOMR 为 `λ = 128.4`、`ρ = 26.5`、`ν = 30.7`（来源：Table 7）。

在 `N = 2^16, k = 50` 的 OMR 实验中，PerfOMR `(v=2)` Digest 为 `541s`、Decode 为 `14.6ms`、detection key 为 `171MB`、digest 为 `567KB`；SophOMR Digest 为 `157s`、Decode 为 `14.0ms`、detection key 为 `114MB`、digest 为 `263KB`（来源：Table 4）。

在同一设置的 OMD 实验中，PerfOMD `(v=2)` Digest 为 `493s`、Decode 为 `6.8ms`、detection key 为 `171MB`、digest 为 `284KB`；SophOMD Digest 为 `107s`、Decode 为 `5.5ms`、detection key 为 `142MB`、digest 为 `132KB`（来源：Table 4）。

Figure 2 的 runtime breakdown 表明，SophOMR 的 Digest 加速主要来自 SIMD-aware compression：compression 相比 PerfOMR 快 `7.5x`；SophOMD 的 compression 只需约 `1s`，相比 PerfOMD 快 `479x`。Affine Transform 也因 BSGS MatMul 加速，而 Range Check 因 SophOMR 参数更大略慢（来源：Figure 2，正文 Section 5）。

额外实验改变 `k` 和 payload slot 数 `t`。结果显示 Compress runtime 随 `k` 和 `t` 近似线性增长，说明 SophOMR Digest Compression 的瓶颈主要在 plaintext-ciphertext multiplications，而不是 homomorphic multiplications；Affine 和 RangeCheck 基本不受 `k,t` 影响（来源：Figure 3，正文 Section 5）。

## Ethical Considerations

作者指出，OMR 提升 anonymous messaging 的效率和部署可行性，同时也放大 anonymity 的双重影响：它可保护受监控环境中的用户，但也可能被滥用于有害通信。论文强调需要在 privacy-preserving technologies、regulatory compliance 和 responsible governance 之间取得平衡；实验均在受控环境中进行，没有涉及 live systems（来源：正文 Ethical Considerations）。

## Open Science

作者提供实验设置、结果细节和代码，以支持 reproducibility 和 independent verification；代码归档地址为 `https://doi.org/10.5281/zenodo.17958466`（来源：正文 Open Science）。

## A. Parameters

Appendix A 给出实验参数。BFV 主参数见 Table 5；ring-switching 参数包括 Param I: `n=2^13, logQ=120, logPQ=180, λ=154.4`，Param II: `n=2^14, logQ=120, logPQ=240, λ=244.6`，Param III: `n=2^15, logQ=120, logPQ=240, λ=536.1`（来源：Table 6）。

PS 参数显示，SophOMR 的 key/signal size 为 `2.6KB/2.6KB`，略高于 PerfOMR 的 `2.2KB/2.2KB`，原因是 SophOMR 为满足 `128-bit security` 使用更大的 BFV/PS 参数（来源：Table 7，正文 Appendix A）。

## B. Experimental Results for N = 2^19

在 `N = 2^19, k = 50` 时，SophOMR 与 SophOMD 仍优于 PerfOMR/PerfOMD。OMR 中，PerfOMR `(v=2)` Digest 为 `3704s`、digest 为 `568KB`；PerfOMR `(v=16)` Digest 为 `1368s`、digest 为 `2840KB`；SophOMR Digest 为 `1098s`、digest 为 `263KB`。因此 SophOMR 相比 `v=2` 有 `3.4x` Digest speedup 和 `2.2x` digest reduction，相比 `v=16` 有 `1.2x` Digest speedup 和 `10.8x` digest reduction（来源：Table 8，正文 Appendix B）。

OMD 中，PerfOMD `(v=2)` Digest 为 `3328s`，PerfOMD `(v=16)` 为 `1028s`，SophOMD 为 `745s`；SophOMD 相比两者分别达到 `4.5x` 和 `1.4x` Digest speedup。SophOMD 对 `N = 2^19` 的 compression 仅需 `2.6s`，相比 PerfOMD `(v=2)` 和 `(v=16)` 分别为 `1033x` 和 `145x` speedup（来源：Table 8，Figure 4，正文 Appendix B）。