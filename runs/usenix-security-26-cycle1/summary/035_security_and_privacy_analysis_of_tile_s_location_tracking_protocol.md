## 总体概括

这篇文章的大致领域是 Bluetooth Low Energy (BLE) crowd-sourced location tracking / Offline-Finding (OF) networks 的安全与隐私分析，研究对象是 Tile 的位置追踪协议。

它要解决的问题是：Tile 没有公开正式协议或 threat model，却声称其网络匿名、位置仅 owner 可见、Scan and Secure 可检测恶意 Tile、Anti-Theft mode 可防盗并通过 accountability 惩罚滥用者。作者通过逆向 Android app 和实验验证这些声明是否成立。

研究动机是：Tile 已大规模部署，截至 2021 年 9 月售出超过 40 million devices、有超过 425,000 paying users，并与 Dell、Bose、Fitbit 等 19 家厂商合作；Life360 以 $205 million 收购 Tile，并带来 33 million smartphones 的网络扩展；同时 BLE tracker 已被用于 stalking、theft、assault 等现实犯罪场景（来源：正文，Section 1）。

作者的核心方法是：逆向 Tile Android app，重建 owner/finder registration、tag activation、location reporting、privateId generation、Scan and Secure、Anti-Theft mode、transfer/sharing 等协议流程，并用 Tile Mate 2022 进行动态 BLE 与 HTTPS traffic 实验验证。

重要成果包括：Tile server 可持续收集未端到端加密的位置报告；Tile Mate 2022 广播 static MAC address；privateIds 每 15 分钟轮换但 8640 个值每 90 天复用；Scan and Secure 约 10 分钟、6 次扫描且需用户手动触发，不能可靠防 stalking；Anti-Theft mode 只是在 server/UI 层过滤结果，可被 modified app 绕过；Tile 的 accountability 机制可被 replay / framing attacks 滥用（来源：Table 1，Section 6）。

## 1. Introduction

作者首先介绍 Tile 的部署规模和安全语境。Tile 是 Apple AirTag 之后的重要 crowd-sourced location-tracking service，设备通过 BLE advertisements 被附近 finder device 发现，再由 finder 上传位置报告到服务端。论文指出，Tile 的隐私政策声称网络传输是 anonymous，且只有用户自己能看到 Tile location 和 device location；但 Life360 的通用隐私政策又承认更广泛的位置数据收集，这构成明显张力（来源：正文，Section 1）。

Tile 的特殊性在于 Anti-Theft mode 和 accountability 机制。Anti-Theft mode 会让 Tile tracker 不再被 Scan and Secure 检测，以防小偷扫描并丢弃 tracker；为阻止该模式被用于 stalking，Tile 要求用户提交 government-issued ID 和 selfie，并同意如果因非法追踪被定罪可能面临 $1 million fine（来源：正文，Section 1）。

论文贡献包括：逆向 Tile 的 registration、location reporting、Bluetooth advertisement generation 和 anti-stalking feature；验证不同 adversary 可破坏 unlinkability、location privacy、framing resistance；分析 Anti-Theft mode 与 accountability 机制；并与 Apple Find My、Google Find My Device、Samsung 等 OF networks 比较（来源：Table 1，正文，Section 1）。

## 2. Background

### 2.1 Offline finding systems

本节说明通用 OF protocol。tracker tag 是低功耗 BLE 设备，没有 GPS 或互联网；owner device 和 finder device 通常是有 GPS 与网络能力的手机。lost tag 发出包含 identifier 的 BLE advertisements，finder device 扫描后把自己的 location 和 tag identifier 上传到 service provider，owner 再查询自己的 tag 位置（来源：Figure 1）。

BLE 有两种核心通信方式：advertisements 用于无连接发现，GATT connections 用于双向通信。OF 系统依赖 BLE advertisements 发现 lost tags，并通过 server 维护 location reports。

### 2.2 Security properties and threat models

作者整理 OF network 中常见安全性质。Tag indistinguishability 要求 passive / active RF adversary 无法把不同时间的 BLE identifiers 链接到同一个 tag，否则攻击者可用 RF receiver network 跟踪用户。Tag detectability 要求 victim 能检测被恶意 owner 放置的 rogue tag。Location indistinguishability 要求 platform server 不能从 finder reports 学到 owner/tag/finder 的位置。作者还提出 framing resistance：accountability 机制不能让攻击者伪造证据陷害无辜 owner（来源：正文，Section 2.2）。

