# IgH EtherCAT 源码与 Linux 内核驱动

IgH 把应用中的过程数据转换成 EtherCAT 报文，再交给网卡驱动发到总线。以 RK3568 为例，用户程序负责决定什么时候收发、读什么和写什么。主站内核模块负责维护从站状态、组织报文和校验应答。I210 驱动负责控制网卡寄存器、DMA 缓冲区和收发队列。理解这三层如何交接，就能用同一套方法读懂应用、协议实现和 Linux 驱动。

本文以本地 IgH **1.6.13** 源码（提交 `6363afe`）和选用的 `igb` Linux 6.1 驱动快照为依据。想快速掌握全貌，先读 §1、§2 和 §5。想深入 Linux，重点读 §3 的字符设备和虚拟内存、§6 的 PCI 与 DMA、§8 的调度与同步。板卡上的从站和抓包结果引用已有记录。[本地构建配置](../config.h) · [IgH 官方手册](https://docs.etherlab.org/ethercat/1.6/pdf/ethercat_doc.pdf)

## 1. 整个工程怎么分层

```text
用户态      ec-io-test / 官方 examples/user        ethercat 命令行
                       │                              │
                       ▼                              │
                 libethercat.so                       │
                       │ ioctl + mmap                 │ ioctl
─────────────── Linux 用户态与内核态边界 ──────────────────────
                       ▼                              ▼
                 /dev/EtherCAT0  ─── 字符设备及请求分派
                                     │
内核态      ec_mini.ko ── ecrt_* ───► ec_master.ko
                             从站状态机、域、数据报队列
                                     │ ecdev_* 驱动接口
                                     ▼
                              ec_igb.ko ── I210 寄存器、DMA 描述符
                                     │
硬件                                  I210 ── EtherCAT 网线 ── 从站
```

`ec-io-test` 与 `ec_mini.ko` 都是控制应用。前者在用户态运行，后者作为模块在内核态运行。`ethercat` CLI 主要用于查询与配置，查询主站状态无需像周期应用那样独占主站。EtherCAT 报文使用以太网类型 `0x88a4`，上述本机字符设备接口与线上报文是两套不同的通信边界。[主站字符设备](../master/cdev.c#L100) · [EtherCAT 帧头初始化](../master/device.c#L132) · [命令行设备访问](../tool/MasterDevice.cpp#L60)

| 目录或文件 | 职责与入口 |
|---|---|
| `include/` | `ecrt.h` 是应用接口，`ecdev.h` 是网卡驱动接入主站的接口。读函数签名时同时看调用阶段和是否可能阻塞。[应用接口](../include/ecrt.h) · [驱动接口](../devices/ecdev.h) |
| `master/` | `module.c` 建立主站，`cdev.c` 和 `ioctl.c` 接入用户态，`master.c` 管理生命周期与收发，`device.c` 对接网卡，`domain.c` 和 `slave_config.c` 管理过程数据，`fsm_*.c` 实现多层状态机。[主站模块对象清单](../master/Kbuild.in) |
| `devices/` | 原生驱动包含 `igb`、`e1000e`、`igc`、`r8169`、`stmmac` 等。各快照适配不同的内核版本。`generic.c` 借助 Linux 报文套接字使用标准网卡驱动。[驱动构建清单](../devices/Kbuild.in) · [通用驱动](../devices/generic.c) |
| `lib/` 与 `tool/` | `lib/` 给普通 C 应用提供用户态 `ecrt_*` 实现。`tool/` 实现 `ethercat master`、`slaves`、`pdos`、`sdos` 等命令，各子命令通过 `MasterDevice` 访问设备。[库入口](../lib/common.c) · [CLI 入口](../tool/main.cpp#L265) |
| `examples/` | `user` 演示 Linux 用户态周期通信，`dc_user` 增加分布式时钟，`mini` 演示内核定时器和驱动回调。目录也有 RTAI、Xenomai 等实时环境的示例。[示例构建清单](../examples/Makefile.am) |
| `script/`、`tty/`、`fake_lib/` | `script/` 配置和启停服务，`tty/` 包含串口相关扩展示例的内核支持，`fake_lib/` 提供使用 RtIPC 的用户态模拟接口，可用于脱离真实总线测试应用逻辑。[启动脚本模板](../script/ethercatctl.in) · [TTY 构建](../tty/Kbuild.in) · [模拟库说明](../fake_lib/README.md) |
| `configure.ac`、`Kbuild.in`、`documentation/` | Autotools 选择功能并生成构建描述，Kbuild 为目标 Linux 内核编译模块，文档目录保存 IgH 手册源码。[配置入口](../configure.ac) · [根目录 Kbuild](../Kbuild.in) · [手册源码](../documentation/ethercat_doc.tex) |
| `mycode/`、`mydoc/`、`mycap/` | 本项目的应用、文档和 PCAP。对照源码时以 `mycode/ec-io-test.c` 和上游示例为入口。[板卡应用](../mycode/ec-io-test.c) · [板卡抓包样本](../mycap/ethercat-ecdbgm0.pcap) |

## 2. 从模块加载到应用激活

### Linux 模块、字符设备和 PCI 驱动

板卡的服务脚本先加载 `ec_master.ko`，通过 `main_devices` 传入设备选择，再加载 `ec_igb.ko`。`module_init()` 注册模块加载时的入口。主站模块申请字符设备号、建立 `EtherCAT` 设备类，并为各主站实例创建字符设备。设备号用来让 Linux 把 `/dev/EtherCAT0` 上的操作分派给对应驱动。`ec_igb` 则通过 `pci_register_driver()` 向 Linux 注册 PCI 驱动，当 PCI 核心匹配到支持的网卡时调用 `igb_probe()`。[板卡启动流程](IGH_ETHERCAT_BUILD_GUIDE.md#62-ethercatctl-start-到底做了什么) · [主站模块初始化](../master/module.c#L79) · [字符设备注册](../master/cdev.c#L100) · [PCI 驱动注册](../devices/igb/igb_main-6.1-ethercat.c#L666)

`igb_probe()` 用 `ecdev_offer(netdev, ec_poll, THIS_MODULE)` 把网卡、轮询函数和模块引用交给主站匹配。匹配成功后走 `ecdev_open()`，打开设备并进入主站 Idle 阶段。`ecdev_*` 是驱动和主站之间的接口。例如驱动向上报告链路时使用 `ecdev_set_link()`，送回接收帧时调用 `ecdev_receive()`。[网卡匹配](../master/module.c#L480) · [设备打开](../master/device.c#L598) · [igb 的接入分支](../devices/igb/igb_main-6.1-ethercat.c#L3581)

### 分开看主站阶段、激活标志和从站状态

| 观察项 | 怎么读 |
|---|---|
| 主站 `Phase` | 源码中的 `Orphaned` 表示等待设备，CLI 显示 `Waiting for device(s)...`。`Idle` 时主站线程自行扫描和收发，应用成功申请主站后切到 `Operation`。 |
| 主站 `Active` | `ecrt_master_activate()` 成功后置为 `yes`。申请完成到激活之间可能看到 `Operation` 和 `Active: no` 同时出现。 |
| 从站 AL 状态 | `INIT → PREOP → SAFEOP → OP` 是物理从站的应用层状态。主站激活后由状态机逐步配置，从站仍可能因配置、链路或看门狗问题停在较早的状态。 |

申请和激活是两个步骤。申请阶段取得主站的独占使用权并等待已经在进行的扫描完成。激活阶段完成域布局、切换主站线程并通知状态机应用配置。判断周期数据是否交换完整，还要看域的工作计数器（WC）。[申请主站](../master/module.c#L537) · [进入 Operation](../master/master.c#L705) · [激活主站](../master/master.c#L2302) · [从站状态切换](../master/fsm_change.c#L123)

## 3. 用户程序如何穿过 Linux 内核边界

`libethercat` 和内核模块都实现了一些同名的 `ecrt_*` 函数。用户态程序链接的是库。内核模块示例 `mini` 则直接调用 `ec_master.ko` 导出的内核符号。以用户态申请主站为例，库打开 `/dev/EtherCAT0`，检查设备提供的 ioctl 接口版本，再通过 `EC_IOCTL_REQUEST` 申请主站。[用户态打开设备](../lib/common.c#L64) · [用户态申请封装](../lib/master.c#L43) · [内核申请处理](../master/ioctl.c#L1806)

### ioctl 传请求，mmap 映射过程数据

- **文件描述符**是进程中代表已打开设备的整数。字符设备通过 `file_operations` 登记 `open`、`release`、`ioctl`、`mmap` 等处理函数。IgH 在 `open` 建立本次打开的上下文，用它记录主站是否已申请、映射缓冲区的位置和大小。
- **ioctl** 是设备控制系统调用。发送时，库发出 `ioctl(fd, EC_IOCTL_SEND, NULL)`。内核检查请求上下文，持有 `io_mutex` 时调用主站的 `ecrt_master_send()`，再把结果返回用户态。
- **mmap** 把内核的同一批过程数据页映射进进程的虚拟地址空间。激活 ioctl 通过 `vmalloc()` 分配总缓冲区，给每个域分配其中一段。库用 `mmap(..., MAP_SHARED, ...)` 建立映射，再把域偏移换算成用户态指针。首次访问尚未建立页表映射的页时，字符设备的缺页处理函数用 `vmalloc_to_page()` 找到对应页。

这条路径让应用可以直接用 `data + off_out` 写 PDO 字节，同时用系统调用发送、接收和管理主站。共享的是数据页，用户态和内核态各有自己的虚拟地址。后续网卡 DMA 使用的是驱动管理的报文缓冲区。[设备打开和释放](../master/cdev.c#L137) · [发送 ioctl](../master/ioctl.c#L2076) · [激活时分配缓冲区](../master/ioctl.c#L1942) · [库建立映射](../lib/master.c#L559) · [缺页处理](../master/cdev.c#L249)

## 4. PDO、域与 FMMU 如何对应

**PDO 定义周期数据里有哪些条目。** 对 `digital_io`，历史实测为 SM2 输出 `RxPDO 0x1600 → 0x7010:00`，SM3 输入 `TxPDO 0x1a00 → 0x6000:00`，各 32 位。`0x1600` 是映射对象的索引，`0x7010:00` 是实际数据条目。Rx 和 Tx 从从站视角命名。SM（SyncManager）负责管理从站控制器内部的一块邮箱或过程数据缓冲区。[digital_io 实测](IGH_ETHERCAT_DIGITAL_IO_REPORT.md#pdo-输出与周期数据方向)

**注册 PDO 条目时，IgH 算出应用应访问的域偏移。** `ec-io-test` 按 SM、PDO 序号和条目序号调用 `ecrt_slave_config_reg_pdo_entry_pos()`。实现遍历配置中的 PDO，累计目标条目前面的位数，再为该从站、该域和该 SM 建立或复用 FMMU 映射。这里注册单个条目可带入整个 SM 的映射范围。若目标条目不从字节边界开始，应用需要接收位偏移并按位访问。[位置注册](../master/slave_config.c#L952) · [FMMU 的创建与复用](../master/slave_config.c#L216)

**FMMU 把 EtherCAT 逻辑地址映射到从站控制器里的物理地址。** 它负责从站侧的报文地址匹配，Linux 的 MMU 负责 CPU 虚拟地址转换，两者作用范围不同。激活时 `ec_domain_finish()` 给域定下逻辑基址，按数据报容量将域划分成一个或多个数据报，并算出预期 WC。[FMMU 配置页](../master/fmmu_config.c#L63) · [建立域的数据报](../master/domain.c#L225)

| 地址或偏移 | 谁使用 | 用来找什么 |
|---|---|---|
| `data + off_out` 中的 `off_out` | 应用 | PDO 条目相对域缓冲区起点的字节偏移。相加所得地址位于应用自己的虚拟地址空间。 |
| EtherCAT 逻辑地址 | 主站和总线从站 | 数据报所访问的逻辑过程数据区 |
| SM 物理地址 | 从站控制器 | 从站内部过程数据缓冲区 |
| DMA 地址 | I210 | 板卡 RAM 中供网卡读取或写入的报文缓冲区 |

WC 是从站成功处理数据报读写后按协议更新的计数。IgH 对域中的数据报汇总实际 WC，再与预期值比较。以一次 LRW 同时覆盖一项输入和一项输出的映射为例，写入贡献 2、读取贡献 1，因此预期为 3。具体期望值要随实际数据报类型与映射计算。[预期 WC 计算](../master/datagram_pair.c) · [域状态判定](../master/domain.c#L683)

## 5. 跟一次周期收发

从本项目的周期循环入手，可以一路跟到网卡。这里的“数据报”是 EtherCAT 帧内部的一条读写操作。一帧可以打包多个数据报。[应用周期循环](../mycode/ec-io-test.c#L343) · [主站打包](../master/master.c#L996)

```text
应用 receive ──► 内核轮询网卡，处理已经到达的帧
应用 process ──► 汇总域的数据报工作计数器
应用读写 PDO ──► 按域偏移读输入、写输出
应用 queue   ──► 把这个域的数据报加入主站队列
应用 send    ──► 注入待发送的状态机请求、组帧、交给网卡
```

### 发送路径

`lib/master.c:ecrt_master_send()` → 发送 ioctl → `master.c:ecrt_master_send()` → `ec_master_send_datagrams()` → `device.c:ec_device_send()` → `netdev_ops->ndo_start_xmit()` → `igb_xmit_frame()`。主站从队列取出数据报，填充报文头，把数据报的内容写进帧缓冲区，并记录数据报的发送状态以便匹配回包。[发包系统调用](../lib/master.c#L645) · [报文封装](../master/master.c#L996) · [驱动发送回调](../master/device.c#L335)

### 接收路径

`ecrt_master_receive()` → `ec_device_poll()` → 原生 `ec_poll()` → `igb_clean_rx_irq()` → `ecdev_receive()` → `ec_master_receive_datagrams()`。解析器以索引、类型、长度与发送状态匹配在途数据报，再更新读回的数据与 WC。`ecrt_domain_process()` 对域的应答进行汇总。应用读到的是已处理的回包中的数据，实际对应哪个发送周期取决于报文何时到达。[主站接收](../master/master.c#L2494) · [匹配返回数据报](../master/master.c#L1133) · [域处理](../master/domain.c#L457)

## 6. I210 驱动的 Linux 实现

### PCI 探测与寄存器访问

`igb_probe()` 启用 PCI 设备的内存资源，设置 DMA 地址能力，再通过 `pci_iomap()` 映射 BAR0。BAR 是 PCI 设备向系统描述其地址空间资源的寄存器。映射 BAR0 后，驱动能使用内核提供的 I/O 访问函数读写网卡寄存器，这叫 MMIO。`net_device` 是 Linux 的网络设备对象，`netdev_ops` 是驱动操作表，里面有 `ndo_open` 和 `ndo_start_xmit` 等函数指针。这是 Linux 常见的框架调用驱动模式。[I210 探测与 BAR0 映射](../devices/igb/igb_main-6.1-ethercat.c#L3245) · [网卡操作表](../devices/igb/igb_main-6.1-ethercat.c#L3042)

这份 6.1 原生驱动会先把 `net_device` 提供给 IgH。主站接受该网卡后，EtherCAT 分支使用同一个对象和操作表，但该分支跳过普通 `register_netdev()`。因此软件对象存在，常规 `ip link` 和 `tcpdump -i any` 仍可能看不到这块 I210。未被主站接纳的网卡才走普通网络设备注册分支。[注册分支](../devices/igb/igb_main-6.1-ethercat.c#L3581)

### TX 描述符环与 DMA

`sk_buff`（常简称 skb）是 Linux 保存网络报文和元数据的结构。IgH 预分配并轮换 TX skb。I210 的驱动另外分配硬件描述符环，每个描述符告诉网卡从哪个 DMA 地址读取多少数据。两层都有循环使用的结构，分别管理待发送的帧缓冲区和硬件描述符。[IgH 的 TX 缓冲区](../master/device.c#L315) · [IGB 分配 TX 描述符](../devices/igb/igb_main-6.1-ethercat.c#L4342)

1. 驱动用 `dma_alloc_coherent()` 给描述符环分配 CPU 与设备可共享访问的内存。
2. 发送时用 `dma_map_single(..., DMA_TO_DEVICE)` 映射 skb 的数据，取得网卡可使用的 DMA 地址，再将地址和长度写入描述符。
3. 写完描述符后用 `dma_wmb()` 约束发布顺序，再通过 `writel()` 更新网卡的队列尾寄存器。网卡据此 DMA 读取数据并发送。
4. 完成后，驱动在清理 TX 环时回收描述符并解除对应的流式 DMA 映射。

DMA 地址由内核 DMA API 产生，平台可能经 IOMMU 做映射。描述符内存的一致性保证和描述符发布顺序是两个问题，后者仍需要屏障。[TX 映射和屏障](../devices/igb/igb_main-6.1-ethercat.c#L6267) · [TX 完成处理](../devices/igb/igb_main-6.1-ethercat.c#L8323) · [Linux DMA API 指南](https://docs.kernel.org/core-api/dma-api-howto.html)

### RX 描述符和轮询

驱动预先准备 RX 缓冲区并把 DMA 地址交给网卡。网卡收到帧后写入缓冲区、回写描述符。驱动检查描述符的长度等完成信息，再用 `dma_rmb()` 约束后续读取顺序。IgH 分支直接把帧缓冲区交给 `ecdev_receive()`，随后复用接收页。普通网口路径则会走 skb 和 NAPI 的网络栈接收流程。[RX 缓冲区映射](../devices/igb/igb_main-6.1-ethercat.c#L9128) · [RX 完成和分支](../devices/igb/igb_main-6.1-ethercat.c#L8965)

NAPI 是 Linux 网卡常用的收包调度机制，通常由中断触发后让内核按预算轮询。这里的 EtherCAT 分支跳过启用普通 NAPI 收包的步骤，并在 `igb_irq_enable()` 中跳过网卡 IRQ 开启。主站通过注册的 `ec_poll()` 主动调用 TX/RX 清理函数。驱动仍有看门狗等维护工作，源码里的 `irq_work` 用于安排其中的维护任务。[轮询入口](../devices/igb/igb_main-6.1-ethercat.c#L3085) · [中断开关](../devices/igb/igb_main-6.1-ethercat.c#L1524) · [网卡打开路径](../devices/igb/igb_main-6.1-ethercat.c#L4164)

### 探测失败和卸载时如何清理

`igb_probe()` 逐步取得 PCI、网卡对象和寄存器映射等资源。某一步失败时，通过 `goto err_...` 到相应标签，通常逆着获取顺序逐级回收。正常移除时，EtherCAT 分支先关闭主站设备，等待已提交的 `irq_work`，再撤回设备，然后停用定时器和工作队列，最后解除寄存器映射并释放网卡对象。这个顺序让异步回调先结束，再销毁它们要访问的对象。[探测失败路径](../devices/igb/igb_main-6.1-ethercat.c#L3713) · [PCI 移除函数](../devices/igb/igb_main-6.1-ethercat.c#L3889)

可用 `git diff --no-index` 对照同目录的 `igb_main-6.1-orig.c` 和 `igb_main-6.1-ethercat.c`。先搜索 `ecdev_offer`、`ec_poll`、`ecdev_receive` 三个接入点，再读两者共用的 PCI 探测、寄存器访问和 DMA 环。这样能看到哪些逻辑来自原网卡驱动，哪些路径由 IgH 接管。[原始驱动快照](../devices/igb/igb_main-6.1-orig.c) · [IgH 驱动快照](../devices/igb/igb_main-6.1-ethercat.c)

### 原生、通用和调试网口

| 路径 | Linux 接口 | 抓包位置 |
|---|---|---|
| 原生 `ec_igb` | 主站直接调用网卡操作表，通过驱动轮询完成收发。 | 可用主站的虚拟镜像接口，或从外部 TAP 观察物理链路。 |
| 通用 `ec_generic` | 在内核创建绑定现有网卡的 `PF_PACKET/SOCK_RAW` 套接字，用 `kernel_sendmsg()` 与非阻塞的 `kernel_recvmsg()` 转发帧。 | 常规 Linux 网口本身可作为抓包点。 |
| `ecdbgm0` | 启用 `--enable-debug-if` 后，在网卡接入主站时注册镜像网口。接口开启时，IgH 复制 TX/RX 帧并通过 `netif_rx()` 提交给网络栈。 | 板端 `tcpdump -i ecdbgm0` 能看到主站侧的帧副本，镜像本身有处理开销。 |

这解释了同一板卡曾出现的两个观察。主站收发计数增长时，`tcpdump -i any` 可能看不到原生网口上的报文。启用镜像以后，`tcpdump` 可从 `ecdbgm0` 实时记录。已有抓包可用 Wireshark 的 `ecat` 显示过滤器观察数据报类型、索引和 WC。[通用驱动套接字](../devices/generic.c#L211) · [镜像实现](../master/debug.c#L159) · [使用指南中的抓包步骤](IGH_ETHERCAT_USAGE_GUIDE.md#46-用-ecdbgm0-实时抓-ethercat-报文)

## 7. 主站状态机、邮箱和分布式时钟

**扫描**从主站的广播状态查询开始。`fsm_master.c` 观察应答数量和状态，判断何时重新扫描。`fsm_slave_scan.c` 为物理从站读取地址、链路、身份和 SII 信息。SII 是从站提供的描述信息，通常保存在 EEPROM，扫描还可以依从站能力走 CoE 查 PDO。应用建立的 `ec_slave_config_t` 保存期望的位置、身份和映射，主站将它与已扫描的物理设备绑定。[主站扫描入口](../master/fsm_master.c#L222) · [单从站扫描](../master/fsm_slave_scan.c#L174) · [从站配置绑定](../master/slave_config.c#L254)

**配置**由 `fsm_slave_config.c` 按设备能力和应用配置逐步推进，涉及邮箱 SM、PDO 分配和映射、过程数据 SM、FMMU、DC 以及 AL 状态切换。`fsm_pdo.c` 与 `fsm_pdo_entry.c` 负责 PDO 和条目级的分配、读写流程。应用注册了一个有效的配置句柄时，物理设备仍可能因位置或身份不匹配而未绑定。[配置状态机](../master/fsm_slave_config.c#L248) · [PDO 配置](../master/fsm_pdo.c) · [FMMU 配置步骤](../master/fsm_slave_config.c#L1325)

**邮箱**承载 CoE SDO、FoE 文件传输、SoE 参数、EoE 以太网、VoE 等不同类型的通信。SDO 用索引和子索引单独访问对象字典，PDO 根据预先映射的顺序交换周期数据。`ethercat sdos` 列出对象元数据，`ethercat upload` 执行对象读取。`fsm_coe.c` 处理包括 SDO Info 和对象传输在内的 CoE 流程。邮箱请求和周期 PDO 可以共用总线带宽，应用应关注周期负载。[邮箱封装](../master/mailbox.c) · [CoE 状态机入口](../master/fsm_coe.c#L197) · [板卡字典实测](IGH_ETHERCAT_DIGITAL_IO_REPORT.md)

**DC（Distributed Clocks）** 用于同步从站时钟及 SYNC0 等事件。用户态定时器决定应用何时运行，DC 决定参与从站在统一时间基准下何时触发。官方 `dc_user` 例程既用 `CLOCK_MONOTONIC` 和绝对时间睡眠驱动应用，又调用 `ecrt_master_application_time()`、参考时钟同步和从站时钟同步函数。这两类时序都要观察。[官方 DC 示例](../examples/dc_user/main.c#L157) · [IgH 应用接口](https://docs.etherlab.org/ethercat/1.6/doxygen/group__ApplicationInterface.html)

## 8. Linux 线程、锁和内存顺序

### 谁负责循环收发

- **Idle 阶段**的 `EtherCAT-IDLE` 内核线程主动接收、推进主站及从站状态机、排队和发送。这解释了没有用户应用时也能扫描从站并看到 EtherCAT 帧。
- **激活后**由应用循环负责正常的周期收发。`EtherCAT-OP` 内核线程继续推进管理状态机，准备所需数据报。主站发送入口检查准备进度，按需注入这些管理数据报。停止应用的周期收发会影响管理数据报上总线的时机。
- **EoE 线程**在有已打开的 EoE 接口时通过注册的回调协调收发。用户态路径在激活 ioctl 中安装 IgH 内部回调，内核示例 `mini` 注册自己的回调。

[Idle 线程](../master/master.c#L1530) · [Operation 线程](../master/master.c#L1603) · [发送时注入管理数据报](../master/master.c#L2446) · [EoE 线程](../master/master.c#L1728)

### 为什么有不同的锁和屏障

| 遇到的问题 | 在 IgH 里怎么找 | 对应的 Linux 概念 |
|---|---|---|
| 两条执行路径同时操作主站收发队列 | 字符设备的发送、接收和域排队处理使用 `io_mutex`，内部收发回调也用它。`mini` 的定时器与 EoE 回调用应用自己的 `master_spinlock`。 | 互斥与临界区。锁保护多个执行上下文共享的状态，锁的使用取决于调用上下文。 |
| 申请主站时扫描还在进行 | 主站通过 `scan_sem` 保护扫描状态，再通过 `wait_event_interruptible()` 等待 `scan_busy` 清除。 | 等待队列让线程等待条件成立，等待期间可让出 CPU。 |
| 状态机刚准备好数据报，应用线程要接手 | Operation 线程发布 `injection_seq_fsm`，发送路径用 acquire 读取并确认已接收。 | release/acquire 约束跨 CPU 的可见性和顺序。 |
| 网卡必须在 CPU 写完描述符后再读取 | TX 的 `dma_wmb()` 在发布描述符前约束顺序，RX 的 `dma_rmb()` 在观察到完成后约束读取。 | CPU 与设备的内存顺序，使用 DMA 专用屏障。 |

`ec-io-test` 由单一应用线程按顺序调用 IgH 并读写 PDO，应用内无需再为这一组操作加自旋锁。若将来有 GUI 或控制线程，可让周期线程独占 IgH 句柄和 PDO 缓冲区，其他线程传递设定值与状态快照。内核把若干设备操作各自加锁，应用需要自行管理跨调用和跨线程的共享数据。[主站锁成员](../master/master.h#L205) · [内部回调锁](../master/master.c#L553) · [域排队 ioctl](../master/ioctl.c#L3545) · [mini 的周期锁和回调](../examples/mini/mini.c#L309)

`ec-io-test` 用 `clock_nanosleep(CLOCK_MONOTONIC, TIMER_ABSTIME, ...)` 按计划时间唤醒，减少延迟积累。`SCHED_FIFO` 调整线程优先级，CPU 亲和性约束可运行的 CPU，`mlockall()` 减少内存换页带来的延迟。这些机制影响应用的执行时延，实际周期和抖动仍需测量。内核态代码也需区分初始化的可睡眠上下文与周期回调，IgH 头文件的 `blocking` 和 `rt_safe` 标注可作为阅读入口。[板端应用调度与循环](../mycode/ec-io-test.c#L187) · [官方 API 使用约束](https://docs.etherlab.org/ethercat/1.6/doxygen/apiusage.html) · [Linux 内核锁与 PREEMPT_RT](../../sdk/kernel-6.1/Documentation/locking/locktypes.rst)

## 9. 编译、部署和调试应该看哪一层

Autotools 的 `configure` 选择功能、驱动版本并生成 Kbuild。Linux Kbuild 按目标内核配置编译 `.ko`，`modpost` 检查模块引用哪些符号。用户库和 CLI 走用户态交叉编译。在 RK3568 上，至少有三种兼容性要分别核对。

| 边界 | 核对项 |
|---|---|
| Linux 内核与 `.ko` | 目标架构、运行内核 release、内核配置和 `Module.symvers`。相同的 `vermagic` 字符串只能覆盖部分兼容性条件。 |
| 用户库或 CLI 与 IgH 驱动 | `EC_IOCTL_VERSION_MAGIC` 和 ioctl 参数布局。用户库及 CLI 打开设备时会检查版本。 |
| 用户程序与板端系统 | ELF 架构、动态链接器路径、glibc 和 `libethercat`。PC 能交叉编译成功与板上动态链接能否成功需要分别确认。 |

[板卡构建与部署指南](IGH_ETHERCAT_BUILD_GUIDE.md) · [ioctl 编号定义](../master/ioctl.h#L39) · [用户库版本检查](../lib/common.c#L102)

| 观察到的问题 | 先看哪里 |
|---|---|
| 找不到 `/dev/EtherCAT0` | 查 `ethercat.service`、已加载模块、`main_devices` 参数和字符设备注册。 |
| 有主站节点但网卡未绑定或链路断开 | 查 `lspci -k`、`igb_probe()`、`ecdev_offer()` 与链路报告。 |
| 有从站但一直进不了 OP | 查 `ethercat slaves -v`、身份匹配、配置的 PDO/SM/DC 和从站 AL 状态错误。 |
| 从站显示 OP 但 WC 不完整 | 对比 `ethercat domains` 的实际 WC 和预期值，检查域映射与周期应用是否持续收发。 |
| GDB 命中断点后通信间隔变长 | 先区分应用暂停与运行时的总线故障。查看变量用 GDB，评估正常周期用持续运行时的应用统计和 PCAP。 |

[板卡使用指南](IGH_ETHERCAT_USAGE_GUIDE.md) · [用户态 GDB 调试指南](IGH_ETHERCAT_GDB_GUIDE.md)

## 10. 不接板也能做的源码练习

1. **追发送请求。** 从 `mycode/ec-io-test.c` 的 `ecrt_master_send()` 跟到库的 ioctl 封装，再找同编号的内核处理项、`ndo_start_xmit` 和 `igb_tx_map()`。标记锁、数据复制、DMA 映射和寄存器写入分别发生在哪一步。
2. **追一个 PDO 条目。** 以 `0x7010:00` 为例，从实测 SM2/RxPDO 表出发，找到 `reg_pdo_entry_pos` 返回域偏移的语句，再看 `ec_fmmu_config_page()` 怎样把逻辑地址与从站缓冲区关联。
3. **画线程和数据图。** 把用户周期线程、Idle/Operation 内核线程和 EoE 线程画成三条时间线，在数据报队列上标出 `io_mutex` 和注入序号。再用已有的 PCAP 对照同一数据报的发出、返回及 WC。
4. **对照两种驱动。** 在 `ec_gen_device_create_socket()` 找到 `PF_PACKET`，在 I210 的 `igb_probe()` 找到 `ecdev_offer()` 分支。解释为什么在两个实现里，`tcpdump` 能看到的接口不同。

可继续读 [mini 内核模块解析](IGH_MINI_EXAMPLE_ANALYSIS.md)、[IgH 驱动接口参考](https://docs.etherlab.org/ethercat/1.6/doxygen/group__DeviceInterface.html) 和 [Linux DMA API 指南](https://docs.kernel.org/core-api/dma-api-howto.html)。
