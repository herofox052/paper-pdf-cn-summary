## 总体概括

这篇文章属于 SNARK / zkSNARK 系统与密码协议实现领域，核心问题是：现有高效 SNARK prover 虽然时间复杂度已接近线性，但 prover 的 RAM 占用仍随电路规模线性增长，导致大规模证明需要服务器级机器和大量内存。作者提出 Scribe，一种基于 read-write streaming 的低内存 SNARK：不试图压缩 prover 的内部状态，而是把大状态放到 disk storage，并限制访问模式为顺序读写流，从而利用预取、流水线、批处理等 I/O 优化。

Scribe 基于 HyperPlonk，将其 PIOP 和 polynomial commitment 组件改造成 read-write streaming 版本。理论上，证明规模为 N 的 arithmetic circuit satisfiability 时，Scribe prover 需要 O(N) cryptographic/group operations、O(N) field operations、O(log N) random-access memory 和 O(N) external storage，同时保持 HyperPlonk 的 prover/verifier 时间复杂度和 succinct proof size（来源：正文，Section 1.1）。实验上，Scribe 在 AWS 服务器上可证明 2^28 gates，使用低于 750 MiB 内存，最大实例约用 145 GB disk，延迟只比 memory-intensive HyperPlonk 高 1.1-1.2×，但比 Gemini 快 10.5×、比 Epistle 快 13.5×（来源：Figure 2；正文，Section 10.1）。在 iPhone 13 Pro Max 上，Scribe 可扩展到 2^24 gates，而 HyperPlonk 在 2^19 gates 耗尽内存，差距为 32×（来源：Figure 3；正文，Section 10.1）。

## 1. Introduction

论文从 SNARK 在 blockchain rollup、cryptocurrency bridges 等场景中的需求出发，指出这些应用常需要证明数十亿 gates 的电路。现有 SNARK prover 的内部状态通常随 computation size 线性增长，而不是随 computation 的空间复杂度增长；例如 HyperPlonk 证明 10 kB 数据的 SHA256 hashing correctness 需要超过 16 GB RAM（来源：正文，Section 1）。

### 1.1 Our results

作者的主要贡献包括三点。第一，提出 read-write streaming model：算法只有少量 random-access memory，并把大规模状态存为 external storage streams；这些 streams 只能从头到尾顺序 read / write / restart / swap mode。第二，构造 Scribe：一个用于 arithmetic circuit satisfiability 的 linear-time read-write streaming SNARK，保留 HyperPlonk 的线性 prover 结构，但把随机访问内存从 O(N) 降到 O(log N)（来源：正文，Section 1.1）。第三，实现并评估 Rust/arkworks 版本，证明 2^28 gates 在服务器上约 1.5 h 完成，read-write streaming 相对 HyperPlonk 约 10% overhead，并相对 prior low-memory SNARK 接近一个数量级提速（来源：正文，Section 1.1；Figure 2）。

## 2. Notation and preliminaries

本节定义向量、矩阵、binary representation、multilinear polynomial、multilinear extension、Lagrange basis polynomial、oracle access、bilinear group 和 inner product 等符号。核心背景是 multilinear polynomial 在 boolean hypercube 上的 evaluation representation，因为 HyperPlonk 和 Scribe 的 PIOP / PC 都围绕这类多项式构造。

### 2.1 Background: HyperPlonk

Scribe 选择 HyperPlonk 作为起点，因为 HyperPlonk prover 对 N 规模电路只需 O(N) field operations 和 O(N) group operations，且实践性能强、支持 custom gates（来源：正文，Section 2.1）。HyperPlonk 遵循 “Polynomial IOP + Polynomial Commitment -> SNARK” 范式：PIOP 负责把 circuit satisfiability 转成多项式 oracle 检查，PC 负责对多项式 commit 和 open。

HyperPlonk 的 PIOP 包含 gate satisfaction 和 wiring constraints 两类检查。gate satisfaction 被编码为 zerocheck；wiring constraints 被编码为 permcheck；permcheck 又依赖 multiset-equality-check、prodcheck 和 sumcheck（来源：Figure 1）。原始 HyperPlonk 的 PST multilinear PC commit/open 是线性时间，但需要线性空间，因此 Scribe 的关键是把这些组件改造成低随机访问内存的 streaming 版本。

## 3. Read-write streaming algorithms

