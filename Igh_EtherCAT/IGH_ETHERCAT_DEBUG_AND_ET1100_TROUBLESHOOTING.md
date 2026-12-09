# IgH EtherCAT 调试方法与 ET1100 从站排查实录（2026-12-04）

本文整理自 RK3568 平台上围绕 IgH EtherCAT 主站、驱动动态调试、`ftrace` 内核追踪及 ET1100 从站调试的实战记录，包含三部分内容：

1. **调试方法总结**：`dyndbg` 动态调试机制、`ec_igb` 与 `ec_master` 日志体系差异，以及 IgH 主站五级调试手段（含 `ftrace` 逐行注释）。
2. **ET1100 排障实录**：从站卡死在 `INIT`（`Flag: E`）的寄存器与 EEPROM CRC-8 定位过程，以及重烧 MCU 固件与 EEPROM 后恢复 `PREOP`（`Flag: +`）的验证记录。
3. **`ethercat debug + dmesg` 逐行日志分析实战**：结合本次实测的两份完整 `dmesg` 日志（失败 vs 正常），说明如何用时间戳跳变、日志前缀和状态机源码定位卡死环节。

相关文档：[Linux 架构解析](IGH_ETHERCAT_LINUX_ARCHITECTURE.md) · [用户态 GDB 指南](IGH_ETHERCAT_GDB_GUIDE.md) · [内核态 KGDB 指南](IGH_ETHERCAT_KGDB_GUIDE.md)

---

## 第一部分：IgH EtherCAT 与驱动调试方法

### 1. 什么是 `dyndbg`（Linux Dynamic Debug）

`dyndbg` 是 Linux 内核 **Dynamic Debug** 的简称，用于在**不重新编译内核或模块**的前提下，在运行时按模块、文件、函数或行号精准开关 `pr_debug()`、`dev_dbg()`、`netdev_dbg()` 等调试打印。

