Day 08 · Linux 上下文切换实验
子目标一：捕获一次真实的任务切换（30 min）
研究问题：当前 CPU 正准备从哪个任务切换到哪个任务？
- [x] 在 __switch_to 汇编入口设置断点。
- [x] 确认当前 CPU/hart。
- [x] 获取 prev 和 next 的 task_struct 地址。
- [x] 查看两个任务的 pid、tgid、comm。
- [x] 验证此时 tp 是否仍然指向 prev。
验收标准： 能够明确指出一次任务切换的双方，并解释 a0、a1 和 tp 的关系。
子目标二：观察寄存器现场的保存与恢复（60 min）
研究问题：CPU 如何暂停任务 A，并恢复任务 B 的执行？
- [x] 阅读 struct thread_struct 的定义。
- [x] 查看 prev->thread 与 next->thread。
- [x] 使用 si 单步执行保存寄存器的汇编。
- [x] 验证 ra、sp、s0 等寄存器保存的位置。
- [x] 单步观察新任务寄存器的恢复。
- [x] 观察 mv tp, a1 和 ret 的执行结果。
disassemble __switch_to

p/x $prev->thread
p/x $next->thread

display/i $pc
display/x $tp
display/x $sp
display/x $ra

si

验收标准： 能够解释为什么 CPU 执行一条 ret，就可以进入另一个任务的执行流程。
子目标三：理解 mm 与 active_mm（45 min）
研究问题：为什么内核线程没有自己的用户地址空间，却仍然能够访问内存？
- [x] 阅读 task_struct 中 mm 和 active_mm 的定义。
- [ ] 阅读 context_switch() 中 if (!next->mm) 的两个分支。
- [ ] 理解 enter_lazy_tlb() 的基本作用。
- [x] 理解内核线程借用地址空间的机制。
- [ ] 通过 GDB 观察用户线程与内核线程的区别。
p/x $prev->mm
p/x $prev->active_mm

p/x $next->mm
p/x $next->active_mm

p/x $satp

注意，active_mm 在切换过程中可能已经发生变化，需要结合断点位置解释结果。

尝试填写：
任务类型	mm	active_mm
普通用户进程		
同一进程的两个线程		
普通内核线程		
idle 线程		
验收标准： 能够解释用户线程与内核线程在地址空间管理上的区别。
子目标四：区分任务切换与地址空间切换（45 min）
研究问题：每一次任务切换都需要修改 satp 吗？
- [ ] 定位 switch_mm_irqs_off() 的实际实现。
- [ ] 追踪 RISC-V 的 switch_mm()。
- [ ] 找到实际写入 satp 的代码。
- [ ] 对比切换双方的 mm、active_mm。
- [ ] 在地址空间切换前后观察 satp。
- [ ] 尝试解释不同任务组合下的行为。


特别注意： 仅在 __switch_to 入口和出口观察 satp，可能错过真正的页表切换过程。

建议完成下面这张表，允许部分结果来自源码分析，但要与实测结果区分。
切换场景	任务切换	地址空间切换	satp 是否改写	证据来源
同一进程的两个线程				
不同地址空间的用户进程				
用户线程 → 内核线程				
内核线程 → 内核线程				
内核线程 → 用户线程				
验收标准： 能够回答 Day 06 遗留的问题：
swapper/4 → kworker/4:1 → swapper/4

这期间发生了几次上下文切换？几次用户地址空间切换？是否需要改写 satp？
最终复盘（15 min）
尝试脱离源码，用自己的语言回答五个问题。
1. Linux 将一个暂停执行的任务保存在哪里？
2. 为什么 __switch_to 不需要保存全部通用寄存器？
3. 为什么恢复 sp 和 ra 就能回到另一个任务之前的执行位置？
4. 为什么内核线程的 mm 可以为 NULL？
5. 任务切换与地址空间切换有什么区别？
时间及优先级
子目标	预计时间	优先级
捕获任务切换	30 min	P0
寄存器保存与恢复	60 min	P0
mm 与 active_mm	45 min	P0
地址空间切换实验	45 min	P1
个人复盘	15 min	P0

