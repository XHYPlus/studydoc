# RK3568 上的 IgH EtherCAT 主站：新手入门与实操

本文面向第一次接触 EtherCAT、Linux 实时主站或 IgH 命令行工具的读者。目标不是只给出命令，而是让你知道：**这条命令在查什么、正常结果是什么、结果背后发生了什么，以及下一步该做什么。**

本文说明的是这块 RK3568 板卡上已部署的现场实例。其他 EtherCAT 从站的 PDO、邮箱、状态和命令输出可能不同。

> **操作安全提示**
>
> `ec-io-test` 会周期性写从站的 8 位数字输出，并依次移动输出位。接有继电器、电机、气缸或其他执行器时，输出变化可能让设备动作。初次测试请先断开执行器或确保设备处于安全状态，并确认现场人员知道即将进行输出测试。
>
> `ethercat states -p0 INIT` 会改变从站状态；不要在另一个控制程序正运行时执行。`reg_write`、`sii_write` 和 `alias` 会写从站寄存器或 EEPROM，本入门文档只介绍用途，不建议初学者随意尝试。

## 本文使用的硬件和软件

| 项目 | 本板实际配置 |
|---|---|
| 板卡 | 野火 LubanCat-2，RK3568 |
| Linux 内核 | `6.1.99-rt36-rk356x`，PREEMPT_RT 实时内核 |
| IgH EtherCAT Master | 1.6.13 |
| EtherCAT 网卡 | mini-PCIe Intel I210，由 IgH 驱动 `ec_igb` 接管 |
| 从站 | 合广 LAN9252-DIGIO，8 路数字输入/输出，支持分布式时钟 |
| 示例应用 | `/usr/local/bin/ec-io-test`，源码见本仓库 `ec-io-test.c` |

本文中的终端输出采自板卡测试记录，主要为 2026-11-10 的空总线和从站在线测试。它们用于解释“正常时大致会看到什么”，实际计数和时序会随运行时间、内核版本、网线和负载变化。

---

## 1. 先建立整体概念

### 1.1 EtherCAT 系统里有哪些角色？

可以先把 EtherCAT 想成一条专用的工业通信线路：主站按固定节拍发出数据帧，帧经过从站时，从站读取属于自己的输出数据，并把输入数据写回帧中。主站收到绕行后的帧，就能得到整条总线上设备的状态和输入值。

```text
运行应用程序的 RK3568 主站
        │
        │ EtherCAT 网线（本板由 Intel I210 发帧）
        ▼
LAN9252 从站 ──（也可以继续连接其他 EtherCAT 从站）
```

- **主站（Master）**：控制 EtherCAT 通信、配置从站、周期性收发数据的设备。本例是 RK3568 上的 IgH 主站。
- **从站（Slave）**：连接在 EtherCAT 总线上的设备。本例是 LAN9252-DIGIO 数字输入/输出模块。
- **ESC（EtherCAT Slave Controller，从站控制器）**：从站中负责处理 EtherCAT 帧和过程数据的硬件。LAN9252 芯片包含 EtherCAT 从站控制器功能。
- **网卡驱动**：负责把主站的 EtherCAT 帧发到 I210 网卡并接收返回帧。本板使用 `ec_igb`，不是 Linux 普通网络使用的 `igb` 驱动。

本板还有一条 USB RNDIS 链路供开发主机 SSH 登录板卡；它只是登录通道，**不是** EtherCAT 通信链路。EtherCAT 数据走 RK3568 上的 I210 和接到它的 EtherCAT 网线。

### 1.2 本板软件各做什么？

```text
你输入的命令 / 控制程序
          │
          ▼
  /dev/EtherCAT0       ← 用户空间访问主站的设备节点
          │
          ▼
  ec_master.ko         ← IgH 主站核心：发现和配置从站、管理周期数据
          │
          ▼
  ec_igb.ko            ← I210 的 EtherCAT 驱动
          │
          ▼
  I210 网卡 ───── EtherCAT 网线 ───── LAN9252 从站
```

这些文件的作用：

| 文件或组件 | 简单解释 |
|---|---|
| `ec_master.ko` | Linux 内核模块，提供主站核心功能。`.ko` 是 Linux 可加载内核模块文件。 |
| `ec_igb.ko` | 内核模块，把 I210 网卡交给 EtherCAT 主站专用收发。 |
| `/dev/EtherCAT0` | 内核创建的设备节点；命令行工具和用户程序通过它与主站通信。当前权限为 `root` 专用。 |
| `ethercat` | 查询从站、查看 PDO、读写 SDO 等命令行工具。 |
| `ethercatctl` | 启动或停止主站驱动的脚本。 |
| `ethercat.conf` | 指定主站要接管哪张网卡、使用哪个 EtherCAT 网卡驱动。 |
| `libethercat.so`、`ecrt.h` | IgH 用户程序开发库和头文件。写自己的周期控制程序时使用。 |
| `ec-io-test` | 本项目的最小周期通信示例；它会真正激活主站并写数字输出。 |

### 1.3 PDO 和 SDO：两种不同用途的数据

初学者最容易混淆的是 **PDO** 和 **SDO**。

- **PDO（Process Data Object，过程数据对象）**：用于实时、周期交换的输入和输出。例如每 1 ms 读取数字输入、更新数字输出。可以把它理解为“每个控制周期都要交换的工作数据”。本板 LAN9252 的 PDO 数据每方向 1 字节。
- **SDO（Service Data Object，服务数据对象）**：用于非周期地读写参数或设备对象，例如修改驱动器参数。可把它理解为“偶尔访问的设置和诊断数据”。SDO 通常通过从站的 **Mailbox（邮箱）** 传送。
- **Mailbox（邮箱）**：主站和从站传送 CoE/SDO 等非周期消息的缓冲区。它不是 PDO 的过程数据区，两种通信路径不要混为一谈。

本板 LAN9252 的 SII 报告邮箱接收和发送大小都是 `0`。虽然它列出了 CoE 等支持协议，但本次实测 SDO 字典为空，SDO 读写也失败。因此，本板当前验证成功的实际通信方式是 **PDO**；不要把 SDO 命令失败误判为 PDO 也坏了。

### 1.4 从站状态：INIT、PREOP、SAFEOP、OP

从站状态由 EtherCAT 的 **AL（Application Layer，应用层）状态机**管理。它表示从站目前完成到哪一步，并不等同于主站内核的运行阶段。

