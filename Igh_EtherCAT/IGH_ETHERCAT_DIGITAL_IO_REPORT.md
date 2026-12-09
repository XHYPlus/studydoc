# RK3568 上的 digital_io 从站 PDO 与 SDO 实测

## 从站身份与当时状态

2026-11-30 在 RK3568 板卡 `lubancat` 上执行了下面三条查询。板端 `ethercat` 位于 `/usr/local/etherlab/bin`。

```bash
ethercat slaves -p 0
ethercat pdos -p 0
ethercat sdos -p 0
```

`ethercat slaves -p 0` 返回以下一行。

```text
0  13330:0  PREOP  +  digital_io
```

- 第一个 `0` 是该从站在 EtherCAT 总线上的绝对位置。省略 `-a` 时，`-p 0` 选择第一个从站。主站编号由 `-m` 指定，本次详细输出为 `=== Master 0, Slave 0 ===`。
- `13330:0` 是十进制别名与相对位置。别名 `13330`（十进制）等于 `0x3412`（十六进制），末尾的 `0` 表示该从站位于此别名的起点。本次板端工具用 `-a 13330 -p 0` 可选中它，传 `-a 0x3412 -p 0` 会触发参数解析错误。
- `PREOP` 是该从站读取时的应用层状态，`+` 表示从站错误标志未置位。同一轮查询中，`ethercat master` 显示主站为 `Phase: Idle`、`Active: no`，链路为 `UP`。
- 详细输出中的厂商 ID 为 `0x0048504d`，产品码为 `0x00000001`，设备名为 `digital_io`。换接从站后，可用 `ethercat slaves -v -p 0` 重新核对。

## PDO 输出与周期数据方向

板端执行 `ethercat pdos -p 0` 的完整输出如下。

```text
SM0: PhysAddr 0x1000, DefaultSize  128, ControlRegister 0x26, Enable 1
SM1: PhysAddr 0x1080, DefaultSize  128, ControlRegister 0x22, Enable 1
SM2: PhysAddr 0x1100, DefaultSize    4, ControlRegister 0x64, Enable 1
  RxPDO 0x1600 "OutputCounter process data mapping"
    PDO entry 0x7010:00, 32 bit, "OutputCounter"
SM3: PhysAddr 0x1400, DefaultSize    4, ControlRegister 0x20, Enable 1
  TxPDO 0x1a00 "InputCounter process data mapping"
    PDO entry 0x6000:00, 32 bit, "InputCounter"
```

按缩进层级 `SM → PDO → PDO entry` 阅读。SM 行中的 `PhysAddr` 是从站控制器内部缓冲区的物理起始地址，`DefaultSize` 是 SII 中的默认字节数，`ControlRegister` 是控制字节，`Enable` 是使能字段，本次四个 SM 都显示 `1`。IgH 用控制字节的方向位（掩码 `0x04`）显示 RxPDO 或 TxPDO。应用通过注册 PDO 条目取得主站域偏移。

| SM | 作用 | 对应 PDO 和条目 | 数据方向 |
|---|---|---|---|
| SM0 | CoE 标准接收邮箱，128 字节 | 无周期 PDO | 主站 → 从站 |
| SM1 | CoE 标准发送邮箱，128 字节 | 无周期 PDO | 从站 → 主站 |
| SM2 | 过程数据输出，4 字节 | RxPDO `0x1600` → `0x7010:00`（`OutputCounter`，32 位） | 主站 → 从站 |
| SM3 | 过程数据输入，4 字节 | TxPDO `0x1a00` → `0x6000:00`（`InputCounter`，32 位） | 从站 → 主站 |

Rx 和 Tx 从从站视角命名。每个计数器占 4 字节，SDO 字典也将两者标为 `uint32`。配置 IgH 周期应用时，用 `0x1600` 和 `0x1a00` 填 PDO 描述表，用 `0x7010:00` 和 `0x6000:00` 注册域条目，再用 `EC_WRITE_U32` 和 `EC_READ_U32` 访问对应偏移。输出给出的是映射，运行时的周期通信要结合从站 AL 状态和域 WC 检查。

## SDO 输出与对象字典

