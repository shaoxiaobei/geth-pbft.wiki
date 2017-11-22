1、当当前执行区块的`seqNo`为`checkpoint`周期（即`pbftcore.K`）的整数倍的时候，就初始化`checkpoint`的信息。
2、当接受到一个`block`发送`preprepare`消息的时候，都将会将给该`block`分配的`seqNo+1`。`seqNo`默认是从0开始的。如果发生了`viewchange`且当前的`nv.Xset`里有给`block`重新分配的序号，那么`seqNo`就等于`nv.Xset`里存的`seqNo`的最大值；如果`nv.Xset`里为空，那么`seqNo`就等于当前结点的低水位。
# 数据清空
1、何时清空`blockstore`?
* 当节点接受到的`checkpoint`对应`block`的`seqNo`大于本节点的高水位并且大于高水位的`checkpoint`的个数大于`f+1`的时候，那么该节点刚执行完的`block.seqNo`对应的`checkpoint`将永远也达不到`stable`状态（`stable`状态是指收到`2f+1`条针对该`block.seqNo`的`checkpoint`信息），因为别的节点比本节点快太多，本节点错过了接受其他节点发送该`block.seqNo`对应的`checkpoint`的时机。在这种状况下，本节点将会清空`blockStore`、`outstandingBlocks`，从数据库里也删除`block`，重新定义高低水位。当新的区块来到时，如果是非主节点就会调用`recvPrePrepare()`,在其中针对`block`的`seqNo`在新的高低水位中进行判断；如果该节点是主节点，它就会调用`sendPrePrepare`，此时分配的`seqNo`就不在高低水位之间，就会触发`viewchange`，在`viewchange`的过程中会将`pbftcore.seqNo`更新为当前的低水位或者是`seqNo`就等于`nv.Xset`里存的`seqNo`的最大值。

2、何时清空`pset`、`qset`?

3、何时清空`certstore`?