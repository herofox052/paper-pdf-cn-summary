## 总体概括

这篇文章的大致领域是 DNS 安全测量与 DoS 防御，聚焦 DNS self-amplification attacks (SAAs) 对 Open DNS (ODNS) 基础设施的实际威胁。

它要解决的问题是：已有 DNS 测量工具可以扫描 misconfiguration、反射放大风险或单类 resolver 行为，但无法系统地触发、组合和量化 SAA 所需的复杂递归查询模式，也无法在存在 forwarder、multi-egress、anycast、cache 和 load balancing 的真实 ODNS 中准确识别真正执行递归解析的 recursor。

研究动机是：SAAs 可以让攻击者通过少量客户端请求，诱导 recursive resolver 向 authoritative nameserver 发起大量查询，从而把 DNS 自身的递归机制变成 DoS 放大器。作者指出，DNS operator 需要知道哪些 resolver/recursor 是有效 amplifier、它们的 Message Amplification Factor (MAF) 有多高，以及应该优先修复哪些基础设施。

作者的核心方法是设计并实现 DaLens，一个面向 SAA 测量的框架。DaLens 的核心是 programmable reactive nameserver (PRN)，它能根据 QNAME 中编码的 configuration ID 和 instance ID 动态生成 DNS 响应，并维护每个 resolution instance 的状态，从而灵活构造 NS Fetch、NS Chain、CNAME Chain、Dense Delegation (DDLG) 及其组合模式。作者还提出 ODNS 形式化模型、egress enumeration、Egress Anchor、egress grouping 和 resolver-specific composition，用于识别 recursor minimal sets 并估计放大能力。

重要成果包括：作者在三轮 IPv4 扫描中发现大量 open resolver，并最终筛出 307,397 个真实 public resolver；进一步识别出 29K 级别的有效 recursor/minimal sets、110,129 个可确定性触发这些 amplifier 的 forwarder，以及 189,504 个使用多个 upstream 的 forwarder；在 12,539 个 resolver 的组合测量中，90% 的 resolver MAF 低于 100，约 2% 超过 200，最高接近 1,000，说明即使已有相关漏洞披露，ODNS 仍存在显著 self-amplification 风险（来源：正文，Section 5.1；Figure 15；正文，Section 5.2）。

## 1. Introduction

作者首先定义 self-amplification attacks (SAAs)：攻击者通过恶意构造的 DNS zone 和请求，让 recursive resolver 为单个 client request 生成大量面向 authoritative nameserver 的 query。与传统 DNS reflective amplification 不同，SAA 的“火力”来自 resolver 与 nameserver 之间被延长、分叉或循环化的解析过程。

论文强调，现有工具如 MassDNS、ZDNS、AmpMap 或关于 reflective amplification 的测量研究，不能直接用于 SAA：SAA 需要 attacker-controlled nameserver 上安装特殊记录，并协调非常规 query pattern；很多 pattern 还需要非标准 DNS zone 或 non-compliant nameserver 行为。

作者提出 DaLens，并围绕两个问题展开：哪些 DNS resolver cluster 是有效 SAA amplifier，以及它们能达到多高的 MAF。论文贡献包括 ODNS 形式化建模、recursor identification 方法、DaLens 框架，以及首次 Internet-scale SAA 测量。作者报告：在 307K persistent public resolvers 中，发现 29K recursor 可作为 ultimate amplifier，110K forwarder 依赖唯一 upstream 因而可被确定性利用，189K forwarder 有多个 upstream，攻击可控性较弱；在中等放大 pattern 下，超过 10% 的 amplifier MAF 超过 100，一部分接近 1000（来源：正文，Section 1）。

## 2. Background

### 2.1 Domain Name System

本文区分三类 DNS server：authoritative nameserver 负责托管 zone 的 resource records (RRs)；recursive resolver/recursor 代表 client 向 nameserver 查询；forwarding resolver/forwarder 将 client request 转发给其他 resolver。

