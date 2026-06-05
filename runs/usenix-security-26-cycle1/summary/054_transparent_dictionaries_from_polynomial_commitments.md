## 总体概括

这篇文章的大致领域是 cryptographic transparency / transparent dictionary，核心应用场景是 key transparency、software transparency 和 Certificate Transparency 这类需要中心化服务器可审计的数据结构。

它要解决的问题是：现有 transparent dictionary 往往在 server throughput、client lookup verification、auditor auditing cost 或 privacy 之间取舍，难以支撑现代 messaging key transparency 中“十亿级用户、轻量客户端自审计、隐私保护”的需求。特别是用户离线期间服务器可能执行 oscillation attack，即临时替换用户公钥后再恢复，因此客户端需要高效验证某个 label-value mapping 在多个 epoch 内没有变化。

作者提出的核心方法是 IRONDICT：用 multilinear polynomial commitment scheme（PCS）构造 transparent dictionary。系统把一般 string-to-string dictionary 拆成两个多项式字典：append-only 的 Index polynomial 负责把 label 映射到 Boolean hypercube 上的 index，可更新的 Value polynomial 负责 index 到 value 的映射；再用随机线性组合式的 rand polynomial 支持高效 consistency proof。实现上使用 KZH-k PCS，并进一步提出 privacy-preserving 版本 zk-IRONDICT。

重要成果包括：在支持 1 billion users 的 dictionary 上，auditor proof 小于 8 kB，consumer laptop 上验证少于 35 ms；相对 WhatsApp AKD，audit proof size 小 150000×，audit verification 快 300×；lookup 和 consistency proof 约 6 kB，client verification 小于 30 ms；server 在 1 billion users 场景下可维持超过 1000 updates/sec，epoch interval 接近 15 分钟（来源：Abstract；Table 1；Figure 5；Figure 6；正文，Section 5）。

## 1 Introduction

论文首先说明，许多关键服务仍由中心化服务器运行，但 fully decentralized system 在性能、成本和隐私上常不实用。因此，cryptographic transparency 试图保留中心化性能，同时让服务器行为公开可审计。transparent dictionary 抽象为服务器维护 mutable dictionary，并周期性把 commitment 发布到 public bulletin board；auditors 验证全局 invariant；clients 查询和监控自己关心的 label。

在 key transparency 场景中，dictionary 将 user identity 映射到 public key。安全重点是用户必须能监控所有 epoch，否则服务器可在用户离线期间插入恶意 key 并随后回滚，形成 oscillation attack。另一个关键目标是 privacy：commitment 和 proof 不应泄露其他用户更新、系统 churn rate 等元数据。规模也很关键，因为主流 messaging platform 已达到 billions of users。

### 1.1 Related Work

Merkle-tree-based constructions 的优点是操作具体高效，只需 collision-resistant hash function；缺点是 auditor cost 与每个 epoch 的 update 数量线性相关，导致 client self-auditing 不现实。论文指出，当前 WhatsApp key transparency auditing 需要每 5 分钟 hash 约 200 MB 数据，对终端用户不实际（来源：正文，Section 1.1）。

algebraic accumulators 可给 lookup 提供更小 proof，但 bilinear accumulator 通常有高存储和计算开销；VeRSA 使用 RSA accumulators，audit procedure 与 epoch size 无关，适合 self-auditing，但 lookup proof generation 具体开销高且随 dictionary size 线性增长，限制在 million-scale 而非 billion-scale。KZH 实例化的 IRONDICT 也有 setup 和 large public parameters 的问题，论文在 Section 3.1 和 5.4 中讨论。

SNARK-based auditing delegation 可降低 client auditing 负担，但 generic SNARK 对服务器吞吐不友好。论文举例 Hekaton 因 SHA-256 在 zero-knowledge circuits 中成本高，在 4096 节点集群上仅达到 10 updates/sec；Verdict 使用 non-standard zk-friendly hash 降低 circuit size。Merkle2 通过 signature chain assumption 降低 auditor workload，但作者认为要求用户持续维护签名 key 对 secure messaging 不现实（来源：正文，Section 1.1）。

Figure 7 给出了 asymptotic comparison：IRONDICT 的主要优势是 audit 和 value update cost 不依赖 epoch update batch size；其中基于 KZH-k 的 IRONDICT 在 Boolean point opening 上 server cost 为 O(1)，auditor update/audit verification 为 k·N^(1/k)，value update 与 batch size b 相关（来源：Figure 7）。

