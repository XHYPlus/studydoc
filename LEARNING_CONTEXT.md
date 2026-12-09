# 学习上下文 / Learning Context

更新：2026-12-09（Day 03 结束）

## 背景与目标
具备 MCU 固件、SPI/I2C/CAN、SoC SDK 与 FPGA 原型验证基础。未来约 12–16 周重点建立 Linux 内核与驱动机制的系统性认知，并形成可迁移的 BSP、系统验证和故障定位能力。
AI 已降低知识检索和代码生成成本；学习重点不是背诵 API、寄存器字段或函数名，而是理解设计、机制之间的联系、运行时因果与工程诊断。

## 实验环境
- Nuclei Linux SDK：evalsoc / UX900FD / RV64IMAFDC，QEMU TCG，文档记录 8 hart、2 GiB、Linux 6.6.129+、Buildroot、Sv57。实际配置以当次运行结果为准。
- 启动链：BootROM → freeloader → OpenSBI → U-Boot → Linux → BusyBox init。固件包 freeloader.elf 与 SD 镜像 disk.img 分离。
- QEMU 可研究启动、MMU、SMP、调度、中断、设备树、UART、SPI、MTD；当前 guest 无可用 Ethernet NIC。TCG 时序不能替代真机性能验证。
- RK3568 + IgH EtherCAT：真实硬件实验线，已搭建主站并开展实时优化及 ftrace 分析；具体优化措施以实验记录为准。

## 已有进度
- Nuclei BSP 原有 LAB1–9 已完成，定位为环境熟悉，不作为后续学习主线。
- Day 01：QEMU/GDB、启动链初识、dynamic debug、printk、ftrace。
- Day 02：启动脚本、内核入口与寄存器、head.S 到 start_kernel；对比 function/function_graph 与两类过滤器。
- Day 03：理解 satp 与分页；GDB 验证 MMU 开启后从物理入口切换到虚拟地址，实测 Sv57；观察 IgH 收发调用链、datagram_queue 与数据报结构。无需重复 MMU 开启实验。
- Day 04（2026-12-10）计划：start_kernel 到 rest_init、PID 0/1/2、首个用户态 init；IgH Datagram 生命周期、响应匹配与超时；暂不深入网卡驱动内部。

## 学习原则
1. 以核心机制问题组织学习，而非以 LAB 数量或源码行数衡量进度。
2. AI 协助定位源码、解释背景、设计实验；学习者负责提出假设、观察证据并形成自己的解释。
3. 区分文档描述、源码推断、实测结果和未验证假设。
4. 每个主题尽量建立概念模型、关键调用路径、可验证实验及跨平台迁移认识。
5. QEMU 主攻通用内核机制；IgH/RK3568 是真实工程案例，不要求同步穷尽协议或网卡内部细节。
6. 核心任务优先；不为打勾牺牲理解深度。

## 协作与恢复上下文
- [LEARNING_ROADMAP.md](LEARNING_ROADMAP.md)：六大认知模型与阶段规划。
- [Daily_logs/](Daily_logs/)：每日真实进度、证据、疑问与结论。
- [Linux_QEMU/](Linux_QEMU/)：平台、启动、调试与内存机制参考资料。
- [Igh_EtherCAT/](Igh_EtherCAT/)：IgH 工程资料。
- 本地 Codex 协助实验与技术记录；ChatGPT 协助学习路线、机制分析与复盘。
- 新会话先读取本文件、路线图和最新日志，再制定下一日任务；不要把计划误当成已完成事项。
- 本仓库公开，仅记录适合公开的技术信息，不提交公司机密、凭据或私人聊天。
