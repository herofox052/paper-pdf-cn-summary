## 总体概括

这篇文章的大致领域是 cloud FPGA security，重点研究 AMD UltraScale(+) FPGAs 在 Amazon EC2 F1/F2 FPGA instances 中的低层配置接口安全。

它要解决的问题是：CSP 通过 shell、verification pipeline 和 runtime monitoring 限制用户设计，但这些防护没有充分覆盖 ICAP 与 internal JTAG 这类低层硬件接口。作者发现普通 cloud FPGA 用户可以先获得 ICAP 控制权，再通过 ICAP 动态实例化 MASTER_JTAG，从而远程访问 eFuses。

研究动机是：cloud FPGA 用户虽然不拥有物理设备，却能上传自定义硬件设计；如果低层配置与调试接口可被用户设计触达，就可能绕过 Fence 1-3 的静态检查和 bitstream 生成控制，并导致比传统 DoS 更持久的硬件级破坏。

作者的核心方法是一个两级 privilege escalation path：Level 1 通过在用户 reconfigurable region 中实例化 ICAPE3 primitive 获得 configuration engine access；Level 2 利用该 ICAP 写入配置帧，动态实例化 MASTER_JTAG primitive，获得 remote JTAG access，进而读取或写入 eFuse registers（来源：Figure 3）。

重要成果包括：作者在 Amazon EC2 F1 和 F2 instances 上验证普通用户权限下可获得 ICAP/JTAG 相关能力；展示 ICAP 可注入通常被 CSP verification 阻止的 malicious circuitry，例如 15-LUT ring oscillator；在本地受控环境验证写 eFuses 可强制 FPGA 只接受攻击者密钥加密/认证的 bitstreams，形成 FPGA ransomware；AWS 后续已阻止 customer designs 使用 ICAPE3 primitive，AMD 发布 design advisory（来源：正文，Section 5、Section 6、Ethical Considerations）。

## 1. Introduction

作者指出，FPGAs 已进入 cloud computing 市场并形成 billion-dollar industry，典型用途包括 AI、medical imaging、signal processing、defense、aerospace 等（来源：正文，Section 1）。Cloud FPGAs 的核心风险在于用户设计运行在 CSP 拥有的硬件上，可能造成 DoS、硬件损坏或破坏隔离，因此 CSP 通常通过 abstraction layer、verification pipeline、Design Rule Checks，以及 runtime monitoring 来限制用户。

本文的关键发现是：普通用户可在 AMD cloud FPGA 中获得 ICAP 访问，再进一步获得 JTAG 访问。ICAP 允许从正在运行的设计内部访问 FPGA configuration engine；JTAG 则能访问 eFuses。攻击者可写入 AES/RSA 相关 eFuse security settings，使设备未来只能接受攻击者控制密钥的 encrypted/authenticated bitstreams，从而把 CSP 锁在自有设备之外，形成 FPGA ransomware（来源：正文，Section 1）。

贡献包括三点：提出 cloud FPGA privilege escalation path；在 Amazon EC2 F1/F2 上开展 case studies，验证普通 cloud user 权限下的 ICAP/JTAG escalation、传统 cloud FPGA attacks 的重新启用，以及 ransomware attack 的可行性；提出多层 countermeasures 并讨论更广泛的 ICAP/JTAG 风险（来源：正文，Section 1）。

## 2. Technical Background

本节介绍 AMD UltraScale(+) FPGA 的配置、security primitive、SSI architecture 和 cloud FPGA 防护模型，为后续攻击链提供背景。

### 2.1 FPGA Fundamentals

FPGA 由 LUTs、FFs、DSP blocks、BRAMs 和 programmable routing 构成，形成可重构 FPGA fabric。用户通过 HDL/RTL 描述设计，经 synthesis、technology mapping、implementation，最终生成 bitstream；AMD 工具链还支持 Design Checkpoints (DCPs)，用于保存设计中间状态（来源：正文，Section 2.1.1）。

配置过程通过 SelectMAP、ICAP 或 JTAG 等 configuration interfaces 把 bitstream 写入 fabric。AMD UltraScale(+) 中配置数据以 frames 为最小可寻址单位，每个 frame 包含 93 个 32-bit words（来源：正文，Section 2.1.2）。

