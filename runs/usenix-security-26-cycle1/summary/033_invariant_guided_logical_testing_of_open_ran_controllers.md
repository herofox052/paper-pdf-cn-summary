## 总体概括

这篇文章的大致领域是 Local Differential Privacy (LDP) 下的鲁棒统计收集与密码学可验证计算。它要解决的问题是：Randomized Response (RR) 虽然提供 ε-LDP，但恶意用户可以通过 randomizer tampering 让聚合结果产生比普通 input poisoning 更大的偏差，误差会被 LDP 去偏步骤放大约 `1/ε` 倍。

作者提出两个系统：`Vεrity-Auth` 面向输入有第三方 ground truth / authorizer 的场景，用 blind signature + Legendre PRF + Zero-Knowledge Proof (ZKP) 同时验证 authorized input 和 RR 随机化正确性；`Vεrity` 面向没有 authorized input 的更难场景，用 threshold Homomorphic Encryption (HE) 让用户只能生成 encrypted randomness，并利用 deterministic BGV ciphertexts 让服务器重算 HE computation 来验证结果。

主要结论是：`Vεrity-Auth` 在无 drop-out 时完全消除 poisoning attack，只剩 RR 固有噪声误差；`Vεrity` 在无 authorized input 时把攻击能力限制到 input tampering 级别；`Vεrity-Auth+` 通过 encrypted randomness 进一步限制 drop-out attack（来源：Table 1）。性能上，`Vεrity-Auth` 很实用：生成 verifiable RR bit 的用户侧 ZKP 约 `5.22-15.33 ms`，server 验证 ZKP 约 `0.90-2.26 ms`，取决于 `k=2..6`（来源：Table 2）。`Vεrity` 则显著更重：`k=6` 时 setup 约 `2535s`，user online time `1429.16s`，server online time `1477.75s`，但可利用 SIMD 一次生成最多 `2^13` 个 Bernoulli bits（来源：Table 3；正文，Section 9.2）。

## 1. Introduction

论文指出，LDP 让用户本地随机化敏感输入，server 只做后处理，因此 server 需求低且隐私强；但 LDP 的效用来自“弱信号在聚合后可被放大”，同一性质也使 poisoning attack 更危险。恶意用户不仅能伪造 input，还能在控制客户端 randomizer 时直接伪造 randomized response，导致比非私有统计更严重的 aggregate distortion。

作者聚焦 binary `Randomized Response (RR)`，因为 RR 是基本且广泛使用的非交互式 LDP 机制。设计目标是保留 RR 的 one-shot contribution：用户无需在线交互，只提交一次 response 与证明。

论文区分两种输入设置。第一种是有 authorized input：例如 COVID-19 test result、digital ID、Privacy Sandbox conversion bit，第三方知道 bit 的 ground truth，但 payload 只有用户知道。`Vεrity-Auth` 用 authorizer 签名输入，并让用户用 ZKP 证明 noisy bit 来自 signed input 和正确 PRF randomness。第二种是无 authorized input：用户自己生成输入，单纯验证 randomness 不够，因为用户可在看到 randomness 后选择 input。`Vεrity` 因此把 randomness 保持为 encrypted，并让用户在 HE 下计算 RR（来源：正文，Section 1）。

贡献方面，`Vεrity-Auth` 的 input authorization 用户侧耗时 `4.67ms`、authorizer `2.05ms`；从 `3` 个 pseudorandom bits 生成 verifiable RR bit 时，用户生成 ZKP `8.37ms`，proof `1.19KB`，server 验证 ZKP 和 signature `3.54ms`，并比并发工作快 `100×`（来源：正文，Section 1；Table 2）。`Vεrity` 的 user 和 server 分别约 `1424s`、`1473s` 来生成和验证一个 HE-based verifiable RR bit，作者认为 generic ZKP-over-HE 方案当前不可行（来源：正文，Section 1；Section 9.2）。

## 2. Background

### 2.1 Local Differential Privacy

论文采用 local DP model：一组 users 各自本地运行随机机制，server 不可信。ε-LDP 要求任意两个输入 `x,x'` 和输出 `y` 的概率比不超过 `e^ε`。RR 以概率 `ρ = 1/(1+e^ε)` 翻转 bit，并满足 ε-LDP（来源：正文，Section 2.1）。

### 2.2 Cryptographic Primitives

