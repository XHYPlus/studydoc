一、今日核心目标
亲手通过 GDB 验证 RISC-V 处理器如何从 M-mode 切换到 S-mode，并进入 U-Boot。

结合 Day 13 的学习，我们目前处于以下位置。
BootROM                    ✅
    ↓
Freeloader                 ✅
    ↓
OpenSBI 入口及初始化        ✅（部分）
    ↓
sbi_hart_switch_mode()     👈 今天
    ↓
U-Boot _start              👈 今天
    ↓
Linux Kernel               ⏳

二、上午 Linux 学习（约 3 小时）
Task 1：恢复上下文（20 min）
- [x] 回顾 Day 13 的学习日志。
- [x] 区分 _relocate_lottery 和 sbi_init() 中的冷启动 hart 选举。
- [x] 回顾 OpenSBI 的启动参数及 sbi_scratch 的作用。
不深入多核启动细节，今天只跟踪一个 hart。
Task 2：阅读特权级切换源码（50 min）
重点文件：
lib/sbi/sbi_hart.c
lib/sbi/sbi_init.c
include/sbi/sbi_scratch.h

重点函数：
sbi_hart_switch_mode()

带着以下问题阅读：
- [x] next_addr 从哪里获得？
- [x] next_mode 如何确定？
- [x] next_arg1 是否为 DTB 地址？
- [x] 为什么需要修改 mstatus.MPP？
- [x] mepc 在这里承担什么作用？
- [x] 为什么使用 mret，而非普通跳转指令？
不必逐行理解所有 CSR 的初始化操作。
Task 3：GDB 实验（90 min）⭐
继续使用已经搭建好的 QEMU 环境。
break sbi_hart_switch_mode
continue

检查函数参数和当前寄存器。
info args
info registers pc a0 a1
p/x $mstatus
p/x $mepc
p/x $satp
disassemble sbi_hart_switch_mode

找到实际执行的 mret 指令，在其执行前设置断点。
break *<mret地址>
continue

记录寄存器，然后单步执行。
si

完成以下实验表格。
观测项		mret 前			mret 后
PC		0x8000b4c0		0x80200000
当前特权级	M			S
mstatus.MPP	0x8000000a00006800	0x8000000a00006080
mepc		0x80200000		0x80200000
a0		0x6			0x2
a1		0x88000000		0x88000000
satp		0			0
注意两点：
- MPP 表示 mret 将要恢复的特权级，执行后的 MPP 不能用于判断当前特权级。
- 多核环境下注意断点命中的 hart，确保前后跟踪同一个 hart。此前启动日志中的 Boot HART 是 5，但本次未必相同。
 hart变化了，可能是因为进行了两次实验。**mre不会修改a0**
Task 4：确认进入 U-Boot（30 min）
- [x] 检查 0x80200000 附近的反汇编。
- [x] 对照 U-Boot 的入口符号和链接地址。
- [x] 确认 a0、a1 的传递关系。
- [x] 找到 U-Boot 的 arch/riscv/cpu/start.S。
到这里就停。 U-Boot 内部初始化留给下一次。
1. OpenSBI 如何知道下一阶段程序的入口地址？
下一阶段入口地址通过函数参数传递，写入mepc
2. RISC-V 如何通过 mret 完成特权级切换？
设置mepc和mstatus.mpp,然后执行mret,跳转到mepc指向的地址。
3. OpenSBI 向 U-Boot 传递了哪些启动信息？
a0，hartID；a1,设备树地址
#下午
#1.恢复上下文
##1.1 回顾 Day 13 的学习日志。
已查看。
##1.2 区分 _relocate_lottery 和 sbi_init() 中的冷启动 hart 选举。
这个问题不对，_relocate_lottery是data段中的变量，初始值为0。
fw_base.S中的hart选举过程已经在day13中描述。
具体过程：
1.通过scratch->next_mode查看下一阶段特权，并且查看本核是否支持
2.调用sbi_platform_cold_boot_allowed确认平台是否支持
3.调用原子交换指令atomic_xchg进行枪票

