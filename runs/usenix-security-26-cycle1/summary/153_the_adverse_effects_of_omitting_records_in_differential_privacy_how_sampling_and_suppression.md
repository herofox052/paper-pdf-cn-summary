## 总体概括

这篇文章的大致领域是 differential privacy (DP) 中的 preprocessing，重点研究 sampling 和 suppression 这类“省略记录”的操作如何影响 privacy–utility tradeoff。  
它要解决的问题是：虽然 uniform Poisson sampling 在 DP 中有著名的 privacy amplification 效果，但这种放大是否真的能在固定 privacy level 下通过减少噪声带来更好 utility。  
研究动机是：实践和理论中常假设 sampling 的隐私收益可以转化为效用收益；作者发现，对经典 DP mechanisms 和 clustering 任务而言，省略记录本身造成的 utility loss 往往超过噪声减少带来的收益。  
作者的核心方法包括两部分：第一，实验比较不使用 sampling 的机制 `M` 与使用 sampling 后重新校准噪声的 `M ◦ S`；第二，将 sampling 泛化为 suppression，推导任意 suppression algorithm 对 unbounded approximate DP privacy parameters 的影响，并实验评估一种 outlier-score suppression。  
重要成果包括：在 Laplace、Gaussian、exponential、report noisy max 以及 k-median、DPLloyd 等机制上，固定 privacy level 下 sampling 后的 utility 通常更差；targeted suppression 也没有改善 tradeoff，且通常比 uniform Poisson sampling 更差；理论上，越能根据数据库内容灵活删除 outliers 的 suppression，越容易导致 privacy parameters 退化（来源：Figure 1、Figure 2、Figure 3，正文 Section 3、5、6）。

## 1 Introduction

论文指出，DP 中的 sampling 常被视为 privacy amplification 工具：若 `M` 是 `(ε, δ)-DP`，对输入先做 uniform sampling `S` 后，`M ◦ S` 可以得到更小的 privacy parameters。因此常见直觉是：为了达到同样的目标 privacy level，可以让 `M` 加更少噪声，从而提升 utility。作者质疑这一点，因为 `M ◦ S` 的误差有两部分：DP perturbation 的噪声，以及 `S` 删除记录造成的信息损失。

作者首先实验检验 uniform Poisson sampling 是否真的改善 utility，覆盖经典 DP mechanisms，包括 Laplace、Gaussian、exponential、report noisy max，以及此前被 sampling “amplified”的 clustering mechanism。结果显示，在相同 privacy parameters 下，有 sampling 的版本 utility 更差，说明 privacy amplification 带来的噪声减少不足以补偿记录删除造成的 utility loss（来源：正文 Section 1、Figure 1）。

随后，论文引入 statistical disclosure control (SDC) 中的 suppression，即选择性删除更“脆弱”或 outlying 的 records。作者推导任意 suppression algorithm 对 `M ◦ S` privacy parameters 的影响，并实验发现，测试的 suppression 也不能改善 privacy–utility tradeoff；多数情况下，uniform Poisson sampling 反而是 tested suppression methods 中 utility loss 最小的删除方式（来源：正文 Section 1、Section 5、Section 6）。

## 2 Preliminaries and Background

### 2.1 Differential Privacy

论文使用 pure differential privacy (`ε-DP`) 和 approximate differential privacy (`(ε, δ)-DP`)。定义采用标准形式：对所有 neighboring databases `D, D'` 和所有输出事件 `A`，机制 `M` 满足  
`P{M(D) ∈ A} ≤ e^ε P{M(D') ∈ A} + δ`。若 `δ = 0`，则为 `ε-DP`。

论文主要关注 unbounded DP，即相邻数据库通过添加或删除一条 record 得到，满足 `|D Δ D'| = 1`。作者强调较小的 `ε` 和 `δ` 表示更强隐私，并引用常见经验范围：可接受 privacy level 通常在 `ε ≤ 2` 且 `δ < 1/|D|` 附近（来源：正文 Section 2.1）。

### 2.2 Sampling in DP

