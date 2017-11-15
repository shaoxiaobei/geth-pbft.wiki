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
出现该错误的原因是因为`Xset`里存储的`block`在`blockStore`里没有存储，而`Xset`里存储的`block`是从`pset`、`qset`里面读取出来的。
* 解决问题的方法：首先改一下输出格式，把`%s`换成`%x`。