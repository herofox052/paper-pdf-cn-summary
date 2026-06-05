## 总体概括

这篇论文属于 human-AI collaboration / explainable AI (XAI) 在 cybersecurity 决策中的实证研究，聚焦 malicious domain blocking (MDB) 这个高风险任务。作者想回答的是：对有 cybersecurity domain knowledge 的用户来说，XAI 的 feature contribution explanations 是否真的能提升 trust、performance、task load 和 usability。核心方法是一个 between-subjects study：139 名 DKUs 被随机分到 AI-only 与 XAI 两组，在 12 个 URL 分类任务中使用带/不带 Integrated Gradients (IG) 解释的 dashboard。主要结果是，XAI 没有提升 performance，也没有改变 task load，但降低了 attitudinal trust 和 perceived usability；同时，两组都表现出明显的 behavioral over-reliance，对 AI 错误分类时尤其难以纠正。(来源：Abstract; Section 4.1, 4.2; Section 5)

## 1. Introduction

作者指出，cybersecurity 任务复杂度上升而人手不足，因而常把 AI 作为辅助工具；但在高风险场景里，透明性和可解释性是否真能带来更好的 human-AI collaboration 仍不清楚。论文以 Lee and See 的 trust in automation 框架为基础，把 attitudinal trust、behavioral reliance、task load、performance 和 usability 放在同一研究框架里，并明确提出四个研究问题：XAI 是否影响 trust/reliance、performance、task load 和 usability。(来源：Section 1)

## 2. Related Work

### 2.1 Malicious Domain Blocking

这一节说明 malicious domains 对用户安全和隐私的威胁，以及仅靠技术检测难以应对不断变化的攻击策略。作者强调，MDB 这类任务需要 human expertise 与 AI 结合，而 XAI 的选择又必须兼顾 faithful explanation 和 cybersecurity 风险，不能把敏感机制暴露给攻击者；因此像 IG、LRP 这类直接利用模型权重和梯度的方法更适合这类场景。(来源：Section 2.1)

### 2.2 Explanations in Human-AI Decision-Making

这一节回顾了 XAI 对 trust、performance、task load、usability 的混合证据：有的研究报告 explanations 能提高 joint performance 或 calibration，也有研究发现它们往往只增加理解感，却不一定提升真实表现，甚至会增加 cognitive burden。作者据此强调，不能只看 proxy task 或单一主观量表，而应同时区分 attitudinal trust 与 behavioral reliance，并在真实任务中做 context-specific evaluation。(来源：Section 2.2)

## 3. Use Case Selection and Technical Prototype for MDB Task

作者先从一篇 AI in cybersecurity 文献综述中筛出 9 个可实现透明/非透明版本的 use case，再请 cybersecurity experts 按 relevance 和 criticality 评估，最终选定 malicious domain blocking。技术原型使用一个 shallow neural network (SNN) 做 URL malicious/benign 分类，输入特征包括 special character count、number of name servers 等；解释部分用 IG，通过 Captum 生成，dashboard 用 Python backend + React frontend 实现。(来源：Section 3)

## 4. Method

### 4.1 Procedure

实验是 between-subjects design，独立变量是 AI-only vs XAI。每名参与者要对 12 个 URL 做 allow/block 判断，两个条件都能看到 AI classification，只有 XAI 组额外看到 IG explanation；dashboard 还包含 data component 和 decision buttons，流程如 Figure 1，界面如 Figure 2。(来源：Section 4.1; Figure 1; Figure 2)

每轮任务都记录 decision、mental effort 和 decision time，并据此计算 correctness 和 reliance。量表方面，作者用 TiA 19-item scale、RSME、NASA-RTLX（去掉 physical demand）、SUS，XAI 组还额外填 ESS；任务顺序随机化。(来源：Section 4.1)

### 4.2 Participants

样本通过 Prolific 招募，pre-screening 共 750 人，220 人进入 main study，最终得到 139 份完整样本：AI-only 67 人，XAI 72 人。(来源：Section 4.2)

