## 总体概括

这篇工作属于 commodity Processing-in-Memory (PIM) 的安全计算方向。它要解决的是：当前 UPMEM 这类 PIM 虽然能缓解 CPU-memory 数据搬运瓶颈，但 host/guest 仍能直接操控 CI registers、读写共享 EM，并据此篡改代码、窃取数据或破坏控制流。作者提出 Memclave，用 `TPM`-attested hypervisor 先锁住控制平面，再在 DPU 上放一个最小 trusted loader，通过 `subkernel`、`KSys/KSess`、`ChaCha20-Poly1305` 和 `DH` key exchange 建立分层信任链，在不改硬件的前提下补齐 code integrity、data confidentiality、CFI 和 replay protection。实验显示，steady-state PIM compute 基本接近 insecure baseline；主要开销集中在一次性 authenticated load 和 session setup，`MLP` 在实际规模下开销可控制在 `1.5×` 内，`BFS` 在 `LiveJournal1` 上约 `1.1×`，但在更长直径、更多层级的图上会因 guest mediation 增大而变慢（来源：Table 3, Figure 5, Figure 6）。

## 1. Introduction

作者先指出现代云上的数据密集型工作负载同时追求吞吐、能效和安全，但传统 CPU-centric 架构在频繁 CPU-memory 交互下既慢又容易暴露 cache side channels。PIM 把计算移到 DRAM 附近，天然减少了 shared CPU cache 暴露面，却在商业实现里留下了 host 可控的 control plane 和 host-shared memory，因此一旦 guest OS 或云方被攻破，DPU 上的代码和数据都不可信。本文的核心贡献是把“信任但验证”搬到 commodity PIM：用受测量启动保护的 hypervisor 先隔离 CI，再用 on-DPU loader 认证并加载 `subkernel`，同时保持编程模型接近原始 UPMEM。作者声称这套方案不需要硬件改造，且能在真实 UPMEM DIMMs 上运行（来源：Abstract, Section 1）。

## 2. Background

### 2.1 Processing in-Memory (PIM)

这里回顾 PIM 的基本动机：减少数据在 CPU 和内存之间往返，缓解 von Neumann bottleneck。本文关注的是 processing-near-memory (PnM) 形态，即把轻量处理核放在 DIMM 上，靠 DMA 和 memory-mapped control registers 与 host 通信，而不是依赖 cache coherence。

### 2.2 UPMEM PIM Architecture

UPMEM 的 DPU 是可编程 32-bit RISC，带 IRAM/WRAM/MRAM，对应本文中的 `LIM/LSM/EM`。host 通过 `CI` 启动 kernel、配置 DMA、读写状态，DPU 通过 `ldma/sdma/ldmai` 在本地和外部内存之间搬运数据。一个关键点是：DPU 没有直接的 inter-DPU interconnect，很多协调都要经由 host 完成。

### 2.3 Security Guarantees of PIM

作者指出 commodity PIM 缺少 code/data confidentiality、remote attestation、secure key storage 等基础安全原语。攻击面包括：OS 通过 CI 装载篡改 kernel、读取 victim DPU 的 LSM/MRAM、通过 DMA 注入恶意代码，或者在计算过程中劫持控制流。

### 2.4 Hardware Root-of-Trust

这里引入 `TPM`、measured boot、PCR、sealed storage 和 remote attestation 作为信任基础。论文后续的 chain of trust 就建立在这些概念上：用 TPM quote 证明 hypervisor 和 loader 的完整性，再让客户端据此发放密钥。

## 3. Threat Model

作者面向多租户云场景，假设 cloud provider 和 guest software stack 都是不可信的，tenant 之间也互不信任。可信边界只包括 TPM-backed boot chain、一个只负责 CI 的 trusted hypervisor，以及放在 execute-only LIM 里的 on-DPU loader。攻击者可以任意发 CI 命令、尝试替换 DPU 代码、做 TOCTOU、尝试 ROP 式跳转进 loader、或重放旧会话状态；但不考虑 DoS、side channels 和板级物理攻击。DPU 硬件本身被假设为诚实，但论文也明确不解决 counterfeit hardware 认证问题（来源：Section 3, Figure 1）。

