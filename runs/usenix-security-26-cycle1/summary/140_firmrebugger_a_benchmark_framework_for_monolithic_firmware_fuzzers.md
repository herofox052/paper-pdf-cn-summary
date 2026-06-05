## 总体概括

这篇文章的大致领域是 **monolithic firmware fuzzing benchmark**。它要解决的问题是：现有 firmware fuzzer 评估主要依赖 `code coverage` 和 `unique crashes`，但这两个指标在 monolithic firmware 中容易被 bug exploitation、interrupt-driven execution、crash deduplication heuristic 误导。研究动机是建立一个可复现、自动化、bug-based、且不会影响 fuzzing 过程的公平评估框架。

作者提出 **FIRMREBUGGER**，用称为 **Ravens** 的 bug oracles 描述 bug 条件，并在 fuzzing 结束后 replay fuzzing seeds，通过 emulator introspection 判断每个 bug 的状态：`Not Reached`、`Reached`、`Triggered`、`Detected`。该设计不修改 target binary，也不把 oracle 注入 fuzzer，从而缓解 **leaky oracle problem**（来源：Figure 5，Section 4）。

作者还构建 **FIRMBENCH**，包含 61 个 benchmark binary targets 和 313 个 software bug oracles，分为 `FIRMBENCH`、`FIRMBENCH DMA`、`FIRMBENCH X` 三个集合；论文用 9 个 state-of-the-art firmware fuzzers 做了 10 次 24 小时重复实验，总计算量约 10 CPU-years（来源：Abstract，Section 1.2，Section 6）。实验显示，在三个集合共 295 个评估 bug 中，fuzzer 总共触发 181 个：`FIRMBENCH` 中 127/174，`FIRMBENCH X` 中 50/117，`FIRMBENCH DMA` 中 4/4；`FIRMBENCH X` 的触发率显著低于 baseline，说明真实 roadblocks 仍是主要研究缺口（来源：Figure 9，Figure 10，Section 7.1）。

## 1. Introduction

论文指出 embedded systems 广泛存在于医疗、汽车、工业控制、无人机等场景，firmware vulnerability 会带来严重安全风险。monolithic firmware 不依赖 OS，直接通过 `MMIO`、`DMA` 和 `interrupts` 管理硬件，因此 re-hosted firmware fuzzing 虽然能提升吞吐和可观测性，但评估方法仍不可靠。

### 1.1 Unique Problems Challenging Assessment

作者总结两个核心评估问题。第一，`code coverage` 在 firmware 中可能被 bug exploitation 虚高：一个输入利用 bug 修改 control flow 后，可能进入真实不可达代码。第二，`unique crashes` 依赖 stack hash、coverage profile、program counter/link register 等 heuristic，但 firmware 的 interrupt timing 和复杂状态会导致同一 bug 被拆成多个 crash，或多个 bug 被错误合并。

作者认为，firmware 领域缺少类似 Magma、FuzzBench、FixReverter 的可靠 bug-based benchmark；现有方法要么需要 source code，要么把 oracle 嵌入 fuzzing logic，存在 leaky oracle 问题。

### 1.2 Our Work

论文提出五个 benchmark design goals：不影响 fuzzing 过程、提供明确 bug 指示、使用真实 target、包含真实相关 bug、防止 fuzzer 对 benchmark overfit。FIRMREBUGGER 的方案是 fuzzing 后 replay seeds，并用 Ravens 判断 bug 状态。贡献包括首个 monolithic firmware fuzzing benchmark framework、基于 emulator introspection 的 bug oracle、开源 FuzzBench-for-Firmware 风格服务、以及 61 个 binary targets 和 313 个 bug oracles（来源：Section 1.2）。

## 2. Background on Firmware Fuzzing

本节介绍 monolithic firmware 的执行环境。MCU 使用 ARM、RISC-V 等 ISA，并通过 `GPIO`、`ADC`、`UART`、`SPI` 等 peripheral 与外部设备交互。核心硬件交互包括 `MMIO`、`DMA` 和 `interrupts`：MMIO 通过内存地址访问 peripheral registers，DMA 在 CPU 之外搬运数据，interrupts 让 CPU 跳转到 handler 处理硬件事件（来源：Figure 1）。

作者还区分 hardware-based fuzzing 和 emulation-based fuzzing。前者执行真实性高但吞吐低、扩展难；后者适合 cross-architecture fuzzing 和 instrumentation，但必须正确建模 MMIO、DMA、interrupts，否则会影响 bug discovery 与结果可信度。

