## 总体概括

这篇文章的大致领域是 single-server Private Information Retrieval (PIR) 与 homomorphic encryption ciphertext compression。它要解决的问题是：现有高吞吐 PIR 往往依赖大量 client-side hint/storage，例如 SimplePIR 对 1 GB 数据库需要 128 MB client-side storage；而无 client-side storage 的 PIR-with-keys 类方案吞吐较低，动态数据库更新时也会放大 hint 维护成本（来源：Table 1，正文 Section 1）。

作者提出 ZipPIR，一个面向 resource-bound clients 的 high-throughput single-server PIR。核心思想是把 LWE/RLWE ciphertext 的线性 decryption phase 用 additive homomorphic encryption，尤其是 Paillier，进行同态计算，从而把大的 LWE/RLWE ciphertext 压缩成小的 Paillier ciphertext；再通过 offline/online split，把昂贵的 Paillier operations 移到 offline phase，使 online phase 只剩两个 plaintext matrix-vector multiplications（来源：正文 Section 1.1、Section 4）。

主要结果是：ZipPIR 在 1 GB 数据库上达到 3 GB/s 量级 throughput，offline communication 只有 400 B，client-side storage 只保留 long-term secret key/seed，server-side per-client per-query state 约 120 KB；在 2 GB 数据库上 throughput 为 3531 MB/s，state 为 170 KB（来源：Table 1、Table 4）。压缩方面，单个 LWE/RLWE ciphertext 可压到 768 B，size reduction 从 57.23% 到 98.26%；batched compression 对少量 LWE ciphertext 相比 Chen et al. 的 LWE-to-RLWE packing 有超过一个数量级的压缩优势，但速度更慢（来源：Table 2、Figure 1）。

## Abstract

论文指出 PIR 允许客户端在不泄露查询元素的情况下访问数据库。早期基于 RLWE 的 PIR 实用但吞吐有限；高吞吐方案通常依赖 offline phase 和较大的 client-side hints，例如 SimplePIR，或需要高昂 offline communication，例如 Piano。ZipPIR 通过把 LWE ciphertext 压缩成更小的 Paillier ciphertext，在 online phase 避免昂贵 Paillier computation，同时在计算假设下让 offline phase 几乎 silent，只需初始 public key。实验显示 ZipPIR 可达到超过 2 GB/s throughput，并且对 1 GB 数据库比现有无 client-side storage 协议吞吐最高提升 10x，server-side per-client storage 低于 200 KB（来源：Abstract）。

## 1. Introduction

PIR 的目标是在服务器不知道访问索引的情况下检索数据库元素。作者强调 single-server PIR 更适合许多实际应用，因为 multi-server PIR 需要多服务器不串通且维护动态数据库一致性。现有方案按客户端负担分为几类：PIR using client-specific keys 无需 client-side storage，但通常需要与数据库规模线性相关的大量 public-key operations，吞吐只有数百 MB/s；LWE-based high-throughput PIR 如 SimplePIR、FrodoPIR、DoublePIR online phase 高效，但需要大 hint，并且数据库更新时 hint 必须更新；sublinear online time 方案如 Piano 吞吐很高，但 offline preprocessing 或 client-side storage/communication 负担很重（来源：正文 Section 1）。

Table 1 将这些限制量化：对 1 GB 数据库，SimplePIR 需要 128 MB client-side storage/offline communication，throughput 约 10 GB/s；Piano 需要 66 MB client-side storage 和 1 GB offline communication，throughput 约 126 GB/s；ZipPIR 无 client-side storage，offline communication 为 400 B，throughput 为 3 GB/s（来源：Table 1）。论文提出的问题是能否在不给客户端施加 storage burden 的情况下构造 high-throughput PIR。

### 1.1 Technical Overview

