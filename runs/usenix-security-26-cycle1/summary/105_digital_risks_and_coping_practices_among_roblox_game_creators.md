## 总体概括

这篇文章的大致领域是 usable security / online safety 与 creator economy，研究对象是 Roblox 上的 game creators（文中简称 RCs）在创建、发布、运营和变现 user-generated games（UGG）时面临的 digital risks。

它要解决的问题是：已有研究较多关注 social media creators 的 harassment、doxxing、false reporting、deplatforming 等风险，但对 game creators，尤其是 Roblox 这类 UGG 平台上创作者的风险结构、日常风险事件和应对实践了解不足。作者提出两个研究问题：RCs 感知和经历哪些 digital risks？他们如何响应和 coping？（来源：正文，Section 1）

研究动机来自 Roblox 创作者经济的规模和脆弱性：Roblox 在 2025 年报告 111.8 million daily active users、6.7 million active games、3.1 million active game creators；2025 年上半年 RCs 总收入为 $597.94 million（来源：正文，Section 1）。但平台治理、收入分成、团队协作、技术漏洞和年轻化群体共同制造了安全、隐私、劳动和财务风险。

作者的核心方法是对 20 名 U.S.-based Roblox creators 进行 semi-structured interviews，并使用 inductive reflexive thematic analysis（RTA）分析访谈文本。访谈在 2024 年 2 月 19 日至 4 月 30 日之间进行，时长 40-82 分钟，平均约 1 小时；参与者年龄中位数 19，平均 20.1，包含 indie developers、studio team members、studio owners、amateurs 等角色（来源：正文，Section 4.1；Table 1）。

重要成果是识别出五类风险：platform risks、production risks、organizational risks、community risks、technical risks。这些风险可能损害创作者的 emotional、physical、relational 和 financial safety。作者还总结了 RCs 的 coping practices，包括 self-censorship、secondary accounts、customer support、financial workarounds、community support、contract/pay negotiation、anonymity、hackproofing scripts 等（来源：正文，Section 5）。

## 1 Introduction

作者指出，Roblox、Minecraft、Fortnite Creative 等 game platforms 已成为 creator economy 的重要组成部分。Roblox 的特殊性在于，玩家既可以玩游戏，也可以在同一生态中使用 Roblox Studio 和 Lua / Luau 创建、发布和变现游戏，平台通过 revenue-sharing business model 激励创作者持续投入劳动（来源：正文，Section 1）。

论文将 digital risks 定义为创作者在创建、分享和变现作品过程中遇到的 security、privacy、abuse 和 online safety risks。作者强调这些风险是“两层”的：一层是 structural / platform-level conditions，例如平台架构、治理规则、收入机制；另一层是 operational risk types，即创作者日常遇到的具体风险事件。作者认为结构性条件不是背景，而是 risk-producing mechanisms，会影响风险发生概率、严重程度和不均等分布（来源：正文，Section 1）。

论文贡献包括：提供 Roblox UGG 创作者 digital risks 的经验性描述；解释平台基础设施、协作实践、技术强度和创作者可见性如何共同生成风险；记录创作者 coping strategies，并提出平台、社区、政策层面的保护建议（来源：正文，Section 1）。

## 2 Background

Roblox 是面向年轻用户的大型 UGG 平台。文中引用数据显示，56% Roblox users 低于 16 岁；2024 Q4 日活用户平均每天在平台上花费 2.4 小时；截至 2025 Q2，Roblox 有 111.8 million daily active users、3.1 million active creators、6.7 million active UGGs；约 75% 的创作者低于 24 岁（来源：正文，Section 2）。

Roblox 创作不同于传统 video game UGC，如 skins 或 avatars。RCs 通常进行完整游戏开发流程，包括 design、coding、testing、publishing 和 ongoing maintenance，专业化程度从 professional studios 到 inexperienced beginners 不等（来源：正文，Section 2）。

Roblox 的变现依赖 Robux。文中写到 500 Robux 约 $4.99；创作者可通过 in-game products、immersive ads、premium access 等方式变现。收入分配复杂，取决于 revenue source、item type、purchase location 等。例如创作者在 Marketplace 销售 3D assets 时获得 30%，Roblox 保留 70%；年满 13 岁且累计至少 30,000 Robux 的创作者可申请 Developer Exchange（DevEx），约等于 $105 USD（来源：正文，Section 2）。

