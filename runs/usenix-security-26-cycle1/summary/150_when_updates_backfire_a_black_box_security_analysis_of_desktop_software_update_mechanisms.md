## 总体概括

这篇文章的大致领域是 desktop software update security，关注闭源桌面软件在自动更新流程中的 black-box 安全分析。它要解决的问题是：桌面软件更新机制本应用于分发安全补丁，但如果 update manifest、payload、TLS/certificate validation、archive extraction 或 rollback 检查不完整，更新通道本身会变成 MitM 攻击入口。

研究动机来自现实中的更新链攻击事件，例如 NotPetya、ShadowHammer 和 SolarWinds，同时既有研究更多集中在 IoT、automotive 或 firmware update，缺少针对 closed-source desktop software update logic 的系统化 black-box 测试方法（来源：正文，Section 1）。作者提出 UpdSight，一个 semi-automated black-box framework，通过模拟 realistic MitM attacks，触发真实 updater、劫持 DNS/traffic、篡改 manifest/payload，并用行为监控确认 exploitability。

核心成果是：作者用 UpdSight 测试 85 个流行 Windows desktop applications，发现 22 个 exploitable vulnerabilities，覆盖 downgrade、manifest manipulation、installer hijack、path traversal 等类型；其中 16 个被 vendors 确认，9 个已修复，影响 8 个软件产品的漏洞获得 5 个 CVE identifiers（来源：Abstract；正文，Section 5.4；Table 4）。这些结果说明 unsigned manifests、weak rollback checks、incomplete installer validation 和 fragile archive extractors 在现实软件中仍然普遍存在。

## 1. Introduction

Introduction 首先指出 software update mechanisms 是现代软件分发补丁和功能更新的关键机制，但它们也允许远程服务器在终端设备上触发高权限代码执行，因此一旦验证链失效，影响会非常严重。作者用 NotPetya、ASUS ShadowHammer 和 SolarWinds 说明更新机制被滥用后可导致大规模供应链攻击（来源：正文，Section 1）。

论文提出两个关键挑战。第一，桌面软件的更新逻辑通常隐藏在 proprietary binaries、background services、helper processes 和 GUI 组件中，黑盒条件下难以稳定触发；UpdSight 用 Update-Initiator 和 Domain-Tracer 来自动安装、触发 updater 并捕获相关网络流量。第二，更新流程是 multi-stage pipeline，包含 metadata retrieval、payload selection、integrity verification、installation 等阶段，单层网络检查无法判断 exploit 是否真正成功；UpdSight 因此结合 MitM-Insight、Response-Crafter 和 Exploit-Validator 做端到端验证（来源：正文，Section 1）。

作者声称的贡献包括：提出桌面更新攻击面 taxonomy 和 4 条 security rules；设计实现 UpdSight；在 85 个流行应用上发现 22 个 exploitable vulnerabilities，其中 16 个 confirmed，5 个 CVE identifiers 覆盖 8 个应用（来源：正文，Section 1）。

## 2. Background

### 2.1 Desktop Software Update Architectures

作者将 desktop software update mechanisms 分为两类。Monolithic updaters 把 metadata fetching、payload download、installation 都内置在主程序中，常见于独立工具或游戏。Modular updaters 则把更新逻辑交给单独的 helper process 或 update module，可在同一厂商产品线复用，例如浏览器、Adobe 或 Java 运行时的更新代理（来源：正文，Section 2.1）。

论文指出，大多数 updater 使用 HTTP/HTTPS 和 DNS 解析。即使使用 HTTPS，若 certificate validation 不正确、fallback 到 HTTP，或依赖未认证 DNS，攻击者仍可通过 interception、manipulation 或 DNS spoofing 控制更新流量。本文因此把重点放在黑盒 MitM 条件下观察真实软件行为，检测 certificate validation、data integrity 和 update logic 的规则违反（来源：正文，Section 2.1）。

### 2.2 Desktop Software Update Workflow

Figure 1 给出典型桌面更新流程：P1 DNS Resolution、P2 Version Check、P3 Payload Retrieval、P4 Integrity Verification、P5 Update Execution（来源：Figure 1）。