ZipPIR 的技术核心是 compression of LWE/RLWE ciphertexts。LWE/RLWE decryption 先计算一个线性 phase，再进行 rounding；由于 phase evaluation 是线性的，服务器可以用 additive homomorphic encryption 同态执行这一步，把原本大小约为 `O(n log q)` 的 ciphertext 压缩为一个 additive ciphertext。作者报告单个 LWE ciphertext 可从 6.8 KB 压到 768 B，约 89% reduction；batch 情况下 reduction 可达 99%（来源：正文 Section 1.1）。

直接用 Paillier 做 PIR 会太慢，因为 Paillier plaintext multiplication 对应大群上的 modular exponentiation。ZipPIR 通过 offline/online paradigm，把昂贵 Paillier operations 放到 offline phase，并用 Paillier ciphertext 的 alternative representation 让服务器在 client query 未知时预计算。Online phase 只执行两个 matrix-vector multiplications，其中第二个在大 modulus 上用 RNS 表示加速（来源：正文 Section 1.1、Section 4.3）。

作者给出的代表性结果是：1 GB 数据库上 throughput 为 3 GB/s，2 GB 数据库上为 3.5 GB/s；对应 server-side per-client per-query state 为 120 KB 和 170 KB。ZipPIR 比 client-specific keys 类协议吞吐最高高 10x，并展示 Paillier-based PIR 可以达到接近 lattice-based PIR 的效率（来源：正文 Section 1.1、Table 4）。

## 2. Background

本节定义符号、homomorphic encryption、LWE/RLWE ciphertext、Paillier cryptosystem 和 offline/online PIR 的正确性与安全性。它为后续的 ciphertext compression 与 ZipPIR protocol construction 建立形式化基础。

### 2.1 Homomorphic Encryption

Homomorphic Encryption (HE) 允许在密文上计算而不需要 secret key。论文特别关注 ciphertext expansion factor，即 ciphertext size 与 plaintext size 的比例，因为它直接决定 PIR 的 query upload 和 response download 成本（来源：正文 Section 2.1）。

#### 2.1.1 LWE & RLWE ciphertexts

论文使用一个 LWE-based encryption `ELWE` 来说明结构。参数包括 dimension `n`、ciphertext modulus `q`、plaintext modulus `p`、noise scale `Δ = ⌊q/p⌉` 和 error distribution `χ`。LWE ciphertext 形如 `(a, b)`，其中 `a ∈ Z_q^n`，`b = Σ a[i]·sk[i] + Δ·μ + e mod q`；解密时先计算 phase `μ* = b - Σ a[i]·sk[i] mod q`，再 rounding 得到 plaintext（来源：Algorithm 1）。

作者还说明 fresh ciphertext 可以通过发送 PRG seed 代替随机向量 `a` 来压缩 upload，使 fresh ciphertext 大小从 `n log2 q` bits 降为 `λ + log2 q` bits。RLWE-based schemes 如 BGV、BFV、CKKS 也具有类似格式，细节放在 Appendix B（来源：正文 Section 2.1.1）。

#### 2.1.2 Paillier Cryptosystem

Paillier 是 additive cryptosystem，plaintext space 为 `Z_m`，其中 `m = pq`；ciphertext 属于 `Z_{m^2}`。它支持 homomorphic addition 和 plaintext multiplication，论文用 `⊕` 和 `⊗` 表示，并定义 `PAILLIER MATMUL_m(C, P)` 表示 ciphertext matrix 与 plaintext matrix 的乘法（来源：正文 Section 2.1.2）。

### 2.2 Private Information Retrieval

论文采用 offline/online PIR 定义，将协议表示为 `Π = (SETUP, HINT, QUERY, ANSWER/RESPONSE, RECONSTRUCT/EXTRACT)`。正确性要求客户端最终输出数据库索引 `i` 处的元素，失败概率不超过 `δ`；安全性要求服务器看到的 hint request 和 online query 不能区分两个不同索引 `i, j`，差距至多为 negligible/ε（来源：Definition 1、Definition 2）。

