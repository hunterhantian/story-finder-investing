# 07 云计算 / SaaS

## 1. 基本信息

- **名称：** 云计算 / SaaS（Software as a Service）
- **起止时间：** 用户原文写约 2006 年至今。公开节点里，Salesforce 已在 2004 年把按需订阅软件推上纽交所；AWS 对外服务通常标在 2006 年 3 月的 S3 和 2006 年 8 月的 EC2。作为主流资本叙事，持续贯穿 2010 年代，估值高点大约在 2020–2021 年，2022 年利率上升后被重新定价。叙事没有在 2022 年结束，只是从「增长优先」转入「增长加利润」。2023 年以后，云基础设施又被生成式 AI 的算力需求重新拉高，这一点与第 18、20 条重叠。
- **所属类别：** 主流叙事。清单原有条目。

## 2. 背景与触发点

1990 年代企业软件的默认形态是买断许可、装进本机或自建机房，实施周期长、前期费用高。互联网把带宽和服务器价格压下来之后，软件可以改成浏览器访问、按订阅收费。Salesforce 2004 年招股书把这种形态写成 on-demand application services，并称订阅和支持收入在 2002、2003 财年占总收入 90% 以上，2004 财年占 89%。

另一条触发来自基础设施。Amazon 自己的回顾写到，公司在经营电商时发现配置和管理 IT 基础设施又贵又慢，于是在 2006 年春天推出 AWS。S3 解决按需、可计量的存储，几个月后 EC2 提供按用量租用的计算。Amazon 2021 年股东信回顾，EC2 上市时只有一种实例规格、一个区域、仅 Linux，没有监控、负载均衡、自动扩缩和持久块存储。早期形态很薄，但把「买服务器」改成了「按小时租计算」。

思想背景更早。Oracle 的 Larry Ellison 在 1999 年接受《财富》采访时说，互联网会让计算和网络服务开始像电力、电话、供水一样运转，规模会成为优势。Nicholas Carr 2003 年在《哈佛商业评论》发表 “IT Doesn’t Matter”，认为基础设施层面的 IT 会商品化，对战略的差异化下降。这些是观点和预期，不是当时已经发生的产业结果。

## 3. 核心故事：当时人们相信什么、为什么相信

核心故事可以收成一句：软件从买断变成订阅，计算和存储按需使用，企业把机房和自建系统迁到云上是必然的；订阅收入可预测，迁移一旦开始就不会回头，所以云和 SaaS 公司值得用更高的收入倍数定价。

人们相信它，有几条当时看得见的理由。第一，SaaS 把实施风险和前期资本开支从客户挪到供应商，中小企业也能用上过去只有大公司买得起的系统。Salesforce 招股书用的就是这套说法：低成本、浏览器交付、很少实施服务。第二，初创公司不必先买服务器。2016 年《西雅图时报》回顾 AWS 十年时，把 Airbnb、Pinterest 写成可以先做产品、不必先建基础设施的例子。第三，订阅收入按月确认、合同多为 12 到 24 个月，续约和递延收入让增长看起来比一次性许可更可预测。Salesforce 招股书写明，订阅和支持合同通常不可任意取消。第四，2015 年以后数字开始说话：Amazon 首次把 AWS 作为独立分部披露，收入和利润都大到足以改写对 Amazon 本身的定价。

叙述随时间变过几次。2004–2008 年，故事主要是「按需软件」和「云计算是不是炒作」。Carr 在 2008 年对《福布斯》说，当时云的炒作快过技术本身，大企业采用可能要 15 到 20 年。2010 年前后，故事变成「公有云会取代自建机房」。2015 年 AWS 财务公开后，故事变成「云是科技股里利润最高的生意之一」。2016–2021 年，SaaS 被说成可以长期高增长、先规模后利润，估值倍数随之抬高。2022 年，利率上升后，市场把同一批公司重新按增长和资本效率一起定价。2023 年以后，云的故事又叠上「AI 训练和推理需要云厂商的 GPU 和数据中心」。这两层故事共用同一批公司，但定价逻辑已经分开。

## 4. 推动者

