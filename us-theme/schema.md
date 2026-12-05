# 美股题材记分板数据包 · schema.md

版本：v1.0.0（2026-12-03）。数据包版本与 manifest.json 一致；口径变更时升 major/minor
并在此记录。

## 总则

- **触发定义（定义 B）**：题材单日收盘涨幅 ≥ +5%，且同一题材此前
  10 个交易日内无同定义触发（静默期）。静默期按该题材自身交易日序列的
  bar 序号差计算（`bar_i - last_trigger_bar > 10`），与 A 股记分板
  panel_math.py 的口径完全一致（公式一字不改，只换数据源）。
- **时间戳**：所有日期为交易日，格式 `YYYYMMDD`（面板与触发文件）；
  月度小结与 manifest 用 `YYYY-MM-DD`。时区：北京时间（CST）。
  注意：每日 21:45（北京时间）运行时，美股最新收盘是当天早上北京时间
  收的那个交易日（例如 12 月 3 日 21:45 对应 12 月 2 日美股收盘），
  记那个交易日的触发。
- **单位**：收益类字段单位为 %（百分比，如 5.64 表示 +5.64%）；
  `volume` 单位为股（篮子为成分股成交量之和，见下）。
- **价格口径**：收盘价一律用 **adjClose（总回报口径，拆股+分红复权）**，
  与美股 30 年数据集的 adjClose 一致；ETF/SPDR 亦用 Yahoo adjClose。
- **Point-in-time 铁律**：触发只用截至当日收盘已公开的数据；前瞻窗口
  未到期留空，绝不用未来数据提前填。
- **更新频率**：每日 21:45（北京时间）由 scoreboard_daily_us.py
  全量刷新；月度小结每月初生成；静态页与 GitHub 推送随每日运行自动进行。

## 题材宇宙（37 个题材，见 theme_library.csv）

| 组 | 题材 | 来源 |
|---|---|---|
| (a) 主题/行业 ETF 代理（21 只） | QTUM、REMX、BLOK、UFO、ARKX、XBI、SMH、TAN、LIT、URA、HACK、ICLN、ARKK、XOP、GDX、KRE、XRT、IYT、BOTZ、ARKG、XME | Yahoo v8 chart API（`scripts/fetch_theme_etfs.py`，period1/period2 日线；注意 range=max 会静默返回月线，已验证并规避） |
| (b) 垃圾动量篮子（4 只） | BSKT-QUANTUM、BSKT-RARE、BSKT-CRYPTO、BSKT-SPACE | 平行研究 us-junk-momentum 的管道（见下） |
| (c) 行业 SPDR 基准对照（11 只） | XLB、XLC、XLE、XLF、XLI、XLK、XLP、XLRE、XLU、XLV、XLY | `indices_etfs/data/` 本地文件（截至 2026-11-20）+ Yahoo 拼接尾巴 |

- **纳入标准（ETF）**：近 60 个交易日均成交量 ≥ 10 万股（实际最低为
  LIT 19.3 万股），且有 ≥ 5 年价格历史（最短为 ARKX，2021-03 起约 5.7 年）。
  每只 ETF 的起始日（首根 Yahoo 日线）与纳入理由写在 theme_library.csv。
- **(b) 篮子构建**：等权、每日再平衡、成分按上市/首现日 point-in-time
  进入（去 SPAC 壳历史），篮子读数须当天 ≥ 2 只成分有收益，水平指数化为
  首读日前收盘 = 100（level = 100 × cumprod）。构建逻辑**直接复用**
  平行研究 `~/workspace/research_notes/us-junk-momentum-20261203/` 的
  `scripts/build_baskets.py`（本项目 `scripts/build_panel_us.py` 运行时
  调起它，消费其 `basket_levels.csv`；不另造一套）。成分表见本项目
  `baskets.csv`，与平行研究的成分表**唯一一处调整**：稀土篮子**不含 REMX**
  （REMX 是 ETF，留在 (a) 做代理；篮子只用个股 MP/UUUU/LYSCF）。
  本项目稀土篮子用同一管道的 `member_returns.csv` 按同一规则重算
  （聚合代码用量子篮子对照验证，与管道发布的量子水平中位差异 < 0.01%）。
  平行研究的排除项（MCP 退市无数据、CORZ 破产断点、QTUM/ARKX 为 ETF）
  同样适用于本项目，见平行研究 report.md 第 1 节。
