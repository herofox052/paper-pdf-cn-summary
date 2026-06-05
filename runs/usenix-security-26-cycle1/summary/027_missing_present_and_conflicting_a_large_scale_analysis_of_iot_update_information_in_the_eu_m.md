## 总体概括

这篇文章的大致领域是 Consumer IoT security、软件/固件安全更新透明度，以及欧盟市场中的在线零售合规性。它要解决的问题是：消费者在购买 IoT devices 时，能否从 online stores、manufacturer websites 或 EPREL 这样的 centralised database 中获得可靠的 update support duration 信息。

研究动机来自多个监管趋势：荷兰 ACM 已要求主要在线零售商披露智能设备更新支持信息，英国 PSTI Act 要求制造商向消费者披露支持期限，欧盟 Cyber Resilience Act 将在 2027 年 12 月全面适用并要求披露 security support period，EU Energy Labelling Regulation 则已经要求 smart TVs 的 software/firmware support duration 进入产品信息表和 EPREL 数据库（来源：正文，Section 1）。

作者的核心方法是对欧洲经济区 EEA 市场进行大规模实证测量：手工检查 4,480 个 product pages 来判断是否存在 update duration disclosure；再抓取 29,587 个页面量化披露比例与持续时间；最后对 272 个 devices 比较 retailer、manufacturer website 与 smart TVs 的 EPREL database 信息一致性（来源：Table 1）。论文总体声称分析了 34,187 个 product pages，覆盖 local retailers、EU Amazon sites 与 Temu（来源：Abstract）。

重要发现包括：Dutch retailers 在监管影响下可为部分设备提供 15.2% 到 91.5% 的更新期限信息，而 Amazon 虽有专门字段却只有约 0.4% 的产品给出具体日期，Temu 完全没有相关信息；smart TVs 因 EU Energy Labelling Regulation 覆盖，披露率更高但仍不一致；同一设备在 retailer、manufacturer 与 EPREL 之间经常出现 missing、present 和 conflicting information，且 retailer 往往比 manufacturer 标注更短的支持期限（来源：Abstract；Table 3；Table 4；正文，Section 6）。

## 1. Introduction

论文指出，IoT devices 即使发布时具备安全功能，也会在生命周期中暴露新漏洞；如果没有 timely security updates，这些设备可能成为大规模攻击入口。因此，security updates 不只是最佳实践，而是修补已部署设备安全漏洞的核心机制（来源：正文，Section 1）。

作者强调，update support duration 类似产品保修期，应在购买时清楚披露，帮助消费者把安全维护期限纳入购买决策，也促使制造商延长支持期。文章讨论了多个监管背景：US Cyber Trust Mark 预计将 update support duration 纳入标签；UK PSTI Act 自 2024 年 4 月起要求制造商披露支持期限；EU CRA 将要求制造商披露 security support duration，并要求更新至少覆盖预期使用期且不少于五年；EU Energy Labelling Regulation 已要求 smart TVs 提交 software/firmware support duration 至 EPREL（来源：正文，Section 1）。

论文提出三个 research questions：第一，EU online stores 在多大程度上提供 IoT update support duration 信息；第二，提供信息的设备比例是多少，期限分布如何；第三，retailer、manufacturer website 与 smart TVs 的 EPREL database 之间的信息是否一致。研究对象包括 IP cameras、smart printers、smart speakers、smart TVs 和 smart watches（来源：正文，Section 1；Table 1）。

主要贡献是：首次对欧洲 online stores 的 update information provisioning 做大规模分析；发现 Dutch online stores 与 smart TVs 的监管措施确实提高了可见性，但仍存在显著合规缺口；比较 online stores、manufacturer websites 与 EPREL 后发现 manufacturer websites 上的信息可用率只有 18% 到 50%，而 smart TVs 的 EPREL 约有 80% 信息可用；并揭示不同来源之间存在大量冲突（来源：正文，Section 1）。

## 2. Related Work

### Disclosure of IoT Update Information