**公司：** Salesforce（Marc Benioff，1999 年创立，「No Software」是其早期传播口号，招股书本身使用 on-demand 表述）。基础设施侧是 Amazon AWS；跟进者包括 Google（2008 年宣布 App Engine，2011 年 11 月普遍可用）和 Microsoft（2008 年公布代号 Project Red Dog，2010 年 2 月以 Windows Azure 推出，2014 年改名 Microsoft Azure）。后来的 SaaS 载体包括 Workday、ServiceNow、Snowflake 等。

**投资人与分析师：** 硅谷风险资本把 SaaS 的递延收入、净留存和单位经济写进投资框架。Bessemer Venture Partners 的 Cloud Index 和年度 State of the Cloud，是 2020–2022 年公开市场倍数和市值变化的常用参照，属于投资机构口径，不是监管统计。

**媒体：** 《连线》2012 年文章和《财富》关于 AWS 起源的长文，把「从内部工具变成对外生意」写成产业故事。2008 年前后的争论同时出现在《福布斯》《网络世界》对 Carr 的访谈里。

**政策：** 政府采购和政府云区是早期信任节点。《西雅图时报》2016 年回顾写到，AWS 在 2011 年 8 月为美国政府机构开设专用区域。更晚的数据本地化、金融和政务上云要求，属于采用约束，不是这条叙事的起点。中国市场长期由阿里云等本土厂商主导，Synergy Research 2024 年 8 月的材料写到，除中国以外，AWS、Microsoft、Google 在主要区域都排在前三。

**传播渠道：** 招股书和年报、开发者社区、云厂商的降价和区域扩张、企业 CIO 的采购决策、以及 2020–2021 年的软件 IPO。订阅模式本身也是渠道：按席位、按用量计费，让「上云」成为可重复的销售动作。

## 5. 时间线

- **1999 年：** Ellison 公开把互联网计算比作公用事业。观点，不是产品发布。
- **2000 年 2 月：** Salesforce 开始提供按需 CRM。
- **2003 年 5 月：** Carr 发表 “IT Doesn’t Matter”。
- **2004 年 6 月 23 日：** Salesforce 在纽交所上市。发行价 11 美元，首日收于 17.20 美元，涨 56%。《环球邮报》和 Network World 当天报道，筹资 1.1 亿美元，发行区间曾从 7.50–8.50 美元上调。
- **2006 年 3 月 / 8 月：** AWS 推出 S3、EC2。Amazon 官方起源页和《西雅图时报》2016 年 3 月 14 日回顾的日期一致。
- **2008 年：** Google 宣布 App Engine；Microsoft 公布云平台计划。Carr 承认炒作超前，但认为长期趋势成立。
- **2010 年 2 月：** Windows Azure 正式提供服务。
- **2015 年第一季度起：** Amazon 把 AWS 列为独立报告分部。当年 AWS 净销售额 78.80 亿美元，经营利润 18.63 亿美元。这是资本重新认识 Amazon 的节点。
- **2016–2019 年：** 企业迁移加速，SaaS 成为软件的默认形态。具体全球采用率本条未找到一套可直接引用的官方普查，标为未找到。
- **2020 年：** 疫情把远程协作和上云提前。Snowflake 于 9 月 16 日上市，CNBC 报道发行价 120 美元、首日收 253.93 美元、市值约 704 亿美元，并称这是当时规模最大的软件 IPO。
- **2021 年 11 月前后：** 公共云市值见高。Bessemer 2022 年 5 月 10 日的 State of the Cloud 写到，2021 年公共云总市值在 11 月达到 2.7 万亿美元峰值。
- **2022 年：** 利率上升后估值重置。同一份 Bessemer 材料写，截至 2022 年 5 月，公共云累计市值约 1.4 万亿美元，其新兴云指数从高点回落超过 40%。
- **2023–2024 年：** 云基础设施重新加速，生成式 AI 被写成因素之一。Synergy 2024 年 8 月 1 日估计，2024 年第二季度全球云基础设施支出 791 亿美元，同比增长 22%。

## 6. 代表公司与市场数据

**Salesforce（招股书与上市报道，2004 年）**

