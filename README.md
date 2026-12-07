# 每日情报汇总 · new-hub

把两条每日链路的结果汇总成一页看板，自动更新。

**站点**：https://lyt3905.github.io/new-hub/

## 数据来源

| 卡片 | 上游任务 | 时间 | 明细站 |
|---|---|---|---|
| 手办 / 可动人偶情报 | 微博关注流抓取 | 每日 09:00 | https://lyt3905.github.io/figure-intel/ |
| 速卖通选品扫描 | AliExpressMonitor | 每日 09:00 | https://lyt3905.github.io/aliexpress-scan-intel/ |

汇总任务每日 10:40 运行，只读两侧结果、渲染本页，不重跑上游。

## 页面

- `index.html` — 今天（最新一期）
- `YYYY-MM-DD.html` — 每日一期，可前后翻页
- `archive.html` — 历史归档（只列有数据的日子）

徽标含义：`✅ 已发布` 正常；`⏳ 今日待更新` 今天上游还没跑完；`— 当日无数据` 历史日该侧没产出。

## 说明

- 图片不落本仓：手办缩略图直链 `figure-intel` 的 `media/thumb/`，速卖通直链其图床。
- 生成脚本：`~/.dsh/skills/daily-intel-hub/scripts/build_hub.py`（幂等，内容没变不提交）。
- 本仓由脚本自动提交，手改会被下次运行覆盖。
