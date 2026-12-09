# Nuclei Linux BSP 前置知识手册

> 配套文档：`NUCLEI_BSP_STUDY_PLAN.md`（下称"主文档"）。主文档回答"这个仓库怎么跑、怎么改、怎么调"，
> 本手册回答"读懂它需要哪些背景知识"。
>
> 约定：`PA` = 物理地址，`VA` = 虚拟地址；`$` 开头是 host 命令，`#` 开头是 guest（QEMU 里的 Linux）命令；
> 标"实测"的数字都来自当前工作区 `work/evalsoc/`，括号里给出复现命令。

## 0. 怎么用这份手册

### 0.1 三条使用建议

1. **不必按顺序读**。先扫目录，遇到主文档里不认识的词再回来查。
2. 每节末尾的「对应主文档」告诉你去做哪个实验——**看十遍不如断点停一次**。
3. 每节的「常见误解」是高发坑，做 Lab 之前先读一遍。

### 0.2 主文档 ↔ 本手册对照表

| 主文档 | 你会用到的前置知识 | 本手册章节 |
| --- | --- | --- |
| §1 构建系统 / §1.3.1 `disk.img` | Makefile 规则与时间戳、交叉编译、ELF/链接 | §4 |
| §2 五级启动链 | 复位取指、XIP、MMIO、RISC-V 特权级、SBI、uImage、DTB | §1、§2、§5 |
| §2.1.1 "内嵌三个镜像" | `.incbin`、链接脚本、段与符号 | §4.3、§4.4 |
| §3 QEMU 调试 | GDB 原理、断点/单步、符号文件、MMU 与地址 | §3、§6 |
| Lab 1~3 | 静态链接、SD 卡/mtools、DTS bootargs、initramfs | §4.5、§5.4、§5.6、§7.8、§9.3 |
| Lab 4~5 | 设备树匹配、SPI 分层、驱动 probe | §5.5、§7.4~7.6 |
| Lab 6~7 | OpenSBI 启动、U-Boot 脚本 | §5.1~5.4 |
| Lab 8~9 | 异常分类、PMP、断点实现、UART | §2.5~2.6、§6.4、§9.1 |
| §5 排障 | 块设备 vs MTD、三层定位 | §7.5、§9.1~9.2 |

### 0.3 一张图记住所有名词

```
上电
 │  PC = 复位向量（硬件决定，QEMU 上实测 0x1004）
 ▼
L1 freeloader   flash XIP，PA 0x20000000   裸机汇编，无 MMU、无 OS
 │  把 OpenSBI / U-Boot / DTB 从 flash 拷到 DDR，然后跳
 ▼
L2 OpenSBI      M 模式，PA 0x80000000      固件：PMP/定时器/中断/串口
 │  mret 到 S 模式，a0 = hartid，a1 = DTB
 ▼
L3 U-Boot       S 模式，PA 0x80200000      bootloader：读 SD 卡 FAT，加载内核
 │  bootm：解压 uImage → 跳到 entry
 ▼
L4 Linux        PA 0x80400000 起跑，链接在 VA 0xffffffff80000000
 │  建页表 → 开 MMU → start_kernel → 驱动 probe → 展开 initramfs
 ▼
L5 /init (busybox) → login shell
```

把**三个地址空间**分清，主文档 80% 的困惑就没了：

| 地址空间 | 谁在用 | 本仓库例子 |
| --- | --- | --- |
| flash 的物理地址 | freeloader 及其内嵌的镜像 | `0x20000000` |
| DDR 的物理地址 | 启动阶段（MMU 关闭）的 OpenSBI / U-Boot / 内核 | `0x80000000`、`0x80200000`、`0x80400000` |
| 内核虚拟地址 | MMU 打开后的 Linux（含用户进程） | `0xffffffff80000000`、`0xff60000000000000` |

---

## 1. 一台计算机怎么"醒过来"

### 1.1 复位后 CPU 只认识两样东西：PC 和取指

上电时 CPU 里没有"操作系统"这个概念，它只会：**从 PC 指向的地址取一条指令，执行，PC 前进**。
PC 的初值由 SoC 硬件决定，软件改不了。本仓库在 QEMU 上实测的复位向量是 `0x1004`
（主文档 §3.3 断点阶梯的第一级）：

```gdb
(gdb) info registers pc
pc   0x1004  0x1004
```

> 这也解释了为什么第一级断点必须写 `break *0x1004` 而不是 `break _start`：
> **复位那一刻没有任何符号表**，只能给裸地址。

### 1.2 谁把 freeloader 放进 flash？

| 场景 | 镜像怎么进 flash | 谁负责 |
| --- | --- | --- |
| QEMU | `-bios work/evalsoc/freeloader/freeloader.elf` | QEMU 的 ELF loader，按段的 **LMA** 装载 |
| 真板 | `make upload_freeloader` | 调试器/烧录器写 SPI flash |

"按 LMA 装载"是后面所有镜像的通用规则：ELF 每个 `PT_LOAD` 段同时写了链接地址 `p_vaddr`
和加载地址 `p_paddr`。freeloader 两者相同：

```console
$ readelf -l work/evalsoc/freeloader/freeloader.elf | head -12
  LOAD  0x0000000000001000  0x0000000020000000  0x0000000020000000
        0x00000000000ae8c0  0x00000000000ae8c0  R E  0x1000
```

`FileSiz = 0xae8c0 = 714,944` 字节，正好是 `freeloader.bin` 的大小
（`ls -l work/evalsoc/freeloader/freeloader.bin`，主文档 §2.1.1 有完整推导）。

> 反过来，**`p_vaddr ≠ p_paddr` 的情况**正是内核：ELF 的入口是 `0xffffffff80000000`，
> U-Boot 却把它放到物理 `0x80400000`。为什么这样也能跑，见 §3.4 与 §4.2。

### 1.3 XIP：代码为什么能在 flash 上"原地执行"

**XIP = eXecute In Place（原地执行）**：存储器被直接映射进地址空间、且支持随机读，
CPU 取指时不需要先把内容搬到 RAM。

| 存储器 | 能 XIP 吗 | 原因 |
| --- | --- | --- |
| NOR flash / ROM | 能 | 随机读，接口像内存（本仓库 flash 映射在 `0x20000000`） |
| NAND flash / SD 卡 | 不能 | 按块读写、有坏块/控制器协议，必须先读进 RAM |

本仓库的两条"证据"：

1. QEMU 参数 `-M nuclei_evalsoc,download=flashxip` —— 把 flash 当成可执行区域；
2. `freeloader/linker.lds` **只有 `.text` 一个段**，没有 `.data`/`.bss`：

```ld
SECTIONS {
  .text : {
    KEEP (*(.text))
    ...
    KEEP (*(.sbipayload))     /* OpenSBI 二进制 */
    ...
  } >flash
}
```

这带来一个新手常忽略的约束：**freeloader 没有可写全局变量**。它需要"变量"时，
直接写到 DDR 的固定地址（`0x80101000` 的 boot flag / SMP flag / reboot 计数，
见 `freeloader.S:26-29`），而不是 `.data`。

> 这也顺手解释了主文档 §2.1.1：`.incbin` 把三个镜像塞进 `.text`，
> 所以 freeloader 的"代码段"里 99% 是别人的二进制。

### 1.4 MMIO：用普通 load/store 操作硬件寄存器

CPU 访问外设不靠特殊指令，而是把外设寄存器**映射到物理地址**（Memory-Mapped I/O）。
读 UART 的"发送寄存器"就是一次 `sb`（store byte）。

本仓库 DTS（`conf/evalsoc/nuclei_rv64imafdc.dts`）里的真实地址：

| 外设 | 物理地址 | DTS 行号 | 作用 |
| --- | --- | --- | --- |
| UART0 | `0x10013000` | 478-486 | 串口（`ttyNUC0`） |
| UART1 | `0x10023000` | 488-497 | 第二个串口（`status = "disabled"`） |
| PLIC | `0x1c000000` | 445 | 外部中断控制器 |
| CLINT | `0x18031000` | 462-476 | 定时器 / 核间软中断（**M 模式专属**，见 §2.6） |
| sysrst | `0x18030ff0` | 566-569 | 复位控制 |
| SPI0/SPI2 | `0x10014000` / `0x10034000` | 499 / 520 | flash 与 SD 卡 |

写 MMIO 的三个纪律：

1. **宽度必须对**：该写 32 位的寄存器不要用 8 位写（会只写一部分或触发总线错误）；
2. **不能被优化**：C 里要 `volatile`（或 Linux 的 `readl()/writel()`），否则编译器可能把"重复读"合并；
3. **读可能有副作用**：很多寄存器"读一次就清中断标志"，别为了调试乱读。

### 1.5 为什么要五级启动，而不是一步到位

| 级 | 新增的能力 | 为什么不能省 |
| --- | --- | --- |
| L1 freeloader | 把镜像从 flash 搬到 DDR，建立最初的执行环境 | 复位后只有 flash 可读，DDR 还没被用起来 |
| L2 OpenSBI | 在 M 模式提供 SBI 服务（定时器、IPI、串口、复位），并用 PMP 隔离 | Linux 运行在 S 模式，碰不到 M 模式 CSR |
| L3 U-Boot | 文件系统（FAT）、镜像格式（uImage）、交互式 shell、升级 | 内核不会自己去读 SD 卡上的文件 |
| L4 Linux | 页表、进程、驱动、文件系统 | 真正的操作系统 |
| L5 init | 用户空间服务 | 内核只负责启动第一个进程 |

真实板上的 L1 还要初始化 PLL/DDR（本 SoC 的 DDR 由硬件或前级搞定，所以 freeloader 直接开始搬）。
**QEMU 也老老实实跑完这五级**，是为了让同一套镜像能直接上板——这也是 BSP 的学习价值所在。

### 1.6 串口是启动阶段唯一的"眼睛"

L1~L3 没有文件系统、没有 `printf`，想让世界知道"我走到哪了"，只能往 UART 寄存器写字节。
QEMU 的 `-nographic` 把 guest 串口接到你的终端：

| 操作 | 作用 |
| --- | --- |
| `Ctrl-A` 然后 `X` | 退出 QEMU |
| `Ctrl-A` 然后 `C` | 进入 QEMU monitor（`info registers`、`system_reset`） |

> 常见误解："断点命中时串口应该已经打印了"。不一定——停在**第一条指令**时，
> UART 还没初始化，缓冲区里什么都没有。主文档 Lab 8 的验收题就是这个。

**对应主文档**：§2.0 全景图、§3.3 断点阶梯。

---

## 2. RISC-V 速成（只讲主文档用得到的）

### 2.1 `rv64imafdc` 是什么：ISA 字符串与 ABI

RISC-V 的名字 = **位宽 + 扩展字母**。本仓库 DTS 写的 CPU 是（`dts:52`）：

```
riscv,isa = "rv64imafdc_zicbom_svpbmt_sstc_sscofpmf";
```

| 片段 | 含义 | 为什么需要 |
| --- | --- | --- |
| `rv64` | 64 位（XLEN=64），`long`/指针都是 8 字节 | 决定寄存器宽度、地址空间 |
| `i` | 基础整数指令（必选） | add/load/store/branch… |
| `m` | 乘除法 | 编译器生成 `mul/div` |
| `a` | 原子指令（`lr/sc/amoswap`） | 自旋锁、无锁数据结构 |
| `f` / `d` | 单精度 / 双精度浮点 | `double` 用 FP 寄存器传参 |
| `c` | 压缩指令（16 位编码） | 省代码体积，反汇编里常见 `c.` 前缀 |
| `zicbom` | cache block 管理指令 | DMA 前后清/刷 cache |
| `svpbmt` | 页表项里带 cache 属性位 | 把 MMIO 标成 non-cacheable |
| `sstc` | S 模式直接写 `stimecmp` | 内核不用每次定时器都 ecall |
| `sscofpmf` | 性能计数器溢出中断 | `perf` |

**ABI** 是"函数调用时参数怎么传、寄存器谁保存"的约定。本仓库工具链是 `riscv64-unknown-linux-gnu`，
默认 ABI 为 **lp64d**（long/pointer 64 位，`double` 走浮点寄存器）。

> 常见误解：`-march`/`-mabi` 可以随便填。不行——**内核、驱动、用户程序必须用兼容的 ABI 编译**，
> 否则链接能过、运行就炸（参数在错误的寄存器里）。所以 BSP 里所有组件统一用同一个
> `$(CROSS_COMPILE)`（`Makefile:151`）。

### 2.2 32 个通用寄存器与函数调用约定

| 编号 | ABI 名 | 别名/用途 | 调用时谁负责保存 |
| --- | --- | --- | --- |
| x0 | `zero` | 恒为 0（写它无效） | — |
| x1 | `ra` | 返回地址 | 调用者（若要继续用） |
| x2 | `sp` | 栈指针（必须 16 字节对齐） | 被调用者 |
| x3 | `gp` | 全局指针（`small data` 优化用） | — |
| x4 | `tp` | 线程指针（Linux 存 `current`/TLS） | — |
| x5-7 | `t0-t2` | 临时寄存器 | 调用者 |
| x8 | `s0/fp` | 保存寄存器 / 帧指针 | 被调用者 |
| x9 | `s1` | 保存寄存器 | 被调用者 |
| x10-17 | `a0-a7` | 函数参数 / 返回值（`a0-a1`） | 调用者 |
| x18-27 | `s2-s11` | 保存寄存器 | 被调用者 |
| x28-31 | `t3-t6` | 临时寄存器 | 调用者 |

栈帧长这样（RISC-V 的栈向低地址增长）：

```
高地址
   ┌────────────────────┐
   │ 调用者的栈帧        │
   ├────────────────────┤
   │ 溢出参数 / 临时保存 │
   │ 保存的 ra           │
   │ 保存的 s0 (旧 fp)   │ ← 新 fp
   │ 局部变量            │
   └────────────────────┘ ← sp（16 字节对齐）
低地址
```

`bt`（backtrace）就是沿着这条链走：有帧指针时读 `fp` 链；没有帧指针（内核默认 `-fomit-frame-pointer`）
时，GDB 靠 **DWARF 调试信息里的 CFI 规则**（`.eh_frame`）推算每一层的 `ra` 和 `sp`。
这解释了两件事：

- 为什么 `vmlinux` 要带 `-g` 才能在热附加时 `bt` 出漂亮的调用栈；
- 为什么栈被踩坏后 `bt` 会显示 `#1 0x0 in ?? ()` 之类的胡话。

### 2.3 必会指令（配本仓库真实反汇编）

