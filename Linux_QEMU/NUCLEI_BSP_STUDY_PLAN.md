# Nuclei Linux BSP 入门学习路径（QEMU 版）

> 面向对象：会写 C、用过 Linux 命令行、**没做过 BSP** 的开发者。
> 目标：搞清这套 SDK 的 **配置体系 → 构建产物 → 五级启动链 → QEMU 调试**，
> 最终能自己定位"某个硬件为什么没起来"这类问题。
>
> 配套文档：`QEMU_GUEST_GUIDE.md`（guest 里能用什么/传文件/持久化）、`qemu_probe.sh`（自动盘点）。
> 本文所有**地址、断点、串口输出**都是在当前仓库上实测得到的，不是抄的。

**目录**

| 章节 | 内容 | 建议用时 |
| --- | --- | --- |
| §0 | 开始之前（耗时/心理预期/自检） | 10 分钟 |
| §1 | 构建系统：变量传导链 + 源码↔产物对照 | 1~2 小时 |
| §2 | 五级启动链 + 实测地址表 | 2~3 小时 |
| §3 | QEMU + gdb 调试（含实测断点阶梯） | 1~2 小时 |
| §4 | 9 个动手实验（Lab 1~9） | 分 3~4 天 |
| §5 | 排障方法论（三层定位法） | 1 小时 |
| §6 | 六周计划 + 出师验收清单 | — |
| 附录 | 命令速查 / FAQ / 自测题 | 随时查 |

**三十秒速览**（记不住别的，先记这五条）

1. `conf/evalsoc/` 放**配置**，`work/evalsoc/` 放**产物**，源码在仓库根的 `linux/`、`u-boot/`、`opensbi/`、`freeloader/`、`buildroot/`。
2. `freeloader.elf` 是一个**自带货物的搬运工**：它把 OpenSBI、U-Boot、DTB 用 `.incbin` 链接进自己（不是去 flash 别的分区读），QEMU 只加载这一个 `-bios` 文件 → 改 U-Boot/OpenSBI 后必须 `make freeloader`。
3. 启动地址：`0x20000000` freeloader → `0x80000000` OpenSBI → `0x80200000` U-Boot → `0x80400000` Linux（全部实测命中）。
4. 调试：`./qemu_debug.sh`（冻结在复位，gdb :3333）；想调运行中的系统就**不加 `-S`**，再 `target remote :3339` 热附加。
5. 改配置后的标准动作：`make <对应组件>` → `make bootimages` → `make gendisk` → `./qemu_run.sh`。

---

## 0. 开始之前：先明确三件事

### 0.1 这套东西"重"在哪

| 阶段 | 大致耗时 | 说明 |
| --- | --- | --- |
| 全新完整构建（buildroot + 工具链 + 内核 + U-Boot + OpenSBI） | **小时级** | 本仓库已经构建好，`work/evalsoc/` 里产物齐全，**不要** `make clean`/`distclean` |
| 改 rootfs 里的文件 | 1~3 分钟 | `make bootimages`（必要时先删 `work/evalsoc/initramfs.cpio.gz`，见 Lab 3） |
| 改内核代码/配置 | 3~30 分钟 | `make linux` 增量（改 `.config` 会重编较多文件） |
| 改 DT、U-Boot 脚本、OpenSBI | 1~3 分钟 | 只重编对应组件 + `bootimages` |
| **只改 guest 里的用户态程序** | **秒级** | 走 SD 卡 `mcopy`，不重编任何东西（见 `QEMU_GUEST_GUIDE.md` 3.5） |

学习期请遵守：**能用 SD 卡验证的，绝不重编**。这能让你一天做十几个实验而不是三个。

### 0.2 心理预期

- 这是 **TCG 全仿真**，不是真核：启动约 90 秒、SD 读速 ~150 KiB/s，慢是正常的。
- `poweroff` 只 reset SoC，QEMU 不退出（本机 SBI SRST 的行为），退出用 `Ctrl-A X`。
- guest 的根文件系统是 **ramfs**，`/root` 为空、重启全丢；持久化走 SD 卡（`work/evalsoc/disk.img`）。

### 0.3 三条自检命令

```console
$ cd /home/k/nuclei-linux-sdk
$ make help | head -20            # 看当前配置和全部目标
$ ls work/evalsoc/                # 产物目录（freeloader/ linux/ u-boot/ opensbi/ boot/ disk.img）
$ ./qemu_probe.sh                 # 约 2 分钟，自动登录把系统盘点一遍 → /tmp/qemu_probe.log.clean
```

`make help` 第一行会告诉你当前生效的配置，例如：

```
Current build configuration: SOC=evalsoc CORE=ux900fd BOOT_MODE=sd RISCV_ARCH=rv64imafdc RISCV_ABI=lp64d
```

**这行是后面一切路径的源头**：`SOC` 决定 `conf/evalsoc/` 和 `work/evalsoc/`，`CORE` 决定 ISA/ABI 和文件名后缀。

---

## 1. 第一课：读懂构建系统的"变量传导链"

BSP SDK 的第一道坎不是代码，是**"我改了 A，为什么产物是 B"**。这个 Makefile 的传导链只有 4 层：

```
SOC / CORE / BOOT_MODE            （Makefile:4-22，可命令行覆盖）
        │
        ├─ Makefile.core           CORE → ISA(rv64imafdc) + ABI(lp64d)   （Makefile:25-43）
        │
        ├─ confdir = conf/$(SOC)   所有**配置**都在这
        └─ wrkdir  = work/$(SOC)   所有**产物**都在这
                │
                ├─ conf/$(SOC)/build.mk        SoC 级常量：FW_TEXT_START/UIMAGE_AE_CMD/QEMU 参数
                ├─ conf/$(SOC)/freeloader.mk   裸机 loader 的 DDR/flash/cache 参数
                ├─ conf/$(SOC)/nuclei_$(ISA).dts
                ├─ conf/$(SOC)/linux_$(ISA)_defconfig
                ├─ conf/$(SOC)/uboot_$(ISA)_$(BOOT_MODE)_config
                ├─ conf/$(SOC)/buildroot_initramfs_$(ISA)_config
                └─ conf/$(SOC)/opensbi/*.c      OpenSBI 平台代码（会被拷进 opensbi/platform/generic/nuclei/）
```

### 1.1 关键变量一览（都在 `Makefile` 里，行号可直接跳）

| 变量 | 默认值 | 含义 | 位置 |
| --- | --- | --- | --- |
| `SOC` | `evalsoc` | 选 `conf/` 和 `work/` 下的子目录 | `Makefile:4` |
| `CORE` | `ux900fd` | 核型号 → ISA/ABI（ux900fd = rv64imafdc/lp64d） | `Makefile:10`、`Makefile.core` |
| `ARCH_EXT` | 空 | 附加扩展，如 `v`（向量构建） | `Makefile:13` |
| `BOOT_MODE` | `sd` | `sd`=freeloader+U-Boot 在 flash、内核在 SD；`flash`=全部塞 flash | `Makefile:19` |
| `DISK_SIZE` | `1024` | `disk.img` 大小（MB） | `Makefile:22` |
| `RISCV` | `work/$(SOC)/buildroot_initramfs/host` | 交叉工具链根 | `Makefile:64` |
| `CROSS_COMPILE` | `$(RISCV)/bin/riscv64-unknown-linux-gnu-` | 所有组件统一用它 | `Makefile:150-151` |

### 1.2 源码树 ↔ 构建产物对照表（**最重要的一张表**）

