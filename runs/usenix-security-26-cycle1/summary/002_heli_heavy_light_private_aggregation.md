## 总体概括

这篇文章的大致领域是 cryptographic private aggregation / privacy-preserving telemetry。它要解决的问题是：现有两方 private-aggregation 系统虽然能保护用户输入隐私，但要求两个 server 都对每轮参与 client 数量做线性工作，导致第二个独立基础设施提供方成本高、部署门槛高。

研究动机是降低第二方的持续运行成本，使计算能力有限但可信的组织也能为大量应用提供 private aggregation 服务。作者提出 Heli，一个 heavy-light two-server private aggregation 系统：application provider 运行计算量大的 aggregator / heavy server，独立组织运行轻量的 decryptor / light server。

核心方法是提出新的密码学原语 aggregation-only encryption。它允许 client 加密输入，aggregator 将大量 ciphertext 聚合为一个短 ciphertext，decryptor 只能解出按协议聚合后的结果，并能检测 aggregator 是否偏离聚合结构。Heli 使用 Diffie-Hellman-based key-homomorphic PRF 构造该原语，并结合 zero-knowledge proofs 处理 malicious clients。

重要成果包括：在聚合 10 million clients 的 32 个 boolean values、10% clients dropout 的端到端场景中，Heli 的 heavy server AWS aggregation cost 为 113 US cents，light server 为 0.000025 US cents；相比 Prio / Whisper，heavy server 最多贵 38×，但 light server 至少便宜 120,000×（来源：Figure 1，正文 Section 1）。在同一类部署中，light server 的每轮工作随 dropped-out clients 数量增长，而不是随总 client 数量增长（来源：Figure 4，Table 1）。

## 1 Introduction

论文从 private aggregation 的实际部署困境出发：Apple、Google、Mozilla 等曾在 privacy-friendly telemetry 中使用 private aggregation，但该技术并未广泛普及，尤其是 encrypted-messaging apps 等隐私敏感应用也很少部署。主要原因之一是传统 private aggregation 需要至少两个独立基础设施提供方，而且第二方每轮也要做与参与 clients 数量线性相关的 server-side 工作，这使得服务大量应用的成本和商业协商门槛较高（来源：正文，Section 1）。

Heli 的目标是把第二方成本降到足够低，使一个组织能够免费或低成本为大量应用提供 private-aggregation infrastructure。系统采用 asymmetric server workload：heavy server 做与 clients 数量线性相关的每轮工作，light server 在一次性 setup 后每轮只做 sublinear 甚至接近 constant work。作者设想 app developer 运行 heavy server，而 ISRG 这类 reputable but compute-limited provider 运行 light server（来源：正文，Section 1）。

论文指出 naive additively homomorphic encryption 不足以实现目标：malicious aggregator 可以只提交单个 client 的 ciphertext 给 decryptor，或跨轮混合 ciphertext，从而泄露个体输入。因此需要 aggregation-only encryption 约束 decryptor 只能成功解出合法聚合结果（来源：正文，Section 1）。

系统限制包括：Heli 的 heavy server 成本会随 measurement 数量和 bitwidth 增长而高于 Prio / Whisper；由于 heavy/light setting 无法使用 prior systems 的轻量 information-theoretic ZK 技术，Heli 使用更重的 zero-knowledge proofs；light server 仍需对每个新 client 做一次 setup，并且每轮工作随 offline clients 数量线性增长（来源：正文，Section 1）。

## 2 System overview

Heli 让 company / app developer 在不明文看到 client sensitive data 的情况下收集 telemetry aggregate。系统有两个 server：aggregator 是 heavy server，负责每轮聚合的大部分计算；decryptor 是 light server，只在 registration 阶段和每个 client 通信一次，之后可以支持无限多轮统计收集（来源：正文，Section 2）。

