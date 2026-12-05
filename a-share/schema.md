# 题材记分板数据包 · schema.md

版本：v1.0.0（2026-12-03）。数据包版本与 manifest.json 一致；口径变更时升 major/minor
并在此记录。

## 总则

- **触发定义（定义 B）**：同花顺概念指数单日收盘涨幅 ≥ +5%，且同一概念此前
  10 个交易日内无同定义触发（静默期）。静默期按该概念自身交易日序列的
  bar 序号差计算（`bar_i - last_trigger_bar > 10`），与回测脚本 backtest2.py
  的口径完全一致。
- **时间戳**：所有日期为交易日，格式 `YYYYMMDD`（面板与触发文件）；
  月度小结与 manifest 用 `YYYY-MM-DD`。时区：北京时间（CST）。
- **单位**：收益类字段单位为 %（百分比，如 5.64 表示 +5.64%）；
  `turnover_amt`、`main_net_inflow` 单位为元（面板 amount 列原值）。
- **Point-in-time 铁律**：触发只用截至当日收盘已公开的数据；前瞻窗口
  未到期留空，绝不用未来数据提前填。
- **更新频率**：每日 21:45（北京时间，工作日收盘后）由 scoreboard_daily.py
  全量刷新；月度小结每月初生成。

## 回填范围

- triggers.csv / outcomes.csv 的历史部分由 backtest/backtest_starts.csv 的
  定义 B 行回填，共 **4,723 次**，覆盖 **2008-01-23–2026-11-27**。
  面板数据覆盖自 **2007-08-08**，但首个满足“+5% + 静默期”的 B 触发
  出现在 2008-01-23（此前无概念同时满足两条件）。
- 回填时逐行用面板重算（rank_all、quiet_days、全部前瞻窗口），与
  backtest_starts.csv 交叉校验：**0 处不一致**。
- **历史特征字段全部留空**：limit_up_count、main_net_inflow、turnover_amt、
  leader、has_real_catalyst、catalyst_source 在 2026-12-03 之前的触发上
  一律为空。原因是当时没有这些字段的 point-in-time 快照，绝不能从今日
  榜单倒填。特征字段自 **2026-12-03** 起由每日脚本记录。
  其中 turnover_amt 虽可从面板 amount 列回算，但为与其它特征保持同一
  口径（“自 2026-12-03 起”），历史行同样留空。

## triggers.csv（4,723 行，1 行 = 1 次触发）

| 字段 | 定义 / 口径 | 来源 | 更新 |
|---|---|---|---|
| trigger_date | 触发日（交易日），YYYYMMDD | 面板 | 每日追加 |
| bk_code | 同花顺概念代码（如 885311） | 面板 | — |
| concept_name | 概念名称 | 面板 name 列 | — |
| family | 所属题材簇（22 簇之一，见 theme_families.csv） | theme_families.csv | 簇表变更时同步 |
| ret_1d | 当日涨幅，% = 当日收盘 / 上一交易日收盘 − 1 | 面板重算 | — |
| rank_all | 当日涨幅在全部概念中的排名，1 = 当日最大涨幅；并列按“严格大于该涨幅的概念数 + 1”（competition 排名） | 面板重算 | — |
| is_broad_day | 普涨日标志：当日 B 触发数 > 100 为 1，否则 0 | 当日触发计数 | — |
| quiet_days | 距同一概念上次 B 触发的交易日数（bar 序号差）；该概念史上首次触发为空 | 面板 + 触发历史 | — |
| limit_up_count | 当日该概念涨停家数（只） | 每日归档快照（archive/，同花顺概念资金榜） | 自 2026-12-03 起；快照缺失/不可解析时留空 |
| main_net_inflow | 当日该概念主力净流入，元（正 = 净流入） | 同上 | 同上 |
| turnover_amt | 当日该概念成交额，元 | 面板 amount 列 | 自 2026-12-03 起（历史留空，见上） |
| leader | 当日领涨股（名称或代码） | 每日归档快照 | 自 2026-12-03 起；缺失留空 |
| has_real_catalyst | 有无真实催化：1 = 当日题材总结提及该概念名；0 = 题材总结存在但未提及；空 = 当日题材总结文件缺失 | ~/workspace/news/A股/YYYY-MM-DD.md（关键词匹配，非人工判断） | 自 2026-12-03 起 |
| catalyst_source | 催化来源，如 `news/A股/2026-11-27.md`；无则空 | 同上 | 同上 |

## outcomes.csv（4,723 行，与 triggers.csv 按 (trigger_date, bk_code) 1:1 对应）

| 字段 | 定义 / 口径 | 来源 |
|---|---|---|
| trigger_date / bk_code | 与 triggers.csv 相同的键 | — |
| fwd2 / fwd3 / fwd5 | 触发后第 2 / 3 / 5 个交易日收盘价相对触发日收盘价的涨幅，% | 面板重算；窗口未到期留空 |
| above_close_2 / 3 / 5 | 对应窗口收盘价是否高于触发日收盘价：1 = 是，0 = 否；窗口未到期留空 | 面板重算 |
| bench2 / 3 / 5 | 基准收益，%：当日全部概念日收益横截面中位数，按日复利到窗口末（∏(1+中位数) − 1），与 backtest2.py 的 benchmark_daily / mk_start 口径一致 | 面板重算 |
| excess2 / 3 / 5 | 超额 = fwd − bench，百分点 | 面板重算 |
| persist_days | 触发后 5 个交易日内收盘价高于触发日收盘价的天数（0–5） | 面板重算 |
| persist_avail | persist_days 的可用天数：min(5, 触发日后剩余交易日数)。=5 表示窗口完整；<5 表示窗口未到期 | 面板重算 |

