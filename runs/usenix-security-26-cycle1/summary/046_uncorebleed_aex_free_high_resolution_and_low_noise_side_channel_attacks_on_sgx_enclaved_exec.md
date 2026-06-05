## 总体概括

这篇文章的大致领域是 Intel SGX confidential computing 的 side-channel security，重点研究性能监控接口（Performance Monitoring Counters, PMCs）在 enclave 执行期间是否真的被 SGX 屏蔽。

它要解决的问题是：既有研究普遍认为 SGX 会禁用 PMCs，从而缓解 PMC-based side-channel attacks；但作者发现这一结论只覆盖 core PMCs，未充分评估 modern Xeon processors 中的 uncore PMCs。论文证明 uncore PMCs 仍会记录与 enclave execution 相关的事件，并可被攻击者用于泄露 enclave secrets（来源：Figure 2，正文 Section 3）。

研究动机是：SGX 的威胁模型允许 OS/hypervisor 不可信，而 uncore PMCs 属于 privileged software 可配置的 architectural interface。如果这些计数器可以以细粒度、低噪声观察 enclave memory accesses，那么现有依赖 AEX/page fault/interrupt 的防御，如 AEX-Notify 与 TLBlur，可能无法阻止泄漏。

作者的核心方法是：逆向分析 M2M uncore subsystem 中的 `PKT_MATCH` event，发现它支持 programmable physical-address filtering，匹配粒度为 64 B cache line，并在多代 Xeon Scalable processors 上仍然可用；随后构造 UncoreBleed，通过强制 DRAM access、高频 polling sampling 和多 M2M box 并行监控，实现 AEX-free、high-resolution、low-noise 的 SGX side-channel attack（来源：Figure 3、Table 2、Figure 7）。

重要成果包括：UncoreBleed 可从 enclaved Libjpeg decompression 中重建 JPEG 图像轮廓；还可在部署 TLBlur 与 AEX-Notify 的 off-the-shelf SGX 平台上，从一次 RSA decryption 中恢复私钥 bit，实验覆盖 64、128、256-bit private exponents，每种长度重复 3 次均成功恢复全部 key bits（来源：Figure 9、Figure 11，正文 Section 6.2）。

## 1. Introduction

论文首先指出，Intel SGX 通过 enclave、EPC 与 Memory Encryption Engine (MEE) 隔离应用与 OS/hypervisor，被云平台用于 confidential computing。既有研究声称 Intel 为安全原因在 enclave execution 中禁用 PMCs，但 Intel 文档只明确说明 core PMCs 会停止累计，并未声明所有 PMCs 尤其 uncore PMCs 都被禁用。

作者提出三个研究问题：Q1 是 SGX enclave 执行期间是否所有 PMCs 都被禁用；Q2 是仍活跃的 uncore PMCs 是否能泄露 fine-grained secrets；Q3 是这种攻击是否能绕过 TLBlur with AEX-Notify。论文的核心发现是：core PMCs 被抑制，但 uncore PMCs 仍记录 enclave-correlated events；其中 M2M `PKT_MATCH` 支持 64 B address-based monitoring，可构成实际攻击面（来源：Figure 2、Figure 3）。

UncoreBleed 与 prior controlled-channel attacks 的区别在于不触发 Asynchronous Enclave Exit (AEX)，不依赖 page fault 或 interrupt；与 timing contention attacks 相比，它直接通过 uncore PMC 观察特定 DRAM accesses，因此噪声更低。作者展示了两类 case studies：Libjpeg 图片恢复，以及在 TLBlur 防护下恢复 RSA private keys（来源：Figure 9、Figure 11）。

## 2. Background and Related Work

### 2.1 Intel SGX

SGX 允许进程在自身虚拟地址空间中创建 hardware-isolated enclave，enclave pages 由 Enclave Page Cache (EPC) 支撑。CPU package 中的 Memory Encryption Engine (MEE) 位于 LLC 与 memory controller 之间，在 EPC cache lines 离开 CPU die 前进行加密和认证。Enclave 通过 `EENTER` 进入，遇到 interrupt 时触发 AEX，将上下文保存到 State Save Area (SSA)，之后通过 `ERESUME` 恢复。

