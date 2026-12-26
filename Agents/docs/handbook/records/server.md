# Server 修复记录

> 分类：**server** / LocalExile 核心服务端、性能慢帧/网络诊断、上游 PR 审查、本地集成/构建/重启与 digest。仅此类内容写在这里；各 mod 与 Waypoint 见同级其他专档，不互相复制。规则与模板见 [记录规则](README.md)。

## 2026-12-23 17:44 记录（历史，已确认但本次复发）
- `17:44:11.585` `stats 539 ms`、`InputQueue 540.58`，同刻 0x02c9 仍 1 Hz 3840 B；根因是 stats 阶段阻塞，不是网络流量暴增。上游 PR #2563 的药剂使用 stat 缓存修复已于 12-23 合入 `local/integrated-fixes`（基线 `a5c5be6ef`）。详见 `analysis/stats-stall-20261223/findings.md`。

---

## 2026-12-23 20:05 19:43 stats 慢帧 / 瞬时卡顿（诊断中）

- 现象：用户在 19:43 左右再次看到瞬间 network 暴增并卡住零点几秒；游戏内 overlay 截图仍显示正常帧 `frame 17 ms / 60 fps`。
- 证据（`E:\LocalExile\logs\live-gateway.log`，本轮运行）：
  - `19:43:21.554 [frames] slow frame 2744: ... area 616 ms ... systems 615 ... slowest systems: stats 615 ms`。
  - 下一个 `[latency]` 汇总（`19:43:30.573`）显示 `InputQueue=540.61`、`PongWait=426.27`，与 stats 阶段阻塞一致。
  - 同刻没有 `0x02c9` 或网络字节暴增；本项目 17:44 的同类事件已确认是服务端 stats 阶段阻塞而不是网络流量（见下方 17:44 记录与 `analysis/stats-stall-20261223/findings.md`）。
  - 与 17:44 不同：本地已包含上游 PR #2563（`f4510fb60`，经 `origin/main` 合并进本地分支），仍再次发生。本轮 19:33 启动后的日志在 19:43:21 没有任何 `[stats] ... step ... took ≥10 ms` 的行，说明 615 ms **不是单个统计规则的耗时**；可能是 GC 停顿（或进程级暂停）、多个规则在同一次 `graph.Step()` 中累积、或 stats 阶段内非规则工作（`PlayerSkills` / 发布/`RunStatPresentations`）。
- 根因：**待验证**（不把假设写成结论）。下一步靠下面的诊断区分。
- 本轮处理（非根因修复）：在 `StepPlayerStats` 外包一层计时，超过 25 ms 时输出 `[stats] ... StepPlayerStats took ...: graph rules ..., GC pause ..., gen0/1/2 ..., thread alloc ...`；`AreaFrames` 的每条 `slow frame` 追加 `gc pause ... ms, gen2 +N`。本轮以 `Game_TRACE=lag,latency` 重启 Gateway，`[latency-totals]` 已有 `gc-pause=` / `stat-builds=` / `gc-gen2=`。这样下一次偶发时可以直接判断是 GC 还是规则/技能重建。
  - 改动文件：`Modules/Core/Game/Skill/PlayerStatsCache.cs`、`src/GameServer.Gateway/Connection/AreaFrames.cs`；提交 `e3854024f`（本地 `local/integrated-fixes`，已推送 `fork/local/integrated-fixes`）。
- 验证：`dotnet build GameServer.slnx -c Release` 0 warnings / 0 errors（`analysis/stats-stall-20261223/v4-build.log`）；Core 572 passed、Data 49 passed、Gateway 73 passed / 1 skipped（`v4-GameServer.*.Tests.log`）；已用 `live.ps1 -Release` 重启、登录并加载 mod；`[latency-totals]` 中已出现 `gc-pause=`/`gc-gen2=`/`stat-builds=`。根因修复尚未完成，待下一次复现日志。
- 历史：17:44 的 539 ms stats 停顿曾怀疑为 stats 计算；上游 PR #2563（`d0f005593`、`2244e6dc3` 等）修复了药剂使用/Elusive 的 stat 缓存失效。19:43 复发说明还有别的路径。
- 风险与回退：仅新增日志/测量，不改统计语义；`GC.GetTotalPauseDuration()` 读数是运行时全局停顿时间，不含其他进程。回退上述两文件改动即可。

---

## 2026-12-24 02:10 PR #2571 审查修复：世界物件货币源回调隔离、校验与 Vaal 回退契约

- 现象：PR #2571（review `6479054702`，审查头 `0658f494`）要求处理 Ventor's Strongbox 在 `Saves.Atomically` 持有的持久化锁/事务内调用 mod 的 `Consume`、`Consume`/`notify` 未经过 `GameEventOwners.Guard`、`WorldObjectCurrencySource` 运行时字段未校验，以及 Vaal 侧区入口的查找/拒绝契约与文档不一致；审查还要求明确回复偷取物品过滤这一相邻问题。
- 先查记录：按 `DormantMonster`、`WorldObjectCurrency`、`VaalSideAreaCurrency`、`Ventor`、`owlstorage` 搜索 `Agents/docs/dev/fix-log.md` 与 `Mods/localization-zh/README.md`，均无同一问题的历史修复条目；确认不是回归。
- 证据/根因：`AtlasVentorsBox.UseCurrencyOnVentorsBox` 在 `Saves.Atomically(() => ... use.Pay(...) ...)` 内同步调用外部回调，mod 代码会在全局保存锁与 SQLite 事务内运行；`GameEvents.FindWorldObjectCurrencySource` 只 Guard 查询本身，返回裸 `source`，调用方直接调用其 `Consume` 和返回的 `Task`；该方法也不检查 `required` 字段的运行时值；`VaalSideAreaCurrency.Apply` 有独立的仅背包查找/消费路径，不查打开的仓库，找不到或付款失败时静默返回。
- 修复：`WorldObjectCurrency.Find/Pay` 增加 `includeExternalSources`；`AtlasVentorsBox` 两处传 `false`，明确将 Ventor's Strongbox 排除在 `WorldObjectCurrencySources` 之外并写入 XML/`modding.md`。`GameEvents.FindWorldObjectCurrencySource` 校验 `Stack`、`Item`、`StackSize > 0`、`Consume`，重复使用校验货币类型哈希，精确点击校验物品 ID 与库存 ID；无效源用 `GameEventOwners.Failed` 记录并继续下一个订阅者。返回的包装源用获胜订阅者的 `owner` Guard 住 `Consume` 和其返回的发布动作：查询/`Consume` 抛异常按 null 拒绝，发布动作抛异常记录后不再向外抛出。`VaalSideAreaCurrency.Apply` 改用共享 `WorldObjectCurrency.Find/Pay`，统一携带背包、打开的可用仓库、精确库存校验、拒绝消息和偷取过滤；更新 `GameEventPayloads` 与 `modding.md` 的锁/查找范围契约。
- 修复提交：PR 分支 `feat/owlstorage-currency-source` `a8818ca07`（前 `0658f4942`，已 rebase 到 `9bfba3f5d`）；本地整合分支 `b65dc0e04`（cherry-pick）。
- 验证：`dotnet build GameServer.slnx -c Release` 0 warnings / 0 errors；Data 49、Core 571 passed / 1 skipped、Gateway 72 passed / 2 skipped（`analysis/pr2571-final2-build.log`、`analysis/pr2571-GameServer.*.Tests.log`）。临时本地测试（未提交）3/3：抛异常/空字段/零堆叠/错误哈希的源被跳过、精确点击 ID/库存校验、`Consume` 抛异常返回 null 且 `notify` 抛异常被包住。docs scan 无发现、pr_warnings 无警告、`git diff --check` 干净；离线 `mod-compat` 对固定 9 个发布包共检查引用，0 missing。未做新的实机验证（本次未改协议/包布局，无 mod 实际接入测试环境）。
- 本地整合验证：`local/integrated-fixes` 同步后 `dotnet build GameServer.slnx -c Release` 0 warnings / 0 errors；Data 49 passed、Core 572 passed、Gateway 73 passed / 1 skipped（`analysis/local-integrated-review-build.log`、`analysis/local-integrated-GameServer.*.Tests.log`）。
- 风险与回退：Ventor's Strongbox 不再向该钩子请求外部来源（审查允许的明确范围限制）；其余世界物件继续先查原有背包/仓库，再查 mod 来源。异常隔离只记录并拒绝该次来源，不改原版目标处理器的判定/掷骰。回退点：本地 `7b30e5f0f`；PR 对应回退 `0658f4942`（或 revert `a8818ca07`）。
- 相关：LocalExile/LocalExile PR #2571、review `6479054702`；审查中的相邻问题“偷取货币过滤”随共享 `WorldObjectCurrency.Find` 一并修复，无需另行跟踪。

