## 总体概括

这篇文章的大致领域是 Fully Homomorphic Encryption (FHE)，特别是 Torus-based Fully Homomorphic Encryption (TFHE) 中的 batched bootstrapping / amortized bootstrapping。

它要解决的问题是：TFHE 的 Functional Bootstrapping (FBS/PBS) 能高效支持 Boolean、LUT 和非线性计算，但传统 TFHE 一次 bootstrapping 只能处理一个 encrypted message；已有 batched bootstrapping 如 AmortBoot 虽能摊销成本，仍受 FFT 调用过多、只适配 full packing、功能局限于 single-input LUT 等问题限制。

研究动机是让 TFHE 同时具备批处理效率、稀疏 packing 灵活性和更强的函数表达能力，从而支撑实际应用，如 unbalanced Private Set Intersection (PSI) 和 8-bit FHE instruction set。

作者的核心方法是提出 **BATCHBOOT**：一方面重构 homomorphic monomial-polynomial multiplication，提出 EMPmul，通过 multi-bit CMux 和 parametrized external product 共享/减少 FFT；另一方面用 MLWE decryption paradigm 支持 sparse packing；最后扩展到 **BATCHCBOOT**，把 batched bootstrapping 用于 circuit bootstrapping 的 ciphertext conversion 阶段，以支持 multi-input LUT。

重要成果包括：BATCHBOOT 相比 AmortBoot 最高达到 2.4× speedup，相比非 batched TFHE-rs 最高达到 43.8× improvement；PSI 应用相较 PEPSI 在特定设置下通信量降低 294×、速度提升 4.1×；8-bit instruction set 的摊销性能在不同指令上达到 3.3×-6.5× speedup（来源：Abstract；Table 4；Table 6；Table 8）。

## 1. Introduction

文章首先对比 FHE 的两类路线：BGV/BFV/CKKS 等 word-wise schemes 适合 SIMD packing，但非线性函数通常依赖高阶多项式近似，代价和精度损失较大；FHEW/TFHE 等 bit-wise schemes 通过 bootstrapping 嵌入逻辑门或 LUT，更适合 Boolean/circuit-based computation。TFHE 的核心优势是 Functional Bootstrapping / Programmable Bootstrapping，可以在刷新噪声的同时计算任意 LUT，从而支撑长计算链。

作者指出 TFHE 的主要瓶颈是缺少高效 batching/message-packing 机制。已有 AmortBoot 通过稀疏 RLWE secret key 改善 batched bootstrapping，但仍有性能、稀疏性和功能表达能力上的不足。

### 1.1 Problems and Challenges

作者总结了三个挑战。

第一，现有 batched bootstrapping 仍然调用大量 FFT。AmortBoot 利用稀疏 secret key，把复杂度做到 `O(hn log n)`，即每条消息 `O(h log n)`，但核心子模块仍高度依赖 FFT，成为实际性能瓶颈。

第二，sparse message packing 没有被充分利用。已有技术默认 `n` 个 slots 都填满，而实际应用常只需要部分 slots。RLWE decryption 的复杂度与 ciphertext dimension `n` 相关，而非 active slots 数量，因此 full-packing 假设与实际 workload 存在不匹配。

第三，现有方案功能一般性不足。已有 batched schemes 主要支持 single-input LUT 和约 8-bit precision 的 functional bootstrapping；multi-input LUT 或更高精度操作需要 circuit bootstrapping，而把 batched bootstrapping 扩展到 circuit bootstrapping 在技术上更复杂。

### 1.2 Our contributions

作者提出 BATCHBOOT，包含三个技术贡献和两个应用贡献。

