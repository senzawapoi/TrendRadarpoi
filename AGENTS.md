# Repository Guidelines

## Project Structure & Module Organization

`trendradar/` is the main package. `core/models/` defines canonical content; `sources/` wraps collectors; `intelligence/` owns adapters, Stories, SQLite, and backfill. `ai/` owns Gemini/Assistant; `domains/security/` owns security intelligence; `integrations/feishu/` owns the opt-in bot. Legacy output remains in `storage/` and `report/`; Lark is the only notification transport. `ai_frontier/` provides seven-source collection; `mcp_server/` exposes FastMCP. Tests mirror subsystems under `tests/`, including `baseline/`, `deployment/` and `integrations/feishu/`. Configuration lives in `config/`; VPS deployment files in `deploy/`, `scripts/deploy/` and `.github/workflows/`, with legacy containers in `docker/`. Preserve `output/` as runtime state.

## Build, Test, and Development Commands

Run commands from the repository root in Ubuntu WSL2 with an isolated Linux venv:

```bash
python -m pip install -r requirements.txt      # Install dependencies
python -m trendradar                           # Run full pipeline (or --scope general|security|hotboard|rss)
python -m trendradar.ai_frontier               # Run AI Frontier
python -m mcp_server.server --transport stdio  # Start the MCP server
python -m trendradar.integrations.lark --check  # Validate settings offline
python -m trendradar.intelligence.backfill --from 2026-08-01 --to 2026-08-31 --dry-run
python -m pytest tests -q                      # Run all tests
python -m ruff check <changed-python-paths>     # Lint changed Python files
```

Use WSL/Linux for routine tests, with source on its native filesystem for installer/systemd cases. Production uses Python 3.12; CI retains 3.10 compatibility. Install exact runtime dependencies with `python -m pip install -r requirements.lock`, and dev tools with `python -m pip install pytest ruff`. Full-tree Ruff has legacy debt.

## Coding Style & Naming Conventions

Target Python 3.10+, four-space indentation, type hints, and 100 columns. Use `snake_case` for modules/functions, `PascalCase` for classes, and `UPPER_CASE` for constants. Separate fetching from parsing/normalization. Core services must not depend on MCP or Feishu transports; interfaces depend inward.

## Testing Guidelines

Use pytest with `test_<module>.py` and `test_<behavior>()`. Mock HTTP, providers, environment, and time; use `tmp_path` for SQLite. Behavior changes need focused tests and a full run. Exercise adapters and `INTELLIGENCE_ENABLED=false` rollback. Preserve Feishu authorization, completed-event suppression, saved-reply delivery retry, media, and reconnect bounds; offline tests do not validate live tenants.

## Commit & Pull Request Guidelines

Use Conventional Commits: `feat:`, `fix:`, `refactor:`, `docs:`, `chore:`, optionally scoped, such as `feat(ai_frontier):`. Describe behavior, configuration/schema impact, migration/rollback, and verification in PRs. Link issues; add screenshots for rendered-output changes.

Develop on a branch based on `master`, group commits by behavior and target PRs at `master`. The default integration branch is not permission to push directly. Recheck workflow-control branch policy separately from the immutable content SHA before an explicitly authorized deployment.

## Security & Configuration

Never commit credentials, webhook URLs, `.env`, or databases. Gemini and Lark app credentials are environment-only. Use `LARK_*` for the international bot; legacy `FEISHU_*` aliases remain supported. `LARK_ENABLED` defaults false; authorize before parsing content or fetching media. `INTELLIGENCE_DB_PATH` defaults to `output/intelligence.db`; failures must not interrupt legacy outputs or refetch upstream. Test migrations on temporary databases.

## Agent-Specific Instructions

Read `.planning/PROJECT.md`, relevant `.planning/codebase/` files, and `docs/intelligence.md` before architectural work. [Documentation navigation](docs/README.md) and `.planning/STATE.md` guide handoff. Preserve user changes; never commit or deploy without explicit instruction.

For Phase 7, read the [current handoff](docs/handoff/current.md), [worktree boundaries](WORKSPACE.md), and [07-06 plan](.planning/phases/07-deployment/07-06-PLAN.md). Dated handoffs preserve historical status and authorization, not current runtime assertions. Keep audit archives and the isolated Linux toolchain until verification closes. Use the fixed installer and trusted `common.env`; never remove pending transaction records to bypass maintenance. Preserve `PrivateTmp` and place service interpreters outside temporary directories.

Resolve canonical titles before publishing Stories; pending translation must not enter clustering context. Preserve raw evidence and ranking inputs. Never rewrite saved delivery payloads or requeue delivered Stories to fix their language. Do not truncate `StoryService._context_items`; O(1) settled-story refresh applies only to already-clustered non-`security` items older than `time_window_hours`, preserving cross-window CVE bridging. Follow the [intelligence contracts](docs/intelligence.md).

SQLite failure diagnostics (`sqlite_errors.py`) may record only native integer codes, fixed stage names, elapsed time, and `in_transaction`—never SQL, paths, exception text, identities, or message bodies; Python 3.10 lacks `sqlite_errorcode` and fails closed as `UNKNOWN`. Only standalone Worker idle polling (`polling.py`) retries confirmed `SQLITE_BUSY` with `in_transaction is False`; never retry `handler`, model, or send stages. `TRENDRADAR_COLLECTOR_WAIT_SECONDS` (`0..1800`, default `0`) is not a FIFO or durable queue (`D5` `BLOCKED`: keep `0` in production); `TRENDRADAR_MAIN_SCOPE` (`general` on `collect-main`) pairs with managed `trendradar-collect-security.{service,timer}` and `INTELLIGENCE_HEALTH_SECURITY_SOURCE_MAX_AGE_HOURS`.

During Windows UAT, follow [test/README.md](test/README.md). Preserve `test/runtime/`, including SQLite WAL/SHM, fixtures and logs. Verify `lark-live.json` against the live process; never start a second bot or reset the sandbox while testing. Local acceptance is not Linux VPS deployment. Production uses Python 3.12, instant Lark delivery and local backups only; always inspect effective host `trendradar.slice.d/` drop-ins and role env files (such as `/etc/trendradar/worker.env` overriding `common.env`) separately from the tracked `512M/768M/50%` template, and keep offsite recovery and 48-hour observation as separate gates.
