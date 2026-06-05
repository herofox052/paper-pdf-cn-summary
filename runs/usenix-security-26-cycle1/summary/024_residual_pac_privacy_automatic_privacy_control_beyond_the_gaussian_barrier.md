## 总体概括

这篇文章的大致领域是 formal privacy、information-theoretic privacy 和 automatic privatization。它要解决的问题是：现有 PAC Privacy 自动加噪算法 Auto-PAC 依赖 Gaussian mutual information upper bound，这个界在非 Gaussian 输出上通常保守，导致 privacy budget 被浪费、噪声过大、utility 下降。

研究动机是，DP 需要 worst-case sensitivity，很多复杂机制中难以计算；PAC Privacy 可以通过 black-box simulation 做 instance-based privacy control，但 Auto-PAC 的 Gaussian surrogate bound 只有在未扰动输出为 Gaussian 且噪声为 independent Gaussian 时才 tight，否则存在 Gaussianity gap。作者先提出两个 post-processing gap correction 方法：Donsker-Varadhan (DV) representation 和 sliced Wasserstein distance (SWD)。但这些方法只能事后节省预算，不能从根本上避免保守性。

核心方法是提出 Residual-PAC Privacy (R-PAC)，用 f-divergence 描述 adversarial inference 后“剩余”的隐私，而不是只度量泄漏量；当 f-divergence 取 KL divergence 时，R-PAC 可由 conditional entropy 表征。作者进一步提出 Stackelberg Residual-PAC (SR-PAC)，把加噪机制设计成 leader-follower Stackelberg game：Leader 选择 noise distribution 以最小化 utility loss，Follower 选择 decoder 以推断原始数据；均衡解对应满足 conditional entropy budget 的最优扰动。

重要成果包括：理论上证明 Auto-PAC 的 tightness 受 Gaussian barrier 限制；SR-PAC 在非 Gaussian 机制输出下能严格少于 Auto-PAC 的噪声，且实现 exact leakage-budget alignment；实验上，在 CIFAR-10、CIFAR-100、MNIST、AG-News 上，SR-PAC 在相同 β 下保持更高 accuracy、使用更小 `E[∥B∥₂²]`，并且其 achieved conditional-entropy budget 几乎落在 target line 上；在 Iris 和 Rice mean-estimation 任务中，SR-PAC 也比 DP、Auto-PAC、Efficient-PAC 使用更小噪声（来源：Figure 1，Figure 2，正文 Section 6）。

## 1 Introduction

文章指出，数据驱动系统输出可能泄漏敏感信息。DP 提供 input-independent worst-case indistinguishability，但需要 global sensitivity，复杂机制中计算困难；而 PAC Privacy 用 adversarial inference impossibility 作为语义，并通过 mutual information upper bound 做自动加噪。PAC Privacy 的优势是可 black-box simulation，并且噪声规模常可不随输出维度线性恶化。

问题在于，现有 Auto-PAC 用 Gaussian LogDet surrogate bound 控制 `MI(X; M(X)+B)`。作者证明：Auto-PAC 精确使用指定 privacy budget 当且仅当数据分布下未扰动输出是 Gaussian 且噪声是 independent Gaussian，因此扰动后输出 joint Gaussian。否则 Auto-PAC 会浪费 privacy budget，尤其在 composition 下会累积成更大的 utility 损失（来源：正文 Section 1）。

文章贡献包括：刻画 Auto-PAC 的 conservativeness 来自 true non-Gaussian mutual information 与 Gaussian surrogate bound 的 gap；提出 DV 和 SWD 两种可计算 gap correction；提出 R-PAC Privacy 作为“剩余隐私”框架；提出 SR-PAC 自动加噪算法，通过 convex bilevel / Stackelberg optimization 选择最优 noise distribution（来源：正文 Section 1）。

### 1.1 Related Work

