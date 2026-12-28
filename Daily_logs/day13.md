Day 13｜OpenSBI 与 RISC-V 特权级交接
预计投入：3～4小时

核心问题：当 Freeloader 把 CPU 的控制权交给 OpenSBI 后，OpenSBI 究竟做了什么，才让 U-Boot 和 Linux 能够在 S-mode 下运行？

子目标一：理解 OpenSBI 的存在意义（30 min）
首先建立架构认知。
- [x] 理解 RISC-V 的 M-mode、S-mode、U-mode。
- [x] 区分 SBI 规范与 OpenSBI 实现。
- [x] 理解 OpenSBI 与 U-Boot 的职责区别。
- [x] 理解 Linux 为什么需要 SBI 服务。
- [x] 了解 OpenSBI 在 Linux 启动后是否仍然驻留。
SBI 扩展	功能
BASE	查询 SBI 版本与实现信息
TIME	定时器服务
IPI	核间中断
RFENCE	远程指令及地址转换同步
HSM	hart 启停管理
SRST	系统复位与关机
DBCN	调试控制台
验收问题
1. 为什么 RISC-V Linux 通常运行在 S-mode？
Linux系统无需关心CPU的底层硬件设计，通过M模式固件（Opnesbi）实现不同芯片功能，Liunx通过统一的SBI接口调用即可。
2. 为什么 Linux 不能直接操作所有机器级 CSR？
降低linux系统权限，进行安全隔离
3. OpenSBI 和 Bootloader 有什么区别？
opensbi会持续运行，可能没有搬运镜像的功能？
bootloader会搬运镜像+跳转。我一直觉得bootloader是厂商自己决定功能的，做啥都行……
4. Linux 启动完成后，OpenSBI 是否已经结束了自己的使命？
继续留存内存
ARM64 对照： 简单了解 EL3、EL2、EL1、EL0 和 TF-A BL31 的关系，不展开源码。
子目标二：追踪 OpenSBI 启动入口（45 min）
从昨天最后一个断点继续。
PC   = 0x80000000
a0   = 0
a1   = 0x88000000
satp = 0

TODO
- [x] 找到当前 SDK 使用的 OpenSBI 源码目录及版本。
- [x] 找到 fw_jump.elf。
- [x] 查看 ELF 入口地址和符号表。
- [x] 定位 OpenSBI 的 _start。
- [x] 阅读早期汇编初始化主流程。
- [x] 找到从汇编进入 C 语言的路径。
重点关注：
firmware/fw_base.S
firmware/fw_jump.S
lib/sbi/sbi_init.c

参考命令：
find . -name 'fw_jump.elf'
find . -name 'fw_base.S'

readelf -h fw_jump.elf
readelf -lW fw_jump.elf

${CROSS_COMPILE}nm -n fw_jump.elf | less

阅读源码时重点寻找以下符号，具体以当前版本为准：
_start
fw_boot_hart
fw_next_addr
fw_next_mode
fw_next_arg1
sbi_init

特别关注
昨天你捕获的这段汇编：
0x80000000: add s0,a0,zero
0x80000004: add s1,a1,zero
0x80000008: add s2,a2,zero
0x8000000c: jal ra,0x80000578

尝试通过符号表确定：
- 为什么先保存 a0~a2？
- 0x80000578 对应什么函数？
- Freeloader 传入的 DTB 地址接下来如何被使用？
验收标准
能够画出从 OpenSBI _start 到 sbi_init() 的简化调用流程。

不要求逐行理解汇编。
子目标三：理解 OpenSBI 多核初始化（45 min）
这是今天与 P0 实机问题联系最紧密的部分。

昨天 P0 曾经出现：
OpenSBI v1.3
OpenSBI v1.3
ipi init failed (error -3)

