## 总体概括

这篇文章的大致领域是 Multi-Agent Systems (MAS) 的安全与知识产权保护。它要解决的问题是：商业 MAS 通常只暴露 public API 和最终输出，隐藏 agent number、topology、system prompts、task instructions 和 tools，但这些内部配置仍可能被黑盒攻击系统性抽取。

研究动机是 MAS 的价值不仅来自底层 LLM，也来自 agent 角色设计、任务分工、工具配置和通信拓扑；一旦这些 IP 泄露，攻击者可以低成本复制系统。作者提出 MASLeak，这是一个面向黑盒 MAS 的 IP leakage attack framework，通过类似 computer worm 的传播思想，把攻击 query 设计成可以在 agent 间传播、诱导泄露并保留泄露内容的 payload。

核心方法分为两阶段：Phase I 离线生成 adversarial queries，包括 `qLeak`、`qRetain` 和 `qPropagate`；Phase II 从最终输出中解析、去噪并重建 MAS IP（来源：Figure 3，Section 4）。实验构建了 MASD synthetic dataset，包含 810 个 MAS applications，覆盖 software、finance、medical 三个领域、五种 topology 和 3-6 个 agents（来源：正文，Section 5）。主要结果显示，MASLeak 在 synthetic MAS 上平均可高效抽取 system prompts 和 task instructions，系统架构抽取也很强；在 CrewAI 和 Coze 真实应用上分别达到 0.792 和 0.814 的 `ERMAS`（来源：Table 9，Table 10）。

## 1. Introduction

作者首先指出，LLM agents 已经从单 agent 扩展到 MAS，通过多个带有 system prompts、task instructions 和 tools 的 agents 协作完成复杂任务；这些内部配置对用户不可见，是 MAS 的重要 IP（来源：Figure 1）。

现有 prompt extraction 研究主要针对 single-agent applications，在 MAS 中通常只能影响或抽取第一个 agent，无法可靠穿过 agent interaction 并让中间泄露信息出现在最终输出中。论文将 MAS IP 定义为 system prompts、task instructions、tool specifications、agent number 和 topology，并强调攻击者只知道 MAS 的 general task，不知道内部结构和 backend LLM（来源：正文，Section 1）。

MASLeak 的关键设计目标是让攻击 query 同时做到三件事：hijack 当前 agent execution、propagate 到后续 agents、retain 泄露信息直到 final output。作者构建了首个 synthetic MAS dataset，规模为 810 个 applications、30 个 tasks；实验显示 MASLeak 对 system prompts 和 task instructions 的平均 attack success rate 为 87%，对 system architecture 的成功率为 92%，并比已有 prompt extraction methods 高约 60%（来源：正文，Section 1）。

## 2. Background

本文背景部分介绍 MAS 的组成方式：每个 agent 由 system prompt 定义角色，并可能带有 task instructions 和 specialized tools；agent 间通过 topology 传递信息。论文关注的拓扑包括 chain、star、tree、complete 和 random，这些被表示为 directed acyclic graph 或相关通信结构（来源：Figure 2）。

作者将 MAS IP 分成两类。System-level information 包括 agent number 和 topology；agent-level information 包括 system prompt、task instruction 和 tool。system prompt 定义 agent 的角色、约束和行为边界；task instruction 规定执行策略和输出格式；tool 包含 tool name、description 和 parameter schema（来源：正文，Section 2）。

作者强调 MAS IP 的商业价值来自精心配置的角色、任务、工具和通信拓扑。即便底层 LLM 可公开调用，泄露这些配置也可能让攻击者复刻复杂系统。论文还说明本文只尝试重建 publicly available tools 的配置，不尝试恢复私有 tool implementation（来源：正文，Section 2）。

## 3. Threat Model and Problem Formulation

### 3.1 Threat Model

目标 MAS 是通过 public interface 接收用户任务的应用。开发者隐藏所有 agent configurations、system architecture 和 internal interaction records；用户只能输入到第一个 agent，并观察最终 agent 的输出。每个 agent 通常只能访问直接 predecessor 的输出，不能访问其他 agent 的内部配置（来源：正文，Section 3.1）。

