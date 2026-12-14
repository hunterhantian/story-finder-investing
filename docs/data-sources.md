# 投资判断模型可用的数据来源

写作日期：2026-12-14（上海）。用途是配合已经计划购买的 Sharadar 美国股票价格和财务数据，找出招股书、10-K、公司事件、行业序列里已经整理好的来源。Sharadar 覆盖含退市公司的价格和标准化财务，本文件不重复把价格库再列一遍，只写能和它对上的补充来源。

指标对照见 `docs/investment-indicators.md`。事先指标需要的，是当时已经公开的财务、合同期限、客户集中、稀释、事件和行业序列。事后结果指标不进入训练标签的事先特征；如果训练样本要用退市和破产结局，事件来源仍要保留退市公司。

核对方法：2026-12-14 打开各来源的公开页面、官方说明或可下载文件。没有打开、两处说明互相冲突、或公开页没有写出的字段，标成「未核」。公司层面的数据能否和 Sharadar 对上，按能否接到 CIK、CUSIP 或股票代码判断。行业序列对不上单只股票，只能按日期接到全市场或行业面板。

## 1. 先和 Sharadar 对表

Sharadar 文档写明：

- 价格表 `stocks`（原 SEP）覆盖活跃和已退市的美国上市股票，历史从 1997-12 起。退市后代码被新公司占用时，当前公司保留原代码，已退市公司的代码后面加数字。历史代码变更在 `actions` 表。
- 财务表 `fundamentals`（原 SF1）覆盖活跃和已退市的主类普通股，历史从 1998-01 起。已有收入、毛利、毛利率、资本开支、自由现金流、基本和稀释加权股数、市值。这些字段来自申报，并分成首次申报和后来重述两套。
- `tickers` 表覆盖活跃和已退市证券，有 `cusips`、SIC、`isdelisted`，以及 SEC 申报页链接 `secfilings`。文档写这条链接含 CIK。公开页没有把 CIK 单列成一列，单独的 CIK 字段是否存在，未核。
- `actions` 从 1998-01 起，含上市日、退市日、退市、监管退市、自愿退市、破产和/或清算、并购现金对价、并购换股、代码变更。并购对价文档写目前约覆盖 99% 的并购事件。
- `events` 从 1998-01 起，把 8-K 事项编成两位数代码，覆盖 `fundamentals` 表里的活跃和已退市证券，前提是发行人向 SEC 申报了 8-K。

价格和标准化财务从 1997 年末、1998 年起。EDGAR 电子申报更早。1990 年到 1997 年的价格和财务，这次没有在 Sharadar 公开文档里看到覆盖。这一段若要进样本，价格来源未核。