- 截至 2004 年 1 月 31 日的 2004 财年：收入 9602.3 万美元，同比增长 88%；净利润 351.4 万美元。订阅和支持收入 8579.6 万美元。来源：Salesforce 424B1 招股书，2004 年 6 月 22 日。
- 截至 2004 年 4 月 30 日，客户约 9800 家，付费订阅超过 14.7 万。来源：同一招股书。
- 发行价 11 美元，筹资 1.1 亿美元；首日收盘 17.20 美元。来源：《环球邮报》、Network World，2004 年 6 月 23 日。首日市值本条未在一手文件中找到单独数字。

**AWS（Amazon 10-K）**

| 年份 | AWS 净销售额 | AWS 经营利润 | 来源与日期 |
| --- | --- | --- | --- |
| 2013 | 31.08 亿美元 | 6.73 亿美元 | Amazon 2015 年 10-K，2016 年 1 月 29 日提交 |
| 2014 | 46.44 亿美元 | 6.60 亿美元 | 同上 |
| 2015 | 78.80 亿美元 | 18.63 亿美元 | 同上 |
| 2020 | 453.70 亿美元 | 135.31 亿美元 | Amazon 2022 年 10-K 分部表 |
| 2021 | 622.02 亿美元 | 185.32 亿美元 | Amazon 2022 年 10-K，2023 年 2 月 3 日提交 |
| 2022 | 800.96 亿美元 | 228.41 亿美元 | 同上 |
| 2023 | 907.57 亿美元 | 246.31 亿美元 | Amazon 2023 年 10-K，2024 年 2 月 2 日提交 |
| 2024 | 1075.56 亿美元 | 398.34 亿美元 | Amazon 2024 年 10-K，2025 年 2 月 7 日提交 |

2015 年 AWS 约占 Amazon 合并净销售额的 7%。来源：2015 年 10-K。2024 年 AWS 净销售额占合并净销售额 17%。来源：2024 年 10-K。

**Microsoft 与 Google（近年财报，用于说明叙事沉淀后的规模，不是 2006 年当时的数字）**

- Microsoft 截至 2024 年 6 月 30 日的财年：Intelligent Cloud 收入 1053.62 亿美元，同比增长 20%；该分部经营利润 495.84 亿美元。Azure 及其他云服务收入增长 30%。来源：Microsoft 2024 年 10-K，2024 年 7 月 30 日提交。Microsoft 不单独披露 Azure 的绝对收入，本条未找到。
- Alphabet 2024 年：Google Cloud 收入 432.29 亿美元，2023 年为 330.88 亿美元；经营利润从 17.16 亿美元升至 61.12 亿美元。2022 年 Google Cloud 经营亏损 19.22 亿美元。来源：Alphabet 2024 年 10-K，2025 年 2 月提交。

**市场份额（研究机构估计，不是公司财报）**

- Synergy Research Group，2024 年 8 月 1 日：2024 年第二季度 AWS、Microsoft、Google 在云基础设施服务的全球份额分别为 32%、23%、12%。第四季度或全年份额本条未另核。
- 同一机构 2024 年 8 月 21 日写到，除中国以外，三家在美国、亚太其他地区、欧洲的排名相同，没有其他公司份额超过 4%。

**估值与指数（投资机构口径，不同时点不可互换）**

- Bessemer，2021 年 3 月 10 日：BVP Nasdaq Emerging Cloud Index 的平均远期收入倍数从 2010 年约 5 倍升到 2020 年超过 20 倍；2020 年最高四分位的云公司交易在约 30 倍。同文写公共云市值在 2021 年 2 月 5 日约 2.2 万亿美元。
- TechCrunch 转述，2022 年 1 月 25 日：该指数 2021 年 11 月的 NTM 企业价值/收入倍数峰值约 17.5 倍。
- Janelle Teng Wade 转述 Bessemer 口径，2022 年 4 月 11 日：平均远期收入倍数约 10.5 倍，相对 2021 年初超过 27.5 倍的纪录高点下降 62%。
- 同一作者经 WisdomTree 转载，2022 年 11 月：平均倍数约 4.8 倍。

17.5 倍、27.5 倍和「超过 20 倍」对应不同文章、不同窗口和不同是否取峰值的口径，本条并列，不收成一个数。

**Salesforce 近年收入：** 本轮深挖未从最新 10-K 重新摘录，标为未找到，避免用二手站点的未核对数字。

