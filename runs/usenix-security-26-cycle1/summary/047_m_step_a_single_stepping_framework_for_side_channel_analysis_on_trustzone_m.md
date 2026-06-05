## 总体概括

这篇文章的大致领域是 TrustZone-M 上的 software-based microarchitectural side-channel analysis，尤其是用 timer interrupt 对 Secure world enclave 做 instruction-level single-stepping。

它要解决的问题是：现有 SGX-Step、SEV-Step、TDX-Step 等框架主要依赖 virtual memory、page tables、multi-core 或高端 CPU 特性，无法直接用于没有 virtual memory、且 interrupt 行为特殊的 Cortex-M / TrustZone-M MCU。

研究动机是：Cortex-M MCU 虽然资源受限，但有 cycle-accurate timers 和高度 deterministic execution，理论上适合高分辨率侧信道；同时 TrustZone-M 正被用于 IoT / embedded security，若缺少单步分析工具，真实软件中的 subtle non-constant-time behavior 很难被发现。

作者的核心方法是 M-Step：一个面向 Arm TrustZone-M 的 single-stepping framework。它通过系统 profiling Cortex-M interrupt behavior，把指令分为 atomic、resumable、restartable 三类，并利用原本被认为是副作用的 interrupt-latency leakage 来动态调整 timer interval，从而在 Secure world 中实现 0-1 instruction temporal resolution（来源：Figure 2、Figure 3、正文 Section 4）。

重要成果包括：M-Step 是首个面向 production TrustZone-M TEE 的 true single-stepping framework（来源：Table 2）；在 STM32L5 / Cortex-M33 上实现 interrupt latency、cache activity、bus contention 等插件（来源：Table 4）；在 TF-M v2.2.0 和 Mbed TLS v3.6.3.1 上发现 RSA 相关漏洞，单条 trace 即可 deterministic recover full RSA private key，两类 case-study 各测试 10 个不同 RSA keys，成功率均为 100%（来源：正文 Section 6.3.2）；漏洞最终由 Arm/Mbed TLS 修复并跟踪为 CVE-2025-54764（来源：Ethical Considerations）。

## 1. Introduction

作者首先指出，TEE 已广泛用于 Intel SGX/TDX、AMD SEV、Arm TrustZone-A 等平台，但这些 TEE 已被大量 microarchitectural side-channel attacks 证明并非天然免疫。已有工作不仅关注 spatial resolution，如 page-level、cache-line、sub-cacheline leakage，也关注 temporal resolution，即攻击者能否通过 privileged timer interrupts 让 enclave 每次只执行一条指令。

现有 single-stepping 框架中，SGX-Step 对 Intel SGX 影响最大，并已推动超过 48 篇高分辨率侧信道研究；类似思想也扩展到 AMD SEV、Intel TDX 和 Arm TrustZone-A（来源：正文 Section 1）。但这些方法依赖高端处理器特性，而 TrustZone-M 面向低功耗 MCU，没有 virtual memory，也没有与 SGX/TDX 类似的 page-table 或 microcode-assist 机制。

本文贡献是提出 M-Step：第一个针对 Arm TrustZone-M 的 open and extensible single-stepping side-channel framework。它利用 hardware timers 和动态 timer interval 调整，在 Cortex-M 的特殊 interrupt 机制下实现 Secure world instruction-boundary interrupt。作者还实现了 instruction cache activity、bus contention、interrupt latency 插件，并用 Mbed TLS / TF-M 中的 RSA 漏洞展示 practical single-trace full key recovery（来源：正文 Section 1）。

## 2. Background and Related Work

### 2.1 Arm Cortex-M Architecture

Cortex-M 是面向 low-end MCUs 的 Arm 处理器家族，强调低功耗和 deterministic low-latency interrupts；截至论文写作时，Cortex-M 家族覆盖 Armv6-M、Armv7-M、Armv8-M 三代、共 10 类 MCU（来源：正文 Section 2.1）。

TrustZone-M 是 Armv8-M 中的安全扩展，与 TrustZone-A 名称相同但实现不同。Armv8-M 引入 Secure 和 Non Secure 两个 security states，并与 privileged/unprivileged、thread/handler modes 正交组合。Non-Secure Callable (NSC) region 通过 Secure Gate (SG) instruction 作为 NS world 调用 S world service 的入口。与 TrustZone-A 不同，TrustZone-M world transition 完全由硬件完成，没有 software secure monitor；当 S world 被 NS interrupt 打断时，处理器直接切到 NS interrupt service routine（来源：Figure 1、正文 Section 2.1）。

