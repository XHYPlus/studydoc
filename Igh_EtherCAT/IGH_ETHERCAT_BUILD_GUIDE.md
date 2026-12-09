# IgH EtherCAT：从源码到板端跑起来（完整记录）

> 目标读者：想搞清"`ec_master.ko` / `ec_igb.ko` 到底是什么、怎么来的、怎么进板子、怎么起"的人。
> 本文所有数字/输出都是**本机实测**（2026-11-05，LubanCat-2 v3 + RK3568 + 6.1.99-rt36-rk356x）。
> 相关文档：编译/部署全流程见 `RT_LATENCY_HANDBOOK.md` §3.2、§9.5.1、§11；搭建过程原始记录见 `SDK_NOTES.md` §7.11、§7.16。

---

## 0. 一分钟版

```
IgH 源码(1.6.13)  --configure/make-->  ec_master.ko + ec_igb.ko
                                           |
                    推送到板子 /lib/modules/6.1.99-rt36-rk356x/ethercat/{master,devices/igb}/
                                           |
                                     depmod（写 modules.dep）
                                           |
                 ethercatctl start → modprobe ec_master main_devices=... → modprobe ec_igb
                                           |
                    /dev/EtherCAT0（字符设备）  ←→  ethercat 命令行工具
                                           |
                     ec_igb 抓住 I210（mini-PCIe，8086:157b）→ 网线上的 EtherCAT 从站
```

| 项目 | 值（实测） |
|---|---|
| 源码 | `git clone -b stable-1.6 https://gitlab.com/etherlab.org/ethercat.git`，**1.6.13**，commit `6363afe`（2026-10-14） |
| 源码位置 | `/home/k/RK3568/ethercat` |
| 编译方式 | 交叉编译，工具链 `aarch64-none-linux-gnu-gcc` 10.3（SDK 自带） |
| 内核模块 | `master/ec_master.ko`（526 600 B）、`devices/igb/ec_igb.ko`（372 280 B）、`examples/mini/ec_mini.ko`（16 928 B） |
| vermagic | `6.1.99-rt36-rk356x SMP preempt_rt mod_unload aarch64`（三个都一样） |
| 用户态工具 | `tool/ethercat`，**全静态** aarch64，1 959 120 B |
| 板端安装位置 | `/lib/modules/6.1.99-rt36-rk356x/ethercat/{master,devices,examples}/` |
| 启动入口 | `/usr/local/etherlab/sbin/ethercatctl` ← `ethercat.service` |
| 设备节点 | `/dev/EtherCAT0`（`crw------- root root 511, 0`） |

---

## 1. 这两个 `.ko` 到底是什么

**它们都是内核模块**（`lsmod` 里能看到、`modinfo` 能读、vermagic 必须和内核完全一致）。
但一个是"主站核心"，一个是"网卡驱动"，职责完全不同：

| 模块 | 源码位置 | 是什么 | 依赖 |
|---|---|---|---|
| `ec_master.ko` | `master/`（`module.c`、`fsm_*.c`、`datagram.c`、`domain.c`、`fmmu_config.c`…） | EtherCAT **主站协议栈**：FMMU/SyncManager/过程数据（PDO）/邮箱（CoE、FoE、EOE）/分布式时钟（DC）/状态机（INIT→PREOP→SAFEOP→OP）。对外导出字符设备 `/dev/EtherCAT0`，供用户态 `ethercat` 工具 ioctl 使用 | 无（`depends:` 为空） |
| `ec_igb.ko` | `devices/igb/` | EtherCAT **专用的网卡驱动**：把 Intel 官方 `igb` 驱动按内核版本做快照并改造，加上 `ecdev_offer()`/`ecdev_receive()` 这层钩子，让报文**绕开内核网络栈**直接交给 `ec_master` | `ec_master` |

关键点：**EtherCAT 不能用普通网卡驱动**。普通 `igb` 收到帧会交给内核网络栈（协议栈、防火墙、网桥都会插一脚），
EtherCAT 要求"网卡 = 主站的一部分"：独占 MAC、自己组帧、自己收帧、亚毫秒级轮询。
所以 IgH 提供两类驱动方案：

| 方案 | 模块 | 是否推荐 | 说明 |
|---|---|---|---|
| **native（原生驱动）** | `ec_igb`（还有 `ec_8139too`、`ec_e1000e`…） | ✅ 本项目用的 | 改造真实网卡驱动，性能最好，但要按内核版本打补丁 |
| generic（通用驱动） | `ec_generic` | ❌ configure 里 `--disable-generic` | 走 `AF_PACKET` 抓原始帧，兼容性最好、抖动差 |

`ec_igb.ko` 里的 `igb_main-6.1-ethercat.c` 就是内核 6.1 版 Intel igb 源码的副本，
`devices/igb/` 目录里同时躺着 3.18 / 4.4 / 4.19 / 5.10 / 5.14 / 5.15 / 6.1 / 6.4 / 6.8 / 6.12
十个版本的快照（`*-orig.c` 是原始文件、`*-ethercat.c` 是改造后的），configure 时用
`--with-igb-kernel=6.1` 选哪个。里面的 `pci_tbl` 含 `E1000_DEV_ID_I210_COPPER`(0x1533)、
FIBER/SERDES/SGMII，也就是 **I210 全系**都能驱动。

用户态那一侧是另一个东西（不是 .ko）：`ethercat` 命令（`tool/`）通过 `open("/dev/EtherCAT0")` +
ioctl 访问主站，`ethercat master` / `ethercat slaves` / `ethercat pdos` 都是它。

---

## 2. 源码从哪来、长什么样

```bash
git clone --depth 1 -b stable-1.6 https://gitlab.com/etherlab.org/ethercat.git /home/k/RK3568/ethercat
```

