---
title: "Git 原理详解"
date: 2025-04-11T08:59:53+08:00
lastmod: 2025-04-24T09:42:56+08:00
description: "一、Git 内部原理：从 .git 到 DAG 一句话先印象 ：Git 并不是简单地“存文件”，而是“存快照 + 指针”，所有操作都是在改动一个内容寻址（Content‑addressed）的 有向无环图（DAG） 。 | 概念 | 作用 | 小贴士 | | ------------ | --------------------------------..."
categories: ["开发"]
tags: []
draft: false
toc: true
legacyId: 218
legacyFeatured: false
legacyTop: false
---
## 一、Git 内部原理：从 `.git` 到 DAG

> **一句话先印象**：Git 并不是简单地“存文件”，而是“存快照 + 指针”，所有操作都是在改动一个内容寻址（Content‑addressed）的 **有向无环图（DAG）**。



| 概念         | 作用                                                     | 小贴士                         |
| ------------ | -------------------------------------------------------- | ------------------------------ |
| **Blob**     | 文件内容快照，文件名/路径不包含其中                      | 内容相同＝哈希相同，天然去重   |
| **Tree**     | 目录；记录了子目录/文件名 → 对应哈希                     | 就像 Linux inode               |
| **Commit**   | 指针+元数据：root tree、父指针、作者、提交信息           | 父指针让 commits 串成一条线/网 |
| **Tag**      | 给某个对象（常是 commit）起“永久别名”；轻量或带签名      | 版本发布必备                   |
| **Ref**      | 可变指针，`refs/heads/feature`、`refs/tags/v1.0`、`HEAD` | HEAD 是“当前分支的别名”        |
| **Index**    | 暂存区；一次提交的“预览”                                 | 修改→add→commit 三段式         |
| **Packfile** | 压缩后的对象集合，减少磁盘 + 提高 clone/pull 速度        | `git gc` 触发                  |

### 1. 哈希寻址：SHA‑1 / SHA‑256

- **存储**：对象内容 → zlib 压缩 → 算哈希 → 以哈希为文件名存到 `.git/objects/xx/……`
- **好处**：① 快照去重；② 完整性校验；③ DAG 上天然防篡改。
- **SHA‑1 碰撞**：Git 2.29+ 支持 SHA‑256 仓库，CLI 参数 `--object-format=sha256`。

### 2. 三工作区

```pgsql
工作区（Working Directory）   ←→   Index（Stage）   ←→   本地仓库（.git 对象库）
          edit / rm / mv                add                        commit
```

- `git status` 同时比较 **工作区 vs Index**、**Index vs HEAD** 两层差异。
- **删文件 ≠ git rm**：如果你手动 `rm file` 只是改了工作区；`git rm` 会同时更新 Index。

### 3. 分支与 HEAD

- 本质：分支名字（如 `main`）只是 `.git/refs/heads/main` 里的一串 40 位哈希。
- **创建分支几乎 0 成本**：新建一个指针文件。
- **快进 (fast‑forward)**：目标分支直接把指针移动到更靠后的 commit，无需新 commit。

### 4. 合并与重写历史



| 操作              | 原理                                                         | 适用场景                   |
| ----------------- | ------------------------------------------------------------ | -------------------------- |
| `git merge`       | 创建一个新的 merge‑commit，父指针有两个                      | 公共分支历史保留轨迹       |
| `git rebase`      | 复制一串提交、改写父指针，使之看似“从别的基底长出”           | 私人分支，提交记录线性好读 |
| `git cherry‑pick` | 选取一个 commit 应用到当前 HEAD                              | 打补丁、跨分支 back‑port   |
| `git reset`       | 移动 **当前分支指针**；`--soft/--mixed/--hard` 控制 index/工作区同步 | 回到过去、撤销错误         |
| `git reflog`      | HEAD & 各分支移动历史的“黑匣子”                              | 误删分支、commit 也能找回  |

------

## 二、常用命令解析：从入门到进阶

### 1. 初始化与克隆

```bash
git init                 # 把当前文件夹变成仓库
git init --bare repo.git # 纯服务器端裸仓库
git clone <url> [dir]    # 克隆远程；自动创建 origin
git clone --depth=1 ...  # 浅克隆，只拿最近提交
```

### 2. 基本三板斧



| 步骤     | 命令                           | 小窍门                        |
| -------- | ------------------------------ | ----------------------------- |
| 查看状态 | `git status -sb`               | `-s` 简洁、`-b` 显示分支指针  |
| 暂存改动 | `git add <file>` / `-p` 交互式 | 忘记 add? `git commit -a`     |
| 提交     | `git commit -m "feat: ..."`    | `--amend` 修改上一条信息/内容 |

