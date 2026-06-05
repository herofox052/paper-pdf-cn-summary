## 总体概括

这篇文章的大致领域是 Linux kernel 自动化调试与 root cause analysis (RCA)，关注 fuzzer-found memory corruptions 的根因理解与修复辅助。

它要解决的问题是：现有 RCA 表示形式通常是孤立的 predicates、program elements、crash/KASAN reports 或 commit-level bisection，分析人员仍需手工推断 calling context、跨 syscall / 跨 task data dependency，以及 bug-triggering procedure；这在多任务、间接调用和共享数据结构大量存在的 Linux kernel 中尤其困难。

研究动机是 Syzkaller/Syzbot 等 continuous fuzzing infrastructure 已经发现大量 kernel bugs，但 bug localization 和 bug fixing 仍高度依赖经验丰富的人工分析，导致漏洞处理成本高、响应慢。

作者的核心方法是提出 contextual causality chain (CC-chain) 作为新的 root-cause representation，并实现 KernelRCA。CC-chain 用一条 causality chain 表示 bug-contributing instructions 及其 unexpected behaviors，同时附带 calling context 与 data dependency；KernelRCA 通过 selective tracing、contextual information recovery 和 chain-style root cause analysis 自动生成 CC-chain（来源：Figure 4）。

重要成果包括：KernelRCA 在 65 个可复现 real-world Linux kernel memory corruptions 中正确诊断 54 个；KernelRCA 的 root-cause distance 平均只有 crash/KASAN report 的 45.6%，41 个 case 的距离小于 30，26 个 case 直接达到 0；相比 Syzbot cause bisection，KernelRCA 在 41 个 case 中更接近根因（来源：Table 3，正文 Section 4.2）。Selective tracing 与 trace normalization 平均将 trace 指令数从 raw 的 20,940K 降到 1,029K，约保留 5%；contextual information 将平均 6,087 条 data-dependent instructions 过滤到 9.5 条 bug-contributing instructions，平均比例 0.0016（来源：Table 6，Table 7）。User study 中，19 名 Linux kernel 相关参与者在阅读 CC-chain 后，对 root cause 的理解分数平均从 2.28 提升到 3.70，Mann-Whitney U-test 得到 p=2.24e-09，整体 helpfulness 评分为 4.05/5（来源：Figure 7，正文 Section 4.4）。

## 1 Introduction

论文首先指出 OS kernel 安全性关键，而 kernel fuzzing，尤其 Syzkaller/Syzbot，已经自动报告大量 bugs；但 bug localization 与 bug fixing 仍耗时，并通常需要专家。自动 RCA 的目标是从 PoC、memory snapshot 等 artifacts 中输出 root-cause representations，帮助分析人员理解和修复 bug。

作者认为现有 root-cause representations 主要分为 predicates 和 program elements。Predicates 描述 bug-triggering conditions，program elements 描述相关代码片段；ARCUS 等工作也尝试组合二者。但这些表示大多是 isolated features，无法直接呈现完整 bug-triggering procedure。对 user-space 程序而言，统一入口和显式函数调用使人工串联较容易；对 kernel 而言，多任务并发、跨任务共享数据、间接调用和可扩展子系统使控制流和数据依赖复杂得多。

为此，论文提出 CC-chain：它包含 causality chain 和 contextual information。前者是一组代表性 instructions 及其 unexpected behaviors，后者说明这些 instructions 之间的 calling context 和 data dependency。KernelRCA 以 C-language PoC 和 kernel source code 为输入，输出 CC-chain；它并不限于 fuzzer-found bugs，只要有可触发 bug 的 PoC 即可。论文总结的三大挑战是：kernel 全量 tracing 开销不可接受；需要高效恢复 calling context 和 data dependency；需要从大量相关指令中精准识别 bug-contributing instructions。最终实现的 KernelRCA 通过 selective tracing、linear emulation-like contextual recovery 和 chain-style RCA 应对这些挑战（来源：正文，Section 1）。

## 2 Problem Understanding

### 2.1 Motivating Example

