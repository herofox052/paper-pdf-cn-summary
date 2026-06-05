## 总体概括

这篇文章的大致领域是 DNS resolver 安全，重点是 DNS cache poisoning 中对 TXID 和 UDP source port 随机化防线的绕过。

它要解决的问题是：BIND 9 使用的 Xoshiro128** PRNG 同时驱动 TXID、UDP source port 和 RRset order randomization，导致攻击者可以恢复 PRNG state，进而预测未来查询的 TXID 和端口，重新实现“few-packet”级别的 DNS cache poisoning。

研究动机是：Kaminsky attack 之后，UDP source port randomization 被认为显著提高了攻击空间；但本文发现 BIND 9 的随机源本身可被恢复，使攻击复杂度重新接近 2006 年左右的少包攻击时代。作者强调该攻击可在 realistic Internet conditions、moderate-to-high query loads、DNS cookies 和 stateful firewall 存在时仍然有效。

作者的核心方法是：从 RRset permutation 或 outbound query TXID 中提取 Xoshiro128** 的部分或完整输出，再利用 PRNG state transition 的 GF(2) 线性结构恢复 128-bit internal state；随后预测 poisoning query 的 UDP source port 和 TXID，发送 Kaminsky-style forged NS delegation payload。

重要成果包括：RRset 和 RRset-ANY 对 BIND 9.20/9.21 在 baseline 中均达到 100% success；RR-QMA 对 BIND 9.18/9.20/9.21 baseline 成功率为 92%-100%；RRset-ANY 在 10,000 cache-miss QPS 下仍保持超过 94% success；in-the-wild safe testing 中 3 个可用 BIND 9.20 open resolvers 的模拟攻击均在 500 PRNG steps 内成功，且 83% 的 offset 在 0-3 范围内（来源：Table 2、Figure 3、Figure 4、正文，Section 5.6）。

## 1. Introduction

本文首先回顾 DNS 的核心地位和 DNS cache poisoning 的危害：攻击者若能向 resolver cache 注入 forged records，就可能造成流量重定向、credential theft、malware distribution 和 censorship。文章指出，2008 年 Kaminsky attack 之后，resolver 通过 UDP source port randomization 增大攻击空间，但并未彻底消除 cache poisoning。

作者将 BIND 9 作为目标，因为它是最广泛部署的开源 DNS resolver。文中引用早期测量称，BIND 9 在 2011 年 DNS trace 中约占 42% resolver，在 2016 年 Alexa Top-1K SMTP server 相关 resolver 中约占 47%（来源：正文，Section 1）。

本文的主要贡献包括：提出对 BIND 9 的少包 cache poisoning attack；同时预测 UDP source port 和 TXID；提出 client-side 攻击变体 RRset、RRset-ANY 和 server-side RR-QMA；展示攻击在 high query load、DNS forwarder、stateful firewall 和 DNS cookies 下仍可行。作者也说明研究局限：实验主要在默认配置自建 BIND 9 服务器和少量 open resolvers 上完成，production-grade resolver 的非默认配置可能影响攻击效果（来源：正文，Section 1）。

## 2. Threat Model

威胁模型假设攻击者是 off-path attacker，不能拦截 resolver-authoritative traffic，但可以向 target resolver 或 forwarder 发送 spoofed DNS responses，也能直接向 resolver 发起查询。文中指出，仍有 14.9% IPv4 prefixes 和 30.5% ASes 允许 spoofed-source traffic，因此该假设具备现实性（来源：正文，Section 2）。

与许多依赖 attacker-operated authoritative name server 观察 TXID 的旧方法不同，本文包含不需要 attacker-owned ANS 的 client-side variants。攻击者可以使用 ordinary ANS 上的 attacker zone，或使用 third-party large RRsets，即 “Living off the Land”。攻击目标是恢复 resolver 的 PRNG state，预测 UDP source port 和 TXID；预测计算在 commodity hardware 上是 sub-millisecond 级别（来源：正文，Section 2）。

Table 1 总结了攻击适用性：BIND 9.18 resolver 支持 server-side ANS variant，但不支持 client-side w/zone 和 LotL；BIND 9.20/9.21 resolver 同时支持 client-side w/zone、client-side LotL 和 server-side ANS；BIND 9.20/9.21 forwarder 支持 client-side w/zone 和 LotL，但不支持 server-side ANS（来源：Table 1）。

