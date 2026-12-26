# Mod 汉化方法：工具边界与扩展设计



> 执行步骤和门禁只以同目录 [`mod-localization.md`](mod-localization.md) 为准。本档仅保留旧《Mod 更新后的汉化方法》中的工具能力、适用边界、长期维护思路、接入新 mod 的方法和 excitingitems 注意点；重复的强制规则、逐步流程、检查表与过期 mod 清单不再复制。历史数量为当次分析快照，不是当前统计。



## 二、当前已有工具能做什么

工作目录：

```powershell
Set-Location 'E:\LocalExile\Mods\localization-zh'
```

已有入口是 `scripts\zh-mods.ps1`：

| 命令 | 作用 | 注意 |
|---|---|---|
| `scripts\zh-mods.ps1 Update` | 检查 `upstream/` 副本的 origin、工作区干净和可 fast-forward，然后更新已登记仓库 | 只更新上游副本，不直接安装；同一仓库里的 `qol` 与 `excitingitems` 会一起更新 |
| `scripts\zh-mods.ps1 Scan` | 扫描当前已覆盖的文案类别，报告新增、缺失或占位符问题；同时检查市集筛选翻译 | 扫描范围有限，见第三节 |
| `scripts\zh-mods.ps1 Build` | 重新复制到 `out/localized-workspace`，在隔离副本应用本地化并编译，输出包和 ZIP，调用 Waypoint 校验 | 不要编辑 `out/localized-workspace` 当作译文源，它下次构建会被覆盖 |
| `scripts\zh-mods.ps1 Check` | 重新扫描并审核现有输出包 | 用于构建后的复核 |
| `scripts\zh-mods.ps1 Install` | 先检查，再经现有 Waypoint 适配器安装 | 会替换已安装 mod；安装前关闭游戏，保留设置、启用状态和存档备份 |

只处理某一个 mod 时加 `-OnlyMod`，例如 `scripts\zh-mods.ps1 Build -OnlyMod excitingitems`；`Check`、`Install` 同样支持。这样不会因其他 mod 的扫描/构建问题阻塞目标 mod，也不会重装无关组件。

相关文件：

- `mods.json`：mod ID、上游仓库与源码目录的登记表。
- `translations/strings.json`：设置、聊天、界面、清单及部分数据展示字段的译文。
- `translations/items.json`：物品名称、说明等词条。
- `translations/stats.json`：属性/词缀描述模板。
- `tools/catalog.py`：当前扫描、词库加载和替换规则的实现。
- `tools/build_packages.py`：复制隔离工作区、应用本地化、构建和打包。
- `patches/excitingitems/`、`tools/exciting_zh.py`、`tools/check_exciting_zh.py`：已实施的惊喜装备受控源码/数据 overlay、静态约束检查和报告。
- `out/translation-audit.json`、`out/source-inventory.json`：扫描范围和结果，只代表被扫描到的类别。

## 三、当前流程必须知道的边界

当前扫描器会检查 `mod.json`/`settings.json` 的展示字段、少量数据文件、`.ui` 文本、部分 C# `Tell`/`Reply` 和 `ui.*` 调用、datpatch 的部分字段以及 `excitingitems` 的 `stat_descriptions_append.txt`。它不会自动发现所有玩家可见文本。

实际已发现会漏掉的情况：

- `Item.Note`、`GiveItem(..., 自定义名称)`、`SpawnMonster(name: ...)` 中生成的文本。
- 先存入常量、数组或对象，再传给其他显示接口的文本，例如扩展通货仓库的元组、命令 usage。
- `twistedmods.json`、`uniquetwists.json`、`altquality.json`、`data/lece-server-overlays.json` 等未被登记的数据文件。
- 聊天模板中作为插值变量出现的英文物品名、首领名、结果摘要。
- 与逻辑共用的 `Note`、marker 名、正则标记；这类不能直接批量替换。
- 图片中已经烘焙的英文、音频及网页端/客户端各自独立的词库。

因此，更新后把 `Scan` 通过当成全部完成是危险的。下面的目标是逐步把“覆盖清单和显示出口”补起来，最终让新版正文能否发布由清单和检查决定，而不是靠人工记得哪里曾出现过英文。

## 五、怎样让以后更新真正做到“省事”

只在更新当天人工搜索英文，仍然会漏。建议给现有工具补五个能力：

### 1. 更新前后快照与变化报告

让一个命令在 `Update` 前后记录上游提交，自动输出 `out/reports/<mod>/update-<from>-<to>.json`：

- 哪些文件新增/修改/删除；
- 哪些译文 `source` 未变、已变、消失或新增；
- 哪些原文发生变化需要人工复核；
- 哪些新文件不在覆盖清单中，需要先补充扫描/分类。

这一层只读上游和词库，不打包、不安装，便于先审阅。

### 2. 覆盖清单（surface manifest）

为每个 mod 维护一份机器可读清单，列出所有玩家可见出口，而不只是一个英文词典。每条至少包含：

- 区域/模块名和显示出口（例如“服务端聊天”“物品 Note”“Expanded Currencies 元数据”）；
- 上游文件及定位方式（JSON Pointer、稳定 ID、函数/调用名）；
- 提取器和写入方式（只读展示资源、datpatch、受控源码补丁）；
- 风险分类：`display`、`internal`、`mixed`；
- 译文所属词库；
- 必须保留的占位符/内部字段；
- 对应验证用例。

