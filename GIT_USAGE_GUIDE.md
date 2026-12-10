# Git & GitHub 常用操作手册

本手册面向日常在本仓库中记录学习笔记、更新文档的常见操作，按场景整理，忘记时直接照着执行即可。

---

## 一、先记住一个流程

把本地改动传到 GitHub，本质上只有 **3 步（加上查看状态共 4 个命令）**：

```text
工作区（你改的文件）
   │
   ▼  git add <文件或目录>      （放进暂存区：准备要提交哪些改动）
暂存区
   │
   ▼  git commit -m "说明"     （正式打包记录到本地仓库）
本地仓库
   │
   ▼  git push                 （上传到 GitHub 远程仓库）
GitHub 仓库
```

---

## 二、最常用场景：新增或修改文件并提交到 GitHub

进入仓库目录 `/home/k/SOC_SDK/gitdoc` 后，按顺序执行：

### 1. 查看当前状态（推荐每次先看一眼）
```bash
git status
```
- **红色文件名**：有新增或修改，但还没执行 `git add`。
- **绿色文件名**：已经执行 `git add`，等待 `git commit`。
- **nothing to commit, working tree clean**：本地和仓库完全一致，没有待提交内容。

### 2. 把改动加入暂存区
```bash
# 方式 A：只添加指定目录或文件（推荐，不容易误传）
git add Daily_logs/

# 方式 B：添加当前目录下所有新增和修改的文件
git add .
```
> **注意**：Git 不会单独跟踪**空文件夹**，文件夹里至少要有一个文件（例如 `day3.txt`）才能被提交。

### 3. 提交到本地仓库
```bash
git commit -m "在这里写本次修改的简短说明"
```
> 每次提交都需要写 `-m "..."` 说明这次改了什么，方便日后查看历史记录。

### 4. 推送到 GitHub
```bash
git push
```
> 如果是首次推送新分支，或需要明确指定远程和分支，可以写：`git push origin main`。

### 完整示例（以提交 `Daily_logs` 为例）
```bash
cd /home/k/SOC_SDK/gitdoc
git status
git add Daily_logs/
git commit -m "新增 Daily_logs 及 day3 日志"
git push
```

---

## 三、日常高频命令速查

| 我想做什么 | 执行命令 | 说明 |
| :--- | :--- | :--- |
| 查看哪些文件有改动 | `git status` | 最常用，不会修改任何文件 |
| 查看具体改了哪几行 | `git diff` | 查看还没 `git add` 的文本差异 |
| 查看最近的提交历史 | `git log --oneline -n 10` | 显示最近 10 条提交记录，按 `q` 退出 |
| 把 GitHub 最新内容拉回本地 | `git pull` | 比如在网页端编辑过文件，或换了电脑后同步 |
| 查看关联的远程仓库地址 | `git remote -v` | 确认当前对应哪个 GitHub 仓库 |

---

## 四、不小心操作错了怎么救

### 1. `git add` 加错了文件，想撤出暂存区（保留文件内容）
```bash
git restore --staged <文件路径>
```
> 只是取消“准备提交”的状态，你写的内容不会丢失。

### 2. 还没 `git add`，想彻底放弃某个文件的修改
```bash
git restore <文件路径>
```
> **警告**：这会把该文件恢复到上次提交时的样子，未保存的修改会丢失，使用前确认好。

### 3. `git commit` 的说明写错了（还没执行 `git push`）
```bash
git commit --amend -m "修改后的正确说明"
```

### 4. `git push` 时提示被拒绝（通常因为 GitHub 上有本地没有的新提交）
先拉取合并再推送：
```bash
git pull
git push
```

---

## 五、本仓库基本信息备忘

- **本地目录**：`/home/k/SOC_SDK/gitdoc`
- **主分支名**：`main`
- **远程仓库**：`origin`（`git@github.com:XHYPLus/studydoc.git`）