参与者需满足至少 2 年 cybersecurity 经验、当前至少部分从事相关工作、并通过一个基础知识题和注意力检查。最终样本里，53 人自报有 cybersecurity role，86 人表示 cybersecurity 是其工作的一部分；多数角色属于 IT management/support、executive/leadership、cybersecurity、software development 等技术岗位。教育与 AI familiarity 分布见 Appendix A / Table 5：例如 55 人“extremely familiar”，67 人“very familiar”，合计 122/139。(来源：Section 4.2; Table 1; Appendix A, Table 5)

## 5. Results

### 5.1 Observing Attitudinal Trust and Behavioural Reliance

在 trust/reliance 上，MANOVA 显示条件有显著多变量效应，F(2, 136)=3.70, p=.027；AI-only 组的 TiA 高于 XAI 组，分别为 M=71.18 vs 67.04，而 reliance 基本没有差别，9.75 vs 9.69 decisions。(来源：Section 5.1)

进一步的回归显示，TiA 与 SUS、task load 中的 performance 维度、AI familiarity 显著正相关；cybersecurity experience 本身并不显著。模型解释了约 48% 的 TiA 方差，R2=.56, adj.R2=.48。(来源：Table 2)

### 5.2 The Effects of Engagement and Reliance on Performance

performance 方面，MANOVA 没有发现条件对 decision time + correctness 的显著影响，F(2, 136)=1.30, p=.276。单变量检验也显示 correctness 无显著差异：AI-only 平均 7.78/12，XAI 平均 7.42/12。(来源：Section 5.2)

decision time 上，两组平均分别为 37.50 秒和 35.88 秒，条件效应不显著；但随 task repetition 推进，XAI 组下降更快，Appendix B 的 mixed model 给出条件×位置交互 β=-1.22, p=.023。(来源：Section 5.2; Appendix B, Table 6)

更关键的是，AI 是否判对强烈影响人的正确性：当 AI 正确时，参与者平均 83.19% 的决策正确；当 AI 错误时，这一比例只有 23.38%。Table 3 和 Table 4 也表明，human correctness 与 AI correctness、reliance 之间关系很强，而 XAI 本身并没有把人从错误 AI 决策里“拉回来”。(来源：Section 5.2; Table 3; Table 4)

### 5.3 Interrelations Among Trust, Task Load, and Usability

task load 的 MANOVA 没有显著条件效应，F(6, 132)=1.92, p=.082；Appendix C 的各子维度均未达显著，但 XAI 组在 effort、mental demand、frustration 上略高，perceived performance 略低。(来源：Section 5.3; Appendix C, Table 7)

usability 方面，AI-only 组显著高于 XAI 组：SUS 为 76.53 vs 70.24，t(137)=2.30，d=0.38。(来源：Section 5.3)

相关分析（Figure 6）显示，TiA 与 SUS 强正相关 r=.62；SUS 与 frustration 强负相关 r=-.59；self-perceived performance 与 TiA、SUS 分别正相关 r=.42 和 r=.38，而 performance 与 frustration 负相关 r=-.44。XAI 组对解释本身的满意度较高，Figure 5 显示 accuracy、completeness、detail、ease of understanding、usefulness 等维度的均值大多接近 4/5。(来源：Figure 5; Figure 6; Section 5.3)

### 5.4 Decision Strategies and Domain Knowledge Verification

定性结果显示，XAI 组并不是简单“照单全收”解释，而是常把解释当作 starting point，再结合自己的 indicators 和 raw data 做 sanity check。常见策略包括 feature-based reasoning、heuristic reasoning、causal explanation & decision justification，以及 protective blocking；少数人明确表示不信任或几乎不使用解释。(来源：Section 5.4; Appendix E, Table 8)

Table 8 里的高频 code 包括 causal explanation & decision justification (44)、consider AI explanations (41)、feature-based reasoning (29)、heuristic reasoning (25)、own indicators for decision (21)；只有少数样本明确“trust AI explanations”(3) 或 little use (3)。(来源：Appendix E, Table 8)

## 6. Discussion

### 6.1 Research Implications

作者认为，XAI 组 trust 更低，可能是因为解释暴露了 DKUs 自己判断与 AI 证据之间更多 discrepancy，从而引发 mistrust；这说明 explanations 不一定提升 trust，反而可能在 expert users 中放大分歧。更重要的是，attitudinal trust 和 behavioral reliance 在这里出现了明显脱钩：人们口头上更不信，但实际行为仍然大量依赖 AI。(来源：Section 6.1)

