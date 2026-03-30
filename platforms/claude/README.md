# Claude 安装说明

## 安装方式

### Claude.ai Projects（推荐）

将 `CLAUDE.md` 的内容粘贴进 Claude Project 的 **Project Instructions**：

1. 打开 Claude.ai → Projects → 选择或新建项目
2. 点击项目设置 → Project Instructions
3. 将 `CLAUDE.md` 全文粘贴进去，保存

### Claude Code（命令行工具）

将 `CLAUDE.md` 复制到项目根目录：

```bash
cp CLAUDE.md your-project/CLAUDE.md
```

## 触发方式

- **Claude.ai Projects**：在对话中直接说「按 refactor-plan 执行」
- **Claude Code**：CLAUDE.md 会自动载入，直接说「按 refactor-plan 执行」

## 注意事项

- Claude.ai Projects 有 Instructions 字符数上限，本文件约 11,726 字节，在实际限制内可正常使用
- 若内容被截断，优先保留第一阶段（规划）的完整内容

## English Version

英文版请访问：[https://github.com/daming311/refactor-flow-skill](https://github.com/daming311/refactor-flow-skill)