论文用一个 io_uring type-confusion bug 展示问题。PoC 第 5 个 syscall `sys_io_uring_register` 分配 `io_identity` 对象并通过 radix tree 保存；第 8 个 syscall `sys_preadv` 读取同一 radix tree slot，并通过 indirect call 调用 `io_uring_show_cred`。该函数将真实类型为 `io_identity *` 的指针误用为 `cred *`，随后读取 `cred->group_info` 产生 out-of-bound read，最终解引用非法 `gi` 触发 memory corruption（来源：Figure 1）。

### 2.2 Classic Root-Cause Representations

作者分析 classic representations 的不足。Predicates 可能报告 `opcode==IORING_REGISTER_PERSONALITY`、`ZF==1` 或 `always_taken` 等路径条件，但这些条件与真正根因，即跨 syscall 传播的 `id` 被错误转型为 `cred *`，关联较弱。Program elements、crash reports 和 KASAN reports 虽能指出 crash site 或 allocation/free/use sites，但 call stacks 和 code snippets 仍是孤立的；spectrum-based 或 hypothesis-based 方法也可能报告与根因相距较远的 statements 或 branches。核心问题是：这些表示不能直接揭示 indirect call boundary、cross-syscall data dependency 和完整 bug-triggering procedure（来源：Figure 1）。

### 2.3 Contextual Causality Chain

CC-chain 被定义为 `C=(G,B)`，其中 `G=(VI ∪ VC ∪ VV, EC ∪ ED)` 是 heterogeneous directed acyclic graph，包含 instruction nodes、call-frame nodes、value nodes，以及 calling-context edges 和 data-dependency edges；`B` 是 unexpected behaviors 集合。每个 unexpected behavior 关联到特定 instruction，沿 data-dependency edges 可以形成 causality chain（来源：正文，Section 2.3）。

在 motivating example 中，CC-chain 清楚展示：第 5 个 syscall 分配并保存 `io_identity *`，第 8 个 syscall 读取相同 slot，误用为 `cred *`，产生 type confusion、OOB access 和 invalid base address，最后 crash。与 predicates 或 isolated statements 相比，CC-chain 直接展示跨 syscall 数据依赖和 indirect call 关系，并指向修复方式：将 `p` 正确转为 `io_identity *` 再取 `iod->creds`（来源：Figure 2，Figure 3）。

### 2.4 Technical Challenges

论文归纳三个技术挑战。第一，全量 kernel instruction tracing 开销过高，因此需要只追踪 PoC 直接或间接触发的 tasks，并通过 trace normalization 删除 top-half interrupt 和抽象 rich-semantic functions。第二，所有指令的 calling context 和 data dependency 都可能有用，但逐条保存完整 call stack 或全局匹配 memory alias 开销很大，因此需要 linear emulation-like recovery。第三，与 crash site 有 control/data relationship 的指令太多，若全部报告会造成大量 false positives；KernelRCA 因此利用 contextual information 识别真正引入和连接 unexpected behaviors 的 instructions（来源：正文，Section 2.4）。

## 3 Method

### 3.1 Overview

KernelRCA 包含三个组件：selective tracing、contextual information recovery 和 chain-style root cause analysis。Selective tracing 关注 PoC 直接或间接触发的 syscall、softirq、queued work，记录 executed instructions 和 memory accesses，并通过 trace normalization 减少无关内容。Contextual information recovery 用 emulation-like 方法构建 call tree 和 data dependency graph，并为 value nodes 添加 semantic tags。Chain-style RCA 识别 spatial、temporal、semantic issues 中的 unexpected behaviors，再在 data dependency graph 上寻找包含最多 unexpected behaviors 的 instruction chain，最终输出 CC-chain（来源：Figure 4）。

### 3.2 Selective Tracing

#### 3.2.1 Task-based Tracing

KernelRCA 维护 task set，只追踪 PoC 主进程以及由其直接或间接 emit 的 tasks。论文考虑三类主要 kernel tasks：syscall、queued work 和 softirq。系统通过 instrument task management functions 判断 task 创建、开始、结束和调度，包括 `__schedule`、`_do_fork`、`do_exit`、`insert_work`、`process_one_work`、`__raise_softirq_irqoff`、`__do_softirq`（来源：Table 1）。

实现上，KernelRCA 在 S2E 上运行 Linux kernel 进行 instruction-level tracing；对每条 traced instruction 记录常用寄存器值，对 memory accesses 记录访问地址、大小和值。原型基于 x86_64，因此记录 general-purpose registers、conditional registers、segment registers 和 `RIP`（来源：正文，Section 3.2.1）。