论文强调 Xeon server platforms 是研究对象，因为这些平台同时支持 SGX 与丰富的 core/uncore performance monitoring hardware。实验平台包括 Ice Lake-SP、Sapphire Rapids-SP、Emerald Rapids-SP 等 SGX-capable Xeon，并列出 5 套系统配置（来源：Table 1）。

### 2.2 Core and Uncore Domains of Intel CPUs

Intel 现代处理器分为 Core domain 与 Uncore domain。Core domain 包含 L1/L2 cache、执行单元、branch predictor、load/store units 与 per-core PMUs。Uncore domain 包含共享资源与互连，包括 LLC/CHA、Mesh Network、iMC、M2M Bridge 等。

论文用 Xeon memory transaction flow 解释攻击观察点：core 发出 load/store，L1/L2 miss 后访问 LLC/CHA；L3 miss 后请求进入 ToR 并通过 mesh flits 传输；M2M Bridge 将 mesh protocol 转为 memory-controller protocol；iMC 再转为 DDR commands，最终访问 DRAM（来源：Figure 1）。

### 2.3 Hardware Performance Monitoring

PMCs 用于统计 cache miss、branch misprediction、instruction retirement 等 microarchitectural events。Core PMCs 位于每个 core 的 PMU；uncore PMCs 位于共享组件，如 LLC slices/CHAs、iMCs、M2M bridges、interconnects。Uncore PMON boxes 通常提供四个 48-bit counters、对应控制寄存器以及全局 start/stop/freeze/clear MSRs。作者指出 5th-generation Xeon Emerald Rapids 支持超过 2000 个 uncore events，说明 uncore monitoring 能力已非常丰富（来源：正文 Section 2.3）。

### 2.4 Software-only Side-Channel Attacks Against Intel SGX

论文将 SGX software-only side channels 分为两类。第一类是 microarchitectural contention attacks，利用 shared cache/TLB 等资源的 timing difference，但噪声较大，也可被 partitioning 或 flushing 防御缓解。第二类是 architectural-interface attacks，利用 page tables、interrupts、RAPL 等接口，通常通过 page faults 或 interrupts 触发 AEX，以 page 或 instruction granularity 观察 enclave。

UncoreBleed 的定位是第三种更接近 architectural interface 的路径：它利用 uncore PMC interface，但不需要 page fault、interrupt 或 AEX。论文指出最接近的工作是针对 AMD SEV-SNP 的 PMC attack，但该工作使用 core PMC events 且仍需要 interrupts single-step VM；UncoreBleed 则是 SGX 上第一个 PMC-based side channel（来源：正文 Section 2.4）。

## 3. Revisiting PMC Behaviors in SGX Enclaves

本节重新评估 SGX enclave 中 PMCs 的真实行为。实验在 Xeon Silver 4314 (Ice Lake-SP) 上进行，选择 representative core/uncore events，构造 microbenchmarks，在 production-mode SGX enclave 与 non-enclave 环境中分别运行，并用 1 ms interval 的 privileged `perf` sampling 对比 event counter growth（来源：正文 Section 3）。

### 3.1 Core PMC Behaviors

作者测试了两个 core events：`INSTRUCTIONS` 与 `BR_INST_RETIRED.ALL_BRANCHES`。`INSTRUCTIONS` 通过 `IA32_FIXED_CTR0` 统计 retired instructions，microbenchmark 执行 `10^7` 个 `nop`；`BR_INST_RETIRED.ALL_BRANCHES` 通过 event selector `0xC4` 统计 retired branch instructions，也以 `10^7` iterations 产生高频 branch events（来源：正文 Section 3.1）。

结果显示，non-enclave 中两个 core event count 达到预期的 `10^7` 量级，而 enclave 中仅为数百，确认 sensitive core PMCs 在 SGX enclave execution 中被有效抑制（来源：Figure 2）。

### 3.2 Uncore PMC Behaviors