Cortex-M interrupt handling 依赖 automatic stacking，interrupt entry/exit 时由硬件保存和恢复上下文。stack frame 大小根据 security state 和 FPU state 从 8 到 34 个寄存器不等。Cortex-M 还支持 Interrupt-Continuable Instructions (ICIs)：某些多周期 load/store instruction 可在执行中被打断，之后 resume 或 restart，这一点成为 M-Step 设计的核心难点（来源：正文 Section 2.1）。

### 2.2 Software-based Side Channels on MCUs

低端 MCU 的 software-based side-channel 研究相对较少。已有工作包括 onboard ADC power analysis、Cortex-M timing leakage、BUSted bus contention、KyberSlash division/multiplication timing attacks 等。Table 1 对比了这些攻击的 target 和 leakage source，强调本文是首个在 Cortex-M 上展示 single-stepping 和 interrupt-latency attacks，并首个对 TrustZone-M 中 real-world cryptographic keys 做 single-trace extraction 的工作（来源：Table 1）。

## 3. Problem Statement

### 3.1 Threat Model and Scope

威胁模型遵循标准 TrustZone-M 模型：攻击者完全控制 Non Secure world，可配置 timer peripherals 来 preempt Secure world execution；目标是通过 microarchitectural behavior 间接泄露 TrustZone-M 保护的 victim application secret（来源：正文 Section 3.1）。

作者假设 Secure world TCB 没有 architectural software vulnerabilities，但可能存在 subtle non-constant-time behavior。攻击者可能只有一次提取 secret 的机会，例如 key generation，因此攻击必须 single trace 成功，不能依赖多次运行累积 noisy leakage（来源：正文 Section 3.1）。

### 3.2 Single-Stepping Frameworks

作者回顾了 high-end TEE 与 low-end MCU 的 single-stepping 框架。SGX-Step 依赖 Intel SGX 和 virtual memory 特性；SEV-Step、TDX-Step、TDXdown、TDXploit 扩展到 AMD SEV / Intel TDX；TrustZone-A 上的 CacheGrab 和 Load-Step 受限于 secure monitor 和 interrupt routing，无法对 arbitrary instructions 实现 true instruction-level stepping（来源：Table 2、正文 Section 3.2）。

低端 MCU 上已有 Sancus-Step、XOM code recovery 类工作，但要么针对 academic architecture，要么目标是 execute-only memory，而不是 production TEE。Table 2 总结认为 M-Step 是第一个面向 low-end MCU production TEE、无 virtual memory 条件下实现 0-1 instruction resolution 的框架（来源：Table 2）。

### 3.3 Single-Stepping Challenges on Arm MCUs

作者总结了五个核心挑战：C1 是 heterogeneous instructions，即 Cortex-M 指令在 interrupt 时可能 atomic、resumable 或 restartable；C2 是没有 page tables / performance counters 等机制来观察 victim progress；C3 是必须支持 arbitrary instruction streams，而非手写固定 timer；C4 是 MCU memory partitions 异构，访问 SRAM1、SRAM2、flash、peripherals 可能有不同时序；C5 是 MCU 资源受限，trace 需要轻量并外传分析（来源：正文 Section 3.3）。

## 4. Single-Stepping on Cortex-M

本文实验平台为 Arm Cortex-M33 / Armv8-M Mainline，选用 STM32L5 MCU，CPU clock 110 MHz，带 ICache、TrustZone-M、FPU 且启用 lazy stacking（来源：正文 Section 4）。

### 4.1 Profiling Instruction IRQ Behavior (C1)

作者系统触发不同 cycle 的 interrupts，并记录 IRQ latency 与 PC 是否前进，最终把指令分为三类（来源：Figure 2）。

Atomic instructions 不能在执行中被打断，interrupt 会延后到指令完成后处理；包括 MOV、ADD、single-word LDR/STR 等。作者发现 LDR/STR 的 latency 与 memory backend 有关：当 SP 在 SRAM1 时，LDR SRAM1 latency 为 1 cycle，LDR SRAM2 为 3 cycles，LDR flash 为 2 cycles；当 SP 在 SRAM2 时三者均为 2 cycles（来源：Table 3）。

