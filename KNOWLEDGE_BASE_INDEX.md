# 知识库总索引 v1.0（仓库版）

编制日：2026-12-16（Asia/Shanghai）。读者：Grok bot（知识库问答）与项目成员。本文件是项目存储里「知识库总索引 v1.0」的仓库版：章节与表格保持原样，**路径已改成相对于本仓库根目录的真实路径**；仓库里没有的文件**保留它在项目存储中的原路径**，并标注「**未入库**」（＝仅在项目存储/Mac mini，仓库里没有，不要当作可读取的文件，也不要凭空补内容）。

**仓库状态标记：** §3 逐文件表最后一列「仓库状态」；其他章节在路径后加〔未入库〕或〔部分入库〕。路径写成 `…/文件名` 表示与前一个路径同目录。**原索引中凡是写 `docs/…` 的路径，如果文件已入库，这里已改成仓库实际路径**（多数仍在 `docs/`，少数在 `tools/`、`methods/`、`reports/`、`history/`、`indicators/`、`profit/` 或根目录，见 §7）。

原索引覆盖项目存储 `docs/` 下全部 360 个文件（含索引本身、同名 csv 和 bot prompt）。**其中 107 个已入库（含本索引、csv 和 prompt 三个文件），253 个未入库。** 同内容的 csv 版逐文件索引：`index/knowledge-base-index-v1.0.csv`（比原版多「仓库状态」「原存储路径」两列）。含密钥的目录不进知识库；`internal/` 是工作目录，只在背景说明里被提到，不在索引范围。

**用法：** 先读 §1 概念，再用 §6 问题路由表找文件；需要确认某文件是不是最新、能不能当依据，查 §3 的「版本」「状态」列；想知道某叙事某层有没有报告，查 §4 矩阵；遇到数字对不上，先查 §5。

---

## 1 总览（a）

### 1.1 项目在研究什么

项目研究 1990–2026 年的科技叙事，同时用**投资视角**（股价、估值、资本周期、利润留存）和**产业视角**（技术与商业模式演变）。范围是 **21 条主流叙事**（编号 01–21）加 **19 条子叙事 / 非主流主题**（S01–S19，共 40 条），目的是**从成功和失败的叙事里找出成败原因**，而不是预测某只股票。

用户判断叙事成败的体感框架（项目偏好记录，叙事分析时用它对照）：新技术有显著实用价值 → 用户愿意付费且性价比超过旧技术 → 用户付费养活产业链 → 供给成本下降直到过剩 → 下一代技术长在过剩产能上。

研究分层：先写叙事（发生了什么）→ 利润流动（钱流向哪）→ 涨幅与利润留存观察（事后）→ 指标与模型（当时能否判断）→ 产品竞争 P1–P6（当时产品格局）→ 用户体验（用户当时的评价）。每层单独成文，不互相替代。

### 1.2 各层报告回答什么问题

| 层 | 主要位置 | 回答的问题 | 覆盖 |
|---|---|---|---|
| 叙事 | `docs/narratives/`、`docs/narratives/sub/`、`docs/narrative-inventory.md`、`docs/narrative-chain.md` | 这条叙事是什么、怎么起、谁推动、时间线与资本周期、为什么成/败；有哪些叙事、通用叙事链 | 21/21 主流、19/19 子叙事 |
| 利润 | `docs/profit-flow/`、`docs/loss-to-profit-analysis.md`、`reports/new-vs-old/seed-finance-vs-narrative-v1.0.md`、`docs/mac-mini-organized/20-profit/`〔部分入库〕 | 用户付的钱沿产业链流到哪一层、利润是否在高峰时已出现、后来是否留在被定价的公司；长期亏损后谁盈利谁消亡；逐家利润留存判定 | 利润流动 21/21 主流、19/19 子叙事；逐家留存表 21/21 |
| 涨幅 | `docs/mac-mini-organized/10-narrative-observation/`〔部分入库〕、`30-return-drawdown/`、`40-seed-stories/` | 窗口内股价涨多少、见顶后回撤多少、是否退市、涨得最多的公司有什么共同特征；Yahoo 与 02 种子公司的窗内故事（**事后观察，不是当时的交易规则**） | 观察 v1.2 21/21；全员涨跌表 21/21；涨幅王 21/21；种子窗内故事仅 02 |
| 指标 | `docs/investment-indicators.md`、`docs/indicator-backtest.md`、`docs/financial-panel-v0.6.*`、`docs/mac-mini-organized/80-indicators-and-methods/` | 从 40 条叙事提取了哪些事先可观察指标（含 P1–P6）、当时能否预测胜负；时点财务面板 | 全局，不分叙事；`docs/indicator-check/`〔未入库〕 仅 02 试点且已被取代 |
| 模型 | `docs/judgment-model-v0.7.md`、`docs/model-iteration-v0.8.md` | 能否用事先信息做「分阶段排除」；下一版先补什么数据 | 全局 |
| 产品 | `docs/layer-product/`〔未入库〕 | 每条叙事的 seed 公司与其竞争对手的产品，在 P1–P6 六个指标上当时看起来怎样（当时可见与事后分栏） | 21/21（每条一份 md + 一份同名 csv） |
| 体验 | `docs/layer-ux/`〔未入库〕 | 用户当时（时点 A/B 前后几个月）怎么评价主打产品；体验证据能否支持财务与份额数据 | **目前只有 02**（01/03/04/05 的 worker 已停止，无成品） |
| 数据来源 | `docs/data-sources.md`、`tools/sharadar/02-yahoo-yhoo-table-coverage-v1.0.md`、`docs/sharadar-api-test-v1.0.md`〔未入库〕 | 数据从哪取、覆盖到哪年、有什么限制 | 全局 |
| 整理 | `docs/conversation-returns-v1.0.md`〔未入库〕、`docs/store-vs-macmini-comparison-*`〔未入库〕、`docs/mac-mini-organized/README.md`〔未入库〕、本索引 | 早期结论汇总、存储与 Mac mini 的比对、目录说明 | 仅背景 |

### 1.3 核心概念

| 概念 | 含义 |
|---|---|
| 叙事编号 01–21 | 21 条主流叙事的固定编号，见 §1.4。文件名以两位编号开头（如 `07-cloud-saas-…`）。子叙事编号 S01–S19，见 §1.5。 |
| 时点 A / 时点 B | 每条叙事（P1–P6 报告、用户体验报告）各自定两个时点：A = 「当时可买入」的时点（叙事起势前后），B = 叙事价格高点附近。**每条叙事的 A/B 都不同**（见 §1.4），不要把 02 的 1999-12-31 / 2000-03-10 套到别的叙事；12、13、18、19 等报告对同一方向会读两次（A 一次、B 一次）。 |
| 点时纪律与三栏 | 每条证据按**披露日**（不是事实所属期）打标签：`[≤A]` A 时点前已披露；`[A–B]` A 与 B 之间披露；`[B后披露]` 事实发生在 B 之前，但文件在 B 之后才递交（如 1999 年度 10-K）；`[事后]` 事实本身发生在 B 之后。报告里对阵表固定成「当时可见 \| 事后才知 \| 来源」三栏：**当时可见**＝[≤A] 与 [A–B]；**B后披露**单独标出；**事后才知**＝[事后]。方向判断只能用当时可见一栏。用户体验报告另有 `[窗口前背景]`（仅对照，不进结论）。 |
| 证据分级 | **一手**：公司自己的 SEC 文件、法院认定、政府统计原表等；**二手**：第三方数据经媒体或他人文件转引；**推断**：用一手/二手数字做的算术或推理（算式写在旁边）；**未找到**：本次没找到，不用印象补。 |
| P1–P6（产品与市场竞争） | 定义在 `docs/investment-indicators.md` §3.5。**P1** 先发领先是否出现可观察的逆转；**P2** 入口、操作系统或分发是否已集中；**P3** 渗透率与「已替代」说法的距离；**P4** 份额是否主要靠价格、补贴、押金或免费买来；**P5** 客户、广告主或开发者能否低成本离开；**P6** 提价或停补之后用量和客户是否还在。每个对阵给方向：**偏逆转**（担忧侧已出现）/ **没逆转** / **无法分开**，不评分、不加权；方向只代表当时可见证据。 |
| 其他指标代号 | 投资指标共 62 条＝55 条事先可观察 + 7 条事后结果：T 科技与技术基础、S 供给与产能、E 盈利模式与单位经济、C 资本周期与融资、P 产品竞争、V 价值归属、D 用户付费与需求、K 时机与宏观、G 治理与报表可信度、R 监管与牌照；O1–O7 为事后结果（不能用来做事先判断）。 |
| 利润流动 | 看钱从用户或企业客户出发，沿产业链流向哪一层、利润留在哪一层；每份利润报告的六节：钱从哪来 / 利润沿链怎么走 / 高峰时利润是否已出现 / 后来是否留在被定价的公司 / 利润晚到多久 / 数字出处与冲突。 |
| 种子公司 seed | 每条叙事「当时点名纳入」的代表公司（去重 114 个代码 / 113 家公司，纳入 161 行，另有 24 行标「范围外」）。P1–P6 与用户体验报告只写 seed 及其竞争对手。**full 全员名单**＝种子 + 按行业/SIC 规则拓展的概念新增（全员席位 1321，去重 1206），用于涨幅与利润留存的大样本观察，不等于 seed。 |
| 用户体验层 | 用户当时对主打产品的真实评价（评测、用户帖、满意度调查、公司致用户信等），按好评/差评/量化数据分栏，并标证据强度。它不是份额或利润的证明；见 `docs/layer-ux/02-dotcom-ux-vs-financials-v1.0.md`〔未入库〕 的结论。 |
| 事后观察 | 涨幅、回撤、利润留存、涨幅王特征都是**事后**对照，不是当时的交易规则；「踩中叙事」「留存成功」等分类用了后来才知道的信息。 |
| 成败的两种含义 | 产业成败（技术/商业模式是否沉淀为基础设施或习惯）与投资成败（高点买入的股权是否保住）要分开读。资产留下不等于投资成功（见指标 O1/O2）。 |

### 1.4 叙事编号与名称对照（主流 01–21）

P1–P6 的 seed 为各报告「公司范围」所列；「全员数」＝full 全员名单家数（取自文件名）。

| 编号 | 名称 | 文件名前缀 | P1–P6 seed 公司 | 时点 A | 时点 B | 全员数 |
|---|---|---|---|---|---|---|
| 01 | PC / Wintel | `01-pc-wintel` | Microsoft、Intel、AMD、Compaq、Dell、Gateway、HP、IBM、Apple | 1995-12-31 | 1999-12-27 | 172 |
| 02 | 互联网 / Dot-com | `02-dotcom` | Netscape、Yahoo、Amazon、eBay、AOL/Time Warner、Pets.com、Priceline | 1999-12-31 | 2000-03-10 | 61 |
| 03 | 电信与光纤过剩（含3G牌照） | `03-telecom-fiber` | Cisco、Lucent、Nortel、JDS Uniphase、Corning、WorldCom、Qwest、Level 3、Global Crossing、Vodafone、BT、Orange、Deutsche Telekom、Telefónica | 1998-12-31 | 2000-03-24 | 337 |
| 04 | 搜索与效果广告 | `04-search-ads` | Google、Yahoo、Overture/GoTo、Ask Jeeves、AOL | 2004-08-19 | 2007-12-31 | 9 |
| 05 | Web 2.0 / 社交 | `05-web2-social` | Google、Facebook/Meta、Twitter | 2012-05-18 | 2014-02-28 | 4 |
| 06 | 电子商务 | `06-ecommerce` | Amazon、eBay、Pets.com、京东、拼多多、阿里（淘宝/天猫）、PayPal 等 | 2014-09-18 | 2016-10-31（Pets.com 另设 H=2000-02-10） | 96 |
| 07 | 云计算 / SaaS | `07-cloud-saas` | AWS、Google Cloud、IBM 云、Azure、Oracle 云、Salesforce、SAP、ServiceNow、Snowflake、Workday | 2015-04-24 | 2021-11-30 | 13 |
| 08 | 移动互联网 / 智能手机 | `08-mobile-smartphone` | Apple、Google/Android、Nokia、BlackBerry、Microsoft | 2009-12-31 | 2014-11-30 | 25 |
| 09 | 共享经济 / 平台中介 | `09-sharing-platforms` | Uber、Lyft、Airbnb、Didi、DoorDash | 2019-12-31 | 2021-03-31 | 6 |
| 10 | 金融科技与移动支付 | `10-fintech-payments` | PayPal、Block（Square/Cash App）、Affirm、Visa、Mastercard、SoFi、Upstart | 2020-12-31 | 2021-11-30 | 97 |
| 11 | 大数据 / 算法与移动广告 | `11-bigdata-mobile-ads` | Meta、Alphabet、Twitter、Snap、Pinterest、The Trade Desk | 2018-12-31 | 2019-08-31 | 14 |
| 12 | 数字媒体与流媒体 | `12-streaming-media` | Netflix、Disney、Comcast、WBD、Paramount、Roku、iQiyi | 2012-12-31 | 2021-11-17 | 146 |
| 13 | AI / 深度学习复兴 | `13-deep-learning` | NVIDIA、AMD、Alphabet、Microsoft、IBM | 2016-03-15 | 2021-11-29 | 5 |
| 14 | 自动驾驶 | `14-autonomous-driving` | GM、Ford、Tesla、Alphabet/Waymo、Uber、Aurora、Mobileye、TuSimple | 2016-03-11 | 2021-11-04 | 11 |
| 15 | 区块链 / Web3 / 加密 | `15-crypto-web3` | Coinbase、MicroStrategy、Marathon、Riot、Robinhood | 2020-12-31 | 2021-04-14 | 10 |
| 16 | 电动车与新能源车 | `16-electric-vehicles` | Tesla、Rivian、Lucid、Nikola、Lordstown、Fisker、NIO、Li Auto、XPeng、GM、Ford | 2019-12-31 | 2021-11-16 | 51 |
| 17 | 元宇宙 | `17-metaverse` | Meta、Roblox、Microsoft、NVIDIA、Apple、Activision Blizzard | 2020-12-31 | 2021-10-28 | 35 |
| 18 | 生成式 AI / 大模型 | `18-generative-ai` | Microsoft、Alphabet、Meta、Amazon、NVIDIA、Anthropic、Palantir | 2022-12-30 | 2026-10-13 | 7 |
| 19 | 半导体、芯片短缺与供应链主权 | `19-semiconductors` | TSMC、NVIDIA、ASML、Intel、AMD、Micron、Broadcom、Qualcomm、Applied Materials、Lam、KLA | 2020-12-31 | 2021-12-27 | 177 |
| 20 | 生成式 AI 的算力与电力基础设施 | `20-ai-compute-power` | NVIDIA、TSMC、Microsoft、Amazon、Alphabet、Meta、Oracle、CoreWeave、Nebius、IREN、Constellation、Talen、NextEra、Vistra、GE Vernova、Vertiv、Super Micro、Arista、Equinix、Digital Realty、Broadcom | 2023-05-24 | 2026-06-30 | 29 |
| 21 | 人形机器人 / 具身智能 | `21-humanoid-robots` | Tesla、NVIDIA（Figure、Unitree 等仅作竞品） | 2023-12-31 | 2026-05-31 | 16 |

时点 A/B 取自各 P1–P6 报告 §0.1；01 的 B 为微软市值峰值日、03 的 B 为叙事原文写的思科/微软市值峰值日；15 的 B 为 Coinbase 直接上市日；06 的 Pets.com 一块另设 H 锚点。02 的用户体验报告 A/B 与 P1–P6 相同；03 的用户体验取数说明曾定 A=1998-12-31、B=2000-03-24，但该层未完成。

### 1.5 子叙事编号（S01–S19）

| 编号 | 名称 | 叙事原文 | 利润流动 |
|---|---|---|---|
| S01 | 3G | `docs/narratives/sub/3g.md` | `docs/profit-flow/sub/sub-01-3g-profit-v1.0.md` |
| S02 | 4G | `docs/narratives/sub/4g.md` | `docs/profit-flow/sub/sub-02-4g-profit-v1.0.md` |
| S03 | 5G | `docs/narratives/sub/5g.md` | `docs/profit-flow/sub/sub-03-5g-profit-v1.0.md` |
| S04 | 3D 打印 | `docs/narratives/sub/3d-printing.md` | `docs/profit-flow/sub/sub-04-3d-printing-profit-v1.0.md` |
| S05 | 物联网与可穿戴 | `docs/narratives/sub/iot-wearables.md` | `docs/profit-flow/sub/sub-05-iot-wearables-profit-v1.0.md` |
| S06 | VR / AR | `docs/narratives/sub/vr-ar.md` | `docs/profit-flow/sub/sub-06-vr-ar-profit-v1.0.md` |
| S07 | 量子计算 | `docs/narratives/sub/quantum-computing.md` | `docs/profit-flow/sub/sub-07-quantum-computing-profit-v1.0.md` |
| S08 | 网络安全 | `docs/narratives/sub/cybersecurity.md` | `docs/profit-flow/sub/sub-08-cybersecurity-profit-v1.0.md` |
| S09 | 开源软件 | `docs/narratives/sub/open-source.md` | `docs/profit-flow/sub/sub-09-open-source-profit-v1.0.md` |
| S10 | 游戏与电竞 | `docs/narratives/sub/gaming.md` | `docs/profit-flow/sub/sub-10-gaming-profit-v1.0.md` |
| S11 | 中国本地生活 | `docs/narratives/sub/china-local-services.md` | `docs/profit-flow/sub/sub-11-china-local-services-profit-v1.0.md` |
| S12 | 中国共享单车 | `docs/narratives/sub/china-bike-sharing.md` | `docs/profit-flow/sub/sub-12-china-bike-sharing-profit-v1.0.md` |
| S13 | 中国平台监管整顿 | `docs/narratives/sub/china-platform-crackdown.md` | `docs/profit-flow/sub/sub-13-china-platform-crackdown-profit-v1.0.md` |
| S14 | 光伏风电与储能 | `docs/narratives/sub/clean-energy-power.md` | `docs/profit-flow/sub/sub-14-clean-energy-power-profit-v1.0.md` |
| S15 | 核电与 SMR | `docs/narratives/sub/nuclear-smr.md` | `docs/profit-flow/sub/sub-15-nuclear-smr-profit-v1.0.md` |
| S16 | 商业航天 | `docs/narratives/sub/commercial-space.md` | `docs/profit-flow/sub/sub-16-commercial-space-profit-v1.0.md` |
| S17 | 国防科技 | `docs/narratives/sub/defense-tech.md` | `docs/profit-flow/sub/sub-17-defense-tech-profit-v1.0.md` |
| S18 | 疫情宅家股 | `docs/narratives/sub/stay-at-home-stocks.md` | `docs/profit-flow/sub/sub-18-stay-at-home-stocks-profit-v1.0.md` |
| S19 | 推理模型与智能体 | `docs/narratives/sub/reasoning-agents.md` | `docs/profit-flow/sub/sub-19-reasoning-agents-profit-v1.0.md` |

子叙事只有叙事原文和利润流动两层，没有产品、体验、涨幅观察报告。多数子叙事原文含「为什么没有成为主流」一节（19 份里 16 份用该标题，其余以文件内章节为准）。

---

## 2 目录地图（b）

**版本号规则：** 带版本号的文件（`-v1.0`、`-v1.1`、`v0.6` 等）取**最新版**；旧版只作参考，不单独作结论依据。文件名不带版本号的（叙事原文、部分指标文档）视为单版。迭代文档另存新版本、不覆盖旧版。**以文件名/目录名的版本为准**：`10-narrative-observation` 里 v1.1、v1.2 文件的正文标题仍写「v1.0」。

**命名规则：** 以叙事编号开头（`NN-slug-…`）；`P1–P6`、`profit`、`observe`、`top-gainers-traits`、`profit-retention`、`return-margin-delist`、`full-rules` 等关键词标明层与类型；`sub-NN-…` 为子叙事利润报告；`00-…` 为跨叙事汇总。

| 目录 | 文件数 | 体量 | 放什么 | 命名与版本 | 仓库状态 |
|---|---:|---:|---|---|---|
| `docs/（根）` | 20 | 1.5 MB | 全局文档：叙事清单与叙事链、投资指标与回测、财务面板、判断模型、亏损分析、数据来源、已交付结论汇总、种子财务留存、比对报告、本索引与 bot prompt | 无编号；指标类部分无版本号（对应 Mac mini 的 v0.5），financial-panel v0.6、judgment-model v0.7、model-iteration v0.8 带版本 | 部分入库（15/20） |
| `docs/narratives/` | 40 | 968 KB | 21 条主流叙事原文（`NN-slug.md`）+ `sub/` 下 19 条子叙事原文（`slug.md`）；统一的 13 节结构 + 资料缺口 | 无版本号（12-14 成稿，视为单版） | 全部入库 |
| `docs/profit-flow/` | 43 | 637 KB | 21 条主流叙事利润流动（`NN-slug-profit-v1.0.md`）+ 2 份主流综合 + `sub/` 19 份子叙事 + 1 份子叙事综合 | 均 v1.0 | 全部入库 |
| `docs/layer-product/`〔未入库〕 | 42 | 3.5 MB | 21 条叙事的 P1–P6 产品与市场竞争报告（md）及同名对照 csv；02 为模板（已获认可） | `NN-slug-product-competition-p1-p6-v1.0.{md,csv}`，均 v1.0 | 未入库 |
| `docs/layer-ux/`〔未入库〕 | 3 | 706 KB | 02 Dotcom 用户体验报告、逐条证据 csv、体验 vs 财务比对 | 均 v1.0；只有 02 | 未入库 |
| `docs/indicator-check/`〔未入库〕 | 1 | 53 KB | 02 的 24 指标核对试点（已被 P1–P6 取代） | v1.0，状态已被取代 | 未入库 |
| `docs/mac-mini-organized/`〔部分入库〕 | 211 | 2.8 MB | Mac mini 整理目录的副本（补同步 v1.5）：观察、利润、涨跌、种子故事、方法论；子目录见下 | 子目录名带日期与版本，如 `2026-12-15-v1.2-current` | 部分入库（9/211；已入库的文件改放在 `methods/`、`history/`、`indicators/`、`profit/20261214/`、`reports/`，见 §7.2） |
| `　└ 02-seed-members/` | 2 | 1 KB | 种子成员去重名单与计数 | v1.0 | 未入库 |
| `　└ 10-narrative-observation/` | 90 | 892 KB | 01–21 利润与股价观察：v1.0（2026-12-14）、v1.1（2026-12-15）、**v1.2-current（现行）**；全员表规则 `…-full-rules`（含索引）；汇总 `…-summary`；Q4 热度监测 `…-candidates-q4` | `NN-slug-observe-vX.Y.md`；只用 v1.2-current | 部分入库（2/90） |
| `　└ 20-profit/` | 28 | 728 KB | 02 的利润留存与拓展报告 5 份；02–21 年度销售净利 csv；21 条叙事逐家利润留存 csv（`full-csv/`）；利润报告目录 README | `NN-slug-K-profit-retention-v1.0.csv`（K＝全员家数） | 部分入库（1/28） |
| `　└ 30-return-drawdown/` | 67 | 1.0 MB | 逐家涨幅/回撤/毛利率/退市 csv（`return-margin-delist/`，21 份 + 02 说明 md）；涨幅王特征（`toprise/`，索引 + 跨叙事规律 + 21 对 md/csv） | `NN-slug-K-return-margin-delist-v1.0.csv`；`NN-slug-top-gainers-traits-v1.0.{md,csv}` | 未入库 |
| `　└ 40-seed-stories/` | 16 | 121 KB | 仅 02：7 家种子窗内故事、Yahoo 编年史/生命周期/涨跌 vs 财务、02 涨幅王（detail 模板版） | `02-seed-<公司>-<代码>-window-story-v1.0.md` | 未入库 |
| `　└ 80-indicators-and-methods/` | 6 | 42 KB | 全员表的一般规律与方法、跨叙事对照 csv、观察计划与目录 README | v1.0 | 全部入库（改放在 `methods/`、`history/`、`indicators/README.md`，见 §7.2） |
| `　└ 98-needs-review/` | 1 | 0 KB | 仓库根 README 占位（无实质内容） | — | 未入库 |

**项目存储 `docs/` 之外（不在知识库内）：** `internal/` 是工作目录（取数笔记 `NN-slug-product-competition-evidence-notes-v1.0.md`、一手简报、交接、盘点、脚本与日志）；另有存放数据接口凭据与下载链接的目录，**绝不进知识库、不进任何回答**。报告里引用 `internal/…` 取数笔记或本机路径（用户目录、容器工作目录等）的地方，知识库里没有这些文件，不要凭空补内容。