| 组件 | 源码 | 配置（改这里） | 构建目录 | 关键产物 |
| --- | --- | --- | --- | --- |
| freeloader（裸机一级 loader） | `freeloader/`（`freeloader.S` 为主） | `conf/evalsoc/freeloader.mk` | `work/evalsoc/freeloader/` | `freeloader.elf`（~700 KB，**内嵌 OpenSBI+U-Boot+DTB**） |
| OpenSBI（M 模式固件） | `opensbi/`（平台代码 `opensbi/platform/generic/nuclei/evalsoc.c`） | `conf/evalsoc/opensbi/evalsoc.c` | `work/evalsoc/opensbi/` | `platform/generic/firmware/fw_jump.elf/.bin` |
| U-Boot | `u-boot/`（串口驱动 `u-boot/drivers/serial/serial_nuclei.c`） | `conf/evalsoc/uboot_rv64imafdc_sd_config` | `work/evalsoc/u-boot/` | `u-boot.bin`、带符号的 `u-boot` |
| Linux | `linux/` | `conf/evalsoc/linux_rv64imafdc_defconfig` | `work/evalsoc/linux/` | `vmlinux`（带符号）、`arch/riscv/boot/Image` |
| Buildroot rootfs | `buildroot/` | `conf/evalsoc/buildroot_initramfs_rv64imafdc_config` | `work/evalsoc/buildroot_initramfs/` | `images/rootfs.tar` → `work/evalsoc/buildroot_initramfs_sysroot/` |
| 设备树 | `conf/evalsoc/nuclei_rv64imafdc.dts` | 同上（`-D` 注入频率） | `work/evalsoc/` | `nuclei_rv64imafdc.dts.preprocessed`、`.dtb`、`boot/kernel.dtb` |
| 引导镜像 | `conf/evalsoc/uboot.cmd`（U-Boot 脚本源） | 同左 | `work/evalsoc/boot/` | `boot.scr`、`uImage.lz4`、`uInitrd.lz4` |
| SD 卡 | — | `DISK_SIZE` | `work/evalsoc/` | `disk.img`（FAT32，就是 guest 的 `/dev/mmcblk0p1`，见 §1.3.1） |

⚠️ **两个"陷阱"必须先记住**：

1. `work/evalsoc/linux/` 只是**构建目录**（里面有 `.config`、`.o`），**源码在仓库根的 `linux/`**。改驱动改源码树，不是改 `work/`。
2. `linux-menuconfig` / `uboot-menuconfig` 会**把配置回写到 `conf/$(SOC)/`**（`Makefile:316-323`、`404-412`），
   也就是说 `conf/` 里的 `*_defconfig` 才是"事实来源"，`work/*/.config` 只是副本。

### 1.3 依赖图：谁是谁的上游

```
conf/evalsoc/freeloader.mk ─┐
work/evalsoc/u-boot/u-boot.bin ─┤
work/evalsoc/opensbi/.../fw_jump.bin ─┼──► freeloader.elf ──► QEMU -bios
work/evalsoc/nuclei_rv64imafdc.dtb ─┘         （内嵌上面三个，见 linker.lds 的 .sbipayload/.ubootpayload/.fdtpayload）

work/evalsoc/linux/.../Image ──lz4+mkimage──► boot/uImage.lz4 ─┐
work/evalsoc/initramfs.cpio.gz ──lz4+mkimage► boot/uInitrd.lz4 ├─► boot.zip ──mformat/mcopy──► disk.img ──► QEMU -drive if=sd
work/evalsoc/nuclei_rv64imafdc.dtb ─────────► boot/kernel.dtb  ┤
conf/evalsoc/uboot.cmd ──mkimage -T script─► boot/boot.scr ────┘
```

由此得到两条极重要的推论：

- **改了 U-Boot 或 OpenSBI，必须重做 freeloader**（它们的二进制被嵌进 `freeloader.elf` 了）：
  `make uboot freeloader bootimages`。
- **改了内核/rootfs，不需要动 freeloader**，`make bootimages && make gendisk`（或直接 `./qemu_run.sh`）就能让新镜像进 SD 卡。

### 1.3.1 `disk.img` 到底是谁生成的？（**不是** `bootimages`）

`bootimages` 只负责到 `boot.zip` 为止；`disk.img` 是另一条规则（`Makefile:552-556`），
由 `make gendisk` 或 `make run_qemu` 触发（`run_qemu: $(qemu_disk) $(freeloader_elf)`，`Makefile:558`）：

```make
$(qemu_disk): $(boot_zip)
	cd $(boot_wrkdir) && dd if=/dev/zero of=$(qemu_disk) bs=$(DISK_SIZE)M count=1
	echo "Please make sure mformat version is >= 4.0.24, current version $(shell mformat --version)"
	cd $(boot_wrkdir) && mformat -F -h 64 -s 32 -t $$(($(DISK_SIZE)-1)) :: -i $(qemu_disk) || rm -f $(qemu_disk)
	cd $(boot_wrkdir) && mcopy -i $(qemu_disk) boot.scr kernel.dtb uImage.lz4 uInitrd.lz4 :: || rm -f $(qemu_disk)
```

实测这个镜像长这样（`fdisk -l` / `file` / `mdir`）：

| 属性 | 实测值 |
| --- | --- |
| 文件大小 | 1,073,741,824 B = **1024 MiB**（`DISK_SIZE ?= 1024`，`Makefile:22`，必须 ≥64） |
| 分区表 | DOS/MBR，1 个分区，type `0x0c`（W95 FAT32 LBA），LBA 起始 **0**、2,095,104 扇区 = 1023 MiB |
| 文件系统 | **FAT32**（`file` → `FAT (32 bit)`，8 sectors/cluster，2044 sectors/FAT，无卷标） |
| guest 视角 | `/dev/mmcblk0` + `/dev/mmcblk0p1`（挂载点用 `p1`） |
| 初始内容 | `boot.scr`(725 B)、`kernel.dtb`(7,768 B)、`uImage.lz4`(4,170,777 B)、`uInitrd.lz4`(8,159,528 B) |

三个容易误解的点：

1. **内容不是从 `boot.zip` 解出来的**：`mcopy` 直接读 `work/evalsoc/boot/` 里那四个文件；`boot.zip` 只是这条规则的**依赖/时间戳**，
   顺便也是你拷到**真 SD 卡**上的东西（`unzip boot.zip` 到 FAT 分区即可，`Makefile:371` 的提示就是这么说的）。
2. **纯时间戳驱动**：`disk.img` 只在**比 `boot.zip` 旧**时重建。所以 `make bootimages` 之后第一次 `./qemu_run.sh` 会**重新 dd + mformat**，
   guest 里写进 `/mnt` 的文件（比如 `::persist.txt`）**全部消失**——这就是 §4.0 警告的机制。
3. **`|| rm -f` 兜底**：`mformat` 或 `mcopy` 任何一步失败，`disk.img` 会被**删掉**。最常见原因是 mtools < 4.0.24 或不在 PATH
   （所以用 `./qemu_run.sh`，它会把 `~/.local/mtools/usr/bin` 加进 PATH）。

想"只更新内容、不丢 guest 文件"：确认没有 QEMU 在跑之后，直接改镜像而不重格式化：

```bash
mcopy -i work/evalsoc/disk.img work/evalsoc/boot/uImage.lz4 ::   # mcopy 会刷新 mtime
```