作者进一步测试 memory hierarchy 中三个 uncore boxes：CHA、M2M、iMC。选取的事件包括 `CHA: TOR_INSERT`、`M2M: TAG_HIT`、`iMC: ACT_COUNT` 与 `CAS_COUNT`。其中 `TOR_INSERT` 使用 8 GB memory、64 B stride、`10^8` iterations 产生 ToR insertions；`TAG_HIT` 使用 `flush+reload` 对同一 memory block 重复访问 `10^7` 次；`ACT_COUNT/CAS_COUNT` 通过交替访问同一 DRAM bank 不同行的两个 page-aligned addresses 诱发 row activation 与 column access，地址搜索使用约 32 GB，即 64 GB 物理内存的约 50%（来源：正文 Section 3.2）。

结果表明四个 uncore events 在 enclave 与 non-enclave 中的 counts 几乎相同，说明 SGX 对 core PMCs 的抑制没有扩展到 uncore PMCs；uncore performance monitoring 在 enclave 内仍然 operational，并可能形成 side channel（来源：Figure 2）。

## 4. Reverse Engineering M2M Filtering

本节逆向分析 M2M subsystem 中的 `PKT_MATCH`，因为普通 uncore events 会聚合 system-wide events，噪声大且分辨率低；而 `PKT_MATCH` 支持 programmable filtering，理论上可选择性统计匹配特定 physical address 的 packet-level memory traffic。

作者在 Table 1 所列多代 Xeon 平台上系统研究 `PKT_MATCH`：先在 Skylake-SP 上确定 filtering semantics，再在 SGX-capable Xeon 上恢复可用寄存器与 event code，最后逆向 physical address-to-M2M mapping，为后续 UncoreBleed attack 打基础。

### 4.1 Characterizing PKT_MATCH in M2M

根据 Intel Skylake-SP 文档，`PKT_MATCH` 由 `ADDRMATCH0/1`、`ADDRMASK0/1` 与 `OPCODE_MM` 五个 32-bit registers 配置。作者重点分析 address matching：`ADDRMATCH0` 覆盖 physical address bits `[31:0]`，`ADDRMATCH1` 低 15 bits 覆盖 `[46:32]`，`ADDRMASK` 结构类似。

实验发现，当 `ADDRMATCH` 指定某物理地址且 `ADDRMASK` 为 0 时，访问该地址所在 64 B cache line 内任意 offset 都触发 `PKT_MATCH`，超出该 cache line 则不触发，说明匹配粒度为 64 B（来源：Figure 3）。进一步 bit-wise analysis 显示，`ADDRMASK` 中 bit 为 1 表示 “don’t care”，bit 为 0 表示精确匹配；最低 6 bits 被忽略，因为粒度是 64 B（来源：正文 Section 4.1）。

### 4.2 Recovering PKT_MATCH on SGX-Capable Xeon Processors

作者发现 Intel 文档在 SGX-capable Xeon 上不完整或错误：Ice Lake-SP 文档中的 filter register addresses 无法正常编程；Sapphire Rapids-SP 与 Emerald Rapids-SP 文档甚至移除了 `PKT_MATCH` event。论文因此恢复了真实可用的 register addresses 与 event codes（来源：Table 2）。

#### 4.2.1 Identifying Correct Register Addresses

在 Skylake-SP 与 Cascade Lake-SP 上，`PKT_MATCH` event code 为 `0x4C`，filter registers 位于 PCI device `8086:2066` 的 offsets `0x268-0x274`。Ice Lake-SP 文档沿用这些信息但实际不可用。作者利用 `OPCODE_MM` 默认值 `0x000000F0` 以及寄存器相对位置作为 fingerprint，在 Ice Lake-SP PCI configuration space 中找到 device `8086:344A`，正确 offsets 为 `ADDRMATCH 0x490,0x494` 与 `ADDRMASK 0x498,0x49C`，编程后恢复预期 `PKT_MATCH` 行为（来源：Figure 4、Table 2）。

#### 4.2.2 Exposing Undocumented Event Code

