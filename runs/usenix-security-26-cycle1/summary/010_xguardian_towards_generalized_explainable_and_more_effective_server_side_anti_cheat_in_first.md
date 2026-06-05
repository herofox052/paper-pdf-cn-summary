## 总体概括

这篇文章的大致领域是 FPS games 中的 server-side anti-cheat，重点检测 aim-assist cheats，包括 aimbot、triggerbot、wallhack 辅助带来的异常瞄准行为。它要解决的问题是：现有反作弊方法依赖 client-side、真实环境性能不足、跨游戏 generalizability 弱，并且缺乏 explainability，导致人工复核成本高。

作者提出 XGuardian，一个基于 replay files 的 server-side、generalized、explainable aim-assist cheat detection system。它只依赖所有 FPS 游戏都必须具备的 pitch 和 yaw，重构玩家 elimination window 内的 aiming trajectory，并从 2D screen-space trajectory 中提取 velocity、acceleration、angular change 等 temporal features；随后用 GRU-CNN + aggregation + Random Forest 进行 match-level 分类，并用改造后的 SHAP Explainer 解释 elimination-level 与 match-level 决策。

核心实验基于 CS2 真实大规模数据：共 3,069,216 ticks、31,971 elimination windows、2,903 matches、5,486 players，其中 350 个 cheater match-player 实例和 5,136 个 normal player 实例（来源：Table 2）。XGuardian 在 3-fold cross-validation 中平均 accuracy/recall 为 0.884、FPR 为 0.059、precision 为 0.942、F1-score 为 0.904，最高达到 0.907 recall 且 FPR 为 0.041（来源：Table 3）。相比 prior works，它在自有 CS2 数据和 HAWK 数据集上都取得最佳综合效果，并在 HAWK 数据集上相对 HAWK 提升 accuracy 0.125、F1-score 0.106（来源：Table 7）。系统还在 CS:GO、Farlight84、CS2 三个不同游戏/平台/引擎数据上验证 generalizability（来源：Table 8），并能通过 explainability 缩短人工 review 时间（来源：Table 11）。

## 1. Introduction

作者首先说明 FPS 游戏市场规模大、作弊问题严重，aim-assist cheats 是最常见且危害显著的作弊类型。现有方法存在四类限制：L1 client-side dependency 与资源/篡改风险；L2 缺少 large-scale real-world validation；L3 feature 与游戏机制绑定导致 generalizability 差；L4 无法解释模型为何判定作弊，难以支持人工封禁复核。

XGuardian 的设计目标是同时解决这四点：部署在 server side，使用 replay files 进行 asynchronous post-match analysis；只使用 pitch/yaw 构造跨 FPS 通用的 aiming trajectory features；用 GRU-CNN 检测 temporal patterns；并用 SHAP-based Explainer 给出可视化解释。论文声称 XGuardian 是首个在不同 FPS 子类型、不同平台、不同引擎上大规模验证 generalizability 的 explainable server-side anti-cheat system（来源：正文，Section 1）。

## 2. Background

### 2.1 Server-side Anti-cheat

Server-side anti-cheat 在可信服务器基础设施上收集、处理和分析 gameplay data，优势是玩家作弊最终必须反映为 server-authoritative actions。作者认为 replay systems 让 server-side data pipeline 更可行，但现有 server-side 方法仍缺乏 interpretable decision mechanism，且跨游戏 generalizability 不足。

### 2.2 Aim-Assist Cheats in FPS Games

Aim-assist cheats 已从简单 aimbot 演化到 triggerbot、computer-vision-based aimbot，并常与 wallhack 组合。作弊者可调节功能粒度和隐蔽性，因此反作弊不能只识别固定 cheat signature，而应检测作弊在行为层面的 observable impact。

### 2.3 Replay Systems and Replay Files

现代 FPS replay files 会序列化 match state transitions，包含 player inputs、game events、entity states 等 post-match records。XGuardian 使用 replay files 有三个好处：抗 client-side manipulation、避免 real-time overhead、能获得统一 global game state 用于行为重建（来源：正文，Section 2.3）。

### 2.4 SHAP Explainers

SHAP 用 Shapley values 量化 feature contribution。XGuardian 使用 GradientExplainer 解释 deep learning trajectory model，用 TreeExplainer 解释 tree-based match model；positive Shapley value 表示该 feature 推动模型更倾向于 cheating prediction。

## 3. Overview

### 3.1 Threat Model

