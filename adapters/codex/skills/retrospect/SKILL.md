---
name: devflow-retrospect
description: DevFlow 强制复盘节点。自动生成经验卡草稿，引导入库，知识库动态生长。当用户说「复盘」「经验沉淀」「devflow retrospect」，或由 devflow-fix / review / refactor 完成后自动触发。
---

# devflow retrospect

读取命令文件并严格按其指令执行：

```
read_file .devflow/commands/retrospect.md
```

命令文件路径：`.devflow/commands/retrospect.md`

执行前先读取 `.devflow/workspace.json` 获取当前工作项状态。

> $ARGUMENTS 作为参数传入命令文件中的 $ARGUMENTS 占位符。
