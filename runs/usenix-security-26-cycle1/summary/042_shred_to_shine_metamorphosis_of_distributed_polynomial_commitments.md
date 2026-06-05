## 总体概括

这篇文章的大致领域是 `SNARKs` 中的 `polynomial commitment schemes (PCSs)`，重点是 `multilinear polynomial commitment schemes (MLPCSs)` 及其分布式版本。它要解决的问题是：现有 code-based MLPCS 往往在 prover time、proof size、verifier time 之间存在尖锐取舍，而现有 distributed code-based PCS `DeVirgo` 不能切分单个 polynomial、缺少 accountability，并且通信量较大。

研究动机是让基于线性码和 `FRI` 的 PCS 同时具有低 prover cost、较小 proof、快速 verification，并能服务于 general-circuit distributed SNARK。作者的核心方法是提出 `shred-to-shine`：把一个 size-`N=mℓ` multilinear polynomial 分割成 `ℓ` 个 size-`m` sub-polynomials，分别处理后用 batch opening 和 tensor-product 关系重新组合 evaluation claim。

重要成果包括：`PIPFRI` 相比 `DeepFold` prover 快约 `10×`，相比 `Orion` prover 快 `3.5×` 且 proof size 与 verifier time 低 `15×`；`DEPIPFRI` 相比 `DeVirgo` prover time 改善 `25×`、inter-prover communication 改善 `7×`；`PIPKZG` 相比 multilinear `KZG` 变体有 `16×` 更短的 `SRS` 和 `10×` 更快 opening time（来源：Abstract）。微基准中，`PIPFRI` 将 size-`2^20` polynomial 上的 FFT 时间从 `620 ms` 降到 `315 ms`，Merkle tree 构建从 `2258 ms` 降到 `468 ms`，额外 `RLC` 为 `52 ms`（来源：Table 2）。

## 1. Introduction

论文首先说明 `PCSs` 用于让 prover 对 polynomial `f` 的 evaluation claim `f(x)=y` 给出 succinct proof，是现代 `PIOP + PCS` 型 `SNARKs` 的核心组件。对 multilinear polynomials，`MLPCSs` 与 linear-prover-time multilinear `PIOPs` 自然匹配；应用包括 verifiable machine learning、blockchain scalability、multi-client ORAM、multi-writer searchable encryption 等。

作者指出已有 code-based MLPCS 不能同时达到低常数的 linear prover time、polylog proof size 和 polylog verifier time。`RS`-based 方案如 `Virgo`、`PolyFRIM`、`DeepFold` 可得到 polylog proof/verifier，但 FFT 带来 quasi-linear committing cost；linear-time-encodable-code 方案如 `Brakedown`、`Orion` 虽有线性 prover，但 proof 或 verifier 代价较大（来源：Table 1）。分布式方面，`DeVirgo` 虽有 full linear speedup，但继承 `Virgo` 的 quasi-linear opening、只能处理多个 independent polynomials、缺少 accountability，且 amortized communication 可达数百 MB（来源：正文，Section 1）。

### 1.1 Our Contribution

作者提出 `PIP`，一个从已有 `MLPCS` 升级出新 `MLPCS` 的通用框架。它把一个 size-`N=mℓ` polynomial 拆成 `ℓ` 个 size-`m` 子多项式，通过 batch PCS 在共同 evaluation point 上证明这些子 claim，再用公开线性组合恢复原 claim。

`PIPFRI` 是把 `PIP` 实例化到 `PolyFRIM/FRI` 上的 code-based MLPCS。其 committing complexity 为 `O(N log m) F + O(m) H + O(m) Hℓ`，opening 为 `O(N) Frlc + O(m) F/H`，proof size 与 verifier complexity 为 `O(λ log m + λℓ)` field terms 加 `O(λ log^2 m)` hash terms（来源：Table 1）。相对 `PolyFRIM`，`PIPFRI` 通过减少 FFT 与 Merkle-tree overhead 获得实测加速；并补充 zero-knowledge 版本（来源：Table 1，Table 2）。

