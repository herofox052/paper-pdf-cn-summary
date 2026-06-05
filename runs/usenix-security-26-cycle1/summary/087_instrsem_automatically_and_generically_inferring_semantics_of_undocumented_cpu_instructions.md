## 总体概括

这篇文章的大致领域是 CPU Instruction Set Architecture (ISA) 语义自动恢复、undocumented instructions 逆向分析和硬件安全分析。它要解决的问题是：现代 CPU 往往缺少 machine-readable semantics，且存在可执行但未文档化的 instruction encodings，传统 disassembler、static analyzer、formal verification 和 ISA-aware fuzzer 难以理解这些编码的真实行为。

研究动机是 undocumented instructions 已经在 x86、RISC-V 等平台中导致 privilege escalation、denial-of-service、memory protection bypass 等安全问题，但已有语义恢复工具多集中于 x86，依赖 ISA-specific templates 或复杂执行环境，难以迁移到 RISC-V、AArch64、LoongArch64、宏语言等异构目标。

作者提出的核心方法是 InstrSem：从一个 raw instruction encoding 出发，在系统化变化的 architectural state 上执行该编码，观察输入输出状态变化，用 compact mathematical functions 合成每个 changed state component 的 output function；随后通过 mutating encoding bits，将语义变化与 bit positions 关联，恢复 register field、immediate field 等 operand encoding，从单个 encoding 泛化到完整 instruction semantics。

重要成果包括：InstrSem 在 RV64I base ISA 上自动正确恢复 33/38 条指令，覆盖 189,038,592 / 193,265,667 个 valid instruction encodings，即 97.81%；在 LA64 上恢复 136 条指令，覆盖 1,009,055,744 个 encodings，并发现 undocumented vector instructions、QEMU 与 Loongson hardware 的不一致、以及 QEMU crashes；还成功分析 GhostWrite、Apple Mul53 extension、SiFive P550 undocumented instructions、partial x86-64 和 Logitech macro language（来源：Abstract；Table 3；正文，Section 5 和 Section 6）。

## 1. Introduction

论文指出，现代 CPU 的 ISA 描述了 instruction formats、encodings 和 semantics，但官方手册通常是 human-readable，缺少可供自动分析和形式化推理使用的 machine-readable semantic specifications。更严重的是，实际硬件可能实现 undocumented instruction encodings，即硬件可执行但文档未描述的 bitstrings（来源：正文，Section 1）。

这些 undocumented instructions 具有安全意义：它们可能绕过 disassemblers、static analyzers、formal verification tools 和 ISA-aware fuzzers。已有研究显示，undocumented 或 malformed instructions 可导致 x86 privilege escalation、x86/RISC-V denial-of-service，以及 RISC-V memory protection bypass（来源：正文，Section 1）。

作者提出两个研究问题：是否能在不依赖现有文档或 templates 的情况下自动推断任意 instruction encoding 的 semantics；以及是否能将单个 encoding 泛化为 bit-to-behavior 的 formal instruction description。InstrSem 的回答是 black-box execution + semantic synthesis + bit mutation/generalization：只要求一个可执行 encoding 并捕获 architectural state 的 runner，以及一个轻量 ISA model，描述 state component names、bit-widths 和基本约束（来源：正文，Section 1）。

主要贡献包括：提出 generic automated semantics inference 方法；提出 encoding bits 到 semantics 的映射恢复算法；实现模块化 InstrSem；在 RV64I、AArch64、LA64 上评估并发现真实 CPU 与 emulator 中的 undocumented behaviors；展示 InstrSem 可辅助 GhostWrite 安全分析（来源：正文，Section 1）。

## 2. Background

### 2.1 Instruction Set Architectures

ISA 定义软件与硬件之间的接口，包括 CPU 支持的 instructions、bitstring encoding，以及对 architectural state 的影响，例如 registers 和 memory。论文区分 instruction encoding 与 instruction：前者是带有具体 register/immediate 值的单个实例，后者是共享格式和语义的一族 encodings，例如 `addi rega, regb, imm12`（来源：正文，Section 2.1）。

这一节还强调，manuals 往往只给人类阅读的高层描述，而 machine-readable semantics 很少可用；undocumented instructions 可能用于 testing、debugging 或 vendor extensions，但也可能引入安全风险（来源：正文，Section 2.1）。

### 2.2 Constraint Solving and Z3

