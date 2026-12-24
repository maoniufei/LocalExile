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


## 2026-12-24 00:45 expandedcurrencies 搜索框无法输入中英文 / 通货“符咒”无法存入 / 摘要换行

- 现象（用户 2026-12-24 截图与反馈）：扩展通货面板的搜索框输入不了中文和英文；通货“符咒”（`Metadata/Items/Currency/CurrencyLabyrinthEnchant`，物品卡类别“通货”）不能放进通货仓库，也不能存进 expandedcurrencies；顶部蓝框摘要“已存 18 / 285 种（共 3,704 个）”被折成两行（用户要求单行）。
- 证据与根因（已确认）：
  - **搜索框**：LECE 1.8.1（`E:\LocalExile\Client\nativemods-host\LocalExile.Client.Host.dll`，`AssemblyInformationalVersion 1.8.1+6b19160838d2c31f77e99acef7eac4099993cfdd`，SDK 1.8.1）的真实宿主从不派发 `WM_CHAR`。反编译的 `LocalExile.Client.Host.decompiled.cs`（`Mods/localization-zh/out/tools/host-src/`）里，`INativeBridge.RegisterCharCallback` 只有默认实现 `return NoopDisposable.Instance;`；`NativeShimBridge` 覆写了 `RegisterKeyCallback`/`RegisterMouseCallback`，没有覆写 `RegisterCharCallback`；`NmInputKind` 只有 KeyDown/KeyUp/Mouse*。LECE 上游源码（`LocalExile-ClientExtender` main，commit `6e83c3e`；`src/native-shim/src/phase1_services.cpp` 的 `hook_state_stack_on_wndmsg_pre`）的 switch 也只处理 `WM_KEYDOWN/WM_SYSKEYDOWN/WM_KEYUP/WM_SYSKEYUP` 和鼠标消息，`default: return;`，没有 WM_CHAR 分支。上一轮汉化 overlay（`patches/expandedcurrencies/files/Client/ExpandedCurrenciesClientMod.cs`）把原来的 `TryMapVirtualKeyToChar` 删掉改用 `OnChar`，导致英文路径也被删除，中英文都收不到字符。**仅 `OnChar` 永不触发** 是直接根因；API 文档写 SDK 1.6.0+ 可用，但 1.8.1 真实 NativeShimBridge 未接线。
  - **通货“符咒”**：`data/client.db` 中 `BaseItemTypes` 行 42：`Id=Metadata/Items/Currency/CurrencyLabyrinthEnchant`、Name `Enchant`、Class 30 `StackableCurrency`、Width/Height 1×1；`CurrencyItems` 行 42：StackSize 9、Action `labyrinth_enchant`、Description “Adds an enchantment to an item, or replaces an existing enchantment”；`item_types` 组件只有 `Base,Usable,Stack,RenderItem`（没有逐件附魔/Mods/Imprint 数据），因此它是可按数量计数的普通可堆叠通货。上游 `ExpandedCurrenciesMod.cs` 的 `NonFungibleCurrencyIds` 却列出了它（同目录 `CurrencyLabyrinthEnchantCorrupt` 已被 `ForceIncludeVanillaIds` 纳入），令它不在目录中。`CurrencyStashTabLayout` 及其他按槽位的仓库布局（Blight/Delirium/Delve/Essence/Metamorphosis/Expedition/Heist/Deepwater/Divination/Fragment）都没有它的槽位，所以原版通货仓库页也不能放它（普通/高级/quad 页按 `StashRules` 可放任意物品）。国服名“符咒”来自 poedb.tw/cn/Enchant（英文页同一条目为 `Enchant`，`CurrencyLabyrinthEnchant`）。
  - **摘要换行**：`summary_label` 宽度只有 338（`location 394,0`，标题标签占 390），中文摘要 24 个字符超出宽度被折成两行；字体 `Fonts.SmallNormal`，面板 820 宽。