讨论还指出，AI familiarity、domain knowledge 和 usability 对 trust 的解释力很强；这意味着在高风险 cybersecurity 场景里，个人因素和使用体验并不是次要变量，而是决定 trust calibration 的核心因素。(来源：Section 6.1; Table 2)

### 6.2 Design Implications for XAI

在设计上，作者认为 MDB 这类任务里应优先防止高风险错误，而不是单纯追求解释的“可读性”。他们建议采用更保守的 decision boundaries，必要时把 borderline cases 更倾向于判成低风险类别，同时考虑 cognitive forcing functions 或 evaluative AI，而不是只靠 feature attribution explanations。(来源：Section 6.2)

作者还提出，未来的 XAI 设计应更贴合 practitioners 的真实 decision-making style，例如考虑 decision trees 或 example-based explanations，而不是默认 IG 一定合适。对 under-trust 场景，则应通过提升 perceived performance、usability 和用户对系统的掌控感来支撑 trust。(来源：Section 6.2)

## 7. Limitations

论文承认几个限制：只评估了 IG 和 MDB 这一种任务，因而不能直接外推到其他 XAI 方法或更复杂的协作任务；URL 也可能有参与者曾经见过；虽然作者通过 pre-screening 和定性分析筛选 DKUs，但无法在在线实验里完全验证每个人对 MDB 的真实专门性。(来源：Section 7)

## 8. Conclusion

结论很直接：在这项 cybersecurity 高风险决策任务里，XAI 没有提升 performance，也没有增加 task load，但降低了 trust 和 usability；而且两组都对错误 AI 推荐表现出明显 over-reliance。作者因此认为，当前 feature contribution explanations 在知识型 cybersecurity 决策中未必有效，需要更 context-sensitive 的解释策略。(来源：Section 8)

## Ethical Considerations

作者说明研究已通过 IRB，并遵循心理学与 ICT 伦理原则。风险控制包括 informed consent、可退出和删除数据、只收集非识别性人口统计信息、结果只做聚合报告，以及避免披露可能被恶意利用的敏感安全细节。(来源：Ethical Considerations)

## Open Science

研究已在 OSF 预注册，包含 hypotheses、analysis plan 和 power analysis；prototype 代码存放在 Zenodo，R scripts 和匿名化处理后的数据存放在 OSF。作者还说明，free-text responses 和更细的 demographic 信息因隐私原因不公开，但可经伦理审查后申请获取。(来源：Open Science)

## Appendix A: Participants Characteristics

Appendix A 给出了样本的教育背景和 AI familiarity 分布：Computer Science 108、Engineering 36、Mathematics 35、Business & Economics 28、Social Sciences 9、Psychology 4、Other 7；AI familiarity 方面，Extremely familiar 55、Very familiar 67、Moderately familiar 15、Slightly familiar 2。(来源：Appendix A, Table 5)

## Appendix B: Linear mixed-effects regression of condition and task repetition on average decision time

Appendix B 报告了 decision time 的 mixed-effects regression：Condition [XAI] 不显著，但 Position 显著为负，且 Condition × Position 交互显著，说明 XAI 组随任务推进的减速更快。(来源：Appendix B, Table 6)

## Appendix C: Wilcoxon rank-sum test results for task load and mental effort across conditions

Appendix C 显示 task load 各维度在 AI-only 与 XAI 间均无显著差异；但从均值看，XAI 组在 Effort、Mental Demand、Temporal Demand、Frustration 上略高，Performance 略低。(来源：Appendix C, Table 7)

## Appendix D: Pearson correlation matrix for trust in automation (TiA), perceived usability, and task load measures

Appendix D 的 Figure 6 系统化展示了 TiA、SUS 与 NASA-RTLX 子维度之间的相关结构，支持正文里“trust、usability、performance 同向、frustration 反向”的解释。(来源：Appendix D, Figure 6)

## Appendix E: Code Book for Qualitative Analysis

Appendix E 的 codebook 说明了 XAI 组的决策策略分类：参与者既会看 AI explanations，也会回到自己的 indicators、raw data 和经验启发式来判断；少量样本明确信任 AI 或几乎不使用解释。这个附录是正文定性结论的证据基础。(来源：Appendix E, Table 8)