论文假设攻击者使用 aim-assist cheats 获得不公平优势，但具体 cheat type、configuration、sophistication level 是 black box。系统不依赖作弊实现细节，而是检测其对 observable aiming behavior 的影响，覆盖从 blatant cheating 到 stealthy cheating 的范围。

### 3.2 Workflow

XGuardian workflow 包含四步（来源：Figure 1）：Data Collection 从平台收集 replay files 和人工复核标签；Preprocessing 解析 replay，围绕 elimination events 抽取固定长度 windows 并生成 trajectory features；Inspection 用 INSPECTOR 检测每个玩家是否作弊；Explanation 用 EXPLAINER 输出 feature-level 和 match-level 可解释结果。

## 4. XGuardian

### 4.1 Trajectory Extraction and Feature Design

#### 4.1.1 Dimensions of movement in FPS games

FPS 中玩家视角主要由 pitch 和 yaw 表示，roll 对瞄准和导航通常无关。XGuardian 只使用 pitch/yaw，因为二者是所有 FPS 游戏控制视角方向的基础参数，有利于跨游戏泛化（来源：Figure 2）。

#### 4.1.2 Extraction scope

作者定义 elimination window：以 elimination event tick 为中心，抽取前 m ticks 与后 n ticks。选择 elimination 而不是 firing，是因为 elimination 是游戏关键事件，攻击者难以通过 spam random shots 等方式轻易污染模型输入（来源：Figure 3）。

#### 4.1.3 3D aiming trajectory extraction and 2D mapping

系统把 replay 中的 pitch/yaw 序列映射到 2D screen coordinates。yaw 从 [-180°, 180°] 归一化到屏幕宽度，pitch 从 [-90°, 90°] 归一化到屏幕高度，并反转 Y-axis 以适配屏幕坐标系（来源：Algorithm 1）。Figure 4 展示了 3D game-world aiming trajectory 与 2D monitor-screen trajectory 的对应关系。

#### 4.1.4 Feature construction

直接使用 raw trajectory coordinates 会因空间分布分散而难以学习，因此作者构造与绝对位置弱相关的 temporal features：x/y 方向 instantaneous velocity、x/y 方向 acceleration，以及 velocity direction 的 angular change。它们分别由相邻 tick 的位置变化、速度变化和角度变化计算得到（来源：正文，Section 4.1.4）。

#### 4.1.5 ML-ready data

最终每个 tuple 为 `[t, If, Ie, vx, vy, ax, ay, θ]`，其中 `t` 是 absolute tick，`If` 表示 firing，`Ie` 表示 elimination，其余为 trajectory features。多个 tuples 组成一个 elimination window，作为 XGuardian 输入。

### 4.2 INSPECTOR

INSPECTOR 使用长度为 96 的 elimination window，并用 sliding window 切成子序列；经验选择 sliding window size `w = 6`（来源：Figure 6）。每个子序列进入 stacked GRU + CNN，生成 temporal embedding 和 trajectory classification；同一 match 中多个 elimination predictions 被平均后输入 Random Forest，输出 player-level binary cheating decision（来源：Figure 5）。

### 4.3 EXPLAINER

EXPLAINER 分为 Elimination Trajectory Explainer 和 Match Explainer（来源：Figure 5）。前者解释每个 elimination window 内每个 tick 和 feature 对 cheating prediction 的贡献；后者解释 match-level decision。由于 SHAP 原生不适合 overlapping time-series windows，作者提出 temporal squeezing，把多个 overlapping sliding windows 中同一 tick/feature 的 Shapley values 聚合为 XGuardian values，用于可视化 temporal feature importance（来源：Equation 7）。

## 5. Experiments

### 5.1 Experimental Setups

#### 5.1.1 Dataset Construction

数据来自 5EPlay CS2 平台。平台在每局结束后生成 demos，初步筛选后由人工重新验证标签；标签为 binary cheater/normal player，不区分具体 cheat subtype。作者使用 awpy 解析 CS2 demos，并以 1920×1080 作为归一化与可视化分辨率。数据被随机分为 A/B/C 三个 split：总计 31,971 elimination windows、2,903 matches、5,486 total players（来源：Table 2）。

#### 5.1.2 Training Configurations

GRU-CNN 使用 ModelCheckpoint、ReduceLROnPlateau、EarlyStopping；Adam optimizer、binary crossentropy、batch size 256、最多 500 epochs，并使用 class weight balancing 处理作弊样本不均衡（来源：正文，Section 5.1.2）。

### 5.2 Detection Performance

