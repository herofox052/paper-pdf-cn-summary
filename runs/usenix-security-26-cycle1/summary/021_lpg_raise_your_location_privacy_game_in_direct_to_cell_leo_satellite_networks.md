## 总体概括

这篇文章的大致领域是 Direct-to-Cell (D2C) Low Earth Orbit (LEO) satellite networks 中的 protocol-layer location privacy。它要解决的问题是：在 multi-tenant D2C LEO 架构中，Satellite Network Operator (SNO) 能看到用户位置，Mobile Network Operator (MNO) 管理用户身份和计费，两者的协议交互会把 MNO-managed identity 与 SNO-visible location 重新绑定，导致用户轨迹泄露。

研究动机是现有 terrestrial cellular privacy 方案和 D2C LEO 架构都不能同时满足 identity-location decoupling、flexible location disclosure、session unlinkability、fair billing、identity-based services、resource-constrained operation 和 resilience to orbital dynamics；论文用 Table 1 系统比较了 MVNO、PGPP、LOCA、Starlink、SpaceCore、MOSAIC 与 LPG，指出只有 LPG 覆盖这些需求（来源：Table 1）。

作者提出 LPG (Location Privacy Game)，核心思路是通过 DualToken、Offline Authentication and Key Agreement (OAKA)、Session Management Tables (SMTs)、Zero-Knowledge Location Proofs (ZKLP) 和 Scalable Collaborative Aggregate Claiming (SCAC) 实现 identity-location decoupling：SNO 可提供连接但不知道稳定用户身份，MNO 可管理订阅、QoS、计费和合法服务但不能看到精确实时位置（来源：Figure 3，Section 4）。

重要成果包括：LPG 在真实在轨 LEO satellite BUPT-3、地面 MNO server 和商用手机上实现；TokSNO 与 TokUE 生成时间分别约 80 ms 和 33 ms、token 大小均约 130 bytes；OAKA 额外 attachment latency 平均约 140 ms，请求和响应分别为 366 bytes 与 233 bytes；ZKLP proof size 约 430 bytes，proof generation 与 verification 平均约 23 ms 和 2.5 ms；SCAC 将 SNO 侧结算延迟相对 LOCA 降低约 \(10^4\times\)，server 侧延迟降低约 \(10^2\times\)，并避免 LOCA 在 \(K \times N > 8192\) 时的可扩展性失败（来源：Figure 12，Figure 13，Figure 14，Figure 15，正文 Section 5.3）。

## 1. Introduction

论文首先说明 D2C LEO satellite networks 通过标准手机或 IoT 设备扩展偏远地区蜂窝覆盖，而 multi-tenant model 让 MNO 租用 SNO 的卫星基础设施，以缓解 orbital slot scarcity、spectrum licensing constraints 和 constellation costs（来源：正文，Section 1）。但这种模式会把 cellular RAN/CN functions 迁移到 SNO-managed satellites，使 SNO 能通过 beam、signal characteristic 或 protocol metadata 观察位置，同时 MNO 可通过 settlement reports 重构用户轨迹（来源：Figure 1，Section 1）。

作者将需求归纳为三类。Location Privacy 包括 P1 identity-location decoupling、P2 flexible location disclosure、P3 session unlinkability；Service Functionality 包括 F1 fair billing and fraud prevention、F2 identity-based services with MNO control；System Viability 包括 V1 resource-constrained operation、V2 resilience to orbital dynamics（来源：正文，Section 1）。论文强调 LEO 卫星速度约 \(7.9\,km/s\)，因此方案必须支持 offline attachment，避免依赖远程 MNO 的实时交互（来源：正文，Section 1）。

论文贡献是提出 LPG，这是面向 multi-tenant D2C LEO networks 的首个 protocol-layer location privacy framework；它提供 user-configurable location disclosure，并通过 DualToken、OAKA、SMTs、SCAC 在资源受限和轨道动态环境中支持 unlinkability 与 verifiable fair billing；系统在真实在轨 LEO satellite 和商用手机上验证（来源：Figure 2，Figure 3，Section 1）。

## 2. Background

### 2.1 Multi-tenant D2C Architecture

论文回顾 D2C 网络功能拆分的演化。Transparent Pipe 架构把卫星作为 RF relay，物理分离较强，但覆盖、4G/5G availability 和 backhaul capacity 受限；Onboard RAN-DU 或 Full RAN 架构将 RAN functions 放到卫星上，提高服务能力，但暴露 identifiers 和 cell transition events；Full Onboard RAN and Core Functions 进一步把 CN functions 放到卫星上，使 SNO 同时处理 location data 与 identity-linked CN functions，形成最强隐私风险（来源：Figure 4）。

