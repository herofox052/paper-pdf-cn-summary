## 总体概括

这篇文章的大致领域是 secure collaborative documents 与 end-to-end encryption (E2EE)。它要解决的问题是：现有 Google Docs、Microsoft 365、Overleaf、Apple Notes 等协作文档系统常处理敏感内容，但通常不对文档内容提供真正的端到端加密；而已有 E2EE messaging、encrypted cloud storage 或 secure collaboration 方案又不能同时满足协作文档的实时编辑、异步同步、访问控制与形式化安全保证。

研究动机是将 E2EE 从 messaging 扩展到 collaborative documents，并给出既可证明安全、又能落地部署的通用方法。作者首先提出 E2EE Collaborative Documents (E2EE-CD) 的功能、安全与隐私需求，然后用 ideal functionality 形式化这些需求，再证明只要把 convergent reconciliation mechanism 与 E2EE asynchronous broadcast (E2EE-AB) 组合起来，就能得到安全的 E2EE-CD 系统。

作者的核心方法是一个模块化框架：reconciliation mechanism Rec 负责冲突合并和 convergence，E2EE-AB 负责加密广播、权限控制和异步消息传递；随后作者用 Signal group messaging protocol 实例化 E2EE-AB，构造面向 investigative journalists 的 SignalCD，并用 automerge 作为 reconciliation mechanism 实现原型。

重要成果包括：形式化 E2EE-CD 与 E2EE-AB 的 ideal functionalities；证明通用构造 ΠCD[Rec, FAB] 可把 E2EE-AB 的安全性提升为 E2EE-CD 的安全性；证明 Signal-based ΠAB[FSignal] 在 Signal threat model 下实现 E2EE-AB；实现 SignalCD 原型并显示其实时协作足够可行：异步同步约 460 single-character edits/s，双人同步编辑 median end-to-end total latency 约 120 ms，99th percentile 低于 220 ms，单次插入 50,000 characters 的 reconciliation 低于 150 ms（来源：Figure 7、Figure 8、Figure 9；正文，Section 7.1）。

## 1. Introduction

文章指出，E2EE 已在 secure messaging、encrypted email 和 TLS 中广泛使用，但在线协作文档仍常依赖服务端可见的明文内容。协作文档包含个人、财务、健康、知识产权等敏感信息，因此需要 E2EE-CD。

作者的贡献分三类。第一，提出并形式化 E2EE-CD 的功能、安全与隐私需求。第二，提出 generic construction：把 E2EE asynchronous broadcast 与 edit reconciliation mechanism 结合即可实现 E2EE-CD，并证明安全性可从底层 E2EE-AB 直接提升。第三，针对 investigative journalists 的部署需求设计 SignalCD，用 Signal group messaging protocol 实例化该框架，并通过原型实验显示其足以支持 real-time collaboration（来源：正文，Section 1）。

## 2. E2EE Collaborative Documents

### 2.1 E2EE-CD Requirements

作者把 collaborative document 定义为由多个用户编辑的文档，文档可包含 text、images、tables 以及 comments、annotations、suggestions 等 overlay content。权限模型为 `read < write < admin`：admin 可授予权限并管理文档，write/admin 可编辑，read 只能读取。

功能需求包括 Sharing、Archival、Deletion、Collaboration、Asynchronous editing、Concurrent editing 与 Convergence，即用户应能共享文档、归档或删除文档、异步或并发编辑，并在收到同一组 edits 后收敛到相同文档状态。安全需求包括 Participant list unforgeability、Confidentiality 与 Integrity：只有 admin 可改变成员列表，只有 read 权限用户可访问内容，只有 write/admin 权限用户可修改内容（来源：正文，Section 2.1）。

### 2.2 Reconciliation mechanism

协作文档的核心是 reconciliation mechanism Rec。Rec.new() 创建空文档，Rec.apply(doc, edits) 将 edits 应用于文档并解决冲突。作者要求 Rec 满足 strong convergence：从同一文档状态出发的用户，只要接收相同 unordered set of updates，不论应用顺序如何，最终得到等价文档状态（来源：Definition 1）。

文章不尝试改进 reconciliation mechanism，而是将其作为模块使用。作者指出 Google Docs、Overleaf，以及 CRDT 库如 Automerge 和 Yjs 都支持类似 convergence 属性（来源：正文，Section 2.2）。

