# [Monitoring Tools] jstat - Monitors Java Virtual Machine (JVM) statistics

[jstat](http://docs.oracle.com/javase/8/docs/technotes/tools/unix/jstat.html) -gcutil (垃圾回收统计概述)、-class (类加载器统计)、-gc (垃圾回收的堆统计) {pid} （监视JVM的统计信息）

参数选项：
```
$ jstat -help
Usage: jstat -help|-options
       jstat -<option> [-t] [-h<lines>] <vmid> [<interval> [<count>]]

Definitions:
  <option>      An option reported by the -options option
  <vmid>        Virtual Machine Identifier. A vmid takes the following form:
                     <lvmid>[@<hostname>[:<port>]]
                Where <lvmid> is the local vm identifier for the target
                Java virtual machine, typically a process id; <hostname> is
                the name of the host running the target Java virtual machine;
                and <port> is the port number for the rmiregistry on the
                target host. See the jvmstat documentation for a more complete
                description of the Virtual Machine Identifier.
  <lines>       Number of samples between header lines.
  <interval>    Sampling interval. The following forms are allowed:
                    <n>["ms"|"s"]
                Where <n> is an integer and the suffix specifies the units as
                milliseconds("ms") or seconds("s"). The default units are "ms".
  <count>       Number of samples to take before terminating.
  -J<flag>      Pass <flag> directly to the runtime system.
```

帮助手册：
```
$ man jstat
```

## GC统计概述 - Summary of garbage collection statistics
```
$ jstat -gcutil -h7 5942 1s
  S0     S1     E      O      M     CCS    YGC     YGCT    FGC    FGCT     GCT
  0.00  20.31  52.61  95.90  97.65  95.11 465509 2511.910 12816 1827.605 4339.515
  0.00  33.33  65.83  84.88  97.65  95.11 465523 2511.990 12817 1827.756 4339.745
```

```
-gcutil option
Summary of garbage collection statistics.
垃圾收集统计摘要。

S0: Survivor space 0 utilization as a percentage of the space's current capacity.
S0: 幸存者区0的使用率（From Space，代数 >= 1）

S1: Survivor space 1 utilization as a percentage of the space's current capacity.
S1: 幸存者区1的使用率（To Space，代数 >= 1）

E: Eden space utilization as a percentage of the space's current capacity.
E: 伊甸园的的使用率（new Object）

PS Young Generation/年轻代：Eden space/伊甸园，Survivor space 0/幸存者区0，Survivor space 1/幸存者区1

O: Old space utilization as a percentage of the space's current capacity.
O: 年老代空间的使用率（代数 >= 15）

PS Old Generation/年老代：Old space

JVM Heap (-Xms -Xmx)：Eden space/伊甸园，Survivor space 0/幸存者区0，Survivor space 1/幸存者区1，Old space/年老代

M: Metaspace utilization as a percentage of the space's current capacity.
M: 元空间的使用率

CCS: Compressed class space utilization as a percentage.
CCS: 压缩的类空间的使用率

YGC: Number of young generation GC events.
YGC: 年轻代GC事件的数量

YGCT: Young generation garbage collection time.
YGCT: 年轻代垃圾收集的时间

FGC: Number of full GC events.
FGC: 完整GC事件的数量

FGCT: Full garbage collection time.
FGCT: 完整垃圾收集的时间

GCT: Total garbage collection time.
GCT: 总的垃圾收集时间

Minor GC/YGC：Eden space/伊甸园
Major GC/FGC：Old space/年老代
```

## GC堆统计 - Garbage-collected heap statistics
```
$ jstat -gc -h7 5942 1s
 S0C    S1C    S0U    S1U      EC       EU        OC         OU       MC     MU    CCSC   CCSU   YGC     YGCT    FGC    FGCT     GCT
1536.0 1536.0 448.0   0.0   15872.0   8370.5   105472.0   104325.9  57600.0 56244.6 6656.0 6330.4 465846 2513.802 12827 1829.190 4342.992
```

## 内存池容量 - Memory pool generation and space capacities
```
$ jstat -gccapacity -h7 5942 1s
 NGCMN    NGCMX     NGC     S0C   S1C       EC      OGCMN      OGCMX       OGC         OC       MCMN     MCMX      MC     CCSMN    CCSMX     CCSC    YGC    FGC
 41984.0 671744.0  18944.0 1536.0 1536.0  15872.0    84992.0  1343488.0   105472.0   105472.0      0.0 1099776.0  57600.0      0.0 1048576.0   6656.0 465873 12828
```

## 新生代统计 - New generation statistics
```
$ jstat -gcnew -h7 5942 1s
 S0C    S1C    S0U    S1U   TT MTT  DSS      EC       EU     YGC     YGCT
2048.0 2048.0 1568.0    0.0  2  15 2048.0  16384.0  13439.0 465776 2513.420
```

## 新生代空间大小统计 - New generation space size statistics
```
$ jstat -gcnewcapacity -h7 5942 1s
  NGCMN      NGCMX       NGC      S0CMX     S0C     S1CMX     S1C       ECMX        EC      YGC   FGC
   41984.0   671744.0    18432.0 223744.0   2048.0 223744.0   2048.0   670720.0    14336.0 465992 12832
```

## 老年代和元数据空间行为统计 - Old generation and metaspace behavior statistics
```
$ jstat -gcold -h7 5942 1s
   MC       MU      CCSC     CCSU       OC          OU       YGC    FGC    FGCT     GCT
 57600.0  56244.6   6656.0   6330.4    105984.0/103MB     95649.4 466002 12832 1829.926 4344.596
```

## 老年代大小统计 - Old generation size statistics
```
$ jstat -gcoldcapacity -h7 5942 1s
   OGCMN       OGCMX        OGC         OC       YGC   FGC    FGCT     GCT
    84992.0   1343488.0    105984.0    105984.0 466014 12832 1829.926 4344.663
```

