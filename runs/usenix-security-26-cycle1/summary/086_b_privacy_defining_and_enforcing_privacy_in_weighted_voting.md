## 总体概括

这篇文章的大致领域是 weighted voting 中的投票隐私，具体场景包括 cryptocurrency / web3 governance、DAOs 和 token-weighted voting。它要解决的问题是：在传统 one-person-one-vote 中，隐藏 individual ballots 通常足以保护隐私；但在 weighted voting 中，即使 ballots 被隐藏，精确发布的 aggregate weighted tallies 也可能反推出 individual voters 的选择。

研究动机来自现实 DAO 治理中的 bribery / vote-buying 风险。作者指出，Curve protocol 中 vote-buying 市场规模超过 `$250+ million`，LobbyFi 在 Arbitrum L2 的主要提案中控制 `8–14%` votes；若 adversary 能从 tally 中推断 voters 如何投票，就能按投票行为有条件支付 bribes，从而让 bribery strategy 可执行（来源：正文，Section 1）。

作者提出 B-Privacy，也即 Bribery-privacy，用 adversary 为了以目标概率操纵投票结果所需支付的最小 bribe budget 来度量 weighted-voting privacy。论文还提出 corrected noised tally algorithm：对 tally 加 Laplacian noise，同时额外发布正确 winner，以避免噪声翻转结果。作者在 `3,844` 个 proposals、`31` 个 DAOs 上展示 raw tally 会严重泄露投票选择；又在 `2,503` 个 proposals、`27` 个 DAOs 上评估 B-Privacy，结果表明在较小 transparency degradation 下，noised mechanism 将 B-Privacy 提升了 geometric mean factor `3.5×`（来源：Abstract；正文，Section 4；正文，Section 8）。

## 1. Introduction

Introduction 首先指出 weighted voting 与传统 equal-weight voting 的隐私结构不同。在 weighted voting 中，tally 的小数部分或权重组合本身可能泄露具体 voter 的选择。例如 Alice 权重为 `1.2`，其他 voter 权重均为 `1`，若某个 tally 选项带 `.2` 小数部分，就能判断 Alice 投给了该选项（来源：正文，Example 1）。

作者提出两个核心问题：Q1 是如何度量 published tallies 在 weighted voting 中带来的 privacy；Q2 是如何在保持 tally transparency 的同时 enforce privacy。只发布 winner 可获得强隐私，但会牺牲 margin of victory、voter participation 等治理信任所需的信息（来源：正文，Section 1）。

B-Privacy 的基本定义是：在给定 tally algorithm 下，adversary 为了以概率 `p` 达成 desired outcome 所需支付的最小 total bribe。它基于一个 Bayesian bribery game：adversary 先承诺 bribe amounts 和依赖 tally outcome 的 payment conditions，voters 根据 private utilities 与 bribe 期望最大化 utility，B-Privacy 则是在 Bayesian Nash equilibrium 下达到目标 success probability 的最小成本（来源：正文，Section 1）。

论文的限制是主要研究 binary voting choices，即 yes/no，不处理 multi-choice ballots 或 abstention 的完整影响；作者认为多选扩展会显著增加分析复杂度，并留作 future work（来源：正文，Section 1）。

## 2. Related Work

Voting privacy fundamentals 部分回顾传统投票隐私概念：ballot secrecy、receipt-freeness、coercion resistance。作者强调这些概念主要针对 equal-weight voting，不能直接处理 weighted tallies 自身泄露 ballot contents 的问题（来源：正文，Section 2）。

Weighted voting privacy 部分指出已有 weighted-voting secret-ballot schemes，包括 Eliasson and Zúchete、Dreier et al. 和 Cicada，但这些工作主要关注 ballot secrecy，忽略 tally leakage。Snapshot 的 shielded voting 目前也只是 ephemeral ballot secrecy，proposal 结束后会解密 individual choices；后续方案才考虑 persistent ballot secrecy（来源：正文，Section 2）。

Probabilistic tallying methods 部分讨论 differential privacy、random sample voting、risk-limiting tallies 等方案。作者认为这些方法在 tight margins 或 small electorates 中可能导致 incorrect result，因此许多 voting settings 难以接受（来源：正文，Section 2）。

Economic modeling of voting behavior 部分说明本文与 game-theoretic voting models 相关，但本文的重点是用 B-Privacy 衡量不同 tally release mechanisms 对 bribery resistance 的影响（来源：正文，Section 2）。