在 P1，updater 查询 update server，若 DNS 被 spoof/poison，后续连接可能被导向恶意主机。P2 下载 manifest，其中包含 latest version、file list、hashes 等关键信息；若 manifest 可被伪造，攻击者可触发 downgrade、重定向 payload URL 或插入恶意条目。P3 下载 update binaries，若 HTTP、证书检查关闭或 hard-coded keys 使用不当，payload 可被替换。P4 应验证 signature/hash，但若只信任 unsigned manifest 中的 hash，攻击者可同步篡改 hash 和 payload。P5 执行或安装更新，通常具有较高权限，因此前序任何阶段被攻破都可能转化为 arbitrary code execution（来源：Figure 1；正文，Section 2.2）。

### 2.3 Security Considerations in Software Update Implementations

Threat model 假设 adversary 可 intercept、modify、inject 或 redirect update traffic，但不能窃取 vendor signing keys、攻陷 build environment/update servers，也不能预先获得本地访问权限。论文关注的是更新流程中可远程触发的验证缺陷，而不是本地提权或文件系统预置攻击（来源：正文，Section 2.3）。

作者总结 4 条 security rules。R1 Secure Transport 保护 P1/P3，要求认证加密通信；R2 Metadata Integrity 保护 P2，要求 manifest 具备 cryptographic validation；R3 Payload Authenticity 保护 P3/P4，要求 payload authentic 且 fresh，防止恶意替换和 rollback；R4 Path Integrity 保护 P5，要求安装路径受限，防止 archive entries 或 file paths 逃逸目标目录（来源：Table 1）。

## 3. Attack Vectors of Software Updates

### 3.1 AT1: Information Disclosure

AT1 来自 R1 违反。若 updater 使用 plaintext 或错误 certificate validation，MitM proxy 可透明转发流量并收集 sensitive data，例如 phone number、email、token 或 session 信息。论文用 CVE-2024-7570 in Ivanti ITSM 作为代表例子：improper certificate validation 允许 MitM attacker forge tokens 并 impersonate any user（来源：正文，Section 3.1）。

### 3.2 AT2: Downgrade Attack

AT2 来自 R1 和 R3 违反。即使 installer signature 有效，如果 updater 不检查 version freshness，攻击者可拦截 installer request 并替换为低版本、但合法签名的 package，使用户回滚到含已知漏洞的旧版本。论文引用 Windows Downdate 案例，涉及 CVE-2024-21302 和 CVE-2024-38202，说明缺失 version checks 会使 signature verification 无法阻止 downgrade（来源：正文，Section 3.2）。

### 3.3 AT3: Path Traversal Attack

AT3 来自 R1 和 R4 违反。许多 updater 下载压缩包并用自定义 extraction routines 解压，若未限制路径，恶意 archive entries 可逃逸 update directory，覆盖 executable、配置文件，或植入 malicious DLL，从而间接实现 code execution。论文将 Zip Slip 作为典型表现，根因是 decompression routines 缺少严格 path validation（来源：正文，Section 3.3）。

### 3.4 AT4: Installer Hijack Attack

AT4 来自 R1 和 R3 违反。攻击者拦截 installer package 下载请求，用 crafted executable 替换 installer；如果 client 不验证 signature/hash 或 server certificate，恶意 installer 会被执行。Figure 2 展示 CVE-2016-10629 的 installer hijack 流程：Windows-based nw-with-arm installer for NW.js 通过 plain HTTP 获取 binary resources，MitM 可经 DNS tampering 把客户端下载导向攻击者服务器并执行恶意二进制（来源：Figure 2；正文，Section 3.4）。

### 3.5 AT5: Manifest Manipulation Attack

AT5 来自 R1 和 R2 违反。Manifest 通常是 JSON/XML，包含 version、file hashes、download URLs 等关键字段；如果 manifest 未认证，攻击者可改写 URL 或把 checksum 替换为恶意 payload 的 checksum，使后续 integrity check 仍然通过。论文用 CVE-2021-33879 in Tencent GameLoop 说明该问题：update XML 通过 insecure HTTP 获取，MD5 checksum 又嵌在可篡改 XML 中，因此攻击者可指向 arbitrary Windows executables 并实现 remote code execution（来源：正文，Section 3.5）。

