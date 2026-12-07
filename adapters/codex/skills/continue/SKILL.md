---
name: devflow-continue
description: DevFlow 进度恢复。新会话或 /clear 后读取 Context Checkpoint 快速恢复上下文，支持多工作项并行，展示所有活跃 worktree 状态。当用户说「恢复进度」「继续开发」「devflow continue」或打开新会话需要接续上次工作时触发。
---

# devflow continue

读取命令文件并严格按其指令执行：

```
read_file .devflow/commands/continue.md
```

命令文件路径：`.devflow/commands/continue.md`

执行前先读取 `.devflow/workspace.json` 获取当前工作项状态。

> $ARGUMENTS 作为参数传入命令文件中的 $ARGUMENTS 占位符。
