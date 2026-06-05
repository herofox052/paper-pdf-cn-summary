## 总体概括

这篇文章的大致领域是 privacy-preserving authentication / anonymous credentials (ACs)，重点面向 PoS、DAO 等存在 stake-weighted trust 的 decentralized systems。

它要解决的问题是：现有 threshold issuance 或 Multi-Authority Anonymous Credentials (MA-ACs) 虽然能把 credential issuance 分散到多个 issuer，但通常把所有 issuer 等权处理，无法表达 PoS/DAO 中 issuer 因 stake、reputation 或 trust level 不同而具有不同权重的问题；同时，这些权重还会随 epoch 变化而动态更新。

作者的核心方法是提出 Multi-Authority Anonymous Credentials with Epoch-Based Weights (MA-ACEW)，并以新的 Epoch-Bound Pointcheval-Sanders Signature (EB-PS) 作为底层签名原语。EB-PS 将签名拆成 long-term signature 和 epoch-specific signature，使 credential 可以绑定到特定 epoch；MA-ACEW 再结合 Weighted Threshold Signature (WTS) / Inner Product Argument (IPA)，让用户证明其所聚合 issuer 的总权重超过 verifier policy threshold，同时保持 anonymity、blindness 和 credential randomization。

重要成果包括：EB-PS 在 STB-GPS assumption 下满足 EUF-eCMA；MA-ACEW 在相应假设下满足 unforgeability、anonymity、blindness；Golang 实现使用 BLS12-381，credential showing 在 128 partial credentials 聚合时平均约 10.68 ms（来源：Abstract）；Ethereum smart contract verification 在预计算 G2 exponentiation 后约 1077K gas，估算成本约 0.47 USD（来源：Table 5）。

## Abstract

论文指出，state-of-the-art MA-AC 通常通过 Shamir’s secret sharing 或 aggregate signatures 分散 issuance，但在 credential issuance 阶段等同对待所有 authorities，无法利用 PoS 等系统中天然存在的 trust differentiation。作者提出 MA-ACEW，这是第一个在 MA-AC 模型中考虑 authority weight distribution 并支持 epoch 间高效 credential update 的方案。其核心 EB-PS primitive 将 signature 与 time epoch 绑定，使得 epoch 内支持 weighted credential issuance，epoch 间支持 non-interactive credential updates。作者定义 EB-PS 的 EUF-eCMA unforgeability，并在 STB-GPS assumption 下证明；随后证明 MA-ACEW 的 unforgeability、anonymity 和 blindness，并给出效率 benchmark：128 partials 聚合 credential 的 presentation 平均 10.68 ms（来源：Abstract）。

## 1. Introduction

论文从 digital authentication 与 privacy 的矛盾出发，说明 anonymous credentials 允许用户证明属性而不暴露身份或产生 linkable traces。现有 AC 已用于 DAA、PrivacyPass、anonymous tokens 等场景，但在分布式环境中仍面临两个问题：single issuer 带来 centralization risk；区块链 credential platforms 推动系统走向 distributed issuance。

现有 distributed AC 主要有 threshold issuance schemes 和 MA-ACs。前者通过 Shamir’s secret sharing 分散 trust，后者通过 aggregate signatures with randomizable tags 支持多个独立 issuer 的 credential 聚合。然而这些方案大多采用 uniform-weight paradigm，不能表达 PoS/DAO 中 validator stake、governance delegate reputation 等差异化权力。作者将研究问题定义为：如何设计一个同时支持 authority weight distribution 和 dynamic weight updates 的 anonymous credential system。

论文贡献包括三点。第一，提出 EB-PS，将 PS signature 的一部分 secret key 设计成 epoch key `z_j`，每个 epoch 更新，使 signature 同时包含 long-term 和 short-term epoch-specific 部分；聚合后的 EB-PS signature 仍保持两个 group elements 的紧凑形式（来源：正文，Section 1）。第二，提出 MA-ACEW，把 EB-PS 与 Das et al. 的 Weighted Threshold Signature 结合，支持 issuer weight、epoch transition weight redistribution、多属性、issuer hiding 和 selective disclosure。第三，提出 STB-GPS assumption、EUF-eCMA security model，并证明 EB-PS 与 MA-ACEW 的安全性质；实现方面，credential presentation 聚合 128 partials 仅需 10.68 ms，on-chain verification 约 1077K gas（来源：正文，Section 1）。

