# TrendRadarpoi

个人情报助手：聚合热点、RSS、AI 与安全资讯，将来源证据归并为 Story，保留本地历史与 HTML 报告，通过 Lark 接收新增情报并进行文本、图片问答。

[English](README-EN.md) · [文档导航](docs/README.md) · [当前交接](docs/handoff/current.md) · [工作区边界](WORKSPACE.md) · [部署手册](docs/deployment.md)

[配置与关键词规则](docs/configuration.md) · [MCP 客户端配置](docs/mcp-setup.md)（均为中英对照）

## 数据与运行入口

`SourceAdapter -> ContentItem -> Deduplicate -> Story -> Lark`

统一数据存放在 `output/intelligence.db`；兼容数据库 `output/news/`、`output/rss/`、`output/ai_frontier.db` 继续供报告与 MCP 使用。启动不自动导入历史数据，正式部署使用新库，不复制 Windows UAT 数据。

```bash
python -m pip install -r requirements.lock
python -m trendradar                           # 默认全范围（可选 --scope general|security|hotboard|rss）
python -m trendradar.ai_frontier
python -m mcp_server.server --transport stdio
python -m trendradar.integrations.lark --check
```

支持 Python 3.10+；Linux VPS 使用 Python 3.12 独立虚拟环境。采集与报告可以独立运行，Lark 默认关闭。生产数据库必须显式迁移，具体步骤见部署手册。

## 模型与翻译

仅使用环境变量 `GEMINI_API_KEY`。推理默认顺序为：

1. `gemini-3.8-flash`
2. `gemini-3.5-flash-lite`
3. `gemini-3.1-flash-lite`

`GEMINI_MODELS` 接受逗号分隔列表，优先于旧 `GEMINI_MODEL` 和 YAML 配置。每个候选每次请求最多尝试一次，总计最多三次；模型错误触发即时切换与默认 60 秒冷却。全部不可用时返回确定性本地证据。共享鉴权错误不会轮换模型。

翻译使用独立的固定路由：先 `gemini-3.1-flash-lite`，失败或冷却时再试一次 `gemini-3.5-flash-lite`，共用 API key；不继承 `GEMINI_MODELS` 推理列表，也不调用匿名翻译服务。两者都失败时保留原文，不回退 Gemma。记录中的 `model` 字段标识翻译路由（主模型名），不区分实际应答模型。

主采集和 AI Frontier 在发布 Story 前完成规范标题翻译并保存结果，报告复用同一译文；原始来源证据与已保存的投递内容保持不变。详见[翻译与发布契约](docs/intelligence.md#title-translation-before-publication)。

## Lark

凭据和授权身份使用 [.env.example](.env.example) 中的 `LARK_*`，不得写入 YAML 或 Git。支持授权单聊、群聊 @、图片与图文；已送达的重复事件不会再次回复。

正式配置选择 `LARK_DELIVERY_MODE=instant`，不启用定时日报。Scheduler 模板周期为 60 秒，2026-11-10 验收主机的既有 drop-in 为 5 分钟；现场以实际 timer 为准。每批最多 20 条，剩余条目留在持久化队列。更新、重复采集与重启不重新推送已登记 Story；失败重试复用保存内容与分片进度。采集器自身不发送通知，维护期间停止投递。

即时消息使用紧凑富文本：显示本批新增数量、来源分组和编号标题，点击标题打开原文。每条 Story 展示一个来源入口；详细摘要、评分和其他证据保留在报告中。长消息按完整条目分片，已保存的旧版文本消息仍按原内容重试。

## 部署与备份

使用 `deploy/` 下的 systemd 服务和固定安装入口，保留 `PrivateTmp`、`ProtectHome`、维护 guard 与事务日志。初始共享预算为 512M 内存软限、768M 硬限、50% CPU；主采集（`--scope general`）、AI Frontier 与独立 4 小时安全采集（`--scope security`）通过 `collector.lock` 串行执行。

每小时生成 SQLite 一致性快照，覆盖统一库、AI Frontier 与 news/RSS 日期库，保留 24 小时、7 日和 4 周快照。当前部署选择 `TRENDRADAR_OFFSITE_ENABLED=false`；本机备份不构成异地备份验收。GitHub 采集工作流仅手动运行，生产采集由 VPS timers 承担。

## 验证与状态

```bash
python -m pytest tests -q
python -m ruff check <changed-python-paths>
python -m trendradar.ops health --readiness --json
```

2026-11-26 已通过[受控流程](https://github.com/senzawapoi/TrendRadarpoi/actions/runs/45834340867)与官方恢复控制器切换至 `p7-20261126-6c84d83`（`6c84d83`）。截至 2026-11-27T07:41Z 连续 17.32 小时实测：18 轮主采集 `general` 中位 `166.46s`（单次聚类 `3,439–3,729` 条候选）、9 轮 AI Frontier 中位 `54.54s`（零撞锁跳过）、5 轮安全采集中位 `40.38s`、29 批即时推送全部一次成功；单核 CPU 占空比由 `28.95%` 降至 `5.49%`，在宿主机既有 `736M/896M` slice drop-in 下 `PSI>=10%` 降至 `0.10%`、主缺页率下降 `99.90%`，严格就绪检查 `healthy`（6 路受管定时器激活）。2026-11-10 首批真实收件确认保留于 [CPU 修复与验收](docs/cpu-performance-fix-20261110.md)。

Phase 7 仍在进行：48 小时连续观察全量数据复核（已核验前 17.32 小时，2026-11-28 后完整记录待审计）、宿主机本地覆盖对齐（`736M/896M` drop-in 与 `worker.env` Lark 对话模型覆写）、精确版本 quote/tool 真机 UAT 及异地备份/恢复演练分别保持开放（`TRENDRADAR_COLLECTOR_WAIT_SECONDS=0`）。接续以[当前交接](docs/handoff/current.md)为准；[07-06 计划](.planning/phases/07-deployment/07-06-PLAN.md)和带日期的历史记录保留原验收范围。

## 来源与许可证

本项目基于 [sansan0/TrendRadar](https://github.com/sansan0/TrendRadar)，按 [GPL-3.0](LICENSE) 分发。AI Frontier 的部分默认 Podcast、Blog 和 X 信息源参考 [follow-builders](https://github.com/zarazhangrui/follow-builders)。