## 4. Goals and Requirements

论文把目标拆成五个 security requirements 和五个 auxiliary requirements。`SR1-SR5` 分别是 code integrity、data confidentiality、control-flow integrity、replay/rollback protection、以及对 guest/OS 的隔离；`AR1-AR5` 则要求多 DPU 扩展、支持 staged loading、便于部署、TCB 轻量可审计、以及多租户共用同一 PIM 硬件。作者强调目标不是只保护某一条链路，而是要把控制平面、运行时和密钥管理一起封起来。

### 4.1 Design Tradeoffs and Shortcomings

Table 1 逐项比较了 UPMEM baseline、SE-PIM/PIM-Enclave、MPC-on-PIM 和 Memclave。结论很直接：UPMEM baseline 不满足任何安全要求；SE-PIM/PIM-Enclave 虽然在安全目标上覆盖较全，但依赖硬件改造，论文里也只有 simulation；MPC-on-PIM 保密性有进展，但控制平面仍不被硬化，且 host-side TCB 大、非线性工作负载和多 DPU 扩展都受限。Memclave 是唯一同时满足全部 `SR/AR` 的方案（来源：Table 1）。

## 5. Memclave’s Design

### 5.1 Architecture

Memclave 的结构是“hypervisor 管 control plane，loader 管 on-DPU runtime”。系统启动后，hypervisor 把一个 First Stage Loader (FSL) 下发到 DPU；FSL 生成系统密钥 `KSys`，包装初始 client program，然后自毁并把控制权交给 persistent loader。之后所有客户端工作负载都以 `subkernel` 形式被认证、加密、分段加载和执行。Figure 2 展示了这一条从 boot 到 session 的端到端路径。

### 5.2 Key Terminologies and Concepts

#### 5.2.1 Key Hierarchy

Memclave 定义了三层密钥：`KSys`、`KDHPriv/KDHPub` 和 `KSess`。`KSys` 只存在于 DPU 内部寄存器里，由 FSL 生成并保留到下一次电源周期；`KDHPriv`/`KDHPub` 用于对客户端做 DH key exchange；`KSess` 是每个会话独有的 session key，存放在 LSM 中，只用于当前客户端的 application subkernels。

#### 5.2.2 Subkernel Taxonomy

系统把 subkernel 分成 system subkernels 和 application subkernels。前者由 FSL 创建，用 `KSys` 认证/加密，负责 key exchange 和 messaging；后者由客户端提供，用 `KSess` 保护，承载真正的应用逻辑。这个分层使 loader 可以把可信运行时和租户代码分开管理。

#### 5.2.3 First Stage Loader (FSL)

FSL 只负责 bootstrap：生成 `KSys`、生成 DH key pair、把初始 system subkernels 加密并写入可执行区域，然后把自己从 LIM 里抹掉。它是一次性的，不是长期驻留组件，因此 TCB 很小。

### 5.3 Memclave Hypervisor

#### 5.3.1 Chain of Trust

Memclave 通过 TPM-backed measured boot 保证 hypervisor 可被远程验证；随后 loader 和 system subkernels 也分别进入 PCR 记录。客户端可以用 nonce 请求 quote，以验证 firmware→bootloader→hypervisor→loader 这条链是否符合策略。

#### 5.3.2 Control-Plane Isolation

hypervisor 的关键动作是把 CI MMIO region 从 guest 映射里移除，只保留一个受控的虚拟接口，再通过一个小的 whitelist 去发放有限的 CI 操作。EM 的所有权在 guest 和 DPU 之间互斥切换，由一个 virtual ready line 协调。这样做直接满足 SR1、SR2 和 SR5。