Partial Reconfiguration 允许运行时只修改部分区域。ICAP 在这里尤其关键，因为它使 FPGA 能从设计内部访问 configuration engine 并修改自身功能。AMD 文档称 ICAPE3 应位于 static part，不能通过 partial reconfiguration 改变；本文后续正是验证该假设在实际 cloud flow 中不足以构成安全边界（来源：正文，Section 2.1.3）。

### 2.2 FPGA Security

AMD UltraScale(+) 使用 AES 做 bitstream encryption，RSA 做 bitstream authentication。eFuses 是 non-volatile、one-time-programmable cells，用于存储 cryptographic keys 和 security policies；每个 FPGA 还有 factory-programmed 96-bit Device DNA（来源：正文，Section 2.2.1）。

关键安全位位于 FUSE_SEC 和 FUSE_CNTL。FUSE_SEC 可强制 bitstream 必须 AES-encrypted 和/或 RSA-authenticated；FUSE_CNTL 可禁止 readback 或进一步修改 eFuse settings。eFuses 只能通过 JTAG 读写，而 internal MASTER_JTAG 允许从设计内部访问 JTAG，这使其成为本文 privilege escalation 的关键目标（来源：正文，Section 2.2.1）。

### 2.3 SSI Devices

Amazon F1/F2 使用 Virtex UltraScale+ SSI devices。SSI 可把最多 4 个 FPGA chiplets 通过 silicon interposer 组合成一个 virtual device，并划分为多个 Super Logic Regions (SLRs)（来源：正文，Section 2.3；Figure 1）。

每个 SLR 有独立 configuration engine、ICAP 和 JTAG circuitry。配置链是 daisy-chained，primary SLR 可向下游 SLR 传播配置数据；但某个 SLR 不能访问链上游 SLR 的 configuration engine。这一单向依赖决定了攻击者只能控制可达的 downstream SLRs（来源：正文，Section 2.3）。

### 2.4 Cloud FPGAs

CSP 将部分 FPGA 区域保留给 shell，负责 PCIe、host communication 和用户逻辑配置。Amazon F1/F2 的 shell 占用低两个 SLR，并占用对应 ICAP 位置，只留下 SLR 2 的 ICAP 可由用户区域触达；两种 FPGA 都有 3 个 SLR，SLR 1 是 primary SLR（来源：Figure 2）。

用户通过 HDK 构建设计，生成 DCP 后上传到 CSP-controlled server。CSP 进行 verification checks 并生成 FPGA image/bitstream；用户通常不能直接获得最终 bitstream，也不能直接编程 FPGA（来源：正文，Section 2.4）。

#### 2.4.1 Cloud FPGA Defences

作者采用 La et al. 的四层 security fences：Fence 1 在用户设计上做 verification checks，例如检测 combinatorial loops、unrouted nets、禁止特定 primitive；Fence 2 确保 bitstream generation 由 CSP 完成；Fence 3 限制 programming 只能经 CSP hypervisor；Fence 4 在运行时监控 power、temperature 等，并可 clock gating 或关闭 FPGA（来源：正文，Section 2.4.1）。

#### 2.4.2 Cloud FPGA Attacks

已有攻击包括 malicious electrical circuitry、ICAP attacks 和 fingerprinting attacks。Malicious electrical circuitry 通常使用 ring oscillators 或 high fan-out nets 做 power wasting、DoS、accelerated aging、fault injection 或 side-channel sensing（来源：正文，Section 2.4.2）。

ICAP attacks 可读回 configuration/user data，也可重写可达 SLR 中的配置，插入 hardware Trojans 或破坏 tenant/CSP shell 隔离。Fingerprinting attacks 则试图识别物理 FPGA，用于 targeted attacks 或 fleet profiling；本文后续通过读 Device DNA 使 fingerprinting 变成 100% accurate（来源：正文，Section 5.2）。

## 3. Privilege Escalation Overview

本节给出攻击模型和两级权限提升流程。攻击者是普通 remote cloud FPGA user，只拥有 vendor-provided tools 和部署设计的常规权限；CSP 的客户验证只需信用卡和邮箱，不要求身份文件。攻击者需要理解 AMD bitstream 的高层结构，如 command sequences 和 frame structure，这些来自官方文档和已有研究（来源：正文，Section 3）。

