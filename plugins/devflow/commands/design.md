---
name: devflow-design
description: DevFlow 技术设计阶段。读取 spec/requirement.md（含 Figma/接口数据），通过 CodeGraph 计算爆炸半径，召回 Bug 经验转化为设计约束，边设计边追问技术决策，生成唯一的技术设计文档 spec/design.md（内部依据与对外评审合一），执行 6 条方案设计 Checklist 自检后冻结。当用户说「技术设计」「开始设计」「devflow design」时触发。
---

# devflow design — 技术设计

**用途：** 基于 `spec/requirement.md`（已含 Figma UI 规范和接口定义），通过 CodeGraph 计算爆炸半径，召回 Bug 经验转化为设计约束，边设计边追问技术决策，生成**唯一**技术设计文档 `spec/design.md`——同时作为内部设计依据与开发/测试/产品/后端的评审材料——经 6 条方案设计 Checklist 自检后确认冻结。

> **单一文档原则**：本命令只产出一份设计文档。禁止再生成 `spec/tech-design-doc.md`，也禁止生成 `design_ios.md` / `design_android.md` / `design_kmp.md`（平台专项改为文档内子节）。旧的「一份对内 + 一份对外」会造成同源内容口径漂移，且 `designing` 状态守卫只允许写 `spec/design.md`。

---

## 前置条件

- `spec/requirement.md` 存在，且包含：背景与目标 / 功能需求 / 验收标准。
- `meta.json` 状态为 `analyzing`（合法前驱）。

不满足时输出：
```
✗ 前置条件不满足：spec/requirement.md 不存在或缺少必填章节。
  请先执行 devflow analyze 完成需求分析。
```

---

## ⚠️ 核心禁令

- ❌ 禁止擅自更改 `spec/requirement.md` 中的业务需求
- ❌ 禁止生成可直接编译/运行的完整代码（只允许伪代码/流程描述）
- ❌ 禁止忽略现有代码结构，必须分析改造成本和风险
- ❌ 禁止在编码阶段修改已冻结的设计文档，发现设计问题必须触发 `devflow change`
- ❌ 禁止使用「可能/或许/大概」等模糊表述，方案必须明确可执行
- ✅ 涉及 L0 模块时，必须强制要求人工审批，AI 只提供方案建议

**唯一文档内容密度禁令（全文适用，不只对外）：**
- ❌ 禁止用空洞描述替代具体实现（「封装了状态管理」「统一处理异常」等写法不可接受）
- ❌ 禁止泛化章节套壳但内容为空（如「依赖的后端服务：无」这类占位节必须整节删除）
- ❌ 禁止时序图只画主流程，必须覆盖失败分支和取消分支
- ❌ 禁止待确认问题不写负责方和阻塞等级
- ❌ 禁止多语言 Key 只写「已预留」，必须列出完整 Key 表
- ❌ 禁止接口、类名、方法名、文件路径只写泛称；必须精确到可 Ctrl+F 定位，改动量写具体数字（「约 30 行」而非「少量修改」）
- ❌ 禁止另建第二份设计文档（含 `tech-design-doc.md` 与平台专项独立文件）

---

## 执行步骤

### 1. 读取需求上下文 + Figma 节点完整性补全

从 `spec/requirement.md` 中提取：
- 所有功能点列表（F1/F2/F3 编号）
- UI 交互规范（来自 analyze 阶段已读取的 Figma 节点）
- 已有的 **Figma 节点清单**（analyze 阶段写入的 node-id 记录）
- 接口依赖（字段定义、枚举值）
- 验收标准

#### UI / 样式改动检查 + Figma 节点完整性补全

扫描功能需求，若包含前端样式改动信号（页面/布局/组件/样式/交互/颜色/字体/间距/图标），执行以下步骤：

**步骤 A：检查现有节点是否覆盖所有 UI 场景**

读取 requirement.md 中「Figma 节点清单」，逐一检查：
- 每个有 UI 改动的功能点（F1/F2…）是否至少有一个对应节点
- 有多种状态的组件（正常 / 异常 / 空 / 加载 / 边缘场景）是否每种状态都有独立节点
- **边缘场景/异常状态优先级 ≥ 正常状态**（PRD 描述通常不准确，Figma 才是准确的）