- 修复：
  - 客户端（`patches/expandedcurrencies/files/Client/ExpandedCurrenciesClientMod.cs`）：把自制 `Label` 搜索框换成原生 PoE `TextBox`（`id = search_input`，`location 118,2; size 382,38; max_length 64; font = Fonts.Normal; caret_colour = Colours.White;`）。`MountPanelShell` 用 `w.Find<ITextBox>("search_input")` 绑定 `TextChanged`/`Submitted`，设置 `Placeholder = "点击输入名称或描述……"`；键盘、中文 IME 组合与剪贴板均由游戏自身的 TextBox 处理。删除 `OnChar`/`OnKey` 注册、`HitTestSearchBox`、`UpdateSearchDisplay`、虚拟键映射与剪贴板拼字代码；`OnMouse` 改为 `allowWhenTextInputFocused: true`（否则原生 TextBox 聚焦后会被 SDK 的焦点守卫跳过，点击网格不生效），仅在命中网格时 `Handled=true`。清空按钮写 `_searchInput.Text = ""`；`BuildPanelShellUi` 的标题标签 390→232，摘要标签 `location = 236, 0; size = 496, 42;`（右对齐仍是 732 结束，避开 740 的关闭按钮），摘要文本不变。
  - 服务端（`patches/expandedcurrencies/files/ExpandedCurrenciesMod.cs`）：从 `NonFungibleCurrencyIds` 移除 `Metadata/Items/Currency/CurrencyLabyrinthEnchant` 并加注释说明（自动加入 vanilla 目录，“特殊”分类；不加入 `ForceInclude` 也无需改 `IsExcludedVanillaId`）。
  - 词库（`translations/expandedcurrencies-zh.json`）：`currencyNames` 增加 `Metadata/Items/Currency/CurrencyLabyrinthEnchant: 符咒`；`currencyDescriptions` 增加 `替换物品上的固定词缀`；`_meta` 计数 253→254 / 108→109。`glossary/terms.json` 新增语境条目 `Enchant → 符咒`（category `国服通货与物品名`，context `3.29 可堆叠通货物品名（Metadata/Items/Currency/CurrencyLabyrinthEnchant）`），既有 `Enchant → 附魔` 补上语境 `市集与物品分类（市集筛选分类标签）`；重新 `export`。
  - 工具：`tools/expandedcurrencies_zh.py` 计数断言 254/109 并断言“符咒”条目存在；`tools/check_expandedcurrencies_zh.py` 的 `CLIENT_UI_MIN`/`BANNED_CLIENT_UI` 换成新占位和禁用旧占位，新增断言：必须是 `ITextBox` search_input、必须绑定 TextChanged/Submitted、不得残留 `void OnChar(CharEventArgs e)`/`game.Input.OnChar`/`TryMapVirtualKeyToChar`、必须是 `begin TextBox`/`id = search_input;`、摘要 `location = 236, 0;` + `size = 496, 42;`、服务端 overlay 不得含带引号的 `"Metadata/Items/Currency/CurrencyLabyrinthEnchant"`（仍被排除）。
  - 文档：`Mods/localization-zh/README.md` 更新 253/108→254/109、OnChar 句改为原生 TextBox 说明并补“符咒”记录；`Mods/localization-zh/docs/mod-localization.md` 第 100 段同步“不要改回 OnChar/OnKey 虚拟键映射”的警告与原因；本 fix-log。
  - 副本与推送：`E:\LocalExile\Mods\expandedcurrencies-zh-pr`（用户 fork，`origin=https://github.com/maoniufei/LocalExile-Mods.git`，分支 `fix/expandedcurrencies-handshake-catalog`）同步两个 overlay、生成后的 `ExpandedCurrenciesZh.cs`；提交 `777d6a7ef12146d8b9f8d27bceedf34d10970bb9`（search TextBox + Enchant currency）与 `5c4c7d019786f95ab0e505a247822a39c1ef3492`（搜索框字体 `Fonts["TextBox"].Normal`→`Fonts.Normal`，与 StashQol 的可用 TextBox 一致并确保中文可显示）；`git ls-remote` 核对远端 HEAD=本地 HEAD=`5c4c7d0`。未向上游推送、未建 PR/tag/Release。
