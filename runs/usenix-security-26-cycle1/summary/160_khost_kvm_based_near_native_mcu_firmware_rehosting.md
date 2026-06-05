## 总体概括

这篇文章的大致领域是 MCU firmware rehosting 与 firmware fuzzing，目标是在不依赖真实硬件的情况下，高效、较高保真地运行和分析 ARM Cortex-M MCU firmware。它要解决的问题是：现有 QEMU-like emulation 性能开销大，HLE/native execution 方法又常因替换 HAL 或改写语义而缩小执行范围、降低行为保真度。

作者的核心方法是 Khost：一个基于 ARM KVM 的 near-native MCU firmware rehosting framework。它通过 Auxiliary Page Table (APT)、Extended CPU (eCPU)、software-based NVIC、MMIO Monitor、Coverage Collector 和 Firmware Loader，使 ARMv7-M firmware 能在 ARMv8-A 高性能平台上以接近 native 的方式运行，同时支持 coverage-guided fuzzing（来源：Figure 2）。

主要结果是：在 CoreMark-PRO 上，相比 KunPeng ARM server 上的 QEMU，Khost 将复杂计算任务开销降低 90.0% 到 95.5%；在 Simbench 上，系统级操作最高降低 98.5% 开销（来源：Table 3、Table 4）。在 12 个 real-world firmware fuzzing 中，Khost 相比 HALucinator 最高提升 197.5× throughput，相比 Fuzzware 最高提升 68.6× throughput，并发现 16 个 unique crashes、确认 10 个 bugs，其中 5 个为 previously unknown bugs（来源：Table 5、Table 6）。

## 1. Introduction

论文指出，MCU 广泛存在于 IoT、工业控制、医疗设备、智能家居等场景，其 firmware 漏洞可能导致 DoS、隐私泄露、数据损坏甚至物理损害。Dynamic analysis，尤其 fuzzing，是发现漏洞的重要技术，但 MCU firmware 与定制外设、有限硬件资源和多样化设备强绑定，使直接在硬件上分析成本高且可能损坏设备。

现有 rehosting 方法分为几类：QEMU-like emulator + hardware peripheral、QEMU-like emulator + peripheral model、QEMU-like emulator + hand-written library function、native execution + hand-written library function。它们分别存在效率低、scope 受限、人工成本高或语义不准确的问题（来源：Table 1）。Khost 被定位为 “KVM-based emulator + peripheral model”，在效率、scope 和自动化之间取得更好平衡（来源：Table 1）。

论文的关键洞察是：许多 ARMv8-A 高性能处理器支持 KVM 和 32-bit execution，可执行大量 MCU 常见操作，因此可以利用 KVM 的 hardware-assisted virtualization 来 rehost MCU firmware。但直接使用 KVM 会遇到 MCU 无 MMU、ARMv7-M/ARMv8-A 指令行为不兼容、NVIC/GIC 中断机制不兼容、缺少 fuzzing instrumentation 与高效 peripheral interaction 等问题。Khost 通过 APT、eCPU、software NVIC、MMIO Monitor 和 coverage wrapper 解决这些问题（来源：正文，Section 1）。

## 2. Background

### 2.1 MCU Firmware & Rehosting

MCU firmware 是直接管理硬件部件的低层软件，通常是包含 peripheral drivers、轻量 OS library 和 application logic 的 monolithic binary。Rehosting 的目标是在虚拟环境中近似目标 MCU 硬件依赖，使 firmware 行为接近真实硬件执行。论文强调，高保真 rehosting 至少需要正确建模两类对象：ISA 和 hardware peripherals（来源：正文，Section 2.1）。

### 2.2 Memory Types for ARM

ARMv8-A 将内存区域分为 Normal 和 Device 两类。Normal memory 用于 RAM、Flash、ROM 等代码和大多数数据区域，可缓存且允许优化；Device memory 用于 MMIO 等有副作用的访问，尤其 Device-nGnRnE 禁止 merging、reordering 和 speculative reads，因此性能最低。错误的 memory type/attribute 会导致异常、崩溃或显著性能下降，这是后续 APT 设计的背景（来源：正文，Section 2.2）。

### 2.3 ARM Cortex-A/M

ARM Cortex-A 面向高性能，Cortex-M 面向低功耗 MCU。论文关注 ARMv7-M MCU firmware 和 ARMv8-A host platform 的差异：ARMv7-M 只支持 Thumb-v2 instruction set，而 ARMv8-A 主要面向高性能平台，但通过 AArch32 支持 32-bit legacy execution。这为在 ARMv8-A 上执行部分 MCU firmware 提供可能，也引出指令行为不兼容问题（来源：正文，Section 2.3）。

