## 总体概括

这篇文章的大致领域是 Confidential Computing / Trusted Execution Environment 安全，具体针对 AMD SEV-SNP 在启用 SMT / hyperthreading 时的完整性保证。

它要解决的问题是：SEV-SNP 试图防止恶意 hypervisor 读取或篡改 guest VM 状态，但作者发现 AMD Zen CPU 的 frontend stack engine 存在跨 hyperthread 的同步缺陷，使恶意 host 可以在不读取 guest plaintext、不修改 guest memory、不注入 guest-visible interrupt 的情况下，确定性地改变 SEV-SNP guest 的 `rsp`。

研究动机是：已有 SEV-SNP 攻击多集中在 cache、memory encryption interface、interrupt delivery 或 ciphertext side channel；StackWarp 则表明 CPU frontend 中共享的 stack engine 控制位也可能破坏 CVM integrity，而且影响 Zen 1 到 Zen 5，包括 fully patched Zen 5（来源：Table 1；正文，Section 1）。

作者的核心方法是 StackWarp：攻击者在同一物理核心的 sibling logical core 上写 undocumented MSR `0xC0011029` 的 bit 19，切换 stack engine enable/disable 状态。由于该状态没有在 SMT sibling 之间正确同步，当 victim 正在执行 `push` / `pop` / `call` / `ret` 等 stack instruction 时，memory side effect 可以提交，但 architectural `rsp` update 被延迟或一次性释放，从而产生攻击者可选择方向和大小的 stack-pointer shift `±∆`（来源：Figure 1；正文，Section 4.1）。

重要成果包括：作者在 AMD Zen 1-5 多代 CPU 上确认该同步问题，并在 AMD SEV-SNP guest 中实现 4 个 end-to-end case studies：RSA-CRT private-key recovery、OpenSSH password authentication bypass、sudo privilege escalation、kernel-mode ROP / ring 0 code execution。实验中，单次 shift 可达到 640 B，理论上作者推测上限约 1016 B；fault injection profiling phase 少于 100,000 CPU cycles；在关键 primitives 上达到 88% 和 90% 成功率；OpenSSH 攻击 70% 成功，sudo 攻击 16/20 成功，kernel ring 0 ROP 10/10 成功（来源：正文，Section 4.4、Section 5.4、Section 6.2、Section 6.3、Section 6.4）。

## 1. Introduction

文章指出，CVMs 如 AMD SEV-SNP 和 Intel TDX 被云厂商作为在 untrusted host 上运行 unmodified guest OS 的方式。SEV-SNP 相比早期 SEV / SEV-ES 增加了 integrity protection，限制 host 通过 nested paging 任意改写 guest address space。已有 CacheWarp、Ahoi interrupt attacks、ciphertext side channels 等工作分别破坏 integrity 或 confidentiality，但 StackWarp 的不同点在于攻击源来自 CPU frontend stack engine，而不是 memory hierarchy 或 encryption interface（来源：正文，Section 1）。

StackWarp 的关键发现是：AMD Zen 1-5 上存在一个 undocumented、core-scoped MSR bit，可 enable/disable stack engine；该状态在 sibling logical cores 间没有正确同步。恶意 hypervisor 在一个 logical core 上切换该 bit，victim SEV-SNP vCPU 在 sibling core 上执行 stack instruction 时，`rsp` 可被确定性改变。作者报告 single-shot shift 最高观测到 640 B，并且 shift 可双向控制，足以 redirect control flow 或 manipulate on-stack data（来源：正文，Section 1；Table 1）。

威胁模型遵循 SEV-SNP：攻击者控制 hypervisor，可 pin vCPU、写 MSR、注入 interrupt、控制 VM execution timing，但不能读取 guest plaintext memory、不能直接写 guest memory、不能读取 protected register state，也不能在 guest 内运行代码。作者强调，在启用 SMT 的情况下，SEV-SNP integrity guarantee 被 sibling thread 上的 frontend control 破坏（来源：正文，Section 1）。