### 2.3 Approaches to Secure Collaboration

作者比较了 server-side reconciliation 与 client-side reconciliation。server-side reconciliation 如果要在加密数据上操作，通常依赖 homomorphic encryption 或 secure multi-party computation，但现有方案多为 semi-honest security、依赖 non-colluding parties，且性能能否扩展到真实文档大小和编辑频率并不清楚。

client-side reconciliation 让用户互相发送 edits 并在本地合并，更自然地适配 E2EE。CryptPad 与 Capsule 属于这一类，但可能缺少 fine-grained access control 或形式化安全分析。Proton Drive 与 Apple Notes 声称支持 E2EE collaborative documents，但公开构造和安全证明不足。E2EE Git 与 E2EE cloud storage 也不直接满足 near-real-time collaboration，前者需要人工上传/下载与冲突解决，后者常以 whole-file replacement 实现更新，通信开销较高（来源：正文，Section 2.3）。

## 3. A Formal Model of E2EE-CD

### 3.1 Which Threat Model for E2EE-CD?

作者认为不同 E2EE-CD 实例可能基于不同 cryptographic building blocks，因此 threat model 与 leakage 会不同。文章采用 parametrized ideal functionality：用 threat model 与 leakage 参数刻画不同实例，而不是为每个系统重写完整模型。

本文 threat model 只考虑 malicious server，用户假设为 honest。该假设适合 investigative journalists 的用例，因为记者只会与可信同事共享敏感文档（来源：正文，Section 3.1）。

### 3.2 Model Parameters

模型参数包括 access control、rollback 与 leakage。Access control 通过 PermSet 表示，可为 `{⊥, admin}` 这类所有成员均 admin 的模型，也可支持 `{⊥, read, write, admin}` 等细粒度权限。

Rollback attack 指 adversary 将公开演化状态回滚到旧版本，例如回滚权限表。模型用 boolean Rollback 参数表示 adversary 是否允许进行 rollback，并用 THistory 记录权限演化。

Leakage 参数用于区分 fundamental leakage 与实现额外泄漏。所有 functionality 都显式调用 Leak()，同时通过 LCD 描述额外泄漏。例如 SignalCD 在分享文档时可能泄漏用户在 group table 中的 index，但不泄漏 plaintext identity（来源：正文，Section 3.2）。

### 3.3 Ideal Functionalities

Figure 2 给出 E2EE-CD 的 ideal functionalities。FCD.setup 初始化 Docs、T、PermSet、Rollback 与 THistory。FCD.new(uid) 创建空文档并授予创建者 admin。FCD.share(uid, did, uid′, perm, msg) 让 admin 授予或撤销 uid′ 的权限。FCD.edit(uid, did, edits) 只允许 write/admin 用户编辑，并调用 Rec.apply。FCD.download(uid, did) 只允许 read/write/admin 用户下载文档状态。FCD.list_users 与 FCD.list 提供成员和文档列表查询（来源：Figure 2）。

这些 functionality 同时刻画了安全性质：只有 admin 可更新 T，因此满足 Participant list unforgeability；只有具备 read 权限者可通过 secure authenticated channels 得到文档内容，因此刻画 Confidentiality；只有 write/admin 可调用 edit 修改 Docs，因此刻画 Integrity。Rollback 通过 FRollback(did) 建模，在 Rollback=1 时 adversary 可将权限条目回滚到历史状态（来源：Figure 2；正文，Section 3.3）。

## 4. E2EE Asynchronous Broadcast

作者定义 E2EE Asynchronous Broadcast (E2EE-AB) ideal functionality FAB，作为 E2EE-CD 的底层通信模块。FAB 支持创建 broadcast、添加成员、发送消息、接收消息和列出 broadcast channels，并同样参数化 PermSet、Rollback、THistory 与 leakage functions。

Figure 3 中，FAB.new(uid) 创建 broadcast 并赋予 uid admin；FAB.add 允许 admin 添加用户并授予权限；FAB.send 允许 write/admin 用户向 broadcast 发送消息；FAB.rcv 允许 read/write/admin 用户接收队列中的消息；FAB.list 返回用户可访问的 broadcast 列表。该抽象让任意能安全实现 FAB 的 E2EE channel 都可被插入 E2EE-CD 构造，而无需重新分析整个协作文档系统（来源：Figure 3；正文，Section 4）。