> 反过来，如果你**故意**想让下次启动用全新 SD：`rm work/evalsoc/disk.img` 或 `make gendisk`（两者等价于"格式化 SD 卡"）。
> 别在别人的 QEMU 还开着 `disk.img` 时这么做——QEMU 持有旧 inode，你的新文件进不去，guest 的写入也会丢。

> ⚠️ **实测补充：`make bootimages` 通常不是"零成本"操作。** 因为 `gen-dts` 声明成了 `.PHONY`（`Makefile:316`、`322`），
> 预处理的 dts 每次都被重写 → `nuclei_rv64imafdc.dtb` 每次重新 `dtc` → U-Boot 的 `EXT_DTB` 变新 → **U-Boot 被重链**。
> 实测在什么都没改的情况下跑一次 `make uboot` 用了 6.5 s，且 `u-boot.bin` 的 md5 变了——它的版本串里带构建时间
> （`strings u-boot.bin | grep 'U-Boot 2024'` → `U-Boot 2024.01-00010-g0c7ce6ae63 (Oct 19 2026 - 14:02:02 +0800)`）。
> 所以：改完 U-Boot 用 `make bootimages` 就已经够（`u-boot.bin` 更新后，`make run_qemu` 会因依赖关系自动补 `make freeloader`，实测 8.9 s），
> 但别指望这些 target 瞬间返回。

---

## 2. 第二课：五级启动链（逐级拆，每级都有"证据"）

### 2.0 全景

```
QEMU 上电
  │
  ├─ L0  QEMU 机器自带的 boot ROM：PC = 0x1004（实测），按 `download=flashxip` 跳到 flash
  │
  ├─ L1  freeloader（M 模式，链接在 flash 0x20000000，XIP 执行）
  │       · 配 cache / L2 / 预取 / MCACHE / MTLB / MMISC
  │       · 唤起其它 hart（ENABLE_SMP=1）
  │       · 把自己身上带着的（`.incbin` 内嵌的）OpenSBI / U-Boot / DTB 拷到 DDR（证明见 §2.1.1）
  │       · 无任何串口打印（第一段"静默期"就是它）
  │
  ├─ L2  OpenSBI fw_jump（M 模式，DDR 0x80000000）→ 打印 "OpenSBI v1.3"
  │       · 初始化 PMP/PLIC/定时器，提供 SBI 调用，然后跳 S 模式
  │
  ├─ L3  U-Boot（S 模式，DDR 0x80200000）→ 打印 "U-Boot 2024.01-..."
  │       · distro_bootcmd → 从 SD 读 boot.scr → 执行 conf/evalsoc/uboot.cmd
  │       · fatload uImage.lz4 / uInitrd.lz4 / kernel.dtb → bootm
  │
  ├─ L4  Linux（S 模式，入口 0x80400000）→ 打印 "Linux version 6.6.129+"
  │       · 解压 + 重定位，页表打开后虚拟地址基址 0xffffffff80000000
  │       · rootfs = bootm 传进来的 initrd（uInitrd.lz4）→ 解成 ramfs
  │
  └─ L5  /init（busybox）→ /etc/inittab → syslogd/klogd/mdev/haveged/crond → getty → login
```

### 2.1 实测地址表（**这张表可以直接拿去下断点**）

| 阶段 | 执行地址 | 证据来源 | 说明 |
| --- | --- | --- | --- |
| boot ROM | **0x1004** | `qemu_debug.sh` + gdb `printf "RESET PC"` 实测 | QEMU 机器复位向量，不属于你的代码 |
| freeloader `_start` | **0x20000000** | `nm freeloader.elf` → `20000000 T _start` | 链接在 `FLASH_BASE`（`conf/evalsoc/freeloader.mk:2`），XIP |
| OpenSBI 入口 | **0x80000000** | gdb `break *0x80000000` → **实测命中** | `FW_TEXT_START`（`conf/evalsoc/build.mk:1`），也是 `DDR_BASE` |
| U-Boot `_start` | **0x80200000** | gdb `break *0x80200000` → **实测命中**；`nm u-boot` 同值 | `DDR_BASE + 0x200000`（`freeloader.S:16-18`） |
| Linux 入口 | **0x80400000** | gdb `break *0x80400000` → **实测命中** | uImage 头里的 `-a/-e`（`conf/evalsoc/build.mk:2`） |
| Linux 运行时（虚拟） | **0xffffffff80000000** 起 | 热附加 gdb：`arch_cpu_idle` at `0xffffffff800034d4` | 页表打开后 PC 变成虚拟地址 |

> 📌 **这张表里 0x20000000 那一行的"分量"**：它不只是 freeloader 的入口，还是整份"OpenSBI + U-Boot + DTB"的存放地址。
> 换句话说 freeloader 镜像本身就是仓库，下一节 §2.1.1 用 `readelf`/`cmp` 给出证明。

> 📌 **一个容易踩的误解**：`Image` 头里有 `text_offset = 0x200000`，有人据此认为内核跑在 `0x80400000 + 0x200000 = 0x82400000`。
> 实测**不对**：U-Boot 的 `bootm` 按 uImage 头里的 `-e`（0x80400000）跳转；我专门在 0x82400000 下过断点，**永不命中**，
> 而 0x80400000 命中后串口立刻开始打印内核日志。**记表里的地址，不要用 text_offset 推导。**

### 2.1.1 「它只是个搬运工」和「它内嵌了三个镜像」矛盾吗？

不矛盾——**角色是搬运工，行李里装的却是全部货物**。这不是看法问题，`readelf`/`cmp` 就能定案：

| 事实 | 怎么验证（仓库内实测） |
| --- | --- |
| freeloader 自己的代码只有 **7,360 字节** | `nm freeloader.elf` → `_start=0x20000000`、`sbi=0x20001cc0`，差值 `0x1cc0` |
| OpenSBI 段 **270,120 B**，与 `opensbi.bin` **逐字节相同** | `_end_sbi-sbi = 0x43be8-0x1cc0`；`dd` 切出来 `cmp -s` → IDENTICAL |
| U-Boot 段 **429,696 B**，与 `u-boot.bin` **逐字节相同** | `_end_uboot-uboot = 0xaca68-0x43be8`；`cmp` → IDENTICAL |
| DTB 段 **7,768 B**，与 `fdt.dtb` **逐字节相同** | `_end_fdt-fdt = 0xae8c0-0xaca68`；`cmp` → IDENTICAL |
| 整个 `.text` = **714,944 B** = `freeloader.bin` 文件大小 | `readelf -S`；`ls -l`（7360 + 707584 = 714944，一分不多） |
| 主机只把**这一个** ELF 交给 QEMU | `Makefile:561` → `-bios $(freeloader_elf)`；板子上同理 `make upload_freeloader` 烧这一份 |

对应源码只有三句话（`freeloader.S:537-553`）：

```asm
.section .sbipayload,"a"
.global sbi
sbi:  .incbin "opensbi.bin"     /* 构建时把文件内容原样拼进来 */

.section .ubootpayload,"a"
uboot: .incbin "u-boot.bin"

.section .fdtpayload,"a"
fdt:   .incbin "fdt.dtb"
```

而"搬运"发生在 `_copy_image`（`freeloader.S:306-331`）——注意**源地址就是上面这些符号**，不是什么 flash 分区号：

```asm
li  t0, OPENSBI_START_BASE   /* 目的: DDR 0x80000000 */
lla t1, sbi                  /* 源:   自己体内 0x20001cc0（XIP 读 flash） */
lla t2, _end_sbi
li  t3, COPY_START_BASE      /* 拷贝函数先被搬到 DDR，避免边拷边取指 */
jalr ra, 0(t3)               /* _copy_data(dst, src, end) 逐 8 字节搬 */
```