Sampling 是 SDC 中的 non-perturbative masking method，也被广泛用于 DP 的 privacy amplification。对于 Poisson sampling，每条记录以固定概率 `p` 被采样；若 `M` 是 unbounded `(ε, δ)-DP`，则 `M ◦ S` 可达到 tight privacy parameters `(ln(1 + p(e^ε - 1)), δp)-DP`，即 `e^ε - 1` 和 `δ` 被 `p` 缩小（来源：正文 Section 2.2）。

论文还回顾了 bounded DP 下的 sampling without replacement (SWOR)、cluster/stratified sampling、DP-SGD 中的 Poisson sampling，以及针对 Rényi DP 和 Gaussian/Laplace mechanisms 的 sampling 分析。作者特别指出，近期 Räisä et al. 对 DP-SGD 的研究已发现，在固定 privacy level 下，较少 sampling 反而更好；本文将这一观察扩展到更多 canonical DP mechanisms 和 clustering 场景（来源：正文 Section 2.2）。

## 3 The Effect of Uniform Sampling on Utility

本节研究 uniform Poisson sampling 的 privacy amplification 是否能在固定 privacy level 下提升 utility。比较对象是无 sampling 的 `M_{ε,δ}` 与使用 sampling 后重新校准噪声的 `M_{ε'',δ''} ◦ S`。为保证两者都满足相同 `(ε, δ)-DP`，作者根据 Poisson sampling amplification 反推出 `ε''` 和 `δ''`，从而让 sampling 版本能加入更少噪声（来源：正文 Section 3）。

### 3.1 Experiment Setup

实验覆盖两类机制。

第一类是统计量计算中的 canonical DP mechanisms。Mean computation 使用 NoisyAverage，由两个独立机制分别保护 sum query 和 count query，再用 noisy sum 除以 noisy count；使用 Laplace 或 Gaussian mechanisms。Mode computation 使用 report noisy max (RNM) 和 exponential mechanism；RNM 分别考虑 Laplace noise、exponential noise，以及在 disjoint support 情况下可构造的 Gaussian variant（来源：正文 Section 3.1）。

第二类是 clustering。作者测试 Gupta et al. 的 DP k-median algorithm，以及 Blum et al. 的 DP Lloyd’s algorithm，即 DPLloyd。DPLloyd 通过每轮用 Laplace NoisyAverage 计算 centroids 来实现 DP（来源：正文 Section 3.1）。

Utility metrics 统一设置为“越大越差”。Mean 使用 mean percent error (MPE)；mode 使用返回错误 mode 的概率；k-median 使用每条记录到最近 median 的平均 L2 distance；DPLloyd 使用 normalized intracluster variance (NICV)（来源：正文 Section 3.1）。

数据集包括 Adult、Census、Irish。Adult 大小为 `32,561`，使用 `age` 和 `hours-per-week`；Census 大小为 `1,080`，使用 `FEDTAX` 和 `FICA`；Irish 大小为 `66,666`，使用 `Age` 和 `Education`。各列 value range 和 sensitivity bounds 见 Table 1，例如 Adult `age` 范围 `17–90`、sensitivity bounds `0–125`，Adult `hours-per-week` 范围 `1–99`、bounds `0–100`（来源：Table 1）。

DPLloyd 在 Adult 的六个 numeric columns 上运行，`k = 5`，所有值 min-max normalized 到 `[-1, 1]`。k-median 使用合成二维数据：从 `{1,...,100}^2` 中以四个随机 accumulation points 为中心、`σ = 10` 采样 `100` points，归一化 sensitivity 为 `1`，并设 `k = 4`（来源：正文 Section 3.1）。

### 3.2 Experiments and Results

实验设置为 `ε ∈ {0.25, 0.5, 1, 2}`；Gaussian mechanism 使用 optimal Gaussian mechanism，且 `δ = |D|^{-2}`；sampling rate `p ∈ {0.01, 0.02, ..., 0.99}`。每个配置下，mean 和 DPLloyd 重复 `500` 次，mode 重复 `2,000` 次，k-median 重复 `20` 次，并报告均值（来源：正文 Section 3.2）。

