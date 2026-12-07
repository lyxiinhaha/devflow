---
name: devflow-dashboard
description: DevFlow 全局进度看板。展示项目级进度总览、活跃工作项风险状态、风险汇总和待办看板，支持推送飞书群消息或更新飞书多维表格。当用户说「全局看板」「项目进度」「devflow dashboard」时触发。
---

# devflow dashboard

读取命令文件并严格按其指令执行：

```
read_file .devflow/commands/dashboard.md
```

命令文件路径：`.devflow/commands/dashboard.md`

执行前先读取 `.devflow/workspace.json` 获取当前工作项状态。

> $ARGUMENTS 作为参数传入命令文件中的 $ARGUMENTS 占位符。
