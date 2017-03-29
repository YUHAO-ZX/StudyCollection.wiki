### 1.获取类加载的路径(排查包冲突问题)
```
StopWatch.class.getResource("").getPath();
result:file:/Users/niceday/.m2/repository/commons-lang/commons-lang/2.6/commons-lang-2.6.jar!/org/apache/commons/lang/time/
```

### 2.AtomicBoolean
```
AtomicBoolean b = new AtomicBoolean(false);
if(b.compareAndSet(false,true)){
   //初始化工作
}

此效率比synchronized，快至少3倍

```

### 3.android热修复
```
原理：获取classLoader进行动态替换
工具：tinker
链接：https://github.com/baidao/tinker-manager
```

### 4.自旋
```
生产消费者模式，当消费快于生产的时候，可以用自旋＋Thread.yield();来防止空转

自旋是为了防止线程消费慢，yield是防止不断空转
```

### 5.生产消费模型
```
非分布式的情况使用：blockqueue,性能高点的用：disruptor
分布式使用：消息，如kafuka

为什么需要生产消费模型：
1.系统之间或则模块之间解耦：多消费者，多生产者问题
2.控制并发顺序
```

### 6.unsafe
```
```

### 7.有问题的共享（假共享）
```
http://ifeve.com/false-sharing/
http://ifeve.com/disruptor-cacheline-padding/
disruptor 中使用了相关方法提高性能
```

### 8.内存屏障
```
http://ifeve.com/disruptor-memory-barrier/
volatile:是机器指令，表示在操作有此标准的对象的时候，所有cpu缓存中应该是修改后的最新值。会刷新此值的缓存，从而不需要考虑对该字段进行加锁
```

### 9.disruptor
```
1.ringBuffer容量为什么要是2的次方
答：方便快速计算数组下标，sequenceId & (容量－1)    比  ％   更快
```

### 10.java condition  实现阻塞队列
```
class BoundedBuffer {
    <b>final Lock lock = new ReentrantLock();</b>
    final Condition notFull  = <b>lock.newCondition(); </b>
    final Condition notEmpty = <b>lock.newCondition(); </b>
 
    final Object[] items = new Object[100];
    int putptr, takeptr, count;
 
    public void put(Object x) throws InterruptedException {
      <b>lock.lock();
      try {</b>
        while (count == items.length)
          <b>notFull.await();</b>
        items[putptr] = x;
        if (++putptr == items.length) putptr = 0;
        ++count;
        <b>notEmpty.signal();</b>
      <b>} finally {
        lock.unlock();
      }</b>
    }
 
    public Object take() throws InterruptedException {
      <b>lock.lock();
      try {</b>
        while (count == 0)
          <b>notEmpty.await();</b>
        Object x = items[takeptr];
        if (++takeptr == items.length) takeptr = 0;
        --count;
        <b>notFull.signal();</b>
        return x;
      <b>} finally {
        lock.unlock();
      }</b>
    }
  }

    private void enqueue(E x) {
        final Object[] items = this.items;
        items[putIndex] = x;
        //如果超出了空间，从0开始继续写
        if (++putIndex == items.length)
            putIndex = 0;
        count++;
        notEmpty.signal();
    }

    private E dequeue() {
        final Object[] items = this.items;
        @SuppressWarnings("unchecked")
        E x = (E) items[takeIndex];
        items[takeIndex] = null;
        if (++takeIndex == items.length)
            takeIndex = 0;
        count--;
        if (itrs != null)
            itrs.elementDequeued();
        notFull.signal();
        return x;
    }
```