在 Sapphire Rapids-SP 和 Emerald Rapids-SP 上，filter registers 仍存在，但 `PKT_MATCH` event 从文档 event list 中消失。作者在 Sapphire Rapids-SP 上 brute-force 搜索 256 个 M2M event codes (`0x00-0xFF`)，发现只有 `0x36` 对被监控 64 B memory block 的访问产生预期 counter growth；Emerald Rapids-SP 也确认 `0x36` 对应 `PKT_MATCH`。这说明 Intel 从 Sapphire Rapids 开始将 `PKT_MATCH` event code 从 `0x4C` 改为 undocumented `0x36`（来源：Figure 5、Table 2）。

### 4.3 Uncovering Address-to-M2M Mapping

Xeon Scalable processors 通常有 4 个 M2M boxes，每个 box 只观察一部分 memory traffic。要监控具体 physical address，必须知道该 address 被路由到哪个 M2M box。作者假设 routing 采用类似 DRAM bank indexing 的 XOR-based linear hash：4 个 boxes 需要 2 个 XOR functions 产生 box index bits。

逆向方法是从 physical address `X` 出发，逐位翻转 bit 6 以上的地址位，并观察 `PKT_MATCH` 由哪个 M2M box 计数；若翻转某 bit 改变 routing，则该 bit 参与 hash。再通过成对翻转判断哪些 bits 位于同一 XOR chain。结果表明，在 SGX-capable Xeon processors 上，physical address bit 8 是参与 mapping 的最低位；只在 bit 8 不同的两个地址会路由到不同 M2M boxes。因此，在同一 4 KB page 内，攻击者可用不同 M2M boxes 并行监控不同 256 B regions（来源：Figure 6，正文 Section 4.3）。

## 5. UncoreBleed

本节提出 UncoreBleed：第一个针对 SGX enclaves 的 performance-counter-based side channel，特点是 AEX-free、high-resolution、low-noise。它基于 `PKT_MATCH` 的 64 B physical-address filtering 与 address-to-M2M mapping，实现对 enclave memory accesses 的 passive monitoring。

### 5.1 Threat Model

攻击者模型与 prior SGX controlled-channel attacks 一致：攻击者控制 enclave 下方的 OS/hypervisor，有权限配置 uncore PMCs，但没有物理访问权限，也不假设 enclave 内部软件漏洞。目标平台是支持 SGX 的 Intel Xeon processors，enclave 运行 production mode，debug disabled，系统可包含 latest microcode updates；HyperThreading 关闭以符合 TLBlur 等最新防御设置（来源：正文 Section 5.1）。

攻击者知道 victim enclave 的 compiled code，因此可重建 memory layout 并识别 sensitive code regions；未知的是 runtime secrets，例如 cryptographic keys。与 cache/TLB contention attacks 不同，UncoreBleed 不依赖 subtle timing difference；与 page-fault/interrupt controlled channels 不同，它不触发 PF、interrupt 或 AEX。

### 5.2 Overview

UncoreBleed 包含三个步骤。第一，Locating Sensitive Targets：定位 target enclave program 中 secret-dependent virtual addresses，且目标不需要位于不同 pages，因为 UncoreBleed 有 64 B resolution。第二，Runtime Monitoring：通过 OS-controlled page-table walks 将 sensitive virtual addresses 转为 physical addresses，再用逆向得到的 address-to-M2M mapping 找到对应 M2M box，配置 `PKT_MATCH` 进行 passive collection。第三，Secrets Recovery：将 temporal traces 与程序知识关联，恢复 secrets（来源：Figure 7）。

### 5.3 Forcing DRAM Accesses

`PKT_MATCH` 观察的是到 DRAM 的 traffic，因此 sensitive targets 必须绕过 cache。SGX EPC memory 硬件强制为 write-back cacheable，不能简单通过 page-table attributes 关闭缓存。`WBINVD` 虽可 flush 整个 LLC，但一次 flush 消耗 tens of millions of CPU cycles，期间 enclave accesses 仍可能命中 cache，因此不实用（来源：正文 Section 5.3）。

UncoreBleed 选择在 kernel mode 设置 `CR0.CD` bit，使 enclave execution core 执行 uncacheable (UC)-like accesses，从而阻止 cache allocation/fills。虽然 EPC memory 硬件层面仍是 write-back cacheable，但该 core 的访问会 bypass caches 并到达 DRAM，进而可被 `PKT_MATCH` 观察（来源：正文 Section 5.3）。

