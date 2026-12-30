Day 16：U-Boot 早期初始化与重定位
核心目标：理解 U-Boot 如何从几条汇编指令开始，建立起完整的 C 语言运行环境，并将自身重定位到新的内存地址。

今天依然使用 Nuclei QEMU，暂不引入 P0 实机。
一、上午：U-Boot 早期启动（约 3 小时）
Task 1：补齐 Day 15 实验（20 min）
- [x] 在 mret 和 0x80200000 同时设置断点。
- [x] 确认同一次启动、同一个 hart 的寄存器变化。
- [x] 验证 a0、a1 在交接过程中保持不变。
- [x] 确认 M-mode → S-mode 切换。
完成后正式结束 OpenSBI 阶段。
Task 2：阅读 U-Boot 入口汇编（50 min）
重点文件：
arch/riscv/cpu/start.S

沿着昨天的反汇编继续阅读。
- [x] 为什么将 a0 保存至 tp？
- [x] 为什么将 a1 保存至 s1？
- [x] gp 在 U-Boot 中有什么特殊用途？
- [x] 初始栈地址在哪里配置？
- [x] 为什么栈指针需要按照 16 字节对齐？
- [x] 在调用第一个 C 函数之前，完成了哪些准备？
重点关注以下符号，具体以你的 SDK 版本为准。
_start
call_board_init_f
board_init_f_alloc_reserve
board_init_f_init_reserve
board_init_f

Task 3：理解 Global Data（40 min）⭐
重点文件：
include/asm-generic/global_data.h
arch/riscv/include/asm/global_data.h

找到 gd_t 的定义。

暂时只关注以下成员。
成员	需要理解的内容
gd->ram_size	可用内存大小
gd->ram_top	可用内存顶部
gd->relocaddr	U-Boot 重定位目标地址
gd->reloc_off	重定位偏移
gd->start_addr_sp	新栈地址
gd->fdt_blob	设备树指针
gd->flags	当前初始化状态
思考一个问题：

为什么 U-Boot 需要专门使用一个寄存器保存全局数据指针，而普通 C 程序不需要这样做？
Task 4：阅读 board_init_f（70 min）⭐
重点文件：
common/board_f.c

关注：
board_init_f()
init_sequence_f[]

不需要逐个研究初始化函数。

重点寻找这些功能对应的实现：
- [x] CPU 初始化。
- [x] 串口与早期控制台初始化。
- [x] DRAM 信息获取。
- [x] 重定位目标地址计算。
- [x] 为 U-Boot、栈、malloc、Global Data 等预留内存。
- [x] 为重定位准备参数。
最终能够解释 board_init_f() 的职责即可。
-RE:调用函数指针列表，执行初始化过程，包括cpu/串口/dram/内存布局/重定位跳转
二、下午：GDB 实验与重定位（约 2.5 小时）
Task 5：GDB 跟踪初始化过程（60 min）
加载带调试信息的 U-Boot ELF，注意不要使用 u-boot.bin 作为符号文件。

建议设置断点：
hb *0x80200000
b board_init_f
b relocate_code

在适当的断点检查：
info registers pc sp gp tp s1
p/x $gp
p/x *(gd_t *)$gp

在 gd 已经初始化后，重点记录：
p/x ((gd_t *)$gp)->ram_size
p/x ((gd_t *)$gp)->ram_top
p/x ((gd_t *)$gp)->relocaddr
p/x ((gd_t *)$gp)->reloc_off
p/x ((gd_t *)$gp)->start_addr_sp

完成实验表格。
观测项		_start		跳转board_init_f前	board_init_f 入口	重定位前
PC		0x80200000	0x8020009c		0x80214a26		0x802000aa
SP				0x80200000		0x80200000		0x801fff70
GP		0x0		0x801f7e50		0x801f7e50		0x80f17e50
RAM Size	—		0x0			0x0			0x7e000000
Reloc Addr	—		0x0			0x0			0xfdf8e000
Reloc Off	—					0x0			0x7dd8e000
Task 6：理解 U-Boot 重定位（90 min）⭐⭐
这是今天最重要的部分。

重点阅读：
arch/riscv/cpu/start.S
common/board_f.c
common/board_r.c

寻找 relocate_code 的实际实现。

