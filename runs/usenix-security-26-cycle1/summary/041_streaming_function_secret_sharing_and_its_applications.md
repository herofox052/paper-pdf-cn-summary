## 总体概括

这篇文章的大致领域是 privacy-preserving measurement / secure aggregation / Function Secret Sharing (FSS)。它要解决的问题是：传统 FSS 在 streaming analytics 中需要为每条新消息重新生成并发送 FSS keys，导致通信、存储和计算开销随消息数线性增长。研究动机来自 IoT services、healthcare monitoring、federated learning 等场景：函数或 policy 往往长期不变，但消息持续到达。

作者提出新的密码学原语 Streaming Function Secret Sharing (SFSS)，把“函数共享”和“流式消息加密”解耦：客户端一次性生成可复用 SFSS keys，之后每条消息只发送 constant-size streaming ciphertext；服务器用 key 和 ciphertext 非交互地得到 `f(x) · m` 的 additive shares（来源：Figure 1，Section 2.2）。核心方法包括 SDPF、基于 KH-PRF 的 predicate-function SFSS、从 MDPF 到 SMDPF 的具体构造，以及 generic functions 的可行性扩展。实验显示 SDPF 相比 DPF 几乎无额外开销；predicate SFSS/SDCF 因 LWR-based KH-PRF 更重，但在 streaming 和 window-based aggregation 中可显著降低在线通信与重复计算（来源：Table 2，Table 4，Table 5）。

## 1. Introduction

论文指出，FSS 已被用于 PPM 系统和两服务器 distributed-trust 模型，例如 Mozilla、Divvi Up、Apple/Google 相关部署及 IETF PPM 标准化工作。但在 streaming setting 中，如果每条消息都重新编码为 FSS keys，key size 的实际开销很高，尤其当函数或 metadata 静态而消息频繁变化时会产生冗余开销。

### 1.1 Formal Definition & Constructions

SFSS 在 FSS 的 `Setup/Eval` 外加入 `Enc`：`Gen` 输出 SFSS key pair 和 streaming encryption key；`Enc` 用 `ke` 加密每条消息；`Eval` 输入 party key、查询点 `x` 和 ciphertext，输出 `f(x) · m` 的 share（来源：Figure 1，Section 2.2）。作者构造三类方案：single-point functions 的 SDPF、predicate functions 的 KH-PRF-based SFSS、以及通过 predicate decomposition 支持 generic functions。

### 1.2 Applications

SFSS 被用于 modular 构建 policy-hiding aggregation (phAgg)、attribute-hiding aggregation (ahAgg)、window-based aggregation 和 conditional transciphering (CT)。论文还指出 Vizard 的 DPF/HSE 方案存在安全与效率问题：为降低通信复用同一 mask，会泄露不同客户端消息差值；SFSS-based phAgg 避免该问题并移除发送和聚合阶段的 inter-server communication（来源：Section 4.1，Section 5.1）。

### 1.3 Implementation

作者用 C++ 实现 SFSS 并开源。基础 primitive 实验比较 DPF/SDPF 和 DCF/SDCF；应用实验比较 policy-hiding aggregation。一个突出结果是：在 `Gout = Z2^32, Gin = Z2^32`、100 ciphertexts per user、10,000 contributors 的设置下，DPF-based storage 为 569.34 MB，而 SDPF-based 为 13.28 MB（来源：Table 7）。

### 1.4 Contributions

主要贡献包括：提出并形式化 SFSS；给出 single-point、predicate、generic functions 的构造与可行性；用 SFSS 统一构建多种 streaming privacy-preserving applications；实现并评估性能；并计划向 IETF PPM WG 报告结果（来源：正文，Section 1.4）。

## 2. Problem Statement

本节用 weighted histogram collection 说明为什么 streaming FSS 有必要，并给出 SFSS 的形式化定义、系统模型和威胁模型。

### 2.1 Example: Weighted Histogram Collection

传统 DPF histogram 中，每个客户端把静态输入 `x(i)` 编码成 point function `f_{x(i),1}`，服务器对每个 bucket `p` 聚合 `Σ f_{x(i),1}(p)`。在 streaming weighted histogram 中，`x(i)` 可能保持不变，但每轮消息 `m_j(i)` 变化，目标变为 `Σ f_{x(i),1}(p) · m_j(i)`。朴素方案每轮为 `f_{x(i),m_j(i)}` 重新生成 DPF keys，key size 为 `O(λ log h)`，不适合高频流式消息（来源：正文，Section 2.1）。