带着这个真实问题阅读源码。
TODO
- [X] 找到启动 hart 的选择逻辑。
- [X] 理解 cold boot 与 warm boot 的区别。
- [X] 找到全局初始化与各 hart 独立初始化的分界。
- [X] 了解非启动 hart 的等待机制。
- [X] 找到 IPI 初始化的调用位置。
- [X] 找到 sbi_hart_hang() 的调用条件。
重点搜索：
sbi_init()
init_coldboot()
init_warmboot()
sbi_ipi_init()
sbi_hart_hang()
验收问题
1. 为什么不能让所有 hart 同时执行全局初始化？
同一段内存被同时读写（如.bss被反复清0）造成异常
console同时被多个核接管造成异常
设备树被同时写入造成异常
多个核同时进入UBOOT造成异常（UBOOT单核进行）
2. OpenSBI 如何避免重复初始化？
执行一条原子指令，多个核串行处理，第一个执行指令的作为主核，其它核等待。
3. OpenSBI 内部的 cold boot 是否等同于物理断电重启？
-这个不知道啊
4. 两次 OpenSBI 横幅可能意味着什么？还需要哪些证据才能确定？
-RE 主核执行coldboot的时候复位了？多个核进入了coldboot？

今天只建立解释框架，不要求解决 P0 的双核启动故障。
子目标四：理解 M-mode 到 S-mode 的切换（60 min）
这是今天最重要的技术目标。
TODO
- [ ] 找到 OpenSBI 最终进入下一阶段的代码。
- [ ] 找到 sbi_hart_switch_mode() 或当前版本的对应实现。
- [ ] 理解 mstatus.MPP。
- [ ] 理解 mepc。
- [ ] 理解 mret 指令的作用。
- [ ] 初步了解 PMP 和异常委托。
- [ ] 确认下一阶段的入口地址及传递参数。
重点 CSR
CSR	今天需要理解的内容
mhartid	当前硬件线程编号
mstatus	MPP 等特权状态
mepc	MRET 的返回目标地址
mtvec	M-mode 异常入口
medeleg	异常委托
mideleg	中断委托
pmpcfg	物理内存保护配置
satp	地址转换配置
不需要背诵每个 CSR 的全部位域。
重点理解这两种跳转的区别
昨天 Freeloader 的跳转：
li t0, OPENSBI_START_BASE
jr t0

今天 OpenSBI 的特权级交接，概念上可以表示为：
csrw mepc, t0
csrw mstatus, t1
mret

这里是简化示意，实际实现还会配置其他状态。

为什么前者使用 jr，后者需要 mret？

这是今天必须弄明白的问题。
GDB 验证
加载与实际固件匹配的 OpenSBI 符号表，注意不同固件都有 _start 符号，避免加载地址和符号冲突。
hbreak *0x80000000
hbreak *0x80200000
continue

定位最终的 mret 指令，在执行前后分别观察：
p/x $pc
p/x $mstatus
p/x $mepc
p/x $a0
p/x $a1
p/x $satp

如果 QEMU 的 GDB stub 支持，还可以查看：
p/x $priv

解析 MPP：
p/x (($mstatus >> 11) & 0x3)

MPP	对应模式
0	U-mode
1	S-mode
3	M-mode
注意，mret 执行之后 MPP 会发生变化，不能用执行后的 MPP 直接判断当前特权级。
验收标准
完成下面的实测表格。
观察项	MRET 执行前	MRET 执行后
PC		
当前特权级		
mstatus.MPP		
mepc		
a0		
a1		
satp		
子目标五：P0 实机对照实验（30～45 min）
今天第一次正式将 P0 纳入 Linux 学习计划。

只进行正常启动与只读观测，保留昨天恢复好的固件。
- [x] 独立连接串口。
- [x] 保存一次完整启动日志。
- [x] 找到 OpenSBI Banner。
- [ ] 找到启动 hart、固件地址、下一阶段入口。
- [ ] 对比 QEMU 与 P0 的 OpenSBI 输出。--已有agy完成，还没有核对。
- [ ] 登录 Linux，确认在线 CPU 数量。
重点关注以下启动日志字段，视固件实际输出而定：
Platform Name
Platform HART Count
Firmware Base
Firmware Size
Runtime SBI Version
Domain0 Next Address
Domain0 Next Arg1
Domain0 Next Mode
Boot HART ID
Boot HART ISA
Boot HART PMP Count

建议建立一个长期维护的平台对照表。
项目	QEMU EvalSoC	P0 EVB
CPU	UX900	UX900
Linux 使用核数	8（当前配置）	2（目标配置）
MMU	Sv57	Sv39
OpenSBI 版本	待确认	v1.3
Firmware Base	0x80000000	
Next Address	预计 0x80200000	
Next Mode	预计 S-mode	
Boot HART ID		
DTB 地址		
AI 工程化训练
今天可以让 Codex 帮你提取 OpenSBI 的初始化调用关系。
请只读分析当前 SDK 实际使用的 OpenSBI 源码。