- **(c) SPDR 拼接**：本地文件与 Yahoo adjClose 在最近 20 个共同交易日的
  比率中位数须在 [0.995, 1.005] 内且最大偏离 < 0.5%，否则拒绝拼接。
  2026-12-03 实测 11 只全部为 1.00000（本地文件本身即 Yahoo 口径），
  尾巴直接拼接，无需重缩放。篮子个股的 Yahoo 尾巴（数据集截至 2026-12-01
  之后）用同一规则检验（最近 60 日，中位数 1.00000，最大偏离 0.085%）。
- **分组**：四个垃圾篮子归为**同一组“垃圾动量”**（见 theme_groups.csv），
  不是四个独立组——平行研究结论：四篮子是同一个风险偏好因子的四种表达
  （见“垃圾篮子研究结论”一节），分组与解读都按此处理。

## 垃圾篮子研究结论（引用自平行研究 report.md，2026-12-03，数据截至 2026-12-01）

1. **四篮子同涨同跌，是风险偏好温度计，不是四个独立题材。**
   两两日收益相关 0.39–0.51；对 QQQ 的 beta 0.79–1.60、对 BTC 的 beta
   0.12–0.85（加密 0.85）、对 VIX 变化 −0.33–−0.46；对 10 年美债收益率
   变化的相关 ≈ 0（−0.03–−0.04）。QQQ+BTC+VIX+美债四因子只能解释
   21%–53% 的日波动。
2. **领涨—补涨不存在，是同时共振。** 共同窗口 2021-10-04–2026-12-01
   （1,296 日），一个篮子启动后其他篮子 7 天内启动的概率（13%–29%）
   不高于随机日基准（15%–33%）；24 组方向检验 bootstrap p 值全部 > 0.09。
   不要用一个篮子的启动去等另一个篮子的补涨。
3. **11 月从低点反弹不存在，反而是反的。** 10 月末处于 52 周低点附近
   （10% 以内）的 9 个篮子-年份，11 月平均 −6.7%（中位数 −9.0%，仅 2/9
   上涨），11–12 月平均 −9.1%。所谓“量子 11 月很强”是 2024 年 11 月
   +259.8% 一个离群值驱动（去掉后其余 5 个 11 月均值 −6.9%）。
4. **大涨基本不是平空推动**（能验证的 4 起 2026 年事件里空头不降反升或
   有升有降；10 起事件中 6 起无法验证，空头历史只从 2025-12-15 起）。
5. **大涨日成交量并不爆炸**（启动日成交量中位数仅为 30 日中位数的
   1.16–1.22 倍）；**温度计本身没有择时信号**（“升温”后 5 日/20 日收益
   与全部交易日无实质差异）；**等权篮子会被单只小票劫持**
   （如航天 2023-02-16 +48.3% 是 LUNR 上市次日 +251.4%）。
6. **当前状态（2026-12-01）：四篮子刚从高点深跌后反弹，温度计正处“强升温”**
   （5 日合成 +14.9%、宽度 4/4，高于 p90 阈值 +11.9%）；各自自近期高点
   下跌 −53% 至 −75%。这是一次深跌后的反弹，不是新高突破。
7. **样本很小，一切结论都是弱结论**（量子/航天篮子只有 5 年历史；
   11 月样本每篮子 5–17 个；低点 11 月只有 9 个篮子-年份）。

## 回填范围

- triggers.csv / outcomes.csv 的历史部分由面板全量重算，共 **1,606 次**（含 2026-12-04 回填的 PQC 篮子 24 次），
  覆盖 **1999-03-10–2026-11-27**。面板数据覆盖自 **1998-12-22**
  （SPDR 起始日），但首个满足“+5% + 静默期”的 B 触发出现在 1999-03-10。
- 回填时逐行用面板重算（rank_all、quiet_days、全部前瞻窗口），并用第二套
  独立实现（backfill_us.py 内 verify_independent，字典口径、不共享代码）
  交叉校验：**0 处不一致**。
- **历史特征字段全部留空**：volume、leader、has_real_catalyst、
  catalyst_source 在 2026-12-03 之前的触发上一律为空。原因是当时没有这些
  字段的 point-in-time 快照，绝不能从今日榜单倒填。特征字段自
  **2026-12-03** 起由每日脚本记录。其中 volume 虽可从面板回算，但为与
  其它特征保持同一口径（“自 2026-12-03 起”），历史行同样留空。