## 3. Breaking the BIND PRNG

本节说明如何恢复 BIND PRNG state，这是后续 cache poisoning 的基础。一旦 PRNG internal state 已知，攻击者就能预测 BIND outbound query 的 TXID 和 source port。

### 3.1 Xoshiro128** PRNG in BIND

BIND 使用 Xoshiro128** v1.0 PRNG 来随机化 outbound query 的 TXID、UDP source port，以及 response 中 RRset serialization order。Xoshiro128** 维护 128-bit state，通常表示为 4 个 32-bit integers：seed[0] 到 seed[3]。每次调用会用 GF(2) 上的线性操作更新 state，并通过 star-star transformation 从 seed[0] 产生 32-bit output（来源：正文，Section 3.1）。

TXID 使用 PRNG output 的 least significant 16 bits；UDP source port 则由 PRNG output cast 到配置的 port range（来源：正文，Section 3.1）。

### 3.2 PRNG Breaking Procedure

PRNG breaking 分为三步：第一，从 observed DNS queries 或 responses 中获得 partial/full PRNG outputs，例如 TXID 或 RRset permutations；第二，利用 star-star transformation 的数学性质从输出中提取 internal state bits；第三，把多个观测转化为 GF(2)^128 上的线性方程组，并用 Gaussian elimination 恢复 128-bit initial internal state。整体流程见 Figure 1（来源：Figure 1、正文，Section 3.2）。

作者区分三种变体：RRset 和 RRset-ANY 通过 RRset order 得到若干连续 internal PRNG states 的 32-bit readouts；RR-QMA 通过观察 outbound query TXID 得到多个 internal states 的 9-bit readouts，且由于 source port 与 TXID 交替消耗 PRNG output，TXID observations 对应每隔两个 PRNG states（来源：正文，Section 3.2）。

### 3.3 Obtaining 32 PRNG Internal State Bits from RRset Order

BIND 默认启用 `rrset-order random`，使用 Fisher-Yates shuffle 和单个 32-bit PRNG output 随机化 RRset order。攻击者将 resolver 返回的 RRset order 与 DNSSEC-sorted internal order 比较，可恢复 permutation，并由此构造关于 PRNG output 的 modular congruences。

关键点是：当 RRset size N >= 23 时，`lcm(1,...,23) > 2^32`，因此单个 RRset permutation 足以唯一恢复原始 32-bit PRNG output。随后由于 star-star transformation 可逆，攻击者可获得 32 bits internal state。该过程由 Algorithm 1 形式化（来源：Algorithm 1、正文，Section 3.3）。

作者还指出，BIND 用同一个 32-bit integer 驱动 Fisher-Yates 的所有 swap index，本身导致 shuffle randomness 不完整；N >= 23 时最多只有 2^32 种 possible permutations，而不是完整的 N!（来源：正文，Section 3.3）。

### 3.4 Obtaining 9 PRNG Internal State Bits from TXIDs

TXID 是 32-bit PRNG output 的 least significant 16 bits。作者推导出，可从每个 observed TXID 中恢复 seed[0] 的 9 least significant bits：先对 `TXID = starstar(seed[0]) mod 2^16` 逆向处理，再通过 shift 和 modular inverse 得到 `seed[0] mod 2^9`。更一般地，若可获得 starstar(w) 的 k>=8 个 least significant bits，则可暴露 w 的 k-7 个 least significant bits（来源：正文，Section 3.4）。

### 3.5 Recovering the PRNG State using Linear Algebra

因为 Xoshiro128** state transition 是线性的，任一后续 state 都可表示为 `x_n = A^n x_0`。对于 TXID-based RR-QMA，20 个 TXID observations 每个提供 9 bits，共 180 equations，用来求解 128 unknowns；对于 RRset-based variant，5 个 RRset order samples 提供 160 bits。作者称这些冗余足以用 GF(2) Gaussian elimination 得到正确且唯一的 solution（来源：正文，Section 3.5）。

## 4. DNS Cache Poisoning