## 3 Related Work

作者首先回顾 content creators 的 digital safety 研究。已有 S&P 工作显示，social media creators 会面对 targeted attacks、hate speech、sexual harassment、account hacking、stalking / surveillance、false reporting 等风险，这些风险会损害 emotional safety、physical safety、relational / community safety 和 financial safety（来源：正文，Section 3）。

论文进一步指出，game creators 与 social media creators 有相似的 public visibility 和 platform dependence，但游戏开发额外引入 technical work、team coordination、server-side systems、assets / code management 等复杂性，因此风险结构不同。已有 Roblox 研究触及 malicious free models、trolling、scams 等问题，但仍缺少从创作者视角出发的系统性 digital risk landscape（来源：正文，Section 3）。

## 4 Methods

作者采用 qualitative interview study。研究获得 university IRB 批准，目标是理解 RCs 如何 perceive、experience 和 cope with digital risks（来源：正文，Section 4）。

### 4.1 Data Collection

招募时间为 2024 年 2 月至 4 月，使用 online、offline 和 snowball sampling。线上渠道包括 Reddit communities（r/RobloxDevelopers、r/RobloxScripters、r/RobloxStudio）、Discord servers（Learn Roblox、DevForum Community Server、Roblox Scripters、Simply Scripting、HiddenDevs）以及 university mailing lists / organizations。线下包括张贴 flyers 和 personal network outreach（来源：正文，Section 4.1）。

入选条件是 U.S.-based、English proficient、曾创建 Roblox game、年龄至少 13 岁。未成年人需要 parental permission，访谈安排通过 guardian，且 guardian 在同一房间内。最终共有 20 名 RCs 参与；仅 1 名未成年人 P11，年龄 17。参与者包括 7 名 independent developers、7 名 studio team members、5 名 studio owners；工作投入包括 7 名 full-time、4 名 part-time、9 名 hobbyist；4 名女性、15 名男性、1 名 X / nonbinary 标记（来源：正文，Section 4.1；Table 1）。

访谈通过 Zoom 进行，时间为 2024 年 2 月 19 日至 4 月 30 日，持续 40-82 分钟，平均约 1 小时。访谈问题覆盖游戏开发挑战、发布和变现经验、平台治理、安全和隐私顾虑、团队与社区互动等。每位参与者获得 $20 Amazon gift card（来源：正文，Section 4.1）。

### 4.2 Data Analysis

两名研究者使用 inductive reflexive thematic analysis（RTA）。他们先独立阅读全部 transcripts，形成初始分析印象；随后在 Google spreadsheet 中对全部 transcripts 进行 open inductive coding，讨论并解决分歧后得到 243 preliminary codes（来源：正文，Section 4.2）。

第二轮分析中，两名作者协作整合 higher-level codes / categories，回到原始摘录中反复校正含义，最终形成五个主题：platform risks、production risks、organizational risks、community risks、technical risks，以及每类风险对应的 coping strategies（来源：正文，Section 4.2）。

### 4.3 Positionality Statement

作者说明研究团队都熟悉 Roblox，来自 prior research 或 personal play，但没有人是 active Roblox creator。这种位置让团队既有平台语境知识，又与创作者实践保持分析距离；因此他们需要认真依赖参与者对技术、经济和社区动态的解释（来源：正文，Section 4.3）。

## 5 Findings

作者将每类风险按三部分组织：先说明 structural conditions，再说明具体 risk events / harms，最后总结 creators 的 coping strategies。五类风险共同说明 Roblox 创作者风险不是孤立事件，而是平台治理、技术设计、劳动市场和社区结构共同塑造的结果（来源：正文，Section 5）。

### 5.1 Platform Risks

Platform risks 来自 Roblox 作为高度封闭平台对技术架构、规则执行、内容审核和收益分配的控制。RCs 特别强调两个结构性条件：opaque and unpredictable moderation system，以及 exploitative monetization structure。这些条件导致 moderation-related creation instability 和 financial exploitation（来源：正文，Section 5.1）。