## 4. UpdSight: A Semi-automated Framework for Desktop Software Update Security

Figure 3 展示 UpdSight 的整体架构，由 Update-Initiator、Domain-Tracer、MitM-Insight、Response-Crafter、Exploit-Validator 组成。R1、R3、R4 可自动测试，R2 因 metadata 格式复杂通常需要少量人工确认，因此整体是 semi-automated（来源：Figure 3；正文，Section 4）。

### 4.1 Update-Initiator: Adversarial Environment Setup

Update-Initiator 负责准备 MitM 环境并稳定触发目标软件的 native update routine。它在 fresh VM snapshot 中配置 system proxy 和 DNS redirection，使 installation-time traffic、first-run bootstraps、dependency fetches 和 self-updates 可观察。安装方式包括 Chocolatey、Scoop、Winget 或 standalone .exe/.msi，并记录 registry entries、scheduled tasks、services、filesystem artifacts 等 side effects（来源：正文，Section 4.1）。

在 update triggering 阶段，模块依次尝试候选 binaries、scheduled tasks 和 newly created services；一旦出现 version check、metadata fetch 或 payload download，就保存为可复现 trigger，并在每次测试后恢复 VM snapshot（来源：正文，Section 4.1）。

### 4.2 Domain-Tracer: DNS Hijack Simulation

Domain-Tracer 模拟 P1 的 DNS hijacking，只把 update-scoped traffic 导向 MitM-Insight，同时通过 allowlist 保留 OS trust chain、package managers、generic telemetry/service domains 和 non-update CDNs，以避免破坏安装和系统正常运行。Table 2 给出 allowlist 类别与例子，例如 CRL/OCSP、chocolatey.org、scoop.sh、watson.events.data.microsoft.com 等（来源：Table 2）。

其 routing policy 按 exact host match、suffix/pattern match、default action 的固定优先级处理 HTTP Host 或 TLS SNI；allowlist 内流量正常转发，其余流量进入 MitM-Insight 做观察和潜在修改（来源：正文，Section 4.2）。

### 4.3 MitM-Insight: Traffic Interception and Classification

MitM-Insight 是 programmable HTTPS endpoint，用 domain-matched certificates 伪装 vendor update server，监听 80/443，记录 method、URL、headers、body 摘要，并从真实服务器获取 baseline response。Figure 4 展示了从 TLS handshake 到 response delivery 的流程（来源：Figure 4）。

该模块还用 update、token、email、device_id 等关键词筛选 update/privacy-related requests，并解析 response headers/URLs 中的 sha256、md5 等 integrity hints。R1 的输出包括：client 是否接受 forged certificates、是否出现 plaintext traffic、更新期间是否发送 sensitive data（来源：正文，Section 4.3）。

### 4.4 Response-Crafter: Payload and Metadata Tampering

Response-Crafter 负责生成 adversarial update responses。对 payload，它先抓取并缓存原始 .exe、.msi、.zip、.tar 等对象，记录 headers 和 cryptographic hash；后续测试中沿同一路径返回 forged object、prepared archive 或 older package，同时尽量保持 filename、Content-Length、Content-Type、ETag 等字段一致，以避免改变 updater workflow（来源：正文，Section 4.4）。

对 manifest，模块先缓存原始文件并记录 XML DSig、version、URLs、checksums 等关键字段；后续返回 edited manifest。若 manifest 是 plaintext 且 unprotected，自动降低 version、重写 URL、调整或删除 integrity fields；格式复杂或部分受保护时需要人工确认字段。若 client 接受 edited manifest 并继续更新，则判定 R2 violated（来源：正文，Section 4.4）。

### 4.5 Exploit-Validator: Evidence Correlation and Attack Mapping

