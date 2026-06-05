## 总体概括

这篇文章的大致领域是 privacy-preserving LLM inference 中的 maliciously secure multi-party computation (MPC)，重点是 hybrid MPC 在大模型非线性算子和 share conversion 上的可扩展性。

它要解决的问题是：现有 maliciously secure MPC 框架在 party 数量增加、模型变大时会出现“performance collapse”，主要瓶颈来自 nonlinear operations 的 O(n²) 通信、昂贵的 arithmetic/Boolean share conversion，以及 WAN 环境下多轮交互带来的延迟放大。

研究动机是跨医院、跨银行、跨司法辖区等真实多机构协作场景需要 dishonest-majority malicious security，同时又要支持 LLM/Transformer 中大量 GeLU、Softmax、LayerNorm、RMSNorm、SiLU 等非线性算子。作者指出现有系统往往只能在 two-party/semi-honest 场景下高效，或在 malicious multi-party 场景下付出二次通信和多轮验证代价。

作者的核心方法是 SMASH，一个 scalable maliciously secure hybrid MPC framework。SMASH 用 arithmetic secret sharing 与 SM-LUT 组成主计算路径，通过 DFT-based rotation 技术把 lookup table 的 cyclic rotation 验证转到频域，并用轻量 ZKPoK 验证旋转正确性；同时设计 A2L/L2A conversion 连接 arithmetic shares 和 LUT shares，并提供基于 semi-honest SM-LUT 变体的 A2B/B2A 优化。

重要成果包括：SMASH 在 malicious nonlinear operations 上相较 MP-SPDZ、MD-ML、MD-SONIC 等最多达到 18.9× runtime reduction，通信最多降低超过 10³×；A2L/L2A conversion 相比 MP-SPDZ 的 edaBit-style A2B/B2A 将通信和运行时间降低超过 10³×；在 Qwen3-0.6B GSM8K 上，SM-LUT-based inference 相比 plaintext 仅产生约 4.43% / 2.39% accuracy drop，对应 Thinking / NoThinking 模式（来源：Abstract；正文，Section 7.4；Table 4；Table 6；Table 9）。

## 1. Introduction

论文从医疗、金融、跨机构治理等多方隐私协作场景出发，说明 privacy-preserving LLMs 需要支持几十到上百个组织共同计算，并且真实部署需要 malicious security，而不只是 semi-honest security。作者将现有 hybrid MPC 的瓶颈归纳为三类：nonlinear computation 成本高、share conversion 昂贵、security-performance trade-off 难以兼顾。Table 1 对比显示 SMASH 支持 n≥2 的 malicious setting，在 nonlinear operations 与 share conversions 的通信复杂度为 O(n)，而 MD-ML、MD-SONIC 等 malicious n-party 框架通常为 O(n²)（来源：Table 1）。

### 1.1 Our Results

作者提出 SMASH 的两个核心组件：第一是 SM-LUT，它接受 arithmetic-shared index，输出 table value 的 arithmetic shares，通过 DFT-based rotation 与 ZKPoK 实现 maliciously secure lookup；offline phase 为 O(n) communication/rounds，online phase 为 constant communication/rounds，且不依赖 bit-length 和 party 数量（来源：正文，Section 1.1）。第二是 A2L/L2A conversion，只依赖 addition 与 share reconstruction 来连接 arithmetic-sharing-based MPC 和 SM-LUT。作者还提出 semi-honest A2B/B2A，用于在 mixed-protocol 场景中降低 latency。实验覆盖 nonlinear function evaluation、share conversion、BERT inference 和 Qwen3-0.6B applicability（来源：正文，Section 1.1）。

## 2. Preliminaries

这一节定义论文后续协议使用的密码学与 MPC 基础。符号上，P={P1,...,Pn} 表示 n 个 parties，`<x>_a` 和 `<x>_b` 分别表示 arithmetic 和 Boolean secret shares。论文使用 ideal/real paradigm 证明协议在 static malicious adversary 下的安全性。

密码学工具包括 lifted ElGamal encryption、Discrete Fourier Transform (DFT)、Pedersen Commitment、Threshold Homomorphic Encryption (THE)、Σ-Protocol，以及 Arithmetic Black Box (FABB) 和 conversion box (FCon)。其中 DFT 的作用是让 ElGamal ciphertext vector 可在 encrypted domain 中做 DFT/IDFT，从而支持后续 SM-LUT 的 encrypted-table rotation；FCon 在 Appendix A 的 Figure 13 中定义 A2B、B2A、L2E、E2L、A2L、L2A 等 conversion functionality（来源：正文，Section 2；Figure 13）。