#### 5.1.1 Moderation-Related Creation Instability

该风险指 RCs 无法确定自己的 games、assets 或 accounts 是否会被突然 flag、remove 或 ban。参与者认为 moderation decisions 经常缺乏清楚理由，appeal process 缓慢、自动化且无回应，导致创作计划、账户安全和收入来源都处于不稳定状态（来源：正文，Section 5.1.1）。

典型例子是 P4 因上传 dollar bill 图片被封号 3 天，担心平台系统可以直接切断其 livelihood；P12 也担心多次无理由 asset violations 会累积到 account termination。这类不确定性带来持续 anxiety 和 emotional burden（来源：正文，Section 5.1.1）。

#### 5.1.2 Financial Exploitation

Financial exploitation 指平台通过多层扣费、不可退还的 paid uploads、较高提现门槛等方式从创作者劳动中抽取价值。P9 提到 Roblox 先从 game earnings 中抽成，DevEx 转换为 USD 时又有折损，之后还需纳税；P17 提到上传 audio file 每个需 100 Robux，但若因 copyright 被下架，Robux 不返还；P7 说自己 8 年里从未达到 30,000 Robux 提现门槛（来源：正文，Section 5.1.2）。

这说明即便创作者为平台贡献内容，较小或不稳定的创作者仍可能无法把劳动转化为现实收入，财务自主权受限（来源：正文，Section 5.1.2）。

#### 5.1.3 Defense

应对 platform risks 时，RCs 使用 secondary accounts 上传高风险 assets，以保护 main accounts；通过 self-censorship 严格避免违反 Terms of Service；向 customer support 申诉；并通过 group payouts 等 financial workarounds 减少平台费用。作者强调这些做法体现了创作者对结构性不稳定的适应，但也说明保护责任被转嫁给个人（来源：正文，Section 5.1.3）。

### 5.2 Production Risks

Production risks 发生在游戏设计、构建、商业化和维护过程中。作者识别出三个结构性条件：precarity of game development and success、informal labor market、limited legal and IP protections。这些条件导致 project failure / abandonment、game clone、labor scams、legal exposure（来源：正文，Section 5.2）。

#### 5.2.1 Project Failure or Abandonment

Roblox 项目常因 burnout、资金不足、缺少规划、法律或市场变化、持续更新压力而中途失败。P3 说自己参与过约 80 个未发布的 games，原因包括开发者 burnout、缺少 community feedback、资金耗尽或原始设计不可行；P17 描述项目完成过半后因资金不足被迫放弃（来源：正文，Section 5.2.1）。

即使游戏成功，也可能迅速失去热度。P4 举例说游戏可能某月赚 $500,000，下一月就“dead”，导致全职依赖 Roblox 的公司和个人无法稳定规划收入（来源：正文，Section 5.2.1）。

#### 5.2.2 Game Clone

Game clone 指他人未经授权复制游戏风格、机制、美术、品牌或核心设计以获利。Roblox 的 IP enforcement 被参与者认为薄弱，原创者即使提交相似性证据也可能得不到支持。P7 认为平台因 imitation games 仍能产生收入而缺乏下架动机，这会损害原创者的 revenue、reputation 和 creative identity（来源：正文，Section 5.2.2）。

#### 5.2.3 Labor Scams

Labor scams 指虚假雇佣或协作安排：创作者完成工作后，雇主或合作者不付款并拉黑。由于 Roblox 劳动力市场高度 informal，缺少 contracts 和 enforceable agreements，年轻或缺乏经验的 RCs 特别容易被“有趣项目”和口头 revenue share 承诺吸引。P9 特别指出，年轻人容易轻信“之后给 20%”之类口头承诺，最后对方消失（来源：正文，Section 5.2.3）。

#### 5.2.4 Legal Exposure

Legal exposure 指 RCs 面对 IP lawsuits、合同纠纷和责任风险时缺乏平台支持和法律能力。P4 认为 Roblox 法律治理像“wild west”，当大型公司认为 UGG 侵犯其 IP 并造成 six figures revenue loss 时，往往直接走 lawsuit / legal action，而不是先通过平台建立合作或纠纷解决（来源：正文，Section 5.2.4）。

