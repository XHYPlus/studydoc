Day 04 - 2026-12-10

上午 · Linux 启动与初始化
- [x] P0 梳理 start_kernel() 的主要初始化阶段，不要求逐行阅读
- [x] P0 理解内存管理、调度器、中断系统、驱动模型分别在启动阶段承担什么职责(完成50%)
- [x] P0 研究 rest_init() 的主要流程及其调用关系
- [x] P0 理解 PID 0、PID 1、PID 2 的创建及各自职责
- [ ] P0 理解 kernel_init 如何最终启动用户态 init
- [ ] P1 使用 GDB 在 start_kernel()、rest_init() 设置断点，观察实际执行顺序
- [ ] P1 绘制从 _start 到第一个用户态进程启动的流程图

下午 · IgH EtherCAT
- [ ] P0 定位 Datagram 的创建和初始化位置
- [ ] P0 追踪 datagram_queue 的入队、遍历和移除过程
- [ ] P0 梳理 QUEUED、SENT、RECEIVED、TIMED_OUT 等状态的转换
- [ ] P0 理解发送后的 Datagram 如何等待响应，以及 Index 如何参与匹配
- [ ] P1 绘制 Datagram 生命周期图，不必深入具体网卡驱动

下班前 · 技术复盘
- [ ] P0 记录 Linux 启动过程中各子系统初始化的依赖关系
- [ ] P0 记录 Datagram 生命周期中尚未理解的环节
- [ ] P0 更新 Daily_logs，记录实验现象、源码位置和个人结论
- [ ] P1 整理今天发现的值得后续研究的内核问题

# 上午 Linux启动与初始化

## 1.start_kernel() 的主要初始化阶段
###1.1 中断处理
屏蔽、挂起中断
```asm
	/* Mask all interrupts */
	csrw CSR_IE, zero
	csrw CSR_IP, zero

```
###1.2 兼容无OpenSBI的M-mode处理
为了兼容没有OpenSBI（常驻M-mode，初始化PMP等设置，结束后mret降权跳转到下一级，并且等待ecall调用）
的情况：
注意：	1.fence.i ：同步指令缓存
	2.csrr a0, CSR_MHARTID 把CPU的hartID放进a0
```asm
#ifdef CONFIG_RISCV_M_MODE
	/* flush the instruction cache */
	fence.i

	/* Reset all registers except ra, a0, a1 */
	call reset_regs

	/*
	 * Setup a PMP to permit access to all of memory.  Some machines may
	 * not implement PMPs, so we set up a quick trap handler to just skip
	 * touching the PMPs on any trap.
	 */
	la a0, pmp_done
	csrw CSR_TVEC, a0

	li a0, -1
	csrw CSR_PMPADDR0, a0
	li a0, (PMP_A_NAPOT | PMP_R | PMP_W | PMP_X)
	csrw CSR_PMPCFG0, a0
.align 2
pmp_done:

	/*
	 * The hartid in a0 is expected later on, and we have no firmware
	 * to hand it to us.
	 */
	csrr a0, CSR_MHARTID
#endif /* CONFIG_RISCV_M_MODE */

```
###1.3 gp指针处理

gp,RISCV的通用寄存器X3的别名，即global pointer（全局指针） 
用途：编译期指定gp指向固定区域的中心地址，加速访问全局/静态变量。
	只要全局变量距离gp在2KB内，通过类似ld a0, -100(gp)的指令快速访问。
	__global_pointer通过链接脚本计算得到。
```asm
	/* Load the global pointer */
.option push
.option norelax
	la gp, __global_pointer$
.option pop

	/*
	 * Disable FPU & VECTOR to detect illegal usage of
	 * floating point or vector in kernel space
	 */
	li t0, SR_FS_VS
	csrc CSR_STATUS, t0

```
###1.4 FPU & Vector
SR_FS：Floating-point Status,浮点单元FPU
SR_VS:向量扩展单元 Vector

```asm
/*
	 * Disable FPU & VECTOR to detect illegal usage of
	 * floating point or vector in kernel space
	 */
	li t0, SR_FS_VS
	csrc CSR_STATUS, t0

```
老式多核系统启动方式，多个cpu抢主核，最快的作为主核，其余自旋等待（spin-wait）
由于OpenSBI，目前已经不使用这种方式。
```asm
#ifdef CONFIG_RISCV_BOOT_SPINWAIT
	li t0, CONFIG_NR_CPUS
	blt a0, t0, .Lgood_cores
	tail .Lsecondary_park
.Lgood_cores:

	/* The lottery system is only required for spinwait booting method */
#ifndef CONFIG_XIP_KERNEL
	/* Pick one hart to run the main boot sequence */
	la a3, hart_lottery
	li a2, 1
	amoadd.w a3, a2, (a3)
	bnez a3, .Lsecondary_start

#else
	/* hart_lottery in flash contains a magic number */
	la a3, hart_lottery
	mv a2, a3
	XIP_FIXUP_OFFSET a2
	XIP_FIXUP_FLASH_OFFSET a3
	lw t1, (a3)
	amoswap.w t0, t1, (a2)
	/* first time here if hart_lottery in RAM is not set */
	beq t0, t1, .Lsecondary_start

#endif /* CONFIG_XIP */
#endif /* CONFIG_RISCV_BOOT_SPINWAIT */
```
###1.5 清零bss段
Image为了节省体积，不包含bss段。这里清除物理内存中可能存在的脏数据。
```asm
#ifndef CONFIG_XIP_KERNEL
	/* Clear BSS for flat non-ELF images */
	la a3, __bss_start
	la a4, __bss_stop
	ble a4, a3, clear_bss_done
clear_bss:
	REG_S zero, (a3)
	add a3, a3, RISCV_SZPTR
	blt a3, a4, clear_bss
clear_bss_done:
#endif
	la a2, boot_cpu_hartid
	XIP_FIXUP_OFFSET a2
	REG_S a0, (a2)

```
###1.6 初始化页表
核心是调用C函数setup_vm。
准备工作：1.设置tp、sp
	2.mov a0,a1 setup_vm需要设备树地址，按调用约定存放在a0。
	3.stvec 指向.Lsecondary_park。此时正式的handle_exception依赖虚拟地址，无法使用。在setup_vm()发生异常时，停在wfi防止跑飞。
	