---

## 2026-12-24 02:10 PR #2532 审查修复：恢复表 `ICollection.Remove` 观察与只读 legacy 查找去重

- 现象：PR #2532（review `6478716103`，审查头 `1377ee826`）要求 `DormantMonsterTable` 的 `ICollection<KeyValuePair<...>>.Remove` 在读取 `fast` 前调用 `ObserveLegacyChanges()`；同时要求避免只读 legacy 查找造成的 `touched[256]` 重复/溢出与 `O(count²)` 去重，以及随后的全树 `MatchesBase()` 扫描；另指出 XML `<summary>` 缺少闭合标签。
- 先查记录：按 `DormantMonster`、`DormantRoster`、`MonsterTable` 搜索 fix-log 与 localization README，无历史同项记录；本轮前几次 PR #2532 审查修复记录只存在于 PR 分支上下文，本次是新的审查要求，不是旧修复丢失。
- 证据/根因：`ICollection.Remove(item)` 直接 `fast.TryGetValue`，legacy `DormantMonsters.Add/替换` 后 stale `fast` 会漏删或误删替换后的条目；`KeyComparer.Compare` 每次比较都无去重地写入 `touched` 数组，重复只读 `TryGetValue/ContainsKey/this[]` 在 100 条目表约 16 次即可填满 256 槽，随后触发 `touchedOverflow`，下一次表读/`Version` 走全量 `MatchesBase()`；原 `ObserveLegacyChanges` 的嵌套循环为 `O(count²)`。
- 修复：`ICollection.Remove` 在读取 `fast` 前先 `ObserveLegacyChanges()`。用固定容量时间戳开放寻址表（2048 槽、去重上限 1024 个不同键）+ `touchedOrder` 记录唯一访问键，`Remember` O(1) 去重，`ClearTouches` O(1) 只推进 generation；`ObserveLegacyChanges` 遍历唯一键列表而无嵌套去重；真正超过上限时保留 `touchedOverflow` → `MatchesBase()` 回退，并在检测到变化时 `version++`/`RebuildFromBase()`。补上 `<summary>` 闭合标签。
- 修复提交：PR 分支 `fix/dormant-monsters-abi` `ac5aa3c53`（前 `1377ee826`，已 rebase 到 `9bfba3f5d`）；本地整合分支 `710b91114`（cherry-pick）。
- 验证：`dotnet build GameServer.slnx -c Release` 0 warnings / 0 errors；Data 49、Core 571 passed / 1 skipped、Gateway 72 passed / 2 skipped（`analysis/pr2532-final2-build.log`、`analysis/pr2532-GameServer.*.Tests.log`）。临时本地探针（未提交）：4/4 覆盖 legacy Add+`ICollection.Remove`、legacy 同键替换后 Remove(m1) 返回 false 且保留 m2、5000 次 legacy 只读查找不溢出且 `Version` 不变、>1024 唯一键触发回退仍能发现同计数替换、10,000 次预热 `Version` 0B 分配。同一 Release 探针（`scratch/probe2532-review2`）13 项 PASS：legacy/owned/mixed 写入、替换、删除、清空与 twin-boss 缓存；10,000 次预热 `Version` 在 128/512 条目为 0B 分配、0.111–0.205ms（多次运行）；2,048 次 buried add 为 1.497–1.728ms/320,176B（n=128）与 1.501–1.536ms/282,272B（n=512），与修复前头 `1377ee826` 的 1.543/1.535ms 同量级。`git diff --check`、docs scan、pr_warnings 干净；离线 `mod-compat` 9 个发布包 0 missing；未重跑实机客户端（本次仅改表失效/去重与删除观察，未改 Grand Arena 行为）。
- 本地整合验证：`local/integrated-fixes` 同步后 `dotnet build GameServer.slnx -c Release` 0 warnings / 0 errors；Data 49 passed、Core 572 passed、Gateway 73 passed / 1 skipped（`analysis/local-integrated-review-build.log`、`analysis/local-integrated-GameServer.*.Tests.log`）。
- 风险与回退：新的固定去重表每个区域增加约 20KB 托管内存；只读 legacy 查找的键上限为 1024 个不同键，之后回退全量比较保证正确性；owned 写入仍即时 `version++`，legacy 写入仍在下一次读/`Version` 观察。回退：本地 `7b30e5f0f`，PR 回退 `1377ee826`（或 revert `ac5aa3c53`）。
- 相关：LocalExile/LocalExile PR #2532、review `6478716103`；同分支既有 Grand Arena 实机证据未改逻辑，本次没有新的实机运行。

---

## 2026-12-24 09:31 PR #2571 Round 2 审查修复：货币源拒绝偷取物品与全零选择器，独立校验库存 ID

