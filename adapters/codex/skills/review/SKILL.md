---
name: devflow-review
description: DevFlow 代码审查阶段。优先委托项目配置的专项 review skill（由 devflow init 配置，写入 workspace.json.reviewSkills），找不到时使用通用四维度审查。两条路径均在末尾执行 2C 通用后置精简度审查（Ponytail Lean Pass），可通过 workspace.json ponytailLean:false 或 skill.meta.md disables:[ponytail-lean] 关闭。验证 CodeGraph 影响面一致性，可更新 Meegle 工作项状态。当用户说「代码审查」「review」「devflow review」或编码完成后需要审查代码质量时触发。
---

# devflow review

读取命令文件并严格按其指令执行：

```
read_file .devflow/commands/review.md
```

命令文件路径：`.devflow/commands/review.md`

执行前先读取 `.devflow/workspace.json` 获取当前工作项状态。

> $ARGUMENTS 作为参数传入命令文件中的 $ARGUMENTS 占位符。
