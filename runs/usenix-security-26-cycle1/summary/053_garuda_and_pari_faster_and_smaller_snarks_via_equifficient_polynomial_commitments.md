## 总体概括

这篇文章的大致领域是 succinct proof / zk-SNARK，重点是降低 SNARK 的 proving time 和 proof size。它要解决两个开放问题：一是能否构造比 Groth16 和 Polymath 更小的 publicly verifiable SNARK proof；二是能否在 non-uniform computation 中同时支持 arbitrary custom gates 和 cryptographically free linear gates。

研究动机来自现有 SNARK 的两类瓶颈：Groth16 等 circuit-specific R1CS SNARK 可以让 linear gates 很便宜，但难以支持 higher-degree custom gates，且 proof 中包含较大的 witness-dependent `𝔾2` 元素；HyperPlonk、Spartan/SuperSpartan 等 PIOP + PC 路线能支持更通用的约束，但 linear checks 会让 prover 的 cryptographic cost 随 linear gates / non-zero entries 增长。

作者的核心方法是提出 `equifficient polynomial commitments (EPC)`：一种在普通 polynomial commitment 基础上额外强制“不同多项式在各自 basis 下具有相同 coefficient vector”的 commitment primitive。基于 EPC，作者提出一个新的 `PIOP + EPC` compiler：用 EPC 处理 linear constraints，用简单 PIOP 处理 non-linear rowchecks，从而得到两个 SNARK：`GARUDA` 和 `PARI`。

重要成果包括：`PARI` proof 只含 `2 𝔾1 + 2 𝔽`，在 BLS12-381 上为 160 bytes / 1280 bits，小于 Groth16 的 192 bytes 和 Polymath 的 176 bytes；其 Ethereum on-chain verification gas 在 input size 为 1 时为 180,659，比 Groth16 的 191,396 低约 6%，比 FFLONK 的 215,720 低约 17%（来源：Abstract；正文，Section 8.2；Figure 4）。`GARUDA` 支持 GR1CS 上的 custom gates 和 free linear gates，proof size / verifier time 为 `O(log n)`，prover cryptographic cost 为 linear；在 Rescue-Prime benchmark 上，custom-gate GARUDA 约比 Groth16 快 4×，比 plain R1CS GARUDA 快 2.5×；在 Aptos Keyless 和 Anon Aadhaar 上分别把 Groth16 proving time 从 11.6s 降到 4.9s、从 10.4s 降到 3.7s（来源：Figure 3；正文，Section 8.1.3）。

## 1 Introduction

论文首先介绍 SNARK 的目标：prover 用短证明说服 verifier 某个 computation 正确，同时 zk-SNARK 还要求不泄露 witness。作者强调两个核心指标是 `prover time` 和 `proof size`。

在 prover time 方面，现有 SNARK 至少需要随 circuit size 线性增长。custom gates、lookup gates 等更 expressive circuits 可以减少约束数量，但现有支持 custom gates 的 SNARK 通常仍需为 linear gates 支付 cryptographic cost；相比之下，早期 R1CS SNARK 可让 linear gates “free”。论文的目标是同时获得 custom gates 和 free linear gates。

在 proof size 方面，Groth16 在 BLS12-381 上 proof 为 192 bytes，Polymath 为 176 bytes。论文提出的问题是：NP 的 SNARK proof 是否还能更短（来源：正文，Section 1）。

### 1.1 Our contributions

作者提出两个 SNARK：

`GARUDA` 是面向 `Generalized Rank-1 Constraint Satisfiability (GR1CS)` 的 SNARK。GR1CS 扩展 R1CS 以支持 custom gates。对大小为 `n` 的 constraint system，GARUDA prover 需要 `O(n)` field operations 和 `O(n)` group operations，proof size 和 verifier time 为 `O(log n)`，交互式版本在 `Algebraic Group Model (AGM)` 下证明安全（来源：正文，Section 1.1）。

`PARI` 是面向 `Square R1CS (SR1CS)` 的 SNARK，proof size 为 `2 group elements + 2 field elements`；BLS12-381 上为 1280 bits / 160 bytes，是文中声称的文献中最小 proof size。PARI prover 需要 `O(n log n)` field operations 和 `O(n)` group operations，verifier 主要成本为 3 pairings，交互式版本也在 AGM 下证明安全（来源：正文，Section 1.1）。

