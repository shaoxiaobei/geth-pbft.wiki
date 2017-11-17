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
由上述信息可见，区块都已经挖到第10个了，在`blockstore`里却只存储了一个区块。~因此推断出现上述错误的原因是`blockStore`存储问题。~

接收到区块的存储是在`func (instance *pbftCore) recvPrePrepare(preprep *types.PrePrepare) error`里，在存储后增加了一个输出，输出当前在`blockstore`里存储的区块的`digest`：
```
                for key := range instance.blockStore { ////--xiaobei 11.16
			logger.Infof("blockstore digest is %x", key)
		}
```
经输出结果发现，在每一个`view`下，`blockstore`里区块的存储是没有任何问题的：
```
2017/11/16 09:48:00 Replica 2 received pre-prepare from replica 0 for view=0/seqNo=1
INFO [11-16|09:48:00] Replica storing block in outstanding block store Replica(PeerID)=2 hash=fe77dc…554253
2017/11/16 09:48:00 blockstore digest is fe77dc4b817bd2be04a373d231261e05a5bc737847b1242e7c9d919b49554253
```
当挖到第6个块时：
```
2017/11/16 09:49:30 Replica 2 received pre-prepare from replica 1 for view=1/seqNo=6
INFO [11-16|09:49:30] Replica storing block in outstanding block store Replica(PeerID)=2 hash=fd549e…6ff0f3
......
2017/11/16 09:49:30 blockstore digest is fd549e8a0fe954e268f41dc263f0e7295ed71687dd8b8c6358aff976576ff0f3
2017/11/16 09:49:30 blockstore digest is 944db88485614f2417678ca5ce79769975fc4a28a4271033ab99e37d4f47972a
2017/11/16 09:49:30 blockstore digest is a24e71c8a348b9e9f410f10952ee4643de0fe5444ff8842403566bf5aec6eaf7
2017/11/16 09:49:30 blockstore digest is e36111de4b9e0ed3b4c7fa24994332151d2a9db9a046f4b429c9cb123954793e
2017/11/16 09:49:30 blockstore digest is 480fdabed83d8bc39fee8d9bc22b09c519213ff61f05187085f778a466e77116

```
>此时`blockstore`的长度只有5是因为期间发生了`viewchange`,在`view0`时存储了一个区块，当`viewchange`成功之后，就会清空`blockstore`里的信息。

由此可见，`blockstore`里区块的存储不存在问题，~问题出在重新启动`geth-pbtf`时`blockstore`的恢复重建上~。

在状态重建函数`func (instance *pbftCore) restoreState()`增加输出语句进行调试，发现：
```
2017/11/16 10:57:07 reqBlockesPacked's length is 6
2017/11/16 10:57:07 restore blockstore digest is 1dcc4de8dec75d7aab85b567b6ccd41ad312451b948a7413f0a142fd40d49347
2017/11/16 10:57:07 restore blockstore digest is 1dcc4de8dec75d7aab85b567b6ccd41ad312451b948a7413f0a142fd40d49347
2017/11/16 10:57:07 restore blockstore digest is 1dcc4de8dec75d7aab85b567b6ccd41ad312451b948a7413f0a142fd40d49347
2017/11/16 10:57:07 restore blockstore digest is 1dcc4de8dec75d7aab85b567b6ccd41ad312451b948a7413f0a142fd40d49347
2017/11/16 10:57:07 restore blockstore digest is 1dcc4de8dec75d7aab85b567b6ccd41ad312451b948a7413f0a142fd40d49347
2017/11/16 10:57:07 restore blockstore digest is 1dcc4de8dec75d7aab85b567b6ccd41ad312451b948a7413f0a142fd40d49347
```
恢复出的`blockstore`的`digest`都是相同的，但是长度是对的，这也是恢复出的`blockStore`长度为1的原因。

进一步进行调试，发现问题出在`reqBlockesPacked, err := instance.helper.ReadStateSet("reqBlock.")`这里，`reqBlockesPacked`的类型为`var reqBlockesPacked map[string][]byte`，经输出发现，它的`value`值始终是一样的：
```
2017/11/16 11:20:35 reqBlockesPacked's length is 6
2017/11/16 11:20:35 reqBlockesPacked value is 7b2252656365697665644174223a22303030312d30312d30315430303a30303a30305a222c22526563656976656446726f6d223a6e756c6c7d
2017/11/16 11:20:35 reqBlockesPacked value is 7b2252656365697665644174223a22303030312d30312d30315430303a30303a30305a222c22526563656976656446726f6d223a6e756c6c7d
2017/11/16 11:20:35 reqBlockesPacked value is 7b2252656365697665644174223a22303030312d30312d30315430303a30303a30305a222c22526563656976656446726f6d223a6e756c6c7d
2017/11/16 11:20:35 reqBlockesPacked value is 7b2252656365697665644174223a22303030312d30312d30315430303a30303a30305a222c22526563656976656446726f6d223a6e756c6c7d
2017/11/16 11:20:35 reqBlockesPacked value is 7b2252656365697665644174223a22303030312d30312d30315430303a30303a30305a222c22526563656976656446726f6d223a6e756c6c7d
2017/11/16 11:20:35 reqBlockesPacked value is 7b2252656365697665644174223a22303030312d30312d30315430303a30303a30305a222c22526563656976656446726f6d223a6e756c6c7d
```
进一步排查`block`在数据库中的存储，发现在存储区块的函数`func (instance *pbftCore) persistRequestBlock(digest string)`里，从`blockstore`里读取出的不同的区块，经过语句`reqBlockPacked, err := json.Marshal(reqBock)`后，`reqBlockPacked`结果是一样的。
```
2017/11/17 11:55:03 reqBock is Block(#115): Size: 606.00 B {
MinerHash: 61d6fc1b8458212a1369ef0a51698d5451c99cdf452f197665ab03d42fcbfb01
Header(948b1526747fde350d05fa793ed1eca36f447a31e6d185a7edcc763ec2d82ab7):
[
......
}
2017/11/17 11:55:03 reqBlockPacked is 7b2252656365697665644174223a22303030312d30312d30315430303a30303a30305a222c22526563656976656446726f6d223a6e756c6c7d

...
2017/11/17 11:55:17 reqBock is Block(#116): Size: 606.00 B {
MinerHash: 5cb19e017ea42021a81a7340007a46882a7531fcda0176507fb590fd6a8b9195
Header(cbd320d43c9466d7a167a87e62393774c7248de32f7fe49acd50eb8744eccf9d):
[
......
}
2017/11/17 11:55:17 reqBlockPacked is 7b2252656365697665644174223a22303030312d30312d30315430303a30303a30305a222c22526563656976656446726f6d223a6e756c6c7d

```
* 解决问题的方法：首先改一下输出格式，把`%s`换成`%x`。