| 目录 | 作用 |
|---|---|
| `master/` | 主站内核模块源码（`ec_master.ko`） |
| `devices/igb/`、`devices/generic/`、`devices/e1000e/`… | 各类网卡的 native 驱动（`ec_igb.ko` 等） |
| `tool/` | 用户态命令行 `ethercat`（自包含 C++，不链 `libethercat.so`） |
| `examples/mini/` | 最小应用示例（`ec_mini.ko`，配合 `/dev/EtherCAT0` 演示周期性收发） |
| `script/` | udev 规则、init 脚本等 |
| `include/ecdev.h` | **native 驱动和主站之间的接口契约**（`ecdev_offer/receive/...`） |
| `Kbuild.in`、`master/Kbuild`、`devices/igb/Kbuild` | configure 生成的 Kbuild 文件，`make modules` 就是交给内核构建系统编译这些 |

---

## 3. 交叉编译全过程（可复制）

### 3.1 前置条件

1. 内核树**已经编译过**（`/home/k/RK3568/sdk/kernel` 里要有 `Module.symvers`、`include/generated/`），
   否则 `make modules` 会报要你 `make modules_prepare`。
2. 工具链用 SDK 自带的那套：

```bash
P=/home/k/RK3568/sdk/prebuilts/gcc/linux-x86/aarch64/gcc-arm-10.3-2021.07-x86_64-aarch64-none-linux-gnu/bin/aarch64-none-linux-gnu-
```

### 3.2 三步构建

```bash
cd /home/k/RK3568/ethercat

# ① 生成 configure（必须用系统 PATH，避开环境里那个古老 libtool）
PATH=/usr/bin:/bin ./bootstrap

# ② 配置：真实执行过的那一行（config.log 里能查到）
PATH=/usr/bin:/bin ./configure --prefix=/usr/local/etherlab \
    --with-linux-dir=/home/k/RK3568/sdk/kernel --enable-igb --with-igb-kernel=6.1 \
    --disable-generic --enable-hrtimer --enable-tool \
    --host=aarch64-none-linux-gnu --build=x86_64-linux-gnu \
    CC=${P}gcc CXX=${P}g++ AR=${P}ar RANLIB=${P}ranlib STRIP=${P}strip

# ③ 编用户态（all 里不含内核模块）
make -j4

# ④ 编内核模块（必须显式给 CROSS_COMPILE 的绝对前缀 + ARCH）
CROSS_COMPILE=$P ARCH=arm64 make modules
```

参数逐条解释：

| 参数 | 作用 / 为什么这么写 |
|---|---|
| `--prefix=/usr/local/etherlab` | 用户态安装前缀。板子上 `ethercat` 工具、`ethercat.conf`、`ethercatctl` 都在这个前缀下（**不是** `/usr`） |
| `--with-linux-dir=/home/k/RK3568/sdk/kernel` | 指向**已编译**的目标内核树，`make modules` 用它做 out-of-tree 编译 |
| `--enable-igb` | 编 igb 系列 native 驱动（I210 属于 igb）。**不能写 `--enable-igb=1`**，configure 会直接报 `Invalid value for --enable-igb` |
| `--with-igb-kernel=6.1` | 选 `devices/igb/*-6.1-ethercat.c` 那套源码快照（对应内核 6.1） |
| `--disable-generic` | 不要 `ec_generic`（AF_PACKET 方案），只用 native 驱动 |
| `--enable-hrtimer` | 用高精度定时器做主站调度（配合 PREEMPT_RT，见 `config.h` 的 `EC_USE_HRTIMER`） |
| `--enable-tool` | 编用户态 `ethercat` 工具 |
| `--host` / `--build` | 交叉编译：目标 aarch64，宿主 x86_64 |
| `CC/CXX/AR/RANLIB/STRIP` | 显式指定交叉工具链（避免 configure 猜到宿主编译器） |

### 3.3 configure 生成的 `config.h`（关键宏，实测）

```c
#define EC_MAX_NUM_DEVICES 1   /* 一个主站设备槽：只有一块 I210 */
#define EC_USE_HRTIMER 1       /* --enable-hrtimer */
#define EC_EOE 1               /* 支持 EOE（EtherCAT over Ethernet）*/
#define EC_SII_ASSIGN 1        /* 支持 SII 分配读 */
#define EC_RT_SYSLOG 1
```

### 3.4 `make modules` 实际编了什么

根目录 `Kbuild`：

```make
obj-m := examples/ master/ devices/     # 三个子目录各出一个模块
```

`devices/igb/Kbuild`（节选，实测）：

```make
src := /home/k/RK3568/ethercat/devices/igb
ccflags-y := -I/home/k/RK3568/ethercat          # 需要 include/ecdev.h 等
REV := $(shell ... git -C $(TOPDIR) describe ... || echo "unknown")   # → "1.6.13 unknown"
obj-m += ec_igb.o
ec_igb-objs := \
    e1000_82575-6.1-ethercat.o  e1000_i210-6.1-ethercat.o \
    e1000_mac-6.1-ethercat.o    e1000_mbx-6.1-ethercat.o \
    e1000_nvm-6.1-ethercat.o    e1000_phy-6.1-ethercat.o \
    igb_ethtool-6.1-ethercat.o  igb_hwmon-6.1-ethercat.o \
    igb_main-6.1-ethercat.o     igb_ptp-6.1-ethercat.o
CFLAGS_igb_main-6.1-ethercat.o = -DREV=$(REV)
KBUILD_EXTRA_SYMBOLS := /home/k/RK3568/ethercat/$(LINUX_SYMVERS)
```

也就是说 `ec_igb.ko` 是 **10 个 `.o` 拼起来的**一个模块（Intel igb 的 6.1 快照 + EtherCAT 钩子），
`master/Kbuild` 里 `ec_master-objs` 则是 `module.o` `datagram.o` `fsm_master.o` `domain.o` 等几十个 `.o`。

### 3.5 产物（实测）

