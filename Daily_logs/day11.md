Day 11｜Freeloader、ELF 与物理内存布局
预计投入：3～4 小时

核心问题：freeloader.elf 中的一串二进制数据，究竟是如何成为 CPU 可以执行的程序的？

今天的研究范围控制在 Freeloader 将控制权交给 OpenSBI 之前。暂不深入 OpenSBI 内部实现。
子目标一：理解 ELF 文件的加载机制（45 min）
研究问题
CPU 能够直接执行 ELF 文件吗？ELF 文件中的内容如何映射到物理内存？
-**RE**：不能，cpu只能执行机器指令流，ELF不是bin（比如说开头有文件头elf header），cpu直接执行会跑飞。需要有操作系统的elf加载器或者烧录器剥离出bin,放到指定位置(0x20000000)，cpu才能运行。
TODO
- [X] 使用 readelf 查看 freeloader.elf 的 ELF Header。
- [X] 查看 Program Header，重点研究 LOAD 段。
- [X] 查看 Section Header，区分 .text、.rodata、.data、.bss。
- [X] 理解 Section 和 Segment 的区别。
- [X] 理解文件偏移与加载地址之间的关系。
推荐命令
readelf -h freeloader.elf
readelf -lW freeloader.elf
readelf -SW freeloader.elf
readelf -sW freeloader.elf

重点关注 Program Header 中的以下字段：
字段	含义
Offset	在 ELF 文件中的偏移
VirtAddr	虚拟地址
PhysAddr	物理地址字段，具体用途取决于加载器
FileSiz	在文件中占用的大小
MemSiz	在内存中占用的大小
Flg	读、写、执行权限
Align	对齐要求
实验题
昨天的技术文档记录了以下数据：
内容	ELF 文件偏移	Flash 链接地址
fw_jump.bin	0x2CC0	0x20001CC0
u-boot.bin	0x44BE8	0x20043BE8
platform DTB	0xADA68	0x200ACA68
尝试依据 PT_LOAD 的信息，独立计算这三个地址。

对于某个包含目标数据的加载段，可以使用：
加载地址 = 段加载基址 + 文件偏移 - 段文件偏移

注意确认当前加载器实际采用的地址字段。

验收标准：能够解释为什么 ELF 文件偏移 0x2CC0 对应 Flash 地址 0x20001CC0。
-**RE**:elf中LOAD段偏移地址是0x1000，对应入口地址0x20000000。所以elf中0x1000-0x2CC0对应Flash中0x20000000-0x20001CC0。
子目标二：理解链接脚本与固件组织（45 min）
研究问题
为什么 freeloader.elf 中会包含 OpenSBI、U-Boot 和设备树？
-RE:由链接脚本指定
TODO
- [x] 阅读 freeloader 的 linker.lds。
- [x] 找到 ENTRY(_start)。
- [x] 查明 Flash 和 DDR 地址的定义来源。
- [x] 理解链接脚本中的位置计数器 .。
- [x] 查找 sbi、_end_sbi 等符号的定义。
- [x] 查明外部二进制文件如何嵌入 ELF。
- [x] 对照 freeloader.map 验证链接结果。
重点理解以下语法：
ENTRY()：指定入口地址
MEMORY
SECTIONS
ALIGN()：ALIGN（8）,8字节对齐，方便64位指令(ld/sd)高效率写入内存
KEEP()：防止链接器把纯数据当成“未引用代码”裁剪掉
AT()

以及汇编中的：
**.incbin**： 
.incbin "opensbi.bin" --把.bin拼接到这个位置。

实际工程中未使用的语法暂时跳过。
需要建立的概念
概念	含义
VMA	链接器为节指定的运行地址
LMA	链接器为节指定的加载地址
File Offset	数据在文件中的位置
Entry Point	ELF 声明的程序入口
Symbol	链接过程中确定的符号
特别注意，昨天看到的 fw_jump.bin 在 Flash 中的存放地址和 OpenSBI 自身的运行地址，涉及两个独立固件的链接与加载过程，不能简单地全部归结为同一个 ELF 的 VMA/LMA。