方法论贡献是提出 `equifficient PC (EPC)`，用于强制一批 polynomials 在不同 bases 下具有相同 coefficient representation。作者给出安全定义，并从 Pedersen-like pairing-based PC schemes 构造 EPC；KZG 和 PST 都满足所需条件。作者还扩展出 batch commitment，使 commitment size 与 batch 中 polynomial 数量无关，这是 PARI 小 proof 的关键（来源：正文，Section 1.1）。

实现方面，作者基于 `arkworks` 实现 GARUDA 和 PARI，并比较多个 baselines。GARUDA 在 Rescue-Prime 上接近 5× 快于 Groth16、2.67× 快于 HyperPlonk；PARI 的 Solidity verifier 在 gas 上比 Groth16 低 6%、比 FFLONK 低 17%（来源：正文，Section 1.1）。

论文也明确指出 GARUDA 和 PARI 需要 `circuit-specific trusted setup`，作者认为这是换取 faster on-chain verification 等收益的合理 trade-off，并类比当前许多 blockchain 应用使用 Groth16（来源：Remark 1.1）。

## 2 Technical overview

本节解释为何已有 R1CS SNARK、universal-setup SNARK 无法同时满足小 proof、custom gates 和 free linear gates，并给出本文方法直觉。

### 2.1 Circuit-specific-setup SNARKs for R1CS

作者把 R1CS SNARK 的检查分成两类：`linear checks (linchecks)` 和 `non-linear checks (rowchecks)`。R1CS 关系中，linear combinations 由 `Az, Bz, Cz` 捕获，multiplication gate 由 `Az ◦ Bz = Cz` 捕获。因此，真正 free addition gates 的 SNARK 只应让 cryptographic work 随 matrix row 数量增长，而不是随 non-zero entries 增长。

现有 circuit-specific R1CS SNARK 用随机线性测试做 linchecks，并通过 pairing check 验证 commitment 之间的线性关系；这种方式 prover 只需 4 个 m-sized `𝔾1` MSM，verifier 只需 4 pairings（来源：正文，Section 2.1）。rowchecks 则依赖多项式 identity `ẑA(X) · ẑB(X) - ẑC(X) = 0 mod vK(X)`，并用 pairings 在 exponent 中检查。

短板是：proof size 上，Groth16 仍需一个 witness-dependent `𝔾2` 元素，导致 proof 更大且 pairing preprocessing 不便；custom gates 上，pairing 的 bilinear 性只支持 degree-2 multiplication，无法自然处理如 `Az ◦ Bz ◦ Cz = Dz` 的 higher-degree gates（来源：正文，Section 2.1）。

### 2.2 Universal-setup SNARKs for R1CS

Universal-setup SNARK 通常采用 `PIOP + PC scheme -> SNARK` 路线：PIOP prover 发送 polynomial oracle，verifier 查询 evaluation；PC scheme 用 commitment 和 opening proof 把 PIOP 编译成 SNARK。

这一路线能在 exponent 外直接检查 polynomial identities，因此可避开 circuit-specific pairing rowcheck 的限制。但现有构造中 PIOP 同时负责 linear 和 non-linear checks；linear checks 的 PIOP proving cost 会随 matrix non-zero entries 增长，并需要多个 oracles，导致 prover 为 addition gates 支付 cryptographic cost，proof size 也变大（来源：正文，Section 2.2）。

### 2.3 Our approach

本文方法是把两条路线结合：用高效 PIOP 做 non-linear custom gates，用高效 lincheck SNARK 思路做 linear gates，并用 EPC 把两者连接起来。

作者用 degree-3 generalized R1CS 作为直觉例子。linchecks 可把原先 `A,B,C` 扩展到 `A,B,C,D`；rowchecks 不再用 pairings 直接证明，而是用 PIOP 证明 `ẑA(X) · ẑB(X) · ẑC(X) - ẑD(X) = 0 mod vK(X)`。关键是两边可以复用相同 commitments：`cM` 同时是 lincheck commitment，也可视为对 polynomial `ẑM(X)` 的 KZG commitment。EPC 正是形式化这种“同一组 committed polynomials 在不同 matrix bases 下 coefficient 相同”的工具（来源：正文，Section 2.3）。

