最近项目中好多地方都需要用到定时器，一开始用的是netty的hashWheel，后来发现删除任务的时候不是很好删除，于是就放弃了，然后选择了Quartz。

hashWheel定时器和Quartz的区别：
1）Quartz将定时任务分为任务和触发器，而hashWheel只有任务的概念

2）Quartz通过一个TreeSet对所有的触发器进行管理，而hashWheel通过一个hash轮来对所有的任务进行管理

3）Quartzl能够非常方便的删除定时任务，而netty的hashWheel暂时没有删除任务的接口（除非自己实现一个hashWheel定时器）

4）Quartz有一个专门的调度线程对任务进行管理，任务执行有另外专门的线程池，而hashWheel用一个线程实现对任务的管理和任务的执行。

5）Quartz能够通过序列化，将定时任务保存在数据库，而hashWheel不能

总的来说，Quartz的功能相对强大，而hashWheel相对要轻量级一点。
开发文档：https://www.cnblogs.com/langtianya/archive/2013/05/15/3079109.html