Resumable instructions 可在中途被打断并在 ISR 后继续执行，如多寄存器 PUSH/POP。作者发现 resume 后需要额外 1 cycle 恢复上下文，因此 partial-step 可通过 latency 特征识别（来源：Figure 2、正文 Section 4.1）。

Restartable instructions 被 interrupt 后会放弃部分执行并从头重发。除文档中提到的 LDRD/STRD 外，作者发现 multiply/divide instructions 也表现为 restartable，这与 Arm 文档将 ICI 限定为 multicycle load/store 的表述不完全一致（来源：正文 Section 4.1）。

### 4.2 Single-Stepping Instruction Streams

M-Step 的目标是在 timer fired too early 导致 zero-step、too late 导致 multi-step 之间找到动态平衡。与高端平台不同，M-Step 还要处理 partial-step：resumable instruction 内部前进但 PC 不变（来源：正文 Section 4.2）。

#### 4.2.1 Distinguishing Victim Progress (C2)

M-Step 利用 interrupt latency 检测 zero-step 和 partial-step。若连续观察到相同 IRQ latency，且超过可配置 streak limit N，则判定可能卡在 zero-step。若 latency 为 fixed context-switching time L0，说明 interrupt 发生在 Secure world 指令执行前；若 L1 > L0，则可能打在 restartable instruction 或 resumable instruction 的特殊阶段（来源：正文 Section 4.2.1）。

Partial-step 的检测依赖 resumable instruction 的额外恢复 cycle：resumable instruction 看似多个 atomic memory operation，但继续执行时需要额外 cycle，因此其 latency 模式可与其他事件区分（来源：正文 Section 4.2.1）。

#### 4.2.2 Dynamic Timer Interval Adjustment (C3)

作者设计了 Figure 3 所示 state machine，根据当前 observed latency L、previous state、previous latency、streak、restartable clock threshold 等状态动态调整下一次 timer interval。核心策略是 conservative underestimation：先用能打断 atomic instruction 的最小 interval，只有连续 zero-step 达到 streak limit 后才增加 cycle，以处理 resumable 或 restartable instruction（来源：Figure 3）。

这种策略避免跳过 victim instruction，代价是可能产生大量 zero-steps，从而降低 trace extraction 速度。作者在 Section 8 中将其作为主要限制讨论（来源：正文 Section 4.2.2）。

## 5. M-Step Framework

### 5.1 Implementation Aspects

M-Step 使用单个 hardware timer 同时生成 interrupt 和测量 interrupt latency。timer 在 ISR 结束前启动，回到 Secure world 后继续计数；下一次 ISR 开始时停止，因此该 timer value 就是被 interrupt instruction 的 latency（来源：正文 Section 5.1）。

为减少 noise，关键 ISR start/stop timer 逻辑用 assembly 写成；非关键逻辑用 C 实现。M-Step 还把相关 memory region 配置为 non-cacheable，并避免 ISR 中 floating-point operations，以免触发 lazy stacking。M-Step 通过 EXC_RETURN 识别当前 stack frame，包括 security state 和是否保存 floating-point context，从而自动适配不同 stack frame（来源：正文 Section 5.1）。

### 5.2 Framework Plugins

M-Step 插件分为 side-channel、architectural 和 framework 三类。当前插件包括 Mstp-Nemesis（interrupt latency）、Mstp-Cache（PRIME+PROBE cache activity）、Mstp-BUSted（bus contention）、Mstp-Zoom（amplify interrupt-latency leakage）、Mstp-Production、Mstp-Debug、Mstp-Metrics、Mstp-Emulator、Mstp-Visualizer、Mstp-opDecoder、Mstp-Test（来源：Table 4）。

Mstp-Zoom 是重要 architectural plugin：它利用 BUSted DMA contention 在特定 memory bank 上制造冲突，把本来只有 single-cycle 差异的 memory access 放大为更明显的 interrupt latency 差异。Figure 4 展示了无 Zoom 与有 Zoom 时，同一 LDR instruction 的 interrupt handling timing 差异；有 Zoom 时 DMA access 会延迟 victim data fetch，从而使 IRQ latency 更容易区分（来源：Figure 4）。

### 5.3 Framework Architecture (C5)

M-Step 框架由 Configurator、Runner、Analyzer 三部分组成（来源：Figure 5）。

