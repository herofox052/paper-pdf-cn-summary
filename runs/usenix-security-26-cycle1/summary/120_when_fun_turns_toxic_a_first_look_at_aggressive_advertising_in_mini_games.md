## 总体概括

这篇文章的大致领域是 mini-game 生态中的广告安全与平台治理。它要解决的问题是：mini-game 开发者虽然使用的是官方 advertising APIs，但可能通过控制广告出现的时机、位置、频率和触发条件，制造 aggressive advertising，破坏用户体验并绕过平台审核。

研究动机来自 mini-game 市场快速增长和广告变现高度依赖。作者指出，这类行为不是传统 malware 或 ad fraud，而是对平台授权能力的滥用：开发者不篡改广告内容或平台基础设施，却利用合法 API 触发强制、误导或无法关闭的广告，从而形成系统性安全风险。

作者的核心方法包括两部分：首先系统分析 9 个支持 mini-game 的平台政策和广告 API，归纳出 4 类 aggressive advertising、14 种具体行为；其次设计静态分析框架 MAAD（Mini-game Aggressive Advertising Detector），面向 Cocos-based mini-games，从代码、资源配置和 UI 语义中恢复广告触发路径，并用规则和文本分类器判断是否 aggressive（来源：Table 1, Table 2, Figure 5）。

重要成果包括：MAAD 在 100 个真实 mini-game、371 个人工标注 Ad-behaviors 上达到总体 94.57% precision 和 83.55% recall；在真实测量中，三大平台的 915 个 ad-enabled mini-games 中有 457 个存在 aggressive advertising，占 49.95%；其中 interruptive advertising 最常见，占 44.48%；开发者还广泛使用动态云控绕过审核，94.09% 的 bypass cases 依赖 dynamic, network-dependent triggers（来源：Table 3, Table 4, 正文 Section 5.3）。

## 1. Introduction

论文首先说明 mini-games 无需下载安装、可在 super-app 内快速启动，已经成为 WeChat、Facebook、QuickGame 等平台的重要生态形态。中国 mini-game 市场在 2024 年约为 55 亿美元，接近上一年两倍，显示该生态正在快速增长（来源：正文，Section 1）。

与 native games 不同，mini-games 主要依赖广告变现。平台提供的 advertisement APIs 允许开发者细粒度控制广告何时、何地、如何出现，这既降低了变现门槛，也形成了可被滥用的 capability surface。Figure 1 展示了 unstoppable advertising：用户关闭广告后，广告又周期性出现，使游戏流程被持续打断（来源：Figure 1）。

作者指出，已有 mini-app 研究多关注系统漏洞、隐私泄露、恶意 mini-app 或 ad fraud，而本文关注的是用户可见的 aggressive advertising：它使用合法平台 API，不一定构成恶意软件，但会绕过审核、操纵用户交互、破坏平台信任。论文贡献包括：第一次系统分析 mini-game aggressive advertising；提出 MAAD 静态检测框架；在三大平台上进行大规模实证测量，发现 49.95% 的 ad-enabled mini-games 存在 aggressive advertising（来源：正文，Section 1）。

## 2. Background

### 2.1 Advertisement in Mini-game

mini-games 运行在 WebGL-based game engines 中，如 Cocos 和 Laya。Figure 2 展示了 mini-game 架构：developer layer 包含 module scripts、config 和 resources；game engine 负责 scripting runtime、resource management、2D/3D rendering、physics interaction；再通过 platform adapter 调用 ads、payments 等平台服务（来源：Figure 2）。

这种 engine-centric 架构使广告逻辑常与渲染、资源、事件系统深度交织，广告触发路径可能跨越脚本、配置文件和资源文件。由于 mini-games 多采用 free-to-play 模式，广告成为核心收入来源；平台官方广告接口让开发者可以轻松嵌入广告并按 impressions 或 clicks 获利，但也带来可滥用空间（来源：正文，Section 2.1）。

### 2.2 Threat Model

攻击者模型是合法 mini-game developer，其目标是通过操纵广告出现的时间、位置和频率增加收入。其能力受限于平台官方 advertising APIs，只能在自己的 mini-game 中调整脚本、布局、时机和触发条件；不能修改广告内容、伪造计费信号或攻破平台基础设施。平台在审核时被假设能访问完整 mini-game package，并可对其进行分析（来源：正文，Section 2.2）。