本节正式定义 read-write stream：stream 有底层有序集合、指针、read/write mode 和长度，支持 read、write、init、restart、swapmode、len。read-write streaming algorithm 输入 read-only stream，输出 RW stream，可使用 sublinear random-access memory，并可分配中间 streams。

作者区分 random-access space complexity 与 streaming space complexity：前者是 RAM 等可随机访问空间，后者是算法分配的中间 stream 总长度；输入输出 stream 不计入算法自身的 streaming allocation，以便组合分析（来源：正文，Section 3）。

### 3.1 Composition of RW streaming algorithms

作者给出 RW streaming algorithms 的组合规则。若算法 A 调用 B 作为 subroutine，总时间叠加，random-access space 和 streaming space 可复用，因此只需加上 B 的最大额外空间而不是每次调用累加（来源：正文，Lemma 3.3）。这对 SNARK 很重要，因为 PIOP 输出的多项式可以写到 disk，然后被 PC.Commit 和 PC.Open 复用，避免 read-only streaming 中常见的重算。

### 3.2 Common RW streaming subroutines

论文定义 Zip、Map、Reduce、SplitLSB / SplitEO 等通用 streaming subroutines。这些是后续 sumcheck、PIOP 和 PC 实现的基础，用于表达按顺序合并流、映射流、规约流以及按低位拆分流。

## 4. Constructing RW streaming SNARKs

本节说明如何把 RW streaming PIOP prover 与 RW streaming PC scheme 组合成 RW streaming SNARK prover。prover 在每轮调用 PIOP 生成 round polynomials，把它们交给 PC.Commit；最后对 verifier 查询的多项式调用 PC.Open，组装 commitments、opening proofs 和 Fiat-Shamir transcript。

组合定理表明，如果 PIOP、Commit、Open 都是低内存 streaming 算法，则 SNARK prover 的时间、random-access space、streaming space 由这些子组件线性组合。应用本文 Section 6 的 PIOP 和 Section 7 的 PC，得到 circuit satisfiability 的 RW streaming argument prover：O(N) cryptographic time、O(log N) random-access space、O(N) streaming space（来源：正文，Corollary 4.2）。

## 5. Read-write streaming sumcheck

sumcheck 是许多 PIOP 的核心。标准 Thaler linear-time sumcheck prover 对 d 个 multilinear polynomial 的 product 使用 O(dN) 时间，但需要 O(dN) 空间来保存每轮折叠后的表（来源：正文，Section 5）。论文目标是在不触发 read-only streaming lower bound 的情况下，用 RW streams 保存中间折叠状态。

### 5.1 Linear-time RW streaming sumcheck

作者把 Thaler 算法中的 Sum 和 FoldInPlace 改写为 RWSum 和 RWFoldInPlace。RWSum 顺序扫描输入 stream 计算 round polynomial evaluations；RWFoldInPlace 把左右相邻元素按 verifier challenge 线性组合后写入新的中间 stream。对 `(d, l)-sumprod` polynomials，该算法保持 O(d l N) 时间，并把 random-access space 降到 O(d + l)，streaming space 为 O(dN)（来源：正文，Section 5.1；Table 1）。优化包括共享 monomial 的读取、以及对 Lagrange basis polynomial `eq` 采用 on-the-fly read-only streaming 生成以减少 I/O。

## 6. Read-write streaming PIOPs

本节把 sumcheck 扩展成 HyperPlonk 所需的 zerocheck、prodcheck、multiset-equality-check、permcheck 和完整 HyperPlonk PIOP。Table 1 汇总了复杂度：prodcheck、multiset-equality、permcheck、HyperPlonk PIOP 都达到 O(N) time、O(log N) random-access space、O(N) streaming space；verifier time、query complexity 和 soundness error 与 HyperPlonk 对应组件相同（来源：Table 1）。

### 6.1 Zerocheck

zerocheck 证明多项式 p 在 boolean hypercube 上处处为 0。作者把它规约为带 Lagrange basis polynomial `eq(r, b)` 的 sumcheck，并设计 O(N) 时间生成 `[eq(r,b)]` stream 的算法。单点直接计算 `eq` 需 O(log N)，但通过维护状态并按 binary counter 顺序更新，`Eq.Next()` 达到 amortized O(1) 时间，总乘法更新次数至多 2N（来源：正文，Section 6.1）。

### 6.2 Prodcheck