#下午 
##1.1 __switch_to 汇编入口设置断点
gdb指令： hbreak __switch_to
针对某个线程：hbreak __switch_to if ((struct task_struct *)$a1)->pid == 160
**进入__switch_to时**，$a0是prev,$a1是next,指向结构体都是strcut task_struct
查看prev和next
```gdb

    p ((struct task_struct *)$a0)->comm
    p ((struct task_struct *)$a0)->pid
    p ((struct task_struct *)$a1)->comm
    p ((struct task_struct *)$a1)->pid

```
si调试时查看reg
```gdb
    display/5i $pc
    display/x $sp
    display/x $ra
    display/x $tp
```
其他gdb指令：
```gbd
info threads
info registers a0 a1 tp sp ra

set $prev = (struct task_struct *)$a0
set $next = (struct task_struct *)$a1

p $prev->pid
p $prev->comm
p $next->pid
p $next->comm

p/x $tp
p/x $prev
p/x $next
```
##1.2 确认当前 CPU/hart
指令：**info threads**
带*的为当前运行核，现在是harts[5]
```gdb

(gdb) info threads
  Id   Target Id                                                Frame 
……
  5    Thread 2.5 (nuclei-ux900fd-riscv-cpu harts[4] [halted ]) 0x000000008000bc6a in ?? ()
* 6    Thread 2.6 (nuclei-ux900fd-riscv-cpu harts[5] [running]) __switch_to ()
    at /home/k/SOC_SDK/nuclei-linux-sdk/linux/arch/riscv/kernel/entry.S:242
  7    Thread 2.7 (nuclei-ux900fd-riscv-cpu harts[6] [halted ]) 0x000000008000bc6a in ?? ()
  8    Thread 2.8 (nuclei-ux900fd-riscv-cpu harts[7] [halted ]) 0x000000008000bc6a in ?? ()
```
###1.3 查看prev和next的地址
在__switch_to中查看$a0 $a1即可。
```gdb
(gdb) p/x $a0
$2 = 0xffffffff80e0bdc0
(gdb) p/x $a1
$3 = 0xff60000001570000
```
分析一下，这两个地址都在内核区域，$2是内核镜像数据段，$3是Sv57的动态分配的内存，可能指向动态创建的新任务。
```gdb
(gdb) p ((struct task_struct *)$a0)->pid
$4 = 0
(gdb) p ((struct task_struct *)$a1)->pid
$5 = 1
```
prev和next分别是PID0和PID1.这是第一次**Linux内核第一次触发上下文切换**
###1.4 查看两个任务的 pid、tgid、comm
pid已查看，tgid：
```gdb
(gdb) p ((struct task_struct *)$a0)->tgid
$8 = 0
(gdb) p ((struct task_struct *)$a1)->tgid
$9 = 1
```
comm：PID1刚出生是继承父进程的名字，启动用户态之后才变为init
```gdb
(gdb) p ((struct task_struct *)$a0)->comm
$6 = "swapper/0\000\000\000\000\000\000"
(gdb) p ((struct task_struct *)$a1)->comm
$7 = "swapper/0\000\000\000\000\000\000"
```
###1.5 tp是否仍然指向prev？
在__switch_to入口：tp指向a0
```gdb
(gdb) p/x $tp
$10 = 0xffffffff80e0bdc0
```
si前进，直到：
```gdb
(gdb) si
275		move tp, a1
1: /x $tp = 0xffffffff80e0bdc0
(gdb) si
276		ret
1: /x $tp = 0xff60000001570000
```
此刻tp完成从PID0到PID1的切换。

###总结：
 明确指出一次任务切换的双方，并解释 a0、a1 和 tp 的关系：
 在__switch_to，a0指向prev,a1指向next,也就是切换的双方。
 tp先指向a0,在执行汇编 move tp,a1后，tp重新指向a1.
 
