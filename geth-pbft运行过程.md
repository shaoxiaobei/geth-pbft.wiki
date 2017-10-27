1、`go install -v ./...`此时会在`gopath/bin`下生成7个可执行文件。由于原来系统中已经有`geth`、`puppeth`，我们把新生成`geth`、`puppeth`重命名为`geth2`、`puppeth2`。
以下过程和使用clique共识机制进行挖矿过程类似，这里对于每一步操作不再进行详细说明
2、新建文件夹，存放四个节点的数据
```
cd ~
mkdir pbft
cd pbft
mkdir node1 node2 signer1 signer2
```
3、分别为每个节点创建账户，以node1为例
```
cd node1
geth2 --datadir ./data account new
```
4、设定创世块
```
puppeth2
```
接下来按提示操作就好，共识机制我们选择第三种PBFT。
5、四个节点初始化私有链
```
geth2 --datadir node1/data init test.json
geth2 --datadir node2/data init test.json
geth2 --datadir signer1/data init test.json
geth2 --datadir signer2/data init test.json
```
6、启动geth客户端并设定peers之间的连线
```

```