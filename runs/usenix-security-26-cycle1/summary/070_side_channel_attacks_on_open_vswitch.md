## 总体概括

这篇文章的大致领域是云计算虚拟化环境中的 network side-channel attacks，具体对象是广泛部署的 Open vSwitch (OVS)。它要解决的问题是：OVS 为了加速 OpenFlow packet forwarding 而维护 microflow cache 和 megaflow cache，这些共享缓存结构是否会破坏虚拟机之间的隔离，并允许远程攻击者泄露信息。

研究动机是，已有 OVS 安全研究主要关注恶意流量造成的 performance degradation 或 DoS，而 OVS cache hierarchy 的 side-channel 安全性基本未被系统研究。作者首先从安全角度刻画 OVS 的缓存时延、eviction/timeout policy 和内部结构，并归纳出三个 attack primitives：不同路径的 timing differences、microflow cache hash collisions、megaflow cache subtable ordering。

作者基于这些 primitives 构造了三类远程攻击：microflow/megaflow covert channels、remote packet header recovery attack、remote packet rate monitoring attack。主要结果包括：microflow、megaflow、slow path 的 RTT 可区分，分别约为 270 µs、277 µs、1196 µs；microflow covert channel 在 50 次重复测量下达到 15.8 bit/s、96.8% accuracy；header recovery 在默认 8k-entry microflow cache、50 次重复下达到 91% accuracy；packet rate monitoring 在真实 UNSW-NB15 traces 上平均约 71.92% accuracy。作者还评估了 OVS instance isolation、microflow hash randomization、megaflow reordering randomization 三种缓解方案，能显著降低攻击成功率（来源：Figure 6、Figure 7、Table 2、Table 4、Figure 21、Table 5）。

## 1. Introduction

论文指出，side-channel attacks 利用非预期通道泄露信息，cache timing 是典型载体。随着云系统普遍采用 virtualization，不同 VM 和服务共享同一主机和部分软件栈，远程 side-channel 的风险变大。OVS 是常见 software-based virtual switch，使用 microflow cache 和 megaflow cache 加速 OpenFlow table lookup，因此其缓存行为可能成为远程攻击面。

作者的核心观察是：OVS 的 fast path 和 slow path 有明显时延差异，microflow cache 的索引由 packet header fields 哈希生成，megaflow cache 的 subtable 会按访问频率重排序。这些机制原本用于提升 packet forwarding 性能，但会泄露缓存状态、流量头字段和 packet rate。

论文提出三种攻击。第一，利用 microflow cache collision 或 megaflow subtable ordering 建立 remote covert channel；第二，通过 microflow cache collision 恢复远程用户的 source IP address 和 source port；第三，通过 megaflow subtable reordering 推断 victim 的 packet rate。作者报告 microflow 和 megaflow covert channel 分别达到 15.8 bit/s 和 0.73 bit/s；header recovery 在默认 microflow cache size 下约 7 分钟达到 91% accuracy；packet rate monitoring 在真实 network traces 上达到 71.92% monitoring success rate（来源：正文，Section 1）。

## 2. Background

本节介绍 side-channel attacks、OpenFlow、OVS 以及 OVS 内部两级缓存结构，为后续攻击 primitives 提供系统背景。

### 2.1 Side-Channel Attacks

作者回顾了 Prime+Probe 和 Flush+Reload 等 cache-based side-channel 技术。核心思想是攻击者先把 cache 置于已知状态，再观察 victim 是否改变了 cache state，从 timing differences 中推断 secret。论文强调，远程 cache timing 攻击已有先例，例如 NetSpectre 和 NetCAT，说明网络噪声并不一定阻止 side-channel 泄露。作者还指出，实施此类攻击的前提是充分理解目标系统结构，这也解释了为什么论文先对 OVS cache 进行 characterization。

### 2.2 OpenFlow and Open vSwitch (OVS)

#### 2.2.1 OpenFlow