### 5.4 High-Resolution Monitoring Primitive

UncoreBleed 不使用 SGX-Step，因为 SGX-Step 依赖频繁 AEX。作者设计了由 high-frequency sampling、execution slowdown 与 parallel monitoring 组成的 primitive。

**Fine-Grained Sampling**：Linux `perf` 最短 interval 为 1 ms，太粗。作者实现 lightweight Linux kernel module，直接 polling M2M PCIe registers：每轮执行 “read timestamp; read event”，sampling thread 绑定 dedicated core，并用 `mlock` 防止采样进程页面被换出。该方法在 Bronze 3408U 和 Silver 4514Y 平台上达到最短 650 ns sampling interval（来源：正文 Section 5.4）。

**Stretching Enclaved Execution**：传统 RSA 中，2048-bit key 的一次 loop iteration 约 5500 ns，4096-bit key 约 12000 ns，高于 650 ns，因此可逐 iteration 捕获 key bit。但 WolfSSL v5.8.0 与 MbedTLS v2.6.0 等现代库使用 sliding-window exponentiation，使 loop iteration 常只有 tens of nanoseconds。UncoreBleed 通过 `CR0.CD` 带来约 1200x per-instruction cost inflation，再结合最低 base frequency、`IA32_CLOCK_MODULATION` 12.5% duty cycle、禁用 turbo boost 与 powersave P-state，将 instruction throughput 降到 uncached baseline 的约 1/2 至 1/3，总放大约 2500-3600x，使 tens-of-nanoseconds iterations 膨胀到 tens of microseconds（来源：正文 Section 5.4）。

**Parallel Monitoring**：由于单一 sensitive target 往往不足以恢复复杂 secrets，UncoreBleed 利用每个 M2M box 独立的 `PKT_MATCH` counter 并行监控多个 targets。作者平台中并行度示例为 4，受 M2M devices 数量限制（来源：正文 Section 5.4、Figure 6）。

## 6. Security Implications of UncoreBleed

本节用两个 case studies 说明 UncoreBleed 的实际安全影响：Libjpeg image recovery 与 TLBlur-protected RSA key recovery。前者展示 64 B granularity 可以区分同一 code page 内的 secret-dependent branches；后者展示 UncoreBleed 可绕过 AEX-Notify/TLBlur 这类 page-table/AEX 防御。

### 6.1 Recover Pictures from Libjpeg

Libjpeg 将 JPEG 图片分为 8x8 DCT blocks，每个 block 有 1 个 DC coefficient 与 63 个 AC coefficients。`jpeg_idct_islow()` 在 inverse DCT 中有 data-dependent optimization：若某行或列所有 AC coefficients 为 0，则走 fast path；否则走 normal path 并执行完整 multiply-accumulate computations。该 branch 泄露 non-zero AC coefficients 的存在，从而可恢复图像 block structure 与 contours（来源：Figure 8a，正文 Section 6.1）。

实验目标是 Libjpeg-turbo v3.0.3 上的 `jpeg_idct_islow()`，平台为 Xeon Bronze 3408U。由于该函数完全位于单一 code page 且无进一步 calls，prior page-level controlled channels 不能直接区分 fast path 与 normal path；UncoreBleed 以 64 B 粒度可直接区分同一 page 内的路径（来源：正文 Section 6.1）。

攻击定位 loop entry 与 fast-path code：loop entry 只有 10 B，且与 fast path 相邻；将 filter 对齐到该 64 B block 后，fast path 表现为 sharp counter spike 后短暂停顿，normal path 表现为小幅 counter increase 后长暂停。采样 trace 可得到类似 `F, F, N, N, N, F` 的路径序列，其中 `F` 表示 fast path，`N` 表示 normal path（来源：Figure 10，正文 Section 6.1）。

通过聚合所有 DCT blocks 的 traces，作者恢复了多种分辨率 JPEG 的 visual contours。展示的图片分辨率依次为 900x600、2160x1280、4016x2016、6016x4016 pixels，UncoreBleed 重建图显示可提取 Libjpeg 解码中的视觉信息（来源：Figure 9）。

### 6.2 Recover TLBlur-Protected RSA Keys