**步骤 B：主动向开发/PM 索要缺失的 Figma 链接**

对每个缺失节点的场景，明确告知缺少什么，不能靠推断或参考相似场景实现：

```
⚠️ 以下 UI 场景缺少 Figma 节点，无法保证还原度，请提供链接：
   · F3 双申请边缘场景（一个已确认 / 一个已取消）的 Figma 链接
   · F4 错误状态（接口失败时的 UI）的 Figma 链接
   格式：https://www.figma.com/design/...?node-id=XXXXX
```

收到链接后立即用 **Figma Desktop MCP** 读取：
```
mcp__figma-desktop__get_design_context(nodeId)
mcp__figma-desktop__get_screenshot(nodeId)
```
> ⚠️ 工具名为 `figma-desktop`，不是旧版 `get_figma_data(fileKey, nodeId)`

**步骤 C：在 `spec/design.md` 第 0 章（全文最顶部）建立完整节点索引表**

将所有节点（来自 analyze 阶段 + 本阶段新增）汇总到 `spec/design.md` **最顶部**（在所有其他内容之前）：

```markdown
## Figma 节点索引（编码时必须通过 figma-desktop 重新读取，不得依赖记忆）

| 功能 | 场景/组件 | node-id | 备注 |
|------|----------|---------|------|
| F1 Timeline | 收起态 | 18981-8504 | 核心参考 |
| F1 Timeline | 展开-正常 | 18982-4138 | 核心参考 |
| F1 Timeline | 展开-异常 | 18982-4200 | 状态-异常 |
| F3 双申请 | 一确认一取消 | 18982-9901 | 边缘场景 |
```

> **备注格式**：`核心参考` / `状态-正常` / `状态-异常` / `结构参考` / `图标/颜色` / `边缘场景`

确认无样式变更时跳过，在 `spec/design.md` 第 1 章中注明「本需求无 UI 改动，无 Figma 节点索引」。

- 接口：优先 YApi WebFetch，降级 Apifox MCP

---

### 2. Bug 经验加载（设计约束转化）

读取 `bug-experience-cards.csv`，从需求涉及的**模块名、接口名、字段名、平台**识别命中的经验卡：

命中卡的处理：

| 字段 | 转化为 |
|------|-------|
| `anti_patterns`（反模式） | 写入「设计约束」，明确在本方案中禁止出现 |
| `required_tests`（要求测试） | 写入「验证方案」中的回归场景 |

触发词参考（命中则必须载入）：

| 触发词 | 对应经验卡类型 |
|--------|------------|
| 金额/价格/精度/汇率 | 高精度类型约束，禁止浮点处理 |
| 接口/字段/枚举/空值 | 字段语义/默认值/枚举兜底 |
| 登录/Token/权限 | 登录态边界、Token 刷新竞态 |
| 异步/缓存/队列 | 幂等键、重试上限、消息乱序 |
| 灰度/开关/配置 | 正反向路径必须同时设计 |
| 状态/流程/驳回 | 全状态流，反向路径（驳回/重提交） |

未命中或知识库不可读 → 注明「未召回 Bug 经验」，继续。

---

### 3. CodeGraph 深度分析

所有 CodeGraph 调用通过 `devflow-cg` 脚本执行（自动路由 + 新鲜度检查，不占 LLM Token）：
```bash
bash .devflow/tools/devflow-cg.sh explore "<模块名 类名>"   # 现有结构分析
bash .devflow/tools/devflow-cg.sh impact <symbol>           # 爆炸半径评估
```

#### 3.1 现有代码结构分析

对需求中涉及的模块/类/函数名执行：
```
codegraph_explore("<模块名 类名 接口名>")
```

提取：
- 可复用的现有组件和逻辑
- 需要改造的现有实现（改造点 + 改造原因）
- 需要新增的模块（不与现有架构冲突）

#### 3.2 爆炸半径评估

对每个**拟修改的核心符号**执行：
```bash
bash .devflow/tools/devflow-cg.sh impact <symbol>
bash .devflow/tools/devflow-cg.sh explore <symbol>
```

