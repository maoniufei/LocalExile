# 仓库与安装档案

> 核对日期：2026-12-26。这里只记稳定的仓库映射、分支/路径和状态索引；逐次修改历史在各 `records/` 档，不在此重复。

## 仓库档案

| 仓库/项目 | 本地位置 | 用户自己的远端 | 上游只读来源 |
|---|---|---|---|
| LocalExile 服务端与宿主 | `E:/LocalExile` | `fork` = `maoniufei/LocalExile` | `origin` = `LocalExile/LocalExile` |
| LocalExile Mods（含 necropolis） | `E:/LocalExile/Mods/LocalExile-Mods` | `fork` = `maoniufei/LocalExile-Mods` | `origin` = `LocalExile/LocalExile-Mods` |
| LE-Trade（le-trade-bridge 上游/个人修复） | 工作用 fork 已清理；只读基线在 `Mods/localization-zh/upstream/LE-Trade-0.4.11` | `fork` = `maoniufei/LE-Trade`（之后复用时按该 fork 取回） | `Woofeddd/LE-Trade` |
| ede-localexile-mods（modfinder 等） | `E:/LocalExile/Mods/Source/ede-localexile-mods` | `origin` = `maoniufei/ede-localexile-mods`（本轮由上游 fork；`main` @`d66e0ab`） | `upstream` = `EveryDayEngineering/ede-localexile-mods`（`main` @`b403cac`） |
| Waypoint 启动器 | `E:/LocalExile/wp-src` | `fork` = `maoniufei/Waypoint` | `origin` = `LocalExile/Waypoint` |
| localization-zh（本地汉化工程） | `E:/LocalExile/Mods/localization-zh` | 非独立 Git；overlay/manifest/译源是本机维护源，无单独远端推送 | 各 mod 的 `upstream/`/`reference/` 只读快照 |

各仓详情：[LocalExile.md](LocalExile.md)、[LocalExile-Mods.md](LocalExile-Mods.md)、[LE-Trade.md](LE-Trade.md)、[wp-src.md](wp-src.md)、[localization-zh.md](localization-zh.md)、[工作区保留项](workspace.md)。

## 受本地化维护的 mod 映射

下表是固定安装 ID 与来源；安装目录从不使用仓库名。更新步骤见 [mod-localization.md](../workflows/mod-localization.md)，历史见 [records/mod/](../records/mod/)。

