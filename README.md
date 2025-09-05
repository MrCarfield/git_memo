# git_memo
git命令备忘录


# git常用命令:

### 基本命令

#### **初始化仓库**

```bash
git init
```

用于在当前目录初始化一个新的 Git 仓库。

#### **查看仓库状态**

```bash
git status
```

查看当前工作区和暂存区的状态。

#### **添加文件到暂存区**

```bash
git add <file>
git add .
```

`git add <file>` 用于将指定文件添加到暂存区，`git add .` 将所有修改的文件添加到暂存区。

#### **提交更改**

```bash
git commit -m "commit message"
```

提交更改并附上说明文字。

#### **查看提交历史**

```bash
git log
```

查看提交的历史记录。

#### **查看文件差异**

```bash
git diff
```

查看工作区与暂存区之间的差异。

#### 连接远程仓库

1. **添加远程仓库**
    如果你已经有本地仓库，并且想将其连接到远程仓库，可以使用以下命令：

   ```
   git remote add origin <repo-url>
   ```

   其中 `<repo-url>` 是你的远程仓库的 URL。例如：

   ```
   git remote add origin https://github.com/username/repository.git
   ```

2. **查看远程仓库**
    查看当前配置的远程仓库：

   ```
   git remote -v
   ```

3. **修改远程仓库 URL**
    如果你需要修改远程仓库的 URL（例如更换了 Git 仓库地址），可以使用：

   ```
   git remote set-url origin <new-repo-url>
   ```

4. **推送到远程仓库**
    将本地的代码推送到远程仓库：

   ```
   git push origin <branch-name>
   ```

5. **拉取远程仓库的更新**
    从远程仓库拉取最新的更改并合并到本地：

   ```
   git pull origin <branch-name>
   ```

------

#### 克隆远程仓库

```bash
git clone <repo-url>
```

### 分支管理

#### **创建新分支**

```bash
git branch <branch-name>
```

创建一个新的分支。

#### **切换分支**

```bash
git checkout <branch-name>
```

#### **创建并切换分支**

```bash
git checkout -b <branch-name>
```

#### **合并分支**

```bash
git merge <branch-name>
```

#### **查看分支**

```bash
git branch
```

#### 删除分支

1. **删除本地分支**
    如果你想删除本地分支，可以使用以下命令：

   - 如果分支已经合并，可以使用：

     ```
     git branch -d <branch-name>
     ```

   - 如果分支没有合并，强制删除分支：

     ```
     git branch -D <branch-name>
     ```

2. **删除远程分支**
    要删除远程仓库中的分支，可以使用：

   ```
   git push origin --delete <branch-name>
   ```

3. **删除远程跟踪分支**
    如果本地已经删除了远程分支，但远程跟踪分支仍然存在，可以清理本地的远程引用：

   ```
   git fetch -p
   ```

#### **修改当前分支的名称**

如果你正在工作在当前分支，并且想重命名它，可以按照以下步骤进行：

##### 重命名当前分支

```
git branch -m <new-branch-name>
```

这将把当前分支改名为 `<new-branch-name>`。

例如，将当前分支重命名为 `feature/new-feature`：

```
git branch -m feature/new-feature
```

#####  推送新分支到远程并删除旧分支

重命名本地分支后，接下来你可以推送这个新分支到远程仓库，并删除远程仓库中旧的分支：

```
git push origin -u <new-branch-name>   # 推送新分支到远程并设置跟踪
git push origin --delete <old-branch-name>  # 删除远程的旧分支
```

如果你已经推送了旧分支到远程仓库，`--delete` 会将远程仓库的旧分支删除。

####  **修改非当前分支的名称**

如果你想重命名一个非当前分支（例如你想改 `feature/old-name` 为 `feature/new-name`），你需要先切换到其他分支，再进行重命名操作：

#####  切换到其他分支

```
git checkout <some-other-branch>
```

然后再进行分支重命名：

#####  重命名目标分支

```
git branch -m <old-branch-name> <new-branch-name>
```

例如，将 `feature/old-name` 重命名为 `feature/new-name`：

```
git branch -m feature/old-name feature/new-name
```

#####  推送新分支到远程并删除旧分支

```
git push origin <new-branch-name>
git push origin --delete <old-branch-name>
```

####  **注意事项**

- **重命名本地分支**：分支名改了，本地分支的历史和提交内容不会丢失，只是分支名变了。
- **远程分支同步**：如果你已经将重命名的分支推送到远程仓库，记得删除旧的远程分支，否则远程仓库里会有两个同名的分支，可能会引起混淆。

### 标签操作

1. #### **查看所有标签**

   ```bash
   git tag
   ```

2. #### **创建标签**

   ```bash
   git tag <tag-name>
   ```

3. #### **推送标签到远程**

   ```bash
   git push origin <tag-name>
   ```

4. #### **删除本地标签**

   ```bash
   git tag -d <tag-name>
   ```

### 其他常用命令

#### **撤销修改**

- 撤销已暂存的文件：

  ```bash
  git reset <file>
  ```

- 撤销工作区修改：

  ```bash
  git checkout -- <file>
  ```

#### **重新提交**

```bash
git commit --amend
```

修改最近的一次提交。

#### **查看文件历史**

```bash
git blame <file>
```



------

#### **从暂存区删除文件（保持工作区修改）**

如果你只想取消暂存区的修改，但保持工作区中的更改（即文件的修改仍然存在，但不会被提交），可以使用：

```
git reset <file>
```

例如，如果你已经暂存了一个文件 `example.txt`，但决定取消暂存这个文件，可以运行：

```
git reset example.txt
```

这会将文件从暂存区移除，但文件的修改会保留在工作区。

#### **撤销所有暂存的更改（保持工作区修改）**

如果你想取消所有已暂存的更改，可以使用以下命令：

```
git reset
```

这会将所有已暂存的文件移出暂存区，保持文件的修改在工作区。

#### **完全删除工作区的更改（不保留修改）**

如果你想丢弃所有修改（即不保留工作区的任何更改），并将文件恢复到最新提交的状态，可以使用以下命令：

```
git checkout -- <file>
```

这将撤销文件的所有更改，并将文件恢复为最后一次提交时的状态。

如果你想删除所有文件的修改，可以使用：

```
git checkout -- .
```

这会将工作区中所有文件恢复为最近提交的状态，所有未提交的更改将丢失。

####  **删除所有文件的修改（包括暂存的内容）**

如果你希望删除所有暂存区和工作区的修改，并恢复到上次提交的状态，可以执行：

```
git reset --hard
```

注意：这会**永久删除**所有工作区和暂存区的修改，所以使用时要小心。
