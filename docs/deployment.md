# TrendRadar Deployment Runbook

This runbook describes the Linux VPS reference layout. The repository changes
and offline tests do not prove that a VPS is installed, reachable, or stable.
Fill the host-specific values from `python scripts/deploy/preflight.py --json`
before enabling any service.

The active implementation plan is [07-06](../.planning/phases/07-deployment/07-06-PLAN.md).
It supersedes the older model, notification, resource and offsite requirements.
Use Python 3.12 on the VPS. This release uses instant Lark delivery and local
backups only; offsite recovery and 48-hour observation remain separate open gates.

The [current handoff](handoff/current.md) records the active `p7-20261126-6c84d83`
(`6c84d83`) deployment, live collector timings and open acceptance boundaries. The
[2026-11-10 CPU report](cpu-performance-fix-20261110.md) preserves the prior
`p7-20261110-a13c84e` controlled deployment and recipient confirmation.
The [actual-gap handoff](phase7-actual-gap-evidence/HANDOFF.md) preserves earlier
installer/restore evidence; its pre-deployment status is historical.

## Layout and secrets

Use `/opt/trendradar/releases/<release-id>` for immutable code and its virtual
environment, `/opt/trendradar/current` for the selected release,
`/etc/trendradar` for non-secret YAML and role environment files, and
`/var/lib/trendradar` for runtime databases and reports. Keep restore guards
under `/var/lib/trendradar/control`, locks and heartbeats under
`/run/trendradar`, and local snapshots under
`/var/backups/trendradar`, and run the services as an unprivileged
`trendradar` user.

Copy the files in `deploy/config/` as templates. Put real `LARK_*`,
`GEMINI_API_KEY`, source credentials, and backup credentials into the relevant
systemd `EnvironmentFile`; never place them in YAML, a unit, a release archive,
health JSON, or logs. Set the same explicit
`INTELLIGENCE_DB_PATH=/var/lib/trendradar/output/intelligence.db` for Bot,
Worker, Scheduler, main collection, and AI Frontier.

Production templates set `INTELLIGENCE_REQUIRE_EXISTING=true` and
`INTELLIGENCE_SQLITE_SYNCHRONOUS=FULL`. Prepare both compatibility stores before
starting a role; role constructors only open an existing current-schema
`intelligence.db` and schema-v1 `ai_frontier.db` in this mode:

Run database preparation and snapshots as the service user with the same trusted
environment as the services. Restore preserves existing UID/GID/mode; new files
inherit the guarded database's metadata. Verify service-user access after
recovery rather than relying on a successful root-only integrity check.

```bash
python -m trendradar.ops database migrate \
  --database /var/lib/trendradar/output/intelligence.db --synchronous FULL
python -m trendradar.ops database check \
  --database /var/lib/trendradar/output/intelligence.db
python -m trendradar.ops database migrate \
  --database /var/lib/trendradar/output/ai_frontier.db \
  --kind ai_frontier --synchronous FULL
python -m trendradar.ops database check \
  --database /var/lib/trendradar/output/ai_frontier.db \
  --kind ai_frontier
```

## Preflight and installation

```bash
python scripts/deploy/preflight.py --json
systemd-analyze verify deploy/systemd/*.service deploy/systemd/*.timer
install -d -o trendradar -g trendradar /run/trendradar /var/lib/trendradar \
  /var/lib/trendradar/control
python -m trendradar.integrations.lark --role bot --check --config /etc/trendradar/config.yaml
python -m trendradar.integrations.lark --role worker --check --config /etc/trendradar/config.yaml
python -m trendradar.integrations.lark --role scheduler-once --check --config /etc/trendradar/config.yaml
```

Install the units only after checking their absolute interpreter and writable
paths. Enable `trendradar-bot.service`, `trendradar-worker.service`, the
Scheduler/collector timers, and the read-only health timer one at a time.
Stop old Actions, cron, Docker, or combined Bot schedules before enabling the
same production scope on VPS. The templates do not perform that cutover.

## Roles and operations