## 3. Performance Evaluation Challenges

本节论证为什么 firmware fuzzer 的常用指标不可靠，并为 bug-based benchmark 铺垫。

### 3.1 Coverage

`Code coverage` 通常被当作 bug finding ability 的 proxy，但 firmware 缺少 ASAN、CFI、ASLR、强内存隔离等保护，bug 可导致 uncontrolled memory corruption，进而让 fuzzer 到达本不应到达的代码。作者用 Fuzzware fuzzing Thermostat 的实验说明：原始 binary 的 coverage 中超过 35% 来自 exploitable bug 造成的虚高；修补该 bug 后 coverage 明显下降（来源：Figure 2）。论文还指出 MultiFuzz 的 23 个 binary 中 6 个受 bug exploit 影响，Hoedur 的 37 个 binary 中 12 个需要 patch 来避免 coverage 被污染（来源：Section 3.1）。

### 3.2 Unique Crashes

`Unique crash count` 看似更直接，但 deduplication heuristic 在 firmware 中同样脆弱。Figure 3 展示同一 root cause bug 因 interrupt 触发时机不同导致 call stack 不同，从而被 stack hash 错误计为不同 crashes。Figure 4 展示 Gateway binary 中两个不同 buffer overflow 可破坏同一 function pointer `uart_handler[1]`，从而在相同 crash location 崩溃，导致基于 PC/LR 的 heuristic 把两个 bug 合并（来源：Figure 3，Figure 4）。

### 3.3 Manual Crash Analysis

由于自动 deduplication 不可靠，很多 firmware fuzzer 论文需要人工 triage crashes。作者用 Heat Press 的 buffer overflow 说明，一个 bug 可破坏多个 global variables，从而产生大量 crash reports（来源：Listing 1）。在 RF Door Lock binary 中，Fuzzware 曾报告两个 bug，但作者独立分析约 1600 个 crashes 后发现额外 bug `FRB01`；其他多个 fuzzer 也未发现该 bug，说明人工 triage 容易漏报（来源：Section 3.3）。

## 4. FIRMREBUGGER

FIRMREBUGGER 的核心是把 fuzzing campaign 与 benchmark triage 分离。fuzzer 先正常运行并保存 inputs/crashing seeds；之后 FIRMREBUGGER replay 这些 seeds，在 emulator 中读取 CPU state 和 memory state，用 Ravens 判断 bug 是否 `Reached`、`Triggered` 或 `Detected`（来源：Figure 5）。

### 4.1 Ravens (Bug Descriptors)

`Raven` 是用 C-syntax 编写的 bug descriptor，包括两个部分：`Reflection` 指定需要 hook 的 program counter addresses；`Introspection` 在这些点读取 registers 或 memory，并用 logical expression 判断 bug 条件。Raven 可调用 `report_reached` 或 `report_detected_triggered` 输出 bug ID 和状态（来源：Listing 2）。

#### 4.1.1 Raven Construction and Validation

构建 Raven 的流程包括：识别未归类 crash、做 root cause analysis、把触发条件编码为 Raven、用 crashing seeds 验证。作者经验中，root cause analysis 通常需要 30 分钟到 4 小时；在完成 root cause analysis 后，Raven 构建通常约 30 分钟（来源：Section 4.1.1）。论文以 Zephyr SocketCAN 的 type confusion bug 为例，Raven 在地址 `0x08005e28` 检查 `dev->driver_api` 是否指向合法 CAN driver API table `0x0800f7e4`（来源：Listing 3）。

### 4.2 Bug Interpreter

`Bug Interpreter` 负责动态加载 Ravens，在 replay 时配置 emulator hooks，并在 PC 到达 reflection points 时执行 introspection logic。它记录每个 input 对应的 bug state 和 Bug ID，并把结果交给 Analysis Bench。实现上，作者用 TinyCC，并提供连接 QEMU、Unicorn 和 Icicle 的 API，使 Ravens 可跨 emulator/fuzzer 复用（来源：Section 4.2）。

### 4.3 Analysis Bench

`Analysis Bench` 汇总 Bug Interpreter 生成的 Bug Data 与 fuzzing logs，计算 `time-to-reach`、`time-to-trigger`、unique triggered bugs 等 bug-based metrics。由于触发 bug 后程序状态可能已被破坏，系统每个 input 只报告第一个 triggered bug，并标记可能触发多个 bug 的 crash 供进一步分析（来源：Section 4.3）。

## 5. FirmBench: Benchmark Targets

