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
每个Thread中都包含一个ThreadLocalMap变量，该变量以ThreadLocal作为键。ThreadLocalMap里面包含了一个Entry内部类，该类继承自WeakReference<ThreadLocal<?>> 。这里使用弱引用的方式是为了在垃圾回收时将ThreadLocal变量回收。
# 内存泄漏
ThreadLocal运用不当会产生内存泄漏的风险。一般而言，当线程结束关闭时，其包含的ThreadLocal变量也被回收，但是在线程池中使用时，线程不会被释放，那么其中的ThreadLocal有强引用不会被回收。只有显示的调用ThreadLocal的remove方法才行。