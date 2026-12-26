# Mod 更新后游戏内汉化流程（强制执行版）

> **适用范围：** `E:\LocalExile` 下任何 mod 出现上游更新、新版本提示，或用户要求适配更新后的简体中文时，先完整读本文件并按顺序执行；现有 `qol`、`excitingitems`、`expandedcurrencies`、`le-trade-bridge`、`filthy-cheater-mod`、`forbiddencrafting`、`qolhub` 与以后新增的 mod 都适用。  
> **项目规则：** 本文件已由 `E:\LocalExile\AGENTS.md` 的 Universal rules、`C:\Users\18622\.dsh\AGENTS.md` 和 localization-zh 的说明文档引用。mod 更新后的汉化**必须先读本流程**，再读 [[`glossary.md`](glossary.md)](localization-zh/glossary/README.md) 查字典。  
> **不含上游 PR：** 不向上游仓库提交 PR、推送分支或发布 Release；但按 2026-12-22 用户指定的强制七步，最终已审校的汉化/个性化必须提交并 push 到**用户自己的 GitHub 仓库**对应分支（如 `maoniufei/filthy-cheater-mod@feat/maphack-zh-improvements`、`maoniufei/LocalExile-Mods` 的用户分支），并核对远端 HEAD=本地 HEAD。
>
> 本文件是**执行顺序**；[[`localization-reference.md`](localization-reference.md)](mod更新后汉化方法.md) 是详细方法与边界说明（覆盖清单、风险、特殊显示层），[[`localization-reference.md`](localization-reference.md)](localization-zh/docs/mod-localization.md) 是添加新显示层/新适配器的开发说明。三者冲突时，以 `AGENTS.md` 和本流程的现行版本为准。Waypoint 启动器本身（`wp-src`）不走本流程，必须读 `Agents/docs/handbook/workflows/waypoint.md`。

## 强制七步（2026-12-22 用户指定，先做这一节，再按下面正文执行）

每次 mod 更新（含现有和以后新增的全部本地 mod）都必须严格按以下七步顺序完成，不得跳步。详细方法、命令与本地 mod 清单（每个 `E:\LocalExile\Mods\Binaries\<id>` 对应的上游仓库）见 [[`localization-reference.md`](localization-reference.md)](mod更新后汉化方法.md) 顶部《强制前置》与《本地 mod 清单》。