- 现象：PR #2571 Round 2 审查（review `6484740976`，审查头 `a8818ca07`）指出 `FindWorldObjectCurrencySource` 仍接受 `Stolen`（Heist 违禁品）堆叠；且 `0x74`（`InventoryId=42, ItemId=0`）或 `0x79`（`TypeHash=0`）的全零/残缺选择器可绕过所有匹配条件，让任意库存中的任意货币被接受。
- 先查记录：复核本文件 2026-12-24 02:10 的 PR #2571 审查修复条目与 `Mods/localization-zh/README.md`，确认这是同一钩子上一轮加固后的新增边界，非历史修复丢失或回归。
- 证据/根因：`WorldObjectCurrency.Find` 的原版背包查找有 `!i.Item.Stolen`，但 `FindWorldObjectCurrencySource` 的源校验没有 `item.Stolen`；原条件把 `source.InventoryId != context.InventoryId` 放在 `context.ItemId != 0 && (...)` 内，导致无 `ItemId` 时库存不校验；同时没有任何条件拒绝 `CurrencyTypeHash == 0 && ItemId == 0` 的请求，mod 可借空选择器让任意 `Stack` 通过。
- 修复：`GameEvents.FindWorldObjectCurrencySource` 开头在 `context.CurrencyTypeHash == 0 && context.ItemId == 0` 时直接 `return null`；校验条件新增 `item.Stolen` 拒绝，并在失败日志里写明必须提供 requested **non-stolen** stack；把库存匹配改为独立的 `context.InventoryId != 0 && source.InventoryId != context.InventoryId`，把物品匹配改为独立的 `context.ItemId != 0 && source.Stack.Id != context.ItemId`；保留货币类型哈希、`StackSize > 0`、非空 `Stack`/`Item`/`Consume` 校验。
- 修复提交：PR 分支 `feat/owlstorage-currency-source` `29a7d305f`（在其上为 rebase 后的 `518ecafa3`；当前 base `dea1ac23d`，含已合并的 #2532）；本地整合分支 `dccf004c5`（cherry-pick）。
- 验证：PR 最终头 `dotnet build GameServer.slnx -c Release` 0 warnings / 0 errors；Data 49、Core 571 passed / 1 skipped、Gateway 72 passed / 2 skipped（`analysis/pr2571-r2-build.log`、`analysis/pr2571-r2-GameServer.*.Tests.log`）。临时本地 Gateway 探针（未提交）**4/4**：抛异常/空字段/零堆叠/错误哈希/`Stolen` 源均被跳过并落到后续有效源；精确 `ItemId+InventoryId` 校验；`ItemId=0` 时库存不匹配仍被拒；`TypeHash=0,ItemId=0` 不调用订阅者并返回 null；`Consume`/`notify` 异常隔离。`docs scan` 无发现、`pr_warnings` 无警告、`git diff --check` 干净；离线 `mod-compat` 9 个固定发布包 0 missing。未做实机验证（本改动只收紧钩子字段校验）。
- 本地整合验证：`local/integrated-fixes` cherry-pick 后 `dotnet build GameServer.slnx -c Release` 0 warnings / 0 errors；Data 49 passed、Core 572 passed、Gateway 73 passed / 1 skipped（`analysis/local-integrated-r2-build.log`、`analysis/local-integrated-r2-GameServer.*.Tests.log`）。
- 风险与回退：`WorldObjectCurrencySources` 不再接受偷取堆叠、全零选择器或库存不匹配的返回源；正常精确点击与重复使用路径不变。若需回退，PR revert `29a7d305f`（本地 revert `dccf004c5`）；不要回退上一轮 `518ecafa3`/`b65dc0e04` 的锁与 Guard 修复。
- 相关：LocalExile/LocalExile PR #2571、review `6484740976`；Round 1 review `6479054702`；上一节 2026-12-24 02:10 的 PR #2571 记录。

---

## 2026-12-24 11:50 进图后几秒的 network 尖峰（新证据：区域进入 + 首次 Poison DoT + timers 284ms）

- 现象：用户进入异界地图 MapWorldsSiege 后的前几秒再次看到 network 暴增并卡顿，过一会恢复；11:54 左右战斗中又一次。
- 先查记录：回看本文件 2026-12-23 19:43（`stats 615 ms`、GC/规则）、17:44 条目与 20:05 精华/原生界面改动；本轮未改 MapHack 逻辑，同一套服务端仍加载。
- 证据（`E:\LocalExile\logs\live-gateway.log`，PID 12880 的 11:41 客户端、Gateway 10:49 起）：
  - 11:48:50.348 生成 MapWorldsSiege 地图 741 ms；11:48:51.436 `slow frame 11542: settle 1055 ms`。
  - 11:48:54.489 `area MapWorldsSiege monsters: created 930 at level 72, planned ... in 360 ms, placed in 425 ms`。
  - 11:48:54.659 `slow handler: 0x007d took 646 ms`；同一段 `Game PlayerEntered took 70 ms`、`Bench PlayerEntered took 34 ms`。
  - 11:48:54.943 `slow frame 73: input 689 ms, area 242 ms`（`monster ailments 193 ms`）；11:48:55.089 `StepPlayerStats took 46 ms`（graph rules 43，GC pause 16 ms，alloc 5.7 MB）。
  - 11:49:04.704 use Quicksilver Flask；11:49:04.737 起 `player stats + 11 skill(s) (changed)`；11:49:05.616 `StepPlayerStats took 84 ms: graph rules 0, GC pause 0 ms, gen0/1/2 0/0/0, thread alloc 0.1 MB`（耗时不在 graph 规则也不在 GC）。
  - 11:49:05.739 起连放 Poisonous Concoction；11:49:06.661 `slow frame 445: area 367 ms ... slowest systems: monster damage over time 339 ms`；随后 107 ms（timers 103）、101 ms（loops）。`[latency] 11:49:11` 的 10 秒汇总还有 RTT max 402.86。
  - 11:54:29.801 `slow frame 10114: area 286 ms (deferred 0, commands 0, input systems 0, timers 284, systems 2)`，`gc pause 0 ms`；此前 11:54:29.514 三只 Undying Cultist 被毒死、掉落 Titan Greaves/Imperial Buckler，随后 ~284 ms 无日志，再出现 map device tracker/MTX 更新。此时它是 **Timers.Update + Events.Drain** 的时间，不是上一段的 DoT systems，也不是 GC。
  - 这一轮所有 slow frame 行的 `gc pause` 都是 0（或仅 16ms 的 stats 例外）。`0x02c9 MapMobsSnapshot` 在进图后仍约 1 Hz；JSON 长度前缀从 0x1914 到 0x19D2（约 6.4–6.6 KB），没看到可解释 600ms 级卡顿的网络发送量。屏幕上的 network 指标与 `[latency] InputQueue/Handler/Message/PongWait` 的阻塞一致，是延迟症状而非带宽暴增。
- 根因：**已排除 GC 与网络吞吐暴增**。11:48 进图时主要是 `0x007d`/PopulateArea 的 425 ms 怪物放置；载入结束后主要是首次 Poisonous Concoction 的 `monster damage over time` 339 ms，以及 84 ms 的 stats 非规则阶段。11:54 的 284 ms 已由新的 `GameArea.Step` 拆分确认为 **timers/events 阶段**（不再是 DoT systems）。具体哪条 timer 回调 / 哪个 event handler 耗时尚未定位（待下一次复现的新日志）。
- 本轮处理（诊断，未修根因）：
  - `src/GameServer.Gateway/Area/GameArea.cs`：`LastStepParts` 把原来的 timers 再拆成 `timers` 与 `events` 两段（`LastStepParts` 其余字段不变）。
  - `src/GameServer.Gateway/Area/AreaEvents.cs`：每个 handler ≥10 ms 时输出 `[area] event Type Handler took N ms`；一次 Drain 总计 ≥20 ms 时输出 `[area] events drain N took M ms`。
  - `src/GameServer.Gateway/Area/AreaTimers.cs`：每个 timer onEnd/onTick 回调 ≥10 ms 时输出 `[area] timer end|tick SourceType took N ms (interval …)`。
  - 以 `Game_TRACE=lag,latency` 重启（`[latency-totals]` 已出现：gc-pause、gc-alloc、stat-builds、proc-cpu）。提交 `483f67020`。
