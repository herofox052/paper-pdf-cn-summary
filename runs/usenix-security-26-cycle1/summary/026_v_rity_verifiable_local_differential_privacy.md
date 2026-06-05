## 总体概括

这篇文章的大致领域是 Local Differential Privacy (LDP)、verifiable randomized response 和抗 poisoning attacks 的密码协议设计。它要解决的问题是：LDP 中用户本地随机化带来隐私，但恶意用户一旦能篡改 randomizer 的输出，就能比普通 input poisoning 更强地扭曲聚合统计，误差可被 LDP 去偏放大约 `1/ε` 倍（来源：正文，Section 1；Table 1）。

作者提出两个非交互式方案：`Vεrity-Auth` 面向存在 third-party authorizer/ground truth 的输入场景，用 blind signature、Legendre PRF 和 ZKP 验证用户确实对 authorized input 执行 RR；`Vεrity` 面向没有 authorized input 的更难场景，用 threshold homomorphic encryption (HE) 让用户只能在加密状态下生成随机噪声，从而不能根据噪声反向选择输入。核心目标是保留 RR 的 one-shot/non-interactive 上报特性（来源：正文，Section 1）。

主要结果是：`Vεrity-Auth` 在无 drop-out 时完全阻止 poisoning attacks，剩余误差仅为 RR 噪声导致的 `Θ(√(n/ε))`；有 drop-out 时仍显著限制攻击成功概率；`Vεrity` 在无 authorized input 时把攻击能力限制到 input tampering 级别，即误差 `Õ(m + √(n/ε))`（来源：Table 1；正文，Section 8）。性能上，`Vεrity-Auth` 很实用：当 `k=3, ε=2` 时，用户生成 ZK proof 需 `8.37ms`、proof 大小 `1.19KB`，服务器验证 ZK proof 需 `1.38ms`，验证 signature 需 `2.16ms`（来源：Table 2）。`Vεrity` 由于 HE 和 ZKP 成本很高，`k=6` 时 setup 约 `2535s`，用户 online time `1429.16s`，服务器 online time `1477.75s`，但可借助 SIMD 一次生成最多 `2^13` 个 Bernoulli bits（来源：Table 3；正文，Section 9.2）。

## 1. Introduction

论文首先说明 LDP 的基本矛盾：用户本地随机化保护个体隐私，服务器只做后处理；但聚合统计之所以仍有 utility，是因为许多弱信号被放大提取。这种“放大”也使 malicious users 可以通过 poisoning private reports 显著扭曲最终估计。

作者区分两类攻击：`input tampering` 是恶意用户谎报原始输入，在非隐私系统中也存在；`randomizer tampering` 是 LDP 特有的，因为用户可以绕过或篡改本地 randomizer，直接提交偏置后的 response。论文的安全目标不是阻止用户永远说谎，而是阻止他们利用 RR randomness 引入额外偏差，使输出分布等同于对用户输入诚实执行 RR（来源：正文，Section 1）。

论文提出两种方案。`Vεrity-Auth` 处理输入可被第三方认证的场景，例如 COVID-19 检测状态由医院掌握、digital ID 证明年龄、Privacy Sandbox 中 advertiser 知道 conversion bit。它要求用户拿到对输入的 blind signature，再用 ZKP 证明 noisy bit 是由 authorized input 和正确 PRF randomness 生成。`Vεrity` 处理用户自生成输入、没有 ground truth 的场景：仅验证随机性还不够，因为用户可先看噪声再改输入；因此它把 randomness 保持在加密状态，并让用户在 HE 下生成 RR bit（来源：正文，Section 1）。

## 2. Background

### 2.1 Local Differential Privacy

论文采用 local DP 模型：每个用户本地持有私有输入，服务器不可信。机制 `M` 满足 `ε-LDP`，如果对任意输入 `x, x'` 和任意输出 `y`，都有 `Pr[M(x)=y] ≤ e^ε Pr[M(x')=y]`。本文聚焦二元 `Randomized Response (RRρ)`，输入 bit `b∈{0,1}` 以概率 `ρ = 1/(1+e^ε)` 被翻转；该机制满足 `ε-LDP`（来源：正文，Section 2.1）。

### 2.2 Cryptographic Primitives

论文使用的主要密码工具包括：`Legendre PRF`，其输出为单 bit，适合在 ZKP 中证明；`Schnorr protocols` 和 `Bulletproofs` 经 Fiat-Shamir 转换得到 non-interactive ZK argument；`Pedersen Commitment` 用于隐藏并绑定输入或 secret；`EQS Blind Signature` 用于让 authorizer 对用户输入签名但无法链接后续提交；以及 `(2,2) threshold leveled HE`，要求 `HE.Eval` deterministic，以便服务器重算同一 homomorphic computation 并比较 ciphertext（来源：正文，Section 2.2）。

