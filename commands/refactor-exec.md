---
name: /refactor-exec
id: refactor-exec
category: Workflow
description: 重构第二阶段（实施）：按迁移方案逐变更实施、自测与归档、关键单测；支持有/无 OpenSpec（opsx）两种模式；对应 Skill refactoring-workflow-2-execution
---

执行重构工作流**第二阶段：实施**。

**对应 Skill**：`.cursor/skills/refactoring-workflow-2-execution/SKILL.md`（**必须先完整阅读并严格遵循**）。

**前提**：已完成 **`/refactor-plan`**，具备经确认的**迁移方案文档**（默认 `doc/refactor-迁移方案.md`，否则以用户指定路径为准）。

**Input**：可选——迁移方案文件路径、当前待处理变更名、是否需人工确认后归档、是否使用 opsx。

**Steps**

1. 读取并遵循 **refactoring-workflow-2-execution** Skill 全文。
2. **按 Skill 中的「模式选择」判断走哪条路**：
   - **有 opsx（路径 A）**：优先使用 `/opsx-ff` 生成规范文档；`/opsx-apply` 执行；每步或每批后自测；按 Skill 归档规则 `/opsx-archive` 归档。
   - **无 opsx（路径 B）**：直接按方案逐步实施；每步或每批后自测；按 Skill 归档规则写入 `doc/refactor-归档/变更名.md`。
3. 每步自测与报告模板见 `refactoring-workflow/references/reference.md`。
4. 完成 Skill 中**关键单元测试与测试报告**步骤。
5. 阶段结束后建议进入 **`/refactor-ver`**。

**Output**

- 各变更按方案实施、自测与归档（含自测报告、归档说明）。
- 单元测试报告（按 Skill / reference 模板）。

**Guardrails**

- 路径 B 不得以「没有 opsx」为由跳过自测和归档；手动归档文档是路径 B 的等价产出。
- 遇方案未覆盖情况，应先更新迁移方案（必要时与人确认）再继续。
- 归档规则严格按 Skill（自动归档 vs 需人工确认）；不得在人未确认时擅自归档「需人工确认」类变更。