- **触发数与平行研究 Q1 的差异说明**：平行研究 report.md 第 4 节 Q1
  的启动数（共同窗口：量子 82、稀土 40、加密 85、航天 69）与本记分板
  同窗口触发数（量子 81、稀土 47、加密 84、航天 66）不完全一致，原因是
  **静默期口径不同**：Q1 用日历日（启动间隔 > 14 日历日），记分板用
  A 股 panel_math 口径（同一题材自身 bar 序号差 > 10）。篮子水平/收益
  本身是同一套数据（量子/加密/航天水平差异 0.0000%）；稀土的差异另因
  REMX 是否在篮内。引用触发数时须注明口径。

## 后量子硬件篮子 BSKT-PQC-HW（2026-12-04 新增）

等权 7 只：LSCC、RMBS、MCHP、NXPI、STM、IFNNY（英飞凌 ADR）、LAES，
每日再平衡；当日 ≥ 2 只成分有收益才有读数；成交量 = 当日有收益成分的
成交量之和。全部成分统一于 **2023-07-12** 进入（RMBS Quantum Safe
信任根发布日，本组最早的具名 PQC 硬件产品），首个读数 2023-07-13，
水平 100 起步（level = 100 × cumprod）。**不要用上市日进入**，否则会把
1990 年代半导体篮子冒充成 PQC 篮子、产生几十个假历史触发。

- 来源：LSCC/RMBS/MCHP/NXPI/STM 走美股 30 年数据集 + Yahoo 拼接尾巴；
  IFNNY、LAES 走 Yahoo only。聚合在 `scripts/build_panel_us.py` 的
  `aggregate_pqc()` 里实现，**不复用垃圾篮子管道**；成员日收益写
  `data/pqc_member_returns.csv`（与平行研究的 member_returns.csv 同格式），
  供每日脚本取领涨股。
- 排除：ARQQ 不进（软件/平台，不算硬件）；QSE 不进（美股 QSE 是一只 ETF，
  真正的 Quantum Secure Encryption 在加拿大 CSE 上市，代码陷阱）；韩国票不进。
- 拼接注意：MCHP 的数据集/Yahoo 比率中位数 1.00827（Tiingo 与 Yahoo 股息
  调整口径差，25 年稳定，近 60 日最大偏离 0.008%），尾巴按该比率重缩放；
  拼接校验只要求比率稳定（最大偏离 < 0.5%），不再要求中位数贴近 1.0。
- LAES 劫持风险：LAES 市值小、波动极大，2026-11-25 $1.07 → 2026-12-03
  $3.78（+252.8%），等权篮子里一只票就能拉动全篮子：2026-11-25→12-03
  五个交易日篮子 +42.36%，去 LAES 后只有 +20.09%。看篮子必须同时看去 LAES 版。
- 2026-12-03 单日 +10.91% **未触发**：上次触发是 2026-11-27（+7.65%），
  12-03 距其仅 4 个交易日，在 10 日静默期内。回填的 PQC 触发共 24 次
  （2023-11-14–2026-11-27），特征字段全部留空（按回填口径，不倒填）。
- 垃圾篮子计数校验：build_panel_us.py 不再硬编码垃圾篮子读数
  （2026-12-03 21:45 每日运行曾因此失败——篮子已推进到 2026-12-02，
  校验仍要求 2026-12-01 的 frozen 读数）；现只校验首读日 + 读数不倒退，
  真正的正确性护栏是量子篮子聚合校验（与平行研究水平中位差 < 0.01%）。

## triggers.csv（1,606 行，1 行 = 1 次触发）

| 字段 | 定义 / 口径 | 来源 | 更新 |
|---|---|---|---|
| trigger_date | 触发日（交易日），YYYYMMDD | 面板 | 每日追加 |
| theme_code | 题材代码（ETF/SPDR 代码或 BSKT-*） | 面板 | — |
| theme_name | 题材名称 | 面板 name 列 | — |
| group | 所属题材组（17 组之一，见 theme_groups.csv） | theme_groups.csv | 分组变更时同步 |
| ret_1d | 当日涨幅，% = 当日收盘 / 上一交易日收盘 − 1 | 面板重算（adjClose） | — |
| rank_all | 当日涨幅在全部题材中的排名，1 = 当日最大涨幅；并列按“严格大于该涨幅的题材数 + 1”（competition 排名） | 面板重算 | — |
| is_broad_day | 普涨日标志：当日 B 触发数达到阈值为 1，否则 0。阈值 2026-12-04 起为 ≥ 10（题材总数 37 的 25%），此前为 ≥ 9（36 个题材的 25%）；历史行不重写 | 当日触发计数 | — |
| quiet_days | 距同一题材上次 B 触发的交易日数（bar 序号差）；该题材史上首次触发为空 | 面板 + 触发历史 | — |
| volume | 当日成交量，股；篮子为当日有收益的成分股成交量之和 | 面板 volume 列 | 自 2026-12-03 起（历史留空，见上） |
| leader | 当日领涨股（仅篮子：当日收益最高的成分股代码；ETF/SPDR 为空） | 垃圾篮子用平行研究的 member_returns.csv；PQC 硬件篮子用本项目 data/pqc_member_returns.csv | 自 2026-12-03 起；缺失留空 |
| has_real_catalyst | 有无真实催化：1 = 当日美股题材总结提及该题材关键词；0 = 题材总结存在但未提及；空 = 当日题材总结文件缺失 | ~/workspace/news/美股/YYYY-MM-DD.md（关键词匹配，非人工判断；关键词见 theme_library.csv） | 自 2026-12-03 起 |
| catalyst_source | 催化来源，如 `news/美股/2026-12-03.md`；无则空 | 同上 | 同上 |