### 1.2 Our Contributions

论文贡献包括：第一，提出基于 generic PCS 的 transparent dictionary IRONDICT，并用 KZH 实例化。对于 1 billion users，audit proof 小于 8 kB，personal computer 上约 35 ms 验证，同时吞吐超过 1000 updates/sec（来源：正文，Section 1.2）。

第二，提出 doubly-efficient consistency proofs：无需显式维护 value histories 或 versioning，只需两个 PCS openings，若 PCS 支持 homomorphism 甚至可进一步合并；server 可在小于 35 ms 内生成约 5 kB consistency proof，client 小于 30 ms 验证（来源：正文，Section 1.2）。

第三，提出基于 IVC 和 checkpoint 的 fast-forwarding 思路，让新 auditor 或离线 auditor 不必逐个 epoch 审计。第四，提出更强的 zero-knowledge privacy notion，并给出 zk-IRONDICT。第五，证明并优化 zero-knowledge KZH 变体。第六，给出 memory optimization：利用 KZH homomorphic property 只存相邻 epoch 的 difference，但之后 opening 会增加与 epoch size 成比例的 field operations。第七，Rust 实现显示系统能扩展到 billion-scale（来源：正文，Section 1.2）。

## 2 System model

系统包含 Server、Client、Auditor 和 public bulletin board BB。Server 维护 label-value dictionary，每个 epoch 发布新的 commitment，并回答 lookup 与 consistency 两类查询。lookup 查询某 label 在 epoch i 的 value；consistency 查询 label 在 epoch i 到 j 之间是否变化。

Client 通常由 human-readable label 表示，例如 username、email 或 phone number。Client 会监控自己的 label，请求 consistency proofs；也会 lookup 联系人的 label。论文明确不假设更新 value 必须由持续保存的 signature key 授权，因为现实中用户可能丢设备、重装应用，恢复通常依赖 password 或 2FA 等非密码学认证。

Auditor 监控 server updates，并验证每个 epoch 的 invariance proof。例如 versioning invariant 要求 value 改变时 version number 递增。论文目标是让 lightweight clients 也能 self-audit，而不是依赖少数强大的第三方 auditor。

BB 是 publicly accessible append-only ledger 抽象，支持 post 和 retrieve。它防止 split-view attack，即 malicious server 在同一 epoch 向不同 client 展示不同 dictionary state。具体可由 blockchain 或 gossip protocol 实现，但不影响 dictionary 设计。

## 3 Preliminaries and building blocks

论文引入 finite field F、group G、multilinear polynomials、dictionary notation、multilinear PCS 和 zerocheck。multilinear polynomial 在每个变量上的 individual degree 至多为 1；大小 N=2^μ 的 multilinear polynomial 可由 Boolean hypercube 上 N 个 evaluations 唯一确定。

Multilinear PCS 允许 prover succinctly commit 到 polynomial，并随后证明某点 evaluation 正确。Zerocheck 用于证明 committed multilinear polynomials 的某个 low-degree composition 在 Boolean hypercube 上恒为 0；它可规约为 sumcheck protocol 和 PCS opening。

### 3.1 KZH: PCS with optimal opening

论文选择 KZH 作为 PCS 实例。KZH 是基于 pairing-friendly elliptic curve 的 multilinear PCS family，commitment 为 constant size，即一个 group element；KZH-2 的 opening size 和 verifier time 为 O(N^(1/2))，KZH-k 推广到 O(k·N^(1/k))。

KZH 对 IRONDICT 有两个关键优势。第一，Boolean point opening 几乎是 free opening：server 只需从内存读取 k 个大小 N^(1/k) 的 arrays。第二，KZH commitment 和 auxiliary input 都是 homomorphic，更新 n 个 evaluation points 只需 k·n group operations 来更新 commitment 和 auxiliary data。该 homomorphism 对 value consistency protocol 的效率很重要。

KZH 的限制是需要 linear-sized SRS，类似 KZG 的 powers-of-tau trusted setup。论文建议通过 MPC ceremony 生成，只要至少一个参与方诚实，SRS 即安全；现实中 Zcash 和 Filecoin 已使用类似方式（来源：正文，Section 3.1）。

### 3.2 Transparent dictionary (TD)

论文形式化 transparent dictionary protocol，包含 Setup、Server.Init、Server.Update、Server.Lookup、Client.VerifyLookup、Auditor.VerifyInvariance、Server.Consistency 和 Client.VerConsistency。

