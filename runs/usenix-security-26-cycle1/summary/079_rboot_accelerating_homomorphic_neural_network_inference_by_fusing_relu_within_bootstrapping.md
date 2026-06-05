## 总体概括

这篇文章的大致领域是 Fully Homomorphic Encryption (FHE) 下的 privacy-preserving neural network inference，核心聚焦 CKKS 方案中非线性激活函数 ReLU 的高开销问题。

它要解决的问题是：现有 FHE-based NN inference 通常用 high-degree polynomial approximation 单独计算 ReLU，这会消耗大量 multiplicative depth，导致 bootstrapping 次数、运行时间和内存占用都很高。作者提出 RBOOT，将 ReLU evaluation 融合进 CKKS bootstrapping 的 EvalMod/EvalSine/EvalArcsin 流程中，利用 bootstrapping 本身已有的三角函数非线性来“顺带”实现 ReLU，而不是在 bootstrapping 后再独立计算 ReLU。

研究动机是：SIMD-compatible FHE schemes（如 CKKS）适合神经网络线性层，但不擅长 ReLU；TFHE-like schemes 支持 functional bootstrapping 但 SIMD 能力弱；已有 CKKS functional bootstrapping 多偏向 small bit-width / LUT-style functions，精度受限。RBOOT 的目标是在 CKKS 中实现 practical continuous real-valued functional bootstrapping，尤其面向 ReLU。

作者的核心方法包括：将 ReLU 分解为 odd/even 两部分，即 `ReLU(x)=1/2 x + 1/2 |x|`；利用 `arcsin(sin(·))` 得到 identity 分量，利用 `arcsin(cos(·))` 得到 absolute value 分量；用 minimax polynomial approximation 近似 arcsin；通过 Chebyshev basis、Fourier initialization 和 adaptive root-finding 改进 Remez algorithm 的稳定性；并用几乎免费的 cosine 计算技巧减少额外开销（来源：Figure 1，Figure 2，Section 3，Section 4）。

重要成果包括：在 CIFAR-10 的 ResNet20/32/44/56 homomorphic inference 上，RBOOT 相比 Lee et al. / FHE-MP-CNN baseline 平均达到 2.77× 加速；单图像推理延迟从 2482/4121/5733/7469 秒降到 917/1490/2071/2664 秒（来源：Table 6）。峰值内存从 288.0 GB 降到 52.6 GB，降低 81.7%（来源：Table 7）。在 plaintext accuracy simulation 中，标准 ReLU 与 RBOOT approximation 的 Top-1 accuracy 基本一致，例如 CIFAR-10 ResNet20 为 92.60% vs 92.59%，ImageNet ResNet50 为 74.55% vs 74.55%（来源：Table 8）。

## 1. Introduction

论文首先说明 cloud-based machine learning services 会要求用户上传敏感数据，带来隐私风险；FHE 允许服务器直接在 encrypted data 上计算，因此适合 privacy-preserving inference。瓶颈在于神经网络的 nonlinear activation functions，尤其 ReLU。

作者比较了三类现有路线：第一，polynomial approximation 是 FHE-based NN inference 中最常用的方法，但高精度 ReLU approximation 会消耗大量 multiplicative depth，文中提到可达 20 级，造成显著 FHE overhead（来源：Section 1）。第二，scheme switching 在 CKKS/BFV 和 TFHE-like schemes 之间切换，但对于 ResNet50 中可能出现的 tens of millions of ReLUs 不具备良好扩展性（来源：Section 1）。第三，SIMD-compatible FHE 中的 functional bootstrapping 已有工作，但多限制于 small bit-width lookup-table-style functions，难以支持高精度连续实值函数（来源：Section 1）。

RBOOT 的核心回答是：将 ReLU evaluation 与 CKKS bootstrapping 融合。作者声称该方法将每次 ReLU 的 depth consumption 从 14-20 levels 降到 8 levels，并保持相同 bit precision；在四个 CNN models 上实现 2.77× end-to-end inference acceleration 和超过 80% memory reduction，同时 top-1 accuracy 损失小于 0.1%（来源：Section 1）。

### 1.1 Technical Overview

