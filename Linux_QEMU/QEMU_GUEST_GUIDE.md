# Nuclei Linux SDK：QEMU guest 上手指南（evalsoc / rv64imafdc）

本文回答"这个 QEMU 里登录进去之后，我能用哪些硬件、哪些工具、数据怎么持久化"。
文中所有命令与输出都是在 QEMU 上**实测**得到的（Linux 6.6.129+ SMP / Buildroot 2025.08.3），
一轮完整的自动盘点可以随时用仓库里的脚本复现：

```console
$ ./qemu_probe.sh                  # 内置盘点清单，输出 /tmp/qemu_probe.log.clean
$ ./qemu_probe.sh -f mycmds.txt    # 或用你自己的命令清单（一行一条命令）
```

1. [启动、登录、身份](#1-启动登录身份)
2. [一分钟系统盘点](#2-一分钟系统盘点实测输出)
3. [登上去就能做的事（全部实测通过）](#3-登上去就能做的事全部实测通过)
4. [纯 QEMU 下做不到的事](#4-纯-qemu-下做不到的事别浪费时间)
5. [持久化：写哪里才不会丢](#5-持久化写哪里才不会丢)
6. [改配置 / 重建的速查表](#6-改配置--重建的速查表)
7. [本次实测发现的 SDK 问题](#7-本次实测发现的-sdk-问题)
8. [宿主机侧的小工具链](#8-宿主机侧的小工具链)

---

## 1. 启动、登录、身份

```console
$ ./qemu_run.sh          # = make run_qemu，见 Makefile:558
```

等价的手工命令行（`conf/evalsoc/build.mk:4` + `Makefile:561`）：

```console
qemu-system-riscv64 -M nuclei_evalsoc,download=flashxip -smp 8 -m 2G \
    -cpu nuclei-ux900fd,ext=_svpbmt_zicbom_sstc_sscofpmf_zba_zbb_zbc_zbs_zicond \
    -bios work/evalsoc/freeloader/freeloader.elf -nographic \
    -drive file=work/evalsoc/disk.img,if=sd,format=raw
```

| 项目 | 值 | 出处 |
| --- | --- | --- |
| 登录提示 | `nucleisys login:` | `/etc/hostname` |
| 账号 / 口令 | `root` / `nuclei` | `BR2_TARGET_GENERIC_ROOT_PASSWD`（`conf/evalsoc/buildroot_initramfs_rv64imafdc_config:22`） |
| 免口令登录 | `make prepare4m`（`Makefile:440` 把 inittab 的 `/sbin/getty` 行换成 `console::respawn:/bin/sh`；顺带把 busybox 改成静态编译以便塞进 4 MiB flash） | `Makefile:433-444` |
| 串口控制台 | `console=ttyNUC0`（`/proc/cmdline` 实测 `earlycon=sbi console=ttyNUC0`） | DT |
| 启动耗时 | 约 90 s（U-Boot 从 SD 读 `uImage.lz4` 4 MB 要 16~23 s，实测 177~254 KiB/s，SPI 轮询模式） | 实测 |

登录后会发现 **`/root` 是空的、写进去的东西重启就没了** —— 这不是 bug，见第 5 节。

---

## 2. 一分钟系统盘点（实测输出）

```console
# uname -a
Linux nucleisys 6.6.129+ #1 SMP ... riscv64 GNU/Linux        # 8 hart，Buildroot 2025.08.3(glibc 2.41/gcc 14.2.1)

# cat /proc/cpuinfo
isa rv64imafdc_zicbom_zicntr_zicsr_zifencei_zihpm_sscofpmf_sstc_svpbmt   mmu sv57
# nproc -> 8            cat /sys/devices/system/cpu/online -> 0-7

# grep MemTotal /proc/meminfo   ->  MemTotal: 2017720 kB       # -m 2G

# cat /sys/devices/system/clocksource/clocksource0/available_clocksource
riscv_clocksource jiffies        # riscv_clocksource 用的就是 DT 的 timebase-frequency = 32768 Hz（dtc 解 kernel.dtb: 0x8000）

# cat /proc/interrupts（摘）
PLIC 33 10013000.serial     # UART0
PLIC 35 10014000.spi        # qspi0 -> SPI-NOR  (/dev/mtd0)
PLIC 37 10034000.spi        # qspi2 -> SD 卡     (/dev/mmcblk0)
RISC-V INTC 5              # 定时器走 SBI（所以 S 模式不碰 CLINT）

# ls /sys/class/net        ->  lo  sit0        # 注意：没有 eth0
# ls /proc/device-tree | head  ->  model compatible cpus memory chosen soc ...   # /sys/firmware/devicetree 也可读
# cat /proc/mtd
dev:    size   erasesize  name
mtd0: 04000000 00001000 "spi0.0"          # 64 MiB SPI-NOR( jedec,spi-nor / w25q512jvq )，可擦可写
# ls -l /dev/mmcblk*       ->  mmcblk0, mmcblk0p1       # 1.00 GiB，就是宿主 work/evalsoc/disk.img（FAT，p1）
# ls -l /etc/init.d/      ->  S01seedrng S01syslogd S02klogd S02sysctl S03net S10mdev S21haveged S50crond
# cat /proc/modules       ->  (空) ;  ls /lib/modules  ->  No such file or directory
```

**SD 卡里有什么**（`mount -t vfat /dev/mmcblk0p1 /mnt && ls -l /mnt`）：

```
boot.scr  kernel.dtb  uImage.lz4  uInitrd.lz4      # 即 `make gendisk` 放进去的 4 个引导文件（Makefile:552-556）
```

也就是说：guest 眼里的"SD 卡"就是宿主机的文件 `work/evalsoc/disk.img`（FAT16，1024 MiB，`DISK_SIZE`），
U-Boot 从它里面加载 `uImage.lz4`/`uInitrd.lz4` 启动 Linux。**它是一个可读写的普通文件**，
这就是"宿主机 ↔ guest 传文件"和"免重打包持久化"的基础（见第 3.3、5 节）。

guest 里可用的命令行工具（busybox 之外）：`bash`、`strace`、`stress-ng`、`mtd-utils`
（`flash_erase` / `mtd_debug` / `mtdinfo`）、`devmem`、`fdisk`、`hexdump`、`haveged`、`crond`。
没有：`perf`、`python3`、`gdb`、`gcc`、`openssl`、`ssh`。


---

## 3. 登上去就能做的事（全部实测通过）

### 3.1 跑性能 / 负载实验

```console
# stress-ng --cpu 2 --timeout 3s --metrics-brief
stress-ng: metrc: [181] cpu                  78      3.55      6.91      0.23        22.00          10.92
stress-ng: info:  [181] passed: 2: cpu (2)
stress-ng: info:  [181] successful run completed in 3.61 secs
# time dd if=/dev/zero of=/tmp/t.bin bs=1M count=64      # 写 tmpfs(内存) 64 MB
64+0 records in / 64+0 records out
real    0m0.428s                                        # 约 150 MB/s（64 MB / 0.43 s）
# t0=$(cat /proc/uptime); sleep 5; t1=$(cat /proc/uptime)   # 时间基准是准的
uptime: 266.87 2107.23 -> 272.00 2148.13                  # 5.13 s / 5 s（TCG 下 2.6% 误差）
```

（绝对值没有意义——这是 TCG 仿真不是真核——用来做相对比较、跑压力/复现竞态很有用。）

### 3.2 观测系统（内核不是黑盒）

`dmesg`、`/proc/interrupts`、`/proc/iomem`、`/sys/bus/platform/devices`、
`/proc/device-tree`（或 `/sys/firmware/devicetree/base`）、`/sys/class/*` 都能读。
用户态异常也会打印完整的内核寄存器现场，例如故意访问一个 S 模式够不着的地址：

```console
# devmem 0x10013000          # UART0 寄存器：能读（0x00000000）
0x00000000
# devmem 0x1803bff8 64       # CLINT 的 mtime（M 模式外设）
[  202.422515] devmem[189]: unhandled signal 11 code 0x2 at 0x...
[  202.424468] CPU: 4 PID: 189 Comm: devmem Not tainted 6.6.129+ #1
[  202.425537] epc : ... ra : ... sp : ...
[  202.434295] status: 8000000200006020 badaddr: 00007fffbb8dbff8 cause: 0000000000000005
Segmentation fault
```

（`cause 5` = load access fault。CLINT 在 Nuclei 的 S 模式下不可访问，内核计时全部通过 SBI 的
`time` CSR —— 这也解释了 `NUCLEI_RDTIME_WORKAROUND` 那个开关的由来。）

### 3.3 SD 卡：guest 里读写，宿主文件里落地（传文件 / 持久化）

```console
# guest
mount -t vfat /dev/mmcblk0p1 /mnt               # QEMU 用 work/evalsoc/disk.img 当这张卡
echo hello-from-qemu-tour > /mnt/persist.txt    # 文件真的写进了 disk.img（21 字节）
```

```console
$ ~/.local/mtools/usr/bin/mdir -i work/evalsoc/disk.img ::     # 宿主立刻能看到
PERSIST  TXT        21 1980-01-01   0:00  persist.txt
$ ~/.local/mtools/usr/bin/mtype -i work/evalsoc/disk.img ::persist.txt
hello-from-qemu-tour
$ ~/.local/mtools/usr/bin/mcopy -i work/evalsoc/disk.img ./file.bin ::   # 反向：宿主 -> guest
```

⚠️ 反向传文件后，如果 guest 已经挂着 `/mnt`，**必须 umount/remount** 才能看到新文件
（FAT 目录在页缓存里；实测 `insmod /mnt/hi.ko` 会报 `No such file or directory`，remount 后正常）。

### 3.4 SPI-NOR 闪存（/dev/mtd0，MTD/闪存实验）

```console
# flash_erase /dev/mtd0 0x200000 1
Erasing 4 Kibyte @ 200000 --  0 % complete   Erasing 4 Kibyte @ 200000 -- 100 % complete
# mtd_debug write /dev/mtd0 0x200000 4 /etc/hostname
Copied 4 bytes from /etc/hostname to address 0x00200000 in flash          # rc=0
# mtd_debug read /dev/mtd0 0x200000 4 /tmp/r.bin
Copied 4 bytes from address 0x00200000 in flash to /tmp/r.bin             # rc=0
```

（注意 `mtd_debug write/read` 的 `<len>` 不要大于源文件长度，否则 `fread` 短读会让它返回 1。）

### 3.5 开发自己的程序：交叉编译 → 丢进 SD → 直接跑（不用重打包 rootfs）

```console
$ TC=work/evalsoc/buildroot_initramfs/host/bin/riscv64-unknown-linux-gnu-
$ ${TC}gcc -O2 -static -o hello hello.c
$ ~/.local/mtools/usr/bin/mcopy -i work/evalsoc/disk.img hello ::hello
```
```console
# guest
mount -t vfat /dev/mmcblk0p1 /mnt && /mnt/hello
hello from cross-compiled riscv64 binary, pid=183      # rc=0
```

循环只有 3 步，**不需要 `make bootimages`**（十几秒 vs 十几分钟）—— 调试用户态程序的首选方式。

### 3.6 开发内核模块：从 SD 卡 `insmod`（同样不用重打包 rootfs）

```console
# 1) 树外模块需要 Module.symvers，而 SDK 默认只编 vmlinux/Image，没有这个文件
$ cp work/evalsoc/linux/vmlinux.symvers work/evalsoc/linux/Module.symvers
#    （规范做法：make -C work/evalsoc/linux ARCH=riscv CROSS_COMPILE=$TC modules ；本配置无 =m 模块，两者内容一致）
# 2) 编模块（hello_mod.c: module_init -> pr_info）
$ make -C work/evalsoc/linux M=$PWD/mhello ARCH=riscv CROSS_COMPILE=$TC modules
  LD [M]  /tmp/gdemo/mhello/hello_mod.ko                    # 5040 bytes
$ ~/.local/mtools/usr/bin/mcopy -i work/evalsoc/disk.img mhello/hello_mod.ko ::hi.ko
```
```console
# guest
insmod /mnt/hi.ko
[  250.749633] hello_mod: loading out-of-tree module taints kernel.
[  250.767364] hello_mod: loaded from /mnt (no rootfs repack)
# cat /proc/modules
hello_mod 12288 0 - Live 0xffffffff00f02000 (O)
# rmmod hello_mod && dmesg | tail -1
[  250.894470] hello_mod: unloaded
```

内核 `CONFIG_MODULES=y`、`CONFIG_MODULE_UNLOAD=y`、`CONFIG_MODVERSIONS`（走 CRC 校验），
所以**模块加载链是通着的**，rootfs 里没有 `/lib/modules` 也不影响。

### 3.7 调试手段

* 用户态：`strace -c -f /bin/true`（实测可用）、`/proc/<pid>/` 全可读。
* 内核/固件源码级：`./qemu_debug.sh`（QEMU 带 `-gdb tcp::3333 -S` 停在复位向量），
  然后按它打印的命令挂 gdb（已自动生成 `work/evalsoc/debug_qemu.gdb`，并 `add-symbol-file` 了
  `vmlinux` / `fw_jump.elf` / `u-boot`）。
* 纯内核里的 ftrace/perf/kprobes/kgdb/KASAN/magic-sysrq 当前 `.config` **全都没开**，
  需要 `make linux-menuconfig` 后重编（见第 6 节）。
* 关机/复位：`poweroff` 会走完 init 的关机流程（内核打印 `reboot: Power down`），
  但 SBI SRST 在这台机器上只做 **reset**（QEMU 不停，接着又从 OpenSBI 启动），
  所以 `qemu_probe.sh` 收尾时是自己结束 QEMU 进程的（见第 6 节末）。

---

## 4. 纯 QEMU 下做不到的事（别浪费时间）

### 4.1 网络：xec 千兆网卡在这里一定起不来

* DT 里 `xec0: xec@10002000 { status = "disabled"; }` → `/sys/class/net` 只有 `lo`、`sit0`，
  `S03net` 启动脚本会打印 `eth0 device not present, will not configure it!`。
* 这个 QEMU 二进制**没有编入 PCI 总线**（`-device e1000` 报 `No 'PCI' bus found`），
  也**没有编入 user/slirp 网络后端**（`-netdev help` 里只有 socket 等），
  所以也没法"塞一张别的网卡"进去，更没法用 `-netdev user` 做 NAT 上网。
* 驱动源码在 `linux/drivers/net/ethernet/nuclei/xec.c`（`CONFIG_NUCLEI_XEC=y`，已编入内核），
  要验证它请用 FPGA/仿真平台；想在 QEMU 里练网络栈可以自己改 DT + 写个 nexus/pci 无依赖的
  虚拟网卡（工作量不小）。

### 4.2 I2C 不可用

没有 i2c 控制器节点、没有 `CONFIG_I2C_CHARDEV`，`i2cdetect -l` 直接报
`i2cdetect: can't open '/dev/i2c-0'`。

### 4.3 CLINT 等 M 模式外设不可访问

见 3.2 的实测：`devmem 0x1803bff8` → load access fault。S 模式的定时器/QEMU 时钟都走 SBI。

### 4.4 内核观测/调试特性默认全关

当前 `work/evalsoc/linux/.config` 没有 ftrace、perf events、kprobes、kgdb、KASAN/KCSAN、
magic sysrq、softlockup/hung task detector 等；`/sys/kernel/debug` 也不是 debugfs（没有 `CONFIG_DEBUG_FS`）。
要玩这些，先 `make linux-menuconfig` 打开再 `make preboot bootimages`（第 6 节）。

### 4.5 一些"想当然"的坑

* 没有 `CONFIG_MMC_SDHCI` 之类的现代 SD 通路，SD 卡走 `mmc_spi` 轮询模式
  （dmesg: `mmc_spi spi1.0: SD/MMC host mmc0, no WP, no poweroff, cd polling`），
  U-Boot 从它读 4 MB 要 16~23 s（177~254 KiB/s）：**慢是正常的，不是卡死**；
  也没有热插拔/中断，插拔（或宿主侧改文件）后要重新 mount。
* 没有 overlayfs / 9p / virtio（`CONFIG_OVERLAY_FS`、`CONFIG_NET_9P`、`CONFIG_VIRTIO_MENU` 都没开），
  所以不能"把宿主目录挂进 guest"，也不能用 overlayfs 做临时可写根。
* `/dev/mtdblock0` 存在但不建议直接当块设备写（没有页缓存以外的磨损/擦除管理，会踩到"先擦后写"）。

---

## 5. 持久化：写哪里才不会丢

| 位置 | 是什么 | 重启后 | 说明 |
| --- | --- | --- | --- |
| `/`（`/root`、`/etc`…） | rootfs = initramfs 解出的 **ramfs** | **丢** | 实测 `rootfs on / type rootfs (rw,size=1003812k)`，约 980 MiB 上限，就是 RAM |
| `/tmp`、`/run`、`/dev/shm` | tmpfs（各 ~985 MiB） | **丢** | 与 2 GiB 内存共享 |
| `work/evalsoc/disk.img`（guest 的 `/dev/mmcblk0p1`） | 宿主机上一个 FAT16 文件 | **保留** | 只要不重建 boot 镜像；**这是最推荐的持久化/传文件方式** |
| 重新打包 rootfs（改 `work/evalsoc/buildroot_initramfs_sysroot/`） | 进入 `uInitrd.lz4` | **保留** | 代价是要 `make preboot && make bootimages`（十几分钟） |

⚠️ **会抹掉 disk.img 的操作**：`make gendisk` / `make bootimages`（`Makefile:552-556` 会
`dd` 出一个全新的 1024 MiB 空盘，再 `mformat` + `mcopy boot.scr kernel.dtb uImage.lz4 uInitrd.lz4`）。
另外 `make run_qemu` 依赖 `disk.img`，一旦 `boot.zip` 变新就会自动重建 —— 所以：
**别人正在跑 QEMU 时，不要执行这两个目标**（会重建他们正在用的 SD 卡内容）。

---

## 6. 改配置 / 重建的速查表

| 我想改… | 命令 | 耗时 | 备注 |
| --- | --- | --- | --- |
| 加/改 rootfs 里的文件（脚本、程序、配置） | `cp ... work/evalsoc/buildroot_initramfs_sysroot/<dir>/` → `make preboot` → `make bootimages` → `./qemu_run.sh` | 几分钟 | `make preboot` 不能省：sysroot 是目录目标，新增文件不会让 make 自己去重打包 cpio（`Makefile:531`） |
| 只往 guest 里加文件/程序，不动 rootfs | `mcopy -i work/evalsoc/disk.img file ::` + guest 里 `mount /mnt` | 秒级 | 见 3.3/3.5 |
| 改设备树（`conf/evalsoc/nuclei_rv64imafdc.dts`） | 改 dts → `make bootimages` → `./qemu_run.sh` | 分钟级 | 频率/时基由 `TIMER_HZ/CPU_HZ/PERIPH_HZ`（`conf/evalsoc/build.mk:17-19`）以 `-D` 注入；本机这几个变量为空，dts 里回落到 `TIMERCLK_FREQ=32768`（实测 DT `timebase-frequency` = 0x8000） |
| 改内核配置（加驱动、开调试特性） | `make linux-menuconfig` → `make preboot` → `make bootimages` | 十几~几十分钟 | `preboot` 会删掉 vmlinux/Image 强制重编（`Makefile:532-535`） |
| 只改内核代码（不动 .config） | `make linux` / `make bootimages` | 几分钟 | 增量编译 |
| 编单个内核模块 | 见 3.6 | 秒级 | 需要 `Module.symvers` |

`make linux`、`make uboot`、`make opensbi`、`make buildroot_initramfs` 这些子目标可以单独跑；
改完别忘 `make bootimages` 才会更新 `uImage.lz4`/`uInitrd.lz4` 并写进 `disk.img`。

关于关机/退出：guest 里 `poweroff` 会正常走完 init 的关机流程（停止 crond/haveged/mdev/klogd/syslogd），
内核打印 `reboot: Power down`，但**这台机器的 SBI SRST 只做 reset**（DT 里就是 `18030ff0.sysrst` 节点，
平台设备里有它），接着 OpenSBI 又起来了，QEMU 进程不会退出。要退出 QEMU 请用 `Ctrl-A X`
（`-nographic` 的标准转义）或直接结束 QEMU 进程；`qemu_probe.sh` 是自己在收尾时结束 QEMU 的。

---

## 7. 本次实测发现的 SDK 问题

### 7.1 `conf/evalsoc/S03net` 的 `2>1`（已修复）

```diff
-ls /sys/class/net/eth0 2>1 > /dev/null
+# NOTE: was `2>1 > /dev/null`, which redirects stderr into a file named "1" ...
+ls /sys/class/net/eth0 > /dev/null 2>&1
```

`2>1` 不是 `2>&1`：它把 stderr 重定向到**名为 `1` 的文件**。启动脚本的 cwd 是 `/`，
所以 guest 的根目录里会多出一个垃圾文件（实测 51 字节，内容就是 `ls` 的报错）：

```console
# ls -l /1
-rw-r--r--    1 root     root            51 Jan  1 00:00 /1
```

想还原：`git checkout -- conf/evalsoc/S03net`。（顺带一提，`S03net` 在 QEMU 下必然走
"eth0 not present" 分支，见 4.1。）

### 7.2 README 关于 SD 卡的说法已经过时

`README.md:1199`：*"Currently, SDCard is not working in Linux, so if you want to put your own
application ... you have to add your application into rootfs and rebuild it"* —— 于是 README 让所有人
每次都重打包 rootfs；但同一个 README 的更早日志（`README.md:683`、`README.md:768`）里
`mmcblk0: mmc0:0000 QEMU! 1.00 GiB` 和 `mount /dev/mmcblk0p1 /mnt/` 都成功，本次实测也完全可用
（挂载、读写、`insmod` 内核模块均可，见 3.3/3.5/3.6）。
结论：**在 QEMU 下不必重打包 rootfs**，用 SD 卡传文件/持久化即可；这句说明需要更新
（或者至少注明"开发板上的 SD 相关限制"与 QEMU 的区别）。

另外 README 没有解释两个新手最容易困惑的事实：`/root` 是空的、guest 里写的东西重启就丢
（根文件系统是 initramfs 解出来的 ramfs，见第 5 节）。

### 7.3 宿主没装 mtools 时，`make gendisk` / `make run_qemu` 会删掉 `disk.img`

```make
$(qemu_disk): $(boot_zip)
	cd $(boot_wrkdir) && dd if=/dev/zero of=$(qemu_disk) bs=$(DISK_SIZE)M count=1
	echo "Please make sure mformat version is >= 4.0.24, current version $(shell mformat --version)"
	cd $(boot_wrkdir) && mformat -F -h 64 -s 32 -t $$(($(DISK_SIZE)-1)) :: -i $(qemu_disk) || rm -f $(qemu_disk)
```

第 5 行的 `|| rm -f` 意味着 **mformat 不存在（或版本太老）时会直接删掉 `disk.img`**，
而 `make run_qemu` 又依赖它。本机实测 `mformat` 不在 `PATH`（mtools 装在 `~/.local/mtools/usr/bin`）：

```console
$ command -v mformat || echo 'mtools NOT on PATH'
mtools NOT on PATH
$ export PATH=$HOME/.local/mtools/usr/bin:$PATH     # QEMU 包装脚本就是这么做的（见 qemu_debug.sh:42-44）
$ mformat --version
mformat (GNU mtools) 4.0.43                         # >= 4.0.24，满足 Makefile 的要求
```

所以跑 `make gendisk`/`make run_qemu` 之前，先确认 `mformat --version >= 4.0.24` 在 `PATH` 里，
否则你正在用的 SD 卡内容会被无声地清掉。仓库里的三个包装脚本行为不同：

| 脚本 | 会不会动 `disk.img` |
| --- | --- |
| `./qemu_run.sh` | 先把 `~/.local/mtools/usr/bin` 加进 `PATH`（`qemu_run.sh:23-25`）再 `make run_qemu`，所以本机上不会踩这个坑；但如果 `boot.zip` 比 `disk.img` 新，它**会**重建（正常行为） |
| `./qemu_probe.sh` | **不会**：不调用任何 make 目标，只检查 `disk.img`/`freeloader.elf` 是否存在，缺了就报错退出 |
| `./qemu_debug.sh` | 镜像缺失时**会**跑 `make gendisk freeloader`（`qemu_debug.sh:79-83`）——即有可能重建 SD 卡 |

---

## 8. 宿主机侧的小工具链

| 工具 | 路径 | 备注 |
| --- | --- | --- |
| QEMU | `QEMU_OPENOCD/nuclei-qemu-2025.10-linux-x64/qemu/bin/qemu-system-riscv64` | `./qemu_run.sh`、`qemu_probe.sh`、`qemu_debug.sh` 都优先用它 |
| 交叉工具链 | `work/evalsoc/buildroot_initramfs/host/bin/riscv64-unknown-linux-gnu-{gcc,gdb,objdump,size}` | 编 guest 程序/内核模块（3.5、3.6） |
| mtools | `~/.local/mtools/usr/bin/{mcopy,mdir,mtype,mdel,mformat}` | 直接读写 `disk.img`（3.3），需要自己加 `PATH` |
| dtc | `/usr/bin/dtc` | `dtc -I dtb -O dts work/evalsoc/boot/kernel.dtb` 可以把 guest 里的 DT 反编译成源码 |
| 探针脚本 | `./qemu_probe.sh` | 自动登录 + 批量执行命令 + 保存 transcript（本文的复现工具） |
| 调试脚本 | `./qemu_debug.sh` | QEMU `-gdb tcp::3333 -S` + 自动生成 `work/evalsoc/debug_qemu.gdb` |

---

## 9. 复现本文结论 / 清理

```console
# 1) 一轮完整系统盘点（约 2 分钟，输出可 grep）
$ ./qemu_probe.sh                                  # 结果：/tmp/qemu_probe.log.clean

# 2) 自己的命令清单
$ printf 'uname -a\nmount -t vfat /dev/mmcblk0p1 /mnt\nls -l /mnt\n' > /tmp/mine.cmd
$ ./qemu_probe.sh -f /tmp/mine.cmd -o /tmp/mine.log

# 3) 宿主机侧看/改 SD 卡
$ export PATH=$HOME/.local/mtools/usr/bin:$PATH
$ mdir -i work/evalsoc/disk.img ::
$ mcopy -i work/evalsoc/disk.img ./myapp ::myapp
$ mtype -i work/evalsoc/disk.img ::persist.txt     # 读 guest 写进去的文件
```

本次实测在 `work/evalsoc/disk.img` 里留下的演示文件：`hello`（静态交叉编译程序）、
`hi.ko`（可加载模块）、`persist.txt`（guest 侧写入）。不想留就删：

```console
$ mdel -i work/evalsoc/disk.img ::hello ::hi.ko ::persist.txt
```

（它们本来也会在下次 `make bootimages` 重建 `disk.img` 时消失。）


