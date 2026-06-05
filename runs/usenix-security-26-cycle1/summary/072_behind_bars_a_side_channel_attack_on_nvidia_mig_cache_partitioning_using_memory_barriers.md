## 总体概括

这篇文章的大致领域是 GPU 微架构安全、cache side-channel attack 与 NVIDIA Multi-Instance GPU (MIG) 隔离机制分析。它要解决的问题是：NVIDIA MIG 虽然将 L2 cache slices、memory controllers、DRAM channels 等资源按实例分区，并被 NVIDIA 文档用于支撑 confidential computing 的隔离叙事，但这种 L2 cache partitioning 是否真的能阻止跨 MIG instance 的 cache side channel。

研究动机是 GPU 多租户和 LLM inference 等高价值 workload 越来越依赖 MIG；如果 MIG 的 cache 隔离存在未公开的跨实例效应，攻击者即使没有共享 cache set、没有 privileged profiler access，也可能泄露 victim 的 workload 行为。作者的核心发现是：memory barriers，即 L2-level membar requests，会跨 MIG instance 产生影响；一个实例中的 MEMBAR.GPU / MEMBAR.SYS 或某些 driver-level GPU activities 会让另一个实例观察到额外 L2 membars，并会增加特定 load instruction `LD.STRONG.GPU` 的执行延迟。

作者基于这一现象提出 `Membar+Load`，一个跨 MIG instance 的 timing-based covert channel / side-channel primitive。攻击者通过并行测量 `LD.STRONG.GPU` latency 来检测 victim 的 kernel launches，进而 fingerprint LLM、估计 LLM prefill/decode duration、推断 input/output token counts，还能攻击 graph processing 和其他 AI workloads。关键结果包括：`Membar+Load` covert channel peak capacity 为 1.57 Kb/s（来源：Figure 7）；20 个 Hugging Face LLM 的 fingerprinting macro F1 为 94.28%（来源：Table 7）；GPT-Neo 1.3B output length 可在 30 到 100 tokens 范围内以 single-token granularity 达到 97.4% accuracy（来源：正文，Section 6.3）；SNAP graph fingerprinting macro F1 为 98.4%（来源：Appendix D）；MoE prompt fingerprinting F1 为 99%（来源：Appendix E）。

## 1. Introduction

作者首先说明 GPU data centers 因 AI、data science 和 HPC 需求增长而需要高利用率，多租户共享 GPU 成为常见方案。但 NVIDIA GPU 的 L2 cache 传统上由所有 compute units 共享，因此会带来性能干扰和 cache timing side-channel attack 风险。

NVIDIA 从 Ampere A100 开始引入 MIG，将单 GPU 切分为多个 isolated instances；Hopper H100 的 second-generation MIG 还被用于 confidential computing，其中 L2 cache 被 partition，并被描述为缓解 cache side channels。本文质疑这一安全假设，重点研究 second-generation MIG 中 supposedly protected L2 cache 是否仍会产生跨实例泄漏。

文章的核心路线是：先通过 NVIDIA Nsight Compute profiler 发现一个实例的 kernel launch、`cudaFree`、`cudaMemcpy`、`cudaMemset`、CUDA context create/destroy 会让另一个实例的 detector kernel 看到额外 L2 membar requests；再发现 `LD.STRONG.GPU` latency 可在不使用 profiler 的情况下检测这些 membars；最后构造 `Membar+Load` 并攻击 LLM inference 与 graph processing。作者称这是第一个能跨 MIG instances 工作的 cache attack method（来源：正文，Section 1）。

作者还披露了 responsible disclosure：2025-06-30 向 NVIDIA 报告，NVIDIA 于 2025-07-25 要求三个月 embargo，并于 2025-10-13 lifted embargo；作者也向 AMD 披露，因为 AMD MI300X 的 Core Partitioned X-celerator (CPX) 与 MIG 类似（来源：正文，Section 1）。

## 2. Background

### 2.1 GPU Architecture and Programming