#### 3.2.2 Trace Normalization

Trace normalization 做三类处理。第一，删除 user-space instructions，因为目标是 kernel bugs。第二，移除 top-half interrupt handlers；作者对 100 个 bugs 做简单统计，仅 4 个涉及 top-half interrupt handlers（来源：正文，Section 3.2.2）。第三，建模 rich-semantic functions：调度相关函数、内存分配/释放函数、KASAN sanitizer functions，以及涉及 floating-point arithmetic 且与 memory corruption 根因关系很弱的函数。对 `kmalloc` 等函数，模型会保留 size 和 allocated address 等语义，避免逐指令分析（来源：正文，Section 3.2.2）。

### 3.3 Contextual Information Recovery

KernelRCA 通过顺序分析 trace 并维护 “current state” 来恢复 contextual information。该 state 不只是机器状态，还包含 call tree、register map、memory map 和 value nodes；每个 value node 记录 concrete value、size、timestamp、location 和 dependency list，并附 semantic tag。论文列出的 semantic tags 包括 `UNKNOWN`、`TEMP`、`CONST`、`ADDR`、`MEMALLOC`、`MEMREAD`、`MEMWRITE`、`MEMFREE`、`REGREAD`、`REGWRITE`（来源：Table 2）。

#### 3.3.1 Calling Context Recovery

直接在 call instruction 创建 stack frame、在 return instruction 销毁 stack frame 并保存完整 call stack 会带来高开销，也可能误导分析。例如 softirq 可能在普通进程调用 `local_bh_enable` 时执行，但它逻辑上不应被视为该 syscall 的子过程。KernelRCA 因此为每个 task 分别构建 logical call tree：每条 instruction 只保存一个 call-frame node，完整 call stack 可通过 parent links 恢复。这既降低存储开销，也便于比较两条 instruction 的 calling context（来源：Figure 5）。

#### 3.3.2 Data Dependency Recovery

Data dependency 表示 instruction operands 的 input-output dependency。KernelRCA 先恢复 intra-task dependency：例如 `mov rax, rbx` 会生成 `RBX[REGREAD]` 输入节点和 `RAX[REGWRITE]` 输出节点，并添加依赖边；复杂 x86_64 instructions 会先 lift 到 VEX IR 再抽取 operand dependencies（来源：Figure 6）。

对 memory access 也采用类似方式，并给 memory address node 添加 `ADDR` tag。对 modeled functions，例如 `kmalloc`，KernelRCA 根据模型创建 `MEMALLOC` value nodes，并更新 memory map。随后恢复 inter-task dependency：如果某个 `MEMREAD` 没有 intra-task source，则在其他 tasks 之前的 scheduling slices 中寻找最近、地址和值匹配的 `MEMWRITE`，并添加 dependency edge。作者强调它不同于 traditional dynamic slicing：KernelRCA 按每次动态执行创建 value node，直接从 binary trace 观察依赖，并附 semantic tags 以支持 RCA（来源：正文，Section 3.3.2）。

### 3.4 Chain-style Root Cause Analysis

#### 3.4.1 Unexpected Behavior Recognition

KernelRCA 识别三类 unexpected behaviors。Spatial issues 包括非法 kernel address、invalid code address、error code misuse、integer overflow、out-of-bounds access 等。Temporal issues 包括 heap/stack use-before-initialization (UBI) 和 use-after-free (UAF)：系统根据 modeled allocation/free functions 推断 memory lifecycle，判断 `MEMREAD` 是否依赖有效 `MEMWRITE`，并识别 dangling pointer。Semantic issues 以 type confusion 为例：KernelRCA 从 debug information 和 type propagation 推断 value nodes 的类型，并用 type lattice 判断 `MEMREAD` 和 `MEMWRITE` 的类型是否可转换；若不可转换，则标记 `Type Confusion`（来源：正文，Section 3.4.1）。

作者指出，KASAN 等 sanitizer 更关注运行时效率，通常只在坏地址被解引用时触发；KernelRCA 借助 dependency 和 calling context，能在坏地址生成等更早位置识别 unexpected behaviors，因此更适合根因解释（来源：正文，Section 3.4.1）。

#### 3.4.2 Causality Chain Construction