相关工作分为三类。第一类是 privacy quantification notions，包括 DP、CDP、zCDP、RDP、Pufferfish privacy、mutual information privacy、f-divergence、Fisher information、Maximal Leakage 等。第二类关注 privacy-utility trade-off，把隐私机制设计为优化问题。第三类是 optimization / game-theoretic privacy mechanism design，例如 GAN-based adversarial privacy、distributionally robust optimization for DP 等。作者将自己的工作定位为：保留 PAC Privacy 的自动化和 instance-based 特性，同时通过 R-PAC/SR-PAC 改善 Gaussian surrogate 带来的保守性。

## 2 Preliminaries

### 2.1 PAC Privacy

PAC Privacy 的 threat model 是：敏感输入 `X ∼ D`，机制 `M: X -> Y` 输出 `Y=M(X)`，adversary 知道 `D` 和 `M`，观察 `Y` 后返回估计 `X̃`，成功标准由 indicator `ρ(X̃, X)` 定义。`ρ` 可以表达 reconstruction、membership inference、属性恢复等任务。

`(δ, ρ, D)` PAC Privacy 表示 adversary 无法以至少 `1-δ` 的概率满足成功标准。PAC Advantage Privacy 用 f-divergence 比较 prior success rate 与 posterior success rate，量化机制输出带来的 adversarial advantage。若 f-divergence 取 KL divergence，则 posterior advantage `∆δ_KL` 可由 mutual information 上界控制，即 `∆δ_KL ≤ MI(X; M(X))`（来源：正文 Section 2.1）。

### 2.2 Automatic PAC Privatization Algorithms

Auto-PAC 的核心是对 deterministic mechanism `M` 加 Gaussian noise `B ∼ N(0, ΣB)`，并用 Gaussian surrogate bound：

`MI(X; M(X)+B) ≤ 1/2 log det(I_d + ΣM(X) ΣB^{-1})`

该 bound 允许根据 `M(X)` 的 covariance eigenstructure 做 anisotropic noise calibration。Algorithm 1，即 `(1-γ)-Confidence Auto-PAC`，通过 Monte Carlo 样本估计 `M(X)` 的均值和 covariance，再用 SVD 构造 noise covariance `ΣB`，以高置信度满足 mutual information budget（来源：Algorithm 1，正文 Section 2.2）。

### 2.3 Differential Privacy

论文把 DP 作为对照框架。DP 要求任意相邻数据集 `x, x'` 的输出分布满足 `(ε, δ)` indistinguishability。作者强调 DP 是 input-independent adversarial worst-case guarantee，依赖 sensitivity；而 PAC/R-PAC 是 instance-based，针对数据分布和机制输出结构加噪。

## 3 Characterizing The Gaussian Barrier of Automatic PAC Privatization

本节形式化 Auto-PAC 的 Gaussian barrier。作者定义 Gaussianity gap：

`Gap_d = LogDet(M(X), B) - MI(X; M(X)+B)`

并令 `PM,B` 为真实扰动输出分布，`Q̃M` 为与其均值、协方差相同的 Gaussian surrogate distribution。Proposition 1 证明 `Gap_d = DKL(PM,B || Q̃M) ≥ 0`，且 gap 为 0 当且仅当真实输出分布等于 Gaussian surrogate。这解释了为什么 Auto-PAC 只有在 Gaussian 条件下才 tight（来源：正文 Section 3）。

### 3.1 Mechanism Comparison in PAC Privacy

作者讨论不同 privacy budget 下机制比较是否 coherent。若使用 true mutual information 作为约束，并最小化 expected squared noise，则更大的 privacy budget 应对应不小于原来的 true leakage。可是 Auto-PAC 用 Gaussian surrogate 近似 true mutual information，当 Gaussianity gap 随 β 变化过快时，名义上更宽松的 β 反而可能对应更小的 true leakage。

Theorem 2 给出条件：若 `Gap_d(Q*(β2)) - Gap_d(Q*(β1)) ≤ β2 - β1`，则 ordering 保持；若 gap 增长超过 budget 增量，则 true leakage ordering 会反转。这说明仅用 Auto-PAC 的 β 比较不同机制可能误导，因为相同或相近 budget 下实际泄漏受非 Gaussian gap 影响（来源：正文 Section 3.1）。