回答以下问题：
- [x] U-Boot 明明已经在 DDR 中运行，为什么还要重定位？
- [x] 谁决定重定位目标地址？
- [x] 代码是如何复制过去的？
- [x] 如何处理因地址变化而需要修正的指针？
- [x] BSS 在什么时候清零？
- [x] 重定位完成s后如何进入 board_init_r()？
如果重定位导致 GDB 源码断点失效，可以根据实测的 reloc_off 重新加载符号。
symbol-file -o <reloc_off> <u-boot ELF路径>

今天能够成功命中重定位后的 board_init_r()，就是非常理想的结果。

暂时不深入 ELF 重定位类型及链接器实现。
三、简历准备（45～60 min）
昨天已经完成了项目素材的初步梳理，今天可以开始形成第一版正式内容。
- [ ] 整理 RISC-V MCU 项目的硅前验证经历。
- [ ] 整理 SDK 开发与 RTOS 移植经历。
- [ ] 整理硅后验证及异常复位案例。
- [ ] 明确哪些工作独立完成、哪些基于官方 SDK、哪些由合作方完成。
今天只写第一个项目即可。
四、今日验收标准
尝试脱离源码回答这五个问题。
1. U-Boot 如何建立早期 C 语言运行环境？
2. Global Data 解决了什么问题？
3. board_init_f() 和 board_init_r() 有什么区别？
4. U-Boot 为什么需要重定位？
5. 如何通过 GDB 调试重定位后的 U-Boot？
任务优先级
优先级	内容
P0	_start、Global Data、board_init_f
P0	GDB 观察重定位地址的计算
P1	跟踪重定位并命中 board_init_r
P1	简历第一个项目
P2	补齐昨天的 mret 实验

#上午
#实验补齐
## 在 mret 和 0x80200000 同时设置断点
##确认同一次启动、同一个 hart 的寄存器变化。
##验证 a0、a1 在交接过程中保持不变。
## 确认 M-mode → S-mode 切换。
位于mret：
```gbd
(gdb) info registers pc a0 a1 mepc mstatus
pc             0x8000b4c0	0x8000b4c0 <sbi_hart_switch_mode+212>
a0             0x4	4
a1             0x88000000	2281701376
mepc           0x80200000	2149580800
mstatus        0x8000000a00006800	SD:1 VM:00 MXR:0 PUM:0 MPRV:0 XS:0 FS:3 MPP:1 HPP:0 SPP:0 MPIE:0 HPIE:0 SPIE:0 UPIE:0 MIE:0 HIE:0 SIE:0 UIE:0
```
位于UBoot入口：
```gdb
(gdb) info registers pc a0 a1 mepc mstatus
pc             0x80200000	0x80200000
a0             0x4	4
a1             0x88000000	2281701376
mepc           0x80200000	2149580800
mstatus        0x8000000a00006080	SD:1 VM:00 MXR:0 PUM:0 MPRV:0 XS:0 FS:3 MPP:0 HPP:0 SPP:0 MPIE:1 HPIE:0 SPIE:0 UPIE:0 MIE:0 HIE:0 SIE:0 UIE:0
```
#1.阅读 U-Boot 入口汇编
重点文件：
arch/riscv/cpu/start.S
##1.1 为什么将 a0 保存至 tp？
a0存放的是hart ID.
mhartid是M模式专属csr,而UBOOT运行在s模式下，不能直接访问。
a0和a1都是函数的参数/返回值寄存器，调用函数时会被覆盖。
GCC编译器不会把tp当作普通寄存器分配，所以tp可以长期存放hartid.
##1.2 为什么将 a1 保存至 s1？
s1暂时存放a1,在start.s的后续会把s1存入c的结构体gd->arch.firmware_fdt_addr 
```asm
SREG	s1, GD_FIRMWARE_FDT_ADDR(gp)
```
##1.3 gp 在 U-Boot 中有什么特殊用途？
gp,Global Pointer全局指针，指向数据段中部用于快速访问
在uboot中，gp绑定Global Data（gd_t全局数据结构体），专门存放gd指针
gd_t位于global_data.h,包含设备树FDT信息，内存和重定位信息，板级信息等。
##1.4 初始栈地址在哪里配置？
由宏指定栈信息：（注意栈向下生长，低于0x80200000的区域）
  • CONFIG_CUSTOM_SYS_INIT_SP_ADDR = 0x80200000
  • CONFIG_STACK_SIZE_SHIFT = 14（栈大小 1 << 14 = 0x4000 = 16 KB）
