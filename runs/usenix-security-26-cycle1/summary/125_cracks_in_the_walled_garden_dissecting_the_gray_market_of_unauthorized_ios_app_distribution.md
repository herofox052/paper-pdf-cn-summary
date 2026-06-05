## 总体概括

这篇文章的大致领域是 iOS security、mobile app sideloading 与地下/灰色应用分发市场测量。它要解决的问题是：Apple 的 Ad Hoc provisioning 本应用于有限设备测试，但在中国形成了以个人开发者证书、第三方 signing tool、unsigned `.ipa` 仓库为核心的 unauthorized iOS app distribution 灰色市场。

研究动机是，已有研究主要关注 In-House/enterprise certificate abuse、TestFlight abuse、WebClip 等渠道，而 Ad Hoc self-signing sideloading 因为每个安装绑定用户设备、由用户侧签名，更难被 Apple 直接监测。作者关注三个问题：developer certificates 如何被交易和滥用，signing tools 如何执行/简化签名，分发的 apps 是什么类型并带来哪些安全风险。

作者采用 user-centric data collection：从 RedNote 等社交媒体发现 62 个 signing sites，再用 passive DNS 扩展到 3,359 个 active signing sites；采样并逆向 12 个 signing tools；从工具内置仓库提取 8,216 个 `.ipa` entries，并下载 2,654 个 `.ipa` files（来源：Figure 3）。核心发现包括：该市场具有 multi-layered certificate circulation，终端售价相对设备绑定成本可产生 900% 到 3,000% 的利润率（来源：正文，Section 5.3）；多数工具依赖或重实现 zsign，并有部分 “permanent” 版本利用 CVE-2022-46689 绕过签名检查（来源：正文，Section 6.2）；多数分发应用是 legitimate apps 的 modified variants，常通过 injected `.dylib` 实现 VIP unlocking、ad blocking 等功能，同时引入 unauthorized actions、sensitive data exfiltration、system capability exploitation 等风险（来源：正文，Section 7）。

## 1. Introduction

作者首先解释 iOS 的 “walled garden” trust model：应用应由 Apple 签名并通过 App Store 分发，但 sideloading 仍使 unauthorized apps 可绕过 Apple review。Ad Hoc provisioning 本来要求 developer certificate、provisioning profile 与设备 UDID 绑定，用于测试；在灰色市场中，它被改造成用户注册 UDID、获取证书、自行签名任意 `.ipa` 的分发渠道。

文章提出 integrated gray-market 的三要素：certificate、signing tool、unsigned IPA。中国市场的特点是服务高度集中，用户只需通过 social media 联系 provider，再访问 signing site 兑换 credential，下载 signing tool，并从工具仓库下载/签名 unauthorized iOS app（来源：Figure 1）。作者围绕 RQ1/RQ2/RQ3 分析证书流通、签名工具和分发应用，并报告识别到 3,359 个 active signing sites、12 个 signing tools、8,216 个 `.ipa` entries（来源：正文，Section 1；Figure 3）。

## 2. Background

### 2.1 iOS Certificates and Distribution

本节介绍 iOS certificate-based code signing。开发者需加入 Apple Developer Program，Apple 颁发 digital certificate；provisioning profile 将 certificate、App ID、授权设备和 entitlements 绑定。安装时 iOS 检查 signature、certificate、profile 与 entitlements，以保证 authenticity、integrity 和 privilege control。

Apple Developer Program 包括 Individual、Company、Enterprise 三类账号。Individual 和 Company 年费为 $99，支持 App Store 与 Ad Hoc；Enterprise 年费为 $299，支持 In-House，但不支持 App Store 或 Ad Hoc（来源：Table 1）。Ad Hoc profile 通常有效期一年，Apple 允许每个 developer account 每年最多注册 100 台设备，前 10 台即时通过，后续需 24-72 小时审核（来源：正文，Section 2.1）。

### 2.2 Known Sideloading Methods

作者比较常见 sideloading 方法：In-House 使用 Enterprise Developer Certificate，有效期 1 年；AltStore/free Apple Developer Account 有效期 7 天；TestFlight build 有效期 90 天；Jailbreak 与 TrollStore 可 permanent；WebClip 也可 permanent；Ad Hoc 使用 Individual Developer Certificate，有效期 1 年（来源：Table 2）。