相对 SEEMless 的定义，本文显式加入 Setup，以便处理可能含 secret randomness 的 setup；同时把 history-related functionality 简化为 consistency，即只检查某 value 在指定 epoch range 是否变化，更贴近 client 应用需求。

Completeness 要求 honest setup 和 honest server 下 lookup、consistency、audit 都接受。Soundness 包括 lookup soundness 和 consistency soundness：前者防止同一 commitment 和 label 生成两个不同 valid values；后者要求只要每个 epoch 至少有一个 honest auditor 接受，server 就不能为实际发生变化的 value 生成会被 client 接受的 consistency proof。

## 4 IRONDICT

本节描述基于 generic PCS 的 IRONDICT。核心结构是用 Index polynomial 和 Value polynomial 编码一般 dictionary，并用 rand polynomial 支持跨 epoch consistency。Figure 3 给出完整 construction（来源：Figure 3）。

### 4.1 Polynomial Encodings for Dictionaries

对于受限 dictionary，label 是 Boolean hypercube 上的 index，value 是非零 field element；可以用一个 multilinear polynomial p 表示：p(index_i)=value_i，未使用位置为 0。

但一般 dictionary 是 arbitrary strings 到 arbitrary strings。直接把 string hash 到 field 可行，因为 field 足够大时可把 H:{0,1}*→F 视为 injective；但把 string hash 到 {0,1}^logN 会面临 birthday attack 和 sparse polynomial 问题。PCS 不适合极稀疏 polynomial，因为即使 square-root-sized SRS 也过大。因此论文改用两个 dense polynomials，而非单个 sparse polynomial。

### 4.2 Modeling general dictionaries

论文把 Dict:{0,1}*→{0,1}* 建模为两个 dictionary 的组合：Index:F\\{0}→{0,1}^log2N 和 Value:{0,1}^log2N→F\\{0}。Client 先用 Index 找 label 对应的 index，再用 Value 查询 value。

Index dictionary 是 append-only，用于给 label 分配固定 Boolean hypercube index。Value dictionary 允许更新，用于把 index 映射到 value。两者分离让系统适应不同更新速率，例如用户注册和 key rotation 的频率不同。

### 4.3 Index dictionary

Index dictionary 必须保证每个 label 只接受一个唯一 index，否则 server 可为同一 label 分配两个 index，并在 Value polynomial 中放不同 value，从而形成 split-view attack。

论文使用 open addressing。Server 对 label ℓ 顺序尝试 H'(0,ℓ), H'(1,ℓ), ...，找到第一个未占用位置后写入 H(ℓ)。Client 验证时检查所有 m<m0 的候选位置已占用且不等于 H(ℓ)，并检查 y=H'(m0,ℓ) 且 index(y)=H(ℓ)（来源：Figure 1；Figure 2）。

为了证明 Index append-only，server 需要证明 index_i ⊆ index_{i+1}。论文将其表达为 Boolean hypercube 上的 polynomial identity：index_i(x)·index_{i+1}(x)-index_i(x)=0，并用 zerocheck / sumcheck 验证。若 PCS homomorphic，可把同一点 opening batch 为一个 random linear combination，从而降低 auditor 通信和验证成本（来源：正文，Section 4.3）。

open addressing 可能因 collision 增加 index proof 中的 openings 数量。论文用 overprovisioning 缓解：nominal capacity 设置为预期 label 数的 α 倍时，collision probability 可界定为 1/α，expected openings 约为 α/(α-1)，例如 α=4 时约 1.33。代价是 SRS size 增加 α 倍，verifier time 增加 α^(1/k)，prover time 基本不受影响（来源：正文，Section 4.3）。

论文还建议用 asymmetric keyed VRF 替代公开 hash assignment，以防 adversary 离线构造高 collision label 或把 dictionary entry 链接到已知 label。

### 4.4 Value consistency

Value consistency 要让 resource-constrained client 高效验证某 label 的 value 在 epoch i 到 j 之间没有变化。朴素方法是逐个打开 value_i,...,value_j，成本随 epoch 数线性增长；只比较 epoch i 和 j 的 value 又会受到 ghost-value attack，即中间改动后恢复。

论文定义 update difference polynomial Δ_i(X)=value_i(X)-value_{i-1}(X)，再引入随机累积 polynomial：

rand_i(X)=rand_{i-1}(X)+r_i·Δ_i(X)。