## 3. Additive HE for Smaller FHE Responses

本节提出独立于 PIR 的通用技术：利用 additive HE 压缩 LWE/RLWE ciphertext。关键观察是很多 lattice-based ciphertext 的 decryption phase 是线性的，因此服务器可用 client-provided compression key，即用 additive scheme 加密的 LWE secret key，来同态计算 phase，并只返回一个 additive ciphertext（来源：正文 Section 3）。

作者指出该技术适用于具有 linear phase evaluation 的 schemes，例如 Regev、FHEW、TFHE、BFV、BGV。Additive scheme 可选 Paillier、Damgard-Jurik、Exponential ElGamal、Benaloh 等（来源：正文 Section 3）。

### 3.1 Compressing LWE Ciphertexts

LWE compression 的输入是 compression key `ck[i] = AEnc(sk_A, sk[i])` 和 LWE ciphertext `(a, b)`。服务器计算 `x = b ⊕ Σ (q - a[i]) ⊗ ck[i]`，客户端用 additive secret key 解密后对 `q` 取模并 rounding，得到与原 LWE decryption 相同的结果（来源：Algorithm 2）。

Theorem 1 给出正确性条件：若 additive plaintext modulus `m > q + nq^2`，则 `LWECOMPRESS_q` 产生的 compressed ciphertext 经 modified LWE decryption 可恢复正确消息；若 LWE secret key 为 binary，则 Corollary 1 将条件收紧到 `m > q + nq`（来源：Theorem 1、Corollary 1）。安全性方面，作者用 Gentry 的 cryptosystem chaining 论证：若 `ELWE` 和 additive encryption `EA` 都 semantically secure，则组合 scheme `E'` 也 semantically secure（来源：Proposition 1）。

### 3.2 Using Smaller Compression Keys

由于 128-bit security 下 Paillier plaintext space 很大，`m` 通常远大于正确性所需的 `q + nq^2`，作者利用这个空间把 LWE secret key 的多个 digit 打包进一个 additive ciphertext，从而减小 compression key。服务器可 offline unpack packed key，然后按原 compression procedure 使用。binary key 情况下可打包更多 bits，因为 scale 可用 `q + nq`（来源：正文 Section 3.2）。

### 3.3 Batched Compression

Batched compression 将多个使用同一 secret key 的 LWE ciphertext 压入一个 additive ciphertext。每个 LWE ciphertext 占用约 `log2(q + nq^2)` bits 的 additive plaintext space，因此可按 additive modulus 的 bitwidth 打包多个 ciphertext（来源：正文 Section 3.3）。

Algorithm 3 将每个 compressed phase `x_j` 按 scale `γ^j` 叠加到一个 additive ciphertext 中；客户端解密后按 `γ` 分解并分别 rounding。Theorem 2 说明若 `γ ≥ q + nq^2` 且 `m > γ^ℓ`，则对 `ℓ` 个 LWE ciphertext 的 batched compression 正确（来源：Algorithm 3、Theorem 2）。

#### 3.3.1 Faster Batched Compression with Expanded Key

Paillier plaintext multiplication 是 compression 的主要开销。作者把 `(q - a[i])` 分解成 bits，并预计算 `2^j ck[i]` 形成 expanded compression key，从而把多次大 scalar multiplication 转为选择性 additions。Algorithm 4 给出 `EXPAND COMPRESSION KEY`、`FAST LWECOMPRESS` 和 `FAST BATCHED LWECOMPRESS`；Corollary 2 给出与 batched compression 相同形式的正确性结论（来源：Algorithm 4、Corollary 2）。

#### 3.3.2 Rescaling for Compression

如果 LWE ciphertext noise 小于某个界，可以先 rescale/modulus switch 到更小 modulus，而不改变底层 message。论文指出对于 binary key 且 noise 小于 `Δ/4` 的 LWE ciphertext，可证明 rescaling 后仍可正确解密；较小 modulus 会降低 additive scheme 中 scalar multiplication 的成本，从而加速 compression（来源：正文 Section 3.3.2）。

