# 出现问题
当正在进行pbft共识中的一个节点退出，其他节点仍正常进行pbft共识。如果此时再把退出的节点重启并开启挖矿，重启的节点链接上其他节点后仍能重新进行pbft共识，但是不能把共识成功的块写入到自己的区块链上。
# 出现问题的原因
要想把共识成功的区块写入到自己的区块链上，需要先把共识成功的块放入到`CommittedBlock`这个通道里，然后从这个通道里再取出区块，worker再把该区块写入到区块链上。
```
func (instance *pbftCore) executeOne(idx msgID) bool {
	cert, ok := instance.certStore[idx]
	...
	if idx.n != *instance.LastExec+1 || cert == nil || cert.prePrepare == nil {
		logger.Infof("-------executeOne err") ////xiaobei 1.3
		return false
	}

	...
	// null request
	if digest == "" {
		logger.Infof("Replica %d executing/committing null block for view=%d/seqNo=%d",
			instance.id, idx.v, idx.n)
		instance.execDoneSync()
	} else {

		...

		if instance.primary(instance.view) == instance.id { ////--xiaobei 11.23
			instance.finishedChan <- struct{}{} /// inform PBFT consensus is reached.  --Zhiguo
		} else {
			logger.Infof("---not primary")
			CommittedBlock <- block
			logger.Infof("---block put in the CommittedBlock")
		}

	}
	return true
}
```
注意到，如果`idx.n != *instance.LastExec+1`,该函数就会被直接返回，执行不到`CommittedBlock <- block`这一步。所以节点重启之后不能进行挖矿的原因就是**导入区块后，LastExec没有更新**.
# 解决问题的方法
把`LastExec`重新定义为指针类型，指向在pbft-persist.go定义的全局变量N。重启恢复`LastExec`时，让它指向N：
```
N = instance.seqNo     ////xiaobei 1.3
instance.LastExec = &N ////--xiaobei 1.3
```
然后在blockchain.go里获取重启之后同步新加入的区块的数目
```
context := []interface{}{
			"blocks", st.processed, "txs", txs, "mgas", float64(st.usedGas) / 1000000,
			"elapsed", common.PrettyDuration(elapsed), "mgasps", float64(st.usedGas) * 1000 / float64(elapsed),
			"number", end.Number(), "hash", end.Hash(),
		}
ImportNum = ImportNum + st.processed ////xiaobei 1.2
```
然后把`ImportNum`加到pbft-persist.go定义的全局变量N上，由于`LastExec`为指针类型，指向N，所以对N做出的修改也是对`LastExec`做出的修改.

区块同步完成后会在downloader.go下面的函数`func (d *Downloader) syncWithPeer(p *peerConnection, hash common.Hash, td *big.Int) (err error) `中触发`DoneEvent{}`,在该事件触发之后才把N加上`ImportNum`,也就是把`LastExec`更新。
```
func (d *Downloader) syncWithPeer(p *peerConnection, hash common.Hash, td *big.Int) (err error) {
	log.Info("----syncWithPeer") ////xiaobei --1.3
	d.mux.Post(StartEvent{})
	defer func() {
		// reset on error
		if err != nil {
			d.mux.Post(FailedEvent{err})
		} else {
			d.mux.Post(DoneEvent{})
			////xiaobei --1.3
			str := strconv.Itoa(core.ImportNum)
			importnum, err := strconv.ParseUint(str, 10, 64)
			if err != nil {
				panic(err)
			}
			pbft.N = pbft.N + importnum
			fmt.Println("-----lastExec = ", pbft.N)
			////
		}
	}()
}

```
注意`ImportNum`是int类型的，而N是uint64类型的，要想把它俩相加，首先需要把`ImportNum`转换成string类型，然后再把它转换成uint64类型的。

（**注意**：重启之后，有时候不能自动链接上所有节点，所以为了保险起见，可手动链接其他节点，然后再开启挖矿）