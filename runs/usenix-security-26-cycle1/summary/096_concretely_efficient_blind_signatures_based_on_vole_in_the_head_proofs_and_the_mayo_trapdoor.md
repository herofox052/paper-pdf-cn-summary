## 总体概括

这篇文章的大致领域是 post-quantum Blind signatures，面向 e-cash、anonymous credentials、e-voting、digital identity 等隐私保护应用。它要解决的问题是：现有后量子 Blind signature 主要基于 lattices，虽然已有进展，但 showing 阶段通信通常至少约 20 KB，prover 时间超过 100 ms，尚未达到作者认为的实用效率（来源：Abstract；Table 1）。

作者提出的核心方案叫 PoMFRIT：把 VOLE-in-the-head Zero-Knowledge proof system（VOLEitH NIZK）与 MAYO digital signature scheme 结合，用 MAYO 的 multivariate quadratic trapdoor 提供签名结构，用 VOLEitH 高效证明 MAYO 验证关系。文章还提出两类优化：一是优化 SHAKE256/Keccak-f[1600] 在 VOLEitH 中的证明，二是进一步构造 hash-free 的 One-More-MAYO Blind signature，避免在 NIZK 内证明 hash function evaluation。

重要结果包括：在 128-bit security 下，One-More-MAYO-128s 的 Blind signature 大小为 6.73 KB，签发通信为 0.45 KB，Sig3/showing 时间为 42.004 ms；One-More-MAYO-128f 的 Blind signature 大小为 10.39 KB，Sig3/showing 时间为 39.972 ms（来源：Table 3）。保守的 SHAKE256-deg16+MAYO-128f showing 时间为 75.591 ms，signature 大小为 41.65 KB（来源：Table 3）。作者还实现了首个面向 SHA-3 family hash functions 的 VOLEitH proof，并提出 VOLEitH-friendly hash function RainHash；RainHash512 的 VOLEitH proof size 为 7.6/10.5 KB，而 SHAKE256-deg16 为 14.9/21.1 KB，未优化 SHAKE256-deg2 为 55.5/80.1 KB（来源：Table 2）。

## 1. Introduction

论文首先说明 Blind signature 的基本用途：用户拥有消息 µ，签名者只看到 blinded version，最终 verifier 能验证消息上的签名，但 signer 不能把签发交互和最终 signature 关联起来。这类原语用于 e-voting、privacy-preserving e-cash、digital identity、surveys 等。

作者指出，经典 RSA-based Chaum Blind signatures 和 Schnorr signatures 不抗量子；而后量子方案主要集中在 lattices。已有 lattice-based 方案通常使用 Fischlin 的 round-optimal Blind signature 范式，但实现很少，且 Schnorr-based 后量子泛化在 bounded parallel signing sessions 之外有安全局限。

### 1.1 Our contributions

作者的主要贡献是构建并实现一种不依赖 lattice assumptions 的 plausibly post-quantum Blind signature scheme。整体仍遵循 Fischlin paradigm：用户先提交 commitment `c = COM.Com(µ, r)`，签名者对 commitment 签名，用户最终给出 NIZK proof，证明其知道 commitment opening 与 signer 对该 commitment 的有效签名。

关键实例化选择是 MAYO + VOLEitH。MAYO 验证本质上是 multivariate quadratic system evaluation，因此适合 VOLEitH 高效证明；难点在于 MAYO 是 hash-and-sign，普通构造需要在 ZK 内证明两次 SHAKE256 evaluation：一次用于 commitment，一次用于 MAYO verification。由于 Keccak-f[1600] 有 24 rounds、1600-bit state，直接证明代价很高。

作者提出三条优化路径。第一，利用 VOLEitH 可支持高 degree constraints 的特点，把 Keccak-f[1600] 每 6 轮提交一次，用 degree-16 约束替代逐轮 degree-2 证明，使 SHAKE256 proof size 减少约 75%（来源：正文，Section 1.1；Table 2）。第二，用 RainHash 替代 SHAKE256，进一步减少约 50% proof size（来源：正文，Section 1.1；Table 2）。第三，利用 VOLEitH 的 two-stage proof，把 randomness commitment 放在 π1 中，使 `h = H(µ, π1)` 可公开计算，从而把 commitment opening 证明简化为 `c = h ⊕ r`；再配合 Hash-free MAYO，使 NIZK 内不再证明 hash function call。

