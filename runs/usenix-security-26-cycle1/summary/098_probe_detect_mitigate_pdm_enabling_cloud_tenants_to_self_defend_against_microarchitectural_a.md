## 总体概括

这篇文章的大致领域是云环境中的 microarchitectural attacks 防御，重点关注 cloud tenants 在无法访问 host-level resources、hardware performance counters (HPCs) 或 provider-side controls 的情况下，如何自助检测和缓解 cache side-channel attacks 与 Spectre-type transient execution attacks。

它要解决的问题是：现有检测方案通常依赖 cloud provider 才能访问的 HPCs、系统进程或 hypervisor/kernel 机制，而现有缓解方案如 fencing、page-table modification、in-memory encryption 若长期启用会带来较高性能开销。作者提出的 PROBE+DETECT+MITIGATE (PDM) 让 tenant 通过自身可访问资源完成防御。

研究动机是：PRIME+PROBE、Spectre 等 patched-yet-active threats 在云中仍然现实存在；tenant 对此缺少可见性和控制能力，可能降低 provider 部署补丁的压力。PDM 的核心思想是反用攻击者常用的 probing 技术：通过主动探测 victim memory space 中与 secret 相关的地址，观察异常 cache hits/misses，再只在检测到攻击时触发 obfuscation 或 in-memory encryption，从而避免常态化高开销。

重要成果包括：PDM 在本地 testbed 上达到 fast classifier ≥99.72% TPR、≤0.13% FPR，在 AWS Fargate 上达到 ≥98.63% TPR、≤0.83% FPR；slow classifier 基本将 FPR 压到 0 或接近 0（来源：Table 2）。它能在约 7ms 内触发 mitigation，使 Spectre variants 在测试中泄露 0 bytes（来源：Table 8），并在 SPEC CPU 2017 上将如 600.perlbench 的 overhead 从无 inference switch 的 9.5% 降至 2.47%（来源：Table 3）。

## 1. Introduction

作者首先指出，microarchitectural attacks 可通过共享 cache 或不安全硬件优化泄露 co-resident tenants 的密码、密钥等敏感信息。云 tenant 通常无法访问 HPCs、host processes 或 page-table/hypervisor 控制，因此很多已有 detection/mitigation 方案对 tenant 不可用；dedicated instances 或 dedicated L1/L2 cache 要么成本高，要么防护有限，serverless 场景如 AWS Fargate 也更难依赖传统隔离方式。

论文的主要观点如 Figure 1 所示：已有方案在 tenant 侧的 detection 不可行、mitigation 常态化启用太贵，而 PDM 通过 tenant-accessible probing 获得间接可见性，并用 detection 结果选择性触发 mitigation（来源：Figure 1）。作者列出的挑战包括：Spectre 等不涉及 eviction 的攻击、避免 source code modification 或 binary instrumentation、处理 victim/co-resident noise、以及在 ML detection 与 binary-level mitigation 中平衡 accuracy、delay 和 overhead。

## 2. Preliminaries

### 2.1 Microarchitectural Attacks

作者回顾两类主要攻击。Cache side-channel attacks 通过测量 memory access latency 推断 victim 是否访问某些 cache lines；FLUSH+RELOAD、FLUSH+FLUSH 使用 `clflush`，EVICT+RELOAD 和 PRIME+PROBE 通过构造 congruent addresses 或 cache set priming 进行 eviction，而 RELOAD+REFRESH 利用 replacement policy 改变 L1/L2 状态。Transient execution attacks 则利用 branch/memory misprediction 产生 transient execution，其 architectural effects 回滚但 cache 等 microarchitectural effects 保留，典型包括 Spectre-PHT、BTB、RSB、STL 等。

### 2.2 Threat Model

威胁模型假设 attacker 是普通 cloud tenant，与 victim co-resident 在同一 physical host，能共享 CPU、memory 和 LLC，但只能执行 unprivileged code，不能访问 privileged instructions、HPCs 或 host-level data。论文还假设云环境天然 noisy，真实数据泄露速率有限，例如 real-world Spectre-PHT 可为 41B/s，cross-VM FLUSH+RELOAD 和 PRIME+PROBE 往往需要数秒或数分钟（来源：正文，Section 2.2）。