Decentralized autonomous organizations 部分说明 DAOs 是 weighted voting 的重要现实场景。现有 DAO 研究已经指出 public visibility 会造成 peer pressure、herding dynamics 和 Dark DAOs 等问题，但缺少能把 tally privacy 转化为 bribery vulnerability 的 functional metric；B-Privacy 正是填补这一缺口（来源：正文，Section 2）。

## 3. Voting Framework

本文将 voting transcript 定义为 `t = (w, c)`：`w = (w1, ..., wn)` 是 voters 的 voting weights，`c = (c1, ..., cn)` 是每个 voter 的 choice，total weight 记作 `W = |w|`。模型假设 voter 将全部 voting weight 投给一个 option；若实际 vote splitting，可把一个 voter 视为多个 logical voters（来源：正文，Definition 1）。

Tally algorithm 是从 transcript space `T` 到 outcome space `O` 的 possibly randomized algorithm。Outcome 可以是 winner、aggregate weight、full transcript 或带噪结果。论文列出四种主要 tally algorithms：`Winner-Only` 只返回 winning choice；`Raw Tally` 返回每个 choice 的 aggregate weight；`Noised Tally` 对每个 choice 的 tally 加 noise；`Full-Disclosure` 返回完整 transcript（来源：Table 1）。

该框架的关键作用是把 privacy-transparency tradeoff 明确化：`tallypublic` transparency 最大但 B-Privacy 最低；`tallywinner` 隐私较强但 transparency 最低；`tallynoised` 是本文后续研究的折中机制（来源：Table 1；正文，Section 3）。

## 4. Practical Attacks on Raw Tallies

本节展示 raw weighted tallies 即使在 hypothetical ballot secrecy 下也会泄露 individual votes。作者提出两类互补攻击：whale attack 和 subset sum attack，并组合为 unified attack algorithm（来源：Algorithm 1）。

### 4.1 Attack setting and methodology

实验使用 Snapshot voting platform 数据，时间范围为 September 2020 到 February 2025，并限制在 proposal 数大于 `5` 的 DAOs，得到 `3,844` proposals across `31` DAOs（来源：正文，Section 4.1）。攻击模型假设 participating voters 和 weights 已知，但 individual choices 隐藏；这符合 token-based systems 中 token holdings 通常可见的现实情况。

Whale attack 利用高权重 voters。若 voter `i` 的 weight `wi` 大于某个 choice 的 total tally `sj`，则该 voter 不可能投给该 choice。算法会迭代识别 whale、从 winning tally 中移除其 weight，再重新判断，运行复杂度为 `O(n · |C|)`（来源：正文，Section 4.1；Algorithm 1）。

Subset sum attack 利用 raw tally 的高精度。由于 DAO token weights 通常有 `18` decimal places，满足某个 aggregate tally 的 voter subset 往往唯一，因此可通过 meet-in-the-middle algorithm 还原投票分配。作者使用 Horowitz and Sahni 方法，时间和空间复杂度为 `O*(2^{n/2})`，在 `n ≲ 45` voters 时可在 commodity hardware 上处理；whale attack 可作为 preprocessing，把较大 proposal 降到 subset sum 可处理规模（来源：正文，Section 4.1；Algorithm 1）。

### 4.2 Results

在 `3,844` proposals across `31` DAOs 上，unified attack 在 `3,118` proposals 上至少确定一个 voter 的 choice，即 `81.0%` proposals 失去 plausible deniability；在 `1,122` proposals 上恢复全部 voter choices，即 `29.2%`。在这些 vulnerable proposals 中，平均泄露 `41.6%` ballots 和 `85.1%` voting weight（来源：正文，Section 4.2）。

小规模 DAO 的隐私几乎完全失效。对于 voters 数量不超过 `45` 的 proposals，攻击在 `791 / 878` 个 cases 中完整恢复投票，即 `90.1%`；剩余失败主要来自 identical weights 且不同 voters 投不同 ballots 所产生的不可区分性。此外，whale preprocessing 还把 `346` 个原本超过 `45` voters 的 proposals 降到 subset sum attack 可处理范围（来源：正文，Section 4.2）。

Figure 1 展示各 DAO 平均 leaked ballots 与 leaked voting weight，说明 raw tally 在不同 DAO 中普遍无法提供 adequate ballot secrecy。Figure 2 展示四个 DAO 内部 proposal-level variation，说明 attack success 由 electorate size、whale concentration 和 winning margin 共同决定；Balancer 因规模小接近完全泄露，而 Arbitrum 即使平均 voters 数约为 Aavegotchi 的 `10×`，仍因 voting weight 更集中而更脆弱（来源：Figure 1；Figure 2）。

