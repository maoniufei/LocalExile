# LocalExile Mods 汉化字典

> **更新后汉化先读流程：** 任何 mod 出现上游更新或需要做更新后的汉化时，先完整阅读并执行 [`mod-localization.md`](mod-localization.md)，再使用本字典“先查后译、译后回填”。该流程已纳入 `E:\LocalExile\AGENTS.md` 的 Universal rules。

规范数据位于 `E:\LocalExile\Mods\localization-zh\glossary`：它是 `localization-zh` 的**规范术语源**和**汉化前查词入口**；本档只说明其使用规则。目标只有两个：同一个名称始终用同一种译法；没有收录的新名称在完成汉化后回流字典，越用越全。

## 硬性规则：先查后译，译后回填

适用于 LocalExile 的所有 mod、网页、客户端/服务端界面、设置、物品与词缀、说明文档和更新补丁的汉化；也适用于新增 mod。**先查字典不是可选项。**

1. **动手前先查。** 先读本页，再用 `tools/glossary.py lookup` 查询待译名称和整句。英文查询不区分大小写，中文可直接反查英文；退出码 `0` 表示有精确命中，`1` 表示未命中。
2. **命中规范术语必须复用。** `规范术语命中` 中的译名是规范名称；注意“语境”。若同一英文有多条带语境的命中，必须选与当前界面一致的译名，不能把不同语境的译法混用，也不能自行换同义词。
3. **命中已有译文先核对再复用。** `已有译文精确命中` 来自翻译记忆；可复用整句时必须保留全部占位符、换行、标签、数字与代码标识符，并确认语境仍成立。有歧义或多个结果时回到源码确认；不能把局部术语命中当成整句译文。
4. **未命中先查证，再翻译。** 新术语、新专名、新物品/通货/技能名先查项目已固定的国服资料（如 `data/client.db` 的 `BaseItemTypes`、`reference/crafter.zh-CN.jsonl`、各 mod 的固定词表与术语说明），没有官方词时按国服《流放之路》的构词和语气拟名。不得用生硬机器直译给专名定稿，也不能凭英文逐词硬造。英文原文、ID、协议值、命令、路径、正则和过滤键不属于译文。
5. **译完立即回填。**
   - 新名称、专名、缩写、固定术语：用 `tools/glossary.py add` 写入 [`terms.json`](../../../../Mods/localization-zh/glossary/terms.json)，同一次变更里同步到对应的 `translations/` 或受控 overlay。只改业务译文、不登记新术语不算完成。
   - 只新增普通整句/模板：写入对应的权威译文源（见下）。`lookup` 会实时把它纳入翻译记忆，无须复制到 `terms.json`。若句子中含有新的可复用名称/术语，仍须按上一条登记。
   - 新译名/新文案应与本次源码、词库一起接受检查和审校；不要向字典塞入未审校的机器草稿。
6. **收尾验证。** 运行：

   ```powershell
   python tools\glossary.py check
   python tools\glossary.py audit
   ```

   `check` 必须通过；`audit` 应对现有译文零不一致。若 `audit` 报出旧译，按规范术语统一现有译文，不能为了通过而删掉条目或放宽检查。`scripts\zh-mods.ps1 Scan/Build/Check/Install` 的公共扫描入口已接入 `check` 与 `audit` 两项门禁。

## 硬性规则：自包含，不引用其他文件的文本

**汉化文本必须包含在被汉化 mod 自己里面。** 玩家可见文字要编译进该 mod 的程序集，或作为该 mod 自己的内嵌资源／随包本地数据发布；运行时不得读取 `Mods/localization-zh`、`reference/`、全局词典、其他 mod 的词库或资源、工作区/用户目录或网络。这里维护的字典、术语和参考资料只在**构建阶段**查词、生成和审核；生成的中文必须内嵌进对应 mod 的成品，使整个本地化工作区不存在时成品仍可独立显示中文，外置文件缺失或汉化包版本不同也不会退回英文。