## 3. Technical Overview

本节解释为什么现有 PP-LLM 的 MPC 路线难以同时做到 scalability、malicious security 和 efficiency，并给出 SMASH 的总体设计。

### 3.1 Previous Solutions for PP-LLM

作者回顾了 BumbleBee、Bolt、SHAFT、SHARK、MD-ML、MD-SONIC、MP-SPDZ 等系统。BumbleBee/Bolt 在 semi-honest two-party Transformer inference 中高效，但缺少 malicious robustness；SHAFT/SHARK 使用 FSS 和 correlated randomness，two-party 下高效但难扩展到 n-party；MD-ML/MD-SONIC 支持 dishonest-majority malicious security，但 nonlinear operations 需要 O(log² k) online rounds，并且通信或 WAN latency 代价较高（来源：正文，Section 3.1）。

对于 nonlinear evaluation，现有方案常用 polynomial approximation 来近似 ReLU/GELU 等函数，可能带来精度损失；LUT 可以精确计算非线性函数，但 GC-based LUT 难扩展到 n-party，Garg et al. 的 scalable LUT 是 semi-honest。对于 share conversion，edaBit 在 malicious mixed arithmetic-binary circuits 中需要 cut-and-choose 和 Boolean addition，通信可达到 O(n³l) 或 O(n²l)，成为多方设置的瓶颈（来源：正文，Section 3.1）。

### 3.2 Overview of SMASH

Figure 1 展示 SMASH 与已有 hybrid protocols 的框架差异：SMASH 的核心是 SM-LUT，它用 masked table rotation 执行 lookup，并通过 ZKPoK 验证 malicious party 是否正确执行 rotation（来源：Figure 1）。威胁模型是 dishonest-majority malicious adversary，任意 party 子集可偏离协议、串通或尝试从 transcript 推断隐私，但协议目标是保护 input data 和 model parameters。

SM-LUT 包括 offline preprocessing 和 constant-round online lookup。offline 阶段先对 table ciphertext vector 做 DFT，再由 parties 联合采样 random shift r，并在 DFT domain 做 multiplicative masking 和 rotation verification；之后经 IDFT 与 encryption-to-arithmetic conversion 得到 masked table shares。online 阶段只需将 input index share 与 random shift share 相加，打开 masked index，再读取 masked table 中对应 entry（来源：正文，Section 3.2；Figure 2）。

## 4. Building Blocks for SM-LUT

本节构造 SM-LUT 所需的三个基础组件：ZKPoKs、maliciously secure ElGamal-THE，以及 encryption-to-LUT conversion。

### 4.1 Our Zero-Knowledge Proofs of Knowledge

作者设计了用于 ciphertext rotation correctness 的 bandwidth-efficient Σ-protocol ΠRot。其核心思想是把 encrypted-table rotation 转换为 transformed domain 中的指数关系验证，从而避免 generic ZKP 对 permutation correctness 的高成本证明。Figure 3 给出 ΠRot 的 protocol，Theorem 1 证明其在 random oracle model 中、基于 discrete logarithm assumption 安全（来源：Figure 3；正文，Section 4.1）。此外还使用 ΠLog、ΠExp、ΠDec、ΠEnc、ΠRan、ΠCip 等 Schnorr-style ZKPoKs 来证明密钥、加密、随机性和 ciphertext consistency。

### 4.2 ElGamal Threshold Homomorphic Encryption

SMASH 使用 maliciously secure ElGamal-THE。每个 party 持有 secret key share `sk_i`，public key 为各 party public key 的乘积。TDec 要求 parties 广播 partial decryption 并附带 ΠExp 证明，防止 malicious party 提交错误 decryption share。Rotate 协议输入 DFT 后的 ciphertext vector 和 shift r，利用 DFT shift theorem 在频域执行 cyclic rotation，并用 ΠRot 验证 rotation correctness（来源：正文，Section 4.2）。

### 4.3 Conversion from Encryption to LUT Shares