于是两种说法统一成一句：**freeloader = 一个 7 KB 的搬运程序 + 707 KB 的行李，链接成 698 KB 的单一 flash 镜像**。

由此得到三条必须记住的推论：

1. **"改 U-Boot 却不重链 freeloader" = 什么都没改**：flash 里仍是旧字节（Lab 6 的验收点）。
2. **flash 上没有"OpenSBI 分区/ U-Boot 分区"**，只有一个从 `0x20000000` 开始的 freeloader 镜像；你没法单独更新其中一段（除非自己改 linker 布局）。
3. 只有在 **`BOOT_MODE=flash`** 时，`freeloader.S:611-623` 才会额外把 `kernel.bin`、`initrd.bin` 也 `.incbin` 进来（那时它连内核一起背）；
   本仓库是 `BOOT_MODE=sd`，**内核和 initrd 不在 freeloader 里**，由 U-Boot 从 SD 卡读——这正是"内嵌三个"与"搬运工"容易混淆的地方。



### 2.2 运行时内存布局（谁把什么放在哪）

| 物理地址 | 内容 | 谁放的 | 出处 |
| --- | --- | --- | --- |
| `0x80000000` | OpenSBI `fw_jump`（最大 1 MB） | freeloader | `freeloader.S:12` |
| `0x80200000` | U-Boot（rv64；rv32 为 +0x400000） | freeloader | `freeloader.S:14-18` |
| `0x80400000` | Linux 内核（`bootm` 的 load/entry） | U-Boot | `build.mk:2` |
| `0x80101000` | boot flag / SMP flag / reboot 计数 | freeloader | `freeloader.S:26-29` |
| `0x88000000` | 设备树 `kernel.dtb` | U-Boot | `uboot.cmd:13` |
| `0x88300000` | initramfs `uInitrd.lz4` | U-Boot | `uboot.cmd:10` |
| `0x8E000000` | AMP 固件区（8 核 × 4 MB） | freeloader | `freeloader.mk:12-14` |
| `0x80000000 ~ 0xFE000000` | 内核可用内存（`-m 2G` 减 32 MB） | DT | `dts:169-171`（`reg = <0x0 0x80000000 0x0 0x7E000000>`） |

### 2.3 每级的源码与配置入口

| 级 | 源码 | 配置 | 单独重建 | 验证它生效 |
| --- | --- | --- | --- | --- |
| L1 freeloader | `freeloader/freeloader.S`、`linker.lds` | `conf/evalsoc/freeloader.mk` | `make freeloader` | `nm work/evalsoc/freeloader/freeloader.elf \| grep -w _start` |
| L2 OpenSBI | `opensbi/`，平台代码 `opensbi/platform/generic/nuclei/evalsoc.c`（源：`conf/evalsoc/opensbi/evalsoc.c`） | 同上 + `build.mk` 的 `FW_TEXT_START` | `make opensbi freeloader` | 串口首行 `OpenSBI v1.3` |
| L3 U-Boot | `u-boot/` | `conf/evalsoc/uboot_rv64imafdc_sd_config`、`conf/evalsoc/uboot.cmd` | `make uboot freeloader bootimages` | 串口 `U-Boot 2024.01-...`；改 `uboot.cmd` 后看新的 `echo` |
| L4 Linux | `linux/` | `conf/evalsoc/linux_rv64imafdc_defconfig` | `make bootimages` | `cat /proc/version`、`dmesg \| head` |
| L4 rootfs | `buildroot/` | `conf/evalsoc/buildroot_initramfs_rv64imafdc_config` | `make buildroot_initramfs_sysroot bootimages` | guest 里 `ls /`、`cat /etc/os-release` |
| DT | `conf/evalsoc/nuclei_rv64imafdc.dts` | `TIMER_HZ/CPU_HZ/PERIPH_HZ`（`build.mk:17-19`） | `make bootimages` | `cat /proc/device-tree/model` |

### 2.4 阅读顺序建议（按这个顺序读，不会迷路）

1. `conf/evalsoc/uboot.cmd`（18 行）——**整条链最清晰的说明书**：三个镜像、load 地址、`bootm`。
2. `freeloader/freeloader.S:11-31`（布局宏）+ `_start`（cache/SMP/拷贝/跳转）。
3. `conf/evalsoc/nuclei_rv64imafdc.dts`：`chosen`（cmdline）、`memory@80000000`、`soc` 下的 `qspi0/qspi2/xec0`，以及根节点的 `sysrst@18030ff0`。
4. `conf/evalsoc/linux_rv64imafdc_defconfig`：哪些驱动 `=y`（`SPI_NUCLEI`、`MMC_SPI`、`MTD_SPI_NOR`、`NUCLEI_XEC`）。
5. `linux/drivers/spi/spi-nuclei.c`——**最容易读懂的 Nuclei 私有驱动**（~500 行，probe/transfer 结构清晰）。
6. `opensbi/lib/sbi/sbi_init.c:49`（banner）；M→S 切换看 `sbi_hart_switch_mode()`。
7. U-Boot：`u-boot/drivers/serial/serial_nuclei.c`（本平台无专用 board 目录，走 generic DT）。

> 想确认"某个文件是谁写的"：`git log --follow --oneline <file>`；或 `git log --format='%an' -- <file> | sort -u`。


---

## 3. 第三课：在 QEMU 上调试（全部实测）

### 3.1 两个脚本的分工

| 脚本 | 用途 | 特点 |
| --- | --- | --- |
| `./qemu_run.sh` | 交互式使用 | 直接 `make run_qemu`，登录后随便敲 |
| `./qemu_debug.sh` | 从复位向量开始调试 | QEMU 带 `-gdb tcp::3333 -S`（**冻结在复位**），并在 `work/evalsoc/debug_qemu.gdb` 生成好 gdb 脚本 |
| `./qemu_probe.sh` | 非交互批量取证 | 自动登录跑命令清单，适合"改完配置后批量验证" |

### 3.2 第一次连上调试器

```console
# 终端 1
$ ./qemu_debug.sh
...
SOC=evalsoc CORE=ux900fd SMP=8  ->  paused at reset vector, GDB stub on port 3333
  LD_LIBRARY_PATH=... <gdb> -q -x /home/k/nuclei-linux-sdk/work/evalsoc/debug_qemu.gdb
```

```console
# 终端 2：直接用它打印的命令
$ LD_LIBRARY_PATH=$HOME/.local/lib5:$HOME/.local/ncurses5/lib/x86_64-linux-gnu \
  work/evalsoc/buildroot_initramfs/host/bin/riscv64-unknown-linux-gnu-gdb \
  -q -x work/evalsoc/debug_qemu.gdb
(gdb) info registers pc
pc             0x1004   0x1004
(gdb) info threads                 # 8 个 hart = 8 个 thread
(gdb) x/4i $pc
```

**实测结果**：复位时 `pc = 0x1004`（QEMU 机器 boot ROM），此时**还没有**任何我们的代码在跑。

### 3.3 实测的"断点阶梯"