作者特别澄清术语：resolver 从 client 收到的是 request，向 authoritative nameserver 发出的是 query；resolver 对外发 query 使用的 IP 称为 egress。真实 ODNS 不是扁平集合，而是包含 forwarder-chain、multi-egress recursor、load balancing 和 collaborative resolution 的复杂结构。这个结构会掩盖“哪个实体真正执行递归解析”，因此后文需要专门识别 egress set 和 forwarding dependency。

### 2.2 DNS-related DoS Attacks

作者回顾三类 DNS DoS：传统 reflective amplification、水刑式 Water Torture，以及利用实现缺陷的 algorithmic complexity attacks。本文关注的是 self-amplification vulnerabilities，它们通常不是单一实现 bug，而是由 DNS 标准机制和 resolver 策略共同造成。

论文将代表性 attack primitive 分为三类：Fan-out 包括 NS Fetch；Chaining 包括 NS Chain 和 CNAME Chain；Self-probing 包括 Dense Delegation (DDLG)。对应的 resolution configuration 分别是大量 glueless/out-of-bailiwick NS RRset、链式 NS referral、链式 CNAME rewrite、以及 deep name 的每个 label 都对应一个 NS 记录（来源：Table 1）。作者指出，这些 primitive 可组合，产生乘法级放大效果，是后文 DaLens 测量的基础。

## 3. Methodology

### 3.1 Formalizing ODNS Architecture

作者将 ODNS 形式化为元组 `O = (S, E, U, E)`：`S` 是所有 resolver 集合，`E` 是全局 egress 集合，`U` 是 resolver 间 forwarding relation，`E` 是 recursor 到 egress 的映射。进一步定义 `R` 为 recursor，`F = S \ R` 为 forwarder，`P` 为 probe/client，`O` 为可观测 resolver。

这个模型的意义是把“client -> forwarder -> recursor -> egress -> authoritative nameserver”的路径显式化。Figure 1 用 probe、forwarder、recursor 和 egress 展示了这种结构，也标出后续 R1-R4 recursor 类型（来源：Figure 1）。

### 3.2 Identifying Recursors

作者认为，在 SAA 中真正产生 query workload 的是 recursor 的 egress set，因此需要从 ODNS 中识别 recursor 及其可稳定触发的 egress minimal set。方法包括三步：egress enumeration、egress anchoring 和 egress grouping。

#### 3.2.1 Egress Enumeration

作者把 recursor 按 egress 行为分为四类：R1 是 single egress；R2 是 multiple egress 但通过 IP-based load balancing 可被稳定触发；R3 是 multiple independent egress 且 dispatch 随机或不可预测；R4 是 collaborative egress set，即一次请求可能由多个 backend egress 协同处理（来源：Table 2）。

为绕过 cache，probe 对每个 `(probe, resolver)` 组合发送带 unique deep subdomain 的请求，迫使 resolver 进行完整递归解析，并记录每轮观测到的 egress set。对 R3 这种随机分发场景，作者用统计模型估计达到高覆盖率所需的请求数量，Appendix C 给出了 coupon collector 分析。

#### 3.2.2 Egress Anchoring

Egress Anchor 是从 egress set 到能稳定、唯一触发该 egress set 的 `(probe, resolver)` 对的 one-to-many mapping。若某个 ingress 总是触发同一个 egress set，作者将其作为后续测量该 egress set 的稳定 anchor。

Algorithm 1 形式化了 anchor identification：它根据每轮观测到的是单 egress、多 egress、稳定还是不稳定，将 resolver 归入 anchor mapping `A`、ambiguous mapping `D` 或 confirmed forwarder set `F`。这个过程不一定能区分“resolver 本身是 R1/R2”与“resolver 是只依赖一个 upstream 的 forwarder”，但对 SAA 测量来说，两者在行为上可等价处理（来源：Algorithm 1）。

#### 3.2.3 Egress Grouping