PDM 的覆盖范围由 Table 1 给出：fully covered 包括 eviction-based cache attacks、non-inclusive cache eviction-based attacks、replacement-policy cache attacks、Spectre-type data leakage；partially covered 包括非 secrecy 目的的 Spectre misuse 和 Memory DoS；MDS、L1TF、Rowhammer、TLB、Port Contention 等不改变 victim cache occupancy state 的攻击不在范围内（来源：Table 1）。作者还统计过去十年四大安全会议的 169 篇 microarchitectural attack papers，发现 28% 针对 Spectre、37% 针对 cache-based side-channels，用来说明 PDM 覆盖常见攻击的较大部分（来源：正文，Section 2.2）。

## 3. Methodology

PDM 包含三个组件：probing、detection、mitigation。整体结构见 Figure 2：probing 监控 victim memory space 并采集 cache hit/miss 特征；detection 通过 injection、detection engine 和 noise handling 组织 multivariate time series 并做 two-stage detection；mitigation 在检测到攻击后触发 cache obfuscation 或 in-memory encryption（来源：Figure 2）。

### 3.1 Probing

PDM 设计了四种 probing schemes（来源：Figure 3）。Scheme 1: Access+Reload 先 access 某地址，再等待，再 reload 并测量时间；若 reload 变慢，说明可能发生 eviction，适合检测 FLUSH+RELOAD、FLUSH+FLUSH、PRIME+PROBE 等 eviction-based cache attacks。

Scheme 2: Flush+Reload 用于检测不依赖 eviction 的 transient execution attacks。它先 flush 目标地址，等待，再 reload；如果 reload 很快，说明等待窗口内出现了 unexpected cache hit，可能由 Spectre speculative access 引起。

Scheme 3 将 Scheme 1 与 Scheme 2 交替执行，可同时覆盖 cache misses 和 unexpected cache hits。Scheme 3+ 进一步在 wait interval 内 multiplex 多个地址，以 4KiB stride 避免 prefetching，可用单个 probing thread 覆盖最高 512KiB probing range（来源：Figure 3；正文，Section 3.1）。

### 3.2 Detection

#### 3.2.1 Injection

PDM 分两步注入 victim process。第一步是 address extraction：对 cache side-channel leak sites，作者依赖自动 cache side-channel vulnerability detectors 来定位 secret-dependent memory access instructions；对 transient execution attacks，则用 Intel Pin-based DBI 与 libdft-based DTA 跟踪 secret propagation。该过程 offline 执行，地址以 binary/shared library offsets 保存以抵抗 ASLR。

第二步是 code injection：PDM 被编译为 shared library，加载后用 constructor 创建新 thread，并 pin 到 victim 同一 core。若 victim 从启动时加载，可用 `LD_PRELOAD`；若是运行中的进程，可用 `ptrace` 找到 `__libc_dlopen_mode` 并触发 `dlopen`。这样 PDM 与 victim 共享同一 address space，可访问 dynamic addresses，同时避免持续 DBI 的高开销。

#### 3.2.2 Detection Engine

Detection engine 将 Access+Reload、Flush+Reload 产生的多个 cache hierarchy counter 组织成 multivariate time series，包括 L1 Hit、L3 Hit、Miss、BigMiss 等，其中 BigMiss 指超过 450 cycles 的访问延迟（来源：Figure 4；正文，Section 3.2.2）。特征经过 moving average、moving standard deviation 和 RobustScaler，再输入 transformer-based classifier；模型用 Optuna 调参，并通过 ONNX Runtime 在线执行。

Inference switch 用于避免持续 ML inference：当所有 Access+Reload probes 都是 L1 hits 且所有 Flush+Reload probes 都是 L3 misses 时，认为 secret 未被异常访问或驱逐，不触发 classifier；否则触发 fast model（来源：Figure 4）。Two-stage detection 中，fast classifier 优先低 false negative，尽早触发 non-disruptive mitigation；slow classifier 优先低 false positive，用于确认攻击或撤销误报 mitigation。

#### 3.2.3 Noise Handling

Victim noise 来自 victim 自身正常访问 secret，会增加 cache hits 并扰乱检测。PDM 用额外 probing thread 监控 victim 访问 secret 的相关 code offsets，并根据 victim access frequency 动态调整 Flush/Reload wait interval（来源：Figure 4）。