```gdb
(gdb) break *0x80000000        # OpenSBI 入口
(gdb) continue
Thread 8 hit Breakpoint 1, 0x0000000080000000 in ?? ()
(gdb) x/4i $pc
=> 0x80000000:  add   s0,a0,zero      # a0 = hartid（OpenSBI _start 的现场保护）
   0x80000004:  add   s1,a1,zero      # a1 = fdt 地址
   0x80000008:  add   s2,a2,zero
   0x8000000c:  jal   0x80000578

(gdb) break *0x80200000        # U-Boot 入口
(gdb) continue
Thread 2 hit Breakpoint 2, 0x0000000080200000 in ?? ()

(gdb) break *0x80400000        # Linux 入口（uImage -e）
(gdb) continue
Thread 2 hit Breakpoint 3, 0x0000000080400000 in ?? ()
```

三处断点**全部实测命中**，这就是理解启动链最直观的方式：每命中一次，串口上恰好前进一级。

### 3.4 热附加（不重启，直接看正在跑的系统）

`qemu_debug.sh` 是"从复位开始"。更多时候你想看**已经在跑**的系统：

```console
# 终端 1：正常启动，但加上 gdb 端口（不加 -S，就是不停机）
$ QEMU_OPENOCD/nuclei-qemu-2025.10-linux-x64/qemu/bin/qemu-system-riscv64 \
    -M nuclei_evalsoc,download=flashxip -smp 8 -m 2G \
    -cpu nuclei-ux900fd,ext=_svpbmt_zicbom_sstc_sscofpmf_zba_zbb_zbc_zbs_zicond \
    -bios work/evalsoc/freeloader/freeloader.elf -nographic \
    -drive file=work/evalsoc/disk.img,if=sd,format=raw -gdb tcp::3339
```

等它打印 `nucleisys login:` 之后，另开终端：

```gdb
$ LD_LIBRARY_PATH=$HOME/.local/lib5:$HOME/.local/ncurses5/lib/x86_64-linux-gnu \
  work/evalsoc/buildroot_initramfs/host/bin/riscv64-unknown-linux-gnu-gdb \
  -q work/evalsoc/linux/vmlinux
(gdb) target remote :3339
(gdb) info threads
  Id   Target Id                                          Frame
* 1    Thread 2.1 (... harts[0] [halted ])  0xffffffff800034d4 in arch_cpu_idle ()
  2    Thread 2.2 (... harts[1] [halted ])  0xffffffff800034d4 in arch_cpu_idle ()
  ...（8 个 hart 全在 arch_cpu_idle）
(gdb) thread apply all bt 3
#0  0xffffffff800034d4 in arch_cpu_idle ()
#1  0xffffffff804b1872 in default_idle_call ()
```

再试着在**运行中的内核**里下断点（不是复位时）：

```gdb
(gdb) break default_idle_call
Breakpoint 1 at 0xffffffff804b185a
(gdb) continue
Thread 1 hit Breakpoint 1, 0xffffffff804b185a in default_idle_call ()
(gdb) bt
#0  default_idle_call ()
#1  do_idle ()
#2  cpu_startup_entry ()
```

**上面这些输出是实测的**，它顺便证明了三件事：
1. gdb 能按**虚拟地址**读写内存（符号 `vmlinux` 直接可用；0xffffffff804b185a = `default_idle_call`）；
2. 8 个 hart 都在 idle 循环里；
3. **运行中**（MMU 已开）按函数名下断点是可行的——偶发问题就靠这个"暂停世界"看现场。

### 3.5 常见坑（都踩过）

| 现象 | 原因 | 解决 |
| --- | --- | --- |
| `gdb: error while loading shared libraries: libncursesw.so.5` | 现代 Ubuntu 不带 ncurses5，Buildroot 的 gdb 需要它 | 用 `qemu_debug.sh` 自动加的 `LD_LIBRARY_PATH=$HOME/.local/lib5:...`；或 `apt install libncurses5` |
| gdb 连不上 `:3333` | QEMU 没起来 / 端口被别的 QEMU 占 / 忘了 `target remote` | `ss -ltnp \| grep 3333`；QEMU 一个端口只能一个客户端 |
| 停在 `0x1004` 就以为卡死 | 那是 boot ROM，`continue` 才会到 freeloader | `c` |
| 想 `break start_kernel` 但一直不命中 | 你在**复位时**下的断点：那时 MMU 没开，虚拟地址 0xffffffff... 不可写 | 用 3.3 的物理地址断点；或热附加后再按符号下断点（3.4） |
| 断点命中后串口不再输出 | 正常：所有 hart 都被停了 | `continue` / `detach` |
| gdb 里 `kill` 后 QEMU 直接退出 | 正常：gdb 终止了虚拟机 | 想保留就 `detach` |
| 调试时 SD 卡被两个 QEMU 同时打开 | 你同时跑了 `qemu_run.sh` 和调试实例 | 给调试实例加 `-drive ...,snapshot=on` 或复制一份 `disk.img` |

### 3.6 没有源码时怎么读代码

- 反汇编：`riscv64-unknown-linux-gnu-objdump -d work/evalsoc/u-boot/u-boot > /tmp/uboot.dasm`，配合 `x/10i $pc` 对照。
- `freeloader` 自带反汇编产物：`work/evalsoc/freeloader/freeloader.dasm`（`make freeloader` 生成，见 `freeloader/Makefile:177-178`）。
- 符号：`nm <elf> | grep -w _start`；`readelf -h` 看入口地址。
- U-Boot 里可以 `bdinfo`、`printenv`、`md 0x88000000`（看 DT）、`md 0x80400000`（看内核头）。


---

## 4. 第四课：动手实验（按难度排，每做完一个都能验收）

### 4.0 实验前必读的三条命令

```bash
export PATH=$HOME/.local/mtools/usr/bin:$PATH    # mformat/mcopy 不在默认 PATH（见 README 的 mtools 说明）

make bootimages     # 只重打 work/evalsoc/boot/* → boot.zip（不动内核、不动 freeloader）
make gendisk        # 用 boot.zip 重建 disk.img ⚠️ 会清空你在 guest 里存进 SD 的文件
./qemu_run.sh       # 启动（内部会按需 gendisk）
```

**不要乱用 `make preboot`**：它等价于 `prepare` = 删掉 `vmlinux`、`Image`、OpenSBI 固件目录（`Makefile:531-535`），
本意是"从 sim 模式切换回 boot 模式"，会触发内核重新链接 + OpenSBI 重建。改 rootfs 不需要它。

### Lab 1 ｜ 串口/文件系统"手感"（5 分钟，零重编）

目标：确认你可以不重编任何东西就往 guest 里放程序。

```bash
# 交叉编译一个静态程序
work/evalsoc/buildroot_initramfs/host/bin/riscv64-unknown-linux-gnu-gcc \
    -static -o /tmp/hello -x c - <<'EOF'
#include <stdio.h>
int main(void){ printf("hello from sd\n"); return 0; }
EOF
$HOME/.local/mtools/usr/bin/mcopy -i work/evalsoc/disk.img /tmp/hello ::
```

guest 里（确保已 `mount /dev/mmcblk0p1 /mnt`）：`/mnt/hello` → `hello from sd`。
**验收**：看到输出，且 `file /mnt/hello` 显示 `statically linked`。

### Lab 2 ｜ 改内核命令行（10 分钟）

目标：体验"改一处、重打一个镜像"的最短闭环。

1. 改 `conf/evalsoc/nuclei_rv64imafdc.dts:33`：
   ```dts
   bootargs = "earlycon=sbi console=ttyNUC0 loglevel=8";
   ```
2. ```bash
   make bootimages && make gendisk && ./qemu_run.sh
   ```
3. guest 里 `cat /proc/cmdline`。

**验收**：输出里包含 `loglevel=8`；串口启动日志明显变多（debug 级打印）。
**回滚**：`git checkout conf/evalsoc/nuclei_rv64imafdc.dts`。

