Day 10｜Linux SDK 构建体系与镜像分析
预计投入：3～4 小时

今天的核心问题：
当我在芯来的 Linux SDK 中执行一条 make 命令时，究竟发生了什么？最终生成的文件又是如何参与系统启动的？

今天暂时不深入 BootROM、OpenSBI 和 U-Boot 的内部实现，先建立整个工程的全局认识。
子目标一：认识 SDK 工程结构（30 min）
- [x] 确认 SDK 顶层目录结构。
- [x] 找到顶层 Makefile 及其引用的 .mk 文件。
- [x] 找到交叉编译工具链及其配置位置。
- [x] 确认各个组件的源码目录和输出目录。
- [x] 确认当前使用的 SoC、CPU、板级配置。
参考命令：
tree -L 2
find . -maxdepth 3 -name 'Makefile'
find . -maxdepth 3 -name '*.mk'

重点关注以下组件：
组件	源码位置	构建入口	输出位置
freeloader			
OpenSBI			
U-Boot			
Linux Kernel			
Buildroot / BusyBox			
Device Tree			
QEMU			
以实际 SDK 内容为准，没有独立目录的组件也要搞清楚来源。

验收标准： 能向一个第一次接触该 SDK 的工程师介绍工程结构。
--我可以！

子目标二：追踪 Makefile 构建流程（60 min）
- [x] 阅读 AI 生成的构建依赖图。
- [x] 抽查关键 target 的实际源码。
- [X] 确认当前 BOOT_MODE。
- [x] 区分 opensbi_jumpbin 和 opensbi_payload 的用途。
- [x] 查看 freeloader.elf 的 ELF Header 和 Program Header。
- [x] 查看 disk.img 内部文件。
- [x] 理解 Image、vmlinux、uImage.lz4 的区别。
- [ ] 区分 platform DTB 和 kernel.dtb 的生成及用途。
辅助命令：
make -n <target>
make --trace <target>

注意，make --trace 会实际执行构建，make -n 遇到递归 make 等情况也可能执行部分命令。优先阅读已有脚本，无需为了观察流程而清空整个工程重新编译。
需要回答的问题
1. 修改 Linux 内核源码后，如何单独重新编译内核？
2. 修改设备树后，需要重新生成哪些文件？
3. 修改 U-Boot 后，是否需要重新编译 Linux？
4. 如何让修改后的镜像被 QEMU 使用？
验收标准： 能够画出 SDK 的构建依赖关系图。
子目标三：分析各阶段构建产物（60 min）
这是今天的另一个重点。

根据此前的实验，你的 SDK 至少涉及 freeloader.elf 和 disk.img 两个重要文件。
3.1 收集镜像文件
- [x] 找到各阶段最终产物。-都在work目录下！
- [ ] 确认各组件是否独立存在，还是被打包进其他镜像。-参考流程图
参考命令：
file <filename>
ls -lh <filename>
readelf -h freeloader.elf
readelf -l freeloader.elf

如果宿主机工具不支持目标架构，使用对应交叉工具链。
3.2 分析 disk.img
你已经在 Day 09 使用过：
mdir -i work/evalsoc/disk.img ::

今天继续观察：
file work/evalsoc/disk.img
fdisk -l work/evalsoc/disk.img
mdir -i work/evalsoc/disk.img ::

- [ ] disk.img 是整个磁盘镜像还是直接格式化的文件系统镜像？
- [x]件系统？--FAT32
- [x]内部有哪些启动相关文件？-boot.scr,kernel.dtb
- [x]inux 根文件系统是否位于其中？-有uInitrd.lz4
- [ ] 哪个脚本负责生成这个镜像？
3.3 整理镜像清单
文件		文件类型	生成者	使用者/加载者	加载地址
freeloader.s	ELF			freeloader.elf	
OpenSBI 固件				freeloader.elf	
U-Boot					freeloader.elf
Image				
vmlinux	ELF			
DTB				
disk.img				
rootfs				
允许部分内容暂时留空，后续通过启动链实验补全。

