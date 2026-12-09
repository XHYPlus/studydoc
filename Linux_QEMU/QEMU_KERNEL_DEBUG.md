# Nuclei QEMU 内核调试镜像构建与验证

调试目标为 `evalsoc / ux900fd`，使用 8 个 RV64 hart、2 GiB 模拟内存和 FAT SD 卡启动。内核启用 DWARF 4，GDB 加载同次构建的 `vmlinux`。调试产物位于 `work/qemu-kernel-debug/`，默认 SDK 输出目录为 `work/evalsoc/`。前七节对应 [todolist.txt](todolist.txt)，第 8 节记录 `make clean` 后的恢复步骤。

## 1. SDK 目录与版本

| 路径 | 内容与版本 |
| --- | --- |
| [Makefile](Makefile) 和 [conf/evalsoc/](conf/evalsoc/) | SDK 构建入口和板级配置，SDK 提交 `0fadc19` |
| [freeloader/](freeloader/) | Nuclei Freeloader，提交 `533ed1fc14ef` |
| [opensbi/](opensbi/) | OpenSBI，提交 `a7f7558c9fa6`，本次复用的固件启动横幅为 `OpenSBI v1.3` |
| [u-boot/](u-boot/) | U-Boot，启动横幅为 `2024.01-00010-g0c7ce6ae63` |
| [linux/](linux/) | Linux 6.6.129，提交 `44ef5e81b4b5` |
| [buildroot/](buildroot/) | Buildroot 提交 `ea71eadd504b`，guest 的 `/etc/os-release` 报告 `Buildroot 2025.08.3` |
| `Nuclie_linux_toolchain/gcc/` | Nuclei RISC-V GNU 交叉编译器和 binutils |
| `QEMU_OPENOCD/` | Nuclei 2025.10 主机工具包，本次使用 QEMU `9.0.4 (v9.0.4-143-g1857be8c7d)` |
| `work/` | 编译输出、磁盘镜像和验证日志 |

在 SDK 根目录运行 `git rev-parse --short HEAD`、`git submodule status` 和 `git status --short` 可核对 checkout 及本地修改。

## 2. 交叉编译器与宿主机依赖

宿主机为 Ubuntu 22.04.5 x86_64。本次使用 SDK 附带的 `riscv64-unknown-linux-gnu-gcc` 14.2.1 和 GNU binutils 2.44，宿主机 GCC 为 11.4.0，GDB 为 `gdb-multiarch` 12.1。内核构建依赖 GNU Make、宿主机编译工具、Bison、Flex、M4、Perl、Python、bc 和系统头文件。打包使用 DTC、LZ4、`mkimage`、zip 和 mtools。完整 SDK 的依赖清单见 [.github/apt.txt](.github/apt.txt) 和 [.github/pipreq.txt](.github/pipreq.txt)。

本机使用用户目录安装缺失的 Ubuntu 软件包。需要重建该工具目录时，从 SDK 根目录执行：

```bash
host_packages=$(mktemp -d)
(
  cd "$host_packages"
  apt-get download libfdt1 mtools bison flex m4 gawk libsigsegv2 \
    libssl-dev device-tree-compiler u-boot-tools
  host_prefix="$HOME/.local/opt/nuclei-linux-sdk-host"
  mkdir -p "$host_prefix"
  for package in ./*.deb; do
    dpkg-deb -x "$package" "$host_prefix"
  done
)
```

本机的 `work/qemu-env.sh` 设置了 Nuclei 工具、用户目录 `PATH` 和 `LD_LIBRARY_PATH`。如果需要在新 shell 中显式配置，使用以下等价设置。构建命令沿用这些变量，均从 SDK 根目录执行。

