## 总体概括

这篇文章的大致领域是匿名消息系统和隐私区块链中的 Oblivious Message Retrieval (OMR)，核心目标是在不泄露收件人身份的前提下，让资源受限的 recipient 把消息检测与检索外包给单个不可信 detector。

它要解决的问题是：现有 single-server OMR 主要基于 BFV，吞吐量高但单条消息 latency 很高，而且并行性受 batch 和 BFV SIMD 结构限制。SophOMR 在 `D = 2^16, k = 50` 时 detector time 可到 `1.68 ms/msg`，但单条 latency 仍为 `76,065 ms`；PerfOMR latency 为 `88,742 ms`（来源：Table 2）。

作者提出 InstantOMR：用两层 TFHE functional bootstrapping 做 homomorphic clue decryption 和 homomorphic checking，再切换到标准 RLWE 操作用 SIMD-like coefficient encoding 完成 payload/index encoding。这样每条消息可以独立处理，从而获得低 latency 和接近最优的多核并行性。

主要结果是：InstantOMR 使用 Primus-fhe 实现时单条 latency 为 `274 ms`，估计使用 TFHE-rs 时为 `88 ms`；相对 SophOMR 单核 latency 约降低 `865×`，相对 PerfOMR 约降低 `1008×`（来源：Table 2，Section 6.4/6.5）。在 `180 cores` 下，估计 TFHE-rs 版本 detector time 为 `0.55 ms/msg`，优于 SophOMR `1.38 ms/msg`；但 single-core throughput 较 SophOMR 差，体现为 latency-throughput trade-off（来源：Table 2，Section 6.5）。

## 1 Introduction

文章指出，端到端加密只能隐藏消息内容，不能隐藏通信 metadata；在 private messaging 和 privacy-preserving blockchains 中，收件人身份泄露会被 traffic analysis 利用。OMR 的作用是让 recipient 上传 detection key，由 detector 在 bulletin board 上同态检测并生成 digest，recipient 再本地解码得到相关 payload；系统流程见 Figure 1。

现有单服务器 OMR 包括 PerfOMR 和 SophOMR，依赖 BFV homomorphic encryption。它们通过大 batch amortization 获得低 per-message throughput cost，但单条消息也必须承担大 batch range-check 的固定开销，因此 latency 高：SophOMR 单条约 `76 s`，PerfOMR 约 `89 s`（来源：正文，Section 1；Table 2）。作者提出的问题是：能否构造低 latency、最优并行、且不大幅牺牲 throughput 的 OMR。

### 1.1 Our Contribution

InstantOMR 的贡献有三点。第一，它按单条消息执行 homomorphic retrieval circuit，避免 BFV batch 带来的高 latency。第二，每条消息独立处理，因此只需 `c` 条消息即可充分利用 `c` 个 cores。第三，它采用 hybrid design：TFHE functional bootstrapping 负责 clue decryption/checking，RLWE operations 负责后续 homomorphic encoding。

实现方面，作者用 Primus-fhe 实现，并基于 TFHE-rs 做性能估计。结果显示：single-message retrieval 在 single core 下，InstantOMR 估计比 SophOMR latency 低 `864×`、比 PerfOMR 低 `1008×`；`180 cores` 下处理 `2^16` 条消息时，估计比 SophOMR 快约 `3×`、比 PerfOMR 快约 `13×`（来源：正文，Section 1.1；Table 2）。在 streaming setting 中，recipient wait time 可低于 `0.1 s`，而 prior schemes 至少约 `76 s`（来源：正文，Section 1.1/6.5）。

### 1.2 Related Work

OMR 由 Liu and Tromer 提出；Group OMR 扩展到多收件人；PerfOMR 用 RLWE 优化 clue generation；SophOMR 利用 HE SIMD 结构提升效率；另有工作关注 DoS-resistant OMR。本文与这些工作一样关注 single-server OMR，但不采用 BFV 作为主要 homomorphic checking 路径。Fuzzy Message Detection (FMD) 和 Private Signaling (PS) 是相关 primitive，但 FMD 安全性较弱，PS 依赖更强的环境假设（来源：正文，Section 1.2）。