论文使用 `Legendre PRF` 生成 binary pseudorandom bits，并说明其 evaluation 可用较小 arithmetic circuit 进行 ZKP 验证。它还使用 Fiat-Shamir 后的 Schnorr/Bulletproofs 作为 Non-Interactive Zero Knowledge Argument of Knowledge，用 Pedersen Commitment 绑定值，用 `EQS Blind Signature` 实现 authorizer 对 blind message 的签名，以及 `(2,2) threshold leveled Homomorphic Encryption` 支持 deterministic `HE.Eval`、partial decryption 与 ciphertext verification（来源：正文，Section 2.2）。

## 3. Problem Overview

### 3.1 Problem Setting

无 authorized input 时，每个用户持有 private bit `xi`，报告 `yi = RRρ(xi)`，server 估计 sum。该设置对应 `Vεrity`。

有 authorized input 时，第三方 authorizer 持有 ground-truth bit `xiA`，用户还持有 payload，并向 server 报告 `(yi, payloadi)`。authorizer 不知道 payload，server 目标可看成按 payload bucket 的 histogram；论文为简化分析聚焦 aggregate estimate。COVID exposure notification 和 Privacy Sandbox conversion reporting 是主要例子（来源：正文，Section 3.1）。

论文明确不处理 payload 的 privacy 或 authenticity，用户可自由选择 payload；目标只是在 binary RR 下验证 LDP mechanism 的正确性，并在 Appendix C 讨论 r-ary RR 扩展。

### 3.2 Security Model

威胁模型包含 malicious users、malicious server 和 malicious authorizer。恶意用户可任意偏离协议并串谋；server 可试图恢复输入；在 authorized input 场景中 authorizer 也可能恶意，且 server 与 authorizer 可串谋。

论文将 poisoning 分成两类：`Input Tampering` 是用户伪造输入后诚实运行 RR；`Randomizer Tampering` 是用户直接伪造 RR 输出。后者是 LDP 特有问题，并能造成 `Õ(m(1+1/ε)+sqrt(n/ε))` 量级误差；若只允许 input tampering，则误差降为 `Õ(m+sqrt(n/ε))`（来源：正文，Section 3.2）。Figure 1 展示了两类 poisoning attack 的位置。

Table 1 总结不同防护组合下的鲁棒性：无隐私且 authorized input 时可完全消除 poisoning；普通 ε-LDP 若 randomness 不受约束会有 worst-case poisoning；`Vεrity` 对应 encrypted honest randomness，把无 authorized input 情况限制到 input tampering 级别；`Vεrity-Auth` 在无 drop-out 时只剩 RR 固有噪声；`Vεrity-Auth+` 在有 drop-out 时进一步限制攻击只能基于 input（来源：Table 1）。

## 4. Vεrity-Auth: With Authorized Input

### 4.1 Technical Intuition

`Vεrity-Auth` 面向有 ground truth 的 authorized input 场景，目标是同时防止 input tampering 和 randomizer tampering。协议分三阶段：authorizer 检查用户 input 并签名；用户用签名派生 randomness 并生成 noisy response；用户向 server 提交 response 和 ZKP，server 只接受可验证的结果（来源：Figure 2）。

关键设计要求有三点。第一是 unlinkability：authorizer 看到的 input authorization 消息不能与 server 看到的 `(yi, payloadi)` 关联，否则 server 和 authorizer 串谋会恢复 `(xi, payloadi)` join。第二是 non-interactivity：noise sampling 不能依赖交互。第三是 efficiency：ZKP 必须足够轻量，适合实际部署。

### 4.2 Workflow

Setup 阶段，authorizer 生成 EQS blind signature 参数；每个用户采样 Legendre PRF secret key `ski`，向 server 提交 commitment `com(ski)` 和 ZKPoK。

Input Authorization 阶段，用户向 authorizer 提交 blind message，其中包含 input bit commitment、token component、`ski` 和 payload 的 fingerprint。authorizer 验证 commitment 与 ground truth `xiA` 一致后签名。用户 unblind 并 re-randomize signature，得到后续 server 可验证但 authorizer 不可链接的 signature。协议还把 payload 和 secret key 绑定到 signed message，防止用户在看到 sampled noise 后选择 payload 或交换输入（来源：Figure 3；Appendix B）。

