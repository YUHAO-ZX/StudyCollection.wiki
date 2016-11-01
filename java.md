### 1.获取类加载的路径(排查包冲突问题)
```
StopWatch.class.getResource("").getPath();
result:file:/Users/niceday/.m2/repository/commons-lang/commons-lang/2.6/commons-lang-2.6.jar!/org/apache/commons/lang/time/
```