```bash
set -euo pipefail
sdk="$PWD"
out="$sdk/work/qemu-kernel-debug"
soc_conf="$sdk/conf/evalsoc"
host_tools="$HOME/.local/opt/nuclei-linux-sdk-host/usr"
export PATH="$sdk/QEMU_OPENOCD/nuclei-qemu-2025.10-linux-x64/qemu/bin:$host_tools/bin:$PATH"
export LD_LIBRARY_PATH="$host_tools/lib/x86_64-linux-gnu${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
export BISON_PKGDATADIR="$host_tools/share/bison"
export M4="$host_tools/bin/m4"
export CROSS_COMPILE="$sdk/Nuclie_linux_toolchain/gcc/bin/riscv64-unknown-linux-gnu-"
export CPATH="$host_tools/include:$host_tools/include/x86_64-linux-gnu"
export LIBRARY_PATH="$host_tools/lib/x86_64-linux-gnu"
"${CROSS_COMPILE}gcc" --version
"${CROSS_COMPILE}ld" --version
qemu-system-riscv64 --version
gdb-multiarch --version
mformat --version
```

原有 Buildroot 编译器包装器和缓存中的 U-Boot `mkimage` 都要求 `GLIBC_2.38`，原 U-Boot 构建缓存还引用了旧工作目录。这里直接使用 SDK 中能在本机运行的交叉工具链，并通过 Ubuntu `u-boot-tools` 的 `mkimage` 生成 legacy 镜像。通过 `M4` 和 `BISON_PKGDATADIR` 将代码生成工具指向用户目录安装的位置。

## 3. 启动链与镜像组成

| 阶段 | 输入与作用 |
| --- | --- |
| QEMU 启动 | `-bios` 加载 Freeloader ELF，机器为 `nuclei_evalsoc,download=flashxip` |
| Freeloader 和 OpenSBI | Freeloader 交接到嵌入的 OpenSBI 固件，OpenSBI 初始化 hart 并提供 SBI，随后进入 U-Boot |
| U-Boot | 执行 SD 卡上的 `boot.scr`，读取内核、DTB 和 initramfs。封装的内核加载地址和入口均为 `0x80400000` |
| 内核 | `linux/arch/riscv/boot/Image` 经 LZ4 和 `mkimage` 封装为 `uImage.lz4`。同次构建的 `linux/vmlinux` 含 DWARF，用于 GDB |
| 设备树 | [nuclei_rv64imafdc.dts](conf/evalsoc/nuclei_rv64imafdc.dts) 经预处理和 `dtc` 生成 `kernel.dtb`，提供 CPU、内存、中断与外设布局 |
| 根文件系统 | 从缓存的 Buildroot `rootfs.tar` 展开并应用 SDK overlay，再按 [initramfs.txt](conf/evalsoc/initramfs.txt) 加入设备节点和 `/init`，封装为 `uInitrd.lz4` |

本次从源码重编内核、设备树和启动脚本。从已有 Buildroot 用户态归档重新生成 initramfs，并复用已启动验证的 Freeloader、OpenSBI 和 U-Boot 固件。固件生成和各阶段依赖见 [SDK Makefile](Makefile)，SD 加载地址见 [uboot.cmd](conf/evalsoc/uboot.cmd)。

## 4. 编译并生成调试 SD 镜像

[RV64 defconfig](conf/evalsoc/linux_rv64imafdc_defconfig) 已启用 `CONFIG_DEBUG_INFO_DWARF4=y` 和 `CONFIG_GDB_SCRIPTS=y`。`olddefconfig` 解析后，`scripts/diffconfig` 确认相对基线只有调试信息与 GDB 脚本相关配置发生变化。该配置开启 frame pointer，关闭 KASLR。使用 `LOCALVERSION=-qemu-debug`，可在 GDB 和 guest 中核对启动的是这次构建的内核。

以下手工打包命令需要 Buildroot 生成的 `rootfs.tar`。当前工作区先按第 8 节生成该归档，再从第 2 节的环境设置继续执行。

