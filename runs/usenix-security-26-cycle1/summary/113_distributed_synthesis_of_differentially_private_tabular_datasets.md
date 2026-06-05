## 总体概括

这篇文章的大致领域是 privacy-preserving data synthesis，具体聚焦于 vertically distributed setting 下的 differentially private tabular data synthesis (DP-TDS)。

它要解决的问题是：当敏感表格数据的不同 attributes/columns 分散在多个互不信任的数据拥有者处时，如何在不集中原始数据的情况下生成具有 differential privacy 保证、且能保留跨属性相关性的 synthetic tabular dataset。

研究动机来自两个效率瓶颈：第一，现有 vertically distributed DP-TDS 方法 CaPS 使用 generic MPC 计算 two-way marginals，需要枚举所有取值组合，计算所有 two-way marginals 的通信和计算复杂度为 `Oλ(m^2 n u^2)`；第二，在 MPC 中高效生成 secret-shared Geometric / discrete Gaussian noise 很困难，现有 bitwise sampling 方法 round complexity 很高（来源：正文，Section 1）。

作者的核心方法是设计两个 primitives：一是基于 distributed point function (DPF) 的 secure two-way marginal computation，将 one-hot vector 压缩为 DPF keys，并让服务器本地计算 outer product，从而避免 server-server communication；二是基于 cumulative distribution function (CDF) table 的 batched inverse-CDF noise generation，通过 secure sorting 和 parallel segmented scan 一次性生成多份 secret-shared noise。作者将这两个组件集成到 distributed AIM 中，并加入 domain compression 与 report noisy max with Geometric noise（来源：Table 1、Table 2、Figure 4、Figure 6、Algorithm 1）。

重要成果包括：在 `n=10^4, m=14, u=100` 的设置下，所有 two-way marginals 可在 `133.63s` 内计算，比 CaPS 快 `10^5×`，比 Sort-count 快 `33×`；生成 `2^14` 个 `σ=30` 的 secret-shared discrete Gaussian samples 需要 `13.41s`，比 state-of-the-art protocol 快 `69×`；在 UCI Adult dataset 上，端到端 distributed AIM 在 WAN 设置下用 `24.12min` 合成数据，而 CaPS 被估计需要 `57 days`；utility 与 centralized AIM 基本一致（来源：正文，Section 1.1；Table 4；Table 5；Table 6）。

## 1. Introduction

论文首先介绍 DP tabular data synthesis (DP-TDS)：它生成与原始表格数据统计性质相近的 synthetic dataset，用于 machine learning、SQL queries 等 downstream tasks，同时不额外消耗 privacy budget。以 AIM 为例，centralized DP-TDS 会计算 one-way marginals 和 two-way marginals，迭代选择当前 synthetic dataset 中拟合最差的 marginal，加入 DP noise 后交给 PGM 等生成算法更新 synthetic dataset（来源：正文，Section 1）。

核心挑战发生在 vertically distributed setting：每个数据拥有者只持有某些 columns。如果各方独立运行 DP-TDS，则跨属性 correlation 会丢失；但如果用 MPC 计算 two-way marginals，CaPS 这类 generic MPC 方法需要扫描所有 value combinations，代价很高。论文指出，在 `n=10^4, m=14, u=20` 时，CaPS 计算所有 two-way marginals 约需 `44.7 hours`，Sort-count 仍需 `18.6 minutes`（来源：正文，Section 1）。

### 1.1 Results and Contributions

作者的贡献分为三个层面。第一，提出 DPF-based two-way marginal computation：在 `n=10^4, m=14, u=100` 的 real-world tabular dataset 设置中，所有 two-way marginals 可在 `133.63 seconds` 内计算，分别相对 CaPS 和 Sort-count 提升 `10^5×` 与 `33×`（来源：正文，Section 1.1）。

第二，提出 CDF-based noise generation：可生成 `2^14` 个 `σ=30` 的 secret-shared discrete Gaussian samples，耗时 `13.41 seconds`，相对现有 protocol [16] 提升 `69×`（来源：正文，Section 1.1）。

