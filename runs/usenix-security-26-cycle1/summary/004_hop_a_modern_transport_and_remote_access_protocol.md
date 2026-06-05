## 总体概括

这篇文章的大致领域是安全远程访问协议与加密传输协议设计。它要解决的问题是：SSH 自 2006 年标准化以来虽然仍是服务器远程访问的事实标准，但其协议复杂度、host authentication、credential forwarding、隐私泄露、roaming/intermittent connectivity、constrained environment 支持和 post-quantum forward secrecy 等方面都难以满足现代需求。

作者提出 Hop，一个 clean-slate 的现代 transport and remote access protocol。Hop 由三层组成：Hop Transport、Hop Tubes 和 Hop Remote Access。Hop Transport 使用基于 Noise Protocol Framework 的固定版本化握手、ML-KEM post-quantum key establishment、Cyclist/Keccak duplex construction 和 lightweight certificates；Hop Tubes 在 UDP 上提供可靠与 best-effort 的 multiplexed “tubes”；Hop Remote Access 提供 shell、command execution、TCP/UDP forwarding，以及通过 Authorization Grant Protocol 实现 secure delegation。

重要成果包括：Hop 的 Go reference implementation 约 18K LoC，而 OpenSSH 为约 130K LoC；Hop session establishment 在美国、欧洲、亚洲测试中均比 SSH 更快，Hop Hidden Mode/Discoverable Mode 分别需要 5/6 round-trips，而 SSH 需要 12 round-trips；在 file transfer 中 Hop 与 SSH NewReno 吞吐接近但低于 SSH CUBIC；在 Vim keystroke latency 中 Hop 呈现更紧凑、更低的延迟分布，用户交互响应性更好（来源：正文，Section 4；Figure 6；Figure 8；Figure 9）。

## 1. Introduction

作者首先指出 SSH 是 TLS 之后最广泛使用的 cryptographic network protocols 之一，用于 remote shell access 和 cleartext protocol tunneling，例如 rsync。尽管 SSH-2 曾修复 SSH-1 的若干安全问题并于 2006 年标准化，但之后 SSH 已分散到 20 个 RFC，并持续暴露出协议和实现层面的缺陷（来源：正文，Section 1）。

论文总结了 SSH 的主要问题：cryptographic downgrade attacks、privacy leaks、user/host authentication 缺陷、trust-on-first-use 的 host key 验证失败、OpenSSH 实现复杂并偏离 SSH-2 protocol、Dropbear 等轻量实现存在 remotely exploitable vulnerabilities。现有改进如 Mosh、Guardian Agent、SSH over QUIC/HTTP3 等都只是局部修补，未形成广泛替代（来源：正文，Section 1）。

本文的贡献有三点：系统化现代 remote access protocol 的设计需求；提出 Hop 这个三层协议组合；在 geographically distributed testbed 上评估 Hop，展示其与 OpenSSH 可比的吞吐、更快的 connection establishment 和更好的 terminal responsiveness（来源：正文，Section 1）。

## 2. Protocol Requirements

### 2.1 Simple Cryptographic Protocol

作者认为 SSH 的复杂性和 handshake transcript 保护不足导致 downgrade attacks 与 protocol logic bugs。Hop 的 Requirement 1 是：handshake 必须提供 downgrade resistance、handshake integrity、session uniqueness 和 replay resistance，并使用 fixed, versioned cryptographic primitives，不做 in-band negotiation；任何不支持的版本或参数都应导致显式 handshake failure（来源：正文，Section 2.1）。

### 2.2 Trustworthy Host Identification

SSH 主要依赖 trust-on-first-use，但用户经常盲目接受 server host key，专家也难以可靠验证。Hop 的 Requirement 2 是：客户端必须能在首次连接和后续连接中可靠验证服务器身份，身份验证失败时必须拒绝连接；该性质还要能抵抗 active network adversary 和 handshake initiator long-term authentication key compromise，即 KCI 场景（来源：正文，Section 2.2）。

### 2.3 Extensible Client Verification

SSH 缺少原生机制来支持现代 enterprise authentication，如 single-sign-on、OAuth、FIDO2 或 passkeys。Hop 的 Requirement 3 是：协议需要原生支持利用 out-of-band trust relationship 的 client authentication，并在 long-term identity compromise 或 unauthorized delegated authority reuse 下失败，且要支持 intermediate hosts 或 delegated actions（来源：正文，Section 2.3）。

