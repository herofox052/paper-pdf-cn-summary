## 总体概括

这篇文章的大致领域是 Homomorphic Encryption (HE) 编译器，尤其是把高层 tensor programs 自动向量化为高效 HE programs 的 layout assignment 问题。

它要解决的问题是：在 BFV/BGV/CKKS 等 lattice-based HE 中，ciphertext 有大量 SIMD slots，但性能高度依赖 plaintext tensor 如何 packed into ciphertexts。不同 layout 会导致完全不同的 rotations、multiplications 和 data movement 成本；手工调优困难，而穷举搜索又不可扩展。

研究动机是：现有 HE compiler 要么限制 layout 空间以换取快速编译，牺牲性能；要么支持复杂 layout 但依赖 array materialization，编译时间很长。论文目标是在 search speed 和 search quality 之间取得更好的平衡。

作者提出 Rotom，一个 tensor compiler framework。Rotom 的核心包括：layout alignment rules，用于从高层 layout representation 直接判断 operand 是否可对齐并估计 HE kernel 成本；新的轻量级 layout conversion operator `ApplyRoll`；基于 `ApplyRoll` 的 peephole optimizations，包括 `ApplyRotRoll`、`ApplyBSGSRoll`、`ApplyBSGSMatMul` 和 Strassen 相关优化；以及 4 个 cost-based symmetry-breaking heuristics 缩小搜索空间。

重要成果包括：Rotom 约 12,000 行 Python 实现，面向 OpenFHE 的 CKKS；所有 benchmark 编译时间均小于 5 分钟，多数在数秒内完成；在 hand-tuned protocols 中最多减少约 3× rotations；相对 prior autovectorization systems 最高获得 80× 性能提升（来源：Abstract；正文，Section 1；Section 8）。

## 1. Introduction

论文首先说明 advanced machine learning 和 data analytics 带来隐私风险，HE 可以让一方在 `Enc(x)` 上计算得到 `Enc(f(x))`，从而支持 privacy-preserving inference-as-a-service。现代 lattice-based HE schemes 如 BFV/BGV/CKKS 采用 vector programming model，一个 ciphertext 可包含约 `4K-64K` slots，并支持 element-wise addition/multiplication 和 cyclic rotation（来源：正文，Section 1）。

核心瓶颈是 data layout。HE 中 addition 和 ciphertext-plaintext multiplication 相对便宜，而 rotation 和 ciphertext-ciphertext multiplication 昂贵；因此，plaintext values 在 slots 中的排列方式会极大影响 data movement 成本。论文举例说，Gazelle 针对 CNN 的 ciphertext-plaintext matrix-vector multiplication packing 不能直接泛化到 transformer 的 matrix multiplication；naive generalization 会带来 `128×` more multiplications 和超过 `2000×` more rotations（来源：正文，Section 1）。

作者将问题定义为 layout assignment problem：自动系统需要在大量 layout choices 中找到最低成本的 HE program。难点是搜索速度和搜索质量冲突：完全穷举不可行，已有复杂 layout 搜索方法甚至单个 matrix multiplication 需要超过 13 小时，而限制 layout options 又会造成昂贵 layout conversions（来源：正文，Section 1）。

Rotom 的三项主要贡献是：第一，提出 layout alignment，使编译器可以从 layout representation 直接构造 HE implementation 并作为 cost oracle；第二，提出 `ApplyRoll`，以更低成本做 layout conversion，并产生适合 baby-step giant-step (BSGS) 的结构，常见场景比 prior conversion 快 `3-8×`；第三，提出 4 个 pruning heuristics，把真实 workload 中可能达到 hundreds-of-thousands 的 layout choices 缩减到 hundreds，从而让大型 tensor programs 可在 seconds 级编译（来源：正文，Section 1）。

## 2. Background

### 2.1 Preliminary: Homomorphic Encryption

论文回顾 BFV/BGV/CKKS 的 SIMD-style vector programming model：一个 ciphertext 包含 `n` 个 plaintext slots，`n` 通常为 `4K-64K`。HE 支持 element-wise addition、element-wise multiplication 和 ciphertext rotation。由于 rotation 是主要 intra-ciphertext data movement 手段，且代价高于 addition 和 ct-pt multiplication，减少 rotations 是 HE program performance 的关键（来源：正文，Section 2.1）。

### 2.2 Quality Layout Assignment Is Hard