P15 还指出未成年人不能在无 guardian permission 情况下被 legally bound，许多 team owners 为避免建立公司和聘请律师，选择 under-the-table arrangements，使创作者和团队都暴露于法律风险（来源：正文，Section 5.2.4）。

#### 5.2.5 Defense

RCs 使用 community support 获取技术帮助和情感支持；通过 player-centered design 平衡 monetization 与 player experience，降低商业失败风险；通过 signing their work 和 distinct style 保护原创性；依靠 Discord 等社区中的 scam investigators / vetting networks 识别骗子；通过长期个人关系 building trust in collaboration（来源：正文，Section 5.2.5）。

### 5.3 Organizational Risks

Organizational risks 出现在 team-based game development 中。Roblox 游戏开发常需要 scripting、building、art、design、management 等多角色协作，但团队往往缺少 formal financial governance 和 formal labor arrangements。作者将结构性条件概括为 unstructured financial control 和 informal labor market（来源：正文，Section 5.3）。

#### 5.3.1 Embezzlement Risk

Embezzlement risk 指 team leaders 或 group owners 可单方面挪用 group funds。Roblox group payout system 让 owners 能控制资金分配和比例，但许多团队缺少合同、账目透明和审批机制。P11 描述 owner 可改变 developers percentages 并私自拿走资金，这与专业公司中的预算、审批、记录机制形成对比（来源：正文，Section 5.3.1）。

#### 5.3.2 Labor Exploitation

Labor exploitation 指 RCs，尤其是 minors 或 informal contractors，在缺少劳动保护、合同和稳定薪酬条件下被过度使用。P4 说 Roblox 把创作者视为独立公司或 contractors，使其没有员工权利，并可能因租金压力每周工作 100 小时。P15 说 under-18 creators 往往被视为 replaceable、paid less，自己小时候曾赚到相当于每天 $1 的收入（来源：正文，Section 5.3.2）。

#### 5.3.3 Team Instability

Team instability 指松散团队中协作者沉默、失联、缺少 commitment 或未完成承诺。P11 描述项目领导和 scripter 完全沉默导致团队不知道该做什么；P6 说很多年轻合作者工作几天后不再回应。这会造成 project delays、wasted effort、abandoned games 和 financial loss（来源：正文，Section 5.3.3）。

#### 5.3.4 Interpersonal Conflict

Interpersonal conflict 源于非正式协作中的 miscommunication、immaturity 和 expectations mismatch。P7 描述付款时对方误以为他会承担 30% cut，结果发生冲突；P15 认为许多 teenage developers 缺乏专业沟通，容易产生 drama。该风险会破坏 trust、coordination 和 morale（来源：正文，Section 5.3.4）。

#### 5.3.5 Defense

RCs 的组织层面防御包括向有合同经验的 peers 寻求 informal legal support；成年后签 contracts 并 negotiate fairer pay；在缺少项目管理时主动 taking on leadership responsibility。作者指出这些方法可短期稳定协作，但也表明平台和组织制度缺位，使创作者承担额外治理劳动（来源：正文，Section 5.3.5）。

### 5.4 Community Risks

Community risks 来自 creator communities 和 player communities 中的持续社交互动。结构性条件包括 prominence and visibility in a youth-dominated audience，以及 absence of strong community governance。高曝光度让 RCs 容易受到粉丝、同伴或恶意群体关注，而 Discord 等第三方空间的治理并不稳定（来源：正文，Section 5.4）。

#### 5.4.1 Extortion

Extortion risk 指恶意行为者利用 leaked personal data、Robux wealth 或创作者身份进行 coercion / blackmail。P7 提到一次 data breach 后，一群青少年针对有大量 Robux 的 developers 进行勒索，甚至威胁或实施 swatting。这显示技术泄露可升级为线下人身安全威胁和经济勒索（来源：正文，Section 5.4.1）。

#### 5.4.2 Privacy Breach