### 3.2 Gapd Reduction via Non-Gaussianity Correction

作者提出两种 post-hoc correction。第一种基于 Donsker-Varadhan (DV) representation，用 empirical DV objective 估计 `DKL(PM,B || Q̃M)` 的 lower-confidence bound；Theorem 3 保证该估计在有限样本下是 Gaussianity gap 的下界。第二种基于 sliced Wasserstein distance；Theorem 4 用 `SW2²(PM,B, Q̃M) / (2 λmax(ΣZ))` 给出 gap 下界。

Corollary 1 表明，如果 Auto-PAC 已选择 `B` 使 `LogDet = β`，则可用估计出的 `D̂Z > 0` 得到更紧的 bound：`MI(X; Z) ≤ β - D̂Z < β`。这能在 composition 中节省 budget，但仍是事后修正，不能直接生成最优噪声（来源：Theorem 3，Theorem 4，正文 Section 3.2）。

## 4 Residual-PAC Privacy

R-PAC 改变视角：PAC Advantage Privacy 量化泄漏的 privacy loss，R-PAC 则量化泄漏之后还剩多少 privacy。作者先定义相对于 reference distribution `R` 的 intrinsic privacy：`IntP_f(D) = -D_f(D || R)`。这里 `R` 表示 random guess 语义，可取 bounded domain 上的 uniform distribution、moment-matching maximum-entropy Gaussian、或通过 bijection 得到的 finite-divergence reference。

`(Rδ_f, ρ, D)` R-PAC Privacy 定义 posterior disadvantage：

`Rδ_f = IntP_f(D) - D_f(1δ || 1δρo)`

并给出分解：`IntP_f(D) = Rδ_f + ∆δ_f`。因此，R-PAC 把总 intrinsic privacy 分成已泄漏部分和剩余部分，提供了与 PAC Advantage Privacy 互补的解释（来源：正文 Section 4）。

### 4.1 Foundation of Residual-PAC Privacy

本节把 R-PAC 与 entropy 联系起来。作者回顾 Shannon entropy、differential entropy、conditional entropy，以及有限 entropy 时的恒等式：

`MI(X; W) = H(X) - H(X|W)`

当 f-divergence 取 KL divergence，且 `H(X)` 有限时，R-PAC 的 residual privacy 可由 conditional entropy 下界刻画：机制 `M` 满足 R-PAC Privacy 如果 `Rδ_f ≥ H(X|M(X)) - V`，其中 `V = H(R)` 与机制和加噪无关。因此，最大化或约束 `H(X|M(X)+B)` 就成为实现 R-PAC 的核心（来源：Corollary 2，正文 Section 4.1）。

### 4.2 Stackelberg Residual-PAC Automatic Privatization

作者将 R-PAC 自动加噪写成优化问题：在 utility loss `K` 下，寻找 noise distribution `Q`，使 `H(X|M(X)+B) ≥ β̂`，同时最小化 `E[K(B;M)]`。这与 PAC 的 mutual information constraint 等价，但直接求解困难。

SR-PAC 将其转化为 Stackelberg game。Follower 选择 decoder `π(x|y)`，最小化 expected log score：

`W(Q,π)=E[-log π(X|M(X)+B)]`

Leader 选择 perturbation rule `Q`，最小化 utility loss，并约束最优 Follower 的 inference loss 至少为 `β̂`。Proposition 5 证明 Stackelberg equilibrium 的 `Q*` 解原始 R-PAC optimal perturbation problem，且均衡中的 decoder best response 唯一。Algorithm 2 给出 Monte Carlo SR-PAC：交替训练 decoder 和 perturbation rule，用 penalty term 使 conditional entropy budget 接近目标（来源：Algorithm 2，Proposition 5，正文 Section 4.2）。

## 5 Properties of SR-PAC Privatization

### 5.1 Anisotropic Noise Perturbation

