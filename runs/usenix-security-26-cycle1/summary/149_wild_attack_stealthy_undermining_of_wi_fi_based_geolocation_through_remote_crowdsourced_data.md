## 总体概括

这篇文章的大致领域是 Wi-Fi Positioning System (WPS) 安全，核心对象是 WPS provider 维护的 Location Lookup Table (LLT)，即 BSSID 到地理坐标的映射数据库。它要解决的问题是：攻击者是否能不靠近受害者、不在受害者现场发射 rogue AP 信号，而是远程污染 crowdsourced Wi-Fi reports，从基础设施层破坏 WPS 定位。

研究动机是传统 WPS spoofing 需要攻击者在受害者附近部署 rogue AP 并常常伴随 jamming，隐蔽性和持续性较差；而 WPS 的 LLT 依赖 crowdsourced data 更新，这给 falsified report injection 留下了攻击面。作者提出 WILD Attack：攻击者远程获取受害者位置附近的 target BSSIDs，在自己选择的位置广播伪造 Wi-Fi beacon，让真实设备按正常流程向 WPS provider 上报这些 BSSID 与攻击者位置坐标，从而诱导 LLT 被篡改或删除（来源：Figure 1，正文，Section 1）。

文章研究了 Google WPS、Apple WPS、A-Map 和 WiGLE 四个 provider，发现它们都接受 falsified reports，并采用不同冲突处理策略：Google WPS 为 majority-wins，WiGLE 为 each-report-counts，Apple WPS 与 A-Map 为 zero-trust；对应攻击结果包括 LLT Entry Tampering 和 LLT Entry Removal。Google WPS 约 11 天可被 tamper，Apple WPS 3 天内删除目标条目，A-Map 2 天内删除，WiGLE 可在 30 分钟内被篡改；攻击影响可持续 4 周到数月（来源：Table 1）。作者还提出 Hop-by-Hop Expansion 与 Last-Hex Enumeration 来远程发现 target BSSIDs，平均覆盖率从 66.5% 提升到 91.1%（来源：Figure 9）。案例展示了 large-scale DoS、ride-hailing misleading 和 GPS-less device service poisoning 等现实影响（来源：Figure 10-Figure 13）。

## 1. Introduction

作者首先介绍 WPS 的基本机制：设备扫描附近 AP 的 BSSID，将列表发送给 WPS provider，provider 查询 LLT 后返回估计位置。传统 WPS spoofing 通过收集目标地点 BSSIDs、在受害者附近重放这些 BSSID 并干扰真实 AP/GPS 来误导定位，但它需要物理接近、产生异常 Wi-Fi 信号，且攻击只在 rogue signal 持续广播时有效。

WILD Attack 的关键转变是攻击 LLT 本身，而不是攻击受害者现场的无线环境。攻击者在 attacker’s chosen location 广播 target BSSIDs，使真实设备提交包含伪造 BSSID 与该地点 GPS 坐标的 crowdsourced reports；provider 若据此更新 LLT，则受害者地点的真实设备之后会收到错误位置或无定位结果（来源：Figure 1，正文，Section 1）。论文提出两个核心挑战：一是理解 provider 如何接受并处理 falsified reports 与 legitimate reports 的冲突；二是远程获得受害者附近尽可能完整的 target BSSIDs。

主要贡献包括：提出 WILD Attack；系统分析四个 WPS provider 的冲突处理策略；提出 Hop-by-Hop Expansion 与 Last-Hex Enumeration；通过三个 case studies 展示现实影响（来源：正文，Section 1）。

## 2. Threat Model

威胁模型假设攻击者是 non-privileged attacker，目标是让受害者实际位置的设备收到 falsified location 或 no location result。受害者位置附近存在多个 legitimate Wi-Fi AP，这些 AP 在 provider 的 LLT 中已有条目，且仍持续被附近设备正常上报。

攻击者需要先获得 target APs 的 BSSID，然后在自己选择的位置广播 forged Wi-Fi signals，并通过 attacker-controlled devices 或附近 unwitting user devices 提交 falsified crowdsourced reports。由于相同 BSSID 同时从真实位置和伪造位置被上报，provider 会看到 geographically conflicting reports；攻击成功依赖于攻击者理解并操控 provider 的 conflict-resolution policy（来源：正文，Section 2）。