OpenFlow 是 SDN control protocol。OpenFlow controller 根据规则决定 packet flow 路径；incoming packet 按顺序查找多个 flow tables，最终执行 forwarding、drop 等 actions。Figure 1 展示了 OpenFlow pipeline：packet 从 Table 0 到 Table N 顺序匹配，随后执行对应 action（来源：Figure 1）。

#### 2.2.2 Open vSwitch

OVS 是基于 OpenFlow 的 virtual switch，用于在 VM 与 physical NIC 之间转发流量。传统 OpenFlow 顺序查表开销较高，因此 OVS 在 main memory 中维护两级 software caches：microflow cache 和 megaflow cache。incoming packet 先查 microflow cache；miss 后查 megaflow cache；两者都 miss 时才进入 OpenFlow tables slow path。Figure 2 给出了这一 cache hierarchy（来源：Figure 2）。

### 2.3 Caching in Open vSwitch

OVS 的 caching system 包括小而快的 microflow cache 和更大但较慢的 megaflow cache。前者用于 exact matching，后者使用 wildcard rules 并组织为多个 subtables。

#### 2.3.1 Microflow Cache

microflow cache 是 OVS 的第一级缓存，默认固定为 8192 entries，每个 entry 保存一个 flow。incoming packet 必须 exact-match entry 的 packet header fields 才算 hit。OVS 使用 source IP、source port、destination IP、destination port、protocol 生成 32-bit hash，再切分为两个 index；默认 8k-entry cache 中，每个 index 使用 13 bits。packet 会尝试两个 entry；miss 后在低层处理完成时插入 microflow cache。若两个候选 entry 都被占用，OVS 比较 hash value 并替换较小 hash value 对应的 entry（来源：Figure 3）。

#### 2.3.2 Megaflow Cache

megaflow cache 是第二级缓存，用于缓解大量 short-lived connections 导致的 microflow miss。它由多个 subtables 构成，每个 subtable 有唯一 mask，subtable 内 entries 共享同一 mask。packet 在 megaflow cache 中按 subtable 顺序查找，命中后立即停止并执行 action。Figure 4 展示了 packet miss microflow 后进入 megaflow cache、按 subtable 顺序匹配并在命中后跳过后续 subtable 的过程（来源：Figure 4）。

megaflow cache 会定期按照 hit counts 对 subtables 排序，使频繁访问的 subtables 更靠前以降低 latency；它也会周期性清除近期未命中的 entries。这一 reordering policy 是后续 packet rate monitoring attack 的关键。

### 2.4 Existing Security Studies on OVS

已有 OVS 安全研究主要关注性能退化和 DoS，例如 tuple space exploration attack 以及若干 CVE 记录的性能问题。本文关注的问题不同：攻击者是否能通过 OVS shared caches 打破 virtualization isolation，远程获取或传输 secret information。

## 3. OVS Characterization

本节从安全角度刻画 OVS 的 timing、microflow cache collision/timeout、megaflow timeout/reordering，并总结三个 attack primitives。

### 3.1 Experiment System

实验平台包括两台机器：client 和 server，经 one-hop network switch 连接。server 运行 VM 和 OVS，VM 中的 packet handler 使用 Memcached 处理 GET requests。硬件和软件包括 24-core Intel Xeon Cascade Lake CPU、96 GB memory、Intel I210 1 Gbps NIC、NETGEAR GS308 1 Gbps switch、Ubuntu 22.04/Linux kernel v6.5.0、OVS v2.17.9 with DPDK datapath v21.11.9（来源：Table 1）。

OVS 使用 DPDK datapath；作者说明当前 OVS cache design 自 v2.6 起未改变，当前 v3.6 仍表现出相同行为。实验评估默认 8k-entry microflow cache 和扩展 16k-entry 版本，并使用 ClassBench-ng rules 形成 40 个 megaflow subtables（来源：正文，Section 3.1）。

