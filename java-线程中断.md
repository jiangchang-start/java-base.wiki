# java线程中断
Thread类中有几个函数容易混淆，分别是：
* interrupt()
* interrupted()
* isInterrupted(Boolean)
## interrupt
```java
public void interrupt() {
    if (this != Thread.currentThread())
        checkAccess(); // 查看是否拥有改变该线程状态的权限

    synchronized (blockerLock) {
        Interruptible b = blocker;
        if (b != null) {
            interrupt0();           // 调用jni设置中断状态
            b.interrupt(this);
            return;
        }
    }
    interrupt0();
}
```
按照Javadoc中的描述，调用该方法分以下几种状况:
* 非当前线程调用，需要检验权限是否合法
* 线程被wait、join、sleep函数阻塞，则会清除中断状态，同时接收中断异常
* 线程阻塞在一个InterruptibleChannel的I/O，该Channel会关闭，线程设置中断标志，同时受到ClosedByInterruptException
* 线程阻塞在Selector，调用该方法将设置中断标志，并从selection操作立马返回，和调用Selector的wakeup方法表现一致
* 以上都未发生，设置中断标志
* 线程处于非激活状态，不发生任何事
## interrupted
查看当前线程是否被中断过，该方法会清空中断状态。
## isInterrupted
查看当前线程是否被中断过，不会清空中断状态。