- 验证：`dotnet build GameServer.slnx -c Release` 0 warning / 0 error；Core 572、Data 49、Gateway 73 passed / 1 skipped；`live.ps1 -Release` 启动成功，Gateway 于 11:59 启动、客户端在异界图鉴界面、`[latency-totals]` 已确认有 `gc-pause=`/`stat-builds=`。**根因校验/优化尚未进行**，需下一次进入地图/放毒/战斗时读取 `[area] event...` / `[area] timer...` 新日志。
- 风险与回退：仅增加诊断日志与分段计时，不改游戏逻辑；事件/回调的 Stopwatch 调用在热路径但只在耗时≥10ms 时输出，影响极小。回退此提交即可（或移除新增 using/计时行）。
- 相关：此前 2026-12-23 19:43 stats 615 ms 诊断（已确认 GC/规则）；`Mods/localization-zh` 20:05 的 MapHack 修改属客户端显示逻辑，不解释服务器 `0x007d`/DoT/timers 的阻塞。

---

## 2026-12-24 12:55 进图后 periodic network 波动进一步定位到 Settlers AreaTick 227ms（子阶段待确认）

- 现象：用户 12:48 仍反馈“还是进图后过一会就出现了这个波动”，并附上 frame 17ms/60fps 的图表，有一段多色曲线同时升高。12:36 进入 MapWorldsShrine 后约 3 分钟再次出现卡顿。
- 先查记录：上一条 2026-12-24 11:50 记录了 11:48 进图时 `0x007d` 646ms / placed 425ms / 首次 Poison DoT 339ms / StepPlayerStats 84ms，以及 11:54:29 的 timers 284ms；本轮读取到了上一轮新增的 `ModuleLifetime` timer 与 [events] 日志。此前 2026-12-23 19:43 的 stats 615ms 是另外一段。
- 新证据（`E:\LocalExile\logs\archive\20261224-125300\live-gateway.log`，原 `live-gateway.log` 在 12:53 重启时归档；时间 12:39:00.983）：
  - `[area] timer tick ModuleLifetime took 228 ms (interval 1)`。
  - 同一时刻 `[events] Settlers AreaTick took 227 ms`；`[frames] slow frame 5489: ... area 229 ms (its step 229: deferred 0, commands 0, input systems 0, timers 228, events 0, systems 1) ... gc pause 0 ms`。
  - 前一行附近 12:39:00.755 有 `=> 0x01a9 monster ... enters the area's wake zone` 等一串世界更新，随后 12:39:00.983 在 AreaTick 完成后马上输出 `0x02c9 ruleset 0xa0 MapMobsSnapshot` 与 `0x02c9[0x04] full village state`；这与 227ms 的卡顿同一帧。
  - 12:36:00.127 `Settlers: Settlers MapOres: none in MapWorldsShrine (no ore room in the level)`：该地图没有 MapOre 房间，Settlers 的 AreaTick 剩余活跃订阅者主要是 `IOperationsHost.cs` 的约 1 秒一次后台运营 tick（`TickOperationsAsync`，除非 village 无 active work/无分解物品）。
  - 整轮还大量出现 `[area] timer tick ModuleLifetime took 10–19 ms (interval 1)`（8 秒内数十次）——它们是**同一个 per-frame PlayerUpdates/AreaTick 外层**反复超 10ms 的累积；>30ms 时仅 12:39:00.983 的 `Settlers AreaTick` 227ms 一条（12:35 另有 necropolis/expandedcurrencies 等 50–60ms 的规则设置事件，但没有同帧慢帧）。
  - `[latency-totals]` 在新运行已出现 12:54:47（gc-pause / stat-builds / bytes-out 等）。
- 当前根因判断：**待验证**。证据直接指向 `Settlers` 的 `GameEvents.AreaTick` 订阅者占用了 227ms 的主线程时间；MapWorldsShrine 无 map ore，因此优先怀疑 `IOperationsHost.cs` 的 `TickOperationsAsync`（`Host.SimulateToNow` / Shipping / Mapping / Disenchanting / `SyncFullVillageStateAsync` 中某段），但尚未拿到子阶段数据。`ModuleLifetime` 只是 per-frame area tick 的外层 timer 来源，不是独立业务逻辑；不能把它当根因名称。
- 本轮处理（诊断，未修根因）：
  - `Modules/Core/Content/Settlers/Operations/IOperationsHost.cs`：AreaTick 外层 Total 计时，≥25ms 输出 `[Settlers] Operations AreaTick took ... (dt, in area)`。
  - 同一文件 `TickOperationsAsync`：`Host.SimulateToNow`、`Shipping.TickAsync`、`Mapping.TickAsync`、`Disenchanting.TickAsync`、`SyncFullVillageStateAsync` 分别计时；总 ≥25ms 输出 `[Settlers] TickOperations N ms in Area (elapsed ...): simulate …, shipping …*, mapping …*, disenchant …*, sync …`（星号表示 changed；星号只附在后三项 change 标志上）。
  - `Modules/Core/Content/Settlers/MapOres/SettlersMapOres.cs`：MapOres 的 AreaTick 包装计时，≥25ms 输出 `[Settlers] MapOres AreaTick took ...`。
  - 重启并继续带 `Game_TRACE=lag,latency`；提交 `442ac1ebc`。
- 验证：`dotnet build GameServer.slnx -c Release` 0 warning / 0 error；Core 572、Data 49、Gateway 73 passed / 1 skipped；`live.ps1 -Release` 重启成功（12:53），客户端已登录到藏身处；`[latency-totals]` 12:54:47 正常出现。**新子阶段日志未等到下一次卡顿，根因修复尚未实现**。
- 风险与回退：仅诊断计时与 25ms 阈值日志，不改逻辑；回退 `442ac1ebc` 即可（保留更早的 483f67020 计时诊断）。
- 相关：前一条 11:50（timers 284ms / DoT 339ms）与 2026-12-23 19:43 stats 615ms；本轮 `[events] Settlers AreaTick` 227ms 是首个能直接对应卡顿帧的具体业务回调。

---

## 2026-12-24 13:15 刚进入地图再次卡顿：13:05 的 323ms 0x007d 入口工作；加 load-parts 分段