### 2.2 Formal Definition

SFSS 定义为 `(Gen, Enc, Eval)`。正确性目标是两方 Eval 输出和等于 `m · f(x)`；论文采用更一般的 `B-bounded correctness`，允许最多 `B` 的误差，`B=0` 时为 perfect correctness。安全性是 simulation-based adaptive security：任一单方 key 加上多项式多条 streaming ciphertexts 不应泄露超过 `Leak` 允许的信息；`Leak` 只暴露 function family、domain/range、消息数量和长度等元信息（来源：正文，Section 2.2）。

### 2.3 Applications: System and Threat Model

应用模型包含 data provider、two non-colluded computing servers 和 data consumer。客户端周期性发送 encrypted/shared messages，服务器在 semi-honest 假设下执行 secure computation；双方不串通，但可能试图从执行中学习额外信息（来源：正文，Section 2.3）。

## 3. Preliminary

本节给出符号、FSS 和 KH-PRF 基础定义，为后续构造服务。

### 3.1 Notations

论文使用 `λ` 表示 computational security parameter，`κ` 表示 statistical security parameter；`G` 为 Abelian group，`F` 为 finite field；`JxK` 表示 additive linear secret sharing。函数族包括 single-point、multi-point、comparison 和 predicate functions，并定义 tuple product `g = f × p` 以把 predicate 输出和 payload 绑定（来源：正文，Section 3.1）。

### 3.2 Function Secret Sharing

FSS `(Gen, Eval)` 把函数 `f` secret-share 成两把 key，任意单把 key 只泄露 leakage 允许的信息。论文特别需要 `pseudorandom-share property`：单方 Eval 输出在计算上近似均匀，这对 SDPF 中把 DPF shares 用作 PRF keys 很关键（来源：正文，Section 3.2）。

### 3.3 Key-Homomorphic PRF

KH-PRF 支持近似 key homomorphism：`F(k1+k2,x)` 可由 `F(k1,x)+F(k2,x)` 表示，误差有界。predicate SFSS 还要求 special zero-key property，即 `F(0,x)=0`。作者采用 LWR-based KH-PRF `FLWR(k,x)=⌊<H1(x),k>⌋p`，其 rounding 最多引入 1 bit error，并满足 special zero-key property（来源：正文，Section 3.3）。

## 4. Streaming Function Secret Sharing

本节是核心方法部分，先排除不满足 SFSS 非交互语义的候选方案，再给出 SDPF、predicate SFSS、SMDPF 和扩展。

### 4.1 Possible Approaches

LHE-based “FSS+LHE” 可以同态得到加密的 `f(x)·m`，但要转成 additive shares 通常需要 secret-shared decryption，因此不是 SFSS 所要求的非交互 Eval。Vizard 采用 DPF 与 homomorphic stream encryption，但为降低 aggregation communication 复用跨客户端 mask，导致 `m_j(i1)-m_j(i2)=c_j(i1)-c_j(i2)`，直接破坏安全性（来源：正文，Section 4.1）。

### 4.2 SFSS for Single-point Functions

作者提出 Streaming DPF (SDPF)，把任意具有 pseudorandom shares 的 DPF 编译成 streaming version。核心思想是：在 setup 时让 DPF 在目标点 `α` 输出 `(1,r)`，两方得到 `r` 的 pseudorandom shares，并将这些 shares 用作 PRF keys 来 mask/unmask 每条 streaming message（来源：Figure 2，Figure 3）。

#### 4.2.1 Streaming DPF with β = 1

在 `β=1` 的 SDPF 中，`Enc` 对第 `j` 条消息计算 `c_j = m_j - F(JrK0,j) + F(-JrK1,j)`；`Eval` 先用 DPF 得到 `(JeKb,JhKb)`，再输出 `JeKb·c_j + (-1)^b F((-1)^b JhKb,j)`。若 `x=α`，两方输出和为 `m_j`；若 `x≠α`，输出和为 0。Theorem 1 证明该构造在 DPF pseudorandom-share property 和 PRF 安全下 adaptively secure（来源：Figure 3，正文 Section 4.2.1）。