### 2.4 Privacy and Confidentiality

SSH 会成为 public key oracle：攻击者无需证明持有私钥就可探测某 public key 是否被服务器接受。Hop 的 Requirement 4 是：服务器不能成为 active adversary 的 oracle；还要对 passive observers 隐藏 SNI 等 private information，并提供 client identity hiding with forward secrecy，尤其不能向 unknown/unauthenticated servers 泄露客户端身份（来源：正文，Section 2.4）。

### 2.5 Secure Credential Delegation

SSH 的 ssh-agent forwarding 会让 delegate machine 代表用户执行任意操作，root 权限进程可滥用 forwarded credentials。Hop 的 Requirement 5 是：支持 secure client credential delegation，不暴露 long-lived credentials；delegated credentials 必须绑定到具体 user、action、target 和 validity period，且在 delegate hosts compromised 时也不能超出授权范围复用（来源：正文，Section 2.5）。

### 2.6 Secure Transport for Unreliable Traffic

作者借鉴 QUIC 和 Mosh，指出 UDP 能支持 roaming、intermittent connectivity、fast session resumption，以及 UDP-based applications。Hop 的 Requirement 6 是：协议要支持 unreliable networks 上的 secure communication，同时防止 unauthenticated adversary 触发服务器发送大于请求的响应；roaming 与 intermittent connectivity 不能破坏认证或导致 session hijacking/spoofing（来源：正文，Section 2.6）。

### 2.7 Constrained Environment Support

(D)TLS 和 QUIC 对 embedded devices 仍过重，X.509/ASN.1 解析复杂。Hop 的 Requirement 7 是：协议应能在 computationally constrained environments 中运行，不要求复杂 parsing 或 validation logic；credentials 要有 fixed deterministic validation path 和 bounded size，以降低实现复杂度攻击面（来源：正文，Section 2.7）。

### 2.8 Post-Quantum Security

鉴于 secure-channel protocols 正在迁移到 post-quantum key establishment，Hop 的 Requirement 8 是：必须提供 post-quantum forward secrecy，防止 “harvest now, decrypt later”；长期认证密钥泄露不应回溯破坏历史会话机密性（来源：正文，Section 2.8）。

## 3. Threat Model

作者假设 Network Adversary 能观察全部流量、干扰 packet delivery、篡改 message contents/timing、扫描服务、重放或降级 handshake，并滥用 UDP amplification。Endpoint Adversary 可 compromise semi-trusted delegate hosts、窃取 long-term private keys、获取已签发的 intent-grant credentials，或利用 parsing/memory-safety vulnerabilities。作者还考虑 quantum adversary 记录今天的 encrypted traffic 并在未来尝试解密（来源：正文，Section 3）。

## 4. Hop Protocol Overview

Hop 由三个 sub-protocols 组成。Hop Transport 是轻量 cryptographic transport layer，在 UDP 上运行，使用 single duplex construction 支撑 symmetric cryptography，并把可靠性与排序交给上层。Hop Tubes 在单个 transport connection 上提供 multiplexed reliable 和 best-effort tubes。Hop Remote Access 则在上层实现 remote shell、secure identity forwarding、IP roaming、improved client authentication、automatic server certificate issuance 和 short-lived client certificates（来源：Figure 1）。

Hop 的 Go implementation 约 18K LoC：Transport 6K、Tubes 2K、Remote Access 5K、Tests 5K；作者用 cloc 统计。这个规模被用来支持其“比 OpenSSH 更小、更易审计”的论点（来源：正文，Section 4）。

## 5. Hop Transport Protocol

Hop Transport 的目标是在两个 mutually authenticated endpoints 之间建立 lightweight cryptographically protected channel。与 TLS、SSH、QUIC 的 cryptographic agility 不同，Hop 采用 static set of lightweight cryptographic primitives，并通过 protocol versioning 适配未来密码学更新，从而避免 in-handshake negotiation 带来的 downgrade 风险（来源：正文，Section 5）。

### 5.1 Connection Establishment