本节将 PRNG state recovery 转化为完整 cache poisoning attack。对 BIND 9.20/9.21，攻击包括两阶段：先通过 RRset permutations 或 TXID 恢复 PRNG state，并在需要时推断 ephemeral UDP port range；然后用一次 synchronization query 重新对齐 PRNG state，再发送 triggering query 和 spoofed Kaminsky-style response。BIND 9.18 因 threading model 不同，需要 Appendix B 的适配（来源：正文，Section 4）。

### 4.1 BIND 9.20 and 9.21’s Threading Model

BIND 9.20/9.21 启动时按 logical CPU cores 创建多个 worker threads，每个 thread 有独立 PRNG instance。Linux 上通过 `SO_REUSEPORT`，FreeBSD 上通过 `SO_REUSEPORT_LB`，按 transport 4-tuple 的 keyed hash 将 incoming datagrams 分配到 worker thread。因此攻击者固定 source IP 和 source port，就能让多次 query 命中同一 PRNG instance。所有 threads 共享一个 central cache（来源：正文，Section 4.1）。

### 4.2 Attack Variants

#### 4.2.1 RRset-based Attack (BIND 9.20/9.21)

RRset-based attack 是 client-side attack，利用 BIND 9.20/9.21 默认 RRset order randomization。攻击者准备至少 23 条记录的 RRset，使 resolver cache 该 RRset，再从固定 IP-port pair 连续查询，从 responses 中解析 RRset order，提取多个连续 32-bit PRNG outputs，进而恢复 128-bit PRNG state（来源：正文，Section 4.2.1）。

该攻击也可使用 “Living off the Land” third-party domains，只要这些 domains 自带 large RRsets，例如大量 A 或 NS records，从而不需要 attacker 上传数据到 ANS（来源：正文，Section 4.2.1）。

ANY-based variant 进一步增强抗负载能力：攻击者预先让 resolver cache 同一 name 的多个 RRsets，然后发送单个 ANY query，使 BIND 在一个 response 中返回多个 cached RRsets。由于 response 构造过程中不会插入额外 network activity，攻击者可获得多个 consecutive PRNG outputs。若 UDP payload size 受限，攻击者可调整每个 RRset 的 record 数或选择更小 RDATA 的 record types（来源：正文，Section 4.2.1）。

#### 4.2.2 RR-QMA Attack

RR-QMA 即 Query-name Minimization Assisted attack，是 server-side technique，不依赖 RRset randomization，因此在 `rrset-order cyclic` 或 fixed order 配置下仍适用。攻击者控制 ANS，向 resolver 发送一批 20 个不同 unassigned query types 的 queries，并从 resolver 发往 attacker ANS 的 outbound queries 中观察 TXID，以恢复 PRNG state（来源：正文，Section 4.2.2）。

qname minimization 提供 near-atomic batching：BIND 会先发 minimization NS query，并暂存相关 queries；minimization 完成后，队列快速 flush，使攻击者更可能观察到连续或近连续的 PRNG outputs。BIND 9.21 与 9.20 的 qmin 行为略有不同，因此 9.20 需要使用变化的 subdomain level 诱导 batching（来源：正文，Section 4.2.2）。

### 4.3 Atomicity and the Role of Query Name Minimization

Atomicity 指攻击者观察到的一组 PRNG outputs 中没有 unrelated PRNG-consuming operations 插入。ANY-based attack 通过单个 response 内多个 RRsets 的连续 shuffle 自然获得 atomicity；RR-QMA 则通过 qmin queueing 获得 near-atomicity。该性质对准确恢复 PRNG state 至关重要（来源：正文，Section 4.3）。

### 4.4 UDP Port Range Inference

BIND outbound UDP source port range 与 operating system ephemeral port range 相同。Linux 默认范围为 32768-60999，FreeBSD 默认范围为 49152-65535。如果 OS 默认范围已知，则 port range inference 可省略；扩展版论文还提供 client-side 和 server-side port range inference 方法（来源：正文，Section 4.4）。

### 4.5 The Actual Poisoning Step

真正的 poisoning step 使用 Kaminsky-style payload：不是直接伪造目标 A record，而是注入 fraudulent authoritative NS delegation，使后续目标域名和子域名解析转向 attacker-controlled nameserver。