---

## 3 逐文件索引（c）

共 360 行，覆盖 `docs/` 下每个文件，按路径排序。列：路径 ｜ 一句话内容 ｜ 属于哪条叙事（01–21 / S01–S19 / 全局）｜ 层 ｜ 版本 ｜ 状态 ｜ 适合回答什么问题。同内容 csv：`docs/knowledge-base-index-v1.0.csv`。

状态含义：**现行**＝可作依据；**已被取代**＝有更新版或更好版本，仅作参考；**仅背景**＝说明、计划、汇总、热度快照等，不作研究结论依据。

层计数：涨幅 171；利润 73；叙事 44；产品 42；整理 14；指标 8；数据来源 3；体验 3；模型 2。状态计数：现行 304；仅背景 11；已被取代 45。

| 路径 | 一句话内容 | 叙事 | 层 | 版本 | 状态 | 适合回答什么问题 | 仓库状态 |
|---|---|---|---|---|---|---|---|
| `tools/sharadar/02-yahoo-yhoo-table-coverage-v1.0.md` | 叙事 02 种子 Yahoo(YHOO) 在 Sharadar 各表（fundamentals/daily/events/actions/stocks 等）的覆盖条数核对 | 02 | 数据来源 | v1.0 | 现行 | 能否用 Sharadar 还原 Yahoo 的哪些年份与表；数据覆盖起点（价格 1997-12、财务 1998-01） | 已入库（原存储路径 `docs/02-yahoo-yhoo-table-coverage-v1.0.md`） |
| `docs/conversation-returns-v1.0.md` | 截至 2026-12-14 已交付用户的结论汇总与阅读顺序（复述既有文档，非新研究） | 全局 | 整理 | v1.0 | 仅背景 | 想先看一遍早期结论和阅读顺序；不作新证据 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/data-sources.md` | 投资判断模型可用的数据来源盘点：Sharadar 覆盖与限制、招股书/10-K、公司事件、行业序列，未核项标「未核」 | 全局 | 数据来源 | 无版本号 | 现行 | 某类数据（价格、财务、事件、行业序列）从哪取、覆盖到哪年、有什么限制 | 已入库 |
| `docs/financial-panel-v0.6.csv` | 时点财务面板完整数据表：60 家样本在判断时点前已公开的收入/毛利/亏损/现金流等，含公开日期与证据等级 | 全局 | 指标 | v0.6 | 现行 | 某公司在某时点前已公开的财务数字、公开日、证据等级（逐行查表） | 已入库 |
| `docs/financial-panel-v0.6.md` | 时点财务面板 v0.6 说明：样本（60 家）、时点、规则、每家摘要，及补财务后哪类公司能分开 | 全局 | 指标 | v0.6 | 现行 | 时点财务能否分开后来的赢家/输家；某家公司当时公开了哪些财务（Amazon、Pets.com 等） | 已入库 |
| `KNOWLEDGE_BASE_PROMPT.md` | 可整段复制给 Grok bot 的系统 prompt（中文）及「怎么上传知识库」说明 | 全局 | 整理 | v1.0 | 现行 | 给 bot 配置系统提示；上传哪些文件；格式与大小提示 | 已入库（原存储路径 `docs/grok-bot-prompt-v1.0.md`） |
| `docs/indicator-backtest.md` | 事先指标回测：用事先指标检验「当时能否预测后来的投资胜利」，60 家计入命中率，三种方向（偏胜/偏败/无法判断） | 全局 | 指标 | 无版本号（对应 Mac mini v0.5） | 现行 | 事先指标有多可靠；哪些指标当时能区分、哪些不能 | 已入库 |
| `docs/indicator-check/02-dotcom-indicator-check-v1.0.md` | 叙事 02 Dotcom 的 T/P/S/D 24 指标核对试写稿（格式试点）；已被 layer-product 的 P1–P6 报告取代，仅作格式对照 | 02 | 指标 | v1.0 | 已被取代 | 仅在对比旧试点格式时用；产品竞争结论一律读 layer-product/02 报告 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/investment-indicators.md` | 投资参考指标：62 条（55 条事先可观察 + 7 条事后结果 O1–O7），含 §3.5 产品与市场竞争 P1–P6 定义，每条写测什么/怎样可观察/成败两侧/资料缺口 | 全局 | 指标 | 无版本号（对应 Mac mini v0.5） | 现行 | 某指标（T/S/E/C/P/V/D/K/G/R/O）的定义与出处；P1–P6 的确切定义；哪些指标重复出现 | 已入库 |
| `docs/judgment-model-v0.7.md` | 判断模型 v0.7：三条结局分开的分阶段排除（偏向成立/不成立/无法判断），不输出概率或加权分，并给出样本内核对 | 全局 | 模型 | v0.7 | 现行 | 能不能用事先信息排除一批公司；模型能做什么、做不到什么 | 已入库 |
| `index/knowledge-base-index-v1.0.csv` | 逐文件索引 csv（utf-8-sig）：路径/一句话内容/叙事/层/版本/状态/适合回答的问题 | 全局 | 整理 | v1.0 | 现行 | 按列筛选某层、某叙事的文件 | 已入库（原存储路径 `docs/knowledge-base-index-v1.0.csv`） |
| `KNOWLEDGE_BASE_INDEX.md` | 本知识库总索引：概念、目录地图、逐文件索引、叙事×层覆盖矩阵、已知不一致与限制、问题路由表 | 全局 | 整理 | v1.0 | 现行 | 任何问题的第一站：该读哪个文件 | 已入库（原存储路径 `docs/knowledge-base-index-v1.0.md`） |
| `docs/layer-product/01-pc-wintel-product-competition-p1-p6-v1.0.csv` | 01 PC / Wintel P1–P6 配套 csv：seed 与对手产品对照总表（产品/定价/上线日/份额/可见时点/来源/证据等级） | 01 | 产品 | v1.0 | 现行 | PC / Wintel 某产品的定价、上线日、份额数字与证据等级（查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/layer-product/01-pc-wintel-product-competition-p1-p6-v1.0.md` | 01 PC / Wintel P1–P6 产品竞争报告：seed 与对手产品逐对阵，给 P1–P6 方向，当时可见/事后分栏；A=1995-12-31，B=1999-12-27；§1 结论、§8 总表、§9 缺口 | 01 | 产品 | v1.0 | 现行 | PC / Wintel 当时的产品竞争格局、先发是否逆转、入口集中、靠补贴买份额、切换成本、提价后留存 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/layer-product/02-dotcom-product-competition-p1-p6-v1.0.csv` | 02 互联网 / Dot-com P1–P6 配套 csv：seed 与对手产品对照总表（产品/定价/上线日/份额/可见时点/来源/证据等级） | 02 | 产品 | v1.0 | 现行 | 互联网 / Dot-com 某产品的定价、上线日、份额数字与证据等级（查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/layer-product/02-dotcom-product-competition-p1-p6-v1.0.md` | 02 互联网 / Dot-com P1–P6 产品竞争报告：seed 与对手产品逐对阵，给 P1–P6 方向，当时可见/事后分栏；A=1999-12-31，B=2000-03-10；§1 结论、§8 总表、§9 缺口 | 02 | 产品 | v1.0 | 现行 | 互联网 / Dot-com 当时的产品竞争格局、先发是否逆转、入口集中、靠补贴买份额、切换成本、提价后留存 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/layer-product/03-telecom-fiber-product-competition-p1-p6-v1.0.csv` | 03 电信与光纤过剩（含3G牌照） P1–P6 配套 csv：seed 与对手产品对照总表（产品/定价/上线日/份额/可见时点/来源/证据等级） | 03 | 产品 | v1.0 | 现行 | 电信与光纤过剩（含3G牌照） 某产品的定价、上线日、份额数字与证据等级（查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/layer-product/03-telecom-fiber-product-competition-p1-p6-v1.0.md` | 03 电信与光纤过剩（含3G牌照） P1–P6 产品竞争报告：seed 与对手产品逐对阵，给 P1–P6 方向，当时可见/事后分栏；A=1998-12-31，B=2000-03-24；§1 结论、§8 总表、§9 缺口 | 03 | 产品 | v1.0 | 现行 | 电信与光纤过剩（含3G牌照） 当时的产品竞争格局、先发是否逆转、入口集中、靠补贴买份额、切换成本、提价后留存 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/layer-product/04-search-ads-product-competition-p1-p6-v1.0.csv` | 04 搜索与效果广告 P1–P6 配套 csv：seed 与对手产品对照总表（产品/定价/上线日/份额/可见时点/来源/证据等级） | 04 | 产品 | v1.0 | 现行 | 搜索与效果广告 某产品的定价、上线日、份额数字与证据等级（查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/layer-product/04-search-ads-product-competition-p1-p6-v1.0.md` | 04 搜索与效果广告 P1–P6 产品竞争报告：seed 与对手产品逐对阵，给 P1–P6 方向，当时可见/事后分栏；A=2004-08-19，B=2007-12-31；§1 结论、§8 总表、§9 缺口 | 04 | 产品 | v1.0 | 现行 | 搜索与效果广告 当时的产品竞争格局、先发是否逆转、入口集中、靠补贴买份额、切换成本、提价后留存 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/layer-product/05-web2-social-product-competition-p1-p6-v1.0.csv` | 05 Web 2.0 / 社交 P1–P6 配套 csv：seed 与对手产品对照总表（产品/定价/上线日/份额/可见时点/来源/证据等级） | 05 | 产品 | v1.0 | 现行 | Web 2.0 / 社交 某产品的定价、上线日、份额数字与证据等级（查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/layer-product/05-web2-social-product-competition-p1-p6-v1.0.md` | 05 Web 2.0 / 社交 P1–P6 产品竞争报告：seed 与对手产品逐对阵，给 P1–P6 方向，当时可见/事后分栏；A=2012-05-18，B=2014-02-28；§1 结论、§8 总表、§9 缺口 | 05 | 产品 | v1.0 | 现行 | Web 2.0 / 社交 当时的产品竞争格局、先发是否逆转、入口集中、靠补贴买份额、切换成本、提价后留存 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/layer-product/06-ecommerce-product-competition-p1-p6-v1.0.csv` | 06 电子商务 P1–P6 配套 csv：seed 与对手产品对照总表（产品/定价/上线日/份额/可见时点/来源/证据等级） | 06 | 产品 | v1.0 | 现行 | 电子商务 某产品的定价、上线日、份额数字与证据等级（查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/layer-product/06-ecommerce-product-competition-p1-p6-v1.0.md` | 06 电子商务 P1–P6 产品竞争报告：seed 与对手产品逐对阵，给 P1–P6 方向，当时可见/事后分栏；A=2014-09-18，B=2016-10-31（Pets.com 另设 H=2000-02-10）；§1 结论、§8 总表、§9 缺口 | 06 | 产品 | v1.0 | 现行 | 电子商务 当时的产品竞争格局、先发是否逆转、入口集中、靠补贴买份额、切换成本、提价后留存 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/layer-product/07-cloud-saas-product-competition-p1-p6-v1.0.csv` | 07 云计算 / SaaS P1–P6 配套 csv：seed 与对手产品对照总表（产品/定价/上线日/份额/可见时点/来源/证据等级） | 07 | 产品 | v1.0 | 现行 | 云计算 / SaaS 某产品的定价、上线日、份额数字与证据等级（查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/layer-product/07-cloud-saas-product-competition-p1-p6-v1.0.md` | 07 云计算 / SaaS P1–P6 产品竞争报告：seed 与对手产品逐对阵，给 P1–P6 方向，当时可见/事后分栏；A=2015-04-24，B=2021-11-30；§1 结论、§8 总表、§9 缺口 | 07 | 产品 | v1.0 | 现行 | 云计算 / SaaS 当时的产品竞争格局、先发是否逆转、入口集中、靠补贴买份额、切换成本、提价后留存 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/layer-product/08-mobile-smartphone-product-competition-p1-p6-v1.0.csv` | 08 移动互联网 / 智能手机 P1–P6 配套 csv：seed 与对手产品对照总表（产品/定价/上线日/份额/可见时点/来源/证据等级） | 08 | 产品 | v1.0 | 现行 | 移动互联网 / 智能手机 某产品的定价、上线日、份额数字与证据等级（查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/layer-product/08-mobile-smartphone-product-competition-p1-p6-v1.0.md` | 08 移动互联网 / 智能手机 P1–P6 产品竞争报告：seed 与对手产品逐对阵，给 P1–P6 方向，当时可见/事后分栏；A=2009-12-31，B=2014-11-30；§1 结论、§8 总表、§9 缺口 | 08 | 产品 | v1.0 | 现行 | 移动互联网 / 智能手机 当时的产品竞争格局、先发是否逆转、入口集中、靠补贴买份额、切换成本、提价后留存 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/layer-product/09-sharing-platforms-product-competition-p1-p6-v1.0.csv` | 09 共享经济 / 平台中介 P1–P6 配套 csv：seed 与对手产品对照总表（产品/定价/上线日/份额/可见时点/来源/证据等级） | 09 | 产品 | v1.0 | 现行 | 共享经济 / 平台中介 某产品的定价、上线日、份额数字与证据等级（查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/layer-product/09-sharing-platforms-product-competition-p1-p6-v1.0.md` | 09 共享经济 / 平台中介 P1–P6 产品竞争报告：seed 与对手产品逐对阵，给 P1–P6 方向，当时可见/事后分栏；A=2019-12-31，B=2021-03-31；§1 结论、§8 总表、§9 缺口 | 09 | 产品 | v1.0 | 现行 | 共享经济 / 平台中介 当时的产品竞争格局、先发是否逆转、入口集中、靠补贴买份额、切换成本、提价后留存 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/layer-product/10-fintech-payments-product-competition-p1-p6-v1.0.csv` | 10 金融科技与移动支付 P1–P6 配套 csv：seed 与对手产品对照总表（产品/定价/上线日/份额/可见时点/来源/证据等级） | 10 | 产品 | v1.0 | 现行 | 金融科技与移动支付 某产品的定价、上线日、份额数字与证据等级（查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/layer-product/10-fintech-payments-product-competition-p1-p6-v1.0.md` | 10 金融科技与移动支付 P1–P6 产品竞争报告：seed 与对手产品逐对阵，给 P1–P6 方向，当时可见/事后分栏；A=2020-12-31，B=2021-11-30；§1 结论、§8 总表、§9 缺口 | 10 | 产品 | v1.0 | 现行 | 金融科技与移动支付 当时的产品竞争格局、先发是否逆转、入口集中、靠补贴买份额、切换成本、提价后留存 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/layer-product/11-bigdata-mobile-ads-product-competition-p1-p6-v1.0.csv` | 11 大数据 / 算法与移动广告 P1–P6 配套 csv：seed 与对手产品对照总表（产品/定价/上线日/份额/可见时点/来源/证据等级） | 11 | 产品 | v1.0 | 现行 | 大数据 / 算法与移动广告 某产品的定价、上线日、份额数字与证据等级（查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/layer-product/11-bigdata-mobile-ads-product-competition-p1-p6-v1.0.md` | 11 大数据 / 算法与移动广告 P1–P6 产品竞争报告：seed 与对手产品逐对阵，给 P1–P6 方向，当时可见/事后分栏；A=2018-12-31，B=2019-08-31；§1 结论、§8 总表、§9 缺口 | 11 | 产品 | v1.0 | 现行 | 大数据 / 算法与移动广告 当时的产品竞争格局、先发是否逆转、入口集中、靠补贴买份额、切换成本、提价后留存 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/layer-product/12-streaming-media-product-competition-p1-p6-v1.0.csv` | 12 数字媒体与流媒体 P1–P6 配套 csv：seed 与对手产品对照总表（产品/定价/上线日/份额/可见时点/来源/证据等级） | 12 | 产品 | v1.0 | 现行 | 数字媒体与流媒体 某产品的定价、上线日、份额数字与证据等级（查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/layer-product/12-streaming-media-product-competition-p1-p6-v1.0.md` | 12 数字媒体与流媒体 P1–P6 产品竞争报告：seed 与对手产品逐对阵，给 P1–P6 方向，当时可见/事后分栏；A=2012-12-31，B=2021-11-17；§1 结论、§8 总表、§9 缺口 | 12 | 产品 | v1.0 | 现行 | 数字媒体与流媒体 当时的产品竞争格局、先发是否逆转、入口集中、靠补贴买份额、切换成本、提价后留存 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/layer-product/13-deep-learning-product-competition-p1-p6-v1.0.csv` | 13 AI / 深度学习复兴 P1–P6 配套 csv：seed 与对手产品对照总表（产品/定价/上线日/份额/可见时点/来源/证据等级） | 13 | 产品 | v1.0 | 现行 | AI / 深度学习复兴 某产品的定价、上线日、份额数字与证据等级（查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/layer-product/13-deep-learning-product-competition-p1-p6-v1.0.md` | 13 AI / 深度学习复兴 P1–P6 产品竞争报告：seed 与对手产品逐对阵，给 P1–P6 方向，当时可见/事后分栏；A=2016-03-15，B=2021-11-29；§1 结论、§8 总表、§9 缺口 | 13 | 产品 | v1.0 | 现行 | AI / 深度学习复兴 当时的产品竞争格局、先发是否逆转、入口集中、靠补贴买份额、切换成本、提价后留存 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/layer-product/14-autonomous-driving-product-competition-p1-p6-v1.0.csv` | 14 自动驾驶 P1–P6 配套 csv：seed 与对手产品对照总表（产品/定价/上线日/份额/可见时点/来源/证据等级） | 14 | 产品 | v1.0 | 现行 | 自动驾驶 某产品的定价、上线日、份额数字与证据等级（查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/layer-product/14-autonomous-driving-product-competition-p1-p6-v1.0.md` | 14 自动驾驶 P1–P6 产品竞争报告：seed 与对手产品逐对阵，给 P1–P6 方向，当时可见/事后分栏；A=2016-03-11，B=2021-11-04；§1 结论、§8 总表、§9 缺口 | 14 | 产品 | v1.0 | 现行 | 自动驾驶 当时的产品竞争格局、先发是否逆转、入口集中、靠补贴买份额、切换成本、提价后留存 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/layer-product/15-crypto-web3-product-competition-p1-p6-v1.0.csv` | 15 区块链 / Web3 / 加密 P1–P6 配套 csv：seed 与对手产品对照总表（产品/定价/上线日/份额/可见时点/来源/证据等级） | 15 | 产品 | v1.0 | 现行 | 区块链 / Web3 / 加密 某产品的定价、上线日、份额数字与证据等级（查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/layer-product/15-crypto-web3-product-competition-p1-p6-v1.0.md` | 15 区块链 / Web3 / 加密 P1–P6 产品竞争报告：seed 与对手产品逐对阵，给 P1–P6 方向，当时可见/事后分栏；A=2020-12-31，B=2021-04-14；§1 结论、§8 总表、§9 缺口 | 15 | 产品 | v1.0 | 现行 | 区块链 / Web3 / 加密 当时的产品竞争格局、先发是否逆转、入口集中、靠补贴买份额、切换成本、提价后留存 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/layer-product/16-electric-vehicles-product-competition-p1-p6-v1.0.csv` | 16 电动车与新能源车 P1–P6 配套 csv：seed 与对手产品对照总表（产品/定价/上线日/份额/可见时点/来源/证据等级） | 16 | 产品 | v1.0 | 现行 | 电动车与新能源车 某产品的定价、上线日、份额数字与证据等级（查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/layer-product/16-electric-vehicles-product-competition-p1-p6-v1.0.md` | 16 电动车与新能源车 P1–P6 产品竞争报告：seed 与对手产品逐对阵，给 P1–P6 方向，当时可见/事后分栏；A=2019-12-31，B=2021-11-16；§1 结论、§8 总表、§9 缺口 | 16 | 产品 | v1.0 | 现行 | 电动车与新能源车 当时的产品竞争格局、先发是否逆转、入口集中、靠补贴买份额、切换成本、提价后留存 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/layer-product/17-metaverse-product-competition-p1-p6-v1.0.csv` | 17 元宇宙 P1–P6 配套 csv：seed 与对手产品对照总表（产品/定价/上线日/份额/可见时点/来源/证据等级） | 17 | 产品 | v1.0 | 现行 | 元宇宙 某产品的定价、上线日、份额数字与证据等级（查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/layer-product/17-metaverse-product-competition-p1-p6-v1.0.md` | 17 元宇宙 P1–P6 产品竞争报告：seed 与对手产品逐对阵，给 P1–P6 方向，当时可见/事后分栏；A=2020-12-31，B=2021-10-28；§1 结论、§8 总表、§9 缺口 | 17 | 产品 | v1.0 | 现行 | 元宇宙 当时的产品竞争格局、先发是否逆转、入口集中、靠补贴买份额、切换成本、提价后留存 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/layer-product/18-generative-ai-product-competition-p1-p6-v1.0.csv` | 18 生成式 AI / 大模型 P1–P6 配套 csv：seed 与对手产品对照总表（产品/定价/上线日/份额/可见时点/来源/证据等级） | 18 | 产品 | v1.0 | 现行 | 生成式 AI / 大模型 某产品的定价、上线日、份额数字与证据等级（查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/layer-product/18-generative-ai-product-competition-p1-p6-v1.0.md` | 18 生成式 AI / 大模型 P1–P6 产品竞争报告：seed 与对手产品逐对阵，给 P1–P6 方向，当时可见/事后分栏；A=2022-12-30，B=2026-10-13；§1 结论、§8 总表、§9 缺口 | 18 | 产品 | v1.0 | 现行 | 生成式 AI / 大模型 当时的产品竞争格局、先发是否逆转、入口集中、靠补贴买份额、切换成本、提价后留存 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/layer-product/19-semiconductors-product-competition-p1-p6-v1.0.csv` | 19 半导体、芯片短缺与供应链主权 P1–P6 配套 csv：seed 与对手产品对照总表（产品/定价/上线日/份额/可见时点/来源/证据等级） | 19 | 产品 | v1.0 | 现行 | 半导体、芯片短缺与供应链主权 某产品的定价、上线日、份额数字与证据等级（查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/layer-product/19-semiconductors-product-competition-p1-p6-v1.0.md` | 19 半导体、芯片短缺与供应链主权 P1–P6 产品竞争报告：seed 与对手产品逐对阵，给 P1–P6 方向，当时可见/事后分栏；A=2020-12-31，B=2021-12-27；§1 结论、§8 总表、§9 缺口 | 19 | 产品 | v1.0 | 现行 | 半导体、芯片短缺与供应链主权 当时的产品竞争格局、先发是否逆转、入口集中、靠补贴买份额、切换成本、提价后留存 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/layer-product/20-ai-compute-power-product-competition-p1-p6-v1.0.csv` | 20 生成式 AI 的算力与电力基础设施 P1–P6 配套 csv：seed 与对手产品对照总表（产品/定价/上线日/份额/可见时点/来源/证据等级） | 20 | 产品 | v1.0 | 现行 | 生成式 AI 的算力与电力基础设施 某产品的定价、上线日、份额数字与证据等级（查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/layer-product/20-ai-compute-power-product-competition-p1-p6-v1.0.md` | 20 生成式 AI 的算力与电力基础设施 P1–P6 产品竞争报告：seed 与对手产品逐对阵，给 P1–P6 方向，当时可见/事后分栏；A=2023-05-24，B=2026-06-30；§1 结论、§8 总表、§9 缺口 | 20 | 产品 | v1.0 | 现行 | 生成式 AI 的算力与电力基础设施 当时的产品竞争格局、先发是否逆转、入口集中、靠补贴买份额、切换成本、提价后留存 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/layer-product/21-humanoid-robots-product-competition-p1-p6-v1.0.csv` | 21 人形机器人 / 具身智能 P1–P6 配套 csv：seed 与对手产品对照总表（产品/定价/上线日/份额/可见时点/来源/证据等级） | 21 | 产品 | v1.0 | 现行 | 人形机器人 / 具身智能 某产品的定价、上线日、份额数字与证据等级（查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/layer-product/21-humanoid-robots-product-competition-p1-p6-v1.0.md` | 21 人形机器人 / 具身智能 P1–P6 产品竞争报告：seed 与对手产品逐对阵，给 P1–P6 方向，当时可见/事后分栏；A=2023-12-31，B=2026-05-31；§1 结论、§8 总表、§9 缺口 | 21 | 产品 | v1.0 | 现行 | 人形机器人 / 具身智能 当时的产品竞争格局、先发是否逆转、入口集中、靠补贴买份额、切换成本、提价后留存 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/layer-ux/02-dotcom-user-experience-v1.0.csv` | 02 Dotcom 用户体验逐条证据明细 csv（记录ID/来源日期/时点标签/原话或数据/好评差评/证据级别，约 400 条） | 02 | 体验 | v1.0 | 现行 | 查某条用户评价的原话、来源、日期、时点标签与证据级别 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/layer-ux/02-dotcom-user-experience-v1.0.md` | 02 Dotcom 主打产品用户体验报告：时点 A=1999-12-31、B=2000-03-10，主窗口 1999-06 至 2000-03 的真实用户评价（好评/差评/量化数据），窗口前背景与事后参考分栏；约 400 条来源 S001–S400 | 02 | 体验 | v1.0 | 现行 | 用户当时怎么评价 Netscape/IE、Yahoo、Amazon、eBay、AOL、Priceline、Pets.com 等；好评差评与证据强度 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/layer-ux/02-dotcom-ux-vs-financials-v1.0.md` | 02 Dotcom：用户体验证据能否支持财务与份额数据——对阵逐组比对、数字交叉核对（含 Pets.com、Amazon 访客、PetSmart.com 冲突）、总判断与缺口 | 02 | 体验 | v1.0 | 现行 | 体验好是否等于份额大/利润好；体验与 P1–P6、财务面板互相印证或冲突之处 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/loss-to-profit-analysis.md` | 长期亏损之后谁能盈利做大、谁消亡：A/B/C 三类结局的案例分析（亚马逊 vs Pets.com 等） | 全局 | 利润 | 无版本号 | 现行 | 同样长期亏损为何结局不同；某公司属于 A（盈利做大）/B/C 哪类 | 已入库 |
| `docs/mac-mini-organized/02-seed-members/2026-12-14-v1.0/dedup-count-v1.0.txt` | 种子成员去重计数：去重 114 代码/113 公司；纳入 161 行、范围外 24 行（Mobileye 两个代码算一家） | 全局 | 整理 | v1.0 | 现行 | 种子公司总共多少家；纳入与范围外各多少 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/02-seed-members/2026-12-14-v1.0/dedup-tickers-v1.0.txt` | 种子成员去重后的代码清单（114 个 ticker） | 全局 | 整理 | v1.0 | 现行 | 种子公司 ticker 名单 | 未入库（仅在项目存储/Mac mini，未入库） |
| `reports/candidates-q4.csv` | 2026 Q4 候选叙事 X 讨论热度估算明细 csv（查询、窗口、方法、校准、排名） | 全局 | 叙事 | 无版本号 | 仅背景 | 当前（2026-Q4）哪些主题在 X 上讨论多；Q4 未结束的快照 | 已入库（原存储路径 `docs/mac-mini-organized/10-narrative-observation/2026-12-14-v1.0-candidates-q4/candidates-q4.csv`） |
| `reports/candidates-q4.md` | 2026 Q4 科技叙事 X 讨论监测（截至 2026-12-14，Q4 未结束）：方法、校准、各候选叙事发帖速率排名 | 全局 | 叙事 | 无版本号 | 仅背景 | 近期哪些叙事热度高；方法与校准；不是研究结论 | 已入库（原存储路径 `docs/mac-mini-organized/10-narrative-observation/2026-12-14-v1.0-candidates-q4/candidates-q4.md`） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-14-v1.0/01-pc-wintel-observe-v1.0.md` | 01 PC / Wintel 利润与股价观察 v1.0 初版（共用读法：月线窗口、上涨≥1.5×、站住、利润集中）；已被 v1.1/v1.2 取代 | 01 | 涨幅 | v1.0 | 已被取代 | 旧版观察；PC / Wintel 的结论请读 v1.2-current | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-14-v1.0/02-dotcom-observe-v1.0.md` | 02 互联网 / Dot-com 利润与股价观察 v1.0 初版（共用读法：月线窗口、上涨≥1.5×、站住、利润集中）；已被 v1.1/v1.2 取代 | 02 | 涨幅 | v1.0 | 已被取代 | 旧版观察；互联网 / Dot-com 的结论请读 v1.2-current | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-14-v1.0/03-telecom-fiber-observe-v1.0.md` | 03 电信与光纤过剩（含3G牌照） 利润与股价观察 v1.0 初版（共用读法：月线窗口、上涨≥1.5×、站住、利润集中）；已被 v1.1/v1.2 取代 | 03 | 涨幅 | v1.0 | 已被取代 | 旧版观察；电信与光纤过剩（含3G牌照） 的结论请读 v1.2-current | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-14-v1.0/04-search-ads-observe-v1.0.md` | 04 搜索与效果广告 利润与股价观察 v1.0 初版（共用读法：月线窗口、上涨≥1.5×、站住、利润集中）；已被 v1.1/v1.2 取代 | 04 | 涨幅 | v1.0 | 已被取代 | 旧版观察；搜索与效果广告 的结论请读 v1.2-current | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-14-v1.0/05-web2-social-observe-v1.0.md` | 05 Web 2.0 / 社交 利润与股价观察 v1.0 初版（共用读法：月线窗口、上涨≥1.5×、站住、利润集中）；已被 v1.1/v1.2 取代 | 05 | 涨幅 | v1.0 | 已被取代 | 旧版观察；Web 2.0 / 社交 的结论请读 v1.2-current | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-14-v1.0/06-ecommerce-observe-v1.0.md` | 06 电子商务 利润与股价观察 v1.0 初版（共用读法：月线窗口、上涨≥1.5×、站住、利润集中）；已被 v1.1/v1.2 取代 | 06 | 涨幅 | v1.0 | 已被取代 | 旧版观察；电子商务 的结论请读 v1.2-current | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-14-v1.0/07-cloud-saas-observe-v1.0.md` | 07 云计算 / SaaS 利润与股价观察 v1.0 初版（共用读法：月线窗口、上涨≥1.5×、站住、利润集中）；已被 v1.1/v1.2 取代 | 07 | 涨幅 | v1.0 | 已被取代 | 旧版观察；云计算 / SaaS 的结论请读 v1.2-current | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-14-v1.0/08-mobile-observe-v1.0.md` | 08 移动互联网 / 智能手机 利润与股价观察 v1.0 初版（共用读法：月线窗口、上涨≥1.5×、站住、利润集中）；已被 v1.1/v1.2 取代 | 08 | 涨幅 | v1.0 | 已被取代 | 旧版观察；移动互联网 / 智能手机 的结论请读 v1.2-current | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-14-v1.0/09-sharing-observe-v1.0.md` | 09 共享经济 / 平台中介 利润与股价观察 v1.0 初版（共用读法：月线窗口、上涨≥1.5×、站住、利润集中）；已被 v1.1/v1.2 取代 | 09 | 涨幅 | v1.0 | 已被取代 | 旧版观察；共享经济 / 平台中介 的结论请读 v1.2-current | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-14-v1.0/10-fintech-payments-observe-v1.0.md` | 10 金融科技与移动支付 利润与股价观察 v1.0 初版（共用读法：月线窗口、上涨≥1.5×、站住、利润集中）；已被 v1.1/v1.2 取代 | 10 | 涨幅 | v1.0 | 已被取代 | 旧版观察；金融科技与移动支付 的结论请读 v1.2-current | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-14-v1.0/11-bigdata-mobile-ads-observe-v1.0.md` | 11 大数据 / 算法与移动广告 利润与股价观察 v1.0 初版（共用读法：月线窗口、上涨≥1.5×、站住、利润集中）；已被 v1.1/v1.2 取代 | 11 | 涨幅 | v1.0 | 已被取代 | 旧版观察；大数据 / 算法与移动广告 的结论请读 v1.2-current | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-14-v1.0/12-streaming-observe-v1.0.md` | 12 数字媒体与流媒体 利润与股价观察 v1.0 初版（共用读法：月线窗口、上涨≥1.5×、站住、利润集中）；已被 v1.1/v1.2 取代 | 12 | 涨幅 | v1.0 | 已被取代 | 旧版观察；数字媒体与流媒体 的结论请读 v1.2-current | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-14-v1.0/13-deep-learning-observe-v1.0.md` | 13 AI / 深度学习复兴 利润与股价观察 v1.0 初版（共用读法：月线窗口、上涨≥1.5×、站住、利润集中）；已被 v1.1/v1.2 取代 | 13 | 涨幅 | v1.0 | 已被取代 | 旧版观察；AI / 深度学习复兴 的结论请读 v1.2-current | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-14-v1.0/14-autonomous-driving-observe-v1.0.md` | 14 自动驾驶 利润与股价观察 v1.0 初版（共用读法：月线窗口、上涨≥1.5×、站住、利润集中）；已被 v1.1/v1.2 取代 | 14 | 涨幅 | v1.0 | 已被取代 | 旧版观察；自动驾驶 的结论请读 v1.2-current | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-14-v1.0/15-crypto-web3-observe-v1.0.md` | 15 区块链 / Web3 / 加密 利润与股价观察 v1.0 初版（共用读法：月线窗口、上涨≥1.5×、站住、利润集中）；已被 v1.1/v1.2 取代 | 15 | 涨幅 | v1.0 | 已被取代 | 旧版观察；区块链 / Web3 / 加密 的结论请读 v1.2-current | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-14-v1.0/16-electric-vehicles-observe-v1.0.md` | 16 电动车与新能源车 利润与股价观察 v1.0 初版（共用读法：月线窗口、上涨≥1.5×、站住、利润集中）；已被 v1.1/v1.2 取代 | 16 | 涨幅 | v1.0 | 已被取代 | 旧版观察；电动车与新能源车 的结论请读 v1.2-current | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-14-v1.0/17-metaverse-observe-v1.0.md` | 17 元宇宙 利润与股价观察 v1.0 初版（共用读法：月线窗口、上涨≥1.5×、站住、利润集中）；已被 v1.1/v1.2 取代 | 17 | 涨幅 | v1.0 | 已被取代 | 旧版观察；元宇宙 的结论请读 v1.2-current | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-14-v1.0/18-generative-ai-observe-v1.0.md` | 18 生成式 AI / 大模型 利润与股价观察 v1.0 初版（共用读法：月线窗口、上涨≥1.5×、站住、利润集中）；已被 v1.1/v1.2 取代 | 18 | 涨幅 | v1.0 | 已被取代 | 旧版观察；生成式 AI / 大模型 的结论请读 v1.2-current | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-14-v1.0/19-semiconductors-observe-v1.0.md` | 19 半导体、芯片短缺与供应链主权 利润与股价观察 v1.0 初版（共用读法：月线窗口、上涨≥1.5×、站住、利润集中）；已被 v1.1/v1.2 取代 | 19 | 涨幅 | v1.0 | 已被取代 | 旧版观察；半导体、芯片短缺与供应链主权 的结论请读 v1.2-current | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-14-v1.0/20-ai-compute-power-observe-v1.0.md` | 20 生成式 AI 的算力与电力基础设施 利润与股价观察 v1.0 初版（共用读法：月线窗口、上涨≥1.5×、站住、利润集中）；已被 v1.1/v1.2 取代 | 20 | 涨幅 | v1.0 | 已被取代 | 旧版观察；生成式 AI 的算力与电力基础设施 的结论请读 v1.2-current | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-14-v1.0/21-humanoid-robots-observe-v1.0.md` | 21 人形机器人 / 具身智能 利润与股价观察 v1.0 初版（共用读法：月线窗口、上涨≥1.5×、站住、利润集中）；已被 v1.1/v1.2 取代 | 21 | 涨幅 | v1.0 | 已被取代 | 旧版观察；人形机器人 / 具身智能 的结论请读 v1.2-current | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-15-v1.0-full-rules/00-full-members-index-v1.0.md` | 01–21 全员表索引：各叙事全员家数、涨跌退市表/留存表/规则文件名对照 | 全局 | 涨幅 | v1.0 | 现行 | 各叙事 full 全员有多少家；对应哪些 csv | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-15-v1.0-full-rules/01-pc-wintel-full-rules-v1.0.md` | 01 PC / Wintel 全员表规则：窗口、种子与概念扩展家数、涨幅/跌幅/平均毛利率/退市口径 | 01 | 涨幅 | v1.0 | 现行 | PC / Wintel 全员名单的口径：涨幅、回撤、毛利率、退市怎么算 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-15-v1.0-full-rules/02-dotcom-full-rules-v1.0.md` | 02 互联网 / Dot-com 全员表规则：窗口、种子与概念扩展家数、涨幅/跌幅/平均毛利率/退市口径 | 02 | 涨幅 | v1.0 | 现行 | 互联网 / Dot-com 全员名单的口径：涨幅、回撤、毛利率、退市怎么算 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-15-v1.0-full-rules/03-telecom-fiber-full-rules-v1.0.md` | 03 电信与光纤过剩（含3G牌照） 全员表规则：窗口、种子与概念扩展家数、涨幅/跌幅/平均毛利率/退市口径 | 03 | 涨幅 | v1.0 | 现行 | 电信与光纤过剩（含3G牌照） 全员名单的口径：涨幅、回撤、毛利率、退市怎么算 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-15-v1.0-full-rules/04-search-ads-full-rules-v1.0.md` | 04 搜索与效果广告 全员表规则：窗口、种子与概念扩展家数、涨幅/跌幅/平均毛利率/退市口径 | 04 | 涨幅 | v1.0 | 现行 | 搜索与效果广告 全员名单的口径：涨幅、回撤、毛利率、退市怎么算 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-15-v1.0-full-rules/05-web2-social-full-rules-v1.0.md` | 05 Web 2.0 / 社交 全员表规则：窗口、种子与概念扩展家数、涨幅/跌幅/平均毛利率/退市口径 | 05 | 涨幅 | v1.0 | 现行 | Web 2.0 / 社交 全员名单的口径：涨幅、回撤、毛利率、退市怎么算 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-15-v1.0-full-rules/06-ecommerce-full-rules-v1.0.md` | 06 电子商务 全员表规则：窗口、种子与概念扩展家数、涨幅/跌幅/平均毛利率/退市口径 | 06 | 涨幅 | v1.0 | 现行 | 电子商务 全员名单的口径：涨幅、回撤、毛利率、退市怎么算 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-15-v1.0-full-rules/07-cloud-saas-full-rules-v1.0.md` | 07 云计算 / SaaS 全员表规则：窗口、种子与概念扩展家数、涨幅/跌幅/平均毛利率/退市口径 | 07 | 涨幅 | v1.0 | 现行 | 云计算 / SaaS 全员名单的口径：涨幅、回撤、毛利率、退市怎么算 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-15-v1.0-full-rules/08-mobile-full-rules-v1.0.md` | 08 移动互联网 / 智能手机 全员表规则：窗口、种子与概念扩展家数、涨幅/跌幅/平均毛利率/退市口径 | 08 | 涨幅 | v1.0 | 现行 | 移动互联网 / 智能手机 全员名单的口径：涨幅、回撤、毛利率、退市怎么算 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-15-v1.0-full-rules/09-sharing-full-rules-v1.0.md` | 09 共享经济 / 平台中介 全员表规则：窗口、种子与概念扩展家数、涨幅/跌幅/平均毛利率/退市口径 | 09 | 涨幅 | v1.0 | 现行 | 共享经济 / 平台中介 全员名单的口径：涨幅、回撤、毛利率、退市怎么算 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-15-v1.0-full-rules/10-fintech-payments-full-rules-v1.0.md` | 10 金融科技与移动支付 全员表规则：窗口、种子与概念扩展家数、涨幅/跌幅/平均毛利率/退市口径 | 10 | 涨幅 | v1.0 | 现行 | 金融科技与移动支付 全员名单的口径：涨幅、回撤、毛利率、退市怎么算 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-15-v1.0-full-rules/11-bigdata-mobile-ads-full-rules-v1.0.md` | 11 大数据 / 算法与移动广告 全员表规则：窗口、种子与概念扩展家数、涨幅/跌幅/平均毛利率/退市口径 | 11 | 涨幅 | v1.0 | 现行 | 大数据 / 算法与移动广告 全员名单的口径：涨幅、回撤、毛利率、退市怎么算 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-15-v1.0-full-rules/12-streaming-full-rules-v1.0.md` | 12 数字媒体与流媒体 全员表规则：窗口、种子与概念扩展家数、涨幅/跌幅/平均毛利率/退市口径 | 12 | 涨幅 | v1.0 | 现行 | 数字媒体与流媒体 全员名单的口径：涨幅、回撤、毛利率、退市怎么算 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-15-v1.0-full-rules/13-deep-learning-full-rules-v1.0.md` | 13 AI / 深度学习复兴 全员表规则：窗口、种子与概念扩展家数、涨幅/跌幅/平均毛利率/退市口径 | 13 | 涨幅 | v1.0 | 现行 | AI / 深度学习复兴 全员名单的口径：涨幅、回撤、毛利率、退市怎么算 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-15-v1.0-full-rules/14-autonomous-driving-full-rules-v1.0.md` | 14 自动驾驶 全员表规则：窗口、种子与概念扩展家数、涨幅/跌幅/平均毛利率/退市口径 | 14 | 涨幅 | v1.0 | 现行 | 自动驾驶 全员名单的口径：涨幅、回撤、毛利率、退市怎么算 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-15-v1.0-full-rules/15-crypto-web3-full-rules-v1.0.md` | 15 区块链 / Web3 / 加密 全员表规则：窗口、种子与概念扩展家数、涨幅/跌幅/平均毛利率/退市口径 | 15 | 涨幅 | v1.0 | 现行 | 区块链 / Web3 / 加密 全员名单的口径：涨幅、回撤、毛利率、退市怎么算 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-15-v1.0-full-rules/16-electric-vehicles-full-rules-v1.0.md` | 16 电动车与新能源车 全员表规则：窗口、种子与概念扩展家数、涨幅/跌幅/平均毛利率/退市口径 | 16 | 涨幅 | v1.0 | 现行 | 电动车与新能源车 全员名单的口径：涨幅、回撤、毛利率、退市怎么算 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-15-v1.0-full-rules/17-metaverse-full-rules-v1.0.md` | 17 元宇宙 全员表规则：窗口、种子与概念扩展家数、涨幅/跌幅/平均毛利率/退市口径 | 17 | 涨幅 | v1.0 | 现行 | 元宇宙 全员名单的口径：涨幅、回撤、毛利率、退市怎么算 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-15-v1.0-full-rules/18-generative-ai-full-rules-v1.0.md` | 18 生成式 AI / 大模型 全员表规则：窗口、种子与概念扩展家数、涨幅/跌幅/平均毛利率/退市口径 | 18 | 涨幅 | v1.0 | 现行 | 生成式 AI / 大模型 全员名单的口径：涨幅、回撤、毛利率、退市怎么算 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-15-v1.0-full-rules/19-semiconductors-full-rules-v1.0.md` | 19 半导体、芯片短缺与供应链主权 全员表规则：窗口、种子与概念扩展家数、涨幅/跌幅/平均毛利率/退市口径 | 19 | 涨幅 | v1.0 | 现行 | 半导体、芯片短缺与供应链主权 全员名单的口径：涨幅、回撤、毛利率、退市怎么算 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-15-v1.0-full-rules/20-ai-compute-power-full-rules-v1.0.md` | 20 生成式 AI 的算力与电力基础设施 全员表规则：窗口、种子与概念扩展家数、涨幅/跌幅/平均毛利率/退市口径 | 20 | 涨幅 | v1.0 | 现行 | 生成式 AI 的算力与电力基础设施 全员名单的口径：涨幅、回撤、毛利率、退市怎么算 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-15-v1.0-full-rules/21-humanoid-robots-full-rules-v1.0.md` | 21 人形机器人 / 具身智能 全员表规则：窗口、种子与概念扩展家数、涨幅/跌幅/平均毛利率/退市口径 | 21 | 涨幅 | v1.0 | 现行 | 人形机器人 / 具身智能 全员名单的口径：涨幅、回撤、毛利率、退市怎么算 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-15-v1.0-summary/01-equal-weight-index-v1.0.csv` | 01 PC/Wintel 等权指数月度序列 csv（month,index,member_count） | 01 | 涨幅 | v1.0 | 现行 | PC/Wintel 种子等权指数走势数据 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-15-v1.0-summary/01-equal-weight-index-v1.0.svg` | 01 PC/Wintel 等权指数图（svg，不适合文本检索） | 01 | 涨幅 | v1.0 | 现行 | 等权指数图形（图片，机器不可检索） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-15-v1.0-summary/02-21-return-and-financials-v1.0.md` | 叙事 02–21 涨幅、跌幅与年度财务汇总（01 不在内）：计算口径与分叙事结果 | 全局 | 涨幅 | v1.0 | 现行 | 各叙事种子窗口内涨到高峰多少、之后回撤多少、年度销售与净利 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-15-v1.1/01-pc-wintel-observe-v1.1.md` | 01 PC / Wintel 利润与股价观察 v1.1（中间版；正文标题仍写 v1.0）；已被 v1.2 取代 | 01 | 涨幅 | v1.1 | 已被取代 | 旧版观察；PC / Wintel 的结论请读 v1.2-current | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-15-v1.1/02-dotcom-observe-v1.1.md` | 02 互联网 / Dot-com 利润与股价观察 v1.1（中间版；正文标题仍写 v1.0）；已被 v1.2 取代 | 02 | 涨幅 | v1.1 | 已被取代 | 旧版观察；互联网 / Dot-com 的结论请读 v1.2-current | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-15-v1.1/03-telecom-fiber-observe-v1.1.md` | 03 电信与光纤过剩（含3G牌照） 利润与股价观察 v1.1（中间版；正文标题仍写 v1.0）；已被 v1.2 取代 | 03 | 涨幅 | v1.1 | 已被取代 | 旧版观察；电信与光纤过剩（含3G牌照） 的结论请读 v1.2-current | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-15-v1.1/04-search-ads-observe-v1.1.md` | 04 搜索与效果广告 利润与股价观察 v1.1（中间版；正文标题仍写 v1.0）；已被 v1.2 取代 | 04 | 涨幅 | v1.1 | 已被取代 | 旧版观察；搜索与效果广告 的结论请读 v1.2-current | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-15-v1.1/05-web2-social-observe-v1.1.md` | 05 Web 2.0 / 社交 利润与股价观察 v1.1（中间版；正文标题仍写 v1.0）；已被 v1.2 取代 | 05 | 涨幅 | v1.1 | 已被取代 | 旧版观察；Web 2.0 / 社交 的结论请读 v1.2-current | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-15-v1.1/06-ecommerce-observe-v1.1.md` | 06 电子商务 利润与股价观察 v1.1（中间版；正文标题仍写 v1.0）；已被 v1.2 取代 | 06 | 涨幅 | v1.1 | 已被取代 | 旧版观察；电子商务 的结论请读 v1.2-current | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-15-v1.1/07-cloud-saas-observe-v1.1.md` | 07 云计算 / SaaS 利润与股价观察 v1.1（中间版；正文标题仍写 v1.0）；已被 v1.2 取代 | 07 | 涨幅 | v1.1 | 已被取代 | 旧版观察；云计算 / SaaS 的结论请读 v1.2-current | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-15-v1.1/08-mobile-observe-v1.1.md` | 08 移动互联网 / 智能手机 利润与股价观察 v1.1（中间版；正文标题仍写 v1.0）；已被 v1.2 取代 | 08 | 涨幅 | v1.1 | 已被取代 | 旧版观察；移动互联网 / 智能手机 的结论请读 v1.2-current | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-15-v1.1/09-sharing-observe-v1.1.md` | 09 共享经济 / 平台中介 利润与股价观察 v1.1（中间版；正文标题仍写 v1.0）；已被 v1.2 取代 | 09 | 涨幅 | v1.1 | 已被取代 | 旧版观察；共享经济 / 平台中介 的结论请读 v1.2-current | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-15-v1.1/10-fintech-payments-observe-v1.1.md` | 10 金融科技与移动支付 利润与股价观察 v1.1（中间版；正文标题仍写 v1.0）；已被 v1.2 取代 | 10 | 涨幅 | v1.1 | 已被取代 | 旧版观察；金融科技与移动支付 的结论请读 v1.2-current | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-15-v1.1/11-bigdata-mobile-ads-observe-v1.1.md` | 11 大数据 / 算法与移动广告 利润与股价观察 v1.1（中间版；正文标题仍写 v1.0）；已被 v1.2 取代 | 11 | 涨幅 | v1.1 | 已被取代 | 旧版观察；大数据 / 算法与移动广告 的结论请读 v1.2-current | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-15-v1.1/12-streaming-observe-v1.1.md` | 12 数字媒体与流媒体 利润与股价观察 v1.1（中间版；正文标题仍写 v1.0）；已被 v1.2 取代 | 12 | 涨幅 | v1.1 | 已被取代 | 旧版观察；数字媒体与流媒体 的结论请读 v1.2-current | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-15-v1.1/13-deep-learning-observe-v1.1.md` | 13 AI / 深度学习复兴 利润与股价观察 v1.1（中间版；正文标题仍写 v1.0）；已被 v1.2 取代 | 13 | 涨幅 | v1.1 | 已被取代 | 旧版观察；AI / 深度学习复兴 的结论请读 v1.2-current | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-15-v1.1/14-autonomous-driving-observe-v1.1.md` | 14 自动驾驶 利润与股价观察 v1.1（中间版；正文标题仍写 v1.0）；已被 v1.2 取代 | 14 | 涨幅 | v1.1 | 已被取代 | 旧版观察；自动驾驶 的结论请读 v1.2-current | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-15-v1.1/15-crypto-web3-observe-v1.1.md` | 15 区块链 / Web3 / 加密 利润与股价观察 v1.1（中间版；正文标题仍写 v1.0）；已被 v1.2 取代 | 15 | 涨幅 | v1.1 | 已被取代 | 旧版观察；区块链 / Web3 / 加密 的结论请读 v1.2-current | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-15-v1.1/16-electric-vehicles-observe-v1.1.md` | 16 电动车与新能源车 利润与股价观察 v1.1（中间版；正文标题仍写 v1.0）；已被 v1.2 取代 | 16 | 涨幅 | v1.1 | 已被取代 | 旧版观察；电动车与新能源车 的结论请读 v1.2-current | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-15-v1.1/17-metaverse-observe-v1.1.md` | 17 元宇宙 利润与股价观察 v1.1（中间版；正文标题仍写 v1.0）；已被 v1.2 取代 | 17 | 涨幅 | v1.1 | 已被取代 | 旧版观察；元宇宙 的结论请读 v1.2-current | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-15-v1.1/18-generative-ai-observe-v1.1.md` | 18 生成式 AI / 大模型 利润与股价观察 v1.1（中间版；正文标题仍写 v1.0）；已被 v1.2 取代 | 18 | 涨幅 | v1.1 | 已被取代 | 旧版观察；生成式 AI / 大模型 的结论请读 v1.2-current | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-15-v1.1/19-semiconductors-observe-v1.1.md` | 19 半导体、芯片短缺与供应链主权 利润与股价观察 v1.1（中间版；正文标题仍写 v1.0）；已被 v1.2 取代 | 19 | 涨幅 | v1.1 | 已被取代 | 旧版观察；半导体、芯片短缺与供应链主权 的结论请读 v1.2-current | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-15-v1.1/20-ai-compute-power-observe-v1.1.md` | 20 生成式 AI 的算力与电力基础设施 利润与股价观察 v1.1（中间版；正文标题仍写 v1.0）；已被 v1.2 取代 | 20 | 涨幅 | v1.1 | 已被取代 | 旧版观察；生成式 AI 的算力与电力基础设施 的结论请读 v1.2-current | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-15-v1.1/21-humanoid-robots-observe-v1.1.md` | 21 人形机器人 / 具身智能 利润与股价观察 v1.1（中间版；正文标题仍写 v1.0）；已被 v1.2 取代 | 21 | 涨幅 | v1.1 | 已被取代 | 旧版观察；人形机器人 / 具身智能 的结论请读 v1.2-current | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-15-v1.2-current/01-pc-wintel-observe-v1.2.md` | 01 PC / Wintel 利润与股价观察 v1.2（当前版；正文标题仍写 v1.0，以文件名/目录版本为准）：窗口内是否上涨、站住、高峰月、利润是否集中、成员涨跌与利润表现；事后观察 | 01 | 涨幅 | v1.2 | 现行 | PC / Wintel 窗口内股价涨跌、高峰与回撤、利润集中度；利润与股价是否对得上（事后） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-15-v1.2-current/02-dotcom-observe-v1.2.md` | 02 互联网 / Dot-com 利润与股价观察 v1.2（当前版；正文标题仍写 v1.0，以文件名/目录版本为准）：窗口内是否上涨、站住、高峰月、利润是否集中、成员涨跌与利润表现；事后观察 | 02 | 涨幅 | v1.2 | 现行 | 互联网 / Dot-com 窗口内股价涨跌、高峰与回撤、利润集中度；利润与股价是否对得上（事后） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-15-v1.2-current/03-telecom-fiber-observe-v1.2.md` | 03 电信与光纤过剩（含3G牌照） 利润与股价观察 v1.2（当前版；正文标题仍写 v1.0，以文件名/目录版本为准）：窗口内是否上涨、站住、高峰月、利润是否集中、成员涨跌与利润表现；事后观察 | 03 | 涨幅 | v1.2 | 现行 | 电信与光纤过剩（含3G牌照） 窗口内股价涨跌、高峰与回撤、利润集中度；利润与股价是否对得上（事后） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-15-v1.2-current/04-search-ads-observe-v1.2.md` | 04 搜索与效果广告 利润与股价观察 v1.2（当前版；正文标题仍写 v1.0，以文件名/目录版本为准）：窗口内是否上涨、站住、高峰月、利润是否集中、成员涨跌与利润表现；事后观察 | 04 | 涨幅 | v1.2 | 现行 | 搜索与效果广告 窗口内股价涨跌、高峰与回撤、利润集中度；利润与股价是否对得上（事后） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-15-v1.2-current/05-web2-social-observe-v1.2.md` | 05 Web 2.0 / 社交 利润与股价观察 v1.2（当前版；正文标题仍写 v1.0，以文件名/目录版本为准）：窗口内是否上涨、站住、高峰月、利润是否集中、成员涨跌与利润表现；事后观察 | 05 | 涨幅 | v1.2 | 现行 | Web 2.0 / 社交 窗口内股价涨跌、高峰与回撤、利润集中度；利润与股价是否对得上（事后） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-15-v1.2-current/06-ecommerce-observe-v1.2.md` | 06 电子商务 利润与股价观察 v1.2（当前版；正文标题仍写 v1.0，以文件名/目录版本为准）：窗口内是否上涨、站住、高峰月、利润是否集中、成员涨跌与利润表现；事后观察 | 06 | 涨幅 | v1.2 | 现行 | 电子商务 窗口内股价涨跌、高峰与回撤、利润集中度；利润与股价是否对得上（事后） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-15-v1.2-current/07-cloud-saas-observe-v1.2.md` | 07 云计算 / SaaS 利润与股价观察 v1.2（当前版；正文标题仍写 v1.0，以文件名/目录版本为准）：窗口内是否上涨、站住、高峰月、利润是否集中、成员涨跌与利润表现；事后观察 | 07 | 涨幅 | v1.2 | 现行 | 云计算 / SaaS 窗口内股价涨跌、高峰与回撤、利润集中度；利润与股价是否对得上（事后） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-15-v1.2-current/08-mobile-observe-v1.2.md` | 08 移动互联网 / 智能手机 利润与股价观察 v1.2（当前版；正文标题仍写 v1.0，以文件名/目录版本为准）：窗口内是否上涨、站住、高峰月、利润是否集中、成员涨跌与利润表现；事后观察 | 08 | 涨幅 | v1.2 | 现行 | 移动互联网 / 智能手机 窗口内股价涨跌、高峰与回撤、利润集中度；利润与股价是否对得上（事后） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-15-v1.2-current/09-sharing-observe-v1.2.md` | 09 共享经济 / 平台中介 利润与股价观察 v1.2（当前版；正文标题仍写 v1.0，以文件名/目录版本为准）：窗口内是否上涨、站住、高峰月、利润是否集中、成员涨跌与利润表现；事后观察 | 09 | 涨幅 | v1.2 | 现行 | 共享经济 / 平台中介 窗口内股价涨跌、高峰与回撤、利润集中度；利润与股价是否对得上（事后） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-15-v1.2-current/10-fintech-payments-observe-v1.2.md` | 10 金融科技与移动支付 利润与股价观察 v1.2（当前版；正文标题仍写 v1.0，以文件名/目录版本为准）：窗口内是否上涨、站住、高峰月、利润是否集中、成员涨跌与利润表现；事后观察 | 10 | 涨幅 | v1.2 | 现行 | 金融科技与移动支付 窗口内股价涨跌、高峰与回撤、利润集中度；利润与股价是否对得上（事后） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-15-v1.2-current/11-bigdata-mobile-ads-observe-v1.2.md` | 11 大数据 / 算法与移动广告 利润与股价观察 v1.2（当前版；正文标题仍写 v1.0，以文件名/目录版本为准）：窗口内是否上涨、站住、高峰月、利润是否集中、成员涨跌与利润表现；事后观察 | 11 | 涨幅 | v1.2 | 现行 | 大数据 / 算法与移动广告 窗口内股价涨跌、高峰与回撤、利润集中度；利润与股价是否对得上（事后） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-15-v1.2-current/12-streaming-observe-v1.2.md` | 12 数字媒体与流媒体 利润与股价观察 v1.2（当前版；正文标题仍写 v1.0，以文件名/目录版本为准）：窗口内是否上涨、站住、高峰月、利润是否集中、成员涨跌与利润表现；事后观察 | 12 | 涨幅 | v1.2 | 现行 | 数字媒体与流媒体 窗口内股价涨跌、高峰与回撤、利润集中度；利润与股价是否对得上（事后） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-15-v1.2-current/13-deep-learning-observe-v1.2.md` | 13 AI / 深度学习复兴 利润与股价观察 v1.2（当前版；正文标题仍写 v1.0，以文件名/目录版本为准）：窗口内是否上涨、站住、高峰月、利润是否集中、成员涨跌与利润表现；事后观察 | 13 | 涨幅 | v1.2 | 现行 | AI / 深度学习复兴 窗口内股价涨跌、高峰与回撤、利润集中度；利润与股价是否对得上（事后） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-15-v1.2-current/14-autonomous-driving-observe-v1.2.md` | 14 自动驾驶 利润与股价观察 v1.2（当前版；正文标题仍写 v1.0，以文件名/目录版本为准）：窗口内是否上涨、站住、高峰月、利润是否集中、成员涨跌与利润表现；事后观察 | 14 | 涨幅 | v1.2 | 现行 | 自动驾驶 窗口内股价涨跌、高峰与回撤、利润集中度；利润与股价是否对得上（事后） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-15-v1.2-current/15-crypto-web3-observe-v1.2.md` | 15 区块链 / Web3 / 加密 利润与股价观察 v1.2（当前版；正文标题仍写 v1.0，以文件名/目录版本为准）：窗口内是否上涨、站住、高峰月、利润是否集中、成员涨跌与利润表现；事后观察 | 15 | 涨幅 | v1.2 | 现行 | 区块链 / Web3 / 加密 窗口内股价涨跌、高峰与回撤、利润集中度；利润与股价是否对得上（事后） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-15-v1.2-current/16-electric-vehicles-observe-v1.2.md` | 16 电动车与新能源车 利润与股价观察 v1.2（当前版；正文标题仍写 v1.0，以文件名/目录版本为准）：窗口内是否上涨、站住、高峰月、利润是否集中、成员涨跌与利润表现；事后观察 | 16 | 涨幅 | v1.2 | 现行 | 电动车与新能源车 窗口内股价涨跌、高峰与回撤、利润集中度；利润与股价是否对得上（事后） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-15-v1.2-current/17-metaverse-observe-v1.2.md` | 17 元宇宙 利润与股价观察 v1.2（当前版；正文标题仍写 v1.0，以文件名/目录版本为准）：窗口内是否上涨、站住、高峰月、利润是否集中、成员涨跌与利润表现；事后观察 | 17 | 涨幅 | v1.2 | 现行 | 元宇宙 窗口内股价涨跌、高峰与回撤、利润集中度；利润与股价是否对得上（事后） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-15-v1.2-current/18-generative-ai-observe-v1.2.md` | 18 生成式 AI / 大模型 利润与股价观察 v1.2（当前版；正文标题仍写 v1.0，以文件名/目录版本为准）：窗口内是否上涨、站住、高峰月、利润是否集中、成员涨跌与利润表现；事后观察 | 18 | 涨幅 | v1.2 | 现行 | 生成式 AI / 大模型 窗口内股价涨跌、高峰与回撤、利润集中度；利润与股价是否对得上（事后） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-15-v1.2-current/19-semiconductors-observe-v1.2.md` | 19 半导体、芯片短缺与供应链主权 利润与股价观察 v1.2（当前版；正文标题仍写 v1.0，以文件名/目录版本为准）：窗口内是否上涨、站住、高峰月、利润是否集中、成员涨跌与利润表现；事后观察 | 19 | 涨幅 | v1.2 | 现行 | 半导体、芯片短缺与供应链主权 窗口内股价涨跌、高峰与回撤、利润集中度；利润与股价是否对得上（事后） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-15-v1.2-current/20-ai-compute-power-observe-v1.2.md` | 20 生成式 AI 的算力与电力基础设施 利润与股价观察 v1.2（当前版；正文标题仍写 v1.0，以文件名/目录版本为准）：窗口内是否上涨、站住、高峰月、利润是否集中、成员涨跌与利润表现；事后观察 | 20 | 涨幅 | v1.2 | 现行 | 生成式 AI 的算力与电力基础设施 窗口内股价涨跌、高峰与回撤、利润集中度；利润与股价是否对得上（事后） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-15-v1.2-current/21-humanoid-robots-observe-v1.2.md` | 21 人形机器人 / 具身智能 利润与股价观察 v1.2（当前版；正文标题仍写 v1.0，以文件名/目录版本为准）：窗口内是否上涨、站住、高峰月、利润是否集中、成员涨跌与利润表现；事后观察 | 21 | 涨幅 | v1.2 | 现行 | 人形机器人 / 具身智能 窗口内股价涨跌、高峰与回撤、利润集中度；利润与股价是否对得上（事后） | 未入库（仅在项目存储/Mac mini，未入库） |
| `profit/20261214/README.md` | 2026-12-14 利润流动报告目录说明（文件清单：21 主叙事、2 综合、19 支线、1 长期亏损分析；文件已原样复制到 docs/profit-flow/） | 全局 | 利润 | 无版本号 | 仅背景 | 利润流动报告有哪些、各对应哪条叙事 | 已入库（原存储路径 `docs/mac-mini-organized/20-profit/2026-12-14-v1.0-profit-flow-reports/README.md`） |
| `docs/mac-mini-organized/20-profit/2026-12-15-v1.0/02-dotcom-reports/02-dotcom-61-cross-conclusions-v1.0.md` | 叙事 02：61 家涨跌×退市×利润留存交叉结论（仅依据 return-margin-delist 与 profit-retention 两表） | 02 | 利润 | v1.0 | 现行 | 02 Dotcom 里涨得多的公司是否利润留存、是否退市 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/20-profit/2026-12-15-v1.0/02-dotcom-reports/02-dotcom-61-profit-retention-v1.0.md` | 叙事 02：61 家窗口内利润留存判定（1998–2003 累计净利/FCF；留存成功/中间态/一直亏损/数据缺失规则） | 02 | 利润 | v1.0 | 现行 | 02 Dotcom 哪些公司留住利润、哪些一直亏损 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/20-profit/2026-12-15-v1.0/02-dotcom-reports/02-dotcom-concept-count-v1.0.md` | 叙事 02 概念拓展：在 586 家拓展并集上按行业/SIC 严格判定 Dotcom 概念，得 54 家新增 | 02 | 利润 | v1.0 | 现行 | 02 的 full 名单（61=7 种子+54 新增）怎么来的 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/20-profit/2026-12-15-v1.0/02-dotcom-reports/02-dotcom-participants-v1.0.md` | 叙事 02 窗口内参与公司一览（7 家种子成员、高峰月 2000-01、日线高峰日 2000-02-11） | 02 | 利润 | v1.0 | 现行 | 02 种子公司窗口内表现一览 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/20-profit/2026-12-15-v1.0/02-dotcom-reports/02-dotcom-seed-expansion-v1.0.md` | 叙事 02 种子公司窗口内拓展：规则 A/B 等行业与 SIC 拓展到 586 家并集 | 02 | 利润 | v1.0 | 现行 | 02 名单扩展的规则与规模 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/20-profit/2026-12-15-v1.0/annual-sales-profit/02-21-annual-sales-profit-v1.0.csv` | 02–21 叙事各公司年度销售与净利明细 csv（含首次公开日、状态；1998-01 以前财务标未核） | 全局 | 利润 | v1.0 | 现行 | 某种子公司某年的收入与净利（首次公开口径） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/20-profit/2026-12-15-v1.0/full-csv/01-pc-wintel-172-profit-retention-v1.0.csv` | 01 PC / Wintel 全员（172 家）利润留存判定 csv：累计净利、累计 FCF、留存成功/中间态/一直亏损/数据缺失、逐年明细 | 01 | 利润 | v1.0 | 现行 | PC / Wintel 哪些公司把利润留住了、哪些一直亏损（逐家查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/20-profit/2026-12-15-v1.0/full-csv/02-dotcom-61-profit-retention-v1.0.csv` | 02 互联网 / Dot-com 全员（61 家）利润留存判定 csv：累计净利、累计 FCF、留存成功/中间态/一直亏损/数据缺失、逐年明细 | 02 | 利润 | v1.0 | 现行 | 互联网 / Dot-com 哪些公司把利润留住了、哪些一直亏损（逐家查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/20-profit/2026-12-15-v1.0/full-csv/03-telecom-fiber-337-profit-retention-v1.0.csv` | 03 电信与光纤过剩（含3G牌照） 全员（337 家）利润留存判定 csv：累计净利、累计 FCF、留存成功/中间态/一直亏损/数据缺失、逐年明细 | 03 | 利润 | v1.0 | 现行 | 电信与光纤过剩（含3G牌照） 哪些公司把利润留住了、哪些一直亏损（逐家查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/20-profit/2026-12-15-v1.0/full-csv/04-search-ads-9-profit-retention-v1.0.csv` | 04 搜索与效果广告 全员（9 家）利润留存判定 csv：累计净利、累计 FCF、留存成功/中间态/一直亏损/数据缺失、逐年明细 | 04 | 利润 | v1.0 | 现行 | 搜索与效果广告 哪些公司把利润留住了、哪些一直亏损（逐家查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/20-profit/2026-12-15-v1.0/full-csv/05-web2-social-4-profit-retention-v1.0.csv` | 05 Web 2.0 / 社交 全员（4 家）利润留存判定 csv：累计净利、累计 FCF、留存成功/中间态/一直亏损/数据缺失、逐年明细 | 05 | 利润 | v1.0 | 现行 | Web 2.0 / 社交 哪些公司把利润留住了、哪些一直亏损（逐家查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/20-profit/2026-12-15-v1.0/full-csv/06-ecommerce-96-profit-retention-v1.0.csv` | 06 电子商务 全员（96 家）利润留存判定 csv：累计净利、累计 FCF、留存成功/中间态/一直亏损/数据缺失、逐年明细 | 06 | 利润 | v1.0 | 现行 | 电子商务 哪些公司把利润留住了、哪些一直亏损（逐家查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/20-profit/2026-12-15-v1.0/full-csv/07-cloud-saas-13-profit-retention-v1.0.csv` | 07 云计算 / SaaS 全员（13 家）利润留存判定 csv：累计净利、累计 FCF、留存成功/中间态/一直亏损/数据缺失、逐年明细 | 07 | 利润 | v1.0 | 现行 | 云计算 / SaaS 哪些公司把利润留住了、哪些一直亏损（逐家查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/20-profit/2026-12-15-v1.0/full-csv/08-mobile-25-profit-retention-v1.0.csv` | 08 移动互联网 / 智能手机 全员（25 家）利润留存判定 csv：累计净利、累计 FCF、留存成功/中间态/一直亏损/数据缺失、逐年明细 | 08 | 利润 | v1.0 | 现行 | 移动互联网 / 智能手机 哪些公司把利润留住了、哪些一直亏损（逐家查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/20-profit/2026-12-15-v1.0/full-csv/09-sharing-6-profit-retention-v1.0.csv` | 09 共享经济 / 平台中介 全员（6 家）利润留存判定 csv：累计净利、累计 FCF、留存成功/中间态/一直亏损/数据缺失、逐年明细 | 09 | 利润 | v1.0 | 现行 | 共享经济 / 平台中介 哪些公司把利润留住了、哪些一直亏损（逐家查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/20-profit/2026-12-15-v1.0/full-csv/10-fintech-payments-97-profit-retention-v1.0.csv` | 10 金融科技与移动支付 全员（97 家）利润留存判定 csv：累计净利、累计 FCF、留存成功/中间态/一直亏损/数据缺失、逐年明细 | 10 | 利润 | v1.0 | 现行 | 金融科技与移动支付 哪些公司把利润留住了、哪些一直亏损（逐家查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/20-profit/2026-12-15-v1.0/full-csv/11-bigdata-mobile-ads-14-profit-retention-v1.0.csv` | 11 大数据 / 算法与移动广告 全员（14 家）利润留存判定 csv：累计净利、累计 FCF、留存成功/中间态/一直亏损/数据缺失、逐年明细 | 11 | 利润 | v1.0 | 现行 | 大数据 / 算法与移动广告 哪些公司把利润留住了、哪些一直亏损（逐家查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/20-profit/2026-12-15-v1.0/full-csv/12-streaming-146-profit-retention-v1.0.csv` | 12 数字媒体与流媒体 全员（146 家）利润留存判定 csv：累计净利、累计 FCF、留存成功/中间态/一直亏损/数据缺失、逐年明细 | 12 | 利润 | v1.0 | 现行 | 数字媒体与流媒体 哪些公司把利润留住了、哪些一直亏损（逐家查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/20-profit/2026-12-15-v1.0/full-csv/13-deep-learning-5-profit-retention-v1.0.csv` | 13 AI / 深度学习复兴 全员（5 家）利润留存判定 csv：累计净利、累计 FCF、留存成功/中间态/一直亏损/数据缺失、逐年明细 | 13 | 利润 | v1.0 | 现行 | AI / 深度学习复兴 哪些公司把利润留住了、哪些一直亏损（逐家查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/20-profit/2026-12-15-v1.0/full-csv/14-autonomous-driving-11-profit-retention-v1.0.csv` | 14 自动驾驶 全员（11 家）利润留存判定 csv：累计净利、累计 FCF、留存成功/中间态/一直亏损/数据缺失、逐年明细 | 14 | 利润 | v1.0 | 现行 | 自动驾驶 哪些公司把利润留住了、哪些一直亏损（逐家查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/20-profit/2026-12-15-v1.0/full-csv/15-crypto-web3-10-profit-retention-v1.0.csv` | 15 区块链 / Web3 / 加密 全员（10 家）利润留存判定 csv：累计净利、累计 FCF、留存成功/中间态/一直亏损/数据缺失、逐年明细 | 15 | 利润 | v1.0 | 现行 | 区块链 / Web3 / 加密 哪些公司把利润留住了、哪些一直亏损（逐家查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/20-profit/2026-12-15-v1.0/full-csv/16-electric-vehicles-51-profit-retention-v1.0.csv` | 16 电动车与新能源车 全员（51 家）利润留存判定 csv：累计净利、累计 FCF、留存成功/中间态/一直亏损/数据缺失、逐年明细 | 16 | 利润 | v1.0 | 现行 | 电动车与新能源车 哪些公司把利润留住了、哪些一直亏损（逐家查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/20-profit/2026-12-15-v1.0/full-csv/17-metaverse-35-profit-retention-v1.0.csv` | 17 元宇宙 全员（35 家）利润留存判定 csv：累计净利、累计 FCF、留存成功/中间态/一直亏损/数据缺失、逐年明细 | 17 | 利润 | v1.0 | 现行 | 元宇宙 哪些公司把利润留住了、哪些一直亏损（逐家查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/20-profit/2026-12-15-v1.0/full-csv/18-generative-ai-7-profit-retention-v1.0.csv` | 18 生成式 AI / 大模型 全员（7 家）利润留存判定 csv：累计净利、累计 FCF、留存成功/中间态/一直亏损/数据缺失、逐年明细 | 18 | 利润 | v1.0 | 现行 | 生成式 AI / 大模型 哪些公司把利润留住了、哪些一直亏损（逐家查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/20-profit/2026-12-15-v1.0/full-csv/19-semiconductors-177-profit-retention-v1.0.csv` | 19 半导体、芯片短缺与供应链主权 全员（177 家）利润留存判定 csv：累计净利、累计 FCF、留存成功/中间态/一直亏损/数据缺失、逐年明细 | 19 | 利润 | v1.0 | 现行 | 半导体、芯片短缺与供应链主权 哪些公司把利润留住了、哪些一直亏损（逐家查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/20-profit/2026-12-15-v1.0/full-csv/20-ai-compute-power-29-profit-retention-v1.0.csv` | 20 生成式 AI 的算力与电力基础设施 全员（29 家）利润留存判定 csv：累计净利、累计 FCF、留存成功/中间态/一直亏损/数据缺失、逐年明细 | 20 | 利润 | v1.0 | 现行 | 生成式 AI 的算力与电力基础设施 哪些公司把利润留住了、哪些一直亏损（逐家查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/20-profit/2026-12-15-v1.0/full-csv/21-humanoid-robots-16-profit-retention-v1.0.csv` | 21 人形机器人 / 具身智能 全员（16 家）利润留存判定 csv：累计净利、累计 FCF、留存成功/中间态/一直亏损/数据缺失、逐年明细 | 21 | 利润 | v1.0 | 现行 | 人形机器人 / 具身智能 哪些公司把利润留住了、哪些一直亏损（逐家查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/30-return-drawdown/2026-12-15-v1.0/return-margin-delist/01-pc-wintel-172-return-margin-delist-v1.0.csv` | 01 PC / Wintel 全员（172 家）涨幅/回撤/平均毛利率/退市 csv：起算月、高峰月、rise、drawdown、窗口后是否退市 | 01 | 涨幅 | v1.0 | 现行 | PC / Wintel 某公司窗口内涨多少、见顶后跌多少、是否退市（逐家查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/30-return-drawdown/2026-12-15-v1.0/return-margin-delist/02-dotcom-61-return-margin-delist-v1.0.csv` | 02 互联网 / Dot-com 全员（61 家）涨幅/回撤/平均毛利率/退市 csv：起算月、高峰月、rise、drawdown、窗口后是否退市 | 02 | 涨幅 | v1.0 | 现行 | 互联网 / Dot-com 某公司窗口内涨多少、见顶后跌多少、是否退市（逐家查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/30-return-drawdown/2026-12-15-v1.0/return-margin-delist/02-dotcom-61-return-margin-delist-v1.0.md` | 叙事 02：7 家种子+54 家严格 Dotcom 新增（共 61）涨跌与毛利率说明 | 02 | 涨幅 | v1.0 | 现行 | 02 全员窗口内涨幅、回撤、平均毛利率、退市情况的口径与摘要 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/30-return-drawdown/2026-12-15-v1.0/return-margin-delist/03-telecom-fiber-337-return-margin-delist-v1.0.csv` | 03 电信与光纤过剩（含3G牌照） 全员（337 家）涨幅/回撤/平均毛利率/退市 csv：起算月、高峰月、rise、drawdown、窗口后是否退市 | 03 | 涨幅 | v1.0 | 现行 | 电信与光纤过剩（含3G牌照） 某公司窗口内涨多少、见顶后跌多少、是否退市（逐家查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/30-return-drawdown/2026-12-15-v1.0/return-margin-delist/04-search-ads-9-return-margin-delist-v1.0.csv` | 04 搜索与效果广告 全员（9 家）涨幅/回撤/平均毛利率/退市 csv：起算月、高峰月、rise、drawdown、窗口后是否退市 | 04 | 涨幅 | v1.0 | 现行 | 搜索与效果广告 某公司窗口内涨多少、见顶后跌多少、是否退市（逐家查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/30-return-drawdown/2026-12-15-v1.0/return-margin-delist/05-web2-social-4-return-margin-delist-v1.0.csv` | 05 Web 2.0 / 社交 全员（4 家）涨幅/回撤/平均毛利率/退市 csv：起算月、高峰月、rise、drawdown、窗口后是否退市 | 05 | 涨幅 | v1.0 | 现行 | Web 2.0 / 社交 某公司窗口内涨多少、见顶后跌多少、是否退市（逐家查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/30-return-drawdown/2026-12-15-v1.0/return-margin-delist/06-ecommerce-96-return-margin-delist-v1.0.csv` | 06 电子商务 全员（96 家）涨幅/回撤/平均毛利率/退市 csv：起算月、高峰月、rise、drawdown、窗口后是否退市 | 06 | 涨幅 | v1.0 | 现行 | 电子商务 某公司窗口内涨多少、见顶后跌多少、是否退市（逐家查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/30-return-drawdown/2026-12-15-v1.0/return-margin-delist/07-cloud-saas-13-return-margin-delist-v1.0.csv` | 07 云计算 / SaaS 全员（13 家）涨幅/回撤/平均毛利率/退市 csv：起算月、高峰月、rise、drawdown、窗口后是否退市 | 07 | 涨幅 | v1.0 | 现行 | 云计算 / SaaS 某公司窗口内涨多少、见顶后跌多少、是否退市（逐家查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/30-return-drawdown/2026-12-15-v1.0/return-margin-delist/08-mobile-25-return-margin-delist-v1.0.csv` | 08 移动互联网 / 智能手机 全员（25 家）涨幅/回撤/平均毛利率/退市 csv：起算月、高峰月、rise、drawdown、窗口后是否退市 | 08 | 涨幅 | v1.0 | 现行 | 移动互联网 / 智能手机 某公司窗口内涨多少、见顶后跌多少、是否退市（逐家查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/30-return-drawdown/2026-12-15-v1.0/return-margin-delist/09-sharing-6-return-margin-delist-v1.0.csv` | 09 共享经济 / 平台中介 全员（6 家）涨幅/回撤/平均毛利率/退市 csv：起算月、高峰月、rise、drawdown、窗口后是否退市 | 09 | 涨幅 | v1.0 | 现行 | 共享经济 / 平台中介 某公司窗口内涨多少、见顶后跌多少、是否退市（逐家查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/30-return-drawdown/2026-12-15-v1.0/return-margin-delist/10-fintech-payments-97-return-margin-delist-v1.0.csv` | 10 金融科技与移动支付 全员（97 家）涨幅/回撤/平均毛利率/退市 csv：起算月、高峰月、rise、drawdown、窗口后是否退市 | 10 | 涨幅 | v1.0 | 现行 | 金融科技与移动支付 某公司窗口内涨多少、见顶后跌多少、是否退市（逐家查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/30-return-drawdown/2026-12-15-v1.0/return-margin-delist/11-bigdata-mobile-ads-14-return-margin-delist-v1.0.csv` | 11 大数据 / 算法与移动广告 全员（14 家）涨幅/回撤/平均毛利率/退市 csv：起算月、高峰月、rise、drawdown、窗口后是否退市 | 11 | 涨幅 | v1.0 | 现行 | 大数据 / 算法与移动广告 某公司窗口内涨多少、见顶后跌多少、是否退市（逐家查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/30-return-drawdown/2026-12-15-v1.0/return-margin-delist/12-streaming-146-return-margin-delist-v1.0.csv` | 12 数字媒体与流媒体 全员（146 家）涨幅/回撤/平均毛利率/退市 csv：起算月、高峰月、rise、drawdown、窗口后是否退市 | 12 | 涨幅 | v1.0 | 现行 | 数字媒体与流媒体 某公司窗口内涨多少、见顶后跌多少、是否退市（逐家查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/30-return-drawdown/2026-12-15-v1.0/return-margin-delist/13-deep-learning-5-return-margin-delist-v1.0.csv` | 13 AI / 深度学习复兴 全员（5 家）涨幅/回撤/平均毛利率/退市 csv：起算月、高峰月、rise、drawdown、窗口后是否退市 | 13 | 涨幅 | v1.0 | 现行 | AI / 深度学习复兴 某公司窗口内涨多少、见顶后跌多少、是否退市（逐家查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/30-return-drawdown/2026-12-15-v1.0/return-margin-delist/14-autonomous-driving-11-return-margin-delist-v1.0.csv` | 14 自动驾驶 全员（11 家）涨幅/回撤/平均毛利率/退市 csv：起算月、高峰月、rise、drawdown、窗口后是否退市 | 14 | 涨幅 | v1.0 | 现行 | 自动驾驶 某公司窗口内涨多少、见顶后跌多少、是否退市（逐家查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/30-return-drawdown/2026-12-15-v1.0/return-margin-delist/15-crypto-web3-10-return-margin-delist-v1.0.csv` | 15 区块链 / Web3 / 加密 全员（10 家）涨幅/回撤/平均毛利率/退市 csv：起算月、高峰月、rise、drawdown、窗口后是否退市 | 15 | 涨幅 | v1.0 | 现行 | 区块链 / Web3 / 加密 某公司窗口内涨多少、见顶后跌多少、是否退市（逐家查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/30-return-drawdown/2026-12-15-v1.0/return-margin-delist/16-electric-vehicles-51-return-margin-delist-v1.0.csv` | 16 电动车与新能源车 全员（51 家）涨幅/回撤/平均毛利率/退市 csv：起算月、高峰月、rise、drawdown、窗口后是否退市 | 16 | 涨幅 | v1.0 | 现行 | 电动车与新能源车 某公司窗口内涨多少、见顶后跌多少、是否退市（逐家查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/30-return-drawdown/2026-12-15-v1.0/return-margin-delist/17-metaverse-35-return-margin-delist-v1.0.csv` | 17 元宇宙 全员（35 家）涨幅/回撤/平均毛利率/退市 csv：起算月、高峰月、rise、drawdown、窗口后是否退市 | 17 | 涨幅 | v1.0 | 现行 | 元宇宙 某公司窗口内涨多少、见顶后跌多少、是否退市（逐家查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/30-return-drawdown/2026-12-15-v1.0/return-margin-delist/18-generative-ai-7-return-margin-delist-v1.0.csv` | 18 生成式 AI / 大模型 全员（7 家）涨幅/回撤/平均毛利率/退市 csv：起算月、高峰月、rise、drawdown、窗口后是否退市 | 18 | 涨幅 | v1.0 | 现行 | 生成式 AI / 大模型 某公司窗口内涨多少、见顶后跌多少、是否退市（逐家查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/30-return-drawdown/2026-12-15-v1.0/return-margin-delist/19-semiconductors-177-return-margin-delist-v1.0.csv` | 19 半导体、芯片短缺与供应链主权 全员（177 家）涨幅/回撤/平均毛利率/退市 csv：起算月、高峰月、rise、drawdown、窗口后是否退市 | 19 | 涨幅 | v1.0 | 现行 | 半导体、芯片短缺与供应链主权 某公司窗口内涨多少、见顶后跌多少、是否退市（逐家查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/30-return-drawdown/2026-12-15-v1.0/return-margin-delist/20-ai-compute-power-29-return-margin-delist-v1.0.csv` | 20 生成式 AI 的算力与电力基础设施 全员（29 家）涨幅/回撤/平均毛利率/退市 csv：起算月、高峰月、rise、drawdown、窗口后是否退市 | 20 | 涨幅 | v1.0 | 现行 | 生成式 AI 的算力与电力基础设施 某公司窗口内涨多少、见顶后跌多少、是否退市（逐家查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/30-return-drawdown/2026-12-15-v1.0/return-margin-delist/21-humanoid-robots-16-return-margin-delist-v1.0.csv` | 21 人形机器人 / 具身智能 全员（16 家）涨幅/回撤/平均毛利率/退市 csv：起算月、高峰月、rise、drawdown、窗口后是否退市 | 21 | 涨幅 | v1.0 | 现行 | 人形机器人 / 具身智能 某公司窗口内涨多少、见顶后跌多少、是否退市（逐家查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/30-return-drawdown/2026-12-15-v1.0/toprise/00-toprise-csv-only-patterns-v1.0.md` | Toprise 仅用 csv 的规律总结（英文；区分事后结果与当时可观测/反推字段） | 全局 | 涨幅 | v1.0 | 现行 | 仅从数据表归纳的涨幅王特征；哪些是当时可观测的 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/30-return-drawdown/2026-12-15-v1.0/toprise/00-toprise-general-patterns-v1.0.md` | 涨幅王跨叙事整体规律：通读 01–21 后合成的稳定特征（Top10/上四分位 vs Rest），含小样本提示；事后观察 | 全局 | 涨幅 | v1.0 | 现行 | 各叙事窗内涨得最多的公司有什么共同特征；涨幅能否当滤网 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/30-return-drawdown/2026-12-15-v1.0/toprise/00-toprise-index-v1.0.md` | 01–21 涨幅王特征索引：口径、与 detail 模板的已知差异（02 少数公司高峰月 PS/市值取值日不同）、各叙事文件一览 | 全局 | 涨幅 | v1.0 | 现行 | 涨幅王报告的口径与文件对应；与旧模板的差异 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/30-return-drawdown/2026-12-15-v1.0/toprise/01-pc-wintel-top-gainers-traits-v1.0.csv` | 01 PC / Wintel 涨幅王特征明细 csv（逐家：rise、cohort、留存、退市、SIC、规模、高峰月 PS/市值等） | 01 | 涨幅 | v1.0 | 现行 | PC / Wintel 逐家涨幅排名与特征（查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/30-return-drawdown/2026-12-15-v1.0/toprise/01-pc-wintel-top-gainers-traits-v1.0.md` | 01 PC / Wintel 窗内涨幅王特征报告：Top10/上四分位 vs Rest，种子占比、留存、回撤、退市、毛利率、规模、高峰月 PS/市值；事后观察与当时反推分开 | 01 | 涨幅 | v1.0 | 现行 | PC / Wintel 窗内涨得最多的公司特征；涨幅与利润留存/退市的关系 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/30-return-drawdown/2026-12-15-v1.0/toprise/02-dotcom-top-gainers-traits-v1.0.csv` | 02 互联网 / Dot-com 涨幅王特征明细 csv（逐家：rise、cohort、留存、退市、SIC、规模、高峰月 PS/市值等） | 02 | 涨幅 | v1.0 | 现行 | 互联网 / Dot-com 逐家涨幅排名与特征（查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/30-return-drawdown/2026-12-15-v1.0/toprise/02-dotcom-top-gainers-traits-v1.0.md` | 02 互联网 / Dot-com 窗内涨幅王特征报告：Top10/上四分位 vs Rest，种子占比、留存、回撤、退市、毛利率、规模、高峰月 PS/市值；事后观察与当时反推分开 | 02 | 涨幅 | v1.0 | 现行 | 互联网 / Dot-com 窗内涨得最多的公司特征；涨幅与利润留存/退市的关系 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/30-return-drawdown/2026-12-15-v1.0/toprise/03-telecom-fiber-top-gainers-traits-v1.0.csv` | 03 电信与光纤过剩（含3G牌照） 涨幅王特征明细 csv（逐家：rise、cohort、留存、退市、SIC、规模、高峰月 PS/市值等） | 03 | 涨幅 | v1.0 | 现行 | 电信与光纤过剩（含3G牌照） 逐家涨幅排名与特征（查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/30-return-drawdown/2026-12-15-v1.0/toprise/03-telecom-fiber-top-gainers-traits-v1.0.md` | 03 电信与光纤过剩（含3G牌照） 窗内涨幅王特征报告：Top10/上四分位 vs Rest，种子占比、留存、回撤、退市、毛利率、规模、高峰月 PS/市值；事后观察与当时反推分开 | 03 | 涨幅 | v1.0 | 现行 | 电信与光纤过剩（含3G牌照） 窗内涨得最多的公司特征；涨幅与利润留存/退市的关系 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/30-return-drawdown/2026-12-15-v1.0/toprise/04-search-ads-top-gainers-traits-v1.0.csv` | 04 搜索与效果广告 涨幅王特征明细 csv（逐家：rise、cohort、留存、退市、SIC、规模、高峰月 PS/市值等） | 04 | 涨幅 | v1.0 | 现行 | 搜索与效果广告 逐家涨幅排名与特征（查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/30-return-drawdown/2026-12-15-v1.0/toprise/04-search-ads-top-gainers-traits-v1.0.md` | 04 搜索与效果广告 窗内涨幅王特征报告：Top10/上四分位 vs Rest，种子占比、留存、回撤、退市、毛利率、规模、高峰月 PS/市值；事后观察与当时反推分开 | 04 | 涨幅 | v1.0 | 现行 | 搜索与效果广告 窗内涨得最多的公司特征；涨幅与利润留存/退市的关系 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/30-return-drawdown/2026-12-15-v1.0/toprise/05-web2-social-top-gainers-traits-v1.0.csv` | 05 Web 2.0 / 社交 涨幅王特征明细 csv（逐家：rise、cohort、留存、退市、SIC、规模、高峰月 PS/市值等） | 05 | 涨幅 | v1.0 | 现行 | Web 2.0 / 社交 逐家涨幅排名与特征（查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/30-return-drawdown/2026-12-15-v1.0/toprise/05-web2-social-top-gainers-traits-v1.0.md` | 05 Web 2.0 / 社交 窗内涨幅王特征报告：Top10/上四分位 vs Rest，种子占比、留存、回撤、退市、毛利率、规模、高峰月 PS/市值；事后观察与当时反推分开 | 05 | 涨幅 | v1.0 | 现行 | Web 2.0 / 社交 窗内涨得最多的公司特征；涨幅与利润留存/退市的关系 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/30-return-drawdown/2026-12-15-v1.0/toprise/06-ecommerce-top-gainers-traits-v1.0.csv` | 06 电子商务 涨幅王特征明细 csv（逐家：rise、cohort、留存、退市、SIC、规模、高峰月 PS/市值等） | 06 | 涨幅 | v1.0 | 现行 | 电子商务 逐家涨幅排名与特征（查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/30-return-drawdown/2026-12-15-v1.0/toprise/06-ecommerce-top-gainers-traits-v1.0.md` | 06 电子商务 窗内涨幅王特征报告：Top10/上四分位 vs Rest，种子占比、留存、回撤、退市、毛利率、规模、高峰月 PS/市值；事后观察与当时反推分开 | 06 | 涨幅 | v1.0 | 现行 | 电子商务 窗内涨得最多的公司特征；涨幅与利润留存/退市的关系 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/30-return-drawdown/2026-12-15-v1.0/toprise/07-cloud-saas-top-gainers-traits-v1.0.csv` | 07 云计算 / SaaS 涨幅王特征明细 csv（逐家：rise、cohort、留存、退市、SIC、规模、高峰月 PS/市值等） | 07 | 涨幅 | v1.0 | 现行 | 云计算 / SaaS 逐家涨幅排名与特征（查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/30-return-drawdown/2026-12-15-v1.0/toprise/07-cloud-saas-top-gainers-traits-v1.0.md` | 07 云计算 / SaaS 窗内涨幅王特征报告：Top10/上四分位 vs Rest，种子占比、留存、回撤、退市、毛利率、规模、高峰月 PS/市值；事后观察与当时反推分开 | 07 | 涨幅 | v1.0 | 现行 | 云计算 / SaaS 窗内涨得最多的公司特征；涨幅与利润留存/退市的关系 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/30-return-drawdown/2026-12-15-v1.0/toprise/08-mobile-top-gainers-traits-v1.0.csv` | 08 移动互联网 / 智能手机 涨幅王特征明细 csv（逐家：rise、cohort、留存、退市、SIC、规模、高峰月 PS/市值等） | 08 | 涨幅 | v1.0 | 现行 | 移动互联网 / 智能手机 逐家涨幅排名与特征（查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/30-return-drawdown/2026-12-15-v1.0/toprise/08-mobile-top-gainers-traits-v1.0.md` | 08 移动互联网 / 智能手机 窗内涨幅王特征报告：Top10/上四分位 vs Rest，种子占比、留存、回撤、退市、毛利率、规模、高峰月 PS/市值；事后观察与当时反推分开 | 08 | 涨幅 | v1.0 | 现行 | 移动互联网 / 智能手机 窗内涨得最多的公司特征；涨幅与利润留存/退市的关系 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/30-return-drawdown/2026-12-15-v1.0/toprise/09-sharing-top-gainers-traits-v1.0.csv` | 09 共享经济 / 平台中介 涨幅王特征明细 csv（逐家：rise、cohort、留存、退市、SIC、规模、高峰月 PS/市值等） | 09 | 涨幅 | v1.0 | 现行 | 共享经济 / 平台中介 逐家涨幅排名与特征（查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/30-return-drawdown/2026-12-15-v1.0/toprise/09-sharing-top-gainers-traits-v1.0.md` | 09 共享经济 / 平台中介 窗内涨幅王特征报告：Top10/上四分位 vs Rest，种子占比、留存、回撤、退市、毛利率、规模、高峰月 PS/市值；事后观察与当时反推分开 | 09 | 涨幅 | v1.0 | 现行 | 共享经济 / 平台中介 窗内涨得最多的公司特征；涨幅与利润留存/退市的关系 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/30-return-drawdown/2026-12-15-v1.0/toprise/10-fintech-payments-top-gainers-traits-v1.0.csv` | 10 金融科技与移动支付 涨幅王特征明细 csv（逐家：rise、cohort、留存、退市、SIC、规模、高峰月 PS/市值等） | 10 | 涨幅 | v1.0 | 现行 | 金融科技与移动支付 逐家涨幅排名与特征（查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/30-return-drawdown/2026-12-15-v1.0/toprise/10-fintech-payments-top-gainers-traits-v1.0.md` | 10 金融科技与移动支付 窗内涨幅王特征报告：Top10/上四分位 vs Rest，种子占比、留存、回撤、退市、毛利率、规模、高峰月 PS/市值；事后观察与当时反推分开 | 10 | 涨幅 | v1.0 | 现行 | 金融科技与移动支付 窗内涨得最多的公司特征；涨幅与利润留存/退市的关系 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/30-return-drawdown/2026-12-15-v1.0/toprise/11-bigdata-mobile-ads-top-gainers-traits-v1.0.csv` | 11 大数据 / 算法与移动广告 涨幅王特征明细 csv（逐家：rise、cohort、留存、退市、SIC、规模、高峰月 PS/市值等） | 11 | 涨幅 | v1.0 | 现行 | 大数据 / 算法与移动广告 逐家涨幅排名与特征（查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/30-return-drawdown/2026-12-15-v1.0/toprise/11-bigdata-mobile-ads-top-gainers-traits-v1.0.md` | 11 大数据 / 算法与移动广告 窗内涨幅王特征报告：Top10/上四分位 vs Rest，种子占比、留存、回撤、退市、毛利率、规模、高峰月 PS/市值；事后观察与当时反推分开 | 11 | 涨幅 | v1.0 | 现行 | 大数据 / 算法与移动广告 窗内涨得最多的公司特征；涨幅与利润留存/退市的关系 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/30-return-drawdown/2026-12-15-v1.0/toprise/12-streaming-top-gainers-traits-v1.0.csv` | 12 数字媒体与流媒体 涨幅王特征明细 csv（逐家：rise、cohort、留存、退市、SIC、规模、高峰月 PS/市值等） | 12 | 涨幅 | v1.0 | 现行 | 数字媒体与流媒体 逐家涨幅排名与特征（查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/30-return-drawdown/2026-12-15-v1.0/toprise/12-streaming-top-gainers-traits-v1.0.md` | 12 数字媒体与流媒体 窗内涨幅王特征报告：Top10/上四分位 vs Rest，种子占比、留存、回撤、退市、毛利率、规模、高峰月 PS/市值；事后观察与当时反推分开 | 12 | 涨幅 | v1.0 | 现行 | 数字媒体与流媒体 窗内涨得最多的公司特征；涨幅与利润留存/退市的关系 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/30-return-drawdown/2026-12-15-v1.0/toprise/13-deep-learning-top-gainers-traits-v1.0.csv` | 13 AI / 深度学习复兴 涨幅王特征明细 csv（逐家：rise、cohort、留存、退市、SIC、规模、高峰月 PS/市值等） | 13 | 涨幅 | v1.0 | 现行 | AI / 深度学习复兴 逐家涨幅排名与特征（查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/30-return-drawdown/2026-12-15-v1.0/toprise/13-deep-learning-top-gainers-traits-v1.0.md` | 13 AI / 深度学习复兴 窗内涨幅王特征报告：Top10/上四分位 vs Rest，种子占比、留存、回撤、退市、毛利率、规模、高峰月 PS/市值；事后观察与当时反推分开 | 13 | 涨幅 | v1.0 | 现行 | AI / 深度学习复兴 窗内涨得最多的公司特征；涨幅与利润留存/退市的关系 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/30-return-drawdown/2026-12-15-v1.0/toprise/14-autonomous-driving-top-gainers-traits-v1.0.csv` | 14 自动驾驶 涨幅王特征明细 csv（逐家：rise、cohort、留存、退市、SIC、规模、高峰月 PS/市值等） | 14 | 涨幅 | v1.0 | 现行 | 自动驾驶 逐家涨幅排名与特征（查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/30-return-drawdown/2026-12-15-v1.0/toprise/14-autonomous-driving-top-gainers-traits-v1.0.md` | 14 自动驾驶 窗内涨幅王特征报告：Top10/上四分位 vs Rest，种子占比、留存、回撤、退市、毛利率、规模、高峰月 PS/市值；事后观察与当时反推分开 | 14 | 涨幅 | v1.0 | 现行 | 自动驾驶 窗内涨得最多的公司特征；涨幅与利润留存/退市的关系 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/30-return-drawdown/2026-12-15-v1.0/toprise/15-crypto-web3-top-gainers-traits-v1.0.csv` | 15 区块链 / Web3 / 加密 涨幅王特征明细 csv（逐家：rise、cohort、留存、退市、SIC、规模、高峰月 PS/市值等） | 15 | 涨幅 | v1.0 | 现行 | 区块链 / Web3 / 加密 逐家涨幅排名与特征（查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/30-return-drawdown/2026-12-15-v1.0/toprise/15-crypto-web3-top-gainers-traits-v1.0.md` | 15 区块链 / Web3 / 加密 窗内涨幅王特征报告：Top10/上四分位 vs Rest，种子占比、留存、回撤、退市、毛利率、规模、高峰月 PS/市值；事后观察与当时反推分开 | 15 | 涨幅 | v1.0 | 现行 | 区块链 / Web3 / 加密 窗内涨得最多的公司特征；涨幅与利润留存/退市的关系 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/30-return-drawdown/2026-12-15-v1.0/toprise/16-electric-vehicles-top-gainers-traits-v1.0.csv` | 16 电动车与新能源车 涨幅王特征明细 csv（逐家：rise、cohort、留存、退市、SIC、规模、高峰月 PS/市值等） | 16 | 涨幅 | v1.0 | 现行 | 电动车与新能源车 逐家涨幅排名与特征（查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/30-return-drawdown/2026-12-15-v1.0/toprise/16-electric-vehicles-top-gainers-traits-v1.0.md` | 16 电动车与新能源车 窗内涨幅王特征报告：Top10/上四分位 vs Rest，种子占比、留存、回撤、退市、毛利率、规模、高峰月 PS/市值；事后观察与当时反推分开 | 16 | 涨幅 | v1.0 | 现行 | 电动车与新能源车 窗内涨得最多的公司特征；涨幅与利润留存/退市的关系 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/30-return-drawdown/2026-12-15-v1.0/toprise/17-metaverse-top-gainers-traits-v1.0.csv` | 17 元宇宙 涨幅王特征明细 csv（逐家：rise、cohort、留存、退市、SIC、规模、高峰月 PS/市值等） | 17 | 涨幅 | v1.0 | 现行 | 元宇宙 逐家涨幅排名与特征（查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/30-return-drawdown/2026-12-15-v1.0/toprise/17-metaverse-top-gainers-traits-v1.0.md` | 17 元宇宙 窗内涨幅王特征报告：Top10/上四分位 vs Rest，种子占比、留存、回撤、退市、毛利率、规模、高峰月 PS/市值；事后观察与当时反推分开 | 17 | 涨幅 | v1.0 | 现行 | 元宇宙 窗内涨得最多的公司特征；涨幅与利润留存/退市的关系 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/30-return-drawdown/2026-12-15-v1.0/toprise/18-generative-ai-top-gainers-traits-v1.0.csv` | 18 生成式 AI / 大模型 涨幅王特征明细 csv（逐家：rise、cohort、留存、退市、SIC、规模、高峰月 PS/市值等） | 18 | 涨幅 | v1.0 | 现行 | 生成式 AI / 大模型 逐家涨幅排名与特征（查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/30-return-drawdown/2026-12-15-v1.0/toprise/18-generative-ai-top-gainers-traits-v1.0.md` | 18 生成式 AI / 大模型 窗内涨幅王特征报告：Top10/上四分位 vs Rest，种子占比、留存、回撤、退市、毛利率、规模、高峰月 PS/市值；事后观察与当时反推分开 | 18 | 涨幅 | v1.0 | 现行 | 生成式 AI / 大模型 窗内涨得最多的公司特征；涨幅与利润留存/退市的关系 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/30-return-drawdown/2026-12-15-v1.0/toprise/19-semiconductors-top-gainers-traits-v1.0.csv` | 19 半导体、芯片短缺与供应链主权 涨幅王特征明细 csv（逐家：rise、cohort、留存、退市、SIC、规模、高峰月 PS/市值等） | 19 | 涨幅 | v1.0 | 现行 | 半导体、芯片短缺与供应链主权 逐家涨幅排名与特征（查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/30-return-drawdown/2026-12-15-v1.0/toprise/19-semiconductors-top-gainers-traits-v1.0.md` | 19 半导体、芯片短缺与供应链主权 窗内涨幅王特征报告：Top10/上四分位 vs Rest，种子占比、留存、回撤、退市、毛利率、规模、高峰月 PS/市值；事后观察与当时反推分开 | 19 | 涨幅 | v1.0 | 现行 | 半导体、芯片短缺与供应链主权 窗内涨得最多的公司特征；涨幅与利润留存/退市的关系 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/30-return-drawdown/2026-12-15-v1.0/toprise/20-ai-compute-power-top-gainers-traits-v1.0.csv` | 20 生成式 AI 的算力与电力基础设施 涨幅王特征明细 csv（逐家：rise、cohort、留存、退市、SIC、规模、高峰月 PS/市值等） | 20 | 涨幅 | v1.0 | 现行 | 生成式 AI 的算力与电力基础设施 逐家涨幅排名与特征（查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/30-return-drawdown/2026-12-15-v1.0/toprise/20-ai-compute-power-top-gainers-traits-v1.0.md` | 20 生成式 AI 的算力与电力基础设施 窗内涨幅王特征报告：Top10/上四分位 vs Rest，种子占比、留存、回撤、退市、毛利率、规模、高峰月 PS/市值；事后观察与当时反推分开 | 20 | 涨幅 | v1.0 | 现行 | 生成式 AI 的算力与电力基础设施 窗内涨得最多的公司特征；涨幅与利润留存/退市的关系 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/30-return-drawdown/2026-12-15-v1.0/toprise/21-humanoid-robots-top-gainers-traits-v1.0.csv` | 21 人形机器人 / 具身智能 涨幅王特征明细 csv（逐家：rise、cohort、留存、退市、SIC、规模、高峰月 PS/市值等） | 21 | 涨幅 | v1.0 | 现行 | 人形机器人 / 具身智能 逐家涨幅排名与特征（查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/30-return-drawdown/2026-12-15-v1.0/toprise/21-humanoid-robots-top-gainers-traits-v1.0.md` | 21 人形机器人 / 具身智能 窗内涨幅王特征报告：Top10/上四分位 vs Rest，种子占比、留存、回撤、退市、毛利率、规模、高峰月 PS/市值；事后观察与当时反推分开 | 21 | 涨幅 | v1.0 | 现行 | 人形机器人 / 具身智能 窗内涨得最多的公司特征；涨幅与利润留存/退市的关系 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/40-seed-stories/2026-12-15-v1.0/02-full-top-gainers-traits-v1.0.csv` | 叙事 02 全员 61 家涨幅王特征明细 csv（detail 模板版；与 toprise 目录版高峰月 PS/市值取值日略有差异） | 02 | 涨幅 | v1.0 | 现行 | 02 涨幅王逐家特征（模板版） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/40-seed-stories/2026-12-15-v1.0/02-full-top-gainers-traits-v1.0.md` | 叙事 02 Dot-com 全员 61 家窗内涨幅王特征（detail 模板版；Top10 同 toprise 版，上四分位与全样本的高峰月 PS/市值中位数不同） | 02 | 涨幅 | v1.0 | 现行 | 02 涨幅王特征（模板版）；与 toprise 版差异 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/40-seed-stories/2026-12-15-v1.0/02-seed-amazon-amzn-window-story-v1.0.md` | 02 种子 Amazon（AMZN）窗内故事：逐年复权价、年度报表、估值、公司行动、8-K、高峰回撤 | 02 | 涨幅 | v1.0 | 现行 | Amazon 在 02 窗口内的股价/财务/事件时间线 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/40-seed-stories/2026-12-15-v1.0/02-seed-aol-time-warner-twx-window-story-v1.0.md` | 02 种子 AOL/Time Warner（TWX）窗内故事 | 02 | 涨幅 | v1.0 | 现行 | AOL/Time Warner 在 02 窗口内的股价/财务/事件时间线 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/40-seed-stories/2026-12-15-v1.0/02-seed-ebay-ebay-window-story-v1.0.md` | 02 种子 eBay（EBAY）窗内故事 | 02 | 涨幅 | v1.0 | 现行 | eBay 在 02 窗口内的股价/财务/事件时间线 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/40-seed-stories/2026-12-15-v1.0/02-seed-netscape-nscp-window-story-v1.0.md` | 02 种子 Netscape（NSCP）窗内故事（价格仅至被收购前，高峰后回撤缺失） | 02 | 涨幅 | v1.0 | 现行 | Netscape 在窗口内的股价/事件；为何缺回撤 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/40-seed-stories/2026-12-15-v1.0/02-seed-pets-com-ipet-window-story-v1.0.md` | 02 种子 Pets.com（IPET）窗内故事 | 02 | 涨幅 | v1.0 | 现行 | Pets.com 上市到清算的股价/事件（数据很短） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/40-seed-stories/2026-12-15-v1.0/02-seed-priceline-booking-bkng-window-story-v1.0.md` | 02 种子 Priceline/Booking（BKNG）窗内故事 | 02 | 涨幅 | v1.0 | 现行 | Priceline 在 02 窗口内的股价/财务/事件 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/40-seed-stories/2026-12-15-v1.0/02-seed-window-stories-index-v1.0.md` | 02 七家种子窗内详细故事索引：窗口 1994-08 至 2003-01，各家交易日数、起算→高峰涨幅、回撤、ARY 年数、行动与 8-K 条数 | 02 | 涨幅 | v1.0 | 现行 | 先看这张表，再按公司读窗内故事 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/40-seed-stories/2026-12-15-v1.0/02-seed-yahoo-yhoo-actions-events-story-v1.0.md` | 02 种子 Yahoo（YHOO）窗内故事——仅用 actions 与 events（不含价量财报） | 02 | 涨幅 | v1.0 | 现行 | Yahoo 窗内发生过哪些公司行动与 8-K 事件 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/40-seed-stories/2026-12-15-v1.0/02-seed-yahoo-yhoo-window-story-v1.0.md` | 02 种子 Yahoo（YHOO）窗内故事（含价量，加厚版） | 02 | 涨幅 | v1.0 | 现行 | Yahoo 在 02 窗口内的股价/财务/估值/事件完整时间线 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/40-seed-stories/2026-12-15-v1.0/02-yahoo-window-sharadar-reconstruct-v1.0.md` | 02 窗口内 Yahoo：本机 Sharadar 各表能还原什么（stocks 仅自 1997-12 起，1994-08～1997-12 无价） | 02 | 涨幅 | v1.0 | 现行 | Sharadar 能还原 Yahoo 哪一段；数据起点限制 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/40-seed-stories/2026-12-15-v1.0/02-yahoo-yhoo-annual-chronicle-v1.0.md` | Yahoo（YHOO）1995–2017 年度编年史：逐年股价、财报、行动与事件纪要 | 02 | 涨幅 | v1.0 | 现行 | Yahoo 某一年发生了什么 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/40-seed-stories/2026-12-15-v1.0/02-yahoo-yhoo-lifecycle-v1.0.csv` | Yahoo 全生命周期逐年明细 csv（涨跌、收盘、收入、净利、市值、PS/PE、行动、8-K） | 02 | 涨幅 | v1.0 | 现行 | Yahoo 某年的收入/净利/估值（查表） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/40-seed-stories/2026-12-15-v1.0/02-yahoo-yhoo-lifecycle-v1.0.md` | Yahoo（YHOO）全生命周期汇总：1997-12 上市价格至 2017-06 退市，逐年一览表 | 02 | 涨幅 | v1.0 | 现行 | Yahoo 从上市到退市的全过程 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/40-seed-stories/2026-12-15-v1.0/02-yahoo-yhoo-return-vs-fundamentals-v1.0.md` | Yahoo 1998–2005 年涨跌 vs 收入/净利/估值逐年对照（含 1998 年 +615%、峰值 PS 约 179） | 02 | 涨幅 | v1.0 | 现行 | 股价涨跌是否跟得上收入利润；Yahoo 估值峰值时的 PS/PE | 未入库（仅在项目存储/Mac mini，未入库） |
| `indicators/README.md` | Mac mini 指标目录 README：v0.5–v0.8 带版本号文档清单（5 份带版本号文档在存储里以无版本名存在） | 全局 | 整理 | 无版本号 | 仅背景 | 指标/模型文档的版本对应关系 | 已入库（原存储路径 `docs/mac-mini-organized/80-indicators-and-methods/2026-12-14-v0.5-v0.8-indicators/README.md`） |
| `history/README.md` | history 目录 README：利润与股价观察计划文件说明 | 全局 | 整理 | 无版本号 | 仅背景 | 计划文档放哪 | 已入库（原存储路径 `docs/mac-mini-organized/80-indicators-and-methods/2026-12-14-v1.0-history/README.md`） |
| `history/profit-price-plan-v1.0.md` | 利润与股价观察计划 v1.0：四个问题、四格对照、月线主窗口、取数未开始（计划阶段文件） | 全局 | 整理 | v1.0 | 仅背景 | 最初观察方案怎么设计；已被后续 observe v1.x 执行 | 已入库（原存储路径 `docs/mac-mini-organized/80-indicators-and-methods/2026-12-14-v1.0-history/profit-price-plan-v1.0.md`） |
| `methods/cross-narrative-full-v1.0.csv` | 21 条叙事全员表跨叙事对照 csv（家数、涨幅分布、回撤、退市、留存比例等指标列） | 全局 | 指标 | v1.0 | 现行 | 各叙事 full 全员的涨幅/回撤/退市/留存比例横向对照（查表） | 已入库（原存储路径 `docs/mac-mini-organized/80-indicators-and-methods/2026-12-15-v1.0-methods/cross-narrative-full-v1.0.csv`） |
| `methods/general-lessons-full-v1.0.md` | 21 条叙事全员公司表的一般性规律与教训（量化结论先读；事后观察，非交易规则） | 全局 | 指标 | v1.0 | 现行 | 全员口径下利润留存、涨幅、回撤、退市的跨叙事规律 | 已入库（原存储路径 `docs/mac-mini-organized/80-indicators-and-methods/2026-12-15-v1.0-methods/general-lessons-full-v1.0.md`） |
| `methods/investment-methods-from-full-members-v1.0.md` | 从全员表总结的投资方法：全员席位 1321/去重 1206，主要是排除与降级，不是挑赢家 | 全局 | 指标 | v1.0 | 现行 | 从全员数据能得出哪些排除性方法；限制 | 已入库（原存储路径 `docs/mac-mini-organized/80-indicators-and-methods/2026-12-15-v1.0-methods/investment-methods-from-full-members-v1.0.md`） |
| `docs/mac-mini-organized/98-needs-review/2026-12-15-v1.0-repo-meta/README.md` | 仓库根 README 占位（story-finder-investing，仅一行） | 全局 | 整理 | 无版本号 | 仅背景 | 无实质内容 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/mac-mini-organized/README.md` | 存储里 Mac mini 整理目录副本的说明（补同步 v1.5）：各子目录内容、文件数、观察报告以 v1.2-current 为准 | 全局 | 整理 | 无版本号（补同步 v1.5） | 仅背景 | 这些整理目录从哪来、哪些文件没复制 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/model-iteration-v0.8.md` | 模型迭代 v0.8：下一版按什么顺序补数据、补哪些缺口（本身不是新判断模型） | 全局 | 模型 | v0.8 | 现行 | v0.7 做不到什么；下一步先补什么数据 | 已入库 |
| `docs/narrative-chain.md` | 1990 年以来科技叙事通用叙事链：从 40 份材料归纳的八段链、成功与失败的共同特征、叙事接续、仍在运行的叙事 | 全局 | 叙事 | 无版本号 | 现行 | 叙事通常怎么起落；成败的共同特征和分叉；叙事如何接续 | 已入库 |
| `docs/narrative-inventory.md` | 1990–2026 主流科技叙事清单：什么算「叙事」的标准，21 条主流叙事简介，被判为子叙事/非主流的条目 | 全局 | 叙事 | 无版本号 | 现行 | 有哪些叙事、凭什么算主流、某主题为何只算子叙事 | 已入库 |
| `docs/narratives/01-pc-wintel.md` | 主流叙事原文 01 PC / Wintel（13 节：触发点、核心故事、时间线、资本周期、§10 成败原因、来源、资料缺口） | 01 | 叙事 | 无版本号 | 现行 | PC / Wintel 为什么起落、为何成/败、时间线、资本周期、资料缺口 | 已入库 |
| `docs/narratives/02-dotcom.md` | 主流叙事原文 02 互联网 / Dot-com（13 节：触发点、核心故事、时间线、资本周期、§10 成败原因、来源、资料缺口） | 02 | 叙事 | 无版本号 | 现行 | 互联网 / Dot-com 为什么起落、为何成/败、时间线、资本周期、资料缺口 | 已入库 |
| `docs/narratives/03-telecom-fiber.md` | 主流叙事原文 03 电信与光纤过剩（含3G牌照）（13 节：触发点、核心故事、时间线、资本周期、§10 成败原因、来源、资料缺口） | 03 | 叙事 | 无版本号 | 现行 | 电信与光纤过剩（含3G牌照） 为什么起落、为何成/败、时间线、资本周期、资料缺口 | 已入库 |
| `docs/narratives/04-search-ads.md` | 主流叙事原文 04 搜索与效果广告（13 节：触发点、核心故事、时间线、资本周期、§10 成败原因、来源、资料缺口） | 04 | 叙事 | 无版本号 | 现行 | 搜索与效果广告 为什么起落、为何成/败、时间线、资本周期、资料缺口 | 已入库 |
| `docs/narratives/05-web2-social.md` | 主流叙事原文 05 Web 2.0 / 社交（13 节：触发点、核心故事、时间线、资本周期、§10 成败原因、来源、资料缺口） | 05 | 叙事 | 无版本号 | 现行 | Web 2.0 / 社交 为什么起落、为何成/败、时间线、资本周期、资料缺口 | 已入库 |
| `docs/narratives/06-ecommerce.md` | 主流叙事原文 06 电子商务（13 节：触发点、核心故事、时间线、资本周期、§10 成败原因、来源、资料缺口） | 06 | 叙事 | 无版本号 | 现行 | 电子商务 为什么起落、为何成/败、时间线、资本周期、资料缺口 | 已入库 |
| `docs/narratives/07-cloud-saas.md` | 主流叙事原文 07 云计算 / SaaS（13 节：触发点、核心故事、时间线、资本周期、§10 成败原因、来源、资料缺口） | 07 | 叙事 | 无版本号 | 现行 | 云计算 / SaaS 为什么起落、为何成/败、时间线、资本周期、资料缺口 | 已入库 |
| `docs/narratives/08-mobile-smartphone.md` | 主流叙事原文 08 移动互联网 / 智能手机（13 节：触发点、核心故事、时间线、资本周期、§10 成败原因、来源、资料缺口） | 08 | 叙事 | 无版本号 | 现行 | 移动互联网 / 智能手机 为什么起落、为何成/败、时间线、资本周期、资料缺口 | 已入库 |
| `docs/narratives/09-sharing-platforms.md` | 主流叙事原文 09 共享经济 / 平台中介（13 节：触发点、核心故事、时间线、资本周期、§10 成败原因、来源、资料缺口） | 09 | 叙事 | 无版本号 | 现行 | 共享经济 / 平台中介 为什么起落、为何成/败、时间线、资本周期、资料缺口 | 已入库 |
| `docs/narratives/10-fintech-payments.md` | 主流叙事原文 10 金融科技与移动支付（13 节：触发点、核心故事、时间线、资本周期、§10 成败原因、来源、资料缺口） | 10 | 叙事 | 无版本号 | 现行 | 金融科技与移动支付 为什么起落、为何成/败、时间线、资本周期、资料缺口 | 已入库 |
| `docs/narratives/11-bigdata-mobile-ads.md` | 主流叙事原文 11 大数据 / 算法与移动广告（13 节：触发点、核心故事、时间线、资本周期、§10 成败原因、来源、资料缺口） | 11 | 叙事 | 无版本号 | 现行 | 大数据 / 算法与移动广告 为什么起落、为何成/败、时间线、资本周期、资料缺口 | 已入库 |
| `docs/narratives/12-streaming-media.md` | 主流叙事原文 12 数字媒体与流媒体（13 节：触发点、核心故事、时间线、资本周期、§10 成败原因、来源、资料缺口） | 12 | 叙事 | 无版本号 | 现行 | 数字媒体与流媒体 为什么起落、为何成/败、时间线、资本周期、资料缺口 | 已入库 |
| `docs/narratives/13-deep-learning.md` | 主流叙事原文 13 AI / 深度学习复兴（13 节：触发点、核心故事、时间线、资本周期、§10 成败原因、来源、资料缺口） | 13 | 叙事 | 无版本号 | 现行 | AI / 深度学习复兴 为什么起落、为何成/败、时间线、资本周期、资料缺口 | 已入库 |
| `docs/narratives/14-autonomous-driving.md` | 主流叙事原文 14 自动驾驶（13 节：触发点、核心故事、时间线、资本周期、§10 成败原因、来源、资料缺口） | 14 | 叙事 | 无版本号 | 现行 | 自动驾驶 为什么起落、为何成/败、时间线、资本周期、资料缺口 | 已入库 |
| `docs/narratives/15-crypto-web3.md` | 主流叙事原文 15 区块链 / Web3 / 加密（13 节：触发点、核心故事、时间线、资本周期、§10 成败原因、来源、资料缺口） | 15 | 叙事 | 无版本号 | 现行 | 区块链 / Web3 / 加密 为什么起落、为何成/败、时间线、资本周期、资料缺口 | 已入库 |
| `docs/narratives/16-electric-vehicles.md` | 主流叙事原文 16 电动车与新能源车（13 节：触发点、核心故事、时间线、资本周期、§10 成败原因、来源、资料缺口） | 16 | 叙事 | 无版本号 | 现行 | 电动车与新能源车 为什么起落、为何成/败、时间线、资本周期、资料缺口 | 已入库 |
| `docs/narratives/17-metaverse.md` | 主流叙事原文 17 元宇宙（13 节：触发点、核心故事、时间线、资本周期、§10 成败原因、来源、资料缺口） | 17 | 叙事 | 无版本号 | 现行 | 元宇宙 为什么起落、为何成/败、时间线、资本周期、资料缺口 | 已入库 |
| `docs/narratives/18-generative-ai.md` | 主流叙事原文 18 生成式 AI / 大模型（13 节：触发点、核心故事、时间线、资本周期、§10 成败原因、来源、资料缺口） | 18 | 叙事 | 无版本号 | 现行 | 生成式 AI / 大模型 为什么起落、为何成/败、时间线、资本周期、资料缺口 | 已入库 |
| `docs/narratives/19-semiconductors.md` | 主流叙事原文 19 半导体、芯片短缺与供应链主权（13 节：触发点、核心故事、时间线、资本周期、§10 成败原因、来源、资料缺口） | 19 | 叙事 | 无版本号 | 现行 | 半导体、芯片短缺与供应链主权 为什么起落、为何成/败、时间线、资本周期、资料缺口 | 已入库 |
| `docs/narratives/20-ai-compute-power.md` | 主流叙事原文 20 生成式 AI 的算力与电力基础设施（13 节：触发点、核心故事、时间线、资本周期、§10 成败原因、来源、资料缺口） | 20 | 叙事 | 无版本号 | 现行 | 生成式 AI 的算力与电力基础设施 为什么起落、为何成/败、时间线、资本周期、资料缺口 | 已入库 |
| `docs/narratives/21-humanoid-robots.md` | 主流叙事原文 21 人形机器人 / 具身智能（13 节：触发点、核心故事、时间线、资本周期、§10 成败原因、来源、资料缺口） | 21 | 叙事 | 无版本号 | 现行 | 人形机器人 / 具身智能 为什么起落、为何成/败、时间线、资本周期、资料缺口 | 已入库 |
| `docs/narratives/sub/3d-printing.md` | 子叙事原文 3D 打印（13 节，含 §10 为什么没有成为主流、资料缺口） | S04 | 叙事 | 无版本号 | 现行 | 3D 打印 的故事、热度周期、为何只是子叙事 | 已入库 |
| `docs/narratives/sub/3g.md` | 子叙事原文 3G（13 节，含 §10 为什么没有成为主流、资料缺口） | S01 | 叙事 | 无版本号 | 现行 | 3G 的故事、热度周期、为何只是子叙事 | 已入库 |
| `docs/narratives/sub/4g.md` | 子叙事原文 4G（13 节，含 §10 为什么没有成为主流、资料缺口） | S02 | 叙事 | 无版本号 | 现行 | 4G 的故事、热度周期、为何只是子叙事 | 已入库 |
| `docs/narratives/sub/5g.md` | 子叙事原文 5G（13 节，含 §10 为什么没有成为主流、资料缺口） | S03 | 叙事 | 无版本号 | 现行 | 5G 的故事、热度周期、为何只是子叙事 | 已入库 |
| `docs/narratives/sub/china-bike-sharing.md` | 子叙事原文 中国共享单车（13 节，含 §10 为什么没有成为主流、资料缺口） | S12 | 叙事 | 无版本号 | 现行 | 中国共享单车 的故事、热度周期、为何只是子叙事 | 已入库 |
| `docs/narratives/sub/china-local-services.md` | 子叙事原文 中国本地生活（13 节，含 §10 为什么没有成为主流、资料缺口） | S11 | 叙事 | 无版本号 | 现行 | 中国本地生活 的故事、热度周期、为何只是子叙事 | 已入库 |
| `docs/narratives/sub/china-platform-crackdown.md` | 子叙事原文 中国平台监管整顿（13 节，含 §10 为什么没有成为主流、资料缺口） | S13 | 叙事 | 无版本号 | 现行 | 中国平台监管整顿 的故事、热度周期、为何只是子叙事 | 已入库 |
| `docs/narratives/sub/clean-energy-power.md` | 子叙事原文 光伏风电与储能（13 节，含 §10 为什么没有成为主流、资料缺口） | S14 | 叙事 | 无版本号 | 现行 | 光伏风电与储能 的故事、热度周期、为何只是子叙事 | 已入库 |
| `docs/narratives/sub/commercial-space.md` | 子叙事原文 商业航天（13 节，含 §10 为什么没有成为主流、资料缺口） | S16 | 叙事 | 无版本号 | 现行 | 商业航天 的故事、热度周期、为何只是子叙事 | 已入库 |
| `docs/narratives/sub/cybersecurity.md` | 子叙事原文 网络安全（13 节，含 §10 为什么没有成为主流、资料缺口） | S08 | 叙事 | 无版本号 | 现行 | 网络安全 的故事、热度周期、为何只是子叙事 | 已入库 |
| `docs/narratives/sub/defense-tech.md` | 子叙事原文 国防科技（13 节，含 §10 为什么没有成为主流、资料缺口） | S17 | 叙事 | 无版本号 | 现行 | 国防科技 的故事、热度周期、为何只是子叙事 | 已入库 |
| `docs/narratives/sub/gaming.md` | 子叙事原文 游戏与电竞（13 节，含 §10 为什么没有成为主流、资料缺口） | S10 | 叙事 | 无版本号 | 现行 | 游戏与电竞 的故事、热度周期、为何只是子叙事 | 已入库 |
| `docs/narratives/sub/iot-wearables.md` | 子叙事原文 物联网与可穿戴（13 节，含 §10 为什么没有成为主流、资料缺口） | S05 | 叙事 | 无版本号 | 现行 | 物联网与可穿戴 的故事、热度周期、为何只是子叙事 | 已入库 |
| `docs/narratives/sub/nuclear-smr.md` | 子叙事原文 核电与 SMR（13 节，含 §10 为什么没有成为主流、资料缺口） | S15 | 叙事 | 无版本号 | 现行 | 核电与 SMR 的故事、热度周期、为何只是子叙事 | 已入库 |
| `docs/narratives/sub/open-source.md` | 子叙事原文 开源软件（13 节，含 §10 为什么没有成为主流、资料缺口） | S09 | 叙事 | 无版本号 | 现行 | 开源软件 的故事、热度周期、为何只是子叙事 | 已入库 |
| `docs/narratives/sub/quantum-computing.md` | 子叙事原文 量子计算（13 节，含 §10 为什么没有成为主流、资料缺口） | S07 | 叙事 | 无版本号 | 现行 | 量子计算 的故事、热度周期、为何只是子叙事 | 已入库 |
| `docs/narratives/sub/reasoning-agents.md` | 子叙事原文 推理模型与智能体（13 节，含 §10 为什么没有成为主流、资料缺口） | S19 | 叙事 | 无版本号 | 现行 | 推理模型与智能体 的故事、热度周期、为何只是子叙事 | 已入库 |
| `docs/narratives/sub/stay-at-home-stocks.md` | 子叙事原文 疫情宅家股（13 节，含 §10 为什么没有成为主流、资料缺口） | S18 | 叙事 | 无版本号 | 现行 | 疫情宅家股 的故事、热度周期、为何只是子叙事 | 已入库 |
| `docs/narratives/sub/vr-ar.md` | 子叙事原文 VR / AR（13 节，含 §10 为什么没有成为主流、资料缺口） | S06 | 叙事 | 无版本号 | 现行 | VR / AR 的故事、热度周期、为何只是子叙事 | 已入库 |
| `docs/profit-flow/01-pc-wintel-profit-v1.0.md` | 主流叙事利润流动 01 PC / Wintel（6 节：钱从哪来、利润沿链走向、高峰时利润是否出现、是否留在被定价公司、晚到多久、数字冲突与缺口） | 01 | 利润 | v1.0 | 现行 | PC / Wintel 谁付钱、谁赚走、利润留在哪层 | 已入库 |
| `docs/profit-flow/02-dotcom-profit-v1.0.md` | 主流叙事利润流动 02 互联网 / Dot-com（6 节：钱从哪来、利润沿链走向、高峰时利润是否出现、是否留在被定价公司、晚到多久、数字冲突与缺口） | 02 | 利润 | v1.0 | 现行 | 互联网 / Dot-com 谁付钱、谁赚走、利润留在哪层 | 已入库 |
| `docs/profit-flow/03-telecom-fiber-profit-v1.0.md` | 主流叙事利润流动 03 电信与光纤过剩（含3G牌照）（6 节：钱从哪来、利润沿链走向、高峰时利润是否出现、是否留在被定价公司、晚到多久、数字冲突与缺口） | 03 | 利润 | v1.0 | 现行 | 电信与光纤过剩（含3G牌照） 谁付钱、谁赚走、利润留在哪层 | 已入库 |
| `docs/profit-flow/04-search-ads-profit-v1.0.md` | 主流叙事利润流动 04 搜索与效果广告（6 节：钱从哪来、利润沿链走向、高峰时利润是否出现、是否留在被定价公司、晚到多久、数字冲突与缺口） | 04 | 利润 | v1.0 | 现行 | 搜索与效果广告 谁付钱、谁赚走、利润留在哪层 | 已入库 |
| `docs/profit-flow/05-web2-social-profit-v1.0.md` | 主流叙事利润流动 05 Web 2.0 / 社交（6 节：钱从哪来、利润沿链走向、高峰时利润是否出现、是否留在被定价公司、晚到多久、数字冲突与缺口） | 05 | 利润 | v1.0 | 现行 | Web 2.0 / 社交 谁付钱、谁赚走、利润留在哪层 | 已入库 |
| `docs/profit-flow/06-ecommerce-profit-v1.0.md` | 主流叙事利润流动 06 电子商务（6 节：钱从哪来、利润沿链走向、高峰时利润是否出现、是否留在被定价公司、晚到多久、数字冲突与缺口） | 06 | 利润 | v1.0 | 现行 | 电子商务 谁付钱、谁赚走、利润留在哪层 | 已入库 |
| `docs/profit-flow/07-cloud-saas-profit-v1.0.md` | 主流叙事利润流动 07 云计算 / SaaS（6 节：钱从哪来、利润沿链走向、高峰时利润是否出现、是否留在被定价公司、晚到多久、数字冲突与缺口） | 07 | 利润 | v1.0 | 现行 | 云计算 / SaaS 谁付钱、谁赚走、利润留在哪层 | 已入库 |
| `docs/profit-flow/08-mobile-smartphone-profit-v1.0.md` | 主流叙事利润流动 08 移动互联网 / 智能手机（6 节：钱从哪来、利润沿链走向、高峰时利润是否出现、是否留在被定价公司、晚到多久、数字冲突与缺口） | 08 | 利润 | v1.0 | 现行 | 移动互联网 / 智能手机 谁付钱、谁赚走、利润留在哪层 | 已入库 |
| `docs/profit-flow/09-sharing-platforms-profit-v1.0.md` | 主流叙事利润流动 09 共享经济 / 平台中介（6 节：钱从哪来、利润沿链走向、高峰时利润是否出现、是否留在被定价公司、晚到多久、数字冲突与缺口） | 09 | 利润 | v1.0 | 现行 | 共享经济 / 平台中介 谁付钱、谁赚走、利润留在哪层 | 已入库 |
| `docs/profit-flow/10-fintech-payments-profit-v1.0.md` | 主流叙事利润流动 10 金融科技与移动支付（6 节：钱从哪来、利润沿链走向、高峰时利润是否出现、是否留在被定价公司、晚到多久、数字冲突与缺口） | 10 | 利润 | v1.0 | 现行 | 金融科技与移动支付 谁付钱、谁赚走、利润留在哪层 | 已入库 |
| `docs/profit-flow/11-bigdata-mobile-ads-profit-v1.0.md` | 主流叙事利润流动 11 大数据 / 算法与移动广告（6 节：钱从哪来、利润沿链走向、高峰时利润是否出现、是否留在被定价公司、晚到多久、数字冲突与缺口） | 11 | 利润 | v1.0 | 现行 | 大数据 / 算法与移动广告 谁付钱、谁赚走、利润留在哪层 | 已入库 |
| `docs/profit-flow/12-streaming-media-profit-v1.0.md` | 主流叙事利润流动 12 数字媒体与流媒体（6 节：钱从哪来、利润沿链走向、高峰时利润是否出现、是否留在被定价公司、晚到多久、数字冲突与缺口） | 12 | 利润 | v1.0 | 现行 | 数字媒体与流媒体 谁付钱、谁赚走、利润留在哪层 | 已入库 |
| `docs/profit-flow/13-deep-learning-profit-v1.0.md` | 主流叙事利润流动 13 AI / 深度学习复兴（6 节：钱从哪来、利润沿链走向、高峰时利润是否出现、是否留在被定价公司、晚到多久、数字冲突与缺口） | 13 | 利润 | v1.0 | 现行 | AI / 深度学习复兴 谁付钱、谁赚走、利润留在哪层 | 已入库 |
| `docs/profit-flow/14-autonomous-driving-profit-v1.0.md` | 主流叙事利润流动 14 自动驾驶（6 节：钱从哪来、利润沿链走向、高峰时利润是否出现、是否留在被定价公司、晚到多久、数字冲突与缺口） | 14 | 利润 | v1.0 | 现行 | 自动驾驶 谁付钱、谁赚走、利润留在哪层 | 已入库 |
| `docs/profit-flow/15-crypto-web3-profit-v1.0.md` | 主流叙事利润流动 15 区块链 / Web3 / 加密（6 节：钱从哪来、利润沿链走向、高峰时利润是否出现、是否留在被定价公司、晚到多久、数字冲突与缺口） | 15 | 利润 | v1.0 | 现行 | 区块链 / Web3 / 加密 谁付钱、谁赚走、利润留在哪层 | 已入库 |
| `docs/profit-flow/16-electric-vehicles-profit-v1.0.md` | 主流叙事利润流动 16 电动车与新能源车（6 节：钱从哪来、利润沿链走向、高峰时利润是否出现、是否留在被定价公司、晚到多久、数字冲突与缺口） | 16 | 利润 | v1.0 | 现行 | 电动车与新能源车 谁付钱、谁赚走、利润留在哪层 | 已入库 |
| `docs/profit-flow/17-metaverse-profit-v1.0.md` | 主流叙事利润流动 17 元宇宙（6 节：钱从哪来、利润沿链走向、高峰时利润是否出现、是否留在被定价公司、晚到多久、数字冲突与缺口） | 17 | 利润 | v1.0 | 现行 | 元宇宙 谁付钱、谁赚走、利润留在哪层 | 已入库 |
| `docs/profit-flow/18-generative-ai-profit-v1.0.md` | 主流叙事利润流动 18 生成式 AI / 大模型（6 节：钱从哪来、利润沿链走向、高峰时利润是否出现、是否留在被定价公司、晚到多久、数字冲突与缺口） | 18 | 利润 | v1.0 | 现行 | 生成式 AI / 大模型 谁付钱、谁赚走、利润留在哪层 | 已入库 |
| `docs/profit-flow/19-semiconductors-profit-v1.0.md` | 主流叙事利润流动 19 半导体、芯片短缺与供应链主权（6 节：钱从哪来、利润沿链走向、高峰时利润是否出现、是否留在被定价公司、晚到多久、数字冲突与缺口） | 19 | 利润 | v1.0 | 现行 | 半导体、芯片短缺与供应链主权 谁付钱、谁赚走、利润留在哪层 | 已入库 |
| `docs/profit-flow/20-ai-compute-power-profit-v1.0.md` | 主流叙事利润流动 20 生成式 AI 的算力与电力基础设施（6 节：钱从哪来、利润沿链走向、高峰时利润是否出现、是否留在被定价公司、晚到多久、数字冲突与缺口） | 20 | 利润 | v1.0 | 现行 | 生成式 AI 的算力与电力基础设施 谁付钱、谁赚走、利润留在哪层 | 已入库 |
| `docs/profit-flow/21-humanoid-robots-profit-v1.0.md` | 主流叙事利润流动 21 人形机器人 / 具身智能（6 节：钱从哪来、利润沿链走向、高峰时利润是否出现、是否留在被定价公司、晚到多久、数字冲突与缺口） | 21 | 利润 | v1.0 | 现行 | 人形机器人 / 具身智能 谁付钱、谁赚走、利润留在哪层 | 已入库 |
| `docs/profit-flow/general-profit-flow-v1.0.md` | 21 条主流叙事利润流动的共同规律（通用结论） | 全局 | 利润 | v1.0 | 现行 | 跨叙事：利润通常留在哪一层；共同规律与例外 | 已入库 |
| `docs/profit-flow/mainstream-vs-sub-profit-flow-v1.0.md` | 主流叙事 vs 子叙事在利润流动上的对照 | 全局 | 利润 | v1.0 | 现行 | 主流与子叙事的利润结构差异 | 已入库 |
| `docs/profit-flow/sub/sub-01-3g-profit-v1.0.md` | 子叙事利润流动 S01 3G | S01 | 利润 | v1.0 | 现行 | 3G 的利润流动与留存 | 已入库 |
| `docs/profit-flow/sub/sub-02-4g-profit-v1.0.md` | 子叙事利润流动 S02 4G | S02 | 利润 | v1.0 | 现行 | 4G 的利润流动与留存 | 已入库 |
| `docs/profit-flow/sub/sub-03-5g-profit-v1.0.md` | 子叙事利润流动 S03 5G | S03 | 利润 | v1.0 | 现行 | 5G 的利润流动与留存 | 已入库 |
| `docs/profit-flow/sub/sub-04-3d-printing-profit-v1.0.md` | 子叙事利润流动 S04 3D 打印 | S04 | 利润 | v1.0 | 现行 | 3D 打印 的利润流动与留存 | 已入库 |
| `docs/profit-flow/sub/sub-05-iot-wearables-profit-v1.0.md` | 子叙事利润流动 S05 物联网与可穿戴 | S05 | 利润 | v1.0 | 现行 | 物联网与可穿戴 的利润流动与留存 | 已入库 |
| `docs/profit-flow/sub/sub-06-vr-ar-profit-v1.0.md` | 子叙事利润流动 S06 VR / AR | S06 | 利润 | v1.0 | 现行 | VR / AR 的利润流动与留存 | 已入库 |
| `docs/profit-flow/sub/sub-07-quantum-computing-profit-v1.0.md` | 子叙事利润流动 S07 量子计算 | S07 | 利润 | v1.0 | 现行 | 量子计算 的利润流动与留存 | 已入库 |
| `docs/profit-flow/sub/sub-08-cybersecurity-profit-v1.0.md` | 子叙事利润流动 S08 网络安全 | S08 | 利润 | v1.0 | 现行 | 网络安全 的利润流动与留存 | 已入库 |
| `docs/profit-flow/sub/sub-09-open-source-profit-v1.0.md` | 子叙事利润流动 S09 开源软件 | S09 | 利润 | v1.0 | 现行 | 开源软件 的利润流动与留存 | 已入库 |
| `docs/profit-flow/sub/sub-10-gaming-profit-v1.0.md` | 子叙事利润流动 S10 游戏与电竞 | S10 | 利润 | v1.0 | 现行 | 游戏与电竞 的利润流动与留存 | 已入库 |
| `docs/profit-flow/sub/sub-11-china-local-services-profit-v1.0.md` | 子叙事利润流动 S11 中国本地生活 | S11 | 利润 | v1.0 | 现行 | 中国本地生活 的利润流动与留存 | 已入库 |
| `docs/profit-flow/sub/sub-12-china-bike-sharing-profit-v1.0.md` | 子叙事利润流动 S12 中国共享单车 | S12 | 利润 | v1.0 | 现行 | 中国共享单车 的利润流动与留存 | 已入库 |
| `docs/profit-flow/sub/sub-13-china-platform-crackdown-profit-v1.0.md` | 子叙事利润流动 S13 中国平台监管整顿 | S13 | 利润 | v1.0 | 现行 | 中国平台监管整顿 的利润流动与留存 | 已入库 |
| `docs/profit-flow/sub/sub-14-clean-energy-power-profit-v1.0.md` | 子叙事利润流动 S14 光伏风电与储能 | S14 | 利润 | v1.0 | 现行 | 光伏风电与储能 的利润流动与留存 | 已入库 |
| `docs/profit-flow/sub/sub-15-nuclear-smr-profit-v1.0.md` | 子叙事利润流动 S15 核电与 SMR | S15 | 利润 | v1.0 | 现行 | 核电与 SMR 的利润流动与留存 | 已入库 |
| `docs/profit-flow/sub/sub-16-commercial-space-profit-v1.0.md` | 子叙事利润流动 S16 商业航天 | S16 | 利润 | v1.0 | 现行 | 商业航天 的利润流动与留存 | 已入库 |
| `docs/profit-flow/sub/sub-17-defense-tech-profit-v1.0.md` | 子叙事利润流动 S17 国防科技 | S17 | 利润 | v1.0 | 现行 | 国防科技 的利润流动与留存 | 已入库 |
| `docs/profit-flow/sub/sub-18-stay-at-home-stocks-profit-v1.0.md` | 子叙事利润流动 S18 疫情宅家股 | S18 | 利润 | v1.0 | 现行 | 疫情宅家股 的利润流动与留存 | 已入库 |
| `docs/profit-flow/sub/sub-19-reasoning-agents-profit-v1.0.md` | 子叙事利润流动 S19 推理模型与智能体 | S19 | 利润 | v1.0 | 现行 | 推理模型与智能体 的利润流动与留存 | 已入库 |
| `docs/profit-flow/sub/sub-general-profit-flow-v1.0.md` | 19 条子叙事利润流动的共同规律（通用结论） | 子叙事全局 | 利润 | v1.0 | 现行 | 跨子叙事：利润流动共同规律 | 已入库 |
| `reports/new-vs-old/seed-finance-vs-narrative-v1.0.md` | 种子公司（去重 113 家）财务留存 vs 是否踩中后来叙事：六条一般性结论与四桶分组 | 全局 | 利润 | v1.0 | 现行 | 旧明星会不会再成为新叙事种子；跨浪潮涨幅能否留住与财务留存的关系 | 已入库（原存储路径 `docs/seed-finance-vs-narrative-v1.0.md`） |
| `docs/sharadar-api-test-v1.0.md` | Sharadar 接口连通性测试结果（各表请求返回，不含密钥） | 全局 | 数据来源 | v1.0 | 仅背景 | 接口各表是否可用；不含任何密钥 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/store-vs-macmini-comparison-v1.0.csv` | 项目存储 vs Mac mini 整理目录逐文件比对明细（609 行：一致/仅一侧/近似，含 MD5） | 全局 | 整理 | v1.0 | 已被取代 | 某文件在两处是否一致（补同步前快照） | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/store-vs-macmini-comparison-v1.0.md` | 项目存储 vs Mac mini 比对 v1.0（补同步前）：存储 301 文件，209 一致，仅 Mac mini 280，近似 5 组 | 全局 | 整理 | v1.0 | 已被取代 | 补同步前两处差异；被 v1.1 复查取代 | 未入库（仅在项目存储/Mac mini，未入库） |
| `docs/store-vs-macmini-comparison-v1.1.md` | 补同步后复查：218 个人工产出已补进存储，仅 Mac mini 有的降到 62（均为不放存储的大数据/旧快照），近似文档 5 组未处理 | 全局 | 整理 | v1.1 | 仅背景 | 某类文件为何在/不在存储；5 组近似指标文档是什么 | 未入库（仅在项目存储/Mac mini，未入库） |

---

## 4 叙事 × 层 覆盖矩阵（d）

「✓」＝项目存储 `docs/` 内有成品（**仓库里只入库了叙事原文、利润流动，产品层、体验层、涨幅观察层均未入库，见 §7**）；「—」＝没有；「未完成」＝只有未成稿的内部工作材料，**不能当作已有报告**。核心四层（叙事 / 利润流动 / P1–P6 产品 / 用户体验）在前，其后是涨幅与观察类报告。

| 编号 | 叙事 | 叙事原文 | 利润流动 | P1–P6 产品 | 用户体验 | 观察 v1.2 | 全员涨跌退市表 | 利润留存表 | 涨幅王 | 种子窗内故事 | 指标核对 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 01 | PC / Wintel | ✓ | ✓ | ✓ | — | ✓ | ✓ | ✓ | ✓ | — | — |
| 02 | 互联网 / Dot-com | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓（已被取代） |
| 03 | 电信与光纤过剩（含3G牌照） | ✓ | ✓ | ✓ | 未完成 | ✓ | ✓ | ✓ | ✓ | — | — |
| 04 | 搜索与效果广告 | ✓ | ✓ | ✓ | — | ✓ | ✓ | ✓ | ✓ | — | — |
| 05 | Web 2.0 / 社交 | ✓ | ✓ | ✓ | — | ✓ | ✓ | ✓ | ✓ | — | — |
| 06 | 电子商务 | ✓ | ✓ | ✓ | — | ✓ | ✓ | ✓ | ✓ | — | — |
| 07 | 云计算 / SaaS | ✓ | ✓ | ✓ | — | ✓ | ✓ | ✓ | ✓ | — | — |
| 08 | 移动互联网 / 智能手机 | ✓ | ✓ | ✓ | — | ✓ | ✓ | ✓ | ✓ | — | — |
| 09 | 共享经济 / 平台中介 | ✓ | ✓ | ✓ | — | ✓ | ✓ | ✓ | ✓ | — | — |
| 10 | 金融科技与移动支付 | ✓ | ✓ | ✓ | — | ✓ | ✓ | ✓ | ✓ | — | — |
| 11 | 大数据 / 算法与移动广告 | ✓ | ✓ | ✓ | — | ✓ | ✓ | ✓ | ✓ | — | — |
| 12 | 数字媒体与流媒体 | ✓ | ✓ | ✓ | — | ✓ | ✓ | ✓ | ✓ | — | — |
| 13 | AI / 深度学习复兴 | ✓ | ✓ | ✓ | — | ✓ | ✓ | ✓ | ✓ | — | — |
| 14 | 自动驾驶 | ✓ | ✓ | ✓ | — | ✓ | ✓ | ✓ | ✓ | — | — |
| 15 | 区块链 / Web3 / 加密 | ✓ | ✓ | ✓ | — | ✓ | ✓ | ✓ | ✓ | — | — |
| 16 | 电动车与新能源车 | ✓ | ✓ | ✓ | — | ✓ | ✓ | ✓ | ✓ | — | — |
| 17 | 元宇宙 | ✓ | ✓ | ✓ | — | ✓ | ✓ | ✓ | ✓ | — | — |
| 18 | 生成式 AI / 大模型 | ✓ | ✓ | ✓ | — | ✓ | ✓ | ✓ | ✓ | — | — |
| 19 | 半导体、芯片短缺与供应链主权 | ✓ | ✓ | ✓ | — | ✓ | ✓ | ✓ | ✓ | — | — |
| 20 | 生成式 AI 的算力与电力基础设施 | ✓ | ✓ | ✓ | — | ✓ | ✓ | ✓ | ✓ | — | — |
| 21 | 人形机器人 / 具身智能 | ✓ | ✓ | ✓ | — | ✓ | ✓ | ✓ | ✓ | — | — |

覆盖数（主流 21 条）：叙事 21/21；利润流动 21/21；P1–P6 21/21；体验 1/21；观察v1.2 21/21；全员涨跌表 21/21；利润留存表 21/21；涨幅王 21/21；种子故事 1/21；指标核对 1/21（仅 02，且已被取代）。

说明：

- **用户体验层只有 02。** 01、03、04、05 的体验 worker 已被停止，没有成品；03 在内部有取数工作稿（`internal/03-ux-work/`，未成稿、不在知识库），矩阵标「未完成」；01/04/05 没有半成品。其余 06–21 没有启动。被问到这些叙事的「用户当时怎么评价」，应回答该层暂无报告，只能转引 P1–P6 里的 P5/P6 间接证据（离开成本、提价后留存），并说明那不是用户评价。
- **种子窗内故事只有 02**（7 家种子逐家 + Yahoo 加厚）。其他叙事的窗口内表现，读观察 v1.2 与涨跌/留存表。
- **子叙事（S01–S19）**：叙事原文 19/19、利润流动 19/19 + 1 份综合；产品、体验、观察均为「—」（未规划）。
- **指标核对** 的 02 试写稿已被 P1–P6 取代，不要引用。

---

## 5 已知不一致与限制清单（e）

### 5.1 已知不一致（数字或文件之间对不上；报告均未裁决，回答时并列说明）

1. **Pets.com 1999 年净销售**：`docs/layer-product/02-dotcom-product-competition-p1-p6-v1.0.md`〔未入库〕（M7 与对照总表，S49 即 424B4）及同名 csv 写 **579.9 万美元**（Q4 516.8 万）；`docs/financial-panel-v0.6.csv/.md`（第 4 列 5,787 千美元，2000-02-11 审计报表）与 `docs/profit-flow/02-dotcom-profit-v1.0.md` 写 **578.7 万美元**。差异来源未核；`docs/layer-ux/02-dotcom-ux-vs-financials-v1.0.md`〔未入库〕 §4 记录了这一冲突。
2. **Amazon 1999-12 独立访客**：P1–P6（02，M3 流量，Media Metrix，属性口径，S13）写 **16.6M**；用户体验报告（UX-S143，Amazon 新闻稿转述 Media Metrix）写 **1,590 万（15.9M）**。来源与口径不同，未调和；注意 UX 报告里另有 Excite 的 16.6M（1998-12），不是同一数字。
3. **PetSmart.com 线上销售**：P1–P6（02）写「未找到」；用户体验报告取得其 S-1（2000-02-04）披露：1999-06-29 至 2000-01-02 向超过 18 万客户售出商品，净收入 **1,040 万美元**（UX-S361）。**这一披露没有并入 P1–P6**（ux-vs-financials §6 建议由 P1–P6 维护者决定是否采纳）。
4. **Pets.com 客户数与退款率**：P1–P6 用 424B4 的约 **14.4 万**客户；UX 报告同时列 144,000（424B4）与 **114,000**（S-1/A）；退款率 S-1 初稿 <1%、424B4 <3%。两份公司文件之间不一致，并列。
5. **Priceline 成交率**：三个分母不可互比：P1–P6 保证出价约 15% 成交（至 1999-06-30）；UX 报告 1999 上半年 34.7%（「合理出价」口径）；Fortune 1998 年 7%。
6. **Klarna 2020 年总净营业收入**：`docs/layer-product/10-fintech-payments-…`〔未入库〕（§9 M1 缺口）：Q4 发布稿 10.87 亿美元 vs 年报 10.97 亿美元，两处不一致。
7. **微软市值峰值（01）**：`docs/layer-product/01-pc-wintel-…`〔未入库〕 §0.1：1999-12-27 市值各来源 6,133 亿（Forbes）/ 6,132.6 亿（Quartz）/ 6,208 亿（S&P）美元，冲突并列。
8. **电商份额三套口径（06）**：`docs/layer-product/06-ecommerce-…`〔未入库〕 §10：iResearch（B2C）、易观、SAMR（平台服务收入份额与境内网络零售 GMV 份额）三套口径**不可并列成一条曲线**；京东自引 iResearch 的分母逐次改变；美国电商占比有「首次公布 / 年度修订 / 当前序列」三个读数。
9. **人形机器人融资总额（21）**：`docs/narratives/21-humanoid-robots.md` 资料缺口：46 亿、48 亿、61 亿美元等多套 PitchBook 相关数字，范围与 vintage 不同，未收成单一总额；出货量也因 IFR/IDC/Omdia/SAG 定义不同无法对齐。
10. **Dot-com 的若干总量口径（02）**：`docs/narratives/02-dotcom.md` 资料缺口：2000 年风险资本总额只有冲突来源；2000 年底全球用户数三套估计未收敛；Nasdaq 跌幅按 2002-10-09 的 FRED 收盘低点算 −77.93%，改用 2002-10-04 结果不同；Hale and Dorr 289 家与 Loughran-Ritter 分类不能相加。
11. **02 涨幅王特征有两份**：`docs/mac-mini-organized/40-seed-stories/2026-12-15-v1.0/02-full-top-gainers-traits-v1.0.*`〔未入库〕（detail 模板版）与 `…/30-return-drawdown/2026-12-15-v1.0/toprise/02-dotcom-top-gainers-traits-v1.0.*`：Top10 排名与 rise 一致，但少数公司高峰月 PS/市值取值日不同（索引记 ps_high 7、mcap_high 9、ps_start 2、mcap_start 3 处），导致上四分位与全样本的高峰月 PS/市值中位数不同（如 PS 3.25 vs 4.10；市值 442 vs 543 百万美元）。toprise 版统一用月内最早交易日，作 21 条统一口径；引用 02 时注明用哪一版。
12. **indicator-check 试写稿已被 P1–P6 取代**：`docs/indicator-check/02-dotcom-indicator-check-v1.0.md`〔未入库〕（T/P/S/D 24 指标试点）已被 `docs/layer-product/02-…`〔未入库〕 取代，只作格式对照；其中公司层结论不要作为现行依据。
13. **5 组近似指标文档只差版本行**：Mac mini 带版本号的 `investment-indicators-v0.5`、`indicator-backtest-v0.5`、`financial-panel-v0.6`、`judgment-model-v0.7`、`model-iteration-v0.8` 与存储 `docs/` 同文档只差第 2 行「版本 vX.Y」，其余相同；存储里 `docs/investment-indicators.md`、`docs/indicator-backtest.md` 无版本号（对应 v0.5）。是否统一命名未定（见 `docs/store-vs-macmini-comparison-v1.1.md`〔未入库〕）。
14. **观察报告标题与文件版本不符**：`10-narrative-observation` 的 v1.1、v1.2 文件正文标题仍写「利润与股价观察 v1.0」；以文件名/目录版本为准，只用 `2026-12-15-v1.2-current`。

（已知不一致共 14 条。）

### 5.2 共性缺口与使用限制

1. **切换与流失的直接数据几乎全缺（P5、P6）**：月度流失率、卖家/广告主多平台比例、提价后的留存多数叙事「未找到」，P5/P6 多靠合同条款、重复购买率等间接证据，方向常为「无法分开」；「当时没有发生提价或停补」不能写成定价权。
2. **对手信息不均**：私营、非美国上市或已消失的竞争对手只有二手来源（媒体转述、竞品文件对别人的描述）；找不到写「未找到」，没有用印象补。非美国叙事（中国平台、宇树等）证据偏二手。
3. **产品级收入与毛利多数不披露**：只有分部或合并口径（如 Cruise/Argo/Waymo、NVIDIA 机器人、元宇宙相关产品线），报告标明口径与用途，不能当产品毛利。
4. **份额口径不同不可拼接**：同一机构同口径才可比；多数份额数字来自 Gartner/IDC/Synergy/StatCounter 等经新闻稿或聚合站转引，未回查原表，按二手使用。
5. **披露日保守标注**：多份报告把 10-K 递交日晚于 B 的 1999/某年度数字标 `[B后披露]`，因为 B 当天可见的业绩新闻稿没有取到；所以「当时可见」栏可能比真实可见信息少。
6. **覆盖范围**：产品与体验层只写 seed 公司及其竞争对手；「范围外」主体（Stripe、Klarna、ByteDance、BYD、Figure 等）只作竞品。seed 很少的叙事（05 仅 3 家美股 seed、21 仅 2 家）对阵少，结论覆盖面窄。
7. **时间起点限制**：Sharadar 价格自 1997-12、财务自 1998-01 起；更早的价格与财务标「未核」（01 PC/Wintel 窗口始于 1989、02 Netscape 的 1994–1997 无价）。观察报告里 Netscape 高峰后回撤缺失。
8. **生存者偏差**：回测与判断模型的 60 家样本是曾经足够大、留下文件的公司；大量未上市或亏损后关闭的公司不在样本里。判断模型只做「分阶段排除」，不给概率，样本内一致不等于可预测。
9. **事后观察 ≠ 交易规则**：涨幅、回撤、「留存成功」「踩中叙事」等分类用了后来才知道的信息；涨幅不能当利润留存的滤网（BFLY1、FAOOQ 一直亏损仍进 Top10）。
10. **用户体验层只有 02**，且证据偏技术人群与有表达意愿的用户，窗口只覆盖一个假日季，独立满意度原件（Gomez、Jupiter、Forrester、J.D. Power、BizRate）几乎没取到；体验好不等于利润好（Amazon、Webvan）。
11. **知识库外引用**：P1–P6 与体验报告引用 `internal/` 取数笔记、成员表 `by-narrative-v1.0.csv`；Mac mini 副本与脚本引用 本机用户目录与容器工作目录下的路径。这些不在知识库内，不要编造其内容；`docs/mac-mini-organized`〔部分入库〕 里的脚本路径写死，只可看口径。
12. **各报告自己的缺口清单**：叙事原文末「资料缺口」、利润报告「主要缺口」、P1–P6 §9「资料缺口」、体验报告 §6「主要缺口」是各层缺口的权威清单，回答具体问题前先看对应文件的该节。
13. **截止日**：叙事原文与利润报告写于 2026-12-14，P1–P6 与体验报告 2026-12-16；观察报告「提取日 2026-12-14」；Q4 热度监测截至 2026-12-14（Q4 未结束）。更晚的事件不在知识库内。

（共性缺口与限制共 13 条。）

---

## 6 问题路由表（f）

表中 NN 为叙事编号对应的文件（见 §1.4 文件名前缀）。先读「先读」，需要细节再读「再读」；章节号指文件内 `## n` 标题。