第三，作者实现 distributed AIM，在 Adult dataset 上运行。Adult 有 `48,843 records`，Cartesian product domain size 为 `6×10^17`；系统在 WAN 设置下 `24.12 minutes` 完成合成，CaPS 被估计为 `57 days`，且 synthetic data 在 machine learning 和 conditional SQL queries 上与 centralized AIM utility 相当（来源：正文，Section 1.1；Table 5；Table 6）。

### 1.2 Technical Overview

DPF-based marginal computation 的关键观察是：two-way marginal `M_{a,b}` 可以写成每条记录对应 one-hot matrix 的求和。客户端为每个 column value 生成 DPF keys，服务器本地 full-domain evaluation 得到 secret-shared one-hot encodings，再用 replicated secret sharing 的 local multiplication 计算 outer product。这样 client-server communication 为 `Oλ(mn log u)`，server-server communication 为 `0`，server computation 为 `Oλ(mnu)`（来源：Table 1）。

Noise generation 的关键是用 precomputed CDF table 做 inverse-CDF sampling。朴素方法对每个 sample 线性扫描 CDF table，代价为 `O(ds)` communication；作者将所有 random values 与 CDF table 拼接、排序，再用 parallel segmented scan 传播对应 sample value，使通信降为 `O((d+s)p)`。与 ODO / Ostack sampling 相比，作者的 discrete Gaussian protocol 为 `O(dφ + φ^{3/2}/ε)` communication 和 `O(log(d+1/ε)+φ)` rounds，Geometric protocol 为 `O(dφ + φ^2/ε)` communication 和同阶 rounds（来源：Table 2）。

端到端系统还将 AIM 中的 exponential mechanism 替换为 report noisy max with Geometric noise，以避免 MPC 中昂贵的 secure exponential function，并加入 domain compression 以降低 marginal domain size 和提升 utility（来源：正文，Section 1.2）。

## 2. Preliminaries

### 2.1 Notation

论文定义了后续使用的符号：`D` 是 `n×m` 表格，`n` 为 records 数，`m` 为 attributes 数；`U_a` 是 attribute `a` 的 domain；`N(σ)` 和 `G(σ)` 分别表示 discrete Gaussian distribution 与 Geometric distribution；`F_V` 与 `f_V` 分别表示 CDF 与 PMF（来源：正文，Section 2.1）。

### 2.2 Problem Statement and Threat Model

问题设定为 vertically distributed dataset：共有 `m` 个 clients，每个 client 持有一个 column `Col_i`，目标是在不互相泄露 columns 的情况下生成满足 DP 的 synthetic dataset `D_syn`。协议中有 `3` 个 servers 接收 secret-shared inputs 并运行 MPC protocol `Π`；servers 最终获得 `D_syn`（来源：正文，Section 2.2）。

威胁模型是 semi-honest adversary，可腐化一个 server 和任意数量 clients。安全性通过 real/ideal world 的 secure emulation 定义：若任意 real-world adversary 的 view 都可由 ideal-world simulator 生成并计算不可区分，则协议 securely emulates 相应 ideal functionality（来源：正文，Section 2.2）。

### 2.3 Differential Privacy

论文定义 `(ε,δ)-DP`，并引入 computational differential privacy ((ε,δ)-CDP)：如果协议 `Π` securely emulates 某个满足 `(ε,δ)-DP` 的 ideal functionality，则 `Π` 满足 `(ε,δ)-CDP`。证明中还使用 zero-concentrated differential privacy (zCDP)，以继承 centralized DP-TDS 的 privacy accounting（来源：正文，Section 2.3）。

### 2.4 Secret Sharing

协议使用 additive secret sharing `JxK` 和 replicated secret sharing `⟨x⟩`。`Convert(JxK)` 可将 additive shares 转为 replicated shares；replicated shares 支持 local multiplication：三个服务器可无需交互地把 `⟨x⟩` 和 `⟨y⟩` 的乘积计算为 additive shares `JxyK`。该性质是 DPF-based marginal computation 中本地计算 outer product 的基础（来源：正文，Section 2.4）。