论文贡献包括：发现 Zen stack engine 的 cross-hyperthread control；提出 StackWarp primitive；量化 determinism、directionality 和 offset bounds；提出 control-flow 与 data-flow exploitation primitives；并在 RSA-CRT、OpenSSH、sudo、kernel ROP 四个案例中验证危害；最后给出 mitigations，尤其是立即禁用 SMT 或使用 microcode/hardware fix（来源：正文，Section 1）。

## 2. Background

### 2.1 Trusted Execution Environment

本节介绍 TEE 和 CVM。TEE 通过硬件隔离保护敏感代码和数据免受更高权限软件影响，典型例子包括 Intel SGX 和 ARM TrustZone。CVM 将 TEE 概念扩展到完整 VM，例如 AMD SEV-SNP 和 Intel TDX，通过 memory encryption、state protection 和 integrity checks 保护完整 guest OS，适合 multi-tenant cloud 场景（来源：正文，Section 2.1）。

### 2.2 Software-based Fault Attacks

作者回顾 software-based fault attacks，包括 Rowhammer、CPU undervolting，以及 CVM 中的 architectural fault injection。CacheWarp 通过 selective cache-line rollback 让 guest 使用 stale architectural data；Ahoi attacks 则通过 malicious interrupt 改变 confidential VM state。StackWarp 与这些工作同属 software-accessible fault primitive，但不依赖 DRAM、voltage 或 cache rollback（来源：正文，Section 2.2）。

### 2.3 Hyperthreading

Hyperthreading / SMT 让一个 physical core 暴露为两个 logical sibling cores，共享 ALU、FPU、cache、memory bandwidth 等 microarchitectural resources。文章后续攻击正是利用 SMT sibling 间共享 frontend / core-scoped control 的事实；虽然 architectural context 分离，但共享资源可能产生 side channel 或更强的 integrity risk（来源：正文，Section 2.3）。

### 2.4 Stack Engine

Stack engine 是 x86 CPU frontend 的优化机制，用于处理频繁修改 `rsp` / `esp` 的 `push`、`pop`、`call`、`ret` 等指令。它在 decode 阶段维护一个 hidden delta，使 stack operation 可减少 µops、降低 ALU 和 scheduler 压力。作者后续证明 StackWarp 正是滥用这个 hidden delta 与 MSR-controlled enable state 的同步缺陷（来源：正文，Section 2.4）。

## 3. StackWarp: Manipulating the Stack Pointer via the Stack Engine

### 3.1 Overview

StackWarp 是一个 software-only integrity breach。恶意 hypervisor 在 sibling logical thread 上切换 undocumented MSR bit 来 enable/disable stack engine；victim SEV-SNP vCPU 在另一个 sibling thread 上执行 stack instruction 时，memory update 与 architectural `rsp` update 出现不一致，产生可控 `±∆` shift。单次 injection 可用于两类攻击：将 `ret` 指向 earlier frame 以跳过函数或 epilogue；或者改变 stack variable 的读写位置但保持总体 stack depth（来源：Figure 1；正文，Section 3.1）。

攻击分为两个阶段：profiling phase 在 host thread 上通过 controlled `push` / `pop` sequences 生成期望 `∆`；injection phase 在 guest 执行目标 snippet 时释放该 `∆`，让 guest `rsp` 在 instruction-level precision 下被改变（来源：正文，Section 3.1；Figure 2）。

### 3.2 Threat Model

victim workload 运行在 AMD SEV-SNP CVM 中，guest memory pages、VMSA STATE 中保存的 CPU registers、attestation reports 都受硬件保护。攻击者控制 hypervisor，可执行 `wrmsr` / `rdmsr` 等 privileged instructions，可 pin victim vCPU、idle sibling thread、触发 VM exits、注入 interrupts、读 performance counters、操作 nested page tables。但攻击者不能读写 guest memory、不能修改 encrypted save area 中的 guest registers、不能插入 guest code，也不假设知道特定 guest virtual/physical address（来源：正文，Section 3.2）。

作者强调 StackWarp 只有在 TEE / SEV 场景中成为安全漏洞，因为 MSR write 需要 privileged attacker；普通 cross-VM channels、DMA、shared memory 等不在范围内。physical attacks 和仅观察 victim activity 的 side channels 也不属于本文 threat model（来源：正文，Section 3.2）。

