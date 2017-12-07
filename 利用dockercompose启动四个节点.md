# 一、编写docker-compose.yml
# 二、开启四个节点
利用`docker-compose.yml`开启四个节点：
```
sudo docker-compose -f docker-compose4.yml  up
```
一定要加上`sudo`，否则会报错：
```
ERROR: Couldn't connect to Docker daemon at http+docker://localunixsocket - is it running?

If it's at a non-standard location, specify the URL with the DOCKER_HOST environment variable.
```
启动四个容器时报错，说找不到`geth`的可执行文件：
```
ERROR: for vp1  Cannot start service vp1: OCI runtime create failed: container_linux.go:295: starting container process caused "exec: \"geth\": executable file not found in $PATH": unknown

ERROR: for vp0  Cannot start service vp0: OCI runtime create failed: container_linux.go:295: starting container process caused "exec: \"geth\": executable file not found in $PATH": unknown

ERROR: for vp3  Cannot start service vp3: OCI runtime create failed: container_linux.go:295: starting container process caused "exec: \"geth\": executable file not found in $PATH": unknown

ERROR: for vp2  Cannot start service vp2: OCI runtime create failed: container_linux.go:295: starting container process caused "exec: \"geth\": executable file not found in $PATH": unknown
```
利用`docker run`进入`docker`容器，但是发现在`./bashrc`里面已经将可执行文件放到`$PATH`路径里面去了，在容器里输入`env`也能读取到正确的`$PATH`。

修改`docker-compoes`里的`command`为`env`,查看利用`dockercompose`开启的容器里的`$PATH`是否正确：
```
xiaobei@xiaobei-Inspiron-3668:~/test$ sudo docker-compose -f docker-compose4.yml up
Removing vp1
Removing vp0
Removing vp3
Removing vp2
Recreating 8e830fee5b56_vp3
Recreating a3cc7c5a5898_vp1
Recreating 146c149ce98f_vp0
Recreating ace21ebc5f85_vp2
Attaching to vp3, vp0, vp2, vp1
vp3    | PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
vp3    | HOSTNAME=010bf6331e76
vp3    | HOME=/root
vp0    | PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
vp0    | HOSTNAME=70b42da5145c
vp0    | HOME=/root
vp2    | PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
vp2    | HOSTNAME=81a2c48530dd
vp2    | HOME=/root
vp1    | PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
vp1    | HOSTNAME=ecce71af75c3
vp1    | HOME=/root
vp3 exited with code 0
vp0 exited with code 0
vp2 exited with code 0
vp1 exited with code 0
```
发现此时的`$PATH`是不正确的。

解决方法是把`$PATH`在`dockercompose.yml`中以环境变量的方式传递进去，`$PATH`生效。
```
    environment:
      - PATH = /usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/geth-pbft
```
> 注意PATH前的‘-’与`environment`之间只差两个空格，否则会报格式错误。