## 总体概括

这篇文章的大致领域是 zero-knowledge virtual machines（zkVMs）的自动化安全测试，重点关注 zkVM constraint system 和 execution logic 中的 soundness bugs 与 completeness bugs。它要解决的问题是：zkVM 已被用于 blockchain rollups 和 decentralized applications，但其 compiler、execution environment、prover backend、verifier 等组件高度耦合，错误可能导致无效执行被接受或有效执行被拒绝。

作者提出 ARGuzz，这是面向 zkVM 的自动化 fuzzer。核心方法是把 metamorphic testing 与 fault injection 结合起来：先生成语义等价的 CIRC IL circuits，将它们翻译为 Rust functions，再合并成一个 product program，使预期输出固定为 `SUCCESS`；随后在正常 zkVM 上执行以发现 completeness 或一致性问题，并在 malicious prover 模式下注入 faults，检查 verifier 是否会接受已经偏离预期输出的 proof（来源：Figure 2，Figure 4，正文 Section 2/3）。

实验测试了六个 RISC-V-based zkVMs：RISC Zero、Nexus、Jolt、SP1、OpenVM、Pico。ARGuzz 在其中三个系统中发现 11 个 previously unknown bugs，包括 3 个 soundness bugs 和 8 个 completeness bugs；RISC Zero 的一个 critical soundness bug 获得 $50,000 bounty，另一个 completeness bug 获得 $1,000 bounty（来源：Table 1，正文 Section 4.2）。

## 1. Introduction

论文首先说明 zkVM 的典型工作流包括 preprocessing、execution、proof generation、verification 四个阶段：程序通常被编译为 RISC-V binary，执行阶段产生 trace record，prover 基于 trace 和 constraint system 生成 proof，verifier 检查 proof 并接受 public output（来源：Figure 1）。

作者区分两类关键错误：soundness bugs 指 invalid execution 被接受，通常来自 overly weak constraints；completeness bugs 指 valid execution 被拒绝，通常来自 overly strict 或错误的 constraints。前者可能使区块链系统接受欺诈交易，后者可能阻塞合法交易或造成 liveness issues（来源：正文 Section 1）。

现有工作 CIRCUZZ 用 metamorphic testing 测试 ZK pipelines，但 zkVM 面临两个额外难点：执行 general-purpose Rust/RISC-V programs 而不是 DSL circuits；并且 zkVM 的证明成本更高，单纯比较原始程序和变换程序也难以发现两者行为一致但 constraints 过弱的 soundness bugs。ARGuzz 因此引入 product-program-based metamorphic testing 和 malicious-prover fault injection（来源：正文 Section 1）。

主要贡献包括：提出面向 zkVM soundness/completeness 的测试技术；实现开源工具 ARGuzz；在六个真实 zkVM 上发现 11 个 correctness bugs，其中 3 个 soundness、8 个 completeness，并包含一个 $50,000 bounty 的 RISC Zero critical bug（来源：正文 Section 1，Table 1）。

## 2. Overview

ARGuzz 的工作流包含七步：circuit generation、circuit transformation、circuit-to-Rust translation、product-program generation、input generation、normal VM execution and trace collection、VM execution with malicious prover（来源：Figure 2）。

第一步生成 CIRC IL circuit，覆盖控制流、算术、逻辑与低层 RISC-V instructions；第二步用 commutativity、associativity、distributivity、De Morgan’s laws 等 semantics-preserving transformations 生成语义等价但语法不同的 circuit；第三步将原始和变换后的 CIRC IL circuits 分别翻译为 Rust functions（来源：Figure 3）。

第四步把多个 Rust functions 合并为 product program：它依次执行这些函数，若输出不一致则返回 `OOPS`，否则返回 `SUCCESS`。这样 metamorphic oracle 被内嵌到单次 zkVM 执行中，避免分别运行多个程序并外部比较输出（来源：Figure 4，Figure 5）。

第五步生成 random private/public inputs；第六步在未修改的 zkVM 上执行 product program，并收集 RISC-V trace。若正常执行崩溃或返回非预期输出，ARGuzz 报告潜在 completeness bug 或 soundness/completeness 相关问题（来源：正文 Section 2）。

第七步使用 malicious prover 重新执行同一 product program，并根据 trace 对已执行的 instruction handler 注入 faults。如果注入后 product program 返回 `OOPS`，但未修改的 verifier 仍接受 proof，则说明 constraint system underconstrained，构成 soundness bug。论文示例中，修改 `remu` divisor 使 `7 % 5` 被错误证明为 `0`，该 RISC Zero bug 被评为 critical，获得 $50,000 bounty；修复涉及 ZIRGEN 中 11 个文件和 RISC Zero zkVM implementation 中 32 个文件（来源：正文 Section 2）。