#### 3.3.3 Better compression with a smaller scale

Batched compression 中可打包数量由 scale `γ` 决定。若 LWE secret key 为 binary，可把 scale 从 `q + nq^2` 降到 `q + nq`。此外，在 noise 更小的条件下允许相邻 packed phase 的高低位部分重叠，可进一步把 non-binary 和 binary key 情况的 scale 分别降到 `q^2` 和 `q`，从而提高压缩率；完整证明放在 full version（来源：正文 Section 3.3.3）。

## 4. Our PIR Construction: ZipPIR

本节把 Section 3 的 compression 技术用于 PIR。ZipPIR 基于 SimplePIR，但不要求客户端存储 large database-dependent hint；服务器使用 compression 技术压缩 hint，并通过 offline/online split 避免 online Paillier operations（来源：正文 Section 4）。

### 4.1 Leveraging the offline phase

直接 online 使用 Paillier compression 代价太高。作者使用 Beck 的观察：Paillier encryption 可表示为 `Enc(μ) = Enc(r) + (μ - r)`，其中 `r` 为随机 plaintext，`Enc(r)` 可由 PRNG 直接采样。这样，服务器可在 offline phase 先对 random component 做线性函数计算；online 时只处理 offset 并与 offline 结果合并。由于 compression function 是线性的，这使昂贵 Paillier operations 可以在 query 未知时预计算（来源：正文 Section 4.1）。

### 4.2 ZipPIR Description

Algorithm 5 给出 ZipPIR 的简化协议。Offline phase 中，客户端生成 Paillier key，并采样 random Paillier ciphertexts 作为 compression key 的 random components；服务器基于 public key 和 sampled ciphertexts 生成 compressed hint，并为了避免 client-side storage 将 hint 保存在服务器端。Online phase 中，客户端发送 LWE query 与 compression key offset；服务器执行两个 matrix multiplications：`db^T · qu0` 和 `H · cko`，返回 response 与 associated hint；客户端用 Paillier secret key 解密并提取答案（来源：Algorithm 5、正文 Section 4.2）。

Theorem 3 给出 correctness：在指定 LWE 参数、binary secret distribution、Paillier modulus `m > q + nq` 和噪声条件下，客户端输出正确数据库元素的概率至少为 `1 - δ - 2d0/√m`。Theorem 4 给出 security：在 secure LWE parameters 和 secure Paillier parameters 下，对任意 PPT adversary，不同查询索引的 view 区分优势 negligible（来源：Theorem 3、Theorem 4）。

### 4.3 Additional Optimizations & Tradeoffs

作者提出多项优化。第一，使用 Residue Number System (RNS) 加速 online phase 的第二个大 modulus matrix multiplication；hint 可 offline 转成 RNS，online 只需转换 offset vector。第二，使用 batched compression 减小 response size，并降低 `H · cko` 的矩阵维度。第三，用 PRG seed 生成 `ckr`，使 offline communication 近似 silent，客户端和服务器只需一次性协商 seed；即使支持多个 queries，offline bandwidth 仍保持常数，server offline time 和 per-client storage 随支持的 queries 数量线性增长（来源：正文 Section 4.3）。

另一个 tradeoff 是可将 online response `t` 与 offline hint `k` 通过一次 Paillier addition 合并，减少约 30% response size；ZipPIR 也可改成 client-storage 模式，让客户端在 offline phase 取回并存储若干 hints，每个 hint 支持一次 query（来源：正文 Section 4.3）。

### 4.4 Concrete Costs of ZipPIR