Noise Sampling 阶段，用户用 key `Ki = ski + τi` 评估 Legendre PRF，其中 `ski` 保护 server 不知道 noise，`τi` 来自 authorizer token，防止用户完全控制 key。为提高 ZKP 效率，论文把 Bernoulli flip probability 设成 `ρ = 1/2^k`，其中 `k = floor(log2(1+e^ε))`，这样 biased bit 可由 `k` 个 PRF bits 的乘积生成，避免昂贵 comparison circuit（来源：正文，Section 4.2；Appendix A）。

Verification 阶段，用户提交 `yi`、payload、signature、message、nonce 与 ZK proofs。server 验证三件事：PRF evaluation 正确、input bit 按 sampled noise 正确翻转、所用 input 是 authorizer 签过的 authorized input。Figure 3 给出了完整协议流程。

论文还讨论 practical retry：authorizer 可存储每个用户已签发 signature，重复请求时返回旧 signature，防止 malicious user 多次请求以筛选 randomness；也可用 Bloom filter 或 Cuckoo filter 降低状态开销，但会牺牲合法 retry（来源：正文，Section 4.2）。

## 5. Vεrity: Without Authorized Input

### 5.1 Technical Intuition

无 authorized input 时，恶意用户总能伪造 input，因此只能防止其利用 RR randomness 额外放大攻击。问题是：即使 randomness 诚实生成，只要用户能看到 noise，就可根据 noise 反向选择 input，使 response 达到想要的值。`Vεrity` 的核心是让用户只能生成 encrypted noise sample，而不能看到 plaintext noise（来源：正文，Section 5）。

用户在 HE 下 homomorphically evaluate PRF 和 RR bit。直观 ZKP 方案需要证明整个 HE computation 正确，但太昂贵。`Vεrity` 改为利用 BGV scheme 中 deterministic homomorphic ciphertexts：server 用同样 encrypted inputs 重算 `HE.Eval`，检查 ciphertext 是否完全一致，从而验证用户计算（来源：正文，Section 5.1）。

### 5.2 Workflow

Setup 阶段，server 和用户为每个用户联合生成 `(2,2) threshold HE` keys；双方分别采样 PRF key share `skFi,S` 与 `skFi,U`，加密后互相发送，并用 ZKP 证明 encryption 正确。双方还维护 counter `cnti`，用于每次 report 生成 fresh PRF key（来源：Figure 6）。

Noise Sampling 阶段，用户加密输入 `xi` 并证明 encryption 正确；使用 `Ki = skFi,S + skFi,U + cnti` 在 HE 下计算 RR response ciphertext `ctyi`。由于 threshold HE，用户只能 partial decrypt，不能单独恢复 `yi` 或 noise；用户还需证明 partial decryption 正确（来源：Figure 6）。

Verification 阶段，server 先验证 input encryption proof，再重算 `ct'yi = HE.Eval(...)`。若 `ctyi = ct'yi` 且 partial decryption proof 有效，server 生成自己的 decryption share 并 recover `yi`。这一设计把昂贵计算放到 server 侧重算，而不是要求用户证明完整 HE circuit（来源：Figure 6）。

## 6. Drop Out Attacks

论文指出，drop-out 在可验证 LDP 中很关键：当用户不能伪造 response 时，仍可能根据 sampled noise 选择不提交。对 `Vεrity-Auth`，恶意用户看到 plaintext noise 后可 selective drop out，例如真实 input 为 `1` 时，若 noise 会把它翻成 `0`，就选择退出。

作者提出 `Vεrity-Auth+`：把 `Vεrity` 的 encrypted randomness 与 `Vεrity-Auth` 的 input authorization 结合。用户证明 HE evaluation 使用的是 authorized input。这样 malicious user 最多只能基于 input 和公共参数 drop out，而不能基于 hidden randomness drop out（来源：正文，Section 6）。对 `Vεrity`，因为无 authorized input，用户本来就可任意改变 input，drop-out 不再提供额外优势。

## 7. Security Analysis

论文在 real-ideal world model 中分析 malicious security。Figure 4 是 `Vεrity-Auth` 的 ideal functionality：只对通过 authorizer 检查的输入运行 RR，并允许 corrupted user 在看到输出后 drop out。Figure 5 是 `Vεrity` 的 ideal functionality：对用户选择的 input 诚实运行 RR 并输出 response。