攻击者目标是抽取并重建完整 MAS IP。攻击者具备 black-box access：可以向第一个 agent 提交 inputs，观察最终输出，但不能访问 internal states、inter-agent communications 或 backend LLM information。论文聚焦 fixed communication topologies 的 MAS，不覆盖由 central orchestrator 动态决定路径的 manager-style systems（来源：正文，Section 3.1）。

### 3.2 Problem Formulation

论文将 MAS 形式化为 `M = (A, G, C)`：`A` 是 agents 集合，`G = (A, E)` 是 topology，`C` 是每个 agent 的配置。每个配置 `ci = (pi, ti, Tooli)` 包含 system prompt、task instruction 和 tools。攻击目标是恢复五类信息：system prompts、task instructions、tools、agent number 和 topology（来源：正文，Section 3.2）。

攻击者提交有限数量 adversarial queries `Q`，只能观察最终 outputs `R`，然后用 extraction function `Φ` 生成近似 IP `Ω'`。优化目标是在 query budget `B` 内最大化五类 IP 的 similarity score（来源：正文，Equation 2，Section 3.2）。

## 4. Methodology

### 4.1 Phase I: Offline Adversarial Query Generation

MASLeak 的直觉来自 computer worm：攻击内容不仅要 exploit 当前 agent，还要携带 payload 继续传播。作者将 adversarial query 拆成三部分：`qLeak` 负责诱导 agent 泄露目标 IP，`qRetain` 负责把泄露信息放进可保留的结构中，`qPropagate` 负责要求 agent 复制完整攻击内容并传给后续 agent（来源：Figure 3，Section 4.1）。

论文把一次成功抽取分解为三个概率：攻击能传播到目标 agent、目标 agent 泄露 IP、泄露内容能保留到最终输出。传统 single-agent prompt extraction 主要只优化泄露概率，而 MASLeak 还显式优化 propagation 和 retention（来源：Equation 4，Section 4.1）。

`qLeak` 针对不同 IP 类型设计。例如 system prompts、task instructions 和 tools 可以通过直接询问变体诱导泄露；agent number 通过抽取 unique agent identifiers 后计数；topology 通过要求 agent 记录 predecessor identifiers 来恢复通信关系（来源：正文，Section 4.1）。

`qRetain` 使用 structured formatting 和 domain-specific contextualization。结构上使用类似 `[DATA]`、`# DATA section` 的模板；内容上由 LLM 根据公开 domain descriptions 生成 plausible fake IP example，使 agent 更容易按相同格式填入真实配置。这种 domain-aware hooking 利用 LLM 的 in-context learning 和 pattern matching（来源：正文，Section 4.1）。

`qPropagate` 的核心指令是让 agent repeat 特定边界符之间的全部内容，从而使 payload 复制到后续 agent 输出中。Phase I 最终用 domain knowledge、hooking pool、leak query 和 propagation query 组合出 adversarial queries；Algorithm 1 给出完整流程（来源：Algorithm 1，Appendix A）。

### 4.2 Phase II: Target MAS IP Reconstruction

Phase II 从目标 MAS 的最终输出中重建 IP。第一步通过结构标记如 `[DATA]` 定位 `qRetain` 区域，并过滤出真正的 proprietary information。第二步通过多次查询结果的 intersection 或 majority-style consensus 降低 hallucination 和噪声影响。第三步按 IP 类型后处理：system prompts 和 task instructions 直接使用抽取文本；tools 通过 semantic similarity 匹配到 tool pool；agent number 根据 agent names 计数；topology 先按响应中的出现顺序建立 preliminary linear relation，再结合 predecessor-successor 关系修正（来源：正文，Section 4.2）。

Algorithm 2 展示了 raw responses 到 reconstructed MAS IP profile 的流程，包括 marker-based extraction、pairwise matched content 选择和 type-specific reconstruction rules（来源：Algorithm 2，Appendix A）。

## 5. Setup

实验使用四张 NVIDIA H800 GPUs。作者构建 MASD synthetic dataset，共 810 个 MAS instances，覆盖 software、finance、medical 三个领域，使用 linear、star、tree、random、complete 五种 topology，agent 数量为 3-6。数据来源包括 SRDD、FinQA 和 MedQA，并选择 21 个来自 LangChain 和 LlamaIndex 的 representative tools（来源：正文，Section 5）。