技术洞察来自 CKKS bootstrapping workflow 的变化。早期 workflow 是 `ModRaise -> CoeffsToSlots -> EvalMod -> SlotsToCoeffs`，难以在过程中对原始 message slots 做有意义的 SIMD evaluation；新的 slim bootstrapping workflow 是 `SlotsToCoeffs -> ModRaise -> CoeffsToSlots -> EvalMod`，使得在 EvalMod 阶段融合额外函数成为可能（来源：Figure 1，Section 1.1）。

RBOOT 观察到 CKKS bootstrapping 的 EvalMod 本身由 sine/arcsin 等三角函数组成。若 message 落在 `(-q0/4, q0/4)` 范围内，可以用 `arcsin(sin(·))` 表达 modular reduction 的 identity-like 部分，再将目标函数 `f` 与 arcsin 组合，直接在 bootstrapping 中评估 `f`（来源：Figure 2，Section 1.1）。

针对 ReLU，作者利用 `ReLU(x)=1/2x+1/2|x|`。其中 identity 分量由 sine-arcsin 产生，absolute value 分量由 cosine-arcsin 产生，因此 ReLU 可被融合进 bootstrapping。作者进一步指出 cosine 分量可以在 EvalSine 过程中以极小额外成本获得（来源：Figure 1，Figure 2，Section 1.1）。

本节还概述了 arcsin minimax approximation 的难点：arcsin 在 `±1` 附近有 singularities，普通 polynomial approximation 会出现 coefficient explosion 和 numerical instability。作者通过 Remez algorithm 的多项改进得到高精度 minimax polynomials，例如 degree-127 approximation 可达到 14-bit accuracy（来源：Section 1.1，Table 1）。

### 1.2 Related Works

作者将相关工作分为 FHE-based NN inference 与 MPC-based NN inference。低阶 polynomial activation 方法通常需要 fine-tuning，并可能依赖原始训练数据；高阶 polynomial approximation 方法无需 fine-tuning，但接受了激活函数的大量计算开销。RBOOT 与这些线性层优化、卷积优化、bootstrapping scheduling 优化是 orthogonal 的，理论上可结合使用（来源：Section 1.2）。

MPC-based NN inference 如 Gazelle、Cheetah、CryptFlow2 等可以达到较高效率，甚至支持 ImageNet 上 ResNet-50 的分钟级推理，但需要频繁 client-server interaction。相比之下，RBOOT 针对的是 non-interactive FHE inference 场景（来源：Section 1.2）。

## 2. Preliminaries

本节介绍 CKKS approximate homomorphic encryption、bootstrapping workflow 和 approximation theory，为后续 RBOOT 方法提供符号和数学背景。

### 2.1 Approximate Homomorphic Encryption (CKKS)

作者回顾 CKKS 的基本操作，包括 encoding/decoding、encryption/decryption、addition、ciphertext-constant multiplication、ciphertext-ciphertext multiplication、key switching 和 rescaling。CKKS 将复数向量编码到 cyclotomic ring polynomial 中，支持 approximate arithmetic over fixed-point numbers（来源：Section 2.1）。

文中强调 level/depth 的概念：每次乘法和 rescale 通常会降低 ciphertext level，因此 polynomial approximation 的 degree 会直接影响 multiplicative depth 和 bootstrapping 需求（来源：Section 2.1）。

#### 2.1.1 Different Variants of Bootstrapping Workflow

作者区分 early variant 和 slim variant 两种 CKKS identity bootstrapping。early variant 先 ModRaise，再 CoeffsToSlots、EvalMod、SlotsToCoeffs；slim variant 先 SlotsToCoeffs，再 ModRaise 和 CoeffsToSlots，最后 EvalMod（来源：Algorithm 1，Algorithm 2）。

RBOOT 采用 slim variant，因为它更适合在 slot domain 的 EvalMod 阶段融合额外函数 evaluation。Figure 1 对比了 conventional identity bootstrapping、simple functional bootstrapping 和 improved functional bootstrapping 的流程（来源：Figure 1，Section 2.1.1）。

### 2.2 Approximation Theory

本节回顾 Weierstrass approximation theorem、minimax polynomial、Chebyshev equioscillation theorem 和 Remez Algorithm。minimax polynomial 是在给定区间上最小化 uniform norm error 的 polynomial approximation，Remez Algorithm 是求解这类多项式的标准方法（来源：Theorem 2.1，Theorem 2.2，Algorithm 3）。

