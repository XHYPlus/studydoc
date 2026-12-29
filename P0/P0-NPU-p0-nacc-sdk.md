# P0 NPU 开发补充记录：p0-nacc-sdk 中的 TFLM

2026-12-29 · 本文仅记录新增 [p0-nacc-sdk](/home/k/SOC_SDK/Linux_P0/p0-nacc-sdk) 后的发现。检查范围包括源代码、构建配置、预编译文件和随包日志。本次未重新编译或上板测试。

**这份 SDK 已经提供裸机推理框架、NPU 算子适配源码和完整模型示例。** 要让当前 Cluster1 上的 64 位 Linux 运行这些模型，可以沿用现有模型解析、内存规划和算子调度逻辑。移植的重点是重编译推理框架，并让算子通过 Linux 驱动访问 NPU。

## 1. 从哪里开始读源码

下文的 NACC 是 P0 SDK 对神经网络加速模块的称呼。TFLM 是 TensorFlow Lite for Microcontrollers 的简称，负责读取模型并按顺序执行各层计算。每一类计算称为一个“算子”，例如卷积或池化。

| 目录或文件 | 在推理中的作用 |
|---|---|
| [tensorflow/lite/micro](/home/k/SOC_SDK/Linux_P0/p0-nacc-sdk/Components/tflm/tensorflow/lite/micro) | TFLM 解释器、算子实现、内存分配和复用 |
| [kernels/nmsis_nn](/home/k/SOC_SDK/Linux_P0/p0-nacc-sdk/Components/tflm/tensorflow/lite/micro/kernels/nmsis_nn) | 将 TFLM 算子接到芯来的 NMSIS-NN 神经网络函数接口 |
| [libnacc](/home/k/SOC_SDK/Linux_P0/p0-nacc-sdk/Components/tflm/libnacc) | 为部分 NMSIS-NN 函数提供 NACC 硬件实现 |
| [examples](/home/k/SOC_SDK/Linux_P0/p0-nacc-sdk/Components/tflm/examples) | MobileNetV2、ResNet50V2、YOLOFace-50K 和 YOLOv8n 示例 |
| [build.mk](/home/k/SOC_SDK/Linux_P0/p0-nacc-sdk/Components/tflm/build.mk) | TFLM 源文件目录、第三方依赖与编译选项 |

## 2. 跟踪一次 YOLOv8n 卷积

[预训练模型目录](/home/k/SOC_SDK/Linux_P0/p0-nacc-sdk/Components/tflm/examples/yolov8n/pretrained_models) 提供输入尺寸为 192、256、320 和 416 的四份人员检测模型。示例把 256 版本的模型数据编入程序。