验收标准：能够解释 freeloader.elf 是如何将多个独立构建的固件组织在一起的。
-RE：通过链接脚本，将不同的段拼接成freeloader.elf；而各个段位于freeloader.s,又把独立的二进制文件进行拷贝。
子目标三：阅读 Freeloader 的搬运与跳转逻辑（60 min）
这是今天最重要的部分。
研究问题
在没有操作系统、没有文件系统服务的早期启动阶段，固件如何完成搬运？
TODO
- [x] 从 freeloader.S 的 _start 开始阅读。
- [x] 确认启动阶段如何区分各个 hart。
- [x] 查明栈指针在哪里初始化，是否已经使用栈。
- [x] 阅读 _copy_data 的实现。
- [x] 追踪 OpenSBI 的搬运过程。
- [x] 追踪 U-Boot 的搬运过程。
- [x] 追踪 platform DTB 的搬运过程。
- [ ] 查明跳转至 OpenSBI 前的寄存器状态。
你昨天已经读到了这段代码：
/* move _copy_data() to DDR region */
li t0, COPY_START_BASE
lla t1, _copy_data
addi t2, t1, 32
call _copy_data

/* move data from NOR to DDR */
li t0, OPENSBI_START_BASE
lla t1, sbi
lla t2, _end_sbi

今天重点回答：
1. 为什么要先搬运 _copy_data 函数自身？
2. 32 这个数字从何而来？
3. t0、t1、t2 分别承担什么职责？
4. lla 和 li 有什么区别？
5. 搬运完可执行代码后，是否需要进行指令流同步？源码如何处理？
6. 为什么最后使用 jr t0 跳转？
建立物理内存布局图
根据昨天的静态分析，目前得到的初步模型如下

验收标准：能够不看源码，口述 Freeloader 的主要执行流程，并解释每次搬运的源地址、目标地址和长度。
子目标四：GDB 动态验证（45～60 min）
如果前三个子目标耗时较长，这部分可以顺延到 Day 12。
研究问题
实际 CPU 的执行行为是否与我们通过源码推导出的模型一致？
实验一：CPU 复位入口
使用 QEMU 的 -S 和 GDB 调试功能，在 CPU 执行之前连接。
info registers
p/x $pc
x/10i $pc

- [ ] 观察初始 PC。
- [ ] 判断初始 PC 是否为 0x20000000。
- [ ] 如果不同，确认中间是否存在复位跳板或 BootROM。
实验二：观察固件搬运
hbreak *0x20000000
hbreak *0x80000000
continue

在搬运前后分别观察：
# Flash 中的 OpenSBI 镜像
x/16wx 0x20001cc0

# DDR 中的目标区域
x/16wx 0x80000000

- [ ] 记录搬运前 DDR 的内容。
- [ ] 记录搬运后 DDR 的内容。
- [ ] 对比源地址与目标地址的数据。
- [ ] 确认 CPU 开始执行 DDR 中的指令。
实验三：观察控制权交接
在 OpenSBI 入口观察：
p/x $pc
p/x $a0
p/x $a1
p/x $satp

x/10i $pc
x/8bx $a1

关注：
寄存器	预期含义
PC	OpenSBI 入口地址
a0	hart ID
a1	DTB 地址
satp	当前地址转换配置
若 a1 指向有效的 FDT，可以检查开头四个字节：
d0 0d fe ed

这是 FDT 的 Magic Number。

验收标准：获得一次 Freeloader 向 OpenSBI 交接控制权的实测证据。
子目标五：AI 工程化训练（融入实验）
今天建议采用先预测、再验证、后审查的方式。

你可以让 Codex 分析 Freeloader，但要求它提供可验证的结论：
请只读分析 freeloader.S、linker.lds、
freeloader.map 和 freeloader.elf。

1. 梳理启动代码的主要执行路径。
2. 提取所有固件搬运操作。
3. 列出源地址、目标地址、长度及其定义来源。
4. 分析跳转至 OpenSBI 前的寄存器状态。
5. 为每项关键结论设计 GDB 验证方法。

要求：
- 引用具体源码路径和行号。
- 区分编译期、链接期和运行期行为。
- 区分静态推断与动态实测。
- 不修改工程，不执行构建。

你负责审查它对地址、汇编指令和执行顺序的理解。
Day 11 时间预算
优先级	任务	时间
P0	ELF 加载机制	45 min
P0	链接脚本与固件组织	45 min
P0	Freeloader 搬运逻辑	60 min
P1	GDB 动态验证	45～60 min
P0	日志整理	15 min
最低完成标准：前三个子目标，约2.5小时。
今天暂不展开
- OpenSBI 内部初始化
- PMP 与特权级切换细节
- U-Boot 重定位机制
- Linux 设备树解析
- AMP 多核异构固件
- ELF 动态链接与共享库
- GCC、链接器内部实现
Day 11 最终验收问题
假设你正在参加一家芯片原厂的 BSP 工程师面试，面试官问你：
我们现在有一个 RISC-V SoC，Flash 映射在 0x20000000，DDR 映射在 0x80000000。如果要让 CPU 上电后执行存放在 Flash 中的 OpenSBI 和 U-Boot，你会怎样组织固件镜像、设计链接脚本，并验证它们正确运行？

