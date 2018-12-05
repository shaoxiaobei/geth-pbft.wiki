# 一、安装golang
```
$ sudo apt-get update
```
在安装`git`的时候会有缺少依赖包的错误，所以先执行以下以下指令安装所有依赖包：
```
$ sudo apt --fix-broken install
```
安装`git`、`golang`：
```
$ sudo apt-get install git
$ sudo apt-get install golang
```
# 二、配置GOPATH
```
$ sudo gedit ~/.profile
```
在文件的最后添加：
```
export GOPATH=$HOME/gopath
export PATH=$PATH:$GOPATH/bin
```
我的`geth-pbft`项目的工作区间名为`gopath`，放在了`/home`目录下,`GOPATH`后面跟的是你项目的工作区间。

使文件立即生效：`$ source ~/.profile`

在`/etc/environment`文件里也设置以下`gopath`,否则会出现`sudo go env`和`go env`中`GOPATH`不一致的情况，最终导致使用`sudo go install -v ./...`进行编译的时候报错。
# 三、安装delve
```
go get github.com/derekparker/delve/cmd/dlv
```
使用`delve`可以进行`golang`代码的调试。
> `go`三条指令的区别：

> `go build`：编译出可执行文件

> `go install`: 编译出可执行文件并把它放入`$GOPATH/bin`目录下

> `go get`:`git clone`+`go install`
# 四、安装vscode
到`vscode`的官网下载安装包，解压即可：
```
$ cd Download
$ dpkg -i code_xxxxx.deb
（注：第二行输完code后按tab键就可自动补全）
```
# 五、安装librocksdb.so.4.1的共享库
在编译`geth-pbft`的时候会报`找不到 -lrocksdb`的错误，所以需要安装`librocksdb.so.4.1`的共享库:

首先获得`rocksdb`
```
$ git clone https://github.com/facebook/rocksdb.git
```
切换到4.1.fb分支，编译:
```
cd rocksdb
git checkout 4.1.fb
make shared_lib
```
把`.so`文件拷贝到`/usr/local/lib`目录:
```
cp librocksdb.so /usr/local/lib
cp librocksdb.so.4 /usr/local/lib
cp librocksdb.so.4.1 /usr/local/lib
cp librocksdb.so.4.1.0 /usr/local/lib
```
共享库文件安装到了/usr/local/lib(很多开源的共享库都会安装到该目录下)或其它"非/lib或/usr/lib"目录下, 那么在执行ldconfig命令前, 还要把新共享库目录加入到共享库配置文件/etc/ld.so.conf中, 如下:
```
sudo cat /etc/ld.so.conf
sudo echo "/usr/local/lib" >> /etc/ld.so.con
```
运行`ldconfig`:
```
sudo ldconfig
```
可能会提示`/sbin/ldconfig.real: /usr/local/lib/librocksdb.so.4.1 is not a symbolic link`，但是`geth version`已经可以正常运行了。

执行完之后还是报错：
```
/usr/lib/go-1.8/pkg/tool/linux_amd64/link: running gcc failed: exit status 1
/usr/bin/ld: 找不到 -lz
/usr/bin/ld: 找不到 -lbz2
/usr/bin/ld: 找不到 -lsnappy

```
这表示找不到库文件，系统没有安装相应的库，我们把相应的库装上即可.找不到`-lxxxx`就表示系统没有安装`libxxxx`的函式库，解决方法如下：
```
sudo apt-get install libz-dev
sudo apt-get install libbz2-dev
sudo apt-get install libsnappy-dev
sudo apt-get install librocksdb-dev
```