## 3 Equifficient polynomial commitments

本节定义 `equifficient polynomial commitments (EPC)`，并说明如何从 Pedersen-like PC scheme 和 linear subspace SNARK 构造 EPC。

### 3.1 Background: polynomial commitments

普通 `polynomial commitment (PC)` 包含 `Setup, Commit, Open, Verify`。`Commit` 绑定 polynomial，`Open` 证明某点 evaluation，`Verify` 验证 commitment 与 claimed evaluation 一致。用于 SNARK 时，PC 需要 completeness 和 extractability：若 adversarial committer 的 proof 被接受，则其必须“知道”底层 polynomial（来源：正文，Section 3.1）。

### 3.2 Definition of EPC schemes

EPC 是普通 PC 的扩展，额外要求 committed polynomials 满足 equifficient constraints。

#### 3.2.1 Coefficient-equality constraints

给定 polynomials `p1,...,pn` 和对应 bases `B1,...,Bn`，equifficient constraint 要求这些 polynomials 在各自 basis 下的 coefficient vectors 相等，即 `[p1]B1 = ... = [pn]Bn`。如果只给单一 basis，则视为 canonical basis 上的 trivial constraint（来源：正文，Section 3.2.1）。

#### 3.2.2 Definition

EPC 包含 `Setup, Specialize, Commit, Open, Verify`。`Setup` 生成 polynomial vector space 与 canonical basis；`Specialize` 针对一组 equifficient constraints 生成 committer / opener / verifier keys；`Commit` 在指定 constraint 下提交 polynomial batch；`Verify` 不仅验证 evaluation proof，还保证 committed polynomials 满足相应 coefficient-equality constraint。

安全性要求是 `equifficient extractability`：若 verifier 接受 commitment-proof pair，则 extractor 能输出满足 evaluation claims 和 equifficient constraints 的底层 polynomials。EPC 还可选 hiding，以便下游 SNARK 达成 zero-knowledge（来源：正文，Section 3.2.2）。

### 3.3 Construction from Pedersen-like PC schemes

作者从任意 Pedersen-like PC scheme 和 linear subspace SNARK 构造 EPC。设 bilinear group 为 `(𝔾1, 𝔾2, 𝔾T, G, H, e)`。

#### 3.3.1 Building block: Linear subspace SNARKs

linear subspace SNARK 用于证明一组 group elements `c = [c1,...,ct]` 可表示为 `M · p`，其中 `M` 是 group-element matrix，`p` 是 coefficient vector。EPC 用它证明多个 commitments 对应的 polynomials 在不同 bases 下共享同一个 coefficient vector（来源：正文，Section 3.3.1）。

#### 3.3.2 Building block: Pedersen-like PC schemes

Pedersen-like PC 的 commitment key 是 group elements `Σ = [G1,...,GD]`，对 canonical coefficients `[p1,...,pD]` 的 commitment 为 `Σ pi · Gi`。这种线性结构让 basis elements 的 commitments 可以组成 matrix，再交给 linear subspace SNARK 检查（来源：正文，Section 3.3.2）。

#### 3.3.3 Construction

`EPC.Setup` 调用底层 PC setup。`EPC.Specialize` 对每个 basis element 做 PC commitment，把每个 basis 编码成一行 group elements，形成 matrix `M`，再针对 `M` 生成 linear subspace SNARK keys。

`Commit` 时，committer 先把每个 polynomial 转为 canonical representation，分别产生 PC commitments，再用 LS SNARK 证明它们在各自 bases 下共享 coefficient vector；最终 commitment 包含这些 PC commitments 和 `πLS`。`Open` 为每个 polynomial 生成 evaluation proof；`Verify` 先验证 evaluation proofs，再验证 LS proof（来源：正文，Section 3.3.3）。

#### 3.3.4 Extractability

extractability 的论证分两层：底层 PC extractability 保证能抽取每个 accepted commitment 对应的 polynomial；LS SNARK soundness 保证这些 commitments 确实等于同一个 coefficient vector 经不同 basis-commitment matrix 的线性映射。因此，只要 basis linearly independent，就能推出各 polynomial 在相应 basis 下 coefficient 相同；否则会破坏 PC binding（来源：正文，Section 3.3.4）。

