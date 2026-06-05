## 总体概括

这篇文章的大致领域是 TLS deployment security、application-layer protocol confusion 和 Internet-wide vulnerability measurement。它要解决的问题是：当同一应用协议同时支持 implicit TLS 和 opportunistic TLS/STARTTLS 时，TLS 握手本身虽然正确认证了证书和保护了记录层，但没有认证“连接到底是 implicit 还是 opportunistic 变体”，从而可能让客户端和服务器在 TLS 握手后对 application-layer state 产生不同理解。

研究动机是：许多早期明文同步协议，例如 HTTP/1.1、FTP、POP3、SMTP、IMAP、LDAP 等，后来通过两种方式加密：新端口上的 implicit TLS，或原端口上先明文再升级的 opportunistic TLS。作者发现二者共存时会形成新的 authentication weakness，即使 TLS 实现现代、标准合规、没有实现 bug，也可能被 MitM 利用。

作者提出的核心攻击是 **Opossum Attack**：MitM 将一端的 implicit TLS 连接转接到另一端的 opportunistic TLS 流程，或反过来转接，使双方完成同一个 TLS handshake，但在 handshake 之后对“谁先发送 application data”及已有明文前缀的理解不同，最终造成 application-layer desynchronization。对 HTTPS/RFC 2817 Upgrade，攻击者甚至可以让浏览器把攻击者选择的服务器响应误认为自己请求的响应（来源：Figure 1）。

重要成果包括：作者分析了 15 个支持 opportunistic TLS 的协议，其中 HTTP/1.1、FTP、LMTP、NNTP、POP3、SMTP 受 desynchronization 影响，IMAP 仅理论上受影响但因 tagged request-response 机制不能被同步协议意义上的 desynchronization（来源：Table 1）。在 HTTP 场景中，作者展示了 Resource Confusion、Session Fixation、Reflected XSS amplification 和 Apache-specific request body desynchronization 等利用方向（来源：Section 4）。Internet-wide scan 显示，HTTP 扫描覆盖 35 个端口、327,767,219 个响应 TCP SYN 的服务器，发现 36,788 个返回 HTTP 101、33,274 个显式给出 TLS Upgrade、20,121 个实际响应 TLS handshake；其中 5,872 个可提取有效域名里，2,268 个也支持 443 HTTPS，539 个证书也对 opportunistic TLS 主机有效，构成可利用下界（来源：Table 2；正文，Section 6.1）。FTP、IMAP、POP3、SMTP 的扫描还发现超过 300 万个 host 同时支持 implicit 与 opportunistic TLS 且证书 hostname 匹配，处于 Opossum attack susceptible 状态（来源：Table 3）。

## 1. Introduction

文章首先回顾早期 Internet 协议的同步明文设计：HTTP/1.0/1.1、FTP、POP3、SMTP、LDAP 等协议没有给 request-response pair 加唯一标识，依赖 TCP 顺序和“请求按顺序得到响应”的应用层假设。TLS 通常通过两种方式加入这些协议：implicit TLS 在连接开始即握手，例如 HTTPS/443；opportunistic TLS 则先用明文应用协议，再通过 STARTTLS 或 Upgrade 之类命令切换到 TLS。

作者指出，已有研究主要关注 opportunistic TLS downgrade 或实现 bug，而本文的弱点更根本：如果一个 peer 同时支持 implicit TLS 和 opportunistic TLS，即使只有客户端或只有服务器支持两种模式，MitM 也可能让 TLS 握手成功，却让双方在应用层使用“同一协议的不同 TLS invocation variant”。这破坏 TLS channel integrity 对应用数据交换语义的保证。

文章用 HTTPS 示例说明攻击：浏览器想通过 implicit TLS 访问 `/cat`，攻击者先向服务器明文发送带 `Upgrade: TLS/1.0` 的 `/dog` 请求，然后把浏览器的 ClientHello 隧道转发到这个 upgraded connection 中。TLS handshake 后，服务器发送 `/dog` 的响应，浏览器将其误认为 `/cat` 的响应（来源：Figure 1）。作者进一步列出 HTTPS 下的四类攻击效果：Resource Confusion、Session Fixation、Reflected XSS、Software-Specific Issues。

## 2. Background

### 2.1 HTTP

