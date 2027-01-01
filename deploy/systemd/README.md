# systemd templates

These units are deployment templates for the reference Linux layout. They are
not proof that a target host has been installed or that its resource limits
are correct.

Before installation, replace the release symlink and verify the target
interpreter, user, writable paths, environment files, SQLite version, and
existing schedules. Keep only one production scheduler for each collection
and notification scope. Validate syntax with `systemd-analyze verify` on a
Linux host, then run the role `--check` commands before enabling services.

`overrides/` holds project-owned drop-ins; copy each to the matching
`/etc/systemd/system/<unit>.d/` path, run `systemctl daemon-reload`, restart the
timer, and confirm `systemctl show <timer> --property=TimersMonotonic` lists the
expected triggers with a finite `NextElapseUSecMonotonic`. An empty
`OnUnitActiveSec=` resets every base timer expression, including `OnBootSec=`;
without `OnActiveSec=` the timer stays `active (elapsed)` with no next trigger
after a boot or fresh unit load. Review any other local drop-in for that pattern.

The health unit opens databases with `mode=ro`, but it may write the database
directory: SQLite removes `-wal`/`-shm` when the last writer closes, and a reader
must then create `-shm`. Without that path, `ai_frontier.db` fails with
`database_read_failed:OperationalError`. Keep the control directory read-only.
Exit code 1 is a degraded snapshot, not a crash, so `SuccessExitStatus=1` keeps it
out of `systemctl --failed`; unhealthy (exit 2) still marks the unit failed.

The Bot and Worker share the same explicit `INTELLIGENCE_DB_PATH`. All service
units join `trendradar.slice`; review its initial resource limits against the
target VPS before enabling them. Bot and Worker set `MemoryLow=200M` so reclaim
under the slice's `MemoryHigh` takes collector page cache before swapping out the
interactive roles; the contract test keeps at least 100 MiB unprotected. That is
not a measured working-memory guarantee: the accepted 2026-11-10 workload still
showed collector/first-send swap churn. Evaluate combined resident and swap use,
CPU and major faults before changing the budget; see the
[performance record](../../docs/cpu-performance-fix-20261110.md). Bot owns the
WebSocket; Worker polls the durable EventLedger; Scheduler is a one-shot timer.
`TRENDRADAR_LOCK_DIR` points at `/run/trendradar`, and
`TRENDRADAR_CONTROL_DIR` points at `/var/lib/trendradar/control`; both must be
created for the service user before start. `PrivateTmp` therefore does not hide
the role locks or restore guard.

Install the root-owned controlled deployment and recovery entries before using the
GitHub workflow: copy `deploy/bin/trendradar-install-release` to
`/usr/local/sbin/trendradar-install-release` with mode `0750`, and install the
trusted `scripts/deploy/install_release.sh` at
`/usr/local/libexec/trendradar/install_release.sh` with mode `0750`,
`scripts/deploy/recover_release.py` at
`/usr/local/libexec/trendradar/recover_release.py` with mode `0750`, plus
`scripts/deploy/load_environment.py` at
`/usr/local/libexec/trendradar/load_environment.py` with mode `0644`. All reviewed
host helpers must be root-owned. The loader reads trusted `/etc/trendradar/common.env`;
caller exports cannot replace it. Keep interpreters outside the private
`/tmp` and `/var/tmp` namespaces. The
workflow uploads only the archive and manifest; it never uploads or executes a
release-provided installer through `sudo`.

## Scoped collection timers and collector wait policy

- `trendradar-collect-main.service` (`*:30:00`) defaults to `Environment=TRENDRADAR_MAIN_SCOPE=general`
  (also configurable in `collector.env`), running Hotboard and RSS ingestion with a single
  combined `general` Story clustering pass.
- `trendradar-collect-security.{service,timer}` (`OnCalendar=*-*-* 01/4:45:00`, `Persistent=false`)
  runs `--scope security` every four hours as a managed unit in `install_release.sh` and
  `recover_release.py`; pair it with `INTELLIGENCE_HEALTH_SECURITY_SOURCE_MAX_AGE_HOURS=8` in
  `common.env` and include `trendradar-collect-security.timer` in `TRENDRADAR_RESTART_UNITS`.
- `deploy/config/collector.env.example` keeps `TRENDRADAR_COLLECTOR_WAIT_SECONDS=0` (valid range
  `0..1800`; positive lock-wait timeout exits non-zero, while `0` preserves busy skip). The helper
  provides neither FIFO nor a durable pending queue; keep `0` in production while `D5` remains
  `BLOCKED`.
- Always check `systemctl show trendradar.slice -p DropInPaths,MemoryHigh,MemoryMax,CPUWeight` on a
  live host: the tracked `trendradar.slice` template specifies `512M/768M/50%` (`may_trial=false`
  offline), whereas the accepted VPS applies local `trendradar.slice.d/` overrides (`CPUWeight=20`
  and `736M/896M`). See the [current handoff](../../docs/handoff/current.md).