### 3.2 Timing of OVS

作者测量 OVS network RTT，并改变 active flows 数量。默认 8k-entry microflow cache 中，active flows 较少时 microflow hit latency 最低，平均 270.65 µs；当 flows 达到默认 8k cache size 后，平均 RTT 上升到 277.18 µs，对应 megaflow hit latency。16k-entry microflow cache 的 hit latency 约 270.74 µs。slow path latency 通过首次出现的 flow 测量，平均 1196.03 µs（来源：Figure 6、Figure 7）。

结论是 microflow cache、megaflow cache 和 slow path 的 latency 可区分。重复测量能更可靠地区分这些状态；microflow hit 表示没有其他 flow 使用同一 exact entry，megaflow hit/microflow miss 则可指示 microflow collision 或 shared subtable（来源：Figure 7）。

### 3.3 Microflow Cache

作者主要在默认 8k-entry setup 下刻画 microflow cache，因为改变 size 不改变其逻辑和 policy。

#### 3.3.1 Microflow Cache Timeout

实验先创建一个 microflow entry，然后在不同等待时间后重新发送相同 flow 测量 RTT。结果显示即使等待 100 s，RTT 仍基本保持在约 270 µs，说明 microflow cache entries 不会因 timeout 被移除，而是只在 collision 时 eviction（来源：Figure 8）。

#### 3.3.2 Collisions in Microflow Cache

作者利用可控 IP address 和 port number 生成特定 hash，周期性 probe 所有 8192 microflow entries，并插入 eviction packet。结果中出现四个 eviction probability peaks：两个对应 forward flow，两个对应 backward flow；其他 entries 的 eviction probability 低于 1.3%，被视为 noise（来源：Figure 9）。

结论是 microflow cache index hash 来自 packet header，因此相同 hash index 会导致 collision。攻击者可用 timing 区分被 victim eviction 的 entries，从而推断 header fields。

### 3.4 Megaflow cache

megaflow cache 只有在 microflow miss 后才被访问，因此作者在测量前通过 colliding packets 清除相关 microflow entries。

#### 3.4.1 Megaflow Cache Timeout

megaflow cache 会周期性移除未使用 entries。作者测量两次相同 flow packet 之间的间隔，并在第二次访问前清除 microflow hit。结果显示 megaflow cache 从 10 s 后开始 timeout eviction，RTT 在该点后上升且标准差变大（来源：Figure 10）。

#### 3.4.2 Subtable Reordering

作者控制 30 个 subtables 的 background traffic，并改变目标 subtable 的访问速率。目标 subtable packet rate 从 1 packet/s 增加到 1000 packet/s 时，RTT 从约 291 µs 降到约 277 µs，说明频繁访问会让 subtable 排到更靠前位置（来源：Figure 11）。

reordering interval 的最小值为 1 s，86% 的 intervals 在 1.2 s 内，尾部延伸到 1.43 s。结论是 megaflow cache 每 1–1.43 s 按 hit counts 排序 subtables，subtable latency 与访问频率相关；entries 若 10 s 内未被命中会被 evict（来源：Figure 12、正文，Section 3.4.2）。

### 3.5 Summary of Attack Primitives in OVS

作者总结三个 attack primitives。第一，microflow cache、megaflow cache 和 slow path 的 timing differences 可用于监控 OVS cache state。第二，microflow cache hash collisions 由五个 packet header fields 决定，因此可泄露 header fields。第三，megaflow cache subtable ordering 会按访问频率变化，攻击者可通过控制 packet rate 操纵 ordering 并推断 victim traffic rate（来源：正文，Section 3.5）。

作者也讨论了 datapath 差异：DPDK datapath 有 microflow 和 megaflow caches；kernel datapath 只有 megaflow cache。因此 kernel datapath 下 microflow-based primitive 不适用，但 megaflow subtable ordering 仍存在（来源：正文，Section 3.5）。