- 验证：
  - `scripts\zh-mods.ps1 Build -OnlyMod expandedcurrencies` 成功；客户端 `dotnet build` 0 warnings / 0 errors；`out/reports/expandedcurrencies/localization-check.json` `ok: true`（currenciesNamed 254、descriptionsLocalized 109、overlayFiles 2、errors []）；构建日志 `out/logs/expandedcurrencies-search-textbox-enchant-build.log`；产物 `out/packages/expandedcurrencies-2.0.1-zh-CN.zip`。
  - `glossary.py check` 通过：1357 条规范术语、7 个语境区分词形、5757 条翻译记忆；`glossary.py audit` 通过：5757 条记忆、110 份受控 overlay/专用译文；`check_expandedcurrencies_zh.py` fast path `{"ok": true, ...}`。
  - Waypoint 静态审核 `WaypointInstaller.dll static-audit`：`Validation: 0 error(s), 0 warning(s)`，`Outcome: UPGRADED (from v2.0.1)`，`0 error(s), 0 warning(s)`，日志 `out/logs/expandedcurrencies-search-textbox-enchant-static-audit.log`（游戏运行期间它只做静态审核；随后用户关闭游戏）。游戏关闭后重跑 `zh-mods.ps1 Check -OnlyMod expandedcurrencies` 通过（`Waypoint package validation passed`，0 error / 0 warning，日志 `out/logs/expandedcurrencies-search-textbox-enchant-check.log`）；再执行 `zh-mods.ps1 Install -OnlyMod expandedcurrencies` 成功（`Installed expandedcurrencies v2.0.1`、`Verified loaded client assembly for expandedcurrencies: expandedcurrencies.Client.dll sha256=BB59AB69D2B354DB…`、`Verified installed server files for expandedcurrencies: 8 files match the reviewed package`；日志 `out/logs/expandedcurrencies-search-textbox-enchant-install.log`）。安装器把旧文件留在 `E:\LocalExile\Mods\.replaced\7ce34e43fbdd4c1b8afab97436bff1d5`（卸载前）与 `.replaced\cf778b919b4e4037bbab5ef584d8d546`（启用状态），存档备份 `C:\Users\18622\AppData\Local\EmulatorWorkspaceLauncher\backups\089957E7F8CEE79A\20261224-005019-e26bf24e` 等；用户设置与启用状态保留。安装后逐文件核对：`Client\Mods\expandedcurrencies\expandedcurrencies.Client.dll` = 包内 = `BB59AB69D2B354DBE59EBB757A5A04B473103C1254D2BE76E07FB792C37EB02A`；`Mods\Binaries\expandedcurrencies\ExpandedCurrenciesMod.cs` = `B6C8F0FA4FC6456BB71485BFF7EA99B95B5559CC918156348284271510415A93`、`ExpandedCurrenciesZh.cs` = `63AED2655D60E26E2E3F20897A630DE429E09AB19AA2A8171116B95C6D902FD2`（与包内一致；settings.defaults.json/settings.json 为用户可保留文件）；ZIP `F9822B43ABD769434BB17370E67608F8B8948B4230610AAA2ADFD79402AC51EA`。 安装后 Gateway 日志 `logs/live-gateway.log`：`00:50:20.996 [mods] unloaded expandedcurrencies` → `00:50:38.655 [mods] expandedcurrencies: 371 methods compiled in 19 ms` → `00:50:38.656 [mods] expandedcurrencies: loaded (quickStash=True, keep=0)` → `00:50:38.657 [mods] loaded expandedcurrencies 2.0.1 (feature, 5 hook(s))`（服务端脚本热编译与加载成功，无错误；因无客户端连接，未跑 `/ec` 统计或看到新目录的 286 槽位日志）。
  - 尚未实机验证：搜索框的鼠标聚焦/中文输入法/英文输入/摘要单行外观，以及存入符咒的实际交互，需用户在游戏内确认（本轮做到构建、静态/运行时审核、安装与安装后逐文件哈希核对，未启动游戏测试）。未改动任何客户端输入协议或存档格式，符咒仍是新加入目录的 vanilla 通货 ID。
- 风险与回退：改动只影响 expandedcurrencies 客户端搜索 UI 与服务端目录成员；原有 `/ec` 命令、计数存储键、协议字段不变，符咒按 TypeHash 计数存储。若实机发现新 TextBox 与原生焦点/点击冲突，可回退 `.replaced` 或 `out/backups/expandedcurrencies-2.0.1-pre-search-textbox-enchant-20261224-004130/`（旧 overlay/manifest/词库/工具/旧 ZIP 与 package；旧 Client DLL SHA-256 `C59179F3FB4D62D406D5490A34C9BE86ECCE2933D4BD6040267202BDA244BBDC`）；提交回退 `5c4c7d0`、`777d6a7`，恢复旧 overlay 后重跑 Build/Install。
- 相关：LECE 源码仅用于诊断（`LocalExile-ClientExtender` main `6e83c3e`；未改动）；`poedb.tw/cn/Enchant`；`translations/expandedcurrencies-zh.json`；`out/backups/expandedcurrencies-2.0.1-pre-search-textbox-enchant-20261224-004130/`。


## 2026-12-24 00:54 expandedcurrencies 打开面板游戏闪退（`.ui` 的 max_length 是无效属性）

