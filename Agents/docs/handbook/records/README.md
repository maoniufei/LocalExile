# 修复记录规则与索引

本目录是唯一正式修复记录。它替代旧 `out/worktrees/local-integrated-fixes/Agents/docs/dev/fix-log.md` 和旧 `Mods/localization-zh/README.md` 中重复的时间线；旧文件不再追加。

## 先查后改，修完即记

1. **改前检索**：按现象、事件/地图/词条名、文件/符号、提交哈希、mod ID 搜索本目录全部档；确认是否已修、是否回归、旧修复是否还在。记录中写明查过的条目与结论。
2. **分类唯一**：一次变更只写其主要所属分类。mod 按固定 ID 一 mod 一档；MapHack 是 `filthy-cheater-mod` 的内置功能，归该 mod；LE.trade 市集网页/服务端桥接归 `le-trade-bridge`；LocalExile 核心服务端/性能/诊断与开发工具归 `server.md`；启动器归 `waypoint.md`。跨 mod 的同一变更分别只写各自那一部分，不整段复制；纯跨档导航放本 README。
3. **追加**：在同一次改动里写到相应文件**末尾**。新 mod 有首条记录时新建 `records/mod/<固定 mod ID>.md`（ID 是安装目录名，不是显示名）并在下表登记。不要新建日期大杂烩或另一个 fix-log。
4. **只写事实与决策**：用户可见现象、证据（日志原文/行号/探针/命令）、根因（未证实的假设标“待验证”）、修复（关键文件/符号/提交）、验证（构建/测试/Check/Install/实机，未做如实写）、风险与回退、相关 issue/PR/历史。不要只写“已修复”，不把构建通过写成实机确认。
5. **安装产物**：mod 记录写清安装后 DLL/关键 bundle/ZIP 的 SHA-256（至少与本条回归相关的产物）及 Check/Install 日志路径；服务端记录写 `dotnet build` 与相关 Core/Data/Gateway 测试；PR 相关仍先遵守项目规则的 PR 检索要求。
6. **不重排/不删除**：历史条目只迁不改写。归档时按时间升序放入各档；之后新记录一律追加在末尾，即使补记旧日期也写末尾并注明补记。之后若根因被更正，在末尾新增纠错记录并链接旧条目，不改旧结论。

## 分类索引

| 分类 | 文件 | 范围 |
|---|---|---|
| mod | [mod/le-trade-bridge.md](mod/le-trade-bridge.md) | LE.trade 市集桥接 0.4.11：服务端 Node bundle、客户端程序集、筛选/网页/冷启动/持久化。 |
| mod | [mod/filthy-cheater-mod.md](mod/filthy-cheater-mod.md) | Filthy Cheater 及其内置插件框架、MapHack 地图图标/标签/原生界面避让等。 |
| mod | [mod/expandedcurrencies.md](mod/expandedcurrencies.md) | 扩展通货面板、原生输入、仓库/通货与本地化构建。 |
| mod | [mod/forbiddencrafting.md](mod/forbiddencrafting.md) | 禁忌制造 Forbidden Crafting 0.7.1 物品卡、内嵌词库、适配器更新。 |
| mod | [mod/qolhub.md](mod/qolhub.md) | QOL Hub / LocalExile-QOL 1.5.0 合并与汉化。 |
| mod | [mod/necropolis.md](mod/necropolis.md) | Necropolis 本地汉化、中文输入、拖拽及 LECE 适配。 |
| mod | [mod/modfinder.md](mod/modfinder.md) | Mod Finder 1.0.1/1.0.2：中文字体缩放、库存词缀查找按钮对齐原生鉴定/整理，并匹配原生4K按钮皮肤。 |
| waypoint | [waypoint.md](waypoint.md) | Waypoint 启动器的汉化、上游合并、安装与回归。 |
| server | [server.md](server.md) | LocalExile 服务端核心、性能慢帧/网络诊断、上游 PR 审查、本地集成/构建/重启与客户端 digest。 |

当前 mod 档没有 `qol`、`excitingitems` 的修复条目；它们是受本地化管理的 mod，不等于没有历史或永远不用记录。首次有对应记录时按固定 ID 建档。Waypoint 档目前有 2 条迁入的实做/上游合并记录。

## 记录模板

```text
## YYYY-MM-DD HH:mm 标题（现象关键词）
- 现象：用户看到什么；什么时候；频率。
- 证据：日志原文/行号、截图、探针、命令输出。
- 根因：已确认的原因；未确认的假设标「待验证」。
- 修复：改了什么，为什么这样改；关键文件、符号、行或提交。
- 验证：构建、测试、Check/Install/哈希、实机结果。未做/未验证如实写。
- 风险与回退：影响范围、临时规避、回退点、备份位置。
- 相关：issue/PR/提交哈希、查过的历史记录及结论。
```

## 本次迁移说明

- 2026-12-26 整理时，旧 fix-log 的 43 条已按主体拆入对应档；旧 localization README 中与 fix-log 同事件的重复时间线不复制，以 fix-log 的较新版本为准。README 独有的 2026-12-21 上游拆分和 2026-12-22 filthy-cheater-mod 0.3.0 迭代记录也已迁入对应 mod 档；跨两 mod 的 12-21 更新按上述规则拆分。
- 旧 fix-log 的 `记录模板` 移至本档；历史正文和提交信息原样保留。旧 `wp-src/汉化流程.md` 的实做/合并章节移到 Waypoint 档。
- 迁移不改变任何历史结论；旧证据路径若指向后来清理掉的临时构建物，只能说明当时验证，不能当作现存文件。现存回滚点见仓库档案与各记录。
