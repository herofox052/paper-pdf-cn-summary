## 总体概括

这篇文章的大致领域是 usable security 与 web account security，关注用户在账号疑似被盗后如何通过 Account Security Interfaces (ASIs) 识别 unauthorized access。它要解决的问题是：主流服务提供的安全通知、登录记录、设备记录和会话记录是否足够完整、清晰、可靠，能否帮助用户判断账号是否被他人访问。

研究动机来自 account compromise 的现实危害，尤其是在 interpersonal abuse 等场景中，攻击者可能已获得账号访问权限并试图隐藏痕迹。作者对 Tranco 热门服务中的 100 个可注册 web service 做了系统人工测量，发现 71 个服务共有 200 个 ASIs，而 29 个服务完全没有用户可见的访问日志或安全通知；在有 ASI 的服务中，部署类型、术语、导航路径和记录策略高度不一致（来源：正文，Abstract；Figure 4；Figure 7；Figure 11）。

作者的核心方法包括：设计 ASI discovery protocol，模拟 victim device 与 adversarial device 的 active/inactive sessions，通过 VPN/proxy、修改 HTTP User-Agent 和修改设备时钟测试 ASI 信息是否可 spoof；再基于截图进行 deductive/inductive coding，构建包含 7 类 ASI 的 typology。重要成果包括：29/100 服务没有 ASI；至少 39 个服务无法提供足够信息判断第二台设备是否访问过账号；在 61 个提供 device 或 location 描述的服务中，41 个（67.2%）可被 spoofing 攻击混淆访问来源；在 71 个有 ASI 的服务中，42 个可被 spoofing 降低至少一个 informativeness level（来源：正文，Abstract；Figure 5）。

## 1 Introduction

作者指出，服务通常建议用户检查账号活动来发现“suspicious”行为，但现实中的 ASIs 往往难以导航、难以解释，且可能被攻击者操纵。本文将 Daffalla et al. 对 4 个服务的研究扩展到 100 个热门服务，发现 200 个 ASIs 分布在 71 个服务中，另有 29 个服务没有任何用户可见的访问日志或通知（来源：正文，Section 1）。

文章的主要贡献包括：第一，系统测量 100 个支持账号的热门服务；第二，提出 7 类 ASI typology，其中包括 prior work 未明确识别的新 log/notification 类型；第三，分析 ASI 部署模式、导航复杂性、日志不完整性和 spoofability；第四，提出 6 条改进原则并披露问题，释放数据供后续研究使用（来源：正文，Section 1）。

## 2 Threat Model and Related Work

### Threat model

本文威胁模型假设 adversary 已经获得 unauthorized account access，目标是在不触发用户注意的情况下继续访问账号，或让访问看起来像来自用户自己的设备。攻击者能力包括修改软件设置、安装常见应用、调整浏览器配置，例如通过 VPN、User-Agent 修改和设备时钟修改来影响 ASIs 显示的信息（来源：正文，Section 2）。

### Sending authentication challenges

作者回顾 MFA 与 Risk-Based Authentication (RBA)。MFA 通常在每次新登录时发送 one-time code；RBA 则根据 device fingerprint 等风险信号决定是否发送 challenge。已有研究发现 MFA/RBA 的采用和可用性有限，因此即使存在更强登录机制，用户仍需要有效的 post-compromise detection 工具（来源：正文，Section 2）。

### Post-compromise detection and remediation

已有自动化 compromised account detection 多面向服务提供方，例如通过社交行为或推文分类识别被盗账号；另一些工作研究 account remediation advice。本文的区别是直接评估服务提供给用户的 logs 与 notifications 是否能帮助用户手动判断 illicit access（来源：正文，Section 2）。

### Security notifications

作者总结了 security notification 的用户研究：例如 prior work 发现 suspicious login notification 后约 80% 受访者没有采取预防措施，原因包括通知难以理解和 warning fatigue。本文进一步研究 notification 与 on-service logs 是否一致、完整，以及这些接口是否提供清晰解释（来源：正文，Section 2）。

### Identifying illicit accesses on accounts

最接近的 prior work 是 Daffalla et al. 对 Google、Facebook、Apple、WhatsApp 的 ASIs 研究，发现 ASIs 重要但不直观且不可信。本文扩大到 100 个服务，并将 ASI 定义扩展为任何能帮助用户推断 illicit access 的 account activity log 或 notification（来源：正文，Section 2）。