### 4.3 SFSS for Predicate Functions

SDPF 的 mask 来自目标点上的 DPF shares，因此不能直接扩展到有多个非零点的 predicate functions；不同非零点处的 randomized shares 不一致，无法正确 unmask。

#### 4.3.1 Challlenge

论文用 two-point function 例子说明失败原因：若 mask 由 `α1` 处的 shares 派生，在 `α2` 处 Eval 得到的是另一组 pseudorandom shares，通常无法抵消 ciphertext mask，因此 correctness 失败（来源：正文，Section 4.3.1）。

#### 4.3.2 New KH-PRF-based Solution

作者改为把同一个 KH-PRF secret key `k_kh` 直接嵌入 predicate payload：定义 `p(x)=k_kh·f(x)`，再对 `h=f×p` 做 FSS。`Enc` 发送 `c_j=m_j+F(k_kh,j)`；`Eval` 得到 `(JeKb,JkKb)` 后输出 `JeKb·c_j - F(JkKb,j)`。若 `f(x)=1`，结果为 `m_j` 加有界 KH-PRF error；若 `f(x)=0`，special zero-key property 保证结果只有有界误差。Theorem 2 证明其为 adaptively secure、`B-bounded correctness` 的 SFSS（来源：Figure 4，正文 Section 4.3.2）。

#### 4.3.3 A Concrete Construction: From MDPF to SMDPF

SMDPF 的构造把 `t`-point function 分解为 `t` 个 single-point functions，并为每个非零点绑定 KH-PRF key，再把这些 DPF 相加形成对 augmented t-point function 的 FSS。相较 MDPF，SMDPF key size 增加 `t·|Kkh|`，Eval 额外进行 KH-PRF inner-product computation；这些开销在后续 SDCF 实验中成为主要成本来源（来源：正文，Section 4.3.3）。

### 4.4 SFSS Extensions

generic functions 通过把输出分解为 binary vector，再复用 predicate SFSS 支持。stateless SFSS 可用随机 nonce 替代状态 counter，但要求 `Gctr` 足够大，使 birthday-bound collision probability `q^2/|Gctr|` 可忽略（来源：正文，Section 4.4）。

## 5. SFSS-based Applications

本节展示 SFSS 如何作为模块化 primitive 构建应用，重点是 policy-hiding aggregation，另介绍 conditional transciphering。

### 5.1 Policy-hiding Aggregation

phAgg 允许每个客户端给 data stream 附加 secret policy，aggregation task 给定 attribute `att`，只聚合满足 `f(i)(att)=1` 的消息，同时隐藏消息、policy 和 stream access pattern。理想功能 `FphAgg` 包含 `SETUP`、`SEND`、`AGGREGATE`，聚合结果为 `Σ f(i)(att)·m_j(i)`（来源：Figure 5）。

#### 5.1.1 Existing Approaches

非 streaming FSS-based 方案每条消息都发送新 FSS keys，通信和 server storage 随消息数增长。Vizard 尽管尝试减少 aggregation communication，但需要 sending/aggregation 阶段的 inter-server communication，并因 mask reuse 存在安全缺陷（来源：Section 5.1.1，Section 4.1）。

#### 5.1.2 SFSS-powered Policy-hiding Aggregation

SFSS-based phAgg 中，客户端 setup 一次生成 SFSS keys，发送阶段只对每条消息运行 `Enc`，聚合阶段服务器本地对所有客户端运行 `Eval` 并求和，不需要 inter-server communication（来源：Figure 6）。复杂度上，SDPF-based setup 的 client-to-server communication 为 `O(Nc·λ·log|Gin|)`，send 为 `O(Nc·w)`，send/aggregate 的 server-to-server communication 为 `No`；Vizard 在 send 需要 `O(Nc·w)` server-to-server communication，aggregate 仍为 `ω(1)`（来源：Table 1）。

### 5.2 More SFSS-powered Applications

论文正文主要展开 conditional transciphering (CT)：SFSS ciphertext 可在条件满足时非交互转换为明文消息的 additive shares，否则转换为 0 的 shares。该能力适合轻量客户端先上传 ciphertext，后续由两台 computing servers 在隐藏 filtering policy/attributes 的情况下转成 secure computation 输入；SFSS ciphertext 本身 pseudorandom，因此不一定需要额外 secret channel（来源：正文，Section 5.2）。