主要结果是：对所有 tested mechanisms、databases、privacy parameters 和几乎所有 sampling rates，`M_{ε'',δ''} ◦ S_p` 的 utility guarantees 都差于 `M_{ε,δ}`。Figure 1 以 Adult `age` 为代表展示了 NoisyAverage with Laplace mechanisms、RNM with Laplace noise 和 DPLloyd 的结果；阴影表示均值的 95% confidence interval，mode 使用 95% Wilson CI（来源：Figure 1）。

Mean computation 中，sampling 后的 MPE 仍然很小：当 sampling rate 大于 `0.4` 时低于 `0.25%`，即使接近 `0` 的激进 sampling rate 也低于 `2%`，但始终比不 sampling 更差。Mode computation 对数据分布更敏感：Adult `hours-per-week` 中 mode 占比超过一半时，两者错误率都可为 `0`；但 Adult `age` 这类更分散的数据中，RNM with Laplace 的 failure probability 从低于 `18%` 增至多数 sampling rates 下超过 `60%`。DPLloyd 也因 sampling 出现 utility degradation，但与其他机制相比，在多数 sampling rates 下差距更小，约在 `p = 0.1` 附近出现 spike（来源：正文 Section 3.2、Figure 1）。

结论是，在作者测试的机制中，若目标是固定 privacy level 下优化 privacy–utility tradeoff，直接使用 `M` 通常优于依赖 sampling amplification 的 `M ◦ S`（来源：正文 Section 3.2）。

## 4 Introducing Suppression to DP

本节将 sampling 泛化为 suppression。作者的动机是：uniform sampling 随机删除记录会损失 utility，但如果能策略性删除 hardest-to-protect records 或 outliers，也许可以减少 utility loss 或改善 privacy–utility tradeoff。Suppression 在 k-anonymity 等 syntactic privacy notions 中已被用于改善 tradeoff，但在 DP 中尚未系统研究（来源：正文 Section 4）。

### 4.1 The Suppression Algorithm

论文将 suppression 定义为一个算法 `S`，输入数据库 `D`，输出 `D` 的某个 subset；输出可以是 deterministic 或 randomized。该定义不限制删除过程，也不要求不同数据库上的 `S(D1)` 与 `S(D2)` 有任何关系，因此覆盖任意删除 records 的方式，也包含传统 sampling（来源：正文 Section 4.1）。

作者区分 database-independent suppression 和 database-dependent suppression。前者中同一 record 或 record subset 的删除概率不依赖其所在数据库，例如基于公开阈值删除所有年龄超过某个值的人；state-of-the-art sampling algorithms 通常属于 database-independent，且很多是 uniform。后者中，同一 record 的删除概率可随数据库变化，例如根据数据库均值、counts 或 outlier score 删除记录；这种方式更适合删除 outliers，但也更可能影响 DP privacy parameters（来源：正文 Section 4.1）。

### 4.2 The Suppression Problem

作者将 sampling 的 privacy amplification problem 扩展为 suppression problem：给定 unbounded `(ε, δ)-DP` 机制 `M` 和 suppression algorithm `S`，`M ◦ S` 的 privacy 和 utility guarantees 是什么？尤其需要知道哪些条件下 `M ◦ S` 仍满足 approximate DP，以及其 privacy parameters 是否优于 `M`（来源：正文 Section 4.2）。

关键困难是 database-dependent suppression。DP 必须保护任意 neighboring databases 之间的变化；如果 `S(D)` 与 `S(D')` 因一条记录的差异而行为显著不同，那么这种差异本身会消耗 privacy budget。作者在 Section 5 从理论上分析 privacy，在 Section 6 从实验上分析 utility（来源：正文 Section 4.2）。

## 5 The Effect of Suppression on Privacy

本节研究 suppression 如何改变 privacy guarantees。设 `M` 满足 unbounded `(ε, δ)-DP`，作者推导 `M ◦ S` 何时满足 unbounded `(ε_S, δ_S)-DP`。这些 bounds 独立于具体机制 `M`，因此是对所有 DP mechanisms 的 worst-case bounds（来源：正文 Section 5）。

