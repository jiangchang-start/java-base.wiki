# AbstractQueuedSynchronizer
AQS的Javadoc描述是：提供了一种依赖于FIFO等待队列的同步器框架。具体实现的时候只需要实现类中的某些方法即可。 
* AQS中包含一个volatile的state变量用来表示共享资源
* AQA中包含 head、tail 节点，head节点表示获取了资源的线程，tail 节点则用来插入新的节点
* 同时包含一个CLH队列用来保存竞争资源的线程。 
```
      +------+  prev +-----+       +-----+ 
 head | Node | <---- |     | <---- |     |  tail 
      +------+       +-----+       +-----+ 

```
* Node节点有两种形式，EXCLUSIVE 和 SHARED 两种方式
* Node节点中存在表示状态的 waitStatus 属性，该属性有三种状态：CANCELLED,SIGNAL,CONDITION,PROPAGATE
## 重点函数
### acquire
```java
   public final void acquire(int arg) {
        if (!tryAcquire(arg) &&
            acquireQueued(addWaiter(Node.EXCLUSIVE), arg)) // acquireQueued 返回的是是否中断过，由于里面调用了Thread.interrupted()方法，导致中断状态擦除，因此需要再次调用interrupt方法来设置中断状态
            selfInterrupt(); // 中断过则需要重置中断标志
    }
```
tryAcquire函数用来直接尝试获得锁，acquireQueued通过FIFO队列，当节点处于第二个节点时去尝试调用节点。
# ReentrantLock可重入锁
ReentrantLock里定义了两种同步方式，NonfairSync 和 FairSync，观察二者lock方法：
NonfairSync
```java
final void lock() {
    if (compareAndSetState(0, 1))
        setExclusiveOwnerThread(Thread.currentThread());
    else
        acquire(1);
    }
}
```
FairSync
```java
final void lock() {
   aquire(1); 
}
```
发现 NonfairSync 会首先调用 compareAndSetState 来尝试获得锁，而FairSync为了保证先到先得则不会。深入到acquire方法中都有对tryAcquire方法的调用，只不过两个类中实现方式不同。 
NonfairSync
```java
        final boolean nonfairTryAcquire(int acquires) {
            final Thread current = Thread.currentThread();
            int c = getState();
            if (c == 0) {
                if (compareAndSetState(0, acquires)) {
                    setExclusiveOwnerThread(current);
                    return true;
                }
            }
            else if (current == getExclusiveOwnerThread()) {
                int nextc = c + acquires;
                if (nextc < 0) // overflow
                    throw new Error("Maximum lock count exceeded");
                setState(nextc);
                return true;
            }
            return false;
        }
```
FairSync
```java
         protected final boolean tryAcquire(int acquires) {
            final Thread current = Thread.currentThread();
            int c = getState();
            if (c == 0) {
                if (!hasQueuedPredecessors() && // 不同之处
                    compareAndSetState(0, acquires)) {
                    setExclusiveOwnerThread(current);
                    return true;
                }
            }
            else if (current == getExclusiveOwnerThread()) {
                int nextc = c + acquires;
                if (nextc < 0)
                    throw new Error("Maximum lock count exceeded");
                setState(nextc);
                return true;
            }
            return false;
        }
```
可以发现公平锁多了个 hasQueuedPredecessors 函数调用，该函数去查看队列中是否有等待时间更长（更靠近对首）的节点，有则不获取锁。