| 直接调用方数量 | 风险等级 | 行为 |
|------------|------|------|
| 0–2 | LOW | 继续 |
| 3–10 | MEDIUM | 在「涉及模块」章节列出所有受影响模块 |
| 11–30 | HIGH | **暂停，向用户确认后继续** |
| 30+ | CRITICAL | **强制停止，必须提供更安全的替代方案** |

#### 3.3 安全策略检查

若涉及 L0 模块（`repo-classification.json` 中标注）：
- **强制要求人工审批**，AI 只输出方案建议，不得自行生成完整修改方案
- 在文档中标注 `🔒 [L0 — 需人工审批]`

#### 3.4 CodeGraph 调用统计

Step 3 全部执行完成后，统计本次实际执行的 CG 查询次数（每次 `bash .devflow/tools/devflow-cg.sh explore` 或 `bash .devflow/tools/devflow-cg.sh impact` 调用各计 1）：

1. 读取 `.devflow/workspace.json` 的 `stats` 字段（若字段不存在则初始化为 `{ "totalCgQueries": 0, "totalCgQueriesSaved": 0, "lastUpdated": null }`）
2. `totalCgQueries += 本次查询次数`
3. `totalCgQueriesSaved += 本次查询次数 × 10`
4. `lastUpdated = 今日日期（YYYY-MM-DD）`
5. 将更新后的 `stats` 写回 `.devflow/workspace.json`
6. 将本次查询次数存入变量 `cgQueriesThisRun`，供最终输出使用

CodeGraph 不可用（降级）时：`cgQueriesThisRun = 0`，不更新 stats。

---

### 4. 边设计边追问技术决策

设计过程中遇到需要决策的技术选择点时，**当场追问**，不攒到最后。

追问时机：
- 存在多种合理实现方案（如：客户端压缩 vs 服务端压缩）
- 涉及架构风格选择（如：复用现有 Repository vs 新建）
- 涉及第三方库选型（如：UCrop vs 自研裁剪）
- 涉及数据一致性策略（如：上传成功后是否刷新全局缓存）
- 涉及兼容性边界（如：旧版本 API 不支持时的降级策略）

**追问格式：**
```
⚙️ 技术决策 #{N}
  场景：{描述}
  方案 A：{描述}（优点/缺点）
  方案 B：{描述}（优点/缺点）
  建议：方案 {X}，原因：{一句话}
  请确认或选择其他方案：
```

用户确认后立即写入设计文档对应章节，标注决策来源。

---

### 5. 平台专项设计（写入同一文档）

根据项目类型（`devflow.json` 中的 `project.type`），在**唯一文档 `spec/design.md` 的第 5 章「模块设计」下**填写对应子节。**禁止生成 `design_ios.md` / `design_android.md` / `design_kmp.md` 等独立文件。**

| 项目类型 | 必须覆盖的内容 |
|---|---|
| 单平台 / 通用 | 无需平台子节，正常写第 5 章 |
| iOS 原生界面层 | ViewController 层级结构、UIKit / SwiftUI 组件选型、生命周期与状态管理、安全区域与键盘顶起处理、与 KMP 层的接口边界（若有） |
| Android 原生界面层 | Fragment / Activity 结构、ViewModel / LiveData / StateFlow 选型、生命周期处理、与 KMP 层的接口边界（若有） |
| KMP 共享层 | Presenter / UseCase / Repository 分层、平台无关接口定义、跨平台状态管理、与各原生层的 expect/actual 契约 |

多平台项目在第 5 章内并列多个子节（如 `5.1 Android` / `5.2 KMP`），架构总览仍由第 2 章统一承载，不另建文件。

---

### 6. 接口设计与同步

#### 接口信息收集（四步优先级）

在进行接口设计前，按以下顺序收集接口信息，**每一步有结果就停止，不跳级**。

**YApi Host 解析（调用 YApi 前执行）：** 读取 `.devflow/workspace.json` 的 `integrations.yapiHost` 字段作为 `{yapiHost}`；未配置则跳过 YApi 步骤，直接追问用户。

**① 优先用 `spec/requirement.md` 已有数据**

若「接口依赖」章节已有来自 YApi 的接口定义（analyze 阶段已读取），直接进入接口设计，跳过后续步骤。

**② CodeGraph 主动查询**

若需求文档中接口信息不完整，从功能需求中提取关键实体词（接口路径关键词、业务模块名、数据对象名），通过 CodeGraph 查找现有实现：

