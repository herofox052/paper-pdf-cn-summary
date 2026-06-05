## 总体概括

这篇文章属于 cryptographic protocols / privacy-preserving computation 领域，研究对象是 `L∞ distance` 下的 unbalanced fuzzy Private Set Intersection (`fuzzy PSI`)。它要解决的问题是：现有 `fuzzy PSI` 多面向 balanced set，当一方集合远大于另一方时，通信量通常随大集合大小线性增长，难以用于 leaked password checking、biometric identification、location-based services 等场景。

作者的核心观察是：现有框架的主要通信瓶颈来自大集合一方传输完整 `OKVS`；如果 `OKVS` 是 sparse 的，小集合一方其实只需要通过 `BatchPIR` 私下取回少量解码位置。为此，论文重新定义 `spatial hashing`，提出 `H2-unique` 要求，即 `H2` 对每个输入只输出一个元素，并设计一个 non-interactive spatial hashing scheme 与一个 interactive spatial hashing protocol。基于这些 hashing 方案，作者构造了两个 unbalanced fuzzy PSI 协议：receiver 大集合时实现 `Fuzzy PSI(-CA)`，sender 大集合时实现 `Fuzzy PSI-SP`。

主要实验结论是：在 `(N, M, d, σ) = (2^20, 2^5, 2, 10)`、100 Mbps 网络下，non-interactive hashing 版 fuzzy PSI 将 Baarsen and Pu 的通信量从 16,128 MB 降到 0.35 MB；interactive hashing 版 fuzzy PSI 相比 Gao et al. 至少快 31×、通信至少低 1762×；fuzzy PSI-SP 相比 Piske et al. 在测试配置中 online runtime 提升 6.18× 到 101.04×，通信降低 4.43× 到 284.34×（来源：Abstract，Table 3，Table 4）。

## 1. Introduction

论文首先说明传统 `PSI` 只支持 exact matching，而现实应用经常需要 approximate matching，例如 biometric identification 中的 noisy feature vectors、vulnerable password detection 中与泄露密码的相似性检查。作者聚焦 `L∞ distance`，因为它能给出 worst-case guarantee，并自然对应 square-shaped geo-fencing 等 location-based services 场景。

文章强调 unbalanced setting 的实际重要性：例如 Rockyou leaked password dataset 可包含 millions of leaked passwords，而用户只检查 hundreds of personal passwords；如果直接使用 balanced fuzzy PSI 协议，通信会随大集合大小线性增长（来源：正文，Section 1）。

### 1.1 Motivation

作者把现有 `L∞` fuzzy PSI 框架拆成三部分：`fuzzy matching`、`spatial hashing` 和整合框架。朴素 fuzzy PSI 需要 `O(MN)` 比较；spatial hashing 用 `H1, H2` 将点映射到若干 hash 值，只在 hash 输出相交时做 fuzzy matching。其关键性质是 `Non-Conflict` 与 `Local Overlapping`：近点必须有 hash 交集，而同一方特定输入的 `H1` 输出应互不冲突（来源：Figure 2）。

作者指出，现有 Baarsen and Pu 的方案中，`h2 = 2^d` 或要求输入 `4σ apart`；Gao et al. 的 interactive spatial hashing 可做到 `h2 = 1`，但通信仍对两方集合大小线性。本文目标是让通信对大集合 `N_L` sublinear、对小集合 `N_S` linear，并通过 `H2-unique` hashing 使小集合方只需少量 `OKVS` decoding（来源：正文，Section 1.1；Table 1）。

### 1.2 Our Contributions

贡献一是重新形式化 `spatial hashing`，引入 `H2-unique`，即 `h2 = 1`。non-interactive 方案要求 `P1` 的输入至少 `T > 2σ` apart，将输入域划分为边长 `l = T - 2σ` 的 grid cells；`H1(x)` 是与以 `x` 为中心、半径 `σ` 的 `L∞ ball` 相交的所有 cell label，`H2(y)` 是 `y` 所在 cell label。该方案在 `T = 3σ` 时也能做到 `h2 = 1`，弥补已有方案空缺（来源：正文，Section 1.2；Section 3.1）。