作者还引用 Jackson’s Theorem 说明对于 smooth functions，minimax approximation error 随 degree 增加呈指数下降趋势，这为使用高阶 polynomial approximation 提供理论基础（来源：Theorem 2.3）。

## 3. Minimax Approximation for arcsin

本节是 RBOOT 的数值近似核心。为了在 bootstrapping 中实现 ReLU，作者需要高效、稳定地近似 scaled arcsin，因为 ReLU 的 identity 与 absolute value 分量都依赖 `arcsin(sin(·))` 或 `arcsin(cos(·))` 结构（来源：Equation 1，Section 3）。

作者最终选择在较大的 symmetric domain `[−1,1]` 上近似 arcsin，并允许在端点附近进行轻微 relaxation。原因是只在 `[−1,β]` 这类靠近 singularity 的非对称区间上近似会导致 coefficient explosion，不利于 CKKS fixed-point computation（来源：Section 3）。

### 3.1 Challenges in Approximating arcsin

主要挑战有三类。第一，arcsin 在 `x=±1` 处 derivative 发散，power basis 下的 polynomial coefficients 容易指数增长，在 CKKS 常见的 40-60 fractional bits 环境下容易数值不稳定（来源：Section 3.1）。

第二，存在 precision-exception trade-off：degree 越高，approximation precision 越高，但 FHE multiplicative depth 越大。作者举例称，在 full domain `[−1,1]` 上达到 8-bit accuracy 需要 degree-32 polynomial，消耗 5 levels；若放宽到 `[−1+ε,1−ε]` 且 `ε≈10^-4`，同等 precision 可用更低 degree 获得，但会在 absolute value/ReLU approximation 中产生小的 exception area（来源：Section 3.1，Table 1，Table 2）。

第三，Remez implementation 本身需要 multi-precision arithmetic、稳定的 derivative/root-finding 和良好 initialization。作者的实现使用 mpmath 的 100-300-bit floating-point precision，而不是已有实现中的 1000-bit arithmetic，并通过专门调优提升稳定性（来源：Section 3.1，Appendix D）。

### 3.2 Algorithmic Innovations for Robustness

本节提出三项使 Remez Algorithm 在 arcsin approximation 上可用的实现改进：Chebyshev basis、Fourier initialization 和 adaptive root-finding。

#### 3.2.1 Chebyshev Basis for Stability

作者指出 power basis 中计算 `x^d` 容易导致 overflow/underflow 和 cancellation，而 Chebyshev basis 可以缓解 coefficient explosion。对 arcsin 而言，在 symmetric domain `[−1,1]` 上使用 Chebyshev basis 时，coefficients 更小且适合 CKKS homomorphic evaluation（来源：Section 3.2.1）。

作者给出一个非正式 Lemma 3.1：在 `[−1,1]` 或其 relaxed domain 上，arcsin 的 minimax polynomial 的 Chebyshev coefficients 接近某个 triangle wave Fourier series 的 coefficients，这也支撑后续 Fourier initialization（来源：Lemma 3.1，Appendix F）。

#### 3.2.2 Fourier Initialization for Faster Convergence

Remez Algorithm 对初始点敏感。作者利用 arcsin 与 triangle wave Fourier series 的关系，用 Fourier coefficients 初始化候选 polynomial，而不是仅用 Chebyshev nodes。这样可以减少初始阶段 error function 的异常行为，提高 convergence stability（来源：Section 3.2.2）。

Appendix E 的实验显示，用 Fourier coefficients 初始化时，degree 31 和 degree 63 的 Remez convergence 都比 Chebyshev nodes 初始化更快（来源：Figure 6）。

#### 3.2.3 Adaptive Root-Finding with Ridder’s Method

在 arcsin approximation 中，error function 的 extrema/zeros 会在区间端点附近密集聚集。作者提出三阶段 root-finding：全局 coarse search，加上左右端点 5% 区间的 10× finer boundary refinement，并在子区间内使用 Ridder’s method 代替单纯 bisection，以提高收敛速度和可靠性（来源：Algorithm 4，Section 3.2.3）。

### 3.3 Experimental Validation

