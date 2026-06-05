## 总体概括

这篇文章的大致领域是 Bluetooth Low Energy (BLE) offline finding networks 的隐私与反跟踪安全，重点分析 Apple Find My、Google Find My Device 等系统如何被 AirTag 类 tag 滥用于 stalking。

它要解决的问题是：现有 anti-stalking 机制依赖“检测并告警”，但攻击者可以通过修改硬件、伪装设备类型、控制 beacon rotation、隐藏 tag 等方式绕过告警，使受害者位置继续被报告给攻击者。

研究动机是：offline finding tag 便宜、小、低功耗、易隐藏，且依赖周围手机代为上传位置；这使其既适合找回物品，也天然适合被滥用于未经同意的位置跟踪。作者认为现有厂商补丁没有修复核心设计缺陷。

作者的核心方法是 **PrivacyShield**：利用 offline finding BLE beacons 未认证、可被 relay 到任意地点的事实，构建一个 relay network。受害者或附近第三方设备 sniff 到 tag beacon 后上传到 PrivacyShield server，relay station 在其他地点重放这些 beacons，使 Apple/Google 网络收到伪位置报告，从攻击者视角掩盖真实位置（来源：Figure 4）。

重要成果包括：作者系统化提出触发 tracking alert 所需的四个前提 PR1-PR4，并展示对应绕过攻击 A1-A4；实现了基于 AirGuard Android app、ESP32 relay firmware 和 Flask server 的原型；在 Apple Find My 上实验表明，当 relay 频率为 `f = 2Hz`、`no = nr = 1` 时，AirTag 会可靠显示在 relay 位置；在 `no ≃ 70, nr = 2` 且 `f >= 2Hz` 时也能成功掩盖或扰乱真实位置（来源：Table 2）。

## 1. Introduction

论文首先说明 offline finding networks 的扩张背景：Apple 在 2019 年推出 Find My / AirTag，Google 在 2024 年初推动 Find My Device，Apple 和 Google 还共同推进 unwanted tracking 标准化。Apple、Google、Samsung、Tile 等系统虽实现不同，但都依赖 tag 广播 BLE beacon，附近联网设备上传加密位置报告，tag owner 再查询位置。

作者指出，这种设计让 tag 便宜、小巧、省电，也让攻击者能把 tag 放进受害者包里或车上，通过网络位置报告跟踪受害者。现有 anti-tracking 措施如未知 tag 随行告警、AirTag speaker 等，容易被低成本绕过，例如禁用 speaker 或使用 custom tag 控制 beacon rotation。

论文提出 PrivacyShield，核心是 relay 未认证 BLE beacons 到任意物理地点，使 finding network 记录错误位置，从攻击者视角混淆受害者真实位置。该设计是 generic 的，理论上适用于任何 offline finding network；也是 selective 的，只影响处于 PrivacyShield client BLE 范围内的 tag，离开后合法 tag 可重新被正常定位。原型使用 ESP32 relay、smartphone application 上传 BLE advertisements，并主要针对 Apple AirTags 评估（来源：正文，Section 1）。

作者列出三项贡献：深入分析 BLE beacons 在 offline finding networks 中的作用与 anti-stalking 缺陷；提出无需 offline finding provider 合作的 defensive relay network；通过开源原型实验证明 PrivacyShield 可有效掩盖 tag 位置（来源：正文，Section 1）。

## 2. Offline Finding Networks

本节介绍 offline finding networks 的通用流程。tag 是低成本、电池供电、小型便携设备，广播 BLE advertisements 而不连接互联网；附近 smartphone 等 finder 设备检测 beacon 后，把自身位置和 tag identifier 上传到 backend；tag owner 之后查询并显示位置。Figure 1 以 Apple Find My 展示了四步流程：tag 广播 identifier、finder 上传位置报告、owner 查询报告、owner 确定 tag 位置（来源：Figure 1）。