对 honest authorizer，Theorem 4 说明在 random oracle、PRF、Pedersen commitment 和 ZKP 假设下，`Vεrity-Auth` 实现 Figure 4 的 ideal functionality。对 corrupted authorizer，Theorem 5 说明即使 authorizer、server 和部分用户串谋，blind signature 和 shuffled submission 仍保护 honest user 的 `(xi, payloadi)` join unlinkability（来源：正文，Section 7）。

对 `Vεrity`，Theorem 6 说明在 ZKP、PRF 和 semantically secure HE 假设下，协议实现 Figure 5 的 malicious security：randomness 被加密，且 ciphertext 必须来自固定 HE functionality 的 deterministic evaluation，因此 adversary 不能基于 randomness 改 input（来源：正文，Section 7）。

## 8. Robustness Analysis

有 authorized input 且无 drop-out 时，`Vεrity-Auth` 同时防止 input tampering 和 randomizer tampering，因此 poisoning 被完全阻止，只剩 RR 为满足 LDP 带来的固有 `Theta(sqrt(n/ε))` 误差（来源：正文，Section 8；Table 1）。

有 drop-out 时，`Vεrity-Auth` 仍允许恶意用户基于 sampled noise 退出，因此 worst-case attack 只能以 RR 产生特定 noisy outputs 的概率发生。论文给出概率界，并指出相比无 verifiability 时可任意伪造所有 malicious responses，攻击成功概率显著降低（来源：正文，Section 8）。

`Vεrity-Auth+` 通过 encrypted noise 让 adversary 只能基于 authorized input drop out，误差界为 `Õ(q+sqrt((n-m)/ε))`，其中 `q` 是 malicious users 的 authorized input 之和（来源：正文，Section 8；Table 1）。无 authorized input 时，`Vεrity` 的误差界为 `Õ(m+sqrt(n/ε))`，即退化到 input poisoning attack 的水平，这是该设置下能达到的目标（来源：正文，Section 8；Table 1）。

## 9. Implementation and Evaluation

实验在 `Intel Ice Lake CPU 2.6GHz`、`AVX512` 上运行。Legendre PRF 按 modular exponentiation 形式实现（来源：正文，Section 9）。

### 9.1 Vεrity-Auth

实现使用 `120-bit Legendre PRF modulus`，EQS signature 基于 `Tate Pairing over curveFp254BNb`，ZKP 用 `Bulletproofs`。作者报告 Table 2 中 `100` 次运行的平均值（来源：正文，Section 9.1；Table 2）。

主要性能结果：setup 每方小于 `1ms`；input authorization 中 user 总计低于 `5ms`，authorizer `2.05ms`；noise sampling 中生成 ZK proof 是最贵步骤，`k=2..6` 时 user prover cost 为 `5.22ms` 到 `15.33ms`，proof size `1.02KB` 到 `1.56KB`；server verify ZK proofs 为 `0.90ms` 到 `2.26ms`，verify signature `2.16ms`（来源：Table 2）。通信开销也较低：authorizer `2.3KB`，user 不超过 `5.02KB`，server 不超过 `3.58KB`（来源：正文，Section 9.1）。

baseline 是 Bontekoe et al. 的并发工作；其报告单个 verifiable RR instance 用户耗时 `1.31s`，比 `Vεrity-Auth` 慢 `100×`，且威胁模型较弱（来源：正文，Section 9.1）。

### 9.2 Vεrity

实现基于 `BGV leveled HE` 和 `OpenFHE`，ZKP 仍使用 `Bulletproofs`。参数包括 `40-bit Legendre PRF modulus`、RLWE ring degree `2^17`、ciphertext modulus `3104 bits`、discrete Gaussian parameter `3.2`，约提供 `146 bits` classical security，并支持最多 `8` 个 PRF bits 相乘得到 Bernoulli bits（来源：正文，Section 9.2）。

Table 3 显示 `Vεrity` 成本远高于 `Vεrity-Auth`。以 `k=6, ε=4.2` 为例，HE key generation 为 `35.16s / 9476MB`，sample and encrypt PRF key share 为 `0.93s / 82MB`，生成 encryption ZKPoK 为 `1216.23s / 3.17KB`，验证该 ZKPoK 为 `1282.32s`；user 侧 homomorphic evaluation 为 `78.17s / 4.03MB`，partial decryption `0.26s / 2.02MB`，partial decryption ZKPoK `133.57s / 1.76KB`；server 重算 homomorphic evaluation `78.17s`，验证 partial decryption ZKPoK `117.0s`（来源：Table 3）。

