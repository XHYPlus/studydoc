#继续昨天的mm学习
子目标三：理解 mm 与 active_mm（45 min）
研究问题：为什么内核线程没有自己的用户地址空间，却仍然能够访问内存？
RE：访问内存必须经过satp的PPN查询，而每一个用户进程的根页表都包含完整的内核空间映射（根页表高半部分），
切换时，所以内核线程可以无缝访问内存。（Lazy TLB，satp不变）
- [x] 阅读 task_struct 中 mm 和 active_mm 的定义。
- [x] 阅读 context_switch() 中 if (!next->mm) 的两个分支。
- [x] 理解 enter_lazy_tlb() 的基本作用。
- [x] 理解内核线程借用地址空间的机制。
- [x] 通过 GDB 观察用户线程与内核线程的区别。
	
验收标准： 能够解释用户线程与内核线程在地址空间管理上的区别。
RE：struct_task->mm（空OR指向mm_sturct）、active_mm(借用or=mm)、根页表（共用内核根页表or独立根页表并且上下两半分层）
子目标四：区分任务切换与地址空间切换（45 min）
研究问题：每一次任务切换都需要修改 satp 吗？
- [x] 定位 switch_mm_irqs_off() 的实际实现。
- [ ] 追踪 RISC-V 的 switch_mm()。
- [ ] 找到实际写入 satp 的代码。
- [ ] 对比切换双方的 mm、active_mm。
- [ ] 在地址空间切换前后观察 satp。
- [ ] 尝试解释不同任务组合下的行为。

#上午 SOEM测试平台
核对设备寻址测试的用例，补充ARMW在单从站的测例
核对逻辑寻址+FMMU配置的用例。
#下午 继续昨天的mm学习
##1.1context_switch() 
执行切换的C程序，包含：地址空间和上下文（CPU寄存器/栈）的切换。
有四种切换情况：
	 * kernel -> kernel   lazy + transfer active
	 *   user -> kernel   lazy + mmgrab_lazy_tlb() active
	 *
	 * kernel ->   user   switch + mmdrop_lazy_tlb() active
	 *   user ->   user   switch
当 next->mm为空时，判断为切换到kernel
enter_lazy_tlb：不切换satp,也就不用刷新TLB
对齐active_mm
	当prev->mm存在，判断为from user切换：mmgrab_lazy_tlb标记借来的mm
	from kernel时：prev->active_mm = NULL
切换到user时：
	switch_mm_irqs_off:**切换页表，写satp**的函数。会判断是否需要写satp,需要的话调用set_mm切换
执行**switch_to**调用__switch_to切换上下文。
##1.2 Lazy TLB:
切换到内核线程的优化策略，不切换satp,不刷新TLB,目的是节省开销。
##1.3GDB 观察用户线程与内核线程的区别
再次记录一下把可执行文件推送sd卡镜像的指令
```bash
# 拷贝进镜像根目录（-o 表示如果已存在则直接覆盖）
    mcopy -o -i work/evalsoc/disk.img mycode/thread_demo ::
    
    # 确认已经写进去了
    mdir -i work/evalsoc/disk.img ::
```
在gdb调试用户程序之前要做：
```gdb
# 把用户态程序 thread_demo 的符号表追加进 GDB
    (gdb) add-symbol-file mycode/thread_demo
 # 给 thread_demo.c 里的 main 下硬件断点
    (gdb) hbreak thread_demo.c:main
    
 #其它调试指令：
     (gdb) l          # 查看当前 C 源码
    (gdb) n          # 单步跳过（next）
    (gdb) s          # 单步进入（step）
    (gdb) p loops    # 打印局部变量
    (gdb) p/x $pc    # 查看当前指令地址

 #给用户态线程切换下断点
 （gdb）hbreak __switch_to if ((struct task_struct *)$a1)->tgid == 157
```
命中断点，next为pid 157,prev为pid 0
```gdb
(gdb) p/x ((struct task_struct *)$a1)->tgid
$3 = 0x9d
(gdb) p/x ((struct task_struct *)$a0)->tgid
$4 = 0x0
```
prev->mm不存在，而prev->active_mm已经清空NULL（LINE51）
```gdb
(gdb) p/x ((struct task_struct *)$a0)->mm
$5 = 0x0
(gdb) p/x ((struct task_struct *)$a0)->active_mm
$6 = 0x0
```
next->mm = next->active_mm
**task_strcut存放在内核空间**
```gdb
(gdb) p/x ((struct task_struct *)$a1)
$12 = 0xff600000023ebf00
(gdb) p/x ((struct task_struct *)$a1)->mm
$7 = 0xff600000023d9400
(gdb) p/x ((struct task_struct *)$a1)->active_mm
$8 = 0xff600000023d9400
```
next的根页表：
注意，在执行switch_to时已经完成了satp切换，所以此时的satp对应的是next的pgd
```gdb
(gdb) p/x ((struct task_struct *)$a1)->active_mm->pgd
$9 = 0xff600000024a8000
(gdb) p/x $satp
$13 = 0xa0060000000824a8
```

next->mm的其它内容：
```gbd
(gdb) p/x ((struct task_struct *)$a1)->active_mm->start_code
$10 = 0x55558be5a000
(gdb) p/x ((struct task_struct *)$a1)->active_mm->start_stack
$11 = 0x7fffedd11cd0
```
##2.1 switch_mm_irqs_off() 的实现 & 写入satp的代码
在mmu_context.h有如下定义：
```c
# define switch_mm_irqs_off switch_mm
```
实际上是switch_mm->set_mm实现，位于linux/arch/riscv/mm/context.c
set_mm根据硬件asid的情况分类执行set_mm_asid/set_mm_noasid

如何写入satp？
```c
csr_write(CSR_SATP, virt_to_pfn(mm->pgd) | satp_mode);

```
hbreak mm/context.c:switch_mm