### 5.4 Memclave Loader

#### 5.4.1 Secure Initialization and Key Management

loader 在 DPU 内部用一个专用 thread 存 `KSys`，密钥只在寄存器里流转，不写回 EM。其他线程只能请求该 thread 执行 ChaCha20 block function，得到派生结果，而不能直接接触密钥本身。论文明确把这个设计当作避免 key leakage 的核心手段。

#### 5.4.2 Trampoline Enforcement & Controlled Execution

为了防止 malicious subkernel 通过多线程或 ROP 绕过检查，loader 强制单一入口/出口，并要求所有进入 loader 的控制流先经过 trampoline。它还检查线程状态，只允许一个专用线程处于 system mode；若发现其他线程并发进入，立即 fault。为阻断 TOCTOU，subkernel 里禁止 thread control instructions。

#### 5.4.3 Authenticated Subkernel Loading

每个 subkernel 带一个 64-byte header，使用 `ChaCha20-Poly1305 AEAD` 认证。loader 在把代码塞进 LIM 前，会检查 size、alignment 和 privileged opcodes（例如 `clr_run`、`boot`、`resume`、`ldmai`）。如果验证失败就 fault；验证通过才允许执行。

### 5.5 Subkernel Management

#### 5.5.1 Subkernel Chaining

由于 LIM 很小，Memclave 不把整个大程序一次性塞进去，而是把任务拆成多个 subkernel 串起来。subkernel 结束时可选择让 loader 接着加载下一个 subkernel，从而支持比 LIM 更大的工作负载。

#### 5.5.2 Subkernel Lifecycle: Load, Execute, Cleanup

loader 把每个 subkernel 的生命周期拆成 Load、Execute、Cleanup 三步：先分块流式加载并验证，再启动其余 15 个线程执行，最后在终止后清理用户数据。这个模型既保留了模块化，也避免了残留状态跨会话泄露。

### 5.6 Key Exchange Mechanism

每个 DPU 都有固定的 DH key pair，客户端和 DPU 通过 three chained key exchange subkernels 完成 DHKE。为了防 replay/rollback，最终派生 key 时加入了一个单调递增的 128-bit per-DPU counter，counter 值会在交换前同步给客户端。Key exchange subkernel 本身仍由 `KSys` 保护（来源：Section 5, Figure 2）。

## 6. Implementation

### 6.1 Subkernel Loader

#### 6.1.1 Secure Key Storage

在 UPMEM 上，loader 通过一个专用 thread 保存 `KSys`，并把它拆进 8 个硬件寄存器。这个 thread 可执行 ChaCha20 block function，但 key 从不离开寄存器，只把输出矩阵写入 LSM。

#### 6.1.2 Enforcement of Control-Flow-Integrity

作者把 thread ID=0 且 `r20/r21` 不为 `tinvalid` 定义为 system mode。loader 在每个关键点都检查这个不变量，以确保只有正确的进入路径能触发 privileged logic。所有 subkernel 都不能访问 system mode registers。

#### 6.1.3 Protected Code Loading

`ldmai` 是 UPMEM 上唯一能把代码写进 LIM 的指令，所以 loader 把它也纳入 system-mode assertion。loader 用 `r20/r21` 作为固定操作数，并在退出 system mode 时把它们设成 `tinvalid`，这样任何直接跳到 `ldmai` 的 ROP 都会触发 DMA fault（来源：Section 6.1.3, Figure 3）。

#### 6.1.4 Replay Protection

loader 内部维护一个 128-bit monotonically increasing counter，作为会话绑定和 replay protection 的核心。它由专用 thread 管理，每次访问都会加一，溢出则 fault。

### 6.2 Subkernel Development

#### 6.2.1 Key Exchange Subkernels