攻击流程包括：先在 attack 前短时间触发 qmin negative SOA cache，避免关键时刻额外 qmin query；随后快速发送两个 queries，第一个用于 PRNG re-sync，第二个是针对 victim domain 的 unassigned query type；紧接着发送 spoofed DNS response，source IP 伪装为 legitimate ANS，source port 为 53，destination port 和 TXID 使用预测值。authority section 包含伪造 NS delegation，additional section 提供 glue A record。Figure 2 展示了攻击实体关系（来源：Figure 2、正文，Section 4.5）。

### 4.6 Overcoming DNS Cookies

DNS Cookies 旨在缓解 off-path poisoning，但部署有限。文中引用测量称，Tranco Top-10K domains 中约 20% 支持 DNS Cookies，Alexa Top 1 Million authoritative servers 中约 32% 支持（来源：正文，Section 4.6）。

BIND 将 DNS cookie compliance 缓存在 Address Database (ADB) 中，BIND 9.20/9.21 timeout 为 60 seconds，BIND 9.18 为 1800 seconds，且为 hard-coded non-configurable constants。ADB entry 过期后到收到新的 cookie-compliant response 之前，resolver 会暂时接受不带有效 cookie 的 response，因此攻击可在这个窗口内成功（来源：正文，Section 4.6）。

### 4.7 DNS Prefetching and Its Implications for Cache Poisoning

DNS prefetching 在 cached record TTL 接近过期时主动刷新记录。BIND 示例 threshold 为 2 seconds。作者认为该机制不会阻止本文攻击，因为攻击目标是 target domain 的 NS record；一旦 NS delegation 被污染，后续 prefetch 也会转向 malicious ANS（来源：正文，Section 4.7）。

### 4.8 Round Trip Time (RTT)

攻击成功还依赖 spoofed answer 比 genuine ANS response 更早到达 resolver。无论 spoofed packet 从 attacker ANS 还是 attacker client 发出，核心条件都是 attacker injection point 到 resolver 的 RTT 小于 resolver 到 legitimate ANS 的 RTT（来源：正文，Section 4.8）。

## 5. Experiments and Evaluation

本节评估攻击在不同 BIND versions、protocols、OS、DNS cookies、open resolvers、third-party ANS、forwarder 和 load 下的效果。

### 5.1 Experimental Setup

作者注册两个 domains，分别作为 attacker-controlled domain 和 target domain。除 target resolver 外，ANS 和其他机器使用 Microsoft Azure Standard B2s VMs，2 vCPUs、4 GiB RAM，部署在 East US 和 North Europe，运行 Ubuntu 24.04.2、Linux kernel 6.11.0。默认 target resolver 是 Azure Standard D4as v5，4 vCPUs、16 GiB RAM，位于 Central US（来源：正文，Section 5.1）。

测试 BIND 9.18.38、9.20.11 和 9.21.10，默认配置编译并 linked against jemalloc；prefetch 和 qmin 默认启用。实验域名无 DNSSEC records；文中引用 ICANN 数据指出 Majestic Million 中 DNSSEC 未部署比例为 top 100 的 95%、101-1,000 的 82.4%、1,001-10,000 的 89.2%（来源：正文，Section 5.1）。

每个实验使用同一 Python-based attack framework。Section 5.2 和 5.9 中每个实验 100 iterations，其他部分 10 iterations。实验中 spoofing 通过 destination-side iptables SNAT 实现，以避免在 public Internet 发送 forged-source traffic（来源：正文，Section 5.1）。

### 5.2 Baseline Experiments

Baseline 结果显示：RRset 在 BIND 9.20.11 和 9.21.10 上，无论 UDP/TCP，均为 100.00% success；RRset-ANY 在 BIND 9.20.11 和 9.21.10 上，无论 UDP/TCP，均为 100.00% success；RR-QMA 在 BIND 9.18.38 UDP/TCP 上分别为 97.00% 和 92.00%，在 BIND 9.20.11 UDP/TCP 上为 100.00% 和 99.00%，在 BIND 9.21.10 UDP/TCP 上为 96.00% 和 97.00%（来源：Table 2）。

