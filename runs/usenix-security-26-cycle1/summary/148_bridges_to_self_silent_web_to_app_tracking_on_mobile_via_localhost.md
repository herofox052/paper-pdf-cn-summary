## 总体概括

这篇文章的大致领域是移动端 Web 隐私、安全隔离与跨上下文 tracking measurement。它要解决的问题是：现代浏览器和移动 OS 默认假设 web context 与 native app context 被 sandboxing、Same-Origin Policy、storage partitioning 和 app process isolation 隔离，但作者发现 Meta 和 Yandex 在 Android 上利用 localhost 通信把网页中的 tracking identifiers 与原生 App 身份连接起来。

研究动机是：localhost 在 Web 标准中被视为 “potentially trustworthy origin”，移动 App 又可以在 loopback interface 上监听端口；当同一公司同时拥有高覆盖率 web tracker script 和高装机量 native app 时，就能把 first-party web cookie、AAID、AppMetrica UUID、Facebook/Instagram 账号等身份桥接起来，绕过 cookie clearing、Incognito Mode、MAID reset、VPN，以及 Android Work/Personal Profile 隔离。

作者的核心方法是大规模 web crawl 与 Android app static/dynamic analysis 结合：对 CrUX top-100,000 网站在 USA/EU vantage points 下模拟 Android、iOS、Windows 浏览器访问；同时分析 Google Play Top Free 5,000 Android apps，并用 Frida、tcpdump、mitmproxy、netstat、instrumented Pixel devices 捕获 localhost socket 行为、加密前 payload 和 app-to-cloud 上传行为（来源：正文，Section 4）。

重要成果包括：Yandex Metrica/AppMetrica 从 2017 年 2 月起使用 HTTP localhost bridge，并从 2018 年 5 月起加入 HTTPS，直到 2025 年 6 月停止；Meta Pixel 从 2024 年 9 月起快速迭代 HTTP、WebSocket、WebRTC STUN、WebRTC TURN 方案，直到 2025 年 6 月停止（来源：Table 1）。2025 年 4 月 Android crawl 中，USA/EU 分别发现 17,368/15,819 个站点有 localhost WebRTC 通信，HTTP(S) 为 1,379/1,327 个站点；Meta 占 WebRTC cases 的约 99%，Yandex 占 HTTP(S) cases 的约 95%（来源：Table 2，正文 Section 5.3）。作者还证明所有测试的 Android 浏览器至少部分受影响，并提出 WebRTC IPv6 与 mDNS `.local` 作为额外绕过向量（来源：Table 3，正文 Section 7）。

## 1 Introduction

作者指出，web 与 mobile privacy 研究通常分别讨论浏览器 tracking 和 App tracking，并默认两者之间有强隔离。但本文展示了一个 deterministic tracking mechanism：网页中的第三方 JavaScript 通过 HTTP(S)、WebSocket 或 WebRTC 连接同一设备上 native app 在 localhost 上开的 listener，从而把 web cookie 与 native app identity 绑定（来源：Figure 1，正文 Section 1）。

核心发现是：Facebook、Instagram 以及多个 Yandex Android apps 会在本地端口监听，接收 Meta Pixel 和 Yandex Metrica scripts 从数百万网站发送的 identifiers/cookies。由于 native app 可能已有登录身份、AAID 或长期 device IDs，这一机制使网页活动可被反匿名化并持久关联到移动端身份（来源：正文，Section 1）。

论文贡献包括：定义并研究 localhost tracking；通过 web crawl 和 app analysis 测量 Meta/Yandex 的真实部署；提出 mDNS lookup 与 WebRTC global-unicast IPv6 candidate 等类似攻击向量；并通过 responsible disclosure 促成浏览器缓解和 Meta/Yandex 于 2025 年 6 月 3 日停止该行为（来源：正文，Section 1）。

## 2 Background

本节说明 web privacy controls、mobile privacy controls，以及 WebRTC/mDNS 如何成为绕过隔离的技术基础。

### 2.1 Web Privacy Controls

