Day 06 · 环境准备与执行模型入门
上午 · FPGA 原型验证环境
- [x] P0 进行 Nuclei 服务器连接与环境准备。
- [ ] P1 确认 Vivado 版本及运行环境。
- [ ] P1 确认 SoC RTL 工程目录及访问权限。
- [ ] P1 找到 FPGA Top、SoC Top 及工程构建入口。
今天暂不要求阅读具体 RTL 代码，也不要求重新综合。
下午 · ESC 项目验证
优先完成本职工作。
- [x] P0 明确待测试 ESC Case 的测试目的与预期行为。
- [x] P0 执行测试，记录实际结果。
- [x] P0 如出现异常，保留复现步骤、通信记录及相关寄存器状态。
- [ ] P1 判断该 Case 是否适合纳入 SOEM 自动化回归工程。
- [ ] P1 如果涉及软硬件交互异常，尝试定位对应 RTL 模块。
下午剩余时间 · RISC-V Linux QEMU
预计投入 60～90 分钟。

核心问题：Linux 如何决定一个线程在哪个 CPU 上运行？
- [x] P0 确认当前 Buildroot 中 taskset 的支持情况。
- [x] P0 配置 BusyBox/util-linux 的 taskset，或使用 sched_setaffinity()。
- [x] P0 修改普通测试线程的 CPU 亲和性。
- [x] P0 对比修改前后的 /proc/<pid>/status。
- [ ] P0 使用 ftrace 的 sched_switch 事件观察实际运行 CPU。
- [ ] P1 初步阅读 __schedule() 和 context_switch()。
- [ ] P1 了解 nice、chrt 的作用。
今日需要思考的问题
1. CPU 亲和性是如何限制任务运行位置的？
2. 绑定 CPU 是否意味着独占 CPU？
3. 每个 CPU 是否拥有独立的运行队列？
4. 任务迁移与任务切换有什么区别？
5. 哪些机制属于 Linux 通用机制，迁移到 ARM64 后是否依然成立？
GDB 跟踪 __switch_to、寄存器现场及地址空间切换，留到 Day 07。
有机会再做 · 技术资源调研
- [ ] P1 向芯来确认带 MMU 的 SoC 版本及 Linux 支持计划。
- [ ] P1 了解此前 DDR 独立工程的实际完成程度。
- [ ] P1 了解芯来 FPGA 原型平台的 DDR 实现方式。
#上午：
本地Linux系统，连接远端服务器不需要putty,只安装RealVNC即可
已成功连接服务器。
vivado -version：2023.2
#下午：
##1.在SOEM/samples/simple_ng的基础上，测试在pre-op/safe-op/op状态下，PDO的通讯状态与看门狗行为的联系。
主站通过调用osal_usleep(10000000)/GDB断点来切断PDO通信，通过fieldbus_dump恢复正常PDO通信。
主站fieldbus_start函数包含充分的从站配置、初始化代码，可作为测试工程主干。
从站的看门狗的行为通过视频截屏记录。
看门狗超时后，从站通过软件栈代码CheckifEcatError()对自己的状态机进行降级，从OP切换为safeOP.
对于ET1100的SPI从站，必须执行HW_EscRead，通过SPI读取对应寄存器之后，DEBUG界面的寄存器信息才会更新。
##2.QEMU Linux
###2.1 taskset 和 Buildroot配置
通过修改builroot并重新编译后，可以获得taskset支持。详情见文档。
验证结果：
```bash
command -v taskset
/usr/bin/taskset
```
###2.2 修改线程的亲和性
先ps查看线程
```bash
taskset -cp 1 126
pid 126's current affinity list: 0-7
pid 126's new affinity list: 1
```
对比线程修改前后的/proc
```bash
cat /proc/126/status | grep 'Cpus_allowed'
Cpus_allowed:	06
Cpus_allowed_list:	1-2
```
修改后：Cpus_allowed:fe表示除了cpu0都可以跑
```bash
# cat /proc/126/status | grep 'Cpus_allowed'
Cpus_allowed:	fe
Cpus_allowed_list:	1-7

```
###2.3 QEMU的ftrace测试
内核的配置中有ftrace
Buildroot启动时没有挂载，所以需要手动挂载：
```bash
 mount -t tracefs nodev /sys/kernel/tracing
    ls /sys/kernel/tracing
```
问题：
 cat available_tracers 
function_graph function nop


输入下面的指令后QEMU就死机了
echo function_graph > current_tracer


