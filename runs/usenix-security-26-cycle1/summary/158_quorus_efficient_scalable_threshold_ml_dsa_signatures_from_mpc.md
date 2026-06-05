## 总体概括

这篇文章研究的是 post-quantum threshold signature，目标是把标准化的 ML-DSA 做成可扩展、可证明安全、且能直接兼容 NIST 标准验证流程的 threshold 方案。核心动机是：现有 lattice-based threshold 签名大多是“threshold-friendly”自定义方案，无法直接对接标准 ML-DSA 验证；而直接用 generic MPC 跑原始 ML-DSA 又太贵。作者的主线做法是先改造 ML-DSA signing，使其适合 MPC，再用一组高效 MPC 原语实现 threshold 签名，并在 honest-majority active security 下给出 UC 证明。实验上，协议保持 ML-DSA 的签名和公钥大小不变，且支持任意数量 party；在线阶段的 per-party communication 可做到 0.31/0.43/0.59 MB（ML-DSA-44/65/87，成功签名，communication-optimized 版本），签名大小仍是 2.4 KB、公钥 1.3 KB（来源：Abstract，Table 3，Table 7）。

## 1. Introduction

### 1.1 Our Contribution

作者给出的是首个高效、可扩展、且兼容标准 ML-DSA verification 的 threshold ML-DSA 方案。贡献分两部分：一是提出一个 MPC-friendly 的 ML-DSA signing 变体，并证明它与原始 ML-DSA 在安全性上等价；二是把这个变体通过一组 MPC building blocks 实现成 threshold signing protocol。作者强调该协议不需要新假设，签名大小和验证 key 大小都与标准 ML-DSA 对齐，并且每轮 rejection sampling 的 online communication 低至每 party 150 KB（来源：Abstract）。

### 1.2 Related Work

这部分回顾了 lattice-based threshold signatures 的几条路线：基于 Schnorr 风格的 threshold-friendly 方案、Raccoon 及其变体、以及少量直接面向 ML-DSA verification 的工作。作者指出，现有多数方案要么不是标准 ML-DSA compatible，要么只支持很小规模 party，或者依赖 dishonest-majority security。与并行工作 Borin et al. [11] 相比，本文方案更慢，但能做到 UC security、honest-majority、以及 arbitrary number of parties；并且输出的签名和公钥仍保持 ML-DSA 原生大小（来源：Section 1.2，Table 7）。

### 1.3 Technical Overview

ML-DSA 的标准 signing 过程是：采样 `y`，计算 `w = Ay mod q`，分解出 `w1`，再由 `c = H(m, w1)` 生成 challenge，最后算 `z = cs + y` 并做 rejection sampling。难点在于 `H` 必须对隐藏输入做 hash，这在 MPC 中代价极高。作者的关键想法是把 `w1` 先公开出来，再在 `w` 上加入一个小噪声 `e_w`，让 rejected transcript 也能被模拟；这样就能把 hash 放到 MPC 外部执行，并把昂贵部分拆成适合通用 MPC 的子任务。论文还指出，ML-DSA 不能简单套 Schnorr-style threshold combiner，因为 ML-DSA signature 还有 norm 约束，多个 share 公开合并会破坏分布和安全性（来源：Section 1.3）。

## 2. Preliminaries

### 2.1 Module Lattices and ML-DSA

作者回顾了 ML-DSA 的代数环境：环 `R = Z[x]/(x^N + 1)`、模 `R_q`，以及常见参数 `q = 8380417`、`N = 256`、`d = 13`（来源：Table 1）。ML-DSA 使用 SHAKE-256 生成 public key digest `tr`、message digest `µ` 和 Fiat-Shamir challenge `c`；相关 support functions 包括 `Power2Roundq`、`DecomposeMod`、`HighBits`、`LowBits`、`MakeHint` 和 `UseHint`。不同 security level 的参数见 Table 2：ML-DSA-44/65/87 分别使用 `(k, ℓ) = (4,4)/(6,5)/(8,7)`，`η = 2/4/2`，`τ = 39/49/60`，`γ1 = 2^17/2^19/2^19`，`γ2 = 95232/261888/261888`，`ω = 80/55/75`，对应的期望 rejection-sampling 重复次数 `Mrep` 为 4.25/5.09/3.85（来源：Table 2）。

### 2.2 Secure Multiparty Computation

