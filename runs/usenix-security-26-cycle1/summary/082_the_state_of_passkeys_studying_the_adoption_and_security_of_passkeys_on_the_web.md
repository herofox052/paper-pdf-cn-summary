## 总体概括

这篇文章的大致领域是 Web authentication / passwordless authentication，核心对象是基于 FIDO2、WebAuthn 和 CTAP 的 passkeys。它要解决的问题是：现实网站到底在多大范围内采用了 passkeys，以及这些 Relying Parties (RPs) 是否按 WebAuthn specification 正确实现了关键安全检查。

研究动机来自两点：一方面，大规模密码泄露说明传统 passwords 仍是主要风险；另一方面，passkeys 被设计为 phishing-resistant authentication，但现有研究缺少对真实网站 RP 端实现的大规模安全评估。作者因此提出两个系统：PASSKEYS-RADAR 用于持续发现和统计 passkey-enabled websites，PASSKEYS-ATTACKER 用于半自动操纵 WebAuthn messages 并测试 RP 端验证逻辑（来源：Figure 1）。

主要结果是：PASSKEYS-RADAR 汇总 Tranco 1M、CrUX 18M、community directories 和 Internet Archive 历史数据，识别出 872 个支持 passkeys 的 RPs；扫描方法比所有 community directories 合计多发现约 125% 的 RPs（来源：Figure 5，正文 Section 3/4.1）。作者在 208 个 confirmed independent implementations 上研究 passkey 管理与配置，发现 61 个网站仅把 passkeys 用作 second factor，几乎所有网站仍请求 deprecated cryptographic algorithms，只有 90/208 使用 recommended algorithms（来源：正文 Section 1/4.2，Figure 6）。安全评估方面，PASSKEYS-ATTACKER 实现 15 个 Attack Types 和 28 个 Detection Methods；在 103 个 RPs 上测试时，没有一个网站通过全部安全检查，18 个存在 critical-severity vulnerabilities，53 个存在 high-severity vulnerabilities，所有 103 个至少有一个 security issue（来源：Table 2，Figure 8）。

## 1. Introduction

作者从密码泄露事件切入，指出 Web 登录需要从 passwords 转向 passwordless authentication。Passkeys 的优势在于用 public-key cryptography 替代共享秘密，并由浏览器、platform authenticator 或 hardware security key 参与认证，从而降低 phishing 和 credential theft 风险。

论文围绕四个 Research Questions 展开：RQ1 研究现有数据源能否准确反映 passkey adoption；RQ2 研究真实网站如何注册、删除、管理和使用 passkeys；RQ3 研究现有 passkey security testing tools 是否足够；RQ4 研究 RPs 是否符合 WebAuthn security considerations。对应贡献分别是 PASSKEYS-RADAR、208 个网站的真实实现分析、PASSKEYS-ATTACKER，以及 103 个网站的半自动安全评估（来源：正文 Section 1，Figure 1）。

作者强调，PASSKEYS-ATTACKER 覆盖 15 个 attack types，其中 10 个此前工作未覆盖；在 103 个网站中，18 个存在 critical CVSS 问题，53 个存在 high CVSS 问题，攻击影响包括 account takeover、删除用户 passkeys、锁定用户账户、phishing 和 session fixation（来源：正文 Section 1，Table 2）。

## 2. Passkeys and How They Work

本节系统化 passkey 的协议流程，为后续检测和攻击分类提供术语基础。论文关注 WebAuthn，即 RP 与 browser/client 之间的接口；CTAP 是 client 与 authenticator 之间的协议，但本文主要评估 RP 是否正确处理 WebAuthn 数据。

### 2.1 Passkeys Protocol Flow

作者将 passkey 登录分成 registration phase 和 authentication phase。角色包括 Relying Party、Authenticator 和 Client：RP 是网站，Authenticator 生成和保存 key pair，Client 通常是浏览器，负责在 RP 和 Authenticator 之间转发请求。注册时，用户通常已通过 password、SSO 或 email magic link 登录，再在账户设置中添加 passkey；认证时，Authenticator 使用 private key 对 RP challenge 签名，RP 用注册时保存的 public key 验证签名（来源：正文 Section 2.1）。

### 2.2 Passkey Registration Phase