1. 确认当前使用的固件类型及配置。
2. 追踪从 _start 到 sbi_init 的主执行路径。
3. 分析启动 hart 的选择逻辑。
4. 区分 coldboot 和 warmboot 的初始化内容。
5. 找到 IPI 初始化失败的所有直接返回路径。
6. 找到最终从 M-mode 进入 S-mode 的代码。
7. 列出适合使用 GDB 验证的断点。

要求：
- 引用当前版本源码路径、函数及行号。
- 使用 Mermaid 绘制简化调用关系图。
- 区分通用 SBI 规范与芯来的平台实现。
- 标记静态推断和仍需实测的结论。
- 不修改源码，不进行编译和烧录。

你的任务是重点审查启动核选择和特权级切换两条路径。
今日时间分配
优先级	任务	时间
P0	OpenSBI 架构认知	30 min
P0	启动入口分析	45 min
P1	多核初始化	45 min
P0	特权级切换及 GDB 验证	60 min
P1	P0 实机对照	30～45 min
P0	日志整理	15 min
Day 13 最终验收问题
RISC-V CPU 上电后通常处于 M-mode，Linux 却运行在 S-mode。这个特权级转换由谁完成？具体如何实现？Linux 启动后需要机器级服务时怎么办？

#下午
#1.理解 OpenSBI 的存在意义
##1.1 理解 RISC-V 的 M-mode、S-mode、U-mode
M-Mode：机器模式，必须实现，对硬件拥有完全控制权（物理内存，所有CSR，中断），运行裸机、RTOS、bootloader,OpenSBI等。可以执行mret降权跳转。**权限最高**
S-Mode：监管者模式(supervisor)，Linux必需，支持虚拟内存和中断委托。通过ecall调用SBI的M模式接口访问底层。
U-Mode：用户模式，可选。运行普通应用程序，无法执行特权指令或者受保护的内存/CSR。可以通过ecall陷入S模式或者M模式。**权限最低**
	受保护的内存：指的是RISCV标准的PMP（phsical memory protection）寄存器！

##1.2 区分 SBI 规范与 OpenSBI 实现
SBI规范：《RISC-V Supervisor Binary Interface (SBI) Specification》
	一份协议，规定S模式内核调用时的传参、功能等。
OpenSBI：上述协议的开源实现，运行在M模式。
##1.3 理解 OpenSBI 与 U-Boot 的职责区别
OpenSBI分为两个阶段
1.启动阶段：上电时的硬件初始化：串口，中断，PMP，在设备树里记录OpenSBI占用的内存，降级跳转
		对于启动主核和从核的处理
2.常驻阶段：运行时常驻在受保护的M模式内存，响应S模式发送的ecall（SBI调用）
UBoot：
运行在S模式，驱动丰富，把linux加载进内存并跳转之后就会被回收内存，一次性使用。

##1.4 理解 Linux 为什么需要 SBI 服务
不同厂商的内核底层硬件实现方式不同，Linux作为通用的内核需要适配它们，为了避免对每个厂家的芯片都写一堆M模式固件，把Linux分层到S模式，调用统一的SBI接口实现底层功能。
**通用OS和芯片私有底层解耦。**
SBI处理的内容：核启停、关机重启、硬件差异等
##1.5 了解 OpenSBI 在 Linux 启动后是否仍然驻留
对于此QEMU，OpenSBI在内存0x80000000的位置，运行期间驻留并提供SBI接口服务。
通过软件-设备树-reserved memory告知linux内存管理避免覆盖此区域
    硬件-PMP设置为不可读，不可写，不可执行。
    
#2.追踪OpenSBI入口

##2.1 找到当前 SDK 使用的 OpenSBI 源码目录及版本
OpenSBI源码位于sdk根目录。版本V1.3
firmware--opensbi固件，公共汇编入口；
include--头文件；
lib--opensbi的核心库：启动主流程（sbi_init.c）、异常/中断分发（sbi_trap.c）等
platform：厂商自己的平台实现

