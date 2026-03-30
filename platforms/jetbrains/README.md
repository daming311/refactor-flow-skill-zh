# JetBrains AI Assistant 安装说明

## 安装方式

将本目录下的 `refactoring-workflow.md` 复制到你项目的 `.aiassistant/rules/` 目录：

```bash
mkdir -p your-project/.aiassistant/rules
cp refactoring-workflow.md your-project/.aiassistant/rules/
```

或者通过 IDE 设置：`Settings → Tools → AI Assistant → Rules → New Project Rules File`

## 触发方式

安装后，在 AI Assistant 对话中：

- **自动触发**（默认配置为 Always）：每次对话自动载入规则
- **手动触发**：在对话中输入 `@rule:refactoring-workflow`
- **触发语**：`按 refactor-plan 执行` / `按 refactor-exec 执行` / `按 refactor-ver 执行`

## 注意事项

- 需要 JetBrains IDE（IntelliJ IDEA / WebStorm / GoLand / PyCharm / CLion / Rider 等）+ AI Assistant 插件
- **Android Studio 用户同样适用**：Android Studio 基于 IntelliJ 平台，安装 JetBrains AI Assistant 插件后步骤完全相同
- 规则文件顶部的 `trigger: always` 表示每次对话自动应用
- 若只想手动调用，将 `trigger: always` 改为 `trigger: manual`

## English Version

英文版请访问：[https://github.com/daming311/refactor-flow-skill](https://github.com/daming311/refactor-flow-skill)