## 2. Problem Statement

### 2.1 Problem Description

作者把目标场景定位为 PoS-based decentralized ecosystems。在这类系统中，authority 不是简单按实体数量计算，而是由 economic backing / stake 决定；有效 authorization 通常需要累计超过某个 stake super-majority，而不是 issuer 数量多数。现有 decentralized anonymous credentials 是 stake-agnostic 的：每个 issuer signature 权重相同，因此无法支持 fine-grained stake-based governance。

论文明确提出两个需求：A.1，credential scheme 必须支持 issuers 具有 differential weights，对应 stake 或 institutional credibility；A.2，scheme 必须支持 dynamic weight adjustments，以反映 stake 或 confidence 随时间变化。

作者分析了两个 naive solutions。virtualization 方案让权重为 `w` 的 issuer 持有 `w` 个 signing keys，模拟 `w` 个 virtual issuers，但 signing cost、partial signature size、user computation 都随 total weight `W` 线性增长，并且 weight vector 改变会导致 key regeneration 和 credential re-issuance。CRT-based Weighted Ramp Secret Sharing 虽然 share size 对 weight `w` 只有 `O(w)` bits，但依赖 ramp setting，存在 set-dependent reconstruction、小权重 brute-force 风险，以及权重绑定 public parameter 导致更新僵硬的问题（来源：正文，Section 2.1）。

### 2.2 Solution Overview

作者将系统划分为 epochs，每个 epoch 中 issuer weights 固定，epoch transition 时允许更新。方案分两步：先把 time epoch 嵌入 signature scheme，再在此基础上整合 weight setting。

在 basic signature scheme 中，作者基于 Pointcheval-Sanders (PS) signature。传统 PS signature 对消息向量签名，并支持随机化以实现 anonymity。EB-PS 的关键是把 secret key 分成 static components 和 epoch-specific key `z_j`：每个 epoch 替换 `z_{j-1}` 为 `z_j`，而 long-term parts 保持不变；用户可以通过小的 public update token 将旧 signature 更新为新 epoch 有效 signature，而不需要 re-issuance。

在 weight setting 中，epoch `j` 的 issuer weight vector 表示为 `w_j`，credential 中参与 issuer 由 bit vector `b` 表示，总权重为 inner product `W = <w_j, b>`。用户在 presentation 时需要同时证明：aggregated credential 确实来自 `b` 中选择的 issuers；总权重 `W` 超过 verifier threshold；aggregated verification key `X = <ppk_x, b>` 由同一个 `b` 正确计算。作者采用 Das et al. 的 inner product argument 技术证明 `<ppk_x, b>` 和 `<w_j, b>`，epoch transition 时只需重算 epoch-specific credential component 和 weight proof，从而降低 authority set / weight updates 的开销（来源：正文，Section 2.2）。

## 3. Preliminaries

### 3.1 Assumption

论文定义 Separable Time-Bound Generalized PS (STB-GPS) Assumption。该假设在 asymmetric pairing setting 中引入 master secrets `x, y` 和一组独立 epoch secrets `{z_j}`，并允许 adversary 查询 random group element oracle、signing oracle、epoch update oracle 和 epoch corruption oracle。有效 forgery 需要在未腐化 epoch 上生成满足 long-term PS relation 和 epoch-bound relation 的新 tuple。

Theorem 3.1 说明 STB-GPS assumption 在 generic group model 中成立；若 adversary 发出总计 `q` 个 assumption oracle queries 和 `q_G` 个 group operation oracle queries，其成功伪造概率不超过 `(2 + q + q_G)^2 / p`（来源：正文，Theorem 3.1）。

### 3.2 Weighted Threshold Signature

论文使用 Das et al. 的 Weighted Threshold Signature (WTS)，其底层依赖 Campanelli et al. 的 inner product arguments。作者对原构造做结构改造，将 monolithic `Combine` 拆成 `CombPk`、`CombWt` 和 `MergePf` 三个部分，分别用于 public key aggregation、weight combination 和 proof aggregation，以便后续与 MA-ACEW 的 credential aggregation 流程整合（来源：正文，Section 3.2）。

