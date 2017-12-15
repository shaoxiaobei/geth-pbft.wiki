# bug简述
  假设signer0是主节点，如果signer0停止挖矿后不重新开始挖矿，或者signer0直接exit，其他节点就会由于一直接收不到`preprepare`消息触发了viewchange，主节点变更为signer1。signer1在发生完viewchange之后，由于一直接收不到`NewBlockMsg`，就不能同步区块到链上。与此同时，signer1又由于一直接收不到`preprepare`消息，又会再一次触发新一轮的viewchange...
  
   也就是说，当旧的主节点停止挖矿后不重新启动挖矿，新的主节点也不能重新开始挖矿，进而进行PBFT共识。
```
....
2017/12/11 19:58:39 Replica 1 prepare count for view=1/seqNo=2: 2
2017/12/11 19:58:39 Replica 1 commit count for view=1/seqNo=2: 3
2017/12/11 19:58:39 Replica 1 stopping a running new view timer
2017/12/11 19:58:39 Replica 1 attempting to executeOutstanding
2017/12/11 19:58:39 Replica 1 certstore map[{v:1 n:1}:0xc434d5b8c0 {v:1 n:3}:0xc434d5b920 {v:1 n:4}:0xc434d5b980 {v:1 n:5}:0xc434d5b9e0 {v:1 n:2}:0xc434d5ba40]
2017/12/11 19:58:39 event is nil,will break
2017/12/11 19:58:39 Resetting a running timer
2017/12/11 19:58:39 Starting timer
2017/12/11 19:58:39 Attempting to stop an unfired idle timer
2017/12/11 19:58:39 Stopping timer

2017/12/11 19:59:19 Event timer fired
2017/12/11 19:59:19 Timer event delivered
2017/12/11 19:59:19 Replica 1 batch main thread looping
2017/12/11 19:59:19 Replica 1 processing event
2017/12/11 19:59:19 nullRequestEvent is called.
2017/12/11 19:59:19 Primary 1 null request timer expired, sending null request
2017/12/11 19:59:19 event is nil,will break
INFO [12-11|19:59:49] Read the next message from the remote peer in pm.handleMsg() 
INFO [12-11|19:59:49] handleMsg() ---ViewChangeMsg----------- 
```
# 解决问题的方法

  启动或者停止挖矿是在控制台输入`miner.start()/miner.stop()`，这两条指令调用的是eth包下的api.go里的`func (api *PrivateMinerAPI) Start(threads *int) error`和`func (api *PrivateMinerAPI) Stop() bool`这两个函数。

  当viewchange成功之后，会触发viewchangedEvent，该事件的处理是在pbft包下的pbft.go里的`processEvent()`里。

  解决问题的思路就是当节点完成viewchange触发viewchangedEvent之后，主动停止上一轮的挖矿然后接着启动挖矿，即在`processEvent()`对`viewchangedEvent`进行处理时调用`func (api *PrivateMinerAPI) Start(threads *int) error`和`func (api *PrivateMinerAPI) Stop() bool`这两个函数。

  最初的想法是在pbft包下导入eth包，然后直接调用eth包下的`stop()`和`start()`函数即可。但是eth包下已经导入了pbft包，如果pbft包再导入eth包就会报循环包导入的错误。于是解决思路变为：利用`PrivateMinerAPI`实现一个新的接口，然后在pbft包下直接调用这个接口即可。

  **做法：**新建一个包命名为minerapi，里面定义一个接口`MinerApi`，定义了`PrivateMinerAPI`下的`stop()`和`start()`方法，同时定义一个全局变量`Minerapi`。在eth包下的api.go里，在new`PrivateMinerAPI`的时候实现`Minerapi`这个接口：
```
// NewPrivateMinerAPI create a new RPC service which controls the miner of this node.
func NewPrivateMinerAPI(e *Ethereum) *PrivateMinerAPI {
	p := &PrivateMinerAPI{e: e} ////xiaobei --12.13
	minerapi.Minerapi = p ////xiaobei --12.13
	return p
	//return &PrivateMinerAPI{e: e}
}
```
然后在pbft包下的pbft-core.go中导入`Minerapi`这个包，并利用这个包下的全局变量`Minerapi`实现挖矿的关闭与重新启动。
```
	////xiaobei --12.13
		b := minerapi.Minerapi.Stop()
		if b {
			logger.Infof("-----miner.stop() successful-----")
		} else {
			logger.Infof("-----miner.stop() failed----")
		}
		err := minerapi.Minerapi.Start(nil)
		if err != nil {
			fmt.Println("----miner.start() err is", err)
		} else {
			logger.Infof("-----miner.start() successful----")
		}
		logger.Debugf("Replica %d batch thread recognizing new view and restart mining", instance.id)
		////
```
问题解决。