Privacy breach 指个人信息被未经授权曝光或传播。由于 Roblox chat heavily moderated，RCs 常转向 Discord 沟通，但第三方平台也带来 personal details sharing、doxxing、identity exposure 等风险。P7 说 large developers 通常不愿公开身份，因为年轻受众可能主动寻找并曝光他们；P12 担心黑客通过 IP address 和 location 造成现实威胁（来源：正文，Section 5.4.2）。

#### 5.4.3 Reputation Risk

Reputation risk 指他人复制、歪曲或盗用创作者风格和身份，使公众对原创者产生负面联想。P7 说其他人复制其风格制作充满 in-app purchases 和 jump scares 的 cash grab games，导致玩家开始把这种风格与剥削性设计联系起来，损害其 creative identity 和 reputation（来源：正文，Section 5.4.3）。

#### 5.4.4 Defense

主要防御是 minimizing exposure，即保持匿名、减少 paper trail、避免公开身份。P15 提到许多 kid creators 希望匿名，因为害怕被 doxxed；P7 也说许多 big developers 会保持极少的个人信息痕迹（来源：正文，Section 5.4.4）。

### 5.5 Technical Risks

Technical risks 来自游戏开发的技术性以及 Roblox 平台架构。结构性条件包括 exploitable platform security design、insecure or easily manipulated asset storage systems、unstable or disruptive platform update cycles。具体风险包括 security risk、asset theft、unexpected feature breakage（来源：正文，Section 5.5）。

#### 5.5.1 Security Risk

Security risk 包括 client-server exploits、malicious script injections 和 unauthorized data access。P15 描述 Roblox 早期 filtering-disabled servers 保护较弱，客户端可强制注入 scripts 并被服务器处理，可能展示不适合儿童的内容。虽然平台更新降低了风险，但 exploiters 仍可通过 scripts 中的 tiny vulnerabilities 破坏整个系统；账号封禁也不总有效，因为攻击者可快速创建新账号（来源：正文，Section 5.5.1）。

#### 5.5.2 Asset Theft

Asset theft 指通过技术漏洞或 asset system manipulation 复制 clothing designs、audio、models 甚至游戏资产。P14 说 asset URL / ID 可帮助他人找到 original template，复制并重新上传；如果 bot 发现某账户销量高，就会自动复制其设计。P11 也提到 popular developers 和高 Robux 收入项目是资产盗窃目标（来源：正文，Section 5.5.2）。

#### 5.5.3 Unexpected Feature Breakage

Unexpected feature breakage 指 Roblox 平台更新改变、废弃或删除功能，导致已有游戏功能损坏。P20 举例说 Roblox 改变 shared music 的使用规则后，原本可被任何人使用的音乐变为只有 owner 可用，影响了许多游戏。频繁 backend / platform updates 会破坏游戏稳定性和可用性（来源：正文，Section 5.5.3）。

#### 5.5.4 Defense

RCs 通过 hackproofing scripts 防止 backdoor exploits；一些 former exploiters 也会转向 anti-exploiter efforts，利用内部知识帮助修补游戏漏洞。P15 作为 former exploiter，被邀请帮助 patch game defenses，而非单纯被封禁（来源：正文，Section 5.5.4）。

## 6 Discussions

作者将发现放回 broader creator safety 和 platform governance 讨论中，强调 UGG game creators 的风险具有技术、组织和年轻化三重特殊性，并提出面向平台、社区、创作者和政策制定者的解决方向（来源：正文，Section 6）。

### 6.1 Risk Landscape of Game Development: Technical, Organizational, and Youthful Dimensions

作者认为 Roblox creators 与 social media creators 共享 harassment、doxxing、blackmail、stalking 等风险，但 UGG 场景通过三个维度放大风险。第一是 technical intensity：游戏开发需要代码、交互系统、server-side logic 和 assets，因此攻击面更大，technical vulnerabilities 可与 harassment / abuse 结合。第二是 team-based production：许多游戏像 small-scale studios，需要协作和资金分配，缺少治理会导致 embezzlement、withheld payment 和 labor exploitation。第三是 youthful precarity：Roblox 用户和创作者年轻化，未成年人既容易被剥削，也可能因经验不足导致团队不稳定（来源：正文，Section 6.1）。

### 6.2 Risks from Platform Design and Governance Gaps

