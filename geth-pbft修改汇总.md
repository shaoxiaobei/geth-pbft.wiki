# 开发过程中做出的修改
1、消息传递部分

* 修改了消息传递的方式，把消息放入了`commchan`后进行广播（后改为仍在`innerBroadcast()`里进行广播，仍然利用了原函数是否对拜占庭节点做出判断的操作，只不过广播方式改为了先放入`commchan`）

* 增加`protocolMangager`对接受到的`ConsensusMsg`的处理：给`protocolManager`增加成员变量`pbftmanager`，在`func CreateConsensusEngine(ctx *node.ServiceContext, config *Config, chainConfig *params.ChainConfig, db ethdb.Database, pm *ProtocolManager) consensus.Engine`里将`PBFT`的`manager`赋值给`protocolManager`的成员变量`pbftmanager`，在`func (pm *ProtocolManager) handleMsg(p *peer) error`里增加对`ConsensusMsg`的处理，将`ConsensusMsg`放入`Queue（）`中，这样在`processEvent（）`里就可以对`ConsensusMsg`进行处理了。（后期改为根据`ConsensusMsg`的类型不同做出不同的处理了）

* 在`func (instance *pbftCore) recvMsg(msg *types.PbftMessage, senderID uint64) (interface{}, error)`里将获取`block`的语句注释掉了，因为`block`会在`prePrepare`消息里传递过来。

* 在`sendPrePrepare`里将`n`的初始化放在了`preprep`初始化的上面，将`preprep.SequenceNumber`初始化为n。

* 消息传递过程中涉及到的一些格式的更改：如`outstandingRequest`改为了`outstandingBlock`,`RequestBatchStore`改为`BlockStore`等等。

2、viewchange部分和checkpoint部分

这一部分做的工作分析源码，弄清`viewchange`的过程，进而进行恢复工作，主要还是继续沿用了`fabric`里的处理方法，具体恢复工作参见[这里](https://github.com/shaoxiaobei/geth-pbft/wiki/checkpoint%E9%83%A8%E5%88%86%E7%9A%84%E6%81%A2%E5%A4%8D%E4%B8%8E%E4%BF%AE%E6%94%B9)

3、状态转换部分

* 弄清状态转换的过程，对状态转换过程中涉及到的函数进行恢复。

* 在fabric里面，对`stateUpdateEvent`的处理是在executor.go的`func (co *coordinatorImpl) ProcessEvent(event events.Event) events.Event`里。在这个函数里面通过调用peer/statetransfer.go下的`func (sts *coordinatorImpl) SyncToTarget(blockNumber uint64, blockHash []byte, peerIDs []*pb.PeerID) (error, bool)`实现`peerIDs`里面指定的节点的区块同步（这里指的是那些获得弱认证的节点）。由于在geth-pbft里面我们沿用了以太坊里的区块同步功能，所以在geth-pbft里的pbft-core.go里把区块同步的功能给注释掉了。在geth-pbft里把对`stateUpdateEvent`的处理放在了pbft-core.go里，去掉了原来的区块同步的实现，通过调用`instance.helper.StateUpdated(et.tag, info)`把`checkpointmessage`传进去进而进行checkpoint的状态更新。

# debug过程中做出的修改
1、涉及到挖矿的部分

* 在`geth-pbft`下执行`go install -v ./cmd/geth`时会报错
```
github.com/tecbot/gorocksdb
# github.com/tecbot/gorocksdb
could not determine kind of name for C.rocksdb_cache_get_pinned_usage
could not determine kind of name for C.rocksdb_cache_get_usage
```
用fabric 0.6版本下的`gorocksdb`包代替从新下载的，问题解决。该包位于`fabric/vendor/github.com/tecbot`目录下。

*  在启动geth客户端时报错
```
panic: runtime error: invalid memory address or nil pointer dereference

github.com/tecbot/gorocksdb.(*DB).GetCF(0x0, 0xc42000e190, 0x0, 0xc4202edd50, 0xe, 0x10, 0x0, 0x0, 0x0)
	/home/ethtest/go/src/github.com/tecbot/gorocksdb/db.go:258 +0xb6
github.com/yeongchingtarn/geth-pbft/core/db.(*OpenchainDB).Get(0xc4203bf200, 0x0, 0xc4202edd50, 0xe, 0x10, 0x0, 0x0, 0x0, 0x0, 0x0)
	/home/ethtest/go/src/github.com/yeongchingtarn/geth-pbft/core/db/db.go:255 +0xf0
github.com/yeongchingtarn/geth-pbft/consensus/pbft.(*databaseHelper).ReadState(0xc420404f38, 0x1045a50, 0x4, 0x439096, 0x0, 0x0, 0xc4204ad990, 0x4a8edc)
	/home/ethtest/go/src/github.com/yeongchingtarn/geth-pbft/consensus/pbft/persist.go:49 +0xc3
```
在`eth/backend.go`的`New()`里加入语句`db.start()`,初始化`openchainDB`。

* 启动geth时报错`panic: DB path not specified in configuration file. Please check that property 'peer.fileSystemPath' is set`。在geth-pbft的node下增加文件`core.yaml`，从fabric里面复制过去相应内容；修改`rocksdb`包的导入路径；在`geth-pbft/cmd/geth/main.go`的`init()`函数下初始化了`viper`。

* 解决终端输出过程中的乱码问题。`%s`输出改为`%x`输出。

* signer1发送PrePrepare消息后，其他节点接收不到该消息，进而触发了viewChange事件。在`eth/protocol.go`里找到`var ProtocolLengths = []uint64{17, 8}`,它代表了不同协议版本执行消息的个数，把他变为`var ProtocolLengths = []uint64{18, 9}`,问题解决。

* 在`func (instance *pbftCore) ProcessEvent(e events.Event) events.Event`对共识消息进行处理，但是对`PbftMessage`的类型做出判断后，直接调用了default里的执行语句。于是在`handleMsg()`时对ConsensusMsg进行处理的时候，把`PbftMessage`的指针传过去，修改语句
```
pm.pbftmanager.Queue() <- &PbftMessage ////--xiaobei 11.2
```

* 修改`pbftMessage`的格式，获取`senderID`，把`senderID`放入共识消息里。

* 为解决`rlp`不能对接口进行编码的问题，重新定义消息格式。各种共识消息将继承`Payload`接口，在函数`func (pm *ProtocolManager) handleMsg(p *peer) error`里取消对`ConsensusMsg`的处理，改为对各种消息类型进行分别处理，处理完之后再统一封装成为`PbftMessage`类型放入`Queue()`里面。在调用`p2p.send()`之前也在`func (p *peer) SendMsg(msg *types.PbftMessage) error`里对共识消息进行分类处理，处理成明确的共识消息类型后再发送出去。

* 遇到问题当signer1收到三个`prepare`消息，一个`commit`消息后，就触发了`viewchange`事件。`signer2`、`signer3`、`signer4`之间都利用`admin.addPeer()`都相互建立连接,问题解决。

2、涉及到viewchange的部分

3、涉及到状态转换的部分