- 现象：用户重启游戏后打开扩展通货面板（“扩展背包”），游戏在 00:54:26 后立即闪退；00:54:37 生成 `C:\Users\18622\AppData\Local\CrashDumps\Game.patched.exe.33904.dmp`。此前 00:50 安装的首版修复（`777d6a7` + `5c4c7d0`）刚让搜索框改为原生 `TextBox`。
- 证据（`E:\LocalExile\logs\nativemods-shim.log`）：
  - `[+34646.359ms] [WARN] [GUARD] Caught native exception inside a guarded call: code=0xC0000005 rip=0x7FF6B5026974 (exe_rva=0x786974) thrower_base=0x0 tid=41804`
  - `[+34646.391ms] [ERROR] [UI] ui_create_window('Metadata/UI/Mods/ExpandedCurrencies/Panel_2.ui') failed (st=-10, rc=0, ex=0xC0000005 addr=0x7FF6B5026974 'Caught Win64 ACCESS_VIOLATION (0xC0000005) via VEH')`
  - `[+34666.877ms] [ERROR] [VEH-DIAG] Native exception outside guard: code=0xC0000005 rip=0x7FF6B55421DB (exe_rva=0xCA21DB) fault_addr=0x348 rcx=0x340 rdx=0x7EE24AE66FA78EB4`
  - 用 Python + minidump 解析转储：异常线程 0x8a1c，`ExceptionCode=0xC0000005`、`ExceptionAddress=0x7ff6b55421db`、`ExceptionInformation=[0,0x348]`；`Rax=0x340/Rcx=0x340`，栈扫描到 `frame.ingame_on_instance_details`/`world.entity_mgr_remove`/`world.base_world_init_area` 等（后续崩溃）。用 pefile/capstone 反汇编 `0x786974` 与 `0xCA21DB`，两者都在 `std::unordered_map` 的桶索引处（`mov rax,[rdx+8]` / `mov rbx,[rax+8]`）；地址库 `ui.world_label_mgr.label_to_entity_map=0x4e0` 与 `0x4e0/0x4f0/0x508` 访问吻合（后续崩溃来自同类的 map 查找）；`0x786940` 函数被 `0x77b77b…0x789aab` 的 UI 代码多处调用。
  - 根因确认（LECE issue #18 “fix(ui): lint .ui properties against the game's parser…”）：`max_length` 不是 3.29.3d `.ui` 解析器的合法关键字；`UiLayoutLinter.KnownProperties` 没有 `max_length`。用 LECE 1.8.1 的 `UiLayoutLinter.Lint` 对本轮生成的 `BuildPanelShellUi` 结果打分：去掉 `max_length` 后 **0 diagnostics**；把旧行 `max_length = 64;` 插回去得 **1 条 Error UI013**：“Unknown property 'max_length' on stock control 'TextBox': the 3.29.3d parser logs "Unrecognised property" and the window load fails. Remove the line or set the state from code instead (e.g. ICheckBox.IsChecked, ITextBox.MaxLength).” 所以闪退来自上一版写入 Panel.ui 的无效 `.ui` 属性（不是 TextBox 控件本身，也不是搜索逻辑）。本轮 LECE 代码与 linter 文件在 `D:\Users\18622\Documents\deepseek-harness\default-workspace\scratch\ce`（只读诊断副本）与 `out/tools/host-src`。
- 修复：`patches/expandedcurrencies/files/Client/ExpandedCurrenciesClientMod.cs` 的 TextBox `.ui` 构建串中删除 `max_length = 64;` 并在 `MountPanelShell` 的 `_searchInput` 初始化里加 `_searchInput.MaxLength = 64;`（从代码设置，LECE 文档建议）；注释说明原因。`tools/check_expandedcurrencies_zh.py` 新增断言：客户端不得含 `max_length = `（.ui 属性），且必须含 `_searchInput.MaxLength = 64;`。manifest overlay 哈希更新：Client = `7c36b0a1…` → `0bc6359f4e7e60d177e74cbe564d2d56664545f794d8fa9ec7fc6955b6448927`。文档 `docs/mod-localization.md` 增加 max_length 警告；README 2026-12-24 节追加本条回归修复。提交 `68466c73250f80d570476e0bb7eed10325e2200f`（`maoniufei/LocalExile-Mods`，`fix/expandedcurrencies-handshake-catalog`）并 push；`git ls-remote` 远端 HEAD=`68466c7`。
- 验证：重新 `scripts\zh-mods.ps1 Build -OnlyMod expandedcurrencies` 成功（dotnet 0 warnings / 0 errors，localization-check `ok:true`，254 名 / 109 说明）；`zh-mods.ps1 Check` 通过；`Install` 成功（`Verified loaded client assembly for expandedcurrencies: expandedcurrencies.Client.dll sha256=0C97A10574BE7D81…`、`Verified installed server files for expandedcurrencies: 8 files match the reviewed package`、`Installed expandedcurrencies v2.0.1`）；日志 `out/logs/expandedcurrencies-search-textbox-enchant-{build,check,install}.log`。新 Client DLL SHA-256 `0C97A10574BE7D8195017BA58E40EE6F5B64DD98F9BAAC5FAE45907BC51A6EEA`、ZIP `212A13AEB982466F2FA3E73F11F714A4019749E7DDC6CA5FA55498374A25D64A`；安装后 `Client\Mods\expandedcurrencies\expandedcurrencies.Client.dll` 与包内同哈希，服务端 `ExpandedCurrenciesMod.cs`=`B6C8F0FA…`、`ExpandedCurrenciesZh.cs`=`63AED265…` 未变。旧文件（00:59 重装前）在 `.replaced\6415ee66f65148a6a048523504eb149b`（卸载前）与 `.replaced\febe43e93f2d4fbabc9b73d9e93ac8ff`。**尚未再次实机验证**：用户需重启游戏后点开面板确认不再闪退；中文输入法、摘要单行、符咒存入仍待实机确认。`UiLayoutLinter.Lint(Panel.ui)` 0 diagnostics 与旧属性必报 UI013 是静态证据，不等于实机通过。 00:54:25 的 Gateway 日志还出现了 `catalog ready (286 slots: 36 mod orbs, 250 vanilla, 43 LECE icon overlay(s))`（原 285 / 249 vanilla）：证明符咒已进入服务端扩展通货目录，并且没有 `zh-CN catalog ... missing` 警告。
- 风险与回退：修复只删除一个无效 `.ui` 属性并改用 `ITextBox.MaxLength` 代码设置，不改变协议/存档/数据。若实机仍有问题，可回退到 00:50 前的旧 Client DLL（`BB59AB69…` 的首版或 `C59179F3…` 的上游前版）或 `out/backups/expandedcurrencies-2.0.1-pre-search-textbox-enchant-20261224-004130/`；提交回退 `68466c7` 后再退 `5c4c7d0`/`777d6a7`。注意：`max_length` 的 `.ui` 属性是无效的，回退到含 `max_length = 64;` 的版本会再次闪退，不要回退到 `5c4c7d0` 的首版 TextBox 布局；正确回退是不使用 TextBox 的 `91ccff5` 或更早版本。
- 相关：LECE issue #18（已并入 1.6.0 的 UiLayoutLinter，KnownProperties 为 3.29.3d 79 个关键字）/ `UiLayoutLinter.cs`；崩溃转储 `Game.patched.exe.33904.dmp`；`nativemods-shim.log`；`out/logs/expandedcurrencies-search-textbox-enchant-{build,check,install}.log`；上一节 2026-12-24 00:45。