| mod ID | 上游/基线 | 用户自己的分支或本地化位置 | 版本/备注 |
|---|---|---|---|
| `le-trade-bridge` | `Woofeddd/LE-Trade`；只读基线 `upstream/LE-Trade-0.4.11` @`10d9977` | `maoniufei/LE-Trade`：`fork/main`、修复分支；审核 overlay `patches/le-trade-bridge` | 安装 0.4.11；本轮修复 a425cbc 已推用户 fork，详见 [LE-Trade.md](LE-Trade.md)。 |
| `filthy-cheater-mod` | `Woofeddd/filthy-cheater-mod` 0.3.0 @`8262e37`；只读快照 `upstream/filthy-cheater-mod` | `maoniufei/filthy-cheater-mod` 分支 `feat/maphack-zh-improvements`；审核 overlay/译源在 localization-zh | 安装 0.3.0；含 MapHack/Auto Keys 等内置插件，非独立 mod。 |
| `qol` | `marshmellion/EXile-Mods-Repository` 的 `mods/qol` | 本地受控 overlay；用户 QoL 目标分支 `zh-cn/qol` | 服务器目录版 2.4.0 / 客户端目录版 2.0.5（本机快照，原生客户端版本可不同）。 |
| `excitingitems` | `marshmellion/EXile-Mods-Repository` 的 `mods/excitingitems` | 本地受控 overlay/专用词库 | 安装 2.1.4。 |
| `expandedcurrencies` | `marshmellion/EXile-Mods-Repository` 的 `mods/expandedcurrencies` | 本地 `patches/expandedcurrencies`、专用词库 | 安装 2.0.1。 |
| `forbiddencrafting` | 本机安装 0.7.1；PR #200 head `5890e61` 的只读快照 `reference/forbiddencrafting-0.7.1-baseline`；无独立上游 remote 记录 | 本地适配器/内嵌词库；旧 0.7.0、0.6.3 基线只作回退/审校源 | 安装 0.7.1。 |
| `qolhub` | `Friitche/LocalExile-QOL` 1.5.0；固定源码 `upstream/LocalExile-QOL` @`a99e11a` tag `qolhub-v1.5.0`（该目录不是独立 Git 仓，位于父仓工作树） | 个人汉化分支 `maoniufei/LocalExile-QOL@zh-cn/qolhub`；本地 overlay/译源 | 安装 1.5.0；旧基线保留回退。 |
| `necropolis` | 官方 `LocalExile/LocalExile-Mods`；本地用户 fork 见左侧仓库表 | `maoniufei/LocalExile-Mods@zh-cn/necropolis`；本地克隆/当前工作树 `Mods/LocalExile-Mods` | 安装 1.2.15。 |
| `modfinder` | [EveryDayEngineering/ede-localexile-mods](https://github.com/EveryDayEngineering/ede-localexile-mods/tree/main/mods/modfinder) 的 `mods/modfinder`；基线 `main` @`b403cac`（`modfinder-v1.0.0`） | `maoniufei/ede-localexile-mods`：本轮 fork 的 `main` @`d66e0ab`（1.0.1 中文字体/位置修正在前序 `ed386e5`；当前 1.0.2 在本提交补原生4K按钮皮肤）；源码工作树 `Mods/Source/ede-localexile-mods` | 安装 1.0.2；详见 [records/mod/modfinder.md](../records/mod/modfinder.md)。 |

## 本机安装快照（非更新依据）

- 服务端目录 `E:/LocalExile/Mods/Binaries` 共 26 个带 `mod.json` 的目录；客户端目录 `E:/LocalExile/Client/Mods` 共 12 个。真实版本以各目录 `mod.json` 为准；更新前仍须按流程记录旧版并查上游最新版。
- `Mods/Binaries` 安装快照：backpack 1.2.2、currencyloot 1.2.2、difficultymodes 1.1.0、excitingitems 2.1.4、expandedcurrencies 2.0.1、filthy-cheater-mod 0.3.0、forbiddencrafting 0.7.1、fullstackdrops 1.2.1、gm-bridge 1.36.1、gm-bridge-panel 2.14.1、le-trade-bridge 0.4.11、legacydrops 1.0.3、liveeconomy 1.3.3、merc-no-penalty 1.4.0、mercenaries326 1.2.5、modfinder 1.0.2、necropolis 1.2.15、owlstorage 1.1.0、passiveloadouts 1.1.5、passivemultiplier 1.0.3、petloot 1.4.3、qol 2.4.0、qolhub 1.5.0、thirdringslot 1.2.3、uniquetracker 1.0.3、zoom 1.2.3。
- `Client/Mods` 安装快照：excitingitems 2.1.4、expandedcurrencies 2.0.1、filthy-cheater-mod 0.3.0、forbiddencrafting 0.7.1、gm-bridge-panel 2.14.1、le-trade-bridge 0.4.11、mercenaries326 1.2.5、modfinder 1.0.2、necropolis 1.2.15、passiveloadouts 1.1.5、qol 2.0.5、qolhub 1.5.0。
- 服务端二进制、客户端实际加载文件、`E:/LocalExile/data/mods/` 的用户数据库/设置与安装/回滚备份属于运行资产，不属于临时输出；不要用清理脚本删除。

## 路径约定

- 本手册：`E:/LocalExile/Agents/docs/handbook`。
- 本地化工程：`E:/LocalExile/Mods/localization-zh`；输入/权威源 `patches/`、`translations/`、`glossary/terms.json`、`reference/`、`upstream/`；工具 `tools/`、`scripts/`；`out/` 是可重建输出，不是永久档案。
- 日志与回滚：运行日志 `E:/LocalExile/logs`、`data/mods/<id>/...log`；安装器历史备份 `E:/LocalExile/Mods/.replaced`、Waypoint 自有 backups 只保留当前必要回退点，清理规则见各记录。
