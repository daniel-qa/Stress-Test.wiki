https://www.blazemeter.com/blog/jmeter-non-gui-mode

# JMeter Non-GUI Mode


* 1. USE THE COMMAND LINE
 
You can execute JMeter test from the command line. It is as simple as
``` 
jmeter -n -t your_script.jmx
```
```
jmeter -n -t my_test.jmx -l log.jtl
``` 
> 用 excel 就可以查看 log.jtl

* 參數說明 
```
-n - tells JMeter to run in non-GUI mode
-t - specifies the path to source .jmx script to run
-l: Name of JTL(JMeter text logs) file to log results
-j: Name of JMeter run log file
-R: list of remote servers,
-H: proxy server hostname or ip address
-P: proxy server port
```