## 总体概括

这篇文章的大致领域是 post-quantum threshold signatures，核心对象是 NIST 标准化的 Module-Lattice-based Digital Signature Algorithm（ML-DSA）。它要解决的问题是：现有系统依赖 threshold signature schemes（TSS）来避免单点私钥失效，但 ML-DSA 的 Fiat-Shamir-with-aborts 和 rejection sampling 机制很难直接多方化，导致实际系统在迁移到 post-quantum cryptography 时会失去成熟的 threshold security。

作者提出了第一个 practical、ML-DSA-compatible 的 threshold ML-DSA 方案，支持最多 6 个参与方的小规模 threshold signing，并保持输出签名为标准 ML-DSA 格式。核心方法结合 short replicated secret sharing、imbalanced hyperball rejection sampling、per-party rejection sampling、global rejection/combination check、parallel protocol instances，以及 balanced share partition。方案还支持两种密钥场景：从现有 ML-DSA secret key 进行 a posteriori key sharing，以及无需 trusted dealer 的 distributed key generation（DKG）。

重要结果包括：Threshold ML-DSA-44 在最多 6 方设置下，平均每方通信量从 21 kB 到约 1050 kB，输出签名仍为标准 ML-DSA 签名格式（来源：Abstract；Table 1；Table 7）。本地实验中，ML-DSA-44 的 single signing attempt 的 `Sign+Combine` 平均耗时从 0.4570 ms 到 12.1949 ms，标准 ML-DSA verification 约 0.0306 ms（来源：Table 4）。LAN 中 `(2,6)`、`(4,6)`、`(6,6)` 签名耗时分别为 0.548 ms、18.216 ms、8.683 ms（来源：Table 5）。WAN 跨 Taipei、Virginia、London、Seoul 等地点时，单次 signing latency 约 27.34 ms 到 750.65 ms，均低于典型 TLS handshake timeout 10-20s（来源：Table 6；正文，Section 4.1）。

## Abstract

论文摘要指出，threshold signature schemes 可以让一组用户联合生成数字签名，从而增强容错性和去中心化。尽管 lattice-based threshold signatures 被认为是 post-quantum threshold 的可行方向，但已有方案在 scalability、robustness、标准兼容性方面存在限制，尤其没有兼容 NIST 标准 ML-DSA 的方案。

作者提出第一个完全兼容 ML-DSA 的 threshold signature scheme，用 advanced short secret sharing 和 optimized rejection sampling 实现小参与方数量下的安全高效签名。Go 实现与 local、LAN、WAN 测试显示，方案可部署于 multi-device cryptocurrency wallets、threshold-based TLS authentication 和 Tor directory authorities 等场景；最多 6 方时，平均每方通信量上界约 1 MB（来源：Abstract）。

## 1. Introduction

论文开篇强调，组织迁移到 post-quantum cryptography 时正在采用 NIST finalized 的 ML-DSA，但 threshold ML-DSA 的缺失形成关键安全缺口。传统 RSA、Schnorr、ECDSA 都已有成熟 threshold schemes；如果系统直接迁移到 ML-DSA，就可能牺牲原有 threshold guarantees（来源：正文，Section 1）。

根本技术困难在于 ML-DSA 的 Fiat-Shamir-with-aborts：签名候选可能被 rejection sampling 拒绝，且被拒绝的候选不能泄露。在 threshold setting 中，多方必须在不泄露候选的情况下共同决定是否 abort；朴素协议要么造成 statistical leakage，要么性能灾难性下降。即使 two-party case 也困难，因为 abort decision 依赖最终签名，而最终签名在所有参与方确认前不能公开（来源：正文，Section 1）。

### 1.1 Our Contribution: The First Practical Threshold ML-DSA

作者贡献是第一个 practical threshold signature scheme for ML-DSA standard。方案允许已有 ML-DSA key 被安全分发给多个参与方，即 a posteriori sharing；同时包含 fully distributed key generation（DKG），避免 trusted dealer。作者为最多 6 方签名给出参数，ML-DSA-44 下平均每方通信量最高约 1 MB；虽然 6 方规模不大，但覆盖许多工业应用常见的 2-out-of-2 和 2-out-of-3 场景（来源：正文，Section 1.1；Table 1）。