Co-resident noise 来自同 host 或同 LLC 的其他 workloads，通常增加 cache misses。PDM 用类似 PRIME+PROBE 的方式抽样不同 L3 cache sets，估计系统 cache-intensive load，并把这些 features 加入 multivariate time series；同时根据 noise intensity 调整 Access/Reload wait interval。

### 3.3 Mitigation

对 cache side-channel attacks，PDM 使用两阶段 obfuscation：普通 probing 本身已经会制造干扰访问模式；检测到攻击后，PDM 对 under-attack addresses 所在 pages 更激进地 prefetch，从而增加 attacker 观察到的噪声并降低密钥恢复能力。

对 transient execution attacks，PDM 采用 tenant-level in-memory encryption。检测到攻击后，它用 cryptographically secure pseudorandom mask 对受影响地址的 memory content 做 XOR masking，并通过 trampoline 在合法 reads/writes 时 on-the-fly decrypt/encrypt（来源：Figure 5）。实现上，PDM 用 `mprotect(PROT_NONE)` 让 secret pages 的合法访问触发 `SIGSEGV`，handler 为 faulting instruction 构建 trampoline，并把 secret access 重定向到 encrypted shadow copy。Spectre speculative access 不会触发 architectural signal handler，因此攻击者只能拿到 ciphertext，不能触发 decryption logic。

对 confirmed attacks，PDM 建议 tenant 采取更强响应，如 workload migration 和通知 cloud provider。由于主流云通常不支持 tenant-initiated live migration，作者建议可用 CRIU 等 user-space checkpoint/restore 工具；文中提到 CRIU 迁移含 11 tasks 的 container 约需 3.5 秒，因此前述短期 mitigation 用于覆盖过渡时间（来源：正文，Section 3.3）。

## 4. Evaluation

### 4.1 Evaluation Environment

实验回答三个问题：detection accuracy/overhead 与现有方案比较、mitigation effectiveness/overhead 与现有方案比较、以及对 victim noise、co-resident noise、evasive attacks 的 robustness。Testbed 使用 Intel Xeon Gold 5120 Skylake，19.25MB L3 cache、14 slices、每 core 1MB L2 cache；real cloud 使用 Amazon EKS on AWS Fargate，PDM container 配置为 1 vCPU 和 1GB memory，且 Fargate 已启用所需的 `CAP_SYS_PTRACE`（来源：正文，Section 4.1）。

攻击包括 FLUSH+RELOAD、FLUSH+FLUSH、PRIME+PROBE，以及 Spectre-PHT、BTB、STL、RSB。Victim applications 包括 OpenSSL AES T-table、Libgcrypt RSA、Nginx、Redis、OpenSSH。训练数据每个环境只训练一次，训练 2 小时，随机执行攻击并变化 attack speed、victim workload 和 co-resident noises；后续在线评估不 retrain 或 retune（来源：正文，Section 4.1）。

### 4.2 Parameters Evaluation

Figure 6 显示 wait interval、batch size、probing range 对 lead time、accuracy 和 overhead 的影响。较长 wait interval 会增加 lead time；batch size 到 8 前 lead time 略降，之后因 probes 增多而上升；probing range 到接近 512KiB 前对 lead time 影响很小，这来自 Scheme 3+ multiplexing（来源：Figure 6）。作者指出 lead time 低于 17ms 足以完全消除测试中的 leakage（来源：Figure 6；正文，Section 4.2）。

Accuracy 方面，wait interval 在 0.1ms 到 0.8ms 时 TPR 接近 100%、FPR 接近 0%；batch size 小于 8 时接近 100% TPR 和 0% FPR；probing range 小于 256KiB 时也接近 100% TPR 和 0% FPR（来源：Figure 6）。最终实验采用 average wait interval 0.3ms、batch size 8、probing range 8KiB，特殊场景可扩展到 512KiB（来源：正文，Section 4.2）。

### 4.3 Detection Evaluation

#### 4.3.1 Accuracy

在 testbed 中，PDM 对 AES/OpenSSL 的 F+R、F+F、P+P，RSA/Libgcrypt 的 F+R、P+P，以及 Spectre-PHT/BTB/RSB/STL 均有效。Fast classifier 的 TPR 至少 99.72%、FPR 至多 0.13%；slow classifier 的 FPR 对多数攻击为 0，Spectre-PHT 为 0.003%（来源：Table 2a）。