prodcheck 证明两个 polynomial evaluation tables 的比值乘积等于给定 σ。HyperPlonk 使用 Setty-Lee prodcheck，将其规约为两个 zerocheck。read-only streaming 会因为反复生成中间 ν 表而需要 O(N log N) 时间或不兼容的 interleaved order；Scribe 利用 RW streams 把 ν^(i) evaluations 存到 disk，从而以 O(N) 时间、O(log N) random-access space 生成 ν（来源：正文，Section 6.2）。

### 6.3 Multiset-equality-check

multiset-equality-check 证明两个 multilinear polynomial 在 hypercube 上的 evaluations 作为 multiset 相等。它通过随机 α 规约为 prodcheck：检查 `∏(p(x)+α)/(q(x)+α)=1`。该规约只需 read-only streaming 地对 p、q 做 `+ α` 映射，因此增加 O(N) time 和 O(1) 额外空间（来源：正文，Section 6.3）。

### 6.4 Permcheck

permcheck 证明 `p(x)=q(π(x))`。作者用随机 β 把它规约为 multiset-equality-check：比较 `{p(x)+β·int(x)}` 与 `{q(x)+β·int(π(x))}`。由于 `int(x)` 和 `int(π(x))` 可以顺序生成或由输入 stream 提供，该规约同样只需 O(N) time 和 O(1) 额外空间（来源：正文，Section 6.4）。

### 6.5 PIOP for HyperPlonk

完整 HyperPlonk PIOP 把 circuit satisfiability 规约为一个 permcheck 和一个 zerocheck。Scribe 对 witness、selector、permutation polynomial 使用 SplitLSB 等流操作拆分，并调用上述 RW streaming PIOPs。最终 HyperPlonk PIOP 达到 O(N) time、O(log N) random-access space、O(N) streaming space（来源：Table 1）。

## 7. Read-write streaming PC schemes

本节构造多种 multilinear polynomial commitment schemes 的 RW streaming 版本，包括 PST、Hyrax、Multilinear Halo、BMMTV21 和 Dory。Table 2 显示这些 schemes 的 commit/open 均保持 O(N) time；不同 scheme 在 SRS size、streaming space、check time 和 proof size 上不同。例如 PST 的 SRS size 为 O(N)，commit/open time 均为 O(N)，open streaming space 为 O(N)，check time 和 proof size 均为 O(log N)（来源：Table 2）。

### 7.1 Building block: multi-scalar multiplication

MSM 是 PC 的关键操作。朴素 streaming MSM 顺序读取 scalars 和 group elements 可在线性 cryptographic time 完成；作者还说明可把 Pippenger’s algorithm 分块应用，在 m random-access space 下实现 O(λN / log(λm)) group additions（来源：正文，Section 7.1）。

### 7.2 Read-write streaming PST

PST 是 HyperPlonk 使用的 multilinear PC。Commit 可直接用 streaming MSM 计算 `C=<p,ck_n>`。Open 的难点是生成 witness polynomials `q_1,...,q_n`；read-only naive 方法会因每轮从头计算而需要 O(N log N)。Scribe 通过反向变量消除和 RW streams 产生 `g`、`h`、remainder polynomials，并直接 commit witness polynomials，从而保持 cryptographic linear-time。实现上还用 BatchCommit 避免多次扫描 commitment key，并减少 Open 中间 I/O（来源：正文，Section 7.2）。

## 8. Related work

本节把 Scribe 与 read-only streaming SNARKs 和 complexity-preserving SNARKs 对比。核心论点是：read-write streaming 允许把中间状态写入 external memory 并复用，因此能避免 read-only streaming 在组合 PIOP 和 PC 时常见的重算开销。

### 8.1 Read-only streaming SNARKs

Block et al. 的 read-only streaming SNARKs 可达 logarithmic RAM，但 prover time 为 quasi-linear，且未实现。Gemini 是 O(N log^2 N) prover time、logarithmic RAM；Epistle 改进到 O(N log N)，但由于其 prodcheck 仍规约到 sumcheck，最佳时间仍是 superlinear（来源：正文，Section 8.1）。Scribe 的差异在于允许 read-write external streams，因此可保持 O(N) prover time。

### 8.2 Complexity-preserving SNARKs

复杂度保持型 SNARKs 试图让 prover time/space 只比原计算多 polylog overhead。IVC-based 方法通常支持 uniform computations，并可能需要 non-black-box cryptography、random oracle heuristics 或递归开销。Mangrove 通过 folding-based IVC 构造，Ligetron 具有 O(N log N) prover time 和 O(sqrt(N)) random-access space，但 Ligetron 不提供 succinct verifier（来源：正文，Section 8.2）。