## 3 Methods

### Service selection

作者从 2024 年 5 月 7 日生成的 Tranco list (ID: 7XN5X) 中选择 100 个热门服务，要求支持明显的账号创建流程、非错误页面、非重复重定向、英文网站，且无需客服或敏感个人信息。样本中 94 个 consumer-facing、6 个 enterprise-facing；类别包括 15 个 social media、12 个 productivity、12 个 multi-functionality，以及 communication/messaging、e-commerce 等长尾类别（来源：正文，Section 3）。

### ASI discovery protocol

研究者手动创建账号、登录服务，并在最多 30 分钟内通过可见 UI 元素寻找任何可能帮助推断 illicit access 的日志或 UI。每个单独标注的 log 被计为一个 ASI；同一页面中不同标题或视觉容器下的日志被分开统计。研究者也收集账号注册或登录期间发送到 email/phone 的访问相关通知，但不包含只含 challenge request 且无访问相关信息的 2FA 邮件（来源：正文，Section 3；Figure 1）。

### Populating ASIs

作者用 manual stepthroughs 填充 ASIs，模拟 victim 与 adversary 的 active/inactive sessions。流程包括：在 adversarial device 上启用 VPN/SOCKS proxy、修改 HTTP User-Agent、将设备时钟设置为测试时间前 3 小时；随后分别创建 adversary inactive session、adversary active session、victim inactive session，最后从 victim active session 访问所有 ASIs 并截图。每个 stepthrough 总共涉及 5 个 sessions，其中 victim device 3 个、adversarial device 2 个（来源：Figure 1；正文，Section 3）。

测试在 Google Chrome 125 的空 profile 中进行，时间为 2024 年 5 月 21 日至 2025 年 7 月 21 日，每次 stepthrough 不超过 20 分钟。研究使用 MacBook Pro、MacBook Air 和 Dell XPS 等设备，系统包括 OS X 14.5 Sonoma、OS X 12.7 Monterey 和 Windows 10（来源：正文，Section 3）。

### Building an ASI typology

作者基于 stepthrough 截图构建 ASI typology。两名研究者对 ASI 标签、information attributes 和 actionable UI 进行多轮 deductive/inductive coding，最终得到 16 个 information attribute codes 与 19 个 functionality codes，最后一轮 Krippendorff’s alpha 为 0.87，属于 “Very Good”（来源：正文，Section 3；Figure 10）。

通过两个月的团队讨论，作者将 ASIs 聚类为 7 类：2 类 notifications 与 5 类 logs，扩展了 Daffalla et al. 的 4 类 ASI。作者还按 Tranco 排名顺序检查是否出现新的 ASI 类型或属性，发现前 12 个最高排名服务已覆盖所有 7 类 ASI 和信息属性，后续 59 个服务没有带来新类型或属性（来源：正文，Section 3；Figure 2）。

### Limitations

作者承认样本只覆盖热门 web services，不代表所有服务、低排名但高敏感场景服务，或 mobile app ecosystem。手动发现过程也可能漏掉难找的 ASI，例如 Gmail 页面底部 “Details” 链接可打开一个难以发现的 session/security log，但加入该 ASI 不会产生新的设计元素或 ASI 类型（来源：正文，Section 3；Figure 8）。

## 4 ASIs (Not) Found in Practice

### ASI-less services are widespread

100 个服务中有 29 个没有任何通知或安全相关日志，例如 booking.com、avast.com、flickr.com；这些服务无法让用户监控 illicit access。即便某些服务看似不安全敏感，如新闻站点，账号中仍可能包含私人信息（来源：正文，Section 4；Figure 7）。

### Types of ASIs

在剩余 71 个服务中，作者发现 200 个 unique ASIs。Typology 包含 2 类 notifications：security notifications、verification notifications；以及 5 类 on-service logs：security logs、activity logs、device logs、audit logs、session logs。Figure 3 给出了按 ASI 是否为 log/notification、是否包含 authentication challenge、是否按 device/session 组织、是否记录 security/non-security activity 来分类的 decision tree（来源：Figure 2；Figure 3）。

### Security notifications

