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
`func (instance *pbftCore) sendPrePrepare(block *types.Block)`接收到一个`block`之后初始化了`preprep`信息，