| 状态 | 入门理解 | 通常什么时候看到 |
|---|---|---|
| `INIT` | 刚开始，主站和从站还没有完成常规通信设置。 | 启动早期，或执行 `ethercat states -p0 INIT` 复位后。 |
| `PREOP` | 已完成基本发现和邮箱相关的准备，但尚未开始常规 PDO 周期交换。 | 主站已启动、没有周期应用运行时；本板此时通常正常显示 PREOP。 |
| `SAFEOP` | 输入过程数据可更新，输出通常仍处于安全状态；主站正在完成运行前检查。 | 应用配置和启动过程中的过渡阶段。 |
| `OP` | 从站进入正常运行状态，可以按配置交换 PDO。 | 周期应用成功配置并激活后。 |

一般流程可以简化为：

```text
主站扫描总线：INIT → PREOP
周期应用配置并激活：PREOP → SAFEOP → OP
```

注意：从站显示 `OP` **并不能单独证明过程数据正常**。还要看域的 Working Counter（第 1.7 节）。本板的实测也发现，应用退出后从站可能继续停在 OP；重新运行或更换配置前可先复位到 INIT，具体见第 5.3 节。

### 1.5 SM、PDO 映射和 Domain 分别是什么？

这几个词会一起出现在 `ethercat pdos`、`ethercat domains` 和应用程序中：

- **SM（SyncManager，同步管理器）**：从站内部管理数据缓冲区的机制。可以先把它看成“从站内部的数据通道/邮箱管理器”。PDO 数据经过配置的 SM 在主站和从站之间传递。
- **PDO 映射（PDO mapping）**：定义每个 PDO 里包含哪些数据项、各占多少位。例如本板输出 PDO 有一个 8 位的 `0x3101:01`，输入 PDO 有一个 8 位的 `0x3001:01`。
- **Domain（域）**：IgH 将一个应用所需的 PDO 数据项组织成的过程数据块。应用注册 PDO 后，主站把它们放入域；应用每个周期读写域中的字节。
- **FMMU（Fieldbus Memory Management Unit）**：主站配置从站的逻辑地址映射机制，让 EtherCAT 帧中的逻辑地址对应到从站内部 PDO 数据区。初学时可以把它理解为“把域里的数据地址接到从站实际输入/输出区的映射表”。

本板应用创建的 Domain 只有两个字节：

```text
域偏移 0：输出字节（主站 → LAN9252）
域偏移 1：输入字节（LAN9252 → 主站）
```

### 1.6 `Idle`/`Operation` 和 `PREOP`/`OP` 是两套不同状态

`ethercat master` 显示的主站 `Phase` 与 `ethercat slaves` 显示的从站 AL 状态不是同一件事：

- **主站 `Idle`**：IgH 主站已加载，内核线程可以做总线扫描和维护；没有用户应用在请求主站并运行周期控制。没有应用时从站通常停在 PREOP。
- **主站 `Operation`**：有用户应用请求主站，主站进入应用使用阶段。
- **从站 `PREOP`/`OP`**：单个从站 AL 状态，表示它自身处于何种 EtherCAT 状态。

典型搭配：

```text
尚未运行 ec-io-test：Phase=Idle，Slaves 中显示 PREOP
正在运行 ec-io-test：Phase=Operation，Active=yes，Slaves 中显示 OP
```

### 1.7 什么是 Working Counter（WC，工作计数器）？为什么本板期望值是 3？

**WC（Working Counter，工作计数器）**是 EtherCAT 数据报文中的应答计数。主站用它判断数据报文经过从站时，预期的读写操作有没有真正执行。WC 达到预期值，表示本域中的过程数据交换得到了预期应答；它不是“从站数量”，也不是百分比。

本板的 Domain 同时包含一个输出 PDO 和一个输入 PDO，主站使用混合读写的 **LRW** 报文：

- 输出方向的 FMMU 在 LRW 下使 WC 增加 2；
- 输入方向的 FMMU 在 LRW 下使 WC 增加 1。

因此，这个单从站域的期望值为：

```text
1 个输出 FMMU × 2 + 1 个输入 FMMU × 1 = 3
```

所以应用运行时常见的：

```text
Domain0: ... WorkingCounter 3/3
```

表示当前 WC 为 3、期望 WC 为 3。IgH 源码中该计算见 `ethercat/master/datagram_pair.c`，比较逻辑见 `ethercat/master/domain.c`。

启动最初几个周期出现 `WC=0` 或“不完整”可能是状态切换的瞬态；如果稳态持续 `WC=0`，则说明 PDO 映射/从站状态/通信配置需要排查，不能只看从站是否显示 OP。

### 1.8 DC 是什么？

**DC（Distributed Clocks，分布式时钟）**是从站间的时钟同步机制。主站可以选一个从站作为参考时钟，让多个支持 DC 的设备按同步节拍执行输入采样或输出更新。

本板 LAN9252 报告支持 64 位 DC。示例程序可以通过 `-d` 设置 SYNC0 周期；本入门的普通 PDO 测试不要求启用 DC。只有在应用确实需要同步多个设备、或需要使用从站的同步事件时才考虑 DC。启用和切换配置前请先阅读第 5.3 节的重启提示。

### 1.9 主站怎样收发帧？

EtherCAT 使用标准以太网帧承载专用 EtherCAT 数据报文。主站发出帧，帧经过总线上的从站时，从站在帧经过的过程中读取或更新属于自己的数据，然后帧返回主站。这个“经过时处理”的方式使一个数据报文可以服务于多个从站。

- `Tx frames`：累计发送帧数。
- `Rx frames`：累计收到的帧数。
- `Link: UP`：物理网线链路已建立。
- `Link: DOWN`：物理链路未建立；检查接线和从站供电。

帧数持续增加说明有通信帧在收发，但**单看帧数不能证明 PDO 过程数据正确**，应同时检查 `ethercat domains` 的 WC。

---

## 2. 第一次使用：从检查到看到从站

### 2.1 在哪里执行命令？

EtherCAT 工具运行在 **RK3568 板子上**。可以通过板子的串口登录，或者在开发主机仓库根目录使用 `board-ssh.sh` 远程执行命令。

板端工具目录不在默认 PATH 中，登录板子后先执行：

```bash
export PATH=/usr/local/etherlab/bin:/usr/local/etherlab/sbin:$PATH
```

例如从主机直接查询：

