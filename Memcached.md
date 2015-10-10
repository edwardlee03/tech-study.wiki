What is Memcached?
> * Free & open source, high-performance, distributed memory object caching system, generic in nature, but intended for use in speeding up dynamic web applications by alleviating database load.
* Memcached是免费和开源、**高性能**、**分布式**的**内存对象**_缓存系统_，但本质上，其适用于“通过**减轻数据库负载**来**加快动态Web应用程序的访问速度**”。

### 『参考资料』
1. [Memcached - Wikipedia](https://en.wikipedia.org/wiki/Memcached) (相关资料入口)
* [memcached - a distributed memory object caching system](http://www.memcached.org/)
* [memcached - GitHub](https://github.com/memcached/memcached)（doc/目录包含LRU、协议、线程模型文档，scripts/目录提供了一些脚本工具）
* [Wiki - Memcached](https://code.google.com/p/memcached/wiki/NewStart)
* Memcached FAQ

### 『必读文章』
* [Memcached全面剖析--PDF总结篇 -- Charlee Li](http://blog.charlee.li/memcached-pdf/)
* [Memcached全面剖析](http://bert82503.iteye.com/blog/2118146)

### 『Tools』
* [memcached-tool - Memcached状态统计和管理工具](https://github.com/EdwardLee03/memcached/blob/master/scripts/memcached-tool)
 * 显示Slab Classes的统计信息、显示服务器的一般状态信息、显示服务器的设置信息
* [memcache-top - 实时查看Memcached的命中率和网络流量](https://github.com/eculver/memcache-top)

### 『线上问题』
* [Memcached数据被踢(evictions>0)现象分析 -- Tim Yang](http://timyang.net/data/memcached-lru-evictions/)
 * 过期的数据如果没被显式调用get，则也要占用空间。
 * 过期的不要和不过期的数据存在一起，否则不过期的可能被踢。
 * 从节约内存的角度考虑，即使数据会过期，也不要轻易使用随机字符串作为key，尽量使用定值如uid，这样占用空间的大小相对固定。
 * 估算空间大小时请用slab size计算，不要按value长度去计算。