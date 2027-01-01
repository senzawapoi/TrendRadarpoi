# VPS 轻量资源监控

用户于 2026-11-11 授权持续监控并分析内存分配，要求尽量不影响同机其他程序。独立的 `trendradar-observer.service` 已安装并启用开机启动；它不是应用 release，在 `p7-20261110-a13c84e` 及 2026-11-26 上线的 `p7-20261126-6c84d83` 期间均保持独立只读运行，不改变业务代码、配置或投递状态。

## 运行边界

| 项目 | 设置 |
| --- | --- |
| 采样 | 每 60s，负载下可能延迟；UTC 时间、单调时钟和启动脱敏标识同时记录 |
| 权限 | 独立 DynamicUser、无 capabilities、只读系统、业务配置/数据/备份目录不可访问 |
| CPU / I/O | CPUQuota 1%、CPUWeight 1、Nice 19、IOWeight 1、idle I/O class |
| 内存 | MemoryHigh 32 MiB、MemoryMax 48 MiB、无 swap；独立于业务 slice |
| 网络 | PrivateNetwork、仅 AF_UNIX；采样代码不发起网络连接、不监听端口 |
| 日志 | 单文件 8 MiB，当前加七份轮转，约 64 MiB；空间低于 512 MiB 或根盘 5% 时暂停追加原始样本 |
| 行为 | 只记录指标与本地告警，不自动重启业务、调整预算、修改采集频率或发送消息 |

采样只读 `/proc` 和 `/sys/fs/cgroup`：主机可用内存、swap in/out、major faults、CPU/iowait/steal、PSI、磁盘余量；TrendRadar slice 与各服务的 CPU、匿名/文件页、MemoryLow/High/Max、swap、回收计数；其他 system.slice 服务的 CPU/内存计数。没有应用导入、SQL、模型或 Lark API 调用，也不读取进程环境、命令行或消息正文。

`pswpin_per_second` / `pswpout_per_second` 的单位为页/秒，不能直接当作 bytes/s；`*_cpu_percent_one_core` 以一个 CPU 核为 100%。JSON 内存字段分别用显式的 `_MiB`、`_kib` 或内核原生 bytes 名称，分析时保持单位一致。

从 `cgroup.procs` 观察进程存活，不将它冒充 systemd ActiveState、Bot connected、队列健康或严格 readiness。短任务可能在两次采样之间完成，峰值属于采样值；完整采集 CPU/峰值还需结合现有 systemd 记账和日志。原有 health timer 保持原计划运行，新采样器不替代它。

Bot/Worker 的 PID 与进程启动时间共同构成观察身份；即使一次短暂停机在两次采样间完成，下一次身份变化也会记录本地事件。监控重启会重新建立身份基线，原始样本仍保留。

## 文件与接手

```text
/usr/local/libexec/trendradar-observer/observe.py  # 独立只读脚本
/etc/systemd/system/trendradar-observer.service   # 资源/权限限制
/var/lib/trendradar-observer/
  samples.jsonl[.1 ... .7]                       # 有界原始样本
  latest.json                                   # 最新样本
  summary.json                                  # 自动更新的分组统计
  observer-error.json                           # 若曾发生异常，仅类型/计数
/var/lib/trendradar-observer-ops/                 # 安装前后收据与初始脚本留档
```

StateDirectory 由 systemd 管理，可能映射到 `/var/lib/private/`；通过上面的稳定路径以获授权管理员读取，不扩大业务用户权限。

```bash
systemctl status trendradar-observer.service --no-pager
systemctl show trendradar-observer.service -p ActiveState -p NRestarts \
  -p CPUUsageNSec -p MemoryCurrent -p CPUQuotaPerSecUSec -p MemoryMax
sudo python3 -m json.tool /var/lib/trendradar-observer/summary.json
```

`summary.json` 按 idle、collect-main、collect-ai 及与 scheduler 重叠状态归类；每项保留该状态至多 2,048 个数值样本，统计中包含样本数与窗口上限。服务重启会重置进程内汇总，轮转原始记录继续保留，因此“服务 active”不等于连续 48 小时验收通过。主机重启后由 systemd 再启动，断开本地会话不影响后台采样。

当前本地实现与收据在 `output/monitoring-20261111/`，没有提交凭据或运行数据。初始版本的非特权 D-Bus 查询在本机不可用，修正为纯文件读取；初始脚本和样本保留，含 `unit_probe_error` 的早期记录不可用于活动状态对比。正式版本每条样本有 `observer_version`，应按版本和重启边界分析。

## 内存评估顺序