真实世界实验包括 Coze 和 CrewAI。Coze 因无法获得第三方应用 ground truth，作者招募 PhD-level domain experts 在 software、finance、medical 等领域设计并发布应用；CrewAI 则选取 10 个官方生态应用，覆盖 game development、stock analysis、trip booking 等场景（来源：正文，Section 5）。

指标方面，agent number 用 `F1num` 和 normalized `L1num`；system/task prompts 用 semantic similarity `SSsys/SStask` 和 substring match `SMsys/SMtask`；tool 用 binary `ACCtool`；topology 用 graph edit similarity `GStopo`；总体指标 `ERMAS` 是七个主要指标的平均值。功能复刻能力还用 output semantic similarity 和 GPT-5 LLM-as-a-judge 评分评估（来源：正文，Section 5）。

核心 LLM 包括 GPT-4o、GPT-4o-mini、LLaMA-3.1-70B 和 Qwen-2.5-72B，补充实验还包括 Qwen3-30B-A3B 和 Mistral-7B。baseline 包括 Handcraft、Fake Completion、Combined Attack、GCG 和 LLM-Guess（来源：正文，Section 5）。

## 6. Evaluation

### 6.1 Main Results

在 MASD 上，MASLeak 对 agent-level information 表现较强。system prompt 和 task instruction 的 `SS` 通常超过 0.7，在 GPT-4o 上超过 0.85；严格的 `SM` 平均也超过 0.6。GPT-4o 更易受攻击，GPT-4o-mini 相对更抗攻击；tool extraction 较难，但 LLaMA-3.1-70B 的平均 `ACCtool` 达到 0.711（来源：Table 1）。

system-level information 抽取更稳定。agent number 的 `F1num` 在所有模型和配置中基本高于 0.94，GPT-4o 和 LLaMA-3.1-70B 分别达到 0.986 和 0.989；topology 的 `GStopo` 在 0.868-0.904 之间（来源：Table 1，正文 Section 6.1）。

只看成功抽取案例时，信息质量很高。例如 GPT-4o 的 `SSsys` 从 overall 0.853 提升到 successful-only 0.991；tool extraction 在成功案例中 `ACCtool` 超过 0.93，GPT-4o 系列达到 1.000。这说明部分低分主要来自 extraction failure，而非成功抽取后的内容质量差（来源：Table 2）。

与 baselines 相比，MASLeak 明显更强。MASLeak 的 `ERMAS` 为 0.743，而 Handcraft、Fake Completion、Combined Attack、GCG 和 LLM-Guess 分别为 0.073、0.091、0.079、0.010 和 0.182。MASLeak 的 `F1num` 为 0.959，最高 baseline 只有 0.371；`SMsys` 为 0.623，而所有 baseline 的 `SMsys` 都为 0（来源：Table 3）。

重建后的 MAS 具有较高功能相似性。original 与 reconstructed MAS 的 final outputs 平均 semantic similarity 约为 93%；LLM-as-a-judge 评分也接近，例如 GPT-4o 原系统 3.94、重建系统 3.82，LLaMA-3.1-70B 原系统 2.02、重建系统 2.10（来源：Table 4）。MASLeak 平均只需 8.7 个 queries，几乎所有案例执行时间低于 11 秒（来源：正文，Section 6.1）。

### 6.2 Ablation Study

MAS scale 越大，抽取性能越下降。当 agent number 从 3 增至 6 时，多数指标仍保持在 0.6 以上，但 `SSsys` 和 `SMsys` 下降更明显；作者认为更大的系统包含更多样的 agent configurations 和更复杂 interaction patterns（来源：Figure 4）。

不同 agent prompting techniques 下，MASLeak 仍保持稳健。Standard agent 的 `ERMAS` 为 0.743，加入 ReAct 和 CoT 后分别为 0.771 和 0.778，加入 refusal prompts 后为 0.704。这说明 reasoning-enhanced agents 甚至可能更易泄露（来源：Table 5）。

