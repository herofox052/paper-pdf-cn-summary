## 总体概括

这篇文章属于 Threshold Fully Homomorphic Encryption (ThFHE) 和 FHEW-like/TFHE-like cryptosystems 方向。它要解决的问题是：现有 ThFHE 在 threshold key generation 中常有随参与方数量 `n` 线性增长的噪声，在 threshold decryption 中又通常依赖 noise flooding，导致需要大参数、额外 bootstrapping 或较慢解密。

作者提出的系统是 **Ajax**，目标是在不改变底层 FHEW-like FHE 算法优势的前提下，为其提供快速的 threshold key-generation 和 threshold decryption。核心方法有两部分：第一，在 honest-majority key generation 中使用 “noise-compressing” 思路，把 public key 和 evaluation key 中的噪声增长从 `n` 倍降低到 `max(0.038n, 2)` 倍量级；第二，在 threshold decryption 中提出 “mask-then-open”，基于不同环上的 random double sharings 去除密文噪声，避免 noise flooding。

实验实现显示，在 `n = 3` 和 `n = 21` 时，threshold key generation 在 LAN 下分别耗时 17.6 s 和 91.9 s，在 WAN 下分别耗时 218.6 s 和 908.0 s；单 ciphertext amortized threshold decryption 在 LAN 下分别为 0.9 ms 和 4.4 ms，在 WAN 下分别为 5.4 ms 和 42.4 ms（来源：Abstract）。与 Noah’s Ark [30] 相比，Ajax 的 threshold decryption end-to-end 性能在不同网络和 `t = 1` 到 `t = 13` 范围内提升至少 5.7× 到 283.6×，但两者安全模型不可直接等价：Ajax decryption 是 semi-honest、`t = n - 1`；[30] 支持 malicious 和 robustness，但使用 noise flooding/Switch-and-Squash（来源：Abstract；Table 1；正文，Section 5.4）。

## 1 Introduction

论文首先介绍 FHE 能在密文上执行任意计算，而 ThFHE 将 secret key 分布到多方，使任意至少 `t + 1` 方能联合解密。FHEW-like cryptosystems 的优势是 bootstrapping 快、参数小，但已有 ThFHE 方案在 key generation 和 decryption 上存在瓶颈。

在 key generation 方面，很多方案依赖 generic MPC 或 trusted setup；若让每方独立生成 LWE/RLWE sample 后相加，噪声方差会随 `n` 线性增长，导致大规模多方设置下需要更大参数。论文的目标是在 honest-majority 半诚实模型下减少这种噪声增长。

在 threshold decryption 方面，既有方案常用 noise flooding 来隐藏 secret-key 相关信息，但 statistical-distance 分析通常要求指数级 flooding noise 和大 modulus；Rényi-divergence 改进可降低到 polynomial modulus，但安全定义或 encryption-side 参数仍有局限。Noah’s Ark [30] 通过在解密前将小参数 ciphertext bootstrap 到大参数空间来使用 noise flooding，但该 bootstrapping 代价高。Ajax 的动机就是保留 FHEW-like 小参数优势，同时避免解密端 noise flooding。

### 1.1 Our Contributions

作者总结了三项贡献。第一是 **Threshold key generation with smaller noise growth**：通过让每方采样方差为 `σ′ = σ/(n - t)` 的噪声，并利用 honest parties 的噪声和保持正确 Gaussian 分布，把噪声增长从 `n` 倍降到 `max(α/σ · n, n/(n-t))`；在 `n = 2t + 1` 且论文参数下约为 `max(0.038n, 2)`（来源：正文，Section 1.1）。

第二是 **Threshold decryption without noise flooding**：提出基于 random double sharings 的 “mask-then-open”，使任意 `t + 1` 方可分布式解密，并且 online phase 为 2 轮、总体常数轮；代价是比 basic noise flooding 多一轮和需要 offline masks，但支持更小 FHE 参数（来源：正文，Section 1.1；Section 2.2）。

第三是 **End-to-end implementation**：作者实现了 Ajax 并在不同网络下评估。摘要报告 `n = 3` 与 `n = 21` 时 key generation 和 decryption 的具体耗时，并给出相对 [30] 的 5.7×-283.6× 提升（来源：Abstract）。

## 2 Technical Overview

本节用 LWE ciphertext 作为例子说明 Ajax 的两项关键技术：threshold key generation 的噪声压缩，以及 threshold decryption 的 mask-then-open。

### 2.1 Threshold Key Generation

传统做法让每个参与方 `Pi` 独立采样 secret-key share 和 Gaussian noise `ei`，生成 `bi = <a, si> + ei` 后相加。这样得到的 LWE sample 是安全的，但总噪声方差为 `n · σ`。

