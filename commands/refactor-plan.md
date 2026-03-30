---
name: /refactor-plan
id: refactor-plan
category: Workflow
description: 重构第一阶段（规划）：旧项目梳理、新项目标准确认、迁移方案；对应 Skill refactoring-workflow-1-planning
---

执行重构工作流**第一阶段：规划**。

**对应 Skill**：`.cursor/skills/refactoring-workflow-1-planning/SKILL.md`（**必须先完整阅读并严格遵循**）。模板与多源发现等细节见 `.cursor/skills/refactoring-workflow/references/reference.md`。

**Input**：可选——旧项目路径、已有文档路径、需求负责人关注点、是否多端/双端等。

**Steps**

1. 读取并遵循 **refactoring-workflow-1-planning** Skill 全文。
2. 按 Skill 顺序执行：**旧项目梳理**（含多源发现）→ **新项目标准**（苏格拉底式多轮确认，至少 3 轮交互至对方明确「无补充、无问题」）→ **迁移方案**（出具前做完整性校验）。
3. 产出路径与命名以 Skill 为准（如 `doc/refactor-旧项目梳理.md`、`doc/refactor-新项目标准.md`、`doc/refactor-迁移方案.md`）；若用户约定其他路径，在对话中固定下来并写入文档说明。
4. 阶段结束处为**自然中止点**：与需求负责人确认后再建议进入 **`/refactor-exec`**。

**Output**

- 经确认的**新项目标准文档**与**迁移方案文档**（含核心点、风险、完整 AI/OpenSpec 提示词等，以 Skill 要求为准）。
- 简要说明下一阶段应运行 **`/refactor-exec`**，并提醒输入为迁移方案文档。

**Guardrails**

- 未满足 Skill 中 Step 2 结束条件（对方明确确认标准）前，不得进入出具最终迁移方案的最终定稿环节（可按 Skill 推进草稿与提问）。
- 多端/双端项目须覆盖接口与契约一致性，不得省略 Skill 要求的多源发现。
- 不替需求负责人填写苏格拉底式确认的答案；遇中止点应明确提示等待人的回复。
