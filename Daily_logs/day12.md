GDB 动态验证（45～60 min）
研究问题
实际 CPU 的执行行为是否与我们通过源码推导出的模型一致？
实验一：CPU 复位入口
使用 QEMU 的 -S 和 GDB 调试功能，在 CPU 执行之前连接。
info registers
p/x $pc
x/10i $pc

- [x] 观察初始 PC。
- [x] 判断初始 PC 是否为 0x20000000。16
- [x] 如果不同，确认中间是否存在复位跳板或 BootROM。
实验二：观察固件搬运
hbreak *0x20000000
hbreak *0x80000000
continue

在搬运前后分别观察：
# Flash 中的 OpenSBI 镜像
x/16wx 0x20001cc0

# DDR 中的目标区域
x/16wx 0x80000000

- [X] 记录搬运前 DDR 的内容。
- [X] 记录搬运后 DDR 的内容。
- [X] 对比源地址与目标地址的数据。
- [X] 确认 CPU 开始执行 DDR 中的指令。
实验三：观察控制权交接
在 OpenSBI 入口观察：
p/x $pc
1: /x $pc = 0x80000000
p/x $a0
$1 = 0x0
p/x $a1
$2 = 0x88000000
p/x $satp
$3 = 0x0

x/10i $pc
=> 0x80000000:	add	s0,a0,zero
   0x80000004:	add	s1,a1,zero
   0x80000008:	add	s2,a2,zero
   0x8000000c:	jal	ra,0x80000578
   0x80000010:	add	a6,a0,zero
   0x80000014:	add	a0,s0,zero
   0x80000018:	add	a1,s1,zero
   0x8000001c:	add	a2,s2,zero
   0x80000020:	li	a7,-1
   0x80000022:	beq	a6,a7,0x8000002a

x/8bx $a1
0x88000000:	0xd0	0x0d	0xfe	0xed	0x00	0x00	0x1e	0x58
fdt header的开头：
struct fdt_header {
    fdt32_t magic;
    fdt32_t totalsize;
    fdt32_t off_dt_struct;
    fdt32_t off_dt_strings;
    fdt32_t off_mem_rsvmap;
    // ...
};
魔数是d00dfeed,size是0x1e58
关注：
寄存器	预期含义
PC	OpenSBI 入口地址
a0	hart ID
a1	DTB 地址
satp	当前地址转换配置
若 a1 指向有效的 FDT，可以检查开头四个字节：
d0 0d fe ed
这是 FDT 的 Magic Number。————就是身份凭证。elf header也有魔数。

验收标准：获得一次 Freeloader 向 OpenSBI 交接控制权的实测证据。
可观测到a0和a1的变化，a2为0
#下午
#1.CPU 复位入口
##1.1 观察初始 PC
初始PC：在执行run_qemu.sh --debug之后，停在gdb界面的位置就是初始PC
初始PC是0x1004，而非freeloader.S的_start 0x20000000
```gdb
0x0000000000001004 in ?? ()
(gdb) p/x $pc
$1 = 0x1004
(gdb) info registers 
ra             0x0	0x0
sp             0x0	0x0
gp             0x0	0x0
tp             0x0	0x0

```
在gdb界面进行反汇编：
```asm
(gdb) x/10i 0x1000
   0x1000:	unimp
   0x1002:	unimp
=> 0x1004:	auipc	t0,0x0
   0x1008:	addi	a2,t0,40
   0x100c:	csrr	a0,mhartid
   0x1010:	ld	a1,32(t0)
   0x1014:	ld	t0,24(t0)
   0x1018:	jr	t0
```
通过monitor查看QEMU内存树
```gdb
(gdb) monitor info mtree

 0000000000001000-000000000000ffff (prio 0, rom): riscv.evalsoc.irom
 0000000020000000-0000000023ffffff (prio 0, ram): riscv.evalsoc.flashxip
 0000000080000000-00000000ffffffff (prio 0, ram): riscv.evalsoc.ram.ddr
 0000000080000000-00000000807fffff (prio 0, ram): riscv.evalsoc.ram.ilm
```
结论：**初始PC停在了BOOTROM**
问题：在打断点时缺失符号表
```gdb
(gdb) hbreak freeloader.S:_start
No symbol table is loaded.  Use the "file" command.
Make hw breakpoint pending on future shared library load? (y or [n]) y
Hardware assisted breakpoint 1 (freeloader.S:_start) pending.
```
解决：用file指令导入
```gdb
(gdb) file /home/k/SOC_SDK/nuclei-linux-sdk/work/evalsoc/freeloader/freeloader.elf
A program is being debugged already.
Are you sure you want to change the file? (y or n) y
Reading symbols from /home/k/SOC_SDK/nuclei-linux-sdk/work/evalsoc/freeloader/freeloader.elf...
(gdb) hbreak freeloader.S:_start
Hardware assisted breakpoint 3 at 0x20000000: file freeloader.S, line 93.

```