## 9. Implementation

作者用 Rust 和 arkworks 实现 Scribe，并基于 HyperPlonk implementation 改造。实现模块化，可替换 PC scheme 和 elliptic curve；还改造 jellyfish circuit construction framework，使其输出 witness streams（来源：正文，Section 9）。

### 9.1 Tools for read-write streams

实现包括四类基础设施。第一，低开销 serialization/deserialization，包括一种非标准 elliptic curve point compression，用更低 decompression cost 换取整体节省。第二，FileVec：API 类似 Rust Vec，但用临时磁盘文件作为 backing storage，小到阈值后自动切换为 memory-backed storage，并在 Linux/MacOS 上分别使用 O_DIRECT / F_NOCACHE 减少 OS file-system cache 造成的内存膨胀。第三，file-backed multilinear polynomials，把 evaluations 存在 disk 或以 read-only stream 生成。第四，BatchedIterator：批处理、并行化并组合 map/filter/enumerate/zip 等操作以减少 disk I/O（来源：正文，Section 9.1）。

## 10. Evaluation

评测回答三个问题：Scribe 是否能扩展到大电路、read-write streaming 相对 memory-intensive proving 的 overhead、以及 witness synthesis 的内存成本。baseline 包括 memory-intensive HyperPlonk (HP)、low-memory Gemini 和 Epistle；Scribe 与 HP 都使用 PST。所有 proof systems 配置 BLS12-381；Scribe 的 FileVec 在 ≤ 2^17 elements 时切换为 memory-backed storage（来源：正文，Section 10）。

实验服务器是 AWS EC2 i3en.3xlarge，Intel Xeon Platinum 8175 CPU，12 cores at 3.1 GHz，7.5 TiB storage，96 GiB memory；Scribe、Gemini、Epistle 限制为最多 750 MiB memory，HP 可用全部内存。移动端实验使用 iPhone 13 Pro Max，6 cores、6 GiB RAM、256 GiB disk（来源：正文，Section 10）。

### 10.1 Q1: Scalability

在 AWS 上，Scribe proving time 随 instance size 线性增长；延迟比 Gemini 小 10.5×、比 Epistle 小 13.5×，仅比 HP 高 1.1-1.2×（来源：Figure 2；正文，Section 10.1）。disk usage 也线性增长，约 480 bytes/gate；最大 2^28 gates 实例使用 145 GB disk（来源：正文，Section 10.1）。在 iPhone 上，Scribe 比 Gemini 快 7×，比 HP 慢 1.1-1.2×，但能扩展到 2^24 gates；HP 在 2^19 gates 时耗尽内存，即 Scribe 支持 32× 更大电路（来源：Figure 3；正文，Section 10.1）。

### 10.2 Q2: Overhead of read-write-streaming

作者通过改变 compute-to-I/O ratio 测量 streaming overhead。线程数变化实验显示，在 1、4、8 threads 下，Scribe 相对 HP 的 overhead 没有显著随线程数增大，说明合理线程数下 Scribe 不主要受 I/O bound 限制（来源：Figure 4）。带宽节流实验固定 8 threads，并限制 disk bandwidth；带宽降低会使 Scribe 延迟变差，表明出现 I/O bottleneck，但即使退化后仍小于 HP 的 3× latency（来源：Figure 5；正文，Section 10.2）。

### 10.3 Cost of witness synthesis

作者用随机生成 circuits 评估 witness synthesis 的时间和内存：电路大小从 2^15 到 2^28，working set size 分别为 2^15、2^17、2^20。结果显示 witness synthesis memory 分别小于 68 MB、72 MB、110 MB，时间均小于 proving time 的 1%（来源：正文表格，Section 10.3）。这支持作者的说法：在其框架中，把高层 witness 转成 wire/variable assignments 的成本相对 proof generation 很小。

## Ethical Considerations

论文认为 Scribe 主要影响 cryptography researchers、protocol developers 和依赖这些系统的 end users。其潜在正面影响是降低 client devices 生成 SNARK proofs 的门槛，特别是 privacy-preserving blockchains 中的 private transactions / private smart contracts；潜在负面影响是隐私增强技术也可能被用于更难检测的 money laundering 等场景。作者认为提升隐私的收益值得承担这些风险，并通过公开论文与软件 artifact 提高可审查性（来源：正文，Ethical Considerations）。

