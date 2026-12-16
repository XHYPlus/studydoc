Day 07 · RTL 工程入门与 Linux 上下文切换
上午 · FPGA 原型验证与 RTL 入门（约 3 小时）
Vivado已经成功安装。
下午 · RISC-V Linux QEMU（约 3～4 小时）
核心问题：一次任务切换，究竟改变了 CPU 的哪些状态？
1. 完成 Day 06 亲和性实验（30 min）
- [x] P0 创建一个普通测试任务。
- [x] P0 使用 taskset 将其绑定至指定 CPU。
- [x] P0 通过 /proc/<pid>/status 核对亲和性掩码。
- [x] P0 使用 sched_switch 过滤目标任务。
- [x] P0 验证目标任务实际运行的 CPU 与亲和性配置是否一致。
2. 阅读调度器核心路径（60 min）
- [x] P0 定位 schedule() 与 __schedule()。
- [x] P0 理解每 CPU 运行队列 struct rq 的基本职责。
- [x] P0 理解 prev、next、rq->curr 的关系。
- [x] P0 找到昨天捕获的 trace_sched_switch() 在源码中的位置。
- [x] P0 阅读 context_switch() 的主要逻辑。
- [ ] P1 了解 pick_next_task() 的作用，暂不深入调度算法。
重点关注以下调用路径。

3. GDB 观察真实上下文切换（60～90 min）
- [x] P0 阅读 RISC-V __switch_to 汇编实现。
- [ ] P0 在 __switch_to 入口设置断点。
- [ ] P0 确认当前 hart 及切换双方的 task_struct。
- [ ] P0 记录切换前后的 tp、sp、ra。
- [ ] P0 观察旧任务寄存器现场保存在哪里。
- [ ] P0 观察新任务寄存器现场从哪里恢复。
- [ ] P1 理解为什么 ret 可以返回另一个任务的执行流程。

注意保持在同一个 hart 上观察。satp 的切换可能在进入 __switch_to 之前已经完成，需要结合 context_switch() 的执行路径设置观测点。
4. 地址空间切换（30～45 min）
- [ ] P0 理解 mm 与 active_mm 的区别。
- [ ] P0 理解内核线程为什么通常没有自己的用户地址空间。
- [ ] P0 区分任务上下文切换与地址空间切换。
- [ ] P1 对比以下不同场景。
切换场景	是否切换任务上下文	是否需要切换地址空间
同一进程的两个普通线程	待分析	待分析
两个不同地址空间的用户进程	待分析	待分析
用户进程 → 内核线程	待分析	待分析
内核线程 → 内核线程	待分析	待分析
内核线程 → 用户进程	待分析	待分析
这张表先留给你自己填写，晚上我们再一起检查。
5. ARM64 架构对照（可选）
- [ ] P1 定位 ARM64 的 cpu_switch_to。
- [ ] P1 对照 RISC-V 与 ARM64 保存的寄存器。
- [ ] P1 了解 ARM64 如何获取当前任务指针。
重点源码位置
文件	研究对象
kernel/sched/core.c	调度核心路径
kernel/sched/sched.h	struct rq
include/linux/sched.h	task_struct
arch/riscv/include/asm/processor.h	thread_struct
arch/riscv/include/asm/switch_to.h	架构切换接口
arch/riscv/kernel/entry.S	__switch_to
arch/riscv/mm/context.c	地址空间切换
arch/arm64/kernel/entry.S	ARM64 对照
下班前 · 每日复盘（15～20 min）
- [ ] 记录今天建立的 RTL 工程结构认知。
- [ ] 记录 GDB 上下文切换实验的关键证据。
- [ ] 用自己的语言解释 Linux 如何暂停任务 A 并恢复任务 B。
- [ ] 回答昨天遗留的思考题。
- [ ] 更新 Daily_logs/day7.md，注意商业 RTL 信息脱敏。

#上午：
##1.熟悉 Vivado 工程环境
###1.1找到现有 FPGA 工程及其构建入口
目录 fs0-main/fpga
创建并打开vivado GUI工程： make setup
###1.2 熟悉vivado窗口
Sources、Hierarchy、IP Sources、Constraints、Design Runs 等界面
详细描述见文档。

