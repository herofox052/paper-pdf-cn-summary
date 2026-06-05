## 总体概括

这篇文章的大致领域是 5G delegated authentication 与 AKMA（Authentication and Key Management for Applications）协议安全。它要解决的问题是：现有 5G AKMA 将 UE-AF 会话密钥派生和用户标识处理集中在 AKMA Anchor Function（AAnF）上，一旦 AAnF 被攻破，攻击者可能窃听 UE 与 AF 的通信、冒充用户，并通过 SUPI、A-KID 或访问模式关联用户身份与应用活动。

研究动机来自 3GPP TR 33.835 中与协议层相关的 Key Issue #3、#5、#6、#7、#16。作者认为，AKMA 既要让 AF 不维护私密认证数据库，也要避免额外硬件，同时还要在 AAnF 可能被攻破时保证 UE-AF end-to-end security、用户跨 AF unlinkability，以及 MNO/core network 在合法场景下的 traceability。

作者的核心方法是提出 E2E-AKMA：用 Two-Party Oblivious Signature（2POS）把签名私钥拆分为 UE 持有的 SK1 与 AAnF 基于 SUPI 派生的 SK2；AAnF 参与签名但看不到最终签名与 UE 使用的具体账户密钥，UE 不能单独签名，AAnF 也不能单独签名。同时，AAnF 将 SUPI 用 core network 公钥加密为 tag，AF 在存储前 re-randomize 该 tag，使 AF 不能读取 SUPI，AAnF 也难以通过 tag 追踪账户，而 core network 仍可在合法需求下解密追踪。

重要成果包括：E2E-AKMA 在形式化模型下证明 Authentication、Key-indistinguishability、AAnF-unlinkability、AAnF-indistinguishability、AF-unlinkability 与 Traceability；实测登录总时延为 464.12 ms，相比 5G AKMA 的 424.01 ms 增加 40.11 ms，即约 9.4% overhead，相比 AKMA+ 的 424.43 ms 增加 39.69 ms，即约 9.3% overhead（来源：Table 2）。实验使用 iPhone 15、真实 SIM card、真实 5G 网络、云端 HN/AF demo server，表明协议无需修改现有 SIM card 基础设施（来源：正文，Section 6）。

## 1. Introduction

论文首先介绍 AKMA 的三方结构：Home Network（HN）由移动运营商管理，User Equipment（UE）包含 SIM card，Application Function（AF）代表应用服务提供商。AKMA 的目标是让 AF 将用户认证委托给 HN，从而避免维护单独的机密认证数据库，并相比 password 或 SMS OTP 提供更好的安全性与便利性。

论文指出核心风险在于 AAnF 虽在 HN 内部但位于 5G core network 边界之外，不具备与核心网组件同等的信任假设。现有 AKMA 中 UE-AF session key 可被 AAnF 获得，因此 AAnF compromise 会导致通信窃听、会话密钥泄漏和用户冒充。另一个风险是 SUPI 与用户真实身份直接关联，若暴露给 AF 或被 AAnF 用于关联访问模式，会泄漏用户行为隐私。

### 1.1 Our Contributions

作者提出 E2E-AKMA，目标是在 AAnF 被临时攻破的威胁模型下仍保证 UE-AF end-to-end security。攻击者若想成功冒充用户，需要同时 compromise UE 与 AAnF，或 compromise UE 并获得 SIM card；单独 compromise AAnF 不足以生成有效认证材料。

隐私方面，E2E-AKMA 使被攻破的 AAnF 不知道 UE 正在访问哪个 AF 或哪个账户；不同 AF 即使 collude，也不能把多个账户关联到同一 UE；同一 AF 内多个账户也不能被追溯为同一 UE。同时，5G core network 仍保留将 AF 账户映射回 SUPI 的能力，用于 lawful interception、审计与监管需求。

部署性方面，E2E-AKMA 保留 AKMA 的两个优点：AF 不需要维护大规模 confidential data repository，也不需要除标准 SIM card 之外的额外 secure hardware。实验显示 E2E-AKMA 登录时间为 464 ms，较原始 5G AKMA 仅有约 9.4% overhead（来源：正文，Section 1.1；Table 2）。