| 指令 | 作用 | 一句话记忆 |
| --- | --- | --- |
| `lui rd, imm` | `rd = imm << 12` | 装载高 20 位 |
| `auipc rd, imm` | `rd = pc + (imm << 12)` | **PC 相对**，位置无关代码的基础 |
| `addi rd, rs, imm` | `rd = rs + imm` | 立即数加减 |
| `la rd, sym` | 取符号地址 | 由 `auipc+addi`（medany）或 `lui+addi`（medlow）展开 |
| `li rd, imm` | 装载任意常量 | 汇编器按需展开成多条 |
| `csrr rd, csr` / `csrw csr, rs` | 读/写 CSR | 操作特权寄存器（`mstatus`/`satp`…） |
| `csrci csr, imm` | 清 CSR 的某些位 | `csrci mstatus, 8` = 关 M 模式中断 |
| `ecall` | 主动陷入（系统调用/SBI） | 用户→内核，S→M |
| `ebreak` | 断点陷入 | 调试器软件断点的"陷门" |
| `mret` / `sret` | 从 M/S 模式异常返回 | 恢复特权级并跳到 `mepc`/`sepc` |
| `wfi` | 等中断（省电） | idle 循环里就是它 |
| `fence` / `fence.i` | 内存序 / 指令流同步 | 改完代码要 `fence.i` |
| `sfence.vma` | 刷 TLB | 改页表后必须做 |
| `ld/sd`、`lw/sw`、`lb/sb` | 访存 | 8/4/1 字节 |

freeloader 的前 11 条指令（`objdump -d ... --start-address=0x20000000` 实测）：

```asm
20000000: csrci  mstatus,8        # 关 M 模式全局中断（刚上电，先别被打断）
20000004: auipc  t0,0x0           # t0 = 当前 PC
20000008: addi   t0,t0,764        # t0 = 0x20000300（_try_smp_fail，trap 入口）
2000000c: csrw   mtvec,t0         # 设置 trap 向量
20000010: csrr   t0,mcfg_info     # 读 Nuclei 自定义 CSR：内核信息
20000014: lui    t1,0x10
20000016: and    t0,t0,t1
2000001a: bnez   t0,2000002a      # 根据位判断走哪条初始化路径
2000001e: csrr   t0,mirgb_info    # 读内存区域信息
20000022: srai   t0,t0,0x4
20000026: slli   t0,t0,0x4        # 对齐到 16 字节
```

看懂这段只需要三件事：`csr*` 在操作特权寄存器、`auipc+addi` 是位置无关的取地址、
`mtvec` 是"出事之后跳哪"。

> 反汇编命令（和主文档一致）：
> `work/evalsoc/buildroot_initramfs/host/bin/riscv64-unknown-linux-gnu-objdump -d work/evalsoc/freeloader/freeloader.elf --start-address=0x20000000 --stop-address=0x20000040`
> （该工具不在默认 `PATH` 里；`export PATH=$PATH:work/evalsoc/buildroot_initramfs/host/bin` 后可以直接写 `riscv64-unknown-linux-gnu-objdump`。）

### 2.4 三个特权级、CSR 与 `mret`

| 级别 | 谁在跑 | 能碰什么 |
| --- | --- | --- |
| **M**（Machine） | OpenSBI（`fw_jump`） | 全部 CSR、PMP、物理地址 |
| **S**（Supervisor） | U-Boot、Linux 内核 | `s*` CSR、页表（`satp`）、受 PMP 限制 |
| **U**（User） | 你的 `hello`、busybox | 只能通过 `ecall` 进内核 |

为什么要有 M 模式？因为**平台必须有一个比操作系统权限更高的"看门人"**：它配置 PMP、
掌管定时器与复位、在操作系统跑飞时还能干预。这就是 OpenSBI 存在的意义。

常用 CSR（本手册只列会遇到的）：

| CSR | 作用 | 谁用 |
| --- | --- | --- |
| `mstatus` | 全局中断使能 `MIE`、上一级特权 `MPP`、`MPIE` | M |
| `mepc` / `sepc` | 出事时保存的 PC / `xret` 返回到哪 | M / S |
| `mtvec` / `stvec` | trap 入口地址（direct 或 vectored） | M / S |
| `mcause` / `scause` | 为什么陷入（异常号/中断号） | M / S |
| `mtval` / `stval` | 出错的地址或指令 | M / S |
| `satp` | 页表根地址 + 分页模式（MODE 字段） | S |
| `pmpcfg0..` / `pmpaddr0..` | 物理内存保护条目 | M |
| `mie`/`mip`、`sie`/`sip` | 中断使能/挂起 | M / S |

访问规则很简单：**S 模式读 `mstatus` 会触发 illegal instruction（cause 2）**。
所以 Linux 想知道"我在哪个 hart、定时器怎么设"，只能通过 SBI 求 OpenSBI 代办。

`mret` 是 M 模式的"返回"指令，它一次做四件事：

```
PC        ← mepc
特权级    ← mstatus.MPP
mstatus.MIE ← mstatus.MPIE
mstatus.MPP ← U（最低特权）
```

OpenSBI 就是这样把控制权交给 U-Boot 的（`opensbi/lib/sbi/sbi_hart.c:768-839`）：

```
mepc   = 下一级的入口地址（U-Boot 的 _start）
MPP    = S
a0     = hartid          ← 约定：第一个参数是 hart id
a1     = 设备树地址       ← 约定：第二个参数是 DTB
mret
```

> 记住 `a0/a1` 这个约定：后面你在 U-Boot、内核入口看到的 `a0/a1` 就是它们，
> 不是"随便放的寄存器"。

### 2.5 异常、中断与 SBI：S 模式怎么求 M 模式办事

**同步异常**由当前指令引起（缺页、非法指令、断点）；**异步中断**来自外部（定时器、串口）。
两者共用一套 trap 机制，用 `scause/mcause` 的最高位区分：

| `scause` | 类型 | 典型来源 |
| --- | --- | --- |
| 2 | 同步：非法指令 | S 模式读 `mstatus` |
| 3 | 同步：断点 | `ebreak`（软件断点） |
| 5 | 同步：load access fault | **PMP 拒绝**（§2.6） |
| 7 | 同步：store access fault | 写只读/被保护区域 |
| 8 / 9 / 11 | 同步：`ecall` from U/S/M | 系统调用 / SBI |
| 12 / 13 / 15 | 同步：指令/读/写**页错误** | 页表缺页（MMU） |
| 最高位=1 + 5 | 中断：S 模式定时器 | CLINT / `stimecmp` |
| 最高位=1 + 9 | 中断：S 模式外部中断 | PLIC |

trap 的处理流程（硬件 + 软件各一半）：

```
1. 硬件：scause=原因, sepc=出错指令地址, stval=出错地址
2. 硬件：PC ← stvec（S）或 mtvec（M）
3. 软件：保存现场 → 按 cause 分派 → 处理 → sret/mret 回到 sepc
```

**delegation（委托）**：M 模式可以把"该由 S 处理"的异常/中断写进 `medeleg/mideleg`，
这样用户态缺页、S 模式定时器中断就不会每次都惊动 OpenSBI。

**SBI（Supervisor Binary Interface）** 是 S→M 的"系统调用接口"：

```asm
li  a7, 1          # 扩展号：0x01 = console_putchar（legacy 扩展）
li  a0, 'A'
ecall              # 陷入 M 模式，OpenSBI 打印一个字符
```

| 功能 | a7（扩展号） | 出处 |
| --- | --- | --- |
| 输出一个字符 | `0x01` | `opensbi/include/sbi/sbi_ecall_interface.h:17` |
| 读一个字符 | `0x02` | 同上 :18 |
| 关机 | `0x08` | 同上 :24 |

所以内核启动最早的 `earlycon=sbi`（`dts:33`）就是**不依赖 UART 驱动**、直接 ecall 打印；
等 `nuclei_uart` 驱动 probe 成功，才切换成 `console=ttyNUC0`。

### 2.6 PMP：为什么 `devmem 0x1803bff8` 一定 fault

**PMP（Physical Memory Protection）** 是 M 模式给 S/U 模式画的"物理地址围栏"：
每个条目指定一段地址和 `R/W/X` 权限，S/U 访问不匹配任何条目 → **拒绝**（M 模式默认不受限）。

本仓库的实证：OpenSBI 把 CLINT 区域登记成 **M 模式专属**（`opensbi/lib/utils/timer/aclint_mtimer.c:233-244`）：

```c
sbi_domain_root_add_memrange(mt->mtimecmp_addr - clint_offset_quirk,
        mt->mtime_size + mt->mtimecmp_size, MTIMER_REGION_ALIGN,
        (SBI_DOMAIN_MEMREGION_MMIO |
         SBI_DOMAIN_MEMREGION_M_READABLE |     /* 只有 M 可读 */
         SBI_DOMAIN_MEMREGION_M_WRITABLE));    /* 只有 M 可写 */
```

于是 S 模式的 Linux 读 `0x1803bff8`（落在 CLINT 的 64 KiB 窗口内，`dts:462-466`）时：

```
Linux(S) --load--> PMP 拒绝 --> 陷入 M（mcause=5）
        --> OpenSBI 转发给 S --> Linux 看到 scause=5
        --> do_trap_load_fault()（traps.c:182）--> 打印 "load access fault" --> 进程收 SIGSEGV
```

**关键区分**（主文档 Lab 8 的坑就在这）：

| 现象 | 硬件原因 | `scause` | Linux 处理函数 |
| --- | --- | --- | --- |
| `devmem 0x1803bff8` | **PMP** 拒绝（CLINT 是 M-only） | 5（access fault） | `do_trap_load_fault()` |
| 访问未映射的虚拟地址 | 页表项 `V=0` | 13（page fault） | `do_page_fault()` |
| 写只读页 | 页表项 `W=0` | 15（page fault） | `do_page_fault()` |

> 一句话：**PMP 错误不是缺页**。缺页可以修（补映射），PMP 越权只能改固件配置。
>
> 顺带解释：`devmem 0x10013000`（UART0）能正常读，因为 OpenSBI 的 root domain 有一条
> "允许一切"的兜底 region（`opensbi/lib/sbi/sbi_domain.c:774-781`，S/U 可读可写可执行），
> 而 CLINT 的 M-only region 更具体、优先生效；
> 而 GDB 能 `x` 到 CLINT，是因为调试访问走 QEMU 内部路径，**不等于 guest 自己能读**。

**对应主文档**：§2.3（各级源码入口）、Lab 8（断点阶梯 + 热附加）。

---

## 3. 内存与地址空间：MMU 到底做了什么

### 3.1 为什么需要 MMU

没有 MMU 时，CPU 发出的地址就是物理地址：谁都能改别人的数据，也没法"假装内存比实际大"。
MMU（Memory Management Unit）在 CPU 和总线之间加了一层**地址翻译 + 权限检查**：

| 没有 MMU 的世界 | MMU 提供的解法 |
| --- | --- |
| 任何代码都能写任何物理地址 | 页表里没有映射 → 缺页；权限位 `W=0` → 写保护 |
| 程序必须知道自己被加载到哪 | 每个进程可以有相同的虚拟地址布局 |
| 物理内存不够就没办法 | 把不用的页换出，VA 不变 |
| 内核和用户共享一个地址空间 | 高半区给内核、低半区给用户，用户态默认碰不到内核页 |

代价是：**每次访存都要多一次（或多次）查表**——所以有了 TLB（§3.6）。

### 3.2 Sv39 三级页表怎么走

本仓库的 CPU 支持 Sv39/Sv48/Sv57（guest 里 `/proc/cpuinfo` 实测 `mmu : sv57`），
下面用最经典的 **Sv39** 讲原理，多一级只是多一次索引。

Sv39 的虚拟地址只用了低 39 位，切成 4 段：

```
VA:  63      39 38      30 29      21 20      12 11        0
     [ 符号扩展 ] [ VPN[2] 9b ] [ VPN[1] 9b ] [ VPN[0] 9b ] [ offset 12b ]
```

- 每级页表 512 项 × 8 字节 = 4 KiB（正好一页）；
- 9 + 9 + 9 + 12 = 39 位；
- `satp` 寄存器告诉硬件"根页表在哪、用哪种模式"：

| `satp` 字段 | 位 | 含义 |
| --- | --- | --- |
| MODE | 63:60 | `0`=Bare（关 MMU）、`8`=Sv39、`9`=Sv48、`10`=Sv57 |
| ASID | 59:44 | 地址空间 ID（切换进程时避免全刷 TLB） |
| PPN | 43:0 | 根页表的物理页号（物理地址 >> 12） |

一次翻译的过程：

```
satp.PPN ──► 根页表 ──VPN[2]──► 二级页表 ──VPN[1]──► 三级页表 ──VPN[0]──► 物理页
                                                                          + offset
                                                                            │
                                                                            ▼
                                                                       最终物理地址
```

页表项（PTE）的低 10 位是权限，其余是物理页号：

| 位 | 名称 | 含义 |
| --- | --- | --- |
| 0 | `V` | 有效（0 = 这项没用，访问即缺页） |
| 1/2/3 | `R`/`W`/`X` | 可读/可写/可执行 |
| 4 | `U` | 用户页（U 模式可访问） |
| 5 | `G` | 全局页（刷 TLB 时保留） |
| 6/7 | `A`/`D` | 访问过 / 脏（硬件或软件维护） |
| 53:10 | PPN | 下一级页表或最终物理页的页号 |

两个容易忽略的点：

1. **`R=0` 且 `X=0` 的 PTE 不是叶子**，它指向下一级页表；
2. **大页**：在二级页表就结束 = 2 MiB 页，在根页表就结束 = 1 GiB 页（内核镜像映射常用大页，省 TLB）。

当 `V=0` 或权限不符，硬件产生**页错误**（cause 12/13/15），Linux 的 `do_page_fault()`
（`linux/arch/riscv/mm/fault.c`，入口在 `traps.c:336`）决定是补映射、写时复制，还是给进程发 `SIGSEGV`。

### 3.3 为什么内核地址是 `0xffffffff80000000`（"为什么是 0xFFFFF 开头"）

三个事实叠在一起，答案就只有这一个：

**事实 1：硬件只翻译低 39 位，高位必须"符号扩展"。**
Sv39 规定 VA 的 bit 63:39 必须全部等于 bit 38，否则地址非法（non-canonical），取指/访存直接 fault。
所以合法地址只有两段：

```
低半区（bit38=0，高位全 0）：0x0000000000000000 ~ 0x0000003fffffffff   ← 用户空间
高半区（bit38=1，高位全 1）：0xffffffc000000000 ~ 0xffffffffffffffff   ← 内核空间
```

例：`0x0000008000000000` 的 bit39=1、bit38=0，高位既不全是 0 也不全是 1 → **非法地址**。
这就是"0xFFFFF 开头"的根本原因：**内核必须待在高半区，高半区的地址天然以 0xffff… 开头**。

**事实 2：内核选择待在高半区的最顶端，留出 2 GB 给镜像和 BPF。**
源码写得很直白（`linux/arch/riscv/include/asm/pgtable.h:19-23`）：

```c
#define ADDRESS_SPACE_END   (UL(-1))                      /* 0xffffffffffffffff */
#ifdef CONFIG_64BIT
/* Leave 2GB for kernel and BPF at the end of the address space */
#define KERNEL_LINK_ADDR    (ADDRESS_SPACE_END - SZ_2G + 1)
```

算一下：`0xffffffffffffffff - 0x80000000 + 1 = 0xffffffff80000000`。

**事实 3：这个值就是 ELF 的入口，实测可查。**