## 2 Technical Overview

本节概述 InstantOMR 如何用 tailored TFHE 降低 homomorphic decryption/checking latency，并用 RLWE 完成 efficient encoding。核心思路是把 prior works 中 BFV 的 batch-oriented range check 替换为 per-message TFHE functional bootstrapping，然后只在适合 SIMD 的 encoding 阶段使用 RLWE。

### 2.1 OMR Setup

recipient 生成 lattice-based PKE key pair，并发布 `pkclue`；同时生成 FHE key pair，把 PKE secret key 加密为 detection key 的一部分。sender 使用 `pkclue` 加密 `(1, ..., 1)` 作为 clue。detector 的 Retrieve 分三步：homomorphic decryption、homomorphic checking、homomorphic encoding（来源：正文，Section 2.1；Figure 1）。

### 2.2 Homomorphic Decryption and Checking via Tailored TFHE

作者重新利用 TFHE functional bootstrapping：输入可以是任意 LWE-like vector，输出是加密 `f(m)` 的 ciphertext。第一层 bootstrapping 设计函数 `f`，使 pertinent clue 解密为 `1`，而 impertinent clue 大概率映射为 `0`，仅以 `1/p1` 概率映射为 `1`、`1/p1` 概率映射为 `-1`（来源：正文，Section 2.2）。

第二层 checking 先把 `ℓ` 个 ciphertext 相加：pertinent message 得到加密 `ℓ`，impertinent message 得到 `[-ℓ, ℓ-1]` 中的值，除非所有 clue component 都误映射为 `1`。再用第二个 negacyclic function `f2` 把 `ℓ` 映射为 `1`，其他值映射为 `0`，从而得到 pertinency vector PV（来源：正文，Section 2.2）。

### 2.3 Homomorphic Encoding via RLWE

如果继续用 TFHE gate bootstrapping 编码 payload，会非常昂贵，因为 payload encoding 可能需要数千次 gate bootstrapping。作者改用 RLWE plaintext-by-ciphertext multiplication：先把 LWE ciphertext 转换成 encrypting constant polynomial 的 RLWE ciphertext，再利用 polynomial coefficients 批量编码 index 和 payload（来源：正文，Section 2.3）。

index encoding 使用 bucket/accumulator/counter 技术：message 随机落入 bucket，counter 为 `1` 时可恢复唯一 index，collision 时丢弃；重复 `ℓmax` 次提高恢复概率。payload encoding 则生成随机矩阵 `M/W`，对 pertinent payload 做线性组合，recipient 通过已恢复的 indices 和 Gaussian elimination 解出 payload（来源：正文，Section 2.3）。

### 2.4 Limitations

InstantOMR 的主要限制是 single-thread throughput 低于 SophOMR。若只关心每 core throughput 且可处理大 batch，SophOMR 仍更合适。作者估计 InstantOMR 要达到 single-core SophOMR 的 throughput，需要 `180 cores` 的 Primus-fhe 实现，或约 `64 cores` 的 TFHE-rs 估计实现（来源：正文，Section 2.4）。InstantOMR 更适合 streaming、real-time updates、或消息数相对较小的场景。

## 3 Preliminaries

本节定义符号和同态操作。文章使用 `Zq`、LWE vector、RLWE polynomial ring `R = Z[X]/(X^N + 1)`，并用 `N, q, Q, p` 等参数描述 ciphertext dimension、modulus 和 plaintext modulus；Table 7 给出完整参数表（来源：Table 7）。

### 3.1 Homomorphic Operations

作者回顾 TFHE cryptosystem、HomTrace 和 RLWE plaintext multiplication，这些是 InstantOMR 的三个底层组件。

#### 3.1.1 TFHE Cryptosystem