论文还抽象使用 `FArith`、`FSort` 和 `FShuffle`：`FArith` 支持 rand、gt、abs 等 arithmetic MPC；`FSort` 用 three-party radix sorting 实现，通信 `Oλ(np)`、rounds `O(p)`；`FShuffle` 支持 oblivious shuffle，通信 `O(n)`、rounds `O(1)`（来源：正文，Section 2.4）。

### 2.5 Distributed Point Function

Distributed Point Function (DPF) 将 point function `f_{α,β}` secret-share 为多个 keys。本文使用 three-party DPF：`Gen(1^λ, α, β)` 输出三个 keys；服务器 `P_i` 用 `Eval` 在输入 `x` 上得到 `f_{α,β}(x)` 的 replicated secret share。任意单个 key 都不泄露 special point `α` 和 value `β`（来源：正文，Section 2.5）。

底层 DPF construction 的 key generation 和 evaluation 复杂度与 `log |G_in|`、`log |G_out|` 相关；full-domain evaluation 可展开 GGM tree 并复用中间 seeds，从而降低重复路径计算成本（来源：正文，Section 2.5）。

## 3. Ideal Functionality for Data Generation

本节定义用于数据生成的 ideal functionality `F_DPMarginal`。它初始化时计算所有 one-way marginals 和 two-way marginals；每次调用时，从当前 intermediate synthetic dataset `D'` 计算 candidate marginals，与真实 marginals 比较 `ℓ1` distance，加入 Geometric noise 后选择 noisy score 最大的 marginal，再向该 marginal 加 discrete Gaussian noise 并释放 selected index 与 noisy marginal（来源：Figure 1）。

该 functionality 基于 MWEM / AIM 的 marginal-based synthesis 思路，但为了适合 MPC 做了两点替换：用 report noisy max with Geometric noise 替代 exponential mechanism；用 discrete Gaussian noise 替代 continuous Gaussian noise。作者指出这些替换不会造成 utility loss，并在 Section 7.3 实验验证（来源：Figure 1；Table 6）。

隐私结论是：`F_DPMarginal` 满足 `(ρ1+ρ2)-zCDP`，并可由 zCDP-to-DP 转换得到 `(ε,δ)-DP`。因此后续协议只需 securely emulate `F_DPMarginal`，即可得到 computational DP 保证（来源：正文，Section 3）。

## 4. Secure Marginal Computation

本节解决第一个关键组件：如何高效、安全地计算 distributed columns 上的 marginals，尤其是 two-way marginals。

### 4.1 Competing Approaches

CaPS 的 linear scan 方法为每个 column pair 初始化大小为 `u_a u_b` 的 marginal matrix，对每条记录扫描所有 entries 找到对应位置并加一。该方法安全但昂贵：若统一 domain size 为 `u`，所有 attribute pairs 的通信和计算复杂度为 `Oλ(m^2 n u^2)`（来源：正文，Section 4.1）。

Sort-count 方法先对每个 column pair 排序，让相同 value combinations 连续出现，再扫描计数；为保证所有组合都存在，还需附加 `U_a×U_b` 中所有可能组合。它将每个 two-way marginal 的代价变为 `Oλ((n+u^2)log u)`，但仍需对所有 column pairs 重复，总代价为 `Oλ(m^2(n+u^2)log u)`（来源：正文，Section 4.1；Figure 10）。

### 4.2 DPF-based Marginal Computation

作者方法将每条记录 `(Col_a[i], Col_b[i])` 展开为两个 one-hot vectors，再计算 outer product 得到 one-hot matrix，最后对 `n` 条记录求和得到 `M_{a,b}`。Figure 3 用 Gender 和 Age 示例说明：每条记录贡献一个只有一个位置为 1 的 matrix，所有 matrices 相加得到 two-way marginal（来源：Figure 3）。