### 2.4 KVM Technology

KVM 是集成在 Linux kernel 中的 hardware-assisted virtualization 技术。在 ARM 上，KVM 依赖 EL0 到 EL3 的 exception levels，并通过 trap/eret 机制拦截 privileged instructions、MMIO access、system register interaction。ARM KVM 使用 two-stage address translation：Stage 1 将 guest virtual address 映射到 intermediate physical address，Stage 2 由 hypervisor 映射到真实 physical address（来源：Figure 1）。频繁 trap 会带来 context switch 和 instruction emulation 开销，这是 Khost 设计中要避免的关键成本（来源：正文，Section 2.4）。

## 3. Challenges

### 3.1 Ineffective Memory Access Handling

MCU firmware 通常没有 MMU，无法配置 KVM 需要的 Stage 1 mapping。ARM 中当 Stage 1 MMU disabled 时，所有 memory region 会被视为 Device-nGnRnE，导致 cache disabled 且不能使用读写优化，进而引发大量 trap events 和显著性能下降。这个问题直接阻碍 KVM 对 MCU firmware 的高效 rehosting（来源：正文，Section 3.1）。

### 3.2 Incompatible Instruction Behavior

ARMv7-M 中一些特殊寄存器和指令行为在 ARMv8-A/KVM 环境中不存在或不受支持。例如 Interrupt Program Status Register、Base Priority Register、CONTROL register 对 RTOS-like firmware 的 privilege separation 和 system call handling 很关键；若无法正确支持，会破坏执行语义。另一个问题是 KVM 不支持 MMIO 上的 post-indexed addressing write-back，可能导致 base register 无法同步更新，从而破坏 MCU state consistency（来源：正文，Section 3.2）。

### 3.3 Incompatible Interrupt Behavior Handling

ARMv7-M 使用 NVIC，为每个 interrupt source 分配独立 vector address，可低延迟 dispatch 到对应 handler；ARMv8-A 使用 GIC，所有 interrupt 经共享入口进入后由软件分发。两者结构、priority 和 delivery semantics 不同，因此 ARMv8-A 的 GIC 无法原生满足 MCU firmware 预期的 NVIC 异步中断模型（来源：正文，Section 3.3）。

### 3.4 Lacking Fuzzing Support

在 KVM 上 fuzz MCU firmware 缺少合适的 system-level 支持。Coverage collection 难以使用 AFL-QEMU 式 IR instrumentation 或硬件 tracing；debugging infrastructure 方案又会带来频繁 context switch 和 breakpoint overhead。此外，fuzzing input 往往通过 peripherals 输入，而 KVM 中每次 peripheral interaction 都会触发 trap，结合 coverage collection 后吞吐量明显下降，不适合大规模 fuzzing（来源：正文，Section 3.4）。

## 4. Design

### 4.1 Overview

Khost 包含六个组件：Firmware Loader、Auxiliary Page Table、Extended CPU、software NVIC、MMIO Monitor 和 Coverage Collector（来源：Figure 2）。Firmware Loader 负责加载 firmware、初始化组件和配置 fuzzing；APT 提供虚拟 Stage 1 MMU；eCPU 处理 MCU-specific operations；software NVIC 模拟 MCU interrupt behavior；MMIO Monitor 管理外设访问；Coverage Collector 支持 fuzzing coverage。

为减少 trap overhead，除 Firmware Loader 外，Khost 将主要组件放入 KVM memory regions 中，映射到 firmware 未使用的 high-address space，使 firmware 能通过 system calls 直接访问 rehosting components，而不是频繁 trap 到 hypervisor（来源：正文，Section 4.1）。

### 4.2 Auxiliary Page Table

APT 的作用是为无 MMU 的 MCU firmware 构造 virtual MMU，使 firmware physical address 被抽象为 guest virtual address，并以 zero offset 映射到 intermediate physical address，从而保持 firmware 预期的 physical address layout（来源：Figure 3）。默认配置中，0x00000000-0x1FFFFFFF 和 0x20000000-0x3FFFFFFF 分别对应 ROM/Flash 与 on-chip SRAM，被标记为 Normal-cacheable；0x40000000-0x5FFFFFFF 和 0xE0000000-0xE00FFFFF 对应 peripherals MMIO 和 SCS，被标记为 Device-nGnRnE（来源：正文，Section 4.2）。