part2.已经基于cmdline在RK3568上搭建测试平台，根据beckoff官方手册2.3.1实现发送指定Ethercat帧的功能。
#下午：
##1.1创建一个普通测试任务
已由agy创建，核心代码：（arg1&2是传递给worker_fn的参数）
```c

    if (pthread_create(&t1, NULL, worker_fn, &arg1) != 0) {
        perror("pthread_create t1");
        return 1;
    }
    if (pthread_create(&t2, NULL, worker_fn, &arg2) != 0) {
        perror("pthread_create t2");
        return 1;
    }
   //进程pid,线程tid
    pid_t pid = getpid();
    pid_t tid = get_tid();
   
```
可执行程序要mcopy写入sd卡镜像，并通过umount进行挂载。
umount /mnt 2>/dev/null; mount -t vfat /dev/mmcblk0p1 /mnt
/mnt/thread_demo 20
/mnt/thread_demo 50 &
##1.2taskset绑定指定cpu：
顶着刷屏日志盲打输入：taskset -pc 2 170
TID 170的绑定CPU即刻变化。
```bash
[worker-1] TGID(pid)=169, TID=170, CPU=6, tick=42/50
2 170[worker-2] TGID(pid)=169, TID=171, CPU=7, tick=43/50
[worker-1] TGID(pid)=169, TID=170, CPU=6, tick=43/50

pid 170's current affinity list: 0-7
pid 170's new affinity list: 2
# [worker-2] TGID(pid)=169, TID=171, CPU=7, tick=44/50
[worker-1] TGID(pid)=169, TID=170, CPU=2, tick=44/50
[worker-2] TGID(pid)=169, TID=171, CPU=7, tick=45/50
```
##1.3/proc/<pid>/status 核对亲和性掩码。

taskset -pc 2 180
cat /proc/180/status
```bash

Name:	thread_demo
Umask:	0022//----这个是文件权限掩码，和梆核无关！
State:	S (sleeping)
Tgid:	179
Ngid:	0
Pid:	180
……
Cpus_allowed:	04
Cpus_allowed_list:	2
```
• Cpus_allowed：CPU 亲和性掩码（十六进制位图，每一位对应 1 个 CPU 核）
• Cpus_allowed_list：同一份亲和性，只是换成十进制列表
目标任务亲和性与设定的CPU亲和性一致。
##1.4 使用 sched_switch 过滤目标任务
使用事件追踪Trace Events进行，而非current_tracer(全局追踪器)
这两个可以说是并行关系。
按照如下代码执行
```bash
 # 1. 挂载 tracefs（已挂载过可忽略报错）
    mount -t tracefs nodev /sys/kernel/tracing 2>/dev/null
    cd /sys/kernel/tracing
    
    # 2. 复位：暂停追踪、确保是 nop、清空缓冲区
    echo 0 > tracing_on
    echo nop > current_tracer
    echo > trace

    # 3. 设置过滤条件：只抓 TID=160 被切走(prev) 或 被切进来(next) 的记录
    echo 'prev_pid == 160 || next_pid == 160' >
    events/sched/sched_switch/filter
    
    # 4. 打开 sched_switch 事件并开始采样
    echo 1 > events/sched/sched_switch/enable
    echo 1 > tracing_on
    # 5. 观察几秒（此时可以顺手执行 taskset -cp 2 160 看它切核），然后停止
    sleep 3
    echo 0 > tracing_on
    
    # 6. 查看结果
    cat trace

  │ （如果你想查看该事件支持哪些过滤字段，可以 cat
  │ events/sched/sched_switch/format。）
```
按照线程pid过滤：
echo 'prev_pid == 160 || next_pid == 160' >
    events/sched/sched_switch/filter