论文用 `4×4` matrix multiplication 示例展示 layout 对性能的影响。简单 layout 中，`A` row-packed，`B` column-packed，`C` row-packed，需要 rotate-and-sum、mask 和 compaction，总计 8 multiplications、11 rotations、11 additions。优化 layout 中，`A` column-packed，`B` diagonal-packed，`C` column-packed，只需 4 multiplications、3 rotations、3 additions（来源：Figure 1；正文，Section 2.2）。

该示例说明，同一个 tensor computation 的不同 input layouts 会产生不同 HE programs、output layouts 和 costs。由于 layout 修改通常影响后续所有操作，实际应用中的 layout assignment 搜索空间极大；例如 `64×64` matrix 若按每个维度拆成 6 个 2 元素 traversals，会形成 `12!` 种重排可能（来源：正文，Section 2.2）。

## 3. Overview

Rotom 输入高层 tensor program，寻找高效 layout assignment，并 lowering 到可由 HE backend 执行的 HE program。整体 pipeline 包括 Tensor DSL/IR、Layout IR、Layout Alignment、HE Kernel Optimizations、Search Space Heuristics 和 lowering to OpenFHE（来源：Figure 2）。

### 3.1 Rotom’s DSL and IRs

Rotom 提供类似 PyTorch 的 tensor DSL，支持 `Tensor`、`MatMul`、`Conv2D` 等机器学习常见 tensor operators。`Tensor` 标记 public 或 encrypted input tensors，DSL 被解析为 tensor IR，即 operator-level DAG（来源：Listing 1；正文，Section 3.1）。

Layout assignment 阶段将 tensor IR 转换为 layout IR。layout IR 有两类 layout operators：computation operators 对应 tensor computations；conversion operators 用于 layout transformation。Rotom 支持 `ApplyPermute`、`ApplyReplicate`、`ApplyCompact` 和新提出的 `ApplyRoll`。一个 tensor operator lowering 为一个 HE kernel，即零个或多个 conversion operators 加一个 computation operator（来源：Listing 2；正文，Section 3.1）。

### 3.2 How Rotom Works

Rotom 使用 top-down enumeration 搜索 layout assignment。输入节点先 seed 为 compact row/column-major layouts；随后按拓扑顺序为每个 non-input operator 生成 candidate HE kernels，继承前序 output layout，检查 alignment，必要时插入 conversion，再应用 optimizations 和 pruning，最后选择整体 assignment（来源：Algorithm 1；Algorithm 2；正文，Section 3.2）。

Rotom 的关键机制是 layout alignment：对于 binary tensor operator，检查 operands layouts 是否满足 operator-specific alignment rules；若不满足，则插入 `ApplyReplicate`、`ApplyCompact`、`ApplyPermute` 或 `ApplyRoll`。优化阶段包括将 `ApplyPermute` rewrite 为更便宜的 `ApplyRoll`，以及在常见 IR pattern 上应用 BSGS。搜索阶段使用 symmetry-breaking、cost-based heuristics 维持 Pareto frontier 并避免搜索空间爆炸（来源：Figure 2；正文，Section 3.2）。

## 4. Preliminary: Layout Representation

Rotom 的 layout representation 描述 tensor elements 到 ciphertext slots 的 mapping，由 traversal dimensions、segmentation operator 和 rolls 三部分构成。该表示借鉴 Viaduct-HE 的 roll notation，但 Rotom 把 roll 泛化为可用于任意 layout conversion 的 `ApplyRoll`（来源：Figure 3；正文，Section 4）。

### 4.1 Traversal dimensions

Traversal dimension 表示沿 tensor 某个 dimension 访问 tensor indices 的顺序，格式为 `[dim:extent:stride]`，stride 为 1 时可省略。例如 `[0:4]` 表示访问第一列的 4 个元素。多个 traversal dimensions 对应 nested loop traversal，例如 `[1:4][0:4]` 可把 `4×4` tensor column-wise packing 到 `n=16` ciphertext 中（来源：Figure 3；正文，Section 4.1）。

Rotom 还定义 `R` repeated dimension 和 `G` gap dimension。`[R:extent]` 表示 slot 内重复值，`[G:extent]` 表示 zero-filled gap slots。论文指出 extents 会 pad 到最近的 power-of-two，这与其他系统一致，也更适配 power-of-two ciphertext slots（来源：Figure 3；正文，Section 4.1）。