已有研究规模较小，且多聚焦 manufacturer disclosure。FTC 对 184 个设备制造商网页的检查发现，约 89% 没有披露 software update duration；另一个学术研究分析 417 个设备，发现只有部分 product pages 有有效信息；Privacy International 检查 21 个 manufacturers 后也发现多数披露不清或缺失。本文区别在于把重点放在 consumers 实际购买时接触的 online stores，并将样本规模扩展到欧洲市场的大量 product pages（来源：正文，Section 2）。

### Consumer Preferences for IoT Updates

相关用户研究表明，消费者期望不同类别设备获得合理期限的安全更新，并且 update duration information 会影响购买选择。已有调查显示，update duration information 可解释购买选择中 8% 到 35% 的方差；也有研究发现消费者愿意为 lifetime updates 相比 5-year support 支付更多。本文不研究消费者偏好，而是研究购买点是否提供这类会影响选择的信息（来源：正文，Section 2）。

### Transparency and Disclosure Mandates

作者把 update duration disclosure 放在更广泛的 transparency regulation 背景下讨论。GDPR 相关研究显示，形式合规不一定带来实质透明；mandated disclosure 可能被企业规避、被消费者忽略，或因信息过载失效。本文将这些担忧扩展到 consumer IoT，认为 retailer、manufacturer 与 centralized database 之间的矛盾说明单靠透明度要求会产生 missing、fragmented、unreliable information（来源：正文，Section 2）。

### STS and Socio-Legal Perspectives

论文还借用 supply chain transparency 与 digital governance 的视角。作者区分 visibility 和 disclosure：制造商可能拥有 update duration 信息却没有披露；即便披露，也可能没有传播到消费者购买时使用的 retail channels。平台的设计选择也可能构成 strategic disclosure，即企业基于成本、收益和风险选择性披露（来源：正文，Section 2）。

## 3. Methodology

本节说明三个研究问题的测量流程。作者将研究范围限定在 EEA 的 30 个国家，并选择五类流行 consumer IoT devices：IP cameras、smart printers、smart speakers、smart TVs 和 smart watches（来源：正文，Section 3）。

### 3.1 Web Store Data Collection

作者使用 Similarweb 识别各国流行 online stores，并补充 Google search 来查找 Similarweb 数据缺失国家的本地平台。最终得到 22 个 local online stores、7 个 Amazon websites，以及跨欧洲流行的 Temu。Temu 虽然 URL 相同，但可选择 29 个 EEA 地区；作者逐一分析这些 regional versions，但统计时将 Temu 视作一个 website（来源：正文，Section 3.1）。

#### 3.1.1 Product Category Page Identification

作者为每个网站识别五类设备对应的 product category pages，而不是直接搜索关键词，因为搜索结果可能混入配件、假摄像头或其他无关商品。如果没有专门类别，作者使用最近似类别并施加过滤条件，例如通过 WiFi connectivity 从 speaker category 中筛选 smart speakers（来源：正文，Section 3.1.1）。

### 3.2 Evaluating Provisioning: Manual Analysis of Online Stores

为回答 RQ1，作者手工检查每个网站、每类设备的前 20 个 product links，判断是否存在 update duration 相关信息。product page 被作为分析单位，因为这是披露合规与消费者购买决策的主要接触点；即便同一设备因颜色、seller 或 bundle 出现多个页面，也被单独计入，以避免漏掉信息差异（来源：正文，Section 3.2）。

### 3.3 Characterizing Update Durations: Large Scale Analysis

为回答 RQ2，作者只抓取前一步发现存在 update support duration 信息的网站和设备组合。每个 category 最多抓取前 50 页列表，每页通常包含约 20 到 30 个 product links；随后保存 HTML，并用 BeautifulSoup 提取 title、price、brand、model details 以及产品信息字段。作者还对每个 website-device type 组合随机检查 25 个 listings，总计手工验证 1,325 个 product pages，以确认 scraping 没有漏掉 update information（来源：正文，Section 3.3；Figure 1）。

### 3.4 Comparison Across Sources

