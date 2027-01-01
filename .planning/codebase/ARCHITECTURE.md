<!-- refreshed: 2026-11-26 -->
# Architecture

**Analysis Date:** 2026-11-26 (source contracts reconciled with `6c84d83` / `p7-20261126-6c84d83`; refresh live state before operations)

## System Overview

```text
Main crawler / AI Frontier -> existing collectors -> SourceAdapter
  -> Normalize / Deduplicate -> intelligence.db -> title resolution -> Story / Importance
  -> compatibility projections -> legacy SQLite / reports
Security adapters -> canonical evidence -> Security Story / Importance

FastMCP -> core services / legacy history / selected crawl operations

Feishu SDK runner (opt-in) -> identity / chat / event gate -> local Assistant
  -> bounded SQLite retrieval / static read tools -> optional core GeminiClient
  -> persisted response -> SDK reply
Lark Scheduler -> new Stories -> saved native post -> durable delivery checkpoints
Optional daily mode -> ranked Stories -> digest -> separate delivery ledger
```

## Component Responsibilities

| Component | Responsibility | File |
|-----------|----------------|------|
| Main orchestrator | Runs hot-list and RSS crawl, canonical translation, storage, Story analysis and reports | `trendradar/__main__.py` |
| App context | Wraps loaded configuration and constructs storage and report collaborators | `trendradar/context.py` |
| Core | Configuration, keyword matching, ranking/frequency analysis, and shared exceptions | `trendradar/core/` |
| Unified source boundary | Wraps NewsNow, RSS, and enabled AI Frontier sources without replacing their parsers | `trendradar/sources/` |
| Intelligence data layer | Runs adapters, normalizes, deduplicates, builds Stories, stores provenance/Assistant sessions, and backfills history | `trendradar/intelligence/` |
| AI and Assistant | Owns Gemini, translation/analysis, bounded sessions, retrieval, citations, and static local tools | `trendradar/ai/` |
| Security domain | Collects, analyzes, ranks, and reports CISA/NVD/RSS security evidence | `trendradar/domains/security/` |
| Storage | Date-partitioned SQLite/local output and optional S3-compatible backend | `trendradar/storage/` |
| AI Frontier | Seven-source aggregation, canonical title resolution, compatible SQLite state and HTML | `trendradar/ai_frontier/` |
| MCP server | Exposes historical query, analytics, crawl, config, translation, and storage tools | `mcp_server/server.py` |
| Lark integration | Authorizes SDK events, bounds media/workers, suppresses completed duplicates and delivers saved replies/Story posts | `trendradar/integrations/lark/`, `trendradar/integrations/feishu/` |
| External research | Opt-in allowlisted evidence through isolated Agent-Reach routes; no ingestion or arbitrary shell dispatch | `trendradar/research/` |
| Operations | Strict database checks/migration, read-only health, durable maintenance/deployment guards and multi-database recovery | `trendradar/ops/` |

## Pattern Overview

**Overall:** Modular monolith with four independently orchestrated runtime surfaces.

**Key Characteristics:**
- The main crawler is a procedural pipeline coordinated by one large `main()` function.
- Storage uses a backend/manager abstraction; unified acquisition wraps existing fetchers with a common adapter contract.
- AI Frontier retains its own `AIItem` and SQLite output while also writing canonical content best effort.
- MCP wraps storage and analysis capabilities as an interface; its translation facade delegates to
  the core-owned `trendradar.ai` package.
- Feishu is a separate opt-in transport; legacy entrypoints never start its SDK connection.

## Layers

**Acquisition:**
- Purpose: fetch hot lists, RSS, and specialized AI sources.
- Location: `trendradar/crawler/`, `trendradar/ai_frontier/sources/`, and wrappers in `trendradar/sources/`.
- Depends on: requests, aiohttp, feedparser, BeautifulSoup, and public services.
- Used by: main crawler, AI Frontier CLI, and MCP crawl tool.

