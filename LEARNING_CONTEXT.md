# 学习上下文 / Learning Context

更新：2026-12-21（已复盘 Day 09）

## 背景与目标
具备 MCU 固件、SPI/I2C/CAN、SoC SDK 与 FPGA 原型验证基础。未来约 12–16 周重点建立 Linux 内核与驱动机制的系统性认知，并形成可迁移的 BSP、系统验证和故障定位能力。
具备 SOEM 使用与二次开发经验：曾在 STM32F407 裸机平台运行 SOEM，以 HPM6E80 为 EtherCAT 从站，编写自定义测试用例；未独立完成底层平台移植。对常规 ESC 功能测试有实践基础，DC 同步机制仍需专项研究。

AI 已降低知识检索和代码生成成本；学习重点不是背诵 API、寄存器字段或函数名，而是理解设计、机制之间的联系、运行时因果与工程诊断。

## Day 09 后的规划调整（2026-12-21）
- 面向芯片原厂 Linux BSP 与 SoC 平台软件研发。Linux 仍是学习主线，SOEM ESC Bench 是工作实践，AI 工程化训练贯穿开发与复盘。IgH 继续暂停。
- 每天约半天 Linux。Day 10 限时收尾 satp，转入 SDK 构建。Day 10–15 启动链与独立构建，Day 16–22 设备树与驱动模型，Day 23–32 外设驱动。用工程问题带动内核原理学习。FPGA Bring-up 仍取决于硬件和项目分工。
- 每日清单优先写一个可验证的机制问题。涉及架构差异时补一项 ARM64 对照，复盘时区分通用机制、RISC-V 实现和迁移时需要重验的假设。
- RTL 阅读只用于辅助固件验证，按项目问题选学。RK3568 端侧推理保留为兴趣实验。具体安排见[学习路线](LEARNING_ROADMAP.md)，不新增每日打卡要求。

## 实验环境
- Nuclei Linux SDK：evalsoc / UX900FD / RV64IMAFDC，QEMU TCG，文档记录 8 hart、2 GiB、Linux 6.6.129+、Buildroot、Sv57。实际配置以当次运行结果为准。
- 启动链：BootROM → freeloader → OpenSBI → U-Boot → Linux → BusyBox init。固件包 freeloader.elf 与 SD 镜像 disk.img 分离。
- QEMU 可研究启动、MMU、SMP、调度、中断、设备树、UART、SPI、MTD；当前 guest 无可用 Ethernet NIC。TCG 时序不能替代真机性能验证。
- RK3568 + IgH EtherCAT：真实硬件实验线，已搭建主站并开展实时优化及 ftrace 分析；具体优化措施以实验记录为准。现阶段暂缓继续研究 IgH，保留环境与已有成果，待 QEMU 内核机制研究达到一定深度后按需恢复。
- RK3568 + SOEM：ESC 自动化验证工程的通信基础，服务于实际工作；不再重复安排基础协议或 SOEM 入门学习。

## 已有进度
- Nuclei BSP 原有 LAB1–9 已完成，定位为环境熟悉，不作为后续学习主线。
- Day 01：QEMU/GDB、启动链初识、dynamic debug、printk、ftrace。
- Day 02：启动脚本、内核入口与寄存器、head.S 到 start_kernel；对比 function/function_graph 与两类过滤器。
- Day 03：理解 satp 与分页；GDB 验证 MMU 开启后从物理入口切换到虚拟地址，实测 Sv57；观察 IgH 收发调用链、datagram_queue 与数据报结构。无需重复 MMU 开启实验。
- Day 04：阅读 head.S，梳理 start_kernel 初始化阶段、rest_init 与 PID 0/1/2；调度器和驱动模型仍待深入，尚未完成 PID 1 用户态转换实验。原定 IgH Datagram 任务暂停，不要求补做。
- [Day 05](Daily_logs/day5.md)（2026-12-11）已梳理 PID 1 的用户态启动路径。GDB 在 start_kernel 验证 `$tp == &init_task` 且 pid/tgid 均为 0。通过 ps 和 /proc 区分 init 与 kthreadd，初步理解 task_struct、调度状态与亲和性。
- [Day 07](Daily_logs/day7.md) 至 [Day 09](Daily_logs/day9.md)：追踪任务切换，结合 [Day 08](Daily_logs/day8.md) 理解内核栈与地址空间借用。已在 __switch_to 读取 mm、active_mm、pgd 和 satp，尚未动态确认写入分支及切换前后差异。
- Day 09 工作线：核对设备寻址及逻辑寻址与 FMMU 用例，补充 ARMW 单从站用例。实测结果另记。
- RK3568 上的 ec_bench 使用 SOEM 2.0.1、CMake 3.27.9 和 aarch64-none-linux-gnu-gcc 10.3.1。日志记录了交互式 open/scan/close、从站能力读取和预期数量不匹配时的 FAIL 输出。用例注册、独立寄存器读取和批量执行的完整行为仍需结合工程核对。

## ESC Bench 当前约束
- 目标是单条指令执行一项或多项测试，保留交互式调试。未来可能移植裸机，测试逻辑应能脱离 Linux CLI 运行。
- 已限制 Codex 每轮只增加一个功能，当前重点是人工可读性、模块边界和状态隔离。先审查现有扫描路径，再决定是否增加接口。

## 学习原则
1. 以核心机制问题组织学习，而非以 LAB 数量或源码行数衡量进度。
2. AI 协助定位源码、解释背景、设计实验；学习者负责提出假设、观察证据并形成自己的解释。
3. 区分文档描述、源码推断、实测结果和未验证假设。
4. 每个主题尽量建立概念模型、关键调用路径、可验证实验及跨平台迁移认识。
5. QEMU 是系统性学习主线；SOEM 是工作主线；IgH/RK3568 暂停每日固定任务，后续按内核机制研究需求重新引入。
6. 核心任务优先；不为打勾牺牲理解深度。允许有价值的自由探索，将非当前主题的疑问暂存于 Parking Lot。 每日 TODO 供参考。学习者决定深入程度，AI 负责提示时间成本、复核结论、指出盲区并协助复盘。

## 协作与恢复上下文
- [LEARNING_ROADMAP.md](LEARNING_ROADMAP.md)：六大认知模型与阶段规划。
- [AI_ENGINEERING.md](AI_ENGINEERING.md)：Codex 协作、可读性审查和回归方法。
- [PARKING_LOT.md](PARKING_LOT.md)：待验证问题及恢复条件。
- [Daily_logs/](Daily_logs/)：每日真实进度、证据、疑问与结论。
- [Linux_QEMU/](Linux_QEMU/)：平台、启动、调试与内存机制参考资料。
- [Igh_EtherCAT/](Igh_EtherCAT/)：IgH 工程资料。
- 本地 Codex 协助实验与技术记录；ChatGPT 协助学习路线、机制分析与复盘。
- 新会话先读取本文件、路线图、AI 工程方法、问题池及最近三份日志，再制定下一日任务；不要把计划误当成已完成事项。
- 本仓库公开，仅记录适合公开的技术信息，不提交公司机密、凭据或私人聊天。
