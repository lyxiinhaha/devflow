---
name: devflow-quality-gate
description: DevFlow 可选验收命令。在 code / fix / refactor / review 完成后，按 ub-mode 三阶段纪律执行量化质量门禁（CRAP / 结构重复 / 变异测试），并先按语言分档判定工具是否覆盖。当用户说「跑质量门禁」「devflow quality-gate」「验收一下这次改动」或 review 前需要数值化检查点时触发。
---

# devflow quality-gate

读取命令文件并严格按其指令执行：

```
read_file .devflow/commands/quality-gate.md
```

命令文件路径：`.devflow/commands/quality-gate.md`

执行前先读取 `.devflow/workspace.json` 获取当前工作项状态。

> $ARGUMENTS 作为参数传入命令文件中的 $ARGUMENTS 占位符。