Exploit-Validator 汇总 R1、R2、R3、R4 的证据，并用 client-side 行为确认 exploit。它监控 process creation、executable hashes、digital signatures、parent-child relationships、exit codes；若 crafted payload 被执行，即确认 forged binary execution。对 path exploit，它扫描新建/修改文件，比较实际位置与预期安装目录，并检测 permission/ownership changes（来源：正文，Section 4.5）。

Table 3 定义 attack vector 到 violated rules 的映射：AT1 对应 R1 和 intercepted plaintext traffic；AT2 对应 R1+R3 和 outdated binary execution；AT3 对应 R1+R4 和 files written outside target path；AT4 对应 R1+R3 和 forged patch execution；AT5 对应 R1+R2 和 tampered manifest accepted（来源：Table 3）。

## 5. Evaluation

### 5.1 Evaluation Setup

Dataset 来自 Chocolatey、GitHub Trending、Microsoft Store 和 official software websites。作者初始筛选 120 个应用，去除 deprecated、legacy 或不可安装项后，在环境中成功安装并触发的有 85 个，覆盖 office productivity、communication/collaboration、browsers、media players、entertainment platforms、system utilities、cloud services 等类别（来源：正文，Section 5.1）。

实验环境是 VMware Workstation 隔离 VM。Host 是 Windows 10 laptop，Intel Core i9 CPU 14 cores、16 GB RAM、500GB SSD；每个 VM 配置 4 CPU cores、16 GB RAM、60 GB virtual disk，VM OS 也是 Windows 10，并在每次测试前 snapshot。UpdSight 用 Python 实现；Update-Initiator 和 Exploit-Validator 运行在 VM 内，Domain-Tracer、MitM-Insight、Response-Crafter 运行在 host 上（来源：正文，Section 5.1）。

### 5.2 Degree of Automation

UpdSight 的 update triggering、traffic interception 和 exploit validation 自动执行；人工只在两类情况下需要介入：AT2 downgrade analysis 中手动获取历史版本 installer，以及 R2 metadata integrity assessment 中标注 download URLs、version identifiers、file hashes、sizes 等字段（来源：正文，Section 5.2）。

在 85 个软件样本中，约 30% 即 25 个样本需要人工 request review，70% 即 60 个样本完全自动处理。总人工时间约 1 小时，其中 95% 是 triage、5% 是 annotation，占总 campaign time 少于 5%；自动 pipeline 运行约 20 小时（来源：正文，Section 5.2）。

Figure 5 展示了一个 AT5 manifest manipulation 检测例子：Update-Initiator 触发更新，Domain-Tracer 重定向 DNS，MitM-Insight 提取 upgrade check request，Response-Crafter 将 manifest 改为 attacker-controlled binary URL 并伪造 MD5/SHA-256/size，Exploit-Validator 观察 injected binary 是否执行，以确认 metadata integrity failure（来源：Figure 5；正文，Section 5.2）。

### 5.3 Results of Individual Modules

Update-Initiator 在 120 个候选应用中成功让 85 个产生 update-related network requests；剩余 35 个无法可靠测试，其中 14 个 offline/minimally networked，12 个 login-dependent，9 个 essentially web-based services，无常规可观察更新流量（来源：正文，Section 5.3）。

Domain-Tracer 在整个数据集中未导致目标应用安装或启动异常。过滤背景请求后，共有 625 个 vendor hosts 和 associated CDNs 请求被重定向到 MitM-Insight；同时平均约 3 个 system-level requests per second 被识别为与目标更新无关并排除（来源：正文，Section 5.3）。

MitM-Insight 共拦截 625 个 unique requests，其中 136 个被识别为 update 或 privacy related。人工验证发现 18 个因 update 等 token 被误标但实际无关或 malformed，4 个因类似用户标识的空值/无意义字符被误标为 sensitive，另有 12 个无明显 indicator 但后续证明包含 update metadata 或 private information 的请求被漏检（来源：正文，Section 5.3）。

Response-Crafter 能为 manifest manipulation、path traversal、installer hijack、downgrade 等攻击生成符合预期格式的 forged objects；部分 payload 后续会被 signature checks 等验证拒绝，但 updater workflow 本身没有 crash 或异常中断（来源：正文，Section 5.3）。