## 3. Problem Overview

### 3.1 Problem Setting

无 authorized input 时，每个用户 `Ui` 持有私有 bit `xi`，向服务器提交 `yi=RRρ(xi)`，服务器计算无偏估计 `ŝ = 1/(1-2ρ)(∑yi - ρn)`。这是 `Vεrity` 的设置。

有 authorized input 时，第三方 authorizer `A` 持有 ground-truth bit `xiA`，用户还持有 authorizer 不知道的 `payloadi`，并向服务器报告 `(yi, payloadi)`。服务器可按 payload 做 histogram；论文为简化用 aggregate `ŝ` 分析，指出 histogram 的 `ℓ1` error 渐近受 aggregate error 约束。关键隐私点是 authorizer 知道 bit，服务器看到 payload，但二者即使 collude 也不应恢复 `(xi, payloadi)` 的 join（来源：正文，Section 3.1）。

Table 1 总结不同防护条件下的 poisoning error：无隐私时，若无 authorized input，误差来自 `m` 个恶意输入；有 authorized input 则可消除 input tampering。LDP 下若 randomizer 可篡改，误差可达 `Õ(m(1+1/ε)+√(n/ε))`；若 randomness 被加密并强制诚实，`Vεrity` 可将其降到 `Õ(m+√(n/ε))`；`Vεrity-Auth` 在无 drop-out 时只剩 `Θ(√(n/ε))`（来源：Table 1）。

### 3.2 Security Model

威胁模型包含 malicious users、malicious server，以及有 authorized input 时的 malicious authorizer。恶意用户可任意偏离协议、collude、提交 poisoned response 或 drop out；服务器可试图恢复输入；authorizer 可试图破坏用户隐私，且服务器与 authorizer 可 collude（来源：正文，Section 3.2）。

Figure 1 将 poisoning attacks 分成 `Input Tampering` 和 `Randomizer Tampering`。论文引用已有结论：`m` 个 malicious users 若能 randomizer tampering，可造成 `Õ(m(1+1/ε)+√(n/ε))` 误差；若仅能 input tampering，则为 `Õ(m+√(n/ε))`，说明 LDP randomizer 被篡改会显著放大攻击（来源：Figure 1；正文，Section 3.2）。

## 4. Vεrity-Auth: With Authorized Input

### 4.1 Technical Intuition

`Vεrity-Auth` 用三阶段流程解决 authorized input 下的 verifiable RR（来源：Figure 2）。第一阶段，authorizer 检查用户提交的 input commitment 是否与 ground truth 一致，并签发 blind signature；第二阶段，用户基于 signature 派生 token，与自己的 PRF secret 共同形成 randomness key；第三阶段，用户向服务器提交 noisy response、payload、signature 和 ZK proofs，服务器验证 response 是否由 authorized input 和正确 RR 计算得到。

该设计有三个关键要求。第一是 `Unlinkability`：authorizer 的签名交互与服务器看到的 `(yi,payloadi)` 不能被链接，否则 colluding authorizer/server 会恢复 join。第二是 `Non-Interactivity`：噪声采样不能依赖交互，否则破坏 RR 的 one-shot 优势。第三是 `Efficiency`：ZKP 必须围绕 ZKP-friendly 的 Legendre PRF 和算术化 RR 设计（来源：正文，Section 4.1）。

### 4.2 Workflow

Setup phase 中，authorizer 生成 EQS blind signature 参数；每个用户采样 Legendre PRF secret key `ski`，向服务器提交 commitment `com(ski)` 和 ZKPoK（来源：Figure 3）。

Input authorization phase 中，用户把 input bit、payload fingerprint、secret-key commitment fingerprint 等组织成长度为 5 的 blinded message，并提交 ZK proofs 证明 message 格式正确。authorizer 检查 committed bit 是否等于 ground truth `xiA`，若通过则返回 blind signature。用户 unblind 并 re-randomize 得到 `σ'i`，同时从签名组件派生 token `τi`。payload 和 secret key 在此阶段被绑定，目的是防止用户先观察噪声再选择 payload 或与其他恶意用户交换输入（来源：Figure 3；正文，Section 4.2）。

