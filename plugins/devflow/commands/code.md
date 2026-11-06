---
name: devflow-code
description: DevFlow 编码执行阶段。默认在独立 worktree 中编码（隔离改动，review 后直接提 MR），传入 noworktree 参数跳过。包含 CodeGraph 主动预警、前置检查门禁、L0 安全限制。当用户说「开始编码」「执行编码」「devflow code」或需要按任务清单实现代码时触发。
---

# devflow code — 执行编码

**用途：** 依据已冻结的设计文档和任务清单逐项编码，包含 CodeGraph 主动预警、前置检查门禁、质量门禁，完成后可更新 Meegle 状态。

---

## 前置条件

- `spec/design.md` 存在且已冻结。
- `tasks.md` 存在且含未完成任务 `- [ ]`。
- `workspace.json` 存在且状态 active。
- `meta.json` 状态为 `planning` / `estimating`（合法前驱）。

不满足时输出：
```
✗ 缺少任务清单或所有任务已完成。
  请先执行 devflow plan 进行任务拆解。
```

---

## ⚠️ 编码禁令（Coding Prohibitions）

1. **❌ 禁止越界修改**：不得修改当前任务范围外的文件，即使发现"顺手"的改进机会。
2. **❌ 禁止修改设计文档**：编码阶段不得修改 `spec/design.md` 或 `spec/api.md`；发现设计问题必须停止编码，触发 `devflow change`。
3. **❌ 禁止未批准的重构**：不得重构任务中未明确指定的代码。
4. **❌ 禁止盲目执行**：任务描述有歧义时，必须停下来询问用户，不得自行假设继续。
5. **❌ L0 模块**：标注 `🔒 [人工审查必须]` 的任务，只提供代码建议片段，禁止直接写入文件。
6. **❌ 禁止过度设计**：非任务要求的抽象封装、可配置项、预留扩展字段、"顺手"引入的新依赖，一律不写；具体判定见步骤 5-b 的 YAGNI 门禁。**例外（不受此条约束）**：信任边界校验、输入验证、数据丢失防护、安全相关逻辑、无障碍性（a11y）——按任务/设计文档要求完整实现，不因"精简"而省略。

---

## 执行步骤

### 0.5 项目规则加载（静默前置）

读取 `.devflow/config/templates/knowledge/project-rules.md`：
- 文件不存在或内容为空：静默跳过，不输出任何提示，不影响后续步骤
- 文件存在且非空：在本命令上下文中置顶输出：

  ```
  ── 项目规则（始终生效）──────────────────────────────
  {project-rules.md 全文}
  ─────────────────────────────────────────────────
  ```

---

### 1. Worktree 检查

**默认行为：在独立 worktree 中编码。** 传入 `noworktree` 参数时跳过。

```
devflow code              ← 默认，确保在 worktree 中编码
devflow code noworktree   ← 跳过 worktree，在当前工作区直接编码
```

**检查流程（优先复用 start 阶段已创建的 worktree）：**

1. 读取 `meta.json.worktree`，若已有 worktree 路径且目录存在 → **直接复用，跳过创建步骤**，输出：
   ```
   ✅ 使用已有 worktree：{路径}（分支 {branch}）
   ```
2. 若 `meta.json.worktree` 为空或目录不存在（`devflow start noworktree` 的工作项）→ 按以下流程新建：

```bash
# 检查 worktree 目录（优先级：.worktrees/ > worktrees/ > 使用 .worktrees/）
ls -d .worktrees 2>/dev/null || ls -d worktrees 2>/dev/null

# 确认目录在 .gitignore 中（不在则先添加并 commit）
git check-ignore -q .worktrees

# 创建 worktree
git worktree add .worktrees/{slug} -b feature/{YYYYMMDD}-{slug}

# 自动初始化 worktree 环境（软链本地文件、iOS 执行 pod install）
bash .devflow/tools/worktree-setup.sh .worktrees/{slug}
```

脚本自动处理：
- **Android**：软链 `local.properties`（SDK 路径）到 worktree，`gradlew` 直接可用
- **iOS**：检查 path Pod 路径，执行 `pod install`，worktree 可直接 Xcode 打开运行

Worktree 路径写入 `meta.json`，同时注册到 `workspace.json.activeWorkItems`：
```json
{
  "focus": "{YYYYMMDD}-{slug}",
  "activeWorkItems": [
    {
      "id": "{YYYYMMDD}-{slug}",
      "title": "{title}",
      "status": "coding",
      "worktree": ".worktrees/{slug}",
      "branch": "feature/{YYYYMMDD}-{slug}",
      "startedAt": "{ISO时间戳}"
    }
  ]
}
```

已有其他活跃工作项时，追加到 `activeWorkItems` 数组，不覆盖。

---

### 1.5 风险扫描（主动预警）