ΠE2L 将 ElGamal-THE ciphertext 转成 LUT shares。协议中 parties 广播加密相关的 local shares，并用 ΠRan 证明 plaintext share、secret key share 与 ciphertext 的一致性；P1 负责恢复剩余 share，使所有 additive shares 求和等于 ciphertext plaintext。Theorem 2 证明 ΠE2L 在 dishonest-majority malicious adversary 下安全实现 FCon 中的 encryption-to-LUT conversion（来源：Figure 4；正文，Section 4.3）。

## 5. Scalable Maliciously Secure Lookup Table

本节正式定义 SM-LUT。它支持 public lookup tables 和 privately shared tables，由 offline preprocessing ΠPrep-LUT 与 online lookup ΠLookup 组成。FPrep-LUT 采样 random shift r，将 table T 变换为 masked table T′，其中 T′[j]=T[j-r mod M]；FLUT 则在 masked table 上完成 secure lookup（来源：Figure 5；Figure 6）。

### 5.1 Offline Preprocessing for Masked Tables

ΠPrep-LUT 对 public/private table 都适用。public table 情况下，P1 加密 table 并做 DFT；private table 情况下，P1 聚合各 party 的 encrypted shares 后做 DFT。随后每个 party 依次选择 rotation parameter r_i，对 ciphertext vector 做 Rotate，并广播 ΠCip 与 ΠRot 证明。最后 parties 对最终 ciphertext vector 做 IDFT，并调用 E2L 得到 masked table 的 additive shares（来源：Figure 7）。

Theorem 3 证明 honest execution 的 correctness，Theorem 4 证明 ΠPrep-LUT 在 FCon-hybrid model 中 maliciously securely realizes FPrep-LUT。通信开销为 O(Mn(|G|+log²q)) bits，存储开销为 O(Mn|G|+Mlog²q) bits（来源：正文，Section 5.1）。

### 5.2 Online Protocol for Lookup Table

ΠLookup 输入 arithmetic share `<x>_a`，使用 offline 得到的 `<r>_a` 和 `<T′>_a`。parties 同态相加 input index ciphertext 与 shift ciphertext，联合解密得到 u=x+r mod M，然后输出 `<T′[u]>_a=<T[x]>_a`。Theorem 5 证明 correctness，Theorem 6 证明其在 FPrep-LUT-hybrid model 中 maliciously securely realizes FLUT。online 通信主要来自 threshold decryption，为 O(n(|G|+log²q)) bits（来源：Figure 8；正文，Section 5.2）。

## 6. Efficient Share Conversion Protocols

本节设计 SMASH 与现有 arithmetic/Boolean MPC 互操作所需的 conversion protocols。A2L 与 L2A 是 maliciously secure，用于 arithmetic shares 与 LUT shares 之间转换；A2B 与 B2A 为 semi-honest variant，目标是在 mixed-protocol setting 中获得低延迟（来源：正文，Section 6）。

ΠA2L 中 parties 生成 random mask `<r>_a`，广播 `TEnc(<r_i>)` 和 `TEnc(<x_i>)` 及一致性证明，然后同时通过 arithmetic Open 和 threshold decryption 得到 x+r，检查二者一致后输出 LUT share。ΠL2A 类似，但输出 arithmetic share with MACs。ΠB2A 对每一 bit 调用 FLUT 得到 arithmetic bit share，再线性组合；ΠA2B 先用 random Boolean share r mask arithmetic value，打开 x-r，再通过 LUT-based modulo-addition circuit 得到 Boolean shares（来源：Figure 9；Figure 10；Figure 11；Figure 12）。

Theorem 7 和 Theorem 8 分别证明 ΠA2L/ΠL2A 在 malicious adversary 下安全；Theorem 9 和 Theorem 10 证明 ΠB2A/ΠA2B 在 semi-honest adversary 下安全（来源：正文，Section 6）。

## 7. Evaluation

实验从四个角度评估 SMASH：nonlinear operator micro-benchmarks、share conversions、secure BERT inference、以及 Qwen3-0.6B 上的 LLM applicability（来源：正文，Section 7）。

### 7.1 Experimental settings