贡献二是 interactive spatial hashing。它要求 `P1` 在至少一个维度 separated，`P2` 在所有维度 separated，并通过新功能 `Private Value Sum (PVS / FPVS)` 让 `P2` 计算自己的 `H2`。该协议达到 `h1 = h2 = 1`，通信为 `O(n2 d ∛(n1σ))` 量级，对 `P1` 的大集合大小 sublinear；在 `(n1, n2, d, σ) = (2^18, 2^5, 2, 10)`、100 Mbps 下，AHE-based 版本 online time 为 8.62 s、通信 0.34 MB，相比 Gao et al. 快 82×、通信降低 2000×（来源：Section 1.2；Table 2）。

贡献三是构造两个 unbalanced fuzzy PSI 协议：receiver 大集合时实现 `Fuzzy PSI(-CA)`，sender 大集合时实现 `Fuzzy PSI-SP`，均结合 `sparse OKVS` 与 `BatchPIR`。两类方案都依赖输入结构条件；作者认为这些条件可通过聚类点合并、调整 `σ` 或选择不同 hashing 方法来满足（来源：正文，Section 1.2；Table 1）。

## 2. Preliminary

本节定义符号、`BatchPIR`、`OKVS`、`fuzzy matching` 和 `fuzzy PSI` 功能，为后续协议提供组件。

### 2.1 Batch Private Information Retrieval

`PIR` 允许 client 私下取回 server database 中某个 index 的 entry；`BatchPIR` 支持一次取回多个 index，摊销通信更低。本文采用 Mughees et al. 的 `BatchPIR`，单条 retrieval 的通信复杂度为 `O(∛n)`，并在理论分析中忽略 batch retrieval 的进一步优化（来源：正文，Section 2.1）。

### 2.2 Oblivious Key-Value Store

`OKVS` 将 key-value set 编码成数据结构，并支持按 key 解码。本文需要 `randomness`、`linearity` 和 `sparsity`。具体使用 Raghuraman et al. 的 `3-Hash Blazing-fast OKVS`，其 sparse function 输出 Hamming weight `w = 3`，sparse part 大小 `s = O(n)`，dense part 大小 `d = O(log n)`（来源：正文，Section 2.2）。

### 2.3 Fuzzy Matching for L∞ Distance

`Fmatch` 允许 receiver 判断输入 `x` 与 sender 输入 `y` 是否满足 `||x - y||∞ ≤ σ`。论文引用 Baarsen and Pu 的协议实现 `Fmatch`，通信复杂度为 `O(dσ)`（来源：正文，Section 2.3；Figure 9）。

### 2.4 Fuzzy PSI Functionality

论文区分三种功能：`FFuzzy PSI` 输出 sender 中与 receiver 任一元素距离不超过 `σ` 的元素集合；`FFuzzy PSI-CA` 只输出该集合 cardinality；`FFuzzy PSI-SP` 输出 receiver 中与 sender 任一元素接近的元素数量或集合语义下的 sender privacy 版本（来源：Figure 1）。

## 3. Spatial Hashing functions for L∞ Distance

本节提出适合 unbalanced fuzzy PSI 的 `H2-unique spatial hashing`。功能要求包括 `Locally Overlapping` 和 `Non-conflicting`，但 hash 相交不保证真实距离一定小于 `σ`，因此后续仍需 fuzzy matching 或加密检查（来源：Figure 2）。

### 3.1 Our Non-interactive Spatial Hashing Scheme

non-interactive 方案设输入域为 `{0,...,2^u - 1}^d`，要求 `P1` 的任意两点 `L∞` 距离至少 `T > 2σ`，对 `P2` 无限制。它用边长 `l = T - 2σ` 的 grid cells 划分空间；`H1(x)` 输出与 `σ` 半径 `L∞ ball` 相交的所有 cell labels，`H2(y)` 只输出 `cell_l(y)`。令 `h = max{ceil((2σ+1)/l), 2}`，则 `h1 = h^d, h2 = 1`。作者证明该构造满足 `FSH`，并因 `H2` 单元素输出而适合结合 `BatchPIR`（来源：Section 3.1；Theorem 1）。