已有渠道各有局限：enterprise certificate abuse 已被 Apple 更频繁吊销；free developer account 有 7 天和 3 apps 限制；TestFlight 审核较松但并非长期稳定；Jailbreak/TrollStore 依赖漏洞或旧版本；WebClip 功能有限。相比之下，Ad Hoc self-signing 使用个人开发者证书，门槛较低、持续时间较长，因此成为本文重点。

## 3. Gray-Market of Ad Hoc Sideloading

本节抽象出 Ad Hoc sideloading 灰色市场的关键角色：certificate providers 提供违反 Apple developer agreement 的 developer certificates；signing service providers 用图形界面替代 Xcode 等官方签名流程；unauthorized app providers 提供 unsigned `.ipa` 文件。

中国市场的 integrated single-entry services 将三类角色合并为一站式流程。典型流程是：用户付费获得 prepaid code，向 signing site 提交 UDID 和 code，站点返回 `.p12` certificate 与 provisioning profile，并提供已用该 credential 预签名的 signing tool；用户在工具内下载 unsigned `.ipa` 并签名安装（来源：Figure 2）。这种整合显著降低非技术用户门槛，使 Ad Hoc testing mechanism 被系统性改造成 unauthorized app distribution channel。

## 4. User-Centric Data Collection Method

作者采用以用户流程为线索的数据收集方法：从社交媒体发现 signing sites，用 passive DNS 扩展域名，再从 signing sites 获取 signing tools，最后利用工具内置 repositories 获取 distributed apps。最终数据包括 62 个社交媒体发现的 signing sites、3,359 个 active signing sites、2,118 个 tool names、12 个 representative signing tools、14 个 repositories、8,216 个 `.ipa` entries、2,654 个 `.ipa` files（来源：Figure 3）。

### 4.1 Discovering Signing Sites

作者以 RedNote/Xiaohongshu 为主要入口，搜索 “iOS certificate”“customized V (WeChat)” 等关键词，并通过 snowball sampling 扩展标签，初始发现 62 个 signing sites。随后发现许多 signing sites 采用 reseller-based subdomain pattern，即用户自定义子域名挂在固定 SLD 下，并与相同 certificate site backend 通信（来源：Figure 11）。

作者与 114DNS 合作，对 2025 年 3-5 月 passive DNS logs 使用从 50 个 SLD 提炼的正则模式，得到 8,358 个候选 signing sites；再通过探测和源代码归档过滤掉缺少 UDID collection 功能的站点，最终得到 3,359 个 active signing sites，关联 38 个 SLD（来源：正文，Section 4.1）。

### 4.2 Sampling Signing Tools

由于 passive DNS 发现的站点常缺少可识别 vendor 信息，且大规模购买存在伦理限制，作者采用采样策略。其从 3,359 个 active signing sites 的前端源码中提取 2,118 个 unique tool names；All-in-One Sign 与 Easy Sign 两个成熟产品合计占所有出现次数的 48.59%（来源：正文，Section 4.2）。作者最终购买/获取并逆向 12 个 signing tools，包括 All-in-One Sign 两个版本、Easy Sign 两个版本和 8 个 custom-branded tools。

### 4.3 Accessing Distributed Apps

signing tools 内置 repositories，以 URL 返回 JSON manifest，包含 app name、version、description、download link 等元数据（来源：Figure 9）。作者识别到 14 个 repositories，共 8,216 个 unofficial IPA entries，其中 2,660 个包含 direct download links。分发高度集中：`pan.iosr.cn` 单个域名托管 1,220 个 apps；共识别 43 个 hosting domains，其中 25/43 使用 Alist（来源：正文，Section 4.3）。受链接过期、网络不可达和付费解锁限制影响，作者最终下载 2,654 个 `.ipa` files。

## 5. Illicit Circulation of iOS Certificates

本节回答 RQ1，说明 individual developer certificates 如何通过 signing sites、certificate sites、resellers 与 end users 构成多层流通链条，并产生高利润。

### 5.1 Practices of Signing Sites

3,359 个 active signing sites 在 92 天内产生 75,371 次 DNS resolutions，平均每天 228.3 个 sites 和 1,508.2 次 resolutions；趋势显示站点稳定存在且持续扩展（来源：Figure 4）。同时存在长尾分布：52.5% 的站点查询少于 5 次，只有 90 个 domains 超过 100 次查询，最高的 `zero.xzin.top` 有 4,653 次 resolutions（来源：正文，Section 5.1；Figure 10）。