当前工程的内核配置 [kernel `.config`](../../sdk/kernel-6.1/.config#L8078-L8079) 已启用动态调试支持：

```text
CONFIG_DYNAMIC_DEBUG=y
CONFIG_DYNAMIC_DEBUG_CORE=y
```

#### 1.1 三种常用启用方式

1. **通过 debugfs 运行时动态开关（最常用）**：

```bash
# 启用指定模块的全部动态调试点（+p 开启，-p 关闭）
echo 'module ec_igb +p' > /sys/kernel/debug/dynamic_debug/control

# 按文件、函数或具体行号过滤
echo 'file igb_main.c +p' > /sys/kernel/debug/dynamic_debug/control
echo 'func igb_probe +p' > /sys/kernel/debug/dynamic_debug/control
echo 'file foo.c line 123 +p' > /sys/kernel/debug/dynamic_debug/control

# 附加输出信息：f(函数名) l(行号) m(模块名) t(线程ID)
echo 'module ec_igb +pflmt' > /sys/kernel/debug/dynamic_debug/control
```

2. **加载模块时通过模块参数传入（适合抓取 `probe` 阶段日志）**：

```bash
insmod xxx.ko dyndbg="+p"
modprobe xxx dyndbg="+pflt"
```

3. **通过内核启动参数 `bootargs`（适合抓取开机早期日志）**：

```text
dyndbg="file xxx.c +p"
# 或针对内置/指定模块：
模块名.dyndbg="+p"
```

#### 1.2 开启 `ec_igb` 动态调试后如何查看输出

执行 `echo 'module ec_igb +p' > /sys/kernel/debug/dynamic_debug/control` 后：

1. **确认调试点已生效**（查看状态标记是否变为 `=p`）：

```bash
grep 'ec_igb' /sys/kernel/debug/dynamic_debug/control
```

2. **读取内核日志缓冲区**：

```bash
# 实时查看全部内核日志，或仅筛出带 ec_igb 前缀的驱动日志。
dmesg -wT
dmesg -w | grep 'ec_igb'

# 对照驱动事件和主站状态时，同时筛出 EtherCAT 主站日志。
dmesg -w | grep -iE 'ec_igb|EtherCAT'

# 查看最近历史日志或通过 systemd journal 跟踪
dmesg | tail -n 50
journalctl -k -f
```

`dmesg` 读取整个内核日志缓冲区，`grep` 只筛选已经产生的文本。开启 `module ec_igb +p` 后，主站原有的链路、扫描和报错消息仍会正常出现。若需要主站状态机的 `EtherCAT DEBUG` 日志，另用 `ethercat debug 1` 开启。

3. **串口控制台直接输出（可选）**：
   `pr_debug()` / `dev_dbg()` / `netdev_dbg()` 的日志级别为 `KERN_DEBUG`（数值 `7`）。若 `dmesg` 中已有输出但串口终端未实时打印，可临时放开控制台日志级别：

```bash
dmesg -n 8
# 或
echo 8 > /proc/sys/kernel/printk
```

---

### 2. 为什么 `ec_igb` 与 `ec_master` 的动态调试方式不同

虽然 `ec_igb.ko` 与 `ec_master.ko` 同为 Linux 内核模块，但二者在源码中采用了两套不同的调试打印宏，因此控制入口完全不同：

| 对比项 | `ec_igb.ko`（网卡驱动） | `ec_master.ko`（IgH 主站协议栈） |
|---|---|---|
| 源码来源 | 改自 Linux 主线 Intel `igb` 驱动 | IgH 自研协议栈 |
| 使用的宏 | `netdev_dbg()` / `dev_dbg()` | `EC_MASTER_DBG()` / `EC_DBG()` |
| 底层实现 | 依赖内核 `CONFIG_DYNAMIC_DEBUG` 机制登记调试点 | 判断 `master->debug_level >= level` 后直接调用 `printk(KERN_DEBUG ...)` |
| 源码依据 | [e1000_hw-6.1-ethercat.h](../devices/igb/e1000_hw-6.1-ethercat.h#L545-L546)、[igb_main-6.1-ethercat.c](../devices/igb/igb_main-6.1-ethercat.c#L8792) | [master.h](../master/master.h#L100-L106)、[globals.h](../master/globals.h#L243-L244) |
| 运行时控制方式 | `/sys/kernel/debug/dynamic_debug/control`（`dyndbg`） | `ethercat debug <LEVEL>` 或 `debug_level` 模块参数 |

`ec_master` 的宏定义见 [master.h](../master/master.h#L100-L106)：

```c
#define EC_MASTER_DBG(master, level, fmt, args...) \
    do { \
        if (master->debug_level >= level) { \
            printk(KERN_DEBUG "EtherCAT DEBUG %u: " fmt, \
                    master->index, ##args); \
        } \
    } while (0)
```

IgH 单独实现该机制主要基于两点工程原因：

1. **按主站与日志等级控制**：通过 `master->debug_level` 区分粗略信息与全报文转储，并支持多主站独立设置。
2. **兼容历史内核与实时扩展**：不依赖宿主内核是否开启 `CONFIG_DYNAMIC_DEBUG`，同时适配较老版本 Linux 内核及 RTAI / Xenomai 等实时环境。

> 注意：只有源码走了 `pr_debug()` / `dev_dbg()` / `netdev_dbg()` 的位置才会出现在 `dynamic_debug/control` 中；且代码必须执行到对应分支才会实际打印日志。

---

### 3. IgH EtherCAT 主站调试的五级手段

按侵入性与排查粒度从轻到重分为五档：

#### 档位 1：动态调整主站 `debug_level` + `dmesg`

命令行定义见 [CommandDebug.cpp](../tool/CommandDebug.cpp#L44-L55)，模块参数定义见 [module.c](../master/module.c#L83-L84)：

```bash
ethercat debug 1    # 打开常规主站调试日志（扫描、状态机迁移、SDO/PDO 读取等）
ethercat debug 2    # 打印全部报文帧内容（高频刷屏，排查完及时切回 0）
ethercat debug 0    # 关闭调试日志
```

- 如需捕获模块刚加载时的初始化日志，可在加载 `ec_master.ko` 时传入 `debug_level=1`。
- 主站日志前缀为 `EtherCAT DEBUG <master>:`（或带从站号 `EtherCAT DEBUG <master>-<slave>:`），配合 `dmesg -wT` 查看。
- 极少数调试语句被编译期 `#if DEBUG` 包裹（例如 [cdev.c](../master/cdev.c#L157-L159) 中的 `EC_MASTER_DBG(cdev->master, 0, "File opened.\n");`），此类日志仅在编译期定义 `DEBUG` 时编入 `.ko`。

#### 档位 2：`ethercat` CLI 现场体检

在切入源码级调试前，优先用命令行核对主站、从站及寄存器状态：

```bash
ethercat master                     # 查看主站 Phase、Active、链路状态、丢帧率、DC 参考时钟
ethercat slaves -v                  # 查看从站 AL 状态、Flag(+/E)、Identity、端口链路、邮箱能力
ethercat pdos -p 0                  # 查看 SM 划分及 RxPDO/TxPDO 映射
ethercat domains                    # 查看已注册域及数据偏移
ethercat sdos -p 0                  # 查看 CoE 对象字典条目
ethercat reg_read -p 0 <addr> <len> # 直读 ESC 寄存器（如 0x0120, 0x0140, 0x0220, 0x0300, 0x0500）
ethercat sii_read -p 0              # 导出从站 SII EEPROM 原始内容
```

#### 档位 3：用户态调试与抓包隔离

- **用户态控制逻辑问题**：直接使用 `gdbserver` 调试用户态程序（如 `ec-io-test`），无需暂停内核，步骤见 [用户态 GDB 指南](IGH_ETHERCAT_GDB_GUIDE.md)。
- **总线交互时序/报文内容异常**：结合抓包样本离线分析帧内容与时序（抓包目录 `mycap/` 的说明见 [Linux 架构解析](IGH_ETHERCAT_LINUX_ARCHITECTURE.md#L5)）。

#### 档位 4：`ftrace` 内核函数调用追踪与耗时分析（不停机）

当既没写 `EC_MASTER_DBG` 日志、又不方便用 KGDB 停机（会触发从站看门狗超时）时，可以用内核自带的 **`ftrace`（Function Tracer）** 在不停机的前提下录下函数调用树与微秒级耗时。

RK3568 当前的 [kernel `.config`](../../sdk/kernel-6.1/.config#L8271-L8276) 已开启 `CONFIG_FTRACE=y`、`CONFIG_FUNCTION_TRACER=y`、`CONFIG_FUNCTION_GRAPH_TRACER=y` 与 `CONFIG_DYNAMIC_FTRACE=y`，可通过 `tracefs`（挂载于 `/sys/kernel/tracing` 或 `/sys/kernel/debug/tracing`）直接控制（接口说明见 [ftrace.rst](../../sdk/kernel-6.1/Documentation/trace/ftrace.rst#L101-L135)）：

```bash
# 1. 进入 tracefs 挂载目录（也可用 /sys/kernel/tracing，二者通常指向同一套 tracefs）
cd /sys/kernel/debug/tracing

# 2. 先暂停往环形缓冲区写记录（0=关闭写入，1=开启写入），避免准备过程中杂音混入
echo 0 > tracing_on

# 3. 清空之前残留的追踪日志
#    注：这里不是写空字符串生效，而是 shell 重定向 ">" 会以 O_TRUNC 截断模式打开 trace 文件，
#    内核检测到 O_TRUNC 后会自动清空环形缓冲区
echo > trace

# 4. 切换追踪器为 function_graph（函数调用图模式）
#    相比只打一行函数名的 function 模式，function_graph 会用 "{ ... }" 缩进展示父子调用和耗时(us)
#    可在 cat available_tracers 中查看当前内核支持的全部追踪器
echo function_graph > current_tracer
# echo function > current_tracer
# 5. 设置过滤规则，只追踪 ec_master 模块内的函数，防止整个内核成千上万个函数把缓冲区瞬间刷爆
#    语法为 "<函数通配符>:mod:<模块名>"；冒号前留空表示匹配该模块内所有可追踪函数
#    （也可用 >> 追加多个模块，例如 echo ':mod:ec_igb' >> set_ftrace_filter）
echo ':mod:ec_master' > set_ftrace_filter
#如果要追踪某个函数
# echo 'ec_ioctl_master:mod:ec_master' > set_ftrace_filter
# 指定从哪个函数展开调用书
# echo ecrt_master_send > set_graph_function
# 限制调用树深度
# echo 4 > max_graph_depth

# 6. 开始录制 -> 复现 EtherCAT 操作 -> 立即停止录制
echo 1 > tracing_on
ethercat rescan          # 示例：把这里换成你要追踪的任何操作（如跑一轮控制程序）
echo 0 > tracing_on

# 7. 查看录下的函数调用图与耗时（trace 可重复读取；若想边跑边实时输出可用 cat trace_pipe）
# trace的记录相当多，如果cat trace 就刷屏了
# 查看末尾最新的可以用 tail -n 50 trace
head -n 50 trace

# 8. 用完务必恢复现场，去掉插桩开销
echo > set_ftrace_filter # 清空模块过滤（恢复默认无过滤）
echo nop > current_tracer # 切回 nop（空追踪器，即关闭函数追踪）
```

> **常见变体小贴士**：
> - **只想盯某一个入口函数及其调用的所有子函数（包括内核网络/锁等底层子函数）**：改用 `set_graph_function` 代替 `set_ftrace_filter`（见 [ftrace.rst#L2984-L3042](../../sdk/kernel-6.1/Documentation/trace/ftrace.rst#L2984-L3042)），例如 `echo ec_fsm_master_exec > set_graph_function`（主站状态机每次调度执行入口，见 [master.c#L1559](../master/master.c#L1559)），排查完用 `echo > set_graph_function` 清空。
> - **查看每列输出怎么读**：`function_graph` 输出格式通常为 `CPU号)  耗时(us) |  函数名() {`（例如文档示例中的 `0)   0.804 us    |        find_get_page();`，见 [ftrace.rst#L2999-L3006](../../sdk/kernel-6.1/Documentation/trace/ftrace.rst#L2999-L3006)），花括号 `{ ... }` 缩进越深表示调用栈越深。

1.tracer:function_graph+'ecrt_master_send:mod:ec_master' > set_ftrace_filter
只记录命中函数ecrt_master_send和运行时间
# tracer: function_graph
#
# CPU  DURATION                  FUNCTION CALLS
# |     |   |                     |   |   |   |
 1) + 18.666 us   |  ecrt_master_send [ec_master]();
 0) + 10.208 us   |  ecrt_master_send [ec_master]();
 1)   9.041 us    |  ecrt_master_send [ec_master]();
 0)   8.459 us    |  ecrt_master_send [ec_master]();
 1)   8.459 us    |  ecrt_master_send [ec_master]();
 0)   7.875 us    |  ecrt_master_send [ec_master]();
 1)   7.584 us    |  ecrt_master_send [ec_master]();

2.tracer:function_graph+ecrt_master_send > set_graph_function
# tracer: function_graph
#
# CPU  DURATION                  FUNCTION CALLS
# |     |   |                     |   |   |   |
 1)   1.750 us    |      ec_device_tx_data [ec_master]();
 1)               |      ec_device_send [ec_master]() {
 1)   2.625 us    |        igb_xmit_frame [ec_igb]();
 1) + 27.125 us   |        ec_debug_send [ec_master]();
 1) + 32.375 us   |      }
 1) + 35.875 us   |    } /* ec_master_send_datagrams [ec_master] */
 1) + 40.542 us   |  } /* ecrt_master_send [ec_master] */
 1)               |  ecrt_master_send [ec_master]() {
 1)   0.875 us    |    ec_master_inject_external_datagrams [ec_master]();
 1)               |    ec_master_send_datagrams [ec_master]() {
 1)   0.875 us    |      ec_device_tx_data [ec_master]();
 1)               |      ec_device_send [ec_master]() {
 1)   2.334 us    |        igb_xmit_frame [ec_igb]();
 1) + 27.709 us   |        ec_debug_send [ec_master]();