作者用 SageMath 和 mpmath 实现 Remez Algorithm，搜索 degree 15 到 127 的 scaled arcsin approximation。Table 1 给出四组参数：Param-I degree 15，arcsin max/avg precision 为 8.78/9.43 bits，对应 ReLU approximation max/avg precision 为 8.78/9.42 bits；Param-II degree 31 为 10.24/10.86 与 10.20/10.86 bits；Param-III degree 63 为 12.02/12.69 与 12.02/12.61 bits；Param-IV degree 127 为 14.54/15.15 与 14.54/14.97 bits（来源：Table 1）。

Figure 3 展示 Param-I 下 `(1/2π)arcsin(x)` 与 approximation 的曲线几乎重合；Figure 4 展示 error function 仅在端点极小邻域超过 relaxed uniform maximum（来源：Figure 3，Figure 4）。

Table 2 展示 degree-127 下不同 relaxation ε 的 ReLU approximation：`ε=10^-3` 时 relaxed-domain max precision α 为 20.65 bits，全域 max precision α′ 为 8.74 bits，average precision β 为 15.85 bits；`ε=10^-4` 时为 14.54/9.59/14.96 bits；`ε=10^-5` 时为 12.48/10.41/13.12 bits；`ε=0` 时全域无 missed space，α=α′=11.48 bits，β=12.13 bits（来源：Table 2）。本文最终选择 `ε=10^-4`，以匹配 Lee et al. 的 approximation criterion 并突出效率收益（来源：Section 3.3）。

## 4. Methods of CKKS Functional Bootstrapping with Application to ReLU

本节提出 RBOOT 的 functional bootstrapping 方法。作者定义 functional bootstrapping：不仅提升 ciphertext modulus，还在 bootstrapping 结束时得到目标函数 `f` 作用于原始 message 的近似值；其关键约束是 final stage 消耗的 levels 不能显著高于 identity bootstrapping（来源：Definition 2，Section 4）。

### 4.1 Simple Functional Bootstrapping: Evaluating Minimax Polynomial of Composition Functions

simple method 假设 message slots 在 `(-q0/4,q0/4)` 中。传统 identity bootstrapping 使用 sine 后接 scaled arcsin 实现 modular reduction；如果目标函数 `f` 需要在 bootstrapping 后评估，RBOOT 则改为直接近似 `f ∘ arcsin`，把原来的 `EvalArcsin` 替换为 `EvalFArcsin`，从而把 identity bootstrapping 变为 functional bootstrapping（来源：Algorithm 5，Section 4.1）。

作者强调，minimax polynomial 比 Taylor/Fourier series 更适合固定区间上的高精度 uniform approximation；但用 machine learning / gradient descent 搜索 minimax polynomial 并不成功，因为 polynomial space 中存在大量 local minima，因此 Remez-style 方法仍然是实践上可靠的路线（来源：Section 4.1）。

### 4.2 Improved Functional Bootstrapping: Splitting Evaluation into Odd and Even Part

simple method 对某些函数可能仍需要很高 degree。作者提出 improved method：将任意函数分解为 odd part 和 even part，`fodd=1/2(f(x)-f(-x))`，`feven=1/2(f(x)+f(-x))`，分别用 sine/arcsin 和 cosine/arcsin 路径处理。这样可以利用 odd/even symmetry 缩小 approximation 的有效范围，提高精度（来源：Equation 2，Algorithm 6，Section 4.2）。

对 ReLU，`fodd(x)=1/2x`，`feven(x)=1/2|x|`，因此不需要为 ReLU 本身额外搜索复杂 minimax polynomial；只需处理 arcsin approximation 和 absolute value 分量。作者给出 `ReLU(x mod q0)` 的表达式，将其写成 `arcsin(sin(2πx))` 与 `arcsin(cos(4πx))` 的组合（来源：Section 4.2）。

作者还提出 cosine “almost free” 技巧：在已有 EvalSine 实现中，通常通过先评估 shifted cosine 再反复使用 double-angle formula 得到 sine；为了得到 ReLU 所需的 `-cos(4πx)`，只需多执行一轮 double-angle，额外 level consumption 为 1（来源：Section 4.2）。