Ajax 的做法是：在 honest-majority 下，每方采样较小方差 `σ′ = σ/(n - t)` 的噪声。由于 adversary 可知道 corrupted parties 的噪声和，但 honest parties 的噪声和仍服从方差 `(n - t)σ′ = σ` 的 Gaussian，因此对攻击者而言仍有足够噪声。若 `t ≈ n/2`，总噪声约为 `2σ`，显著低于传统 `nσ`（来源：正文，Section 2.1）。

由于实际中无法采样任意小方差的 discrete Gaussian，论文还引入最小可实现方差 `α`；当 `σ/(n-t) < α` 时，每方采样方差 `α`，总噪声变为 `nα`，仍优于先前 `nσ`（来源：正文，Section 4.1.3）。

### 2.2 Threshold Decryption

传统 noise flooding 方案让各方计算 partial decryption share，并加入足够大的 flooding noise 后公开，从而隐藏 ciphertext 原始噪声和 secret key 信息。但这种方式需要大 modulus 或额外 bootstrapping。

Ajax 的 “mask-then-open” 先让各方基于 additive shares 计算 `<Δm + e>`，再将其对 `Δ` 取模得到 `<e>_Δ`。随后各方生成一个随机值 `r` 在两个不同环上的 double sharing：`<r>_Δ` 和 `<r>_q`。各方打开 `e + r mod Δ`，再用 `<r>_q` 将 `<e>` 提升回 `Zq`，最终从 `<Δm + e>` 中减去 `<e>`，打开 `<Δm>` 给接收者恢复 plaintext。正确性失败概率与 `|e|/Δ` 相关，因此只要噪声相对 message gap 足够小，失败概率可忽略（来源：正文，Section 2.2）。

作者也明确比较限制：Ajax online phase 比 basic noise flooding 多一轮，并需要 offline masks；但 online communication 理论为约 `100t` bits、实现中为 `128t` bits，而 [30] online phase 为 `384t` bits。Ajax end-to-end decryption 在 `t = 1` 到 `t = 13` 的不同 latency 下提升 5.7×-283.6×，代价是统计安全级别约 30 bits，而 [30] 约 40 bits，且安全模型不同（来源：正文，Section 2.2；Table 1）。

## 3 Preliminaries

本节定义论文后续协议使用的符号、secret sharing、ideal functionalities、FHE 与 ThFHE 语法。

### 3.1 Secret Sharing Schemes

论文使用两类 secret sharing。Shamir secret sharing 在有限域 `F` 上工作，degree-`t` sharing 可由任意 `t + 1` 份恢复；additive secret sharing 在环 `R` 上工作，适合 `t = n - 1` 的 dishonest-majority 解密场景。论文还指出，任意 `t + 1` 个 degree-`t` Shamir shares 可本地转换为 additive secret sharing（来源：正文，Section 3.1）。

### 3.2 Ideal Functionalities

本小节给出协议安全证明所依赖的理想功能。

#### 3.2.1 Ideal Functionalities for Generating Random Sharings and Random Coins

`FRand` 用于生成随机 sharing，`FCoin` 用于生成公开随机币。论文还使用 `FRandBit` 生成 random bit sharings；在 honest-majority 中采用已有 bit-sharing 生成协议，在 dishonest-majority 中改为 additive sharings over `Z_{2^k}`（来源：Figure 1；Figure 2；正文，Section 3.2.1）。

#### 3.2.2 Ideal Functionality for Multiplications of Secret Sharings

`FMult` 用于 secret sharings 的乘法。在 Shamir setting 中可用 DN protocol；在 dishonest-majority additive setting 中，论文用 Beaver triples，offline phase 可用 OT extension 和 Gilboa multiplication 生成 triples。实现采用 Ferret-style OT extension；每个 triple 的通信为 `O(n^2 k^2)` bits，另一个较省通信但计算更重的方案可做到 `O(nk)` bits（来源：Figure 3；正文，Section 3.2.2）。

### 3.3 Fully Homomorphic Encryption

本节给出 FHE 的标准语法：`Setup`、`KeyGen`、`Enc`、`Dec`、`Eval`。论文关注的是为 FHEW-like cryptosystems 设计 threshold key-generation 和 threshold decryption；具体 FHEW-like 系统描述放在 full version（来源：正文，Section 3.3.1）。

#### 3.3.1 FHE Definition