| 问题类型 | 先读 | 再读 | 注意 |
|---|---|---|---|
| 某叙事为什么成 / 为什么败 | `docs/narratives/NN-*.md` §10「成败原因分析」（§9 结果与遗产、§7 资本周期）；子叙事读 §10「为什么没有成为主流」 | `docs/profit-flow/NN-*-profit-v1.0.md` §4–§5（利润是否留在被定价的公司）；`docs/loss-to-profit-analysis.md`；`docs/narrative-chain.md` §3（成败共同特征）；`docs/layer-product/NN-*.md`〔未入库〕 §1 | 区分产业成败与投资成败；成败原因是事后归纳，当时可见证据另看 P1–P6 |
| 某公司当时的产品竞争格局 / 谁在追谁 | `docs/layer-product/NN-*.md`〔未入库〕 §1 一页结论 + 该公司对阵小节（P1–P6）+ §8 对照总表 | 同名 csv（逐产品名称、定价、上线日、份额、证据等级）；`docs/narratives/NN-*.md` §6；`docs/layer-ux/`〔未入库〕（仅 02） | 只用「当时可见」栏下方向；事后栏仅核对；对手找不到＝「未找到」；A/B 因叙事而异 |
| 用户当时怎么评价某产品 | `docs/layer-ux/02-dotcom-user-experience-v1.0.md`〔未入库〕（仅 02） | `docs/layer-ux/02-dotcom-user-experience-v1.0.csv`〔未入库〕（原话与来源）；`docs/layer-ux/02-dotcom-ux-vs-financials-v1.0.md`〔未入库〕（体验能否支持财务） | 除 02 外**没有**用户体验报告，直接说明；窗口前背景与事后参考不进结论 |
| 利润怎么流动、留在哪一层 | `docs/profit-flow/NN-*-profit-v1.0.md` §1–§4 | `docs/profit-flow/general-profit-flow-v1.0.md`；`docs/profit-flow/mainstream-vs-sub-profit-flow-v1.0.md`；逐家留存 `docs/mac-mini-organized/20-profit/2026-12-15-v1.0/full-csv/NN-*-profit-retention-v1.0.csv`〔未入库〕；`reports/new-vs-old/seed-finance-vs-narrative-v1.0.md` | 利润报告 §6「数字出处与冲突」并列的数字照原样引用 |
| 长期亏损后谁能盈利 / 谁消亡 | `docs/loss-to-profit-analysis.md`（A/B/C 三类结局） | `docs/indicator-backtest.md`；`docs/financial-panel-v0.6.md`；`docs/layer-product/NN-*.md`〔未入库〕 P4 | 结局截至 2026-12-14；B 类部分未结算（Snowflake、Rivian、Lucid） |
| 股价涨幅与回撤特征 / 涨得最多的公司有什么共同点 | `docs/mac-mini-organized/10-narrative-observation/2026-12-15-v1.2-current/NN-*-observe-v1.2.md`〔未入库〕；`docs/mac-mini-organized/30-return-drawdown/2026-12-15-v1.0/toprise/NN-*-top-gainers-traits-v1.0.md`〔未入库〕 | `…/toprise/00-toprise-general-patterns-v1.0.md`；`…/return-margin-delist/NN-*-return-margin-delist-v1.0.csv`；`methods/general-lessons-full-v1.0.md` | **事后观察，不是交易规则**；只用 v1.2-current；窗口与 full 口径见 `…-full-rules/`；02 涨幅王有两版见 §5.1 |
| 当时能否用指标预判成败 / 指标有多可靠 | `docs/investment-indicators.md` §3（事先指标）与 §4（事后 O1–O7） | `docs/indicator-backtest.md`；`docs/financial-panel-v0.6.md`；`docs/judgment-model-v0.7.md`；`docs/model-iteration-v0.8.md` | 事后指标不能用于当时判断；模型只做排除；样本有生存者偏差 |
| P1–P6 各指标的定义与读法 | `docs/investment-indicators.md` §3.5 | `docs/layer-product/02-dotcom-product-competition-p1-p6-v1.0.md`〔未入库〕 §0（时点、标签、方向读法） | 方向为「偏逆转 / 没逆转 / 无法分开」，不评分 |
| 叙事清单、时间线、通用叙事链 | `docs/narrative-inventory.md`；`docs/narrative-chain.md` | `docs/narratives/NN-*.md` §5 时间线；§12 在通用叙事链中的位置 | 区分「主流」与「子叙事」的判定标准见清单开头 |
| 子叙事为什么没成为主流 | `docs/narratives/sub/<slug>.md` §10 | `docs/profit-flow/sub/sub-NN-*-profit-v1.0.md`；`docs/profit-flow/mainstream-vs-sub-profit-flow-v1.0.md`；`docs/profit-flow/sub/sub-general-profit-flow-v1.0.md` | 子叙事只有叙事与利润两层 |
| 某叙事的 seed 公司 / 旧明星会不会再踩中新叙事 | `reports/new-vs-old/seed-finance-vs-narrative-v1.0.md`；`docs/layer-product/NN-*.md`〔未入库〕 §0.4 seed 清单 | `docs/mac-mini-organized/02-seed-members/2026-12-14-v1.0/`〔未入库〕；`docs/mac-mini-organized/40-seed-stories/2026-12-15-v1.0/02-seed-window-stories-index-v1.0.md`〔未入库〕（仅 02） | 「踩中」只按种子名单，不含 full 扩展；事后分类 |
| 某个数字对不上 / 来源冲突 | 本索引 §5.1 | 对应报告的「资料缺口」「数字出处与冲突」；`docs/layer-ux/02-dotcom-ux-vs-financials-v1.0.md`〔未入库〕 §4 | 并列说明两个数字与各自来源，不自行裁决 |
| 数据从哪来、覆盖到哪年 | `docs/data-sources.md` | `tools/sharadar/02-yahoo-yhoo-table-coverage-v1.0.md`；`docs/mac-mini-organized/40-seed-stories/2026-12-15-v1.0/02-yahoo-window-sharadar-reconstruct-v1.0.md`〔未入库〕；`docs/sharadar-api-test-v1.0.md`〔未入库〕（不含密钥） | 不输出任何密钥或 Sharadar 接口细节 |
| Yahoo / 02 种子公司的逐年故事 | `docs/mac-mini-organized/40-seed-stories/2026-12-15-v1.0/02-seed-window-stories-index-v1.0.md`〔未入库〕 | `…/02-yahoo-yhoo-annual-chronicle-v1.0.md`；`…/02-yahoo-yhoo-lifecycle-v1.0.md`；`…/02-yahoo-yhoo-return-vs-fundamentals-v1.0.md`；`…/02-seed-<公司>-window-story-v1.0.md` | 价格自 1997-12、财务自 1998-01；Netscape 回撤缺失 |
| 体验好是不是等于份额大 / 利润好 | `docs/layer-ux/02-dotcom-ux-vs-financials-v1.0.md`〔未入库〕 §5 总判断 | `docs/layer-ux/02-dotcom-user-experience-v1.0.md`〔未入库〕；`docs/layer-product/02-…`〔未入库〕 P4 | 只有 02；结论是体验证据不能支持毛利、不能核验金额 |
| 全员（扩展名单）层面的规律与方法 | `methods/general-lessons-full-v1.0.md`；`methods/investment-methods-from-full-members-v1.0.md` | `methods/cross-narrative-full-v1.0.csv`；`docs/mac-mini-organized/10-narrative-observation/2026-12-15-v1.0-full-rules/00-full-members-index-v1.0.md`〔未入库〕 | 方法主要是排除与降级，不是挑赢家 |
| 当前（2026 Q4）哪些叙事热度高 | `reports/candidates-q4.md` | `docs/narratives/18-…`、`20-…`、`21-…` | 仅背景快照，Q4 未结束，不是研究结论 |
| 哪些文件是旧版 / 能不能引用 | 本索引 §3「状态」列 | `docs/store-vs-macmini-comparison-v1.1.md`〔未入库〕 | 已被取代与仅背景的文件不作结论依据 |

