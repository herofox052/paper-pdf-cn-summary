## 总体概括

这篇文章的大致领域是 DDoS-for-Hire botnet 测量、malware reverse engineering 与网络安全实证研究。它要解决的问题是：为什么一个基于 Mirai 的 Gorilla Botnet 能从 2024 年秋季持续运行到 2025 年夏季，并在 DDoS-for-Hire 市场中表现得比典型 Mirai-based botnet 更稳定、更有效。

研究动机是，Mirai 源码泄露后催生了大量变体，但多数 DDoS-for-Hire 平台生命周期只有数周到数月；Gorilla 是一个例外，在被 law enforcement 关闭前，曾被报告执行超过 300,000 次攻击、覆盖 100 多个国家，并攻击 critical infrastructure、gaming platforms、financial institutions 和 media outlets（来源：正文，Introduction）。

作者的核心方法是结合 Gorilla malware samples reverse engineering、C2 milker、network telescope、netflow analysis、Telegram monitoring、control panel scraping、DStat dashboard scraping 和 self-attacks，对 Gorilla 的感染链、C2 协议、商业面板、攻击向量、目标画像和真实攻击火力做端到端分析（来源：Table 1）。

重要成果包括：作者发现 Gorilla 的长期存活来自两个主要 software development phases、C2 communication 加密/混淆改进、扫描与攻击基础设施分离、centralized infrastructure 补强、定价与营销策略迭代。测量期内作者观测到 740,351 次 DDoS attacks，攻击 146,213 个 unique IP addresses；攻击主要面向 hosting providers 和 ISPs，但也包括 business、education 和 government ASes（来源：正文，Section 5；Table 7）。Gorilla 并不只依赖 botnet，本身还结合 spoofed traffic、DNS amplification 和 centralized servers；在 DStat 测量中最高接近 13 Gbps per concurrent，并观测到 41 Gbps 峰值攻击流量（来源：正文，Section 6.1）。

## 1. Introduction

作者从 botnet 与 DDoS-for-Hire 的演化讲起：Mirai 通过利用 IoT devices 默认凭据展示了 commodity malware 的威力，源码泄露后促成了大量 Mirai forks，并逐渐从攻击工具演化为商业化 DDoS-for-Hire 平台。Gorilla Botnet 是其中一个突出案例，运营时间从 2024 年秋到 2025 年夏，明显长于许多 Mirai-based botnets（来源：正文，Introduction）。

本文的核心问题是解释 Gorilla 为什么成功。作者通过模拟 bot 加入 C2 的 C2 milker，结合 network telescope、netflow records 与 Gorilla malware binaries，系统刻画 Gorilla 的架构、攻击经济、攻击目标和攻击火力。论文贡献包括：系统剖析 infection lifecycle、infrastructure、encrypted C2 protocols 与功能；分析 target profiles 和 attack vectors；实证评估 firepower 与 attack efficacy，并指出 Gorilla 在 botnet 之外还依赖 centralized infrastructure（来源：正文，Introduction）。

## 2. Background

本节介绍 Denial of Service for Hire 和 Mirai Botnet。DoS/DDoS 的基本目标是耗尽目标的 bandwidth、memory 或 processing power；DDoS-for-Hire 降低了攻击门槛，使非技术用户也能租用 botnet 或攻击工具发起攻击（来源：正文，Section 2）。

Mirai 通过扫描使用默认用户名/密码的 IoT devices 进行感染，并通过 C2 server 向 bots 下发命令。Figure 1 展示了典型 Mirai-based DDoS platform：C2 下发攻击命令，bots 扫描并汇报新 vulnerable hosts，infector 利用漏洞并从 hosting server 下载 payload；Gorilla 在这个 Mirai 基础架构上扩展了新的组件和流程（来源：Figure 1）。

## 3. Methodology

作者的目标有三点：理解 Gorilla platform 和 stresser business model，跟踪并刻画它执行的攻击，以及映射其生态系统。方法覆盖 reverse engineering、network traffic analysis 和多源数据收集（来源：正文，Section 3）。