本节介绍 NVIDIA GPU 的基本结构：GPU 由多个 streaming multiprocessors (SMs) 组成，每个 SM 执行 warp-level SIMT；H100 有 132 SMs（来源：正文，Section 2.1）。GPU 使用 device memory，通常是 HBM，并通过两级 cache hierarchy 降低访存延迟：每个 SM 有 private L1 data/instruction caches，所有 SM 共享 L2 cache。已有研究表明 L1/L2 都是 set-associative，L2 non-inclusive 且按 slices 组织。

CUDA 程序通过 CPU launch kernels，在 GPU 上执行。典型流程包括 `cudaMalloc`、`cudaMemcpy`、kernel execution、结果拷回和 `cudaFree`。GPU context 类似 CPU process，CUDA 程序通常首次调用 CUDA API 时隐式创建 context。NVIDIA GPU 有两层 ISA：PTX 是公开 virtual ISA，SASS 是架构相关 native ISA；本文后续的 `MEMBAR`、`LD.STRONG.GPU` 等均属于 SASS 层面的关键指令。

### 2.2 NVIDIA Multi-Instance GPU

MIG 允许单个 GPU 被 partition 成多个 independent instances；每个 instance 有自己的 SMs、crossbar ports、L2 cache slices、memory controllers 和 DRAM channels。NVIDIA 文档宣称这种 hardware partitioning 可以提供 predictable performance 与 security。根据 GPU 型号，MIG 最多支持 4 或 7 个 instances（来源：正文，Section 2.2）。

H100 引入 second-generation MIG，用于支持 NVIDIA confidential computing (CC)。在 MIG+CC 中，一个 TEE 可以只占用一个 MIG instance，而不是整个 GPU，从而提升资源利用率。作者指出截至论文写作时 NVIDIA 尚未发布 MIG+CC driver，但 MIG+CC 是 NVIDIA CC white paper 中的官方配置之一（来源：正文，Section 2.2）。

### 2.3 GPU Cache Attacks

本节回顾 cache attacks，特别是 Prime+Probe 等 eviction-based attacks。过去 GPU cache attacks 已证明在无 MIG 时可行，但 MIG 启用后 attacker 与 victim 分属不同 instances，不再共享 cache sets，因此传统 eviction-based L2 cache attacks 理论上失效。本文后续 Appendix A 也实验证实多数 GPU activities 不会造成跨实例 L2 cache evictions。

## 3. Goal of Behind Bars

本文目标是检验 MIG L2 partitioning 的实际安全边界：虽然每个 instance 有不同 L2 partition，NVIDIA 声称不同 MIG instances 在 L2 层面互不干扰，并因此缓解 cache attacks；但作者要判断是否仍存在非 eviction 型 cross-instance L2 cache interference。

实验平台是 1× NVIDIA H100 PCIe，L2 cache 为 50 MB、16-way associative，最多 7 个 MIG instances；系统为 Ubuntu 22.04.4，GPU driver 560.35.03，CUDA 12.6，GPU DVFS enabled（来源：Table 1）。作者强调研究 MIG 很重要，因为它既是多租户 GPU 隔离机制，也是 NVIDIA CC 中 hardware-isolated TEE 的基础。

## 4. Characterization of MIG L2 Cache Isolation

本节系统刻画 MIG 中 L2 cache partitioning 的跨实例行为。作者先确认传统跨实例 cache eviction 基本不可行，再寻找其他形式的 L2 interference，最终定位到 membars。

### 4.1 Cross-Instance Cache Interference

作者使用 NVIDIA Nsight Compute 观察 detector kernel 的 L2 cache metrics。实验设置是两个 MIG instances：Ins0 运行 detector，Ins1 运行 stressor。detector 是一个单线程 counter loop kernel，理论上只应产生极少 L2 requests；stressor 包括 user-level LD/ST/ATOM 循环，以及 driver-level activities，如 kernel launch、CUDA memory management APIs、CUDA execution flow/context operations。