Noise sampling phase 中，用户设置 `k=⌊log2(1+e^ε)⌋`，用 `Ki = ski + τi` 作为 Legendre PRF key，生成 `k` 个 uniform PRF bits。为避免 ZKP 中昂贵的 comparison，论文选择翻转概率为 `ρ=1/2^k`，用 `bρ,i=∏j bij` 得到 Bernoulli sample，再计算 `yi = bρ,i(1-xi)+(1-bρ,i)xi`（来源：Figure 3；正文，Section 4.2）。

Verification phase 中，用户提交 `yi, payloadi, πi, M'i, σ'i, γi`。服务器验证：PRF evaluations 正确、RR bit flipping 正确、签名确实来自 authorizer、message 中 payload 和 secret-key commitment 匹配 setup。这样既防止 randomizer tampering，也防止 input tampering，同时通过 blind signature 和 re-randomization 保持 unlinkability（来源：Figure 3）。

## 5. Vεrity: Without Authorized Input

### 5.1 Technical Intuition

无 authorized input 时，用户可以自由谎报输入，因此系统最多只能把攻击限制为 input tampering。难点是：如果 honest randomness 明文暴露，恶意用户可以根据噪声反向选择输入，例如想报告 1 时，若噪声会翻转就设输入为 0，否则设输入为 1。`Vεrity` 的关键思想是让用户只能生成 encrypted noise sample，不能看到噪声，从而不能做 randomness-dependent input selection（来源：正文，Section 5.1）。

`Vεrity` 使用 `(2,2) threshold HE`，PRF key 由服务器和用户各持一份 share，用户在 HE 下 homomorphically evaluate PRF 和 RR。验证不采用通用 ZKP 证明整段 HE computation，因为成本极高；它利用 BGV 中 deterministic `HE.Eval` 的性质，让服务器用相同 encrypted inputs 重算，若 ciphertext 完全一致则接受（来源：正文，Section 5.1）。

### 5.2 Workflow

Setup phase 中，服务器和用户共同生成 threshold HE keys。服务器采样 PRF key share `skF_i,S`，用户采样 `skF_i,U`，双方分别加密自己的 share 并提供 encryption correctness ZK proof。双方还初始化 counter `cnti=0`，用于每次报告生成 fresh key（来源：Figure 6）。

Noise sampling phase 中，用户加密输入 `xi` 并证明其为 bit；随后设置 PRF key 为 `skF_i,S + skF_i,U + cnti`，在 HE 下计算 RR response ciphertext `ctyi`。用户只能 partial decrypt `ctyi`，并提交 partial decryption correctness ZK proof，因此无法单独看到噪声或最终 `yi`（来源：Figure 6）。

Verification phase 中，服务器先验证 input encryption proof，再重算 `ct'yi = HE.Eval(...)`，要求 `ctyi = ct'yi`。如果 ciphertext 匹配且 partial decryption proof 有效，服务器生成自己的 decryption share，与用户 share 合并恢复 `yi`。这一流程把验证 HE computation 的负担转化为服务器重算 deterministic ciphertext（来源：Figure 6）。

## 6. Drop Out Attacks

论文专门分析 drop-out attacks。对 `Vεrity-Auth`，即使 input 和 RR computation 都可验证，恶意用户仍可能在看到明文 noise 后选择 drop out，例如真实输入为 1、噪声会翻转成 0 时拒绝提交。作者指出这是 verifiable LDP 中此前较少被明确分析的问题（来源：正文，Section 6）。

为抵抗基于噪声的 drop-out，论文提出组合方案 `Vεrity-Auth+`：在 `Vεrity` 的 encrypted-noise 框架中加入 `Vεrity-Auth` 的 input authorization，并让 HE 下计算绑定 authorized input。这样 malicious user 最多只能按输入本身 drop out，不能按 sampled randomness drop out。无 authorized input 的 `Vεrity` 中，因为用户本来可任意改输入，drop out 不提供额外优势（来源：正文，Section 6；Table 1）。

## 7. Security Analysis

安全证明采用 real-ideal world security model。Figure 4 给出 `Vεrity-Auth` 的 ideal functionality：只接受与 authorizer ground truth 匹配的输入，对每个用户诚实采样 RR noise，并允许 corrupt user 在看到输出后 drop out。Figure 5 给出 `Vεrity` 的 ideal functionality：对用户选择的输入诚实执行 RR 并输出 response（来源：Figure 4；Figure 5）。

对 honest authorizer，Theorem 4 说明在 random oracle、PRF、Pedersen commitment 和 ZKP 假设下，`Vεrity-Auth` 实现 Figure 4 的 ideal functionality。对 corrupted authorizer，Theorem 5 说明即使 authorizer、server 和部分用户 collude，blind signature 和 shuffled submission 仍能保护 honest users 的 `(xi,payloadi)` join unlinkability。对 `Vεrity`，Theorem 6 说明在 ZKP、PRF 和 semantically secure HE 假设下，协议以 malicious security 实现 Figure 5 的 ideal functionality（来源：正文，Section 7）。

