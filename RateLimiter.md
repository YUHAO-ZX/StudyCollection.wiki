google RateLimiter 解读

1.使用
```
RateLimiter r = RateLimiter.create(10);
        for(int i=0;i<10;i++){
            if(!r.tryAcquire()){
                //TODO 被限流
                return ;
            }
            //TODO 业务代码
        }
```

2.源码：tryAcquir()
```
public boolean tryAcquire(int permits, long timeout, TimeUnit unit) {
    long timeoutMicros = max(unit.toMicros(timeout), 0);//获取超时
    checkPermits(permits);//参数检测
    long microsToWait;
    synchronized (mutex()) {//锁
      long nowMicros = stopwatch.readMicros();//读取stopwatch创建后到此刻的微秒数（1微秒=1/1000 毫秒）
      if (!canAcquire(nowMicros, timeoutMicros)) {//判断是否被限流
        return false;
      } else {
        microsToWait = reserveAndGetWaitLength(permits, nowMicros);//核心函数，处理限流逻辑
      }
    }
    stopwatch.sleepMicrosUninterruptibly(microsToWait);
    return true;
  }
```