## Open Science

作者声明所有评测 artifacts 可在 Zenodo repository 获得，仓库是 Rust workspace，包含 streaming infrastructure、Scribe implementation 和 benchmark harnesses。由于 Epistle 代码不公开，仓库不支持自动复现实验中的 Epistle 对比；这些 benchmark 使用作者从 Epistle 作者处获得的 private copy（来源：正文，Open Science）。

## Appendix A. Comparing arkworks versions

Scribe 使用 arkworks v0.5，而 baselines 使用 v0.4。作者运行 arkworks benchmark suite 说明版本差异不是 Scribe 性能优势来源：field arithmetic 基本相同，MSM 在 v0.4 反而更快，例如 G1 MSM 为 844.5 ms (v0.4) vs 975.4 ms (v0.5)，G1 sparse MSM 为 140.6 ms vs 155.8 ms（来源：Appendix A 表格）。

## Appendix B. Lagrange sumcheck

附录提出 Lagrange sumcheck，用于 sumprod sumcheck 中某个 constituent polynomial 是 `eq(t,X)` 的情形。该协议不把 `eq(t,X)` 存到 streaming memory，而是 on-the-fly 生成 folded evaluations，从而改进 RW streaming zerocheck 的具体效率。特殊 multilinear 情形还能构造 O(N) time、O(sqrt(N)) streaming space、O(log N) random-access space 的 RW streaming sumcheck prover（来源：Appendix B）。

## Appendix C. RW streaming prover for HyperPlonk

附录给出 prodcheck、multiset-equality-check、permcheck 和 HyperPlonk relation 的更形式化 RW streaming algorithms。HyperPlonk relation 将 circuit 表示为 gate arity、gate type selector、wiring permutation 和 gate functions，并把 witness、selector、permutation 转为 multilinear extensions。最终算法对 witness 和 selector streams 做 SplitLSB，并调用 RW streaming permcheck 与 zerocheck（来源：Appendix C）。

## Appendix D. Read-write streaming PC schemes from inner product arguments

附录说明如何把 generalized inner product argument (GIPA) 改造成 RW streaming prover。read-only streaming GIPA 每轮要重算 folded vectors，带来 log N overhead；RW streaming prover 则把每轮折叠后的 `G'`、`x'`、`w'` 写入中间 streams，递归处理到长度 O(1)，总计 O(N) group/field operations，且只需 O(1) random-access space 管理 stream pointers（来源：Appendix D）。

### D.1 PC schemes from inner product arguments

Multilinear polynomial evaluation 可写成 inner product `<p, eq_z>`，因此 IPA 可直接导出 PC scheme。借助 Section 6.1 的 streaming `eq_z` 生成方法和 Appendix D 的 RW streaming IPA，可得到 RW streaming commit/open，但该类 scheme 可能有 linear verifier time 和 linear-sized commitment key（来源：Appendix D.1）。

### D.2 PC schemes from VMV products

Hyrax / Dory / BMMTV21 类 PC 把 multilinear polynomial evaluation 转成 vector-matrix-vector product。read-only streaming 的难点是 Commit 适合 row-major order，而 Open 需要 column-major style 的 `l^T M`，转置会引入高空间成本。RW streaming 版本用两个大小约 sqrt(N) 的中间 streams 逐行累加 `l_i * M_i`，避免显式转置，实现 O(N) time、O(log N) random-access space 和 O(sqrt(N)) streaming space 的 Open 思路（来源：Appendix D.2；Table 2）。

## Appendix E. Read-write streaming and external memory

附录把 RW streaming model 与 external memory / parallel disk model (PDM) 对齐。RW streaming 可看作 PDM 的受限情形；反过来，任何“好”的 RW streaming algorithm 都可通过批量读写 block size B 转成 PDM algorithm，I/O complexity 约为原 read/write 操作数除以 B（来源：Appendix E，Lemma E.2）。这解释了为什么顺序 stream pattern 能被实际磁盘批处理优化。

## Appendix F. Restrictions of our RW streaming model

附录解释模型中的若干限制不损失一般性：输出 stream allocation 可在伪代码中为清晰起见显式初始化；如果算法需要修改 input stream，可先复制到 RW stream；如果有多个输入或输出 streams，可通过 concatenation 改写成单输入/单输出形式，且不恶化渐近复杂度（来源：Appendix F）。