系统选择 connection-less BLE advertisements，而不是 BLE connection，因为连接会增加能耗、延迟并限制并发；文中提到 Android 最新版本最多 16 个 concurrent BLE links（来源：正文，Section 2）。标准 BLE advertisement payload 只有 37 bytes，包括 link-layer address 和必要字段，因此 beacon 格式与密钥材料必须非常紧凑（来源：正文，Section 3.2.1）。

位置报告通常 end-to-end encrypted：Apple Find My 和 Google Find My Device 只向服务器上传加密位置报告，只有 tag owner 可解密；Samsung SmartThings Find 的位置报告未端到端加密，backend 可看到 tag 位置（来源：正文，Section 2）。Apple/Google/Samsung 将报告功能集成在 OS 或 Android distribution 中，Tile 则依赖 mobile app。offline finding networks 还可定位 smartphones、laptops、wearables 等非 tag 设备。

## 3. Privacy Risks in Finding Networks

本节定义威胁模型，并系统化说明现有 anti-stalking 措施为什么不足。作者把 tracking alert 的触发条件抽象为四个 prerequisites PR1-PR4，并展示攻击者只要破坏任一前提就能抑制告警。

### 3.1 Threat Model

攻击者是 offline finding network 中的恶意参与者，目标是用 tag 跟踪他人。攻击者能把 tag 放入受害者口袋、包中或车上，也能修改 tag 硬件和固件，例如禁用 built-in speaker、修改 firmware，或通过 OpenHaystack 构建 custom attacker tag。

受害者被 attacker tag 跟踪，可使用 iOS/Android 内置 tracking detection 或 AirGuard 等 app 检测。但受害者不一定能物理接触 tag，因为攻击者可能隐藏 tag 或禁用 speaker。攻击成功条件是攻击者能通过 offline finding network 获得受害者真实物理位置（来源：正文，Section 3.1）。

### 3.2 Limitations of Anti-Stalking Measures

作者指出，现有机制通常在 unknown tag 长时间、多地点跟随用户时显示 notification，并让 tag speaker 发声以辅助定位；Figure 2 展示了 iPhone 在 AirTag 跟随约 3 km、约 40 min 后显示 tracking alert（来源：Figure 2）。但这些机制是对现有系统的补丁，依赖若干可被绕过的前提。

#### 3.2.1 Provisioning a Tag

provisioning 阶段通过 BLE connection 在 tag 和 owner device 间安装 key material；key material 作为 KDF seed 生成 rotating ephemeral asymmetric keys，ephemeral public key 后续被放入 BLE beacon 作为 tag identifier。Apple 和 Google 使用 Elliptic Curve Cryptography (ECC)，因为 ECC key 更短、更适合 BLE beacon 的小 payload（来源：正文，Section 3.2.1）。

PR1 是 **Dedicated tag**：tracking device 必须被识别为 tag，例如 Apple AirTag。作者指出 AirTag 与 iPhone 的 offline finding beacon 格式只差一个 bit，而 iPhone 类非 tag beacon 不触发 Apple Find My tracking alert。因此 A1 攻击是 custom tag 伪装成 iPhone：作者用 ESP32 记录 AirTag advertisement，修改 device type flag 后重放，仍可通过 Apple Find My app 定位 custom tag，但不会触发 tag 类告警（来源：正文，Section 3.2.1）。

#### 3.2.2 Losing a Tag

tag 离开 owner 后进入 separated mode，广播包含 ephemeral public key 的 BLE beacons。identifier 和 BLE address 会定期旋转，以避免广播 identifier 自身成为长期跟踪信号。near-owner mode 下 rotation 约 15 min；separated mode 下 tag 每 24 h 更换 identifier，以便 anti-tracking 检测连续跟随（来源：正文，Section 3.2.2）。

PR2 是 **Separated mode**：tag 必须远离 owner 才进入可触发告警的 separated mode。Apple/Google 标准草案要求 tag 至少在最后一次连接 owner device 后 30 min 才从 near-owner 进入 separated mode（来源：正文，Section 3.2.2）。