### 4.2 Segmentation

Segmentation 用 `;` 区分 vector dimensions 和 slot dimensions：`;` 前的 traversal dimensions 决定 tensor index 映射到哪个 ciphertext，`;` 后的 traversal dimensions 决定 ciphertext 内 slot 位置。若没有 `;`，则所有 traversal dimensions 都是 slot dimensions，表示数据可放进单个 ciphertext（来源：Figure 3；正文，Section 4.2）。

### 4.3 Rolls

Roll 是对 layout 的 cyclic shift transformation。`Roll(i,j)` 将 traversal dimension `td_i` 的 tensor indices 加上 `td_j` 的 indices，并对 `td_i.extent` 取模。它可以表示 diagonal layout，例如 `Roll(1,0)[1:4][0:4]` 将矩阵按 diagonal-major 方式 packing 到 `n=16` ciphertext（来源：Figure 4；正文，Section 4.3）。

Viaduct-HE 仅把 rolls 用于 input ciphertext packing，而 Rotom 引入 `ApplyRoll`，可把任意 layout `L1` 转换为 `L2 = Roll(i,j)(L1)`。这使 rolled layouts 成为一等 layout conversion primitive，从而减少 data movement 并打开后续优化空间（来源：正文，Section 4.3）。

## 5. Layout Alignment

Rotom 使用 layout alignment rules 从高层 layout representation 直接判断 operands 是否兼容目标 tensor operator。Alignment 的意义是让 HE kernel construction 标准化：先用 conversion operators 对齐 layouts，再使用 computation operator；由于每个 operator lowering 是确定性的，Rotom 可快速计算 conversion 和 kernel costs（来源：正文，Section 5）。

### 5.1 How Rotom Uses Alignment

当构造 binary tensor operator 的 HE kernel 时，Rotom 检查 input operand layouts 中 traversal dimensions 和 rolls 是否与目标 operator 的 iteration structure 匹配。如果 misaligned，Rotom 判断需要哪些 layout conversions。这样避免像 Viaduct-HE 那样 materialize intermediate circuit/vector representation，从而提升 search speed（来源：正文，Section 5.1）。

### 5.2 Traversal Dimension Alignment

Traversal dimension alignment 基于 operator-specific dimension alignment map `MOp`。例如 element-wise addition 需要 identical dimension alignment，`MAdd = {0:0, 1:1}`；matrix multiplication 需要 inner dimension alignment 且 outer dimensions repeated，`MMatMul = {0:R, 1:0, R:1}`。两个 traversal dimensions 对齐需要 dim、extent、stride 都满足对应关系（来源：正文，Section 5.2）。

### 5.3 Roll Alignment

Rotom 进一步定义 roll alignment。若两个 aligned traversal dimensions 都是 non-repeated dimensions，则任一 layout 上的 `roll(i,j)` 必须也出现在另一 layout 上；若其中一个是 repeated dimension，则不要求匹配 roll，因为 repeated values 不会因 shift 导致语义错位。这是 Rotom 支持 `ApplyRoll` 后仍能正确构造 HE kernels 的关键（来源：正文，Section 5.3）。

## 6. Improving Layout Search Quality via Rolls

本节说明 `ApplyRoll` 如何提升 layout search quality：一方面，它能以低成本交换 traversal dimensions 来达成 alignment；另一方面，它 lowering 后呈现固定步长 rotations 和 evenly spaced masking 的结构，可触发 BSGS 等 peephole optimizations（来源：正文，Section 6）。

### 6.1 ApplyRoll Swaps Traversal Dimensions

Rotom 的关键洞察是：当一个 traversal dimension 被 repeated dimension roll 时，可等价地交换这两个 traversal dimensions，因为 modular addition 具有交换性且 repeated dimension 对每个 tensor index 贡献固定 offset。例如 `Roll(1,0)[R:4];[0:4][1:4]` 等价于 `Roll(0,1)[0:4];[R:4][1:4]`（来源：正文，Section 6.1）。

Figure 5 比较了 `ApplyPermute` 与 `ApplyRoll` 交换 `[1:4]` 和 `[R:4]` 的成本。`ApplyPermute` 需要 4 multiplications、8 rotations、8 additions；`ApplyRoll` 需要 3 multiplications、6 rotations、6 additions，并避免 `Replicate` 步骤。在特定 pattern 下，`ApplyRoll` 还能 rewrite 为只含 rotations 的 `ApplyRotRoll`，示例中只需 3 HE rotations（来源：Figure 5；正文，Section 6.1）。

