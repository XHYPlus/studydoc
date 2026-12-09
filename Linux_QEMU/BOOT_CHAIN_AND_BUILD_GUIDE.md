# Nuclei Linux SDK 启动链与构建指南

本文以仓库默认的 `SOC=evalsoc`、`CORE=ux900fd`、`BOOT_MODE=sd` 为主线。`ux900fd` 对应 `rv64imafdc` 和 `lp64d`，所以这一组板级配置通常带有 `rv64imafdc` 后缀。[SDK 默认配置](Makefile#L1-L25) · [核型号与 ISA、ABI 映射](Makefile.core#L3-L9)

## 1. 一图看懂全局

### 运行态启动链

把 QEMU 的两个输入想成**固件包**和**启动 SD 卡**。固件包 `freeloader.elf` 把机器带到 U-Boot，SD 卡镜像 `disk.img` 提供 U-Boot 接下来要启动的 Linux 文件。

```mermaid
flowchart TD
    Power["板卡上电 · 从 NOR Flash 开始"]
    QEMU["启动 qemu-system-riscv64<br/>flashxip，-bios freeloader.elf"]
    FL["freeloader · M-mode<br/>将内嵌的 OpenSBI、U-Boot、DTB 搬入 DDR"]
    SBI["OpenSBI fw_jump · M-mode<br/>初始化 SBI，切到 S-mode"]
    UB["U-Boot · S-mode<br/>扫描 MMC 0 的启动分区"]
    SD["SD 卡 · QEMU 中为 disk.img<br/>boot.scr、uImage.lz4、uInitrd.lz4、kernel.dtb"]
    Script["U-Boot 执行 boot.scr · 仍在 S-mode<br/>读取三个文件，执行 bootm"]
    Linux["Linux Kernel · S-mode<br/>从 DTB 得到硬件描述与 initramfs 范围"]
    Root["内核把 initramfs 解包到内存中的 rootfs /"]
    Shell["BusyBox /init → getty → 登录 → Linux Shell · U-mode"]

    Power --> FL
    QEMU --> FL
    FL --> SBI --> UB --> Script --> Linux --> Root --> Shell
    SD --> Script
```

板卡的 Flash 和 QEMU 的 `-bios` 是同一条固件链的两种入口。QEMU 的 `-drive ...,if=sd,format=raw` 把宿主机上的 `disk.img` 接到 guest 的 SD 接口。Linux 的根目录来自内存中的 initramfs，SD 卡承担存放启动文件的角色。[SD 模式说明](freeloader/README.md#L4-L11) · [QEMU 启动命令](Makefile#L558-L561) · [Linux 解包外置 initramfs](linux/init/initramfs.c#L704-L727)

### 构建态依赖图

顺箭头读是产物如何流向下一步，逆箭头从 `run_qemu` 读是 Make 需要哪些前置产物。**实线是 Makefile 中的依赖路径，虚线表示打包命令会调用该工具，但对应文件规则没有单独写出这条依赖。**

```mermaid
flowchart TD
    BR["Buildroot · 外部工具链与 rootfs.tar"]
    SYS["buildroot_initramfs_sysroot<br/>展开 rootfs，依赖链获得交叉 GCC"]
    DTS["gen-dts · gcc -E 预处理 DTS"]
    DTB["dtc · 平台 DTB"]
    SBI["opensbi · fw_jump.bin"]
    UB["uboot · u-boot.bin 和宿主机 mkimage"]
    LIN["linux · vmlinux 和 Image"]
    IR["initrd · 展开的 rootfs 加文件清单 → cpio"]
    FL["freeloader · freeloader.elf"]
    SCR["boot.scr"]
    KIMG["uImage.lz4"]
    RIMG["uInitrd.lz4"]
    FDT["dtc · SD 卡上的 kernel.dtb"]
    ZIP["bootimages · 四个启动文件和 boot.zip"]
    DISK["gendisk · FAT SD 卡镜像 disk.img"]
    RUN["make run_qemu"]

    BR --> SYS
    SYS --> DTS --> DTB --> UB
    SYS --> SBI
    SYS --> LIN --> IR
    SYS --> IR
    DTS --> FDT
    SBI --> FL
    UB --> FL
    DTB --> FL
    UB --> SCR
    LIN --> KIMG
    IR --> RIMG
    UB -. "调用 mkimage" .-> KIMG
    UB -. "调用 mkimage" .-> RIMG
    SCR --> ZIP
    KIMG --> ZIP
    RIMG --> ZIP
    FDT --> ZIP
    ZIP --> DISK --> RUN
    FL --> RUN
```

`run_qemu` 直接依赖 `disk.img` 和 `freeloader.elf`。图中的 `gendisk`、`bootimages`、`freeloader`、`initrd` 是对应文件的便捷目标。OpenSBI 和 Linux 可以在各自依赖满足后构建。U-Boot 要先拿到平台 DTB，initramfs 则同时依赖展开后的 rootfs 和 Linux `Image`。[Buildroot、Linux 与 initrd 依赖](Makefile#L232-L294) · [DTB 与 OpenSBI 规则](Makefile#L322-L349) · [SD 文件与 ZIP 规则](Makefile#L368-L407) · [固件组装](Makefile#L454-L465) · [SD 镜像与启动规则](Makefile#L547-L561)

## 2. 运行时每一层做什么

M-mode 是可以直接管理机器级硬件的固件模式，S-mode 用于本 SDK 的 U-Boot 与 Linux 内核，U-mode 用于 Linux 用户进程。看交接时，先看执行权跳到了哪里，再看下一层收到了哪些参数。[OpenSBI 的模式切换](opensbi/lib/sbi/sbi_hart.c#L777-L812) · [U-Boot S-mode 配置](conf/evalsoc/uboot_rv64imafdc_sd_config#L9-L18) · [Linux 的 SBI 配置](linux/arch/riscv/Kconfig#L194-L207) · [Linux 用户程序入口](linux/arch/riscv/kernel/process.c#L112-L125)

### freeloader · 让后续固件能从 DDR 运行

板级配置将 Flash 链接基址设为 `0x20000000`，DDR 基址设为 `0x80000000`，链接脚本以 `_start` 为入口。freeloader 在 M-mode 执行早期 CPU、缓存和多 hart 初始化。hart 是 RISC-V 的硬件线程，在这里由 hart 0 拷贝镜像，其余 hart 等待拷贝完成。[板级基址与 SMP 配置](conf/evalsoc/freeloader.mk#L1-L14) · [链接入口](freeloader/linker.lds#L1-L24) · [入口代码](freeloader/freeloader.S#L89-L106) · [hart 分工](freeloader/freeloader.S#L216-L247)

`freeloader.elf` 在链接时就带上后续固件。顶层 Make 将 `fw_jump.bin`、`u-boot.bin` 和平台 DTB 传给子 Makefile，汇编用 `.incbin` 将三个文件嵌入各自的段。运行时，`_copy_image` 把 OpenSBI 搬到 `0x80000000`，把 RV64 U-Boot 搬到 `0x80200000`，把初始 DTB 搬到 `0x88000000`。随后 `_start_boot` 将 `a0` 设为当前 hart ID、`a1` 设为 DTB 地址、`a2` 清零，再跳到 OpenSBI。[顶层传入的文件](Makefile#L454-L465) · [子 Makefile 准备文件](freeloader/Makefile#L92-L105) · [内嵌段](freeloader/freeloader.S#L537-L553) · [DDR 偏移](freeloader/freeloader.S#L11-L32) · [拷贝代码](freeloader/freeloader.S#L304-L332) · [跳转参数](freeloader/freeloader.S#L473-L490)

默认 SD 模式把内核和 initrd 放在 SD 卡，交给 U-Boot 读取。把这两个文件嵌入并搬到 DDR 的代码受 `BOOT_MODE_FLASH` 控制，子 Makefile 仅在 Flash 模式下定义它。因此 SD 模式中更新内核或用户态时，可以只更新 SD 镜像。[SD 与 Flash 的组装分支](Makefile#L454-L463) · [Flash 组装开关](freeloader/Makefile#L151-L160) · [Flash 专用拷贝](freeloader/freeloader.S#L418-L438) · [Flash 专用段](freeloader/freeloader.S#L611-L623)

### OpenSBI · 提供机器态服务并进入主管态

固件包选用的是 OpenSBI 的 `fw_jump`。SDK 将 `FW_TEXT_START` 设为 `0x80000000`，generic 平台将 RV64 下一阶段地址设为 `FW_TEXT_START + 0x200000`，将下一阶段的 FDT 地址设为 `FW_TEXT_START + 0x8000000`。交接给 U-Boot 的入口和 DTB 地址正好对应 freeloader 已经搬好的两个位置。[板级固件基址](conf/evalsoc/build.mk#L1-L4) · [generic 平台偏移](opensbi/platform/generic/objects.mk#L24-L35) · [下一阶段参数与入口](opensbi/firmware/fw_jump.S#L37-L75)

OpenSBI 在 M-mode 初始化平台服务，为后续 S-mode 软件提供 SBI 接口。generic 平台注册中断、IPI 和定时器操作，来自 S-mode 的 SBI `ecall` 由固件处理。`fw_next_mode` 返回 `PRV_S`，`sbi_hart_switch_mode` 设置 `mstatus.MPP` 和 `mepc`，再以 `a0 = hart ID`、`a1 = DTB 地址` 执行 `mret`，进入 S-mode 的 U-Boot。[平台操作表](opensbi/platform/generic/platform.c#L298-L311) · [SBI 调用分发](opensbi/lib/sbi/sbi_trap.c#L300-L306) · [交接参数](opensbi/lib/sbi/sbi_hsm.c#L140-L158) · [特权级与入口设置](opensbi/lib/sbi/sbi_hart.c#L792-L812) · [执行 mret](opensbi/lib/sbi/sbi_hart.c#L835-L840)

### U-Boot 与 boot.scr · 选出并加载 Linux

默认 RV64 SD 配置启用了 `CONFIG_RISCV_SMODE`，启动命令是 `run distro_bootcmd`。板级环境指定 MMC 0，distro boot 扫描启动脚本，把找到的 `boot.scr` 读入内存，再用 `source` 在 U-Boot 内解释执行。这个脚本是将 `conf/evalsoc/uboot.cmd` 通过宿主机 `mkimage -T script` 封装得到的。[U-Boot SD 配置](conf/evalsoc/uboot_rv64imafdc_sd_config#L1-L23) · [MMC 0 启动目标](u-boot/include/configs/nuclei-generic.h#L14-L29) · [脚本搜索与执行](u-boot/include/config_distro_bootcmd.h#L494-L526) · [脚本封装规则](Makefile#L378-L379)

U-Boot 入口先保存 OpenSBI 传来的 hart ID 和初始 DTB 指针，板级 `board_fdt_blob_setup` 可以使用这个固件传入的地址。SD 卡上的 `kernel.dtb` 则在启动 Linux 前由脚本加载。两份 DTB 分别服务于 U-Boot 自身初始化和内核交接。[入口保存寄存器](u-boot/arch/riscv/cpu/start.S#L40-L51) · [保存到全局数据](u-boot/arch/riscv/cpu/start.S#L170-L175) · [板级 DTB 选择](u-boot/board/nuclei/generic/generic.c#L14-L23) · [Linux DTB 加载](conf/evalsoc/uboot.cmd#L12-L19)

| SD 上的文件 | 读入 DDR 的地址 | 用途 |
| --- | --- | --- |
| `boot.scr` | U-Boot 环境的 `scriptaddr` | U-Boot 解释执行的启动策略，默认 `scriptaddr` 取 `CONFIG_SYS_LOAD_ADDR`。 [板级环境](u-boot/include/configs/nuclei-generic.h#L21-L29) |
| `uImage.lz4` | `0x83000000` | 带 legacy 头的 LZ4 内核。镜像头的加载地址和入口都是 `0x80400000`，U-Boot 把内核解压到这个地址。 [读取命令](conf/evalsoc/uboot.cmd#L8-L9) · [镜像头参数](conf/evalsoc/build.mk#L1-L2) · [解压代码](u-boot/boot/bootm.c#L415-L433) |
| `uInitrd.lz4` | `0x88300000` | 带 legacy 头的 LZ4 initramfs。U-Boot 验证头，取出载荷起点和长度，将内核要使用的范围写入设备树。 [读取命令](conf/evalsoc/uboot.cmd#L10-L11) · [legacy ramdisk 数据](u-boot/boot/image-board.c#L383-L408) · [设备树属性](u-boot/boot/fdt_support.c#L245-L264) |
| `kernel.dtb` | `0x88000000` | 给 Linux 的设备树，与初始 DTB 来自同一份预处理后的 DTS。脚本将它读到初始 DTB 的地址，U-Boot 准备好设备树后把最终地址传给内核。 [读取命令](conf/evalsoc/uboot.cmd#L12-L19) · [平台 DTB](Makefile#L322-L335) · [SD DTB](Makefile#L397-L398) |

脚本执行 `bootm 0x83000000 0x88300000 0x88000000` 时，三个参数分别指向内核镜像、ramdisk 镜像和设备树。`boot_prep_linux` 准备 FDT，`boot_jump_linux` 以 `a0 = 启动 hart ID`、`a1 = 最终 DTB 地址` 调用内核入口。initramfs 的内存范围在 DTB 的 `/chosen/linux,initrd-start` 和 `linux,initrd-end` 属性中交接。[SDK 启动脚本](conf/evalsoc/uboot.cmd#L19) · [RISC-V U-Boot 的内核交接](u-boot/arch/riscv/lib/bootm.c#L64-L104) · [RISC-V 内核入口约定](linux/Documentation/riscv/boot.rst#L19-L34) · [内核读取 initrd 范围](linux/drivers/of/fdt.c#L906-L936)

### Linux、initramfs 和 Shell · 从内核进入用户态

Linux 在 S-mode 启动，在内存中的初始 `rootfs` 上解包外置 initramfs。`uInitrd.lz4` 的 legacy 头称它为 ramdisk，实际载荷是用于填充 rootfs 的压缩 cpio。板级清单准备了 `/dev/console`、`/dev/null`，并将 `/init` 链接到 `/bin/busybox`。[内核 S-mode 与 SBI 配置](linux/arch/riscv/Kconfig#L194-L207) · [初始 rootfs 挂载](linux/fs/namespace.c#L4733-L4747) · [解压和展开归档](linux/init/initramfs.c#L498-L539) · [外置归档入口](linux/init/initramfs.c#L704-L727) · [板级 initramfs 清单](conf/evalsoc/initramfs.txt#L1-L4)

内核执行 `/init`，BusyBox init 以 PID 1 在 U-mode 运行，依据 `/etc/inittab` 执行初始化脚本并启动 getty。登录之后进入用户态 Shell。默认 DTS 选择 `ttyNUC0` 作为 Linux 控制台，Buildroot 的 getty 默认绑定 `console`。[PID 1 创建](linux/init/main.c#L698-L709) · [默认 init 路径](linux/init/main.c#L155-L162) · [执行 init](linux/init/main.c#L1479-L1486) · [RISC-V 用户程序入口](linux/arch/riscv/kernel/process.c#L112-L125) · [控制台配置](conf/evalsoc/nuclei_rv64imafdc.dts#L29-L40) · [BusyBox inittab](buildroot/package/busybox/inittab#L17-L32) · [getty 生成规则](buildroot/package/busybox/busybox.mk#L237-L244) · [getty 默认端口](buildroot/system/Config.in#L445-L453)

## 3. 从零执行 make run_qemu

主机依赖和 Nuclei QEMU 已配置时，在仓库根目录执行 README 给出的入口。以下四阶段是读依赖的顺序，每个阶段内部仍按具体目标的依赖执行。[README 的 QEMU 入口](README.md#L441-L449)

```bash
make run_qemu
```

### 阶段 1 → Buildroot 准备交叉编译器和用户态

顶层用 `RISCV ?= $(buildroot_initramfs_wrkdir)/host` 选择默认工具位置。`target_gcc` 指向里面的 `riscv64-unknown-linux-gnu-gcc`，规则 `$(target_gcc): buildroot_initramfs_sysroot` 让需要 GCC 的目标先拉起 Buildroot。首次构建时，SDK 拷贝板级配置生成 `.config`，运行 `olddefconfig` 和 Buildroot 构建，得到 `rootfs.tar`，再解包成后续制作 initramfs 的目录。[工具链位置](Makefile#L61-L80) · [交叉前缀](Makefile#L147-L151) · [GCC 目标](Makefile#L188-L189) · [Buildroot 构建与解包](Makefile#L232-L260) · [sysroot 目标](Makefile#L362-L365)

当前 Buildroot 配置安装 Nuclei 外部预编译 GCC 14 工具链，准备编译器包装器和目标库，并编译 BusyBox 等用户态软件。`BR2_LINUX_KERNEL` 在这份配置里没有启用，SDK 内核来自顶层 `linux` 目标。Buildroot 的 tar 根文件系统目标默认开启。[板级 Buildroot 配置](conf/evalsoc/buildroot_initramfs_rv64imafdc_config#L1-L47) · [外部工具链包装规则](buildroot/toolchain/toolchain-external/pkg-toolchain-external.mk#L282-L303) · [Buildroot 内核开关](buildroot/linux/Config.in#L1-L9) · [默认 tar 输出](buildroot/fs/tar/Config.in#L1-L16)

### 阶段 2 → 分别构建设备树、固件、内核和初始根文件系统

- **设备树。** `gen-dts` 用交叉 GCC 的 `-E` 展开 DTS 的条件和宏，再用 `dtc` 生成平台 DTB。U-Boot 与 freeloader 使用这个平台 DTB，SD 卡打包还会用同一份预处理结果单独生成 `boot/kernel.dtb`。[平台 DTS 变量](Makefile#L67-L72) · [预处理与编译](Makefile#L322-L335) · [SD DTB](Makefile#L397-L398)
- **OpenSBI。** SDK 复制板级平台实现，用 generic 平台和对应的 ISA、ABI、XLEN 构建。SD 固件包取 `fw_jump.bin`，板级平台实现以 `nuclei,evalsoc` 匹配设备树。[固件变量](Makefile#L96-L103) · [编译规则](Makefile#L340-L349) · [板级匹配](conf/evalsoc/opensbi/evalsoc.c#L16-L19)
- **U-Boot。** SDK 读取 `uboot_rv64imafdc_sd_config`，用 `EXT_DTB` 传入平台 DTB，再调用 U-Boot 子构建的 `all`，得到目标板上的 `u-boot.bin` 和在宿主机上运行的 `tools/mkimage`。[配置与产物变量](Makefile#L112-L117) · [U-Boot 子构建](Makefile#L404-L420) · [EXT_DTB 的消费](u-boot/dts/Makefile#L8-L17) · [mkimage 主机工具定义](u-boot/tools/Makefile#L63-L68)
- **Linux。** SDK 复制 `linux_rv64imafdc_defconfig`，执行 `olddefconfig`，构建 ELF `vmlinux` 和供启动镜像使用的裸 `Image`。默认 SD 路径将用户态放在外置 initramfs。[内核配置与产物变量](Makefile#L82-L94) · [内核构建规则](Makefile#L264-L284)
- **initramfs。** 在展开的 rootfs 上执行 `preramfs.sh`，按 `copyfiles.txt` 应用附加文件，规则也会复制 `S03net`。内核的 `gen_initramfs.sh` 读取目录和 `initramfs.txt`，由 `gen_init_cpio` 生成归档。顶层文件名是 `initramfs.cpio.gz`，本仓库脚本直接写原始 cpio，LZ4 压缩在下一阶段完成。[预处理命令](conf/evalsoc/build.mk#L5-L6) · [overlay 复制逻辑](conf/evalsoc/preramfs.sh#L34-L63) · [initramfs 规则](Makefile#L286-L294) · [原始 cpio 输出](linux/usr/gen_initramfs.sh#L247-L249)

### 阶段 3 → 组装固件包和 SD 启动文件

`freeloader` 把 OpenSBI、U-Boot 和平台 DTB 链接成 `freeloader.elf`。另一条分支的 `bootimages` 生成 `boot.scr`、`kernel.dtb`、`uImage.lz4`、`uInitrd.lz4`，再打成 `boot.zip`。内核经 LZ4 压缩再加 legacy kernel 头，cpio 经 `lz4 -l` 生成 legacy LZ4 数据再加 legacy ramdisk 头。[Freeloader 输入](freeloader/Makefile#L92-L105) · [Freeloader 链接](freeloader/Makefile#L162-L167) · [四个启动文件的生成与归档](Makefile#L375-L402)

首次构建可直接用上面的串行命令。当前根 Makefile 为 `boot.scr` 声明了 `mkimage` 前置依赖，两个 LZ4 镜像规则也调用该工具，却没有各自声明这个依赖。`boot/` 目录也是 `boot.zip` 的同级前置目标，干净目录上的顶层并行构建可能抢先执行打包命令。[目录与镜像规则](Makefile#L375-L402) · [宿主机工具的构建来源](Makefile#L405-L420)

### 阶段 4 → 生成 SD 卡镜像并启动 QEMU

`gendisk` 对应的文件规则依赖 `boot.zip`。`dd` 创建磁盘文件，`mformat` 格式化 FAT，`mcopy` 把 **`boot/` 下的四个文件**写到 `disk.img`。QEMU 最后同时拿到这个磁盘镜像和 `freeloader.elf`。默认的 CPU 型号是 `nuclei-ux900fd`，机器参数来自板级 `QEMU_MACHINE_OPTS`。[磁盘组装与启动命令](Makefile#L547-L561) · [板级机器参数](conf/evalsoc/build.mk#L1-L6)

## 4. 常用 make 目标速查

| 目标 | 产物与使用时机 | 源码依据 |
| --- | --- | --- |
| `buildroot_initramfs_sysroot` | 构建或更新 Buildroot 用户态，生成并解包 `rootfs.tar`。默认 `run_qemu` 自动拉起 | [构建与解包](Makefile#L232-L260) · [入口](Makefile#L362-L365) |
| `linux` | 单编内核，得到 `vmlinux` 和 `Image`，适合检查编译结果、符号或内核配置 | [内核规则](Makefile#L264-L284) |
| `initrd` | 只需生成未封装的 initramfs cpio 时使用，依赖 Linux `Image` 和 Buildroot 解包目录 | [initrd 规则](Makefile#L271-L294) |
| `opensbi` | 单编 OpenSBI，得到 `fw_jump.bin` 等固件。实际启用新固件时再组装 Freeloader | [OpenSBI 规则](Makefile#L340-L349) · [Freeloader 依赖](Makefile#L454-L463) |
| `uboot` | 单编 U-Boot，得到 `u-boot.bin` 和 `tools/mkimage`。运行时的 U-Boot 由 Freeloader 带入 QEMU | [U-Boot 规则](Makefile#L404-L420) · [Freeloader 依赖](Makefile#L454-L463) |
| `freeloader` | 生成 `freeloader.elf`，用来更新内嵌的早期固件及设备树 | [入口](Makefile#L424-L429) · [SD 组装规则](Makefile#L454-L465) |
| `bootimages` | 生成四个 SD 启动文件及 `boot.zip`，也可用于准备板卡的 SD 文件 | [SD 文件与 ZIP](Makefile#L368-L402) |
| `gendisk` | 将四个启动文件装入 QEMU 的 FAT SD 镜像 `disk.img` | [SD 镜像规则](Makefile#L547-L556) |
| `run_qemu` | 更新 `disk.img` 与 `freeloader.elf`，随后启动 QEMU | [QEMU 入口](Makefile#L558-L561) |

保留构建目录，按**受影响的最终产物**选择目标，子项目的 Make 会继续检查自己已有的产物和依赖。

| 修改内容 | 下一次怎么构建 |
| --- | --- |
| Linux 源码或 `linux_rv64imafdc_defconfig` | `make gendisk` 更新内核 `Image` 和 SD 镜像。只想检查编译结果时用 `make linux`。 [内核规则](Makefile#L264-L284) · [内核镜像打包](Makefile#L384-L391) |
| U-Boot 或 OpenSBI 源码 | `make freeloader` 更新内嵌固件，也可先用 `make uboot` 或 `make opensbi` 单独检查。若改的是 `mkimage` 或 SD 打包规则，用 `make cleanboot && make gendisk` 重新封装。 [固件依赖](Makefile#L454-L463) · [打包规则](Makefile#L375-L402) |
| 板级 DTS | `make freeloader gendisk`，同时更新固件中的初始 DTB 和 SD 的 `kernel.dtb`。 [平台 DTB](Makefile#L322-L335) · [SD DTB](Makefile#L397-L398) · [固件输入](Makefile#L454-L463) |
| `uboot.cmd` | `make gendisk`，命令源码是 `boot.scr` 的显式依赖。 [脚本规则](Makefile#L378-L379) · [SD 规则](Makefile#L549-L556) |
| overlay 文件、`copyfiles.txt`、`S03net` 或 `initramfs.txt` | `make cleanboot && make gendisk`。这些文件没有逐个列为 initramfs 的前置依赖，清掉旧打包产物可确保重新复制和归档。`cleanboot` 会保留解包后的 rootfs。若从 overlay 中移除了旧文件，先用 `make cleansysroot` 重新从归档展开。 [initramfs 规则](Makefile#L286-L294) · [清理范围](Makefile#L508-L518) |
| Buildroot 软件包配置 | 用 `make buildroot_initramfs-menuconfig` 写回 SDK 配置，再用 `make gendisk` 更新用户态镜像。若直接编辑板级配置文件，可先用 `make cleanbuildroot cleansysroot` 让 SDK 重新生成配置和解包目录。旧 `.config` 的生成规则没有把板级配置列为前置依赖。 [配置生成与回写](Makefile#L237-L251) · [定向清理](Makefile#L514-L518) |
| 仅改 `freeloader.S`、`linker.lds` 或 `freeloader.mk` | `make cleanfreeloader && make freeloader` 可确保顶层重新进入子构建。顶层列的是 freeloader 源目录和固件二进制，子 Makefile 才检查汇编、链接脚本和板级配置。 [顶层依赖](Makefile#L454-L460) · [子 Makefile 依赖](freeloader/Makefile#L162-L172) · [清理目标](Makefile#L523-L526) |

## 5. 三种启动或仿真路径

| 路径 | 引导与打包方式 | 入口与源码依据 |
| --- | --- | --- |
| **`BOOT_MODE=sd`**，本指南主线 | Flash 固件包内嵌 OpenSBI `fw_jump`、U-Boot 和初始 DTB。U-Boot 从 SD 卡加载脚本、Linux、initramfs 和 Linux DTB。QEMU 同时提供固件和 SD 镜像 | `make run_qemu`。 [SD 固件依赖](Makefile#L454-L463) · [QEMU 的两个输入](Makefile#L558-L561) |
| **`BOOT_MODE=flash`**，板载 Flash | `freeloader.elf` 还嵌入封装后的内核和 initrd。freeloader 把它们拷入 DDR，Flash 版 U-Boot 直接执行固定地址的 `bootm`。顶层 Freeloader 因此也依赖 `boot.zip` 的构建路径。内部缩减流程 `prepare4m` 会重建静态 BusyBox、调整 inittab、裁减库文件并重新打包 | `make BOOT_MODE=flash freeloader`。该分支还定义了 `prepare4m` 和 `freeloader4m`。 [4M 准备流程](Makefile#L431-L452) · [Flash 内嵌段](freeloader/freeloader.S#L611-L623) · [Flash 版 U-Boot 启动命令](conf/evalsoc/uboot_rv64imafdc_flash_config#L13-L17) |
| **`sim`**，已废弃的 XL Spike 路径 | 通过 `CONFIG_INITRAMFS_SOURCE` 把根文件系统编进 `vmlinux_sim`，再转成 `vmlinux_sim.bin`。该文件作为 OpenSBI 的 `FW_PAYLOAD_PATH` 被嵌入 `fw_payload.elf`，同时向 OpenSBI 构建传入仿真专用 DTB。`xl_spike` 加载 payload，OpenSBI 直接交给内嵌内核 | `make sim` 执行仿真，`make opensbi_sim` 只生成 payload。 [内嵌 initramfs 的内核规则](Makefile#L302-L314) · [仿真 DTB](Makefile#L328-L338) · [OpenSBI payload 规则](Makefile#L351-L360) · [payload 嵌入和入口](opensbi/firmware/fw_payload.S#L54-L96) · [xl_spike 入口](Makefile#L537-L545) |

进入或离开 XL Spike 路径时，SDK 给出了 `presim` 和 `preboot`。SD 与 Flash 模式使用不同的 U-Boot 配置文件，默认共用 `work/<SOC>/` 下的构建路径。切换模式时应让对应组件重新读取新模式的配置。[U-Boot 配置与输出目录](Makefile#L107-L119) · [仿真切换目标](Makefile#L531-L545)