技术创新包括三点。第一，使用 Unbalanced Hyperball Rejection Sampling 替换 ML-DSA 中更直接的 rejection sampling，从而降低多方同时满足 rejection 条件时的 abort probability，并结合不同 norm 进行调优。第二，提出 Optimized Share Reconstruction，把 share 分配建模为 B-matching 变体并用 maximum flow 求解，以最小化 partial secret size。第三，运行多个 parallel protocol instances，提高 reconstruction 时的 signing success rate（来源：正文，Section 1.1）。

安全性方面，作者声称在 Section 3.2 给出 formal analysis，证明方案在 ML-DSA 相同的 standard MLWE assumption 下保持 security 和 correctness。实践方面，作者 Go 实现显示 local signing attempt 可在毫秒级完成，WAN 跨洲也低于 1 秒；每方平均通信量根据 `(T,N)` 从 21 kB 到 1050 kB，且输出完全符合 ML-DSA standard format（来源：正文，Section 1.1；Table 1）。

### 1.2 Related Work

相关工作分为三类。第一是 classical TSS，包括 RSA、Schnorr、ECDSA 等，它们有成熟部署和 identifiable aborts 等高级性质，但 post-quantum TSS 更难，且不少方案依赖 NIST 标准化范围外的假设。第二是 lattice-based Fiat-Shamir threshold schemes，许多工作选择避开 ML-DSA rejection sampling，转向 Raccoon variants；这些方案可提供 adaptive security、robustness、BUFF 等性质，但牺牲了与标准 ML-DSA 的兼容性（来源：正文，Section 1.2）。

第三是 direct thresholdization of ML-DSA。Generic MPC 方案理论安全但计算和通信成本高；Trilithium 支持 two-party signing，但需要 trusted party 生成 correlated randomness，且通信开销高。并行工作 Bienstock et al. 使用 MPC 和 honest-majority assumption，5 方设置中根据参数可达到 79 rounds / 705 kB online communication per party 或 23 rounds / 1.5 MB，但还需 offline phase 以及 correlated randomness generation（来源：Table 1；正文，Section 1.2）。

Table 1 对比显示，本工作支持最多 6 方、`2+4` rounds、每方通信 `10^-5 + 0.021` 到 `1.05 MB`，模型为 lightweight，安全模型为 game-based 且支持 dishonest majority；相比之下，Bienstock et al. 支持 unlimited parties 但为 honest majority，Trilithium 只支持 2 方且需要 trusted party 生成 234 MB correlated randomness（来源：Table 1）。

## 2. Preliminaries

### 2.1 General notations

论文定义了算法赋值、集合与分布、线性代数符号。多项式环为 `R = Z[x]/(x^n + 1)`，模环为 `Rq = R/(qR)`；向量范数包括 Euclidean norm `||x||2` 和 infinity norm `||x||∞`。这些符号支撑后续 MLWE、ML-DSA、rejection sampling 和 secret sharing 的形式化描述（来源：正文，Section 2.1）。

### 2.2 Threshold signatures

作者采用 Katsumata et al. 的多轮 threshold signature syntax：`TSS = (Setup, Keygen, (Sign_i)_i, Combine, Verify)`。`Setup` 生成公共参数，`Keygen` 生成 verification key 和 partial private keys，`Sign` 是多轮交互，`Combine` 合成签名，`Verify` 验证签名。

安全性定义包括 unforgeability game 和 correctness with aborts。Unforgeability 允许 adversary 静态选择 corrupted users、控制通信信道，并通过 signing oracle 与 honest parties 交互；攻击目标是在未查询过的消息上伪造有效签名（来源：Figure 1）。Correctness with aborts 允许协议以概率 abort，但要求非 abort 时输出有效签名，定义为 `p-terminates`（来源：Figure 2）。

### 2.3 Modulus Rounding

