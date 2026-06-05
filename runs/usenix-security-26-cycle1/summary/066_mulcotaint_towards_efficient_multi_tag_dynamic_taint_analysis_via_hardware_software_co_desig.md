## 总体概括

这篇文章的大致领域是安全分析中的 Dynamic Taint Analysis，重点是 Multi-tag Dynamic Taint Analysis (M-DTA)。它要解决的问题是：软件 M-DTA 性能开销过高，而已有硬件 DTA 方案多为 Single-tag，难以支持按输入字节追踪的细粒度漏洞分析。

研究动机是 M-DTA 能区分不同输入字节对寄存器、内存和漏洞触发点的影响，适合 vulnerability analysis、vulnerability fix 和 exploit 辅助分析；但传统 byte-by-byte taint calculation、海量 tag 管理和硬件接口可配置性限制了实用性。

作者提出 `MULCOTAINT`，通过 hardware/software co-design 将 taint analysis 从正常执行中解耦到 RISC-V coprocessor，并把 taint tag 建模为 vector，使线性逻辑推导变成硬件可并行处理的 vectorized calculation；同时使用 taint page table 管理内存 tag，并提供 source/sink、start/end、memory filter 等接口。

实验使用 32 个 program binaries、5 类程序，包括 SPEC CPU、PHP、Nginx、Juliet Test Suite、CTF challenges 和真实 CVE 程序。`MULCOTAINT` 平均只带来 5.8x overhead，范围为 1.07-15.81x；TaintRabbit 为 8.08-1037.03x，PANDA 为 401.26-14018.11x；相对开销平均分别约为 TaintRabbit 的 0.7% 和 PANDA 的 0.09%（来源：Figure 8，Figure 9）。它还能检测实验集中所有漏洞，并给出输入字节到 sink 的 multi-tag 追踪结果（来源：Figure 10）。

## 1. INTRODUCTION

论文首先说明 DTA 通过给 sensitive data 设置 taint tags 并在执行中传播 tag，用于理解数据流和程序逻辑。Single-tag DTA 只能判断某个位置是否被污染，而 M-DTA 可以区分不同输入字节对内存、寄存器或返回地址等位置的影响，因此在漏洞修复、exploit 构造、精确定位关键输入字节时更有用（来源：Figure 1，正文 Section 1）。

作者指出现有 M-DTA 主要是软件实现，静态插桩、动态二进制插桩和虚拟化执行都会带来较大性能开销；硬件 DTA 虽有潜力，但现有方案如 HardTaint、RAFT、FineDIFT 多偏向 single-tag 或小 tag，难以扩展到大规模 multi-tag。本文贡献包括：提出 `MULCOTAINT`；在 RocketChip + PHMon 上实现原型；构建 32 个程序的数据集并与 TaintRabbit、PANDA、HardTaint、RAFT、FineDIFT 比较（来源：正文 Section 1）。

## 2. BACKGROUND

### 2.1 Dynamic Taint Analysis

DTA 包含 taint source 标记、taint propagation、register/memory taint 状态维护，以及在 taint sink 处检查结果。S-DTA 只能标记“是否 tainted”，M-DTA 则能区分 taint 来自哪个输入字节，对 vulnerability discovery、fuzzing input-to-state correspondence 等细粒度任务更有价值（来源：Figure 2，正文 Section 2.1）。

### 2.2 Existing Solutions

软件方案包括 source-level instrumentation、binary rewriting、virtualized analysis framework 等，但不可避免引入插桩和执行框架开销。硬件方案包括 FlowMatrix、HardTaint、FineDIFT、RAFT 等，但多为 single-tag 或 small-sized-tag，受限于 tag space、计算单元和硬件可扩展性；例如 RAFT 难以处理复杂 heap 使用，固定检测策略也限制了不同分析需求（来源：正文 Section 2.2）。

### 2.3 Our Solution

`MULCOTAINT` 的核心思路是用 coprocessor 架构把 taint calculation 与 normal execution 解耦：CPU 将相关指令和数据转发给 coprocessor，coprocessor 执行 taint calculation。作者将 taint tags 设为 vectors，用硬件一次性并行计算 tag，而不是逐字节检查；再通过 taint page table 存储和访问大宽度 tag，并用 DLL 与 OS 支持 CPU-coprocessor 通信和可配置分析接口（来源：Figure 3）。

## 3. DESIGN of Taint Calculation

### 3.1 Taint Tag as Vector

