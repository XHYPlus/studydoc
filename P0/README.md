# P0 NACC 第五阶段 · 中断、字符设备和用户空间卷积

2026-12-29 实机通过。板上 Linux 6.6.143 riscv64，NACC 0x00010102，16 MHz。[串口记录节选](irq-board.log)

## 在开发板运行

以 root 登录。本次启动已加载两个模块，串口已释放。开发板重启后请先按本页“重启后复测”重新加载。旧版覆盖层没有中断属性，不能与新版驱动混用。

```sh
cd /tmp/nacc5
grep nacc /proc/interrupts
./npu_demo
grep nacc /proc/interrupts
```

首次实测输出如下。每次执行会提交一次硬件任务，计数会随之变化。

```text
NACC version=0x00010102 Linux IRQ=21 IRQ count=1 status=0x4
INT8 conv 57x57x3 -> 28x28x8: mismatches=0/6272 CRC32=c6a1e5d0
PASS
```

- PLIC 是芯片的外设中断控制器。设备树中的中断源 **63** 在本次启动映射为 Linux IRQ **21**，后者由内核分配。检查 /proc/interrupts 时看 p0-nacc 行所有 CPU 的计数之和。程序打印的 IRQ count 是本次驱动绑定后的累计次数，重载会清零；内核计数可能保留。
- 单次调用中断从 0 到 1。两进程同时提交均通过，驱动串行执行。池化和卷积 sysfs 自测也通过。卸载时 /dev/nacc0 与中断记录消失。重载后连续 100 次程序返回 0，内核中断计数从 206 到 306。随后单次复测仍通过。
- 使用官方 INT8 数据进行固定尺寸卷积，尚未实现通用算子、模型加载或零拷贝。总线错误和超时路径未做故障注入。未修改 SD 卡或 NOR。完整 DTB 已离线生成，实机使用临时覆盖层。

## 接口和执行路径

1. [用户程序](npu_demo.c) 打开 /dev/nacc0，通过 [P0_NACC_CONV](p0_nacc_uapi.h) 提交 9747 字节的输入，接收 6272 字节的原始结果以及版本、状态和中断计数。权重、偏置和量化参数固定在驱动内。结构体中没有物理地址或用户指针。
2. [字符设备](p0_chr.h) 复制请求并锁定硬件，共用 [卷积配置](p0_conv.h) 和 32 KiB DMA 缓冲区。设备解绑后旧文件描述符的请求会返回 ENODEV。
3. [中断处理](p0_irq.h) 使能完成及读写错误三种事件，发起任务后睡眠等待。中断处理函数保存状态、写零清除并唤醒等待者。等待上限 500 ms，超时或总线错误时尝试复位，返回错误，不使用轮询兜底。第三、四阶段的 sysfs 测试也已切换为中断方式。
4. 内核检查输入和保护区。用户程序独立核对每个输出字节并计算 CRC32。返回码 0 表示通过。sysfs 的 conv_test 保存内核自测结果，不代表最近一次 ioctl 的状态。

下方为历史阶段记录和现行构建步骤。轮询与小缓冲区配置仅适用于历史版本。

---

# P0 NACC 第四阶段 · 官方 INT8 卷积实机验证

2026-12-29，Linux 6.6.143，P0 Cluster1，NACC 0x00010102。共 10 次硬件卷积，每次 6272 个结果逐字节相同。两次卷积之间做了最大池化回归，然后卸载并重新装载驱动，再连续执行八次卷积。[板上 dmesg 原始节选](conv-board.log)

## 复测

第五阶段保留了这个接口。使用 root 登录后执行以下命令，重启后先按下文“重启后复测”装载 /tmp/nacc5 中的模块。/tmp/nacc3 为第三阶段旧模块。

```sh
N=/sys/bus/platform/devices/f99f02000.nacc
echo 1 > "$N/conv_test" && cat "$N/conv_test"
dmesg | grep 'INT8 conv' | tail -1
```

写 1 才会启动任务。读取只显示最近一次结果，刚加载时为 NOT_RUN。测试会复位 NACC，与 dma_test 共用互斥锁和缓冲区。两种测试分别记录结果。只运行固定用例，无任意地址或参数输入。

```text
INT8 conv PASS status=0x4 mismatches=0/6272 CRC32=c6a1e5d0 guards=OK first=db 05 06 1b ba 07 08 f8
```

## 数据与实现

