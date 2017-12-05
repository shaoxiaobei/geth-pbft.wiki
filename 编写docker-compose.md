# 安装docker-compose
首先开启一个容器：
```
sudo docker run -i -t gethpbft/test2 /bin/bash
```
Docker-compose是支持通过模板脚本批量创建Docker容器的一个组件。在安装Docker-Compose之前，需要安装Python-pip，运行脚本:
```
sudo apt-get install python-pip
```
安装完成后，接下来从DaoClound安装Docker-compose，运行脚本：
```
$curl -L https://get.daocloud.io/docker/compose/releases/download/1.10.1/docker-compose-`uname -s`-`uname -m` > ~/docker-compose 
$sudo mv ~/docker-compose /usr/local/bin/docker-compose 
$chmod +x /usr/local/bin/docker-compose
(如果遇到权限不够的问题可能是sudo的问题，也可能是curl没装，装curl用apt就可以)
```