浏览器依靠 Same-Origin Policy、third-party cookie blocking 和 state/storage partitioning 限制 cross-site tracking，但这些机制通常没有把“网页直接与 native app 本地服务通信”纳入威胁模型。localhost 被视为 potentially trustworthy origin，导致它可绕过部分 mixed-content 限制；这种设计过去已导致 DNS rebinding、router/IoT RCE、password manager、video conference software 和 local ML model server 等风险（来源：正文，Section 2.1）。

### 2.2 Mobile Privacy Controls

Android 与 iOS 都通过 process sandboxing 隔离 App，但 Android 允许 foreground/background services、broadcast receivers 等后台能力，比 iOS 更适合长期监听本地端口。Android 的 IPC 包括 intents、content providers、broadcasts；iOS 更限制 cross-app communication，只允许 URL schemes/Universal Links 或 app groups 等模式（来源：正文，Section 2.2）。

权限模型方面，Android 13 以后访问 Android Advertising ID (AAID) 需要声明 install-time `AD_ID` permission，否则返回 zeroed ID。平台政策也限制 cross-app tracking 和 ID bridging，但既有研究显示 app review 与 policy enforcement 在隐私合规方面有限（来源：正文，Section 2.2）。

### 2.3 WebRTC and Multicast DNS (mDNS)

WebRTC 通过 ICE 收集 host candidates、server-reflexive candidates 和 relayed candidates，并使用 SDP offer/answer 建立连接。标准不鼓励 “SDP munging”，但 Meta 正是利用修改 SDP 的方式把 `_fbp` cookie 注入 WebRTC STUN 流量（来源：正文，Section 2.3，Section 5.2.1）。

mDNS 用 UDP:5353 在本地网络解析 `.local` 名称，常配合 DNS-SD 发现打印机、智能设备等服务。由于 mDNS query 会暴露设备存在性和部分 metadata，它也可能支持 household fingerprinting 或 cross-device tracking，并在本文中被作者扩展为 web-to-app covert channel（来源：正文，Section 2.3，Section 7.2）。

## 3 Threat Model

攻击者需要同时控制一个 native mobile app，以及一个网站或嵌入在第三方网站中的 script。Android/iOS 允许用户态 App 在 loopback interface 上监听或发送 socket；在 LNA 部署前，浏览器 JavaScript API 可无用户提示地访问 localhost，因此网页脚本可与同设备 App 建立 HTTP(S) 或 WebRTC 通道（来源：Figure 1，正文 Section 3）。

该桥接通道把 ephemeral web IDs 与 long-lived mobile app IDs 绑定，可破坏 OS sandboxing、Incognito Mode、cross-origin restrictions、VPN、Android Work/Personal profile separation，并可在 cookie 或 MAID reset 后重建关联（来源：正文，Section 3）。要实现全球规模 tracking，攻击者需要高覆盖 web script 与高装机量 App；广告/analytics scripts 甚至可通过 RTB 微定向特定用户（来源：正文，Section 3）。

### 3.1 Attack Feasibility

作者实现两个 PoC Android apps：HTTP request/UDP payload logger 与 mDNS lookup logger。它们绑定 localhost 并监听任意端口，用于测试 HTTP(S)、WebSocket、WebRTC 是否能在网页与 native app 间通信。结果显示所有主要浏览器都允许某种形式的 localhost web-to-app communication；Android 15 及以前 PoC 不需要用户权限，Android 16 中 mDNS listening 需要 experimental Local Network permission（来源：Table 3，正文 Section 3.1）。

在 Android Enterprise Profiles 中，作者证明攻击可跨 Work/Profile 与 Personal/Profile 生效，并且 VPN 活跃时仍可行，破坏企业隔离预期（来源：正文，Section 3.1）。

在 iOS 上，作者用 iPhone 14 Pro、iOS 18.5、Safari v18 和 Brave v1.78.1 验证网页可从 native HTTP server 的 localhost:port 加载资源。iOS 实际利用更受后台执行限制，但作者使用 PocketServer 发现 App 可通过声明音频播放相关行为在后台持续运行（来源：正文，Section 3.1）。

## 4 Methodology

作者的测量难点在于攻击需要 website-app pair 协作，完整枚举所有网站与 App 组合不可行。因此论文用大规模 web crawling 做候选发现，再用 Android static/dynamic analysis 深入验证具体 app-script pair（来源：正文，Section 4）。

### 4.1 Dataset