### 6.2 Reducing Rotations with ApplyRoll

`ApplyRoll` 的结构允许应用 baby-step giant-step (BSGS)，将 rotations 数量从 `O(n)` 降为 `O(√n)`。Rotom 在两类场景应用 BSGS：当 `ApplyRoll` 用于交换两个 slot dimensions 时 rewrite 为 `ApplyBSGSRoll`；当 `ApplyRotRoll` 与 `MatMul` 组合形成 multiply-and-accumulate pattern 时 rewrite 为 `ApplyBSGSMatMul`（来源：正文，Section 6.2）。

Rotom 还主动用 `ApplyRoll` 将 MatMul 等 operator 的 summation dimension 移到 vector dimensions，因为 vector-dimension summation 可直接 ciphertext addition，而 slot-dimension summation 需要 rotate-and-sum 和 masking。对于 ct-ct MatMul，Rotom 结合 Strassen’s algorithm：Strassen 减少 ciphertext multiplications，HE 中 additions/subtractions 便宜，因此与低成本 `ApplyRoll` conversion 结合后收益更明显。论文报告 baseline ct-ct MatMul 上，Strassen alone 只提升 `1.27×`，与 `ApplyRoll` 优化结合可约 `6×` 提升（来源：Table 3；正文，Section 6.2）。

## 7. Cost-based Symmetry-breaking Heuristics

Rotom 引入 4 个 cost-based symmetry-breaking heuristics 来避免复杂 layout 搜索失控。其目标是保留 rolled layouts 带来的 search quality，同时避免 Viaduct-HE 式 exhaustive complex layout search 导致超过 24 小时编译时间（来源：正文，Section 7）。

`Cost-based Pruning` 为每个 unique output layout pairing 保留最便宜 HE kernel，相当于维护 Pareto frontier，只删除严格更差的 candidates，因此不影响受限搜索空间内的 optimality（来源：正文，Section 7）。

`Selective application of ApplyRoll` 只在两种情况下使用 `ApplyRoll`：为实现 layout alignment，或把 summation dimension 移到 vector dimension。这样避免任意 roll 组合造成指数级搜索空间（来源：正文，Section 7）。

`Tiling and Compaction Heuristic` 在 `ApplyCompaction` 时倾向于把 vector dimensions 与具有相同 tensor dimension 的 slot dimensions grouping，以减少 internal fragmentation 和后续 summation 成本（来源：正文，Section 7）。

`Canonical Vector Dimension Ordering` 对语义等价但 vector dimension 顺序不同的 layouts 做 canonicalization，减少重复 layout configurations；该 heuristic 不影响 search optimality（来源：正文，Section 7）。

## 8. Evaluation

Rotom 约 12,000 行 Python 实现，目标后端是 OpenFHE 的 CKKS。用户可定义 input scales 和 ciphertext degree `n`，其他 cryptographic parameters 由 OpenFHE 自动选择以保证 128-bit security。Rotom 依赖 OpenFHE 的 noise management passes 插入 rescales、relinearization 和 modswitches（来源：正文，Section 8）。

实验在 64-core Intel Xeon CPU、256 GB RAM 上运行；LAN 模型 bandwidth 为 1Gbps，WAN 模型 bandwidth 为 100Mbps；每个 benchmark 是 5 次运行平均，relative standard error 小于 5%。Rotom 与 Fhelipe 和 Viaduct-HE 比较，所有系统使用 OpenFHE 和相同 cryptographic parameters（来源：正文，Section 8）。

### 8.1 Microbenchmarks

第一个 microbenchmark 比较交换 repeated column-major `64×64` tensor layout 中 dimensions 的成本。`ApplyPermute` 为 384 Add、64 Mul、447 Rot、1.18s；`ApplyRoll` 为 126 Add、127 Mul、126 Rot、0.23s，speedup `5.13×`；`ApplyRotRoll` 为 0 Add、0 Mul、63 Rot、0.14s，speedup `8.43×`。在 MatMul 场景下，`ApplyBSGSMatMul` 达到 63 Add、64 Mul、14 Rot、0.063s，相对 `MatMul-ApplyPermute` 的 1.893s 为 `30.05×` speedup（来源：Table 1）。

