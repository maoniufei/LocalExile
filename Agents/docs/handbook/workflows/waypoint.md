# Waypoint 启动器汉化流程（wp-src）

> 适用范围：`E:\LocalExile\wp-src` 中 Waypoint 启动器的界面文案、mod 展示名称／描述／设置文案，以及最终发布的 `Waypoint.exe`。
> **每次要汉化、补译或重建 Waypoint 前，先读完本文件，再按第 3 节顺序直接执行。** 不要临场改用旧流程或跳过检查。
> 硬性前置规则（所有汉化通用）：先读 `E:\LocalExile\Agents\docs\handbook\workflows\glossary.md`，用 `glossary.py lookup` 查词；命中就复用，未命中才翻译；新名称／术语译后必须用 `glossary.py add` 回填，并跑 `check`、`audit`。

最近一次完整验证：2026-12-25（合并上游 v0.27.1）。三语 resx 各 6001 条、本地 batch 1413 条；`dotnet test` 890 通过／2 跳过，`Launcher.Checks` 331 项通过。本机之后安装或更新 mod 或模块后，先重新执行第 3.1 步的 `scan`／`audit`，不要沿用旧的 `待译清单.json`。

---

## 1. 一句话流程

```
读本文件 + glossary/README.md
  → python zh_tool.py scan（刷新 待译清单.json）
  → glossary.py lookup → 翻译 → 写入 batch_extra.json（新术语 glossary.py add）
  → python zh_tool.py build --out-only（Waypoint 运行中）或 build（未运行）
  → python zh_tool.py audit + missing-translations.py + glossary check/audit + dotnet 测试
  → 关闭 Waypoint 后安装 out/Waypoint.exe，核对 SHA-256，重启验证
  → 再跑一次 scan（待译 0、待译清单为 []）收尾
```

---

## 2. 文件地图（先认清再动手）