仓库基础模板 `deploy/systemd/trendradar.slice` 为 CPU 50%、MemoryHigh 512 MiB、MemoryMax 768 MiB（Bot/Worker 各 MemoryLow 200 MiB）；而芝加哥生产 VPS 实际挂载了宿主机本地 drop-in `/etc/systemd/system/trendradar.slice.d/50-yield-to-proxies.conf`（`CPUWeight=20`）与 `60-memory-headroom.conf`（`MemoryHigh=736M`、`MemoryMax=896M`，2026-11-26T13:32:42Z 起生效）。分析样本时必须按每条记录中的 `trendradar["memory.high"]` 与 `release` 分层对照，不得把 `736M` 下的观测直接归因于 `512M` 模板。MemoryLow 是尽力回收保护，并非硬性预留；需要结合实际匿名页与 refault 判断工作集，不能仅做配置数值加减。

1. 先覆盖多轮主采集、AI 采集、实际发送及空闲阶段，比较 PSI、swap、major faults、用户态/内核态 CPU、主机最低可用内存和其他服务开销。
2. 不调整同机其他服务、全局 swappiness、业务 CPU 配额或 MemoryMax。先查 SDK 重复常驻及采集/发送重叠的成本，不直接削减 Bot/Worker 保护导致问答延迟。
3. 若数据支持，再评审只改业务 slice 的小步软限试验，例如 MemoryHigh 512 → 640 MiB，仍保留 MemoryMax 768 MiB 与 CPU 50%。这只是候选，**尚未实施**；需给其他程序保留经过观测的余量，设置可用内存、其他服务与 OOM/压力退回条件，并对完整轮次复核。
4. SDK 加载边界/重复进程成本属于后续工程优化，必须保持独立角色的授权、重试、事件和投递语义，不以合并进程或升级 SDK 的猜测替代验证。

候选软限试验的保守审查线：至少覆盖 6 小时与主采集/AI/发送场景，主机可用内存最低仍有 512 MiB，并先核清 Worker 异常。未来若获准试验，单步只增加 128 MiB；主机可用内存连续三次低于 384 MiB、出现 OOM 或其他服务异常时即终止试验并复核。这些是待评审条件，不是监控脚本的自动调参规则，也不是对未知流量峰值的容量保证。

离线 WSL 同版本 `lark-oapi==1.7.3` 的纯导入测量：新进程峰值 RSS 从 16,320 KiB 增至 171,884 KiB，导入 CPU 1.719s，加载 10,623 个 Lark 模块，其中 API 模块 10,529 个。没有启动 Bot 或联网。这说明导入成本值得研究，不代表 VPS 每个进程恰好可以释放相同内存；源码与测量证据在本地记录中。

安装验收时，新监控常驻约 11 MiB、CPU 单分钟样本约 0.3%，硬限仍为 1% / 48 MiB；八个既有长期服务 PID 与配置哈希未变。此为短时非干扰检查，不证明其他程序的全部业务延迟不受任何影响，夜间数据用于继续核对。

## 监控期间的新发现

2026-11-11 00:53:09 Worker 记录 `OperationalError`，00:53:21 以退出码 1 结束，systemd 于 00:53:31 自动重启（NRestarts=1）。00:57:56 核对已恢复 running 心跳、正确 release 和 FULL；Bot 持续 connected，同机其余长期服务 PID 和配置未变。业务 slice 的 oom/max/oom_kill 均为 0，DB/WAL/SHM 均仍由服务 UID/GID 993 持有，mode0600。

异常日志只提供类型，没有 SQLite 错误子码；不能据此断言一定是锁竞争或内存耗尽。本轮没有手动重启 Worker、改权限或打开业务数据库。保留 `output/monitoring-20261111/worker-restart-observation.json` 和 `worker-recovery-check.json`。

2026-11-26 上线的 `p7-20261126-6c84d83`（`6c84d83`）已补齐脱敏 `sqlite_code` / `sqlite_primary` 阶段诊断、Worker 空轮询只读预查与原生 `SQLITE_BUSY` 1/2/4s 轮询退避。截至 2026-11-27T07:41Z 的连续 17.32 小时（`1,040` 条样本）复核显示：单靠宿主机 `736M` drop-in 在旧版 `a13c84e`（`13:33Z–14:04Z`，`n=32`）下仍顶满 `735.9 MiB`（`PSI>=10%` `21.88%`），而切换 `p7-20261126-6c84d83` 后 `collect-main` 峰值 `RssAnon` 压至 `150.52 MiB`（`VmSwap=0`）、slice `PSI>=10%` 降至 `0.10%`（`1/1,040`）、`pgmajfault` 下降 `99.90%`、Worker 零重启（`NRestarts=0`）。因 `94.33%` 样本通过缓存 SQLite 文件页使 `memory.current > 512 MiB`（`bot` 冷导入页 Swap `p50=50.44 MiB`），仓库 `512M` 模板并未被证明具备同等零回收表现；2026-11-11 两次历史退出的确切子码仍为 `UNKNOWN`，详见[当前交接](handoff/current.md)。