传统 M-DTA 通常为寄存器或内存保存 tag list，计算时逐字节处理。`MULCOTAINT` 把 tag 设计为 bit vector：原型中粒度设为 128，即每个 byte 可区分 128 个 taint sources；由于支持 64-bit 程序、最大处理 8 bytes，因此 register 和 memory 的一个 taint tag 为 1024-bit vector，即 128 * 8（来源：Figure 2，正文 Section 3.1）。

### 3.2 Taint Rules Based on Microcodes

作者用 microcodes 表达每条指令的 taint rules。每条指令分析时需要获取 memory/register operands、读取对应 taint data，然后执行计算。系统在 PHMon 提供的 general microcode 外设计了 11 个 custom microcodes，分为 tag fetch/save、tag calculation、data fetch/save、memory filter 四类（来源：正文 Section 3.2，Table 5）。

论文用 ADD 和 LOAD 举例：ADD 只需读取两个 source registers 的 taint registers，经 `FN_ALU_TAINT_REG` 得到 destination register 的 tag；LOAD 需要先通过 taint page table 计算 memory address 对应的 taint address，再读取 tag 并写入目标 register 的 taint register（来源：Figure 4）。

## 4. DESIGN of Tag Management

### 4.1 Tag Storage

对 register，coprocessor 为 32 个 64-bit general-purpose registers 构建对应的 1024-bit taint registers。对 memory，硬件资源不足以直接保存全部 tag，因此作者使用 DDR memory 和 taint page table。RISC-V64 SV39 虚拟地址为 39-bit，系统保留最低 3 bits 用于 8-byte 内部索引，剩余 36 bits 构成 three-level index（来源：Figure 5，正文 Section 4.1）。

### 4.2 Tag Access

由于 tag vector 是 1024-bit，而总线是 64-bit，`MULCOTAINT` 在 coprocessor 中设计新的 memory access logic：读取一个 1024-bit tag 时发起 16 次连续 64-bit read，写回时将 1024-bit tag 拆成 16 个部分写入。系统同时保留 64-bit regular data access 和 1024-bit taint tag access，并通过 `MEM_WoR_1024`、`MEM_WoR_64` 及 `FN_WRITE_TAG`、`FN_READ_TAG` 等 microcodes 调用（来源：正文 Section 4.2）。

## 5. IMPLEMENTATION of MULCOTAINT

### 5.1 Taint Engine Implementation

#### 5.1.1 Taint Analysis Datapath based on Hardware Units

硬件架构包括 Trace Unit、Monitoring Unit、Control Unit 和 ALU Unit。Trace Unit 在 CPU pipeline 的 Write Back 阶段截获已确定执行的指令和相关信息；Monitoring Unit 将信息缓存进 Queue，并按预设范围过滤；Control Unit 从 Queue 取指令、识别指令类型、查找 microcode sequence；ALU Unit 用专用电路执行 vectorized taint calculation（来源：Figure 6）。

#### 5.1.2 Software/Hardware Collaboration based on Operating System

OS 层负责处理 CPU 与 coprocessor 的协作。原型中 Queue 大小设为 9000；Queue 满时 coprocessor 通过 RoCC interrupt 暂停 CPU，等待处理完成后继续。系统还实现 `SYSCALL_WAIT` 等待 coprocessor 完成分析，`SYSCALL_PT` 传递 taint page table 首地址，并在进程切换时用 RoCC instruction 暂停或恢复目标程序的 instruction monitoring，避免其他进程污染 taint propagation（来源：Figure 7，正文 Section 5.1.2）。

### 5.2 Interface Implementation

#### 5.2.1 Start/End Analysis

系统提供 `Monitor_Start` 和 `Monitor_End` 两条基于 RoCC 的控制指令，用于按需启动和停止 taint analysis。默认从目标程序 `main` 开始，但用户也可以在有源码或无源码场景中插入控制点，只分析感兴趣的代码片段（来源：正文 Section 5.2.1）。

#### 5.2.2 Set Source/Sink Point

系统允许用户直接标记 memory location 或 register 为 taint source。默认情况下，I/O APIs 被视为 source points，内核监控目标程序 I/O 并为输入生成 taint labels。sink points 主要关注 crash 相关位置，作者扩展 OS exception handling 捕获分析中的 crash events（来源：正文 Section 5.2.2）。

#### 5.2.3 Configure Memory Filter

作者观察到 code segment 和 dynamic library segment 通常是 read-only executable，正常 taint propagation 不应频繁影响这些区域。因此系统通过 Filter Unit 跳过访问 taint-independent memory 的指令，减少 taint computation 工作量；原型包含 5 个 filter units（来源：Figure 6，正文 Section 5.2.3）。