注册阶段由 RP 生成 creationOptions，包含 rpname、username、userid、challenge、rpid 等字段。Client 调用 `navigator.credentials.create`，并生成 `clientData`，其中包括 context `"create"`、challenge 和 origin。Authenticator 在用户确认后生成 `credid`、`credpubkey` 和 `credprivkey`，并返回 attestation；RP 后端验证后保存 `credpubkey` 与用户账户之间的映射（来源：Figure 2）。

本节还指出几个后续安全测试依赖的关键字段：`rpid` 决定 passkey 的可用域范围，`flags` 表示 user presence、user verification、backup eligibility/state，`sigcnt` 用于检测 cloned authenticator，`AAGUID` 可标识 authenticator 型号（来源：Figure 2，正文 Section 2.2）。

### 2.3 Passkey Authentication Phase

认证阶段有 discoverable 和 non-discoverable 两种模式。Discoverable mode 下，用户直接点击 “Login with Passkey”，Authenticator 负责让用户选择账户；non-discoverable mode 下，用户先输入 username，RP 查库得到对应 `credid` 并把 allowed credential 传给 WebAuthn API。Authenticator 对 `authData || hash(clientData)` 签名，RP 用保存的 `credpubkey` 验证签名、challenge、origin、rpid 和 flags（来源：Figure 3）。

这一区分对后续实证结果很重要：non-discoverable mode 可能暴露 `allowCredentials`，导致 account enumeration；discoverable mode 更常用于 passwordless login（来源：Figure 3，Figure 6）。

## 3. PASSKEYS-RADAR: Fully Automatic Detection of Passkey Implementations on the Web

本节回答 RQ1，提出 PASSKEYS-RADAR，用于自动发现和持续跟踪 passkey-enabled websites。其设计目标不是单一来源爬取，而是融合 API-call scanning、well-known documents、community directories 和 historical archive，以提高覆盖率（来源：Figure 4）。

### 3.1 Detecting Passkey-Enabled Websites

PASSKEYS-RADAR 使用三类来源。第一类是 prior work 对 Tranco 1M 的扫描，检测 login pages 中的 WebAuthn API calls。第二类是 CrUX 18M 上的 well-known documents：`/.well-known/webauthn` 用于 Related Origin Requests，`/.well-known/passkey-endpoints` 用于声明 passkey 支持和管理入口；作者从 2025 年 2 月起每月扫描 CrUX 18M。第三类是 community directories，包括 password managers、identity providers、community lists 和 FIDO Alliance 列表；作者从 2025 年 2 月起每周扫描，并用 Wayback Machine 回溯到 2021 年 5 月（来源：正文 Section 3.1，Figure 4）。

### 3.2 Merging Passkey-Enabled Websites

由于不同来源存在 duplicates、subdomains、同一组织的多个域名和 shared authentication backend，作者设计了 merging 方法。它会标准化域名和名称、合并 base domain、使用 substring matching，并结合 Tracker Radar Entity Map 识别同一组织实体，避免大型服务商因多域名而夸大 passkey adoption（来源：正文 Section 3.2）。

该合并流程为后续 adoption analysis 提供统一列表；最终数据集在研究时包含 872 个 unique passkey-enabled websites（来源：正文 Section 4.1，Figure 5）。

## 4. Passkeys in the Wild: Adoption and Real-World Usage on Websites

本节回答 RQ2，分两部分研究 passkey adoption 和真实实现方式。第一部分是四年历史趋势；第二部分是 208 个 confirmed independent implementations 的手工分析。

### 4.1 Part 1: Adoption of Passkeys

作者从所有上游来源聚合出 8,523 个网站条目，经 merging 后得到 872 个 unique websites。Figure 5 显示 2021 年 5 月到 2025 年 8 月 passkey adoption 持续增长；多数 directories 出现在 2023 年末和 2024 年初。`passkeys.directory` 是最有价值来源之一，既规模大又更新频繁（来源：Figure 5，正文 Section 4.1）。

Well-known document 的采用呈现分化：`webauthn` document 在最近 6 个月从 27 个增长到 177 个网站，增长约 650%；`passkey-endpoints` document 从 387 个降到 344 个域名，下降约 12%。组合多种检测技术后，PASSKEYS-RADAR 在研究开始时使已知 passkey-enabled sites 数量增加超过一倍，多发现约 125%（来源：Figure 5，正文 Section 4.1）。

### 4.2 Part 2: How Websites Implement Passkeys