论文介绍 Z3 等 constraint solvers 的作用：它们可处理 bit vectors 上的逻辑公式，判断约束是否可满足，并给出满足约束的 symbolic constants。InstrSem 后续使用这类能力来生成满足约束的 architectural input states，并在存在 symbolic immediates 时检查 candidate output functions（来源：正文，Section 2.2）。

### 2.3 CPU Vulnerabilities

作者将 InstrSem 放在 CPU 安全背景中：除了 microarchitectural side channels、transient execution attacks 外，近年还出现 architectural bugs，这类漏洞直接体现在 architecturally observable state，例如 malformed 或 undocumented instructions 修改 registers 或 memory。InstrSem 关注的正是这种可从 architectural state 观测到的行为（来源：正文，Section 2.3）。

## 3. Inferring Semantics Automatically

### 3.1 Overview

InstrSem 的核心流程是：对未知 encoding 生成多个 randomized architectural input states，执行 encoding，记录 outputs；对每个发生变化的 state component，合成一个 compact function，解释 output 如何由 relevant inputs 得到。论文假设许多 instruction behaviors，例如 arithmetic、bitwise、conditional operations，都可以由小型、人类可读的 bit-vector functions 表示（来源：正文，Section 3.1）。

### 3.2 Primitives

论文形式化定义了 architectural state、state variables、output function、encoding semantics、instruction semantics、runner 和 ISA model。encoding semantics 是一组 `(name, function)`，描述 instruction encoding 执行后哪些 state components 改变；instruction semantics 则是从 bitstrings 到 encoding semantics 的 partial function，用来描述一族 encodings 的行为（来源：正文，Section 3.2）。

Runner 是 architecture-specific execution harness，形式上为 `R : A × N -> A`，接收初始 architectural state 和 instruction encoding，返回执行后的 state。ISA model 则包含 register names、sizes、constraints，以及 register/immediate 如何可能出现在 instruction bitstring 中（来源：正文，Section 3.2）。

### 3.3 Inferring Encoding Semantics

理想算法 EncSem 从候选 output functions 集合 `F` 开始，通过 differential testing 逐步排除与实际 execution output 不一致的 functions；如果 `F` 包含真实函数，且函数之间可区分，就能恢复正确 semantics（来源：Algorithm 1；正文，Section 3.3）。

实际实现采用 relaxed algorithm：不寻找形式化 distinguishing inputs，而是从 domain-specific distribution 中抽取固定数量 random architectural states，保留对所有 samples 都匹配的候选函数；若多个函数仍然匹配，则任取一个。这牺牲完备性以换取可扩展性（来源：Algorithm 2；正文，Section 3.3）。

### 3.4 Generalizing Encoding Semantics

单个 encoding 的 semantics 只是第一步。InstrSem 还需要识别哪些 instruction bits 编码 register numbers 或 immediate values。直觉是：如果修改某些 bits 会导致 recovered semantics 中对应 register/immediate 改变，则这些 bits 很可能是 operand fields（来源：正文，Section 3.4）。

理想 generalization algorithm 会枚举 possible encapsulations，并检查它们覆盖的 encodings 是否都符合 predicted semantics；relaxed 版本只测试少量随机选取的 encodings 和 architectural states。该策略使 InstrSem 可以从单个 encoding 泛化出参数化 instruction format，例如 `add rega, regb, regc`（来源：Algorithm 3；Algorithm 4；正文，Section 3.4）。

### 3.5 Challenges for Implementation

作者总结了六类实现挑战：memory 不能作为完整地址空间建模，需要识别具体 memory access address/size；runner 必须收集 noise-free samples；候选 output functions 集合 `F` 需要在覆盖能力与性能之间折中；conditional semantics 会导致 expression tree 复杂度增长；random input distribution 必须覆盖 corner cases；SIMD 和 partial registers 需要特殊处理（来源：正文，Section 3.5）。

## 4. Implementation: InstrSem

InstrSem 是 proof-of-concept 实现，用 C、Python 和少量 architecture-specific assembly 编写，支持 64-bit LoongArch、AArch64 和 RISC-V。系统分为 reverser 与 clusterer：reverser 恢复单个 encoding semantics，clusterer 将其泛化为 instruction semantics（来源：正文，Section 4）。

### 4.1 Reverser