作者也指出，如果某些 `Bi` 不是完整 basis 或不是 linearly independent，则只能在 linearly independent 的位置上 enforce equifficiency；这对本文应用足够（来源：Remark 3.1）。

#### 3.3.5 Extensions and optimizations

EPC 支持 batch opening proofs：若底层 KZG 等 Pedersen-like PC 支持在同一点批量打开多个 polynomial，EPC 可直接继承该能力。

为实现 hiding，作者把 Pedersen commitment 扩展为含 masking polynomial 的 hiding commitment，并在 `Specialize` 中加入随机缩放的额外 commitment-key powers。作者指出这种 hiding 方式与前述 batch opening proofs 不兼容（来源：正文，Section 3.3.5）。

## 4 Succinct arguments from EPC schemes

本节给出用 EPC 构造 succinct arguments 的通用框架。核心思想是：EPC 负责 linear constraints，PIOP 只负责 rowcheck / non-linear constraints。

作者先定义 `GR1CS`：它允许 constraint 为 `(M1,...,Mt,L)`，其中 `L` 是任意 local predicate，要求 `z=(x,w)` 满足 `L(M1z,...,Mtz)=0`。这让框架既可特化到 `Square R1CS` 的小 proof 场景，也可特化到 custom-gate 场景（来源：Definition 4.1）。

rowcheck relation 把 verifier 对 matrix-vector products 的检查变成 polynomial oracle 检查：给定 `ẑ1,...,ẑt`，要求对 domain `D` 中所有点都有 `L(ẑ1(x),...,ẑt(x))=0`（来源：Definition 4.2）。

生成阶段中，generator 对每个 matrix `Mi` 构造由其 columns 插值得到的 polynomial basis `Mi`，并调用 EPC `Specialize` 生成针对 equifficient constraint `Λ=(M1,...,Mt)` 的 keys。这个 specialization 引入 GR1CS instance-specific randomness，因此构成 `circuit-specific proving key`（来源：正文，Section 4）。

prover 计算 `zi = Mi · z`，插值得到 `ẑi`，再用 EPC 在 constraint `Λ` 下提交这些 polynomials。之后 prover 和 verifier 模拟 rowcheck PIOP：PIOP 中的 polynomial messages 不再明文发送，而是用 EPC commitments 替代；最终 verifier 检查 EPC opening proofs 和 PIOP decision。非交互化通过 Fiat-Shamir transform 完成（来源：正文，Section 4）。

对 non-empty public inputs，作者利用 low-degree extension 的线性性，把 `ẑi` 写成 verifier 可计算的 `x̂i` 和 prover commitment 的 `ŵi` 之和，并通过 “punctured bases” 让 public input 的槽位由 verifier 填入（来源：Remark 4.3）。

## 5 Constructing GARUDA

`GARUDA` 是把 Section 4 的 blueprint 实例化到 multilinear setting。它使用 multilinear zero-check PIOP 处理 rowcheck，该 PIOP 基于 multilinear-sumcheck protocol，用于检查 `D` 中所有点都满足 `L(ẑ1(x),...,ẑt(x))=0`，从而获得线性 prover time。

EPC 方面，GARUDA 使用 `PST multilinear PC scheme` 和 Kiltz-Wee linear subspace SNARK；后者由 Campanelli et al. 在 AGM 下证明 knowledge-sound。一个对 `t` 个 `ν`-variate polynomials 的 commitment 大小为 `t+1` 个 `𝔾1` elements，其中 `t` 个是普通 commitments，1 个是 LS SNARK proof；应用 batch opening 后，opening proof 只需 `ν` 个 `𝔾1` elements（来源：正文，Section 5）。

作者给出的非正式定理是：GARUDA 是 GR1CS 的 succinct argument，具有 linear cryptographic prover costs，并且 proof size 和 verifier time 为 logarithmic（来源：Theorem 1；Figure 1）。

为实现 zero-knowledge，GARUDA 不使用 hiding Pedersen commitments 来隐藏 `ẑi`，而是通过添加 dummy random constraints 直接给 `ẑi` 加 randomness；同时 prover 提供对 zero polynomial 的 hiding commitment，并把它与其他 commitments batch-open；sumcheck messages 还使用 prior work 中的 masking techniques（来源：正文，Section 5）。