验收标准： 知道每个镜像为什么存在，以及它与其他镜像的关系。
子目标四：重新审视 QEMU 启动命令（30～45 min）
Day 02 已经研究过 QEMU 参数，这次从镜像加载的角度重新审视。
- [ ] 提取最终执行的完整 QEMU 命令。
- [x] 确认 -bios 指向哪个文件。
- [x] 确认 -drive 如何关联 disk.img。
- [ ] 确认是否使用 -kernel、-dtb、-initrd。
- [ ] 区分 QEMU 直接加载的文件与虚拟 CPU 运行后由固件读取的文件。
今天需要用实际工程证据核对这张图，尤其是 BootROM 与 freeloader 的关系、固件打包方式以及设备树的来源。暂时将其视为假设。

验收标准： 能够区分构建依赖关系和运行时启动顺序。
子目标五：每日复盘（15 min）
在 Daily_logs/day10.md 中记录：
- [ ] SDK 工程目录与组件关系。
- [ ] Makefile 构建流程图。
- [ ] 镜像产物清单。
- [ ] QEMU 启动命令与镜像关系。
- [ ] 尚未验证的问题。

#下午
##1.1确认 SDK 顶层目录结构。
见文档，或者文件管理器察看.
源码位置在sdk根目录下，配置文件在conf目录下，输出位置在work目录下

##1.2顶层 Makefile 及其引用的 .mk 文件
顶层makefile位于sdk根目录，引用conf目录下的build.mk文件
##1.3交叉编译工具链
toolchain位于sdk根目录，不过makefile的toolchain指向work/evalsoc下
##1.4组件的源码目录和输出目录
构建入口和产物见文档
##1.5SoC、CPU、板级配置
Soc：evalsoc
cpu：ux900fd
板级配置：DDR起始物理地址-0x80000000（openSBI运行）
	Linux内核起始物理地址-0x80400000（内核第一条汇编指令_start地址）
	其它规格参数：
	ownload=flashxip -smp 8 -m 2G
	下载方式flashxip,8个RISCV hart,内存2G
	
#2.1阅读 AI 生成的构建依赖图
已阅读codex生成的构建依赖图
1.freeloader.elf分支缺少AMP架构下各个cpu的.bin依赖
2.
#2.2抽查关键 target 的实际源码
察看freeloader.s源码（结合linker.lds）：
内有一个_start标签，但是与linux内核的_start没有联系。
_start被链接脚本指定为freloader.elf的入口：ENTRY( _start )
（freloader.elf又被顶层makefile指定为-bios）
linker.lds指定freeloader.elf的入口地址在flash
搬运固件代码：