`ethercat sdos -p 0` 列出 IgH 从 CoE SDO Info 获取的对象字典元数据。每个 `SDO` 行给出十六进制对象索引和名称，下方缩进行依次给出索引与子索引、访问权限、数据类型、位宽和描述。读取对象的当前值时，用 `ethercat upload -p 0 <索引> <子索引>`。

<details>
<summary>展开查看 ethercat sdos -p 0 的完整板端输出</summary>

```text
SDO 0x1000, "Device type"
  0x1000:00, r-r-r-, uint32, 32 bit, "Device type"
SDO 0x1001, "Error register"
  0x1001:00, r-r-r-, uint8, 8 bit, "Error register"
SDO 0x1008, "Device name"
  0x1008:00, r-r-r-, string, 80 bit, "Device name"
SDO 0x1009, "Manufacturer Hardware version"
  0x1009:00, r-r-r-, string, 88 bit, "Manufacturer Hardware version"
SDO 0x100a, "Manufacturer Software version"
  0x100a:00, r-r-r-, string, 24 bit, "Manufacturer Software version"
SDO 0x1018, "Identity Object"
  0x1018:00, r-r-r-, uint8, 8 bit, "SubIndex 000"
  0x1018:01, r-r-r-, uint32, 32 bit, "Vendor ID"
  0x1018:02, r-r-r-, uint32, 32 bit, "Product Code"
  0x1018:03, r-r-r-, uint32, 32 bit, "Revision Number"
  0x1018:04, r-r-r-, uint32, 32 bit, "Serial Number"
SDO 0x10f1, "Error Settings"
  0x10f1:00, r-r-r-, uint8, 8 bit, "SubIndex 000"
  0x10f1:01, r-r-r-, uint32, 32 bit, "Local Error Reaction"
  0x10f1:02, rwrwrw, uint16, 16 bit, "Sync Error Counter Limit"
SDO 0x10f8, "Timestamp Object"
  0x10f8:00, rwrwrw, uint64, 64 bit, "Timestamp Object"
SDO 0x1600, "OutputCounter process data mapping"
  0x1600:00, r-r-r-, uint8, 8 bit, "SubIndex 000"
  0x1600:01, r-r-r-, uint32, 32 bit, "SubIndex 001"
SDO 0x1a00, "InputCounter process data mapping"
  0x1a00:00, r-r-r-, uint8, 8 bit, "SubIndex 000"
  0x1a00:01, r-r-r-, uint32, 32 bit, "SubIndex 001"
SDO 0x1c00, "Sync manager type"
  0x1c00:00, r-r-r-, uint8, 8 bit, "SubIndex 000"
  0x1c00:01, r-r-r-, uint8, 8 bit, "SubIndex 001"
  0x1c00:02, r-r-r-, uint8, 8 bit, "SubIndex 002"
  0x1c00:03, r-r-r-, uint8, 8 bit, "SubIndex 003"
  0x1c00:04, r-r-r-, uint8, 8 bit, "SubIndex 004"
SDO 0x1c12, "SyncManager 2 assignment"
  0x1c12:00, r-r-r-, uint8, 8 bit, "SubIndex 000"
  0x1c12:01, r-r-r-, uint16, 16 bit, "SubIndex 001"
SDO 0x1c13, "SyncManager 3 assignment"
  0x1c13:00, r-r-r-, uint8, 8 bit, "SubIndex 000"
  0x1c13:01, r-r-r-, uint16, 16 bit, "SubIndex 001"
SDO 0x1c32, "SM output parameter"
  0x1c32:00, r-r-r-, uint8, 8 bit, "SubIndex 000"
  0x1c32:01, rwr-r-, uint16, 16 bit, "Synchronization Type"
  0x1c32:02, r-r-r-, uint32, 32 bit, "Cycle Time"
  0x1c32:03, ------, type 0000, 32 bit, "SubIndex 003"
  0x1c32:04, r-r-r-, uint16, 16 bit, "Synchronization Types supported"
  0x1c32:05, r-r-r-, uint32, 32 bit, "Minimum Cycle Time"
  0x1c32:06, r-r-r-, uint32, 32 bit, "Calc and Copy Time"
  0x1c32:07, ------, type 0000, 32 bit, "SubIndex 007"
  0x1c32:08, rwrwrw, uint16, 16 bit, "Get Cycle Time"
  0x1c32:09, r-r-r-, uint32, 32 bit, "Delay Time"
  0x1c32:0a, rwrwrw, uint32, 32 bit, "Sync0 Cycle Time"
  0x1c32:0b, r-r-r-, uint16, 16 bit, "SM-Event Missed"
  0x1c32:0c, r-r-r-, uint16, 16 bit, "Cycle Time Too Small"
  0x1c32:0d, r-r-r-, uint16, 16 bit, "Shift Time Too Short Counter"
  0x1c32:0e, ------, type 0000, 16 bit, "SubIndex 014"
  0x1c32:0f, ------, type 0000, 32 bit, "SubIndex 015"
  0x1c32:10, ------, type 0000, 32 bit, "SubIndex 016"
  0x1c32:11, ------, type 0000, 32 bit, "SubIndex 017"
  0x1c32:12, ------, type 0000, 32 bit, "SubIndex 018"
  0x1c32:13, ------, type 0000, 0 bit, "SubIndex 019"
  0x1c32:14, ------, type 0000, 0 bit, "SubIndex 020"
  0x1c32:15, ------, type 0000, 0 bit, "SubIndex 021"
  0x1c32:16, ------, type 0000, 0 bit, "SubIndex 022"
  0x1c32:17, ------, type 0000, 0 bit, "SubIndex 023"
  0x1c32:18, ------, type 0000, 0 bit, "SubIndex 024"
  0x1c32:19, ------, type 0000, 0 bit, "SubIndex 025"
  0x1c32:1a, ------, type 0000, 0 bit, "SubIndex 026"
  0x1c32:1b, ------, type 0000, 0 bit, "SubIndex 027"
  0x1c32:1c, ------, type 0000, 0 bit, "SubIndex 028"
  0x1c32:1d, ------, type 0000, 0 bit, "SubIndex 029"
  0x1c32:1e, ------, type 0000, 0 bit, "SubIndex 030"
  0x1c32:1f, ------, type 0000, 0 bit, "SubIndex 031"
  0x1c32:20, r-r-r-, bool, 1 bit, "Sync Error"
SDO 0x1c33, "SM input parameter"
  0x1c33:00, r-r-r-, uint8, 8 bit, "SubIndex 000"
  0x1c33:01, rwr-r-, uint16, 16 bit, "Synchronization Type"
  0x1c33:02, r-r-r-, uint32, 32 bit, "Cycle Time"
  0x1c33:03, ------, type 0000, 32 bit, "SubIndex 003"
  0x1c33:04, r-r-r-, uint16, 16 bit, "Synchronization Types supported"
  0x1c33:05, r-r-r-, uint32, 32 bit, "Minimum Cycle Time"
  0x1c33:06, r-r-r-, uint32, 32 bit, "Calc and Copy Time"
  0x1c33:07, ------, type 0000, 32 bit, "SubIndex 007"
  0x1c33:08, rwrwrw, uint16, 16 bit, "Get Cycle Time"
  0x1c33:09, r-r-r-, uint32, 32 bit, "Delay Time"
  0x1c33:0a, rwrwrw, uint32, 32 bit, "Sync0 Cycle Time"
  0x1c33:0b, r-r-r-, uint16, 16 bit, "SM-Event Missed"
  0x1c33:0c, r-r-r-, uint16, 16 bit, "Cycle Time Too Small"
  0x1c33:0d, r-r-r-, uint16, 16 bit, "Shift Time Too Short Counter"
  0x1c33:0e, ------, type 0000, 16 bit, "SubIndex 014"
  0x1c33:0f, ------, type 0000, 32 bit, "SubIndex 015"
  0x1c33:10, ------, type 0000, 32 bit, "SubIndex 016"
  0x1c33:11, ------, type 0000, 32 bit, "SubIndex 017"
  0x1c33:12, ------, type 0000, 32 bit, "SubIndex 018"
  0x1c33:13, ------, type 0000, 0 bit, "SubIndex 019"
  0x1c33:14, ------, type 0000, 0 bit, "SubIndex 020"
  0x1c33:15, ------, type 0000, 0 bit, "SubIndex 021"
  0x1c33:16, ------, type 0000, 0 bit, "SubIndex 022"
  0x1c33:17, ------, type 0000, 0 bit, "SubIndex 023"
  0x1c33:18, ------, type 0000, 0 bit, "SubIndex 024"
  0x1c33:19, ------, type 0000, 0 bit, "SubIndex 025"
  0x1c33:1a, ------, type 0000, 0 bit, "SubIndex 026"
  0x1c33:1b, ------, type 0000, 0 bit, "SubIndex 027"
  0x1c33:1c, ------, type 0000, 0 bit, "SubIndex 028"
  0x1c33:1d, ------, type 0000, 0 bit, "SubIndex 029"
  0x1c33:1e, ------, type 0000, 0 bit, "SubIndex 030"
  0x1c33:1f, ------, type 0000, 0 bit, "SubIndex 031"
  0x1c33:20, r-r-r-, bool, 1 bit, "Sync Error"
SDO 0x6000, "InputCounter"
  0x6000:00, r-r-r-, uint32, 32 bit, "InputCounter"
SDO 0x7010, "OutputCounter"
  0x7010:00, rwrwrw, uint32, 32 bit, "OutputCounter"
SDO 0xf000, "Modular Device Profile"
  0xf000:00, r-r-r-, uint8, 8 bit, "SubIndex 000"
  0xf000:01, r-r-r-, uint16, 16 bit, "Index distance "
  0xf000:02, r-r-r-, uint16, 16 bit, "Maximum number of modules "
```

