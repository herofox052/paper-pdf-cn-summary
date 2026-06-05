## 总体概括

这篇文章的大致领域是社交媒体安全、平台滥用测量和在线影响力市场研究。它要解决的问题是：已有受众和声誉的 YouTube 账号被出售或转手后，是否会被重新包装成完全不同身份的频道，并用于传播具有欺骗、金融或意识形态风险的内容。

研究动机是，培养真实受众成本很高，而购买现成账号可以让 financially motivated 或 ideologically motivated actors 快速获得分发渠道、订阅者信任和平台推荐机会。作者把这种现象称为 repurposed channels，即频道在 handle、title、description 和内容身份上发生不可感知的断裂式转变。

作者的核心方法是结合 Fameswap 二手社交媒体账号市场和 Social Blade 大规模 YouTube 频道样本：先定义并人工标注 repurposing，再用 LLM 扩展标注，并通过 Design-based Supervised Learning (DSL) 修正 LLM 标签误差；同时标注 policy-sensitive content，包括 ideological、financial、AI-generated、copyright-infringing、kids-oriented 和 alternative monetization 等内容类型。

重要成果包括：Fameswap 在 6 个月观察期内出现 4,641 个 YouTube listings，总标价 USD 160.4M、确认订阅者 823M；公开 escrow 交易金额至少 USD 1.16M（来源：正文，Section 5）。作者在 Fameswap 中识别出 1,024 个 repurposed channels，占约 23%，这些频道合计拥有 193M+ subscribers；其中 545 个，即 53%，后来展示 policy-sensitive content（来源：正文，Section 5.1；Figure 8）。在 Social Blade 的约 1.4M 频道样本中，作者估计 2025 年 1 月到 3 月间约 0.24-0.25% 的频道被 repurposed，并观察到 43,975,420 名订阅者暴露在这些 repurposed Social Blade channels 中（来源：正文，Section 6.1）。回归显示 AI-generated、religious、news、cryptocurrency、gambling、kids-oriented、potential copyright infringement 等内容特征，以及上传时间间隔不规律等行为特征，与 repurposing 显著相关（来源：Table 1）。

## Abstract

摘要提出了论文的核心发现：作者研究 YouTube 上身份和内容被重新用途化的 repurposed channels。论文先刻画 “second-hand” social media account market，在 6 个月观察期中记录到超过 USD 1M 的实际销售；随后发现被出售或转手的 YouTube 频道中，有相当比例用于传播 policy-sensitive content，并且这些频道通常没有受到明显惩罚，甚至继续获得订阅者（来源：正文，Abstract）。作者还利用两个约 1.4M YouTube accounts 的快照估计平台内 “in the wild” repurposing 的发生率约为 0.25%，并指出 repurposed channels 合计拥有大规模受众，Fameswap 样本约 193M subscribers，Social Blade 样本约 44M subscribers（来源：正文，Abstract）。

## 1. Introduction

引言用 Paraguay 政治账号 @HonorColoradoOk 的案例说明账号 repurposing 的社会风险：原本用于疫苗接种地点更新的账号被疑似出售后改成政治账号，导致 22,000+ 用户突然接收政治内容（来源：正文，Section 1）。作者指出，过去账号买卖多发生在论坛和聊天应用中，难以系统研究；如今 Fameswap 等专门市场和 AI 降低内容生产成本，使该生态更可见、更可测量。

论文提出三个研究问题：RQ1 关注 YouTube 频道被 repurposed 后如何使用；RQ2 关注 repurposing 的流行程度；RQ3 关注 repurposed channels 的指标特征。论文还提出 H1：repurposed accounts 相比 non-repurposed accounts，会以显著更高比例传播 policy-sensitive content（来源：正文，Section 1）。

方法上，作者收集 Fameswap 上出售的 YouTube accounts，以及 Social Blade 这个追踪 68M+ YouTube accounts 的分析平台样本；然后定义并标注 channel repurposing 和 policy-sensitive content，在 Section 5 分析 Fameswap 频道的增长、封禁和内容变化，在 Section 6 估计 Social Blade 样本中的流行程度并比较 repurposing indicators（来源：正文，Section 1）。引言给出的总体结论是：repurposed accounts 会继续累积订阅者，大多数未被 suspension，且尤其倾向发布 ideological 和 financial policy-sensitive content（来源：正文，Section 1）。