## 3. LLT Update Semantics

本节研究 WPS provider 如何用 crowdsourced data 更新 LLT，重点回答两个问题：provider 是否接受 falsified reports；当 legitimate reports 与 falsified reports 冲突时，provider 如何决策。作者测试 Google WPS、Apple WPS、A-Map 和 WiGLE，并在伦理约束下使用自控 AP/BSSID 进行实验（来源：正文，Section 3）。

### 3.1 Implementation Primitives

作者定义两个实验原语。第一是 Falsified Reports Generation：攻击者不用逆向内部上报接口，而是用 ESP32 或 SDR 等设备广播包含 target BSSIDs 的 forged beacon frames，让真实移动设备按正常系统行为提交报告；这绕过了 certificate pinning 和 source verification 对直接接口注入的限制（来源：正文，Section 3.1）。

第二是 LLT Entry Probing：作者利用各 provider 的 location query APIs 查询特定 BSSID 是否被记录，以及记录坐标是什么。若 BSSID 未记录则返回 null；若记录，则返回对应坐标映射。作者实测非特权攻击者可访问四个 provider 的查询 API（来源：正文，Section 3.1）。

### 3.2 Acceptance of Falsified Reports

作者设计 falsified-report condition 与 legitimate-report condition 对比实验。falsified condition 中构造 5 个从未出现在任何 provider LLT 中、但格式合法的 BSSID，在 attacker’s chosen location 用 ESP32 广播，并用 3 台移动设备提交报告；legitimate condition 中在同一地点部署 5 个全新真实 AP，用相同设备和应用行为提交正常报告（来源：Figure 2，正文，Section 3.2）。

结果显示四个 provider 都接受 falsified reports。Google WPS 中 5 个 target BSSIDs 约 10-14 天进入 LLT 并记录为攻击者位置；Apple WPS 与 A-Map 约 7 天；WiGLE 因支持 active submission，30 分钟内创建条目。legitimate condition 的记录时间与 falsified condition 几乎相同，说明这些 provider 未有效区分伪造与真实上报（来源：正文，Section 3.2）。

### 3.3 Resolution Under Report Conflicts

作者让同一组 5 个 BSSID 从两个位置 LA 和 LB 同时被上报，并改变两地距离。以 Google WPS 为例，当 LA-LB 距离为 183 米时，两个位置的报告被协同聚合，条目创建平均从单位置的 13 天缩短到 8 天，记录坐标落在两点之间，距 LA 平均 105 米、距 LB1 平均 91 米；当距离增至 392 米时，条目创建平均变慢到 23 天，5 个坐标中 4 个接近 LA、1 个接近 LB2，且均在对应位置 20 米内，表明 provider 将远距离报告视为 competing reports 而非 collaborative reports（来源：Figure 3，正文，Section 3.3）。

在 conflict-resolution policy 上，Google WPS 表现为 majority-wins：NA > NB 时条目靠近 LA，NB > NA 时靠近 LB；该策略既用于新条目创建，也用于已有条目更新。Apple WPS 与 A-Map 表现为 zero-trust：即使 NA=10、NB=1 这种明显数量差异，持续一个月也不创建目标条目；若条目已存在，Apple WPS 约 3 天删除，A-Map 约 2 天删除。WiGLE 表现为 each-report-counts：每次新报告都会影响已有坐标，约 10 次来自 LB 的报告可使先由 LA 创建的条目完全移动到 LB（来源：正文，Section 3.3）。

### 3.4 Dominance of Falsified Data

对 majority-wins 的 Google WPS，攻击者需要让 falsified reports 在数量上超过 legitimate reports。作者发现 Google Maps 后台运行时上报频率较低，约每 5-10 分钟一次；用户主动交互时初期上报可提升到约每 30-60 秒一次，但会逐渐回落。作者提出 Periodically Launch/Kill 脚本，每 2 分钟启动并终止 location-dependent service，使设备在静止且 GPS 坐标稳定时持续触发较高频率上报（来源：Figure 4，正文，Section 3.4）。