```bash
mkdir -p "$out/linux" "$out/boot" "$out/rootfs"
cp "$soc_conf/linux_rv64imafdc_defconfig" "$out/linux/.config"
make -C linux O="$out/linux" ARCH=riscv LOCALVERSION=-qemu-debug olddefconfig
make -C linux O="$out/linux" ARCH=riscv LOCALVERSION=-qemu-debug -j8 \
  vmlinux Image scripts_gdb

"${CROSS_COMPILE}gcc" -E -nostdinc -undef -x assembler-with-cpp \
  "$soc_conf/nuclei_rv64imafdc.dts" -o "$out/kernel.dts"
dtc -O dtb -o "$out/boot/kernel.dtb" "$out/kernel.dts"
mkimage -A riscv -T script -O linux -C none -a 0 -e 0 -n bootscript \
  -d "$soc_conf/uboot.cmd" "$out/boot/boot.scr"

tar --no-same-owner -xpf "$sdk/work/qemu-post-clean/evalsoc/buildroot_initramfs/images/rootfs.tar" \
  -C "$out/rootfs" --exclude ./dev --exclude ./usr/share/locale
bash "$soc_conf/preramfs.sh" "$soc_conf" "$out/rootfs" copyfiles.txt
cp -af "$soc_conf/S03net" "$out/rootfs/etc/init.d/"
(
  cd "$out/linux"
  "$sdk/linux/usr/gen_initramfs.sh" \
    -o "$out/initramfs.cpio.gz" -u "$(id -u)" -g "$(id -g)" \
    "$soc_conf/initramfs.txt" "$out/rootfs"
)
lz4 "$out/initramfs.cpio.gz" "$out/initramfs.cpio.gz.lz4" -f -9 -l
mkimage -A riscv -T ramdisk -C lz4 -n Initrd \
  -d "$out/initramfs.cpio.gz.lz4" "$out/boot/uInitrd.lz4"

lz4 "$out/linux/arch/riscv/boot/Image" "$out/Image.lz4" -f -9
mkimage -A riscv -O linux -T kernel -C lz4 -a 0x80400000 -e 0x80400000 \
  -n Linux -d "$out/Image.lz4" "$out/boot/uImage.lz4"
(
  cd "$out/boot"
  zip -q "$out/boot.zip" boot.scr kernel.dtb uImage.lz4 uInitrd.lz4
)
make -o "$out/boot.zip" boot_zip="$out/boot.zip" boot_wrkdir="$out/boot" \
  qemu_disk="$out/disk.img" DISK_SIZE=128 gendisk

readelf -WS "$out/linux/vmlinux" | grep -E '\.debug_(info|line|abbrev)'
for image in boot.scr kernel.dtb uImage.lz4 uInitrd.lz4; do
  mtype -i "$out/disk.img" "::$image" | cmp - "$out/boot/$image"
done
```

本次生成 140 MiB 的 `vmlinux`、约 15 MiB 的原始 `Image` 和 128 MiB 的 `disk.img`。`readelf` 确认 DWARF 版本为 4，SD 镜像内四个文件经 `cmp` 验证与打包产物一致。

`dtc` 报告现有 DTS 中断控制器节点缺少 `#address-cells`。生成的 DTB 与基线逐字节一致。链接器报告 EFI stub 的 `.riscv.jvt` 孤儿节，内核 `Image` 仍成功生成。

## 5. 检查 CPU、内存、中断和外设

登录 guest 后运行以下命令。启动命令见第 7 节。

```sh
uname -a
cat /etc/os-release
cat /proc/cmdline
nproc
cat /sys/devices/system/cpu/online
grep -E '^(processor|hart|isa|mmu)' /proc/cpuinfo
free -m
cat /proc/interrupts
cat /sys/devices/system/clocksource/clocksource0/current_clocksource
ls /sys/bus/platform/devices /sys/class/net
ls /dev/ttyNUC* /dev/mmcblk* /dev/mtd*
dmesg | grep -iE 'plic|riscv.*intc|riscv.*timer|nuclei_spi|spi-nor|mmcblk|ttyNUC|nuclei.*xec'
cat /proc/mtd
mount -o ro /dev/mmcblk0p1 /mnt
ls /mnt
```