Reverser 包含 Runner、Solver、Reverser Core 和 ISA Model。Runner 负责在任意 architectural input state 下执行 encoding 并记录寄存器与内存；Solver 负责根据 input-output samples 合成 output functions，并根据约束生成 random samples；Reverser Core 实现 relaxed EncSem 及优化；ISA Model 提供 register names、sizes、constraints、register/immediate encoding 信息（来源：Figure 1；正文，Section 4.1）。

Solver 使用的 candidate operations 包括 primitive register/immediate、arithmetic operations、logic operations、least-significant `2^n` bytes extraction，以及 equality、inequality、less-than、negation 等 condition operations（来源：Table 1）。

### 4.2 Clusterer

Clusterer 在 reverser 得到 encoding semantics 后，尝试定位 instruction bits 中的 register/immediate fields。它通过 mutating bits、替换 predicted semantics 中的 register 或 immediate，并调用 runner 验证 predicted semantics 是否成立。如果对多个 replacement registers 都成立，就认为这些 bits 编码该 operand（来源：Figure 2；正文，Section 4.2）。

对 immediates，InstrSem 不要求 encoded bits 与语义中的 immediate 完全一致，默认允许 left-shift、sign-extension 或 off-by-one 等模式，也支持架构相关的 split immediate encoding（来源：正文，Section 4.2）。

### 4.3 Challenges

InstrSem 对 Section 3.5 的挑战给出具体工程处理。对 memory，它通过 segmentation fault 捕获访问地址，将 memory mapping 建模为 `raddr` 和 `rval` 两个 register-like variables，并推断 mapping permissions、read/write/execute bit-width（来源：正文，Section 4.3）。

为获得 noise-free samples，runner 使用 Linux signal handling，静态链接、直接 syscall、只读 code/data mapping，并尽量减少 C standard library 和 uncontrolled mappings 的影响。大部分 runner 逻辑平台无关，新平台主要需要 syscall numbers、register load/extract 代码和 ISA model（来源：正文，Section 4.3）。

在 function synthesis 上，InstrSem 先识别影响某个 output 的 input registers，减少搜索空间；对 symbolic immediates，分别采用直接枚举或 Z3 求解。表达式以 binary trees 枚举，depth 3 对两个输入寄存器可产生约 81,000 个 expressions，而 depth 4 已可能达到约 160,000,000，因此实际直接恢复通常限制在 depth < 4（来源：正文，Section 4.3）。

对 conditional semantics，InstrSem 在求解失败时尝试将 samples 分成两类，并枚举能解释 split 的 constraints，再递归求解两个分支。例如 conditional branch 可恢复为 `if ($a0 < $a1) pc = mem_addr else pc = pc + 4`（来源：正文，Section 4.3）。

对 random distribution，InstrSem 每个 sample 构造包含 3 个 uniform random values、6 个可编码 immediates，以及 `0, 1, -1, max signed integer` 的候选值列表，再用 Z3 后处理以满足约束，从而提高触发 corner cases 的概率（来源：正文，Section 4.3）。

## 5. Evaluation

### 5.1 Coverage and Correctness on RV64I

评估对象是 RV64I base ISA 的 38 条所有 64-bit RISC-V CPU 必须实现的 instructions，使用 QEMU 9.2。InstrSem 对每条 documented instruction 选一个 encoding，先用 `samples=500`、`depth=2`，失败后分别增加到 `samples=25,000` 或 `depth=3`，并与官方 RISC-V specification 对比 correctness（来源：正文，Section 5.1）。

在 AMD Ryzen 7 5700 上，RISC-V runner 可执行 8,791 instruction encodings/s；在每个 input state 随机化且无额外约束时为 6,579 encodings/s。初始设置下，InstrSem 正确恢复并聚类 28/38 条 instructions，覆盖 176,390,144 / 193,265,667 个 encodings，即 91.27%；平均每条 instruction 完整 reverse + cluster 用时 261.06 s，其中 257.97 s 用于 sample collection，说明瓶颈主要是生成满足约束的 random architectural states（来源：正文，Section 5.1）。

`slti` 和 `sltiu` 需要在输入状态中特定 register 采样到 encoded immediate；当 samples 从 500 增加到 25,000 后，两者可被成功恢复并泛化，新增覆盖 8,388,608 个 encodings，但每条运行时间约 4,270.03 s（来源：正文，Section 5.1；Table 3）。