在 AWS Fargate 中，PDM 对 F+R/F+F 与 Spectre variants 仍保持较高准确率：fast classifier 最低 TPR 为 Spectre-BTB 的 98.63%，最高 FPR 为 F+R/LibGDK 的 0.83%；slow classifier 对大多数攻击 FPR 为 0，F+R/LibGDK 为 0.09%（来源：Table 2b）。作者还在 12 小时 attack-free dataset 上观察到 0.02% FPR；fast classifier 每秒约 100 次 inference，意味着约每 50 秒只会在 8KiB addresses 中某一地址发生一次 false positive（来源：正文，Section 4.3.1）。

#### 4.3.2 Overhead

Response time overhead 在真实应用和 SPEC CPU 2017 上总体较低。对 SQLite，使用额外 vCPU 可将 3.3% overhead 降至 0.48%，而 inference switch 在不增加 vCPU 成本的情况下将其降至 0.37%（来源：Table 3；正文，Section 4.3.2）。SPEC CPU 2017 中，600.perlbench 的 overhead 从无 switch 的 9.5% 降至有 switch 的 2.47%（来源：Table 3）。

CPU/memory consumption 方面，对于 tainted bytes 小于 8KiB 的应用，PDM 在启用 inference switch 后 CPU overhead 低于 0.4%，memory overhead 低于 43.21MiB（来源：Table 4）。Per-component 分析显示，probing 与 noise-handling threads 在这些应用中 CPU 消耗低于 0.1%，ML inference 占 PDM CPU 和 memory consumption 的 95% 以上，因此 inference switch 是降低开销的关键（来源：Table 5）。

#### 4.3.3 Comparison with Existing Works

与 CacheShield 相比，PDM 在 normal workload 下准确率相近；CacheShield 在 idle workload 中 TPR 只有 15.64%，而 PDM 为 100%，因为 idle victim 缺少 cache misses 供 CacheShield 匹配 signature（来源：Table 6a）。在 co-resident stress workers 场景中，PDM 与 CacheShield 结果相近；PDM CPU usage ≤3.7%，CacheShield ≤5%，两者 lead time 均 ≤7ms（来源：Table 6b；正文，Section 4.3.3）。

与 Cho et al. 相比，在无其他应用时两者大多高准确，但 Cho et al. 对 FLUSH+FLUSH 的 TPR 只有 46.3%，因为该攻击几乎不产生 cache misses（来源：Table 7a）。在 benign applications 并行时，Cho et al. 将 SPEC CPU 2017 的 602.gcc 和 600.perlbench 误判为攻击，FPR 分别为 68.2% 和 48.7%；PDM 对应 FPR 为 0.71% 和 0.24%（来源：Table 7b）。Appendix B 进一步显示 cache-intensive benign processes 可能比攻击产生更高 HPC miss counts，例如 602.gcc 的 L1 Miss 为 134,244,625，而 FLUSH+RELOAD 为 5,195,358（来源：Table 11）。

### 4.4 Mitigation Evaluation

#### 4.4.1 Cache Side-Channel Attacks

PDM 在 OpenSSL AES T-table 和 Libgcrypt RSA 上评估 FLUSH+RELOAD 与 PRIME+PROBE mitigation。无 PDM 时攻击可用 0% bit error rate 恢复 key；Stage 1 probing-only mitigation 将 bit error rate 提高到 32% 到 37%；Stage 2 intense obfuscation 将 bit error rate 提高到 46% 到 51%，基本消除可用 leakage（来源：Table 8a）。

#### 4.4.2 Transient Execution Attacks

对 Spectre variants，PDM 的 in-memory encryption 在 7ms lead time 内触发，测试中 leaked bytes 均为 0。对应原始 leakage rates 为：Spectre-PHT 4420.46 B/s、Spectre-BTB 269.53 B/s、Spectre-STL 272.46 B/s、Spectre-RSB 116.70 B/s（来源：Table 8b）。

#### 4.4.3 Comparison with Existing Work