作者的核心判断是：随着功能从 MNO domain 迁移到 SNO satellite platform，自然的 identity/location separation 被破坏，因此需要 protocol-layer 机制重新强制这种分离（来源：正文，Section 2.1）。

### 2.2 Location Privacy Concerns

论文将风险分为 SNO-enabled tracking、MNO-enabled tracking via settlement 和 multi-tenant D2C amplified risks。SNO 可通过 beam localization、Timing Advance、Doppler Shift、Received Signal Strength、geospatial IP address 与 session metadata 链接用户会话；已有 RECORD 可将用户位置缩小到 4 km 以下半径，多个卫星或信号三角定位还能进一步提升精度（来源：Figure 5，正文 Section 2.2）。

MNO 的风险来自 settlement：如果 SNO 向 MNO 报告 per-session usage 与 service location，MNO 可把这些记录与 authenticated subscribers 绑定并重构 regional trajectories（来源：Figure 5，正文 Section 2.2）。此外，跨国 multi-tenancy 需要同时满足 GDPR/CCPA data minimisation、E911 emergency service、spectrum licensing geofencing 和 digital content restrictions，因此 binary all-or-nothing privacy model 不够用（来源：正文，Section 2.2）。

## 3. System and Threat Model

### 3.1 System Model

LPG 假设三类参与者：UE 是带 tamper-resistant SIM/eSIM 的手机或 IoT device；SNO 运营 LEO constellation 和 ground infrastructure；MNO 管理 subscriber identity、subscription、billing 和 value-added services（来源：正文，Section 3.1）。

LPG 运行在 NAS layer，在 RRC attachment 成功后，用 offline OAKA 替代标准高延迟 AKA 流程。作者对比当前 D2C、直接迁移 LOCA 到 D2C LEO、以及 LPG：LOCA-style online attachment 需要 UE-SNO-MNO 多轮高延迟交互，而 LPG 通过预注册 DualToken 和本地验证实现 offline attachment，并通过 ZKLP 与 SCAC 处理 disclosure 和 settlement（来源：Figure 6）。

### 3.2 Threat Model

论文将 SNO 和 MNO 视为 semi-honest、non-colluding entities。SNO 可见操作期间的位置，但试图推断 UE 的 MNO-managed identity、链接多个 anonymous sessions 并重构轨迹；MNO 掌握 persistent identifiers、subscription info 和 historical service records，但试图通过 settlement 关联 identity 与 precise location（来源：正文，Section 3.2）。

其他威胁包括：恶意 SNO over-report service usage，恶意 MNO repudiation 或 under-report settlement，恶意 UE token replay/forgery；通信信道采用 Dolev-Yao adversary；SCAC 的 outsourced ZK-SNARK proof generation servers 采用 semi-honest threshold corruption model（来源：正文，Section 3.2）。DoS、global external adversary 和 SNO-MNO active collusion 不属于主要目标（来源：正文，Section 3.2）。

## 4. LPG Framework Design

### 4.1 SNO Tokens Generation

TokSNO 是 DualToken 的 SNO 侧 token，目标是在没有 continuous MNO oversight 时给 SNO 提供 time-bound、MNO-authorised 的可验证服务授权。协议基于 RSA Anonymous Tokens with Public Metadata (TPM)：MNO 生成 TPM key，SNO 对 nonce \(\theta\) 和 metadata \(D_\theta\) 进行 blinding，MNO 验证 operational profile 后签名，SNO unblind 得到 TokSNO（来源：Figure 7）。

\(D_\theta\) 包含 issuer MNO ID、coverage region、spectrum licences、validity period 和 regulatory parameters，使 UE 能 offline validate SNO token，并在之后把 operation details 提交给 MNO 用于 billing/regulatory auditing（来源：正文，Section 4.1）。安全性质包括 token unforgeability 和 metadata binding（来源：正文，Section 4.1）。

### 4.2 UE Tokens Generation

TokUE 是 DualToken 的 UE 侧 token，用于让 UE 匿名向 SNO 证明 service entitlement，并防止 session linkability。MNO 可在制造或 offline prepaid provisioning 阶段向 SIM/eSIM 预加载一批 signed tokens 和 policies，以支持无 MNO 实时连接时的 immediate offline attachment（来源：Figure 8，正文 Section 4.2）。