> 为什么只重打 dtb 就够？`kernel.dtb` 由 `nuclei_rv64imafdc.dts` 经 cpp + dtc 生成（`Makefile:325-338`、`397-398`），
> cmdline 在 DT 的 `chosen/bootargs` 里；U-Boot 把 dtb 原样传给内核（`uboot.cmd:13-18`）。

### Lab 3 ｜ 往 rootfs 里加文件和开机脚本（15 分钟）

目标：掌握这个 SDK 里"改根文件系统"的正规入口。

**入口 A：`conf/evalsoc/preramfs.sh` + `copyfiles.txt`（推荐，可版本化）**

```bash
cd /home/k/nuclei-linux-sdk
mkdir -p conf/evalsoc/lab
echo 'echo "LAB3: copied by preramfs.sh"' > conf/evalsoc/lab/lab3.sh
# 格式：<源文件> <目标目录>（目标是 rootfs 内的相对路径，省略则放 /root）
printf 'lab/lab3.sh root\n' > conf/evalsoc/copyfiles.txt
```

**入口 B：开机脚本**（`Makefile:289` 会把 `conf/evalsoc/S03net` 拷进 `/etc/init.d/`）——
现有的 `conf/evalsoc/S03net` 就是网络启动脚本，`ls -l` 看一眼它为什么第一行必须是 `#!/bin/sh`。

**强制重打 initramfs**（因为 `initramfs.cpio.gz` 的依赖是目录时间戳，删掉最稳）：

```bash
rm -f work/evalsoc/initramfs.cpio.gz work/evalsoc/boot/uInitrd.lz4 work/evalsoc/boot.zip work/evalsoc/disk.img
make bootimages && make gendisk && ./qemu_run.sh
```

**验收**：guest 里 `ls -l /root/lab3.sh`（或 `/lab3.sh`，取决于 dst）存在，`sh /root/lab3.sh` 打印 `LAB3: ...`。
**回滚**：`rm -rf conf/evalsoc/lab conf/evalsoc/copyfiles.txt`。

### Lab 4 ｜ 用设备树"拔掉"一块硬件（10 分钟）

目标：亲手验证 **DT 是硬件的说明书**。

1. `conf/evalsoc/nuclei_rv64imafdc.dts:508` 把 `qspi0` 的 `status = "okay"` 改成 `"disabled"`
   （注意：`qspi0` 是 `spi@10014000`，挂 `jedec,spi-nor` → 就是 `/dev/mtd0` 的 64 MB flash；
   SD 卡在 `qspi2` = `spi@10034000`，**别改错**）。
2. `make bootimages && make gendisk && ./qemu_run.sh`
3. guest 里：
   ```sh
   cat /proc/mtd            # 空（没有 mtd0）
   dmesg | grep -i -E 'spi|mtd'   # 少了 10014000.spi / spi0.0，但没有任何报错
   ls /sys/bus/platform/devices/ | grep 10014000   # 空 → 设备根本没建出来（Lab 5 会不同）
   ls /dev/mmcblk0p1        # 仍然存在 → 说明 SD 走另一个 SPI 控制器
   ```

**验收**：`/proc/mtd` 为空/不存在，`dmesg` 里**不会有任何报错**——`10014000.spi`、`spi0.0`、`spi-nor ... Kbytes` 这些行整体消失（控制台"少了几行"就是证据），而 SD 卡照常可用。
这就是 BSP 排障的第一层：**先怀疑"设备树里有没有这个设备、是不是 disabled"**。
**回滚**：`git checkout conf/evalsoc/nuclei_rv64imafdc.dts` 并重跑第 2 步。

### Lab 5 ｜ 拿掉驱动，看系统怎么"残废"（20~40 分钟）

目标：区分"设备存在但没驱动"和"设备不存在"。

```bash
cp conf/evalsoc/linux_rv64imafdc_defconfig /tmp/defconfig.bak
sed -i 's/^CONFIG_SPI_NUCLEI=y/# CONFIG_SPI_NUCLEI is not set/' conf/evalsoc/linux_rv64imafdc_defconfig
make linux                 # 增量重编（改了 .config 会重编相当一部分，耐心等）
make bootimages && make gendisk && ./qemu_run.sh
```

**预期**：`/dev/mtd0`、`/dev/mmcblk0p1` **同时消失**（两者都在 `spi-nuclei` 控制器上），
`dmesg` 里 `spi-nuclei ...: mapped`、`mmc_spi spi1.0 ...`、`mmcblk0 ...` 这些行**整体消失**——
内核不会打印"SPI 控制器缺失"，**沉默就是证据**（驱动没编进内核，设备树节点根本没人来 probe）。
**验收**：能说清"DT 里有 `nuclei,spi0`（Lab 4 学过）但内核没有 `CONFIG_SPI_NUCLEI`"的后果；
并用一眼区分 Lab 4 与 Lab 5：`ls -l /sys/bus/platform/devices/10014000.spi`
——Lab 4 是**设备不存在**（`No such file`），Lab 5 是**设备存在但没绑定驱动**（有目录、没有 `driver ->` 链接，
且 `ls /sys/bus/platform/drivers/ | grep nuclei` 里没有 `spi-nuclei`）。
**回滚**：`cp /tmp/defconfig.bak conf/evalsoc/linux_rv64imafdc_defconfig && make linux bootimages gendisk`。

### Lab 6 ｜ 给 OpenSBI 加一行打印（15 分钟）

目标：第一次修改 M 模式固件，理解"它被嵌在 freeloader 里"。

1. 改 `opensbi/lib/sbi/sbi_init.c:49` 附近（banner 之后）：
   ```c
   sbi_printf("NUCLEI-LAB: hello from M-mode\n");
   ```
2. ```bash
   make opensbi freeloader bootimages && make gendisk && ./qemu_run.sh
   ```
3. 串口最前面应当出现：
   ```
   OpenSBI v1.3
   NUCLEI-LAB: hello from M-mode
   ```

**验收**：新字符串出现在 `OpenSBI v1.3` 之后、`U-Boot 2024.01` 之前。
**关键认知**：只 `make opensbi` 不 `make freeloader`，**串口不会有任何变化**——因为 `freeloader.elf` 里嵌的是旧 `fw_jump.bin`（`freeloader/Makefile:101-102`）。

### Lab 7 ｜ 改 U-Boot 引导脚本（10 分钟）

目标：理解 `conf/evalsoc/uboot.cmd` →（mkimage）→ `boot.scr` → U-Boot 执行。

1. 在 `conf/evalsoc/uboot.cmd` 的 `echo "Boot images located in ${bootloc}"` 后面加：
   ```
   echo "NUCLEI-LAB: boot.scr is running"
   ```
2. `make bootimages && make gendisk && ./qemu_run.sh`
3. 串口 U-Boot 阶段出现 `NUCLEI-LAB: boot.scr is running`。

**验收**：打印出现在 `Boot images located in .` 之后、`Loading kernel:` 之前。
**思考题**：`boot.scr` 是谁做出来的？答案在 `Makefile:378-379`（`mkimage -T script`）。

### Lab 8 ｜ gdb 断点阶梯 + 热附加（25 分钟）

目标：把 §3.3、§3.4 亲手做一遍，并学会"停住世界看现场"。