- 现象：装好 Settlers 子阶段诊断并重启后，用户 13:15 发图反馈“刚进入地图出现卡顿”。该次不是 12:39 的 `Settlers AreaTick 227ms` 重现：日志在 13:05:56–57 记录的是另一段 **进入地图的入口处理**。
- 先查记录：上一条 12:55（Settlers AreaTick 227ms），以及 11:50（MapWorldsSiege `0x007d` 646ms / placed 425ms / DoT 339ms）。本轮通过刚加的 Settlers 分段计时确认该次没有输出的 `[Settlers] TickOperations` / `[Settlers] Operations AreaTick`；13:05:38.560 的 `[events] Settlers AreaTick 51ms` 发生在进图之前的藏身处（地图入口慢帧是 .332 → .002），不是这次的 323ms。
- 证据（`E:\LocalExile\logs\live-gateway.log`，13:05）：
  - 13:05:54.332 `slow frame 20470: settle 313 ms, ... area 0 ms`；13:05:54.475 `[area] MapWorldsOvergrownShrine: 12 game system(s)`；客户端 13:05:54 开始 Generates MapWorldsOvergrownShrine；13:05:59 记录 `[LOADING SCREEN] Duration = 4.82961 seconds`。
  - 13:05:56.659 `<= 0x007d area generated: tileHash=0xa79966bf ...`；13:05:56.680 `=> 0x0018 You have entered MapWorldsOvergrownShrine`。
  - 13:05:56.790 `entry: 674 monsters (1 created now, 673 when a player comes near)`；13:05:56.892 `area ... monsters: created 674 ... planned on arrival in 11 ms, placed in 167 ms`；其中 13:05:56.891 `[events] Abyss AreaPopulated took 58 ms`。**这次 167ms 的 placed 不是 spawn 674 只怪物（只 now 建了 1 只），主要是 RunAreaPopulated 的模块回调**（已知 Abyss 58ms，其余合计约 109ms）。
  - 13:05:56.983 `slow handler: 0x007d took 323 ms (ticks answered meanwhile)`；同一时刻 `[load] ... 2.28 s from connect to the client's "area generated", then 323 ms of server entry work`。
  - 13:05:57.002 `slow frame 69: input 341 ms ...`；即 323ms 入口工作挡住了下一次输入轮询。之后未出现 200ms+ 的慢帧；13:10:07 的 111ms DoT 与 13:11:02 的 84ms stats 是更晚的事件。
  - 说明：慢帧发生在客户端仍在 loading 期间（13:05:54–59），但 `input 341ms` 与 network 曲线上的多色尖峰时间一致；不能把 13:05 的这次归给 Settlers tick。12:39 的 Settlers 227ms 那次是真实存在的另一个 stall，其子阶段仍待同条件重现。
- 本轮处理（诊断，未修根因）：
  - `Modules/Core/Game/Player/Messages.cs` 的 `InstanceProtocol.AreaGeneratedId`/`0x007d` 第一玩家入口分支新增 `[load-parts]`：用 `Stopwatch` 对 `pre`、`send-player`、`player-entered-area`、`visit/audio`、`model`、`frames/grace`、`populate`、`remaining/ground`、`weapon/npcs/stash`、`pushout/reply`、`fixtures`、`add-player`、`run-player-entered`、`client-ready` 逐项计时，整个入口 ≥50ms 时一次输出。其他逻辑未改。
  - 提交 `d0cc88cf3`。已在 13:17 重启并登录（13:18:46）取得第一份示例：`HideoutBlankAbyss 370 ms: send-player=193, run-player-entered=120, weapon/npcs/stash=20, fixtures=16, client-ready=11, ...`（其余 ≤2）。这说明入口成本的两大段可能是 `SendPlayer` 与 `RunPlayerEntered` 事件，仍需下一次地图入口的 `load-parts` 确认地图数值。
- 验证：`dotnet build GameServer.slnx -c Release` 0 warning / 0 error；Core 572、Data 49、Gateway 73 passed / 1 skipped；`live.ps1 -Release` 重启成功（13:18），`[load-parts]` 已在藏身处入口实测输出；用户已在游戏中。**13:05 地图入口 `load-parts` 尚未取得**，根因优化尚未实现。
- 风险与回退：仅增加 Stopwatch 和一次性日志（≥50ms 才输出），无逻辑变化；回退 `d0cc88cf3` 即可。Settlers 的 442ac1ebc 诊断保留，等 12:39 类问题再现。
- 相关：上一条 12:55 的 `Settlers AreaTick 227ms`；上上条 11:50 的 `0x007d 646ms` / `monster damage over time 339ms`。当前优先看地图入口 `[load-parts]` 的 `send-player` / `populate` / `run-player-entered` 是否复现 13:05 的 323ms 组成。

---

## 2026-12-24 13:25 13:23 进图 244ms load-parts 与 per-owner load-events 诊断

- 现象：用户 13:23 再次发图“出现了”。这一次拿到了地图入口的 `[load-parts]`（上一轮 13:15 刚加入）。
- 先查记录：接续 13:15 条目（13:05 `0x007d` 323ms），确认该次仍未出现 `[Settlers] TickOperations`；12:39 的 Settlers 227ms 是另一条线，没有被本轮数据复查。
- 证据（`E:\LocalExile\logs\live-gateway.log`，13:23:14）：
  - `13:23:14.907 [load-parts] ... MapWorldsOvergrownShrine 244 ms: pre=0, send-player=43, player-entered-area=0, visit/audio=0, model=0, frames/grace=1, populate=128, remaining/ground=1, weapon/npcs/stash=1, pushout/reply=0, fixtures=18, add-player=0, run-player-entered=42, client-ready=11`。
  - `13:23:14.907 slow handler: 0x007d took 244 ms`；`13:23:14.929 slow frame 16: input 265 ms ...`（gc pause 16 ms）。
  - 13:23:14.773 `entry: 616 monsters (1 created now, 615 when a player comes near)`；13:23:14.835 `created 616 ... planned on arrival in 10 ms, placed in 117 ms`。因此这次 117ms 的 placed 主要不是怪物创建，`populate=128` 的大头仍是 `RunAreaPopulated` 的模块回调。`[events] Ritual AreaPopulated took 38 ms` 是其中一项（其余没有单项 ≥30ms，但合计约 79ms）。
  - 次一级是 `run-player-entered=42`、`send-player=43`、`fixtures=18`、`client-ready=11`。13:05 的 map 入口为 323ms（其中 populate=167），13:23 为 244ms（populate=128）；二者同一类入口开销，随地图模块/Boss/布局变化。
- 本轮处理（诊断，未修根因）：
  - `src/GameServer.Gateway/Modding/GameEvents.cs`：新增 `TimedSubscriber`，对 `RunAreaGenerated`、`RunPlayerEntered`、`RunAreaPopulated`、`RunClientReady` 的每个 owner 单独计时，≥5ms 输出 `[load-events] {Event} {Owner} {ms} ms`；原有 `[events]` ≥30ms 日志保持不变。提交 `bd2040140`。
  - 13:25 重启后藏身处示例：`PlayerEntered Betrayal 25ms`、`Settlers 17ms`、`QuestObjects 14ms`、`Mercenary 10ms`、`ClientReady necropolis 14ms`、`AreaGenerated HideoutEditing 9ms`；`load-parts HideoutBlankAbyss 377ms: send-player=190, run-player-entered=115, weapon/npcs/stash=25, fixtures=20, client-ready=19`。可见入口成本不是单一模块，藏身处主要是 `SendPlayer` 与玩家进入事件；地图需下一次 `load-events` 确认。
- 验证：`dotnet build GameServer.slnx -c Release` 0 warning / 0 error；Core 572、Data 49、Gateway 73 passed / 1 skipped；重启 13:25 成功、客户端在游戏中；`[load-events]` 藏身处样例已输出（见上）。**地图 load-events 尚未取得；优化尚未实现**。
- 风险与回退：只加逐 owner 计时和 ≥5ms 日志，不改逻辑；回退 `bd2040140` 即可。`loaded`/`load-parts` 的 244ms 与 13:05 的 323ms 都是入口路径，尚未修复。
- 相关：13:15 条目的 `[load-parts]`；13:23 的 244ms 说明入口成本可按 `send-player` / `populate` / `run-player-entered` 继续拆分。