### 3.5 Vulnerability Exploration

作者把不同 policy 映射到攻击策略。对 majority-wins，攻击者使用 Automated App Triggering、Unwitting Signal Reporting 和 Collaborative Signal Broadcasting 来扩大 falsified report 数量；其中 Google WPS 约 200 米内的多点报告可被视为 collaborative，因此可在 attacker’s chosen location 周边部署多个 ESP32 扩大覆盖（来源：正文，Section 3.5）。

对 zero-trust，攻击者不必超过 legitimate volume，只需产生足够冲突即可触发已有 LLT entries 删除。对 each-report-counts 或 last-report-wins，攻击者可通过少量甚至单次 falsified report 使条目向 attacker’s chosen location 偏移，并在 legitimate reports 造成回移时再次提交伪造报告（来源：正文，Section 3.5）。

## 4. WILD Attack

本节验证 WILD Attack 在实际环境中的 stealthiness 与 persistence。作者选择三类 victim’s actual locations：校园高流量区域、城市住宅中流量区域、乡村 recreation center 低流量区域；约 50 米半径内移动设备数分别约为 65、24、7，对应人口密度约 10,000、3,500、1,000 people/km²。每个位置选择 10 个已存在于四个 provider LLT 中的 target APs。LT-LS 距离在低、中、高流量场景中分别约为 11 km、5 km、1 km（来源：正文，Section 4，Figure 5）。

作者观察到两类 LLT subversion：LLT Entry Tampering，即坐标被改写到 attacker’s chosen location；LLT Entry Removal，即条目从 LLT 中消失。四个 provider 的总体模式为：Google WPS majority-wins/tampering/约 11 天/持续 4 周；WiGLE each-report-counts/tampering/<30 min/持续数月；Apple WPS zero-trust/removal/3 天/>2 个月；A-Map zero-trust/removal/2 天/2-3 周（来源：Table 1）。

### 4.1 LLT Entry Tampering

Google WPS 的条目在 S1 Original、S2 Eliminated、S3 Tampered 三种状态间转移。典型过程是两阶段：先 S1→S2 删除原映射，再 S2→S3 接受伪造坐标；Figure 6a 中 Day 7-13 S2 增加、S1 减少，Day 13-20 S3 增加并替代 S2。偶尔也会直接 S1→S3，例如低流量 LTl 在 Day 9 有一个条目直接从 LT 转到 LS；作者认为这与 Google WPS 记录的 confidence score 有关，低置信条目更容易被直接更新（来源：Figure 6，正文，Section 4.1）。

攻击效果随 legitimate reporting 强度变化。低流量 LTl 中，到 Day 11 已有 1 个 AP 到 S3、8 个到 S2；到 Day 30，9 个在 S3、1 个在 S2。中流量 LTm 中，到 Day 11 有 8 个 AP 转到 S2 或 S3。高流量 LTh 中，到 Day 30 仍有 9 个 AP 处于 S2/S3，仅 1 个保持 S1（来源：Figure 6，正文，Section 4.1）。

持久性方面，作者在 Day 30 停止 forged signals 后继续监测。LTl 两周后仍有 6 个条目保持 S3，其余保持 S2，没有恢复到 S1；LTm 和 LTh 也类似，LTh 只有 2 个 AP 在两周内恢复。即使 4 周后，三个 target locations 都没有完全恢复（来源：Figure 6，正文，Section 4.1）。

WiGLE 中，单个 falsified report 即可使目标 AP 的 LLT entry 偏离原记录；数十个 falsified reports 可将坐标完全覆盖到 LS，具体数量取决于 LS-LT 距离。停止伪造报告 9 周后，LTm 中 10 个 AP 只有 7 个因 legitimate reports 略微偏离 LS，但仍在 LS 约 80 米范围内，说明恢复很慢且不充分（来源：正文，Section 4.1）。

### 4.2 LLT Entry Removal

