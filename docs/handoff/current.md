# 当前交接（Authoritative Project Handover）

更新：2027-01-01（UTC `07:07` / Asia/Shanghai `15:07`，在 `p7-20261126-6c84d83` 2026-11-27 17.32h 资源复核基础上，完成 2027-01-01 宿主机 `/etc/trendradar/worker.env` Lark 对话模型切至 `gemini-3.5-flash-lite,gemini-4-hydrogen,gemini-helium` 的实机验证与文档同步）。17.32 小时资源对账取自 2026-11-26T14:20Z 至 2026-11-27T07:41Z 只读快照，模型覆写与实机复核取自 2027-01-01T06:34Z–07:07Z（含 2026-12-30 三模型探测历史）；接续操作前仍须重新查询现场，历史授权不自动授权新的提交、推送、合并、配置修改或部署。

## 五分钟接手与恢复顺序

1. 先读本页、[部署手册](../deployment.md)、[情报管线契约](../intelligence.md)与[轻量资源监控](../monitoring.md)。
2. 核对本地工作树与 Git 基线（见 [WORKSPACE.md](../../WORKSPACE.md)）：
   - 线上 `p7-20261126-6c84d83` 应用代码来自 PR #24 合并提交 `6c84d839b8e43fe48d40b65c78a93716d39fb151`，随后通过 `2027-01-01` 文档同步 PR 将现役交接、运维手册与实机核验记录合入 `origin/master`（不含应用代码变更）；本机原生 Linux 克隆位于 WSL `/var/lib/trendradar-acq-reorg-20261126/source`，Windows 检出/本地证据目录位于 `C:/Users/DELL/Desktop/TrendRadarpoi-deploy-checkpoint-20261027`（保留 ignored `output/` 本地核验产物）；
   - `C:/Users/DELL/Desktop/TrendRadarpoi-master` 为保留的 dirty 历史/UAT 工作树（`5a427ab`），严禁整树覆盖、清理 `test/runtime/` 或从旧 HEAD 部署。后续任何代码开发均应基于最新 `origin/master` 建分支。
3. 生产操作前以 `trendradar` 服务身份做只读检查（严禁用 `root` 直接打开运行中的 SQLite 主库以免污染 WAL/SHM 属主），并分别核对 `/opt/trendradar/current`、`release.env`、6 路受管定时器、宿主机实际生效的 `trendradar.slice.d/*.conf` drop-in、`/etc/trendradar/common.env` 与 `/etc/trendradar/worker.env`（角色覆写）及 `/var/lib/trendradar/control/`（确认无活动事务或维护锁）。不要重跑历史恢复命令。
4. 保持采集频率、投递登记及已冻结历史消息不变；拉取并核对 `2026-11-26` 之后的完整 48 小时连续 observer 记录以闭环观察门禁，再推进其余独立验收门禁。

## 已部署与已验证事实（截至 2027-01-01T07:07Z；17.32h 资源窗口为 2026-11-27T07:41Z）