Clients 需要先通过某种 authentication strategy 映射到 globally unique identifier，例如 public key、Google account name 或 Apple identity infrastructure。Servers 还要约定接纳 client 的 policy，以及在有 clients offline 时是否继续聚合的 Proceed predicate（来源：正文，Section 2）。

Heli 支持的核心 aggregation function 是 private sums：函数形式为线性函数，client 输入需满足 Valid predicate。作者强调 private sums 可以通过已有技术组合出 average、variance 等常见统计（来源：正文，Section 2）。

### 2.1 Protocol flow

Heli 的部署流程分为 one-time client registration 和多轮 measurement collection。注册阶段，decryptor 为 client 生成 secret encryption key，并把 client identity list 发送给 aggregator；client 之后无需再与 decryptor 交互（来源：正文，Section 2.1）。

每轮协议如 Figure 2 所示：client 用自己的 encryption key、round identifier 和数据值生成 ciphertext 并发给 aggregator；aggregator 将收到的 ciphertexts 聚合为一个大小与 client 数量无关的 aggregate ciphertext；decryptor 用 secret key 解密，并验证 aggregator 是否行为正确（来源：Figure 2）。每轮中 clients 只与 aggregator 通信；decryptor 的每轮工作 sublinear in total clients，但与 offline clients 数量线性相关（来源：正文，Section 2.1）。

### 2.2 Security goals

Heli 的第一类安全目标是 client-input privacy against one malicious server：攻击者可以控制任一 server 和任意数量 clients，但不能同时控制两个 server。malicious server 的影响被限制为选择 corrupted clients 的输入，以及在系统配置允许范围内排除部分 honest clients；在 malicious server 场景下，Heli 不保证输出 correctness（来源：正文，Section 2.2）。

第二类目标是 security against malicious clients：如果两个 servers 正确执行协议，malicious clients 对输出的影响只能来自选择满足 Valid predicate 的输入。论文用 ideal functionality FHeli 形式化描述系统状态、Online 集合、Inputs、Proceed predicate 和每轮 aggregation 输出（来源：Figure 3）。

### 2.3 Homomorphic encryption is not enough

普通 homomorphic encryption 无法阻止 malicious aggregator 提交错误的 aggregate ciphertext。例如 aggregator 可以把 aggregate ciphertext 设为单个 client 的 ciphertext，使 decryptor 解出可能泄露单个用户输入的结果。它也不能自然防止跨 round replay / mix-and-match 攻击，即使每轮使用 fresh encryption keys，跨轮攻击也很难避免（来源：正文，Section 2.3）。

## 3 Background

论文依赖两个基础工具。第一个是 short-interval discrete logarithm：在输出 aggregate sum 有小上界时，decryptor 可以通过 bounded discrete-log decoding 恢复明文结果。作者提到 baby-step giant-step 可在约平方根时间内实现，带 preprocessing 可做到约三次方根量级；在本文应用中 bound 是 polylog(|G|)，因此可行（来源：正文，Section 3）。

第二个是 key-homomorphic PRF。论文使用 Naor-Pinkas-Reingold 的 Diffie-Hellman-based construction：在 DDH-hard cyclic group 中，定义 F(k, x) = H(x)^k，并在 random oracle model 下作为 key-homomorphic PRF 使用（来源：正文，Section 3）。

## 4 New tool: Aggregation-only encryption

Aggregation-only encryption 是 Heli 的核心新原语。它允许 n 个互不信任的 clients 各自用 encryption key 加密消息，aggregator 将 n 个 ciphertexts 聚合为一个 short aggregate ciphertext，decryptor 解出 f(m1, ..., mn)。如果有 dropout set D，decryptor 解出的结果等价于把 D 中 client 的输入替换为 default value 0 后再聚合（来源：正文，Section 4）。

安全目标是：即使 adversary 控制任意数量 clients，并控制 aggregator 或 decryptor 之一，也只能学到按协议聚合的输出；同一组 keys 可跨多轮使用，只要 round identifiers distinct（来源：正文，Section 4）。