```console
$ readelf -h work/evalsoc/linux/vmlinux | grep Entry
  Entry point address:               0xffffffff80000000
```

把它当**有符号数**看更直观：`0xffffffff80000000 = -2 GiB`。
所以"内核在 -2GB"和"内核在 0xffffffff80000000"是同一句话；
模块区就在它下面 2 GB（`MODULES_LOWEST_VADDR = KERNEL_LINK_ADDR - SZ_2G`，`pgtable.h:55`）。

> 顺带回答"为什么不是 0x80000000"：那是**物理地址**。同一个内核，加载时在 PA `0x80400000`，
> 运行时在 VA `0xffffffff80000000`——**加载地址和链接地址不是一回事**（§4.2）。

### 3.4 五个容易混的"基址"

| 名字 | 本仓库的值 | 定义处 | 它到底是什么 |
| --- | --- | --- | --- |
| `KERNEL_LINK_ADDR` | `0xffffffff80000000` | `pgtable.h:21-23` | 内核镜像链接/运行地址（ELF entry） |
| 内核加载 PA | `0x80400000` | `build.mk:2`、uImage 头 | U-Boot 把内核放到这 |
| `PAGE_OFFSET`（直接映射基址） | `0xff60000000000000` | `page.h:39` + `.config` | "整块 RAM 的线性窗口"的 VA 起点 |
| `PAGE_OFFSET_L3` | `0xffffffd800000000` | `page.h:37` | 只支持 Sv39 时的直接映射基址 |
| `phys_ram_base` | `0x80000000` | `init.c:233` | 直接映射的物理起点（DRAM 首地址） |

它们是**两套映射**，别混：

```
物理内存 0x80000000 ─┬─► 直接映射（线性窗口）：VA = PA + (PAGE_OFFSET - phys_ram_base)
                     │      __va(0x80000000) = 0xff60000000000000
                     │      __va(0x88000000) = 0xff60000008000000
                     │
                     └─► 内核镜像映射：PA 0x80400000 ↔ VA 0xffffffff80000000
                            （ELF 链接地址，由 head.S 单独建页表）
```

内核运行时到底用哪个 `PAGE_OFFSET`？看 CPU 实际支持的模式：

- `CONFIG_PAGE_OFFSET = 0xff60000000000000`（`work/evalsoc/linux/.config`，按 Sv57 布局）；
- 本仓库 guest 的 `/proc/cpuinfo` 实测 `mmu : sv57`（`QEMU_GUEST_GUIDE.md:57`），所以就用这个值；
- 如果 CPU 只有 Sv39，`set_satp_mode()` 会降级并把 `page_offset` 改成 `0xffffffd800000000`
  （`init.c:775`，`page.h:33-37`）。

> 注意：DTS 里写的 `mmu-type = "riscv,sv39"`（`dts:54`）只是**声明**，Linux 会自己探测硬件能力
> （`set_satp_mode`，`init.c:799`）。"DT 说 sv39、实际跑 sv57"不矛盾——这也是读 DT 时要有的心理准备。

### 3.5 MMU 是什么时候打开的

U-Boot 跳转到内核时，`satp` 是 Bare（MMU 关闭），PC 是**物理地址** `0x80400000`。
内核在 `head.S` 里完成"从 PA 到 VA"的切换：

| 步骤 | 代码 | 发生了什么 |
| --- | --- | --- |
| 1 | `_start_kernel`（`head.S:197`） | 在 PA 上开始执行（PC=0x80400000） |
| 2 | `call setup_vm`（`head.S:311`） | 在内存里建好早期页表 |
| 3 | `call relocate_enable_mmu`（`head.S:315`） | 写 `satp`、刷 TLB，PC 从此变成 VA |
| 4 | `sfence.vma`（`head.S:105`、`:126`） | 让新页表立即生效 |

源码里的注释把原因说得很清楚（`head.S:95-99`）：

```c
/*
 * Load trampoline page directory, which will cause us to trap to
 * stvec if VA != PA, or simply fall through if VA == PA.  We need a
 * full fence here because setup_vm() just wrote these PTEs and we need
 * to ensure the new translations are in use.
 */
```

**为什么同一份代码既能在 PA 跑、又能在 VA 跑？** 因为内核用 `medany` 代码模型
（`CONFIG_CMODEL_MEDANY=y`，`linux/arch/riscv/Makefile:87`）：早期代码只用
`auipc`/`jal` 这类 **PC 相对**指令，不依赖符号的绝对地址。
等 MMU 打开、PC 落到链接地址后，绝对地址才生效。

这直接解释了调试时的现象：

| 断点 | MMU 关闭时（PA 阶段） | MMU 打开后 |
| --- | --- | --- |
| `break *0x80400000` | ✅ 命中（裸地址） | 该 PA 仍映射，能命中 |
| `break start_kernel`（符号 = VA） | ❌ 停不住（PC 还是 PA） | ✅ 命中 |

### 3.6 TLB 与 `sfence.vma`

TLB 是页表项的缓存。**改 `satp` 不会自动让旧翻译失效**，必须显式刷：

```asm
sfence.vma zero, zero     # 刷全部
sfence.vma a0, a1         # 刷某个 VA / 某个 ASID
```

什么时候必须刷：

1. 修改了 PTE（补映射、改权限、`mprotect`）；
2. 切换页表（写 `satp`）；
3. 多核系统里还要用 IPI 通知其他 hart 一起刷（Linux 的 `flush_tlb_mm` 系列）。

> 忘记 `sfence.vma` 的典型症状：代码明明改对了，运行结果还是旧的——
> 因为 CPU 一直在用 TLB 里的旧翻译。

### 3.7 cache 与指令一致性：为什么 freeloader 要 `fence.i`

RISC-V 不保证 I-cache 和 D-cache 自动一致：**你写进内存的指令，取指单元不一定马上看得见**。
所以要遵循固定套路：

```
写指令到内存 → fence（保证数据真的写出去）→ fence.i（让取指看到新指令）→ 跳过去执行
```

freeloader 里有一个教科书级例子（`freeloader.S:293-312`）：

```asm
/* move _copy_data() to DDR region */
li   t0, COPY_START_BASE      /* DDR_BASE + 0x8100000 = 0x88100000 */
lla  t1, _copy_data
addi t2, t1, 32               /* 这个函数只有 32 字节 */
call _copy_data               /* 先把它自己复制到 DDR */

fence                          /* 数据写出去 */
fence.i                        /* 指令 cache 同步 */
sfence.vma                     /* 顺带刷 TLB */

li   t3, COPY_START_BASE
jalr ra, 0(t3)                 /* 现在执行的是 DDR 里的那份副本 */
```

同样的规则适用于内核模块加载、ftrace 打补丁、JIT——凡是"生成代码再执行"都要 `fence.i`。
（本仓库 CPU 还有 `zicbom` 扩展，DMA 前后用 `cbo.clean/flush/inval` 维护数据 cache。）

### 3.8 本仓库的地址地图（把前面的知识落到一张表）

| 区域 | 物理地址（PA） | 内核视角的虚拟地址（VA） | 说明 |
| --- | --- | --- | --- |
| freeloader / flash | `0x20000000` | — | XIP 执行；内核里要 `ioremap` 才能访问 |
| OpenSBI | `0x80000000` | — | M 模式，不用 MMU |
| U-Boot | `0x80200000` | 自己的映射 | 运行在 S 模式 |
| uImage（压缩态） | `0x83000000` | — | `boot.scr` 先把 `uImage.lz4` 搬到这里 |
| 内核镜像（解压后） | `0x80400000` | `0xffffffff80000000` | ELF 链接地址（-2 GiB） |
| DTB | `0x88000000` | 启动早期用 PA；之后 fixmap | U-Boot 从 SD 卡读出后放这 |
| initramfs | `0x88300000` | 同上 | `uInitrd.lz4` |
| DRAM（DTS 写 `0x7E000000` ≈ 2 GB） | `0x80000000`~`0xfe000000` | `0xff60000000000000` 起 | 直接映射（线性窗口），末尾 32 MiB 是保留区 |
| UART0 | `0x10013000` | `ioremap` 后动态分配 | MMIO |
| PLIC | `0x1c000000` | `ioremap` 后动态分配 | 外部中断 |
| CLINT | `0x18031000` | **无**（PMP 拒绝 S 访问） | M-only，见 §2.6 |

> 记不住具体数字没关系，但要记住**三类地址的转换方式**：
> 直接映射用 `__va/__pa`、外设用 `ioremap`、内核镜像用 `__pa_symbol`。

**对应主文档**：§2.1 实测地址表、§2.2 内存布局、§3.4 热附加（在 `0xffffffff...` 下断点）。

---

## 4. 从源码到可执行文件：编译、链接、ELF

### 4.1 一条 `gcc` 背后的四个阶段

```
hello.c ──预处理──> hello.i ──编译──> hello.s ──汇编──> hello.o ──链接──> hello (ELF)
        cpp             cc1              as              ld
```

| 阶段 | 命令 | 产物 | 关键点 |
| --- | --- | --- | --- |
| 预处理 | `gcc -E` | `.i` | 展开 `#include`/`#define`，不涉及地址 |
| 编译 | `gcc -S` | `.s` | C → 汇编；**符号地址此刻还是"待定"** |
| 汇编 | `gcc -c` | `.o` | 汇编 → 机器码 + 重定位表（"这里要填地址"） |
| 链接 | `gcc`/`ld` | 可执行 ELF | 决定每个符号最终地址，合并段 |

编译器和汇编器**不知道最终地址**，只留下"重定位项"；链接器拿着链接脚本，把地址一个个填进去。
这就是为什么改链接脚本会改变程序行为，而改 `.c` 不会改变段布局。

### 4.2 ELF 解剖：节（section）、段（segment）、VMA/LMA

| 概念 | 给谁看 | 例子 |
| --- | --- | --- |
| **节 section** | 链接器、调试器 | `.text`（代码）、`.rodata`（只读数据）、`.data`（可写初值）、`.bss`（零初值）、`.debug_*`（调试信息） |
| **段 segment** | 装载器（QEMU/U-Boot/内核） | `PT_LOAD`：一段"从文件偏移 X 搬到地址 Y"的描述 |
| **VMA**（`p_vaddr`） | 运行时地址 | 代码认为自己住在哪 |
| **LMA**（`p_paddr`） | 装载地址 | 装载器把它放到哪 |

freeloader 的段表（实测）：

```console
$ readelf -l work/evalsoc/freeloader/freeloader.elf
  LOAD  0x0000000000001000  0x0000000020000000  0x0000000020000000
        0x00000000000ae8c0  0x00000000000ae8c0  R E  0x1000

$ size work/evalsoc/freeloader/freeloader.elf
   text     data      bss      dec      hex  filename
 714944        0        0   714944    ae8c0  freeloader.elf
```

`data = bss = 0` 不是巧合：链接脚本只有 `.text`（§1.3），所以没有可写数据段。

内核则相反，**VMA 和 LMA 不同**：

| | freeloader | Linux 内核 |
| --- | --- | --- |
| VMA（链接地址） | `0x20000000` | `0xffffffff80000000` |
| LMA（U-Boot 装载地址） | `0x20000000`（同一个） | `0x80400000` |
| 为什么不同 | 原地执行 | 先按物理地址装上，开了 MMU 再"搬到"高地址 |

> `.bss` 不在文件里（它全是 0，没必要存），装载器按 `p_memsz` 清零。
> 所以 `readelf -l` 里 `MemSiz > FileSiz` 的那部分就是 `.bss`。

### 4.3 链接脚本：地址、段顺序、`KEEP`、`PROVIDE`

freeloader 的链接脚本只有 20 行有效内容，但把"镜像怎么拼"说透了（`freeloader/linker.lds`）：

```ld
ENTRY( _start )

MEMORY {
    flash (rxai!w) : ORIGIN = FLASH_BASE, LENGTH = FLASH_SIZE
}

SECTIONS {
  .text : {
    KEEP (*(.text))              /* 自己的代码 */
    . = ALIGN(8);
    KEEP (*(.sbipayload))        /* .incbin 进来的 OpenSBI */
    . = ALIGN(8);
    PROVIDE (_end_sbi = .);
    KEEP (*(.ubootpayload))      /* U-Boot */
    ...
  } >flash
}
```

| 语法 | 作用 | 少了它会怎样 |
| --- | --- | --- |
| `MEMORY { flash : ORIGIN=..., LENGTH=... }` | 声明一块可放置的区域 | 链接器不知道 `>flash` 放哪 |
| `>flash` | 把该段放进 flash 区域 | 段地址未定义 |
| `KEEP(...)` | 即使没人引用也保留 | `--gc-sections` 可能把 payload 丢掉 |
| `. = ALIGN(8)` | 地址按 8 字节对齐 | `ld`/`sd` 访问未对齐（慢或异常） |
| `PROVIDE (_end_sbi = .)` | 定义一个符号 = 当前地址 | 代码不知道每段多长，没法写拷贝循环 |

这些符号就是主文档 §2.1.1 里"用 `nm` 一减就能算出镜像大小"的原因（实测）：

```console
$ riscv64-unknown-linux-gnu-nm -n work/evalsoc/freeloader/freeloader.elf \
    | grep -E ' (_start|_copy_data|sbi|_end_sbi|uboot|fdt)$'
0000000020000000 T _start
0000000020000290 t _copy_data
0000000020001cc0 T sbi          # OpenSBI 起点
0000000020043be8 T _end_sbi     # = uboot，紧挨着
0000000020043be8 T uboot
00000000200aca68 T fdt
```

```
sbi      : 0x20001cc0 → 0x20043be8   270,120 B（= opensbi.bin）
uboot    : 0x20043be8 → 0x200aca68   429,696 B（= u-boot.bin）
fdt      : 0x200aca68 → 0x200ae8c0     7,768 B（= fdt.dtb）
自己的代码: 0x20000000 → 0x20001cc0     7,360 B
合计                                      714,944 B = 0xae8c0
```

`.incbin` 的机制也顺带清楚了：**汇编器把文件字节原样拼进当前节**，不产生重定位，
所以 `sbi` 这个符号的地址就是"OpenSBI 二进制在 flash 里的起始地址"。

### 4.4 六个必会工具

| 工具 | 回答什么问题 | 本仓库里的真实用法 |
| --- | --- | --- |
| `readelf -h/-l/-S` | ELF 入口？有几个段？段的 VMA/LMA？ | `readelf -h vmlinux \| grep Entry` → `0xffffffff80000000` |
| `nm -n` | 符号在哪个地址？ | `nm -n freeloader.elf` → `sbi` 在 `0x20001cc0` |
| `objdump -d` | 这几条指令在干什么？ | `riscv64-unknown-linux-gnu-objdump -d freeloader.elf --start-address=0x20000000`（需交叉版） |
| `size` | 代码/数据各多大？ | `text 714944, data 0, bss 0`（§4.2） |
| `addr2line` | 这个地址对应哪行源码？ | `addr2line -e vmlinux 0xffffffff80xxxxxx` |
| `mkimage -l` | uImage 的加载地址/入口/压缩方式？ | 本手册 §5.3 的实测输出 |

