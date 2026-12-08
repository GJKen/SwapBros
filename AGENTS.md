# BroforceMods 维护分支

- 本目录是 `alexneargarder/BroforceMods` 多插件仓库的 fork，远端名称为 `GJKen/SwapBros`，以 `SwapBrosMultiplayer` 子模块接入 Broforce-Mods，许可证保留 GPL-3.0。
- 当前维护 `Swap Bros Mod/`、`Utility Mod/`、各自在 `Releases/` 中的发行材料及分支入口文档；按任务只修改对应插件，不顺带修改其它插件。仓库名称不限制为单一插件。
- 说明、构建与验收入口见 [README.multiplayer.md](README.multiplayer.md)。
- 本地控制器编号用于读取按键；联机玩家编号用于生成角色和保存运行中的选角状态。换人操作必须由玩家拥有端发起。
- 各插件的构建产物和编译工具归各自的 `bin/`，需要保留的任务证据归对应插件的 `materials/`；发行包归 `Releases/<插件名>/`，只提交任务要求的安装包，不单独提交构建 DLL。
- 部署前先关闭两端游戏并确认进程退出；保留原有键位和设置文件，不新增重复安装目录。
- 修复部署后等待用户手动验收；按反馈最小调整，再请用户验收。未得到明确通过前不得把 issue 标为完成。
- 文档与材料遵循 Broforce-Mods 根 `AGENTS.md` 的全项目约束：各插件的 `docs/` 只放长期指南；同级 `issues/` 平铺 `ISSUES-YYYY-MM-DD-问题描述.md` 和必要索引，不设归档或任务子目录；独立 PR 回执归对应插件的 `materials/publication/`，保留原有本地材料不推送的范围，不自动搬动历史文件。
- 验收通过后清理本任务临时文件、备份和运行时对象，保留必要的 issue 与验证记录。
