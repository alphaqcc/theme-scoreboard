# 面板指针（ths_concept_panel.csv 不随包复制）

## 面板位置与规模

- 工作区路径：`~/workspace/research_notes/theme-persistence-backtest-20261202/data_ths/ths_concept_panel.csv`
- Mac 同步副本路径：`/Users/neo/Documents/` 下对应项目目录（以 qu 的同步为准）
- 规模：700,743 行，约 64MB；385 个同花顺概念
- 列：`date,bk_code,name,open,high,low,close,volume,amount`
- 日期格式：`YYYYMMDD`；截至日：**2026-12-02**（见 manifest.json 的 `panel_asof`，
  以 manifest 为准，不要用本文件的日期代替）
- 行数校验：同一 `(bk_code, date)` 无重复

## 如何复现面板

包内附两份脚本（与项目目录同名文件内容一致）：

1. `download_ths_years.py`：按 `data_ths/ths_concept_map.csv` 批量下载
   同花顺概念 yearly `.js` 到 `data_ths/raw_years/bk_<code>_<YYYY>.js`
   （含 `last.js`）。源：`https://d.10jqka.com.cn/v6/line/bk_<code>/01/<YYYY>.js`。
2. `parse_ths_panel.py`：把 `raw_years/` 解析成面板，按 `(bk_code, date)` 去重，
   校验 high/low 与 open/close 的一致性，输出 `ths_concept_panel.csv`。

> **增量更新注意**：当年文件 + `last.js` 每天都会变，必须**强制重下**
> （先删再下），不能只跳过已存在文件。记分板每日脚本
> `scoreboard/scripts/update_panel_daily.py` 就是这么做的，
> 并校验行数不减少、无重复键、最大日期 = 当日，失败则恢复备份并报错。

## 面板之外的数据来源

- 触发与前瞻收益：全部由面板重算（见 schema.md），不依赖其他行情源。
- 特征字段（涨停家数、主力净流入、领涨股）：每日 21:30 归档任务的
  同花顺概念资金榜快照（项目目录 `archive/YYYY-MM-DD/`），非面板字段。
- 真实催化：当日 `~/workspace/news/A股/YYYY-MM-DD.md` 题材总结的关键词匹配。