Table 1 汇总了数据源：malware samples 覆盖 2024-09-05 至 2025-07-05；attack commands 通过 C2 milker 覆盖 2024-10-07 至 2025-06-28；scan traffic 通过 network telescope 覆盖 2024-09-05 至 2025-07-14；netflow records 覆盖 2025-03-13 至 2025-06-04；Telegram groups、C2 panel、DStat dashboards 和 self-attacks 分别用于营销、控制面板、攻击规模和 ground truth 分析（来源：Table 1）。

### 3.1 Reverse Engineering

作者对 Gorilla malware samples 做 static analysis，重点枚举 attack vectors、bot 如何连接 C2、C2 communication 和附加功能。分析重点是 ARMv7 binaries，因为这类样本未 stripped，函数名和 system calls 可见，降低逆向难度；这种 ARMv7 未 stripped 的情况在 Mirai-based repositories 中常见（来源：正文，Section 3.1）。

#### 3.1.1 Obtaining Samples

样本来源包括 MalwareBazaar、YARAify、Hybrid Analysis、VirusTotal 和从 botnet 自身下载。作者用字符串 `"gorilla botnet is on the device ur not a cat go away"` 以及 C2 server 作为 Gorilla 样本特征，并构建 Yara rule 持续发现新样本。自动下载从 2025-04-18 开始，每小时下载一次最新 malware，最终获得 134 个 unique samples（来源：正文，Section 3.1.1）。

### 3.2 C2 Milking

作者根据逆向得到的 connection protocols 和 encryption methods 实现 Python C2 milker，模拟 bot 加入 Gorilla C2，但不产生攻击流量。C2 server 在实验期间多次更新，Table 2 列出 S1 至 S9 九个 C2 server，起始时间从 2024-09-06 到 2025-06-10，其中部分 IP 同时托管 malware samples（来源：Table 2）。

作者还运行五个分布在不同 continent/geolocation 的 C2 milkers，验证 botmasters 是否按地理位置或其他条件选择 bots。结果显示 C2 indiscriminately send commands to all active bots，没有发现特定选择机制（来源：正文，Section 3.2）。

#### 3.2.1 Aggregating C2 Commands to Attacks

由于一次“attack”可能由多个连续或重复 C2 commands 组成，作者用 `(duration, vector, target, options)` 作为唯一配置，并把前一次命令过期后 30 秒窗口内的相同命令聚合为同一次 attack event。这个规则反映 victim 视角下连续攻击的体验，作者也经验性验证连续攻击通常落在该 30 秒窗口内（来源：正文，Section 3.2.1）。

### 3.3 Network Telescope

作者使用 80,000 个 passive telescope IPs 观察对 dark IP space 的扫描流量；由于 passive telescope 无法拿到完整 application-layer payload，又部署 2,000 个 reactive telescope IPs，对 TCP SYN 返回 SYN-ACK，以捕获 exploit attempts（来源：正文，Section 3.3；Table 1）。

Gorilla 使用多个 exploits，其中 ADB exploit 会包含 `wget` 命令从 C2 server 下载 Gorilla client。作者通过 reactive telescope 识别 exploit attempts 和下载链接，从而跟踪 Gorilla 的 scanning infrastructure 和最新 malware download server（来源：正文，Section 3.3）。

### 3.4 Netflow Analysis

作者分析 major IXPs 和 ISPs 的 netflow records，以验证 Gorilla 攻击模式和流量规模。由于 netflow 有 sampling、aggregation 和视角局限，作者只分析 victim 位于 netflow provider 网络内部的攻击，避免夸大 botnet 全部能力，因此 netflow 主要用于 validation，而非直接声称完整 firepower（来源：正文，Section 3.4）。

### 3.5 Miscellaneous Data Sources

补充数据包括 Telegram channels、control panel web scraping、DStat dashboards、self-attacks 和 victim testimony。DStat dashboards 每 10 秒 scrape 一次，用于把公开测压端点上的攻击规模与 Gorilla C2 commands 关联；self-attacks 则是在作者自有基础设施上执行 12 次攻击，用于获得 attack composition 的 ground truth（来源：Table 1；正文，Section 3.5）。

## 4. The Gorilla Platform

本节分析 Gorilla 的技术与组织结构。Figure 2 给出平台活动 timeline：包含 Phase 1、平台 downtime、Phase 2、C2 server changes、pricing changes、notable bot updates 和 high-profile attacks 等事件（来源：Figure 2）。