这部分说明作者在 UC framework 下设计协议，并采用 active security 的 honest-majority setting，设 `n = 2t + 1`。秘密共享使用 Shamir over `F_q` 和 `F_2^k`，并依赖标准 MPC 功能：`FOpen`、`FMult`、`FCoin`、`FRand`、`Fedabits`、`Fdabits`。作者也说明了其方法并不严格依赖 Shamir，理论上可迁移到更一般的 ABB 风格模型，但本文为了 concreteness 和实验可落地性，选用了 honest-majority Shamir 路线（来源：Section 2.2）。

### 2.3 Some Core Functionalities

这里主要把后文会用到的 MPC primitives 明确下来：`FOpen` 负责重构共享值，`FMult` 负责乘法，`FCoin`/`FRand` 负责随机采样，`Fedabits` 和 `Fdabits` 负责在 arithmetic domain 与 binary domain 之间做细粒度转换。后面的 threshold signing、rejection sampling、bit decomposition、以及 offline preprocessing 都是围绕这些功能模块展开的（来源：Section 2.3）。

## 3. MPC-friendly ML-DSA Signing

### 3.1 Defining Unforgeability

作者把原始 ML-DSA signing 改成 Algorithm 1：在 `P1` 中额外采样小噪声 `e_w`，计算 `w = Ay + e_w` 并分解出 `w1, w0`；在 `P2` 中计算 `z = cs + y`、`w̄0 = w0 - ce`，若 norm check 失败则返回 incomplete signature `(w1, c, ⊥)`，否则返回 `(c, z, h)`。这里最重要的概念是 `UF-CMA⊥`：如果 oracle 只返回 incomplete signature，那么攻击者不应因此更容易在同一消息上伪造完整签名。作者还指出，这个改动基本不改变原始 rejection rate；按他们的经验，Line 6 的失败概率大约是 0.02，而且把 `e_w` 从 hint 计算里略去不会明显影响正确性（来源：Section 3，Algorithm 1，正文）。

### 3.2 UF-CMA⊥ Security of Modified ML-DSA

作者证明了两个核心结论：第一，修改后的 ML-DSA 在 QROM 中满足 `UF-CMA⊥`，前提是原始 ML-DSA 的 `UF-NMA` 安全性成立，并假设相应的 MLWE 类假设；第二，修改后的 identification protocol 满足 `scHVZK`。证明思路是把 transcript 分成 accepting 和 rejected 两类分别模拟：accepting transcript 可以像标准 Fiat-Shamir with Aborts 那样模拟；rejected transcript 则利用额外噪声 `e_w` 和 MLWE 随机性来模拟。然后借助 adaptive reprogramming lemma，把 `UF-CMA⊥` 归约到 `UF-NMA`，从而说明 incomplete signatures 不会给同一消息上的后续 forgery 带来额外优势（来源：Theorem 1，Theorem 2，Section 3.2）。

## 4. Threshold ML-DSA Protocol

### 4.1 Performing Rejection Sampling Securely

这一节把 rejection sampling 做成 MPC 子功能 `FRejSamp`。核心问题是：不能泄露到底是哪一个 coefficient 触发了失败，否则会给 key recovery 攻击留下侧信道。作者的做法是先把多个比较结果通过 `FLTC` 算成 bit，再用 `FBatchedOR` 判定“是否至少有一个失败”。`FBatchedOR` 通过若干随机线性组合、打开掩码和随机 mask `u` 来避免暴露失败位置；最终 `FRejSamp` 只输出一个是否 reject 的 bit。文中给出 Lemma 1 和 Lemma 2，说明这些子协议在相应 hybrid model 下可实现目标功能（来源：Section 4.1，Protocol 3，Protocol 4，Lemma 1，Lemma 2）。

### 4.2 Threshold ML-DSA: Online Phase

在线协议 `ΠT-MLDSA` 的 key generation 通过 `FCoin`、`FRand`、`FOpen` 生成公开 key，并把 secret shares 存下来；preprocessing 则通过 `FPrep` 提前生成 `w1, w0, y` 的共享。签名时，party 先打开 `w1` 并计算 challenge `c = H(µ, w1)`，再本地计算 `z = cs + y` 和 `w̄0 = w0 - ce`，随后调用 `FRejSamp`；若失败，返回 incomplete signature，否则打开 `z` 并计算 hint `h`。作者证明 `ΠT-MLDSA` 在 hybrid model 下 UC-realizes `F_T-MLDSA`，并指出在线阶段本质上只需要一次 arithmetic opening、一次 rejection sampling，以及在成功时再多一次 opening（来源：Section 4.2，Theorem 3）。

### 4.3 Threshold ML-DSA: Offline Phase

