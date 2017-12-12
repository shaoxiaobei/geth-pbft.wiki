修改的文件涉及到消息传递部分，viewchange部分和状态转换部分，下面按所修改的文件进行分类总结。
# consensus/pbft
1、pbft-core.go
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
  

2、pbft.go

3、viewchange.go

4、
# core/eth
1、handler.go
* 给`protocolManager`增加成员变量`pbftmanager`。

  增加这个变量的原因是：因为`protocolManager`从`commChan`里取出消息进行广播之后，对消息接受处理的角色仍是`protocolManager`，`protocolManager`需要把接收到的消息放入`PBFT.manager.Queue()`下。`PBFT.manager.Queue()`返回的是一个管道，需要`PBFT`处理的事件都需要放入这个管道，才能最后调用`processEvent()`对事件进行处理。所以给`protocolManager`增加成员变量`pbftmanager`，并它等于`PBFT`下的成员变量`manager`,以便调用`Queue()`。

2、backend.go
* 在函数`CreateConsensusEngine()`里将`PBFT`的`manager`赋值给`protocolManager`的成员变量`pbftmanager`。(后改为在函数`NewProtocolManager()`里进行赋值)