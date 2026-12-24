# QEMU 仿真日志与实机串口启动日志对比分析

本文档对比了 Nuclei Linux SDK 在 QEMU 仿真环境与真实硬件平台（串口输出）上的完整启动过程及软硬件差异。

- **QEMU 仿真日志**：`qemu_log.log`（平台：`nuclei,evalsoc`）
- **实机串口日志**：`ttyUSB1_2026-12-24_19-19-20.log`（平台：`nuclei,p0soc`）

---

## 1. 核心差异总览

| 对比维度 | QEMU 仿真 (`qemu_log.log`) | 实机串口 (`ttyUSB1_2026-12-24_19-19-20.log`) |
| :--- | :--- | :--- |
| **目标平台 (Model)** | `nuclei,evalsoc`（QEMU 9.0.4） | `nuclei,p0soc`（真实 SoC） |
| **前置硬件引导** | 无，直接由 `freeloader.elf` 进入 OpenSBI | 有 Nuclei SDK 一级引导 + 完整 DDR PHY Training |
| **CPU 核心与 Boot HART** | 8 核（HART `0~7`，Boot HART = `5`） | 2 核（HART `0~1`，Boot HART = `1`） |
| **Base ISA** | `rv64imafdc` | `rv64imafdcbpk`（额外支持 `b`/`p`/`k` 扩展） |
| **内存基址与可用范围** | 基址 `0x80000000`（`0x80000000`–`0xfdffffff`，可用约 2007 MiB） | 基址 `0x00000000`（`0x00000000`–`0x7fffffff`，完整 2 GiB） |
| **外设 MMIO 地址空间** | 低位地址段（`0x100xxxxx` / `0x180xxxxx` / `0x1c0xxxxx`） | 高位地址段（`0xf9xxxxxxx`） |
| **Timer 频率与精度** | `32768 Hz`（33 kHz，分辨率 `30517 ns`） | `1000000 Hz`（1 MHz，分辨率 `1000 ns`） |
| **PLIC 中断控制器** | `@0x1c000000`，映射 53 个中断 / 8 handlers / 16 contexts | `@0xf94000000`，映射 127 个中断 / 2 handlers / 4 contexts |
| **SD/MMC 控制器** | SPI 模拟（`mmc_spi`），读取速率约 `813~859 KiB/s` | 原生控制器（`nuclei_mmc`），读取速率约 `6.2~6.3 MiB/s` |
| **Linux 内核版本** | `6.6.129+ #4 SMP`（2026-12-11 构建） | `6.6.143 #1 SMP`（2026-12-23 构建） |
| **内核启动参数 (cmdline)** | `earlycon=sbi console=ttyNUC0` | `earlycon=sbi console=ttyNUC0 clk_ignore_unused` |
| **网络接口** | 无网卡（`eth0` 不存在） | 双网口：`eth0`（MII）+ `eth1`（GMII） |

---

## 2. 分阶段详细对比

### 2.1 OpenSBI 之前（硬件与内存初始化阶段）

- **QEMU**：通过 `./qemu_run.sh` 启动 `qemu-system-riscv64`（`-M nuclei_evalsoc,download=flashxip -smp 8 -m 2G -cpu nuclei-ux900fd`），直接加载 `freeloader.elf` 进入 OpenSBI，无底层硬件训练过程。
- **实机**：包含完整的 Nuclei SDK 启动与 DDR 初始化日志：
  - 启动信息：`Download Mode: DDR`，`CPU Frequency 200717215 Hz`，`CPU HartID: 0`。
  - **DDR PHY Training**：输出了 Rank 0/1、Data Byte 0/1 的读写 DQS/DQ 延时寄存器校准值、读/写窗口观测值（`le_dly` / `te_dly` / `win_size`）、训练状态（全部错误标志为 `0`）。
  - 训练结果：`DDR PHY training is succeeded!!!`，`PLL freq: 1504 MHz, active rank: 3`，随后完成 `core0 boot init ok!!!` 并跳转至 OpenSBI。

---

### 2.2 OpenSBI 阶段（M-mode 固件）

