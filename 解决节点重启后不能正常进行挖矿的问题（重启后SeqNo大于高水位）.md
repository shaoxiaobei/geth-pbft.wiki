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
# stateupdateevent的处理
stateupadateevent触发之后，会对该事件进行处理。这里取消了对`stateUpdatedEvent`的调用，把对它的处理放在了`stateUpdateEvent`的处理里面。处理的方式是移动高低水位、更新LastExec等。处理完毕后会进行区块同步。 触发stateupdateevent之后必须进行区块同步，否则就算移动完高低水位、lastExec更新，新区块也不能导入，因为新区块找不到祖先节点，会报“unknown ancestor”的错误。实现区块同步的具体操作如下：
```
logger.Infof("-----block synchronise start, try to handshake") ////xiaobei 1.8
		err := synch.Sync.RetryHandShake(&peerapi.Peer) ////xiaobei 1.9
		if err == nil{
			synch.Sync.Synchronise2(&peerapi.Peer)////xiaobei 1.8
			//fmt.Printf("----peerapi.Peer.ID is %s",peerapi.Peer.ID)////xiaobei 1.9
			//instance.helper.StateUpdated(et.tag, et.BlockchainInfo)
			et.peers = nil //--Agzs
			return nil	
		}
```
首先与链接的Peer重新进行一次握手协议，更新一下Remote Peer最新的`Head`和总难度值`TD`,然后再调用`Synchronise2()`与该`Remote Peer`进行同步。为了实现这个功能并避免循环包引入的错误，新定义了两个包，一个是`synch`包，另外一个是`peerapi`包。

* `synch`包:sync.go下定义了两个接口和一个全局变量：
```
type SYNC interface{
	Synchronise2(peer *peerapi.PeerImpl) 
	RetryHandShake(peer *peerapi.PeerImpl) error
}

var Sync SYNC
```
全局变量`Sync`在`NewProtocolManager()`的时候被赋值，也就是`ProtocolManager`实现了这个接口。在eth包下的sync.go里分别实现了这两个函数。函数`RetryHandShake(peer *peerapi.PeerImpl) error`实现的功能是与传递过来的`peer`重新进行握手协议，获取remote peer最新的区块链状态，然后本节点再与该peer进行同步。如果不进行握手协议直接调用`Synchronise2(peer *peerapi.PeerImpl)`进行区块同步的话，就会在这里报错：
```
        pHead, pTd := peer.PEER.Head()
	fmt.Printf("------best peer's head is %x",pHead) ////xiaobei 1.10
	if pTd.Cmp(td) <= 0 {
		log.Info("--pTd.Cmp(td) <= 0")////xiaobei 1.9
		return
	}
```
因为Remote peer的pHead只是在刚`admin.addPeer`的时候更新了一次，后面都没有进行更新。所以需要先调用握手协议进行更新。

* `peerapi`包：peerAPI.go里定义了一个接口，实现了需要在`Synchronise2(peer *peerapi.PeerImpl) `和`RetryHandShake(peer *peerapi.PeerImpl) `里调用的`Head()`和`Handshake()`方法。
```
type PeerInterface interface{
	Head() (hash common.Hash, td *big.Int)
	Handshake(network uint64, td *big.Int, head common.Hash, genesis common.Hash) error
}

type PeerImpl struct{
	PEER PeerInterface
	ID string
}

var Peer PeerImpl
```
全局变量Peer在函数`BestPeer()`里，如果找到bestPeer，就用该bestPeer实现`Peer.PEER`接口（采用`newpeerapi（）`方法），并给`Peer.ID`赋值。
```
if bestPeer!=nil{
		newpeerapi(bestPeer)
		peerapi.Peer.ID = bestPeer.id
		//fmt.Printf("----best peer id is %s",peerapi.Peer.ID)
	}
```
