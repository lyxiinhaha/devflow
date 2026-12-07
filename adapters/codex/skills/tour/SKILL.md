---
name: devflow-tour
description: DevFlow 向导命令。带新用户用真实需求走完 start → analyze → design 三个关键阶段，每步都有说明。当用户说「新手向导」「导览」「devflow tour」或首次使用 DevFlow 时触发。
---

# devflow tour

读取命令文件并严格按其指令执行：

```
read_file .devflow/commands/tour.md
```

命令文件路径：`.devflow/commands/tour.md`

执行前先读取 `.devflow/workspace.json` 获取当前工作项状态。

> $ARGUMENTS 作为参数传入命令文件中的 $ARGUMENTS 占位符。