在协议 `Π_Marginals` 中，每个 client `c` 为每条记录 `Col_c[i]` 生成 DPF key tuple `{k_{c,i}}`，并发送给三个 servers。servers 对每个 key 做 full-domain evaluation 得到 `⟨v_c^i⟩`；one-way marginal 是 `∑_i ⟨v_a^i⟩`；two-way marginal 是 `∑_i (⟨v_a^i⟩ × ⟨v_b^i⟩)`，其中 outer product 可本地完成（来源：Figure 4）。

复杂度方面，当 `|G_in|=u`、`|G_out|=O(n)` 且 `log n < λ` 时，`Π_Marginals` 需要每个 client `Oλ(n log u)` PRG calls、每个 server `Oλ(mnu)` PRG calls、总 client-server communication `Oλ(mn log u)` bits，并且没有 server-server communication。相对 CaPS 和 Sort-count，它把对 columns 数量 `m` 的通信依赖从 quadratic 降为 linear（来源：Theorem 4.1；Table 1）。

## 5. Noise Generation Protocol

本节解决第二个关键组件：在 MPC 中高效生成 secret-shared discrete Gaussian / Geometric noise。作者以 discrete Gaussian 为主介绍，Geometric protocol 直接沿用同一 CDF lookup 思路。

### 5.1 Sampling with CDF Table

基础方法是 inverse-CDF sampling：服务器预先构造 CDF table `T`，其中 values `x_i∈[-s,s]` 按顺序排列，CDF values 用 `p`-bit fixed-point 表示。服务器共同生成 secret-shared uniform random number `r`，并与 CDF table 逐项比较，从而找到对应 noise value（来源：正文，Section 5.1）。

朴素 CDF lookup 对单个 sample 需要 `O(s)` communication 和 `O(s)` rounds；生成 `d` 个 samples 时通信为 `O(ds)`。作者随后通过 sorting 和 segmented scan 将 table scan 批处理化（来源：正文，Section 5.1）。

### 5.2 Batched Lookup

协议 `Π^N_Noise` 的流程是：先构造大小 `2s+1` 的 truncated discrete Gaussian CDF table；生成 `d` 个 secret-shared random values；将 CDF values 与 random values 拼接后按 key 排序；由于 CDF 单调，random values 会落在相应 CDF 区间附近；再用 parallel segmented scan 把最近的合法 sample value 传播给 dummy positions；最后 compact 并 shuffle，以消除顺序相关性（来源：Figure 6；Table 3）。

参数设置上，作者选择 truncation parameter `s=⌈σ·sqrt(2 ln 2(λ+2+log d))⌉`，CDF precision `p=⌈λ+log d+log(2s+1)+ln2+1⌉`，使 `d` 个输出 samples 与 perfect distribution `N^d(σ)` 的 statistical distance 至多为 `2^{-λ}`（来源：正文，Section 5.2；Appendix D）。

安全与复杂度结论包括：`Π^N_Noise` 在 `(FArith,FSort,FShuffle)` hybrid model 中 securely emulates `F^N_Noise`；若 `φ=λ+log d`，discrete Gaussian sampling 的 communication 为 `O(dφ+σφ^{3/2})`，round complexity 为 `O(log(d+σ)+φ)`。Geometric sampling 采用相同 CDF lookup，但 truncation 参数不同，communication 为 `O(dφ+σφ^2)`，round complexity 同为 `O(log(d+σ)+φ)`（来源：Theorem 5.1；Theorem 5.2；Corollary 5.3）。

## 6. Putting Things Together

### 6.1 Protocol for DP Marginal

协议 `Π_DPMarginal` 将 DPF marginal computation 与 noise generation 结合。初始化时，clients 发送 DPF keys，servers 调用 `Π_Marginals` 得到所有 one-way 和 two-way marginals 的 secret shares，并将 two-way marginals 转为 replicated shares。每次调用时，servers 根据 public intermediate synthetic dataset `D'` 计算 candidate marginals；用 `FArith.abs` 计算真实 marginals 与 synthetic marginals 的 `ℓ1` distance；加入 Geometric noise 后用 argmax 选择 marginal；再用 discrete Gaussian noise 扰动该 marginal 并输出（来源：Figure 7）。