#下午
#1.理解 ELF 文件的加载机制
##1.1  查看freeloader.elf 的 ELF Header
架构：RISCV
指令集扩展：RVC
浮点ABI：双精度浮点
入口地址：0x20000000
program headers:2个
section headers：13个

```bash
readelf -h freeloader.elf
ELF Header:
  Magic:   7f 45 4c 46 02 01 01 00 00 00 00 00 00 00 00 00 
  Class:                             ELF64
  Data:                              2's complement, little endian
  Version:                           1 (current)
  OS/ABI:                            UNIX - System V
  ABI Version:                       0
  Type:                              EXEC (Executable file)
  Machine:                           RISC-V
  Version:                           0x1
  Entry point address:               0x20000000
  Start of program headers:          64 (bytes into file)
  Start of section headers:          721920 (bytes into file)
  Flags:                             0x5, RVC, double-float ABI
  Size of this header:               64 (bytes)
  Size of program headers:           56 (bytes)
  Number of program headers:         2
  Size of section headers:           64 (bytes)
  Number of section headers:         13
  Section header string table index: 12

```
##1.2 查看 Program Header，重点研究 LOAD 段
elf内有2个段，真正加载的为LOAD段
LOAD段偏移为0x10000
VMA=LMA=0x20000000，加载地址=运行地址，并且与入口地址一致
Filesize=0xae8c0（约698.2KB）
Flag只有R E不可写
分析：
1.只有LOAD段且RE不可写，说明没有.data和.bss段，纯汇编。
进一步分析，可能是flashxip原地执行（flashxip只能读）
2.正常汇编代码最多几KB。此文件内嵌约700KB payload,说明包含其它镜像
```bash
readelf -l freeloader.elf
Program Headers:
  Type           Offset             VirtAddr           PhysAddr
                 FileSiz            MemSiz              Flags  Align
  RISCV_ATTRIBUT 0x00000000000af8c0 0x0000000000000000 0x0000000000000000
                 0x0000000000000061 0x0000000000000000  R      0x1
  LOAD           0x0000000000001000 0x0000000020000000 0x0000000020000000
                 0x00000000000ae8c0 0x00000000000ae8c0  R E    0x1000
 Section to Segment mapping:
  Segment Sections...
   00     .riscv.attributes 
   01     .text
```
##1.3 查看 Symbol Table