### 2.3 Platform Policies on Advertising

作者调查了 top 15 mini-app marketplaces，其中 9 个支持 mini-games，并收集其广告政策。两名作者基于包含 “ad” 的条款进行独立标注，将 aggressive advertising 归为 4 类、14 种行为：Interruptive Advertising、Hijacking Advertising、Unstoppable Advertising、Deceptive Advertising（来源：Table 1, Appendix A）。

Table 1 显示，每个平台至少禁止一种 interruptive advertising，说明平台普遍认同广告不应阻碍核心游戏流程；WeChat 和 QuickGame 的限制最全面，而 VK 和 UC 仅明确两类禁止行为，监管覆盖较弱。作者还指出，一些平台政策未覆盖的行为可能已被更高层级法律禁止，例如 deceptive advertising，但缺乏统一行业标准导致平台执行差异明显（来源：Table 1, 正文 Section 2.3）。

### 2.4 Developer Capabilities in Integration

作者从开发者视角分析广告集成流程。开发者先在广告平台创建不同 ad types 的 IDs，再在 mini-game 中选择位置、触发条件和展示逻辑。Figure 3 展示了典型流程：资源加载、用户点击按钮、回调中调用如 `qg.createNativeAd` 的 ad API，然后向远程广告服务器请求并显示广告（来源：Figure 3）。

API 参数灵活性是风险来源。Table 2 比较了 9 个平台对 banner、interstitial、box portal、reward video 的 size、position、refresh frequency 和 customization 支持。多数平台允许 banners 自定义尺寸和位置，这可能导致广告遮挡游戏元素或叠在功能按钮上。作者还发现 VK 的 `can_close=false` 选项尤其危险：随机抽样 50 个包含 banners 的 VK mini-games 后，有 18 个显式设置该参数，占 36%，且省略该参数时默认行为也是 false，导致广告不可关闭（来源：Table 2, 正文 Section 2.4）。

## 3. Detecting Aggressive Advertising

本节提出 MAAD，一个面向 Cocos-based mini-games 的静态分析框架。Cocos 被选为目标，因为它在 mini-game 生态中占比最大且具有代表性。MAAD 的输入是 packaged mini-game，输出是 aggressive Ad-behaviors report（来源：正文 Section 3）。

### 3.1 Challenges & Insights

论文提出三类挑战。第一，engine coupling 使 whole-program analysis 代价过高；作者的 insight 是广告触发逻辑通常集中在少量模块，可通过 module extraction 和 pruning 缩小分析范围（来源：Figure 4）。

第二，用户事件和广告调用链分散在 scripts、config、resources 等多种文件和语言中；作者通过 reverse-engineering Cocos resource parsing，重建 UUID 解码、资源路径和 callback handler 映射，从而恢复跨文件路径（来源：Figure 3, Figure 4）。

第三，aggressive advertising 不能仅靠广告 API 是否可达来判断，还依赖触发条件、用户事件、UI 语义、广告类型和参数。作者定义 Ad-behavior 为五元组：`<User Event, Triggering Condition, User Interface Semantic, Advertisement Type, Call Path>`，用来统一表示控制流、条件和语义上下文（来源：正文，Section 3.1）。

### 3.2 Design Architecture

Figure 5 展示 MAAD 的三阶段工作流。Stage I 对 mini-game package 解包并进行 module-level、function-level、polyfill-level pruning，得到 lightweight code；Stage II 进行 user event reconstruction、triggering condition extraction、UI semantic extraction，并抽取结构化 Ad-behaviors；Stage III 基于平台政策和规则判断是否 aggressive（来源：Figure 5）。

### 3.3 Stage I: Mini-game Code Pruning

Stage I 目标是降低 Cocos engine 代码和无关功能带来的静态分析开销。Module-level dependency pruning 通过引擎模块声明构建 dependency graph，以调用广告 API 的模块为入口保留可达子图。Function-level reachability pruning 从已知广告 API 反向近似查找 callers，保留广告相关执行逻辑。Polyfill-level nesting pruning 移除或重写 ES6+ polyfill 引入的深层嵌套继承逻辑，降低 call graph 构建负担（来源：Figure 4, 正文 Section 3.3）。