本节说明 benchmark target 的构建逻辑：作者先分析现有 firmware fuzzing roadblocks，再据此设计不同难度的数据集。

### 5.1 Common Roadblocks

作者从 9 个 SoTA firmware fuzzers 的论文和代码仓库中总结 roadblocks，包括 `Magic Values`、`Complex Peripherals`、`DMA`、`Execution Delays and Input Bloating`（来源：Section 5.1）。

`Magic Values` 是字符串、数字或字节序列检查，会阻挡 fuzzer 到达深层逻辑；firmware input 常分散在多个 peripheral register 和 interrupt 交互中，因此比文件输入更难求解（来源：Listing 4）。`Complex Peripherals` 如 USB/SPI 需要协议合法的交互序列，emulator 中任意输入可能导致硬件上不可能的 false positive，例如 USB `BCNT` 超过 `RXFD` 引发虚假 overflow（来源：Figure 6）。`DMA` 的问题是数据搬运不经 CPU，fuzzer 可能只设置 MMIO completion flag，却没有填充 DMA buffer，导致 DMA-dependent path 无法探索（来源：Figure 7）。`Execution Delays and Input Bloating` 会降低 throughput 或要求超长 inputs，例如 `HAL_Delay` 需要大量 interrupts 推进 tick counter（来源：Listing 5）。

### 5.2 Benchmark Target Sets

作者从 P2IM、PRETENDER、µEMU、HALucinator、Fuzzware、DICE、SPLITS、Hoedur、MultiFuzz 等 prior work 中分析 50 个真实 binaries，选择 30 个，并新增 3 个大型 binary targets 和 15 个新 bug，形成 33 个 base binaries 和 187 个 unique software bugs（来源：Section 5.2）。

三个 benchmark sets 分别是：`FIRMBENCH`，31 个 targets、166 个 bugs，用 source-level patch 去除主要 roadblocks，作为 baseline；`FIRMBENCH DMA`，8 个 targets、31 个 bugs，保留或恢复 DMA interactions；`FIRMBENCH X`，22 个 targets、109 个 bugs，尽量不移除 roadblocks，只做 emulator 必需的最小修改（来源：Section 5.2）。作者保留并标记 false positive bugs，因为它们可反映 fuzzer 到达深层路径的能力，但解释结果时需区分（来源：Section 5.2，Appendix C）。

#### 5.2.1 Analysis of the Benchmark Binary Targets

FIRMBENCH 覆盖 187 个 unique bugs、313 个 Ravens 和 34 个不同 CWEs；33 个 firmware targets 中，28 个含 magic-value checks，24 个涉及 complex peripherals，10 个使用 DMA，32 个含 delay/bloat code，覆盖 14 种 microcontroller 和 10 个 system libraries（来源：Figure 8，Table A1，Section 5.2.1）。

## 6. Experimental Evaluations

实验评估 9 个 firmware fuzzers：`Fuzzware`、`Ember-IO`、`Fuzzware-Icicle`、`SEmu`、`DICE`、`GDMA`、`SplITS`、`Hoedur`、`MultiFuzz`。指标包括 unique bugs triggered、time-to-bug/survivability functions、consistency score。每个 fuzzer 对每个 binary 运行 24 小时、重复 10 次，总计算量约 10 CPU-years（来源：Section 6）。

实验设置中，SEmu 因需要 manual platform-specific setup 只在部分 targets 上运行；Fuzzware 和 SplITS 因 Unicorn instruction 支持问题排除 Oresat-Control；FIRMBENCH DMA 主要比较 DICE 与 GDMA（来源：Section 6，Appendix D）。

## 7. Results and Discussions

本节展示 FIRMREBUGGER 作为 benchmark 的实用性，并分析现有 fuzzers 的能力边界。

### 7.1 Observations

总体上，三个 benchmark sets 共 295 个评估 bug，所有 fuzzers 共触发 181 个：FIRMBENCH 为 127/174，FIRMBENCH X 为 50/117，FIRMBENCH DMA 为 4/4（来源：Figure 9，Figure 10，Section 7.1）。MultiFuzz 和 Hoedur 表现最好，分别触发 144 和 150 个 bugs；single-stream fuzzers 明显较弱，SplITS 因能解决部分 magic-value comparisons 略优（来源：Figure 9，Figure 10，Section 7.1）。FIRMBENCH 的 bug 触发率为 73%，FIRMBENCH X 降至 43%，说明未 patch 的真实 roadblocks 会显著降低 fuzzer 效果（来源：Section 7.1）。