Level 0 是 regular access：CSP 先加载 shell，用户随后通过 shell 配置自己的设计。此时攻击受 CSP verification 和 runtime defenses 限制，只能部署能通过检查的设计（来源：Figure 3）。

Level 1 是 configuration engine access：攻击者在用户设计中实例化 ICAPE3，获得 ICAP write/read access。ICAP write access 可把任意 configuration commands 注入 configuration engine，从而绕过 Fence 1-3，在部署后再配置被禁止的 malicious circuitry；ICAP read access 可读配置和用户数据，破坏隔离（来源：Figure 3；Figure 4）。

Level 2 是 JTAG access：由于 AWS verification 会阻止直接实例化 MASTER_JTAG，攻击者先通过 Level 1 的 ICAP 写配置帧，再动态实例化 MASTER_JTAG。获得 internal JTAG 后，攻击者可读写 eFuse memory，包括安全关键寄存器，从而造成 reset 后仍存在的 persistent compromise（来源：Figure 3）。

## 4. Implementation and Technical Challenges

作者在 Amazon EC2 F1/F2 上评估实现可行性。F1 使用 AMD Virtex UltraScale+ VU9P，F2 使用 VU47P。两平台差异较小，但核心技术挑战一致（来源：正文，Section 4）。

### 4.1 Configuration Engine Access (Level 1)

作者发现，尽管 AMD 文档建议 UltraScale FPGA 只实例化一个 ICAPE3，且 ICAP/MASTER_JTAG 应留在 static design 中，vendor tools 并未硬性阻止在未被 shell 占用的 secondary SLR 放置额外 ICAP；AWS verification pipeline 也未检查并禁止 ICAPE3 primitive（来源：正文，Section 4.1）。

#### 4.1.1 Loss of Daisy Chain Connection

挑战是：在 secondary SLR 中激活 ICAPE3 会打断 configuration engines 之间的 daisy chain，导致 primary SLR 的 ICAP 不再能继续配置该 SLR，且后续 restart commands 无法到达，使 secondary SLR 保持冻结（来源：正文，Section 4.1.1；Figure 5）。

解决方案是手动约束 placement/routing：把控制 ICAP 的 circuitry 放在较早配置且能正常 restart 的其他 SLR，只让 wire 连接到目标 SLR 的 ICAP；同时避免使用 bitstream 中位于 ICAPE3 frames 之后的 gates/wires。作者的 ICAP control circuitry 只有 1931 gates，因此这种 placement constraint 在实验中不是关键瓶颈（来源：正文，Section 4.1.1；Figure 5；Figure 6）。

#### 4.1.2 Generating Payload Frames

挑战是 AMD UltraScale(+) bitstream format 专有，vendor tooling 不直接支持生成只包含 MASTER_JTAG 等恶意修改的 minimal frame manipulations。作者通过生成两个本地 bitstreams：一个包含 payload，一个不包含 payload，然后比较 frames 差异，提取只会配置 malicious circuitry 的 frame set（来源：正文，Section 4.1.2）。

为分析 bitstream，作者使用 Bitfiltrator 提取 frame content，并构造 manipulation bitstream 覆盖差异 frames。Appendix Listing 1 展示了一个 frame manipulation bitstream：写入 1 个 frame 时使用 93 个 32-bit data words，并跟随 93 个 mandatory dummy words，同时包含处理写入和恢复运行所需的 configuration commands（来源：Listing 1）。

### 4.2 JTAG Access (Level 2)

在获得 secondary SLR 的 configuration engine control 后，作者用 ICAP 写入 MASTER_JTAG 相关 frames，并实现 JTAG controller，使用户可经 shell 与 MASTER_JTAG 通信（来源：Figure 7）。

#### 4.2.1 Routing Constraints Around the ICAP

挑战是 MASTER_JTAG routing 可能与 ICAPE3 routing 落在同一 configuration frames；如果 ICAP 修改这些 frames，可能破坏自己到 ICAPE3 的连接。解决方案是使用 manual routing constraints，把 ICAPE3 和 MASTER_JTAG 的 routes 分离到不同 frames，避免 ICAP 在配置 MASTER_JTAG 时断开自身通信（来源：正文，Section 4.2.1；Figure 7）。