为回答 RQ3，作者比较三类来源：两个 Dutch retailers 之间的信息、retailer 与 manufacturer websites 之间的信息，以及 smart TVs 的 retailer/manufacturer 与 EPREL database 信息。制造商网页通过 Google 搜索 manufacturer 和 model 找到，如果产品页没有 update details，再加上 “update support duration” 搜索独立页面。manufacturer website 分析于 2025 年 3 月进行（来源：正文，Section 3.4；Figure 2）。

抽样策略是 stratified sampling：每类设备选择 update information 覆盖率最高的 online store，将 listings 分为有信息和无信息两组，每组至少随机抽取 25 个设备，并尽量覆盖不同 manufacturers；如果 manufacturer 数不足 25，则补充随机设备。这使每类设备至少有 50 个 devices 用于 manual validation（来源：正文，Section 3.4；Figure 2）。

## 4. Provisioning of Update Duration Information on EU Online Stores

本节回答 RQ1：不同类型 online stores 是否提供 update duration information。总体结论是，local retailers、Amazon 与 Temu 的差异很大，且两个监管场景最明显：荷兰 bol.com 对五类设备均提供相关字段，smart TVs 在本地零售商中普遍存在 update information（来源：Table 2；正文，Section 4）。

### 4.1 Local Online Stores

30 个 EEA 国家中，22 个国家有排名前五的 local online store；由于 bol.com 同时服务 Belgium 和 Netherlands，作者按国家/配送地点分别分析，得到 21 个 unique local online stores。Table 2 显示，五个网站没有销售部分设备类型；在销售设备的情况下，smart TVs 的 update information 出现在所有 local stores，而 Dutch bol.com 对所有五类设备均提供 update information。作者认为这可能分别受到 EU Energy Labelling Regulation 和 Dutch ACM intervention 影响（来源：Table 2；正文，Section 4.1）。

### 4.2 Amazon Stores

作者分析了 7 个 Amazon sites：amazon.co.uk、amazon.com、amazon.de、amazon.es、amazon.fr、amazon.it 和 amazon.nl。手工分析显示，European Amazon websites 都有 update support duration provisioning 字段，但 amazon.com 虽在 6 个 EEA 国家流行，却在检查的 100 个 devices 中没有任何 update information。后续定量分析显示，Amazon 的字段存在并不等于有用披露（来源：正文，Section 4.2）。

### 4.3 Chinese Online Store - Temu

Temu 在 EEA 国家中广泛流行，30 个国家中除 Liechtenstein 外均可选择对应 region。作者分析了 29 个 regional versions 的 IP cameras、smart speakers 和 smart watches；当时 Temu 不销售 smart TVs 和 smart printers。对每类设备前 20 个 listings 的手工检查发现，所有 Temu regional versions 均没有 update information（来源：正文，Section 4.3）。

## 5. Quantifying Update Support Durations

本节回答 RQ2：有多少产品给出 update duration，以及期限如何分布。作者抓取 bol.com、coolblue.nl、6 个 EU Amazon websites，以及各地 smart TVs 的相关页面；其中 bol.com 和 coolblue.nl 提供 duration，Amazon 提供 date 字段（来源：正文，Section 5；Table 3）。

对 smart TVs 之外的四类设备，bol.com 的 update duration 覆盖率为 IP cameras 61.7%、smart printers 33.1%、smart speakers 55.2%、smart watches 64.0%；coolblue.nl 分别为 77.0%、0.0%、17.8%、91.5%。Amazon 各站点大多没有具体日期：总体上 70.4% 的 product links 没有 update support duration field，29.3% 有字段但显示 Unknown，只有 0.3% 给出具体 date；四类设备和六个 EU Amazon sites 中仅 51 个 product links 指定日期（来源：Table 3；正文，Section 5）。

Amazon 的具体日期还存在异常：数据收集从 2024 年开始，但 18 个 links，即 35.3%，给出的 “Guaranteed software updates until” 日期是 2023 年或更早；两个 links 给出 2083 年；其余日期在 2026 到 2031 年之间，最常见的是 13 April 2030，占 41.2%，即 21 个 links（来源：正文，Section 5）。