在 magic values 上，Console binary 的 bug `I01` 只有 Hoedur、MultiFuzz、SplITS、Fuzzware-Icicle 能触发，其中 Fuzzware-Icicle 只触发 2 次；Hoedur 的 dictionary + multi-stream、SplITS/MultiFuzz 的 input-to-state feedback 更稳定（来源：Figure 12，Section 7.1）。在 complex peripherals 上，LoramacX 恢复 SPI 交互后显著更难，只有 Hoedur 在 10 次 trial 中触发 1 次 bug `H18`（来源：Figure 12，Section 7.1）。在 DMA 上，GDMA 比 DICE 更快，Modbus `DI2/DI3` 上 GDMA 在 10 分钟内 reach/trigger，而 DICE 需要 55 到 79 分钟或未触发；Table 1 还显示 MIDI-Synthesizer `DI4/DI5` 两者都达到 100% hit（来源：Table 1）。在 delay/input bloat 上，CNCX、Contiki-NG-ShellX、BetaFlight 等 target 显示 delay loop 和长输入需求会显著阻碍 fuzzing，BetaFlight 的 `FRB52` 在 24 小时内没有现有 fuzzer 能触发（来源：Figure 12，Section 7.1）。

### 7.2 Extending With Community Contributions

作者希望社区通过提交新的 Ravens 扩展 FIRMBENCH，从而降低 overfitting。新的 Raven 需要伴随 root cause analysis，并通过 Raven correctness 检查：能识别目标 bug、不误报其他 bug、尽量不留下 ungrouped crashes（来源：Section 7.2）。

### 7.3 Potential FIRMBENCH Dataset Bias

由于许多 binaries 来自 prior fuzzing works，benchmark 可能偏向原始发现这些 bug 的 fuzzers。作者通过纳入 10 个 SoTA works、添加 3 个新 targets 和 15 个 unique bugs、覆盖 34 个 CWEs 来缓解偏差；同时 FIRMREBUGGER 支持持续加入新 bugs（来源：Section 7.3）。

### 7.4 Triggered vs Detected

论文选择主要报告 `Triggered` 而非 `Detected`，因为不是所有触发 bug 的输入都会在 campaign 中 crash；只看 `Detected` 可能低估 fuzzer 的探索能力。不过 `Triggered` 也会受 emulator crash detection 和 seed-saving strategy 影响，因此作者建议必要时同时报告两类状态（来源：Section 7.4）。

### 7.5 FirmReBugger Live-Mode Debugging

`Live-Mode` 允许 Ravens 在 fuzzing 过程中启用为 active safeguards：当已知 bug 的 triggering condition 满足时立即 crash，从而帮助 fuzzer 避免被已知 bug exploitation 干扰，并继续寻找新漏洞（来源：Section 7.5）。

### 7.6 Related Work

论文将 FIRMREBUGGER 与 LAVA、Magma、UNIFUZZ、FuzzBench、FixReverter、FuzzProBench 等 benchmark 对比。核心区别是：FIRMREBUGGER 面向 monolithic firmware，使用真实 binaries 和 bugs，通过 replay + oracle triage 自动计算 bug metrics，并避免把 oracle 嵌入 target 或 fuzzing logic 的 leaky oracle 问题（来源：Section 7.6）。

## 8. Conclusion

作者总结，FIRMREBUGGER 提供了一个面向 monolithic firmware fuzzing 的 bug-based benchmark framework，用真实 binaries、Ravens 和自动化 replay triage 支持严格、可复现的 fuzzer 评估。论文认为该 benchmark 可随社区持续扩展，帮助 firmware fuzzing 领域更快比较新技术、定位 roadblocks，并推动更可靠的安全测试（来源：Section 8）。

## Appendix A-E

Appendix A 说明伦理考虑：benchmark 使用 open-source 或公开发布 firmware，不包含 proprietary 或 personal data；已知 bugs 应按 responsible disclosure 处理。Appendix B 说明代码和材料开源在 `https://github.com/FirmReBugger/FirmReBugger`。Appendix C 解释 false positives：它们来自 emulator 中硬件不可能出现的状态，尤其是 interrupt injection，但仍能反映深层路径探索能力，因此保留并明确标记。Appendix D 补充各 benchmark set 的 fuzzer 配置和排除规则。Appendix E 的 Table A1 给出每个 binary 的 roadblocks、blocks、OS/system library、subset inclusion 和 BugID/CWE 映射，是 FIRMBENCH target 构成的主要明细来源（来源：Appendix A-E，Table A1）。