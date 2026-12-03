# 美股题材记分板新增栏目口径说明：s1 / s2 / s5 / s6

只新增文件，不修改任何现有文件。所有输出在 `scoreboard/sections/`，每个栏目一个 JSON + 一个同名 CSV。
数字单位一律为**百分比小数**（如 1.23 表示 +1.23%）；缺失值 JSON 写 `null`，CSV 留空。
`asof` = 面板最新交易日 **20261201**（`data/theme_panel.csv` 36 个题材当日均有数据）。

## s1_latest_day — 面板最新交易日全部题材涨跌排序

- 来源：`data/theme_panel.csv` 的 `close`（复权价，Yahoo v8 chart adjClose）。
- `ret_1d_pct` = 当日收盘 / 上一交易日收盘 − 1（上一交易日按该题材面板序列取，不跨题材对齐；asof 当日 36 个题材均有上一日数据）。
- `rank`：按 `ret_1d_pct` 从高到低排，1 为最高。
- `triggered`：`ret_1d_pct ≥ +5%` 为 true（与触发定义 B 的单日阈值一致，仅作当日标记，不代表已计入触发表）。
- `volume`：面板当日 `volume` 列原值；篮子的 volume 为篮子层面聚合量（见面板构建口径），不与 ETF 成交量直接比较股数含义。
- 字段：`theme_code, theme_name, group, ret_1d_pct, rank, triggered, volume`；JSON 另含 `asof, n_themes`。

## s2_strength — 强度评估回测（哪些触发时特征能预测走强）

- 样本：`scoreboard/triggers.csv` 全部 1,582 次触发；结果变量直接复用 `scoreboard/outcomes.csv` 的 `excess2/excess3/excess5`，**绝不重算**（超额口径 = 前瞻收益 − 当日全部题材横截面中位数收益复利）。
- 触发时点特征（只用触发日及之前的数据，无前视）：
  - `ret_2d_pct`：触发日收盘 / 2 个交易日前收盘 − 1，取自面板；触发日前不足 2 个交易日时为 null（4 次触发）。
  - `n_members`：篮子 = `theme_library.csv` 的 `members` 字段按 `|` 计成分股数（BSKT-RARE 3、BSKT-QUANTUM 4、BSKT-SPACE 5、BSKT-CRYPTO 9）；ETF / SPDR 成分股数无免费来源，记 null，该特征分析只含 466 次篮子触发。
  - `vol_mult`：触发日成交量 / 前 20 个交易日均量（面板 `volume` 列）；触发日前不足 20 个交易日时为 null（12 次触发）。
- 分组方法：每个特征 × 每个窗口单独分组。分位数在**该特征非空且该窗口超额非空**的触发上计算；样本 ≥30 时用三分位（low/mid/high tertile），否则按中位数分高/低两组。**n<5 的组只报告数字并标注“样本不足、不下结论”**（本次所有组 n 均 ≥137，未触发该规则）。
- 每组每窗口报告：`n`、平均超额 `mean_excess_pct`、超额胜率 `win_rate_pct`（超额 >0 的占比）；同时报告全部触发的基线（baseline_all）。**只报告，不推荐。**
- `s2_features.csv`：逐触发明细，列 `trigger_date, theme_code, ret_2d_pct, n_members, vol_mult, excess2, excess3, excess5`，共 1,582 行。
- `s2_strength.csv`：每行一个特征 × 窗口 × 组（含基线行），共 36 行。
- 已知局限：
  - `n_members` 只有 4 个取值（3/4/5/9），三分位实际等同于按篮子身份分组（low=BSKT-RARE 174 次；mid=BSKT-QUANTUM+BSKT-SPACE 155 次；high=BSKT-CRYPTO 137 次），组间差异是篮子层面的差异，不能解读为“成分股数越多/越少越强”的干净效应。
  - `vol_mult` 用篮子聚合量与 ETF 成交量混在一起分组，篮子量与 ETF 量的经济含义不同，分组结果须按 kind 分开看才有意义（本表未拆分）。
  - 3 次最新触发（2026-11-24 XBI、2026-11-27 TAN/URA）尚待评分：`excess5` 为空，`excess3` 其中 2 次为空；各窗口统计按该窗口非空值计算，基线 n 因窗口而异（excess2：1,578–1,582；excess5：1,567–1,575，取决于特征缺失）。

## s5_history — 板块历史表现和股性

- 来源：面板 `close` 序列；每个题材两个窗口：`full`（自该题材 `start_date` 至面板最新日 20261201）与 `5y`（最近 5 年，即日期 ≥ 2021-12-01 的交易日）。
- `ann_ret_pct`：CAGR，`(末日收盘/首日收盘)^(365.25/首末日历天数) − 1`。
- `ann_vol_pct`：日收益标准差（样本标准差，ddof=1）× √252。
- `max_dd_pct`：收盘价相对历史最高点的最大回撤（负值，如 −45.30 表示最大跌 45.30%）。
- `up_day_pct`：日收益 >0 的交易日占比。
- `beta_vs_spy`：日收益对 SPY 日收益的 OLS 回归斜率（cov/var），按共同交易日对齐；SPY 用 `~/workspace/stock-data/US-30years/indices_etfs/data/SPY/year=YYYY.csv` 的 `adjClose` 日收益。**SPY 本地文件只到 2026-11-20，beta 窗口实际截至该日**（面板多出的 2026-11-23–12-01 共 7 个交易日未计入 beta，但计入其余指标）。
- `avg_turnover_pct`：恒为 null。**无免费股本来源，不编造**（ETF 份额 / 篮子成分总股本均无免费时点数据）。
- `n_days`：该窗口内面板交易日行数。
- 字段：`theme_code, theme_name, window, ann_ret_pct, ann_vol_pct, max_dd_pct, up_day_pct, beta_vs_spy, avg_turnover_pct, n_days`；共 72 行（36 题材 × 2 窗口）。

## s6_elasticity — 题材历史弹性、超额和胜率

- 直接汇总 `scoreboard/outcomes.csv`，**绝不重算口径**：按题材分组，对 `fwd5, excess2, excess3, excess5` 取均值，胜率 = 超额 >0 的占比。
- `n_scored`：该题材在 outcomes.csv 中的行数（合计 1,582）。各窗口均值/胜率按该窗口非空值计算：`excess5` 有 3 行缺失（2026-11-24 XBI、2026-11-27 TAN/URA），`excess3` 有 2 行缺失；其余窗口全量。
- `beta_vs_spy`：**直接引用 s5 的 full 窗口值（同一数字，不另算）**。与 s5 的 `beta_vs_spy`（full）逐题材一致，可交叉核对。
- 字段：`theme_code, theme_name, n_scored, mean_fwd5_pct, mean_excess2_pct, mean_excess3_pct, mean_excess5_pct, win_excess2_pct, win_excess3_pct, win_excess5_pct, beta_vs_spy`；共 36 行，按 `mean_excess5_pct` 从高到低排。
- 已知局限：`n_scored` 小的题材（如 XLP 6 次、XLV/HACK 各 9 次）均值与胜率抽样误差大，不宜与大样本题材直接比高低；胜率未做显著性检验。

## 通用规则

- n<5 的组写“样本不足、不下结论”（s2 的 `note` 字段；本次 s2 各组 n≥137、s6 最小 n=6，均未触发）。
- 百分比均为小数点后两位；beta 保留两位小数。
- 计算脚本：`/tmp/compute_sections.py`（一次性脚本，不在工作区留存；复现时按本文件口径重跑即可）。