### 5.3 Implementation Details

`MULCOTAINT` 原型运行在 Zynq UltraScale+ board，成本约 $2067，基于 RISC-V SoC RocketChip，并在 PHMon coprocessor framework 上实现 taint computation engine。作者重写或扩展了 Trace Unit、Control Unit、ALU、Microcode、Memory Access，加入 Taint Reg、Filter Unit 及其访问/计算函数；软件侧修改 PHMon OS 代码并实现 taint page table 和 DLL-based dynamic binary instrumentation（来源：正文 Section 5.3）。

## 6. Usage of MULCOTAINT

### 6.1 Target Program Instrumentation

对有源码程序，可以直接插入 start/end 和 source/sink 相关指令。对 binary-only 程序，作者利用 `LD_PRELOAD` 和 GCC `__attribute__((constructor))`，在目标程序加载后通过动态库修改内存中的 binary：保存关键指令、替换为 jump 到动态库函数，执行 monitor enable/disable 后再恢复原指令并跳回目标逻辑（来源：正文 Section 6.1）。

### 6.2 Taint Engine Initialization

分析前需要初始化 taint engine，包括 register 初值、taint page table 空间分配、memory filter 配置和 taint propagation rules。初始化作为 preprocess，只需运行一次即可服务多个分析任务。系统提供默认规则，用户也可修改 microcode sequences；新增指令或传播规则主要通过配置 Monitoring Unit 和 microcode 完成，必要时扩展 ALU（来源：正文 Section 6.2）。

## 7. EVALUATION

### 7.1 Dataset Setup

实验数据集包含 32 个 program binaries、5 类程序：SPEC CPU 2006 CINT 和 SPEC CPU 2017 补充实验用于 CPU-intensive overhead；PHP 和 Nginx 用于复杂真实应用性能评估；Juliet Test Suite 选取 10 个不同 CWE 类型 binaries；CTF challenges 选取 5 个安全挑战；真实 CVE 程序选取 10 个带已知漏洞的 binaries。Juliet 使用内置触发输入，CTF 和 CVE 使用官方或 online repositories 的 PoC，SPEC 使用标准输入，PHP 使用 PHPBench，Nginx 使用 curl HTTP GET 并重复 5 次取平均（来源：Figure 8，正文 Section 7.1）。

### 7.2 RQ1: Performance Overhead

#### 7.2.1 Experiment Setup

软件 baseline 包括支持 multi-tag 的 TaintRabbit 和 PANDA；硬件 baseline 包括 HardTaint、RAFT 和 FineDIFT。TaintRabbit 以 multi-tag mode 和 `RAW_BITVEC_FP` 配置运行，但每 byte 支持 32-bit labels；`MULCOTAINT` 每个 tag 为 1024-bit，可区分 128 个 sources。由于软件工具运行在高频 PC，而 `MULCOTAINT` 原型在 50MHz FPGA 上运行，作者主要比较各自平台上的 relative slowdown（来源：Table 1，正文 Section 7.2.1）。

#### 7.2.2 Results to Software Solutions

`MULCOTAINT` 的 relative overhead 平均约为 TaintRabbit 的 0.7% 和 PANDA 的 0.09%。具体而言，它在测试目标上用时 18,162 us 到 2,065,954,000 us，带来 1.07-15.81x overhead；TaintRabbit 用时 11,265 us 到 1,514,380,000 us，平均 377.6x overhead，范围 8.08-1037.03x；PANDA 用时 84,000,000 us 到 34,790,000,000 us，平均 3283.39x overhead，范围 401.26-14018.11x（来源：Figure 8，Figure 9）。

按测试集看，相比 TaintRabbit，`MULCOTAINT` 在 SPEC CPU 上改善最小，为 15.79x，在 Juliet 上改善最大，为 301.04x；相比 PANDA，在 SPEC CPU 上改善最小，为 364.72x，在 CVE 上改善最大，为 1871.86x（来源：Figure 8）。作者也指出 I/O-intensive 程序因频繁读写宽 tag，收益会下降；compute-intensive 程序则更能发挥硬件 vectorized tag computation 的优势（来源：正文 Section 7.2.2）。

#### 7.2.3 Results to Hardware Solutions