`DEPIPFRI` 是分布式版本，支持把单个 polynomial 或多个 independent polynomials 分布到 `ℓ` 个 provers，具备 transparent setup、accountability，并支持 arbitrary circuits。其 per-sub-prover commit 为 `O(m log m)`，open 为 `O(m/ℓ)`，open communication 为 `O(m/ℓ)`，proof size/verifier complexity 为 `O(λℓ + λ log^2 m)`（来源：Table 3）。

`PIPKZG` 是 group-based 实例化。相比 `mKZG` 的 `O(N)G` SRS，`PIPKZG` 将 SRS 降到 `O(m)G`，但 proof size 增加到包含 `O(ℓ)G` 与 `O(log m)G` 项（来源：Table 4）。

### 1.2 Technical Overview

`PIP` 的技术核心是 tensor-product reduction。把 size-`N=mℓ` polynomial 的系数排列为矩阵 `U ∈ F^{ℓ×m}`，把 evaluation point 分成两段得到向量 `v` 和 `w`，则原 evaluation 满足 `y = w U v^T = <(f_1(v),...,f_ℓ(v)), w>`。因此 prover 只需证明所有 sub-polynomials 在同一个 `v` 上的 evaluation，再由 verifier 检查线性组合是否等于 `y`（来源：正文，Section 3）。

对 `PIPFRI`，主要挑战是直接对 `ℓ` 个 sub-polynomials 分别建 Merkle trees 会引入 `O(ℓ)` 树开销，且发送所有 sub-evaluations 会破坏 zero knowledge。作者用 packed Merkle leaf 将同一位置的多个 codeword entries 合并到一个 leaf，使 first-round Merkle opening 从 `ℓ` 棵树降为一棵树；zero knowledge 则通过 masking polynomial 与 virtual target polynomial 避免泄露 sub-evaluations（来源：正文，Section 4.1-4.2）。

对 `DEPIPFRI`，作者用 shred-to-shine 避免难以分布式化的 size-`mℓ` FFT：每个 sub-prover 只做 size-`m` local FFT。分布式 opening 中，作者利用 FRI folding locality，让每个 prover 每轮只计算和接收 `O(|L_i|/ℓ)` 量级的数据，而不是 DeVirgo 式的 `O(|L_i|)`（来源：Figure 2，Theorem 5.1）。

### 1.3 Related Work

相关工作分为 direct-LDT code-based PCSs、FRI-based PCSs、distributed PCSs 和 concurrent works。`Brakedown` 使用 generalized Spielman code 与 direct LDT，linear-time prover 但 proof/verifier 可达平方根级；`Orion` 用递归压缩 proof size，但仍有 MB 级 proof 与较大 verifier cost。`Virgo`、`HyperPlonk`、`PolyFRIM`、`BaseFold`、`DeepFold` 等 FRI-based 方案逐步降低 opening cost，其中 `PolyFRIM` 和 `DeepFold` 达到 linear opening，但仍有较高 FFT/Merkle 常数（来源：正文，Section 1.3）。

分布式 PCS 中，`DemKZG`、`DeDory` 可支持单 polynomial 与多 polynomial 工作负载，但是 group-based；`DeVirgo` 是此前唯一 code-based distributed MLPCS，但只支持多个 independent polynomials，限制在 data-parallel circuits。并发工作 `FRIttata` 和 `HyperFond` 也面向 distributed code-based PCS/SNARK，但作者称它们未达到 full linear speedup，且 proof size 或 verifier time 随 prover 数增加（来源：正文，Section 1.3；Appendix A）。

## 2. Preliminaries

这一节定义论文使用的 multilinear polynomial、twisted univariate polynomial、tensor product、Reed-Solomon code、Merkle tree、argument of knowledge、PCS、distributed PCS、zero knowledge 与 FRI。