Table 1 对 Apple 和 Google 的实现进行了细化：Apple 只用 legacy advertisements、NIST P-224 public key、ANSI X.963 KDF、AES-128-GCM；Google 支持 legacy 和 extended advertisements，使用 SECP160R1 / SECP256R1 public key x coordinate、AES-256-EAX；Apple separated mode key/BLE address rotation 为 24 h，Google key rotation 约 1024 s 加 small random backoff，separated mode BLE address rotation 为 24 h（来源：Table 1）。

#### 3.2.3 Encountering a Tag

PR3 是 **Continuous detection**：tag 必须被持续检测一段时间，文中给出的范围是 30 min 到 multiple hours。作者指出 AirTag 一离开 owner device 就开始广播，攻击者可利用告警前约 30 min 的窗口跟踪受害者，形成 A2：early separated tags tracking（来源：正文，Section 3.2.3）。

PR4 是 **Non-stationary detection**：tag 必须随受害者移动。作者实验发现，携带 AirTag 行进约 3 km、约 30 min 才触发告警；stationary tag 的 location reports 可能出现距离真实位置最多 500 m 的 outliers，因此 Apple 可能选择更大距离阈值来补偿误报（来源：正文，Section 3.2.3）。A3 攻击是 custom tag 高频旋转 identifier，使其被识别为多个不同 AirTag，从而破坏连续检测和非静止检测条件。

Figure 3 描述位置报告的 cryptographic workflow：finder 收到 tag public key `p`，生成 ephemeral key pair `s', p'`，通过 ECDH 派生 secret，再用 authenticated encryption 加密位置并上传 `p'`、密文位置和 broadcast public key identifier；BLE beacon 本身未认证，只有 location report 被认证（来源：Figure 3）。

#### 3.2.4 Locating a Tag

从受害者角度，收到 tracking alert 后仍需要物理找到并禁用 tag；现有 tag 不支持 remote disabling，标准草案也未包含该功能。A4 攻击是隐藏 tag 或禁用 built-in speaker，让受害者无法定位并拆除 tag（来源：正文，Section 3.2.4）。

从 tag owner 角度，owner device 根据 provisioned key material 跟随 key rotation，查询最近 public key 对应的位置报告，再用自身 private key 和 finder ephemeral public key 通过 ECDH 解密位置。Apple Find My 显示 tag 的 last reported location；Google Find My Device 需要多个 location reports 并在 owner device 端聚合，因为报告 end-to-end encrypted（来源：正文，Section 3.2.4；Figure 3）。

## 4. PrivacyShield

本节提出 PrivacyShield。作者的关键观察是：由于 BLE beacon 未认证且不携带位置，relay 后的 beacon 从协议格式上与原始 beacon 不可区分。PrivacyShield 将通常用于攻击的 wireless relay 技术转化为防御机制，通过制造多个伪位置来掩盖受害者真实位置（来源：正文，Section 4）。

### 4.1 Requirements

PrivacyShield 的五个需求是：R1 immediate protection，即 tag 一被放到受害者身上就应生效；R2 transparent to network operators，即无需 Apple/Google 合作；R3 robust to attacker interference，即攻击者不能轻易阻止；R4 resilience against customized hard- and firmware，即 custom malicious tags 也应被覆盖；R5 non-detectable by an attacker，即攻击者不应轻易发现系统存在（来源：正文，Section 4.1）。

### 4.2 Design

PrivacyShield 采用 client-server model。client 可作为 sniffer 和/或 relay：sniffer 被动监听 offline finding tag 的 BLE advertisements，并把 beacon payload 上传到 PrivacyShield server；relay 从 server 拉取 beacons，在任意地点配置 Bluetooth interface 的 link-layer address 并重放 beacon。Figure 4 展示流程：原始 AirTag beacon 被第三方设备上传给 Apple，同时被 PrivacyShield sniffer 上传到 PrivacyShield server；relay 在另一地点重发，周围第三方设备再向 Apple 上传 relay 位置报告；如果 relay reports 淹没原始信号，攻击者看到的是 masked location（来源：Figure 4）。