Exploit-Validator 在 85 个应用中识别出 22 个 vulnerabilities。对 request-driven attacks 即 AT1/AT2，检测没有 false positives 或 false negatives；对 payload-driven attacks 即 AT3/AT4，检测 zero false positives，但出现 1 个 false negative：恶意 DLL 已被投递，但只在监控窗口之后由 trusted binary 载入（来源：正文，Section 5.3）。

### 5.4 Overall Evaluation Results

整体上，UpdSight 在 18 个 desktop software 中发现 22 个 previously undocumented vulnerabilities。16 个漏洞被 vendors acknowledged，9 个已修复；影响 8 个应用的漏洞获得 5 个 CVE identifiers，且有 3 个漏洞因严重性在报告后一个月内被修复（来源：正文，Section 5.4；Table 4）。

按攻击类型划分，AT1 information disclosure 有 3 例；AT5 manifest manipulation 最多，有 10 例；AT2 downgrade 有 1 例；AT4 installer hijack 有 2 例；AT3 path traversal 有 6 例。部分应用在同一更新流程中同时存在多种攻击类型（来源：正文，Section 5.4；Table 4）。

按 security rules 划分，22 个漏洞都涉及 R1 secure transport failure；10 个违反 R2 metadata integrity；6 个违反 R4 path integrity；4 个违反 R3 payload authenticity。Table 4 还列出具体受影响应用，包括 MSOfficePLUS、多个 Lenovo 产品、Internet Download Manager、GOG Galaxy 以及若干匿名平台/套件，其中 Lenovo Store、Lenovo PC Manager、Lenovo Browser、Lenovo Legion Zone 共享 CVE-2025-10495，Lenovo Wallpaper Client 对应 CVE-2025-9319，Lenovo LeCloud 对应 CVE-2025-10699，Internet Download Manager 对应 CVE-2025-56231，GOG Galaxy 对应 CVE-2025-56232（来源：Table 4）。

### 5.5 Case Studies

Case study 1 是 AT3 archive injection via path traversal。目标应用通过 HTTPS POST 查询最新版本，但未认证响应或验证 server certificate；UpdSight 提高 version field 诱导更新，并把压缩包替换为含 path traversal entries 的 malicious .7z。客户端未验证 archive structure 或 directory boundaries，导致攻击者文件被写入预期目录之外，可覆盖 sensitive user data、植入 persistent executables，并间接执行恶意代码（来源：正文，Section 5.5）。

Case study 2 是 downgrade attack via configuration manipulation。Updater 周期性通过 HTTPS 获取包含 latest version 和 download URL 的 configuration file，但只做表面 signature validation，不检查 freshness 或 rollback。UpdSight 篡改 version field 并替换为旧但合法签名的软件版本，客户端因 signature 有效而接受并安装，从而回滚到 vulnerable state。该攻击不需要用户交互，说明 signed but outdated binaries 不能被自动视作安全更新（来源：正文，Section 5.5）。

## 6. Lessons Learned and Mitigation

作者总结了四点经验。第一，transport checks 仍是第一失效点，许多应用仍跳过 TLS certificate validation 或 fallback 到 HTTP。第二，update metadata 是脆弱 trust anchor，unsigned manifest 或 weak checksum 会让攻击者替换文件或强制 rollback。第三，payload validation 必须包含 freshness，仅有 signature checks 不能阻止 replay old but valid binaries。第四，deployment routines 中的 archive extraction 和 path sanitization 同样关键，低层文件处理错误可导致系统资源被覆盖（来源：正文，Section 6）。

缓解建议是 defense-in-depth：默认 enforce strict TLS validation，移除 insecure fallbacks；对 metadata files 做 cryptographic signing 并绑定版本；payload validation 同时验证 authenticity 和 freshness；开发者应采用安全、成熟的 extraction libraries，强制 path integrity，避免自定义 unpacking code 引入 traversal risks（来源：正文，Section 6）。

## 7. Discussions