## 4. Epoch-Bound Pointcheval-Sanders Signature

### 4.1 Syntax and Security Definitions

EB-PS 扩展 Mir et al. 的框架，包含 `Setup`、`KGen`、`TKGen`、`GenAuxTag`、`SignLt`、`SignEp`、`CombSig`、`Verify`、`AggSigLt`、`AggSigEp`、`CombAggSig`、`AggVerify` 和 `RndSigTag` 等算法。核心设计是把 long-term signature 与 epoch-specific signature 分离：`SignLt` 对属性或消息生成 long-term 部分，`SignEp` 对 epoch 和 context function `F(ctx, j)` 生成 epoch-bound 部分，`CombSig` 或 `CombAggSig` 将二者合并。

安全定义是 EUF-eCMA，即 Existential Unforgeability under chosen-message and Epoch-corruption Attack。该模型工作在 chosen-key setting 中，adversary 可以发起 initial signing query、epoch update query 和 epoch corruption query；胜利条件是在未腐化 epoch 上输出一个通过 `AggVerify` 的 aggregate forgery，并且其中至少有一个消息/epoch/tag 组合此前未被签名（来源：正文，Definition 2）。

### 4.2 The EB-PS Construction

EB-PS 使用 bilinear groups `G1, G2, GT`、hash function `H` 和 tag `tg = (Γ, Δ)`。`GenAuxTag` 随机采样 `γ, δ`，计算 `h = H(aux)`，并生成 `h^γ` 与 `h^δ` 相关 tag。`SignLt` 用 long-term key `(x_i, y_i)` 生成 `s_lt,i = (h^γ)^{x_i + m_i y_i}`；`SignEp` 用 epoch key `z_i,j` 生成 `s_ep,i,j = (h^δ)^{F(ctx,j) z_i,j}`。合并后 signature 为 `(h', s_lt,i * s_ep,i,j)`。

聚合时，`AggSigLt` 聚合 long-term signatures，`AggSigEp` 聚合 epoch signatures，`CombAggSig` 得到 aggregate signature。`AggVerify` 通过 pairing equation 同时检查消息、long-term verification keys 和 epoch verification keys。`RndSigTag` 对 signature 和 tag 同时随机化，以保持 unlinkability。

Theorem 4.1 证明 EB-PS 在 random oracle model 中、基于 STB-GPS assumption 满足 EUF-eCMA security（来源：正文，Theorem 4.1）。

## 5. Multi-Authority Anonymous Credentials with Epoch-Based Weights

本节提出 MA-ACEW，即支持 weighted trust across distributed authorities 的 AC 方案。它解决现有 MA-AC 均等对待 issuer 的问题，并避免直接使用 WTS/BLS 时不适合标准 AC 和 dynamic weight updates 的限制。

### 5.1 Formal Definition

系统中有 `n` 个 credential issuers `CI_i`。在第一个 epoch，每个 issuer 生成 long-term key、epoch-specific key 和初始 weight vector `w_1`。在 epoch `j`，用户从 `CI_i` 获得 long-term credential `cred_lt,i` 和 epoch-specific credential `cred_ep,i,j`。

MA-ACEW 包括 `Setup`、`IniEpKGen`、`UKGen`、`Issuance`、`EpUpdate`、`Gen-Policies`、`Show` 等流程。epoch transition `j -> j+1` 时，系统更新 weight vector `w_{j+1}`，每个 issuer 删除旧 epoch key 并生成新 epoch key；对于持有 valid long-term credential 的用户，issuer 可通过 tag 非交互地产生 fresh epoch credential `cred_ep,i,j+1`。presentation 时，policy 简化为当前 epoch 与 minimum weight threshold `W_acc`；用户必须证明其 disclosed attributes 对应 credential 的 aggregate weight `W_claim >= W_acc`（来源：正文，Definition 3）。

### 5.2 Secuirty Definition

论文定义 correctness、unforgeability、anonymity 和 blindness，并基于已有 AC 安全模型增加 `OUpdEp`、`OObtIssEp`、`OIssEp` 等 oracle，以捕获 epoch-based updates 和 partial credential issuance。