### 3.4 Stage II: Ad-Behavior Extraction

Stage II 将轻量代码扩展为 behavior-aware interaction graph。User Event Reconstruction 恢复四类事件入口：button clicking、component state switching、screen touching、object collision。Triggering Condition Extraction 从 AST/IR 中提取 `if/else`、`switch/case` 等谓词，以及 `schedule(a,t)`、`setTimeout(a,t)` 等时间约束。UI Semantic Extraction 记录 clickable component 及其子组件的文本内容和布局位置，以识别诱导性或操纵性 UI（来源：正文，Section 3.4）。

最终，MAAD 从 main entry 到 ad API calls 进行 depth-first search，生成带有 User Event、Triggering Condition、UI Semantic、Advertisement Type、Call Path 的结构化 Ad-behaviors（来源：正文，Section 3.4）。

### 3.5 Stage III: Aggressiveness Detection

Stage III 将 9 个平台政策转化为可执行规则，并结合 Table 2 中的平台参数约束。对于 unstoppable advertising，如果平台没有明确阈值，作者采用更保守的 30-second threshold；该阈值来自 Facebook 和 QuickGame，另有 TikTok 和 Kuaishou 使用 60-second threshold（来源：正文，Section 3.5）。

检测步骤包括：加载 Ad-behavior 中的广告类型、函数参数等关键元素；与政策阈值比较；组合多种条件推断 aggressive category。对于 deceptive advertising，作者还 fine-tune 了 XLM-RoBERTa-base 文本分类器识别 UI Semantic 中的 inducive intent（来源：正文 Section 3.5, Appendix B.2）。

## 4. Evaluation

本节评估 MAAD 的 effectiveness、efficiency 和实际部署能力。

### 4.1 Dataset & Implementation

作者从匿名官方审核部门获得 100 个真实 mini-games，这些样本来自 2023 年 1 月至 12 月的用户投诉并经审核员验证。研究者在真实设备上交互 5 分钟触发广告，使用 dynamic instrumentation 记录 ad APIs 的 runtime logs 和 stack traces，再沿调用路径逆向分析参数流，最终得到 371 个标注 Ad-behaviors，并由 3 名研究者交叉检查（来源：正文，Section 4.1）。

实现上，MAAD 面向 Cocos engine，使用 Esprima 将 JavaScript 转为 AST，使用 swc 将 ES6+ 降级为 ES5，并选择 WALA 构建 call graph。实验环境为 Ubuntu server、224 GB memory、Intel Xeon 32-core CPU（来源：正文，Section 4.1）。

### 4.2 Effectiveness Evaluation

MAAD 在 100 个 mini-games 上检测到 29,584 个 Ad-behaviors，median 为 66，average 为 295.84；均值远大于中位数，是因为一个 mini-game 输出超过 10,000 个 Ad-behaviors，人工确认不是 false positive，而是多个场景按钮共享同一 callback 导致（来源：正文，Section 4.2）。

precision 评估中，作者每个 mini-game 随机抽样最多 10 个 Ad-behaviors，共 903 个，人工确认 854 个正确，总体 precision 为 94.57%。分类型结果为：Interruptive 95.15%，Hijacking 97.98%，Unstoppable 91.33%，Deceptive 100.00%（来源：Table 3）。

recall 评估中，MAAD 在 371 个动态标注 behaviors 中检出 310 个，总体 recall 为 83.55%。分类型 recall 为：Interruptive 85.88%，Hijacking 77.77%，Unstoppable 82.05%，Deceptive 60.00%。false positives 主要来自 JavaScript 动态参数传递、多态和继承；false negatives 主要来自动态派发、obfuscation、third-party plugins，以及 image-based inducement 无法被文本分类器覆盖（来源：Table 3, 正文 Section 4.2）。

### 4.3 Efficiency Evaluation

Figure 6 比较不同 pruning 策略的 runtime CDF。无 pruning、仅 Function-level Pruning、仅 Polyfill-level Pruning、Function+Polyfill 等配置在 60 分钟内全部 timeout；使用全部三种 pruning 时，超过 87% 的 mini-games 可在 60 分钟内完成分析，超过 81% 可在 10 分钟内完成（来源：Figure 6, 正文 Section 4.3）。

