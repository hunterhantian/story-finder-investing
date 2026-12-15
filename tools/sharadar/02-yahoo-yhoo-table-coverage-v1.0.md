# 叙事 02：Yahoo（YHOO）本机各表覆盖核对 v1.0

代码口径：主代码 **YHOO**（`tickers` 名 YAHOO INC，已退市，`firstpricedate` 1997-12-31，`lastpricedate` 2017-06-16）。本机路径：`/Users/hantian/story finder/*.csv`。未回传长序列。

## 总览

| 表 | Yahoo 公司级记录 | 约条数（YHOO） |
|---|---|---:|
| fundamentals | 有 | 394 |
| daily | 有 | 4666 |
| events | 有 | 128 |
| actions | 有 | 31 |
| sp500 | 有 | 74 |
| stocks | 有 | 4897 |
| funds | 无 | 0 |
| metrics | 有 | 1 |
| insiders | 有 | 1601 |
| holdings | 有 | 17062 |
| holdings_ticker | 有 | 31 |
| holdings_investor | 无 | 0 |
| tickers | 有 | 3（按 `table` 分面各 1 行） |
| descriptions | 否（字典表） | 0 |

## 分表

### fundamentals
- **用途**：核心美股基本面（利润表/资产负债表/现金流及派生指标；季度、年度与 trailing）。
- **Yahoo**：有。394 行；维度 ARQ 87、ART 87、MRQ 88、MRT 88、ARY 22、MRY 22；`date` 约 1995-06-30 → 2017-05-09；财年串约 1995-FY … 2017-Q1。
- **样例字段摘要**（ARY 末条）：`ticker=YHOO`，`dimension=ARY`，`date=2017-03-01`，`fiscalperiod=2016-FY`，`revenue=5169135000`，`netinc=-214321000`，`fcf=1259541000`，`gp=2450241000`。

### daily
- **用途**：按日的价格型基本面指标（市值、估值倍数等）。
- **Yahoo**：有。4666 行；`date` 1998-12-01 → 2017-06-16。
- **样例字段摘要**：`ticker,date,lastupdated,ev,evebit,evebitda,marketcap,pb,pe,ps`；中位日示例 2005-04-05 时 `marketcap≈48759.2`，`pe≈58.1`，`ps≈13.6`。

### events
- **用途**：SEC 8-K 等重大公司事件代码表。
- **Yahoo**：有。128 行；字段 `ticker,date,eventcodes`。
- **样例字段摘要**：事件码频次以 34（Schedule 13G）、35（Schedule 13D）、37（要约收购相关）为主；示例 `2017-06-14 / eventcodes=37`。

### actions
- **用途**：公司行动史（分红、更名、分拆、并购、退市等）。
- **Yahoo**：有。31 行（含 `ticker` 或 `contraticker` / 名称命中 Yahoo）。
- **样例字段摘要**：类型含 acquisitionof 7、acquisitionby 7、acquisitioncash 5、split 4、acquisitionstock 4、spinoff/spunofffrom/delisted/initiated 各 1；日期约 1997-12-31 → 2017-06-19。示例：2017-06-19 `spinoff` YHOO → `contraticker=AABA`（ALTABA INC）。

### sp500
- **用途**：标普500当前成分与历史变动。
- **Yahoo**：有。74 行；`historical` 70、`added` 2、`removed` 2；日期 1999-12-08 → 2017-06-19。
- **样例字段摘要**：字段 `date,action,ticker,name,contraticker,contraname,note`；2017-06-19 `removed`，note 提及 Verizon 收购运营、余部变 Altaba。

### stocks
- **用途**：上市股票日终价量（未调整 / 拆股调整等）。
- **Yahoo**：有。4897 行；`date` 1997-12-31 → 2017-06-16。
- **样例字段摘要**：`ticker,date,open,high,low,close,volume,closeadj,closeunadj,lastupdated`；示例 2001-10-02 `close=4.62`，`closeadj=4.62`，`closeunadj=9.24`，`volume≈1.02e7`。