技术上，BATCHBOOT 通过 multi-bit CMux 和 automorphism/CMux 中 FFT 共享来减少 FFT，达到相对 AmortBoot 2.4×、相对 TFHE-rs 43.8× 的改进（来源：正文，Section 1.2；Table 4）。其次，作者提出基于 MLWE decryption 的 sparse packing，把 sparse setting 的复杂度从 full packing 的 `O(hn log n)` 改成 `O(hn log n)` 形式，其中低维度 `n` 对应 active packing scale，性能随稀疏度线性改善（来源：正文，Section 1.2）。第三，作者提出 BATCHCBOOT，把 batched functional bootstrapping 扩展到 circuit bootstrapping，用于 multi-input LUT；在 12-bit input/output LUT 上相对非 batched 方法有 4.9× 到 134.3× speedup（来源：正文，Section 1.2；Table 7）。

应用上，作者设计了首个 TFHE-based unbalanced PSI protocol，在 client 为 2,048 elements、server 为 `2^28` elements 时，相比 PEPSI 达到 294× communication reduction 和 4.1× speedup（来源：Abstract；Table 6）。此外，作者用 BATCHCBOOT 实现 8-bit FHE instruction set，覆盖 AND、ADD、MUL、MAX 等操作，相比已有结果取得 3.3×-6.5× amortized performance improvement（来源：正文，Section 1.2；Table 8）。

## 2. Preliminary

本节给出 TFHE/RLWE 相关 ciphertext 类型和基本操作，为后续 batched bootstrapping 算法铺垫。

### 2.1 Ciphertexts Types

作者定义 GLWE、LWE、RLWE、MLWE、Gadget RLWE 和 RGSW ciphertext。GLWE 是一般形式；当 `N=1` 时称为 LWE，当 `k=1, N>1` 时称为 RLWE，当 `k>1, N>1` 时称为 MLWE。Gadget RLWE ciphertext 用 gadget vector `g=(B0,...,Bd-1)` 表示多份缩放加密；RGSW ciphertext 由 `RLWE'(-s*m)` 和 `RLWE'(m)` 组成，是 external product 和 CMux 的关键结构。

### 2.2 Building Blocks

本节介绍 Gadget Decomposition、Gadget Product、External Product、CMux、Sample Extraction、RLWE-to-MLWE Extraction、Modulus Switching、Key Switching、Homomorphic Automorphism、Homomorphic Trace 和 Repacking。

这些 building blocks 中，Gadget Product 和 External Product 涉及 polynomial operations，通常用 FFT 加速，因此也是 BATCHBOOT 优化的主要目标。RLWE-to-MLWE Extraction 是后续 sparse packing 的基础；Homomorphic Automorphism 和 Homomorphic Trace 则用于 repacking 和 circuit bootstrapping 中的转换过程。

### 2.3 Functional Bootstrapping

Functional Bootstrapping (FBS) 将函数 `f` 编码到 test polynomial 中，并通过 blind rotation / CMux 得到 `RLWE(testP * X^m)`，最后用 Sample Extraction 得到 `f(m)` 的 LWE ciphertext（来源：Algorithm 1）。作者强调，bootstrapping 的本质是在 `X` 的指数上执行 LWE decryption。

## 3. Revisiting Previous Batched Bootstrapping

本节回顾 AmortBoot。AmortBoot 目标是 bootstrapping 一个 RLWE ciphertext，而不是单个 LWE ciphertext；该 RLWE 加密 polynomial `m(X)=sum mi X^i`，从而一次处理多条消息。

核心思想是利用 sparse binary RLWE secret key，其 Hamming weight 为 `h`。在 cleartext 下，RLWE decryption `b-a*s` 可由稀疏 secret key 的非零位置分解；在 homomorphic setting 中，AmortBoot 用 MPmul 在指数中计算 monomial-polynomial multiplication，从而摊销 bootstrapping 成本（来源：正文，Section 3）。但 MPmul 需要大量 CMux 和 automorphism，实际实现中引入许多 FFT，这正是 BATCHBOOT 的优化入口。

## 4. Design Overview of BatchBoot

本节是论文核心，提出 BATCHBOOT 的三个组成：efficient MPmul、sparse batched bootstrapping 和 batched circuit bootstrapping。

### 4.1 Efficient MPmul Procedure