HTTP 最初是明文协议，消息头和 payload 都以 plaintext ASCII 传输，因此天然容易被中间人观察和修改。Web 场景下，浏览器通过 Same-Origin Policy 限制 JavaScript 能访问的资源范围，origin 由 protocol、port、domain 组成；但如果攻击者能让恶意 JavaScript 进入可信站点上下文，就可能形成 XSS，窃取 session token、cookie 或其他敏感信息。

HTTPS 是 HTTP over implicit TLS 的常见部署形态，通常使用 443 端口。RFC 2817 定义了 HTTP/1.1 中的 Upgrade-to-TLS 机制：客户端在明文 HTTP request 中加入 `Upgrade: TLS/version`，服务器接受时返回 `101 Switching Protocols` 和相应 Upgrade header，随后客户端在同一 TCP 连接上启动 TLS handshake，握手后服务器发送原始请求的响应（来源：Figure 2）。作者强调，该机制本来只提供 opportunistic encryption，主动 MitM 可移除 Upgrade header 或充当 translator；此外它未被主流浏览器采用，但被 IPP、XCAP 和 DHCPv6 network boot 等场景采纳。

### 2.2 Protocol Negotiation

TLS 的 ALPN extension 允许客户端在 ClientHello 中声明握手后愿意使用的 application-layer protocol，服务器在 ServerHello 中选择一个协议。ALPACA attack 利用 TLS 不认证 IP/port/web origin 的问题，将一个服务的 TLS 流量转发到同证书覆盖的另一个服务，从而造成 protocol confusion；RFC 9325 后来建议严格验证 ALPN 和 SNI。

本文的问题是 ALPN 无法区分同一协议的 implicit TLS variant 与 opportunistic TLS variant。两者可能使用相同 ALPN identifier，但握手后应用层状态不同。严格 ALPN 验证只能保证双方说“HTTP”或“SMTP”，不能保证双方同意“这是从连接开始就 TLS 的 HTTP”还是“这是明文 Upgrade 后的 HTTP”。

## 3. Opossum Attack

### 3.1 Model

攻击者模型是 pure MitM：攻击者能在 TCP 层读取、延迟、删除、修改、注入和重排数据，但不能破解 TLS cryptographic primitives。攻击不依赖软件实现 bug，客户端和服务器都可以是标准合规实现；攻击也不依赖特定 TLS 版本，并且在 client authentication 启用时仍可成立（来源：正文，Section 3.1）。

核心 authentication weakness 是：TLS 证书和握手没有绑定完整 web origin，也没有表达客户端想连接的是 implicit 还是 opportunistic variant。ALPACA 的修复思路是严格 ALPN/SNI，但 Opossum 中双方可能使用同一 ALPN string，因此服务器无法通过现有 ALPN 识别“同一应用协议的不同 TLS 集成方式”。

### 3.2 Attack Scenarios

作者定义两个场景。

**Implicit-to-Opportunistic (I2O)**：客户端发起 implicit TLS，MitM 延迟 ClientHello，先与服务器明文端口协商 opportunistic TLS，然后把 ClientHello 转发过去。握手后，客户端认为自己应先发 application request；服务器则认为之前已有 Upgrade request，握手后应先发送该 request 的 response。攻击者可延迟/阻断后续消息，让客户端把服务器的 `MSG1` 解释成自己 `REQ1` 的响应，进而持续错位（来源：Figure 3）。在本文分析的协议中，HTTP 属于这个类别。

**Opportunistic-to-Implicit (O2I)**：客户端先进行 opportunistic TLS 协商，MitM 把 TLS handshake 转发到 implicit TLS server。握手后，服务器以为是普通 implicit connection，先发送 welcome/banner；客户端则以为 Upgrade 已完成并发送自己的第一条命令。客户端可能把服务器 banner 误认为第一条命令的响应（来源：Figure 4）。FTP、LMTP、NNTP、POP3、SMTP 属于此类（来源：Table 1）。

### 3.3 Applicability