##1.2 判断初始 PC 是否为 0x20000000
-RE：不是，初始PC是0x1004的BOOTROM
##1.3 如果不同，确认中间是否存在复位跳板或 BootROM
从0x1004单步执行几次没成功跳转到0x20000000
```gdb
(gdb) display/x $pc
1: /x $pc = 0x1004
(gdb) si
0x0000000000001008 in ?? ()
1: /x $pc = 0x1008
(gdb) si
0x000000000000100c in ?? ()
1: /x $pc = 0x100c
(gdb) si
0x0000000000001010 in ?? ()
1: /x $pc = 0x1010
(gdb) si
0x0000000000001014 in ?? ()
1: /x $pc = 0x1014
(gdb) si
0x0000000000001018 in ?? ()
1: /x $pc = 0x1018
(gdb) si
0x0000000020000000 in ?? ()
1: /x $pc = 0x20000000
(gdb) si
```
#2. 固件搬运
##2.1 记录搬运前 DDR 的内容
搬运之前：
```gdb
4: /x $pc = 0x20000050
5: x/16xw 0x20001cc0
0x20001cc0 <sbi>:	0x00050433	0x000584b3	0x00060933	0x56c000ef
0x20001cd0 <sbi+16>:	0x00050833	0x00040533	0x000485b3	0x00090633
0x20001ce0 <sbi+32>:	0x046358fd	0x1a630118	0x08170b05	0x08130004
0x20001cf0 <sbi+48>:	0x4885fde8	0x0118282f	0x0a081163	0x00040297
7: x/16xw 0x80000000
0x80000000:	0x00000000	0x00000000	0x00000000	0x00000000
0x80000010:	0x00000000	0x00000000	0x00000000	0x00000000
0x80000020:	0x00000000	0x00000000	0x00000000	0x00000000
0x80000030:	0x00000000	0x00000000	0x00000000	0x00000000

```
##2.2 记录搬运后 DDR 的内容
（不知道freeloader.elf中各个镜像的地址映射？查一下freeloader.map）
搬运SBI：
```gdb
Thread 1 hit Breakpoint 1, _copy_image () at freeloader.S:315
315	    li t0, UBOOT_START_BASE
(gdb) x/16wx 0x20001cc0
0x20001cc0 <sbi>:	0x00050433	0x000584b3	0x00060933	0x56c000ef
0x20001cd0 <sbi+16>:	0x00050833	0x00040533	0x000485b3	0x00090633
0x20001ce0 <sbi+32>:	0x046358fd	0x1a630118	0x08170b05	0x08130004
0x20001cf0 <sbi+48>:	0x4885fde8	0x0118282f	0x0a081163	0x00040297

(gdb) x/16wx 0x80000000
0x80000000:	0x00050433	0x000584b3	0x00060933	0x56c000ef
0x80000010:	0x00050833	0x00040533	0x000485b3	0x00090633
0x80000020:	0x046358fd	0x1a630118	0x08170b05	0x08130004
0x80000030:	0x4885fde8	0x0118282f	0x0a081163	0x00040297
```
搬运UBOOT：
```gdb
Thread 1 hit Breakpoint 2, _copy_image () at freeloader.S:325
325	    li t0, FDT_START_BASE
(gdb) x/16wx 0x20043be8
0x20043be8 <uboot>:	0x84ae822a	0x00000193	0x0005a297	0xbe82b283
0x20043bf8 <uboot+16>:	0x10529073	0x10401073	0x4010029b	0xf29302d6
0x20043c08 <uboot+32>:	0x8116ff02	0x033a4305	0x40628533	0x399120ef
0x20043c18 <uboot+48>:	0x00ef842a	0xa2972400	0xb2830005	0x4305cca2
(gdb) x/16wx 0x80200000
0x80200000:	0x84ae822a	0x00000193	0x0005a297	0xbe82b283
0x80200010:	0x10529073	0x10401073	0x4010029b	0xf29302d6
0x80200020:	0x8116ff02	0x033a4305	0x40628533	0x399120ef
0x80200030:	0x00ef842a	0xa2972400	0xb2830005	0x4305cca2
```
搬运FDT：
```gdb
Thread 1 hit Breakpoint 3, _copy_image () at freeloader.S:441
441	    fence
(gdb) x/16wx 0x200aca68
0x200aca68 <fdt>:	0xedfe0dd0	0x581e0000	0x38000000	0x301c0000
0x200aca78 <fdt+16>:	0x28000000	0x11000000	0x10000000	0x00000000
0x200aca88 <fdt+32>:	0x28020000	0xf81b0000	0x00000000	0x00000000
0x200aca98 <fdt+48>:	0x00000000	0x00000000	0x01000000	0x00000000
(gdb) x/16wx 0x88000000
0x88000000:	0xedfe0dd0	0x581e0000	0x38000000	0x301c0000
0x88000010:	0x28000000	0x11000000	0x10000000	0x00000000
0x88000020:	0x28020000	0xf81b0000	0x00000000	0x00000000
0x88000030:	0x00000000	0x00000000	0x01000000	0x00000000
```
搬运镜像：（实际上没搬运，当前镜像在SD卡里。如果bootmode=flash另说）
```gbd
(gdb) x/16wx 0x83000000
0x83000000:	0x00000000	0x00000000	0x00000000	0x00000000
0x83000010:	0x00000000	0x00000000	0x00000000	0x00000000
0x83000020:	0x00000000	0x00000000	0x00000000	0x00000000
0x83000030:	0x00000000	0x00000000	0x00000000	0x00000000

```
##2.3 对比源地址与目标地址的数据
肉眼观测一致。
##2.4 确认 CPU 开始执行 DDR 中的指令
在freeloader.S:490 Goto Opensbi
jr t0执行跳转，随后PC指向DDR
```asm
0x000000002000027e	489	    li t0, OPENSBI_START_BASE
1: /x $pc = 0x2000027e
(gdb) si
490	    jr t0
1: /x $pc = 0x20000280
(gdb) si
0x0000000080000000 in ?? ()
1: /x $pc = 0x80000000
```
#P0启动实验记录：