Apple WPS 对 falsified reports 反应更快：连续 3 天从 LS 提交 falsified reports 后，三个 LT 中所有 target AP 的 LLT entries 都被删除，且不受 legitimate report volume 差异影响（来源：Figure 7，正文，Section 4.2）。停止攻击后，尽管作者确认 target APs 仍正常运行且能被附近设备接收，被删除条目至少 2 个月未恢复（来源：正文，Section 4.2）。

A-Map 与 Apple WPS 类似但更快：连续 2 天 falsified reports 即可删除任意 LT 的目标 LLT entries。持久性较短但仍显著：攻击停止后，LTh 的 10 个 target AP 条目持续 13 天未恢复，LTl 持续 19 天未恢复（来源：正文，Section 4.2）。

## 5. Target BSSIDs Discovery

为了让 WILD Attack 真正远程且隐蔽，攻击者需要获得受害者实际位置周边多数甚至全部 BSSID。物理到场扫描与攻击目标冲突；WiGLE 公开数据库又可能粗糙、过时。作者利用 Apple Geolocation API 查询某个 BSSID 时会返回邻近 BSSIDs 的特性，提出远程发现策略（来源：正文，Section 5）。

### 5.1 Hop-by-Hop Expansion

Hop-by-Hop Expansion 从一个初始已知 AP 开始，查询 Apple Geolocation API 得到邻近 BSSIDs 及坐标，然后选择距离 victim’s actual location 更近的未查询 BSSID 继续查询。若遇到覆盖空洞，则用 DFS 回溯探索其他 AP graph 分支。示例中，从 New York Times Square 出发，可在 59 hops 后发现 8.3 km 外 LaGuardia Airport 附近市场的 target BSSIDs（来源：Figure 8，Appendix A）。

评估中，作者选择城市内 9 个地点，先用 Hop-by-Hop Expansion 远程发现 BSSID，再实地扫描并排除所有 provider 数据库都未记录的 AP，将剩余扫描列表作为 target BSSIDs full list。Hop-by-Hop Expansion 平均恢复 66.5%；例如 Location #1 实地扫描到 77 个 BSSID，但只发现 40 个，说明单独使用该策略覆盖不足（来源：Figure 9，正文，Section 5.1）。

### 5.2 Last-Hex Enumeration

作者发现很多未发现 BSSID 只与已发现 BSSID 的最后一个十六进制位不同，这符合一个物理 AP 在不同频段广播多个相邻 BSSID 的常见做法。例如发现 78:29:ed:xx:xx:1e 时，可能漏掉 78:29:ed:xx:xx:1f。Last-Hex Enumeration 因此枚举同一前缀下最后一位的 16 种变化，并用 Apple Geolocation API 验证是否存在（来源：正文，Section 5.2）。

结合 Last-Hex Enumeration 后，9 个地点几乎都达到 90% 以上覆盖，平均覆盖率为 91.1%（来源：Figure 9）。作者还讨论若 Apple 禁止返回 neighboring BSSIDs，攻击者初次发现的列表仍会在较长时间内有效：在 1 km 区域持续监测中，一个月后每日观测 BSSID 的 95.4% 仍来自初始列表（来源：Figure 14，Appendix B）。

## 6. Case Studies

本节展示 WILD Attack 的现实影响。作者指出现代定位通常融合 GPS、WPS 和 cellular signals；cellular 通常只有数百米精度，WILD Attack 的实际影响取决于 GPS 是否不可用、较弱，或设备根本无 GPS。作者分别研究 no GPS signal、weak GPS signal 和 GPS-less devices 三种场景（来源：正文，Section 6）。

### 6.1 Large-scale DoS

作者选择 Tallinn, Estonia 作为 GPS-denied zone 案例，因为 GPSJAM.org 显示该区域长期存在较强 GPS interference。利用 Hop-by-Hop Expansion 和 Last-Hex Enumeration，作者在以 Tallinn 中心坐标 (59.437°N, 24.738°E) 为中心、10 km 半径内发现 262,073 个 BSSIDs（来源：Figure 10，正文，Section 6.1）。