TFHE 中 ciphertext 可视为 LWE/RLWE ciphertext。文章使用 functional bootstrapping、key switching、modulus switching 和 extract。特别地，functional bootstrapping 输出 RLWE ciphertext，便于后续直接进入 RLWE encoding；key switching 用于在不同 secret key 间转换，modulus switching 用于调整 ciphertext modulus，extract 用于从 RLWE ciphertext 中取出某个 coefficient 的 LWE ciphertext（来源：正文，Section 3.1.1）。

#### 3.1.2 Homomorphic Trace

`FHE.HomTrace` 把 `RLWE(m + Σ mi X^i)` 转为 `RLWE(m)`，即保留 constant term 并清除其他 coefficient。InstantOMR 在第二层 bootstrapping 后使用该操作，使 pertinency bit 成为 constant polynomial，便于后续 RLWE.ConstMul（来源：正文，Section 3.1.2）。

#### 3.1.3 RLWE Plaintext Multiplication

RLWE plaintext multiplication 支持用一个 plaintext polynomial 乘 RLWE ciphertext。若 ciphertext 加密的是 constant `m ∈ {0,1}`，乘以 polynomial 后相当于 SIMD-like 地选择或清零多个 coefficient。这正是 InstantOMR 用于 index/payload encoding 的效率来源（来源：正文，Section 3.1.3）。

## 4 Oblivious Message Retrieval (OMR)

本文采用标准 OMR interface：`GenParam`、`KeyGen`、`GenClue`、`Retrieve`、`Decode`。输入包括 security parameter `λ`、false positive rate `εp`、false negative rate `εn`、board size `D`、payload space 和 pertinent-message upper bound `k̄`（来源：正文，Section 4）。

威胁模型中，攻击者可读 public information、board messages、public keys 以及 detector-recipient 通信，也可生成消息。对 correctness/soundness，detectors、senders、recipients 被假设为 honest-but-curious；对 privacy，除受保护的 sender/recipient 外，其余 parties 可 malicious collude。DoS threat model 可用已有 [27] 技术增强，开销约 `20%-30%`（来源：正文，Section 4）。

现有 FHE-based OMR 的共同范式是：sender 用 `pkclue` 加密全 `1` 向量；detector 同态解密 clue、同态检查是否等于目标向量，得到 PV；最后用 PV 和 payloads 同态编码 digest。InstantOMR 的主要优化正是替换其中最昂贵的 homomorphic decryption/checking 阶段（来源：正文，Section 4；Figure 1）。

## 5 Our Construction, InstantOMR

本节给出完整 InstantOMR 构造，包括 setup、retrieve 中的两层 bootstrapping、index/payload encoding、正确性与安全性证明、参数选择以及 streaming 用法。

### 5.1 Setup

InstantOMR 使用两层 bootstrapping，因此 recipient 生成两组 LWE/RLWE secret keys：`s1, z1` 用于第一层，`s2, z2` 用于第二层。`pkclue` 是基于 `s1` 的 RLWE public key；`pkdetect` 包含 `BSK1`、`KSKz1→s2`、`BSK2` 和 `TraceKey`（来源：正文，Section 5.1；Algorithms 1-2）。

sender 的 `GenClue` 使用 RLWE 一次性加密 `ℓ` 个 `1`，而不是生成 `ℓ` 个 LWE ciphertext，从而降低 clue size。Table 1 中采用 `ℓ = 7`，`n1 = 512`，`q1 = 2048`，clue key 使用 Binary secret（来源：Table 1；Algorithm 3）。

### 5.2 Retrieval Algorithms Run by the Detector

detector 对 board 中每条消息独立执行：FirstLayerBoot 得到聚合后的 clue-decryption 结果，SecondLayerBoot 得到加密的 pertinency bit，随后把所有 message 的 pertinency bit 组成 PV，并执行 index/payload encoding（来源：正文，Section 5.2；Algorithm 8）。

#### 5.2.1 The First-layer Bootstrapping