作者提出 EMPmul 替代 AmortBoot 中的 MPmul。原方法在 external product 和 HomoAuto 中都需要 gadget decomposition、FFT、Hadamard multiplication 和 iFFT；例如 `HomoAuto^{-1}(c) ⊡` 可以分解为 automorphism 相关 FFT 和 external product 相关 FFT，FFT 成为 `O(n log n)` 主瓶颈（来源：正文，Section 4.1）。

BATCHBOOT 的第一项优化是 **multi-bit CMux**：一次处理 `v` 的两个 input bits，而不是单 bit，从而把 FFT 数量从约 `2(2d+2)nℓ` 降到 `(d+1)nℓ`（来源：正文，Section 4.1；Table 2）。Table 1 给出了 multi-bit CMux 的 bootstrapping key 设置，支持不同 `(vi, vi+1)` 组合。

第二项优化是 **parametrized external product**：作者观察到 automorphism `Auto^{-1}` 可以穿透 gadget decomposition 和 FFT，因此 external product 和 automorphism 可以共享 Decom+FFT。这样可把 `Auto^{-1}(c) ⊡` 改写为一次 Decom+FFT 后，在 FFT domain 中分别执行 Hadamard multiplication，再 iFFT（来源：正文，Section 4.1）。Algorithm 2 给出 EMPmul 的完整流程；Lemma 4.1 说明输出正确，噪声方差满足 `VEMP < Var(cin) + 2ℓ * VEP`（来源：Algorithm 2；Lemma 4.1）。

作者还讨论了更大 `δ` input bits 的 trade-off：更大的 `δ` 减少 FFT，但增加 Hadamard multiplication 和 key size；实验默认使用 `δ=2`（来源：Remark 1；Table 2）。

### 4.2 Sparse Batched Bootstrapping

基于 EMPmul，作者构造 Algorithm 3 的 BATCHBOOT。Full packing case 下，算法对 `n` 条消息进行 batched bootstrapping，需要 `h+1` 次 EMPmul，每次涉及 `O(v log n)` external products，总体约 `O((h+1)n log n)`（来源：Algorithm 3；正文，Section 4.2）。

为支持 sparse packing，作者对 `RLWE` ciphertext 做 RLWE-to-MLWE Extraction，把 degree 从 `n` 降到 `n`，并得到 `k=n/n` 维 MLWE ciphertext。由于该过程保留 secret key sparsity，MLWE decryption 可拆成 `h+k` 次较低 degree 的 EMPmul，总体复杂度为 `O((h+k)n log n)`，其中通常 `k<h<n`（来源：正文，Section 4.2）。这使得 active slots 少时计算量随 packing density 下降。

Algorithm 3 同时描述 full packing 和 sparse packing 的流程，包括 ModSwitch、EMPmul accumulation、Repack/SRepack 和 RLWE key switching。Lemma 4.2 给出噪声界：full packing 的误差方差小于 `(h+1)*VEMP + VPack + VRKS`，sparse packing 小于 `(h+k)*VEMP + VSPack + VRKS`（来源：Algorithm 3；Lemma 4.2）。

### 4.3 Batched Circuit Bootstrapping

前述 BATCHBOOT 仍是 functional bootstrapping，只适合 single-input function `f(x)`，且 precision 较低。为支持 multi-input LUT 和更高精度，作者提出 BATCHCBOOT，将 BATCHBOOT 扩展到 circuit bootstrapping。

BATCHCBOOT 基于 EP-CBS，把 circuit bootstrapping 分成两步：第一步是 ciphertext conversion，把 `LWE(m)` 转为 `RGSW(X^m)`；第二步是 external product tree，用 RGSW ciphertext 计算 multi-input LUT。作者的关键洞察是：第一步的多个 ciphertext conversion 可以用 BATCHBOOT 批量完成（来源：正文，Section 4.3）。

Step 1 是 Half.BatchCBS。算法先做 ModSwitch 和 scaling，把 gadget vector 嵌入 initial accumulator；然后执行不带 repacking 的 BATCHBOOT，输出多份 `RLWE(Bi * X^m)`；再通过 HomoTrace 和 SchemeSwitch 生成 `RGSW(X^m)`（来源：Algorithm 4；正文，Section 4.3）。