## 3. Approach

ARGuzz 的方法由两个可正交使用的部分组成：metamorphic testing 负责生成具有已知输出的 product programs，用于发现 soundness 和 completeness 问题；fault injection 模拟 malicious prover，用于发现 overly weak constraints 导致的 soundness bugs（来源：正文 Section 3）。

### 3.1 Circuit Generation

ARGuzz 基于 CIRCUZZ 的 CIRC IL 生成初始 circuit，但扩展了 custom functions，使 CIRC IL 可以发出 inline RISC-V assembly，从而强制覆盖 zkVM 支持但普通 Rust 编译不一定生成的 instructions。例如 `mulhsu` 可通过 Rust macro 和 `core::arch::asm!` 直接插入生成程序（来源：Figure 6）。

输入生成使用 blackbox fuzzing，根据 Rust function 的 type signatures 生成值，并包含 0、1、-1、整数最大/最小值等 boundary constants，以增加触发 edge cases 的概率（来源：正文 Section 3.1）。

### 3.2 Product-Program Generation

传统 metamorphic testing 通常运行两个语义等价程序并外部比较输出，但输出本身未必事先已知。ARGuzz 将多个语义等价 Rust functions 放入单个 product program，使预期输出永远是 `SUCCESS`，一旦函数输出不一致则返回 `OOPS`（来源：Figure 4，Figure 5）。

这种设计也提升效率，因为 zkVM proving runtime 通常占主导且可能随 trace size super-linear 增长，许多 zkVM 还会将 trace padding 到最近的 power of two。把多个函数合并到一个 trace 中，可以减少多次独立执行带来的 padding overhead（来源：正文 Section 3.2）。

作者将该设计与 hyperproperty reasoning 中的 product programs 联系起来：ARGuzz 实际上把 metamorphic relation 内化为单程序属性，并可比较 k 个语义等价 functions，因此对应 k-safety 检查（来源：正文 Section 3.2）。

### 3.3 VM Execution with Malicious Prover

ARGuzz 的 fault injection 基于 zkVM threat model：verifier 是唯一可信组件，prover 可以是 adversarial。工具通过修改 VM execution logic 来模拟 malicious prover，如果 fault 改变了 product program 输出而 verifier 仍接受 proof，就报告 soundness bug（来源：正文 Section 3.3）。

注入策略强调 ripple effect：只在单条 instruction 处改变操作、operand、register value 或 memory value，让错误值沿后续 data dependencies 自然传播。这样 trace 在注入点之前保持有效，注入点之后则对 faulty state 保持局部一致，更容易暴露特定 constraint 缺失（来源：正文 Section 3.3）。

通用的 instruction-modification injection 会在 instruction decoding 后、execution 前，用 fuzzed variant 替换当前 instruction；注入由 global injection flag、injection type check 和 target step check 控制，避免正常执行时误触发（来源：Figure 7）。论文还提到 program counter modification、operation output modification、memory modification，以及针对 OpenVM chip-based design 的 custom injection types；所有已发现 soundness bugs 都由 instruction-modification injection 触发（来源：正文 Section 3.3）。

fault-injection scheduler 用 trace 中的 instruction frequency 平衡注入目标。它记录每种 RISC-V instruction 已被注入次数，优先选择 least frequently injected instructions，再在该 instruction 的多次出现中随机选一个位置注入，避免常见指令被过度采样、稀有指令测试不足（来源：正文 Section 3.3）。

## 4. Experimental Evaluation

论文评估六个问题：ARGuzz 是否有效发现 soundness/completeness bugs；这些 bugs 的特征；效率；inline-assembly extension 的效果；fault-injection scheduler 的效果；instruction-modification injection 的影响（来源：正文 Section 4）。

### 4.1 Experimental Setup

zkVM 选择上，作者咨询 Ethereum Foundation，并选取六个 actively maintained、具有实际影响的 zkVMs：RISC Zero、Nexus、Jolt、SP1、OpenVM、Pico（来源：正文 Section 4.1）。

in-the-wild experiments 从 2025 年 3 月开始测试 RISC Zero 和 Nexus，2025 年 5 月加入 SP1，2025 年 6 月加入 Jolt、OpenVM、Pico。发现 bug 后通常暂停对应系统 fuzzing，等待修复以避免重复报告；所有系统测试其 main branches（来源：正文 Section 4.1）。

