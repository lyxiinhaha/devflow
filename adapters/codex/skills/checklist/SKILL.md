---
name: devflow-checklist
description: DevFlow 生成真机验收清单。基于当前工作项的需求文档和技术方案，生成结构化的真机测试清单，包含进入路径、前提条件、Mock 数据、逐条检查点和回归验证表。当用户说「验收清单」「测试清单」「QA checklist」「devflow checklist」或需要为本次改动生成测试用例时触发。
---

# devflow checklist

读取命令文件并严格按其指令执行：

```
read_file .devflow/commands/checklist.md
```

命令文件路径：`.devflow/commands/checklist.md`

执行前先读取 `.devflow/workspace.json` 获取当前工作项状态。

> $ARGUMENTS 作为参数传入命令文件中的 $ARGUMENTS 占位符。
