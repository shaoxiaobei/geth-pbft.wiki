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

2、pbft.go

3、viewchange.go

4、
# core/eth
1、handler.go
* 给`protocolManager`增加成员变量`pbftmanager`。

  增加这个变量的原因是：因为`protocolManager`从`commChan`里取出消息进行广播之后，对消息接受处理的角色仍是`protocolManager`，`protocolManager`需要把接收到的消息放入`PBFT.manager.Queue()`下。`PBFT.manager.Queue()`返回的是一个管道，需要`PBFT`处理的事件都需要放入这个管道，才能最后调用`processEvent()`对事件进行处理。所以给`protocolManager`增加成员变量`pbftmanager`，并它等于`PBFT`下的成员变量`manager`,以便调用`Queue()`。

* 在函数`handleMsg()`把`PbftMessage`的**指针**传到`Queue()`里。

* 自定义结构体`Pbftmessaege`，把消息发送者的`ID`放到该结构体里，这是因为我们把`PbftMessage`放入`commChan`的时候，并没有把sender放进去，这会导致后期调用`recvMsg(msg.Msg, msg.Sender)`时报错。（）

* 在函数`NewProtocolManager()`里加入语句`id := pb.GetID() `，从pbft获取节点的ID。


2、backend.go
* 在函数`CreateConsensusEngine()`里将`PBFT`的`manager`赋值给`protocolManager`的成员变量`pbftmanager`。(后改为在函数`NewProtocolManager()`里进行赋值)

3、protocol.go
* 修改`ProtocolLengths`为`var ProtocolLengths = []uint64{18, 9}`

  这是因为我们在`eth/protocol.go`里面增加`ConsensusMsg`，所以这个`Length`也得变化。

# core/types
1、pbft_massage.go

* 恢复`type BlockchainInfo struct`,实现了`message`接口。
* 恢复`PeerID`。
   
  `BlockchainInfo`、`PeerID`都是在恢复`checkpoint`的时候用到的。
# 其他修改
1、防止编译过程报错，用fabric 0.6版本下的`gorocksdb`包代替从新下载的`gorocksdb`包。该包位于`fabric/vendor/github.com/tecbot`目录下。

2、启动挖矿时出现乱码，输出方法改为`%x`输出。
  