论文回顾 ML-DSA 使用的 rounding helper functions，包括 `Power2Roundq`、`HighBits`、`MakeHintq`、`UseHintq`。这些函数用于压缩 public key 和 signature，并让 verifier 通过 hint 恢复 high bits。Lemma 2.1 说明在 `||z||∞ <= α/2` 等条件下，`UseHintq(MakeHintq(...))` 可以正确恢复 `HighBitsq(r+z, α)`，这是后续 Combine/Verify 正确性的基础（来源：正文，Section 2.3）。

### 2.4 Hardness Assumptions

论文依赖 ML-DSA 安全性背后的 MLWE assumption。作者没有直接使用 ML-DSA 也依赖的 STMSIS assumption，而是在证明中假设 ML-DSA unforgeability，并在 threshold 方案中使用 MLWE。MLWE 定义为区分 `(A, A·s)` 与 `(A,u)`，其中 `s` 来自分布 `χ`（来源：正文，Section 2.4）。

### 2.5 The Rényi divergence

作者使用 infinite-order Rényi divergence `R∞` 和 smooth Rényi divergence `R∞^ε` 来衡量真实分布与理想分布之间的距离。该工具用于证明 rejection sampling 后的分布不会泄露秘密。论文还回顾了 data processing inequality、multiplicativity、probability preservation，这些性质在多方 rejection sampling 的 security proof 中被反复使用（来源：正文，Section 2.5）。

### 2.6 Rejection Sampling

ML-DSA 是 Fiat-Shamir with Aborts signature scheme，依赖 Lyubashevsky 的 rejection sampling。论文用 `Rej` 和 `Ideal` 算法描述真实 rejection sampling 与理想采样，并引用 Lemma 2.3：如果 smooth Rényi divergence 有界，则真实 rejection sampling 与 ideal distribution 的 Rényi divergence 也可控（来源：Figure 3；正文，Section 2.6）。

### 2.7 Rejection sampling over hyperballs

作者采用 hyperball-based rejection sampling，因为它比 uniform 和 polytope 更紧凑，达到与 Gaussian 类似的 compactness，同时 rejection condition 只是 norm-two bound check。论文定义 continuous hyperball `B_R,l(r,c)`，并给出用于 bound Rényi divergence 的 Lemma 2.4 和 Lemma 2.5。

这一节还引入 imbalanced rejection sampling over hyperballs：由于 ML-DSA hint technique 对 signature 第二部分 `z^(2)` 的 verification condition 更严格，作者使用 imbalance factor `ν > 1` 扩展第一部分 randomness 的接受区域，同时保持第二部分接受区域较小，从而降低由第二部分导致的 rejection rate（来源：Figure 4；正文，Section 2.7）。

## 3. Threshold ML-DSA

Section 3 是论文核心，提出面向 small threshold settings 的 ML-DSA threshold variant。方案继承 Finally! 的 short replicated secret sharing 思路，但针对 ML-DSA 的 rejection sampling、infinity norm、rounding/hint 机制做了专门适配。作者强调，虽然多方 rejection sampling 会降低整体 acceptance probability，但通过 hyperballs 与 imbalanced sampling 利用 ML-DSA uniform sampling 的非紧性，可以保留较小签名与可接受通信开销（来源：正文，Section 3）。

Table 2 汇总参数：ML-DSA 原有参数包括 `Rq`、`(k,l)`、`τ`、`d`、`η`、`(γ1, γ2, β)`、`ω`；Threshold ML-DSA 新增 `K`、`ν`、`r'`、`r`、`M`，分别控制 parallel protocol repetitions、randomness expansion、randomness ball radius、target ball radius 和 per-party rejection parameter（来源：Table 2）。

### 3.1 Construction

#### Key Generation

Key generation 使用 short replicated secret sharing（RSS）。对每个大小为 `N-T+1` 的用户集合 `I` 采样一个 ML-DSA secret `s_I`，总 secret 为 `s = Σ_I s_I`，每个用户持有包含自己的那些 shares。由于最多 `T-1` 个 corrupted parties，至少有一个 share 完全不被 adversary 知道，从而 public key 在 MLWE assumption 下保持 pseudorandomness。任意 `T` 个参与者可通过合适 partition 重构 aggregate secret（来源：Figure 5；正文，Section 3.1）。

