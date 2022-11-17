## 1、JDK的安装

* [how to install java 8 in ubuntu 16.04?](https://askubuntu.com/questions/762999/how-to-install-java-8-in-ubuntu-16-04)
```
sudo apt-get install openjdk-8*
```

## 2、Jmeter的安装：

Jmeter下载地址：https://jmeter.apache.org/download_jmeter.cgi


## 3、在linux系统下创建：

   a、mkdir /home/jmeter
   
   b、将Jmeter安装包解压到这里：tar -zxvf apache-jmeter-5.4.1.tar.gz

 

## 4、配置环境变量：在/etc/profile最后一行：unset i后面加入：下面一段保存。
```
export JMETER_HOME=/home/jmeter/apache-jmeter-5.4.1
export PATH=${JMETER_HOME}/bin:$PATH
```
 

## 5、执行：source /etc/profile 使配置生效。

 

## 6、验证jmeter是否安装成功：jmeter --version

 

## 7、执行压测：

```
jmeter -n -t test.jmx -l test.jtl -e -o /jmeter/test/report
```
```
-----------------------------------
Linux安装jmeter
https://blog.51cto.com/u_15075521/3342804
```