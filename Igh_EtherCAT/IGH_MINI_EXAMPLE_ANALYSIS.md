# IgH EtherCAT `examples/mini` 代码解析

本文面向 Linux 和 IgH EtherCAT 初学者。第一次阅读可以先看 §2.4 的 Linux 术语，再按 §5 走一遍模块的生命周期。[mini.c](ethercat/examples/mini/mini.c) · [上游 README](ethercat/examples/mini/README)

---

## 0. 先说结论

1. **`mini` 是一个内核模块（`ec_mini.ko`），不是普通的用户态程序。** 它用 `insmod` 加载，运行在内核里，靠内核定时器周期性工作。
2. 它的骨架只有 **五件事**：申请主站 → 建域并配置从站 → 注册 PDO 条目 → 激活主站 → 周期循环（收 → 处理 → 写 → 发）。理解了这五步，就理解了整个 IgH 应用的通用结构。
3. 默认配置以三个 Beckhoff 从站为目标，用 EL2004 的四个数字输出交替显示两组位图。EL3152 和 EL4102 的模拟量条目也会注册到域，但默认周期函数没有读取模拟量输入，也没有主动写入模拟量输出。RK3568 上的 `digital_io` 要按其身份和映射适配，见 §8。
4. 代码中大量 `#if` 宏是**功能开关**，关掉某个宏就能看清最核心的部分。

---

## 1. 它是什么，和 `ec-io-test` 有什么不同

本项目里有两种写 IgH 应用的方式，`mini` 和 `ec-io-test` 恰好代表了它们：

| 对比项 | `examples/mini/mini.c`（本文） | 本项目 `ec-io-test.c` |
|---|---|---|
| 运行位置 | Linux **内核**（`insmod` 加载） | Linux **用户空间**（普通可执行程序） |
| 周期驱动 | 内核**定时器**（`struct timer_list`，按 jiffies 触发） | 用户程序的 `clock_nanosleep` 绝对时间睡眠 |
| 主站访问 | 直接调用内核内的 `ecrt_*` 函数 | 通过 `/dev/EtherCAT0` 和 `libethercat.so` 访问 |
| 过程数据内存 | 用 `kmalloc` 分配，再交给主站（外部内存） | 用主站提供的内存（`ecrt_domain_data()`） |
| 并发保护 | `spinlock`（内核自旋锁） | 单线程，不需要锁 |
| 从站 PDO 配置 | 显式配置 SyncManager/PDO 表（`ecrt_slave_config_pdos`） | 只注册 PDO 条目，依赖从站默认映射 |
| 适用场景 | 学习 API、内核态实验、理解 IgH 的内部调用顺序 | 应用开发、调试、需要方便地改参数 |

### 1.1 能实现同样的功能吗？在 IgH 中处于同一层吗？

**在 IgH 架构中，两者都属于主站应用。** 它们都申请主站 0、配置从站、注册 PDO 条目、激活主站，并周期交换过程数据。发送 EtherCAT 帧、管理总线和推进从站状态由两者共同使用的 IgH 主站核心负责。这里的「同一层」指软件架构中的应用角色。Linux 执行环境分别是内核态和用户态。主站 0 同一时刻只能被一个应用申请，因此应分别运行这两个示例。

**对于周期 PDO 读写，可以实现同样的功能。** 接到同样的从站后，两种应用都可以读取同一个输入条目、向同一个输出条目写入相同的值。要得到相同的总线行为，还要匹配从站位置和身份、PDO 映射、周期以及输出逻辑。默认代码分别演示了不同的操作：

| 示例 | 当前代码的实际行为 |
|---|---|
| `mini.c` | 面向 Beckhoff 从站，名义周期为 10 ms。注册模拟量条目，并让 EL2004 的四路数字输出在两组位图间切换。 |
| `ec-io-test.c` | 面向 `digital_io` 或 LAN9252，默认周期为 1 ms。读取输入、写入计数值或流水灯位图，并统计域 WC 及周期抖动。 |

