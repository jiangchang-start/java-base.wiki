# 强引用
正常创建的对象都是强引用，如：
```java
Object o = new Object();
```
对象的强引用存在时，虚拟机gc及时发出内存溢出异常也不会回收该对象。除了强引用外，Java还引入了SoftReference，WeakReference，PhantomReference，FinalReference ，这些类放在java.lang.ref包下，Java额外引入这个四种类型引用主要目的是在jvm 在gc时，按照引用类型的不同，在回收时采用不同的逻辑。可以把这些引用看作是对对象的一层包裹，jvm根据外层不同的包裹，对其包裹的对象采用不同的回收策略，或特殊逻辑处理。 这几种类型的引用主要在jvm内存缓存、资源释放、对象可达性事件处理等场景会用到。
# 软引用
强度比强引用更弱，对于软引用关联的对象，在系统将要发生内存溢出异常之前（各JVM实现不同），会把这些对象列入垃圾回收范围中进行回收。如果这次回收还没有足够内存，则抛出内存异常。<br/>
使用SoftReference类实现软引用，vm参数-verbose:gc -Xms1m -Xmx1m
```java
final int K = 1024;
SoftReference<byte[]> softReference = new SoftReference(new byte[500*K]);
System.out.println("Before gc: softReference=" + softReference.get());
SoftReference<byte[]> softReference1 = new SoftReference(new byte[500*K]);
System.out.println("After gc: softReference=" + softReference.get());
System.out.println("After gc: softReference1=" + softReference1.get());
```
结果输出：
```
[GC (Allocation Failure)  507K->456K(1536K), 0.0018924 secs] //由于只给了1m的空间，剩余空间不够500k
Before gc: softReference=[B@606d8acf
[Full GC (Ergonomics)  1030K->808K(1536K), 0.0062238 secs]
[GC (Allocation Failure)  808K->877K(1536K), 0.0010673 secs]
[Full GC (Allocation Failure)  877K->295K(1536K), 0.0074190 secs]
After gc: softReference=null // 空间不够用导致softReference引用的对象被JVM回收
After gc: softReference1=[B@782830e
```
# 弱引用
强度比软引用更弱，被弱引用关联的对象只能存活到下一次垃圾回收发生之前。当发生GC时，无论当前内存是否足够，都会回收掉**只**被弱引用关联的对象。<br/>
使用WeakReference类实现弱引用
```java
WeakReference<InnerObject> weakReference = new WeakReference(new Object());
System.out.println("Before gc: weakReference=" + weakReference.get());
System.gc();
System.out.println("After gc: weakReference=" + weakReference.get());
```
输出为：
```
Before gc: weakReference=java.lang.Object@c2e1f26
[GC (System.gc())  1310K->424K(62976K), 0.0010788 secs]
[Full GC (System.gc())  424K->309K(62976K), 0.0068732 secs]
After gc: weakReference=null
```
可以看到，在进行了gc后，weakReference引用的对象被回收了。
# 虚引用
一个对象是否有虚引用的存在，完全不会对其生存时间构成影响，也无法通过虚引用取得一个对象的实例。为一个对象设置虚引用关联的**唯一目的**就是能够在这个对象被垃圾回收器回收掉后收到一个通知。<br/>
使用PhantomReference类实现虚引用：
```java
ReferenceQueue<Object> referenceQueue = new ReferenceQueue<>();
PhantomReference<Object> phantomReference = new PhantomReference(new Object(), referenceQueue);
```
可以通过referenceQueue获取将要回收的对象，对其做一些额外操作。
# Final引用
FinalReference 引用类型主要是为虚拟机提供的。
# 优秀资源
[Java Reference详解](https://my.oschina.net/robinyao/blog/829983)