作者以 2025 年 4 月 22 日的 872 个候选域名为起点，手工检查后排除 664 个；其中 152 个是 missed duplicates 或 misclassifications，334 个因无法创建账户而不能确认。最终确认 386 个 passkey-enabled websites，其中 178 个使用 third-party passkey providers；去重后留下 208 个 confirmed independent implementations 进行分析（来源：正文 Section 4.2，Table 3）。

在 passkey registration confirmation 上，只有 71/208 个网站要求额外确认，其中 password 37 个、email 25 个、SMS 6 个；66% 的网站允许无额外确认立即注册 passkey。这意味着攻击者若能诱导用户操作，更容易把攻击者的 passkey 加入受害者账户（来源：正文 Section 4.2）。

在 passkey removal 和 management 上，作者发现多种可用性与安全问题：7 个网站只能登录后立即注册且之后不能删除，6 个网站要求账户创建时注册且之后不能替换，5 个没有删除按钮，3 个删除时要求使用同一个 passkey 认证，另 3 个只能一次删除全部 passkeys。25 个域名只允许一个 passkey，削弱 backup authenticator 场景。只有 7 个网站使用 `signalAllAcceptedCredentials()` 或 `signalUnknownCredential()` 来同步删除 authenticator 上的 stale credentials（来源：正文 Section 4.2）。

在 authentication modes 上，多数网站使用 non-discoverable mode，但很多是用于 2FA；passwordless authentication 中 discoverable mode 更常见。8 个网站同时使用 non-discoverable mode 做 2FA，并支持 discoverable mode 做 passwordless login（来源：Figure 6a，正文 Section 4.2）。

在 algorithms 上，网站通常支持的算法多于请求的算法；ES256 和 RS256 最常见，但它们被标为 deprecated 或 not recommended。RSASSA-PSS 系列虽 recommended，却最少被请求和支持。作者还发现 26 个 deprecated、unassigned 或 incompatible algorithm identifiers；RSASSA-PKCS1-v1_5 with SHA-1 被请求 5 次，8 个网站请求 symmetric HMAC algorithms，22 个网站呈现“除 ES384 外全支持”的异常模式（来源：Figure 6b，正文 Section 4.2）。

在 passkey scope 上，80 个网站，即 38%，显式把 passkey scope 提升到 top-level domain，从而暴露于 subdomain takeover 风险；常见 upscoping 来源包括 `www` 22 个、`account[s]` 16 个、`app` 13 个、`sso` 4 个（来源：正文 Section 4.2）。User verification 方面，82 个网站要求 authenticator 做 user verification，18 个仅在 2FA 场景显式禁用，另有 17 个在 passwordless authentication 中显式禁用，导致 authenticator 丢失或被盗时可能直接登录账户（来源：正文 Section 4.2）。

Authenticator selection 方面，22 个网站，即 11%，显式请求 hardware authenticator，只有 5 个实际强制并通过 attestation 验证。User identifier 方面，8 个网站仍把 email 或 username 放进 `userid`，违反 WebAuthn 不应存放个人信息的要求。Key attestation 方面，66 个网站请求它，85 个显式禁用，但没有网站拒绝缺失 key attestation 的注册，因此该机制在现实 Web 中几乎没有实际安全作用（来源：正文 Section 4.2）。

## 5. PASSKEYS-ATTACKER: Semi-Automatic Security Analysis of Passkey Implementations

本节回答 RQ3，提出 PASSKEYS-ATTACKER。它不是单纯解码 WebAuthn messages 的调试器，而是能在 WebAuthn API 层拦截、修改、重放和跨用户/跨会话替换参数的半自动安全分析框架（来源：Figure 7）。

### 5.1 Requirements for Passkey Security Testing

作者从 WebAuthn specification 的 validation requirements 和 security/privacy considerations 中提炼测试需求，并与现有工具比较。大多数现有工具主要面向开发调试，只能触发 WebAuthn API 并显示 decoded messages；少数工具支持 encoding 或 active testing，但缺少 replay、key swap、user swap 和 session swap 所需的跨上下文状态管理。Table 1 显示，只有 PASSKEYS-ATTACKER 满足完整测试需求，支持 9 个 passive tests 和 15 个 active tests（来源：Table 1）。

### 5.2 Semi-Automated Analysis Approach

作者先尝试 full automation：用 Playwright 和 Browser Use 在 5 个随机 passkey-enabled websites 上自动执行注册、认证和删除，但只成功 1 个。失败原因包括 custom UIs、confirmation prompts、password re-entry、email/SMS/OTP/backup code/security questions、CAPTCHAs、rate limiting，以及缺少统一 success indicators（来源：正文 Section 5.2）。