Figure 1 展开了 GARUDA SNARK 的 generator、prover、verifier：generator 采样 multilinear evaluation point `τ` 和随机系数 `α1,...,αt`，构造 consistency commitment / verification keys 与 selector polynomial commitments；prover 提交 witness 相关 MLEs、运行 PIOP 并给出 PST opening proof；verifier 复现 Fiat-Shamir challenges、检查 PIOP decision、equifficient pairing equation 和 opening proof（来源：Figure 1）。

## 6 Constructing PARI

`PARI` 是 Section 4 blueprint 在 univariate setting 和 `Square R1CS (SR1CS)` 上的实例化。SR1CS 约束形式为 `Az ◦ Az = Bz`，其 rowcheck predicate 为 `ẑA(X)^2 - ẑB(X)=0` on `D`。作者通过改造 Aurora / Marlin 中 R1CS rowcheck PIOP 得到 SR1CS 的 univariate PIOP（来源：正文，Section 6）。

PARI 的非正式定理是：它是 NP 的 SNARK，proof size 为 `2 𝔾1 + 2 𝔽`（来源：Theorem 2；Figure 2）。

Figure 2 展开了 PARI SNARK：generator 对 SR1CS index 采样 `α, β, δ1, δ2, τ`，构造 batched commitment keys 和 opening keys；prover 计算 `zA, zB`、对应 witness-only polynomials `ŵA,ŵB`，对 `ŵA,ŵB` 做 batched commitment，并对 quotient polynomial `q=(ẑA^2-ẑB)/vK` 做 commitment；proof 最终为 `(T, U, va, vb)`，其中 `T` 和 `U` 是两个 `𝔾1` elements，`va,vb` 是两个 field elements（来源：Figure 2）。

### 6.1 An EPC scheme for univariate polynomials

PARI 的 univariate EPC 使用 Pedersen-like `KZG PC scheme` 作为 PC，使用 Kiltz-Wee linear subspace SNARK 作为 LS SNARK。KZG commitment 和 opening proof 各为 1 个 `𝔾1` element，LS SNARK proof 也是 1 个 `𝔾1` element；对 `t` 个 polynomials enforce equifficient constraint 时 verifier 需要 `t+1` pairing checks（来源：正文，Section 6.1）。

为了达到 PARI 的 `2 𝔾1 + 2 𝔽` proof，作者提出 batch commitment：当 LS matrix `M` full rank 时，Kiltz-Wee SNARK 中的 row vector `m'` 可作为 batch commitment key，`πLS` 本身就是对 shared coefficient vector `p` 的 commitment，因此不用分别提交每个 polynomial。opening 也通过把多个 KZG opening witness polynomials 线性合并为一个 commitment 完成，并用随机 domain separator `δ` 区分 commitment keys（来源：正文，Section 6.1）。

## 7 Implementation

作者用 Rust 实现了 GARUDA 和 PARI，总计约 5000 lines of code，基于 `arkworks`，并复用 HyperPlonk implementation 的部分组件（来源：正文，Section 7）。

实现贡献包括：扩展 `ark-relations` 中 R1CS programming interface，使其支持 GR1CS constraints，新增约 1500 lines of code，并能利用 arkworks 现有 R1CS constraint gadgets；GARUDA 基于 `ark-poly` multilinear polynomials，支持 multiple polynomial predicates，但尚计划未来支持更 general custom gates；PARI 基于 `ark-poly` univariate polynomials，并提供 R1CS 到 SR1CS 的 adapter；此外还提供 PARI Solidity verifier code generator。作者还用相同优化在 Rust / arkworks 中实现了 Polymath baseline（来源：正文，Section 7）。

## 8 Evaluation

实验在一台 MacBook Pro 上完成，配置为 18 GB RAM、12-core Apple M3 Pro。为保证一致性，所有 benchmark 都是 single-threaded（来源：正文，Section 8）。

### 8.1 GARUDA

GARUDA 评估覆盖 prover cost、verifier cost 和 proof size，并分别在 R1CS 与 GR1CS 上运行，即包括有无 custom gates 的情况。