网站数据集为 2025 年 2 月 CrUX top-100,000 sites，并结合 historical HTTP Archive 数据追踪 web-to-app bridges 的时间演化（来源：正文，Section 4.1）。移动 App 数据集来自 Google Play EU/USA Top Free charts，作者抓取整体 Top Free 与各类别 Top Free，并按 cumulative install counts 排出 top-5k apps，再在 EU 的 instrumented Pixel devices 上自动下载运行（来源：正文，Section 4.1）。

### 4.2 Web Analysis

Web crawl 基于 DuckDuckGo Tracker Radar Collector (TRC)，捕获 HTTP requests、cookies、JavaScript API 访问，并模拟 Android Pixel 7/Android 13、iPhone/iOS 18 和 Windows 10 浏览器。爬虫部署在 USA New York 与 EU Frankfurt（来源：正文，Section 4.2）。

作者扩展 TRC 以记录 WebSocket frames，并 instrument WebRTC API，包括 `setLocalDescription` 和 `setRemoteDescription` 等（来源：Appendix A）。localhost 判定包括 URL 或 WebRTC API 参数中出现 `localhost`、`0.0.0.0`、`::1`、`127.0.0.0/8` 及端口，也解析域名是否映射到 localhost（来源：正文，Section 4.2）。

爬虫用 Priv-Accept 自动接受 cookies 模拟 consent，并在页面加载后等待 10 秒采集流量。每个地点进行了接受 cookie 的多轮 crawl：2025 年 4/5 月 disclosure 前 Android 与 Windows crawl，2025 年 6 月 disclosure 后 Android 与 iOS crawl；另外还对首次 Android crawl 中发现 localhost communication 的站点做 no-consent crawl。总体成功访问率为 92–96%（来源：正文，Section 4.2）。

### 4.3 App Analysis

App 分析结合 static analysis 和 dynamic analysis。static analysis 用于定位 loopback usage、embedded HTTP servers、STUN/TURN channels、listeners 等；dynamic analysis 用于捕获真实运行行为，因为远程配置、obfuscation 和 timing 条件会造成静态误报/漏报（来源：正文，Section 4.3）。

作者在 Pixel 6a/3a、Android 12–16 上自动测试 App，用 Frida bypass certificate pinning/custom TLS verification、trace crypto operations，并在数据写入 socket 前记录变量和 serialized fields。同时用 tcpdump/mitmproxy 捕获浏览器 JavaScript 到 localhost 的请求和 App response，用 netstat 识别 open ports，并通过 PID/UID 映射到 package name（来源：正文，Section 4.3）。

为触发 web-to-app flows，作者在主要 mobile browsers 中加载嵌入 Meta Pixel、Yandex Metrica 等目标 script 的页面；每个 App 用 Android Monkey 自动运行 10 分钟，并用 pseudonymous phone numbers、email addresses、usernames 提高代码路径覆盖率（来源：正文，Section 4.3）。

### 4.4 Limitations

作者不声称测量完整性：localhost tracking 需要特定 app-website 组合，且真实实现使用 remote configuration、execution delays 和 code obfuscation。App analysis 主要聚焦 Android；测量中 Meta/Yandex scripts 仅在 mobile Android browsers 上触发 localhost requests，iOS 与 desktop 小规模定向测试未观察到同类真实部署，但 Section 3.1 证明 iOS 技术上可行（来源：正文，Section 4.4）。

## 5 Empirical Results

作者发现两个大规模真实部署：Yandex Metrica/AppMetrica 和 Meta Pixel。Yandex 使用 HTTP(S) localhost bridge，Meta 主要使用 WebRTC-based bridge，并都在 2025 年 6 月 3 日公开披露当天停止（来源：Table 1，正文 Section 5）。

### 5.1 Yandex Metrica

Yandex Metrica JavaScript 会向 localhost 预定义 TCP ports 29009、29010、30102、30103 发送 HTTP/HTTPS requests；Yandex Maps and Navigator、Yandex Search、Yandex Browser 等 Android App 在后台实现 localhost HTTP server 监听这些端口。作者认为该行为来自 AppMetrica SDK，而非各 App 自身逻辑（来源：Table 5，正文 Section 5.1）。