作者还 spot-check 了提交前一周发布的 BIND 9.18.39、9.20.12、9.21.11，代表性变体结果与 baseline 一致，说明漏洞在这些版本中仍存在（来源：正文，Section 5.2）。

### 5.3 FreeBSD Operating System

在 FreeBSD 14.3 上，作者测试 RR-QMA against BIND 9.18、RRset-ANY against BIND 9.20、RRset against BIND 9.21。由于无法使用 iptables destination-side spoofing，实验只比较 predicted UDP source ports/TXIDs 与真实值。每个实验 10 iterations，三种配置均达到 10/10 prediction success（来源：正文，Section 5.3）。

作者还在 FreeBSD + BIND 9.18 中发现一个与 `SO_REUSEPORT_LB` 相关的安全漏洞，使 poisoning step 在无需 source spoofing 的情况下也能成功；细节见 Appendix A（来源：正文，Section 5.3、Appendix A）。

### 5.4 Non-Prefetched Records

在 prefetching 仍启用但避免触发 prefetch 的条件下，攻击仍达到 10/10 success。这说明本文攻击不依赖 DNS prefetching，也不会被未触发 prefetch 的情形削弱（来源：正文，Section 5.4）。

### 5.5 DNS Cookies

作者用支持 DNS cookies 的 victim ANS 测试 RRset-ANY。60-second cookie timeout 前的 spoofed responses 失败；timeout 后 spoofed responses 被 resolver 接受，10 independent iterations 中 10/10 成功。因此 DNS Cookies 只提高门槛，但在 BIND 的短期 compliance cache 机制下不能提供实质防护（来源：正文，Section 5.5）。

### 5.6 In-the-Wild Open Resolvers (BIND 9.20, RRset-ANY)

作者从约 22,000 open resolvers public list 开始，用 `version.bind` 筛选出 5 个 BIND 9.20 open resolvers。安全测试中只模拟 RRset-ANY，不发送 spoofed responses，而是比较 predicted TXID/ports 与作者 ANS logs 中真实 outbound query 参数（来源：正文，Section 5.6）。

5 个 resolver 中，1 个频繁 timeout 不适合测试；另 1 个 DRINK-based ephemeral port range inference 失败，TXID 10 次中 9 次正确但 UDP port 全错，且 observed ports 均低于 12,000，作者推测该 resolver 位于 NAT 后。剩余 3 个 resolver 的所有 simulated attacks 均在 500 PRNG steps 内成功；83% simulated attacks 的 PRNG offset 在 0-3，即最多 4 个 spoofed packets；三者推断的 ephemeral port range 均为 Linux 默认 32768-60999（来源：正文，Section 5.6）。

### 5.7 Living off the Land with Third-Party Authoritative Servers

为了证明 RRset variant 不需要 attacker-controlled ANS，作者使用 10 个 third-party ANSes，它们已有 size >= 23 的 A-record RRsets。目标 resolver 和 target domain 仍为作者自有环境，third-party ANSes 只替代 attacker servers/domains，查询保持低速标准 DNS queries（来源：正文，Section 5.7）。

实验使用 BIND 9.20.11、RRset over TCP，并使用 independent third-party DRINK server 做可选 port range inference。10 个 third-party ANS 场景中，PRNG state prediction 为 10/10，poisoning success 也为 10/10（来源：正文，Section 5.7）。

### 5.8 RRset-ANY Attack Against BIND Forwarders

作者将 BIND 9.20 配置为 forwarder，使用 `forward only` 和 Google Public DNS servers 8.8.8.8、8.8.4.4。与 resolver baseline 不同，此处用简单 `A?target.example` 触发，spoofed payload 是对应 A response；攻击假设 record 尚未 cached。结果 PRNG prediction accuracy 为 10/10，cache poisoning success 也为 10/10（来源：正文，Section 5.8）。

### 5.9 Load Experiments

作者配置 `recursive-clients 30000`，用 cache-miss-only load generator 给 BIND 加压。1-1,000 QPS 使用 Azure Standard D4as v5；10,000 QPS 使用 Azure Standard D16ls v5 16-core、32 GiB resolver machines。作者强调 cache-miss-only 是比真实 resolver 更强的 stress-test，因为生产环境通常多数是 cache hits；文中引用研究称 recursive resolver 约 90% queries 是 cache hits（来源：正文，Section 5.9）。