| 路径（均在 `E:\LocalExile\wp-src` 下） | 角色 | 怎么维护 |
|---|---|---|
| `zh_tool.py` | 扫描、注入、校验、构建、安装的唯一工具：`scan` / `audit` / `build` / `build --out-only` | 保持 build 不再 `git checkout`／`git pull`；改工具后先 `python -X utf8 -m py_compile zh_tool.py` 并跑 `audit` |
| `一键重建中文.bat` | 只是菜单入口：`1`=scan，`2`=`zh_tool.py build`，`3`=help | 逻辑都在 `zh_tool.py`，不要只改 bat |
| `待译清单.json` | `scan` 生成：纯英文、尚未在 zh-CN resx／batch 中的 mod 与模块展示文本 | 由 `scan` 刷新；完成时应为 `[]`；不要手改 |
| `batch.json` | 早期 681 条译文（`{"ru": …, "zh-CN": …}`） | 一般不改；`batch_extra.json` 的同名 key 会覆盖它 |
| `batch_extra.json` | **新译文唯一手改入口**；当前 1379 条，格式 `English: {"ru": …, "zh-CN": …}` | 追加新译文；保留原有条目与顺序，UTF-8、`indent=1` |
| `batch_letrade.json` | 早期 zh-only 的 LE.trade 批次，79 条独有译文已于 2026-12-20 并入 `batch_extra.json` | 仅作历史存档，build 不读取；不要往这里加新译文 |
| `_merged_batch.json` | `build` 生成的合并输入（batch.json + batch_extra.json） | 不手改 |
| `src/Launcher.Core/Resources/Strings.resx` | 英文源；key = `Text_` + SHA-256(英文源, LF) 前 12 位 | 由 `tools/add-translations.py` 生成／注入，不手改 |
| `Strings.ru.resx`、`Strings.zh-CN.resx` | 俄文、简体中文目录；必须与英文目录**键集合完全相同** | 同上；译文必须能由「git HEAD 上游 resx + 本地 batch」逐条复现 |
| `src/Waypoint/Resources/crafter.zh-CN.jsonl` | 物品制作器的中文词库，作为内嵌资源 `Localization/crafter.zh-CN.jsonl` 编进 exe | 本地 338 行；改它要另做专项检查，不属于 `待译清单` 流程 |
| `src/Waypoint/MainWindow.xaml`、`MainWindow.xaml.cs` | 已改为用 `L.Text`／`{l:Loc}` 的「汉化版」徽标与标题，中文界面才显示 | 是本地改动，**不得 checkout／还原** |
| `tests/Launcher.Checks/LocalizationChecks.cs` | 本地化检查；已放宽“源无占位符而译文有占位符”的误报，但仍禁止源有而译文缺失／错位 | 不要为图省事删检查 |
| `E:\LocalExile\自行备份` | 每次 build 自动备份 `Strings*.resx.prebuild-<时间戳>`，安装前备份 `Waypoint-<时间戳>-before*.exe` | 保留，不要用备份覆盖当前译文 |
| `E:\LocalExile\Mods\localization-zh\glossary\`、`tools\glossary.py` | 规范术语与翻译记忆 | 先 lookup，后 add；改后跑 check、audit |
| `E:\LocalExile\Mods\localization-zh\translations\strings.json` 等 | 已审校的 mod 译文源，可在 lookup 未命中但确有已审校整句时引用作依据 | 不直接替代 wp-src 的本地提交；引用后仍要写入 `batch_extra.json` |

旧文档 `docs/superpowers/specs/2026-12-18-waypoint-zh-rebuild-design.md` 是历史规格：其中描述的旧 build（会 `git checkout`＋`git pull`、重打硬编码徽标、不读 batch_letrade）已经废弃，以本文件和当前 `zh_tool.py` 为准。

---

## 3. 标准作业（按顺序直接执行）

### 3.1 预检与扫描

```powershell
cd E:\LocalExile\wp-src
git status --short                         # 只观察，不要 checkout/reset/stash/pull
Get-Process Waypoint -ErrorAction SilentlyContinue   # 是否在运行
python -X utf8 zh_tool.py scan
python -X utf8 zh_tool.py audit
```

- `scan` 读取 `E:\LocalExile\Mods\Binaries\*\mod.json` 的 `name`／`description` 和 `settings.json` 的 `label`／`description`／`unit`／选项显示文本（递归 `group.settings`／`list.item`／`map.value`）。选项显示文本必须与 `ModSettingsForm.Parse` 一致：`options` 里的纯字符串项本身就是显示文本；带 `value` 的对象有 `label` 用 `label`，没有 `label` 用字符串 `value`。界面在 `SettingsEditor.cs` 用 `L.Text(option.Label)` 查表，内部 `value` 不变；只收集 `options[].label` 会漏掉 `["Easy", "Hard", ...]` 这类选项，导致资源已无待译但下拉框仍显示英文。同时递归读取 `E:\LocalExile\Modules\**\module.json`（跳过 `bin`／`obj`／`.git`／`Source`／`Binaries`，规则与 Waypoint 的 `GameSystems.Manifests` 一致）。模块名按 `GameSystem.TitleSource` 取显式 `name` 或由模块 ID 推导（`Game` 固定为 `Core game rules`），缺省描述采用 `GameSystems.cs` 的 `ShippedDescriptions`，模块自己的 `settings.json` 沿用同样的设置字段规则。全部去重后写到 `待译清单.json`。
- `scan` 还会读取 Waypoint 本机 `mod-cache/community-catalogue.json`（`mods` 与 `leceV1` 两份列表）及 `mod-cache/repo-*.json` 中各仓库清单的 `name`／`description`：浏览页列表用 `L.Text(Listing.Name/Description)` 查表，而已安装 mod 的 `mod.json` 可能已被本地化包写成中文，只看 `Mods/Binaries` 会漏掉上游清单里的英文简介（例如 QOL Mods 1.5.0 的新简介、filthy-cheater-mod 的上游简介）。不存在的缓存会跳过；打开过浏览页或刷新后重跑 `scan` 即可补查。
- 判定待译：`key_of(文本)` 不在 `Strings.zh-CN.resx`、文本不含汉字、且不在 `batch.json`／`batch_extra.json` 中。
- `scan` 输出 “待译(纯英文): N”。把 `待译清单.json` 的每一项都译完；完成状态是 `待译 0` 且文件内容为 `[]`。
- `audit` 是只读的本地自包含检查：三语 resx 键一致且无空值、资源逐条等于 `git HEAD` 上游 + 本地 batch、resx 无外部引用属性、所有 mod 与 Modules 模块的纯英文展示文本都在本地 zh-CN 资源里。若它报缺译，回到下面的步骤补译；不要改坏检查来变绿。
- 注意：**已安装 mod 的显示字段如果本身已是中文／双语（Mods/Binaries 里已是中文），`scan` 会跳过它们**，只靠 `scan` 可能看不出英文上游源还缺本地 resx 键。每次更新过 mod 后做 3.6 的补查。

### 3.2 先查字典

```powershell
cd E:\LocalExile\Mods\localization-zh
python -X utf8 tools\glossary.py lookup "待查英文名称或整句"
python -X utf8 tools\glossary.py lookup 中文名          # 可反查
```

- 退出码 `0` = 精确命中：按条目的 `category`／`context`／`note` 复用，不能混用不同语境，也不要自造同义词。
- `已审译文精确命中` 是翻译记忆：复用前核对语境、占位符、换行、标签、命令与内部值。
- 退出码 `1` = 未命中（可能带“可复用的相关术语”）。此时先查项目已固定资料（`Mods\localization-zh\data\client.db`、`reference\crafter.zh-CN.jsonl`、专用词库等），再按国服《流放之路》用语和项目语气审校翻译；不得用未审校的机翻给专名定稿。
- 项目语气参考已有 `Strings.zh-CN.resx`：中文与拉丁字母／数字／占位符之间用半角空格，中文句内用全角标点；`Ctrl + 左键点击`、`已鉴定`、`药剂`、`物品过滤器` 等沿用已有译法。

### 3.3 写入译文与新术语

把译文追加到 `batch_extra.json`（形状示例）：

```json
"Change it only if another program already uses this port.": {
 "ru": "Change it only if another program already uses this port.",
 "zh-CN": "仅当此端口已被另一个程序占用时才需修改。"
}
```

- 新条目的 `ru`：没有已审校俄文时，填**英文原文**作为安全回退（不要伪造俄文、不要用机器翻译）。如果该 key 在上游 resx 已有俄文，保留上游俄文，不能用英文覆盖它。
- 不改已有 `ru` 行；只新增／修正本次的 `zh-CN` 等值。`batch_extra.json` 覆盖同名 `batch.json`。
- 保持英文原文为 key（含换行、反斜杠路径、`\n` 等）；不得翻译命令关键字（如 `/qolmod`）、路径、ID、变量、代码标识符。
- 写入建议用 Python 读 `json` 后 `json.dumps(..., ensure_ascii=False, indent=1)`，避免手写 JSON 语法错误／BOM／编码问题。

**新专名、名称、缩写、固定术语**在同一变更中用 `glossary.py add` 回填（普通整句不用）：

```powershell
cd E:\LocalExile\Mods\localization-zh
python -X utf8 tools\glossary.py add --en "QOL Mods" --zh "QOL 模组" --category "模组与功能名称" `
  --note "qolhub 模组的显示名，与 qol 生活质量模组不是同一个模组；QOL 保留大写拉丁字母。" `
  --source "E:/LocalExile/wp-src/batch_extra.json（Waypoint 界面显示译文）"
