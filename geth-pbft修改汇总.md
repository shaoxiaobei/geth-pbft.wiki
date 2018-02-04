修改的文件主要涉及到消息传递部分，viewchange部分和状态转换部分，下面按所修改的文件进行分类总结。方便起见，本文中涉及的所有函数都没有注明参数。
# consensus/pbft
1、pbft-core.go
* 修改所有消息广播的方式，把共识消息放入`commChan`进行广播。(后改为仍然调用函数`innerBroadcast()`进行广播，相比原来增加了对拜占庭节点的处理)
* 在`sendPrePrepare`里将`n`的初始化放在了`preprep`初始化的上面，将`preprep.SequenceNumber`初始化为n。
* 在`func (instance *pbftCore) recvMsg(msg *types.PbftMessage, senderID uint64) (interface{}, error)`里将获取`block`的语句注释掉了，因为`block`会在`prePrepare`消息里传递过来。
* 恢复事件`execDoneEvent{}`,在函数`processEvent（）`里面增加对该事件的处理。
* 把触发`execDoneEvent{}`的操作放在了函数`executeOne()`里，并修改触发`execDoneEvent{}`的操作，从一开始的把该事件放入`PBFT.manager.Queue()`里修改为调用函数`sendEvent（）`进行触发。
* 把`struct{}{}`放入`finishedChan`的操作放在函数`executeOne()`里。

  这么做的原因是：在`fabric`里面，每当一个`batch`达到`committed`状态，都会调用`instance.executeOutstanding()`进行状态同步，在这个函数里，经过层层调用，会在` executeOne（）`这个函数里开始把`batch`转换成交易，放到区块链上。也就是说，` executeOne（）`是`batch`放到链上的入口。所以在`geth-pbft`里把
  ```
  if instance.primary(instance.view) == instance.id { ////--xiaobei 11.23
			instance.finishedChan <- struct{}{} /// inform PBFT consensus is reached.  --Zhiguo
		}
  ```
  这一步的操作放到了该函数里。对比`fabric`发现每一轮共识结束后都会触发`execDoneEvent{}`,所以在函数里也同样触发了`execDoneEvent{}`。

* 恢复checkpoint涉及到的所有结构体、函数等。恢复`stateUpdateTarget`类型以及`pbftcore`的成员变量`highStateTarget`。
  
  `pbftcore.highStateTarget`是`stateUpdateTarget`类型的，用来存储最大的获得弱认证的`checkpointMessage`以及获得弱认证的节点的。
* 把函数`skipTo()`放到了`helper.go`里，在函数`retryStateTransfer()`里`instance.consunmer.skipTo()`改为`instance.helper.skipTo()`。（函数`skipTo()`里进一步调用的函数`UpdateState()`、`getValidatorHandles()`也都在`helper.go`里进行了恢复）

* 在函数`processEvent()`里增加对`stateUpdateEvent`和`stateUpdatedEvent`的处理。由于在geth-pbft里面我们沿用了以太坊里的区块同步功能，所以在对`stateUpdateEvent`处理的过程中把区块链同步的部分去掉了。

* 在函数`processEvent()`里重新给`instance.blockStore`分配空间，而不是置为空。防止后期报`blockStore`为空的错误。

* 在函数`processEvent()`里实现了挖矿的停止与重新启动。

* 定义全局变量`PBFTCore`,作为`stateUpdateEvent`和`stateUpdatedEvent`事件的接收者。
 
* 在函数`processEvent()`里对`viewChangedEvent`进行处理的时候，miner.start()和miner.stop()之间休眠了1s。防止miner没有完全停止就重新开启挖矿了。

* 新定义通道`CommittedBlock`用来接收非主节点传送的将要写到区块链上的block。

* 在函数`executeOne()`里非主节点从PrePrepare消息中获取Block并把它放入通道`CommittedBlock`。

* 新定义`CommittedEvent`,通过它返回`ExecDoneEvent`。

* 把对`stateUpdatedEvent`的处理移到`stateUpdataEvent`里，取消`case stateUpdatedEvent`.

* 对`stateUpdateEvent`处理时增加握手协议和区块同步的操作。

* 增加事件`CommittedEvent2`，方便非主节点导入区块后触发`ExecDoneEvent`。

* 定义了两个全局变量，`var ChangeViewFlag bool = false`和`var SendViewChangeFlag bool = false`, 用于在处理`StateupdateEvent`的时候判断view是否进行增加。

2、pbft-persist.go

