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