作者强调，`S` 自身通常不满足 DP，不能直接使用 DP composition rules。尤其在 pure DP 中，由于 `S` 只输出输入数据库的 subsets，除非删除所有记录，否则 `S(D)` 可能输出 `S(D')` 不可能输出的 subset，从而违反 pure DP；但 `M ◦ S` 仍可能满足 DP（来源：正文 Section 5）。

### 5.1 Deterministic Suppression

对于 deterministic suppression，Theorem 5.1 给出 `M ◦ S` 的 privacy parameters。影响因素有两个：一是将 `M` 的 domain 限制到 suppression 输出范围可能带来的 privacy improvement；二是 suppression 本身作为 preprocessing 改变 neighboring databases 距离带来的 privacy cost。该 cost 由 suppression sensitivity `Δ_S S` 描述（来源：Theorem 5.1，正文 Section 5.1）。

Theorem 5.1 表明，若 `M|_S` 是 `(ε_S, δ_S)-DP`，则 `M ◦ S` 满足大致随 `Δ_S S` 放大的 privacy bound；当 `δ=0` 时仍保持 pure DP，但 `ε` 会按 sensitivity 放大。该 bound 对所有 suppression algorithms 是 tight 的，只要相应条件满足（来源：Theorem 5.1、Proposition A.1）。

Example 5.2 用 Laplace mechanism 说明：若 deterministic suppression 降低了 query sensitivity，可能通过 domain reduction 降低噪声；但只有当 sensitivity reduction 足以抵消 `Δ_S S` 时才有隐私收益。对于 counting query 这类 sensitivity 不会因 domain reduction 改变的机制，则无法从该机制层面获益（来源：Example 5.2）。

作者指出，database-independent deterministic suppression 的 sensitivity 为 `1`，因此不会放大 privacy parameters；但许多有意义的 database-dependent outlier deletion 会有很大甚至无限 sensitivity。例如删除距离其他记录平均距离超过阈值的 records，或删除平均距离最大的前 `P%` records（`P ≤ 50`），都可能有 `Δ_D S = ∞`，从而无法得到可管理的 DP guarantees（来源：正文 Section 5.1、Proposition A.2）。

### 5.2 Probabilistic Suppression

本节将 deterministic suppression 视为 probabilistic suppression 的特例，并给出适用于任意 randomized suppression 的分析。Theorem 5.3 在 support condition 下给出 `M ◦ S` 的 `(ε_S, δ_S)` bound；证明思路是对 `S(D)` 的可能输出用 total probability 展开，再用 `M` 的 DP property 比较相邻数据库输出概率（来源：Theorem 5.3，正文 Section 5.2）。

Theorem 5.3 总是保证 `δ_S ≤ δ`，但 `ε_S` 可能小于、等于或大于 `ε`。因此 suppression 不一定提供 privacy amplification；它更准确地描述了 suppression 如何改变 privacy parameters。若相邻数据库之间 `S(D)` 和 `S(D')` 的输出概率比值较小，则 `ε_S` 较小；若同一 subset 在相邻数据库下出现概率差异很大，`ε_S` 会增大（来源：Theorem 5.3，正文 Section 5.2）。

该定理对 Poisson sampling 给出 tight bound，也覆盖 deterministic sensitivity 为 `1` 的情况。更一般的 Theorem A.5 处理不满足 support condition 的 suppression，但 privacy parameters 可能进一步增加，且会失去 `δ_S ≤ δ` 或 pure DP 保持的保证（来源：正文 Section 5.2、Theorem A.5）。

### 5.3 Distance-Based Probabilistic Suppression

作者提出 outlier-score suppression：给定 bounded normalized distance `d: X × X → [0,1]`，选择 `m, M ∈ (0,1)` 且 `m ≤ M`，将距离变换到 `[m, M]`。对数据库 `D` 中每个 record `x`，定义 `out_D(x)` 为其与数据库中所有 records 的平均 transformed distance；然后独立地以概率 `out_D(x)` 删除该 record。`M - m` 越大，表示越强地区分 inliers 和 outliers；当 `M = m` 时退化为 uniform Poisson sampling（来源：正文 Section 5.3）。