### 1.2 Technique Overview

技术路线有五点。第一，UE 可通过 TLS certificate 单向认证 AF，因此协议重点解决 AF 如何认证 UE。第二，私钥被分布式管理：UE 存 SK1，AAnF 基于 SUPI 与 KAAnF 派生 SK2；访问 AAnF 的 share 需要经 5G AKA/SIM-based authentication。第三，2POS 让 UE 与 AAnF 交互生成标准 ECDSA signature，但 AAnF 看不到最终签名，也无法区分 UE 为哪个账户使用哪个 SK1。第四，UE 为不同 AF/账户生成不同 PKS，使 AF 视角下账户公钥彼此独立，防止 cross-AF tracking。第五，AAnF 将 SUPI 加密成 tag，AF 对 tag 做 re-randomization 后存储，使 AF 无法解密，AAnF 也难以用恶意 ciphertext 追踪用户。

论文还将 AF identity 与 challenge 一起 hash 后签名，防止 phishing 场景中恶意 AF′ 转发合法 AF 的 challenge 来欺骗 UE。

### 1.3 Related Work

与 AKMA+ 相比，作者认为 AKMA+ 仍依赖 AAnF 集中存储 AKMA anchor keys，AAnF compromise 后攻击者可派生 application keys、解密历史会话并冒充用户。AKMA+ 为 indistinguishability 需要为 k 个用户、每人 n 对 key-identifier 管理 N = n × k 个 shuffled pairs，计算开销随 n 线性增长，在 n = 500 时达到 78.206 ms（来源：正文，Section 1.3）。Table 1 总结了 5G AKMA、AKMA+ 与 E2E-AKMA 在 UE storage compromise、AAnF compromise、AAnF 是否无需维护 secure dynamic database 三类属性上的差异，作者主张 E2E-AKMA 同时满足这些目标（来源：Table 1）。

其他相关工作包括 Khan et al. 对 AKMA privacy mode 的改进、Yang et al. 对 5G AKMA 的形式化分析、Akman et al. 的 Privacy-Enhanced AKMA。作者认为这些方案要么需要 SIM card 上执行 group operations 而不易部署，要么仍允许 HN/AAnF 知道用户访问哪个 AF，未解决 HN-side privacy。

## 2. AKMA Protocol Overview

### 2.1 Original AKMA Design Philosophy

原始 5G AKMA 是 UE、HN/AAnF、AF 的三方 delegated authentication。流程是：UE 完成 5G AKA 后，UE 与 AAnF 派生 KAKMA 与 A-KID；UE 访问 AF 时提交 A-KID；AF 经 NEF 向 AAnF 请求 application key；AAnF 用 KAKMA 与 AF_ID 派生 KAF，并连同用户标识信息返回 AF；UE 与 AF 最终得到同一 KAF 用于通信（来源：Figure 1）。这种中心化设计减少 AF 凭据数据库、易接入 5G infrastructure，并支持一次 primary authentication 服务多个 application sessions。

### 2.2 Security and Privacy Challenges

论文将协议层挑战分为 security objectives 与 privacy objectives。安全问题包括：Key Issue #3 中 UE 与 AAnF 缺乏显式 mutual authentication；Key Issue #6 中 AAnF 可访问所有 KAF，成为 UE-AF secure communication 的 single point of failure；Key Issue #16 中 KAF 由静态参数 KAKMA 与 AFID 派生，缺乏 freshness，可能被 replay。隐私问题包括：Key Issue #5 中 SUPI 暴露给 AF 会导致用户身份追踪；Key Issue #7 中 A-KID 等持久标识可能泄漏用户认证行为并支持跨会话关联。

## 3. Modeling Security and Privacy

### 3.1 Security Assumptions and Threat Model

威胁模型考虑三类 adversary：UE 被 malware 或恶意 UE 控制，但 SIM card 通常被视为可信硬件；AAnF 可能因部署在 5G core network 外而被 compromise，且可能不遵守协议；AF 可能泄漏数据或 collude 来关联用户行为。作者假设 5G core network 中 UDM、AUSF、NEF 等核心功能安全，HN 主要作为 secure intermediary，不直接参与 application-layer key derivation。

