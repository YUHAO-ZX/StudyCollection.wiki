### 1.netstat

#### 查看监听的端口

```
netstat -nat |grep LISTEN
显示和tcp相关端口占用：netstat -t 
显示和udp相关：netstat -u
显示某进程的所有网络连接信息：netstat -p PID
查找ssh连接出口：netstat -ap | grep ssh
```

### grep

```
1.反向grep：grep -v file_name
2.grep 或：grep 'TIME|LISTEN' -E
```

### wc 统计
```
1.行数：wc -l
2.字数：wc -w
```
