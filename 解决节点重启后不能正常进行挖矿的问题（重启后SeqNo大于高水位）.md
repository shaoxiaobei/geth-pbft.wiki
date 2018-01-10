# stateupdateevent的触发
节点重启、链接到其他节点之后，会接收来自其他节点的pbft消息，并先对消息进行验证后再进行处理，其中一个验证就是高低水位的验证。高低水位的验证是在`inW（）`这个函数里：
```
func (instance *pbftCore) inW(n uint64) bool {
	return n-instance.h > 0 && n-instance.h <= instance.L
}
```
这里的`instance.L`是高水位，等于`logmultiplier*K`,这两个参数可以在`config.yaml`里进行设置。如果接收的pbft消息的SeqNo（也就是给区块分配的SeqNo）大于高水位的时候，就会引发以下的一系列操作，最终触发stateupdateevent。

1、首先，重启后的节点接收来自其他节点的pbtf消息，并进行验证，由于SeqNo（也就是给区块分配的SeqNo）大于高水位，会报类似于以下的错误：
（我设置的instance.L=3*5=15,此时instance.h也就是low water mark为0,19-0>15）
````
2018/01/10 15:19:54 Replica 3 ignoring commit for view=0/seqNo=19: not in-wv, in view 0, low water mark 0
````
2、然后这种状态一直到达最近的一个checkpoint，这里也就是seqNo=20的时候，重启后的节点会接收到来自其他节点的checkpoint信息，当它收到f+1个高于自己高水位的checkpoint信息的时候，就会移动高低水位，并把自己的`instance.skipInProgress = true`.准备进行状态转换。触发过程是`
recvCheckpoint(chkpt *types.Checkpoint) events.Event  =>  instance.weakCheckpointSetOutOfRange(chkpt) => weakCheckpointSetOutOfRange(chkpt *types.Checkpoint) bool`
```

func (instance *pbftCore) weakCheckpointSetOutOfRange(chkpt *types.Checkpoint) bool {
	if chkpt.SequenceNumber < H { 
                ...
	} else {
                ...
		// If f+1 other replicas have reported checkpoints that were (at one time) outside our watermarks
		// we need to check to see if we have fallen behind.
		if len(instance.hChkpts) >= instance.f+1 {
			...
			// If f+1 nodes have issued checkpoints above our high water mark, then
			// we will never record 2f+1 checkpoints for that sequence number, we are out of date
			// (This is because all_replicas - missed - me = 3f+1 - f - 1 = 2f)
			if m := chkptSeqNumArray[len(chkptSeqNumArray)-(instance.f+1)]; m > H {
				logger.Warningf("Replica %d is out of date, f+1 nodes agree checkpoint with seqNo %d exists but our high water mark is %d", instance.id, chkpt.SequenceNumber, H)
				instance.blockStore = make(map[string]*types.Block) 
				instance.persistDelAllRequestBlockes()              ////TODO
				instance.moveWatermarks(m)
				instance.outstandingBlocks = make(map[string]*types.Block) 
				instance.skipInProgress = true  
				instance.helper.InvalidateState()                          
				instance.stopTimer()
				return true
			}
		}
	}

	return false
}
````
3、`instance.skipInProgress = true`后还没有进行状态转换，执行完上述操作之后，虽然高低水位已经更换，但是`laseExec`仍然没有变，所以还是不会触发`execDoneEvent`，即区块仍然不能发到链上。当进行共识的区块达到committed状态后，`executeOutstanding()=>instance.executeOne(idx)`,会在这一步直接返回，区块不会传递到`CommittedBlock`通道里。
```
func (instance *pbftCore) executeOne(idx msgID) bool {
	...
	if idx.n != *instance.LastExec+1 || cert == nil || cert.prePrepare == nil {
		logger.Infof("-------executeOne err") ////xiaobei 1.3
		return false
	}

	...
}

```
4、等到达到下一个checkpoint（在这里是SeqNo=25）的时候，当节点收到f+1条相同的checkpoint信息，且`instance.skipInProgress = true`的时候就会触发stateupdateevent。触发过程是`recvCheckpoint(chkpt *types.Checkpoint) events.Event=》instance.witnessCheckpointWeakCert(chkpt)`：
```
func (instance *pbftCore) witnessCheckpointWeakCert(chkpt *types.Checkpoint) {
	...
	if instance.skipInProgress {
		logger.Debugf("Replica %d is catching up and witnessed a weak certificate for checkpoint %d, weak cert attested to by %d of %d (%v)",
			instance.id, chkpt.SequenceNumber, i, instance.replicaCount, checkpointMembers)
		instance.retryStateTransfer(target)
	}
}
```
通过`instance.retryStateTransfer(target)`会逐步调用到`func (helper *Helper) UpdateState(tag interface{}, target *types.BlockchainInfo, peers []*types.PeerID)`,最终把`stateUpdateEvent{tag, target, peers}`放入了`Queue()`队列。
> 最开始`stateUpdateEvent`放入`Queue()`队列里不能触发是因为通道里已经有了checkpointMsg等待处理，而stateupdateevent是由来自另外一个peer的checkpointMsg触发的。来自另外一个peer的checkpointMsg不处理完，通道里的checkpointMsg就没法处理。二者陷入的死循环。为了解决这个问题，把`Queue()`返回的`events`通道的长度由0变为了1，问题解决。
