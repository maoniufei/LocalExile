# LocalExile 服务端与宿主仓库

## 身份

- 本地：`E:/LocalExile`，当前主工作树，官方 `main` 为基线。
- `origin`：`https://github.com/LocalExile/LocalExile.git`（官方上游，**不推**）。
- `fork`：`https://github.com/maoniufei/LocalExile.git`（用户仓库，**唯一默认推送目标**）。
- 附带 `origin` 的既有服务端/宿主二进制、Waypoint、`自行备份/`、`wp-src/`、`.lece-deployment.lock` 是本机运行/嵌套资产，不因在父仓显示 untracked 就当垃圾提交或删除。

## 分支与工作树状态（整理时）

- 本地 `main` 基线：`cb65496051c9b65a331479d50f30d3af6b6ff95a`，整理前与 `origin/main` 对齐。
- `fork/main` 整理前为旧远端 tip `8f64b370bc97`；旧 tip 是本地基线的祖先，落后786个上游提交。本轮文档整理把本地 `main` 的提交推送到用户 `fork/main` 仅作 fast-forward，不推 `origin`。 本轮手册提交 `a151308ba09106935077d3759f215317b3ecf6c1` 已推送并核对 `fork/main` 与本地一致；`origin/main` 未推送。
- 父仓根 `AGENTS.md` 是官方规则；本次只追加个人手册入口，不改变官方 Universal/subsystem rules。官方 `Agents/docs/` 正文不属于个人手册，不改写。

## 目录角色

- `Agents/docs/handbook/`：个人规则、流程、记录、档案唯一正式位置；其文档本身由本仓提交并推用户 fork。
- `src/` 等为服务端/宿主代码；`scripts/`、`logs/`、`data/` 为运维/运行资产。
- `Mods/`、`Client/` 是安装区/嵌套 mod 工作树，父仓 `.gitignore` 不跟踪；不要用父仓 stage。
- 其他本地 review/worktree（默认工作区 `worktrees/`、localization-zh `out/worktrees/`）是历史检查用；正式规则与记录已在本手册，不能再把旧 fix-log 副本当规范。

## 更新纪律

- 服务端 bug 先按 [project-rules.md](../project-rules.md) 查上游 PR，再本地修；涉及 PR 时遵守官方当前模板/检查。
- 本手册变更只做 `git add` 具体文档/规则文件，不用 `git add -A`；提交前核对 diff、未跟踪运行资产、remote URL；推送仅 `git push fork main` 并 `git ls-remote fork refs/heads/main` 核对。
