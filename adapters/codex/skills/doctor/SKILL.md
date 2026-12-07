---
name: devflow-doctor
description: DevFlow 环境诊断。检查 DevFlow 运行所需的环境完整性和连通性，输出两级问题清单（🔴 必须修复 / 🟡 建议修复），每项附带修复命令。当用户说「检查环境」「环境诊断」「devflow doctor」或遇到 DevFlow 无法正常使用时触发。
---

# devflow doctor

读取命令文件并严格按其指令执行：

```
read_file .devflow/commands/doctor.md
```

命令文件路径：`.devflow/commands/doctor.md`

执行前先读取 `.devflow/workspace.json` 获取当前工作项状态。

> $ARGUMENTS 作为参数传入命令文件中的 $ARGUMENTS 占位符。