Step 2 是 External Product Tree。给定多个 `RGSW(X^mi)`，算法按 LUT 层级进行 external products 和 repacking，支持一般函数 `f:[0,p-1]^β -> [0,p-1]^γ`。作者记为 `BatchCBS_{p,β,γ}`，其中 `p` 是 message precision，`β` 是 input size，`γ` 是输出调用数量（来源：Algorithm 4；Algorithm 8；正文，Section 4.3）。

## 5. Application for Batched Bootstrapping

本节展示两个实际应用：unbalanced PSI 和 8-bit FHE instruction set。

### 5.1 Application I: Private Set Intersection

作者设计首个 TFHE-based unbalanced PSI protocol，目标是在 server set 远大于 client set 的情况下减少通信并保持较好运行时间。

#### 5.1.1 Universal Techniques for PSI

PSI 中 sender 持有集合 `X`，receiver 持有集合 `Y`，两者元素为 `σ-bit strings`，目标是 receiver 得到 `X ∩ Y`。协议使用 hashing-to-bins 减少比较数量，并用 dummy padding 到固定 bin load `ω` 防止泄露 bin occupancy。

作者采用两类 hashing：Cuckoo hashing 将 `Ny` 个 client 元素放入约 `1.27Ny` 个 bins，每个 bin 最多一个元素；Permutation-based Hashing 将比较元素长度从 `σ` 降到 `σ'=σ-c`，其中 `c=ceil(log2 b)`（来源：正文，Section 5.1.1）。

#### 5.1.2 PSI protocol with Batched Bootstrapping

协议包含三阶段。

第一阶段是 Dataset Preprocessing。双方协商 FHE 和 PSI 参数。server 对数据做 permutation hash，构造二维 hash table `Bx`，每个元素再按 base `p` 分解为 `ℓ` 个 sub-tables，并编码为 polynomial `TB`。client 使用 Cuckoo hash 得到一维 table `By`，分解成 `ℓ` 个 sub-tables，拼接后加密为 RLWE ciphertext（来源：Figure 1；正文，Section 5.1.2）。

第二阶段是 PSI Computation。client 发送 evaluation keys 和 ciphertexts；server 对所有 ciphertexts 执行 batched bootstrapping，得到加密的 client sub-table 元素。server 用 polynomial multiplication 执行 equality test：若 server 和 client 对应 digit 相等，则结果为 1，否则为 0。随后 server 聚合每个 bin 和所有 sub-tables，得到 `mi ∈ {0,...,ℓ}`；当 `mi=ℓ` 表示成功匹配。server 再用随机 `ri ∈ Z*_{pout}` 计算 `(ci-ℓ)*ri` 来隐藏非匹配信息，并通过 Repack 合并响应；最后再次 bootstrapping 刷新噪声，避免 circuit privacy 泄露（来源：正文，Section 5.1.2）。

第三阶段是 Decryption。client 解密 server 返回的 indicator vector，提取加密为 0 的索引，并恢复 intersection result（来源：正文，Section 5.1.2）。

#### 5.1.3 Analysis of Our PSI Protocol

安全性方面，协议在 semi-honest model 下分析。client input privacy 来自 homomorphic encryption；server 侧的信息泄露通过随机 `r` 和最终 bootstrapping sanitisation 缓解。作者特别指出避免使用 noise flooding，因为 noise flooding 会扩大系统参数（来源：正文，Section 5.1.3）。

通信复杂度方面，请求端有 `ℓ=ceil(σ'/log2 p)` 个 tables，每个 table 含约 `1.27Ny` 个元素，加密后请求 ciphertext 数为 `ceil(ℓ*1.27*Ny/n)`；响应端返回 `ceil(1.27*Ny/n)` 个 ciphertexts。由于 TFHE 参数可用很小的 12-bit ciphertext modulus，通信量可降到约 15 KB；作者认为这是 BFV-based PSI 难以实现的（来源：正文，Section 5.1.3）。