Baselines 包括：`Groth16`，支持 free addition gates 但不支持 custom gates；`HyperPlonk`，支持 custom gates 但不支持 free addition gates；`Spartan`，支持 R1CS；`SuperSpartan`，支持 CCS。除 Spartan / SuperSpartan 使用 Curve25519 外，其他 SNARK 使用 BLS12-381。由于作者称没有易用的 SuperSpartan implementation，其 prover cost 通过在等 non-zero entries 和 constraints 的 R1CS instance 上运行 Spartan 近似，这一近似对 SuperSpartan 有利（来源：正文，Section 8.1）。

#### 8.1.1 Prover time

第一个 synthetic benchmark 随机采样 R1CS instances：固定每个 constraint 中最大变量数 `m`，随机采样两个 m-sized linear combinations，并施加 multiplication constraint。比较对象是 Spartan 和 Groth16；HyperPlonk 因不支持 R1CS 被排除。结果显示 GARUDA 最快：它优于 Spartan 是因为 addition gates free，优于 Groth16 是因为避免了 `G2 MSMs` 和 `FFTs`（来源：Figure 3）。

第二个实验固定 constraints 数量为 `2^16`，把每个 constraint 中变量数从 2 增加到 32，用来增加 addition gates 数量。结果是 Groth16 和 GARUDA prover time 基本不随 addition gates 增加而变化，而 Spartan 线性增长；当每个 constraint 有 32 个变量时，差距接近 100×（来源：Figure 3；正文，Section 8.1.1）。

第三个实验评估 custom gates，benchmark 为多轮 `Rescue-Prime` hash。BLS12-381 scalar field 上 Rescue-Prime forward S-box exponent `α=5`；GARUDA 的 GR1CS arithmetization 使用标准 R1CS predicate 和 degree-5 polynomial predicate 来检查 forward / inverse S-box exponentiation。结果显示 custom-gate GARUDA-GR1CS 始终约 4× 快于 Groth16，且约 2.5× 快于 plain R1CS GARUDA；SuperSpartan 在该 uniform computation 上成本等于或低于 GARUDA，因为它也支持 custom gates，并且该场景下 addition gates free（来源：Figure 3；正文，Section 8.1.1）。

#### 8.1.2 Verifier time and proof size

在 Section 8.1.1 的所有实验中，GARUDA verifier 大约需要 3 ms 验证 proof；Groth16 约 2 ms，HyperPlonk 约 10 ms，Spartan / SuperSpartan 为 10-1000 ms（来源：正文，Section 8.1.2）。

GARUDA proof size 为 5 kB 到 8 kB，大于 Groth16 的 192 bytes，但小于 HyperPlonk 的 13 kB 到 19 kB，也小于 Spartan / SuperSpartan 的 20 kB 到 50 kB（来源：正文，Section 8.1.2）。

#### 8.1.3 Application benchmarks

作者在两个真实 blockchain applications 上评估 GARUDA：`Aptos Keyless` 和 `Anon Aadhaar`。这些应用代表 zkSNARK prover 在 lightweight client devices 上运行的场景，当前 deployment 都依赖 Groth16。

结果显示，GARUDA 在两个 circuits 上都快于 Groth16：Aptos Keyless 从 Groth16 的 11.6s 降到 4.9s，prover latency 降低 57.8%；Anon Aadhaar 从 10.4s 降到 3.7s，降低 64.4%。Spartan 明显更慢：Aptos Keyless 为 162s，Anon Aadhaar 为 156s（来源：正文表格，Section 8.1.3）。

### 8.2 PARI

PARI 的效率评估比较 `Polymath` 和 `Groth16`；gas cost 还比较 `FFLONK smart contract`。PARI 和 Polymath 使用 SR1CS，Groth16 使用 R1CS；R1CS 转 SR1CS 会让 constraints 数量最多增加一个常数因子 2（来源：正文，Section 8.2）。

Proof size 方面，PARI proof 为 `2 𝔾1 + 2 field elements`；在 128-bit-secure curves 上总是小于 Groth16 的 `2 𝔾1 + 1 𝔾2` 和 Polymath 的 `3 𝔾1 + 1 field element`（来源：正文，Section 8.2）。在 BLS12-381 上，PARI 为 1280 bits，Polymath 为 1408 bits，Groth16 为 1536 bits（来源：正文，Section 9.1）。