### 3.2 Our Interactive Spatial Hashing Protocol for High-Dimensional Inputs

non-interactive 方案在高维时 `h1 = h^d` 可能过大，因此作者提出 interactive 方案。其输入条件是：`P1` 的集合在至少一个维度 separated，`P2` 的集合在每个维度 separated。`P1` 对每个维度把所有 `L∞ ball` 投影区间合并成互不相交区间，并为每个区间分配随机值；`H1(x)` 是 `x` 各维对应随机值之和。`P2` 通过 `FPVS` 对每个 `y` 获取对应区间值之和，作为 `H2(y)`。该协议达到 `h1 = h2 = 1`（来源：Figure 3；Figure 4）。

### 3.3 Private Value Sum protocols

`FPVS` 允许 receiver 输入 `m` 个 key，sender 输入 `m` 个 key-value sets；如果每个 key 都存在，receiver 得到对应 value 的和，否则得到随机值。作者给出两种实现：`AHE-based PVS` 和 `OPRF-based PVS`。AHE-based 方案用 `additively homomorphic encryption` 加密 value，再通过 `sparse OKVS + BatchPIR` 让 receiver 只取解码所需 sparse positions；OPRF-based 方案用 `mp-OPRF` 生成掩码并同样用 `BatchPIR` 降低 OKVS 传输（来源：Figure 5；Figure 10）。

### 3.4 Complexity Analysis

`AHE-based PVS` 与 `OPRF-based PVS` 的通信复杂度相近：对 `m` 个大小为 `O(n)` 的 OKVS 各解码一个 key，总通信为 `O(m∛n)` 量级。interactive spatial hashing 中，`P2` 对 `n2` 个输入分别调用 `FPVS`，每次涉及 `d` 个 key 和 `n1(2σ+1)` 个 key-value pairs，因此整体通信对 `P1` 输入大小是 sublinear（来源：正文，Section 3.4）。

## 4. Unbalanced Fuzzy PSI Protocols

本节给出两个协议，分别覆盖 receiver 大集合 `N ≫ M` 与 sender 大集合 `M ≫ N`。作者指出，`FFuzzy PSI` 本身至少需要对 sender 集合大小线性通信，`FFuzzy PSI-SP` 至少需要对 receiver 集合大小线性通信；因此协议目标是对小集合线性、对大集合 sublinear（来源：正文，Section 4）。

### 4.1 Unbalanced Fuzzy PSI Protocol when the Receiver has a Larger Set

当 receiver 持有大集合 `W` 时，协议实现 `Fuzzy PSI` 和 `Fuzzy PSI-CA`。receiver 先生成 `H1(w)`，sender 生成单元素 `H2(q)`；receiver 将所有可能匹配位置编码进 `sparse OKVS`，value 是 `AEnc(pk, 0)`。sender 对每个 `q` 和每个维度通过 `BatchPIR` 解码相应 ciphertext 并同态求和；receiver 解密后，0 表示该 sender item 与某个 receiver item 在 `L∞` 距离 `σ` 内。`PSI-CA` 只输出 0 的个数，`PSI` 再通过 `1-out-of-2 OT` 取回匹配的 sender items（来源：Figure 6）。

该协议的安全性在 semi-honest model 下由 `IND-CPA` secure AHE、secure spatial hashing、PIR 与 OT 支撑。作者也指出 `FFuzzy PSI` 版本有 during-execution leakage：receiver 会在协议完成前获知 fuzzy intersection cardinality，但作者认为该泄漏弱于 exact intersection cardinality，并将消除该泄漏留作 future work（来源：Section 4.1；Theorem 5）。

### 4.2 Unbalanced Fuzzy PSI Protocol when the Sender has a Larger Set

当 sender 持有大集合 `Q` 时，协议实现 `Fuzzy PSI-SP`。sender 对自己的大集合生成 `H1(q)` 并把每个 hash label 映射到加密后的向量 `AEnc(pk, q)`，编码进 `sparse OKVS`；receiver 对每个 `w` 的 `H2(w)` 通过 `BatchPIR` 解码得到可能的 encrypted sender vector，再加随机 mask 后发给 sender 解密。之后双方调用 `Fmatch`：receiver 输入 masked `w`，sender 输入 masked decoded point；若距离在 `σ` 内，receiver 将该 `w` 加入交集输出（来源：Figure 7）。

