---
name: devflow-plan
description: DevFlow 任务拆解阶段。将技术设计拆解为原子任务，标注高风险操作，召回 Bug 经验，可同步到 Meegle 子任务。当用户说「任务拆解」「拆解任务」「devflow plan」或需要把设计方案转化为执行清单时触发。
---

# devflow plan

读取命令文件并严格按其指令执行：

```
read_file .devflow/commands/plan.md
```

命令文件路径：`.devflow/commands/plan.md`

执行前先读取 `.devflow/workspace.json` 获取当前工作项状态。

> $ARGUMENTS 作为参数传入命令文件中的 $ARGUMENTS 占位符。