关键背景是 `FRI`：prover 对 RS codeword 进行逐轮 folding，并用 Merkle commitments 支持 verifier 的随机查询。`Batch FRI` 允许对同一 domain 上的多个 codewords 做随机线性组合后执行一次 low-degree test。`PolyFRIM` 的 rolling batch FRI 进一步利用 multilinear folding 与 FRI folding 的结构相似性，把多个 folded polynomials 的 LDT 递归合并，从 quasi-linear opening 降到 linear opening（来源：正文，Section 2）。

## 3. PIP: Shred-to-Shine MLPCS from MLPCS

`PIP` 把一个 size-`N=mℓ` multilinear evaluation claim 规约为 `ℓ` 个 size-`m` sub-polynomial claims。Protocol 2 中，`Com` 把原 polynomial 的系数分成 `ℓ` 个连续块并分别 commitment；`Eval` 中 prover 发送或证明每个 sub-polynomial 在共同点 `v` 的 evaluation，verifier 用向量 `w` 检查线性组合是否等于原始 `y`。

Theorem 3.1 给出复杂度收益：如果 base commit 是 `O(N log N)`，则 `PIP` commit 变为 `O(N log m)`；如果 base opening 是 `O(N log N)`，取 `m=O(N/log N)`、`ℓ=O(log N)` 可得到 `O(N)` opening；如果 base proof/verifier 为 polylog，则适当选 `m,ℓ` 后 proof size 和 verifier time 保持同阶；若 base PCS 需要 size-`O(N)` SRS，则 `PIP` 只需 size-`O(m)` SRS（来源：Theorem 3.1）。

### 3.1 Comparisons with Other PCSs

与 `Hyrax` 相比，`PIP` 不依赖 commitment homomorphism，因此可用于 code-based PCS；若用 IPA-based PCS 实例化，`Hyrax` 可看作 `PIP` 的特例。与 `Brakedown` 相比，`PIP` 不用 row encoding 加 direct LDT，而是用 tensor-product reduction 加 batch opening，因此 FRI-based 实例可继承 polylog proof/verifier。与 `Orion` 相比，`PIP` 避免用递归 SNARK 证明 `Brakedown` verifier circuit，从而避免 double-dimension codewords 和大 Merkle openings（来源：正文，Section 3.1）。

### 3.2 PIPKZG: Instantiation of PIP with mKZG

`PIPKZG` 将 `PIP` 实例化到 multilinear `KZG` 变体。其主要收益是把一部分昂贵的 group exponentiations 和 pairings 转换成 group elements 的线性组合；代价是 proof size 增大。表中显示 `mKZG` 的 SRS 为 `O(N)G`，而 `PIPKZG` 为 `O(m)G`；`PIPKZG` 的 opening 包含 `O(N) Grlc` 与 `O(m)G`，verifier/proof 依赖 `O(ℓ)` 与 `O(log m)` 项（来源：Table 4）。

## 4. PIPFRI: Instantiation of PIP with Batch and Zero-Knowledge PolyFRIM

这一节构造 `PIPFRI`。作者先扩展 `PolyFRIM` 得到 batch 和 zero-knowledge 版本，再将其作为 `PIP` 的 base PCS。核心目标是在保留 `FRI`/`RS` polylog proof 和快速 verification 的同时，降低 FFT 与 Merkle tree 的实际成本。

### 4.1 Batch and Zero-Knowledge PolyFRIM

Batch `PolyFRIM` 对多个 multilinear polynomials 使用同一 folding parameter，通过 RS linearity 把多个 opening 合并成一次随机线性组合。如果直接 batch，会因 first round 对 `ℓ` 个 size-`O(N)` codewords 分别打开 Merkle trees，产生 `O(ℓ log N)` 开销。作者的优化是把同一 position 的 `ℓ` 个 entries 打包到同一个 Merkle leaf，使 first-round opening 从多棵树变为单棵树，proof/verifier 中该项降为 `O(λ log N + ℓ + log^2 N)`（来源：正文，Section 4.1）。