python -X utf8 tools\glossary.py check
python -X utf8 tools\glossary.py audit
```

- 同一英文在不同界面的确有不同规范译名时才加 `--context`，每条须写清适用范围。
- 不要把未审校草稿塞进字典；不要删术语或放宽检查来让 audit 变绿。
- `glossary.py add` 会同步写 `terms.json` 并生成 `glossary.md`／`glossary.csv`。

### 3.4 注入、校验、构建、安装

- **Waypoint 未运行**（`Get-Process Waypoint` 为空）：直接

  ```powershell
  cd E:\LocalExile\wp-src
  python -X utf8 zh_tool.py build
  ```

  它依次：备份三份 resx（以及待替换时的 exe）到 `自行备份` → 合并 `batch.json`＋`batch_extra.json` 写 `_merged_batch.json` → `python tools/add-translations.py _merged_batch.json` 注入三语 resx → 确认纯英文 mod 展示文本全都有 zh-CN 资源（否则中止并把缺项写回 `待译清单.json`）→ `python tools/missing-translations.py` → 取 `git describe --tags --abbrev=0`（失败用 `0.26.0`）→ `dotnet publish src/Waypoint -c Release -o out -p:Version=<ver>` → 把 `out\Waypoint.exe` 复制到 `E:\LocalExile\Waypoint.exe`。
- **Waypoint 正在运行**：`build` 会按 bat 的检查拒绝覆盖。先 `python -X utf8 zh_tool.py build --out-only` 只生成 `out\Waypoint.exe`（不会替换安装的 exe）；随后征得用户同意后**正常关闭** Waypoint（`CloseMainWindow()` 或用户自己关闭；不要无脑强杀，关闭会触发其 `StopServicesOnExit` 等设置），确认进程已退出，再：

  ```powershell
  Copy-Item E:\LocalExile\wp-src\out\Waypoint.exe E:\LocalExile\Waypoint.exe -Force
  (Get-FileHash E:\LocalExile\wp-src\out\Waypoint.exe -Algorithm SHA256).Hash
  (Get-FileHash E:\LocalExile\Waypoint.exe -Algorithm SHA256).Hash    # 两者必须一致
  ```

  然后可以重新启动 `E:\LocalExile\Waypoint.exe` 做冒烟验证：窗口能正常响应，标题应为 `Waypoint 0.26.0 · 汉化版`（版本号随 tag）。
- 不要用旧版 build 的 `git checkout`／`git pull`：那会冲掉本地 `MainWindow.xaml(.cs)` 的本地化徽标代码，并丢失只存在于本地 batch 的译文（2026-12-20 已修复：build 直接用当前工作区，不更新源码）。
- 构建产物是单文件 exe，`zh-CN`／`ru` 卫星资源内嵌在 exe 里；可做字节冒烟：`python -X utf8 -c "b=open(r'out\Waypoint.exe','rb').read(); print('你的中文'.encode() in b)"`。

### 3.5 收尾检查（全部通过才算完成）

```powershell
cd E:\LocalExile\wp-src
python -X utf8 zh_tool.py scan          # 待译(纯英文): 0；待译清单.json == []
python -X utf8 zh_tool.py audit         # exit 0
python -X utf8 tools\missing-translations.py   # exit 0（也可用 python -X utf8）