offline phase 负责实现 `FPrep`，也就是提前生成 `w1, w0, y`。对于 ML-DSA-65 和 ML-DSA-87，作者用 bit decomposition `FBitDec` 和 `edabits` 来实现 `DecomposeMod`；其中 `δ = (q - 1)/(2γ2)` 是 2 的幂，因此可以直接取低位。对于 ML-DSA-44，`δ = 44` 不是 2 的幂，所以作者改用一个基于 `Z_q^*` 中 44 阶子群的特殊协议 `πMod-44`，借助离散对数和一个公开多项式 `F` 来求 `r mod 44`。对应地，作者分别给出 `Theorem 4` 和 `Theorem 5`，证明这些 preprocessing 协议都能实现 `FPrep`（来源：Section 4.3，Theorem 4，Theorem 5）。

#### 4.3.1 ML-DSA-44 Offline Phase

ML-DSA-44 的特殊性在于 `δ = 44` 不是 power-of-two，所以不能直接按低位分解处理。作者用 `πMod-44` 把 `r mod 44` 转化成在 44 阶循环子群上的离散对数恢复，再把这个子过程嵌入 `ΠPrep-44`，最终得到和其他 security level 一致的 preprocessing 目标（来源：Section 4.3.1）。

## 5. Performance and Experiments

### 5.1 Communication, Rounds, and Benchmarks

作者实现了 online phase，使用 Dalskov 的 SCL 库，统计参数取 `κ = 40`；`FMult` 的 triple 生成用 DN07，代价是总计 `9.5n` 个 field elements。`FOpen` 有两种实现：all-to-all（1 轮，`n(n-1)` field elements）和 king-based（2 轮，`4n` elements）。Table 3 显示，成功签名时 communication-optimized 版本的 per-party online communication 在 3/7/15/31/63 parties 下分别是 0.31/0.31/0.31/0.31/0.31 MB（ML-DSA-44）、0.43/0.43/0.43/0.43/0.43 MB（ML-DSA-65）、0.59/0.59/0.59/0.59/0.59 MB（ML-DSA-87）；round-optimized 版本则从 0.15/0.21/0.29 MB 增长到 4.87/6.7/9.14 MB（来源：Table 3）。Table 4 给出 offline communication：ML-DSA-44/65/87 分别约为 6-330.1 MB、4.1-369.9 MB、5.5-499 MB/party，round 范围分别是 86-108、81-103、81-103（来源：Table 4）。Table 5 表明，在 15 parties 下并行运行 1/2/4/8 个 `S IGN` 可把期望 rounds 从 149 降到 82/50/35，同时把期望 `ΠRejSamp` 迭代数从 5.09 降到 2.78/1.69/1.20；对应 per-party communication 也随并行度上升而增加（来源：Table 5）。Table 6 的单轮 rejection-sampling 计算时间（忽略网络）在 3 到 63 parties 间分别为：ML-DSA-44 6.3→196.4 ms、ML-DSA-65 8.7→261.2 ms、ML-DSA-87 11.9→343.1 ms（来源：Table 6）。结合 Table 2，完整签名通常需要约 4-5 次 `S IGN` 尝试（来源：Table 2，Section 5.1）。

### 5.2 Comparison to Related Works

Table 7 对比了 128-bit security 下的 lattice-based threshold signatures。本文方案的两种 online 版本都兼容标准 ML-DSA verification，且 public key / signature size 固定为 1.3 KB / 2.4 KB；代价是 online rounds 和 communication 高于 Borin et al. [11]：本文 C 版本为 29 轮、952 KB/party，R 版本为 16 轮、1444 KB/party，而 [11] 为 2 轮、`≤525 KB`/party，但只支持 `N ≤ 6` 且是 dishonest-majority unforgeability。相比之下，Raccoon-based 的 Finally!、Ringtail、EKT、T-Raccoon 在 rounds 或 communication 上更小，但都不是 ML-DSA-compatible，且签名/公钥通常更大（来源：Table 7）。

## Ethical Considerations

作者把相关方分为 technical stakeholders、deployers/operators 和 users/society，并指出主要风险来自超出证明威胁模型使用、超过 `t` 个 key shares 被腐化、随机性复用、以及非 constant-time 实现。文中给出的缓解措施包括明确 threat model、使用 game-based 与 UC security proof、在代码里标明 ephemeral randomness 的使用边界，以及提醒该 proof-of-concept 版本尚未评估 side-channel resilience（来源：Ethical Considerations）。

## Open Science

作者已实现并 benchmark 了 online phase，补充材料和复现实验所需代码可在 Zenodo 获取，DOI 为 `10.5281/zenodo.17888654`（来源：Open Science）。