# RK3568 EtherCAT 用户态应用 GDB 调试

PC 上的 `gdb-multiarch` 读取 ARM64 可执行文件的调试符号，用于定位源码、打断点和查看变量。RK3568 上的 `gdbserver` 控制实际运行的 `ec-io-test` 进程。进程访问板端的 `/dev/EtherCAT0`，因此板上需要 IgH 主站和匹配的 `libethercat`。板端安装 `gdbserver` 即可。[GDB 远程调试手册](https://www.sourceware.org/gdb/current/onlinedocs/gdb.html/Server.html)

## 经 USB IPv4 直连 gdbserver

PC 的 USB 网卡固定为 `192.168.42.1/24`，板卡的 `usb0` 为 `192.168.42.2/24`。PC 上的 udev 规则 `/etc/udev/rules.d/86-rk3568-usb-ipv4.rules` 会在识别到板卡时设置 PC 端地址。连接前可在 **PC 终端**检查到板卡的路由，应显示 USB 网卡和源地址 `192.168.42.1`。

```bash
ip -4 route get 192.168.42.2 ipproto tcp dport 2345
ping -c 3 192.168.42.2
```

在 **板卡终端**启动 `gdbserver`。看到 `Listening on port 2345` 后保留这个终端。

```bash
gdbserver --once :2345 /usr/local/bin/ec-io-test-debug
```

`:2345` 让 `gdbserver` 通过 TCP 等待 GDB 连接。`--once` 只接受一次调试连接。TCP 监听端口可能从板卡的其他网口访问，因此只在隔离的调试网络中使用 TCP 直连。需要在共享网络上调试时，可以用下一节的 SSH 方式。[gdbserver 的 TCP 和安全说明](https://www.sourceware.org/gdb/current/onlinedocs/gdb.html/Server.html)

在 **PC 的 SDK 根目录**启动 GDB。PC 的 `ec-io-test-debug` 应与板端执行的副本对应。

```bash
gdb-multiarch ./ec-io-test-debug
```

在 **GDB 提示符**输入：

```gdb
set sysroot target:
target remote 192.168.42.2:2345
break main
continue
print argc
```

在 `main()` 停住后，可用 `kill` 结束本次测试，再用 `quit` 退出 GDB。USB IPv4 路由和 ping 已验证。源码断点与变量读取的实测记录见下一节。

## 经 USB SSH 连接 gdbserver

本次验证使用 PC 上的 GDB 12.1 和板上的 `gdbserver` 8.2.1。两端使用同一份 `ec-io-test-debug`，板端文件位于 `/usr/local/bin/ec-io-test-debug`。在 **PC 的 SDK 根目录**启动 GDB。

```bash
gdb-multiarch ./ec-io-test-debug
```

在 GDB 提示符输入以下命令。

```gdb
set sysroot target:
break main
target remote | ./board-ssh.sh "gdbserver - /usr/local/bin/ec-io-test-debug"
continue
list
print argc
```

`set sysroot target:` 让 GDB 从板端查找运行时库。`target remote |` 通过命令的标准输入和输出传输调试协议。`board-ssh.sh` 经 USB 网络建立 SSH 连接，远程运行 `gdbserver -`，其中的 `-` 表示通过标准输入和输出通信。调试流量走现有 SSH 连接，无需开放单独的调试端口。[GDB 目标库说明](https://www.sourceware.org/gdb/current/onlinedocs/gdb.html/Files.html) · [gdbserver 通信方式](https://www.sourceware.org/gdb/current/onlinedocs/gdb.html/Server.html)

2026-12-01 实测停在 `ec-io-test.c:135` 的 `main()`，`print argc` 返回 `1`。在此处执行 `kill`、确认后再执行 `quit`，即可结束这次测试。此时程序还未申请主站，也未启动周期收发。

## 常用 GDB 命令

以下命令在 **PC 的 GDB 提示符**执行。`Ctrl+C` 是终端快捷键，可在程序前台运行时使用。程序暂停后，可以查看当前函数中的变量。

| 命令 | 何时用 |
|---|---|
| `break main` | 每次执行到 `main()` 时暂停。也可用 `break 文件:行号` 在指定源码位置暂停。 |
| `tbreak ec-io-test.c:293` | 设置一次性断点，首次命中后 GDB 自动移除。当前第 293 行调用 `ecrt_master_activate()`。 |
| `info breakpoints` / `delete 1` | 查看断点编号和状态，或删除编号为 1 的断点。 |
| `continue` | 继续执行，直到命中断点、因信号暂停或程序退出。 |
| `Ctrl+C` / `interrupt` | 主动暂停正在运行的程序。普通 `continue` 后前台没有 GDB 提示符，按 `Ctrl+C`。如果用 `continue&` 在后台继续运行，提示符仍可用，此时可以输入 `interrupt`。暂停后可用 `continue` 恢复。 |
| `stop` | 本机 GDB 12.1 的 `help stop` 说明它没有独立的暂停命令。与这个名字相关的是 `hook-stop`，用于程序**已经暂停后**自动执行一组 GDB 命令。主动暂停用上一行的方法。 |
| `next` / `step` | 两者都按源码行单步。`next` 执行完当前行里的函数调用，`step` 可以进入有调试信息的被调函数。 |
| `finish` | 运行到当前函数返回，回到调用者处暂停。 |
| `list` / `backtrace` | 查看当前位置附近的源码，或查看调用栈，了解程序如何走到这里。 |
| `info locals` / `print off_out` | 查看当前栈帧的局部变量，或查看指定变量。PDO 注册完成后可读 `off_out` 和 `off_in`。 |
| `print/x out_val` | 用十六进制显示值，适合核对 PDO 数值或数字输出位图。`out_val` 在周期循环中使用。 |
| `kill` / `quit` | 结束被调试进程，或退出 GDB。本指南的连通性测试可以在 `main()` 处先 `kill`，再 `quit`。 |

## 安装工具和重建调试版

PC 需要支持 ARM64 的 GDB，例如 Ubuntu 的 `gdb-multiarch`。本机的命令已放在 `~/.local/bin`。板端以 root 执行 `apt-get install gdbserver`，然后用 `gdbserver --version` 检查。

源码改动后，在 **PC 的 SDK 根目录**重新编译并上传调试版。`-g` 写入源码行和变量等调试信息，`-Og` 使用适合调试的优化级别。下面使用 SDK 自带的交叉编译器和已构建的 ARM64 IgH 库。

```bash
toolbin="$PWD/sdk/prebuilts/gcc/linux-x86/aarch64/gcc-arm-10.3-2021.07-x86_64-aarch64-none-linux-gnu/bin"
"$toolbin/aarch64-none-linux-gnu-gcc" -g -Og -Wall -Wextra \
    -I"$PWD/ethercat/include" ec-io-test.c -L"$PWD/ethercat/lib/.libs" \
    -lethercat -Wl,-rpath,/usr/local/etherlab/lib -o ec-io-test-debug

./board-ssh.sh 'cat > /tmp/ec-io-test-debug &&
    install -m 0755 /tmp/ec-io-test-debug /usr/local/bin/ec-io-test-debug' < ec-io-test-debug
sha256sum ec-io-test-debug
./board-ssh.sh 'sha256sum /usr/local/bin/ec-io-test-debug'
```

两行 SHA-256 应相同。PC 的 GDB 用本地文件解析调试符号，板上执行上传的副本。调试版使用独立文件名，日常测试仍可运行原来的 `/usr/local/bin/ec-io-test`。

## 调试初始化和观察周期通信

想查看 PDO 注册结果，可在 `main` 断点后执行 `tbreak ec-io-test.c:293`，再执行 `continue`。这是当前源码调用 `ecrt_master_activate()` 的位置，停下时可用 `print off_out` 和 `print off_in` 查看字节偏移。走到这一步前先确认主站空闲、从站在线且设备类型匹配。当前 `digital_io` 对应 `-s counter`，此类参数可放在板端程序名之后，例如 `gdbserver - /usr/local/bin/ec-io-test-debug -s counter -t 3000`。[PDO 注册及激活代码](ec-io-test.c#L260)

周期代码中的断点会暂停报文收发，影响 WC、看门狗和时序。接有执行器时，先确认设备允许暂停收发和改变输出。查抖动或丢帧时，让应用连续运行，再对照程序自身的统计和 `ecdbgm0` 抓包。[实时抓包步骤](IGH_ETHERCAT_USAGE_GUIDE.md#46-用-ecdbgm0-实时抓-ethercat-报文)

## VS Code 接入

PC 上用 VS Code 打开 RK3568 SDK 根目录，并安装 Microsoft C/C++ 扩展。VS Code 通过本机的 `gdb-multiarch` 连接 RK3568 的 `192.168.42.2:2345`。源码和调试符号来自 PC 上的 `ec-io-test-debug`，实际进程由板端 `gdbserver` 启动。

### 工作区配置

以下配置已在本项目调通。目录变量 `${workspaceFolder}` 指 VS Code 打开的 SDK 根目录，`${env:HOME}` 指 PC 用户的主目录。[工作区 launch.json](.vscode/launch.json)

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "RK3568 远程调试 ec-io-test",
      "type": "cppdbg",
      "request": "launch",
      "program": "${workspaceFolder}/ec-io-test-debug",
      "cwd": "${workspaceFolder}",
      "MIMode": "gdb",
      "miDebuggerPath": "${env:HOME}/.local/bin/gdb-multiarch",
      "miDebuggerServerAddress": "192.168.42.2:2345",
      "setupCommands": [
        { "text": "-gdb-set sysroot target:" }
      ],
      "stopAtConnect": true,
      "launchCompleteCommand": "None"
    }
  ]
}
```

`program` 指向 PC 上用于读取调试符号的文件。`miDebuggerServerAddress` 对应终端 GDB 的 `target remote 192.168.42.2:2345`。`setupCommands` 设置从板端读取运行时库。最后两个选项让 VS Code 在连上后保持暂停，等待手动继续。[VS Code 调试配置参考](https://code.visualstudio.com/docs/cpp/launch-json-reference)

### 启动和结束一次调试会话

1. 在板卡终端执行 `gdbserver --once :2345 /usr/local/bin/ec-io-test-debug`，等它显示 `Listening on port 2345`。如果要传入应用参数，将其放在程序路径后面。
2. 在 VS Code 的「运行和调试」中选 `RK3568 远程调试 ec-io-test`。打开 `ec-io-test.c`，在 `main()` 设置断点，然后按 **F5** 连接。
3. 连接后点击**继续**，运行到 `main()` 断点。在「变量」面板可查看 `argc`，也可以使用单步、调用栈和监视变量。

使用当前的 `--once` 命令时，`gdbserver` 只接受一个 GDB 连接。一次会话内可以反复暂停、继续、改断点和单步。结束会话后，若要再按 **F5** 开一个新会话，需要先在板端重新执行启动命令。若想由 PC 一起启动板端 `gdbserver`，可用上面的 USB SSH 终端方式。[gdbserver 会话说明](https://www.sourceware.org/gdb/current/onlinedocs/gdb.html/Server.html)

### 传入应用参数

当前 TCP 调试流程由板端 `gdbserver` 启动应用。把原来传给 `ec-io-test` 的参数放到板端命令的程序路径后面。在**板卡终端**执行以下命令，然后在 PC 的 VS Code 里照常按 **F5**。[原短测试命令](IGH_ETHERCAT_USAGE_GUIDE.md#52-运行一个短测试)

```bash
gdbserver --once :2345 /usr/local/bin/ec-io-test-debug -t 5000 -p 80 -a 2
```

| 参数 | 用途 |
|---|---|
| `-t 5000` | 将周期测试时长设为 5000 毫秒，即 5 秒。 |
| `-p 80` | 请求 Linux `SCHED_FIFO` 实时调度优先级 80。 |
| `-a 2` | 将周期任务绑定到 CPU 2。 |

`launch.json` 中的配置负责连接已经启动的板端进程。要换参数，结束当前会话后，用新参数重新启动板端 `gdbserver`。要检查解析结果，可在打印从站类型的语句处打断点。此时参数解析已经结束，在 VS Code「变量」面板可以看到 `duration_ms = 5000`、`prio = 80`、`cpu = 2`。调度和绑核是否被内核接受，可继续查看终端中的失败警告。[参数解析后的源码位置](ec-io-test.c#L182)
