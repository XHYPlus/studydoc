# RISC-V Linux 汇编启动入口 `head.S` 全解指南

本文档面向**不熟悉汇编语法**的读者，全面解析 [head.S](linux/arch/riscv/kernel/head.S)（共 462 行）在 RISC-V Linux 启动过程中的核心作用、各段代码的职责与设计思路，并对代码中**第一次出现的每一条 RISC-V 汇编指令和汇编器伪操作**给出通俗解释。

---

## 1. `head.S` 在整个系统启动中的位置与作用

在 Nuclei Linux SDK（`evalsoc`）中，系统上电后的执行接力顺序是：

1. **Freeloader**（芯片上电后的第一级引导程序）
2. **OpenSBI**（运行在特权级 M-mode，提供底层 SBI 固件服务，并唤醒/管理多核）
3. **U-Boot**（运行在 S-mode，从 SD 卡读取 `uImage.lz4` 并解压到物理内存 `0x80400000`）
4. **Linux 内核汇编入口 `head.S`**（物理地址 `0x80400000`，即 `_start`）
5. **Linux C 语言入口 `start_kernel`**（虚拟地址 `0xffffffff80600650`）

### 为什么不能直接执行 C 语言函数 `start_kernel`？

U-Boot 跳转到 Linux 入口的一瞬间，CPU 处于一种“原始状态”，C 语言代码赖以运行的环境**全部尚未就绪**：
- **没有栈（Stack，`sp` 寄存器未初始化）**：C 语言调用函数、保存局部变量必须依赖栈空间。
- **没有全局指针（`gp` 未初始化）**：编译器用 `gp` 加速访问全局变量。
- **未初始化数据区（`.bss` 段）未清零**：C 语言规定未初始化的全局变量默认值为 `0`，但在扁平二进制镜像（`Image`）里这块内存可能留着随机脏数据。
- **MMU（内存管理单元）尚未开启**：CPU 此时直接访问物理地址（例如 `0x8040xxxx`），而 Linux 内核编译链接时使用的是高地址虚拟地址（例如 `0xffffffff80xxxxxx`）。
- **异常/中断处于无保护状态**：必须先屏蔽中断，并在开启 MMU 和初始化完成时挂载异常处理入口。

**`head.S` 的使命**：用最底层的汇编指令在物理地址环境下把以上基础设施一一搭好、创建早期页表并打开 MMU、把执行流平滑切换到虚拟地址空间，最后把控制权交给主核的 C 语言入口 `start_kernel`（以及从核的 `smp_callin`）。

### 本 SDK 默认配置下的编译开关对照

`head.S` 中包含大量 `#ifdef CONFIG_...` 条件编译代码，用于兼容不同硬件模式。在当前 `evalsoc` 默认配置（[work/evalsoc/linux/.config](work/evalsoc/linux/.config)）下：

| 配置宏 | 当前状态 | 含义与影响 |
| --- | --- | --- |
| `CONFIG_MMU` | **开启 (`y`)** | 启用虚拟内存，会执行 `relocate_enable_mmu` 开启分页。 |
| `CONFIG_SMP` | **开启 (`y`)** | 支持多核（8 核），包含从核入口 `secondary_start_sbi`。 |
| `CONFIG_EFI` | **开启 (`y`)** | 镜像开头生成兼容 UEFI 的 `"MZ"` 伪指令头部。 |
| `CONFIG_FPU` / `CONFIG_RISCV_ISA_V` | **开启 (`y`)** | 支持浮点与向量扩展（相关清零代码仅 M 模式分支用到）。 |
| `CONFIG_RISCV_M_MODE` | **关闭** | 内核运行在 S-mode（由 OpenSBI 引导），因此 PMP 配置和 `reset_regs` 不参与编译。 |
| `CONFIG_XIP_KERNEL` | **关闭** | 内核在 RAM 中运行（非直接在 Flash 上就地执行），`XIP_FIXUP_OFFSET` 宏展开为空。 |
| `CONFIG_RISCV_BOOT_SPINWAIT` | **关闭** | 使用 OpenSBI HSM 机制唤醒从核，不使用 `hart_lottery` 自旋抢票。 |
| `CONFIG_BUILTIN_DTB` | **关闭** | 设备树（DTB）由 U-Boot 通过寄存器 `a1` 传入，不内置在内核里。 |

---

## 2. 整体启动流程图

```mermaid
flowchart TD
    subgraph Boot["U-Boot 移交控制权 (物理地址 0x80400000, MMU 关闭)"]
        A["_start (第21行): 镜像头<br/>第1条指令 c.li s4,-13<br/>第2条指令 j _start_kernel"] --> B["_start_kernel (第197行)<br/>屏蔽中断、设置 gp、禁用内核态 FPU/Vector"]
    end

    subgraph Primary["主核 (Boot Hart) 初始化 (物理地址运行)"]
        B --> C["清空 .bss 段并保存 boot_cpu_hartid"]
        C --> D["准备临时栈 (init_thread_union)<br/>a0 = DTB物理地址"]
        D --> E["调用 C 函数 setup_vm(a0)<br/>创建 trampoline_pg_dir 和 early_pg_dir"]
        E --> F["调用 relocate_enable_mmu(early_pg_dir)<br/>1. 把返回地址 ra 换算为虚拟地址<br/>2. 先切 trampoline 页表并借 stvec 跳转<br/>3. 再切 early_pg_dir 正式开启分页"]
    end

    subgraph Virtual["虚拟地址空间 (0xffffffff80xxxxxx, MMU 已开启)"]
        F --> G["setup_trap_vector(): 挂载 handle_exception"]
        G --> H["用虚拟地址重新加载 tp 和 sp"]
        H --> I["call soc_early_init -> tail start_kernel<br/>正式进入 Linux C 内核!"]
    end

    subgraph Secondary["其他从核 (Secondary Harts, 由 OpenSBI HSM 唤醒)"]
        S1["secondary_start_sbi (第132行)<br/>OpenSBI 传入 a0=hartid, a1=boot_data"] --> S2["关中断、设 gp、禁用 FPU/Vector<br/>读取从核专用的 tp 和 sp"]
        S2 --> S3["调用 relocate_enable_mmu(swapper_pg_dir)<br/>开启内核正式页表并切换虚拟地址"]
        S3 --> S4["setup_trap_vector() -> tail smp_callin<br/>从核上线加入调度!"]
    end
```