因此作者采用 semi-automated approach：研究人员手工完成两个测试账户注册、passkey 添加/删除、启动 passkey authentication；一旦 WebAuthn API 被调用，PASSKEYS-ATTACKER 自动接管协议消息并运行安全测试。作者为 attacker 和 victim 各创建 Gmail 地址，使用虚构但现实的数据注册账户，并在需要时使用 Chrome translation；优先使用 password 注册，必要时使用 SSO（来源：正文 Section 5.2）。

### 5.3 PASSKEYS-ATTACKER Architecture

PASSKEYS-ATTACKER 包含三部分。Browser Extension hook 所有 WebAuthn APIs，拦截 `create` 和 `get` 调用并把请求交给 virtual client/authenticator。Virtual Client and Authenticator 负责 decode、inspect、modify、re-encode WebAuthn messages，并根据 attacker/victim mode 管理 keys 和 users。Database 支持 standalone localStorage 或 shared database；shared mode 可跨两个 browser contexts 跟踪历史、keys 和 sessions，从而自动化 replay 与 session swap（来源：Figure 7，正文 Section 5.3）。

## 6. Passkey Security: From Standard Violations to RP-Specific Key Management Failures

本节回答 RQ4，是论文的核心安全评估。作者用 PASSKEYS-ATTACKER 检查 RPs 是否落实 WebAuthn mandatory validations，并把发现映射到 CWE、CVE 和 CVSS。

### 6.1 Methodology

Attack scope 聚焦 WebAuthn standard 中直接影响 RPs 的威胁。作者从 WebAuthn §13.4、§14.6、§7.1 和 §7.2 提取出 15 个 Attack Types，并设计 28 个 Detection Methods。每个 Attack Type 尽量映射到已有 CVE 和 CWE；没有已有 CVE 的，则按类似漏洞或攻击模式估计 severity（来源：正文 Section 6.1，Table 2）。

Attacker model 假设 victim browser 和 authenticator 是安全且符合规范的；攻击者控制自己的 browser 和 authenticator，并可通过 PASSKEYS-ATTACKER 任意修改 WebAuthn messages。攻击者还可诱导受害者访问恶意网站并注册或使用 passkeys，即 web attacker model；若攻击需要额外条件，Table 2 单独列出（来源：正文 Section 6.1，Table 2）。

Evaluation scope 最终为 103 个网站。原因是 208 个可分析网站中，有 105 个无法完整执行每个 Detection Method，例如仅支持 2FA、只允许单个 passkey 且不能删除、需要 email/SMS/CAPTCHA/2FA、或存在严格 rate limiting（来源：正文 Section 6.1）。

### 6.2 Vulnerabilities

总体结果非常严峻：103 个被测 RPs 全部至少存在一个 Attack Type 问题；18 个有 critical severity，53 个有 high severity，103 个有 medium severity 问题。Figure 8a 显示多数缺失验证属于 medium 或 negligible impact，但 critical/high 问题仍广泛存在；Figure 8b 显示高排名网站并不更安全，较低排名和未排名网站反而 overall susceptibility 更低（来源：Table 2，Figure 8）。

#### 6.2.1 CWE-347: Improper Verification of Cryptographic Signature

Signature 是最关键的验证步骤。作者发现 5 个网站完全跳过签名验证，攻击者可通过修改 signature 仍登录 victim account，属于 critical severity，CVSS 9.8（来源：Table 2，正文 Section 6.2.1）。

Context 验证缺失影响 12 个网站，攻击者可把 registration context 和 authentication context 混用，形成 signature confusion。该问题 CVSS 6.4，属于 medium severity（来源：Table 2，正文 Section 6.2.1）。

#### 6.2.2 CWE-639: Authorization Bypass Through User-Controlled Key

Credential Overwrite 是作者提出的 novel Attack Type，针对 RP 数据库中 `userid`、`credid` 与 `credpubkey` 的映射关系。WebAuthn 要求每个 credential 只能属于一个用户；若 RP 不检查 duplicate `credid`，攻击者可构造同时关联 attacker/victim 的 credential，造成账户混淆。该 Attack Type CVSS 9.1，critical severity；14 个 RPs 受影响（来源：Table 2，正文 Section 6.2.2）。