作者认为 Polyfill-level Pruning 最能降低分析成本，因为 mini-game packagers 生成的 polyfill 常包含大量遍历和深层嵌套赋值。Function-level Pruning 可能因 JavaScript reflection calls 移除相关函数而引入少量 false negatives，但此前 FN 分析显示这类情况较少，仅 3/61（来源：正文，Section 4.3）。

### 4.4 Large-Scale Deployment

作者在一个合作平台的 1.6K 多个真实 Cocos mini-games 上部署 MAAD，发现超过一半样本存在 aggressive behaviors，说明该工具可用于平台级审核。更详细的部署结果放在 Appendix D（来源：正文，Section 4.4）。

## 5. Real-World Measurement

作者使用 MAAD 在 WeChat Mini Game、Facebook Instant Games、QuickGame 三个平台进行大规模测量。选择这三个平台是因为它们拥有最大 mini-game 生态，且每个平台 MAU 超过 1 亿。作者用 miniCrawler 抓取 Game 类别，共得到 6,769 个 mini-games，并进一步提取 2,076 个 Cocos-based mini-games，其中 WeChat 1,593 个、Facebook 312 个、QuickGame 171 个（来源：正文，Section 5）。

### 5.1 Aggressive Advertising Landscape

Table 4 显示，在 915 个 ad-enabled mini-games 中，457 个至少包含一类 aggressive advertising，占 49.95%。按平台看，WeChat 为 315/671，即 46.94%；Facebook 为 80/145，即 55.17%；QuickGame 为 62/99，即 62.62%（来源：Table 4）。

按类型看，Interruptive Ads 最常见，总计 407 个，占 44.48%；Hijacking Ads 为 69 个，占 7.54%；Unstoppable Ads 为 111 个，占 12.13%；Deceptive Ads 为 15 个，占 1.64%。其中部分平台未在政策中明确禁止某些类别，作者用统一 cross-platform behavioral definition 检测，例如 WeChat 和 Facebook 的 Hijacking Ads、Facebook 的 Deceptive Ads（来源：Table 4）。

### 5.2 Profiling Aggressive-Ad Mini-games

在 popularity 方面，作者收集 WeChat 和 QuickGame 的用户评分，并归一化为五分制。Figure 7 显示 QuickGame 中低评分游戏 aggressive advertising 比例更高，例如 2-3 分区间为 50.0%，说明 aggressive advertising 明显损害用户体验；WeChat 中 4-5 分高评分游戏也有 25.8% aggressive rate，说明高评分游戏也可能牺牲体验以增加广告收益（来源：Figure 7）。

作者还发现 8 个超过 100k user ratings 的热门 mini-games 仍包含 aggressive advertising，其中 6 个的用户评论明确提到广告，主要抱怨广告频率过高、希望减少广告（来源：正文，Section 5.2）。

在 game categories 方面，Figure 8 显示 casual puzzle games 在 aggressive 和 non-aggressive mini-games 中数量都最多，作者解释为该类游戏开发成本低、受众广，更适合以广告变现为目标的开发模式（来源：Figure 8）。

在 developer clusters 方面，作者排除未知和个人开发者后识别出 126 家公司，其中 40 家发布了超过一个包含 aggressive advertising 的 mini-game。使用 PMD-CPD 进行 copy-paste detection 后，作者发现 18 个代码相似组，包含 42 个 games、跨 31 家公司，说明 aggressive advertising 具有公司聚集和模板复用特征（来源：正文，Section 5.2）。

### 5.3 Behavioral Patterns of Aggressive-Ad

Trigger Selection 方面，Figure 9 显示 interstitial 和 rewarded-video 是最常见广告格式；component state switching 常与 interstitials 关联，button clicks 常与 rewarded videos 关联。作者还发现 object collision 和 screen touching 是 mini-game 特有触发机制：广告可能在关键游戏动作或任意触屏时出现，诱导误点并严重打断游戏（来源：Figure 9, 正文 Section 5.3）。

Pop-up Frequency 方面，作者从 `schedule(a,t)`、`setTimeout(a,t)` 等 interval functions 中抽取广告弹出间隔。Figure 10 显示，多数使用 interval functions 的 mini-games 违反平台要求，其中 67.39% 的间隔短于 Facebook 30-second threshold；Facebook 和 QuickGame 要求至少 30 秒，TikTok 和 Kuaishou 要求至少 60 秒（来源：Figure 10, 正文 Section 5.3）。