Figure 5 展示 Keygen：采样 `ρ`，扩展 `A = ExpandA(ρ)`，通过 `RSS(N,T,χs)` 得到 secret shares，计算 `t = [A I]·s`，再用 `Power2Round` 得到 `(t_top,t_bottom)`，最终 verification key 为 `(ρ,t_top)`，每方 secret key 包含 `tr` 和自己的 RSS shares（来源：Figure 5）。

#### Signing

Signing 协议允许任意 `T` 个 active signers 共同签名。核心是通过 deterministic `RSSRecover(act)` 公开决定 secrets 的 partition，使每个参与方只对自己的 partial secret `s_i^part = Σ_{I∈m_i} s_I` 执行 partial Fiat-Shamir with Aborts。每方生成 commitment `w_i = [A I]·r_i` 和 response `z_i = c·s_i^part + r_i`，最终 `z = Σ_i z_i` 形成 ML-DSA signature response（来源：Figure 6；正文，Section 3.1）。

协议为抵抗 rushing adversaries 设计为三轮 signing attempt：第一轮各方采样 randomness 并发布 commitment hash `Hcmt(vk,i,w_i)`；第二轮揭示 `w_i`；第三轮根据 aggregate commitment `w = Σ_i w_i` 计算 challenge `c`，各方生成 partial response 并执行 `HRej`。完整方案中和 ML-DSA 一样省略 `z^(2)`，由 verifier 用公开值恢复相关信息（来源：Figure 6；正文，Section 3.1）。

作者还指出第一轮可离线执行，且 Threshold ML-DSA 的 signature distribution 与 ML-DSA 不完全相同，因为 response 来自 hyperball rejection sampling 而不是 uniform sampling；但它保持相同 support，并在相同假设下满足 unforgeability（来源：正文，Section 3.1）。

#### Combine and Verify

Combine 聚合 partial signatures，计算 hint `h`，使 verifier 可从 `A·z^(1) - 2^d·c·t_top` 近似恢复 `HighBits(w,2γ2)`。如果 `||z^(1)||∞ >= γ1-β`、`||δ||∞ > γ2` 或 `||h||1 > ω`，则组合失败并 abort；否则输出标准 ML-DSA 格式的 `sig = (c_tilde, z^(1), h)`。Verify 与标准 ML-DSA verification 一致，检查 norm、challenge hash 和 hint weight（来源：Figure 7；正文，Section 3.1）。

### 3.2 Correctness and security

作者证明 Threshold ML-DSA 同时满足 p-termination correctness 和 unforgeability。Correctness 方面，Theorem 3.1 给出成功概率表达式：每个 parallel session 中，所有 `T` 方都通过 local rejection 的概率约为 `(1 - 1/M)^T`，再结合 `K` 个 parallel repetitions 和 final combination checks 得到整体成功概率 `p`（来源：Theorem 3.1；正文，Section 3.2）。

Unforgeability 方面，Theorem 3.2 声称，在 random oracle model 中，若 ML-DSA unforgeability 成立，且 `MLWEq,k,l,χ` 对 `χ ∈ {χs, χr, χz}` 困难，则 Figures 5-7 的 TSS 满足 TS-UF security。证明通过一系列 games 把 threshold forgery 逐步转化为 single-party ML-DSA forgery；关键步骤包括 lazy sampling commitments、提前采样 challenge、用 MLWE 替换 rejected commitments、用 ideal rejection sampling 消除 secret dependency，最后把 Threshold ML-DSA public key 替换为 ML-DSA public key（来源：Theorem 3.2；正文，Section 3.2）。

作者指出，当 `N <= 6` 时，static security 可通过 complexity leveraging 推出 adaptive security，理论损失至多 5 bits；他们认为该损失来自证明技术限制，而不是方案固有弱点（来源：正文，Section 2.2）。

### 3.3 Balanced partition of the shares for Replicated Secret Sharing