| 检查项 | 本次实测 |
| --- | --- |
| 系统 | `Linux 6.6.129-qemu-debug`，`riscv64`，Buildroot 2025.08.3，`root` 登录成功 |
| CPU | CPU `0-7` 全部在线，ISA 基础为 `rv64imafdc`，MMU 为 `sv57` |
| 内存 | QEMU 配置 2 GiB，guest `MemTotal` 为 `2017720 kB`，`free -m` 显示 1970 MiB |
| 中断 | PLIC 位于 `0x1c000000`，内核映射 53 个中断和 16 个 context。UART 和两路 SPI 分别使用 PLIC 源 33、35、37 |
| 定时器 | 32,768 Hz，`riscv_clocksource`，S 模式定时中断由 `sstc` 提供，对应 `/proc/interrupts` 中的 RISC-V INTC 源 5 |
| UART 和存储 | `ttyNUC0` 位于 `0x10013000`，SPI-NOR `w25q512jvq` 为 64 MiB，SD 为 128 MiB。只读挂载 `/dev/mmcblk0p1` 后可见四个启动文件 |
| 网络设备 | 本次 guest 枚举出 `lo` 和 `sit0`，启动脚本报告 `eth0` 缺失 |

## 6. 用 GDB 验证 C 源码断点

### 从宿主机直接连接

在**宿主机终端 1**进入 SDK 根目录，使用已有的默认镜像启动调试实例：

```bash
./qemu_run.sh --debug
```