Hop Transport 支持两种模式：Discoverable Mode 使用改造后的 Noise XX handshake；Hidden Mode 使用基于 PQNoise IK 的 handshake。Discoverable Mode 在标准 XX 上增加一个 round-trip，用于防 DoS amplification 并加入 ML-KEM post-quantum forward secrecy；Hidden Mode 要求客户端预先通过 out-of-band 方式知道 server static key，因此可在 single round-trip 中完成并对 scanners/unauthenticated clients 隐身（来源：Figure 2；正文，Section 5.1）。

Hop 使用 ML-KEM 做 ephemeral post-quantum key establishment，同时仍用 static Diffie-Hellman keys 做 authentication，以分离 post-quantum forward secrecy 与身份认证目标。对 symmetric cryptography，Hop 使用 Cyclist duplex construction instantiated with Keccak；duplex object 用于 PRF、hash、AEAD、MAC、KDF 和 ratchet operations，减少代码量和工作内存（来源：正文，Section 5.1）。

### 5.2 Discoverable Mode Handshake

Discoverable Mode 先发送 Client Hello，包含 client ML-KEM ephemeral encapsulation key；Server Hello 返回 ML-KEM encapsulated shared secret 和 handshake cookie。cookie 是 authenticated-encryption block，绑定 client KEM key、IP 和 port，使服务器在客户端证明自己维护状态前无需保存 half-open state；Server Hello 大小与 Client Hello 相当，以降低 UDP amplification 风险（来源：Figure 2；正文，Section 5.2）。

随后 Client Acknowledgement 会回传 cookie、发送 Diffie-Hellman ephemeral public key，并在加密状态下包含 hostname/SNI，从而对 passive eavesdroppers 隐藏 SNI。Server Authentication 包含 connection ID、encrypted server certificate chain 和 certificate authentication tag；Client Authentication 对称完成客户端认证。完成后双方拥有相同 handshake transcript、ML-KEM ephemeral shared secret 和 Diffie-Hellman results，并可用于后续 transport messages（来源：Figure 2；正文，Section 5.2）。

### 5.3 Hidden Mode Handshake

Hidden Mode 基于 PQNoise IK，但使用 Hop certificates 中的 Diffie-Hellman static keys 做认证。客户端的首个 Client Request 包含 client ephemeral ML-KEM key、由 server static ML-KEM key encapsulate 的 shared secret、encrypted client certificate chain、authentication tag 和 encrypted timestamp。timestamp 用于防 replay；服务器对不知道 server key 或认证失败的客户端不响应，因此能保持 hidden（来源：Figure 2；正文，Section 5.3）。

Server Response 包含对 client ephemeral KEM key 的 ciphertext、encrypted server certificate chain、authentication tag 和 connection ID。完成后，其安全保证与 Discoverable Mode 相同，但少一次往返，并天然抵抗 unauthenticated probing（来源：Figure 2；正文，Section 5.3）。

### 5.4 Handshake Failure

Hop 的 handshake 设计中除 rejection、timeout、error 外没有分支。失败时双方丢弃 local state 并保持沉默；若是 certificate validation failure，双方仍完成握手，但 rejecting party 会立即发送加密的 Connection Close message，以防 UDP spoofing（来源：正文，Section 5.4）。

### 5.5 Key Derivation

成功握手后，client 和 server 拥有一个 post-quantum safe shared secret，以及由 client/server static keys 派生的 Diffie-Hellman results。Hop Transport 使用 duplex object 派生两把方向性 encryption keys：client-to-server 和 server-to-client（来源：正文，Section 5.5）。

### 5.6 Identity and Authentication

Hop 使用 lightweight certificates 同时认证 client 和 server。证书链总是 linear，最多三层：leaf、intermediate、root；certificate authentication message 被限制在 1400-byte MTU 内，以避免跨 L4 packet boundaries 重组。Hop certificates 只支持每个字段一个固定算法或 scheme，避免 X.509 arbitrary extensions 的复杂解析路径（来源：正文，Section 5.6；Table 1）。

#### 5.6.1 Automatic Server Certificate Issuance

Hop 支持基于 ACME 的 automatic certificate issuance。Certificate Requester 通过 Discoverable Mode 连接 CA，提交 server identifier，例如 domain name，以及验证所需信息。CA 向 requester 提供 256-bit challenge string 和 Hop client KEM key，requester 在目标 domain 上运行 Hop server，并创建 authorization grant 允许 CA 通过 Hidden Mode 取回 challenge；验证成功后 CA 为该 identifier 和 public key 签发 certificate（来源：Figure 3；正文，Section 5.6.1）。

