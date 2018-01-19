# 出现问题
当非主节点发起一个交易之后，主节点接收到交易后没有进行处理。所以主节点在生成新区块的时候，不能正确把非主节点的交易放到区块上。
# 出现问题的原因
在函数`handleMsg()`里处理交易消息的时候，在判断`if atomic.LoadUint32(&pm.acceptTxs) == 0`时返回。而`pm.acceptTxs`设置为1的时候都是在开启挖矿之后的时候。所以如果各个节点开启挖矿之后再发起交易，是能够对`TxMsg`进行处理的。
# 问题解决
为了使在挖矿前就能够对交易进行处理，在函数`func (pm *ProtocolManager) Synchronise(peer *peer) `里：
```
// Short circuit if no peers are available
	if peer == nil {
		////xiaobei 1.18
		atomic.StoreUint32(&pm.acceptTxs, 1) // Mark initial sync done
		////
		return
	}
```
即使peer为nil，也将`pm.acceptTxs`设置为1.问题解决。