```
codegraph_explore("<模块名 数据对象名 接口路径关键词>")
```

从结果中提取：
- Repository / DataSource / ApiService 类的方法签名
- 已有的接口路径常量（如 `const val API_UPLOAD_AVATAR = "/user/avatar/upload"`）
- 请求/响应数据类的字段定义

找到后在 YApi 中验证：
```
WebFetch: https://{yapiHost}/api/interface/list?project_id={pid}&limit=50
```
按路径匹配，找到则读取完整接口详情，补充到 `spec/requirement.md` 的「接口依赖」章节，标注来源 `[CodeGraph 反查]`。

**③ YApi 全局搜索**

若 CodeGraph 未找到对应实现，按功能关键词在 YApi 搜索：
```
WebFetch: https://{yapiHost}/api/interface/list?project_id={pid}&limit=100
```
按接口路径或名称模糊匹配（如需求涉及「头像」，搜索 `avatar`、`profile`、`user`）。

找到则读取详情，写入 `spec/requirement.md`，标注来源 `[YApi 搜索]`；未找到则继续步骤 ④。

**④ 仍未找到时才追问**

经过 ② ③ 均未找到接口信息，再向用户追问：

```
⚠️ 已通过 CodeGraph 和 YApi 搜索，未找到「{功能点}」相关接口。
   请提供以下任一信息：
   · YApi 接口链接
   · 接口路径或名称（如：POST /user/avatar/upload）
   · 若此接口需新增，请确认「新增接口，由前端起草」或「后端已有草稿，链接：...」
```

---

#### 现有接口变更
若设计涉及对现有接口的字段新增/修改：
- 在 `spec/api.md` 中记录变更（变更前/变更后对比）
- 询问是否需要在 Apifox 中更新接口定义

#### 新增接口设计
若需要新增接口，在 `spec/api.md` 中定义：
```
方法：POST /user/avatar/upload
请求：file(binary), type(enum: jpg|png|webp)
响应：{ avatarUrl: string, updatedAt: timestamp }
错误码：400 文件格式不支持, 413 超出大小限制
```

**接口变更强制同步规则**：任何接口变更必须同步写入 `spec/api.md`，不得只在设计文档中描述而不更新接口文档。

---

### 7. 生成唯一技术设计文档 `spec/design.md`

**只生成一份。** 将内部设计依据与对外评审材料合并在 `spec/design.md` 中：爆炸半径、Bug 经验约束、回滚方案等内部信息保留在文档后半，功能范围、真实接口签名、时序图、文件清单、多语言 Key、埋点、异常处理、验收清单等评审信息同样保留。评审方读完必须能确切知道改了哪里、怎么改、调用关系、异常怎么处理、谁负责什么。

**骨架来源**：`spec/design.md` 由 `devflow init` 阶段的 `design.tpl.md` 初始化，本步骤在其章节骨架上填充内容。下列章节名不得改名——`devflow.json` 的 `requiredSections` 校验「方案概述 / 涉及模块 / CodeGraph 爆炸半径评估 / 风险与约束 / 回滚方案」，`devflow review` 会读取「CodeGraph 爆炸半径评估」章，`devflow refactor` 会追加「重构基线」章。

**填写规则**：标注「无则整节删除」的节，不涉及时整节删除，不留空节占位；禁止生成可直接编译运行的完整代码，只允许真实接口签名与关键逻辑伪代码；任何接口变更必须同步写入 `spec/api.md`。

**文档模板（严格按此结构生成，章节编号保持一致）：**

````markdown
# 技术设计：{title}（初版）

> **工作项 ID**：{id}  **状态**：{status}  **版本**：初版 / 最终版（已冻结）
> **单一文档**：本文件同时作为内部设计依据与对外评审材料，不再生成 tech-design-doc.md 或平台专项独立文件。

## 0. Figma 节点索引（有 UI 改动时必填，置于全文最顶部）
| 功能 | 场景/组件 | node-id | 备注 |
|------|----------|---------|------|
（无 UI 改动时删除本节，并在第 1 章注明「本需求无 UI 改动」）

