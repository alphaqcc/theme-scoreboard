# SCHEMA — s3 / s4 / s7（美股题材记分板新增栏目）

asof = **2026-12-01**（面板最新交易日）。所有价格用 **adjClose（复权价）**，截至 asof 日收盘。
单位约定：所有 `*_pct` 字段是**百分数值**（如 34.32 表示 34.32%），`change_pp` 是百分点；
`boll_position` 是无量纲小数；JSON 里缺失写 `null`，CSV 里缺失留空。

## s3_positions — 题材内个股位置（每个题材一行，36 行）

| 字段 | 定义 |
|---|---|
| theme_code / theme_name / kind | 题材代码/名/种类（etf_proxy、junk_basket、benchmark_spdr，见 theme_library.csv） |
| level | `etf`：ETF/SPDR 题材，用该 ETF 自身面板 close 序列算（单只序列，占比只能是 0 或 100）；`basket`：垃圾篮子题材，用 asof 日在篮成分逐只算再汇总 |
| n_members | 篮子成分总数（inclusion_date ≤ asof；本期量子 4、稀土 3、加密 9、航天 5）；ETF 为 1 |
| n_covered | 能算出指标的成分只数（本期 21 只篮子成分全覆盖：19 只走 dataset，LYSCF、SPCE 走 Yahoo v8 chart，见 s3 JSON 内 price_source_by_ticker；每只最后一价日均为 2026-12-01） |
| asof | 2026-12-01 |
| pct_near_lower_band | 收盘价在布林下轨上方 3% 以内（含跌破下轨）的成分占比：(close − lower)/lower ≤ 3% |
| pct_below_lower_band | 收盘价跌破布林下轨（close < lower）的成分占比 |
| pct_td8 | 神奇九转计数恰为 8 的成分占比（附近）；pct_td9：计数 ≥ 9 的占比（已完成） |
| median_dist_52w_low_pct | 成分股现价距各自 52 周低点的幅度（%）的中位数 |
| pct_within10pct_52w_low | 距 52 周低点 ≤ 10% 的成分占比 |
| median_dist_3y_low_pct / pct_within10pct_3y_low | 52 周改 3 年的同理 |

**布林带（精确定义）：** 取截至 asof 的最近 20 个交易日收盘价（adjClose），中轨 = 20 日均值，
标准差用**样本标准差（ddof=1）**，上轨 = 中轨 + 2σ，下轨 = 中轨 − 2σ。
**神奇九转（TD Sequential setup 计数，精确定义）：** 从 asof 日往回数，连续满足
`close[t] < close[t−4]`（4 个交易日前收盘价）的天数；一旦某日不满足即中断，计数归零重计。
计数 9 即完成九转；计数 8 为“附近”（差 1 日完成）。本期 36 个题材的 pct_td8、pct_td9
**全部为 0**（已手工抽查 XLV/KRE/XLRE/LIT/TAN 的原始序列验证：11 月末反弹打断了连续计数；
ETF/SPDR 的 td_count 分布为 0:32、1:3、2:1）。

本期极端值：近下轨占比 100% 的有 6 只 ETF（XLRE、XLU、KRE、XRT、XLP、XLV，距下轨仅 1.7–2.3%），
无一跌破下轨；距 52 周低点中位数最低的是 LIT（9.29%，100% 成分在 10% 以内——单只序列）。

## s4_short_interest — 空头比例（每个题材一行，36 行）

| 字段 | 定义 |
|---|---|
| theme_code / theme_name / kind | 同 s3 |
| short_float_pct | 最新 short float %（% 数值）。篮子：成分股 short float % 的**等权平均**（只含能查到的成分）；ETF/SPDR：该 ETF 自身代码的 short float % |
| short_float_1m_pct | 约一个月前结算日的 short float %（同一口径；篮子为同一批有两期数据的成分的等权平均） |
| change_pp | short_float_pct − short_float_1m_pct（百分点） |
| latest_settlement_date / prev_settlement_date | 最新/上月结算日：Nasdaq 双周结算，本期为 2026-11-13 / 2026-10-15 |
| n_covered / n_members | 有 short float % 的成分只数 / 成分总数（ETF 为 1/1） |
| source | 数据来源口径（见下） |
| coverage_note | 覆盖说明与缺口原因 |
| short_interest_m / days_to_cover | 补充列：最新空头绝对量（百万股）、days to cover；无 short float % 但有 Nasdaq 空头绝对数的题材（SMH、ICLN、BOTZ）只填这两列 |

**口径（按优先顺序）：**
1. **首选：Nasdaq API short interest ÷ 流通股本。** Nasdaq 只给空头绝对量（settlement
   2026-11-13 与 2026-10-15 两期），流通股本取 stockanalysis.com 2026-12-03 抓取的
   Float（ETF 取 Shares Out，ETF 流通股本 = 份额总数）。
2. **stockanalysis Short % of Float（2026-12-03 抓取）** 作为交叉核对：15 只同时有
   Nasdaq 历史的票，两种口径最新值差异 ≤ 0.02%（最大 HUT 0.02%），一致。
3. **1m 前的 % 是近似值：** Nasdaq 只给双周空头绝对量、无历史流通股本，故
   short_float_1m_pct = 上月结算日 SI ÷ **当前（2026-12-03）流通股本**（流通股本假定不变）。
   本期篮子成分股本一年内普遍大增（如 IONQ +47%、SPCE +138%），该近似会系统性低估上月真实 %，
   change_pp 只宜看方向、不宜看精确幅度。