TokUE generation 是三方 SIM-Phone-MNO 协议：SIM 生成并内部保存 fresh nonce \(\eta\)，Phone 用 \(E=g^\eta \bmod N\)、随机 \(r_{bit}\)、blinding factor \(R\) 和 metadata \(D_\eta\) 构造 blinded request，MNO 验证 subscription policy 后签名，SIM 完成 unblinding 并将 nonce 标记为 used，最终 TokUE 包含 \((\sigma_\eta, r_{bit}, E, D_\eta, pk_\eta)\)（来源：Figure 8）。

\(D_\eta\) 嵌入 subscription level、QoS profile ID、allowed roaming regions、billing rules 和 lawful intercept flags，使 SNO 不查询 MNO 也能提供定制服务（来源：正文，Section 4.2）。论文声明 TokUE 在 Strong One-More RSA assumption 下不可伪造，并在 random oracle model 和 RSA assumption 下 unlinkable（来源：正文，Section 4.2）。

### 4.3 Secure Offline Attachment Procedure

OAKA 在 NAS layer 实现 UE-SNO secure session，不需要 real-time MNO involvement。SNO 周期广播 ephemeral ECIES public key、signature 和 certificate；UE 验证证书与签名后生成自己的 ephemeral key，取出 pending TokUE，将 \(spk_u\)、TokUE 和 initial_cell_id 加密发送给 SNO；SNO 解密并验证 TokUE，返回 TokSNO；UE 验证 TokSNO 后，双方通过 ECDH/KDF 得到 \(K_{sess}\)（来源：Figure 9）。

OAKA 同时处理 downlink reachability 和 replay protection：SNO 记录 initial_cell_id 以支持 paging；SIM 在成功认证后把对应 nonce 标记为 used，阻止 TokUE double spending；SIM 还记录 SNO 的 TokSNO identifier 和 counter，用于之后和 SNO 的 SCAC claims 交叉检查（来源：正文，Section 4.3）。

为降低 SNO 通过 timing/movement pattern 做 trajectory inference 的能力，LPG 采用 periodic attachment：UE 按平均周期 \(P\) 用 fresh TokUE 重新发起 OAKA，并在窗口 \(W_d\) 内随机化 attachment timing；\(W_d/P\) 越高，identity inference 越难（来源：正文，Section 4.3）。论文给出 SIM-enforced one-time use、mutual authentication and secure key exchange、Dolev-Yao resilience 三个安全定理（来源：正文，Section 4.3）。

### 4.4 Session Management

SMTs 在 OAKA 建立安全会话后支持 carrier-grade services、downlink connectivity、settlement 和 flexible location privacy。其核心包括 user-configurable ZKLP disclosure、SNO-side cell location recording 和 settlement-oriented session recording（来源：Figure 10，Section 4.4）。

#### 4.4.1 User ZKLP Configuration

LPG 使用 ZKLP 让 UE 证明位置 \(P_u=(lat_u, lon_u)\) 位于 Uber H3 Discrete Global Grid System 的某个 hexagonal region \(\text{Region}(hexID,res)\)，而不暴露精确坐标。用户选择 resolution \(res \in [0,15]\)：\(res=0\) 是最粗粒度，覆盖数百万平方公里；\(res=15\) 可到 sub-meter precision；文中举例 \(res=11\) 约 21.44 m，\(res=1\) 约 360 km（来源：Figure 10，正文 Section 4.4.1）。

如果 UE 选择 disclosure，它生成 ZKLP proof \(\pi_{lp}\)，并附带 MNO-encrypted ephemeral identifier \(Enc_{pkMNO}(EphID)\)。SNO 只能验证 proof 并记录 hexID/res，不能解密 EphID；MNO 后续可解密 EphID 并验证用户自愿披露的 regional presence（来源：正文，Section 4.4.1）。

#### 4.4.2 SNO Session Recording and Management

SMTs 包含 SNO-recorded Session Table、Aggregated Usage Table 和 Location Disclosure Table。SNO-recorded Session Table 为每个 anonymous session 记录 SID、Enc_EphID、Cell_ID、Batch_ID、H(Secrets)、Usage、Duration、QoS 和 ZKLP region；论文示例包含 0.5 GB/20 min、1.2 GB/35 min、0.8 GB/30 min 等会话记录（来源：Table 2）。

Aggregated Usage Table 面向 SCAC settlement，隐藏 individual SID，只暴露 Entry_ID、H(secret)、Usage、QoS 和 Batch_ID；Location Disclosure Table 只包含用户自愿 ZKLP disclosure 的 Enc_EphID、Usage、QoS 和 verified region，使 MNO 只学习用户允许披露的地理粒度（来源：Table 3，Table 4）。