### 3.3 StackWarp Discovery

作者借鉴 MSR templating，系统性翻转 MSR bits，并观察 sibling SEV-SNP guest 中 instruction behavior 是否发生 architectural deviation。关键差异是：candidate MSR writes 发生在一个 host hyperthread，而 measurements 发生在 pinned 到 sibling hyperthread 的 SEV-SNP VM 中。crash / host hang 会被记录但不作为可利用 finding（来源：正文，Section 3.3）。

#### 3.3.1 Templating

实验将 victim SEV-SNP vCPU 固定到 physical core 的 logical thread `Csev`，host templating agent 固定到 sibling thread `Ca`。kernel module 在 `Ca` 上根据 bitmask 翻转 MSR bits；guest 中运行短 deterministic snippets，覆盖非 privileged x86 ISA、stack instructions、memory accesses、branch/control-flow patterns 等，并记录 register/memory state 是否偏离预期（来源：正文，Section 3.3.1）。

作者排除已知会导致系统不稳定的 documented bits 和 write-once-after-boot bits，以减少无意义 crash。测试既包括单次 bit flip，也包括持续翻转 all bits 或 individual bits（来源：正文，Section 3.3.1）。

#### 3.3.2 Results

在 Zen 4 AMD EPYC 9124、microcode `0xa101148`、host Linux 6.11.0、guest Linux 6.10.0、QEMU 9.0.92 环境中，templating 发现 MSR `0xC0011029` 的一个 undocumented core-scoped bit，其 transition 会在 sibling SEV-SNP guest 的 stack-centric snippets 中反复造成 architectural deviations。现象表现为 wrong returns，指向 stack pointer corruption；当 sibling idle 或 guest 避免 stack-modifying instructions 时，该效应消失（来源：正文，Section 3.3.2）。

作者在 Zen 1、Zen+、Zen 2、Zen 3、Zen 3+、Zen 4、Zen 5 的多款 CPU 上确认 stack engine synchronization issue；其中支持 SEV 的平台可用于 StackWarp exploitation，包括 AMD EPYC 9124 和 AMD Ryzen 9 9950X 等（来源：Table 1）。

## 4. Root Cause Analysis

### 4.1 Deterministic Shift and Freeze-Release Model

作者将 StackWarp 归因于 Zen stack engine 的 frontend bug。MSR `0xC0011029` 的 per-core control transition 会导致 victim `rsp` 发生 repeatable、attacker-chosen shift。若 bit 从 `0→1` 造成某方向 corruption，反向 `1→0` 会产生相同 magnitude、相反 sign 的 corruption（来源：正文，Section 4.1；Appendix B）。

freeze-release model 是：stack engine enabled 时维护 hidden running delta `∆`；如果在 stack instructions 已 decode 但未 retire 时 disable stack engine，这些指令的 memory updates 会 commit，但 architectural `rsp` update 被 withheld；之后 re-enable 时，累积的 `∆` 一次性 release，使 `rsp' = rsp ± ∆`（来源：正文，Section 4.1）。

### 4.2 Instruction-Level Evidence via Performance Counters

为验证 stack-manipulating instructions 没有正确 update stack pointer，作者关闭 µop cache 并用 performance counters 统计 issued µops from decoder 和 retired µops。结果显示，bit 19 切换会显著改变 stack instructions 与 explicit `rsp` arithmetic 的 µop 数量：例如 `push REG` / `pop REG` 从 1 µop 变为 2 µops，`call+ret` 从 5 变为 11；而 `sub rbp, IMM8`、`sub rdi, IMM8` 等非 stack / 非 `rsp` arithmetic 保持 1 µop 不变（来源：Table 2）。

这一结果支持 MSR bit 控制的是 stack engine，而不是 general decode failure 或 generic register optimization。explicit `mov rsp, REG`、`add rsp, IMM8`、`sub rsp, IMM8` 的 µop 行为也与 stack-engine sync µop 模型一致（来源：Table 2；正文，Section 4.2）。

### 4.3 Cross-Hyperthread Control from a Per-Core MSR

