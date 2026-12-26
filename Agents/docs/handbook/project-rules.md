# 项目长期规则

本档是个人项目规则的规范正文。具体操作只写在对应流程档，事实历史只写在记录档，避免同一内容多次维护。

## 1. 规则优先序与适用范围

1. 用户当前明确指示优先；其次是本手册规则、用户级/工作区长期规则；官方仓库的 `AGENTS.md`、PR 模板和检查要求对上游贡献始终有约束力。
2. 修改任何 bug 前，必须先查 [records/README.md](records/README.md) 所指的分类记录，按现象、事件名、文件名、符号、mod 名检索，确认是否修过、是否回归、旧修复是否仍在当前代码。方案和记录要写明查过的条目与结论；未查不得改代码。
3. 事实只记一次：同一 bug 的现象/证据/根因/修复/验证/回退写在所属分类的一个档里；总索引只列导航，不复制正文。

## 2. 修复记录与单一来源（长期有效）

- 每次修复 LocalExile 服务端、模块、任一 mod（含本地化 overlay、构建/安装工具）或 Waypoint 后，在同一次改动中把记录**追加到 `records/` 的所属档末尾**：mod 按固定 ID 一 mod 一档 `records/mod/<id>.md`；启动器只进 `records/waypoint.md`；服务端/性能/相关开发工具只进 `records/server.md`。
- 必填：日期时间、用户可见现象、日志/探针证据、根因（未证实标“待验证”）、修复方式与关键文件/符号/提交、构建/测试/Check/Install/实机验证结果（未做写明）、风险与回退、相关 issue/PR/历史记录。不能只写“已修复”，也不能只记在临时分析目录。
- 新 mod 首次有记录时新建 `records/mod/<固定 mod ID>.md`，并更新 `records/README.md` 与 `records/mod/` 目录说明；MapHack 是 `filthy-cheater-mod` 的内置功能，不是独立 mod，归该 mod。
- 不覆盖、不重排旧记录；只在末行追加新章节。迁移历史时可以按时间升序归档，完成后的新增仍一律追加。边界规则、跨分类拆分方法见 [records/README.md](records/README.md)。
- 历史旧 `Agents/docs/dev/fix-log.md` 与 `Mods/localization-zh/README.md` 的重复时间线只作为迁移来源，不再是追加目标；禁止恢复“fix-log + README 双写”。

## 3. 提交目标与上游边界

- **默认只提交并推送到用户自己的仓库**，除非用户在当前任务中明确要求向上游提交 PR、推送或发布：LocalExile 服务端 `maoniufei/LocalExile`（fork）；mod 仓库 `maoniufei/LocalExile-Mods`（原 `maoniufei/EXile-Mods-Repository`）；QoL 默认用户分支 `zh-cn/qol`；Waypoint 为 `maoniufei/Waypoint` 的 `zh-cn/main`；LE-Trade 为 `maoniufei/LE-Trade`。
- “提交/推送”不等于授权推上游、开 PR、打 tag 或 Release。提交前核对 remote URL、目标分支和远端 HEAD；不提交密钥、用户数据、本机安装文件、临时日志/备份或运行中的数据库。
- 不主动修改或推送 `origin` 上游；不把别人的/上游分支重写到不可恢复。用户自己的分支也只在已核对后普通快进推送。

## 4. LocalExile 服务端 bug

- 修复 `E:/LocalExile` 服务端 bug 前，先查上游 [LocalExile/LocalExile](https://github.com/LocalExile/LocalExile) 是否已有同一问题的 PR（open/closed/merged）及关联 issue。已有则先告知用户并参考/复用，不重复实现；没有才本地修。记录里写明查过的 PR 与结论。
- PR 审查/提交时遵守官方 `AGENTS.md` 的 Universal rules、相关 subsystem rules、目标仓 `README` 与当前 PR 模板/检查清单；官方规则更新以原文为准。完整 PR 要求属官方文档，不在本手册复制。

## 5. Mod 更新与汉化

- 任何现有或以后新增 mod 出现上游更新、版本提示或需适配更新后的简体中文：动手前完整读 [mod-localization.md](workflows/mod-localization.md)，严格按其强制步骤、门禁与收尾执行。检查用户自己的仓库/分支、保留旧版和回退、审查完整上游差异、只处理增量、合并而不是覆盖本地个性化、Build/Check/Install 后逐文件哈希复验，未实机如实写。
- 所有汉化层（mod、网页、客户端/服务端文字、设置、物品/词缀、补丁）都先读 [glossary.md](workflows/glossary.md)，在 `E:/LocalExile/Mods/localization-zh` 用 `python tools\glossary.py lookup` 先查后译；命中按语境复用，未命中查证审校后翻译并回填规范术语或权威译文源。收尾 `glossary.py check` 与 `audit`，不能用删规范条目变绿。
- 玩家可见中文必须自包含在对应 mod 的包/程序集内；运行时不能依赖本工作区、旁置词表、其他 mod 或网络。只改显示不改 ID/键/协议/数值；安装后核对实际加载文件。细则、命令和各 mod 特例只在流程与字典档维护。

## 6. Waypoint 汉化

- 涉及 `E:/LocalExile/wp-src` 的启动器界面、mod 展示文案、待译清单、`Strings*.resx` 或汉化版 `Waypoint.exe`：先读 [waypoint.md](workflows/waypoint.md)，按其第3节顺序执行。不要沿用旧流程：不 `git checkout`/`reset`/`pull` 该工作区，不手改 resx，不直接改 `Mods/Binaries`，不把外部目录当运行时译文来源；`zh_tool.py audit`、缺失检查、字典门禁、dotnet 测试、安装复验全部通过且 `待译清单.json` 为 `[]` 才算完成。

## 7. 验证、回退与相关档案

- 改动与结论必须由当次实际构建、测试、检查、哈希或日志支持；区分“代码/构建已验证”与“已实机确认”。失败/未做项明确写出，不夸大。
- 安装/升级前保留必要回退点；过期迭代备份与当前回滚点不同，清理不得删唯一有效回退、用户数据或正在使用的服务。
- 仓库 remote、分支、安装版本、稳定路径和健康状态见 [repositories/README.md](repositories/README.md)；具体变更历史仍归各 `records/` 档。

## 8. 维护本规则体系

1. 规则改变时更新本档或相应流程；同内容的旧位置改为指针，不保留相互冲突的副本。
2. 每次新增/移动档后更新 [README](README.md) 与索引，验证链接、工具引用的路径、git 状态。
3. 用户级/工作区 `AGENTS.md` 只保留即时必须遵守的短入口，把详细规则指向本目录；官方 `AGENTS.md` 保持官方内容，可加个人入口但不改其含义。