结果显示，user-level LD/ST/ATOM 不会造成可观察跨实例影响；但 driver-level activities 会显著增加 detector profiler 记录的 `lts__t_requests`。例如 total L2 requests 从 no stressor 的约 2K 增至 kernel launch 的约 43K、`cudaFree` 的约 39K、`cudaMemset` 的约 35K、`cudaMemcpy` 的约 32K（来源：Figure 2）。进一步分解发现，这些额外 L2 requests 几乎都属于 `lts__t_requests_op_membar`，即 L2 memory barrier requests；kernel launch 约产生 42K L2 membar requests，`cudaFree` 约 38K，`cudaMemset` 约 34K，`cudaMemcpy` 约 31K（来源：Figure 2）。

作者解释 `MEMBAR` 用于强制 memory ordering，支持不同 scope，如 CTA、GPU、SYS；他们还通过 `cuobjdump` 发现 SM 与 VC scope，但后续主要讨论 CTA/GPU/SYS。关键结论是：一个 MIG instance 中的 kernel launch、部分 CUDA memory APIs 和 context create/destroy 会让另一个 MIG instance 的 profiler 观察到额外 L2 membars。

### 4.2 Cross-Instance Membars

为验证 driver-level activities 是否本质上触发 `MEMBAR.GPU` 或 `MEMBAR.SYS`，作者让 stressor kernel 显式循环执行 `MEMBAR.CTA`、`MEMBAR.GPU` 或 `MEMBAR.SYS`，同时在另一 MIG instance 中 profile detector。

结果表明，`MEMBAR.CTA` 不产生跨实例影响；`MEMBAR.SYS` 会增加 system-wide membars，`MEMBAR.GPU` 会增加 GPU-wide membars。例如 512 threads 的 `MEMBAR.SYS` stressor 使 detector 记录约 103K system-wide membars；512 threads 的 `MEMBAR.GPU` stressor 使 detector 记录约 194K GPU-wide membars（来源：Table 2）。线程数从 128 增加到 512 时 membar 数量上升，但到 1024 后基本饱和，说明硬件处理 membars 的资源有限（来源：Table 2）。

作者还测试 membar-generating activities 的参数敏感性：kernel 的 thread count 或 `cudaMemset` buffer size 不会改变 profiled membars，只要 activity frequency 相同；但 activity frequency 会影响 membar density。对 kernel-launch stressor 插入更长 waiting time 后，profiling 到的 membars 减少（来源：Figure 3）。

### 4.3 Membar Detection

本节解决实际攻击可行性问题：profiler 需要 privileged access，在 security-sensitive environments 中通常不可用。因此作者寻找 timing-based detection 方法。

#### 4.3.1 Impact on Load/Store Timing

作者测试一个实例中的 membars 是否影响另一实例中的 LD/ST latency。detector 并行执行大量 LD/ST 并计时，stressor 执行 `MEMBAR.GPU` 或 `MEMBAR.SYS`。结果显示，只有 detector 并行发出大量 LD/ST 时影响明显；约 1K threads 起可观察到，12K threads 时效果更强。LD hit in L2 时影响大于 miss 到 device memory。

当 detector 使用 12K threads 时，`MEMBAR.GPU` stressor 对 LD latency 的提升最高约 3.2%，`MEMBAR.SYS` 最高约 1.7%；ST latency 提升均小于 0.1%（来源：Table 3）。如果 stressor 改为实际 driver-level activities，则 kernel launch、`cudaFree`、`cudaMemcpy`、`cudaMemset` 分别使 LD latency 增加约 0.6%、0.6%、0.5%、0.5%，context create/destroy 小于 0.1%；ST 仍小于 0.1%（来源：Table 4）。kernel launch 间 waiting time 越长，LD latency increase 越小（来源：Figure 4）。

#### 4.3.2 Detecting Membars Using Timing Information

普通 LD 的平均 latency 虽然会变，但单次测量分布重叠，难以稳定检测。作者通过分析 NVIDIA library assembly 发现 `LD.STRONG.GPU` 与 `ST.STRONG.GPU`，推测其提供 stronger ordering guarantees；例如带 ordering qualifiers 的 PTX memory operations 会编译为这些 SASS instructions。