SR-PAC 支持 anisotropic perturbation。Assumption 1 要求 noise family log-concave、每个方向的机制输出非退化、utility radial 且对 covariance eigenvalues strictly convex，并存在方向间 marginal entropy gain 差异。Proposition 6 证明，在这些条件下，任何 Stackelberg equilibrium perturbation rule 都是 anisotropic，即 covariance 最大和最小 eigenvalue 不相等。直观上，SR-PAC 会把噪声集中到 privacy-sensitive directions，而少扰动 task-relevant directions（来源：Proposition 6，正文 Section 5.1）。

### 5.2 Directional-Selectivity of SR-PAC

作者用 classification logits 说明 directional selectivity。对于分类任务，`Slab` 表示 label subspace。Proposition 7 证明：若输出 `Z` 是 non-Gaussian，则在相同 β 下 SR-PAC 使用的 `E[∥B∥₂²]` 严格小于 Auto-PAC；在方向敏感性满足分离条件时，当 `β ≤ βlab`，SR-PAC 的噪声完全落在 label subspace 的正交方向，因此不改变 `argmax` prediction。这个性质解释了为什么 SR-PAC 可以在保持预测标签的同时增加隐私（来源：Proposition 7，正文 Section 5.2）。

### 5.3 Sensitivity to β

本节讨论 privacy budget β 的敏感性。理想情况下，β 的微小变化应精确转化为 true mutual information 的变化，即没有 wasted budget。Theorem 5 证明，对 non-Gaussian `M(X)`，SR-PAC 达到 `Privβ^SR = 1`，而 Auto-PAC 的 `Privβ^PAC ≤ Privβ^SR` 且严格小于 1；同时 SR-PAC 的 utility sensitivity 不差于 Auto-PAC，等号只在 Gaussian 输出时成立。这是 SR-PAC “exact budget utilization” 的理论核心（来源：Theorem 5，正文 Section 5.3）。

### 5.4 Composition

PAC Privacy 的 mutual information bound 可 additive composition：多个 independent mechanisms 访问同一数据集时，总 bound 可加。R-PAC 也有 conditional entropy 形式的组合规则：若每个机制有 conditional entropy lower bound `β̂_i`，则组合机制的整体 conditional entropy lower bound 为 `∑ β̂_i - (k-1)H(X)`。作者进一步指出，直接相加仍可能保守，因此 SR-PAC 可把多个 perturbation rules 联合放入同一个 leader-follower optimization，以获得更紧的 composed privacy-utility trade-off，并可扩展到 adaptive composition（来源：正文 Section 5.4）。

## 6 Experiments

实验分两组。第一组比较 SR-PAC、Auto-PAC 和 Efficient-PAC，在 CIFAR-10、CIFAR-100、MNIST、AG-News 上评估 output perturbation。第二组加入 DP，在 Iris 和 Rice mean-estimation 任务中，通过 equalizing membership inference 的 optimal posterior success rates，使 DP 与 (R-)PAC 的 privacy budget 可比（来源：正文 Section 6）。

数据与模型设置如下：CIFAR-10 为 `32×32 RGB`、10 类，base CNN accuracy 为 `0.7181 ± 0.0088`；CIFAR-100 为 `32×32 RGB`、100 类，base CNN accuracy 为 `0.5914 ± 0.0090`；MNIST 有 `60,000 train / 10,000 test`、`28×28` grayscale images，base CNN accuracy 为 `0.9837`；AG-News 有 `120,000 training / 7,600 test` articles，4 类，每类训练 30,000、测试 1,900，base text classifier accuracy 为 `0.9705`（来源：正文 Section 6）。

Figure 1 展示四个数据集上的三类结果：perturbed model accuracy vs β、average noise magnitude `E[∥B∥₂²]` vs β，以及 SR-PAC target vs achieved conditional-entropy budget。随着 β 下降，隐私增强，所有方法 accuracy 下降、噪声上升；但 SR-PAC 在各数据集上保持最高 accuracy，并在相同 β 下使用最小 `E[∥B∥₂²]`。SR-PAC 的 achieved budget 点紧贴 `y=x`，说明其 conditional entropy constraint 误差很小（来源：Figure 1）。