Smart TVs 是特殊情况，因为 Commission Delegated Regulation (EU) 2019/2013 要求 electronic displays 在 product information sheets 中披露 software/firmware update support duration。所有 local online stores 和 EU Amazon websites 都以某种形式提供 smart TV update information，但格式差异很大：部分网站链接 PDF product information sheets，Amazon 的 sheets 以图片形式存在，较难搜索；其他网站通过 energy rating label 的 QR code 指向 EPREL 页面（来源：正文，Section 5）。

Smart TVs 的 product information sheet 覆盖率差异显著：otto.de、elko.is、mall.sk 达到 100%，bol.com 为 97.6%，amazon.de 为 91.8%，skroutz.cy 为 97%，skroutz.gr 为 91%；低覆盖包括 1a.lv 的 19.8%、cdiscount.com 的 21%、kaup24.ee 的 33.3%、amazon.nl 的 37.9%、amazon.co.uk 的 41.2%。监管要求常对应 8 年更新期，部分网站上高达 93.5% 的 TVs 标注 8-year update period（来源：Table 4；正文，Section 5）。

## 6. Comparison Across Sources

本节回答 RQ3：不同来源的 update support duration 是否一致。作者排除 Amazon，因为其有效信息比例过低；重点比较 Dutch retailers、manufacturer websites 和 smart TVs 的 EPREL database。总体发现是：不仅信息经常缺失，而且同一设备在不同来源之间经常给出不同期限（来源：正文，Section 6）。

### 6.1 Comparison between Dutch Retailers

bol.com 和 coolblue.nl 都以从 introduction date 起算的月数呈现支持期，同时包含 introduction year 和 introduction month 字段。作者先比较整体 duration distribution，再识别两个网站上共同销售的具体 model，并去重颜色、材质和 bundle 变体后比较相同 model 的 duration（来源：正文，Section 6.1）。

#### 6.1.1 IP Cameras

bol.com 上有 1,190 个 IP cameras，来自 247 个 brands；其中 61.7% 即 735 个包含 update support information，但只有 36.2% 同时有 duration、introduction year、introduction month 三个字段。coolblue.nl 的样本较小，有 48 个 cameras、10 个 brands，但约 80% 具备三项字段。两个平台最常见的支持期是 12 和 24 months（来源：正文，Section 6.1.1；Figure 3）。

品牌内部也不稳定：bol.com 上 50 个 brands 至少有三个 cameras，其中 16 个 brands 的 duration 完全一致，34 个 brands 存在差异，标准差最高达到 27.7 months；coolblue.nl 上 Ring 和 Google 分别稳定为 24 和 36 months，但 Eufy 和 TP-Link 存在变化。coolblue.nl 中 price 与 update duration 存在小但显著的负相关，r = -0.27，p < 0.01，这与高价设备应获得更长支持的直觉相反（来源：正文，Section 6.1.1）。

在相同 model 层面，作者识别出 38 个同时出现在 bol.com 和 coolblue.nl 的 IP camera models，其中 24 个在两个网站都有 update information；12 个一致，12 个冲突。所有 7 个 Ring cameras 的信息都不一致，TP-Link 的 7 个 cameras 中有 3 个只在一个网站有信息、3 个一致、1 个不一致（来源：正文，Section 6.1.1）。

#### 6.1.2 Smart Speakers

bol.com 上有 127 个 smart speakers，55.1% 有某种 duration data，34.6% 三个字段完整；coolblue.nl 上有 79 个 devices，complete information 只有 15.2%，58.2% 缺失 update field，24.1% 标为 Unknown。bol.com 最常见 duration 是 24 months、12 months 和 36 months，比例分别为 18.1%、17.3% 和 14.2%，另有 2.4% 标注 7 years（来源：正文，Section 6.1.2；Figure 4）。

相同 model 比较中，只有 10 个 smart speaker models 同时出现在两个网站；其中只有 2 个在两边都有 update information，而且两者均冲突：bol.com 标 24 months，coolblue.nl 标 60 months（来源：正文，Section 6.1.2）。

#### 6.1.3 Smart Watches