最终高性能版本采用 Section 4.3 的前三项优化。设 `γ = ⌈(log2 m - log2 n)/log2 q⌉`、`d1' = ⌊d1/γ⌋`，协议操作量包括：client `SETUP` 做 Paillier key generation；server `HINT` 做 `d1'n` 次 Paillier plaintext multiplications/additions；client `QUERY` 做 `d0` 个 LWE encryptions、`n` 个 `Z_m` random samples 和 `n` 次 Paillier decryptions；server `RESPONSE` 做 `N=d0d1` 次 `Z_q` operations 和 `d1'n` 次 `Z_m` operations；client `EXTRACT` 做 `d1'` 次 Paillier decryptions（来源：正文 Section 4.4）。

通信成本为：one-time offline client-to-server `2 log2 m + λ` bits；online per-query client-to-server `n log2 m + d0 log2 q` bits；online per-query server-to-client `3d1' log2 m` bits。Server-side storage per client per query 为 `2d1' log2 m` bits；client-side storage 为 Paillier private key 和 seed，共 `log2 m + λ` bits（来源：正文 Section 4.4）。

## 5. Evaluation

评估分为两部分：先评估 LWE/RLWE ciphertext compression，再比较 ZipPIR 与已有 PIR protocols。ZipPIR 实现使用 C++、AVX512 和 libhcs；Paillier 使用 3072-bit modulus，由两个 1536-bit primes 组成，对应 128-bit security 推荐设置。PIR 实验中 LWE 参数为 `(n, q) = (1400, 2^32)`，discrete Gaussian standard deviation 为 6.4，lattice-estimator 显示超过 128-bit security；online computation 单线程，offline Paillier computation 并行化，实验在 Intel Xeon Platinum 8276、Ubuntu 24.04 上运行，每个实验重复 5 次取平均（来源：正文 Section 5.1、Section 5.3）。

### 5.1 Evaluating Ciphertext Compression

作者用 C++/GMP 实现 compression library，additive scheme 使用 Paillier；需要更大 plaintext space 时扩展到 Damgard-Jurik。实验覆盖两类场景：单个 LWE ciphertext 或 RLWE coefficient 的 compression，以及多个 LWE ciphertext/RLWE coefficients 的 batched compression。前者适合 private inference 等小输出应用，后者适合 image processing 等大输出应用（来源：正文 Section 5.1）。

#### 5.1.1 Single Compression Evaluation

Table 2 显示单个 ciphertext compression 的结果。对 LWE 参数 `(630,64)`、`(742,64)`、`(870,64)`、`(1305,11)`，compressed ciphertext 都为 768 B，uncompressed size 分别为 5.05 KB、5.94 KB、6.97 KB、1.80 KB，size reduction 分别为 84.78%、87.08%、88.98%、57.23%；compression time 分别为 9.7 ms、11.0 ms、12.9 ms、16.6 ms（来源：Table 2）。

对 RLWE 参数 `(1024,27)`、`(2048,54)`、`(4096,36)`、`(8192,43)`，compressed ciphertext 同样为 768 B，uncompressed size 分别为 3.46 KB、13.83 KB、18.44 KB、44.04 KB，size reduction 分别为 77.80%、94.45%、95.83%、98.26%；compression time 分别为 7.2 ms、23.8 ms、33.8 ms、83.3 ms（来源：Table 2）。论文正文总结为对 `log2 q = 64` 的 LWE 参数压缩率超过 84%，RLWE coefficient 可达到超过 85% 并最高 98% 的压缩（来源：正文 Section 5.1.1）。

#### 5.1.2 Measuring Compression Key Sizes

Table 3 评估 packed compression keys。对 `(n, log2 q)` 为 `(630,64)`、`(742,64)`、`(870,64)`、`(1305,11)`，unpacked key size 分别为 240 KB、284 KB、334 KB、501 KB；packed non-binary key 分别为 22 KB、26 KB、30 KB、11 KB，unpacking time 为 14 ms、25 ms、74 ms、15 ms；packed binary key 分别为 12 KB、14 KB、16 KB、7 KB，unpacking time 为 13 ms、12 ms、13 ms、15 ms（来源：Table 3）。作者指出即使 unpacked key 也远小于常见 relinearization keys、automorphism keys、bootstrapping keys，这些 key 可能达到 100 MB（来源：正文 Section 5.1.2）。

