# Day 05 - 2026-12-11

## 上午 · Linux 启动与执行模型

- [x] P0 梳理 kernel_init → kernel_init_freeable → run_init_process 的执行流程，理解 PID 1 如何进入用户态。
- [x] P0 在 QEMU 中通过 ps 和 /proc 观察 PID 1、PID 2、普通进程及内核线程。
- [x] P0 理解 task_struct 的基本职责，以及 Linux 如何统一描述进程和线程。
- [x] P0 建立调度器的初步认知：调度对象、运行队列、任务状态、CPU 选择。
- [x] P0 通过 taskset 和 /proc/<pid>/status 实验，观察 CPU 亲和性及其对任务运行位置的限制。
- [ ] P1 了解 nice、chrt、sched_setaffinity 等用户态调度控制接口。
- [ ] P1 使用 ftrace 的 sched_switch 事件观察实际任务切换。

## 下午 · SOEM ESC 自动化测试工程

- [x] P0 建立 SOEM 工程，确定源码版本、编译方式并验证基本通信。
- [x] P0 设计 CLI 命令格式，明确网卡选择、从站选择及参数传递方式。
- [ ] P0 确定模块边界：CLI、ESC 公共接口、测试执行器、功能测试模块。
- [x] P0 实现 scan 和寄存器读取命令，验证 CLI 到 SOEM 的完整调用链。
- [x] P0 实现最小测试用例注册、执行、断言及 PASS/FAIL 输出机制。
- [x] P0 运行一个真实 ESC 测试用例，验证测试框架的最小闭环。
- [ ] P1 预留 setup/teardown 接口，考虑测试用例之间的状态隔离。
- [ ] P1 实现寄存器写入、状态查询等辅助调试命令。

## 下班前 · 技术复盘

- [x] P0 用自己的语言解释 Linux 如何从启动阶段进入多任务运行阶段。
- [ ] P0 检查 SOEM 工程模块之间的依赖关系，记录尚未确定的设计问题。
- [x] P0 更新 Daily_logs/day5.md，记录实际进展、实验现象和个人理解。
- [x] P1 整理 Parking Lot 待研究问题池。

## 实验与证据
观察 PID
###1.在start_kernel查看PID0
断点：
(gdb) hbreak *start_kernel
查看当前线程的进程号：
(gdb) p ((struct task_struct *)$tp)->pid
$5 = 0
(gdb) p ((struct task_struct *)$tp)->tgid
$6 = 0
实际也就是init_task的进程号
(gdb) p init_task.pid
$3 = 0
(gdb) p init_task.tgid
$4 = 0
tp也指向PID0，也就是init_task
(gdb) p/x $tp
$1 = 0xffffffff80e0bdc0
(gdb)  p &init_task
$2 = (struct task_struct *) 0xffffffff80e0bdc0 <init_task>

display当前pid：
display ((struct task_struct *)$tp)->tgid


## 我的理解
1.什么是进程和线程？
进程是一个运行的程序实例，有自己的地址空间、打开的文件等资源。比如如果一个程序启动两次，就会有两个进程。
线程是**进程内的一个执行流**，是操作系统调度的基本单位，有自己的栈、寄存器和程序计数器。
可以理解为进程是一个程序，线程是程序内创建的task。
2. Linux 如何从启动阶段进入多任务运行阶段?
对于RISCV架构，系统上电经过BOOTROM、OPENSBI、UBOOT之后，跳转到第一条汇编指令_start处，这是一条跳转指令，跳转到_start_kernel,经过初始化、配置早期页表、开MMU等工作之后，跳转到Linux内核C函数入口start_kernel.此时还没有开启多线程，是PID0在工作，经过相当多的内核组件初始化，在start_kernel的结尾，rest_init,创建了线程PID1和PID2，其中PID1完成剩下的内核初始化工作后转变为用户态进程init,PID2则与所有的内核进程创建置有关。PID0进入idle模式，执行rest_init让linux系统进入多任务阶段。
PID1中释放多核，此前只有主核工作。
3. satp中PPN指向一个**根页表的起始地址**，一个根页表空间4KB，包含512个页表项；而一个页表项8字节，可以指向4KB空间。