Figure 3 显示，多数攻击在 moderate load 下仍有效；RR-QMA against BIND 9.18.37 在 10,000 QPS 完全失败；RR-QMA 在 BIND 9.21.9 和 9.20.10 under load 下可靠性下降；相比之下 RRset-ANY 在最高 10,000 QPS 下仍保持超过 94% success（来源：Figure 3、正文，Section 5.9）。

Figure 4 显示，低到中等 load（1-100 QPS）下，成功攻击大多发生在 PRNG offset 0 或 1；即使 10,000 QPS 下，大多数成功攻击也在前几个 offsets 内完成。作者解释这意味着很多情况下只需 3-4 个 spoofed packets，若针对两个 ANS IPs 则约 6-8 个（来源：Figure 4、正文，Section 6）。

## 6. Discussion

作者总结了攻击的 operational implications。首先，PRNG offset distribution under load 表明 state recovery 非常准确，RRset 和 RRset-ANY 即使在高并发下也能用少量 candidate offsets 覆盖高概率空间（来源：Figure 4、正文，Section 6）。

其次，load-dependent degradation 主要影响 RR-QMA against BIND 9.18，因为 BIND 9.18 需要为 target domain 找到对应 worker/thread 的 representative domain；而 BIND 9.20/9.21 的 4-tuple thread assignment 使攻击者能稳定命中同一 PRNG instance，因此 RRset-ANY 在 10,000 QPS 下仍超过 94% success（来源：Figure 3、正文，Section 6）。

第三，RRset-ANY 是最抗负载的 variant，因为它能 atomic 地提取多个 consecutive PRNG outputs。LotL 实验说明攻击者可利用合法第三方 large RRsets 降低自身基础设施暴露；forwarder-mode 实验说明 BIND forwarders 也可被有效攻击（来源：正文，Section 6）。

最后，本文攻击不依赖 ICMP errors、closed UDP ports 等 “unexpected” traffic，因此 stateful L4 firewall 不会破坏其核心逻辑。NAT 会增加 spoofed packets 数量，但不会阻止 TXID recovery；由于 queries 数量少且接近正常流量，burst/anomaly detection 也更难检测（来源：正文，Section 6）。

## 7. Related Work

### 7.1 DNS Cache Poisoning Against Resolvers and Forwarders

本节把本文放入 DNS cache poisoning 研究脉络。bailiwick rule 之后，off-path poisoning 依赖伪造 legitimate ANS response，并必须匹配 resolver query 的 UDP source port 和 TXID，或利用 fragmentation。

#### 7.1.1 TXID and UDP Port Attacks

作者对比 2007 年以前 BIND 8/9 等少包攻击，以及 Kaminsky 之后的 port randomization 防线。Post-Kaminsky 攻击通常通过 Linux side channels 推断 UDP source port，但仍需 brute-force TXID，常需对每个 port candidate 发送 65,536 packets，并且容易被 stateful firewall、NAT 或 anomaly detection 干扰。本文攻击不同之处在于同时预测 TXID 和 UDP port，且无需 “unexpected” packets（来源：正文，Section 7.1.1）。

#### 7.1.2 Fragmentation Attacks

Fragmentation attacks 通过 spoof DNS response 的 second fragment，主要需要猜测 16-bit IPv4 ID，而不是 30-32 bits 的 TXID+port 组合。但现代 DNS best practices 倾向避免 DNS fragmentation，例如通过 EDNS 限制 UDP response size 到 1232 bytes；RFC 9715 也建议丢弃 fragmented DNS/UDP responses。因此作者认为 fragmentation attack surface 已显著缩小，而本文攻击不依赖 fragmentation（来源：正文，Section 7.1.2）。

### 7.2 Other DNS Cache Poisoning Attacks

作者还讨论了针对 DNS stub resolvers 的 local/remote cache poisoning 和 port exhaustion 类攻击，指出这些工作不以 recursive resolvers 或 forwarders 为主要目标，与本文威胁面不同（来源：正文，Section 7.2）。

### 7.3 Breaking Xoshiro128**

