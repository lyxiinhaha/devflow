---
name: devflow-refactor
description: DevFlow 代码重构专用流程。利用 CodeGraph 精确计算影响面，强制基线一致性验证，完成后触发复盘。当用户说「重构」「代码重构」「devflow refactor」或需要提取函数、移动模块、重命名接口等高风险改动时触发。
---

# devflow refactor

读取命令文件并严格按其指令执行：

```
read_file .devflow/commands/refactor.md
```

命令文件路径：`.devflow/commands/refactor.md`

执行前先读取 `.devflow/workspace.json` 获取当前工作项状态。

> $ARGUMENTS 作为参数传入命令文件中的 $ARGUMENTS 占位符。