bol.com 上有 1,152 个 smart watches，64% 有 update support information，但只有 10 个 devices 三个字段齐全，且都来自 TCL。coolblue.nl 上有 319 个 smart watches，91.5% 有 duration，几乎全部有 introduction year，但没有 introduction month。两个平台常见 duration 包括 24、48 和 60 months（来源：正文，Section 6.1.3；Figure 5）。

bol.com 上 54 个 brands 至少有两个 watches，覆盖 58.7% 的 devices；品牌间差异显著，Apple 范围为 12 到 60 months，平均 49.4，Garmin 平均 41.8；Kruskal-Wallis test 显示品牌差异显著，H(676) = 476.13，p < 0.001。bol.com 中 price 与 update duration 存在中等正相关，r = 0.356，p < 0.01（来源：正文，Section 6.1.3）。

相同 model 层面，44 个 smart watch models 同时出现在两个网站；16 个信息一致，18 个 duration 冲突。即使同一 retailer 内部也有矛盾：bol.com 上 30 个 Apple Watch Ultra listings 中，13 个标 24 months，17 个标 48 months；54 个 Apple Watch Series 10 listings 中，53 个标 60 months，1 个标 24 months（来源：正文，Section 6.1.3）。

### 6.2 Between Retailers and Manufacturer Websites

作者进一步检查 manufacturer websites，以判断 retailer duration 是否来自制造商。每类设备抽取有 retailer update information 和无 retailer update information 的样本。总体发现是 manufacturer websites 的披露率也很低，且 retailer 通常标注比 manufacturer 更短的期限（来源：正文，Section 6.2）。

#### 6.2.1 IP Cameras

50 个 IP cameras 中，21 个即 42% 在 manufacturer website 上有 update information。coolblue.nl 有信息的 25 个 devices 中，15 个也在 manufacturer website 有信息；coolblue.nl 无信息的 25 个 devices 中，6 个在 manufacturer website 有信息。两边都有信息的 15 个 devices 中，只有 3 个一致；其余 12 个不一致，其中 11 个 manufacturer 标注更长（来源：正文，Section 6.2.1）。

#### 6.2.2 Smart Printers

50 个 smart printers 中，只有 12 个即 24% 在 manufacturer website 上有 update support information；其中 8 个在 bol.com 也有信息，4 个在 bol.com 没有。样本中只有 HP 和 Oki 两个 brands 提供 manufacturer-side update information。HP 通常声明 firmware updates support 为 36 months from date of purchase，但 bol.com 上 7 个 HP printers 多数标 24 months，只有一个标 36 months，另一个标 60 months。Oki 也存在 bol.com 标 36 months，而 manufacturer statement 表示可能支持到产品 end-of-life 后最多 5 年的差异（来源：正文，Section 6.2.2）。

#### 6.2.3 Smart Speakers

50 个 smart speakers 中，只有 9 个即 18% 在 manufacturer website 上有 update support information，来自 24 个 manufacturers 中的 5 个；其中 6 个在 bol.com 也有信息。9 个中只有 1 个把信息直接放在 product listing，其他 8 个放在独立页面。Google Nest 声明至少 5 years from sale on US Google Store，但 bol.com 上 Google 设备为 12 到 36 months；Sony 的一个 speaker 在 bol.com 标到 January 2023，而 manufacturer website 承诺到 December 2024；Loewe 两边都写 2 years，但 manufacturer website 额外说明会在 model 上市后 8 年内免费提供 latest available security update（来源：正文，Section 6.2.3）。

#### 6.2.4 Smart Watches

50 个 smart watches 中，25 个即 50% 在 manufacturer website 有 update information。coolblue.nl 有信息的 25 个 watches 中，10 个 manufacturer website 也有信息；coolblue.nl 无信息的 25 个 watches 中，15 个 manufacturer website 有信息。在两边都有信息的 10 个 watches 中，6 个一致，3 个 coolblue.nl 更长，1 个 coolblue.nl 更短。manufacturer-side 信息有 16 个直接出现在 product listing，9 个在独立网页（来源：正文，Section 6.2.4）。

综合四类非 TV 设备，manufacturer websites 上 update information 的可见率在 18% 到 50% 之间。作者认为，这说明 retailer 并不只是被动转发 manufacturer data；retailer 标注的较短 duration 可能影响消费者判断，并降低信息的可用性（来源：正文，Section 6.2.4）。