Bot owns the Lark WebSocket and durably records authorized events. Worker polls
the existing `EventLedger`, claims work, sends replies, and reuses
saved replies after failures. Scheduler runs one `DeliveryScheduler.tick()` and
exits. The no-role command remains combined mode for local compatibility.

Set `LARK_DELIVERY_MODE=instant` with the authorized target. The scheduler timer
template checks every 60 seconds without changing collector frequency. The host
accepted on 2026-11-10 uses an existing five-minute drop-in for scheduler and
health timers. Inspect `systemctl list-timers --all 'trendradar-*'` and effective
drop-ins rather than assuming the template interval. At most 20 new
Stories are registered per batch; overflow remains eligible for subsequent ticks.
Delivery uses persisted payloads and chunk checkpoints. Do not run daily delivery
as a second sender. Configure the ordered `GEMINI_MODELS` list in `common.env` for
shared inference (collectors' Story wording/digests and default Assistant routing).
Because `trendradar-worker.service` loads `worker.env` after `common.env` (and before
`release.env`), setting `GEMINI_MODELS` in `/etc/trendradar/worker.env` overrides Lark
Assistant conversations exclusively without affecting collectors or `load_environment.py`
(which validates only `common.env`); check the [current handoff](handoff/current.md)
for the live host's effective `common.env` and `worker.env` overrides. Title
translation uses a separate fixed route, `gemini-3.1-flash-lite` then one attempt on
`gemini-3.5-flash-lite`, with the same key. It never inherits `GEMINI_MODELS`; when both
fail the original is retained without switching to Gemma.

New instant batches use Lark `post` rich text: batch count, source groups and numbered
linked headlines. Each Story has one source link; detailed evidence remains in reports.
Posts split only between entries and are saved as versioned string snapshots in the
existing outbox. No schema migration is needed. Previously saved text batches still
send as text with their original content, UUID and checkpoint. Roll back to an older
renderer only after pending rich-text batches have drained, or retain the new decoder;
older clients do not understand the new post snapshot format.

### Title Translation Release

Main and AI Frontier collection resolve canonical titles before publishing Stories;
the Scheduler does not translate. Inspect `metadata.title_translation` and
`title_translated`, the Story title and saved post together. Chinese legacy HTML
or a successful model probe alone does not prove translated delivery. Pending
translation metadata blocks publication; a recorded failure permits original text.
See the [pipeline contract](intelligence.md#title-translation-before-publication).

The first production rollout of this repair was `p7-20261023-28e7283`; see the
[Phase 7 handoff](phase7-release-20261023/HANDOFF.md) for the recorded deployment
and owner-confirmed Chinese-title receipt. For any future translation release, hold
the Scheduler while reviewing unregistered historical Stories and completing the
first collection. Records outside the current feed window are not automatically
repaired. Do not clear delivery ledgers, edit frozen payloads or requeue previously
delivered English posts. The repair added no schema migration; strict v7 checks remain.

```bash
systemctl status trendradar-bot trendradar-worker
journalctl -u trendradar-bot -u trendradar-worker -n 200 --no-pager
python -m trendradar.ops health --config /etc/trendradar/config.yaml --json
systemctl restart trendradar-worker
```

`--check` is offline and does not create the database. Health is read-only and
returns exit code 0 for healthy/disabled, 1 for degraded, and 2 for unhealthy.
It must report a missing or incompatible database; it must not silently create
an empty one.

### Scoped collectors, lock wait, and cadence health

`python -m trendradar` supports `--scope {all,general,hotboard,rss,security}` (defaulting
to `TRENDRADAR_MAIN_SCOPE` or `all`). In the reference systemd topology deployed with
`p7-20261126-6c84d83`:

- `trendradar-collect-main.service` (`*:30:00`) sets `Environment=TRENDRADAR_MAIN_SCOPE=general`
  (mirrored in `deploy/config/collector.env.example`), running Hotboard and RSS ingestion
  followed by a single combined `general` Story clustering and report pass.
- `trendradar-collect-security.{service,timer}` (`OnCalendar=*-*-* 01/4:45:00`,
  `Persistent=false`) runs `--scope security` every four hours outside the hourly hot path.
- `trendradar-collect-ai.service` (`00/2:00:00`) runs `python -m trendradar.ai_frontier`
  with `story_domain="ai"` isolation.
- `INTELLIGENCE_HEALTH_SECURITY_SOURCE_MAX_AGE_HOURS` (`1..168`, set to `8` in
  `deploy/config/common.env.example` and production `/etc/trendradar/common.env`) aligns
  `security:*` readiness freshness with the four-hour timer while keeping
  `INTELLIGENCE_HEALTH_SOURCE_MAX_AGE_HOURS=4` for `newsnow:*`, `rss:*`, and `ai_frontier:*`.

All three collectors serialize through the shared OS `collector.lock`.
`TRENDRADAR_COLLECTOR_WAIT_SECONDS` defaults to `0` and accepts only finite values in
`0..1800`: `0` preserves immediate busy skip (`ai_frontier` busy exit `0` is a skip,
not a completed run), whereas a positive value polls up to the deadline on confirmed OS
lock contention, checks maintenance guards before and after acquisition, never replays a
failed collection body, and exits non-zero on timeout. This helper is neither a FIFO nor a
durable pending queue; `D5` remains `BLOCKED` (`collector-pending-plan.md` in `origin/master`
`docs/evidence/resource-remediation-20261111/` is unimplemented), so keep
`TRENDRADAR_COLLECTOR_WAIT_SECONDS=0` in production unless separately reviewed.

## Release and rollback

Build and inspect one artifact before installation:

```bash
python scripts/deploy/build_release.py --output-dir dist --release-id RELEASE_ID
python scripts/deploy/create_manifest.py \
  --artifact dist/trendradar-RELEASE_ID.tar.gz \
  --output dist/RELEASE-MANIFEST.json --release-id RELEASE_ID
```

Install into a new release directory, run offline checks, and keep the old
`current` target. Before any schema or configuration change, stop all writers
and create a complete snapshot:

```bash
python -m trendradar.ops backup create \
  --root /var/lib/trendradar/output \
  --destination /var/backups/trendradar/local \
  --release-id RELEASE_ID
```

With `--root`, the backup includes `intelligence.db`, `ai_frontier.db`, and
all existing date-partitioned `output/news/*.db` and `output/rss/*.db` files.
Each database is copied through SQLite Online Backup API and validated before
the manifest becomes complete. If `TRENDRADAR_OFFSITE_ENABLED=true`, the
backup unit runs `scripts/deploy/offsite_backup.py` after the local snapshot;
configure `RESTIC_REPOSITORY` and `RESTIC_PASSWORD_FILE` in `backup.env`.

For this deployment set `TRENDRADAR_OFFSITE_ENABLED=false` in `common.env` and
`backup.env`. Readiness still requires a fresh local snapshot, but does not
require an offsite receipt. The hourly backup unit applies managed retention:
by default 24 hourly, 7 daily and 4 weekly snapshots in Asia/Shanghai
(`TRENDRADAR_BACKUP_KEEP_HOURS/DAYS/WEEKS`). A capacity guard then removes the
oldest managed snapshots while they exceed `TRENDRADAR_BACKUP_MAX_MIB` (0 = no
budget) or free disk is below `TRENDRADAR_BACKUP_MIN_FREE_PERCENT` (default 10),
always keeping the newest two. Invalid values fail the backup before a snapshot
is written. Only snapshots explicitly marked retention-managed are pruned; manual
snapshots and historical recovery evidence are preserved but still occupy disk.
Local backups do not protect against host loss.

The backup tool uses SQLite Online Backup API, validates each snapshot, and
writes a manifest only after every requested database succeeds. It does not
copy an active `.db`/WAL pair directly. Snapshot files are stored as
self-contained rollback-journal databases (the services switch a restored file
back to WAL when they open it), so read-only validation leaves no `-wal`/`-shm`
sidecars that would make retention skip the snapshot. Restore into a new directory first:

```bash
python -m trendradar.ops backup restore \
  --snapshot /var/backups/trendradar/local/BACKUP_ID \
  --destination /var/lib/trendradar-restore/BACKUP_ID \
  --guard-database /var/lib/trendradar/output/intelligence.db \
  --max-age-hours 26
```

Restore automatically creates a persistent guard after the snapshot has passed
checksum validation. It does not overwrite the live database. A complete
switch is an explicit, guarded operation and preserves the pre-restore copy:

```bash
python -m trendradar.ops backup activate \
  --restored /var/lib/trendradar-restore/BACKUP_ID \
  --database /var/lib/trendradar/output/intelligence.db \
  --root /var/lib/trendradar/output
```

Activation records a UTC recovery cutover. Events with a provider creation
time before that point, or with no provider creation time, remain as retained
evidence and are quarantined instead of invoking Gemini or sending a reply.
The same cutover blocks a not-yet-confirmed old delivery window. Clear the
maintenance guard only after review; clear the cutover separately when the
replay boundary is deliberately closed:

```bash
python -m trendradar.ops maintenance clear \
  --database /var/lib/trendradar/output/intelligence.db
python -m trendradar.ops maintenance clear \
  --database /var/lib/trendradar/output/intelligence.db \
  --clear-recovery-cutover
```

Inspect schema, stories, sessions, event states, delivery checkpoints and
configuration before accepting new work. A restore is guarded operational
work: do not mark uncertain external sends as pending automatically, and do
not reconnect the Bot until the duplicate/replay boundary is reviewed. The
guard is persistent and survives process/release restarts:

```bash
python -m trendradar.ops maintenance enter \
  --database /var/lib/trendradar/output/intelligence.db \
  --reason "restore verification"
python -m trendradar.ops maintenance status \
  --database /var/lib/trendradar/output/intelligence.db
# inspect and validate the isolated restore, then explicitly clear the guard
python -m trendradar.ops maintenance clear \
  --database /var/lib/trendradar/output/intelligence.db
```

While the guard exists, new Bot intake, Worker consumption, Scheduler sends,
and collection roles are blocked. Clear it only after the restored database,
authorization, target and uncertain-delivery window have been reviewed.

## Release and deployment workflow

`phase7-release.yml` builds the artifact and manifest; tag runs also publish a
GitHub Release. `phase7-deploy.yml` is a separate manual workflow with a
GitHub Environment approval gate. It packages the selected ref, verifies the
artifact SHA on the host, runs the explicit migration and keeps the old release.
Before the business boundary, failure may restore the complete pre-release snapshot;
after resume, failed readiness retains protection for controlled recovery. A
symlink-only rollback is not recovery. Configure
`TRENDRADAR_DEPLOY_HOST`, `TRENDRADAR_DEPLOY_USER`,
`TRENDRADAR_DEPLOY_PATH`, and `TRENDRADAR_DEPLOY_SSH_KEY` as Environment
secrets. No deploy is implicit on push.

### Workflow control ref and immutable content

The branch selected by `gh workflow run --ref` controls the workflow definition
and must satisfy the production Environment branch policy. The separate `-f ref=`
input selects the application content to validate and package. Verify both; the
run's control-branch SHA alone does not identify the deployed artifact.

The successful 2026-11-10 (`a13c84e7342c4953b4a65d997d1cd3bbf4a54174`) and
2026-11-26 (`6c84d839b8e43fe48d40b65c78a93716d39fb151`, `p7-20261126-6c84d83`)
deployments both used the allowed control branch `fix/phase7-lark-routing-20261023`
with `-f ref=<full-commit-sha>`. A preceding run from `master` passed
artifact validation but was rejected by branch policy before SSH. Do not change
protection rules to get past that rejection. Recheck actual policy and compare
workflow definitions before a future release; this dated branch is not a permanent default.

After scoped owner authorization, complete the normal required-reviewer gate only
after strict source/queue/backup readiness passes. The fixed trusted entry still
owns quiesce, snapshots, migrations, resume and finalize. Keep failed attempts and
transaction records. Deployment, service acceptance and recipient confirmation
are separate results; none permits replaying historical completed batches.

The target must pre-install the root-owned controlled entries
`/usr/local/sbin/trendradar-install-release` and
`/usr/local/sbin/trendradar-recover-release`, backed by the reviewed
`/usr/local/libexec/trendradar/install_release.sh`,
`/usr/local/libexec/trendradar/recover_release.py`, and
`/usr/local/libexec/trendradar/load_environment.py`, before the workflow is
enabled (and before introducing new managed units such as
`trendradar-collect-security.{service,timer}`). Both `install_release.sh` and
`recover_release.py` include `trendradar-collect-security.{service,timer}` in
managed quiesce/resume sets, and `recover_release.py --refresh-sources` dispatches
`--scope security`, `ai_frontier`, and `--scope general` separately. Staging inputs
passed to `trendradar-recover-release` must be root-owned (`0:0`, non-group/world-writable);
files uploaded by `DEPLOY_USER` under `/srv/trendradar/incoming/` are rejected by
`load_environment.trusted_file` until staged into a root-owned directory.
The workflow transfers only the release archive and manifest and
invokes the fixed installer through `sudo`; a release archive cannot replace the
installer or recovery controller used to change the host.

Provision the reviewed host helpers as root:

```bash
install -d -o root -g root -m 0755 /usr/local/libexec/trendradar
install -o root -g root -m 0750 deploy/bin/trendradar-install-release /usr/local/sbin/trendradar-install-release
install -o root -g root -m 0750 scripts/deploy/install_release.sh /usr/local/libexec/trendradar/install_release.sh
install -o root -g root -m 0750 scripts/deploy/recover_release.py /usr/local/libexec/trendradar/recover_release.py
install -o root -g root -m 0644 scripts/deploy/load_environment.py /usr/local/libexec/trendradar/load_environment.py
```

The entry parses root-owned `/etc/trendradar/common.env` as data and sanitizes
the installer environment; caller exports are not the production configuration.
Its file and ancestors must not be writable by group/others. Use the template's
single-line assignments, absolute paths and `FULL` SQLite policy. Missing or
invalid configuration fails before deployment. The loader intentionally supports
a constrained subset of EnvironmentFile syntax, without shell expansion.

## Phase 7 remediation controls

The release artifact contains pyproject.toml, the complete trendradar and
mcp_server packages, deployment scripts and dependency declarations. The
installer creates the release virtual environment, installs
`build-requirements.lock` and the exact `requirements.lock` set, then installs
the application with `pip install --no-build-isolation --no-deps .`.
The build lock pins pip, Hatchling and its resolved build dependencies; the
backend is also pinned in `pyproject.toml`. The opt-in Linux empty-venv artifact
installation passed, including `pip check` and outside-checkout smoke, using a
dirty fixture at that checkpoint. Clean CI, archive installation and controlled
deployment subsequently passed for `a13c84e`; see the current handoff. New revisions
still require their own exact-content evidence.
Installation must not depend on the checkout remaining on
`PYTHONPATH`. Run
scripts/deploy/release_smoke.sh <release-venv-python> <release-root> from a
temporary working directory before accepting a Linux artifact.

scripts/deploy/install_release.sh records prepare, acquire, quiesce, snapshot,
migrate, switch, pre_resume, resume, verify and finalize in
/var/lib/trendradar/control. It takes a host lock, refuses an existing restore
guard or unfinished deployment transaction, snapshots all discovered databases,
explicitly migrates the unified and AI stores, and only starts units that were
active before the release or are supplied through TRENDRADAR_RESTART_UNITS /
TRENDRADAR_INITIAL_UNITS. A failure before the business boundary may restore
the complete pre-release snapshot. After resume, the installer retains
maintenance protection and reports manual rollback; a symlink change alone is
never reported as a successful recovery.

The deploy workflow tests and packages one immutable checkout, then deploys
that artifact without a second checkout. It requires the protected
TRENDRADAR_DEPLOY_KNOWN_HOSTS secret and strict host-key checking. The
installer writes /etc/trendradar/release.env, which every service reads so
heartbeats and health identify the active release.

Readiness requires an accepting state for every expected role (`connected` for
Bot, `running` for Worker), matching release identity and fresh timestamps.
Required source runs cannot be empty. Queue waiting age comes from durable
original reception time, not a lease/retry timestamp. Ordinary health and the
production readiness gate retain different disabled/maintenance semantics.

Offsite restic uploads have a bounded process-tree timeout and write only a
redacted receipt bound to the local backup ID, manifest digest, snapshot data
time and remote snapshot ID. Health uses data_age_seconds for RPO and
upload_age_seconds for transfer freshness. Use
python -m trendradar.ops health --readiness --json for the production gate;
ordinary health retains the legacy disabled/maintenance exit semantics.

Interrupted multi-database restore activation leaves a recovery journal under
the stable control directory. Inspect it with
python -m trendradar.ops backup recovery-status --database ...; do not retry
or clear the guard until the source, destination, retained WAL/SHM files and
installed set have been reviewed.

Ordinary `maintenance clear` refuses an unfinished restore or unauthorized
deployment, including malformed records. After inspecting the journal and
pre-restore mapping, the recovery command rolls the interrupted activation back
and retains maintenance protection. Recovery validates target paths, snapshot
mapping/checksums and recorded file metadata before replacement, removes targets
that were originally absent, and supports repeated rollback:

```bash
python -m trendradar.ops backup recover --database /var/lib/trendradar/output/intelligence.db
```

Do not manually remove transaction files to unblock work. A durably finalized
deployment can be confirmed with `maintenance finalize-deployment --database ...`
only for the matching release/current symlink and passing health checks;
`confirm-deployment-rollback` requires a persisted pre-business-boundary rollback.
Historical assertion results and subsequent release evidence are linked in the
current handoff; new revisions need their own validation. Database movements fsync affected directories on
POSIX; journal directory-fsync error propagation and metadata failure paths
now have repair and focused fault-test evidence in the
[restore follow-up](phase7-actual-gap-evidence/restore-durability-20261014.json).
Nested runtime roots, malformed destinations/cutovers and repeated interrupted
rollback are covered there and in frozen v6 final regression. The
Bash installer suite previously passed 57 tests. Historical real-systemd RG-03
returned 9 passed/1 failed because service-UID rollback confirmation could not
read a root-owned 0600 restore guard. Automatic restore and activation now use
the service identity, and the rollback controller lease is renewed before
activation. Confirmation requires an explicit false business-boundary flag;
missing, null and numeric-false values fail closed. The repaired restart node
and expired-lease scenario pass focused regression. See the
[repair evidence](phase7-actual-gap-evidence/rg03-rollback-fix-20261014.json) for
exact scopes. Full v6 Linux regression includes all 11 current quiesce cases.
Abrupt-process tests
do not establish power-loss durability.

New installer records retain UTC `updated_at` for audit and use
`controller_lease_boottime_ns` for the 15-second controller lease. Linux
`CLOCK_BOOTTIME` includes suspension and is unaffected by wall-clock correction;
the boot ID, exact process start identity and permitted transaction stage still
have to match. Invalid, expired or future boottime values fail closed. Older
records without this field retain strict UTC-age validation. Do not edit either
timestamp or remove records to manufacture authorization.

## Publisher recovery (2026-10-23)

The `rss.feeds` entries support `transport: requests` for an explicitly selected
publisher; the default remains `aiohttp`. Blocking requests run off the event loop
under the existing concurrency limit and preserve timeout/proxy/error behavior.
EE Times uses this option because identical requests from the VPS returned 200
with requests and 403 with aiohttp. The remote filtering mechanism is unknown.

Yahoo Finance's former RSS URL returns 404. Its source now uses the public
`https://finance.yahoo.com/news/` listing with `format: yahoo_news`. Only recognized
article cards and Yahoo Finance article URLs are accepted; missing absolute dates
remain absent, and an unrecognized/challenge page fails the source. Existing
source IDs and deduplication are preserved.

HPCwire uses `https://feeds.feedburner.com/hpcwire`, whose feed metadata and article
links point to HPCwire. This covers the main publication, not just the former
AIwire subsection. The one-day article filter remains: the initial probe read ten
entries, all older than that window, so the adapter honestly reported degraded
with zero retained entries. Successful transport does not prove current content.
Production `/etc/trendradar/config.yaml` must receive these three feed changes;
installing application code alone does not replace the operator's configuration.

## Limits and open evidence

`deploy/systemd/trendradar.slice` puts Bot, Worker, Scheduler, collectors,
health and backup in one cgroup with initial `MemoryHigh=512M`,
`MemoryMax=768M`, `CPUQuota=50%`, and `TasksMax=128`. Measure CPU, memory, tasks, file
descriptors, disk and inode peaks on the target and adjust through a reviewed
release. If these limits cannot support the measured workload, pause activation.
Do not automatically expand the budget or alter unrelated services. The `.example` file remains a reference for hosts that need different
limits. Keep release interpreters outside `/tmp` and `/var/tmp`: `PrivateTmp=yes`
can hide them from service execution. Research and Lark are disabled in the
example configuration. Isolated systemd backup-unit defaults/overrides and
service-UID checks pass. Isolated role/timer lifecycle also passes final v6
regression. On the accepted VPS, inspect effective `/etc/systemd/system/trendradar.slice.d/`
drop-ins (`50-yield-to-proxies.conf` with `CPUWeight=20` and `60-memory-headroom.conf`
with `MemoryHigh=736M`, `MemoryMax=896M`) separately from the tracked `512M/768M`
template: over the first 17.32 hours on `p7-20261126-6c84d83` (through 2026-11-27T07:41Z,
18 `collect-main` runs at `p50=166.46s`, 9 `collect-ai` at `p50=54.54s`, 5 `collect-security`
at `p50=40.38s`), `collect-main` peak `RssAnon` dropped to 150.5 MiB (`0` collector swap),
slice single-core CPU duty dropped from 28.95% to 5.49%, and `PSI>=10%` dropped to 0.10%
while caching ~222 MiB of SQLite file pages (`94.33%` of samples `> 512 MiB`). Do not
attribute `736M` results to the `512M` template or close DEPL-05 before the full 48-hour
window completes. Current open gates are in the [handoff](handoff/current.md); the
[older matrix](phase7-acceptance.md) retains its historical scope.

### CPU and memory pressure diagnosis

Read service accounting and cgroup counters (including slice drop-ins) before changing limits:

```bash
systemctl show trendradar.slice -p CPUQuotaPerSecUSec -p CPUWeight -p MemoryHigh -p MemoryMax -p DropInPaths
systemctl show trendradar-bot.service trendradar-worker.service trendradar-collect-main.service \
  -p Id -p MainPID -p MemoryLow -p MemoryCurrent -p MemorySwapCurrent -p CPUUsageNSec
journalctl -u trendradar-collect-main.service -g 'Story clustering candidates|Consumed' --no-pager
```

Compare completed rounds separately from interrupted work. `comparison_cpu_seconds`
is process CPU, including kernel work; it is not elapsed time or total collection
CPU. Correlate `memory.events`, `memory.pressure`, major faults and swap with role
overlap. MemoryLow on two SDK-heavy roles does not prove enough collector or sender
working memory remains under the slice limit. Use the [measured report](cpu-performance-fix-20261110.md)
before proposing a budget change; do not silently alter quotas during acceptance.

Read production SQLite as its service UID with `mode=ro` and the effective trusted
environment. A root read can create root-owned WAL/SHM and break writers; read-only
SQL is not a guarantee of zero filesystem side effects. Never open the live database
with a constructor that migrates schemas for a diagnostic query.