## Parking Lot
1.用GDB查看 PID1/2的生成
2.用ftrace追踪start_kernel的后半部分
**3.在buildroot中配置CONFIG_TASKSET，并测试该功能。**
#上午
##1.梳理PID1进程
kernel_init位于linux->source->main.c line1446
功能：PID1的入口函数，负责内核态的收尾，最终变成用户态进程/init
流程：
1. wait_for_completion阻塞等待PID2就绪
2. kernel_init_freeable完成内核剩余初始化：
	拉起工作队列workqueue与早期回调initcall
	唤醒全部从核smp_init并开启多核调度sched_init_smp
	初始化驱动模型do_basic_setup() →driver_init() + do_initcalls()
	挂载根文件系统initramfs开启终端console
3. 释放一次性开机内存，进入运行态
4. 通过 run_init_process->kernel_execve 变身为用户态 1 号进程
变成用户态之后：执行buildroot脚本拉起登陆shell,开机流程结束。
##2.观察 PID 1、PID 2、普通进程及内核线程
###2.1 ps查看进程
指令：ps
PID1：init 用户态
PID2：·「kthreadd」内核线程
其它内核线程：名字带方括号
用户态线程：名字没有方括号
```bash
    1 root     init
    2 root     [kthreadd]
    3 root     [pool_workqueue_]
    4 root     [kworker/R-rcu_g]
    5 root     [kworker/R-rcu_p]
    6 root     [kworker/R-slub_]
    7 root     [kworker/R-netns]
    …………
    144 root     -bash
    146 root     ps

```
###2. /proc查看

```bash
# cat /proc/1/status
Name:	init
Umask:	0022
State:	S (sleeping)
Tgid:	1
Ngid:	0
Pid:	1
PPid:	0
TracerPid:	0
Uid:	0	0	0	0
………………
Speculation_Store_Bypass:	unknown
SpeculationIndirectBranch:	unsupported
Cpus_allowed:	ff
Cpus_allowed_list:	0-7
voluntary_ctxt_switches:	5941
nonvoluntary_ctxt_switches:	3
```
条目太多，可以用grep抓住感兴趣的内容
name:进程或线程的短名称
state:当前调度状态
pid:当前任务编号
ppid:父进程号（Parent PID）
kthread:是否为内核线程
vmsize:用户态虚拟内存总大小（kB）