已评分定义：fwd5 非空的行视为 5 日窗口已评分。截至 2026-12-02，
已评分 4,416 行，待评分 307 行（全部为 2026-11-27 普涨日触发，
5 日窗口止于 2026-12-04，待 12 月 4 日收盘后补记）。

## theme_library.csv（436 行）

题材库：每行一个题材，含同花顺概念代码（ths_bk_code）、东财概念代码
（em_bk_code，部分为空）、来源、类型、所属簇、定义、逻辑驱动、催化类型、
典型龙头、首现日期、样本内/样本外启动统计（定义 A 口径）。
注意：v2 题材库数字按共同窗口口径（样本外 2026-07-01–11-18）计算，
与 v1 全口径数字不可混用（见 report.md 第 6 节）。

## theme_families.csv（434 行）

385 个有数据概念归并为 22 个簇的映射表：bk_code、name、family、
rule_basis（归簇规则）、has_data、n_constituents（成分股数）、
zss_match、own_family_mean_jaccard（簇内平均 Jaccard）、
max_shared_with_family、basis。另有 49 个无数据概念也列在表内
（has_data=N），不参与触发。

## monthly/*.md（月度小结）

每月初生成上月小结，文件名 `YYYY-MM.md`。内容：当月触发总数、已评分
数、2/3/5 日平均收益与胜率、persist_days 均值；特征对照表——第 2 日
跟涨与否、涨停家数、净流入分位、有无真实催化、所属簇、普涨日与否、
当日排名前 25 与否——每组给 n、超额胜率（excess5 > 0 占比）、平均
超额。组样本 n < 5 时写“样本不足、不下结论”。只做记录和评分，
不给买卖建议。历史月份的涨停/净流入/催化三组因特征留空而写“无数据”。

## manifest.json

文件清单：每个文件的文件名、数据行数（CSV 去表头）、字节数、sha256；
数据截至日 data_asof（triggers.csv 最大 trigger_date）、面板截至日
panel_asof（面板最大日期）、面板行数、版本号。
版本规则：v1.0.0 起；触发/结果内容变化时 patch +1；口径或字段变更时
major/minor 手动升级并在此文件记录。

## panel_pointer.md / download_ths_years.py / parse_ths_panel.py

面板 ths_concept_panel.csv 约 64MB，不随包复制。panel_pointer.md 给出
面板路径、行数、截至日；两份脚本是面板的完整复现路径（下载同花顺
概念 yearly .js → 解析成面板）。注意：增量更新时当年文件 + last.js
必须强制重下（当年文件每天都会变）。

## scoreboard/space_data.json（不在本包内，在 scoreboard/ 目录）

供静态空间页面嵌入的紧凑 JSON：最新触发（按涨幅前 10）、最近 30 天
评分统计、最新月度小结摘要、数据截至日、普涨日列表。每次每日脚本
运行后刷新。

## A股 `data_package/schema.md` 追加

### v2 变更（2026-12-05）
- triggers.csv 新增两列（追加在最后，旧列不变）：
  - `recorded_at`：这一行写入账本的时间（北京时间 ISO 格式）；v2 之前的行为空。
  - `detect_lag_sessions`：触发日到写入当晚面板最新日之间隔了几个交易日。0 = 当天就记录；>0 = 迟到补录（例如那晚该概念下载失败、次日补上）；`history_fix` = 人工确认后的历史修正。
- 账本更新方式改为“全量重算 + 只追加最近 15 个交易日内缺的触发”；更早的差异写入 `scoreboard/reconcile_latest.csv`，不自动改。
- `main_net_inflow`（元）、`leader`：来自当晚通过校验的同花顺资金榜快照（按概念名对代码），自快照可用之日起有值；`limit_up_count` 暂无可靠来源，保持为空。
- `has_real_catalyst`：概念名或别名（去“概念/概念股”、括号内外）出现在当日 news/A股 文件中即为 1。
- manifest.json / space_data.json：`data_asof` 改为等于 `panel_asof`（行情截至）；新增 `last_trigger_date`（最近一次触发，v1 的 data_asof 就是它）；`panel_concepts` 改为实际计数。
- sections：第 1 栏 `triggered` 只认账本（含 10 日静默期），新增 `ge5_raw`（当日 ≥+5%，不管静默期）；第 8 栏 `net_inflow_latest` 单位为亿元；第 9 栏新增 `matched_alias`；`meta.json` 新增 `sections_version: 2` 及各栏统计。
- 面板缺口：相邻两根 K 线间隔 > 20 个自然日不计收益、不计触发、窗口跨缺口留空。
- 若执行了 `tools/reconcile_apply.py --apply`：在此记一行（日期、作废 4 条、补录 2 条、原因：回测时缺年文件造成的跨年假触发）。作废行保存在 `scoreboard/voided_triggers.csv`。

- 2026-12-05 历史修正：作废 4 条（20210104/885842、20240102/885570、885757、885914），补录 2 条（20200407/885842、20230728/885570），原因：回测时缺年文件造成的跨年假触发；作废行保存在 scoreboard/voided_triggers.csv。