## 4. Remote Covert Channel

本节提出两种 remote covert channels，分别利用 microflow cache 和 megaflow cache。

### 4.1 Attack Model

sender 和 receiver 没有直接通信连接。receiver 与一个 Memcached service 位于同一 server 的不同 VM 中，并共享同一 OVS；sender 可访问该 co-located Memcached。receiver 同时可访问另一台远程 Memcached service。Figure 13 展示了攻击设置。Memcached 只是演示载体，数据库或网站等其他网络服务也可产生类似流量（来源：Figure 13、正文，Section 4.1）。

### 4.2 Attack Design

作者分别设计 microflow-cache-based 和 megaflow-cache-based covert channel，核心都是把 sender 的 packet activity 转化为 receiver 可测量的 RTT 差异。

#### 4.2.1 Microflow Cache

microflow covert channel 使用 Prime+Probe，并利用 Attack Primitives 1 和 2。sender 发送 bit “1” 时访问 co-located Memcached，产生 forward/backward flows 并 eviction receiver 对应 microflow entries；发送 bit “0” 时保持 idle。receiver 周期性 probe 相同 entries：高 RTT 表示 microflow miss，从而解码为 “1”；低 RTT 表示 “0”（来源：Figure 7、正文，Section 4.2.1）。

#### 4.2.2 Megaflow Cache

megaflow covert channel 利用 Attack Primitives 1 和 3。sender 通过控制目标 subtable 的 packet rate 改变其 ordering；receiver 测量该 subtable 的 megaflow hit latency。Figure 14 中，location 1 平均 latency 为 276.90 µs，location 2 平均 latency 为 283.04 µs，因此可用阈值区分不同 ordering 位置（来源：Figure 14）。

### 4.3 Setup

实验沿用 Section 3.1 的系统配置。两个 Memcached services 中预置已知 key-value pair，sender 和 receiver 通过 GET requests 分别生成流量和测量 timing。microflow covert channel 评估 8k-entry 和 16k-entry microflow cache；microflow hit/miss threshold 为 273.63 µs。megaflow covert channel 使用 279.97 µs 作为区分两个 subtable locations 的 threshold。每次传输包含 2-bit header “10”和 8-bit random payload；默认每个 bit 重复测量 50 次以提高准确率（来源：正文，Section 4.3）。

### 4.4 Results

#### 4.4.1 Covert Channel Bandwidth and Accuracy

microflow covert channel 在默认 8k-entry cache、50 次重复、无噪声下达到 15.8 bit/s 和 96.8% accuracy；16k-entry 下为 15.8 bit/s 和 96.9% accuracy。重复次数从 10 增至 100 时，accuracy 上升但 bandwidth 下降，例如 8k-entry 下 10 次重复为 79.0 bit/s、71.2% accuracy，100 次重复为 7.9 bit/s、98.4% accuracy（来源：Table 2）。

megaflow covert channel 因 subtable reordering interval 超过 1 s，bandwidth 约固定为 0.73 bit/s；50 次重复时 accuracy 为 85.7%，100 次重复时为 87.4%（来源：Table 2）。

#### 4.4.2 Sensitivity Studies

在 noisy environment 中，作者使用 UNSW-NB15 dataset 的 traffic traces 作为 background noise，P50 约 40 packet/s 作为 low-noise，P90 约 150 packet/s 作为 high-noise。Table 2 显示所有 covert channels 的 accuracy drop 都小于 2%，说明背景噪声影响有限（来源：Table 2）。

作者还测试多个 microflow entries 并行传输。在 8k-entry microflow cache、50 次重复、高噪声条件下，使用 15 个 entries 可达到 222.3 bit/s，accuracy 未出现主要下降（来源：Figure 15）。

### 4.5 Discussion