作者调查同步协议是否同时支持 implicit TLS 与 opportunistic TLS，以及两种模式下 TLS handshake 后第一条 application data 的方向是否不同。Table 1 总结了 15 个协议：FTP、HTTP/1.1、LMTP、NNTP、POP3、SMTP 被判定为 affected；IMAP technically affected，但因为 IMAP request-response 使用 tag 匹配，不依赖同步顺序，因此不能形成同样的 desynchronization；IRC、LDAP、Managed Sieve、PostgreSQL、RDP 因两种模式握手后消息方向一致而不受影响；MySQL、NBD、XMPP 只支持 opportunistic TLS，因此默认不构成同类混淆（来源：Table 1）。

作者为 7 个 selected susceptible protocols 做了 PoC 验证，确认双方在 TLS handshake 后确实都会试图先发送消息；HTTP/1.1 进一步发展出实际 exploit，其余协议主要证明 desynchronization capability（来源：正文，Section 3.3）。

## 4. HTTPS Desynchronization with Upgrade Headers

HTTP/1.1 是同步协议，implicit HTTPS 中 handshake 后由客户端先发送 HTTP request；但 RFC 2817 opportunistic Upgrade 中，服务器在 handshake 后发送对最初 Upgrade request 的 response。因此 HTTP 与 I2O 场景完全匹配。攻击者只需向服务器明文发送带 `Upgrade: TLS/1.0` 的请求，再把浏览器的 ClientHello 转发进去，不需要浏览器支持 opportunistic TLS（来源：Section 4；Figure 1）。

### 4.1 Man-in-the-Browser (MitB)

对部分 HTTP exploit，作者额外采用 Man-in-the-Browser (MitB) 模型，即攻击者能在目标网站 scope 之外执行 JavaScript，例如诱导用户访问 attacker-controlled site。这个模型常用于 TLS attack 分析，用于触发浏览器跨站 form submission、subresource request 等行为（来源：正文，Section 4.1）。

### 4.2 Software Supporting Opportunistic HTTP

作者手工搜索支持 opportunistic HTTP 的软件，包括 GitHub repository、项目文档和 HTTP scan 中的 Server header。发现的实现包括 Apache HTTP Server、CUPS/IPP 相关打印组件、PAPPL 及其衍生 printer applications、Apache HttpClient 5、Icecast/Libshout、Cyrus IMAP 的 httpd 等（来源：正文，Section 4.2）。

Apache 从 2.1 版本起支持 opportunistic HTTP，需要配置 `SSLEngine optional`。作者指出 Apache 对带 non-zero `Content-Length` 的 Upgrade request 行为与 RFC 2817 不一致：RFC 2817 期望整个 initial request 明文发送，而 Apache 期望 header 明文、body 在 TLS 后发送。这一差异导致更强的 request body desynchronization（来源：正文，Section 4.2；Figure 5）。CUPS 总是支持 IPP 的 opportunistic 和 implicit TLS，且二者都不能禁用；CUPS 会忽略 Upgrade request 中其他 HTTP headers，包括 Content-Length（来源：正文，Section 4.2）。

### 4.3 Impact Analysis

作者将 Opossum 的 HTTP 影响类比 TLS Renegotiation attack：Renegotiation 可注入任意 prefix，而 Opossum 不能注入任意 prefix，只能以完整 HTTP request 作为 prefix，因此较弱；但仍可支持多种实际攻击（来源：正文，Section 4.3）。

#### 4.3.1 Resource Confusion

Resource Confusion 的目标是在应用层混淆用户获得的资源。攻击者可以让浏览器请求 `/cat` 时收到服务器对攻击者请求 `/dog` 的响应；实际场景中，可替换同一服务器上的图片、可执行文件下载或 JavaScript source file。替换安全相关 JS library，例如 DOMPurify，也可能产生二次安全影响（来源：Figure 1；正文，Section 4.3.1）。作者实现了 Apache 上的 cat-dog PoC：浏览器请求 `cat.html` 时收到 `dog.html`（来源：正文，Section 4.3.1）。

#### 4.3.2 Session Fixation

Session Fixation 利用攻击者在第一条请求中以自己凭证登录，让服务器返回攻击者 session 的 cookie，浏览器接收并存储该 cookie，后续连接就会带着攻击者 session。作者在 CUPS 上实现 PoC，利用 Opossum 强制客户端写入指定 anti-CSRF cookie，从而支持对 CUPS admin interface 的 CSRF attack（来源：正文，Section 4.3.2）。

#### 4.3.3 Reflected-XSS