实验显示，`LD.STRONG.GPU` 在 presence/absence of stressor 下 latency 分布更稳定、分离更清晰，而普通 LD 的 500 次样本有明显重叠（来源：Figure 5）。对于 driver-level activities，`LD.STRONG.GPU` latency 增幅与普通 LD 类似：kernel launch 和 `cudaFree` 约 0.7%，`cudaMemcpy` 和 `cudaMemset` 约 0.5%，context create/destroy 小于 0.1%；`ST.STRONG.GPU` 仍小于 0.1%（来源：Table 5）。因此 `LD.STRONG.GPU` 成为后续 covert/side channel 的核心 detector instruction。

#### 4.3.3 Impact on Timing of Other Instructions

作者还测试了 `MEMBAR`、`ATOM` 等 memory-related instructions。它们在 stressor 存在时平均执行时间也会轻微增加，但单次测量不稳定，不能可靠检测跨实例 membars。因此攻击选择 `LD.STRONG.GPU`。

### 4.4 Summary

本节总结了两点：第一，CUDA 程序可通过显式执行 `MEMBAR.GPU` / `MEMBAR.SYS` 或通过 kernel launch、`cudaFree`、`cudaMemset`、`cudaMemcpy`、context create/destroy 等 membar-generating activities 间接触发 L2 membars；第二，一个 MIG instance 中的 membars 可通过 profiler 或 `LD.STRONG.GPU` timing 在另一个 instance 中观察到。这个发现绕开了 MIG 对传统 eviction-based cache attacks 的防护，为新的 cache attack class 提供基础。

## 5. Covert Channel

本节把前述 reverse-engineering 结果转化为跨 MIG instance 的 timing-based covert channel：`Membar+Load`。

### 5.1 Threat Model

covert channel 的 sender 与 receiver 都是 unprivileged users，运行在同一台启用 NVIDIA MIG 的系统上，并被分配到不同 MIG instances。二者只能在各自 instance 中 launch CUDA kernels，可访问 GPU timing information，如 user-level `CLOCK` register。二者不需要共享数据或 CPU hardware resources，可运行在不同 CPU cores 甚至不同 CPUs 上（来源：正文，Section 5.1）。

### 5.2 Membar+Load

`Membar+Load` 的协议是：sender 每个 transmission interval 发送一 bit；发送 “1” 时重复触发 membars，发送 “0” 时 idle。receiver 并行执行大量 `LD.STRONG.GPU` 并测量 latency，长 latency 判为 “1”，短 latency 判为 “0”。实现中 sender 选择通过 repeated CUDA kernel launches 触发 membars，因为 kernel launch 在实际应用中频繁出现，具有 side-channel 攻击潜力。

作者在 H100 平台实现 prototype。Figure 6 展示了发送 “0101010101” 时 receiver 捕获的 raw timing trace，transmission interval 为 10 ms（来源：Figure 6）。评估指标为 channel capacity，计算方式是 raw transmission rate 乘以 `1 - H(e)`，其中 `e` 是 bit error rate。结果显示 channel capacity 峰值为 1.57 Kb/s（来源：Figure 7）。

## 6. Side-Channel Attacks

本节展示 `Membar+Load` 不仅能做 covert channel，还能作为跨 MIG instance side channel。由于常见 GPU 应用很少直接执行 `MEMBAR.GPU` / `MEMBAR.SYS`，且在三类 membar-generating activities 中 kernel launch 最频繁，攻击者主要检测 victim kernel launches。GPT-Neo 1.3B 单次 inference 中 kernel launches 约 19K 次，而 `cudaMemcpy` 为 905 次、`cudaMemset` 为 72 次、`cudaFree` 为 1 次、context create/destroy 为 2 次（来源：Table 6）。

### 6.1 Threat Model

side-channel threat model 与 covert channel 类似：attacker 与 victim 位于不同 MIG instances，victim 执行 LLM inference，attacker 无 privileged access、无 shared data。作者假设 victim 使用固定 batch size，例如 1；他们认为 MIG 更可能用于个人或轻载 inference，因此 batch size 1 是合理场景（来源：正文，Section 6.1）。

### 6.2 LLM Fingerprinting Attack