例如要在 RK3568 上让 `mini` 模拟 `ec-io-test -s counter` 的 PDO 行为，可以先按 §8 改为位置 0 的 `digital_io`，注册 `0x7010:00` 输出和 `0x6000:00` 输入，再实现相同的计数更新规则。定时器和线程的实际抖动仍需分别测量。[mini 周期函数](ethercat/examples/mini/mini.c#L309) · [ec-io-test 周期循环](ec-io-test.c#L342)

### 1.2 ecrt_* 函数来自哪里？用户态能调用吗？

**板卡上的内核版 `ecrt_*` 由 IgH 的 `ec_master.ko` 提供。** IgH 源码用 `EXPORT_SYMBOL()` 把这些函数公开给其他内核模块。例如 `ecrt_request_master()` 定义并导出于 `ethercat/master/module.c`。加载 `ec_mini.ko` 时，Linux 模块加载器把它引用的 `ecrt_*` 符号解析到已加载的 `ec_master.ko`。板上的 `ethercat.service` 会加载主站模块以及负责 I210 的 `ec_igb.ko`。Linux 提供模块加载、定时器和设备文件等基础机制，IgH 提供 EtherCAT API。[内核函数定义](ethercat/master/module.c#L613) · [符号导出](ethercat/master/module.c#L675)

**用户态 C 程序可以用 `ecrt_*` 中公开给用户态的接口。** 源码包含 `ecrt.h`，编译链接 IgH 的 `libethercat`，运行时通过板上的 `/dev/EtherCAT0` 访问同一个主站。头文件声明函数和数据结构，库提供用户态实现。库用 `ioctl`（设备控制系统调用）把操作交给内核，并用 `mmap`（内存映射）让进程访问域的过程数据缓冲区。[打开设备](ethercat/lib/common.c#L64) · [激活与映射](ethercat/lib/master.c#L559)

```text
内核态 ec_mini.ko     → ec_master.ko 导出的 ecrt_* 函数  ┐
                                                          ├→ IgH 主站 → 网卡驱动 → 从站
用户态 ec-io-test    → libethercat → /dev/EtherCAT0      ┘
```

| API 作用域 | 例子 | 调用方式 |
|---|---|---|
| 内核态、用户态均可用 | `ecrt_request_master()`、`ecrt_master_activate()`、`ecrt_master_send()`、`ecrt_domain_data()` | 内核模块调用导出的符号。用户程序调用 `libethercat` 里的同名接口。 |
| 仅内核态 | `ecrt_master_callbacks()`、`ecrt_domain_external_memory()` | 头文件在 `#ifdef __KERNEL__` 内声明。它们用于注册内核收发回调，或把内核中的缓冲区交给域。 |

以 `ecrt_master_send()` 为例，`mini` 直接调用主站模块里的实现。`ec-io-test` 调用库里的同名函数，由库向设备文件发出 `EC_IOCTL_SEND`，内核处理后调用同一个主站发送函数。[用户态封装](ethercat/lib/master.c#L645) · [内核 ioctl 处理](ethercat/master/ioctl.c#L2091)

#### libethercat 没有同名函数时怎么办？

用户进程无法直接调用 `ec_master.ko` 中的 C 函数。`EXPORT_SYMBOL()` 只让其他内核模块能够解析该符号。普通用户程序如果调用一个外部函数，链接时需要用户态库或目标文件提供实现。手动补上函数声明也不会生成实现，通常会在链接时报 `undefined reference`。

有没有同名封装，和设备是否提供这项操作，可以分别检查：

- **设备有对应的 ioctl**。即使当前 `libethercat` 版本没有同名函数，用户程序仍可使用已有的其他公开接口，或按匹配版本的设备接口自行发出 `ioctl()`。还要满足访问权限、主站申请状态和参数格式等要求。由内核的处理函数决定怎样执行操作。[IgH ioctl 定义](ethercat/master/ioctl.h#L50) · [发送操作的权限检查](ethercat/master/ioctl.c#L2076)
- **设备没有暴露对应操作**。例如 IgH 的内核收发回调接收的是供内核执行的函数指针，`ecrt_master_callbacks()` 属于内核模块接口。用户进程要实现相应需求，应使用已有的用户态能力，或由内核模块新增明确的用户态入口。[回调的声明](ethercat/include/ecrt.h#L738)

### 1.3 ioctl 和回调分别是什么？

**`ioctl()` 是应用向内核发出设备请求的一种系统调用。** 以 `ioctl(fd, EC_IOCTL_SEND, NULL)` 为例，`fd` 是打开 `/dev/EtherCAT0` 时拿到的文件描述符，也就是这个进程用来引用已打开设备的整数。`EC_IOCTL_SEND` 是 IgH 定义的请求编号，表示让当前主站发送已排队的数据。第三个参数可以携带请求所需的数据，这条请求用 `NULL`。内核根据设备和请求编号查找处理函数，检查该进程是否已申请主站，执行操作，再返回结果。[请求编号](ethercat/master/ioctl.h#L98) · [发送处理函数](ethercat/master/ioctl.c#L2076)

**回调是提前登记、稍后由另一段代码调用的函数。** `mini` 用 `ecrt_master_callbacks()` 登记 `send_callback` 和 `receive_callback`。启用 EoE（通过 EtherCAT 传送以太网帧）且有 EoE 接口打开时，IgH 的 EoE 线程可以调用它们。`send_callback()` 会获取与周期任务共用的锁，再调用 `ecrt_master_send_ext()`。`ec_mini.ko` 和 IgH 主站模块都在内核态，所以这里从登记到执行都在内核里。[登记回调](ethercat/examples/mini/mini.c#L404) · [调用回调](ethercat/master/master.c#L1768)

**用户态收到内核通知后，也可以执行自己的回调。** 常见做法是应用的事件循环用 `poll()` 等待一个支持通知的文件描述符。内核报告事件就绪并让等待返回，随后由**用户态事件循环**调用应用注册的函数。此处的 `poll()` 是 Linux 通用机制的例子。当前 `ec-io-test` 由自己的周期循环调用 IgH 接口，并未向主站登记内核收发回调。

---

## 2. 目录与构建、运行

### 2.1 目录内容

```text
examples/mini/
├── mini.c            ← 本文解析的源码
├── README            ← 官方说明：怎么编、怎么跑
├── Makefile(.am/.in) ← 用户态 Makefile 模板（本例实际用 kernel 构建）
├── Kbuild(.in)       ← 内核构建描述：声明 ec_mini 由 mini.o 编成
├── ec_mini.ko        ← 已编译的内核模块（说明本目录曾经编译过）
└── …（其余 .o、.cmd、modules.order 是编译中间产物）
```

### 2.2 官方的使用方法（来自 README）

```bash
make modules          # 编译内核模块（需要内核源码树）
insmod ec_mini.ko     # 加载模块
dmesg | tail          # 观察日志：这个模块只通过 printk 输出信息
```

板端可用 `uname -r` 查看运行的内核版本，用 `modinfo -F vermagic ec_mini.ko` 查看模块的版本标记。本板使用 `6.1.99-rt36-rk356x`。还要确保模块针对匹配的内核配置和符号表构建，详见[构建指南](IGH_ETHERCAT_BUILD_GUIDE.md)。

### 2.3 README 没说的一点

`ec_mini.ko` 引用 `ec_master.ko` 导出的 `ecrt_*` 内核符号。如果依赖模块未加载，直接 `insmod` 可能在解析符号时失败，初始化函数还未执行。若依赖模块已加载，但主站 0 未就绪或已被其他应用占用，`init_mini_module()` 才会在申请主站时打印 `Requesting master 0 failed.`。

### 2.4 读代码前先认识这些 Linux 概念

| 概念 | 在本例中的含义 |
|---|---|
| 内核态与用户态 | 内核管理硬件、内存和任务调度。`ec_mini.ko` 加载后在内核态运行，直接调用内核中的 IgH API。终端里的 `ethercat` 和 `ec-io-test` 是用户态程序，经字符设备 `/dev/EtherCAT0` 访问主站。 |
| 进程、线程与设备文件 | 普通程序启动后由操作系统创建进程，进程中的线程负责执行代码。`/dev/EtherCAT0` 是主站暴露的字符设备，用户态 IgH 库通过 `ioctl`（设备控制系统调用）向内核传递配置和控制命令。 |
| 内核模块与内核驱动 | `.ko` 是可装入运行中内核的模块文件。`ec_mini.ko` 是示例应用模块，`ec_master.ko` 提供主站功能，`ec_igb.ko` 驱动本板的 I210 网卡。 |
| 源码、Kbuild 与交叉编译 | `mini.c` 是 C 源码。`Kbuild` 指定由 `mini.o` 链接成 `ec_mini.ko`。用 x86-64 PC 编译、在 ARM64 板卡运行，称为交叉编译。模块还须匹配目标内核的版本、配置和导出符号。 |
| 加载与卸载 | `insmod ./ec_mini.ko` 按文件加载模块，`rmmod ec_mini` 按模块名卸载，`lsmod` 查看已加载的模块。加载和卸载通常需要 root 权限。`module_init` 和 `module_exit` 注册这两个时机由内核调用的函数。 |
| 内核日志 | `printk()` 写入内核日志缓冲区。`dmesg` 用于读取它，`dmesg -w` 用于持续查看。源码里的 `PFX` 让示例日志以 `ec_mini:` 开头。 |
| 定时器与回调 | 回调是交给框架在特定时机调用的函数。`timer_setup()` 把 `cyclic_task()` 登记给内核定时器。定时器到期时，内核调用它。这个模块没有为周期逻辑创建独立的线程。 |
| 内存、指针与偏移 | `kmalloc()` 分配内核内存，`kfree()` 释放。`domain1_pd` 是域数据的起始指针，`off_dig_out` 是字节偏移，相加得到输出所在地址。 |
| 并发与锁 | 定时器回调与 IgH 的 EoE 内核线程可能访问同一主站。`master_spinlock` 让这些代码段轮流进入临界区，也就是访问共享状态的一小段代码。 |

术语可以结合源码末尾的入口来记。`module_init(init_mini_module)` 指定加载入口，`module_exit(cleanup_mini_module)` 指定卸载入口。模块通过这些入口和定时器回调完成工作。[模块入口与元数据](ethercat/examples/mini/mini.c#L546)

---

## 3. 整体架构

### 3.1 分层视图

```text
┌─────────────────────────────────────────────────────────────┐
│ 应用层：ec_mini.ko（mini.c）                                  │
│   • 定时器回调 cyclic_task()，每 10 ms 执行一次               │
│   • 读写过程数据、检查状态、打印日志                           │
├─────────────────────────────────────────────────────────────┤
│ IgH 主站 API（ecrt.h）                                       │
│   ecrt_request_master / ecrt_master_slave_config /           │
│   ecrt_domain_* / ecrt_master_activate / ecrt_master_send …  │
├─────────────────────────────────────────────────────────────┤
│ IgH 主站核心：ec_master.ko                                    │
│   状态机、报文收发、域与 FMMU 管理、总线扫描                   │
├─────────────────────────────────────────────────────────────┤
│ 网卡 EtherCAT 驱动：ec_igb.ko（本板）/ 其他 ec_*.ko            │
├─────────────────────────────────────────────────────────────┤
│ 网卡硬件 ── EtherCAT 网线 ── 从站                              │
└─────────────────────────────────────────────────────────────┘
```

**应用层只和主站 API 打交道**，不直接碰网卡和报文。这是 IgH 的基本设计：应用决定"要交换什么数据"，主站负责"怎么把它送上总线"。

### 3.2 一个模块的生命周期

```text
insmod ec_mini.ko
   │
   ├─ init_mini_module()        ← 只执行一次：申请主站、建域、配从站、注册 PDO、激活
   │      └─ 启动定时器
   │
   ├─ cyclic_task()  × 每 10 ms  ← 定时器反复调用：收 → 处理 → 写 → 发 → 重新排定时器
   │
rmmod ec_mini
   │
   └─ cleanup_mini_module()     ← 停定时器 → 释放内存 → 释放主站
```

---

## 4. 必须先懂的 9 个概念

### 4.1 主站（master）

`ec_master_t *master`。对应 `ethercat master` 看到的那个 `Master0`。一个主站 = 一张被 IgH 接管的网卡 + 一套总线状态机。应用通过 `ecrt_request_master(0)` **借用**它（编号 0 对应 `ethercat.conf` 里的 `MASTER0_DEVICE`），用完用 `ecrt_release_master()` **归还**。

> 同一时间只能有一个应用拿到主站 0。`ec-io-test` 运行时，`mini` 就拿不到，反之亦然。

### 4.2 从站配置（slave config）

`ec_slave_config_t *sc`。它代表"**我希望总线上某个位置的某种从站，按我的方式配置**"。用 `ecrt_master_slave_config()` 获得：

```c
sc_ana_in = ecrt_master_slave_config(master, AnaInSlavePos, Beckhoff_EL3152);
```

`AnaInSlavePos` 展开为 `0, 2`。`alias = 0` 表示按总线绝对位置寻址，`position = 2` 是从零计数的第 3 个从站。传入非零别名时，位置就从该别名所在的从站开始计数。`Beckhoff_EL3152` 展开为厂商 ID `0x00000002` 和产品码 `0x0c503052`。

```c
sc_ana_in = ecrt_master_slave_config(master, 0, 2, 0x00000002, 0x0c503052);
```

IgH 为应用创建或查找配置对象，并尝试将它绑定到扫描到的物理从站。位置空缺或身份不匹配时，绑定失败，但此次创建的配置对象仍可能返回有效指针。在线和运行状态要用 `ecrt_slave_config_state()` 中的 `online`、`operational` 再确认。已有配置的厂商 ID 或产品码与新请求冲突、内存分配失败等情况，才会让这里返回 `NULL`。[创建配置](ethercat/master/master.c#L2566) · [绑定从站](ethercat/master/slave_config.c#L254)

### 4.3 PDO 与 PDO 条目（PDO entry）

- **PDO（过程数据对象）**：一组数据项的集合，例如"通道 1 状态 + 通道 1 数值"。
- **PDO 条目（entry）**：PDO 里的一个数据项，由 **索引:子索引 + 位宽** 确定，例如 `0x3101:02` 是 16 位的数值。

在 `mini.c` 里，PDO 条目用 `ec_pdo_entry_info_t` 描述：

```c
{0x3101, 2, 16},   // 索引 0x3101，子索引 2，16 位
```

### 4.4 SyncManager（同步管理器，简称 SM）

从站内部管理过程数据缓冲区的单元。每个 SM 有方向（输出 = 主站写，输入 = 主站读）和一组映射到它上面的 PDO。`mini.c` 中用 `ec_sync_info_t` 描述：

```c
{2, EC_DIR_OUTPUT, 2, el4102_pdos},   // SM2 方向=输出，挂 2 个 PDO
{3, EC_DIR_INPUT},                     // SM3 方向=输入，不挂 PDO
{0xff}                                 // 结束标记
```

这张表的意思是：**"把 `el4102_pdos` 这两个 PDO 放到 SM2 里，SM2 是输出方向"**。`{0xff}` 是数组结束标志，必须写上。

> 对照本板 `ethercat pdos` 的输出：counter 从站是 SM2（输出）和 SM3（输入）；LAN9252 是 SM0 和 SM1。SM 编号因从站而异，**一定要以 `ethercat pdos` 为准**。

### 4.5 域（domain）与过程数据映像

`ec_domain_t *domain1`。域是**一块连续的过程数据内存的管理者**。应用把"我要的每个 PDO 条目"注册到域里，主站据此为每个从站算出数据在域中的位置（offset），并用 FMMU 把域的逻辑地址映射到从站硬件。

可以把域想象成一个"字节数组"：

```text
域 domain1 （大小由 ecrt_domain_size() 给出）
┌──────────┬──────────┬──────────┬──────────┐
│ off_ana_in│ ...      │ off_ana_out│ off_dig_out │
└──────────┴──────────┴──────────┴──────────┘
  应用写/读的是这块内存里的某个字节，主站负责把它搬到/搬自从站
```

### 4.6 PDO 注册表（`ec_pdo_entry_reg_t`）

这是把"从站的某个条目"和"域里的某个偏移"绑在一起的结构。字段顺序（源自 `ethercat/include/ecrt.h`）：

| 字段 | 含义 | `mini.c` 中的例子 |
|---|---|---|
| `alias` | 从站别名，0 = 不用 | `0`（来自 `AnaInSlavePos` 的第一个数） |
| `position` | 环上位置 | `2`（来自 `AnaInSlavePos` 的第二个数） |
| `vendor_id` | 厂商 ID | `0x00000002` |
| `product_code` | 产品码 | `0x0c503052` |
| `index` | PDO 条目索引 | `0x3101` |
| `subindex` | PDO 条目子索引 | `2` |
| `offset` | 结果：该条目在域中的字节偏移，由主站写入 | `&off_ana_in` |
| `bit_position` | 位偏移（0–7），可选 | 省略（为 NULL）；要求条目按字节对齐 |

数组以 `{}` 结束（`ecrt.h` 要求以 index 为 0 的空结构结束）。

### 4.7 外部内存（external memory）

默认情况下，域的内存由主站分配，应用用 `ecrt_domain_data()` 拿指针。`mini.c` 设置 `EXTERNAL_MEMORY 1`，改为**自己用 `kmalloc` 分配**，再用 `ecrt_domain_external_memory()` 交给主站：

```c
domain1_pd = kmalloc(size, GFP_KERNEL);
ecrt_domain_external_memory(domain1, domain1_pd);
```

两种方式读写数据的代码写法完全一样（都用 `domain1_pd + offset`）。区别在于**谁负责分配和释放内存**。

### 4.8 周期任务与定时器

`mini.c` 用 `struct timer_list` 描述内核定时器。初始化函数运行在加载模块的进程上下文，可以分配内存和等待。周期函数是定时器回调，应保持短小，避免等待或调用可睡眠的 API。

- `timer_setup(&timer, cyclic_task, 0)` 绑定回调函数；
- `timer.expires += HZ / FREQUENCY` 每次回调后把下次触发时间往后推；
- `add_timer(&timer)` 重新排定时器。

`HZ` 是内核时钟频率（每秒 tick 数），本板是 1000。所以 `HZ / FREQUENCY = 1000 / 100 = 10` 个 tick，即 **每 10 ms 一次，100 Hz**。

这里的 10 ms 是计划间隔。实际回调可能比计划时间晚，延迟取决于内核配置和系统负载，需要测量才能给出抖动数值。

### 4.9 回调（callbacks）与自旋锁（spinlock）

初始化时，`ecrt_master_callbacks(master, send_callback, receive_callback, master)` 把两个函数地址和作为上下文的 `master` 指针登记给 IgH。此源码中，IgH 的 EoE 内核线程在有打开的 EoE 接口时调用这些回调。EoE 是通过 EtherCAT 传送普通以太网帧的机制。[调用位置](ethercat/master/master.c#L1728)

定时器里的 PDO 收发与 EoE 回调共享 `master_spinlock`。定时器一侧使用 `spin_lock()`，EoE 回调一侧使用 `spin_lock_bh()`，后者也处理当前 CPU 的 bottom half（软中断处理）。状态函数也用这把锁读取一致的快照，随后在锁外比较和打印。移植时应把临界区限制在必要的共享操作范围内。

---

## 5. 代码按执行顺序讲解

### 5.1 功能开关（第 34–42 行）

```c
#define FREQUENCY 100        // 周期任务频率（Hz）
#define CONFIGURE_PDOS  1    // 1 = 显式配置 SyncManager/PDO 表
#define EL3152_ALT_PDOS 0    // 1 = 使用 EL3152 的另一组 PDO（0x6401）
#define EXTERNAL_MEMORY 1    // 1 = 自己分配过程数据内存
#define SDO_ACCESS      0    // 1 = 周期性读一个 SDO
#define VOE_ACCESS      0    // 1 = 周期性接收 VoE 数据
```

这些宏是编译期开关。`#if` 让预处理器按宏值保留相应代码，改变值后需要重新编译模块。例如 `CONFIGURE_PDOS=0` 跳过显式映射配置，之后的 PDO 注册仍需要目标条目已存在于 IgH 取得的默认映射中。

### 5.2 全局状态（第 47–91 行）

| 变量 | 作用 |
|---|---|
| `master` | 主站句柄，所有操作的入口 |
| `master_state` / `domain1_state` / `sc_ana_in_state` | 上一次查询的状态，用于"状态变化时才打印" |
| `master_spinlock` | 保护主站访问的自旋锁 |
| `domain1` | 过程数据域 |
| `sc_ana_in` | 模拟量输入从站（EL3152）的配置句柄 |
| `timer` | 周期定时器 |
| `domain1_pd` | 过程数据内存的指针（应用读写它） |
| `off_ana_in` / `off_ana_out` / `off_dig_out` | 三个 PDO 条目在域中的偏移，由 `ecrt_domain_reg_pdo_entry_list()` 填写 |
| `counter` / `blink` | 周期任务内部用的计数和翻转标志 |

注意：`off_*` 变量是**在模块加载时才被主站赋值**的。读写数据前必须确保注册已经完成，这由 `init_mini_module` 的执行顺序保证。

### 5.3 三个从站的 PDO 描述（第 95–170 行）

这一段是 `CONFIGURE_PDOS` 的核心，它告诉主站"这个从站有哪些 PDO、怎么分配到 SyncManager"。以 EL4102（模拟量输出）为例：

```c
// 1) 先描述每个数据条目
static ec_pdo_entry_info_t el4102_pdo_entries[] = {
    {0x3001, 1, 16},   // 通道 1 值，16 位
    {0x3002, 1, 16},   // 通道 2 值，16 位
};

// 2) 再把条目组成 PDO（每个 PDO 包含一个条目）
static ec_pdo_info_t el4102_pdos[] = {
    {0x1600, 1, el4102_pdo_entries},       // PDO 0x1600 包含条目 0
    {0x1601, 1, el4102_pdo_entries + 1},   // PDO 0x1601 包含条目 1
};

// 3) 最后把 PDO 分配到 SyncManager
static ec_sync_info_t el4102_syncs[] = {
    {2, EC_DIR_OUTPUT, 2, el4102_pdos},    // SM2：输出，含 2 个 PDO
    {3, EC_DIR_INPUT},                      // SM3：输入，无 PDO
    {0xff}
};
```

**层次关系**：`entry`（数据项） → `pdo`（数据项的集合） → `sync`（PDO 放进哪个同步管理器）。配置时要**自下而上地写，按这个层次逐级引用**。

几个容易忽略的细节：

- **`el2004_pdos` 的 4 个 PDO 各只有 1 位**（`{0x3001, 1, 1}` 的第三个数是位宽 1），四个通道共用同一个字节。
- **EL3152 默认分支**定义了 `0x1A00` 和 `0x1A01`，但 SM3 行的 `n_pdos` 实际写的是 `1`。因此该表只配置了首个 PDO `0x1A00`，里面是通道 1 的状态 `0x3101:01` 和数值 `0x3101:02`。备用分支用一个 `0x1A10` PDO 映射两个 `0x6401` 条目，并同步切换域注册的索引。
- **`{0xff}` 结束标记**在每个 `ec_sync_info_t` 数组末尾都有，漏掉会导致配置越界。

以 EL4102 第一通道为例，`SM2 → RxPDO 0x1600 → 0x3001:01（16 位）` 是从站侧的数据布局。注册表随后用 `0x3001:01` 找到该条目，IgH 将应用可用的**域字节偏移**写入 `off_ana_out`。同一个 `0x1600` 在别的从站上可以映射不同条目。例如板卡上的 `digital_io` 将它用于 32 位的 `0x7010:00`。[板卡实测](IGH_ETHERCAT_DIGITAL_IO_REPORT.md)

> **与 `ec-io-test` 的区别**：`ec-io-test` 没有这些表，只写了 `ecrt_slave_config_reg_pdo_entry_pos(sc, sm, 0, 0, …)`，直接使用从站**默认**的 PDO 映射。`mini.c` 则是**主动告诉主站**"请按这个表配置"。两种方式都是合法的，前者更简单，后者更可控。

### 5.4 PDO 注册表（第 79–88 行）

```c
static const ec_pdo_entry_reg_t domain1_regs[] = {
    {AnaInSlavePos,  Beckhoff_EL3152, 0x3101, 2, &off_ana_in},   // 模拟输入 通道1 数值
    {AnaOutSlavePos, Beckhoff_EL4102, 0x3001, 1, &off_ana_out},  // 模拟输出 通道1
    {DigOutSlavePos, Beckhoff_EL2004, 0x3001, 1, &off_dig_out},  // 数字输出 通道1
    {}                                                           // 结束
};
```

每一行都在说："**从站 X 的 PDO 条目 Y，请放进域里，把它的偏移写到变量 Z**"。注册完成后，`off_ana_in` 等变量就有了值，周期任务就能用 `domain1_pd + off_xxx` 访问它。

注意 `EL2004` 的那一行：它的 `off_dig_out` 指向一个字节，但 EL2004 的四个通道只占用了该字节的低 4 位。`bit_position` 省略为 NULL，所以主站要求该条目是字节对齐的（通道 1 恰好是 bit 0，满足要求）。

注册通道 1 时，IgH 为对应的输出 SM 准备 FMMU 映射。FMMU 把报文里的逻辑地址对应到该从站的过程数据缓冲区，因此同一 SM 的另外三个通道也在映射的字节里。这就是周期代码能用一次 `EC_WRITE_U8` 设置四个通道的原因。若应用只想改变一个位，可以在得到位偏移后使用 `EC_WRITE_BIT` 保留同字节的其他位。[PDO 条目注册实现](ethercat/master/slave_config.c#L897)

### 5.5 模块加载：`init_mini_module()`（第 383–519 行）

这是整个程序最重要的函数。它按**固定顺序**完成初始化，每一步失败都会跳到对应的 `out_*` 标签，逐级释放已经获得的资源（`goto` 错误处理链，是 Linux 内核代码的惯用写法）。

#### 步骤 1：申请主站

```c
master = ecrt_request_master(0);
if (!master) { ret = -EBUSY; goto out_return; }
```

第一步必须成功，否则后面都没有意义。失败的常见原因：主站没启动、或已被其他应用占用。

#### 步骤 2：初始化锁与回调

```c
spin_lock_init(&master_spinlock);
ecrt_master_callbacks(master, send_callback, receive_callback, master);
```

**必须在 `ecrt_master_activate()` 之前调用**（头文件 `ecrt.h` 明确要求）。

#### 步骤 3：创建域

```c
domain1 = ecrt_master_create_domain(master);
```

域是后续注册 PDO 条目的容器。

#### 步骤 4：获取从站配置并配置 PDO

```c
sc_ana_in = ecrt_master_slave_config(master, AnaInSlavePos, Beckhoff_EL3152);
ecrt_slave_config_pdos(sc_ana_in, EC_END, el3152_syncs);
```

`ecrt_master_slave_config()` 建立 IgH 中的从站配置对象。`ecrt_slave_config_pdos()` 把 SM、PDO 分配和条目映射写入本地配置，之后由主站状态机配置已绑定的物理从站。传入 `EC_END` 作为第二个参数时，函数遍历到 SM 索引为 `0xff` 的表尾。

对 EL4102 和 EL2004 重复同样的过程。其中 `sc` 是**复用的局部变量**，每次赋值前都会检查是否为 NULL。

#### 步骤 5：创建 SDO / VoE 请求（可选）

由 `SDO_ACCESS` 和 `VOE_ACCESS` 决定，默认都关闭。

#### 步骤 6：注册 PDO 条目

```c
ecrt_domain_reg_pdo_entry_list(domain1, domain1_regs);
```

把 5.4 节的注册表一次性交给域。成功后，三个 `off_*` 变量被填好。

#### 步骤 7：分配过程数据内存

```c
if ((size = ecrt_domain_size(domain1))) {
    domain1_pd = kmalloc(size, GFP_KERNEL);
    ecrt_domain_external_memory(domain1, domain1_pd);
}
```

`ecrt_domain_size()` 返回域的总大小（字节）。注意这一步**必须在步骤 6 之后**，因为只有注册完成，主站才知道域要多大。

#### 步骤 8：激活主站

```c
ecrt_master_activate(master);
```

申请主站时，IgH 已经把主站切到 `Phase: Operation`。激活这一步完成域布局，启动运行阶段的主站线程，并将 `Active` 标为 `yes`。随后，主站状态机通过循环交换报文逐步配置已绑定的从站并请求 OP。要确认从站真的进入 OP，可看 `ethercat slaves` 或 `ecrt_slave_config_state()`，并结合域 WC 判断周期数据交换是否完整。[主站激活实现](ethercat/master/master.c#L2302)

激活失败时会跳到 `out_free_process_data`，先释放刚分配的内存，再释放主站。

#### 步骤 9：启动周期定时器

```c
timer.expires = jiffies + 10;
add_timer(&timer);
```

第一次触发在 10 个 tick 之后（约 10 ms）。之后每次回调都会自己重新排定时器（见 5.6 节）。

#### 错误处理链

```text
out_free_process_data:  kfree(domain1_pd)     ← 只有激活失败才会到这里
out_release_master:     ecrt_release_master()  ← 归还主站
out_return:             返回错误码
```

`goto` 在这里跳到共用的清理标签。申请主站失败时，返回 `-EBUSY`。其余初始化失败路径保留 `ret` 初值 `-1`，所以要结合 `dmesg` 里的具体日志找出出错的步骤。

### 5.6 周期任务：`cyclic_task()`（第 308–359 行）

这是模块的**心脏**，每 10 ms 执行一次。它的结构就是 IgH 应用的标准周期模板：

```text
① 收        ecrt_master_receive() + ecrt_domain_process()     ← 把总线上返回的数据解析进域
② 检查      check_domain1_state()（可选，打印变化）
③ 慢任务    每 101 次执行一次：翻转 blink，检查主站和从站状态
④ 写        EC_WRITE_U8(domain1_pd + off_dig_out, blink ? 0x06 : 0x09)
⑤ 发        ecrt_domain_queue() + ecrt_master_send()          ← 把域的数据打包发出
⑥ 重排      timer.expires += HZ / FREQUENCY; add_timer()     ← 安排下一次
```

**这个顺序非常重要**：必须先"收"再"处理"再"写"再"发"。如果顺序颠倒，应用看到的是上一周期的数据，或者写入的数据没有被发出。

几个细节：

- **`counter` 决定翻转间隔。** 第一轮进入 `else` 后设为 100。接下来有 100 次回调只减一，下一次才再次进入 `else`。因此两次翻转相隔 101 个周期，按计划每周期 10 ms 计算约为 1.01 秒。
- **`EC_WRITE_U8` 每周期运行。** 它把一个字节写入 `domain1_pd + off_dig_out`。低四位对应 EL2004 的四个通道，`0x06` 使通道 2、3 置位，`0x09` 使通道 1、4 置位。周期任务反复发送当前位图。
- **输入到达后检查 WC。** `ecrt_master_receive()` 处理返回的报文，`ecrt_domain_process()` 汇总该域数据报的工作计数器。源码记录状态变化，但默认循环没有读模拟量输入，也没有根据 WC 决定写什么值。

### 5.7 两个回调：`send_callback` / `receive_callback`（第 363–379 行）

```c
void send_callback(void *cb_data) {
    spin_lock_bh(&master_spinlock);
    ecrt_master_send_ext(m);
    spin_unlock_bh(&master_spinlock);
}
```

这两个回调让 IgH 的 EoE 线程通过应用的锁协调收发。`send_callback()` 调用 `ecrt_master_send_ext()` 处理非应用数据报的发送，`receive_callback()` 调用 `ecrt_master_receive()` 处理接收。它们可以与周期定时器交错运行，调用时刻由 EoE 线程决定。[EoE 线程](ethercat/master/master.c#L1728)

### 5.8 状态检查函数（第 199–254 行）

三个函数（`check_domain1_state`、`check_master_state`、`check_slave_config_states`）做同样的事：

1. 加锁，调用 `ecrt_*_state()` 取得当前状态；
2. 解锁；
3. 与上一次的状态比较，**只有变化时才 `printk`**。

这是内核模块打印日志的常用技巧：避免每 10 ms 都刷屏。

| 检查函数 | 能看到什么 | 对应的用户态命令 |
|---|---|---|
| `check_domain1_state` | 工作计数器 WC 及其完整性 | `ethercat domains` |
| `check_master_state` | 从站数量、AL 状态、链路 | `ethercat master` |
| `check_slave_config_states` | 某个从站是否在线、是否 OP | `ethercat config` |

### 5.9 可选功能：SDO 和 VoE（第 258–304 行）

这两段在 `SDO_ACCESS` / `VOE_ACCESS` 打开时才编译，展示的是**非周期通信**的用法：

- **SDO 请求**采用请求、等待、取数的状态机。初始化时为 EL3152 的 `0x3102:02` 创建一个 2 字节读取请求，超时为 500 ms。`read_sdo()` 触发读取，后续调用检查 `BUSY`、`SUCCESS` 或 `ERROR`。成功时用 `EC_READ_U16` 取值，成功或失败后都会发起下一次读取。
- **VoE** 是 Vendor-specific over EtherCAT，用于厂商自定义的邮箱通信。

它们不属于周期过程数据，不会阻塞周期循环，但需要**周期性地调用处理函数**（`read_sdo()` / `read_voe()` 在慢任务中被调用）。

> 本板 LAN9252 的 SDO 不可用（邮箱为 0 字节），这个功能在它身上不适用。

### 5.10 模块卸载：`cleanup_mini_module()`（第 523–541 行）

```c
del_timer_sync(&timer);     // ① 先停定时器（同步等待正在执行的回调结束）
kfree(domain1_pd);          // ② 释放过程数据内存
ecrt_release_master(master);// ③ 归还主站
```

先停定时器可以避免周期回调继续使用即将释放的资源。`del_timer_sync()` 删除挂起的定时器并等待正在执行的回调返回。这个模块在 Linux 6.15 及以上调用 `timer_delete_sync()`。

> 需要注意的一点：这里先 `kfree` 再 `ecrt_release_master`。本文第 9 节会讨论这个顺序的风险。

---

## 6. 一个周期内发生了什么（时序图）

```text
时间 ──────────────────────────────────────────────────────────────▶

 内核定时器到期
   │
   ▼
 cyclic_task()
   │ ① spin_lock ─ ecrt_master_receive ─ ecrt_domain_process ─ spin_unlock
   │      把上一帧报文解析到域（输入数据在这里更新）
   │
   │ ② check_domain1_state()  （只打印变化）
   │
   │ ③ counter == 0 ? 每 101 个周期：翻转 blink，检查状态
   │
   │ ④ EC_WRITE_U8(域中输出, blink ? 0x06 : 0x09)
   │      应用把输出写进域（内存操作，很快）
   │
   │ ⑤ spin_lock ─ ecrt_domain_queue ─ ecrt_master_send ─ spin_unlock
   │      域内容打包成 EtherCAT 报文，经网卡发出，绕环一周
   │
   │ ⑥ timer.expires += 10 tick ─ add_timer()
   ▼
 等待下一次定时器到期（约 10 ms 后）
```

**关键理解**：报文"发出"和"返回"之间有时间差。第 ① 步收到的是**上一个周期发出的报文**的返回结果。这就是 EtherCAT 的"流水线"特性。

---

## 7. 与 `ec-io-test` 的逐项对照

| 步骤 | `mini.c`（内核） | `ec-io-test.c`（用户态） |
|---|---|---|
| 申请主站 | `ecrt_request_master(0)` | 同 |
| 等总线扫描 | 不等待，直接配置（假设从站已就绪） | `ecrt_master_get_slave()` 循环等待最多 15 s |
| 从站配置 | `ecrt_master_slave_config` + `ecrt_slave_config_pdos`（显式表） | 只 `ecrt_master_slave_config`，依赖默认映射 |
| 创建域 | `ecrt_master_create_domain` | 同 |
| 注册 PDO | `ecrt_domain_reg_pdo_entry_list`（一次注册全部） | `ecrt_slave_config_reg_pdo_entry_pos`（逐条注册） |
| 内存 | `kmalloc` + `ecrt_domain_external_memory` | `ecrt_domain_data()` |
| 激活 | `ecrt_master_activate` | 同 |
| 周期驱动 | 内核定时器（jiffies，约 10 ms） | `clock_nanosleep`（1 ms，实时调度） |
| 同步 | 自旋锁 + 回调 | 无需（单线程） |
| 退出 | `del_timer_sync` → `kfree` → `release` | 设置标志 → 跳出循环 → `release` |

**读 `ec-io-test.c` 时，把它当成 `mini.c` 去掉内核外衣后的样子，会容易很多。** 两者的主干都是"申请 → 建域 → 注册 → 激活 → 循环"。

上表只列了"做了什么"。下面逐条解释**为什么不一样、不一样会带来什么后果**。每条都给出两边的代码，方便对照阅读。

### 7.1 先看根本区别：两者的设计目标不同

| | `mini.c` | `ec-io-test.c` |
|---|---|---|
| 目标 | 演示 IgH **内核 API** 的最小用法，代码尽量少，覆盖更多功能开关 | 在本板上**可靠地跑通**一个真实从站，并测量周期抖动 |
| 读者 | 想理解 IgH 内核侧结构的人 | 想在用户态开发、调试、改参数的人 |
| 硬件假设 | Beckhoff EL3152 / EL4102 / EL2004（写死在源码） | 本板 counter 或 LAN9252（身份可切换） |
| 错误处理 | 失败就打印一行并跳出（`goto`） | 失败给出具体原因、可选重试、统计周期质量 |

**理解这一点很重要**：`mini` 为了"讲清楚 API"而牺牲了健壮性；`ec-io-test` 为了"能在板子上用"而增加了等待、校验和统计。它们不是两种不同的 IgH 用法，而是同一套 API 在两种目标下的两种写法。

### 7.2 差异一：运行环境——内核态 vs 用户态

这是最根本的差异，它会影响下面几乎所有其他差异。

**`mini.c`（内核模块）**

```c
#include <linux/module.h>
#include <linux/timer.h>
#include <linux/spinlock.h>
#include "../../include/ecrt.h"

static uint8_t *domain1_pd;                 // 过程数据内存在内核里分配
domain1_pd = kmalloc(size, GFP_KERNEL);
printk(KERN_INFO PFX "Starting...\n");      // 日志通过 printk 进入 dmesg
```

**`ec-io-test.c`（用户态程序）**

```c
#include <ecrt.h>
#include <stdio.h>
#include <sys/mman.h>

printf("从站就绪（等了 %.1f s）...\n", ...);  // 日志直接打印到终端
```

| 方面 | 内核态（mini） | 用户态（ec-io-test） | 后果 |
|---|---|---|---|
| 内存分配 | `kmalloc`，必须用内核函数 | 主站提供或 `malloc` 等普通方式 | 内核中不能用 `malloc`，也不能随意阻塞 |
| 日志输出 | `printk`，进入 `dmesg` | `printf`，进入终端 | 要看 mini 的输出用 `dmesg`；看 ec-io-test 直接看终端 |
| 错误退出 | 返回错误码给模块加载器 | 返回退出码给 shell | mini 失败时 `insmod` 报错；ec-io-test 失败时 `echo $?` 可见 |
| 能否阻塞睡眠 | 持锁时不能睡；定时器回调中不能睡 | 可以 `sleep`、`clock_nanosleep` | ec-io-test 能用睡眠实现周期，mini 只能用定时器 |
| 程序如何被调用 | `insmod` / `rmmod` | 普通命令行 | 两者的生命周期入口完全不同 |
| 访问主站的路径 | 直接调用内核内的主站函数 | 通过 `/dev/EtherCAT0` 的 ioctl | 用户态多一层系统调用，但对应用代码透明 |

> **要点**：`ecrt.h` 同时服务于内核和用户态，所以同一个头文件里既有只在内核中可用的函数，也有只在用户态中可用的函数。见 7.6 节。

### 7.3 差异二：周期驱动——定时器 vs 绝对时间睡眠

这是两者**性能和精度上最明显的差别**。

**`mini.c`：内核定时器**

```c
// 初始化时
timer_setup(&timer, cyclic_task, 0);
timer.expires = jiffies + 10;
add_timer(&timer);

// 每次回调结束时
timer.expires += HZ / FREQUENCY;   // 下次触发时间 = 上次计划时间 + 10 tick
add_timer(&timer);
```

**`ec-io-test.c`：绝对时间睡眠**

```c
struct timespec wake;
clock_gettime(CLOCK_MONOTONIC, &wake);

while (g_run) {
    clock_nanosleep(CLOCK_MONOTONIC, TIMER_ABSTIME, &wake, NULL);  // 睡到绝对时刻 wake
    ... 周期工作 ...
    ts_add_ns(&wake, cycle_ns);                                    // 下一个绝对时刻
}
```

| 方面 | 定时器（mini） | 绝对时间睡眠（ec-io-test） |
|---|---|---|
| 时间单位 | jiffies（由内核 `HZ` 决定，本板 `HZ=1000` 即 1 ms） | 纳秒（`struct timespec`） |
| 周期精度 | 受 `HZ` 限制；`HZ / FREQUENCY` 必须是整数 tick | 不受 `HZ` 限制，周期可设 1 ms、100 µs 等 |
| 抖动 | 回调开始时间受内核定时器和系统负载影响 | 唤醒延迟受调度策略、CPU 负载等因素影响 |
| 漂移补偿 | `expires += period`，以计划时间为基准 | `TIMER_ABSTIME` + `ts_add_ns`，同样以计划时间为基准 |
| 周期上限 | 受 `HZ` 与回调开销限制，1 kHz 已接近极限 | 本例跑 1 kHz 没有问题，可以更高 |

**为什么都用"计划时间累加"而不是"当前时间 + 周期"**：两者都是为了避免误差累积。如果每次都以"现在"为基准，每次回调的迟到会叠加到下一周期。这是 mini 和 ec-io-test 在这一点上**完全一致**的设计，只是实现方式不同。

`mini.c` 没有创建专用的周期线程供应用设置优先级。回调由内核的定时器机制执行，具体调度取决于内核配置，包括 PREEMPT_RT。`ec-io-test` 可给执行周期循环的线程设置 `SCHED_FIFO`，见 §7.10。

### 7.4 差异三：启动时是否等待总线扫描

**`mini.c` 直接创建配置对象**

```c
master = ecrt_request_master(0);
...
if (!(sc_ana_in = ecrt_master_slave_config(master, AnaInSlavePos, Beckhoff_EL3152))) {
    printk(KERN_ERR PFX "Failed to get slave configuration.\n");
    goto out_release_master;
}
```

`mini` 没有主动轮询物理从站。`ecrt_request_master()` 内部会等待已在进行的扫描完成，然后暂时禁止新扫描并保留现有从站列表。随后创建配置对象时会尝试绑定物理从站，缺少设备时仍可创建配置。[申请过程](ethercat/master/module.c#L537) · [扫描等待](ethercat/master/master.c#L705)

**`ec-io-test.c`：循环等待最多 15 秒**

```c
for (int i = 0; i < 150 && g_run; i++) {
    found = !ecrt_master_get_slave(master, SLAVE_POS, &sinfo);
    if (found) break;
    usleep(100000);          // 每 100 ms 再试一次
}
```

`ec-io-test` 配置前用 `ecrt_master_get_slave()` 检查位置 0 并打印身份。`mini` 创建配置对象后，通过 `ecrt_slave_config_state()` 观察 EL3152 是否在线。对于实际接线，加载应用前可先用 `ethercat slaves -v` 查看总线已发现哪些物理设备。

### 7.5 差异四：PDO 如何配置——显式表 vs 默认映射

这是理解 IgH 应用**最需要花时间的一节**。

**`mini.c`：显式描述 SyncManager 和 PDO**

```c
// 1) 条目
static ec_pdo_entry_info_t el4102_pdo_entries[] = {
    {0x3001, 1, 16}, {0x3002, 1, 16},
};
// 2) PDO：把条目组织成 PDO
static ec_pdo_info_t el4102_pdos[] = {
    {0x1600, 1, el4102_pdo_entries},
    {0x1601, 1, el4102_pdo_entries + 1},
};
// 3) SyncManager：把 PDO 放进 SM
static ec_sync_info_t el4102_syncs[] = {
    {2, EC_DIR_OUTPUT, 2, el4102_pdos},
    {3, EC_DIR_INPUT},
    {0xff}
};
// 4) 下发给主站
ecrt_slave_config_pdos(sc, EC_END, el4102_syncs);
```

**`ec-io-test.c`：不下发表，只注册"从站默认 PDO 中第几个 SM 的第几个条目"**

```c
// 不调用 ecrt_slave_config_pdos
int off_out = ecrt_slave_config_reg_pdo_entry_pos(sc, prof->out_sm, 0, 0, domain, NULL);
int off_in  = ecrt_slave_config_reg_pdo_entry_pos(sc, prof->in_sm,  0, 0, domain, NULL);
```

| 方面 | mini（显式表） | ec-io-test（默认映射） |
|---|---|---|
| 从站 PDO 布局 | 应用**告诉主站**"我要这样配" | 应用**相信从站默认布局**，只挑其中一项 |
| 代码量 | 多（每个从站要写 3 层表） | 少（只注册需要的条目） |
| 灵活性 | 可以改映射、增删条目 | 只能用从站已有的映射 |
| 对从站的要求 | 从站的 PDO 必须能被这样改写（或与表一致） | 从站必须有默认映射，且与所选 SM/PDO 位置一致 |
| 出错的表现 | `ecrt_slave_config_pdos` 返回非零，模块加载失败 | `ecrt_slave_config_reg_pdo_entry_pos` 返回负值，程序退出 |

**`ecrt_slave_config_pdos` 和 `ecrt_slave_config_reg_pdo_entry_pos` 都是可用的**，并非用户态不能用前者。`ec-io-test` 只是选择了更简单的方式。

#### 注册方式的两种写法

两边都要把"从站的某个条目"和"域中的偏移"绑在一起，但**指定条目的方式不同**：

| 写法 | 指定方式 | 出现位置 |
|---|---|---|
| `ec_pdo_entry_reg_t` 数组 + `ecrt_domain_reg_pdo_entry_list` | **对象字典索引和子索引**，如 `0x3001`、`1` | mini |
| `ecrt_slave_config_reg_pdo_entry_pos` | **SM 编号、PDO 序号、条目序号**（都从 0 开始的位置） | ec-io-test |

`mini` 的写法更接近"我要 0x3001:01 这个数据项"，跟从站手册的表达一致，容易和 `ethercat pdos` 的输出对上。`ec-io-test` 的写法是"第 2 个 SM 里的第 0 个 PDO 的第 0 个条目"，适合映射固定、只需要一个条目的场景。

> **对应到本板**：`ethercat pdos` 输出 `SM2 ... PDO entry 0x7010:00`。在 ec-io-test 里用 `sm=2, pdo=0, entry=0` 指向它；在 mini 写法里则写成 `{0x7010, 0x00, ...}`。两者指的是同一个数据项。

### 7.6 差异五：过程数据内存——外部内存 vs 主站内存

**`mini.c`：自己分配，交给主站**

```c
if ((size = ecrt_domain_size(domain1))) {
    domain1_pd = (uint8_t *) kmalloc(size, GFP_KERNEL);
    ecrt_domain_external_memory(domain1, domain1_pd);   // 告诉主站"用我的内存"
}
```

**`ec-io-test.c`：向主站要指针**

```c
uint8_t *data = ecrt_domain_data(domain);   // 主站分配并返回指针
```

| 方面 | 外部内存（mini） | 主站内存（ec-io-test） |
|---|---|---|
| 谁分配 | 应用 | 主站 |
| 谁释放 | 应用（`kfree`） | 主站（`ecrt_release_master` 时） |
| 调用时机 | 必须在 `activate` **之前** | 必须在 `activate` **之后** |
| 代码复杂度 | 多一步分配和释放 | 最简单 |
| 适用场景 | 内核态、需要自己控制内存布局 | 用户态、一般应用 |

**关于调用时机**：`mini` 中 `ecrt_domain_external_memory` 在 `ecrt_master_activate` 之前，`ec-io-test` 中 `ecrt_domain_data` 在 `activate` 之后。这是由 IgH 的 API 约定决定的（见 `ecrt.h` 中 `ecrt_domain_external_memory` 与 `ecrt_domain_data` 的说明）：外部内存必须在 `ecrt_master_activate()` 之前交给主站；用户态获取主站内存的指针则必须在激活之后进行。读者在改写代码时，**调用顺序不能随意换**。

> 读写数据的代码本身完全一样（都是 `ptr + offset`），这也是为什么 ec-io-test 的周期循环能和 mini 对照着读。

### 7.7 差异六：并发与锁——回调和自旋锁 vs 单线程

这是内核版独有的复杂度，用户态版本完全没有。

**`mini.c`：两个回调 + 自旋锁**

```c
ecrt_master_callbacks(master, send_callback, receive_callback, master);  // 内核 API

void send_callback(void *cb_data) {
    spin_lock_bh(&master_spinlock);
    ecrt_master_send_ext(m);
    spin_unlock_bh(&master_spinlock);
}
```

**`ec-io-test.c`：没有回调，没有锁**

```c
ecrt_master_receive(master);     // 直接调用，因为只有这一个线程访问主站
ecrt_master_send(master);
```

在这份源码里，另一个访问者是 IgH 的 EoE 内核线程。它使用 §4.9 所述的回调与 `mini` 的定时器协调。头文件把 `ecrt_master_callbacks()` 声明放在 `#ifdef __KERNEL__` 内，供内核模块调用。

| 方面 | mini | ec-io-test |
|---|---|---|
| 应用侧访问上下文 | 定时器与通过已注册回调进入的 EoE 线程 | 周期循环所在的线程 |
| 锁 | `spin_lock` / `spin_lock_bh` | 无 |
| IgH 收发回调 | 注册 `send_callback` 和 `receive_callback` | 本例未注册 |
| 日志位置 | 读取状态后在锁外比较和打印 | 周期循环中打印统计 |

### 7.8 差异七：身份校验与错误处理

**`mini.c`：配置失败就放弃**

```c
if (!(sc_ana_in = ecrt_master_slave_config(master, AnaInSlavePos, Beckhoff_EL3152))) {
    printk(KERN_ERR PFX "Failed to get slave configuration.\n");
    goto out_release_master;
}
```

这条日志只在配置 API 返回 `NULL` 时出现。物理从站身份不符会导致配置无法绑定，已有配置对象仍可能有效，详见 §4.2。

**`ec-io-test.c`：先读身份，不符则警告并说明原因**

```c
if (sinfo.vendor_id != prof->vendor || sinfo.product_code != prof->product) {
    fprintf(stderr, "警告: 从站身份与所选类型 '%s' 不符（期望 vendor=0x%08x product=0x%08x），"
                    "PDO 映射可能对不上；请检查 -s 参数\n", ...);
}
```

| 方面 | mini | ec-io-test |
|---|---|---|
| 身份校验 | IgH 在尝试绑定物理从站时比较 | 显式读取并比较，打印期望值 |
| 错误信息 | 通用，如 `Failed to get slave configuration.` | 具体，告诉你期望什么、应该检查什么 |
| 错误清理 | `goto` 链，逐级释放 | `goto out_release`，统一释放主站 |
| 失败后 | 模块加载失败 | 进程返回错误码，可以重新运行 |

**`goto` 错误处理链**：两边都用了这一风格（C 语言中跨多个资源清理的常用写法）。mini 的链更长，因为它要处理内核内存的释放；ec-io-test 只有一个标签，因为它只需要释放主站。

### 7.9 差异八：参数化方式——宏重新编译 vs 命令行运行

**`mini.c`：改参数要改源码、重新编译**

```c
#define FREQUENCY       100
#define CONFIGURE_PDOS  1
#define EXTERNAL_MEMORY 1
```

**`ec-io-test.c`：运行时用命令行参数**

```bash
ec-io-test -s counter -c 1000000 -t 20000 -p 80 -a 2 -d
```

| 参数 | mini 中的对应方式 | ec-io-test 中的对应方式 |
|---|---|---|
| 周期 | 改 `FREQUENCY` 后重新编译 | `-c` 纳秒 |
| 时长 | 无（一直运行到 `rmmod`） | `-t` 毫秒 |
| 从站类型 | 改宏后重新编译 | `-s` |
| 是否 DC | 无此选项 | `-d` |
| 优先级、绑核 | 无（内核中不适用） | `-p`、`-a` |

> **为什么 mini 的参数是编译期的**：`#if` 宏在编译时就决定了哪些代码被包含，关闭的功能（如 SDO 访问）甚至不会出现在最终的 `.ko` 中。这对内核代码很合适——体积小、没有运行时判断开销。ec-io-test 是普通程序，运行时参数更方便。

### 7.10 差异九：实时保障——内核上下文 vs 用户态的调度控制

**`ec-io-test.c` 有一段 mini 完全没有的代码**：

```c
mlockall(MCL_CURRENT | MCL_FUTURE);                 // 锁住内存，防止换页
sched_setscheduler(0, SCHED_FIFO, &sp);             // 实时调度，优先级 80
sched_setaffinity(0, sizeof(set), &set);            // 绑定到 CPU 2（隔离核）
```

| 措施 | 作用 | mini 对应实现 |
|---|---|---|
| `mlockall` | 锁住进程地址空间中的内存，减少换页导致的延迟 | `mini` 的周期数据缓冲区由 `kmalloc` 分配在内核内存中 |
| `SCHED_FIFO` | 给线程设置实时调度策略和优先级 | `mini` 通过内核定时器执行周期函数 |
| 绑核 | 避免迁移，配合 `isolcpus` 隔离 CPU | 定时器回调在哪个 CPU 上，由内核决定 |

这里的抖动指周期实际执行时刻偏离计划时刻的程度。两种实现都需要在目标机器上以相同周期、负载和测量口径测试，才能比较实际表现。

### 7.11 差异十：输出与观察方式

**`mini.c`：只在状态变化时打印**

```c
if (ds.working_counter != domain1_state.working_counter)
    printk(KERN_INFO PFX "Domain1: WC %u.\n", ds.working_counter);
```

**`ec-io-test.c`：每秒打印一行，结束时打印汇总**

```c
printf("[%5.1fs] 周期=%6lld WC=%u(%s) 抖动max=%4lldus out=0x%02x in=0x%02x ...\n", ...);
printf("工作计数器正确  : %lld (%.2f%%)\n", ...);
```

| 方面 | mini | ec-io-test |
|---|---|---|
| 打印频率 | 状态变化时 | 每秒一次 + 结束汇总 |
| 设计意图 | 避免每 10 ms 刷屏，只报告"发生了变化" | 连续观察，便于看趋势 |
| 统计信息 | 无 | WC 完整率、抖动 min/avg/max、异常位置 |
| 查看方式 | `dmesg \| tail` | 直接看终端 |

> **对初学者的提示**：mini 的日志是"事件日志"（什么时候变了），ec-io-test 的日志是"周期报告"（每秒的状态是什么）。两种思路都常见于实际工程，前者适合长期运行的守护逻辑，后者适合测试和调试。

### 7.12 差异十一：退出与资源释放

**`mini.c`：同步删除定时器，然后逐个释放**

```c
del_timer_sync(&timer);      // 等待正在执行的回调结束
kfree(domain1_pd);           // 释放内存
ecrt_release_master(master); // 归还主站
```

**`ec-io-test.c`：设置标志，循环自然结束，统一释放**

```c
void on_signal(int sig) { g_run = 0; }   // Ctrl+C 触发
while (g_run) { ... }                    // 循环检查标志
out_release:
    ecrt_release_master(master);
```

| 方面 | mini | ec-io-test |
|---|---|---|
| 触发方式 | `rmmod` 调用 `cleanup_mini_module` | `SIGINT` / `SIGTERM` 设置标志，或超时 |
| 等待正在执行的周期 | `del_timer_sync` 同步等待 | 循环在下一次检查时才退出，周期内的工作已完成 |
| 内存释放 | 手动 `kfree` | 主站内存由 `release` 统一释放 |
| 释放顺序 | 先停定时器，再释放内存，再释放主站 | 直接释放主站 |

**mini 的释放顺序值得留意**（本文第 9 节已讨论）：它先 `kfree` 再 `release`。ec-io-test 不存在这个问题，因为它不自己分配域内存。

### 7.13 一张表总结全部差异

| 序号 | 方面 | mini（内核模块） | ec-io-test（用户态程序） | 主要原因 |
|---|---|---|---|---|
| 1 | 运行环境 | 内核，`insmod` | 用户态，命令行 | 设计目标不同 |
| 2 | 周期驱动 | 内核定时器，jiffies | 绝对时间睡眠，纳秒 | 运行环境限制 |
| 3 | 启动等待 | 不等待 | 最多等 15 s | 假设不同（已就绪 vs 随时可能刚上电） |
| 4 | PDO 配置 | 显式 SM/PDO 表 | 只注册条目，用默认映射 | 目标不同（教学 vs 实用） |
| 5 | 注册方式 | 按对象索引:子索引 | 按 SM/PDO/条目位置 | 写法不同，指向同一数据 |
| 6 | 过程数据内存 | 外部内存（kmalloc） | 主站内存 | 内核态需要显式管理 |
| 7 | 并发控制 | 回调 + 自旋锁 | 单线程，无锁 | 内核中有多个访问者 |
| 8 | 身份校验 | IgH 尝试绑定时比较 | 显式读取、比较、警告 | 诊断路径不同 |
| 9 | 参数 | 编译期宏 | 运行时命令行 | 内核代码与普通程序的惯例 |
| 10 | 实时保障 | 无需额外设置 | mlockall / SCHED_FIFO / 绑核 | 内核上下文与用户态的差异 |
| 11 | 输出 | printk 事件日志 | printf 周期报告 + 汇总 | 观察目的不同 |
| 12 | 退出 | del_timer_sync → kfree → release | 设置标志 → 循环退出 → release | 运行环境不同 |

### 7.14 读懂差异后，怎么用

- **想理解 IgH 的内核侧结构**：先读 `mini.c` 的 `init_mini_module()` 和 `cyclic_task()`，再对照 7.2–7.7 节理解为什么内核版要有回调和锁。
- **想在本板上做应用**：以 `ec-io-test.c` 为模板。它的结构更接近真实应用，且已在本板验证过。
- **想把 mini 的思路移植到用户态**：去掉回调、锁和外部内存；把定时器换成 `clock_nanosleep`；把显式 PDO 表保留（如果需要）；用 `ecrt_domain_data` 取内存。
- **想把 ec-io-test 的功能搬进内核**：需要把睡眠改成定时器，加回调和锁，并且接受毫秒级的抖动。这通常不是合理的选择，除非你确实需要在内核中运行控制逻辑。

> **一句话总结**：两者使用同一套 IgH API，差异主要来自运行环境。内核版受限于定时器精度和并发复杂度，但没有系统调用开销，适合需要在内核中直接控制的场景；用户态版本可以用实时调度达到更高的周期质量，也更容易开发和调试，适合大多数应用。

---

## 8. 在本板上的适用性与改造清单

### 8.1 现状判断

| 项 | `mini.c` 期望 | 本板实际 |
|---|---|---|
| 从站 1（位置 2） | Beckhoff EL3152（`0x00000002 / 0x0c503052`） | 本板目前只有 LAN9252（`0x000004dc / 0x0000000d`）或 counter（`0x0048504d / 0x00000001`） |
| 从站 2（位置 1） | Beckhoff EL4102 | 无 |
| 从站 3（位置 3） | Beckhoff EL2004 | 无 |
| 运行方式 | `insmod` 加载内核模块 | 板上已部署 IgH 主站，本节只分析如何适配示例 |

原版示例的目标配置无法绑定到这里的单台 `digital_io`。默认开启的显式 PDO 表可能仍允许注册条目并激活主站，因此即使看到 `Started.`，也只能确认初始化走完。确认有效通信还要核对绑定的物理从站、AL 状态和域 WC。这里的行为根据源码推导，原版模块未在这套接线上加载验证。

### 8.2 改造为本板从站的步骤

以下以 `digital_io`（counter）为例。[板卡 PDO 和 SDO 实测](IGH_ETHERCAT_DIGITAL_IO_REPORT.md)

**第 1 步：确认从站信息**（在板子上执行，与 `ec-io-test` 相同）

```bash
ethercat slaves -v -p 0 # 厂商 0x0048504d、产品码 0x00000001、位置 0
ethercat pdos -p 0      # SM2 输出 0x7010:00 (32 bit)，SM3 输入 0x6000:00 (32 bit)
ethercat sdos -p 0      # 核对计数器对象类型、位宽和访问权限
```

**第 2 步：修改从站配置（第 66–68 行的 `AnaInSlavePos` 等宏）**

只保留一个从站。下例传入 `alias = 0` 让 IgH 按总线绝对位置查找，从绝对位置 0 选中本次实测的 `digital_io`。

```c
#define CounterSlavePos  0, 0
#define Digital_IO       0x0048504d, 0x00000001
```

**第 3 步：选择 PDO 映射**

对于已扫描到的 `digital_io`，可以保留从站默认映射，令 `CONFIGURE_PDOS=0`。该设备实测报告 PDO Assign 和 PDO Configuration 未启用。如果需要用显式表描述这组已有映射，可以按下面填表，并核对它与 `ethercat pdos -p 0` 一致。

```c
static ec_pdo_entry_info_t counter_entries[] = {
    {0x7010, 0x00, 32},   // OutputCounter
    {0x6000, 0x00, 32},   // InputCounter
};
static ec_pdo_info_t counter_pdos[] = {
    {0x1600, 1, counter_entries + 0},
    {0x1a00, 1, counter_entries + 1},
};
static ec_sync_info_t counter_syncs[] = {
    {2, EC_DIR_OUTPUT, 1, counter_pdos + 0},
    {3, EC_DIR_INPUT,  1, counter_pdos + 1},
    {0xff}
};
```

> 这些内容可以直接对照 `ethercat cstruct` 的输出生成——它输出的正是 `ec_pdo_entry_info_t` / `ec_pdo_info_t` / `ec_sync_info_t` 的 C 代码。

**第 4 步：替换注册表（第 79–88 行）**

```c
static const ec_pdo_entry_reg_t domain1_regs[] = {
    {CounterSlavePos, Digital_IO, 0x7010, 0x00, &off_out},
    {CounterSlavePos, Digital_IO, 0x6000, 0x00, &off_in},
    {}
};
```

**第 5 步：修改周期任务的读写（第 349 行）**

输出和输入都是 32 位，要用 `EC_WRITE_U32` / `EC_READ_U32`，不能再用 `EC_WRITE_U8`：

```c
uint32_t in_val = EC_READ_U32(domain1_pd + off_in);
EC_WRITE_U32(domain1_pd + off_out, output_counter++);
```

例中的 `output_counter` 是单独的 32 位输出计数值。原有 `counter` 用于计算慢任务间隔，若保留慢任务，两者应分别维护。

**第 6 步：把 `mini.c` 中多余的部分关掉**

- 将创建配置和状态检查的目标改为 `digital_io`，并让 `off_out`、`off_in` 接收注册表填写的偏移。
- 保持 EL3152 专用的 `SDO_ACCESS` 和 `VOE_ACCESS` 关闭。让周期逻辑只处理本次需要的输入和输出。

**第 7 步：编译与加载**

使用匹配板端内核的构建环境，在 IgH 源码根目录构建模块，产物为 `ethercat/examples/mini/ec_mini.ko`。把文件传到板卡后，以 root 通过 `insmod /实际路径/ec_mini.ko` 加载。`dmesg` 查看初始化进度，`ethercat config` 和 `ethercat domains` 查看绑定和域状态。[交叉编译与部署](IGH_ETHERCAT_BUILD_GUIDE.md)

**第 8 步：卸载**

```bash
rmmod ec_mini
```

### 8.3 更简单的替代方案

如果你的目标是"在本板上跑通周期通信"，**用 `ec-io-test` 就够了**，它已经适配了 counter 和 LAN9252。`mini` 的价值是学习内核态 API 的结构，而不是生产使用。

---

## 9. 源码中值得注意的地方

以下是阅读源码时的观察，属于**值得注意或可能的改进点**，不是已经验证的缺陷：

1. **清理顺序**：`cleanup_mini_module()` 先 `kfree(domain1_pd)` 再 `ecrt_release_master()`。主站仍然持有域的指向这块内存的引用，直到 `release` 才解除。更稳妥的做法是先 `release` 再 `kfree`。是否会在实际中出问题，需要结合 IgH 主站内部实现进一步核实，改造时建议调整顺序。

2. **定时器精度**。当 `HZ=100`，一个 tick 就是 10 ms，`HZ / FREQUENCY` 取值为 1，计划周期仍为 10 ms。如果 `HZ` 不能整除目标频率，C 的整数除法会截断，得到的周期可能与目标不同。

3. **输出每周期重写**。修改域里的字节和发送域是两步。即使把写入移到慢任务中，只要周期代码仍排队和发送该域，上一轮写入的值就会继续发送。脉冲输出应明确处理置位和清零的时机。

4. **`sc` 变量复用**：`init_mini_module()` 中 `sc` 被多次赋值，只有 `sc_ana_in` 被保存到了全局。后续如果要检查第二、第三个从站的状态，需要把它们也保存为全局变量。

5. **示例而非完整应用**：源码为了简洁省略了很多检查，例如没有检查 `ecrt_slave_config_pdos` 返回值之外的情况，也没有处理从站掉线后的重新配置。生产代码需要补充这些。

---

## 10. 常见疑问

**Q1：为什么示例采用内核模块？**
`mini` 演示 IgH 的内核态 API，包括内核定时器、外部域内存和收发回调。用户态的 `ec-io-test` 通过 `/dev/EtherCAT0` 访问主站，适合从普通 Linux 应用入手学习周期收发。

**Q2：`ecrt_master_slave_config` 返回 NULL 是什么意思？**
这表示 IgH 无法创建或返回该配置，例如内存分配失败，或同一地址已有冲突的配置。物理从站是否找到并绑定，要另外看配置状态，或用 `ethercat slaves -v` 核对位置和身份。见 §4.2。

**Q3：为什么域的内存要用 `kmalloc`？**
`EXTERNAL_MEMORY 1` 时，内存由应用分配和管理。内核态分配内存必须用 `kmalloc`（或 `kzalloc`），不能用用户态的 `malloc`。`GFP_KERNEL` 表示分配时可以睡眠，只能在不持有自旋锁时调用。

**Q4：`EC_WRITE_U8`、`EC_READ_U32` 是什么？**
它们是 `ecrt.h` 中定义的过程数据读写宏。`EC_WRITE_U8` 写一个字节。`EC_READ_U32` 读四个字节并把小端序转换为 CPU 的本地字节序。移植多字节条目时还要核对地址对齐要求，此版本的内核宏使用类型化指针访问。[宏定义](ethercat/include/ecrt.h#L3019)

**Q5：`timer.expires += HZ / FREQUENCY` 为什么用 `+=` 而不是 `= jiffies + ...`？**
用 `+=` 是在上一次**计划时间**的基础上累加，这样即使某次回调被推迟，整体节奏也不会漂移太多。直接用 `jiffies + ...` 会把推迟的误差累积进来。

**Q6：`del_timer_sync` 和 `del_timer` 有什么区别？**
`del_timer()` 删除挂起的定时器。`del_timer_sync()` 还会等待正在运行的回调结束，因而适合这里的卸载流程。在自己的模块中，也要保证没有其他代码在清理期间重新启动定时器。

---

## 11. 术语表

| 术语 | 含义 |
|---|---|
| EtherCAT | 实时工业以太网协议，帧在环形总线中"穿过"所有从站 |
| IgH | 本项目使用的 EtherCAT 主站实现（德国 Ingenieurgemeinschaft IgH） |
| 主站 / Master | 控制总线、发送报文的设备（本板的 RK3568 + I210） |
| 从站 / Slave | 挂在总线上的设备（LAN9252、counter、EL 系列等） |
| PDO | 过程数据对象，周期交换的数据集合 |
| PDO 条目 / Entry | PDO 中的一个数据项，由索引、子索引、位宽确定 |
| SyncManager / SM | 从站内部管理过程数据缓冲的单元 |
| 域 / Domain | 过程数据的容器，主站据此计算每个数据项的偏移 |
| 偏移 / Offset | 数据项在域中的字节位置 |
| FMMU | 把域的逻辑地址映射到从站硬件的机制 |
| WC（工作计数器） | 从站成功处理数据报中的读写操作时按规则递增的计数，用于核对过程数据交换是否完整 |
| AL 状态 | 从站的应用层状态：INIT / PREOP / SAFEOP / OP |
| 外部内存 | 由应用分配、交给主站使用的过程数据内存 |
| 回调 / Callback | 由主站在特定时机调用的应用函数 |
| 自旋锁 / spinlock | 用于保护短临界区的内核锁。PREEMPT_RT 下某些锁的实现和调度语义与普通内核不同 |
| jiffies / HZ | 内核时钟计数（jiffies）及其频率（HZ） |
| 模块 / `.ko` | 可以用 `insmod` 动态加载到内核的程序 |
| vermagic | 内核模块中的版本与构建特征标记，用于加载时的兼容性检查 |

---

## 12. 下一步建议

1. **先读懂 `init_mini_module()`**：它是整个程序的骨架。对照第 5.5 节的 9 个步骤逐行看一遍。
2. **再读 `cyclic_task()`**：理解"收 → 处理 → 写 → 发"的顺序，这是所有周期应用的模板。
3. **做两个小实验**（需要板子和内核编译环境）：
   - 把 `CONFIGURE_PDOS` 改为 `0`，观察 `dmesg` 中的变化，理解 PDO 配置的作用；
   - 在 `cyclic_task()` 里把 `EC_WRITE_U8` 的值改为其他数字，观察 EL2004 的输出变化（对 counter 板则是改计数方式）。
4. **对照 `ec-io-test.c` 阅读**：找出两者在"注册 PDO"和"周期循环"两处的相同点与不同点。
5. **需要在本板上实际运行 `mini` 时**，先按第 8 节改造，再交叉编译和加载。

---

## 13. 参考

- 源码：`ethercat/examples/mini/mini.c`、`ethercat/examples/mini/README`
- API 头文件：`ethercat/include/ecrt.h`（`ec_pdo_entry_reg_t` 定义、`ecrt_master_callbacks` 文档）
- 本仓库：[IGH_ETHERCAT_USAGE_GUIDE.md](IGH_ETHERCAT_USAGE_GUIDE.md)（板端使用）、[IGH_ETHERCAT_BUILD_GUIDE.md](IGH_ETHERCAT_BUILD_GUIDE.md)（编译与部署）、[ec-io-test.c](ec-io-test.c)（用户态对照示例）
- 上游文档：<https://docs.etherlab.org/ethercat/1.6/doxygen/>
