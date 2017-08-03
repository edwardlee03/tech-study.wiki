
### top - 系统负载(load average)\任务进程(Tasks)\CPU指标(%Cpu)\内存(Mem)\交换分区(Swap)
* [top(1) - Linux manual page](http://man7.org/linux/man-pages/man1/top.1.html)

1、获取帮助和退出
```shell
help (top -h) 和 quit ('q')
```
2、主屏幕上的元素
```
1) Summary Area; 2) Fields/Columns Header; 3) Task Area. (汇总区域、字段/列头部、任务区域)
```
3、Startup Defaults (启动默认值)
```shell
Global-defaults (全局)
           A - Alt display      Off (full-screen)
         * d - Delay time       1.5 seconds （延迟时间：1.5秒）
         * H - Threads mode     Off (summarize as tasks) （总结模式：任务、线程）
           I - Irix mode        On  (no, 'solaris' smp)
         * p - PID monitoring   Off (show all processes)
         * s - Secure mode      Off (unsecured)
         * B - Bold enable      On  (yes, bold globally) （全局粗体）
Summary-Area-defaults (汇总区域)
           l - Load Avg/Uptime  On  (thus program name) （负载均值）
           t - Task/Cpu states  On  (1+1 lines, see '1') （任务/CPU状态）
           m - Mem/Swap usage   On  (2 lines worth) （内存/交换区使用情况）
           1 - Single Cpu       Off (thus multiple cpus) （多个CPU）
Task-Area-defaults (任务区域)
         * b - Bold hilite      Off (use 'reverse') （粗体高亮条）
         * c - Command line     Off (name, not cmdline)
           i - Idle tasks       On  (show all tasks) （显示所有任务）
           J - Num align right  On  (not left justify)
           j - Str align right  Off (not right justify)
           R - Reverse sort     On  (pids high-to-low)
         * S - Cumulative time  Off (no, dead children)
         * u - User filter      Off (show euid only) （只显示相同的用户）
         * U - User filter      Off (show any uid)
           V - Forest view      On  (show as branches)
         * x - Column hilite    Off (no, sort field) （列高亮条，排序字段）
         * y - Row hilite       On  (yes, running tasks) （行高亮条，运行中的任务）
           z - color/mono       On  (show colors)
```
4、Linux Memory Types (内存类型)
```
物理内存、交换区文件、虚拟内存
```
5、COMMAND-LINE Options (命令行选项)
```shell
-hv|-bcHiOSs -d secs -n max -u|U user -p pid -o fld -w [cols]

-d :Delay-time interval as: -d ss.t (secs.tenths)
-o :Override-sort-field as: -o fieldname
-u :User-filter-mode as: -u number or name
```
6、SUMMARY Display (汇总显示)
```
2a. UPTIME and LOAD Averages (负载均衡)
    system load avg over the last 1, 5 and 15 minutes
2b. TASK and CPU States (任务和CPU状态)
    running; sleeping; stopped; zombie (线程状态：运行中；休眠；停止；僵尸)
    us; sy; ni; id; wa; hi; si; st 
    (user; system; nice; idle; IO-wait; hardware interrupts; software interrupts; time stolen)
2c. MEMORY Usage (内存使用情况)
    total, free, used and buff/cache (总内存、已使用内存、空闲内存、缓冲区/高速缓存)
```
7、FIELDS/Columns (字段/列)

#### 使用示例
1、每隔3秒刷新\属于appweb用户的任务\按字段降序排序
```shell
$ top -d 3 -u appweb -o %CPU
$ top -d 3 -u appweb -o +%MEM
$ top -d 3 -u appweb -o RES
$ top -d 3 -u appweb -o TIME+
$ jps -lmv
$ top -d 3 -o %CPU -p 397

# 原生配置
top - 23:41:48 up 395 days,  6:26,  1 user,  load average: 0.46, 0.42, 0.41
Tasks: 1659 total,   1 running, 1656 sleeping,   0 stopped,   2 zombie
%Cpu(s):  1.0 us,  1.5 sy,  0.0 ni, 97.5 id,  0.0 wa,  0.0 hi,  0.0 si,  0.0 st
KiB Mem:  65928188 total, 34067928 used, 31860260 free,   456540 buffers
KiB Swap:  7999484 total,    41492 used,  7957992 free.  1747168 cached Mem

  PID USER      PR  NI    VIRT    RES    SHR S  %CPU %MEM     TIME+ COMMAND
31600 appweb    20   0 30.420g 1.441g  13828 S   0.0  2.3  65:38.01 java
31067 appweb    20   0 1392520  88340  54480 S   6.0  0.1  52:33.10 chrome

# 'E'\'e'\字段管理(PPID/nTH/USED)
top - 23:41:22 up 395 days,  6:26,  1 user,  load average: 0.50, 0.42, 0.42
Tasks: 1658 total,   1 running, 1655 sleeping,   0 stopped,   2 zombie
%Cpu(s):  1.1 us,  0.6 sy,  0.0 ni, 98.3 id,  0.0 wa,  0.0 hi,  0.0 si,  0.0 st
GiB Mem:    62.874 total,   32.493 used,   30.381 free,    0.435 buffers
GiB Swap:    7.629 total,    0.040 used,    7.589 free.    1.666 cached Mem

  PID  PPID USER      PR  NI    VIRT    RES    SHR S  %CPU %MEM     TIME+ COMMAND     PPID  nTH   USED
31600     1 appweb    20   0 30.420g 1.442g  13.5m S   1.8  2.3  65:37.60 java       48138  782 1.442g
31067 31062 appweb    20   0 1359.9m  86.3m  53.2m S   4.6  0.1  52:31.86 chrome     48138   31  86.3m
48953 48948 appweb    20   0 1360.1m  87.3m  53.2m S   5.5  0.1  47:18.30 chrome     48138   31  87.3m
```

#### 交互式命令
1、'H'：线程模式（结合"-p pid"选项）
```
Threads: 7872 total,   1 running, 7862 sleeping,   0 stopped,   9 zombie
```
2、'E'：改变“汇总展示Mem和Swap”的内存默认单位（KiB）
```
GiB Mem:    62.874 total,   26.876 used,   35.998 free,    0.411 buffers
GiB Swap:    7.629 total,    0.040 used,    7.589 free.    1.382 cached Mem
```
3、'e'：改变“字段/列VIRT、RES和SHR”的内存默认单位（KiB）
```shell
  PID  PPID USER      PR  NI    VIRT    RES    SHR S  %CPU %MEM     TIME+ COMMAND     PPID  nTH   USED
31600     1 appweb    20   0 30.420g 1.442g  13.5m S   1.8  2.3  65:37.60 java       48138  782 1.442g
31067 31062 appweb    20   0 1359.9m  86.3m  53.2m S   4.6  0.1  52:31.86 chrome     48138   31  86.3m
```
4、'x+y'：列、行高亮条(加粗)

5、'f'/'F'：字段显示管理
```shell
Fields Management for window 1:Def, whose current sort field (当前排序字段) is %CPU
   Navigate (导航) with Up/Dn, Right selects for move (选择移动) then <Enter> or Left commits,
   'd' or <Space> toggles display (切换显示), 's' sets sort (设置排序).  Use 'q' or <Esc> to end (结束)!

* PID     = Process Id             TPGID   = Tty Process Grp Id     nsMNT   = MNT namespace Inode
* USER    = Effective User Name    SID     = Session Id             nsNET   = NET namespace Inode
* PR      = Priority             * nTH     = Number of Threads      nsPID   = PID namespace Inode
* NI      = Nice Value             P       = Last Used Cpu (SMP)    nsUSER  = USER namespace Inode
* VIRT    = Virtual Image (KiB)    TIME    = CPU Time               nsUTS   = UTS namespace Inode
* RES     = Resident Size (KiB)    SWAP    = Swapped Size (KiB)
* SHR     = Shared Memory (KiB)    CODE    = Code Size (KiB)
* S       = Process Status         DATA    = Data+Stack (KiB)
* %CPU    = CPU Usage              nMaj    = Major Page Faults
* %MEM    = Memory Usage (RES)     nMin    = Minor Page Faults
* TIME+   = CPU Time, hundredths   nDRT    = Dirty Pages Count
* COMMAND = Command Name/Line      WCHAN   = Sleeping in Function
* PPID    = Parent Process pid     Flags   = Task Flags <sched.h>
  UID     = Effective User Id      CGROUPS = Control Groups
  RUID    = Real User Id           SUPGIDS = Supp Groups IDs
  RUSER   = Real User Name         SUPGRPS = Supp Groups Names
  SUID    = Saved User Id          TGID    = Thread Group Id
  SUSER   = Saved User Name        ENVIRON = Environment vars
  GID     = Group Id               vMj     = Major Faults delta
  GROUP   = Group Name             vMn     = Minor Faults delta
  PGRP    = Process Group Id     * USED    = Res+Swap Size (KiB)
  TTY     = Controlling Tty        nsIPC   = IPC namespace Inode
```
6、'd'/'s'：改变延迟时间
```
Change delay from 1.0 to 3 (enter/回车)
```

### 其它
```
# 操作系统内核信息
uname －a

# 操作系统版本信息
cat /proc/version

# CPU相关信息（包括型号、主频、内核信息等）
cat /proc/cpuinfo
```