## 2026-12-24 01:55 MapHack 异界图鉴/升华试炼隐藏、事件标签生命周期统一、保险箱重复、路径线与目标图标拆分

- 现象：用户确认的 6 项：① 异界图鉴打开时 MapHack 不隐藏（回归）；② 升华试炼窗口打开时不隐藏；③ 普通「保险箱」与「XX的保险箱」/「大型保险箱」同时出现；④ 矿藏事件完成后标签不移除（回归）；⑤ 路径目标标签与大地图图标名称重复成一个事件两个标签；⑥ 事件结束后标签消失的规则分散，需统一。
- 先查记录：逐条阅读了 `Agents/docs/dev/fix-log.md` 的 2026-12-23 20:05 精华条目、17:44 条目以及 `Mods/localization-zh/README.md` 的原生界面/Atlas/图标生命周期条目。确认 2026-12-22 的重复标签修复曾加入 `TryFindOverlappingDrawnTarget`，但当前 overlay 中已经不存在；`AtlasScreenDetector` 的 `MostChildrenWithin(..., NodesOwnParts=100, ...)` 也与旧实现的 80 阈值不同。以上两个都是「记录有、代码丢失/漂移」的回归候选。
- 根因（实测确认）：
  - **Atlas 不隐藏的直接原因**：`filthy-cheater-mod/mod.json` 的上游 0.3.0 `nativeClient` 没有声明 `rawAccess: true`。LECE 的 `IRawMemory` 读取抛出 `RawAccessDeniedException`，`GameController.TryReadMemory` 将 `_noRawAccess` 置真，`NodesOnScreen.Center()` 对所有控件返回 null。诊断日志实测：`raw access denied by the host` → `nodesOnScreen controls=0 parts=191` → 从未进入 `AlignAtlas`。因此节点对齐从未成功（所谓 Atlas 修复实际上一直依赖未获授权的 RawAccess）。
  - **修复后实测**：在 `mods/filthy-cheater-mod/mod.json` 的 `nativeClient` 中声明 `rawAccess: true` + `rawAccessJustification`；LECE 授权后 `nodesOnScreen controls=191 parts=191`、`align n=133 c=191 votes=150 pairs=133 result=fit`，异界界面打开后 MapHack 隐藏。没有 RawAccess 就无法用 `NativeHandle+0x168` 读控件缩放，节点对齐方案不能工作。
  - 同时把 `AtlasScreenDetector` 的 `MostChildrenWithin` 阈值恢复为 80（原实现的 `FindWideChildrenWithin(..., 80, ...)`），避免 80–99 个直接子项的 191 控件候选继续向子项下钻耗尽 300 次访问预算；该点与 rawAccess 修复一起生效，未单独隔离验证。
  - 升华试炼窗口不是 `GamePanel`，且可能是嵌套的窄窗口，不满足原「大浮窗」尺寸。新增**有界标题探针**（≤500 控件、深度 12）：看到可见控件文本含「升华试炼」即隐藏 MapHack，并在 200 ms 浅扫描中使用；同时检查父级矩形只用于报告尺寸。**未实机打开该窗口验证**。
  - 标签生命周期统一：`MapIcons.IsFinished(icon, kind, entity, revealed)` 成为地图图标层与目标层共用的完成判定——已揭示图标再次 hidden、实体 Opened、Shrine/Delve/MapOre `!IsTargetable`、Syndicate `!IsAlive`、任意怪物实体死亡/Hp<=0；`RefreshIcons` 的 `IsFinishedIcon` 与 `IsFinishedTarget` 都改走它，不再按 kind 各自维护两套分支。
  - 另加 1 s 生命周期心跳：`GetMinimapIconsCached(IconLifecycleHeartbeatMs=1000)` 独立于自适应刷新退避（图标 15 s/目标 30 s），记录可见 EntityId 到 `_revealedIconIds`；发现 revealed 图标重新 hidden 时把 `_lastIconRefreshMs` 置 0，让图标层尽快重绘。之前两个刷新路径都只在各自退避间隔观察，快速事件的可视窗口可能完全落在间隙中。
  - 保险箱：地图图标层在分类 Strongbox 后用 `ResolveDisplayName` 取具体名称；新增 `DropGenericStrongboxesWithNamedNeighbor` 与 `DropGenericStrongboxTargets`——同 Strongbox 家族、6 格内有具体名称（非「保险箱」）时去掉普通「保险箱」条目；目标标签用新增 `ResolveMinimapIconLabel`：非 Boss 统一用地图图标规范名，Boss 保留具体名，Strongbox 先取具体 DisplayName。**未实机验证具体保险箱重名场景**。
  - 路径线与目标图标拆分：`TraceLines` 的菜单文案改为「路径线」（保留原配置键与值），新增 `TargetIcons`（「目标图标」）开关，**默认 false**。`needTargets` 取两者 OR；`needMobs` 与服务器 Boss 订阅也取两者 OR；`pathWanted` 仍只由 `TraceLines` 控制。绘制时 `drawnTargets = s.TargetIcons && mask!=0 ? _targets : []`；只有真正绘制目标图标时才把它传给 `MapIcons.Draw` 做重叠去重。都开时恢复旧 `TryFindOverlappingDrawnTarget`（屏幕距离 ≤1px 的目标位置跳过地图图标），避免同事件两份标签；只开路径线不画目标图标。
