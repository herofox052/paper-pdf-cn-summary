## 总体概括

这篇工作研究的是 WebRTC/DTLS-SRTP 生态的实际安全性，核心问题是：在真实部署里，DTLS 连接是否按预期完成认证，浏览器和媒体服务器是否真的安全。作者提出了黑盒、MitM 位置的自动化测试框架 DMS，系统评估了 24 个服务提供商的 33 个媒体服务器实现，并补充检查了 5 个浏览器的 WebRTC API 行为。结果显示，生态里 DTLS 1.2 几乎无处不在，但 19 个实现存在 DTLS 层认证绕过，其中 9 个还能进一步被证明可直接泄露媒体数据；作者还用 Webex 做了可行的 PoC 抓取通话音频（来源：Abstract，Section 10）。

## 1. Introduction

作者指出，WebRTC 把 HTTP、TLS、SDP、ICE、STUN、TURN、DTLS、SRTP、SCTP 等多种协议拼在一起，灵活但极难系统审计。以往研究更多盯着 signaling 或“恶意 signaling server”，但对 DTLS 层的真实部署和实现缺陷关注不足。本文围绕两个问题展开：RQ1 是当前 DTLS-SRTP 生态使用了哪些算法和配置，RQ2 是这些部署在 DTLS 层是否真的正确完成了认证。为此，作者做了 DMS、设计了一组认证测试，并在浏览器、桌面端、移动端和 Web 应用上做了大规模实测（来源：Introduction）。

## 2. Background

### 2.1 DTLS-SRTP

DTLS-SRTP 用 DTLS 负责密钥交换，再把导出的密钥用于 SRTP/SRTCP 保护音视频和控制流。双方通常使用自签名证书，通过 SDP 交换证书指纹；握手完成后，DTLS 产生的主密钥再派生出媒体通道所需的对称密钥（来源：Section 2.1）。

### 2.2 WebRTC

WebRTC 是浏览器里的实时通信协议族，规范由 IETF 和 W3C 共同推进。典型通话经历 signaling、连接建立、密钥交换和 media 四个阶段，通常还要借助 ICE/STUN/TURN 绕过 NAT 和防火墙；实际产品里，视频会议和聊天服务大多都依赖它（来源：Section 2.2）。

#### 2.2.1 WebRTC Connection Establishment

这一小节用 Figure 1 概括了连接流程：先通过 signaling 交换 SDP 和候选地址，再建立网络连通性，随后完成 DTLS 握手和证书指纹匹配，最后导出 SRTP/SCTP 所需密钥进入媒体阶段（来源：Figure 1）。

### 2.3 TLS-Attacker

TLS-Attacker 是开源的 TLS/DTLS 分析框架，支持生成任意协议流并在运行时修改消息结构。作者把它作为 DMS 的底层组件，并扩展了对 STUN/TURN 的支持（来源：Section 2.3）。

## 3. DMS: Testing DTLS-SRTP

### 3.1 System Tests for DTLS-SRTP

DMS 以纯黑盒方式工作，只要求处于 MitM 位置，不需要向目标系统安装证书或私钥。Figure 2 展示了它的四层结构：Booter 负责启动/停止目标应用，PCAP4J 负责 UDP 流量过滤，TLS-Attacker 执行具体探针，jitsi-srtp 负责解密可验证的媒体流，最后生成报告。它还会对 ClientHello、ServerHello 和证书消息做指纹化，区分不同端点行为（来源：Figure 2）。

### 3.2 Limitations

作者明确了两个局限：一是工具不截获 TCP 流量，因此一旦连接回退到 TCP ICE candidate，分析就会失效；二是不支持 TURN channel，只能覆盖依赖 STUN SendIndication/DataIndication 的场景，无法分析完全依赖 TURN channel 的应用（来源：Section 3.2）。

## 4. Implemented Tests

### 4.1 Property Tests

为了回答 RQ1，作者设计了属性测试来探查 DTLS 版本、cipher suite、signature/hash algorithm、named group、SRTP protection profile 和证书结构等配置。测试是按 probe 组织的，必要时会通过多轮连接把支持项逐个筛出来（来源：Section 4.1）。

