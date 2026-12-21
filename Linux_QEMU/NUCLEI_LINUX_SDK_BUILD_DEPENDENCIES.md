# Nuclei Linux SDK 构建依赖分析

默认配置下，`run_qemu` 汇合两条构建分支。QEMU 用 `-bios` 加载 **Freeloader ELF**，用 `-drive` 接入 **SD 卡镜像**。Freeloader 包含 OpenSBI、U-Boot 和平台设备树。内核、根文件系统和 Linux 使用的设备树来自 SD 卡。见 [Makefile:454-465](../Makefile#L454-L465)、[Makefile:547-561](../Makefile#L547-L561) 和 [conf/evalsoc/uboot.cmd:1-19](../conf/evalsoc/uboot.cmd#L1-L19)。

本文以 SDK 根目录为路径基准，默认从根目录调用 Make。下文用 `W` 简写 `work/evalsoc`，用 `C` 简写 `conf/evalsoc`。两者均为文档记号。

- **源码**指文件中明确写出的规则和配置。未单独标注的规则说明均附源码链接。
- **推导**指假定命令行和环境未覆盖默认值后，静态展开的变量、地址和依赖关系。
- **实物**指对当前工作区已有文件的只读检查。二进制文件以偏移定位，构建产物链接只在本地文件存在时有效。
- **未确认**指需要构建记录或运行验证才能确定的事项。分析期间没有调用 Make、编译、清理或启动 QEMU。

## 1. 从顶层 Makefile 开始

默认目标是 `all: help`。要追踪 QEMU 所需的完整构建链，应从 `run_qemu` 反向查找两个文件目标。见 [Makefile:191-196](../Makefile#L191-L196) 和 [Makefile:558-561](../Makefile#L558-L561)。

| 变量 | 默认值或推导结果 | 来源 |
|---|---|---|
| SOC、CORE、ARCH_EXT | evalsoc、ux900fd、空 | [Makefile:1-13](../Makefile#L1-L13) |
| BOOT_MODE、DISK_SIZE | sd、1024 MiB | [Makefile:15-22](../Makefile#L15-L22) |
| ISA、ABI、XLEN | rv64imafdc、lp64d、64 | [Makefile.core:6](../Makefile.core#L6)、[Makefile:24-43](../Makefile#L24-L43) |
| confdir、wrkdir | C、W | [Makefile:45-51](../Makefile#L45-L51) |
| RISCV、CROSS_COMPILE | W/buildroot_initramfs/host、该目录下的 bin/riscv64-unknown-linux-gnu- | [Makefile:61-65](../Makefile#L61-L65)、[Makefile:148-151](../Makefile#L148-L151) |
| 板级参数 | 固件地址、内核入口、QEMU 机器、AMP 输入等 | [Makefile:147-148](../Makefile#L147-L148)、[conf/evalsoc/build.mk:1-20](../conf/evalsoc/build.mk#L1-L20) |

### 构建依赖总图

箭头从输入指向使用者。实线表示主要前置依赖或子工程产出，虚线表示条件输入或配方中使用的数据和工具。图中合并了配置、目录和时间戳等中间目标。它描述构建关系，不能用来判断 CPU 的运行顺序。

```mermaid
flowchart TD
    BR["Buildroot 配置与构建"] --> TAR["rootfs.tar"] --> SYS["sysroot"]
    SYS --> GCC["target_gcc 前置条件"]
    GCC --> CPP["gen-dts"]
    DTS["板级 DTS"] --> CPP --> PRE["预处理 DTS"]
    PRE --> DTB["平台 DTB"]
    PRE --> KD["boot/kernel.dtb"]
    GCC --> SBI["opensbi"] --> FW["fw_jump.bin"]
    GCC --> UB["uboot"]
    DTB --> UB
    UB --> BIN["u-boot.bin"]
    UB --> MK["tools/mkimage"]
    GCC --> LX["linux"] --> VM["vmlinux"] --> IMG["Image"]
    SYS --> CPIO["initramfs.cpio.gz"]
    IMG --> CPIO
    IMG --> UI["uImage.lz4"]
    CPIO --> UR["uInitrd.lz4"]
    CMD["uboot.cmd"] --> SCR["boot.scr"]
    MK --> SCR
    MK -.-> UI
    MK -.-> UR
    SCR --> ZIP["boot.zip"]
    KD --> ZIP
    UI --> ZIP
    UR --> ZIP
    ZIP --> DISK["disk.img"]
    FW --> FL["Freeloader 子工程"]
    BIN --> FL
    DTB --> FL
    AMP["CORE1_APP_BIN 至 CORE7_APP_BIN"] -.->|按核可选| AB["ampfw_coreX.bin"]
    AB -.-> FL
    ZIP -.->|仅 flash 模式增加依赖| FL
    FL --> ELF["freeloader.elf"]
    ELF --> Q["run_qemu"]
    DISK --> Q
```

图中 `sysroot → target_gcc` 表示顶层 Make 的依赖约束。工具链由 Buildroot 集成，解包 sysroot 的命令只负责展开文件系统。见 [Makefile:232-260](../Makefile#L232-L260)、[Makefile:362-365](../Makefile#L362-L365)。

## 2. 各模块的构建入口

| 模块 | 顶层入口 | 子工程操作与主要产物 |
|---|---|---|
| Buildroot / rootfs | [buildroot_initramfs_sysroot](../Makefile#L362-L365) | 复制配置、运行 olddefconfig 和默认构建，解包 rootfs.tar。[Makefile:237-260](../Makefile#L237-L260) |
| Linux | [linux、vmlinux](../Makefile#L264-L284) | 复制 linux_rv64imafdc_defconfig，设置 ARCH=riscv，构建 vmlinux 和 Image。[路径定义:82-94](../Makefile#L82-L94) |
| initramfs | [initrd](../Makefile#L274-L294) | 依赖 sysroot 和 Linux Image，调用 linux/usr/gen_initramfs.sh |
| 设备树 | [gen-dts 及 DTB 文件目标](../Makefile#L322-L335) | GCC 预处理，dtc 分别输出平台 DTB 和 [boot/kernel.dtb](../Makefile#L397-L398) |
| OpenSBI | [opensbi](../Makefile#L340-L349) | PLATFORM=generic，取 W/opensbi/platform/generic/firmware/fw_jump.bin。[路径定义:96-105](../Makefile#L96-L105) |
| U-Boot | [uboot](../Makefile#L404-L420) | 使用 EXT_DTB，构建 u-boot、u-boot.bin、tools/mkimage。[路径定义:112-119](../Makefile#L112-L119) |
| Freeloader | [freeloader](../Makefile#L422-L429) | 将各输入路径传给子 Makefile，产出 W/freeloader/freeloader.elf。[Makefile:454-465](../Makefile#L454-L465) |

### 2.1 Buildroot、工具链与根文件系统

1. 默认配置 [C/buildroot_initramfs_rv64imafdc_config:3-14](../conf/evalsoc/buildroot_initramfs_rv64imafdc_config#L3-L14) 选择下载外部预编译工具链，前缀为 `riscv64-unknown-linux-gnu`。
2. Buildroot 在 `W/buildroot_initramfs/images/rootfs.tar` 输出根文件系统。[Makefile:76-80](../Makefile#L76-L80)、[buildroot/fs/tar/tar.mk:14-19](../buildroot/fs/tar/tar.mk#L14-L19)。现有 [.config:2955-2956](../work/evalsoc/buildroot_initramfs/.config#L2955-L2956) 启用未压缩 tar。
3. 顶层解包到 `W/buildroot_initramfs_sysroot/`，排除 `./dev` 和 `./usr/share/locale`，再写入时间戳 `W/.buildroot_initramfs_sysroot`。[Makefile:257-260](../Makefile#L257-L260)
4. 打包前执行 [preramfs.sh:21-63](../conf/evalsoc/preramfs.sh#L21-L63)，按 copyfiles.txt 复制文件。若存在 S03net，也会复制到 etc/init.d。最后使用 initramfs.txt 和 sysroot 生成 CPIO。[build.mk:5-6](../conf/evalsoc/build.mk#L5-L6)、[Makefile:286-294](../Makefile#L286-L294)

**实物**　当前 `W/initramfs.cpio.gz` 是未压缩的 SVR4 CPIO。文件名中的 .gz 容易引起误解。[linux/usr/gen_initramfs.sh:249](../linux/usr/gen_initramfs.sh#L249) 直接输出 gen_init_cpio 的结果，后续 [Makefile:393-395](../Makefile#L393-L395) 单独执行 LZ4 压缩。

### 2.2 Linux 与设备树

Linux 子工程的 [arch/riscv/Makefile:158-164](../linux/arch/riscv/Makefile#L158-L164) 将 Image 构建转到 boot 目录，[boot/Makefile:41-45](../linux/arch/riscv/boot/Makefile#L41-L45) 使用 objcopy 生成 `W/linux/arch/riscv/boot/Image`。现有 [内核配置:166](../work/evalsoc/linux/.config#L166) 中 CONFIG_INITRAMFS_SOURCE 为空，SD 路径单独提供 ramdisk。

[板级 DTS](../conf/evalsoc/nuclei_rv64imafdc.dts#L1-L18) 由交叉 GCC 使用 `-E -nostdinc -undef -x assembler-with-cpp` 预处理。时钟和 SIMULATION 宏由 [Makefile:155-168](../Makefile#L155-L168) 决定。两条 dtc 规则读取同一份预处理文件。

| 输出 | 使用者 | 规则 |
|---|---|---|
| W/nuclei_rv64imafdc.dtb | U-Boot 的 EXT_DTB 和 Freeloader 的 fdt.dtb | [Makefile:322-335](../Makefile#L322-L335)、[405-407](../Makefile#L405-L407)、[460-463](../Makefile#L460-L463) |
| W/boot/kernel.dtb | SD 卡中的 Linux 设备树 | [Makefile:397-398](../Makefile#L397-L398)、[556](../Makefile#L556) |

另有 [gen-simdts](../Makefile#L328-L338) 强制设置 SIMULATION=2，供 [fw_payload.elf](../Makefile#L351-L360) 和已标为弃用的 [xl_spike 仿真目标](../Makefile#L537-L545) 使用。默认 QEMU 路径使用 fw_jump.bin。

### 2.3 OpenSBI 与 U-Boot

[顶层 opensbi 规则](../Makefile#L342-L349) 将板级文件从 C/opensbi 复制到 **源码目录** opensbi/platform/generic/nuclei，再调用子工程。虽然指定了 O 输出目录，执行此规则仍可能更新源码树中的平台文件。

[generic/objects.mk:24-35](../opensbi/platform/generic/objects.mk#L24-L35) 启用 FW_JUMP，[firmware/objects.mk:40-45](../opensbi/firmware/objects.mk#L40-L45) 注册 fw_jump.bin。[opensbi/Makefile:551-555](../opensbi/Makefile#L551-L555) 先链接 fw_jump.elf，再通过 objcopy 生成 fw_jump.bin。

**推导**　[板级 FW_TEXT_START](../conf/evalsoc/build.mk#L1) 为 0x80000000。按 RV64 分支计算，FW_JUMP_ADDR 为 0x80200000，FW_JUMP_FDT_ADDR 为 0x88000000。现有 [U-Boot 配置:41](../work/evalsoc/u-boot/.config#L41) 的 CONFIG_TEXT_BASE 同为 0x80200000。

U-Boot 配置由 ISA 和 BOOT_MODE 选择，默认是 [uboot_rv64imafdc_sd_config](../conf/evalsoc/uboot_rv64imafdc_sd_config#L18)。[u-boot/dts/Makefile:13-14](../u-boot/dts/Makefile#L13-L14) 接收外部 DTB。现有 [.config:597-598](../work/evalsoc/u-boot/.config#L597-L598) 启用 OF_SEPARATE，相关拼接和复制规则见 [u-boot/Makefile:1215-1227](../u-boot/Makefile#L1215-L1227)。

## 3. freeloader.elf 如何生成

[顶层 Makefile:454-465](../Makefile#L454-L465) 将输出目录、ISA、ABI、工具链前缀、板级配置和各镜像路径传给 freeloader 子工程。下表区分文件依赖和实际嵌入内容。

| 输入 | 子工程本地文件 | 条件与源码 |
|---|---|---|
| fw_jump.bin、u-boot.bin、平台 DTB | opensbi.bin、u-boot.bin、fdt.dtb | [复制规则:92-105](../freeloader/Makefile#L92-L105)、[汇编嵌入:537-553](../freeloader/freeloader.S#L537-L553) |
| CORE1_APP_BIN 至 CORE7_APP_BIN | ampfw_core1.bin 至 ampfw_core7.bin | 每核独立判断，路径非空才复制并定义 WITH_AMPFW_COREX。[子 Makefile:107-149](../freeloader/Makefile#L107-L149)、[汇编:555-609](../freeloader/freeloader.S#L555-L609) |
| uImage.lz4、uInitrd.lz4 | kernel.bin、initrd.bin | 仅 flash 模式启用 BOOT_MODE_FLASH。[子 Makefile:151-160](../freeloader/Makefile#L151-L160)、[汇编:611-623](../freeloader/freeloader.S#L611-L623) |

```mermaid
flowchart LR
    CFG["freeloader.mk"] --> MEM["memory.lds"] --> LDS["linker.lds"]
    SBI["opensbi.bin"] --> ASM["freeloader.S / .incbin"]
    UB["u-boot.bin"] --> ASM
    DT["fdt.dtb"] --> ASM
    AMP["ampfw_coreX.bin"] -.->|对应宏启用| ASM
    K["kernel.bin 和 initrd.bin"] -.->|flash| ASM
    ASM --> LINK["交叉 GCC 汇编与链接"]
    LDS --> LINK
    LINK --> ELF["freeloader.elf"]
    LINK --> MAP["freeloader.map"]
    ELF --> BIN["freeloader.bin"]
    ELF --> DASM["freeloader.dasm"]
```

[板级 freeloader.mk:1-14](../conf/evalsoc/freeloader.mk#L1-L14) 设置 FLASH_BASE=0x20000000、FLASH_SIZE=32M。[子 Makefile:162-178](../freeloader/Makefile#L162-L178) 生成 memory.lds，使用交叉 GCC、-nostartfiles 和 -Tlinker.lds 链接 ELF，并生成 map、bin 和反汇编文件。

[linker.lds:1-74](../freeloader/linker.lds#L1-L74) 用 ENTRY(_start) 指定入口符号，按顺序保留代码和各载荷段。[freeloader.S:89-93](../freeloader/freeloader.S#L89-L93) 定义该符号。正常启动路径将 OpenSBI 基地址装入 t0 后执行 jr t0。[freeloader.S:12](../freeloader/freeloader.S#L12)、[475-490](../freeloader/freeloader.S#L475-L490)

### 3.1 AMP 可选固件

AMP 指非对称多处理。SDK 接收为指定 hart 准备的外部二进制应用。[顶层 amp_bins](../Makefile#L153) 在 sd 和 flash 两种模式中都参与依赖。当前 [build.mk:7-14](../conf/evalsoc/build.mk#L7-L14) 七个输入均为空。

**嵌入固件和选择启动路径由不同条件控制。** 路径非空才编译对应的[复制代码](../freeloader/freeloader.S#L334-L417)。Hart 0 准备镜像，其余 hart 等待后按实际指令 `bgeu t0, t1` 判断 `mhartid >= AMP_START_CORE`。第 250 行注释的比较方向写反了。[freeloader.S:227-277](../freeloader/freeloader.S#L227-L277)

**推导**　默认 AMP_START_CORE=8。若八个 hart 编号为 0 至 7，没有核心进入 AMP 分支。独立固件的跳转地址为 `DDR_BASE + AMPFW_START_OFFSET + AMPFW_SIZE × (mhartid - 1)`，Core 1 从 0xFE000000 开始，每核间隔 4 MiB。见 [freeloader.mk:1-14](../conf/evalsoc/freeloader.mk#L1-L14)、[freeloader.S:34-58](../freeloader/freeloader.S#L34-L58)。仅降低阈值不会自动提供固件。

### 3.2 当前 ELF 实物核对

现有 ELF 入口为 0x20000000。对 ELF 内容逐字节查找，三个输入文件均完整匹配。地址可与 [freeloader.map:18-45](../work/evalsoc/freeloader/freeloader.map#L18-L45) 交叉核对。

| 输入 | ELF 内文件偏移 | Flash 中的链接地址 |
|---|---:|---:|
| fw_jump.bin | 0x2CC0 | 0x20001CC0 |
| u-boot.bin | 0x44BE8 | 0x20043BE8 |
| nuclei_rv64imafdc.dtb | 0xADA68 | 0x200ACA68 |

[map:46-73](../work/evalsoc/freeloader/freeloader.map#L46-L73) 中 AMP、kernel、initrd 的位置计数器均未增长，符合当前 SD 配置。

## 4. disk.img 如何生成

[bootimages](../Makefile#L368-L372) 依赖 boot.zip，[gendisk](../Makefile#L547-L556) 依赖 disk.img。创建磁盘的规则先要求 boot.zip 就绪，随后直接读取 boot/ 下的四个文件。

| boot/ 文件 | 生成过程 | 源码 |
|---|---|---|
| boot.scr | 将 C/uboot.cmd 交给 mkimage -T script | [Makefile:378-379](../Makefile#L378-L379) |
| uImage.lz4 | Image 经 lz4 -9 压缩，再由 mkimage -T kernel -C lz4 封装 | [Makefile:384-391](../Makefile#L384-L391) |
| uInitrd.lz4 | CPIO 经 lz4 -9 -l 压缩，再由 mkimage -T ramdisk 封装 | [Makefile:393-395](../Makefile#L393-L395) |
| kernel.dtb | dtc 编译预处理后的 DTS | [Makefile:397-398](../Makefile#L397-L398) |

```mermaid
flowchart TD
    B["boot.scr、kernel.dtb、uImage.lz4、uInitrd.lz4"] --> Z["boot.zip"]
    Z -->|前置依赖| D["dd 创建空白镜像"]
    D --> F["mformat 格式化 FAT32"]
    F --> C["mcopy"]
    B -.->|直接读取四个文件| C
    C --> I["disk.img"]
```

[Makefile:400-402](../Makefile#L400-L402) 对 boot/ 整个目录打包。[Makefile:552-556](../Makefile#L552-L556) 的磁盘配方依次执行以下操作。

1. dd 从 /dev/zero 创建镜像。默认块大小 1024M，块数为 1。
2. mformat 使用 `-F -h 64 -s 32 -t 1023`，其中 1023 由 DISK_SIZE 减一得到。
3. mcopy 将上述四个文件写入 FAT 根目录。格式化或复制失败时，配方尝试删除镜像。

**实物**　当前 W/disk.img 为 1024 MiB 的 FAT32 镜像。只读解析根目录并逐字节比较得到以下结果。

| 文件 | FAT 短目录项文件偏移 | 字节数 | 与 W/boot/ 比较 |
|---|---:|---:|---|
| boot.scr | 0x203000 | 764 | 一致 |
| kernel.dtb | 0x203020 | 7,768 | 一致 |
| uImage.lz4 | 0x203060 | 5,079,865 | 一致 |
| uInitrd.lz4 | 0x2030A0 | 8,261,515 | 一致 |
| thread_demo | 0x2030E0 | 13,384 | 无对应文件 |

**未确认**　无法确定 thread_demo 的写入来源。**重新执行完整磁盘创建配方会覆盖现有镜像**，标准 mcopy 清单不含此文件。[Makefile:553-556](../Makefile#L553-L556)

## 5. 最终 QEMU 命令与参数

[Makefile:558-561](../Makefile#L558-L561) 先执行版本查询，再启动虚拟机。以下为默认参数的静态展开，使用 SDK 根目录下的相对路径等价表示两个绝对路径。

```bash
qemu-system-riscv64 --version
qemu-system-riscv64 \
  -M nuclei_evalsoc,download=flashxip \
  -smp 8 -m 2G \
  -cpu nuclei-ux900fd,ext=_svpbmt_zicbom_sstc_sscofpmf_zba_zbb_zbc_zbs_zicond \
  -bios work/evalsoc/freeloader/freeloader.elf \
  -nographic \
  -drive file=work/evalsoc/disk.img,if=sd,format=raw
```

| 参数 | 来源 |
|---|---|
| qemu-system-riscv64 | [Makefile:176-177](../Makefile#L176-L177) 拼接 [XLEN](../Makefile#L39-L43) |
| -M、-smp、-m | [conf/evalsoc/build.mk:3-4](../conf/evalsoc/build.mk#L3-L4) 的 QEMU_MACHINE_OPTS |
| -cpu、ext | [CORE 和 ARCH_EXT](../Makefile#L6-L13) 加上 [第 561 行](../Makefile#L561) 固定后缀。ARCH_EXT 为空时保留前导下划线 |
| -bios、-drive | [ELF 路径](../Makefile#L107-L110)、[磁盘路径](../Makefile#L130-L131) |
| -nographic、if=sd、format=raw、QEMU_RUN_OPTS | [Makefile:561](../Makefile#L561) 固定前三项，末尾追加外部选项 |

**推导**　这里的 download=flashxip 是 QEMU 机器参数，BOOT_MODE=sd 控制 SDK 打包方式。两项同时出现符合默认配置。即使切换到 flash，顶层 run_qemu 仍明确要求 disk.img 并传入 SD 参数。[Makefile:454-458](../Makefile#L454-L458)、[558-561](../Makefile#L558-L561)

### 5.1 启动脚本的差别

| 脚本 | 行为 |
|---|---|
| [qemu_run.sh:18-69](../qemu_run.sh#L18-L69) | 优先选择随 SDK 提供的 QEMU。默认配置、镜像非空且满足第 41–43 行全部条件时，给两个文件目标传入 Make 的 -o 选项以复用镜像。--rebuild 走正常依赖判断。--debug 追加 -gdb tcp:127.0.0.1:3333 -S -snapshot |
| [qemu_config.sh:3-15](../qemu_config.sh#L3-L15) | 先构建 sysroot，再以 -j8 LOCALVERSION=-qemu-debug 调用 run_qemu |
| [qemu_debug.sh:79-83](../qemu_debug.sh#L79-L83)、[125-130](../qemu_debug.sh#L125-L130) | 镜像缺失时调用构建规则，随后直接启动带 GDB 参数的 QEMU |
| [qemu_probe.sh:141-145](../qemu_probe.sh#L141-L145) | 直接调用 QEMU，通过 FIFO 提供输入并记录输出 |

## 6. 从构建产物看启动顺序

下图是根据默认配置推导的主核启动路径。这里的箭头表示控制权传递，与第 1 节构建依赖图含义不同。

```mermaid
flowchart TD
    F["Freeloader _start / 0x20000000"] --> S["OpenSBI / 0x80000000"]
    S --> U["U-Boot / 0x80200000"]
    U --> B["boot.scr / fatload 与 bootm"]
    B --> K["Linux _start / 物理入口 0x80400000"]
    K --> A["_start_kernel"] --> M["setup_vm 与 relocate_enable_mmu"]
    M --> C["start_kernel"]
```

[uboot.cmd:1-19](../conf/evalsoc/uboot.cmd#L1-L19) 将压缩内核读到 0x83000000、ramdisk 读到 0x88300000，存在 DTB 时将其读到 0x88000000，再执行 bootm。内核解压目标与入口均由 [build.mk:2](../conf/evalsoc/build.mk#L2) 指定为 0x80400000。现有 uImage.lz4 头部偏移 0x10 和 0x14 的值与配置一致。

[U-Boot 的 bootm.c:86-105](../u-boot/arch/riscv/lib/bootm.c#L86-L105) 使用 images->ep 调用内核，传入 hart ID 与 DTB 地址。Freeloader 和 Linux 各自独立链接，两个 _start 是独立符号。Linux 的 [链接脚本:26](../linux/arch/riscv/kernel/vmlinux.lds.S#L26) 指定入口，现有 [System.map:3](../work/evalsoc/linux/System.map#L3) 记录链接虚拟地址 0xFFFFFFFF80000000。进入 [head.S:20-38](../linux/arch/riscv/kernel/head.S#L20-L38) 后跳到 [_start_kernel](../linux/arch/riscv/kernel/head.S#L197)，完成[早期页表和 MMU 初始化](../linux/arch/riscv/kernel/head.S#L293-L329)，随后进入 [start_kernel()](../linux/init/main.c#L888)。

## 7. 静态分析的边界

- **潜在并行构建问题**　[Makefile:375-402](../Makefile#L375-L402) 中，仅 boot.scr 显式依赖 mkimage。两个 LZ4 目标也调用该工具，却没有声明这条依赖。boot/ 目录与其中文件也是 boot.zip 的并列前置条件。全新目录并行构建时可能出现先后顺序问题，本次未复现。
- **未确认**　已有产物与部分输入匹配，不能证明所有文件都来自目前源码的同一次构建。实际调用使用的环境覆盖、QEMU 版本、复位首条指令、最终页表映射和 Linux 是否启动成功均未做运行验证。