| 项目 | 已核实证据 |
| --- | --- |
| 生产 release / 内容提交 | `p7-20261126-6c84d83` / `6c84d839b8e43fe48d40b65c78a93716d39fb151`（源自 [PR 24](https://github.com/senzawapoi/TrendRadarpoi/pull/24) `086bba70ac8a211e7249ab8547bdc41a1d7d3064`） |
| 本地回归与 CI | 原生 Linux Python 3.12 全量 `1,878 passed / 6 skipped / 0 failed`，部署套件 `280 passed`，Python 3.10 兼容专项 `144 passed`（守护 `sqlite_errorcode` 缺失按 `UNKNOWN` 失败关闭），PhaseGate 自检 `51 passed`；[PR CI 45828711451](https://github.com/senzawapoi/TrendRadarpoi/actions/runs/45828711451) 四项作业全部通过 |
| 受控部署与前向恢复 | [deploy run 45834340867](https://github.com/senzawapoi/TrendRadarpoi/actions/runs/45834340867)（控制分支 `fix/phase7-lark-routing-20261023`，归档 SHA256 `d2957a76ca1d943b21fd16fe60959059793bd421445aec8ecd7641572ef9a7e6`，`6,238,448` B，`650` 个校验文件）；因升级前 `ai_frontier:*` 已饥饿 45 小时，首轮追赶翻译跨过初始 300s `verify` 窗口，按设计由 `/usr/local/sbin/trendradar-recover-release --refresh-sources`（事务 `recover-p7-20261126-6c84d83-0b6e57e903e1`，快照 `20261126T140443980873Z` 与 `20261126T141611886637Z`）完成分域源刷新、串行拉起、队列排空与 `finalize-deployment` |
| 宿主机预置与配额真相 | 预置 `trendradar-collect-main.service`（`TRENDRADAR_MAIN_SCOPE=general`）、`trendradar-collect-security.{service,timer}`（`01/4:45:00`）、`/usr/local/libexec/trendradar/{install_release.sh,recover_release.py}`，配置 `INTELLIGENCE_HEALTH_SECURITY_SOURCE_MAX_AGE_HOURS='8'` 与 `TRENDRADAR_MAIN_SCOPE='general'`（原件备份于 `/var/lib/trendradar/control/acq-reorg-predeploy-20261126/`）。**重要核实**：仓库模板 `deploy/systemd/trendradar.slice` 为 `512M/768M/50%`，但宿主机实际启用了 `/etc/systemd/system/trendradar.slice.d/50-yield-to-proxies.conf`（`CPUWeight=20`）与 `60-memory-headroom.conf`（`MemoryHigh=736M`、`MemoryMax=896M`，修改于 `2026-11-26T13:32:42Z`） |
| 宿主机模型路由与 `worker.env` 覆盖（2027-01-01 实机核验） | 线上存在三套分工路由，共用环境变量 `GEMINI_API_KEY`（直连 `generativelanguage.googleapis.com`，`timeout_seconds=30`，冷却 `60s`）：① **标题翻译（代码硬编码，忽略 `GEMINI_MODELS`）**：`gemini-3.1-flash-lite -> gemini-3.5-flash-lite`（`trendradar/ai/translator.py`，`max_attempts=2`；2026-12-30 及 2027-01-01 实机日志证实主路由与单步降级均正常，`title_translation.model` 固定记录主模型常量）；② **通用推理 / 采集器总结（`/etc/trendradar/common.env`，sha256 `b33e9714...`，覆盖 `config.yaml` 默认顺序）**：`gemini-3.5-flash-lite -> gemini-3.1-flash-lite -> gemini-3.8-flash`；③ **Lark 机器人对话（`/etc/trendradar/worker.env`，2027-01-01T07:06:49Z 宿主本地覆盖，`0640 root:trendradar`，`115 B`，sha256 `65d78c94...`，原始 45B 注释行 sha256 `59e4cd43...`）**：`GEMINI_MODELS='gemini-3.5-flash-lite,gemini-4-hydrogen,gemini-helium'`（取代 2026-12-30 短暂试用的 `gemini-3.6-flash` 第一顺位）。`trendradar-worker.service` 为唯一加载 `worker.env` 的服务（顺序 `common.env -> worker.env -> release.env`），不影响采集器、翻译、`common.env` 或 `load_environment.py`。重启后 `worker` `PID=63039`（`running`，`NRestarts=0`）、`bot` `PID=886` 未动（`connected`）、`lark --role worker --check` `exit=0`，默认客户端实测第一顺位 `gemini-3.5-flash-lite` 普通对话（API `2.21s`）、工具调用（`3.29s`，含 `167 B` `thought_signature`）与第 2 轮工具续写（`1.95s`）全部一次通过；仅该时刻严格 `--readiness` 因上游瞬态 `ai_frontier:arxiv`（HTTP 429）与 `ai_frontier:hackernews`（Algolia 超时）报 `exit=2`（与 `worker.env` 无关） |
| 严格就绪 vs 普通健康检查 | 严格生产门禁 `trendradar.ops health --config /etc/trendradar/config.yaml --readiness --json` 返回 `exit=0`、`status="healthy"`、`schema=7`、`sqlite_synchronous="FULL"`、`errors=[]`、`warnings=[]`（31 个必需源全绿，含 `DeepMind Blog`、`BandwagonHost`、`HPCwire`、`TLDR AI` 等低频有效 RSS `18/18` 轮 `healthy`）；每 5 分钟运行的普通 `trendradar-health.service`（无 `--readiness`，扫描全表 `source_runs`）在 `207/207` 轮均返回 `exit=1 (degraded)`（受 `SuccessExitStatus=1` 保护），原因仅为非门禁项 `official_blog`（0 条 `degraded`）、`youtube_podcast`（`@DataDrivenNYC` 404）及 2026-10-28 已停用的 `reddit`/`x_nitter` 旧记录 |
| 投递、翻译、存储与备份 | 连续 17.32h 内 `bot=connected (NRestarts=0)`、`worker=running (NRestarts=0)`、零 journal 异常与零 `poll_busy`；全部 `18+9` 轮标题翻译 `fallback=0`；即时推送 `29/29` 个批次一次成功（`attempts=1`，推送 `242` 条 Story、按过滤规则保留 `884` 条，发送耗时 `min 1.27s / avg 18.85s / max 24.29s`）；新增 `1,160` 条 `content_items` 无早于 `2026-11-26` 的陈旧泄漏；`intelligence.db` `432.53 MiB`、`-wal` `7.68 MiB`；`17/17` 轮小时备份成功（11 个目录共 `3.52 GiB`，根盘剩余 `6.0 GiB` / `30%`） |
| 本地证据留档 | 17.32h 脱敏核验摘要存于 `output/acq-reorg-20261127/usage-verification-20261127.json`；2026-11-10 真实收件与 1,148 条历史批次核对保留于 [CPU 报告](../cpu-performance-fix-20261110.md) 与 [cpu-deploy-20261110.json](cpu-deploy-20261110.json) |

## 预期 vs 17.32 小时真实负载对账与三阶段归因

同快照（`28,243` 条记录）离线 A/B 回放：`main` 聚类候选 `49,272 -> 1,234`（`-97.50%`）、比较 `6,344,566 -> 80,407`（`-98.73%`）、CPU `61.67s -> 1.34s`（`-97.83%`），24h Story 一致性 `7/7`。

芝加哥 VPS 连续 `17.32 小时`（`2026-11-26T14:22Z -> 2026-11-27T07:41Z`，`1,040` 条分钟样本，`0` 次 `>90s` 缺口）多轮实测表现及与原计划预期的偏差原因：

- **`collect-main`（`18/18` 完成，`0` 跳过，抢锁等待 `<= 58.2 ms`）**：进程 CPU **`p50 = 59.39s`（`48.14–110.19s`）**，单通聚类稳定在 **`3,439–3,729` 条 / `40.0万–46.6万` 对 / CPU `15.20–21.52s`**（较旧版 `64,673` 条 / `~538s` CPU 缩减 `>94%`，未截断 `StoryService._context_items`）。墙钟耗时 **`p50 = 166.46s`（`mean = 181.34s`，`122.71–289.54s`）**——高于架构图乐观估计 `60–90s`（且 `6/18` 轮超 `180s`），主因是单核 `CPUQuota=50%` 下 `60s` CPU 的物理墙钟下界即为 `120s`，叠加 13/18 轮出现 NewsNow 上游瞬态 HTTP 500 退避重试及少量 RSS 源超时。
- **`collect-ai`（`9/9` 完成，`0` 跳过，抢锁等待 `<= 52.6 ms`）**：彻底消除旧版 `100%` 撞锁饥饿；进程 CPU **`p50 = 10.29s`（`7.92–15.56s`）**，墙钟 **`p50 = 54.54s`（`30.22–97.11s`）**——高于 `10–30s` 估计，主因是 Algolia `search_by_date` 21 关键词检索在 8 轮健康运行平均耗时 `25.59s`（最大 `41.69s`），另有 1 轮子查询降级耗时 `78.83s`。
- **`collect-security`（`5/5` 完成，`errors=0`）**：每 4 小时独立运行，墙钟 **`p50 = 40.38s`（`36.39–57.90s`）**，CPU **`p50 = 16.10s`**，完全符合 `<60s` 预期。
- **CPU 构成反转**：全 slice 单核时间加权平均 CPU 从旧版 **`28.95%` 降至 `5.492%`**（`3,423.96s / 62,340.2s`）。其中三路采集器合计仅占单核 **`2.25%` CPU**（墙钟占空比 `6.39%`），而后台高频定时器与常驻轮询（`scheduler` `682s` + `health` `508s` + 空闲 `worker` `350.5s` + `backup` `345s` + `bot` `153.4s` = `2,038s`）占单核 **`3.27%`（占全组 CPU 的 `59.5%`）**。
- **三阶段内存与换页剥离对照（`observer_version=60081d831805` 同口径）**：
  1. **旧代码 `a13c84e` @ `512M`（`66.8h`，`n=4,009`）**：`collect-main` 真实匿名工作集高达 `~800–1,040 MiB`（`RssAnon max 252.1M + VmSwap p95 557.2M`），导致 `PSI>=10%` 占比 **`24.57%`**（`p95=23.95%`）、slice `pgmajfault` **`4,832,417/h`**、整机换入 **`33,942 MiB/h`**。
  2. **旧代码 `a13c84e` @ `736M`（`0.52h` `13:33Z–14:04Z`，`n=32`）**：仅调高 `MemoryHigh=736M` 未上新代码时，`collect-main` `RssAnon` 立即涨至 `max 554.7M`（另 `VmSwap p95 483.5M`），直接顶满 `735.9 MiB`，`PSI>=10%` 仍达 **`21.88%`**（`p95=29.19%`），证明**单纯扩容无法解决旧版全库上下文膨胀**。
  3. **新代码 `6c84d83` @ `736M`（`17.32h`，`n=1,040`）**：`collect-main` 峰值 `RssAnon` 压降至 **`150.52 MiB`（全程 `VmSwap = 0.0 MiB`）**；slice `PSI>=10%` 降至 **`0.10%`（仅 `1/1,040` 样本，`p95=0.52%`）**，`pgmajfault` 降至 **`4,863/h`（`-99.90%`）**，整机换入降至 **`36.8 MiB/h`（`-99.89%`）**，宿主机 `MemAvailable` 保持 `min 679.8 MiB / p50 862.6 MiB`。Slice 当前 `p50=50.44 MiB`（`max 86.09 MiB`）Swap 几乎全部来自无聊天事件期间 `bot` 被一次性换出的 `lark_oapi` 冷导入页（17.3h 仅 `7` 次 major fault）。同时因内核缓存了 `p50=222.4 MiB / p95=310.1 MiB` 的 SQLite 文件页，`94.33%` 样本的 `memory.current > 512 MiB`（纯 `anon` 仅 `2/1,040` 样本短暂达 `534.6 MiB`），**故不得据此声称退回 `512M` 也能维持同等零回收表现**。

## 尚未关闭的验收、推迟提案与待处理事项

以下各项按已验证状态严格区分，不得混同为已交付能力：

1. **48 小时连续健康观察门禁（未闭合：已核验 `17.32 / 48.0 小时`）**：原观察截止时间 `2026-11-28T14:22Z` 虽已过去，但尚未拉取并审计 `/var/lib/trendradar-observer` 的完整 48 小时连续记录（2026-12-30 抽检严格 readiness `healthy`；2027-01-01T06:34Z 抽检确认服务跨重启在线，严格 readiness 因上游 `arxiv` 429 / `hackernews` 超时瞬态报 `exit=2`），须补完 48 小时连续数据核对后方可关闭该门禁。
2. **宿主机本地覆盖与模板对齐（待决策）**：
   - **资源配额 drop-in**：宿主机 `/etc/systemd/system/trendradar.slice.d/60-memory-headroom.conf`（`736M/896M`）及 `50-yield-to-proxies.conf`（`CPUWeight=20`）当前属于宿主本地覆盖，而仓库 `deploy/systemd/trendradar.slice` 仍为 `512M/768M`（2026-11-11 离线 `memory_trial_policy` 为 `may_trial=false`）。须决定将其正式纳管为生产 override 模板，还是单独安排回退 `512M` 对照试验。
   - **Lark 对话模型 `worker.env` 覆盖与备选链超时风险**：2027-01-01 已将第一顺位由 `gemini-3.6-flash`（付费层单价已于 `2027-01-01` 翻倍）调回快稳的 `gemini-3.5-flash-lite`，保留第二/第三顺位 `gemini-4-hydrogen`（必须带 `4-`；字面 `gemini-hydrogen` 返回 404）与 `gemini-helium`（当前 `GeminiClient` 上限为 3 模型）。2026-12-30 实机探测证实两备选模型均已获权并能返回 `"OK"` 且顺序回退有效，但两者默认启用 `thinking_level="high"` 而当前 `GeminiClient` 不传 `thinking_config`，在 `timeout_seconds=30` 与 Google Gemini 4 高负载（`503`/`504`）下工具调用探测均超时；若后续需要高可用工具调用备选，可在未来代码 PR 中为 `GeminiClient` 增加 `thinking_config` 支持或改配其他快速模型。仓库 `deploy/config/worker.env.example` 暂未同步该宿主覆盖。
3. **采集锁正值等待、持久队列与后台空转优化（已推迟 / 未实现提案）**：
   - `TRENDRADAR_COLLECTOR_WAIT_SECONDS` 在生产中保持 `0`；正值等待因 `D5` 容量/时序门槛保持 `BLOCKED`，`origin/master` 中 `docs/evidence/resource-remediation-20261111/collector-pending-plan.md` 尚未实现（当前靠错峰与短耗时实现零锁冲突）。
   - 剥离独立 Worker 对 `lark_oapi`（纯导入峰值约 `148 MiB`）的依赖，以及放宽空闲 Worker SQLite 轮询间隔以进一步削减 `3.27%` 后台常驻 CPU，均属**未实施的可选优化提案**。2026-11-11 两次历史 Worker `OperationalError` 因旧版无错误子码，根因保持 `UNKNOWN`。
4. **宿主机 YAML 源配置与临时备份目录清理（待运维可选处理）**：
   - 宿主机 `/etc/trendradar/config.yaml` 中 `@DataDrivenNYC`（显示名 `The MAD Podcast with Matt Turck`）仍启用并返回 HTTP 404，且 `official_blog` 仍指向原 HTML 页面每轮返回 `0` 条（导致普通 `health.service` 持续报 `degraded`）；可获批在宿主机 YAML 中禁用该失效频道并为 `official_blog` 配置有效 feed（或后续在代码中对齐 `AIFrontierAdapter` 空窗口健康语义）。Reddit 与 X/Nitter 继续按[暂停决定](../plans/2026-10-29-temporary-source-suspension.md)保持关闭。
   - `/var/backups/trendradar/local/.20261126T141007359505Z-38vtd07f` 为切换停机前中断遗留的隐藏临时备份目录，未被受管保留策略自动清理，后续维护窗口可人工核实处理。
5. **精确版本 Lark quote/tool 真机 UAT 与异地恢复演练（待验收）**：库内 `assistant_messages` 最近一次真实 Lark 用户对话仍停留在 `2026-11-03T09:52:45Z`，`p7-20261126-6c84d83` 及 2026-12-30 新 `worker.env` 模型链的真实租户 quote/tool 交互与历史 Phase 5 未闭环项（保留 B6 已接受跳过）仍开放；当前 `TRENDRADAR_OFFSITE_ENABLED=false`，异地 Restic 上传与隔离恢复演练尚未执行。
6. **仓库治理与分支收口（待单独授权）**：GitHub `production` 环境分支策略仍仅放行 `fix/phase7-lark-routing-20261023` 作为 `workflow_control_ref`；`version`（`4.7.0`）与 `pyproject.toml`（`4.6.0`）仍分立。

## 交接与保留红线

- 历史 [Phase 7 记录](../phase7-release-20261023/HANDOFF.md)、[工作树核对](../repository-handoff-20261023.md)、[actual-gap 审计](../phase7-actual-gap-evidence/HANDOFF.md)及 [2026-11-11 修复计划](../plans/2026-11-11-resource-contention-remediation.md)保留各自日期范围，不再作为现役 release 或待执行命令。
- 保留原始 dirty 工作树、`output/`、`test/runtime/` 的 DB/WAL/SHM、失败事务、审计归档和隔离 Linux 工具链；未经明确授权不删除文件、不创建提交、不修改生产配置。
- 分支开发、按行为分组 Conventional Commits、PR 指向 `master`；不得直接向 `master` 推送，合并和部署分别需要明确授权。部署前分别核对 `workflow_control_ref` 策略与完整提交 SHA，不修改保护规则绕过门禁。