APT 还优化 MMIO handling：在 Stage 1 中将 MMIO 标记为 Device 且无 read/write permission，在 KVM Stage 2 中注册为 Normal memory。这样 firmware 访问 MMIO 时触发 data abort exception，而不是 trap 到 hypervisor，使 Khost 可在 firmware 的 data abort handler 路径中以较低开销拦截并模拟 peripheral behavior（来源：正文，Section 4.2）。

### 4.3 The Extended CPU

eCPU 处理 ARMv8-A/KVM 不支持的 MCU-specific operations，包括 special register access 和 MMIO post-indexed operations（来源：Figure 4）。对于 special registers，Khost 通过 Firmware Loader 静态识别访问 msr、mrs、cps 等指令的字节码，提取 instruction address 和 register index，并将原指令改写为 svc；运行时 eCPU 拦截 supervisor call，模拟硬件行为并更新 vCPU state（来源：正文，Section 4.3）。

对于 MMIO post-indexed operations，eCPU 先拦截 data abort exception，读取 DFSR 和 DFAR 判断异常原因与访问地址；如果是 MMIO access，则通知 MMIO Monitor 处理并更新 vCPU，否则回到 firmware 原始 data abort handling routine。eCPU 相比 QEMU CPU 结构更轻量，只维护 ARMv7-M 的少量 system registers，大部分 general registers 仍由 KVM vCPU 管理（来源：正文，Section 4.3）。

### 4.4 Interrupt Handling

Khost 实现 software-based NVIC 来模拟 MCU interrupt behavior。初始化时，它模拟对 control registers 的写入以配置 interrupt priorities 和 enable lines；运行时当 fuzzing input 或 simulated peripheral event 触发 interrupt，NVIC 检查该 interrupt 是否 pending 且 enabled，随后从 vector table 取 handler address、保存当前 context，并更新 program counter 进入 exception handler（来源：正文，Section 4.4）。

Khost 还避免触发无效 interrupt：如果 handler 包含 0xFEE7 opcode 且 instruction count 少于 5，认为它可能是 vendor default infinite loop handler，会抑制该 interrupt；当 firmware 执行 wfi 进入 idle state 时，Khost 不像 Fuzzware 那样简单替换为 nop，而是自动注入 interrupt 唤醒 processor，以更接近真实硬件行为（来源：正文，Section 4.4）。

### 4.5 Fuzzing with Khost

Khost 通过 fuzzing wrapper 自动配置 fuzzer、改写 firmware 以支持 coverage collection，并将 firmware 与 rehosting components 封装在一起。单个 test case 的 fuzzing workflow 包括执行 instruction、处理 general/special operations、更新 coverage、检查 APT permission、处理 MMIO、调用 MMIO model、触发 software NVIC 和与 fuzzing engine 交互（来源：Figure 5）。

Coverage collection 采用 lightweight rewriting：wrapper 提取 basic block metadata，寻找不会改变 PC 的 instruction，将 4-byte instruction 或两个连续 2-byte instructions 替换成跳转到 Coverage Calculator 的 unconditional branch。Coverage Calculator 保存 context、更新 coverage bitmap、重放被替换 instruction，再恢复控制流。论文说明，为保持语义，Khost 不处理 table branches、short blocks 或 PC-relative data instructions；这些情况在数据集中仅占 6.9%-12.1% basic blocks，因此对 coverage collection 影响较小（来源：正文，Section 4.5）。

Peripheral interaction 由 MMIO Monitor 负责。它可加载 Fuzzware 生成的 peripheral model configuration，并在遇到未建模 MMIO address 时动态调用 modeling module 生成和更新模型。由于 Khost 通过 eCPU 将 MMIO access 转发给 MMIO Monitor，避免 KVM trap，因此可显著降低 peripheral interaction overhead（来源：正文，Section 4.5）。

## 5. Implementation

Khost prototype 实现在 ARM Linux platform 上，约 15,000 行 C、C++、Python、Rust 和 assembly 代码（来源：正文，Section 5）。它集成 IDA-Pro 的 vector-based algorithm 识别 firmware base address 和 entry point，使用 Capstone 与 Keystone 提取信息并进行 lightweight rewriting，默认使用 AFL++ 作为 fuzzing engine。Peripheral modeling 方面，Khost 集成 Fuzzware 的建模技术，并实现 transformer，将 KVM VM context 转换为 Angr 所需 snapshot，以便生成和更新 MMIO models（来源：正文，Section 5）。