MSR `0xC0011029` 的相关 control 是 per-core 的。若 sibling logical thread idle，effect 消失；若 sibling 在 victim 执行 stack instructions 时 flip bit，victim `rsp` 根据模型 shift。作者据此确认存在 cross-hyperthread control path，即 shared core frontend 中的 enable state 没有在 logical threads 间正确同步（来源：正文，Section 4.3）。

### 4.4 Bounds and Accumulation of ∆

`|∆|` 受两个因素限制：stack engine hidden delta 的最大值，以及 transition 时 decode 但尚未 retire 的 stack-modifying instructions 数量。在 AMD EPYC 9124 上，作者使用 `push` / `pop` sequences 测得 single-shot `|∆|` 最高 640 B，双向均可；由于 stack pointer alignment 为 8 B，作者推测 theoretical maximum shift 约 1016 B，但实际受 speculation window 中 in-flight stack operations 数量限制（来源：正文，Section 4.4）。

fences 和 explicit `rsp` arithmetic 会引入 backend synchronization，从而限制 `|∆|`；但攻击者可通过 multiple injections 扩展 effective shift。作者指出多个小而精确的 shifts 往往比单个大 shift 更易实现，也足以支撑后续 exploits（来源：正文，Section 4.4；Table 2）。

### 4.5 Rejecting Alternative Hypotheses

作者排除了三类替代解释。第一，不是 instruction skipping：测试中 `push` 的 non-zero values 均写入 memory，说明 memory side effect 发生，只是 `rsp` update 丢失。第二，不是 generic decode failure：µop count 只在 stack instructions 和 explicit `rsp` arithmetic 上变化，unrelated GPR arithmetic 稳定。第三，不是 generic register optimization：`rbp` 和其他 GPR 没有 hidden-delta 行为（来源：正文，Section 4.5；Table 2）。

## 5. Attack Primitives

### 5.1 Attack Flow

StackWarp attack 在共享 physical core 的两个 sibling logical threads 上进行：`Csev` 是 victim vCPU，`Ca` 是 attacker host thread。profiling phase 生成并 freeze 攻击者选择的 `∆`；injection phase 将该 `∆` release 到 victim，使 guest `rsp` 确定性 shift（来源：Figure 2；正文，Section 5.1）。

#### 5.1.1 Profiling Phase: Generate and Verify ∆

profiling phase 中 victim 暂停，attacker 在两个 sibling cores 上运行 host code。在 `Csev` 上执行 fenced `push` 或 `pop` sequence 来累积 hidden offset；同时 `Ca` 上通过 `wrmsr` disable stack engine。如果 transition 命中 decode-but-not-retired window，memory updates commit 而 architectural `rsp` update 被 withheld，`∆` 被 freeze。`push` 产生 negative sign，`pop` 产生 positive sign；absolute value 取决于具体 `push` / `pop` 数量（来源：正文，Section 5.1.1；Figure 2a）。

作者在 host 上本地验证 freeze：若 sequence 后 `rsp` 未变化，则说明期望 `∆` 已成功 freeze；否则 restore `rsp`、re-enable stack engine 并重试。该过程 deterministic，完成时间为 tens of thousands of cycles（来源：正文，Section 5.1.1）。

#### 5.1.2 Injection Phase: Inject ∆ into the Victim

injection phase 中，攻击者将 victim 调度到 `Csev` 的目标 snippet，并由 `Ca` re-enable stack engine 来 release `∆`。目标是在 VM-entry 加载 guest state 之后、下一条 retirement 之前执行 `wrmsr`，使 guest 在下一条 instruction 观察到 `rsp ← rsp ± ∆`（来源：Figure 2b；正文，Section 5.1.2）。

为降低 jitter，作者固定 core frequency，在 `Ca` 上 pin userspace thread 保持 P0 active state，使用 IPI 触发 `wrmsr` routine，调用 `wbinvd` 扩大 context-switch timing window，并通过 warm-up function 将相关 code path 带入 cache。该流程也支持 multi-shot injections（来源：正文，Section 5.1.2）。

### 5.2 Control-Flow Primitives

