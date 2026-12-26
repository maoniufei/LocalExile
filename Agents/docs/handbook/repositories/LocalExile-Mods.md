# LocalExile-Mods（用户 fork 与 necropolis）

- 本地仓库：`E:/LocalExile/Mods/LocalExile-Mods`（嵌套独立 Git，位于父仓 ignored `Mods/` 下）。
- `origin`：`LocalExile/LocalExile-Mods` 官方上游（不推）；`fork`：`maoniufei/LocalExile-Mods` 用户仓库。
- 整理时分支：`zh-cn/necropolis`，上游跟踪 `fork/zh-cn/necropolis`，工作树 clean；HEAD `e9201cccb4fd677bd577eeb022a3f5b0b60f5af3`（`Revert "perf(necropolis): log slow bridge envelopes and preview time"`）。
- 用途：保留用户对官方 Mods 的个性化/necropolis 本地修复源码，不是 localization-zh 的通用构建输出，不因名字像而删除。
- 本机安装 `necropolis` 1.2.15（服务端与客户端目录一致）；本地化/中文 IME 修复详情见 [necropolis 记录](../records/mod/necropolis.md)。
- 提交/清理时只在该嵌套仓内操作自己的分支；不要把嵌套仓文件 stage 到父 LocalExile；不要 push origin。