脚本会配置 QEMU 所需的宿主机环境，在 `127.0.0.1:3333` 开启 GDB 监听并让 CPU 停在复位入口。执行 `continue` 前，串口没有 Linux 启动日志是正常的。调试实例使用 SD 卡快照，guest 的磁盘写入会在退出时丢弃。[启动脚本](qemu_run.sh#L63-L69)

在**宿主机终端 2**进入同一目录，用与 SD 镜像里的内核配套的 `vmlinux` 启动 GDB：

```bash
gdb-multiarch -q work/evalsoc/linux/vmlinux
```

在 `(gdb)` 提示符下输入：

```gdb
target remote 127.0.0.1:3333
hbreak *start_kernel
continue
```

实测命中 `start_kernel`。这里使用的是 QEMU 内置的 GDB 接口，两边的命令均在宿主机执行。当前 guest 镜像未安装用于调试用户态程序的 `gdbserver`，在 guest 的 Linux Shell 中输入它会报 `command not found`。[当前 Buildroot 配置](work/evalsoc/buildroot_initramfs/.config#L635-L636)

1.在gdb界面，通过 info registers xx 指令查看某个寄存器
比如：
(gdb) info registers pc a0 a1 satp
pc             0xffffffff80600650	0xffffffff80600650 <start_kernel>
a0             0xff1bfffffec00000	-64176294711001088
a1             0x0	0
satp           0xa000000000080c05	-6917529027640554491
2.用 print（简写 p）按指定格式查看单个寄存器

  注意：在 print、x 等表达式中引用寄存器，必须在前面加 $ 符号。

    (gdb) p/x $pc       # 以十六进制打印 PC
    (gdb) p/a $pc       # 打印 PC 对应的符号名和偏移量（例如
    <start_kernel+0x10>）
    (gdb) p/x $a0       # 以十六进制打印 a0
    (gdb) p/d $a0       # 以有符号十进制打印 a0
    (gdb) p/u $a1       # 以无符号十进制打印 a1

(gdb) p/x $pc
$2 = 0xffffffff80600650
 如果程序或内核刚好在函数处停下，也可以结合寄存器直接看该寄存器指向的指令或
  内存：

    (gdb) x/4i $pc      # 反汇编查看从 PC 开始的 4 条指令
    (gdb) x/8gx $a1     # 把 a1 当作指针，按 64 位十六进制查看其指向的 8 个字
    (gdb) x/s $a0       # 把 a0 当作字符串指针，打印其中的字符串

(gdb) x/4i $pc
=> 0xffffffff80600650 <start_kernel>:	addi	sp,sp,-80
   0xffffffff80600652 <start_kernel+2>:	sd	ra,72(sp)
   0xffffffff80600654 <start_kernel+4>:	sd	s0,64(sp)
   0xffffffff80600656 <start_kernel+6>:	sd	s1,56(sp)

 3. 开启 TUI 寄存器窗口实时盯盘（单步调试最直观）
  在 (gdb) 中输入：

    (gdb) layout regs

  终端上方会分屏常驻显示所有寄存器；每次执行 si（单步一条汇编指令）或 n/s
  时，数值发生变化的寄存器会自动高亮。

  • 切换/退出 TUI 界面：输入 tui disable，或按快捷键 Ctrl+X 后再按 A。
  ──────
  4. 每次断住自动打印（display）

  如果不想开 TUI 分屏，只想每次暂停时自动打印 pc、a0、a1：

    (gdb) display/x $pc
    (gdb) display/x $a0
    (gdb) display/x $a1

每次si步进调试时，自动打印附近的汇编代码：
display/5i $pc（最轻量，不改变当前命令行界面）
  直接利用你已经在用的 display 命令，把指令也加进去自动显示：
    (gdb) display/5i $pc

  • 效果：每次执行 si 停下来时，GDB 会自动打印从当前 $pc 开始的 5 条汇编指令（带 =>
  箭头指示当前行），以及你之前设置的其他 display 寄存器。
  • 操作技巧：敲完一次 si 之后，后面直接连续按回车键（Enter），GDB 会自动重复执行上一条
  si，实现“按一下回车单步一条指令 + 自动刷新汇编与寄存器”。
  • 取消方法：用 info display 查编号，再执行 undisplay <编号>。

### 按源码行设置断点和单步

如果想在稍后的 `setup_arch` 调用处停下，把 `hbreak *start_kernel` 换成 `hbreak init/main.c:911`。命中后可用 `list`、`bt`、`info locals` 和 `next` 查看源码、调用栈、局部变量及单步结果。[setup_arch 调用](linux/init/main.c#L911)

也可以在 GDB 中继续跟到 `rest_init`：

```gdb
hbreak rest_init
continue
bt
info threads
detach
```

之前的源码级测试在 `init/main.c:911` 停住，`next` 移到第 912 行，随后命中 `rest_init` 的第 703 行。调用栈为 `rest_init → arch_call_rest_init → start_kernel → _start_kernel`。`info locals` 中出现 `<optimized out>` 表示该位置的变量值受编译器优化影响。`detach` 后 QEMU 会继续运行，串口随后出现登录提示。[rest_init 源码](linux/init/main.c#L698-L709)

### 在 Linux 汇编入口设置断点

如果想在 Linux 内核最早的汇编入口（[head.S](linux/arch/riscv/kernel/head.S#L21-L360) 中的 `_start` 或 `_start_kernel`）停下来，**不能直接写 `b _start`**，必须对**物理加载地址下硬件断点（`hbreak`）**：

1. **为什么不能直接 `b _start`**
   - **MMU 尚未开启，虚拟地址与物理地址不一致**：`vmlinux` 中的 `_start` 链接在内核虚拟地址 `0xffffffff80000000`（`_start_kernel` 在 `0xffffffff800010d0`）。但在 [build.mk](conf/evalsoc/build.mk#L2) 中配置了 `UIMAGE_AE_CMD := -a 0x80400000 -e 0x80400000`，由 [Makefile](Makefile#L390) 传给 `mkimage`：
     - `-a 0x80400000`（Load Address）：U-Boot 会把压缩内核解压并放到物理内存 `0x80400000` 处；
     - `-e 0x80400000`（Entry Point）：解压完成后跳转到物理地址 `0x80400000` 执行内核第一条指令。
     - 在执行 [relocate_enable_mmu](linux/arch/riscv/kernel/head.S#L74-L128) 打开 MMU 之前，CPU 的 `PC` 全程运行在物理地址上，因此直接对虚拟地址 `0xffffffff80000000` 下断点不会触发。
   - **必须用 `hbreak`（硬件断点），不要用 `b`（软件断点）**：GDB 连上 QEMU 时 CPU 停在复位阶段，U-Boot 尚未把 `uImage.lz4` 解压到 `0x80400000`。若提前下普通软件断点，写入内存的断点指令会被 U-Boot 解压内核时覆盖；使用 `hbreak` 不会改写内存。

2. **`0x80400000` 处指令与相关地址区分**
   - **`0x80400000`（`_start`）**：对于 Linux 内核而言，这里就是内核开始执行的第一条指令。当前启用了 `CONFIG_EFI`，开头两句反汇编对应为 `c.li s4, -13`（机器码小端序即 `"MZ"` 头）和 `j _start_kernel`，随后是镜像加载偏移、大小与魔数等元数据头。
   - **`0x804010d0`（`_start_kernel`）**：跳过头部元数据后的真正内核初始化汇编入口（`0x80400000 + 0x10d0`，第一条指令为 `csrw sie, zero` 关中断）。
   - **与引导阶段其他地址的区别**：系统上电最先运行的是 `freeloader` → OpenSBI（[build.mk](conf/evalsoc/build.mk#L1) 中 `FW_TEXT_START := 0x80000000`）→ U-Boot（[uboot_rv64imafdc_sd_config](conf/evalsoc/uboot_rv64imafdc_sd_config#L2) 中 `CONFIG_TEXT_BASE=0x80200000`）；[uboot.cmd](conf/evalsoc/uboot.cmd#L19) 中 `bootm 0x83000000 ...` 的 `0x83000000` 是未解压 `uImage.lz4` 的临时存放地址，之后才解压并跳转到 `0x80400000`。

3. **GDB 操作步骤**

在按前文启动 `./qemu_run.sh --debug` 和 `gdb-multiarch -q work/evalsoc/linux/vmlinux` 后，在 `(gdb)` 中输入：

```gdb
target remote 127.0.0.1:3333
hbreak *0x80400000    # 停在 _start 第一条指令；若想直接停在 _start_kernel 可改为 hbreak *0x804010d0
continue
```

命中后即可结合前文的寄存器查看命令进行汇编级单步，再接力到开启 MMU 后的 C 入口：

```gdb
x/10i $pc             # 查看当前物理地址处的汇编指令
info registers a0 a1  # 查看传入的 hartid (a0) 和设备树 DTB 物理地址 (a1)
si                    # 单步执行一条汇编指令
hbreak *start_kernel  # 接力到开 MMU 后的 C 入口
continue
```

> 若重新编译过内核，可通过 `readelf -sW work/evalsoc/linux/vmlinux | grep -E " (_start|_start_kernel)$"` 重新核对 `_start_kernel` 相对 `_start` 的偏移量（当前为 `0x10d0`）。

## 7. 启动命令

在 SDK 根目录加载本机环境脚本，或沿用第 2 节设置的 `PATH` 和 `LD_LIBRARY_PATH`。正常启动直接执行数组中的命令，调试启动为其附加本机 GDB 端口和复位暂停选项。

```bash
source work/qemu-env.sh
qemu_debug_image=(
  qemu-system-riscv64
  -M nuclei_evalsoc,download=flashxip -smp 8 -m 2G
  -cpu nuclei-ux900fd,ext=_svpbmt_zicbom_sstc_sscofpmf_zba_zbb_zbc_zbs_zicond
  -bios work/qemu-post-clean/evalsoc/freeloader/freeloader.elf
  -nographic
  -drive file=work/qemu-kernel-debug/disk.img,if=sd,format=raw,snapshot=on
)

# 正常启动
"${qemu_debug_image[@]}"

# 或启动后等待 GDB
"${qemu_debug_image[@]}" -gdb tcp:127.0.0.1:3333 -S
```

在 `nucleisys login:` 使用账户 `root`、密码 `nuclei`。退出 QEMU 时按 `Ctrl+A`，松开后按 `X`，本次实测返回成功。

本地日志位于 `work/qemu-kernel-debug/`。[内核构建日志](work/qemu-kernel-debug/build-kernel.log)记录编译和链接，[打包日志](work/qemu-kernel-debug/build-sd.log)记录镜像和 DWARF 节检查，[GDB 日志](work/qemu-kernel-debug/gdb.log)记录断点和单步，[串口日志](work/qemu-kernel-debug/serial.log)记录启动和外设检查。

## 8. make clean 后如何恢复

### 旧构建目录为什么会失效

U-Boot 的 `O=` 输出是与源码位置、编译器和宿主机绑定的构建目录。新生成的输出中可以看到绝对路径的 `source` 符号链接、转发用的 `Makefile`，以及 `.cmd` 文件中的编译命令和头文件依赖。移动 SDK 或复用另一份 checkout 的输出时，这些路径仍指向构建时的位置。此前 Make 报错的头文件在 `/home/k/nuclei-linux-sdk/u-boot/include/common.h`，当前源码则位于 `/home/k/SOC_SDK/nuclei-linux-sdk/u-boot/`。重新生成输出目录即可刷新这些记录。

另一个问题独立于路径。旧 Buildroot 的宿主机编译器包装器和旧 `mkimage` 需要 `GLIBC_2.38`，当前 Ubuntu 22.04 的 glibc 是 2.35。重建时，板级固件和内核直接使用 `Nuclie_linux_toolchain/gcc` 中已验证可运行的交叉编译器。Buildroot 在当前宿主机重新编译自己的包装器和主机工具。

本机重建的 `host/bin/riscv64-unknown-linux-gnu-gcc` 包装器已能运行并报告 GCC 14.2.1，`readelf --version-info` 显示它引用的最高 glibc 符号版本为 `GLIBC_2.34`。

### 本次清理范围

在 SDK 根目录用默认 `SOC=evalsoc` 运行 `make clean` 会先清理 Freeloader，然后删除整个 `work/evalsoc/`。`make distclean` 的范围是整个 `work/`，包括放在同一目录下的独立调试产物。[Makefile 清理目标](Makefile#L505)

| 内容 | 清理后的状态与处理 |
| --- | --- |
| `work/evalsoc/` 下的 `freeloader/`、`opensbi/`、`u-boot/` 和板级 DTB | 默认输出已删除。运行下方 `freeloader` 目标，从源码重建固件链和 DTB |
| `work/evalsoc/linux/` | 默认内核产物已删除。现有 `work/qemu-kernel-debug/linux/vmlinux` 和 `Image` 可配合同批 SD 镜像使用。恢复一套完整输出时由 SDK 重编 |
| `work/evalsoc/buildroot_initramfs/` 和 `buildroot_initramfs_sysroot/` | 默认 `rootfs.tar`、宿主机工具、编译器包装器和解包目录已删除。新的 `rootfs.tar` 由 Buildroot 从源码重建 |
| `work/evalsoc/boot/`、`boot.zip`、`disk.img`、initramfs | 默认启动镜像已删除。独立调试 SD 镜像还在。生成全新镜像时，按 `rootfs.tar → initramfs → bootimages → gendisk` 顺序处理 |
| `work/qemu-kernel-debug/`、`work/uboot-rebuild/`、`work/qemu-env.sh` | 本次清理后仍可用 |
| `buildroot/dl/`、子模块源码、`conf/evalsoc/`、SDK 工具包和用户目录依赖 | 本次清理后仍可用。Buildroot 可以继续使用下载缓存。DWARF 4 和 GDB 脚本选项已写入源码区的 defconfig，新内核会继承这些设置 |

### 恢复现有调试镜像的启动

在 SDK 根目录执行第 2 节的环境设置，然后运行以下命令。`-o` 让 SDK 直接使用已存在的独立 GCC，避免 `freeloader` 目标经由编译器依赖先触发完整 Buildroot 重建。这个目标会自动生成板级 DTB、U-Boot、OpenSBI 和 Freeloader。

```bash
recovery="$sdk/work/qemu-post-clean"
board="$recovery/evalsoc"
tc="$sdk/Nuclie_linux_toolchain/gcc"
sdk_build=(
  "wrkdir_root=$recovery" "RISCV=$tc"
  -o "$tc/bin/riscv64-unknown-linux-gnu-gcc"
  SOC=evalsoc CORE=ux900fd BOOT_MODE=sd
)
mkdir -p "$recovery"
make -j8 "${sdk_build[@]}" freeloader 2>&1 | tee "$recovery/build-firmware.log"
```

同一组 `sdk_build` 参数也可用于单独执行 `make -j8 "${sdk_build[@]}" uboot` 或 `make -j8 "${sdk_build[@]}" opensbi`。需要让 QEMU 使用改过的固件时，再执行 `freeloader` 把新二进制嵌入 ELF。

本次用新 Freeloader 搭配保留下来的调试 SD 镜像，实测命中两个 GDB 源码断点并登录 `root`。直接运行第 7 节即可使用这组产物。也可以通过原启动脚本指定现有镜像与新固件：

```bash
source work/qemu-env.sh
disk="$PWD/work/qemu-kernel-debug/disk.img"
bios="$PWD/work/qemu-post-clean/evalsoc/freeloader/freeloader.elf"
./qemu_run.sh "qemu_disk=$disk" "freeloader_elf=$bios" -o "$disk" -o "$bios"
```

[固件构建日志](work/qemu-post-clean/build-firmware.log) · [恢复启动串口日志](work/qemu-post-clean/serial.log) · [恢复启动 GDB 日志](work/qemu-post-clean/gdb.log)

### 重新构建 RootFS、内核和 SD 镜像

使用前一节的 `sdk`、`board`、`host_tools`、`recovery` 和 `sdk_build`。先在干净的 Buildroot 输出路径生成 `rootfs.tar`。这里将宿主工具搜索路径限定在用户工具目录和系统目录，避免将 Conda 的二进制或固件编译阶段的头文件搜索路径带入 Buildroot。现有 `buildroot/dl` 继续作为下载缓存。

```bash
br="$board/buildroot_initramfs"
mkdir -p "$br"
if [ ! -f "$br/.config" ]; then
  cp conf/evalsoc/buildroot_initramfs_rv64imafdc_config "$br/.config"
fi
(
  export PATH="$host_tools/bin:/usr/bin:/bin"
  export LD_LIBRARY_PATH="$host_tools/lib/x86_64-linux-gnu"
  unset CPATH LIBRARY_PATH M4 BISON_PKGDATADIR CROSS_COMPILE
  make -C buildroot O="$br" BR2_DL_DIR="$sdk/buildroot/dl" olddefconfig
  make -C buildroot O="$br" BR2_DL_DIR="$sdk/buildroot/dl" dependencies
  make -C buildroot O="$br" BR2_DL_DIR="$sdk/buildroot/dl"
) 2>&1 | tee "$recovery/build-rootfs.log"
test -s "$br/images/rootfs.tar"
```

完成后用 SDK 的 `gendisk` 目标构建内核、展开并打包 initramfs、封装启动文件和生成 SD 镜像，再生成 GDB helper：

```bash
make -j8 "${sdk_build[@]}" LOCALVERSION=-qemu-debug DISK_SIZE=128 gendisk
make -C linux O="$board/linux" ARCH=riscv LOCALVERSION=-qemu-debug \
  CROSS_COMPILE="$tc/bin/riscv64-unknown-linux-gnu-" scripts_gdb
test -s "$board/disk.img"
test -s "$board/linux/vmlinux"
mdir -i "$board/disk.img" ::
```

启动整套新输出时，在第 7 节把 SD 镜像路径换成 `work/qemu-post-clean/evalsoc/disk.img`，在第 6 节把 `vmlinux` 与 `vmlinux-gdb.py` 均换到 `work/qemu-post-clean/evalsoc/linux/`。若需要使用 SDK 默认输出路径，将前一节的 `recovery` 设为 `"$sdk/work"` 并使用同一组步骤，生成后的默认目录就是 `work/evalsoc/`。