对 R1/R2，minimal set 可以是单个可稳定触发的 egress；对 R3，由于单个 egress 无法稳定隔离，作者把同一 resolver 的所有观测 egress 聚成一个 minimal set；对 R4，则把单次请求中协作出现的 egress union 作为 minimal set。

作者还用 ambiguous mapping `D` 处理 multi-upstream forwarding：如果一个 resolver 的 egress 行为是另一个 resolver 的超集，则更可能是 forwarder，而不是独立 recursor。这样可以把真正适合 SAA 测量的 recursor minimal set 与下游 forwarder 区分开。

### 3.3 Maximizing Amplification Potential

这一节讨论如何估计真实攻击者能从 resolver 中榨取多少 amplification。作者不是只测单个 primitive，而是先测每个 primitive 的阈值，再组合 primitive 得到 resolver-specific high-MAF configuration。

#### 3.3.1 Adversary Models

攻击者被建模为控制 authoritative nameserver 和一组 bot。bot 可以向允许其递归解析的 target resolver 发送 DNS request；攻击者不需要 on-path 能力、IP spoofing 或控制 resolver 本身。攻击者可在自控 nameserver 上部署静态 zone file 或动态生成响应，并通过多个独立 QNAME instance 重复触发同一 primitive。

#### 3.3.2 Resolver-Specific Composition

作者采用类似 CAMP 的两阶段策略：第一阶段用 bounded binary search 测每个 primitive 的可用阈值，例如 rewrite 数量在 `[1, 50]` 范围内搜索，这与 BIND9 默认 `max-recursion-queries` 设置对齐；第二阶段在 breadth 和 depth 两个维度组合 primitive，并在每步根据是否触发 suppression、loop detection 或额外 query 来剪枝（来源：正文，Section 3.3.2）。

这种方法的目标是用较少请求估计每个 resolver 的最大 observable MAF，同时避免大规模测量中不必要地产生过多 query，满足伦理约束。

## 4. DaLens Framework

### 4.1 Design Principles

DaLens 的四个设计原则是 programmability、statefulness、scalability 和 automation。Programmability 允许构造标准 zone file 难以表达的 rewrite、referral、delegation 序列；statefulness 通过 QNAME 中的 per-session identifier 跟踪同一 resolution instance 的进度；scalability 和 automation 用于在多 probe、多 configuration、多 resolver 上自动调度、收集日志和复现实验。

这些原则直接服务于 SAA 测量：如果 authoritative nameserver 不能根据 runtime context 动态响应，就难以可靠触发复杂组合 pattern；如果不能维护 instance state，就无法区分并发 forwarding、retry 或 suppression。

### 4.2 System Components

DaLens 由三个组件组成：programmable reactive nameserver (PRN)、probes 和 manager。Figure 2 给出了整体架构：manager 协调 probes、PRN 和待测 resolvers；probe 发送 request；PRN 根据 resolver query 动态生成响应并记录行为（来源：Figure 2）。

#### 4.2.1 Programmable Reactive Nameserver

PRN 的两个核心抽象是 resolution configuration 和 resolution instance。configuration 定义一组按顺序返回的 DNS response template，由 `conf ID` 标识；instance 表示某次执行，由 `instance ID` 标识。二者编码进 QNAME，例如 `a.conf-x-ins-y.[domain]`。即使启用 QNAME minimization (QMIN)，这个子域也会在同一解析上下文中保留，使 PRN 能持续识别同一 session。

PRN 为每个 instance 维护 counter：resolver 每来一次 query，PRN 根据当前 counter 返回相应 template，然后递增 counter。这使同一个 QNAME 在同一配置下可触发多阶段响应，支持 CNAME chain、NS chain、DDLG 和组合测量。

#### 4.2.2 Probes and Manager

Probe 是无状态 packet generator，从欧洲、北美、大洋洲和亚洲等 vantage point 发送 DNS query。Manager 负责定义实验语义、分配 globally unique identifier、生成 instance ID、下发 configuration、调度任务，并将 probe-side metadata 与 PRN logs 关联起来。