具体结果包括：`Swap credid` 可导致 Database Update、Database Append 或 Database Delete；作者分别观察到 5 个网站替换 victim `credpubkey`、3 个网站因重复 key 导致登录阻塞、3 个网站删除 victim credential。`Swap credid + credpubkey` 还可在 3 个网站实现 session swapping，使 victim 登录到 attacker account，导致敏感数据泄露风险（来源：正文 Section 6.2.2，Table 2）。

#### 6.2.3 CWE-610: Externally Controlled Reference to a Resource in Another Sphere

Related Origins attack 关注 Related Origin Requests (ROR)。ROR 允许同一组织在多个 ccTLD 或相关域之间共享 passkey，但如果 allowlist 中包含 expired 或 dangling domains，攻击者注册该域后可访问原 RP 的 passkey。作者在 177 个 domains 的 whitelists 中识别出 2,177 个 related origins，最大 whitelist 有 102 个 origins；通过 DNS 和 Namecheap API 检查后，发现 1 个 allowlisted domain 可被注册，价格为 10 欧分/年，若被获取可影响 72 个 related origins（来源：Figure 9，正文 Section 6.2.3）。

#### 6.2.4 CWE-384: Session Fixation

Challenge 是签名生成中唯一随机且每次流程变化的输入，用于绑定当前认证流程和用户会话。若 RP 不验证 challenge，攻击者在能窃取或注入 signed assertion 的情况下可进行 replay 或 session fixation。作者发现 22 个网站没有正确验证 challenge；其中 Detection Methods 包括 challenge bit flip、reuse 和 session binding 替换（来源：Table 2，正文 Section 6.2.4）。

#### 6.2.5 CWE-346: Origin Validation Error

Passkeys 的 phishing resistance 依赖 browser 限制不同 origin 访问 passkey，但 subdomains 可使用 scoped to parent domain 的 passkey。因此，如果 RP 不验证 `clientData.origin` 或 `authData.hash(rpid)`，subdomain takeover 或 sibling-domain 攻击者可能重新获得 phishing 能力。作者发现 40 个网站没有正确验证 origin，9 个网站没有正确验证 RP ID（来源：Table 2，正文 Section 6.2.5）。

#### 6.2.6 CWE-287: Improper Authentication

User Verified 检查缺失影响 10 个网站：这些网站要求 user verification，但没有验证 `authData.flags.UV` 是否为 true，导致被盗 security key 可能无需 biometrics/PIN 即可登录。User Presence 检查缺失影响 27 个网站，使 malware 可把 authenticator 当作 signing oracle。Signature Counter 检查缺失影响 57 个网站，无法检测 cloned authenticator 的 counter rollback（来源：Table 2，正文 Section 6.2.6）。

#### 6.2.7 CWE-204: Observable Response Discrepancy

Allow Credentials attack 关注 account enumeration。在 non-discoverable mode 下，若 RP 对不存在账户、只有 password 的账户、已有 passkey 的账户返回不同 `allowCredentials`，攻击者可判断账户是否存在以及是否启用 passkey。作者设计了 `userunknown`、`userpassword`、`userpasskey` 三类账户进行检测，并与 password authentication 的错误消息差异比较（来源：Figure 10，正文 Section 6.2.7）。

结果显示，68 个网站的 passkey authentication 存在 account enumeration；password authentication 中只有 43 个网站存在类似问题。更严重的是，25 个网站在 password authentication 中正确隐藏账户状态，却在 passkey authentication 中泄露，说明采用 passkeys 后反而引入了新的枚举风险（来源：Table 2，正文 Section 6.2.7）。

#### 6.2.8 CWE-1021: Improper Restriction of Rendered UI Layers or Frames

Framing attack 关注 WebAuthn operation 是否发生在 frame 中，以及 topOrigin 是否可信。RP 应检查 `clientData.crossOrigin` 和 `clientData.topOrigin`，以防 clickjacking。作者发现 102/103 个网站没有验证 WebAuthn 内置 clickjacking protections；如果没有额外防护，攻击者可能诱导用户在非预期网站上注册或认证 passkeys（来源：Table 2，正文 Section 6.2.8）。

## 7. Limitations

作者承认 adoption rate 可能被高估，原因包括 missed duplicates、community directories 把 TOTP-only sites 错列为 passkeys、U2F misclassifications、以及 scope drift，即某些目录包含 third-party providers 或 platform-level support 而非具体网站（来源：正文 Section 7）。

