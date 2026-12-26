# 默认工作区（default-workspace）

## 定位

- 路径：`D:/Users/18622/Documents/deepseek-harness/default-workspace`。这是任务临时工作区，不是代码仓库、不是长期文档库。
- `AGENTS.md` 只作个人手册入口；长期知识全部在 `E:/LocalExile/Agents/docs/handbook/`。

## 2026-12-26 清理后的保留项

| 项 | 内容与保留原因 |
|---|---|
| `.memsearch/` | Harness 持久记忆状态；不是任务产物，不删。 |
| `AGENTS.md` | 精简后的工作区规则入口。 |
| `tools/` | 约503MiB的常备调试工具（dotnet-counters/dump/trace、ilspycmd、LECE HTTP/性能探针脚本与依赖）；属于可复用工具，不是一次任务临时脚本。 |
| `deliverables/` | 7个仍可查阅的最终报告/上游 issue 资料（约0.06MiB）。已删除过期 `necropolis-1.2.9.zip`、`necropolis-1.2.10.zip` 和空旧 `qolhub-zh-cn-2026-12-20` 暂存目录。 |
| `artifacts/le-trade-restore-no-rewrite-acceptance/` | 仅当前 pausedMs 修复的收敛验收证据（13个结果/日志文件，约0.08MiB），保留 `live-copy-installed-results.json` 等；调试探针脚本/重复诊断日志已清。另有 `gateway-detached.log` 已请求删除，但可能因运行中的 Gateway 仍持有句柄而处于 Windows 待释放状态，不属于保留证据；服务正常重启后会消失。 |

## 已清理范围

- 旧分析、发布流水线副本、旧克隆/构建/测试夹具、QoL/Forbidden Crafting 调查临时目录、旧 `LE-Trade`、`le-trade-db-backup-pre-fix` 旧库备份、`diag`、`scratch`、`tmp`、根目录旧探针脚本和构建/安装/启动日志全部移除。
- 已删除的目录不再列在这里；不要从“历史记录里出现过的路径”推断它们仍应存在。历史验证路径可能是当时的临时证据，现存回滚点以 [repositories/README.md](README.md) 与运行数据为准。
- 清理不删除运行中的 LocalExile 安装、用户 `E:/LocalExile/data`、当前源码/工具或 Git 分支引用。