```console
$ ls -l master/ec_master.ko devices/igb/ec_igb.ko examples/mini/ec_mini.ko
-rw-rw-r-- 1 k k 526600 Oct 30 12:56 master/ec_master.ko
-rw-rw-r-- 1 k k 372280 Oct 30 12:56 devices/igb/ec_igb.ko
-rw-rw-r-- 1 k k  16928 Oct 30 12:57 examples/mini/ec_mini.ko

$ modinfo master/ec_master.ko | grep -E 'version|vermagic|parm'
version:        1.6.13 unknown          ← AC_INIT 1.6.13 + git describe 的 "unknown"
srcversion:     9924EAA872C38614FD40ABB
vermagic:       6.1.99-rt36-rk356x SMP preempt_rt mod_unload aarch64
parm:           main_devices:MAC addresses of main devices (array of charp)
parm:           backup_devices:MAC addresses of backup devices (array of charp)
parm:           debug_level:Debug level (uint)
parm:           run_on_cpu:Bind kthreads to a specific cpu (uint)
```

**`vermagic` 是最要紧的一行**：它必须和板端 `uname -r` + 内核配置（`SMP preempt_rt mod_unload aarch64`）
逐字匹配，否则 `insmod` 直接拒绝（`invalid module format`）。所以**换了内核就必须重编这两个 `.ko`**。

### 3.6 用户态工具为什么要全静态

板端是 Debian 10（glibc 2.28），SDK 工具链是 glibc 2.33 / GCC 10。直接交叉编译出来的 `ethercat` 一跑就：

```
tool/ethercat: /lib/aarch64-linux-gnu/libstdc++.so.6: version `GLIBCXX_3.4.26' not found
```

只 `-static-libstdc++` 不够，还会接着报 `GLIBC_2.33 not found`。解法是全静态重链：

```bash
cd /home/k/RK3568/ethercat/tool
CROSS=/home/k/RK3568/sdk/prebuilts/gcc/linux-x86/aarch64/gcc-arm-10.3-2021.07-x86_64-aarch64-none-linux-gnu/bin/aarch64-none-linux-gnu-
${CROSS}g++ -static -o ethercat.static *.o    # 37 个 .o
${CROSS}strip ethercat.static                 # → 1.9 MB，readelf -d 显示 "no dynamic section"
```

实测 `file deploy/ethercat/usr/local/etherlab/bin/ethercat`：
`ELF 64-bit LSB executable, ARM aarch64, statically linked, stripped`。

---

## 4. 产物怎么变成"可部署的东西"

编译完还在源码树里，板子上当然不能读源码树。所以有两步"摆盘"：

### 4.1 `make install` → `ethercat-stage/fs`（用户态）

```bash
make install DESTDIR=/home/k/RK3568/ethercat-stage/fs
# 产出：ethercat-stage/fs/usr/local/etherlab/{bin,sbin,etc,include,lib,share}（此树已存在）
```

### 4.2 `make modules_install` → `ethercat-stage/modules`（内核模块）

```bash
CROSS_COMPILE=$P ARCH=arm64 make modules_install INSTALL_MOD_PATH=/home/k/RK3568/ethercat-stage/modules
# 产出（实测，目录已存在）：
ethercat-stage/modules/lib/modules/6.1.99-rt36-rk356x/ethercat/master/ec_master.ko
ethercat-stage/modules/lib/modules/6.1.99-rt36-rk356x/ethercat/devices/igb/ec_igb.ko
ethercat-stage/modules/lib/modules/6.1.99-rt36-rk356x/ethercat/examples/mini/ec_mini.ko
```

> ⚠️ **必须给 `INSTALL_MOD_PATH`**，否则 `modules_install` 会往**宿主机** `/lib/modules` 里装 ——
> 那次就会把 x86 的 `/lib/modules` 弄脏，还可能顺便跑一次 `depmod`。
>
> 为什么落到 `.../6.1.99-rt36-rk356x/ethercat/`？这是 IgH 自己的 `INSTALL_MOD_DIR` 约定：
> 不覆盖内核自带的 `kernel/drivers/...`，单独占一个 `ethercat/` 子目录。`depmod` 会扫描
> `/lib/modules/$KVER` 下**所有**子目录，所以放哪都能 `modprobe ec_master`。

### 4.3 整理成 `deploy/ethercat`（板端要拷的东西）

`deploy/` 是"一次编译、多处部署"的中间层：`deploy-board.sh`（写整块 rootfs）和
`push-kernel.sh`（ssh 日常推）都从这里取文件。当前结构（实测）：

```
deploy/ethercat/
├── usr/local/etherlab/{bin/ethercat,sbin/ethercatctl,etc/ethercat.conf,etc/init.d/ethercat,etc/sysconfig/ethercat}
└── ethercat/{master/ec_master.ko, devices/igb/ec_igb.ko, examples/mini/ec_mini.ko}
```

---

## 5. 怎么把它推到板子上

### 5.1 方式 A：`push-kernel.sh`（日常，推荐）

```bash
cd /home/k/RK3568
./push-kernel.sh --no-reboot     # 推内核+dtb+模块，顺带把 ethercat/ 装好
```

它会（见脚本 `# 4b)` 段）：

1. `tar czf` 打包 `deploy/ethercat/ethercat/{master,devices}` → 推 `/tmp/ecmods-$KVER.tgz`；
2. 板端把已有的 `ethercat/ updates/ extra/` 先搬到 `/tmp/oot-$$`，再 `rm -rf /lib/modules/$KVER`、
   解开 SDK 模块包，然后把搬走的搬回来（**这一步是 2026-11-05 补的**：
   老版本 `rm -rf` 会把 out-of-tree 的 `ethercat/` 一起删掉，症状是开机
   `ethercat.service` failed + `modprobe: FATAL: Module ec_master not found`）；
3. 再用 `/tmp/ecmods-$KVER.tgz` 覆盖安装 `deploy/` 里的版本（**自愈**：板上丢了一样能补回来）；
4. `depmod $KVER`，末尾打印 `模块数: 487` / `ethercat: 2 个 .ko`。

2026-11-05 实跑（`--no-reboot`，约 20 秒，rc=0）：