TLBlur 是 commodity SGX 平台上针对 controlled-channel attacks 的 practical software-only defense，利用 AEX-Notify 在 enclave 从 interrupt/page fault 恢复时预取 sensitive pages 到 TLB，从而隐藏 page-table walks。但 TLBlur 不能防御直接监控 physical memory activity 的攻击。UncoreBleed 不触发 AEX，也不依赖 page-table observation，因此绕过 TLBlur 与 AEX-Notify（来源：正文 Section 6.2）。

实验使用 TLBlur open-source repository 中的 RSA workload；作者确认该 repository 自带的 page-fault-based RSA attack 已被 TLBlur 完全缓解，然后在 Xeon Silver 4514Y 上用 UncoreBleed 攻击 TLBlur-protected RSA（来源：正文 Section 6.2）。

关键 secret-dependent function 是 `modpow()`：如果当前 key bit 为 0，只执行 `square()`；如果为 1，则执行 `square()` 与 `multiply()`。UncoreBleed 分别监控 `square()` 与 `multiply()` 的 physical locations。由于不同 target 可能映射到同一 M2M device，作者利用 Section 4.3 的 mapping 选择合适地址，使 `multiply()` 与 `square()` 映射到不同 M2M boxes 并可独立监控（来源：Figure 8b，正文 Section 6.2）。

在 runtime monitoring 中，`ecall_rsa_decode()` 由 `tlblur_enable()` 与 `tlblur_disable()` 保护并包含关键 `modpow()`。UncoreBleed 只 passive monitor `square()`/`multiply()`，不触发 TLBlur 的 prefetching。`square()` trace 标记每个 iteration boundary；若同一 iteration 中 `multiply()` counter 增加，则 key bit 为 1，否则为 0。Figure 11 展示的 trace 恢复出 key bits `0100100011`（来源：Figure 11）。

作者分别测试 64、128、256-bit private exponents，每种长度重复攻击 3 次，所有 runs 均成功恢复每一个 key bit，说明 UncoreBleed 可从一次 TLBlur-protected RSA decryption 中恢复 private key bits（来源：正文 Section 6.2）。

## 7. Discussion and Mitigation

论文讨论 UncoreBleed 在 dual-socket、其他 uncore events 与 Intel TDX 上的扩展可能性，并分析现有防御。

**UncoreBleed on Dual-Socket Platforms**：作者在 Supermicro X13DEI 上测试一颗或两颗 Xeon Silver 4514Y。single-socket 配置枚举出一组 4 个 M2M boxes (`fe:0c.0-fe:0f.0`)；dual-socket 配置枚举出两组各 4 个 M2M boxes (`fe:0c.0-fe:0f.0` 与 `7e:0c.0-7e:0f.0`)。访问 socket 0 core 只触发第一组 counters，访问 socket 1 core 只触发第二组 counters，说明每个 socket 保持私有 M2M monitoring capability，UncoreBleed 可在 dual-socket 中通过定位 enclave 所在 socket 使用对应 M2M group（来源：正文 Section 7）。

**Other Potential Uncore Events**：作者指出 UPI 与 CXL 也有类似 programmable filtering events。UPI 的 `TxL_BASIC_HDR_MATCH` 与 `RxL_BASIC_HDR_MATCH` 可按 transaction type、packet category、source locality 过滤 inter-socket memory packets。作者在 Xeon Gold 6230 上初步测试 `RxL_BASIC_HDR_MATCH`，当 socket 0 thread 条件写入 socket 1 thread 反复写入的 physical address `P` 时，socket 1 event counter 出现清晰 spikes，而访问其他地址无变化（来源：正文 Section 7）。5th Generation Xeon 起的 CXL uncore PMCs 也支持 packet match/mask filters，可能分解共享 CXL.mem traffic 并推断 enclave memory-access patterns。

**UncoreBleed on Intel TDX**：作者在 Xeon Silver 4514Y 默认 TDX 配置上确认 `PKT_MATCH` 仍能观察 running TD 的 targeted memory traffic。Intel 在 disclosure 回复中也表示 SGX/TDX 不以阻止 host 访问 general performance monitoring capabilities 为目标。完整 TDX attack 需要解析 TD 内 sensitive target 的 HPA：GPA-to-HPA 可由 host provisioning TD pages 时学习，GVA-to-GPA 虽不能直接读取 guest page tables，但可参考 TDXdown 等通过 templating 推断；完整实现留作 future work（来源：正文 Section 7）。