只把中文写进构建副本、`Mods/Binaries`、旁置 JSON 或未进入实际加载程序的源码，不算完成。动态名称和词缀用稳定的“ID → 中文”显示表并编入产生该文字的程序，只改显示值，不改内部 ID、搜索键、协议值和数值；跨 mod 文本由产生方提供已汉化内容。安装后要核对游戏实际加载的客户端程序集与含内嵌译文的审核包一致；漏译必须显式诊断或使用明确占位，不能静默英文回退。该规则适用于现有及未来所有 mod 的界面、设置、物品/词缀、说明、数据表与更新补丁。

## 查词

在 `E:\LocalExile\Mods\localization-zh` 目录运行：

```powershell
# 英文查中文：同时显示规范术语、已有整句译文
python tools\glossary.py lookup "Chaos Orb"
python tools\glossary.py lookup "Reflecting Mist"

# 不带引号也可以；多个词会拼成一次查询
python tools\glossary.py lookup Chaos Orb

# 中文反查英文；会列出同名的同义英文和不同语境
python tools\glossary.py lookup 倒映薄雾

# 整句/片段：先找完全一致的已有译文，否则列可复用术语和相近译文
python tools\glossary.py lookup "Right click this item then left click a rare item to apply it."

# 机器可读输出；--exact-only 只看精确命中
python tools\glossary.py lookup "Forbidden Crafting" --json

# 统计与一致性审计
python tools\glossary.py stats
python tools\glossary.py audit
```

`lookup` 未命中时也会列出查询句中包含的已登记术语（标记为“可复用的相关术语”），此时退出码仍为 `1`，表示整句尚无现成规范译文。**未命中正是补字典的信号。**

也可以直接浏览：

- [`glossary.md`](../../../../Mods/localization-zh/glossary/glossary.md)：按类别分组的双语对照阅读版。
- [`glossary.csv`](../../../../Mods/localization-zh/glossary/glossary.csv)：UTF-8 BOM 的表格版，可直接用 Excel 打开、筛选“类别/语境/禁用旧译”。
- [`terms.json`](../../../../Mods/localization-zh/glossary/terms.json)：机器可读的规范术语源。

## 文件与权威顺序

| 文件 | 角色 | 维护方式 |
|---|---|---|
| `terms.json` | **规范名称与固定译名的唯一手改源**，含中文类别、语境、禁用旧译和依据 | 优先用 `glossary.py add`；纠错可审核后编辑 JSON，再运行 `export` |
| `glossary.md` / `glossary.csv` | 生成的双语对照视图 | 不手改；`add` 会自动更新，纯纠错后运行 `export` |
| `tools/glossary.py` | 查询、补录、生成、校验、一致性审计 | 保持仅依赖 Python 标准库 |
| `translations/strings.json`、`items.json`、`stats.json`、`trade-market-zh.json` | 项目现有整句/界面/物品/属性/市集译文；实时翻译记忆来源 | 按原工作流维护 |
| `tools/exciting_zh.py` 中的 `PHRASE_TRANSLATIONS`、`MODIFIER_LABEL_TRANSLATIONS`、`ALT_TEMPLATE_TRANSLATIONS` | 已验证的短语、修饰标签、异质宝石模板；实时翻译记忆来源 | 按原受控流程维护 |
| `translations/expandedcurrencies-zh.json`、`forbiddencrafting-zh.json` 等专用词库 | 按稳定 metadata ID/设置键保存的译文；其中可复用的名称已经进入 `terms.json` | 按各自检查器维护，不能为了套词而覆盖协议/ID |

规范顺序：**带语境的明确例外 > 官方国服固定译名/本项目审校术语 > 现有译文用语**。`terms.json` 的 `sources` 记录每条的来源；`avoid` 记录明确禁止再用的旧误译。`glossary.py audit` 会同时检查“英文精确同名但译文不同”和“译文里回退到禁用旧译”，后者覆盖翻译记忆中的长句/模板，也覆盖 `patches/` 的受控 overlay 和按稳定 ID 保存的专用译文。

