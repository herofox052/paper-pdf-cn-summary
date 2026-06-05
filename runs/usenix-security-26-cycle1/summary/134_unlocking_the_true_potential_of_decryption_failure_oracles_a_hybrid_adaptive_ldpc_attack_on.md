## 总体概括

这篇文章的大致领域是 post-quantum cryptography 的 side-channel/oracle-based key-recovery attack，目标对象是标准化后的 Module-Lattice-based Key-Encapsulation Mechanism，即 ML-KEM/Kyber。

它要解决的问题是：过去普遍认为 Decryption Failure (DF) oracle 在 lattice-based schemes 上不如 binary Plaintext-Checking (PC) oracle 高效，尤其在 noisy/imperfect oracle 下需要大量 oracle queries 或 traces。作者挑战这一判断，提出 DF oracle 的灵活性尚未被充分利用。

研究动机来自两点：一是 ML-KEM 已成为 FIPS 203 标准，实际部署会放大实现级 side-channel 风险；二是现有 DF oracle 攻击，如 GoFetch，需要大量测量并依赖昂贵 post-processing，且难以扩展到更高安全级别。

作者的核心方法是 Hybrid Adaptive-LDPC Attack：先构造在多个 secret coefficients 上的 balanced, high-information parity checks，再用 belief propagation/LDPC decoding 聚合 noisy oracle responses，并根据 posterior PMF 自适应生成下一批 queries。其关键思想是让 oracle 输出接近均衡，从而逼近 noisy binary channel 的 Shannon information bound。

重要成果包括：在 oracle accuracy ρ=95% 时，ML-KEM-512 只需约 2,400 次 oracle calls，达到 theoretical lower bound 的 1.43 倍；ML-KEM-768 只需约 2,950 次 oracle calls，达到 lower bound 的 1.35 倍，并优于多项 prior binary PC/DF oracle attacks（来源：Table 1）。在 GoFetch 场景中，该方法将 ML-KEM-512 key recovery 的平均 key-recovery traces 降到约 6,047.84，73/100 次实验可将 Hamming distance 控制在 4 以内，且不再需要原 GoFetch 的 lattice-reduction post-processing（来源：Table 3，Figure 6）。

## 1. Introduction

作者首先说明 ML-KEM/Kyber 通过 Fujisaki-Okamoto (FO) transform 从 CPA-secure PKE 转换为 CCA-secure KEM，但该 transform 在实现层面会引入 oracle-based side-channel 攻击面。攻击者可提交 crafted ciphertexts 给 decapsulation，并从 timing、power、microarchitectural behaviors 等泄漏中抽象出 oracle，用于恢复 secret key。

论文区分了几类 oracle：binary PC oracle 通常让 decrypted message 依赖单个 secret coefficient，并在两个可预测 plaintext 之间区分；General PC oracle 和 DF oracle 则判断 decrypted plaintext 是否等于 reference plaintext，在 FO-transformed KEM 中两者可视为数学上等价。作者将 binary PC、General PC、DF oracle 统称为 one-bit-bound oracles，因为每次 query 最多提供 1 bit 信息。

### Motivation

现有 PC oracle 攻击有两条主线：一类优化 perfect oracle 下的 query efficiency，如 Huffman coding/adaptive coding；另一类处理 inaccurate oracle，但通常依赖 majority voting 或 error-detection，噪声上升时效率下降。LDPC-based 方法有较强 error correction，但此前多为 non-adaptive，缺少 adaptive information gain。

作者指出，DF oracle 被低估的原因是已有攻击构造不够高效。例如 Hermelink et al. 对 ML-KEM-768 的 DF attack 需要约 7,000 次 perfect DF oracle queries，是 information-theoretic lower bound 的 4.49 倍；相比之下，本文在 noisy oracle ρ=95% 下只需 2,950 次 queries（来源：正文，Section 1；Table 1）。

### New Techniques

本文技术核心有两点。第一，构造涉及多个 secret coefficients 的 linear combinations/parity checks，而不是逐个攻击单个 coefficient；这样既能直接形成 LDPC decoder 所需的 parity-check-like constraints，也能通过调节 coefficients 和 threshold 让 oracle output 接近 0.5/0.5，从而最大化 Shannon information。

第二，攻击是 multi-phase adaptive framework：初始阶段收集 high-information queries；随后用 belief propagation decoder 计算每个 coefficient 的 posterior PMF；再根据仍然不确定的位置生成新的 targeted queries。这个 loop 将 adaptive querying 与 LDPC error correction 结合起来，既避免纯 adaptive 方法在 noisy oracle 下早期错误传播，又比纯 non-adaptive LDPC 更省 queries。

