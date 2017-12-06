> 主要思路是利用`ubuntu`镜像加上`gethpbft`的可执行文件再加上`gethpbft`的配置文件生成一个新的镜像。
# 一、创建运行gethpbft/test容器
```
sudo docker run -i -t gethpbft/test /bin/bash
```
# 二、删除项目
首先删除原来放进去的`gethpbft`文件夹、安装`go`时的相关文件夹：
```
root@5a4c55d180ce:~# rm -rf gopath/
root@5a4c55d180ce:/usr/lib# rm -rf go
root@5a4c55d180ce:/usr/lib# rm -rf go1
root@5a4c55d180ce:/usr/lib# rm -rf go1.6
root@5a4c55d180ce:/usr/lib# rm -rf go1.9.2.linux-amd64.tar.gz 
```

# 三、下载可执行文件
这里直接下载了`gethpbft`编译后生成的可执行文件和`core.yaml`、`config.yaml`两个可执行文件
```
git clone https://github.com/Agzs/geth-pbft-exe.git
```
其中还包括一个脚本文件`install.sh`，它实现的功能是让可执行文件能够找到配置文件，并且不需要`GOPATH`去找到配置文件
```
cd geth-pbft-exe
chmod 777 install.sh
sudo ./install.sh
```
`/usr/local/geth-pbft`下放的是所有的可执行文件，`/root/.geth-pbft`下放的是两个配置文件。修改.bashrc文件，以便可执行文件全局可用：
```
vim .bashrc
export PATH=$PATH:"/usr/local/geth-pbft"
source .bashrc
```
# 四、