---
name: devflow-init
description: DevFlow 工作区初始化。检查并配置 CodeGraph 与 Meegle，自动检测技术栈（Android/iOS/KMP/Vue/React/Spring Boot/Go/Node.js 等任意栈），生成技术栈画像文档，建立 .devflow/ 目录结构，确认安全分级。当用户说「初始化 devflow」「devflow init」「初始化工作流」或在新项目首次使用 DevFlow 时触发。
---

# devflow init

读取命令文件并严格按其指令执行：

```
read_file .devflow/commands/init.md
```

命令文件路径：`.devflow/commands/init.md`

执行前先读取 `.devflow/workspace.json` 获取当前工作项状态。

> $ARGUMENTS 作为参数传入命令文件中的 $ARGUMENTS 占位符。