计算复杂度方面，协议需要 `nreq+nres` 次 BATCHBOOT、`ℓωb` 次 RLWE scalar multiplication、`ℓωb+ℓb` 次 LWE addition，并把临时 ciphertext modulus 设为机器字长 `Q=2^64` 来提高效率（来源：正文，Section 5.1.3）。

### 5.2 Application II: FHE Instruction Sets

作者用 BATCHCBOOT 实现 8-bit FHE instruction set，包括 arithmetic 和 logical operations。已有 Zama TFHE-rs、tree-based bootstrapping、circuit bootstrapping 等方案一次只能处理一个 encrypted message 和一个 instruction set；本文希望批量执行。

编码上，8-bit message `u`、`v` 被拆成两个 4-bit parts：`ui=ui,L+16*ui,M`，因此 FHE 参数中 `p=2^4`。`u` 和 `v` 分别加密为四个 RLWE ciphertext：`cu,L`、`cu,M`、`cv,L`、`cv,M`（来源：正文，Section 5.2）。

对于通用 16-bit-to-8-bit LUT，作者使用 `BatchCBS_{4,4,2}`，需要四次 Half.BatchCBS，以及 `512n` 次 repacking 和 `512n` 次 external product。对具体 instruction，作者利用指令结构优化。例如 AND 可拆成两个 `BatchCBS_{4,2,1}`，分别计算 high/low parts，从而把 external products 和 repacking 从 `512n` 降到 `2n`（来源：正文，Section 5.2）。Table 3 列出各指令的计算成本：AND/XOR/OR 需要 4 次 Half.BatchCBS 和 `2n` external products；MIN/MAX 需要 12 次 Half.BatchCBS 和 `10n` external products（来源：Table 3）。

## 6. Evaluation

本节评估 BATCHBOOT、PSI 协议和 BATCHCBOOT 的性能。

### 6.1 Methodology

实验实现基于 MOSFHE library。主要 ciphertext 类型是 RLWE 和 RGSW，默认 ciphertext modulus 为 `2^64`。evaluation keys 包括 bootstrapping key Bsk、automorphism key Auk、scheme switching key Ssk 和 RLWE sparse switching key Rlk。作者使用 lattice estimator 评估安全性，所有参数安全级别超过 128 bits（来源：正文，Section 6.1；Table 9）。

实验机器为 Intel Xeon Gold 6258R CPU @ 2.70GHz、32 GB RAM，Ubuntu 22.04.4 LTS，g++ 14.2.0，并支持 AVX-512 optimization（来源：正文，Section 6.2）。

### 6.2 Performance for Batched Bootstrapping

Table 4 给出单线程性能。与 TFHE-rs 相比，BATCHBOOT 在 8-bit precision 下达到 43.8× speedup；与 AmortBoot 相比，在 4-bit precision 下达到 2.4× speedup。具体地，Boot4 中 AmortBoot 处理 2048 messages 需 17.72 s、amortized time 8.65 ms，而 BATCHBOOT 需 7.39 s、amortized time 3.6 ms；Boot8 中 TFHE-rs 单条为 1.1 s，BATCHBOOT 处理 4096 messages 总时间 102.86 s、amortized time 25.11 ms（来源：Table 4）。

Sparse packing 也展示了近似线性收益：例如 Boot4 full packing 2048 messages 总时间 7.39 s，SBoot4,2 sparse packing 1024 messages 总时间 3.86 s，amortized time 从 3.6 ms 到 3.71 ms，说明在减少 slots 时仍维持接近的摊销性能（来源：Table 4）。

key size 方面，BATCHBOOT 的 bootstrapping key 大于 AmortBoot，例如 Boot4 中 AmortBoot 为 18.4 MB，BATCHBOOT 为 64.1 MB；但作者认为 key 只生成一次，不是应用瓶颈（来源：Table 4；正文，Section 6.2）。

多线程方面，Boot8 在 4096 packed messages 下从 1 线程 102.8 s 降到 8 线程 19 s、16 线程 14.7 s，说明 EMPmul 中 FFT 和 external products 具有较好并行性（来源：Table 12）。