4. 5 只快照票（ASTS、QBTS、RGTI、RKLB、MSTR）的流通股本无单独页面来源，用同一快照的
   Float = SI ÷ Short % of Float 反推（同一来源、同一时点，仅受两位小数舍入影响）。

**覆盖与限制（JSON 顶层 coverage）：**
- 有 short float % 的题材 **6/36**：4 只篮子（量子 22.70%、稀土 23.96%、加密 22.24%、航天 20.09%）
  + 2 只 ETF（QTUM 1.19%、UFO 8.27%）。
- 仅有空头绝对数、无 % 的题材 **3/36**：SMH（13.52M 股）、ICLN（1.92M）、BOTZ（1.53M）——
  Nasdaq 有其 SI 历史，但 stockanalysis ETF 页 2026-12-03 未返回 Shares Out，无法算 %。
- 完全无数据的题材 **27/36**：其余 27 只 ETF/SPDR。
- **为什么缺这么多：** Nasdaq short-interest API 历史仅 **2025-12-15 起**（约 11.5 个月），且
  **只覆盖 Nasdaq 上市品种**——NYSE Arca 上市的 ETF（如 ARKK、XBI、全部 11 只 SPDR）一律返回
  “Short interest is not available. Short interest is only supported for Nasdaq Listed stocks”；
  stockanalysis 的 ETF 页面不发布空头数据。篮子唯一的缺口是 **LYSCF（OTC）**：Nasdaq 报
  Symbol not exists，stockanalysis 无 LYSCF 页面（404），故稀土篮子 2/3 覆盖。
- Nasdaq 原始值有个小 quirks：ETF 最新结算日（2026-11-13）的 days_to_cover 一律为恰好 1.0
  （QTUM、SMH、ICLN 均如此），系 Nasdaq 端原值，未做修正。
- 原始快照：`raw/short_float_tickers_20261203.csv`（53 行：32 只 ETF + 21 只篮子成分，逐只的
  %、SI、DTC、Float 与来源备注）；`raw/short_interest_etf_nasdaq.csv`（新拉的 5 只 Nasdaq ETF
  的 SI 历史，115 行）；`raw/*_si_nasdaq_*_raw.json`（32 只 ETF 的 Nasdaq 原始 JSON，含无数据
  的返回报文）。垃圾篮子成分的 Nasdaq SI 历史复用垃圾动量研究的 `data_short/short_interest.csv`
 （16 只票、2025-12-15–2026-11-13）。

## s7_strongest — 最强势板块内个股

- 取 asof 日**单日涨幅第一**的题材：本期 **BSKT-QUANTUM（垃圾量子篮子），+7.76%**。
- 篮子题材：`holdings` 列**全部成分股按 asof 日涨幅排序**（本期 RGTI +11.34%、QBTS +8.37%、
  IONQ +6.21%、QUBT +5.13%，等权均值 7.76% 与篮子涨幅一致）。
- ETF/SPDR 题材（本期未触发）：`holdings` 列其**前十大持仓**（来源：stockanalysis.com/etf/{代码}/
  文字抓取 + 抓取日期；无数据则 holdings 为空数组并注明），每只附 weight_pct；同时附该 ETF 自身的
  股性字段（见下）。JSON 顶层写 theme_code、theme_name、ret_1d_pct、asof、holdings_source、holdings_asof。

每只成分/持仓的股性字段（全部截至 asof 日收盘，用 adjClose）：

| 字段 | 定义 |
|---|---|
| ticker | 成分代码 |
| ret_1d_pct | asof 日单日涨幅 %（adjClose 环比上一交易日） |
| ann_vol_pct | 过去 1 年（252 个交易日）日收益标准差（样本标准差）× √252，年化波动 % |
| beta_vs_spy | 过去 1 年日收益对 SPY 的 OLS beta（SPY 用 ~/workspace/stock-data/US-30years/indices_etfs/data/SPY adjClose；共同交易日回归，≥20 个观测日才算） |
| dist_52w_low_pct | 现价距 52 周低点幅度 %（最近 252 个交易日最低 adjClose） |
| boll_position | 现价在布林带中的位置：(close − lower)/(upper − lower)，布林带定义同 s3；跌破下轨为负，突破上轨 > 1 |
| td_count | 神奇九转计数（定义同 s3） |
| weight_pct | 篮子成分的等权权重（本期 25.0）；ETF 持仓则为该持仓占基金净值权重 |
| price_source / last_price_date | 该股价格来源（dataset 或 yahoo）与最后一价日（本期 4 只均为 dataset、2026-12-01） |

本期 4 只量子成分：年化波动 88–105%、beta 3.48–3.99、距 52 周低点 22–39%、布林带位置
0.46–0.55（带内中部）、九转计数均为 0。

## 文件清单（全部新增，未改任何现有文件）

- `scoreboard/sections/s3_positions.json` / `.csv`（36 行）
- `scoreboard/sections/s4_short_interest.json` / `.csv`（36 行）
- `scoreboard/sections/s7_strongest.json` / `.csv`（4 只成分）
- `scoreboard/sections/SCHEMA_s3_s4_s7.md`（本文件）
- `scoreboard/sections/raw/short_float_tickers_20261203.csv`（53 行逐只空头表）
- `scoreboard/sections/raw/short_interest_etf_nasdaq.csv`（115 行）及
  `raw/*_si_nasdaq_*_raw.json`（32 只 ETF 的 Nasdaq 原始返回）