该攻击目标是识别 victim 使用的 LLM。安全意义包括：不同 LLM 对应不同任务和用途，model identity 可能泄露 inference purpose；攻击者也可根据模型弱点发起 targeted follow-on attacks；在 model-routing systems 中，模型选择本身可能反映用户输入。

攻击方法分两阶段：offline 阶段，attacker 对候选 popular LLMs 收集 `Membar+Load` timing traces 并训练 classifier；online 阶段，记录 victim inference trace 并分类。评估包含 20 个 Hugging Face LLMs，覆盖 encoder-decoder 与 decoder-only models；每个 LLM 收集 300 traces，每条 trace 3 秒，以 0.2 ms 采样得到 15,000 points，再 downsample 5 倍为 3,000 samples；classifier 使用 1D-CNN、CrossEntropyLoss 和 AdamW，并做 5-fold cross-validation（来源：正文，Section 6.2）。

结果显示所有模型 macro F1 为 94.28%，precision 94.42%，recall 94.31%；encoder-decoder F1 为 93.71%，decoder-only F1 为 94.58%（来源：Table 7）。Figure 8 展示 Flan-T5-Base、Llama-3.2 1B、GPT-Neo 1.3B 的 raw timing traces，说明不同模型的 kernel launch patterns 可区分（来源：Figure 8）。

### 6.3 LLM Input/Output Profiling Attack

LLM inference 通常包含 prefill 与 decode 两阶段。prefill 一次处理整个 input sequence 并构建 KV cache，decode 每步生成一个 output token。prefill 计算更重、kernel launches 更稀疏，decode launches 更密集、timing signal 更强；Figure 9 中 GPT-Neo 1.3B 的 full inference trace 与 only-prefill trace 展示了这种差异（来源：Figure 9）。

decode stage duration 与 output token count 相关，因为 decode 逐 token 生成。作者在 GPT-Neo 1.3B 上测试 output lengths 30 到 100 tokens，并用 KDE 设定相邻长度的 decision boundaries。结果显示 output length 可 single-token granularity 区分，accuracy 为 97.4%；Figure 10 展示 30、31、32 tokens 的 decode duration distribution 已明显可分（来源：Figure 10；正文，Section 6.3）。论文还指出平均 1 token 约对应 0.75 English words（来源：正文，Section 6.3）。

prefill stage duration 可用于估计 input prompt length，但难度更大，因为 prefill 一次处理整段输入，timing 对 token count 的变化不如 decode 逐 token 明显。Appendix G 中 GPT-Neo 1.3B 可约以 15 tokens，即约 11 words 的 granularity 达到超过 90% accuracy（来源：Appendix G）。作者进一步指出 input/output token counts 可泄露任务类型，例如 summarization 通常长 input 短 output，而 context-creation 相反（来源：正文，Section 6.3）。

## 7. Discussion

### 7.1 Results with Different GPUs and Drivers

作者还测试 H200、A30、A100 等 MIG-capable GPUs。H200 同样支持 second-generation MIG，结果与 H100 一致：Section 4 的 takeaways 都成立，`Membar+Load` 可作为 covert channel 和 side-channel attack（来源：正文，Section 7.1）。

Ampere A30/A100 的 first-generation MIG 行为不同：一个 instance 中的 `MEMBAR.GPU` / `MEMBAR.SYS` 仍会影响另一个 instance 的 `LD.STRONG.GPU` latency，但 kernel launches 不触发 membars；只有 CUDA memory management APIs 与 context create/destroy 会触发 membars。因此 covert channel 仍可用，但本文基于 kernel launch pattern 的 side-channel attacks 不再适用，除非应用频繁调用 CUDA memory APIs（来源：正文，Section 7.1）。

作者测试 driver versions 560.35.03 到 570.172.08，以及 CUDA 12.0 到 12.8，发现 driver 和 CUDA version 不影响 Hopper 与 Ampere 上的主要发现（来源：正文，Section 7.1）。

### 7.2 Countermeasures