实现方面，作者基于 NIST PQ DSA Round 2 的 FAEST 和 MAYO codebase，使用 C++ 实现 NIZK circuits，通过 FFI 集成到 Rust。评估覆盖 NIST levels 1、3、5，并为每个 level 提供 small (`s`) 与 fast (`f`) variants（来源：正文，Section 1.1；Table 3）。

### 1.2 Technical Overview

MAYO 被概括为 trapdoor OWF：public key 描述 multivariate quadratic map `T : F_q^n -> F_q^m`，secret key 允许采样 preimage `s`，使 `T(s) = SHAKE256(µ)`。VOLEitH 对低 multiplicative depth 的 quadratic relation 很友好，因此适合证明 `T(s)` 的正确计算。

对 SHAKE256 的优化来自 Keccak round 的代数结构：Keccak round multiplicative degree 为 2，inverse degree 为 3。作者不再提交 `st0, st1, ..., st24` 全部 round states，而只提交 `st0, st6, ..., st24`，并证明 `Round^4(st_i) = Round^{-2}(st_{i+6})`，形成 degree-16 constraint，使 proof size 接近减少 4 倍（来源：正文，Section 1.2；Table 2）。

更高效的 commitment 技巧是：用户在与 signer 交互前先生成 VOLEitH proof 的第一部分 π1，它包含对 randomness `r = (r1, r2)` 的 linearly homomorphic commitments。随后令 `c = r1 ⊕ H(µ, π1)`，由 signer 对 `c` 签名。用户得到 σ 后，用 `r2` 提交 σ，并证明 committed σ 是 `r1 ⊕ H(µ, π1)` 上的有效签名。由于 `H(µ, π1)` 对 verifier 是公开的，ZK 内只需证明简单线性关系。

Hash-free MAYO 进一步把 MAYO verification 从 `T(s) = SHAKE256(µ)` 改成直接对 commitment target 求 preimage：`T(s) = c = h ⊕ r`。这样可避免在 NIZK 内证明 SHAKE256，但安全性依赖更强的 One-More-MAYO / one-more preimage resistance assumption（来源：正文，Section 1.2；Section 3）。

### 1.3 Related Work

作者把方案与 lattice-based Blind signatures 和 multivariate quadratic Blind signatures 比较。Table 1 显示，现有 lattice-based 方案 showing size 从 22 KB 到 150 KB 不等，部分方案 signing communication 可达数十 KB 到上千 KB；已有实现如 Lyubashevsky et al. [38] showing runtime `< 200 ms`，Argo et al. [3] showing runtime `< 500 ms`（来源：Table 1）。

作者的 128-bit variants 在 Table 1 中显示：SHAKE256-deg16+MAYO-128s/f signing 0.486 KB、showing 24.3/41.6 KB、runtime 178.1/75.6 ms；RainHash+MAYO-128s/f signing 0.486 KB、showing 16.5/27.8 KB、runtime 114.4/49.8 ms；One-More-MAYO-128s/f signing 0.469 KB、showing 6.7/10.4 KB、runtime 42/40 ms（来源：Table 1）。作者声称，regular MAYO 构造相对 Argo et al. [3] showing time 快约 5 倍、signature size 改善约 2.5 倍；One-More-MAYO 可达到 `< 45 ms` showing time 和 `≤ 7 KB` Blind signature size（来源：正文，Section 1.3；Table 1）。

## 2. Preliminaries

本节定义后续构造所需的 signature schemes、Blind signatures、commitments 和 hash functions。它的作用是把 correctness、blindness、one-more unforgeability、binding、hiding 等安全性质明确化，为 Section 5 和 Section 6 的安全证明服务。

### 2.1 Signatures

普通 signature scheme 包含 `KG`、`Sig`、`Ver`。安全性质包括 correctness 和 EUF-CMA。EUF-CMA 表示 adversary 即使能对最多 Q 条消息查询 signing oracle，也不能为未查询消息产生有效 signature。