分配sp：
```asm
    #if CONFIG_IS_ENABLED(SMP)
        /* tp: hart id */
        slli    t1, tp, CONFIG_STACK_SIZE_SHIFT
        sub    sp, t0, t1
    #else
        mv    sp, t0
    #endif
```
##1.5 为什么栈指针需要按照 16 字节对齐？
满足 RISC-V ABI 要求
实现代码：
```asm
 call_board_init_f:
        li    t0, SYS_INIT_SP_ADDR
        and    t0, t0, -16        /* force 16 byte alignment */
```
##1.6 在调用第一个 C 函数之前，完成了哪些准备？
1.保存启动参数a0,a1；清零全局指针gp
2.安装异常向量表la t0, trap_entry; csrw stvec, t0
3.屏蔽所有中断 csrw sie, zero（关闭 S-mode 中断使能）
4.建立16字节对齐的C运行栈sp： C 函数保存返回地址 ra、局部变量和 s 寄存器都必须依赖合法的sp。
5.按 RISC-V ABI 准备函数入参 a0

typedef struct global_data gd_t;
#2. 阅读 board_init_f
位于uboot/common/board_f.c（f是早期遗留，指flash）
调用initcall_run_list() **依次执行函数指针表init_sequence_f[]**
##2.1 CPU 初始化
架构与SOC级基础配置
	arch_cpu_init,		/* basic arch cpu dependent setup */
	mach_cpu_init,		/* SoC/machine dependent CPU setup */
##2.2 串口与早期控制台初始化
初始化串口，打印板卡信息
	env_init,		/* initialize environment */
	init_baud_rate,		/* initialze baudrate settings */
	serial_init,		/* serial communications setup */
	console_init_f,		/* stage 1 init of console */
	display_options,	/* say that we are here */
	display_text_info,	/* show debugging info if required */
##2.3 DRAM 信息获取
通过解析设备树的memory节点，把内存大小写入gd->ram_size
	announce_dram_init,
	dram_init,		/* configure available RAM banks */
##2.4 重定位目标地址计算
##2.5 为 U-Boot、栈、malloc、Global Data 等预留内存
从下网上，规划重定位后的内存
```c
	/*
	 * Now that we have DRAM mapped and working, we can
	 * relocate the code and continue running from DRAM.
	 *
	 * Reserve memory at end of RAM for (top down in that order):
	 *  - area that won't get touched by U-Boot and Linux (optional)
	 *  - kernel log buffer
	 *  - protected RAM
	 *  - LCD framebuffer
	 *  - monitor code
	 *  - board info struct
	 */
	setup_dest_addr,
	reserve_round_4k,
	arch_reserve_mmu,
	reserve_video,
	reserve_trace,
	reserve_uboot,
	reserve_malloc,
	reserve_board,
	reserve_global_data,
	reserve_fdt,
	reserve_bootstage,
	reserve_bloblist,
	reserve_arch,
	reserve_stacks,
	dram_init_banksize,
	show_dram_config,
```
##2.6 为重定位准备参数
把设备树等信息拷贝到gd->xxx,然后setup_reloc把当前gd拷贝到gd->new_gd.
	reloc_fdt,
	reloc_bootstage,
	reloc_bloblist,
	setup_reloc,
最后执行jump_to_copy,直接跳进board_init_r(r指ram,不再返回)

##3 GDB实验与重定位
u-boot的elf文件位于work/evalsoc/u-boot,虽然没有后缀，但也是elf文件（取决于镜像开头的魔数）。
file ./work/evalsoc/u-boot/u-boot导入符号表
在start.S跳转board_init_f前命中断点