---

## 3. RISC-V 汇编零基础速通

在看具体代码之前，只需要记住以下 **4 条核心规则**：

### 规则一：指令的书写顺序通常是“目标在最左边”
C 语言写 `a = b + c`，RISC-V 汇编写作 `add a, b, c`：
- **第一个操作数**通常是存放结果的**目标寄存器**（写 CSR 控制寄存器指令 `csrw` 等少数指令例外）。
- 内存读写的括号语法 `偏移(基址寄存器)` 表示地址 `基址 + 偏移`，例如 `8(sp)` 表示地址 `sp + 8`。

### 规则二：通用寄存器的别名与分工
RISC-V 有 32 个通用整数寄存器（`x0` ~ `x31`），汇编里通常用它们的**功能别名**（ABI 名称）：

| 寄存器别名 | 硬件编号 | 在 `head.S` 中的典型用途 |
| --- | --- | --- |
| `zero` | `x0` | **恒为 0**。读它永远得到 `0`；往里写数据会被硬件直接丢弃。 |
| `ra` | `x1` | **Return Address（返回地址）**：调用函数时存放“做完之后回到哪里”。 |
| `sp` | `x2` | **Stack Pointer（栈指针）**：指向当前栈顶。 |
| `gp` | `x3` | **Global Pointer（全局指针）**：用来快速定位全局变量区。 |
| `tp` | `x4` | **Thread Pointer（线程指针）**：Linux 内核用它始终指向当前任务的 `task_struct`（`init_task`）。 |
| `t0` ~ `t6` | `x5`~`x7`, `x28`~`x31` | **Temporary（临时寄存器）**：随时拿来算中间结果，不用保存。 |
| `s0` ~ `s11` | `x8`~`x9`, `x18`~`x27` | **Saved（保留寄存器）**：跨函数调用需保留的值。 |
| `a0` ~ `a7` | `x10` ~ `x17` | **Argument（参数/返回值寄存器）**：传给函数的第 1~8 个参数（`head.S` 入口时 `a0=hartid`, `a1=DTB地址`）。 |

### 规则三：CSR（控制与状态寄存器）是 CPU 的“配置开关”
像开/关中断（`sie`、`sip`）、配置异常入口（`stvec`）、开启 MMU 页表（`satp`）这些特权操作，不能用普通 `add`/`ld`，必须用专用的 **CSR 指令**（如 `csrw`、`csrr`、`csrs`、`csrc`）读写。

### 规则四：区分“真指令”“伪指令”“汇编器伪操作”和“C 预处理宏”
- **以英文点 `.` 开头的指令**（如 `.align 2`、`.dword`、`.global`）：不是 CPU 执行的指令，而是给汇编器的**排版/数据声明指令**（伪操作）。
- **全大写宏**（如 `ENTRY(...)`、`REG_L`、`CSR_TVEC`、`XIP_FIXUP_OFFSET`）：由 C 预处理器在汇编前替换掉。在 64 位（RV64）S-mode 内核下：
  - `REG_L` 展开为 `ld`（读取 64 位双字）；`REG_S` 展开为 `sd`（写入 64 位双字）。
  - `CSR_IE` / `CSR_IP` / `CSR_TVEC` / `CSR_SCRATCH` / `CSR_STATUS` 分别展开为 S-mode 的 `sie` / `sip` / `stvec` / `sscratch` / `sstatus`。
  - `XIP_FIXUP_OFFSET` 在非 XIP 内核中展开为空（什么都不做）。

---

## 4. 各部分代码与指令逐段解析

---

### 第一部分：镜像头部与第一入口 `_start`（第 1 ~ 70 行）

```asm
20: __HEAD                          # 将后续代码放入 .head.text 最前段
21: ENTRY(_start)                   # 声明全局入口符号 _start（镜像第 0 字节）
28: #ifdef CONFIG_EFI
32: 	c.li s4,-13             # s4 = -13（机器码 0x5a4d，小端序恰好为 UEFI 头 "MZ"）
33: 	j _start_kernel         # 跳过下方 64 字节镜像头数据，直接跳转到 _start_kernel
34: #else
36: 	j _start_kernel         # 非 UEFI 配置：直接跳转到 _start_kernel
38: 	.word 0                 # 填充 4 字节 0，保持头部偏移对齐
39: #endif
40: 	.balign 8               # 按 8 字节边界对齐
47: 	.dword 0x200000         # 建议加载偏移：距 RAM 起始处 2 MiB（RV64）
54: 	.dword _end - _start    # 内核镜像的有效总字节大小
55: 	.dword __HEAD_FLAGS     # 内核头标志位（如大小端信息）
56: 	.word RISCV_HEADER_VERSION  # RISC-V Image 头版本号
57: 	.word 0                 # 保留字段（填 0）
58: 	.dword 0                # 保留字段（填 0）
59: 	.ascii RISCV_IMAGE_MAGIC    # 魔数 1："RISCV\0\0\0"
60: 	.balign 4               # 按 4 字节边界对齐
61: 	.ascii RISCV_IMAGE_MAGIC2   # 魔数 2："RSC\x05"，供引导程序校验镜像格式
...
```