---

## 7 仓库入库说明（仓库版追加，原 v1.0 索引没有这一节）

本节只描述本仓库与项目存储之间的差异，不改变上面 §1–§6 对研究内容的说明。

### 7.1 入库情况（按「层」统计 §3 的 360 行）

| 层 | 已入库 | 未入库 | 说明 |
|---|---:|---:|---|
| 叙事 | 44 | 0 | `docs/narratives/`（21 主流 + 19 子叙事）、`docs/narrative-inventory.md`、`docs/narrative-chain.md`，以及 `frame/` 下内容相同的副本 |
| 利润 | 46 | 27 | 利润流动 `docs/profit-flow/` 全部入库（`profit/20261214/` 为内容相同的副本）；`docs/loss-to-profit-analysis.md`、种子财务留存对照（`reports/new-vs-old/seed-finance-vs-narrative-v1.0.md`）已入库；未入库的是逐家利润留存 csv 等（原在 Mac mini 整理目录 `20-profit/`） |
| 涨幅 | 0 | 171 | 观察 v1.2、全员涨跌退市表、涨幅王特征、种子窗内故事均未入库（见 7.3 仓库另有的相关文件） |
| 指标 | 7 | 1 | `docs/investment-indicators.md`、`docs/indicator-backtest.md`、`docs/financial-panel-v0.6.*` 已入库；未入库的是 `docs/indicator-check/`（已被取代的试点） |
| 模型 | 2 | 0 | `docs/judgment-model-v0.7.md`、`docs/model-iteration-v0.8.md` |
| 产品 | 0 | 42 | `docs/layer-product/`（P1–P6，21 条叙事的 md 与 csv）**尚未入库**；P1–P6 的**定义**在已入库的 `docs/investment-indicators.md` §3.5 |
| 体验 | 0 | 3 | `docs/layer-ux/`（仅 02）**尚未入库** |
| 数据来源 | 2 | 1 | `docs/data-sources.md`、`tools/sharadar/02-yahoo-yhoo-table-coverage-v1.0.md` 已入库；接口连通性测试未入库 |
| 整理 | 6 | 8 | 已入库：本索引、csv、bot prompt，及 `history/`、`indicators/`、`profit/20261214/`、`reports/` 下的说明或快照；未入库：比对报告、早期结论汇总、Mac mini 目录说明等 |