### 4.1 Gorilla Marketplace

Gorilla 以 “Gorilla Stresser” 形式通过 `gorillastress.st` 提供服务，用户可购买 subscription 并发起 DDoS attacks。控制面板显示 attacks today、running attacks、total users、online users 和 network cluster load；作者将这些统计与 C2 milker 数据对比，发现面板统计基本准确，不是单纯营销夸大（来源：正文，Section 4.1）。

控制面板显示 5,355 registered users，但由于 e-mail 不确认且无订阅也能注册，不能等同于付费客户数。Gorilla 还通过 Telegram、YouTube 和 DStat ad banners 营销，Telegram channel `@catmeowatyou` 峰值有 525 subscribers；2025-05-09 管理员曾在 Telegram 请求新的 advertisers，尤其是 YouTube advertisers（来源：正文，Section 4.1；Appendix A.8）。

### 4.2 Evolution of the Gorilla Client

本节说明 Gorilla client 的两个阶段演化。核心变化包括 C2 IP handling、C2 protocol obfuscation/encryption、扫描逻辑从 bot 内部迁移到 centralized infrastructure、attack rate limiting，以及加入 client update / kill attack 等 utility command（来源：Figure 2；正文，Section 4.2）。

#### 4.2.1 C2 Connection

Gorilla client 中连接 C2 的函数名为 `lolxd`。初始版本在 binary 内包含 4 个 C2 IPs，并用基于 Tiny Encryption Algorithm 的 cipher 加密；client 会解密并轮询 IP，直到通过 hardcoded TCP port 38242 建立连接。2024-10-20 后只保留单个加密 IP，2024-11-20 后 IP 变为 plaintext；整个 campaign 中 C2 port 未变化（来源：正文，Section 4.2.1）。

#### 4.2.2 C2 Communication

Gorilla 在 Mirai 简单 C2 protocol 上逐步增强混淆。2024-10-01 起，client 引入 SHA-256 hash 和 byte-wise Caesar cipher，对 Mirai packet 偏移 3 后计算 hash 并前置；同时加入 client-server authentication：bot 发送 ping，接收 4-byte challenge，结合 hardcoded key 与 TEA-encrypted buffer 计算 SHA-256 response（来源：正文，Section 4.2.2；Figure 7；Figure 9）。

Phase 2 起，Gorilla 改用 custom Feistel cipher 加密 commands，payload 结构包括 decryption parameters、SHA-256、key 和 encrypted command，解密后仍是 regular Mirai command。这显著增加了网络层检测和逆向分析难度。2025-02-28 client 又加入 `handle_utility_command`，可让 C2 kill running attacks 或指定 URL 更新 client，但作者测量期间未观察到该功能被使用（来源：正文，Section 4.2.2；Figure 8）。

#### 4.2.3 Scanning

Phase 1 中，bots 像 Mirai 一样扫描 Internet 上 vulnerable Telnet devices，并作为 Internet worm 传播；这会提高扩散速度，但也更容易被 defenders 发现。Phase 2 中，client 内扫描逻辑被完全移除，转而依赖 centralized infrastructure 传播 malware（来源：正文，Section 4.2.3）。

通过 telescope 数据，作者识别出 29 个用于传播 Gorilla infections 的 IPs。Figure 3 显示 Gorilla 扫描 top 10 ports：Phase 1 扫描端口更分散，Phase 2 更集中，尤其针对 ADB TCP/5555，以感染运行 Android 的 set-top boxes 或 routers。2025 年 1 月 downtime 期间扫描活动中断，说明平台当时完全 offline（来源：Figure 3；正文，Section 4.2.3）。

#### 4.2.4 Attack Rates and Limits

早期 Gorilla client 没有 rate-limiting，bots 会尽可能快地发包；这导致 concurrent attacks 会互相稀释攻击能力。2024-11-24 更新后，client 加入 throttle，把每个 victim 的发送速率限制在 3,000 pps。2025 年 4 月的版本将 rate limit 减半到 1,500 pps，但一个月后 C2 通过发送 duplicated commands 恢复等效 3,000 pps（来源：正文，Section 4.2.4）。

