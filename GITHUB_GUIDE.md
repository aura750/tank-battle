# 🐙 GitHub 使用指南

从零开始，手把手教你使用 GitHub。

---

## 目录

1. [什么是 GitHub](#1-什么是-github)
2. [注册账号](#2-注册账号)
3. [基础概念](#3-基础概念)
4. [安装 Git](#4-安装-git)
5. [配置 Git](#5-配置-git)
6. [创建仓库](#6-创建仓库)
7. [克隆仓库到本地](#7-克隆仓库到本地)
8. [提交和推送代码](#8-提交和推送代码)
9. [常用命令速查](#9-常用命令速查)
10. [GitHub 网页操作](#10-github-网页操作)
11. [可视化工具推荐](#11-可视化工具推荐)

---

## 1. 什么是 GitHub

GitHub 是一个**代码托管平台**，基于 Git 版本控制系统。你可以把它理解为：

> 📦 一个云端的代码仓库，同时也是一个程序员社交平台

**能做什么？**
- 存储和管理代码
- 版本回溯（回到任何一个历史版本）
- 团队协作开发
- 发布开源项目
- 搭建个人博客 (GitHub Pages)

**免费吗？**
- 公开仓库完全免费
- 私人仓库也免费（有一定限制）

---

## 2. 注册账号

1. 打开 https://github.com
2. 点击右上角 **Sign up**
3. 输入邮箱 → 设置密码 → 设置用户名
4. 完成验证码
5. 查收邮箱中的验证码并输入

> ✅ 注册完成后，你的主页地址是：`https://github.com/你的用户名`

---

## 3. 基础概念

| 概念 | 解释 | 类比 |
|------|------|------|
| **仓库 (Repository)** | 存放项目代码的地方 | 📁 一个项目的文件夹 |
| **提交 (Commit)** | 一次代码修改的快照 | 📸 给代码拍一张照片 |
| **分支 (Branch)** | 代码的平行版本 | 🌿 树的不同枝干 |
| **推送 (Push)** | 把本地代码上传到 GitHub | ⬆️ 上传文件 |
| **拉取 (Pull)** | 从 GitHub 下载代码到本地 | ⬇️ 下载文件 |
| **克隆 (Clone)** | 把远程仓库完整复制到本地 | 📋 完整复制一份 |
| **PR (Pull Request)** | 请求合并你的代码 | 📨 提交合并申请 |
| **Fork** | 复制别人的仓库到你的账号下 | 🍴 叉走别人的项目 |

### 工作流程

```
本地写代码 → git add → git commit → git push → GitHub(云端)
                                                      ↓
                                               git pull / git clone
                                                      ↓
                                                别人/其他电脑
```

---

## 4. 安装 Git

### Windows
```bash
# 方式一：winget（推荐）
winget install --id Git.Git -e --source winget

# 方式二：官网下载
# 打开 https://git-scm.com/download/win
# 下载 .exe 安装包，一路 Next 安装
```

### Mac
```bash
# 安装 Homebrew 后
brew install git

# 或者安装 Xcode Command Line Tools（自带 Git）
xcode-select --install
```

### 验证安装
```bash
git --version
# 输出类似：git version 2.45.0
```

---

## 5. 配置 Git

安装后必须配置用户名和邮箱（这些信息会记录在每次提交中）：

```bash
# 全局配置（所有仓库通用）
git config --global user.name "你的用户名"
git config --global user.email "你的邮箱@example.com"

# 配置凭证管理器（记住密码，避免每次输入）
git config --global credential.helper manager   # Windows
git config --global credential.helper osxkeychain  # Mac
```

### 查看配置
```bash
git config --global user.name
git config --global user.email
git config --global --list   # 查看所有配置
```

---

## 6. 创建仓库

### 方式一：在 GitHub 网页上创建

1. 登录 GitHub → 点击右上角 **+** → **New repository**
2. 填写信息：
   - **Repository name**：项目名称（如 `my-project`）
   - **Description**：项目描述（可选）
   - **Public / Private**：公开或私有
   - ⚠️ **不要**勾选 "Add a README file"（如果你已有本地代码）
3. 点击 **Create repository**
4. 页面会显示下一步的命令提示

### 方式二：从本地创建（已有代码）

```bash
cd 你的项目文件夹
git init                              # 初始化 Git 仓库
git add .                             # 添加所有文件
git commit -m "第一次提交"             # 提交
git branch -M main                    # 重命名分支为 main
git remote add origin https://github.com/用户名/仓库名.git
git push -u origin main               # 推送到 GitHub
```

---

## 7. 克隆仓库到本地

把 GitHub 上的项目下载到你的电脑：

```bash
# 克隆
git clone https://github.com/用户名/仓库名.git

# 进入项目
cd 仓库名

# 现在你可以修改代码了
```

### 拉取最新代码（仓库有更新时）
```bash
git pull
```

---

## 8. 提交和推送代码

这是**每天都会用到的操作**，三步走：

```bash
# 1️⃣ 添加修改到暂存区
git add .                    # 添加所有修改的文件
git add 文件名               # 只添加指定文件

# 2️⃣ 提交（在本地创建快照）
git commit -m "描述你做了什么修改"

# 3️⃣ 推送到 GitHub
git push
```

### 实际例子

```bash
# 修了一个 bug
git add .
git commit -m "修复登录按钮点击无效的bug"
git push

# 添加了一个新功能
git add .
git commit -m "添加用户头像上传功能"
git push
```

---

## 9. 常用命令速查

### 基础操作

| 命令 | 说明 |
|------|------|
| `git init` | 初始化一个新仓库 |
| `git clone <url>` | 克隆远程仓库 |
| `git status` | 查看当前文件状态 |
| `git add <文件>` | 添加文件到暂存区 |
| `git add .` | 添加所有改动文件 |
| `git commit -m "信息"` | 提交改动 |
| `git push` | 推送到远程仓库 |
| `git pull` | 拉取远程更新 |
| `git log` | 查看提交历史 |
| `git diff` | 查看文件具体改动 |

### 分支操作

| 命令 | 说明 |
|------|------|
| `git branch` | 查看所有分支 |
| `git branch <名字>` | 创建新分支 |
| `git switch <分支>` | 切换到指定分支 |
| `git switch -c <分支>` | 创建并切换到新分支 |
| `git merge <分支>` | 合并分支到当前分支 |
| `git branch -d <分支>` | 删除分支 |

### 撤销操作

| 命令 | 说明 |
|------|------|
| `git restore <文件>` | 撤销文件的修改 |
| `git restore --staged <文件>` | 取消暂存 |
| `git reset --soft HEAD~1` | 撤销最近一次 commit（保留修改） |
| `git reset --hard HEAD~1` | 撤销最近一次 commit（丢弃修改） |

### 远程仓库操作

| 命令 | 说明 |
|------|------|
| `git remote -v` | 查看远程仓库地址 |
| `git remote add origin <url>` | 添加远程仓库 |
| `git remote remove origin` | 删除远程仓库 |
| `git remote set-url origin <url>` | 修改远程仓库地址 |

---

## 10. GitHub 网页操作

### 🔍 浏览项目
- 点击仓库名进入项目
- **Code** 标签 → 查看文件结构
- 点击文件名 → 查看文件内容

### ✏️ 在线编辑
- 打开文件 → 点击右上角 ✏️ 笔图标
- 编辑完后滚动到底部 → 填写 commit 信息 → 点击 **Commit changes**

### 📝 创建 Issue（问题/建议）
- 进入仓库 → 点击 **Issues** 标签
- 点击 **New issue**
- 写标题和描述 → 提交

### 🔀 Pull Request（发起合并请求）
1. 在仓库中创建或切换到一个新分支
2. 修改代码并提交
3. 点击 **Pull requests** → **New pull request**
4. 选择要合并的分支 → 写描述 → 创建

### 👁️ 查看提交历史
- 进入仓库 → 点击 **Commits**（或时钟图标）
- 可以看到每次提交的时间、作者、内容

### ⭐ Star（收藏）
- 在仓库页面右上角点 ⭐ Star
- 相当于收藏/点赞，以后在个人主页能快速找到

### 🍴 Fork（复刻）
- 在别人仓库页面点 Fork
- 会把整个项目复制到你自己的账号下
- 你可以自由修改，不影响原项目

---

## 11. 可视化工具推荐

如果觉得命令行太复杂，可以使用图形界面工具：

| 工具 | 平台 | 特点 |
|------|------|------|
| **GitHub Desktop** | Win/Mac | 官方出品，最简洁易用 |
| **VS Code** | Win/Mac/Linux | 编辑器自带 Git 集成 |
| **Sourcetree** | Win/Mac | 功能强大，免费 |
| **GitKraken** | Win/Mac/Linux | 界面美观，部分收费 |

### GitHub Desktop 推荐
```
下载地址：https://desktop.github.com
```

安装后登录 GitHub 账号，所有操作都是点按钮完成，不需要敲命令。

---

## 🎯 实战演练：发布你的第一个项目

把上面的坦克大战推送到 GitHub：

```bash
# 1. 确保在项目文件夹
cd "C:\Users\Lenovo\Desktop\新建文件夹"

# 2. 检查状态
git status

# 3. 如果有修改，提交
git add .
git commit -m "更新游戏"

# 4. 推送
git push -u origin master
```

推送成功后在浏览器打开 `https://github.com/aura750/tank-battle` 就能看到你的项目了！

---

## 🔗 更多资源

- **Git 官方文档**：https://git-scm.com/doc
- **GitHub 官方文档**：https://docs.github.com
- **GitHub Skills（互动教程）**：https://skills.github.com
- **可视化学习 Git**：https://learngitbranching.js.org

---

> 💡 **Tip**：GitHub 上几乎所有操作都可以撤销，所以不用害怕犯错，大胆尝试！