Unforgeability 要求 adversary 不能在没有足够 accepted issuers credentials 的情况下生成有效 aggregated credential，并且所有 credential 必须更新到 current epoch。Anonymity 要求 malicious verifier 不能区分两个用户，也不能链接同一 credential 的多次 showing。Blindness 要求 malicious issuer 不能把 issuance protocol 中的用户与后续 presentation 关联起来（来源：Figure 1、Figure 2、Figure 3）。

### 5.3 Building Blocks for MA-ACEW

MA-ACEW 使用 Das et al. 的 WTS 来证明每个 epoch 的 aggregated credential weights 满足 policy。该组件依赖 polynomial identity 和 inner product argument。作者做两项适配：从 symmetric pairings 转到 asymmetric pairings；将 Combine 阶段拆成 `CombPk` 和 `CombWt`，以分别支持 aggregated public key 与 aggregated weight 的证明（来源：正文，Section 5.3）。

### 5.4 MA-ACEW construction

在 interactive issuing 中，作者为防止 issuer 知道用户属性，将 EB-PS 的 `GenAuxTag` 改为 `GenUserTag`，用 ElGamal encryptions 替代 plaintext attributes。用户生成 ElGamal key pair，对每个 attribute `m_i` 生成 ciphertext `c_i` 和 commitment `cm_i`，并提供 ZKPoK 证明 ciphertext/commitment 正确。issuer 验证 `π_CIi` 和 tag proof `π_tg` 后执行 blind issuance，返回 blinded long-term credential 和 epoch credential；用户再 unblind 得到 partial long-term credential（来源：正文，Section 5.4）。

在 epoch transition 中，用户只需与每个 issuer 交互一次以获得 long-term credential。issuer 维护由 tag 标识的 registered users list；每个新 epoch `j+1` 中，issuer 为注册用户计算新的 `cred_ep,i,j+1`，无需额外交互。weight vector 更新为 `w_{j+1}` 后，只需重算 public verification key 中与 `v^{w_{j+1}(τ)}` 相关的一项；issuer 更新 epoch-specific key 并为用户生成新的 epoch-based credentials（来源：正文，Section 5.4）。

在 interactive showing 中，用户先分别聚合 long-term credentials 和 epoch-specific credentials，再合并为 constant-size credential。用户还计算 `π_IPA,pk` 来证明 `<ppk_x, b> = X`，并计算 `π_IPA,wt` 来证明 `<w_{j+1}, b> = W_claim` 且满足 threshold。两个 IPA proofs 用 Fiat-Shamir heuristic 合并。verifier 检查 aggregated credential 对 disclosed attributes 有效且属于 current epoch，检查 `b` 是 bit vector，并验证 IPA proof 证明 aggregated public key 与 weight threshold 均正确（来源：Figure 4）。

安全定理给出条件化证明：若 EB-PS unforgeable、IPA 满足 knowledge soundness、ZKPoK simulation-sound extractable，则 MA-ACEW unforgeable；若 `G1` 中 DDH assumption 成立且 ZKPoK zero-knowledge，则 MA-ACEW anonymous；若 ElGamal encryption IND-CPA secure 且 ZKPoK zero-knowledge，则 MA-ACEW blind（来源：Theorem 5.1、Theorem 5.2、Theorem 5.3）。

### 5.5 Additional Properties

作者说明 MA-ACEW 可通过小修改支持 Multi-Attribute Credential Issuance、Issuer Hiding，以及 selective disclosure of arbitrary attributes / arbitrary predicates。conference version 只给出高层说明，详细构造放在 full paper appendix（来源：正文，Section 5.5）。

### 5.6 Application

论文以 privacy-preserving DAO governance 为应用例子。用户作为 delegate，从多个 stakeholder/issuer 获取 credentials；issuer public key component `X_i` 与其 voting weight `w_i,j` 关联。用户用 bit vector `b` 选择参与聚合的 stakeholders，并证明 aggregated key `<ppk_x, b>` 与 accumulated weight `<w_j, b>` 满足 governance policy。

