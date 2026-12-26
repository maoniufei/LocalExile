# wp-src（Waypoint 启动器）

## 仓库

- 本地：`E:/LocalExile/wp-src`，嵌套独立 Git，位于父仓 ignored/untracked 范围。
- `origin`：`LocalExile/Waypoint` 官方上游（不推）；`fork`：`maoniufei/Waypoint` 用户仓库。
- 整理前分支：`zh-cn/main` 跟踪 `fork/zh-cn/main`，基线 tip `1c85cd45676adac2773438c8130c27fdb9b0390f`。工作树另有一个未跟踪临时备份 `batch.json.bak`，不属于用户交付，清除后不提交。
- 整理改动：旧 `汉化流程.md` 正文迁入本手册 [waypoint.md](../workflows/waypoint.md)，旧流程历史拆入 [records/waypoint.md](../records/waypoint.md)；`AGENTS.md` 与 `zh_tool.py` 的流程路径改指手册；这些用户 fork 的文档/工具变更已提交 `7b45c6b9077e6060b2e051718b94b7b0fe1c237a` 并推 `fork/zh-cn/main`，远端 HEAD 已核对；临时 `batch.json.bak` 已清除，整理后工作树 clean。

## 重要资产与边界

- `zh_tool.py`、`batch_extra.json`、`待译清单.json`、三份 `Strings*.resx`（由工具注入，不手改）、本地化检查、Waypoint 构建/安装输出是持续工程资产。
- 最近已交付合并：2026-12-25 上游 v0.27.1（记录见 Waypoint 档）；安装 exe SHA-256 `140CC69AA3171A37D30F76BF08A8F1A2FF8D4D575A36BE1F4BF627A450AA1B4A`，`待译清单.json == []`。后续操作以流程实时校验为准，不依赖本次哈希。
- 不 `git checkout/reset/pull` 该工作区，不直接改已安装 `E:/LocalExile/Mods/Binaries` 的 Waypoint 文本；必须在 wp-src 内按 `scan → build → audit/test → install` 流程。
- 官方 `docs/`、`README`、`CONTRIBUTING` 属于上游项目文档，保留；个人汉化规则只在手册。
