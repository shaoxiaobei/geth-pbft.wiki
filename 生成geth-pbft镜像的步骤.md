# 主要思路
生成`geth-pbft`的主要思路是首先下载`ubuntu`的镜像，在该镜像上对`geth-pbft`的运行环境进行配置，然后编写`dockerfile`，把`geth-pbft`这个项目放在`ubuntu`镜像里。
# 一、docker的安装与配置
1、安装`docker`
```
sudo apt install curl
curl -fsSL https://get.docker.com/ | sh
```
2、设置`docker`加速器
注册[阿里云容器服务](https://cr.console.aliyun.com/?spm=5176.100239.blogcont29941.12.6JoD8y#/accelerator)，点击左侧的容器镜像服务，按照右侧黑色框里的指令来配置镜像加速器。我的是：
```
sudo mkdir -p /etc/docker
sudo tee /etc/docker/daemon.json <<-'EOF'
{
  "registry-mirrors": ["https://ylc3iksr.mirror.aliyuncs.com"]
}
EOF
sudo systemctl daemon-reload
sudo systemctl restart docker
```
3、修改docker服务配置
```
sudo vi /etc/default/docker
```
修改`DOCKER_OPTS`:`DOCKER_OPTS="$DOCKER_OPTS -H tcp://0.0.0.0:2375 -H unix:///var/run/docker.sock --api-cors-header='*'"`
重启`docker`:
```
sudo systemctl daemon-reload
sudo systemctl restart docker
```
4、安装`docker-compose`

Docker-compose是支持通过模板脚本批量创建Docker容器的一个组件。在安装Docker-Compose之前，需要安装Python-pip，运行脚本:
```
sudo apt-get install python-pip
```
安装完成后，接下来从`DaoClound`安装`docker-compose`，运行脚本：
```
$curl -L https://get.daocloud.io/docker/compose/releases/download/1.10.1/docker-compose-`uname -s`-`uname -m` > ~/docker-compose 
$sudo mv ~/docker-compose /usr/local/bin/docker-compose 
$chmod +x /usr/local/bin/docker-compose
```
# 二、ubuntu镜像下载与环境配置
1、ubuntu镜像下载

`ubuntu`的`Docker`镜像是在[docker hub](https://hub.docker.com/_/ubuntu/)上，直接`pull`下来即可：
```
sudo docker pull ubuntu
```
运行`docker images`命令，可以看到我们准备好的镜像：
```
xiaobei@xiaobei-Inspiron-3668:~$ sudo docker images
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
ubuntu              latest              20c44cd7596f        12 days ago         123MB
```
2、创建运行一个容器
```
sudo docker run -i -t ubuntu /bin/bash
```
接下来就按照[环境准备](https://github.com/shaoxiaobei/geth-pbft/wiki/geth-pbft-%E7%8E%AF%E5%A2%83%E9%85%8D%E7%BD%AE)的步骤来搭建环境即可。

在设置`GOPATH`的时候要对`/.profile`文件做出更改，由于镜像中没有安装`vim`,所以我们要先安装`vim`,再对文件做出更改：
```
apt-get install vim
```
3、拷贝项目到容器

容器的环境配好之后，下面将本地的项目拷贝到容器里：

首先获取容器的名称,然后执行指令：
```
xiaobei@xiaobei-Inspiron-3668:~$ sudo docker ps
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES
ad6d7bae6b5d        ubuntu              "/bin/bash"         2 hours ago         Up 2 hours                              vigilant_banach
xiaobei@xiaobei-Inspiron-3668:~$ sudo docker cp /home/xiaobei/gethpbft vigilant_banach:/root
```
4、编译`geth-pbft`

在容器里编译`geth-pbft`时会报错：
```
interfaces.go:21:2: cannot find package "context" in any of:
	/usr/lib/go-1.6/src/context (from $GOROOT)
	/root/gopath/src/context (from $GOPATH)
```
说是缺少`context`包，这是因为我们使用`apt-get`命令安装的`go`是`go1.6`版本，而`context`包是在`go1.7`之后的版本里才正式列入官方库中，所以我们要手动更新一下`go`的版本（参考[这里](http://blog.csdn.net/zdyueguanyun/article/details/64904703)的更新步骤）。~由于安装包下载时间过长，所以我直接从主机上把`go1.8`替换到了容器里：~

~为了避免中间过程出错，我先更改了容器里`go`涉及文件夹的名字，避免和`go1.8`的冲突，而不是删除他们~
```
cd /usr/lib
mv go go1
mv go-1.6 go1.6
cd /usr/bin
mv go go1
mv gofmt gofmt2
```
~然后把主机上的文件拷贝到容器里：~
```
sudo docker cp /usr/lib/go vigilant_banach:/usr/lib
sudo docker cp /usr/lib/go-1.8 vigilant_banach:/usr/lib
sudo docker cp go vigilant_banach:/usr/bin
sudo docker cp gofmt vigilant_banach:/usr/bin
```
~这时候再查看go版本就是1.8了。~

上述方法是不可行的，由于网速太慢，暂不手动升级，这里直接把编译好的可执行文件放到了容器的`geth-pbft`里。

5、新镜像生成

使用`docker commit`命令进行提交即可，`gethpbft/test`是目标镜像仓库和镜像名
```
xiaobei@xiaobei-Inspiron-3668:~$ sudo docker commit ad6d7bae6b5d gethpbft/test
sha256:a77d27a0d4d91925844b31edf941ab5a46ba9dc1648c02e6fc48bab1ce7b859f
```
查看新提交的镜像：
```
xiaobei@xiaobei-Inspiron-3668:~$ sudo docker images gethpbft/test
REPOSITORY          TAG                 IMAGE ID            CREATED              SIZE
gethpbft/test       latest              a77d27a0d4d9        About a minute ago   5.34GB
```
6、使用新镜像进入一个容器

使用镜像`gethpbft/test`以交互模式启动一个容器,在容器内执行`/bin/bash`命令。 `/bin/bash` 就表明将要开启一个 `BASH` 程序，需要由 /bin 目录下的 bash 程序来解释执行。BASH 这个程序一般是存放在 /bin 目录下。
```
sudo docker run -i -t gethpbft/test /bin/bash`
```

7、建立帐号

在新建账户之前，在`.bashrc`文件里把`PATH`的路径添加进去，然后就能在全局使用`geth`了。

在新镜像下新建四个帐户，并初始化私有链。具体操作步骤参见[这里](https://github.com/shaoxiaobei/geth-pbft/wiki/%E6%93%8D%E4%BD%9C%E6%AD%A5%E9%AA%A4)

初始化的四个节点的账户地址如下：

signer0:d4b49deb5845efd1201cba10de48bde87de0afa3

signer1:8e4683b3f1bb8f84deb6895e45c960fa38dbf534

signer2:6043df65952f577ea224314985db7c2f98936230

signer3:191bf72404263872e43a2b31f0ad9dab7c14d2a1



8、重新提交镜像

重新提交新建了四个节点并初始化了私有链的镜像：
```
sudo docker commit 185a5a76e20f gethpbft/test2
```