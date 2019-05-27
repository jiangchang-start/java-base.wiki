# ThreadLocal
每个ThreadLocal能够放一个线程级别的变量，可是他又能够被所有线程共享使用，同时能保证线程安全。
基本用法
```java
ThreadLocal<String> threadLocalA = new ThreadLocal<>();
threadLocalA.set("张三");
String name = threadLocalA.get();
threadLocalA.remove();
```
# 实现方式
每个Thread中都包含一个ThreadLocalMap变量，该变量以ThreadLocal作为键