Proving scalability 方面，在相同 R1CS constraints 数量下，PARI proving latency 约为 non-zk Groth16 的 2×，Polymath 约为 Groth16 的 4×（来源：Figure 4；正文，Section 8.2）。

Verifier time 方面，当 input size 为 1 时，Groth16 最快约 0.8 ms，PARI 约 0.9 ms，Polymath 约 1.1 ms；随着 input size 增大，PARI 和 Polymath verification time 近似保持常数，而 Groth16 显著增长，因为 Groth16 verifier 需要 public input size 线性的 MSM，PARI / Polymath 只需更便宜的 field operations（来源：Figure 4；正文，Section 8.2）。

Gas cost 方面，当 input size 为 1 时，PARI 为 180,659 gas，约比 Groth16 的 191,396 低 6%，比 FFLONK 的 215,720 低 17%，但比 Polymath 的 177,597 高约 1.6%。随着 input size 增加，PARI、FFLONK、Polymath 每个 public input 约增加 900 gas，而 Groth16 每个 public input 约增加 7,160 gas（来源：Figure 4；正文，Section 8.2）。

## 9 Related work

本节把本文与 LegoSNARK、小 proof SNARK、custom gate SNARK 相关工作比较。

作者指出，本文和 LegoSNARK 都使用 linear-subspace SNARK，但目的不同：当只证明两个 committed polynomials equifficient 时，两者类似；当 commitment 数量增加时，LegoSNARK 证明一个 committed message 是其他 committed messages 的 concatenation，而本文证明所有 committed messages 相等。这也影响 hiding 的处理方式（来源：正文，Section 9）。

### 9.1 SNARKs with small proof size

Groth16 之前是最小 proof size 的主流 SNARK，包含三个 group elements。PARI 改进为两个 group elements 加两个 scalar field elements，在 BLS12-381 上严格小于 Groth16，但由于使用 Fiat-Shamir transformation，失去了 rerandomizability（来源：正文，Section 9.1）。

Polymath proof 为 `3 𝔾1 + 1 𝔽`，BLS12-381 上为 1408 bits，小于 Groth16 的 1536 bits，但大于 PARI 的 1280 bits。Polymath 隐式使用与 PARI 类似的检查，但没有将其形式化为 EPC primitive，也不支持 commitment batching；Polymath 支持 zero-knowledge，并在 `AGM with oblivious sampling (AGMOS)` 下证明安全，而 PARI 当前在 AGM 下证明安全，作者把 zero-knowledge 和 AGMOS 安全留作未来工作（来源：正文，Section 9.1）。

作者还讨论了 designated-verifier SNARK、Type-I pairing 下的 two-group-element SNARK、以及 lattice-based succinct designated-verifier proofs。本文重点是 Type-III pairings 下 publicly verifiable setting，以前没有已知 two-group-element SNARK（来源：正文，Section 9.1）。

### 9.2 SNARKs supporting custom gates

TurboPlonk 引入 high-degree polynomial gates，Plookup 引入 lookup gates；二者需要 quasilinear prover time。Setty、Thaler、Wahby 提出 `Customizable Constraint Systems (CCS)` 并扩展 Spartan 得到 SuperSpartan，实现 linear prover time。HyperPlonk 支持 custom gates 并有 linear-time prover。

作者认为 GR1CS subsumes CCS 和支持 lookup gates 的 CCS+，并且更容易使用。与上述支持 custom gates 的工作不同，GARUDA 在 non-uniform computations 中避免为 linear gates 支付 cryptographic proving costs（来源：正文，Section 9.2）。

## Ethical Considerations

作者认为本文是 cryptographic constructions 和 systems-oriented contribution，不涉及 human subjects、personal / sensitive data，也不在 live deployed systems 上实验。评估只使用 synthetic benchmarks 和公开描述的 circuits，不引入超出标准 cryptographic assumptions 的新 attack surfaces。

作者承认 SNARK 技术具有 dual-use：更高效、更小的 SNARK 可能被用于 blockchain financial systems 或可能被滥用的 privacy-enhancing technologies。但作者认为本文不面向具体应用域，且只是研究中常见的 incremental efficiency gains。作者选择公开技术细节，是为了让研究社区审查、验证和负责任地复用，并明确 circuit-specific trusted setup 等 trade-offs（来源：Ethical Considerations）。