| 项目 | QEMU (`nuclei,evalsoc`) | 实机 (`nuclei,p0soc`) |
| :--- | :--- | :--- |
| **版本与编译时间** | OpenSBI v1.3（`2026-12-14 18:51:01`） | OpenSBI v1.3（`2026-12-23 09:55:47`） |
| **自定义调试打印** | 有 `Hello form OPENSBI M-mode!` | 无 |
| **Firmware Base / Size** | `0x80000000` / `392 KB`（RW `136 KB`，Heap `48 KB`） | `0x0` / `332 KB`（RW `76 KB`，Heap `36 KB`） |
| **Next Address (U-Boot)** | `0x0000000080200000` | `0x0000000000200000` |
| **Next Arg1 (FDT)** | `0x0000000088000000` | `0x0000000008000000` |
| **ACLINT Region00** | `0x18030000–0x1803ffff` | `0x0f90030000–0x0f9003ffff` |
| **PMP 规格** | `16` 个，粒度 `4 B`，地址位宽 `54 bit` | `8` 个，粒度 `4096 B`，地址位宽 `34 bit` |
| **MHPM 计数器数量** | `29` | `4` |
| **ISA 扩展 (共有)** | `sscofpmf, time, sstc` | `sscofpmf, time, sstc` |

---

### 2.3 U-Boot 阶段

| 项目 | QEMU (`nuclei,evalsoc`) | 实机 (`nuclei,p0soc`) |
| :--- | :--- | :--- |
| **U-Boot 版本** | `2024.01-00010-g0c7ce6ae63`（Dec 14 2026） | `2024.01`（Dec 23 2026） |
| **设备模型统计** | `25 devices, 13 uclasses` | `26 devices, 12 uclasses` |
| **控制台串口** | `serial@10013000` | `serial@f9c250000` |
| **MMC 驱动** | `Nuclei SPI version 0x10208` (`spi@10034000:mmc@0`) | `nuclei_mmc: 0`（带 `clk_div` 分频打印） |
| **`boot.scr` 脚本** | `764 B`，含 `NUCLEI-LAB: boot.scr is running` 打印 | `719 B`，无该自定义打印 |
| **Kernel 加载** | `uImage.lz4`（5.08 MB），耗时 `5772 ms`（`859.4 KiB/s`），加载于 `0x83000000` -> 解压至 `0x80400000` | `uImage.lz4`（4.34 MB），耗时 `665 ms`（`6.2 MiB/s`），加载于 `0x03000000` -> 解压至 `0x00400000` |
| **Initrd 加载** | `uInitrd.lz4`（8.26 MB），耗时 `9911 ms`（`813.5 KiB/s`），位于 `0x88300000` | `uInitrd.lz4`（8.16 MB），耗时 `1232 ms`（`6.3 MiB/s`），位于 `0x08300000` |
| **DTB 加载** | `kernel.dtb`（`7768 B`），位于 `0x88000000` | `kernel.dtb`（`11295 B`），位于 `0x08000000` |

> **小结**：实机原生 MMC 读取内核与根文件系统总耗时约 **1.9 秒**，而 QEMU 通过 SPI 模拟 SD 卡耗时约 **15.7 秒**。

---

### 2.4 Linux 内核启动阶段

#### 1) 内存与保留内存 (Reserved Memory)
- **QEMU**：
  - `DMA32` 区域：`0x80000000–0xfdffffff`（总计 `2064384K`，可用 `2007272K`）。
  - 仅保留 2 段 OpenSBI M-mode 内存：`mmode_resv0@80000000`（256 KiB）与 `mmode_resv1@80040000`（256 KiB）。
- **实机**：
  - `DMA32` 区域：`0x00000000–0x7fffffff`（总计 `2097152K`，可用 `2038404K`）。
  - 除 OpenSBI M-mode 内存（`0x0` 处 256 KiB + `0x40000` 处 128 KiB）外，还在 `0x7e000000–0x7e1fffff` 保留了多块异构核间通信内存：
    - `region@7E000000` (224 KiB)、`region@7E038000` (224 KiB)、`region@7E070000` (32 KiB)、`region@7E078000` (32 KiB)、`region@7E080000` (512 KiB)
    - `rpmsg@7E100000` (64 KiB)
    - `rpmsg_dma@7E110000` (960 KiB，`shared-dma-pool`)

#### 2) 内核配置、调度与时钟
- **ftrace 与 RCU**：QEMU 内核启用了 `ftrace`（分配 `21969 entries`）和 `Rude variant of Tasks RCU`；实机内核日志中无这两项。
- **定时器与 BogoMIPS**：
  - QEMU：`33 kHz` 时钟，`0.06 BogoMIPS (lpj=327)`；因 `rdtime` 精度不足，8 个核心均提示 `rdtime lacks granularity needed to measure unaligned access speed`，且 `jitterentropy` 初始化失败（错误码 `9`）。
  - 实机：`1000 kHz` 时钟，`2.00 BogoMIPS (lpj=10000)`；正常测得非对齐访问性能（`Ratio of byte access time to unaligned word access is 0.16, unaligned accesses are slow`），无 `jitterentropy` 失败告警。
