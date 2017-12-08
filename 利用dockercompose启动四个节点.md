# 一、编写docker-compose.yml
需要在终端解锁账户，解锁的方法是在命令行加入`--password <包含有密码的放在镜像里的文件>`,具体文档内容参见[这里](https://github.com/shaoxiaobei/geth-pbft).这里存放密码的文档为`password`，创建之后把它从主机上拷贝到镜像里的`/root`文件夹下即可。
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

~解决方法是把`$PATH`在`dockercompose.yml`中以环境变量的方式传递进去，`$PATH`生效。~
```
    environment:
      - PATH = /usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/geth-pbft
```
~> 注意PATH前的‘-’与`environment`之间只差两个空格，否则会报格式错误。~
把`PATH`加到`environment`里不行，利用`docker-compose`开启四个容器的时候查看`env`发现会有两个`PATH`,也就是`environment`里定义的环境变量不能覆盖原来的。
```
xiaobei@xiaobei-Inspiron-3668:~/test$ sudo docker-compose -f docker-compose5.yml up
Starting vp3
Starting vp1
Starting vp0
Starting vp2
Attaching to vp3, vp0, vp1, vp2
vp3    | PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
vp3    | HOSTNAME=dcc3ecc55888
vp3    | PATH = /usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/snap/bin:/usr/local/geth-pbft
vp3    | HOME=/root
vp0    | PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
vp0    | HOSTNAME=53f297f1f114
vp0    | PATH = /usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/snap/bin:/usr/local/geth-pbft
vp0    | HOME=/root
vp1    | PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
vp1    | HOSTNAME=8d541367cafd
vp1    | PATH = /usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/snap/bin:/usr/local/geth-pbft
vp1    | HOME=/root
vp2    | PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
vp2    | HOSTNAME=754f09d8cb9c
vp2    | PATH = /usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/snap/bin:/usr/local/geth-pbft
vp2    | HOME=/root
vp3 exited with code 0
vp0 exited with code 0
vp1 exited with code 0
vp2 exited with code 0
```

解决方法是新建一个含有`PATH`的后缀为`.env`的文件，在`dockercompose`里引入这个文件，问题解决。
```
xiaobei@xiaobei-Inspiron-3668:~/test$ sudo docker-compose -f docker-compose5.yml upRecreating vp1
Recreating vp0
Recreating vp3
Recreating vp2
Attaching to vp1, vp0, vp2, vp3
vp1    | PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/geth-pbft
vp1    | HOSTNAME=81ca31d978b1
vp1    | HOME=/root
vp0    | PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/geth-pbft
vp0    | HOSTNAME=227fc6d08701
vp0    | HOME=/root
vp2    | PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/geth-pbft
vp2    | HOSTNAME=f323fdaf6f91
vp2    | HOME=/root
vp3    | PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/geth-pbft
vp3    | HOSTNAME=1552cb58d88f
vp3    | HOME=/root
```
解决完上述的问题之后，四个节点能够正常启动`geth-pbft`。
# 三、节点之间建立链接
要想在节点之间建立链接，需要先进入控制台输入`admin.addPeers()`命令。但是遇到一个问题，进入`console`控制台后，还没输入添加节点的指令，`geth`就终止了。
```
...
vp0    | Welcome to the Geth JavaScript console!
vp0    | 
vp0    | instance: Geth/v1.6.7-stable/linux-amd64/go1.9.2
vp0    | coinbase: 0xd1ea4a9d42e3c7f888194ca3f0825f3796df131f
vp0    | at block: 0 (Thu, 07 Dec 2017 12:10:01 UTC)
vp0    |  datadir: /root/pbft/signer0/data
vp0    |  modules: admin:1.0 debug:1.0 eth:1.0 miner:1.0 net:1.0 pbft:1.0 personal:1.0 rpc:1.0 txpool:1.0 web3:1.0
vp0    | 
vp0    | > 
vp0    | INFO [12-08|02:57:36] IPC endpoint closed: /root/pbft/signer0/data/geth.ipc 
vp0    | INFO [12-08|02:57:36] Blockchain manager stopped 
vp0    | INFO [12-08|02:57:36] Stopping Ethereum protocol 
vp0    | INFO [12-08|02:57:36] Ethereum protocol stopped 
vp0    | INFO [12-08|02:57:36] Transaction pool stopped 
vp0    | INFO [12-08|02:57:36] Database closed                          database=/root/pbft/signer0/data/geth/chaindata
vp0    | 2017/12/08 02:57:36 RocksDB closed!

```
新开启一个终端，进入开启后的容器`vp0`里面：
```
sudo docker exec -it vp0 bash
```
进入`console`控制台：
```

```