3.tracer:function + 'ecrt_master_send:mod:ec_master' > set_ftrace_filter
# tracer: function
#
# entries-in-buffer/entries-written: 1/1   #P:4
#
#                                _-------=> irqs-off/BH-disabled
#                               / _------=> need-resched
#                              | / _-----=> need-resched-lazy
#                              || / _----=> hardirq/softirq
#                              ||| / _---=> preempt-depth
#                              |||| / _--=> preempt-lazy-depth
#                              ||||| / _-=> migrate-disable
#                              |||||| /     delay
#           TASK-PID     CPU#  |||||||  TIMESTAMP  FUNCTION
#              | |         |   |||||||      |         |
        ethercat-2838    [000] ....1..   791.741132: ec_ioctl_master <-ec_ioctl_nrt
4.tracer:function + ecrt_master_send > set_graph_function
#注意：set_graph_function和set_ftrace_filter会同时开启，后者默认是*全部记录*，所以需要在后者中指定要追踪的模块
#set_graph_function会展开调用关系，而set_ftrace_filter登记白名单，这两个可以同时使用。

# tracer: function
#
# entries-in-buffer/entries-written: 79830/136217   #P:4
#
#                                _-------=> irqs-off/BH-disabled
#                               / _------=> need-resched
#                              | / _-----=> need-resched-lazy
#                              || / _----=> hardirq/softirq
#                              ||| / _---=> preempt-depth
#                              |||| / _--=> preempt-lazy-depth
#                              ||||| / _-=> migrate-disable
#                              |||||| /     delay
#           TASK-PID     CPU#  |||||||  TIMESTAMP  FUNCTION
#              | |         |   |||||||      |         |
   EtherCAT-IDLE-618     [001] ....1..  1479.036365: ec_master_inject_external_datagrams <-ecrt_master_send
   EtherCAT-IDLE-618     [001] ....1..  1479.036366: ec_master_send_datagrams <-ecrt_master_send
   EtherCAT-IDLE-618     [001] ....1..  1479.036366: ec_device_tx_data <-ec_master_send_datagrams
   EtherCAT-IDLE-618     [001] ....1..  1479.036367: ec_device_send <-ec_master_send_datagrams
   EtherCAT-IDLE-618     [001] ....1..  1479.036369: ec_debug_send <-ec_device_send
   EtherCAT-IDLE-618     [001] ....1..  1479.036375: ec_fsm_master_idle <-ec_master_idle_thread
   EtherCAT-IDLE-618     [001] ....1..  1479.036375: ec_master_nanosleep <-ec_master_idle_thread
       ktimers/1-29      [001] ...s113  1479.037420: ec_master_nanosleep_wakeup <-__hrtimer_run_queues
   EtherCAT-IDLE-618     [001] ....1..  1479.038572: ec_datagram_output_stats <-ec_master_idle_thread
   EtherCAT-IDLE-618     [001] ....1..  1479.038574: ecrt_master_receive <-ec_master_idle_thread
   EtherCAT-IDLE-618     [001] ....1..  1479.038574: ec_device_poll <-ecrt_master_receive
   EtherCAT-IDLE-618     [001] ....1..  1479.038576: ecdev_receive <-igb_clean_rx_irq
   EtherCAT-IDLE-618     [001] ....1..  1479.038577: ec_debug_send <-ecdev_receive