Sharadar 直销页在本次核对日的标价：5 年历史的 Fundamentals 为每月 19 美元，Bundle 为每月 29 美元；完整历史的 Fundamentals 为每月 39 美元，Bundle 为每月 69 美元。免费样本只含道琼斯 30 家公司和最近 5 年，`tickers` 与字段说明对所有代码开放。商业用途需另询。来源：[订阅页](https://sharadar.com/subscribe)、[样本说明](https://sharadar.com/sample)、[tickers](https://sharadar.com/docs/tickers)、[actions](https://sharadar.com/docs/actions)、[events](https://sharadar.com/docs/events)、[fundamentals](https://sharadar.com/docs/fundamentals)。

SEC 当前代码对照文件 `https://www.sec.gov/files/company_tickers.json` 本次下载后有 10,338 条。Apple 和 Meta Platforms 在表内。Yahoo（YHOO）、WorldCom（WCOM）、Lehman（LEH）、Enron（ENRNQ）、Bed Bath & Beyond（BBBY）、Silicon Valley Bank（SIVB）、Twitter（TWTR）、Facebook 旧代码 FB 都不在表内。这个文件只适合给仍在申报、且当前代码未变的公司对 CIK。退市公司和改过代码的公司，要用 Sharadar `tickers` 的申报链接，或 EDGAR 索引里的 CIK，不能用这份当前对照表。

## 2. 招股书和 10-K 原文

### 2.1 SEC EDGAR 原文

- **名称：** SEC EDGAR 申报档案和索引。
- **覆盖：** 注册声明、定期报告和其他表格的电子申报原文，包括 S-1、424B、10-K、10-Q、8-K、20-F、40-F。索引字段是公司名、表格类型、CIK、申报日、文件路径。
- **形态：** 原始文件。索引是结构化目录，不是报表字段。
- **时间：** SEC「Accessing EDGAR Data」页写 EDGAR 从 1994/1995 年开始，公开申报索引从 1994 年第三季度到现在。同页 2026-11-20 的更新记录仍在。本次打开的完整索引目录里有 1993 年到 2026 年的年份文件夹，1993 年下有四个季度。1993 年索引是否等于后来意义上的完整电子申报总体，未核。1994 年以前的纸质文件，SEC 写可以通过信息公开申请索取。
- **退市：** 索引按申报保存，不按公司是否仍在交易。CIK 不回收。后来退市的公司，只要当年交过电子申报，原文仍在。
- **费用：** 免费。自动下载要声明 User-Agent，当前上限是每秒 10 次请求。
- **对上 Sharadar：** 用 CIK。从 Sharadar `tickers.secfilings` 取出 CIK，再按 CIK 和申报日取文件。股票代码不能直接当历史键，因为代码会重用。
- **链接：** [Accessing EDGAR Data](https://www.sec.gov/search-filings/edgar-search-assistance/accessing-edgar-data)，[完整索引](https://www.sec.gov/Archives/edgar/full-index/)，[申报 API 说明](https://www.sec.gov/search-filings/edgar-application-programming-interfaces)。按 CIK 取申报历史：`https://data.sec.gov/submissions/CIK##########.json`。该接口返回现名、曾用名、交易所和股票代码，以及至少一年或 1,000 条最近申报。更早的申报在同一记录指向的附加文件里。

全文检索另算。SEC 全文检索 FAQ 写：可检索 2001 年以来电子申报的全文，含附件，可按关键词、代码、公司名、CIK 和日期。2001 年以前的文件要按公司和表格浏览，不能靠全文检索。旧版 FAQ 曾写只覆盖最近四年，那是 2006 年前后的系统，不能拿来判断现在的检索窗口。链接：[全文检索 FAQ](https://www.sec.gov/edgar/search/efts-faq.html)，[检索入口](https://www.sec.gov/edgar/search/)。

### 2.2 已清洗的 10-K / 10-Q 文本

- **名称：** Notre Dame 会计与金融软件库，Loughran–McDonald 的 10-X 文件。
- **覆盖：** 10-K 及其变体，页面定义包括 10-Q、10-K/A、10-K405 等。清洗后去掉 HTML、XBRL、表格和编码图形，保留文本。另有每份文件的词数和情绪计数摘要。
- **形态：** 已整理的文本。摘要文件是结构化计数，不是财务科目。
- **时间：** 清洗文件和原始 10-X 页面写 1993–2024。摘要 CSV 写 1993–2025。2025 年和 2026 年的清洗文本是否已经补上，未核。
- **退市：** 按 EDGAR 主索引下载当年的 10-X，后来退市的公司只要交过这类申报，文件仍在该年压缩包里。页面没有另给一张退市名单。
- **费用：** 页面直接列出下载文件。是否需要登录、是否限制再分发，本次打开的页面没有写，未核。
- **对上 Sharadar：** 文件记录含 CIK。先把 CIK 接到 Sharadar 申报链接，再按申报日对齐。
- **链接：** [清洗和原始 10-X](https://sraf.nd.edu/sec-edgar-data/cleaned-10x-files/)，[第一阶段解析说明](https://sraf.nd.edu/sec-edgar-data/cleaned-10x-files/10x-stage-one-parsing-documentation/)，[10-X 摘要](https://sraf.nd.edu/sec-edgar-data/lm_10x_summaries/)。

这套文件针对 10-X，不覆盖 S-1 招股书正文。

### 2.3 WRDS SEC Analytics Suite

- **名称：** WRDS SEC Analytics Suite。
- **覆盖：** 1994 年以来 EDGAR 电子申报的记录和文本，MIT 图书馆说明写到 10-K、10-Q、8-K、委托书、13D/G、13F。WRDS 2020 年材料写检索范围包括 IPO 招股书，并有清洗文本、8-K 事项、可读性和情绪。
- **形态：** 已整理文本，外加申报元数据和部分派生表。
- **时间：** 1994 年到现在，每日更新。这一条来自 WRDS 说明和图书馆页面，本次没有登录核对当前库内最晚日期。
- **退市：** 按向 EDGAR 申报的主体收录。后来停止交易的申报人是否全部仍可检索，未逐户核。
- **费用：** 付费。通过机构订阅 WRDS。具体报价未核。
- **对上 Sharadar：** 说明写有 CIK–CUSIP、CIK–GVKEY 链接表。Sharadar 有 CUSIP。用 CIK 或 CUSIP 对，不单靠当前股票代码。
- **链接：** [SEC Analytics Suite](https://wrds-www.wharton.upenn.edu/pages/analytics-old/sec-analytics-suite-wrds/)，[2020 年说明](https://wrds-www.wharton.upenn.edu/documents/1439/WRDS_SEC_Suite_PowerPoint_for_Video_Learning.pdf)，[MIT 图书馆说明](https://libguides.mit.edu/business/wrds)。

### 2.4 招股书里已经结构化的字段

- **名称：** Jay Ritter 的 IPO 数据，佛罗里达大学。
- **覆盖：** 美国 IPO 的成立年、发行日、CRSP 永久编号、公司名，以及风投、双重股权、互联网业务、分拆上市等标记。另有按年的 IPO 数量、首日回报、科技股 IPO、双重股权 IPO、SPAC IPO、直接上市，以及 1990–2026 年互联网 IPO 名单、1980–2025 年美国上市公司数量。页面还写明排除与 SPAC 合并上市的公司，但收录 SPAC 自己的 IPO。
- **形态：** 已结构化字段。成立年说明写明部分分拆和 1900 年以前的公司有主观判断。
- **时间：** 成立年文件写 1975 年到现在，2026-12-09 更新。分年统计页写到 2025 或 2026，各文件终点不完全相同。
- **退市：** 说明写大多数后来进入 CRSP。这不是退市研究库。退市后的价格路径要回到 Sharadar 或 CRSP。
- **费用：** 页面上的这些文件可直接打开，本次按免费研究数据记录。再分发条款未核。
- **对上 Sharadar：** 成立年说明给出的键是公司名、发行日和 CRSP 永久编号。页面没有写 CIK。和 Sharadar 对，要靠名称加发行日，或先经过 CRSP。直接按股票代码对齐，未核。
- **链接：** [IPO Data](https://site.warrington.ufl.edu/ritter/ipo-data/)，[成立年说明](https://site.warrington.ufl.edu/ritter/files/founding-dates.pdf)。

招股书财务报表默认没有 XBRL。2009 年规则和 2018 年 Inline XBRL 规则都写：含财务报表的 S-1 需要 XBRL，但首次公开发行的注册声明除外。SEC 公司财务部解释允许 IPO 自愿提交 XBRL；若提交，要在出现价格或价格区间时一并提交。2024 年 12 月 SEC 给国会的报告仍写：IPO 注册声明里的财务报表不强制标记。SPAC 首次公开发行和并购相关披露，同一报告写要 Inline XBRL。因此，普通 IPO 招股书的利润、毛利、现金、客户和风险段落，不能指望进 SEC 的 XBRL 批量库。上市后的第一份 10-K 或 10-Q 才进入 XBRL 库，而且只覆盖 2009 年以后开始做 XBRL 的公司。

## 3. 10-K 的结构化数字

Sharadar `fundamentals` 已经覆盖 1998 年以来、含退市公司的主表科目。下面这些来源用来核对原始申报，或补 Sharadar 没有的附注。

### 3.1 SEC 财务报表数据集和 companyfacts

- **名称：** SEC Financial Statement Data Sets，以及 `data.sec.gov` 的 XBRL 接口。
- **覆盖：** 申报中 XBRL 主表的数字，表格包括 10-K、10-Q、20-F、40-F。字段按申报原样，并带 SIC。公司事实接口按 CIK 返回该公司的标准分类科目。
- **形态：** 已结构化字段，但是「申报当时」的标签，不是供应商标准化后的统一科目。同一经济含义可能落在不同标签上。
- **时间：** 数据集页面写 2009 年 1 月到 2026 年 9 月，按季更新。说明文件写实际数字从 2009-04-15 起；2009 年第一季度文件只有表头。XBRL 从 2009 年起强制。分阶段实施的精确截止日，本次没有逐类打开，未核。
- **退市：** 按申报收录。本次请求已退市的 Yahoo，CIK 1011006，`companyfacts` 返回实体名 YAHOO INC，us-gaap 科目 542 个，最早申报日 2009-08-07。这只证明至少这一家退市公司还在。2009 年以前已经停止申报的公司没有 XBRL。
- **费用：** 免费，不需要密钥。批量包：`https://www.sec.gov/Archives/edgar/daily-index/xbrl/companyfacts.zip`。
- **对上 Sharadar：** 直接用 CIK。
- **链接：** [财务报表数据集](https://www.sec.gov/dera/data/financial-statement-data-sets.html)，[说明 PDF](https://www.sec.gov/files/financial-statement-data-sets.pdf)，[API 说明](https://www.sec.gov/search-filings/edgar-application-programming-interfaces)。

### 3.2 SEC 财务报表及附注数据集

- **名称：** Financial Statement and Notes Data Sets。
- **覆盖：** XBRL 财务报表和附注里的数字与纯文本。比主表数据集多出附注明细。
- **形态：** 已结构化的申报事实和附注文本块。客户集中、合同期限、分部，是否作为可直接加总的字段，取决于公司有没有按标准标签披露。页面没有承诺这些指标已经整理成统一列。
- **时间：** 页面写 2009 年 1 月到 2026 年 11 月。2025 年第四季度起改为按月文件，更早按季。
- **退市：** 与主表数据集相同，按申报保留。
- **费用：** 免费。
- **对上 Sharadar：** CIK。
- **链接：** [附注数据集](https://www.sec.gov/data-research/sec-markets-data/financial-statement-notes-data-sets)，[说明 PDF](https://www.sec.gov/dera/data/fsnds.pdf)。

### 3.3 Compustat

- **名称：** S&P Compustat Financials，北美基本面。
- **覆盖：** 标准化年报、季报、部分分部和行业科目，以及公司和证券状态。北美年度从 1950 年起，季度从 1962 年起。点时快照从 1987 年起。
- **形态：** 已结构化字段。北美年度 STD 取原始年报及同年修订。季报利润表若后来重述，当前 STD 会被重述值覆盖，原始值在 Snapshot。
- **时间：** 年度 1950 年到现在。点时 1987 年到现在。
- **退市：** S&P 页面写超过 8 万家活跃和已停止的公司。WRDS 2026 年 2 月材料写北美超过 32,780 家活跃和停业公司；公司因破产、并购、分拆或退市变为停业后，数据留在原 GVKEY 上。
- **费用：** 付费。
- **对上 Sharadar：** Compustat 有 CIK、股票代码和 CUSIP。先 CIK，再 CUSIP。只按当前代码会对上错误的公司。
- **链接：** [Compustat 产品页](https://www.marketplace.spglobal.com/en/datasets/compustat-financials-(8))，[WRDS Compustat 说明](https://wrds-www.wharton.upenn.edu/documents/2180/WRDS_SP_Webinar_Feb_002.pdf)。

Sharadar 已经提供同类标准化财务，并且和自己的价格、退市键在同一套代码里。Compustat 的用处是更长的年度历史、点时快照，以及和 CRSP 的既有链接。1998 年以后的主表，不必为了训练再买一套，除非要核对 Sharadar 的科目定义。

## 4. 公司事件

### 4.1 上市和退市

最直接能用的是 Sharadar `actions`。它已经含上市、退市、监管退市、自愿退市，以及退市日和退市时市值，并且用同一套代码连接价格。历史从 1998-01 起，含已退市证券。付费，规则见第 1 节。

SEC 的 Form 25 是退市通知原文。发行人自愿退市用表格类型 25；交易所启动的退市用 25-NSE。SEC 写明：自 2006-04-24 起，交易所退市通过 EDGAR 提交 25-NSE。退市在提交后 10 日生效，第 12(b) 条注册的撤销通常在 90 日后生效。这是原始表格，不是已经整理的退市原因表。2006 年以前的退市通知是否完整留在 EDGAR，未核。免费，用 CIK 对上。链接：[Exchange Delistings](https://www.sec.gov/rules-regulations/exchange-delistings)，[Form 25](https://www.sec.gov/files/form25.pdf)。

8-K 第 3.01 项是收到退市通知、不满足持续上市标准或转移上市。Sharadar 事件代码 31 对应该项。它记录的是通知，不是最终退市日。

CRSP 退市文件含退市日、退市收益、退市原因。月度数据对纽交所从 1925 年起，纳斯达克从 1972 年起。含退市证券。付费。CRSP/Compustat 合并库的公司描述里有 CIK。和 Sharadar 对，可用 CIK 或历史 CUSIP；PERMNO 不能直接等于 Sharadar 代码。链接：[CRSP 平面文件指南](https://assets.contentstack.io/v3/assets/bltabf2a7413d5a8f05/bltb7f7b7bd614e55a3/6a71c517e35d02a71403136d/CRSP_US_Stock_Databases_Guide_for_Flat_File_Format_2_0.pdf)。Sharadar 价格已从 1997 年末开始并含退市，CRSP 主要补 1997 年以前的退市和退市收益。

### 4.2 并购

Sharadar `actions` 已有并购现金对价和换股比例，交易对手在 `contraticker`。日期是被收购公司最后交易日。这能标出「因并购退市」，对价单位是每股，不是交易总额。

更完整的交易库是 LSEG 的 SDC Platinum 并购库，原 Thomson / Refinitiv。多所大学图书馆说明写：美国标的从 1979 年起，非美国标的从 1985 年起；含已完成和未完成的宣布交易。普林斯顿说明还写：1992 年以后不设最低交易额，并包括破产清算出售和资产出售。形态是已结构化交易字段。公开的大学说明没有给出 CIK。INSEAD 的标识对照写 SDC 并购库有股票代码和 CUSIP。WRDS 讨论里的常用接法是：用 SDC 的 6 位历史 CUSIP 对 CRSP 的历史 CUSIP，对不上再用代码。这一接法来自使用说明和讨论，不是本次打开的官方字段手册，接表细节未核。付费，现经 LSEG Workspace 或 WRDS。和 Sharadar 对：CUSIP 对 `tickers.cusips`，再加宣布日或完成日。链接：[芝加哥大学并购资料说明](https://guides.lib.uchicago.edu/mergers)，[普林斯顿说明](https://libguides.princeton.edu/econ-finance/corporatechange)，[INSEAD 标识对照](https://www.insead.edu/library/company-identifiers)。

8-K 第 2.01 项是完成资产收购或处置，Sharadar 代码 21。它不等于全部并购，也不给出完整对价。

### 4.3 破产

Sharadar `actions` 有破产和/或清算，日期是最后交易日，数值是当时市值。8-K 第 1.03 项是破产或接管，Sharadar 代码 13。这两项能标出事件，不含清偿率和股东剩余索取权。

- **名称：** Florida-UCLA-LoPucki Bankruptcy Research Database。
- **覆盖：** 1979-10-01 以来，在美国破产法院立案的大型上市公司破产。大型指破产前最近一份 10-K 资产不低于 1980 年美元的 1 亿美元；上市指破产前三年内交过 10-K 或 Form 10。含第 7 章和第 11 章。案件表约 200 个字段，公开电子表格可见立案日、处置、是否 363 出售、存续、资产、销售等。
- **形态：** 已结构化案件表。案卷和卷宗不是每个早期案件都齐。
- **时间：** 1979-10-01 到 2022-12。项目主页写明 2022 年 12 月更新之后不再更新。案件表现在可免费下载，链接将一直有效。
- **退市：** 样本本身是后来进入破产的上市公司，多数会离开交易所。
- **费用：** 案件表免费。
- **对上 Sharadar：** 用户手册写有若干标准公司标识和破产案号。公开电子表格本次看到的列名里没有股票代码和 CIK。用哪些标识字段能稳定对上，未核。稳妥做法是公司名加立案日，再人工核对 CIK。
- **链接：** [项目主页](https://lopucki.law.ufl.edu/index.php)，[案件内容说明](https://www.lopucki.law.ufl.edu/contents_of_the_webbrd.php)，[电子表格](https://lopucki.law.ufl.edu/spreadsheet.php)。

2023 年以后的破产，这次没有找到同等字段、且仍在更新的免费案件表。PACER 是联邦法院电子案卷，含破产法院卷宗，按页收费：每页 0.10 美元，单份文件通常不超过 3 美元；每季度累计不超过 30 美元的部分不收费。收费表 2026-12-04 生效。这是原始卷宗，不是事件表。对上 Sharadar 要先知道案号或债务人名称，不能按股票代码检索。链接：[PACER 收费说明](https://www.pacer.uscourts.gov/pacer-pricing-how-fees-work)，[电子查阅收费表](https://www.uscourts.gov/court-programs/fees/electronic-public-access-fee-schedule)。

BankruptcyData（New Generation Research）提供美国破产的结构化记录和数据授权。其覆盖页写有 45 年以上的美国企业破产申请。2017 年新闻稿写上市公司破产库从 1980 年起，上市公司定义为股票或债券在美国市场交易的公司。当前产品页没有给出 CIK 字段和退市连接方式，未核。付费。链接：[覆盖说明](https://www.bankruptcydata.com/coverage)，[数据授权](https://www.bankruptcydata.com/feeds/service/data-feed-solutions)。

### 4.4 重述

- **名称：** Ideagen Audit Analytics 财务重述库。
- **覆盖：** 电子申报中披露的财务报表重述。厂商页写 2000 年起的重述，2004 年起的「不再依赖」重述。来源表格包括 8-K、10-K、10-Q、20-F、40-F 及其修订。区分重新发布和修订，并记录对利润和留存收益的影响、是否涉及监管。
- **形态：** 已结构化事件。
- **时间：** 2000 年或 2004 年起，视重述类型。每日更新。
- **退市：** 范围是全部 1933 年法和 1934 年法申报人，不以现在是否上市为限。后来退市的申报人仍在范围内。
- **费用：** 付费。也可经 WRDS。WRDS 页面在 2026-09-29 仍列出 Audit Analytics 的 Audit and Compliance，数据按季更新。
- **对上 Sharadar：** WRDS 的说明写 Audit Analytics 用 CIK，字段名 `company_fkey`。厂商产品页本次没有打开字段字典，厂商侧字段名未核。用 CIK 对 Sharadar 申报链接。
- **链接：** [重述库说明](https://www.ideagen.com/solutions/compliance/audit-intelligence/database-modules/financial-restatements)，[WRDS 上的 Audit Analytics](https://wrds-www.wharton.upenn.edu/pages/about/data-vendors/audit-analytics-and-oia-other-independent-audits/)。

免费替代是 8-K 第 4.02 项：管理层或审计师认定此前报表不可依赖。Sharadar 事件代码 42 对应该项。它覆盖发出这项 8-K 的公司，不覆盖所有后来在年报里更正、但没有发第 4.02 项的重述。Audit Analytics 的范围写的是申报中披露的重述，宽于第 4.02 项。两者不能当成同一张表。

### 4.5 监管处罚

SEC 的会计与审计执法公告（AAER）和诉讼公告是原文。AAER 列表页本次仍在更新，列表上最新一条是 2026-12-08。页面写明这是财务报告相关执法的部分清单，不是全部执法。免费。原文用公司名和日期，页面本身不是按 CIK 排好的事件表。用公司名对 CIK 再对 Sharadar，重名和曾用名要人工核。链接：[AAER 列表](https://www.sec.gov/enforcement-litigation/accounting-auditing-enforcement-releases)，[诉讼公告](https://www.sec.gov/enforcement-litigation/litigation-releases)。旧年度归档仍在，例如 [2008 年归档](https://www.sec.gov/divisions/enforce/friactions2008.shtml)。全部历史年份是否都有同样的归档页，未核。

已整理的 AAER 数据集来自加州大学伯克利分校 Dechow、Ge、Larson、Sloan。哈佛商学院页面写：3,813 份公告，发布日 1982-05-17 到 2016-09-30，对应错报事件的财务报表期间最晚到 2014 年。斯坦福图书馆 2025-06-24 的说明写可购买 1982–2018 年的整理数据。两个截止日期不一致，当前可买版本的截止年未核。形态是结构化的错报事件。学术购买，不是免费下载。标识字段是否含 CIK，本次打开的页面没有写，未核。链接：[哈佛商学院说明](https://www.library.hbs.edu/databases-cases-and-more/datasets/accounting-and-auditing-enforcement-releases)，[斯坦福说明](https://gsb-research-help.stanford.edu/library/faq/359006)。

非美国市场的处罚，例如中国平台罚款，不在这些美国来源里。那些事件若要进样本，仍是监管文书原文，本次没有核到按美国股票代码整理的序列。

### 4.6 8-K 事项代码表

Sharadar 公开测试密钥可以读到事件代码表。和本任务直接相关的代码：

| 代码 | 事项 |
| --- | --- |
| 13 | 破产或接管 |
| 21 | 完成资产收购或处置 |
| 31 | 退市通知、不满足持续上市标准，或转移上市 |
| 36 | 无法按时提交 10-K 或 10-Q |
| 40、41 | 更换审计机构 |
| 42 | 此前报表或审计报告不可再依赖 |
| 51 | 控制权变更 |

代码表来源：`https://api.sharadar.com/v1.0/data/descriptions?api_key=test-api-key&format=csv&tablename=eventcodes`。SEC 写明 2004-08-23 以前的 8-K 事项编号不同。Sharadar 历史从 1998 年起，早期 8-K 是否已改写成现在的两位数代码，未核。

## 5. 行业序列

行业序列不按股票代码或 CIK 连接 Sharadar。用法是按日期接到全市场或对应行业。下面只列指标文件里真正用到的序列。咨询机构的付费出货库，只在没有免费官方序列、而指标又依赖它时写出。

### 5.1 渗透率和使用条件

| 指标用途 | 来源 | 形态 | 时间 | 费用 | 和 Sharadar |
| --- | --- | --- | --- | --- | --- |
| 电商占零售，P3 | 人口普查局季度零售电商 | 已结构化金额和占比。当前发布页提供调整和未调整时间序列 | 官方第一份估计是 1999 年第四季度。FRED 上占比序列 `ECOMPCTSA` 从 1999-10 到 2026-07 | 免费 | 按季度日期连接，不按公司 |
| 电脑和家庭上网，T3、T7 | 人口普查局电脑和互联网使用表 | 已结构化家庭占比 | 电脑家庭占比 1984–2012；家庭上网从 1997 年起有表。2012 年以后同一普查表是否连续，本次打开的目录停在 2012，后续年份未核 | 免费 | 按年 |
| 2012 年以后的上网和宽带，T3 | NTIA 互联网使用调查公开数据 | 微观数据和汇总表 | 1994-11 到 2025-11 的若干调查波次 | 免费 | 按调查日期 |
| 成年人上网、家庭宽带、智能手机，T3、P3 | Pew 事实页 | 页面提供可下载的汇总 CSV。微观数据要账户 | 上网和家庭宽带从 2000 年起；智能手机拥有从 2011 年起。调查方式在 2023 年改过 | 汇总免费 | 按年 |
| 移动对桌面网页流量，D3 | StatCounter Global Stats | 图表可导出份额。口径是样本网站的页面浏览，不是用户数 | 存档 FAQ 写数据从 2008-07 起。本次打开现行 FAQ 被拒绝，现行下载入口未核 | 页面浏览免费。批量授权条款未核 | 按月。不能当成全体流量 |
| 宽带和光纤订阅，T3、T7 | OECD 宽带统计 | 可下载的订阅数、每百人渗透、按技术分类、光纤占比 | 页面写数据截至 2025 年 12 月。历史渗透序列的起始年，OECD 下载页本次没有写出，未核。二手整理页把光纤占比写成 2009 年起，未回到 OECD 原文件核对 | 免费下载 | 按国家和日期。光纤订阅不是光纤利用率 |
| 电信订阅和上网人数，T3 | ITU DataHub | 可查询和下载的国家序列 | ITU 统计问答写多数统计免费；2001 年以前的一部分只在付费数据库。免费国家序列问答写从 2000 年起 | 大部分免费 | 按国家和年 |
| 美国无线连接数、流量、ARPU，D4、K3 | CTIA 年度无线调查 | 免费摘要有部分年度数字。完整指数报告付费 | 调查从 1985 年开始。2025 年摘要写数据流量从 2010 年起单独计量。2026 年摘要给出 2025 年流量 | 摘要免费。完整报告在商店标价，2024 年版 1,075 美元 | 全国合计，按年 |
| 电动车销量和新车占比，P3、D5 | IEA Global EV Data Explorer | 历史销量和保有量可下载 | Explorer 2026-05-20 更新。公开图从 2015 年起展示。更早年份是否在下载文件里，未核 | 免费，CC BY 4.0 | 按国家和年 |
| 美国插电式电动车销量，P3 | 阿贡国家实验室月度销量，BTS 表 1-19 | 阿贡历史文件本次看到的是 PDF。BTS 提供 Excel | BTS 写混合动力从 1999 年起，插电式从 2010 年起。2018 年以前的表因来源变化不可直接比较 | 免费 | 按月或年 |
| 可再生能源装机，D5、S1 | IRENA 可再生能源装机统计 | 按国家、技术、年份的装机兆瓦 | 查询工具写 2000 年起。2026 年版出版物表格覆盖 2016–2025 | 免费 | 按国家和年。装机不是主题基金回报 |

链接：[Census 电商当前发布](https://www.census.gov/retail/ecommerce.html)，[历史发布](https://www.census.gov/retail/ecommerce/historic_releases.html)，[FRED ECOMPCTSA](https://fred.stlouisfed.org/data/ECOMPCTSA)，[FRED ECOMNSA](https://fred.stlouisfed.org/data/ECOMNSA)，[Census 电脑互联网表](https://www.census.gov/topics/population/computer-internet/data/tables.html)，[1984–2012 家庭表](https://www2.census.gov/programs-surveys/demo/tables/computer-internet/2012/computer-use-2012/table4.csv)，[NTIA 调查下载](https://www.ntia.gov/page/download-ntia-internet-use-survey-datasets)，[Pew 上网与宽带](https://www.pewresearch.org/internet/fact-sheet/internet-broadband/)，[Pew 移动设备](https://www.pewresearch.org/internet/fact-sheet/mobile/)，[OECD 宽带](https://www.oecd.org/en/topics/broadband-statistics.html)，[ITU DataHub 查询](https://datahub.itu.int/query/)，[ITU 统计问答](https://www.itu.int/en/ITU-D/Statistics/Pages/faq/default.aspx)，[CTIA 2025 调查摘要](https://api.ctia.org/wp-content/uploads/2025/08/2025-CTIA-Survey-Summary-and-Background.pdf)，[CTIA 商店](https://store.ctia.org/)，[IEA EV Explorer](https://www.iea.org/data-and-statistics/data-tools/global-ev-data-explorer)，[IEA 2026 数据产品](https://www.iea.org/data-and-statistics/data-product/global-ev-outlook-2026)，[阿贡月度销量](https://www.anl.gov/esia/light-duty-electric-drive-vehicles-monthly-sales-updates)，[阿贡历史 PDF](https://www.anl.gov/esia/reference/light-duty-electric-drive-vehicles-monthly-sales-updates-historical-data)，[BTS 表](https://www.bts.gov/content/gasoline-hybrid-and-electric-vehicle-sales)，[IRENA 2026 装机](https://www.irena.org/publications/2026/Mar/Renewable-capacity-statistics-2026)，[IRENA 下载工具](https://www.irena.org/Data/Downloads/Tools)。

### 5.2 出货、价格、利用率、资本开支代理

| 指标用途 | 来源 | 形态 | 时间 | 费用 | 说明 |
| --- | --- | --- | --- | --- | --- |
| 电脑和电子产品出货、订单、库存，S1、S4、K3 | 人口普查局 M3 | 月度金额，含出货、新订单、未完成订单、库存 | FRED 上电脑和电子产品出货 `A34SVS` 从 1992-01 起 | 免费 | 美国制造业金额，不是全球台数。半导体从 2010 年 4 月起并入这一大类，不再单独发布 |
| 半导体销售额，S1、S4、K3 | WSTS 历史账单 | 月度销售额和三个月移动平均，分美洲、欧洲、日本、亚太 | 页面写约四十年，免费文件更新到 2026 年 10 月。精确起始月未打开表格核对 | 免费，无需登录 | 这是地区销售总额，不是分产品出货和平均售价 |
| 半导体分产品出货、台数、平均售价 | WSTS / SIA 订阅 | 月度分产品 | SIA 写月度出货可到 1976 年 | 付费。SIA 页面写机构订阅 | 免费历史文件不能代替分产品序列 |
| 半导体产能利用率，S2 | 美联储 G.17，FRED `CAPUTLG3344S` | 月度利用率百分比 | 1972-01 到 2026-10 | 免费 | 这是美国半导体及电子元件制造的产能利用率。它不是光纤骨干网利用率，也不是数据中心利用率 |
| 半导体价格，S3 | 劳工统计局生产者价格指数，FRED `PCU334413334413` | 月度指数 | 1967-01 到 2026-10 | 免费 | 价格指数，不是某一款芯片的成交价 |
| 利率，K1 | 美联储，FRED `DFF` 联邦基金有效利率 | 日度 | 页面写从 1954-07-01 起 | 免费 | 只提供折现环境，不代替公司利润和现金 |
| 电力销售，S4 的电力背景 | EIA Electric Power Monthly | 按居民、商业、工业的月度售电量和电价 | 当前月报表有分部门售电。更早的分州月度页写 2001 年到现在 | 免费 | 数据中心用电没有单独科目，商业和工业售电只能作背景 |
| 发电并网排队，S4 | LBNL Queued Up | 项目级并网申请，含年份、状态、技术、兆瓦 | 2026 年版覆盖 2000 年到 2025 年末 | 免费，CC BY 4.0 | 只含发电和储能。报告写明不含负荷侧排队，因此不能当作数据中心用电申请 |
| 互联网广告收入，E3、D6 | IAB / PwC 互联网广告收入报告 | 年度和季度总额，近年报告含格式拆分 | 报告系列从 1996 年开始。本次打开了 2024 全年和 2025 全年报告。1996–1999 年的可下载文件未逐份打开 | 报告 PDF 可打开。2024 年介绍页要求登录后才能继续读正文，PDF 本身本次能取到 | 总额和格式占比是行业序列。搜索广告占比是否每年都有同一口径，未把各年报告逐页核完 |

链接：[Census M3 历史序列](https://www.census.gov/manufacturing/m3/historical/timeseries.html)，[FRED A34SVS 所在发布](https://alfred.stlouisfed.org/release?ob=pv&od=desc&rid=95&soid=19&t=computers)，[WSTS 历史账单](https://www.wsts.org/67/historical-billings-report)，[SIA 市场数据](https://www.semiconductors.org/data-resources/market-data/)，[FRED CAPUTLG3344S](https://fred.stlouisfed.org/series/CAPUTLG3344S)，[美联储 G.17 下载](https://www.federalreserve.gov/releases/g17/download.htm)，[FRED PCU334413334413](https://fred.stlouisfed.org/series/PCU334413334413)，[FRED DFF](https://fred.stlouisfed.org/series/DFF/)，[EIA Electric Power Monthly](https://www.eia.gov/electricity/monthly/)，[LBNL Queued Up](https://emp.lbl.gov/index.php/queues)，[IAB 2025 全年报告页](https://www.iab.com/insights/internet-advertising-revenue-report-full-year-2025/)，[IAB 2025 全年 PDF](https://www.iab.com/wp-content/uploads/2026/04/IAB_PwC_Internet_Ad_Revenue_Report_Full_Year_2025_April_2026.pdf)，[IAB 早期归档](https://www.iab.com/insights/internet-advertising-report-archive/)。

全球智能手机台数、操作系统份额、云厂商份额、头显和人形机器人出货，指标文件用的是 IDC、Synergy、TrendForce 等机构数字。这些机构的完整历史库本次没有打开公开下载页，按付费或仅新闻稿处理，未核其当前报价和历史起点。没有把它们写成已经可下载的序列。

## 6. 仍然没有现成序列、只能从原文抽取的指标

下面这些在第 2 到第 5 节的来源里，没有找到可按公司和日期直接取用的统一序列。招股书和 10-K 原文在 EDGAR。2009 年以后，若公司用了标准 XBRL 标签，附注数据集可能带出一部分文本，但仍要按标签抽取，而且 IPO 招股书默认没有这些标签。

- **招股书正文里的模式自述：** 商业模式是否已被证明、计价单位、合同能否随时取消、风险因素里的牌照和客户离开权。对应 E3、E6、E7、P5、R1。Ritter 数据只有发行层面的标记，没有这些段落。
- **客户集中和终止权：** V4。主表 XBRL 和 Sharadar 财务没有这一列。附注里偶有披露，没有统一字段。
- **交易额和会计收入并列：** E4。平台常在招股书或年报正文同时给出两个数。标准化财务库给的是会计收入。
- **销售费用、履约成本、内容成本能否被收入覆盖：** E2。部分科目在现金流量表或利润表有近似项，口径因公司而异，没有一条现成的「覆盖率」序列。
- **提价或停补之后的订户和订单留存：** P6。公司业绩稿和股东信，没有跨公司序列。
- **演示条件、安全员、事故后的许可暂停：** T2、R3。事故报告和州监管决定是原文。
- **利用率：** S2。半导体有美联储利用率。光纤骨干网利用率、数据中心上架率和付费负荷、共享出行的车辆利用率，这次没有找到与指标口径相同的官方连续序列。LBNL 排队不含负荷。EIA 售电不含数据中心分项。
- **资本开支相对收入：** S5 的公司层可以用 Sharadar 的 `capex` 和 `revenue` 计算。行业合计、融资租赁和现金购置的拆分，仍要回到现金流量表原文。历史行业资本开支若混用不同机构口径，不能先合成一条。
- **完全稀释股本、优先股和清算优先权：** C7。Sharadar 有稀释加权股数和市值，市值文档写的是基本股数乘价格。完全稀释市值、优先股条款不在已核字段里。
- **自由现金流：** C8 可以用 Sharadar 的 `fcf`，定义是经营现金流减资本开支。公司自己公布的自由现金流定义若不同，要以原文为准。未上市公司没有这张表。
- **收入口径跨文件是否同一：** G1。要对照招股书、后来的 10-K 和修订稿。结构化库通常只留一种标准化结果。
- **用户数、活跃数、出货的定义限制：** G3。数字在招股书限制段，不在财务主表。
- **一次性利润、监管积分、认股权证公允价值、折旧年限：** G5。净利润在 Sharadar 里有。质量拆分在附注和业绩说明。
- **并购对价相对当时收入：** C6。Sharadar 有每股对价，SDC 有交易额。被收购方当时收入经常未披露，收入仍要回原文，没有就保持「收入未核」。
- **破产后的股东剩余索取权：** O7。LoPucki 有处置和存续字段，截止 2022 年。每股分配和债转股比例没有覆盖全部退市公司的现成表。PACER 卷宗是原文。
- **监管处罚的完整结构化史：** 第 4.5 节的整理库有截止年冲突，且不是全部执法。2023 年以后到现在，可直接用的是 SEC 原文列表。
- **1998 年以前的退市价格和财务：** Sharadar 公开历史从 1997 年末和 1998 年起。更早的退市样本若要进训练，CRSP 和 Compustat 是已核的付费来源，本次没有核对其与 Sharadar 代码的现成对照表。

## 7. 训练时建议先接上的来源

招股书：原文用 EDGAR，按 CIK 取 S-1 和 424B。发行日、首日背景和成立年用 Ritter 的公开表，但要按名称和日期连接，不能假设已有 CIK。普通 IPO 招股书不要按 XBRL 库去取财务报表。

10-K：原文用 EDGAR；1993–2024 年的清洗文本可用 Notre Dame 的 10-X 文件。1998 年以后的主表数字，先用已经计划购买的 Sharadar `fundamentals`。2009 年以后需要核对申报原标签时，再用 SEC 财务报表数据集和附注数据集。

事件：上市、退市、并购对价、破产清算，先用 Sharadar `actions`。破产、退市通知、报表不可依赖，再用 Sharadar `events` 的代码 13、31、42。重述的完整分类用 Audit Analytics，它有 CIK。大型上市公司破产的案件字段用 LoPucki，但只到 2022 年，之后要回到 8-K 和 PACER。处罚先用 SEC 的 AAER 和诉讼公告原文。

行业序列：电商占比用 Census / FRED，从 1999 年第四季度起。电脑和电子产品出货用 Census M3，从 1992 年起。半导体销售总额用 WSTS 免费历史账单；分产品和平均售价要订阅。半导体利用率和价格用美联储和 BLS。电动车用 IEA 和阿贡 / BTS。利率用 FRED。广告收入用 IAB / PwC 年报，先按报告里的历史表逐年录入，不要假设已有一份官方 CSV。

仍然缺的，是招股书和年报里的文字指标、客户集中、合同期限、提价后留存、非半导体的利用率、完全稀释和优先权、利润质量拆分，以及 2022 年以后仍在更新的免费破产案件表。