此节解决 RSSRecover 中如何把 shares 均衡分配给 active users 的问题。目标是找到 secrets partition `(m_i)`，最小化 `max_i |m_i|`，因为每方 partial secret 包含的 base secrets 越多，norm 越大，rejection sampling 参数和通信成本越差。

作者把问题建模为 bipartite graph max-flow：一侧为 users，另一侧为 secrets；用户拥有某 secret 时连边；给 user nodes 输入 flow `U`，secret nodes 输出 flow 1。如果 max-flow 覆盖所有 secrets，就得到最大负载不超过 `U` 的 balanced partition（来源：Figure 8；正文，Section 3.3）。

实际实现中，作者不在代码中运行 max-flow solver，而是对 `2 <= T < N <= 6` 预先 hardcode optimal assignments；当 `T=N` 时，每个 signing party 只持有一个 secret。Algorithm 6 给出各 `(T,N)` 的具体 partition，并通过用户 index permutation 适配任意 active set（来源：Algorithm 6；正文，Section 3.3）。

### 3.4 A Posteriori Key Sharing

A posteriori key sharing 允许用户把已有 ML-DSA signing key 分裂成 threshold shares，而不改变 verification key。作者将已知 secret `s` 分享为若干 short shares，使 shares 之和为 `s`。形式上使用 root lattice `L = {(s1,...,sS) ∈ Z^S, Σs_i = 0}` 的 coset sampling；如果直接使用 GPV sampler 的传统参数，share standard deviation 会很大，导致 ML-DSA verification 高概率拒绝并把通信放大超过 1000 倍（来源：正文，Section 3.4）。

安全性 caveat 是这种 key sharing 会泄露关于原 secret `s` 的非平凡信息。作者用 hint-MLWE problem 捕获该泄露，并证明 Gaussian secret 情况下可归约到 standard MLWE。Theorem 3.3 声称，带 a posteriori key sharing 的 TSS 在 Theorem 3.2 条件以及对应 `MLWEq,k,l,χhint` assumption 下仍满足 TS-UF security（来源：Theorem 3.3；正文，Section 3.4）。

参数讨论中，作者给出两种安全损失估计：一种构造可使 Threshold ML-DSA unforgeability 最多损失 7 bits，但通信成本最多增加 10 倍；若保持 share distribution 与原 key generation 的 standard deviation 匹配以保留通信成本，启发式分析显示安全损失最多 12 bits（来源：正文，Section 3.4）。

### 3.5 Parameter Selection

为保持 backward compatibility，作者保留 ML-DSA public parameters，仅引入 `K, r', r, ν`。参数选择流程是：先选 `φ` 控制 smooth Rényi divergence 的 `ε`；给定 partial secret norm bound `B` 后，选择满足 `r'^2 >= r^2 + B^2 + 2rB/φ` 的 radii；最后手动搜索 `K, r, r'`，以在每次 protocol execution 中达到至少 1/2 的 total success probability，同时最小化通信成本（来源：正文，Section 3.5）。

Table 3 给出 Threshold ML-DSA-44 在 `2 <= T <= N <= 6`、单次 signing attempt 成功概率目标为 1/2 时的每方通信量：`(2,2)` 为 10.5 kB，`(3,3)` 为 21.0 kB，`(4,4)` 为 42.0 kB，`(5,5)` 为 84.0 kB，`(6,6)` 为 194.2 kB；非 full-threshold 情况中如 `(4,6)` 为 388.4 kB、`(5,6)` 为 524.8 kB（来源：Table 3）。

作者指出，成本随 `T` 或 `N` 增长很快，原因有两个：所有 `T` 方必须同时通过 local rejection，因此 joint success 约为 `p^T`；partial secret 可能聚合多份 base secrets，增加 norm 并迫使更大 `r,r'`。Figure 9 可视化了 Threshold ML-DSA-44 的 per-party bandwidth 和 signing runtime，显示 N=2 与 N=3 的值在所有 T 上重叠，而更大 T/N 会显著抬高成本（来源：Figure 9；正文，Section 3.5）。