### 2.3 Tile’s claims of security

Tile 的公开声明包括：网络传输 anonymous；Scan and Secure 返回的 Reference ID 是 unique and encrypted identifier，并会变化以保护 owner privacy；只有 owner 能看到 Tile location；Scan and Secure 可检测 nearby Tiles；Anti-Theft mode 下 Tile 不会被 Scan and Secure 和部分第三方工具发现；Tile 可在执法请求或自身裁量下提供信息以识别滥用者（来源：正文，Section 2.3）。

作者强调，Tile 没有给出正式协议或 threat model，因此这些声明无法直接审计，只能通过逆向和实验检验。

## 3. Related work

本节将本文定位为首个对 Tile OF protocol、threat model、surveillance potential、accountability、anti-stalking 和 Anti-Theft features 的系统分析。此前研究只零散分析过 Tile app 泄漏 Wi-Fi name / Wi-Fi MAC address、手机端取证数据、或 Scan and Secure 的不足。

作者还回顾了 Apple Find My、Samsung、Google Find My Device 等 OF networks 的逆向和安全分析，以及 proposed cryptographic solutions，包括 Apple FindMy 改进方案、abuse-resistant location tracking formalization、DULT draft specification 和 XDHIES 等。

## 4. Methodology

作者逆向 Tile Android app 版本 2.125.0，测试设备为 jailbroken Google Pixel 3XL，tracker 为 Tile Mate 2022；测试固件包括 pre-activation firmware 48.04.16.0 和 post-activation firmware 48.04.28.0（来源：正文，Section 4）。

方法包括三类：Static analysis 使用 JADX 反编译 APK；Android Bluetooth log analysis 开启 Bluetooth HCI snoop log 观察手机与 tag 的 BLE 通信；Network analysis 使用 BurpSuite 对测试设备与 Tile server 的 HTTPS traffic 做 man-in-the-middle 解密和检查（来源：正文，Section 4）。

## 5. Tile’s offline finding protocol

本节重建 Tile OF protocol，覆盖 owner/finder registration、tag activation、tag-owner interactions、tag-finder-server interactions、owner-server interactions、Scan and Secure、Anti-Theft mode、Transfers and Unlimited Sharing、Community Information、Account deletion。

### 5.1 Owner/Finder registration

owner 下载 Tile Android app，用 email 和 password 注册。Android device 生成 static 16-byte `client_uuid`，server 返回 16-byte `user_uuid`。注册时会发送 6-digit email verification code，但作者发现用户不必证明邮箱所有权，该步骤可跳过。之后设备请求生成 `tile_uuid`，server 返回带 `p!` 前缀的新 16-byte 值用于 phone device identification（来源：正文，Section 5.1）。

### 5.2 Tag activation

tag activation 中，未激活 Tile 先广播 pre-activation UUID `FEEC`。owner app 扫描后通过 Tile Device Information (TDI) service 读取 `tileId`、model、firmware、hardware_version；这些 characteristic UUID 在 Table 4 给出（来源：Figure 2，Table 4）。

认证阶段，owner 发送 14-byte `randA`，tag 生成 10-byte `randT`，并用出厂写入的 16-byte `interimAuthKey` 通过 HMAC-SHA256 生成 4-byte `sresT`。owner 将 TDI 与 `randA/randT/sresT` 发给 server，server 验证后派生并返回 16-byte `authKey`。重要问题是 server、owner、tag 都知道 `authKey`，而 `authKey` 后续用于生成 tag 广播的 pseudonymous identifiers（来源：Figure 2，Figure 3，正文，Section 5.2）。

Tile 为每个 tag 生成 8640 个 `privateIds`，每个是 HMAC-SHA256 输出截断的 64-bit 值。tag 每 15 分钟轮换一次 `privateId`，8640 个值约 90 天后循环复用（来源：正文，Section 5.2）。

### 5.3 Tag-Owner interactions

激活后，tag-owner 通信通过 connected channel 进行。tag 使用基于 `authKey` 的 challenge-response 证明自己知道共享密钥。owner 还会周期性向 server 上传 connected tag 的 location reports，报告包含 altitude、latitude、longitude、timestamp，以及每个 connected tag 的 authentication data。作者指出，即使 tag 与 owner 连接，Tile 仍上传该 tag 的位置，这不是 OF protocol 功能所必需，并带来隐私风险（来源：Appendix A，正文，Section 5.3）。