## 5. Evaluation

本节验证 privilege escalation path 和由此启用的 attack vectors。作者先在 local test setup 上原型开发，再在 AWS EC2 F1/F2 cloud FPGA instances 上验证。

Local test setup 使用 VCU118 development board，其 FPGA 与 AWS F1 instances 相同。作者实现了一个最小 partial reconfiguration design：SLR 1 的 ICAP 配置 SLR 2 中包含第二个 ICAP 的 reconfigurable partition。该环境用于快速原型、调试 placement/routing constraints，以及开发 ICAP/JTAG controllers 和读取 configuration engine/eFuse registers 的 JTAG command sequences（来源：正文，Section 5）。

### 5.1 Level 1 - Configuration Engine Access

ICAP read vector：ICAP 对 SLR 内 configuration data 有 unrestricted connection，因此可读回 configuration/user data。此前 Albartus et al. 已在 test setup 上展示 ICAP readback 风险，本文补上了在 reconfigurable cloud flow 中实例化可工作 ICAP 的关键可行性（来源：正文，Section 5.1）。

ICAP write vector：攻击者可在可达 SLR 中配置任意 circuitry，绕过 provider design checks，重新启用 hardware Trojans、malicious electrical circuitry 等攻击。作者还指出，如果可达区域中存在 system monitor，攻击者可能篡改温度/电压监控，削弱 Fence 4（来源：正文，Section 5.1）。

实验上，作者构造一个小规模 non-destructive ring oscillator payload：benign variant 将 clock wire 永久接到 logic zero，malicious variant 用 15-LUT ring oscillator 驱动该 wire，并通过外部 counter 观察活动。为了本地综合 oscillator variant，作者禁用了 normally prohibiting combinational loops 的 DRC rule LUTLP-1。部署 benign design 到 cloud FPGA 后，再经 ICAP reconfigure malicious frames，可远程激活并观察 ring oscillator（来源：正文，Section 5.1）。

### 5.2 Level 2 - JTAG Access

Read eFuses vector：作者使用 JTAG controller 扫描 SLR 的 eFuse memory，除 AES key 不可读外，可读出其他 registers。通过读取 FUSE_DNA，攻击者可获得 AWS 对用户隐藏的 unique immutable Device DNA，从而唯一识别运行设计的物理设备。作者认为这让 cloud FPGA fingerprinting trivial 且 100% accurate，并可进一步用于 fleet profiling、usage estimation、supply-chain inference 或生命周期追踪（来源：正文，Section 5.2）。

Write eFuses vector：攻击者可写 AES_KEY、RSA 和 FUSE_SEC，使 FPGA 强制接受攻击者密钥加密/认证的 bitstreams；再写 FUSE_CNTL 禁止进一步 eFuse programming，防止 AWS 修改回去。作者强调 encryption 和 authentication 应同时强制，因为仅依赖其中之一会受已有攻击影响，如 starbleed 和 JustSTART（来源：正文，Section 5.2）。

由于写 eFuses 会永久损坏设备，作者没有在 Amazon FPGAs 上执行，而是在本地受控环境验证。作者在 cloud devices 上检查 FUSE_SEC 和 FUSE_CNTL，确认 AWS 未阻止 eFuse programming；Amazon 也确认按该方法 programming eFuses 没有预见障碍。成功后，Amazon F1/F2 cloud FPGAs 会失去 3 个 SLR 中的 1 个 SLR，不计 shell 已占空间；若不支付赎金，只能在 bitstream generation 中排除受影响 SLR，并重新实现所有 customer designs（来源：正文，Section 5.2）。

### 5.3 Escalation to Flash Access

负责披露期间，AMD 指出 ICAP access 还可启用另一条 privilege escalation：攻击者可实例化 STARTUP primitive，获得 non-volatile on-board flash memory 的 read/write access，从而覆盖或擦除 FPGA boot image，迫使设备重新 provision。作者未实验验证该行为，但称该行为由 vendor 确认并记录在 official design advisory 中（来源：正文，Section 5.3）。

### 5.4 Limitations