- 验证：
  - `zh-mods.ps1 Build -OnlyMod filthy-cheater-mod` 0 warnings / 0 errors；`Check` 通过（`ok:true`，警告仅 RawAccess 已知声明）；`Install` 成功。
  - 最终安装 Client DLL SHA-256 `208A47D524BD2202B74CDAE0B1D205F0A7B747666D73D655403C482E0E93DE8D`；Server DLL `1E2A204BACAA74CE4DE86FBA6F72FDCF9D2FE0424B953C26CA7D49519F6F9098`；ZIP `5556D21EBF8C80AD6F730F0814CB4A1675DDD834E1ACE3C2403B5D9B950C63DB`。安装后两侧 DLL 与审核包同哈希。
  - **实机确认**：修复后与清理诊断后的最终构建分别打开异界图鉴（按 G），截图显示 MapHack 标签/图标消失；Server 日志显示 Atlas 节点 133 与实际控件 191 对齐成功（`align … result=fit`）。
  - **未实机验证**：升华试炼窗口、保险箱/大型保险箱重叠、矿藏完成后消失、精华/裂隙等所有事件完成态、路径线/目标图标四组合；需要下一次实机确认。
  - 日志：`analysis/stats-stall-20261223/v5-filthy-build.log`、`v5c-filthy-{check,install}.log`（工作区）；Atlas 诊断文件 `Client/atlas-debug.log` 仅诊断时存在，已删除不再写入。
- 规则：已在 `E:\LocalExile\AGENTS.md` 与 DSH 工作区 `AGENTS.md` 增加「修改任何 bug 前先查 fix-log 和 localization-zh README；方案/记录必须写查过条目与结论，未查记录不得改代码」；`check_filthy_zh.py` 增加新 marker。
- 本地安装器：`Mods/localization-zh/tools/waypoint-installer/Program.cs` 的 `AuditPackages` / `PrepareClientChanges` 现在按**审阅过的 package manifest** 的 `nativeClient.rawAccess` 传 `allowRawAccess`（仅当该包自行声明时为 true；未放宽其它包）。NC009 警告仍打印，Check/Install 通过。
- 风险与回退：RawAccess 仅用于 Atlas 节点对齐和节点屏幕坐标计算，不写游戏内存；但权限提示会出现（NC009 warning 已由本地 installer 按 manifest 明确允许）。未切换 rawAccess 前可用旧构建。其余为客户端绘制逻辑，无服务端/协议改动。回退点 `.replaced\fb25b8a71b75464abdbf08231b3daa79`（Clean 安装前）与更早备份；旧 DLL 哈希见上一条目。
- 相关：本地 overlay 与 `maoniufei/filthy-cheater-mod` `feat/maphack-zh-improvements` 提交 `6fb5106a4ced0c5904977e2b65503ac9b2449060`（已推送）；LocalExile 规则与记录提交 `0e1870d39`；`Mods/localization-zh/README.md` 本节。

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


