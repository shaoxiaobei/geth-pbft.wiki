# 方案一 
1、创建镜像，把`geth-pbft`项目复制到`Dockerfile`所在的目录下

问题：编译过程中需要用到的`/usr/bin/ld/librocksdb`共享库如何放到`docker`镜像里？

2、假设生成镜像成功，那么：

问题：如何获取编译`geth-pbft`获得的可执行文件来执行`puppeth`（创建私有链）、`geth`（为四个容器初始化私有链，然而此时容器还未创建成功）等指令？

# 方案二
1、下载`ubuntu`镜像，对该镜像做出更改，为`geth-pbft`项目做环境准备。

2、然后把`geth-pbft`项目复制到`Dockerfile`所在的目录下