## 8. Robustness Analysis

有 authorized input 且无 drop-out 时，Lemma 7 证明 `Vεrity-Auth` 的估计 `ŝ` 只有 `Θ(√(n/ε))` 的 `ℓ1 error`，与 malicious users 数量无关，因为 input tampering 和 randomizer tampering 都被阻止（来源：正文，Section 8；Table 1）。

有 authorized input 但允许 drop-out 时，Lemma 8 说明 malicious users 可按 sampled randomness drop out，因此仍可能以较低概率实现 worst-case error；最坏误差形式为 `Õ(m(1+1/ε)+√(n/ε))`，但成功概率受 malicious users 的 authorized inputs 总和 `q` 与 RR randomness 控制（来源：正文，Section 8；Table 1）。

`Vεrity-Auth+` 中，由于噪声被加密，drop-out 只能依赖输入，Lemma 9 给出误差 `Õ(q+√((n-m)/ε))`，其中 `q=∑ xi` over malicious users。无 authorized input 的 `Vεrity` 中，Lemma 10 给出误差 `Õ(m+√(n/ε))`，与纯 input poisoning 的能力一致（来源：正文，Section 8；Table 1）。

## 9. Implementation and Evaluation

论文在支持 AVX512 的 `2.6GHz Intel Ice Lake CPU` 上 benchmark 两个协议，并把 Legendre PRF 实现为模指数形式。`Vεrity-Auth` 的 Table 2 报告 `100` 次运行均值（来源：正文，Section 9；Table 2）。

### 9.1 Vεrity-Auth

实现上，`Vεrity-Auth` 使用 `120-bit Legendre PRF modulus`，EQS signature 基于 `Tate Pairing over curveFp254BNb`，ZKP 用 `Bulletproofs`。由于 `Bulletproofs` 可直接作用于 committed inputs，作者把部分 consistency proof 合并进 RR proof，并将 `comski` 的 ZKPoK 移到 setup phase（来源：正文，Section 9.1）。

性能上，setup 中 authorizer 生成参数为 `0.48ms / 0.86KB`，用户生成 `ski` 的 ZKPoK 为 `0.35ms / 0.38KB`，服务器验证为 `0.60ms`。Input authorization 中，用户生成 sign request 为 `1.62ms / 1.12KB`，authorizer 验证并签发为 `2.05ms / 0.32KB`，用户 unblind 为 `3.05ms`（来源：Table 2）。

Noise sampling 和 verification 随 `k` 增长：`k=2,3,4,5,6` 分别对应 `ε=1.1,2,2.8,3.5,4.2`。用户生成 PRF/RR ZK proof 的时间从 `5.22ms` 增至 `15.33ms`，proof 大小从 `1.02KB` 增至 `1.56KB`；服务器验证 ZK proof 从 `0.90ms` 增至 `2.26ms`，验证 signature 固定为 `2.16ms`（来源：Table 2）。论文还指出相较 concurrent work Bontekoe et al.，单次 verifiable RR 的用户开销从 `1.31s` 降到毫秒级，约 `100×` 更快（来源：正文，Section 9.1）。

### 9.2 Vεrity

`Vεrity` 使用基于 `BGV leveled HE` 的 `(2,2)-threshold HE`，实现基于 `OpenFHE`，ZK proofs 仍使用 `Bulletproofs`。参数包括 `40-bit Legendre PRF modulus`、RLWE ring degree `2^17`、ciphertext modulus `3104 bits`、Gaussian parameter `3.2`，约提供 `146 bits` classical security，并支持最多 `8` 个 PRF bits 的 Bernoulli bit product（来源：正文，Section 9.2）。

Table 3 显示 `Vεrity` 成本很高。HE key generation 在 `k=2,4,6` 时分别为 `21.41s / 9126.88MB`、`28.31s / 9301.44MB`、`35.16s / 9476MB`。每方生成 encryption ZKPoK 需 `1216.23s / 3.17KB`，验证需 `1282.32s`。用户 homomorphic evaluation 在 `k=2,4,6` 时分别为 `69.48s`、`73.45s`、`78.17s`；partial decryption 为 `0.26s / 2.02MB`，partial decryption ZKPoK 为 `133.57s / 1.76KB`（来源：Table 3）。