每个 epoch server 发布 rand_i commitment，auditor 用 homomorphic relation 检查其正确性。r_i 通过 Fiat-Shamir heuristic 派生。Client 要验证 index x 的 consistency，只需打开 rand_i(x) 和 rand_j(x)；若相等，则以 overwhelming probability 说明期间 value 没有变化。client computation 是两个 PCS verifications，与 epoch 数无关；若底层 PCS 支持 homomorphism，还可进一步减少 opening（来源：正文，Section 4.4）。

### 4.5 Transparent dictionary construction

Figure 3 汇总了 IRONDICT construction。Setup 运行 SetupPCS 得到 prover/verifier keys。Server.Init 初始化 index0、value0、rand0 三个零 multilinear polynomials，并把 commitment 发布到 BB。

Server.Update 把更新分为 Δ_index 和 Δ_value。Index update 通过 Figure 1 分配新 index，并生成 zerocheck proof π_register。Value update 先构造 sparse Δ_i，再更新 value_{i+1}=value_i+Δ_i，派生 r_i，并更新 rand_{i+1}=rand_i+r_i·Δ_i。若 PCS homomorphic，π_value 可为空；否则需要额外 random-point openings 来检查 homomorphic relation（来源：Figure 3）。

Lookup 返回 label 对应 index 的 π_index 和 value_i(x) 的 PCS opening。Consistency 类似 lookup，但打开 rand_i 和 rand_j。Auditor.VerifyInvariance 验证 π_register，并检查 rand/value commitments 间的 Fiat-Shamir 随机关联关系。Theorem 1 声称：若 PCS 是 secure multilinear PCS，则 Figure 3 中的 IRONDICT 在 random oracle model 下满足 completeness 和 soundness（来源：Figure 3；正文，Section 4.5）。

### 4.6 zk-IRONDICT

privacy-preserving transparent dictionary 目标是 commitment 不泄露 dictionary 内容，server proof 只泄露必要信息。论文区分 content privacy 与 metadata privacy，本文关注后者。例如 key update pattern 可能暴露用户设备丢失、密钥轮换或未察觉 compromise 等敏感信息。

既有 CONIKS / SEEMless 使用 leakage function 定义 privacy，但该方式脆弱，且可能允许非预期泄露；例如 SEEMless 的 value query leakage 会泄露 value version number 和 last update epoch。zk-IRONDICT 改用 zero-knowledge-based notion：若 PCS commitment hiding、opening zero-knowledge，且 sumcheck zero-knowledge，则 commitments、openings 和 sumcheck proofs 只证明预期事实。

KZH 默认不 hiding。论文提出 zero-knowledge KZH variant：server 每次 opening 需要 k^2·N^(1/k)+k·N^(1/k) random scalars；其中 k^2·N^(1/k) 可预计算，因为与 opening point 无关，online phase 主要是 k·N^(1/k) 成本。zk-KZH 下 blinded commitments 的 homomorphic relations 需额外 sigma protocol，但只带来小开销（来源：正文，Section 4.6）。

该 privacy definition 仍允许 size leakage：SRS 暴露用户数上界，open addressing collision frequency 可能泄露当前用户量统计信息。论文把这类 size leakage 视为定义外问题，且指出 Merkle-tree-based implementation 也存在类似泄露（来源：正文，Section 4.6）。

## 5 Implementation and Evaluation

论文用约 4000 行 Rust 实现 zk-IRONDICT，基于 arkworks 和 HyperPlonk；KZH-k 另以约 2500 行 Rust 从头实现。实验设置 k=(log N)/2，server 在 Google c4-highmem-144-lssd 上测试，配置为 144 CPU cores 和 1116 GB memory；client/auditor 在 18 GB RAM、12-core Apple M3 Pro 的 MacBook Pro 上单线程测试；曲线使用 Bn254；index assignment 使用 Schnorr signature-based VRF。测试两个 dictionary sizes：2^24 entries 和 2^30 entries；overprovisioning factor α=4，因此 2^30 capacity 的底层 polynomial size 为 2^32（来源：正文，Section 5）。

所有 Section 5 的报告数值都是 zk-IRONDICT。论文还指出 privacy 主要影响 server lookup 和 consistency proof：小 dictionary 上，非 zk IRONDICT 可把 server lookup/consistency time 从 10 ms 降到小于 1 ms，约 10× improvement（来源：正文，Section 5）。