#### 首次出现的指令与伪操作详解
- **`__HEAD` / `ENTRY(_start)`**：内核宏，把这段代码放进专门的最开头代码段 `.head.text`，并把 `_start` 声明为全局可见的函数/入口符号（链接时就放在 `0xffffffff80000000`，即镜像第 0 字节）。
- **`c.li s4, -13`**（压缩立即数加载，Compressed Load Immediate）：
  - **语法**：`c.li 目标寄存器, 小立即数`
  - **含义**：把数字 `-13` 放进寄存器 `s4`。它是 16 位压缩指令，之所以特意选 `s4` 和 `-13`，是因为它的机器码 `0x5a4d` 在小端序内存里正好是两个 ASCII 字母 **`'M'` `'Z'`**——这是 UEFI 可执行文件必须有的魔数头，而执行这条指令对 Linux 没有任何副作用。
- **`j _start_kernel`**（无条件跳转，Jump）：
  - **语法**：`j 目标标签`
  - **含义**：直接把 PC（程序计数器）跳到 `_start_kernel` 标签处继续执行，从而跨过第 40 ~ 69 行的镜像头数据区（如果不跳过，CPU 就会把后面的版本号、魔数当成指令执行而崩溃）。
- **`.balign N`**（按字节对齐）：要求下一条数据/指令的地址必须是 `N`（如 8 或 4）的整数倍，不够就补 0。
- **`.word 值` / `.dword 值` / `.ascii "字符串"`**：在内存中直接写入一个 32 位整数（4 字节）、64 位双字（8 字节）或 ASCII 字符串字节。

#### 这段代码的整体作用
构造符合 Linux RISC-V 规范的 **64 字节内核镜像头（Image Header）**。U-Boot 等引导程序可以通过读取偏移 `0x08` 处的 `0x200000`（建议从内存起始偏移 2MB 加载）、偏移 `0x10` 处的镜像有效大小 `_end - _start` 以及魔数 `"RISCV\0\0\0"` / `"RSC\x05"` 来识别并校验内核镜像。而当 CPU 从 `_start`（物理地址 `0x80400000`）开始执行时，只会跑前两条指令 `c.li` + `j _start_kernel`，立刻跳到第 197 行的内核初始化主线。

---

### 第二部分：开启 MMU 并切换到虚拟地址 `relocate_enable_mmu`（第 71 ~ 129 行）

这是整个 `head.S` 中**最精妙也最关键**的函数。当主核或从核在 C 函数里建好页表后，调用这个函数正式开启 MMU 分页。

> **核心难点**：当前一条指令还在物理地址 `0x8040xxxx` 执行时，一旦下一条指令把页表基址写入 `satp` 寄存器打开 MMU，CPU 的取指地址会**瞬间变成需要经过页表翻译的虚拟地址**！为了防止开启 MMU 的那一刹那“脚底踩空”跑飞，这里采用“**先改返回地址 + 过渡页表（`trampoline_pg_dir`）+ 异常兜底跳转（`stvec`）+ 正式页表**”的四步切换法。

```asm
71: .align 2                                # 按 4 字节对齐（2^2 = 4）
73: 	.global relocate_enable_mmu     # 声明为全局函数，主核和从核都会调用
74: relocate_enable_mmu:                    # 入口参数 a0 = 待切换的目标页表物理基址
76: 	la a1, kernel_map               # 取 kernel_map 结构体当前地址（物理地址）
77: 	XIP_FIXUP_OFFSET a1             # 非 XIP 内核下展开为空
78: 	REG_L a1, KERNEL_MAP_VIRT_ADDR(a1)  # 读出内核链接时的虚拟起始地址（VA）
79: 	la a2, _start                   # 取 _start 当前所在物理地址（PA）
80: 	sub a1, a1, a2                  # a1 = VA - PA（计算虚拟与物理地址差值偏移）
81: 	add ra, ra, a1                  # 将返回地址 ra 提前加上偏移，转换为虚拟地址
84: 	la a2, 1f                       # 取前方局部标签 1: 的当前物理地址
85: 	add a2, a2, a1                  # 算出标签 1: 对应的虚拟地址
86: 	csrw CSR_TVEC, a2               # 将异常入口 stvec 指向标签 1: 的虚拟地址（兜底跳转）
89: 	srl a2, a0, PAGE_SHIFT          # 将目标页表物理地址右移 12 位，得到页框号 PPN
90: 	la a1, satp_mode                # 取 satp_mode 变量物理地址
92: 	REG_L a1, 0(a1)                 # 读出分页模式位（如 Sv57 对应的高 4 位 0xa...）
93: 	or a2, a2, a1                   # 拼出目标页表的完整 satp 值存入 a2
101: 	la a0, trampoline_pg_dir        # 取过渡页表 trampoline_pg_dir 的物理地址
103: 	srl a0, a0, PAGE_SHIFT          # 右移 12 位得到过渡页表 PPN
104: 	or a0, a0, a1                   # 拼出过渡页表的完整 satp 值存入 a0
105: 	sfence.vma                      # 清空旧 TLB 缓存，确保新写入的页表条目可见
106: 	csrw CSR_SATP, a0               # 写入过渡页表正式开启 MMU！（若 VA!=PA 将触发异常跳至 1:）
107: .align 2                                # stvec 要求异常跳转目标必须 4 字节对齐
108: 1:                                      # 从此标签起，CPU 已处于虚拟地址空间！
110: 	la a0, .Lsecondary_park         # 取停泊死循环标签的虚拟地址
111: 	csrw CSR_TVEC, a0               # 重置 stvec 为安全停泊点（若切正式页表出错可停住）
114: .option push                            # 保存当前汇编器选项
115: .option norelax                         # 临时关闭松弛优化，防止 la gp,__global_pointer$ 被误优化
116: 	la gp, __global_pointer$        # 在虚拟地址空间中加载虚拟版全局指针 gp
117: .option pop                             # 恢复汇编器选项
125: 	csrw CSR_SATP, a2               # 切换为正式页表（early_pg_dir 或 swapper_pg_dir）
126: 	sfence.vma                      # 再次刷新 TLB，清除过渡页表的残留缓存
128: 	ret                             # 跳转到已改为虚拟地址的 ra，返回调用者
```