按照进程名进行过滤：
echo 'prev_comm == "thread_demo" || next_comm == "thread_demo"' > │ events/sched/sched_switch/filter
echo 'prev_comm == "thread_demo" || next_comm == "thread_demo"' > events/sched/sched_switch/filter
```bash

     1	# tracer: nop
     2	#
     3	# entries-in-buffer/entries-written: 29/29   #P:8
     4	#
     5	#                                _-----=> irqs-off/BH-disabled
     6	#                               / _----=> need-resched
     7	#                              | / _---=> hardirq/softirq
     8	#                              || / _--=> preempt-depth
     9	#                              ||| / _-=> migrate-disable
    10	#                              |||| /     delay
    11	#           TASK-PID     CPU#  |||||  TIMESTAMP  FUNCTION
    12	#              | |         |   |||||     |         |
    13	          <idle>-0       [006] d....  6845.543427: sched_switch: prev_comm=swapper/6 prev_pid=0 prev_prio=120 prev_state=R ==> next_comm=thread_demo next_pid=196 next_prio=120
    14	     thread_demo-195     [005] d....  6845.543457: sched_switch: prev_comm=thread_demo prev_pid=195 prev_prio=120 prev_state=S ==> next_comm=swapper/5 next_pid=0 next_prio=120
    15	          <idle>-0       [007] d....  6845.543488: sched_switch: prev_comm=swapper/7 prev_pid=0 prev_prio=120 prev_state=R ==> next_comm=thread_demo next_pid=197 next_prio=120
    16	     thread_demo-197     [007] d....  6845.544647: sched_switch: prev_comm=thread_demo prev_pid=197 prev_prio=120 prev_state=S ==> next_comm=swapper/7 next_pid=0 next_prio=120
    17	     thread_demo-196     [006] d....  6845.544678: sched_switch: prev_comm=thread_demo prev_pid=196 prev_prio=120 prev_state=S ==> next_comm=swapper/6 next_pid=0 next_prio=120
    18	          <idle>-0       [007] d....  6845.544708: sched_switch: prev_comm=swapper/7 prev_pid=0 prev_prio=120 prev_state=R ==> next_comm=thread_demo next_pid=197 next_prio=120
    19	     thread_demo-197     [007] d....  6845.544800: sched_switch: prev_comm=thread_demo prev_pid=197 prev_prio=120 prev_state=S ==> next_comm=swapper/7 next_pid=0 next_prio=120
    20	          <idle>-0       [007] d....  6846.549011: sched_switch: prev_comm=swapper/7 prev_pid=0 prev_prio=120 prev_state=R ==> next_comm=thread_demo next_pid=197 next_prio=120
```
##2.1定位 schedule()/__schedule()
目录/linux/kernel/sched/core line6767：schedule(void)
line6774:__schedule(SM_NONE);
对于代码的解释：
```c

    asmlinkage __visible void __sched schedule(void)
    {
        struct task_struct *tsk = current;          // 1. 拿到当前任务的
        task_struct（RISC-V 上直接读 tp 寄存器）

        sched_submit_work(tsk);                     // 2. 睡前善后
        do {
            preempt_disable();                      // 3.
            关内核抢占，防止切任务时被再次打断
            __schedule(SM_NONE);                    // 4.
            真正执行任务切换的核心函数！
            sched_preempt_enable_no_resched();      // 5.
            等以后切回自己时，重新打开抢占
        } while (need_resched());                   // 6.
        刚切回来再瞄一眼：如果又需要让出 CPU，就再来一轮
        sched_update_worker(tsk);                   // 7. 醒来报到
    }
    EXPORT_SYMBOL(schedule);                        //
    允许内核驱动/模块直接调用
```
##2.2 理解struct rq的任务：
struct rq位于__schedule(unsigned int sched_mode)内。rq:run queue.
每个cpu都有一个rq,作为任务队列，结构体的成员包括：
_lock：自旋锁，修改队列之前必须持锁rq_lock(rq, &rf);
nr_running:cpu上可运行任务的数量/nr_switches 开机后切换上下文次数
dl/rt/cfs:三类调度任务的**子队列**：deadline截止任务，real-time实时任务，fair普通任务
curr/idle/stop:三个任务指针：当前任务/cpu专属idle任务/stop：最高特权线程（为什么最高？)
clock：队列时钟，当前任务进行多久，是否该让位。
##2.3 prev、next、rq->curr的切换：
prev、next是__schedule()的临时局部变量
rq->curr 是长期保存在 struct rq里的字段，始终指向正在运行的任务
刚进__schedule():prev = rq->curr;
next指向下一个任务：next = pick_next_task(rq, prev, &rf);
context_switch真正完成了prev---next的切换
```c
if (likely(prev != next)) {
        ...
        RCU_INIT_POINTER(rq->curr, next);  // rq->curr 从指向 prev 改成指向
        next
        ...
        trace_sched_switch(sched_mode & SM_MASK_PREEMPT, prev, next, prev_state);//ftarce的埋点在这儿！
        rq = context_switch(rq, prev, next, &rf); // 真正切 satp 和寄存器/栈
    }
```
##2.4 trace_sched_switch
位置在/linux/kernel/sched/core.c line6697 ，在rq = context_switch之前
这和它的作用有关，因为它就是events/sched/sched_switch 事件**在内核源码里的埋点**
每次调度器切任务之前，记录四个信息：