## 5. A Generic Construction of E2EE-CD

### 5.1 Construction

通用构造 ΠCD[Rec, FAB] 将每个 collaborative document 对应为一个 E2EE-AB broadcast channel。文档 edits 通过 FAB 发送，用户本地用 Rec.apply 合并 edits。由于 Rec 满足 convergence，本地分布式合并与集中式合并在最终文档状态上等价。

Figure 4 描述协议：ΠCD.setup 初始化用户 LocalStorage 并调用 FAB.setup；ΠCD.new 创建 broadcast，并把 broadcast id 作为 document id；ΠCD.share 调用 FAB.add 添加用户，并把当前 document state 发送给新用户；ΠCD.edit 调用 FAB.send 发送 edits；ΠCD.download 循环调用 FAB.rcv 接收 edits，并用 Rec.apply 更新本地文档；ΠCD.list 直接调用 FAB.list（来源：Figure 4）。

该设计将协作语义与安全通信解耦：Rec 决定文档类型、编辑操作和冲突合并语义；FAB 决定 E2EE、权限控制、异步传递、leakage 和 threat model（来源：正文，Section 5.1）。

### 5.2 Correctness and Security

作者证明 Lemma 1：若 Rec 是 convergent reconciliation protocol，则 ΠCD[Rec, FAB] 在 FAB-hybrid model 中安全实现 FCD[Rec, PermSet, Rollback, LCD]，并继承 Table 1 中定义的 leakage、PermSet 与 Rollback（来源：Lemma 1；Table 1）。

证明思路是通过 hybrids 逐步把 ΠCD.new、ΠCD.share、ΠCD.edit、ΠCD.download、ΠCD.list 替换为对应 FCD functionality，并利用 did=bid、LCD 与 LAB 的对应关系说明 adversary 视图不变（来源：Appendix A.1）。

## 6. SignalCD: E2EE-CD for journalists

### 6.1 Requirements

针对 investigative journalists，作者在通用 E2EE-CD 需求之外提出额外部署需求。功能上，系统必须支持 Sharing 与 Asynchronous editing，使记者能添加同事并在不同时在线时继续协作。安全上，系统需要 Confidentiality、Integrity 和 Participant list unforgeability，防止服务器读取、篡改内容或伪造成员。

部署需求包括 Minimal infrastructure、No new trust assumptions 与 Simple key management：记者通常无法自建完整基础设施，希望复用已有可信平台，并避免复杂密钥管理。SignalCD 因此选择 Signal group messaging protocol 作为 asynchronous broadcast channel（来源：正文，Section 6.1）。

### 6.2 The Signal group messaging protocol

Signal group messaging protocol 由 two-party Signal protocol FSignal 与 Signal private group system 组成。FSignal 提供 forward security 与 post-compromise security 等强保证，并已有形式化分析。Signal private group system 将 group 建模为成员之间的逻辑 two-party Signal channels，同时用 encrypted group tables 存储成员与权限。

创建 group 时，用户生成 group master key gmsk，并派生 group secret parameters gsk 与 group public parameters gpp。group table T[gid] 存储 encrypted user ids `ct ← Enc(gsk, uid)` 及权限。单个 table entry 通过 authenticated encryption 保护，但 Signal 当前不保护整张 table 的完整性，因此无法抵御服务器删除或恢复 table entry 的 rollback attack。Signal 也只支持 admin-level permissions（来源：正文，Section 6.2）。

发送消息时，用户用 anonymous credential presentation cred 向服务器证明自己是 group member，服务器验证后返回 group table，用户解密成员列表并通过 Signal channels 向成员发送消息。实际 Signal group system 使用 sender keys 提高效率，使群发消息从随成员数线性发送降为常数级发送（来源：正文，Section 6.2）。

### 6.3 E2EE-AB from Signal group messaging

作者定义 ΠAB[FSignal] 来实现 FAB。Figure 5 中，ΠAB.setup 初始化 Signal group messaging、group table T 和 THistory，并设置 `PermSet = {⊥, admin}`、`Rollback = 0`，因为 Signal 只支持 admin 权限且不抵御 group table rollback。

