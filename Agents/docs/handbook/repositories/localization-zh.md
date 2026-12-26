# localization-zh 本地化工程

## 定位

- 路径：`E:/LocalExile/Mods/localization-zh`。不是独立 Git 仓库，位于父 LocalExile ignored `Mods/`；没有单独可推远端。上游/参考快照只读，个人汉化交付由 overlay/manifest/工具/译源与安装包体现。
- 规则正文：[glossary.md](../workflows/glossary.md)、[mod-localization.md](../workflows/mod-localization.md)；本轮移出旧 `README.md` 与 `glossary/README.md` 的正文，旧位置只留短入口/机器数据。旧 `docs/mod-localization.md` 属已被取代的早期指南，不再作执行依据，已移除。

## 保留的权威输入

- `patches/<mod ID>/`：受控 overlay、`manifest.json`（上游/overlay 哈希与版本门禁）。
- `translations/`、`tools/`（含 `exciting_zh.py`/各 mod 专用生成器、glossary/check 脚本）、`scripts/`：权威译源与生成/审计工具；不手改 `upstream/`、不手改安装 DLL。
- `reference/`：固定客户端程序集/审校源/回退基线（qolhub 1.3.0/1.4.1/1.5.0、forbiddencrafting 0.6.3/0.7.0/0.7.1、crafter 等），按流程保留必要基线。
- `upstream/`：LE-Trade、filthy-cheater-mod、EXile-Mods-Repository、LocalExile-QOL 等只读上游/快照；属于更新输入，不作为临时克隆清掉。
- `glossary/terms.json`：规范术语唯一手改源；生成的 `glossary.md`/CSV 与字典工具同留此处；规则在手册。

## 输出与清理策略

- `out/` 是构建/分析/日志/回滚生成区，可按当前所需保留最新门禁证据和回滚备份，其余迭代临时物可重建，不应当永久文档库。
- 2026-12-26 清理：移除旧 fix-log worktree 及所有临时 checkout/验证输出，整个可重建 `out/` 已清空（当前发布 ZIP 和日志不长期保留；需要时按流程重建，不依赖旧包）。根目录的权威输入 `assets/`、`glossary/`、`patches/`、`reference/`、`scripts/`、`tools/`、`translations/`、`upstream/` 全部保留。后续重建若重新生成 `out/`，不要恢复把 README/fix-log 当追加目标。
- 本机安装状态、各 mod 映射见 [repositories/README.md](README.md)；变更历史按 mod 名在 `records/mod/`。