### 4.5 交叉编译、静态链接、sysroot

**交叉编译** = 在 x86 主机上生成 RISC-V 代码。工具链前缀 `riscv64-unknown-linux-gnu-` 拆开看：

```
riscv64        目标架构（64 位 RISC-V）
unknown        厂商（不重要）
linux          目标操作系统（决定 syscall/ABI）
gnu            C 库：glibc
```

本仓库用的是 buildroot 构建出来的那一套（`work/evalsoc/buildroot_initramfs/host/bin/`），
**不要用主机的 `gcc`**——它生成的是 x86 代码，拷进 guest 只会得到 `Exec format error`。

**为什么 Lab 1 推荐 `-static`？** 本仓库的 initramfs 里其实**有**动态链接器和 libc
（实测 `target/lib/ld-linux-riscv64-lp64d.so.1` 139,680 B、`libc.so.6` 1,384,744 B），
但静态链接能一次排除"库版本/路径不匹配"这类环境问题。`file` 实测：

```console
$ file hello
hello: ELF 64-bit LSB executable, UCB RISC-V, RVC, double-float ABI,
       version 1 (GNU/Linux), statically linked, for GNU/Linux 4.15.0, not stripped
```

静态链接会把用到的 libc 代码**复制进可执行文件**（所以文件几百 KB），换来"到哪都能跑"。

| 程序类型 | C 库 | 入口 | 例子 |
| --- | --- | --- | --- |
| Linux 用户程序 | glibc（静态或动态） | `_start`（crt1.o 提供） | `hello`、busybox |
| 裸机程序 | 无（`-nostdlib`） | 自己写的 `_start` | freeloader |
| 固件 | OpenSBI 自带的精简运行环境 | `_start`（`fw_base.S`） | `fw_jump.bin` |

### 4.6 Makefile：为什么"什么都没改"它也要重编

一条规则的本质是**文件依赖 + 时间戳**：

```make
$(qemu_disk): $(boot_zip)                    # 目标: 依赖
	cd $(boot_wrkdir) && dd ...              # 配方（必须 TAB 开头）
	mformat ... || rm -f $(qemu_disk)        # 失败就删半成品
```

- 只有"依赖比目标新"时才执行配方；
- 目标文件不存在 → 一定执行；
- `|| rm -f` 是防御式写法：命令失败时删掉可能已损坏的镜像，下次才会重做。

| 概念 | 写法 | 本仓库例子 |
| --- | --- | --- |
| 伪目标 | `.PHONY: gen-dts` | `Makefile:315` |
| 可覆盖变量 | `DDR_BASE ?= 0x80000000` | `conf/evalsoc/freeloader.mk:1`（命令行可覆盖） |
| 递归调用 | `$(MAKE) -C $(linux_srcdir) ...` | `Makefile:317` |
| 忽略错误 | `-rm` / `\|\| true` | 清理规则 |

**`gen-dts` 是伪目标**（`Makefile:315`、`:323`），而预处理过的 DTS 依赖它：

```make
$(platform_preproc_dts): gen-dts
gen-dts: $(platform_dts) $(target_gcc)
```

结果：**每次 `make bootimages` 都会重跑 DTS 预处理，并连带重建 DTB/U-Boot**（实测多花约 15 秒）。
这就是主文档里"改内核命令行也要等 U-Boot 重编"的原因——不是 make 坏了，是依赖写成了 PHONY。

排错三件套：

```bash
make -n bootimages     # 只打印要执行的命令，不执行
make -j$(nproc)        # 并行（注意：递归 make 里别混用 -j 无参数）
make bootimages 2>&1 | tee build.log   # 留一份完整日志
```

> 顶层 `Makefile` **不提供** `V=1`；要看内核自己的详细编译命令，
> 得进 `work/evalsoc/linux` 用 kbuild 的 `make V=1`（内核子构建支持）。

**对应主文档**：§1 构建系统全节、§2.1.1 freeloader 组成、Lab 1（静态程序）、Lab 2（重打镜像）。

---

## 5. 固件、引导与镜像格式

### 5.1 OpenSBI：M 模式的"固件"

OpenSBI 是 SBI 规范的开源实现，跑在 M 模式。本仓库用的是 **generic 平台 + `fw_jump`**
（`Makefile:349` 传 `PLATFORM=generic FW_TEXT_START=0x80000000`）。

`fw_jump` 的特点是**下一级地址在编译期写死**（`opensbi/platform/generic/objects.mk:25-35`）：

```make
FW_TEXT_START=0x80000000
FW_DYNAMIC=y
FW_JUMP=y
...
FW_JUMP_ADDR=$(FW_TEXT_START + 0x200000)     # = 0x80200000 ← 正好是 U-Boot 的链接地址
FW_JUMP_FDT_ADDR=$(FW_TEXT_START + 0x8000000) # = 0x88000000 ← 正好是 DTB 的地址
```

> 这三个地址必须和 U-Boot 链接脚本、`uboot.cmd` 里的 `fatload` 地址一致。
> **改动其中任何一个，另外两个也要跟着改**——这是 BSP 移植里最常见的"三方对齐"。

它做的事（按顺序）：

1. 保存上一级传来的 `a0`（hartid）、`a1`（DTB 物理地址）；
2. 初始化 PMP/domain（§2.6）、定时器（§2.5）、串口；
3. 清 `.bss`、设置 `mtvec`；
4. 设置 `mepc = FW_JUMP_ADDR`、`MPP = S`，`mret` 到 U-Boot（`sbi_hart.c:768-839`）。

串口上那句 `OpenSBI v1.3`（`opensbi/include/sbi/sbi_version.h:13-14`）是它自己直接写 UART 打的——
所以你**在 U-Boot 之前**就能看到输出。

### 5.2 U-Boot：真正"会用文件系统"的那一级

U-Boot 跑在 S 模式，本仓库配置（`work/evalsoc/u-boot/.config`）关键项：

| 配置 | 值 | 含义 |
| --- | --- | --- |
| `CONFIG_BOOTCOMMAND` | `run distro_bootcmd` | 标准发行版启动流程 |
| `CONFIG_BOOTDELAY` | `5` | 等 5 秒给你按空格进命令行 |
| `CONFIG_CMD_BOOTM` | `y` | 支持 legacy uImage |
| `CONFIG_MMC` / `CONFIG_MMC_SPI` | `y` | SD 卡走 **SPI 模式**（DTS 的 `mmc-spi-slot`） |

`distro_bootcmd` 会扫描 `mmc 0`，找到脚本就执行。U-Boot 的 script bootmeth 先找
`boot.scr.uimg`，再找 `boot.scr`（`u-boot/boot/bootmeth_script.c:24-25`，`CONFIG_BOOTMETH_SCRIPT=y`）。
本仓库的脚本只有 12 行（`conf/evalsoc/uboot.cmd`，用 `strings` 可读出）：

```bash
fatload mmc 0 0x83000000 ${kernelimg}   # 压缩的 uImage.lz4 先放这
fatload mmc 0 0x88300000 ${rootfsimg}   # initramfs
fatload mmc 0 0x88000000 ${dtbimg}      # 设备树
bootm 0x83000000 0x88300000 0x88000000
```

注意两个不同的地址：

| 地址 | 放的是什么 |
| --- | --- |
| `0x83000000` | **压缩后**的 `uImage.lz4` 文件本体（约 4 MB） |
| `0x80400000` | `bootm` 解压后的内核（uImage 头里的 Load/Entry） |

`bootm` 的工作流：读 64 字节头 → 校验 CRC → 按 `Compression` 解压到 `Load Address` →
跳 `Entry Point`（并把 `a0=hartid, a1=dtb` 传过去）。
`Makefile:385-388` 的注释解释了为什么要先放 `0x83000000`：给解压留出足够空间。

U-Boot 命令行里最常用的四条：

```
=> bdinfo                 # 看内存布局/启动参数
=> printenv bootcmd       # 看启动命令
=> mmc list ; fatls mmc 0 # 看 SD 卡里有什么
=> md 0x88000000 10       # 看 DTB 前 16 个字（能看到 d00dfeed）
```

### 5.3 uImage 格式：64 字节头 + 载荷

**legacy uImage** 就是在原始数据前面加一个 64 字节头（大端），魔数 `0x27051956`
（文件开头是 `27 05 19 56`；DTB 的魔数是 `d0 0d fe ed`）。

| 偏移 | 字段 | 本仓库 `uImage.lz4` 的值 |
| --- | --- | --- |
| 0x00 | magic | `27 05 19 56` |
| 0x04 | header CRC | — |
| 0x08 | 时间戳 | 构建时间 |
| 0x0C | data size | `4170713`（约 3.98 MiB） |
| 0x10 | **load address** | `0x80400000` |
| 0x14 | **entry point** | `0x80400000` |
| 0x18 | data CRC | — |
| 0x1C | OS / Arch / Type / Comp | Linux / RISC-V / Kernel / lz4 |
| 0x20 | image name | `Linux` |

实测三件套：

```console
$ mkimage -l work/evalsoc/boot/uImage.lz4
Image Name:   Linux
Image Type:   RISC-V Linux Kernel Image (lz4 compressed)
Data Size:    4170713 Bytes = 4072.96 KiB = 3.98 MiB
Load Address: 80400000
Entry Point:  80400000

$ mkimage -l work/evalsoc/boot/uInitrd.lz4
Image Type:   RISC-V Linux RAMDisk Image (lz4 compressed)
Data Size:    8159464 Bytes = 7968.23 KiB = 7.78 MiB
Load Address: 00000000          ← 0 表示"没指定"，用 bootm 的第二个参数 0x88300000

$ mkimage -l work/evalsoc/boot/boot.scr
Image Type:   RISC-V Linux Script (uncompressed)
Data Size:    661 Bytes
Contents:
   Image 0: 653 Bytes
```

`boot.scr` 也是 uImage（`-T script`，`Makefile:378-379`），载荷就是那段 shell 脚本；
所以 `strings boot.scr` 能直接看到命令。

| 格式 | 谁生成 | 谁消费 | 本仓库用在哪 |
| --- | --- | --- | --- |
| `Image`（raw） | 内核 `make Image` | `booti` | 未使用 |
| `uImage`（legacy） | `mkimage -T kernel/ramdisk/script` | `bootm` | **全部启动镜像** |
| FIT（`.itb`） | `mkimage -T firmware` + its | `bootm` | 未使用（新平台推荐） |
| DTB | `dtc -O dtb` | 内核 / U-Boot | `kernel.dtb` |

### 5.4 DTS / DTB：硬件描述语言

**DTS 是"硬件的说明书"，不是驱动。** 它只回答"有什么设备、地址是多少、中断接哪"，不包含任何操作硬件的代码。

```
nuclei_rv64imafdc.dts ──cpp（宏）──> .dts.pre ──dtc -O dtb──> kernel.dtb ──> 内核解析
```

一个节点最少要有两样东西：

```dts
uart0: serial@10013000 {          /* 节点名：类型@单元地址（名字里的地址只是给人看的） */
    compatible = "nuclei,uart0";  /* 和驱动握手的"暗号" */
    reg = <0x0 0x10013000 0x0 0x1000>;  /* 真正的地址和长度（2 个 cell 表示 64 位） */
    interrupts = <35>;
    clocks = <&hfclk>;
    status = "okay";
};
```

| 属性 | 作用 | 改错的后果 |
| --- | --- | --- |
| `compatible` | 驱动匹配的键 | 拼错 → 没有驱动 probe，设备"消失" |
| `reg` | 寄存器基址 + 长度 | 改错 → ioremap 到错误地址，读写无响应或 fault |
| `interrupts` | 中断号 | 改错 → 设备能用但收不到中断 |
| `status` | `"okay"` / `"disabled"` | `disabled` → 内核当作不存在 |
| `clocks` | 时钟句柄 | 缺失 → 驱动 `-EPROBE_DEFER` 或频率算错 |

根节点的 `#address-cells = <2>` / `#size-cells = <2>`（`dts:23-25`）决定了子节点 `reg`
用几个 32 位数表示地址和长度——**这就是为什么 `reg` 里是 4 个数而不是 2 个**。

本仓库 DTS 里值得注意的几处：

| 位置 | 内容 | 说明 |
| --- | --- | --- |
| `dts:29-36` | `chosen { bootargs = "earlycon=sbi console=ttyNUC0"; }` | **内核命令行**；没有 `root=`，所以用 initramfs 当根 |
| `dts:38-41` | `aliases { serial0 = &uart0; }` | `stdout-path` 靠它找到串口 |
| `dts:52-54` | `riscv,isa` / `mmu-type` | CPU 能力声明（§2.1、§3.4） |
| `dts:499-540` | `qspi0` + `flash@0`；`qspi2` + `mmc@0` | 同一驱动带两个不同子设备 |
| `dts:566-569` | `sysrst@18030ff0` | 复位控制器（OpenSBI 的 reset 驱动使用，guest 里别碰） |

guest 里查看"内核眼中的 DT"：

```bash
# 方式 1：直接看（只读文件系统）
ls /proc/device-tree/
cat /proc/device-tree/chosen/bootargs

# 方式 2：反编译成 dts（最直观）
dtc -I dtb -O dts /sys/firmware/fdt | less

# 方式 3：找被禁用的设备
grep -rl disabled /proc/device-tree/soc 2>/dev/null
```

> 常见误解："DTB 是 U-Boot 编的"。不是——本仓库的 `kernel.dtb` 由 **host 上的 `dtc`**
> 从 `conf/evalsoc/*.dts` 编译（`Makefile:398`），U-Boot 只是把它从 SD 卡搬到内存再传给内核。

### 5.5 驱动是怎么"找到"设备的

Linux 的设备模型是"**总线 + 设备 + 驱动**"三方匹配。以 UART 为例：

```
DTB 节点 uart0 ──展开──► platform_device（名字/compatible/资源）
                                   │
                                   │  match: of_device_id.compatible
                                   ▼
                        platform_driver（nuclei_uart.c）
                                   │
                                   ▼
                              probe() 被调用
```

驱动侧的关键代码（`linux/drivers/tty/serial/nuclei_uart.c:1039`）：

```c
static const struct of_device_id nuclei_serial_of_match[] = {
    { .compatible = "nuclei,uart0" },
    { /* sentinel */ }
};
```

SPI 控制器同理：`spi-nuclei.c:531` 里是 `{ .compatible = "nuclei,spi0" }`。
**两边的字符串必须一模一样**（包括大小写），这是 DT 驱动开发第一课。

`probe()` 里通常按顺序做四件事，任何一步失败都会让设备"半死不活"：

| 步骤 | 代码 | 失败现象 |
| --- | --- | --- |
| 取资源 | `platform_get_resource()` / `of_property_read_u32()` | 打印 "failed to get resource" |
| 映射寄存器 | `devm_ioremap_resource()` | 地址错误 → fault |
| 申请中断 | `platform_get_irq()` + `request_irq()` | 能发不能收 |
| 注册子系统 | `uart_add_one_port()` / `spi_register_controller()` | 没有 `/dev/ttyNUC0`、没有总线 |