作者指出，Roblox 的 moderation 和 monetization 机制本身会生成风险。Opaque moderation 可导致 false positives、unclear flags、asset removal、account suspension，带来 livelihood shocks 和 chronic stress；stacked fees、high payout thresholds、non-refundable upload costs 加重 financial precarity（来源：正文，Section 6.2）。

治理缺口还体现在团队资金、IP dispute 和劳动保护上。Roblox 缺少 structured payment systems，使 group owners 可转移或扣留收入；缺少 IP dispute-resolution process，使大型公司更可能直接起诉 individual RCs。创作者通过 scammer vetting、informal contract negotiation、self-censorship 等方式补位，但这体现了 structural asymmetry：平台获益，而创作者承担过多 safety、security 和 autonomy 保护责任（来源：正文，Section 6.2）。

### 6.3 Towards Solutions

作者建议多层次干预。平台层面，Roblox 应提高 moderation transparency、提供 timely appeals、financial safeguards、escrow payments、refundable uploads、structured IP dispute resolution、youth-appropriate labor protections、parental consent mechanisms、age-specific contracts 和 baseline pay standards（来源：正文，Section 6.3）。

技术层面，平台应提供 automated bug-finding 和 exploit-detection tools、static analysis、runtime anomaly detection、更安全的 game execution environments、严格 server-side checks、permissions-based asset visibility、watermarking、optional obfuscation，以及 security-focused starter templates（来源：正文，Section 6.3）。

社区层面，平台可支持 community-driven moderation APIs、scammer reporting tools、contract templates、financial guidance、legal-literacy materials 和 youth-safe learning spaces。创作者层面，training on safety、contracts、financial literacy、peer mentorship 以及 Roblox 官方学习路径中的 client-server trust boundaries / threat models 可帮助创作者从 reactive survival tactics 转向 proactive practices。政策层面，作者建议将 child labor、IP 和 platform regulations 适配 UGG ecosystems，并要求 payout audits 和 transparent IP dispute-resolution processes（来源：正文，Section 6.3）。

## 7 Limitations

作者承认三点限制。第一，样本全部是 U.S.-based Roblox creators，受 funding 和 IRB 限制，跨文化、跨监管环境的适用性有限。第二，研究只关注 Roblox 一个 UGG platform，其他平台因技术架构、变现和治理不同，风险表现可能不同。第三，样本中未成年人数量很少，尤其缺少 16 岁以下创作者；且未成年人访谈时 guardian 在场，可能限制其谈论敏感话题。第四，访谈研究依赖 self-reported accounts，可能存在 recall bias；作者目标是 analytic depth，而非 statistical generalization（来源：正文，Section 7）。

## 8 Conclusion

论文通过 20 名 RCs 的访谈表明，Roblox game creators 的 digital risks 由 technical intensity、organizational precarity 和 youthful demographics 共同塑造，生成 platform、production、organizational、community 和 technical 五类风险。虽然创作者通过个人和社区策略展现 resilience，但这些策略同时揭示了结构性不对称：在平台保护不足时，创作者被迫承担过多自我保护责任。作者呼吁 platforms、communities 和 policymakers 协同行动，为 game creators 建立更强保护（来源：正文，Section 8）。

## Ethical Considerations

研究获得 IRB 批准，参与者提供 written and verbal informed consent，可跳过问题或随时停止。对 13-17 岁参与者，研究团队获取 parental permission，通过 guardian 安排访谈，并要求 parent / guardian 在场。PII 仅用于 scheduling 和 compensation，补偿后删除；分析和报告使用 pseudonyms，quotes 中识别性细节被删改；音视频仅用于转录，转录和核查后删除（来源：正文，Ethical Considerations）。

作者还说明，披露 coping strategies 可能让恶意者学习，但更重要的伦理责任是帮助创作者共享防御经验、提升安全意识，并为平台治理和安全工具改进提供依据（来源：正文，Ethical Considerations）。

## Open Science

作者将 interview protocol、codebook 和 screener survey 发布在 Zenodo，DOI 为 `10.5281/zenodo.17926420`。由于 IRB 与 participant confidentiality 要求，interview transcripts 不公开（来源：正文，Open Science）。