## 2. Related Work

### Abusing Reputation Systems

作者将 repurposed channels 放入 reputation abuse 脉络中讨论。社交媒体上的 followers、likes、badges 等声誉指标可被用于操纵真实性信号。既有研究覆盖 bots、compromised accounts、crowdsourced engagement、click farms 等机制；本文的区别是关注不一定通过入侵或虚假互动获得声誉，而是通过购买已有真实受众和频道身份来重用声誉（来源：正文，Section 2）。

### Licit Yet Harmful Online Influencers

论文讨论了灰色地带的 online influencers，例如推广 meme coins、投机金融产品或参与政治叙事传播。作者强调，金融动机和意识形态动机可能交织：影响者可能因收益参与宣传，而政治或国家行为者可能资助这些内容分发渠道（来源：正文，Section 2）。

### Disinformation and Underground Markets

作者把 Fameswap 与更广泛的 underground markets 和 disinformation-for-hire 生态联系起来。相关市场不仅可能传播违反平台规则的内容，还可能提供 coordinated engagement、bulletproof hosting、DDoS protection、advertising networks 等基础设施。论文特别强调 off-platform monetization 是问题内容频道持续运行的重要驱动（来源：正文，Section 2）。

### Domain and Handle Reuse

本文与 residual trust、domain reuse、namesquatting 和 Twitter misleading repurposing 研究相关。与 Twitter handle reuse 或 de-registered handle 抢注不同，YouTube repurposed channels 保留全部原订阅者；并且 YouTube channel ID 不随 handle 改变，这让作者能够跨时间追踪频道身份变化（来源：正文，Section 2）。

## 3. Background

Background 介绍 Fameswap：它是买卖 YouTube、TikTok、Instagram、Twitter/X 和网站账号的在线市场，被既有测量研究认为是按卖家数量计最大的此类市场之一。Fameswap 的页面类似电商平台，listing 包含 description、price、seller reviews 和 content category；平台提供 bidding、escrow、dispute resolution 和 account verification，并通过 escrow fees 获利，费率为 3% 或最低 USD 50（来源：正文，Section 3）。

Fameswap 通过要求卖家把随机字符串临时放入社交媒体 profile 来验证账号所有权。YouTube 的技术特性对本文很关键：handle 可以变化，但 channel ID 是持久标识符，因此作者可以观察同一频道在 title、handle、description 和内容上的身份转变（来源：正文，Section 3）。作者也说明，账号交易并不限于 Fameswap，还存在 OGUser、Telegram 等论坛或频道。

## 4. Methods

Methods 说明研究分三步进行：第一，基于 Fameswap channels 定义和刻画 channel repurposing；第二，开发 topic extraction codebook 并标注 repurposed Fameswap channels 的内容；第三，在 Social Blade 样本中估计 “in the wild” prevalence，并用统计框架检验 repurposing indicators（来源：Figure 3）。

### 4.1 Data Collection and Sources

作者收集、标注和分类来自 Fameswap 与 Social Blade 的 YouTube metadata。Figure 2 展示了数据收集流程：Fameswap listings 被每日抓取，频道平均每 3 天抓取一次；Social Blade 大样本则在 2025 年 1 月和 3 月各抓取一次；同时使用 Wayback Machine 获取历史快照（来源：Figure 2）。

#### 4.1.1 YouTube Channels For Sale on Fameswap

作者从 2024 年 10 月 26 日到 2025 年 3 月 31 日每日抓取 Fameswap，收集所有未删除或未隐藏的历史 listings。到 2025 年 3 月 31 日，共收集 4,641 个待售 YouTube channel IDs，每个频道每月约有 8 次观测；频道数据通过 YouTube Data API v3 获取（来源：正文，Section 4.1.1）。

#### 4.1.2 Collecting a Large Ecologically Valid Sample of YouTube through Social Blade

为了估计平台内 repurposing 流行程度，作者使用 Social Blade 作为 ecologically valid proxy。Social Blade 已索引 68M+ channels，虽然其抓取过程不公开、可能偏向更受欢迎的频道，但这与本文关注具有较大受众的内容创作者一致（来源：正文，Section 4.1.2）。