由于 HardTaint、RAFT、FineDIFT 多为 single-tag，若要达到 `MULCOTAINT` 一次运行的 128-source multi-tag 效果，需要最多运行 128 次。按作者估算，HardTaint 的平均 relative performance overhead 是 `MULCOTAINT` 的 19.57 倍；FineDIFT 等效 128-bit taint propagation overhead 为 134.44x，约为 `MULCOTAINT` 的 23.17 倍；RAFT 的估计 overhead 为 `MULCOTAINT` 的 12.55 倍（来源：Table 2，Figure 9，正文 Section 7.2.3）。

### 7.3 RQ2: Vulnerability Analysis

#### 7.3.1 Experiment Setup

漏洞分析使用 Juliet、CTF challenges 和真实 CVE 子集。作者根据官方漏洞报告和人工验证构造 ground truth，将目标程序输入或内存地址设置为 taint source，将 crash 相关位置、return address register、stack/heap overflow 覆盖的 jump targets 等设为 taint sinks，并通过 taint page table 和 taint registers 回溯 source tags。为验证正确性，作者修改分析结果指向的具体输入字节，并观察 sink 的相应变化（来源：正文 Section 7.3.1）。

#### 7.3.2 Results

`MULCOTAINT` 检测出 Figure 10 中所有漏洞，并明确每个 case 的 source point、sink point、sink 是 vulnerable point 还是 crash point，以及 multi-tag analysis 结果。实验中的 source point 类型包括 variable、buffer、stack/heap address；sink point 类型包括 pointer、function pointer、stack/heap variable 和 register。每个 double-word data 使用 1024-bit tag，即每 byte 128-bit tag；结果以两个 64-bit 值表示高低 tag，并在连续字节时用 size 展示，同时转换为 input offsets（来源：Figure 10，正文 Section 7.3.2）。

相比 RAFT 和 FineDIFT，`MULCOTAINT` 能处理更复杂的 heap 场景并给出细粒度 multi-tag 信息。RAFT 因缺少 allocation size 信息，对 heap overflow 等 heap 相关攻击能力有限；FineDIFT 的 metadata 存在专用硬件结构中，面对大量 heap temporary buffers 和 large programs 时受 FPGA 资源限制（来源：Figure 10，正文 Section 7.3.2）。

#### 7.3.3 Case Studies

在 `CTF-stack_overflow_xor` 中，作者将读取外部输入的 heap buffer 标为 source，将 RA register 标为 sink；分析结果为 `0x0, 0x2000000 (size:8)`，表示影响返回地址的输入 offset 为 26 到 33（来源：Figure 10，正文 Section 7.3.3）。

在 Juliet `CWE-188` 中，漏洞依赖结构体中 `charFirst` 与 `intSecond` 之间的内存布局和 padding；作者标记 `ADDR_charFirst + sizeof(int)` 起始的 4 个连续字节为 source，最终在 int 变量处得到 size 4 的 label，确认该 weakness（来源：正文 Section 7.3.3）。

在 `CVE-2021-34055` 中，UAF 场景的结果不是连续内存字节：程序在 null pointer 上调用 `PUT16U` 覆盖两个字节，sink pointer 的 label 被两个 128-bit tag 覆盖，说明 multi-tag 结果能指出非连续来源并定位具体地址（来源：Figure 10，正文 Section 7.3.3）。

### 7.4 RQ3: Resource Cost

#### 7.4.1 Hardware Cost

实验中 `MULCOTAINT` 配置为 50MHz，无 timing violations；Queue 为 9000 entries，部署 15 个 monitoring units，每条 rule 分配 30 个 microcodes。硬件资源方面，`MULCOTAINT` 使用 240,806 LUTs、105,361 FFs、4.395W；RAFT 为 78,355 LUTs、56,879 FFs、3.54W；FineDIFT 为 46,529 LUTs、10,846 FFs。`MULCOTAINT` 的 LUT 占用约为 RAFT 的 3.0 倍、FineDIFT 的 5.17 倍，FF 占用约为 RAFT 的 1.8 倍、FineDIFT 的 9.7 倍（来源：Table 3，正文 Section 7.4.1）。

#### 7.4.2 Memory Cost

内存开销包括 taint page tables 和 tags storage。Table 7 显示实验中 taint space 平均 memory usage 为 57.58 MB，2-level page table 的 unused average density 为 44.07%，3-level page table 为 5.2%，说明多级 taint page table 减少了未使用空间密度（来源：Table 7，正文 Section 7.4.2）。

## 8. Limitation and Future Work

### 8.1 Hardware Requirement

大程序尤其是包含大量递归调用的程序需要更多 taint space，因此可分析规模受物理内存限制；若 taint page table 不能完整放入内存，只能依靠 OS SWAP，但频繁换入换出会显著降低 taint analysis 效率。作者还指出设计不依赖特定架构，但原型因需要添加硬件处理单元而基于 RISC-V；对 Out-of-Order CPU，可在 instruction commit 或重排阶段之后获取已提交指令信息（来源：正文 Section 8.1）。

