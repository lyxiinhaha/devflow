---
name: devflow-audit
description: DevFlow 审计日志查询。合并展示 audit-log.jsonl（hook 独立记录）和 progress.md [DECISION] 条目，输出阶段轨迹、文件操作统计、关键决策和被拦截操作。当用户说「审计日志」「查看操作记录」「devflow audit」或需要追溯 AI 操作历史时触发。
---

# devflow audit

读取命令文件并严格按其指令执行：

```
read_file .devflow/commands/audit.md
```

命令文件路径：`.devflow/commands/audit.md`

执行前先读取 `.devflow/workspace.json` 获取当前工作项状态。

> $ARGUMENTS 作为参数传入命令文件中的 $ARGUMENTS 占位符。
