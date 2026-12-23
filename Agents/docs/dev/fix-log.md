# 修复记录（Fix log）

本文件是 **项目规则的强制修复记录**（见根目录 [`AGENTS.md`](../../../AGENTS.md) 的 Universal rules）。
每次修复 LocalExile 服务端、模块、任一 mod（含 `Mods/localization-zh` 的 overlay 与本地构建/安装工具）后，
必须在同一次改动里把「问题 → 证据 → 根因 → 修复 → 验证 → 风险/回退」追加到本文件末尾，供后续查询。

- 修复记录追加在最新一节之前或文件末尾均可，但必须保留旧记录，不要覆盖。
- 只写代码本身看不出来的信息：用户可见现象、日志行/行号、实测数据、根因与未证实的假设、取舍和未做项。
- 未实机/未跑测试必须明确写「未验证」；不能把「构建通过」写成「已实机确认」。
- `Mods/localization-zh` 的 mod 修复还要同步写该目录 `README.md` 的对应小节，并记录安装包 DLL 与 ZIP 的 SHA-256 和 Check/Install 日志路径。
- 服务端修复要写明 `dotnet build` 与相关 Core/Data/Gateway 测试结果；PR 相关修复仍必须先按 Universal rules 查上游 PR。

## 记录模板

```text
## YYYY-MM-DD HH:mm 标题（现象关键词）
- 现象：用户看到什么；什么时候；频率。
- 证据：日志原文/行号、截图、探针、命令输出。
- 根因：已确认的原因；未确认的假设要标「待验证」。
- 修复：改了什么，为什么这样改；关键文件、符号、行或提交。
- 验证：构建、测试、Check/Install/哈希。未做/未验证如实写。
- 风险与回退：影响范围、临时规避、回退点。
- 相关：issue/PR/提交哈希、历史修复记录。
```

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

## 2026-12-23 20:05 精华事件完成标签残留（回归，多轮未成功）

- 现象：精华（Essence）事件完成后，地图上的「精华」标签仍留在原地；用户反馈这是回归且之前多轮修复未成功。用户设置 `HiddenIcons=true`（显示隐藏图标）、`IconLabels=true`、`ForceLargeMap=true`、`TraceLines=true`。
- 证据与已确认生命周期：
  - 17:43 的首次截图曾定位到游戏经 `MinimapIconInfo.IsHidden=true` 隐藏已完成的事件图标；探针（`analysis` 中历史 `uiprobe-icons.log`）显示完成的 Essence 图标实体是已死亡的 `MinimapIcon` 标记（`IsAlive=false, Hp=0`），而 `MapHack` 把它当「未揭示的隐藏图标」又画出来。
  - `MapIcons.ShouldDraw` 依赖 `_revealedIconIds` 记住「曾非隐藏」的图标。之前三处会让这份记忆漏掉或清空：
    1. `InvalidateAreaState` 在 `OnAreaEntered` 之后又被 Tick 的区域变化检测调用；此时 `Lifecycle.CurrentArea` 可能为 null，`ForArea(null)` 返回**新的空集合**，把刚由 `OnAreaEntered` 选好的 AreaId|Seed 集合覆盖掉。
    2. 只有 `RefreshIcons` 在 `ShouldDraw` 里记录 `revealed`，`RefreshTargets` 没有记录。两次刷新各自自适应退避（图标到 15 s、目标到 30 s），一个很快打完的精华事件的可视窗口可能刚好落在两次刷新之间，永远没被记为 revealed；完成隐藏后仍满足 `includeHidden && !revealed.Contains(id)`。
    3. `IsFinishedTarget` 只处理 `now.IsMonster` 或 `MapIcons.IsCompletedEntityIcon` 中的 Shrine/Delve/MapOre/Syndicate/Smuggler/Strongbox。Essence 的图标实体是已死的 `MinimapIcon` 标记，不是 Monster，也不在该 switch 内，所以 100 ms 的 `PruneFinishedTargets` 不会移除目标标签，只能等最长 30 s 的 `RefreshTargets`。