- 官方用例位于 `p0-nacc-sdk/soc_test_cases/p0_cluster1_core0/NACC/nacc0/Nacc_convolution`。本地普通 SDK 相同目录中的八份配置和数据文件逐个比对一致。运行 `./nacc/build.sh` 时先按 [SHA256 清单](conv-vectors.sha256) 校验，再用 [vectors.py](vectors.py) 生成只读数组。可用 P0_CONV_DIR 指定绝对路径。若输入文件改变，需先复核固定寄存器配置。
- [p0_conv.h](p0_conv.h) 按官方 NACC_Init 和 NACC_FcnStart 计算的寄存器配置执行普通卷积。输入为 57×57×3，权重为 8×3×3×3，步长 2，无填充，输入偏移 +128，输出偏移 −11。使用八组偏置、量化乘数和移位参数，输出为 28×28×8。激活查表未启用。
- 将原来的固定地址替换为 Linux 分配的 32 KiB DMA 缓冲区，输出起点为缓冲区偏移 0x5000。启动前检查地址，输出区每字节预填对应参考值的按位取反，漏写就会产生差异。参考数组只由 CPU 用于预填和核对。
- 第四阶段轮询状态上限 100 ms。0x4 表示完成且无读写错误。检查每个输入区、区域间隙及首尾保护区，再比较所有输出字节。CRC32 是附加的结果摘要，主机参考值为 c6a1e5d0。第四阶段没有测试中断、通用卷积参数或模型推理。未改写启动卡或 NOR。

---

# P0 NACC 第三阶段 · Linux 下的 DDR 读写自测

2026-12-29 · P0 Cluster1，Linux 6.6.143，NACC 0x00010102，时钟框架报告 16 MHz。硬件实测 5 轮、10 次任务均通过。[实机内核日志](dma-board.log)

## 在板上复测

驱动已经加载。本次启动期间以 root 执行以下命令即可。重新启动后按下文“重启后复测”重新装载模块。当前模块位于 /tmp/nacc5，/tmp/nacc2 内是旧版本。

```sh
N=/sys/bus/platform/devices/f99f02000.nacc
echo 1 > "$N/dma_test" && cat "$N/dma_test"
dmesg | grep 'p0-nacc ' | tail -3
```

写 1 会同步执行两次硬件任务，每次都会复位 NACC，测试时须由该驱动独占硬件。读取只显示上轮状态。刚加载显示 NOT_RUN，成功显示 PASS，失败显示 FAIL 和负错误码。若写入报错，应先检查退出状态和 dmesg，单独读取的 PASS 可能属于上一轮。写 0 等非法请求返回 EINVAL，不触发计算。

## 验证方法

- [驱动](p0_nacc.c) 在绑定时设置 32 位 DMA 掩码，用 dmam_alloc_coherent 分配 一致性缓冲区（第三阶段 16 KiB，第四阶段扩至 32 KiB）。Linux 同时提供 CPU 访问地址和设备 DMA 地址，解除绑定时自动回收。不接受用户提供的物理地址。
- [自测实现](p0_dma.h) 在缓冲区偏移 4096、12288 处放置输入和输出。NACC 读入 8×8×16 的有符号 8 位数据，对每个通道的每个 2×2 区域取最大值，步长 2，写回 4×4×16 个结果。第二次改变输入并交换读写位置。CPU 只生成输入和计算参考答案。
- 第三阶段每次启动前回读地址寄存器，轮询状态最多 100 ms。状态 0x4 表示结果传输完成，bit 0 和 bit 1 分别表示写错误和读错误。错误或超时时尝试复位。第三阶段未启用中断。
- 第三阶段每次检查完整 16384 字节，其中 256 字节与软件参考结果比较，1024 字节检查原始输入，余下 15104 字节应保持 0xA5。保护区可检测本次分配范围内的意外修改，不能提供硬件地址隔离。

| 实测阶段 | 第一处 DMA 地址 | 第二处 DMA 地址 | 通过任务数 |
|---|---|---|---|
| 首次加载 | 0x01ec5000 | 0x01ec7000 | 2/2 |
| 卸载重载后 | 0x02935000 | 0x02937000 | 8/8 |

这验证了上述 DDR 地址及小块一致性缓冲区的双向传输。第三阶段没有验证全部 DDR 范围、卷积权重读取、外设中断或异常恢复路径。未写 SD 卡和 NOR。当时使用 sysfs 自测，尚无 /dev/nacc0。

---

# P0 NACC 第二阶段 · Linux 驱动探测

2026-12-29 在 P0 Cluster1、Linux 6.6.143 riscv64 上实测通过。板上现有设备树缺少 NACC，测试期间用临时覆盖层添加节点。没有修改启动卡、NOR 或 SDK 的设备树源文件。