作者提出两个 control-flow primitives。C1 是 Frame Rewind：在 `ret` 前将 `rsp` 移到 earlier stack frame 的 return address，使函数返回到更早 call site，从而跳过 epilogue 或整段函数，而不改变其他 architectural state。Figure 3 展示了从深层 `func_E` 返回时直接跳到 `func_C` / `func_B` / `func_A` 的效果（来源：Figure 3；正文，Section 5.2）。

C1 还可实现 return-value tunneling。示例中 `strcmp` mismatch 返回 non-zero；若在 `__strcmp_avx2` 返回前将 `rsp` rewind 一个 frame，可跳过 `check_password` 中把 `strcmp == 0` 转为 boolean 的 wrapper，让 non-zero `RAX` 被外层 `authenticate_user` 当作 C boolean true，从而绕过 password check（来源：Listing 1；正文，Section 5.2）。

C2 是 Stack Pivot to Attacker-controlled Data：若 victim stack 上存在 attacker-influenced buffer，可在 `ret` 前将 `rsp` 移到该 buffer，使 return address 来自 attacker-controlled data，从而进行 ROP-style arbitrary code execution。与传统 overflow 不同，该方式不需要改写 memory，只改变 stack pointer（来源：正文，Section 5.2）。

### 5.3 Data-Flow Primitives

作者还提出两个 data-flow primitives。D1 是 Balanced Two-shot Manipulation within a Frame：通过两次小 `∆` shift，在一个 window 内临时改变 stack slot 的读写位置，然后恢复 stack balance。这可用于 targeted corruption，例如绕过 stack canary：先 shift `rsp` 让输入覆盖 original return address，再在 canary check 后恢复 `rsp`，使 canary check 通过但 return address 已改变（来源：Figure 4；正文，Section 5.3）。

D2 是 Drop Writes / Read Stale：较大的 `|∆|` 可让本应写入当前 frame 的 store 落到 unused stack region，后续恢复 `rsp` 后，程序读取 stale 或 uninitialized value。Appendix C 的 toy example 展示了把 password pointer store 移出 intended stack slot，使之后 `correct == NULL` 的检查可能误判成功（来源：正文，Section 5.3；Listing 5）。

### 5.4 Evaluation

作者比较三种 timing 方法：single-stepping via VM exits 精度最高；controlled-channel attack 通过 unmap target 附近 code page 进行 coarse synchronization；在前两者不可用时可使用 coarse-grained timing with retries。Section 5.4 主要使用 single-stepping 展示 fault injection 稳定性（来源：正文，Section 5.4）。

在 AMD EPYC 9124 上，每次 injection 的 profiling phase 少于 100,000 CPU cycles；attack phase 中 `Ca` 上 4000 到 10000 iterations 的 padding range 可可靠影响 guest VM state，评估中使用 7000 iterations。100 次 trials 中，92 次通过 single-stepping 成功注入 faults，3 次通过 multi-stepping 成功，均在当前 guest code page 内；4 次 shift 发生在 host `rsp` 上且无影响；没有 host 或 guest crash（来源：正文，Section 5.4）。

对 attack primitives 的评估中，C1 的 `strcmp` bypass 在 50 次中成功 44 次，成功率 88%；D2 toy example 中两次 shift 使 password pointer 指向 `NULL`，50 次中成功 45 次，成功率 90%。失败尝试导致 segmentation fault，但不 destabilize guest VM 或 host，因此可 retry（来源：正文，Section 5.4）。

## 6. Case Studies

### 6.1 RSA Key Recovery

第一个 case study 使用 StackWarp 对 Intel IPP RSA-CRT implementation 发起 Bellcore attack。RSA-CRT 将签名计算拆为 `S1 = x^d mod p` 和 `S2 = x^d mod q`，若只 corrupt 一个 CRT branch，而另一个保持正确，攻击者可通过 `q = gcd(S - Ŝ, N)` 分解 modulus 并恢复 private key（来源：正文，Section 6.1）。

威胁模型中，victim 是 SEV-SNP guest 中提供 signing API 的 VM，private key 对攻击者不可见。攻击者只需同一消息被签名两次，不需要选择或知道数据，也不依赖 side channel。攻击流程是先收集 correct signature `S`，再在计算 `S1` 时用 StackWarp shift stack 产生 faulty signature `Ŝ`（来源：正文，Section 6.1）。

