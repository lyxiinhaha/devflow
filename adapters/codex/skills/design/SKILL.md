---
name: devflow-design
description: DevFlow 技术设计阶段。读取 spec/requirement.md（含 Figma/接口数据），通过 CodeGraph 计算爆炸半径，召回 Bug 经验转化为设计约束，边设计边追问技术决策，生成唯一的技术设计文档 spec/design.md（内部依据与对外评审合一），执行 6 条方案设计 Checklist 自检后冻结。当用户说「技术设计」「开始设计」「devflow design」时触发。
---

# devflow design

读取命令文件并严格按其指令执行：

```
read_file .devflow/commands/design.md
```

命令文件路径：`.devflow/commands/design.md`

执行前先读取 `.devflow/workspace.json` 获取当前工作项状态。

> $ARGUMENTS 作为参数传入命令文件中的 $ARGUMENTS 占位符。