### funds
- **用途**：基金等产品的日终价格表（结构近 stocks，对象是基金/基金类证券而非普通公司基本面）。
- **Yahoo**：无。对 `ticker=YHOO` 与名称含 YAHOO 均为 0。
- **样例字段摘要**：表字段含价量类列；本核对无 Yahoo 样例行。

### metrics
- **用途**：价格型度量（beta、股息率、均线、高低价、收益、均量等）。
- **Yahoo**：有。1 行（退市日快照）。
- **样例字段摘要**：`date=2017-06-16`，`price=52.58`，`beta1y=1.13`，`beta5y=1.29`，`high52w=57.39`，`low52w=35.05`，`ma50d=49.57`，`ma200d=44.62`，`return1y=40.63`，`return5y=242.88`。

### insiders
- **用途**：内部人交易与持仓（SEC Form 3/4/5）。
- **Yahoo**：有。1601 行；申报/相关日约 2008-01-03 → 2017-06-15。
- **样例字段摘要**：含 `formtype,ownername,officertitle,transactiondate,transactioncode,sharesownedbeforetransaction,transactionshares,...`；示例 Form 4，`ownername=FRIEDMAN CATHY`，`transactioncode=D`，`transactiondate=2017-06-13`。

### holdings
- **用途**：机构投资者 13F 持仓明细。
- **Yahoo**：有。17062 行；`date` 约 2013-06-30 → 2026-03-31（退市后仍见残留持仓记录，核对时注意）。
- **样例字段摘要**：`ticker,investorid,securitytype,date,value,units`；示例 `investorid=KENSYS`，`securitytype=SHR`，`date=2026-03-31`，`units=77.9`，`value=3.1`。

### holdings_ticker
- **用途**：将 holdings 按标的代码汇总。
- **Yahoo**：有。31 行；`date` 2013-06-30 → 2026-03-31。
- **样例字段摘要**：含各类 holders/units/value 与 `totalvalue,percentoftotal`；较早季示例 `shrholders=569`，`shrunits≈781464.3`，`totalvalue≈20885.6`；较近季持有人数可降到个位数量级。

### holdings_investor
- **用途**：将 holdings 按投资人汇总（投资人侧，不是被持有标的侧）。
- **Yahoo**：无。全文检索 YHOO/YAHOO 为 0（Yahoo 不是 13F 投资人主键）。
- **样例字段摘要**：无 Yahoo 样例；表为投资人汇总维。

### tickers
- **用途**：证券/投资人元数据（代码、名称、行业、上市退市、价格与财报起止等）。
- **Yahoo**：有。3 行，均 `ticker=YHOO` / `name=YAHOO INC`，按 `table` 分面：fundamentals、stocks、insiders 各 1。
- **样例字段摘要**：`exchange=NASDAQ`，`isdelisted=Y`，`category=Domestic Common Stock`，`siccode=7373`，`industry=Software - Application`，`sector=Technology`，`firstpricedate=1997-12-31`，`lastpricedate=2017-06-16`，`firstquarter=1995-06-30`，`lastquarter=2017-03-31`。

### descriptions
- **用途**：Sharadar 各表指标/字段说明字典（含 TABLE-DESCRIPTIONS、eventcodes 等），不是公司时间序列。
- **Yahoo**：无公司级记录；说明文字中无 YHOO/YAHOO 公司条目命中（本机扫描）。
- **样例字段摘要**：`table,indicator,isfilter,isprimarykey,title,description,unittype`；约 385 行字典项。

## 来源

- `/Users/hantian/story finder/{fundamentals,daily,events,actions,sp500,stocks,funds,metrics,insiders,holdings,holdings_ticker,holdings_investor,tickers,descriptions}.csv`
- 表用途句参考同目录 `descriptions.csv` 中 `TABLE-DESCRIPTIONS`。