## 6. Performance Evaluation

实验评估 SFSS basic primitives 和 policy-hiding aggregation。attribute-hiding aggregation 与 window-based aggregation 的更多结果被放到 full version（来源：正文，Section 6）。

### 6.1 Implementation

实现使用 C++，代码发布在 Zenodo DOI `10.5281/zenodo.17910080`。实验机器为 Intel Core i7-9750H @ 2.6 GHz、64 GB RAM、Ubuntu 20.04；模拟 LAN 为 RTT 0.2 ms、10 Gbps，WAN 为 RTT 20 ms、500 Mbps；安全参数 `λ=128`（来源：正文，Section 6.1）。

### 6.2 SFSS Basic Primitives

SDPF 相比 DPF 开销几乎可忽略：在 `Gin=Z2^64, Gout=Z2^32`、1K invocations 下，DPF key size / Gen / Eval 为 1,173 KB / 27.5 ms / 1.7 ms，SDPF 为 1,169 KB / 27.9 ms / 1.8 ms，并额外 `Enc≈0.1 ms`，ciphertext 为 4 B（来源：Table 2）。

SDCF 作为 predicate SFSS 代表，开销显著更高：在 `Gin=Z2^64, Gout=Z2^32`、1K invocations 下，DCF 为 1,425 KB / 27.7 ms / 3.0 ms，SDCF 为 330,393 KB / 1,626.6 ms / 660.3 ms，`Enc≈7 ms`，ciphertext 仍为 4 B（来源：Table 2）。当 `Gin=Z2^64, Gout=Z2^60` 时，SDCF key size 达 1,210,521 KB，Gen 7,600.13 ms，Eval 2,455.08 ms（来源：Table 3）。作者解释主因是 tree-based DCF 每层都要嵌入大型 LWR KH-PRF key vector，且 KH-PRF 实现未做硬件加速（来源：正文，Section 6.2）。

### 6.3 SFSS-based Policy-Hiding Aggregation

#### 6.3.1 Equality-based Policy-hiding Aggregation

SDPF 可直接实现 equality-based phAgg，并与 Vizard 和 non-streaming DPF baseline 比较。在 `Gin=Z2^32` 的 window-based aggregation 中，DPF-based 运行时间随 `#contributors × window size` 增长；SDPF 和 Vizard 每个 stream 只需一次 DPF-style evaluation，但 SDPF 不需要 Vizard 的 secret-shared multiplication。例：window size 100、10K contributors 时，DPF-based 为 1,539.8 ms，Vizard 为 67.5 ms (LAN) / 172.3 ms (WAN)，SDPF-based 为 27.9 ms（来源：Table 4）。window size 100、50K contributors 时，DPF-based 为 7,755.1 ms，SDPF-based 为 90.4 ms（来源：Table 4）。

通信方面，DPF-based 和 SDPF-based aggregation 不需要 inter-server communication；Vizard 至少需要 16 bytes，且当不同 contributors 有不同 window sizes 时可能退化为随 contributors 线性增长（来源：Table 4，正文 Section 6.3.1）。存储方面，SDPF-based 每个 stream 只存一对 key，而 DPF-based 每条消息存一对 key；例如 `Gout=Z2^32, Gin=Z2^32`、100 ciphertexts per user、10,000 contributors 时，DPF-based 为 569.34 MB，SDPF-based 为 13.28 MB（来源：Table 7）。

#### 6.3.2 Solution from KH-PRF-based SFSS

对 comparison/predicate policy，论文比较 DCF-based 与 SDCF-based phAgg，设置 `Gin=Z2^40, Gout=Z2^30`。SDCF 的主要通信来自 offline key transfer，online ciphertext transfer 很小；大 window 时 SDCF 显著优于 DCF。例：window size 1000、1000 contributors 时，DCF-based 需要 1008.0 MB、1257.2 ms；SDCF-based 需要 offline 197 MB + online 7.6 MB，运行 84.2 ms（来源：Table 5）。这体现 SFSS 在 streaming/window 场景中的优势：ciphertext constant-size，且 window-based 优化只需每条 data stream 两次 SFSS evaluation（来源：Table 5，正文 Section 6.3.2）。