第一层从 RLWE clue 中 extract 出 `ℓ` 个 LWE ciphertext，并对每个 ciphertext 执行 functional bootstrapping。pertinent message 的每个 component 应映射为 `1`；impertinent message 因看起来像随机 ciphertext，映射为 `1/-1/0` 的概率分别约为 `1/p1`、`1/p1`、`1-2/p1`。随后把 `ℓ` 个结果相加，并通过 key switching/modulus switching 切换到第二层参数（来源：正文，Section 5.2.1；Algorithm 4）。

#### 5.2.2 The Second-layer Bootstrapping

第二层判断第一层聚合结果是否等于 `ℓ`。若等于，则输出 encrypting `1`；否则输出 encrypting `0`。bootstrapping 后 ciphertext 可能包含无关 higher-degree coefficients，作者用 `FHE.HomTrace` 得到只含 constant term 的 RLWE ciphertext，以提升后续 encoding 效率（来源：正文，Section 5.2.2；Algorithm 5）。

#### 5.2.3 Encode the Pertinent Message Indices

index `k` 被分解为 base-`p3` digits，并编码成 polynomial `Poly(k)`，最后一个 coefficient 是 counter。每条 message 被随机 shift 到某个 bucket；若该 bucket counter 为 `1`，recipient 可恢复唯一 index；若 counter 为 `0` 表示空 bucket，若大于等于 `2` 表示 collision。为降低 collision，detector 重复 `ℓmax` 轮。实验参数中 `ℓmax = 25`、`Ns = 120`、`ℓs = 5`、`d = 2`（来源：Table 1；Section 5.2.3）。

#### 5.2.4 Encode the Pertinent Message Payloads

payload 被按 base `p3` 分解为 polynomial。detector 用 seed 生成随机矩阵 `W ∈ Zp3^{m×D}`，计算 `(W · diag(PLD)) · PV`，得到 `m` 个 RLWE ciphertext 形式的线性组合。recipient 根据已恢复的 pertinent indices 取出 `W` 的对应列，解线性方程 `W' · x = Dec(Cp)` 得到 payload。实验中 `m = 55`，每个 ciphertext 编码 `ℓcmb = 2` 个 combination（来源：Table 1；Algorithm 7）。

### 5.3 Our Full Construction

Algorithm 8 汇总完整协议：`GenParam` 选择参数，`KeyGen` 生成 clue/detection keys，`GenClue` 生成 clue，`Retrieve` 对每条消息运行两层 bootstrapping 并编码 digest，`Decode` 恢复 indices 和 payloads。

Theorem 5.1 说明在 RLWE hardness with circular security 假设下，InstantOMR 是 OMR scheme。completeness 依赖 clue 正确解密、第二层 bootstrapping 正确分类、encoding 无噪声溢出、bucket counter 不溢出、indices decoding 成功、线性组合独立；soundness 依赖 TFHE correctness 和 `1/p1^ℓ ≤ εp`；privacy 通过 hybrid argument 把 bootstrapping keys、clue key 和 clue 替换为随机样本（来源：正文，Section 5.3）。

### 5.4 Parameter Analysis

本节分析 FHE noise 和参数选择，目的是保证 bootstrapping、encoding 和 final decoding 都在噪声预算内，同时满足 security、false positive、false negative 和 digest correctness 约束。

#### 5.4.1 FHE Noise Analysis

作者分别给出 clue noise、first-layer bootstrapping noise、second-layer bootstrapping noise、index encoding noise 和 payload encoding noise 的方差表达式。不同于 BFV 只需按 multiplicative depth 粗略估计，TFHE 路径需要更细致地跟踪 bootstrapping、key switching、modulus switching、HomTrace 和 RLWE.ConstMul 的噪声增长（来源：正文，Section 5.4.1）。

#### 5.4.2 Parameter-choosing Strategy

参数选择需满足：`λ`-bit security；最终噪声不超过 `Q2/(2p3)`；`n1,n2,N1,N2` 优化 bootstrapping runtime；`1/p1^ℓ ≤ εp`；第一层 bootstrapping 的 false negative 控制在 `εn/ℓ`。实验参数满足 `128-bit security`，设 `k̄ = k = 50`、payload size `612 bytes`、false negative probability `2^-30`、false positive probability `2^-20`（来源：Section 6.1；Table 1）。