## 7. 资本周期

这条叙事的资本周期有两层，不宜混成一次泡沫。

第一层是基础设施。AWS 在 2006 年之后多年没有同等规模的对手。竞争真正变成寡头，是 Microsoft 和 Google 在 2010 年代后持续投入的结果。资本开支集中在少数能建全球区域的公司，后来的利润也集中在这几家。2015 年 AWS 利润公开，是市场确认「云可以是高利润生意」的时点，不是融资狂热的起点。

第二层是应用层 SaaS。订阅模式带来高毛利和可预测收入，资本市场在 2010 年代逐步给更高倍数。2020–2021 年低利率和疫情需求把倍数推到峰值。Bessemer 写 2021 年公共云总市值在 11 月达到 2.7 万亿美元，2022 年 5 月回落到约 1.4 万亿美元。这是估值周期，不是需求消失：同一份材料仍给出云公司平均约 41% 的增长和约 71% 的毛利率。倍数压缩最重的是增长较慢的公司。

泡沫特征主要在应用层和二级市场：按收入而不是利润定价、首日大涨的软件 IPO、把「必然迁移」外推成近乎无限的远期增长。基础设施层的开支很大，但 AWS、Azure 后来交出了可核对的利润，更像资本密集型的产业建设，而不是没有收入的概念股。2022 年之后，市场重新要求效率；2023 年后 AI 需求又让云厂商的资本开支回到中心。后一段的定价主体已经部分转到算力叙事。

## 8. 反方观点与转折信号

**当时的质疑**

- Carr 2008 年明确说云被过度炒作，大企业迁移会很慢。
- 安全和合规担忧贯穿始终：把数据和核心系统放到别人的机房，金融、政府和大型企业不会立刻接受。这一点是持续约束，早期报道和厂商自己的政府云布局都把它当作采用障碍。
- 锁定与议价：迁移成本高，价格战可以先于利润到来。Amazon 2015 年 10-K 写，AWS 销售增长部分被降价抵消，降价来自公司持续降低客户价格。
- 混合云会长期存在。Carr 2008 年对《网络世界》说，大公司会长期同时运行自有系统和外部云。后来的企业架构基本按这个方向走。这一条是当时的判断，事后看与产业路径大体相符，但仍是观点。

**被忽视或事后才被充分定价的信号**

- 2011 年 Netflix 等大客户的云故障，说明集中化会把单点故障放大。具体停机时长和损失本条未从官方事故报告核对，标为未找到，不补数字。
- 2021 年倍数已经远离 2010 年代的常态。利率一旦上升，远期现金流折现对高增长、低利润的 SaaS 打击更大。TechCrunch 2022 年 1 月的报道已经把「盈利重新压过增长」写成当年的变化。
- 云厂商自己的资本开支在 2023 年后因 AI 再次上升。收入增长和自由现金流的关系，要等后续财报，不能用 2021 年的 SaaS 倍数逻辑直接外推。

## 9. 结果与遗产

**赢家：** AWS 先发，并在多年后仍是收入和利润最大的公有云之一。Microsoft 借企业客户和混合部署追上，Intelligent Cloud 在 2024 财年成为其最大分部。Google Cloud 起步晚、份额低于前两家，但 2023–2024 年经营利润转正并扩大。Salesforce 把订阅 CRM 做成可持续的上市公司模式。SaaS 后来覆盖几乎所有企业软件品类。

**输家或被改写的一方：** 以一次性许可和实施服务为主的传统软件销售方式被订阅替代，但 IBM、Oracle、SAP 并没有消失，而是转向云和订阅。自建机房没有被全部关掉，混合部署成为大企业的常态。OpenStack 等开源云曾被期待成为替代，本条未找到其份额超过三大云厂商的证据。

**留下的东西：** 按用量计费的计算和存储、订阅制企业软件、开发者不必先买服务器、以及少数全球云厂商。2024 年 Synergy 估计三大云厂商合计约占云基础设施市场的三分之二。

**消失或退潮的东西：** 「企业必须自建全部基础设施才算拥有 IT」的默认假设；2021 年那种只看增长、不看效率的 SaaS 定价。