该机制让 Hop 在首次连接时也能通过 PKI chain 验证 server identity，而不是依赖 trust-on-first-use（来源：Figure 3；正文，Section 5.6.1）。

#### 5.6.2 Client Authentication

Hop 要求所有 handshakes 都进行 client authentication。它支持三类 client certificates：CA-Signed Client Certificates，适合 enterprise short-lived certificates；Self-Issued Client Certificates，类似 SSH public key 分发；Ephemeral Client Certificates，用于 Hop delegation scheme。Hop 也支持 authorized_keys file 形式的 static authentication（来源：正文，Section 5.6.2）。

### 5.7 Session Establishment

Hop Transport connection 建立后，server 通过 certificate-based verification 认证 client；若 client 被授权访问 network services，则 Hop session 完全建立，server 开始处理 service requests（来源：正文，Section 5.7）。

## 6. Hop Tubes Protocol

Hop Tubes 位于 Hop Transport 之上，为应用提供 encrypted and authenticated transport 上的 multiplexed logical channels。每个 tube 可以是 reliable 或 best-effort，并带有 tube type，如 remote command execution、network proxy 或 port-forwarding control。Hop Tubes 借鉴 QUIC stream multiplexing 和 SSH channel multiplexing，但不实现 Nagle’s algorithm，以降低 remote shell 这类交互应用的延迟（来源：正文，Section 6）。

每个 tube frame 封装在 Hop Transport message 的 Encrypted Data 内；Tube ID 唯一标识 tube。与 QUIC 类似，client-initiated tubes 使用奇数 Tube IDs，server-initiated tubes 使用偶数 Tube IDs；与 QUIC 不同，tube creation 是显式的，便于应用层拒绝 unsupported tube types（来源：正文，Section 6；Figure 10；Figure 11）。

### 6.1 Tube Creation

Tube creation 使用 single round-trip handshake。initiator 发送设置 REQ bit、Frame Number 为 0 的 Tube Initiation Request，其中包含非协商的 Tube ID 和 tube type；responder 返回 Tube Initiation Response 表示接受。由于 frame 包含 Frame Number 且整体在 Hop Transport message 内被认证和加密，sequence number spoofing 不可行（来源：正文，Section 6.1）。

### 6.2 Tube Closing

Tube closing 不会关闭整个 Hop connection。Hop Tubes 使用类似 TCP 的 four-way FIN-ACK/FIN-ACK handshake。Tube ID 可在同一 Hop connection 内复用，但发起方必须管理 odd/even ID，并在 tube 关闭后保留该 ID 至少 4 倍 measured RTT，以避免重复创建冲突（来源：正文，Section 6.2）。

### 6.3 Reliable Transport

Reliable Hop Tubes 使用 acknowledgment-based loss detection 和类似 NewReno 的 congestion control（来源：正文，Section 6.3）。

#### 6.3.1 Loss Recovery

Hop 使用 duplicated acknowledgments 检测丢包，并结合 Retransmission Timeout。由于 Hop 的 Frame Numbers 被加密，网络设备无法像 TCP 那样观察并重排，因此 Hop 预期 packet reordering 更常见；作者将 reordering threshold 经验设为 10，而不是 TCP 常见的 3 duplicate acknowledgments。RTO 使用 exponentially weighted moving average 平滑 RTT，新 RTT sample 权重为 1/8；RTO 设为 smoothed RTT 的 9/8。若 RTO 超过 10 秒，sender 从 retransmission list 移除对应 frames（来源：正文，Section 6.3.1）。

#### 6.3.2 Congestion Control

Hop 的 congestion control 类似 TCP NewReno，包含 Slow Start、AIMD 和 Fast Recovery。congestion window 以 frames 而非 bytes 计，最小 10 frames，最大 1000 frames。Slow Start 从 10 frames 开始，每 RTT 翻倍；首次 loss 时 slow start threshold 设为当前 window 的一半并退出 Slow Start。loss 发生时，Hop 将 window 保守降至当前大小的 25%，但不低于 10 frames。作者承认 Hop 当前没有 pacing，会造成短期 bursts 和 transient congestion，pacing 与 pluggable congestion-control interface 留作 future work（来源：正文，Section 6.3.2）。