作者将 PDM 与 Cipherfix 比较 mitigation overhead。Figure 7 使用 attack duty cycle P 展示：PDM 的 detect-and-mitigate 策略在无攻击或低攻击占空比时明显低于 Cipherfix 的常态化开销；No Attack Zone 中 PDM overhead 小于 4%（来源：Figure 7；正文，Section 4.4.3）。Table 9 进一步显示，在 P=0 时，各应用 overhead 低于 3.06%；AES variants overhead 最高，因为 instrumented-to-total memory accesses ratio 最高，约 17%（来源：Table 9）。

### 4.5 Robustness

#### 4.5.1 Impact of Victim Noise

作者用 idle、normal、high 三种 workload 测试 victim noise，其中 normal 使用 100 client processes 按 Poisson distribution λ=0.4 发请求，high 使用 λ=100（来源：正文，Section 4.5.1）。无 workload analysis 时，idle 和 normal 下仍较准确，但 high 下明显退化，例如 O.SSL AES TPR 降至 90%、Nginx FPR 升至 4.6%；启用 workload analysis 后，O.SSL AES high workload TPR 提升到 96.4%，Nginx FPR 降至 0.3%；slow classifier 进一步降低 false positives（来源：Table 10）。

#### 4.5.2 Impact of Co-resident Noise

Figure 8 比较 host-level、container-level cgroups isolation 和 VM-level KVM isolation 下的 co-resident application noise。共享 victim core 时，高噪声 host-level worst case 中，noise handling 将 FPR 从 4.78% 降到 0.89%；应用分布到 all cores 时，worst case FPR 从 2.36% 降到 1.11%，slow classifier 基本保持 near-zero FPR（来源：Figure 8；正文，Section 4.5.2）。

Figure 9 使用 stress-ng 产生 cache、CPU、I/O、memory stressors。Memory stressor 影响最大，因为它会驱逐所有 cache levels；all cores 场景影响较低，因为 contention 主要限于 L3。即使在 memory stressor high all-cores 场景，noise handling 也将 FPR 从 2.1% 降至 1.98%，slow classifier 仍保持 near-zero FPR（来源：Figure 9；正文，Section 4.5.2）。

#### 4.5.3 Impact of Evasive Attacks

作者测试 32× 到 1024× slowdown 的 evasive attacks。Figure 10 显示，对 FLUSH+RELOAD，PDM fast classifier 的 TPR 直到 slowdown ≥128 才开始下降；对 Spectre-PHT 则从 ≥32 开始较早下降，因为 Spectre 本身包含 branch predictor mistraining 与 covert exfiltration，速度更慢。Slow classifier 受影响较小，FPR 在所有情况下都 negligible（来源：Figure 10；正文，Section 4.5.3）。

与 baselines 相比，CacheShield 对 FLUSH+RELOAD 的 TPR 在 slowdown ≥32 后下降，Cho et al. 在所有 slowdown 下对 FLUSH+RELOAD evasive setting 的 TPR 为 0%。对 intra-process Spectre 的公平比较中，CacheShield 到 slowdown 64 前接近 100% TPR，之后下降；Cho et al. 在 slowdown 32 时约 70% TPR，之后为 0%（来源：Figure 10；正文，Section 4.5.3）。

## 5. Related Work

作者将现有 detection work 分为 attacker-centric HPC-based monitoring、victim-centric HPC-based monitoring、cloud-oriented detection、probing-based detection、以及 vulnerability detection/binary modification 等。多数已有方案依赖 HPCs 或 provider-level system visibility，因此更适合 provider 识别恶意 tenant，而不是 tenant 自助防御。PDM 的区别是只依赖 tenant-accessible resources，并可与 provider-level defenses 并行使用。

在 mitigation 方面，已有方案包括 offline code analysis 后插入 fences、kernel module 将 secret memory 标为 uncacheable、execute-only memory 等。这些方案要么需要源码/静态分析，要么依赖 host/kernel/hypervisor 权限。PDM 则使用 tenant-level obfuscation、in-memory encryption 和 migration，并通过 detect-and-mitigate 策略降低常态开销。

## 6. Limitations and Discussions

PDM 的主要限制是只覆盖会改变 victim cache occupancy state 的攻击。作者补充测试了 RELOAD+REFRESH，在不 retrain classifier 的情况下 fast classifier TPR 为 91%、slow classifier TPR 为 98.3%，其模式表现为 Access+Reload 和 Flush+Reload 特征中的 L3 hits 增加（来源：正文，Section 6）。