cd E:\LocalExile\Mods\localization-zh
python -X utf8 tools\glossary.py check  # exit 0
python -X utf8 tools\glossary.py audit  # exit 0

cd E:\LocalExile\wp-src
$env:DOTNET_CLI_UI_LANGUAGE='en'        # 必须：见下方说明
dotnet build Waypoint.slnx -c Release --no-restore      # 0 warning / 0 error
dotnet test Waypoint.slnx -c Release --no-build         # 0 failed；2026-12-20 为 859 通过、2 跳过
dotnet run --project tests/Launcher.Checks -c Release --no-build   # 2026-12-20 为 328 checks passed
```

- **`DOTNET_CLI_UI_LANGUAGE=en` 很重要**：中文系统上 `dotnet` 会把 `#error` 输出成 `#错误`，`MapViewerHelperTests` 断言 `MAP_VIEWER_FIXTURE_BUILD_FAILURE` 时会误报失败。设置英文 SDK 输出后即通过。
- 若 `dotnet build` 报 `System.CodeDom.dll` 找不到（NuGet 缓存缺包，与文案无关）：先 `dotnet restore tests/Waypoint.Tests/Waypoint.Tests.csproj`，再重跑 build／test。
- 检查通过后把结果（通过数、exe SHA-256、备份位置）写进最终回复。不要把“测试通过”说成绝对数字不变的约定——上面是 2026-12-20 快照，以当次真实输出为准。