**为什么是这个结果：** 规模、区域覆盖和资本开支构成进入门槛；订阅和用量计费把需求变成持续收入；2022 年的调整打掉的是倍数，没有打掉已经发生的迁移。

## 10. 成败原因分析

**产业视角：这条叙事基本成功。** 企业 IT 的默认采购方式确实从买断和自建，转向订阅软件和按量云服务。AWS 的收入从 2015 年的 78.80 亿美元增至 2024 年的 1075.56 亿美元，经营利润同步扩大，这是财报事实。成功的条件是：互联网带宽和服务器成本下降；先有电商和互联网公司作为早期客户；云厂商持续降价并增加服务；订阅模式降低了中小企业的采用门槛。失败或未兑现的部分是：大企业并没有在 15 年内全部关掉自建系统；数据主权和锁定成为新的约束；云并没有停留在「低价公用事业」，三大厂商的集中度反而上升。

**投资视角：叙事成立，但经历过一次估值周期。** 2004 年 Salesforce 上市，说明按需软件可以成为公开市场的故事。2015 年 AWS 分部披露，把利润故事坐实。2020–2021 年，低利率把 SaaS 倍数推高，Snowflake 上市是这一段的标志性交易。2022 年利率上升后，倍数回到或低于此前数年的平均水平，Bessemer 2023 年报告的判断是倍数重置到长期平均以下。投资上的教训是：产业迁移可以是真的，同时 2021 年的定价可以是错的。两者同时成立。

## 11. 与前后叙事的关系

**从哪条长出：** 从互联网 / Dot-com 和泡沫后的企业软件市场长出。Dot-com 留下宽带、数据中心需求和一批后来的云客户。PC / Wintel 时代的企业软件买断模式，是 SaaS 要替代的对象。Salesforce 的上市早于 AWS 对外服务，所以应用层叙事的公开确认，略早于基础设施叙事。

**催生了哪条：** 云成为移动互联网应用、共享经济平台和后来大数据处理的默认基础设施。Airbnb 等公司被当时报道写成可以不自建机房就扩张的例子。大数据 / 算法叙事依赖可扩展的计算。生成式 AI 和算力基础设施叙事，部分建立在已经形成的超大规模云资本开支之上，但那是后一条故事，不并入本条的主周期。

## 12. 在通用叙事链中的位置

初步判断：这是互联网基础设施从「网站和带宽」转向「按需计算和订阅软件」的一段。它接在 Dot-com 之后、与移动互联网并行，为平台、广告和 AI 提供可租用的算力。它的资本高点晚于移动互联网的出货高峰，又早于生成式 AI。最终叙事链尚未拟合，这里只作位置标记。

## 13. 来源列表