设计上，PrivacyShield 不直接向 Apple/Google server 注入伪 location reports，而是依赖第三方设备正常上传 relay beacon 的位置报告。原因是 direct API 需要 authenticated users，批量上传异常报告可能被过滤或封号；而 relay advertisements 与原始 beacon 无法区分，PrivacyShield 也不直接接触 network operator servers，因此满足 R2（来源：正文，Section 4.2）。

server 可通过 push-pull model 在多个 server instance 间转发 advertisement messages，提升覆盖范围和 resilience。server 不把全部 beacons 返回给 relay，而是可配置返回数量，以保证 fairness 和 liveness：fairness 表示 beacon 被 relay 的概率均匀，liveness 表示任何提交的 advertisement 最终会被 relay（来源：正文，Section 4.2）。

relay 应部署在高人流地点，如 train stations、airports 等，因为需要足够多 third-party devices 拾取 relay beacon 并上传位置。单个 relay technically sufficient，但地理分布式 relay 可生成更可信的 fake location；例如同城 relay 比 New York City 到 San Francisco 这种跨远距离 relay 更不容易引起攻击者怀疑（来源：正文，Section 4.2）。

PrivacyShield 对 A1-A4 的防御方式是：不区分 tag/device class，因此覆盖伪装成 iPhone 的 custom tag；不等待 grace period，因此缩短 A2 利用窗口；不依赖硬件 speaker，因此 A4 无效；不根据 beacon 出现频率或持续时间做 relay 决策，因此可应对 A3 高频 identifier rotation（来源：正文，Section 4.2）。

### 4.3 Implementation

原型主要针对 Apple Find My / AirTags，因为 AirTags 普及、便宜、生态成熟，且可通过 advertisement 固定 byte patterns 识别（来源：Table 3）。sniffing component 基于 AirGuard Android app 扩展：AirGuard 已能解析 encountered beacons 并按 device type 存本地数据库，Android BLE API 还能提供 signal strength；作者用 link-layer address 和信号强度过滤实验设备，避免干扰其他 tag（来源：正文，Section 4.3）。

relay component 是 Espressif ESP32 custom firmware。ESP32 具备 WiFi 和 BLE，开发板成本低于 1 美元；relay 通过 WiFi 连接 server，获取 beacons 后通过 BLE interface 发射（来源：正文，Section 4.3）。server 基于 Python Flask，提供 RESTful API 供提交和检索 advertisements；public keys 存入数据库并 round-robin 返回。作者把 broadcast key 在检测后视为 24 h 有效，因为这是 offline finding networks 常见 identifier rotation frequency；实验也显示 Apple Find My 接受使用超过 24 h 的 key（来源：正文，Section 4.3）。

## 5. Evaluation

本节评估 PrivacyShield 在 Apple Find My 上掩盖位置的可行性、relay 频率影响、以及原始/relay 位置附近设备数量影响。

### 5.1 Ethical Considerations

实验经过 IRB clearance。作者只存储和处理自己 tag 的信息，立即丢弃其他可能记录的数据；通过 BLE link-layer address filtering 等技术措施避免影响第三方 tag 和 Apple Find My 合法功能（来源：正文，Section 5.1）。

### 5.2 Experiment Setup

实验聚焦 Apple Find My。变量包括 relay beacon emission frequency `f`、拾取原始 beacon 的设备数 `no`、拾取 relay beacon 的设备数 `nr`。直觉上，增加 `f` 或增加 `nr/no` 比值会提高 masking 成功率（来源：正文，Section 5.2）。

所有实验使用一个 Apple AirTag 代表 attacker-controlled tag，定义两个相距约 4 km 的地点 A 和 B：A 是 AirTag 真实位置，B 是 beacon relay 位置。设备使用多台 iPhone 11 和 11 Pro；一台与 AirTag 使用同一 Apple ID 代表 attacker，其余使用不同 Apple ID 代表 third-party devices。Figure 5 展示 A/B 两地分离、攻击者 iPhone 关闭 Bluetooth 以让 AirTag 进入 separated mode 的设置（来源：Figure 5）。