### 2.2 Blind Signatures

Blind signature 被建模为五个算法：`KG`、`Sig1`、`Sig2`、`Sig3`、`Ver`。其中 `Sig1` 是 user 发送第一条消息，`Sig2` 是 signer 响应，`Sig3` 是 user 生成最终 blind signature。安全性质包括 correctness、blindness 和 one-more unforgeability。one-more unforgeability 要求 adversary 最多进行 Q 次 signing interaction，不能产生 Q+1 个不同消息上的有效 signatures。

### 2.3 Commitments

Commitment scheme 包含 `Setup` 和 `Com`，要求 correctness、binding 和 hiding。binding 阻止同一个 commitment 被打开为两个不同消息，hiding 阻止 signer 从 commitment 区分被提交消息。这在 Conservative BS 的安全证明中直接用于 blindness 和 one-more unforgeability。

### 2.4 Hash Functions

论文使用 SHAKE256 extended output function，并把它建模为 random oracle。SHAKE256 使用 Keccak[512] sponge 和 Keccak-f[1600,24] permutation；每轮包括线性层、置换层和 degree-2 的 χ 层，inverse map degree 为 3。作者强调，SHAKE256 并不是为 VOLEitH/MPCitH proof 友好设计的，因此 Section 7 提出 RainHash。

## 3. MAYO and one-more preimage resistance

本节回顾 MAYO signature 的 trapdoor 结构，并提出更强的 one-more preimage resistance assumption。这个假设是 Section 6 hash-free One-More-MAYO Blind signature 的核心安全基础。

### 3.1 Oil and Vinegar trapdoors

Oil and Vinegar trapdoor 的基本思想是：给定 multivariate quadratic map `T : F_q^n -> F_q^m` 和一个隐藏线性子空间 `O`，且 `T` 在 `O` 上为零，signer 可先采样随机 `v`，再求 `o ∈ O` 使 `T(v + o) = t`。由于 polar form 可把该条件化为关于 `o` 的线性方程，因此 secret key holder 能高效采样 preimage；不知道 `O` 的攻击者则被认为难以采样 preimage。

### 3.2 The MAYO trapdoor

MAYO 仍基于 multivariate quadratic map，但为了降低 Oil and Vinegar 的 public key size，不直接使用维度足够大的 oil space。它从 base map `T : F_q^n -> F_q^m` 出发，通过 whipping parameter `k` 构造更大的 `T* : F_q^{kn} -> F_q^m`。`T*` 由 `T(x_i)` 和 polar forms `T'(x_i, x_j)` 的线性组合组成，系数矩阵为 `E_{i,j}`。参数选择保证 `k dim(O) >= m`，从而恢复高效 preimage sampling。矩阵 `E_{i,j}` 需要避免非平凡线性组合低 rank，否则会导致 forgery attacks。

### 3.3 The MAYO algorithms

作者把 MAYO 抽象为 `TrapGen`、`Eval`、`SPre` 三个算法。`TrapGen` 生成 secret oil space `O` 和 public map `T`；`Eval` 计算 `T*(s)`；`SPre` 使用 trapdoor 对 target `t ∈ F_q^m` 采样 preimage `s`。传统 MAYO signature 再通过 hash-and-sign 把任意消息映射到 target。

Definition 3.1 定义了 `(n, q)-one-more preimage resistance`：adversary 得到 n 个随机 targets，最多查询 q 次 `SPre`，却要输出 q+1 个不同 targets 的 preimages。作者指出该定义推广了 MAYO 的 Whipped MQ Problem；`(1,0)` 情形等价于原始 MAYO 假设（来源：正文，Section 3.3）。

## 4. Non-Interactive Zero-Knowledge proofs

本节定义论文使用的 NIZK model，尤其暴露 VOLEitH 的 two-stage structure，以便 Section 6 能先生成 `π1` 并把其中的 randomness 用作 blind commitment。计算模型使用 arithmetic circuits，包含 Lift、Linear、Multiplication、Assert 四类 gates。