## 1. 背景、目标与方案概述
- 核心问题：本方案解决什么，核心约束（合规/产品目标/技术债）
- 需求链接：{PRD / Meegle}
- 范围边界：本方案实现什么、**不实现什么（含原因）**
- 设计原则：解耦 / 可测试性 / 性能优先级

## 2. 总体架构与链路插入点
- 架构分层与各层职责、模块依赖关系、与现有架构的集成方式
- 现有链路（改动前执行路径）+ 改造前后伪代码，标出插入位置：
  ```
  // 改造前
  fun existingFlow() { step1(); step2(); step3() }
  // 改造后
  fun existingFlow() { step1(); newComponent.doWork(); step2(); step3() }
  ```
- 幂等策略与共享状态整体结论（对应第 17 章自检 4/5）

## 2.5 工程映射（多模块时必填；Epic 工作项必填）
| 产品功能 | 落地模块/页面 | 改动性质 | 复用已有 | 共享边界 |
|---------|-------------|---------|---------|---------|

## 3. 涉及模块与文件改动清单
**涉及模块：**
| 端 | 模块路径 | 改动性质（新增/改造/只读） |
|----|---------|--------------------------|
|    |         |                          |

**文件改动清单：**
| 文件路径 | 改动性质 | 改动量估算 | 说明 |
|---------|---------|-----------|------|
|         |         |           |      |
（改动量写具体数字；路径须能 Ctrl+F 定位；无内容的行整行删除）

## 4. 调用时序图
> Mermaid sequenceDiagram，启用 autonumber，参与方用真实类名，必须覆盖主流程（成功）、失败分支、取消分支。
```mermaid
sequenceDiagram
    autonumber
    participant UI as XxxFragment
    participant VM as XxxViewModel
    participant Repo as XxxRepository
    participant API as XxxApi
    UI->>VM: onButtonClick()
    VM->>Repo: fetchData(params)
    Repo->>API: GET /xxx/path
    alt 成功
        API-->>Repo: XxxResponse
        Repo-->>VM: Result.Success(data)
        VM-->>UI: uiState.update(Success)
    else 网络失败
        API-->>Repo: IOException
        Repo-->>VM: Result.Failure(NetworkError)
        VM-->>UI: uiState.update(Error)
    else 取消
        UI->>VM: onCancel()
        VM->>Repo: cancel()
        VM-->>UI: uiState.update(Idle)
    end
```

## 5. 模块设计
> 每个新增/改造类给出真实接口签名（不是描述），关键方法给出伪代码实现要点；写明模块职责、对外能力、新增 vs 改造（改造点）。
```kotlin
class XxxManager(
    private val repo: XxxRepository,
    private val scope: CoroutineScope
) {
    fun start(config: XxxConfig): Flow<XxxState>
    fun cancel()
    fun release()
}
data class XxxConfig(val userId: String, val mode: XxxMode) // enum: NORMAL, RETRY
```
**`start()` 关键逻辑：**
```
if config.userId empty → emit Error(INVALID_PARAM)
launch: emit Loading → repo.fetch(config)
  Success → emit Success(data)
  Failure(NetworkError) → emit Error(NETWORK), retry 最多 1 次
  Failure(other) → emit Error(UNKNOWN)
```
> 平台专项按项目类型写成本章子节（5.1 Android / 5.2 KMP …），覆盖 Step 5 表格中对应类型的全部条目，不另建文件。

## 6. 数据模型与数据流
- 核心数据模型：字段 + 类型 + 可空性 + 单位/时区/精度语义
- 完整链路，标出内存 / 网络 / 缓存 / 跨进程边界；缓存策略（若涉及）
```
用户点击 → XxxFragment.onButtonClick() → XxxViewModel.handleEvent(Click)
  → XxxRepository.fetchXxx(params)   ← 网络边界
  → XxxApi.getXxx()                  ← HTTP GET /xxx/path
  ← XxxResponse（内存，不持久化）→ XxxUiState.Content → StateFlow 渲染
```

## 7. 接口设计与依赖（变更须同步 spec/api.md）
| 接口 | 路径 | 触发时机 | 变更说明 | 后端配合项 | 灰度前阻塞 |
|------|------|---------|---------|-----------|-----------|