### 3.6 mod 更新后的额外本地化补查（重要）

`scan` 收集当前 `Mods\Binaries` 与 `Modules` 里的展示字段，而且跳过已经含中文的字段。安装／更新带中文元数据的本地化 mod 后，要额外确认其**英文上游源**在本地 `Strings.zh-CN.resx` 也有译文：

- 对照 `E:\LocalExile\Mods\localization-zh\upstream\EXile-Mods-Repository\mods\<id>\{mod.json,settings.json}`（以及 `upstream\LE-Trade\...` 等上游副本）里的英文 `name`／`description`／`label`／`unit`／选项 `label`，算 `key_of(英文)` 是否在 `Strings.zh-CN.resx`。
- 缺的优先从 `E:\LocalExile\Mods\localization-zh\translations\strings.json` 已审校译文复用，按第 3.2–3.3 步写入 `batch_extra.json` 后重新 build。2026-12-20 就以此补上了 expandedcurrencies 漏掉的 4 条（如 `Toggle Expanded Currencies panel` → `开关扩展通货面板`）。
- `Mods\Binaries` 里已经是中文／双语的值是已安装 mod 自身的元数据（或本地化包写入），不要改 `Mods\Binaries` 本体；Waypoint 的展示翻译必须落在 wp-src 自己的 resx／batch 中。不要在本流程外新增对 `localization-zh`、`reference/` 或工作区外临时文件的运行时引用。

---

## 4. 常见问题／红线

1. **绝对不要**在 wp-src 工作区执行 `git checkout -- <文件>`、`git reset --hard`、`git clean`、`git stash`、无保护的 `git pull`。当前有未提交的汉化改动：三份 resx、`MainWindow.xaml`、`MainWindow.xaml.cs`、`tests/Launcher.Checks/LocalizationChecks.cs`，以及 `zh_tool.py`、batch 文件、`待译清单.json` 等未跟踪文件。需要更新上游源码时另做备份与合并，更新后重跑整个流程。
2. **resx 不手改**。译文先写 `batch_extra.json`，`zh_tool.py build` 注入。只改 resx 不改 batch 的译文会被 `zh_tool.py audit` 判为“资源不等于 HEAD 上游 + 本地 batch”。
3. **不要改 `Mods\Binaries` 或已安装的本地化包**来冒充 Waypoint 译文；`scan` 只是读它们。玩家实际看到的文字必须由 wp-src 自己的 resx／内嵌资源提供，不能引用 `localization-zh`、`reference` 等外部文本。
4. **不要漏回填术语**。新增名称／专名／固定术语必须 `glossary.py add`；只改整句不需要。收尾一定跑 `check`／`audit`。
5. **占位符／格式**：保留 `{0}`、`{1:N0}`、`\n`、反斜杠路径（如 `Documents\My Games\Path of Exile`）、命令（`/qolmod`）和路径字面量。`missing-translations.py` 与 `LocalizationChecks` 都会检查目录键和占位符。
6. **俄文**：只给新源补英文回退，不伪造、不覆盖已审校俄文；2026-12-20 修复过 3 条被英文回退覆盖的俄文。
7. **备份位置**：`E:\LocalExile\自行备份`。`build` 每次生成新的时间戳文件；安装前手动复制 exe 时也要先备份旧 `E:\LocalExile\Waypoint.exe`。
8. **默认值／内部值不译**：协议值、持久化 key、设置值、mod ID、路径、命令、代码标识符保持原样；只翻译玩家可见的展示文本。
9. **只做本次需要的范围**：不要顺手重翻全部旧译文；除非 audit 指出不一致，按规范修正引用的旧译。

---