作者还估计更大 N 的 niche case：ML-DSA-44 在 `N=7` 时 worst case 约 6 MB、`T=3` 约 200 kB；`N=8` 时 worst case 约 70 MB、`T=3` 约 300 kB，每次 attempt（来源：正文，Section 3.5）。

## 4. Performance Evaluation

作者实现了完整 Threshold ML-DSA，语言为 Golang，基于 CIRCL library 扩展 secret-sharing 功能，并实现 ML-DSA 参数集 44、65、87。通信实验使用 libp2p 构建 peer-to-peer networking layer，每个 party 作为独立 libp2p peer，通过 direct TCP stream 通信（来源：正文，Section 4）。

### 4.1 Experimental Analysis

实验包括 local、LAN、WAN。Local 和 LAN 使用 consumer-grade MacBook M3、24 GB RAM；local simulation 为 single-threaded，单进程模拟各 party 计算，测 key generation、signing/combine、verification。WAN 使用 Amazon EC2 `t2.small` instances（Ubuntu 24.04.02，2.0 GiB RAM）和 Taipei 的 MacOS M3 leader，地点包括 Virginia、London、Seoul、Taipei（来源：正文，Section 4.1）。

Local ML-DSA-44 结果显示：`(3,3)` KeyGen 0.3669 ms、Sign+Combine 0.6810 ms；`(2,4)` 为 0.1709 ms、0.4570 ms；`(4,6)` 为 0.5016 ms、12.1949 ms；`(6,6)` 为 0.2181 ms、7.6784 ms。Verify 使用标准 ML-DSA verification，约 0.0306 ms（来源：Table 4）。

LAN 中，`(2,6)` signing 为 0.548 ms、约 15 个 TCP packets；`(4,6)` 为 18.216 ms、约 269 个 TCP packets；`(6,6)` 为 8.683 ms、约 137 个 TCP packets；同一 Wi-Fi 网络下 TCP RTT 估计为 124.166 µs（来源：Table 5；正文，Section 4.1）。

WAN 中，`(2,6)` Taipei-Seoul 为 27.34 ms，`(2,6)` Taipei-Virginia 为 620.43 ms，`(4,6)` Taipei-Virginia-London-London 为 750.65 ms，`(6,6)` Taipei-Virginia-London-London-Seoul-Seoul 为 659.55 ms。作者认为延迟反映每轮 critical path，而不是所有 point-to-point delays 之和；结果均低于典型 TLS handshake timeout 10-20s（来源：Table 6；正文，Section 4.1）。

### 4.2 Comparison with Prior Work

作者比较了 lattice-based threshold signatures，包括 T-Raccoon、Ringtail，以及并行工作的 Bienstock et al. threshold ML-DSA MPC 方案。

与 Raccoon variants 相比，Raccoon 去掉 ML-DSA 的 rejection sampling，threshold adaptation 更容易，per-party signing bandwidth 随 `(T,N)` 保持常数，但 signature 较大，约 10 kB。Table 7 显示，在 NIST level I 下，本工作 `Nmax=6`、6 rounds、per-party communication 21-1005 kB、verification key 1.3 kB、signature 2.4 kB；T-Raccoon `Nmax=1024`、3 rounds、40 kB communication、signature 12.4 kB；Ringtail `Nmax=1024`、2 rounds、613 kB communication、signature 13.4 kB（来源：Table 7）。

Table 8 的 local comparison 显示，`(2,2)` 时本工作 signing 1.128 ms、bandwidth 21.0 kB，Ringtail 58.287 ms、633.0 kB，T-Raccoon 1.787 ms、35.0 kB；`(4,4)` 时本工作 2.734 ms、84.0 kB，Ringtail 63.615 ms、633.0 kB，T-Raccoon 2.106 ms、35.0 kB（来源：Table 8）。