3-fold cross-validation 显示 XGuardian 在不同 train/validation/test split 组合上表现稳定：平均 accuracy/recall 0.884、FPR 0.059、precision 0.942、F1-score 0.904，标准差约 0.0115 到 0.0200（来源：Table 3）。最佳 split BCA 达到 0.907 accuracy/recall、0.041 FPR、0.959 precision、0.924 F1-score（来源：Table 3）。

### 5.3 Feature Ablation Study

Feature ablation 表明 full feature set 整体最优，accuracy 0.890、FPR 0.060、recall 0.890、precision 0.940、F1-score 0.908；单独或两两组合 velocity、acceleration、angular change 都不能在所有指标上超过完整特征（来源：Table 4）。tick indexing 对性能也重要：使用 raw tick index 的 XGuardian 达到 0.889 accuracy 和 0.907 F1-score，优于去掉 tick index 或 reset index（来源：Table 5）。

### 5.4 INSPECTOR Model and Parameters

#### 5.4.1 Different Elimination Window Sizes

不同 elimination window size 对性能影响较小，最优值与选择值最大差异约 0.4%；作者选择 96 ticks，因为 CS2 average time-to-kill 约 0.5 秒，而 96 ticks 约 1.5 秒，可覆盖 pre-aiming、firing、elimination 行为，同时控制 overhead（来源：Figure 6）。

#### 5.4.2 Different Sliding Window Sizes

不同 sliding window size 对指标有明显影响，实验选择 `w = 6` 作为最优经验参数（来源：Figure 6）。

#### 5.4.3 Different Models in Embedding Generation

作者比较 BiLSTM、Transformer、TCN 与 GRU。Transformer precision 比 GRU 高约 0.2%，但 XGuardian 的 GRU 在其余指标上更好，且 Transformer overhead 更高，因此保留 GRU-based embedding generation（来源：Figure 7）。

#### 5.4.4 Different Models in Trajectory Classification

作者比较 CNN 与 MLP，CNN-based XGuardian 在所有 evaluation metrics 上表现最好（来源：Figure 7）。

#### 5.4.5 Different Input Styles in Elimination Predictions

match prediction 输入使用 raw prediction values 优于 binary 或 binary+original：XGuardian Original 输入达到 0.889 accuracy、0.062 FPR、0.889 recall、0.938 precision、0.907 F1-score（来源：Table 6）。

### 5.5 Comparative Study

在 XGuardian CS2 数据集上，XGuardian 明显优于两个统计 baseline：TH_ACC_A 的 FPR 高达 0.455，TH_HITACC accuracy 为 0.644；XGuardian 达到 0.889 accuracy、0.062 FPR、0.907 F1-score（来源：Table 7）。在 HAWK 数据集上，XGuardian 也优于 HAWK 及其子系统：XGuardian accuracy 0.841、FPR 0.056、F1-score 0.878，而 HAWK 为 accuracy 0.716、FPR 0.112、F1-score 0.772（来源：Table 7）。

### 5.6 Generalizability Study

XGuardian 在不同游戏、子类型、引擎和平台上验证 generalizability：CS:GO/Source/PC 的 HAWK 数据集 accuracy 0.841、F1 0.878；Farlight84/Unreal Engine 4/Mobile accuracy 0.816、F1 0.829；CS2/Source 2/PC accuracy 0.889、F1 0.907（来源：Table 8）。Farlight84 性能下降的原因是其 playback system 记录频率约为 CS2 的一半，trajectory 描述更模糊（来源：正文，Section 5.6）。

### 5.7 Explainability Case Study

作者用专家挑选的 case study 展示解释能力：Case A/C/E 是 blatant cheaters，Case D 是 disguised cheater，Case B 是 normal player（来源：Table 9，Section 5.7）。Elimination-level explanation 能指出异常 tick 和 feature；match-level explanation 能显示 elimination predictions 如何汇总为最终判定。论文特别指出 Case D 只使用 wallhack，但 XGuardian 能通过 pre-positioned crosshair、低运动幅度、非自然等待等 aiming behavior 检测异常（来源：正文，Section 5.7）。

### 5.8 Robustness Under Adversarial Attack

作者构造 adversarial dataset：筛选与 non-cheater feature mean 在 ±10% 内相似的 cheater samples，并由两位专家确认 stealthiness。最终得到 22 个 cheaters、54,816 ticks；XGuardian 检出 18/22，recall 0.818、F1-score 0.900。two-proportion Z-test 和 Fisher’s exact test 显示 recall 下降统计上不显著（p > 0.05）（来源：正文，Section 5.8）。