Security notifications 用于提醒用户账号上的重要安全变化，包括登录尝试、浏览器/OS、位置、日期和时间等。作者发现 30 个不同 security notification designs，分布在 30 个服务中；大多数通过 email 发送，3 个服务通过 on-service pop-up，1 个服务通过 SMS。部分服务术语误导，例如 shopify.com 把新 sign-ins 描述为 “new device” 登录（来源：正文，Section 4；Figure 2）。

### Verification notifications

Verification notifications 是带 authentication challenge 的通知，同时包含可用于推断访问来源的 login/device/access 信息。作者发现 8 种 verification notification designs，分布在 9 个服务中，其中两个 Amazon-affiliated 服务使用统一设计。twitch.tv 和 salesforce.com 每次登录都发送 verification notification，而另外 7 个服务只捕获了 stepthrough 中两个 adversarial sessions 的其中一个（来源：正文，Section 4；Figure 2）。

### Security logs

Security logs 是账号上 security activity 的描述性列表，例如登录、credential changes、2FA 配置变化等。作者发现 34 个 security logs，分布在 31 个服务中；这些 log 的信息粒度差异很大，从 ubuntu.com 显示 User-Agent、IP、日期时间，到 mozilla.org 只显示简单描述（来源：正文，Section 4；Figure 2；Figure 11）。

### Activity logs

Activity logs 显示 non-security account activity，例如 search history、purchase history，并可能间接帮助判断是否有他人访问账号。它是最常见的 ASI 类型，共 58 个，分布在 28 个服务中。涉及购买的服务通常有 order history、warranty list 或 purchase history；其他服务则常见 search/browsing history（来源：正文，Section 4；Figure 2；Figure 11）。

### Device logs

Device logs 列出访问过账号的 devices，不显示其他 security/non-security activity。作者发现 29 个 device logs，覆盖 35 个服务；部分 unified device logs 被多个服务共享。Device logs 通常显示 date、time、location、operating system，有些还显示 active session 或提供移除设备、定位设备等操作（来源：正文，Section 4；Figure 2；Figure 11）。

### Audit logs

Audit logs 是面向多用户或高级用户的 chronological records，记录 security 与 non-security actions，但不按设备访问历史组织。作者发现 10 个 audit logs，分布在 9 个服务中；hubspot.com 部署了 2 个。Audit logs 常包含技术性强的 record number、activity ID、authentication token 等，并普遍提供 search/filter 或 data export 功能（来源：正文，Section 4；Figure 2；Figure 11）。

### Session logs

Session logs 记录账号上启动过的 sessions，作者发现 31 个 session logs，分布在 26 个服务中。它们分为 active、mixed、unlabeled 三类，通常只显示 28-60 天窗口内的 sessions。一些服务混淆 session 与 device，例如 twitter.com 把 sessions 描述为 devices；google.com 则更清楚地说明同一 device 可能有多个 activity sessions（来源：正文，Section 4；Figure 2；Figure 11）。

## 5 Patterns of ASI Deployments

作者发现 71 个有 ASI 的服务在 ASI 数量与类型上差异很大：facebook.com 有 9 个 distinct ASIs，而 13 个服务只有 1 个 ASI；这 13 个单 ASI 服务中，4 个只有 device log，3 个只有 session log，3 个只有 email notification，2 个只有 activity log，1 个只有 security log（来源：Figure 4）。

共有 37 个服务发送某种 notification，其中 4 个只提供 off-service email notifications，没有配套 on-service logs；34/71 个有 ASI 的服务完全不提供 notifications，用户必须主动寻找日志；33 个服务同时提供至少一个 on-service log 和一个 off-service notification（来源：正文，Section 5）。

### Multi-service account management

Microsoft、Google、Apple 等公司使用 unified ASIs 汇总多个 affiliated services 的信息。Microsoft 的 8 个服务（azure.com、outlook.com、office.com、microsoft.com、windows.com、sharepoint.com、bing.com、msn.com）通过 account.microsoft.com/account.live.com 管理访问记录。但 unified logs 通常不说明访问来自哪个 affiliated service，例如 outlook.com 与 office.com 登录在 “Recent Activity” 中看起来没有区别（来源：正文，Section 5）。