* 修改函数`persistRequestBlock()`和函数`restoreState()`，使它们能够调用`gen_block_json.go`里的函数，对`block`正确进行JSON编码解码。
  ```
  func (instance *pbftCore) persistRequestBlock(digest string) {
	...
	reqBlockPacked, err := reqBock.MarshalJSON() ////--xiaobei 11.22
	...
  }
  func (instance *pbftCore) restoreState() {
	...
	if err == nil {
		for k, v := range reqBlockesPacked {
			reqBlock := &types.Block{} //=>RequestBatch -> BLock. --Agzs
			//err = json.Unmarshal(v, reqBlock)
			err = reqBlock.UnmarshalJSON(v) ////--xiaobei 11.22
		        ...
		}
	} else {
		....	}


  }
  ```

* 状态重建时在函数`restoreLastSeqNo()`把`lastExec`里重新赋值为`instance.seqNo`。

* 定义全局变量N,使`LastExec`指向N。

3、viewchange.go
* 在函数`ConvertMapToStruct(msgList map[uint64]string)`里面增加给`xset`分配空间的操作。

* 在函数`recvViewChange()`的`if`条件语句里增加了如下语句来触发`nullRequestEvent`:
  ```
  if _, ok := instance.viewChangeStore[vcidx{vc.View, vc.ReplicaId}]; ok {
		logger.Warningf("Replica %d already has a view change message for view %d from replica %d",     instance.id, vc.View, vc.ReplicaId)
		/////////
		////--xiaobei 11.9
		if !flag && instance.nullRequestTimeout > 0 {
			timeout := instance.nullRequestTimeout
			if instance.primary(instance.view) != instance.id {
				// we're waiting for the primary to deliver a null request - give it a bit more time
				timeout += instance.requestTimeout
			}
			instance.nullRequestTimer.Reset(timeout, nullRequestEvent{})
			flag = true
		}
		/////////
		return nil
	}
  ```
  `flag`的作用是使该事件的开启只开启一次。加入该段语句后，`viewchange`就可以不止主节点触发，防止进入无限循环之中。

* 在函数`processNewView()`里将`msgList`先进行格式变化，与`nv.Xset`格式统一后再进行比较。

* 在`processNewView()`里面初始化一个数组`msglist2`，执行一定的操作，以此保证新生成的`msgList`与`nv.Xset`相同数组下标对应的`seq`相同。

4、config.yaml

* 把`nullrequest`的时间由0变为40s。
  
  `nullrequest`对应的时间是`nullRequestTimeout`。当`block`处于`committed`状态或者是触发`stateUpdatedEvent`的时候会通过调用`func (instance *pbftCore) executeOutstanding()`层层调用进而调用`func (instance *pbftCore) startTimerIfOutstandingBlocks()`来触发`nullRequestEvent`。该事件触发后，如果该节点是主节点，会重新发送`preprepare`消息，如果是非主节点，会发送`viewchange`消息。

5、pbft.go

* 修改函数`Seal()`,解决未共识的块上链的问题。

6、helper.go

~* 把`stateUpdateEvent`和`stateUpdatedEvent`这两个事件的传递方式改为调用函数`sendEvent()`进行传递。~

* 把`stateUpdateEvent`和`stateUpdatedEvent`这两个事件的传递方式改为放入Queue()队列。
# core
1、blockchain.go

* 定义全局变量`ImportNum`,在函数`report()`里获取重启之后导入的区块数。

* 在函数`InsertChain()`里，触发`ChainEvents`之前触发`CommittedEvent2{}`，最终触发`ExecDoneEvent`。
# core/eth
1、handler.go
* 给`protocolManager`增加成员变量`pbftmanager`。

  增加这个变量的原因是：因为`protocolManager`从`commChan`里取出消息进行广播之后，对消息接受处理的角色仍是`protocolManager`，`protocolManager`需要把接收到的消息放入`PBFT.manager.Queue()`下。`PBFT.manager.Queue()`返回的是一个管道，需要`PBFT`处理的事件都需要放入这个管道，才能最后调用`processEvent()`对事件进行处理。所以给`protocolManager`增加成员变量`pbftmanager`，并它等于`PBFT`下的成员变量`manager`,以便调用`Queue()`。

* 在函数`handleMsg()`把`PbftMessage`的**指针**传到`Queue()`里。

* 自定义结构体`Pbftmessaege`，把消息发送者的`ID`放到该结构体里，这是因为我们把`PbftMessage`放入`commChan`的时候，并没有把sender放进去，这会导致后期调用`recvMsg(msg.Msg, msg.Sender)`时报错。（后来debug发现rlp不能正确对`pbftmessage`下的接口类型进行编码，所以后期改为对不同的pbft消息类型进行不同的处理）