1. **核对本地 mod 清单并定位目标**：数 `E:\LocalExile\Mods\Binaries\` 下的目录数（2026-12-22 为 24 个），逐项核对《本地 mod 清单》的文件夹路径、上游仓库、客户端半边、适配器/用户仓库；缺漏先补全。用清单找到目标 `E:\LocalExile\Mods\Binaries\<id>` 的上游仓库与 `localization-zh` 适配器，再读 `AGENTS.md`、本流程、方法文件、`glossary/README.md`。新增/删除/改名 mod 必须同一次更新清单，保持表内行数=实际目录数。
2. **检查我的 GitHub 仓库是否与本地一致，不一致先上传**：按该 mod 的**用户自己**的 GitHub 仓库/分支（filthy-cheater-mod 为 `maoniufei/filthy-cheater-mod@feat/maphack-zh-improvements`；官方 mod 走 `maoniufei/LocalExile-Mods` 对应用户分支）比较远端与本地已审校的汉化 overlay/个性化补丁/文档。不一致时先把本地已审校状态 commit 并 push 到用户仓库（绝不上游、不建 PR/Release/不推送上游），核对远端 SHA；记录旧 SHA、分支与对账结果。不得用旧的远端覆盖本地更新。
3. **根据上游仓库更新并记录旧版本**：更新前先备份旧 overlay、manifest、译文源、工具、旧 ZIP/旧 `out/packages/<id>`（移到备份位置，不是删除）；只读合并上游（git fast-forward 或固定快照）并审查完整 diff（新增/修改/删除/改名）；列出新增/修改/删除的玩家可见文本。
4. **检查更新内容是否存在未汉化文本并汉化**：逐显示出口人工清单核对（mod.json、设置节点/菜单 label+tooltip、服务端聊天/提示、客户端 UI、新插件/新文件、调试窗口、README），不以 `Scan`/`missingCount: 0` 代替。每个新英文原文先 `python tools\glossary.py lookup`；命中按语境复用；未命中查证审校，新术语用 `glossary.py add` 补录，普通新整句写入权威译文源/受控 overlay；`glossary.py check` 与 `audit` 必须通过。
5. **合并原本地汉化及个性化功能**：旧本地译文逐条迁到新上游结构（不整文件回退旧版）；旧本地个性化功能逐项移植并在新结构上验证（filthy-cheater-mod 0.3.0 需保留 `HideOnNativeUi`/`MapOpacity`、原生界面与大界面避让 `ShouldHideForNativeUi`/`IsLargeNativeUiOverlayOpen`、门/路径提示 `RefreshDoorHints`、自适应刷新与移动节流、异步地形构建、`MapHackPerf` 遥测/控制动作、CJK 内嵌字体与 `DisplayNames` 显示标签等）。上游新版已有等价功能时只保留一处实现并删除本地重复实现，在检查器/报告记录。
6. **验证问题、冲突、功能重复**：`dotnet build` 必须 0 warning/0 error（`TreatWarningsAsErrors`）；更新 manifest 的全部 `upstreamFiles`/`overlayFiles` 哈希；`glossary.py check/audit`、`scripts\zh-mods.ps1 Build -OnlyMod <id>`、`Check -OnlyMod <id>` 全通过；确认内部 ID、设置键、选项值/默认值、协议值、数值未翻译；旧用户设置能用新结构迁移（如 filthy-cheater-mod 的 `ImportOldSettings`/`SettingsContainer.Import` 按属性名映射 0.2.0 `user-settings.json`）；核对新上游功能是否已在本地重复、冲突、行为回归；跑可用的 selfcheck/逻辑/宿主测试，未实机验证须如实写明。不得削弱旧检查项来过门禁。
7. **验证无误后本地部署、上传我的 GitHub 仓库并复核清单**：关闭游戏（确认无 `PathOfExile` 进程）→ `scripts\zh-mods.ps1 Install -OnlyMod <id>`（现有安装器，保留设置/启用状态；不得手改 `Mods\Binaries`/`Client\Mods`）→ 核对安装日志 `Installed <id> v<新版本>`、`0 error(s), 0 warning(s)`、已加载客户端程序集哈希=审核包哈希、已安装文件与审核包逐字节一致。然后把最终 overlay、manifest、检查器、译文源、说明与文档（不含游戏数据/用户数据）commit+push 到**用户仓库**正确分支并核对远端 HEAD=本地 HEAD。最后重新清点 `Mods\Binaries` 的 mod 数量并逐项确认都有本地文件夹路径+上游仓库记录（当前 24/24）。

> 以下各节是七步流程的执行细节与红线；与本节冲突时以本节及 `AGENTS.md` 为准。只提交到用户自己的仓库；除非用户明确要求，不向上游提交 PR/推送/Release。

## 审核意见固化的通用红线（2026-12-22，来自 LocalExile-Mods PR #200 / #203）

> 以下红线同时适用于本地个人汉化包和（用户另行明确要求时的）上游 PR。**本地个人包**可以为了自用把 `language` 默认设为 `zh-CN`、刷新中文 `settings.json` 标签；这些只能留在个人包，**上游 PR 分支一律回到“英文默认、英文元数据”口径**。详细说明与案例见 [[`localization-reference.md`](localization-reference.md)](mod更新后汉化方法.md) 的“零之二”。

1. **英文是默认、必选、可完整使用；中文必须显式 opt-in。** 上游 PR 的 `language` 设置默认值必须是 `en`（`auto` 也须以英文兜底），服务端设置记录的默认值也要同步为 `en`；`en` 必须保持原有英文原文与行为。`mod.json` 的 `name`/`description` 和 `settings.json` 的 `label`/`description`/`options` 一律英文，不得写双语、中文默认或中文字面量（`settings.json` 的选项标签也不能用“English / 中文”）。README 保持英文。
2. **静态 `datpatch` 不得无条件替换成中文。** `datpatch` 的 `BaseItemTypes.Name`、`CurrencyItems.Directions`/`XBoxDirections`/`Description` 等不能随 `language` 切换；上游 PR 必须保持上游英文基线原样。中文物品卡只能放本地个人语言专用包，或另立有运行时语言切换的方案（例如独立客户端资源），不能把“个人默认中文”带入上游 PR。只允许改白名单显示字段；ID、引用、数值、动作、堆叠等保持原样。
3. **生成词库必须能审计。** 对词缀/物品名称等内嵌显示记忆，在生成器或检查器里加入并实际运行质量门禁：① 极性：英文 `reduced`/`less` 不能译成“提高/增加/总增”，`increased`/`more` 不能译成“降低/减少/总降”；还要检查“总增/总降”是否对应 `more`/`less`。② 键必须是实际查找可达的形式：不得残留字面 `+#`、`-#` 或单独数字；数值统一成 `#`，保留正号用 `{0+}`，不能丢掉 `+`。范围词（all/every/Active 等）必须按官方国服表核对，不能自行缩窄英文范围。③ 模板中 `#` 的数量必须等于用到的槽位集合：`{0}`/`{1}`/`{2}` 等不能缺失、越界或写死常量；两种数值的模板不能重复用 `{0}` 而丢掉 `{1}`。④ 做大小写不敏感的重复 key 检查并去重；若查找改成大小写不敏感，要写测试。⑤ 每次归一化/去重后更新固定计数，并用实际 `FcText.Stat(...)`（或对应格式化器）对正数、负数、百分比、双值样本验证输出与回退英文。
4. **静态本地化状态必须线程安全。** 被多个异步服务器处理、聊天、客户端渲染帧同时读写的词表、正则、缓存、`missed` 集合、语言码、字符集、`Log` 委托，必须用锁或 `ConcurrentDictionary`/不可变快照保护；推荐 `Configure` 构造新字典后经 `Volatile.Write` 原子替换，不要边读边 `Clear()` 再 `Add()` 静态字典。卸载/`Dispose()` 必须清掉静态 `Log` 委托及事件订阅，确认没有 “an unloaded mod is still in memory”。
5. **字体和宿主 UI 要有回退。** 中文客户端加载 `hkyt.ttf` 失败、缺失或无效时必须切回英文并记录一次原因，不能用拉丁字体硬画中文；英文模式不加载/不 push 中文字体，卸载时 `DestroyFont`。脱离某个渲染回调的宿主 UI/Toast/原生 `SmallNormalSC` 也必须确保有中文字体可用，否则用英文。不要为了“重置 hover”在每次鼠标离开时销毁重建原生 `.ui` 窗口；重排 `RemoveChild`/`AddChild` 失败要保证 frame 不被孤立。
6. **输入与坐标边界。** 在 `OnMouse*` / click-through 回调里先尊重 `e.Handled`，HUD 自身点击要检查 `WantCaptureMouse` 与游戏面板遮挡；消费点击时 down 和对应 up 都要处理，不能穿透到世界或下层 UI。原生 HUD 的命中测试必须用与控件一致的 HUD 局部坐标（减去 `hud.Rect.X/Y`），`hud.Rect` 原点变化要重排；改 HUD 位置/宽度后 README、`settings.json`、帮助文本和 PR 正文必须同步真实数值（例如左下的 `0.1607 W, 0.8541 H`），不得继续写“Shop 上方”。
7. **不要搭车无关改动。** 一个汉化 PR 只改 `mods/<id>/` 里的汉化相关文件（以及必要的最小接入代码）。无关的 HUD/战斗/功能重写要拆成独立 PR；确需保留时，必须把文档/settings/PR 正文与实际坐标、默认值、行为完全对齐，并修完该功能的审核缺陷。每个改动都要升版本号（补丁版本递增）。
8. **来源、授权与本地路径。** 内嵌国服游戏文本/词条时要写清来源、生成流程、覆盖数量和哈希，并在 `docs/PROVENANCE.md` 或对应文档明确“再分发权限由维护者按仓库政策决定”；不要声称自己有授权。不要在 mod 文档/注释里写 `E:\LocalExile\...` 这类个人机器路径；只写仓库内相对路径或来源仓库 URL。更新说明和 PR 正文必须与当前代码一致（删掉过时的“默认 zh-CN”“static 中文”“已在游戏验证”等未实测表述）。
9. **不改玩家输入与逻辑数据。** 只翻译显示文本：玩家自己输入的 `Item.CustomName` 不得翻译；内部 ID、数值、枚举、选项值、协议字段、正则、过滤键、设置键名、存档数据都不动。日志应与玩家文案分离（保持英文或至少全中/全英一致，不要混排）；中文名拼接按中文标点/语序，不要机械照搬英文空格。
10. **验证与 PR 卫生（仅当用户明确要求提交上游 PR 时）。** 先读目标仓库当前 `AGENTS.md`、PR 模板、review checklist 及其要求的其他权威文档；标题/提交用英文 Conventional Commits（≤120 字符），只改 `mods/<id>/`，不提交 DLL/ZIP/游戏数据；PR 正文填 What changes / Layer / Issue / Checks，给真实 base/head commit、构建结果（server/client 0 warnings 0 errors）、仓库检查与 Gateway/游戏内证据；没有实机验证就写未实测。维持与审核人的逐项回复和 commit 证据；`action_required` 是等待维护者批准，不是 CI 通过；不要自行批准/合并 PR。