设备没出现时，按这个顺序查：

```bash
ls /sys/bus/platform/drivers/ | grep nuclei     # 驱动注册了吗
ls /sys/bus/platform/devices/ | grep -i 1001    # 设备从 DT 展开了吗
dmesg | grep -iE 'nuclei|probe|defer'           # probe 成功/失败/延迟
cat /proc/interrupts | grep -i uart             # 中断申请到了吗
```

三种典型"没驱动"：

| 现象 | 原因 | 修复 |
| --- | --- | --- |
| 驱动列表里有，设备列表里没有 | DTS 节点 `status = "disabled"` | 改成 `"okay"` 重编 DTB |
| 设备有，驱动没绑定 | `compatible` 拼错 / 驱动没编进内核 | 对齐字符串，或改 `CONFIG_*` |
| 绑定后又解绑 | `probe` 返回 `-EPROBE_DEFER`（依赖的 clock/regulator 还没好） | 等依赖驱动就绪，或修 DTS 依赖 |

> Lab 4 就是第一种：把 `qspi0` 的 `status` 改成 `"disabled"`，`jedec,spi-nor` 不再被枚举，
> `/proc/mtd` 里就没有 `spi0.0`。Lab 5 是第二种：去掉 `CONFIG_SPI_NUCLEI`，
> SPI 控制器驱动不存在，挂在它下面的 flash 和 SD 卡（`mmc-spi-slot`）**一起消失**。

设备注册到总线上之后，sysfs 里会出现**两个索引目录**，它们是同一个总线对象
（`platform_bus_type`，`linux/drivers/base/platform.c:1482-1490`）的两张表：

```
/sys/bus/platform/devices/            # 设备索引：全是符号链接
  10034000.spi -> ../../../devices/platform/10034000.spi
                     └── driver -> ../../../bus/platform/drivers/spi-nuclei   # 绑定后才有
/sys/bus/platform/drivers/            # 驱动索引：真实目录
  spi-nuclei/{bind,unbind,uevent}     # 里面还有指回设备目录的链接 10034000.spi
```

| 要点 | 说明 |
| --- | --- |
| 实体在哪 | `/sys/devices/platform/` 才是设备对象；`bus/.../devices/*` 只是链接（`ls -l` 能看到 `->`） |
| 名字怎么来 | `10034000.spi` 由 DT 的 `reg` 地址生成（`linux/drivers/of/platform.c:108-130`），不是节点名 `spi@10034000`，也不是 `compatible` |
| 谁建的两条链接 | 匹配成功时 `driver_sysfs_add()`（`linux/drivers/base/dd.c:435-447`）**同时**建：驱动目录里出现设备名、设备目录里出现 `driver` 链接 |
| 只有设备 | `devices/` 里有、但没有 `driver` 链接 → 驱动没编/没加载（Lab 5） |
| 只有驱动 | `drivers/` 里有、里面是空的 → 没有设备（或都被 disable 了，Lab 4） |
| 手动验证 | `echo 10034000.spi > /sys/bus/platform/drivers/spi-nuclei/unbind`，再写 `bind` 恢复——不重编内核就能体会"设备存在 vs 驱动可用" |

匹配顺序也在这里：`platform_match()`（`linux/drivers/base/platform.c:1335-1358`）依次看
`driver_override` → **OF `compatible`** → ACPI → `id_table` → 驱动名与设备名相等。
所以 `nuclei,spi0` 对不上时，设备会安静地留在 `devices/` 里，永远不会出现 `driver` 链接。

### 5.6 initramfs / rootfs：内核自带的"内存磁盘"

本仓库的根文件系统是 **initramfs**，不是 SD 卡上的分区：

```
buildroot ──> rootfs.tar ──gen_initramfs.sh──> initramfs.cpio.gz ──lz4──> uInitrd.lz4
              (BR2_TARGET_ROOTFS_TAR=y)        (Makefile:94)              (Makefile:393-395)
```

| 名字 | 是什么 | 本仓库证据 |
| --- | --- | --- |
| rootfs.tar | buildroot 打包的目录树 | `work/evalsoc/buildroot_initramfs/images/rootfs.tar` |
| initramfs.cpio.gz | 按 cpio 格式重新打包并压缩 | `Makefile:94` |
| uInitrd.lz4 | 给 U-Boot 用的 uImage 包装（`-T ramdisk -C lz4`） | `mkimage -l` 实测 8.16 MB |

启动时内核把 cpio 解压进一个 **ramfs**（内存文件系统），然后启动 1 号进程：
initramfs 里有 `/init` 就跑 `/init`，否则回退到 `/sbin/init`（本仓库 rootfs 里是
`/sbin/init -> ../bin/busybox`，另有 `/linuxrc -> bin/busybox`）。
所以：

- `bootargs` 里**没有 `root=/dev/mmcblk0p1`**（`dts:33`），根就是 initramfs；
- SD 卡是后来手动挂到 `/mnt` 的"外部存储"（Lab 1 用它传程序）；
- initramfs 在内存里，**重启就恢复原样**——往 `/` 写文件不会持久化（写 `/mnt` 才会）。

> 常见误解："`uInitrd.lz4` 的 Load Address 是 0，所以它被加载到 0"。
> 不是。`0` 表示"头里没写"，实际地址由 `bootm` 的第二个参数（`0x88300000`）决定。

**对应主文档**：§2.3（各级源码入口）、Lab 4（设备树）、Lab 5（改 Kconfig）。

---

## 6. GDB 与远程调试：断点是怎么"生效"的

### 6.1 GDB 是什么，不是什么

GDB 是**跑在你主机上的一个普通程序**：它不模拟指令、不解释内核，只是通过一条协议
读取/修改目标机的寄存器与内存，并告诉目标"继续跑 / 停 / 走一步"。

```
你的键盘
   │
   ▼
gdb（host，x86） ──RSP over TCP──► gdbstub（QEMU 内部 / OpenOCD）──► 目标 CPU
```

所以调试能力取决于 **stub**：QEMU 的 stub 支持全部功能；真实的 JTAG 探针支持硬件断点；
而**没有 stub 的裸板，GDB 什么都做不了**。

### 6.2 RSP：GDB 和 stub 说的"暗号"

GDB Remote Serial Protocol 是一套 ASCII 包协议，核心就几条：

| 包 | 含义 |
| --- | --- |
| `?` | 你为什么停下？（返回信号，如 `S05` = SIGTRAP） |
| `g` | 读全部寄存器 |
| `m<addr>,<len>` | 读内存 |
| `M<addr>,<len>:<hex>` | 写内存 |
| `Z0,<addr>,<kind>` | 插入软件断点 |
| `z0,<addr>,<kind>` | 删除断点 |
| `c` / `s` | 继续 / 单步 |
| `\x03` | 中断（你在 gdb 里按 Ctrl-C 时发的字节） |

QEMU 侧对应的命令行参数（`qemu_debug.sh:130`）：

| 参数 | 作用 | 少了它会怎样 |
| --- | --- | --- |
| `-gdb tcp::3333` | 在 3333 端口开 gdbstub | gdb 连不上 |
| `-S` | 启动后**冻结在复位向量**，等调试器 | 内核直接跑完，你连上时已在 shell |

> QEMU 一次只服务**一个** gdb 客户端（`qemu_debug.sh:20` 的注释）。连不上时先看是不是
> 上一个 gdb 没退。

### 6.3 符号文件：为什么 `bt` 有时是"一坨问号"

gdb 需要两样东西才能"看懂"目标：

| 需要 | 从哪来 | 缺了会怎样 |
| --- | --- | --- |
| 架构（riscv:rv64） | `file freeloader.elf` 或 stub 自报 | 寄存器都读不出来 |
| 符号 + 调试信息 | ELF 里的 `.symtab` / `.debug_*` | 只能看裸地址，`bt` 全是 `??` |

本仓库**同时加载四个 ELF**（`work/evalsoc/debug_qemu.gdb:4-8`）：

```gdb
file /home/.../freeloader/freeloader.elf          # 主文件：决定架构 + freeloader 符号
target remote :3333
add-symbol-file /home/.../linux/vmlinux           # 内核符号（VA 0xffffffff80000000）
add-symbol-file /home/.../opensbi/.../fw_jump.elf # OpenSBI 符号（0x80000000）
add-symbol-file /home/.../u-boot/u-boot           # U-Boot 符号（0x80200000）
```

`add-symbol-file` 的作用是"**再挂一份符号表**"，每份符号都按自己 ELF 里的链接地址生效。
所以你在 0x80200000 停下时，gdb 能告诉你这是 U-Boot 的 `_start`，而不是一串数字。

| 命令 | 用途 |
| --- | --- |
| `info symbol 0x80200000` | 这个地址属于哪个符号 |
| `disassemble /r _start` | 反汇编并显示机器码 |
| `info line *0xffffffff80xxxxxx` | 地址对应哪个文件哪一行 |
| `add-symbol-file hello.ko 0xffffffff00xxxxxx` | 调试内核模块（地址从 `/sys/module/hello/sections/.text` 取） |

> 符号必须和**正在跑的那份二进制**匹配。改完代码只 `make` 了内核却忘了重新 `file vmlinux`，
> 断点就会落在"上一版"的地址上——症状是"断点位置不对/源码行错位"。

### 6.4 断点的三种实现

| 类型 | 原理 | 数量限制 | 能下在只读区吗 |
| --- | --- | --- | --- |
| **软件断点** | 把目标指令临时替换成"陷门"指令（RISC-V 是 `ebreak`，x86 是 `int3`） | 无限 | ❌ 不能（要写内存） |
| **硬件断点** | CPU 的地址比较触发器 | 很少（通常 2~4 个） | ✅ 能 |
| **观察点** | 数据地址被读/写时触发 | 很少 | ✅ 能 |

在 QEMU 的 gdbstub 上，`break` 发的是 `Z0` 包，QEMU 内部记一张断点表，**不改写 guest 内存**。
在真实板上，OpenOCD 通常用硬件触发器实现，所以"断点数不够用"是老问题。

RISC-V 的软件断点指令是 **`ebreak`**，它产生的异常号是 **3**（断点），
和缺页（12/13/15）、PMP 越权（5/7）是**完全不同的 cause**——这一点在 Lab 8 里会用到。

断点命中时，stub 会把 PC 回退到被替换的那条指令上，所以：

```gdb
(gdb) x/i $pc        # 显示的是原指令，不是 ebreak
(gdb) si             # 单步执行它
```

常用变体：

```gdb
break *0x1004              # 裸地址断点（复位后没有符号，只能这样）
break start_kernel         # 符号断点（MMU 打开后才有效）
hbreak *0x20000000         # 硬件断点（flash 里下断点用这个）
watch *(unsigned int *)0x80101000   # 观察点：boot flag 被谁改了
```

### 6.5 一张命令速查表

| 命令 | 作用 | 什么时候用 |
| --- | --- | --- |
| `file vmlinux` | 加载符号/架构 | 每次启动 gdb |
| `target remote :3333` | 连 stub | 一次性 |
| `info registers` | 看通用寄存器 + PC | 任何停顿点 |
| `info registers mstatus satp` | 看 CSR | 判断特权级/MMU |
| `x/8i $pc` | 看即将执行的 8 条指令 | 断点命中后第一件事 |
| `x/16gx $sp` | 看栈 | 怀疑栈被踩 |
| `bt` | 调用栈 | 内核里定位"谁调用的" |
| `si` / `ni` | 单步一条指令（进入/跳过调用） | 汇编级调试 |
| `s` / `n` | 单步一行源码 | 有调试信息时 |
| `b *0x80400000` | 裸地址断点 | 启动早期 |
| `b start_kernel` | 符号断点 | MMU 打开后 |
| `info break` / `d 2` | 看/删断点 | 断点太多时 |
| `watch var` | 观察点 | 找"谁改了我的变量" |
| `thread apply all bt` | 所有 hart 的栈 | SMP 卡死 |
| `monitor info registers` | 让 QEMU monitor 打印 CPU 状态 | gdb 显示不全时 |
| `monitor system_reset` | 复位 guest | 重跑一遍 |

### 6.6 裸机调试的边界（和调试用户程序不一样）

| 能做 | 不能做 / 要小心 |
| --- | --- |
| 读写寄存器、CSR、内存 | `call` 目标函数（没有 OS/栈环境，通常失败） |
| 断点、单步、观察点 | 指望 `printf`（还没有驱动/文件系统） |
| 多 hart 切换（`info threads`） | gdb 不会告诉你"现在在 M 还是 S"——要自己读 `mstatus.MPP` |
| 看物理地址（MMU 关闭时） | MMU 打开后 `x` 用的是**虚拟地址**，物理地址要用 monitor 的 `xp` |

两个高频陷阱：

1. **单步跨过 `mret`/`sret`**：一条 `si` 之后特权级和 PC 全变了，看起来像"跑飞"。
   正确做法是在目标地址下断点，然后 `continue`。
2. **在 `wfi` 上单步**：如果没有中断到来，目标会一直等；用 `continue` 或先在中断入口下断点。

### 6.7 实战：四级断点阶梯（主文档 §3.3 的底层解释）

```gdb
(gdb) target remote :3333
(gdb) info registers pc        # 0x1004：复位向量（硬件定的）
(gdb) b *0x80000000
(gdb) c                        # 命中：OpenSBI 入口（M 模式）
(gdb) info registers mstatus   # 看 MPP 位：此时是 M
(gdb) b *0x80200000
(gdb) c                        # 命中：U-Boot 入口（S 模式，a0=hartid, a1=dtb）
(gdb) info registers a0 a1
(gdb) b *0x80400000
(gdb) c                        # 命中：内核入口（MMU 仍关闭，PC 是物理地址）
(gdb) x/4i $pc                 # 看到内核的第一条指令
(gdb) b start_kernel           # 现在符号断点才有意义
(gdb) c
```

每一步"为什么能停"：

| 断点 | 为什么这个地址有效 |
| --- | --- |
| `0x1004` | SoC 复位向量（QEMU 内置 ROM 里）；ROM 随后跳到 flash `0x20000000` |
| `0x80000000` | freeloader 把 OpenSBI 拷到这，然后 `jr` 过去 |
| `0x80200000` | `FW_JUMP_ADDR`（§5.1），OpenSBI `mret` 到 U-Boot |
| `0x80400000` | uImage 头的 Entry（§5.3），`bootm` 跳过来 |
| `start_kernel` | 内核链接地址（VA），MMU 打开后才成立 |

### 6.8 常见报错对照表

| 现象 | 原因 | 解法 |
| --- | --- | --- |
| `Connection refused` | QEMU 没加 `-gdb`，或端口被占 | 检查 `qemu_debug.sh` 的 `GDB_PORT` |
| `Remote 'g' packet reply is too long` | gdb 与 stub 的寄存器布局不匹配 | 用配套的 `riscv64-unknown-linux-gnu-gdb` |
| `Cannot access memory at address 0x...` | 地址在当前模式下无效（MMU/PMP） | 确认 `satp`；用物理地址或换断点位置 |
| 断点设了但永不命中 | 用了 VA 但 MMU 还没开；或符号版本不对 | 先用裸地址阶梯定位 |
| `bt` 全是 `??` | 没加载对应 ELF / 栈已损坏 | `add-symbol-file`，检查 `sp` |
| 单步后直接跑飞 | 跨过了 `mret`/`sret` 或异常返回 | 在目标地址下断点再 `c` |
| 连上后 guest 已经启动完 | 忘了 `-S` | 加 `-S`，或 `monitor system_reset` |