##2.寄存器的现场保存/恢复
###2.1  struct thread_struct的定义
thread_sturct位于/linux/arch/riscv/include/asm/processer.h  line:53
作用：存放内核态任务上下文
```c
/* CPU-specific state of a task */
struct thread_struct {
	/* Callee-saved registers */
	unsigned long ra;	//返回地址，指向调用结束后要返回的地址，也就是ret后要去的地址
	unsigned long sp;	/* Kernel mode stack */
	unsigned long s[12];	/* s[0]: frame pointer *///s0-s11
	struct __riscv_d_ext_state fstate;
	unsigned long bad_cause;
	unsigned long vstate_ctrl;
	struct __riscv_v_ext_state vstate;
};
```
###2.2 prev->thread和next->thread
thread是task_sturct中的thread_struct结构成员，包含关系如下：
```c
struct task_struct{
	…………
	/* CPU-specific state of this task: */
	struct thread_struct		thread;
	…………
	}
```
在__switch_to中查看thread：
```gdb
(gdb) p/x ((struct task_struct *)$a1)->thread
$3 = {ra = 0xffffffff80562018, sp = 0xff20000000043ee0, s = {0xffffffff80559f08, 
    0x0 <repeats 11 times>}, fstate = {f = {0x0 <repeats 32 times>}, fcsr = 0x0}, 
  bad_cause = 0x0, vstate_ctrl = 0x0, vstate = {vstart = 0x0, vl = 0x0, vtype = 0x0, 
    vcsr = 0x0, vlenb = 0x0, datap = 0x0}}
(gdb) p/x ((struct task_struct *)$a0)->thread
$4 = {ra = 0x0, sp = 0xffffffff80e04000, s = {0x0 <repeats 12 times>}, fstate = {f = {
      0x0 <repeats 32 times>}, fcsr = 0x0}, bad_cause = 0x0, vstate_ctrl = 0x0, vstate = {
    vstart = 0x0, vl = 0x0, vtype = 0x0, vcsr = 0x0, vlenb = 0x0, datap = 0x0}}
(gdb) 

```
###2.3 si 单步执行保存寄存器的汇编
已经保存到__switch_to_log中
观测对象	进入函数	保存完成	恢复完成		ret 之后
pc	0xffffffff80562032 0xffffffff8056206c 0xffffffff805620a0 0xffffffff80562018
tp	0xffffffff80e0bdc0 0xffffffff80e0bdc0 0xffffffff80e0bdc0 0xff60000001570000		
sp	0xffffffff80e03a90 0xffffffff80e03a90 0xff20000000043ee0 0xff20000000043ee0	
ra	0xffffffff8055ad78 0xffffffff8055ad78 0xffffffff80562018 0xffffffff80562018		
s0	0xffffffff80e03b20 0xffffffff80e03b20 0xffffffff80559f08 0xffffffff80559f08
###2.4 ra、sp、s0的地址
可以对ra的地址进行反查：
```gdb
(gdb) info symbol 0xffffffff80562018
ret_from_fork in section .text
```
**ret_from_fork**是所有内核新任务的统一返回点，并且只执行一次。
这个汇编入口就在entry.S中__switch_to的上面。
s0存放栈帧指针fp，也就是栈中每次函数调用产生的栈帧。
**但是s0在这里不是fp,而是指向新任务需要执行的任务kernel_init**
s0和sp反查：
```gdb
(gdb) info symbol 0xffffffff80559f08
kernel_init in section .text
(gdb) info symbol 0xff20000000043ee0
No symbol matches 0xff20000000043ee0.
```
###2.5 单步观察新任务寄存器的恢复
见日志__switch_to_log.
通过执行一下汇编语句，恢复新任务的寄存器：
```asm
REG_L ra,  TASK_THREAD_RA_RA(a4)
```
###2.6 观察 mv tp, a1 和 ret 的执行结果
执行mv tp, a1后，tp变化，指向新任务的task_struct。
执行ret后，pc变化，值为ra,跳转到ra指向的程序。
###总结：为什么 CPU 执行一条 ret，就可以进入另一个任务的执行流程？
执行ret后，pc跳转到ra指向的地址，并且在此前已经通过_switch_to保存/写入上下文，新任务可以正常执行。

##3. mm 与 active_mm
###3.1 task_struct 中 的成员mm 和 active_mm 

```c
struct task_struct{
	……
	struct mm_struct		*mm;
	struct mm_struct		*active_mm;
```
**mm_struct**是内存描述符，描述一个进程的用户态虚拟地址空间。（代码段、数据段、堆栈、**该进程的根页表pgd**）
（根页表也就是写进satp中根页表物理号PPN指向的那个）
对于用户态进程： mm永远等于active_mm,指向该进程的mm_struct.
对于内核态进程：mm为空。（内核态没有用户空间）
	       active_mm和上一次 “用户任务切换至内核任务” 中的用户任务一致,也就是所谓“借用”
具体分析见3.2
###3.2 核线程借用地址空间的机制
首先回顾知识点：
1.每个进程的根页表占用4KB空间，内核的主根页表只有一个，也占用4KB空间。（但是多级页表机制让它管辖的空间超级大）
2.在一个根页表的4KB空间中，前一半是用户空间，后一半和内核的主根页表一致。（创建进程时，拷贝自init_mm.pgd）
如下图：
       进程 A 的根页表 (4KB, 512 项)               内核主根页表 init_mm.pgd (4KB, 512 项)
      ┌─────────────────────────────┐            ┌─────────────────────────────┐
      │ PTE[0] ~ PTE[255]           │            │ PTE[0] ~ PTE[255]           │
      │ 用户空间（进程 A 独有）       │            │ 全 0（内核没有用户空间）     │
      ├─────────────────────────────┤            ├─────────────────────────────┤
      │ PTE[256] ~ PTE[511]         │ ═完全相同═  │ PTE[256] ~ PTE[511]         │
      │ 内核空间（拷贝自 init_mm）   │            │ 内核空间                     │
      └──────────────┬──────────────┘            └──────────────┬──────────────┘
                     │                                          │
                     └────────────► 同一套内核下级页表 ◄─────────┘
                                (内核代码段 / 线性映射区 / vmalloc / 外设)
3.当一个用户态进程向内核线程切换时，由于它的根页表的后半部分就是内核根页表，所以**不用切换satp**
**注意**一个进程需要有自己独立的虚拟地址空间（mm != NULL）,所以没有内核进程这个说法。
**注意2**虽然根页表的后半部分指向内核内存，但是用户态进程运行在U-mode,是无法访问高半区内核地址的。
4.内核线程只运行在S-mode.并且只访问高半区虚拟地址。
5.如果内核线程切换回原先的用户进程，由于satp就是原先用户进程的，也不需要切换。只有切换到另一个用户进程且根页表不一样，才要切换satp.


