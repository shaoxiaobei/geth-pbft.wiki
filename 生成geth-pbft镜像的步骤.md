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