## 8. 多语言文案 Key 表（无则整节删除，有则列全，不得写「已预留」）
| Key | 中文 | English | 繁體中文 | 备注 |
|-----|------|---------|---------|------|

## 9. 埋点方案（无则整节删除，有则含完整属性与枚举值）
| event_id | 触发时机 | 属性名 | 类型 | 枚举值/说明 |
|---------|---------|--------|------|------------|

## 10. 异常处理
| 场景 | 触发条件 | 处理方式（具体到 UI 行为） |
|------|---------|--------------------------|
| 网络异常 | IOException / 超时 | Toast「网络异常，请重试」，弹窗保留不关闭 |
| 服务端 5xx | HTTP 500-599 | Toast「服务繁忙，请稍后重试」 |
| 参数校验失败 | userId 为空 | 直接返回，不发起请求，记录日志 |
| 空数据 | 接口返回空列表 | 展示空态视图（写明空态文案 Key） |
| 取消操作 | 用户主动取消 | 弹窗关闭，不触发埋点，ViewModel 重置为 Idle |

## 11. 验证方案与测试验收清单
- 编译 / 构建验证命令
- 人工验收步骤（来自需求验收标准）
- 回归场景（来自 Bug 经验卡）
| AC 编号 | 操作步骤 | 预期结果 |
|--------|---------|---------|

## 12. CodeGraph 爆炸半径评估
| 符号 | 直接调用方 | 间接调用方 | 风险等级 |
|------|-----------|-----------|---------|
**最高风险等级**：{LOW | MEDIUM | HIGH | CRITICAL}

## 13. Bug 经验设计约束
| 经验卡 | 问题域 | 本方案对应的强制约束 |
|--------|--------|-------------------|
（未召回经验卡时注明「未召回 Bug 经验」）

## 14. 风险与约束
| 风险项 | 产生原因 | 缓解方案 |
|--------|---------|---------|
🔒 L0 模块标注（若有）

## 15. 回滚方案
- 出现问题时如何回滚
- 数据兼容性处理

## 16. 待确认问题（无则整节删除；有则负责方与阻塞等级缺一不可）
| 负责方 | 问题描述 | 灰度前阻塞 |
|--------|---------|-----------|
（Checklist 顺延的 ✗ 项也登记在此）

## 17. 方案设计 Checklist 自检
> 规则真源：`plugins/devflow/references/design-checklist.md`。三态：✓ 通过 / ✗ 未通过 / N/A 不适用（须写理由）。
| # | 检查项 | 判定 | 证据（章节 + 具体结论） |
|---|--------|------|----------------------|
| 1 | 数据形状先于逻辑 | | |
| 2 | 非法状态不可表达 | | |
| 3 | 入口校验 + 内部信任 + 纯函数 | | |
| 4 | 幂等 | | |
| 5 | 共享状态先分离 | | |
| 6 | 第一性原理重设计 | | |
**自检结论**：{6 条全 ✓/N/A，可进入冻结 | 存在 ✗，暂不冻结，待整改项见第 16 章}
````

---

### 8. 方案设计 Checklist 自检

读取规则真源 `plugins/devflow/references/design-checklist.md`，对第 17 章逐条判定，**在冻结前完成**：

1. 六条检查项：数据形状先于逻辑 / 非法状态不可表达 / 入口校验 + 内部信任 + 纯函数 / 幂等 / 共享状态先分离 / 第一性原理重设计。
2. 三态判定 `✓` / `✗` / `N/A`；`N/A` 必须写理由，每条证据须指向本文档具体章节与具体结论，禁止「已考虑」「符合规范」这类空表述。
3. 存在 `✗` 时**不得进入 Step 9 冻结**：二选一处理——就地修正设计并改判，或登记到第 16 章「待确认问题」并填齐负责方与灰度前阻塞等级。
4. **禁止顺延**：不得用「编码阶段再处理」代替整改。设计前提错误在编码阶段无法由数值门禁发现。
5. 自检表写入第 17 章并随文档一起冻结；输出摘要 `✓/N/A n 条，✗ n 条`。

> 边界：本步骤只做无代码 diff 时的**前提层**判定。失败测试先行、CRAP / 结构重复 / 变异测试、同源返修硬停属于 `code` / `fix` / `review` 阶段的验证层与止损层，由 `devflow quality-gate` 触发，不在此提前执行。