定义要求 `Dec(sk, Eval(evk, f, Enc(pk,m1),...,Enc(pk,mn))) = f(m1,...,mn)` 以 overwhelming probability 成立。该定义为后续把普通 FHE 的 `KeyGen` 和 `Dec` 替换成 threshold protocols 提供接口。

### 3.4 Threshold Fully Homomorphic Encryption

ThFHE 与 FHE 的区别在于存在两个协议 `ΠKeyGen` 和 `ΠDec`，分别安全实现 `FKeyGen` 和 `FDec`。`FKeyGen` 生成 `(sk, pk, evk)` 并把 `sk` sharing 给各方；`FDec` 接收 `t+1` 方的 secret-key shares 和 ciphertext，输出 plaintext 给指定 receiver。论文使用 ideal/real paradigm 证明协议可安全集成到更大的 MPC 协议中（来源：Figure 4；Figure 5；正文，Section 3.4）。

## 4 Threshold FHE with Semi-honest Security

本节是技术主体，给出 Ajax 在 semi-honest setting 下的 threshold key generation 和 threshold decryption。key generation 使用 honest-majority `t = (n-1)/2`，decryption 使用任意 `t+1` 方参与、可容忍其中 `t` 方 corrupted 的 setting。

### 4.1 Distributed Protocols for Generating LWE and RLWE Samples

该小节先构造分布式生成 LWE/RLWE samples 的协议，它们也可用于 BGV、BFV、CKKS 和 lattice-based public-key encryption 的 distributed key generation。

#### 4.1.1 Distributed Protocol for Generating LWE Samples

`FLWE` 理想功能生成共享的 LWE ciphertext：给定 shared secret key `s`，采样公开随机 `a` 和噪声 `e`，输出 `b = <a,s> + e + d` 的 sharing，其中 adversary 可提供有界 error `d`（来源：Figure 6）。

协议 `ΠLWE` 中，各方调用 `FCoin` 生成 `a`，每方采样 `ei ← χ_{σ′}` 并分享，再本地计算 `[[b]] = <a, [[s]]> + Σ[[ei]]`。论文证明 `ΠLWE` 在 semi-honest、`t=(n-1)/2` 下安全实现 `FLWE`；使用 PRG 时，每方通信约为 `n/2` 个 `Fq` 元素，1 轮（来源：Figure 7；正文，Section 4.1.1）。

#### 4.1.2 Generating RLWE Samples

RLWE 版本与 LWE 类似，只是将 scalar Shamir sharings 替换为 coefficient-wise vector sharings，并用系数表示下的矩阵操作实现 ring multiplication。具体协议和功能在 full version 中给出（来源：正文，Section 4.1.2）。

#### 4.1.3 Gaussian Distribution

论文分析了 discrete Gaussian sampling 的现实约束。实现使用 CDT sampling，并根据 relative error 选择最小可实现 scale。参数设置为 tailcut `τ = 12`、floating-point precision `p = 256` bits、scale `s = 0.7` 时，采样分布与理想 discrete Gaussian 的 relative error 约为 `2^-136.8`（来源：正文，Section 4.1.3；Appendix A.1）。

这解释了 noise-compressing 的边界：如果 `σ′ = σ/(n-t)` 且 `σ′ ≥ α`，honest parties 噪声和保持目标方差 `σ`；若参与方太多导致 `σ/(n-t) < α`，则每方使用最小方差 `α`，总噪声为 `nα`（来源：正文，Section 4.1.3）。

### 4.2 Threshold Key Generation for FHEW-like Cryptosystems

本节说明如何生成 FHEW-like cryptosystem 所需的 `sk`、`pk`、bootstrapping key `bk` 和 key switching key `ksk`。

#### 4.2.1 Distributed Protocol for Generating Secret Keys

`FGenSK` 生成 LWE secret key `s` 和 RLWE secret key `z` 的 Shamir sharings，包括 `[[s]]^q`、`[[s]]^Q` 和 `[[z]]^Q`。若 secret-key distribution 是 `{0,1}`，各方通过 random bit sharing 生成；若是 `{-1,0,1}`，可由两个 bit vectors 相减构造，使 `-1` 和 `1` 概率为 `1/4`、`0` 概率为 `1/2`（来源：Figure 8；正文，Section 2.1；Section 4.2.1）。

#### 4.2.2 The Main Protocol for Threshold Key Generation

`ΠKeyGen` 的输入包括 `p, q, Q, ℓ, N, κ, σpk, σbsk, σksk, Bbk, Bksk, Dsk`。协议先调用 `FGenSK` 生成 secret key sharings，然后通过 `FLWE` 生成 public key 的 `κ` 个 LWE samples，其中 `κ = ℓ · ceil(log2 q)`（来源：Figure 9；正文，Section 4.2.2）。