### 4.2 Authentication Bypasses

为了回答 RQ2，作者设计了 19 个 DTLS 认证测试，重点覆盖 Certificate Requested、Authentication Required、Identity Check、Incorrect Trust Store、Signature Verified、No Flow Bypass 和 Public Key Protected 等场景。它们分别检查：服务端是否要求客户端证书、是否接受空证书、是否真比对 SDP 里约定的指纹、是否错误依赖 OS trust store、是否验证签名、是否能被乱序消息绕过，以及握手公钥是否能被未保护地覆盖（来源：Section 4.2）。

### 4.3 Exploitability Tests

作者进一步设计了可利用性测试，用来区分“握手层绕过”与“真实可泄露媒体”。如果握手成功后能直接收到并解密媒体，就判定该绕过可利用；若应用还依赖延迟认证、应用层状态信号或自定义加密，则可能只停留在不可利用的层面（来源：Section 4.3）。

## 5. Server Evaluation

### 5.1 General Properties

Table 1 显示，DTLS 1.2 在所有被测实现中都可用，而 DTLS 1.0 只出现在 Adobe Connect，DTLS 1.3 在实验时几乎不存在，Firefox 137 的缺失还被作者归为一个 bug（来源：Table 1，正文 Section 5.1）。cipher suite 方面，所有实现都支持前向安全和 AEAD，弱的 EXPORT/NULL 套件基本没看到；SRTP 侧所有浏览器都支持 `SRTP_AES128_CM_HMAC_SHA1_80`，Firefox 还额外支持 `SRTP_AES128_CM_HMAC_SHA1_32`（来源：Table 1）。证书分析上，绝大多数应用使用 RSA 2048 或 ECDSA P-256，Vonage 用了 1024-bit RSA，Zoho 甚至用了 512-bit RSA，Discord 还出现了过期证书；不少远端应用复用了同一张证书，局部应用则倾向于每次生成新证书（来源：正文，Section 5.1）。

### 5.2 Authentication Bypasses

Table 2 汇总了认证测试结果：在 33 个被测媒体服务器实现中，有 19 个在 DTLS 层存在认证绕过，其中 9 个被确认可进一步泄露媒体或加密元数据（来源：Abstract，Table 2）。代表性问题包括：Webex 允许空证书完成握手并最终可收听通话音频；Zoho 接受任意客户端证书，且作者用 512-bit RSA 证书结合 `cado-nfs` 在 4.5 小时内恢复私钥；Steam、Vonage、RingCentral 直接在绕过后发送 RTP；Discord、Zoom、Teams、BigBlueButton/FreeSWITCH 等也暴露出缺失身份校验或客户端认证缺失的问题，但其中一些被厂商随后修复，或被解释为应用层自定义认证、延迟认证或其它非标准信道（来源：Section 5.2，Table 2）。作者还明确没有观察到对 OS trust store 的真正依赖，也没有复现 Flow Bypass、Missing Signature Verification 或 Missing Public Key Protection 这几类测试通过的情况（来源：Section 5.2）。

### 5.3 Non-Security Bugs

作者在测试中还发现了一些非安全但影响体验的实现问题。比如 Discord 的服务器只在初始包里发半个 ServerHello flight，必须等重传才能完成握手；另有 5 个应用启用了 DTLS DoS cookie 机制，但在 Webex 里 cookie 被硬编码成 `session id`，基本失去意义；一些应用即使在握手后终止连接，ICE candidate pair 仍然活着，继续返回 STUN Binding Success（来源：Section 5.3）。

## 6. Proof-of-Concept Exploit

作者为 Webex 做了 PoC：攻击者在受害者建立通话时，以空证书和自选公钥完成 DTLS 握手，再借助 Webex 的 Multistreaming 协议请求会议媒体，随后即可解密并收听音频。PoC 证明了 DTLS 层的认证绕过可以落到真实的媒体窃听上，尽管大约 30 秒后攻击连接会被踢掉（来源：Section 6）。