---

## 2026-12-24 13:33 两次卡顿：13:27:36 necropolis RulesetAction 313ms + 13:27:41 入口 337ms（load-events 已细分）

- 现象：用户 13:28 左右说“出现了2次卡顿”。`live-gateway.log` 在 13:27:36 与 13:27:41 各有一条 300ms 级阻塞，正好两次。
- 先查记录：13:15/13:23 的 load-parts/load-events 诊断已生效；12:39 的 Settlers 227ms 诊断仍待同条件复现。本次两条都不属于 Settlers AreaTick（本轮没有 `[Settlers] TickOperations` / `Operations AreaTick` 出口）。
- 证据（`E:\LocalExile\logs\live-gateway.log`）：
  - **第 1 次** 13:27:36.883 `[events] necropolis RulesetAction(0xa0) took 313 ms`；同刻 `slow handler: 0x02ca took 314 ms`；13:27:36.884 `<= 0x00e7 Atlas node 0x6764 selected: Overgrown Shrine ...`；13:27:36.886 `slow frame 2380: input 315 ms ... area 1 ms ... gc pause 0 ms`。`[latency-handlers]` 记 `0x02ca=315msx5`。这是停在藏身处、打开/选择地图时发生的 313ms，**不是**进入地图的 337ms；发生在 Atlas 节点选择消息之前（同一连接顺序处理）。
  - **第 2 次** 13:27:41.759 `[load-parts] ... MapWorldsOvergrownShrine 337 ms: pre=0, send-player=68, player-entered-area=0, visit/audio=0, model=0, frames/grace=1, populate=134, remaining/ground=2, weapon/npcs/stash=1, pushout/reply=0, fixtures=62, add-player=0, run-player-entered=56, client-ready=13`；随后 13:27:41.785 `slow frame 18: input 361 ms ... gc pause 18 ms`。相同入口的 `[load-events]`：`AreaPopulated Mercenary 11 ms, Abyss 42 ms`；`AreaGenerated Game 7 ms, Delve 42 ms`；`PlayerEntered Settlers 11 ms, Blight 26 ms`；`ClientReady necropolis 13 ms`（其余 owner <5ms）。`slow handler: 0x007d took 337 ms`。
  - 对照：同一次 13:27:46 藏身处入口只有 78ms，13:27:49 再入 MapWorldsOvergrownShrine 只有 70ms（load-parts 无 ≥5ms 的 load-events）。说明 337ms 的首次地图入口成本随内容和模块状态变化，不是每次固定长；13:23 那次是 244ms（populate 128 / send-player 43 / run-player-entered 42 / fixtures 18）。
  - 13:27:36 的 313ms 未输出 `[necropolis-perf]` 是因为此前改的 necropolis 诊断没有真正安装到运行的 DLL：直接 `dotnet build ...\necropolis.csproj` 用了默认 LocalExileRoot，指向错误的 `Mods/LocalExile`。13:32 改用 `-p:LocalExileRoot=E:\LocalExile\` 后输出到 `Mods\Binaries\necropolis\necropolis.dll`（mtime 13:32:38），13:33 重启后新日志生效：`[necropolis-perf] ClientHandshake handled=False took 54 ms (payload 1817)` 与 `[events] necropolis RulesetAction(0xa0) took 57 ms` 同时出现。13:33:30 藏身处 load-parts 343ms（send-player 182，run-player-entered 104）。
- 本轮处理（诊断，未修根因）：
  - `Mods/LocalExile-Mods/mods/necropolis/Server/ServerBridgeLite.cs`：包装 `DispatchIncomingEnvelopeAsync`→`DispatchIncomingEnvelopeCoreAsync`，若单条 envelope 处理 ≥50ms，输出 `[necropolis-perf] {MessageType} handled=... took ... ms (payload ...)`。下次就能知道 313ms 是 `MorgueRequestState`、`MorgueEstimateCraftResult` 或其他消息。
  - `Mods/LocalExile-Mods/mods/necropolis/Server/NecropolisMorgueUI.Bridge.cs`：`PushMorgueStateAsync` 的 `_service.ComputePreview` 单测 ≥30ms 输出 `[necropolis-perf] ComputePreview ...`。
  - 提交 `maoniufei/LocalExile-Mods` 的 `zh-cn/necropolis`：`34e1461`（已推送 fork）。LocalExile 记录随后提交。
- 验证：`dotnet build 'Mods\LocalExile-Mods\mods\necropolis\Server\necropolis.csproj' -c Release -p:LocalExileRoot=E:\LocalExile\` 0 warning / 0 error；13:33 重启并登录，`[necropolis-perf]` 已在藏身处入口实际输出新日志。**13:27:36 的 313ms 消息类型尚未取到；根因优化仍未实现。** 前面 13:17 的 server build/test（Core 572、Data 49、Gateway 73 passed/1 skipped）仍适用于那批 Gateway 诊断；最新 necropolis 诊断未改 Gateway。
- 风险与回退：仅日志/Stopwatch，不改业务逻辑。回退 necropolis 两个文件/`34e1461` 即可；Gateway 的 13:23 load-events 和 13:15 load-parts 保留。若 `necropolis-perf` 指出 `MorgueRequestState` / `MorgueEstimateCraftResult`，下一步查 `PushMorgueStateAsync`/`ComputePreview`；若是 `ClientHandshake`，查 54ms 的 handshake 固定成本。
- 相关：13:25 条目的 load-events；13:15 的 load-parts；12:55 的 Settlers 诊断。

---

## 2026-12-25 10:45 本地集成分支重放到新 main 后 slow-stats 包装器编译修复

- 现象：上游 PR #2531/#2532/#2534/#2571 合并后，把 local/integrated-fixes 的本地独有提交 rebase 到 origin/main 75bc9323b；Release 构建报 Modules/Core/Game/Skill/PlayerStatsCache.cs(499,20) error CS0103: 当前上下文中不存在名称 currentArea。rebase 文本无冲突，但语义上漏了参数。
- 根因：上游 PR #2506 系列已把 StepPlayerStats 的 currentArea 形参直接用于方法体；本地诊断提交 2e30a5379（原 e3854024f）把方法拆成包装器和 StepPlayerStatsCore(Player player) 时没有把 currentArea 传进去，旧基线时它还是同一方法内的局部变量。
- 修复：StepPlayerStats 的慢阶段计时包装器改为调用 StepPlayerStatsCore(player, currentArea)，Core 签名接收 GameArea? currentArea；仅透传原有参数，不改变 Stats 规则或诊断阈值。提交：与本地 fix-log 同提交 fix(perf): pass currentArea through slow-stats wrapper。
- 验证：E:\LocalExile 在 local/integrated-fixes 上 dotnet build GameServer.slnx -c Release 成功，0 警告 0 错误；main 在 75bc9323b 上同样 Release 构建成功 0/0。dotnet test 三套：Data 49/49、Core 572/572、Gateway 73 通过 / 1 跳过（共 74）；未实机（纯分支重放/诊断代码透传）。
- 风险与回退：改动只在本地分支的诊断包装器，行为等价于重放前的同一 currentArea 作用域；如遇回归可 git revert 该提交，或回到 backup/local-integrated-fixes-20261225-pre-rebase（旧历史 c5209ebbc）。

---

## 2026-12-25 11:55 服务端更新到 main 后复测：11:55:11 MapWorldsSilo 入口 196ms；诊断随 main 丢失后已恢复

- 现象：用户 11:55 发图“又出现卡顿了，不过服务端更新过”。截图生成时间 11:55:33，落在本次 11:55:11 事件之后。当前 checkout 已不是昨天的 `local/integrated-fixes`，而是 `main` (`75bc9323b`, origin/main) —— 服务端更新的同时，昨天加的 `[load-parts]`/`[load-events]`/`[Settlers]` 等诊断没有编译进运行中的 binary。
- 先查记录：沿用 12/24 13:33 的结论（13:27 两次：necropolis RulesetAction 313ms + 入口 337ms）以及 13:15/13:23 的 load-parts。reflog 显示 HEAD 在 11:23 前从 local/integrated-fixes 切到 main；fork 的 local/integrated-fixes（304aeb3d6，2026-12-25 10:46）仍以当前 main 为 base 并包含 38 个本地 docs/diagnostics/perf 提交，且 `git merge-base` = 75bc9323b。
- 证据（更新后 main 运行的归档 `E:\LocalExile\logs\archive\20261225-115647\live-gateway.log`，11:23–11:56）：
  - **11:55:11.422** `<= 0x007d area generated: tileHash=0x771672da ...`；11:55:11.427 `=> 0x0018 You have entered MapWorldsSilo`；**11:55:11.618 `slow handler: 0x007d took 196 ms`**；**11:55:11.639 `slow frame 57: input 215 ms ... area 2 ms ... gc pause?`**（gc=0，`slowest systems monster ailments 1ms, monster scheduler 1ms`）。
  - 11:55:19.582 `[latency] ... InputQueue=217.74 Handler=196.19 Message=196.17`；即该 196ms 体现在此连接延迟尖峰上。没有 `[load-parts]`（main 无诊断分支），只能确认是 0x007d 入口 handler，无法拆出 send-player/populate/run-player-entered。
  - 同一更新后运行还有其他更长的阻塞（不是 11:55 的 196ms）：11:33:50.385 `mercenaries326 RulesetAction(0xa0) took 288 ms` → `slow frame 15724 settle 354ms` + `slow frame 12 input 299ms`；**11:34:12.768 `le-trade-bridge Packet 0x01e2 took 3069 ms` → `slow frame tick ... 2964 ms after ...`**（并已发出 `0x01e3 Market answer to request 12`）；11:28:36.712 `necropolis BuryCoffin handled=True took 116ms`；11:48:33.872 `BuryCoffin 69ms`；11:25:00.184 `settle 391 ms` + 11:25:00.713 `input 521 ms`（启动/首次入口）。这些是不同 owner/路径的独立停顿，不能都归到 map entry。
- 本轮处理：确认服务端已切到 main 后诊断缺失；将 checkout 切回 `local/integrated-fixes`（base 仍是 main 75bc9323b，包含 304aeb3d6 的新 perf fix 与昨天诊断），11:56–11:58 用 `Game_TRACE=lag,latency` 重启。确认 `[load-parts]`/`[load-events]` 恢复：11:58:20.372 `HideoutBlankAbyss 381 ms: send-player=194, run-player-entered=121, ...`；`PlayerEntered Incursion 19ms / Betrayal 24ms / Settlers 18ms` 等。未向 main/origin 推送；`local/integrated-fixes` 仍只推 fork。
- 验证：`live.ps1 -Release` 构建启动成功（11:57 Gateway listening after 12s；client pid 24212）；诊断日志在新运行已输出。本轮没有重新跑 Core/Data/Gateway 测试（只切回已存在的提交，无新的源码改动）。**仍未修复；需等下一次在带诊断的代码上复现 0x007d 196ms/更大入口，才有 load-parts 细分。**
- 风险与回退：切回 local/integrated-fixes 会让运行时包含昨天至今天的诊断和 304aeb3d6/perf 提交，但不改变 main 的功能基线；若要回到纯 main 可 `git switch main`（诊断随之消失）。新增其他阻塞（尤其 le-trade-bridge 3069ms）需要单独处理，不能算在 map entry 头上。
- 相关：12/24 13:33 条目；11:34:12 `le-trade-bridge Packet 0x01e2 3069ms` 是服务端更新后的新强线索；`Mods/LocalExile-Mods` `zh-cn/necropolis` 34e1461。

---

## 2026-12-25 12:11 12:00:20 的 1.2s 帧定位到 StartContentTick；重启后 LECE digest 拒绝及恢复

- 现象：用户 12:00 左右说“刚才又出现了”。`E:\LocalExile\logs\archive\20261225-120124\live-gateway.log`：`12:00:20.081 [area] timer tick ModuleLifetime took 1193 ms (interval 1)`，同 .081 `=> 0x02c9 MapMobsSnapshot`；`12:00:20.110 [frames] slow frame 201: area 1220 ms (its step 1220: deferred 0, commands 0, input systems 0, timers 1202, events 0, systems 18); gc pause 0 ms`；`12:00:20.111 slow frame tick: 0x001c sent 945 ms after 0x001b was read`。无 `[events]` 慢回调日志（说明不一定是单个 AreaTick owner ≥30ms）。
- 先查记录：接续 12/25 11:55 的 post-update MapWorldsSilo 入口 196ms 及 12/24 13:27 的 necropolis 313ms / 入口 337ms。这一条是新的、更大的 `timer tick ModuleLifetime`（interval 1）。
- 本轮新增证据：`AreaTimers` 慢日志现在带 callback 方法名。12:06:52.835（重启后刚进藏身处）显示 `[area] timer tick ModuleLifetime <>c__DisplayClass9606_0.<EveryAsPlayer>b__2 target=<>c__DisplayClass9606_0 owner=0x20000001 took 159 ms (interval 1)`。`EveryAsPlayer` 是 `PlayerTimers.cs` 的通用 per-frame/定时玩家回调封装（`OnTick` 内调用 `AsPlayer(player, updates, run)`）；12:08:56 重启后又输出 `<StartContentTick>b__1 ... took 164 ms`（同一帧 `slow frame 35 area 210 ms timers 203`）和 `<StartPlayerMinions>b__1 27ms`、`<StartResourceRecovery>b__3 10ms`。
  - 因此 12:00:20 的 1193ms 最可能来自 `Game.StartContentTick`（`PlayerTimers` 的 per-frame 内容 tick → `GameEvents.AreaTickRunner.Run(FrameSeconds)`）。12:08:56.490 第一次 `StartContentTick` 用 164ms，12:11:07.761 又是 129ms；这个 per-frame content tick 在每次进入地图/藏身处后的首帧明显偏重。
  - 12:11:07 该次 129ms 时，新增 `[area-tick]` owner 细分已生效：`CurrencyExchange 24ms`、`excitingitems 39ms`、`le-trade-bridge 15ms`、`qol 21ms`（其余 <10ms）。12:00:20 的 1193ms 发生时此 `[area-tick]` 逐 owner 计时还没加，需等下次再捕获；不能用 129ms 的这组分摊当成 1.2s 的同分布。
  - 另外复现了 LECE digest 拒绝：12:02:45.527 `[lece] ... content missing or mismatched LECE content digest. Expected gameplayContentDigest b0b20... or contentRowMapDigest f0ad...`（12:02:45/52 两次，连接被 content refused 后断开）。当时有 2 个 Game.patched 进程（15908/22404，同时 12:01:52-53 启动）；`.merged-cache` 的 mtime 12:02:14 晚于 Gateway 12:01:40 的 `[content] mods ... content f0ad...`。12:05 重新启动（单 client、Gateway 12:05:41 读取 cache 后启动）后 `[lece] ... content compatible` 恢复，12:06:49 进入 HideoutBlankAbyss；之后重启也 compatible。**根因待验证**：疑似重启时 merged-cache 重新生成/多 client 并发读取导致 client 握手 digest 不匹配；未改任何 digest 校验逻辑或 cache 内容。
- 本轮代码（诊断）：
  - `src/GameServer.Gateway/Area/AreaTimers.cs`：timer tick/end 日志现在带 `DeclaringType.Method`、delegate target type、owner。
  - `Modules/Core/Game/Player/PlayerTimers.cs`：在 `EveryAsPlayer` 的 OnTick 外计时 ≥10ms 输出 `[area] EveryAsPlayer tick work.Method target ... owner ... took ... (interval ...)`，本次指出 `<StartContentTick>b__1` 等具体 work。
  - `src/GameServer.Gateway/Modding/GameEvents.cs`：`RunAreaTick` / `RunAreaTickSlowAsync` 对每个 owner 单独计时 ≥10ms 输出 `[area-tick] Owner N ms`（保留旧的 `[events] ... AreaTick took`）。
  - 提交 `3c3bd9040`（当前 `local/integrated-fixes`，base main `75bc9323b` + 已有本地诊断/perf）。**推送 GitHub 暂时失败：`Failed to connect to github.com port 443 after 2078 ms`，待重试。**
- 验证/恢复：12:05/12:07/12:09 多次 `live.ps1 -Release` 重启（12:10 启动 client 28608/24716；用户 12:11:06 登录成功，`[lece] ... content compatible`，12:11:07 进入藏身处）。`[area-tick]`、`[area] EveryAsPlayer tick ... <StartContentTick>b__1` 均已实测输出。本轮仅诊断，**修复未实现**。
- 风险与回退：新增计时和日志只在 ≥10ms 输出；回退 `3c3bd9040` 即可（回到 14ae117b0）。重复 client 与 cache rebuild 的竞态待查；目前不要再重新生成 `.merged-cache` 或改内容 mod，除非重现 digest 拒绝并确认。
- 相关：11:55 条目的 196ms 入口；12/24 13:27 的 313ms necropolis；本条 12:00:20 的 1.2s 是 `StartContentTick`（待下次 `[area-tick]` owner 列表确认组成）。

---

## 2026-12-25 12:53 12:52 MapWorldsSilo 入口 389ms（Betrayal AreaPopulated 127ms）与 [area-tick] owner 细分

- 现象：用户 12:52 发图“卡顿又出现了”。当前服务器进程为 12:49:52 新启动（`[content] ... f0ad...`，Betrayal 12:49:55 加载），客户端 12:49:58 启动，跑的是带 `[area-tick]` / EveryAsPlayer work 日志的 `3c3bd9040`。
- 证据（`E:\LocalExile\logs\live-gateway.log`）：
  - **12:50:09–10** 进入藏身处后的内容 tick：`[area-tick] excitingitems 40ms, le-trade-bridge 57ms, qol 27ms, CurrencyExchange 21ms`（其余 <10）；`12:50:10.036 EveryAsPlayer tick <StartContentTick>b__1 took 177 ms`；`12:50:10.066 slow frame 6: area 215ms (timers 209) gc pause 32ms`。这是重启后第一个藏身处，也有 177ms 的 per-frame content tick。
  - **12:52:27.545 `slow frame 4145: settle 1169 ms`**（客户端 loading）；`12:52:29.480 <= 0x007d area generated ...`；`12:52:29.507 => 0x0018 You have entered MapWorldsSilo`。
  - `12:52:29.613 AreaPopulated Mercenary 11ms`；**`12:52:29.743 [events] Betrayal AreaPopulated took 127 ms` / `[load-events] AreaPopulated Betrayal 127ms`**；`AreaGenerated Game 5ms,17ms`；`PlayerEntered Blight 24ms, Betrayal 36ms`；`ClientReady necropolis 9ms`。
  - `12:52:29.869 [load-parts] ... MapWorldsSilo 389ms: send-player=58, populate=208, fixtures=29, run-player-entered=80, client-ready=9`；`slow handler: 0x007d took 389ms`；`12:52:29.888 slow frame 57: input 407ms ... gc pause 13ms`。
  - 进图后首次战斗：`12:52:34.022 slow frame 191: area 117ms ... slowest systems monster damage over time 113ms`；其他 content ticks 20ms/19ms/15ms/32ms（qolhub, Delirium, StartResourceRecovery）。
- 根因判断（部分待验证）：这次 389ms 的入口成本主要来自 `populate=208ms`，其中 **Betrayal 的 AreaPopulated 单次 127ms**（大量 Betrayal 怪物/`0x02bb` 创建，日志可见 Fortification 3 walls/5 turrets/4 healing totems 等，约 .623–.743），以及 `run-player-entered=80ms`（Betrayal PlayerEntered 36ms、Blight 24ms 等）。同一路径的 1.2s/164ms/177ms 则来自 `StartContentTick` 的 per-frame AreaTick，且 [area-tick] 显示该 177ms 由多个 mod（le-trade-bridge 57、excitingitems 40、qol 27、CurrencyExchange 21 等）分摊。**尚未做优化**；Betrayal 127ms 是否包含冷 JIT/首次使用，还需第二次同进程 Betrayal 入口对比（当前该进程只出现过这一次 Betrayal AreaPopulated 日志）。
- 本轮没有新的源码修改；保留现有诊断。上轮本地提交 `3c3bd9040`（代码）/`bed963840`（记录）和本轮记录需要同步到 fork；前两次 `git push fork local/integrated-fixes` 因 GitHub 443 连接失败未成功（远端仍是 `14ae117b0`，若随后恢复会重试）。
- 验证：诊断日志均已实际输出（`[area-tick]`、`EveryAsPlayer tick`、`[load-events]`）；`content compatible` 正常，没有 digest 拒绝。
- 下一步：优先对 `BetrayalEncounter.Place`（127ms）与 `StartContentTick` 的首次 AreaTick owner（177ms）做分阶段/冷热对比；临时不要重启，以便第二次 Betrayal 入口能验证是否 JIT。
- 相关：12:11 条目（1.2s StartContentTick 首发）、12/25 11:55 的 196ms、12/24 13:27 的 necropolis / 337ms。