作者的 NIZK proof system 是 `Π = (P1, P2, V)`。`P1(C)` 输出第一部分 proof `π1`、random partial witness `w_r` 和 state；`P2(C, w, st)` 输出 `π2`；`V(C, π1, π2)` 验证。该模型仍在 random oracle model 中定义 correctness、Non-interactive Zero-Knowledge 和 knowledge soundness。作者还说明标准单阶段 NIZK 是该模型的特例：令 circuit 忽略 `w_r`，顺序运行 `P1, P2` 即可。

## 5. Blind Signatures from Plain MAYO

本节给出保守构造 Conservative BS，基本遵循 Fischlin paradigm。用户对消息 `µ` 生成 commitment `com = COM(cpk, µ, r)`，signer 用 MAYO 对 `com` 签名，用户最终用 NIZK 证明自己知道 `r` 和 MAYO signature `sig`，且 `MAYO.Ver(pk, Com(cpk, µ, r), sig) = 1`（来源：Algorithm 1）。

Theorem 5.1 证明 Algorithm 1 满足 correctness、blindness 和 one-more unforgeability。correctness 来自 commitment、MAYO signature 和 NIZK 的 correctness。blindness 证明思路是用 NIZK simulator 替换 `Sig3`，使最终 signature 不泄露 witness；剩余可见信息只是 commitments，若 signer 能区分消息则破坏 commitment hiding。one-more unforgeability 通过 reduction 到 MAYO 的 EUF-CMA：若 adversary 用 Q 次 signing query 产生 Q+1 个 blind signatures，NIZK extractor 可提取出 Q+1 个 MAYO signatures，其中至少一个对应未查询 commitment，从而得到 MAYO forgery。

该构造安全假设较保守，但需要在 NIZK 内处理 commitment hash 和 MAYO hash，因此性能不如 Section 6 的优化构造。

## 6. Blind signatures from One-More-MAYO

本节给出 Optimized BS。对 `h ∈ F_q^m` 和 MAYO public key `pk`，定义 circuit `C_{h,pk}`，输入 `(r, s)` 时检查 `T*(s) = h + r`。用户先运行 `P1(C)` 得到 `π1, r, st`，计算 `h = H(µ, π1)` 和 target `t = h + r`，把 `t` 发给 signer。signer 用 MAYO trapdoor 运行 `SPre` 得到 `s`，用户再运行 `P2` 证明 `T*(s) = h + r`，最终 signature 为 `(π1, π2)`（来源：Algorithm 2）。

Theorem 6.1 证明该 scheme 在 Definition 3.1 的 one-more preimage resistance assumption 下满足 correctness、blindness 和 one-more unforgeability。blindness 依赖 `r` 是 VOLEitH `P1` 生成的 uniform partial witness，且不能从 `π1` 恢复，因此 `t = H(µ, π1) + r` 对 signer 看起来随机。one-more unforgeability 则通过把 adversary 的 hash queries 映射到 one-more preimage game 中的 random targets，并用 NIZK extractors 从 forged proofs 中提取 `s_i, r_i`，得到超过 oracle 查询数量的 MAYO preimages。

该构造的主要代价是引入更强的 One-More-MAYO assumption；主要收益是 NIZK 内不再证明 symmetric primitive/hash function evaluation，因此 signature size 和 proving time 显著下降（来源：Table 3）。

## 7. Rain Hash Function

本节提出 RainHash，一种面向 MPCitH/VOLEitH 的 hash construction。作者的动机是：最保守构造需要在 VOLEitH proof 中证明 SHAKE256 permutation，而 SHAKE256 对 ZK proof 不友好；RainHash 通过较小 state 和较少 nonlinear operations 降低 proof communication 与 proving/verifying runtime。

Rain permutation 受 AES S-Box 和 Nyberg’s S-Box 启发。每轮由 field inversion S-Box、round constant 和 invertible matrix multiplication 组成；线性层在 VOLEitH 中代价较低，而 nonlinear inverse check 可高效证明。

RainHash construction 使用 7 rounds 的 Rain permutation，并在最后保留 linear layer；输入消息 `m` 在输出处 XOR 到 state，以类似 Davies-Meyer 的思想构造 hash（来源：Figure 1）。作者选择 7 rounds 是保守安全设计：Rain OWF 原先认为 4 rounds 保守、3 rounds 激进；考虑 hash 需要 collision/preimage resistance 且可能面对 inside-out/rebound 类攻击，作者把轮数加倍并保留安全余量（来源：正文，Section 7）。