### Research Contributions

主要贡献包括：提出结合 adaptive querying 与 LDPC belief propagation 的 hybrid attack framework；证明精心设计的 DF oracle attack 在 noisy setting 中可以达到甚至超过 state-of-the-art binary PC oracle attacks；并将方法应用到 GoFetch microarchitectural side channel，减少超过一个数量级的 measurement traces，去掉昂贵 post-processing，并使高安全级别 scheme 的 full key recovery 具备可行性（来源：正文，Section 1）。

## 2. Preliminaries

本节给出 ML-KEM 背景、符号和 threat model，为后续构造 chosen ciphertext 和 oracle predicates 做准备。作者使用环 \(R_q = Z_q[x]/(x^n+1)\)，其中 \(n=256\)，secret vector \(s=(s_0,\ldots,s_{d-1})\)，并用 \(s[i]\) 表示展平后的 secret coefficient。

### 2.1 ML-KEM (Kyber)

ML-KEM 原名 CRYSTALS-Kyber，是基于 Module Learning with Errors (MLWE) 的 KEM，并通过 FO transform 实现 IND-CCA security。论文用简化版 Algorithm 1 展示 KeyGen、Encaps、Decaps 流程，其中 decapsulation 的关键计算是从 ciphertext \((c_1,c_2)\) 得到 \(u',v'\)，再计算 \(m' \leftarrow Comp_q(v' - sk^T u',1)\)（来源：Algorithm 1）。

ML-KEM 三个参数集为：ML-KEM-512 使用 \(n=256,d=2,q=3329,\eta_1=3,\eta_2=2,(d_u,d_v)=(10,4)\)；ML-KEM-768 使用 \(d=3,\eta_1=2,\eta_2=2,(10,4)\)；ML-KEM-1024 使用 \(d=4,\eta_1=2,\eta_2=2,(11,5)\)，三者均使用 \(q=3329\)（来源：Table 2）。

### 2.2 The Threat Model

攻击者是 chosen-ciphertext side-channel adversary：可向 ML-KEM decapsulation device 提交 crafted ciphertexts，并观察 timing、power 或 microarchitectural side-channel leakage。论文将物理泄漏抽象成 oracle，以便把平台相关的泄漏发现和数学 key recovery 分离。

本文关注 one-bit-bound oracle。Binary PC oracle 让攻击者通过 side channel 判断 decrypted plaintext 是否落在两个精心构造的值之一；DF oracle/General PC oracle 则判断 crafted ciphertext 解密结果是否仍等于 reference message。作者选择 DF oracle 术语，是因为它更一般，也更贴合 GoFetch 场景中“decryption 产生 unexpected value 导致 pointer dereference 行为差异”的物理现象（来源：正文，Section 2.2）。

## 3. New Key-Recovery Approach for ML-KEM

本节是论文核心，说明如何设计接近 Shannon limit 的 DF oracle queries，并把它们组合成 full key recovery。

### 3.1 Information-Theoretic Foundations

作者把每次 oracle query 看作对 secret random variable \(S\) 的 binary predicate \(X=f(S)\)，实际观测为 noisy output \(Y=X\oplus E\)，其中 \(E\leftarrow Ber_{1-\rho}\)，\(\rho>1/2\) 是 oracle accuracy。Lemma 1 证明，在固定 \(\rho\) 时，mutual information \(I(S;Y)=H_2(r)-H_2(\rho)\)，当 oracle output balanced，即 \(r=1/2\) 时达到最大 \(1-H_2(\rho)\)（来源：正文，Section 3.1）。

这意味着攻击设计的目标不是随意构造 predicate，而是尽量让 oracle 输出接近均衡。Figure 1 展示了一个单 coefficient predicate \([s[i]>0]\) 在 ML-KEM-768 中高度不均衡，\(\Pr(0)=0.6875,\Pr(1)=0.3125\)，说明传统单 coefficient encoding 的信息利用率较低（来源：Figure 1）。

### 3.2 Creating Basic Chosen Ciphertexts

作者的基本构造让 oracle output 同时依赖 \(\omega>1\) 个 secret coefficients，令 \(S=(s[i_0],\ldots,s[i_{\omega-1}])\)。这样 support size 增大到 \(|B_{\eta_1}|^\omega\)，更容易找到 balanced encodings。本文最终选择 \(\omega=4\)，因为它在信息均衡性和 key-recovery complexity 之间折中较好（来源：正文，Section 3.2）。

具体地，作者操控 ciphertext 中的 \(u'\) 和 \(v'\)，使 decryption failure 与某个 linear inequality 相关，例如 \(z_0s[i_0]+\cdots+z_{\omega-1}s[i_{\omega-1}]\gtrless T\)。相比只攻击 secret coefficients 的 sum，该方法直接针对 joint distribution，避免不同向量因相同 sum 而 aliasing。Figure 2(a) 用 \(\omega=2\) 可视化了单个 hyperplane encoding（来源：Figure 2）。

### 3.3 Utilizing DF Benefits: Complex Encoding

DF oracle 的优势在于它能检测 decrypted message 在任意位置是否偏离 intended message，因此作者不只在一个位置设置 nonzero noise \(\delta[j]\)，而是在多个位置设置，使一个 oracle query 等价于多个 inequalities 的 OR。这样可以得到更复杂、更少结构化、更容易均衡的 encoding。

关键技巧来自 Kyber 的 negacyclic ring structure：通过让 \(u'\) 和 \(\delta\) 的 nonzero positions 按 cyclic shifts 对齐，可以让多个 inequalities 依赖同一组 \(\omega\) 个 secret coefficients，而不是扩大到 \(2\omega\) 或更多变量。论文称这种构造为 full rotation encoding；当 \(\omega=4\) 时，一个 query 可形成 4 个围绕相同 4 个 coefficients 的 inequalities（来源：正文，Section 3.3；Figure 2）。

### 3.4 Key-Recovery Strategy

作者将每次 query 的信息组合成完整 key recovery。理论 lower bound 用 \(H_2(s)/(1-H_2(\rho))\) 表示，其中分子是 secret key entropy，分母是 noisy one-bit oracle 的 channel capacity（来源：正文，Section 3.4）。

#### 3.4.1 Multibit Encoding

初始阶段固定一组 secret coefficients，并对同一组使用多个 encodings，形成 multibit encoding。作者先随机采样 10,000 个 balanced full rotation 1-bit encodings，再贪心组合，使输出 bitstring 尽量均匀。实验中选择 7 bits 作为 cutoff；当 \(\rho=0.95\) 时，理论上 7 次 oracle calls 的信息上限为 4.99522 bits，而实际平均可获得 ML-KEM-512 的 4.66449 bits、ML-KEM-768 的 4.67581 bits，即每 7 calls 损失约 0.3 bits（来源：正文，Section 3.4.1）。

#### 3.4.2 Batches: New Adaptive Approach

初始 full rotation encodings 覆盖的是相互独立的 coefficient groups，还不足以恢复整个 secret。因此作者引入 batch-based adaptive linking queries：先根据已有 oracle outputs 估计每个 coefficient 的 posterior PMF，再随机划分 coefficients，每组选 4 个，并从约 12,000 个候选 encodings 中选择当前 posterior 下最 balanced 的 encoding。

每个 batch 包含 \((n/\omega)\cdot d\) 个新 queries。所有历史 full rotation responses 和 batch responses 一起送入 belief propagation/LDPC decoder，更新每个 coefficient 的 marginal PMF。Figure 3 展示了两阶段策略：初始阶段在 structured/disjoint groups 内做强约束，batch 阶段用 flexible basic encodings 在 groups 之间建立 links（来源：Figure 3）。

作者在 ML-KEM-512 和 ML-KEM-768 上用 \(\rho=0.95\) oracle、100 个 keys 做 simulation。Figure 4 显示随着 oracle calls 增加，average Hamming distance 持续下降；不一定每次直接达到 distance 0，但若剩余 Hamming distance \(\le 4\)，作者用 meet-in-the-middle post-processing，两张约 \(2^{20}\) 大小的列表，在单线程 C 实现中可在 1 秒内恢复 key（来源：Figure 4；正文，Section 3.4.2）。

#### 3.4.3 Hybrid Adaptive Algorithm Using LDPC

Algorithm 2 总结完整流程：先用 precomputed 7-bit full rotation encoding 收集初始 responses，计算 initial PMFs；然后反复执行 batch loop，包括 random partition、跳过低 entropy group、FindBalancedEncoding、BuildBatchCt、QueryOracle、LDPC-Decode；最后从 PMFs 输出 estimated secret key（来源：Algorithm 2）。

该算法的重点是 hybrid：初始阶段利用 full rotation encoding 高效提取信息，后续阶段根据 posterior uncertainty 自适应补充 linking constraints，LDPC decoder 则同时负责信息聚合和 error correction。

### 3.5 Investigating Extremely High-Noise Oracle

作者还估计 extremely noisy oracle 下的表现。方法是通过重复调用原始 noisy oracle 并用 likelihood ratio/posterior threshold 把它“提升”为更高 accuracy 的 effective oracle，本质上是带 soft information 的 majority-voting-like procedure。

对于 ML-KEM-768，若 basic oracle accuracy 为 \(\rho=0.515\)，提升到 \(\rho'=0.95\) 后平均需要 4,291,390 traces，ratio 为 1.79。作者还比较了一个相关 ePrint 工作：在 \(\rho=0.51\) 下，对方 noisy binary PC oracle 报告 ML-KEM-768 平均 19,319,143 traces，ratio 3.57；本文方法平均 9,690,509 traces，ratio 1.79（来源：正文，Section 3.5）。

## 4. Application to GoFetch Attack on Kyber

本节把前述 framework 应用于 GoFetch microarchitectural side channel，展示 DF oracle 在真实硬件泄漏中的可利用性。

### 4.1 Adversary Model and Attack Phases

GoFetch 利用 Data Memory-Dependent Prefetcher (DMP)：当 CPU 发现加载的数据“像 pointer”时，会尝试 dereference/prefetch 对应地址。攻击者构造 ciphertext，让 decrypted message 是否包含目标 pointer 取决于 secret-dependent predicate；随后通过 Prime+Probe 观察 DMP 是否 prefetch，从而得到 DF oracle。

攻击者是同机 unprivileged process，与 victim 不共享内存，因此不能使用 Flush+Reload，而使用 Prime+Probe 和 high-resolution timer。攻击分 calibration 和 key recovery 两阶段。Calibration 包括 eviction set search、compound eviction sets、profiling。Profiling 中作者收集 1,000 次 timing measurements，将 cache hit 和 cache miss/DMP activation 建模为 Gaussian distributions；Figure 5 展示了两类 latency 分布（来源：Figure 5）。

攻击时，作者对一组 timing measurements 计算 \(P(H_0|t)\) 和 \(P(H_1|t)\)，其中 \(H_0\) 是 cache hit，\(H_1\) 是 cache miss，并在 posterior 超过 0.85 时停止测量。作者发现实际 key recovery 中把 oracle 当作 binary output 反而更有效（来源：正文，Section 4.1）。

### 4.2 Executing the Attack

为了实例化 DF oracle，作者构造 decrypted message 中的 pointer \(ptr\) 和 bit-flipped pointer \(ptr'\)。GoFetch 发现 DMP 对 64-bit pointer 的高 8 位和低 7 位 bit flips 不敏感；本文利用这一点，在敏感 bit 区域选择 flipped bit，使 DMP 是否 dereference \(ptr\) 与 secret-dependent predicate 对应。

对于 basic encodings，作者固定 \(v\)，通过改变 \(u\) 中 nonzero positions 来攻击不同 secret coefficients。这样突破了原 GoFetch 只能恢复部分 coefficients 的限制，能够覆盖全部 secret coefficients（来源：正文，Section 4.2）。

对于 full rotation encodings，朴素地构造四个相同 pointer 的数组不可行，因为 DMP 似乎只对前两个重复 pointer 敏感。作者绕过方法是构造 \([ptr'\oplus1, ptr'\oplus2, ptr'\oplus4, ptr'\oplus8]\)，这些值在低 7 位不同但指向同一 cache line，从而避免 DMP 因重复值停止扫描。作者还观察到该技术在 flipped bit \(i\ge 14\) 时更可靠，但未完全解释原因（来源：正文，Section 4.2）。

实验在 100 个 random secret keys 上运行，initial profiling 只做一次。ML-KEM-512 中，73/100 次实验最终 Hamming distance \(\le 4\)，被视为成功；这些成功 run 的平均 measurement repetitions 为 2.69，empirical accuracy 为 0.9614，key-recovery traces 为 6047.84，最终 Hamming distance 为 0.73（来源：Table 3）。Figure 6 显示 final Hamming distance、Prime+Probe measurements 和 empirical oracle accuracy 的分布，说明 oracle accuracy 有较大波动，主要受 OS interrupts、context switches、background processes 等系统噪声影响（来源：Figure 6）。

### 4.3 Comparison with the GoFetch Attack

相较原 GoFetch，本文方法最大的差异是直接处理 noisy oracle，而不是对每个 ciphertext query 做大量重复来构造高精度 oracle。原 GoFetch 对 Kyber-512 使用 392 recoverable coefficients、每个 coefficient 8 个 ciphertexts、每个 ciphertext 32 traces，总计 100,352 traces；并需要平均 7.5 小时的 lattice reduction post-processing，运行环境是 128 logical cores、1.48 TB RAM 的 Intel Xeon Platinum 8352Y server（来源：正文，Section 4.3）。

本文方法在 GoFetch 场景中将 online trace acquisition 降低约一个数量级，并通过能够攻击全部 coefficients 消除了 lattice reduction。原 GoFetch 因 DMP 忽略 pointer 高 8 位和低 7 位，对 ML-KEM-512 只能恢复 392/512 个 coefficients，剩余 120 个需 post-processing；对于 ML-KEM-768/1024，未恢复 coefficients 数量随 key size 增长，使 lattice-reduction search space 变得不可行。本文方法不受该限制，可恢复全部 coefficients（来源：正文，Section 4.3）。

## 5. Discussions

本节讨论攻击性质、可扩展性和防御影响。

### 5.1 Attack Properties

作者认为该攻击在 query efficiency 上 near-optimal，因为 ML-KEM-768 在 \(\rho=0.95\) 下达到 2,950 calls，对应 theoretical lower bound 2,186，ratio 1.35；ML-KEM-512 达到 2,400 calls，对应 lower bound 1,674，ratio 1.43（来源：Table 1）。

方法也可能扩展到 multi-value PC oracles，但在更大输出空间里寻找 optimally balanced queries 会变成更复杂的 optimization problem。对于 ML-KEM-1024，作者认为框架可直接沿用 ML-KEM-768 的方法；虽然 secret key space 比 ML-KEM-768 大 \(4/3\)，但由于 ML-KEM-1024 的 \((d_u,d_v)=(11,5)\) 提供更细粒度的 ciphertext construction control，所需 traces 增幅可能小于 \(4/3\)（来源：正文，Section 5.1；Table 2）。

### 5.2 Countermeasures

对 one-bit-bound oracle attacks，masking 和 blinding 这类提高噪声、降低 signal 的 hardening 仍然概念上有效，但本文表明它们的安全裕度需要重新评估。原因是本文攻击能在更少 traces 下利用同样的 leakage；例如 first-order masked software 曾被报告可产生约 \(\rho\approx0.96\) 的 oracle accuracy，而 Section 3.5 还显示即使 highly noisy hardware-masked scenario \(\rho\approx0.515\) 也可能被利用（来源：正文，Section 5.2；Section 3.5）。

在 GoFetch 场景中，本文没有改变根本泄漏源 DMP，因此原 GoFetch 建议的 countermeasures 仍有效：通过 ISA extension 禁用 DMP，或将 cryptographic computation 限制在没有 active DMP 的 cores 上，可以从源头消除该 oracle（来源：正文，Section 5.2）。

## 6. Conclusion and Future Works

论文总结称，DF oracle 并非天然低效；通过 balanced high-entropy parity checks、adaptive query generation 和 LDPC belief propagation，DF oracle attack 可以在 noisy environments 中逼近 information-theoretic lower bound，甚至超过 state-of-the-art binary PC oracle attacks。

作者选择 ML-KEM 作为目标，是因为其已标准化为 FIPS 203 且将长期部署。未来工作包括：扩展到 multi-value plaintext checking oracle attacks；在更低 accuracy/protected platforms 上优化参数；寻找更多物理平台泄漏来实例化 DF oracle；研究 high-order masked platforms；进一步分析本文发现的 DMP halting scan behavior 及其 bypass 技术；并探索 browser sandbox adversary model 下是否可行（来源：正文，Section 6）。

## A. Extended Analysis of Encoding Strategies

附录用 \(n=16,\omega\le4\) 的 toy model 解释为什么 full rotation encoding 是本文选择的核心构造。作者比较三种策略。

Arbitrary disjoint encoding 可自由选择 \(\omega\) 个 secret coefficients，但通常难以获得 balanced encoding。Sliding window method 通过固定距离让 linear combinations 在 secret 上滑动，灵活性较高，但每个 inequality 只覆盖部分变量，不同变量参与次数不均，降低了 granularity 和 balanced encoding 的概率（来源：Table 4）。

Full rotation encoding 构造 closed loop，使 \(\omega\) 个 inequalities 都依赖同一组 \(\omega\) 个 variables，因此比 sliding window 更容易得到 balanced encoding，也更适合高效 key recovery。其缺点是要求 \(\omega\) 整除 \(n\)，由于 \(n=256\)，\(\omega\) 实际上适合取 power of 2；同时它主要在单个 polynomial ring 内工作，跨 polynomial linking 需要在 batch phase 中使用更灵活的 basic encodings 补足（来源：Table 5；正文，Appendix A）。