第二个 microbenchmark 比较交换两个 slot dimensions。`ApplyPermute` 为 64 Add、69 Mul、132 Rot、0.36s；`ApplyRoll` 为 126 Add、127 Mul、126 Rot、0.35s，几乎相当；`ApplyBSGSRoll` 将 rotations 降到 28，时间 0.11s，speedup `3.27×`（来源：Table 2）。

第三个 microbenchmark 是两个 `128×128` tensors 的 ct-ct MatMul，`n=4096`。`MatMul-ApplyPermute` 为 4224 Add、768 Mul、512 CMul、4344 Rot、19.78s；`Strassens-ApplyPermute` 为 15.52s；`MatMul-ApplyRoll` 为 5.78s；`Strassens-ApplyRoll` 为 1344 Add、889 Mul、256 CMul、574 Rot、3.12s，相对 baseline 快 `6.34×`（来源：Table 3）。

### 8.2 Application-level benchmarks

Rotom 在 6 个 tensor workloads 上评估：`MatMul`、`Double-MatMul`、`TTM`、`Convolution`、`LogReg-MatVecMul`、`BERT Attention`。其中 `MatMul` 在 `n=8K` 时为 `A:128×64, B:64×128`，`n=32K` 时 shapes doubled；`Double-MatMul` 为连续两个 ct-ct MatMul；`TTM` 是 Fhelipe 引入的 third-order tensor matrix product，所有 inputs 为 `64×64`；`Convolution` 使用 8-channel image、filter=3、stride=1，`n=8K` image `32×32`，`n=32K` image `64×64`；`LogReg-MatVecMul` 使用 `1024×197` features 做两次 matrix-vector multiplications；`BERT Attention` 来自 BERT-base，`m=128, d=768, H=12`，包含 ct-pt/ct-ct MatMul、transpose 和 tensor addition（来源：正文，Section 8.2）。

#### 8.2.1 Rotom Achieves Fast Search Speed

Rotom 大多数 benchmark 在 seconds 内编译，所有 benchmark 小于 5 分钟。Figure 6 显示 Viaduct-HE 多个大 benchmark 超过 24 小时 timeout，而 Rotom 能完成所有 benchmark（来源：Figure 6；正文，Section 8.2.1）。

Heuristics 明显控制搜索空间：在 BERT Attention 上 Rotom 只探索 7,623 个 layout assignments；没有这些 heuristics 时，经过几个 MatMul operators 后 layout assignments 会很快超过 50,000。Viaduct-HE 因 bottom-up enumeration 和 array materialization，需要对 thousands-element vectors 做 element-wise comparisons，导致大 tensor workload 上编译时间过长（来源：正文，Section 8.2.1）。

#### 8.2.2 Rotom Achieves High Search Quality

Figure 7 显示 Rotom 在所有 application-level benchmarks 上 match 或 outperform Fhelipe 和 Viaduct-HE，且图中包含 LAN/WAN communication overhead。MatMul 中，`n=8K` 时 Rotom 分别比 Fhelipe 和 Viaduct-HE 快 `39×` 和 `1.65×`；`n=32K` 时分别快 `20×` 和 `34.29×`，主要因为 baseline 在大规模下退回 slot-dimension summation（来源：Figure 7；正文，Section 8.2.2）。

Double-MatMul 中，`n=8K` 时 Rotom 分别比 Fhelipe 和 Viaduct-HE 快 `7.45×` 和 `1.49×`；`n=32K` 时 Rotom 比 Fhelipe 快 `8.6×`，原因是 `ApplyRoll` 可便宜地把 summation dimensions 移到 vector dimensions（来源：Figure 7；正文，Section 8.2.2）。

Convolution 中，`n=8K` 时 Rotom 用 `ApplyRoll` 找到 vector-dimension summation，Fhelipe 通过 shift operation 得到类似实现；Viaduct-HE 未找到 plaintext hoisting optimization，因此使用 `2×` more multiplications。`n=32K` 时 Rotom 与 Viaduct-HE 采用类似 packing 和 HE kernels，依赖发送多个 ciphertexts（来源：Figure 7；正文，Section 8.2.2）。