</details>

权限的六个字符按 PREOP、SAFEOP、OP 分为三组，每组先读后写。`r-r-r-` 表示三个状态均只读，`rwrwrw` 表示三个状态均可读写，`rwr-r-` 表示仅 PREOP 可写，另外两个状态只读。`------` 表示无读写权限。`type 0000` 是工具显示的类型号，位宽仍按该行所报的值读取。

| 对象 | 如何解读 |
|---|---|
| `0x1000`、`0x1001`、`0x1008`–`0x100a`、`0x1018` | 设备类型、错误寄存器、设备名称、硬件和软件版本及身份信息。`0x1018:01` 和 `0x1018:02` 对应厂商 ID 和产品码，可用于核对应用里的从站身份常量。 |
| `0x10f1`、`0x10f8` | 错误设置和时间戳对象。`0x10f1:02` 描述同步错误计数上限。 |
| `0x1c00`、`0x1c12`、`0x1c13` | SM 类型及 PDO 分配。`0x1c12` 对应 SM2，`0x1c13` 对应 SM3。两者的 `:00` 是分配数，`:01` 是第一项 PDO 索引。 |
| `0x1600`、`0x1a00` | PDO 映射。`:00` 是映射条目数，`:01` 是第一项 32 位映射描述字。 |
| `0x1c32`、`0x1c33` | 输出和输入 SM 的同步参数，如同步类型、周期时间、最小周期时间和同步错误。 |
| `0x6000:00`、`0x7010:00` | 两个映射到 PDO 的计数器对象，都是 32 位无符号整数。输入计数器在三个状态均只读，输出计数器的 SDO 字典权限在三个状态均为读写。周期应用通过 PDO 交换这两个量。 |
| `0xf000` | 模块化设备配置文件参数，包括索引间隔和最大模块数。 |

本次还逐项用 `ethercat upload -p 0` 读回了分配与映射值。32 位映射字从高到低依次是 16 位对象索引、8 位子索引和 8 位条目长度（以 bit 为单位）。

| 邮箱读取条目 | 实测十六进制值 | 对照 PDO 输出 |
|---|---|---|
| `0x1c12:01` | `0x1600` | SM2 分配了 RxPDO `0x1600` |
| `0x1600:01` | `0x70100020` | 索引 `0x7010`、子索引 `0x00`、长度 `0x20`（32 位） |
| `0x1c13:01` | `0x1a00` | SM3 分配了 TxPDO `0x1a00` |
| `0x1a00:01` | `0x60000020` | 索引 `0x6000`、子索引 `0x00`、长度 `0x20`（32 位） |

该从站报告支持 CoE、SDO Info，两个标准邮箱均为 128 字节，同时报告 PDO Assign 和 PDO Configuration 功能均未启用。周期应用可沿用上面的现有映射。使用指南中 `sdos` 为空的历史记录对应接入 LAN9252 时的结果，读取前以现场的从站身份和邮箱信息为准。[IgH 使用指南](IGH_ETHERCAT_USAGE_GUIDE.md#45-查看版本和其他信息)