readelf- s查看符号表（Symbol Table）
注意sbi、uboot、ftd（设备树）镜像的地址
注意_start入口的地址
包含 .debug_line、.debug_info，包含调试信息，可调试。
```bash
readelf -s freeloader.elf 

Symbol table '.symtab' contains 42 entries:
   Num:    Value          Size Type    Bind   Vis      Ndx Name
     0: 0000000000000000     0 NOTYPE  LOCAL  DEFAULT  UND 
     1: 0000000020000000     0 SECTION LOCAL  DEFAULT    1 .text
     2: 00000000200ae8c0     0 SECTION LOCAL  DEFAULT    2 .riscv.jvt
     3: 0000000000000000     0 SECTION LOCAL  DEFAULT    3 .riscv.attributes
     4: 0000000000000000     0 SECTION LOCAL  DEFAULT    4 .debug_line
     5: 0000000000000000     0 SECTION LOCAL  DEFAULT    5 .debug_line_str
     6: 0000000000000000     0 SECTION LOCAL  DEFAULT    6 .debug_info
     7: 0000000000000000     0 SECTION LOCAL  DEFAULT    7 .debug_abbrev
     8: 0000000000000000     0 SECTION LOCAL  DEFAULT    8 .debug_aranges
     9: 0000000000000000     0 SECTION LOCAL  DEFAULT    9 .debug_str
    10: 0000000000000000     0 FILE    LOCAL  DEFAULT  ABS cc4bIyuh.o
    11: 0000000020000000     0 NOTYPE  LOCAL  DEFAULT    1 $xrv64i2p0_m2p0_[...]
    12: 0000000020000004     0 NOTYPE  LOCAL  DEFAULT    1 _get_smpbase
    13: 0000000020000300     0 NOTYPE  LOCAL  DEFAULT    1 _try_smp_fail
    14: 000000002000002a     0 NOTYPE  LOCAL  DEFAULT    1 _get_iregion
    15: 000000002000006a     0 NOTYPE  LOCAL  DEFAULT    1 _init
    16: 00000000200002c0     0 NOTYPE  LOCAL  DEFAULT    1 exc_entry
    17: 0000000020000076     0 NOTYPE  LOCAL  DEFAULT    1 _enable_smp
    18: 0000000020000086     0 NOTYPE  LOCAL  DEFAULT    1 _enable_l2
    19: 000000002000009c     0 NOTYPE  LOCAL  DEFAULT    1 _enable_l1
    20: 00000000200000b2     0 NOTYPE  LOCAL  DEFAULT    1 _disable_ilm
    21: 00000000200000c8     0 NOTYPE  LOCAL  DEFAULT    1 _disable_dlm
    22: 00000000200000de     0 NOTYPE  LOCAL  DEFAULT    1 _check_hart
    23: 0000000020000170     0 NOTYPE  LOCAL  DEFAULT    1 _copy_image
    24: 00000000200000e4     0 NOTYPE  LOCAL  DEFAULT    1 _wait_copy
    25: 0000000020001000     0 NOTYPE  LOCAL  DEFAULT    1 _dead_loop_amp
    26: 00000000200000f8     0 NOTYPE  LOCAL  DEFAULT    1 _loop_wait
    27: 0000000020000122     0 NOTYPE  LOCAL  DEFAULT    1 _start_smporamp
    28: 000000002000012e     0 NOTYPE  LOCAL  DEFAULT    1 _start_amp
    29: 0000000020000242     0 NOTYPE  LOCAL  DEFAULT    1 _start_boot
    30: 0000000020000290     0 NOTYPE  LOCAL  DEFAULT    1 _copy_data
    31: 0000000020000290     0 NOTYPE  LOCAL  DEFAULT    1 _loop
    32: 0000000020001000     0 NOTYPE  LOCAL  DEFAULT    1 _deadloop
    33: 00000000200aca68     0 NOTYPE  GLOBAL DEFAULT    1 _end_uboot
    34: 0000000020000000     0 NOTYPE  GLOBAL DEFAULT  ABS FLASH_BASE
    35: 00000000200ae8c0     0 NOTYPE  GLOBAL DEFAULT    1 _end_fdt
    36: 00000000200aca68     0 OBJECT  GLOBAL DEFAULT    1 fdt
    37: 0000000002000000     0 NOTYPE  GLOBAL DEFAULT  ABS FLASH_SIZE
    38: 0000000020001cc0     0 OBJECT  GLOBAL DEFAULT    1 sbi
    39: 0000000020043be8     0 OBJECT  GLOBAL DEFAULT    1 uboot
    40: 0000000020000000     0 NOTYPE  GLOBAL DEFAULT    1 _start
    41: 0000000020043be8     0 NOTYPE  GLOBAL DEFAULT    1 _end_sbi
```
##1.4 查看 Section Header，区分 .text、.rodata、.data、.bss
readelf -S查看 section header.
只有.text段，真正参与运行的只有它。
```bash
readelf -S freeloader.elf 
There are 13 section headers, starting at offset 0xb0400:

Section Headers:
  [Nr] Name              Type             Address           Offset
       Size              EntSize          Flags  Link  Info  Align
  [ 0]                   NULL             0000000000000000  00000000
       0000000000000000  0000000000000000           0     0     0
  [ 1] .text             PROGBITS         0000000020000000  00001000
       00000000000ae8c0  0000000000000000  AX       0     0     4096
  [ 2] .riscv.jvt        PROGBITS         00000000200ae8c0  000af8c0
       0000000000000000  0000000000000000  AX       0     0     1
  [ 3] .riscv.attributes RISCV_ATTRIBUTE  0000000000000000  000af8c0
       0000000000000061  0000000000000000           0     0     1
  [ 4] .debug_line       PROGBITS         0000000000000000  000af921
       00000000000003dc  0000000000000000           0     0     1
  [ 5] .debug_line_str   PROGBITS         0000000000000000  000afcfd
       0000000000000039  0000000000000001  MS       0     0     1
  [ 6] .debug_info       PROGBITS         0000000000000000  000afd36
       0000000000000029  0000000000000000           0     0     1
  [ 7] .debug_abbrev     PROGBITS         0000000000000000  000afd5f
       0000000000000014  0000000000000000           0     0     1
  [ 8] .debug_aranges    PROGBITS         0000000000000000  000afd80
       0000000000000030  0000000000000000           0     0     16
  [ 9] .debug_str        PROGBITS         0000000000000000  000afdb0
       0000000000000045  0000000000000001  MS       0     0     1
  [10] .symtab           SYMTAB           0000000000000000  000afdf8
       00000000000003f0  0000000000000018          11    33     8
  [11] .strtab           STRTAB           0000000000000000  000b01e8
       0000000000000187  0000000000000000           0     0     1
  [12] .shstrtab         STRTAB           0000000000000000  000b036f
       000000000000008e  0000000000000000           0     0     1
Key to Flags:
  W (write), A (alloc), X (execute), M (merge), S (strings), I (info),
  L (link order), O (extra OS processing required), G (group), T (TLS),
  C (compressed), x (unknown), o (OS
```
##1.5 理解 Section 和 Segment 的区别
section(节) ：按内容用途划分，编译/链接/调试相关
segment（段）：按内存权限REW和加载方式划分，加载器、bootloader相关
**链接器生成可执行文件时，会把多个section打包进同一个segment**
比如说freeloader.elf,有13个section，但是只有2个segment.
加载器只负责把LOAD放在0x20000000。
注意readelf -l的输出底部，列出section和segment的关系
##1.5 理解文件偏移与加载地址之间的关系。
文件偏移offset：数据在elf内偏移的位置
加载地址（VMA/LMA）:数据在内存中存放/运行的地址
举例说
  • LOAD 段：Offset = 0x1000，Addr = 0x20000000，Size = 0xae8c0
  • 说明 ELF 文件里的 0x1000 ~ 0xaf8bf（offset+size），对应芯片内存/Flash 的 0x20000000 ~
  0x200ae8bf(addr+size)。
  