与 Bienstock et al. 相比，Table 9 在不同 security models 下按 corruptible parties `t` 做 full-threshold 对比。本工作在 Threshold ML-DSA-44 上 `t=1,2,3` 的 runtime 分别为 1.1 ms、1.4 ms、2.7 ms，communication 分别为 21.0 kB、42.0 kB、84.0 kB；Bienstock et al. 分别为 13.2 ms、18.7 ms、23.4 ms，communication 为 416.0 kB、705.0 kB、743.8 kB。ML-DSA-65 和 ML-DSA-87 上本工作也报告了更低 online signing/combine runtime 与 communication，但作者强调双方安全模型不同：本工作是 dishonest-majority，Bienstock et al. 是 honest-majority（来源：Table 9）。

### 4.3 Applications and Discussion

作者讨论三个应用方向。第一是 post-quantum PKI and TLS infrastructure：CDNs 等系统在 edge servers 间分发 private key material 会带来安全挑战，Threshold ML-DSA 可用标准 ML-DSA signature format 替代 keyless SSL 等集中式方案，避免单点失败。典型 3-of-5 deployment 可容忍两个 server failures，并且跨洲 sub-second signing latency 满足 TLS timeout 要求（来源：正文，Section 4.3；Table 6）。

第二是 cryptocurrency wallet security。Multi-device cryptocurrency wallets 常偏好少量高信誉参与方和低 threshold 值，例如 2-of-3 或 3-of-5；本文方案性能与这些偏好匹配，并且生成标准 ML-DSA signatures，因此 blockchain protocols 迁移到 post-quantum cryptography 时不需要改变签名格式（来源：正文，Section 4.3）。

第三是 critical infrastructure and Tor network。Tor directory authorities 需要生成 trusted random values 和签署 consensus documents，现有方案受限于缺少 practical standardized threshold schemes。作者认为 Threshold ML-DSA 适合小 threshold setting；Tor directory authorities 数量约 10，历史上保持较小，方案跨洲 sub-second latency 可满足 hourly consensus document generation 的要求（来源：正文，Section 4.3）。

## Ethical Considerations

### Stakeholder Analysis

作者识别了 research community、system designers、end users、adversaries、standards bodies 等利益相关方。对研究社区，本文提供第一个 practical ML-DSA-compatible threshold scheme，具有 formal security guarantees 和 open-source implementation；对系统设计者，本文提供迁移到 quantum-resistant cryptography 时保持 distributed signing security 的方案；对终端用户，分布式系统安全性和可用性可提升，但新 cryptographic schemes 也可能引入 implementation vulnerabilities（来源：正文，Ethical Considerations）。

### Ethical Principles Analysis

作者从 Beneficence、Respect for Persons、Justice、Respect for Law and Public Interest 分析。核心判断是：公开该研究有助于 post-quantum threshold cryptography、系统迁移和标准化；同时通过 transparent publication 和 open-source release 支持独立验证，增强公平访问和公共利益（来源：正文，Ethical Considerations）。

### Risk Assessment and Mitigation

潜在风险包括 implementation vulnerabilities、future cryptanalytic advances、adversarial misuse。缓解措施包括：基于 ML-DSA 相同 assumptions 的 formal security proofs、conservative parameter selection、open-source implementation 以便 community audit。未完全缓解的风险是所有 cryptographic research 都存在的未来 cryptanalysis 与 production implementation-specific vulnerabilities（来源：正文，Ethical Considerations）。

### Decision Rationale

作者认为，现有 threshold signatures 在 quantum computers 下会变得脆弱，而 cryptocurrency platforms、Tor 等系统需要 quantum-resistant alternatives。虽然公开新密码构造有风险，但如果不公开，关键系统在 quantum transition 中面临更大风险；formal proofs、conservative parameters 和 open-source artifacts 是支持发布的主要依据（来源：正文，Ethical Considerations）。

## Open Science

作者提供实现 artifacts 和 benchmark scripts，用于 community review 和 reproducibility。公开仓库包含四类内容：基于 CIRCL 的完整 Threshold ML-DSA implementation、LAN/WAN experiments 的 libp2p integration、local benchmarking tools、parameter selection scripts。作者也明确说明这些实现是 academic proof-of-concept prototypes，适合研究复现，但生产部署前需要额外 security review（来源：正文，Open Science）。