研究问题包括：RQ1 能否在 Apple Find My 中 masking victim location；RQ2 relay frequency `f` 如何影响 masking 成功；RQ3 `no` 和 `nr` 的变化如何影响 masking 成功（来源：正文，Section 5.2）。

### 5.3 Feasibility (RQ1)

RQ1 实验使用三台 iPhones 和一个 AirTag：一台 attacker iPhone 与 AirTag 同 Apple ID，另外两台作为第三方设备分别位于 A 和 B，因此 `no = nr = 1`。relay station 基于 ESP32 firmware 从 server 获取 beacons（来源：Figure 5；正文，Section 5.3）。

作者把 AirTag beacon 从 A relay 到 B，并以 `f = 2Hz`，即每 500 ms 重发一次。结果是 attacker iPhone 查看 Find My 时，AirTag 可靠显示在 B，即 relay 位置，而非真实位置 A；Figure 6 截图中显示到真实 AirTag 位置的距离约 4 km，地图显示的是 relay 位置（来源：Figure 6；正文，Section 5.3）。

### 5.4 Dependence on f (RQ2)

RQ2 固定 `no = nr = 1`，调整 relay frequency `f`。AirTag 通常每 2 s 发一次 BLE advertisement，即 `f = 0.5Hz`；作者从 Apple iCloud API 获取 location reports，并与 Find My app 显示结果关联（来源：正文，Section 5.4）。

实验观察到 iPhone 每 5-10 min 上传一次 location report，并附带 confidence score；虽然 Apple 未文档化该 score，但更高 beacon emission frequency 会带来更高 score，暗示 score 与收到的 beacon 数量有关（来源：正文，Section 5.4）。

当 relay 频率与原始 AirTag 相同，即 `f = 0.5Hz` 时，Apple Find My 不再更新攻击者 app 中的位置，Figure 7 显示 location report 不再更新；这说明 Apple 可能不会合并相互矛盾的位置报告，而是在没有明显强信号位置时丢弃它们。`f = 2Hz` 时，AirTag 可靠显示为 relay location；`f = 1Hz` 时，Find My app 显示位置在 A 与 B 间来回跳动（来源：Figure 7；正文，Section 5.4）。

### 5.5 Dependence on no, nr (RQ3)

RQ3 改变原始位置和 relay 位置附近设备数。第一组把 relay 放到 crowded train station 等公共地点，作者根据 Apple API 返回的位置报告估计 `nr ≃ 70`；当 `no = 1, f = 0.5Hz` 时，Find My app 始终把 AirTag 显示在 relay location，尽管 iCloud API 仍返回少量真实位置报告（来源：正文，Section 5.5）。

第二组反向设置：AirTag 位于高人流地点，`no ≃ 70`，relay 端为 `nr = 1` 或 `nr = 2`，`f` 从 `0.5Hz` 到 `5Hz`，每种组合观察至少 10 min。作者检索到 AirTag 真实位置 325 条 location reports、relay 位置 18 条 reports；只有 `nr = 2` 且 `f >= 2Hz` 时，AirTag reported location 在真实位置与 relay 位置间跳动，其他情况下即 `nr = 1` 或 `f < 2Hz`，AirTag 显示在真实位置（来源：正文，Section 5.5）。

Table 2 汇总结果：`no = nr = 1` 时，`f = 5Hz` 和 `2Hz` 可靠 masking，`1Hz` 来回跳动，`0.5Hz` 不报告位置；`no ≃ 70, nr = 1` 时所有频率均失败；`no ≃ 70, nr = 2` 时，`5Hz` 和 `2Hz` 可靠 masking，`1Hz` 跳动，`0.5Hz` 失败。除失败外，跳动和无位置报告都被作者视为 defender success，因为攻击者无法可靠获得真实位置（来源：Table 2）。

## 6. Discussion

本节讨论实验启示、厂商可采取的改进，以及 PrivacyShield 的局限。作者把 PrivacyShield 定位为 stop-gap solution：在 offline finding network operators 修改协议前，给受害者一个无需厂商合作的临时防御手段。

### 6.1 Takeaways