#2. freeloader.elf 如何包含 OpenSBI、U-Boot 和设备树

#2.1 阅读 freeloader 的 linker.lds。
文件链接：
file:///home/k/SOC_SDK/nuclei-linux-sdk/freeloader/linker.lds
file:///home/k/SOC_SDK/nuclei-linux-sdk/work/evalsoc/freeloader/memory.lds#L1-L2
linker.lds做了什么？
1.指定elf header中的架构riscv和入口地址_start

```ld
OUTPUT_ARCH( "riscv" )

ENTRY( _start )
```
2.引入memory.lds,声明flash只读，指定起始地址和长度
```ld
INCLUDE memory.lds

MEMORY
{
    /* current nuclei fpga emulation board's mcu spiflash size is only 4MB */
    /* but still put 32M here, for BOOT_MODE=flash to make build pass */
    flash (rxai!w) : ORIGIN = FLASH_BASE, LENGTH = FLASH_SIZE
}
在memory.lds中，只有以下两行代码：
```ld
FLASH_BASE = 0x20000000;
FLASH_SIZE = 32M;
```
3.打包引导代码和payload：
 *(.text)：freeloader 自身的汇编启动代码
 *(.bootrom)：可选 BootROM
 *(.sbipayload)：OpenSBI 镜像
 *(.ubootpayload)：U-Boot 镜像
 *(.fdtpayload)：设备树 DTB
 *(.ampfwpayloadc1) ~ *(.ampfwpayloadc7)：最多 7 个 AMP 从核固件
 *(.kernelpayload) / *(.initrdpayload)：可选直接内嵌的 Linux 内核与
  initrd
4.
GNU ld的分配语法：
.section_name : { ... } >VMA区域 AT>LMA区域
这里直接用
} >flash
也就是VMA=LMA，都在flash中。
#2.2 找到 ENTRY(_start)。
位于linker.lds
#2.3 查明 Flash 和 DDR 地址的定义来源。
位于conf/freeloader.mk
DDR_BASE ?= 0x80000000
FLASH_BASE ?= 0x20000000
#2.4 理解链接脚本中的位置计数器 .
位置计数器location counter：就是“.”
代表链接器当前正在摆放内容的输出地址VMA.
每放入一个输入节，.会自动向后递增该节的大小。

lds语法：
.text :  ------输出节，最终elf里生成的节名
  {
  ……
  KEEP (*(.text))------输入节，*匹配所有参与链接的.o文件；（.text）从.o文件中找出名为.text的输入节。**在大括号内写上这一行，链接器就会把对应的内容拷贝进来。**
  
  ……
  }>flash
#2.5 查找 sbi、_end_sbi 等符号的定义。
链接脚本中要拼接的.sbipayload在哪？
位于freeloader/freeloader.s
通过‘a’为opensbi.bin分配内存
```asm
.section .sbipayload,"a"
.global sbi
.type sbi, @object
sbi:
.incbin "opensbi.bin"
```
链接脚本中通过位置计数器定义_end_sbi
```asm
PROVIDE (_end_sbi = .);
```
#2.6 查明外部二进制文件如何嵌入 ELF。
举例来说
opensbi.bin--->freeloader.s 的.sbipayload段进行incbin--->链接脚本拼接.sbipayload段---->生成elf文件
#2.7 对照 freeloader.map 验证链接结果。
freeloader.map位于work/evalsoc/freeloader
```map