## 7. Related Work

相关工作包括 FSS/DPF/DCF 本身的发展，以及 secure aggregation。论文回顾 Gilboa-Ishai DPF、Boyle-Gilboa-Ishai FSS、后续 DPF/DCF/MDPF 优化和 FSS 在 secure RAM、database、PCG、anonymous communication、PSI、privacy-preserving ML 中的应用。secure aggregation 方面，论文对比 MPC、DC-networks、pairwise masking、homomorphic/functional encryption，以及 Prio、Poplur、Mastic、Vizard 等 FSS-based systems；其中 Vizard 被认为是唯一已有 streaming aggregation 相关 FSS 工作，但不能同时达到其声称的安全与效率性质（来源：正文，Section 7）。

## 8. Conclusion

论文总结 SFSS 是面向 streaming data secure computation 的新 primitive，形式化了模型，给出具体构造，并展示其在 policy-hiding aggregation、attribute-hiding aggregation、window-based aggregation 和 conditional transciphering 中的应用。相比已有方法，SFSS-based solutions 在安全性、效率或功能性上有改进（来源：正文，Section 8）。

### Limitations & future work

作者指出两个后续方向：第一，设计 verifiable SFSS，以支持抵抗 malicious contributors 的 verifiable streaming aggregation；第二，当前 predicate-function SFSS 依赖带 special zero-key 的 LWR-based KH-PRF，这是主要性能瓶颈，需要更高效的 primitive 来支持 single-point 之外的 SFSS（来源：正文，Section 8）。

## Ethical Considerations

论文明确 SFSS-based applications 依赖 non-colluded servers 和 semi-honest security；若两台服务器 collude，安全性会崩溃。若要达到 malicious security，需要额外机制验证客户端 SFSS keys/ciphertexts well-formedness，以及服务器是否正确执行 Eval 和 aggregation，例如 zero-knowledge proofs（来源：Ethical Considerations）。

## Open Science

作者提供 benchmark implementation，并说明硬件依赖、软件依赖和复现实验步骤。实现依赖 CMake、emp-tool 和 GMP；basic primitives 的 Table 2/Table 3、policy-hiding aggregation 的 Table 4，以及 attribute-hiding aggregation 的相关性能都可通过对应 benchmark 入口复现（来源：Open Science）。

## A. Additional Constructions

### A.1 SDPF with Weighted Output

Appendix A.1 给出 `β≥1` 的 weighted-output SDPF。核心变化是 encryption 计算 `cctr ← m - (F(JrK0,ctr)-F(-JrK1,ctr))·β^{-1}`，因此要求 `Gout` 是 finite field 以支持 `β^{-1}`；正确性和安全性与 `β=1` 基本相同（来源：Figure 7）。

### A.2 Error Reduction & Removal

对于 KH-PRF-based SFSS 的有界误差，作者提出 scale-then-truncate：把消息放大 `2^{⌈log(B+1)⌉}`，Eval 后本地截断，使误差降到最多 1 bit；多客户端聚合时用 `2^{⌈log(nB+1)⌉}` 控制累计误差。若需要完全消除误差，可用 two-party faithful truncation protocol 修正 low bits；Figure 8 给出该协议（来源：Figure 8，Appendix A.2）。

## B. Additional Implementation & Performance

### B.1 LWR-based KH-PRF Parameter Setting

LWR 参数根据输出模数 `p` 选择 `d` 和 `q`，目标是保持 128-bit classical security 并尽量降低维度 `d`。例如 `p=2^30` 时取 `d=320, q=2^127`；`p=2^60` 时取 `d=1180, q=2^127`（来源：Table 6）。

### B.2 Storage for Policy-hiding Aggregation

Table 7 详细比较 DPF-based、Vizard 和 SDPF-based storage。SDPF-based 与 Vizard 接近最优，但避免 Vizard 的安全缺陷；DPF-based 因每条消息都编码成 FSS keys，随 ciphertexts per user 线性增长。例如 `Gout=Z2^128, Gin=Z2^64`、1000 ciphertexts per user、100,000 contributors 时，DPF-based storage 为 113,010.41 MB，而 SDPF-based 为 3,163.24 MB（来源：Table 7）。