### 5.1 Server costs

Server benchmark 覆盖 Index assignment、value update、lookup、consistency proofs 和 server key size。

Index assignment 的成本在 1000 updates/sec 以内主要由 dictionary-size 级别的 sumcheck prover 决定。Figure 4 显示，小 dictionary 的 index assignment time 约 10 seconds，大 dictionary 约 15 minutes（来源：Figure 4；正文，Section 5.1）。

Value dictionary update 成本只依赖 batch size，主要是对 sparse update polynomial 做 MSM。对于 hundreds 到 thousands 的 batch，小 dictionary 约 2 seconds，大 dictionary 约 2 minutes；对应 BB message 为小常数，小于 1 kB per batch（来源：Figure 4；正文，Section 5.1）。

Lookup 和 consistency 都需要在 Boolean hypercube point 打开两个 polynomials，因此 server cost 基本相同。小 dictionary server time 约 15 ms，大 dictionary 约 30 ms（来源：Figure 4；正文，Section 5.1）。

### 5.2 Client costs

Client 侧评估 lookup 和 value consistency。两者都主要由两个 PCS verifications 主导，因此性能接近。Figure 5 显示，在小、大 dictionary 上 lookup verification time 都小于 30 ms；client key size 小于 1 MB；lookup proof communication 小于 5 kB（来源：Figure 5；正文，Section 5.2）。

### 5.3 Auditor costs

Auditor cost 主要由 random point 上的 PCS opening verification 决定；sumcheck proof 的 logarithmic field operation 成本相对可忽略。Figure 6 显示，小、大 dictionary 上 auditor 验证单个 epoch 都小于 35 ms，audit proof size 小于 8 kB。这是论文支持 lightweight self-auditing 的核心实验依据（来源：Figure 6；正文，Section 5.3）。

### 5.4 Setup size

SRS 是 IRONDICT 的重要代价。小 dictionary 需要小于 6 GB SRS，大 dictionary 需要小于 350 GB SRS。论文指出 Filecoin 已生成约 12 GB SRS，而本文 large dictionary 的 SRS 明显更大（来源：正文，Section 5.4）。

在 Google c4-highmem-144-lssd 上，为 2^30 users 生成 SRS，即底层 polynomial size 2^32，耗时接近 1 hour；若 10 servers 共同做 sequential MPC ceremony，总成本约 110 USD，总耗时约 10 hours。KZH SRS 是 updateable，可通过新 ceremony 周期刷新（来源：正文，Section 5.4）。

### 5.5 Comparison with WhatsApp AKD

论文用同一硬件 benchmark WhatsApp authenticated key directory（AKD），其基于 SEEMless 和 Parakeet。由于 AKD 在 1 billion entries 下内存耗尽，实验只测到 100 million entries，而 zk-IRONDICT 使用超过 1 billion entries；这实际上有利于 WhatsApp AKD。两者 throughput 均设为 1000 new users/sec 和 1000 updates/sec（来源：正文，Section 5.5）。

Table 1 显示：WhatsApp AKD lookup client/server time 分别为 0.5 ms / 1 ms，zk-IRONDICT 为 29 ms / 33 ms；WhatsApp consistency client/server time 为 8 ms / 13 ms，zk-IRONDICT 为 29 ms / 33 ms。Auditor 方面，WhatsApp AKD server time 为 60 s、client time 为 11 s、proof size 为 1200 MB；zk-IRONDICT server time 为 900 s、client time 为 0.035 s、proof size 为 0.008 MB。论文据此得出 zk-IRONDICT audit proof size 小 150000×，audit verification time 快 300×，代价是 lookup 和 consistency 延迟上升到约 30 ms 量级（来源：Table 1；正文，Section 5.5）。

论文还强调，WhatsApp/SEEMless/Parakeet 的 consistency 依赖取回整个 value history；Table 1 中 WhatsApp consistency 假设 key changed 10 times，因此其 consistency check 随变化次数线性增长，而 IRONDICT 的 consistency check 与变化次数无关（来源：Table 1）。

## Ethical Considerations

作者认为该技术属于 general-purpose cryptographic primitive，目标是提升大规模基础设施的 accountability、integrity 和 user privacy，因此未看到直接伦理风险（来源：正文，Ethical Considerations）。

## Open Science

论文遵循 USENIX open science policy，公开 artifact，代码库地址为 `https://github.com/alireza-shirzad/iron-key`（来源：正文，Open Science）。