#### 首次出现的指令与伪操作详解
- **`.align 2`**：按 $2^2 = 4$ 字节对齐（RISC-V 中 `.align N` 表示按 $2^N$ 字节对齐；同时 `stvec` 要求异常处理地址低 2 位为 0，即 4 字节对齐）。
- **`.global 符号名`**：声明函数为全局符号，其他文件也可引用。
- **`la 目标寄存器, 标签`**（Load Address，伪指令）：
  - **含义**：计算“标签”所在位置的地址并存入目标寄存器。注意 `la` 用的是 **PC 相对寻址**（`auipc` + `addi`），所以**开启 MMU 前执行 `la` 拿到的是物理地址，开启 MMU 后执行 `la` 拿到的是虚拟地址**！
- **`REG_L 目标, 偏移(基址)`**（64 位下为 `ld`，Load Doubleword）：
  - **含义**：从内存地址 `基址 + 偏移` 处读取 8 字节（64 位）数据，存入目标寄存器。
- **`sub 目标, 源1, 源2`**（减法，Subtract）：`目标 = 源1 - 源2`。第 80 行 `sub a1, a1, a2` 计算 `内核虚拟基址 - 内核物理基址`（即 VA 与 PA 的差值偏移）。
- **`add 目标, 源1, 源2`**（加法，Add）：`目标 = 源1 + 源2`。第 81 行 `add ra, ra, a1` 把函数返回地址 `ra` 从物理地址提前加上偏移量，变成虚拟地址！这样第 128 行 `ret` 时就直接返回到了虚拟地址空间。
- **`la a2, 1f` 与局部数字标签 `1:`**：
  - **语法**：在汇编中可以用 `1:`、`2:` 作为局部临时标签；`1f` 中的 `f` 代表 **forward（向前/向下查找最近的 `1:`）**，如果是 `1b` 则代表 backward（向上查找）。
  - **含义**：第 84 ~ 85 行算出“标签 `1:` 对应的虚拟地址”，存入 `a2`。
- **`csrw CSR名, 源寄存器`**（Write CSR）：把源寄存器的值写入指定控制状态寄存器。
  - 第 86 行 `csrw CSR_TVEC, a2` 把异常入口 `stvec` 设为标签 `1:` 的**虚拟地址**。精妙之处在于：一旦第 106 行写入 `satp` 开启 MMU，如果下一行继续取物理地址触发了缺页异常（因为 `VA != PA`），CPU 会立刻跳转到 `stvec`——恰好就是标签 `1:` 的虚拟地址，借异常机制无缝着陆到虚拟地址空间！
- **`srl 目标, 源, 移位次数`**（逻辑右移，Shift Right Logical）：把 `源` 无符号右移指定位数（第 89 行右移 `PAGE_SHIFT` 即 12 位，相当于除以 4096，把页表物理地址转成物理页框号 PPN，满足 RISC-V `satp` 寄存器格式）。
- **`or 目标, 源1, 源2`**（按位或，Bitwise OR）：把页框号 PPN 与 `satp_mode`（如 Sv57/Sv48 模式位）拼成完整的 `satp` 写入值。
- **`sfence.vma`**（刷新虚拟内存 TLB 缓存，Supervisor Fence Virtual Memory Address）：确保在改写页表或切换 `satp` 前后，CPU 清空旧的地址翻译缓存（TLB），让新页表立即生效。
- **`.option push` / `.option norelax` / `.option pop`**：
  - 汇编器默认会做“松弛优化（relaxation）”，把 `la gp, __global_pointer$` 优化成 `mv gp, gp`（在给 `gp` 赋值前这样做就会出错！）。这三行临时保存编译选项、关闭松弛优化、加载完 `gp` 后再恢复选项。第 116 行此时已经在虚拟地址下了，所以这里加载的是虚拟地址版的全局指针 `gp`。
- **`ret`**（函数返回，Return，伪指令，等同 `jalr x0, 0(ra)`）：跳转到 `ra` 寄存器保存的地址（第 81 行已将其提前改写为虚拟地址），完成向虚拟地址空间的切换。

GDB调试，在临时页表写入satp,MMU开启的瞬间发生了什么？
CPU通过触发缺页异常，来让PC跳转到虚拟地址。

=> 0x80401044:	csrw	satp,a0
   0x80401048:	auipc	a0,0x0
   0x8040104c:	addi	a0,a0,128
   0x80401050:	csrw	stvec,a0
   0x80401054:	auipc	gp,0xeb2
(gdb) si
0x0000000080401048 in ?? ()
1: /x $pc = 0x80401048
2: /x $a0 = 0xa0000000000812bd
3: /x $a1 = 0xa000000000000000
4: /x $satp = 0xa0000000000812bd
5: x/5i $pc
=> 0x80401048:	<error: Cannot access memory at address 0x80401048>
(gdb) p/x $pc
$1 = 0x80401048
(gdb) si
Cannot access memory at address 0x80401048
(gdb) thbreak *0xffffffff80001048
Hardware assisted breakpoint 4 at 0xffffffff80001048: file /home/k/SOC_SDK/nuclei-linux-sdk/linux/arch/riscv/kernel/head.S, line 110.
(gdb) continue
Continuing.

Thread 8 hit Temporary breakpoint 4, _start () at /home/k/SOC_SDK/nuclei-linux-sdk/linux/arch/riscv/kernel/head.S:110
110		la a0, .Lsecondary_park
1: /x $pc = 0xffffffff80001048
2: /x $a0 = 0xa0000000000812bd
3: /x $a1 = 0xa000000000000000
4: /x $satp = 0xa0000000000812bd
5: x/5i $pc
=> 0xffffffff80001048 <_start+4168>:	auipc	a0,0x0
   0xffffffff8000104c <_start+4172>:	addi	a0,a0,128
   0xffffffff80001050 <_start+4176>:	csrw	stvec,a0
   0xffffffff80001054 <_start+4180>:	auipc	gp,0xeb2
   0xffffffff80001058 <_start+4184>:	addi	gp,gp,860
