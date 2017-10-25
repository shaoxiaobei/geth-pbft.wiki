# 相关结构体、事件的定义
在pbtf-core.go里加入结构体`stateUpdateTarget`。在`func (instance *pbftCore) recvCheckpoint(chkpt *types.Checkpoint) events.Event`里，当在`checkpointStore`里存储的checkpoint的`SequenceNumber`、`ID`与接收到的checkpoint的`SequenceNumber`、`ID`相同的checkpoint的个数等于f+1的时候，我们对这个checkpoint就有了一个弱认证，这时候就会调用`func (instance *pbftCore) witnessCheckpointWeakCert(chkpt *types.Checkpoint)`,在这个函数里初始化了一个`stateUpdateTarget`：
```
	target := &stateUpdateTarget{
		checkpointMessage: checkpointMessage{
			seqNo: chkpt.SequenceNumber,
			id:    snapshotID,
		},
		replicas: checkpointMembers,
	}
	instance.updateHighStateTarget(target)
```
其中，`replicas`存储了对checkpoint达成共识的f+1个节点的ID，`checkpointMessage`存储了达成共识的checkpoint。当`instance.skipInProgress`为true的时候进行状态转换，把`target`传入`func (instance *pbftCore) retryStateTransfer(optional *stateUpdateTarget)`,最终在该函数里经过`instance.helper.skipTo(target.seqNo, target.id, target.replicas)`调用`func (helper *Helper) UpdateState(tag interface{}, target *types.BlockchainInfo, peers []*types.PeerID)`进行状态更新，把`stateUpdateEvent`放入了`Queue()`里。
# stateUpdateEvent的处理过程
在fabric里面，对`stateUpdateEvent`的处理是在executor.go的`func (co *coordinatorImpl) ProcessEvent(event events.Event) events.Event`里。在这个函数里面通过调用peer/statetransfer.go下的`func (sts *coordinatorImpl) SyncToTarget(blockNumber uint64, blockHash []byte, peerIDs []*pb.PeerID) (error, bool)`实现`peerIDs`里面指定的节点的区块同步（这里指的是那些获得弱认证的节点）。由于在geth-pbft里面我们沿用了以太坊里的区块同步功能，所以在geth-pbft里的pbft-core.go里把区块同步的功能给注释掉了。

在geth-pbft里把对`stateUpdateEvent`的处理放在了pbft-core.go里，去掉了原来的区块同步的实现，通过调用`instance.helper.StateUpdated(et.tag, info)`把`checkpointmessage`传进去进而进行checkpoint的状态更新。



