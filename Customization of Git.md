# Usage of Git and Github #
## 这是我自己通常使用 Git 来创建维护一个项目的基本过程 ##
### 这种自定义的方式是非常简单，同时会有一定危险性，但项目前期是不用担心 ###
1. 首先在 Github 上创建 / 新建一个 repository
	``这个作为 远程仓库``
2. 再在电脑本地创建一个项目文件夹 建议与上述 repository 同名
	~~***若本地已存在文件，这里建议将文件拷至其他目录下，执行操作 4.3 后在拷回来***~~
	``这个作为 本地仓库``
3. 打开 Git Bash 在命令行界面下进行 Git 操作
``这里 Windows 下 我利用本身 命令行 Cmder 下进行进一步操作``
	1. 键入 ssh-agent bash
	2. 键入 ssh-add "~\Git\.ssh\id_rsa"
``以上操作时利用 bash 代理 同时添加 ssh 私钥``
4. 然后 cd 到上述项目文件夹下
	1. 键入 git init
	``先在本地进行初始化``
	2. 键入 git remote add origin .git (Github 里的 git 地址 ？)
	``将 git 地址对应 repository 添加远程仓库``
	3. 键入 git pull origin master	~~**这一步很重要**~~
	``将 远程仓库 "拉" 下来 为的是 将本地仓库与远程仓库内部保持一致``
	``因为 远程仓库在创建时 不是个空的 仓库 Github 本身会让你创建一些说明 OR 忽略文件``
5. 以上几步就能很好地创建 / 新建一个仓库 [此时 : 远程 与 本地 已经同步]
6. 以后在本地 增删改 文件
	1. 键入 git diff
	``将 比较此时仓库状态与上一状态进行 简单比较``
	2. 键入 git add .
	``将 有关变化文件 添加准备提交``
	3. 键入 git commit -m"本次提交大致说明"
	``提交并修改了本地项目状态``
	4. 键入 git push origin master
	``上述操作会将提交修改后的本地项目状态上传至 Github``
7. 此时 Browser 打开对应 repository 即可 WYSIWYG