1. 跑 §3.3 的阶梯：0x1004 → 0x80000000 → 0x80200000 → 0x80400000。
2. 在 `0x80200000` 停住时，做三件事：
   ```gdb
   (gdb) x/8i $pc
   (gdb) info registers sp gp a0 a1
   (gdb) p/x $pc
   ```
   然后 `riscv64-unknown-linux-gnu-nm work/evalsoc/u-boot/u-boot | sort | head` 对照，找出 `_start` 附近的下一个符号。
3. 做 §3.4 的热附加，`info threads` 应看到 8 个 hart，全部 `arch_cpu_idle`。
4. 加练：热附加后 `break do_trap_load_fault`，回 guest 执行 `devmem 0x1803bff8`（S 模式访问 M 模式 CLINT，PMP 拒绝 → **load access fault, cause=5**）→ gdb 应命中。
   > 别下成 `do_page_fault`：那是页表缺页（cause 13/15）的处理函数；PMP 越权属于 access fault，走 `linux/arch/riscv/kernel/traps.c:182` 的 `do_trap_load_fault()`（详见前置手册 §2.6）。

**验收**：能独立解释"为什么 0x80000000 命中时串口还没打印 OpenSBI 版本号"（提示：断点在第一条指令）。

### Lab 9（选做，**未实测**）｜ 让 freeloader 说第一句话

freeloader 目前完全静默。QEMU 的 16550 不校验波特率，所以理论上可以直接写 THR：

```asm
/* 加在 freeloader.S 的 _start 早期（cache 初始化之前也可以） */
li   t0, 0x10013000     /* UART0 base（devmem 已实测可访问） */
li   t1, 'F'
sb   t1, 0(t0)
```

然后 `make freeloader bootimages && make gendisk && ./qemu_run.sh`。
预期：串口最开头出现一个 `F`（在 `OpenSBI v1.3` 之前）。若没有输出，检查该 UART 是否需要先使能时钟/引脚复用。
> 这条没有在本仓库实测过（会改裸机代码），作为进阶挑战；做完请把你观察到的现象补进本文档。


---

## 5. 第五课：BSP 排障方法论（"三层定位法"）

BSP 的 bug 90% 出现在三层中的某一层，**从上往下查，不要一上来就翻驱动代码**：

```
第 1 层：设备树（硬件描述）     → 设备存不存在？寄存器地址对不对？status=okay？
第 2 层：驱动 probe（内核）     → 有没有驱动？probe 成功了吗？资源/中断拿到了吗？
第 3 层：用户态（/dev、/sys）   → 节点有没有被创建？权限对不对？脚本有没有跑？
```

### 5.1 每层的"必查命令"

| 层 | 命令 | 看什么 |
| --- | --- | --- |
| DT | `ls /proc/device-tree/`、`cat /proc/device-tree/model` | 传进来的 DT 是否是你改的那份 |
| DT | `xxd /proc/device-tree/soc/spi@10014000/status` | `okay` / `disabled` |
| DT | `dmesg \| grep -i 'OF:'` | 内核解析 DT 时的告警 |
| 驱动 | `dmesg \| grep -i -E 'spi\|mmc\|mtd\|probe'` | probe 成功/失败、缺时钟、缺中断 |
| 驱动 | `cat /proc/interrupts` | 中断号是否被注册（本平台 PLIC） |
| 驱动 | `ls /sys/bus/spi/devices/`、`ls /sys/class/mmc_host/` | 设备是否挂上总线 |
| 用户态 | `cat /proc/mtd`、`ls -l /dev/mtd*` | MTD 分区与设备节点 |
| 用户态 | `ls -l /dev/mmcblk*`、`cat /proc/partitions` | 块设备与分区 |
| 用户态 | `ls /sys/class/net/`、`ip link` | 网卡（本平台 QEMU 下没有） |

### 5.2 三个真实案例（都来自这台 QEMU）

**案例 1：没有 `eth0`，启动日志说 `eth0 device not present`**

1. DT 层：`conf/evalsoc/nuclei_rv64imafdc.dts:543-553` 的 `xec0: xec@10002000` 写着 **`status = "disabled"`** → 内核根本不会去 probe 它。
2. 驱动层：`linux/drivers/net/ethernet/nuclei/xec.c` 确实编进了内核（`CONFIG_NUCLEI_XEC=y`），但 DT 没启用节点，且 **QEMU 二进制里也没有 PCI/网卡模型**——两层都不满足。
3. 用户态：`/etc/init.d/S03net` 发现没有 `eth0`，打印 `eth0 device not present, will not configure it!` 后退出。
→ **结论**：不是驱动 bug。把 DT 改成 `okay` 也没用，因为 QEMU 侧没有这个硬件。**QEMU 上不要调网络。**

**案例 2：`/proc/mtd` 有 `mtd0`，但 `flash_erase` 报错**

1. DT 层：`qspi0`(0x10014000) → `flash@0` `jedec,spi-nor`，`status="okay"`。
2. 驱动层：`dmesg | grep spi-nor` 能看到 `w25q512jvq`（64 MiB）被识别。
3. 用户态：`flash_erase` 是 mtd-utils 通用工具（`work/evalsoc/buildroot_initramfs/build/mtd-2.2.1/misc-utils/flash_erase.c`），
   路径 `/dev/mtd0` → `mtdchar` → `spi-nor` → `spi-nuclei`。**读 errno**，`EINVAL` 多半是偏移/长度没按擦除块对齐。

**案例 3：`devmem 0x1803bff8` 直接 fault**

不是 Linux 的问题：CLINT 在 M 模式区域，OpenSBI 的 PMP 不允许 S 模式访问。
**教训**：`devmem` 能读哪里由 **PMP + 页表 + ioremap** 共同决定（同一台机器上 `devmem 0x10013000` 读 UART0 是正常的，可对比）。

### 5.3 每次改完必须跑的 6 条命令

```sh
cat /proc/cmdline                  # 1. cmdline 是否生效
cat /proc/device-tree/model        # 2. DT 是否是你以为的那份
dmesg | tail -40                   # 3. 新增/消失的 probe 日志
ls /proc/mtd /dev/mmcblk* 2>&1     # 4. 块设备/MTD 是否如预期
cat /proc/interrupts               # 5. 中断是否注册
uname -a; cat /proc/uptime         # 6. 是不是新内核（看编译时间）
```

自动化版本：`./qemu_probe.sh` 一次抓完（15 项检查 + 完整 dmesg）。

---

## 6. 六周学习计划（每天 1~2 小时）

| 周 | 主题 | 任务 | 交付物 |
| --- | --- | --- | --- |
| 1 | 跑通 + 基线 | `./qemu_run.sh` 登录；`./qemu_probe.sh` 存档；读 `QEMU_GUEST_GUIDE.md` 1~3 章 | 自己的"启动日志时间线" |
| 1 | 构建体系 | 读 `Makefile:1-150`（变量）与 `make help` | 手画"配置→产物"图（对照 §1.3） |
| 2 | 启动链 | 读 §2 + §2.4 的源码；跑 Lab 8 的断点阶梯 | "地址 + 证据"表（对照 §2.1） |
| 2 | gdb | 跑通 §3.3 / §3.4，热附加看 8 个 hart | gdb 日志 |
| 3 | 配置实验 | Lab 1~4 | 每次改动的 diff + 验收输出 |
| 4 | 驱动实验 | Lab 5~7 | 能解释"少了驱动，两个设备一起消失" |
| 5 | 驱动源码 | `linux/drivers/spi/spi-nuclei.c`（probe/transfer）、`linux/drivers/mmc/host/mmc_spi.c`（上游）；`git log` 看 Nuclei 改了什么 | 一页笔记：两者如何协作 |
| 6 | 自主项目 | 二选一：① 加自启动采集程序，数据写 SD 卡并在 host 读出；② DT 里加 `gpio-leds`/`spi-gpio` 节点并 probe 成功 | 可复现脚本 + 一页报告 |

