# Waypoint 修复与汉化记录

> 规则与验证要求见 [`../README.md`](../README.md) 与 [`../workflows/waypoint.md`](../workflows/waypoint.md)。仅记录 Waypoint 启动器；新记录追加到文末。以下由旧 wp-src 汉化流程的实做/合并章节迁入，原文保留。

## 5. 2026-12-20 实做记录（便于理解每一步）

- 待译 7 条（qolhub 的 `Login message`、`Port of the QOL page`、`QOL Mods` 等）→ 全部写入 `batch_extra.json`；新登记 `QOL Mods → QOL 模组`、`QOL Filter → QOL 过滤器`、`Auto Flask → 自动药剂`（`模组与功能名称`）。
- 补齐本地译文源：把 `batch_letrade.json` 独有 79 条并入 `batch_extra.json`；补 `Waypoint {0}`；恢复 3 条俄文；修正 `Atlas passive tree → 异界天赋树`、`Version {0} → 汉化版 · 版本 {0}` 的冲突；补 expandedcurrencies 4 条。
- 把 `zh_tool.py` 的 build 改为不 `git checkout`／不 `git pull`；新增只读 `audit`。
- 结果：三语 resx 各 5720 条，`batch_extra.json` 634 条、合并后 1315 条；`待译清单.json == []`；`glossary check`/`audit` 通过；`missing-translations.py` 0；`dotnet build` 0 警告；`dotnet test` 859 通过／2 跳过；`Launcher.Checks` 328 通过；安装并重启验证新 `Waypoint.exe`（SHA-256 `C098C67FA9144128D98CCDBA4D30141B3ED138C77F1D3A872823229622FCC0E2`）。

下次直接照此执行即可；本文件的命令与判据就是流程本身。

---

## 6. 2026-12-25 合并上游 v0.27.1 记录

- **旧版本与备份**：旧版 `v0.26.0`（`c031d1e`），已安装 exe SHA-256 `60177914E26CFF34ED6BEFE6D867950C8DFC8E7F29384DF8600DAA7C3EA4D00D`。源码备份 `自行备份\Waypoint-src-v0.26.0-zh-local-20261225-103738.zip`，旧 exe 备份 `自行备份\Waypoint-20261225-103738-before-v0.27.1-upgrade.exe`。
- **上游与本地合并**：合并 `v0.27.1`（`1bff26b`，旧基线后的 48 个提交，包含精致制作器、圣诞节主题、账号兼容修复、官方／社区条目译文）。冲突仅在 `Strings*.resx` 与 `MainWindow.xaml`；`MainWindow.xaml` 同时保留上游 `LogoHost`（圣诞节主题需要）与本地 `ChineseBadge`，`MainWindow.xaml.cs`、`LocalizationChecks.cs` 的自动合并已逐项复核。三份 resx 以 v0.27.1 为基线，再由 `zh_tool.py build` 注入本地 batch，未手改 resx。
- **译文去重与校正**：上游本次新增 1419 条资源；本地合并 batch 为 1413 条，其中与上游重叠 1275 条：177 条与上游同值，1098 条按规范术语／禁用旧译／权威翻译记忆逐项裁决为项目用语，不再让同一文本出现两套互相覆盖的译文；上游已有的俄文全部保留，不用英文回退覆盖。新增并回填术语 `Item Forge → 物品工坊`、`Stash Affinities → 仓库页亲和`。
- **上游新机制适配**：`Allow < > { }` 的旧本地回退覆写会遮蔽上游的字面量花括号回退查找，已从 `batch_extra.json` 删除；改用上游已审校的 `Allow < > {{ }}` 资源（中文 `允许使用尖括号和花括号`、俄文 `Разрешить угловые и фигурные скобки`）。裁决明细见 `自行备份\Waypoint-v0.27.1-translation-reconciliation-20261225.json`。
- **待译清单**：`zh_tool.py scan` → 可汉化文本 1587、已汉化 650、待译（纯英文）0，`待译清单.json == []`。新译：`Item Forge → 物品工坊`、`Stash Affinities → 仓库页亲和` 及两条完整模组说明，已写入 `batch_extra.json` 并回填字典。
- **验证结果**：`zh_tool.py audit` 通过（三语各 6001 条、键一致、无空值、无外部引用）；`missing-translations.py`、`glossary.py check`（1371 条术语／5785 条翻译记忆）、`glossary.py audit` 均通过；`dotnet build Waypoint.slnx -c Release --no-restore` 0 warning／0 error；`dotnet test … --no-build` 890 通过／2 跳过；`Launcher.Checks` 331 项通过。
- **安装与冒烟**：经 `zh_tool.py build` 发布 0.27.1 并安装；`out\Waypoint.exe` 与已安装 exe SHA-256 均为 `140CC69AA3171A37D30F76BF08A8F1A2FF8D4D575A36BE1F4BF627A450AA1B4A`。启动后主窗口响应正常，标题为 `Waypoint 0.27.1 · 汉化版`；已正常关闭。实机标题与嵌入中文做字节检查；未进入游戏验证上游新制作器与圣诞节主题的实际交互。
