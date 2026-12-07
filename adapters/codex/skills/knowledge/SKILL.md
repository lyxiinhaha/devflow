---
name: devflow-knowledge
description: DevFlow 团队知识库管理。支持 Bug 经验卡查询、添加和健康检查。当用户说「查询知识库」「沉淀经验」「知识库」「devflow knowledge」或想查找历史 bug 经验时触发。
---

# devflow knowledge

读取命令文件并严格按其指令执行：

```
read_file .devflow/commands/knowledge.md
```

命令文件路径：`.devflow/commands/knowledge.md`

执行前先读取 `.devflow/workspace.json` 获取当前工作项状态。

> $ARGUMENTS 作为参数传入命令文件中的 $ARGUMENTS 占位符。