```console
$ ./push-kernel.sh --no-reboot
40673792 /boot/Image-6.1.99-rt36-rk356x
191395 /boot/rk-kernel.dtb
/dev/mmcblk0p2  124M   50M   68M  43% /boot
模块数: 487
ethercat: 2 个 .ko（应 >=2）
```

（开头那几行 `tar: ... is 183809438 s in the future` 是板子没 RTC 导致的，无害，见 §8 最后一条。）

> ⚠️ 前提是 `deploy/ethercat/ethercat/` 存在。脚本里写的是 `if [ -d "$D/ethercat/ethercat" ]`，
> **不存在就静默跳过**（照样 exit 0，但板上没有 `ethercat/` 模块）——看到末尾 `ethercat: 0 个 .ko`
> 就说明源目录缺了，回头按 §4 重新产出。

### 5.2 方式 B：手工推（排障/学习用）

主机侧打包（`scp` 不认 `fe80::%网卡名`，所以用 `ssh 'cat > ...'` 管道）：

```bash
cd /home/k/RK3568
T=$(mktemp)
tar czf "$T" -C deploy/ethercat/ethercat master devices
cat "$T" | ./board-ssh.sh 'cat > /tmp/ecmods.tgz'
```

板端解包 + 建依赖（这一坨可以直接 `./board-ssh.sh '...'`）：

```bash
set -e
K=6.1.99-rt36-rk356x
mkdir -p /lib/modules/$K/ethercat
tar xzf /tmp/ecmods.tgz -C /lib/modules/$K/ethercat/
find /lib/modules/$K/ethercat -name '*.ko'
#   /lib/modules/6.1.99-rt36-rk356x/ethercat/master/ec_master.ko
#   /lib/modules/6.1.99-rt36-rk356x/ethercat/devices/igb/ec_igb.ko
depmod $K          # ← 不跑这步，modprobe 只会说 "Module ec_master not found"
```

验证 `depmod` 真的把路径写进去了（实测）：

```console
$ grep -n ethercat /lib/modules/6.1.99-rt36-rk356x/modules.dep
486:ethercat/devices/igb/ec_igb.ko: ethercat/master/ec_master.ko
487:ethercat/master/ec_master.ko:
```

### 5.3 方式 C：`deploy-board.sh`（刷整块 rootfs 时）

脚本第 3/4 步（`deploy-board.sh:59-88`）直接往目标 rootfs 里装（节选，与实际脚本一致）：

```bash
cp -a "$D/ethercat/usr/." "$ROOT/usr/"                       # 用户态（含静态 ethercat 工具）
install -m 0755 "$D/ethercat/usr/local/etherlab/etc/init.d/ethercat" "$ROOT/etc/init.d/ethercat"
# ethercatctl 真正读的那份配置（/etc/sysconfig/ethercat 只是留档，改了不生效）
ETC_CONF="$ROOT/usr/local/etherlab/etc/ethercat.conf"
sed -i 's|^MASTER0_DEVICE=.*|MASTER0_DEVICE="ff:ff:ff:ff:ff:ff"|;
        s|^DEVICE_MODULES=.*|DEVICE_MODULES="igb"|' "$ETC_CONF"
ln -sfn /usr/local/etherlab/bin/ethercat "$ROOT/usr/local/bin/ethercat"
printf 'blacklist igb\nblacklist igbvf\n' > "$ROOT/etc/modprobe.d/ec-blacklist.conf"
# 内核模块放进主模块树，ethercatctl 才 modprobe 得到
install -d "$ROOT/lib/modules/$KVER/ethercat"
cp -a "$D/ethercat/ethercat/master" "$D/ethercat/ethercat/devices" "$ROOT/lib/modules/$KVER/ethercat/"
depmod -b "$ROOT" "$KVER"
systemctl --root="$ROOT" enable ethercat.service
```

注意最后是 `depmod -b "$ROOT"`（`-b` = 指定 rootfs 根），不是 `depmod`。

---

## 6. 在板子上把模块"启动"起来

### 6.1 先看配置：`/usr/local/etherlab/etc/ethercat.conf`

```console
$ cat /usr/local/etherlab/etc/ethercat.conf | grep -vE '^#|^$'
MASTER0_DEVICE="ff:ff:ff:ff:ff:ff"
DEVICE_MODULES="igb"
UPDOWN_INTERFACES=""
```

| 键 | 含义 |
|---|---|
| `DEVICE_MODULES` | 用哪个 native 驱动 → `ethercatctl` 会去 `modprobe ec_<名字>`，即 `ec_igb` |
| `MASTER0_DEVICE` | 主站 0 绑哪块网卡。`ff:ff:ff:ff:ff:ff` = **广播 MAC**，表示"接受第一个报到的原生驱动网卡"（见 `master/module.c: ecdev_offer()` 的 `ec_mac_is_broadcast()` 分支），所以不用事先知道 I210 的 MAC。也可以直接写**网卡名**（如 `eth2`），`ethercatctl` 里的 `parse_mac_address()` 会 `ip address show dev eth2` 解析成 MAC |
| `UPDOWN_INTERFACES` | 空 = 主站自己管链路，不用 ifconfig 配合 |

> ⚠️ **`ethercatctl` 只读这个文件**（IgH 1.6.13 `sbin/ethercatctl` 第 42 行写死
> `ETHERCAT_CONFIG="/usr/local/etherlab/etc/ethercat.conf"`）。改 `/etc/sysconfig/ethercat`
> —— 那个老的 Debian 风格位置 —— **完全无效**，会一直报 `ERROR: No network cards for EtherCAT specified.`

### 6.2 `ethercatctl start` 到底做了什么

用 `bash -x` 抓的真实流程（节选）：

```console
+ /sbin/modprobe ec_master main_devices=ff:ff:ff:ff:ff:ff backup_devices=
+ for MODULE in ${DEVICE_MODULES}          # DEVICE_MODULES=igb
+ /sbin/modinfo ec_igb
+ /sbin/rmmod igb                          # 先踢掉内核自带的 igb（本内核没编 igb，纯保险）
+ /sbin/modprobe ec_igb
+ exit 0
```