Meta、Amazon/Prime Video、Weebly/Square 等也存在 hybrid 或 partially integrated ASIs。作者指出这些设计可能导致记录不一致，例如 facebook.com 的 “Logins and Logouts” security log 在实验中为空，而 “Meta accounts center” 的 “Account login activity” session log 正确显示了全部 5 个 sessions（来源：正文，Section 5）。

### How users get to ASIs

从服务 landing page 到 on-service logs 平均需要 3.34 次点击，标准差 1.4；最多需要 6 次点击，出现在 instagram.com、facebook.com 和 google.com。导航路径命名不一致，例如 twitter.com 的安全相关信息在 “Apps and Sessions” 而不是 “Security” 下；instagram.com 的路径尤其复杂，最后还需要点击较隐蔽的 “Review Devices” 文本链接（来源：正文，Section 5）。

## 6 ASI Utility and Spoofability

### Log population policies

许多服务没有说明 ASI 如何被填充。部分 ASIs 只显示 active sessions，因此 adversary 可以通过登出避免留下记录，即 prior work 称为 access hiding。作者认为这会削弱用户通过 ASI 发现 illicit access 的能力（来源：正文，Section 6）。

### Account access reporting

实验生成了 5 次 sessions，但很多 ASIs 未按预期填充。37 个部署 notifications 的服务中，30 个没有在每次账号访问时发送通知。Microsoft “Recent Activity” 只记录访问 account management portal，而不记录 8 个 affiliated services 的登录；unity.com mixed session log 只显示 1 条而非 5 条；slack.com security log 则过度报告为 20 次登录而非 5 次（来源：正文，Section 6）。

### ASI informativeness

作者构建了 6 级 informativeness scale：Level 1 无 access attributes；Level 2 日期/时间；Level 3 位置；Level 4 OS/browser type；Level 5 OS version、browser version、device model 或完整 User-Agent；Level 6 static device identifiers。Level 越高，越有助于区分不同设备访问（来源：正文，Section 6；Figure 5）。

在 benign 条件下，71 个有 ASI 的服务分布为：Level 1 有 6 个，Level 2 有 4 个，Level 3 有 4 个，Level 4 有 17 个，Level 5 有 38 个，Level 6 有 2 个。也就是说，14 个服务（19.7%）最多只提供无属性、时间或位置级别信息，难以帮助用户判断同一地理区域中的第二台设备访问；只有 apple.com 与 icloud.com 达到 Level 6，因为它们能显示 static identifiers（来源：Figure 5；正文，Section 6）。

### Spoofing

作者测试了 temporal attributes、location attributes、OS/browser/device model 是否可 spoof。时间属性总体较稳健，但 reddit.com session log 与 vk.com security notification 可被时间 spoof；location 信息在 70 个服务上可被 spoof，唯一例外是 intuit.com device log；device information 在 38 个服务上可被 spoof，其中 26 个显示 version numbers 或 full User-Agent strings，12 个不显示这些细粒度信息（来源：正文，Section 6）。

Spoofing 后，服务 informativeness 明显下降：Level 1 仍为 6 个，Level 2 增至 45 个，Level 3 为 1 个，Level 4 为 3 个，Level 5 为 14 个，Level 6 为 2 个。换言之，spoofing 使 45 个服务只能提供可靠的时间信息，比 benign 条件下 Level 2 的 4 个多 10.25 倍；42/71 个服务可被 spoofing 降低至少一个 level（来源：Figure 5；正文，Section 6）。

只有 5 个服务的 ASIs 明确提醒用户 geolocation 信息不可靠：twitter.com、disney.com、espn.com 的 security notifications，以及 reddit.com、linkedin.com 的 session logs。其他服务没有告诉用户 ASI 信息属性是否可信（来源：正文，Section 6）。

### Mitigating account compromise

当用户识别 illicit access 后，不同服务提供的 remediation guidance 差异很大：一些几乎不提供指导；一些建议改密码或提供快捷链接；一些链接到 help guide 或 suspicious activity report；device/session logs 常提供 logout suspicious devices/sessions 的功能。作者认为 ASI 不应只显示记录，还应引导用户判断和处理 compromise（来源：正文，Section 6；Figure 9）。

## 7 Discussion

作者认为 ASI 现状体现出服务对 account security 的理解和优先级不一致，因此需要 best practices 与 standardization。本文的 typology 可帮助设计团队选择合适 ASI 类型，例如 e-commerce 可部署 purchase activity logs，enterprise 服务可部署 audit logs。作者进一步提出 6 条原则（来源：正文，Section 7）。

