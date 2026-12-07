---
name: devflow-analyze
description: DevFlow 需求分析阶段。支持两种模式：（1）Intake Mode 流式模式——由 devflow start 后自动进入，每段输入立即解析、即时追问、实时写入文档；（2）Finalize 模式——用户说「就这些了」或「devflow analyze」时触发，做最终一致性检查并生成完整 spec。当用户说「需求分析」「分析需求」「devflow analyze」「就这些了」时也可独立触发。
---

# devflow analyze

读取命令文件并严格按其指令执行：

```
read_file .devflow/commands/analyze.md
```

命令文件路径：`.devflow/commands/analyze.md`

执行前先读取 `.devflow/workspace.json` 获取当前工作项状态。

> $ARGUMENTS 作为参数传入命令文件中的 $ARGUMENTS 占位符。