Opossum 可放大 Reflected-XSS 攻击面。传统 Reflected-XSS 通常依赖用户点击带 payload 的 GET link，攻击者难以控制 method 和 header；Opossum 中攻击者可控制第一条 Upgrade request，因此能触发需要 POST 或特殊 HTTP header 的 reflected vulnerability。作者的 PoC 利用 Apache 支持的 HTTP Range header，从响应中提取被注释掉的 script tag，形成 XSS；多 range request 理论上可拼接更复杂内容，但 Apache 会设置 `multipart/byteranges`，现代浏览器会下载而不是渲染（来源：正文，Section 4.3.3）。

### 4.4 Software-Specific Issues

Apache 的 request body 行为使攻击进一步接近 HTTP request smuggling。攻击者在 Upgrade request 中设置 Content-Length；TLS handshake 后，Apache 会把 victim implicit HTTPS request 的 HTTP body 解释为攻击者 Upgrade request 的 POST body，而剩余数据可能被解释成后续 HTTP request。MitB 能控制 victim request body，从而构造一个新的 HTTP request header，继续让下一条 victim request 作为 body 被带入攻击者可访问位置（来源：Figure 5）。

作者的 Apache PoC 假设目标应用使用带 `HttpOnly` 和 `Secure` flag 的 cookie，并提供攻击者可读取的 POST comment 功能。攻击者诱导浏览器向目标站点发起 cross-site HTTPS POST；随后浏览器自动发起 same-origin favicon request，该请求携带所有 cookie，包括现代 cookie 限制下仍会发送的 cookie。由于 desynchronization，该 raw favicon request 被当作攻击者 session 下的 comment body，泄露 cookie（来源：Figure 5；正文，Section 4.4）。PoC 中作者需要给 Request 1 加 padding，使第一个 TLS record 达到 214 bytes 并包含完整请求，然后 MitM split/delay 每个 TLS record 以让 Apache 正确响应第一条请求（来源：正文，Section 4.4）。

## 5. Opossum Attack on Protocols Beyond HTTP

作者说明，只要同步协议同时支持 implicit TLS 和 opportunistic TLS，并且 handshake 后第一条 application data 的方向不同，就可能受 Opossum 影响。非 HTTP 协议的实际 exploitability 通常更低，因为没有通用 MitB 能力，且攻击者往往只能注入或错位 banner/status message，而不能像 HTTP 那样选择完整 request 并让 victim 接收对应 response（来源：正文，Section 5）。

Table 1 显示，除 HTTP 外，FTP、LMTP、NNTP、POP3、SMTP 可发生 O2I desynchronization；IMAP 只存在 prefix injection 式理论问题，但不能同步错位（来源：Table 1）。

### 5.1 Additionally Affected Protocols

FTP 同时支持 opportunistic TLS，implicit TLS 虽未正式 RFC 标准化但常见实现支持。implicit TLS 中服务器先发 banner，opportunistic TLS 中客户端 handshake 后先发命令；O2I 攻击会让客户端把 FTP banner 的 `220` response code 作为第一条命令的响应，后续行为依赖客户端实现（来源：正文，Section 5.1；Figure 6）。

SMTP 支持 opportunistic 与 implicit TLS。implicit TLS handshake 后服务器发送 `220` banner，opportunistic TLS handshake 后服务器等待客户端命令，因此 O2I 可把 implicit server banner 转发为 opportunistic client 第一条请求的响应（来源：正文，Section 5.1）。POP3、LMTP、NNTP 在 Opossum 行为上与 SMTP 类似，均属于 O2I 场景（来源：正文，Section 5.1；Table 1）。

IMAP 同时支持两种 TLS，但不是同步协议；它用客户端选择的 tag 匹配 request-response，因此只能让 banner 作为 untagged response 注入 channel，不能形成持续 desynchronization（来源：正文，Section 5.1）。

### 5.2 Protocols Not Affected

作者将不受影响协议分为两类：只支持 opportunistic TLS，或 implicit/opportunistic 两种模式在 TLS handshake 后应用层行为一致。MySQL、NBD、XMPP 默认只支持 opportunistic TLS，因此不会与 implicit endpoint 混淆；但若部署者用 transparent TLS proxy 人为提供 implicit TLS，MySQL 和 NBD 也可能产生类似 confusion（来源：正文，Section 5.2）。