## 7. Hop Remote Access Protocol

Hop Remote Access 建立在 Hop Transport 和 Hop Tubes 之上，提供比 OpenSSH 更小的 remote access implementation。作者报告 Hop 总实现为 18K LoC Go，而 OpenSSH 为 130K LoC C。除底层安全属性外，Hop Remote Access 主要新增 secure identity forwarding、roaming 和 intermittent connectivity 支持（来源：正文，Section 7）。

### 7.1 Remote Access Services

Hop Remote Access 初始支持四类服务：remote login shell、specific command execution、local port forwarding、remote port forwarding。一个 Hop Session 可同时包含多个服务，例如 remote shell 加 port forwarding。session duration 与 remote login shell 或 executed command 生命周期绑定；若 headless mode 启动，则 session 持续到 client 手动终止。除 TCP 和 Unix domain socket forwarding 外，Hop 还用 best-effort tubes 支持 UDP port forwarding（来源：正文，Section 7.1）。

### 7.2 Secure Delegation

作者指出 SSH agent forwarding 不是 first-class secure delegation，而是让 remote third-party machine 上有 root 权限的任意进程可代表用户行动。Hop 遵循 Secure Delegation Principle：delegate 只能在 principal 可验证并约束 intent 后，在 principal authority 下行动。intent 包含 who、what、when、to whom，即 delegate 身份、允许动作、时间窗口和 target identity。Figure 4 展示了用户确认对话框：例如允许 bob.cloud.com 以 alice 身份在 private.server.com 上执行特定命令，持续 1 分钟（来源：Figure 4；正文，Section 7.2）。

### 7.3 Authorization Grant Protocol

Authorization Grant Protocol 涉及三方：Principal，即持有 long-term credentials 的 trusted user machine；Delegate，即 semi-trusted machine 上的 Hop client；Target，即 Delegate 想访问的 Hop server。authorization grant 是 short-lived、single-use、pre-approved token，也称 intent，使 Target 获得密码学保证：Principal 授权 Delegate 在有限时间内执行特定动作（来源：Figure 5；正文，Section 7.3）。

协议流程是：Principal 与 Delegate 先建立 Hop Session；Delegate 发送 Intent Request，包含请求动作和 Ephemeral Client Certificate；Principal 请求用户批准。若用户批准，Principal 通过 Delegate 代理与 Target 建立 handshake，并向 Target 发送 Intent Communication。Target 检查该 Principal 是否允许此动作，若允许则创建 in-memory authorization grant 并返回 Intent Confirmation；Delegate 随后用自己的 identity 与 Target 建立 Hop Session 并执行动作。grant 在使用后或超时后失效，每个 approved action 至多执行一次（来源：Figure 5；正文，Section 7.3）。

该机制使 delegation non-transitive、time-bound、non-replayable，并可扩展到 multi-hop delegation chains，而不向 semi-trusted environments 暴露任何 credentials 或 keys（来源：正文，Section 7.3）。

## 8. Evaluation

作者评估 Hop 的 security properties 和 performance。Performance 部分覆盖 session establishment latency、throughput 和 terminal responsiveness；作者强调目标不是击败 OpenSSH，而是证明 Hop 是可在真实环境运行的完整实现（来源：正文，Section 8）。

### 8.1 Security Requirements

作者逐条映射 Hop 如何满足 Section 2 的 8 个 requirements。Requirement 1 由 fixed versioned handshake、no in-band negotiation、Noise authenticated messages 和 duplex transcript integrity 满足。Requirement 2 由 server/client certificates 和 ACME-like issuance 支持，避免首次连接 MITM。Requirement 3 由 key vending machine、SSO/MFA backed short-lived client certificates，以及 Authorization Grants 支持。Requirement 4 通过加密 certificates、SNI 和身份信息，以及 Hidden Mode 对 unauthenticated probes 不响应来实现。Requirement 5 由 Authorization Grant Protocol 提供 fine-grained、time-limited action control。Requirement 6 由 stateless cookie、authenticated first request、encrypted Connection IDs 和 Hop Tubes 的 reliable/unreliable traffic 支持。Requirement 7 由 bounded lightweight certificates 和 deterministic validation path 支持。Requirement 8 由 ML-KEM post-quantum key establishment 提供 “harvest now, decrypt later” 防护（来源：正文，Section 8.1）。