与已有 remote covert channels 相比，microflow-cache-based channel 的 15.8 bit/s bandwidth 高于 Optane Persistent Memory channel 的 10.01 bit/s、NetSpectre 的 1.07 bit/s 和 Memory Deduplication channel 的 0.08 bit/s，但低于 NetCAT 的 16 kbit/s；作者指出 NetCAT 使用 64-bit parallel transmission，而本文方法也可通过多个 microflow entries 并行提高 bandwidth（来源：Table 3、Figure 15）。

限制是：如果 OVS 使用 kernel datapath，没有 microflow cache，则只能使用 megaflow covert channel，bandwidth 较低（来源：正文，Section 4.5）。

## 5. Remote Packet Header Recovery Attack

本节利用 microflow cache hash 由五个 header fields 生成这一事实，提出 remote packet header recovery attack。若攻击者已知 victim 访问服务的 destination IP、destination port 和 protocol，就可通过 collision 推断 victim 的 source IP address 和 source port。

### 5.1 Attack Model

Figure 16 展示攻击模型：victim 和 Memcached service 在同一 server 的不同 VM 中，共享 OVS；attacker 可查询 co-located Memcached。victim 持续访问一个公开服务，其 destination IP、port 和 protocol 已知。实验中 victim activity 也用 Memcached queries 演示。由于 OVS open-sourced，攻击者知道 microflow cache hash function（来源：Figure 16、正文，Section 5.1）。

### 5.2 Attack Design

攻击分两个阶段。Stage 1 是 probing：attacker prime 所有 microflow cache entries，再检测 victim eviction 的 entries。单个 packet flow 会查找两个 microflow entries；victim 产生一个 forward request packet 和一个 backward response packet，因此最终可检测到 4 个被 eviction 的 entries（来源：正文，Section 5.2）。

Stage 2 是 offline hash computation。默认 8k-entry microflow cache 中，32-bit source IP 和 16-bit source port 共有 2^48 个候选 pairs；每个 detected entry 因 13-bit index 可将候选空间缩小 2^13 倍。检测到 4 个 entries 后，理论上只剩一个 source IP/port pair。只要 microflow cache size 至少为 2^12 entries，该方法可恢复 exact packet header。hash computation 离线并行完成（来源：正文，Section 5.2）。

### 5.3 Setup

实验沿用 one-hop network。victim 持续向远程公开 Memcached service 发送 GET requests；destination IP、destination port、protocol 保持不变并已知。microflow hit/miss threshold 沿用 Section 4.3。作者评估 10、30、50、100 次重复测量对 Stage 1 的影响（来源：正文，Section 5.3）。

### 5.4 Results

默认 8k-entry microflow cache 下，攻击时间随重复次数增加：10 次重复为 83.4 s，30 次为 250.8 s，50 次为 417.6 s，100 次为 837.0 s。无噪声 accuracy 分别为 36%、69%、91%、93%。16k-entry cache 下 probing 时间约翻倍：50 次重复为 834.6 s，100 次为 1673.4 s；accuracy 分别为 91% 和 94%（来源：Table 4）。

Stage 2 与重复次数无关，耗时 1.47 s，σ = 1.32%。在 low/high noise 下，8k-entry、50 次重复的 accuracy 分别为 82%/80%；100 次重复为 87%/87%。作者总结，在 50 次或更多重复测量下，该攻击能达到较高准确率；cache size 对 accuracy 影响较小，主要影响 probing time（来源：Table 4、正文，Section 5.4）。

### 5.5 Discussion

作者指出，攻击者可结合已有 activity probing attacks 或探测常用服务来获知 destination IP、destination port 和 protocol，再用本文方法恢复 victim 的 source IP address 和 source port。恢复出的信息可支持后续攻击，例如扫描用户机器 open ports 并攻击 insecure services（来源：正文，Section 5.5）。

限制是攻击需要多次 latency measurements，因此更适合 long-lived flows，如 video streaming、downloading、GenAI coding assistance、online meeting、online gaming、cloud-hosted workstations。若 OVS 使用 kernel datapath，由于没有 microflow cache，该攻击不可用（来源：正文，Section 5.5）。