在 high-margin proposals `>90%` 中，whale attacks 泄露 Arbitrum `88.0%` voting weight，而 Aavegotchi 为 `38.1%`，说明 voting weight concentration 可比 electorate size 更重要（来源：正文，Section 4.2；Figure 2）。

## 5. B-Privacy: Definition

本节正式定义 B-Privacy。它把隐私风险转化为 bribery cost：tally 泄露越多，adversary 越能有条件支付 bribes，达到目标结果所需成本越低（来源：正文，Section 5）。

### 5.1 Bribery game

Bribery game 是 Bayesian game。Voters 是 rational agents，根据 private utility 和 potential bribe 最大化 expected payoff；adversary 的目标是最大化 yes outcome probability。本文主要考虑 binary proposals `C = {yes, no}`，并设 `U_i^yes = 0`，`U_i^no` 表示 voter `i` 对 no 的相对偏好（来源：正文，Section 5.1；Figure 3）。

每个 voter 的 utility 从公开已知的 distribution 中独立抽样，但 realization 是 private information。作者承认 common knowledge of utility distributions 在现实中可能偏强，但它建模了一个强 adversary 能从 on-chain history、forum discussions 等公开信息形成 priors 的情况（来源：正文，Section 5.1）。

Bribery game 假设底层 voting system 具备 coercion-resistance，因此 voters 不能主动向 adversary 证明 ballot；adversary 只能利用 published tally 设计 payment conditions。这样 B-Privacy 与 coercion-resistance 是互补的：前者限制 tally-only inference，后者限制 voter-adversary 交互证明（来源：正文，Section 5.1）。

### 5.2 B-privacy definition

Definition 3 将 `B_tally(p)` 定义为：在给定 weights 和 utility distributions 下，adversary 通过选择 bribe vector `b` 和 condition functions `f`，以 success probability 至少 `p` 达成目标 outcome 所需的最小 `|b|`。Relative B-Privacy 是 `B_tally(p) / B_tallypublic(p)`，即相对于 full-disclosure baseline 的成本提升比例（来源：正文，Definition 3）。

该定义可用于任意 tally algorithm，包括 `tallywinner`。即使只发布 winner，adversary 仍可设置 outcome-conditional payment，例如 yes wins 才付款；因此 B-Privacy 不是简单的 ballot secrecy，而是衡量不同 output information 对 bribery enforceability 的影响（来源：正文，Section 5.2）。

## 6. B-Privacy: Computation

本节讨论如何计算或近似 B-Privacy。核心难点是需要求 adversary 的 optimal bribery strategy，并且 voter equilibrium behavior、pivotality、bribe allocation 之间相互依赖（来源：正文，Section 6）。

### 6.1 Pivotality and bribe margin

Pivotality `Δ_i` 衡量 voter `i` 的 choice 对 no outcome probability 的影响，即 `Pr[no wins | c_i = no] - Pr[no wins | c_i = yes]`。较低 pivotality 表示 voter 更容易被 bribe 影响，因为其 vote 对 outcome 影响较小（来源：正文，Definition 4）。

Bribe margin `α_i` 衡量 voter `i` 投 yes 相比投 no 时获得 bribe 的额外概率。它反映 tally output 对 adversary 验证 compliance 的帮助程度。Theorem 6 将 adversary success probability 表达为 voters 在 equilibrium 下选择 yes 的加权和超过 `W/2` 的概率，并说明 `α_i` 和 `Δ_i` 共同决定 bribe 对 voter 行为的影响（来源：正文，Definition 5；Theorem 6）。

### 6.2 Optimal adversarial strategy

Theorem 7 表明 optimal bribery condition function 应当在 observed outcome `o` 更可能来自 `c_i = yes` 而非 `c_i = no` 时支付 bribe，即最大化 bribe margin。直观上，adversary 会把钱支付给那些 outcome 能强烈证明 voter compliance 的情形（来源：正文，Theorem 7）。

计算 `B_tally(p)` 时，作者使用数值方法：给定 budget `B`，初始化 pivotalities，计算 bribe margins，求解 constrained optimization 以分配 bribes，再更新 pivotalities，迭代到收敛；随后对 budget 做 binary search，找到达到目标 success probability `p` 的最小 `B`。作者明确说明该方法可能收敛到 local minima，因此得到的是实践中 adversary 可达到的近似 bribery cost，而非严格全局最优保证（来源：正文，Section 6.2）。

### 6.3 B-Privacy and Plausible Deniability

作者将 B-Privacy 与 plausible deniability 联系起来。Definition 8 定义 voter `i` 在 outcome `o` 下的 plausible deniability，用 posterior choice probability 相对于 prior choice probability 的最小比值表示；若 tally 能确定 voter choice，则 plausible deniability 为 `0`（来源：正文，Definition 8）。