## Open Science

作者声明所有 artifacts 公开在 `https://zenodo.org/records/17970155`。仓库是 Rust workspace，包含 GARUDA 和 PARI implementations、benchmark harnesses，以及比较 baselines，包括第三方 SNARK crates 和作者在缺少 crates 时的 re-implementations。benchmarks 覆盖 prover time、verifier time 和 proof size，并提供不同 parameter sizes 的运行脚本与构建说明（来源：Open Science）。

## A Handling multiple predicates

附录 A 说明如何支持多个 predicates `L1,...,Lt`。方法是把不同 predicates 的 matrices “stack” 成一组 matrices `M1*,...,Mt*`，prover oracles 是这些 matrix-vector products 的 multilinear interpolations。为了只激活某个 predicate 对应的 rows，PIOP 使用 selector polynomials `Sj`，检查 `Sj · ẑ1,...,Sj · ẑt` 是否在 domain 上满足 `Lj`。

如果只有单个 local predicate，例如 R1CS，则不需要 stacking 和 selectors，因此 proof size 更小，prover time 也略有改善（来源：Appendix A）。

## B Preliminaries

附录 B 给出符号、代数背景、cryptographic assumptions、indexed relations、PC schemes 和 succinct arguments 的形式化定义。

### B.1 Algebraic background

作者定义 punctured basis：只包含完整 basis 的某个子集，polynomial 只有在非选中 basis elements 上 coefficient 为 0 时才 expressible in the punctured basis。该概念用于处理 public inputs 的“空槽位”和非 full-rank basis 情况。

附录还定义 univariate polynomial encodings、vanishing polynomial `vK(X)=X^|K|-1`，以及 multilinear extension (MLE) 和 boolean hypercube `Bν`（来源：Appendix B.1）。

### B.2 Cryptographic assumptions

本文使用 bilinear group sampler，并在部分构造中依赖 `Strong Diffie-Hellman (SDH)` assumption 和 `Algebraic Group Model (AGM)`。AGM 中，algebraic algorithm 输出 group element 时还需给出其相对于已知 group elements 的 scalar representation（来源：Appendix B.2）。

### B.3 Indexed relations

附录形式化 `local predicate` 和 `GR1CS`。GR1CS index 包括 field、public input 数量、变量总数、constraint sets 数量、predicate arity 和 custom constraints。R1CS 是 `t=3` 且 `L(a,b,c)=ab-c` 的特例；SR1CS 是 `t=2` 且 `L(a,b)=a^2-b` 的特例。Groth and Maller 已证明 R1CS 可规约到 SR1CS，因此 SR1CS 是 NP-complete（来源：Appendix B.3）。

### B.4 Polynomial commitment schemes

附录给出 PC scheme 的 completeness、extractability 和 hiding 形式化定义。extractability 使用多轮 interaction、public-coin challenger、query sampler 和 adversary 来定义，保证所有被 accepted opening claims 都能抽取到底层 polynomial（来源：Appendix B.4）。

### B.5 Succinct arguments of knowledge

作者定义 indexed NP relation 上的 argument of knowledge：包含 generator、prover、verifier，并要求 completeness、knowledge-soundness，以及可选的 perfect zero knowledge（来源：Appendix B.5）。

### B.6 Linear subspace SNARKs

linear subspace SNARK 的 relation 是证明 `y = M · x`，其中 `M` 是 `𝔾1` group-element matrix，`y` 是 group elements，`x` 是 scalars。Kiltz-Wee 提供该 relation 的 zkSNARK，Campanelli et al. 在 AGM 中证明其 knowledge-sound（来源：Appendix B.6）。

## C Equifficient polynomial commitments

附录 C 给出 Section 3.3.3 中 EPC construction 的 extractability 证明。核心证明策略是把 EPC adversary 转化为底层 PC 和 linear subspace SNARK 的 extractor / soundness 挑战：若 EPC.Verify 接受但抽取出的 polynomials 不满足 evaluation、coefficient equality 或 extractor 输出失败，则会分别违反底层 PC extractability、LS SNARK soundness 或相关绑定性质（来源：Theorem C.1）。