```bash
./board-ssh.sh 'export PATH=/usr/local/etherlab/bin:$PATH; ethercat slaves'
```

`board-ssh.sh` 是开发主机上的连接脚本；`ethercat` 命令本身要在板子上执行。

### 2.2 检查主站服务

```bash
systemctl status ethercat --no-pager
```

历史测试输出：

```text
● ethercat.service - EtherCAT Master Kernel Modules
   Loaded: loaded (/lib/systemd/system/ethercat.service; enabled; vendor preset: enabled)
   Active: active (exited) ...
```

解释：

- `enabled` 表示系统配置了开机启动。
- `active (exited)` 对这个 oneshot 服务是正常的：服务脚本完成加载模块后退出，真正持续运行的是内核主站线程，不是一个一直挂着的 shell 进程。
- 板子没有可靠 RTC，历史输出里的日期可能不准确；要判断板子运行多久，使用 `uptime`。

也可以用 IgH 自带脚本检查：

```bash
ethercatctl status
```

输出示例：

```text
Checking for EtherCAT master 1.6.13
Master0  running
```

### 2.3 检查 I210 和 EtherCAT 模块

```bash
lsmod | grep -E '^(ec_master|ec_igb)'
```

预期能看到 `ec_master` 和 `ec_igb`。然后检查：

```bash
ls -l /dev/EtherCAT0
```

该节点由内核自动创建，历史测试权限为 `crw------- root root`。这表示通常需要 root 才能运行工具和周期应用。若你不是 root，使用 `sudo`；具体环境若没有 sudo，则从 root shell 执行。

### 2.4 检查网线和从站

```bash
export PATH=/usr/local/etherlab/bin:$PATH
ethercat master
ethercat slaves
```

从站在线时的简化输出示例：

```text
Master0
  Phase: Idle
  Active: no
  Slaves: 1
  Ethernet devices:
    Main: 00:05:b7:00:b5:1c (attached)
      Link: UP
      Tx frames:   66830
      Rx frames:   66829
      Tx errors:   0
```

```text
0  0:0  PREOP  +  9252 8 Ch. Dig. In-/Output 2xMII
```

逐项看：

1. `attached`：I210 已交给 EtherCAT 主站驱动。
2. `Link: UP`：I210 到相邻 EtherCAT 设备的网线链路已建立。
3. `Slaves: 1`：扫描到一个从站。
4. `PREOP +`：扫描到的从站当前在 PREOP，`+` 表示没有扫描/配置错误标志。没有周期应用运行时，这是正常状态。

如果 `Link: DOWN` 或 `Slaves: 0`：先检查 EtherCAT 网线是否接在 I210 与从站之间、从站是否上电，再看：

```bash
dmesg | grep -i 'Link state'
```

连接建立时历史记录中出现过：

```text
EtherCAT 0: Link state of ecm0 changed to UP.
```

不要把 USB RNDIS 登录网线当成 EtherCAT 网线；EtherCAT 物理链路使用 I210。

---

## 3. 启停主站和主站配置

### 3.1 主站启动脚本做了什么？

查看配置：

```bash
cat /usr/local/etherlab/etc/ethercat.conf | grep -E '^(MASTER0_DEVICE|DEVICE_MODULES|UPDOWN_INTERFACES)='
```

本板的关键配置：

```ini
MASTER0_DEVICE="ff:ff:ff:ff:ff:ff"
DEVICE_MODULES="igb"
UPDOWN_INTERFACES=""
```

解释：

- `MASTER0_DEVICE` 指主站 0 要绑定的网卡。这里的全 `ff` 是特殊广播 MAC，表示接受第一个符合条件的 EtherCAT 网卡；不是让网卡真的使用这个 MAC。
- `DEVICE_MODULES="igb"` 让 `ethercatctl` 加载 IgH 的 `ec_igb` 驱动。
- 当前生效配置在 `/usr/local/etherlab/etc/ethercat.conf`。不要误改到旧位置 `/etc/sysconfig/ethercat`，那里不是这份部署使用的配置。

启动：

```bash
ethercatctl start
```

停止：

```bash
ethercatctl stop
```

重启：

```bash
systemctl restart ethercat
```

启动过程可以概括为：

```text
ecthercatctl 读取 ethercat.conf
  → 加载 ec_master.ko 并传入网卡参数
  → 加载 ec_igb.ko
  → ec_igb 发现 I210 并把它交给 ec_master
  → 主站创建内核线程、扫描总线
  → /dev/EtherCAT0 出现
```

启动后确认：

```bash
ethercatctl status
ethercat master
ethercat slaves
```

### 3.2 `stop` 时出现 igb 警告怎么办？

本板执行 `ethercatctl stop` 时曾看到：

```text
modprobe: FATAL: Module igb not found in directory /lib/modules/6.1.99-rt36-rk356x
```

这是因为停止脚本卸载 `ec_igb` 后尝试装回 Linux 原生 `igb`，而当前内核没有安装这个模块。若随后 `lsmod` 中没有 `ec_master`/`ec_igb` 且 `/dev/EtherCAT0` 消失，说明 EtherCAT 模块已经停止；该提示在本板配置下是预期现象。

### 3.3 重要注意：不要随意手工加载 `ec_master`

主站网卡参数在加载 `ec_master` 时传入。如果先手工执行了不带参数的：

```bash
modprobe ec_master
```

`ethercatctl start` 之后再尝试加载可能不会重新应用 `main_devices` 参数。若出现找不到主站或 `/dev/EtherCAT0` 不存在，按正确依赖顺序卸载再由脚本启动：

```bash
rmmod ec_igb
rmmod ec_master
ethercatctl start
```

这属于维护操作，正在运行的控制应用应先正常退出；不要在生产控制过程中直接卸载模块。

---

## 4. `ethercat` 命令怎么读、怎么选从站？

### 4.1 通用格式

```text
ethercat <命令> [选项] [参数]
```

查看总帮助或单条命令帮助：

```bash
ethercat --help
ethercat slaves --help
ethercat upload --help
```

常用通用规则：