与 CKKS functional bootstrapping 比较时，CKKS 在 full packing 下更强，但 sparse packing 下 BATCHBOOT 更有优势。例如 4-4 LUT、512 packed messages 时，CKKS amortized time 为 10.4 ms，而 BATCHBOOT 为 4.13 ms，约 2.5× 更快（来源：Table 5）。内存方面，BATCHBOOT 在 2-bit/4-bit LUT 参数下 peak RAM 为 360 MB，而文中比较的 CKKS 方案至少需要 13.8 GB；BATCHBOOT 在 8-bit LUT 下 peak RAM 为 3743 MB（来源：Table 13；正文，Section 6.2）。

### 6.3 Performance for PSI Protocol

PSI 实验使用 `σ=32` bit elements，采用 parameter set `PSI.Boot6`，并将每个元素拆成四个 digits（来源：正文，Section 6.3）。

Table 6 与 PEPSI 比较了不同 `Ny` 和 `Nx`。当 `Nx=2^28, Ny=1024` 时，PEPSI 时间为 152.9 s、通信 4.32 MB；BATCHBOOT PSI 时间为 66.89 s、通信 15 KB，分别为 2.28× speedup 和 294× communication reduction。当 `Nx=2^28, Ny=4096` 时，PEPSI 时间为 279.9 s、通信 8.32 MB；BATCHBOOT PSI 时间为 67.34 s、通信 51 KB，达到 4.1× speedup 和 170× communication reduction（来源：Table 6）。

当 `Nx=2^24` 且 `Ny` 较小时，BATCHBOOT PSI 的延迟可能高于 PEPSI；但在更大 server set 或 bandwidth-sensitive 场景下优势明显。作者还报告 BATCHBOOT PSI 支持 `Nx=2^32` 的设置，而 PEPSI 表中没有对应运行结果；此时 `Ny=1024/2048/4096` 的运行时间约 870.93 s、873.67 s、874.98 s，通信分别为 15 KB、30 KB、51 KB（来源：Table 6）。

### 6.4 Performance for General LUT Evaluation

BATCHCBOOT 的噪声增长高于 Algorithm 3，因此作者为 Algorithm 4 重设参数，使用 `p=2^4` 的 sub-block precision，并引入 scheme switching key Ssk（来源：正文，Section 6.4；Table 11）。

General LUT 评估中，BATCHBOOT 的 8-to-8 LUT amortized time 为 13.27 ms，12-to-12 LUT 为 34.24 ms。相比 TBC+，8-to-8 LUT speedup 为 12.06×，12-to-12 LUT 为 134.3×；相比 WHS+，分别为 8.5× 和 4.9×；相比 LSL+，分别为 47× 和 35×（来源：Table 7）。

8-bit instruction set 评估中，BATCHCBOOT 在 AND/OR/XOR 上为 28.14 ms，ADD/SUB 和 MUL 为 42.68 ms，EQ 为 42.21 ms，LT(E)/GT(E) 为 56.75 ms，MIN/MAX 为 68.3 ms。对应 speedup 范围为 3.3×-6.5×（来源：Table 8）。

## 7. Conclusion

作者总结 BATCHBOOT 是一种面向 TFHE 的 batched bootstrapping 方法，可同时处理多条 ciphertext。其核心是减少 FFT 的 EMPmul、基于 MLWE 的 sparse packing，以及扩展到 circuit bootstrapping 的 BATCHCBOOT。

整体结果表明：BATCHBOOT 相比 state-of-the-art batched schemes 达到 2.4× speedup，相比 non-batched implementations 达到 43.8× improvement；PSI 应用达到 294× communication reduction 和 4.1× performance gain；8-bit FHE instruction set 最高达到 6.5× computational speedup（来源：Conclusion；Table 4；Table 6；Table 8）。

## Ethical Considerations