作者承认，ICAP 权限只覆盖 reachable SLRs，不一定能控制 shell components。在 AWS F1/F2 上，critical shell logic 位于 SLR 0 和 SLR 1，攻击者实际只能 compromise SLR 2 的 ICAP，因此实际攻击限于 SLR 2 内或从 SLR 2 可达的资源（来源：正文，Section 5.4）。

部分攻击依赖 multi-tenant FPGA deployment，而主要 CSP 目前并未公开提供这类部署，因此这些威胁在当前商业云环境中偏假设性。实验也限于 AMD Virtex UltraScale+ FPGAs on AWS F1/F2；不过 AMD design advisory 列出了 19 个受影响 FPGA devices（来源：正文，Section 5.4）。

## 6. Discussion

本节讨论 ransomware impact、countermeasures、安全短板和更广泛的 FPGA privilege escalation 场景。

### 6.1 Impact of Ransomware Attack on Cloud FPGAs

作者估算，如果 ransomware attack 使 CSP 丢失某个 SLR，Amazon 很可能替换受影响 FPGA instances。单个 Amazon F1 instance 最多包含 8 个 FPGAs，每个 FPGA 零售价约 $40,000，合计约 $320,000 per instance；CSP 可能有批量折扣，但经济影响仍显著（来源：正文，Section 6.1）。

Amazon 拥有的 FPGA 数量不公开。作者采用 Mahmod et al. 报告的 300 unique devices 作为 conservative lower bound，据此 F1 alone 的潜在影响可达 millions of USD（来源：正文，Section 6.1）。作者还指出，发现漏洞和开发 exploit 花费数百小时；但启动 instance 和部署 malicious image 只需 minutes，reconfiguration 与 eFuse programming 只需 seconds，且流程可自动化、无需 victim interaction（来源：正文，Section 6.1）。

### 6.2 Countermeasures

最直接的防护是禁止用户设计实例化 ICAPE3 primitive，可由 AMD tooling 抛出 DRC error，或由 CSP 在 Fence 1 的 verification checks 中做 primitive type check。AWS 在响应本文发现后已阻止 customer designs 使用 ICAPE3 primitive（来源：正文，Section 6.2）。

更细粒度方案是 ICAP firewall，允许合法 reconfiguration 用例如 Soft Error Mitigation (SEM) IP core，同时限制危险配置命令，例如阻止激活 MASTER_JTAG。但该方案集成成本高，需小心避免 firewall 自身漏洞（来源：正文，Section 6.2）。

另一类防护是 preemptive eFuse programming：CSP 预先配置 eFuses，锁定关键功能、禁止写 cryptographic key material 或禁止进一步 eFuse modification。这可防止 persistent impact，但 eFuse 不可逆，会限制 CSP 未来更新 security settings/key material 的能力（来源：正文，Section 6.2）。

基础设施层面，CSP 可限制攻击者接触大量物理设备，例如检测快速 start/stop instances、限制异常账户访问，或在大量 instances fail wellness check 时报警（来源：正文，Section 6.2）。

### 6.3 Security Shortcomings

作者认为核心问题是 intended design guidelines 与 actual hardware capabilities 不一致。UG909 虽禁止某些 primitives 出现在 reconfigurable regions，但本文证明 ICAPE3 可在 dynamic user region 中成功实例化；MASTER_JTAG 的 static-region 要求也只是 software-sided DRC，可被用户在本地生成 payload frames 时绕过（来源：正文，Section 6.3）。

另一个短板是 remote eFuse access 的 threat model 被低估。cloud users 虽无物理访问，但自定义硬件设计可触达 internal JTAG，带来类似物理攻击者的低层能力。AMD 文档主要从技术可行性和 best practices 角度讨论 ICAPE3/MASTER_JTAG 限制，没有充分强调 cloud adversarial user 的安全影响（来源：正文，Section 6.3）。

### 6.4 More FPGA Privilege Escalation Scenarios

作者指出，该问题不限于 cloud FPGA。任何攻击者可触达 configuration engine 或 JTAG 的场景，都可能触发类似 Level 1/Level 2 attack vectors；JTAG 还能访问 configuration engine，因此不仅限于 eFuse attacks（来源：正文，Section 6.4）。