LPG 也支持 lawful interception：MNO 可根据法律授权定位相关 TokUE/session states 并与 SNO 协作，SNO 向 LEA 提供匹配 session 的 location data，但 SNO 不学习稳定身份，MNO 不获得超出授权披露的精确位置（来源：正文，Section 4.4.2）。

### 4.5 Scalable Collaborative Aggregate Claim

SCAC 解决 privacy-preserving fair billing。SNO 对一个 settlement period 生成 aggregate claim，证明自己为某个 MNO 的 \(k\) 个不同 subscriber sessions 提供服务、总用量为 \(Z\)，但不暴露具体 session subset。ZK-SNARK proof \(\pi_{agg}\) 证明：SNO 拥有 \(k\) 个 distinct session secrets；这些 secrets 对应 AggTable 中唯一 entries；匹配 entries 的 Usage 之和等于 claimed total \(Z\)（来源：正文，Section 4.5）。

为适应 LEO satellite 的资源限制，SCAC 使用 Scalable Collaborative ZK-SNARK (SCZK)：SNO 将 witness \(\{secret_i\}_{i=1}^k\) 用 Packed Secret Sharing 切分给 \(N_{ser}\) 个 terrestrial servers，允许在 \(L < N_{ser}/2\) 腐化阈值下协同生成 proof；每个 prover 只需 \(O(|C|/N_{ser})\) operations（来源：正文，Section 4.5）。协议支持 asynchronous submit，只需在 satellite-ground communication windows 上传 AggTable 和 shares，避免依赖不稳定 ISLs（来源：正文，Section 4.5）。

安全性质包括 soundness 防止 SNO overbilling、completeness 防止 MNO repudiation、zero-knowledge 保护 settlement 中的 individual sessions、collaborative security 抵抗阈值内 corrupted servers（来源：正文，Section 4.5）。

### 4.6 Location Privacy Analysis

论文给出两个核心隐私定理。Theorem 10 证明 Identity Hiding against SNO：在 DualToken unlinkability、ECIES IND-CPA security、SNO/MNO non-collusion 假设下，SNO 在 protocol content 中不能判断 UE 稳定身份；结合 periodic reattachment 和随机化，SNO 链接 \(N_{attach}\) 个 anonymous sessions 的概率至多约为 \((1/N_D)^{N_{attach}-1}\)，其中 \(N_D \ge 1+N_U(W_d/P)\)（来源：正文，Section 4.6）。

Theorem 11 证明 Location Obscurity against MNO：MNO 只能看到用户自愿 ZKLP disclosure 或 aggregate settlement claims，不能确定 UE 的 precise real-time trajectory。论文引用 aggregate sum ambiguity：当 \(k/n_{sess}\) 处于 \([1/150,1/2]\) 时，可产生同一总和的 distinct subsets 数量随 \(n_{sess}\) 指数增长，经验上 exponential base \(\alpha > 1.1\)（来源：正文，Section 4.6）。

## 5. Evaluation

### 5.1 LPG Prototype

作者在真实在轨 LEO satellite BUPT-3、地面 MNO server 和商用手机上实现 LPG。BUPT-3 于 2025-05-17 04:12 UTC 后稳定在轨运行，轨道高度 525 km，inclination 97.418°，mass 63 kg，onboard power 720 Wh，payload processor 为 8-core ARM @ 2.3 GHz，memory 为 DDR4 16 GB @ 2400 MHz，storage 256 GB+，两台服务器总功耗上限 250 W，payload surface temperature 上限 45°C（来源：Table 5）。

SNO 侧实现 TokSNO generation、OAKA attachment、SMTs 和 SCAC packet secret sharing，并部署 LOCA 作为 proof generation baseline；MNO 侧在 XH320 V2 server 上实现 setup、verification、signing 和 SCAC proof generation；UE 侧使用 Xiaomi 14 Ultra 与 Google Pixel 9 Pro，并通过 Android TelephonyManager APIs 实现 TokUE、SIM-enforced OAKA 和 ZKLP disclosure（来源：Figure 11，Section 5.1）。

### 5.2 Satellite Experiments and Data Collection