构建时要求：**每个有玩家文本的出口在清单中登记；每个新增或变化的受管文本有 `approved` 译文；清单之外出现的新文件/新调用时给出警告或阻止发布。** 这比每次 grep 所有英文可靠得多。

### 3. 稳定键与翻译记忆

- 数据项优先用原数据的稳定 ID/复合键；没有 ID 的表格条目由适配器产生稳定语义键。
- 源码文案改为具名消息 ID 查表，不把长英文句子散落在代码里。
- 保存历史原文与历史译文，处理 `changed` 时显示 diff；译文可复用“旧译 + 变更点”，减少重译。
- 维护统一术语表与“禁止翻译”列表；同一英文在不同上下文中不互相覆盖。

### 4. 一次生成、多处复用

把“提取 → 差异分类 → 补译 → 占位符校验 → 隔离构建 → 包审核 → 安装”串成一条命令。当前可沿用：

```text
Update → 变化报告 → Scan（纳管范围）→ 补译 → Build → Check → Install
```

其中 `Update` 和构建仍然分开，先看差异再决定是否发版；自动翻译只填候选，不能绕过人工复核。

### 5. 伪本地化与运行时抽查

- 发布前可用测试构建给所有中文加临时标记或包裹符，然后跑一遍主要玩法；没有被标记的玩家文本会直接暴露出来。
- 对无法自动捕获的界面，用截图/OCR 或人工清单补充覆盖。
- 测试只用副本存档，通过后再装机。

## 六、接入新 mod 时的最小步骤

1. 将官方仓库以只读上游方式登记到 `mods.json`，固定 mod ID、源码/客户端目录和构建类型。
2. 先列显示出口清单，不要直接开始全量翻译。按 `display/internal/mixed` 分类。
3. 对纯显示文本建立词库；对数据表只挑明确展示的字段；对内部字段和标识加禁止翻译规则。
4. 对 `mixed` 字段设计稳定状态（本框架可用 `Item.ContentData` 保存服务端私有状态）和显示生成函数；准备旧格式兼容与迁移。
5. 在隔离构建器中添加该 mod 的适配器、源文本变更检测、占位符检查和包审核。
6. 选一小批代表文本做构建和游戏内验证，再扩大覆盖。
7. 记录未覆盖区域和已知风险；不把“扫描器没报错”当作已经全覆盖。

不同显示层的正确位置不同：

| 文本来源 | 正确做法 |
|---|---|
| 游戏数据表、datpatch、合并缓存 | 只改展示列，保留键、哈希、数值和引用 |
| 服务端聊天/提示 | 具名消息词条；占位符中的物品名从稳定 ID 取本地化显示名 |
| NativeMods/ImGui 客户端 | 对应客户端源码的字面量或本地化资源；随客户端 DLL/包重建 |
| 网页界面 | 网页自己的 i18n 词库，不是游戏内 UI 词库 |
| 物品 `Note`、`CustomName`、物品自定义名 | 先确认是否被逻辑读取；混合字段先拆分状态和显示 |
| 玩家输入的名字（`Item.CustomName`） | 不翻译；只翻译游戏生成的 base/词缀名 |
| 图片、字体图、语音 | 作为资源重新制作/替换，不能靠字符串替换 |
| 日志、错误堆栈、内部键、协议值、正则 | 不翻译；日志与玩家文案分离并保持英文/一致，除非另有面向玩家的错误映射层 |

## 八、当前 excitingitems 更新时要特别关注

在完整状态拆分和覆盖清单实现之前，`excitingitems` 更新后不要只看 `Scan`。至少人工检查：

- 新硬编码的名称/说明数组、物品和怪物构造参数、`const string name`、命令 usage。
- `client-assets/patches/excitingitems.datpatch.json` 的 `modify` 行（尤其是 `CurrencyItems.Description` / `Directions`）：它们覆盖原版客户端 tooltip，不能只看 `content/*.json` 是否已翻。
- 新 `Item.Note`/`CustomName` 是否同时承担状态识别或正则解析。
- `twistedmods.json`、`uniquetwists.json`、`altquality.json` 是否新增条目或字段。
- `data/lece-server-overlays.json` 是否新增回退名称，中文数据和合并缓存是否同步。
- marker 名与生成的过滤器条件是否一致；过滤器写入是否成功。
- `stat_descriptions_append.txt` 是否新增或改动属性块，DLL 中嵌入的版本是否更新。
- 扩展通货、聊天、网页、客户端 UI 是否出现新的独立词库或注册出口。

更长期的正确做法仍是把状态迁入 `Item.ContentData`，让 `Note`/`CustomName` 只负责显示，并由测试验证旧存档迁移；否则每次上游更新都可能再次出现“中文外壳里插入英文变量”或“译文导致过滤器/识别失效”的问题。

---

本文件是更新后的维护方法。`-OnlyMod`、受控源码 overlay、静态约束检查和惊喜装备的物品状态/中文显示分离已经实施；完整语义键迁移、覆盖清单、自动变化报告与更广的伪本地化测试仍需继续补充。