#### 档位 5：KGDB + DWARF4 内核源码级断点调试

当需要跟踪 `ec_master.ko` 内部状态机或变量时，可使用带 KGDB 与 DWARF4 调试信息的内核配合 `gdb-multiarch` 断点调试，完整流程见 [内核态 KGDB 指南](IGH_ETHERCAT_KGDB_GUIDE.md)：

1. 使用带 KGDB + DWARF4 的内核启动板卡，配置 `kgdboc`（`ttyFIQ0,1500000`）。
2. 触发断点前在板端读取 `/sys/module/ec_master/sections/` 下各节的加载地址。
3. 触发 SysRq `g` 进入 KGDB，在 PC 端 `gdb-multiarch` 中使用 `add-symbol-file` 导入未 strip 的 `ec_master.ko` 符号表。
4. **注意**：内核停在 KGDB 时 SSH 与周期发包均会冻结，建议在 `Active: no` 时断点，避免正在周期通信的从站因看门狗超时报错。


---

## 第二部分：ET1100 从站卡死 `INIT` 排查与 `PREOP` 复测实录

以下记录均通过主机侧 [board-ssh.sh](../../board-ssh.sh) 实机查询板端输出获得。

### 1. 故障现场：从站停留在 `INIT`（`Flag: E`）

#### 1.1 主站与链路状态（正常）

板端 `ethercat master` 显示主站侧工作正常、无丢包：

- `Master0`: `Phase: Idle`, `Active: no`, `Slaves: 1`
- `Main: 00:05:b7:00:b5:1c (attached)`: `Link: UP`, `Tx frames: 360165`, `Rx frames: 360164`, `Tx errors: 0`, `Lost frames: 0`, `Frame loss [%]: 0.0`
- `Distributed clocks`: `Reference clock: None`

#### 1.2 从站状态与错误日志

`ethercat slaves -v` 显示 Slave 0：

- `State: INIT`, `Flag: E`
- `Alias: 23205`
- `Identity`: `Vendor Id: 0x00000009`, `Product code: 0x26483059`, `Revision number: 0x00020111`
- `Order number` / `Device name`: `ET1100-EVB-SPI-V2`
- `DL information`: `Distributed clocks: yes, delay measurement only`
- `Mailboxes`: `Standard RX: 0x1000/128, TX: 0x1080/128`, `Supported protocols: CoE`

`dmesg`（已开启 `ethercat debug 1`）中记录到主站配置邮箱 SM0/SM1 并请求切到 `PREOP`，但从站一直未响应：