Figure 3 展示了 PRN log format，包括 instance、progress、egress IP、QNAME 和 QTYPE。作者用这些日志重建单个 client request 引发的完整 resolver-side query sequence（来源：Figure 3）。

### 4.3 Case Studies

第一个 case study 是 recursor identification。Probe 对每个 ingress 发送带 unique instance ID 的请求，PRN 记录对应 egress IP。由于每个 QNAME 只查询一次，这能绕过 cache 并触发真实递归解析。对 concurrent forwarding，作者设计包含多个 CNAME template 的统一配置，让并发 upstream 被分流到不同 configuration ID，从 PRN log 中识别同一请求是否被多个 upstream 同时解析（来源：Figure 19）。

第二个 case study 是 MAF measurement。对 fanout，DaLens 统计候选 NS target 上观测到的 distinct query 数；对 referral 和 rewrite chain，DaLens 通过最大 template ID 判断 traversal depth；对 DDLG，如果 resolver 未启用 QMIN 而直接查询 full domain，则通过 unique query 数估计 threshold。组合 pattern 的 MAF 也用类似 counting-based 方法计算（来源：正文，Section 4.3；Figure 20）。

## 5. Measurement Results

### 5.1 Discovery and Preprocessing

作者用 XMap 向所有 public IPv4 address 发送 A-record request，每个 IP 收到两个 UDP 和两个 TCP pseudorandom request，以降低网络问题导致的 false negative。三轮扫描分别在 March 2025、July 2025、August 2025 进行，发现 resolver 数分别为 2,082,889、1,835,277、1,647,158；每轮使用 4 个 probes，最后一轮替换了两个 probe 以增加 vantage point 多样性（来源：Table 3）。

三轮合计发现 3,421,931 个 distinct resolver，但三轮交集只有 780,430，说明 open resolver churn 很高。作者只保留同一轮中从所有 4 个 probe 都可观测的 resolver，因为这种 resolver 更可能长期开放、服务更多 client，也更可能对 SAA 有实际影响（来源：正文，Section 5.1；Figure 4）。

随后作者检查 answer correctness，将响应分为 Correct、Empty、Firewall/IDS 和 Error。大量 Firewall/IDS 类响应会把请求 CNAME 到 sinkhole domain，例如 `sinkhole.paloaltonetworks.com`，但对其他 popular domain 不响应，因此作者将其视为安全设备或被 sinkhole 的终端而非真实 resolver。最终保留三轮均返回正确答案的 307,397 个 genuine public resolver（来源：Figure 5；正文，Section 5.1）。

对 anycast，作者基于 IPinfo Lite 识别 7,764 个 anycast-based recursor，并用约 1,000 个 RIPE Atlas probes 发送 unique instance ID 请求，以估计各自 PoP 和 egress set。每个识别出的 PoP 被当作独立 recursor instance 处理（来源：正文，Section 5.1）。

### 5.2 ODNS Infrastructure

作者对 276,399 个后续 probe 有响应、可可靠执行 egress enumeration 和 attribution 的 resolver 做结构分析。Figure 6 显示，57.34% 的 resolver 触发多个 egress，42.66% 只触发一个 egress，说明 egress multiplicity 在 ODNS 中非常普遍（来源：Figure 6）。

在 recursor type distribution 中，作者识别出 21,344 个 unicast recursor egress sets，占 307,397 个 public resolver 的 6.94%。其中 R1/R2 占 89.64%，R3 占 7.32%，R4 占 3.04%。这说明绝大多数 open resolver 不是完整 recursor，而是 forwarder；真正承担递归解析的 core 很小但关键（来源：Figure 7；正文，Section 5.2）。