ΠAB.new 生成 gmsk、派生 gsk/gpp、加密创建者身份并创建 group table entry。ΠAB.add 允许 admin 添加 uid′，并通过 SendMsg 发送 `(gid, gmsk)` 给新成员。ΠAB.send 先通过 ΠAB.auth 检查权限，再解密 group table 中的成员 ct′ 并用 SendMsg 发送 msg。ΠAB.receive 检查 read/write/admin 权限后，从有 write 权限的成员处 RecvMsg。ΠAB.auth 用 anonymous credentials 验证成员身份并返回 group table 中对应权限（来源：Figure 5；正文，Section 6.3）。

### 6.4 Access Control, Threat Model, Leakage

SignalCD 的 threat model 假设用户 honest-but-curious 且相互信任，服务器 malicious 但受 Signal 原本安全模型约束。Signal protocol 可抵御读取、注入、重排和篡改消息，并保证消息 confidentiality 与 integrity；但 Signal private group system 对整张 group table 没有 rollback protection，因此 SignalCD 明确设置 Rollback=0，只在无 rollback adversary 的模型下声称安全（来源：正文，Section 6.4）。

Table 1 给出 leakage 映射。FCD 层的新建、认证、分享、下载、编辑、列表分别映射到 LAB.new、LAB.auth、LAB.add、LAB.rcv、LAB.send、LAB.list。Signal-based instantiation 泄漏包括 group table index、message/edit size，以及 Signal two-party protocol 的 epoch_id、msg_num、N 等信息。例如 LCD.edit 最终泄漏 `|edits|, epoch_id, msg_num, N`，LCD.share 泄漏 `|doc|` 以及相关用户在 T[gid] 中的 index（来源：Table 1）。

作者证明 Lemma 2：ΠAB[FSignal] 在 FSignal-hybrid model 中安全实现 FAB，leakage 如 Table 1，`PermSet = {⊥, admin}`，`Rollback = 0`。结合 Lemma 1 得到 Corollary 1：若 Rec convergent，则 SignalCD 安全实现 FCD（来源：Lemma 2；Corollary 1）。

## 7. Practicality of SignalCD

作者实现了 SignalCD 原型，使用 third-party client `signal-cli` 与 Signal servers 交互，使用 `automerge` 作为 reconciliation mechanism，并复用 `crdt-benchmarks` wrapper 方便评估 CRDT 库。原型、benchmark 与 evaluation scripts 开源于 `https://github.com/spring-epfl/signal-collaborative-documents`（来源：正文，Section 7）。

Figure 6 展示用户流程：SignalCD 作为用户 Signal account 的额外设备，通过 QR code 绑定已有 Signal 账号；创建新文档时创建新 Signal group；编辑时本地调用 automerge 应用 update，再序列化 edit 并发送到对应 Signal group；收到 group message 后反序列化为 update 并用 automerge 合并；分享时用户输入 phone number 或 Signal username，SignalCD 将对方加入对应 group（来源：Figure 6；正文，Section 7）。

### 7.1 SignalCD benchmarking

实验回答三个问题：SignalCD 是否适合 asynchronous collaboration，是否支持 real-time synchronous collaboration，以及是否随用户数扩展。

实验设置是在 MacBook Pro M2 Max、32 GB RAM 的 Docker container 中运行，网络配置包括 slow：30 ms latency / 5 Mbit s−1 bandwidth，近似 4G；fast：5 ms latency / 60 Mbit s−1 bandwidth，近似 WiFi。实验使用两个 Signal accounts，通过 Signal group 收发消息。作者说明 benchmark 偏保守：两个用户运行在同一容器同一机器上，使用 signal-cli 带来额外 websocket 或 child process 开销，并且每个 character edit 都发送一条 Signal message，而不是 batching（来源：正文，Section 7.1）。

异步协作实验中，U1 先进行一系列 single-character edits，U2 后上线并拉取所有 edits。使用来自 Kleppmann and Beresford 的 real-world editing trace。结果显示，启动 signal-cli 约需 2.4 s，此后 U2 接收 edits 速率约 460 edits/s，即使 slow connection 也可达到该水平（来源：Figure 7；正文，Section 7.1）。