- **未使用时钟处理**：
  - QEMU 未传 `clk_ignore_unused`，启动末尾执行 `clk: Disabling unused clocks`。
  - 实机传入了 `clk_ignore_unused`，启动末尾输出 `clk: Not disabling unused clocks`。

#### 3) 外设驱动探测对比

| 外设类别 | QEMU (`nuclei,evalsoc`) | 实机 (`nuclei,p0soc`) |
| :--- | :--- | :--- |
| **UART** | `10013000.serial` (`irq=12, base_baud=3125000`) | `f9c250000.serial` (`irq=16, base_baud=6250000`) |
| **SPI / NOR Flash** | `10014000.spi` (`irq=13, cs=1`) -> `w25q512jvq` (64 MB)；另有一个 `10034000.spi` (`irq=14`) 接 `mmc_spi` | `f9c200000.spi` (`irq=17, cs=4`) -> `w25q128` (16 MB) |
| **SD/MMC 卡** | `mmc_spi spi1.0` -> 虚拟卡 `QEMU! 1.00 GiB` | `nuclei-mmc f99f04000.mmc`（带 CD GPIO）-> 真实卡 `SN64G 59.5 GiB` (SDXC) |
| **核间通信 (RPMSG)** | 无 | `nuclei rpmsg driver is registered.` |
| **时钟与引脚控制** | 无 | `nuclei-ccu` (`f9c880000`, 164 clock slots)、`nuclei-t0-pinctrl` (`f9ca00000`) |
| **GPIO** | 无 | `gpio-nuclei` (`f9c480000.lgpio`, `ngpio=32, parent_irq=12`) |
| **DMA 控制器** | 无 | 3 个 `nuclei-dmac`：`sys_udma` (8 vchan/8 pchan)、`acc_udma0` (103 vchan/15 pchan)、`acc_udma1` (94 vchan/14 pchan) |
| **以太网 (XEC)** | 无 | `eth0` (`f9c210000`, MII, irq 18) + `eth1` (`f9cdc0000`, GMII, irq 19)，均绑定 Generic PHY |
| **I2C 与外挂器件** | 无 | `nuclei-i2c` (`f9c280000`, 使用 DMA tx/rx) + `at24` 24c32 EEPROM (4096 B) |

---

### 2.5 用户空间初始化阶段（Rootfs / Init）

- **网络服务**：
  - QEMU：提示 `eth0 device not present, will not configure it!`。
  - 实机：依次执行 `Configure eth0!` 与 `Configure eth1!`，启动两个 `udhcpc v1.37.0` 进程广播 DHCP Discover；因未连网/无 DHCP 服务器，超时后提示 `udhcpc: no lease, forking to background`。
- **随机数就绪 (`random: crng init done`)**：
  - QEMU：在内核启动 `2.185 s` 完成（登录提示符之前）。
  - 实机：在内核启动 `7.837 s` 完成（登录提示符输出之后）。
- **共性日志**：两者均出现 `ftl_cs: FTL header not found.` 与 `modprobe: can't change directory to '/lib/modules': No such file or directory`，且最终均正常进入 `Welcome to Nuclei System Technology` 登录终端。

---

## 3. 值得关注的告警与异常汇总

1. **实机 DMAC `debugfs` 目录重复告警**：
   - `debugfs: Directory 'f9c910000.acc_udma0' with parent 'dmaengine' already present!`
   - `debugfs: Directory 'f9c920000.acc_udma1' with parent 'dmaengine' already present!`
   - 原因通常为驱动注册多个通道/子设备时重复创建同名 `debugfs` 目录，建议排查 `nuclei-dmac` 驱动初始化逻辑。
2. **实机 `udhcpc` 阻塞/后台化**：
   - 双网口启动 DHCP 广播未获取到租约，导致登录提示符阶段伴随多条 `udhcpc` 输出。
3. **QEMU `jitterentropy` 与 `rdtime` 精度问题**：
   - 仅由 QEMU 32.768 kHz 低频定时器引起，属于仿真环境特性，实机（1 MHz）上不存在该问题。
4. **双方共同缺失 `/lib/modules`**：
   - `mdev`/初始化脚本调用 `modprobe` 时提示 `/lib/modules` 不存在，说明当前 initramfs 未打包内核模块目录。