Egress Anchor 分析显示，R1/R2/R4 具有稳定 anchor，攻击者可通过这些稳定 ingress 触发对应 egress set。作者最终将 egress 归成 29K minimal sets，并发现 110,129 个 forwarder 会确定性 dispatch 到这些 minimal sets；另有 189,504 个 forwarder 使用多个 upstream，因攻击者难以稳定控制目标 amplifier，相对不那么有吸引力（来源：Figure 8；正文，Section 5.2）。

Egress set size 方面，anycast recursor 的 egress set 明显更大，有的超过 200 个 egress IP；unicast recursor 则更小，超过 90% 少于 5 个 egress，中位数为 1。作者认为大 egress set 代表更强冗余，小 egress set 则更脆弱，因为单个 vulnerable egress 可能影响整个 resolver（来源：Figure 9）。

Concurrent forwarding 方面，作者识别出 7,532 个 resolver 会把同一 client request 并发转发给多个 upstream resolver。这种策略有助于降低 latency，但会把一个 client request 扩展成多个冗余 resolution cascade，从而成为 SAA 的额外 multiplier（来源：正文，Section 5.2）。

### 5.3 Recursor Configurations

这一节测量 21,344 个 unicast recursor 和 7,764 个 anycast recursor 的 primitive-level 行为；对 anycast recursor，结果按对应 PoP 平均（来源：正文，Section 5.3）。

NS Fetch 测量中，接近 50% 的 resolver 会 fetch 超过 10 个 NS records，且非可忽略比例超过 30。由于测试 pattern 最多包含 50 个 NS records，结果只是 lower bound，内部限制更高的 resolver 可能还能 fetch 更多（来源：Figure 10）。

NS Chain 测量中，约 15% 的 resolver 接受长度超过 10 的 referral chain，约 8% 跟随超过 20 个 referral，少量 resolver 接近作者测试 pattern 的 50 长度上限。攻击者可用链式 NS delegation 稳定增加 iterative lookup（来源：Figure 11）。

CNAME Chain 测量中，约 6% 的 resolver 在一次 rewrite 后终止，但超过 85% 会跟随至少 10 次 CNAME redirection，部分 resolver 走完整个长度为 50 的测试链。长尾表明相当一部分 resolver 对深 CNAME chain 仍很宽松（来源：Figure 12）。

Dense Delegation (DDLG) 测量中，多数 resolver 能处理超过 40 层 delegation，约 1% 会经过超过 60 个 distinct authorities，少量接近 protocol-defined maximum。DDLG 每跳放大较低，但结构确定、符合标准解析逻辑，因此适合构造可预测放大测试（来源：Figure 13）。

### 5.4 Estimating Amplifier Power

作者进一步组合 CNAME rewrite 和 dense delegation，评估 compositional amplification。Figure 14 展示 CNAME threshold 与 DDLG threshold 的联合分布：rewrite threshold 更集中，而 DDLG threshold 从 10 到接近 50 更分散。落在两个阈值都很高的 top-right resolver 不多，说明许多 resolver 可能存在跨 primitive 的 global safeguards、per-query caps 或 cycle detectors（来源：Figure 14）。

在 12,539 个 resolver 的组合 pattern 测量中，MAF 呈长尾分布：90% 的 resolver MAF 低于 100，约 2% 超过 200，最高接近 1,000。作者强调组合放大并非简单等于 rewrite threshold 与 delegation threshold 的乘积，但中等单项阈值仍可能在组合后产生严重放大（来源：Figure 15）。

作者还指出，这些 MAF 是保守估计：寻找每个 resolver 的真正最大 MAF 需要更激进 probe，会带来伦理风险，因此留作未来工作（来源：正文，Section 5.4）。

### 5.5 Implications for SAA Vulnerabilities

作者将测量结果解释为三层安全含义。第一，recursor identification 表明 ODNS 存在小而关键的 amplification surface，大量 forwarder 依赖少量 recursor，因此修复目标可以优先集中在这些 recursor/minimal sets。第二，primitive threshold 表明许多 resolver 对 deep referral、NS fetching、alias rewrite 等 known SAA 机制仍很宽松。第三，组合测量说明，即使单项限制中等，primitive 交互也能产生大规模 message expansion。