```gdb
Thread 5 hit Breakpoint 5, wait_for_gd_init () at /home/k/SOC_SDK/nuclei-linux-sdk/u-boot/arch/riscv/cpu/start.S:221
221		mv	a0, zero		/* a0 <-- boot_flags = 0 */
1: /x $pc = 0x8020009c
2: /x $gp = 0x801f7e50
3: /x *(gd_t *)$gp = {bd = 0x0, flags = 0x0, baudrate = 0x0, cpu_clk = 0x0, bus_clk = 0x0, pci_clk = 0x0, mem_clk = 0x0, have_console = 0x0, env_addr = 0x0, env_valid = 0x0, env_has_init = 0x0, env_load_prio = 0x0, ram_base = 0x0, ram_top = 0x0, relocaddr = 0x0, ram_size = 0x0, mon_len = 0x0, irq_sp = 0x0, start_addr_sp = 0x0, reloc_off = 0x0, new_gd = 0x0, dm_root = 0x0, dm_root_f = 0x0, uclass_root_s = {next = 0x0, prev = 0x0}, uclass_root = 0x0, timer = 0x0, fdt_blob = 0x0, new_fdt = 0x0, fdt_size = 0x0, fdt_src = 0x0, jt = 0x0, env_buf = {0x0 <repeats 32 times>}, timebase_h = 0x0, timebase_l = 0x0, malloc_base = 0x801f8000, malloc_limit = 0x0, malloc_ptr = 0x0, cur_serial_dev = 0x0, arch = {boot_hart = 0x4, firmware_fdt_addr = 0x88000000, available_harts = 0x10}, log_drop_count = 0x0, default_log_level = 0x0, log_head = {next = 0x0, prev = 0x0}, log_fmt = 0x0, processing_msg = 0x0, logc_prev = 0x0, logl_prev = 0x0, log_cont = 0x0, event_state = {spy_head = {next = 0x0, prev = 0x0}}, dmtag_list = {next = 0x0, prev = 0x0}}
(gdb) display/x $sp
4: /x $sp = 0x80200000
```
在jump_to_copy断点，会回到start.S的relocate_code
```gdb
Thread 5 hit Breakpoint 7, relocate_code () at /home/k/SOC_SDK/nuclei-linux-sdk/u-boot/arch/riscv/cpu/start.S:288
288		mv	s2, a0			/* save addr_sp */
1: /x $pc = 0x802000aa
2: /x $gp = 0x801f7e50
3: /x *(gd_t *)$gp = {bd = 0xfd76df90, flags = 0x10100, baudrate = 0x1c200, cpu_clk = 0x0, bus_clk = 0x0, pci_clk = 0x0, mem_clk = 0x0, have_console = 0x1, env_addr = 0x80250218, env_valid = 0x1, env_has_init = 0x1000, env_load_prio = 0x0, ram_base = 0x80000000, ram_top = 0xfe000000, relocaddr = 0xfdf8e000, ram_size = 0x7e000000, mon_len = 0x71100, irq_sp = 0x0, start_addr_sp = 0xfd76bb50, reloc_off = 0x7dd8e000, new_gd = 0xfd76dde0, dm_root = 0x801f8060, dm_root_f = 0x0, uclass_root_s = {next = 0x801f8b20, prev = 0x801f8050}, uclass_root = 0x801f7f08, timer = 0x0, fdt_blob = 0xfd76bb60, new_fdt = 0xfd76bb60, fdt_size = 0x2280, fdt_src = 0x2, jt = 0x0, env_buf = {0x31, 0x31, 0x35, 0x32, 0x30, 0x30, 0x0 <repeats 26 times>}, timebase_h = 0x0, timebase_l = 0x0, malloc_base = 0x801f8000, malloc_limit = 0x4000, malloc_ptr = 0xbf0, cur_serial_dev = 0x801f8b30, arch = {boot_hart = 0x4, firmware_fdt_addr = 0x88000000, available_harts = 0x10}, log_drop_count = 0x2, default_log_level = 0x6, log_head = {next = 0x801f8020, prev = 0x801f8020}, log_fmt = 0x20, processing_msg = 0x0, logc_prev = 0x8d, logl_prev = 0x7, log_cont = 0x0, event_state = {spy_head = {next = 0x0, prev = 0x0}}, dmtag_list = {next = 0x801f7ff0, prev = 0x801f7ff0}}
4: /x $sp = 0x801fff70
```
在start.S会跳转到board_init_r
```asm
/*
 * jump to it ...
 */
	jr	t4			/* jump to board_init_r() */
#endif /* !defined(CONFIG_SPL_BUILD) */
```
日志如下：
```gdb
Thread 5 hit Breakpoint 8, relocate_secondary_harts () at /home/k/SOC_SDK/nuclei-linux-sdk/u-boot/arch/riscv/cpu/start.S:425
425		jr	t4			/* jump to board_init_r() */
1: /x $pc = 0x80200196
2: /x $gp = 0x801f7e50
3: /x *(gd_t *)$gp = {bd = 0xfd76df90, flags = 0x10100, baudrate = 0x1c200, cpu_clk = 0x0, bus_clk = 0x0, pci_clk = 0x0, mem_clk = 0x0, have_console = 0x1, env_addr = 0x80250218, env_valid = 0x1, env_has_init = 0x1000, env_load_prio = 0x0, ram_base = 0x80000000, ram_top = 0xfe000000, relocaddr = 0xfdf8e000, ram_size = 0x7e000000, mon_len = 0x71100, irq_sp = 0x0, start_addr_sp = 0xfd76bb50, reloc_off = 0x7dd8e000, new_gd = 0xfd76dde0, dm_root = 0x801f8060, dm_root_f = 0x0, uclass_root_s = {next = 0x801f8b20, prev = 0x801f8050}, uclass_root = 0x801f7f08, timer = 0x0, fdt_blob = 0xfd76bb60, new_fdt = 0xfd76bb60, fdt_size = 0x2280, fdt_src = 0x2, jt = 0x0, env_buf = {0x31, 0x31, 0x35, 0x32, 0x30, 0x30, 0x0 <repeats 26 times>}, timebase_h = 0x0, timebase_l = 0x0, malloc_base = 0x801f8000, malloc_limit = 0x4000, malloc_ptr = 0xbf0, cur_serial_dev = 0x801f8b30, arch = {boot_hart = 0x4, firmware_fdt_addr = 0x88000000, available_harts = 0x10}, log_drop_count = 0x2, default_log_level = 0x6, log_head = {next = 0x801f8020, prev = 0x801f8020}, log_fmt = 0x20, processing_msg = 0x0, logc_prev = 0x8d, logl_prev = 0x7, log_cont = 0x0, event_state = {spy_head = {next = 0x0, prev = 0x0}}, dmtag_list = {next = 0x801f7ff0, prev = 0x801f7ff0}}
4: /x $sp = 0xfd76bb50
```
si完成跳转，这里没有符号表
```gdb
(gdb) si
0x00000000fdfa2bf4 in ?? ()
1: /x $pc = 0xfdfa2bf4
2: /x $gp = 0x801f7e50
3: /x *(gd_t *)$gp = {bd = 0xfd76df90, flags = 0x10100, baudrate = 0x1c200, cpu_clk = 0x0, bus_clk = 0x0, pci_clk = 0x0, mem_clk = 0x0, have_console = 0x1, env_addr = 0x80250218, env_valid = 0x1, env_has_init = 0x1000, env_load_prio = 0x0, ram_base = 0x80000000, ram_top = 0xfe000000, relocaddr = 0xfdf8e000, ram_size = 0x7e000000, mon_len = 0x71100, irq_sp = 0x0, start_addr_sp = 0xfd76bb50, reloc_off = 0x7dd8e000, new_gd = 0xfd76dde0, dm_root = 0x801f8060, dm_root_f = 0x0, uclass_root_s = {next = 0x801f8b20, prev = 0x801f8050}, uclass_root = 0x801f7f08, timer = 0x0, fdt_blob = 0xfd76bb60, new_fdt = 0xfd76bb60, fdt_size = 0x2280, fdt_src = 0x2, jt = 0x0, env_buf = {0x31, 0x31, 0x35, 0x32, 0x30, 0x30, 0x0 <repeats 26 times>}, timebase_h = 0x0, timebase_l = 0x0, malloc_base = 0x801f8000, malloc_limit = 0x4000, malloc_ptr = 0xbf0, cur_serial_dev = 0x801f8b30, arch = {boot_hart = 0x4, firmware_fdt_addr = 0x88000000, available_harts = 0x10}, log_drop_count = 0x2, default_log_level = 0x6, log_head = {next = 0x801f8020, prev = 0x801f8020}, log_fmt = 0x20, processing_msg = 0x0, logc_prev = 0x8d, logl_prev = 0x7, log_cont = 0x0, event_state = {spy_head = {next = 0x0, prev = 0x0}}, dmtag_list = {next = 0x801f7ff0, prev = 0x801f7ff0}}
4: /x $sp = 0xfd76bb50
```
根据reloc_off重新载入符号表，就可以看到board_init_r的信息了。
```gdb
symbol-file -o 0x7dd8e000 ./work/evalsoc/u-boot/u-boot
(gdb) n
781		gd = new_gd;
(gdb) n
783		gd->flags &= ~GD_FLG_LOG_READY;

```
#4 UBOOT重定位
##4.1 U-Boot 明明已经在 DDR 中运行，为什么还要重定位？
uboot被freeloader搬运进DDR的低区0x80200000，在搬运镜像文件时，为了保证低区内存连续，防止自身被覆盖，先把自己搬运到内存顶部（重定位），然后在board_init_r中搬运内核镜像。
##4.2 谁决定重定位目标地址？
global data.
gd_t结构体中的ram_size,ram_top,以及relocaaddr等参数决定重定位目标地址。
##4.3 代码是如何复制过去的？
在start.S,pc从board_init_f跳转到这个位置后，会执行copy_loop
从_start（源码开始地址）到_bss_start(源码结束地址)进行循环拷贝。
**数据段开始的地方，就是代码段结束的地方？**