##1.3 回顾 OpenSBI 的启动参数及 sbi_scratch 的作用。
freeloader.s跳转到openSBI前传入的参数： 
```asm 
    csrr a0, mhartid /* hart ID */
    li a1, FDT_START_BASE /* fdt offset */
    li a2, 0 /* Reserved */
```
sbi_scratch是openSBI为每个核分配的4KB私有数据区，分为固件内内存边界+Extraspace
包含的信息有：
固件内存边界：fw_start、fw_size、fw_rw_offset、fw_heap_offset、fw_heap_size
下一阶段跳转信息：next_addr（0x80200000）、next_mode（PRV_S）、next_arg1（DTB 0x88000000）
入口和临时槽等。
#2.阅读特权级切换源码
sbi_hart_switch_mode:位于sbi_hart.c,是openSBI最后执行的函数，负责把CPU从M模式降权并跳转到下一阶段——主核跳转U-Boot,从核跳转linux.下面几个问题都在这个函数中。
##2.1 next_addr 从哪里获得？
从sbi_hart_switch_mode的参数传入。这个函数在sbi_hsm.c，从scratch中读取。
内容为：FW_JUMP_ADDR = 0x80200000
##2.2 next_mode 如何确定？
同上。内容为：PRV_S.
##2.3 next_arg1 是否为 DTB 地址？
对于主核，a1仍然是DTB地址
对于从核，a1是linux自定义传入的opaque参数
##2.4 为什么需要修改 mstatus.MPP？
##2.5 mepc 在这里承担什么作用？
##2.6 为什么使用 mret，而非普通跳转指令？
RISC-V没有专用的降权跳转指令，所以借用异常返回指令mret完成降权。
其中，需要通过mstatus.MPP设置为next_mode,让mret降权到对应模式
MEPC=next_addr,设置跳转地址，比如UBoot的0x80200000
具体实现代码：
```c
	register unsigned long a0 asm("a0") = arg0;
	register unsigned long a1 asm("a1") = arg1;
	__asm__ __volatile__("mret" : : "r"(a0), "r"(a1));
```

#3.GDB调试sbi_hart_switch_mode
加载符号表：
```gdb
file work/evalsoc/opensbi/platform/generic/firmware/fw_jump.elf
```
设置断点：break sbi_hart_switch_mode

命中断点：
```gbd
Thread 7 hit Breakpoint 1, sbi_hart_switch_mode (arg0=arg0@entry=6, arg1=arg1@entry=2281701376, next_addr=next_addr@entry=2149580800, next_mode=next_mode@entry=1, next_virt=next_virt@entry=0) at /home/k/SOC_SDK/nuclei-linux-sdk/opensbi/lib/sbi/sbi_hart.c:777

```
查看输入参数：
```gdb
(gdb) info registers pc a0 a1
pc             0x8000b3ec	0x8000b3ec <sbi_hart_switch_mode>
a0             0x6	6
a1             0x88000000	2281701376
(gdb) info registers a2 a3 a4
a2             0x80200000	2149580800
a3             0x1	1
a4             0x0	0
```
实际上也就是如下参数：
```gdb
(gdb) p/x arg0
$7 = 0x6
(gdb) p/x arg1
$8 = 0x88000000
(gdb) p/x next_addr
$9 = 0x80200000
(gdb) p/x next_mode
$10 = 0x1
(gdb) p/x next_virt 
$11 = 0x0
```
在mret处打断点，记录寄存器，然后执行si
```gbd
839		__asm__ __volatile__("mret" : : "r"(a0), "r"(a1));
(gdb) display/x mstatus
No symbol "mstatus" in current context.
(gdb) display/x $mstatus
1: /x $mstatus = 0x8000000a00006800
(gdb) display/x $mepc
2: /x $mepc = 0x80200000
(gdb) display/x $a0
3: /x $a0 = 0x6
(gdb) display/x $a1
4: /x $a1 = 0x88000000
(gdb) display/x $satp
5: /x $satp = 0x0
(gdb) display/x $pc
6: /x $pc = 0x8000b4c0
(gdb) si
```
si执行之后直接启动系统了，直到login界面才停下。
第二次直接输入，成功停下
hb *0x80200000
```gdb
(gdb) p/x $pc
$1 = 0x80200000
(gdb) p/x $mstatus
$2 = 0x8000000a00006080
(gdb) p/x $mepc
$3 = 0x80200000
(gdb) p/x $a0
$4 = 0x2
(gdb) p/x $a1
$5 = 0x88000000
(gdb) p/x $satp
$6 = 0x0
```
#4.确认进入 U-Boot
##4.1 检查 0x80200000 附近的反汇编
```gdb
(gdb) p/x $pc
$7 = 0x80200000
(gdb) x/10i $pc
=> 0x80200000 <_start>:	mv	tp,a0
   0x80200002 <_start+2>:	mv	s1,a1
   0x80200004 <_start+4>:	li	gp,0
   0x80200008 <_start+8>:	auipc	t0,0x5a
   0x8020000c <_start+12>:	ld	t0,-1048(t0)
   0x80200010 <_start+16>:	csrw	stvec,t0
   0x80200014 <_start+20>:	csrw	sie,zero
   0x80200018 <call_board_init_f>:	addiw	t0,zero,1025
   0x8020001c <call_board_init_f+4>:	slli	t0,t0,0x15
   0x8020001e <call_board_init_f+6>:	andi	t0,t0,-16
```
##4.2 对照 U-Boot 的入口符号和链接地址
入口符号：_start
链接脚本：uboot.lds,注意riscv架构