### 5.2 Batched Compression Evaluation

Batched compression 实验使用 `(n, q) = (630, 2^64)`，比较 non-binary keys、binary keys、rescaled binary keys，以及 Chen et al. 的 LWE-to-RLWE packing baseline。Figure 1a 报告 compressed size 随 LWE ciphertext 数量变化，Figure 1b 报告 compression time。non-binary keys 情况下，一个 Paillier ciphertext 最多可容纳约 14 个 LWE ciphertext；binary keys 情况下约 26 个。随着压缩 ciphertext 数量增加，Paillier plaintext space 利用率提高，整体压缩更好；rescaling 同时改善 runtime 和压缩率（来源：Figure 1、正文 Section 5.2）。

与 Chen et al. 相比，作者的 compression protocol 在较少 items to pack 时提供超过一个数量级的更好压缩，但由于 Paillier modular exponentiations 更慢，runtime 不如 RLWE packing。因此结论是：少量 LWE ciphertext 场景下 ZipPIR 的 compression 更适合；大量 ciphertext 需要打包时，Chen et al. 更合适（来源：Figure 1、正文 Section 5.2）。

### 5.3 PIR Evaluation

PIR 评估比较两类协议：无 client-side storage、但 server 可能保存 per-client state 的协议；以及允许 client-side storage 的协议。指标包括 per-client storage、query/response/total communication、server time 和 online server throughput。ZipPIR 的第二个 matrix multiplication 使用由 240 个 27-bit prime moduli 构成的 RNS basis，使计算可在 machine word size 内完成并推迟 modular reduction（来源：正文 Section 5.3）。

#### 5.3.1 Evaluation of PIR without Client Storage

作者比较 SealPIR、FastPIR、OnionPIR、Spiral、HintlessPIR、YPIR 和 ZipPIR，所有协议检索至少 16 KB payload。对 1 GB 数据库，ZipPIR 的 per-client storage 为 120 KB，query 708 KB，response 181 KB，total communication 889 KB，server time 339 ms，throughput 3020 MB/s；同一设置下 YPIR throughput 为 1988 MB/s，HintlessPIR 为 1053 MB/s，Spiral 为 332 MB/s，FastPIR 为 217 MB/s，SealPIR 为 112 MB/s，OnionPIR 为 105 MB/s（来源：Table 4）。

对 2 GB 数据库，ZipPIR 的 per-client storage 为 170 KB，query 782 KB，response 255 KB，total communication 1037 KB，server time 580 ms，throughput 3531 MB/s；YPIR 为 2909 MB/s，HintlessPIR 为 1661 MB/s（来源：Table 4）。对 256 MB 和 512 MB 数据库，ZipPIR throughput 分别为 1497 MB/s 和 2255 MB/s（来源：Table 4）。作者总结 ZipPIR 相比最快替代方案 YPIR 在所有 case 至少快 20%，部分数据库规模下超过 2x；原因是 online phase 只有两个 matrix multiplications，而其他协议需要 RLWE ciphertext operations（来源：正文 Section 5.3.1）。

ZipPIR setup 只需一次 400 B communication，由 client Paillier public key 和 cryptographic seed 组成。其 query size 中 527 KB 来自 compression key offsets `cko`，其余为 LWE query vector `qu0`。ZipPIR online communication 与 HintlessPIR、YPIR 接近；SealPIR、OnionPIR、Spiral per-query communication 更小，但牺牲 throughput 和 server-side storage（来源：正文 Section 5.3.1、Table 4）。

#### 5.3.2 Evaluation of PIR with Client-side Storage