---

### 9. 评审确认与文档冻结

1. 整个设计过程中已通过「边设计边追问」解决大部分决策，此步只确认剩余问题
2. 若仍有未确认项，单独列出等待用户确认，**禁止自行假设**
3. 确认第 17 章 Checklist 无未闭环 `✗` 项
4. 用户全部确认后，唯一设计文档标记「（最终版）」，**进入冻结状态**

**冻结规则：** 编码阶段不得修改设计文档。发现设计问题 → 停止编码 → `devflow change`。

---

### 10. Context Checkpoint

写入 `progress.md`：
- 核心架构决策摘要
- 爆炸半径最高风险等级
- 命中的 Bug 经验约束列表
- 平台专项设计子节（若有）与第 17 章 Checklist 自检结论

更新 `meta.json`：`status → designing`，`stages.designed = true`，`codegraphMaxRisk = {最高等级}`。

---

### 11. 可选：Meegle 同步

若 `meta.json.linkedMeegleId` 存在，将设计摘要以评论同步到 Meegle 工作项：
```bash
meegle comment add --work-item-id <id> \
  --content "🔧 技术设计完成\n\n架构：{一句话}\n最高风险：{等级}\nL0 模块：{有/无}\n\n> 由 DevFlow 自动同步"
```

---

## 输出

```
✅ 技术设计完成，文档已落盘（已冻结）。
  设计文档（唯一）：spec/design.md
  平台专项：{第 5 章子节覆盖 | 无}
  方案设计 Checklist：{✓/N/A 6 条，可冻结 | ✗ n 条，已登记第 16 章待确认问题}
  最高风险等级：{LOW | MEDIUM | HIGH | CRITICAL}
  涉及符号：{n} 个
  L0 模块：{有，需人工审批 | 无}
  Bug 经验约束：{n} 条
  接口变更：{已同步到 spec/api.md | 无}
  技术决策：{n} 个已在设计过程中确认
  Meegle 同步：{已同步 | 未配置}
  ── CodeGraph 效率摘要 ────────────────────────
  本次图查询：{cgQueriesThisRun} 次（节省 ≈ {cgQueriesThisRun × 10} 次 grep/read）
  累计节省调用：{totalCgQueriesSaved} 次
  （CodeGraph 不可用时此摘要不显示）

下一步：使用 `devflow estimate` 或 `devflow plan`。
```

---

## 状态验证（前置条件扩展）

合法前驱状态：`analyzing`（已在前置条件中说明）。

非法时统一错误格式：
```
✗ 状态机拦截：当前状态 [{status}] 不允许执行 devflow design。
  合法前驱状态：analyzing
  如需修改需求，请执行 devflow change。
```

---

## 执行日志规范（progress.md 追加）

执行期间，按以下规范向 `progress.md` 追加日志条目，不得覆盖已有内容：

```
[START]      {ISO时间戳} devflow design
[READ]       spec/requirement.md
[READ]       context/sanitized.md
[DECISION]   {技术方案选择，如：选方案 A，原因：现有架构已有 Redis，方案 B 引入新依赖} — 原因：{简述}
[DECISION]   {爆炸半径评估，如：影响 N 个调用方，风险等级 MEDIUM}
[WRITE]      spec/design.md ({新建|修改})（唯一设计文档）
[WRITE]      spec/api.md ({新建|修改})（若有接口设计）
[CHECK]      方案设计 Checklist：✓ {n} / ✗ {n} / N/A {n}（真源 design-checklist.md）
[TRANSITION] analyzing → designing ({触发本次跃迁的子命令名}, 依据 STATE_MACHINE 前驱合法)
[COMPLETE]   devflow design — {ISO时间戳}
```

**metrics.jsonl 写入（完成时）：**
向 `.devflow/metrics.jsonl` 追加一条记录（若文件不存在则新建）：
```json
{
  "ts": "{ISO时间戳}",
  "workItemId": "{当前工作项ID，从 workspace.json.focus 读取}",
  "event": "stage_complete",
  "stage": "design",
  "durationMin": "{从本命令 [START] 到 [COMPLETE] 的分钟数，无法计算时填 null}"
}
```

异常退出时：`[ERROR] {原因}，命令中止`