```text
[ 3191.877015] EtherCAT DEBUG 0-0: SM0: Addr 0x1000, Size 128, Ctrl 0x26, En 1
[ 3191.877020] EtherCAT DEBUG 0-0: SM1: Addr 0x1080, Size 128, Ctrl 0x22, En 1
[ 3191.877154] EtherCAT DEBUG 0-0: Assigning SII access to PDI.
[ 3194.877135] EtherCAT ERROR 0-0: Failed to set state PREOP: No response.
[ 3194.877151] EtherCAT 0: Bus scanning completed in 3171 ms.
```

#### 1.3 硬件寄存器与 SII EEPROM 根因定位

直接读取 ET1100 内部寄存器及 SII 头部前 16 字节后，发现两个叠加根因：

```text
=== reg 0x0120..0x0137 ===
0x01 0x00 0x00 0x00 ... 0x01 0x00 0x00 0x00 0x00 0x00 0x00 0x00
=== reg 0x0140..0x0153 (PDI ctrl/AL event) ===
0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00 0x00
=== reg 0x0220..0x0227 (AL Event) ===
0x11 0x00 0x00 0x00 0x00 0x00 0x00 0x00
=== reg 0x0500..0x0507 ===
0x01 0x00 0x41 0x18 0x98 0x01 0x00 0x00
=== SII header (0x0000..0x000f) ===
04 0f 03 44 0a 00 00 00 a5 5a 00 00 00 00 52 00
```

1. **根因 ①：SII EEPROM 配置区 CRC-8 校验失败，ET1100 禁用 PDI**
   - 寄存器 `0x0502..0x0503`（EEPROM Control/Status）读出 `0x41 0x18`（即 `0x1841`）：
     - **Bit 11 (`0x0800`) = 1**：ESC 配置区校验和错误（Checksum Error）。
     - **Bit 12 (`0x1000`) = 1**：EEPROM 加载未成功。
   - 按 EtherCAT SII 规范对前 14 字节（Word 0~6）使用 CRC-8（多项式 `0x07`、初值 `0xFF`、无输入输出反转）计算校验和，结果应为 **`0x5e`**，而 EEPROM Word 7 实际存储的是 **`0x52`**；同时 Byte 0 被写为 `0x04`（Digital I/O PDI），而设备标识为 `ET1100-EVB-SPI-V2`。
   - 由于 ESC 配置区校验失败，ET1100 上电未激活 PDI，导致 `0x0140..0x0153` 全为 `0x00`。
2. **根因 ②：MCU 侧未通过 PDI 处理 AL 状态机请求**
   - `0x0220..0x0227`（AL Event Request）读出 `0x11 0x00`（`0x0011`），表示 AL Control / SyncManager 事件一直挂在寄存器中未被外接 MCU 读走响应，`0x0120` 与 `0x0130` 均停在 `0x0001`（`INIT`）。

#### 1.4 处置方案

1. 确认并重烧 ET1100 评估板对应的 MCU 从站固件，检查 SPI 硬件模式跳线/拨码。
2. 烧写与硬件和固件匹配的 SII EEPROM（PDI Control 配置为 SPI Slave `0x05` 并保证 Word 7 CRC-8 正确），写完后给从站重新上电加载 EEPROM 配置区。

---

### 2. 修复后复测：进入健康 `PREOP`（`Flag: +`）

重新烧录 MCU 固件与 EEPROM 后再次在板端检测，核心指标全部恢复正常。

#### 2.1 修复前后关键状态对比

| 检查项目 | 修复前（10:19） | 修复后（11:23） | 说明 |
|---|---|---|---|
| 设备标识 | `ET1100-EVB-SPI-V2` (`0x26483059`) | `ET1100PB-2Axis CiA402 Sample Spi` (`0x36483054`) | 对应新固件与 ESI/EEPROM |
| 从站状态 / Flag | `State: INIT`, `Flag: E` | **`State: PREOP`**, **`Flag: +`** | 错误标志消除，正常就绪 |
| `0x0502..0x0503` | `0x1841`（CRC/加载错误） | **`0x0040`**（`0x40 0x00`） | Bit 11/12 错误位已全部清零 |
| `0x0140..0x0141` (PDI) | `0x00 0x00`（PDI 未激活） | **`0x05 0x0e`** | **SPI Slave 模式（`0x05`）已生效** |
| SII 头前 16 字节 | `04 0f 03 44 ... a5 5a ... 52 00` | `05 0e 00 cc 0a 00 00 00 00 00 00 00 00 00 e0 00` | 配置区加载正确 |
| `0x0120` / `0x0130` / `0x0134` | `0x0001` / `0x0001` / `0x0000` | `0x0002` / `0x0002` / `0x0000` | AL Control 与 Status 一致为 `PREOP` |
| `0x0300..0x0313` 错误计数 | 全 `0x00` | 全 `0x00` | 无链路/帧/PDI 错误计数 |
| 分布式时钟 (DC) | `yes, delay measurement only`（`Reference clock: None`） | **`yes, 64 bit`**（**`Reference clock: Slave 0`**） | 64-bit 系统时钟及参考时钟就绪 |
| 扫描耗时 | `3171 ms`（切 `PREOP` 超时） | **`81 ms`** | 迅速完成扫描并进入 `PREOP` |

#### 2.2 CoE 对象字典与默认 CiA402 CSV PDO 映射

复测 `dmesg` 显示主站成功通过 CoE 邮箱读取从站对象字典：

```text
[ 7186.382291] EtherCAT 0: Bus scanning completed in 81 ms.
[ 7186.382296] EtherCAT 0: Using slave 0 as DC reference clock.
[ 7186.385699] EtherCAT DEBUG 0-0: Now in PREOP.
[ 7189.491977] EtherCAT DEBUG 0-0: Fetched 40 SDOs and 148 entries.
```