## 7. Browser API Evaluation

Table 3 评估了 `generateCertificate()` 和浏览器对弱证书的接受度。Chrome、Safari、Edge、Firefox、Opera 的行为大体一致，但 Firefox 支持的 ECDSA 曲线更多，且允许生成 `e = 3` 的 RSA 公钥；其它浏览器的最小 RSA 公钥指数都更保守（来源：Table 3）。更重要的是，所有被测浏览器都会接受媒体服务器提供的 512-bit RSA 证书，而不会拒绝；与此同时，`generateCertificate()` 生成的 ECDSA 证书总是使用 SHA-256，不随参数变化（来源：Table 3，正文 Section 7）。作者还指出，所有浏览器都允许 SDP munging，而只有 Firefox 允许更改 SDP 中的 certificate fingerprint。

## 8. Discussion

作者提出一个直接的硬化建议：把 DTLS 服务器端已有的 optional/required 认证语义延伸到客户端。也就是说，如果客户端要求强认证，但服务器没有请求客户端认证，客户端应主动中止连接，而不是默认接受（来源：Section 8）。他们还讨论了 DTLS-SRTP 相比旧的 SDES-SRTP 的得失：DTLS-SRTP 比直接在 SDP 里传密钥更能防“诚实但好奇”的 signaling server，但它把整套 X.509/DTLS 技术栈都引进来了，增加了两次 RTT 和大量复杂度；作者认为，长期看这类复杂设计会显著抬高分析和实现成本，甚至可以考虑更直接的密钥交换或未来的 RTP over QUIC 方案（来源：Section 8）。

## 9. Related Work

相关工作主要分三类：一类研究 WebRTC 的安全架构和 MitM 风险，强调 fingerprint 必须通过可信 signaling 校验；一类研究 RTC/VoIP 协议本身的密钥建立和认证；还有一类是会议系统和 DTLS 实现缺陷分析。作者指出，现有工作很少真正覆盖媒体服务器这一层的真实部署状态，这正是本文补上的空白（来源：Section 9）。

## 10. Conclusion

本文给出 DMS 这一首个面向 WebRTC/DTLS-SRTP 的黑盒测试平台，并据此系统性评估了 24 个服务提供商、33 个媒体服务器实现和 5 个浏览器（来源：Section 10）。结论很明确：RQ1 上，生态已经基本统一在 DTLS 1.2 和现代 AEAD/forward-secure 配置上；RQ2 上，服务器端仍然存在严重的认证绕过，19 个实现有漏洞、9 个可被证明泄露媒体。浏览器本身并未直接暴露同类绕过，但它们对弱 RSA 证书和 SDP munging 的宽容，说明整个生态仍有不少加固空间（来源：Section 10）。

## Ethical Considerations

作者只操作自己的连接和凭据，不访问其他用户数据，测试频率也被限制到每几秒一次，总量大约不到 500 个短连接；在可协调披露或 bug bounty 范围内，他们按流程向厂商报告并复测修复。全文强调的 PoC 只用于作者自己发起的会议，没有越界访问他人内容（来源：Ethical Considerations）。

## Open Science

作者公开了 DMS、评估结果、所有测试的 PCAP、文本报告、Chromium 补丁、浏览器侧测试脚本，以及 Webex PoC 视频，并给出了可复现浏览器 API 和 512-bit RSA 测试的材料（来源：Open Science）。

## Appendix A. Evaluation Setup

评估环境由分析主机、局域网目标设备/VM 和流量转发链路组成；移动端通过分析主机的 Wi-Fi hotspot 接入，桌面和浏览器应用在 VM 中运行。所有 Web 应用 DTLS 测试在 Chrome 123 上完成，DTLS 消息超时为 300 ms；失败时最多重试 5 次。最终评估总共执行了大约 17,000 次通话，很多应用只能手工或半自动触发，因为 Selenium 脚本会受站点随机行为干扰。除非另有说明，测试都在 2025 年 7 月完成（来源：Appendix A）。