Table 5 列出 6 个被发现监听 localhost ports 的 Yandex-owned apps：Yandex Maps、Yandex Navigator、Yandex Browser、Yandex Search、Metro in Europe — Vienna、Yandex Go: Taxi Food（来源：Table 5）。

### 5.1.1 Communication Flow

Yandex App 会向 `startup.mobile.yandex.net` 拉取 runtime configuration，获得需监听的本地端口；这种 server-controlled 配置可不经 App 更新动态改变，类似 command-and-control，能绕过静态 blocklisting（来源：Figure 2，正文 Section 5.1.1）。

流程是：App 延迟后启动本地 HTTP(S) server；用户访问嵌入 Yandex Metrica 的网站；脚本向 `mc.yandex.com` 获取 obfuscated parameters，包括 validation token `t`、ephemeral values `a`/`b` 和 Metrica ID `c`；脚本把这些参数发给 native localhost server；App 验证 token 后构造 response，其中包含网页参数和 native identifiers，如 AAID、AppMetrica SDK-specific UUID、其他 Java API 可访问 device IDs；response 用 AES-RSA hybrid scheme 加密并 Base64 编码，再返回浏览器脚本并被转发到 Yandex backend，例如 `mc.yango.com`（来源：Figure 2，Figure 3，正文 Section 5.1.1）。

作者用 Frida hook 加密前 payload，验证 plaintext JSON 中包含 `uuid`、`device_id`、`google_aid` 等字段；Table 6 还显示 Yandex apps 联系的 domains 与 identifiers，包括 AAID、Build fingerprint、router MAC address、coarse/fine location（来源：Figure 3，Table 6）。

时间演化上，Yandex 从 2017 年 2 月开始用 HTTP 到 TCP 29009/30102；2018 年 5 月加入 HTTPS 到 TCP 29010/30103；两种方法并行超过 8 年，直到 2025 年 6 月停止（来源：Table 1）。

### 5.1.2 Use of Evasion Techniques

Yandex 使用多种规避分析的设计：JavaScript 侧 obfuscate 参数和 remote config 逻辑；Java 侧广泛 class/method renaming、synthetic wrappers、深层 nesting 与大量 try/catch；作者需结合 static inspection 与 Frida runtime instrumentation 才能恢复加密前包含 AAID/device IDs 的 JSON（来源：正文，Section 5.1.2）。

Yandex 的 runtime configuration 含 `first_delay_seconds`，会把 localhost server listener 激活延迟约 3 天，因此常规只运行数分钟或数小时的 dynamic analysis 很难触发（来源：正文，Section 5.1.2）。端口也由 startup config 动态决定，可通过 server-side 配置快速变化（来源：正文，Section 5.1.2）。

HTTPS 版本使用 `yandexmetrica.com`，该域名解析到 `127.0.0.1`，使流量看起来像正常远程 HTTPS。Yandex App 私有存储中包含 `yandexmetrica.com` 的 PKCS#12 certificate、private key 和 GlobalSign 签发链；CT logs 显示证书自 2018 年 5 月注册。由于证书受信任，浏览器可无警告连接本地服务；但 private key 可被提取，带来 spoofing 和 TLS interception 风险（来源：正文，Section 5.1.2）。

### 5.1.3 Additional Risks: Browsing History Leak

未加密 HTTP web-to-native ID sharing 会把 Origin header 暴露给其他也监听相同端口的 third-party apps，从而泄露部分 browsing history。作者构造 PoC app 展示可在多个浏览器中拦截访问历史；早期 Meta HTTP localhost 实现也有相同问题（来源：Figure 7，正文 Section 5.1.3）。

### 5.2 Meta Pixel

Meta Pixel 广泛用于广告、marketing 和 retargeting。作者发现 Android 用户访问带 Meta Pixel 的网站时，脚本会把 first-party `_fbp` cookie 通过 WebRTC 发送给 Facebook v515.0.0.23.90 和 Instagram v382.0.0.43.84 apps，使用 UDP ports 12580–12585；Threads v377.0.0.0.30 中也包含监听逻辑但运行时未观察到，WhatsApp 未发现相关代码（来源：正文，Section 5.2）。

