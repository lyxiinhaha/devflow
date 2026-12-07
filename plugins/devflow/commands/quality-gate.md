---
name: devflow-quality-gate
description: DevFlow 可选验收命令。在 code / fix / refactor / review 完成后，按 ub-mode 三阶段纪律执行量化质量门禁（CRAP / 结构重复 / 变异测试），并先按语言分档判定工具是否覆盖。当用户说「跑质量门禁」「devflow quality-gate」「验收一下这次改动」或 review 前需要数值化检查点时触发。
---

# devflow quality-gate — 变更质量门禁

**用途：** 对本次变更做一次可复核的量化验收。本命令是**可选增强**：不创建工作项、不写 `.devflow/` 状态机、不改 `meta.json`、不触发 Meegle 流转、不做合并与 push。

**规则真源：** `~/.skill-hub/skills/ub-mode-quality-gates/SKILL.md`（ub-mode 三阶段 + 语言矩阵 + Android/Kotlin 桥接）。执行前先 Read 该文件与其 `references/android-bridge.md`，以真源为准，不要凭记忆跑命令。

---

## 前置条件

- 已有本次改动的 diff（`git diff HEAD` 或 `git diff <target>...HEAD`）。
- 已确认目标仓库根目录；`.metrics/` 可写。
- 已确认本次改动涉及的语言与构建体系（Gradle / Maven / npm / Cargo / Go）。
- **已确认 tree-sitter grammar 可用**：`<tool>/.venv/bin/python -c "from tree_sitter_language_pack import downloaded_languages; print(downloaded_languages())"` 有对应语言输出。若为空，按 `references/tool-cheatsheet.md` 预下载；下载不可用时 A/B 档无法产出数值，本次改走 C 档等价门禁并在报告中如实说明。

---

## 执行步骤

### 1. 语言分档（不可跳过）

列出本次改动文件，按扩展名分档。**先判档再决定跑什么，禁止把 Kotlin 计入工具实测。**

| 档 | 扩展名 | 处理 |
|---|---|---|
| A 原生 | `.java` `.ts/.tsx/.js` `.py` `.go` `.rs` `.clj*` | 直接跑三道门禁 |
| B 桥接 | A 档文件但工程为 Gradle/Android | 替换默认 Maven/npm 命令后跑，见 `references/android-bridge.md` B 档 |
| C 等价 | `.kt/.kts` `.swift` `.m/.mm` Compose / XML 资源 | **不跑 4 个工具**，走等价门禁清单 |

### 2. 先跑通（Work）复核

逐条对照，任一条不满足即列出缺口，不进入下一步判定：

- 一处决策只放一处；本次是能解决问题的最小改动。
- 数据形状先于逻辑；入口校验、内部信任、业务规则为纯函数。
- 先写失败测试并看到它按预期失败；无诚实测试则明确说明，不伪造。
- 新需求未往旧设计上硬挂；加东西之前先减了复杂度。
- 操作幂等；共享可变状态已分离或结构上单写者。
- **同源返修硬停**：若这是同一前提下的第 2 次以上修复，先一句话写出该前提、数清承担失衡的角色、移除该赋值，再继续。

### 3. 再做对（Right）复核与数值门禁

- 已复现并修根因；只挡崩溃的 guard 不算修复。
- 一次一个可验证单元，每单元已验证。
- 测试按使用者视角调用并校验可见结果；所有函数返回空仍通过的测试作废。
- 重构满足「固定行为 → 改结构 → 证明行为未变」。

**仅 A / B 档**执行（工具位于 `/Users/apple/WorkBuddy/tools/`）：

```bash
./crapper --changed --threshold 10        # 每函数 CRAP < 10
./dryer   --changed --threshold 0.8       # 消除相似度 ≥ 0.8 的重复块
./mutator --changed                        # 存活 mutant = 0（exit 3 即有存活）
```

B 档必须额外传 `--test-command` / `--coverage-command` / `--use-existing-coverage`，把默认 Maven+JaCoCo 换成 Gradle/Kover 报告，并核对报告包名与 `:namespace` 一致，否则覆盖率按 0% 计、CRAP 虚高。

**C 档**按 `references/android-bridge.md` 的等价判定表执行：detekt 复杂度命中项、Kover/JaCoCo 覆盖率、关键分支「改判断哪条测试会红」追问、单一口径收敛、死代码与 diff 纯净度。结论必须标注「等价门禁，非工具实测」。

### 4. 工程实践（Practice）复核

- 本次动作与理由已记录，随结论汇报。
- 上下文未超限；大块输出已外置，只留摘要。
- 提交为小步有序，每次写明 why / what / 如何证明。
- **不自动 push 主分支**；未提交改动不自动清理；worktree 清理须先扫描、经用户确认后分批执行。

### 5. 输出报告

```
## Quality Gate Report
【档位】A / B / C（列出各类文件数；C 档注明等效判定）
【三阶段】先跑通 ✓/✗ · 再做对 ✓/✗ · 工程实践 ✓/✗
【数值门禁】CRAP 最差 N（阈值 10）· 重复候选 N 对（阈值 0.8）· 存活 mutant N（阈值 0）
           或：C 档等效判定明细（detekt 命中项、覆盖率、分支追问结果）
【发现项】文件:行号 + 问题 + 建议改法（按阻断/警告/建议分级）
【未覆盖说明】工具语言表不覆盖 Kotlin/Swift，本次哪些文件未被扫描
【Verdict】PASS / FAIL —— 存在超阈项或阻断项即 FAIL
```

---

## 安全与边界

- 沿用 `ai-policy.json`：不自动 push 主分支；HIGH/CRITICAL 改动人工确认；L0 核心交易逻辑人工审查。
- 本命令**不替代** `review` 的 CRITICAL 阻断门禁与 `retrospect` 的强制复盘；它只是给这两者补数值证据。
- 工具输出的 `.metrics/` 是否入库由项目决定；不要在未确认时改动 `.gitignore`。
- `uml-viewer` 需 Clojure CLI 且会启动 tmux + Grok companion，本命令**不自动调用**；用户明确要求时才单独拉起。