### 5.4 Tag-Finder-Server interactions

Tile tag 无论是否 lost，都会每 15 分钟轮换并广播 `privateId`，即 Tile 不区分 lost 和 connected modes，始终可被 finder 发现。finder app 后台扫描 `FEED` service UUID，提取 advertisement 中的 `privateId` 和 MAC address，并将非自己 tag 的记录存入本地数据库（来源：Figure 4，正文，Section 5.4）。

finder 随后批量上传自己的 current location、clientID、privateIds 和 advertising tag 的 static MAC address 到 Tile server。Appendix A 显示 finder report 中 `payload_service_data` 是 privateId，`mac_address` 是 tag 的 static MAC address（来源：Figure 4，Appendix A）。

### 5.5 Owner-Server interactions

owner 查询 `tiles/location/history/{tileId}` 来获取某个 Tile 的 location history。server 检查请求中的 `user_uuid` 是否拥有该 `tileId`，若通过则返回 finder reports 中的位置数据；否则拒绝（来源：正文，Section 5.5）。

### 5.6 Scan and Secure

Scan and Secure 是 Tile 的 anti-stalking feature，但不是 OS-level，也不默认启用。用户必须安装 Tile app，进入 settings 手动点击 “Scan and Secure”；扫描约 10 分钟，要求用户移动并保持在扫描界面。app 执行 6 次连续 Bluetooth scans，提取每次扫描中的 `privateId`。对 unknown trackers，app 将每次扫描看到的 privateIds 发给 server；server 返回不属于 Anti-Theft mode 的 privateIds，app 再显示 “Known Tiles” 和 “Unknown Tiles”，并显示每个 privateId 在 6 次扫描中出现的次数（来源：正文，Section 5.6，Appendix A）。

### 5.7 Anti-Theft mode

Anti-Theft mode 让用户的 Tile 不出现在 Scan and Secure 结果中。启用时用户需通过 Berbix 和 Persona 提供 government-issued ID 与 live photos 完成身份验证，并同意 Tile 条款。server 将用户 Anti-Theft status 标为 enabled；之后 Scan and Secure 请求中与这些 Tiles 关联的 privateIds 会被 server 过滤掉（来源：正文，Section 5.7）。

### 5.8 Transfers and Unlimited Sharing

Transfer 会把 tag 转给另一个用户，server 将原 owner 的 `authKey` 转发给新 recipient，而不会更新 `authKey`。Unlimited Sharing 也会把 `authKey` 发给 shared owner；即使之后撤销 sharing，`authKey` 仍不变。因此曾经获得 `authKey` 的用户仍可生成该 tag 的全部 privateIds 并追踪它（来源：正文，Section 5.8，Appendix A）。

### 5.9 Community information

Community Information 显示用户周围 5-mile radius 内 Tile users 数量。客户端向 `/api/v1/community/stats` 发送当前位置 latitude 和 longitude，server 返回 `tilers_around` 等字段。作者指出该功能不是 OF protocol 必需功能，并可能通过 aggregate location statistics 泄漏隐私（来源：Figure 5，Appendix A）。

### 5.10 Account deletion

删除账号时，用户需输入密码、确认 Tiles 将不可用且不能重新激活、输入 `DELETE`，随后 app 向 `/api/v1/users/user_uuid` 发送 HTTPS DELETE。server 返回 HTTP 202 Accepted。Tile 同时声明可根据隐私政策保留 certain data（来源：正文，Section 5.10）。

## 6. Privacy and security analysis

本节是论文核心，作者将漏洞分为五类：破坏 location indistinguishability、tag indistinguishability、tag detectability、framing resistance，以及绕过 Anti-Theft mode。

### 6.1 Violating location indistinguishability

第一，Tile server 持续收集未端到端加密的位置数据。owner/finder 上传的 location reports 包含 plaintext location；finder reports 还包含对应 tag 的 static MAC address。作者通过 BurpSuite 拦截 Tile Android client 与 server 的 HTTPS traffic，确认 location reports 在 TLS 内部以 plaintext JSON 形式传输，而不是像 Apple / Google 那样对 owner 使用 public key 做 end-to-end encryption（来源：Appendix A，正文，Section 6.1）。