### 6.3 Comparison of Retailers, Manufacturers and Database for Smart TVs

smart TVs 的情况更复杂，因为有 EU Energy Labelling Regulation 和 EPREL database。作者检查 72 个 smart TVs，其中 47 个来自 bol.com 上有 update information 的 manufacturers，25 个是 bol.com 无 update information 的随机 devices。结果显示，只有 25 个 TVs 即 34.7% 在 manufacturer website 上有 update information；其中 13 个通过 product sheet 提供，8 个通过 QR code 指向 EPREL，4 个两者都有（来源：正文，Section 6.3）。

另外 47 个即 65.3% 的 TVs 在 manufacturer website 没有 update information；其中 3 个有 product information sheet 但 update field 为空，2 个有 QR code 但 EPREL 表示该设备信息不可用。按 manufacturer 看，27 个 manufacturers 中，3 个只对部分 TV models 提供信息，7 个对样本中所有 models 提供，17 个完全不提供（来源：正文，Section 6.3）。

#### 6.3.1 Validation of Centralised Database

EPREL 是 EU Energy Labelling Regulation 下的 central European Product Registry，manufacturers/importers 必须上传 product information sheet；消费者可通过 brand/model 或 registration number 查询，energy labels 上也有 QR code 指向相关信息。Ecodesign Regulation 2019/2021 还要求 firmware latest available version 和 security updates 在该 model 最后一台投放市场后至少 8 年免费可用（来源：正文，Section 6.3.1）。

作者对 manufacturer website 缺少 product sheet 或 update information 的 42 个 devices 手工检查 EPREL，发现 34 个在 EPREL 上有 update information。这意味着 15 个 manufacturers 的 20 个 devices 信息在 centralised database 中存在，但 manufacturer website 没有任何链接。另有 8 个 TVs 即使在 EPREL 中也没有 update information（来源：正文，Section 6.3.1）。

对于 8 个同时在 bol.com 与 EPREL 有信息的 TVs，bol.com 标注从 1 到 5 years 不等，而 EPREL product information sheet 均为 8 years。一个 Samsung TV model 的例子中，bol.com 写 “at least 2 years”，EPREL 写 8 years，Samsung website 写 at least 5 years。作者认为这些表述在逻辑上都可能是 “minimum” 而非直接矛盾，但对消费者购买决策而言会造成严重混乱（来源：正文，Section 6.3.1）。

## 7. Discussion

论文认为，EU online stores 是消费者购买 IoT devices 时接触安全更新信息的关键界面。Temu 完全没有 update information；Amazon 与部分 EU local retailers 有披露但不稳定；Dutch ACM intervention 和 EU Energy Labelling Regulation 与较高披露率相关，但并未保证信息完整或一致（来源：正文，Section 7）。

RQ2 的定量结果显示，Amazon 即便每页有专门字段，也只有 0.4% 的产品给出 update information；bol.com 的覆盖率为 33% 到 64%，coolblue.nl 为 15.2% 到 91.5%，取决于 device type；smart TVs 在 local retailers 和 6 个 Amazon EU sites 中覆盖最好，因为 energy ratings 要求包含相关信息（来源：正文，Section 7；Table 3；Table 4）。

RQ3 的比较结果显示，同一 device 在 online stores、manufacturer websites 和 EPREL database 中经常有不同 duration。manufacturer websites 上的信息只有 18% 到 50%；EPREL 在 smart TV 样本中约 81% 有 update information。作者据此认为，透明度要求如果没有统一机制和执法，很容易产生可靠性问题（来源：正文，Section 7）。

### Conflicting Minimum Update Durations

作者总结了两类 inconsistency：一是某个来源有信息而其他来源没有，说明信息传播不完整；二是不同来源给出不同 minimum update durations。Dutch retailers 经常比 manufacturer websites 写更短期限，虽然 “at least two years” 与 “at least five years” 在形式上未必冲突，但会系统性低估支持期，影响消费者选择（来源：正文，Section 7）。

