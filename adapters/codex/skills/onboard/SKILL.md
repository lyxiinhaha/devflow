---
name: devflow-onboard
description: DevFlow 代码库入职导览。利用 CodeGraph 为新成员生成模块架构报告，关联 Meegle 近期工作项。当用户说「了解某某模块」「代码库入职」「devflow onboard」或新成员需要快速上手某个模块时触发。
---

# devflow onboard

读取命令文件并严格按其指令执行：

```
read_file .devflow/commands/onboard.md
```

命令文件路径：`.devflow/commands/onboard.md`

执行前先读取 `.devflow/workspace.json` 获取当前工作项状态。

> $ARGUMENTS 作为参数传入命令文件中的 $ARGUMENTS 占位符。
