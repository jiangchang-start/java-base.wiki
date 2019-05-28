# 优秀资源
[Java魔法类：Unsafe应用解析](https://tech.meituan.com/2019/02/14/talk-about-java-magic-class-unsafe.html)
# Unsafe操作内存
```java
private static void testUnsafeMemory(Unsafe unsafe) {
        final int SIZE = 20;
        long l = unsafe.allocateMemory(SIZE);
        System.out.println("l = " + l);
        int step = 1;
        System.out.println("Unsafe.getByte before set: "+unsafe.getByte(l + step));
        unsafe.setMemory(l, SIZE, (byte) 1);
        System.out.println("Unsafe.getByte after set: "+unsafe.getByte(l + step));
        unsafe.freeMemory(l);
    }
```
输出结果为
```
l = 140424069067056
Unsafe.getByte before set: 0
Unsafe.getByte after set: 1
```
如果将代码中的step改为20，结果输出为：
```
l = 140424069067056
Unsafe.getByte before set: 0
Unsafe.getByte after set: 0
```
这说明我们访问到了未分配的地址，这是非常危险的操作，因此除非明白自己在做什么，否则不要使用Unsafe类操作内存。DirectBuffer中有使用Unsafe类做内存管理。