对极慢 evasive attacks，PDM 只能检测到一定 slowdown 水平；作者认为可通过新增 dedicated slow-mode thread 扩大历史窗口来扩展。对 Evasive Spectre，PDM 检测的是 unexpected speculative memory access，而不是仅依赖 cache covert channel，因此即使替换 covert channel，secret-dependent speculative access 仍可能被检测；真正规避需要让 attacker 同步其 speculative loads 与 victim benign accesses，这要求了解 victim binary 和 secret access timing。

对 mask protection，in-memory encryption 的 XOR masks 本身可能成为攻击目标。PDM 通过 AES-based PRNG 在每次 memory write 刷新 mask 来缩短泄露窗口；作者还建议可将 masks 加入 probing range，或从 overly long secret 派生 mask，使 attacker 必须泄露完整 secret 才能推导 key。对 secret annotation，PDM 仍需要用户基于 binary/shared libraries 标注 probing range，这与许多 selective protection 方案类似，可由半自动工具辅助定位 high-entropy memory regions。

## 7. Conclusion

论文提出 PDM，使 cloud tenants 能在不依赖 cloud provider 的情况下，通过 probing 监控 victim memory space、通过 injected thread 和 two-stage ML detection 识别攻击、并在检测到攻击时触发 obfuscation 或 in-memory encryption。实验在本地 testbed 与 AWS Fargate 上验证了 PDM 的 effectiveness、efficiency 和 robustness。作者认为 PDM 可提高 tenants 对 microarchitectural attacks 的意识，推动 providers 更及时部署 vendor patches，并作为 provider-level defenses 的补充保护层。

## Ethical Considerations

作者说明实验只在 controlled testbeds 和 author-owned cloud instances 上进行，遵守 AWS Good Faith Security Research guidelines；公开 artifacts 时只发布 benign detection components 和 sanitized datasets，不发布可复现 exploit 的 attack code 或关键参数。AWS Fargate 实验中排除了 PRIME+PROBE，以避免在 shared LLC 上影响 co-resident tenants（来源：正文，Ethical Considerations）。

## Open Science

作者提供 artifacts 用于复现实验，Zenodo repository 包含 probing/runtime inference source code、trained models、datasets、in-memory encryption source code，以及集成 PDM 的 pre-compiled binaries。数据包括真实应用 normal activities、attack activities、SPEC CPU 2017 natural noises、memory stressors artificial noises 和 slow evasive attacks（来源：正文，Open Science）。

## Appendix A. Implementation of In-memory Encryption

PDM 的 in-memory encryption 约 5,000 行 C code，支持 x86_64 loads、stores、read-modify-write、scalar/vector forms、general-purpose registers、XMM/YMM registers，以及 base-only、RIP-relative、base+index*scale 等 addressing modes（来源：正文，Appendix A）。其安全性依赖于：只有 architectural fault 才会触发 trampoline generation；Spectre adversaries 在 speculative phase 不能调用 signal handler；secret data at rest 始终为 ciphertext，plaintext 只在 CPU registers 中短暂出现。

Appendix A 还解释了为什么 PDM 选择 data-centric protection，而不是 selective fencing：后者需要识别所有可能 transiently expose secrets 的 instructions；PDM 则让程序通过 page fault self-declare secret-accessing instructions。对 stolen instructions，PDM 会重建 direct control-flow transfers，并对 indirect transfers 如 `ret`、`leave`、indirect `jmp/call` 原样 re-emit，以保持控制流正确。

## Appendix B. HPC-based Detection Example

Appendix B 用 Table 11 说明 attacker-centric HPC monitoring 容易误报：cache-intensive benign processes 的 miss counts 可能显著高于攻击进程。例如 602.gcc 的 L1 Miss 为 134,244,625、L2 Miss 为 30,012,712，而 FLUSH+RELOAD 分别为 5,195,358 和 1,030,469；stress-ng -m 的 L1 Miss 为 265,352,019，也远高于多个攻击样本（来源：Table 11）。这支持论文主张：仅靠 HPC 监控 attacker process 会在 memory-intensive benign workloads 下产生高 FPR，而 PDM 的 victim-centric selective probing 更适合 tenant-side detection。