* 在函数`NewProtocolManager()`里加入语句`id := pb.GetID() `，从pbft获取节点的ID。

* 在函数`NewProtocolManager()`里实现sync包下的接口`Sync`。

* 给`ProtocolManager`增加成员变量`RecvBlockChan chan *types.Block`,用于接收达成共识的区块。

* 在函数`Start()`里增加gorountine，`go pm.GetCommittedBlock()`，开启线程接收达成共识的区块。

* 新建函数`func (pm *ProtocolManager) Insert(block *types.Block) `和`func (pm *ProtocolManager) GetCommittedBlock()`,用于循环接收达成共识的区块。

2、backend.go
* 在函数`CreateConsensusEngine()`里将`PBFT`的`manager`赋值给`protocolManager`的成员变量`pbftmanager`。(后改为在函数`NewProtocolManager()`里进行赋值)

3、protocol.go
* 修改`ProtocolLengths`为`var ProtocolLengths = []uint64{18, 9}`

  这是因为我们在`eth/protocol.go`里面增加`ConsensusMsg`，所以这个`Length`也得变化。

4、api.go
* 新建了一个包minerapi，在函数`NewPrivateMinerAPI()`里实现了包里定义的接口，用于解决viewchange结束后重新开启挖矿过程中循环包导入的问题。

5、peer.go
* 新建函数`newpeerapi(p peerapi.PeerInterface)`实现peerapi包下全局变量`Peer`的接口。

* 在函数`BestPeer()`里调用`newpeerapi`实现接口并给`Peer.ID`赋值。获取最优的peer。

6、sync.go
* 新建函数`RetryHandShake(peer *peerapi.PeerImpl) error`和`Synchronise2(peer *peerapi.PeerImpl)`,实现握手协议和区块同步功能。

* 在函数`Synchronise(peer *peer)`里，peer为空时`atomic.StoreUint32(&pm.acceptTxs, 1)`,这么做的原因是即使节点没有开启挖矿也能对来自其他节点的交易进行接收处理。

7、fetcher.go
* 新定义全局变量`var FetcherFlag bool = false`。

* 将`Fetcher`的一些成员变量的首字母改为大写，方便包外调用。
# miner
1、worker.go

* 在函数`wait()`里触发`ExecDoneEvent`.因为在此时区块才真正上链。

2、agent.go

* 在函数`mine()`里增加从通道`CommittedBlock`取出Block的处理。这里取出的Block是从非主节点里传过来的Block，同主节点一样将会被worker写入到区块链上，而不是`imported chain segment`.
# core/types
1、pbft_massage.go

* 恢复`type BlockchainInfo struct`,实现了`message`接口。
* 恢复`PeerID`。
   
  `BlockchainInfo`、`PeerID`都是在恢复`checkpoint`的时候用到的。
* 将`ViewChange_PQ`结构体里的成员变量`BlockHash`的类型由`string`类型变为`common.hash`的类型，此次更改还会涉及到其他地方的关于格式的修改，在这不做赘述，详情参见代码，解决`pset`、`qset`中`digest`存储错误的问题。

2、仿照`fabric`新建一个文件`gen_block_json.go`，在该文件里定义的两个函数能够实现将`Block`转换成能够进行`json`编码的`Block`。

# eth/downloader
1、downloader.go

* 在函数`syncWithPeer()`里，触发`DoneEvent`之后对N也就是对`LastExec`进行更新。（后进行更改，当不处于状态转换的时候才对`LastExec`进行更新）

# consensus/util/events
1、events.go

* 定义全局变量`ManagerImpl`，并在初始化`managerImpl`的时候给它赋值。

* 初始化`managerImpl`的时候把`events`通道的长度改为1，防止调用`stateUpdateEvent`的时候陷入无限等待。

# ethapi
1、ethapi.go

* 增加`SendBatchTransactions`、`StartSend`、`StopSend`三个函数，实现每隔两秒发送一笔交易和停止发送交易的功能。

# web3ext
1、web3ext.go

* 给web3中的eth对象增加`sendBatchTransactions`和`stopSend`方法，可在控制台通过输入`eth.sendBatchTransactions`和`eth.stopSend`调用。
# 其他修改
1、防止编译过程报错，用fabric 0.6版本下的`gorocksdb`包代替从新下载的`gorocksdb`包。该包位于`fabric/vendor/github.com/tecbot`目录下。

2、启动挖矿时出现乱码，输出方法改为`%x`输出。

3、新创建包`sync`和`peerapi`。
  