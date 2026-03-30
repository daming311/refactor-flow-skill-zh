---
name: refactoring-workflow
description: 通用重构工作流总览：分三阶段执行——规划（refactor-plan）、实施（refactor-exec）、结果验证（refactor-ver）。实施阶段支持有/无 OpenSpec（opsx）两种模式，均可达成归档与规范化目标。Cursor 命令：/refactor（总览）、/refactor-plan、/refactor-exec、/refactor-ver（与 `.cursor/commands` 对应本 Skill 与各阶段 Skill）。
---

# 通用重构工作流（总览）

适用于任意项目的重构，按**三阶段**执行；每阶段为独立工作流，可分别调用并在阶段间自然「中止/继续」（完成一阶段后，人确认再进入下一阶段）。

---

## 三阶段与启动命令

| 阶段 | 启动方式 | 主要产出 |
|------|----------|----------|
| **第一阶段：规划** | **`/refactor-plan`** 或说「refactor-plan」 | 旧项目梳理文档（含**多源发现**、多端时**接口/契约清单**）、经人确认的新项目标准文档（含**重构目标**、**接口命名一致性**约定）、迁移方案文档（含核心点、风险、完整 AI/OpenSpec 提示词）；出具方案前含**完整性校验**以降低遗漏 |
| **第二阶段：实施** | **`/refactor-exec`** 或说「refactor-exec」 | 按迁移方案逐变更实施、每步自测与归档、单元测试报告；规范化与可追溯。支持两种模式：**有 opsx** 走 OpenSpec（opsx 1.0）规范流程；**无 opsx** 走纯 AI + 手动 Markdown 归档，效果相同 |
| **第三阶段：结果验证** | **`/refactor-ver`** 或说「refactor-ver」 | 人工测试流程文档、人工核验记录、集中化测试结果；全部通过则完成重构 |

---

## 执行顺序与中止/继续

1. **先执行第一阶段**（规划）：运行 **`/refactor-plan`** 或说「refactor-plan」/「按 refactor-plan 执行」。规划阶段包含**多源发现**、**多端时接口/契约清单**与**出具迁移方案前的完整性校验**，以尽量识别全部功能与技术点、减少遗漏并防止多端调用失败；还包含**接口命名一致性保障**，确保迁移后多端契约不被破坏。完成后产出新项目标准与迁移方案；**此处为自然中止点**，可与需求负责人确认后再进入下一阶段。
2. **再执行第二阶段**（实施）：运行 **`/refactor-exec`** 或说「refactor-exec」/「按 refactor-exec 执行」，输入为第一阶段的迁移方案文档。**实施阶段支持两种模式**（在 Skill 中自动检测选择）：已安装 opsx 的项目走 OpenSpec 规范流程；未安装 opsx 的项目走纯 AI + 手动归档模式，两者均能达成归档与规范化目标。完成后**此处为自然中止点**，可确认实施结果后再进入验证。
3. **最后执行第三阶段**（结果验证）：运行 **`/refactor-ver`** 或说「refactor-ver」/「按 refactor-ver 执行」。人工核验与集中化测试均通过后，**重构工作完成**。

总览入口：运行 **`/refactor`** 可对三阶段对齐说明（对应本 Skill）。

---

## 人的角色（简要）

- **规划阶段**：确认新项目标准（技术选型、核心诉求等）、确认迁移方案（范围、顺序、验收、完整提示词）。
- **实施阶段**：对「需人工确认」的变更做测试审核；按需调整范围或顺序时更新方案。
- **验证阶段**：执行人工测试流程、确认通过、根据结果提出修复或优化。

---

## 附加资源

- **参考与模板**（功能多源发现、接口命名一致性、重构目标、苏格拉底式提问、自测/单测/人工测试报告模板）：本目录下 [references/reference.md](references/reference.md)（**需要使用模板或参考资料时请主动读取该文件**）。
- **各阶段详细步骤**：见 **`/refactor-plan`**、**`/refactor-exec`**、**`/refactor-ver`** 对应 Skill（目录名：`refactoring-workflow-1-planning`、`refactoring-workflow-2-execution`、`refactoring-workflow-3-verification`）。