因此，DaLens 不只是发现“存在漏洞”，还提供了 triage 能力：DNS operator 可以优先修复对下游依赖最多、MAF 最高、最容易被稳定 ingress 触发的 recursor（来源：正文，Section 5.5）。

## 6. Disclosure

作者已向 BIND、Unbound、PowerDNS、Knot 等 DNS vendor，以及 DNS-OARC forum 参与者披露问题。瑞士 National Cyber Security Centre (NCSC) 作为协调披露合作者，向 partner GovCERTs 和 International Watch and Warning Network (IWWN) 发布了 TLP:AMBER+STRICT security advisory，并直接通知了作者所在国家的 DNS operator，包括一个 major global open resolver（来源：正文，Section 6）。

披露后，一些 DNS vendor 已应用 security patch，作者也观察到部分 open resolver 的 amplification factor 降低。DNS-OARC 事件后，已有 IETF draft 提出缓解 amplification vulnerabilities。作者计划继续发布 advisory，帮助 operator 防御 SAAs（来源：正文，Section 6）。

## 7. Related Work

### Measuring ODNS Infrastructure

作者将 DaLens 与 ODNS 基础设施测量研究对比。既有研究关注 open resolver prevalence、错误或恶意响应、egress dependency、transparent forwarder 和 caching 行为，但没有 formalize ODNS resolution structure，也没有系统识别 egress set、anchor 和 scheduling behavior。DaLens 的区别在于用主动测量恢复 resolver chain 结构，并将其服务于 SAA amplifier 识别。

### Measuring DNS-related DoS

传统 DNS DoS 测量多关注 reflective amplification attacks (RAA)、anycast 对 DDoS 的防御效果、DNS 基础设施遭 DDoS 的实际影响。作者指出 SAA 与 RAA 不同：SAA 利用 DNS 协议的递归解析特性，需要测量更多 resolver 内部策略和组合因素。

### Measuring DNS Properties

已有工作分别测量 QNAME minimization、TTL、resolver cache 架构、CNAME chain length、concurrent NS fetch、delegation loop 或 retry 行为。DaLens 的不同点是提供 generic framework，可表达多种 resolver-centric measurement，并支持 stateful、compositional、大规模测量。作者还比较 PolarDNS：PolarDNS 支持自定义响应，但受固定 template 和 one-shot modifier 限制；PRN 则能根据 runtime context 和 multi-stage interaction 灵活生成响应（来源：正文，Section 7）。

## 8. Conclusion

论文总结称，DaLens 是首个专门用于评估 DNS self-amplification attacks 风险的测量框架。其方法能识别 ODNS 中少量但关键的 recursor，它们因大量 downstream dependency 而构成结构性 single point of failure。测量结果帮助 operator 判断应优先修复哪些实体，并按风险排序。作者预期 DaLens 及其扩展将持续用于提升 DNS 基础设施的可靠性与可用性（来源：正文，Section 8）。

## Ethical Considerations

作者按 USENIX Security Submission Policies 的 stakeholder-based ethics analysis 讨论伦理问题。主要 stakeholder 包括 end users、operators/vendors、research community 和 society。作者认为测量请求量远低于 resolver 正常负载，不收集敏感用户数据，并通过 responsible disclosure 增强 operator 和 vendor 的安全意识。

作者采用 Menlo Report 原则：beneficence、respect for persons、justice、respect for law and public interest。具体缓解措施包括：限制请求速率、只使用受控 domain、建立公开网站和 opt-out 机制、与国家安全机构协调披露。Appendix D 量化了查询负载：discovery 阶段每个 resolver 三轮合计收到 48 个 request、产生 96 个 query；recursor identification 阶段每个 resolver 约 180 个 request、2160 个 query 且限速；configuration probing 最坏每个 resolver 25 个 request；amplification estimation 每个 resolver 只收到 1 个 request（来源：Appendix D）。