同步协作实验模拟两个 skilled typists：U1 每 200-300 ms 输入一个字符，约 200-300 characters/min；U2 每 100-400 ms 输入一个字符，约 150-600 characters/min。每个字符作为 Rec update 发送。单个 update 的 reconciliation 总是低于 2 ms，相比 network latency 可忽略。对 U1 与 U2 各 100 条 single-character edits 统计，排除前 10 条 warm-up messages 后，median end-to-end total latency 约 120 ms，99th percentile 低于 220 ms。因此几乎所有情况下，一方输入下一个字符前，另一方已收到、解密并合并上一个字符（来源：Figure 8；正文，Section 7.1）。

用户数扩展方面，作者无法实测超过两个用户，因为需要多个不同 phone number 注册 Signal accounts。但由于 Signal sender keys，发送端加密延迟不随用户数增长；接收延迟也由每个用户独立处理消息，不随群组大小增长；主要增长来自服务器向更多成员分发 ciphertext。作者估计 N 用户时 median server latency 介于 120 ms 与 N·120 ms 之间，实际 Signal server 并行分发，应更接近双人测量值（来源：正文，Section 7.1）。

edit size 扩展实验测量插入 1 到 50,000 characters 时 reconciliation update 应用时间。插入 50,000 characters 约对应 7,000-12,000 words，而本文约 14,500 words。结果显示超过 1,000 characters 后增长呈 superlinear，但即使一次插入 50,000 characters，reconciliation 仍低于 150 ms（来源：Figure 9；正文，Section 7.1）。

## 8. Final remarks

文章总结称，本文为 E2EE-CD 的需求与构造提供了形式化处理，证明 E2EE asynchronous broadcast channel 足以构建安全 E2EE-CD。SignalCD 作为面向 investigative journalists 的实例，表明该框架在真实工作负载下具有可行性。

未来工作包括形式化更强安全性质，如 forward security、post-compromise security、hybrid/post-quantum security 与 metadata-hiding；探索更多 E2EE-AB 构造以支持更通用、更高负载的协作文档场景；以及将 SignalCD 原型扩展成带 user-friendly interface 的完整应用，并与 journalists 做 usability testing（来源：正文，Section 8）。

## 9. Ethical Considerations

作者讨论 E2EE 的伦理影响：E2EE 可保护用户免受监控与审查，但也可能被恶意行为者用于有害活动。文章立场是 E2EE 的社会收益大于潜在危害，开发安全和隐私保护工具总体上对社会有益。

作者选择 investigative journalists 作为目标用户，因为调查记者揭露腐败、违法行为和公共政策问题，同时比普通用户更容易受到监控和审查，也有保护来源与协作者隐私安全的强需求。原型测试使用公开 editing trace，不使用敏感数据；使用 Signal live servers 的开销被认为可忽略（来源：正文，Section 9）。

## 10. Open Science

作者公开 SignalCD 原型与 benchmark artifact，地址为 `https://github.com/spring-epfl/signal-collaborative-documents`，另有 Zenodo artifact。复现实验需要 registered SIM cards 收发 Signal messages；artifact 包含两个 SIM card 的 registered configurations，但 Signal 更新可能需要重新 link accounts。作者提供 multi-platform Docker setup，支持 Linux/MacOS 与 x86_64/ARM，并提供网络带宽/延迟限制配置与自动运行 benchmark、重生成 figures 的 scripts（来源：正文，Section 10）。

## Appendix A. Proofs

### A.1 Proof of Lemma 1

Appendix A.1 证明通用构造 ΠCD[Rec, FAB] 的 correctness 与 security。Correctness 依赖 Rec 的 convergence：用户最终接收同一组 edits 后，无论顺序如何都收敛到同一文档状态。Security 通过 hybrid sequence 展开，逐步替换 new、share、edit、download、list，并利用 construction 与 ideal functionality 的 leakage 对应关系说明 adversary 视图保持一致（来源：Appendix A.1）。

### A.2 Proof of Lemma 2

Appendix A.2 证明 Signal-based ΠAB[FSignal] 实现 FAB。证明使用 anonymous credential 的 anonymity、authenticated encryption 的 INT-CTXT 与 selective opening security，以及 FSignal 对 secure messaging channel 的 UC-realization。最后一个 hybrid 与 FAB 的泄漏一致，因为 LAB.add、LAB.list、LAB.new、LAB.auth、LAB.send、LAB.rcv 已按 Table 1 定义（来源：Appendix A.2）。