### 5.5 Streaming Updates

在 streaming setting 中，recipient 预先上传 detection key 和 `k̄`，detector 对新到消息即时处理。InstantOMR 每条消息独立处理，因此 recipient 上线时只需等待上线瞬间新到的 `t'` 条消息，等待时间为 `t' · T`。作者给出 Bitcoin-scale 例子：`t' < 7`，single-core server 等待时间 `< 1 s`，`t'`-core server `< 100 ms`；prior works 至少约 `52 s`（来源：正文，Section 5.5）。

## 6 Evaluation

实验评估 InstantOMR 的 latency、throughput、parallelizability、TFHE-rs 估计性能和应用 trade-off。主要 baseline 是 PerfOMR 和 SophOMR。

### 6.1 Methodology

InstantOMR 用 Primus-fhe 实现；PerfOMR 和 SophOMR 使用作者代码在同一 Google Compute Cloud `c3d-highcpu-360` 实例上运行，该机器有 `180 cores` 和 `708 GB memory`。InstantOMR 处理 `2^16` messages 即使使用 `180 cores` 也只需 `≤3 GB memory`（来源：Section 6.1/6.2）。评估设置包括 `D = 2^16`、`k = 50`、payload `612 bytes`，并对 message count 和 thread count 做变化实验（来源：Section 6.1；Table 2）。

### 6.2 Benchmark

Table 2 是核心结果。对于 `D = 2^16, k = 50`，PerfOMR latency `88,742 ms`、detector time `7.34 ms/msg`；SophOMR single-core latency `76,065 ms`、detector time `1.68 ms/msg`；SophOMR `180 cores` latency `52,846 ms`、detector time `1.38 ms/msg`。InstantOMR Primus-fhe latency `274 ms`，`180 cores` detector time `1.69 ms/msg`；estimated TFHE-rs latency `88 ms`，`180 cores` detector time `0.55 ms/msg`（来源：Table 2）。

size trade-off 方面，InstantOMR clue key `720 bytes`、clue `714 bytes`，明显小于 PerfOMR/SophOMR 的约 `2.2-2.6 KB` clue/key；detection key `113 MB` 与 SophOMR `114 MB` 接近；digest `825 KB` 大于 SophOMR `263 KB` 和 PerfOMR `567 KB`（来源：Table 2）。这意味着 InstantOMR 对小 payload 或交易大小敏感的应用有 clue-size 优势，但 digest size 更大。

runtime breakdown 显示，Primus-fhe single-message 总计 `274 ms`，其中 first-layer boot `164 ms`、second-layer boot `110 ms`、encoding `0.127 ms`；estimated TFHE-rs 总计 `88 ms`，其中 first-layer `69 ms`、second-layer `19 ms`、encoding `0.127 ms`（来源：Table 3）。两层 bootstrapping 占总 runtime 超过 `99.85%`，encoding 小于 `0.15%`（来源：正文，Section 6.2；Table 3）。

### 6.3 Multithreading

InstantOMR 的多线程优势来自 message-level independence：增加 thread count 可显著提升 throughput，Figure 3 展示 Primus-fhe 版本 detector total time 随 cores 增加下降。作者指出 BFV-based schemes 只有当消息数超过 ring dimension `32768` 或 `65536` 后才自然支持 message-level 多线程；要充分利用 `180 cores` 可能需要超过千万条消息（来源：Section 6.3）。

SophOMR 的 OpenFHE 实现支持多线程，但在同机上 latency 只提升 `<1.5×`，total runtime 约 `1.2×`；InstantOMR 在 `180 cores` 下达到与 SophOMR 类似或更好的 throughput，若有足够多 cores，总 runtime 可接近单条消息 latency（来源：Section 6.3；Figure 3；Table 2）。

### 6.4 Estimation with TFHE-rs