(gdb) list
105		sfence.vma
106		csrw CSR_SATP, a0
107	.align 2
108	1:
109		/* Set trap vector to spin forever to help debug */
110		la a0, .Lsecondary_park
111		csrw CSR_TVEC, a0
112	
113		/* Reload the global pointer */
114	.option push
(gdb) 




---

### 第三部分：从核启动入口 `secondary_start_sbi`（第 131 ~ 175 行）

在多核系统（SMP）中，主核启动到一定阶段后会通过 OpenSBI 的 HSM 接口唤醒其余核（从核）。从核醒来后直接进入 `secondary_start_sbi`，此时 `a0` 存放该核的 `hartid`，`a1` 存放主核准备好的启动结构体指针（内含该核专属的栈指针和任务指针）。

```asm
132: secondary_start_sbi:                    # OpenSBI HSM 唤醒从核入口：a0=hartid, a1=启动数据指针
134: 	csrw CSR_IE, zero               # 清零 sie，屏蔽所有 S 模式中断
135: 	csrw CSR_IP, zero               # 清零 sip，清除所有挂起的中断标志
138: 	.option push                    # 保存汇编器选项
139: 	.option norelax                 # 关闭松弛优化
140: 		la gp, __global_pointer$  # 加载全局指针 gp（此时仍为物理地址）
141: 	.option pop                     # 恢复汇编器选项
147: 	li t0, SR_FS_VS                 # 装载 sstatus 中浮点(FS)与向量(VS)状态位掩码
148: 	csrc CSR_STATUS, t0             # 关闭内核态 FPU 与 Vector 单元，防止内核代码误用
151: 	la a3, .Lsecondary_park         # 取停泊死循环地址
152: 	csrw CSR_TVEC, a3               # 早期异常保护：若出错则跳入停泊死循环
155: 	li a2, SBI_HART_BOOT_TASK_PTR_OFFSET   # 加载 task_struct 指针在启动结构体中的偏移
157: 	add a2, a2, a1                  # 计算该从核 task_struct 指针的存放地址
158: 	REG_L tp, (a2)                  # 从内存中读取并设置当前从核的线程指针 tp
159: 	li a3, SBI_HART_BOOT_STACK_PTR_OFFSET  # 加载内核栈指针在启动结构体中的偏移
161: 	add a3, a3, a1                  # 计算该从核栈指针的存放地址
162: 	REG_L sp, (a3)                  # 从内存中读取并设置当前从核的栈指针 sp
164: .Lsecondary_start_common:               # 从核公共启动路径（SBI 与 Spinwait 汇合于此）
168: 	la a0, swapper_pg_dir           # 取内核正式页表 swapper_pg_dir 的物理地址作为参数 a0
170: 	call relocate_enable_mmu        # 开启 MMU 并切换到虚拟地址空间
172: 	call setup_trap_vector          # 安装正式的内核异常/中断处理向量
173: 	tail smp_callin                 # 尾调用进入 C 函数 smp_callin()，完成从核上线
```

#### 首次出现的指令详解
- **`li 目标寄存器, 立即数`**（Load Immediate，伪指令）：把一个整数常数直接放进寄存器（例如第 147 行加载浮点/向量状态位掩码 `SR_FS_VS`）。
- **`csrc CSR名, 掩码寄存器`**（CSR Clear Bits）：把掩码寄存器中**为 1 的那些位**在 CSR 寄存器中**清零**，其余位保持不变。
  - 第 148 行 `csrc CSR_STATUS, t0` 清除 `sstatus` 中的 `FS` 和 `VS` 位（设为 Off）。这是 Linux 内核的自我保护：内核通常不使用浮点/向量寄存器，故意关闭它们可以让任何误用浮点/向量指令的内核代码立刻触发非法指令异常而被抓出来。
- **`call 函数名`**（调用函数，伪指令）：跳转到目标函数，并自动把**下一条指令的地址存入 `ra`**，等对方执行 `ret` 时能返回这里继续往下跑。
- **`tail 函数名`**（尾调用，Tail Call，伪指令）：直接跳转到目标函数且**不再修改 `ra`**（不再回来）。第 173 行 `tail smp_callin` 意味着该从核已经完成汇编初始化并开启 MMU，正式移交给 C 函数 `smp_callin()` 进行调度器初始化。

---

### 第四部分：异常向量挂载与停泊循环（第 176 ~ 195 行）

```asm
176: .align 2                                # stvec 要求入口地址按 4 字节对齐
177: setup_trap_vector:                      # 安装内核异常向量函数
179: 	la a0, handle_exception         # 取汇编异常处理总入口 handle_exception 的虚拟地址
180: 	csrw CSR_TVEC, a0               # 将其写入 stvec，正式接管系统异常与中断
186: 	csrw CSR_SCRATCH, zero          # 将 sscratch 清零，约定：为 0 表示当前处于内核态
187: 	ret                             # 返回调用者
189: .align 2                                # 按 4 字节对齐
190: .Lsecondary_park:                       # 多余核或早期出错核的停泊标签
192: 	wfi                             # Wait For Interrupt：让 CPU 进入低功耗休眠等待中断
193: 	j .Lsecondary_park              # 醒来后跳回原地继续 wfi，安全空转
195: END(_start)                             # 标记 _start 函数作用域结束
```

#### 首次出现的指令详解
- **`wfi`**（Wait For Interrupt，等待中断）：让当前 CPU 核进入低功耗休眠，直到有中断发生才醒来；醒来后第 193 行 `j .Lsecondary_park` 又跳回去继续睡，形成一个安全省电的“死等”状态（用于编号超出 `NR_CPUS` 的多余核，或在早期初始化中发生致命异常时原地停住方便调试器观察）。