.text           0x0000000020000000    0xae8c0
 *(.text)
 .text          0x0000000020000000     0x1cc0 /tmp/cc4bIyuh.o
                0x0000000020000000                _start
                0x0000000020001cc0                . = ALIGN (0x8)
 *fill*         0x0000000020001cc0        0x0 
 *(.bootrom)
                0x0000000020001cc0                . = ALIGN (0x8)
                [!provide]                        PROVIDE (_end_bootrom = .)
                0x0000000020001cc0                . = ALIGN (0x8)
 *(.sbipayload)
 .sbipayload    0x0000000020001cc0    0x41f28 /tmp/cc4bIyuh.o
                0x0000000020001cc0                sbi
                0x0000000020043be8                . = ALIGN (0x8)
                0x0000000020043be8                PROVIDE (_end_sbi = .)
 *(.ubootpayload)
 .ubootpayload  0x0000000020043be8    0x68e80 /tmp/cc4bIyuh.o
                0x0000000020043be8                uboot
                0x00000000200aca68                . = ALIGN (0x8)
                0x00000000200aca68                PROVIDE (_end_uboot = .)
 *(.fdtpayload)
 .fdtpayload    0x00000000200aca68     0x1e58 /tmp/cc4bIyuh.o
                0x00000000200aca68                fdt
                0x00000000200ae8c0                . = ALIGN (0x8)
                0x00000000200ae8c0                PROVIDE (_end_fdt = .)
```

#3. freeloader.s文件
##3.1 从 freeloader.S 的 _start 开始阅读
freeloader.s作为FSBL，在flashxip执行
已完成通读。

##3.2 确认启动阶段如何区分各个 hart

直接读取mhartid,主核hart0去搬运镜像，其它从核等待。
```asm
    /* Hart 0 copy images, other hart wait copy finished, and jump to boot */
    csrr a0, mhartid
    beq a0, zero, _copy_image
```
##3.3 查明栈指针在哪里初始化，是否已经使用栈
上电早期在flashxip执行，没有内存可依靠，没有栈也没有初始化栈
##3.4 阅读 _copy_data 的实现
_copy_data 是用于搬运的工具函数，约定t0 = dst,t1 = src,t2=end
_copy_data 先由_copy_image调用，把自己搬运进DDR，然后反复调用来搬运sbi、uboot、fdt等
```asm
/* copy_data(void *dst, void *src, void *end) */
.align 4
_copy_data:
_loop:
#if __riscv_xlen == 64
    ld t3, 0(t1)
    sd t3, 0(t0)
    addi t0, t0, 8
    addi t1, t1, 8
#else
    lw t3, 0(t1)
    sw t3, 0(t0)
    addi t0, t0, 4
    addi t1, t1, 4
#endif
    blt t1, t2, _loop
    ret
```
##3.5 追踪 OpenSBI 的搬运过程

```asm
 /* move data from NOR to DDR */
    li t0, OPENSBI_START_BASE
    lla t1, sbi
    lla t2, _end_sbi

    /* call faraway function */
    li t3, COPY_START_BASE
    //call _copy_data
    jalr ra, 0(t3)
```
#3.6 追踪 U-Boot 的搬运过程
```asm
  /* U-Boot section */
    li t0, UBOOT_START_BASE
    lla t1, uboot
    lla t2, _end_uboot

    /* call faraway function */
    li t3, COPY_START_BASE
    //call _copy_data
    jalr ra, 0(t3)
```
#3.7 追踪 platform DTB 的搬运过程。
```asm
    /* FDT section */
    li t0, FDT_START_BASE
    lla t1, fdt
    lla t2, _end_fdt

    /* call faraway function */
    li t3, COPY_START_BASE
    //call _copy_data
    jalr ra, t3, 0
```
#3.8 查明跳转至 OpenSBI 前的寄存器状态

