## Java
* [CPU Load过高问题分析和解决方案：死循环和HashMap在多线程时存在并发问题（ConcurrentHashMap） -- 张新波 (yikebocai)](http://yikebocai.com/2014/11/cpu-load-too-high/)

## Nginx
#### 长连接
* [Nginx性能优化 -- 张新波 (yikebocai)](http://yikebocai.com/2014/10/nginx-performance-tunning/)
 * 问题现象：调用超时
 * 解决思路：从“Nginx长连接优化->Nginx日志->Tomcat应用日志->TIME_WAIT的连接特别多->重用Socket连接->Nginx日志盲区(后端应用服务器Tomcat的响应时间、IP)->Java进程不在->Nginx调用上游服务超时设置”
* [Nginx与Tomcat、Client之间请求的长连接配置不一致问题分析解决](http://bert82503.iteye.com/blog/2152613)
* [“服务端长连接与客户端短连接引起Nginx产生大量"TIME_WAIT"状态的线程”的问题分析解决](http://bert82503.iteye.com/blog/2147899)

## Redis
#### Jedis
* ["Redis客户端连接数一直降不下来"的问题分析解决](http://bert82503.iteye.com/blog/2183498)

## MySQL
#### SQL
* [“查询SQL过滤和排序条件涉及的表字段未创建索引”引起慢查询问题，优化后执行时间从70+s下降到0.01s以下](http://bert82503.iteye.com/blog/2212968)