**Domain and analysis:**
- Purpose: represent content, build/rank Stories, analyze security evidence, and provide bounded local answers.
- Location: `trendradar/core/models/`, `trendradar/intelligence/`, `trendradar/ai/`,
  `trendradar/domains/security/`, `trendradar/storage/base.py`, and `trendradar/ai_frontier/sources/base.py`.
- Constraint: `ContentItem` is canonical input, while `NewsItem`, `RSSItem`, and `AIItem` remain required compatibility contracts.

**Application orchestration:**
- Purpose: order pipeline stages and choose mode-specific behavior.
- Location: main/AI Frontier entrypoints, `mcp_server/server.py`, and
  `trendradar/integrations/feishu/__main__.py`.
- Depends on: acquisition, services, storage, reports, and notifications.

**Persistence and output:**
- Purpose: retain crawl/Story/Assistant history, detect new items, render reports, and push messages.
- Location: `trendradar/intelligence/storage.py`, `trendradar/storage/`, `trendradar/report/`, `trendradar/integrations/feishu/`, and `trendradar/ai_frontier/storage.py`.

## Data Flow

### Main Crawl Path

1. `load_config()` builds normalized configuration and `AppContext` (`trendradar/__main__.py`), selecting `--scope {all,general,hotboard,rss,security}` (or `TRENDRADAR_MAIN_SCOPE`; production `collect-main` runs `general` while `collect-security` runs `security` every four hours).
2. Per-platform/per-feed adapters reuse `DataFetcher` and `RSSFetcher`, then normalize to `ContentItem`. Undated RSS items (`published_time=None`) expire past `canonical.collected_at + max_age_days`, and quiet valid RSS feeds (`upstream_fetched_count > 0`) report `healthy`.
3. Deduplication writes canonical items plus observations to `intelligence.db` and projects the raw records back to legacy groupings.
4. Canonical titles resolve before Story publication; pending items cannot enter clustering context. Hotboard and RSS defer Story derivation (`process_stories=False`) and merge into a single `general` pass via `finalize_stories_best_effort`.
5. `StorageManager` persists legacy history and existing analyzers/renderers produce reports. The independent Lark Scheduler registers new Stories and freezes payloads for delivery.

### AI Frontier Path

1. `build_sources()` constructs the configured enabled subset of seven `AISource` types (`HackerNewsSource` uses Algolia `search_by_date` with `created_at_i` bounds; `OfficialBlogSource` supports `feed_url`/XML auto-detection; `YouTubePodcastSource` supports per-feed `enabled: false`).
2. With intelligence enabled, one wrapper adapter runs per enabled top-level source; existing classes retain internal fan-out.
3. Items are filtered by `freshness_hours` before `intelligence.db` persistence and processed with `story_domain="ai"`; all fresh Story candidates resolve titles before publication, including candidates outside the HTML cap.
4. Projected `AIItem` records reuse translations for compatible storage, score filtering and HTML; the collector never sends. Failed translations retain originals without a second report-time call.

### Story Processing