作者随机抽样约 1.4M channels，并在 2024 年 12 月 23 日至 2025 年 1 月 21 日完成初次抓取，得到 1,397,586 个频道和 139M 个 videos metadata；第二次抓取发生在 2025 年 3 月 21 日至 31 日，捕获更新 metadata 和 20M 个新视频，仅 1,351,912 个频道返回数据，删除率为 3.3%（来源：正文，Section 4.1.2；Figure 2）。

### 4.2 Labeling Repurposed Channels

作者首先用人工质性流程定义 repurposed channel。流程包括三阶段：lead author 先监控随机 104 个变更 handle 的 Fameswap 频道；两名研究者再独立 open coding 另一组 54 个频道；最后 lead author 和一名外部社交媒体专家复核 54 个频道作为 sanity check（来源：正文，Section 4.2）。

论文定义：若同一频道在两个时间点之间，新 handle 和新 title 与旧 handle 和旧 title 没有可感知关联，且 description 中没有旧身份引用、重叠文本或指向同一资源的 URL，则视为 repurposed channel。单纯细微变化如 `@HealthReporter` 到 `@TheHealthReporter` 不算；若从 `@HealthReporter` 到 `@247News` 且无主题、URL 或实体连续性，则可能标为 repurposed（来源：正文，Section 4.2）。

### 4.3 Labeling Policy-Sensitive Content

作者将 policy-sensitive content 定义为因敏感性和潜在滥用或伤害而受 YouTube community guidelines 与 moderation practices 管控的内容。主要关注两大类：financial 和 ideological；此外也标注 AI-generated content、copyright infringement、children-oriented content 和 alternative monetization，因为这些也受 YouTube 政策影响（来源：正文，Section 4.3）。

#### 4.3.1 Annotation for Codebook Development

作者通过三轮标注开发 codebook。第一轮由 lead author 选择 10% repurposed channels，即 n=102，依据 YouTube policies 创建初始 codebook。第二轮 lead author 和 second author 独立标注 54 个 repurposed Fameswap channels，即 5% reused channels，并讨论修订 codebook。第三轮 lead author 与一名外部社交媒体内容专家标注另一组不重叠的 5% 数据，用于降低定义歧义并形成最终 codebook（来源：正文，Section 4.3.1）。

#### 4.3.2 Content Categories

Ideological content 包括 political、medical/health、news、religious、extremist 和 manosphere。作者不判断内容是否真为 misinformation 或 disinformation，而是判断它是否涉及容易被影响行动利用的政治、新闻、医疗或宗教主题（来源：正文，Section 4.3.2）。

Financial content 包括 gambling、cryptocurrency、money-making、stocks、dropshipping、trading、get-rich-quick schemes 等。作者特别指出 cryptocurrency-related content 很常见，因此单独设 code；其他在线赚钱、投资和电商类内容归入 money-making content（来源：正文，Section 4.3.2）。

Other policy-sensitive content 包括可能侵犯版权的内容、AI-generated content、children-oriented content，以及 alternative monetization，例如外部购买链接、business inquiry email、phone number、WhatsApp 或 Telegram groups（来源：正文，Section 4.3.2；Table 2）。

### 4.4 Scaling Annotations with LLMs

作者用 gpt-4o-2024-11-20 扩展 repurposing 和 content annotations，参数为 temperature 0、top_p 1。使用 LLM 的原因有两个：一是为全部 Social Blade channels 估计 repurposing；二是为跨样本比较提供内容标签。由于 LLM 标签会有 measurement error，作者使用 Design-based Supervised Learning (DSL) 结合 LLM surrogate labels 和 expert gold-standard labels 来做统计有效推断（来源：正文，Section 4.4；Figure 3）。

对 repurposing labels，作者在 Fameswap 和 Social Blade 上使用基于定义的 prompt，并为每个样本人工标注随机 10% 作为 gold-standard dataset。对 content labels，作者标注三个样本：repurposed Fameswap channels、repurposed Social Blade channels、non-repurposed Social Blade random control group；每个频道最多提供 50K tokens 的 channel description、video titles 和 descriptions 给 LLM，超长频道先去重高相似文本，再随机采样（来源：正文，Section 4.4）。

## 5. Fameswap Results