signing sites 要求用户安装 mobile configuration profile 以提取 UDID。源码分析显示 98.8% 的 download links 使用集中式格式，端点集中在 41 个 domains；这些 profiles 还收集 ICCID 和 IMEI，并上传到第三方服务器，且未向用户明确披露（来源：Figure 6；正文，Section 5.1）。97.7% 的 profiles 被签名并显示绿色 “Verified” 标签；83.7% 的 signing sites 还下载额外 `.mobileprovision` 文件以触发跳转 Settings、简化交互（来源：Figure 5；正文，Section 5.1）。

### 5.2 Certificate Sites as Central Hubs

作者从 2,454 个可观察的 signing sites 中恢复 certificate redemption endpoints，并识别出 28 个 certificate sites。少数 certificate sites 支撑大量下游 signing sites，例如 “Rainbow Site” (`ch.onxg.top`) 支撑 843 个 signing sites（来源：正文，Section 5.1；Figure 12）。

certificate sites 作为中心 backend：上游通过 Apple App Store Connect API 与 `.p8` authentication keys 自动生成 `.p12` certificates 和 provisioning profiles；下游向用户分发 credential，并用这些 certificates 预签名 dedicated signing tool。所有观察到的 certificate sites 均基于 FastAdmin，视觉和功能高度相似（来源：正文，Section 5.2）。

### 5.3 Profit Model

作者描述四层利润链：upstream suppliers 从真实用户购买 Apple Developer accounts；certificate sites 维护 `.p8` key pools 并出售账号或证书能力；signing sites 向下游提供 ready-to-use `.p12` certificates 和 provisioning profiles；social media resellers 面向用户销售 prepaid codes（来源：Figure 7）。

官方 individual developer account 年费为 $99，约 RMB 688。灰市中，新账号常以 RMB 900-1000 被回收，旧账号因不受当前设备绑定限制可卖更高；standard accounts 在 certificate sites 层可卖 RMB 2400-2800，旧 unrestricted accounts 最高约 RMB 7500。按 macOS 实践中可绑定约 200 台设备估算，每设备成本约 RMB 3.4，而终端用户无 warranty 服务常付 RMB 30-40，330-day warranty 服务常付 RMB 80-100，因此利润率约 900% 到 3,000%（来源：正文，Section 5.3）。

## 6. Demystifying iOS Signing Tools

本节回答 RQ2，分析 12 个 representative signing tools 的功能和签名实现。signing tools 是用户在 self-signing 链条中安装的第一个 unofficial app，也是后续签名和 app distribution 的基础。

### 6.1 Feature Integration

所有工具都整合三类核心功能：certificate management，用于导入/查看 signing credentials 及有效期；app repository，用于直接下载热门 unauthorized apps；visual signing interface，允许用户配置 app name、icon、bundle identifier、dynamic library injection/removal 等参数（来源：Figure 8）。与 fragmented ecosystems 中单独的 signing service 不同，这些工具把 code signing 与 app distribution 集成到同一界面，显著降低操作门槛。

### 6.2 Signing Method

作者发现所有工具都不调用 Apple 官方 `codesign` 或 Xcode，而是使用 unofficial implementations。8 个 custom-branded tools 中有 5 个共享 bundle name “HillMountPlatform”，且使用固定 bundle identifier 模式；所有 custom-branded tools 中都识别到 `zsign` function，说明它们依赖 open-source zsign。zsign 会模拟 Apple signing process，处理 Mach-O、构造 CMS signature，并伪造 entitlements，使任意 app 可用一个 valid provisioning profile 签名（来源：正文，Section 6.2）。

All-in-One Sign 与 Easy Sign 各有 regular 和 permanent 两类版本。regular 版本没有直接的 zsign function，但用 Objective-C 重实现类似流程。permanent 版本则利用 IOHIDFamily kernel vulnerability CVE-2022-46689 绕过 code signing verification，仅适用于 iOS ≤ 16.2；它可通过 vnode replacement hijack system apps，并用 KFD 技术伪装成系统 app，使 certificate 过期后仍可运行，并在 privileged runtime 中安装/执行 unsigned apps（来源：正文，Section 6.2）。

## 7. Distributed Apps in the Wild