Gorilla 的 “concurrents” 本质上是 C2 对同一攻击发送多条相同命令，从而启动多个 attack instances。平台最初每个 attack 对应 2% network load，即最多 50 concurrents；高负载时 operators 把容量提高到 60 simultaneous attacks，每个 attack 对应 1.67% load（来源：正文，Section 4.2.4；Figure 11）。

### 4.3 Subscriptions

Gorilla 提供 “normal” 和 “API” 两类订阅，区别是 API access。2025-05-20 后，最便宜 Basic plan 为 $40 normal / $60 API，允许 1 concurrent、100 秒攻击；最高 Amethyst plan 为 $800 normal / $1,200 API，允许 20 concurrents、1,500 秒攻击。作者观测到 344 次 duration 为 1,500 秒的攻击，这些至少需要 Amethyst plan（来源：Table 3；正文，Section 4.3）。

2025-04-26 曾加入 “Alexandrite” plan，可 30 concurrent attacks，但写作时已移除。2025-05-08 加入 free tier，免费 UDP 或 HTTP 攻击最长 60 秒，且不使用 botnet，只依赖 centralized infrastructure；作者测得 free attack 最大 bitrate 为 300 Mbps。2025-05-20 移除 daily/weekly plans，提高了最低消费门槛。付款支持 Litecoin、USDT、Solana、Tron；Bitcoin 和 Ethereum 需通过 support ticket 或 Signal 联系管理员（来源：正文，Section 4.3）。

## 5. Gorilla DDoS Attacks

测量期间，作者观察到 Gorilla Platform 执行 740,351 次 DDoS attacks，目标为 146,213 个 unique IP addresses（来源：正文，Section 5）。本节分析攻击类型、目标端口、并发与重复攻击、victim AS 类型、高强度攻击和 high-profile cases。

### 5.1 Types of Attacks

Gorilla 包含 Mirai 原有 attack vectors，并加入大量新向量，尤其面向 gaming services 或 DDoS mitigation bypass。Table 4 显示 Gorilla bot 中的 attack vectors：最常用的包括 `udp_plain` 246,276 次、`tcp_bypass` 135,140 次、`udp_discord` 62,884 次、`tcp_ack` 60,103 次、`udp_a2s` 54,667 次、`tcp_syn` 38,968 次、`tcp_ovh` 34,984 次（来源：Table 4）。

用户界面选择的 vector 与 botnet 实际执行的 vector 并不总是一致。2025-06-20 的 self-attacks 映射显示，例如用户请求 `udp_bypass` 时实际发送 `udp_plain`，请求 `udp_fivem` 时实际发送 `udp_bypass`，请求 `tcp_spazz` 时实际发送 `tcp_bypass`；`udp_raknet` 不使用 botnet（来源：Table 5）。这说明 operators 在 backend 调整攻击策略，而不是简单暴露 bot 中所有方法。

### 5.2 Attack Characteristics

Gorilla 同时支持 UDP、TCP 和 lower-layer attacks。作者观测到 60% attacks targeting UDP services，39% targeting TCP services，1% 使用 OSI lower-layer attacks（来源：正文，Section 5.2）。

Table 6 显示 top targeted ports：UDP/80 被攻击 69,744 次，占 8.93%；TCP/443 为 43,963 次，占 5.63%；TCP/80 为 38,141 次，占 4.88%；UDP/53 为 35,368 次，占 4.53%；TCP/22 为 22,080 次，占 2.83%。此外，2.5% attacks 使用 randomized target ports。UDP/6672 和 UDP/30120 分别关联 Red Dead Redemption 2 与 Grand Theft Auto V，结合 FiveM、Discord、TeamSpeak 等 vectors，说明 gaming services 是重要目标（来源：Table 6；正文，Section 5.2）。

Figure 4 显示攻击开始时间在 victim local time 的分布，多数攻击集中在晚间，这进一步支持许多攻击针对 gaming services 的解释（来源：Figure 4）。

### 5.3 Concurrent and Repeated Attacks

许多 Gorilla attacks 持续时间短，用户通过重复启动攻击延长持续时间，或通过 multiple concurrents 增强攻击能力。作者发现 58% attacks 在原攻击过期 30 秒内又启动相同攻击；30% attacks 使用超过 1 个 concurrent（来源：正文，Section 5.3）。