作者建议缩短 tracking alert 的时间窗口。Section 3.2 显示约 30 min 告警延迟已足够攻击者获知通勤路线或住址；缩短窗口会增加 false positives，因此可配合 allowlist，让用户对确认安全的 tag 永久静默告警（来源：正文，Section 6.1）。

第二个建议是对所有 device classes 显示 tracking alerts，而不只针对 AirTag 类 tag。作者实验和已有研究都显示，custom tag 伪装成 iPhone 可绕过告警；按 device class 排除告警会留下明显攻击面，但全设备告警也可能增加 false positives（来源：正文，Section 6.1）。

第三个建议是建立 tag owner identification / ownership registry，供 law enforcement 在 tag 被滥用时追溯 owner。Apple/Google unwanted tracking proposal 提出类似机制，但 custom hard-/firmware 可绕过注册，且该方案会降低 benign tag owners 对 network operator 的匿名性（来源：正文，Section 6.1）。

第四个建议是限制 location report downloads 到 genuine hard- and firmware，例如要求下载报告的设备 attest 自己是真实 iPhone 且运行 Apple 原生 Find My app，从而阻止 OpenHaystack 类 custom tag 下载报告。第五个建议是检测 relay attacks：因为 end-to-end encrypted 报告让 operator 无法判断 relay，但 owner client 解密全量 reports 后可发现不合理移动模式，例如 tag 在几秒内跨越数公里；当前 UI 只显示单个位置，缺少让用户审查、聚类或丢弃 reports 的能力（来源：正文，Section 6.1）。

### 6.2 Limitations

PrivacyShield 的第一个限制是攻击者若能自定义 client 并获取、解密全部 location reports，可能做统计分析过滤 relay reports。例如通过高频 key rotation 对相邻 beacon 的位置轨迹做叠加，或按 timestamp 试图区分原始报告和 relay 报告。作者认为 timestamp 不可靠，因为 Apple Find My timestamp resolution 为 1 s，而 PrivacyShield 可在几毫秒内 relay beacon，主要下界是 network latency（来源：正文，Section 6.2）。

第二个限制是 ground-truth knowledge：如果攻击者已知受害者住所等固定位置，可把 reports 与先验知识相关联。但 PrivacyShield 仍可通过选择可信 relay location 提供部分保护，例如让攻击者以为受害者在家而非运动中心，或反之，从而不暴露新的常去地点（来源：正文，Section 6.2）。

第三个限制是 real-world scaling。PrivacyShield 不需要很多 relay stations 才能 masking，但要生成更细粒度、更真实的 fake locations，需要足够多 relay stations 和 clients。作者估计 ESP32 board、SIM module、小太阳能板和电池的单套消费者成本约 15 美元；低成本有助于 plug-and-play deployment（来源：正文，Section 6.2）。

第四个限制是对 legitimate tracking 的临时影响。只要合法 tag 处于 PrivacyShield client 的 BLE 范围内，它的位置报告也可能被 relay，从而暂时降低找回能力；离开受害者附近后，合法 tag 可重新正常定位。作者承认这可能被滥用为隐藏被盗物品，但认为保护 stalking victims 的隐私和安全优先（来源：正文，Section 6.2）。

第五个限制是 PrivacyShield 只针对 BLE-based offline finding networks，对 GPS trackers 等其他技术无效；GPS-based stalking 需要 jamming 或移除 tracker 等正交方案。最后，若 Apple/Google 合作，可通过协议层 redesign 或系统设置减轻问题，但简单 opt-out 会演化为 built-in denial-of-service，因此作者仍认为无需 vendor cooperation 的 PrivacyShield 是现实 stop-gap（来源：正文，Section 6.2）。

## 7. Related Work

相关工作包括早期 Bluetooth finder 安全分析、offline finding efficiency、Apple Find My 安全隐私研究、OpenHaystack、AirGuard，以及 anti-stalking protocol 改进。Weller et al. 分析 AirTag 前的 Bluetooth tags，并提出 PrivateFind；Li et al. 提出 ElastiCast，通过自适应 advertisement broadcast 和 scan windows 改善 finding latency（来源：正文，Section 7）。