RainHash512 是作者给出的 L1 security example，state size 为 512 bits。其 nonlinear communication complexity 每次 hash call 为 448 bytes；相比之下，未优化 SHAKE256 为 4800 bytes，VOLEitH-optimized SHAKE256 为 800 bytes（来源：正文，Section 7）。Table 2 显示 RainHash512s/f proof size 为 7.6/10.5 KB，SHAKE256-deg2s/f 为 55.5/80.1 KB，SHAKE256-deg16s/f 为 14.9/21.1 KB（来源：Table 2）。

## 8. Implementation

实现使用 NIST PQ DSA Round 2 submissions of MAYO and FAEST。MAYO codebase 提供 preimage sampling，作者只做少量 C 代码修改；VOLEitH NIZK 基于 C++ FAEST framework，实现 SHAKE256 和 MAYO verification 两类 circuit descriptions，尽可能用 AVX 实现 field operations。最终 Blind signature algorithms `Sig1`、`Sig2`、`Sig3`、`Ver` 在 Rust 中实现，并通过 `bindgen` 调用 C/C++ shared libraries（来源：正文，Section 8）。

RainHash 实现使用 AVX 优化。由于 `F_{2^512}` state 较大，乘法使用 Karatsuba algorithm，reduction 使用 Itoh-Tusuji algorithm。为适配 FAEST verifier 在 `F_{2^λ}` 上工作的特点，作者把 512-bit S-Box state 视为 `F_{2^128}^4` 上的 degree-3 polynomial，并通过 degree-4 irreducible polynomial 定义 `F_{2^128} ⊂ F_{2^512}` extension，从而避免把 verifier bit level 直接提高到 512 bits（来源：正文，Section 8）。

对 MAYO evaluation，作者没有逐个证明 `p_1(s), ..., p_m(s)`，而是把所有 `F_16` quadratic constraints 随机线性组合成一个 `F_{2^λ}` equation。随机系数列表必须在 prover committed to witness 之后选择；若至少一个 constraint 不满足，组合仍通过的概率为 `2^{-λ}`。该优化在作者参数集上把 MAYO trapdoor proving/verifying time 约减半（来源：正文，Section 8）。

主要实验结果见 Table 3。128-bit security 下，SHAKE256+MAYO-128s signature size 为 92.66 KB，Sig3 为 292.555 ms；SHAKE256-deg16+MAYO-128s 降至 24.32 KB 和 178.067 ms；RainHash+MAYO-128s 降至 16.51 KB 和 114.399 ms；One-More-MAYO-128s 降至 6.73 KB 和 42.004 ms（来源：Table 3）。fast variants 中，SHAKE256-deg16+MAYO-128f 的 Sig3 为 75.591 ms、signature size 为 41.65 KB；RainHash+MAYO-128f 为 49.783 ms、27.78 KB；One-More-MAYO-128f 为 39.972 ms、10.39 KB（来源：Table 3）。

更高安全级别下，One-More-MAYO-192s/f 的 signature size 为 15.49/23.31 KB，communication 为 0.68 KB；One-More-MAYO-256s/f 的 signature size 为 41.00/43.20 KB，communication 为 0.97 KB（来源：Table 3）。verification keys 包含 16/24/32B commitment public key、1.420/2.986/5.554 KB MAYO public key；secret key 为 MAYO secret key，大小 24/32/40B，对应 NIST levels 1/3/5（来源：Table 3）。

## 9. Acknowledgments

本节为致谢内容，说明匿名 reviewers、shepherd 以及相关资助来源。它不影响技术贡献和实验结论。

## Ethical Considerations

作者认为该工作主要提升 e-cash 和 anonymous credential schemes 等场景中用户隐私，并展示某些 cryptographic primitives 可在量子攻击模型下保持可行。作者也承认 fully anonymized payments 可能带来 money laundering、sanctions avoidance、terrorism financing 等社会风险，但认为可加入 traceability mechanisms，且 ZK-based approaches 适合支持这类机制。作者声明该工作不影响当前运行中的系统、服务或用户，也不造成直接伤害（来源：正文，Ethical Considerations）。