## Appendix B. Extensions

### B.1 Document lifecycle

作者说明 Archival 可通过 admin 将所有用户权限改为 read 实现，使文档只读。Deletion 可通过撤销所有用户权限实现，使无人能再调用 download 或其他 functionality。Soft archival/deletion 可在 client-side 隐藏文档并保留恢复可能；Auto-archival/deletion 可根据最后编辑时间自动归档或删除，但需要服务器配合或客户端轮询（来源：Appendix B.1）。

### B.2 Consensual sharing

作者讨论 consensual sharing：客户端可在接受共享前询问用户同意，若拒绝则隐藏文档。更强的问题是如何 cryptographically enforce consent，即只有用户提供同意的 cryptographic proof 后才能被加入文档；作者将其作为 open problem（来源：Appendix B.2）。

### B.3 Ephemeral data

实时协作还可能需要 cursor position、selection、当前在线编辑者等 ephemeral data。这些数据不是文档本体或 edit history，可通过同一 E2EE-AB 发送，也可用独立 broadcast channel 发送，但需要 control headers 区分 update 与 ephemeral data。作者未在 ΠCD 中展开（来源：Appendix B.3）。

### B.4 Metadata hiding

E2EE-CD 保护文档内容，但不一定隐藏 metadata，例如参与者身份、编辑时间、频率和通信模式。作者指出可用 anonymous communication channel 如 Tor 或 Nym 隐藏身份，用 cover traffic 隐藏 timing/frequency，用 padding 隐藏 document/edit size；但这些机制会显著影响性能与可用性，本文仅追求与 Signal group messaging 类似的 leakage profile（来源：Appendix B.4）。

## Appendix C. Additional plots

Appendix C 给出 Figure 10，展示 slow network configuration 下双人并发编辑两秒片段的 staggered latencies。结果显示 SignalCD 支持 real-time collaborative editing：一名用户输入字符后，另一名用户几乎总能在前者输入下一个字符前完成接收与 Rec.apply；若两人几乎同时编辑，两边文档也会在下一次输入前保持一致（来源：Figure 10；Appendix C）。

## Appendix D. Modelling CryptPad

作者用本文框架建模 CryptPad。CryptPad 是 E2EE office suite，其协议基于 2022 whitepaper。新文档创建时用户生成 symmetric encryption key kENC 与 signing key pair，并生成随机 broadcast channel identifier。分享 read/write/admin 权限时分别共享不同密钥材料。编辑时用户用 kENC 加密消息，并用 skSIG 签名 ciphertext，服务器存储并转发给有权限用户（来源：Appendix D）。

### D.1 Parameters

作者认为 CryptPad 可被看作 E2EE-AB 实例。其 reconciliation mechanism 基于 operational transformation，但 whitepaper 未给出完整形式化证明，因此作者假设其满足 convergence。CryptPad 支持 read、write、admin 三种权限，即 `PermSet = {⊥, read, write, admin}`。其 leakage 主要为 message size，不泄漏 SignalCD 中的 group table index 或 epoch 信息；但 snapshotting 会额外泄漏 snapshot 时文档大小和时间。CryptPad 通过生成新 kENC 并重新分享给未撤销用户来处理权限撤销，因此在安全 out-of-band 或 internal encrypted messaging channel 下可抵御 rollback attack（来源：Appendix D.1）。

## Appendix E. E2EE-CD from MLS

作者还讨论用 Messaging Layer Security (MLS) 构造 E2EE-CD。MLS 是标准化 secure group messaging protocol，提供 asynchronous E2EE broadcast，并有 forward secrecy 与 post-compromise security。MLS threat model 假设 actively malicious adversary，客户端本地存储 group membership table，服务器主要 relay messages。

MLS 基础协议支持 read/write，扩展可支持 admin permission。MLS-based E2EE-AB 的 leakage 主要是 message size 与 epoch_id。与 Signal group messaging 不同，MLS 的 TreeSync 结构和 handshake messages 将 group state 绑定到完整操作历史，可检测 rollback，因此在本文模型中可设置 `Rollback = 1`，允许服务器尝试 rollback 而不破坏最终 E2EE-CD 安全性（来源：Appendix E）。