### 3. 查看历史 & 差异

```bash
git log --oneline --graph --decorate --all   # 图示所有分支
git log -p <file>                            # 指定文件演变
git diff HEAD~3..HEAD                        # 两端差异
git diff --staged                            # index vs HEAD
git blame <file> -L 20,40                    # 第20-40行是谁改的
git bisect start bad HEAD good v1.0          # 二分定位 bug 引入提交
```

### 4. 分支工作流

```bash
git branch -vv             # 列表 + 上游信息
git switch -c feature-x    # 新分支（推荐新命令，替代 checkout）
git merge main             # 合并 main → feature-x
git rebase main            # 或者 rebase（私有历史）
git push -u origin feature-x
```

**冲突解决**：编辑文件标记区 `<<<<<<<` → `=======` → `>>>>>>>`，再 `add` + `commit`.

### 5. 远程同步



| 场景         | 命令                                  | 说明                        |
| ------------ | ------------------------------------- | --------------------------- |
| 抓取但不合并 | `git fetch [origin]`                  | 保持本地 clean              |
| 抓取并合并   | `git pull --ff-only` / `--rebase`     | 与团队约定                  |
| 推送         | `git push origin main`                | `--force-with-lease` 更安全 |
| 变基后推送   | `git push --force-with-lease`         | 始终首选，不要裸 `--force`  |
| 多上游       | `git remote add upstream <url>`       | fork 场景常用               |
| 删除远程分支 | `git push origin --delete old-branch` | 本地别忘了 `-d`             |

### 6. 标签管理

```bash
git tag -a v2.0 -m "release 2.0"          # 带注释 + 可 GPG 签名
git push origin v2.0                      # 单个推
git push origin --tags                    # 全推
git show v2.0                             # 查看指向的对象
```

### 7. 临时现场：Stash

```bash
git stash push -m "wip: debug"            # 保存工作区 & index
git stash list                            # 查看栈
git stash apply stash@{1}                 # 套用某条（不删除）
git stash pop                             # 套用并出栈
```

### 8. 清理 & 优化

```bash
git gc --aggressive --prune=now  # 打包对象、删除悬挂
git clean -xdf                   # 清理未跟踪文件（慎用）
```


## 三、常见疑难解法



| “惨案”                        | 速救指令                                           | 思路              |
| ----------------------------- | -------------------------------------------------- | ----------------- |
| `git push` 被拒绝：历史不一致 | `git pull --rebase` → 解决冲突 → 再推              | 确保线性          |
| 误 `git reset --hard`         | `git reflog` 找 commit → `git reset --hard <hash>` | reflog 万能懊悔药 |
| 合并一堆“合并提交”太乱        | `git rebase --interactive --rebase-merges`         | 把 DAG 拉直       |
| 删除了远程 tag                | `git push origin :refs/tags/v1.0`                  | ":" 前缀＝删除    |

------

## 四、命令速查表

```text
# 建仓 & 克隆
git init | clone

# 查看
status | log | diff | show | blame

# 提交流
add | commit | reset | revert | restore | stash

# 分支
branch | switch | merge | rebase | cherry-pick | reflog

# 远程
remote | fetch | pull | push | tag

# 调试
bisect | blame | worktree add
```


## 五、推荐学习路径

1. **动手实验**

   ```bash
   mkdir play && cd play && git init
   echo foo > a.txt && git add . && git commit -m "first"
   echo bar >> a.txt && git commit -am "second"
   git cat-file -p HEAD            # 看 commit 内部
   git cat-file -p <tree-hash>     # 看 tree
   ```

   亲眼看对象、树与提交的关系，印象最深。

2. **再读官方 Pro Git**（中文版）

   - 第 2 章：基础
   - 第 9 章：Git 内部原理
      有框架后复读更轻松。

3. **团队工作流实践**

   - GitHub Flow / GitLab Flow / trunk‑based，总结优缺点
   - 钩子（hooks）+ CI/CD 自动化

4. **底层 digging（可选）**
    查看 `Documentation/technical/*.txt`、阅读 `sha1dc`、`packfile.c` 源码。


### 结语

Git 的强大不在于“记住 100 条命令”，而是理解它把世界建模为 “内容寻址的 DAG + 可变引用”。只要抓住 **对象 → 引用 → 命令是指针操作** 这一条主线，新指令都能类推出来。祝编码愉快，永远不再害怕 “Detached HEAD”！