作者提到 O’Neill 对 Xoshiro256** 的 full state reconstruction attack，可由 4 个 consecutive full PRNG outputs 恢复 state，并可适配到 Xoshiro128**。本文的区别是 RR-QMA 只观察 non-consecutive partial outputs，即每隔两个 PRNG steps 的 TXID low 16 bits，并从中恢复 internal state。作者认为该方法可推广到任意 XoshiroNNN**，只要有足够的 partial least-significant-bit outputs（来源：正文，Section 7.3）。

## 8. Conclusion

论文结论是：BIND 9 在 protocol field randomization 上存在根本弱点，导致 PRNG state recovery-based DNS cache poisoning 在 2025 年仍是现实威胁。攻击可在 realistic Internet conditions、10,000 cache-miss QPS heavy load、stateful firewalls 和 DNS cookies 存在时接近确定性成功（来源：正文，Section 8）。

作者强调，同一个弱 PRNG 同时支配 TXID、UDP source port 和 RRset shuffle，打开了从 RRset ordering 提取 PRNG state 的新攻击面。这使 pure client-side prediction 成为可能，降低了攻击者需要 attacker-controlled ANS 的程度，并降低 operational risk（来源：正文，Section 8）。

所有漏洞已 responsibly disclosed to ISC and FreeBSD，并导致 acknowledgments、two patches 和 CVEs（来源：正文，Section 8）。

## 9. Future Work

作者认为未来应在伦理约束下测试 production-grade resolvers，例如 ISP、enterprise 和 organization 使用的 resolver。由于完整攻击的核心在于预测 outbound query 的 TXID 和 UDP source port，因此可通过 inert version 只做参数预测与验证，不执行实际 harmful poisoning（来源：正文，Section 9）。

主要挑战是访问这些 production resolvers 所服务的内部网络，例如 ISP customer network 或 corporate internal network。进一步研究还可观察 patch propagation、patch coverage、BIND 9 market share 和 version breakdown，并通过周期性扫描研究这些属性随时间变化（来源：正文，Section 9）。

## Ethical Considerations

### Disclosures

作者于 2025 年 8 月 19 日向 ISC 披露 BIND vulnerabilities。PRNG vulnerability 被跟踪为 CVE-2025-40780；ISC 于 2025 年 10 月 22 日发布 patch，将 Xoshiro128** 替换为更安全的 `arc4random()` 或 `uv_random()`，并纳入 BIND 9.18.41、9.20.15 和 9.21.14（来源：正文，Ethical Considerations）。

RRset-order randomness issue 方面，ISC 承认 BIND RRset shuffling 从未意图提供 uniform randomness，并更新文档说明 `rrset-order random` 不保证 uniform distribution；从 BIND 9.21.14 开始，random option 被完全移除（来源：正文，Ethical Considerations）。

作者还于 2025 年 8 月 19 日向 FreeBSD Security Team 披露 Appendix A 的漏洞；该问题被跟踪为 CVE-2025-24934，FreeBSD 于 2025 年 10 月 22 日发布 patch（来源：正文，Ethical Considerations）。

### Experiments with live systems without informed consent

对 Section 5.6 的 5 个 open resolvers，作者只做 simulated attack，不实际 poison cache；queries 均为标准 DNS queries，触发的 outbound queries 只发往作者自己的 ANS。每台 server 查询速率不超过 1 query per second，总查询数为 220。脚本也被修改为不记录或打印 recovered internal PRNG state（来源：正文，Ethical Considerations）。

对 Section 5.7 的 third-party ANSes 和 DRINK server，作者攻击目标是自己的 resolver，第三方系统只接收标准 DNS queries；每台 server 速率不超过 1 query per second，总查询数约 10。作者因此认为对第三方系统风险极低（来源：正文，Ethical Considerations）。

### Stakeholder analysis

作者识别的利益相关方包括 BIND 9 operators、non-DNSSEC domain owners/operators，以及通过 BIND 9 resolver/forwarder 解析的 end users/devices。由于 ISC 以 high CVSS score 8.6 和 High severity 发布 advisory，且论文和 artifact 在 patch 后 3 个多月才公开，作者认为大型运营者应有窗口部署补丁，小型运营者也可能通过 OS distribution package updates 获得修复（来源：正文，Ethical Considerations）。

## Open Science