Theorem 9 给出 `EPD_i^tally = 1 - α_i*`，说明 expected plausible deniability 与 optimal bribe margin 呈反比。也就是说，adversary 越能根据 tally outcome 判断 voter 是否 compliance，bribe margin 越高，voter plausible deniability 越低，B-Privacy 也越弱（来源：正文，Theorem 9）。

## 7. Noised Tally Algorithms

本节提出通过 noised tally 提升 B-Privacy。对于 binary proposal，算法对 yes tally 加 noise `Y ~ ν`，no tally 则由 total weight 推出。问题在于 noise 可能翻转 reported winner，例如 `49.9% yes` vs. `50.1% no` 时，向 yes 加 `0.2%` noise 会导致错误 winner（来源：正文，Section 7）。

作者因此提出 corrected noised tally `tally_noised(ν)+`：同时发布 noised tally 和真实 winner。它保持 election integrity，但因为 winner 被确定性公开，经典 differential privacy bounds 不再适用；若单个 voter 控制 majority weight，winner 本身就泄露其 vote（来源：正文，Section 7）。

Theorem 10 给出 corrected noised tally 下 bribe margin 的上界。直观上，当 voter pivotal 时，winner 本身提供 perfect conditioning；当 voter non-pivotal 时，adversary 只能通过 noised tally 区分两个相差 `w_i` 的 noise distributions。Noise 越大，distributions overlap 越多，adversary 区分能力越低，B-Privacy 越高；但 transparency 也越差（来源：正文，Theorem 10）。

Practical implementation 方面，作者指出 private voting systems 可用 Zero-Knowledge Proofs 验证 result correctness；随机 noise 可由 hashed witness commitments 派生，类似 Fiat-Shamir challenge，以防 tallier 操纵 randomness（来源：正文，Section 7）。

### 7.1 Attacks on noised tallies

作者将 raw tally attacks 改造到 noised setting。若 adversary 知道 noise magnitude bounded by `0.1W`，subset sum attack 基本失效，因为 noised tally 很难精确等于某个 voter partition 的 sum；whale attack 则需要更保守的阈值：只有当 `w_i > s_j + 0.1W` 时，才能高置信判断 voter 不可能投给 choice `j`（来源：正文，Section 7.1）。

Figure 4 比较 raw tally 与 adapted noised tally attack，当 noise magnitude bounded by `0.1W` 时，各 DAO 点位明显向左下移动，说明 leaked ballots 与 leaked voting weight 都显著下降。作者强调更激进 adversary 可放宽阈值，但会牺牲 certainty，因此不再与 raw tally attack 的确定性泄露直接可比（来源：Figure 4；正文，Section 7.1）。

## 8. Empirical Analysis of B-Privacy

本节在 DAO 数据上评估 noised tally 对 B-Privacy 的影响。作者使用与 Section 4 相同的数据源，但排除 single whale 控制超过 `50%` total voting weight 的 degenerate proposals，因为这类 proposal 在任何 tally algorithm 下都由 whale 决定，relative B-Privacy 为 `1`；还排除 Stargate DAO，因为 voters 数过大导致 equilibrium computation infeasible。最终数据集为 `2,503` binary governance proposals across `27` DAOs（来源：正文，Section 8）。

比较的 tally algorithms 包括：`tallypublic` full-disclosure、Theorem 10 的 corrected noised tally `tally_noised(ν)+`、以及只发布 winner 的 `tallywinner`。由于 corrected noised tally 使用 bribe margin upper bound，计算出的 B-Privacy 是 true B-Privacy 的 lower bound，因此 privacy improvements 是 conservative estimates（来源：正文，Section 8）。

### 8.1 Experimental setup

Voter utilities 使用 normal distributions 模拟 adversarial beliefs：若 voter 实际投 no，则 `U_i^no ~ N(1, 1)`；若实际投 yes，则 `U_i^no ~ N(-1, 1)`。这意味着 voter 与 observed choice 一致的概率约为 `84%`，因为 `P(N(1,1) < 0) ≈ 16%`。作者认为这代表 adversary 有合理但不完美的 knowledge（来源：正文，Section 8.1）。

Adversarial success probability 设置为 `p = 0.9`，代表 highly motivated adversary；作者说明其他 high `p` 值结果 qualitatively similar（来源：正文，Section 8.1）。

Noise distribution 使用 Laplacian noise `ν = Lap(0, b)`。作者定义 tally perturbation `TP`：以 frequency `q`，noise magnitude 满足 `|Z| ≤ dW`。实验中 `q = 0.95`，探索 `d ∈ [0%, 100%]`，实际建议常用较小值如 `d = 10%`，此时 `95%` 时间内 published tally 与 true raw tally 的偏差最多 `10%` total weight（来源：正文，Section 8.1）。