通信假设包括：UE-HN/AAnF 通过 5G AKA 建立双向认证与保密信道，但 5G AKA 不提供 forward secrecy；UE-AF 通过 TLS 实现 AF server authentication 与 ACCE security；AAnF-AF 通道在 E2E-AKMA 中不作为核心依赖。

### 3.2 Syntax

作者形式化定义 AKMA = (Init, Reg, Login, Trace)。Init 生成公共参数；Reg 支持 UE 在 AF 创建账户并输出 UE 侧 KUE、AF 侧数据库；Login 让 UE 与 AF 输出共享 session key ssk，而 AAnF 输出空；Trace 让 core network 用 SKcore 从 AF 数据库恢复 SUPI，用于合法追踪。

### 3.3 Security Model

模型将 UE、AAnF、AF 抽象为多实例 Turing machines，以账户索引 i 与会话索引 j 表示注册和登录。adversary 能发起协议、corrupt UE、访问 AAnF 状态、corrupt/breach AF、reveal session key，并代表腐败方注入消息。

安全属性包括 Authentication、Key-Indistinguishability、AF-Unlinkability、AAnF-Unlinkability、AAnF-Indistinguishability 与 Traceability。直观上，Authentication 保证 honest UE/AF 只与预期伙伴完成协议；Key-Indistinguishability 保证目标 session key 与随机值不可区分；AF-Unlinkability 防止 AF 或 AF collusion 跨服务关联同一 UE；AAnF-Unlinkability 与 AAnF-Indistinguishability 防止恶意 AAnF 将 SUPI、账户与访问 AF 关联；Traceability 保证 HN/core network 在合法需求下能从 AF 数据库映射回 SUPI。

### 3.4 Correspondence to 3GPP Key Issues

论文将上述形式化属性映射回 3GPP key issues：UE-AAnF 通过 UE-HN 5G AKA 与 HN-AAnF 安全信道实现 mutual authentication，对应 Key Issue #3；Authentication 与 Key-Indistinguishability 解决 UE-AF secure communication，对应 #6；session key forward-security 风格的不可区分性缓解 application key freshness，对应 #16；AF/AAnF unlinkability 与 traceability 的组合平衡 user privacy 与运营商功能，对应 #5；AF-Unlinkability 阻止 A-KID 等持久标识在 control/data traffic 中被用于 correlation attacks，对应 #7。

## 4. Two-Party Oblivious Signature

本节提出 2POS。它类似 two-party threshold signature，但只有 P1 获得最终签名；并且在本文场景中 P1 可有多个 secret keys，P2 只有一个长期 secret key，协议要求 P2 无法区分 P1 使用哪个 secret key。这一性质是 E2E-AKMA 防止 AAnF 关联用户账户的关键。

### 4.1 Definition of 2POS

2POS = (Setup, KeyGen, Sign, Ver)。Setup 中 P1/P2 生成公共参数，P2 生成长期 SK2/PK2；KeyGen 中 P1 结合自身 SK1 与 P2 的 PK2 生成 2POS public key PKS；Sign 中 P1 与 P2 对 P1 选择的消息交互签名，P1 输出 σ2POS，P2 无输出；Ver 与标准签名验证一致。

### 4.2 Security

2POS 的安全性包括 P1-Unforgeability、P2-Unforgeability、P2-Indistinguishability 与 Untraceable。P1-Unforgeability 表示即使攻击者有 P1 share，也不能不与 honest P2 交互就伪造新消息签名；P2-Unforgeability 表示即使 P2 恶意，也不能在 honest P1 不输出签名的情况下获得有效签名；P2-Indistinguishability 保证恶意 P2 不能判断自己正在与哪个 P1 key 交互；Untraceable 保证外部 adversary 不能从 2POS public key 识别生成它的 P1-P2 组合。

### 4.3 Construction of 2POS