`_fbp` 是 top 1M websites 中第三常见 first-party cookie，约出现在 25% 的站点上，生命周期为 90 天。作为 first-party cookie，它本不应跨站直接使用；但 localhost bridge 使 Meta 能把不同网站上的 Pixel 活动与 Facebook/Instagram native identity 确定性关联，即使用户未在移动浏览器中登录 Facebook/Instagram，也可绕过 Incognito、VPN、cookie clearing（来源：正文，Section 5.2）。

### 5.2.1 Communication Flow

Meta 最新实现中，用户打开 Facebook 或 Instagram native app 后，后台服务开始监听 UDP:12580–12585 和 TCP:12387–12388。用户访问带 Meta Pixel 的网页时，脚本生成并上传 `_fbp` cookie 到 `https://www.facebook.com/tr`，连同 page URL、browser metadata、event type，如 PageView、AddToCart（来源：Figure 4，正文 Section 5.2.1）。

随后 Pixel script 用 SDP munging 把 `_fbp` cookie 插入 WebRTC offer 的 SDP `ice-ufrag` field，使浏览器向 `127.0.0.1` 的 UDP:12580–12585 发出 STUN Binding Request。Meta App 从 STUN `USERNAME` attribute 中解析 `_fbp`，再通过 GraphQL mutation `FBGraphQLOnDeviceConversionIDMutation` 上传到 `https://graph.facebook.com/graphql`，其中 `conversion_id` 为浏览器 `_fbp`，`conversion_id_type` 为 `DOMAIN_AND_FBP`（来源：Figure 4，Figure 5）。

Meta Pixel 收到本地 STUN Binding Success Response 后，在 localStorage 记录 `aidTime`，并约 1 小时内不再向 localhost 发送流量，作为 client-side rate limiting（来源：正文，Section 5.2.1）。

时间上，Meta 从 2024 年 9 月开始 HTTP TCP:12387；2024 年 11 月切换到 WebSocket TCP:12387，同时引入 WebRTC STUN UDP:12580–12585；2025 年 5 月 Chrome 宣布禁用 Meta 使用的 SDP munging 技术后，Meta Pixel 切换到 WebRTC TURN UDP:12586–12591；2025 年 6 月停止（来源：Table 1）。

Meta Pixel 的大规模部署也反映在 Chrome Platform Status 中：`RTCPeerConnection.SetLocalDescription` usage 在 2024 年 11 月至 2025 年 5 月 Meta WebRTC 活跃期间显著上升（来源：Figure 6）。Facebook/Instagram listeners 会在 App 进入后台几十秒后启动，这使普通 App 测试更难发现（来源：正文，Section 5.2.1）。

### 5.3 Crawl Results

2025 年 4 月 Android crawl 中，USA/EU 分别发现 17,368/15,819 个站点建立 localhost WebRTC 连接，HTTP(S) 分别为 1,379/1,327 个站点，WebSocket 为 35/29 个站点；Desktop 2025 年 5 月 crawl 显著更少，USA/EU WebRTC 仅 385/349，HTTP(S) 109/106，说明该活动聚焦 Android mobile browsers（来源：Table 2）。

Disclosure 后 2025 年 6 月 Android crawl 中，USA/EU WebRTC 降至 437/369，降幅 97.5%/97.7%；HTTP(S) 降至 247/262，降幅 82.1%/80.3%。iOS 2025 年 6 月 crawl 为 USA/EU WebRTC 498/422、HTTP(S) 220/250，但这是在 Meta/Yandex 停止后进行，未代表同一 active campaign（来源：Table 2，正文 Section 5.3）。

在 2025 年 4 月 Android crawl 中，Meta 占 WebRTC localhost cases 的 99.1%（EU）和 99.2%（USA）；Yandex 占 HTTP(S) localhost cases 的 95.0%（EU）和 95.1%（USA）。BuiltWith 估计 Meta Pixel 与 Yandex Metrica 分别存在于超过 5.8 million 和 3M websites，因此作者认为测量结果是 conservative lower bounds（来源：正文，Section 5.3）。

Consent crawl 覆盖初始 Android crawl 中观察到 localhost communication 的 16,831 个 EU 站点和 18,431 个 USA 站点。结果显示 Meta Pixel 在 75.8%（EU）和 78.2%（USA）网站上无需用户 consent 即触发 localhost communication；Yandex Metrica 对应比例为 84.4%（EU）和 83.5%（USA）（来源：正文，Section 5.3）。

