`git init`把目标变成git可以管理的仓库

`git add readme.txt`add可以一次性add多次

`git status`看仓库当前的状态

`git diff`查看修改内容

`git log`查看历史记录

`git` `log` `--pretty=oneline` 简化信息，显示版本号

HEAD：当前版本

HEAD∧:上一版本

HEAD∧∧：上上版本

HEAD~100：前100

git reset --hard +版本号 回退

`git flog` 记录每一次命令和commit id

也可用commit id 来进行回退



## 工作区和暂存区

工作区：目录

工作区有一个隐藏目录git是GIT的版本库

git：

- stage：暂存区
- master：HEAD

## 撤销修改

`git checkout -- <file> `丢弃工作区的修改

姿修改后未被放到暂存区，撤销修改就回到和版本库一模一样的状态

添加到暂存区后又做了修改，撤销修改就回到添加到暂存区的状态

当有错误并提交了之后用 

`git reset HEAD <file>` 把修改撤销

先手动删除文件，然后用使用git rm <file>和git add <file>的使用是一样的

创建的.ssh文件中有两个文件，id_rsa是私钥id_rsa.pub是公钥

将远程库和本地库关联时，先在github上建立属于本地库电脑的密钥

再用git remote add origin git @github.com:michaelliao/gitskills.git

`git checkout -b dev #switch to a new branch 'dev'#`m 

`git branch dev :#produce a new branch #`

`git branch # check the branch#`

快进模式合并到mater分支：git merge dev

dev相当于一个指针，合并完成时是让master指向dev的指针删去dev

创建并切换到新的dev分支：git switch -c dev

删除分支： git branch - d featurel

用--no--ff方式的git merge

bug 分布：git 提供stash功能，将当前工作现场储存，等修复bug后继续工作

## 多人协作

查看远程库详细信息：git remote -v

master：主分支，需要时刻与远程同步

dev：需要时刻与远程同步

bug：不需要时刻与远程同步

feature：可推可不推



<!--两用户同时修改同一提交在同一分支，先用git pull抓取远程信息，若出错则指定本地dev分支与远程origin/dev分支的链接-->

`git branch --set-upsteam-to=origin/dev dev`



rebase操作：把本地未push的分支提交历史整理成直线，目的是使得我们在查看历史提交的变化时更容易



## 标签

#### 创建标签

-a 指定标签名

-m 指定说明文字

`git show <tagname>`看到说明文字

#### 操作标签

`git tag -d <tagname>`

推送：`git tag -d <tagname>`

一次性推送尚未推送到远程的本地标签：`git push origin --tags`

标签已推送到远程要删除则先从本地删除：`git tag -d v0.9`

再从远程删除，删除命令也是push：`git push origin :refs/tags/v0.9`

本地库可同时关联多个远程库，但必须给远程库起的默认名不同

## 自定义git

`git config --global color.ui true`让git显示不同的颜色

## 配置别名

`git config --global alias <新名> <旧名>`

`git config --global alias <新名> '<旧语句>'`