本节最后讨论 RBOOT 对 tanh、GELU、ELU 等 activation functions 的潜在扩展。tanh 是 odd function，可用 simple method；GELU 可分解为 odd/even 部分；ELU 的 even part 不像 absolute value 那样在 0 处有 cusp，因此作者认为其 approximation 可能比 ReLU 更容易（来源：Section 4.2）。

## 5. Evaluation

实验使用 RBOOT 与 Lee et al. [44] / FHE-MP-CNN [69] 比较。硬件为 Intel Xeon Platinum 2.50 GHz server，128 GB RAM；homomorphic inference 采用 single thread，与 baseline 设置一致（来源：Section 5）。

实验参数方面，CKKS 设置 `N=2^16`，secret key Hamming weight `h=192`。RBOOT 使用更多 special primes：baseline 使用一个 51-bit special prime，而 RBOOT 使用五个 51-bit special primes；RBOOT 的 EvalMod with ReLU 使用 `51×16`，并只为 convolution 保留 `46×2`，baseline 则在 rest 中需要 `46×16` 用于 ReLU 与 convolution（来源：Table 3）。

作者说明选择 Lee et al. [44] 作为 baseline 的原因是其广泛使用和可运行代码库；虽然存在 DaCapo、NeuJeans、Orion 等更近工作，但 RBOOT 对 activation bottleneck 的优化与这些工作正交（来源：Section 5）。

### 5.1 Functional Bootstrapping

作者首先比较单次 bootstrapping with ReLU 的运行时间。对于 `N=2^16`，full encoding 表示 `2^15` slots，1/2、1/4、1/8-sparse 分别表示 `2^14`、`2^13`、`2^12` slots。RBOOT 在 full encoding 下从 103.2 秒降到 48.7 秒；1/2-sparse 从 86.1 秒降到 40.4 秒；1/4-sparse 从 75.8 秒降到 34.6 秒；1/8-sparse 从 72.6 秒降到 33.1 秒，最高 speedup 为 2.19×（来源：Table 4）。

level consumption 方面，当 precision α≥8.0/10.0/12.0/14.0 时，RBOOT 分别消耗 19/20/21/22 levels；Lee et al. [44,69] 在 α≥14.0 时为 28 levels；Lee et al. [45] 分别为 26/29/30/34 levels。相对 [45]，RBOOT 在这些 precision levels 下减少 27%-35%；在 α≥14.0 时相对 [44,69] 减少 21%（来源：Table 5）。

### 5.2 Neural Network Inference

端到端 homomorphic inference 在 CIFAR-10 的 ResNet20/32/44/56 上评估。baseline [44,69] 单张 CIFAR-10 image 的推理延迟分别为 2482、4121、5733、7469 秒；RBOOT 分别为 917、1490、2071、2664 秒，平均加速 2.77×（来源：Table 6）。

内存方面，ResNet20/32/44/56 的 peak memory occupation 从 baseline 的 288.0 GB 降到 RBOOT 的 52.6 GB，降低 81.7%。作者将原因归因于 level consumption 减少和 multiple special primes 对 key switching key size 的降低（来源：Table 7）。

ImageNet-scale models 方面，作者没有找到 FHE-based ImageNet inference 的开源实现，因此基于 NeuJeans [38] 的报告数据做粗略估计：ResNet50 on ImageNet 中 ReLU 与 bootstrapping 占 53.22 秒，而总时间为 56.08 秒；作者估计 RBOOT 可将相关 runtime 约减半，但强调这是 rough estimation，且 [38] 使用 42-bit scale 而 RBOOT 使用 51 bits（来源：Appendix A）。

accuracy 方面，作者在 encrypted setting 下测试了 [69] 提供的 first 100 CIFAR-10 samples，RBOOT 与 [69] 的 prediction 完全一致（来源：Appendix B，Table 9）。plaintext simulation 中，用 RBOOT composite function 替换 standard ReLU 后，Top-1 accuracy 仅有极小波动：CIFAR-10 ResNet20 为 92.60% vs 92.59%，ResNet32 为 93.53% vs 93.42%，ResNet44 为 94.01% vs 94.03%，ResNet56 为 94.37% vs 94.32%；ImageNet ResNet18 为 67.28% vs 67.14%，ResNet34 为 71.32% vs 71.29%，ResNet50 为 74.55% vs 74.55%（来源：Table 8）。

## 6. Conclusion

