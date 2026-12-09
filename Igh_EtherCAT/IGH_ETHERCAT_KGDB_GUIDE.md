# RK3568 上用 KGDB 调试 Linux 内核和 IgH EtherCAT

本文以 LubanCat-2 v3 的 Linux 6.1.99 PREEMPT_RT 为例。目标是用 PC 上的 GDB 查看内核调用栈和寄存器，再在 IgH 主站的内核模块内设置源码断点。调试用户态的 `ec-io-test` 可参考 [用户态 GDB 指南](IGH_ETHERCAT_GDB_GUIDE.md)。

## 1. 两条连接分别做什么

| 连接 | 这一套实验中的用途 |
| --- | --- |
| 板卡 UART2 → CH340 → PC `/dev/ttyUSB0` | 在 U-Boot 中选择调试内核，Linux 启动后传送 GDB 远程协议。板端 Linux 设备名为 `ttyFIQ0`，设置为 1500000 baud、8N1、无流控。 |
| 板卡 USB 网卡 → PC SSH | 正常运行时上传文件、检查系统、触发 SysRq，并在内核继续运行后执行 `ethercat master`。 |

`kgdboc` 是内核里的串口 I/O 后端。GDB 在 PC 上读取本地符号，并经串口向板卡内核请求寄存器、内存和断点操作。内核停在 KGDB 时，SSH 和 EtherCAT 周期任务都会暂停。先确认主站处于 `Active: no`，等调试器恢复内核后再使用 SSH。板端无需启动用户态 `gdbserver`。 [Linux KGDB 文档](https://docs.kernel.org/6.1/dev-tools/kgdb.html)

## 2. 单独构建调试版本

先从板卡复制当前内核配置，然后在 PC 的独立目录构建。以下命令在 RK3568 SDK 根目录执行，`board-ssh.sh` 用于连接板卡。

```bash
# 在 PC 的 RK3568 SDK 根目录执行。work 存放本次构建的源码和产物。
sdk_root=$PWD
work=$(mktemp -d /var/tmp/rk3568-kgdb.XXXXXXXX)

# 交叉工具链的前缀，包含末尾的连字符。make 用它找到目标为 ARM64 的 gcc、ld 等工具。
cross=$sdk_root/sdk/prebuilts/gcc/linux-x86/aarch64/gcc-arm-10.3-2021.07-x86_64-aarch64-none-linux-gnu/bin/aarch64-none-linux-gnu-

# 通过 SSH 读取板卡正在运行的内核配置，重定向把它保存到 PC。
./board-ssh.sh 'zcat /proc/config.gz' > "$work/board.config"

# 在工作目录里复制内核源码，跳过 Git 元数据和已有的 vmlinux 构建产物。
mkdir "$work/kernel" "$work/ethercat"
rsync -a --exclude=.git --exclude=vmlinux --exclude=vmlinux.o \
    sdk/kernel-6.1/ "$work/kernel/"
cp "$work/board.config" "$work/kernel/.config"

# 启用 KGDB 和串口后端。DWARF4 提供源码行号和类型，GDB_SCRIPTS 提供调试辅助命令。
# 用固定的 -kgdb 版本后缀区分这次构建，板端也能据此找到对应的模块目录。
cd "$work/kernel"
scripts/config --enable KGDB \
    --enable KGDB_SERIAL_CONSOLE \
    --enable DEBUG_INFO_DWARF4 \
    --enable GDB_SCRIPTS \
    --set-str LOCALVERSION "-rk356x-kgdb" \
    --disable LOCALVERSION_AUTO

# 按配置依赖补齐默认值，再并行构建启动镜像、内核模块和 GDB 辅助脚本。
make ARCH=arm64 CROSS_COMPILE="$cross" olddefconfig
make -j10 ARCH=arm64 CROSS_COMPILE="$cross" Image modules scripts_gdb

# 核对生成的完整版本号，部署后可与板端的 uname -r 对照。
cat include/config/kernel.release
```
在 Bash 中，> 是标准输出重定向操作符（准确地说是“覆盖写入”标准输出，即文件描述符 1）。它的作用是：把左边命令原本打印到屏幕（stdout）的内容，改写进右边指定的文件里；如果目标文件不存在就新建，如果已存在就会先清空原有内容再写入。

覆盖重定向>：输出到文件，若文件已有内容会清空重写。

追加重定向>>：输出到文件，若文件已有内容会接在末尾追加，不会清空原有内容（比如往日志文件写记录时常用）。

2>（标准错误重定向）：只把报错信息（stderr，文件描述符 2）写到文件；写成 1>out.txt 2>err.txt 可以把正常输出和报错分开存，写成 >all.log 2>&1 则把两者合并进同一个文件。

scripts/config 是 Linux 内核源码树自带的配置修改脚本，这段命令的作用是：直接在当前目录的 .config 文件中批量修改内核编译选项，打开 KGDB 串口调试与 GDB 调试信息支持，并自定义内核版本后缀，省去手动进 make menuconfig 翻找菜单的步骤。

make defconfig 的意思是：根据当前架构的默认配置模板（defconfig），生成一份全新的 .config 内核配置文件，如果当前目录已经存在 .config，直接运行 make defconfig 会用默认配置覆盖它。

make olddefconfig 的作用是：基于当前已有的 .config 文件，保留你已经设定过的配置项，只对新增或尚未决定的 Kconfig 选项自动采用默认值补全，并收敛依赖关系。

编译内核的-j10:同时进行10个并发作业。

`Image` 是 U-Boot 启动的 ARM64 镜像。`vmlinux` 是 PC 上 GDB 读取的 ELF，带函数名、类型和源码行号。`Module.symvers` 为外部模块提供导出符号信息。使用同一次构建的内核、IgH 模块和符号，版本号相同仍需确认来自同一次构建。本次调试版本是 `6.1.99-rt36-rk356x-kgdb`。原配置已关闭 KASLR，保留内核与模块的严格读写执行权限。 [Linux 内核与模块 GDB 调试文档](https://docs.kernel.org/6.1/dev-tools/gdb-kernel-debugging.html)

用调试内核的构建目录重新配置 IgH，然后编译模块。板卡使用 Intel 网卡对应的 IgH `ec_igb`，同时保留 `ecdbgm0` 所需的调试接口编译选项。

```bash
# 继续在 PC 执行，沿用上一段的 sdk_root、work 和 cross。
# 复制 IgH 源码，跳过本地文档和旧的编译产物。
rsync -a --exclude=.git --exclude=mydoc --exclude=mycode --exclude=mycap \
    --exclude='*.o' --exclude='*.ko' --exclude='*.mod*' \
    --exclude=Module.symvers --exclude=modules.order \
    "$sdk_root/ethercat/" "$work/ethercat/"
cd "$work/ethercat"

# --prefix 指定板端安装前缀，--with-linux-dir 指向刚编好的调试内核。
# 选用适配 Linux 6.1 的 igb 驱动，启用高精度定时器、命令行工具和抓包接口。
# --build 是编译用的 PC，--host 是产物运行的 ARM64 板卡。
./configure --prefix=/usr/local/etherlab --with-linux-dir="$work/kernel" \
    --enable-igb --with-igb-kernel=6.1 --disable-generic \
    --enable-hrtimer --enable-tool --enable-debug-if \
    --host=aarch64-none-linux-gnu --build=x86_64-linux-gnu \
    CC="${cross}gcc" CXX="${cross}g++" AR="${cross}ar" \
    RANLIB="${cross}ranlib" STRIP="${cross}strip"

# 使用同一个工具链编译 IgH 内核模块。
make -j8 ARCH=arm64 CROSS_COMPILE="$cross" modules
```
ethercat下config参数的解释：
--prefix=/usr/local/etherlab    指定 IgH 用户态工具和库的安装前缀。例如 ethercat 命令安装到 /usr/local/etherlab/bin/ethercat。
--with-linux-dir="$work/kernel" 指向刚编译好的 KGDB 内核构建目录。IgH 模块用这里的内核配置、头文件和构建产物来编译。
--enable-igb                    编译 IgH 为 Intel igb 网卡适配的 ec_igb.ko 驱动。（Intel Gigabit Ethernet 网卡的官方 Linux 内核网络驱动程序（）
--with-igb-kernel=6.1           选用 IgH 源码中适配 Linux 6.1 的 igb 驱动版本。这个参数只选择驱动源码，实际编译所用的内核由 --with-linux-dir 指定。
--disable-generic               跳过 ec_generic.ko，也就是 IgH 通过 Linux 通用网络接口收发 EtherCAT 帧的驱动。
--enable-hrtimer                让 IgH 主站内部线程使用 Linux 高精度定时器进行定时等待。
--enable-tool                   启用用户态 ethercat 命令行工具的构建，例如用它查 master、`pdos` 和 sdos。
--enable-debug-if               编译抓包用的调试网络接口支持，例如 ecdbgm0。
--build=x86_64-linux-gnu        编译发生在 x86-64 Linux PC 上。
--host=aarch64-none-linux-gnu   产物在 ARM64 Linux 板卡上运行。Autoconf 这里的 host 指运行产物的机器。
把调试内核自带的模块安装到暂存目录。板端副本可去除 DWARF，PC 仍需保留原始 `ec_master.ko` 和 `ec_igb.ko`。

```bash
# 在 PC 上暂存板端要用的模块。INSTALL_MOD_STRIP=1 去除暂存副本的调试信息。
release=$(cat "$work/kernel/include/config/kernel.release")
make -C "$work/kernel" ARCH=arm64 CROSS_COMPILE="$cross" \
    INSTALL_MOD_PATH="$work/stage" INSTALL_MOD_STRIP=1 modules_install

# 删除暂存目录中指向 PC 构建树的两个链接，然后创建 IgH 模块的目标目录。
modules="$work/stage/lib/modules/$release"
rm -f "$modules/build" "$modules/source"
mkdir -p "$modules/ethercat/master" "$modules/ethercat/devices/igb"

# -o 指定板端副本的输出路径，原始 .ko 留在 PC 供 GDB 加载符号。
"${cross}strip" --strip-debug -o "$modules/ethercat/master/ec_master.ko" \
    "$work/ethercat/master/ec_master.ko"
"${cross}strip" --strip-debug -o "$modules/ethercat/devices/igb/ec_igb.ko" \
    "$work/ethercat/devices/igb/ec_igb.ko"
```
make modules_install 的作用是：把前面编译出来的内核模块（.ko 文件）及对应的模块依赖/映射元数据，安装到目标目录结构（通常是 /lib/modules/<内核版本>/）中。必须先编译出 .ko 模块（如前面的 make ... modules），再执行 modules_install；否则没有可安装的模块产物。

## 3. 安装和一次性启动

### 3.1 把板卡的原启动文件备份到 PC

备份保存在 **PC** 上。板卡的原镜像、设备树和默认启动配置仍在原处，平时自动启动仍会用到它们。以下命令在 PC 的 RK3568 SDK 根目录执行，使用工作区里的 `board-ssh.sh`。

可以用 `board-ssh.sh` 传镜像。脚本以 SSH 执行板端命令，命令的输出经 SSH 回到 PC 的终端。例如，`./board-ssh.sh 'cat /boot/Image-6.1.99-rt36-rk356x' > ./Image-6.1.99-rt36-rk356x.backup` 会读取板端镜像，由 **PC 的 Bash** 把镜像字节写进当前目录。以下流程改用 `tar` 一次传三个文件，并用板端生成的校验和核对 PC 收到的副本。

```bash
(
    # 在 PC 执行。用独立目录保存备份，方便日后查找。
    set -e
    cd /home/k/SOC_SDK/RK3568
    backup=$(mktemp -d "$PWD/rk3568-boot-backup.XXXXXXXX")

    # 单引号内在板端执行，> 后的归档路径在 PC 上。
    ./board-ssh.sh 'tar -C /boot -cf - Image-6.1.99-rt36-rk356x rk-kernel.dtb extlinux/extlinux.conf' \
        > "$backup/boot-files.tar"
    ./board-ssh.sh 'cd /boot && sha256sum Image-6.1.99-rt36-rk356x rk-kernel.dtb extlinux/extlinux.conf' \
        > "$backup/SHA256SUMS"

    # 在 PC 解包，按板端的校验和检查三个文件。三行都应显示 OK。
    tar -xf "$backup/boot-files.tar" -C "$backup"
    cd "$backup"
    sha256sum -c SHA256SUMS
    printf 'PC 备份目录 %s\n' "$backup"
)
```

### 3.2 把调试镜像和模块从 PC 上传到板卡

第 2 节得到的调试镜像是 `$work/kernel/arch/arm64/boot/Image`，模块已在 PC 的 `$work/stage/lib/modules/$release/` 中暂存。下面先上传到 **板卡** 的 `/var/tmp`，等校验通过后再放到正式路径。PC 上的 `vmlinux` 留给 GDB 使用。

```bash
(
    # 在 PC 执行。换到新终端时，先把 work 设为第 2 节的实际构建目录。
    set -euo pipefail
    cd /home/k/SOC_SDK/RK3568
    release=$(cat "$work/kernel/include/config/kernel.release")
    image="Image-$release"
    package=$(mktemp -d "$work/deploy.XXXXXXXX")

    # 为镜像加上版本号，打包整套对应的模块，再计算校验和。
    install -m 0644 "$work/kernel/arch/arm64/boot/Image" "$package/$image"
    tar -C "$work/stage/lib/modules" -czf "$package/modules.tar.gz" "$release"
    (cd "$package" && sha256sum "$image" modules.tar.gz > SHA256SUMS)

    # 让板卡创建临时目录。PC 上 tar 的输出经 SSH 送进板端 tar 的输入。
    board_stage=$(./board-ssh.sh 'mktemp -d /var/tmp/rk3568-kgdb.XXXXXXXX')
    tar -C "$package" -cf - "$image" modules.tar.gz SHA256SUMS | \
        ./board-ssh.sh "tar -xf - -C '$board_stage'"
    ./board-ssh.sh "cd '$board_stage' && sha256sum -c SHA256SUMS"
    printf '板卡暂存目录 %s\n' "$board_stage"
)
```

上传整包用的是管道。只传单个镜像时，同样可以用输入重定向。PC 上的 `< "$work/kernel/arch/arm64/boot/Image"` 把本地镜像送入 SSH，板端的 `cat > 文件路径` 再把收到的字节写成文件。整套部署仍要上传对应模块。

接下来在 PC 运行 `./board-ssh.sh` 打开板卡的 root 会话。把下面 `stage` 的值替换为上传步骤打印的板卡暂存目录。这里的版本号是本次实测值。

```bash
# 在板卡 root 会话中设置后续两步共用的变量。
stage=/var/tmp/rk3568-kgdb.XXXXXXXX
release=6.1.99-rt36-rk356x-kgdb
image="Image-$release"

(
    set -e
    cd "$stage"
    sha256sum -c SHA256SUMS
    df -h /boot /lib/modules

    # 检查目标路径是否已经有一套调试版本。存在时停下核对。
    test ! -e "/boot/$image"
    test ! -e "/lib/modules/$release"

    # 解包模块，放入板端按内核版本划分的目录，再生成模块依赖索引。
    tar -xzf modules.tar.gz
    mv "$release" /lib/modules/
    depmod "$release"

    # 先复制到 /boot 上的临时文件，再改成启动配置要引用的名字。
    install -m 0644 "$image" "/boot/.$image.new"
    mv "/boot/.$image.new" "/boot/$image"
    sync

    # 两行 SHA-256 应一致。modinfo 应找到这个版本的主站模块。
    sha256sum "$image" "/boot/$image"
    modinfo -k "$release" -F filename ec_master
)
```

### 3.3 用原配置生成一个 KGDB 启动入口

`extlinux.conf` 是 **U-Boot 在 Linux 启动前读取的文本配置**。它描述一组启动文件和传给内核的参数。Linux 启动后，这块板的文件位于 `/boot/extlinux/extlinux.conf`。U-Boot 把 `mmc 0:2` 的启动分区单独打开，因此在 U-Boot 看来，它的路径是 `/extlinux/extlinux.conf`。

| 字段 | 本板上的用途 |
| --- | --- |
| `label` | 启动项的名字。给副本一个带 KGDB 的名字，方便在串口输出里辨认。 |
| `kernel` | 指定要加载的 Linux `Image`。例如 `/Image-6.1.99-rt36-rk356x-kgdb` 从启动分区根目录加载，Linux 里同一文件位于 `/boot/`。 |
| `devicetreedir` | 指定设备树目录。本板沿用 `/`，实测 U-Boot 加载启动分区里的 `rk-kernel.dtb`。 |
| `append` | 传给 Linux 的启动参数。原配置指定了根文件系统、串口控制台和实时系统相关参数。 |

**这次只需把配置副本的 `kernel` 路径指向调试镜像**，并给启动项换个名字。设备树和启动参数沿用原配置，因为还是同一块板、同一个根文件系统和同一个控制台。调试内核对应的模块仍按第 3.2 节另行安装。若换了设备树、根文件系统或控制台，再改相应字段。用独立文件名 `extlinux-kgdb.conf`，可以在串口手动选择调试版本，自动启动仍读取原来的 `extlinux.conf`。 [SDK 的 U-Boot 启动配置说明](../../sdk/u-boot/doc/README.distro)

```bash
(
    # 在板卡 root 会话执行，沿用第 3.2 节的 stage、release 和 image。
    set -e
    test -f "/boot/$image"
    test ! -e /boot/extlinux/extlinux-kgdb.conf

    # 读取原配置，替换 label 和 kernel 两行，把副本写入暂存目录。
    sed -E \
        -e 's/^([[:space:]]*label)[[:space:]].*/\1 RT-6.1.99-rt36-KGDB/' \
        -e "s@^([[:space:]]*kernel)[[:space:]].*@\1 /$image@" \
        /boot/extlinux/extlinux.conf > "$stage/extlinux-kgdb.conf"
    cat "$stage/extlinux-kgdb.conf"

    # 核对镜像路径后，以新的文件名安装配置副本。
    test "$(awk '$1 == "kernel" { print $2 }' "$stage/extlinux-kgdb.conf")" = "/$image"
    install -m 0644 "$stage/extlinux-kgdb.conf" /boot/extlinux/extlinux-kgdb.conf
    sync
)
```

### 3.4 从 U-Boot 手动启动一次

在 PC 打开串口终端再重启板卡。板上 U-Boot 显示 `Hit key to stop autoboot('CTRL+C'): 0`，应在提示出现前开始发送 Ctrl+C，等到 `=>` 就停。输入以下命令。

```text
sysboot mmc 0:2 ext2 ${pxefile_addr_r} /extlinux/extlinux-kgdb.conf
```

板卡启动后用 `uname -r` 核对版本。直接重启并让 U-Boot 自动启动即可回到原版本。也可在 `=>` 手动输入下面的回退命令。两个命令只对当前启动生效。

```text
sysboot mmc 0:2 ext2 ${pxefile_addr_r} /extlinux/extlinux.conf
```

PC 如果在重启后找不到板卡，先用 `ip -br link` 核对 Rockchip USB 网卡的新名字。若接口为 `DOWN`，执行 `sudo ip link set dev <接口名> up`，再连 SSH。若 CH340 在 `lsusb` 可见但 `/dev/ttyUSB0` 消失，按第 7.1 节检查 PC 串口驱动。

## 4. 从 PC 经串口连接内核

先关闭 PC 上占用串口的终端程序，再在 PC 上设置波特率和串口模式。本机的 GDB 12.1 直接执行 `set serial baud 1500000` 会在连接时报告上限为 460800。以下方法已在实际 CH340 上验证，GDB 启动后沿用 `stty` 设置的速率。

```bash
# 在 PC 上设置 CH340 串口为 1500000 baud，8 个数据位、无校验、1 个停止位。
# raw 关闭终端字符处理，另行关闭硬件流控、软件流控和本地回显。
stty -F /dev/ttyUSB0 1500000 raw cs8 -parenb -cstopb -crtscts -ixon -ixoff -echo
```

用板端 root SSH 会话核对版本、配置串口并触发断点。

```bash
# 在板端 root SSH 会话中执行，先确认版本号带有 -kgdb。
uname -r

# 把板端 ttyFIQ0 注册为 KGDB 的串口后端，再检查注册日志。
printf '%s' ttyFIQ0,1500000 > /sys/module/kgdboc/parameters/kgdboc
dmesg | grep -i kgdb

# 触发内核断点。SSH 会等待，切换到 PC 的 GDB 终端继续。
printf g > /proc/sysrq-trigger
```

如果用板卡的 `cat` 账户登录，用第 7.2 节的 `sudo tee` 写法。

最后一条命令触发 Magic SysRq 的 `g`，SSH 窗口会等待内核恢复。在 PC 的另一个终端用同次构建的 `vmlinux` 打开 GDB。

```bash
# 在 PC 的另一个终端执行。若这里没有 work 变量，先把它设为本次构建目录。
# -iex 在打开 vmlinux 前允许 GDB 从该构建目录加载内核辅助脚本。
gdb-multiarch -iex "add-auto-load-safe-path $work/kernel" "$work/kernel/vmlinux"
```

```gdb
target remote /dev/ttyUSB0
bt
info registers pc sp cpsr
detach
```

`bt` 显示当前 CPU 的调用栈，`pc` 是正在执行的指令地址，`sp` 是栈指针。`detach` 恢复内核并断开 GDB。要再次进入 KGDB，可在内核运行时重新触发 SysRq。调试结束、GDB 已分离后，可在板端用 `echo > /sys/module/kgdboc/parameters/kgdboc` 注销串口后端。 [Linux KGDB 串口连接方式](https://docs.kernel.org/6.1/dev-tools/kgdb.html#connecting-with-gdb-to-a-serial-port)

## 5. 在 IgH 内核模块中设置源码断点

以只读命令 `ethercat master -m 0` 为例。它从用户空间经设备文件 ioctl 进入内核的 `ec_ioctl_master()`，能够用空闲主站验证断点。命令路径是 `/usr/local/etherlab/bin/ethercat`。

先在板端以 root 记录模块本次加载的地址。每次重启或重新加载模块，都应重新读取。

```bash
# 在板端 root 会话中执行，把 .text 的输出填到 GDB 的 add-symbol-file 命令中。
cat /sys/module/ec_master/sections/.text

# 逐条读取其他节。若提示某个文件不存在，跳过对应节即可。
cat /sys/module/ec_master/sections/.text.hot
cat /sys/module/ec_master/sections/.text.unlikely
cat /sys/module/ec_master/sections/.rodata
cat /sys/module/ec_master/sections/.data
cat /sys/module/ec_master/sections/.data..read_mostly
cat /sys/module/ec_master/sections/.bss
```

**第一步，在 PC 配置串口。** 先关闭占用 `/dev/ttyUSB0` 的串口终端或调试会话。已连接的 GDB 会话先执行 `detach` 再退出。

```bash
# 在 PC 执行，设置 CH340 为 1500000 baud、8N1、无流控。
stty -F /dev/ttyUSB0 1500000 raw cs8 -parenb -cstopb -crtscts -ixon -ixoff -echo
```

**第二步，在板端触发 SysRq。** 记录完上面的模块地址后，在板端 root SSH 会话执行。触发后内核暂停，SSH 会等待恢复，此时切换到 PC 的另一个终端。

```bash
# 在板端执行，先确认当前版本带 -kgdb。
uname -r

# 注册板端串口后端，再触发 KGDB 断点。
printf '%s' 'ttyFIQ0,1500000' > /sys/module/kgdboc/parameters/kgdboc
printf 'g' > /proc/sysrq-trigger
```

**第三步，在 PC 启动 GDB 并接入板卡。** 加载与板端内核来自同一次构建的 `vmlinux`。

```bash
# 在 PC 的另一个终端执行。如果重新构建过，把 work 改为对应目录。
work=/var/tmp/rk3568-kgdb.xZUuwg
gdb-multiarch -iex "add-auto-load-safe-path $work/kernel" "$work/kernel/vmlinux"
```

```gdb
show architecture
target remote /dev/ttyUSB0
```

`show architecture` 应显示 `aarch64`。接入后保持 GDB 连接，继续加载模块符号。用实际路径与地址执行 `add-symbol-file`，第一个地址取板端 `.text`，其余存在的节用 `-s 节名 地址` 追加。GNU/Linux 的 GDB 辅助脚本也支持 `lx-symbols` 自动加载模块符号。 [Linux GDB 模块符号文档](https://docs.kernel.org/6.1/dev-tools/gdb-kernel-debugging.html)

```text
add-symbol-file /实际构建目录/ethercat/master/ec_master.ko 0x本次_text地址
tbreak *ec_ioctl_master
continue
```
`add-symbol-file`读取宿主机上带调试信息的 ELF 文件（如未 strip 的 ec_master.ko），并把它的各个节区手动映射到目标板内存中的实际运行地址上.————.ko 没有固定运行地址：vmlinux 在链接时地址基本就确定了，而 .ko 是可重定位目标文件（ET_REL）。
`tbreak` 只停一次，`*` 指定函数入口的单个指令地址。本次使用 `tbreak ec_ioctl_master` 时，GDB 从 DWARF 解析出了两个断点位置，测试在读取寄存器时出现过远程包截断。显式指定入口后，经串口转发和直接串口连接均命中。

`continue` 后，在另一个 PC 终端执行 `./board-ssh.sh '/usr/local/etherlab/bin/ethercat master -m 0'`。GDB 应在 [master/ioctl.c](../master/ioctl.c) 中停下，查询会暂时等待。检查源码和参数后分离 GDB，查询随即继续。

```gdb
bt 9
info args
list
detach
```

## 6. 用 VS Code 调试内核

在 PC 上用 VS Code 打开 RK3568 工作区并启用 Microsoft C/C++ 扩展。扩展启动 PC 上的 `gdb-multiarch`，通过 `/dev/ttyUSB0` 连接板卡内核的 KGDB。SSH 会话负责配置板端和触发 SysRq，板端无需启动 `gdbserver`。 [VS Code C/C++ 调试配置](https://code.visualstudio.com/docs/cpp/launch-json-reference)

### 6.1 启动配置

把下面这一项加入 RK3568 工作区 `.vscode/launch.json` 的 `configurations` 数组。本机已配置 **RK3568 内核 KGDB**。重新构建后，把两处 `vmlinux` 路径换成和板端正在运行的内核对应的文件。

```json
{
  "name": "RK3568 内核 KGDB",
  "type": "cppdbg",
  "request": "launch",
  "program": "/var/tmp/rk3568-kgdb.xZUuwg/kernel/vmlinux",
  "cwd": "${workspaceFolder}",
  "MIMode": "gdb",
  "miDebuggerPath": "/home/k/.local/bin/gdb-multiarch",
  "targetArchitecture": "arm64",
  "miDebuggerArgs": "-nx",
  "stopAtConnect": true,
  "customLaunchSetupCommands": [
    { "text": "-file-exec-and-symbols /var/tmp/rk3568-kgdb.xZUuwg/kernel/vmlinux" },
    { "text": "-target-select remote /dev/ttyUSB0" }
  ],
  "launchCompleteCommand": "None"
}
```

`targetArchitecture` 告诉 VS Code 调试适配器目标是 ARM64。第一条自定义命令让 GDB 先读 `vmlinux`，第二条再连接串口。`stopAtConnect` 和 `launchCompleteCommand` 用于让目标在连接后保持暂停，便于查看首次断点。

### 6.2 连接顺序

1. 如果终端 GDB 还连着，先执行 `detach`，再退出。关闭其它占用 `/dev/ttyUSB0` 的串口终端，然后在 PC 执行第 4 节的 `stty` 命令。
2. 板卡启动调试内核后，通过 SSH 配置 `kgdboc`，再触发 SysRq `g`。若内核已经停在 KGDB，可以直接接入。需要调 IgH 模块时，在暂停内核前先按第 5 节记录模块地址。
3. 在 VS Code 的 **运行和调试** 中选择 **RK3568 内核 KGDB**，按 **F5**。调试器连上后，从左侧的 **调用堆栈** 查看当前位置。

### 6.3 从第一次停住的位置读代码

最上面的 `arch_kgdb_breakpoint()` 是 ARM64 的断点入口。`brk` 指令触发 CPU 的断点异常，内核随后进入 KGDB。向下看两个调用帧，可以找到 `kgdb_breakpoint()` 和 `sysrq_handle_dbg()`。点开后者，就能看到向 `/proc/sysrq-trigger` 写入的 `g` 如何触发断点。 [ARM64 断点指令](../../sdk/kernel-6.1/arch/arm64/include/asm/kgdb.h) · [SysRq 处理代码](../../sdk/kernel-6.1/kernel/debug/debug_core.c)

### 6.4 在 VS Code 手动加载并调试 `ec_master.ko`

沿用 **RK3568 内核 KGDB** 配置。它先加载 `vmlinux`，其中包含内核本体的符号。调试 `ec_master.ko` 时，还要让 GDB 读取 **PC 上同次构建、保留调试信息的模块文件**，并告诉它板卡这次把模块加载到了哪里。

**第一步，在暂停内核前，从板端记录模块地址。** 在 RK3568 工作区运行 `./board-ssh.sh`，进入板端 root 会话。确认版本带 `-kgdb`，且主站显示 `Active: no`。如果板卡已经停在 KGDB、这次的地址还没记下，先在 VS Code 调试控制台执行 `-exec detach`，恢复内核后再读地址。

```bash
# 在板端 root 会话执行，查看内核版本和主站状态。
uname -r
/usr/local/etherlab/bin/ethercat master -m 0

# 每条 cat 的输出是对应节的当前加载地址。记下输出及其节名。
cat /sys/module/ec_master/sections/.text
cat /sys/module/ec_master/sections/.text.unlikely
cat /sys/module/ec_master/sections/.rodata
cat /sys/module/ec_master/sections/.data
cat /sys/module/ec_master/sections/.bss
```

`.text` 是主要代码节。如果它不存在，先用 `lsmod | grep '^ec_master '` 确认模块已加载。其他节如果不存在，后面的 GDB 命令可以省掉对应的 `-s` 参数。板卡重启或模块重载后，要重新读取地址。

**第二步，在 VS Code 接入 KGDB。** 释放 PC 串口后，分别执行以下命令。

```bash
# 在 PC 终端执行，设置 CH340 的串口参数。
stty -F /dev/ttyUSB0 1500000 raw cs8 -parenb -cstopb -crtscts -ixon -ixoff -echo
```

```bash
# 在第一步的板端 root 会话执行。触发 SysRq 后，SSH 会等到内核恢复。
printf '%s' 'ttyFIQ0,1500000' > /sys/module/kgdboc/parameters/kgdboc
printf 'g' > /proc/sysrq-trigger
```

在 VS Code 选择 **RK3568 内核 KGDB** 并按 **F5**。连上后应先停在 `arch_kgdb_breakpoint()`。保持暂停，打开 VS Code 底部的 **调试控制台**。

**第三步，在调试控制台加载模块符号并下断点。** 将下面的 `TEXT_ADDR` 等占位符逐个换成第一步记录的十六进制地址，保留地址的 `0x` 前缀。`add-symbol-file` 是一整行。若你重新构建过模块，也要替换命令中的 PC 文件路径。调试控制台的 `-exec` 前缀会把后面的命令交给 GDB。 [VS Code 调试控制台说明](https://code.visualstudio.com/docs/cpp/cpp-debug#_gdb-lldb-and-lldbmi-commands-gdb-lldb)

```text
-exec set confirm off
-exec add-symbol-file /var/tmp/rk3568-kgdb.xZUuwg/ethercat/master/ec_master.ko TEXT_ADDR -s .text.unlikely TEXT_UNLIKELY_ADDR -s .rodata RODATA_ADDR -s .data DATA_ADDR -s .bss BSS_ADDR
-exec info address ec_ioctl_master
-exec tbreak *ec_ioctl_master
```

`set confirm off` 省去加载符号时的交互确认。`info address` 应能查到 `ec_ioctl_master`，`tbreak` 应显示已设定一个临时断点。这里的 `*` 指定函数入口地址，断点命中一次后自动删除。

**第四步，继续运行，再从原 SSH 会话触发查询。** 在 VS Code 按 **F5** 后，内核从 SysRq 断点继续运行，第二步的 `printf 'g' > /proc/sysrq-trigger` 随即返回。等原 SSH 窗口重新出现板卡的 Shell 提示符，就在同一个窗口执行：

```bash
# 在已经连到板卡的 SSH 会话中执行。
/usr/local/etherlab/bin/ethercat master -m 0
```

如果第二步是通过 `./board-ssh.sh '…'` 执行的一次性命令，SSH 会在命令完成后退出。回到同一个 PC 终端，再运行：

```bash
# 在 PC 的 RK3568 工作区执行，触发主站 0 的只读查询。
./board-ssh.sh '/usr/local/etherlab/bin/ethercat master -m 0'
```

两次暂停各有用途：

1. **SysRq 断点**由写入 `g` 触发，停在 `arch_kgdb_breakpoint()`。这时 VS Code 可以接入，加载 `ec_master.ko` 的符号并设置模块断点。
2. **模块断点**由这次主站查询触发。`ethercat master -m 0` 通过 `ioctl()` 请求主站状态，执行到 `master/ioctl.c` 的 `ec_ioctl_master()` 时再次停住。此时 VS Code 的调用堆栈会指向该函数。查询要等内核继续运行后才会打印结果。

**第五步，查看变量并恢复板卡。** 在调用堆栈里选中 `ec_ioctl_master()`，在调试控制台执行：

```text
-exec info args
-exec print master->active
-exec print master->slave_count
```

`master` 指向内核的主站对象，`arg` 是用户态接收查询结果的缓冲区地址。断点刚命中时，可以读 `master` 的字段。局部变量 `io` 还没填好，往下读源码可以看到它如何接收主站的数据并复制给用户态。看完后，在调试控制台执行 `-exec detach`，待查询正常返回再结束会话。 [IgH 主站查询源码](../master/ioctl.c)

终端 GDB 和 VS Code 已分别实测命中该模块断点。

## 7. 实际遇到的问题

### 7.1 CH340 能识别，但 `/dev/ttyUSB0` 消失

- **现象**　`lsusb -d 1a86:7523` 能看到 CH340，内核日志却显示 `ch341-uart converter now disconnected`。这会发生在终端和 GDB 均已退出时。
- **原因**　BRLTTY 是盲文显示器的辅助服务。原 udev 规则只按 USB ID 匹配，CH340 与一款盲文显示器共用 `1a86:7523`，导致 BRLTTY 误认转接器并中断了 `ch341` 驱动。 [Ubuntu 问题记录](https://lists.ubuntu.com/archives/foundations-bugs/2022-September/482254.html)
- **解决**　本机在 `/etc/udev/rules.d/85-brltty.rules` 添加本地例外，让 BRLTTY 跳过同时满足 `1a86:7523` 和产品名 `USB Serial` 的设备。重新加载规则并恢复驱动绑定后，确认 `/dev/ttyUSB0` 已出现。若设备存在但当前账号打不开，再单独核对串口权限。本次给 `k` 的临时读写权限会随设备拔出失效，udev 例外仍会生效。

### 7.2 板端 `sudo printf ... > ...` 仍报 `Permission denied`

- **现象**　用板端 `cat` 账户登录，执行 `sudo printf ... > /sys/module/kgdboc/parameters/kgdboc` 时，Bash 报权限不足。
- **原因**　`sudo` 只提升 `printf` 的权限。执行重定向、打开目标文件的是当前 Bash，仍使用 `cat` 账户的权限。
- **解决**　用管道把值交给以 root 身份运行的 `tee`。写入 `/proc/sysrq-trigger` 时也用同样的方式。

```bash
# 在板卡的 cat 账户中执行，先配置串口后端。
printf '%s' 'ttyFIQ0,1500000' | sudo tee /sys/module/kgdboc/parameters/kgdboc

# PC 已准备接入时再触发。SSH 会等待内核恢复。
printf 'g' | sudo tee /proc/sysrq-trigger
```

### 7.3 GDB 报串口速率超过 460800

- **现象**　GDB 接受 `set serial baud 1500000`，实际连接时才报 `Invalid baud rate 1500000. Maximum value is 460800.`。
- **原因**　这里碰到的是本机 GDB 12.1 设置串口速率的限制。CH340 和板端 UART 已实测能在 1500000 baud 下通信。
- **解决**　在 PC 用第 4 节的 `stty` 命令先配置 1500000 baud，再让 GDB 直接打开串口。终端和 VS Code 共用这个步骤。

### 7.4 GDB 报寄存器包过长，预期 312 字节却收到 788 字节

- **现象**　`target remote /dev/ttyUSB0` 返回 `No executable has been specified`，随后报 `Remote 'g' packet reply is too long (expected 312 bytes, got 788 bytes)`。
- **原因**　串口已收到 KGDB 返回的寄存器数据。GDB 没有加载 `vmlinux`，用 PC 的默认架构解释 ARM64 寄存器包，长度因此对不上。
- **解决**　先用 `gdb-multiarch` 打开同次构建的 `vmlinux`，或者在 GDB 内用 `file` 加载。执行 `show architecture`，看到 `aarch64` 后再连接串口。若板卡仍停在 KGDB，直接重连即可。

### 7.5 VS Code 启动报 `Parameter 'arch'`

- **现象**　终端 GDB 可以接入，VS Code 却报 `Specified argument was out of the range of valid values. (Parameter 'arch')`。
- **原因**　VS Code 的 MIEngine 在使用 `customLaunchSetupCommands` 时，直接用启动配置里的目标架构初始化。之前缺少架构字段，报错发生在串口连接命令之前。 [Microsoft MIEngine 源码](https://github.com/microsoft/MIEngine/blob/c20bb60b9d3eaa8e43e4e2403ebf84a4efac3128/src/MIDebugEngine/Engine.Impl/DebuggedProcess.cs#L689)
- **解决**　在 VS Code 的内核调试项中加上 `"targetArchitecture": "arm64"`。这里用 VS Code 识别的 `arm64`，GDB 中 `show architecture` 显示的仍是 `aarch64`。本机调试适配器已复现原错误，补上字段后通过了架构初始化，之后也在板卡上通过 VS Code 成功接入。

### 7.6 IgH 函数断点解析成两个位置，随后出现寄存器包截断

- **现象**　执行 `tbreak ec_ioctl_master` 后 GDB 显示 `2 locations`，一次测试中继续运行后又出现 `Truncated register 59 in remote 'g' packet`。
- **分析**　已确认按函数名设置时匹配了两个断点位置。此次测试没有单独确定寄存器包截断的根因。
- **解决**　用 `tbreak *ec_ioctl_master` 指定单个函数入口地址。经串口转发和直接串口连接均实测命中，详见第 5 节。

## 8. 实机验收

2026-12-02 在 LubanCat-2 v3 上验证。调试内核从独立的 `extlinux-kgdb.conf` 启动，`ec_master` 和 `ec_igb` 随 EtherCAT 服务加载。主站空闲、从站数为 0、网口为 `Link: DOWN`。

1. 写入 `/proc/sysrq-trigger` 后，GDB 停在 `arch_kgdb_breakpoint()`，能读取 `pc`、`sp`、`cpsr`，并看到 `sysrq_handle_dbg()`。
2. 执行 `ethercat master -m 0` 后，GDB 停在 `master/ioctl.c:127` 的 `ec_ioctl_master()`，`info args` 显示了 `master` 和 `arg`。栈中可以依次找到 `ec_ioctl_nrt()`、`ec_ioctl_both()`、`ec_ioctl()`、`eccdev_ioctl()` 和 Linux 的 `vfs_ioctl()`。
3. `detach` 后，等待中的查询输出 `Master0` 和 `Active: no`，SSH 可以再次执行命令。完整栈在越过 ARM64 系统调用入口后出现了展开警告，上述 ioctl 调用链和参数已直接读到。
4. 验收结束后让 U-Boot 自动启动，板卡回到原内核 `6.1.99-rt36-rk356x`，主站恢复空闲。原启动镜像、设备树和 `extlinux.conf` 的 SHA-256 均与备份一致。调试镜像及独立启动配置已留在板上，可按第 3 节再次选择。
5. 随后手动启动调试内核，终端 GDB 与 VS Code 均成功接入 KGDB，并分别命中 `ec_ioctl_master()` 模块断点。下面的日志记录的是终端 GDB 测试。

本次构建和测试记录位于 PC 的 `/var/tmp/rk3568-kgdb.xZUuwg`。其中 `kernel/vmlinux` 是内核符号文件，`ethercat/master/ec_master.ko` 是主站模块符号文件，`kgdb-direct-exact.log` 记录直接串口测试。