板端 `ethercat pdos -p 0` 读出该 CiA402 CSV（Cyclic Synchronous Velocity）从站的同步管理器与默认 PDO 映射如下：

```text
SM0: PhysAddr 0x1000, DefaultSize  128, ControlRegister 0x26, Enable 1
SM1: PhysAddr 0x1080, DefaultSize  128, ControlRegister 0x22, Enable 1
SM2: PhysAddr 0x1100, DefaultSize    0, ControlRegister 0x64, Enable 1
  RxPDO 0x1602 "csv RxPDO"
    PDO entry 0x6040:00, 16 bit, "Control Word"
    PDO entry 0x60ff:00, 32 bit, "Target Velocity"
SM3: PhysAddr 0x1400, DefaultSize    0, ControlRegister 0x20, Enable 1
  TxPDO 0x1a02 "csv TxPDO"
    PDO entry 0x6041:00, 16 bit, "Status Word"
    PDO entry 0x6064:00, 32 bit, "Position Actual Value"
```

在主站处于 `Phase: Idle`、`Active: no` 时，从站稳定处于 `State: PREOP` 且 `Flag: +` 即为健康待机状态；后续通过用户态或内核态控制程序申请主站、配置 `0x1602`/`0x1a02` PDO 映射并激活循环任务后，即可继续向 `SAFEOP` → `OP` 迁移。

---

## 第三部分：`ethercat debug + dmesg` 逐行日志分析实战

如果只敲 `ethercat slaves` 看到从站停在 `INIT`，往往只知道“结果失败”，但不知道**主站走到哪一步卡住**。开启 `ethercat debug 1` 再看 `dmesg`，本质上是把主站状态机的每一步广播出来。

### 1. 标准操作四步法

建议开两个终端（或一个串口 + 一个 SSH）：

```bash
# ① 终端 A：实时查看 EtherCAT 日志，保留启动后的秒数，便于算耗时。
dmesg -w | grep -iE "EtherCAT|ec_igb"
# 如果想看板卡日期和时刻，把上面的 dmesg -w 换成 dmesg -wT。
# 如果在串口上看不到 DEBUG 行，先临时放开控制台级别：dmesg -n 8

# ② 终端 B：开启主站 1 级调试
ethercat debug 1

# ③ 终端 B：触发你想观察的事件（例如重新扫描从站、插拔网线、或运行控制程序）
ethercat rescan

# ④ 排查结束后关闭，避免长期占满 dmesg 环形缓冲区
ethercat debug 0
```