因此：被问到产品层（P1–P6 具体对阵）、用户体验层、涨幅与利润留存的逐家数据时，**本仓库里没有这些文件**；回答应说明「该文件在项目存储中，未入库」，不要用已入库的其他层推测代替。

### 7.2 与原索引路径不同的已入库文件

| 原存储路径 | 仓库路径 |
|---|---|
| `docs/knowledge-base-index-v1.0.md` | `KNOWLEDGE_BASE_INDEX.md` |
| `docs/knowledge-base-index-v1.0.csv` | `index/knowledge-base-index-v1.0.csv` |
| `docs/grok-bot-prompt-v1.0.md` | `KNOWLEDGE_BASE_PROMPT.md`（系统 prompt 原文；上传说明已去掉与密钥目录相关的条目并按仓库现状改写） |
| `docs/02-yahoo-yhoo-table-coverage-v1.0.md` | `tools/sharadar/02-yahoo-yhoo-table-coverage-v1.0.md` |
| `docs/seed-finance-vs-narrative-v1.0.md` | `reports/new-vs-old/seed-finance-vs-narrative-v1.0.md` |
| `docs/mac-mini-organized/10-narrative-observation/2026-12-14-v1.0-candidates-q4/candidates-q4.{md,csv}` | `reports/candidates-q4.{md,csv}` |
| `docs/mac-mini-organized/20-profit/2026-12-14-v1.0-profit-flow-reports/README.md` | `profit/20261214/README.md` |
| `docs/mac-mini-organized/80-indicators-and-methods/2026-12-14-v0.5-v0.8-indicators/README.md` | `indicators/README.md` |
| `docs/mac-mini-organized/80-indicators-and-methods/2026-12-14-v1.0-history/{README.md,profit-price-plan-v1.0.md}` | `history/{README.md,profit-price-plan-v1.0.md}` |
| `docs/mac-mini-organized/80-indicators-and-methods/2026-12-15-v1.0-methods/{general-lessons-full-v1.0.md,investment-methods-from-full-members-v1.0.md,cross-narrative-full-v1.0.csv}` | `methods/` 同名文件 |