安全结论是：`Π_DPMarginal` 在 `(FArith,FNoise)` hybrid model 中 against semi-honest adversary controlling one single server securely emulates `F_DPMarginal`，因此满足 `(ε,δ)-CDP`（来源：Theorem 6.1；Corollary 6.2）。

### 6.2 Compressing Domain Size

由于 two-way marginal 的大小依赖 attribute domain size，作者引入 `data_preprocessing()` 做 domain compression。每个 client 本地计算 one-way marginal，加入 discrete Gaussian noise，若某个 category 的 noisy count 低于阈值（例如 `3σ`），则将其归入新 category `"rare"`。这样可减少 domain size，最坏情况下新 domain size `û_i=O(n)`（来源：正文，Section 6.2；Algorithm 3）。

### 6.3 End-to-end Synthesis

端到端 Distributed SDG 流程见 Algorithm 1：每个 client 先本地 preprocessing，然后随机初始化 `D_0`；每轮 `t` 调用 `Π_DPMarginal(D_{t-1}; m, ρ1/T, ρ2/T)` 得到 noisy marginal `M̃_t`，再用 `generate()` 更新 synthetic dataset。clients 在发送 DPF keys 后可以 offline；servers 负责后续迭代。论文用均匀 budget split 简化表达，但实际 AIM 可使用自身的 budget allocation strategy（来源：Algorithm 1；正文，Section 6.3）。

## 7. Experimental Evaluation

实验在 AWS `c5a.8xlarge` 上运行，机器配置为 `64 GB RAM`、`32 vCPUs`。作者模拟 WAN setting，带宽最高 `0.5 Gbit/s`，latency 为 `50 ms`（来源：正文，Section 7）。

### 7.1 Two-way Marginal Computation

实验比较 DPF-based protocol、CaPS 和 Sort-count。数据为 generated datasets，固定 `m=14`，变化 `n∈[10^3,10^4]` 与 `u∈[20,200]`；指标为 global communication 与 wall-clock running time。CaPS 由于代价高，作者只测 single two-way marginal，并估算全部 `C(14,2)=91` 个 marginals 的成本（来源：正文，Section 7.1）。

结果显示，作者方法相对 CaPS 至少有 `4` 个数量级通信提升和 `5` 个数量级运行时间提升；相对 Sort-count，通信提升 `122×∼1218×`，运行时间提升 `30×∼290×`。在该设置下，DPF keys 总大小为 `19.17 MB∼213.66 MB`，且协议只需一轮 client-server communication，无 server-server communication（来源：Figure 8；正文，Section 7.1）。

### 7.2 Noise Generation

Noise generation 实验比较 CDF-dGauss、CDF-Geo、ODO-dGauss 和 ODO-Geo。所有协议用 MP-SPDZ 实现；ODO protocols 在 binary replicated secret shares over `Z_2` 中运行，作者 CDF protocols 在 `64-bit prime field` 中运行；安全参数设为 `λ=32`，相当于向 DP failure probability `δ` 增加 `2^{-32}`（来源：正文，Section 7.2）。

当 `n=2^14, σ=30` 时，CDF-dGauss 用时 `13.41s`、通信 `1998.6 MB`、`4,234` rounds；CDF-Geo 用时 `14.05s`、通信 `2128.32 MB`、`4,342` rounds；ODO-dGauss 用时 `932.65s`、通信 `76.10 MB`、`12,017,375` rounds；ODO-Geo 用时 `535.49s`、通信 `44.69 MB`、`7,159,845` rounds（来源：Table 4）。