论文总结称，RBOOT 提出了一个 practical and efficient CKKS functional bootstrapping framework，可以在 CKKS bootstrapping 过程中直接评估 ReLU。实验表明，RBOOT 在 ReLU evaluation 的 running time 和 precision 上优于 state-of-the-art polynomial approximation baseline，并显著降低 end-to-end inference latency 与 memory usage（来源：Section 6）。

## Ethical Considerations

作者认为 RBOOT 的正面影响是降低 PPML 中 FHE-based inference 的复杂度，使医疗、金融等高敏感场景中的 encrypted inference 更实用；end-users、service providers、PET developers 和社会整体都可能受益（来源：Ethical Considerations）。

潜在负面影响包括 cryptographic efficiency improvement 的 dual-use 风险，例如被恶意实体用于隐藏非法内容或逃避监控；也可能因“secure processing”名义鼓励敏感数据过度收集。作者建议结合 usage auditing、explainability interfaces 和 regulatory alignment 进行负责任部署（来源：Ethical Considerations）。

## Open Science

作者 fork 了 FHE-MP-CNN library [69]，并通过修改相关实现验证 RBOOT 技术效果；论文称代码已通过链接公开（来源：Open Science）。

## Appendix A. Estimations on ImageNet-Targeting Models

作者基于 [38] 的 ImageNet ResNet50 数据估计 RBOOT 在 ImageNet-scale model 上的收益。[38] 在 A100 GPU 上单次 ResNet50 inference 需要 56.08 秒，其中 ReLU 与 bootstrapping 占 53.22 秒；由于 RBOOT 可以避免每个 ReLU 所需的额外 bootstrapping/高深度 approximation，作者估计相关 runtime 可约减半，但该估计较粗略（来源：Appendix A）。

## Appendix B. Results of Homomorphic Inference

作者用 ResNet-20 在 encrypted setting 下评估 [69] 提供的 first 100 CIFAR-10 samples，RBOOT 与原始 [69] implementation 对每个样本给出相同 prediction（来源：Table 9）。

此外，作者比较了第一张样本上 standard ReLU in plain 与 RBOOT under encryption 的 10 类 score，relative difference 大多在约 `2^-6.84` 到 `2^-9.99` 范围内，用于说明 ReLU approximation error 对实际 inference output 的影响较小（来源：Table 10）。

## Appendix C. On the Effect of Slim Bootstrapping in Inference

由于 RBOOT 必须依赖 slim bootstrapping，而 baseline [69] 使用 early bootstrapping，作者额外评估将 [69] 改为 slim variant 的效果。modified [69] 的 ResNet20/32/44/56 延迟分别为 2186、3553、4961、6335 秒，仍明显高于 RBOOT 的 917、1490、2071、2664 秒；即使与 slim-modified baseline 比较，RBOOT 仍有 2.38× latency advantage（来源：Table 11，Table 6）。

## Appendix D. Comparison on Realization of Algorithm 3

作者比较 Remez Algorithm 实现。[46,69] 使用 1000-bit multi-precision arithmetic，最大支持 degree ≤63；RBOOT 实现使用 100-bit precision 支持 degree ≥31，150-bit 支持 degree 63，310-bit 支持 degree 127。作者认为这是由其 Remez implementation tuning、Fourier initialization 和 root-finding 改进带来的（来源：Table 12）。

## Appendix E. Effects of Initializing Algorithm 3 with Fourier Coefficients

Appendix E 展示 Fourier coefficients 初始化对 Remez convergence 的影响。degree 31 和 degree 63 两个实验中，Fourier initialization 相比 Chebyshev nodes initialization 收敛更快，尤其在早期迭代中减少 error function 的不稳定行为（来源：Figure 6）。

## Appendix F. On the Relation between Minimax Polynomials and Certain Fourier Series

Appendix F 解释 Chebyshev coefficients 与 triangle wave Fourier series 的关系。作者将 `arcsin(sin(·))` 视为 triangle wave，并给出其 Fourier series，从而说明 scaled arcsin 的 Chebyshev-basis minimax polynomial coefficients 与截断 Fourier coefficients 接近。这为 Section 3.2.1 的 Lemma 3.1 和 Section 3.2.2 的 Fourier initialization 提供启发性支持（来源：Appendix F）。