ZipPIR 也可扩展为 client-side storage 版本，此时 client 存储 hint，从而减少 online response。作者与 Patel et al. 的 PSIR variants 比较，包括 SealPSIR、PaillierPSIR、XPSIR，数据库元素大小为 288 B。对 `n = 2^16`，ZipPIR client storage 为 6 KB，query 591 KB，response 3 KB，online total 594 KB，online server time 16 ms；XPSIR server time 为 20 ms，online total 567 KB（来源：Table 5）。对 `n = 2^18`，ZipPIR client storage 12 KB、server time 40 ms；XPSIR server time 120 ms（来源：Table 5）。对 `n = 2^20`，ZipPIR client storage 24 KB、server time 120 ms；XPSIR server time 520 ms（来源：Table 5）。

作者总结：ZipPIR 在几乎所有实例中比 PSIR variants 更快，因为 PSIR 仍以 PIR 为 subroutine 并需要 public-key operations；ZipPIR online phase 只做 plaintext operations。网络成本方面，ZipPIR 比最快的 XPSIR online communication 更低或相近，但比 PaillierPSIR 差；PaillierPSIR 虽通信小但明显更慢。Offline cost 方面，PSIR 需要把 database stream 给 client 并存储 sublinear state；ZipPIR with client storage 只向 client 发送 hint，hint 远小于 database 和 PSIR hint，但每个 hint 只支持一次 query（来源：正文 Section 5.3.2、Table 5）。

## 6. Discussion

作者讨论为什么不直接只用 Paillier 构造 PIR。已有 additive homomorphic encryption 方案需要对每次 query 做与数据库规模线性相关的大量 Paillier plaintext multiplications，即使放在 offline phase，也对每个 query 代价很高。ZipPIR 的 offline phase 只需要 sublinear number of Paillier operations，因此更实际（来源：正文 Section 6）。

作者还讨论 ZipPIR+DoublePIR 变体：若基于 DoublePIR 而非 SimplePIR，可减小 hint size 并加速 `H · cko`，但 payload 会像 DoublePIR 和 YPIR 那样限制为 1 byte，论文把小 payload 协议比较留作未来工作（来源：正文 Section 6）。此外，ZipPIR 可以使用 packed compression key 减小 query size，但会增加 response size（来源：正文 Section 6）。

对于 database updates，ZipPIR 的优势是 offline storage 和 computation 基本委托给 server，客户端除 key 和 PRNG seed 外只需常数存储。数据库更新时 server 可更新 client-specific hints，无需与所有 clients 通信；缺点是 server 必须维护和更新 client-specific hints，但可通过 server resources 缓解（来源：正文 Section 6）。

## 7. Private SCT Auditing at Fixed Intervals

本节讨论 ZipPIR 在 certificate transparency 的 signed certificate timestamp (SCT) auditing 中的应用。Henzinger et al. 曾提出用 PIR 做 private SCT auditing，但 SimplePIR-style 方案要求 clients 存储 large hint，并在数据库变化时更新。作者提出让 SCT auditor 预先知道参与检查的 clients，例如 clients 注册并提交 public keys；clients 在浏览中收集 SCTs 并按固定大小 batch、固定时间间隔 audit。这样 server 可基于最新版 database 提前做 precomputation，从而保持接近 SimplePIR 的 throughput，并更早检测 malicious behavior（来源：正文 Section 7）。

## 8. Related Work

相关工作分为 homomorphic ciphertext compression 和 PIR 两部分。作者的定位是：相比已有 scheme-switching、modulus switching、LWE-to-RLWE packing 或 GSW/PVW high-rate compression，ZipPIR 的 compression 适用于多种具有 linear phase evaluation 的 LWE/RLWE-style ciphertext，并且在少量 ciphertext 需要压缩时特别有效（来源：正文 Section 8）。

### 8.1 Related work on compression

Precise scheme-switching 包括 modulus switching、dimension reduction、LWE-to-RLWE packing 和 coefficient extraction。LWE-to-RLWE packing 可把多个 LWE ciphertext 压成一个 RLWE ciphertext，但当压缩数量少于 RLWE degree `N` 时效果较差（来源：正文 Section 8.1）。