参数             │ 含义                  │ 对应 cat trace 里的输出
  ──────────────────┼───────────────────────┼────────────────────────────────
   sched_mode &     │ 是否是被抢占切换（1=  │ 决定 prev_state 是否带 +
   SM_MASK_PREEMPT  │ 抢占，0=主动让出）    │ 号（如 R+）
   prev             │ 即将被切走的任务      │ prev_comm=... prev_pid=...
                    │                       │ prev_prio=...
   next             │ 即将切进来的任务      │ next_comm=... next_pid=...
                    │                       │ next_prio=...
   prev_state       │ prev 离开时的状态     │ prev_state=S（睡眠）/
                    │                       │ R（被抢占）等
由TRACE_EVENT(sched_switch, ...)生成，无法直接搜索源码，关闭追踪时是一条nop,执行echo 1 > events/sched/sched_switch/enable 时：内核动态把那条 nop
      改成跳转指令，跳去执行 ftrace 的记录回调，往 trace 缓冲区写一行日志。
##2.5 context_switch的主要逻辑：
core.c line5325
1.切换前的准备工作
2.切换地址空间/页表
	A.切去执行内核线程 分为user to kernel/kernel to kernel两种情况，对于后者不用切satp
	B.切去执行用户程序 ：执行membarrier_switch_mm(rq, prev->active_mm, next->mm);分情况处理satp
3.切换cpu寄存器和内核栈：**切换上下文**ra(返回地址)/sp（栈指针）/s0~s11；以及tp
/* Here we just switch the register state and the stack. */
	switch_to(prev, next, prev);
执行结束后，cpu已经在跑next的代码流了
4.切换后收尾

##3. GDB调试上下文实现
###3.1 RISCV __switch_to汇编
C语言包装宏：之前的switch_to
底层汇编实现位于linux/arch/riscv/kernel/entry.S:240-277

a0 = prev（task_struct *），a1 = next（task_struct *）；
RV64 下REG_S 就是 sd，REG_L 就是 ld
```asm
SYM_FUNC_START(__switch_to)
        /* 1. 算出 prev->thread 和 next->thread 的地址 */
        li    a4,  TASK_THREAD_RA
        add   a3, a0, a4               // a3 = &prev->thread
        add   a4, a1, a4               // a4 = &next->thread

        /* 2. 保存 prev 的现场（14 个被调用者保存寄存器） */
        REG_S ra,  TASK_THREAD_RA_RA(a3)
        REG_S sp,  TASK_THREAD_SP_RA(a3)
        REG_S s0,  TASK_THREAD_S0_RA(a3)
        ...                            // s1 ~ s10
        REG_S s11, TASK_THREAD_S11_RA(a3)

        /* 3. 恢复 next 的现场 */
        REG_L ra,  TASK_THREAD_RA_RA(a4)
        REG_L sp,  TASK_THREAD_SP_RA(a4)
        REG_L s0,  TASK_THREAD_S0_RA(a4)
        ...                            // s1 ~ s10
        REG_L s11, TASK_THREAD_S11_RA(a4)
    
        /* 4. 切换 current 指针：tp = next */
        move  tp, a1
    
        /* 5. 返回到 next 的 ra（从此开始跑 next 的代码！） */
        ret
    SYM_FUNC_END(__switch_to)
```
                