第二，Community Information 可能泄漏用户位置隐私。攻击者可对不同 latitude/longitude 查询 5-mile radius 内 Tile users 的数量，并结合 aggregation-based location privacy attack 进行 deanonymization。作者出于伦理和法律考虑没有向 Tile server 发送异常流量，因此没有验证该攻击是否可实际利用（来源：Figure 5，正文，Section 6.1）。

### 6.2 Violating tag indistinguishability

作者发现四类破坏 unlinkability 的问题。

第一，Tile Mate 2022 广播 static MAC addresses。作者多天、多轮记录 BLE advertisements，始终观察到同一个 static MAC address。因此即使 privateId 轮换，passive RF adversary 只要记录 MAC address 就能长期追踪设备（来源：正文，Section 6.2）。

第二，privateIds 即使在 MAC randomization 下也不能长期提供 tag indistinguishability。每个 tag 只有 8640 个 privateIds，每 15 分钟轮换一次，90 天后复用。作者登录测试账号取出某 Tile Mate 2022 的 `authKey`，生成全部 8640 个 privateIds，并连续 90 天扫描 BLE advertisements，确认 privateIds 90 天后重复（来源：正文，Section 6.2）。

第三，Scan and Secure 不保护被检测 Tile owner 的隐私。Tile 声称 Reference ID 是 encrypted identifier，但作者指出 Scan and Secure 显示的是 pseudorandom privateIds，不是 encrypted ID；并且实际 scan 已记录 MAC address，因此 scanner 可 fingerprint 被偶然扫到的旁观者 Tile（来源：正文，Section 6.2）。

第四，Transfer / Unlimited Sharing 会泄漏 `authKey`。由于 transfer/share/revoke 后 `authKey` 不更新，曾经拿到 key 的人可继续生成 privateIds 并用 RF receivers 追踪原 owner；作者特别指出这在 Intimate Partner Violence (IPV) 场景中风险很高（来源：正文，Section 6.2）。

### 6.3 Violating tag detectability

Tile 的 tag detectability 很弱。没有 Tile app 的用户无法检测 Tile；有 app 的用户也必须手动进入 settings 触发 Scan and Secure。扫描不是 background process，约 10 分钟，离开界面就不会继续。相比之下，Apple / Google 等系统提供 OS-level continuous automatic background scanning（来源：正文，Section 6.3，Table 3）。

Anti-Theft mode 还会主动破坏 detectability：处于 Anti-Theft mode 的 Tile 不会显示在 Scan and Secure 结果中。这是 Tile 为 anti-theft use case 作出的设计取舍，但论文认为实现方式进一步削弱了本已不足的 anti-stalking protection（来源：正文，Section 6.3）。

### 6.4 Violating framing resistance

作者说明 Tile 的 accountability 机制可被 framing attack 滥用。

第一，Scan and Secure 结果可伪造。攻击者若通过 sharing/transfer 等方式获得某 tag 的 `authKey`，即可 derive privateIds 并在任意地点 replay/broadcast 这些值，使 Scan and Secure 产生 false positive，仿佛某 Tile 出现在该地点（来源：正文，Section 6.4）。

第二，诚实用户可被陷害。active RF adversary 可先监听并收集 honest Tile 广播的 privateIds，再在其他地点 replay；Tile server 本身也持有所有 Tile 的 `authKey`，理论上可生成任意用户的 privateIds 并构造证据。由于 Scan and Secure 无法证明 privateId 来自真实物理 Tile，accountability 证据缺乏 framing resistance（来源：正文，Section 6.4）。

### 6.5 Circumventing the Anti-Theft mode

Anti-Theft mode 的不可检测性只是 UI/server filtering。Scan and Secure 客户端实际上会记录所有 observed privateIds，包括 Anti-Theft mode tags；server 只是把这些 privateIds 从返回结果中过滤掉。因此 modified app 可直接显示本地扫描到的全部 privateIds，绕过 Anti-Theft mode（来源：正文，Section 6.5）。

作者用两个测试账号 A 和 B 验证：A 启用 Anti-Theft mode；B 在附近运行 Scan and Secure；分析 B 的 network traffic 后确认，发给 Tile server 的 HTTPS POST request 仍包含 A 的 anti-theft-mode-enabled tag 发出的 privateIds（来源：正文，Section 6.5）。

