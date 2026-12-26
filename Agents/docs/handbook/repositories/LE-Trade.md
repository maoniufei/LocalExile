# LE-Trade 与 le-trade-bridge

## 身份与本地材料

- 上游：`https://github.com/Woofeddd/LE-Trade.git`，当前官方基线 0.4.11 `10d9977dfc84be8dce160897cebd67c199175090`。
- 用户 fork：`https://github.com/maoniufei/LE-Trade.git`（本地 remote 名 `fork`）；只向该 fork 的 `main` 和必要修复分支推送，不推 Woofeddd、不主动 PR/tag/release。
- 只读官方源码快照：`E:/LocalExile/Mods/localization-zh/upstream/LE-Trade-0.4.11`。它是适配输入，不手改。
- 本地化/审核 overlay：`E:/LocalExile/Mods/localization-zh/patches/le-trade-bridge`（构建由 localization-zh 的官方 `scripts/zh-mods.ps1` 管）。临时实现 worktree 已在修复交付后移除；后续需要改 Go/Node/Web/客户端时再从用户 fork 建隔离 worktree。

## 当前已交付修复

- 2026-12-26 `fix/market-restore-no-rewrite` 的 pause 时钟修复已 fast-forward 到用户 `fork/main` 与远端修复分支，tip `a425cbc246ef3035a1f4eb2db09e21901fd47f19`。上游 `origin` 未动。
- 修复内容：`MarketState.pausedMs` 保存累计停机；重启恢复库存不标脏、不全量 `INSERT OR REPLACE`，市场时钟与墙钟边界分清；旧 stock build 一次性迁移。详见 [le-trade-bridge 记录](../records/mod/le-trade-bridge.md) 的 15:23/15:34/16:06 条。
- 本机安装：`Mods/Binaries/le-trade-bridge` v0.4.11；关键 server bundle `server/le-trade-server.mjs` SHA-256 `56a853808dbc08fee26036b15e59fb57216e13b587a182c188c5edf2c620f32e`；worker 未随本轮改变。`settings.json` 是用户文件，升级不得覆盖。
- 最近实机确认：用户经 Waypoint 正常重启后可进游戏，LE.trade 搜索正常显示；只读健康检查 offers 55660、filling null、bridge ok。运行 PID 每次重启会变，不写入档案当常量。
- 唯一有效旧版回滚：安装器 `.replaced/22cb87cc005540a38094231812cda0b9/Binaries/le-trade-bridge`（升级前备份，另有 ledger）。若已发生首次 `pausedMs` 数据迁移又需回退旧代码，应使用用户此前备份的 DB，不能用旧代码直接读新状态。

## 更新注意

- 上游/本地代码改动会改变 LE.trade bundle 的 build key；该次启动可能触发一次有意库存重建，属预期。仅 LocalExile 核心或 DLL 变动不等同于 Node bundle 改变，不能混为一谈。
- 固定安装 ID/用户入口是 `le-trade-bridge`，不是仓库名。更新前先按强制流程核对用户 fork 与本地 overlay 是否一致，保留旧 zip/备份与用户 `data/mods/le-trade-bridge/{settings.json,*.db,server.log}`。
- 历史来源：官方 0.4.9→0.4.11/filthy0.2.0 拆分、PR #34 的冷启动/中文搜索/字体及之后本地化记录已归对应修复档；这里不重复。