KernelRCA 将 RCA 建模为在 data dependency graph 中寻找从 unexpected behaviors 到 crash site 的最长 instruction chain。每个 instruction 的 `count` 初始为 0，并沿 dependency edges 迭代更新：`count(u)=max_{v∈pred(u)}{count(v)+UB(v)}`，其中 `UB(v)` 是 instruction `v` 的 unexpected behaviors 数量。当 crash site 的 count 不再增加时，root-cause chain 被确定。系统再将 calling context、data dependency 和 behavior descriptions 附到 chain 上，形成完整 CC-chain（来源：正文，Section 3.4.2）。

## 4 Evaluation

### 4.1 Evaluation Setup

KernelRCA 实现约包含 8K LoC C/C++ 和 2K LoC Python；selective tracing 基于 S2E/QEMU，反汇编使用 Capstone，IR lifting 使用 libvex，debug information 解析使用 libdwarf。实验机器运行 Ubuntu 18.04，配备 Intel Xeon 6254 CPU 和 377 GB memory（来源：正文，Section 4.1）。

数据集来自 Syzbot 公开 bugs，筛选条件包括 kernel upstream v5.0 到 v5.14、存在 C-language PoC、标题关键词表明 memory corruption、有可用 patch。作者先得到 306 个 bugs，随机选 100 个并花 3 周复现，其中 65 个成功复现并作为数据集；PoC 范围为 29 到 7,176 LoC，patch 范围为 1 到 150 LoC（来源：正文，Section 4.1；Table 9）。

### 4.2 Effectiveness of Root Cause Analysis

Baselines 是 crash/KASAN reports 和 Syzbot cause bisection。评价上，作者用 patch 作为 ground truth，并定义 root-cause distance：报告指令与 patch 修改指令在 selective execution trace 中的最小 instruction-level interval。KernelRCA 的 reported instructions 是 CC-chain 中全部 instructions；crash/KASAN report 使用 crash instruction 或 allocation/free/access instructions；Syzbot 使用 bug-inducing commit 修改的 instructions（来源：正文，Section 4.2）。

KernelRCA 在 65 个 bugs 中正确诊断 54 个，覆盖 GPF、NPD、UPR、UAF、OOB、KNP 等 crash types（来源：Table 3，Table 5）。Observed CC-chains 共归纳出 12 类模式，例如 `MEMALLOC → Heap UBI → Invalid Base Address → Invalid Memory Access`、`MEMFREE → Dangling Pointer → Use-After-Free`、`Type Confusion → Out-of-bound Access → Invalid Base Address → Invalid Memory Access`（来源：Table 4）。

与 crash/KASAN reports 相比，KernelRCA 平均 root-cause distance 只有其 45.6%；KernelRCA 有 41 个 case 的 distance 小于 30，而 crash/KASAN reports 只有 26 个；KernelRCA 有 26 个 case 的 distance 为 0，而 crash/KASAN reports 有 14 个（来源：Table 3，正文 Section 4.2）。与 Syzbot cause bisection 相比，KernelRCA 在 41 个 case 中 distance 更短，Syzbot 只在 7 个 case 中更好；Syzbot 在 30 个 case 中 distance 为 ∞，其中 18 个来自 bisection failure，12 个是识别到无关 commits（来源：Table 3，正文 Section 4.2）。

失败的 11 个 bugs 中，5 个涉及 PoC-emitted tasks 之外生成的数据依赖，3 个涉及复杂地址计算指令，1 个涉及 branch condition 与 in-branch variable 的 implicit data dependency，1 个在 RCA 中 out-of-memory，1 个 type confusion case 缺少关键 register 的 debug type information（来源：正文，Section 4.2）。

### 4.3 Ablation Study

#### 4.3.1 Overhead

KernelRCA 平均 trace size 为 1.39 GB，最大 11.50 GB，最小 0.10 GB；平均总诊断时间 97 秒，其中 tracing 59 秒、normalization 8 秒、contextual recovery 14 秒、RCA 16 秒。Tracing 占主要时间，后续阶段较快，因为 selective tracing 和 normalization 已大幅减少待分析指令（来源：Table 8，正文 Section 4.3.1）。

#### 4.3.2 Effectiveness of Selective Tracing