对 `k=6`，服务器和用户 setup phase 都约 `2535s`，用户 online time 为 `1429.16s`，服务器 online time 为 `1477.75s`。论文强调，虽然单次成本高，但可用 HE 的 SIMD-style parallelism 在相同 online time 内生成最多 `2^13` 个 Bernoulli bits，并可 batch 验证多个客户端 proof（来源：正文，Section 9.2）。作为 baseline，直接用 ZKP 证明 homomorphic evaluation 即使只证明小参数下一个 naive homomorphic multiplication 加 modulus switching 也需 `433s`，且这些参数不足以支持本文电路，因此通用 ZKP 路线被认为 practically infeasible（来源：正文，Section 9.2）。

## 10. Related Work

论文指出，与已有 verifiable RR 或 distributed DP noise generation 工作相比，本文的共同差异是：`Vεrity` 是第一个在无 authorized input 时通过 encrypted randomness 提供最强保护的 non-interactive protocol；同时本文首次明确分析 verifiable DP 中的 drop-out attacks（来源：正文，Section 10）。

已有 verifiable RR 工作多为 interactive；一些 authorized input 方案要么缺少 unlinkability，要么需要交互。最接近的是 Bontekoe et al. 的 concurrent work，但其 threat model 假设 authorizer 和 server 不 collude，协议要么 interactive，要么支持固定数量 reports 且成本更高；本文 `Vεrity-Auth` 性能约快 `100×`（来源：正文，Section 10；Section 9.1）。

## 11. Ethical Considerations

论文按 Menlo Report 和安全研究伦理框架讨论 stakeholders：`Data Owners` 是持有并上报 private bits 的用户，`Data Subjects` 是输入所对应的个体，`Analytics Users` 是使用聚合统计的组织或公众（来源：正文，Section 11）。

在 `Respect for Persons` 方面，`Vεrity-Auth` 和 `Vεrity` 通过 LDP 让用户在本地强制隐私保护，而不依赖中心化服务器。在 `Beneficence` 方面，协议支持大规模人群统计，同时降低个体泄露风险。潜在风险是部署者使用不合适的 privacy parameters 却声称保护隐私；作者认为应通过 privacy policies 和 auditing mechanisms 缓解（来源：正文，Section 11）。

## 12. Open Science

作者表示 `Vεrity-Auth` 和 `Vεrity` 的实现以 `Apache 2.0` license 公开，实验可用源码复现。代码分为 `verity-auth` 和 `verity` 两个目录：前者包含 EQS-based blind signature、Legendre PRF、PRF/RR ZK proof；后者包含 BGV-based leveled HE、HE encryption correctness ZK proof 和 partial decryption ZK proof（来源：正文，Section 12）。

## Appendix A. Probability of flipping in RRρ

附录 A 解释为什么协议把 RR 翻转概率限制为 `ρ=1/2^k`。标准 RR 为满足 `ε-LDP` 需要 `ρ=1/(1+e^ε)`，但为了 ZKP 友好，论文选择最大 `k` 使 `1/2^k ≤ 1/(1+e^ε)`，即 `k=⌊log2(1+e^ε)⌋`。这会得到保守的 effective privacy parameter `ε'=ln(2^k-1)`；例如目标 `ε=5` 时选择 `k=7`，effective `ε'≈4.84`。Table 2 和 Table 3 中报告的是由 `k` 诱导的 exact `ε'`（来源：Appendix A）。

## Appendix B. Input Swapping Attack

附录 B 用两个 malicious users 说明为什么 `Vεrity-Auth` 必须把 secret key 绑定到 signed message。若 `U1` 输入 `0`、`U2` 输入 `1`，二者都想报告 `1`；当 honest noise 使二者都将报告 `0` 时，他们可交换 message/signature pair，使最终都报告 `1`。这种 randomness-dependent attack 利用了 signature unlinkability；把 secret key 绑定到 message 后，用户在观察 randomness 前就被固定到其提交输入，从而阻止该攻击（来源：Appendix B）。

## Appendix C. Extension to r-ary RR

附录 C 说明协议可扩展到 `r-ary RR`。当输入域大小为 `r` 时，`ε-DP RR` 以概率至多 `pr,ε=(e^ε-1)/(e^ε-1+r)` 输出真实输入，否则输出均匀随机值。若 `r=2^m`，协议直接用额外 PRF bits 生成随机输出的二进制编码，并用 ZKP 证明每一位计算正确；若 `r` 不是 2 的幂，选择 `m` 使 `2^m≥r`，并用区间编码把每个输入映射到多个二进制 encoding。Lemma 11 说明该机制实现 `ε-LDP r-ary randomized response`，但以至多 `1-ar2^{-m}` 的概率输出与输入独立（来源：Appendix C）。