Heinrich et al. 首先分析 Apple Find My location report accuracy，并发现 Apple 可能关联 end-to-end encrypted reports 来推断用户接近关系；同一团队提出 OpenHaystack 和 AirGuard。AirGuard 是 Android app，可检测附近 tag 并触发 tag speaker，无需等待 Apple/Google heuristics（来源：正文，Section 7）。

Turk et al. 研究 Apple AirTags、Samsung SmartTags、Chipolo One、Tile Sticker 的 anti-stalking 失败，关注 tracking alert 延迟和 speaker sound level；Yu et al. 并行分析 Samsung SmartTags，发现 custom firmware with rotating identifiers 可绕过 Samsung tracking detection，也提到 relay attacks 但未把它作为防御机制（来源：正文，Section 7）。

Mayberry et al. 提出 Blind My，通过 blind signatures 限制 key material 正确轮换，防止 attack A3；但 Blind My 需要 Apple 协作修改协议和更新 tags，而 PrivacyShield 可作为 drop-in solution 独立运行。Eldridge et al. 提出基于 multi-dealer secret sharing 的 stalking detection algorithm，不再要求长时间连续检测；该工作关注 detection 而非 prevention，也需要 provider cooperation（来源：正文，Section 7）。

## 8. Conclusion

论文总结认为，offline finding networks 可能侵犯用户隐私并帮助攻击者跟踪受害者。作者分析了现有 anti-stalking 措施的缺口，发现触发告警所需的 PR1-PR4 很容易被 A1-A4 低成本攻击绕过，例如伪装为 iPhone 或改变 beacon frequency（来源：正文，Section 8）。

PrivacyShield 利用 BLE beacons 可 relay 的事实，在任意位置触发有效 location reports，从而用 relay network 掩盖用户位置。它满足 immediate protection、无需 network operator 合作、难以被攻击者阻止、对 custom tags 仍有效、且 passive 因而较难被检测等需求（来源：正文，Section 8）。

实验表明，PrivacyShield 能以低成本和较小部署努力有效 masking location：RQ1 证明总体可行，RQ2 表明提高 relay frequency `f` 可增强可靠性，RQ3 表明即使拾取原始 beacon 的设备数 `no` 大于 relay 端设备数 `nr`，仍可通过提高 relay 条件掩盖或扰乱真实位置（来源：Table 2；正文，Section 8）。作者还提出 operator-based improvements，如对所有 device classes 告警、协议层阻止 tracking、支持 perpetrator identification 等。

## 9. Acknowledgements

作者感谢 reviewers、shepherd 和 Carmela Troncoso 对系统设计及隐私方面的反馈。论文图中使用 OpenStreetMap map material 和 OpenMoji symbols；作者还说明使用 Google Gemini LLM 仅用于寻找同义词以减少重复表达。研究得到 ERC、SNSF、ANR France 2030 相关项目支持（来源：正文，Section 9）。

## 10. Ethical Considerations

本节扩展伦理分析。作者与 IRB 合作，审查系统和实验设计，并识别 PrivacyShield 影响的 stakeholders。

### 10.1 Experimental setup

实验方案提交 IRB 审查。作者在物理层面限制 signal strength，在软件层面过滤已知 link-layer addresses，避免把第三方设备纳入实验或让第三方 tag 显示到异常位置。即使附近设备拾取 relay beacons，作者只 relay 自己 tag 的 beacons，因此不影响第三方 tag 的 offline finding 功能。作者结论是实验没有直接伤害第三方，也没有间接破坏其设备 tracking service（来源：正文，Section 10.1）。

### 10.2 Stakeholder Analysis

主要受益者是 stalking victims：运行 PrivacyShield client 后，可隐藏实际位置，迫使攻击者转向更高成本或更明显的跟踪方式。stalking perpetrators 受到负面影响，因为他们不能再通过 offline finding networks 可靠定位受害者（来源：正文，Section 10.2）。