作者承认 CDF protocols 的 communication 不优于 ODO protocols，但 round count 大幅降低，因此在高 latency WAN 中更快。论文还报告，在相同参数下用 replicated-BMR 跑 ODO-based discrete Gaussian sampling 需要 `9 hours` 和 `33GB` communication（来源：Table 4；正文，Section 7.2）。

### 7.3 End-to-end Synthesis

端到端实验将 `Π_DPMarginal` 集成到 distributed AIM。数据集为 UCI Adult，包含 `48,843 rows`、`14 attributes`，attribute domain size 范围为 `2∼100`。本地 `data_preprocessing()` 与 `generate()` 使用 [36] 的代码；实现基本遵循 AIM，只替换 marginal computation、selection 和 measurement 为本文协议（来源：正文，Section 7.3）。

效率上，在 `ε=1` 时，distributed AIM 总时间 `24.12 min`、总通信 `44946.51 MB`、总 rounds `1,037,871`；其中 Marginals 用时 `2.37 min`、通信 `542.28 MB`、`1` round；ABS 用时 `8.21 min`、通信 `21289.89 MB`、`857,710` rounds；Noise 用时 `6.27 min`、通信 `12.45 MB`、`132,805` rounds；Argmax 用时 `0.08 min`、通信 `787.87 MB`、`47,355` rounds；Generate 用时 `7.19 min`。作者指出 ABS 成为瓶颈，因为 AIM 需要计算所有 `ℓ1` distances 支持后续 selection（来源：Table 5；正文，Section 7.3）。

Utility 实验中，作者随机抽取 `39,073` 条 records（80%）用于 synthesis，`9,771` 条 records（20%）作为 test set。Conditional Query 使用类似 SQL Join / GroupBy 的查询并报告 `ℓ1 error`；Machine Learning 使用 synthetic dataset 训练 MLP、CatBoost、XGBoost 和 Random Forest，并报告平均 classification accuracy（来源：正文，Section 7.3）。

结果显示，Ours 与 centralized AIM utility 基本一致。Query Error 上，AIM/Ours 在 `ε=0.1,0.5,1,5,10` 下分别为 `10.92%/10.59%`、`7.06%/7.75%`、`4.65%/4.52%`、`1.72%/2.08%`、`1.80%/1.84%`。ML Accuracy 上，Non-DP 为 `86.47%`；AIM/Ours 分别为 `82.17%/81.66%`、`82.87%/83.39%`、`85.07%/84.96%`、`85.42%/85.38%`、`85.90%/85.77%`（来源：Table 6）。

## 8. Related Work

Centralized DP-TDS 分为 marginal-based methods 和 deep learning methods。Marginal-based 方向包括 MWEM、PrivBayes、MST、DPSyn、PrivSyn、PrivMRF、AIM，以及将 synthesis 视为 optimization 的 FEM、RAP/RAP++；deep learning 方向包括 DP-GAN、PATE-GAN、DP-CGAN、GEM 和 DP-MERF（来源：正文，Section 8）。

Distributed DP-TDS 通常沿用 centralized algorithms，但需要在数据分布式持有时高效实现 protocol。Horizontal setting 中已有 MPC-based MWEM 和 federated AIM 变体；vertical setting 中作者认为最相关工作是 CaPS，但其依赖 generic MPC，效率不足。论文也指出 horizontal marginal computation 可化约为 secure histograms，已有 Prio/Precio/DPrio 等相关 protocol（来源：正文，Section 8）。

## 9. Conclusion

论文提出了面向 distributed setting 的 efficient differentially private tabular data synthesis protocol。核心贡献是 DPF-based marginal computation 和 CDF-based noise generation 两个 primitives，并将其集成到 distributed AIM。实验表明，该协议在 utility 上匹配 state-of-the-art centralized methods，同时相对 prior decentralized method 提升多个数量级，使 distributed DP data synthesis 更接近实用规模（来源：正文，Section 9）。

## Open Science

作者公开 artifact，包含协议实现和复现实验结果的 scripts，地址为 `https://doi.org/10.5281/zenodo.18218427`（来源：Open Science）。

## Ethical Considerations