Theorem 5.4 给出该 suppression 下的 privacy parameters：若 `M` 是 `(ε, δ)-DP`，则 `M ◦ S` 是 `(ε_S, δ_S)-DP`，其中 `δ_S = δ(1 - m)`，`ε_S` 只依赖 `ε, m, M`，不依赖具体机制 `M` 或 distance `d`。该 theorem 的 proof 是 computer assisted，并在网格 `m, M ∈ {0.01, ..., 0.99}`、`ε` 覆盖 `0` 到 `100` 的多组取值上验证到误差 `2 · 10^{-7}`（来源：Theorem 5.4，正文 Section 5.3）。

Figure 2 展示 `ε ∈ {0, 0.5, 1, 2}` 时 `ε_S(ε,m,M)` 随 `m, M` 的 contour plots。蓝色区域表示 `ε_S ≤ ε`，即存在 privacy amplification；但随着 `M - m` 增大，`ε_S` 增大，且当 `m → 0` 或 `M → 1` 时趋向无穷。结论是，越强地区分 outliers，privacy degradation 越明显（来源：Figure 2）。

### 5.4 The Impact of Suppression on Privacy

本节总结理论含义：suppression 在 DP 中可以提供 privacy amplification，但不是总能提供；DP 必须保护 neighboring databases 之间的任意差异，因此越灵活、越依赖数据库内容的 suppression，越容易提高 privacy parameters。Deterministic database-dependent suppression 尤其脆弱，可能产生很大甚至无限 sensitivity；probabilistic suppression 相对温和，但若删除概率在相邻数据库间变化剧烈，也会导致 privacy degradation（来源：正文 Section 5.4）。

作者还指出，uniform suppression 通常能获得更低 privacy parameters；outlier-score suppression 的 privacy amplification 不可能超过 deletion probability 下界对应的 uniform Poisson sampling amplification（来源：正文 Section 5.4、Proposition A.9、Corollary A.10）。

## 6 The Effect of Suppression on Utility

本节实验评估 suppression 是否能像理论上希望的那样，通过删除 outliers 并减少 DP noise 来提升 utility。作者认为 deterministic suppression 难以公平比较：database-independent 策略往往需要预设全局知识，database-dependent 策略又可能造成巨大 privacy budget。因此实验聚焦 Section 5.3 的 outlier-score suppression（来源：正文 Section 6）。

### 6.1 Experiment Description and Setup

实验沿用 Section 3 的 mechanisms、utility metrics、datasets、privacy parameters 和重复次数。为保证 `M ◦ S` 与 `M` 在同一 privacy level 下比较，作者根据 Theorem 5.4 反推出 `ε''` 和 `δ''`，使得 `M` 先以更弱 privacy、更少噪声运行，再经 suppression 后整体满足目标 `(ε, δ)-DP`。当 `ε < ε_S(0,m,M)` 时无法反解，因此图中有未填充区域（来源：正文 Section 6.1）。

Distance functions 按任务选择。Mean computation 使用绝对差；mode computation 使用 discrete metric，使 count 更高的 values 更不容易被删除；clustering 使用 L2 distance，与机制分配 clusters/medians 和 utility metrics 一致（来源：正文 Section 6.1）。

### 6.2 Experimental Results

作者绘制 `u(M,D) - u(M ◦ S,D)`，其中 utility metric 越大表示越差。因此图中正值表示 suppression 后更好，负值表示 suppression 后更差。实验在 `m, M ∈ {0.1, ..., 0.9}` 网格上计算，颜色中 yellow 表示 `0`，red 表示 suppression 更差，green 表示 suppression 更好；蓝线表示 `ε_S(ε,m,M)=ε`（来源：正文 Section 6.2、Figure 3）。