controlled experiments 包含两种配置。bug refinding 配置中，每个目标运行 5 个 campaigns，每个 campaign 使用不同 seed、4 CPUs、24h 限制；每个 product program 使用 1 到 4 层 stacked metamorphic transformations，合并 2 到 10 个 Rust functions，并对每个 product program 测试 3 组 inputs/fault injections。feature evaluation 配置使用相同参数但每个 campaign 只用 1 个 seed，并在各 zkVM 的 fixed versions 上运行（来源：正文 Section 4.1）。

实验硬件为 AMD EPYC 9474F CPU @ 3.60GHz、1.5TB memory、Debian GNU/Linux 12（bookworm）（来源：正文 Section 4.1）。

### 4.2 Experimental Results

#### RQ1: Effectiveness of ARGuzz

ARGuzz 共发现 11 个 previously unknown unique bugs，分布在 RISC Zero、Nexus、Jolt 三个 zkVM；其中 3 个 soundness bugs 由 fault injection 发现，8 个 completeness bugs 由 metamorphic testing 发现（来源：Table 1）。

具体包括：RISC Zero 的 three-register instructions missing constraint soundness bug，以及 cycle-counting off-by-one completeness bug；Nexus 的 load-store store operand unconstrained soundness bug、memory size misestimation completeness bug、multiplication extension carry overflow completeness bug；Jolt 的 `lui` immediate unconstrained soundness bug，以及 RAM size、high-address bytecode、Dory commitment、`mulhsu`、inline `div/rem` 相关 completeness bugs（来源：Table 1）。

#### RQ2: Detected Bugs

Bug 1 存在于 RISC Zero 2.0.0、2.0.1、2.0.2，影响 `divu`、`remu` 等 three-register operands instructions。根因是约束缺失导致 VM 无法区分第一和第二 operand register，使 malicious prover 可生成 verifier 无法拒绝的 proof（来源：正文 Section 4.2）。

Bug 2 是 RISC Zero prover cycle-counting logic 的 off-by-one error，最终处理步骤未计入总数，错误传播到后续验证阶段导致 failure，并获得 $1,000 bounty（来源：正文 Section 4.2）。

Bug 3 是 Nexus load-store instructions 中 store value register 的 lower bits 未被正确约束，影响 `sw`、`sh`、`sb`。ARGuzz 通过 instruction-modification injection 改写 store operand，使系统能够错误证明 `23 ⊕ 23 = 1`（来源：正文 Section 4.2）。

Bug 4 是 Nexus touched/initialized memory size 估计错误导致 out-of-bounds panic，修复发布于 Nexus 0.3.1；Bug 5 是 RISC-V multiplication extension 引入后 carry-flag bounds exceeded，影响 multiplication、division、remainder operations（来源：正文 Section 4.2）。

Bug 6 是 Jolt v0.1.0 的 `lui` missing constraint，malicious prover 可任意操纵 immediate operand；Bug 7-11 是 Jolt v0.2.0 的 completeness bugs，涉及 RAM size calculation、high-address bytecode out-of-bounds panic、短于 256 cycles traces 的 Dory commitment failure、`mulhsu` 的 sumcheck-verification failure、inline `div/rem` 的 sumcheck failure（来源：Table 1，正文 Section 4.2）。

此外，ARGuzz 在测试 RISC Zero 时还意外发现 Rust 1.80 compiler bug，该 miscompilation 会使 boolean expression 错误求值，导致 soundness 和 completeness 问题（来源：正文 Section 4.2）。

#### RQ3: Efficiency of ARGuzz

bug refinding 实验中，除提交截止后才修复的 Bug 11 外，ARGuzz 在 10 个已知 bugs 中成功 rediscover 6 个（Bug 1、3、5、6、9、10），包括全部 soundness bugs；median time 为 13h，其中 2 个在 20min 内、5 个在 6h 内重新发现（来源：正文 Section 4.2）。

fault injection 会降低 throughput。启用/禁用 fault injection 时，各 zkVM 执行 product programs 数量分别为：RISC Zero 1468/2294，Nexus 788/1376，Jolt 377/503，SP1 494/880，OpenVM 1267/1591，Pico 549/1089。禁用 fault injection 后 throughput 增幅从 OpenVM 的 25.6% 到 Pico 的 98.4% 不等（来源：Table 2，正文 Section 4.2）。

作者还观察到 product program 中合并的 semantically equivalent functions 数量对 VM execution time 影响很小，因此 product-program-based metamorphic testing 通常比传统分开执行更高效（来源：正文 Section 4.2）。