**对应主文档**：§3 QEMU 调试全节、Lab 8（断点阶梯 + 热附加）、Lab 9（UART 调试）。

---

## 7. Linux 基础：内核、驱动、文件系统

### 7.1 用户态、内核态与系统调用

你的 `hello` 运行在 U 模式，它连 UART 寄存器都碰不到（页表里没有映射，PMP 也只允许 S/M）。
想让字符出现在串口上，必须**请求内核代办**：

```
printf("hi")                用户态：libc 把参数放进 a0-a2，syscall 号放进 a7
   │
   ▼
ecall                       ← cause 8（ecall from U）
   │
   ▼
内核 sys_call_table[64]     ← write() 的编号是 64（asm-generic/unistd.h:174）
   │
   ▼
VFS → tty 层 → nuclei_uart 驱动 → 写 UART 寄存器
```

| 层次 | 它眼里什么是"设备" | 本仓库例子 |
| --- | --- | --- |
| 用户程序 | 一个路径 + read/write/ioctl | `/dev/ttyNUC0`、`/mnt/hello` |
| 内核 VFS | inode + file_operations | `tty_write()` |
| 驱动 | 寄存器 + 中断 | `nuclei_uart.c` 里的 `writel()` |
| 硬件 | MMIO 地址 | `0x10013000` |

三个必记结论：

1. **系统调用是唯一的合法入口**（`ecall`），没有"用户态直接读寄存器"这回事；
2. 用户指针不可信，内核必须用 `copy_from_user/copy_to_user`；
3. 驱动出错的第一现场通常在 `dmesg`，不是用户程序的返回值。

### 7.2 进程、线程与调度

| 概念 | 数据结构 | 说明 |
| --- | --- | --- |
| 进程/线程 | `task_struct` | Linux 里两者同构，区别只是"是否共享地址空间" |
| 当前任务 | `current` | RISC-V 上放在 **`tp` 寄存器**（`current.h:20-32`） |
| 内核栈 | 每任务 16 KiB | `CONFIG_THREAD_SIZE_ORDER=2` → `4 KiB << 2` |
| 上下文切换 | `switch_to` | 只保存"被调用者保存"的寄存器 + `sp` + `ra`（§2.2） |

为什么 `t0-t6` 不用保存？因为 ABI 规定它们是 **caller-saved**：调用 `switch_to` 之前，
编译器已经把还需要的值存到栈上了。**ABI 知识直接决定你读懂多少内核汇编。**

调度的时间片从哪来？定时器中断：

```
CLINT / stimecmp 到期 → S 模式定时器中断 → tick → scheduler_tick()
                                              └─ 需要时置 need_resched
中断返回前 → 检查 need_resched → 切换任务
```

所以"系统卡住"时，第一反应应该是看**中断还在不在**（`cat /proc/interrupts`、`dmesg` 有没有
"timer" 相关报错），而不是直接怀疑调度器。

`ps` 里你会看到两类任务：

| 类型 | 例子 | 特点 |
| --- | --- | --- |
| 用户进程 | `init`、`sh`、`hello` | 有自己的地址空间，PID > 0 |
| 内核线程 | `kthreadd`、`kworker/*`、`ksoftirqd/*` | 没有用户地址空间，名字带方括号 |

### 7.3 内核内存管理：三种分配器，三种场景

| 分配器 | 接口 | 特点 | 典型用途 |
| --- | --- | --- | --- |
| 页分配器（buddy） | `alloc_pages()` | 以页（4 KiB）为单位，物理连续 | 页表、DMA 缓冲 |
| slab/slub | `kmalloc()`、`kmem_cache_alloc()` | 小对象、物理连续、快 | `task_struct`、驱动私有数据 |
| vmalloc | `vmalloc()` | 虚拟连续、物理可以不连续、慢 | 大块内存、模块加载区 |

用户态的 `malloc()` 则是另一套：先 `brk/mmap` 拿到虚拟地址，**第一次访问时才缺页分配物理页**。
这解释了两个常见现象：

- `malloc(1GB)` 立刻返回成功（只是留了虚拟地址），真正写的时候才可能 OOM；
- 进程的 RSS 远小于 VSZ（`ps aux` 里的两列）。

内核里还有两条纪律：

1. **内核栈只有 16 KiB**，不要在大函数里放大的局部数组；本仓库开了 `CONFIG_VMAP_STACK=y`，
   栈下面有一页 guard page，溢出会立刻触发缺页（比静默踩坏内存好查，但仍然是 bug）；
2. 用户传来的指针必须先检查再解引用（`copy_from_user` 会做 `access_ok`）。

**对应主文档**：Lab 2（`/proc/cmdline`）、Lab 3（用户程序）、Lab 8（停在内核里看 `sp`/`tp`）。

### 7.4 字符设备、块设备、MTD：三种"设备"不要混

| 类型 | 内核抽象 | 用户看到什么 | 本仓库例子 |
| --- | --- | --- | --- |
| 字符设备 | `cdev` + `file_operations` | `/dev/ttyNUC0`，按字节读写 | UART |
| 块设备 | `gendisk` + 请求队列 | `/dev/mmcblk0`、`/dev/mmcblk0p1` | SPI 模式 SD 卡 |
| MTD | `mtd_info` | `/dev/mtd0`、`/proc/mtd` | SPI NOR flash |
| 网络 | `net_device` | `eth0` + socket | 本仓库未启用 |

**为什么 flash 不是块设备？** 因为 NOR flash 有"擦除块"（先擦后写）、有寿命限制、
可能需要坏块管理，这些语义和"扇区随便写"的块设备不同，所以内核单独抽象成 MTD。
用户态要访问 MTD 得用 `mtd-utils`（`flash_erase`、`mtd_debug`），不能 `mkfs.ext4 /dev/mtd0`。

SD 卡则是标准块设备：`mmc_spi` 驱动把它枚举成 `mmcblk0`，分区是 `mmcblk0p1`。
`disk.img` 就是一个 FAT 分区镜像，所以 U-Boot 能 `fatload`，Linux 能 `mount -t vfat`。

一次 `read()` 的完整路径（以块设备为例）：

```
read(fd, buf, 512)
  → VFS：找到 file → inode → block_device
  → 页缓存：命中就直接拷贝；不命中发 BIO
  → mmc_spi 驱动 → SPI 控制器 → SD 卡
  → 中断/轮询完成 → 唤醒 → copy_to_user
```

### 7.5 `/proc`、`/sys`、`/dev` 三件套

| 目录 | 本质 | 用来回答什么问题 | 本仓库常用文件 |
| --- | --- | --- | --- |
| `/proc` | procfs：内核状态的"窗口" | 现在怎么样？ | `cpuinfo`、`meminfo`、`interrupts`、`mtd`、`partitions`、`cmdline` |
| `/sys` | sysfs：设备模型的"目录树" | 系统里有什么？谁驱动它？ | `/sys/bus/platform/drivers/`、`/sys/class/tty/`、`/sys/module/` |
| `/dev` | devtmpfs：设备节点 | 怎么访问它？ | `/dev/ttyNUC0`、`/dev/mmcblk0p1`、`/dev/mtd0`、`/dev/mem` |

三者关系：**`/sys` 描述拓扑，`/dev` 提供入口，`/proc` 汇报状态**。

```bash
# 这个 UART 是谁驱动的？
ls -l /sys/class/tty/ttyNUC0/device/driver
# 这个设备占用了哪些地址/中断？
cat /sys/bus/platform/devices/10013000.serial/ioresource 2>/dev/null || \
    ls /sys/bus/platform/devices/10013000.serial/
# 中断到底有没有来？
cat /proc/interrupts
# 分区表长什么样？
cat /proc/partitions
```

设备节点的本质是 **(major, minor) 两个数字**；`mknod` 就是手动造一个。开了
`CONFIG_DEVTMPFS_MOUNT=y`（本仓库已开）后，内核会自动把 `/dev` 挂好并创建节点，
所以通常不需要手动 `mknod`。

### 7.6 内核模块：`insmod` 背后发生了什么

```bash
insmod hello.ko     # 内核读取 ELF，重定位，调用 module_init()
lsmod               # 看已加载模块和引用计数
rmmod hello         # 调用 module_exit()，释放内存
modinfo hello.ko    # 看 vermagic、license、作者
dmesg | tail        # 看模块打印
```

三个"加载失败"的经典原因：

| 报错 | 原因 | 解法 |
| --- | --- | --- |
| `invalid module format` | `vermagic` 不匹配（内核版本/配置不同） | 用同一个 `work/.../linux` 源码和 `.config` 重编模块 |
| `Unknown symbol in module` | 用了未导出的符号（`EXPORT_SYMBOL`） | 换 API 或自己实现 |
| `Operation not permitted` | 缺 `MODULE_LICENSE("GPL")`，用了 GPL-only 符号 | 加 license 声明 |

模块加载到 **vmalloc 区**，地址不是固定的。要调试它，先从 guest 里取地址：

```bash
cat /sys/module/hello/sections/.text     # 例如 0xffffffff00xxxxxx
```

然后：

```gdb
add-symbol-file hello.ko 0xffffffff00xxxxxx
```

### 7.7 `/dev/mem` 与 `devmem`：一把万能钥匙，也是一把刀

`busybox devmem` 的实现只有三步：`open("/dev/mem")` → `mmap(物理地址)` → 读写。
它**绕过所有驱动**，直接操物理地址。

本仓库内核的相关配置（`work/evalsoc/linux/.config`）：

```ini
CONFIG_DEVMEM=y
# CONFIG_STRICT_DEVMEM is not set     ← 关键：没有限制
```

| 配置 | 效果 |
| --- | --- |
| `DEVMEM=n` | 没有 `/dev/mem`，`devmem` 直接失败（最安全） |
| `DEVMEM=y` + `STRICT_DEVMEM=y` | 只允许访问"非 RAM"的 IO 区域，读 RAM 被拒 |
| `DEVMEM=y` + `STRICT_DEVMEM=n` | **任意物理地址都能 mmap**（本仓库现状，方便教学/调试） |

三个实测结果，正好对应三种地址：

| 命令 | 结果 | 原因 |
| --- | --- | --- |
| `devmem 0x10013000` | 正常返回寄存器的值 | UART 是普通 MMIO，PMP 允许 S 访问 |
| `devmem 0x1803bff8` | `Segmentation fault`（load access fault） | CLINT 是 M-only，被 **PMP** 拒绝（§2.6） |
| `devmem 0x80000000` | 正常返回（RAM 可读） | 直接映射的 RAM，`STRICT_DEVMEM` 没开 |

> 生产环境请务必关掉 `DEVMEM` 或打开 `STRICT_DEVMEM`：一个 `devmem 0x... 32 0`
> 就能把页表/驱动状态写坏，而且**不会有任何保护**。

### 7.8 buildroot、交叉工具链、sysroot 的关系

| 名词 | 是什么 | 本仓库位置 |
| --- | --- | --- |
| buildroot | 一个"自动构建嵌入式系统"的框架：工具链 + busybox + 库 + rootfs | `buildroot/`（源码）、`work/evalsoc/buildroot_initramfs/`（输出） |
| 交叉工具链 | `riscv64-unknown-linux-gnu-gcc` 等一整套 | `work/evalsoc/buildroot_initramfs/host/bin/` |
| sysroot | 目标系统的头文件 + 库，编译时 `--sysroot` 指向它 | `work/evalsoc/buildroot_initramfs/host/riscv64-buildroot-linux-gnu/sysroot/` |
| rootfs | 目标系统上跑的文件树 | `work/evalsoc/buildroot_initramfs/target/`、`images/rootfs.tar` |

为什么不能随便找个 RISC-V gcc？因为**libc 版本、ABI、头文件必须和 rootfs 里的库一致**。
buildroot 把工具链和 rootfs 一起生成，天然自洽；用外部工具链时，sysroot 一旦对不上，
症状是"编译通过、链接报 undefined reference、运行报 version not found"。

验证工具链是否可用：

```bash
TC=work/evalsoc/buildroot_initramfs/host/bin/riscv64-unknown-linux-gnu-
${TC}gcc -dumpmachine        # riscv64-buildroot-linux-gnu
${TC}gcc -print-sysroot      # .../host/riscv64-buildroot-linux-gnu/sysroot
${TC}gcc -v                  # 看 --with-arch/--with-abi
```

> 环境坑：buildroot 自带的 `gdb` 链接了 `libncursesw.so.5`，Ubuntu 24.04 已经不提供。
> `qemu_debug.sh:51-62` 专门为此准备了一个 shim 目录并设置 `LD_LIBRARY_PATH`。
> 如果你手动运行 gdb 报 `error while loading shared libraries`，就是这个原因。

**对应主文档**：§1.1 工具链变量、§5.2 案例 3（`devmem` fault）、Lab 4（MTD）、Lab 5（SPI/MMC）、Lab 8（PMP fault）。

---

## 8. QEMU：它到底模拟了什么

### 8.1 整机模拟，不是"解释 ELF"

QEMU 模拟的是**一块板子**：CPU 核、内存、UART、PLIC、CLINT、SPI 控制器、SD 卡……
它把 guest 的指令动态翻译成 host 指令（TCG），所以你能在 x86 上跑 RISC-V。

| QEMU 提供 | 对应真实硬件 | 本仓库用途 |
| --- | --- | --- |
| `nuclei_evalsoc` 机器模型 | EvalSoC 开发板 | 五级启动全流程 |
| `-cpu nuclei-ux900fd` | Nuclei UX900 核 | 含 `svpbmt/zicbom/sstc/...` 扩展 |
| `-bios freeloader.elf` | 板上的 SPI flash | 复位后第一段代码 |
| `-drive if=sd` | SD 卡槽 | `disk.img`（FAT 分区镜像） |

> 注意：QEMU 也可以 `-kernel` 直接启动 Linux，但**本仓库故意不用**——它要走
> freeloader → OpenSBI → U-Boot → Linux 的完整链路，这样镜像能原样上板。

### 8.2 把本仓库的 QEMU 命令逐项拆开

`qemu_debug.sh:126-130`（`qemu_run.sh` 同理，只是没有 `-gdb/-S`）：

```bash
qemu-system-riscv64 \
  -M nuclei_evalsoc,download=flashxip \
  -smp 8 -m 2G \
  -cpu nuclei-ux900fd,ext=_svpbmt_zicbom_sstc_sscofpmf_zba_zbb_zbc_zbs_zicond \
  -bios work/evalsoc/freeloader/freeloader.elf \
  -nographic \
  -drive file=work/evalsoc/disk.img,if=sd,format=raw \
  -gdb tcp::3333 -S
```

