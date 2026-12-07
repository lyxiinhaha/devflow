---
name: devflow-fix
description: DevFlow Bug 修复专用流程。支持 Meegle issue 链接/ID/视图批量处理，三阶段 CodeGraph 分析，90 分评分门禁，最小修复原则，人工验证门禁，强制复盘。当用户说「修复 bug」「fix」「devflow fix」，或提供 project.feishu.cn 链接时触发。
---

# devflow fix

读取命令文件并严格按其指令执行：

```
read_file .devflow/commands/fix.md
```

命令文件路径：`.devflow/commands/fix.md`

执行前先读取 `.devflow/workspace.json` 获取当前工作项状态。

> $ARGUMENTS 作为参数传入命令文件中的 $ARGUMENTS 占位符。
