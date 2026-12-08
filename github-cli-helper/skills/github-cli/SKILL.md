---
name: github-cli
description: 使用 GitHub CLI (gh) 与 Git 管理本地仓库、创建 GitHub 远程仓库、提交推送代码及查看 PR/Issue。当用户要求把项目推上 GitHub、初始化 Git 仓库、创建 PR 或检查 gh 登录状态时自动触发。
---

# GitHub CLI (`gh`) 与 Git 操作规范

## 1. Windows 路径与沙盒说明
- 如果当前终端会话未刷新 PATH，优先使用默认安装路径：
  - `gh`: `C:\Program Files\GitHub CLI\gh.exe`
  - `git`: `C:\Program Files\Git\cmd\git.exe`
- **网络与认证操作**：`gh auth status`、`gh auth login`、`gh repo create`、`git push`、`git pull` 需要网络或凭据访问，在 Windows 上执行时需使用 `BypassSandbox: true`。

## 2. 常用标准工作流
1. **检查登录状态**：`gh auth status`（未登录时提示用户运行 `gh auth login` 完成浏览器授权）。
2. **本地项目一键推上 GitHub**：
   - 初始化并提交：`git init` → `git add .` → `git commit -m "chore: initial commit"`
   - 建仓并推送：`gh repo create <repo-name> --private --source=. --remote=origin --push`（按用户要求选 `--private` 或 `--public`）。
3. **日常同步**：`git status` → `git add -A` → `git commit -m "<msg>"` → `git push`。