zero-knowledge 方面，作者先用 DeepFold 风格 padding 给 polynomial 加随机系数，再加入独立随机 masking polynomial `s`，并对 `f + αs` 执行证明。这样 first-round queries 由 padding 随机化，后续 folded-polynomial queries 由 masking polynomial 随机化（来源：正文，Section 4.1）。

### 4.2 Construction of ZK-PIPFRI

朴素 `PIP` 会发送 sub-evaluation vector `u=(f_1(x'),...,f_ℓ(x'))`，这些是原 polynomial coefficients 的线性函数，会泄露信息。`zk-PIPFRI` 改为构造 virtual target polynomial `f' = Σ_j w_j f_j`，只证明单个目标 evaluation `f'(x',0)=f(x)`，不暴露每个 sub-evaluation。

Theorem 4.1 说明 Protocol 3 是 zk-PCS：commit complexity 为 `O(N log m)F + O(m)Hℓ + O(m)H`；open complexity 为 `O(N) Frlc + O(m)F + O(m)H`；verifier complexity 与 proof size 为 `O(λ log m + λℓ + λ log^2 m)`（来源：Theorem 4.1）。

## 5. DEPIPFRI: Distributed Version of PIPFRI

`DEPIPFRI` 把 `PIPFRI` 的 shred-to-shine 思路用于 distributed PCS。它支持将一个 size-`N` polynomial 切成 `ℓ` 个 size-`m` sub-polynomials 并分给 `ℓ` 个 sub-provers，因此能服务于 general-circuit distributed SNARK，而不是只能处理 data-parallel circuits。

### 5.1 Improved Distributed FRI

作者形式化并改进 DeVirgo 风格 distributed FRI。baseline 做法中，每个 sub-prover 每轮需要计算完整 local folded codeword 并交换 segments，导致每轮 `O(|L_i|)` 级工作/通信。新方法利用 FRI folding locality：目标 segment 的每个 entry 只依赖上一轮两个 predecessor entries，因此每个 sub-prover 只需接收至多 `2|L_i|/ℓ` 个 field elements，并计算 `2|L_i|/ℓ` 个 entries（来源：Figure 2）。

Theorem 5.1 给出 distributed FRI 的复杂度：commit 阶段 sub-prover complexity `O(m log m)`，opening 阶段 `O(m/ℓ)`；amortized communication 在 commit/open 分别为 `O(m)` 和 `O(m/ℓ)`；master prover complexity `O(ℓ log m)`；proof size 与 verifier complexity 为 `O(λ log m + λℓ + λ log^2 m)`（来源：Theorem 5.1）。

### 5.2 Construction of DEPIPFRI

Protocol 5 中，每个 sub-prover 持有一个 sub-polynomial，先通过 distributed FRI 的 commit 步骤生成 commitment。Opening 时，provers 运行 distributed folding 生成 `f_1,...,f_σ` 及其 commitments；之后对输入 polynomials 和 folded polynomials 执行 generalized distributed rolling batch FRI。Theorem 5.2 说明 `DEPIPFRI` 是 distributed MLPCS，复杂度与 Theorem 5.1 相同；在 honest sub-prover 假设下，verifier 看到的 transcript 等价于 `PIPFRI`（来源：Protocol 5，Theorem 5.2）。

### 5.3 Achieving Accountability

accountability 的难点是，code-based distributed proof 中每个 sub-proof 可能由多个 provers 共同生成，发现 algebraic inconsistency 后不一定能直接定位恶意 prover。作者把恶意分成两类：`M-I` 是向不同 recipient 发送不一致 entries，`M-II` 是计算错误。Figure 3 展示三种典型 malice patterns（来源：Figure 3）。