作者以不启用 task-based tracing 和 trace normalization 的 raw tracing 为 baseline。Raw traces 平均包含 20,940K 条 instructions；task-based tracing 后降到 6,744K，比例 0.32；再加 trace normalization 后降到 1,029K，比例 0.05，即约 95% instructions 被排除在 RCA 之外（来源：Table 6）。

#### 4.3.3 Effectiveness of Contextual Information for Root Cause Analysis

Contextual information 用于从与 crash site 有 data dependency 的大量 instructions 中识别 bug-contributing instructions。平均每个 bug 有 6,087 条 data-dependent instructions，但最终报告中平均只有 9.5 条 bug-contributing instructions，平均 ratio 为 0.0016；43 个 bugs 的 bug-contributing instructions 少于 10 条。论文据此认为 contextual information 可过滤约 99% irrelevant instructions，并使报告足够精确供人工分析（来源：Table 7，正文 Section 4.3.3）。

### 4.4 User Study

User study 设计为 questionnaire。参与者先看 crash/KASAN report 并评估对 root cause 的理解，再看 CC-chain 并重新评估；问卷共覆盖 18 个 cases、所有 crash types 和 CC-chain types，并分为 6 份，每份 3 个 case。作者邀请 27 名 academia/industry Linux kernel 相关专家，收到 19 份回复；参与者中 5 人经验少于 1 年，10 人为 1–3 年，4 人为 3–6 年，经验覆盖 development、optimization、testing、bug analysis、exploitability assessment 等（来源：Figure 8，正文 Section 4.4）。

结果显示，阅读 CC-chain 后，所有 bugs 的 comprehension level 均提升，平均从 2.28 到 3.70；Mann-Whitney U-test 的 p=2.24e-09，说明提升显著。KernelRCA 整体 helpfulness 得分为 4.05/5；calling context、instruction chain、instruction description 和 data dependency 都被认为有价值。关于 bug fixing，16 名参与者认为 KernelRCA 提供了重要代码位置以指导调试，1 名参与者认为阅读 CC-chain 后学会了如何修复 bug（来源：Figure 7，正文 Section 4.4）。

### 4.5 Case Study

论文补充展示 bug 94ed，这是一个涉及 interleaved tasks 的 UAF。`si470x_usb_driver_probe` 中 `radio` 通过 `kzalloc` 分配并传给 `si470x_start_usb`，失败后释放；但相关指针没有从复杂数据结构中清除，随后 softirq handler 通过 `urb->context` 取得 dangling pointer 并访问 freed object。KASAN report 中 free site 和 UAF site 的 call stacks 没有重叠，人工需要追踪跨 task dangling pointer propagation；CC-chain 直接展示 work handler 中 allocation/free 与 softirq handler 中 UAF 的 cross-task data dependency，并指向 patch 中增加 `!radio->int_in_running` 检查的修复逻辑（来源：Figure 9，正文 Section 4.5）。

## 5 Discussion

作者讨论 KernelRCA 的局限。第一，KernelRCA 当前只 tracing PoC-triggered tasks；如果 bug-contributing instructions 发生在 kernel startup 或 unrelated tasks 等 out-of-PoC logic 中，诊断可能失败。第二，KernelRCA 和多数 RCA 方法一样依赖 reproducible PoC；作者从 100 个随机 bugs 中只复现 65 个，失败原因可能包括 persistent fuzzing 中复杂 kernel state、non-deterministic bugs、缺少 PoC 等（来源：正文 Section 4.1，Section 5）。第三，KernelRCA 不处理 branch condition 与 in-branch variable 之间的 implicit data dependency；简单添加所有 branch-condition variables 到 in-branch variables 的依赖会带来高 overhead 和 false positives。第四，KernelRCA 目前聚焦 memory corruption，但若提供识别其他 unexpected behaviors 的知识，tracing strategy 和 chain-style analysis 基本可复用到更多 bug types（来源：正文，Section 5）。

## 6 Related Works

