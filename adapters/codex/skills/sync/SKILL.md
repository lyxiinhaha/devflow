---
name: devflow-sync
description: DevFlow 团队 AI 文件同步。将 devflow 插件包中的团队公共 skills/agents 同步到当前项目，创建软链接，维护 .gitignore。当用户说「同步 AI 文件」「devflow sync」「安装团队 skill」「更新 skill」时触发。
---

# devflow sync

读取命令文件并严格按其指令执行：

```
read_file .devflow/commands/sync.md
```

命令文件路径：`.devflow/commands/sync.md`

执行前先读取 `.devflow/workspace.json` 获取当前工作项状态。

> $ARGUMENTS 作为参数传入命令文件中的 $ARGUMENTS 占位符。