**普涨日口径说明**：2026-12-04 起阈值为当日触发数 ≥ 10（37 个题材的 25%，
因 2026-12-04 新增后量子硬件篮子 BSKT-PQC-HW，宇宙 36 → 37）；此前阈值
为 ≥ 9（36 个题材的 25%），历史普涨日标志不重写。早期年份同时存在的题材
较少（如 1999 年只有 9 只 SPDR），9 次触发在当时相当于全宇宙普涨；历史
普涨日共 20 天（见 backfill 日志），引用早期普涨日时须注明当时宇宙规模。

## outcomes.csv（1,606 行，与 triggers.csv 按 (trigger_date, theme_code) 1:1 对应）

| 字段 | 定义 / 口径 | 来源 |
|---|---|---|
| trigger_date / theme_code | 与 triggers.csv 相同的键 | — |
| fwd2 / fwd3 / fwd5 | 触发后第 2 / 3 / 5 个交易日收盘价相对触发日收盘价的涨幅，% | 面板重算；窗口未到期留空 |
| above_close_2 / 3 / 5 | 对应窗口收盘价是否高于触发日收盘价：1 = 是，0 = 否；窗口未到期留空 | 面板重算 |
| bench2 / 3 / 5 | 基准收益，%：当日全部题材日收益横截面中位数，按日复利到窗口末（∏(1+中位数) − 1），与 A 股记分板口径一致。注意：早期年份横截面成分少（1999 年仅 9 只 SPDR），中位数基准随宇宙扩大而变化 | 面板重算 |
| excess2 / 3 / 5 | 超额 = fwd − bench，百分点 | 面板重算 |
| persist_days | 触发后 5 个交易日内收盘价高于触发日收盘价的天数（0–5） | 面板重算 |
| persist_avail | persist_days 的可用天数：min(5, 触发日后剩余交易日数)。=5 表示窗口完整；<5 表示窗口未到期 | 面板重算 |

已评分定义：fwd5 非空的行视为 5 日窗口已评分。截至 2026-12-01，
已评分 1,579 行，待评分 3 行（2026-11-24 XBI、2026-11-27 TAN、2026-11-27 URA，
5 日窗口在 12 月初到期，待每日评分补记）。

## theme_library.csv（36 行）

题材库：每行一个题材，含代码、名称、种类（etf_proxy / junk_basket /
theme_basket / benchmark_spdr）、所属组、来源、起始日（面板首根 bar）、
纳入理由、篮子成分（含纳入日）、催化关键词。
kind=theme_basket 目前只有 BSKT-PQC-HW 一只（后量子硬件篮子，见下节）；
它与 junk_basket 走同样的篮子处理分支（成员表、领涨股、空头），但不属于
“垃圾动量”组，不计入 s10 温度计。

## theme_groups.csv（37 行）

37 个题材归并为 18 个组的映射表：theme_code、theme_name、group。
四个垃圾篮子同属“垃圾动量”组（按平行研究结论，它们是同一风险偏好因子，
不是四个独立题材）；11 只 SPDR 同属“基准对照”组；BSKT-PQC-HW 自成
“后量子硬件”组。

## baskets.csv（28 行）

篮子成分表：ticker、basket、inclusion_date、source、note。
21 行垃圾篮子 + 7 行 PQC 硬件篮子（basket=pqc_hw）。
与平行研究的 baskets.csv 唯一一处调整：稀土篮子不含 REMX（见上）。
平行研究的排除项（MCP、CORZ、QTUM、ARKX）未列入本表，理由见平行研究
report.md 第 1 节。

