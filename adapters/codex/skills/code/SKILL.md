---
name: devflow-code
description: DevFlow 编码执行阶段。默认在独立 worktree 中编码（隔离改动，review 后直接提 MR），传入 noworktree 参数跳过。包含 CodeGraph 主动预警、前置检查门禁、L0 安全限制。当用户说「开始编码」「执行编码」「devflow code」或需要按任务清单实现代码时触发。
---

# devflow code

读取命令文件并严格按其指令执行：

```
read_file .devflow/commands/code.md
```

命令文件路径：`.devflow/commands/code.md`

执行前先读取 `.devflow/workspace.json` 获取当前工作项状态。

> $ARGUMENTS 作为参数传入命令文件中的 $ARGUMENTS 占位符。