TTM 和 LogReg-MatVecMul 中，Rotom 通过 `ApplyRotRoll` 和 `ApplyBSGSMatMul` 大幅减少 rotations，因此优于两个 baselines。BERT 中，`n=8K` 时 Rotom 比 Fhelipe 快 `10×`；`n=32K` 时 Rotom 找到更充分利用 ciphertext slots 的 packing，而 Fhelipe 每个 attention head 使用一个 ciphertext，产生约 `80×` more rotations（来源：Figure 7；正文，Section 8.2.2）。

### 8.3 Comparison to Hand-tuned Protocols

Rotom 与 hand-tuned protocols Bolt 和 Thor 比较 ct-pt MatMul 与 ct-ct MatMul packings。ct-pt MatMul 设置为 `[128,768]@[768,768]`、`layout: col-diag`、`n=8192`。Rotom 与 Bolt 完全匹配：12 ciphertexts、9204 Add、1092 Rot、9216 pMul；Thor 为 96 ciphertexts、12272 Add、320 Rot、12384 pMul。Thor rotations 更少，但通信和 computation 更高，因为发送 `8×` more ciphertexts（来源：Table 4；正文，Section 8.3）。

ct-ct MatMul 设置为 `[128,64]@[64,128]`、`layout: col-row`、`n=8192`。Bolt 为 2 ciphertexts、63 Add、1022 Rot、896 pMul、64 cMul；Thor 为 8 ciphertexts、528 Add、544 Rot、1536 pMul、544 cMul；Rotom 为 2 ciphertexts、379 Add、348 Rot、380 pMul、64 cMul。Rotom 通过 `ApplyRoll`/`ApplyBSGSRoll` 将 rotations 约减少 `3×`，同时降低 pMul；增加的 additions 因 HE addition 便宜而影响较小（来源：Table 4；正文，Section 8.3）。

## 9. Related work

论文将相关工作分为三类。第一类是早期 vectorization-focused HE compilers，主要处理 loop-nest-style code 或提供 row-major/column-major 等有限 layout abstractions；它们易于组合，但 layout 限制会导致昂贵 conversions（来源：正文，Section 9）。

第二类是 ML-first frameworks with hand-designed layouts，如 EVA、CHET、LoLa、Orion。它们为 CNN 等特定 workload 提供专门 packing strategies，但 predetermined packing schemes 难以适应多样 tensor computation patterns。Rotom 的自动搜索能覆盖更广模型和 operations，并扩展到 transformers（来源：正文，Section 9）。

第三类是 full layout optimization compilers。Fhelipe 支持 flexible layout abstraction，但缺少 diagonalization 等复杂 layout，因此无法利用 BSGS 将 rotations 从 `O(n)` 降为 `O(√n)`。Viaduct-HE 支持更复杂 layouts 并使用 roll notation，但依赖 bottom-up enumeration 和 materialization；Rotom 则使用 top-down layout assignment、layout alignment rules 和 first-class `ApplyRoll` conversion，无需 concrete instantiation，并能从 `ApplyRoll` 派生 BSGS 等优化（来源：正文，Section 9）。

## 10. Conclusion

论文总结认为，Rotom 通过自动寻找高效 layout assignments，降低了 practical HE 的重要门槛。`ApplyRoll` 和 compiler-driven layout optimization 使 tensor programs 能自动生成更高效的 HE implementations。未来工作将探索类似 `ApplyRoll` 的新 abstractions，并将 compiler optimization 扩展到 HE compilation pipeline 的其他性能瓶颈（来源：正文，Section 10）。

## Ethical Considerations

作者认为 Rotom 是技术性 HE tensor compiler，但更高效的 HE 可能具有 dual-use 风险，例如组织用 encrypted computation 逃避监管、形成 privacy asymmetry，或被非法 marketplace/恶意方使用。另一方面，高效 HE 能支持跨机构 sensitive medical data analysis、private financial computations 和 private ML inference，并让小机构也能使用 privacy-preserving computation（来源：正文，Ethical Considerations）。

作者判断发布 Rotom 总体利大于弊，因为其优化并不创造根本新能力，而是改善 HE programs 的可写性和性能；负面用例理论上已存在，而正面应用具有明显社会价值。作者通过 peer review、reproducible artifacts 和 open-source infrastructure engagement 进行负责任发布（来源：正文，Ethical Considerations）。

## Open Science

作者开源 Rotom artifacts，包括 source code 和复现实验结果的方法，采用 BSD license。实现地址为 `https://github.com/cmu-cryptosystems/Rotom`，artifact 归档于 `https://zenodo.org/records/17957733`（来源：正文，Open Science）。