SMASH 用 C++17 实现，基于 MP-SPDZ commit 96aac1e 和 ScalableMixedModeMPC commit ee0c415。baseline 包括 BOLT、BumbleBee、SHAFT、ScalableMixedModeMPC、SHARK、MP-SPDZ、MD-ML、MD-SONIC。安全参数为 128-bit computational security；fixed-point 使用 24-bit representation 和 16 fractional bits；ElGamal-THE 基于 BLS12-381，用 MCL library 实现。网络环境包括 Local 10Gbps/0.1ms RTT、LAN 1Gbps/0.1ms RTT、WAN 200Mbps/100ms RTT。MPC 实验机器为 Intel Xeon Silver 4314 CPU、64 cores、503 GiB RAM；Qwen3-0.6B accuracy evaluation 使用 dual Intel Xeon Gold 6348、1.0 TiB RAM 和 NVIDIA A800 80GB GPU（来源：正文，Section 7.1）。

### 7.2 Nonlinear Function Evaluation

在 input size=10,000 的 malicious nonlinear operations 中，SHARK 在 2PC 中 latency 和通信最低，但依赖 trusted dealer；SMASH 是 dealer-free 且可扩展到 32 parties。SMASH 对 ReLU/GeLU/SiLU/Sigmoid 的通信从 2-party 的 1.525 MB 增至 32-party 的 47.303 MB，WAN runtime 从 0.795s 增至 40.702s；相比之下 MP-SPDZ 的 GeLU 在 32-party local 下为 53.725s、48945.8 MB，MD-SONIC 32-party WAN 超过 900s（来源：Table 2）。

WAN sensitivity 方面，SMASH 从 LAN 到 WAN 只增加约 0.2-0.3s，而 MD-ML 增加超过 3s，MD-SONIC 在 16 parties 后明显恶化（来源：正文，Section 7.2）。精度方面，SMASH 的 LUT-based evaluation 避免 polynomial approximation 和 truncation error；例如 GeLU 的 MSE/MAE 为 2.53×10^-11 / 4.19×10^-6，而 MP-SPDZ 为 1.46×10^-5 / 8.24×10^-4；SiLU 的 MSE/MAE 为 4.01×10^-11 / 5.17×10^-6，而 MP-SPDZ 为 5.38×10^-5 / 2.84×10^-3（来源：Table 3）。

### 7.3 Share Conversion Evaluation

Table 4 显示，SMASH 用 A2L/L2A 绕过 MP-SPDZ 中昂贵的 bit-decomposition。以 32 parties 为例，MP-SPDZ A2B offline 为 1513.7s 和 34065 MB，而 SMASH A2L offline 为 0.0527s 和 0.0133 MB；MP-SPDZ B2A offline 为 16.369s 和 705.45 MB，而 SMASH L2A offline 为 0.0527s 和 0.0133 MB（来源：Table 4）。作者总结 A2L/L2A 将 offline cost 降低超过 10³×，online latency 也更低（来源：正文，Section 7.3）。

Table 5 将 semi-honest A2B/B2A 与 Garg et al. 对比。以 32 parties B2A 为例，Garg et al. offline 为 4.1520 ms / 53.288 MB，SMASH 为 0.0608 ms / 11.024 MB；online 从 0.0450 ms / 0.0605 MB 降到 0.0040 ms / 0.0076 MB（来源：Table 5）。

### 7.4 Secure Inference Evaluation

在 maliciously secure BERT-style inference 中，SMASH 显著降低 nonlinear cost。Tiny/Base/Large 三种模型上，SMASH 相比 MP-SPDZ 分别达到 15.8×、18.5×、18.9× speedup，通信分别降低 976.9×、1019.9×、1038.8×（来源：正文，Section 7.4；Table 6）。例如 Base 模型中，MP-SPDZ total nonlinear cost 为 12106.0s / 1613.5 GB，而 SMASH 为 651.9s / 1.5 GB（来源：Table 6）。

在 semi-honest WAN comparison 中，Base 模型上 SMASH total nonlinear cost 为 40.961s / 0.316 GB；BOLT 为 2743.980s / 24.170 GB，BumbleBee 为 1543.001s / 4.216 GB，SHAFT 超过 400s / 4.160 GB。作者称 SMASH 相比 BOLT 在 runtime 和 communication 上分别降低 67× 和 76×，并且比 BumbleBee 和 SHAFT 低超过 13× communication（来源：Table 7；正文，Section 7.4）。

malicious vs semi-honest overhead 方面，以 64 tokens 为例，Softmax malicious 为 4.180s / 10.000 MB，semi-honest 为 0.381s / 2.000 MB；SiLU malicious 为 12.240s / 30.000 MB，semi-honest 为 0.737s / 6.000 MB。作者总结 Tiny/Base/Large 的 nonlinear time 分别增加 7×/15×/16×，通信增加 4×，主要来自 lightweight ZKPoKs（来源：Table 8；正文，Section 7.4）。