| 参数 | 含义 | 细节 |
| --- | --- | --- |
| `-M nuclei_evalsoc` | 机器型号 | `-M help` 实测描述："support Nuclei RISC-V 200/300/600/900 series" |
| `,download=flashxip` | 启动方式 | 从 flash 原地执行；可选 `flash/ilm/ddr/sram` |
| `-smp 8` | 8 个 hart | 对应 DTS 的 8 个 `cpu@N` |
| `-m 2G` | 2 GB DRAM | 物理 `0x80000000` 起 |
| `-cpu nuclei-ux900fd` | CPU 型号 | `-cpu help` 里能看到 `nx1000/nx600/nx900/ux1000` 等 |
| `ext=...` | 追加扩展 | 让 CPU 具备 `zicbom/sstc/...`，和 DTS 的 `riscv,isa` 对齐 |
| `-bios ...elf` | 第一个镜像 | QEMU 按 ELF 段的 **LMA** 装载（§1.2） |
| `-nographic` | 无图形 | 串口直连终端；`Ctrl-A X` 退出 |
| `-drive ...,if=sd` | SD 卡 | 一个 raw 文件，等价于一张 FAT 格式 SD 卡 |
| `-gdb tcp::3333 -S` | 调试 | 冻结在复位，等 gdb（§6） |

**复位向量为什么是 `0x1004`？** QEMU 机器里有一小段内置 boot ROM，它先把 CPU 带到
`0x1004`，再由它跳到 flash `0x20000000`。`-M nuclei_evalsoc,help` 对 `download` 的说明
正好印证了这一点（实测输出）：

```
download=<string> - Set on to tell QEMU's ROM to jump to download mode.
                    Otherwise QEMU will jump to flash base address
```

所以你看到的第一个断点是 ROM 的地址，不是 freeloader 的 `_start`——
这就是主文档坚持"第一级断点写 `break *0x1004`"的原因。

### 8.3 QEMU 和真板：哪些结论不能直接搬

| 方面 | QEMU | 真板 |
| --- | --- | --- |
| flash | 就是一个文件，随便写 | 需要烧录器，有擦写寿命 |
| 时序 | 指令几乎零延迟 | 总线等待、cache miss 都真实存在 |
| 外设 | 只模拟被用到的 | 全部都在，且可能有 errata |
| 中断 | 行为确定、可复现 | 有竞争、可能丢失 |
| 调试 | 自带 gdbstub | 需要 JTAG/OpenOCD |
| 内存 | 默认全 0、无 ECC | 上电内容随机，可能有坏块 |
| 错误 | 常常"宽容"地继续跑 | 可能直接挂死 |

所以：**QEMU 上跑通 ≠ 板上跑通**。BSP 工程师的日常就是在这两者之间找差异。

### 8.4 QEMU monitor：另一个"上帝视角"

在 `-nographic` 下按 `Ctrl-A` 再按 `C` 进入 monitor：

| 命令 | 作用 |
| --- | --- |
| `info registers` | 所有 hart 的寄存器 |
| `info mtree` | 内存/MMIO 地址空间树（查"这个地址映射到哪") |
| `info qtree` | 设备树（QEMU 视角的设备模型） |
| `xp /16x 0x80000000` | 按**物理地址**读内存（不受 guest MMU 影响） |
| `system_reset` | 复位 guest |
| `quit` | 退出 |

`info mtree` 特别好用：当你不确定 `0x10013000` 到底有没有设备时，它能直接告诉你
这段地址落在哪个 `MemoryRegion`。

### 8.5 常见 QEMU 报错

| 报错 | 原因 | 解法 |
| --- | --- | --- |
| `Could not open '...disk.img': Permission denied` | 另一个 QEMU 进程占着镜像 | `pgrep -a qemu` 找到并结束 |
| `failed to find romfile` | `-bios` 路径错 | 检查 `work/evalsoc/freeloader/freeloader.elf` 是否存在 |
| `Invalid RAMSize` | `-m` 超过机器上限 | 用 `-m 2G` |
| 串口无输出 | 没加 `-nographic`，或断点没继续 | 检查参数、gdb 里 `c` |
| `qemu-system-riscv64: command not found` | PATH 没包含 SDK 自带 QEMU | 用 `qemu_run.sh`，它会自动找 `QEMU_OPENOCD/.../bin` |

**对应主文档**：§3.1 QEMU 启动、§3.3 断点阶梯、§5 排障（pid 占用 `disk.img`）。

---

## 9. 串口与存储：最常碰的两条"外设链"

### 9.1 UART 寄存器：裸机 `putc` 只有三行

本仓库的 UART 不是 8250，而是 Nuclei 自己的（SiFive 风格）实现。寄存器定义在
`linux/drivers/tty/serial/nuclei_uart.c:28-82`：

| 偏移 | 名称 | 关键位 | 作用 |
| --- | --- | --- | --- |
| `0x00` | TXDATA | bit31 = FIFO full，bit7:0 = 数据 | 写一个字节 |
| `0x04` | RXDATA | bit31 = FIFO empty，bit7:0 = 数据 | 读一个字节 |
| `0x08` | TXCTRL | bit0 = txen，bit1 = nstop | 发送使能/停止位 |
| `0x0C` | RXCTRL | bit0 = rxen | 接收使能 |
| `0x10` | IE | bit1 = RXWM，bit0 = TXWM | 中断使能（水位） |
| `0x14` | IP | 同上 | 中断挂起状态 |
| `0x18` | DIV | 分频值 | `div = ceil(时钟 / 波特率) - 1`（`nuclei_uart.c:438`） |
| `0x1C` | SETUP | — | 收发参数 |

所以**裸机打印一个字符**就是：

```c
while (readl(base + 0x00) & (1u << 31))   /* 等 FIFO 不满 */
    ;
writel(ch, base + 0x00);                   /* 塞进去 */
```

驱动里的 `early_nuclei_serial_putc()`（`nuclei_uart.c:736-745`）就是这段逻辑的封装；
`earlycon` 和 `console` 都走这个轮询路径，所以**即使中断没起来、系统已经 panic，串口也能出字**。

### 9.2 中断链路：从设备到驱动 handler

```
UART 收到字节 → 置 IP.RXWM → PLIC（0x1c000000）→ CPU 的 S 模式外部中断（scause 最高位+9）
   → Linux irqchip（plic）→ 通用中断处理 → 驱动的 handler → tty_flip_buffer_push()
```

本仓库的中断号直接从 DTS 来（`dts:482`、`:492`、`:503`、`:524`）：

| 设备 | 中断号 | 状态 |
| --- | --- | --- |
| UART0 | 33 | okay（console） |
| UART1 | 34 | disabled |
| QSPI0（flash） | 35 | okay |
| QSPI2（SD） | 37 | okay |

guest 里验证：

```bash
cat /proc/interrupts        # 每个 CPU 上各中断的计数
```

> 如果计数一直是 0，说明设备根本没产生中断（或 IE 没开），别急着怀疑驱动。

### 9.3 存储链路一：SD 卡（块设备）

```
qspi2@0x10034000（nuclei,spi0）→ mmc@0（mmc-spi-slot）→ mmc_spi 驱动
   → /dev/mmcblk0 → 分区 /dev/mmcblk0p1（FAT）→ mount /mnt
```

QEMU 那边就是 `-drive file=disk.img,if=sd,format=raw`：**一个文件当整张卡**。

> 本机 mtools 不在默认 `PATH` 里，实际位置是 `~/.local/mtools/usr/bin/`；
> 下面用 `MT=~/.local/mtools/usr/bin` 代表这个目录（或 `export PATH=$PATH:$MT`）。

| 操作 | 命令 | 说明 |
| --- | --- | --- |
| 看镜像里有什么 | `${MT}/mdir -i work/evalsoc/disk.img ::` | 实测输出 4 个启动文件 |
| 拷文件进去 | `${MT}/mcopy -i disk.img /tmp/hello ::` | Lab 1 用的就是它 |
| 取文件出来 | `${MT}/mcopy -i disk.img ::persist.txt /tmp/` | — |
| guest 里挂载 | `mount /dev/mmcblk0p1 /mnt` | FAT 分区 |

**为什么用 mtools 而不是 `mount -o loop`？** 因为 loop 挂载需要 root，而 mtools 直接按 FAT
格式读写镜像文件，普通用户就能用。`Makefile:552-556` 生成镜像也是同一套工具：

```make
dd if=/dev/zero of=disk.img bs=$(DISK_SIZE)M count=1     # DISK_SIZE ?= 1024
mformat -F -h 64 -s 32 -t $((1024-1)) :: -i disk.img
mcopy -i disk.img boot.scr kernel.dtb uImage.lz4 uInitrd.lz4 ::
```

> `DISK_SIZE` 默认 1024（MB）。`mformat -h 64 -s 32` 分别是磁头数和每道扇区数
> （`-t` 是柱面数），几何参数不对会失败——所以 Makefile 会打印 `mformat --version`
> 提醒你（需要 >= 4.0.24）。

### 9.4 存储链路二：SPI NOR flash（MTD）

```
qspi0@0x10014000（nuclei,spi0）→ flash@0（jedec,spi-nor）→ spi-nor 驱动
   → /dev/mtd0（字符设备）+ /proc/mtd（信息）
```

| 对比项 | SD 卡（块设备） | SPI NOR（MTD） |
| --- | --- | --- |
| 访问单位 | 512 B 扇区，随便写 | 先擦除（4 KiB 扇区）再写 |
| 文件系统 | FAT/ext4 | jffs2/ubifs/squashfs（只读） |
| 用户工具 | `mount`、`dd` | `flash_erase`、`mtd_debug`、`dd` |
| 典型用途 | 放内核/rootfs/用户程序 | 放 bootloader/固件 |

所以主文档 Lab 4 里"`qspi0` 一禁用，`/proc/mtd` 就空了"——因为 MTD 设备是
`spi-nor` 驱动在 `qspi0` 的总线上枚举出来的，总线没了，设备自然没了。

### 9.5 一条 `printf` 的完整旅程（把 §7.1、§9.1、§9.2 串起来）

```
printf("hi")
  → glibc: write(1, "hi", 2)
  → ecall（cause 8）→ 内核 sys_write(64)
  → VFS: file → tty → uart_write()
  → 若 FIFO 有空位：直接写 TXDATA；否则等 TXWM 中断
  → nuclei_uart 驱动 writel() 到 0x10013000
  → UART 硬件移位输出 → QEMU 把它送到你的终端
```

而 `printk` 走的是**另一条路**：console → `uart_console_write()` → 轮询 TXDATA（不睡、不等中断）。
这就是为什么内核 panic 时还能看到最后几行日志——**console 路径不依赖中断和调度**。

### 9.6 串口问题速查

| 现象 | 可能原因 | 检查 |
| --- | --- | --- |
| 完全没输出 | 波特率/时钟不对、`console=` 写错、没 `-nographic` | `dmesg \| grep console`、DTS `clock-frequency` |
| 有输出但乱码 | `DIV` 算错（时钟频率与 DTS 不符） | `cat /proc/cmdline`、核对 `PERIPHCLK_FREQ` |
| 启动日志有，登录后没有 | `console=` 与 `stdin/stdout` 不一致 | `dts:33` 的 `console=` 与 `dts:35` 的 `stdout-path` |
| 大量输出时丢字符 | 轮询写太快、FIFO 溢出（无流控） | 降低 `loglevel`，或加流控 |
| 输入没回显 | getty 没起、`/dev/ttyNUC0` 不对 | `ps`、`ls -l /dev/ttyNUC*` |

**对应主文档**：§5.1 每层的必查命令、Lab 4（MTD）、Lab 5（SPI/MMC）、Lab 9（UART 调试）。

---

## 10. 误区、术语与自测

### 10.1 二十个高频误解

| # | 误解 | 事实 | 参见 |
| --- | --- | --- | --- |
| 1 | 内核跑在 `0x80400000` | 那是**物理加载地址**；运行时 VA 是 `0xffffffff80000000` | §3.3、§3.5 |
| 2 | 内核从 `0x80000000` 开始 | `0x80000000` 是 OpenSBI；内核在 `0x80400000` | §5.1、§3.8 |
| 3 | `0xFFFFF...` 是随便选的 | Sv39 要求高位符号扩展，内核必须待在高半区 | §3.3 |
| 4 | DTS 写 `sv39` 就是 Sv39 | Linux 自己探测，本仓库实测跑 Sv57 | §3.4 |
| 5 | `devmem` 读 CLINT 失败是缺页 | 是 **PMP** 越权（cause 5），不是 page fault（13/15） | §2.6 |
| 6 | uInitrd 的 Load Address 是 0，就加载到 0 | 0 表示"未指定"，实际用 `bootm` 的参数 `0x88300000` | §5.3 |
| 7 | 内核一入口就已经在虚拟地址运行 | 入口仍是物理地址，MMU 在 `head.S` 里才打开 | §3.5 |
| 8 | freeloader 有 `.data`/`.bss` | 链接脚本只有 `.text`，一个可写全局变量都没有 | §1.3、§4.2 |
| 9 | `make` 每次重编是坏了 | `gen-dts` 是 PHONY，DTS→DTB/U-Boot 每次都会重做 | §4.6 |
| 10 | `0x1004` 是 freeloader 的入口 | 是 QEMU 内置 boot ROM 的一小段，它再跳到 flash | §8.2 |
| 11 | 复位后 `break start_kernel` 能停住 | 那时 PC 是物理地址，符号断点要等 MMU 打开 | §3.5、§6.7 |
| 12 | GDB 能读 CLINT，guest 也能读 | 调试访问走 QEMU 内部路径，不经过 PMP 检查 | §2.6 |
| 13 | `-static` 是因为没有 libc | initramfs 里有 libc 和 loader；静态链接是为排除环境差异 | §4.5 |
| 14 | OpenSBI 是 bootloader | 它是 M 模式固件/SBI 实现；bootloader 是 U-Boot | §5.1 |
| 15 | DTB 是 U-Boot 编译的 | host 上的 `dtc` 编译，U-Boot 只负责搬运 | §5.4 |
| 16 | initramfs 里写的文件会保留 | 在内存里，重启即恢复 | §5.6 |
| 17 | SD 卡挂在 MMC 控制器上 | 本仓库是 **SPI 模式**（`mmc-spi-slot` + `CONFIG_MMC_SPI`） | §5.2、§9.3 |
| 18 | SPI flash 是块设备 | 是 MTD，需要擦除、用 `mtd-utils` | §7.4、§9.4 |
| 19 | 裸机程序也能 `printf` | 没有 libc/syscall，只能直接写 UART 寄存器 | §9.1 |
| 20 | 改了 `.c` 断点就一定对 | 符号要和正在运行的二进制匹配，否则地址错位 | §6.3 |

> 再补一条 Lab 4/5 里必问的：**没有日志 ≠ 没有生效**。DT 节点 `disabled` 或驱动没编进内核时，
> 内核不打印任何"设备/驱动缺失"，只能靠 `/proc/mtd`、`/dev/*`、
> `/sys/bus/platform/{devices,drivers}` 的**前后对比**判断（判定表见 §5.5）。