作者未实际攻击 Tallinn，而是估算成本。单个 ESP32 约 1 USD，可模拟约 50 个 BSSID；覆盖 262,073 个 BSSID 需要约 5,242 个 ESP32，总硬件成本约 5,242 USD。对 Apple WPS，这可导致大规模 LLT Entry Removal，形成 city-scale DoS；对 Google WPS，还可将条目指向攻击者指定位置（来源：Figure 10，正文，Section 6.1）。

### 6.2 Ride-hailing Misleading

在弱 GPS 城市区域，作者独立测得 GPS-alone accuracy 约 115 米，而 WPS accuracy 为 12 米，因此设备会优先使用更精确的 WPS。正常情况下，Uber app 中定位点与 pickup pin 匹配，反映 WPS 的 12 米精度（来源：Figure 11a，正文，Section 6.2）。

对 Apple WPS 的 LLT Entry Removal，攻击后 iOS 设备无法使用 Apple WPS，只能依赖 GPS；估计位置相对真实位置偏移约 60 米，uncertainty radius 约 100 米，与 standalone GPS 精度一致。这足以跨越城市街区，导致司机和乘客难以会合（来源：Figure 11b，正文，Section 6.2）。

对 Google WPS 的 LLT Entry Tampering，作者将 target APs 的 LLT entries 移动到 5 km 外；Android 设备上的 Uber 随后自动选择 5 km 外的 tampered location 作为 pickup point。作者强调 5 km 只是案例，attacker’s chosen location 理论上可为任意地点（来源：Figure 12，正文，Section 6.2）。

### 6.3 Service Poisoning on GPS-less Devices

对于没有 GPS 硬件的 laptop/desktop，即使环境中 GPS 信号很强，设备仍主要依赖 WPS。作者在强 GPS 的开放区域，将周边 AP 的 Google WPS LLT entries tamper 到 Tokyo, Japan，然后在 Lenovo Legion T7 desktop 上用 Google browser 搜索 location-related queries。

结果显示，“McDonald’s”“local facial spa”等查询返回 Tokyo 的结果和广告，而不是受害者真实位置结果。这说明 WILD Attack 可污染 GPS-less devices 上的 online shopping、targeted advertising、personalized content delivery 等服务（来源：Figure 13，正文，Section 6.3）。

### 6.4 Why Existing WPS Spoofing Falls Short

作者比较传统 WPS spoofing 与 WILD Attack。对 10 km 半径的大规模 DoS，传统 spoofing 若每个 rogue AP 覆盖约 50 米，需要至少 40,000 个 spoofing devices 均匀部署在目标区域，并且必须持续广播，否则设备会快速恢复正确定位（来源：正文，Section 6.4）。

在 ride-hailing 和 GPS-less service poisoning 中，传统 spoofing 还要求攻击者知道受害者何时发起定位，并在受害者附近持续发射信号；例如桌面设备在家中搜索时，攻击者几乎不可能进入其住宅附近精确启动攻击。因此传统方法难以复制 WILD Attack 的远程、持久和隐蔽影响（来源：正文，Section 6.4）。

## 7. Discussion and Countermeasures

作者讨论了攻击增强：如果攻击者希望 falsified reports 对应任意坐标，而不是其物理位置，可在 attacker’s physical site 同时发起 GPS spoofing，使附近设备把 target BSSIDs 与攻击者指定 GPS 坐标一起上报。在 majority-wins、last-report-wins 或 each-report-counts 模型下，这可把 LLT entries tamper 到任意位置（来源：正文，Section 7）。

防御建议包括：限制 Apple Geolocation API 返回 neighboring BSSIDs，或仅返回非常近距离范围内的结果，例如 10 米，以削弱远程 target BSSID discovery；采用 zero-trust 思路避免静默返回错误坐标，但要细化实现，避免长期删除造成 DoS；引入 anomaly detection、temporary quarantine、GPS/cellular/historical pattern cross-checking、设备历史信誉权重，以及自动恢复机制，在异常数据消退后恢复最常见或最后稳定的合法坐标（来源：正文，Section 7）。