### 4.1 Syntax

Aggregation-only encryption 包含四个算法：Gen 生成 decryptor secret key 和 per-client encryption keys；Enc 用 client key、round identifier 和 message 生成 ciphertext；Apply 用 function、drop-out set 和在线 client ciphertexts 生成 aggregate ciphertext；Dec 用 secret key、round identifier、drop-out set 和 aggregate ciphertext 输出 message 或 ⊥（来源：正文，Section 4.1）。

### 4.2 Definition of aggregation-only encryption

论文定义了 correctness、compactness 和 security。Correctness 要求对任意 dropout set，解密结果等于把 dropped-out clients 输入设为 default value 后的 f 输出。Compactness 要求 decryption time 是 security parameter 和 dropout set size 的固定多项式，并且 sublinear in n；这正是 light server 每轮成本不随总 client 数量线性增长的形式化条件（来源：正文，Section 4.2）。

Security 分别考虑 malicious aggregator 和 malicious decryptor。定义允许 parallel rounds：malicious aggregator 可一次看到所有 honest clients 在所有 rounds 的 ciphertexts；定义还允许 malicious decryptor 自己生成 client keys，说明部署中让 decryptor 负责 key generation 是安全的（来源：正文，Section 4.2）。

### 4.3 Construction

构造支持 Z_p 上小系数 linear functions。Key generation 中，decryptor 为每个 client 采样 PRF key ek_i，并计算 aggregate key k = Σ a_i · ek_i。Client encryption 使用 per-round mask R_i = F(ek_i, r)，输出 ct_i = R_i · g^{m_i}。Aggregator 对在线 clients 计算乘积 Π ct_i^{a_i}。Decryptor 根据 dropout set D 从 aggregate key 中减去 dropped-out clients 的 key contribution，计算 mask F(k', r)，再通过 bounded DLog 恢复 sum（来源：Construction 4.1）。

该构造的 decryption time 与 |D| 线性相关、与 n sublinear；最终 discrete-log bound 为 nB²。使用安全的 key-homomorphic PRF 时，构造对 malicious aggregator computationally secure，对 malicious decryptor unconditionally secure（来源：正文，Section 4.3）。

### 4.4 Handling longer data vectors

对于每个 client 持有 vector 的场景，例如浏览器收集 d 个 feature usage bits，Heli 可让 client 对不同 round identifiers 多次运行 Enc，并批量发送 ciphertexts，从而在一轮中聚合 ℓ 个 metrics（来源：正文，Section 4.4）。

### 4.5 Post-quantum security

当前具体构造依赖 Diffie-Hellman-style key-homomorphic PRF，不是 post-quantum。作者指出可参考 prior single-server aggregation 工作，用 lattice-based key-homomorphic PRF 替换，从而得到候选 post-quantum aggregation-only encryption，但正式 post-quantum security 留作 future work。一个细节是 lattice-based PRF 通常只有 approximate correctness，需要对输入 padding 并在解密时 rounding（来源：正文，Section 4.5）。

## 5 Heli system design

Heli 将 aggregation-only encryption 扩展为端到端系统，主要额外处理 unreliable clients：client 可能偏离协议、在轮次间 offline，或在 setup 后加入系统（来源：正文，Section 5）。

### 5.1 System parameters

Servers 需公开约定 aggregation function、Valid predicate、Proceed predicate、round identifiers、client authentication mechanism，以及 server public keys。论文重点描述 linear aggregation functions，Valid 至少检查输入是否位于允许范围，Proceed 根据在线 client 集合决定是否公开 aggregate statistic（来源：正文，Section 5.1）。

### 5.2 Protocol flow

Aggregator 对每个 time period 维护 client-uploaded ciphertext array。Decryptor 使用 PRF 生成 per-client encryption key ek_i = G(k_PRF, i)，从而无需逐个存储所有 client keys；同时计算 aggregate key（来源：正文，Section 5.2）。

Client registration 中，client 向 decryptor 认证身份，decryptor 发送 ek_i 给 client，并向 aggregator 发送 client index、identity 和对 ek_i 的 cryptographic commitment。提交阶段，client 发送 ciphertext 和 non-interactive zero-knowledge proof，证明 ciphertext 与 committed encryption key、round identifier 和满足 Valid 的输入一致。Aggregator 验证 proof，收集足够多 submissions 后计算 dropout set D；若 Proceed 允许，则运行 Apply 并把 (D, ct) 交给 decryptor。Decryptor 再检查 Proceed，运行 Dec 输出该轮 statistic 或 ⊥（来源：正文，Section 5.2）。

### 5.3 Security analysis

作者在 full version 中证明：若 adversary 破坏 input privacy，则可用于破坏底层 aggregation-only encryption；对 malicious clients 的安全性来自 zero-knowledge proofs 的 knowledge-soundness（来源：正文，Section 5.3）。

### 5.4 Implementation note: ZK proofs

Heli 用 discrete-log-based proof systems 实现 client submission 的 well-formedness proof。注册阶段，decryptor 向 aggregator 提供 C_id = g_com^{ek_i} 作为 client key commitment。提交阶段，client 用 Schnorr proof 证明 ciphertext 与 key commitment 和 round identifier 一致，用 Bulletproofs 证明 encrypted message 满足 range / validity constraints。作者使用两类 proof，是因为 Schnorr 适合 discrete-log relations，Bulletproofs 适合 range constraints（来源：正文，Section 5.4）。

### 5.5 Outsourcing decryptor work

Decryptor 需要解 bounded discrete log 来恢复最终 sum。如果最终 sum 是 b-bit value，基础方法需要约 2^{b/2} group operations；聚合 1 billion 个 one-bit values 时约需 30k elliptic-curve operations，在标准 CPU 上低于 1 秒。也可用 size 2^{b/3} · poly(b) 的预计算表将 decoding 降到 2^{b/3} · poly(b)，或让 decryptor 部分解密后把最终 discrete-log computation 外包给 aggregator，且不影响安全性（来源：正文，Section 5.5）。

### 5.6 Extension: Differential privacy

Heli 保护的是 individual inputs 不被 servers 学到，但最终 aggregate statistic 本身仍可能泄露信息。作者说明可像 prior private aggregation schemes 一样叠加 differential privacy：aggregator 加 Laplace noise ν1，decryptor 再加 ν2；只要其中一方诚实且噪声分布合适，输出分布即可满足 differential privacy（来源：正文，Section 5.6）。

## 6 Evaluation

作者用 microbenchmarks 和 end-to-end AWS estimates 评估 Heli。实现为约 5,000 行 Rust，基于 Curve25519 elliptic curve group，并开源在 GitHub。对比对象包括 Prio、Whisper，以及一个把 aggregation-only encryption 替换为 ElGamal encryption 的 semi-honest baseline。所有方案设定为 128-bit computational security；microbenchmarks 在 AWS c7i.4xlarge 单核上运行，CPU benchmarks 只统计 cryptographic overhead，不计 network latency（来源：正文，Section 6）。

整体结论是：light server 和 server-to-server communication 只依赖 offline clients 数量；heavy server 和 clients 的成本随 measurement 数量线性增长且高于 Prio / Whisper；在 10 million users、32 个 1-bit integers、10% dropout 场景中，light server AWS cost 比 Prio / Whisper 低五个数量级，但 heavy server 贵 38×（来源：正文，Section 6，Figure 4，Table 2）。

### 6.1 Costs of Heli’s light server

Figure 4 显示，Heli light server 的每轮计算和 server-to-server communication 随 offline clients 数量增长，而不是随总 clients 数量增长。每轮 light server 只 decrypt aggregate ciphertext 并做 constant-time verification；若 d 个 clients dropout，则额外接收 d log n bits，并计算 d 次 PRF / AES evaluations（来源：Figure 4，正文 Section 6.1）。

在聚合 10 million users 的 single bit 时，若无 dropout，Heli light server 相比 Prio / Whisper server 将 server CPU time 降低 23 million times；10% dropout 时降低 178,000×。无 dropout 时，Heli servers 比 Prio servers 少通信 44 million times bits；10% dropout 时少 480×。若 1% clients malicious，Heli 相比 Whisper 在无 dropout 时少通信 5.5 million times bits，10% dropout 时少 60×（来源：Figure 4，正文 Section 6.1）。

Figure 6 进一步显示，在 10 million users、ℓ = 1、b = 1 场景中，即使 worst-case 50% users dropout，Heli light server 的 CPU time 和 server-to-server communication 仍低于 Prio server（来源：Figure 6）。

### 6.2 Costs of Heli’s heavy server and clients

Figure 5 显示，随着 measurement length 和 bitwidth 增长，Heli heavy server 与 client computational costs 比 Prio / Whisper 增长更快。主要原因是 Heli 使用 discrete-log-based proofs：prover 和 verifier time 随 measurement length 与 bitwidth 线性增长；encoding size 随 measurement 数量线性增长，并随 bitwidth 对数增长。Prio 和 Whisper 使用 information-theoretic proofs，prover / verifier time 更低，encoding size 对 measurement 数量和 bitwidth 的增长更慢（来源：Figure 5，正文 Section 6.2）。

与 ElGamal semi-honest baseline 相比，Heli client work 至多增加 5%，其他 metrics 成本最多降低 8%。与 Prio / Whisper 相比，当 measurement 数量增长时，Heli encoding size 为 0.4–7.5×，client encoding time 为 2–138×，heavy server 为 2–33× slower；当 bitwidth 增长时，Heli encoding size 为 0.3–1.4×，client encoding time 为 4–43× slower，heavy server 为 2–11× slower（来源：Figure 5，正文 Section 6.2）。

Table 1 总结了 asymptotic costs：Heli light server 的 aggregate computation 为 λℓG + (m + d)PRF，communication 为 ℓG + (m + d) log n，其中 d 是 dropped-out clients，m 是 malicious clients；这体现其 light server 成本不随 n 线性增长（来源：Table 1）。

### 6.3 Costs of an end-to-end deployment

端到端部署评估聚合 10 million clients 的 1-bit vectors，并假设每轮 10% dropout。Servers 部署在 AWS c7i.24xlarge，Heli light server 用 c7i.large；server 位于 us-east-1 和 us-east-2，client reports 从 us-east-2 的 c7i.24xlarge 生成提交。c7i.24xlarge 有 96 vCPUs、192 GB RAM 和 15 Gbit/s bandwidth；当前 AWS pricing 下 aggregation instances 为 $4.28/hr，egress bandwidth 为 $0.90/GB（来源：正文，Section 6.3）。

Setup 成本估计使用 Apple App Attest 验证 clients。light server 处理 10 million clients 需要 2.5 hours runtime 和 1145 MB network egress，按 AWS 估算成本为 $0.32（来源：正文，Section 6.3）。

Table 2 给出聚合 ℓ = 1、32、128 个 1-bit measurements 的成本。ℓ = 32 时，Prio client CPU 0.24 core-ms、upload 1.05 KB、server wall time 50 s、egress 2,910,000 KB、AWS cost 31 US cents；Whisper 为 0.24 core-ms、2.34 KB、52 s、1.55 KB、6.1 US cents；Heli client 为 8.67 core-ms、6.64 KB，heavy server 952 s、2846 KB、113 US cents，light server 0.0065 s、1 KB、0.000025 US cents（来源：Table 2）。

ℓ = 128 时，Heli heavy server cost 为 323 US cents，比单个 Prio server 贵 13×；相比 Whisper，若无 malicious clients 贵 54×，若 1% clients malicious 贵 49×。此时 Heli light server cost 为 0.000057 US cents，比 Prio 便宜 400,000×，比 Whisper 至少便宜 100,000×（来源：Table 2，正文 Section 6.3）。

ℓ = 1 时，Heli heavy server 比 Prio server 贵 10×，比 Whisper 最多贵 20×；light server 比 Prio 便宜 500,000×，比 Whisper 至少便宜 140,000×（来源：Table 2，正文 Section 6.3）。作者也指出，Heli 总部署成本和 client costs 高于 Prio / Whisper；考虑 one-time setup 后，在 ℓ = 32 且使用 Apple App Attest 的场景中，light server 需要 2 rounds 后才比 Prio server 便宜，6 rounds 后才比 Whisper server 便宜（来源：正文，Section 6.3）。

## 7 Related work

论文将 Heli 与 multi-server private aggregation、single-server private aggregation、differentially private aggregation、anonymity-network-based aggregation 和 homomorphic MACs / signatures 对比。

Multi-server schemes 如 Prio、Whisper 等要求 servers 的 compute 和 communication 随 clients 数量线性增长。Single-server schemes 通过让 clients 承担额外工作避免多 server，但通常引入 committee selection 的 performance-security tradeoff。Heli 与 LERNA / OPA 都使用 key-homomorphic PRFs；作者认为 Heli 可视为将这些 single-server constructions 的 decryption committee 缩小到 1，并加入额外 preprocessing 后得到的 asymmetric two-server design（来源：正文，Section 7）。

与 Willow、OPA、Armadillo 等 single-server aggregation 相比，Heli 需要第二个 non-colluding server，但 client workload 不随 client 总数增长，并且在 malicious aggregator 下保护 honest clients 隐私，还能识别并移除 malicious clients 而不中止协议（来源：正文，Section 7）。

Differentially private aggregation 通过本地随机化牺牲精度换隐私；Heli 默认给出 exact aggregate，若担心 aggregate output leakage，可按 Section 5.6 加 differential privacy。基于 anonymity networks 的方案易受 traffic-analysis 或需要昂贵 mixnet / verifiable shuffle / quadratic server work；Heli 的威胁模型则允许 adversary compromise entire network（来源：正文，Section 7）。

## 8 Conclusions

Heli 证明 private-aggregation system 可以同时满足两点：对 malicious server 提供强隐私保护，并且只要求一个 server 的每轮计算随 clients 数量线性增长。未来方向包括：如何扩展到 k > 2 servers，使一个 heavy server 和 k - 1 light servers 在任意 k - 1 个 servers malicious 时仍保护 client privacy；以及如何在不让 light server 为 dropped-out clients 支付线性成本的情况下容忍 offline clients（来源：正文，Section 8）。

## Ethical considerations

作者认为 Heli 可能降低现有 intrusive telemetry 的隐私风险，因为公司可用 private aggregation 替代直接收集 sensitive user information。它也可能启用以前因法律或伦理顾虑无法开展的新测量，例如研究 personal devices 的影响或分析 application 是否对不同 demographic groups 有差异影响。但作者强调，即使 individual privacy 得到保护，aggregate statistic 仍可能造成伤害，因此 measurement 选择需要 data and privacy ethicists 参与（来源：正文，Ethical considerations）。

作者还指出需要 safeguards 防止 misuse：组织可能借 Heli 合理化更侵入式数据收集，之后再移除 Heli 直接收集数据。因此实际部署应有多方 oversight，并允许限制或关闭系统（来源：正文，Ethical considerations）。

## Open science

作者说明 Heli implementation 已公开，地址为 GitHub `https://github.com/ryanleh/heli`，并在 Zenodo `https://zenodo.org/records/17980904` 提供记录（来源：正文，Open science）。