PostgreSQL、LDAP、RDP、IRC 在 TLS handshake 前后都由客户端先发送第一条应用消息，因此不会因消息方向差异产生 desynchronization。Managed Sieve 则在两种模式下均由服务器先发消息，也不会产生 desynchronization（来源：正文，Section 5.2）。

## 6. Large-Scale Internet Study

作者进行 Internet-wide scan 来估计 Opossum 的实际暴露面。HTTP 场景中，由于 opportunistic TLS 可能部署在非标准端口，作者选择 Shodan 中 “HTTP” 命中超过 100 万的 31 个端口，并基于相关 RFC 额外加入 4 个端口，共扫描 35 个端口。每个端口先用 ZMap 做 TCP-SYN scan，再用 ZGrab2 发送带 Upgrade header 的 HTTP request；由于可能存在协商差异，作者针对每个 TLS version 分别发送 Upgrade request（来源：正文，Section 6）。

### 6.1 HTTP Results

HTTP 扫描共评估 327,767,219 个响应 TCP SYN 的服务器。结果中，36,788 个返回 HTTP 101，33,274 个在 Upgrade header 中明确声明 TLS，20,121 个在 Upgrade 后实际响应 ServerHello 或 Alert，即表现出真正支持 opportunistic TLS（来源：Table 2）。端口 631 最突出：3,218,160 个 SYN 响应中，19,006 个返回 HTTP 101、18,666 个声明 TLS Upgrade、16,618 个实际 speaks TLS；端口 80 则有 54,546,240 个 SYN 响应、4,168 个 HTTP 101、3,185 个 TLS Upgrade、2,399 个 speaks TLS（来源：Table 2）。

为估算 HTTPS exploitable 下界，作者从 opportunistic TLS 服务器的 X.509 certificate 提取 domain name。可提取 5,872 个有效 domain，其中 2,268 个也在 443 端口支持 implicit TLS，539 个的 HTTPS certificate 对提供 opportunistic TLS 的 web server 也有效，因此构成 Opossum HTTPS attack 的可利用场景（来源：正文，Section 6.1）。

作者还观察到 2,556 个返回 HTTP 101 的服务器没有继续 TLS handshake，而是返回 SSH banner 或 SSH Key Exchange Init，占 HTTP 101 响应的 6.9%（来源：正文，Section 6.1）。另有 3,477 个服务器即使 HTTP 101 响应中没有 TLS Upgrade header，也仍然支持 TLS handshake（来源：正文，Section 6.1）。Server header 分析中，可见 Apache、CUPS、IPP、PAPPL、Icecast 等软件家族（来源：正文，Section 6.1）。

### 6.2 Results for FTP, IMAP, POP3, and SMTP

作者还扫描 FTP、IMAP、POP3、SMTP 的 implicit 与 opportunistic TLS 端口。FTP 扫描端口为 990 和 21，IMAP 为 993 和 143，POP3 为 995 和 110，SMTP 为 465 和 587（来源：Table 3）。结果显示：FTP 有 115,799 个 implicit TLS host、2,083,439 个 opportunistic TLS host、219,200 个 susceptible host；IMAP 有 1,778,397 个 implicit、1,679,746 个 opportunistic、1,473,974 个 susceptible；POP3 有 1,493,423 个 implicit、1,327,032 个 opportunistic、1,139,443 个 susceptible；SMTP 有 969,709 个 implicit、420,927 个 opportunistic、243,153 个 susceptible（来源：Table 3）。

总体上，IMAP 和 POP3 的 susceptible host 数量很高，SMTP 较少；FTP 的 opportunistic TLS 占优，但 implicit TLS 缺少正式标准，限制了攻击面。四个协议的 susceptible host 合计为 3,075,770，说明 non-HTTP 协议层面 Opossum 条件在 Internet 上仍然广泛存在（来源：Table 3）。

## 7. Mitigation

作者认为 Opossum 的根本原因与 ALPACA 相同：TLS authentication 没有认证完整 endpoint/application intent。严格 ALPN 验证不能修复 Opossum，因为 implicit TLS 和 opportunistic TLS 变体通常使用同一 ALPN identifier。理论上，可为 opportunistic variant 引入专用 ALPN string，并要求客户端和服务器严格验证，从而区分两种应用层协议；但这需要部署新扩展或新 ALPN string，现实中推广缓慢（来源：正文，Section 7）。