随后，协议按 TFHE 结构生成 bootstrapping key：对每个 LWE secret-key component `si`，构造对应的 `RGSW_{z,Q,Bbk}(si)`；再生成 key switching key：对每个 RLWE secret-key component `zi`，构造 `LWE'_{s,Q,Bksk}(zi)`。论文证明 `ΠKeyGen` 在 `(FGenSK, FLWE, FRLWE, FMult)` hybrid model 中安全实现 `FKeyGen`（来源：Figure 9；Theorem 1）。

通信复杂度方面，生成 public key 和 secret key 每方需要 `O(ℓn + κn)` 个 `Fq` 元素及 `O(N)` 个 `FQ` 元素；生成 bootstrapping key 每方需要 `O(ℓNnLbk)` 个 `FQ` 元素；生成 key-switching key 每方需要 `O(NnLksk)` 个 `FQ` 元素（来源：正文，Section 4.2.2）。

### 4.3 Threshold Decryption Protocol

由于实践中 `q` 取 prime，不一定满足 `p | q`，Ajax 在实际协议中先将 additive share 从 modulus `q` switch 到 `η`，并选择 `p | η`。论文设 `η = 2^{floor(log2 q)} = 2^52`，`Φ = η/p`（来源：正文，Section 4.3）。

`ΠDec` 的 offline phase 调用 `FDoubleRings` 生成 random double sharings `(<r>_η, <r>_Φ)`。online phase 中，各方先计算 `<u>_q = b - <a,<s>_q> = <Δm + e>_q`，再 modulus switch 得到 `<u'>_η = <Φm + e'>_η`，并取模得到 `<e'>_Φ`。然后打开 `v = e' + r`，用 `<r>_η` 恢复 `<e'>_η`，最后计算并打开 `<Φm>_η` 给 receiver，receiver 恢复 `m`（来源：Figure 10）。

正确性由 `e' + r mod Φ = e' + r` 的概率控制，失败概率与 `|e'|/Φ` 有关。论文参数下，`q` 是 53-bit prime、`ℓ = 2048`，threshold decryption error rate 约为 `2^-30.27`；作者采用与 FHEW [36] 同量级的 `2^-30` 解密错误概率（来源：正文，Section 4.3）。`ΠDec` online phase 每方通信为 `log2(Φ·η)` bits、2 轮；论文实现中为 100 bits（来源：正文，Section 4.3）。

#### 4.3.1 Random Sharings over Two Different Rings

`FDoubleRings` 生成同一个随机 `r ∈ Z_Φ` 在 `Z_η` 和 `Z_Φ` 上的 additive sharings（来源：Figure 11）。`ΠDoubleRings` 通过 `FRandBit` 生成 `log Φ` 个 random bit sharings，再组合成 `r`，并利用 `Φ | η` 直接模 `Φ` 得到第二个 sharing。论文证明该协议在 `FRandBit` hybrid model 中安全实现 `FDoubleRings`（来源：Figure 12；Lemma 3）。

## 5 Performance Evaluation

本节评估 Ajax 的参数、安全级别、实现环境、key generation 和 decryption 性能。

### 5.1 Parameter Selection

作者为效率最小化 LWE dimension `ℓ` 和 ring dimension `N`，并对 key switching 和 bootstrapping 都使用 53-bit modulus 与 dimension 2048。plaintext modulus 设为 `p = 2^4`，用于存储 message concatenated with carry；public key security parameter 为 `κ = ℓ · ceil(log2 q)`。这些参数经 LWE estimator 验证提供 131-bit computational security，并将 threshold decryption failure probability 控制在 `2^-30` 量级（来源：正文，Section 5.1）。

附录 Table 2 给出具体参数：`ℓ,N = 2048`，`q,Q = 9007199254614017`，`σ_lwe, σ_rlwe = 12.96`；key switching 中 `Lksk = 52`、`Bksk = 2`、`σksk = 11.56 · 2^52`；bootstrapping 中 `Lbk = 8`、`Bbk = 2^6`、`σbs = 12.96`；`κ = ℓ · ceil(log2 q)`、`p = 2^4`、`λ = 128`（来源：Table 2）。

### 5.2 Experimental Setup

Ajax 使用 Primus-FHE library 实现 FHEW-like cryptosystem，使用 EMP-toolkit 生成 triples；代码用 Rust 和 C++ 开发。实验在 AWS c6i.2xlarge 集群运行，每方一个实例，每个实例有 8 vCPUs 和 16 GiB RAM。默认 local setting 约为 0.1 ms RTT 和 10 Gbps bandwidth；LAN 设置为 1 ms RTT、1 Gbps；WAN 设置为 100 ms RTT、100 Mbps（来源：正文，Section 5.2）。