## 6. Remote Packet Rate Monitoring Attack

本节利用 megaflow cache 根据 packet rate 重新排序 subtables 的机制，提出 remote packet rate monitoring attack，用于估计 victim flow 的实时 packet rate 范围。

### 6.1 Attack Model

攻击模型与 header recovery 类似：victim 和 co-located Memcached service 在同一 server 的不同 VM 中共享 OVS；attacker 可查询该 Memcached。victim 访问外部服务，其 IP、port、protocol 对 attacker 已知，或可通过 Section 5 的 header recovery attack 获得。attacker 因而可以诱导 microflow cache collisions，并访问 victim 使用的相同 megaflow subtable（来源：Figure 17、正文，Section 6.1）。

### 6.2 Attack Design

攻击基于 Attack Primitives 1 和 3，通过 subtable reordering 和 timing differences 估计 victim packet rate，并通过 adaptive threshold adjustment 跟踪变化速率。

#### 6.2.1 Rate monitoring

attacker 先识别 megaflow subtables 的 latency differences，然后向 4 个不同 subtables 发送不同 packet rates，形成 4 个 thresholds。初始阈值中 Th1 为 4 packet/s，Th4 为 1 packet/s；attacker 还向 5 个 padding subtables 发送相同速率，以保持 threshold subtables 之间的 latency 可区分。attacker 每 500 µs 发送 packet 来 eviction victim 的 microflow entry，使 victim traffic 进入 megaflow cache；随后测量 victim subtable 和 threshold subtables 的 RTT，以判断 victim rate 落在哪个区间（来源：Figure 18、正文，Section 6.2.1）。

#### 6.2.2 Adaptive threshold adjustment

若 victim rate 超过最高 threshold，attacker 将 thresholds 的 packet rates 翻倍；实验中最大 thresholds 为初始值的 32×，即 32、64、96、128 packet/s。若 monitored rate 低于最低 threshold，则将 thresholds 减半直到初始值。调整频率与 megaflow subtable reordering 相同（来源：Figure 19、正文，Section 6.2.2）。

### 6.3 Setup

实验沿用 Figure 17 的设置。victim 使用 GET requests 向公开 Memcached service 发包；attacker 测量到 co-located Memcached 的 RTT 来恢复 victim packet rate。OVS 使用 Section 3.1 的规则。为降低 RTT noise，attacker 对所有 RTT measurements 重复 100 次（来源：正文，Section 6.3）。

数据集使用 UNSW-NB15。作者过滤掉持续时间少于 60 s 的 short flows 和平均低于 1 packet/s 的 inactive flows，得到 30 flows。flows 的 packet rates 最高为 126 packet/s，平均 rates 在 1 到 38.85 packet/s 之间；每个 flow 评估 60 s，覆盖其 peak packet rate（来源：正文，Section 6.3）。

accuracy metric 定义为：若 groundtruth rate 落在 attacker monitored range 的同一 threshold 区间内，则该 instance 成功；否则失败。monitoring accuracy 是 successful instances 占 total instances 的比例（来源：正文，Section 6.3）。

### 6.4 Results

Figure 20 展示两个 20 s traces：flat packet rate 下攻击能持续把 groundtruth 纳入 monitored range；varying packet rate 下，突然变化会造成短暂失败，例如 Figure 20b 中第 6–8 秒 threshold adjustment 需要约 2 s 追赶 victim rate（来源：Figure 20）。

在无背景噪声下，对 30 flows 各运行 20 次，8k-entry 和 16k-entry microflow cache 的平均 accuracy 分别为 71.92% 和 71.83%。16.7% 的 flows accuracy 超过 85%。在 low-noise 下，8k/16k 分别为 70.83% 和 70.53%；high-noise 下分别为 70.19% 和 69.81%。背景噪声使 accuracy 约下降 2%，原因是大多数 background traffic 被 microflow cache 阻挡，而 packet rate monitoring 主要依赖 megaflow cache（来源：Figure 21、正文，Section 6.4）。

