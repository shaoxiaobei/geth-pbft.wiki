如果本地和远程都修改了同一个文件，就会报如下错误：
```
error: Your local changes to the following files would be overwritten by merge:
        7-ImplementationandPerformanceEvaluation.tex
Please commit your changes or stash them before you merge.
```
如果想保留刚才本地修改的代码，并把git服务器上的代码pull到本地（本地刚才修改的代码将会被暂时封存起来），执行如下操作：
```
git stash  
git pull origin master  
git stash pop
```
如果有冲突，找到`7-ImplementationandPerformanceEvaluation.tex`这个文件，解决完冲突之后使用add，commit，push 命令即可更新本地代码到服务器了。
如此一来，服务器上的代码更新到了本地，而且本地修改的代码也没有被覆盖。