本节回答 RQ3，分析 8,216 个 unauthorized app entries 与 2,654 个 downloaded IPA files，重点研究 app 类型、dylib-based modification 和安全风险。

### 7.1 Categories of Unauthorized Apps

作者先进行 name normalization，将非标准命名归一为 1,883 个 unique baseapps；其中 1,023 个 baseapps 对应多个 entries，WeChat、TikTok 等热门应用变体最多（来源：正文，Section 7.1；Table 4）。随后用 iTunes Search API 在 CN、US、KR、HK 四个区域验证 baseapp 是否存在于官方 App Store。

结果显示 1,498/1,883 个 baseapps，即 79.6%，匹配官方 App Store entries，属于 modified variants。它们以 Games、Utilities、Photo & Video 为主，三类合计占 59.6%。最常见修改是 VIP unlocking，占 40.9%，以及 ad removal，占 27.5%；另有 simplified interfaces、game cheats、location spoofing 等。还有 569 个 baseapps 在中国 App Store 不可用却被重新分发给中国用户，222 个原本付费的 baseapps 通过 cracked `.ipa` 免费流通（来源：正文，Section 7.1）。

另有 385 个 baseapps 未匹配 App Store，属于 independent apps，包括 self-developed tools、jailbreak utilities、adult/pirated streaming apps、delisted official apps 和 Android/Steam app 的 unofficial iOS ports（来源：正文，Section 7.1）。

### 7.2 Dylib-Based Modification Mechanism

作者将 downloaded IPA 与官方 counterparts 比较，发现修改主要通过额外 injected `.dylib` 实现。作者从 2,654 个 IPA files 中提取出 8,085 个 third-party dylibs，平均每个 app 3.05 个；这些 dylibs 对应 1,402 个 unique names（来源：正文，Section 7.2）。作者用 IDA Pro 和 radiff2 分析最常见 dylibs，并进一步分析 VIP unlocking 与 ad blocking 两类功能。

### 7.2.1 Dylibs for Environment Setup

最常见的环境类 dylibs 包括 `libsubstrate.dylib`、`libJailedShim.dylib`、`Tg@TrollStoreKios.dylib`。`libsubstrate.dylib` 来自 Cydia Substrate，用于在 non-jailbroken devices 上支持 hooking/code injection；`libJailedShim.dylib` 作为 compatibility shim，避免 Substrate、Substitute、LibHooker 缺失时崩溃；`Tg@TrollStoreKios.dylib` 通过 hook `NSFileManager`、`CKContainer` 等系统类伪造 container paths 并绕过 CloudKit 初始化。前五个常见 dylibs 中，`libsubstrate.dylib` 出现 1,217 次，`libJailedShim.dylib` 272 次，`Tg@TrollStoreKios.dylib` 196 次，`Store.dylib` 178 次，`Tg@TrollstoreMios.dylib` 113 次（来源：Table 5）。

### 7.2.2 Dylibs for VIP Unlocking

在 2,654 个 downloaded apps 中，442 个描述中明确且仅提到 VIP cracking（来源：正文，Section 7.2.2）。作者基于 theoretical saturation 随机分析 15 个 apps，识别三类技术：StoreKit Hooking，拦截 IAP transaction callback 并注入伪造的 `SKPaymentTransaction`；Local Check Hooking，hook `isVIP`、`hasActiveSubscription` 等函数或写入 `NSUserDefaults` 伪造会员状态；Network Response Hooking，hook `NSURLSession` 或 `NSJSONSerialization`，对 subscription/purchases 请求注入伪造响应（来源：正文，Section 7.2.2）。

### 7.2.3 Dylibs for Ad Blocking

145 个 downloaded samples 被修改为仅用于 ad blocking（来源：正文，Section 7.2.3）。作者分析 13 个 representative apps 后归纳三类方法：Network-Level Blocking，通过 hook `NSURLSession` 拦截广告 URL 或返回空响应；SDK-Level Interference，hook `loadAdDataWithCount`、`setAdManager`、`isSDKAd` 等广告 SDK 控制点；UI-Level Suppression，hook `UIAlertView`、`UIViewController`，或调整 `AVPlayer setRate`、缩小 ad views，使广告不可见（来源：正文，Section 7.2.3）。

### 7.3 Security and Privacy Risks

