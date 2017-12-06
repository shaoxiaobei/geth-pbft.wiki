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
# 四、新建账户，初始化私有链
新建四个文件夹，存放不同容器的区块链数据，并且新建四个账户，初始化私有链，步骤参考[这里](https://github.com/shaoxiaobei/geth-pbft/wiki/%E6%93%8D%E4%BD%9C%E6%AD%A5%E9%AA%A4)

我新建的四个账户地址为：

signer0：eda7776fb2a7f90819fd0c045a0b6f5f665ced78

signer1：c477c5e077fba41c3cd4d11306b83099376791e2

signer2：99edfd7906c30377ece3507d7ac407d0b77bd79f

signer3：8a4a012292f5af088f3581283025a9511fdbc934
# 五、提交新镜像
```
xiaobei@xiaobei-Inspiron-3668:~$ sudo docker commit 3e1d620879f7 gethpbft/test:new
sha256:b3e085a5a71195d8a77bf5c39b9bbc0b6a4524e0a009a03a38043c23ec7bd264
```