Misleading Strategies 方面，作者识别出两类主要策略。第一是 hijacking，即把 “share”、“start”、“score” 等正常功能按钮绑定到广告触发；第二是 textual inducement，即使用 “free”、“double rewards”、“now”、“limited timing” 等词语诱导用户点击（来源：正文，Section 5.3）。

Bypass Techniques 方面，作者将绕过分为 static bypass 和 dynamic bypass。static bypass 包括延迟广告、首轮不展示、交互次数达到阈值后触发、随机化广告参数等；dynamic bypass 通过 network API 请求返回的 cloud control 值决定广告行为，例如 IP-based gating、server-side flags、time windows、user/device signals。作者发现 94.09% 的 bypass cases 依赖 dynamic, network-dependent triggers，说明单轮或短时 runtime audit 难以有效捕获这些行为（来源：正文，Section 5.3）。

### 5.4 Reporting and Feedback

作者将三个平台上检测到的 aggressive advertising mini-games 报告给对应平台。正文 Section 5.4 称 WeChat 和 QuickGame 确认问题并表示感谢，Facebook 在提交前未回应；截至提交时，43.32% 的被报告 mini-games 已被平台下架（来源：正文，Section 5.4）。论文后文 Ethical Considerations 中又称下架比例为 68.86%，与 Section 5.4 存在数值不一致（来源：Ethical Considerations）。

## 6. Discussion

作者强调 aggressive advertising 是 ecosystem-level security issue，而非单纯 usability issue。平台政策不一致、执行不均衡，会让开发者在不同平台之间利用监管空隙，用户也会面临不一致的体验和模糊的权益边界（来源：正文，Section 6）。

从 online deception 角度看，aggressive advertising 是一种持续演化的 deception。开发者与平台审核之间存在 arms-race dynamic，因此固定规则无法永久覆盖所有绕过策略，需要持续更新检测机制（来源：正文，Section 6）。

在 technical scalability 方面，MAAD 的规则阈值可配置，可适配不同平台，例如 TikTok 的 60 秒阈值；作者称已在 WeChat、Facebook、QuickGame、Alipay、Baidu、VK 六个平台实现 prototype，并认为 bundle-aware pruning 和 event-entry reconstruction 对更广泛 JavaScript 程序分析也有价值（来源：正文，Section 6）。

Limitations 包括：MAAD 以 Cocos 为中心，受静态分析局限影响，难以处理动态参数传递、JavaScript polymorphism、obfuscation；deceptive advertising 样本数较少，可能带来评估偏差；测量只覆盖三个主要平台；文本诱导检测无法覆盖 image-based 或 multimodal inducements；纯静态分析难以可靠检测依赖真实渲染或视觉交互属性的行为，如广告遮挡和重叠（来源：正文，Section 6）。

## 7. Related Work

Game Security 方面，已有研究主要关注游戏漏洞、bot detection 和 cheating detection，例如支付验证漏洞、cloud gaming misuse、game bots、map hacking 和 FPS cheating。作者认为这些工作关注游戏安全传统问题，而本文首次研究 mini-games 中 aggressive advertising（来源：正文，Section 7）。

Mini-app Ecosystem Security 方面，已有研究覆盖 mini-app 资源管理风险、identity confusion、hidden APIs、cross-platform discrepant APIs、cross mini-app request forgery、mini-app malware、credential leakage 和 taint analysis。作者指出现有 mini-app 分析框架难以解析 mini-games，因为后者与 game engine 深度集成，而 MAAD 解决了这一 mini-game 特有分析问题（来源：正文，Section 7）。

Advertisement Security 方面，已有工作研究 ad fraud、click fraud、malicious ads、deceptive content 和 dark patterns。不同于这些研究，本文从 mini-game program level 分析广告滥用，关注广告如何通过 event-driven logic 被强制触发，而不仅是广告内容或 UI 表层结构（来源：正文，Section 7）。

## 8. Conclusion

论文总结称，这是首个系统研究 mini-game aggressive advertising 的工作。通过 MAAD 和大规模测量，作者揭示了 aggressive advertising 在主流平台中的普遍性和行为模式，证明静态分析可用于平台级大规模审核，并呼吁持续的技术和监管努力来缓解这一系统性生态风险（来源：正文，Section 8）。

