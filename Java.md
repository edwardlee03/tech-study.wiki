Java is a general-purpose computer programming language that is concurrent, class-based, object-oriented, and specifically designed to have as few implementation dependencies as possible. It is intended to let application developers "write once, run anywhere" (WORA), meaning that compiled Java code (bytecode) can run on all platforms that support Java without the need for recompilation. （特点：并发、基于类、面向对象；目标：一次编写，随处运行；跨平台实现：字节码技术）

### 『参考资料』
1. [Java (programming language) - Wikipedia](https://en.wikipedia.org/wiki/Java_(programming_language)) （相关资料入口）
1. [Java SE at a Glance (Overview)](http://www.oracle.com/technetwork/java/javase/overview/index.html) （Java SE概述：新功能）
[Java SE Downloads](http://www.oracle.com/technetwork/java/javase/downloads/index.html) （下载JDK、Demos and Samples、Documentation）
1. [Java SE Documentation](http://www.oracle.com/technetwork/java/javase/documentation/index.html) （下载JDK文档：[8](http://www.oracle.com/technetwork/java/javase/documentation/jdk8-doc-downloads-2133158.html)、[7](http://www.oracle.com/technetwork/java/javase/documentation/java-se-7-doc-download-435117.html)，包括[Java SE技术文档](http://docs.oracle.com/javase/)、自述文件(README Files)、发行说明(Release Notes)）
1. [Java SE Community at a Glance](http://www.oracle.com/technetwork/java/javase/community/index.html) （社区概述）
1. [Java SE Technologies](http://www.oracle.com/technetwork/java/javase/tech/index.html) （Java SE技术(平台概述)）
1. [Java Language and Virtual Machine Specifications](http://docs.oracle.com/javase/specs/) （Java语言和虚拟机规范）
1. [OpenJDK - Wikipedia](https://en.wikipedia.org/wiki/OpenJDK) （相关资料入口）
1. [OpenJDK](https://openjdk.java.net/)


### 『必读文章』 - 实践出真知！
1. [Java Developers (Java Resources for Developers)](http://www.oracle.com/technetwork/java/index.html)
 * Software Downloads - 下载 (Top Downloads, New Downloads)
 * Essential Links - 关键链接 (Java APIs, Technical Articles, New to Java, "The Java Source" Blog, Java Developer Newsletter, Java Magazine, Demos and Videos, java.net, Java User Groups, Java Community Process, Adopt A JSR)
 * Developer Spotlight - 开发人员聚焦
 * Blogs - 博客
 * Technologies - 技术 (Java SE - Overview (Java SE at a Glance - Java SE 一览))
2. [Java SE - Overview (Java SE at a Glance - Java SE 一览)](http://www.oracle.com/technetwork/java/javase/overview/index.html)
 * What's New - 新特性 (Java SE 8 is Now Available - 提供增强的开发人员生产力、通过减少的样板代码来显著地提高应用的性能、改进的集合和注解、简单的并行编程模型、更有效地使用现代多核处理器, Security of the Java Platform (Secure Coding Guidelines for Java SE), Java Mission Control, Archive of Technical Articles - 技术文章存档)
 * Updates
 * Training & Certification
 * Community - 社区 (Java 8 Event Kit, Adopt a JSR Program, Java.net - The Source for Java Technology Collaboration)
3. [Home：Java Platform, Standard Edition (Java SE) 8 Release 8](http://docs.oracle.com/javase/8/) - (Java SE 8 Documentation), Java SE 7 Documentation
 * About Java SE 8 - What's New (Features and Enhancements) 新功能和增强功能介绍, Compatibility Guide 兼容性指南, Known Issues 已知问题列表
 * Download and Install - Download and Installation Instructions 下载和安装说明
 * Write Your First Application - Get Started with Java Java入门
 * Learn the Language - [Java Tutorials Learning Paths](http://docs.oracle.com/javase/tutorial/tutorialLearningPaths.html) Java教程学习路径
 * Monitor and Troubleshoot - Java Mission Control Java任务控制台, Java Flight Recorder Java飞行记录仪, Troubleshooting Guide 故障排除指南, HotSpot Virtual Machine Garbage Collection Tuning Guide HotSpot虚拟机垃圾收集调优指南
 * Deploy - Deployment Guide 部署指南
 * Reference - Java SE API Documentation - JDK API文档, Developer Guides 开发人员指南, Java Language and Virtual Machine Specifications Java语言和虚拟机规范, Java SE Tools Reference for UNIX JDK工具列表参考
 * Release Notes - Java SE Release Notes JDK发布说明
 * 外部链接 - Java SE on OTN, Java SE Downloads, Java Training, Java Forums, Java Source blog, Java Tutorials blog
4. [Java SE - Downloads](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
 * Installation Instructions - 安装说明 (Java SE Installation Guide for OpenJDK 8), [JDK 7 and JRE 7 Installation Guide](http://docs.oracle.com/javase/7/docs/webnotes/install/index.html))
 * JDK Installation for Linux, Mac, Windows
 * JDK ReadMe - JDK自述（快速入门指南） ([8](http://www.oracle.com/technetwork/java/javase/jdk-8-readme-2095712.html), [7](http://www.oracle.com/technetwork/java/javase/jdk-7-readme-429198.html))
 * JDK File Structure
5. [The Java™ Tutorials](http://docs.oracle.com/javase/tutorial/) - Java教程（Java语言导学）
6. [New to Java - Overview (New to Java Programming Center)](http://www.oracle.com/technetwork/topics/newtojava/overview/index.html) - 新手学Java
7. [Java API Specifications](http://www.oracle.com/technetwork/java/api-141528.html)
8. [Java问题排查的Case - HelloJava](http://hellojava.info/) - bluedavy，毕玄（阿里同学遇到的问题）


### 『读书笔记(Books)』
* [《重读Java Tutorial》](http://www.gmw.cn/01ds/2003-03/05/08-1074E813713FCE3748256CE0000A13BC.htm) - 中华读书报


### 『问题排查工具箱(Toolkit)』 - 工欲善其事，必先利其器！
[Java程序员常用工具集 - 庄周梦蝶](http://www.blogjava.net/killme2008/archive/2012/04/17/374936.html)

#### 监视JVM
* [jps](http://docs.oracle.com/javase/8/docs/technotes/tools/unix/jps.html)（查看Java进程信息(PID)）
```
jps -l
jps -mlv | grep {app_name}
```
* [jstat](jdk-tool-jstat)
* [jmc](http://docs.oracle.com/javase/8/docs/technotes/tools/unix/jmc.html) （Java任务控件是一种分析、监视和诊断工具套件）

#### 监视Java应用程序
* [jconsole](http://docs.oracle.com/javase/8/docs/technotes/tools/unix/jconsole.html) （启动一个图形化控制台，允许您监控和管理Java应用程序）
* [jvisualvm](http://docs.oracle.com/javase/8/docs/technotes/tools/unix/jvisualvm.html) （可视化地监视、诊断和分析Java应用程序）

#### 故障排除
##### top - 系统负载(load average)\任务进程(Tasks)\CPU指标(%Cpu)\内存(Mem)/交换分区(Swap)
* [top(1) - Linux manual page](http://man7.org/linux/man-pages/man1/top.1.html)
* [Using the Linux Top Command](https://www.lifewire.com/linux-top-command-2201163)
* [Understanding the Load Average on Linux and Other Unix-like Systems](http://www.howtogeek.com/194642/understanding-the-load-average-on-linux-and-other-unix-like-systems/)
* [top - Linux实用命令](https://github.com/EdwardLee03/tech-study/wiki/Linux实用命令#top---系统负载load-average任务进程taskscpu指标cpu内存mem交换分区swap)

```
$ top -d 3 -u appweb -o %CPU
$ top -d 3 -u appweb -o RES
$ top -d 3 -u appweb -o TIME+
$ jps -lmv
$ top -d 3 -o %CPU -p 397

top - 23:41:48 up 395 days,  6:26,  1 user,  load average: 0.46, 0.42, 0.41
Tasks: 1659 total,   1 running, 1656 sleeping,   0 stopped,   2 zombie
%Cpu(s):  1.0 us,  1.5 sy,  0.0 ni, 97.5 id,  0.0 wa,  0.0 hi,  0.0 si,  0.0 st
KiB Mem:  65928188 total, 34067928 used, 31860260 free,   456540 buffers
KiB Swap:  7999484 total,    41492 used,  7957992 free.  1747168 cached Mem

  PID USER      PR  NI    VIRT    RES    SHR S  %CPU %MEM     TIME+ COMMAND
31600 appweb    20   0 30.420g 1.441g  13828 S   0.0  2.3  65:38.01 java
31067 appweb    20   0 1392520  88340  54480 S   6.0  0.1  52:33.10 chrome
```

##### 内存堆
* [jmap](http://docs.oracle.com/javase/8/docs/technotes/tools/unix/jmap.html) -dump:format=b,file=java.hprof pid （打印共享对象内存映射或堆内存详细信息）、-histo （打印堆的直方图）
* [Eclipse Memory Analyzer (MAT)](http://www.eclipse.org/mat/)：内存分析器
* [HeapHero - Java & Android Heap Dump Analyzer](http://heaphero.io/)（在线分析）
* [GCeasy - GC Log Analyzer](http://gceasy.io/)（在线分析）

##### 线程栈
* [jstack](http://docs.oracle.com/javase/8/docs/technotes/tools/unix/jstack.html) -l {pid} > jstack-{pid}.dump （打印Java线程的栈跟踪）
* [IBM Thread and Monitor Dump Analyze for Java](https://www.ibm.com/developerworks/community/groups/service/html/communityview?communityUuid=2245aa39-fa5c-4475-b891-14c205f7333c)：线程分析器
* [fastThread - Java Thread Dump Analyzer](http://fastthread.io/)（在线分析）


### 『Java线上问题排查Cases』
* [从一个故障说说Java的三个BlockingQueue -- HelloJava](http://hellojava.info/?p=464)
* [CPU Load过高问题分析和解决方案：死循环和HashMap在多线程时存在并发问题（ConcurrentHashMap） -- 张新波 (yikebocai)](http://yikebocai.com/2014/11/cpu-load-too-high/)
* [YGC越来越慢，为什么 – hellojavacases](http://hellojava.info/?p=514)（用String.intern不当造成的StringTable大，从而导致YGC速度慢）