### 5.9 Overhead

XGuardian 作为 asynchronous post-match system，可在低峰时段分析 replay，不影响 active game servers。整套数据预测 user time 为 28,966.87 秒，2,903 matches 平均 CPU-only prediction time 小于 9.98 秒/场；最大内存低于 8.6 GB。相比 HAWK 每场超过 400 秒，作者称其 prediction time 改善 4,104.31%（来源：Table 10，正文 Section 5.9）。

### 5.10 User Study on EXPLAINER’s Bias

作者邀请 4 名前 CS:GO Overwatch reviewers，使用 6 个 cases 比较有无 XGuardian explanation 的人工复核。结果显示，XGuardian 没有把 false positive cases 的 reviewer decision 引向错误，但能显著减少 review time；低信心 reviewer 原本会花更多时间，而 explanation 可以减少额外耗时（来源：Table 11）。reviewer 均有较高 CS2 skill level 和 2,020 到 3,563 小时 playtime（来源：Table 12）。

## 6. Discussion

作者讨论了三点限制与实用性。第一，虽然部分游戏可能没有 replay system，但只要能提供 temporal pitch/yaw data，就可接入 XGuardian；若游戏不用 pitch-yaw 表示，也可通过替代 aiming trajectory transformation 适配。第二，XGuardian 不能替代人工封禁决策，但可降低人工负担：合作平台 proprietary anti-cheat 经人工复核后 recall 47.5%、FPR 10.1%，而 XGuardian 可把 FPR 降到约 5.9%，对应 false positives 人工复核量减少 1.71×（来源：正文，Section 6；Table 4）。第三，XGuardian 基于 elimination events，无法检测没有击杀的玩家，也无法检测不影响 aiming trajectory 的作弊行为，例如只短暂开 wallhack 或向队友非法报点。

## 7. Related Works

### Statistics-based Detection

统计方法使用 cursor acceleration、target lock duration、hit accuracy、performance-skillfulness inconsistency 等特征，但常依赖 client-side 修改、粗粒度 match-level aggregation，或需要游戏特定数据，因此 real-world effectiveness、generalizability 和 interpretability 不足。

### Behavioral-based Detection

BotScreen 和 HAWK 是相关度最高的 behavioral-based anti-cheat。BotScreen 依赖 client-side/SGX 和单一游戏小规模数据；HAWK 是 server-side SOTA，但使用大量 CS:GO-specific features，难以迁移到 CS2 或其他 FPS，且性能低于 XGuardian（来源：Table 7）。

### Client-side Prevention

BlackMirror 与 Invisibility Cloak 偏向 prevention 而非 detection，分别针对 wallhack 和 computer-vision-based aimbot，但受 hardware requirement、overhead、cheat modality 范围限制。

### Industrial Proprietary Anti-Cheat

VAC、Vanguard、EAC、BattlEye 等工业系统结合 kernel-level driver、signature、blacklist 等机制，但存在隐私、安全、部署开销、闭源不可复现和对新型/混淆 cheats 召回不足等问题。

### Explainable Detection in Other Genres

已有 XAI-driven game cheating detection 主要面向 MMORPG real money trading，或依赖 client-side screenshot anomaly overlays；这些解释方式对 FPS aim-assist detection 泛化有限，也可能带来隐私与绕过风险。

## 8. Conclusion

论文总结 XGuardian 是一个 generalized、explainable、efficient 的 server-side anti-cheat system，用于 FPS games 中 aim-assist cheats detection。它以 pitch/yaw 为通用输入，构造 temporal aiming trajectory features，结合 GRU-CNN、Random Forest 和 SHAP-based explanation，在真实大规模数据和跨游戏实验中达到 state-of-the-art detection performance，并能为人工复核提供可解释证据。

## Ethical Considerations

作者说明 CS2 数据由 5EPlay 提供，经过 de-identification，不包含 personally identifiable information，并符合平台 privacy policy。EXPLAINER 只作为辅助工具，不应单独决定封禁；最终由 trained GMs 独立判断，且玩家保留 appeal 权利。研究通过作者所在机构 Human Research Ethics Committee 审查，reference number 为 EA250702（来源：Ethical Considerations）。

## Open Science

作者开放 XGuardian repository、datasets 和 artifacts，并通过 Zenodo 发布；raw CS2 data 分为 13 个部分公开（来源：Table 13）。