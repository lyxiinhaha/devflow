# Changelog

## Unreleased — 2026-11-10

### `devflow design` 单一设计文档 + 方案设计 Checklist

- **合并双文档**：删除 `spec/tech-design-doc.md` 的生成步骤，内部设计依据与对外评审材料合并为唯一 `spec/design.md`；平台专项从独立文件（`design_ios/android/kmp.md`）改为第 5 章子节。消除同源内容口径漂移，并修正 `designing` 状态守卫只允许写 `spec/design.md` 的既有冲突。
- **合并后模板 17 章**（含 2.5 工程映射）：保留爆炸半径、Bug 经验约束、回滚等内部信息，以及真实接口签名、三分支时序图、文件清单、多语言 Key、埋点、异常处理、验收清单等评审信息；三份 `design.tpl.md` 骨架统一。
- **新增独立规则文件** `plugins/devflow/references/design-checklist.md`：6 条 ub-mode 第一阶段设计子集（数据形状 / 非法状态 / 边界校验+纯函数 / 幂等 / 共享状态 / 第一性原理），含判定细则、三态输出格式与判定纪律。`design` 新增 Step 8 自检，结果写入第 17 章，✗ 未闭环不得冻结。
- **配置修正**：两份 `devflow.json` 的 `requiredSections` 章节名由 `CodeGraph爆炸半径评估` 统一为带空格的 `CodeGraph 爆炸半径评估`，与文档及 `review` 命令一致。
- **引用同步**：`checklist.md`、`docs/使用说明.md`、`docs/tech-sharing-devflow-workflow.md`、`commands/README.md` 移除旧双文档与平台独立文件的描述。

## v3.8.0 — 2026-08-25

### 知识蒸馏：从经验卡到项目规则

本版本完成知识体系的第三层——**项目级规则（project-rules.md）**，将原本「被动召回」的知识库升级为三层架构：

```
Layer 1 — 项目规则（始终生效，plan/code/review 自动注入）
Layer 2 — 经验卡（模块匹配时召回，distilled 后默认跳过）
Layer 3 — Bug 修复清单（历史案例，按需查询）
```

#### `devflow knowledge distill` — 新增蒸馏子命令

- 将积累到阈值的同类经验卡提炼为项目级规则，写入 `.devflow/config/templates/knowledge/project-rules.md`
- 阈值可配置：`devflow.json` 新增 `knowledge.distillThreshold`（默认 3）
- 三步安全机制：阈值检查 → 规则冲突检查（避免重复创建已有规则）→ AI 起草草稿等待用户确认
- 参与蒸馏的经验卡自动标记 `distilled=true`，`devflow plan` 阶段不再重复召回（规则已覆盖）
- 支持 `--force` 跳过阈值检查强制蒸馏

#### `devflow knowledge check` 新增蒸馏建议面板

- 质量信号面板末尾新增两节：
  - **蒸馏建议**：同 tag 未蒸馏卡 ≥ threshold 时提示并给出命令
  - **规则失效预警**：已有规则建立后出现同类新卡时告警，提示复查规则是否需要加强
- 规则失效次数通过 `knowledge-usage.jsonl` 中 `action="rule_violated"` 事件统计

#### `devflow retrospect` 步骤 4.5 规则修订检测

- 写入新经验卡前，自动检测其 tags 是否命中 `project-rules.md` 中已有规则
- 命中时提供三选项：个例（照常入库 + 记录 rule_violated）/ 修订规则 / 放弃入库
- 未配置 project-rules.md 时完全静默，不影响现有流程

#### `devflow plan` / `code` / `review` 统一注入步骤 0.5

- 三个命令执行前自动读取 `project-rules.md`，以「── 项目规则（始终生效）──」区块置顶输出
- 文件不存在时静默跳过，零副作用

#### 数据结构变更（向后兼容）

- `bug-experience-cards.csv` 表头新增 `distilled`、`rule_ref` 两列
- 旧行读取时缺失列视为空值，现有项目无感知
- `knowledge-usage.jsonl` 新增 `rule_distilled` 和 `rule_violated` 两种 action 类型
- `plugins/devflow/assets/templates/knowledge/project-rules.tpl.md` 新增初始化模板

---

## v3.7.0 — 2026-08-20

### 易用性增强

本版本为 DevFlow 新增面向新用户的完整入门路径，将「不知道从哪里开始」的问题从根本上解决。

#### `devflow doctor` — 环境诊断命令