1. [yolov8n_test.cc](/home/k/SOC_SDK/Linux_P0/p0-nacc-sdk/Components/tflm/examples/yolov8n/src/yolov8n_test.cc#L47) 调用 `GetModel()` 读取模型，注册算子，再通过 `AllocateTensors()` 安排工作内存。`Invoke()` 开始执行模型。
2. 执行到 INT8 卷积时，[conv.cc](/home/k/SOC_SDK/Linux_P0/p0-nacc-sdk/Components/tflm/tensorflow/lite/micro/kernels/nmsis_nn/conv.cc#L244) 调用 `riscv_convolve_wrapper_s8()`。INT8 表示用 8 位有符号整数表达量化后的数据。
3. 开启硬件卷积选项后，[卷积适配函数](/home/k/SOC_SDK/Linux_P0/p0-nacc-sdk/Components/tflm/libnacc/riscv_convolve_wrapper_s8.c#L70) 设置输入、权重、偏置、量化参数和输出地址，调用 `NACC_Init()` 和 `NACC_FcnStart()`。
4. NACC 完成计算后，[中断处理函数](/home/k/SOC_SDK/Linux_P0/p0-nacc-sdk/Components/tflm/examples/yolov8n/src/yolov8n_test.cc#L205) 设置完成标志。等待中的卷积函数返回，TFLM 继续执行后续算子。

### 哪些算子走硬件

[YOLOv8n Makefile](/home/k/SOC_SDK/Linux_P0/p0-nacc-sdk/Components/tflm/examples/yolov8n/src/Makefile) 默认设置 `USE_NMSIS=0`，开启 `USE_NACC`。具体哪些函数使用硬件，由编译时的宏决定。

| libnacc 源文件 | 算子 | 硬件开关 | YOLOv8n 默认配置 |
|---|---|---|---|
| `riscv_convolve_wrapper_s8.c` | 普通卷积 | `NACC_CONV_ALT` | 开 |
| `riscv_depthwise_conv_wrapper_s8.c` | 深度卷积 | `NACC_DEPTH_CONV_ALT` | 开 |
| `riscv_max_pool_s8.c` | 最大池化 | `NACC_NAXPOOL_ALT` | 开 |
| `riscv_avgpool_s8.c` | 平均池化 | `NACC_AVGPOOL_ALT` | 开 |
| `riscv_fully_connected_s8.c` | 全连接 | `NACC_FULLYCONNECT_ALT` | 未开 |

`NACC_NAXPOOL_ALT` 是源码中的实际拼写。各示例配置不同，例如 [MobileNetV2 Makefile](/home/k/SOC_SDK/Linux_P0/p0-nacc-sdk/Components/tflm/examples/mobilenetv2/src/Makefile) 注释掉了普通卷积加速开关。启用开关只说明编译时选用了相应实现，模型是否调用它取决于实际包含的算子。也不能据此假定不支持的参数会自动回退到 CPU。

## 3. 随包文件能证明什么

- **已集成硬件代码。** `yolov8n.elf` 的符号表包含 `riscv_convolve_wrapper_s8`、`NACC_FcnStart` 和 `NACC0_IRQHandler`。同目录的 [log.log](/home/k/SOC_SDK/Linux_P0/p0-nacc-sdk/Components/tflm/examples/yolov8n/src/log.log) 记录的是 QEMU 运行 `yolov8n_coco-person.elf`，无法证明开发板上的 NPU 已完成推理。
- **示例使用较大的工作区。** `yolov8n.elf` 中，模型位于 `0x40030588`，约 2.96 MiB。工作区 Tensor Arena 位于 `0x4032EF4C`，大小为 4 MiB，用来存放推理期间的中间数据。这是该裸机程序的链接布局。Linux 不能照搬这两个地址，NACC 对 DDR 的可访问范围仍需实测。
- **可从已有模型开始。** [nuclei-ai-models 中文说明](/home/k/SOC_SDK/Linux_P0/p0-nacc-sdk/nuclei-ai-models/README_zh.md) 说明该模型库接收已量化的 INT8/INT16 TFLite 模型，训练和量化由用户完成。上表中的 NACC 适配函数针对 INT8，不能由模型库支持 INT16 推断硬件也支持 INT16。

## 4. 移植到当前 Linux 要改什么

| 裸机示例中的做法 | Linux 移植要点 |
|---|---|
| YOLOv8n 默认目标是 `p0_core0 / n300fd`。两份 N300 推理静态库均为 ELF32 | 当前 Linux 为 RV64。用 Linux 交叉工具链重编 TFLM 和适配层，核对 NMSIS-NN 依赖。示例的 `REBUILD_TFLM=1` 可用于查找源码构建路径 |
| 卷积函数把指针直接写入 `addrL` | Linux 应用拿到的是虚拟地址。由驱动管理设备能访问的 DMA 缓冲区，正确设置地址高低位。首版可以复制输入和输出，先验证结果 |
| 每次卷积关停、刷新再开启 CPU 数据缓存 | 使用 Linux DMA 接口保证 CPU 和 NACC 读取到一致的数据，避免应用直接操作整个 CPU 缓存 |
| 使用 ECLIC 裸机中断和全局标志循环等待 | 驱动负责时钟、复位、中断、任务互斥和超时处理。应用提交任务后可睡眠等待 |
| 算子直接操作 NACC 寄存器 | 保留 TFLM 调用的函数接口，将底层访问改为向驱动提交任务。可设计 `/dev/nacc0` 与 `ioctl`，这是建议接口，当前尚未实现 |

另有 [NX900FD 预编译库目录](/home/k/SOC_SDK/Linux_P0/p0-nacc-sdk/nuclei-ai-models/common/prebuild_libtflite)。其中 `libtensorflow-microlite_nx900fd.a` 为 ELF64，但仅凭位宽无法确定它符合 Linux 的二进制接口要求或包含 NACC 加速实现。

## 5. 建议的验证顺序

1. 选定同一份模型和固定输入，在 Linux 上运行 CPU 版本，保存原始输出作为对照。若验证 N300 裸机示例，先核实装载方式，保护现有 NOR 引导程序。
2. 先接入一个 INT8 卷积。记录硬件任务提交次数、完成状态和输出，逐元素对照 CPU 结果，排查地址、缓存及量化舍入差异。
3. 逐项接入其余算子，最后运行完整模型。分别记录端到端耗时、NACC 实际执行次数和内存占用，确认加速是否有效。

以上是后续验证计划。本次仅整理 SDK 检查结果，未修改开发板、启动文件或 SDK。
