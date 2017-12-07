# 一、初始化git仓库
先在本地新建一个文件夹，里面存放想要上传到git仓库的文件，然后执行
```
xiaobei@xiaobei-Inspiron-3668:~/test$ git init
已初始化空的 Git 仓库于 /home/xiaobei/test/.git/
```
# 二、添加一个新的远程仓库
```
git remote add origin https://github.com/shaoxiaobei/geth-pbft.git
```
# 三、查看当前未提交文件的状态以及分支
```
xiaobei@xiaobei-Inspiron-3668:~/test$ git status
位于分支 master

尚无提交

未跟踪的文件:
  （使用 "git add <文件>..." 以包含要提交的内容）

	Dockerfile
	docker-compose.yml
	modify.py
	password
	pathh.env

提交为空，但是存在尚未跟踪的文件（使用 "git add" 建立跟踪）
```
# 四、提交文件
添加要提交的文件
```
git add --all
```
这里加上`--all`是表示要提交当前文件夹下的所有文件，也可以有选择的提交某些文件，如：
```
xiaobei@xiaobei-Inspiron-3668:~/test$ git add docker-compose.yml
```
为所有新加的文档增加一个`commit`的描述信息：
```
 git commit -m "开启gethpbft四个节点"
```
# 五、将文件提交到远程分支
```
git push origin master
```
> 如果远程分支上的文件已经做出更改而本地的文件却没有更改的话，需要先把远程的更改`pull`到本地：
```
xiaobei@xiaobei-Inspiron-3668:~/test$ git pull origin master
remote: Counting objects: 6, done.
remote: Compressing objects: 100% (2/2), done.
remote: Total 6 (delta 0), reused 0 (delta 0), pack-reused 4
展开对象中: 100% (6/6), 完成.
来自 https://github.com/shaoxiaobei/geth-pbft
 * branch            master     -> FETCH_HEAD
   4eae7f3..79ad8e0  master     -> origin/master
Merge made by the 'recursive' strategy.
 README.md | 10 ++++++++++
 1 file changed, 10 insertions(+)
 create mode 100644 README.md
```
>当本地文档和远程的文档没有差别时便可重新从本地提交文档到远程分支。