- 修复：
  1. `MapHack.InvalidateAreaState` 只有 `Lifecycle.CurrentArea.AreaId` 非空时才重选 `_revealedIconIds`；保留 `OnAreaEntered(args.AreaId, args.Seed)` 选好的集合，不再用空键覆盖。
  2. `MapHack.RefreshTargets` 在遍历到任何非隐藏图标时也把它记入 `_revealedIconIds`（与 `RefreshIcons` 的 ShouldDraw 同一集合），合并两种刷新节奏记录揭示窗口。
  3. `MapHack.IsFinishedTarget` 对带 `IconKind` 的目标调用 `IsTargetIconGoneOrHidden(entityId)`：读 2 秒 TTL 的共享 `_minimapIconsCache`，图标已隐藏或不在列表就视为完成；没有新原生调用、不绕过刷新退避。这样 100 ms 的 prune 可在图标变隐藏后立即清掉精华等事件的紫色目标标签和路径。
  - 改动：`Mods/localization-zh/patches/filthy-cheater-mod/files/mods/filthy-cheater-mod/client/Plugins/MapHack/MapHack.cs`（`RefreshTargets`、`InvalidateAreaState`、`IsFinishedTarget`、新增 `IsTargetIconGoneOrHidden`）；提交 `180b2c9e77f1d821b7a35af16dde7abd84023597`（`maoniufei/filthy-cheater-mod` 的 `feat/maphack-zh-improvements`，已推送）。
  - 检查器：`Mods/localization-zh/tools/check_filthy_zh.py` 增加 marker `IsTargetIconGoneOrHidden`；manifest 已按 overlay 重新计算（overlayFiles 仍为 56 个）。
- 验证：`zh-mods.ps1 Build -OnlyMod filthy-cheater-mod` 0 warnings/0 errors + glossary check/audit 通过；`Check -OnlyMod filthy-cheater-mod` `ok:true`；`Install -OnlyMod filthy-cheater-mod` 成功，安装的客户端/服务端 DLL 与审核包同哈希。
  - Client DLL SHA-256：`FF33B84BB9AAE106F6FED06BA25818C8564CE974CAA162245D64CB09BBB490FC`
  - Server DLL SHA-256：`53D3C05AAA92D0EFF3448E57350D83499A61FA507D3087EA616E0C86B14DC4C6`
  - ZIP SHA-256：`6740BB9F99665BB42A5309AF810FA340301BD8CFE7FA038E6CD4D91FECA7D7AE`
  - 日志：`analysis/stats-stall-20261223/v4-filthy-{build,check,install}.log`。
  - **未做本次实机精华事件复验**（需要游戏内刷到精华事件；已重启客户端进入可玩状态，待下一次实机确认；若仍复现，先看 `MapHack` 的 revealed 集合与本记录第 3 条）。
- 风险与回退：影响仅 `filthy-cheater-mod` MapHack 的图标/目标生命周期，不改事件逻辑或网络协议；最坏情况是事件仍可见时被隐藏（仅在已允许显示隐藏图标且图标被游戏标记为 hidden 时）。回退点：`E:\LocalExile\Mods\.replaced\aa2c21d864784251b0ed054b758b7c8e`，旧审核包哈希在 manifest 历史中。
- 相关：此前 7daf828（IconRevealMemory）、7500aa4（仅主事件图标）、18:03 本地 Smuggler/Strongbox 修复；`Mods/localization-zh/README.md` 有逐条历史。

## 2026-12-23 17:44 记录（历史，已确认但本次复发）
- `17:44:11.585` `stats 539 ms`、`InputQueue 540.58`，同刻 0x02c9 仍 1 Hz 3840 B；根因是 stats 阶段阻塞，不是网络流量暴增。上游 PR #2563 的药剂使用 stat 缓存修复已于 12-23 合入 `local/integrated-fixes`（基线 `a5c5be6ef`）。详见 `analysis/stats-stall-20261223/findings.md`。