作者观察到 4 次使用 20 concurrents 的攻击，与当时最贵 plan 匹配。这些攻击发生在 3 天内、互不重叠、都针对 hosting providers，暗示可能由同一 actor 执行。最长攻击持续 24 小时，发生在 2025-06-27，目标为 hosting provider（来源：正文，Section 5.3；Figure 2）。

### 5.4 Attack Targets

Gorilla 作为 DDoS-for-Hire 平台，目标由用户选择，因此覆盖面很广。基于 IPInfo AS type 分类，Table 7 显示 victims 和 attacks 主要集中于 Hosting 与 ISP：Hosting 有 70,859 unique victims 和 574,397 attacks；ISP 有 68,028 unique victims 和 175,008 attacks；Business 有 5,684 victims 和 26,613 attacks；Education 有 368 victims 和 1,085 attacks；Government 有 307 victims 和 1,016 attacks（来源：Table 7）。

按 total attack time 排名，OVH SAS 被攻击超过 81 天，Telegram Messenger 为 48 天，Amazon.com 为 40 天，ChinaNet 为 37 天，Google 为 32 天。考虑数据跨度 265 天，OVHcloud 在超过 30% 的测量时间中处于被攻击状态（来源：Table 8；正文，Section 5.4）。

Figure 5 显示 Government 和 Education 目标的 configured attack duration 通常更长，意味着攻击这类机构往往需要更昂贵的 subscription（来源：Figure 5）。按国家看，全部 AS 类型中 US 164,617 次、CN 90,200 次、NL 80,104 次、DE 70,376 次、BH 31,932 次；若只看 Education 和 Government，US 458 次、AE 285 次、RU 264 次、ID 256 次、TH 181 次（来源：Table 9；Table 10）。

#### 5.4.1 High Profile Attacks

作者关联 press releases 与 C2 milker commands，分析了两个 high-profile attacks。

Roularta Media Group 在 2025-06-10 06:21 UTC 至 15:45 UTC 遭遇多轮 volumetric UDP attacks，目标为其 public-facing firewall 的 ports 80 和 300。C2 milker 记录到多个 `UDP plain` commands。受害组织记录到 4 Gb/s 和 3 Mpps，攻击由 3 concurrents、每次 300 秒组成并反复执行，匹配 $120/month 的 Gold plan；攻击影响 Dutch 和 Belgian news sites/apps，并造成印刷设施延误。Geoblocking 无效，因为攻击似乎随 geoblock 移动并继续饱和 uplink（来源：正文，Section 5.4.1）。

SVT Swedish Public Service 在 2025 年 6 月遭遇超过一周的间歇性 DDoS attacks。作者看到 TCP traffic targeting ports 443 和 18264，首次攻击为 2025-06-08，最后一条命令为 2025-06-16；部分攻击持续到 1,000 秒，需要 $400 的 Palladium plan（来源：正文，Section 5.4.1）。

## 6. Measuring the Gorilla Infrastructure

本节解释 Gorilla 攻击为什么有效。作者关注两个问题：通过 DStat services 估计 attack capabilities，以及通过 self-attacks 识别参与攻击的基础设施组件（来源：正文，Section 6）。

### 6.1 Attack Capabilities

DDoS-for-Hire operators 会通过 Telegram 宣传攻击能力，包括把攻击 DStat endpoints 的结果放入 leaderboard，或展示目标网站下线截图。作者抓取多个 DStat websites，并观察到约 2,000 次 Gorilla attacks targeting these services（来源：正文，Section 6.1）。

DStat 数据显示 Gorilla 单个 concurrent 的最大 firepower 接近 13 Gbps。2025-05-01，作者观察到一个 UDP attack 使用 3 concurrents，对应 DStat peak bitrate 为 41 Gbps。2025-05-18，另一次 UDP attack 使用 5 concurrents，峰值 24.5 Gbps，并饱和 endpoint 报告的 25 Gbps uplink，因此真实攻击带宽可能更高（来源：正文，Section 6.1）。

### 6.2 Attacking Controlled Infrastructure