### 10.2 术语表

| 术语 | 一句话解释 |
| --- | --- |
| **AIA / PLIC / CLINT** | 中断控制器；PLIC 管外部设备，CLINT 管定时器/软中断（M-only） |
| **ASID** | 地址空间 ID，让 TLB 在进程切换时少刷一些 |
| **BSP** | Board Support Package：让一块板子跑起 Linux 的全套代码/配置 |
| **CFI** | 调试信息里的"调用帧规则"，`bt` 靠它还原栈 |
| **DDR** | 动态内存（本仓库 `0x80000000` 起，2 GB） |
| **DM** | U-Boot 的驱动模型（Device Model） |
| **DTB / DTS** | 设备树的二进制/源码形式 |
| **EL2 / HS** | 虚拟化扩展里的特权级（本仓库未用） |
| **FIT** | Flattened Image Tree，uImage 的现代替代品 |
| **hart** | RISC-V 的"硬件线程"（一个核或一个 SMT 线程） |
| **initramfs** | 打包进启动镜像的内存根文件系统 |
| **LMA / VMA** | 装载地址 / 运行时（链接）地址 |
| **MMIO** | 把设备寄存器映射到物理地址空间 |
| **MTD** | Memory Technology Device，flash 的抽象层 |
| **PMP** | 物理内存保护，M 模式给 S/U 画的围栏 |
| **RSP** | GDB 远程调试协议 |
| **SBI** | S 模式请求 M 模式服务的接口（`ecall`） |
| **SPL** | U-Boot 的精简第一阶段加载器（本仓库未用，直接跑完整 U-Boot） |
| **Sv39/48/57** | RISC-V 的 3/4/5 级页表模式（VA 39/48/57 位） |
| **uImage** | U-Boot legacy 镜像格式（64 字节头 + 载荷） |
| **vermagic** | 内核模块的"版本指纹"，不匹配就拒绝加载 |
| **XIP** | 原地执行，代码直接在 flash 上跑 |
| **原子操作** | `lr/sc`、`amoswap`，用于锁和无锁结构 |
| **缺页** | 页表无效或权限不符引发的异常（cause 12/13/15） |
| **直接映射** | 物理内存的线性窗口（`PAGE_OFFSET` 起） |
| **内核线程** | 只在内核态运行的任务（`kworker` 等） |
| **字符/块设备** | 按字节访问 / 按扇区访问的设备抽象 |

### 10.3 自测：15 个问题（答案在右）

| # | 问题 | 答案 |
| --- | --- | --- |
| 1 | 为什么内核链接地址是 `0xffffffff80000000`？ | Sv39 高位必须符号扩展 → 内核在高半区；顶部留 2 GB 给镜像/BPF（`pgtable.h:21-23`） |
| 2 | `0x80400000` 和 `0xffffffff80000000` 是什么关系？ | 前者是 `bootm` 装载的物理地址，后者是 ELF 链接的虚拟地址；MMU 打开后 PC 落到后者 |
| 3 | PMP 拒绝和缺页的 `scause` 分别是多少？ | PMP：5（load）/7（store）；缺页：13（load）/15（store）/12（fetch） |
| 4 | freeloader 没有 `.data`，它怎么保存"启动到哪一步"？ | 写到 DDR 固定地址 `0x80101000` 的 boot flag（`freeloader.S:26-29`） |
| 5 | uImage 头 Load=`0x80400000`，为什么 `boot.scr` 把它放到 `0x83000000`？ | `0x83000000` 放的是**压缩文件**；`bootm` 解压到头部写的 `0x80400000` |
| 6 | uInitrd 头里 Load=0 意味着什么？ | "未指定"，实际地址由 `bootm` 第二个参数 `0x88300000` 决定 |
| 7 | 复位后 `break start_kernel` 为什么不停？ | 那时 `satp=Bare`，PC 是物理地址；符号地址是 VA，要等 MMU 打开 |
| 8 | 为什么 GDB 能读 CLINT，`devmem` 不能？ | GDB 走 QEMU 调试通道，不经过 guest 的 PMP 检查 |
| 9 | 为什么 `make bootimages` 每次都要重编 DTB/U-Boot？ | `gen-dts` 是 `.PHONY`，DTS 预处理目标依赖它（`Makefile:315/323`） |
| 10 | `mret` 做了哪四件事？ | PC←mepc；特权级←MPP；MIE←MPIE；MPP←U |
| 11 | S 模式直接读 `mstatus` 会怎样？ | illegal instruction（cause 2），必须通过 SBI |
| 12 | SD 卡和 SPI flash 在 Linux 里各是什么设备？ | SD：块设备 `mmcblk0`（`mmc-spi-slot`）；flash：MTD `mtd0`（`jedec,spi-nor`） |
| 13 | 内核栈多大？为什么不能放大局部数组？ | 16 KiB（`CONFIG_THREAD_SIZE_ORDER=2`）；溢出会踩坏相邻内存且难查 |
| 14 | 为什么要多次 `add-symbol-file`？ | freeloader/OpenSBI/U-Boot/内核是四个独立 ELF，各有各的链接地址 |
| 15 | 什么时候必须 `fence.i`？ | 写完指令后要执行（模块加载、ftrace、freeloader 搬 `_copy_data`） |

### 10.4 附录 A：命令速查

**Host（在仓库根目录）**

```bash
# 构建
make bootimages                 # 内核 + DTB + OpenSBI + U-Boot + 镜像
make gendisk                    # 生成 disk.img
make freeloader                 # 只重编 freeloader
make -n bootimages              # 只打印命令

# 运行 / 调试
export PATH=$PATH:~/.local/mtools/usr/bin   # make gendisk 需要 mformat
./qemu_run.sh                   # 正常启动
./qemu_debug.sh                 # 带 gdbstub（-S 冻结）
work/evalsoc/buildroot_initramfs/host/bin/riscv64-unknown-linux-gnu-gdb \
    -q -x work/evalsoc/debug_qemu.gdb

# 看镜像
readelf -h/-l/-S <elf>
nm -n <elf> | grep <sym>          # host binutils 能读 RISC-V ELF
OBJDUMP=work/evalsoc/buildroot_initramfs/host/bin/riscv64-unknown-linux-gnu-objdump
$OBJDUMP -d <elf> --start-address=0x... --stop-address=0x...
work/evalsoc/u-boot/tools/mkimage -l work/evalsoc/boot/uImage.lz4
~/.local/mtools/usr/bin/mcopy -i work/evalsoc/disk.img /tmp/hello ::
~/.local/mtools/usr/bin/mdir -i work/evalsoc/disk.img ::
```

**Guest（串口里）**

```bash
cat /proc/cmdline
cat /proc/cpuinfo | grep -E 'mmu|isa'
cat /proc/mtd ; cat /proc/partitions ; cat /proc/interrupts
ls /proc/device-tree/
ls /sys/bus/platform/drivers/ | grep nuclei
dmesg | grep -iE 'nuclei|spi|mmc|mtd'
mount /dev/mmcblk0p1 /mnt
devmem 0x10013000
```

### 10.5 附录 B：文件索引（本手册引用到的每一处）

| 路径 | 作用 | 本手册章节 |
| --- | --- | --- |
| `Makefile` | 顶层构建：`bootimages`、`gendisk`、`gen-dts` | §4.6、§5.3、§9.3 |
| `conf/evalsoc/build.mk` | `FW_TEXT_START`、`UIMAGE_AE_CMD`、QEMU 机器参数 | §3.4、§5.3、§8.2 |
| `conf/evalsoc/nuclei_rv64imafdc.dts` | 设备树源文件（地址/中断/bootargs） | §1.4、§3.4、§5.4、§9.2 |
| `conf/evalsoc/uboot.cmd` | U-Boot 启动脚本（`fatload` + `bootm`） | §5.2 |
| `conf/evalsoc/freeloader.mk` | `DDR_BASE=0x80000000` | §4.6 |
| `freeloader/freeloader.S` | L1 裸机代码（拷贝、flags、`_copy_data`） | §1.3、§2.3、§3.7 |
| `freeloader/linker.lds` | 只有 `.text` 的链接脚本 + payload 符号 | §1.3、§4.3 |
| `opensbi/platform/generic/objects.mk` | `FW_JUMP_ADDR`/`FW_JUMP_FDT_ADDR` | §5.1 |
| `opensbi/lib/sbi/sbi_hart.c` | `mret` 交权（mepc/MPP/a0/a1） | §2.4 |
| `opensbi/lib/sbi/sbi_domain.c` | root domain 的兜底 region（S/U 可访问） | §2.6 |
| `opensbi/lib/sbi/sbi_version.h` | `OPENSBI_VERSION_MAJOR/MINOR`（=1.3） | §5.1 |
| `opensbi/include/sbi/sbi_ecall_interface.h` | SBI 扩展号（`0x01/0x02/0x08`） | §2.5 |
| `opensbi/lib/utils/timer/aclint_mtimer.c` | CLINT 登记为 M-only（PMP 效果） | §2.6 |
| `linux/arch/riscv/kernel/head.S` | `setup_vm` → 开 MMU → `sfence.vma` | §3.5 |
| `linux/arch/riscv/mm/init.c` | `PAGE_OFFSET`、直接映射、`set_satp_mode` | §3.4 |
| `linux/arch/riscv/mm/fault.c` | `do_page_fault()`（cause 12/13/15） | §3.2 |
| `linux/arch/riscv/kernel/traps.c` | `do_trap_load_fault`（cause 5）、`do_page_fault` | §2.6 |
| `linux/arch/riscv/Makefile` | `-mcmodel=medany`（`CONFIG_CMODEL_MEDANY`） | §3.5 |
| `linux/drivers/base/platform.c` | `platform_bus_type`、`platform_match()`（compatible 匹配） | §5.5 |
| `linux/drivers/base/dd.c` | `driver_sysfs_add()` 建双向链接、`really_probe()` | §5.5 |
| `linux/drivers/of/platform.c` | `of_device_make_bus_id()`（sysfs 名 `10014000.spi` 的来源） | §5.5 |
| `u-boot/boot/bootmeth_script.c` | 先找 `boot.scr.uimg`，再找 `boot.scr` | §5.2 |
| `linux/arch/riscv/include/asm/page.h` | `PAGE_OFFSET` / `PAGE_OFFSET_L3` | §3.4 |
| `linux/arch/riscv/include/asm/pgtable.h` | `KERNEL_LINK_ADDR`、模块区 | §3.3 |
| `linux/arch/riscv/include/asm/current.h` | `current` 存在 `tp` | §7.2 |
| `linux/drivers/tty/serial/nuclei_uart.c` | UART 寄存器/console/earlycon | §5.5、§9.1 |
| `linux/drivers/spi/spi-nuclei.c` | SPI 控制器驱动（`nuclei,spi0`） | §5.5、§9.3 |
| `qemu_debug.sh` / `qemu_run.sh` | QEMU 启动参数、gdb 文件生成 | §6.2、§8.2 |
| `work/evalsoc/debug_qemu.gdb` | `file` + `target remote` + 三个 `add-symbol-file` | §6.3 |
| `QEMU_GUEST_GUIDE.md` | guest 侧实测记录（`mmu sv57`、8 核） | §3.4 |
| `work/evalsoc/buildroot_initramfs/{host,target}` | 交叉工具链 / sysroot / rootfs | §4.5、§7.8 |
| `work/evalsoc/linux/.config` | `DEVMEM`、`STRICT_DEVMEM`、`THREAD_SIZE_ORDER` | §3.4、§7.3、§7.7 |
| `work/evalsoc/u-boot/.config` | `BOOTCOMMAND`、`MMC_SPI` | §5.2 |

### 10.6 附录 C：本文的数据是怎么验证的

表中所有"实测"都可用下面命令复现（在仓库根目录执行）：

```bash
# 1. 内核 ELF 入口 = 0xffffffff80000000
readelf -h work/evalsoc/linux/vmlinux | grep Entry

# 2. freeloader 只有一个 LOAD 段，VMA=LMA=0x20000000
readelf -l work/evalsoc/freeloader/freeloader.elf | head -12

# 3. freeloader 没有 .data/.bss，大小 714944
size work/evalsoc/freeloader/freeloader.elf

# 4. OpenSBI/U-Boot/DTB 在 flash 里的偏移
nm -n work/evalsoc/freeloader/freeloader.elf | grep -E ' (sbi|_end_sbi|uboot|fdt)$'

# 5. uImage/uInitrd/boot.scr 的头字段
work/evalsoc/u-boot/tools/mkimage -l work/evalsoc/boot/uImage.lz4
work/evalsoc/u-boot/tools/mkimage -l work/evalsoc/boot/uInitrd.lz4
work/evalsoc/u-boot/tools/mkimage -l work/evalsoc/boot/boot.scr

# 6. U-Boot 启动脚本原文
strings work/evalsoc/boot/boot.scr

# 7. 内核配置（DEVMEM / 内核栈 / MODULES）
grep -E 'CONFIG_(DEVMEM|STRICT_DEVMEM|THREAD_SIZE_ORDER|MODULES|RANDOMIZE_BASE)' \
     work/evalsoc/linux/.config

# 8. QEMU 机器与 CPU 列表
QEMU_OPENOCD/nuclei-qemu-*/qemu/bin/qemu-system-riscv64 -M help | grep nuclei
QEMU_OPENOCD/nuclei-qemu-*/qemu/bin/qemu-system-riscv64 -cpu help | grep nuclei

# 9. guest 里运行时信息（启动后）
cat /proc/cpuinfo | grep -E 'mmu|isa'
cat /proc/cmdline
cat /proc/mtd
```

> 说明：
> - 文中的**行号**（如 `traps.c:182`）以当前工作区的源码为准，SDK 升级后可能偏移，
>   用 `grep -n <函数名>` 重新定位即可；
> - 文中标"实测"的输出均来自本机 `work/evalsoc/` 下的构建产物（QEMU 9.0.4 / Linux 6.6.129+）；
> - 没有标注的命令/输出属于**通用知识**（如 RSP 包格式、Sv39 页表布局），
>   不属于本仓库的实测数据。

---

## 结语：建议的阅读顺序

如果你只有一小时：

1. **§0.3 的启动链图 + 地址空间表**（10 分钟）——先建立"谁在哪"的直觉；
2. **§3.3 为什么是 `0xFFFFF...` + §2.6 PMP**（15 分钟）——主文档里最容易卡住的两处；
3. **§6.2~6.4 GDB/断点原理**（15 分钟）——然后立刻去做主文档 Lab 8；
4. 剩下的章节**用到再查**。

如果你要改代码：

- 改设备树 → §5.4、§5.5
- 改启动地址/镜像格式 → §1.2、§4.2、§5.1~5.3
- 驱动不 probe → §5.5、§7.5
- 调试跑飞 → §6.6~6.8
- 存储相关 → §7.4、§9.3~9.4

配合主文档使用：本手册解释"为什么"，主文档负责"怎么做"。
每读完一节，回到主文档做对应实验——**断点停一次，胜过读十页**。

<!-- END_OF_DOC -->