安全性同样在 semi-honest model 下证明，并在 `Fmatch` hybrid model 中实现 `FFuzzy PSI-SP`；receiver 看到的 OKVS 信息由 encryption security 与 OKVS obliviousness 保护，sender 看到的 masked ciphertexts 由随机 mask 保护（来源：Theorem 6）。

### 4.3 Complexity Analysis

在 receiver 大集合的 fuzzy PSI 中，sender 只需从大小 `O(N d h1 σ)` 的 OKVS 中解码 `dM` 个 key，主要通信来自 `BatchPIR`；若使用 interactive spatial hashing，则 `h1 = 1`，同时 hashing 阶段也对大集合大小 sublinear。sender 大集合的 PSI-SP 中，receiver 从大小 `O(M h1 σ)` 的 OKVS 中解码 `N` 个 key，并额外调用 `N` 次 `Fmatch`，整体同样对大集合 sublinear、对小集合 linear（来源：Section 4.3；Table 1）。

## 5. Implementation and Performance

本节实现并评估 interactive spatial hashing、`Fuzzy PSI(-CA)` 与 `Fuzzy PSI-SP`。实验没有使用特定公开数据集作为输入内容，而是按不同集合大小、维度 `d`、阈值 `σ` 和输入结构条件生成/配置测试；主要指标是 online communication cost 和 online running time（来源：Section 5）。

### 5.1 Implementation Details

实验在单机上运行，硬件为 Intel Xeon Gold 6338 CPU 和 503 GB RAM；网络设置为 WAN，带宽 100 Mbps 或 10 Mbps，RTT 80 ms；每方用独立线程，单进程运行。安全参数为 computational security `κ = 128`、statistical security `λ = 40`。实现使用 C++、`3-Hash Blazing-fast OKVS`、`vectorized BatchPIR`、`LibOTe`、Intel Paillier Cryptosystem Library、`BLAKE3` 和 `Coproto`（来源：Section 5.1）。

### 5.2 Performance Comparison

interactive spatial hashing 对比 Gao et al. 时，在 `(n1, n2, d, σ) = (2^18, 2^5, 2, 10)`、100 Mbps 下，本文 AHE-based 方案通信 0.34 MB、online time 8.62 s，而 Gao et al. 为 763.29 MB、711.07 s；在 `(2^20, 2^5, 2, 10)` 下，本文仍为 0.34 MB、32.64 s，而 Gao et al. 通信超过 2000 MB 且因内存不足无法完成部分实验（来源：Table 2）。

`Fuzzy PSI(-CA)` 的 non-interactive 版本在 receiver `T = 3σ apart`、`(N, M, d, σ) = (2^18, 2^5, 2, 10)` 下通信为 0.35 MB，而 Baarsen and Pu 的 `2σ apart` 协议为 1008 MB；在 10 Mbps 下 online runtime 从 825.37 s 降到 144.80 s。receiver `T = 4σ apart`、`(2^20, 2^5, 2, 10)` 下，本文通信 0.35 MB、100 Mbps online time 252.21 s，而 Baarsen and Pu 为 16,128 MB、1293.41 s，并在 10 Mbps 下超过 3600 s（来源：Table 3）。

`Fuzzy PSI(-CA)` 的 interactive 版本相比 Gao et al.，在 `(N, M, d, σ) = (2^18, 2^5, 2, 10)` 下通信 0.96 MB、100 Mbps online time 32.12 s，而 Gao et al. 为 6769 MB、1427.93 s；论文概括称 across various parameter sets 至少获得 31× runtime improvement 和 1762× communication reduction（来源：Table 3；正文，Section 5.2）。