作者更推荐弃用 opportunistic TLS，转向 implicit TLS。对 HTTP，作者认为 RFC 2817 HTTP-to-TLS Upgrade 已是现代 HTTP 生态中的边缘功能，且实际 HTTPS 受影响服务器数量较小，因此最合理的修复是废弃该功能。对 FTP、MySQL、NBD、XMPP 等缺少正式 implicit TLS 标准或默认只支持 opportunistic TLS 的协议，可能需要标准化工作配合（来源：正文，Section 7）。

## 8. Related Work

文章将 Opossum 放在 opportunistic security、ALPACA、STARTTLS implementation attacks、TLS Renegotiation attack、HTTP request smuggling 和 channel security formalization 的背景中。RFC 7435 讨论 Opportunistic Security，但未考虑 opportunistic variant 会削弱 implicit variant 的情况。Poddebniak et al. 研究了 SMTP、POP3、IMAP 中 STARTTLS 实现 bug 导致的 plaintext injection；Opossum 则不依赖实现 bug，而是利用标准合规流程中的 authentication gap（来源：正文，Section 8）。

与 TLS Renegotiation attack 相比，Opossum 不能注入任意 prefix，只能注入完整 HTTP request，因此能力较弱；但在 HTTP Upgrade 和 Apache 特定行为下仍可产生严重 desynchronization。与 HTTP request smuggling 相比，Opossum 的 desynchronization 不是来自 front-end/back-end 对 Content-Length 或 Transfer-Encoding 的解析差异，而是来自 implicit/opportunistic TLS 状态混淆（来源：正文，Section 8）。

## 9. Conclusions

作者总结，opportunistic TLS 与 implicit TLS 并存会在多个应用协议中造成 desynchronization vulnerability，包括 HTTP/1.1、FTP、IMAP、SMTP、LMTP、NNTP、POP3。HTTP/1.1 场景最严重，因为攻击者可控制 Upgrade request 并让浏览器接收对应响应；即使浏览器本身不支持 HTTP opportunistic TLS，攻击仍可攻击 HTTPS 连接（来源：正文，Section 9）。

Internet scan 表明，HTTPS 直接可利用服务器数量相对较小，但 FTP 和 email 相关协议中 susceptible host 数量很大。作者主张社区应主动废弃 opportunistic TLS，并避免让 opportunistic security 机制干扰协议的 strict/implicit secure variant（来源：正文，Section 9）。

## Open Science

作者发布了 HTTPS exploit PoC、其他 susceptible protocols 的 PoC，以及支持 opportunistic HTTP 的软件 Dockerfiles；artifact 地址为 Zenodo DOI `10.5281/zenodo.17855525`（来源：正文，Open Science）。

## Ethical Considerations

作者说明扫描只使用标准、格式正确的协议消息，不执行 exploit，并限制每个 host 的连接数量；扫描遵循 Durumeric et al. 的 Internet-wide scanning 规则，设置 rDNS 和说明网站，并提供 opt-out。漏洞披露方面，作者向本地 CERT、IETF 以及可识别具体 exploit 的软件产品方进行了 responsible disclosure；披露后 Cyrus IMAP 将默认改为 implicit TLS，Apache2 移除了 RFC 2817 支持（来源：正文，Ethical Considerations）。

## Appendix A. Opossum Attack on FTPS

附录用 FTPS 示例展示 O2I 场景：FTP client 先接收攻击者伪造的 `220 [Banner]`，发送 `AUTH TLS`，收到 `234 AUTH TLS successful` 后启动 ClientHello；MitM 将 TLS handshake 转发给 implicit FTPS server。握手后，client 发送第一条 command，而 implicit FTPS server 发送自己的 `220 [Banner]`，client 可能将该 banner 当作 command response（来源：Figure 6）。

## Appendix B. Proof-of-Concept Evaluation

作者在本地部署 client/server 验证 susceptible protocols 的 implicit 与 opportunistic TLS 描述。SMTP、POP3、IMAP 使用 Apache James server，LMTP 使用 Dovecot server，FTP 使用 ProFTPD server；客户端侧用 Python script 调用对应官方 Python module 建立连接，确认可观察到描述的 desynchronization 行为（来源：正文，Appendix B）。