将 depth 提升到 3 后，InstrSem 额外恢复 `sll`、`srl` 和 `jalr`，覆盖 65,536 个 encodings；`jalr` 因地址对齐与 odd/even immediate 问题需要两个 encodings 才覆盖完整 semantics。`ebreak`、`ecall`、`fence` 和 `pause` 因语义不在当前模型中，被计为 incorrect，即使其中部分在模型能力范围内类似 nop（来源：正文，Section 5.1；Table 3）。

最终，InstrSem 无需人工干预恢复 33/38 条 RV64I instructions，覆盖 189,038,592 / 193,265,667 个 valid instruction encodings，即 97.81%（来源：正文，Section 5.1；Table 3）。

### 5.2 Full LA64 Instruction Set

LA64 实验分析 LoongArch LA64 的完整 32-bit encoding space，采用 QEMU 与 Loongson 3A5000 hybrid setup。作者先类似 Armshaker 扫描所有 4-byte sequences：QEMU 中得到 1,422,536,156 个 valid encodings，Loongson 3A5000 支持 1,464,902,445 个 encodings，比 QEMU 多 42,366,289 个（来源：正文，Section 5.2）。

InstrSem 在 depth=2、samples=500 下恢复 873 条 instructions；过滤 redundant instructions 和 variable bits ≤ 5 的特殊情况后，剩余 136 条 instructions，覆盖 1,009,055,744 / 1,009,080,152 个 analyzed instruction encodings。人工检查显示 documented instructions 的 semantics 相对于 ISA model 均正确，undocumented instructions 的语义也被揭示出来（来源：正文，Section 5.2）。

Figure 3 显示 LA64 encoding space coverage 随时间增长：预过滤 undefined encodings 后起始覆盖约 66%；开启 clustering 后，第 1 小时额外覆盖 23.54%，之后 9 小时仅额外覆盖 1.1%。若不 clustering，覆盖速度约 6.55 encodings/min，要达到同样 23.54% coverage 约需 29,367 年，说明 clustering 是可扩展性的关键（来源：Figure 3；正文，Section 5.2）。

## 6. Case Studies

### 6.1 Reversing GhostWrite

GhostWrite 是 T-Head XuanTie C910 RISC-V CPU 上的漏洞，可让 unprivileged code 向任意 physical memory 写入任意 bytes。由于 InstrSem 默认只观察 virtual memory，作者对 RISC-V runner 增加 physical memory 支持：通过 `/dev/mem` 将一小段 reserved physical memory 映射进 runner virtual address space，并用约束限制寄存器值落在该区域；修改少于 50 行代码（来源：正文，Section 6.1）。

InstrSem 成功从单个 encoding 恢复 GhostWrite semantics，并泛化为覆盖 65,536 encodings 的 instruction。恢复结果显示该指令将 vector register 的 least significant byte 写入 physical memory，同时识别 ignored encoding bits 和 register encoding bits（来源：正文，Section 6.1；Listing 1）。

### 6.2 LA64 Instruction Set

InstrSem 在 LA64 中发现 67 条 undocumented vector instructions。虽然 LoongArch 文档承认 vector instructions 存在，但 vector extension manual 内容为空，仅有 “TBD”；InstrSem 恢复出的 vector instructions 包括 128-bit 和 256-bit SIMD operations，operand sizes 覆盖 8、16、32、64、128 bit 等（来源：正文，Section 6.2；Table 2）。

InstrSem 还发现 QEMU 与 Loongson 3A5000 的语义不一致：许多 128-bit vector operations 在 QEMU 上会清零 vector register 的 upper 128 bits，而硬件会在完整 256-bit register 上执行操作（来源：正文，Section 6.2）。

此外，InstrSem 发现 761,856 个只被 QEMU 支持、硬件不支持的 instruction encodings，这些 encodings 会将 vector register 中不同数量的 bits 设为 1；还发现 49,152 个会导致 QEMU crash 的 encodings，例如 `0x73e3a000` 会触发 assertion。作者认为这些 crash 属于 assertion error 导致的 controlled termination，主要影响是 denial of service（来源：正文，Section 6.2）。

在 hardware-only instructions 方面，InstrSem 在 Loongson 3A5000 上发现一条 QEMU 中不存在的 undocumented instruction：它将 general-purpose register 的 most significant byte 写入 memory（来源：正文，Section 6.2；Listing 2）。

### 6.3 Apple Undocumented Instructions