## 6. Evaluation

论文围绕三个问题评估 Khost：RQ1 比较 rehosting performance；RQ2 分析 APT 与将组件加载进 KVM address space 的贡献；RQ3 比较 firmware fuzzing 表现（来源：正文，Section 6）。

### 6.1 Experiment Settings

实验平台包括三类：KunPeng Server，双 32-core Cortex-A72、最高 2.4 GHz、256 GB DDR4，是主要评估平台；Dell Server，四颗 24-core Intel Xeon Platinum 8260、最高 3.9 GHz、128 GB DDR4，用于 QEMU 跨架构比较；Raspberry Pi 4B，quad-core Cortex-A72、最高 1.8 GHz、最高 8 GB LPDDR4，用于展示低功耗 ARM 设备上的部署能力。所有平台运行 64-bit Ubuntu 22.04 LTS（来源：正文，Section 6.1）。

数据集包括 CoreMark-PRO、Simbench 和 12 个 real-world firmware。CoreMark-PRO 用于复杂计算 workload；Simbench 用于 system-level microbenchmark；real-world firmware 来自 HALucinator、P2IM、SafireFuzz 和 GitHub，包含 atmel_6lowpan_rx、tcp_echo_client、tcp_echo_server、PLC、Drone、Heat-Press、Stm32_Sine、LibJPEG_decoding、BlueMicro_BLE、Avem、Zephyr-Modbus 和 nuttx-nsh，其中 BlueMicro_BLE、Zephyr-Modbus、nuttx-nsh 是 RTOS-like firmware（来源：Table 2、Table 7、Table 8）。

### 6.2 Rehosting Performance

在 CoreMark-PRO 上，Khost 相比 KunPeng Server 上的 QEMU 至少降低 90.0% time overhead，sha 达到 95.5% 降低；除 parser 外，Khost 性能接近 native execution。parser 的额外开销来自 MCU firmware 中 malloc_r/free_r 与 Linux malloc/free 实现差异，前者更简单且引入 global locking（来源：Table 3、正文，Section 6.2）。

与运行在更强 Dell x86 server 上的 QEMU 相比，Khost 仍进一步降低 16.6% 到 30.8% overhead；在 Raspberry Pi 4B 上，Khost 即使运行在较弱平台，也至少降低 85.0% overhead（来源：Table 3、正文，Section 6.2）。

在 Simbench 上，Khost 在 Memory、I/O、Control Flow、Code Generation 多数任务中优于同平台 QEMU，尤其 mem-cold、co-processor、inter-page-direct、intra-page-indirect、small-blocks 均超过 90% overhead reduction；但 Exception 类任务约有 10% overhead，这是因为 Khost 修改 exception handling logic 以拦截 KVM 不能处理的操作（来源：Table 4、正文，Section 6.2）。在 Raspberry Pi 上，Khost 对 small-blocks 可达到 98.1% overhead reduction（来源：Table 4）。

### 6.3 Ablation Study

APT 的贡献非常显著。关闭 APT 后，CoreMark-PRO 中 nnet 至少增加 48.0× overhead，8 个 case 中有 4 个超过 100× slowdown，parser 达到 137.7× overhead（来源：Table 3）。Simbench 中关闭 APT 后，inter-page-direct 和 small-blocks 分别增加超过 140× 和 179× overhead，说明 APT 对 system-level task 也至关重要（来源：Table 4）。

将 eCPU 和 MMIO Monitor 移出 KVM address space 后，device-access 出现 35.8× overhead，exception handling 超过 200× overhead；原因是跨出 KVM 会重新引入 costly exits 和 context switching。实验说明，APT 与将 rehosting components 放入 KVM address space 是 Khost 性能的两个核心优化（来源：Table 4、正文，Section 6.3）。

### 6.4 Fuzzing Experiments

Khost 与 HALucinator、Fuzzware、SafireFuzz 比较。HALucinator 是基于 Unicorn 的 HLE fuzzer；Fuzzware 是基于 Unicorn 的 automated peripheral modeling fuzzer；SafireFuzz 结合 binary rewriting 与 HLE。实验将 HALucinator 和 Fuzzware port 到 ARM platform，并统一使用 AFL++ v4.32；SafireFuzz 绑定 LibAFL v0.71，因此 Khost 也用 LibAFL 做对应公平比较。每个 fuzzing experiment 运行 5 次，每次 24 小时，并报告平均结果；初始 seeds 包含 512 bytes zeros、512 bytes ones、512-byte shifting-one bit 和 empty file（来源：正文，Section 6.4）。

