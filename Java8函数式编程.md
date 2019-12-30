Java8函数式编程

1. Consumer是一个函数式编程接口； 顾名思义，Consumer的意思就是消费，即针对某个东西我们来使用它，因此它包含有一个有输入而无输出的accept接口方法； 
除accept方法，它还包含有andThen这个方法；

Consumer c = (o)->{ System.out.println(o); };

Consumer c = System.out::println;

c.andThen(c1).accept("hello world");

2. Function