## monthly/*.md（月度小结）

每月初生成上月小结，文件名 `YYYY-MM.md`。内容：当月触发总数、已评分
数、2/3/5 日平均收益与胜率、persist_days 均值；特征对照表——第 2 日
跟涨与否、成交量分位、有无真实催化、所属组、普涨日与否、
当日排名前 25 与否——每组给 n、超额胜率（excess5 > 0 占比）、平均
超额。组样本 n < 5 时写“样本不足、不下结论”。只做记录和评分，
不给买卖建议。历史月份的成交量/催化两组因特征留空而写“无数据”。
美股无涨停/主力净流入的对应字段，本记分板不设这两项。

## manifest.json

文件清单：每个文件的文件名、数据行数（CSV 去表头）、字节数、sha256；
数据截至日 data_asof（triggers.csv 最大 trigger_date）、面板截至日
panel_asof（面板最大日期）、面板行数、题材数、版本号。
版本规则：v1.0.0 起；触发/结果内容变化时 patch +1；口径或字段变更时
major/minor 手动升级并在此文件记录。

- **v1.1.0（2026-12-04）**：新增后量子硬件篮子 BSKT-PQC-HW（宇宙 36 → 37
  个题材，18 组；kind 新增 theme_basket）；普涨日阈值 9 → 10（2026-12-04 起，
  历史行不重写）；triggers/outcomes 各 +24 行（PQC 回填，2023-11-14–2026-11-27）。
  refresh 脚本自动 bump 只到 v1.0.1，minor 位由本次手动升到 v1.1.0。

## panel_pointer.md / fetch_theme_etfs.py / build_panel_us.py

面板 data/theme_panel.csv 共 162,528 行（37 个题材，截至 2026-12-03；
行数每日增长，以 manifest.json 的 panel_rows 为准），超过约 15 万行
的全文收录上限，不随包复制。panel_pointer.md 给出面板路径、行数、
截至日；两份脚本是面板的完整复现路径（Yahoo 拉日线 →
平行研究管道建垃圾篮子 + build_panel_us.py 内建 PQC 篮子 →
SPDR 本地文件 + Yahoo 拼接 → 写面板）。
注意：Yahoo 须用 period1/period2 拉日线，range=max 会静默返回月线；
增量更新时只追加新发布的收盘 bar，Yahoo 未发布的最新收盘不算缺失，
下次运行自动补上。

## scoreboard/space_data.json（不在本包内，在 scoreboard/ 目录）

供静态页生成器（scoreboard/scripts/generate_static_page.py）与备份
Muse 空间读取的紧凑 JSON：最新触发（按涨幅前 10）、最近 30 天
评分统计、最新月度小结摘要、数据截至日、普涨日列表。每次每日脚本
运行后刷新。

## public/（静态页，GitHub Pages 待提交内容）

generate_static_page.py 每次运行后把 index.html 与数据文件
（triggers.csv、outcomes.csv、theme_library.csv、theme_groups.csv、
baskets.csv、schema.md、README_FOR_OTHER_LLMS.md、panel_pointer.md、
manifest.json、space_data.json、monthly/*.md）同步到 public/；
push_to_github.sh 把 public/ 推到 GitHub 仓库（默认子目录 us-theme），
GitHub Pages 自动 serving，全程无需 qu 点批准。Muse 空间只做备份，
更新需 qu 点批准（见 scoreboard/CRON_BODY.md）。

## 美股 `data_package/schema.md` 追加

### v2 变更（2026-12-05）
- triggers.csv 新增 `recorded_at`、`detect_lag_sessions`（含义同 A股）；账本更新方式同 A股。
- 普涨日阈值改为按题材数自动计算：ceil(25% × 题材数)（37 → 10）；12-04 前的历史行仍按 9，不改写。
- manifest / space_data：`data_asof` = `panel_asof`，新增 `last_trigger_date`。
- s1：`triggered` 只认账本；新增 `ge5_raw`、`stale`（该题材当日无新 bar，不参与排名）、`last_bar`。
- s4 空头：股数来自 FINRA 官方合并空头数据（`sections/raw/finra_short_interest.csv`，全部上市地，含 NYSE Arca ETF、OTC）；结算日从数据读取；空头占比 = 空头股数 / `sections/raw/float_shares.csv` 的分母（带快照日期，每月刷新），无分母的题材只报股数；“1 个月前”= 往前数第 2 个结算期，分母仍用当前值。
- 美股面板更新按美股交易日判断：北京时间周六晚即可入账周五收盘。