## Open Science

作者公开 artifacts，包括 README、codebase、benchmarks、test and benchmark script `bench.sh`，GitHub 地址为 `https://github.com/shibammukherjee/pq_blind_signatures`，Zenodo DOI 为 `https://doi.org/10.5281/zenodo.17979641`（来源：正文，Open Science）。实验平台为 Intel Ultra 9 Processor 185H、Ubuntu 24.04，编译器为 gcc 13.3.0，编译参数包括 `-O2` 和 `-fomit-frame-pointer`（来源：正文，Open Science）。

## A. On the One-More-MAYO assumption

附录 A 讨论 One-More-MAYO assumption 与 MAYO 的 EUF-CMA security 的区别。OMM adversary 可对任意 chosen outputs 请求 preimages，而 EUF-CMA 中 preimages 通常对应 hash output。作者认为这种额外能力看起来不会直接帮助 forge extra signatures，但确实需要新假设。

作者讨论两个自然攻击方向。第一，查询 0 的 preimage 是否会泄露 secret key space；作者认为不会，因为 secret key 采样的 0-preimages 与 uniform random preimages 统计接近，落入 secret space 的概率极小。第二，preimage oracle 可把 MAYO trapdoor 的 multicollision 稍微扩大：对 MAYO1，不使用 oracle 时 polynomial time 最多可得到 size 11 的 multicollisions，使用 oracle 可得到 size 12；作者认为 size 12 multicollisions 不构成实际威胁，但这说明新的 hardness assumption 确实是安全证明所必需的（来源：正文，Appendix A）。

## B. VOLE-in-the-head-based NIZKs

附录 B 解释 VOLEitH-based NIZKs 如何工作，并说明它们兼容 Section 4 的 two-stage NIZK notion。

### B.1 How VOLEitH-based NIZKs work

VOLE correlation 由 prover 持有 `u, v`，verifier 持有 global key `∆` 和 keys `x`，满足 `x = u · ∆ - v`。这可视为对 prover value `u_i` 的 linearly homomorphic commitment。VOLE-based ZK 的问题是天然为 designated verifier，但 Baum et al. 的 delayed VOLE functionality 允许 prover 先生成 VOLE correlations，之后用 Fiat-Shamir 选择 `∆`，从而形成 non-interactive proof。

Figure 2 总结 VOLEitH proof steps：prover 先生成 random vector commitments，再 expand 到 small VOLEs，计算 correction values 并组合成 big VOLE；随后经过 random challenges、VOLE consistency proof、witness commitment、amortized ZK proof 和 final challenge `∆`，verifier 检查 VC openings、consistency proof 和 amortized ZK proof（来源：Figure 2）。

### B.2 Computation on commitments in VOLEitH

本节说明如何在 VOLE commitments 上计算 circuits。线性 gates 可本地计算；multiplication 可通过 `cmul` 或 degree-reducing multiplication `drmul` 处理；Assert gates 用于证明 commitment 的 leading coefficient 为 0。为了效率，多个 Assert gates 可通过随机线性组合 amortize，只做一次检查。

该机制解释了为什么 MAYO 的 quadratic evaluation 和 RainHash/SHAKE256 circuit 可以嵌入 VOLEitH proof 中，也解释了 Section 8 中把多个 MAYO constraints 合并成一个随机线性组合的实现思路。

### B.3 VOLEitH and our NIZK notion

作者说明其 NIZK 模型与 VOLEitH 的对应关系：Figure 2 中第一条消息加上部分 consistency proof 构成 `π1`，后续 witness commitment、ZK proof、openings 等构成 `π2`。为了让 simulator 能在 two-stage setting 下工作，作者增加一个 `rand` 和 `comrand = H(rand)` 机制，proof size 增加 `4λ` bits，并要求 prover/verifier 各多做一次 hash call（来源：正文，Appendix B.3）。作者随后论证 correctness、Zero-Knowledge 和 straight-line extractable knowledge soundness 仍可从原 VOLEitH proof system 继承。