读取并执行 `.devflow/tools/devflow-risk-scanner.md` 中的逻辑，针对当前工作项完成三类扫描：延期风险、高风险变更、依赖阻塞。

有风险时输出警告块（见 devflow-risk-scanner 输出格式规范），无风险时静默，不影响后续编码步骤。

### 2. 执行范围确认

读取 `tasks.md`，展示未完成任务摘要，询问用户本次执行范围（除非用户已明确指定）：

```
当前还有以下未完成任务：
1. [T001] {任务标题}
2. [T002] {任务标题}

请选择本次执行范围：
1. 只完成第一个未完成任务
2. 完成所有未完成任务（遇到阻塞性问题才停止）
3. 执行到指定编号任务（请回复任务编号）
```

### 3. Context Checkpoint 恢复

从 `progress.md` 读取 Checkpoint，防止长会话遗忘关键约束。

**上下文与重试止损（硬性，10-29 事故：两会话超限重试白烧 166M 输入 tok ≈ $700）：**
- 输出 = 0 的请求失败 = 上下文超限被网关静默失败（桥接网关实测 73 万+ tok 即触发），**重试 2 次仍零输出必须停**，改走 `/compact` 或建议开新会话，禁止继续自动重试。
- 上下文 >600K 后：文件先 Grep 定位再读片段、不整段贴日志。
- Checkpoint 状态全在 `progress.md`，任务收尾即建议新会话续跑，恢复成本仅 3–5K。

### 4. CodeGraph 主动预警

```bash
bash .devflow/tools/devflow-cg.sh status   # 检查索引新鲜度，pod update / submodule 更新后自动提示重建
```

若编码期间检测到其他分支/协作者引入了对当前修改符号的新调用，**必须主动提示用户重新评估影响面**，不得静默继续。

### 5. 任务执行循环

对每个待执行任务：

**a) L0 安全检查**
标注 `🔒 [人工审查必须]` → 仅提供代码片段建议，禁止写入文件。

**b) YAGNI 门禁 + CodeGraph 现有实现探查（复用优先）**

编码前先查，**禁止在未探查的情况下直接新建类/方法**，且**禁止跳过分级直接写"最小实现"**。按顺序逐级检查，命中即停：

| 级别 | 检查问题 | 命中即 |
|---|---|---|
| 1 | 这个能力任务/设计文档里真的要求了吗？ | 未要求 → 不写，标记跳过并说明理由 |
| 2 | CodeGraph 探查后，代码库里已有实现？ | 有 → 直接复用或改造复用，不重写 |
| 3 | 语言标准库/框架自带能做？ | 能 → 用标准库/框架能力 |
| 4 | 平台原生特性能做（如浏览器 `<input type="date">`）？ | 能 → 用原生特性 |
| 5 | 已安装的依赖能做？ | 能 → 用现有依赖，不新增包 |
| 6 | 一行代码能搞定？ | 能 → 写一行 |
| 7 | 以上都不满足 | 写任务真正需要的最小实现，不多加抽象/配置项/预留字段 |

**该门禁在理解任务和设计文档之后运行，不能取代理解过程**——先读懂改动涉及的调用链，再决定停在哪一级。信任边界校验、数据丢失防护、安全、无障碍性相关代码不受此门禁约束（见编码禁令第 6 条例外）。

第 2 级的 CodeGraph 探查方式：从任务的 `Description` 和 `Files` 中提取关键词（类名、方法名、功能动词、业务实体），执行：
```bash
bash .devflow/tools/devflow-cg.sh explore "<关键词 空格分隔>"
# 或 MCP 工具
codegraph_explore("<关键词 空格分隔>")
```

按结果决定实现策略：

| 探查结果 | 策略 |
|---------|------|
| 找到完全匹配的现有实现 | **直接复用**，在任务描述中记录复用的类/方法路径 |
| 找到部分匹配（逻辑相似但不完全一致） | **改造复用**，说明改造点，不重复造轮子 |
| 未找到相关实现 | 继续第 3-7 级检查，仍无法满足才**新建**，在 `spec/design.md` 指定的架构层级内创建 |

门禁结论写入任务完成记录（`progress.md`）：
```
[T001] 已完成
  YAGNI 门禁：命中第 {N} 级（{一句话说明}）
  复用策略：{直接复用 XxxRepository.fetchData() | 改造 XxxManager | 新建 YyyComponent}
  文件：{实际修改的文件路径}
```

**共享模块冲突检查（`sharedWith` 不为空时执行）：**

读取当前工作项 `workspace.json` 的 `sharedWith` 字段，若不为空：
- 读取 `sharedWith` 列表中每个工作项的 `tasks.md` 的 `Files` 字段
- 若当前任务的 `Files` 与其有交集，输出冲突预警：