| 规则 | 解释 |
|---|---|
| 主站编号 | 默认查询所有主站；`-m0` 表示主站 0。 |
| 从站位置 | `-p0` 表示总线上的绝对位置 0（第一台从站）。本板只有一台从站，所以位置为 0。 |
| 十六进制数 | 通常写成 `0x...`，例如厂商 ID `0x000004dc`。 |
| 退出码 | `echo $?` 可以查看上一条命令的退出码；0 通常表示命令执行成功，非 0 表示参数、设备或通信操作出错。输出为空不一定代表出错，要看命令含义。 |
| 权限 | `/dev/EtherCAT0` 当前为 root 专用，普通用户通常需要 root 权限执行。 |
| 子命令缩写 | 若前缀唯一可缩写，例如 `ethercat sl` 可代表 `ethercat slaves`。初学时建议写全，减少歧义。 |

**特别注意 SDO 的参数格式：**在术语里常把索引和子索引写成 `0x3001:01`，但这个命令行工具要求它们作为两个参数：

```bash
# 正确：索引 0x3001，子索引 01
ethercat upload -p0 0x3001 01

# 错误：把它们连成一个参数
# ethercat upload -p0 0x3001:01
```

### 4.2 先学会看 `ethercat master`

```bash
ethercat master
```

本板从站在线、没有周期应用时，输出重点如下：

```text
Master0
  Phase: Idle
  Active: no
  Slaves: 1
  Ethernet devices:
    Main: 00:05:b7:00:b5:1c (attached)
      Link: UP
      Tx frames:   66830
      Rx frames:   66829
      Tx errors:   0
    Common:
      Lost frames: 0
  Distributed clocks:
    Reference clock:   Slave 0
    DC reference time: 0
    Application time:  0
```

字段解释：

- `Master0`：主站编号 0。
- `Phase: Idle`：主站已运行，但当前没有周期应用使用主站。
- `Active: no`：没有应用完成主站激活。运行 `ec-io-test` 后会看到 `Active: yes`。
- `Slaves: 1`：主站发现一台从站。
- `Main ... (attached)`：主站已绑定 I210。
- `Link: UP`：网线链路正常。
- `Tx frames` / `Rx frames`：累计发送/收到的帧数。空闲主站也会发扫描和状态维护报文，因此计数可能继续增加。
- `Tx errors` / `Lost frames`：发送错误和丢帧统计。不要仅凭一个历史累计值判定当前故障；观察它是否持续增长，并结合 `Link` 和运行时 WC 判断。
- `Distributed clocks`：分布式时钟信息。`Reference clock: Slave 0` 表示选定从站 0 为参考钟；应用时间为零时不代表 PDO 故障。

如果总线空，主站仍可能正常显示，只是 `Link: DOWN`、`Slaves: 0`，这是“主站在、从站不在”的状态。

### 4.3 查看从站：`ethercat slaves`

```bash
ethercat slaves
```

本板空闲期输出：

```text
0  0:0  PREOP  +  9252 8 Ch. Dig. In-/Output 2xMII
```

可以按下面方式读：

```text
位置  别名:相对位置  状态  错误标记  从站名称
 0       0:0         PREOP     +      9252 ...
```

- 第一列 `0`：总线位置，从 0 开始编号。
- `0:0`：别名地址和相对位置；本例没有配置别名。
- `PREOP`：从站 AL 状态，见第 1.4 节。
- `+`：没有错误标记；若看到 `E`，应查看详细信息和状态码。
- 名称：从站提供的设备名称。

更详细的身份、端口、邮箱和 DC 信息：

```bash
ethercat slaves -v
```

本板报告的重点字段：

```text
Identity:
  Vendor Id:       0x000004dc
  Product code:    0x0000000d
  Revision number: 0x00000001
DL information:
  Distributed clocks: yes, 64 bit
Port  Type  Link  Loop
   0  MII   up    open
   1  MII   down  closed
Mailboxes:
  Standard  RX: 0x0000/0, TX: 0x0000/0
  Supported protocols: EoE, CoE, FoE
```

- `Vendor Id`、`Product code` 和 `Revision number` 是从站身份信息。应用程序用厂商 ID 和产品码匹配设备。
- `Port 0 ... up/open` 表示从站面向主站的端口链路已建立。
- `Mailboxes ... /0` 表示报告的邮箱大小为 0；虽然列表中列出了协议名，但本板实测 SDO 访问失败，见第 6.2 节。
- `Distributed clocks: yes` 表示从站硬件声明支持 DC，不代表应用已经启用 DC。

### 4.4 查看 PDO 布局：`ethercat pdos`

```bash
ethercat pdos
```

本板的实测输出：

```text
SM0: PhysAddr 0x0f01, DefaultSize    0, ControlRegister 0x44, Enable 9
  RxPDO 0x1a00 "Byte 0"
    PDO entry 0x3101:01,  8 bit, "Output"
SM1: PhysAddr 0x1000, DefaultSize    0, ControlRegister 0x00, Enable 1
  TxPDO 0x1600 "Byte 0"
    PDO entry 0x3001:01,  8 bit, "Input"
```

读法：

- `SM0` 和 `SM1` 是两个同步管理器，负责管理从站内部的数据通道。
- 每个 `PDO entry` 是一个具体数据项。`8 bit` 表示一个字节。
- `0x3101:01` 是输出项，主站写、从站接收；`0x3001:01` 是输入项，从站提供、主站读取。
- RxPDO/TxPDO 的方向是**从从站视角命名**：Rx 表示从站接收（主站输出），Tx 表示从站发送（主站输入）。本设备的 PDO 编号与常见编号习惯不同，应以实际 `pdos` 输出为准。
- `0x3101:01` 的冒号是对象字典索引/子索引的常见写法；在 `ethercat upload/download` 命令中要拆成两个参数。

简化后的数据布局：

```text
主站域中的字节 0 ──输出──▶ LAN9252 的 0x3101:01（8 位数字输出）
主站域中的字节 1 ◀─输入── LAN9252 的 0x3001:01（8 位数字输入）
```

### 4.5 查看版本和其他信息

```bash
ethercat version
```

本板输出：

```text
IgH EtherCAT master 1.6.13 unknown
```

`unknown` 是构建版本后缀未提供，不代表软件版本无法识别。

其他常用查询：