一种防御是引入额外 membars 混淆 timing signal。victim 可在另一个 MIG instance 中运行 secondary workload，随机执行 `MEMBAR.GPU` / `MEMBAR.SYS`；也可以直接在应用中插入这些 membars，但这会显著降低同一 instance 内 load/store 性能（来源：正文，Section 7.2）。

另一种防御是将应用代码合并为更少、更长的 kernels，降低 kernel launch frequency。这样会削弱攻击者从 launch patterns 中提取信息的能力，但工程成本高，尤其是依赖 cuDNN 等 closed-source libraries 且天然使用短 kernels 的应用（来源：正文，Section 7.2）。

### 7.3 Limitations

主要限制是 batch size。input/output length attack 假设 batch size 为 1；如果 batch size 更大，attacker 可能只能观察到一组 output lengths 的 drop-offs，难以把每个 length 映射到具体 prompt。这与其他 LLM side-channel attacks 类似（来源：正文，Section 7.3）。

作者也讨论 noise tolerance：Section 5 和 Section 6 的主要实验默认只有 attacker/victim 或 sender/receiver 在 GPU 上运行；实际中其他 co-running workloads 的 membars 会成为噪声。加入 1 或 2 个 co-running workloads 后，channel capacity 会下降但仍可用。例如 kernel launch frequency 为 1 KHz 时，一个 co-running workload 下最大 capacity 为 1.30 kbps，两个 co-running workloads 下为 0.93 kbps；3 KHz 时分别为 0.97 kbps 和 0.77 kbps（来源：Table 8）。

### 7.4 Related Work

本节比较 GPU side-channel literature。已有工作攻击 L1/L2 cache、functional units、memory components、performance counters、APIs 和 scheduling policies，但大多依赖 attacker/victim 共享资源；MIG 会 partition 这些资源，使传统攻击不再跨 MIG instances 生效。

已有少数跨 MIG attacks 包括 Ampere 上 TLB 未 partition 导致的 CNN fingerprinting，但 NVIDIA 称 Hopper 已缓解 TLB side channel；还有 PCIe bus contention attacks，因为 PCIe 在 MIG instances 间共享，所以仍可能跨 MIG，但它们更容易受其他 PCIe devices 噪声影响，并且通常依赖 victim 频繁 CPU-GPU 数据交换。相比之下，`Membar+Load` 在模型完全驻留 GPU memory 的 DNN inference 中仍可通过 kernel launches 工作（来源：正文，Section 7.4）。

## 8. Conclusion

论文结论是：这是第一个跨 NVIDIA MIG instances 工作的 cache attack。虽然 MIG partition 了 L2 cache，但 membars 这类 L2 operations 仍可跨 partition 影响另一个 instance 中 load operations 的执行时间。作者基于该现象构造 `Membar+Load`，并证明它既可作为 timing-based covert channel，也可作为 side-channel attack primitive，用于检测 victim 的 membar-generating activities 并泄露与这些 activities 相关的敏感信息。

## Ethical Considerations

作者认为主要 stakeholders 包括 GPU vendors、GPU users 和 security researchers。对 vendors，漏洞揭示了当前 hardware isolation mechanism 的设计限制；对 users，攻击可能泄露 LLM model identity、input/output sizes 等隐私信息；对 researchers，工作提供了 GPU partitioning 风险的新理解。

作者说明所有实验都在作者自有、受控机器上进行，未攻击 public clouds 或第三方系统。NVIDIA 未向作者提供 Hopper mitigations 细节，但提到 newer Blackwell GPUs 有 stronger MIG isolation mechanism，可降低该攻击的 signal-to-noise ratio；AMD 内部调查后表示计划发布 security brief，建议客户继续遵循 side-channel 防护最佳实践（来源：Ethical Considerations）。

## Open Science

作者声明 artifacts 永久发布在 Zenodo，包括：membar cross-instance impact characterization 的 source code/compilation scripts，`Membar+Load` covert channel 的 source code/compilation scripts，以及 side-channel attack primitive 的 source code、compilation scripts 和 testing scripts（来源：Open Science）。

## Appendix A. Cross-Instance Cache Eviction

