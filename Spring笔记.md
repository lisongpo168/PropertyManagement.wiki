Spring的IoC容器主要有两种，即BeanFactory和ApplicationContext。

BeanPostProcessor的概念容易与BeanFactoryPostProcessor的概念混淆。但只要记住Bean-
PostProcessor是存在于对象实例化阶段，而BeanFactoryPostProcessor则是存在于容器启动阶段， 这两个概念就比较容易区分了。

自动注入bean：@Component/@Service/@Named("beanId")

yml配置文件（YAML），封装对象很方便，以数据为中心，比property文件强大很多。key: value，student: {name: xiaoming, age: 10}

Spring 解决企业开发的复杂性
    IOC： 控制反转 DI
    AOP：面向切面（动态代理），不影响原来业务的情况下，动态增加功能，日志，事务，安全

SpringBoot，Spring的升级版，新一代JavaEE开发标准，开箱即用，约定大于配置

单体架构->微服务架构（模块化，功能化，代码没有变化，问题：1.这么多服务，客户端如何去访问 2.这么多服务，服务之间如何通信 3.这么多服务，怎么治理 4.这么多服务，服务挂了怎么办）

SpringCloud生态

解决方案 

1.Spring Cloud Netflix一站式解决方案【2018停】， api:zuul,Feign：同步并阻塞 服务注册与发现：Eureka 熔断机制：Hystrix

2.Dubbo+Zookeeper 不完善 API没有，Dubbo异步非阻塞RPC 服务注册与发现：Zookeeper（Hadoop-Hive） 熔断机制：没有借助于Hystrix

3.Spring Cloud Alibaba一站式解决方案

服务网格：Server Mesh。Istio

Spring bean线程安全吗？ 不一定，bean跟spring容器无关，跟自己写的代码有关系；spring只是容器而已。