##2.2 找到 fw_jump.elf
位于/work/evalosc/opensbi/platforn/generic/firmaware
##2.3 查看 ELF 入口地址和符号表
入口地址：
 Entry point address:               0x80000000
 由fw_jump.elf.ld指定，注意这里的_start指向fw_base.s的_start
```asm
OUTPUT_ARCH(riscv)
ENTRY(_start)

SECTIONS
{
 . = 0x80000000;

 PROVIDE(_fw_start = .);

 . = ALIGN(0x1000);

 
```
符号表
```bash
readelf -s ./fw_jump.elf
Symbol table '.symtab' contains 1312 entries:
   Num:    Value          Size Type    Bind   Vis      Ndx Name
     0: 0000000000000000     0 NOTYPE  LOCAL  DEFAULT  UND 
     1: 0000000080000000     0 SECTION LOCAL  DEFAULT    1 .text
     2: 0000000080019d58     0 SECTION LOCAL  DEFAULT    2 .riscv.jvt
     3: 000000008001a000     0 SECTION LOCAL  DEFAULT    3 .rodata
     4: 000000008001cd80     0 SECTION LOCAL  DEFAULT    4 .dynstr
     5: 000000008001d0b8     0 SECTION LOCAL  DEFAULT    5 .hash
     6: 000000008001d1f0     0 SECTION LOCAL  DEFAULT    6 .gnu.hash
     7: 000000008001d348     0 SECTION LOCAL  DEFAULT    7 .eh_frame
     8: 0000000080026498     0 SECTION LOCAL  DEFAULT    8 .eh_frame_hdr
```
##2.4 定位 OpenSBI 的 _start
_start位于fw_base.S
注意fw_boot_hart是fw_jump.s的函数，这样就跳过去了
```asm
_start:
	/* Find preferred boot HART id */
	MOV_3R	s0, a0, s1, a1, s2, a2
	call	fw_boot_hart
	add	a6, a0, zero
	MOV_3R	a0, s0, a1, s1, a2, s2
	li	a7, -1
	beq	a6, a7, _try_lottery
	/* Jump to relocation wait loop if we are not boot hart */
	bne	a0, a6, _wait_relocate_copy_done
```
##2.5 阅读早期汇编初始化主流程
1.每个核进入_start,通过amoadd.w抢_relocate_lottery,抢到的作为唯一主核继续全局初始化；
没抢到的等待主核完成
2.通过_bss_zero清零bss段
3.设立临时栈，为进入C语言做准备
**这里是临时栈，后面_start_warm会设定永久栈**
```asm
	/* Setup temporary trap handler */
	lla	s4, _start_hang
	csrw	CSR_MTVEC, s4

	/* Setup temporary stack */
	lla	s4, _fw_end
	li	s5, (SBI_SCRATCH_SIZE * 2)
	add	sp, s4, s5

```
4.通过a1,传入设备树，并解析平台信息（核相关信息）
```asm
/* Override previous arg1 */
	lla	a1, fw_fdt_bin
	……
	call	fw_platform_init
	……
```
5._start_warm做好准备：中断，异常，堆栈等
	然后 call sbi_init进行跳转
**注意**这里的处理：
```asm	
	/* Swap TP and MSCRATCH */
	csrrw	tp, CSR_MSCRATCH, tp
```
   mscratch眼熟不？正是nuclei riscv在FreeRTOS中处理系统栈和任务栈的方式：
   csrrw sp, CSR_MSCRATCHCSWL,SP
      作为对栈的第三方缓存。
   这里虽然使用tp（thread pointer），但是和线程无关
##2.6 找到从汇编进入 C 语言的路径
OpenSBI跳转到UBOOT流程：
 fw_base.S (_start)
      │  把 fw_next_addr(0x80200000)、fw_next_mode(PRV_S)、DTB地址 存进
      	scratch
     
    sbi_init.c : sbi_init() → init_coldboot()
      │  做完串口/中断/PMP/ECALL初始化并打印 Banner 后，最后调用：
      
    sbi_hsm.c : sbi_hsm_hart_start_finish()
      │  从 scratch 取出 next_addr / next_mode / next_arg1，调用：
      
    sbi_hart.c : sbi_hart_switch_mode()   ◀── 真正降权跳出去的地方！