### 7.1 Mitigation

最直接的缓解是类似 SGX 对 core PMCs 的处理，在 enclave execution 期间禁用 uncore PMCs，至少禁用 `PKT_MATCH`；但这会影响 runtime performance analysis。根据 Intel feedback，Intel 不计划禁用 uncore PMCs capabilities（来源：正文 Section 7.1）。

PMC-specific defense 方面，TEEcorrelate 通过将 counter updates 聚合到粗时间窗口并加入 controlled noise 降低 leakage，但需要 hardware modifications，当前 Xeon processors 不支持（来源：正文 Section 7.1）。

对于 controlled-channel mitigations，Interrupt Detection 与 Page pinning 对 UncoreBleed 效果有限。Interrupt Detection 假设攻击会产生 AEX/interrupt，而 UncoreBleed 不产生这些事件；Page pinning 将 sensitive pages 保持在 TLB 中以减少 page faults/page-table walks，但 UncoreBleed 直接监控 physical memory accesses，即使 sensitive pages 都 pinned in TLB 仍然有效（来源：正文 Section 7.1）。

Randomization 与 Memory access obliviousness 理论上更强。强 runtime randomization 可阻止攻击者预先定位包含 sensitive functions 的 physical pages，但频繁 re-randomization overhead 高。ORAM-based execution 或 compiler-enforced deterministic memory accesses 可消除 secret-dependent memory access patterns，但通常需要侵入式代码修改、manual annotations，并带来高性能开销，因此对复杂或 legacy enclaves 不实用（来源：正文 Section 7.1）。

## 8. Conclusion

论文结论是：长期以来 “SGX 禁用 PMCs” 的安全假设不完整。SGX enclave execution 中 core PMCs 被抑制，但 uncore PMCs 仍活跃。作者识别并逆向了 M2M uncore subsystem 的 `PKT_MATCH` event，证明其支持 64 B granularity 的 enclave memory-access monitoring，并在多代 SGX-capable Xeon processors 上可用，尽管 Intel 文档存在缺失或错误（来源：Table 2、Figure 3）。

基于这些发现，UncoreBleed 成为第一个针对 SGX 的 PMC-based side-channel attack：不触发 AEX，低噪声，高分辨率。实验成功从 JPEG images 中重建视觉内容，并在 TLBlur 防护存在时从单次 RSA decryption 中恢复 private keys，说明 active uncore PMCs 是此前被低估的 enclave confidentiality threat（来源：Figure 9、Figure 11，正文 Section 8）。

## Ethical Considerations

作者声明所有实验都在其完全控制的机器上进行，没有在未获授权的系统上测试。潜在相关方包括 Intel、cloud providers、enclave developers 与 academic security community。作者在提交后向 Intel PSIRT 报告 UncoreBleed，提供论文与代码。Intel 将该问题归为其 threat model 范围外，重申建议 enclave code 遵循 constant-time/data-oblivious practices，并表示不计划针对 UncoreBleed 提供 specific mitigation；Intel 要求作者提前通知公开披露与 artifact release 时间，以准备 customer messaging（来源：Ethical Considerations）。

## Open Science

作者公开了 software artifacts，DOI 为 `https://doi.org/10.5281/zenodo.17902416`。仓库包含 6 个 subdirectories：`MicroBenchmark/` 用于比较 production-mode SGX enclave 与 non-enclave 中 core/uncore PMCs；`EventAnalysis/` 用于研究 `PKT_MATCH` 行为；`ReverseM2MMap/` 提供 address-to-M2M reverse engineering；`tools/` 包含 VA-to-PA translation、PA-to-M2M mapping、`PKT_MATCH` configuration、high-frequency sampling 与 kernel modules；`Demo/` 和 `RecordAnalysis/` 包含 end-to-end case studies 与 offline trace-processing scripts（来源：Open Science）。