### 6.5 Discussion

作者认为 packet rate monitoring 可进一步支持 traffic classification 和 activity profiling，因为 packet rate 是统计型网络流量分类常用特征。相比已有 activity profiling attacks，本文攻击是 remote 的，不要求攻击者与 victim 物理共址，只需访问共享同一 OVS 的服务。作者还比较了已有 SDN rule hit/miss timing 的 remote traffic monitoring，认为本文方法能进行更实时、更细粒度的 packet rate recovery（来源：正文，Section 6.5）。

限制是该攻击在 victim service packet rate 稳定时 accuracy 更高，更适合长期保持稳定速率的服务。DPDK datapath 中 microflow cache 会过滤大部分噪声，使攻击较稳定；kernel datapath 也可进行类似 megaflow-based attack，但由于没有 microflow cache，受噪声影响更大（来源：正文，Section 6.5）。

## 7. Attack Mitigations

本节提出三种 mitigation mechanisms，并讨论 attack detection。默认评估配置为 8k-entry microflow cache、无背景噪声。

### 7.1 Defense Mechanisms

第一种是 OVS Instance Isolation，即为 victim 和 attacker 可访问服务部署不同 OVS instances，消除 shared caching structures。该方法使 microflow covert channel accuracy 降至 49.60%，megaflow covert channel 降至 50.20%，接近随机猜测；header recovery 成功率为 0%；packet rate monitoring accuracy 为 10.83%，作者解释这基本对应数据集中 zero-traffic 比例，而非真正监控成功（来源：Table 5、正文，Section 7.1）。代价是额外 memory/CPU overhead 和更复杂的 network management。

第二种是 Microflow Cache Hash Randomization。它将每个 flow 从固定两个 microflow entries 扩展到更多随机候选位置，使 collision 推断更困难。作者评估 10× candidates 的随机化后，microflow covert channel accuracy 为 53.90%，megaflow covert channel 为 51.80%，header recovery 只有 5% 成功率，packet rate monitoring 为 3.87%（来源：Table 5）。

第三种是 Megaflow Cache Reordering Randomization。它将 subtable reordering interval 从固定 1 s 改为在 1 到 10 s 之间随机选择，以削弱 access frequency 与 subtable location 的相关性。该方法将 megaflow covert channel accuracy 降至 52.35%，packet rate monitoring 降至 13.33%；但对 microflow-based covert channel 和 header recovery 无效，因为二者不依赖 megaflow cache（来源：Table 5、正文，Section 7.1）。

### 7.2 OVS Attack Detection

作者还讨论检测方案。OVS side-channel attacks 通常表现为对一组 flows 的重复访问，例如对 microflow entries 执行 Prime+Probe。IDS/IPS、Network Behavior Anomaly Detection (NBAD)、SIEM 等现有 network traffic anomaly detection 工具可能识别这类 suspicious traffic。检测后，host 可 drop 或 delay 可疑 packets，也可将可疑用户流量隔离到单独 OVS instance（来源：正文，Section 7.2）。

## 8. Conclusions

论文总结称，OVS 是广泛使用的软件虚拟交换机，但其 caching mechanism 会产生可远程利用的 side channels。作者识别了三个 attack primitives，并据此展示 remote covert channels、remote header recovery attack 和 remote packet rate monitoring attack。这些攻击不要求 attacker 与 victim 在同一 VM 或本地共址，只需通过共享 OVS 的网络服务远程交互，即可泄露用户信息并破坏 virtualization isolation。论文同时表明，OVS isolation、microflow hash randomization 和 megaflow reordering randomization 能有效缓解相应攻击（来源：正文，Section 8、Table 5）。