作者还提出 Minimum Decisive Coalition (MDC)：能通过改变投票而翻转 outcome 的最小 voter 数。MDC 越大，说明 proposal 越 decentralized；whales 和 close margins 会降低 MDC（来源：正文，Section 8.1）。

### 8.2 Results

Result 1 是 noised 和 winner-only tally 都提升 B-Privacy。Figure 5 显示，在 `10%` tally perturbation 下，corrected noised tally 在所有 DAOs 中提高 B-Privacy；MDC 较高的 DAOs 提升更大。作者特别指出平均 `MDC > 10` 的四个 DAOs：Proof of Humanity、Beanstalk DAO、Aavegotchi 和 Shell Protocol，与多数 `MDC < 5` 的 DAOs 形成明显分界（来源：Figure 5；正文，Section 8.2）。

Result 2 是 higher noise 和 higher MDC 会提高 B-Privacy。Figure 6 在 Aavegotchi 的 `269` proposals 上按 MDC cohort 分组，展示 relative B-Privacy 随 tally perturbation `d ∈ [1%, 100%]` 单调上升；在固定 `d` 下，MDC 越大，relative B-Privacy 越高。作者选择 Aavegotchi 是因为它有较宽 MDC range 和较多 proposals，趋势较清楚（来源：Figure 6；正文，Section 8.2）。

Result 3 是 whales 是 optimal bribery targets。Theorem 10 预测小 voters 因 lower pivotality 和更强 noise overlap 更难被 adversary 区分，因此不值得 bribing；实验也显示在一个 ApeCoin representative proposal 中，proposal 有 `556` voters、`MDC = 4`，即使 full-disclosure tally 下也只有 `16` voters 收到 bribes。随着 disclosure 从 full-disclosure 到 corrected noised 再到 winner-only，小 voters 更被 uncertainty 隐藏，bribes 更集中到高权重 voters（来源：Figure 7；正文，Section 8.2）。

### 8.3 Summary guidance for DAOs

作者给 DAO 的实践建议包括：使用 corrected noised tally algorithms；对 high-value 或 contentious proposals 使用更强 tally perturbation，对 routine decisions 使用较弱 perturbation；根据 weight distribution 调整治理机制，因为 skewed token holdings 会增加 privacy risk；同时重点监测和保护 whales，因为 adversary 最优策略通常会优先 bribing 高权重 voters（来源：正文，Section 8.3）。

总体上，实验表明 strong B-Privacy 与 transparency 并非必然冲突。适度 noise 仍能让 voters 理解 winning margin 等治理信息，同时显著提高 adversary bribery cost（来源：正文，Section 8.3）。

## 9. Conclusion

论文总结认为，weighted-voting setting 中 classical ballot secrecy 不足以定义隐私，因为 published tallies 本身会泄露 voter behavior。B-Privacy 通过 tally algorithms 诱导的 adversarial bribery cost 来衡量隐私，提供了一个 economic lens：adversary 对 voter behavior 了解越精确，bribery cost 越低，systemic security risk 越高（来源：正文，Section 9）。

作者提出的未来方向包括：扩展到 multi-choice proposals 和 abstention；为 Bayesian Nash equilibria 和 bribe allocation 提供更强 analytical characterization；研究 alternative governance mechanisms 以降低 whale dominance；探索更现实的 utility models、alternative noise distributions 和其他 modeling assumptions（来源：正文，Section 9）。

## Ethical Considerations

作者认为研究风险较低，因为攻击分析基于 publicly available DAO data，并研究 counterfactual scenario，即如果 DAOs 采用 ballot secrecy 但仍发布 exact tallies，会发生什么。攻击方法主要是已知 subset-sum algorithms 和 weight-based inference 的自然应用，informed adversaries 可能已经意识到这些风险（来源：正文，Ethical Considerations）。

同时，作者承认 noising technique 若参数设置不当，可能在 highly centralized settings 中造成 false privacy assurances。因此论文通过 empirical evaluation 明确指出哪些设置下 noising 效果有限，并强调公开该工具的收益大于误用风险（来源：正文，Ethical Considerations）。

作者发布该研究的理由是 DAO governance 已面临现实 manipulation threats，而社区在 transparency 与 privacy 的取舍上缺少可操作框架。B-Privacy 和 corrected noised tally 提供了具体度量和机制，使 governance designers 能在保持 essential transparency 的同时提升 bribery resistance（来源：正文，Ethical Considerations）。