| 命令 | 用途 | 初学者如何理解 |
|---|---|---|
| `ethercat domains` | 查看已创建的数据域和 WC | 只有应用注册 PDO 并激活后才有内容。 |
| `ethercat data` | 输出域里的原始字节 | 调试输入输出时看当前过程映像；建议用 `hexdump -C` 格式化。 |
| `ethercat config` | 查看用户应用注册的从站配置 | 应用运行期间才有配置内容。 |
| `ethercat cstruct` | 把从站 PDO 信息转换成 C 结构 | 写 IgH C 应用时可参考生成结果。 |
| `ethercat graph` | 输出总线拓扑图描述 | 可供 Graphviz 等工具绘图。 |
| `ethercat eoe` | 查看 EoE 虚拟网卡 | 没有使用 EtherCAT 隧道网络时通常全为 0。 |
| `ethercat crc` | 查看从站端口错误计数 | 用于辅助判断端口/链路质量；结合计数变化、WC 和实际通信一起判断。 |
| `ethercat sdos` | 查看 SDO 对象字典 | LAN9252 历史实测为空，`digital_io` 可列出字典。见 [板卡实测记录](IGH_ETHERCAT_DIGITAL_IO_REPORT.md)。 |

### 4.6 用 ecdbgm0 实时抓 EtherCAT 报文