Apple M1/M2 上存在 proprietary Mul53 extension，包含 2 条 instructions，每条包含 1,024 个 instruction encodings，组合实现 106-bit wide SIMD multiply。`mul53lo.2d` 将两个 128-bit vector registers 分成 64-bit halves，相乘后截断到 53 bit；`mul53hi.2d` 也相乘，但右移 53 bit 丢弃低 53 bit，再截断到 53 bit（来源：正文，Section 6.3）。

InstrSem 在 15 min 内恢复 `mul53lo.2d`，识别其 SIMD split semantics；对 `mul53hi.2d`，作者将 vector register width 固定为前一步发现的 53 bit，InstrSem 在 30 min 内恢复 lower half semantics。论文认为这证明 InstrSem 可分析 proprietary ARM64 ISA extensions（来源：正文，Section 6.3；Listing 3）。

### 6.4 SiFive P550 Undocumented Instructions

SiFive P550 先前被报告存在超过 40 million undocumented instruction encodings，但未恢复语义。作者随机选择 undocumented encodings，用 InstrSem 恢复语义并 cluster，随后从待分析集合中移除已覆盖 encodings；实验在单 CPU core 上运行 96 h，通过 TCP 让 RISC-V 机器采样、AMD Ryzen 9 7940HS 机器运行 Z3 和 InstrSem（来源：正文，Section 6.4）。

InstrSem 在 96 h 内恢复 305 条 instructions，覆盖 20,381,696 个 instruction encodings。大量结果是 signed maximum/minimum instructions，包括 register-register 版本和 immediate 版本；还验证了先前对某些 encodings 表示 immediate shift-right instructions 的猜测（来源：正文，Section 6.4；Listing 4）。

这些 instructions 部分对应 RISC-V basic bit manipulation extension (Zbb)，但编码不同。例如官方 Zbb 的 signed maximum 使用 opcode `0x33`，而作者发现 opcode `0xb` 的类似指令；此外官方 Zbb 不包含 signed maximum/minimum immediate 版本（来源：正文，Section 6.4）。

### 6.5 Partial x86-64

为证明 InstrSem 不限于 fixed-length RISC，作者实现了 partial x86-64 backend，仅包含 64-bit integer registers 和 program counter `rip`。backend 少于 200 行代码，其中超过 100 行用于定义 types、syscalls 和 signal handling structs（来源：正文，Section 6.5）。

作者从 GNU libc standard library 中反汇编，选取 20 个最常见 mnemonics。InstrSem 正确恢复并泛化其中 13 个；另有 5 个依赖 flags，但由于 minimal backend 未建模 flags，按模型能力可恢复为近似行为；失败的 2 个是 `ret` 和 `call`，因为它们涉及两个 memory accesses，而 InstrSem 当前只支持至多一个 memory access（来源：正文，Section 6.5）。

### 6.6 Logitech Macros

作者还为 Logitech macro language 实现 backend，以展示 InstrSem 可处理 unconventional ISA。该 macro language 是运行在 keyboard/mouse 上的 variable-length instruction set；实验中作者封装 emulator 而非真实硬件，wrapper 仅 75 行 Python 代码（来源：正文，Section 6.6）。

InstrSem 对 emulator 支持的每个 opcode 输入一个 instruction bitstring，并人工检查结果。它相对于模型正确逆向 13/15 条 Logitech macro instructions；其中 delay 被恢复为 nop，因为 delay 不在 ISA model 中。另有两个 instructions 的 generalization 因 immediate 被解释为 `2^immediate` 而失败，但加入 custom constant iterator 后可正确泛化（来源：正文，Section 6.6）。

## 7. Related Work

论文将相关工作分为两类。第一类是 finding undocumented instructions，例如 Armshaker、iscanu、Sandsifter、UISFuzz 等，它们主要扫描 encoding space，找出不触发 invalid instruction 但无法 disassemble 或未文档化的 encodings。这些工具通常不能解释 encoding 做什么，因此与 InstrSem 互补（来源：正文，Section 7）。

第二类是 automatically unveiling instruction semantics，例如 Godefroid and Taly 的 template-based synthesis、Strata、完整 x86-64 formal semantics、libLISA 等。它们在 x86-64 上效果强，但依赖 hand-written templates、stratification、复杂 execution environments 或 x86-specific assumptions。InstrSem 的区别在于强调 ISA-agnostic、modular 和轻量 backend（来源：正文，Section 7）。

## 8. Limitations

### 8.1 Design