```
⚠️ 共享模块冲突预警
   文件 {X} 同时被工作项 {Y}（任务 {TZ}）引用。
   建议先确认双方修改方向，避免后续 merge 冲突。
   是否继续？[y/n]
```

`sharedWith` 为空时完全静默，跳过此步骤。
标注 `⚠️ [CodeGraph 前置检查]` → 必须执行：
```bash
bash .devflow/tools/devflow-cg.sh explore <涉及符号>
bash .devflow/tools/devflow-cg.sh impact  <涉及符号>
```
- HIGH / CRITICAL → **强制暂停**，等待用户确认后才能继续
- 用户拒绝确认 → 标记任务为「等待确认」，跳过该任务

**d) Figma 节点重新读取（UI 实现任务必须执行）**

若当前任务涉及 UI 实现（View / 布局 / 样式 / 组件），在写任何 UI 代码前：

1. 读取 `spec/design.md` 顶部的「Figma 节点索引」表，找到当前任务对应的 node-id
2. 用 **Figma Desktop MCP** 重新读取（**不能依赖 analyze/design 阶段的记忆**）：
   ```
   mcp__figma-desktop__get_design_context({nodeId})   # 获取最新样式规格
   mcp__figma-desktop__get_screenshot({nodeId})        # 用于目视确认
   ```
3. 基于**读取结果**写代码，重点：
   - 颜色：使用 DT token 名称，**禁止 hardcode hex**
   - 字号 / 字重 / 行高 / 圆角 / 间距：以读取结果为准
   - 图标资源：使用 DT 图标名称，不自行猜测
   - RTL 适配：布局方向属性用 `start/end`，禁止 `left/right`
4. 若读取结果与 spec 中记录有差异 → **以读取结果为准**，同时更新 spec/design.md 中对应节点的描述

无 UI 改动的纯逻辑任务（如接口调用、数据处理、状态管理）跳过此步骤。

---

**e) 编码实现**

**改动前必读原逻辑（Understand Before Touch）**

对 `Files` 字段中每个**已有文件**（非新建文件）在写任何代码之前必须先完整阅读现有实现，确认：
1. 原有边界处理在哪里：null check、空值保护、异常分支、默认值
2. 调用方依赖什么：该函数/方法的返回值、副作用、异常语义
3. 历史约束是否存在：注释或 git message 中有无隐含约束（如「必须在主线程调用」）

动笔前陈述一句：「原有逻辑做了 X，本次改动只增加/修改 Y，不影响 Z。」

**禁止**仅凭任务描述或 `spec/design.md` 中的伪代码推断原有逻辑后直接开写。新建文件跳过此步骤。

---

- 只修改任务 `Files` 字段中指定的文件
- 参照 `spec/design.md` 和 `spec/requirement.md` 实现
- 遵守任务 `Technical Requirements` 中的编码约束
- **优先调用步骤 b 中探查到的现有工具方法/组件**，不重复实现已有逻辑

**e) 质量门禁**
编码完成后执行：
- Lint 检查（如 `eslint` / `ktlint` / `swiftlint`，按项目配置）
- 已有测试命令（如 `./gradlew :module:test`）
- 记录 lint/test 结果

> 所有任务完成后额外执行编译验证（见步骤 f）。

**f) 状态同步（强制检查点，不可跳过）**

编码完成后，**在进行任何其他操作（包括继续下一个任务）之前**，必须完成以下三步：

1. **立即将 `tasks.md` 中该任务标记为 `- [x]`**，不得批量完成后再统一标记
2. **将完成信息写入 `progress.md`**（任务 ID、完成时间、修改的文件列表）
3. **输出任务完成确认**（见下方格式），用户可见

```
✅ [T001] {任务名称} 已完成
   文件：{修改的文件路径列表}
   tasks.md 已更新：- [x] ✓
```

**⛔ 禁止在 tasks.md 未更新的情况下继续执行下一个任务。** 若 AI 发现自己跳过了此步骤，必须立即回退补全。

### 6. 编译验证（所有任务完成后）

所有任务完成后，执行编译验证，确认代码可构建，**不执行完整打包**。

**优先**从 `workspace.json.techStack.compileCommands` 读取项目初始化时记录的命令；若未记录则按下表按特征文件自动识别：

| 项目类型 | 编译命令 | 说明 |
|---------|---------|------|
| Android / KMP | `./gradlew compileDebugSources` | 只编译不打包，速度最快 |
| iOS | `xcodebuild -workspace *.xcworkspace -scheme <Scheme> -sdk iphonesimulator build -configuration Debug` | 模拟器 build，不签名 |
| KMP 公共模块 | `./gradlew :shared:compileKotlinIosArm64 :shared:compileKotlinAndroid` | 两端都验证 |
| JS/TS（前端） | `tsc --noEmit`（或项目 `package.json` 中的 `build:check`） | 仅类型检查 |
| Java/Spring Boot | `mvn compile -q` 或 `./gradlew compileJava -q` | 静默编译 |
| Go | `go build ./...` | 全包编译检查 |
| Python | `python -m py_compile $(find src -name "*.py")` 或 `mypy src/` | 语法 + 类型检查 |
| Rust | `cargo check` | 不链接，仅类型检查 |
| 其他 | 按 `package.json` / `Makefile` 中最快的 compile 任务 | 自动识别 |