板上的 I210 由 IgH 原生驱动 `ec_igb` 接管。主站正常收发时，`tcpdump -i any` 实测仍为 0 帧。启用 `--enable-debug-if` 的 IgH 会创建主站 0 的虚拟调试网口 `ecdbgm0`。将它设为 `UP` 后，IgH 会把主站的发送帧和接收帧复制到这个接口，板端 `tcpdump` 可以直接监听。[调试接口的编译和部署](IGH_ETHERCAT_BUILD_GUIDE.md#66-启用-ecdbgm0-抓包接口)

#### 最简抓包

在板端以 root 开启接口并开始抓包，报文保存到 `/tmp/ethercat.pcap`。

```bash
ip link set dev ecdbgm0 up
tcpdump -i ecdbgm0 -w /tmp/ethercat.pcap 'ether proto 0x88a4'
```

按 **Ctrl+C** 停止 `tcpdump`，再关闭接口。

```bash
ip link set dev ecdbgm0 down
```

停止抓包后，在 **PC 的 SDK 根目录**执行。文件会保存到 PC 当前目录的 `ethercat.pcap`。

```bash
./board-ssh.sh 'cat /tmp/ethercat.pcap' > ethercat.pcap
```

#### 限时抓包和验证

在板端以 root 执行。下面每次生成一个新文件，最多抓 1000 帧，15 秒到时结束。抓包完成后关闭镜像接口，EtherCAT 主站继续运行。

```bash
ip -br link show dev ecdbgm0
/usr/local/etherlab/bin/ethercat master -m 0
capture=$(mktemp /tmp/ethercat-ecdbgm0.XXXXXX.pcap)
ip link set dev ecdbgm0 up
timeout -s INT 15 tcpdump -i ecdbgm0 -nn -s 0 -c 1000 -w "$capture" 'ether proto 0x88a4'
ip link set dev ecdbgm0 down
printf 'PCAP: %s\n' "$capture"
tcpdump -nn -e -r "$capture" -c 3
```

- `ether proto 0x88a4` 只匹配 EtherCAT 以太网帧，`-s 0` 保留完整报文。超时前如果已经抓到部分帧，文件仍可读取。
- `ecdbgm0` 不需要配置 IP。模块重载或板卡重启后，抓包前再次执行 `ip link set dev ecdbgm0 up`。镜像开启时会增加板端处理开销，抓完后用 `down` 关闭。
- 如果接口不存在，先确认服务已启动、I210 已绑定，再核对已加载模块是否包含调试接口。如果接口已开启但抓不到帧，检查 `ethercat master -m 0` 的 `Link` 和收发计数。
- 板端 `tcpdump` 可能显示 `ethertype Unknown (0x88a4)` 并打印多行十六进制内容。要统计文件帧数，可在装有 TShark 的主机上运行 `tshark -r 文件名.pcap -Y ecat -T fields -e frame.number | wc -l`。

在开发主机的 SDK 根目录运行下面的命令，把右侧路径换成板端输出的实际文件名。用 Wireshark 打开副本，在**显示过滤器**里输入 `ecat` 可查看 EtherCAT 命令和工作计数器。

```bash
./board-ssh.sh 'cat /tmp/ethercat-ecdbgm0.XXXXXX.pcap' > ethercat-capture.pcap
```

2026-11-30 实测，`tcpdump` 从 `ecdbgm0` 实时抓到 1000 帧完整的 `0x88a4` 报文，`packets dropped by kernel` 为 0。测试时主站为 `Idle`，`digital_io` 从站为 `PREOP`，这份样本记录的是空闲总线流量。复测时另有 `38 packets dropped by interface` 的报告。排查抓包遗漏时，抓包前后可分别运行 `ip -s link show dev ecdbgm0` 比较虚拟接口的 RX 丢包计数。若需要核对物理链路上的帧或精确时序，可从 EtherCAT TAP 的监控口采样。[板端实测 PCAP](ethercat-ecdbgm0.pcap)

---

## 5. 运行周期 IO 示例

### 5.1 先确认测试条件

运行 `ec-io-test` 前，请确认：

1. `ethercat master` 显示 `Link: UP`、`Slaves: 1`。
2. `ethercat slaves` 能看到 LAN9252，状态至少已稳定扫描到 PREOP，标记为 `+`。
3. 测试数字输出不会使现场执行器发生危险动作。
4. 没有另一个周期控制程序正在占用主站。
5. 若刚运行过一次 `ec-io-test`，或准备切换 DC 配置，按第 5.3 节先复位从站。

### 5.2 运行一个短测试

示例运行 5 秒，周期为 1 ms（即 1000 次/秒）：

```bash
/usr/local/bin/ec-io-test -t 5000 -p 80 -a 2
```

参数说明：

| 参数 | 意思 |
|---|---|
| `-t 5000` | 运行 5000 毫秒，即 5 秒。 |
| `-p 80` | 请求 Linux `SCHED_FIFO` 实时调度优先级 80。它让周期线程获得较高调度优先级；这不等于硬实时保证。 |
| `-a 2` | 把测试进程绑定到 CPU 2。是否适合某块板取决于内核 CPU 隔离与系统负载。 |
| `-c 1000000` | 设置周期为 1,000,000 ns = 1 ms；这是程序默认值。 |
| `-d` | 启用 DC/SYNC0 配置。普通入门测试不需要加。 |
| `-q` | 不打印每秒状态行，适合减少日志干扰。 |

`ns` 是纳秒，`1 ms = 1,000,000 ns`；`Hz` 表示每秒次数，所以 `1 ms` 周期对应 `1000 Hz`。

示例程序运行时会按 8 位模式轮流设置数字输出，大约每 100 个周期（1 ms 周期下约 100 ms）移动一次输出位。**它不是只读测试，确实会写 DO。**

### 5.3 为什么重新运行前要把从站打回 INIT？

本板测试观察到：应用退出后，LAN9252 可能仍保持在 `OP`。若紧接着再次启动应用，特别是切换了 DC 配置，旧从站状态与新应用的 FMMU/同步设置可能不一致，曾出现从站显示 OP、但 WC 全程为 0。

重新运行前可按这个顺序复位：

```bash
# 确认旧的 ec-io-test 已退出；不要在其他控制程序运行时执行
ethercat states -p0 INIT
sleep 2
ethercat slaves
```

看到 `INIT` 后再启动测试：

```bash
/usr/local/bin/ec-io-test -t 5000 -p 80 -a 2
```

`states INIT` 是对从站状态的请求，不是卸载主站；之后新应用会重新配置并驱动状态转换。

### 5.4 如何理解成功输出？

本板 10 秒非 DC 测试的关键输出如下（截取自实测记录）：

```text
从站就绪（等了 0.0 s）: vendor=0x000004dc product=0x0000000d rev=0x00000001 "9252 8 Ch. Dig. In-/Output 2xMII"
PDO 偏移: 输出 off=0, 输入 off=1, 域大小=2 字节
主站已激活（Operation）：周期 1000000 ns (1000.0 Hz)，时长 10000 ms，SCHED_FIFO 80，CPU 2
[  1.0s] 周期=  1002 WC=3(OK) 抖动max=  64us out=0x04 in=0xff 输入变化=1 link=1 al=0x8 从站=1
...
== 汇总 ==
实际跑了        : 10000 个周期
工作计数器正确  : 9974 (99.74%)
工作计数器异常  : 26
  └ 无应答 26 次 / 不完整 0 次；首次@周期 0，最后@周期 25
  └ 全部集中在开头 => 只是 INIT->PREOP->SAFEOP->OP 的启动瞬态，稳态无丢包
周期抖动        : min 8 us, avg 11.4 us, max 70 us (9900 次采样)
从站状态        : link_up=1 al_states=0x08(OP) 从站数=1
```

每项含义：

- `从站就绪`：应用通过 IgH API 读到从站身份，并确认厂商 ID、产品码。
- `PDO 偏移`：输出占域映像 byte 0，输入占 byte 1，总大小 2 字节。
- `Operation`：应用已经请求并激活主站，进入周期数据交换阶段。
- `周期 1000000 ns (1000.0 Hz)`：每 1 ms 运行一次，理论上每秒 1000 次。
- `WC=3(OK)`：实际 WC 达到期望值 3。启动的最初几十个周期暂时不完整可能是状态切换过程；稳态应持续为 OK。
- `out=0x04`：当前写入输出字节的值。`0x04` 是十六进制，二进制为 `00000100`，即 bit 2 为 1。
- `in=0xff`：读到的输入字节。`0xff` 表示 8 个 bit 均为 1；这只是当时接线和输入电平的结果，不是所有场景的固定值。
- `抖动max`：程序唤醒时刻相对目标时刻的最大延迟。这里的 70 µs 是本次测试值，不是板卡保证值，也不是 EtherCAT 帧的时延。
- `link=1`：程序读到物理链路已连接。
- `al=0x8`：从站 AL 状态值 0x08，对应 OP。
- `99.74%`：10000 次周期中，有 9974 次 WC 符合预期。本次的 26 次异常集中在开始切换状态的阶段；这是一份实测样例，不是通用验收指标。

运行期间可在另一个终端查看：

```bash
ethercat master
ethercat slaves
ethercat domains
ethercat data | hexdump -C
ethercat config
```

历史测试中的示例：

```text
ethercat master：Phase: Operation，Active: yes，Slaves: 1
ethercat slaves：0  0:0  OP  +  9252 ...
ethercat domains：Domain0: LogBaseAddr 0x00000000, Size 2, WorkingCounter 3/3
ethercat data | hexdump -C：00000000  04 ff
ethercat config：0:0  0x000004dc/0x0000000d  0  OP
```

`04 ff` 是同一域的两个字节：第一个是输出，第二个是输入。`ethercat data` 输出的是某个瞬间的原始数据；它不像持续运行的示波器，不保证恰好读到应用刚更新的那个周期。

### 5.5 可选：启用 DC 测试

只有需要验证同步时钟时才运行 DC 模式。先复位从站，再执行：

```bash
ethercat states -p0 INIT
sleep 2
/usr/local/bin/ec-io-test -d -t 6000 -p 80 -a 2
```

成功测试曾得到稳态 `WC=3(OK)`，6 秒测试统计正确率为 99.48%，最大抖动 71 µs。初次运行或切换普通/DC 模式时务必按上面的顺序复位；本板曾复现未复位就切换配置导致 WC 全程为 0。

DC 是同步功能，不是“开启后 WC 一定更高”或“开启后抖动必然更小”的开关。本板这一小规模测试中，DC 与非 DC 的抖动结果相近。

### 5.6 用 PC 上的 GDB 调试板端 ec-io-test

PC GDB 连接板端 `gdbserver` 的命令、调试版编译和上传步骤，以及主站激活前的断点位置均见独立文档。[RK3568 EtherCAT 用户态应用 GDB 调试](IGH_ETHERCAT_GDB_GUIDE.md)

---

## 6. SDO、寄存器和其他进阶命令

### 6.1 SDO 读写：通用用法与本板的限制

对支持且配置了邮箱的从站，SDO 通常用于非周期读写参数。一般格式为：

```bash
# 读对象 0x3001 的子索引 01
ethercat upload -p0 0x3001 01

# 写对象（值的数据类型需要与对象匹配）
ethercat download -p0 0x3101 01 0x55
```

但本板的 LAN9252 报告 `Standard RX/TX` 邮箱均为 0 字节，所以这些命令在本设备上的实测结果是失败：

```text
$ ethercat upload -p0 0x3001 01
Failed to determine SDO entry data type. Please specify --type.

$ ethercat upload -p0 0x3001 01 -tuint8
Data type mismatch. Expected uint8 with 1 byte, but got 0 byte.

$ ethercat download -p0 0x3101 01 0x55 -tuint8
Failed to download SDO: No buffer space available
```

这表示这条 SDO/mailbox 访问路径不可用，**不代表已经验证过的 PDO 路径也不可用**。本板的数字输入输出应使用 PDO 和周期应用。

如果在其他从站上使用 `-tuint8`，`uint8` 是“无符号 8 位整数”的类型说明；工具需要知道类型才能把文本值转换成正确长度和格式的数据。

### 6.2 读 ESC 寄存器：`reg_read`

**ESC 寄存器**是从站控制器内部的状态/控制寄存器，可用于诊断链路或 AL 状态。与 SDO 不同，`reg_read` 直接读 EtherCAT 从站控制器寄存器，不走 CoE 邮箱。

格式：

```bash
ethercat reg_read -p0 <寄存器地址> <字节数>
```

本板在线时的实测：

```text
$ ethercat reg_read -p0 0x0000 -tuint32
0x000002c0 704

$ ethercat reg_read -p0 0x0130 -tuint16
0x0002 2

$ ethercat reg_read -p0 0x0134 -tuint16
0x0000 0
```

常用地址：

| 地址 | 名称 | 用途 |
|---|---|---|
| `0x0000` | ESC 类型/版本信息起始处 | 识别 ESC 的信息。 |
| `0x0130` | AL Status | 查看当前从站 AL 状态；本板空闲时读到 `0x0002`，对应 PREOP。 |
| `0x0134` | AL Status Code | 查看状态切换失败时的错误码；本板示例读到 0，表示没有报告错误码。 |

注意：`0x0110` 是 DL Status（数据链路状态），不是 AL Status；AL Status 在 `0x0130`。初学时建议只读，不要用 `reg_write` 改寄存器。

### 6.3 读取从站 SII：`sii_read`

**SII（Slave Information Interface）**是从站的 EEPROM 信息区，保存厂商/产品信息、PDO 描述和邮箱参数等。主站扫描时读取其中的信息。

```bash
ethercat sii_read -p0 | hexdump -C | head
```

本板输出是二进制数据，使用 `hexdump -C` 才能方便查看。十六进制字节 `dc 04 00 00` 等内容与 `slaves -v` 中显示的身份信息对应。一般查询 SII 是安全的；写 SII 与读不同，可能改变设备配置，不属于入门操作。

### 6.4 `states`：请求从站状态切换

```bash
ethercat states -p0 INIT
ethercat states -p0 PREOP
ethercat states -p0 SAFEOP
ethercat states -p0 OP
```

`states` 的作用是向从站请求切换 AL 状态；它不会替代用户应用的 PDO 配置，也不会自动创建 Domain。对生产设备执行状态切换前，先确认没有控制应用在运行，并确认从站连接的输出不会造成危险动作。

### 6.5 `crc`、`cstruct` 和 `graph`

- `ethercat crc`：显示从站端口的计数信息，可作为链路排查线索；要关注计数是否继续增加，并结合 WC 和物理接线判断。
- `ethercat cstruct`：根据发现的 PDO 映射生成 C 结构信息，编写 IgH 应用时可以参考。
- `ethercat graph`：输出 Graphviz DOT 格式的总线拓扑描述。安装 Graphviz 后可用 `ethercat graph | dot -Tsvg -o bus.svg` 转成 SVG 图。
- `ethercat eoe`：显示 EtherCAT over Ethernet（EoE）虚拟网卡统计；EoE 是把普通以太网通信封装到 EtherCAT 中的功能。本板出现 `eoe0s0` 但统计为零，说明当时没有使用这条隧道。

### 6.6 高风险写命令：先理解再使用

以下命令会改变设备状态或配置，不作为日常查看命令：

| 命令 | 会做什么 | 注意事项 |
|---|---|---|
| `reg_write` | 写 ESC 寄存器 | 可能改坏从站通信状态；只应按设备手册和明确诊断目的使用。 |
| `sii_write` | 写从站 SII/EEPROM | 错误内容可能导致从站身份或配置异常，甚至无法正常扫描。 |
| `alias` | 修改从站别名地址 | 会改变寻址信息；先备份并确认总线规划。 |
| `download` | 通过 SDO 写对象 | 可能改变设备参数或输出行为；先确认对象含义和数据类型。 |
| `states` | 请求切换从站 AL 状态 | 会中断或改变过程数据交换；不要与运行中的控制应用冲突。 |

---

## 7. 常见问题排查

建议按从外到内的顺序排查：**物理网线 → I210/驱动 → 主站 → 从站扫描和状态 → PDO 域及 WC → 应用程序逻辑**。不要一开始就同时改模块、寄存器和程序。

| 现象 | 常见原因 | 先做什么 |
|---|---|---|
| `/dev/EtherCAT0` 不存在，或提示无法打开 master device | `ec_master` 未加载，或主站启动配置未生效。 | `lsmod | grep ec_`；查看 `ethercat.conf`；用 `ethercatctl status` 检查。 |
| `ethercat master` 显示 `Link: DOWN` | I210 到从站之间物理链路未建立。 | 检查 EtherCAT 网线、从站供电和接线端口；查看 `dmesg | grep -i 'Link state'`。 |
| `Link: UP` 但 `Slaves: 0` | 物理链路存在，但从站未被扫描到或刚上电尚未完成扫描。 | 等待数秒后运行 `ethercat slaves`；检查从站供电和线缆；必要时查看 `slaves -v`、主站日志。 |
| 从站是 `PREOP`，以为主站没工作 | 没有周期应用时 PREOP 通常正常。 | 先运行 `ec-io-test`；只有应用激活后才预期进入 OP。 |
| 从站显示 OP，但域 WC 持续为 0 | 可能是域/FMMU没有正确配置、从站还保留上次运行状态，或应用使用的 PDO/身份信息不匹配。 | 确认应用正在运行；停止旧应用后执行 `ethercat states -p0 INIT`，等待约 2 秒，再重新运行；对照 `ethercat pdos` 和从站身份。 |
| `ec-io-test` 刚开始一两行 `WC=0` | 从站正在从 INIT/PREOP 切换到 SAFEOP/OP。 | 观察后续周期；若随后稳定为 `WC=3(OK)`，通常是启动瞬态。若持续为 0，则按上一行排查。 |
| `upload` 显示 `takes two arguments` | 索引和子索引被写成一个带冒号的参数。 | 用两个参数：`ethercat upload -p0 0x3001 01`。 |
| `Failed to determine SDO entry data type` | 工具无法从 SDO 字典获知对象类型。 | 支持 SDO 的设备可以显式指定类型；但本板邮箱为 0，指定类型后仍会失败。 |
| SDO 提示 `No buffer space available` 或返回 0 字节 | 本板 LAN9252 的 SII 报告邮箱大小为 0，SDO/mailbox 通信不可用。 | 对本板这是已测得的限制；数字 I/O 使用 PDO，不要据此判断 PDO 故障。 |
| `ethercatctl stop` 提示找不到模块 `igb` | 停止脚本试图装回未安装的 Linux 原生驱动。 | 检查 `ec_master`/`ec_igb` 是否已卸载；本板配置下这条提示可预期。 |
| 测试程序提示拿不到 Master 0 | 主站模块未启动，或另一个应用已占用主站。 | `ethercatctl status`、`lsmod | grep ec_`；确认没有其他控制应用。 |
| 改了 `ethercat.conf` 但重启后行为未变 | 可能改错配置文件或服务未重启。 | 确认修改的是 `/usr/local/etherlab/etc/ethercat.conf`，再按维护流程重启服务。 |

**从站一直显示 OP 不等于 WC 正常。**最有用的三项联合检查：

```bash
ethercat master                 # 物理链路和主站阶段
ethercat slaves                 # 从站 AL 状态
ethercat domains                # 实际 WC / 期望 WC
```

---

## 8. IgH 工具命令速查

### 8.1 常用只读查询

```bash
ethercat version
ethercat master
ethercat slaves
ethercat slaves -v
ethercat pdos
ethercat sdos
ethercat domains
ethercat data | hexdump -C
ethercat config
ethercat eoe
ethercat crc
ethercat cstruct
ethercat graph
```

空总线时，`master` 仍会显示主站信息；`slaves`、`pdos` 等从站列表类命令可能没有输出。这种“空输出”不一定是命令执行错误，要同时看当前是否有从站以及退出码。

### 8.2 全部命令大致用途

| 命令 | 用途 |
|---|---|
| `alias` | 修改从站别名。 |
| `config` | 查看用户应用注册的从站配置。 |
| `crc` | 查看端口错误计数。 |
| `cstruct` | 生成 PDO 的 C 结构参考。 |
| `data` | 查看 Domain 原始过程数据。 |
| `debug` | 调整主站调试输出级别；高等级可能产生大量日志。 |
| `domains` | 查看过程数据域和 WC。 |
| `download` / `upload` | SDO 写入/读取。 |
| `eoe` / `ip` | 查看或配置 EoE。 |
| `foe_read` / `foe_write` | 从站文件传输（FoE）。 |
| `graph` | 输出总线拓扑图描述。 |
| `master` | 查看主站和网卡状态。 |
| `pdos` | 查看 SM 和 PDO 映射。 |
| `reg_read` / `reg_write` | 读写 ESC 寄存器。 |
| `rescan` | 请求重新扫描总线。 |
| `sdos` | 查看 SDO 字典。 |
| `sii_read` / `sii_write` | 读写从站 SII。 |
| `slaves` | 查看已发现的从站。 |
| `soe_read` / `soe_write` | 读写伺服驱动器 SoE 参数。 |
| `states` | 请求从站 AL 状态切换。 |
| `version` | 显示工具版本。 |
| `xml` | 输出从站信息 XML。 |

对于不熟悉的命令，先用 `ethercat <命令> --help` 查看参数。写类命令执行前先确认设备手册、对象含义、数据类型和安全后果。

---

## 9. 本板实测结果和阅读边界

以下是本板曾经测试出的参考值，不是对所有环境的性能保证：

| 测试项 | 历史实测结果 |
|---|---|
| 非 DC 周期测试 | 1 kHz、10 秒，WC 正确 9974/10000（99.74%）；异常集中在启动最初 26 周期。 |
| DC 周期测试 | 1 kHz、6 秒，复位从站后 WC 正确 5969/6000（99.48%）；异常集中在启动最初 31 周期。 |
| 周期唤醒抖动 | 该两次测试 max 分别约 70 µs 和 71 µs。测试环境改变时结果会变化。 |
| Domain 大小 | 2 字节：输出 1 字节、输入 1 字节。 |
| Domain 期望 WC | 3：LRW 下一个输出 FMMU 计 2，一个输入 FMMU 计 1。 |
| SDO | 本从站邮箱大小为 0，实际读写失败；这不是 PDO 结果。 |

### 9.1 这些数字不能说明什么？

- 10 秒测试不能证明长时间运行必然没有异常。
- 一次最大抖动不能代表所有温度、CPU 负载和中断条件下的最大抖动。
- 从站显示 OP 不能单独证明数据正确；要观察 WC 是否达到期望值。
- 本板一个 LAN9252 的结果不能直接外推到不同型号、更多从站或其他网卡。
- SDO 失败不能推出从站所有通信都失败；本板 PDO 已实测工作。

### 9.2 相关文件

- [IGH_ETHERCAT_BUILD_GUIDE.md](IGH_ETHERCAT_BUILD_GUIDE.md)：IgH 交叉编译、部署和内核模块启动。
- [BOARD_CHECK_REPORT.md](BOARD_CHECK_REPORT.md)：板卡体检和从站在线记录。
- [RT_LATENCY_HANDBOOK.md](RT_LATENCY_HANDBOOK.md)：实时内核和延迟测试背景。
- [ec-io-test.c](ec-io-test.c)：周期 IO 示例源码。
- [build-ec-io-test.sh](build-ec-io-test.sh)：示例程序交叉编译脚本。
- IgH 1.6 文档：<https://docs.etherlab.org/ethercat/1.6/doxygen/>。

---

## 10. 最后用一张图回顾

```text
启动主站
ethercatctl start
    │
    ├─ 加载 ec_master + ec_igb，接管 I210
    ├─ 扫描 LAN9252，读取设备身份和 PDO 描述
    └─ 从站通常到 PREOP
          │
          │ 用户应用创建 Domain、注册 PDO、激活主站
          ▼
从站进入 SAFEOP / OP，开始周期交换
          │
          ├─ 输出字节：主站 → 从站
          ├─ 输入字节：从站 → 主站
          └─ Working Counter：检查预期读写是否得到应答
```

日常入门顺序可以记成：

```text
先看 ethercat master
→ 再看 ethercat slaves
→ 用 ethercat pdos 确认数据映射
→ 在安全条件下运行 ec-io-test
→ 看 slaves 是否到 OP、domains 的 WC 是否为 3/3
```