- 新增 `devflow doctor`：一键检查 DevFlow 运行环境，输出两级问题清单
  - 🔴 **必须修复**（5 项）：workspace.json 完整性、CodeGraph 安装、knowledge 模板文件
  - 🟡 **建议修复**（5 项）：Hook 脚本/注册、Meegle 授权、YApi 可达性、CodeGraph 索引新鲜度
- 支持 `--fix` 模式：展示修复命令列表，用户确认后逐项自动执行
- 支持 `--quick` 模式：仅检查 🔴 必须修复项，快速诊断
- 无前置依赖，即使 DevFlow 未初始化也可运行

#### `devflow tour` — 新手向导命令

- 新增 `devflow tour`：5 步向导带用户用真实需求走完 start → analyze → design 三个关键阶段
  - 步骤 0：环境预检（调用 `devflow doctor --quick`）
  - 步骤 1：选择自己的需求或示例需求
  - 步骤 2-4：依次执行 start / analyze / design，与独立命令逻辑完全一致
  - 步骤 5：完成引导 + 下一步操作提示
- 支持 `--skip` 跳过环境预检
- Ctrl+C 退出后工作项保留，可用 `devflow continue` 恢复

#### `devflow start` 新用户感知

- 首次创建工作项时（work-items 目录为空 + tourPromptCount < 3），自动弹出引导提示
- 提供「继续创建 / 先运行 devflow tour」两个选项，5 秒超时自动选 1（不打扰老用户）
- 计数达 3 次后永不再提示，避免骚扰

#### README 快速上手

- 「快速开始」章节顶部新增「⚡ 3 行命令上手」框：install → doctor → tour，最短路径明确

---

## v3.6.0 — 2026-08-20

### 知识自进化机制

本版本为知识库引入**完整的可观测性闭环**，从「只有入库」升级为「入库 → 使用统计 → 效果反馈 → 质量整理」的完整链路。

#### 使用日志

- 新增 `knowledge-usage.jsonl` 追加日志：每次 `devflow plan` 或 `devflow fix` 召回经验卡时，自动向此文件追加一条记录（card_id / work_item / recalled_by / outcome / 时间戳），追加写入，禁止修改历史行

#### AI 自动效果推断

- `devflow retrospect` 新增步骤 0：静默读取本次工作项的 `progress.md [WRITE]` 条目和召回记录，自动推断每张卡的 outcome（applied / irrelevant / partial / unknown），批量回写日志；整个步骤完全静默，不打扰用户

#### knowledge check 质量信号面板

- `devflow knowledge check` 在原有字段完整性检查之后，新增质量信号面板：
  - **高价值卡**：召回 ≥ 3 次 且 有效率 ≥ 60%
  - **待观察卡**：召回 ≥ 1 次 但 有效率 < 30%
  - **沉睡卡**：从未召回或 90 天内无召回
  - 整体有效率统计（unknown 不计入分母）

#### knowledge prune — 交互式清理

- 新增 `devflow knowledge prune`：按低效卡（召回≥2次 applied率=0%）/ 沉睡卡（90天无召回）/ 未验证卡（创建超60天从未召回）三类生成候选列表，逐张等待用户确认，支持删除 / 保留 / 更新后保留 / 归档四种处置

#### knowledge dedupe — 批量去重合并

- 新增 `devflow knowledge dedupe`：扫描所有非归档卡片，两两比较三维相似度（标题 > 60% / root_cause+module 双命中 / anti_patterns > 50%），逐组展示候选，AI 起草合并版本，用户确认后覆写小 ID 卡、删除大 ID 卡、历史使用记录自动迁移

#### 写入时三维增强去重

- `devflow retrospect` 步骤 4 去重从「关键词重叠 > 70%」升级为三维检测（同上），发现相似卡时提供合并 / 独立新增 / 放弃草稿三选项，选择合并时 AI 按完整字段规则起草合并卡

---

## v3.5.0 — 2026-08-19

### 工程化鲁棒性增强

本版本为 DevFlow 引入**双层工程化保障**，将"AI 自述"升级为"独立机械记录 + AI 语义补充"的组合，覆盖审计、状态约束、断点回滚三个维度。

#### 独立审计日志

- 新增 `devflow-audit.sh`（PostToolUse hook）：由 Claude Code 宿主进程独立执行，每次 AI 工具调用后将工具名、文件路径、时间戳追加到 `.devflow/audit-log.jsonl`，完全不依赖 AI 自述
- 新增 `devflow audit` 子命令：合并 `audit-log.jsonl`（hook 独立记录）和 `progress.md [DECISION]` 条目，输出阶段轨迹、文件操作统计、关键决策和被拦截操作；支持 `--tail 25 / --blocked / --decisions / {workItemId}` 四种过滤模式
- 非 Claude Code 平台（Cursor / Codex / OpenCode）自动降级为软约束模式，`devflow audit` 仍可用，但数据来源仅限 `progress.md`