作者在 local ISP 协调下对自有基础设施执行 12 次 self-attacks，覆盖 2025-06-20 时平台可用的所有 attack types。由于 ISP 执行 DDoS scrubbing，数据不完整，因此作者只用它估计 active bots lower bound、attack characteristics 和 control panel options 到 botnet attack types 的映射（来源：正文，Section 6.2；Table 1）。

self-attacks 显示攻击开始后立即有流量到达，但 C2 milker 约 30 秒后才收到 botnet command。Figure 6 显示，在 C2 command 到达前，平台已经通过其他来源产生攻击流量；真正 bots 发送的 packets 长度为 1,428 Bytes，并在收到命令后按指定 30 秒 duration 攻击（来源：Figure 6；正文，Section 6.2）。

攻击组成包括 DNS amplification 与 generic UDP spoofed traffic。DNS amplification 约占这些 packets 的 35%，payload 为对 `collectd.org` 的 ANY query 响应，约 1,200 bytes；generic UDP packets 使用 randomized sources 和小段随机 payload。作者推断这些 spoofed traffic 来自 centralized servers，而不是普通 bots，因为需要位于允许 IP spoofing 的网络；Gorilla uptime monitor 也显示有 “spoofed” network（来源：正文，Section 6.2）。

作者在 self-attacks 中只观察到 220 bots 参与。若每个 bot 按 rate limit 和 payload size 理论产生 33.6 Mbps per concurrent，则 botnet 本身约产生 7 Gbps；但 DStat 观测到 10+ Gbps per concurrent，说明 Gorilla 必须依赖 botnet 之外的 centralized infrastructure（来源：正文，Section 6.2）。

为验证 bots 是否按 3,000 pps 发送，作者利用 Mirai/Gorilla RNG payload 可预测性分析 packet offsets。结果观察到 bots 的 transmission rate 约 3,000 packets per second，与 Section 4.2.4 中 rate-limit 一致（来源：正文，Section 6.2；Appendix C）。

### 6.3 Netflow Measurements

self-attacks 证明 Gorilla attack infrastructure 至少由 botnet 和 centralized infrastructure 两部分组成。botnet 使用真实 source IP 发送攻击流量；centralized infrastructure 则通过 spoofed packets 或 amplification attacks 进行更隐蔽的攻击（来源：正文，Section 6.3）。

作者发现 netflow 可提供攻击流量 lower bound，但不适合直接识别 attack sources。原因是 spoofed sources 会导致 source count 高估，netflow sampling 又导致真实流量欠采样；有些攻击会记录超过 100,000 sources。作者通过在 5-minute windows 内对不同受害者攻击的 source IP sets 取 intersection，过滤 spoofed sources 与 legitimate traffic，并用 source ports 区分 botnet clients 和 amplification hosts（来源：正文，Section 6.3）。

该方法在 Gorilla 最后一个月活动中平均每个 time window 识别约 100 unique hosts。这个数低于 2025-06-20 self-attacks 中观察到的 bots 数量，但提供了可靠 baseline；centralized spoofed component 仍需要更复杂的 traffic fingerprinting 才能测量（来源：正文，Section 6.3；Appendix B）。

## 7. Related Work

本节把 Gorilla 置于 DDoS stresser services、Mirai botnet、IoT botnets、DDoS mitigation 和 booter/stresser takedown 文献中。已有研究分析过 Mirai 的架构、传播、后续变体、botnet 竞争、DDoS-for-Hire 商业模式、stresser 影响和 takedown 效果（来源：正文，Section 7）。

本文相对于已有工作的定位是：现代 stresser services 如 Gorilla 研究较少，已有 Mirai descendants 研究更多关注 propagation 和 infection mechanisms，而不是 DDoS-for-Hire business model 与 attack capabilities。本文通过 Gorilla stresser 的完整测量，补充了对现代 DDoS-for-Hire 平台工程、攻击能力和市场运作的理解（来源：正文，Section 7）。

## 8. Discussion

作者认为 Gorilla 是新一代 Mirai-based DDoS-for-Hire platform：它利用十年 Mirai 系 botnet 开发经验，又积极做 advertising、customer engagement、pricing design 和多样 attack vectors。Gorilla 同时支持 off-path attacks，例如 UDP reflection attacks，也支持 on-path attacks，例如 TCP attacks（来源：正文，Section 8）。