作者验证传统 cross-instance L2 eviction 是否发生。detector 在一个 MIG instance 中为每个 L2 set 构造 eviction set，并使用 Invalidate+Compare 检测 evictions；stressor 在另一个 instance 中执行 Section 4.1 的 user-level 和 driver-level activities。结果是所有 user-level activities 不触发跨实例 L2 evictions；多数 driver-level activities 也不触发，唯一例外是 CUDA context destruction 会触发全 GPU L2 cache flush，导致所有 MIG partitions 中数据被驱逐（来源：Appendix A）。作者认为 context create/destroy 通常只在程序开始/结束发生，较难被实际利用。

## Appendix B. MEMBAR.SM and MEMBAR.VC

作者补充测试 `MEMBAR.SM` 与 `MEMBAR.VC`。`MEMBAR.SM` 类似 `MEMBAR.CTA`，不会影响另一个 instance 的 profiled membars；`MEMBAR.VC` 类似 `MEMBAR.GPU`，会增加 profiling results 中 GPU-wide membars，幅度与 `MEMBAR.GPU` 相同（来源：Appendix B）。

## Appendix C. Observations on LD/ST.STRONG.GPU

作者给出 `LD.STRONG.GPU` / `ST.STRONG.GPU` 的经验观察：使用 `cuda::atomic` 声明的 GPU buffer，其 load/store 会编译为这些 instructions；NVIDIA 的 `__ldcg()` 函数用于 bypass L1 cache load，对应 load operation 也会编译为 `LD.STRONG.GPU`（来源：Appendix C）。

## Appendix D. Attack on Graph Processing Workloads

作者将 `Membar+Load` 扩展到 graph processing。BFS 等 workload 的 kernel launch number 与 execution time 受 graph nodes/edges 和结构影响，因此可 fingerprint input graph。实验使用五个 SNAP social network graphs：feather-lastfm-social、ego-Facebook、musae-twitch、gemsec-Deezer、twitch-gamers；对 BFS timing traces 做 5-fold cross-validation 后，macro F1 为 98.4%，recall 98.5%，precision 98.4%（来源：Appendix D）。

## Appendix E. Attack on Other AI Workloads

作者还讨论其他 AI workloads。对 Mask R-CNN / Fast R-CNN 类 object detection，输入图像中 object count 与空间分布会影响后续 region-based computation，从而改变 kernel launch patterns。作者从 Traffic Camera Object Detection dataset 选 50 张图像，按 object count 分成 light traffic 与 heavy traffic，用 timing traces 训练 binary classifier，F1 为 83%（来源：Figure 11；Appendix E）。

对 MoE models，输入 prompt 会影响 token routing across experts。作者选择 20 个 token 总数相同但 expert routing 不同的 prompts，在 switch-base-8 上收集 `Membar+Load` traces 并训练 classifier，prompt fingerprinting F1 为 99%（来源：Appendix E）。

## Appendix F. LLM Fingerprinting

Appendix F 列出 LLM fingerprinting 使用的 20 个模型，包括 google/flan-t5-large、google/flan-t5-base、meta-llama/Llama-3.2-1B、EleutherAI/gpt-neo-1.3B、EleutherAI/gpt-neo-125M、EleutherAI/pythia-1B、distilgpt2、Helsinki-NLP/opus-mt-en-de、facebook/bart-base、facebook-bart-large、google/pegasus-xsum、google/switch-base-8、microsoft/phi-1_5、Qwen/Qwen3-0.6B、falcon/gemma/opt 等；部分不能默认装入 GPU memory 的模型使用 4-bit 或 8-bit quantized version（来源：Table 9）。Figure 12 展示同一模型在不同 prompts 下的 raw timing traces（来源：Figure 12）。

## Appendix G. LLM Input Profiling Attack

Appendix G 补充 input length profiling。相比 output token count，input token count 的推断更难，因为 prefill stage 一次处理整个 input sequence，长度变化对 timing 的影响更弱且更接近 sublinear。GPT-Neo 1.3B 上，作者只能以约 15 tokens，即约 11 words 的 granularity 区分 input lengths，accuracy 超过 90%（来源：Appendix G）。