### P1: Complete logging

Session/device/security logs 应显示 active、inactive 和 logged-out sessions/devices。很多服务日志为空、少报或依赖 risk-based 策略，可能造成 access hiding。作者建议 on-service ASIs 应完整记录 access information，同时通过隐藏旧条目、60 天后自动删除或灰显空日志减少 information overload（来源：正文，Section 7）。

### P2: High utility

ASI 应显示有助于识别 illicit access 的 device information。约 20% 的有 ASI 服务只报告时间和/或位置，难以区分同一区域或相近时间的访问；多数 ASIs 还容易被 spoof。作者建议在可用时显示 static identifiers；如果无法唯一识别设备，就不应声称是 device log，而应以 best-effort 显示 OS/browser 信息并注明 spoofing 风险（来源：正文，Section 7）。

### P3: Clear terminology

ASIs 应使用清晰且一致的术语，避免混淆 session、device、browser 等概念。作者认为本文 typology 可作为术语表起点，但仍需用户研究验证普通用户如何理解这些术语（来源：正文，Section 7）。

### P4: Visibility into ASI behavior

ASI 应解释为什么某条记录会出现或不出现，unified ASI 还应说明记录来自哪个 affiliated service。作者建议日志说明每个 entry 的含义、报告哪些 activity；notifications 说明触发原因；若依赖 risk-based methods，应说明活动为何被标记（来源：正文，Section 7）。

### P5: Effective guidance

ASI 应帮助用户识别 illicit access 并采取动作。较好的设计如 adobe.com session log 明确告知用户看到陌生 device/location 时应点击 End Session；较差的设计只笼统要求用户 review account activity。作者建议使用 alert icon 等 UI markers 标记可疑条目，并提供进入 account remediation wizard 的直接链接（来源：正文，Section 7）。

### P6: Easy access

服务应同时提供 on-service 与 off-service ASIs，且路径容易找到。作者建议未来可建立标准化 ASI 导航路径，类似 security.txt，例如通过 `/.well-known/asis/` 暴露日志入口。作者还建议每个服务至少部署一个 off-service security notification 和一个 on-service session log，并满足前述原则（来源：正文，Section 7）。

## 8 Conclusion

本文测量了 100 个热门服务的 ASIs，发现 71 个服务共有 200 个 ASIs，另有 29 个服务不提供任何账号访问相关信息。作者指出，许多服务存在设计缺陷、缺乏 ASI 行为说明、无法提供足够 device information，且在 spoofing 条件下信息可靠性显著下降。文章贡献了扩展 ASI typology、披露了相关问题，并提出标准化 ASIs 的原则与改进方向（来源：正文，Section 8）。

## Ethical Considerations

研究不涉及真实账号所有者或真实用户数据，因此不属于 human subjects research，也不需要 IRB review。作者使用新建 research test accounts，避免输入个人信息，并排除需要政府身份、支付信息或健康记录等敏感信息的服务。实验动作限于标准用户行为，并在发表前向相关服务披露发现的问题（来源：正文，Ethical Considerations）。

## Open Science

作者释放了研究 artifacts，包括 stepthrough 截图录制用 Chrome extension、所有 ASI 状态截图，以及 ASI-Measurement-Dataset.csv，地址为 Zenodo DOI `10.5281/zenodo.18223588`（来源：正文，Open Science）。

## Appendix A.1 Disclosures to Services

作者将发现分为 4 类：missing functionality、bugs、vulnerabilities 和 design flaws，并为有 ASI 的服务撰写 58 份 disclosure briefings，共报告 232 个 issues，平均每份约 4 个；missing functionality 和 vulnerabilities 最常见，分别出现在 55 与 48 份 briefings 中（来源：正文，Appendix A.1）。

披露渠道包括组织自有平台、专用 security email、HackerOne、BugCrowd、YesWeHack、security.txt 联系方式等；作者共收到 38 个提交确认，其中 25 个有进一步响应。多数响应将问题判为 “Not applicable” 或 “Out of scope”，显示现有 vulnerability disclosure 机制与 holistic account security 问题不匹配（来源：正文，Appendix A.1）。