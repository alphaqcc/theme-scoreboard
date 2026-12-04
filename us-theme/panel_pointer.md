# 面板指针（theme_panel.csv 不随包复制）

## 面板位置与规模

- 工作区路径：`~/workspace/research_notes/us-theme-scoreboard-20261203/data/theme_panel.csv`
- 规模：162,528 行，37 个美股题材（截至 2026-12-03；行数每日增长，以 manifest.json 为准）
- 列：`theme_code,date,close,volume,name`
- 日期格式：`YYYYMMDD`；截至日：**20261203**（见 manifest.json 的 `panel_asof`，
  以 manifest 为准，不要用本文件的日期代替）
- 行数校验：同一 `(theme_code, date)` 无重复
- close 口径：adjClose（总回报口径）；篮子的 close 为篮子水平（首读日前收盘 = 100）

## 如何复现面板

包内附两份脚本（与项目目录同名文件内容一致）：

1. `fetch_theme_etfs.py`：用 Yahoo v8 chart API 拉 60 只票的日线
   （21 只主题 ETF + 11 只 SPDR + 21 只垃圾篮子成分 + 7 只 PQC 硬件篮子成分）到 `data_yahoo/<T>.csv`
   （另存 `<T>_raw.json` 原始返回备查）。源：
   `https://query1.finance.yahoo.com/v8/finance/chart/<T>?period1=…&period2=…&interval=1d`。
   **必须用 period1/period2**：`range=max` 会静默返回月线（2026-12-03 实测）。
2. `build_panel_us.py`：组装面板——ETF 直接用 Yahoo adjClose；
   垃圾篮子调起平行研究 `~/workspace/research_notes/us-junk-momentum-20261203/
   scripts/build_baskets.py` 消费其 `basket_levels.csv`（稀土篮子去 REMX 后
   用其 `member_returns.csv` 按同一规则重算）；PQC 硬件篮子在
   `build_panel_us.py` 内用同一聚合规则自建（不走垃圾管道，成员日收益写
   `data/pqc_member_returns.csv`）；SPDR 用
   `indices_etfs/data/` 本地文件 + Yahoo 拼接尾巴（比率检验见 schema.md）。

> **增量更新注意**：Yahoo 只在收盘后一段时间才发布最新收盘价
> （2026-12-03 早上查时 12-02 收盘尚未发布）；每日脚本
> `scoreboard/scripts/update_panel_daily_us.py` 只追加 Yahoo 已发布的 bar，
> 未发布的收盘不算缺失，下次运行自动补上。篮子成分的 Yahoo 补数同时
> 合并进平行研究的 `data_yahoo/`（LYSCF/SPCE/REMX 三只），否则篮子会
> 停在数据集的截至日。

## 面板之外的数据来源

- 触发与前瞻收益：全部由面板重算（见 schema.md），不依赖其他行情源。
- 领涨股（篮子）：垃圾篮子用平行研究的 `member_returns.csv`，PQC 硬件篮子用
  本项目 `data/pqc_member_returns.csv`（当日收益最高的成分）。
- 真实催化：当日 `~/workspace/news/美股/YYYY-MM-DD.md` 题材总结的关键词匹配
  （关键词见 theme_library.csv）。