Configurator 负责接收 fine-tuning parameters、MCU leakage profile、M-Step profiles 并编译目标代码。Runner 负责把二进制部署到真实设备，或在 host 上通过 MCU emulator 加速分析。Analyzer 负责收集 trace、metadata、debug context，并提供 post-mortem processing 和 visualization。该设计用于解决 MCU cross-development 慢、资源有限、trace 需要外部处理的问题（来源：Figure 5、正文 Section 5.3）。

## 6. Evaluation

实验遵循 TrustZone threat model：NS world attacker 调用 S world secure service。S world 运行 Arm TF-M v2.2.0，默认 cryptographic library 为 Mbed TLS v3.6.3.1（来源：正文 Section 6）。

### 6.1 Single-Step Reliability Microbenchmarks

作者使用 2,000 条 consecutive instructions 的 tight benchmark stream 测试 single-stepping reliability，并在 debug mode 下记录 PC 作为 ground truth。PC 前进 2 或 4 bytes 视为 single-step，前进更多视为 multi-step，未前进视为 zero-/partial-step；instruction folding 被视为 ISA-level single-step 而非错误（来源：正文 Section 6.1）。

在 synthetic benchmarks 中，atomic 和 resumable streams 都没有 multi-step；restartable stream 出现 146 个 multi-steps，error rate 为 38K per million interrupts；Mix benchmark interleaving restartable and atomic instructions 时无 multi-step（来源：Table 5）。

在 generic compiler-generated code 上，TF-M secure-world entry code 和 printf 均无 multi-step；完整 RSA decryption trace 中，8.74 million interrupts 只产生 7 个 multi-steps，error rate 为 0.8 per million interrupts。10 次运行中 trace 完全一致，说明 M-Step 在真实代码上具有 deterministic behavior（来源：Table 5、正文 Section 6.1）。

### 6.2 Covert-Channel Leakage Analysis

作者用 controlled covert-channel experiments 验证三类 leakage：interrupt latency、cache activity、bus contention（来源：Figure 6）。

Data-dependent divisions 实验中，Mstp-Nemesis 对 DIV instruction 的 operand pair 做 sweep，其中 dividend 从 0x0000000F 到 0xFFFFFFFF，步长 0xF。结果显示 divisor 对 latency 影响强，dividend 也有较弱影响；当 divisor 大于 dividend 时，leakage 反映二者相对大小（来源：Figure 6a、正文 Section 6.2）。

Differentiating instructions 实验测量 8 类代表性指令：5 个 atomic（MOV、LD1、ST1、LD2、ST2）、2 个 resumable（PUSH、POP）、1 个 restartable（UDIV fixed operands）。结果显示不同 instruction types 和不同 memory regions 均可产生可区分 latency，且实验启用了 Mstp-Zoom（来源：Figure 6b、正文 Section 6.2）。

Cache activity 实验实现了 ICache covert channel：Trojan 在单次执行中传输 8-bit secret，方法是执行 8 条分别映射到不同 cache line 的 instructions。M-Step 能以较低 noise 精确检测每个 cache access（来源：Figure 6c、正文 Section 6.2）。

Memory contention 实验让 victim 对不同 memory regions 各执行 1000 次 load/store，并对目标应用 single-step 4 次，每次关注不同 region。M-Step 能准确跟踪除 flash 外的 memory accesses；flash 因 cache behavior 遮蔽多数事件，但这本身也成为 cache activity 的间接信号（来源：Figure 6d、正文 Section 6.2）。

### 6.3 End-to-end Attacks on Mbed TLS

M-Step trace 覆盖 victim execution，并为每条 victim instruction 提供一个 interrupt latency sample。由于 MCU execution deterministic，同一 code path 会产生同样 trace pattern，攻击者可预先 profile 目标代码并构建 template，在单次 live trace 中匹配 secret-dependent control flow（来源：正文 Section 6.3、Figure 7）。

### 6.3.1 Mbed TLS Vulnerabilities

目标是 Mbed TLS 的 binary extended Euclidean algorithm (BEEA)。BEEA 通过 conditional subtraction 和 right shifts 计算 modular inversion 或 GCD；若攻击者观察到 U/V shift 次数和 conditional subtraction 结果，就能从最终状态反推初始 secret inputs（来源：Algorithm 1、正文 Section 6.3.1）。