#### 状态机硬拦截

- 新增 `devflow-state-guard.sh`（PreToolUse hook）：在 AI 写入文件前校验 `meta.json.status`，非法跃迁由宿主进程直接拦截（exit 1），同时向 `audit-log.jsonl` 写入拦截事件
- 状态-文件映射：`analyzing → requirement.md`、`designing → design.md`、`planning → tasks.md`、`coding → progress.md/tasks.md`、`reviewing → review.md`
- Bug 类型工作项（`type=bug`）自动跳过 spec 文件拦截，维持 Bug 修复简化流程不变

#### 断点 Checkpoint 与回滚

- `devflow-state-guard.sh` 在每次合法写入前自动将 `meta.json` 快照到 `checkpoints/meta-{时间戳}.json`，保留最近 10 份，零 token 消耗
- `devflow continue` 增强步骤 4：读取 `progress.md` 最后 25 条结构化条目（每条以 `[TAG]` 起始行为单元）检测中断，发现异常时展示三选项：继续当前状态 / 回滚到 checkpoint / 查看 audit 日志

#### 结构化执行日志规范

- 更新 `progress.md` 模板，新增文件头 `STATE_MACHINE` 注释、ISO 8601 UTC 时间戳规范、`[READ]` 粒度说明、`[TRANSITION]` 依据说明
- 全部 8 个执行命令（analyze / design / estimate / plan / code / review / retrospect / fix）统一新增「状态验证」和「执行日志规范」两个标准区块，前者扩展前置条件的错误格式，后者规范各命令的日志追加行为
- `devflow init` 新增步骤 6.5：平台检测（优先级：`CLAUDE_CODE` 环境变量 → `workspace.json.platform`），Claude Code 平台自动安装 hook 脚本并更新 `.claude/settings.json`

---

## v3.3.0 — 2026-08-12

### 开源清洁化

- 去除所有内部品牌信息，仓库完全对外开放
- YApi 域名、专项 Skill 名称等环境配置移入 `.devflow/workspace.json`（已 gitignore），仓库保持干净

### `devflow init` 新增外部集成配置

初始化时可选填写外部服务地址，写入本地 `workspace.json`，不提交仓库：

- **YApi 域名**（`integrations.yapiHost`）：analyze / design 命令自动读取，未配置时跳过 YApi 步骤
- **验收清单 Skill 名**（`checklistSkill`）：checklist 命令优先使用，未配置时降级通用规范

### Worktree 并行开发

`devflow code` 默认在独立 worktree 中执行，支持多需求并行开发：

```bash
devflow code              # 默认，自动创建 worktree
devflow code noworktree   # 在当前工作区直接编码
```

`workspace.json` 升级为多工作项并行结构（`focus` + `activeWorkItems`），`devflow switch` / `continue` / `list` 全部感知并行状态。

### `devflow checklist` — 真机验收清单

基于需求文档和设计文档生成可直接交付测试的结构化清单，包含进入路径、Mock 接口表格、逐条 AC 检查点和回归验证表。

### `devflow review` 委托专项 skill

优先读取 `workspace.json.reviewSkills` 中配置的专项 review skill，按 diff 特征自动匹配；无匹配时降级通用四维度审查，CRITICAL 阻断合并。审查通过后支持直接合并或提 MR/PR。

### 多工程 / 多仓库支持

`devflow init` 自动识别项目结构并生成对应 CodeGraph 索引策略：

| 项目类型 | 索引策略 |
|---------|---------|
| Android / KMP 壳工程 + submodules | 单根索引 |
| iOS CocoaPods 含本地 path Pod | 多根索引 |
| 完全独立多仓库 | 多根索引 |
| 单仓库 | 单根索引 |

新增 `devflow-cg` 脚本处理多根路由，CodeGraph 调用不再占用 LLM 推理资源。

### `devflow quick` 三路径自动判断

根据 CodeGraph 影响符号数自动选择执行路径：

| 路径 | 触发条件 | 典型场景 |
|------|---------|---------|
| 极简 | 影响 ≤ 3 个符号 | 文案修改、配置项调整 |
| 快速 | 影响 4–10 个符号，无新增接口 | 小 UI 改动 |
| 完整 | 影响 > 10 个符号，或需新增接口 | 架构变更、新功能 |