epoch mechanism 用于保证 authorization freshness：用户每个 governance cycle 需要获得当前 epoch 的 `cred_ep,i,j` 来本地更新 credential，使治理合约能验证 voting power 在当前 epoch 仍然有效。credential randomizability 则保证同一用户的治理活动不会形成可链接历史（来源：正文，Section 5.6）。

## 6. Performance Evaluation

论文用 Golang 实现 EB-PS 与 MA-ACEW，使用 BLS12-381 pairing-based curve，并基于 Das et al. 的 WTS 构造。实验机器为 Intel Core i7-1260P CPU @ 2.10 GHz、16GB RAM、Ubuntu 18.04。参数选择达到 128-bit security；基础操作中，`G1` exponentiation 约 110 μs，`G2` exponentiation 约 252 μs；compressed `G1` element 为 48 bytes，compressed `G2` element 为 96 bytes（来源：正文，Section 6.1）。

### 6.1 Implementation Benchmarks

通信开销方面，signing/issuance 阶段 EB-PS 用户发送 `4 G1 + n G2 + n Fp`，大小 `192 + 128n` bytes，接收 `3 G1` 即 144 bytes；MA-ACEW 用户发送 `4 + 3n` 个 `G1`、`n` 个 `G2`，大小 `192 + 240n` bytes，接收 `4 G1` 即 196 bytes。MA-ACEW 因为加密消息而开销更高；额外 ZK proofs 对每个 issuer 需要 512 bytes encrypted-message proof 和 256 bytes tag proof（来源：Table 1）。

verify/showing 阶段，EB-PS credential/signature size 为 `4 G1` 即 192 bytes，public key size 为 `3n G2` 即 `288n` bytes；MA-ACEW credential/signature size 为 `6 G1 + 5 G2 + 1 Fp` 即 800 bytes，public key size 为 `1 G1 + (3n+7)G2` 即 `720 + 288n` bytes。由于 aggregation，用户侧 signature/credential communication 对属性数量保持 constant size，但 public key 若未预聚合则随属性/issuer 数量线性增长（来源：Table 2）。

EB-PS timing 中，`GenAuxTag` 在 128 messages 下平均 0.92 ms，`SignLt` 0.34 ms，`SignEp` 0.13 ms，`Verify` 1.29 ms，`RndSigTag` 0.45 ms；`Verify` 较慢主要因为 bilinear pairing operations（来源：Table 3）。

MA-ACEW 在 64 signers 下，`Setup` 平均 46.34 ms，`Initial IKGen` 445.84 ms，`UKGen` 5.93 ms，user-side `Issuance` 2.74 ms，issuer-side `Issuance` 4.55 ms，`Epoch Update` 14.49 ms。Initial IKGen 开销最高，来自 CRS preprocessing、issuer long-term/epoch keys、IPA verification keys 和 user proof generation；issuance 因 blind issuance 需要生成与验证 ZKPoK 而增加开销（来源：Table 4）。

Figure 5 展示 EB-PS `AggVerify` 与 MA-ACEW `Show` / `CredVerify` 在 4 到 128 issuers 下的执行时间趋势。作者指出，MA-ACEW 的 IPA computation 随 issuer 数增长很慢，主要线性增长来自底层 EB-PS operations；尽管测试到 128 issuers，实际应用通常不需要这么多 issuer（来源：Figure 5）。

### 6.2 Smart-Contract Evaluation

作者还实现 Solidity smart contract，使用 Ethereum 原生支持较好的 BN254 asymmetric pairing curve，评估 issuance 和 credential verification。long-term issuance 需要 `2G1 Exp + 2P`，消耗 255K gas，约 0.11 USD；epoch issuance 需要 `1G1 Exp`，消耗 70K gas，约 0.03 USD；verification 需要 `19G1 Exp + 15P`，消耗 1077K gas，约 0.47 USD（来源：Table 5）。

成本估算使用 2025 年 11 月 7 日的 Ethereum 参数：ETH 约 3,450 USD，median gas price 约 0.128 Gwei；实际成本会随 network congestion 变化（来源：正文，Section 6.2）。

### 6.3 Comparison with Naive Solution