作者说明实验使用 UCI Adult dataset，其许可证为 CC BY 4.0；效率评估中的 synthetic/generated datasets 使用 Python standard random library 生成，不涉及额外个人或敏感数据，也不涉及 human subjects（来源：Ethical Considerations）。

论文也讨论了 stakeholders：数据拥有者和数据主体获得 rigorous DP guarantees，但 DP 不是绝对隐私，仍可能泄露 population-level statistical characteristics；作者建议高度敏感应用使用保守 privacy budgets，例如 `ε≤0.1`。对 downstream analysts，DP noise 会带来 utility loss，因此 synthetic data 应视作原始数据的近似，关键决策需考虑不确定性（来源：Ethical Considerations）。

## Appendix

### A. Distribution Definitions

附录定义 discrete Gaussian distribution `N(σ)`、Geometric distribution `G(σ)` 和 statistical distance。Discrete Gaussian 的 PMF 与 `e^{-x^2/(2σ^2)}` 成正比；Geometric distribution 使用 `α=e^{-1/σ}` 表示 success probability；statistical distance 定义为两个 finite distributions PMF 差的 `1/2` 倍总和（来源：Appendix A）。

### B. Zero-Concentrated Differential Privacy

附录给出 zCDP 定义、sequential composition、discrete Gaussian mechanism 的 zCDP 保证、zCDP-to-DP 转换，以及 DP-to-zCDP 转换。这些命题支撑 Section 3 和 Section 6 的 privacy proof（来源：Appendix B）。

### C. Details of Sort-count

附录将 Sort-count protocol 改写为 two-way marginal computation：对每个 column pair 追加所有 possible value combinations，按两个 keys 排序，compact 后计算 counts，再由 two-way marginals 求 one-way marginals。总通信复杂度为 `O(m^2(n+u^2)log u)`（来源：Figure 10；Appendix C）。

### D. Configuration of Truncation and CDF Precision Parameters for `Π^N_Noise`

附录推导 `s` 与 `p` 的选择，使 truncation error 与 fixed-point CDF precision error 各自至多 `2^{-λ}/2`，总 statistical distance 至多 `2^{-λ}`。最终条件为 `s ≥ σ·sqrt(2 ln 2(λ+2+log d))` 与 `p ≥ λ+log d+log(2s+1)+ln2+1`（来源：Appendix D）。

### E. Parallel Segmented Scan

附录描述 segmented_scan：输入 secret-shared payload `t'` 与 binary flag `b`，通过 up sweep 和 down sweep 将有效 values 传播给 dummy positions。MPC 实现中通信为 `O(n)`，rounds 为 `O(log n)`（来源：Algorithm 2；Appendix E）。

### F. From Semi-honest to Malicious Security

作者说明协议可扩展到 malicious security：multi-party DPF 可结合 sketching technique；three-party sorting 有 malicious version，可用 MACs 验证 shares；comparison、multiplication、absolute value 等 MPC sub-protocols 可使用 MP-SPDZ 中已有 malicious-secure variants（来源：Appendix F）。

### G. Deferred Proofs

附录给出主要证明。`F_DPMarginal` 的 `(ρ1+ρ2)-zCDP` 来自 selection 的 report noisy max with Geometric noise 与 measurement 的 discrete Gaussian mechanism 的 sequential composition；`Π^N_Noise` 的 correctness 依赖 Appendix D 的 statistical distance bound，security 依赖 hybrid functionalities；`Π_DPMarginal` 的 secure emulation 依赖 DPF security 与 secret shares simulator（来源：Appendix G）。

### H. Details of Domain Compression Algorithm

附录给出 `data_preprocessing` 细节：计算 one-way marginal，加入 discrete Gaussian noise，低于 `3σ` 的 categories 被并入 `rare`，最后返回 encoded column 和 compressed domain。由于处理后的 column 仍作为后续 `Π_DPMarginal` 输入而不直接发布，因此不造成额外 privacy leakage（来源：Algorithm 3；Appendix H）。