## Ethical Considerations

作者按五类 stakeholders 讨论伦理影响：mini-game players、developers、platforms、research community 和 research team。对玩家，作者不收集个人数据、账户信息或行为日志，只分析静态 packages 并报告聚合结果；对开发者，作者删除 personally identifiable information，避免归咎个体；对平台，作者进行了 responsible disclosure，并报告了检测到的 aggressive mini-games（来源：Ethical Considerations）。

对研究社区，作者计划释放 curated artifacts，包括 MAAD source code、anonymized test cases 和文档，同时将 platform-specific rule-matching components 以 packaged decision system 提供，而不公开原始模式，以降低 dual-use 风险。对研究团队，作者使用三名研究者独立标注、共识解决分歧，并仅使用公开来源数据（来源：Ethical Considerations）。

## Open Science

作者称按 USENIX Security Open Science policy 提供三类 artifacts：MAAD source code、来自六个平台的 anonymized representative mini-games、以及环境配置和输出格式说明文档。Artifact 链接为 Zenodo DOI：`https://doi.org/10.5281/zenodo.18227703`。敏感或专有内容，如 raw user traffic 和 unmodified platform submissions，被排除以防滥用（来源：Open Science）。

## Appendix A. Policy Annotation Process

作者先检索 9 个平台的官方 policy documents，再搜索包含 “ad”、“advertisement”、“advertising” 的条款。两名作者独立审查条款，标注明确描述开发者广告义务或限制的内容。随后将语义相似限制聚类，并按用户可见后果组织为 Interruptive Advertising、Hijacking Advertising、Unstoppable Advertising、Deceptive Advertising 四类，总计 14 种行为（来源：Appendix A）。

## Appendix B. Implementation Details of Stage III

### B.1 Multiple-Conditions Inference Rules

Appendix B.1 给出四类 aggressive advertising 的推断规则。Interruptive Advertising 包括 scene lifecycle transition 触发 interstitial，或 object collision 触发广告。Hijacking Advertising 包括 button clicking 加功能性 UI keywords 加 interstitial、screen touching 触发广告、或 `can_close=false` 使广告不可关闭。Unstoppable Advertising 包括广告间隔短于 30 秒，或关闭 banner 后短时间内通过 timer 再次展示。Deceptive Advertising 包括按钮文本暗示非广告奖励，但点击后直接触发广告（来源：Appendix B.1）。

### B.2 Inducive Text Classifier

作者使用 fine-tuned XLM-RoBERTa-base 构建 binary classifier，识别 mini-game UI 中英双语诱导性表达。模型规模为 278M parameters、201 tensors。训练数据包含 34,479 positive samples 和 20,879 negative samples，按 8:1:1 划分 train-validation-test，test precision 达到 99.8%（来源：Appendix B.2）。

## Appendix C. Call Graph Tool Selection

作者比较 WALA、CodeQL、ACG、Jelly 四种 JavaScript call graph tools。Table 5 显示，WALA 平均 runtime 为 212.90s、中位数 50.22s、平均检测 295.84 个 Ad-behaviors、precision 94.57%；CodeQL precision 为 75.59%；ACG 平均检测 2,941.65 个但 precision 仅 37.33%；Jelly runtime 最短，中位数 6.01s，但 precision 为 67.54%。作者最终选择 WALA，因为其准确率最高且适合 JavaScript propagation-based analysis（来源：Table 5, Appendix C）。

## Appendix D. Large-scale Deployment

Appendix D 描述在匿名合作平台的预发布审核数据上部署 MAAD。数据来自 2024 年 3 月提交审核的 Cocos mini-game packages，去除损坏或无效文件后剩余 1,613 个 Cocos mini-games。使用 8 threads，MAAD 在 16.3 小时内完成全部分析（来源：Appendix D）。

部署结果显示，MAAD 在 877 个 mini-games 中识别出 aggressive advertising，占 54.37%。Interrupting pop-ups 最普遍，出现在全部 mini-games 的 35.17%。在这些 aggressive mini-games 中，aggressive Ad-behavior 数量中位数为 52，超过 25% 的 games 至少包含 100 个 aggressive Ad-behaviors（来源：Appendix D）。