其余已入库文件路径与原索引相同（`docs/…`）。

### 7.3 仓库里有、但原 v1.0 索引没有逐条登记的文件

这些文件在入库时就已存在于仓库，**本次未改动**；它们不是原索引逐文件表的一部分，使用时按下表理解：

| 路径 | 是什么 |
|---|---|
| `frame/`（narrative-chain、narrative-inventory、`narratives/`、`narratives/sub/`） | 与 `docs/` 下同名叙事文件内容相同的副本；引用时优先用 `docs/` 路径 |
| `profit/20261214/`（含 `sub/`） | 与 `docs/profit-flow/`、`docs/loss-to-profit-analysis.md` 内容相同的副本（2026-12-14 版）；优先用 `docs/` 路径 |
| `indicators/`（`investment-indicators-v0.5.md`、`indicator-backtest-v0.5.md`、`financial-panel-v0.6.{md,csv}`、`judgment-model-v0.7.md`、`model-iteration-v0.8.md`） | 带版本号的指标与模型文档；与 `docs/` 下同名无版本号或同版本文档只差版本行，见 §5.1 第 13 条 |
| `reports/general-patterns-v1.0.md` | 全员成员层面的利润与股价一般规律（事后观察） |
| `reports/new-vs-old/`（含 `MANIFEST.md`） | 种子公司新旧明星跨浪潮对照的报告与依据 csv；`MANIFEST.md` 是交接清单（含本机来源路径，仅作记录） |
| `reports/toprise-features/00-toprise-csv-only-patterns-zh-v1.0.md` | 涨幅王 csv 的跨叙事规律中文摘要（事后观察） |

---

索引结束。新增文件时另存新版本（`knowledge-base-index-v1.1.md`），不覆盖本版。