TFHE-rs 比 Primus-fhe 更快，但不易支持本文所需的 non-black-box TFHE usage，例如输入/输出 ciphertext 参数不同。因此作者用相近参数 benchmark TFHE-rs 的两层 bootstrapping 并估计 InstantOMR runtime。Table 4 显示 first bootstrapping 从 Primus-fhe `22.83 ms` 降到 TFHE-rs `9.82 ms`，second bootstrapping 从 `106.07 ms` 降到 `15.18 ms`（来源：Table 4）。

由于 `ℓ = 7`，两层 bootstrapping 的估计加速比为 `(22.83×7 + 106.07)/(9.82×7 + 15.18) ≈ 3.17`；结合 Table 3 中 bootstrapping 占比超过 `99.85%`，作者认为 TFHE-rs 版本至少可快 `3×`（来源：Table 3；Table 4；Section 6.4）。Tables 5 和 6 给出 TFHE-rs 第一层、第二层 bootstrapping 的估计参数（来源：Tables 5-6）。

### 6.5 Applications and Trade-offs

InstantOMR 最适合低 latency、小 `D` 或 streaming 场景。single-thread 下，Primus-fhe 版本在 message count 小于约 `256` 时，总 runtime 和 latency 都优于 PerfOMR/SophOMR；estimated TFHE-rs 版本在小于约 `900` 条消息时保持优势（来源：Section 6.5；Figure 2）。

大规模 accumulated messages 下，InstantOMR single-core throughput 不如 SophOMR。作者建议 hybrid 使用：SophOMR 处理已累积的大 batch，InstantOMR 处理新到消息，从而兼顾 batch throughput 和 real-time latency（来源：Section 6.5）。

streaming 例子中，若 recipient 上线当秒有 `t'` 条新消息，estimated TFHE-rs InstantOMR 等待时间为 `t' · 88 ms`。Bitcoin-scale `t' ≤ 7` 时等待约 `600 ms`，若 detector 有 `t'` 个 cores，可低至 `88 ms`；prior works streaming 等待至少约 `76 s`，InstantOMR 优势为 `123×`，或在 `t'`-core detector 下为 `864×`（来源：Section 6.5）。Zcash 例子中，若用户在 `11/07/2025` 离线，会有 `20,408` transactions 待处理；prior constructions 因小于 ring dimension 需约 `2 minutes`，InstantOMR 可因预处理而近乎即时返回。`11/13/2025` 的 `73,826` Zcash transactions 中，SophOMR 可预处理 `65,536`，但剩余 `8,290` 仍需约 `2 minutes`，InstantOMR 可处理剩余增量（来源：Section 6.5）。

## Ethical Considerations

作者认为 InstantOMR 不改变 private messaging 的安全/隐私模型，只是把 recipient 本可本地执行的 retrieval 更高效地外包，因此不引入本质上新的风险。潜在滥用来自匿名通信系统本身，而非 OMR primitive；InstantOMR 可能降低使用成本，但不会扩展攻击者能力。作者按 Menlo Report 原则讨论 beneficence、respect for persons、justice、respect for law and public interest，并认为收益大于有限风险（来源：Ethical Considerations）。

## Open Science

作者提供匿名 repository，包含完整实现并支持复现 Section 6 的评估结果；论文接收后计划发布非匿名 public version，并提交 artifact evaluation（来源：Open Science）。

## A Additional Related Works

附录补充比较了其他相关方向。Homerun 是 two-server OMR，效率高，但依赖 two non-colluding semi-honest servers；近期并行工作加强 malicious security，但 runtime 接近 SophOMR 且仍需 non-colluding servers。FMD 提供较弱 decoy-based guarantee；Private Signaling 依赖 TEE 或类似 Homerun 的环境假设。PIR 与 OMR 不同：PIR 假设 recipient 知道要查询的 index，而 OMR 要在 recipient 不知道消息位置时由 detector 扫描全部 board 并返回所有 pertinent messages。附录还说明 BFV/BGV SIMD batching 是 prior OMR 高吞吐但高 latency 和并行受限的根源（来源：Appendix A）。