**编译失败处理：**
- 输出编译错误摘要（文件、行号、错误信息）
- 标记为 `⛔ 编译未通过`，**阻断流程**，禁止进入 `devflow review`
- 修复编译错误后，重新执行本步骤（不需要重新执行整个任务循环）

**编译通过：**
```
✅ 编译验证通过
  平台：{Android/iOS/KMP/JS}
  命令：{实际执行的命令}
  耗时：{秒}
```

### 6.5. tasks.md 完整性校验（所有任务完成后，meta.json 更新前）

在进入步骤 7 之前，**必须读取 `tasks.md` 进行以下校验**：

1. 统计本次执行范围内的任务总数（用户在步骤 2 选择的范围）
2. 统计其中已标记 `- [x]` 的数量
3. 若两者不等（存在已编码但未标记的任务）：
   - 输出缺口列表
   - 立即补标漏掉的任务
   - 不得跳过或忽略此步骤

```
📋 tasks.md 完整性校验
  本次范围任务数：{n}
  已标记完成：{m}
  {m == n ? '✅ 全部已标记' : '⚠️ 以下任务未标记，立即补全：\n  - [T00x] {任务名称}'}
```

### 7. Context Checkpoint 更新

将本轮完成的任务摘要追加写入 `progress.md`。

所有任务完成后更新 `meta.json`：`status → coding`，`stages.coded = true`。

### 7. 可选：更新 Meegle 状态

若 `meta.json.linkedMeegleId` 存在且所有任务已完成，询问是否流转 Meegle 状态：
```bash
meegle workflow list-state-transitions --work-item-id <id>
meegle workflow transition-state --work-item-id <id> --transition-id <id>
```

---

## 输出（每完成一个任务）

```
### Task Completed: [T001]
- **Files Modified**: `src/index.js`, `src/utils.js`
- **Lint/Test Status**: Passed
- **Next Step**: 继续 [T002] 或结束编码阶段
```

## 汇总输出（所有任务完成）

```
✅ 编码完成。
  完成任务：{n} 个
  CodeGraph 前置检查：{n} 次
  高风险暂停确认：{n} 次
  L0 仅建议（未直接写入）：{n} 处
  YAGNI 门禁：{n} 处命中 1-6 级（跳过新建/复用现有实现），{n} 处新建（7 级）
  Lint/Test：{通过 | 失败项见下方}
  编译验证：{通过 | ⛔ 未通过（需修复后重试）}
  Meegle 状态：{已流转至「{状态}」 | 未配置}

下一步：使用 `devflow review` 进行代码审查。
```

---

## 状态验证（前置条件扩展）

合法前驱状态：`planning`（已在前置条件中说明）。

非法时：
```
✗ 状态机拦截：当前状态 [{status}] 不允许执行 devflow code。
  合法前驱状态：planning
```

---

## 执行日志规范（progress.md 追加）

执行期间，按以下规范向 `progress.md` 追加日志条目，不得覆盖已有内容：

每个任务编码时即时追加：
```
[START]      {ISO时间戳} devflow code（任务：{任务ID} {任务名}）
[READ]       {修改的现有文件路径}（改动前必读原逻辑）
[DECISION]   {实现决策，如：复用现有 XxxUtil 而非新建} — 原因：{简述}
[WRITE]      {修改的文件路径} ({新建|修改})
[COMPLETE]   devflow code 任务 {任务ID} — {ISO时间戳}
```

全部任务完成后追加：
```
[TRANSITION] planning → coding (code, 依据 STATE_MACHINE 前驱合法)
[COMPLETE]   devflow code（全部任务）— {ISO时间戳}
```

**metrics.jsonl 写入（全部任务完成时）：**
向 `.devflow/metrics.jsonl` 追加一条记录（若文件不存在则新建）：
```json
{
  "ts": "{ISO时间戳}",
  "workItemId": "{当前工作项ID，从 workspace.json.focus 读取}",
  "event": "code_complete",
  "aiGeneratedPct": "{本次编码中由 AI 直接生成并被采纳的代码行占总变更行数的百分比（0-100整数），无法估算时填 null}",
  "filesChanged": "{本次编码修改的文件数量，无法统计时填 null}"
}
```

`aiGeneratedPct` 由 AI 根据本次编码过程自估，粗估即可，无需精确。

异常退出时追加：
```
[ERROR]      {原因}，命令中止
```