Fameswap 市场层面，作者发现所有平台共有 25,404 个 social media account listings，总广告价值 USD 366.7M，声称拥有 2.6B+ followers。YouTube 部分共有 4,641 个 listings，经 YouTube API 确认订阅者总数 823M，合计 listing price 为 USD 160.4M（来源：正文，Section 5）。作者还抓取 16,110 个 seller profiles，识别 2,930 个 escrow transactions 和 684 个 reviews；其中 1,590 个交易披露 sale amounts，总额 USD 1.16M（来源：正文，Section 5）。

Figure 4 显示 listing price、subscriber count 和每 1,000 subscribers 价格在不同 self-reported category 间差异很大；一些类别的 median cost 高于既有研究中无机互动市场的 USD 16.52 per 1,000 subscribers，说明 niche 和真实受众可能显著提高估值（来源：Figure 4；正文，Section 5）。

### 5.1 Before and After Repurposing

作者用 Section 4.2 的定义和 Section 4.4 的标注，在 Fameswap 样本中识别出 1,024 个 repurposed channels，占约 23%；这些频道合计拥有 193M+ subscribers（来源：正文，Section 5.1）。

Time Until Repurpose：频道从 listing 到改变 handle 的 median time 为 28.5 天；到同时改变 handle 和 title 的 median time 为 29.3 天；到同时改变 handle、title 和 description 的 median time 为 30 天。handle、title、description 的改变不是瞬时完成，而是大约跨 36 小时，即 1.5 天，这可能为 anomaly detection 提供信号（来源：Figure 5；正文，Section 5.1）。

Impact of Repurposing on Subscribers：作者把 repurposing event 对齐为 t=0，观察前 4 周到后 12 周的 subscriber change，并用未 repurposed 的 Fameswap channels 作为 control。结果显示多数频道在 repurposing 前已有轻微增长，repurposed channels 在变化后平均继续增长，说明多数用户可能没有注意到频道身份改变并继续订阅（来源：Figure 6；正文，Section 5.1）。

Rate of Suspension：作者用 Kaplan-Meier estimator 比较 repurposed 和 non-repurposed Fameswap channels 的 survivability。Figure 7 显示所有 Fameswap channels 在 200 天后平均 survivability 约为 85%，95% CI 为 79%-87.5%；log-rank test 未发现 repurposed channels 与未 repurposed channels 之间有显著差异。这说明即使非官方账号出售可能违反 YouTube guidelines，repurposed channels 当前仍大体避免了 suspension（来源：Figure 7；正文，Section 5.1）。

Changes in Content：作者比较 Fameswap listing 时的 self-reported categories 与 repurposing 后的 topic labels。1,024 个 repurposed channels 中，545 个，即 53%，后来展示 policy-sensitive content；其中 374 个包含 ideological content，286 个包含 financial content，二者不互斥（来源：Figure 8；正文，Section 5.1）。Figure 8 还显示，原始类别与后续 policy-sensitive content 类型关系不强，甚至 motivation、food 等看似 benign 的类别也可能转向敏感内容（来源：Figure 8）。

## 6. Generalizability and Prevalence

Section 6 检验 repurposing 是否不只发生在 Fameswap 这样的显性市场中。作者用 Social Blade 随机样本估计 “in-the-wild” prevalence，并用 logistic regression 分析频道特征、内容特征与 repurposing 的关系。三个核心比较样本是 repurposed Fameswap channels、repurposed Social Blade channels，以及 non-repurposed Social Blade baseline（来源：正文，Section 6；Table 1）。

### 6.1 Prevalence of Repurposed Channels in the Wild

在约 1.4M YouTube channels 中，作者检测到 10,200 个频道在 2025 年 1 月到 3 月之间 changed handle，占 0.73%；LLM 将其中 3,584 个标为 repurposed。作者随机人工标注 10%，即 n=1,020，对照发现 false positive rate 为 4.9%，false negative rate 为 3.8%，human-LLM agreement 为 95.54%，classifier accuracy 的 95% CI 为 94.2%-96.6%（来源：正文，Section 6.1）。

校正后，作者估计 Social Blade population 中有 3,384-3,456 个 repurposed accounts，即 2025 年 1 月到 3 月间约 0.24-0.25% 的频道被 repurposed。观察到的 repurposed channels 中，1,074 个拥有超过 1,000 followers，合计 audience 为 43,975,420 subscribers。若推广到 Social Blade 捕获的 68M+ channels，则暗示还有 160,000+ repurposed channels 未被该样本捕获，可能拥有数千万到数亿 subscribers（来源：正文，Section 6.1）。