实验中，作者对 Intel IPP RSA-CRT 使用 blind fault injection：在随机选择的 1111 single-steps 后给 `rsp` 加 `+0x18`。100 次 trials 中，49 次产生 usable faulty signature，51 次为 segmentation fault 或无 observable effect；没有 VM 或 host crash。每个 faulty signature 都可完整恢复 RSA private key，因此在获得 faulty signature 后 effective key-recovery success rate 为 100%，每次 attempt 平均低于 0.1 s，成功后 key recovery 立即完成，约 0.1 s（来源：正文，Section 6.1）。

### 6.2 OpenSSH

第二个 case study 使用 Frame Rewind 绕过 OpenSSH 8.9p1 password authentication，使攻击者无需知道密码即可登录 AMD SEV-SNP protected VM。目标函数是 `sys_auth_passwd`，其返回 0 表示失败，非 0 在 C boolean context 中表示成功（来源：Listing 2；正文，Section 6.2）。

攻击者在 `shadow_pw` 函数末尾、最后一次 stack access 与 final `ret` 之间执行 StackWarp，将 stack pointer shift 到 `sys_auth_passwd` 的 frame。作者指出 32 B 的 `RSP` modification 足够使 `shadow_pw` 直接返回到 `sys_auth_passwd` 的 caller；由于 `shadow_pw` 返回 non-zero，该值被解释为 authentication success，从而 bypass password check（来源：正文，Section 6.2）。

实验环境为 AMD EPYC 9124 上的 AMD SEV-SNP protected VM，OpenSSH 8.9p1，host Linux kernel 6.11.0。作者使用 page-fault sequences 和 PMCs 定位 target page，再 single-step 到 target instruction。10 次 attempts 中成功 70%，每次完成时间在 8 seconds 内；其他 attempts 因 PMC occasional inaccuracies 导致 pattern mismatch，server 拒绝密码。没有尝试 crash 系统，预期约 2 次 attempts 后成功（来源：正文，Section 6.2）。

### 6.3 Privilege Escalation with sudo

第三个 case study 操作 Linux `getuid` system call 的 return value，使 `sudo` 误认为调用者是 root，从而 privilege escalation。该攻击不直接改 control flow，而是针对 Linux low-level syscall handler stack frame 中的数据流（来源：正文，Section 6.3）。

攻击利用 sudo 的逻辑：若 `getuid()` 返回 0，sudo 认为当前用户为 root，不再要求凭据。作者在 syscall handler 返回用户态前，通过两次 StackWarp shift 操作恢复 user register state 的 stack sequence：在 `pop rax` 前注入 `-8` offset，并在下一 single step 恢复 stack balance，使 `rax` 被填为之前恢复的 register value，在 sudo 目标场景中该值为 0。随后 `getuid` 在 user mode 中返回 0，`sudo -i` 可获得 root shell（来源：正文，Section 6.3）。

定位目标点时，作者结合 single-stepping、controlled channel 和 performance counter fingerprints。Listing 3 显示 sudo 中连续的 `getuid`、`geteuid`、`getgid`、`getegid` assignment 具有相似 pattern；作者用 Retired Instruction 和 Retired Far Control Transfers performance counter events 跟踪 syscall/sysret，并通过 controlled channel 识别目标 pattern（来源：Listing 3；正文，Section 6.3）。

实验环境为 AMD EPYC 9124 上的 AMD SEV-SNP protected VM，host Linux kernel 6.11.0，guest Linux kernel 6.10.0，sudo 1.9.9。攻击 20 次中成功 16 次，每次在 8 seconds 内完成；没有 host 或 VM crash，因此攻击者可重复尝试直到成功（来源：正文，Section 6.3）。

### 6.4 Ring 0 Code Execution

第四个 case study 展示通过 kernel stack pivot 实现 guest kernel ring 0 code execution。作者假设攻击者已在 VM 内获得 unprivileged code execution，并可像已有工作那样 break KASLR；攻击不依赖 Linux kernel vulnerability 或特定 kernel version（来源：正文，Section 6.4）。