数据集代表性也有限。208-site dataset 偏向公开可注册的 consumer-facing services，online banking 等领域因缺少测试账户难以系统评估。103-site security evaluation 又偏向允许 passkey registration 且额外验证较少的网站，因此可能系统性包含保护较弱的网站（来源：正文 Section 7）。

此外，作者无法自动判断多个域名是否共享同一 authentication backend；在 872-site dataset 中，他们只手工发现 4 个 merged domains 实际依赖不同 passkey backends 的案例，如 `linkedin.com` 和 `microsoft.com`（来源：正文 Section 7）。

## 8. Related Work

在 adoption 研究方面，先前工作多为较小规模手工或半自动分析：Ulqinaku et al. 在 Alexa Top 100 中发现 23 个支持 FIDO2 的网站；Kepkowski et al. 在 Cisco Umbrella Top 1M 中发现 684 个通过 JavaScript 表现出 WebAuthn usage 的网站；Kuchhal et al. 在 Tranco Top 1k 中发现 85 个；Gavazzi et al. 在 Tranco Top 5k 中发现 12 个；Blessing et al. 在 Tranco Top 200 中报告 28 个。本文的差异是连续自动扫描、多源合并和历史数据分析（来源：正文 Section 8）。

在 RP security 方面，WebDevAuthn 支持捕获 WebAuthn requests/responses，并用于 16 个 RPs 的手工 conformance/security 分析，但缺少 replay、key swapping、session swapping 等高级攻击。Kuchhal et al. 研究 compromised client model 下的 29 个 RPs，Yadav et al. 研究 malicious browser extension、XSS 和 physical access 等 local threats。本文则采用 web attacker model，对 103 个 RPs 做 active security evaluation（来源：正文 Section 8）。

## 9. Concluding Remarks

论文结论是，passkeys 确实代表 Web authentication 的重要进步，可通过浏览器和 authenticators 把密码风险转移到 public-key authentication；但现实 RP 实现仍大量不完整，尤其在 WebAuthn API 与 RP backend 的接口处存在验证缺失。PASSKEYS-RADAR 给出了目前最大规模的 passkey deployment 视图，识别 872 个 passkey-enabled websites；PASSKEYS-ATTACKER 则显示 103 个被测网站没有一个完全符合规范，约每两个网站中就有一个存在 critical 或 high-severity issue（来源：正文 Section 9，Table 2）。

作者还指出，PASSKEYS-ATTACKER 目前无法完全自动化 account/passkey registration，限制了可扩展性；但它首次自动化了 session swapping、message replay 等高级场景，并计划向 passkey standardization community 发布工具，支持 developers、researchers 和 penetration testers 复现和扩展测试（来源：正文 Section 9）。

## Ethical Considerations

作者为 208 个 RPs 手工创建两个测试账户，使用虚构数据，不访问真实用户数据，也不使用 CAPTCHA solvers。安全测试只在自己的 attacker/victim 测试账户之间执行，漏洞利用仅限 proof of concept（来源：Ethical Considerations）。

作者向 61 个受 critical/high-severity findings 影响的网站进行了 responsible disclosure。截至 2025 年 12 月，12 个网站已修复，其中 6 个发放 bug bounty；其余包括未响应、初步确认后无后续、要求无法提供的 site-specific PoC、认为 out of scope、平台限制无法报告等情况。所有 vendors 在发表前至少有 6 个月修复窗口（来源：Ethical Considerations）。

## Open Science

作者公开项目网站 `https://passkeys.tools`，并通过 GitHub 和 Zenodo 发布 tools、source code 和 artifacts。PASSKEYS-RADAR 的在线实例提供实时 adoption statistics、每个 detection source 的表现、按日期导出的 merged lists 和 public API。PASSKEYS-ATTACKER 也提供在线实例、browser extension、preconfigured public database 和 containerized setup，方便复现实验（来源：Open Science）。

## A. Appendix

Appendix 的 Table 3 给出 664 个被排除网站的原因。最大类是 shared login system broker 178 个、restricted or paid access 170 个、TOTP-only 56 个、merger missed duplicates 46 个、website down/unreachable 33 个、Passkeys as a Service 28 个、foreign phone required 22 个、mobile app required 21 个、business email required 19 个、registration unknown error 18 个、platform-level support 17 个等（来源：Table 3）。