## 7. Mitigation

作者将缓解措施分为可通过 software/firmware update 部署和需要 architecture changes 的两类。

可更新部署的措施包括：采用 Samsung 类似方案，对 location reports 进行 end-to-end encryption，使 finder 用 owner public key 加密位置，只有 owner 的 secret key 能解密；将 static MAC addresses 改为 randomized MAC addresses；用递增 counter 实时派生 privateIds，避免长期复用；在 transfer/sharing 时更新 `authKey`（来源：正文，Section 7）。

需要架构改变的措施包括：将 Scan and Secure 改成 app 打开并授权后的 opportunistic background scanning，但作者指出只靠 Tile app 仍不如 Apple / Google 的 OS-native scanning。对于 framing resistance，理论上 Tile 可检查 privateId 是否可由某个 valid authKey 在对应 timestamp 生成，但实践上计算效率差（来源：正文，Section 7）。

## 8. Discussion

作者将 Tile 与 Apple、Google、Samsung、IETF DULT 比较。隐私方面，Apple、Google、DULT 都提供 tag indistinguishability、location indistinguishability 和 randomized MAC addresses；Samsung 的 location indistinguishability 已在现代手机中修复或可选支持，但 tag indistinguishability 仍标为失败；Tile 三项均失败，且 Tile Mate 2022 使用 static MAC address（来源：Table 2）。

anti-stalking 与 accountability 方面，Apple、Google、Samsung、DULT 都提供 tag detectability 和 framing resistance；Tile 的 stalking alerts 不足、不会由 iOS/Android 自动触发，但它是唯一尝试 accountability 的系统。论文结论是：Tile 的 accountability 设计朴素且可被 subvert，反而引入其他系统没有的 framing vulnerabilities（来源：Table 3）。

作者还提出三点 broader lessons：OF 系统需要更高透明度，因为 Apple、Samsung、Tile 等都需要逆向才能分析；service provider 应给出清晰 security guarantees 和 threat model；OF networks 中 tag indistinguishability、tag detectability、accountability 三者存在根本张力，需要更正式的 cryptographic definitions 和 practical constructions（来源：正文，Section 8）。

### 8.1 Limitations

研究主要聚焦 Tile Mate 2022，这是分析时 Tile 最常见 tracker。作者在 Tile Mate 2024 发布后也进行了初步检查，未发现 app 或动态行为显示不同硬件 token 有不同 protocol-level behavior；他们连续 2 天记录 Tile Mate 2024 的 MAC address，也确认其广播 static MAC addresses（来源：正文，Section 8.1）。

但作者承认，Tile 还有其他型号和第三方厂商集成设备，结论未必普遍适用；他们也没有 server backend access，因此对 server-side process 作了 best-case assumptions（来源：正文，Section 8.1）。

## 9. Conclusion

论文总结称，作者逆向并分析了 Tile OF protocol，发现 Tile 的 Anti-Theft mode 有意削弱 anti-stalking safeguards，而 accountability 机制不能可靠惩罚滥用者，反而可被用于 framing honest users。Scan and Secure 不足以保护个体免受 Tile devices 追踪，Anti-Theft mode 也容易绕过。作者认为，在 OF networks 中引入同时平衡 privacy 与 accountability 的实用机制仍是开放问题（来源：正文，Section 9）。

## 10. Ethical Considerations

作者声明没有向 Tile servers 发送非自然流量，只对自己的设备和基础设施进行攻击验证。与 Tile servers 的通信均遵循正常协议使用流程（来源：正文，Section 10）。

披露方面，作者于 2024 年 11 月 13 日向 Tile CEO Chris Hulls 和 support team 披露问题，承诺 90 天披露窗口至 2025 年 2 月 11 日。Tile 确认漏洞并沟通至 2025 年 2 月 4 日；作者于 2025 年 2 月 5 日发出发布意向通知，并额外延长 60 天 embargo 至 2025 年 4 月 7 日（来源：正文，Section 10）。

作者认为，公开这些问题对用户、研究界、产业和政策制定者有益，因为用户可据此避免在 location-sensitive 场景中使用 Tile 或切换 provider，同时也能推动 OF network 设计改进（来源：正文，Section 10）。

## 11. Open Science

作者表示已提供完整 reproduction steps、代码、设备与工具规格，并通过公开 repository 支持复现（来源：正文，Section 11）。