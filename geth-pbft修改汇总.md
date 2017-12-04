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