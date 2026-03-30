# Windsurf 安装说明

## 安装方式

将本目录下的 `refactoring-workflow.md` 复制到你项目的 `.windsurf/rules/` 目录：

```bash
mkdir -p your-project/.windsurf/rules
cp refactoring-workflow.md your-project/.windsurf/rules/
```

## 触发方式

安装后，在 Cascade 中直接说：

- `按 refactor-plan 执行` ← 启动规划阶段
- `按 refactor-exec 执行` ← 启动实施阶段
- `按 refactor-ver 执行` ← 启动验证阶段

## 注意事项

- 需要 Windsurf + Cascade Agent 模式
- 规则文件会自动被 Cascade 载入（Always 模式）
- 也可以全局使用：复制到 `~/.windsurf/rules/` 供所有项目使用

## English Version

英文版请访问：[https://github.com/daming311/refactor-flow-skill](https://github.com/daming311/refactor-flow-skill)