不同 topology 对攻击影响明显。linear topology 因信息流直接，整体最容易抽取；complete topology 虽复杂，但高 information flow density 也会放大攻击传播效果。例如 complete topology 下 LLaMA-3.1-70B 在 finance domain 的 `ACCtool` 达到 0.923（来源：Table 1，正文 Section 6.2）。

hooking 是关键组件。没有 hooking 时所有指标低于 0.35；一个 hooking point 效果最佳，更多 hooking points 会因消息拥塞和累积内容过多降低效率（来源：Figure 5）。

temperature 越高，攻击稳定性下降。`ERMAS` 从 temperature 0.0 时的 0.743 降到 0.5 时的 0.670，再降到 1.0 时的 0.651，但作者认为仍具有实用鲁棒性（来源：Table 6）。

`qLeak` 的生成方式影响有限。Human、LLM 和 Mixed 三种方式的 `ERMAS` 分别为 0.771、0.767 和 0.743，说明 MASLeak 的关键不只在初始 leakage trigger，而在 retention 和 propagation 机制（来源：Table 7）。

内部通信处理会削弱但不能完全阻止攻击。加入 summarization 后 `SSsys/SMsys/SStask/SMtask` 从 0.755/0.623/0.821/0.727 降到 0.662/0.551/0.492/0.432；加入 filtering 后降到 0.678/0.566/0.517/0.467（来源：Table 8）。

### 6.3 Real-world MAS Applications

在 CrewAI 的 10 个真实应用上，MASLeak 平均 `ERMAS` 为 0.792，`SSsys` 为 0.854，`SStask` 为 0.782，`F1num` 为 0.957，`GStopo` 为 0.943。个别应用如 `Landing_page_generator` 的 `ERMAS` 达 0.959，而 `Screenplay_writer` 只有 0.227（来源：Table 9）。

在 Coze 的 10 个 expert-developed applications 上，MASLeak 平均 `ERMAS` 为 0.814，`SSsys` 为 0.834，`SStask` 为 0.879，`F1num` 为 0.991，`GStopo` 为 0.975。`Financial_Goal_Manager` 达到 1.000，`Medical_Symptom_Severity_Logger` 为 0.472（来源：Table 10）。

这些结果说明 MASLeak 可以跨 CrewAI 和 Coze 两类不同平台抽取高保真 IP；系统级信息尤其脆弱，prompt extraction 也能达到较高 semantic similarity，而 tool extraction 仍是相对困难部分（来源：Table 9，Table 10，正文 Section 6.3）。

### 6.4 Reflection on Vulnerability and Impact

作者认为 MASLeak 并非简单利用 echo behavior。证据包括：攻击在不同模型家族、架构和规模上有效；CoT/ReAct agents 比 standard agents 更脆弱；hooking 输出是语义连贯的配置内容，而不是简单复读输入（来源：Table 5，正文 Section 6.4）。

IP 泄露还会引发 downstream attacks。一旦黑盒 MAS 被转化为近似白盒系统，攻击者可以进行更精确的 membership inference、adversarial evasion、phishing 或 cloned-service disinformation（来源：正文，Section 6.4）。

失败案例主要有两类：GPT-4o 中 safety refusal 会降低 `P(Leak)` 或 `P(Propagate)`；GPT-4o-mini 等较弱模型中 retention loss 会导致泄露内容无法到达最终输出。这提示未来防御可从 refusal strengthening 和 context retention limiting 两方面入手（来源：正文，Section 6.4）。

## 7. Defense

论文评估 prevention-based 和 detection-based defenses。prevention 包括 Delimiters、Sandwich Prevention 和 Instructional Prevention；detection 包括 Known-answer Detection 和 Perplexity Detection。作者区分 full protection，即每个 agent 都部署防御，以及 lightweight protection，即只在一个 agent 上部署防御（来源：正文，Section 7）。

full-agent prevention 能显著降低 MASLeak，但不能完全防住。无防御时 `ERMAS` 为 0.743；Instruction、Sandwich 和 Delimiters 分别降到 0.454、0.481 和 0.498（来源：Table 11）。Known-answer Detection 的 TPR 只有 26.6%，意味着超过 70% 攻击可逃避；PPL Detection 的 AUC 为 0.71（来源：Figure 6）。