在fw_base.s中跳转到sbi_init.
	/* Initialize SBI runtime */
	csrr	a0, CSR_MSCRATCH
	call	sbi_init
#3 OpenSBI多核初始化
##3.1 找到启动 hart 的选择逻辑
在刚通过_start进入fw_base.s后进行抢核
1.调用fw_boot_hart,查看固件是否指定主核，返回-1则没有
2.通过原子操作+1,把旧值写进内存抢核，返回旧值的为主核，旧值+1的就抢核失败，等待主核完成。

多核在面对原子操作amo时，会穿行处理，同一时刻只有一个核能读-改-写
```asm
/* Jump to relocation wait loop if we don't get relocation lottery */
	lla	a6, _relocate_lottery
	li	a7, 1
	amoadd.w a6, a7, (a6)
	bnez	a6, _wait_relocate_copy_done
```

**注意，只限于fw_base.s阶段。在sbi_init.c的coldboot HART 的选择逻辑可能不等于此启动hart**
##3.2 理解 cold boot 与 warm boot 的区别。
在sbi_init中进行  init_coldboot/init_warmboot
cold boot冷启动：只有主核执行，初始化全局共享资源：清BSS，解析DTB,串口，中断等，还有打印banner,就是那个OPENSBI的logo！
warmboot热启动：从核，以及重新唤醒的核执行。只做本核的私有初始化：栈/CSR/中断/PMP
会跳过全局初始化——所以重新唤醒的核也走这里。
##3.3 找到全局初始化与各 hart 独立初始化的分界。
在sbi_init.c中的分支：
```c
	/*
	 * Do platform specific nascent (very early) initialization so
	 * that platform can initialize platform specific per-HART CSRs
	 * or per-HART devices.
	 */
	if (sbi_platform_nascent_init(plat))
		sbi_hart_hang();

	if (coldboot)
		init_coldboot(scratch, hartid);
	else
		init_warmboot(scratch, hartid);
```
全局初始化分为两个阶段：
1.前半段位于fw_base.c：清BSS，调用fw_platform_init解析DTB（主要是了解平台的核信息），为所有核分配sbi_scratch
2.后半段位于sbi_init.c:init_coldboot初始化heap,串口，plic,timer,tlb,pmu,platform……等等

独立初始化分为两个阶段：
1.位于fw_base.S：_start_warm，关中断，把sbi_scratch写入mscratch，设置栈sp和mtvec**这里是永久！**，调用sbi_init
2.sbi_init.c:init_warmboot,分两种情况：
	• 开机热启动（init_warm_startup）：初始化本核私有的CSR、中断、IPI、定时器、PMP，然后挂起等待（wfi），直到后面 Linux启动起来发 SBI 调用把它拉进 SMP 多核。
	•休眠唤醒（init_warm_resume）：运行中低功耗休眠再唤醒的核走这里，恢复状态后切回 S 模式继续执行
**主核和从核都会执行_start_warm,设置永久栈和mtvec,并跳转sbi_init**
##3.4 了解非启动 hart 的等待机制
非启动核经历三次等待：
1.fw_base.s:_wait_for_boot_hart 等待主核完成清bss,解析DTB，建立sbi_scratch
2.sbi_init.c-init_warmboot:wait_for_coldboot 等主核完成 init_coldboot() 的 C语言全局初始化（堆、串口、PLIC、Domain、ECALL 等）
3.sbi_hsm.c:init_warm_startup → sbi_hsm_hart_wait 进入wfi,等待linux唤醒。

##3.5 找到 IPI 初始化的调用位置
IPI：Inter-Processor Interrupt **核间中断**
一般情况下，通过msip寄存器实现。 Core 0 往 Core 1 的 msip 寄存器写 1 → Core 1 就会立刻收到一个 M模式软件中断（Machine Software Interrupt），可以从wfi唤醒cpu。
开启代码：
csr_set(CSR_MIE, MIP_MSIP);
调用位置：
sbi_init.c--init_coldboot():sbi_ipi_init(scratch, true)初始化 IPI 驱动，开mie的msip位
	  --init_warm_startup():sbi_ipi_init(scratch, false)打开本从核的 mie的msip位
##3.6 找到 sbi_hart_hang() 的调用条件
错误处理机制，前面的指令失败了就会调用