Recovering the Number of Shifts：Mbed TLS BEEA 使用 U 和 V 两个 right-shift while loops，每个 loop 内有 if-statement，因此形成 u_if、u_noif、v_if、v_noif 四类 execution patterns。M-Step 能区分非常接近的模式，例如 u_if 与 v_if 只差一条 instruction（来源：Figure 7a、正文 Section 6.3.1）。

Recovering the Conditional Subtraction：BEEA 根据 U ≥ V 的非 constant-time bignum comparison 决定 subtraction path。作者识别出 8 种 execution paths，其中 5 种对应 U ≥ V，3 种对应 U < V，并构建 template matrix 做匹配（来源：Figure 7b、正文 Section 6.3.1）。

Issue #1 是 Modular Inversion with Unmasked Inputs。Mbed TLS 通常通过随机 mask 输入来缓解 leakage，但作者发现 13 个 RSA calls 的 inputs 未 mask，编号 V#1-V#13，且不同 RSA 配置下至少存在一个可利用 call；有些仅在 CRT enabled 时可利用，有些仅在 CRT disabled 时可利用（来源：Table 7、正文 Section 6.3.1）。

Extended Issue #1.1 是 TF-M-specific vulnerabilities。TF-M 在 ST boards with cryptographic accelerators 上引入 7 个额外 vulnerable calls，编号 V#14-V#20；这些路径在 upstream Mbed TLS 中通常只在 CRT parameters missing 时执行，但在该平台上会 unconditional execution，从而绕过此前针对缺失 CRT 参数攻击的 countermeasure（来源：Table 7、正文 Section 6.3.1）。

Issue #2 是 Non-Constant-Time GCD。Mbed TLS GCD function 使用类似 BEEA 的 non-constant-time algorithm，产生 V#21-V#24 共 4 个 vulnerable calls。GCC < 10 会生成泄露 exact number of shifts 的 code path；GCC v10 及以后只泄露 32-bit limb 是否为 zero，粒度较粗但仍非 constant-time（来源：Figure 10、Table 7、正文 Section 6.3.1）。

### 6.3.2 Case-Study Attacks

Case Study #1 攻击 RSA key generation。攻击者可通过请求 TF-M secure service public key 触发 key generation；该过程只发生一次，因此是真正 single-trace attack。Mbed TLS key generation 中 V#2 会泄露 secret prime factors P 和 Q，攻击者随后计算 D = E^-1 mod ((P - 1)(Q - 1)) 恢复 private key。作者对 10 个不同 RSA keys 重复实验，deterministic success rate 为 100%（来源：Table 7、正文 Section 6.3.2）。

Case Study #2 攻击 RSA key importing。作者攻击 Mbed TLS RSA decryption reference application，该应用导入无 CRT parameters 的 RSA key，触发 V#3 并泄露 P 和 Q。即使 TF-M 在带 cryptographic accelerator 的 ST board 上用 secure hardware 执行 decryption，software-based side-channel 仍可恢复完整 private key。该实验同样对 10 个不同 RSA keys 达到 100% deterministic success rate（来源：Table 7、正文 Section 6.3.2）。

作者还指出，官方 Mbed TLS RSA reference applications 至少受上述漏洞之一影响，说明问题可能扩散到 real-world closed-source applications（来源：Table 6、正文 Section 6.3.2）。

## 7. Countermeasures

作者认为最根本的防御是 security-critical code constant-time，但 constant-time source code 不保证 constant-time binary，compiler 仍可能引入 timing leakage。因此还需要类似 Intel SGX / TDX single-stepping mitigation 的 defense-in-depth 机制（来源：正文 Section 7）。

### 7.1 Naive Approaches

第一种简单方案是在 S-world entry 时关闭 NS interrupts，退出时再恢复。这能阻止 interrupt-based attacks，但破坏 MCU 的 deterministic low-latency interrupt 特性，不适合 safety-critical / real-time applications（来源：正文 Section 7.1）。

第二种方案是只在 security-critical code 中禁用 NS interrupts，或让 S world 给 NS interrupts 分配较低 priority，使其不能 preempt S-world execution。但这通常要求 privileged handler mode，适用于 uTEE kernel 或 Mbed TLS secure service，不适用于普通 trusted applications（来源：正文 Section 7.1）。

第三种方案是让 Secure world 代理所有 peripherals 和 interrupts，再为 NS world 提供访问接口。这可让 S world sanitization interrupts，但会增加 overhead，并显著扩大 S world TCB 和 attack surface（来源：正文 Section 7.1）。