### 5.4 Other Uses of Localhost Communications

作者还发现一些非大规模 tracking 的 localhost 用例，规模均低于 10 个站点，因此难以与 Meta/Yandex 相比形成大规模 tracking。包括 local web development 中遗留的 debugging endpoints、OAuth native app flow 中把 token 通过 `127.0.0.1` 传回 App、SEON 等 anti-fraud script 用 WebRTC 探测 13 个端口、Zalando/Taobao App 用 localhost HTTP server 转发视频流，以及 33Across 在欧洲将部分子域解析到 127.0.0.1（来源：正文，Section 5.4）。

## 6 Affected Browsers and Mitigations

作者复现 HTTP 与 WebRTC web-to-mobile ID sharing，并测试 Android 上 Chrome、Edge、Firefox、DuckDuckGo、Brave。所有浏览器至少部分受影响：Chrome 136.0.7103.125 与 Edge 136.0.3240.50 的 HTTP(S)/WebRTC 均 affected；Firefox 138.0.2 的 HTTP(S) affected、WebRTC partial；DuckDuckGo 5.233.0 依赖 blocklists 但 HTTP(S)/WebRTC 仍标为 affected；Brave 1.78.102 的 HTTP(S) partial、WebRTC affected（来源：Table 3）。

Blocklists 方面，Brave 和 DuckDuckGo 会阻止 known trackers，但 blocklists 不限制底层 localhost channel，且 DuckDuckGo initially 漏掉 3 个少用 Yandex domains，披露后才更新（来源：正文，Section 6）。Brave 可阻止到 `127.0.0.1` 和 `localhost` 的 HTTP(S) 请求，但不能阻止解析到 `127.0.0.1` 的 `yandexmetrica.com` 或 localhost WebRTC（来源：正文，Section 6）。

Firefox ETP 只有 Strict mode 会 block Meta Pixel；Meta 的 STUN-based method 在 Firefox 中失败但无显式错误，TURN-based method 可能成功，但 Meta 在完整 rollout 前已停止。Safari 对 active localhost mixed content 更严格，但仍允许通过 localhost 加载 passive content，如 images；对解析到 localhost 的 HTTPS domain 也不阻止（来源：正文，Section 6）。

Chrome 短期 mitigation 是将 Meta/Yandex 使用的 localhost ports 加入 restricted ports via Finch trial，作者验证这可阻止相关连接（来源：正文，Section 6）。长期方向是 Local Network Access (LNA)：Chrome stable v142 于 2025 年 10 月 28 日发布，定义 `local-network` 与 `loopback-network` 两个权限；截至 2026 年 1 月，LNA 仅在 Chrome Stable v142 和 Firefox Nightly v143 shipped，WebKit 表达 intent to ship。LNA 对 HTTP(S) 生效，对 WebSockets/WebRTC/WebTransport 仍需实验 flag，且将责任交给用户 prompt 有 usability 风险（来源：正文，Section 6）。

## 7 Additional Attack Vectors

作者在 Meta/Yandex disclosure 后研究绕过短期缓解的新技术。这些向量技术上可利用，但 web crawls 未观察到真实滥用；作者在论文提交前向相关浏览器厂商披露（来源：正文，Section 7）。

### 7.1 WebRTC & IPv6 Addresses

作者开发了 Meta WebRTC STUN 方法的变体，可绕过 Chrome LNA：不再 hardcode loopback IP，而是利用 `setLocalDescription` 生成的 local ICE candidates，使 WebRTC peer 选择同页另一个 peer 的 candidate address 与攻击者指定端口，从而向本机 App 发送 WebRTC Binding Request（来源：正文，Section 7.1）。

测试显示如果设备支持，candidate list 同时包含 private IPv4 address 和 global unicast IPv6 address。LNA 主要调解 private/loopback 地址，因此攻击者可选择 global unicast IPv6 address 绕过。Chrome mobile v138.0.7204.180 与 Firefox mobile v141.0.2 中，脚本可直接读取 ICE candidate IP；desktop browsers 和 Brave mobile 通过 mDNS `.local` 隐藏 private IP，但作者观察到 private address 通常排第一、global unicast IPv6 address 排第二，因此两个以上 candidates 时可选择最后的 `UUID.local`（来源：正文，Section 7.1）。