> **选 1 还是选 2？**
> - **`ethercat debug 1`（日常 95% 排障用它）**：输出链路变化、扫描阶段、SII 分类、SM/FMMU 配置、状态机迁移、SDO 字典拉取及报错细节。
> - **`ethercat debug 2`（抓底层报文才短时开启）**：[master.c](../master/master.c#L1018-L1120) 会打印 `Adding datagram 0x..`、`frame size`、发送帧耗时等逐帧调试信息，高频发包时会瞬间刷屏，只建议复现几秒后立刻 `ethercat debug 0`。

---

### 2. 看懂 `dmesg` 的三个核心抓手

拿到一段日志后，不用一行行硬背，重点抓三件事：

1. **看前缀定层级**：
   - `ec_igb ... ecm0:` → 底层网卡驱动（速率、双工、PHC、链路中断）。
   - `EtherCAT <M>:` → 第 `M` 号主站全局事件（`Link state`、总扫描时间、DC 参考时钟）。
   - `EtherCAT DEBUG <M>-<S>:` → 第 `M` 号主站正在处理第 `S` 号从站的状态机动作（只在 `debug >= 1` 时出现）。
   - `EtherCAT ERROR <M>-<S>:` → 明确报错行。
2. **先认时间戳，再算耗时**。

   - `dmesg` 或 `dmesg -w` 显示内核启动后的相对秒数，例如 `[ 3191.705024]`。下文的日志分析用这种格式。用两条相关日志的秒数相减，例如 `3194.877 - 3191.877 ≈ 3.000` 秒，再结合请求和超时日志缩小排查范围。
   - `dmesg -T` 或 `dmesg -wT` 把时间戳换算成板卡系统时钟的日期和时刻。下面是板卡实际输出。这个格式只显示到秒，适合查某个时刻的日志。若板卡系统时间未校准，显示日期也会偏离实际日期。

   ```text
   [Fri Jan  1 20:03:06 2021] EtherCAT DEBUG 0-0: Fetched 40 SDOs and 148 entries.
   ```

3. **看“报错前最后一条 `DEBUG`”**：未开 `debug 1` 时你只能看到 `Failed to set state PREOP: No response.`；开了 `debug 1` 后，紧贴在报错前面的 `SM0/SM1`、`Assigning SII access to PDI` 会直接告诉你**主站已经做完了哪些前置动作、正卡在哪条报文上**。

---

### 3. 逐段拆解本次实测 `dmesg`（故障 vs 正常对照）

下面以第二部分中同一套 RK3568 主站先后两次接入 ET1100 的完整实测 `dmesg` 为例，按时间线逐段分析。

#### 阶段 A：模块加载、链路 UP 与拓扑测距

```text
[    9.571746] EtherCAT 0: Starting EtherCAT-IDLE thread.
[    9.590026] ec_igb 0000:01:00.0: added PHC on ecm0
...
[ 2840.797652] EtherCAT 0: Master debug level set to 1.
[ 3191.705024] ec_igb 0000:01:00.0 ecm0 (uninitialized): hw->fc.current_mode = 3
[ 3191.705396] ec_igb 0000:01:00.0 ecm0 (uninitialized): 100 Mbs, 
[ 3191.705400] ec_igb 0000:01:00.0 ecm0 (uninitialized): Full Duplex
[ 3191.705411] EtherCAT 0: Link state of ecm0 changed to UP.
[ 3191.706548] EtherCAT 0: 1 slave(s) responding on main device. Re-scanning on next possibility.
[ 3191.706559] EtherCAT 0: Slave states on main device: INIT.
[ 3191.706562] EtherCAT 0: Re-scanning now.
[ 3191.706618] EtherCAT DEBUG 0: Sending broadcast-write to measure transmission delays on main link.
[ 3191.706662] EtherCAT DEBUG 0: 1 slaves responded to delay measuring on main link.
```

**怎么读这一段**：

- `Master debug level set to 1.` 确认 `ethercat debug 1` 已生效。
- `100 Mbs, Full Duplex` + `Link state of ecm0 changed to UP.` + `1 slave(s) responding`（仅用 1.1 ms）：说明**物理层网线、I210 PHY 协商、ET1100 供电与硬件链路完全正常**，从站 ESC 芯片能正常收发广播帧。
- 若连这一步都没出现，应先查网线、网卡驱动挂载和从站电源，无需再往后查 SDO/PDO。

#### 阶段 B：扫描 SII EEPROM 与判定 DC 能力

```text
[ 3191.706667] EtherCAT 0: Scanning bus.
[ 3191.706668] EtherCAT DEBUG 0: Scanning slave 0 on main link.
[ 3191.706816] EtherCAT DEBUG 0-0: Slave has no System Time register; delay measurement only.
[ 3191.706892] EtherCAT DEBUG 0-0: Assigning SII access to EtherCAT.
[ 3191.706933] EtherCAT DEBUG 0-0: Determining SII size.
[ 3191.707728] EtherCAT DEBUG 0-0: Found category type 10 with size 144. Proceeding to offset 210.
...
[ 3191.712976] EtherCAT DEBUG 0-0: Found category type 60 with size 24. Proceeding to offset 408.
[ 3191.876150] EtherCAT DEBUG 0-0: Slave announces to support CoE.
[ 3191.876631] EtherCAT DEBUG 0-0: Unknown category type 0x003C.
```

**怎么读这一段**：

- `Assigning SII access to EtherCAT.`：主站先把 EEPROM 控制权切到 EtherCAT 侧，读取 SII 各类 Category（`10` 字符串、`30` 通用信息、`40/41` FMMU/SM、`50/51` Tx/RxPDO、`60` DC 等），耗时约 170 ms，说明 **SII 读取通路本身是通的**。
- **排障线索 ①**：`Slave has no System Time register; delay measurement only.` —— 提示此时从站未启用完整的 DC 系统时间寄存器（对比修复后复测时输出 `Using slave 0 as DC reference clock.`）。
- `Slave announces to support CoE.`：非常关键的一句——主站看到从站声明支持 CoE 邮箱，因此下一步**必须把从站从 `INIT` 切到 `PREOP`**，才能继续通过邮箱读取对象字典（SDO）和动态 PDO 映射。

#### 阶段 C：关键分叉点——切状态 `INIT → PREOP`（失败 vs 正常对比）

**故障日志（卡死 3 秒后超时）：**

```text
[ 3191.876641] EtherCAT DEBUG 0-0: Slave is not in the state to do mailbox com (INIT), setting to PREOP.
[ 3191.876645] EtherCAT DEBUG 0-0: Configuring...
[ 3191.876841] EtherCAT DEBUG 0-0: Now in INIT.
[ 3191.876845] EtherCAT DEBUG 0-0: Clearing FMMU configurations...
[ 3191.876919] EtherCAT DEBUG 0-0: Clearing sync manager configurations...
[ 3191.877010] EtherCAT DEBUG 0-0: Configuring mailbox sync managers...
[ 3191.877015] EtherCAT DEBUG 0-0: SM0: Addr 0x1000, Size 128, Ctrl 0x26, En 1
[ 3191.877020] EtherCAT DEBUG 0-0: SM1: Addr 0x1080, Size 128, Ctrl 0x22, En 1
[ 3191.877154] EtherCAT DEBUG 0-0: Assigning SII access to PDI.
[ 3194.877135] EtherCAT ERROR 0-0: Failed to set state PREOP: No response.   <-- ★ 时间戳跳变 +3.000s ★
[ 3194.877151] EtherCAT 0: Bus scanning completed in 3171 ms.
[ 3194.877156] EtherCAT 0: No DC reference clock found.
```

**正常日志（重烧固件与 EEPROM 后，0.6 ms 瞬间过关）：**

```text
[ 7186.384480] EtherCAT DEBUG 0-0: Changing state from PREOP to PREOP (forced).
[ 7186.384490] EtherCAT DEBUG 0-0: Configuring...
[ 7186.384687] EtherCAT DEBUG 0-0: Now in INIT.
[ 7186.384692] EtherCAT DEBUG 0-0: Clearing FMMU configurations...
[ 7186.384806] EtherCAT DEBUG 0-0: Clearing sync manager configurations...
[ 7186.384900] EtherCAT DEBUG 0-0: Clearing DC assignment...
[ 7186.384976] EtherCAT DEBUG 0-0: Configuring mailbox sync managers...
[ 7186.384981] EtherCAT DEBUG 0-0: SM0: Addr 0x1000, Size 128, Ctrl 0x26, En 1
[ 7186.384986] EtherCAT DEBUG 0-0: SM1: Addr 0x1080, Size 128, Ctrl 0x22, En 1
[ 7186.385075] EtherCAT DEBUG 0-0: Assigning SII access to PDI.
[ 7186.385699] EtherCAT DEBUG 0-0: Now in PREOP.                             <-- ★ 仅用 0.624 ms ★
[ 7186.385707] EtherCAT DEBUG 0-0: Assigning SII access back to EtherCAT.
[ 7186.385748] EtherCAT DEBUG 0-0: Finished configuration.
[ 7186.385754] EtherCAT DEBUG 0-0: Ready for requests.
```

**结合源码看懂为什么报错、以及下一步怎么查**：

- 查看 [fsm_slave_config.c](../master/fsm_slave_config.c#L628-L731)，打印 `Assigning SII access to PDI.`（写寄存器 `0x0500` 把 SII 还给从站 PDI）之后，紧接着就会调用 `ec_fsm_change_start(..., EC_SLAVE_STATE_PREOP)` 向从站 ESC 寄存器 `0x0120`（AL Control）写入目标状态 `PREOP`。
- 故障日志在这里从 `3191.877154` 停顿了 **3.000 秒** 到 `3194.877135`，并报 `Failed to set state PREOP: No response.`。对照 [fsm_change.c](../master/fsm_change.c#L228-L236) 与 [datagram.c](../master/datagram.c#L602-L608) 可知：这表示主站在 `3 * HZ`（3 秒）内反复用 `fpwr` 写 `0x0120`，但从站返回的 **`working_counter == 0`**（写 `0x0120` 报文没有得到从站确认）！
- 于是嫌疑立刻从“主站/网线”精确缩小到**从站 ESC 自身接口与 PDI 状态**——紧接着用 `ethercat reg_read -p 0` 查 `0x0502`（发现 `0x1841` EEPROM CRC 错误）和 `0x0140`（发现 `0x00` PDI 未激活），问题当场水落石出。

> **拓展对照：`fsm_change` 常见三种切状态报错在 `dmesg` 里的区别**（源码见 [fsm_change.c](../master/fsm_change.c#L228-L348)）：
> 1. **`Failed to set state <STATE>: No response.`**（[fsm_change.c#L228-L236](../master/fsm_change.c#L228-L236)）：写 `0x0120` 时 `WKC == 0` 持续 3 秒 → 重点查从站掉电/断线、ESC EEPROM/PDI 初始化异常（如本次 `0x0502 = 0x1841`）。
> 2. **`Timeout after <N> ms while setting state <STATE>.`**（[fsm_change.c#L339-L348](../master/fsm_change.c#L339-L348)）：写 `0x0120` 成功（`WKC == 1`），但轮询 `0x0130` 一直没变化 → ESC 收到了请求，重点查从站 MCU 固件是否卡死或未轮询 PDI 中断/AL Control。
> 3. **`Failed to set <STATE> state, slave refused state change (...).`**（[fsm_change.c#L327-L334](../master/fsm_change.c#L327-L334)）：从站主动拒绝并置 Error 位 → 紧跟着看主站读出的 AL Status Code，常见于 SM 长度/地址与固件期望不匹配、PDO 映射错误或未送有效周期同步信号。

#### 阶段 D：扫描收尾（PDO 读取）与随后拉取 CoE 对象字典、手动请求

```text
# 1) 扫描末尾读出 CoE 动态 PDO 映射（紧接在第一次扫描进 PREOP 之后）：
[ 7186.382221] EtherCAT DEBUG: 00 30 43 02 1A 02 20 00 64 60 
[ 7186.382236] EtherCAT DEBUG 0-0: Uploaded data:
[ 7186.382238] EtherCAT DEBUG: 20 00 64 60 
[ 7186.382246] EtherCAT DEBUG 0-0: PDO entry 0x6064:00, 32 bit, "???".
[ 7186.382287] EtherCAT DEBUG 0-0: Reading of PDO configuration finished.
[ 7186.382291] EtherCAT 0: Bus scanning completed in 81 ms.
[ 7186.382296] EtherCAT 0: Using slave 0 as DC reference clock.

# 2) 阶段 C 的强制配置回 PREOP（7186.384~7186.385）完成约 3 秒后，空闲线程后台拉取 SDO 字典：
[ 7189.386299] EtherCAT DEBUG 0-0: Fetching SDO dictionary.
[ 7189.491977] EtherCAT DEBUG 0-0: Fetched 40 SDOs and 148 entries.

# 3) 用户执行 ethercat reg_read 等命令时的异步寄存器请求：
[ 7364.715854] EtherCAT DEBUG 0-0: Processing register request...
[ 7364.716947] EtherCAT DEBUG 0-0: Register request successful.
```

**怎么读这一段**：

- `00 30 43 02 1A 02 20 00 64 60` 与 `Uploaded data: 20 00 64 60`：CoE 读取动态 PDO 映射（小端序 `64 60` 对应索引 `0x6064` 子索引 `0x00`、长度 `0x20` = 32 bit），证明 **SM0/SM1 邮箱通信完全打通**。
- `Bus scanning completed in 81 ms.` 与 `Fetched 40 SDOs and 148 entries.`：整个扫描加字典读取行云流水，没有报错与超时。
- `Processing register request...` → `Register request successful.`：每次执行 `ethercat reg_read` 也会留下一组请求日志，方便确认手动诊断命令是否真正发到总线并收到回包。
