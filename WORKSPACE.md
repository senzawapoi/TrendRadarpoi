# 工作区边界

此文件说明本机目录的职责；产品与生产状态以[当前交接](docs/handoff/current.md)及带日期的证据为准。

| 工作树 / 克隆 | 用途 | 接续规则 |
| --- | --- | --- |
| `C:/Users/DELL/Desktop/TrendRadarpoi-deploy-checkpoint-20261027` | 本地文档工作树与忽略证据归档（`output/`） | 与 `origin/master` 文档同步后保留本地 ignored `output/` 实测证据（如 `output/acq-reorg-20261127/`、`output/cpu-fix-20261110/`）；开发前以最新 `origin/master` 为基线建分支 |
| WSL `/var/lib/trendradar-acq-reorg-20261126/source` | 原生 Linux 源码与测试克隆（对齐 `origin/master`） | 承载 `p7-20261126-6c84d83` 应用代码、`docs/evidence/resource-remediation-20261111/` 审计文档、2027-01-01 合并后的现役文档与原生 Linux 测试环境 |
| `C:/Users/DELL/Desktop/TrendRadarpoi-master` | 原始 dirty 源码、历史 Windows UAT 和 CPU 诊断备份 | 保留全部用户差异；不能将该目录 HEAD 或未提交代码当成当前发行版本；不得整树复制覆盖发布树 |
| `C:/Users/DELL/Desktop/TrendRadarpoi-resource-plan-20261111` | 2026-11-11 资源争用修复计划草稿树 | 分支 `plan/resource-remediation-20261111`（基线 `a13c84e`）；其代码任务已并入 PR #24（`6c84d83`），仅作历史计划保留 |

当前文档整理不启动 Bot、采集器、测试发送或新的部署。2026-11-10 整理前的 Markdown 副本、Git 状态和逐文件清单保存在各工作树的 `output/knowledge-cleanup-20261110/`；不要在本目录手工新建 `docs/evidence/resource-remediation-20261111/` 未跟踪副本，以免后续变基 `origin/master` 时发生文件冲突。

## 本地证据入口

- `output/acq-reorg-20261127/usage-verification-20261127.json`：`p7-20261126-6c84d83` 上线后 17.32 小时（1,040 条监控样本、18 轮主采集、9 轮 AI、5 轮安全采集与三阶段内存归因）脱敏核验摘要。
- `output/cpu-fix-20261110/README.md`：2026-11-10 本地回放、测试、部署和真实推送证据索引。
- `output/DEPLOY-CONTINUATION-20261028.md`：累计操作记录，按日期阅读；其中旧分支、维护状态和授权是历史快照。
- 原始工作树 `output/cpu-verification-20261110/REPORT.md`：首轮 CPU 核查与保留的闭合备份。大体积数据库不移动、不复制进 docs、不删除。
- `docs/plans/2026-10-29-phase7-remaining-work.md` 为整理前已存在的未跟踪计划，本轮保留；不将它并入新提交候选。

## 提交边界

文档同步仅更新 Markdown 与脱敏交接摘要，不修改应用代码、配置模板、依赖、systemd unit、数据库或资源限制。提交前逐路径复核，不使用 `git add .`、`git clean` 或 reset 清理工作区。提交、推送、PR 合并和部署分别按用户明确授权执行。