就这两句：**`ec_master`（带参数）→ `ec_igb`**。`ec_igb` 加载后 probe 到 `0000:01:00.0`，
`ecdev_offer()` 看到 `main_devices` 是广播 MAC，于是把它交给主站，`/dev/EtherCAT0` 出现。

开机自启靠 `ethercat.service`（`/lib/systemd/system/ethercat.service`）：

```ini
[Service]
Type=oneshot
RemainAfterExit=yes
ExecStart=/usr/local/etherlab/sbin/ethercatctl start
ExecStop=/usr/local/etherlab/sbin/ethercatctl stop
[Install]
WantedBy=multi-user.target
```

（上游这份 unit 里还留着几行注释掉的建议：用 native 驱动时开 `Before=network-pre.target`，
用 generic 驱动时开 `After=network.target`。本项目两者都没开。当前状态：`systemctl is-enabled ethercat`
→ `enabled`，`is-active` → `active`。**注意**：这里的 `active` 是手工 `ethercatctl start` 之后的状态，
"重启后无人值守自动起来"还差一次重启复验（`ssh` 上去看 `systemctl is-active ethercat` +
`ls /dev/EtherCAT0` + `ethercat master | head -6`）。）

### 6.3 `/dev/EtherCAT0` 是谁建的

不是 udev 规则（板上 `/lib/udev/rules.d/` 里没有 EtherCAT 规则），而是**内核 + devtmpfs 自动建**：
`ec_master` 注册 `cdev` 和 class，devtmpfs 生成节点，默认权限 `0600 root:root`：

```console
$ ls -l /dev/EtherCAT0
crw------- 1 root root 511, 0 Jan  2 01:33 /dev/EtherCAT0
```

所以 `ethercat` 工具必须用 root 跑（或者自己加一条 udev 规则放开权限）。

### 6.4 ❗最常踩的坑：手工 `modprobe` 之后 `ethercat master` 说没有主站

```console
$ modprobe ec_master          # ← 没带 main_devices
$ modprobe ec_igb
$ dmesg | grep EtherCAT
EtherCAT: Master driver 1.6.13 unknown
EtherCAT: 0 masters waiting for devices.      ← 0 个主站！
$ ethercat master
Failed to obtain number of masters: Failed to open master device /dev/EtherCAT0: No such file
```

原因：`ec_master` 是**模块参数只在加载时生效**。已经以"0 个主站"加载过了，
再用 `ethercatctl start`（内部还是 `modprobe ec_master main_devices=...`）就是**空操作** → 还是 0。
正确做法是先卸再起：

```bash
rmmod ec_igb; rmmod ec_master          # 顺序：先卸依赖方
/usr/local/etherlab/sbin/ethercatctl start
# 或者
systemctl restart ethercat
```

### 6.5 启动成功的判据（2026-11-05 实测，接着有真实从站）

```console
$ lsmod | grep -E '^ec_|^igb'
ec_igb                217088  0
ec_master             303104  1 ec_igb       ← 1 = 被 ec_igb 引用

$ lspci -k -s 01:00.0 | tail -1
	Kernel driver in use: ec_igb            ← I210 被 EtherCAT 驱动接管（不是 igb！）

$ dmesg | grep -E 'EtherCAT|ec_igb'
ec_igb: Intel(R) Gigabit Ethernet Network Driver (EtherCAT enabled)
ec_igb 0000:01:00.0: enabling device (0000 -> 0002)
ec_igb 0000:01:00.0: added PHC on eth2
ec_igb 0000:01:00.0: eth2: (PCIe:2.5Gb/s:Width x1) 00:05:b7:00:b5:1c
ec_igb 0000:01:00.0: Using MSI-X interrupts. 4 rx queue(s), 4 tx queue(s)
EtherCAT: Master driver 1.6.13 unknown
EtherCAT: 1 master waiting for devices.
ec_igb 0000:01:00.0: removed PHC on eth2        ← 主站接管，netdev 下线（正常）

$ ethercat master | head -10
Master0
  Phase: Idle
  Active: no
  Slaves: 1
  Ethernet devices:
    Main: 00:05:b7:00:b5:1c (attached)
      Link: UP
      Tx frames:   741410
      Rx frames:   741409

$ ethercat slaves
0  0:0  PREOP  +  9252 8 Ch. Dig. In-/Output 2xMII
```

| 检查 | 期望 |
|---|---|
| `lsmod \| grep ec_` | `ec_master` + `ec_igb` 都在，且 `ec_master` 的 "Used by" 是 1 |
| `lspci -k -s 01:00.0` | `Kernel driver in use: ec_igb` |
| `ls -l /dev/EtherCAT0` | 存在，`511, 0` |
| `ethercat master` | `Main: <I210 的 MAC> (attached)`；接上从站后 `Link: UP`、`Tx/Rx frames` 一直涨 |
| `ethercat slaves` | 有从站列表（没有从站时为空，属正常） |

四个容易误判的现象：

- **`eth2` 会消失**。`ec_igb` 刚加载时注册了一个普通 netdev（这时 `ip -br link` 能看到 `eth2`），
  但主站一旦 `ecdev_open()` 接管，native 驱动会把它 `unregister_netdev()` —— dmesg 里对应的就是那句
  `removed PHC on eth2`。所以"网卡不见了"其实是**主站占用中**，`ethercat master` 里能看到它。
- **多出一个 `eoe0s0`**：主站为从站 0 建的 EOE（EtherCAT over Ethernet）虚拟网卡，MAC 固定
  `00:11:22:33:44:07`。它是**软件虚拟的**，不走 I210，用来把 IP 报文隧道进从站。
- `Link: DOWN` 不等于驱动坏。没有从站/线没接时 LINK 就是 DOWN；接上从站、`ethercat slaves`
  有设备号，才是"环通了"。