### 6.1 (R-)PAC Comparison

在 CIFAR-10 和 CIFAR-100 上，SR-PAC 的 accuracy curve 明显高于 Auto-PAC 和 Efficient-PAC；Auto-PAC 与 Efficient-PAC 之间也有可见差异，反映不同 Gaussian calibration 的影响。在 MNIST 和 AG-News 上，大 β 区间三者都接近 noiseless accuracy，但隐私更强时 SR-PAC 仍有可测的 accuracy advantage（来源：Figure 1）。

噪声方面，随着 β 减小，三种方法都需要更多噪声，但 SR-PAC 始终最小。Auto-PAC 和 Efficient-PAC 在 CIFAR-100、MNIST、AG-News 上还会彼此分离，说明 moment-based Gaussian calibration 的保守性依数据分布而变化。Figure 1 的 MNIST 和 AG-News 结果也支持 Proposition 7：SR-PAC 在较宽 β 范围内主要向 label subspace 的近似正交方向加噪，从而保持 predicted class，同时显著少于 Auto-PAC/Efficient-PAC 的总噪声（来源：Figure 1，正文 Section 6.1）。

### 6.2 Comparison with Differential Privacy

DP 对比实验使用 Iris 和 Rice mean-estimation。作者先将 DP 与 (R-)PAC 校准到相同 membership inference optimal posterior success rate：DP 选择能达到目标 posterior bound 的 `(ε, δ)`，(R-)PAC 选择对应 mutual information budget β；subsampling rate 为 `r=0.5`，prior `p=0.5`。DP baseline 对每行做 `ℓ2` clipping 到 radius `C`，对 clipped sum 加 Gaussian noise，再除以随机 member count `S`；(R-)PAC 则按 β 加噪。评价指标是 `E[∥B∥₂²]`，在 mean-estimation 中等同于 released statistic 的 expected squared `ℓ2` error（来源：正文 Section 6.2）。

Figure 2 表明，在 Iris 和 Rice 上，SR-PAC 在不同 β 下都取得最小 average noise magnitude。随着 β 减小，Auto-PAC 和 Efficient-PAC 的噪声增长更陡，DP baseline 始终高于 SR-PAC；在 Iris 的小 budget 区间，DP 还超过 Efficient-PAC。作者解释说，Auto-PAC/Efficient-PAC 的 anisotropic noise 只依赖 second-order covariance structure，小样本下 covariance spectrum 噪声大、ill-conditioned，导致保守加噪；SR-PAC 直接 enforce conditional-entropy budget，因此预算实现更紧、噪声更低（来源：Figure 2，正文 Section 6.2）。

## 7 Conclusion

论文总结说，R-PAC Privacy 提供了超越 Gaussian assumption 的增强型 PAC privacy framework，SR-PAC 通过 Stackelberg formulation 学习 data- and mechanism-specific anisotropic noise，更有效使用 privacy budget。理论和实验共同表明，SR-PAC 能克服 Auto-PAC 的 Gaussian conservativeness，在相同隐私目标下获得更高 utility 和更低噪声（来源：正文 Section 7）。

## Ethical Considerations

作者强调，R-PAC/SR-PAC 的目标是在固定 residual privacy budget 下提高 utility，而不是放宽隐私保证。实验只使用公开 benchmark datasets，没有收集新数据、调用生产系统/API、爬取数据或披露漏洞。风险主要来自 privacy-utility trade-off、错误 calibration、误把 residual-risk metrics 当成 context-free guarantee，以及高风险领域中噪声导致决策质量下降。作者建议在实际部署中明确记录 priors、modeling assumptions 和 calibration choices，并结合独立审计与领域治理（来源：Ethical Considerations）。

## Open Science

作者声明复现实验所需 artifacts 仅包含 source code，并已在 Zenodo 发布：`https://doi.org/10.5281/zenodo.17871622`。代码仓库包含 SR-PAC 和 baseline implementations；所需 benchmarks 要么由脚本从官方来源自动下载，要么作为小数据文件直接包含在仓库中（来源：Open Science）。