### 5.3 Performance of Threshold Key Generation

作者未找到可比的 TFHE ThFHE key generation 实现，因此只报告 Ajax 自身性能。key generation 的主要瓶颈是 bootstrapping key generation；实验中 bootstrapping key 的通信约占 key generation 总通信的 99%（来源：正文，Section 5.3）。

摘要给出 end-to-end key generation 时间：`n = 3` 时 LAN 为 17.6 s、WAN 为 218.6 s；`n = 21` 时 LAN 为 91.9 s、WAN 为 908.0 s（来源：Abstract）。

### 5.4 Performance of Threshold Decryption

Table 1 比较 Ajax 与 Noah’s Ark [30] 的 end-to-end distributed decryption time，单位为 ms。对 `t = 1`，Noah’s Ark 在 LAN/WAN 下 total 分别为 242.44/291.79 ms，而 Ajax total 分别为 0.855/5.405 ms，online 分别为 0.003/0.037 ms。对 `t = 3`，Noah’s Ark 只报告 online，为 243.41/294.86 ms；Ajax total 为 1.499/13.464 ms，online 为 0.005/0.081 ms。对 `t = 13`，Noah’s Ark online 为 259.58/309.39 ms；Ajax total 为 5.660/54.499 ms，online 为 0.045/0.235 ms（来源：Table 1）。

作者说明 [30] 是最接近且唯一实现了 concretely efficient threshold TFHE 的 prior work，但安全模型不同：[30] threshold decryption 假设 `t = (n-1)/3` 并支持 malicious adversaries；Ajax decryption 假设 `t = n - 1`，但为 semi-honest。Ajax 结果是 20,000 ciphertexts batch amortized average；[30] 对 `t > 1` 未报告 total time（来源：Table 1；正文，Section 5.4）。

## Ethical Considerations

论文声明该工作是理论和算法层面的 ThFHE 改进，不涉及 human subjects、personal data 或 deployed systems。作者的形式化安全证明针对 semi-honest adversaries；所选参数下 computational security 为 128 bits、statistical security 为 30 bits。作者也明确指出实现未做 security hardening 或 side-channel analysis，不应直接用于真实部署（来源：正文，Ethical Considerations）。

论文还列出潜在风险：强加密工具可能被滥用；实现可能有 bug、side channels 或 misconfigurations；安全模型不覆盖 asynchronous networks、KeyGen 中 dishonest majority 等场景；重型密码操作可能带来 DoS 风险（来源：正文，Ethical Considerations）。

## Open Science

作者提供复现实验所需 artifacts，包括 `thfhe/src/` 的核心 ThFHE 协议实现、`mpc/src/` 的 Shamir 和 additive secret sharing、`network/src/` 的通信与 I/O、`thfhe/triples/ole/` 的 EMP-based Beaver triples 生成代码，以及 `thfhe/batch/` batch experiment scripts 和 README 文档。提交时 artifacts 通过 Zenodo DOI `10.5281/zenodo.17963095` 提供（来源：正文，Open Science）。

## A Discrete Gaussian

附录 A 补充 discrete Gaussian sampling 与 truncation error 分析，为 Section 4.1.3 的最小可采样方差 `α` 提供依据。

### A.1 Discrete Gaussian Sampling

附录定义 discrete Gaussian `N_Z(μ, s^2)`，并说明实际 CDT sampling 因 finite precision 和 tail truncation 会偏离理想分布。论文采用 tailcut `τ = 12` 和 precision `p = 256` bits；当 scale `s = 0.7` 时，采样分布相对理想 discrete Gaussian 的 relative error 约为 `2^-136.8`（来源：Appendix A.1）。

### A.2 Truncation Error in Gaussian Additivity

附录证明独立 Gaussian 的方差可加，并讨论截断采样下统计距离如何累加。若每方采样分布与理想分布的 statistical distance 至多为 `δ`，则 `n` 方噪声和与理想和分布的距离至多为 `nδ`。在论文参数下，每方误差约 `2^-136.8`，因此总误差上界为 `n · 2^-136.8`（来源：Appendix A.2）。

## B Parameters Selection

附录 B 的 Table 2 汇总 128-bit computational security 和 30-bit statistical security 下的参数选择，包括 LWE/RLWE dimension、modulus、Gaussian noise、key switching、bootstrapping 和 plaintext 参数。这些参数支撑 Section 5.1 的安全与性能评估（来源：Table 2）。