`Fuzzy PSI-SP` 在 sender 大集合场景中，对 `(N, M, d, σ) = (2^5, 2^20, 2, 10)`，non-interactive 版本通信 1.09 MB、100 Mbps online time 11.36 s，而 Piske et al. 为 309.93 MB、1147.77 s；这对应约 283× communication improvement 和 101× runtime improvement。Table 4 还显示 interactive PSI-SP 在更高维和不同 `σ` 下可运行，例如 `(2^8, 2^20, 6, 30)` 时通信 52.42 MB、100 Mbps online time 980.52 s（来源：Table 4；正文，Section 5.2）。

## Ethical Considerations

作者强调 multi-party computation 与本文 fuzzy PSI 协议都应在双方明确知情和同意下运行。潜在风险包括：非专家 client 误解 semi-honest threat model，或 server 在 illegal content detection 等场景中误导用户执行协议。作者建议在授权前清楚披露匹配数据库和安全模型，进行独立公开审计，并在添加新数据库前要求 judicial authorization。作者认为，在透明治理和合规框架下，该技术对 unbalanced privacy-preserving matching 的价值大于风险（来源：Ethical Considerations）。

## Open Science

论文声明代码已发布到 Zenodo：`https://doi.org/10.5281/zenodo.18223806`（来源：Open Science）。

## A. Related Work

相关工作从 Freedman et al. 的 fuzzy private matching 开始，早期多关注 `Hamming distance`，常用 homomorphic encryption 或 oblivious polynomial evaluation，但通常需要 `O(MN)` 通信和计算。Garimella et al. 引入 `spatial hashing`，将 `L∞` 下的 fuzzy PSI 从二次复杂度中解放出来，但仍需要输入 separation 条件。Baarsen and Pu 扩展了 spatial hashing 并结合 OKVS；Gao et al. 提出 interactive spatial hashing，使 `P1` hash 输出大小为 1，但通信仍对两方线性；Piske et al. 用 `distance-aware random OT` 实现 `PSI-SP`，但也依赖较强输入条件并面向 balanced setting（来源：Appendix A）。

## B. Preliminary

Appendix B 补充定义 `Additively Homomorphic Encryption`、`BatchPIR`、`OKVS`、`mp-OPRF` 和 `Fmatch`。这些定义支撑正文中的安全证明：AHE 需要 `IND-CPA security`，BatchPIR 保护 query indexes，OKVS 需要 correctness、obliviousness、randomness、linearity 和 sparsity，`mp-OPRF` 让 receiver 获得 `F(k, x)` 而不泄露输入给 sender（来源：Appendix B）。

## C. OPRF-based Private Value Sum Protocol

Appendix C 给出 `OPRF-based PVS` 完整协议。sender 为每个 set 加入随机 share `r_i` 且总和为 0，通过 `FOPRF` 对 receiver 的 keys 产生伪随机掩码，再把 masked values 编码进 sparse OKVS。receiver 用 `BatchPIR` 解码并减去 OPRF 输出；若所有 key 存在则得到真实 value sum，否则输出随机值（来源：Figure 10；Appendix C）。

## D. Probability of Separation under Uniform Distribution

Appendix D 分析输入点均匀分布时 separation 条件成立的概率。若 `U^d = [0, 2^u]^d`，`P` 包含 `n` 个独立均匀点且 `2σ(n-1)/2^u < 1`，则在每个维度 separated 的概率为 `(1 - 2σ(n-1)/2^u)^{nd}`，至少一个维度 separated 的概率为 `1 - (1 - (1 - 2σ(n-1)/2^u)^n)^d`（来源：Appendix D，Theorem 1）。

## E. Security Proofs

Appendix E 证明各协议在 semi-honest model 下的安全性。non-interactive spatial hashing 证明 `Locally Overlapping` 和 `Non-Conflicting`；interactive spatial hashing 在 `FPVS hybrid model` 中实现 `FSH`；AHE-based PVS 依赖 `IND-CPA` secure AHE、PIR security、OKVS randomness/obliviousness；OPRF-based PVS 依赖 secure OPRF 与 PIR；`Fuzzy PSI(-CA)` 和 `Fuzzy PSI-SP` 分别在相应 hybrid model 中实现目标功能（来源：Appendix E，Theorem 1-6）。