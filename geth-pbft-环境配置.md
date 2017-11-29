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
# 五、vscode插件安装
