
1. persistent search: Prospective search
like pubsub, alerting. people ask question firstly. and when the system get update, the system will notify the user.


存储有哪些需求？


# 对象管理

* 查看对象历史

这要求系统中加入的记录不能被修改，每次修改都是一条新纪录。append-only 模式。

如查看历史上某个时刻的状态。
加载该对象在某时刻之前的状态，取个属性的最新状态。

如查看当前时刻的状态。

查看对象某一时间段的状态

* 同样的数据，不同的模型（不同的假设分析)
基于分析沙箱将不同的分析隔离
不同的用户可以copy一份数据，并在其上进行分析。
采用copy-on-write，软拷贝模式
一个分析师有他自己的分析工作区