具体构造基于 threshold ECDSA，并用 Paillier encryption 提供 homomorphic operations。P1 将与 sk1 相关的值用 Paillier 加密发送给 P2，P2 只能在 ciphertext 上进行同态计算，无法解密也无法独立得到最终 signature。协议使用 zero-knowledge proof 与 committed non-interactive zero-knowledge functionality 来证明离散对数知识、约束随机数与中间值正确性。最终 P1 解密并得到标准 ECDSA signature (r, s)，验证通过后输出。

## 5. E2E-AKMA

E2E-AKMA 将 2POS 嵌入 AKMA 注册、登录与追踪流程。Figure 2 给出了 AF、UE、AAnF 三方在 Registration 与 Login 中的交互，UE-AAnF 通信通过 5G AKA/HN relay，UE-AF 通信通过 TLS（来源：Figure 2）。

### 5.1 Construction Details

在 Init phase，协议生成签名与加密相关参数；每个 AAnF 生成签名密钥对 (PKAAnF, SKAAnF)，AF 预置所有 AAnF public keys，AAnF 保存 KAAnF 用于基于 SUPI 派生 SK2。

Registration phase 中，AF 先向 UE 发 challenge C；AAnF 用 KDF(KAAnF, SUPI) 派生 SK2，并给出 PK2 与 DLOG proof；UE 验证后运行 2POS.KeyGen 得到 SK1 与 PKS。UE 生成 UID，计算 h1 = H(idAF || C || PKS || UID)，AAnF 对 h1 与加密 SUPI 的 tag 进行签名 σAAnF。随后 UE 与 AAnF 运行 2POS.Sign，对 h2 = H(idAF || C) 生成 σ2POS。UE 把 σAAnF、σ2POS、tag、UID、PKS 发给 AF；AF 验证两个签名后对 tag re-randomize 成 tag′，并存储 [UID, PKS, tag′]。UE 与 AF 用 trans = C || σ2POS 派生 ssk = H(trans)（来源：Figure 2）。

Login phase 中，AF 发 challenge C，UE 计算 h3 = H(idAF || C)，与 AAnF 运行 2POS.Sign 得到 σ2POS；AF 用 UID 查出 PKS 并验证签名，成功后双方同样用 H(C || σ2POS) 得到 session key（来源：Figure 2）。Trace algorithm 中，core network 用 SKcore 解密 AF 数据库中的 tag′，恢复 SUPI，用于合法追踪。

### 5.2 Security Analysis

论文给出六个 theorem。Theorem 1 证明 Authentication，依赖 2POS correctness、P1-UNF/P2-UNF 与 AF challenge 不重复；Theorem 2 证明 Key-indistinguishability，session key 来自 random oracle H(C || σ2POS)，攻击者无法预测 AF challenge，也无法伪造有效 σ2POS；Theorem 3 证明 AAnF-unlinkable，依赖 2POS 的 P2-IND 与 re-randomizable encryption 的 malformed ciphertext indistinguishability；Theorem 4 证明 AAnF-indistinguishability，AAnF 无法用 AF 数据库中的 UID、PKS、tag′ 关联 SUPI；Theorem 5 证明 AF-unlinkable，依赖 2POS Untraceable 与 IND-CPA secure re-randomizable encryption；Theorem 6 证明 Traceability，依赖 AAnF signature 的 EUF-CMA security 与 re-randomizable encryption correctness。

## 6. Implementation and Evaluation

实验目标是评估 E2E-AKMA 在真实部署条件下的性能。UE 使用 iPhone 15（A16 processor、real SIM card、iOS 18.1），Golang 实现被构建为 iOS Swift 可链接库；由于没有移动运营商权限，HN 与 AF 以云服务器 demo 形式部署，服务器配置为 8-core Intel Xeon E5-2620 v4 CPU、32GB RAM，位于同一数据中心。UE 通过真实 5G cellular network 连接服务器；HN 与 AF 最大网络带宽为 100 Mbps；测得 UE-HN 延迟约 20 ms、UE-AF 约 20 ms、HN-AF 约 10 ms（来源：正文，Section 6；Table 2 注释）。