##4.4 如何处理因地址变化而需要修正的指针？
编译器链接时生成.rela.dyn清单，运行时会根据reloc_off解决指针修正问题。
**reloc_off也是我们重载符号表时的偏移**
大部分指令寻址（如jal）是pc相对寻址，不需要修改
内存中的绝对地址指针（如函数指针表init_qequence_r[]），链接时相对于旧地址(0x80200000)，需要修改
```asm
/*
 * Update dynamic relocations after board_init_f
 */
fix_rela_dyn:
	la	t1, __rel_dyn_start
	la	t2, __rel_dyn_end
	beq	t1, t2, clear_bss
	add	t1, t1, t6		/* t1 <- rela_dyn_start in RAM */
	add	t2, t2, t6		/* t2 <- rela_dyn_end in RAM */
```
##4.5 BSS 在什么时候清零？
位于start.S
```asm
clear_bss:
	la	t0, __bss_start		/* t0 <- rel __bss_start in FLASH */
	add	t0, t0, t6		/* t0 <- rel __bss_start in RAM */
	la	t1, __bss_end		/* t1 <- rel __bss_end in FLASH */
	add	t1, t1, t6		/* t1 <- rel __bss_end in RAM */
	beq	t0, t1, relocate_secondary_harts
```
##4.6 重定位完成后如何进入 board_init_r()？
位于start.s,注意跳转前准备的参数a0和a1.
```asm
*
 * We are done. Do not return, instead branch to second part of board
 * initialization, now running from RAM.
 */
call_board_init_r:
	jal	invalidate_icache_all
	jal	flush_dcache_all
	la	t0, board_init_r        /* offset of board_init_r() */
	add	t4, t0, t6		/* real address of board_init_r() */
/*
 * setup parameters for board_init_r
 */
	mv	a0, s3			/* gd_t */
	mv	a1, s4			/* dest_addr */
```

