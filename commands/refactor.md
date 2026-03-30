---
name: /refactor
id: refactor
category: Workflow
description: 通用重构工作流总览（三阶段：规划 / 实施 / 验证）；对应 Skill refactoring-workflow
---

执行**通用重构工作流**的入口说明；完整规则以 Skill 为准。

**对应 Skill**：`.cursor/skills/refactoring-workflow/SKILL.md`（**必须先完整阅读并严格遵循**）。

**Input**：`/refactor` 后的参数可为空，或简述当前所处阶段、项目名称、阻塞点。

**Steps**

1. **读取 Skill**  
   使用 Read 工具打开并遵循 `.cursor/skills/refactoring-workflow/SKILL.md`。

2. **对齐阶段**  
   根据对话与仓库状态，判断用户处于「规划 / 实施 / 验证」哪一阶段；若未开始，默认从规划阶段说明起。

3. **指向具体命令**  
   按 Skill 中的表格，告知用户下一阶段应使用的 Cursor 命令（与 Skill 一一对应）：
   - 第一阶段规划 → **`/refactor-plan`**
   - 第二阶段实施 → **`/refactor-exec`**
   - 第三阶段验证 → **`/refactor-ver`**

4. **本回合边界**  
   总览命令**不替代**各阶段 Skill 的逐步执行；若用户已明确要执行某一阶段，可直接建议其运行对应子命令并在该命令指导下工作。

**Output**

- 三阶段顺序、各阶段主要产出（摘自 Skill 表格，可简要复述）。
- 当前建议的下一步命令与子命令说明。
- 若适用：自然中止点（需人工确认后再进入下一阶段）。

**Guardrails**

- 不得跳过 Skill 中的约束（实施阶段必须走路径 A（opsx 流程）或路径 B（纯 AI + 手动归档），两条路径均须完整执行自测与归档；不得跳过自测与归档直接改业务代码）。
- 不得在未读 Skill 的情况下凭印象概括流程。
- 子阶段的具体步骤、模板路径以各阶段 Skill 与 `refactoring-workflow/references/reference.md` 为准。