作者还进行了 responsible disclosure：向 Google、Apple、A-Map 和 WiGLE 报告漏洞。Google 通过 Bug Hunters program 确认并交由 Trust & Safety Team 内部审查；Apple Product Security Team 确认收到并要求补充材料；A-Map 表示未来产品改进会考虑该漏洞；WiGLE 表示依赖 per-user credibility 和 clustering，但作者实测新注册用户仍能诱导有效 subversion（来源：正文，Section 7）。

## 8. Related Work

相关工作分三类。第一是 WPS Spoofing Attacks，包括 Tippenhauer et al. 对 Skyhook 的早期 spoofing，以及后续针对 Google、Apple、Microsoft 的 jamming-assisted spoofing；这些工作主要依赖受害者附近 rogue AP 和 jamming，隐蔽性与可扩展性受限。作者指出 Tippenhauer et al. 曾涉及 LLT 数据污染，但更多是 spoofing 设置的副产物，并未系统研究 provider 对 conflicting crowdsourced reports 的 policy（来源：正文，Section 8）。

第二是 Apple Geolocation API 相关工作，如 IPvSeeYou 和后续大规模 Wi-Fi positioning surveillance 研究，使用 Apple API 获取 BSSID-location 映射或分析 AP 移动。本文不同之处在于主动、定向地发现特定 victim site 附近的 target BSSIDs，并服务于 WILD Attack（来源：正文，Section 8）。

第三是 crowd-sourcing in Location-Based Services，包括 Waze/Google Maps 等 crowdsourced mapping service 的 Sybil/data poisoning，以及 secure crowdsourced indoor positioning。本文将关注点推进到全球 WPS infrastructure，研究 provider-level LLT update policy 如何导致长期、远程、基础设施级 poisoning（来源：正文，Section 8）。

## 9. Conclusion

论文总结认为，WILD Attack 能通过 crowdsourced data injection 远程、隐蔽、持久地破坏 WPS infrastructure。四个主流 provider 都会接受 falsified reports，但冲突处理策略不同，从而导致 LLT Entry Tampering 或 LLT Entry Removal。作者提出的 target BSSID discovery 策略使攻击者可远程获得受害者周边足够完整的 BSSID 集合，并通过 large-scale DoS、ride-hailing misleading 和 GPS-less service poisoning 展示现实风险（来源：正文，Section 9）。

## Ethical Considerations

作者说明研究涉及 WPS providers、LS/LT 两地用户、依赖 WPS 的服务提供商和 WPS 生态。机构 IRB 确认该研究不构成人类受试者研究。Section 3 的 LLT semantics 实验使用作者自控 AP；一旦条目被删除或记录为伪造坐标，就关闭对应 AP，避免用户设备接收并被误导。Section 4 中作者只攻击少量自控目标 AP，并确保周边有足够 unattacked legitimate AP 主导定位。Section 6.2 和 Section 6.3 的案例在无外部用户的封闭时段进行，Uber 案例没有真正请求车辆，测试后关闭自控 AP 并恢复记录（来源：Ethical Considerations）。

## Open Science

作者提供 Zenodo artifact repository，包含三类核心组件：LLT Probing Tools、Target BSSID Discovery Tools，以及 WILD Attack 使用的 BSSID-coordinate datasets（来源：Open Science）。

## Appendix A. Hop-by-Hop Expansion Algorithm

Appendix A 给出 Hop-by-Hop Expansion 的伪代码。算法维护按距离 LT 排序的 priority queue Q、discovered target BSSIDs 集合 D、visited BSSIDs 集合 V；从初始 BSSID b0 开始反复调用 APPLEQUERY(b)，把距 LT 100 米内的 BSSID 加入 D，并将未访问邻居按到 LT 的距离入队，直到 Q 为空（来源：Algorithm 1）。

## Appendix B. Sustained Utility of Discovered BSSIDs

Appendix B 评估若 Apple 立即关闭 neighboring BSSIDs 返回功能，攻击者已发现 BSSID 列表还能维持多久。作者在 1 km 区域先发现 BSSIDs，再持续重复监测相对初始列表的变化。结果显示，一个月后，当天观测到的 BSSID 中仍有 95.4% 来自初始列表，说明初次发现的 target BSSID set 在较长时间内仍具有攻击价值（来源：Figure 14）。