#### 6.4.1 Throughput & Coverage

相比 HALucinator，Khost 在可重宿主的 8 个 firmware 上吞吐量显著更高，atmel_6lowpan_rx 最高达到 197.5× speedup；basic block coverage 提升 41% 到 602%，若排除 HAL basic blocks，则提升 24% 到 418%。Mann-Whitney U test 表明 speed 和 coverage 差异在所有 targets 上统计显著，p < 0.05（来源：Table 5、正文，Section 6.4.1）。

相比 Fuzzware，Khost 能成功 rehost/fuzz 所有 firmware，最高在 nuttx-nsh 上达到 68.6× throughput improvement；basic block coverage 提升 1% 到 335%。对 tcp_echo_client 和 tcp_echo_server，Khost throughput 低于 Fuzzware，但 coverage 最高提升 335%，原因是 Fuzzware 的 NVIC controller 不能绕过会导致 hang 的 invalid interrupts，而 Khost 能自动跳过这些 interrupts，因此探索更多 basic blocks（来源：Table 5、Figure 6、正文，Section 6.4.1）。

相比 SafireFuzz，Khost 在所有 firmware 上 coverage 更高，排除 HAL basic blocks 后提升 16% 到 349%。SafireFuzz 虽然 throughput 高，但大量函数被 nop/return_zero stubs 替换，跳过 error-handling 和 validation paths，牺牲了 rehosting fidelity（来源：Table 5、正文，Section 6.4.1）。

Fuzzing ablation 显示，将 rehosting components 移出 KVM 后 throughput 降至 4.0-33.4 exec/s，在 Avem 和 nuttx-nsh 中只有原来的约 1%，coverage 也降至 43%。Coverage instrumentation 本身的 overhead 约为 4.71%，Drone micro-benchmark 中 disabled/enabled 分别为 13.15s 和 13.77s（来源：Table 5、正文，Section 6.4.1）。

#### 6.4.2 Bug Detection

Khost 共发现 16 个 unique crashes，确认 10 个 real bugs，其中 5 个是 previously unknown bugs（来源：Table 6）。这些 bug 分布在 atmel_6lowpan_rx、tcp_echo_client、tcp_echo_server、PLC、Heat-Press、LibJPEG_decoding、Zephyr-Modbus 和 nuttx-nsh；其中 atmel_6lowpan_rx、tcp_echo_client、tcp_echo_server、LibJPEG_decoding、nuttx-nsh 各包含 1 个 new bug（来源：Table 6）。

论文复现了 prior works 已发现的 PLC 和 Heat-Press bug，包括 improper validation of array index (CWE-129) 与 out-of-bound write (CWE-787)，可能导致 DoS 或 data corruption。5 个新 bug 中，4 个来自 HAL functions：tcp_echo_client、tcp_echo_server、LibJPEG_decoding、atmel_6lowpan_rx。它们的共同模式是 device input 导致 handler/module 未正确初始化，后续代码未检查返回值或配置结果就使用指针，引发 uninitialized pointer 或 NULL pointer dereference，可能造成 DoS（来源：正文，Section 6.4.2）。

第 5 个新 bug 位于 nuttx-nsh，是 RTOS-based firmware 中 shell parser 未正确过滤异常输入，导致调用 background 后因无法处理 terminal 进入 infinite recursion，最终 stack overflow (CWE-674)，可能导致 DoS 或 remote code execution（来源：正文，Section 6.4.2）。

False positives 主要来自两类：一是 interrupt 在 initialization routine 完成前被触发，导致 handler 访问未初始化资源；二是 Fuzzware peripheral modeling 的 device interaction 不准确。这说明 asynchronous event handling 与 peripheral modeling 精度仍是 firmware rehosting/fuzzing 的关键挑战（来源：正文，Section 6.4.2）。

## 7. Discussion

论文讨论了 co-processor operations、manual effort、hardware platforms 和 sanitizers。对于 co-processor，KVM 可直接将 hardware floating-point 转发给 ARMv8-A floating-point unit，但 ARMv8-A 对某些 MCU-specific co-processor instructions 没有原生支持；实验中未观察到这些指令，若需要可在 eCPU 中添加模拟逻辑（来源：正文，Section 7）。