### 6.1 出师验收清单（能全做到就算入门）

- [ ] 能说出 `SOC/CORE/BOOT_MODE` 分别影响哪些路径和文件名
- [ ] 能画出 freeloader / OpenSBI / U-Boot / kernel / rootfs 依赖图，并说明"改 U-Boot 为什么要重做 freeloader"
- [ ] 能背出 0x20000000 / 0x80000000 / 0x80200000 / 0x80400000 各是什么
- [ ] 能从复位单步到 U-Boot 入口，并说明每一级串口该出现什么
- [ ] 能热附加 gdb，说清 8 个 hart 在干什么
- [ ] 只改 DT 就让一个设备从系统里消失，并解释原因
- [ ] 只改内核配置就让 SD 卡消失，并解释和 Lab 4 的区别
- [ ] 能用 SD 卡在 1 分钟内把新程序送进 guest 运行
- [ ] 能说出 `/proc/mtd`、`/dev/mmcblk0p1`、`/sys/bus/spi/devices` 分别属于哪一层
- [ ] 遇到"设备不见"时，按 §5.1 逐层排查而不是瞎猜


---

## 附录 A：命令速查

```bash
# —— 构建 ——
make help                          # 当前配置 + 目标列表
make bootimages                    # 重打 boot.zip（内核/DT/initrd/boot.scr）
make gendisk                       # 重建 disk.img（清空 guest 自加文件）
make linux                         # 只编内核（增量）
make uboot freeloader             # 改 U-Boot 后必须两个都做
make opensbi freeloader           # 改 OpenSBI 后必须两个都做
make buildroot_initramfs_sysroot   # 只重建 rootfs 目录
make -n <target>                   # 干跑，看它到底会执行什么（改配置前先看）

# —— 运行 ——
./qemu_run.sh                      # 交互运行
./qemu_debug.sh                    # 冻结在复位 + gdb :3333
./qemu_probe.sh                    # 自动盘点（约 2 分钟）
# Ctrl-A X                         # 退出 QEMU（poweroff 只会 reset）

# —— 文件传输（host 侧）——
export PATH=$HOME/.local/mtools/usr/bin:$PATH
mcopy -i work/evalsoc/disk.img ./prog ::     # 送进去
mdel  -i work/evalsoc/disk.img ::prog        # 删掉
mdir  -i work/evalsoc/disk.img ::            # 列出

# —— 符号 / 反汇编 ——
riscv64-unknown-linux-gnu-nm work/evalsoc/u-boot/u-boot | grep -w _start
riscv64-unknown-linux-gnu-objdump -d work/evalsoc/u-boot/u-boot | less
cat work/evalsoc/freeloader/freeloader.dasm   # make freeloader 已生成
```

## 附录 B：FAQ

**Q1：`make run_qemu` 报 `mformat: command not found`，然后 `disk.img` 没了？**
A：`Makefile:555-556` 的规则末尾有 `|| rm -f $(qemu_disk)`——mformat 失败就把镜像删了。用 `./qemu_run.sh`（会加 mtools 到 PATH），或先 `export PATH=$HOME/.local/mtools/usr/bin:$PATH`。

**Q2：`poweroff` 之后为什么又启动了？**
A：本平台 `poweroff` 走 SBI SRST，`18030ff0.sysrst` 复位整颗 SoC，QEMU 随之重启。退出用 `Ctrl-A X`。

**Q3：guest 里改的文件为什么重启就没了？**
A：根文件系统是 initramfs（ramfs，在内存里）。要持久化就写 SD：`mount /dev/mmcblk0p1 /mnt`，实际落在 host 的 `work/evalsoc/disk.img`。

**Q4：`make preboot` 为什么那么慢？**
A：它等于 `prepare`，会删掉 `vmlinux`/`Image`/OpenSBI firmware（`Makefile:534-535`），触发重链接/重建。只在 sim ↔ boot 模式切换时用。

**Q5：改了 `conf/evalsoc/opensbi/evalsoc.c` 为什么没生效？**
A：`make opensbi` 会把它拷到 `opensbi/platform/generic/nuclei/`（`Makefile:346`）；且必须 `make freeloader` 才会进 `freeloader.elf`。

**Q6：gdb 里 `break start_kernel` 不命中？**
A：复位时 MMU 未开，虚拟地址不可写。用 §2.1 的物理地址，或热附加后再按符号下断点（§3.4 实测可行）。

**Q7：串口时间戳和 host 时间对不上？**
A：guest timebase 32768 Hz，且 QEMU 未开 `-icount`，仿真时间与真实时间不等比。**看相对顺序，不看绝对耗时。**

**Q8：能不能在 QEMU 里跑网络？**
A：不能。QEMU 二进制里没有网卡模型，DT 里 `xec0` 也是 `status = "disabled"`（`dts:553`）；`S03net` 会打印 `eth0 device not present`。

## 附录 C：自测题（答案在括号里，先自己想）

1. `CORE=ux900fd` 决定哪两个变量？（ISA=rv64imafdc、ABI=lp64d）
2. `freeloader.elf` 里嵌了哪三个镜像？（OpenSBI `fw_jump.bin`、`u-boot.bin`、`kernel.dtb`）
3. 只改 U-Boot 源码，最少要跑哪两个 target？（`make uboot freeloader`，再 `bootimages`/`gendisk`）
4. U-Boot 从哪里读到 `boot.scr`？（SD 卡第一个 FAT 分区，`fatload mmc 0 ...` / distro_bootcmd）
5. `bootm` 的三个参数分别是什么？（kernel 0x83000000、initrd 0x88300000、dtb 0x88000000）
6. 内核入口为什么是 0x80400000？（uImage 头的 `-a/-e`，`build.mk:2`）
7. 页表打开后内核虚拟基址？（0xffffffff80000000）
8. 8 个 hart 在 gdb 里怎么显示？（8 个 thread，`harts[0..7]`）
9. `poweroff` 的实际效果？（SBI SRST 复位 SoC，QEMU 重启）
10. 为什么 `devmem 0x1803bff8` fault？（CLINT 属 M 模式，PMP 禁止 S 模式访问）
11. `/dev/mtd0` 对应 DT 哪个节点？（`qspi0: spi@10014000` 下的 `flash@0`，`jedec,spi-nor`）
12. 为什么去掉 `CONFIG_SPI_NUCLEI` 会连 SD 卡一起消失？（SD 也挂在 `spi-nuclei` 上，`mmc_spi` 是它的上层）
13. `initramfs.cpio.gz` 谁生成？用什么脚本？（`linux/usr/gen_initramfs.sh`，`Makefile:286-294`）
14. 改 rootfs 的正规入口有哪两个？（`conf/evalsoc/preramfs.sh` + `copyfiles.txt`；`conf/evalsoc/S03net` 自动装到 `/etc/init.d/`）
15. "设备不见了"，先看哪三层？（DT status → dmesg probe → /dev 与 /sys）

---

**最后**：本文档与 `QEMU_GUEST_GUIDE.md` 互补——那篇讲"guest 里能做什么"，这篇讲"它为什么能跑起来、坏了怎么查"。
遇到与文档不符的现象，**以你的实测为准**，并把差异补回来（这正是 BSP 工程师的日常）。

