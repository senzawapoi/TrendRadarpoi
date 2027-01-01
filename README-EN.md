# TrendRadarpoi

A personal intelligence assistant collecting news, RSS, AI and security sources. Content is deduplicated into Stories with retained evidence, searchable local history, HTML reports and Lark text/image conversations.

[中文](README.md) | [Documentation](docs/README.md) | [Current handoff](docs/handoff/current.md) | [Worktrees](WORKSPACE.md) | [Deployment](docs/deployment.md)

[Configuration and keyword rules](docs/configuration.md) | [MCP client setup](docs/mcp-setup.md) (bilingual guides)

## Run Locally

Python 3.10+ is supported; production uses a separate Python 3.12 virtual environment.

```bash
python -m pip install -r requirements.lock
python -m trendradar                           # Default all scopes (optional --scope general|security|hotboard|rss)
python -m trendradar.ai_frontier
python -m mcp_server.server --transport stdio
python -m trendradar.integrations.lark --check
```

The unified store is `output/intelligence.db`. Existing news/RSS date databases and `output/ai_frontier.db` remain available to reports and MCP. Explicitly migrate production databases before starting services. Production starts with new databases, without importing UAT fixtures.

## Models

All Google calls share environment-only `GEMINI_API_KEY`. Inference tries `gemini-3.8-flash`, `gemini-3.5-flash-lite`, then `gemini-3.1-flash-lite`. `GEMINI_MODELS` accepts an ordered comma-separated list, ahead of legacy `GEMINI_MODEL` and YAML settings. Each request attempts a candidate once, with at most three attempts. Model failures trigger immediate failover and a default 60-second cooldown; shared authentication errors stop immediately. Exhaustion returns the existing deterministic local-evidence response.

Translation uses a separate fixed route with the same API key: `gemini-3.1-flash-lite`, then one attempt on `gemini-3.5-flash-lite`. It never inherits `GEMINI_MODELS` or uses anonymous providers. When both fail, the original text is retained without falling back to Gemma.

Main and AI Frontier collection resolve and persist canonical title translations before publishing Stories; reports reuse the same results. Raw evidence and saved delivery payloads remain unchanged. See the [translation contract](docs/intelligence.md#title-translation-before-publication).

## Lark Delivery

Use the environment-only credentials and identity settings in [.env.example](.env.example). Lark is disabled by default. Authorized direct messages and group mentions support text and images; completed duplicate events do not receive another reply.

Production uses `LARK_DELIVERY_MODE=instant`, with daily delivery disabled. The Scheduler template uses 60 seconds; the host accepted on 2026-11-10 has an existing five-minute drop-in. Check effective timers on each host. It queues newly persisted Stories and processes at most 20 per batch. Overflow stays queued. Saved payloads, leases and chunk checkpoints survive retries and restarts. Collection frequency is unchanged; collectors generate reports without sending notifications. Maintenance guards suspend delivery.

Instant messages show the batch count and numbered, clickable headlines grouped by source. Each Story links to one original source; reports retain summaries, scores and full evidence. Long posts split between entries. Previously saved plain-text messages retain their original content on retry.

## Operations

The systemd deployment retains a fixed trusted installer, transaction journals, `PrivateTmp` and `ProtectHome`. Initial shared limits are `MemoryHigh=512M`, `MemoryMax=768M`, `CPUQuota=50%`; `general` main collection, AI Frontier, and the four-hour `security` collector serialize through `collector.lock`.

Hourly SQLite snapshots cover unified, AI Frontier and date-partitioned news/RSS stores. Managed retention preserves 24 hourly, 7 daily and 4 weekly snapshots. This deployment uses local backups only (`TRENDRADAR_OFFSITE_ENABLED=false`); offsite recovery remains unaccepted. GitHub collection workflows are manual diagnostics; VPS timers own production scheduling.

```bash
python -m pytest tests -q
python -m ruff check <changed-python-paths>
python -m trendradar.ops health --readiness --json
```

On 2026-11-26, [deployment run 45834340867](https://github.com/senzawapoi/TrendRadarpoi/actions/runs/45834340867) and the controlled forward-recovery controller activated `p7-20261126-6c84d83` (`6c84d83`). Over the first 17.32 hours through 2026-11-27T07:41Z, all 18 `collect-main` (`general`) runs (`p50=166.46s`, `3,439–3,729` Story candidates), 9 `collect-ai` runs (`p50=54.54s`, zero lock skips), 5 `collect-security` runs (`p50=40.38s`), and 29 instant Lark batches completed without failure; slice single-core CPU duty dropped from 28.95% to 5.49%, `PSI>=10%` dropped to 0.10% under the host's `736M/896M` slice drop-in, strict readiness stayed `healthy`, and all six managed timers remained active. Earlier recipient-confirmed delivery evidence (`p7-20261110-a13c84e`) remains in the [2026-11-10 CPU record](docs/cpu-performance-fix-20261110.md).

Phase 7 remains in progress. Auditing full 48-hour continuous observation logs (17.32h verified through 2026-11-27T07:41Z), reconciling host-local overrides (`736M/896M` drop-in vs `512M/768M` template, and the 2027-01-01 `worker.env` Lark chat model routing), exact-release quote/tool UAT, and offsite recovery remain separate gates (`TRENDRADAR_COLLECTOR_WAIT_SECONDS=0`). Resume from the [current handoff](docs/handoff/current.md); the [07-06 plan](.planning/phases/07-deployment/07-06-PLAN.md) and dated records retain their historical scope.

## Attribution

Based on [sansan0/TrendRadar](https://github.com/sansan0/TrendRadar), licensed under [GPL-3.0](LICENSE). Some AI Frontier default Podcast, Blog and X sources follow [follow-builders](https://github.com/zarazhangrui/follow-builders).
