### 1.netstat

#### 查看监听的端口

```
1.netstat -nat |grep LISTEN
2.显示和tcp相关端口占用：netstat -t 
3.显示和udp相关：netstat -u
4.显示某进程的所有网络连接信息：netstat -p PID
5.查找ssh连接出口：netstat -ap | grep ssh
6.找出指定端口的进程：netstat -an | grep ':80'
7.显示网络接口：netstat -i
8.显示详细信息，像是 ifconfig :netstat -ie
```

### iftop
```
流量查看：iftop  
TX：发送流量
RX：接收流量
TOTAL：总流量
Cumm：运行iftop到目前时间的总流量
peak：流量峰值
rates：分别表示过去 2s 10s 40s 的平均流量
```

### ifstat
```
监控网卡上传下载流量
系统不一定自带，iftop需要安装
```
### iptraf
```
流量监控，系统一般自带
```
[查看具体端口流量](http://blog.sina.com.cn/s/blog_517e2e1b01010kme.html)

### grep

```
1.反向grep：grep -v file_name
2.grep 或：grep 'TIME|LISTEN' -E
3.grep -m 3  fileName  查询3行
```

### wc 统计
```
1.行数：wc -l
2.字数：wc -w
```

### passwd

```
修改root密码：sudo passwd
```

### 查看系统信息
```
1.系统版本
cat /proc/version

2.套接字使用情况（可快速查看端口占用数目）
cat /proc/net/sockstat

3.查看系统最大线程数
cat /proc/sys/kernel/threads-max


```

### window上传下载
```
安装：apt-get install lrzsz
下载：sz
上传：rz -be

```

### awk
```
awk '过滤条件  [BEGIN{...}][{执行命令} END{...}]'
参考文档：http://www.gnu.org/software/gawk/manual/gawk.html
通过命令文件：awk -f source-file input-file1 input-file2
冲突字符处理：http://www.gnu.org/software/gawk/manual/gawk.html#Escape-Sequences
另外一种特殊字符处理：awk -v sq="'" 'BEGIN { print "Here is a single quote <" sq ">" }'    定义变量
正则表达式：awk '/li/ { print $0 }' mail-list   /正则表达式/  用于过滤和匹配
内置方法：1.length($0)  求长度   2.rand()  随机数    
定义变量是无需声明：ls -l files | awk '{ x += $5 }  END { print "total bytes: " x }'   其中的X是没有提前声明的
查owl日志，耗时发掘：grep cost_time owl_2017-02-22.log | grep ' 17:20:57' |  awk -F '\001' '{print $8 }' | awk -F '\004' '{if($1>0)print $1}'

```

### ps
```
查看某进程的线程：ps -mp pid -o THREAD,tid,time  
```