### 7.5 Applicability to LLMs

作者在 Qwen3-0.6B 上测试 SM-LUT 对 LLM nonlinear operations 的适用性，覆盖 rotary embeddings、grouped-query attention 等现代 LLM primitive。GSM8K 上，Thinking 模式 plaintext accuracy 为 59.59%、ATL 为 1954，SM-LUT-based accuracy 为 55.16%、ATL 为 2354；NoThinking 模式 plaintext accuracy 为 57.24%、ATL 为 227，SM-LUT-based accuracy 为 54.85%、ATL 为 230。最大生成长度为 8192 tokens，ATL 表示 average token length per sample（来源：Table 9）。

作者认为 4.43% / 2.39% 的 accuracy drop 来自 SM-LUT 引入的小近似误差在 long-context generation 中累积，但整体保留了 reasoning capability 和 output quality，说明 SM-LUT 在 efficiency 与 model fidelity 之间取得可接受平衡（来源：正文，Section 7.5；Table 9）。

## 8. Conclusion and Future Work

论文总结说，SMASH 通过把 nonlinear evaluations 重新表述为 DFT domain 中的 structured rotations，将 maliciously secure multi-party PP-LLM 的通信瓶颈从 O(n²) 降到 O(n)。实验表明 SMASH 能有效消除 maliciously secure inference 中的 nonlinear bottleneck，并在现代模型上保持较高 inference fidelity（来源：正文，Section 8）。

### Broader Impact and Future Work

作者认为 SMASH 的线性可扩展 SM-LUT 不仅适用于 inference，也可能扩展到 collaborative training，例如高效计算 gradients 和 activations。未来方向包括用 SM-LUT 加速 maliciously secure A2B/B2A 或 edaBit-style verification、用 multiple sub-LUTs 做 value interpolation 来提升 throughput，以及结合 GPU-friendly DFT 等 hardware acceleration（来源：正文，Section 8）。

## Ethics Considerations

作者说明 SMASH 面向跨组织 ML/LLM inference，例如 healthcare、finance 和 cross-border compliance。潜在收益包括 privacy-preserving collaboration、减少数据集中化、提升 reproducibility；潜在风险包括 malicious misuse 和 inadvertent privacy leakage。论文称实验只使用 synthetic 或 publicly available datasets，协议提供 abort security 和 publicly verifiable ZKPoKs，部署时还可加入 accountability mechanisms，例如 verifiable key escrow（来源：Ethics Considerations）。

## Open Science

作者发布 artifact 到 Zenodo，包含 SMASH-main.zip 和 Baselines.zip。SMASH-main.zip 包括 C++ codebase、build files、Test_scripts/ 和 Results/；Baselines.zip 包含 baseline implementations。README 提供 build commands、environment、dataset sources，以及复现主要 figures 和 tables 的 exact commands（来源：Open Science）。

## Appendix A. Extended Preliminaries

Appendix A 给出 FCon conversion black box 的形式化定义，扩展 FABB，包含 B2A、A2B、L2E、E2L、A2L、L2A 六类命令。该 appendix 的作用是为 Section 4-6 的协议安全证明提供 ideal functionality 参照（来源：Figure 13）。

## Appendix B. Additonal ZKPoKs

Appendix B 展开 ΠEnc、ΠRan、ΠCip 的完整 Schnorr-style three-move Σ-protocol。它们分别证明 encryption correctness、randomness/range-related consistency、以及 ciphertext consistency。作者说明这些协议的 completeness、special soundness 和 honest-verifier zero-knowledge 来自标准 Schnorr-like Σ-protocol 分析（来源：Appendix B）。

## Appendix C. Formal Proofs of Our Protocols

Appendix C 给出 Theorem 1-10 的 formal proofs。C.1 用 multiple-forking lemma 证明 ΠRot 的 completeness、special soundness 和 HVZK；C.2-C.6 分别证明 E2L、ΠPrep-LUT、ΠLookup 的 correctness 和 malicious security；C.7-C.10 证明 A2L、L2A、B2A、A2B 的 simulation-based security。整体证明依赖 ElGamal-THE 的 CPA security、ZKPoKs 的 special soundness、random mask 的 one-time-pad 性质，以及 hybrid functionalities 中的可模拟性（来源：Appendix C）。