##P0
Task 1：梳理实际启动链（30 min）
根据 SDK、启动日志和烧录脚本，确认：
- [x] 上电后首先运行的是哪个 CPU？

cpu hartID:0
- [ ] N300 执行的固件是什么？
- [ ] Freeloader 由哪个 CPU 执行？
- [ ] 谁负责 DDR 初始化？
- [ ] 谁负责释放 UX900 的复位？
- [ ] OpenSBI、U-Boot 和 DTB 从哪里加载？
不要预设 P0 与 QEMU 有完全相同的启动链。
Task 2：分析 Freeloader 的平台差异（40 min）
如果有对应源码，重点关注：
- 时钟及复位初始化。
- DDR 初始化调用位置。
- Flash、SD 卡等启动介质的读取。
- 固件镜像的加载地址。
- 向 OpenSBI 交接控制权的方式。
不深入 DDR PHY 的训练算法和具体寄存器配置。
Task 3：快速通过 OpenSBI（15 min）
利用已有启动日志进行对照。
参数	QEMU	P0
Firmware Base	0x80000000	0x00000000
Next Address	0x80200000	0x00200000
Next Arg1	0x88000000	0x08000000
Next Mode	S-mode	S-mode
这里有一个值得注意的现象，三个地址之间都相差 0x80000000。可以调查一下两套平台的物理内存映射和构建配置。

不再重复研究 mret、sbi_scratch 和选举机制。
Task 4：进入 U-Boot（30 min）
执行之前安排的串口实验：
version
bdinfo
printenv

验证真实硬件上的内存布局和重定位结果。