作者发布 Zenodo artifact，包含两个 client-side attack variants（RRset 和 RRset-ANY）的完整实现，以及复现实验所需文档。artifact 包含 C++20 和 Python 编写的 attacker client，README 提供使用说明。实验目标是 controlled testbed，包括 BIND 9 resolver victim、attacker-controlled ANS、attacker-controlled client 和 genuine ANS（来源：正文，Open Science）。

## Appendix A. The FreeBSD SO_REUSEPORT_LB Security Vulnerability

Appendix A 描述 FreeBSD 中 `SO_REUSEPORT_LB` 与 UDP `connect()` 交互导致的安全问题。标准语义下，UDP `connect()` 应限制后续 `recv()` 只接收指定 remote host/port 的 datagrams；但当 socket 在 bind 或 connect 前设置 `SO_REUSEPORT_LB` 时，FreeBSD 会允许任意 remote host/port 的 datagrams 进入该 socket（来源：正文，Appendix A）。

由于 BIND 9.18 在 outbound UDP sockets 上设置 `SO_REUSEPORT_LB`，攻击者可从任意 source IP 和 non-privileged port 发送 poisonous DNS response，不再需要 source IP spoofing 或绑定 privileged port 53。这降低了攻击门槛，尤其影响 FreeBSD 上运行的 BIND 9.18 forwarder/resolver。BIND 9.20/9.21 移除了 outbound socket 上该选项，因此不受此问题影响；但 9.18 当时仍保留该逻辑（来源：正文，Appendix A）。

## Appendix B. Adapting the RR-QMA Attack to BIND 9.18

### B.1 BIND 9.18’s Threading Model

BIND 9.18 有 listener threads 和 worker threads 两类线程，每类线程都有独立 PRNG instance。incoming datagrams 先由 OS 根据 transport 4-tuple 分配给 listener threads；listener 解析后按 query name hash 转发给 worker threads。TXID 和 UDP source port 在 worker thread 中生成，而 RRset order shuffle 在 listener thread 中构造，因此不能从 listener 的 RRset order 直接预测 worker 的 TXID/port（来源：正文，Appendix B.1）。

### B.2 BIND 9.18’s Internal Queues

BIND 9.18 使用 internal queues “buckets” 将 queries 从 listener threads 分派到 worker threads。query name 被 hash 到 bucket；bucket 是 FIFO queue，由单个 worker thread 处理。每个 worker 通常管理多个 buckets，历史上直到 9.18.33 为 32 个，9.18.35 后减少到 2-3 个（来源：正文，Appendix B.2）。

### B.3 Adapting the RR-QMA Attack to BIND 9.18

适配 BIND 9.18 的 RR-QMA 需要先为每个 worker thread 恢复 PRNG seed，并找到 representative domain。攻击者分轮发送 20 个 distinct query types 到同一 attacker-domain FQDN，以保证 query name hash 到同一 worker thread，并通过 attacker ANS 观察 TXID 恢复该 worker 的 128-bit PRNG state（来源：正文，Appendix B.3）。

随后攻击者要为每个 worker 找到 validated pair，并确定 target domain 与哪一个 worker/thread 和 bucket 相关。最后在 poisoning step 前先查询 representative domain 进行 PRNG synchronization，再立即查询 target domain，使预测的 TXID 和 UDP port 对应正确 PRNG instance。该 variant 不依赖 RRset randomization，但需要 attacker 控制 ANS 并观察发往该 ANS 的 queries（来源：正文，Appendix B.3）。

## Appendix C. Impact of UDP unavailable ports

当 BIND PRNG 生成的 UDP port 已被占用时，BIND 会 retry 并消耗额外 random value，打乱攻击者预期 PRNG sequence。高负载下 outstanding queries 更多，port collision 概率更高。作者给出估计：不可用端口平均数量约为 `L * RTT_ANS`，端口不可用概率约为 `L * RTT_ANS / R_ephemeral`；Linux 默认 `R_ephemeral` 为 28232，即 ports 32768-60999（来源：正文，Appendix C）。

该效应会降低单次攻击成功率上界，并要求 client-side port range inference 使用更大的 search window 来补偿偶发 skipped/replaced PRNG outputs（来源：正文，Appendix C）。