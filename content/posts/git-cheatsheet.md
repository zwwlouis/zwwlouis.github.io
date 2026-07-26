---
title: "备忘录：Git 常用命令速查"
date: 2026-07-27
slug: git-cheatsheet
tags: [git, memo]
---

## 基础操作

```bash
git init                    # 初始化仓库
git clone <url>             # 克隆仓库
git add .                   # 暂存所有改动
git commit -m "message"     # 提交
git push                    # 推送
git pull                    # 拉取
```

## 分支

```bash
git branch                  # 查看分支
git checkout -b <name>      # 新建并切换分支
git merge <branch>          # 合并分支
git branch -d <name>        # 删除分支
```

## 撤销

```bash
git reset --soft HEAD~1     # 撤销 commit，保留改动
git checkout -- <file>      # 撤销文件修改
git stash                   # 暂存未提交的改动
git stash pop               # 恢复暂存
```

## 日志

```bash
git log --oneline --graph   # 简洁图形化日志
git diff                    # 查看未暂存的改动
git status                  # 查看当前状态
```