由于完整 cryptographic library 太大，作者把 key exchange 拆成多个 subkernel，并用 subkernel chaining 保证执行顺序。实现上第二、第三阶段依赖 `mbedtls` 的 DHKE 和 SHA2，DH group 使用 `RFC 3526` 定义的 2048-bit MODP group。

### 6.3 Hypervisor and Guest-Side Development

hypervisor 被拆成两部分：一部分基于 `QEMU+KVM` 管 guest 初始化，另一部分叫 CI-switch，负责处理虚拟控制接口上转发来的 CI 请求。作者还实现了 virtual DPU ready line 来同步 guest 和 DPU 的 EM 互斥访问。Table 2 显示，Memclave 只比原版 UPMEM 少一点静态容量：LIM 从 24 KiB 变成 18 KiB，EM 从 64 MiB 变成 63 MiB，但 EM→LSM streaming 和 EM↔EM copy 的带宽与原版几乎一致（来源：Table 2）。

## 7. Evaluation

### 7.1 Evaluation Goals

评估分三层：核心机制的 microbenchmark、PrIM benchmark suite、以及完整应用（`MLP` 和 `BFS`）。作者还额外检查了安全目标和部署开销是否符合前文的 `SR/AR`。

### 7.2 Experimental Setup

实验跑在双路 Intel Xeon Silver 4216、Linux 5.15.0-142-generic 上，挂了 20 块 UPMEM DIMM，共 2,560 个 DPUs。使用 `upmem-2025.1.0` SDK，默认 `-O3`，每组结果取 5 次运行均值（含一次 warm-up）。PrIM 的 16 个 benchmark 都被移植到了 Memclave 上。

### 7.3 Microbenchmarks

Table 3 把动态开销拆得很清楚。一次 authenticated subkernel load 在 `Memclave-auth` 下是 `107.98 ms`，在 `Memclave-enc` 下是 `119.88 ms`，而 insecure baseline 只有 `8.14 ms`；其中 `Auth; Enc; Scan` 分别约为 `105.52; 0; 0.80 ms` 和 `107.53; 9.89; 0.80 ms`（来源：Table 3）。`SK unload` 只有约 `1.65 ms`，`key exchange` 则高达 `13.58/13.60 s`，主要瓶颈是 `mbedtls` 的大整数运算。`Enc(EM↔LSM)` 的吞吐只有 `15.43 MiB/s`，相对原始 `140.52 MiB/s` 下降了约十倍（来源：Table 3）。同时，静态微基准表明 EM↔LSM stream 和 EM↔EM copy 的带宽几乎与 UPMEM baseline 持平，说明 steady-state 计算路径并没有被大改（来源：Table 2）。

### 7.4 PrIM benchmarks

作者在 PrIM 的 16 个 benchmark 上验证兼容性。Figure 4(a) 显示，Memclave 对 compute-intensive subkernel 的执行时间通常接近 PIM-insecure baseline；但对很短、需要频繁 guest 协调的子任务，固定开销会主导。Figure 4(b)(c) 则表明 guest→DPU 和 DPU→guest 的传输行为对 pattern 很敏感：有些 workload 接近 parity，甚至因 worker 数增加略有优势；但 gather-heavy 的路径会明显变慢。

### 7.5 MLP Inference

MLP 采用 row-partitioned GEMV + ReLU 流水。作者扫了 `N={1k,2k,4k,8k,16k}` 的 layer width，发现随着计算强度增大，Memclave 的固定开销被逐渐摊薄；在 `N ≥ 4k` 时，Memclave 相对 PIM-insecure 的每层开销不超过 `1.5×`（来源：Figure 5）。这说明对真实规模的 dense inference，安全封装不会把 PIM 的优势完全吃掉。

### 7.6 Breadth-First Search (BFS)

