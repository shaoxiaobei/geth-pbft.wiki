# 一、
* 出现的问题：还是在`func (instance *pbftCore) processNewView() events.Event`里报的错：
```
2017/11/14 21:30:03 Replica 2 missing assigned, non-checkpointed request batch ?�����t ��4�����Q��-���y��<r
2017/11/14 21:30:03 Replica 2 requesting to fetch batch ?�����t ��4�����Q��-���y��<r

```
* 解决问题的方法：首先改一下输出格式，把`%s`换成`%x`。