# GitHub 协作速查

本仓库用于演示 GitHub 的基本协作流程，对应 Issue #1。

## 1. 提 Issue（发现问题和记录任务）

```bash
gh issue create --title "问题标题" --body "问题描述"
gh issue list
```

Issue 适合记录 Bug、需求、待办事项；描述里写清背景、复现步骤和验收标准。

## 2. 分支开发（不直接改 main）

```bash
git checkout -b docs/my-change
# 修改文件后
git add .
git commit -m "说明本次改动"
git push -u origin docs/my-change
```

## 3. 发起 Pull Request（请求合并）

```bash
gh pr create --title "改动标题" --body "Closes #1"
```

在 PR 正文写 `Closes #1` 时，PR 合并后会自动关闭第 1 号 Issue。
审查无问题后合并：

```bash
gh pr merge --squash
```

## 4. Fork（参与别人的项目）

在网页点右上角 **Fork**，或命令行：

```bash
gh repo fork <owner>/<repo> --clone
```

Fork 会在自己账号下生成一份独立副本；改完后向原仓库发起 Pull Request，等待原作者审查合并。

## 5. Star 与 Watch

- **Star**：收藏 / 点赞，方便以后在 Profile 里找回。
- **Watch**：订阅动态，仓库有更新时收通知。

## 常用检查命令

```bash
git status -sb          # 当前分支与工作区状态
git log --oneline -n 5  # 最近提交
gh pr status            # 我的 PR 状态
gh issue status         # 指派给我的 Issue
```