Khost 可自动 rehost stripped firmware，但少数 corner cases 仍可能需要用户提供 base address、entry point 或 missing basic blocks 信息。硬件平台方面，当前 prototype 面向支持 32-bit compatibility 和 EL2 virtualization 的 ARMv8-A 平台，如 Raspberry Pi 4B、Honeycomb LX2 workstation、Huawei Kunpeng servers；作者认为方法也可扩展到满足类似条件的其他 ISA，例如 MIPS（来源：正文，Section 7）。

论文还指出，Khost 关注提高 rehosting efficiency 和 execution scope preservation，而不是 memory corruption sanitizer；fine-grained memory detector 与 Khost 目标正交，可作为未来工作增强 bug detection（来源：正文，Section 7）。

## 8. Related Work

相关工作分为几类。Hardware-in-the-loop 方法如 Avatar、GDBFuzz 等能较真实地运行 firmware，但受限于硬件耦合和扩展性。HALucinator、Para-rehosting、LEMIX 等 HLE/替换 HAL 方法可绕过硬件依赖，但需要人工或源码，并可能在 proprietary/vendor-specific HAL 上失败。P2IM、Fuzzware、DICE、Conware 等尝试自动 peripheral modeling，AIM、AidFuzzer、IEmu 等关注 interrupt modeling（来源：正文，Section 8）。

SafireFuzz 和 SURGEON 通过将 ARMv7-M firmware 转换为 ARM Linux application 来提高性能，但论文认为它们存在语义差异：SafireFuzz 忽略 ARMv7-M/ARMv8-A 差异，例如不支持 svc；SURGEON 对一些 MCU-specific operations 的建模可能破坏 global state 或引入额外 overhead，且对 primask、basepri、cpsie 等操作可能改写为 nop，从而改变 firmware semantics（来源：正文，Section 8）。

## 9. Conclusion

Khost 是一个面向 MCU firmware 的 near-native rehosting framework，通过扩展 KVM，引入 lightweight eCPU、APT 和 software-based interrupt controller，在 ARMv8-A 高性能平台上运行 ARM MCU firmware。它还提供 MMIO Monitor 和 firmware wrapper，以支持快速 peripheral interaction、coverage collection 和灵活 fuzzing engine integration（来源：正文，Section 9）。

实验表明，Khost 在 CoreMark-PRO 上相比 QEMU 将复杂计算任务 overhead 降低 90.0%-95.5%，在 Simbench 上最高降低 98.5% system-level operation overhead；在 12 个 real-world firmware fuzzing 中，相比现有 fuzzing tools 最高提升 197.5× throughput 和 6× basic block coverage，并发现 5 个 previously unknown bugs（来源：正文，Section 9；Table 3、Table 4、Table 5、Table 6）。

## Ethical Considerations

作者说明 Khost 具有 dual-use 风险，但目标是提升 MCU firmware security testing。实验数据来自公开数据集和 firmware；Section 6.4.2 中提到的 bugs 均来自 non-safety-critical firmware。新发现 bugs 已在一周内通过 email 报告给 ST 和 Nuttx 的 PSIRT/maintainers；截至论文写作时，4 位 maintainers 已响应，2 个 bug 被确认并在 latest release 中修复（来源：正文，Ethical Considerations）。

## Open Science

作者声明遵循 Open Science 原则，公开 artifacts，包括 datasets、scripts、Khost source code，以及支持 ARM platform 的 existing tools patches。公开地址为 Zenodo record 18195819（来源：正文，Open Science）。

## Appendix A. Basic Information of Dataset Used in Evaluating Rehosting Performance

Appendix A 给出 CoreMark-PRO 与 Simbench 的详细 benchmark 信息。CoreMark-PRO 包含 cjpeg、core、liner、nnet、parser、radix、sha、zip 等 workload，覆盖 JPEG compression、computational kernels、linear algebra、neural network、XML parsing、radix sort、SHA-256 和 ZIP compression/decompression（来源：Table 7）。Simbench 包含 Memory、I/O、Exception、Control Flow、Codegen 类型任务；作者排除了 4 个与 MCU 不兼容的 cases，其中 3 个需要 MMU，1 个使用 MCU firmware 不支持的 swi instruction（来源：Table 8）。

## Appendix B. Fuzzing Experiments on Dell Server

Appendix B 在更强的 Dell x86 server 上运行 HALucinator 和 Fuzzware，以验证 Khost 并非只因 baseline 平台较弱而占优。结果显示，相比 HALucinator，Khost throughput 提升 6.4×-115.0×，coverage 最高提升 7.0×；相比 Fuzzware，Khost throughput 最高提升 49.4×，basic block coverage 最高提升 3.4×（来源：Table 9）。