总体结果是，几乎没有点显示 outlier-score suppression 改善 utility。即使在 privacy amplification 已经被转化为较低噪声的区域，`M ◦ S` 仍通常差于 `M`。多数情况下，utility loss 最小的点在 diagonal 附近，即 `m = M` 的 uniform Poisson sampling；这意味着在删除相似比例 records 时，outlier-score suppression 通常比 uniform sampling 更差（来源：正文 Section 6.2、Figure 3）。

具体来看，NoisyAverage with Laplace noise 几乎没有 utility gain，但 MPE difference 很小，通常低于 `0.6` percentage points，有时低至 `0.021` percentage points。RNM with Laplace noise 在 Adult `age` 上损失显著，错误返回 mode 的概率差异最高达到 `87.9` percentage points。Clustering 的 k-median 和 DPLloyd 也显示同样趋势：`M ◦ S` 通常比 `M` 更差；DPLloyd 在 `m = M = 0.1` 且 `ε = 0.25, 0.5` 时出现极小改善，但作者认为可能是低参数下的 rounding errors（来源：正文 Section 6.2、Figure 3）。

### 6.3 The Impact of Suppression on Utility

作者总结，outlier-score suppression 的 privacy amplification 不能普遍转化为 utility gain。删除 records 造成的 utility loss 在测量中权重大于 DP perturbation 的减少；这一现象甚至出现在 NoisyAverage 这类 utility loss 绝对值很小的实验中（来源：正文 Section 6.3）。

一个反直觉例子是 mode computation：作者专门选择 discrete metric，让 count 高的 mode values 更不容易被删除，理论上应提高 mode 的相对频率；但数据库总大小减少使 mode count 更接近其他 values，最终仍显著降低 utility。作者认为，non-uniform suppression 的 privacy amplification 比 uniform suppression 更弱，因此可减少的噪声更少，这解释了为什么它往往比 uniform Poisson sampling 更差（来源：正文 Section 6.3）。

## 7 Conclusion

论文结论是：虽然 sampling 可能带来降低 time complexity 等 orthogonal benefits，但在本文研究的 privacy–utility tradeoff 中，经典 DP mechanisms 不使用 sampling 时 consistently 优于使用 sampling 后重新校准噪声的版本。Suppression 在 k-anonymity 等框架中的积极效果并不能直接迁移到 DP，因为 DP 必须考虑所有 neighboring databases 的变化；越灵活、越依赖数据库内容的 deletion strategy，越可能带来更弱 amplification 或 privacy degradation（来源：正文 Section 7）。

作者认为，Section 5 的 theorem 给出了任意 record omission strategy 对 DP privacy guarantees 的系统刻画；Section 6 的实验则显示 outlier-score suppression 与 sampling 类似，固定 privacy level 下 utility 被降低。由于测试机制包括许多 DP mechanisms 的 canonical building blocks，作者预期该现象可能扩展到更多机制，但也承认未来需要研究其他 suppression strategies、其他 mechanisms，以及 bounded DP、Rényi DP 等变体（来源：正文 Section 7）。

## Ethical Considerations

作者说明实验使用 synthetic databases 或公开、已匿名化的 standard databases，来源包括 US Census 和 Irish Census Data，不涉及直接 human/animal participation，也不试图 deanonymize 或 link data。研究结果不削弱已有机制的 privacy guarantee，只是指出 sampling/suppression 可能无法改善 utility，因此主要影响 data curators 和 practitioners 对 sampling-based mechanisms 的设计与再评估（来源：Ethical Considerations）。

作者也承认 empirical evaluation 可能存在偏差，因此使用多个 mechanisms、databases、parameters 和多次迭代；结论范围限于 unbounded DP 下 sampling 和本文 suppression 的 privacy–utility tradeoff，其他场景、suppression algorithms 或 DP variants 可能不同（来源：Ethical Considerations）。

## Open Science

作者公开 artifact，DOI 为 `10.5281/zenodo.17977527`，包含 sampling 和 suppression 实验代码、Theorem 5.4 数值计算代码、绘图代码，以及实验使用的数据集。论文长版本包含完整 proofs 和全部实验 plot gallery，位于 `arXiv:2601.05180`（来源：Open Science）。