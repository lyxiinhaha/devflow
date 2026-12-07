---
name: devflow-quick
description: DevFlow 快速需求。把需求描述直接作为输入，根据复杂度自动判断路径：极简改动（1-2个文件）直接编码，小需求跳过 design/plan 直接编码，复杂需求走完整流程。当用户说「devflow quick」「快速需求」「快速开始」或直接跟着需求描述时触发。
---

# devflow quick

读取命令文件并严格按其指令执行：

```
read_file .devflow/commands/quick.md
```

命令文件路径：`.devflow/commands/quick.md`

执行前先读取 `.devflow/workspace.json` 获取当前工作项状态。

> $ARGUMENTS 作为参数传入命令文件中的 $ARGUMENTS 占位符。
