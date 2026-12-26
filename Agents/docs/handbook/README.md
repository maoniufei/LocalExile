# LocalExile 工作手册（唯一权威入口）

> 最后整理：2026-12-26。本目录是个人长期规则、工作流程、汉化字典说明、按分类拆分的修复记录和仓库档案的唯一正式位置。旧位置的正文已迁到这里；旧文件若保留，只作入口指针或机器数据，不再是另一份权威副本。

## 先读什么

- **动手修 bug 前**：读 [项目规则](project-rules.md) 与 [修复记录规则](records/README.md)，按现象、事件、文件名、符号、mod 名检索 `records/` 下的相关档，确认是否修过、是否回归、旧修复是否还在。
- **改代码或跑安装后**：按 [记录规则](records/README.md) 只向对应的一个分类档追加；不要恢复旧的“fix-log + README 双写”做法。
- **任何 mod 更新或更新后汉化**：先完整读 [mod 更新后汉化流程](workflows/mod-localization.md)，再按需读 [字典规则](workflows/glossary.md) 与 [工具边界/扩展设计](workflows/localization-reference.md)。
- **Waypoint 界面、mod 名称/描述/设置文案、`Strings*.resx` 或汉化版 exe**：先读 [Waypoint 汉化流程](workflows/waypoint.md)。
- **提交/推送前**：核对 [项目规则](project-rules.md) 的提交目标及 [仓库记录](repositories/README.md)。

## 目录

| 目录/文档 | 专档用途 |
|---|---|
| [project-rules.md](project-rules.md) | 长期项目规则：单一来源、修复记录、提交边界、查历史、验证、文档维护。 |
| [workflows/mod-localization.md](workflows/mod-localization.md) | mod 上游更新与更新后简体中文适配的强制步骤、红线、门禁、安装与验收。 |
| [workflows/glossary.md](workflows/glossary.md) | 汉化字典的唯一规则说明：先查后译、译后回填、权威顺序、补录与审计。机器数据仍在工具约定位置。 |
| [workflows/localization-reference.md](workflows/localization-reference.md) | 工具能力/边界、长期维护设计和接入新 mod 的背景资料；不重复流程。 |
| [workflows/waypoint.md](workflows/waypoint.md) | Waypoint 启动器汉化的文件地图、标准作业、校验与红线。 |
| [records/README.md](records/README.md) | 修复记录命名、分类、模板、检索与追加规则。 |
| [records/mod/](records/mod/) | **按 mod 名称/固定 ID** 分档的修复与变更记录。 |
| [records/waypoint.md](records/waypoint.md) | 仅 Waypoint 启动器。 |
| [records/server.md](records/server.md) | 仅 LocalExile 服务端、性能诊断和相关开发工具。 |
| [repositories/README.md](repositories/README.md) | 仓库/安装目录索引、当前安装快照、各仓档案。 |

## 单一来源与移动后的位置

1. **规范正文只在本目录。** 新增长期知识先判断归属：规则进 `project-rules.md`；可执行流程进 `workflows/` 对应专档；事实历史进 `records/` 对应档；仓库/分支/版本/路径事实进 `repositories/`。不要建立第二份同内容副本。
2. **旧入口只做导航。** `Mods/localization-zh/README.md` 与 `Mods/localization-zh/glossary/README.md` 保留为短指针；`Mods/mod更新后汉化流程.md`、`Mods/mod更新后汉化方法.md`、`wp-src/汉化流程.md` 的正文已迁移，不再保留重复正文。规则中如仍写旧文件名，其正式目标以本目录对应档为准。
3. **机器数据不是叙事文档。** `Mods/localization-zh/glossary/terms.json`、生成的 `glossary.md`/`glossary.csv`、`translations/`、`patches/`、`reference/`、构建脚本、安装包和运行日志继续由工具在约定位置读写；不要为了“文档集中”搬走它们而破坏工具。字典的阅读/编辑规则以 [workflows/glossary.md](workflows/glossary.md) 为准。
4. **官方文档不动。** 上游 `Agents/docs/` 的英文开发文档、各仓库 `README/CONTRIBUTING/docs` 属于各自项目；本手册补充个人工作规则，不复制或改写官方发布说明。
5. **更新本手册时同一提交更新索引。** 新增长期档要在本 README 和对应索引登记；移动/改名要搜索并修复工具及规则引用。