### 8.2 Performance

实验设置中，作者在 US、Europe 和 Asia 部署三台 cloud-based Hop servers，使用位于 US、通过 WiFi 连接的 client 对 Hop 与 SSH 进行对比。SSH evaluation 使用 ChaCha20-Poly1305，以避免 cryptographic hardware acceleration 影响结果（来源：正文，Section 8.2）。

Session establishment 实验测量建立 non-interactive shell 并执行初始命令的 time to shell。每个 host 进行 300 次 session establishments，并在协议间轮换。Hop Hidden Mode 需要 5 round-trips，Hop Discoverable Mode 需要 6 round-trips，而 SSH 需要 12 round-trips。Figure 6 显示 Hop 在各地区均更快、更稳定：USA RTT 为 69 ms，Hop-D/Hop-H/SSH 约为 0.47/0.40/1.18 s；Europe RTT 为 144 ms，约为 0.93/0.78/2.50 s；Asia RTT 为 186 ms，约为 1.15/0.98/2.05 s（来源：Figure 6）。

File transfer 先在 Mininet 控制环境中评估 1 GB random data transfer，初始 bottleneck link 设置为 100 Mb/s bandwidth、10 ms delay、0 ms jitter、0% loss。Hop 与 SSH over TCP NewReno 的网络利用相近，但在 bandwidth variation 下 throughput 约低 40%；整体表现出与 SSH 可比的 consistent reliability（来源：Figure 7；正文，Section 8.2）。真实环境中，作者使用 rsync 从 US workstation 向全球服务器发送 10 MB、100 MB、1 GB 文件，每个 transfer 至少重复 50 次并持续三天。Figure 8 显示 Hop 吞吐稳定、可预测，尤其小文件上接近 SSH NewReno；SSH CUBIC 在所有地区和文件大小上总体吞吐最高，尤其 US 近距离场景（来源：Figure 8；正文，Section 8.2）。

Keystroke latency 定义为按键到屏幕显示字符的时间。作者在已建立 session 上以 150 ms keystroke interval 测量，在 Vim 中用 Typometer 记录延迟，并遵循 SSH3 evaluations 的方法。Figure 9 显示 Hop 的 latency distribution 更紧凑，值更接近 actual RTT；作者将其归因于 Hop 使用 UDP 避免 Nagle’s algorithm 和 head-of-line blocking，以及 lightweight framing 和 fast processing pipeline。Hop 没有实现 Mosh 式 speculative keystroke prediction，但仍获得更稳定的交互响应（来源：Figure 9；正文，Section 8.2）。

## 9. Conclusion

论文总结说，Hop 是对 remote access protocol 的重新设计：它通过固定且现代的 cryptographic choices、Noise-based handshake、lightweight certificates 和 mutual authentication 避免 SSH 的复杂性；通过 Authorization Grant Protocol 原生支持 secure identity forwarding；并维持 SSH 的核心功能。评估表明 Hop 的 Go implementation 在真实环境中可用，具备更快的 connection establishment、更好的 terminal responsiveness，以及与 SSH NewReno 可比的吞吐，但其 UDP congestion control 和 pacing 仍有改进空间（来源：正文，Section 9；Figure 6；Figure 8；Figure 9）。

## Ethical Considerations

作者的实验只使用自己控制的 DigitalOcean accounts 和 infrastructure，没有收集个人或用户数据，也没有探测其他 tenants。潜在风险包括 shared infrastructure 负载、对其他 tenants 的非预期干扰，以及 Hop 若过早部署可能带来的 insecure deployment。缓解措施包括限制 traffic volumes、监控异常资源使用、不与其他 tenants 交互，并且 Hop 未公开部署在承载敏感数据的服务器上（来源：正文，Ethical Considerations）。

## Open Science

作者公开 artifacts，包括 Hop client/server source code、复现 Figure 7 的 Mininet simulation scripts、session establishment/file transfer/keystroke latency measurement scripts、plotting scripts、datasets/results 和 README。Artifacts 地址为 Zenodo DOI `10.5281/zenodo.17953397`；由于 cloud experiments 使用 DigitalOcean infrastructure，作者只提供 scripts 和 configuration files，而不重新分发商业 cloud instances（来源：正文，Open Science）。