论文将相关工作分为三类。Reverse debugging 使用 memory dumps 等 postmortem artifacts 逆向恢复控制流或状态，如 CREDAL、RETracer、POMP、POMP++、DEEPVSA；KernelRCA 的差异在于它利用可用 PoC 进行 tracing，能比纯 backward reasoning 更精确，并且不会只报告 crash-site data dependencies 中的大量 isolated instructions。Delta debugging 通过比较 buggy 与 normal behaviors 的差异定位根因，表示可以是 predicates 或 spectrums；其问题是仍产生 isolated representations，且需要高质量 normal/buggy input pairs，在 OS kernel 场景中很难获得。Type-specific RCA 如 Snorlax、AITIA、FREEWILL、MemRay 针对 data race、UAF ref-count miscounting 或 invalid data structure reference 等特定 bug 类型；KernelRCA 则试图做 general-purpose memory corruption RCA，也可与这些方法结合以发现更具体的 semantic causes（来源：正文，Section 6）。

## 7 Conclusion

论文提出 contextual causality chain (CC-chain)，用 causality chain of instructions 加 contextual information 来表示 Linux kernel memory corruptions 的完整 bug-triggering procedure，减少分析人员从 isolated root-cause representations 中手工推理的负担。KernelRCA 自动生成 CC-chain，包含 selective tracing、contextual information recovery 和 chain-style root cause analysis 三个阶段。实验表明 KernelRCA 能有效诊断 54 个 real-world Linux kernel memory corruptions，user study 也显示 CC-chain 有助于 bug understanding 和 fixing（来源：Table 3，Figure 7，正文 Section 7）。

## Appendix A Participant Characteristics in User Study

Appendix A 给出 user study 参与者画像：19 名回复者中，5 人 Linux kernel 工作经验少于 1 年，10 人为 1–3 年，4 人为 3–6 年；经验类型覆盖 develop、optimize、test、bug analysis、exploitability assessment 和 others（来源：Figure 8）。

## Appendix B Case Study

### B.1 94ed - A UAF Involving Multiple Tasks

Appendix B 展开 Section 4.5 的 94ed case。Bug 发生在 queued work 与 softirq handler 之间：work handler 分配 `radio`，`si470x_start_usb` 失败后释放它，但没有清除已注册到数据结构中的 pointer；softirq handler 随后通过 `urb->context` 访问该 freed object。CC-chain 将 `Memory Allocation → Memory Free → Dangling Pointer Occurs → Use After Free` 串联起来，使跨 task 数据传播和修复方向更直观；patch 通过在错误路径条件中加入 `!radio->int_in_running` 避免错误释放仍被使用的对象（来源：Figure 9）。

## Appendix C Keywords of Dataset Selection

Appendix C 列出数据集筛选用 crash-title keywords 及 shorthand：`general protection fault` 对应 GPF，`Bug: NULL pointer dereference` 对应 NPD，`unable to handle kernel paging request` 对应 UPR，`KASAN: use-after-free` 对应 UAF，`KASAN: slab-out-of-bounds` 对应 OOB，`KASAN: null-ptr-deref` 对应 KNP（来源：Table 5）。

## Appendix D Effectiveness of Selective Tracing

Appendix D 给出每个 bug 的 raw/task/norm 指令数。总体平均值为：Raw 20,940K，Task 6,744K，Task ratio 0.32，Norm 1,029K，Norm ratio 0.05，支持正文中 “task-based tracing + trace normalization 去除约 95% instructions” 的结论（来源：Table 6）。

## Appendix E Effectiveness of Contextual Information for RCA

Appendix E 给出每个 bug 的 `#Dep.Inst` 与 `#BC.Inst`。平均每个 bug 有 6,087 条与 crash site 有 data dependency 的 instructions，但最终报告平均只保留 9.5 条 bug-contributing instructions，平均 ratio 为 0.0016（来源：Table 7）。

## Appendix F Overhead of KernelRCA

Appendix F 给出每个 bug 的 trace size 和各阶段时间。平均 trace size 为 1.39 GB，平均总耗时 97 秒，其中 tracing 59 秒、normalization 8 秒、contextual information recovery 14 秒、RCA 16 秒；最大 trace size 为 11.50 GB，最小为 0.10 GB（来源：Table 8）。

## Appendix G Dataset List

Appendix G 列出 65 个成功复现并用于 evaluation 的 bugs，包括 crash ID、kernel version、commit、crash title、PoC LoC 和 patch LoC。该表支撑作者关于数据集覆盖多类 memory corruptions、PoC 规模 29–7,176 LoC、patch 规模 1–150 LoC 的描述（来源：Table 9，正文 Section 4.1）。