### 7.2 mDNS Lookups as a Web-to-App Channel

mDNS query 会发往 IPv4 multicast `224.0.0.251:5353`，任何监听该地址的 App 都可收到浏览器进程产生的 query。作者提出三种 mDNS-based web-to-app ID sharing 方法：第一，网页发起包含敏感数据的 attacker-chosen `.local` hostname fetch，App 从 mDNS query 中读取；第二，利用 WebRTC 生成的 `UUID.local` hostnames，网页和 App 都把同一 unique UUID.local 发给 server 以完成关联；第三，脚本创建 custom `.local` address 并加入 WebRTC ICE candidates，触发可被 App 接收的 mDNS multicast query（来源：正文，Section 7.2）。

## 8 Discussion

作者认为 localhost abuse 暴露了浏览器、移动平台和标准中的结构性缺陷：localhost 被赋予过高信任，但没有考虑 adversarial cross-process use；多个 browser engineers 在披露后确认 web-mobile localhost bridging 并不在既有 threat model 中（来源：正文，Section 8）。

平台层面，Android 16 beta 引入 experimental Local Network Access protection，iOS 自 iOS 14 起对 Local Network access 提示用户，但现有 mobile permissions 并未明确限制 localhost sockets。作者主张 platform defenses 应在权限语义和用户体验上把 localhost socket access 与 LAN access 明确分离，否则会同时造成 consent fatigue、用户混淆和 localhost channel 约束不足（来源：正文，Section 8）。

检测层面，coordinated cross-context abuse 难以规模化发现，因为需要组合测试数百万 website-app pairs、应对 evasion techniques，并同时 exercise apps and websites。作者认为 web crawl 与 mobile static/dynamic analysis 的组合可有效缩小候选空间（来源：正文，Section 8）。

## 9 Legal Considerations

法律分析只聚焦 EU law。作者认为 GDPR 要求 personal data processing 透明，但 Meta/Yandex 的网站、privacy policies 或公开文档中未发现 localhost communication method 及其用途说明，因此缺乏 transparency（来源：正文，Section 9）。

作者还认为 Meta/Yandex 不能依赖 GDPR Article 6 的 legitimate interests，因为用户隐私利益超过公司利益，且缺乏透明度和明确 opt-out。也不能依赖 consent，因为 consent 必须 informed 和 specific，而隐藏的 localhost tracking 使用户无法给出知情、具体同意；因此作者认为相关处理缺乏 legal basis，构成 GDPR breach（来源：正文，Section 9）。

此外，作者认为该行为很可能违反 ePrivacy Directive，因为它要求在用户设备上存储信息或访问已存储信息前取得 informed consent；该范围不仅包括 cookies，也包括 web pixels。Meta 还可能涉及 Digital Services Act 和 Digital Markets Act 问题，但论文未展开（来源：正文，Section 9）。

## 10 Related Work

### Local Network Access

相关工作已发现 localhost/LAN access 在野外普遍存在，包括 fraud detection、accidental leaks、smart-home local discovery，以及 Zoom、eBay WebRTC port scanning、Anthropic MCP Inspector、ASUS DriverHub 等 localhost abuse/RCE 事件。本文区别在于：它揭示了一个 privacy threat，即 browser-originated localhost traffic 可桥接 web 与 native tracking identity（来源：正文，Section 10）。

### Tracking on Mobile and Web Platforms

既有 mobile/web tracking 研究分别揭示第三方 SDK、web fingerprinting、evercookies、Android Data Safety、WebView bridge、CustomTabs 等问题，但多是 platform-centric。本文指出这种分离视角会漏掉 coordinated privacy abuse。论文还把 Meta Pixel/Conversions API 既有研究、Yandex/Meta WebView ID synchronization 研究放入背景，说明 localhost tracking 是跨 web/native 边界的新型 bridge（来源：正文，Section 10）。

## 11 Conclusions