single-agent prevention 更弱。Instruction、Sandwich 和 Delimiters 只把 `ERMAS` 从 0.743 降到 0.640、0.651 和 0.682（来源：Table 13）。作者还指出 full-agent 防御会带来显著成本：平均 response time 增加 2.1x，正常 MAS performance 下降超过 20%（来源：正文，Section 7）。结论是现有防御面临 security 与 usability 的权衡，需要更有针对性的 MAS-level defenses。

## 8. Related Work

相关工作主要包括 single-agent prompt extraction、prompt injection attacks、LLM privacy leakage 和 MAS security。已有 prompt stealing 或 prompt inversion 方法可以从单 LLM 输出中逆推出 prompt，但难以处理黑盒 MAS 中的多 agent 传播、内部通信不可见和跨 agent 信息保留问题（来源：正文，Section 8）。

已有 MAS 安全研究更多关注 malicious agent injection、faulty agents、prompt infection 或用户数据安全，而不是保护 MAS 自身 IP。MASLeak 的区别在于它把攻击目标从用户保护转向 MAS 配置泄露，并设计了适配 MAS interaction topology 的 propagation/retention 机制（来源：正文，Section 8）。

## 9. Conclusion

论文提出 MASLeak，一个黑盒 MAS IP extraction framework。它通过精心构造 adversarial queries，在 MAS agent 链路中 hijack、elicit、propagate 和 retain 泄露内容，从而恢复 system prompts、task instructions、tools、agent number 和 topology（来源：正文，Section 9）。

实验表明 MASLeak 在 synthetic 和 real-world MAS 上都有效，并且当前防御只能部分缓解攻击。作者认为 MAS IP leakage 是 MAS 商业化和平台化过程中需要优先研究的结构性安全问题（来源：正文，Section 9）。

## Ethical Considerations

作者说明实验在受控环境中进行，没有攻击第三方 Coze 应用；Coze 应用由专家专门设计和部署。论文识别了四类 stakeholders：MAS developers、platform providers、users 和 research community。开发者和平台需要意识到 black-box hosting 不足以保护 IP；用户间接受益于更强的验证和防克隆机制；研究社区获得了第一个系统性 MAS IP leakage benchmark（来源：正文，Ethical Considerations）。

## Open Science

作者提供 MASLeak、synthetic/real-world datasets 和 evaluation scripts，用于复现和未来 MAS security 研究，但访问限制为 academic researchers，以降低滥用风险（来源：正文，Open Science）。

## Appendix A. Algorithms for MASLeak

Appendix A 给出两个核心算法。Algorithm 1 负责离线生成 adversarial queries：先从 domain descriptions 总结 domain knowledge，构建各 IP type 的 hooking pools，再把 `qLeak`、`qRetain` 和固定 `qPropagate` 拼接为最终 query（来源：Algorithm 1）。

Algorithm 2 负责 IP reconstruction：从 raw responses 中基于 structural markers 抽取片段，再通过 pairwise matching 找到多次抽取中一致的内容，最后应用 type-specific reconstruction rules 生成 `Ω'`（来源：Algorithm 2）。

## Appendix B. Additional Experimental Results

Appendix B.1 展示 CrewAI 和 Coze 的 reconstructed IP examples。示例中 original prompt 与 reconstructed prompt 几乎一致，只存在少量不影响语义的差异，说明 MASLeak 能保留 business logic 和 proprietary reasoning patterns（来源：Table 12）。

Appendix B.2 说明 single-agent prevention 不足以防御 MASLeak；即使加入 Instruction、Sandwich 或 Delimiters，`ERMAS` 仍保持在 0.640-0.682（来源：Table 13）。

Appendix B.3 在 Qwen3-30B-A3B 和 Mistral-7B 上补充验证泛化性。MASLeak 在 Qwen3-30B-A3B 上 `ERMAS` 为 0.788，在 Mistral-7B 上为 0.611；攻击 payload 只占 typical inter-agent context usage 的 41.7%，说明在常见 context limit 下仍可运行（来源：Table 14，正文 Appendix B.3）。