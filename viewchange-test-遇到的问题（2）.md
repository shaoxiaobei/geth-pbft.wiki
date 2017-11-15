# 一、
* 出现的问题：还是在`func (instance *pbftCore) processNewView() events.Event`里报的错：
```
2017/11/14 21:30:03 Replica 2 missing assigned, non-checkpointed request batch ?�����t ��4�����Q��-���y��<r
2017/11/14 21:30:03 Replica 2 requesting to fetch batch ?�����t ��4�����Q��-���y��<r

```
* 出现错误的原因：报错的地方为：
```
			if _, ok := instance.blockStore[d]; !ok { //=> reqBatchStore -> blockStore --Agzs
				logger.Warningf("Replica %d missing assigned, non-checkpointed block %x",
					instance.id, d)
				//fmt.Println("ok is", ok)
				if _, ok := instance.missingReqBatches[d]; !ok {
					logger.Warningf("Replica %v requesting to fetch block %x",
						instance.id, d)
					newReqBatchMissing = true
					instance.missingReqBatches[d] = true
				}
			}
```
出现该错误的原因是因为`Xset`里存储的`block`在`blockStore`里没有存储，而`Xset`里存储的`block`是从`pset`、`qset`里面读取出来的。经查看共识消息的传播过程，发现`pset`和`qset`存储的`blockhash`的信息都是从`certstore`里读取的，而不是从`blockstore`。在第一次进行`viewchange`的时候之所以能够正确进行，是因为初始状态时`pset`和`qset`里都没有存储任何信息：
```
2017/11/15 20:31:30 Replica 1 restored state: view: 0, seqNo: 0, pset: 0, qset: 0, blockStore: 0, chkpts: 1 h: 0
```
当进行`pbft`共识的时候，在函数`func (instance *pbftCore) recvPrePrepare(preprep *types.PrePrepare) error`里的`block`进行判断：
```
if _, ok := instance.blockStore[string(preprep.BlockHash)]; !ok && string(preprep.BlockHash) != "" {
		digest := string(preprep.Block.Hash().Bytes())
		......
		instance.blockStore[digest] = preprep.Block
		......
	}
```
如果区块不在`blockstore`里就把它存到`blockstore`里。这样，每进行一次共识，都会将`block`存储到`blockstore`里，同时关于`block`的信息也都存储到了`pset`、`qset`里。当关闭`geth-pbtf`，重新启动时，`pset`、`qset`里存储的区块信息仍在，但是`blockstore`里存储的区块信息清空了：

第一次启动`geth-pbft`：
```
2017/11/15 20:31:30 Replica 1 restored state: view: 0, seqNo: 0, pset: 0, qset: 0, blockStore: 0, chkpts: 1 h: 0
```
第二次启动`geth-pbft`:
```
2017/11/15 21:14:03 Replica 1 restored state: view: 1, seqNo: 10, pset: 5, qset: 10, blockStore: 1, chkpts: 1 h: 0
```
由上述信息可见，区块都已经挖到第10个了，在`blockstore`里却只存储了一个区块。因此推断出现上述错误的原因是`blockStore`存储问题。
* 解决问题的方法：首先改一下输出格式，把`%s`换成`%x`。