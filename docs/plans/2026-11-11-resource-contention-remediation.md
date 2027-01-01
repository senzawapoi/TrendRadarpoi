# TrendRadar 资源争用与采集可靠性修复 Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** 用可复算证据与最小改动，消除已确认的 AI 锁忙漏采和 Worker 空轮询写锁问题，判明剩余 SQLite 异常及内存争用，保持同机其他程序与既有投递语义。

**Architecture:** 保留独立 Bot、Worker、Scheduler 和两个采集入口，复用现有 OS 锁、SQLite、systemd 与只读监控。先补诊断和行为复现，再优化空轮询、为采集增加有界等待；额外重试与资源调参均通过证据门槛后单独实施。不引入新队列平台、数据库 schema、监控平台或 SDK 升级。

**Tech Stack:** Python 3.10+（生产/本地验收 3.12）、SQLite WAL、fcntl/msvcrt、systemd/cgroup v2、pytest、Ruff、现有 GitHub CI 与固定受控安装器。

---

## 0. 执行边界与材料

> 执行更新（2026-11-26）：本计划的 Task 1–7 已与数据采集架构重构合并至 [PR 24](https://github.com/senzawapoi/TrendRadarpoi/pull/24)（`master` 提交 `6c84d839b8e43fe48d40b65c78a93716d39fb151`），并作为 `p7-20261126-6c84d83` 部署上线；`D5` 正值采集等待与 Task 6 内存扩容未启用（保持 `TRENDRADAR_COLLECTOR_WAIT_SECONDS=0`、`may_trial=false`），48 小时观察与其余未闭环项以[当前交接](../handoff/current.md)为准，请勿重复执行下述初始化克隆命令。

本计划编写于 2026-11-11；只编写计划，不代表已执行代码修复、提交或生产操作。

- 基线：`a13c84e7342c4953b4a65d997d1cd3bbf4a54174`，已部署 release `p7-20261110-a13c84e`。
- 计划工作树：`C:/Users/DELL/Desktop/TrendRadarpoi-resource-plan-20261111`，分支 `plan/resource-remediation-20261111`。
- 现役交接/本地证据树：`C:/Users/DELL/Desktop/TrendRadarpoi-deploy-checkpoint-20261027`，含尚未提交的文档整理；不整树覆盖、不重置、不混入修复提交。
- 原始 `TrendRadarpoi-master` 是 dirty/UAT 历史树，不作为发行源码。
- 先读现役树的 `WORKSPACE.md`、`docs/handoff/current.md`、`docs/deployment.md`、`docs/intelligence.md`、`docs/monitoring.md`、`.planning/codebase/{ARCHITECTURE,CONCERNS,TESTING}.md`。
- 方法技能：@systematic-debugging、@test-driven-development、@verification-before-completion。仅在明确授权提交时执行每个 Task 的提交步骤；本计划不自动授权 commit/push/merge/deploy。

### 已知事实与未证明的解释

证据位置均在现役树的 `output/monitoring-review-20261111/`：

| 内容 | 原始材料/结论 | 边界 |
| --- | --- | --- |
| 连续资源样本 | `samples.jsonl*`、`analysis.json`；正式版本 953 条，01:00–16:52，无 >90s 缺口 | 不含 48h，采样峰值不等于真实瞬时峰值 |
| 压力 | 361/953 样本 PSI some avg10 >=10%；swap 峰值644.6MiB；主机可用内存最低736.3MiB | 支持争用假说，不单独证明唯一根因 |
| 主采集 | `runtime-events.json`，16轮完成，wall中位37.2min，最长54.5min | 不同输入，不是同输入A/B |
| AI | 02:00–16:00八次全部因collector.lock忙跳过 | 源码与journal一致，已确认执行缺失 |
| Worker | 00:53、01:00两次OperationalError退出；systemd恢复 | 未记录SQLite子码，不能断言两次一定都是BUSY |
| 健康 | `recent-health.json`：16:56普通health degraded，四个AI来源stale；投递backlog/failed/expired均0 | 不是strict readiness通过；服务端完成不等于全部客户端收件 |
| SDK | `output/monitoring-20261111/sdk-import-local.json`，1.7.3纯导入加载约1万个模块 | WSL峰值不能直接当作VPS可释放内存 |

`output/monitoring-review-20261111/REPORT.md` 已发现中文编码损坏，**不作为权威材料**；数字以原始JSON、journal提取、源文件哈希及可重复脚本为准，修复报告须有UTF-8断言。保留损坏原件用于追溯。

### 执行环境

以下 Bash 命令只在 **Ubuntu WSL2、本机原生Linux文件系统**执行，不在VPS运行测试。

```bash
export PYTHONDONTWRITEBYTECODE=1
unset PYTHONPATH
export PY=/var/lib/trendradar-p7-fix-20261023/venv312/bin/python
export SRC=/var/lib/trendradar-resource-20261111/source
export EVIDENCE=/mnt/c/Users/DELL/Desktop/TrendRadarpoi-deploy-checkpoint-20261027/output
```

执行阶段先创建原生Linux源码副本（目录已存在则检查，禁止覆盖/删除）：

```bash
test ! -e "$SRC"
install -d -m 0755 /var/lib/trendradar-resource-20261111
git -c safe.directory=/mnt/c/Users/DELL/Desktop/TrendRadarpoi-master/.git clone \
  --no-hardlinks --branch plan/resource-remediation-20261111 \
  /mnt/c/Users/DELL/Desktop/TrendRadarpoi-master/.git "$SRC"
cd "$SRC"
git switch -c fix/resource-remediation-20261111
test "$(git rev-parse HEAD)" = a13c84e7342c4953b4a65d997d1cd3bbf4a54174
"$PY" -B -c 'import pathlib,trendradar; print(pathlib.Path(trendradar.__file__).resolve())'
```

预期导入位于 `$SRC/trendradar`。Windows计划文件尚未提交，Git clone不自动包含它；从现役树复制**该计划单文件**供执行，不复制dirty源码或数据库。特权systemd测试用本机root运行；服务UID必须能遍历源目录，解释器继续保留在 `/var/lib`，不得放 `/tmp`。

## 决策门槛与完成定义

1. **D1 原因门槛：** 每项假说都有支持/反证/未知项；缺少错误子码时不能宣告Worker现场根因已证实。
2. **D2 代码门槛：** 对应缺陷修复前失败、修复后通过；保存真实失败输出。空轮询锁竞争可先在临时库独立证明，不把这个复现冒充两次线上异常的确切根因。
3. **D3 上线门槛：** exact-commit全量、特权CI、归档安装、维护与回退方案通过；strict readiness先满足。禁止放宽expected_sources或改stale阈值绕门禁。
4. **D4 资源门槛：** 先固定代码与输入；资源试验一次只改变一个因素。640MiB不是预先正确的答案；SDK重构也不是本计划默认实施项。
5. **D5 业务门槛：** 每次应执行任务都有执行/等待/合并/超时/失败说明；来源满足既有新鲜度要求；不把exit0当成功采集。保留Story身份、冻结载荷、UUID、授权和保存回复重试。
6. **D6 外部程序门槛：** 使用其他服务既有访问/错误日志或指标；只抽取耗时、状态码、计数，不导出URL/请求内容。缺少延迟基线时标为UNKNOWN，不能只由PID不变宣称无影响。

依赖：Task 1 → Task 2/3 → Task 4（条件项）；Task 1 → Task 5；Task 3/5 → Task 6；最终 Task 7 → Task 8。每项Step是一次短操作；长回归和48h观察分成启动、取证与判定步骤，不用长时间阻塞工具等待。

## Task 1: 固定证据与建立可复算的基线

**Files:**
- Create: `scripts/ops/__init__.py`（空文件）
- Create: `scripts/ops/resource_analysis.py`
- Create: `tests/deployment/test_resource_analysis.py`
- Modify: `.github/workflows/phase7-ci.yml`（立即登记新增deployment测试，避免动态CI覆盖检查回归）
- Create: `docs/evidence/resource-remediation-20261111/baseline.md`（只放脱敏结论与哈希）
- Local only: `output/resource-remediation-20261111/{input-manifest,baseline,trigger-audit}.json`

**Step 1: 保存输入清单。** 从现役证据树复制原始JSONL/journal提取到隔离证据目录，记录SHA256、字节数、采集截止时间、版本、boot token；不重启监控、不旋转生产日志、不打开业务库。先核对旧manifest：原始材料与派生分析脚本分别绑定，任何不一致单列原因并保留旧清单，不跳过校验伪称同一版本。重新查询现场时只输出显式白名单属性，过期快照不得当作实时状态。

**Step 2: 写失败测试。** 新建小型合成JSONL，不引用真实消息，至少覆盖下面三个断言：

```python
from scripts.ops.resource_analysis import interval

def test_pid_reset_never_becomes_negative_cpu():
    old = {"boot": "b", "pid": 1, "start": 10, "mono": 1., "cpu": 9.}
    new = {"boot": "b", "pid": 2, "start": 20, "mono": 61., "cpu": 1.}
    assert interval(old, new) is None

def test_missing_or_backwards_counters_are_unknown():
    old = {"boot": "b", "pid": 1, "start": 10, "mono": 1., "cpu": 9.}
    assert interval(old, {**old, "mono": 61., "cpu": 8.}) is None

def test_valid_interval_is_one_core_percent():
    old = {"boot": "b", "pid": 1, "start": 10, "mono": 1., "cpu": 9.}
    assert interval(old, {**old, "mono": 61., "cpu": 39.}) == 50.
```

**Step 3: 确认失败。**

```bash
"$PY" -B -m pytest tests/deployment/test_resource_analysis.py -q -p no:cacheprovider
```

预期新模块不存在或新行为未实现而失败，不能把fixture权限问题算作功能复现。

**Step 4: 实现最小计算内核及CLI。** 下面函数完整实现身份/计数边界，CLI使用 `--samples-dir --events-file --output`，只在离线副本上工作：

```python
from math import ceil, isfinite

def interval(old, new):
    if not old.get("boot") or not new.get("boot"):
        return None
    if any(type(row.get("pid")) is not int or row["pid"] <= 0
           or type(row.get("start")) is not int or row["start"] < 0
           for row in (old, new)):
        return None
    if any(old.get(k) != new.get(k) for k in ("boot", "pid", "start")):
        return None
    values = [old.get(k) for k in ("mono", "cpu")] + [new.get(k) for k in ("mono", "cpu")]
    if any(type(v) not in (int, float) for v in values):
        return None
    if any(not isfinite(v) or v < 0 for v in values):
        return None
    dt, dcpu = new["mono"] - old["mono"], new["cpu"] - old["cpu"]
    if dt <= 0 or dcpu < 0:
        return None
    return 100 * dcpu / dt

def percentile(values, q):
    values = sorted(values)
    if not values:
        return None
    if not 0 < q <= 1:
        raise ValueError("invalid quantile")
    return values[max(0, ceil(q * len(values)) - 1)]
```

CLI输出契约：`input_hashes`、`valid/excluded/malformed counts`、首末时间、间隔分布、版本/重启边界、样本压力占比、分组指标、完整采集轮次、预期触发与实际attempt对照。要求：

- 原始数据保留，不静默删坏行；重复键按 `(version, boot, monotonic)` 去重并报告冲突。
- `unit_probe_error` 非空、缺字段、计数重置均是UNKNOWN/排除原因，不补0。
- CPU/PSI/swap统计区分单位；swap页速率使用现场page size换算。
- 只有区间两端活动状态一致时才归入稳定分组；变更区间单独列transition。
- 从实际有效calendar和启动日志对照AI应执行时间，不用进程出现推断真实抓取。
- 无成功AI轮次时，明确说明未覆盖AI实际负载，不能把8次短暂锁忙进程当作AI负载基线。
- 修复生成报告的UTF-8路径，测试断言 `"采集"` 原样往返且不是 `"??"`；保留损坏旧报告。

**Step 5: 完善测试并复算。** 加入跨boot、缺身份、跨版本、乱序、残缺末行、负计数、NaN/Inf、transition、无请求量时p95=UNKNOWN测试；运行：

```bash
"$PY" -B -m pytest tests/deployment/test_resource_analysis.py -q -p no:cacheprovider
"$PY" -B -m scripts.ops.resource_analysis \
  --samples-dir "$EVIDENCE/monitoring-review-20261111" \
  --events-file "$EVIDENCE/monitoring-review-20261111/runtime-events.json" \
  --output output/resource-remediation-20261111/baseline.json
```

预期同一捕获区间复现953条正式样本、8次AI跳过、两次Worker失败；分组/P95算法变更须注明口径，不硬凑旧汇总。对照至少两个状态抽取手算样本验证结果。

**Step 6: 写假说表与提交候选。** 每行给出能推翻它的观测：memory.high回收、SDK常驻、轮询写锁、采集锁、steal/上游耗时分别列开。若获准提交：

```bash
git add scripts/ops/__init__.py scripts/ops/resource_analysis.py tests/deployment/test_resource_analysis.py docs/evidence/resource-remediation-20261111/baseline.md .github/workflows/phase7-ci.yml
git commit -m "test(ops): add reproducible resource and trigger baseline"
```

## Task 2: 补齐 SQLite 最小诊断，不提前决定重试

**Files:**
- Create: `trendradar/core/sqlite_errors.py`
- Modify: `trendradar/integrations/feishu/__main__.py:253-305,425-431`
- Create: `tests/integrations/feishu/test_sqlite_diagnostics.py`
- Read: `trendradar/integrations/feishu/ledger.py:220-279`、`trendradar/intelligence/storage.py:563-575`

**Step 1: 写失败测试。** 使用真实临时SQLite连接制造BUSY，再验证诊断不含数据库路径、SQL和异常文本；另测Python3.10缺少错误属性时返回UNKNOWN。

```python
import sqlite3
from trendradar.core.sqlite_errors import error_fields

def test_diagnostics_do_not_parse_or_log_exception_text():
    exc = sqlite3.OperationalError("private-db-path and secret SQL")
    exc.sqlite_errorcode = 5
    exc.sqlite_errorname = "attacker-controlled-name"
    result = error_fields(exc)
    assert result == {"sqlite_code": 5, "sqlite_primary": "SQLITE_BUSY"}
    assert "private" not in str(result) and "attacker" not in str(result)
```

**Step 2: 运行新测试，预期缺模块失败。**

```bash
"$PY" -B -m pytest tests/integrations/feishu/test_sqlite_diagnostics.py -q -p no:cacheprovider
```

**Step 3: 实现诊断。** 不改全局SQLite timeout、同步策略或schema。

```python
import sqlite3

_PRIMARY = {5: "SQLITE_BUSY", 6: "SQLITE_LOCKED", 8: "SQLITE_READONLY",
            10: "SQLITE_IOERR", 11: "SQLITE_CORRUPT", 13: "SQLITE_FULL"}

def error_fields(exc):
    code = getattr(exc, "sqlite_errorcode", None)
    if not isinstance(exc, sqlite3.Error) or type(code) is not int or not 0 <= code < 2**31:
        return {"sqlite_code": None, "sqlite_primary": "UNKNOWN"}
    return {"sqlite_code": code, "sqlite_primary": _PRIMARY.get(code & 255, "SQLITE_OTHER")}
```

在 `run_worker_role` 的 `ledger.pending_events` 周围记录固定stage=`worker.pending_events`、monotonic耗时、事务是否仍打开和上述字段；发生错误后原样raise。`handler.process` 用独立固定stage，不能把所有异常都标为poll。顶层runner追加 `role` 和白名单错误字段，保留原error_type与退出语义。不要输出 `str(exc)`、traceback里的载荷、SQL、身份、凭据或聊天内容；日志仅在错误或慢操作阈值触发，不逐轮刷屏。

**Step 4: 检查未知/非SQLite/LOCKED/扩展BUSY码及敏感值。** 新测试和现有角色/拒绝授权测试均通过。若现场仍未知，只提出一次诊断发行候选，不把Worker根因标为已解决。

**Step 5: 独立提交候选。**

```bash
git add trendradar/core/sqlite_errors.py trendradar/integrations/feishu/__main__.py tests/integrations/feishu/test_sqlite_diagnostics.py
git commit -m "feat(lark): add sanitized SQLite failure stages"
```

## Task 3: 移除空 Worker 轮询的非必要写锁

**Files:**
- Modify: `trendradar/integrations/feishu/ledger.py:220-279`
- Create: `tests/integrations/feishu/test_idle_poll_contention.py`
- Reuse: `tests/integrations/feishu/{test_phase7_roles,test_repair_recovery,test_idempotency}.py`

**Step 1: 写真实双连接失败复现。** 此测试只使用tmp_path；不在生产注入锁。

```python
import sqlite3
from trendradar.integrations.feishu.ledger import EventLedger

def test_empty_poll_does_not_request_writer_lock(tmp_path):
    path = tmp_path / "intelligence.db"
    ledger = EventLedger(path)
    writer = sqlite3.connect(path, isolation_level=None, timeout=0)
    try:
        ledger.storage.connection.execute("PRAGMA busy_timeout=0")
        writer.execute("BEGIN IMMEDIATE")
        assert ledger.pending_events(recover=True, limit=1) == []
        assert not ledger.storage.connection.in_transaction
    finally:
        writer.rollback()
        writer.close()
        ledger.close()
```

**Step 2: 验证旧行为失败。**

```bash
"$PY" -B -m pytest tests/integrations/feishu/test_idle_poll_contention.py -q -p no:cacheprovider
```

预期在旧版 `BEGIN IMMEDIATE` 处产生BUSY。若环境不是WAL或数据库权限有误，先修fixture，不能假称复现了线上异常。

**Step 3: 最小实现。** `pending_events` 校验limit后、进入原事务前，在 `self.lock` 内做只读保守预查；有可能需要恢复/清理/发送时仍完整执行原事务，事务内重查，禁止拿预查结果直接claim。

```python
with self.lock:
    possible = self.storage.connection.execute(
        """SELECT 1 FROM feishu_events
           WHERE event_json IS NOT NULL
             AND status IN ('processing', 'failed') AND lease_until <= ?
           LIMIT 1""", (now,),
    ).fetchone()
    if possible is None:
        return []
    # Below this point keep the original recovery UPDATEs, SELECT,
    # payload validation, quarantine and ownership rules inside the existing transaction.
```

这是保守超集，包含可能耗尽且需清理的记录；允许假阳性进入旧事务。空预查后新事件稍晚提交，下一轮既有poll发现即可，不增加上游抓取或重复发送。

**Step 4: 覆盖竞争与不变量。**

- 使用SQLite trace callback断言空轮询没有BEGIN/UPDATE/COMMIT，而非仅断言返回[]。
- 到期processing、带保存回复的failed、耗尽payload清理、损坏payload、恢复cutover隔离分别保留原结果。
- 活跃lease不被接管，completed不再回复；预查和事务之间插入/更新记录时，以事务内状态为准。
- 检查非空恢复事务rollback，关闭后新连接可继续写；不改变event attempts/delivery attempts计数规则。

```bash
"$PY" -B -m pytest tests/integrations/feishu/test_idle_poll_contention.py tests/integrations/feishu/test_repair_recovery.py tests/integrations/feishu/test_idempotency.py tests/integrations/feishu/test_phase7_roles.py -q -p no:cacheprovider
```

预期全通过；原空轮询复现从FAIL变PASS。结论仅为消除已复现的非必要写锁，仍需Task2现场证据确认历史异常。

**Step 5: 提交候选。**

```bash
git add trendradar/integrations/feishu/ledger.py tests/integrations/feishu/test_idle_poll_contention.py
git commit -m "fix(lark): avoid write transactions for idle event polling"
```

## Task 4: 有证据才增加有界 BUSY 恢复（条件任务）

**Files:**
- Create if gate passes: `trendradar/integrations/feishu/polling.py`
- Modify if gate passes: `trendradar/integrations/feishu/__main__.py:253-305`
- Create: `tests/integrations/feishu/test_poll_busy_recovery.py`

**Step 1: 先过机制门槛。** 在临时库放入一个真实prepared事件，用第二连接持有writer锁，证明非空 `pending_events` 的SQLITE_BUSY能冒泡。将它与诊断stage、错误子码对照。仅测试可证明的poll-BUSY路径；UNKNOWN、LOCKED、IOERR、READONLY、CORRUPT不因此被列为可重试。若真实证据指向其他机制，停止本Task并先补相应复现/评审，不泛化catch。

**Step 2: 写失败测试。** 使用可注入clock/wait与固定错误序列，断言两次BUSY后成功只交付一次pending结果；stop/maintenance能终止等待；耗尽返回显式backoff，不无限忙循环、不调用handler或Lark。还须真实SQLite锁释放后的恢复测试。

**Step 3: 运行测试确认失败。**

```bash
"$PY" -B -m pytest tests/integrations/feishu/test_poll_busy_recovery.py -q -p no:cacheprovider
```

**Step 4: 实现完整最小helper。** 保持SQLite原5s busy_timeout；只包装poll，不包装模型、handler或send。重试前必须确认没有仍打开的事务；COMMIT未知结果不重放。

```python
from dataclasses import dataclass
import sqlite3
import time
from trendradar.core.sqlite_errors import error_fields

@dataclass(frozen=True)
class PollResult:
    state: str
    events: tuple = ()

def poll_pending(ledger, stop, blocked, clock=time.monotonic):
    deadline = clock() + 30.0
    delays = (1.0, 2.0, 4.0)
    for attempt in range(4):
        if stop.is_set() or blocked():
            return PollResult("blocked")
        if deadline - clock() < 5.0:
            return PollResult("backoff")
        try:
            return PollResult("ok", tuple(ledger.pending_events(recover=True, limit=1)))
        except sqlite3.OperationalError as exc:
            code = error_fields(exc)["sqlite_code"]
            if code is None or code & 255 != 5 or ledger.storage.connection.in_transaction:
                raise
            if attempt == 3:
                return PollResult("backoff")
            if stop.wait(min(delays[attempt], max(0., deadline-clock()))):
                return PollResult("blocked")
    raise AssertionError("unreachable")
```

runner处理 `ok` 才进入原handler；`blocked`结束并保持维护语义；`backoff`记录一次脱敏poll_busy，`stop.wait(30)` 后再进入主循环并重新查维护。不是每30s重新生成事件，也不是宣称无限争用可接受。心跳的last_result标明busy，queue age/strict health原阈值不变；持续争用触发既有告警而非伪装恢复。

**Step 5: 测试通过后才形成独立提交候选。**

```bash
git add trendradar/integrations/feishu/polling.py trendradar/integrations/feishu/__main__.py tests/integrations/feishu/test_poll_busy_recovery.py
git commit -m "fix(lark): bound recovery from confirmed poll contention"
```

若未实施，在最终报告写明条件未满足，而非删去该风险或虚报通过。

## Task 5: 采集锁忙从无声跳过改为有界等待

**Files:**
- Modify: `trendradar/core/locking.py:ProcessFileLock/runtime_locks`
- Modify: `trendradar/__main__.py:647-666`
- Modify: `trendradar/ai_frontier/__main__.py:269-287`
- Read: `deploy/systemd/trendradar-collect-{main,ai}.service`（已读取collector.env，不为新增env无故修改unit）
- Modify: `deploy/config/collector.env.example`
- Create: `tests/deployment/test_collector_wait.py`
- Modify: `.github/workflows/phase7-ci.yml`, `tests/deployment/test_ci_acceptance_scope.py`

**Step 1: 冻结工作守恒条件。** 从有效timer而非模板推算应执行次数。只解决现有两个collector的争用，不新增队列平台或增加抓取频率。默认等待0保持旧CLI兼容；生产候选 `TRENDRADAR_COLLECTOR_WAIT_SECONDS=1800` 必须经下述时序测试验证，不能当成万能等待。

**Step 2: 写失败测试。** 两个独立进程竞争同一个临时collector.lock，A释放后B只执行一次；补充超时、等待期维护、获得锁后维护、业务体自身抛LockUnavailable不能重跑的测试。分别验证主/AI入口，禁止一边修复另一边仍漏采。

```python
def test_wait_rechecks_maintenance_after_lock_acquired(tmp_path):
    # Use controlled fake lock/clock for this boundary; real two-process flock is another test.
    from trendradar.core.locking import collector_slot, CollectionBlocked
    calls = []
    class Lock:
        def __init__(self, path): pass
        def acquire(self): calls.append("acquired")
        def release(self): calls.append("released")
    import pytest
    with pytest.raises(CollectionBlocked):
        with collector_slot(tmp_path / "db", wait_seconds=10,
                            blocked=lambda: len(calls) > 0, lock_factory=Lock):
            raise AssertionError("upstream I/O must not start")
    assert calls == ["acquired", "released"]
```

**Step 3: 运行确认失败，保留输出。**

```bash
"$PY" -B -m pytest tests/deployment/test_collector_wait.py -q -p no:cacheprovider
```

**Step 4: 在core实现等待helper，不改变Bot/Worker角色锁。**

```python
from contextlib import contextmanager
import errno
import time

class CollectionBlocked(RuntimeError):
    pass

@contextmanager
def collector_slot(database_path, *, wait_seconds=0., blocked=lambda: False,
                   clock=time.monotonic, sleep=time.sleep, lock_factory=ProcessFileLock):
    if type(wait_seconds) not in (int, float) or not 0 <= wait_seconds <= 1800:
        raise ValueError("invalid collector wait")
    deadline = clock() + wait_seconds
    lock = lock_factory(lock_directory(database_path) / "collector.lock")
    while True:
        if blocked():
            raise CollectionBlocked("collection blocked")
        try:
            lock.acquire()
            break
        except LockUnavailable as exc:
            cause = exc.__cause__
            busy = {errno.EAGAIN, errno.EWOULDBLOCK}
            if os.name == "nt":
                busy.add(errno.EACCES)
            if isinstance(cause, OSError) and cause.errno not in busy:
                raise cause
            remaining = deadline - clock()
            if remaining <= 0:
                raise
            sleep(min(1., remaining))
    try:
        if blocked():
            raise CollectionBlocked("collection blocked")
        yield
    finally:
        lock.release()
```

真正模块按既有import组织，复用已有 `os`、`ProcessFileLock`、`lock_directory`；不重复定义类/导入。补测锁文件权限、ENOSPC/EIO等非争用错误立即传播，不等30分钟。`yield`在acquire的except之外，避免业务体LockUnavailable被当作抢锁失败而重复抓取。core不导入ops；入口注入 `blocked=lambda: read_guard(db) is not None`。解析env只接受0–1800有限秒数，非法值失败关闭，`inf/nan/布尔`拒绝。等待发生在主入口 `_run_main()` 和 AI 入口 `asyncio.run(_run(args.config))`、SDK/抓取初始化之前。

两个入口新增固定元数据事件：`attempt_id`（不含用户标识）、collector角色、waiting/acquired/completed/timeout/maintenance/failed、monotonic等待及执行耗时。attempt_id关联一次入口尝试，不伪称它就是预期calendar时刻。保留0等待兼容退出；启用等待后的timeout必须非零且明确记录，不能日志失败却exit0。维护态不fetch。

**Step 5: 用原时间表验证积压不会转移。** 在假时钟与真实systemd短周期fixture中覆盖：main持续30、37、55、>60分钟，AI持续18、35分钟；AI在偶数整点等待、main在:30触发。单个oneshot运行期间新触发可能被systemd合并，**有界等待不保证FIFO或无限容量**。

输出expected/started/completed/deferred/coalesced/timeout对账；不得只证明AI一次成功却把main漏跑隐藏。若计划负载不能在原周期内清空、出现未解释触发丢失或source freshness不满足，D5失败，停止发布此方案，提交一份仅针对两个collector的持久待执行/合并语义补充计划；不得临时换timer时刻或无限等待掩盖。

**Step 6: 将新真实Linux测试纳入CI选择。** 更新 `test_ci_acceptance_scope.py`，确认权限、PrivateTmp和解释器路径不变。focused通过后才在collector.env示例显式启用等待；源码发行不会自动覆盖主机env，生产启用须在Task8中独立记录原值/候选值并按已审配置操作执行。不要让unit内Environment与EnvironmentFile含冲突值；不修改VPS此刻的timer和配置。

**Step 7: 独立提交候选。**

```bash
git add trendradar/core/locking.py trendradar/__main__.py trendradar/ai_frontier/__main__.py deploy/config/collector.env.example tests/deployment/test_collector_wait.py .github/workflows/phase7-ci.yml tests/deployment/test_ci_acceptance_scope.py
git commit -m "fix(collectors): defer overlapping collection within a bounded wait"
```

## Task 6: 判明内存分配，不预设扩容或SDK重构

**Files:**
- Create: `scripts/ops/profile_sdk_import.py`
- Create: `tests/deployment/test_memory_trial_policy.py`
- Modify: `.github/workflows/phase7-ci.yml`（同任务登记新测试模块，不延后接线）
- Create: `scripts/ops/memory_trial_policy.py`（纯判定，不执行systemctl）
- Create: `docs/evidence/resource-remediation-20261111/memory-decision.md`
- Read only: `deploy/systemd/{trendradar.slice,trendradar-bot.service,trendradar-worker.service}`

**Step 1: 离线测量完整脚本。** 不加载真实配置、不启动Bot、不联网；将相同依赖锁下的新进程导入成本写入JSON。

```python
import importlib.metadata
import json
import resource
import sys
import time

before = resource.getrusage(resource.RUSAGE_SELF).ru_maxrss
started = time.process_time()
import lark_oapi  # noqa: E402,F401
print(json.dumps({
    "sdk": importlib.metadata.version("lark-oapi"),
    "before_peak_rss_KiB": before,
    "after_peak_rss_KiB": resource.getrusage(resource.RUSAGE_SELF).ru_maxrss,
    "cpu_seconds": time.process_time()-started,
    "modules": sum(name.startswith("lark_oapi") for name in sys.modules),
}))
```

在WSL独立进程跑三次，保留每次数据，不把一次峰值差解释为线上可释放内存。Linux单位KiB明确限定，Windows不用于此测量。

**Step 2: 建内存账。** 对同一时间点列host/slice/role的anon、file、RSS/swap、refault、memory.high增量；必要时低峰少量PSS读取，不能RSS直接相加。把steal、I/O等待与应用进程CPU分开；MemoryLow是回收保护，不是硬预留。特别注明旧953样本没有一次完整AI采集，修复后必须补足该真实负载。

**Step 3: 先写策略失败测试，再实现纯判定。**

```python
def test_trial_refuses_missing_other_service_latency():
    from scripts.ops.memory_trial_policy import may_trial
    assert not may_trial(hours=12, min_available_mib=736,
                         all_workloads=True, worker_explained=True,
                         other_sli_known=False, oom=0)
```

```python
def may_trial(*, hours, min_available_mib, all_workloads,
              worker_explained, other_sli_known, oom):
    return (hours >= 6 and min_available_mib >= 512 and all_workloads
            and worker_explained and other_sli_known and oom == 0)
```

这是保守审查线，不是容量定律。另测缺数据、只见AI锁忙、未解释Worker错误、host最小余量不足、出现OOM均拒绝。模块不改sysctl、不调用systemctl、不自动试验。

**Step 4: 写单一决策。** Task3/5在512MiB下已满足业务SLO且资源压力可接受，则维持预算；否则择一：仅在另获授权的窗口试512→640MiB软限，或提出经离线profile支持的SDK加载最小修改。不得同时改MemoryLow、MemoryHigh、硬限、CPU与timer，不能以换平台代替解释。

软限候选只增加128MiB，硬限768MiB/CPU50%不变；主机可用内存连续3个样本低于384MiB、任何OOM或其他服务异常立即中止并按预审记录退回。既有SLI请求量>=30/窗口时，p95不得较可比基线上升>10%、无新增服务错误；低流量/无延迟数据写UNKNOWN，不把无请求当零延迟。阈值是待用户审查的试验规则，实验开始前冻结，禁止事后改。

**Step 5: 测试和提交候选。**

```bash
"$PY" -B -m pytest tests/deployment/test_memory_trial_policy.py -q -p no:cacheprovider
git add scripts/ops/profile_sdk_import.py scripts/ops/memory_trial_policy.py tests/deployment/test_memory_trial_policy.py docs/evidence/resource-remediation-20261111/memory-decision.md .github/workflows/phase7-ci.yml
git commit -m "docs(ops): bind memory decisions to measured workload and guardrails"
```

## Task 7: 集成、负面对照及精确产物

**Files:**
- Modify: `docs/intelligence.md`、`docs/deployment.md`、`AGENTS.md`、`CLAUDE.md`
- Modify: `deploy/systemd/README.md`
- Create: `docs/evidence/resource-remediation-20261111/verification.md`
- Local only: `output/resource-remediation-20261111/{focused,full}.xml`、源码/归档manifest

**Step 1: 更新契约文档。** 记录env默认0/有效范围、等待/超时退出语义、诊断白名单与条件重试、预算是否改变、实际角色边界。源码规则指南只加必要约束和指针，不复制报告。保留旧结论的日期，修正新生成报告UTF-8，检查所有新链接。

**Step 2: 运行有代表性的聚焦回归。**

```bash
"$PY" -B -m pytest tests/deployment/test_resource_analysis.py tests/deployment/test_collector_wait.py tests/deployment/test_runtime_guards.py tests/deployment/test_ci_acceptance_scope.py tests/integrations/feishu tests/intelligence/test_integration.py -q -p no:cacheprovider --junitxml=output/resource-remediation-20261111/focused.xml
```

仅实施Task4时包含其文件。负面对照必须覆盖：维护/未授权不I/O、重复completed不发送、保存回复失败仅续传、active lease不可盗取、INTELLIGENCE_ENABLED=false兼容、收集业务体异常不重抓。

**Step 3: 启动完整Linux回归，另步记录完成结果。**

```bash
"$PY" -B -m pytest tests -q -p no:cacheprovider --junitxml=output/resource-remediation-20261111/full.xml
"$PY" -m ruff check trendradar/core/sqlite_errors.py trendradar/core/locking.py trendradar/integrations/feishu/__main__.py trendradar/integrations/feishu/ledger.py trendradar/__main__.py trendradar/ai_frontier/__main__.py scripts/ops tests/deployment/test_resource_analysis.py tests/deployment/test_collector_wait.py tests/deployment/test_memory_trial_policy.py tests/integrations/feishu/test_sqlite_diagnostics.py tests/integrations/feishu/test_idle_poll_contention.py
git diff --check
```

条件模块加入其实际变更路径，不用全树Ruff掩盖既有债务。预期无失败；skip逐项解释，不把历史1573当新结果。保留首次失败现场，新代码改变后才重跑相关验证。

**Step 4: 同输入离线对照与审计。** 现有闭合备份分别用旧、新代码在独立副本回放；网络/provider关闭。比较Story ID、成员、排序、规范标题与旧冻结载荷摘要；不在生产重放。对调度/轮询改动补对应调用次数/副作用断言，不能只凭聚类哈希证明整条链路。

**Step 5: 按授权分组提交、PR与产物绑定。** 先复核所有路径，不能 `git add .`；原始dirty树及已有未跟踪计划均不纳入。PR指向master，跑Python3.10/3.12的offline和privileged作业；归档安装、依赖检查、源码哈希与manifest绑定同一提交。不自动合并。测试/文档/配置影响与rollback写入PR；若本Task没有新行为代码，不为它再造镜像单元测试。

## Task 8: 受控上线、对照与48小时验收（须另获明确授权）

**Files:**
- Read: `.github/workflows/phase7-deploy.yml`、`scripts/deploy/install_release.sh`、`scripts/deploy/recover_release.py`
- Create after actual run: `docs/evidence/resource-remediation-20261111/acceptance.md`
- Update after actual run: 现役 `docs/handoff/current.md` 与 `.planning/STATE.md`
- Local only: 每阶段的原始日志、数据库快照指纹、unit/其他服务对照、安装事务和收件记录

**Step 1: 冻结现场试验与非干扰判据。** 保存有效unit/drop-in哈希、当前预算、角色心跳、其他服务PID与已有SLI、queue/backlog/backup/source ages、已完成载荷指纹；记录监控版本与CPU/内存开销。不将0.23%均值当作永久上限。保持observer继续采样，不装新探针、不发压力流量。

**Step 2: 解决旧版来源已stale的上线前置矛盾。** 当前strict readiness会因AI来源过期阻塞，不能绕过。获准维护窗口后等主采集自然结束，临时暂停main timer给现有AI service一次正常执行机会，保存/恢复原timer状态；不启动第二个collector或Bot，不中断进行中的事务，不改expected_sources。真实AI/source_runs刷新后恢复计划，复核strict readiness。若无法安全获得窗口，停止上线步骤并保留原因，不伪造来源记录。

**Step 3: 走固定受控流程。** 核对production允许的workflow-control ref与内容SHA是两个维度，不能硬套旧分支策略；使用完整内容SHA创建新release。构建、CI、空venv安装、host-key校验、快照、迁移、switch、resume、strict readiness及finalize按现有安装器完成。此阶段保持旧内存预算；不夹带Task6资源试验。失败保留事务，跨业务边界后不能仅改软链接恢复，更不能删除guard。

**Step 4: 验证自然数据闭环。** 核对每个实际attempt等待/执行结果、AI来源真实刷新、主采集按原名义周期执行；任何合并或漏触发都在对账中可见。观察自然新批次的API确认、分片、UUID/重试与已有载荷不变；不重排历史completed。需要客户端确认时仅针对已经发送的可关联批次询问用户，不构造生产测试Story。

**Step 5: 单独执行资源试验或保留原预算。** 只有Task6判定和明确授权均成立才改变一个软限，记录时间、精确原值/新值、其他配置不变、退回规则；不修改其他程序、全局swappiness或CPU/硬限。若做对照，先固定代码版本，每侧覆盖至少3轮可比主采集、2轮真实AI及发送重叠；单独按工作量/steal分层报告，不用首轮最快结果承诺长期降幅。无足够可比样本则结论UNKNOWN。

**Step 6: 48小时独立验收。**

| 验收对象 | 通过标准 | 证据 |
| --- | --- | --- |
| 数据质量 | 无未解释的>90s采样缺口；跨boot/版本/重启明确标记；脚本可复算 | 原始JSONL、SHA256、分析脚本 |
| AI/主任务 | 所有名义触发均对账；无无声跳过；来源按既有新鲜度要求持续合格 | calendar、attempt、journal、source_runs |
| Worker | 故障类型有证据；已复现路径有界恢复；无未解释新重启/漏处理 | 测试、阶段/错误码日志、账本与队列年龄 |
| 资源 | 重叠状态PSI P95相较可比基线至少降低30%，完整轮次wall p95不恶化；无新增OOM/max事件 | 同版本分层对照，kernel计数；达不到则不宣告资源目标通过 |
| 其他程序 | 可比请求量下既有SLI满足预冻阈值；无新增服务错误；缺延迟数据不判通过 | 现有访问/错误日志聚合，不只看PID |
| 投递与数据 | 无错误目标、重复completed重发、载荷改写；backlog/失败/过期按既有SLO | 冻结指纹、分片确认、必要的真实收件 |
| 可追溯 | 精确源码、产物、配置与观察窗口可关联 | CI、manifest、部署/回退收据 |

“至少降低30%”是本计划的候选接受门槛，执行前须评审冻结；不是已知可达结果。对照不具可比性时不能靠降低门槛通过。出现重大数据/权限/投递退化立即停止当前试验，执行已审核恢复；若只是证据不足，则保持明确未验收状态。

最后只按真实通过项更新交接；异地恢复、quote/tool其他UAT不因本计划执行而自动关闭。48小时不能在一次本地测试或一条成功消息后勾选。

## 执行交接

当前完成的是**计划**。D1/D2不支持的分支应停止并补充针对性计划，不能把条件项当成默认获准实现。每个Task执行时使用 @executing-plans；若用户选择本会话逐任务委派，则使用 @subagent-driven-development，并在任务间评审。无需委派也可以独立新会话按同一计划顺序执行；两者均不自动授权提交、上线或调参。