解决 `M-I` 时，所有 inter-prover messages 都经由 master prover `P0` 转发，并与 Merkle openings 绑定，防止 equivocation。解决 `M-II` 时，每个 sub-prover 额外提交自己 sub-polynomial 的 `PolyFRIM` sub-proof；`P0` 用这些 sub-proofs 构造 honest reference proof，与 assembled `DEPIPFRI` proof 比较，从而定位错误贡献者。代价是每个 sub-prover 额外做一个 size-`m` `PolyFRIM` sub-proof，`P0` 的成本从 `O(ℓ log m)` 增到 `O(ℓ log^2 m)`，通信仅增加常数因子（来源：正文，Section 5.3）。

## 6. Implementation and Evaluation

作者用 Rust 和 arkworks 实现 `PIPFRI` 与 `DEPIPFRI`。非分布式实验在 AMD Ryzen 3900X、12 cores、32 GB RAM 上运行；分布式实验在 Intel Xeon Platinum 8255C、24 cores 上运行，2-16 个 sub-provers 各绑定一个 core。所有结果报告 10 次运行平均值，单个 prover 内部不并行（来源：正文，Section 6）。

### 6.1 Evaluation of PCSs

PCS 实验比较 `Virgo`、`Orion`、`PolyFRIM`、`DeepFold`、`mKZG`、`Hyrax` 等。参数使用 Goldilocks field `p=2^64-2^32+1`，security level `λ=100` bits；多数 FRI-based schemes 使用 RS code rate `ρ=1/8`，另实现 `PIPFRI-1/2` 探索 proof-size/prover-time 取舍；sub-polynomial 数 `ℓ` 取接近 `log_2(4N)` 的 power of two，通常为 64 或 128（来源：正文，Section 6.1）。

非 zk 实验中，在 `µ=27` 时，`PIPFRI-1/8` prover time 为 `115 s`，verifier time 为 `2.8 ms`，proof size 为 `358 KB`（来源：正文，Section 6.1；Figure 4）。相对 `DeepFold`，`PIPFRI-1/8` commit 快 `5×`、open 快 `40×`，整体 prover 快 `14×`，proof size/verifier time 介于 `5%` 更好到 `7%` 更差之间；相对 `Orion`，`PIPFRI-1/8` prover 慢 `5%` 但 proof size 和 verifier time 小 `30×`，`PIPFRI-1/2` prover 快 `3.5×` 且 proof size/verifier time 小 `15×`（来源：正文，Section 6.1；Figure 4）。

内存方面，`PIPFRI-1/8` 与 `Orion` 接近，比 `mKZG` 少 `4×`，比 `Virgo`、`PolyFRIM`、`DeepFold` 少超过 `10×`；`PIPFRI-1/2` 比 `PIPFRI-1/8` 少 `3×`，比 `Hyrax` 少约 `30%`。在 32 GB RAM 下，`PIPFRI-1/2` 是 Figure 4 中唯一支持 `µ=29` 的 PCS（来源：Figure 4；正文，Section 6.1）。

zk 实验中，`zk-PIPFRI` 在 size `2^18` 时 prover `0.4 s`、verifier `1.3 ms`、proof `132 KB`；在 size `2^20` 时 prover `1.8 s`、verifier `1.6 ms`、proof `175 KB`（来源：Table 5）。作者总结 `zk-PIPFRI` 比 `zk-FRI-PCS` 和 `zk-Virgo` prover 快 `10-50×`，verification 快 `1.3-1.8×`，proof 小 `1.5-1.8×`；相对 `zk-DeepFold` prover 快约 `10×`，proof size 和 verifier cost 接近（来源：Table 5；正文，Section 6.1）。

### 6.2 Evaluation of SNARKs

SNARK 实验把 PCSs 与 `Spartan`、`HyperPlonk` 两类 linear-prover `PIOPs` 组合，测试 R1CS 与 Plonkish 场景。对 `HyperPlonk`，`PIPFRI` 在 `2^23` constraints 上 prover time 为 `100 s`，比 `DeepFold` 快 `2×`，proof size 与 verifier time 仅差 `3%`；对 `Orion`，prover 慢 `2%`，但 proof size 和 verifier time 好 `10-20×`（来源：Figure 5；正文，Section 6.2）。