#### 整体作用
- **`setup_trap_vector`**：在开启 MMU 后调用，把异常/中断处理总入口 `stvec` 正式指向汇编总控函数 `handle_exception`（在 `entry.S` 中），并把 `sscratch` 清零（向 `handle_exception` 约定：`sscratch == 0` 表示异常发生前 CPU 本就处于内核态）。

---

### 第五部分：主核初始化主线 `_start_kernel`（第 197 ~ 360 行）

这里是第 33 行 `j _start_kernel` 跳过来后，主核正式开始搭建 C 运行环境的主流程：

#### 5.1 关中断与 M-mode 专属初始化（第 197 ~ 229 行）
```asm
197: ENTRY(_start_kernel)                    # 内核初始化主入口（S-mode 下 a0=hartid, a1=DTB 地址）
199: 	csrw CSR_IE, zero               # 屏蔽所有中断（sie = 0）
200: 	csrw CSR_IP, zero               # 清除所有挂起中断（sip = 0）
202: #ifdef CONFIG_RISCV_M_MODE              # 以下仅在无 OpenSBI 的纯 M-mode 内核编译
204: 	fence.i                         # 同步指令缓存，确保后续取指准确
207: 	call reset_regs                 # 调用寄存器清零函数（保留 ra, a0, a1）
...                                     # 省略 PMP 全内存访问权限配置代码
228: 	csrr a0, CSR_MHARTID            # M-mode 无固件传参，自己读取 mhartid 放入 a0
229: #endif
```
- **首次出现的指令**：
  - **`fence.i`**：同步指令缓存与数据缓存（保证之前刚写进内存的指令能被 CPU 正确取指）。
  - **`csrr 目标寄存器, CSR名`**（Read CSR）：从控制寄存器读取值。第 228 行读取当前硬件线程 ID（`mhartid`）放到 `a0`。
- **作用**：先屏蔽所有中断并清除挂起标志；如果内核是直接跑在没有 OpenSBI 的 M-mode（本 SDK 默认不启用），还会清理寄存器、配置 PMP 允许访问全内存，并自己读取 `mhartid` 到 `a0`（S-mode 下由 OpenSBI/U-Boot 提前把 `hartid` 放进 `a0` 了）。

#### 5.2 初始化 `gp`、关闭 FPU/Vector、以及 Spinwait 抢票（第 231 ~ 270 行）
```asm
232: .option push                            # 保存汇编器选项
233: .option norelax                         # 关闭松弛优化
234: 	la gp, __global_pointer$        # 加载全局指针 gp（此时为物理地址）
235: .option pop                             # 恢复汇编器选项
241: 	li t0, SR_FS_VS                 # 加载 FPU 与 Vector 使能位掩码
242: 	csrc CSR_STATUS, t0             # 禁用内核态 FPU/Vector，防误用
244: #ifdef CONFIG_RISCV_BOOT_SPINWAIT       # 以下仅在自旋等待（非 SBI HSM）多核模式编译
246: 	blt a0, t0, .Lgood_cores        # 若 hartid < CONFIG_NR_CPUS 则跳转到 .Lgood_cores
247: 	tail .Lsecondary_park           # 否则核号超限，直接进入休眠停泊
...
253: 	la a3, hart_lottery             # 取原子抢票变量 hart_lottery 的地址
254: 	li a2, 1                        # 准备增量值 1
255: 	amoadd.w a3, a2, (a3)           # 原子加 1 并返回旧值到 a3（仅第 1 个核拿到 0）
256: 	bnez a3, .Lsecondary_start      # 若拿到的不是 0，说明是“从核”，跳去等待主核初始化
...                                     # （以下为 XIP 模式下的魔数原子抢票分支）
261: 	mv a2, a3                       # a2 = RAM 中 hart_lottery 的地址（经 XIP_FIXUP_OFFSET 修正）
264: 	lw t1, (a3)                     # 从 Flash 读取固定魔数值到 t1
265: 	amoswap.w t0, t1, (a2)          # 原子交换 RAM 中的值与魔数，旧值存入 t0
267: 	beq t0, t1, .Lsecondary_start   # 若旧值已等于魔数，说明主核已产生，本核跳去从核等待区
270: #endif
```
- **首次出现的指令**：
  - **`blt r1, r2, 标签`**（Branch if Less Than，有符号小于跳转）：如果 `r1 < r2` 则跳转到指定标签。
  - **`amoadd.w 目标, 加数, (内存地址)`**（原子内存加，Atomic Memory Operation Add Word）：以**多核不可被打断的原子方式**读取内存地址中的 32 位整数存到 `目标`，同时把内存里的值加上 `加数` 写回。只有一个最快的核能读到初始值 `0`（成为主核），其他核读到的都是 `>= 1`。
  - **`bnez 寄存器, 标签`**（Branch if Not Equal to Zero）：如果寄存器不等于 0 就跳转。拿到非 0 号码的从核全部跳去 `.Lsecondary_start` 等待。
  - **`mv 目标, 源`**（Move，伪指令）：把 `源` 的值复制到 `目标`（等同于 `addi 目标, 源, 0`）。
  - **`lw 目标, (地址)`**（Load Word）：从内存读取 32 位有符号整数。
  - **`amoswap.w 旧值, 新值, (内存地址)`**（原子交换）：原子地把内存里的值读入 `旧值`，同时把 `新值` 写入该内存（用于 XIP 模式下基于魔数的核抢票）。
  - **`beq r1, r2, 标签`**（Branch if Equal）：如果 `r1 == r2` 则跳转。