1. Amazon Web Services, “Our Origins.” https://aws.amazon.com/about-aws/our-origins/ 。页面未单列发布日；检索于 2026 年 12 月。
2. The Seattle Times, “Amazon’s cloud-computing business turns 10,” 2016-03-14/15. https://www.seattletimes.com/business/amazon/amazons-cloud-computing-business-turns-10/
3. Amazon 2006 annual report / shareholder letter, AWS 与开发者表述. https://s2.q4cdn.com/299287126/files/doc_financials/annual/2006.PDF
4. Amazon Form 10-K for year ended 2015-12-31, filed 2016-01-29. https://www.sec.gov/Archives/edgar/data/1018724/000101872416000172/amzn-20151231x10k.htm
5. Amazon 2021 annual report / 10-K, EC2 回顾及 AWS 2020–2021 销售额. https://s2.q4cdn.com/299287126/files/doc_financials/2022/ar/Amazon-2021-Annual-Report.pdf
6. Amazon Form 10-K segment tables, 2022 / 2023 / 2024. https://www.sec.gov/Archives/edgar/data/1018724/000101872423000004/R83.htm ；https://www.sec.gov/Archives/edgar/data/1018724/000101872424000008/R84.htm ；https://www.sec.gov/Archives/edgar/data/1018724/000101872425000004/R85.htm ；https://www.sec.gov/Archives/edgar/data/1018724/000101872425000004/amzn-20241231.htm
7. Salesforce.com 424B1 prospectus, 2004-06-22. https://www.sec.gov/Archives/edgar/data/1108524/000119312504107098/d424b1.htm
8. Salesforce S-1/A, 2004-06-04, 财务摘要. https://www.sec.gov/Archives/edgar/data/1108524/000119312504098494/ds1a.htm
9. The Globe and Mail, “Salesforce.com shines in debut,” 2004-06-23. https://www.theglobeandmail.com/report-on-business/salesforcecom-shines-in-debut/article1134400/
10. Network World, “Salesforce.com raises $110 million in IPO,” 2004-06-23. https://www.networkworld.com/article/867907/wireless-salesforce-com-raises-110-million-in-ipo.html
11. Nicholas Carr, “IT Doesn’t Matter,” Harvard Business Review, 2003-05. https://hbr.org/2003/05/it-doesnt-matter
12. Forbes, “A Cloud-Filled Debate,” 2008-09-11. https://www.forbes.com/2008/09/11/cloud-computing-debate-techsolutions08-tech-cx_ag_0911saylorcarr.html
13. Fortune / CNN Money archive, Larry Ellison interview, 1999-05-24. https://money.cnn.com/magazines/fortune/fortune_archive/1999/05/24/260276/index.htm
14. Biglaiser, Crémer, Mantovani, “The Economics of the Cloud,” Toulouse School of Economics working paper, 2024-03. 该报告注明获 Microsoft 资助，市场份额转述 Synergy。https://www.tse-fr.eu/sites/default/files/TSE/documents/doc/wp/2024/wp_tse_1520.pdf
15. Synergy Research Group, 2024-08-01 and 2024-08-21. https://www.srgresearch.com/articles/cloud-market-growth-stays-strong-in-q2-while-amazon-google-and-oracle-nudge-higher ；https://www.srgresearch.com/articles/cloud-is-a-global-market-apart-from-china
16. Microsoft Form 10-K for fiscal year ended 2024-06-30. https://www.sec.gov/Archives/edgar/data/789019/000095017024087843/msft-20240630.htm
17. Alphabet Form 10-K for year ended 2024-12-31. https://www.sec.gov/Archives/edgar/data/1652044/000165204425000014/goog-20241231.htm
18. Bessemer Venture Partners, State of the Cloud 2021, 2021-03-10. https://www.bvp.com/atlas/state-of-the-cloud-2021
19. Bessemer Venture Partners, State of the Cloud 2022, 2022-05-10. https://www.bvp.com/atlas/state-of-the-cloud-2022
20. Bessemer Venture Partners, State of the Cloud 2023, 2023-04-11. https://www.bvp.com/atlas/state-of-the-cloud-2023
21. Janelle Teng Wade, “The SaaSacre of 2022,” 2022-04-11. https://nextbigteng.substack.com/p/the-saasacre-of-2022
22. WisdomTree 转载 SaaS 倍数评论, 2022-11-23. https://www.wisdomtree.com/us/insights/blog/saasacre-second-wave-macro-double-squeeze/pdf
23. TechCrunch, 2022-01-24/25. https://techcrunch.com/2022/01/24/for-the-first-time-in-4-years-profitability-beats-growth/
24. CNBC, Snowflake IPO debut, 2020-09-16. https://www.cnbc.com/2020/09/16/snowflake-snow-opening-trading-on-the-nyse.html
25. WIRED, Amazon / AWS 相关长文, 2012. https://www.wired.com/2012/11/amazon-3/
26. Fortune, AWS 起源长文. https://fortune.com/longform/amazon-web-services-ceo-adam-selipsky-cloud-computing/
27. 用户提纲与清单：`/cursor/stores/bc-20f2a4b8-c5c3-491d-988f-58c7146919c1/uploads/story.rtf`；`/cursor/stores/bc-20f2a4b8-c5c3-491d-988f-58c7146919c1/docs/narrative-inventory.md`

**资料缺口：** Salesforce 近年收入与市值本轮未从最新年报重核；Microsoft 不披露 Azure 绝对收入；全球企业上云比例没有找到一套本轮核对过的官方统计；云厂商早期区域扩张的完整日期以 Amazon 回顾为主，其他厂商未逐一核对；2025–2026 年云资本开支与 AI 的最新决算留给算力叙事，本条不外推。