作者还指出，retailer statement 可能具有更直接的法律意义，因为消费者与 retailer 形成购买合同。EU revised Product Liability Directive (2024/2853) 将在 2026 年 12 月生效，并把软件更新或 cybersecurity patches 缺失纳入潜在责任背景；在这种环境下，retailer 可能基于自身 liability risk 选择更保守的 duration，而不是被动复制 manufacturer data（来源：正文，Section 7）。

### Policy and Regulatory Context

作者比较不同监管环境的效果：UK PSTI Act 看起来影响有限，因为 amazon.co.uk 和 manufacturer websites 上的信息仍很少；Dutch ACM intervention 与 smart TV energy labelling regulation 则与较高可用性相关。但信息仍经常缺失、来源之间不一致，且作者没有看到明显的跨国家 spillover effect。Amazon 已有在 EU storefronts 显示该字段的基础设施，但不同国家站点之间并没有稳定同步，例如 amazon.nl 与 amazon.de 的可用性不同（来源：正文，Section 7）。

### Consumer Advocacy

论文认为 consumer groups 已经强调 security update transparency，例如 BEUC 和 Which?，但 advocacy 本身不足以解决问题。作者建议 civil society organizations 可以聚合 retailer 和 manufacturer 的 update information，辅助 regulatory enforcement，并在 point of sale 层面推动准确性和一致性（来源：正文，Section 7）。

### Recommendations

作者建议不要把 regulation 视为 silver bullet，而要配合 enforcement、market surveillance 和 active monitoring。CRA 要求 manufacturers 提供 security support period 信息，但 UK PSTI Act 的效果说明披露义务本身不保证合规。Dutch ACM 和 smart TV energy regulation 的经验显示，直接监管、零售商沟通与市场监督对实际披露更有效（来源：正文，Section 7）。

技术层面，作者建议开发 APIs、widgets 或第三方 aggregation tools，使 update information 能一致显示并被复用。展示方式上，manufacturer 应同时采用两种模式：购买前在 product listings 直接显示 update details，购买后维护 centralized repository，并从每个 product page 链接过去（来源：正文，Section 7）。

### Limitations

研究的数据收集期为 2024 年 12 月到 2025 年 5 月，处于监管过渡期：UK PSTI Act 已自 2024 年 4 月生效，CRA 已于 2024 年 12 月生效但主要义务要到 2027 年 12 月才适用。因此本文不能评估未来 CRA compliance，只能提供一个当前市场披露基线（来源：正文，Section 7）。

样本聚焦平台排序中较受欢迎的设备，可能不代表长尾产品；但作者认为，除 Dutch retailers 和 smart TVs 外几乎接近零合规，长尾设备不太可能显著更好。另一个限制是不存在 ground truth：manufacturer disclosure 看似权威，但 retailer 与消费者签约，retailer disclosure 可能更具直接法律影响。论文只分析 claims about duration，而没有验证实际更新是否按承诺提供；这一点需要多年后才能检验（来源：正文，Section 7）。

## 8. Conclusion

论文总结说，作者分析了 EEA online stores 中 IoT update duration information 的可用性，发现尽管已有政策努力，update information 仍经常缺失，且 retailer 与 manufacturer 之间不一致。研究表明，监管可以提高 visibility，但要让消费者真正获得准确、可信、可比较的信息，还需要更强的 compliance checks 和能公开、统一呈现 update information 的系统机制（来源：正文，Section 8）。

## A. Ethical Considerations

研究已获作者机构 Ethics Review Board 批准，并按 Menlo Report 原则评估。数据来自公开 product pages、manufacturer websites 与 disclosure materials，不涉及消费者个人数据，也未访问 proprietary 或 confidential manufacturer data。作者采用下载页面后离线 scraping、rate limiting 和分布式时间安排来降低对 retailer servers 的负载；研究报告侧重 aggregate patterns 和 policy implications，而不是批评具体零售商或制造商（来源：Appendix A）。

## B. Open Science

作者表示支持 open science，并将本研究收集的网站数据共享在 Figshare，以便其他研究者复现、验证和扩展分析（来源：Appendix B）。