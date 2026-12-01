# S 工程

S 是以武器与配件构筑为核心的第一人称 Roguelite。主线为 `Su092/Project-S` 的 `main`。用 Unity 6000.6.4f1 打开 `<GAME:S>`，枢纽的 `Project/S/unity` 联接也指向该工程。

## 运行入口

构建首先加载 `Assets/_Game/Res/Scene/Arena/Arena_Scene_StartMenu.unity`，选择「开始游戏」进入 `Arena_Scene_Map01.unity`。在编辑器中直接运行 Map01 也可开局。操作、地图规则和资源说明见[工程 README](unity/README.md)。

## 目录

| 内容 | 工程相对路径 |
|---|---|
| 游戏逻辑、表现、编辑器工具 | `Assets/_Game/Scripts/` |
| 正式资源和场景 | `Assets/_Game/Res/` |
| Blender 源场景、参考图与生成记录 | `workspace/root/`、`workspace/refs/` |
| 原料、预处理文件与历史验证素材 | `workspace/_Inbox/` |
| 最终截图与动作预览 | `workspace/Shots/` |
| 验证工具 | `workspace/tools/` |
| 本机构建、验证日志与临时文件 | `workspace/Builds/`、`workspace/Logs/`、`workspace/Temp/` |

项目规格和任务文档在本枢纽的 `docs/`、`breakdown/`。当前工程提交及验证结果见[当前快照](memory/CURRENT.md)，验证命令见[工程流程](control/workflow.md)。