实验数据包括 payload-layer data 与 platform-layer telemetries。前者包含 latency、resource usage、diagnostic logs 和 thermal data；后者包含 satellite-level thermal regulation、power subsystem behavior、attitude control，以及 command counters 和 success/failure indicators。所有实验输出先存储在星上，再通过 TT&C 和 dedicated X-band link 周期性下传（来源：正文，Section 5.2）。

### 5.3 Results and Analysis

#### 5.3.1 Registration

DualToken registration 的目标是以可接受开销支持 P1 identity-location decoupling 和 P3 session unlinkability。SIM/eSIM 上可存储的 TokUE nonce 数量与商业 SIM/eSIM RAM capacity 相关，论文认为容量足以满足 practical user needs，并可通过删除最旧 used nonces 实现 storage recycling（来源：Figure 12a，正文 Section 5.3.1）。

TokSNO 与 TokUE 的 generation time 分别约 80 ms 和 33 ms，token size 均约 130 bytes；虽然比部分 baseline 增加生成时间，但相对典型 UE session duration 的数分钟级别很小（来源：Figure 12b，Figure 12c，正文 Section 5.3.1）。

#### 5.3.2 Attachment

OAKA 为 DualToken exchange 带来平均约 140 ms 的额外 latency；baseline LEO attachment latency 为 40-300 ms，总体仍低于 500 ms minimal application impact threshold，并且相对 7-8 分钟通信窗口很小（来源：Figure 14a，正文 Section 5.3.2）。通信开销为 366-byte request 和 233-byte response，在至少 1 Mbps 的 NAS-layer 链路上影响可忽略（来源：Figure 14a，Table 5）。

在 OAKA 运行期间，CPU power 低于 35 W，temperature 低于 55°C，满足 COTS onboard device 的 thermal/power budget（来源：Figure 14b）。论文还指出 LPG 的 token-based design 在卫星切换时无需 inter-satellite coordination 或 state transfer，因此 handover latency 近似为零，符合 orbital dynamics resilience（来源：正文，Section 5.3.2）。

#### 5.3.3 Settlement

SCAC settlement 与 LOCA baseline 对比显示 LPG 可扩展性更好。LOCA 在 \(K \times N > 8192\) 时失败，因为在轨 ZK-SNARK proof generation 会耗尽 CPU 和 memory 并导致高 latency；LPG 通过把重计算卸载到地面服务器避免该限制（来源：Figure 15a，Figure 15b，正文 Section 5.3.3）。

SNO 侧，LPG 的 satellite processing latency 相对 LOCA 降低约 \(10^4\times\)，因为星上只执行轻量 Packed Secret Sharing；server 侧，LPG latency 相对 baseline 降低约 \(10^2\times\)，主要来自 32 servers 分布式 proof generation 和更高效的 SCZK-compatible HyperPlonk circuit（来源：Figure 15a，Figure 15b）。constraint count 对固定 \(N=256,512,1024\) 随 \(K\) 近线性增长，主要由每 session 约 35,000 个 SHA256 hash constraints 和 session matching 决定，近似为 \(|C_{LPG}| \approx K \times 35000 + O(K \times N)\)（来源：Figure 15c，正文 Section 5.3.3）。

卫星系统影响方面，settlement 期间 CPU power 低于 40 W，显著低于 250 W operational limit；CPU temperature 低于 62°C，并保持 payload surface 低于 45°C（来源：Figure 15d，Figure 15e，Figure 15f，Table 5）。腐化方数量 \(L=0\sim40\) 的评估显示合理 corruption threshold 对性能影响较小（来源：Figure 15，正文 Section 5.3.3）。

对 ZKLP disclosure resolution 的评估显示，在 \(res \in \{0,1,\ldots,15\}\) 范围内，proof size 稳定约 430 bytes，proof generation 平均约 23 ms，verification 平均约 2.5 ms，使商用手机可在任意位置粒度下使用 disclosure（来源：Figure 13，正文 Section 5.3.3）。

## 6. Discussion

论文讨论 LPG 的适应性。由于物理限制，LPG 的 cellular 4G/5G service model 不适用于 MEO/GEO satellites，但 user-configurable location disclosure 仍可用于 MEO/GEO IoT 场景，例如只证明位于 “North Sea” 而不暴露精确坐标（来源：正文，Section 6）。

对于 vertically integrated SNO model，LPG 可被改造成 operator 内部 privacy firewall，在 network operations 与 customer billing/analytics divisions 之间形成隔离，以支持合规与审计透明度（来源：正文，Section 6）。随着 onboard computing 与 ISLs 成熟，LPG 可进一步支持 satellite network 内 distributed SCAC proof generation 和更快 token updates，从而降低 \(P\)、增加 \(N_D\)、降低 \(Pr_{link\_traj}\)（来源：正文，Section 6）。