#### 5.3 清空 `.bss` 段并记录主核 ID（第 282 ~ 295 行）
```asm
284: 	la a3, __bss_start              # a3 = .bss 段起始物理地址
285: 	la a4, __bss_stop               # a4 = .bss 段结束物理地址
286: 	ble a4, a3, clear_bss_done      # 若结束地址 <= 起始地址（.bss 为空），直接跳过清零
287: clear_bss:                              # 循环清零标签
288: 	REG_S zero, (a3)                # 向 a3 指向的 8 字节内存写入 0
289: 	add a3, a3, RISCV_SZPTR         # 指针后移 8 字节（RV64 下 RISCV_SZPTR = 8）
290: 	blt a3, a4, clear_bss           # 若尚未到达 __bss_stop，继续循环清零
291: clear_bss_done:                         # .bss 清零完成
293: 	la a2, boot_cpu_hartid          # 取全局变量 boot_cpu_hartid 的物理地址
295: 	REG_S a0, (a2)                  # 将主核 hartid（a0）写入 boot_cpu_hartid 保存
```
- **首次出现的指令**：
  - **`ble r1, r2, 标签`**（Branch if Less or Equal）：如果 `r1 <= r2` 则跳转（防止 `.bss` 为空时死循环）。
  - **`REG_S zero, (a3)`**（64 位下为 `sd`，Store Doubleword）：把 `zero`（即 0）写入 `a3` 指向的内存单元。每次写完把 `a3` 加上指针字节数 `RISCV_SZPTR`（64 位下是 8），循环直到 `__bss_stop`，把整块 `.bss` 清零。
- **作用**：为 C 语言清零未初始化全局变量区，并把主核的 `hartid`（存在 `a0` 中）保存到全局变量 `boot_cpu_hartid`。

#### 5.4 建立早期页表、开 MMU 并跃入 `start_kernel`（第 297 ~ 330 行）
```asm
298: 	la tp, init_task                        # 用物理地址设置 0 号进程指针 tp
299: 	la sp, init_thread_union + THREAD_SIZE  # 用物理地址设置初始内核栈顶 sp
301: 	addi sp, sp, -PT_SIZE_ON_STACK          # 栈顶下移，预留 pt_regs 现场保存空间
306: 	mv a0, a1                               # 把 DTB 设备树物理地址从 a1 移至第 1 参数 a0
309: 	la a3, .Lsecondary_park                 # 取停泊标签地址
310: 	csrw CSR_TVEC, a3                       # 建页表期间若出异常则安全停泊
311: 	call setup_vm                           # 调用 C 函数 setup_vm(dtb_pa) 创建早期页表
313: 	la a0, early_pg_dir                     # 取早期页表 early_pg_dir 物理地址作为参数 a0
315: 	call relocate_enable_mmu                # 打开 MMU 并平滑切换至虚拟地址空间！
318: 	call setup_trap_vector                  # 在虚拟地址下安装正式异常处理函数 handle_exception
320: 	la tp, init_task                        # 重新加载 tp（此时拿到的是虚拟地址）
321: 	la sp, init_thread_union + THREAD_SIZE  # 重新加载栈顶 sp（虚拟地址）
322: 	addi sp, sp, -PT_SIZE_ON_STACK          # 同样预留顶部 pt_regs 空间
328: 	call soc_early_init                     # 执行 SoC 级早期初始化
329: 	tail start_kernel                       # 尾调用跃入 C 语言内核总入口 start_kernel()！
```
- **首次出现的指令**：
  - **`addi 目标, 源, 立即数`**（Add Immediate）：`目标 = 源 + 立即数`。第 301 行把栈顶 `sp` 向下减去 `PT_SIZE_ON_STACK`（栈是从高地址向低地址生长的，这里预留出顶部寄存器现场区）。
- **步骤串联**：
  1. 第 298 ~ 301 行：用**物理地址**设置 0 号进程（`init_task`）的 `tp` 和初始内核栈 `sp`。
  2. 第 306 行：`mv a0, a1` 把 U-Boot 传来的 DTB 设备树物理地址从 `a1` 挪到第 1 个函数参数 `a0`，调用 `setup_vm(dtb_pa)` 建立早期页表（`trampoline_pg_dir` 与 `early_pg_dir`）。
  3. 第 313 ~ 315 行：把 `early_pg_dir` 传给 `relocate_enable_mmu`，**正式打开 MMU 并切换到虚拟地址空间**！
  4. 第 318 ~ 322 行：安装异常处理函数，并在虚拟地址空间重新用 `la` 加载一次 `tp` 和 `sp`（把它们从物理地址换成虚拟地址）。
  5. 第 328 ~ 329 行：执行芯片级早期初始化 `soc_early_init()`，然后 `tail start_kernel` 正式启动 Linux 内核！

#### 5.5 Spinwait 模式从核等待区（第 331 ~ 359 行）
```asm
337: 	slli a3, a0, LGREG                      # a3 = hartid << 3（相当于 hartid * 8 字节偏移）
338: 	la a1, __cpu_spinwait_stack_pointer     # 取各从核栈指针数组基址
340: 	la a2, __cpu_spinwait_task_pointer      # 取各从核任务指针数组基址
342: 	add a1, a3, a1                          # 算出当前从核在栈指针数组中的元素地址
343: 	add a2, a3, a2                          # 算出当前从核在任务指针数组中的元素地址
349: .Lwait_for_cpu_up:                              # 自旋等待循环标签
351: 	REG_L sp, (a1)                          # 读取主核为本核准备的栈指针 sp
352: 	REG_L tp, (a2)                          # 读取主核为本核准备的任务指针 tp
353: 	beqz sp, .Lwait_for_cpu_up              # 若 sp 仍为 0（主核尚未准备好），继续等待
354: 	beqz tp, .Lwait_for_cpu_up              # 若 tp 仍为 0，继续等待
355: 	fence                                   # 内存屏障：确保主核写入的其他数据对本核可见
357: 	tail .Lsecondary_start_common           # 跳到公共路径去开 MMU 并调用 smp_callin
```
- **首次出现的指令**：
  - **`slli 目标, 源, 位数`**（逻辑左移，Shift Left Logical Immediate）：左移 `LGREG` 位（64 位下为 3，相当于 `hartid * 8`），用来定位数组中属于当前核的格子。
  - **`beqz 寄存器, 标签`**（Branch if Equal to Zero）：如果等于 0 就跳转。只要主核还没把该核的 `sp`/`tp` 填好（仍为 0），从核就在这里循环等待。
  - **`fence`**（内存屏障）：确保读到的 `sp` 和 `tp` 以及主核写的其他初始化数据对当前核完全可见后，再跳入 `.Lsecondary_start_common` 开 MMU 上线。