Story context follows the input event-time range expanded by the clustering window,
not a fixed recent-data cap (`StoryService._context_items` is never truncated).
Already-clustered non-`security` canonical items older than `time_window_hours`
route to O(1) `_refresh_settled_stories` (`last_activity_at` and Importance refresh)
while `security` retains cross-window CVE bridging; `upsert_story_batch` skips
unchanged `clusters`/`stories`/`story_members` writes. Candidate generation streams
one indexed list per item while preserving relationship and union semantics; dense
comparisons can remain quadratic. See the [performance contract](../../docs/intelligence.md#clustering-performance-contract).

### MCP Request Path

1. FastMCP receives a stdio or HTTP tool call in `mcp_server/server.py`.
2. The registered service/tool object validates parameters and reads SQLite/config data or triggers a crawl.
3. The tool returns structured dictionaries or formatted text to the MCP client.

### Local Assistant Path

1. `AssistantService` validates principal, request, optional owned Session, UTC range, and limits.
2. `LocalRetriever` reads bounded Story/ContentItem evidence from the caller-owned unified storage.
3. The optional shared `GeminiClient` may synthesize text or request one of three registered local
   read tools; citations are accepted only from server-built evidence in the current turn.
4. Missing or failed Gemini returns deterministic local evidence and persists one complete,
   idempotent user/assistant turn.

### Feishu Path

1. The official SDK callback validates the envelope, configured identities and chat/mention scope
   before parsing content.
2. Authorized prepared messages are persisted before entering a bounded worker queue;
   startup recovery and ongoing polling recover eligible durable work (`EventLedger.pending_events`
   uses a read-only idle precheck, and standalone Worker `poll_pending` bounds native `SQLITE_BUSY`
   retries when `in_transaction` is false). The worker rechecks authorization.
3. The event ledger claims `event_id`; completed duplicates are suppressed without another Lark
   send or Assistant turn, while failed delivery retries a saved reply. Media downloads are
   bounded and image bytes stay in memory.
4. Chat-scoped hashed principals/sessions call the existing Assistant and static tools.
5. Replies, instant Story posts and optional daily digests use persisted leases/checkpoints; reconnect attempts have cooldown. Saved payloads are never rewritten for localization.
   These local guarantees cannot make provider acceptance and SQLite commits atomic. See
   [Lark limits](../../docs/intelligence.md#lark-assistant).

### Research And Operations

Assistant can use the optional `research_external` tool only through the named
ResearchGateway capabilities. External results are bounded, untrusted evidence
and do not enter the ingestion database. Production operations separate Bot,
Worker and one-shot Scheduler roles. A fixed root-owned installer loads trusted
configuration; durable deployment/restore transactions gate acceptance of work.
See [deployment contracts](../../docs/deployment.md) and
[current acceptance gaps](../../docs/handoff/current.md).

Only `scheduler-once` uses the deferred SDK client; it imports the SDK on a real
send while Bot/Worker construction stays unchanged. Frozen batches, UUIDs and
chunk checkpoints still own retry behavior. Lazy import removes idle cost, not
the SDK working memory needed during sending.

**State Management:**
- SQLite files are the persistent state; date folders partition core news/RSS data while AI Frontier uses one database.
- `output/intelligence.db` schema v7 stores canonical content, observations, source runs, Stories,
  memberships, Assistant sessions/messages, and additive event/daily/instant-delivery ledgers;
  legacy stores remain current read authority.
- `AppContext` caches collaborators per process, and MCP uses an in-process cache singleton.
- Production state stays on the VPS with local SQLite snapshots; GitHub manual diagnostics may use caches, which are not backups.

## Key Abstractions

**StorageBackend / StorageManager:**
- Purpose: select local or remote persistence without changing orchestration.
- Examples: `trendradar/storage/base.py`, `trendradar/storage/local.py`, `trendradar/storage/remote.py`.
- Pattern: strategy plus facade.

**AISource / AIItem:**
- Purpose: normalize specialized AI sources for the AI Frontier pipeline.
- Examples: `trendradar/ai_frontier/sources/base.py` and sibling source modules.
- Pattern: async adapter interface plus dataclass DTO.

**SourceAdapter / ContentItem:**
- Purpose: provide one failure-isolated normalization boundary across existing source implementations.
- Examples: `trendradar/sources/base.py`, `trendradar/core/models/`, and `trendradar/intelligence/runner.py`.
- Pattern: generic adapter plus canonical DTO and compatibility projections.

**IntelligenceStorage / Deduplicator:**
- Purpose: preserve canonical identity, source evidence, run health, and idempotent historical import.
- Examples: `trendradar/intelligence/storage.py` and `trendradar/intelligence/deduplicate.py`.
- Pattern: transactional local SQLite repository plus deterministic matching policy.

**GeminiClient / AssistantService / ToolRegistry:**
- Purpose: isolate provider behavior and expose bounded, grounded local intelligence conversation.
- Examples: `trendradar/ai/client.py`, `trendradar/ai/assistant.py`, and `trendradar/ai/tools.py`.
- Pattern: provider boundary plus principal-scoped application service and deny-by-default registry.

**AppContext:**
- Purpose: centralize configuration-dependent collaborators and utility calls.
- Example: `trendradar/context.py`.
- Pattern: application context/service locator.

## Entry Points

**Main crawler:**
- Location: `trendradar/__main__.py`.
- Triggers: `python -m trendradar`, console script, GitHub Actions, or Docker cron.
- Responsibilities: complete scheduled collection-to-notification batch.

**AI Frontier:**
- Location: `trendradar/ai_frontier/__main__.py`.
- Triggers: `python -m trendradar.ai_frontier` or its scheduled workflow.
- Responsibilities: focused AI-source collection, canonical Story publication and HTML report.

**MCP:**
- Location: `mcp_server/server.py`.
- Triggers: `trendradar-mcp`, stdio client, or HTTP server.
- Responsibilities: query and management tools over stored data.

**Feishu:**
- Location: `trendradar/integrations/feishu/__main__.py`.
- Triggers: `python -m trendradar.integrations.feishu`; disabled unless explicitly configured.
- Responsibilities: SDK lifecycle, bounded event handling, Assistant replies and daily scheduling.
- `--check` validates settings without network access or opening SQLite, not live tenant readiness.

## Architectural Constraints

- **Concurrency:** the main hot-list crawl is synchronous; core RSS and AI Frontier use asyncio/aiohttp, and blocking parsing is selectively sent to threads.
- **Resource model:** batch jobs load collections in memory; Feishu adds a bounded in-process
  worker queue, not an external queue service. Keep SQLite transactions and provider calls bounded.
- **Relative paths:** several entry points assume the repository/application root contains `config/` and `output/`.
- **Global state:** logging and MCP cache are module-level singletons in `trendradar/utils/logging.py` and `mcp_server/services/cache_service.py`.
- **Compatibility:** SQLite and low-maintenance single-user deployment are explicit constraints; do not introduce PostgreSQL, vector DB, or Kubernetes in the current milestone.
- **Rollback:** `INTELLIGENCE_ENABLED=false` must bypass adapters; a unified-store failure must preserve already-fetched legacy output without an upstream refetch.

## Anti-Patterns

### Interface Backflow Into Core

**What happens:** a transport or MCP tool imports its policy into a core service, making the core
depend on an optional interface.
**Why it's wrong:** core runtime availability and security boundaries would depend on transport code.
**Do this instead:** keep Gemini/Assistant ownership in `trendradar/ai/`; Feishu and MCP may call
core services but never become their dependencies.

### Transitional Dual Persistence

**What happens:** canonical writes run beside three legacy schemas and some downstream normalization/deduplication remains subsystem-specific.
**Why it's risky:** mismatched stage ordering or identity rules can make canonical and rendered results diverge.
**Do this instead:** keep parity and rollback tests, migrate one consumer at a time, and retain legacy readers until each replacement is verified.

### Monolithic Orchestrators

**What happens:** `trendradar/__main__.py` and multiple MCP tool modules combine policy, data transformation, I/O, and presentation.
**Why it's wrong:** changes have broad blast radius and are difficult to unit test.
**Do this instead:** extract application services by pipeline stage and keep entry points as composition roots.

## Error Handling

**Strategy:** best-effort batch processing with retries and partial-failure logging.

**Patterns:**
- Typed exceptions and `BatchResult` exist in `trendradar/core/exceptions.py`.
- Source failures are isolated with `asyncio.gather(..., return_exceptions=True)` in AI Frontier.
- Legacy modules frequently catch broad `Exception`, log/print, and return sentinel values.

## Cross-Cutting Concerns

**Logging:** structlog is standard in newer `trendradar` code; MCP and legacy paths mix direct prints.
**Validation:** MCP uses explicit validators; YAML configuration is mostly defaulted and normalized rather than schema-validated.
**Authentication:** Assistant sessions enforce principal ownership. The opt-in Phase 5 Feishu
transport denies unmatched configured identities before content parsing, media, Assistant or
Gemini. Group messages require the configured bot mention. MCP HTTP still relies on deployment
isolation. See `docs/intelligence.md` and Phase 5 `VERIFICATION.md` for the offline-tested boundary.

---

*Architecture reconciled: 2026-10-23; acceptance gaps are tracked separately.*