##4.3 确认 a0、a1 的传递关系
在整个RISCV Linux启动链中，a0和a1的传递关系如下(对于启动核)：
  • a0 = 当前 CPU 核的 hartid
  • a1 = 设备树（DTB）的物理地址

##4.4 找到 U-Boot 的 arch/riscv/cpu/start.S
开头的汇编代码如下：
```asm
_start:
#if CONFIG_IS_ENABLED(RISCV_MMODE)
	csrr	a0, CSR_MHARTID
#endif

	/*
	 * Save hart id and dtb pointer. The thread pointer register is not
	 * modified by C code. It is used by secondary_hart_loop.
	 */
	mv	tp, a0
	mv	s1, a1

	/*
	 * Set the global data pointer to a known value in case we get a very
	 * early trap. The global data pointer will be set its actual value only
	 * after it has been initialized.
	 */
	mv	gp, zero

	/*
	 * Set the trap handler. This must happen after initializing gp because
	 * the handler may use it.
	 */
	la	t0, trap_entry
	csrw	MODE_PREFIX(tvec), t0
```
**梳理项目(草稿)**
2024.4-11，驻场苏州，参与面向工业控制的RISC-V MCU验证工作：
1.`负责硅前FPGA验证（固件侧），基于VU440FPGA验证平台，负责的模块：sysctrl,ipc,dma，参与bootrom代码设计，在命令行框架下设计C用例，验证各个模块功能。
2025.1-2025.9 同一芯片的SDK开发，流片后验证，参与FT测试设计
1.负责该芯片的SDK设计和开发，编写各个外设的demo用例，移植FreeRTOS,RTthread,ucosII操作系统，移植DSP用例，开发BLDC电机驱动demo。
2.在芯片流片后进行功能测试、压力测试、高低温测试，查出并定位芯片有概率异常启动现象，该问题于第二次流片后解决。
3.参与FT的用例和运行代码设计，了解模拟外设的参数校正环节。
2026.3-至今 驻场西安，参与基于RISC-V架构的SOC验证工作
1.负责EtherCAT的主站平台搭建，搭建的主站有：在RK3568上进行linux内核实时性优化，移植Igh EtherCAT、SOEM用于ESC验证，搭建TwinCAT主站平台并能跑通BLDC电机驱动用例。
2.设计基于SOEM主站平台的ESC验证框架，通过命令行架构实现ethercat帧的定制和发送，通过几十个case定位从站行为，协助ESC电路设计和验证
3.基于VCU118的ESC FPGA原型验证（暂未展开）
4.基于Nuclei Linux QEMU和实际SOC开发板，深入研究RISC-V架构SOC的linux启动链机制，和BSP驱动开发（暂未展开）
5.绘制FPGA验证子板，移植Nuclei NACC SDK和训练模型demo库，参与DCMIPP的


