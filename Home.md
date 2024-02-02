# 性能工程（Performance Engineering）

* 1 .负载测试（Load Testing）：

目的： 评估系统在**正常和峰值负载情况下的性能**。

方法： 模拟并逐渐增加用户负载，观察系统的响应时间、吞吐量和资源利用率等性能指标。

* 2 .压力测试（Stress Testing）：

目的： 评估系统在**超过正常负载的条件下的性能极限**。

方法： 增加负载到系统的极限，观察系统是否能够正常运行，以及在负载超过极限时是否出现问题。

* 3 . 浸泡测试（Soak Testing）：

目的： 评估系统在**持续负载下的稳定性和可靠性**。

方法： 在系统上施加正常或预期的负载，并持续一段较长的时间，观察系统在此期间的性能表现。

* 4 . 持久性测试（Endurance Testing）：

目的： 评估系统在**长时间运行下的性能和稳定性**。

方法： 在系统上施加负载，并持续一段较长的时间，观察系统在此期间是否出现性能问题，如**内存泄漏**等。

* 5 . 并发测试（Concurrency Testing）：

目的： 评估系统在**多个用户同时执行操作时的性能**。

方法： 模拟并发用户交互，观察系统的响应时间和吞吐量。


## JMeter

## 基礎
### [Linux 安裝JMeter](https://github.com/daniel-qa/Stress-Test/wiki/Linux-%E5%AE%89%E8%A3%9DJMeter)
### [Non-GUI Mode](https://github.com/daniel-qa/Stress-Test/wiki/JMeter-Non-GUI-Mode#jmeter-non-gui-mode)
### [使用者自定變數](https://github.com/daniel-qa/Stress-Test/wiki/%E4%BD%BF%E7%94%A8%E8%80%85%E8%87%AA%E5%AE%9A%E8%AE%8A%E6%95%B8)
### [Status Code]()
## 進階
### [效能調校](https://github.com/daniel-qa/Stress-Test/wiki/JMeter-%E6%A0%A1%E8%83%BD%E8%AA%BF%E6%A0%A1)

# 網站速度測試

網站速度測試可以幫助您分析什麼？[#](https://www.keycdn.com/blog/website-speed-test-tools#what-can-a-website-speed-test-help-you-analyze)

以下是使用網站速度測試工具的幾種常見方式：

```
查明哪些網站資產導致加載時間緩慢

檢測阻塞渲染的 JavaScript/CSS

第一個字節的測試時間（[TTFB](https://www.keycdn.com/blog/a-slow-website-time-to-first-byte-ttfb)）

分析總加載時間、頁面大小和請求計數
[分析 HTTP 標頭](https://www.keycdn.com/blog/http-cache-headers)

衡量 CDN 的性能

驗證您的 CDN 是否正在快速加載正確的資產

```
## 網站速度概念
![](https://www.keycdn.com/img/blog/speed-test-concepts.webp)