翻译记忆由上述文件实时构建，不另存易过期的副本。项目中完整的 `translations/` 与受控 overlay 才是整句译文的权威存储。

## 补录新术语

审校完成后运行（`--source`、`--avoid` 可重复传）：

```powershell
python tools\glossary.py add `
  --en "Example Orb" `
  --zh "示例宝珠" `
  --category "惊喜装备名称" `
  --context "Exciting Items 自定义通货" `
  --note "物品卡、设置标签和提示使用同一名称。" `
  --avoid "示例石" `
  --source "translations/items.json" `
  --source "国服 3.29 物品库/人工审校"
```

- 英文为规范英文原文，中文必须是审校后的规范译名；不把内部 ID、命令关键字或纯代码符号当词条。
- 同一英文只有一个规范译名时不要传 `--context`。同一英文在不同领域确有不同规范译名时，每条都必须带互不相同、可执行的 `--context`，并写清各自使用范围。
- 不要用 `avoid` 封禁在其他术语中合法出现的词。例如“法杖”是 `Wand → 法杖` 的正确译名，不能作为 `Staff → 长杖` 的全局禁用词。
- `add` 成功后会同步写回 `terms.json` 并重新生成 CSV/Markdown；若只手工编辑了 JSON，运行 `python tools\glossary.py export`，再运行 `check`、`audit`。
- 若发现旧条目的译名确实错误：先核对官方/项目依据，再修改 `terms.json` 的规范译名/说明，并修正引用它的译文。不要只为让查询“有结果”而添加一个与旧条目冲突的新译名。

## 当前已确认的语境差异

不要把下列同形词强行统一成同一个中文；按界面选条目：

| 英文 | 规范译名 | 适用范围 |
|---|---|---|
| `Blight` | 枯萎 | 技能名（惊喜装备标签/技能词表） |
| `Blight` | 菌潮 | 玩法/地图机制（MapHack 事件标签；`Blighted Map` 等） |
| `Delirium` | 谵妄 | 惊喜装备/词缀修饰标签，以及 `Sculptor's Chisel of Delirium` 这个自定义物品名 |
| `Delirium` | 惊悸迷雾 | 玩法/怪物名，如 `Delirium monsters` |
| `Heist` | 夺宝奇兵 | 玩法/活动名、物品使用说明、MapHack 事件标签 |
| `Heist` | 夺宝 | LE.trade 游戏内市集 `Heist` 筛选类别 |

其他已收录的差异主要是单复数/同义英文（例如 `Wand` 与 `Wands` 都是“法杖”，`Staff` 与 `Staves` 都是“长杖”），以及国服官方物品名、mod 自定义名称。遇到新的同形异义先回到源码判断，不要静默覆盖。

## 新 mod / 更新 mod 的固定动作

1. **查**：读本页；对拟译名称和整句运行 `lookup`，记录未命中项。
2. **译**：复用命中的规范术语；整句复用前核对占位符、语境与代码边界；新名称按国服/项目依据审校。
3. **回填**：新名称 `add` 到 `terms.json`；新整句写入对应权威译文源；在同一个变更中完成，不推迟到“以后补”。
4. **验**：`python tools\glossary.py check`、`python tools\glossary.py audit`，再按原工作流运行 `scripts\zh-mods.ps1 Scan/Build/Check/Install`。使用相应 `-OnlyMod`，不要为补字典而重装无关 mod。

只改术语表/普通译文不会修改上游源码；仍须遵守项目原有规则：不直接改 `upstream/`，不手改 `out/` 或已安装 DLL，不翻译协议值/内部键，所有玩家可见文案、哈希门禁和实际加载验证照旧。
