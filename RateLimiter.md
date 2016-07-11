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