## 2026-12-24 09:55 qolhub 1.5.0 更新：合并本地汉化与 1.4.2/1.4.3 客户端功能，补充 QOL 经验 / QOL 吸取汉化

- 用户请求：上游 `Friitche/LocalExile-QOL` 已更新到 **QOL Mods 1.5.0**（commit `a99e11a6e540cc212add48ed30383af997fe3379`，tag `qolhub-v1.5.0`，2026-12-23T10:09:35Z），要求合并本地汉化、补充新增汉化并合并本地新增功能后上传到用户仓库。
- 先查记录：按 `Agents/docs/dev/fix-log.md` 与 `Mods/localization-zh/README.md` 搜索 `qolhub`、`QOL`、`HUD`、`Stash`、`Inventory`，此前没有 qolhub 的 fix-log 条目（README 有 qolhub 1.4.1 适配器说明）；按流程先读 `mod更新后汉化流程.md`、`mod更新后汉化方法.md`、`glossary/README.md`，用 `glossary.py lookup` 逐条核对新文案。不是服务端 bug 修复，没有改动 `src/`。
- 证据 / 现状：用户仓库 `maoniufei/LocalExile-QOL@zh-cn/qolhub` 与已安装的 qolhub 均为 1.4.3（`00c0c010`，含 1.4.2 `a1afb66` 的“移除 HUD 重挂/悬停重建，改用原生 Button.Clicked”和 1.4.3 的 Stash/Inventory 面板按钮副本），而 `localization-zh` 的 overlay/manifest/checker 仍停在 1.4.1（`9963a22`）。按流程先备份：`out/backups/qolhub-1.4.3-pre-1.5.0/`（旧 overlay/manifest/译文/工具/README、1.4.3 源码树、旧安装副本、1.4.1 旧包），旧 `out/packages/qolhub/` 移入备份。
- 上游差异（`9963a22..a99e11a`，8 文件）：新增 `Server/QolExperience.cs`、`Server/QolCurrency.cs`、`LICENSE-APACHE.txt`；修改 `README.md`、`Server/Qol.cs`（接入两个新功能，`var filter`）、`Server/QolFilter.cs`（`public ScoreKeyLink? Link => _link;`）、`mod.json`（1.5.0 简介）、`qol.html`（QOL 经验页、QOL 吸取页、永不拾取搜索框与 `loadXp`/`loadCurrency`/`skipBox`）；`Client/` 未变。
- 根因（已确认）：上一次 1.4.2/1.4.3 的客户端功能只提交到用户仓库分支并安装，没有同步到 `localization-zh` 的 `patches/qolhub/files/Client/QolClientMod.cs`、manifest 与 `check_qolhub_zh.py` 的客户端标记（仍断言已删除的 `EnsureHudButtonTopmost`、`TrackHudButtonPointer`、`_hudHoverResetPending` 等），导致适配器滞后、直接构建会失败。
- 修复方式：以 `zh-cn/qolhub`（00c0c01）合并 `upstream/main`（a99e11a），冲突按“新上游结构 + 本地汉化”解决；`Qol.cs` 保留 4 参数 `QolFilter` 构造并加 `new QolExperience(...)`/`new QolCurrency(...)`；`QolFilter.cs` 合入 `Link`。翻译 `mod.json` 新简介、`README.md` 的 QOL 经验/吸取两节与 LICENSE-APACHE 说明、`ZH-CN-NOTICE.md`（1.5.0，`a99e11a`）、`qol.html` 的全部新标签/帮助气泡/交互文字与分类显示映射 `KIND`；`QolExperience.cs`/`QolCurrency.cs` 的 `Name`/`Description`/错误 JSON 文本译为中文，日志、内部 ID、选项键与 `currency`/`card`/`scarab`/`fragment` 分类值保持原样（`/currency/names` 的物品名仍用服务端目录规范英文名，跳过匹配以该名为准）。`translations/qolhub-zh.json` 222 → 250 条（新增 28 条）；新增术语 `QOL XP → QOL 经验`、`QOL Vacuum → QOL 吸取`（`terms.json` 1360 条）。`patches/qolhub/files/Client/QolClientMod.cs` 与 `mod.json` 同步到 1.4.3；`check_qolhub_zh.py` 换成 1.4.3 的标记（`Button.Clicked`、`ClosePanelButtons`、`PanelButtonPanels = [GamePanel.Stash, GamePanel.Inventory]`、`PanelButtonOtherBlockers` 等）并保留“旧 hover 重建/手工命中 `e.Handled = true` 不得回归”的 banned。`manifest` 更新为 20 个上游文件、13 个 overlay、1 个客户端源码 overlay；新增 `reference/qolhub-1.5.0/`（官方 `qolhub-1.5.0.zip` SHA-256 `bf04f7deedacdcd34f168b666cf857f62a8109a7c83476d6d35399f47c3f7ff7`，官方客户端 DLL 与 1.4.1 同为 `ae2d9629…`，含 `SOURCE.json`）；`tools/qolhub_zh.py` 增 `LICENSE-APACHE.txt`、`QolExperience.cs`、`QolCurrency.cs` 并改用新 reference。
- 验证：`glossary check` 通过（1360 术语）、`glossary audit` 通过（5785 条记忆、112 份受控 overlay）；`scripts\zh-mods.ps1 Build -OnlyMod qolhub` 成功（`ok: true`、0 errors，`overlayFiles 13`、`htmlRequiredChecks 63`、`readmeRequiredChecks 25`；payload 64 类/1,622 基底/11,027 描述；客户端 `dotnet build` 0 warning/0 error；日志 `out/logs/qolhub-1.5.0-build.log`）；`Check -OnlyMod qolhub` 通过（`Validation: 0 error(s), 0 warning(s)`，日志 `out/logs/qolhub-1.5.0-check.log`）；用 LocalExile `ModScripts.Compile` 把审核包 10 个服务端脚本编译成功（`COMPILE OK`，`out/logs/qolhub-1.5.0-compile.log`，并实例化 `QolExperience`/`QolCurrency` 读到中文 `Name`/`Description` 和默认 Route 结果），`qol.html` 内联脚本 `node` 语法检查通过。游戏未运行；`scripts\zh-mods.ps1 Install -OnlyMod qolhub` 成功：`Installed qolhub v1.5.0`、`Verified loaded client assembly for qolhub: qolhub.Client.dll sha256=58F3955685AC0B71…`、`Verified installed server files for qolhub: 18 files match the reviewed package`、用户设置与启用状态保留（日志 `out/logs/qolhub-1.5.0-install.log`）。安装后逐文件复验（`out/logs/qolhub-1.5.0-postinstall-verify.txt`）：包内 18 个非用户文件与 `Mods/Binaries/qolhub` 字节一致，`settings.json` 仅编码格式不同（JSON 解析相等），`Client/Mods/qolhub/qolhub.Client.dll` = 包 = manifest = `58F3955685AC0B71AF80333E5D12F5F3686A7EE90B579932D444C699B4790C73`，`data/mods/qolhub/{autoflask,characters,options}.json` 哈希不变。**尚未进入游戏实机验证**（未启动客户端，未测试 XP/Vacuum 行为与新页面观感）。
- 产物哈希：ZIP `out/packages/qolhub-1.5.0-zh-CN.zip` `914166C1BCC62326BB765B66F3BE9C1CCC50E94D15340A214283721ACE7D7193`；报告 `out/reports/qolhub/localization-check.json` `9D10D2E8CA9E15CC144F77D4953829C04F896291EB7198047EB424C8DCD90994`（`ok:true`）。源文件：`Qol.cs E3D10CF9…`、`QolFilter.cs 2368D3A1…`、`QolCurrency.cs 99668608…`、`QolExperience.cs 36963107…`、`qol.html 676997D4…`、`mod.json 5DF3D72C…`、`README.md C15E52B3…`。旧客户端 DLL `06DBEED7…`、旧 1.4.1 包在备份。
- 推送 / 回退：用户仓库 `maoniufei/LocalExile-QOL` 的 `zh-cn/qolhub` 分支提交 `d5c918536740a893a4b7d840e9594b6aadff4698`（合并 `a99e11a` + 本地汉化与客户端功能），`git ls-remote` 核对远端 HEAD = 本地 HEAD；未向上游推送、未建 PR/tag/Release。回退点 `out/backups/qolhub-1.4.3-pre-1.5.0/`、旧安装 `.replaced\bf82e1161cf64c49a3b011e68f90def6`、`.replaced\74712f00addc405898f0da1a97232d17`。风险：真空“永不拾取”搜索列表物品名仍为英文规范名（分类/提示已汉化）；新功能只经过静态编译与默认 Route 检查，未实机；客户端 DLL 的 informational version 取构建时服务器仓库 HEAD `369c89fa3`，只影响版本字符串不影响功能。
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