Generality 方面，UpdSight 发现的问题主要来自 network-side validation，例如 missing certificate checks、unsigned manifests、insufficient freshness guarantees。这些不是某个平台或供应商特有，因此方法可通过调整 triggering 和 parsing modules 扩展到 Linux package managers、mobile/terminal applications 或 IoT devices（来源：正文，Section 7）。

Limitation 方面，UpdSight 还不是 fully automated。复杂 manifest 格式解释、exploit feasibility 确认仍需人工分析；黑盒条件下也不一定能识别或触发所有 update paths。实验中部分应用没有可观察更新行为、依赖登录，或本质是 web-based services，因此超出框架覆盖范围。作者认为未来可结合 program analysis 和 large language models 提升 workflow 理解和覆盖率（来源：正文，Section 7）。

Responsible Disclosure 方面，所有 confirmed vulnerabilities 都按 responsible disclosure 报告给 vendors；论文匿名化部分应用名，并避免释放 proof-of-concept exploits 或 vendor-specific details，以降低对未修复目标的复现风险（来源：正文，Section 7）。

## 8. Related Work

作者把相关工作分为 software update mechanisms、security analysis of software update，以及工具对比。前者包括 OTA updates、mixed-criticality embedded systems、cyber-physical systems、automotive cyber resilience、IoT/firmware update design 等；后者包括 supply chain security、firmware/IoT update flaws、ChkUp 等系统。论文认为这些工作揭示了 missing authentication、improper certificate validation、insufficient rollback protections 等共性问题，但仍缺少针对 closed-source desktop software update logic 的 realistic network-adversary black-box 分析（来源：正文，Section 8）。

与 mitmproxy、Tapioca、Bettercap、BDFProxy、Procmon 等工具相比，UpdSight 的区别是具备 update-aware pipeline：不仅能做 transport-level interception，还能识别 update stages、关联 modified metadata 与后续行为，并用 process/file-system evidence 验证 exploitability。Table 5 显示 UpdSight 是 Native semi-automated，覆盖 update-mechanism vulnerabilities；其他工具主要是 script-based 或 manual，重点在 transport-level interception 或 installer hijacking（来源：Table 5）。作者还指出，22 个问题中 19 个源于 manifest/payload parsing 或 validation 错误，其中 16 个涉及 update-configuration 和 path-traversal flaws，属于网络中心 MitM 工具难以原生覆盖的范围（来源：正文，Section 8）。

## 9. Conclusion

论文结论是：UpdSight 是针对 desktop software update security 的系统化 black-box 分析框架，可在 realistic MitM conditions 下评估真实更新流程。对 85 个流行应用的实验发现 22 个 exploitable vulnerabilities，其中 16 个 confirmed，并获得 5 个 CVE identifiers（来源：正文，Section 9）。这些漏洞反映了 unsigned manifests、weak rollback checks 等反复出现的设计缺陷，说明更新机制需要更强、更标准化的 transport、metadata、payload 和 deployment 防护。

## Ethical Considerations

作者从 software vendors、end users、security researchers/potential misuse 三个角度讨论伦理问题。所有漏洞均进行了 responsible disclosure，并跟踪修复进度；论文重点描述已修复漏洞，对未完全修复但已公开的 CVE 只保留公开层面的信息，不额外披露 exploitation conditions、root causes 或技术细节。对既未修复也未公开的漏洞，论文匿名化软件并省略技术细节（来源：正文，Ethical Considerations）。

对 end users，研究目标是提升用户依赖的更新机制安全性。对 security researchers 和潜在 misuse，作者不发布 harmful payloads、详细利用步骤或自动化 exploit scripts；实验均在 isolated local virtual machines 中进行，系统也不是 out-of-the-box exploitation framework（来源：正文，Ethical Considerations）。

## Open Science

作者公开 UpdSight executable、source code 和 documentation，DOI 为 `https://doi.org/10.5281/zenodo.17982402`，以便研究社区复现实验并扩展分析；同时保留 proof-of-concept exploits 和 vendor-specific details，以在开放性和用户安全之间取得平衡（来源：正文，Open Science）。