对 `Spartan`，`PIPFRI` 在 `2^23` constraints 上 prover time 为 `10 s`，比 `DeepFold` 快 `10×`，proof size/verifier time 接近；相对 `Orion`，proof size 小 `20×`，prover time 类似且 verification 略快（来源：Figure 5；正文，Section 6.2）。

分布式实验中，`DEPIPFRI` 在 size `2^22`、8 provers 时达到 `0.66 s`，proof size 与 verifier time 接近单机 `PIPFRI`（来源：Figure 6）。在 size `2^22`、16 provers 的 Table 6 中，`DEPIPFRI` 的 PCS prover 为 `0.39 s`、verifier `2.1 ms`、proof `198 KB`、per communication `15000 KB`；`DeVirgo` 为 `7.7 s`、`2.2 ms`、`213 KB`、`110000 KB`，因此通信约降 `7×`，prover time 约快 `20×`（来源：Table 6）。accountable `DEPIPFRI` 为 `2.05 s`、`2.1 ms`、`198 KB`、`18775 KB`，prover 比 non-accountable 增加但仍快于 `DeVirgo`（来源：Table 6）。

结合 `HyperPianist`，`DEPIPFRI + HyperPianist` 在 16 provers 下 prover `4.3 s`、verifier `2.5 ms`、proof `206 KB`、per communication `46000 KB`；`DemKZG + HyperPianist` 为 prover `35.7 s`、verifier `17.4 ms`、proof `10.7 KB`、per communication `16 KB`。因此 `DEPIPFRI` 版本 prover 快约 `8×`、verifier 快约 `7×`，但 proof 和通信更大（来源：Table 6）。

### 6.3 Applications to Machine Learning

作者用 `Kaizen` 的 LeNet 场景评估替换 PCS 的收益。`Kaizen` 原使用 `Virgo`，PCS commitment reportedly 超过 prover time 的 50%。将 PCS 替换为 `PIPFRI` 后，batch size `N=2` 时 PCS time 从 `15.6 s` 降到 `3.4 s`，total time 从 `33.4 s` 降到 `21.2 s`；batch size `N=4` 时 PCS time 从 `27.8 s` 降到 `5.7 s`，total time 从 `51.3 s` 降到 `29.2 s`（来源：Table 7）。作者概括为 prover time 降低 `36%-42%`（来源：正文，Section 6.3）。

## 7. Conclusion and Future Work

论文总结说，`PIP` 是一个提升 prover efficiency 的 MLPCS upgrade framework：把大 multilinear polynomial shred 成 sub-polynomials，分别做 batch-MLPCS commitments，再组合 evaluations 回答原 query。作者给出 group-based `PIPKZG`、code-based `PIPFRI`，以及支持 general circuits 和 accountability 的 distributed `DEPIPFRI`。实验显示它们在相关 regime 下改善 prover-side performance，同时保持有竞争力的 proof size 和 verifier time，并能改善端到端 SNARK 性能（来源：正文，Section 7）。

未来工作包括把 `PIP` 扩展到更多 PCS families 和 sub-protocols，并结合其他 low-degree tests 进一步降低 proof size 与 verifier time，而不牺牲 prover efficiency（来源：正文，Section 7）。

## Ethical Considerations

作者声明该工作不涉及 human subjects、physical experiments 或 real-world private data。潜在受益方包括 cryptography research community、blockchain/privacy technology companies，以及依赖 SNARK-based systems 的终端用户。潜在风险包括隐私系统被非法用途滥用，以及未成熟或配置错误的 cryptographic implementation 导致资金损失、隐私泄露或服务中断。作者建议部署方进行安全审计、遵守法律法规，并使用文中记录的安全假设和参数建议（来源：Ethical Considerations）。

## Open Science

作者声明 code 和 data 可通过 `10.5281/zenodo.17867141` 获取（来源：Open Science）。