#### RQ4: Effectiveness of Inline-Assembly Extension

inline-assembly extension 提升了生成 binary 中的 instruction coverage：RISC Zero +38.2%，Nexus +15.0%，Jolt +45.2%，SP1 +44.0%，OpenVM +34.5%，Pico +44.0%。这说明该扩展能系统性覆盖普通生成程序中较少出现的 instructions（来源：正文 Section 4.2）。

#### RQ5: Effectiveness of Fault-Injection Scheduler

fault-injection scheduler 的目标是让 injections 更均匀地覆盖所有 RISC-V instructions。Figure 8 的 box plots 对比了无 scheduler 与有 scheduler 时每条 instruction 被选为注入目标的频率，结果显示 scheduler 能显著减少不均衡，避免 rare instructions 被 undertested（来源：Figure 8，正文 Section 4.2）。

#### RQ6: Impact of Instruction-Modification Injection

在 fixed versions 上评估 instruction-modification injection 时，没有出现 `OOPS, EC == 0`，符合预期，因为这类结果对应 verifier 接受错误输出的 soundness bug，而系统已经修复（来源：Table 3）。

注入总数和主要结果如下：RISC Zero 4404 次注入，其中 4129 次（93.8%）为 `OOPS, EC != 0`；Nexus 2366 次中 1807 次（76.4%）为 `OOPS, EC != 0`；Jolt 1040 次中 593 次（57.0%）为 `OOPS, EC != 0`；SP1 1483 次中 618 次（41.7%）为 `OOPS, EC != 0`；OpenVM 3801 次中 3223 次（84.8%）为 `OOPS, EC != 0`；Pico 1649 次中 1649 次（100.0%）为 `OOPS, EC != 0`（来源：Table 3）。这表明 instruction-modification injection 通常能有效扰动执行并改变 program output，是发现 underconstrained behavior 的关键前提。

## 5. Related Work

作者认为 ARGuzz 是第一个系统性测试 zkVMs 的 fuzzer。与 CIRCUZZ 相比，CIRCUZZ 面向输入为 DSL circuits 的 ZK pipelines，而 ARGuzz 面向执行 general-purpose Rust/RISC-V code、自动施加 constraints 的 zkVMs；与 MTZK 相比，ARGuzz 测试完整 zkVM pipeline，包括 execution、proof generation、verification（来源：正文 Section 5）。

在 metamorphic testing 方面，ARGuzz 的区别是把多个语义等价执行嵌入单个 product program，使 oracle 内化且预期输出已知。在 fault injection 方面，ARGuzz 不是在 library/API boundary 注入错误，而是直接修改 zkVM execution logic，以模拟 malicious prover 并测试 verifier 是否能拒绝 invalid trace/proof（来源：正文 Section 5）。

与 RISC-V CPU fuzzers 不同，ARGuzz 不测试硬件是否正确实现 RISC-V ISA，而是在 software layer 测试 zkVM 的 execution/proving/verification logic；二者互补（来源：正文 Section 5）。

## 6. Conclusion

论文总结 ARGuzz 是首个用于检测 zkVM soundness 和 completeness bugs 的自动化 fuzzer。其核心创新是 product-program-based metamorphic testing 与 malicious-prover fault injection 的结合，并通过模块化设计支持适配其他 zkVM（来源：正文 Section 6）。

未来工作包括生成更复杂、更 stateful 的 programs，探索更 sophisticated fault-injection strategies，并支持 RISC-V 之外 instruction sets 的 zkVMs（来源：正文 Section 6）。

## Ethical Considerations

作者采用 coordinated disclosure：对 RISC Zero 私下报告漏洞并给予修复时间；对其他 zkVMs，根据开发者意愿通过 public GitHub issues 报告。论文认为开源 ARGuzz 的防御收益高于潜在滥用风险，因为它能帮助 open-source community 系统性验证和加固 zkVMs（来源：正文 Ethical Considerations）。

## Open Science

论文提供 artifact，包含 ARGuzz source code、实验脚本，以及说明构建和运行 fuzzer 的 `README.md` documentation（来源：正文 Open Science）。

## A. ARGuzz Rewrite Rules

Appendix A 列出了 ARGuzz 使用的 rewrite rules，覆盖 bitwise、arithmetic、boolean、relation 等类别，例如 `comm-add`、`assoc-mul`、`dist-mul-add`、`de-morgan-land-con`、`relation-leq-to-not-gth` 等。这些规则用于生成语义等价但语法不同的 CIRC IL circuits，是 product-program metamorphic oracle 的基础（来源：Appendix A）。