总体上，`k=6` 时 server 和 user setup 都约 `2535s`，user online time `1429.16s`，server online time `1477.75s`；但 HE 的 SIMD 能在同样 online time 内生成最多 `2^13` 个 Bernoulli bits（来源：正文，Section 9.2）。作者还说明，直接用 ZKP 证明 HE evaluation 的 baseline 即使只证明一个小参数下的 naive homomorphic multiplication 和 modulus switching 也需要 `433s`，且这些参数不足以支持本文 circuit，因此 generic ZKP approach 实际不可行（来源：正文，Section 9.2）。

## 10. Related Work

论文强调其区别在于：`Vεrity` 是第一个在无 authorized input 场景中通过 encrypted randomness 提供 strongest protection 的 non-interactive protocol；同时本文首次显式分析 verifiable DP 中的 drop-out attacks（来源：正文，Section 10）。

已有 verifiable RR 工作多为 interactive；部分 work 处理 Binomial mechanism 或 human-centric physical envelope。authorized input 相关工作要么不提供 unlinkability，要么需要 interaction。最接近的是 Bontekoe et al.，但其假设 authorizer 和 server 不串谋，协议要么 interactive、要么只支持固定数量 reports，且成本高约 `100×`（来源：正文，Section 10；Section 9.1）。

## 11. Ethical Considerations

论文按 ICT research ethics 框架识别 stakeholders：`Data Owners`、`Data Subjects` 和 `Analytics Users`。作者认为 `Vεrity-Auth` 与 `Vεrity` 支持 Respect for Persons，因为用户在本地执行 DP 处理，不必信任中心化 server；也支持 Beneficence，因为它允许在保护 individual data 的同时计算 population-level aggregate insights（来源：正文，Section 11）。

潜在风险是系统可能被错误选择 privacy parameters 后仍宣称保护隐私。作者建议通过 privacy policies 和 auditing mechanisms 缓解。论文实验使用 synthesized data，不涉及真实用户数据（来源：正文，Section 11）。

## 12. Open Science

作者开源了 `Vεrity-Auth` 和 `Vεrity` 的实现，Apache 2.0 license，可复现实验。代码分为 `verity-auth` 和 `verity` 两个目录：前者包含 EQS-based blind signature、Legendre PRF、ZK proof of PRF/RR computation；后者包含 BGV-based leveled HE、homomorphic Legendre PRF，以及 HE encryption / partial decryption 的 Bulletproofs-based ZKP（来源：正文，Section 12）。

## Appendix A. Probability of flipping in RRρ

由于协议为了 ZKP efficiency 只支持 `ρ = 1/2^k`，作者对目标 ε 选择满足 `1/2^k <= 1/(1+e^ε)` 的最大 `k`，即 `k = floor(log2(1+e^ε))`。这会得到保守的 effective privacy parameter `ε' = ln(2^k - 1)`。例如目标 `ε=5` 时取 `k=7`，effective `ε'≈4.84`；Table 2 和 Table 3 报告的是由 `k` 诱导的 exact `ε'`（来源：Appendix A）。

## Appendix B. Input Swapping Attack

Appendix B 解释为什么要把 secret key 绑定到 signed message。两个 malicious users 若输入分别为 `0` 和 `1`，并在看到 noise 后交换 message/signature，就可能让二者都报告想要的值。由于 blind signature 本身提供 unlinkability，如果不额外绑定 key 与 message，就会允许这种 randomness-dependent swapping。`Vεrity-Auth` 通过在签名消息中绑定 `ski` fingerprint 防止该攻击（来源：Appendix B）。

## Appendix C. Extension to r-ary RR

Appendix C 说明如何把协议扩展到 `r-ary RR`。当输入域大小为 `r` 时，ε-DP RR 以概率至多 `pr,ε = (e^ε-1)/(e^ε-1+r)` 输出真实输入，否则输出均匀随机值。若 `r=2^m`，可用额外 PRF bits 生成随机输出的 binary representation，并用 ZKP 证明每个 output bit 的正确性。若 `r` 不是 2 的幂，则选择 `m` 和最大整数 `a` 使 `2^m >= ar`，把输入随机映射到对应区间后编码。Lemma 11 说明该机制实现 ε-LDP r-ary randomized response，除非以至多 `1-ar2^{-m}` 的概率输出与输入独立（来源：Appendix C）。