baseline 是 virtualized Pointcheval-Sanders signature，即把权重转换为多个虚拟 issuer。理论上，baseline 的 per-issuer signing cost 为 `O(w_i)`，aggregation 与 verification 为 `O(W)`；MA-ACEW 的 signing cost 为 `O(1)` per issuer，aggregation 与 verification 为 `O(n)`，其中 `n` 是 issuer 数，`W` 是总权重（来源：Table 6）。

实验固定 total accumulated weight `W = 256`。baseline showing 为 16.1 ms，verification 为 31.5 ms。MA-ACEW 在 `n=256` 最坏碎片化场景下 showing 17.3 ms、verification 36.3 ms，略慢于 baseline；当用更少 issuer 表达相同权重时，MA-ACEW 明显更快：`n=128` showing 10.5 ms、verification 25.4 ms，分别为 1.53× 和 1.20× speedup；`n=64` showing 7.0 ms、verification 16.7 ms，分别为 2.30× 和 1.89× speedup（来源：Table 7）。

## 7. Related Work

论文将相关工作分为 decentralized anonymous credentials、aggregate signatures、unweighted multi-signatures and SPV-style proofs 三类。

在 decentralized anonymous credentials 中，作者讨论了 ledger/RSA accumulator-based credential、threshold issuance、Coconut、MA-ACs、AtoSa、ATMS 和 issuer-hiding 等方向。它们解决了 decentralized issuance，但通常依赖 aggregate signature，且缺少 weighted issuer model。

在 aggregate signatures 中，作者回顾 Boneh et al. aggregate signatures、synchronized aggregate signatures、PS signatures、structure-preserving signatures 和 message-indexed structure-preserving signatures。PS signature 是 EB-PS 的直接基础，因为它 signature 短且适合 AC 场景。

在 PoS 相关 proof 中，作者比较 Pixel、Pixel+、Pixel++、BLS multi-signatures、FlyClient、Plumo 和 accountable light client 等。总结认为，unweighted multi-signatures 便宜但与 PoS 的 stake-weighted security model 不匹配；SNARK/light-client 方案验证简洁但 prover 或同步开销较高。MA-ACEW 的定位是同时支持 temporal validity 和 flexible issuer weighting（来源：正文，Section 7）。

## 8. Conclusion

论文提出 EB-PS signature primitive，实现 signature 的 epoch temporal binding；再基于 EB-PS 构造 MA-ACEW，这是第一个把 weighted authority contributions 纳入 decentralized anonymous credentials 的系统。MA-ACEW 支持 authority weight distribution 在 epoch 间变化时的 efficient credential updates，解决现有系统把所有 authorities 等权处理的局限。

作者给出 EB-PS 与 MA-ACEW 的 formal security definitions 和 proofs，并通过 Golang 与 smart contract 实现验证可行性。实验表明，MA-ACEW 的效率足以支持 PoS networks 等 authority trust levels 会随时间波动的 decentralized systems（来源：正文，Section 8）。

## Ethical Considerations

作者分析了四类 stakeholders：Users / Credential Holders、Service Providers and Verifiers、Credential Issuers、System Operators and Community。用户受益于 anonymity，服务提供方获得 stake-backed credential security 但难以追责滥用者，issuer 受益于 issuer-hiding 但承担声誉风险，系统社区则关注 fairness 和 legitimacy。

潜在正面影响是减少 surveillance、coercion 和 retaliation，鼓励敏感场景中的真实参与；潜在风险是匿名性可能被恶意用户用于 coordinated manipulation 或 credential-based Sybil attacks。作者强调该 cryptographic protocol 不应孤立部署，需要 deployment-layer controls，例如 per-epoch issuance-rate bounds、rate-limiting、economic costs、transparent governance、circuit-breakers，以及未来可能结合 k-times anonymous credentials / k-show 等 cryptographic quota 技术（来源：正文，Ethical Considerations）。

## Open Science

作者按照 USENIX Security Symposium open science policy 将实现发布到 Zenodo repository。仓库包含两个主要部分：`maacew/src` 中的 EB-PS 和 MA-ACEW Golang implementation，包括 cryptographic logic 和 ZK-proof constructions；`maacew/contracts` 中的 smart contract implementation，用于 on-chain operations。README 提供 code structure、dependencies 和 reproduction steps（来源：正文，Open Science）。