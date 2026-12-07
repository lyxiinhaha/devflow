---
name: devflow-metrics
description: DevFlow 效能度量报告。统计需求交付周期、缺陷率、AI 代码贡献比、评审通过率等核心指标，量化工具价值。当用户说「效能报告」「效能指标」「devflow metrics」时触发。
---

# devflow metrics

读取命令文件并严格按其指令执行：

```
read_file .devflow/commands/metrics.md
```

命令文件路径：`.devflow/commands/metrics.md`

执行前先读取 `.devflow/workspace.json` 获取当前工作项状态。

> $ARGUMENTS 作为参数传入命令文件中的 $ARGUMENTS 占位符。