运行时间方面，Registration 总耗时 792.95 ms，其中通信 702.80 ms、本地 UE 计算 90.15 ms；Login 总耗时 464.12 ms，其中通信 355.04 ms、本地 UE 计算 109.08 ms。对比实验显示，5G AKMA login runtime 为 424.01 ms，AKMA+ 为 424.43 ms；E2E-AKMA 相比 5G AKMA 增加 40.11 ms，即 9.4% overhead，相比 AKMA+ 增加 39.69 ms，即 9.3% overhead（来源：Table 2）。作者认为 40.11 ms 小于人类通常感知的 100 ms latency threshold，因此用户体验影响可忽略（来源：正文，Section 6）。

服务器吞吐方面，Table 3 给出多线程模式下 HN 与 AF 的 request processing capability：Registration 中 AF↔UE 第 1 轮为 4329.07 requests/s，HN↔UE 三轮分别为 290.66、286.69、82.70 requests/s，AF↔UE 第 2 轮为 481.05 requests/s；Login 中 AF↔UE 第 1 轮为 4776.02 requests/s，HN↔UE 两轮为 319.08、84.27 requests/s，AF↔UE 第 2 轮为 581.65 requests/s（来源：Table 3）。作者指出 HN↔UE login 第二轮 84.27 requests/s 可通过高性能服务器、HSM 常见的硬件加速、load balancing 与 rate-limiting 缓解，不构成根本瓶颈（来源：正文，Section 6）。

## 7. Conclusion

论文总结称，E2E-AKMA 解决了 3GPP 指出的 AKMA 安全与隐私挑战：在 AAnF compromise 情况下仍提供 UE-AF end-to-end communication security，并比 AKMA+ 更具部署可行性，因为它不需要 AAnF 维护 secure dynamic database，也不需要修改 SIM card 或增加额外 secure hardware。

## Ethical Considerations

作者说明实验在受控隔离环境中完成，UE 是作者个人设备，AF/AAnF 服务器来自合法云服务商；实验数据使用 synthetic test parameters，没有访问真实用户数据、SUPI 或个人信息，也没有干扰运营中的 5G 网络。论文避免发布可直接利用的 exploit details，重点放在协议改进。

在 broader societal impact 方面，作者认为 E2E-AKMA 是兼容标准 SIM card 的 optional enhancement，可避免依赖 FIDO 等额外硬件；但会带来额外 power consumption 与 data usage overhead。为平衡隐私与监管，协议保留 Lawful Interception 机制：商业实体或被攻破中间节点不能任意追踪用户，但 core network 仍可解密 tag′ 恢复 SUPI。

## Open Science

作者称已公开实验测试代码，包括 5G-AKMA 与 E2E-AKMA 的测试代码，并计划参与 artifact evaluation；代码 DOI 为 `https://doi.org/10.5281/zenodo.17896393`（来源：正文，Open Science）。

## Appendix A. Preliminary

附录介绍协议使用的基础密码组件。5G AKA 被抽象为 UE 与 HN 基于 SIM card 中共享密钥建立唯一私密 secret key 的机制。Re-randomizable Public Key Encryption 允许任何人把 ciphertext 转换成加密同一 plaintext、但统计上看起来独立的新 ciphertext；论文以 ElGamal encryption 说明 re-randomization，并强调其 malformed ciphertext indistinguishability。附录还定义 ideal zero-knowledge functionality Fzk、committed non-interactive zero-knowledge functionality Fcom-zk，以及 Paillier encryption 的加法同态与标量乘同态性质，用于 2POS 构造。

## Appendix B. Detailed Security Models

附录 B 展开形式化安全实验。它定义实例状态、partner 关系、Start/UE/AAnF/AF/Reveal/Compromise/Corrupt/Breach 等 oracle，以及全局集合 Lcrp、Lrvl、Lcpm。随后分别给出 Authentication、Key-Indistinguishability、AF-Unlinkability、AAnF-Unlinkability、AAnF-Indistinguishability 与 Traceability 的实验定义。核心思想是用可查询 oracle 模拟真实攻击能力，同时约束 challenge session freshness，最终把攻击者成功概率限制为 negligible 或最多 1/2 + negligible。