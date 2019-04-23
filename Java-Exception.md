# Java Exception
Java中有个Throwable类，有两个类继承自它，如下图  
![异常类继承图](https://github.com/jiangchang-start/java-base/blob/master/png/Throwable.png)  
如上所示Java的异常分为两类，一类是Error，这种错误是致命的会使程序挂掉，如虚拟机错误，线程死锁等；另一类是Exception，它又分两种类型，非检查异常和检查异常，非检查异常都继承自RuntimeException，这种异常不强制程序员去捕获，若不捕获java虚拟机会自动捕获抛出错误，大多数情况是代码本身有问题应该从逻辑上去解决改进，而检查异常与之相对，代码中必须添加捕获语句处理该异常