```asm
    /* move _copy_data() to DDR region */
    li t0, COPY_START_BASE
    lla t1, _copy_data
    addi t2, t1, 32
    call _copy_data
    /* move data from NOR to DDR */
    li t0, OPENSBI_START_BASE
    lla t1, sbi
    lla t2, _end_sbi
```
程序最后，跳转openSBI代码：
```asm
    /* Goto OpenSBI */
    li t0, OPENSBI_START_BASE
    jr t0
```
#2.3 确认当前 BOOT_MODE
makefile中有提到，支持flash和sd两种boot模式，目前是sd
```makefile
## BOOT_MODE Supported:
## sd: boot from flash + sdcard, extra SDCard is required(kernel, rootfs, dtb placed in it)
## flash: boot from flash only, flash will contain images placed in sdcard of sd boot mode
BOOT_MODE ?= sd
```
#2.4 opensbi_jumpbin 和 opensbi_payload
分别对应源码的fw_jump.S和fw_payload.S
fw_jump:固定地址跳转，只有OpenSBI.
fw_payload：内嵌负载，包含下级启动内容+设备树，甚至内核镜像。
openSBI从0x80000000开始
jump模式下，openSBI不包含下一级固件，默认下一级程序已经搬运好，直接跳转，目标地址是0X80200000
payload模式下，openSBI的elf包含下一级镜像和设备树
****************************
OpenSBI做了 M态硬件初始化（CLINT/PLIC、PMP保护、核间启动等），切到S态后跳转。
#2.5 查看 freeloader.elf的head elf/program elf
Entry point address是程序入口地址
Flags：指令扩展，双精度支持
```bash
readelf -e ./freeloader.elf 
ELF Header:
  Magic:   7f 45 4c 46 02 01 01 00 00 00 00 00 00 00 00 00 
  Class:                             ELF64
……
  ABI Version:                       0
  Type:                              EXEC (Executable file)
  Machine:                           RISC-V
  Version:                           0x1
  Entry point address:               0x20000000
  Flags:                             0x5, RVC, double-float ABI

……
Program Headers:
  Type           Offset             VirtAddr           PhysAddr
                 FileSiz            MemSiz              Flags  Align
  RISCV_ATTRIBUT 0x00000000000af8c0 0x0000000000000000 0x0000000000000000
                 0x0000000000000061 0x0000000000000000  R      0x1
  LOAD           0x0000000000001000 0x0000000020000000 0x0000000020000000
                 0x00000000000ae8c0 0x00000000000ae8c0  R E    0x1000
```
#2.6 查看disk.img文件
使用mtools(mdir/mcopy/mtype)
：：表示镜像根目录
在向sd卡镜像传入thread_demo时，也使用了mcopy 
```bash
mdir -i disk.img ::
 Volume in drive : has no label
 Volume Serial Number is 44A7-AC1E
Directory for ::/

boot     scr       764 2026-12-14  18:51 
kernel   dtb      7768 2026-12-14  18:51 
UIMAGE   LZ4   5079865 2026-12-14  18:51  uImage.lz4
UINITRD  LZ4   8261515 2026-12-14  18:51  uInitrd.lz4
THREAD~1         13384 2026-12-16  15:34  thread_demo
        5 files          13 363 296 bytes
                      1 058 254 848 bytes free

```
#2.7 Image、vmlinux、uImage.lz4 的区别
vmlinux大小几十MB，一个完成的可执行文件elf,由链接器产生，包含符号表和调试信息，适合GDB调试，
Image：剥除调试信息的纯二进制数据，未压缩
uImage.lz4：大小几个MB，压缩后的镜像，实际往板卡推送的是这个
#2.8 platform DTB 和 kernel.dtb 的生成及用途
这两个都是设备树文件。
platform用于早期启动，由freeloader搬运进内存，通过a1传给M态的opensbi,用来初始化硬件。
	S态的Uboot通过编译时传入的platform_dtb驱动串口和mmc等
在linux内核启动时，a1传入的是kernel.dtb,并且以此为准。
#3 关于disk.img
1.镜像大小1个G,大部分是空闲空间。
2.从mdir看，内部有5个文件：boot.scr/kernel.dtb/uImage.lz4(内核镜像）/uInitrd.lz4(根文件系统）/thread_demo,我的程序
```bash
(conda)k@k-T34:~/SOC_SDK/nuclei-linux-sdk/work/evalsoc$ mdir -i ./disk.img -/ :: Volume in drive : has no label
 Volume Serial Number is 44A7-AC1E
Directory for ::/

boot     scr       764 2026-12-14  18:51 
kernel   dtb      7768 2026-12-14  18:51 
UIMAGE   LZ4   5079865 2026-12-14  18:51  uImage.lz4
UINITRD  LZ4   8261515 2026-12-14  18:51  uInitrd.lz4
THREAD~1         13384 2026-12-16  15:34  thread_demo
        5 files          13 363 296 bytes
                      1 058 254 848 bytes free

(conda)k@k-T34:~/SOC_SDK/nuclei-linux-sdk/work/evalsoc$ file disk.img 
disk.img: DOS/MBR boot sector, code offset 0x58+2, OEM-ID "MTOO4032", sectors/cluster 8, sectors/track 32, heads 64, sectors 2097152 (volumes > 32 MB), FAT (32 bit), sectors/FAT 2044, reserved 0x1, serial number 0x44a7ac1e, unlabeled
(conda)k@k-T34:~/SOC_SDK/nuclei-linux-sdk/work/evalsoc$ fdisk -l disk.img 
Disk disk.img: 1 GiB, 1073741824 bytes, 2097152 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: dos
Disk identifier: 0x00000000

Device     Boot Start     End Sectors  Size Id Type
disk.img1  *        0 2095103 2095104 1023M  c W95 FAT32 (LBA)


```
## 确认-bios指向哪个文件
-bios是传给QEMU的参数，而非make。指定虚拟机上电复位后最先执行的第一阶段固件（Firmware /
  BIOS）镜像文件。
Makefile中： -bios $(freeloader_elf)
## -drive 如何关联 disk.img
-drive 同样是QEMU的参数
makefile中指定： -drive file=$(qemu_disk)