第三方 IP core 是一类风险：恶意 IP provider 可在 IP core 中暗藏 ICAPE3 或 MASTER_JTAG，获得 configuration engine/JTAG access，进而读取或写 eFuses。这会破坏用户对 third-party IP isolation 的假设（来源：正文，Section 6.4）。

Bitstream manipulation 也是风险：如果攻击者能在 bitstream generation、storage 或 transmission 阶段修改 bitstream，可直接注入 malicious primitives，并绕过基于 netlist inspection 的 verification（来源：正文，Section 6.4）。

### 6.5 Related Work

本文与既有 cloud FPGA security 研究的区别在于：已有工作主要关注 electrical attacks、side channels、fingerprinting 和 ICAP 的潜在恶意能力；本文首次展示 cloud environment 中 ICAP 作为真实 privilege escalation 起点，并进一步攻击 FPGA eFuses，造成 persistent compromise 和 ransomware threat（来源：正文，Section 6.5）。

在 La et al. 的 security fence model 中，该攻击绕过 Fence 1-3；ransomware scenario 甚至绕过 Fence 4，因为它不依赖 electrical-level attacks。作者还称本文首次包含对 Amazon EC2 F2 instances 的成功攻击研究，F2 自 2024 年 12 月可用（来源：正文，Section 6.5）。

### 6.6 Future Work

未来工作应重新审视 cloud FPGA threat models，尤其是 tenant designs 暴露的 low-level hardware access、reconfiguration 和 debugging features。类似攻击面可能存在于 FPGA-based smart network cards、domain-specific accelerators 等新型 cloud platforms（来源：正文，Section 6.6）。

防御方向包括硬件层限制关键 primitives 的实例化/使用、实现 ICAP firewall、在 CSP shell 中加入轻量 real-time monitoring，对 security-critical components 做 anomaly detection、runtime policy enforcement 或 telemetry logging，用于 post-incident forensics 和 accountability（来源：正文，Section 6.6）。

## 7. Conclusion

作者总结称，本文揭示了 cloud FPGA ecosystem 中一个此前未充分考虑的 critical threat：普通 cloud user 可通过 ICAP 获得 remote JTAG access，并永久写入 encryption settings，使 CSP 失去对自有设备的 reconfiguration control。这构成一种新的 FPGA ransomware：攻击者不加密用户数据，而是加密硬件功能本身（来源：正文，Section 7）。

作者在 Amazon EC2 F1 和 F2 cloud FPGAs 上通过 real-world case studies 验证了 privilege escalation 和相关 attack vectors 的可行性。尽管已有防护存在，但它们没有充分覆盖低层 configuration/debug interfaces；ICAPE3 与 MASTER_JTAG 等 primitives 的限制主要是 non-binding 或 software-enforced。作者认为，随着 reconfigurable hardware 在云中扩张，low-level configuration features 必须被视为 high-impact、security-critical components（来源：正文，Section 7）。

## Ethical Considerations

作者称所有破坏性实验均在 local hardware 中进行；在 Amazon cloud 上只执行 non-destructive read operations，没有尝试不可逆地写 Amazon 设备的 eFuses。作者于 2025 年 4 月开始与 AWS 和 AMD coordinated disclosure；AWS 验证漏洞并部署 mitigation，确认漏洞此前可用于 cloud 中 program eFuses；AMD 通知使用类似 FPGA devices 的客户并发布 design advisory（来源：Ethical Considerations）。

## Open Science

作者公开了 local test designs 和 Amazon HDK projects，包括 FPGA bitstreams、source code、build scripts 和 usage instructions。由于 Amazon 已修补漏洞，这些 artifacts 不能在 cloud environment 中复现 exploit，但可用于验证和复现方法论。公开地址为 Zenodo DOI `10.5281/zenodo.16950451`（来源：Open Science）。

## A. Frame Manipulation Bitstream

附录给出一个 AMD UltraScale(+) frame manipulation bitstream 示例。该 bitstream 以 hexadecimal notation 展示，包含 SYNC WORD、configuration commands、frame address、WRITE TO FDRI、GRESTORE、START、RCRC 等步骤。示例配置 1 个 frame：写入 93 个 32-bit frame words，并附带 93 个 mandatory dummy words，以便 configuration engine 正确处理写入并恢复运行（来源：Listing 1）。