### 7.2 Secure Interrupt Sanitization

作者提出更原则化的方案：在每个 NS interrupt 上先进入一个 trusted sanitization software layer，在调用 untrusted NS handler 前清理 microarchitectural state。sanitization 可包括 padding/randomizing interrupt latency、prefetch instruction cache、限制短时间内连续 interrupts 数量等（来源：正文 Section 7.2）。

由于 Cortex-M 没有 Cortex-A 那样的 software monitor，作者提出 trampoline mechanism：Secure firmware 将 NS vector table 通过 VTOR 重定向到 S-controlled code，先执行 sanitization，再跳转到真正的 NS handler；S world 退出时恢复原 VTOR（来源：正文 Section 7.2）。

初步验证中，作者在 bare-metal 设置实现 proof of concept，并为每次 interrupt 注入少于 10 cycles 的 pseudo-random delay。定性观察显示 IRQ latency 与 interrupted instruction 的关联显著减弱，但作者明确表示这只是 sanity check，系统性评估 sanitization 成本与集成 TF-M 的工程问题留待未来工作（来源：正文 Section 7.2）。

## 8. M-Step Limitations and Discussion

High Zero-Step Count 是主要限制。M-Step 为了 blind single-step arbitrary code，会产生大量 zero-steps，增加 profiling 和 secret leakage 的时间。若攻击者知道 victim code，例如 open-source cryptographic libraries，可用 code knowledge 预测 instruction type 并减少 zero-steps，理论上甚至可接近 0，但会变得脆弱且高度 target-specific（来源：正文 Section 8）。

Consecutive Restartable Instructions 是另一个限制。M-Step 目前不能可靠处理长串连续 restartable instructions，因为算法难以区分连续 restartable boundaries。作者认为这种 pattern 在评估代码中少见、影响很小，但某些应用可能更多使用 restartable instructions（来源：正文 Section 8）。

Portability 方面，M-Step 依赖目标 MCU 的 leakage profile，需要每个新 MCU 做一次 fine-tuning。作者只在 STM32L5 / Cortex-M33 单个平台评估；尽管三类 instruction behavior 由 Arm architecture 定义，具体 timing 仍会受 memory speed 和 runtime configuration 影响（来源：Table 3、正文 Section 8）。

Extensions 方面，作者设想用额外 plugins 先 blind-step unknown code，再从 trace 中推断 instruction types，以减少不必要 zero-steps；也可与 compiler-based mitigation 或 binary analysis 结合，帮助开发者系统性发现 instruction-level leakage（来源：正文 Section 8）。

## 9. Conclusion

论文总结称，M-Step 是首个在 TrustZone-M 上实现 precise interrupt-driven side-channel analysis 的 practical framework。它克服 Cortex-M interrupt 和 instruction behavior 的特殊挑战，实现 instruction-level single-stepping，并在 TF-M / Mbed TLS 中发现可导致 single-trace deterministic full key recovery 的漏洞。作者认为，这说明 MCU-class TEE 同样需要更严格的 side-channel protections 和 constant-time code vetting（来源：正文 Section 9）。

## Ethical Considerations

作者在 2025 年 6 月 28 日向 Arm、Trusted Firmware (TF-M)、Mbed TLS 报告漏洞。Mbed TLS 用 constant-time alternative 替换 vulnerable BEEA algorithm，并在 2025 年 10 月 15 日发布 Mbed TLS v3.6.5 修复；TF-M 于 2025 年 11 月 27 日发布 v2.2.2，集成 patched Mbed TLS；Arm 分配 CVE-2025-54764 并发布 advisory（来源：Ethical Considerations）。

对于 V#14-V#20 的 platform-specific issues，TF-M PSIRT 将作者转给 ST；作者于 2025 年 8 月 5 日联系 ST，ST 于 2025 年 10 月 30 日回复称不发布单独 advisory，而是参考既有 guidance 建议用户更新相关 ST packages 到最新 Mbed TLS（来源：Ethical Considerations）。

## Open Science

作者按 USENIX Security open-science policy 提供 artifacts，包括 M-Step framework source code、实验 setup 和 data collection scripts/configurations、raw/processed datasets、复现实验和 figures 的文档，并在 Zenodo 长期归档。同时 M-Step 作为 open-source project 维护在 GitHub，用于促进后续研究和复现（来源：Open Science）。