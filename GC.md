### 1.理论
[原理](http://www.cnblogs.com/hnrainll/archive/2013/11/06/3410042.html)
－[工具使用](http://www.importnew.com/2057.html)

### 2.工具

#### jstat
```
1.查看各内存区使用占比和gc次数，时间
＝＝》》
命令：jstat -gcutil PID 2000（刷新间隔时间）

2.jstat －gc PID 2000（刷新间隔时间）
说明：结果S0C，S1C  表示改servior区的容量，单位KB
```

#### jmap
```
1.查看内存中对象数目：./jmap -histo -F PID
2.dump内存：jmap -dump:format=b,file=文件名 [pid]
```

#### jstack
```
查看线程状态：./jstack -F PID
```

#### Jprofile
```
1.UI工具，全面监控虚拟机状态
2.需要在服务器上进行配置并启动
```

### 3.启动参数


### 4.相关参考
[jstat说明](http://blog.sina.com.cn/s/blog_5f5716580100u76r.html)
－