- `Active: no` 也不代表没跑。`Active` 表示"有没有**应用**（`ec-io-test` 这类）打开主站并激活
  周期性过程数据"；只要 `Main: … (attached)`、`Link: UP`、`Tx frames` 持续增长，主站就已经在工作。

---

### 6.6 启用 ecdbgm0 抓包接口

2026-11-30 在 RK3568 的 `6.1.99-rt36-rk356x` 内核上重编并部署了 `ec_master.ko` 和 `ec_igb.ko`。保留 I210 的原生驱动，新增 IgH 编译选项 `--enable-debug-if`。日常抓包和 Wireshark 分析见[使用指南 §4.6](IGH_ETHERCAT_USAGE_GUIDE.md#46-用-ecdbgm0-实时抓-ethercat-报文)。

#### 核对目标内核并交叉编译

从开发主机的 SDK 根目录执行。此次本地 `.config` 缺少板端已启用的 ARM64 per-task stack protector，第一次构建在 `modpost` 阶段报 `__stack_chk_guard` 未定义。即使内核 release 字符串一致，也要用与板端内核匹配的配置、生成头和符号表。这里复制 SDK 内核树，在临时目录内使用板端导出的实际配置准备构建。

```bash
root=$PWD
work=$(mktemp -d /tmp/igh-debug-if-build.XXXXXX)
src="$root/sdk/kernel-6.1"
kernel="$work/kernel"
toolbin="$root/sdk/prebuilts/gcc/linux-x86/aarch64/gcc-arm-10.3-2021.07-x86_64-aarch64-none-linux-gnu/bin"
cross="$toolbin/aarch64-none-linux-gnu-"

./board-ssh.sh 'zcat /proc/config.gz' > "$work/board.config"
mkdir -p "$kernel"
rsync -a --exclude='/.git' --exclude='/vmlinux' --exclude='/vmlinux.o' "$src/" "$kernel/"
cp "$work/board.config" "$kernel/.config"
PATH=/usr/bin:/bin make -C "$kernel" ARCH=arm64 CROSS_COMPILE="$cross" olddefconfig
cmp "$work/board.config" "$kernel/.config"
PATH=/usr/bin:/bin make -j6 -C "$kernel" ARCH=arm64 CROSS_COMPILE="$cross" modules_prepare
cat "$kernel/include/generated/utsrelease.h"
test -s "$kernel/Module.symvers"
```

这里沿用 SDK 内核树中对应板端构建的 `Module.symvers`。如果配置或符号表无法对应板端内核，先取得匹配的内核构建产物。`modules_prepare` 不生成符号表。

```bash
(
    cd "$root/ethercat"
    PATH=/usr/bin:/bin ./configure \
        --prefix=/usr/local/etherlab --with-linux-dir="$src" \
        --enable-igb --with-igb-kernel=6.1 --disable-generic \
        --enable-hrtimer --enable-tool --enable-debug-if \
        --host=aarch64-none-linux-gnu --build=x86_64-linux-gnu \
        CC="${cross}gcc" CXX="${cross}g++" AR="${cross}ar" \
        RANLIB="${cross}ranlib" STRIP="${cross}strip"
    grep '^#define EC_DEBUG_IF 1' config.h
)
PATH=/usr/bin:/bin make -j6 -C "$kernel" M="$root/ethercat" \
    ARCH=arm64 CROSS_COMPILE="$cross" modules
modinfo -F vermagic "$root/ethercat/master/ec_master.ko"
modinfo -F vermagic "$root/ethercat/devices/igb/ec_igb.ko"
"${cross}nm" "$root/ethercat/master/ec_master.ko" | grep -E 'ec_dbgdev_open|ec_debug_send'
```

若预编译的主机工具 `scripts/mod/modpost` 报 `GLIBC_2.38 not found`，用开发主机的 GCC 重新生成它，再通过 `MODPOST` 指定此工具。此次用下面的命令解决了这个问题。

```bash
gcc -O2 -o "$work/modpost" \
    "$kernel/scripts/mod/modpost.c" "$kernel/scripts/mod/file2alias.c" \
    "$kernel/scripts/mod/sumversion.c"
PATH=/usr/bin:/bin make -j6 -C "$kernel" M="$root/ethercat" \
    ARCH=arm64 CROSS_COMPILE="$cross" MODPOST="$work/modpost" modules
```

#### 备份、加载和验证

确认两个新模块的 `vermagic` 与板端已安装模块一致，再通过 USB SSH 上传。以下是开发主机上的传输步骤，`staged` 保存板端临时目录，部署时还要用到它。

```bash
staged=$(./board-ssh.sh 'mktemp -d /var/tmp/igh-debug-if.XXXXXX')
tar -C ethercat -cf - master/ec_master.ko devices/igb/ec_igb.ko |
    ./board-ssh.sh "tar -xf - -C $staged"
sha256sum ethercat/master/ec_master.ko ethercat/devices/igb/ec_igb.ko
./board-ssh.sh "sha256sum $staged/master/ec_master.ko $staged/devices/igb/ec_igb.ko"
```

比对两端 SHA-256。重载服务会短暂中断总线，确认没有应用占用主站。`ethercat master -m 0` 应显示 `Phase: Idle` 和 `Active: no`。在板端以 root 执行下面的命令，把 `staged` 换成实际上传目录。备份路径保留到验证结束。

```bash
staged=/var/tmp/igh-debug-if.X466TB
release=$(uname -r)
master=$(modinfo -n ec_master)
driver=$(modinfo -n ec_igb)
backup=$(mktemp -d /var/backups/igh-before-debug-if.XXXXXX)
cp -a "$master" "$backup/ec_master.ko"
cp -a "$driver" "$backup/ec_igb.ko"
printf 'Module backup: %s\n' "$backup"

systemctl stop ethercat
install -m 0644 "$staged/master/ec_master.ko" "$master.new"
install -m 0644 "$staged/devices/igb/ec_igb.ko" "$driver.new"
mv -f "$master.new" "$master"
mv -f "$driver.new" "$driver"
depmod "$release"
systemctl start ethercat
systemctl is-active ethercat
ip -br link show dev ecdbgm0
/usr/local/etherlab/bin/ethercat master -m 0
/usr/local/etherlab/bin/ethercat slaves -m 0
```

等到 `Link: UP` 且扫到从站，再按[使用指南 §4.6](IGH_ETHERCAT_USAGE_GUIDE.md#46-用-ecdbgm0-实时抓-ethercat-报文)开启接口并抓包。此次用 `tcpdump` 抓到 1000 帧，内核报告丢包为 0，逐条解析确认 PCAP 里有 1000 条完整的 `0x88a4` 记录。第一次验证把 `tcpdump` 打印的十六进制续行算进了帧数，误触发回退。改用 PCAP 记录计数后重新部署成功。两个新模块已同步至 `deploy/ethercat/ethercat/`。

遇到启动失败、链路未恢复或调试接口未出现时，可先用 `journalctl -u ethercat -b` 查看原因。需要回退时使用前面记录的备份目录。2026-11-30 板端原模块保存在 `/var/backups/igh-before-debug-if.cxBi3V`。

```bash
systemctl stop ethercat
cp -a "$backup/ec_master.ko" "$master"
cp -a "$backup/ec_igb.ko" "$driver"
depmod "$release"
systemctl start ethercat
/usr/local/etherlab/bin/ethercat master -m 0
```

---

## 7. 换内核之后必须重做的动作

`ec_master.ko` / `ec_igb.ko` 是 **out-of-tree 模块**，它们的 vermagic 绑死了 `6.1.99-rt36-rk356x`。
只要内核的版本号/配置（`SMP`、`preempt_rt`、`mod_unload`、`aarch64`）有任何变化，就必须重编：

```bash
# 1) 内核树先编好（要有 Module.symvers；sdk/kernel 是指向 kernel-6.1 的软链）
ls -l /home/k/RK3568/sdk/kernel/Module.symvers

# 2) 重配 + 重编（保留抓包接口，内核版本变更时检查 --with-igb-kernel）
cd /home/k/RK3568/ethercat
PATH=/usr/bin:/bin ./configure --prefix=/usr/local/etherlab \
    --with-linux-dir=/home/k/RK3568/sdk/kernel --enable-igb --with-igb-kernel=6.1 \
    --disable-generic --enable-hrtimer --enable-tool --enable-debug-if \
    --host=aarch64-none-linux-gnu --build=x86_64-linux-gnu \
    CC=${P}gcc CXX=${P}g++ AR=${P}ar RANLIB=${P}ranlib STRIP=${P}strip
CROSS_COMPILE=$P ARCH=arm64 make modules

# 3) 确认 vermagic 与板端 uname -r 一致
modinfo master/ec_master.ko | grep vermagic
./board-ssh.sh 'uname -r'

# 4) 刷新 deploy/ 并推送
cp -f master/ec_master.ko                /home/k/RK3568/deploy/ethercat/ethercat/master/
cp -f devices/igb/ec_igb.ko              /home/k/RK3568/deploy/ethercat/ethercat/devices/igb/
cd /home/k/RK3568 && ./push-kernel.sh --no-reboot

# 5) 板端重新起主站（模块换了，必须重新加载）
./board-ssh.sh 'rmmod ec_igb; rmmod ec_master; systemctl restart ethercat; \
                modinfo -F vermagic ec_master; lsmod | grep ec_; ethercat master | head -6'
```

> 顺手检查内核配置：`CONFIG_IGB` 应当是**未设置**（`zgrep CONFIG_IGB /proc/config.gz` 无输出，已实测）。
> 若内核自带 `igb` 编进去了，它会先抢走 I210，`ec_igb` 就永远 probe 不到；
> 兜底是 `/etc/modprobe.d/ec-blacklist.conf` 里的 `blacklist igb`（本机已经写好，属于纯保险）。

---

## 8. 故障速查表（全是本项目真实踩过的）

| 现象 | 原因 | 处置 |
|---|---|---|
| `modprobe: FATAL: Module ec_master not found in directory /lib/modules/6.1.99-rt36-rk356x` | `.ko` 没装、装了没 `depmod`、或者被 `rm -rf /lib/modules/$KVER` 删掉（`push-kernel.sh` 老版本的 bug） | 按 §5.2 装 + `depmod`；现在 `push-kernel.sh` 已带自愈 |
| `insmod: ERROR: could not insert module ec_master.ko: Invalid module format` / `version magic '6.1.99-rt36-rk356x SMP preempt_rt ...' should be '...'` | vermagic 不匹配（换了内核/配置没重编），或交叉编译时用错内核树 | 按 §7 重编；`modinfo -F vermagic` 与 `uname -r` 对齐 |
| `ec_igb: Unknown symbol ecdev_offer`（或类似 undefined） | `ec_master` 没先加载，或编 `ec_igb` 时 `KBUILD_EXTRA_SYMVERS` 指的内核树不对 | 先 `modprobe ec_master`；确认 `--with-linux-dir` 是板子实际跑的那棵内核树 |
| `configure: error: Invalid value for --enable-igb` | 写成了 `--enable-igb=1` | 只写 `--enable-igb` |
| `make modules` 报 `arm-buildroot-linux-gnueabihf-gcc: not found` / `Error 127` | 环境里残留别的项目的 `CROSS_COMPILE` | 显式 `CROSS_COMPILE=<绝对路径前缀>` 覆盖（§3.2） |
| `ERROR: No network cards for EtherCAT specified.` | 改了 `/etc/sysconfig/ethercat`，而 `ethercatctl` 只读 `/usr/local/etherlab/etc/ethercat.conf`；或 `MASTER0_DEVICE` 留空 | 改对文件，MAC 填 `ff:ff:ff:ff:ff:ff` |
| `ethercat master` → `Failed to open master device /dev/EtherCAT0` / dmesg 里 `0 masters waiting for devices` | `ec_master` 之前被无参数 `modprobe` 过，参数不再生效 | `rmmod ec_igb ec_master` 再 `ethercatctl start`（§6.4） |
| 板上 `ethercat` 一跑就 `GLIBCXX_3.4.26 not found` / `GLIBC_2.33 not found` | 动态链接的交叉版本要新 glibc，板子只有 2.28 | 全静态重链（§3.6） |
| `lspci -k` 里 I210 显示 `Kernel driver in use: igb` 或为空 | 内核自带 igb 抢了设备 / `ec_igb` 没加载 | `blacklist igb`；`modprobe ec_igb`；确认 `DEVICE_MODULES="igb"` |
| `ethercat master` 说 `Link: DOWN` 且 `Tx frames` 不涨 | `ec_igb` 没绑上（网线/Link 与软件无关时也会 DOWN），或根本没从站 | 接从站 → `ethercat slaves` 有设备号；再不行 `dmesg | grep ec_igb` |
| `EtherCAT ERROR 0-0: Data size (352) does not fit in mailbox (0)!` + `Send error at eoe0s0` | 板上 **NetworkManager 盯上了 `eoe0s0`**（主站建的 EOE 虚拟网卡），去发 DHCP DISCOVER（352 B），而该从站报告的**邮箱尺寸是 0**（不支持 EOE 邮箱）。主站 PDO 通信完全不受影响；NM 放弃后报错自然停（实测 count 162 → 162 不再增长） | 与主站启动无关。想彻底安静：`nmcli dev set eoe0s0 managed no`（或写 `/etc/NetworkManager/conf.d/` 把 `eoe*` 设为 unmanaged） |
| 推模块时 `tar: ... time stamp ... is 183838686 s in the future` | 板子无 RTC 电池，系统时间是 2021-01-01，而文件是 2026 年编的 | 无害（不影响解包/`depmod`），想消掉就校时 |
| `ip -br link` 里看不到 `eth2` | 主站已经接管了这块网卡，native 驱动会 `unregister_netdev()` | 正常，用 `ethercat master` 看它 |

---

## 9. 一页命令速查

```bash
# ---------- 主机：编译 ----------
cd /home/k/RK3568/ethercat
PATH=/usr/bin:/bin ./bootstrap
P=/home/k/RK3568/sdk/prebuilts/gcc/linux-x86/aarch64/gcc-arm-10.3-2021.07-x86_64-aarch64-none-linux-gnu/bin/aarch64-none-linux-gnu-
PATH=/usr/bin:/bin ./configure --prefix=/usr/local/etherlab \
  --with-linux-dir=/home/k/RK3568/sdk/kernel --enable-igb --with-igb-kernel=6.1 \
  --disable-generic --enable-hrtimer --enable-tool --enable-debug-if \
  --host=aarch64-none-linux-gnu --build=x86_64-linux-gnu \
  CC=${P}gcc CXX=${P}g++ AR=${P}ar RANLIB=${P}ranlib STRIP=${P}strip
make -j4
CROSS_COMPILE=$P ARCH=arm64 make modules
modinfo master/ec_master.ko | grep -E 'version|vermagic'

# ---------- 主机：装到 deploy 并推送 ----------
cp -f master/ec_master.ko   deploy/ethercat/ethercat/master/
cp -f devices/igb/ec_igb.ko deploy/ethercat/ethercat/devices/igb/
cd /home/k/RK3568 && ./push-kernel.sh --no-reboot

# ---------- 主机：手工只推模块 ----------
T=$(mktemp); tar czf "$T" -C deploy/ethercat/ethercat master devices
cat "$T" | ./board-ssh.sh 'cat > /tmp/ecmods.tgz'
./board-ssh.sh 'set -e; K=6.1.99-rt36-rk356x; mkdir -p /lib/modules/$K/ethercat; \
  tar xzf /tmp/ecmods.tgz -C /lib/modules/$K/ethercat/; depmod $K; \
  grep -n ethercat /lib/modules/$K/modules.dep'

# ---------- 板端：启动 / 重启 / 看状态 ----------
/usr/local/etherlab/sbin/ethercatctl start     # 或 systemctl restart ethercat
ls -l /dev/EtherCAT0
lsmod | grep -E '^ec_|^igb'
lspci -k -s 01:00.0 | tail -1
ethercat master | head -12
ethercat slaves

# ---------- 板端：彻底重来 ----------
rmmod ec_igb; rmmod ec_master; systemctl restart ethercat
```

---

## 10. 这份文档对应的代码/文件

| 文件 | 说明 |
|---|---|
| `ethercat/` | IgH 源码树（1.6.13，已 configure 并编译过，`config.log` 里存着真实 configure 命令行） |
| `ethercat-stage/fs`、`ethercat-stage/modules` | `make install` / `make modules_install` 的暂存树 |
| `deploy/ethercat/` | 板端要拷贝的两部分：`usr/`（用户态）+ `ethercat/`（三个 `.ko`） |
| `deploy-board.sh:59-88` | 刷整块 rootfs 时的安装逻辑（含 `blacklist igb`、`depmod -b`、`enable ethercat.service`） |
| `push-kernel.sh`（`# 4b)` 段） | 日常 ssh 推送时保住/自愈 `ethercat/` 模块 |
| `RT_LATENCY_HANDBOOK.md` §3.2 / §9.5.1 / §11 | 部署通道、PCIe 拓扑、文件清单 |
| `SDK_NOTES.md` §7.11 / §7.16 | 当初搭建时的原始记录（含坑的现场） |
| `ec-io-test.c`、`ec-io-test` | 板端 EtherCAT IO 周期测试程序（走 `/dev/EtherCAT0`） |

---

*最后核对：2026-11-05，板端 `ec_master` 1.6.13、`/dev/EtherCAT0` 正常、`ethercat slaves` 见 `0  0:0 PREOP + ... 2xMII`。*
