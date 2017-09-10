
1. persistent search: Prospective search
like pubsub, alerting. people ask question firstly. and when the system get update, the system will notify the user.


# 存储有哪些需求？
## 读取模式
* 全文检索 （搜索引擎 ES， solr）
* 关联检索 （主键关联 relational database， key value store or graph store）
* 主键检索 （key value store）；主键 + version检索 （how？）


# 对象管理

* 在线对象历史

这要求系统中加入的记录不能被修改，每次修改都是一条新纪录。append-only 模式。

如查看历史上某个时刻的状态。
加载该对象在某时刻之前的状态，取个属性的最新状态。

如查看当前时刻的状态。

查看对象某一时间段的状态

* 编辑对象


# 并行分析
* 同样的数据，不同的模型（不同的假设分析)

基于分析沙箱将不同的分析隔离
不同的用户可以copy一份数据，并在其上进行分析。
采用copy-on-write，软拷贝模式
一个分析师有他自己的分析工作区

# 细粒度的变化共享
* 更新
分析师用企业数据库的对象覆盖分析工作区的对象

* 发布
分析师将自己对对象的修改提交的企业数据仓库中




# todo
branching history of investigation?
分析也是有历史的。how?

how to load links?
链接是两个对象之间的关系，如和加载links比加载对象更有趣。

how to solve conflicts?
当分析师发布publish自己对对象的修改时，如果和database有冲突时如何解决？不丢失信息是关键。

synchronizing external indices(search server)
indices 如何支持多版本？

* 关系需要索引吗？
* 索引需要支持re-visioning吗？ 需要！ how？