### 8.2 Taint Rule Design

当前原型实现 RV64I 指令 taint rules，并支持 Table 4 中 42 条 RV64I instructions（来源：Table 4）。系统暂不支持 floating-point instructions；未来可通过配置 Monitoring Unit、复用相似 dataflow 的 microcode rules，或扩展 ALU 来支持新指令。当前也不支持 control-flow-dependent implicit taint propagation，作者计划结合类似 DepTaint 的 static analysis 来处理 control-flow dependencies（来源：正文 Section 8.2）。

### 8.3 Multi-thread Program Support

原型基于 single-core RISC-V SoC，当前不支持 multi-threaded programs 的并行分析。可行 workaround 是禁用 OS multi-core support，让多线程程序顺序切换执行并逐指令计算 taint data。真正支持多线程需要多个 coprocessors、CPU-coprocessor 通信，以及 coprocessors 之间的协调与数据传输（来源：正文 Section 8.3）。

## 9. RELATED WORK

### 9.1 Software Schemes

作者将 `MULCOTAINT` 定位为 online、multi-tag、explicit taint analysis。它在 fine-grained vulnerability analysis 中比 single-tag 更有分析能力，但在只需判断 taint 是否存在的 coarse-grained violation detection 中，性能和硬件成本不一定优于 RAFT、FineDIFT、AirTaint 等 single-tag 方案。软件 M-DTA 如 Dytan、TaintRabbit、PANDA 等具备通用性，但性能损失显著；SelectiveTaint、AirTaint 等尝试减少冗余计算，但仍受软件执行框架和 tag granularity 限制（来源：正文 Section 9.1）。

### 9.2 Hardware Schemes

硬件方案分为利用现有硬件特性和专用硬件两类。HardTaint 基于 Intel PT 做 offline single-tag taint analysis，但静态分析和 taint calculation 仍耗时；FlowMatrix 使用 GPU 做 matrix-based offline information-flow analysis；ARM CoreSight/PTM 类方案侧重 trace。专用硬件方案如 RAFT、FineDIFT 使用 coprocessor，但只能做 coarse-grained 或 single-tag data-flow tracking；Raksha、FlexiTaint 修改 CPU pipeline 或存储结构，硬件侵入性和成本更高（来源：正文 Section 9.2）。

## 10. CONCLUSION

论文总结称，`MULCOTAINT` 通过 vectorized taint calculation、coprocessor 解耦、taint page table 管理和可配置接口，实现了高效 multi-tag DTA。基于 32 个 program binaries、5 类数据集的实验表明，它相比 TaintRabbit、PANDA 以及 HardTaint、RAFT、FineDIFT 等方案具有更低性能开销和更强漏洞分析能力，同时硬件与内存成本在支持 M-DTA 的前提下可接受（来源：正文 Section 10）。

## Appendix A

### A.1 Supported Commands

原型系统分析 RV64I base integer ISA 的全部 42 条指令；测试程序和文件系统均使用支持 RV64I 的 compiler 构建（来源：Table 4）。

### A.2 Memory usage of taint space

Appendix 详细列出不同程序的 taint space memory usage。Juliet、CTF、CVE 因分配超过必要空间，均为 27 MB；SPEC、PHP、Nginx 按需更精确分配，整体平均为 57.58 MB，2-level unused density 平均 44.07%，3-level unused density 平均 5.2%（来源：Table 7）。

### A.3 Microcodes

Table 5 列出用于表达 taint calculation rules 的 microcodes，包括 custom microcodes 与 PHMon general microcodes。custom 部分覆盖 tag calculation、tag fetch/save、data fetch/save 和 memory filter，general 部分包括 add/sub/shift/compare/logic 等 data calculation operations（来源：Table 5）。

### A.4 Performance

SPEC CPU 2017 补充实验中，TaintRabbit 因仅支持 32-bit 而未参与，PANDA 有 5 个测试程序因内存问题 crash。`MULCOTAINT` 在 SPEC 2017 上平均 overhead 为 10.52x，范围 5.12-15.67x；PANDA 平均 overhead 为 1423.95x，范围 300.29-3584.85x。频率转换后，PANDA 相对 `MULCOTAINT` 的 estimated absolute-time overhead comparison 平均为 1499.11x，范围 236.03-4649.51x（来源：Table 6，Appendix A.4）。