攻击思路类似 classical ROP，但不通过 overflow 改写 return address，而是在 `ret` 前直接用 StackWarp 将 stack pointer 移到 attacker-controlled stack data。为把 attacker-controlled bytes 放到 kernel stack，作者检查 Linux syscalls，选择 `select` syscall：其 kernel implementation 使用默认 256 B stack buffer，包含 6 个 file descriptor sets，其中 3 个 attacker-controlled；每个 set 最大 40 B，因此攻击者可将 120 B payload data 分散放入 3 个 input sets。为达到 40 B sets，user process 需拥有超过 320 file descriptors，作者通过 `fcntl` 复制 stdin 512 次实现（来源：正文，Section 6.4）。

在 `select` syscall 返回用户态前，攻击者将 `rsp` shift 到保存 payload 的 kernel stack buffer；该 offset 在 compiled kernel 中固定，可 offline probe。payload 被构造成 classical ROP chain，调用 guest kernel function `kernel_halt`，作者观察到 kernel guest halt（来源：正文，Section 6.4）。

实验在 AMD Ryzen 7 PRO 7840U 上进行，10/10 runs 全部成功且无失败。作者据此认为 StackWarp 可将 VM 内 unprivileged attacker 提升到 guest kernel ring 0，并 arbitrary take over VM（来源：正文，Section 6.4）。

## 7. Mitigations

### 7.1 Hardware and Microcode and Fixes

作者认为根本修复应在 firmware 或 hardware 中阻止 StackWarp 使用相关 MSR：一是移除 software write access to bit 19 of MSR `0xC0011029`；二是在每次 context switch 时清除 stack-engine delta，即使 stack engine disabled。由于该 bit undocumented，作者认为不会造成 ABI breakage，并且可借鉴 CacheWarp mitigation 中阻止修改特定 MSR bit 的 microcode update（来源：正文，Section 7.1）。

更保守的方案是为该 MSR bit 增加 lock bit，由 UEFI 配置并 lock；只有 lock bit 设置后才允许启动 SEV-SNP guest。作者认为这些 mitigations 没有 performance overhead（来源：正文，Section 7.1）。

### 7.2 Hypervisor

AMD 有一个 SEV feature 叫 SMT protection，可在 SEV-SNP VM 运行时强制 sibling thread idle。该状态写入 VMSA 并包含在 attestation report 中，SEV-SNP user 可验证是否启用。理论上 SMT protection 可缓解 StackWarp，因为攻击者必须在 sibling thread 上执行 MSR write；但作者指出 upstream Linux KVM hypervisor 尚未支持该 feature，因此未能测试（来源：正文，Section 7.2）。

### 7.3 Guest Software

guest software 无法阻止 stack-pointer fault，但可以尝试把 exploitation 转化为 crash。AMD Shadow Stack / CET 可比较 normal stack 与 hardware shadow copy 中的 return address，mismatch 时 raise exception，因此能阻止利用 StackWarp 改 control flow 的技术，例如 Section 6.4 的 ROP chain；但对 data-flow manipulation，例如 Section 5.3 和 Section 6.3，无效（来源：正文，Section 7.3）。

另一种 heuristic 是 compiler pass 随机插入 frame-pointer checks，检查 stack pointer 与 base pointer 的差距是否超过当前函数预期范围。作者认为这类似 undervolting mitigation 中的思路，但是否对 stack-based attacks 实用仍需 future work（来源：正文，Section 7.3）。

## 8. Discussion

### 8.1 Intel TDX

作者将 Section 3 的 core-scoped MSR analysis 方法应用到 Intel TDX，在 Intel Xeon Gold 6526Y 上测试是否存在 StackWarp analogue。结果未观察到对 TD architectural state 的 cross-hyperthread effects（来源：正文，Section 8.1）。

测试中确实观察到一些 faults 和 system crashes，例如通过 `IA32_EFER` 禁用 `syscall` instruction 会导致 crash，但这些行为需要 privileged MSR access，作者认为不具备类似 StackWarp 的 security relevance；关键是没有发现 unexpected architectural state effects on hyperthread（来源：正文，Section 8.1）。

### 8.2 Control Registers