作者用 VirusTotal 扫描 8,085 个 extracted dylibs，仅 3 个被标记为 malicious，说明多数 injected components 不是传统恶意软件，而是为扩展功能而加入；但它们通过 hook app process、篡改 runtime memory、操纵 traffic、绕过 system controls，仍会削弱 app logic 与 iOS isolation（来源：正文，Section 7.3）。

作者以 WeChat variants 作为 case study：下载到 140 个 WeChat variants，去重后提取 175 个 dylibs，平均每个 variant 18.7 个 dylibs。WeChat dylibs 被分为 display enhancements、social features、comprehensive toolkits、plugin management、stability support 等类别；例如 `PKCWeChatTools.dylib` hook 132 个 functions，覆盖 message handling、UI rendering、settings、image processing、payment logic 等（来源：Table 3；正文，Section 7.3）。

风险包括三类。第一，Perform Unauthorized Behaviors：dylibs 可修改 wallet balances、spoof fitness data、fake location，或自动发送消息、扫码入群、调用 payment APIs。第二，Sensitive Data Access：dylibs 可访问 real-time messaging、WeChat IDs、contact lists，甚至如 `xnsp.dylib` 在触发 “TTS+” 关键字时将用户消息上传到外部 endpoint。第三，System Capability Exploitation：dylibs 可修改 `NSUserDefaults` 和未公开 flags 强制 WeChat 使用 native iOS camera interface，或启用 CallKit，使通话可从锁屏接听，并可能在后台维持摄像头/通话能力（来源：正文，Section 7.3）。

## 8. Discussion

作者认为 Ad Hoc self-signing market 已形成成熟产业，由 developer certificate resale、unofficial signing techniques 和 large-scale app distribution 支撑。

### 8.1 Mitigation Recommendations

作者提出三层缓解建议。iOS-Level：Apple 可缩短 Ad Hoc provisioning profiles 的有效期，例如从 1 年降至 3 个月，并加强对 individual developer accounts 的监管，对绑定黑名单 App IDs 的 provisioning profiles 标记和吊销（来源：正文，Section 8.1）。User-Level：社交媒体应加强对公开售卖关键词和 signing site domain patterns 的内容治理，因为作者观察到这些服务目前常无明显文本混淆地公开推广。Developer-Level：app developers 不应只依赖 client-side jailbreak detection；应将 VIP status、environment verification 等关键逻辑放到 server-side validation，并加入 runtime integrity checks 来检测 unexpected memory changes 和 dylib-based tampering（来源：正文，Section 8.1）。

### 8.2 Limitations

作者承认四类限制。第一，地理范围集中于中国 integrated self-signing services；其他地区存在 Applep12、CyPwn 等 fragmented services，但缺少统一平台。第二，signing sites 覆盖不可能完整，尤其可能遗漏自管 custom domains 和 direct API integration 的站点，但不影响 certificate circulation 的结构分析。第三，signing tools 只采样 12 个，但作者认为已覆盖主要工具类型并达到分析饱和。第四，distributed apps 数据限于 signing tools 内置仓库，且重点分析 dylib-based modifications；对 heavily obfuscated independent grayware apps 的系统分析留待未来工作（来源：正文，Section 8.2）。

## 9. Related work

相关工作分三类。第一是 iOS sideloading：已有研究分析 enterprise certificate abuse、Telegram underground app distribution、TestFlight/WebClip abuse，但未系统研究 Ad Hoc self-signing sideloading。第二是 jailbreak app ecosystem：越狱生态同样绕过 iOS 限制，但依赖 elevated privileges，与本文的 Ad Hoc certificate abuse 机制不同。第三是 Android third-party app distribution 与 repackaging：Android 第三方市场中 fake/cloned/repackaged apps 普遍存在，常通过重新打包、重签名、权限扩展和 virtualization frameworks 引入风险；这些现象为理解 iOS dylib injection 提供类比背景（来源：正文，Section 9）。

## 10. Conclusion

论文总结指出，Apple Ad Hoc provisioning 与 individual developer certificates 的滥用已形成 covert、integrated gray-market。作者首次系统分析该生态，揭示 multi-layered certificate circulation、基于 zsign/漏洞的 signing techniques、以及大量 modified apps 的分发。安全影响包括 unauthorized actions、sensitive data exfiltration 和 system capability exploitation。作者认为需要 Apple、app developers、social media platforms 与用户层面的联合干预，以抑制 unauthorized iOS distribution（来源：正文，Section 10）。