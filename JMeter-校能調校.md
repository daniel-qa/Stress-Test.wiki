# 校能調校

[修改jmeter jvm参数](https://www.cnblogs.com/onmyway20xx/p/4635656.html)
记录下常用的linux下 jmeter jvm参数修改,打开jmeter安装目录/bin/jmeter(非jmeter.sh)
  1. 修改默认堆内存大小    
Xms是初始的heap大小、Xmx是最大的heap大小
```
#默认的  
HEAP="-Xms512m -Xmx512m" 

#修改后
HEAP="-Xms1024m -Xmx1024m"
```