InstrSem 受 ISA model 限制：如果 instruction 依赖模型中没有的 inputs，例如 privilege level 或未建模 registers，就无法完整恢复。向模型中加入这些 state 理论上可行，但实践中常受制于无法任意读写或文档缺失（来源：正文，Section 8.1）。

另一个限制是 incompleteness：方法要求候选函数集合 `F` 包含真实 output function；relaxed algorithm 还可能因为 sampling 未覆盖全输入空间而选择错误函数。作者指出这类不完备性是 black-box approaches 的普遍限制（来源：正文，Section 8.1）。

### 8.2 Implementation

实现层面，InstrSem 当前 operation set 不覆盖 population count、floating-point arithmetic 等复杂语义；浮点支持需要建模 floating-point registers、rounding modes 和 IEEE semantics。当前实现也限制为 instruction 至多执行一个 memory access（来源：正文，Section 8.2）。

非确定性 output 默认会导致恢复失败；可选模式能将其分类为 counter、few values 或 randomness，但会丢失部分语义信息。没有 architecturally visible side effects 的 instructions，例如只影响 cache 的 prefetch，可能被恢复为 nop（来源：正文，Section 8.2）。

InstrSem 的 runner 是 userspace executable，依赖 Linux syscalls 和 signal handling，因此当前不能恢复 privileged-only instructions，也不支持调整或捕获 system registers。扩展这些能力需要 kernel-level runner 或更复杂的安全状态控制（来源：正文，Section 8.2）。

## 9. Discussion

作者强调 InstrSem 的 extensibility：新架构只需要 architectural state model 和一个能以任意 input state 执行 encodings 并采集 output state 的 binary。平台无关 C 实现可复用 memory mappings 和 runtime isolation，新平台主要补充 syscall、register load/extract 和 ISA model（来源：正文，Section 9）。

关于 complex ISAs，作者认为 InstrSem 可按分析目标扩展：若只关注特定 instruction classes，只需建模影响这些指令的 ISA components；若要处理 privilege modes 或 system registers，则可将它们作为额外 state variables，但工程复杂度更高。InstrSem 接受 arbitrary-length byte streams，因此天然可处理 variable-length encodings 和 short instruction streams（来源：正文，Section 9）。

即使复杂指令无法完全恢复，InstrSem 仍可输出哪些 input state parts 影响 output，并可在人工补充缺失 output function 后自动泛化为 instruction semantics。作者还指出，InstrSem 恢复的 semantics 可直接用于 emulation，因为它们将任意 input state 映射到 output state；若人工实现 syscall 等复杂语义，可减少手写 emulator semantics 的工作量（来源：正文，Section 9）。

## 10. Conclusion

论文总结称，InstrSem 是一个 fully automated framework，可跨架构发现并泛化 instruction semantics，包括 undocumented 和 proprietary instructions。它结合 black-box execution、semantic inference 和 encoding generalization，弥合 binary-level execution 与 formal instruction models 之间的差距（来源：正文，Section 10）。

评估表明，InstrSem 在 RISC-V、ARM 和 LA64 上能恢复多数 documented instructions 的正确语义，并揭示真实 CPU 与 emulator 中的 undocumented behavior。作者认为 InstrSem 为 reverse engineering、emulation 和 CPU security analysis 提供了 scalable、modular 的基础（来源：正文，Section 10）。

## Ethical Considerations

论文讨论了受影响的 stakeholders：CPU designers、依赖 ISA 或类似机制的其他 hardware/software designers、researchers，以及 qemu-loongarch maintainers/users。潜在负面影响是降低 proprietary instructions 逆向成本，可能辅助 intellectual property theft；正面影响是降低安全研究、测试和审计成本，并帮助发现实现 bug（来源：正文，Ethical Considerations）。

针对 QEMU crashes，作者已向 qemu-loongarch maintainers 报告，并提供 detailed root-cause analysis 和 patches，以减少维护者负担并推动修复。作者认为公开研究是合乎伦理的，因为这些可达行为已存在于现有 CPU 中，系统化分析有助于 defenders、tool builders 和 auditors（来源：正文，Ethical Considerations）。

## Open Science

作者表示会提供 InstrSem prototype artifact，文中给出 Zenodo artifact URL，并说明可通过 `python3 main.py <backend> <instruction> <port> <instruction bitwidth>` 运行。支持的 backend 包括 `logitech`、`x86_64-socket`、`riscv64-socket`、`aarch64-socket`、`aarch64-vector-socket` 和 `loongarch64-socket`（来源：正文，Open Science）。