作者还测试了 control registers，如 CR0 / XCR0。SEV-SNP VM 的 guest control registers 存储在受 integrity checks 保护的 VMSA 中。作者尝试修改 host XCR0 来禁用 x87、AVX 等 ISA extensions，但未影响 guest XCR0，VM 正常运行（来源：正文，Section 8.2）。

### 8.3 Related Work

作者将 StackWarp 与三类相关工作比较。第一类是 hardware-related integrity attacks on AMD SEV，如 CacheWarp。CacheWarp 通过 `invd` 回滚 dirty cache lines，使 guest 使用 stale memory；StackWarp 不接触 cache state，而是通过 MSR write 直接 shift guest stack pointer，并且影响 CacheWarp 已修复的 Zen 5（来源：正文，Section 8.3）。

第二类是 software-related integrity attacks，如 Heckler 和 WeSee / Ahoi attacks，它们依赖 malicious interrupts 或 forged #VC handling 来改变 guest architectural state。StackWarp 不需要 interrupt 或 VM exit，sibling core 写 undocumented MSR bit 即可立即改变 victim stack pointer，且没有 guest-visible event（来源：正文，Section 8.3）。

第三类是 SEV side-channel attacks，包括 page-table remapping、encryption oracles、fault oracles 和 Prime+Probe。作者强调 StackWarp 不依赖 secret-dependent memory access，不能通过 constant-time programming 防御。并且 concurrent work 研究 stack engine side channels，也识别了同一 MSR bit，但其方向是 side-channel / mitigation；与 StackWarp 的 integrity attack 互补（来源：正文，Section 8.3）。

## 9. Conclusion

论文总结称，StackWarp 是一个 frontend-based stack synchronization vulnerability，可完全破坏 AMD SEV-SNP VM 的 integrity。作者通过 undocumented MSR bit templating 发现 stack corruptions，root-cause analysis 表明攻击者可在 sibling logical core 上确定性 shift victim stack pointer（来源：正文，Section 9）。

通过 StackWarp，作者实现 RSA key recovery、OpenSSH authentication bypass、sudo privilege escalation，以及 kernel-level ROP chain / full system compromise。结论是：在受影响硬件上启用 SMT 会削弱甚至破坏 SEV-SNP integrity guarantees；短期应禁用 SMT 或使用 SMT protection，长期需要 microcode / hardware fix（来源：正文，Section 9）。

## Appendix A. Crashing MSR Bits

附录 A 记录了 discovery 过程中导致 crash 但作者未找到可利用性的 MSR bits。`0xC0011092` 和 `0xC0011093` 在 Zen 3 / Zen 4 上部分 documented 为 L3 cache controller configuration registers，反复翻转 `0xC0011092` bit 1 会触发 Machine Check Error，翻转 `0xC0011093` bit 24 也会触发 MCE，并报告 L1 cache parity check error（来源：Appendix A）。

另一个 undocumented `0xC0011097` 被 Oxide 引用为 L3 XI complex interface 相关；bit 15 只允许 set 一次。一旦 set，hypervisor 无法 launch new SEV-SNP VM；若已有 VM 运行，shutdown 会 timeout，CPU disables PSP，hypervisor 无法 resume VM 或 launch new one。作者未找到这些行为的 exploitable use（来源：Appendix A）。

## Appendix B. Stack Pointer Analysis

附录 B 用 Listing 4 的程序分析 bit 19 of MSR `0xC0011029` 的方向性。程序执行 8 次带 `mfence` 的 `push`。设置 bit `0→1` 会产生 negative offset，即 missed increments of `rsp`；重置 `1→0` 产生相同 magnitude 的 positive offset。若使用 `pop` sequence，signs invert（来源：Appendix B；Listing 4）。

## Appendix C. Toy Example of Dropping Write

附录 C 给出 Drop-write primitive 的 toy example。函数从 `pw->pw_passwd` 读取 password pointer 并存入 local variable `correct`；如果 `getuid() == 0`、`correct == NULL` 或 `correct[0] == '\0'`，函数返回 success。攻击者可在 assignment 前 shift `rsp`，使 store miss intended stack slot；恢复 `rsp` 后，后续 check 可能读到 stale / uninitialized `correct == NULL`，从而错误授予 access（来源：Appendix C；Listing 5）。