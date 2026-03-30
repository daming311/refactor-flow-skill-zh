---
name: /refactor-ver
id: refactor-ver
category: Workflow
description: 重构第三阶段（结果验证）：人工测试流程、人工核验、集中化测试；对应 Skill refactoring-workflow-3-verification
---

执行重构工作流**第三阶段：结果验证**。

**对应 Skill**：`.cursor/skills/refactoring-workflow-3-verification/SKILL.md`（**必须先完整阅读并严格遵循**）。

**前提**：已完成 **`/refactor-exec`**（迁移已按方案实施、自测与归档及关键单测已完成）。

**Input**：可选——迁移方案路径、测试环境说明、是否已有部分核验结果。

**Steps**

1. 读取并遵循 **refactoring-workflow-3-verification** Skill 全文。
2. **输出人工测试流程文档**（模板见 `refactoring-workflow/references/reference.md`）。
3. 引导**人工核验**并记录结果；未通过则修复后重新核验。
4. 在统一环境执行**集中化测试**并记录；未通过则修复后重跑。
5. 仅当 Skill 中完成条件满足时，宣告**重构工作完成**。

**Output**

- 人工测试流程文档、人工核验记录、集中化测试结果。

**Guardrails**

- 不得在未完成人工核验与集中化测试（或未完成修复闭环）时宣称重构验收通过。
- 测试范围与「集中化测试」定义以 Skill 为准，避免与开发者本地自测混为一谈。
- 不代替需求负责人执行人工核验签字或结论，应明确记录「由谁、何时、结果」。