legitimate tracking users 可能受到暂时影响，但仅当 tag 处于 potential victim 的 BLE 范围内。PrivacyShield client users 可能有轻微 battery consumption 和 data usage 增加，但作者认为 BLE background scan 已存在，payload 很小，因此实际影响可忽略（来源：正文，Section 10.2）。

PrivacyShield server operators 可能关联两个 client 同时报告同一 beacon，从而推断两者当时接近；但 beacon 本身不编码 location，server 只知道 IP address。relay station operators 可记录收到的 beacons，但这些 beacons 不含 location 或敏感用户数据。第三方拾取 relay beacons 会上传额外 location reports，这相当于附近合法 tag 变多；offline finding network operators 也会收到更多 reports，但作者认为这属于该系统设计本来就要承受的负载模式（来源：正文，Section 10.2）。

privacy advocates 和 anti-stalking organizations 可部署、运营并宣传 PrivacyShield relay network，把它作为帮助受害者的额外工具（来源：正文，Section 10.2）。

### 10.3 Impact on Legitimate Tracking

作者承认 PrivacyShield 广泛部署可能降低合法 tag 的 tracking reliability，但认为保护 unsolicited tracking victims 的伦理责任更高。当前 service providers 未充分承担防 stalking 责任，因此用户可以用 PrivacyShield 自保。该影响是 temporary 的，只在 tag 位于 potential victim BLE 范围内发生；PrivacyShield 被定位为 offline finding providers 修改系统基本设计前的 stop-gap solution（来源：正文，Section 10.3）。

### 10.4 Legal Implications

PrivacyShield 不直接与 Apple servers 交互来注入 bogus location reports，因此作者认为不违反 Apple Terms of Service。即使适用 iCloud ToS，相关条款也未涉及 Find My BLE beacons；作者还指出 OpenHaystack 和 Send My 等既有 piggybacking work 据其所知也未违反 ToS（来源：正文，Section 10.4）。

## 11. Open Science

作者支持 open science，并发布运行 PrivacyShield 和收集实验数据所需代码，地址包括 Zenodo DOI 和 GitHub repository。artifact 包含四个主要组件：接收 tracking beacons 并转发给 relay stations 的 server application；修改后的 AirGuard Android application，用于注册附近 AirTags 并报告给 server；ESP32 firmware，用于从 server 获取并 rebroadcast beacons；以及从 Apple servers 检索 location reports 的 scripts，以避免只依赖 Apple Find My app 的视觉反馈（来源：正文，Section 11）。

## A. Appendix: Key Derivation Algorithms

### A.1 Apple

Apple 使用 provision time 生成的初始 P-224 key pair `(d0, p0)` 和 symmetric key `SK0`，通过 ANSI X.963 KDF 更新 `SKi` 并 diversify 得到 `(ui, vi)`，再计算 `di = (d0 * ui) + vi` 和 `pi = di * G`。因此当前 broadcast key 依赖上一轮 symmetric key 以及 provisioning 时生成的 key pair（来源：正文，Appendix A.1）。

### A.2 Google

Google 不像 Apple 那样基于上一轮 key material 旋转，而是基于 time counter 生成 advertised public key material。它构造 counter-derived block `T`，用 `AES-ECB-256(SK, T)` 得到 `r'`，再映射到 SECP160R1 或 SECP256R1 上生成 `R = r * G`，广播 `R` 的 x coordinate `pi`。Table 3 中的 hashed status flags 来自 battery level / unwanted tracking mode flags 与 `SHA256(r)` least significant byte 的 XOR（来源：正文，Appendix A.2）。

## B. Appendix: Advertisement Payload Format

Table 3 汇总 Apple、Google legacy advertising、Google extended advertising 以及 Apple/Google unwanted tracking standard proposal 的 BLE advertisement payload format。关键点是 Apple 为了把完整 28-byte public key 放入最大 37-byte advertisement，会把 public key 的部分内容编码到 BLE address 中；Google legacy 使用 SECP160R1 public key x coordinate，extended 使用 SECP256R1 public key x coordinate；standard proposal 则显式包含 network ID 和 near-owner / separated mode 字段（来源：Table 3）。