---

### 第六部分：M-mode 寄存器清零函数 `reset_regs`（第 362 ~ 462 行）

仅在启用 `CONFIG_RISCV_M_MODE`（无 OpenSBI 裸机启动内核）时才会编译这段代码，用来把所有未使用的整数、浮点（`f0` ~ `f31`）和向量（`v0` ~ `v31`）寄存器统一清零，避免旧状态残留。

```asm
363: ENTRY(reset_regs)                                       # M-mode 寄存器清零函数
364: 	li	sp, 0                                   # 将 sp 及下方各通用寄存器（除 ra/a0/a1）清零
...                                                             # 省略 gp, tp, t0~t6, s0~s11, a2~a7 的 li ..., 0
392: 	csrw	CSR_SCRATCH, 0                          # 清零 mscratch 寄存器
394: #ifdef CONFIG_FPU                                       # 若内核启用了浮点支持
395: 	csrr	t0, CSR_MISA                            # 读取硬件 ISA 能力寄存器 misa
396: 	andi	t0, t0, (COMPAT_HWCAP_ISA_F | COMPAT_HWCAP_ISA_D)  # 检查是否支持 F/D 浮点扩展
397: 	beqz	t0, .Lreset_regs_done_fpu               # 不支持则跳过浮点寄存器清零
399: 	li	t1, SR_FS                               # 准备打开 mstatus.FS 浮点单元使能位
400: 	csrs	CSR_STATUS, t1                          # 置位 mstatus.FS（否则写浮点寄存器会异常）
401: 	fmv.s.x	f0, zero                                # 把 0 传入 f0（后续依次清零 f1 ~ f31）
...
433: 	csrw	fcsr, 0                                 # 清零浮点控制与状态寄存器 fcsr
435: .Lreset_regs_done_fpu:
436: #endif
438: #ifdef CONFIG_RISCV_ISA_V                               # 若内核启用了向量扩展（RVV）支持
439: 	csrr	t0, CSR_MISA                            # 读取 misa 寄存器
440: 	li	t1, COMPAT_HWCAP_ISA_V                  # 加载 V（向量扩展）检测掩码
441: 	and	t0, t0, t1                              # 检查硬件是否支持向量扩展
442: 	beqz	t0, .Lreset_regs_done_vector            # 不支持则跳过向量寄存器清零
449: 	li	t1, SR_VS                               # 准备打开 mstatus.VS 向量单元使能位
450: 	csrs	CSR_STATUS, t1                          # 置位 mstatus.VS
451: 	csrs	CSR_VCSR, x0                            # 操作向量控制状态寄存器 vcsr
452: 	vsetvli t1, x0, e8, m8, ta, ma                  # 设置向量分组 LMUL=8（每次操作 8 个寄存器）、最大长度
453: 	vmv.v.i v0, 0                                   # 一次性清零 v0 ~ v7
454: 	vmv.v.i v8, 0                                   # 一次性清零 v8 ~ v15
455: 	vmv.v.i v16, 0                                  # 一次性清零 v16 ~ v23
456: 	vmv.v.i v24, 0                                  # 一次性清零 v24 ~ v31
458: .Lreset_regs_done_vector:
459: #endif
460: 	ret                                             # 返回 _start_kernel
461: END(reset_regs)                                         # 标记 reset_regs 结束
```

#### 首次出现的指令详解
- **`andi 目标, 源, 立即数`**（按位与立即数，AND Immediate）：检查 CPU 的 `misa` 寄存器是否声明支持单/双精度浮点扩展（`F`/`D`）。如果结果为 0（不支持），就跳过浮点寄存器清零，防止触发非法指令异常。
- **`csrs CSR名, 掩码寄存器`**（CSR Set Bits）：把掩码中**为 1 的位置 1**，其余位不变（与 `csrc` 相反）。第 400 行临时打开 `mstatus.FS`、第 450 行临时打开 `mstatus.VS`，因为只有打开这两个开关，CPU 才允许执行后面的浮点和向量清零指令。
- **`fmv.s.x 浮点寄存器, 整数寄存器`**（Float Move Single from Integer）：把整数寄存器 `zero` 里的 0 搬运到浮点寄存器 `f0` ~ `f31`，实现浮点寄存器清零；第 433 行顺带把浮点控制状态寄存器 `fcsr` 也清零。
- **`and 目标, 源1, 源2`**（按位与，寄存器版）：检查 `misa` 的 `V` 位是否支持向量扩展（由于 `COMPAT_HWCAP_ISA_V` 数值较大超出了 `andi` 的 12 位立即数上限，所以先用 `li` 装入 `t1` 再用 `and`）。
- **`vsetvli 目标, 请求长度, 元素位宽, 寄存器分组, 尾部策略, 掩码策略`**：RISC-V 向量扩展（RVV）配置指令。这里 `e8, m8` 表示按每元素 8 位、每次把 **8 个向量寄存器打包成 1 组（LMUL=8）** 来操作，`x0` 作为第二参数表示设为最大可用向量长度 `VLMAX`。
- **`vmv.v.i 向量寄存器, 立即数`**（Vector Move Vector Immediate）：把向量寄存器整组清零。因为前面设置了 `m8`（8 个寄存器一组），所以只需要对 `v0`、`v8`、`v16`、`v24` 执行 4 条指令，就能一次性把全部 32 个向量寄存器（`v0` ~ `v31`）清零！