## Open Science

作者遵循 USENIX Security 2026 Open Science policy，在 Zenodo 提供 artifact repository，包含实验源代码和脚本，永久 DOI 为 `10.5281/zenodo.17832418`。但出于防滥用考虑，工具不会立即完全公开；访问将限制给经验证的 operator、vendor 和 researcher，用于评估自身软件或部署、或进行合法研究。作者还计划将信息页面发展为 privacy-aware、ethics-aware 的 SaaS 平台，只发布 aggregated 和 anonymized statistics，并允许已验证 resolver owner 提交 targeted self-assessment tasks（来源：Open Science）。

## Appendix A. Example Zone Configurations for Primitives

Appendix A 给出四类 primitive 的 zonefile 示例：Fanout 通过多个 NS 记录触发 resolver 查询多个 nameserver；Referral 通过链式 NS delegation 让 resolver 逐级追踪；Rewrite 通过 CNAME chain 延长解析；DDLG 为 deep name 的每一层 delegation 配置单独 authority（来源：Figure 16）。

## Appendix B. Dependency Ordering

Appendix B 讨论如何进一步推断 forwarder 与 recursor 的 dependency ordering。核心观察是 cache exclusivity：recursor 会缓存 recursive resolution 中的 intermediate records，例如 NS 和 A/AAAA；forwarder 只能返回 cached final answer。若对子域请求触发 intermediate record cache hit，则该 server 必然是 recursor（来源：Figure 17）。

作者还利用 latency asymmetry：完整 recursive resolution 延迟高于 cache-based response，而 round-trip time 相对稳定。结合 intermediate cache hit 与 latency pattern，可以辅助区分 forwarder 的 pass-through 行为与 recursor 的 cache-exclusive 行为。

## Appendix C. Egress Coverage Analysis

Appendix C 将 R3/multi-egress 场景建模为 coupon collector problem。若 recursor 有 `n` 个 egress，每个 request 随机选择一个 egress，作者用 inclusion-exclusion 计算 `t` 次请求覆盖所有 egress 的概率。Poisson approximation 显示，`n = 5` 时约需 `t = 19` 个请求达到 90% 覆盖率，`n = 10` 时约需 `t = 45` 个请求（来源：Figure 18；Appendix C）。

## Appendix D. Quantitative Analysis of Measurement Query Load

Appendix D 量化各阶段测量负载。Discovery 阶段三轮、四 probe、每 probe 四 request，使每个 resolver 总计收到 `3×4×4=48` 个 request，并产生 `3×4×4×2=96` 个 query。Recursor identification 阶段进行 45 轮、四 probe，每个 resolver 收到 `45×4=180` 个 request，产生 `45×4×12=2160` 个 query，限速低于 5 QPS（来源：Appendix D）。

Recursor configuration probing 阶段测四种 primitive，binary search 的最坏 request 数为 `6+6+6+7=25`。Amplification power estimation 阶段每个 resolver 只收到一个 request；测量显示 90% resolver 产生少于 100 个 query，约 2% 超过 200，少于 120 个 resolver 超过 300。作者据此认为整体负载在速率和总量上都可忽略（来源：Appendix D）。

## Appendix E. Resolution Configuration

Appendix E 展示 DaLens 的具体 resolution configuration。E.1 说明 concurrent forwarding 检测：entry-point configuration 包含多个 CNAME template，把同一原始请求的并发 upstream 分流到不同 configuration ID，从而避免 PRN counter 状态冲突并识别并发解析（来源：Figure 19）。

E.2 展示 MAF measurement configuration：例如 fanout measurement 中，PRN 返回多个 glueless NS records，每个指向不同 configuration；PRN 记录 source IP、instance ID 和 configuration ID，再按相同 instance ID 重建单次 query session 触发的完整 lookup 集合。Appendix E 还给出 Referral、Rewrite 和 DDLG 的配置模板（来源：Figure 20）。