> 以上是审核意见的**通用化**；凡本流程后文与之冲突，以本节和 `AGENTS.md` 的现行规则为准。

## 0. 动手前：先读、先定位、先查字典

1. 读 `AGENTS.md` 的 Universal rules、本流程、字典 `README.md`，以及该 mod 在 [[`../README.md`](../README.md)](localization-zh/README.md) 的适配器说明和 `docs/mod-localization.md` 的相关章节。
2. 在 `E:\LocalExile\Mods\localization-zh` 定位该 mod 的适配器：
   - `mods.json`：mod ID、上游仓库、`sourceDirectory`、`buildKind`；
   - `patches/<id>/`：已审校的本地化 overlay、`manifest.json` 哈希门禁（若有）；
   - `translations/<id>-zh.json` 或 `translations/strings.json`/`items.json`/`stats.json` 等权威译文源；
   - `tools/<id>_zh.py`、`tools/check_<id>_zh.py` 或该 mod 对应的专用检查器；
   - `scripts/zh-mods.ps1`：`Scan`、`Build`、`Check`、`Install` 的统一入口。
3. 对本次拟译的名称、术语和整句先运行 `python tools\glossary.py lookup`，同时记录命中的规范译名；未命中的项目留待第 4 步补录。
4. 记录当前状态：已安装的 `Mods\Binaries\<id>\mod.json` 版本、`Client\Mods\<id>\` 是否有客户端半边、`data\mods\<id>\` 中的用户设置。
5. 如果 Waypoint 或游戏内提示 mod 有更新：**不要直接点官方更新**。官方更新会覆盖本地汉化与客户端 half，还原英文或旧版本；必须在本地化工作区完成适配、构建，再按第 8 步用本地化安装器升级。安装时游戏必须已关闭。

## 1. 记录旧版本并保留回退点

在 `localization-zh` 中先做备份；`out/` 只放生成物和报告，不是译文源。

- 记录旧 `patches/<id>/manifest.json` 的 `upstreamVersion` / `upstreamCommit`（快照型 mod）或 git 上游副本的旧 HEAD（git 型 mod），以及已安装版本。
- 备份到 `out/backups/<id>-<旧版本>-pre-<新版本>/`：至少包括 `patches/<id>/`（manifest 与 files）、`translations/<id>-zh.json`（或本次使用的译文源）、`tools/<id>_zh.py`、`tools/check_<id>_zh.py`、该 mod 的 README 说明。
- 旧发布 ZIP（`out/packages/<id>-<旧版本>-zh-CN.zip`）保留作回滚。
- **重要：** 如果 `out/packages/<id>/` 还是旧版本目录，先把它移到 `out/backups/<id>-<旧版本>-package/`，不要直接删除。否则 `Scan`/`Build` 会拿旧包去对新 manifest，因“文件缺失/不一致”提前失败（qolhub 1.4.1 升级时遇到过）。

## 2. 获取上游更新并审查完整差异

上游源码只读，不直接在 `upstream/` 里写中文。按 mod 类型二选一：

### A. git 管理的上游（如 `qol`、`excitingitems`、`expandedcurrencies`、`le-trade-bridge`）

```powershell
Set-Location 'E:\LocalExile\Mods\localization-zh'
$before = git -C 'upstream/<repo>' rev-parse HEAD
scripts\zh-mods.ps1 Update        # 只接受干净、origin 正确且可 fast-forward 的副本
$after  = git -C 'upstream/<repo>' rev-parse HEAD
git -C 'upstream/<repo>' log --oneline "$before..$after"
git -C 'upstream/<repo>' diff --stat "$before" "$after"
git -C 'upstream/<repo>' diff --name-status "$before" "$after"
```

若 `Update` 报本地修改或无法 fast-forward：停下检查，不要硬重置或覆盖别人的修改。

### B. 固定快照 + 哈希门禁的上游（如 `qolhub`、`forbiddencrafting`）

- 从上游仓库/tag 取更新：`git fetch upstream --tags`，确认目标版本；用 `git archive <目标提交> --format=zip --output=<临时zip>` 解到临时目录，校验文件清单，再整体替换 `upstream/<快照目录>/`（不要在旧快照上叠加拷贝）。
- 记录 `upstreamVersion`、`upstreamCommit`（完整 SHA）、`releaseTag`；下载并校验官方 release ZIP 的 SHA-256。把其中官方客户端程序集存到 `reference/<id>-<新版本>/` 并写 `SOURCE.json`（commit、releaseId、assetId、assetSha256、dll sha256）；旧基线目录保留作回退。
- 例：qolhub 走 `upstream/LocalExile-QOL/` + `patches/qolhub/manifest.json` + `reference/qolhub-<版本>/`；官方 1.4.1 客户端程序集 SHA-256 与 1.3.0 相同，所以只新增 `reference/qolhub-1.4.1/`，不删除旧基线。

### 两种方式都必须做的事

- 读更新日志和 `git diff` 的实际内容，不只相信 `--stat`。列出**新增、修改、删除、改名**的文件；新增文件（例如 `Server/QolCampaign.cs`）必须逐个读完。
- 同时检查 `mod.json`（版本、简介、`nativeClient`）、`settings.json`、`defaults.json`、`qol.html`/`.ui`、`README.md`、数据 JSON、所有 `Server/*.cs` 与 `Client/*.cs` 的玩家可见文字。
- 上游改了旧文案：在译文源中按新的英文原文重新审校，不要继续沿用旧英文键对应的旧译文。只改实现、不改可见文字时，也要运行后续门禁和重建，不能跳过。
- 确认本地额外功能/兼容改动（例如 HUD 按钮、藏身处修复）在新上游上仍然保留；解决冲突时以**上游新结构 + 本地中文/本地功能**合并，不能整文件回退到旧版本。

## 3. 列出本次文本增量并分类

先把差距列成清单再动手，不要一开始全量重译：

| 显示出口 | 要看什么 | 是否翻译 |
|---|---|---|
| mod 清单/设置 | `mod.json` name/description；`settings.json` label/description | 本地个人包可译展示字段；**上游 PR 必须保持英文元数据**，只允许新增运行时 `language`（默认 `en`）。ID/type/default/键名不动 |
| 网页/HTML/JS | `qol.html` 等页面正文、提示、`title`、模板字符串、按钮、`aria-label` | 译可见中文；路由、ID、dataset/选项值、占位符不动 |
| 服务端 C# | `Name`/`Description`、`Tell`/`Reply`/`prompt`、命令 usage、设置标签 | 只译玩家可见文本；日志/内部 reason 保持英文，且不要和中文玩家文案混排 |
| 数据文件 | labels/help/说明列、物品名、词缀描述 | 只译展示列，稳定 ID、数值、正则、过滤键不动 |
| 客户端/NativeMods | 客户端 `.cs`、资源、ImGui/LECE 可见字 | 重新编译客户端半边的 DLL；不要只改服务端 |
| 生成数据/内嵌 payload | 物品类型名、基底名、属性描述等 | 保持自包含，核对覆盖率、哈希、极性、可达 key、占位槽位和去重计数（例如 qolhub 为 64 类 / 1,622 基底 / 11,027 描述） |

- 对本次新增或变更的每个英文原文，先 `lookup`，再决定复用、重译或新增。
- 必须保持原样的内容：内部 Id、协议值、选项值、任务标记/flag、正则、过滤器块标记、路径、命令、JSON 键、数字及占位符（`{0}`、`{act}`、`${...}` 等）、HTML 标签/模板表达式。混合字段（如状态由文字承载）先拆状态/显示，不得直接替换。
- 不要只信扫描器的 `missingCount: 0`：扫描器不覆盖所有 `.cs`、模板字面量、数组/元组或新文件。本次新增的文件/函数必须人工过一遍并加到检查器。

## 4. 查字典 → 审校翻译 → 回填

- 命令：`python tools\glossary.py lookup "英文名称或整句"`；中文可反查。退出码 `0` 表示精确命中，`1` 表示未收录。
- 命中规范术语必须按 `category/context/note` 复用；同形异义词不可混用。命中整句翻译记忆时先核对语境、占位符、标签。
- 未命中时先查国服/项目固定资料：`data/client.db`、`reference/crafter.zh-CN.jsonl`、专用词库、`poedb.tw/cn` 等；专名按国服《流放之路》用语审校，不拿机器直译定稿。把依据写进术语条目。
- 新名称/术语/缩写/固定词：用 `python tools\glossary.py add --en ... --zh ... --category ... [--context ...] [--note ...] [--avoid ...] --source ...` 登记到 `glossary/terms.json`，生成物交给工具；普通新整句/模板写进对应权威译文源（如 `translations/<id>-zh.json` 或该 mod 的 overlay/词库），自动进入翻译记忆。
- 例：qolhub 1.4.1 登记了 `QOL Campaign → QOL 剧情`、`QOL Flask → QOL 药剂`、`Dominus → 神主多米纳斯` 等首领名及 `Passive point → 天赋点`、`Labyrinth → 迷宫` 等 15 条；新文案同时写入 `translations/qolhub-zh.json`。
- 收尾必须运行 `python tools\glossary.py check` 和 `python tools\glossary.py audit`；审计发现旧译不一致就修译文，不能删条目“变绿”。

## 5. 更新该 mod 的本地化适配器（overlay / manifest / check）

按第 2 步确定的新版本修改本地化层，不改上游源码：

- `patches/<id>/files/`：把本次审校后的完整本地化文件放入（服务端 C# 的 `Name`/说明/聊天/错误提示、`qol.html`、`README.md`、`mod.json`、`settings.json` 等）。新文件要新增进该目录（例如 `QolCampaign.cs`）。若使用客户端源 overlay，同样放 `Client/...` 下并在 manifest 记录。
- `patches/<id>/manifest.json`：更新 `upstreamVersion`、`upstreamCommit`、`releaseTag`、`releaseAssetSha256`；重新计算并写回全部 `upstreamFiles`（包含新增文件）、`overlayFiles`、`clientSourceOverlayFiles` 的 SHA-256；更新 `clientAssembly.officialSha256`/`sha256`/`source`。生成的 payload 文件（如 `QolHubZhData.cs`）列入 `generatedFiles`，由构建器生成，不作为手改 overlay。
- `tools/<id>_zh.py`（或对应构建器）：更新 `REFERENCE` 的新版本目录、`PACKAGE_FROM_UPSTREAM` 的新文件映射、生成 payload 的逻辑；保持从隔离目录构建，输出新版本 ZIP 到 `out/packages/<id>-<新版本>-zh-CN.zip`，并更新 `out/package-index.json`。
- `tools/check_<id>_zh.py`（或对应检查器）：为新文案加 `required` 中文标记、`banned` 英文残留标记；为新文件/新函数补 `must_keep` 内部 ID 标记；把新文件加入“包必须包含”“包内文件与审核 overlay 逐字节一致”“运行时不得引用外部词库路径”等清单。不要削弱旧检查项来让结果变绿。
- 生成/内嵌词库的检查器要增加审核红线第 3 条的数据门禁：**极性、不可达 key（字面 `+#`/`-#`/孤立数字）、`#` 与槽位数量一致、缺失/越界槽位、大小写不敏感重复 key、归一化后的计数**。不是只看行数或哈希：还要通过真实格式化函数（如 `FcText.Stat`/对应渲染器）对正数、负数、百分比、双值样本断言中英回退与输出；去掉的重复 key 不可让查表失效（改为 `OrdinalIgnoreCase` 时要有测试）。固定计数写进检查器与报告，修改词库后同步更新，不能拿“旧计数 12,936/旧哈希”当通过条件。
- [`../README.md`](../README.md)、[`localization-reference.md`](localization-reference.md) 等相关说明：同步版本号、上游 commit、文件数量、overlay 数量、新的 ZIP 名称与模块说明。
- 如果是首次接入的新 mod，按 `docs/mod-localization.md` 在 `mods.json` 登记并建立独立 overlay/manifest/检查器；同样必须遵守本流程和字典规则。

## 6. 清旧包并运行本地化门禁

1. 确认 `out/packages/<id>/` 旧目录已移到第 1 步的备份位置。
2. 在 `E:\LocalExile\Mods\localization-zh` 执行（Windows PowerShell 没有 `pwsh` 时可用 `powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\scripts\zh-mods.ps1 ...`）：

```powershell
python tools\glossary.py check
python tools\glossary.py audit
scripts\zh-mods.ps1 Build -OnlyMod <id>
scripts\zh-mods.ps1 Check -OnlyMod <id>
```

- 预期：`out/reports/<id>/localization-check.json`（或该 mod 对应报告）中 `"ok": true`、`"errors": []`；新版本 ZIP 与 `out/package-index.json` 更新；`Check` 的 `NativeMods Install Audit` 显示新版本、`0 error(s), 0 warning(s)`。
- `Build`/`Check` 内部会先跑 glossary check/audit 与公共扫描；不要绕过。失败时先修根因：常见为旧 `out/packages/<id>` 未移走、manifest 哈希没重算、check 的 required/banned/must_keep 没同步新增文案、翻译记忆缺新英文键。
- `Scan` 只证明已纳管范围；必须依赖第 3 步的人工出口清单覆盖新文件。`Build` 不能替代安装，安装不能替代复验。

## 7. 安装前核对（编译与客户端半边）

- 服务端散装脚本：用 LocalExile 自带 `ModScripts.Compile`（Roslyn）或该 mod 适配器的编译检查确认零错误。qolhub 1.4.1 的本地化包为 8 个文件、`COMPILE OK`；合并后的英文 `main` 也应为 `COMPILE OK`。
- 客户端源码/项目：用 LocalExile `Client SDK` 编译，确认 0 warnings / 0 errors；记录产出的 `*.Client.dll` SHA-256，并确保 manifest 的 `clientAssembly.sha256` 就是该哈希。
- `qol.html` 等页面脚本用 Node 解析。可用：

```powershell
node -e "const fs=require('fs');const s=fs.readFileSync('patches/qolhub/files/qol.html','utf8');const m=s.match(/<script>([\s\S]*)<\/script>/);new Function(m[1]);console.log('ok')"
```

- 解码内嵌 payload 检查覆盖数量与关键词，核对未变数据哈希；确认运行时没有读取 `localization-zh`、`reference/`、用户目录或网络的路径字符串。
- 对照审核红线第 1、2 条检查“英文默认”：`settings.json` 与设置记录/代码里的 `language` 默认值都为 `en`；`mod.json`/`settings.json` 无中文字面量；静态 `datpatch` 相对上游基线无差异（本地中文 datpatch 只属个人包）。上游 PR 分支中 README、settings、帮助文本、坐标/默认值与实际代码一致；无 `E:\LocalExile\...` 这类本地路径。
- 检查线程安全与卸载：被并发读写的静态翻译状态有锁或不可变快照（`Volatile`/`ConcurrentDictionary`），`Configure` 不 `Clear()` 共享字典；`Dispose`/`Unload` 清掉静态 `Log` 委托、事件与字体；中文资源缺失/无效时回退英文。若改过 HUD/输入，还必须按审核红线第 6 条核对 `e.Handled`、`WantCaptureMouse`、面板遮挡、HUD 局部坐标与文档一致。
- `mod.json` 的 `nativeClient.assembly` 声明了客户端程序集时：确认构建包根目录含该 DLL/资源，`Client/Mods/<id>/` 有对应文件；纯服务端 mod 记录 N/A。一键安装包要保留 `Mods/Binaries/<id>/...` 与 `Client/Mods/<id>/...` 或写清复制步骤。
- 差异与包内容逐项核对：manifest 的 `upstreamFiles` 与上游快照逐字节一致；`overlayFiles`/`clientSourceOverlayFiles` 与 `patches/<id>/files` 一致；构建包所有文件与审核 overlay 一致（`settings.json` 用户值除外）。保留旧 ZIP 与旧包目录用于回滚。

## 8. 安装到本机（必须走现有安装器）

1. 关闭游戏客户端（不能有 `PathOfExile` 进程；Waypoint 可保持运行，但不要同时操作其他 checkout）。
2. 执行：

```powershell
scripts\zh-mods.ps1 Install -OnlyMod <id>
```

3. 安装器经 Waypoint 适配器备份并替换 `Mods/Binaries/<id>` 与 `Client/Mods/<id>`；**不要手动覆盖**这两个目录或已安装 DLL。安装器会保留设置、启用状态和存档备份，并在 `.replaced` 留旧文件。
4. 查看日志，确认出现：`Outcome: UPGRADED (from v<旧版本>)`、`Validation: 0 error(s), 0 warning(s)`、`Verified loaded client assembly for <id>: ... sha256=<审核包哈希>`、`Verified installed server files ... match the reviewed package`、`Installed <id> v<新版本>`、`User settings ... preserved`。
5. 安装日志建议保存到 `out/logs/<id>-<新版本>-install.log`（以及 build/check 日志）。

## 9. 安装后复验与收尾

- 读 `Mods\Binaries\<id>\mod.json`：版本必须等于上游新版本；在已安装的 `qol.html`/C#/设置/README 中间接验证新中文存在（例如 grep 新功能名、新选项、新聊天模板），不是只检查 `out`。
- 对比 `out/packages/<id>/` 与 `Mods\Binaries\<id>` 的所有非用户文件（排除 `settings.json`、`settings.defaults.json`、`.waypoint-origin` 以及运行时缓存）字节一致；对比 `Client\Mods\<id>\<assembly>` 与包内以及 manifest 三个 SHA-256 一致。若不一致，停止并回到第 6 步，不得宣称完成。
- 确认 `data\mods\<id>\` 中旧用户设置文件（如 `autoflask.json`、`options.json`）还在；新设置文件缺失是正常的首次创建行为。
- 汇总时明确写：旧→新版本、上游提交、新增/修改的可见文案、自包含数据覆盖（含极性/槽位/去重计数）、构建/检查/安装日志结果、是否实际进游戏游玩。**没有进游戏实机测试就如实说“尚未实机游玩”，不要写成已通过游戏内验证。**
- 如果用户另行要求提交/更新上游 PR：按红线第 10 条回复每条审核意见（引用新 commit 与真实验证），并刷新 PR 正文与标题到当前版本；确认分支已推送、head SHA 是新的；仓库 CI 若为 `action_required` 要如实说等待维护者批准，不是通过。
- 回滚点：`out/backups/<id>-<旧版本>-pre-<新版本>/`、`out/packages/<旧版本>...zip`、Waypoint `.replaced` 备份和 `data/mods/<id>` 设置。保留这些，不要清理掉。
- 本流程到此结束：**不创建上游 PR、不向上游仓库推送、不发布 Release。** 但最终状态必须按「强制七步」提交并 push 到**用户自己的 GitHub 仓库**对应分支，并核对远端 HEAD=本地 HEAD；除非用户明确另行要求，不要发版。

## 10. 快速命令卡（qolhub 1.4.1 示例）

```powershell
Set-Location 'E:\LocalExile\Mods\localization-zh'
python tools\glossary.py lookup "QOL Campaign"
python tools\glossary.py add --en "QOL Campaign" --zh "QOL 剧情" --category "模组与功能名称" --note "..." --source "translations/qolhub-zh.json"
python tools\glossary.py check
python tools\glossary.py audit
scripts\zh-mods.ps1 Build   -OnlyMod qolhub
scripts\zh-mods.ps1 Check   -OnlyMod qolhub
scripts\zh-mods.ps1 Install -OnlyMod qolhub
# 然后核对日志、已安装 mod.json、Mods/Binaries/qolhub 与 Client/Mods/qolhub 哈希
```

本次 qolhub 的产物约定示例：`patches/qolhub/manifest.json`（17 个上游文件、11 个发布 overlay、1 个客户端源码 overlay）、`translations/qolhub-zh.json`（+38 条新文案/名称）、`out/reports/qolhub/localization-check.json`（`ok: true`）、`out/packages/qolhub-1.4.1-zh-CN.zip`、`Client/Mods/qolhub/qolhub.Client.dll`（SHA-256 `4ca5200a0b7f899286a9ecfd7a14cdfaba19227d5d59a5ebb1991302f4781720`）。

---

**长期有效：** 每次 mod 更新后的汉化都先读本文件并按顺序执行；新增 mod、新显示层、新构建/检查工具也要让本流程和 `AGENTS.md` 的强制引用继续生效，不能只在某次任务临时执行。
