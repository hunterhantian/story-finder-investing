# handoff-new-vs-old — 交接清单

目标远端路径：`reports/new-vs-old/`（由云端从本目录写入并开 PR）。本机无可靠 GitHub 写凭据；本交接**未 push**。

校验：下列 8 个数据/报告文件均已 `cmp -s` 与源一致（2026-12-15 Asia/Shanghai）。

| 文件名 | 源路径 | 字节数 | 用途 |
| --- | --- | ---: | --- |
| `21-seed-crossover-finance-vs-narrative-v1.0.md` | `/Users/hantian/sharadar-profit-price/observations/detail/21-seed-crossover-finance-vs-narrative-v1.0.md` | 18235 | 主报告：种子跨浪潮踩中 × 财务四桶与规则 |
| `21-seed-crossover-finance-vs-narrative-v1.0.csv` | `/Users/hantian/sharadar-profit-price/observations/detail/21-seed-crossover-finance-vs-narrative-v1.0.csv` | 38218 | 主报告同名配套表（公司级分桶与跨浪潮涨幅） |
| `21-seed-new-vs-old-star-rises-v1.0.csv` | `/Users/hantian/sharadar-profit-price/observations/detail/21-seed-new-vs-old-star-rises-v1.0.csv` | 4368 | 分叙事新/旧明星窗内涨幅对照表 |
| `seed-finance-vs-narrative-v1.0.md` | `/Users/hantian/Library/Application Support/Cursor/AgentStores/cursor_agent_stores/bc-20f2a4b8-c5c3-491d-988f-58c7146919c1/files/docs/seed-finance-vs-narrative-v1.0.md` | 2732 | Library 短文（同版本一般性结论） |
| `by-narrative-v1.0.csv` | `/Users/hantian/sharadar-profit-price/members/by-narrative-v1.0.csv` | 17351 | 报告点名：种子成员名单（`scope=纳入`） |
| `02-21-return-drawdown-v1.0.csv` | `/Users/hantian/sharadar-profit-price/observations/02-21-return-drawdown-v1.0.csv` | 23870 | 报告点名：窗内涨幅/回撤依据表 |
| `actions-members-v1.0.csv` | `/Users/hantian/sharadar-profit-price/data/actions-members-v1.0.csv` | 215440 | 报告点名：退市/破产 actions 依据 |
| `00-full-members-counts-v1.0.csv` | `/Users/hantian/sharadar-profit-price/observations/full/00-full-members-counts-v1.0.csv` | 3189 | 报告点名：full 扩展名单规模对照 |

## 未纳入（报告提及但非本包点名 CSV / 非本短文）

- `observations/v1.2/` 下各条 observe md（窗口与高峰文本依据；非单表）
- Library 框架文 `docs/narrative-chain.md`、`docs/profit-flow/general-profit-flow-v1.0.md`（对照框架，非本报告配套数据）
- `general-patterns-v1.0.md`（仅口径对照引用，另属 general-patterns 包）

## 本清单

| 文件名 | 源路径 | 字节数 | 用途 |
| --- | --- | ---: | --- |
| `MANIFEST.md` | （本目录生成） | （本文件） | 交接文件清单与校验说明 |
