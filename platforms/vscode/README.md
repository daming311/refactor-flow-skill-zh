# VS Code Copilot 安装说明

## 安装方式

将本目录下的 `.instructions.md` 文件复制到你项目的 `.github/instructions/` 目录：

```bash
mkdir -p your-project/.github/instructions
cp refactoring-workflow.instructions.md your-project/.github/instructions/
```

## 触发方式

安装后，在 Copilot Chat 中直接说：

- `按 refactor-plan 执行` ← 启动规划阶段
- `按 refactor-exec 执行` ← 启动实施阶段
- `按 refactor-ver 执行` ← 启动验证阶段

## 注意事项

- 需要 VS Code + GitHub Copilot（含 Agent 模式）
- 文件会自动对所有 `**` 文件生效（即全局载入）
- 如只想在特定文件类型时触发，可修改文件头部的 `applyTo` 字段

## English Version

英文版请访问：[https://github.com/daming311/refactor-flow-skill](https://github.com/daming311/refactor-flow-skill)