作者认为该工作主要影响 privacy-preserving cryptography 研究者、需要 private set intersection 的用户/设备，以及 encrypted computing 的 compiler 和 system developers。实验使用 public benchmark datasets 或随机数，不涉及 personally identifiable information。作者建议实际部署时结合 key management、access control、rate limiting、audit logging 和 compliance review 等措施降低残余风险（来源：Ethical Considerations）。

## Open Science

作者表示遵循 open science policy，并提供 BatchBoot 代码以支持复现和进一步研究。论文给出的代码地址为 Zenodo DOI `https://doi.org/10.5281/zenodo.17936945`（来源：Open Science）。

## Appendix A. Related Work

附录 A 补充比较 BFV/CKKS-based functional bootstrapping、FHEW/TFHE-based batch functional bootstrapping 和其他 FHE-based PSI。

对于 CKKS/BFV，作者强调这类方法依赖 polynomial interpolation 和 noise cleaning，但高噪声要求更大的 ciphertext modulus，从而增强安全假设。对于 FHEW/TFHE batching，作者比较了另一条不利用 sparse secret key 的 NTT 路线；文中指出某实现 7-bit precision 下摊销结果为 851 ms，而本文方法约有 34× speedup，且 bootstrapping key 从 65.3 GiB 降到 205.3 MB，减少约 584×（来源：Appendix A）。

对于 FHE-based PSI，作者提到 Cong et al. 在 `n=2^28, m=4096` 下 32 线程总延迟 2133 s，比本文 PSI 慢 31×；但其 server-side online computation 仅 2.5 s，比本文 online time 51 s 快 20.4×。本文优势主要是通信降低 357×，更适合 bandwidth-constrained 和大规模部署（来源：Appendix A）。

## Appendix B. Fundamental Algorithms and Noise Growth

附录 B 给出符号、基础操作和噪声增长分析，包括 GP、EP、CMux、Modulus Switching、RLWE Key Switching、Scheme Switching、RingSwitch、HomoTrace 和 Repacking。

其中 Table 9 给出不同参数的 security 和 noise standard deviations，所有参数通过 lattice estimator 达到超过 128-bit security（来源：Table 9）。Algorithm 5 描述 HomoTrace；Algorithm 6 描述 RLWE ciphertext repacking，并区分 sparse packing 和 full packing 的 automorphism 数量与噪声方差（来源：Algorithm 5；Algorithm 6）。

## Appendix C. Algorithm and Analysis for BatchBoot

附录 C 给出 EMPmul 负数旋转版本、正确性和噪声证明。Algorithm 7 是 negative `v` 的 EMPmul，主要区别是旋转方向和索引顺序反转，噪声增长与 Algorithm 2 相同（来源：Algorithm 7）。

Lemma C.1 分析 Algorithm 4 中生成 `RGSW(X^mi)` 的噪声，说明 Half.BatchCBS 的噪声由 batched bootstrapping、HomoTrace 和 key switching 共同组成。Lemma C.2 分析 External Product Tree，指出其噪声增长包含 external product 带来的乘性增长和 repacking 增长（来源：Lemma C.1；Lemma C.2）。

## Appendix D. Parameter Settings and Performance Results

附录 D 给出 BATCHBOOT 和 BATCHCBOOT 参数。Table 10 列出 Boot2、Boot4、Boot6、Boot8 和 PSI.Boot6 的 `p,n,h,N,BBsk,dBsk,BAuk,dAuk,BRlk,dRlk`；其中 PSI.Boot6 使用 `p=2^6, n=2^11, h=39, N=2^11`（来源：Table 10）。Table 11 给出 BATCHCBOOT 参数，CBoot4 使用 `p=2^4, n=2^11, h=39, N=2^11`（来源：Table 11）。

Table 12 说明多线程可显著加速 Boot8：4096 packed messages 下从 1 线程 102.8 s 降到 16 线程 14.7 s（来源：Table 12）。Table 13 给出 LUT evaluation 的 peak memory：2-bit 和 4-bit LUT 为 360 MB，6-bit LUT 为 1425 MB，8-bit LUT 为 3743 MB（来源：Table 13）。