论文结论是：localhost-based web-to-app tracking 是一种此前未公开的大规模 tracking paradigm，可桥接 web 与 native mobile identities，并使 app sandboxing、Incognito Mode、cookie clears 等保护失效。Yandex 相关向量潜伏约 8 年；Meta 的两个 Android apps 合计 15 billion installs，相关行为也持续约 8 个月才被披露发现（来源：正文，Section 11）。

研究促成了主要浏览器厂商部署 mitigations，并促使 Yandex 与 Meta 停止 observed campaigns。作者强调，未来研究者、监管者、平台和软件供应商应关注类似 coordinated cross-context privacy risks，而不能继续把 web 与 mobile privacy threats 当作完全分离的问题（来源：正文，Section 11）。

## Ethical Considerations

作者将目标定义为 ecosystem-wide risk reduction，并识别四类 stakeholders：用户、browser/OS vendors、嵌入第三方 scripts 的 website operators、以及实现 localhost tracking 的 Meta/Yandex。作者优先向 browser/OS vendors 披露，因为问题不是单一产品 bug，而是 cross-context isolation 被有意滥用的系统性风险（来源：正文，Ethical Considerations）。

披露时间线包括：2025 年 1 月底首次发现；2025 年 3 月向 Android Security 与 Chrome Privacy teams 私下披露；2025 年 4–5 月扩展给 Mozilla、Brave、DuckDuckGo、Edge 以及 EU/USA data protection authorities；2025 年 5 月披露 TURN 等 bypass vectors；2025 年 5 月底首批临时浏览器 mitigation rollout；2025 年 6 月 coordinated public disclosure 后 Meta/Yandex 停止 observed behavior，并披露 Android Work/Personal profile cross-profile leakage；2025 年 8 月披露额外 localhost vectors；2025 年 8–10 月主要浏览器部署 LNA restrictions（来源：Table 4）。

作者说明 public disclosure 通过 `https://localmess.github.io` 与独立新闻报道同步进行，并认为终止 campaigns 和部署 mitigations 降低了数十亿用户的长期 privacy/security risk。潜在负面影响包括 LNA restrictions 导致部分站点 breakage，以及公开 LNA bypasses 可能被滥用；作者认为风险权衡后仍有必要披露（来源：正文，Ethical Considerations）。

## Open Science

作者在 Zenodo 提供数据和代码：`https://doi.org/10.5281/zenodo.17880051`。由于 Meta/Yandex 已停止相关 tracking，精确复现实验需依赖 archived APKs、HAR files、PoC websites/apps。共享内容包括 crawler code、crawl data、crawl analysis scripts、Frida scripts、proof-of-concept apps 和 webpages（来源：正文，Open Science）。

## Appendices

### A Monitored WebRTC Methods

Appendix A 列出被监控的 WebRTC APIs：`RTCPeerConnection` constructor、`createDataChannel`、`addIceCandidate`、`setLocalDescription`、`setRemoteDescription`，均属于 `RTCPeerConnection` interface（来源：Appendix A）。

### B Yandex Apps

Appendix B 的 Table 5 列出被发现监听 localhost ports 的 Yandex apps，包括 Yandex Maps `ru.yandex.yandexmaps` 23.5.0、Yandex Navigator `ru.yandex.yandexnavi` 23.5.0、Yandex Browser `com.yandex.browser` 25.4.1.100、Yandex Search `com.yandex.searchapp` 25.41、Metro in Europe — Vienna `ru.yandex.metro` 3.7.3、Yandex Go: Taxi Food `ru.yandex.taxi` 5.24.1（来源：Table 5）。

### C Browsing History Leaks

Appendix C 的 Figure 7 展示 PoC app 截图：左侧为三个浏览器访问网站，右侧 PoC app 显示拦截到的 browsing history，支持 Section 5.1.3 关于 HTTP localhost 泄露 Origin/header 的风险论证（来源：Figure 7）。

### D Contacted Yandex Domains

Appendix D 的 Table 6 展示 Yandex apps 联系的 domains 与 observed identifiers：`report.appmetrica.yandex.net`、`startup.mobile.yandex.net`、`api.browser.yandex.ru`、`rb.appmetrica.yango.com`、`tc.mobile.yandex.net`、`tc.taxitax.org` 等；观测到 AAID、Build fingerprint、router MAC address、coarse/fine location 等 identifiers（来源：Table 6）。