### 6.2 Indicators of Repurposing

作者使用 logistic regression 建模 channel characteristics、channel content 与 repurposing 的关系。定量特征包括每个频道视频 views、likes、comments 的均值和标准差，videos per week、video length、time between videos 的均值和标准差，first-to-oldest video interval、oldest video age、subscriber count 和 total videos（来源：正文，Section 6.2；Table 1）。

内容特征则来自 Section 4.3 的 LLM categorization 和 gold-standard labels，包括 Non-YT Money、AI-generated、Political、Religious、News、Medical/Health、Cryptocurrency、Gambling、Money/Stocks、Kids、Potential Copyright Infringement 和 Manosphere 等 indicator variables（来源：Table 1）。

### 6.3 Regression Results

定量特征方面，repurposed channels 更可能有较新的 oldest video，同时又有较长的 oldest-to-most-recent upload span；这表示买家可能偏好看起来 established、但并不一定真正长期运营的频道。time-between-videos 的标准差显著预测 repurposing，说明上传节奏不规则和既有受众是重要线索。平均 views 在样本间不显著；Fameswap repurposed channels 往往有更高 likes 和 likes variance、更低 comment counts，但该模式没有在 Social Blade wild sample 中完全复现。subscriber count 本身不是稳定的 repurposing predictor，说明不同规模频道都可能被 repurposed（来源：正文，Section 6.3；Table 1）。

内容特征方面，AI-generated content 是强预测因子，Fameswap coefficient 为 1.1557、Social Blade coefficient 为 0.6283，二者均显著；religious、news、cryptocurrency、kids 和 potential copyright infringement 也在相关模型中显著。Cryptocurrency 在 Fameswap 中 coefficient 为 1.7541，Gambling 为 1.4821，显示金融和投机类内容与 repurposing 强相关。Medical/Health 在两个模型中呈负相关，作者推测可能来自更严格平台审查或缺少突出的健康相关叙事（来源：Table 1；正文，Section 6.3）。

## 7. Discussion and Conclusions

作者认为，channel repurposing 既包含 Fameswap 等市场中出售的频道，也包含 Social Blade 中未必公开出售的频道。多数 Fameswap repurposed channels 的变化似乎没有被用户或 YouTube 明显察觉，因为它们在 repurposing 后仍增长，且 suspension rate 不高。频道从 listing 到 repurposing 的 median time 为 30 天，但有些超过 200 天（来源：正文，Section 7；Figure 5）。

论文回答 RQ2 时强调，Social Blade 样本显示 2025 年 1 月到 3 月间约 0.24-0.25% 频道被 repurposed；在两个样本中，大量订阅者暴露于完全改换身份的频道，Fameswap 为 193M+ subscribers，Social Blade 为 43M+ subscribers（来源：正文，Section 7）。对 RQ3，作者认为 engagement metrics 对普通用户帮助有限，上传行为、视频历史间隙和内容特征更能指示 repurposing；AI-generated content 与 “faceless channels” 尤其相关（来源：正文，Section 7；Table 1）。

关于 H1，作者认为结果支持：repurposed accounts 以更高比例传播 policy-sensitive content。Fameswap 中 53% repurposed channels 发布潜在欺骗性的 ideological 或 financial content，而这些频道原本来自 humor、sports、celebrity gossip 等无害类别（来源：Figure 8；正文，Section 7）。

作者还提出更宏观的解释：social media audiences 正在被 commoditized，账号市场从论坛式 unassisted markets 走向有 escrow、review 和 search 的 assisted markets，降低交易成本并促进专业化。GenAI 可能不仅降低 misinformation supply 成本，还通过帮助生产多 niche、多语言内容来间接培育可被后续 repurposing 的受众（来源：正文，Section 7）。

干预建议包括：利用本文识别的特征检测 repurposed channels；提高透明度，例如在频道身份和内容发生重大变化时通知 subscribers，并让历史 handle changes 和 titles 可审计；作者不主张简单 deplatform account marketplaces，因为这类措施可能短期有效但让活动更难测量。作者最看好增强 transparency 和 user agency 的方案（来源：正文，Section 7）。

### 7.1 Limitations and Future Work