```bash

#  grep -E '^(Name|State|Pid|PPid|Kthread|VmSize):' /proc/1/status /proc/2/status
Name:	init
State:	S (sleeping)
Pid:	1
PPid:	0
Kthread:	0
VmSize:	    2636 kB
Name:	kthreadd
State:	S (sleeping)
Pid:	2
PPid:	0
Kthread:	1
```
###2.2 /proc查看
##3.了解tast_struct & Linux对进程和线程的统一管理
结构体定义位于：
linux/include/linux/sched.h:746
精简版：
linux/tools/perf/util/bpf_skil/vmlinux/vmlinux.h line92
```c
struct task_struct {
	unsigned int	      flags;//进程标志位
	struct mm_struct      *mm;//指向用户态虚拟内存描述符
	pid_t		      pid;//线程编号（是线程！）
	pid_t		      tgid;//thread group id,进程编号（通过getpid()返回）
	char		      comm[16];//进程短名称，最多15字符
	struct sighand_struct *sighand;//信号处理标
	struct css_set	      *cgroups;//所属cgroup控制组集合
} __attribute__((preserve_access_index));

```
struct task_struct**就是Linux的进程控制块（PCB）**
内核里的每一个普通进程、用户线程、内核线程，在内存里都对应唯一一个 task_struct 实例
也就是说，内核给每一个可调度的执行流（不管是单线程进程or多线程进程里的某一个线程）都分配一个独立的task_sturct，标号为pid.
调度器也通过task_struct来管理，而不分进程/线程。
但是调度器切换的开销有区分：
• 进程 A 切到进程 B：mm不相等 → 必须改写 satp  + 切换寄存器现场与 tp；
• 线程 1 切到线程 2：mm指向同一块 mm_struct→不用改写 satp，只切内核栈、寄存器现场和tp
**tp指向当前线程的task_struct**
##4.调度器
作用类似RTOS中的调度器，在不同线程之间进行切换，一般是毫秒级。
**根据task_struct进行调度！**
###4.1每个任务有三种状态：
1.运行态Running：正在某个 CPU 核心上干活
2.就绪态Runnable：万事俱备，正在排队等 CPU 叫号
3.睡眠/阻塞态Sleeping：暂时没活干（比如在等串口输入、等网卡数据、或者调用sleep()
###4.2什么时候进行调度？
1.任务主动让出
2.时间到了/出现更高优先级的任务，任务被打断
###4.3调度策略：
优先级从高到低：
Deadline:有明确截止时间，最紧急。
RT（FIFO/RR）：实时任务（电机、音频等），优先级1-99，优先级高于普通任务
CFS/EEVDF：公平调度，策略是尽量让每个任务占用CPU的时间相同。
Idle：没任务就wfi,比如PID0
###4.4切换任务时做了什么？
1. 保存现场：把 当前任务A的寄存器、栈指针 sp、行 pc 存进任务 A的 task_struct。
2. 恢复现场：从任务 B 的 task_struct 里把寄存器还原回来，并把 tp寄存器指向任务 B 的 task_struct。
3. 切换地址空间：（如果换了进程）：修改 MMU 的 satp 寄存器，换上任务 B 的页表。
  
##4.taskset和CPU亲和性
taskset 是 Linux 下的命令行工具，用来查看或设置进程的“CPU 亲和性（CPU Affinity）
	强行规定某个进程只能跑在指定的哪几颗CPU核上。
用途：减少任务跨核迁移带来的cache失效、给实时/关键人物独占核心、把程序固定在某个核上观察。
常见用法：
```bash
    taskset -cp <PID>           # 查看 <PID> 当前允许跑在哪些核上（例如 0-7）
    taskset -c 2 ./app          # 启动 app，并把它绑死在 2 号核上运行
    taskset -cp 0,1 <PID>       # 把正在运行的 <PID> 限制在 0 号和 1 号核上


```
目前的buildroot还没有开启CONFIG_TASKSET选项，需要重新配置后才可以使用该指令。
可以通过/proc查看梆核范围：
```bash
# grep Cpus_allowed /proc/1/status
Cpus_allowed:	ff
Cpus_allowed_list:	0-7
```
#下午
##1.SOEM基本信息
SOEM版本V2.0.1，编译方式CMake3.27.9，交叉编译工具链aarch64-none-linux-gnu-gcc 10.3.1
其他详细信息见文档SOEM_RK3568_BUILD_AND_TEST_GUIDE.md
基本通信已由codex跑通验证。
已实现esc open/scan/close功能，并进行最小系统测试
```bash
root@lubancat:~# /tmp/ec_bench 
ec_bench> esc open eth0
ESC session opened on eth0
ec_bench> esc scan -v
ports=2
fmmus=8
sync_managers=8
ram=8 Kbyte dc=yes
dc_bits=64
pdi=0x05 (SPI slave)
ec_bench> 
```
当实际与输入预期不符，会报错
```bash
ec_bench> esc scan -e 54
iface=eth0 slaves=1 wkc=1
pos=1 type=0x11 al=INIT al_status=0x0001 al_code=0x0000
FAIL esc scan iface=eth0 expected=54 actual=1

```