在 Research and Development Cycle 方面，Gorilla 虽源自约十年前的 Mirai software，但通过小规模代码改动显著提升了有效性。Mirai 原本有 8 个 attack vectors，Gorilla 最新版本提供 25 个 functionalities；两个主要 software updates 增加了 attack vectors、淘汰未使用功能，并引入 update functionality，表明 operators 不再把 devices 当作 disposable resources（来源：正文，Section 8）。

在 Resilience 方面，Gorilla 比许多旧 stresser 更能承受 C2 switch。Phase 1 中 C2 switch 后数天内 attack level 即恢复；Phase 2 中几乎没有中断，C2 switches 也更少。作者推断 Gorilla operators 在 C2 hosting selection 上更谨慎。2025-06-28 后，Gorilla Telegram channel inactive，supporting infrastructure offline，作者认为 law enforcement 可能已完成 takedown，但论文中没有官方声明（来源：正文，Section 8）。

在 Marketing Strategies 方面，Gorilla 的 success 不仅是技术结果。operators 通过 high-profile attack demonstrations、free attack capability、discounts 和灵活定价吸引不同预算用户；用户在 C2 update 后不需要重新订阅，也增强了 customer loyalty（来源：正文，Section 8）。

Limitations 是：研究只关注一个成功 DDoS-for-Hire 平台，不能确认 Gorilla 的工程与营销策略是否会被其他平台复制，或复制后是否同样成功；虽然作者结合多种数据源评估 firepower，但仍可能无法获得完整视角，因此报告的是 DDoS impact 的 lower bound（来源：正文，Section 8）。

## 9. Conclusion

论文结论是，Mirai botnet architecture 仍在演化，并支撑出新的 DDoS-for-Hire 市场。Gorilla 之所以成为成功平台，是因为 operators 学会了弥补 Mirai 在 design、deployment 和 operation 上的缺陷：改进 C2 communication，分离 scanning 和 attack infrastructure，优化 C2 server hosting selection，根据用户需求添加新功能，并结合 pricing schemes 与 marketing strategies 提升用户参与和吸引力（来源：正文，Section 9）。

作者认为，未来可将本文的 reverse-engineering 和多源测量方法用于分析类似平台，理解哪些细微工程与运营差异会让 DDoS-for-Hire 服务更成功、更有盈利能力（来源：正文，Section 9）。

## 10. Acknowledgments

论文声明研究受到 Dutch Research Council (NWO) ADAPTIve project 与 European Commission Horizon Europe Programme SafeHorizon project 支持（来源：正文，Section 10）。

## Ethical Considerations

作者强调研究没有主动干预 botnet，除 self-attacks 外只做观察与分析。C2 milker 从 botnet 视角观察 stresser，不接触用户 personally identifiable information；self-attacks 只购买 cheapest tier without API access，并且在 upstream ISP 和 national police agency 同意下执行，选择最小、最短攻击以避免影响第三方（来源：正文，Ethical Considerations）。

对 victims，netflow 数据由网络运营商为 operational purposes 收集，分析在 on-premises 完成，研究者只接收 aggregated and anonymized data。对 infected devices，self-attack traces 中 source IPs 用 Crypto-PAN anonymization；destination IPs 也被 redacted。作者还将 C2 milker 分享给 National Cyber Security Center，用于归因本地受害者遭遇的攻击（来源：正文，Ethical Considerations）。

## Open Science

作者支持 Open Science，并共享除 netflows 和 web scraping data 外的主要 artifacts：C2 milker command logs、malware sample hashes、reactive telescope 观察到的 scanning infrastructure 与 exploit payloads、部分 Telegram advertising messages，以及 self-attacks 的 network traffic logs。为保护 victims 和 infected devices，IP addresses 使用 Crypto-PAN anonymization，destination IPs 被 redacted。共享 artifacts 位于 Zenodo DOI `10.5281/zenodo.17886098`（来源：正文，Open Science；Table 1）。

## Appendix A. Gorilla Botnet Technical Information

### A.1 Reverse Engineering

Appendix A.1 说明逆向细节：作者用 Ghidra 和 IDA Pro 做 static reverse engineering，用 Docker without Internet 做 controlled dynamic analysis，重点关注 C2 communication、attack vectors 和 persistence mechanisms，并通过比较不同时间样本识别 malware updates（来源：Appendix A.1）。