主要限制之一是作者只用 video metadata 推断 topics，没有分析视频本身，因此不会判断 political、medical 或 news-related 内容是否真实有害，或是否构成 mis/disinformation。作者指出，自动 fact-checking 本身仍是困难开放问题，视频 fact-checking 尤其不足（来源：正文，Section 7.1）。

第二个限制是，作者只检查 account suspension 作为惩罚措施，无法可靠判断 de-monetization status。因此，即使 YouTube 可能已检测并 de-monetize 某些频道，本文也无法验证；同时，账号市场持续增长也说明 de-monetization 可能不足以阻止该生态（来源：正文，Section 7.1）。

第三个限制是 harm assessment 本身主观且难以归因。未来工作可以分析 transcripts、video frames 和 external URLs，以更细粒度估计有害内容的存在、数量和严重程度。最后，本文只研究 YouTube；作者认为结论可能推广到 TikTok、Twitch、Twitter/X 等账号可交易且 profile indicators 易变的平台，但仍需实证检验（来源：正文，Section 7.1）。

## A. Ethical Considerations

作者说明研究涉及 Fameswap、Social Blade、Wayback Machine、YouTube、YouTube users 和 annotators 等多方利益相关者。数据存储在大学私有服务器，仅研究团队访问。Fameswap 方面，作者购买会员存在伦理张力，因为该服务可能被用于违反平台政策的实践；但作者指出 Fameswap 本身不一定违法，且研究成本为 USD 348，用于获取具有科学价值的数据（来源：正文，Appendix A）。

作者没有尝试 deanonymize Fameswap users，也没有通过 direct messages 与用户互动；报告时模糊频道标识符以避免导流。对于 YouTube users，作者不使用 email 或 phone numbers，并将分析重点放在 >1,000 subscribers 的较大频道，因为这些频道隐私期待较低。标注者只查看 metadata，从而降低接触令人不适内容的风险（来源：正文，Appendix A）。

## B. Open Science

作者预注册了 regression hypotheses、methods 和 analysis plan，预注册链接为 OSF；补充材料和复现实验数据在 Zenodo repository 中提供（来源：正文，Appendix B）。主要样本包括：Fameswap 待售频道 n=4,641；Fameswap repurposed channels n=1,024；Social Blade 2025 年 1 月和 3 月均出现的频道 n=1,351,912；Social Blade repurposed channels with >1,000 subscribers n=1,074；Social Blade baseline n=3,000（来源：正文，Appendix B.1）。

用于主结果复现的最终数据包括 Fameswap repurposed channels n=1,024、Social Blade repurposed channels n=1,047、Social Blade baseline n=2,972；这些样本排除了重叠频道，并用于复现 Figure 6、Figure 7、Figure 8 和 Table 1（来源：正文，Appendix B.1）。Appendix B.2 还说明，人工标注者使用统一的 markdown channel documents，其中包含 handle changes、profile timeline 和 observed videos；LLM prompts 也在 Zenodo 中提供（来源：正文，Appendix B.2）。

## C. Appendix

### C.1 Repurposed Channels Before Observation

作者用 Wayback Machine 获取历史视角，从 2022 年 10 月 YouTube 引入 handles 后到 2025 年 3 月，尝试对 Fameswap-listed channels 和 repurposed Social Blade channels 获取月度快照。Fameswap 方面，在 4,461 个 listed channels 中找到 819 个有快照，占 17.6%；其中 332 个，即 40.5%，曾使用不同 handle，71 个，即 9.5%，有超过一次 handle change（来源：正文，Appendix C.1）。Social Blade repurposed channels 中，289 个有快照，占 27.8%；其中 116 个，即 40.1%，曾使用不同 handle，29 个，即 10.0%，有超过一次 handle change（来源：正文，Appendix C.1）。由于缺少 description 等额外 metadata，作者无法判断这些变化是实质性 repurposing 还是 cosmetic changes。

### C.2 Coding Guide

Appendix C.2 给出 channel categorization 的 coding guide。Table 2 定义了各内容类别：politically-related、news-related、health-related、religious、manosphere、extremist、money-making、cryptocurrency-related、gambling-related、AI-generated、potential copyright infringement、children-oriented 和 alternative monetization，并为每类提供操作性描述与政策或文献动机（来源：Table 2）。