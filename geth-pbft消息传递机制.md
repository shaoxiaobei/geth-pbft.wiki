# geth-pbft消息传递入口
1、在`func CreateConsensusEngine(ctx *node.ServiceContext, config *Config, chainConfig *params.ChainConfig, db ethdb.Database, pm *ProtocolManager) consensus.Engine `里选择pbft共识机制：
```
	if chainConfig.PBFT != nil {
		pbftEngine := pbft.New(config.PbftId, db)
		pm.commChan = pbftEngine.commChan
		return pbftEngine
	}
```
2、将`engine`初始化为PBFT后，在`miner/agent.go`的`func (self *CpuAgent) mine(work *Work, stop <-chan struct{})`里调用`PBFT`下的`Seal`进行挖矿：
```
func (self *CpuAgent) mine(work *Work, stop <-chan struct{}) {
	if result, err := self.engine.Seal(self.chain, work.Block, stop); result != nil {
		log.Info("Successfully sealed new block", "number", result.Number(), "hash", result.Hash())
		self.returnCh <- &Result{work, result}
	} else {
		if err != nil {
			log.Warn("Block sealing failed", "err", err)
		}
		self.returnCh <- nil
	}
}
```
3、在`func (c *PBFT) Seal(chain consensus.ChainReader, block *types.Block, stop <-chan struct{}) (*types.Block, error)`里挖到块后，将挖到的块传递给`func (instance *pbftCore) sendPrePrepare(block *types.Block)`创建PrePrepare信息，这就是geth-pbft共识机制消息传递的入口。
# geth-pbft共识消息传递过程
1、`func (instance *pbftCore) sendPrePrepare(block *types.Block)`接收到一个`block`之后初始化了`preprep`信息，然后在`certStore`里循环遍历所有的`prePrepare`消息看是否存在拥有相同`view`、相同`digest`但是拥有序号不同的区块，如果有的话就`return`；然后再经过其他一系列的判断（如判断n是否在高低水位之间等）后如果无问题就给该`block`颁发一个`prePrepare`证书，并把`prePrepare`消息放入到`commChan`。

2、在`func (instance *pbftCore) ProcessEvent(e events.Event) events.Event`里对传递过来的共识消息的类型进行判断并执行不同的操作。下面以收到`prePrepare`消息为例：
```
	case *types.PrePrepare:
		err = instance.recvPrePrepare(et)
```
会调用`func (instance *pbftCore) recvPrePrepare(preprep *types.PrePrepare) error `，在该函数里面会对`PrePrepare`消息进行验证（如判断该验证是否发生的了_viewchange_、该`prePrepare`的信息对应的主节点是否发生了改变、`certStore`里是否拥有与收到的`prePrepare`消息拥有相同`view/seqNo`但不同`digest`的信息等）。如果验证无误后，就把收到的`prePrepare`消息放入到`certStore`里。接着在`if`语句里以非主节点的身份发送处于`prePrepared`状态的还未发送`Prepare`的消息：
```
if instance.primary(instance.view) != instance.id && instance.prePrepared(string(preprep.BlockHash), preprep.View, preprep.SequenceNumber) && !cert.sentPrepare {
		logger.Debugf("Backup %d broadcasting prepare for view=%d/seqNo=%d", instance.id, preprep.View, preprep.SequenceNumber)
		prep := &types.Prepare{
			View:           preprep.View,
			SequenceNumber: preprep.SequenceNumber,
			BlockHash:      preprep.BlockHash,
			ReplicaId:      instance.id,
		}
		cert.sentPrepare = true
		instance.recvPrepare(prep)
		instance.commChan <- &types.PbftMessage{Payload: &types.PbftMessage_Prepare{Prepare: prep}} /// use channel to send prepare to ProtocolManager. Zhiguo
		return nil
	}
```
将`prepare`消息放入commchan等待广播。

3、注意到在`func (instance *pbftCore) recvPrePrepare(preprep *types.PrePrepare) error `里调用了`func (instance *pbftCore) recvPrepare(prep *types.Prepare) error`，在这个函数里首先对该`prepare`消息进行判断，看该消息是否来自于主节点。然后取出该`prepare`所认证的`block`对应的证书`cert`：
```
	cert := instance.getCert(prep.View, prep.SequenceNumber)

	for _, prevPrep := range cert.prepare {
		if prevPrep.ReplicaId == prep.ReplicaId {
			logger.Warningf("Ignoring duplicate prepare from %d", prep.ReplicaId)
			return nil
		}
	}
	cert.prepare = append(cert.prepare, prep)
```
>注意`cert := instance.getCert(prep.View, prep.SequenceNumber)`返回的证书`cert`的数据结构是: 
```
type msgCert struct {
 	digest      string
 	prePrepare  *types.PrePrepare
	sentPrepare bool
 	prepare     []*types.Prepare
 	sentCommit  bool
 	commit      [] *types.Commit
}
```
其中`prepare`和`commit`都是指针数组，因为里面存放的不知是该节点自己发起的`prepare`和`commit`消息，还有收到的来自其他节点的`prepare`和`commit`消息，对这些消息的数量进行判断来判断该`block`是否处于`prepared`或者是`commited`的状态。