### A.2 Gorilla Botnet Persistence Techniques

Gorilla 在 infected device 上尝试增强 persistence：遍历 `/proc` 并 kill 除自身外进程，将 malware binary symlink 到 `/bin/sh`，删除 `shutdown`、`reboot`、`poweroff`、`halt` 等二进制。直到 2024-10-04，malware 还会写入 systemd service，在 system startup 下载并执行 malware binary（来源：Appendix A.2）。

它还向 `/etc/motd` 追加 `"gorilla botnet is on the device ur not a cat go away"`，并通过检查 `/proc`、`TracerPid` 和 `/proc/1/cgroup` 做简单 sandbox/debugger/Kubernetes detection；任一检查失败则拒绝运行（来源：Appendix A.2）。

### A.3 C2 Messages

Appendix A.3 给出两阶段 C2 command 结构。Phase 1 是 SHA256 hash 与 Caesar-shifted Mirai command 的拼接；Phase 2 使用 Feistel Cipher，格式为 `[decryption parameters, sha256, key, command]`（来源：Figure 7；Figure 8）。

### A.4 C2 Handshake

Appendix A.4 展示 Bot 与 C2 Server 的 challenge-response handshake。通过逆向得到 key values 后，作者能够实现 Milker 来模拟 Bot 并接收 commands（来源：Figure 9；Appendix A.4）。

### A.5 YARA Rule

作者基于 Gorilla binary 中的 unique string 创建 YARA rule，用于识别 Gorilla malware samples。规则核心字符串是 `"gorilla botnet is on the device ur not a cat go away"`（来源：Appendix A.5）。

### A.6 Gorilla ADB packet

Appendix A.6 给出 ADB exploit payload 示例，其中通过 `wget` 从 C2/download server 下载 `arm.nn`、`arm5.nn` 等 binaries，赋予执行权限并运行，说明 telescope 如何从 exploit payload 中提取最新 malware download URL（来源：Appendix A.6）。

### A.7 Attack Vector Usage

Appendix A.7 展示 attack vectors 的 daily usage。作者指出常见 vectors 包括 `udp_generic`、`tcp_ack` 和 `udp_discord`，但用户选择的 frontend method 会在 backend 映射到不同 botnet vectors（来源：Figure 10；Appendix A.7）。

### A.8 Gorilla Promotion

Appendix A.8 展示 Gorilla operators 的 Telegram 与 YouTube 营销材料。Figure 11 显示 operators 宣传增加 attack slots、推出 free plan 并寻找 YouTube advertisers；Figure 12 展示 YouTube 视频中对 live online gaming session 的攻击和 DStat 上 47 Gbps attack bandwidth；Figure 13 展示 DStat websites 上的 Gorilla banner（来源：Figure 11；Figure 12；Figure 13）。

## Appendix B. Netflow Intersection Timeseries

Appendix B 说明作者把同一 5-minute window 内不同攻击的 common IPs 取 intersection，用于识别 shared infrastructure 和 overlapping traffic patterns。作者强调 netflows 不适合评估 botnet size，但对理解 attack traffic behavior 和 characteristics 仍有价值（来源：Figure 14；Appendix B）。

## Appendix C. Identifying Random Number Generator Patterns

Appendix C 解释如何利用 Gorilla/Mirai RNG payload 估计发送速率和 packet loss。Gorilla 的 RNG 类似 Mirai，UDP_BYPASS attack 中每个 bot 用 pseudo-random data 填充 payload；观察到四个连续 4-byte RNG values 后可以预测后续 bytes，并把每个 arriving UDP packet 映射到 RNG stream offset（来源：Figure 15；Figure 16；Appendix C）。

通过追踪 RNG offsets 随时间增长，作者可推断 sender transmission rate 并与 measurement point reception rate 比较。单个 bot 的 packet loss 可由 received/transmitted packet rates 比值估计；arrival time 与 RNG offsets 会形成 staircase pattern，反映 bot 每秒开始时 burst 发送最多 1,500 packets，随后暂停的行为。受 upstream bandwidth 限制的 bots 则不会显示明显 staircase pattern（来源：Figure 17；Figure 18；Appendix C）。