---
name: devflow-start
description: DevFlow 创建新工作项。支持 Feature / Bug / Tech 类型，初始化状态机，默认建立隔离 worktree，可选同步到 Meegle。当用户说「开始新需求」「创建工作项」「新建需求」「devflow start」或描述了一个新的功能/任务需要开始时触发。
---

# devflow start

读取命令文件并严格按其指令执行：

```
read_file .devflow/commands/start.md
```

命令文件路径：`.devflow/commands/start.md`

执行前先读取 `.devflow/workspace.json` 获取当前工作项状态。

> $ARGUMENTS 作为参数传入命令文件中的 $ARGUMENTS 占位符。