Imprecise scheme-switching 允许目标 ciphertext 解密为略有噪声的 message，只要最终结果直接解密而不继续计算即可。Hu 的 secure converters 通过同态计算源 scheme 的部分 decryption circuit 转换 ciphertext，并在 LTV 到 Paillier 转换中达到 256x compression，但 LTV 不是实际广泛采用的 HE scheme。Brakerski et al. 和 Gentry et al. 的高压缩率方案分别依赖 linear-decrypt-and-multiply 或 GSW-to-PVW compression；后者要让 plaintext/ciphertext ratio 达到 `1 - ε`，aggregate plaintext 必须与 `1/ε^3` 成比例，且不适用于其他 ciphertext 类型（来源：正文 Section 8.1）。

### 8.2 Related Work on PIR

Computational PIR 大体分两类：服务器计算 hint 并给 client，或 client 发送 cryptographic keys 给 server 保存。前者通常有 client-side storage/update 问题；后者 per-query communication 较小但需要 per-client server-side storage 和 public-key operations（来源：正文 Section 8.2）。

#### 8.2.1 PIR with client-storage

SimplePIR 和 FrodoPIR 使用 client-independent LWE hint，吞吐可达 10 GB/s，但对 1 GB database hint 约 100 MB，需要客户端存储并在数据库更新时重新计算和分发。DoublePIR 减小 hint，但 throughput 较低且每次 query payload 限制为 1 byte。另一些 sublinear online-time PIR 如 Piano 可达到很高 throughput，但 offline phase 可能要求 server stream 整个 database 给 client，client storage 也与 database size sublinear 相关，不适合 resource-constrained clients（来源：正文 Section 8.2.1）。

#### 8.2.2 PIR with per-client server-side storage

另一类协议在 setup 前发送 auxiliary information，通常是 cryptographic keys，由 server 保存并在多次 queries 中摊销成本。代表工作包括 SealPIR、MulPIR、OnionPIR、Constant-weight PIR、Pantheon、FastPIR、Spiral variants 和 SparsePIR。HintlessPIR 与 YPIR 则去掉 client-specific storage，生成一个依赖数据库的大 preprocessed hint，由 server 用于回答所有 client queries（来源：正文 Section 8.2.2）。

## 9. Conclusion

论文提出 ZipPIR，一个 client-efficient single-server PIR protocol。它在客户端只保留 constant-size key/seed 的情况下，把 expensive offline computation 和 storage 委托给 server，使数据库更新无需与所有 clients 通信。核心技术是把 LWE ciphertexts 压缩为 small additive ciphertexts；该 compression technique 不只适用于 PIR，也适用于其他通过网络发送 LWE/RLWE ciphertext 的场景（来源：正文 Section 9）。

实验显示，compression 可达到最高 99% size reduction；ZipPIR online phase throughput 超过 3 GB/s，且不增加 client-side burden。作者据此认为，长期被认为低效的 Paillier/additive-scheme PIR 经过合适的 offline/online construction 后，可以与纯 lattice-based PIR 竞争（来源：正文 Section 9、Table 2、Table 4）。

## Ethical Considerations

作者认为 PIR 的主要正面影响是让 end-users 在 password leak checks、SCT auditing 等应用中保护敏感 metadata，同时降低 service providers 部署 privacy-preserving protocols 的计算和财务门槛。潜在负面影响是 bad actors 也可能利用 PIR 隐藏访问意图；但作者强调 PIR 只保护 query privacy，不绕过 data provider 已有 access control，因此风险可由现有安全层部分缓解（来源：Ethical Considerations）。

## Open Science

作者开源了 proposed protocols 的实现和实验评估 scripts，用于功能验证和 reproducibility；论文正文给出 GitHub repository 与 Zenodo record 链接（来源：正文 Section 5.3、Open Science）。