## 7. Conclusion

论文总结 LPG 是首个在 multi-tenant D2C LEO networks 中同时提供 identity-location decoupling 与 user-configurable location disclosure 的 framework。它在真实 LEO satellite 和商用手机上可运行，并在不破坏 essential services 或 regulatory compliance 的前提下提供 practical location privacy（来源：正文，Section 7）。作者认为 LPG 是 location-privacy-preserving global satellite connectivity 的第一步，可与 physical/signal-layer privacy technologies 互补（来源：正文，Section 7）。

## Open Science

作者公开研究 artifacts，包括 on-board experimental workflows/procedures、telemetry and telecommand specifications/methods、phone and satellite experiments 的 end-to-end scripts，以及 temperature、power、experiment logs 等 evaluation datasets；同时为保护仍在轨 academic satellite 的 operational security，暂不公开完整 communication protocol 和 telemetry platform 源码，计划在卫星在轨阶段结束并通过 provider review 后发布到 GitHub（来源：Open Science）。

## Ethical Considerations

论文说明 LPG 会增强 individual users 对 unauthorized tracking 的保护，但也可能提高合法监管复杂度。设计上遵循 GDPR data minimisation，让用户控制 disclosure level，同时允许 MNO enforce regional restriction policies，并保持 lawful intercept compatibility（来源：Ethical Considerations）。

实验使用研究团队控制的设备，不涉及不知情用户；只收集 feasibility evaluation 所需 timing 和 performance metrics，并匿名化 identifiers（来源：Ethical Considerations）。作者还说明对现有 satellite protocols 的漏洞进行了 responsible disclosure，并因 BUPT-3 仍在轨运行而选择性保留 satellite-specific code（来源：Ethical Considerations）。

## A. Security Analysis

### A.1 Theorem 10: Definition and Proof

Appendix A.1 形式化 Identity-Hiding Game。证明通过 hybrid games 将真实协议中的 TokUE 替换为 unlinkability simulator 输出，将 OAKA ephemeral/session keys 替换为随机值，并将 ZKLP proof 替换为 zero-knowledge simulator 输出，最终证明 SNO 视图与 challenge bit 无关，因此 identity-hiding advantage 至多为 \(\epsilon_1+\epsilon_2+negl(\lambda)\)（来源：Figure 16，Appendix A.1）。

对于 trajectory inference，论文使用 periodic reattachment、randomized timing 和其他用户产生的混淆事件来界定链接概率；当 \(W_d/P>0.03\)、\(N_U>40\) 时，候选事件数 \(N_D>2\)，若 \(N_{attach}>6\)，正确重构识别性轨迹的概率低于 0.01（来源：Appendix A.1）。

### A.2 Theorem 11: Definition and Proof

Appendix A.2 形式化 Location-Obscurity Game。证明将 SCAC proofs 替换为 zero-knowledge simulator 输出，将 aggregate usage table 中的 \(H(secret_j)\) 替换为随机值，并利用 aggregate sum ambiguity 说明 MNO 难以从 \((K_i,Z_i)\) 和 AggTable 中识别具体用户 session subset（来源：Figure 17，Appendix A.2）。

论文给出部署参数示例：当 \(n_{sess}=4096\)、session group duration \(T \ge 20s\)、claim ratio \(k/n_{sess}\in[1/150,1/2]\) 时，identity hiding advantage 可忽略，trajectory linking probability 对超过 6 次 attachments 的轨迹低于 0.01，location obscurity advantage 由 aggregate ambiguity 的指数项控制且可忽略（来源：Appendix A.2）。

### A.3 Additional Threat Analysis

论文承认 LPG 主要解决 NAS and above 的 protocol-layer privacy，不建模 physical/signal-layer side channels；作者建议结合 identifier changing、signal randomization、encryption、phantom routing 和 fake traffic 等物理层防护（来源：Appendix A.3）。若 SIM 被克隆或状态被操纵，TokUE one-time-use 会受影响；缓解方法是 MNO 在 settlement 中跨 SNO 检测同一 TokUE nonce 或 \(H(secret)\) 的 reuse，并快速撤销 compromised credentials（来源：Appendix A.3）。对于 SNO 与 MNO active collusion，LPG 与 LOCA、PGPP、PGUS 类似不能防止泄露，只能依赖 non-collusion 假设和跨境法律框架约束（来源：Appendix A.3）。