BFS 用三个图评估 irregular workload：`loc-gowalla`、`LiveJournal1` 和 `roadNet-PA`，它们分别代表中等直径、宽前沿和超长直径、薄前沿。Figure 6 里 CPU 仍然是最快的；相对 PIM-insecure，Memclave 在 `LiveJournal1` 上约有 `1.1×` 的额外开销，而在 `loc-gowalla` 和 `roadNet-PA` 上因为每层工作量更小、guest mediation 更频繁，变慢更明显（来源：Figure 6）。

### 7.7 Implementation Footprint

loader 只占固定 `8 KiB` LIM；系统 subkernels 预留 `1 MiB` EM，留下 `63 MiB` 可用。DPU-resident TCB 约 `0.9k SLOC`，hypervisor medation 约 `1.1k SLOC`。Table 7 说明 guest API 基本是一一映射，主要是 `dpu_alloc/load/launch/xfer/broadcast` 的 secure replacement；Table 8 则把 `r20/r21`、thread control、`ldmai`、guest-writable LIM/LSM 和 CI 直控等敏感特性标成禁止，并给出 mutex/spin barrier、subkernel chaining、`mram_read` 等替代方案（来源：Table 7, Table 8）。

### 7.8 Cross-System Capability & Comparisons

Table 5 说明 Memclave 是少数在真实硬件上实现、同时保持 software-only 的方案。和 SE-PIM/PIM-Enclave 相比，它不依赖硬件改造；和 MPC-on-PIM 相比，它不把问题大规模外包给 host-side cryptography，也不牺牲非线性 workload 的实用性。整体上它的 TCB 更接近 `Hyp + LIM`，而不是大型 host MPC 栈（来源：Table 5）。

### 7.9 Security Analysis

Table 6 把三类高风险攻击和对应机制映射得很清楚：`SR1` 的 code integrity 由 authenticated subkernels 和 staged load 保证，`SR2` 的 data confidentiality 由 encrypted channel、per-session key 和 sealed outputs 保证，`SR3` 的 privilege safety 由 trampoline CFI、restricted ABI 和 forbidden-opcode filter 保证，`SR4` 的 anti-replay/rollback 由 counter-bound key derivation 保证，`SR5` 则依靠 pre-boot 阶段的 CI unmap。对应开销也被量化了：`SR1` 约 `99.85 ms`，`SR2` 约 `10.126 ms / two-way transfer`，`SR3` 约 `2.9 ms`，而 `SR4` 和 `SR5` 基本是零运行时开销（来源：Table 6）。

## 8. Discussion

### 8.1 VM Overhead

由于 Memclave 跑在 `KVM/QEMU` VM 里，ready line 和 EM 访问会引入额外的 VM exit、page-table walk 和 page fault 代价。作者认为这些开销是 orthogonal 的，如果把后端挪到内核态，或者减少 user-space mediation，实际表现还可以再压低；同时，原版 UPMEM 还依赖 CI fast path，而 Memclave 为了安全会禁掉这些路径，因此对比 insecure baseline 时属于保守上界。

### 8.2 Generality and applicability

作者把 Memclave 抽象成四个可迁移组件：可门控的 device command path、一个小而可测量的 execute-only runtime、一个 bulk DMA-addressable data region、以及 guest/device-exclusive 的访问窗口。这个抽象不仅适合 UPMEM，也能映射到其他 PIM 家族，甚至可以作为 GPU/NPU/FPGA 的安全设计模板，但前提仍是存在可信 mediator、可信 runtime 和密钥隔离机制。

## 9. Conclusion

Memclave 证明了：在 commodity PIM 上，不改硬件也能把 integrity 和 confidentiality 做出来。它用 TPM-attested hypervisor 加轻量 on-DPU loader 把 control plane、code loading 和 key management 都收紧了，同时尽量保留原有编程方式。实验表明，steady-state 计算开销很小，真正的成本主要来自 authenticated loading、session setup 和 guest mediation；但对现实规模的 `MLP` 和部分 `BFS` 场景，它仍然能维持可接受的 overhead，并保持较小的 on-device TCB（来源：Section 9）。