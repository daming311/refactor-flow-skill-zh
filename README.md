# 通用重构工作流（Universal Refactoring Workflow）

> **English version**: [https://github.com/daming311/refactor-flow-skill](https://github.com/daming311/refactor-flow-skill)

适用于任意前端/全栈项目的三阶段 AI 辅助重构工作流，支持 **Cursor、VS Code Copilot、Windsurf、JetBrains AI Assistant、Claude、Zed、Neovim** 等主流 AI 编辑器与工具。

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Platforms](https://img.shields.io/badge/platforms-Cursor%20%7C%20VSCode%20%7C%20Windsurf%20%7C%20JetBrains%20%7C%20Claude%20%7C%20Zed%20%7C%20Neovim-brightgreen)

---

## 特性

- **三阶段闭环**：规划 → 实施 → 结果验证，每阶段独立可中止，不需一口气跑完
- **防遗漏机制**：双重完整性校验（多源发现 + 方案前校验），减少「代码读完才发现漏了某模块」
- **人机边界清晰**：每个 Step 都有结束条件和完成标志，AI 不替人做决定
- **苏格拉底式确认**：规划阶段至少 3 轮交互确认，防止方案与需求脱节
- **opsx 可选**：实施阶段支持 OpenSpec（opsx）规范流程，也支持纯 AI + 手动 Markdown 归档，两者效果相同
- **多平台开箱即用**：一套工作流逻辑，覆盖 7 个主流 AI 编辑器/工具，各平台均有专属安装说明

---

## 快速上手

选择你的平台，按对应说明安装后，说「按 refactor-plan 执行」即可启动。

| 平台 | 一行安装 | 详细说明 |
|------|----------|----------|
| **Cursor** | `cp -r skills/ commands/ your-project/.cursor/` | 直接使用 `/refactor-plan` 命令 |
| **VS Code Copilot** | `cp platforms/vscode/refactoring-workflow.instructions.md your-project/.github/instructions/` | [platforms/vscode/README.md](platforms/vscode/README.md) |
| **Windsurf** | `cp platforms/windsurf/refactoring-workflow.md your-project/.windsurf/rules/` | [platforms/windsurf/README.md](platforms/windsurf/README.md) |
| **JetBrains AI** | `cp platforms/jetbrains/refactoring-workflow.md your-project/.aiassistant/rules/` | [platforms/jetbrains/README.md](platforms/jetbrains/README.md)（含 Android Studio） |
| **Claude** | 粘贴 `platforms/claude/CLAUDE.md` 到 Project Instructions | [platforms/claude/README.md](platforms/claude/README.md) |
| **Zed** | 粘贴到 `Settings → Assistant → System Prompt` | 复用 `platforms/claude/CLAUDE.md` 内容 |
| **Neovim / Vim** | 配置到 AI 插件的 `system_prompt` | 复用 `platforms/claude/CLAUDE.md` 内容 |

---

## 三阶段说明

| 阶段 | 主要产出 |
|------|----------|
| **第一阶段：规划** | 旧项目梳理文档（含多源发现）、经人确认的新项目标准文档、迁移方案文档（含完整 AI 提示词） |
| **第二阶段：实施** | 按方案逐变更实施、自测与归档、单元测试报告。支持 opsx 规范流程或纯 AI + 手动归档 |
| **第三阶段：结果验证** | 人工测试流程文档、人工核验记录、集中化测试结果 |

每阶段完成后有自然中止点，可与团队确认后再进入下一阶段。

---

## 目录结构

```
.
├── skills/                                        # Cursor 版（完整功能，含 commands）
│   ├── refactoring-workflow/                      # 总览 Skill + 触发入口
│   │   └── references/
│   │       └── reference.md                       # 报告模板与参考资料
│   ├── refactoring-workflow-1-planning/           # 规划阶段 Skill
│   │   └── SKILL.md
│   ├── refactoring-workflow-2-execution/          # 实施阶段 Skill（支持 opsx / 纯 AI 双路）
│   │   └── SKILL.md
│   └── refactoring-workflow-3-verification/       # 验证阶段 Skill
│       └── SKILL.md
├── commands/                                      # Cursor 快捷命令
│   ├── refactor.md
│   ├── refactor-plan.md
│   ├── refactor-exec.md
│   └── refactor-ver.md
└── platforms/                                     # 多平台适配版（内联全量，无跨文件依赖）
    ├── vscode/                                    # VS Code Copilot → .github/instructions/
    ├── windsurf/                                  # Windsurf Cascade → .windsurf/rules/
    ├── jetbrains/                                 # JetBrains AI Assistant → .aiassistant/rules/
    └── claude/                                    # Claude.ai / Claude Code / Zed / Neovim（通用粘贴版）
```

---

## 关于 OpenSpec（opsx）

实施阶段支持两种模式，AI 会在开始前询问你使用哪条路径：

- **有 opsx**：走 OpenSpec 规范流程（proposal → tasks → specs → apply → archive），获得结构化归档与团队一致性
- **无 opsx**：走纯 AI + 手动 Markdown 归档，同样能达成「记录重构中做了什么」和「可追溯」的目标

两条路径效果相同，不强制引入 opsx。

---

## License

MIT
