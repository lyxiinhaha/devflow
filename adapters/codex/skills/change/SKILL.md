---
name: devflow-change
description: DevFlow 需求变更处理。状态机强制回退，重新执行 CodeGraph 爆炸半径评估，可选更新 Meegle 工作项。当用户说「需求变更」「修改需求」「devflow change」或开发中途收到新的需求调整时触发。
---

# devflow change

读取命令文件并严格按其指令执行：

```
read_file .devflow/commands/change.md
```

命令文件路径：`.devflow/commands/change.md`

执行前先读取 `.devflow/workspace.json` 获取当前工作项状态。

> $ARGUMENTS 作为参数传入命令文件中的 $ARGUMENTS 占位符。
