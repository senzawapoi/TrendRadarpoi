# Documentation Guide

## Start Here

| Task | Read |
|------|------|
| Configure keyword matching, aliases, filtering and HTML report modes | [Configuration / 配置与关键词](configuration.md) (中文 / English) |
| Connect a local MCP client over stdio | [MCP client setup / MCP 客户端配置](mcp-setup.md) (中文 / English) |
| Understand ingestion, Story, Security, storage and rollback | [Intelligence guide](intelligence.md) |
| Configure or run the opt-in Lark Assistant | [Lark setup and limits](intelligence.md#lark-assistant) |
| Execute Phase 5 live acceptance and troubleshoot failures | [Live acceptance runbook](phase5-live-acceptance.md) and [result record](../.planning/phases/05-feishu-assistant/05-LIVE-UAT.md) |
| Build, inspect or tidy the isolated Windows Phase 5 sandbox | [Local test sandbox](../test/README.md) |
| Review component boundaries and remaining risks | [Architecture review](code-review.md) and [codebase concerns](../.planning/codebase/CONCERNS.md) |
| Verify compatibility and compare phase checkpoints | [Runtime baseline](baseline.md) |
| Resume planned work | [Current state](../.planning/STATE.md), [roadmap](../.planning/ROADMAP.md) and [requirements](../.planning/REQUIREMENTS.md) |
| Inspect Phase 5 acceptance evidence | [Offline verification](../.planning/phases/05-feishu-assistant/VERIFICATION.md) |
| Configure optional Agent-Reach research | [External research boundary](research.md) |
| Contribute code or use an agent | [Repository guidelines](../AGENTS.md) and [Chinese agent guide](../CLAUDE.md) |
| Configure the seven AI source types | [AI Frontier guide](../trendradar/ai_frontier/README.md) |
| Deploy on Linux VPS and restore safely | [Deployment runbook](deployment.md) and [Phase 7 acceptance](phase7-acceptance.md) |
| Resume Phase 7 operations and remaining acceptance | [Current handoff](handoff/current.md) and [07-06 plan](../.planning/phases/07-deployment/07-06-PLAN.md) |
| Inspect CPU fixes, controlled deployment and real push acceptance | [Performance and acceptance](cpu-performance-fix-20261110.md), [evidence summary](handoff/cpu-deploy-20261110.json) |
| Read continuous resource samples and assess memory without changing other apps | [Low-budget monitoring](monitoring.md) |
| Choose the correct worktree and preserve local evidence | [Workspace boundaries](../WORKSPACE.md); [historical reconciliation](repository-handoff-20261023.md) |
| Inspect earlier Phase 7 repairs and tests | [Historical handoff](phase7-actual-gap-evidence/HANDOFF.md) and [07-05 plan](../.planning/phases/07-deployment/07-05-PLAN.md) |

## Delivery Status

As of the 2026-11-27T07:41Z production verification snapshot (17.32 hours into
`p7-20261126-6c84d83`, commit `6c84d839b8e43fe48d40b65c78a93716d39fb151` from
[PR 24](https://github.com/senzawapoi/TrendRadarpoi/pull/24), deployed via
[run 45834340867](https://github.com/senzawapoi/TrendRadarpoi/actions/runs/45834340867)
and finalized by controlled forward recovery), all 18 hourly `general` runs
(`p50=166.46s`, `3,439–3,729` Story candidates), 9 `ai_frontier` runs (`p50=54.54s`,
zero lock skips), 5 `security` runs (`p50=40.38s`), and 29 instant Lark batches
completed without failure; slice single-core CPU duty dropped from 28.95% to 5.49%
and `PSI>=10%` to 0.10% (under host `trendradar.slice.d/` `736M/896M` drop-in), with
strict readiness `healthy` (`exit=0`) and all six managed timers active. Earlier
recipient-confirmed push evidence (`p7-20261110-a13c84e`) remains in the
[2026-11-10 CPU report](cpu-performance-fix-20261110.md). See the
[current handoff](handoff/current.md) for active scope, host drop-in boundaries, and
local worktree base rules.

Phase 7 remains open: auditing full 48-hour continuous observation data (only the
first 17.32 hours through 2026-11-27T07:41Z have been audited), reconciling host-local
overrides (`736M/896M` slice drop-in vs tracked `512M/768M` template, and the
2027-01-01 `worker.env` Lark chat model routing), exact-release quote/tool live UAT,
and offsite backup/restore verification are separate gates (`TRENDRADAR_COLLECTOR_WAIT_SECONDS`
stays `0`, and optional Worker `lark_oapi` / idle-poll optimizations remain
unimplemented). The quote/tool code was ported; its
[reference patch](handoff/deferred-lark-repair.md) is provenance, not a pending
wholesale transplant. Lark is the only notification transport; research stays opt-in.
Retain the Phase 5 B6 accepted skip.

Windows UAT, local Linux regression and VPS acceptance have different evidence.
`--check` validates configuration only. The [October release history](phase7-release-20261023/HANDOFF.md),
[v6 report](phase7-actual-gap-evidence/verification-20261022.md) and
[pre-release record](phase7-release-20261023/README.md) retain their dated scope.

The four root `TrendRadarpoi_*` requirement documents preserve the original brief. Use the GSD
state and phase verification files above for implementation progress and unresolved work.
`conductor/` preserves the historical pre-v5 snapshot, not current runtime instructions.

## Local Verification

Run from the repository root in WSL/Linux (production Python 3.12, compatibility 3.10+).
Use a native Linux filesystem for installer/systemd tests. Install runtime dependencies with
`python -m pip install -r requirements.lock`; install the currently undeclared test/lint tools with
`python -m pip install pytest ruff`. Run `python -m pytest tests -q` and
`python -m ruff check <changed-python-paths>`. Full-tree Ruff has existing debt; do not mix a
repository-wide formatting sweep into feature work.

## Workspace Hygiene

Preserve uncommitted work, source documents, GSD phase history and `output/`: SQLite databases and
generated reports are runtime state. Only known ignored tool caches such as `__pycache__/`,
`.pytest_cache/` and `.ruff_cache/` are disposable. Never use broad cleanup commands to remove
untracked files; they may contain unfinished implementation or user data. Retain `dist/` audit
archives and the isolated Linux test toolchain while Phase 7 reproduction remains unfinished.
Keep secrets outside Git.
During live UAT, also preserve `test/runtime/`, its SQLite WAL/SHM, images and logs. Check
`test/runtime/lark-live.json` against the running process before any restart; never launch a
second bot or use `-Reset` as cache cleanup. See the sandbox guide for retention and stop rules.