## 查看硬件版本

以 root 登录串口，执行以下命令。第一条读取驱动绑定时保存的硬件版本，第二条查看内核日志。

```sh
cat /sys/bus/platform/devices/f99f02000.nacc/version
dmesg | grep NACC_VERSION
```

驱动在每次绑定时通过 readl() 读取偏移 0xfc 的寄存器。sysfs 只读属性显示缓存值，所以连续 cat 不能代替重复硬件探测。需要重新读取硬件时只需卸载并加载驱动。

```sh
cd /tmp/nacc5
rmmod p0_nacc && insmod ./p0_nacc.ko
cat /sys/bus/platform/devices/f99f02000.nacc/version
```

## 主机构建

从工作区运行 `./nacc/build.sh`。脚本使用 ../host-env.sh 配置的交叉编译器和 SDK 的 work/p0soc/linux。需要已经完成内核构建。模块链接脚本缺失时会在该构建目录执行 modules_prepare。输出在 out/。

| 文件 | 用途 |
|---|---|
| npu_demo | RV64 Linux 用户程序，动态链接 glibc |
| p0_nacc.ko | 提供字符设备和中断处理的 platform 驱动，申请 4 KiB 寄存器窗口，获取复位控制和时钟，读取版本，提供只读 version 属性 |
| p0_nacc_dt.ko | 用于现有启动卡的辅助模块，加载时向运行中的设备树添加节点，卸载时移除 |
| p0-nacc.dtbo | 辅助模块内嵌的设备树覆盖层。引用当前启动 DTB 中的时钟和中断控制器编号，换底图需重新生成 |
| kernel.dtb | 将覆盖层合入 ../P0-SD/kernel.dtb 后的完整设备树。已离线核对节点，未替换 SD 卡或进行启动测试 |
| SHA256SUMS | 以上文件的校验值 |

当前 SDK 构建树只有 vmlinux.symvers。Kbuild 会提示缺少 Module.symvers，模块 Makefile 通过 KBUILD_EXTRA_SYMBOLS 读取 vmlinux.symvers。两个模块均生成了 __versions。板上内核启用了 MODVERSIONS，正常 insmod 成功，无需强制加载。构建内核版本后缀为 6.6.143+，运行内核为 6.6.143。更换内核后应匹配相应的构建树。

## 重启后复测

当前板上 /tmp 是内存文件系统，重启后需重新传入两个 .ko、npu_demo 和 SHA256SUMS 至 /tmp/nacc5。以下命令针对尚未加载模块的情况。

```sh
cd /tmp/nacc5 || exit 1
grep -E '  (.*\.ko|npu_demo)$' SHA256SUMS | sha256sum -c - || exit 1
if [ ! -d /proc/device-tree/nacc@f99f02000 ]; then
    insmod ./p0_nacc_dt.ko || exit 1
fi
chmod +x npu_demo
insmod ./p0_nacc.ko && ./npu_demo
```

卸载时先执行 `rmmod p0_nacc`，使用临时覆盖层时再执行 `rmmod p0_nacc_dt`。设备树已有节点时只需驱动。若在 SDK 源码中集成，可在板级 DTS 末尾包含 p0-nacc.dtsi，使用 &ccu 引用，不需要临时覆盖层。已检查这种包含方式可以编译。

## 实机记录

串口输出节选，时间戳为开机后秒数。

```text
p0_nacc.ko: OK
p0_nacc_dt.ko: OK
[ 5232.183630] p0_nacc_dt: loading out-of-tree module taints kernel.
[ 5239.982714] p0-nacc f99f02000.nacc: NACC_VERSION=0x00010102 (1.1.2), clk=16000000 Hz
f99f02000-f99f02fff : f99f02000.nacc nacc@f99f02000
[ 5251.283140] p0-nacc f99f02000.nacc: NACC_VERSION=0x00010102 (1.1.2), clk=16000000 Hz
```

- 两次加载之间两个模块均成功卸载，节点消失。门控寄存器从 0x21800000 恢复到 0x01800000，复位寄存器保持 0xffffffff。第二次加载后保留运行状态。
- Linux 将外部模块标记为 O，tainted=4096，卸载后标记会保留至重启。没有强制加载。
- 时钟频率来自 Linux 时钟框架。NACC 原本已解除复位，未测试从复位状态释放的分支。第二阶段只验证版本寄存器。第三阶段增加了按需触发的 DMA 测试。
