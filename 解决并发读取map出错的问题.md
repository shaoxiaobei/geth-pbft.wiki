# 出现问题
当项目跑一定时间后，会出现并发读取map出错的问题：
```
fatal error: concurrent map writes
```
# 出现问题的原因
出现这个问题是因为当我们收到从别的节点发过来的checkpoint信息后，会调用`recvCheckpoint()`进行处理，在其中访问了map类型的`checkpointStore`。而此时，我们可能同时会产生`execDoneEvent`，在对这个事件进行处理的时候，我们可能也会访问`checkpointStore`。这就发生了并发访问`checkpointStore`的错误，导致进程直接崩溃。
# 解决问题的方法
最初查找资料，发现网上对并发读取出错的处理方法是给map加一个读写锁。但是在fabric里面，并没有有给map加读写锁的操作，这是因为我们对所有消息的处理过程都是先把消息放入`Queue()`队列里，然后进行处理，这样就不会出现访问冲突。

查看代码，发现我们对`execDoneEvent`的处理，是直接调用了`sendEvent()`,并没有先把事件放入队列里。为了解决这个问题，在events.go里先定义了一个全局变量`ManagerImpl`,然后在初始化`managerImpl`的时候给`ManagerImpl`赋值。这样在全局就能调用`ManagerImpl`并能够使用它的方法`Queue()`了。
```
var ManagerImpl *managerImpl ////xiaobei 1.2

// NewManagerImpl creates an instance of managerImpl
func NewManagerImpl() Manager {
	ManagerImpl = &managerImpl{
		events:   make(chan Event),
		threaded: threaded{make(chan struct{})},
	}
	return ManagerImpl
}
```
在worker.go里，把`events.SendEvent(pbft.PBFTCore, pbft.ExecDoneEvent{})`替换为`events.ManagerImpl.Queue() <- pbft.CommittedEvent{}`。问题解决。