tp是RISCV通用寄存器x4，即线程指针Thread Pointer
在linux内核中，tp指向当前正在执行的任务（struct task_struct *）的地址。
```asm
/* Initialize page tables and relocate to virtual addresses */
	la tp, init_task
	la sp, init_thread_union + THREAD_SIZE
	XIP_FIXUP_OFFSET sp
	addi sp, sp, -PT_SIZE_ON_STACK
#ifdef CONFIG_BUILTIN_DTB
	la a0, __dtb_start
	XIP_FIXUP_OFFSET a0
#else
	mv a0, a1
#endif /* CONFIG_BUILTIN_DTB */
	/* Set trap vector to spin forever to help debug */
	la a3, .Lsecondary_park
	csrw CSR_TVEC, a3
	call setup_vm

```
###1.7 启用MMU
调用 relocate_enable_mmu，正式开启mmu.
开启mmu前后的现象见文档HEAD_S_GUIDE.
进入虚拟地址空间。
```asm
#ifdef CONFIG_MMU
	la a0, early_pg_dir
	XIP_FIXUP_OFFSET a0
	call relocate_enable_mmu
#endif /* CONFIG_MMU */

```

###1.8 刷新虚拟地址环境
1.call setup_trap_vector重新设定正式的异常处理入口handle_exception
2.之前tp sp是物理地址，这里重新设定
3.执行soc初始化后，tail调用Linux内核的C语言总入口start_kernel()，之后全部交给C语言接管。
tial：远距离跳转到目标函数，并且再也不回来了

```asm
	call setup_trap_vector
	/* Restore C environment */
	la tp, init_task
	la sp, init_thread_union + THREAD_SIZE
	addi sp, sp, -PT_SIZE_ON_STACK

#ifdef CONFIG_KASAN
	call kasan_early_init
#endif
	/* Start the kernel */
	call soc_early_init
	tail start_kernel

```
##2 内存管理、调度器、中断系统、驱动模型在启动阶段的工作
启动阶段限定：start_kernel() 开始，到 rest_init() 创建内核线程并启动 kernel_init() 
细划分任务：
[x] 定位 start_kernel() 中四个子系统的初始化入口，标记实际执行顺序。
[x] 区分早期初始化、核心设施初始化和后期初始化。
[ ] 理解调度器初始化与真正开始调度的区别。
[ ] 理解 driver_init() 与具体驱动 probe() 的区别。

start_kernel位于linix/init/main.c line888
###2.1 子系统初始化

line946 mm_core_init()初始化内存管理
line958 sched_init();初始化调度器
line1013 local_irq_enable();开启cpu核的本地中断
line1055 pid_idr_init();初始化PID进程号IDR分配表
设备驱动框架的初始化不在这里进行，而是在do_basic_init()内（位于PID1 kernel_init）

###2.2 早期/核心/后期初始化
1.架构启动早期：
位于head.s
	_start(第一条汇编指令，负责跳转)->_start_kernel->setup_vm(早期页表初始化)->srelocate_enable_mmu(开启虚拟地址)->start_kernel(Linux内核C函数入口)

2.核心设备初始化：
位于main.c->start_kernel
	start->kernel->setup_arch(架构初始化)->mm_core_init/sched_init/rcu_init(内存、调度器、rcu初始化)->time_init/init_IRQ&local_irq_enable(定时器&中断)->console_init/vfs/fork/proc_root_init(控制台&各个子系统初始化)->arch_call_rest_init/rest_init->PID 0/1/2
setup_arch会从DTB读取物理内存，把可用内存登记进memblock
3.后期初始化：
PID1:(kernel_init)执行smp_init唤醒所有从核（指进入head.S 的 secondary_start_sbi）、执行所有设备驱动的do_initcalls()、挂载根文件系统（如 Buildroot uInitrd）、最终通过 exec 变成用户空间的 /sbin/init（进而拉起登录 Shell）
PID2:（kthreadd）调用 kernel_thread(kthreadd, ...) 创建内核管理线程
PID0:变为idle空闲进程
###2.3 调度器初始化
sched_init();初始化调度器，单核，关中断
todo:什么是调度器？是否有用户操作的接口？
###2.4 driver_init
todo.

##3.  rest_init() 的流程和关系
1.激活rcu支持
2.创建PID1 user_mode_thread:kernel_init
3.创建PID2 kernel_thread:kthreadd
4.触发第一次调度：schedule_preempt_disabled
  进入cpu_startup_entry(CPUHP_ONLINE)变为PID0 idle空闲进程，没有任务就wfi
 PID0并非由rest_init创建，而是编译时就已经存在于内核镜像。
 
##4. PID0/1/2职责
PID0：init_task负责执行head.s->start_kernel->rest_init 随后变为idle线程
	创建PID1 PID2
PID1：kernel_init->/sbin/init
内核态：smp_init唤醒从核
	do_basic_setup初始化总线+外设驱动
	挂载根文件系统
	释放__init内存
 用户态:变为/sbin/init
 PDI2:kthreadd
 只有内核态：当驱动、队列、内存回收需要创建内核线程时，由kthreadd进行fork/clone
 
#下午
在RK3568搭建SOEM主站，测试连通

