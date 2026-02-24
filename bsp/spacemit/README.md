# 1. 环境准备

编译环境为WSL2下的Ubuntu22.04。

``` shell
$ lsb_release -a
No LSB modules are available.
Distributor ID: Ubuntu
Description:    Ubuntu 22.04.5 LTS
Release:        22.04
Codename:       jammy
```
## 1.1 交叉编译工具链设置
先解压工具链
``` shell
cd ~/spacemit-k3-rcpu-fw/tools/toolchain/
tar -xf ~/spacemit-k3-rcpu-fw/tools/toolchain/spacemit-toolchain-elf-newlib-x86_64-v1.0.9.tar.xz
```

然后在用户目录的.bashrc中写入
``` shell
export RTT_CC_PREFIX="riscv64-unknown-elf-"
export RTT_EXEC_PATH="~/spacemit-k3-rcpu-fw/tools/toolchain/spacemit-toolchain-elf-newlib-x86_64-v1.0.9/bin"
```

# 2.编译内核
K3两个rt24的实时核需要分开编译，必要的环境变量设置、设备树编译等操作已经在`SConstruct`写好了，直接编译即可：
``` shell
(.venv) chuan@localhost:~/spacemit-k3-rcpu-fw$ cd bsp/spacemit/
(.venv) chuan@localhost:~/spacemit-k3-rcpu-fw/bsp/spacemit$ scons core0 -j$(nproc)
scons: Reading SConscript files ...
[SCons] Switch to core0...
scons: Reading SConscript files ...
b''
scons: done reading SConscript files.
scons: Building targets ...
AS platform/buildin-dtb.o
......
==============================
Generate: rt24_os0_rcpu.elf
Generate: rtthread-core0.bin
==============================
scons: done building targets.
```
类似的，使用`scons core1 -j$(nproc)`编译core1内核即可，脚本会自动把对应的`.config`配置文件复制到bsp目录下，供`scons`构建。

这种rtt标准构建方式，最终得到了`rt24_os0_rcpu.elf`、`rtthread-core0.bin` 以及`rt24_os1_rcpu.elf`、`rtthread-core1.bin`这四个内核文件。其中两个elf文件会参与最终内核打包。

# 3.打包内核
打包内核镜像依赖`esos.its`这个文件，需要先切会顶层目录，然后再执行编译：
``` shell
(.venv) chuan@localhost:~/spacemit-k3-rcpu-fw/bsp/spacemit$ cd ../..
(.venv) chuan@localhost:~/spacemit-k3-rcpu-fw$ mkimage -f esos_rt24.its ../output/esos_rt24.itb
FIT description: ESOS dual-core image for K3
Created:         Sat Feb 14 17:03:06 2026
 Image 0 (rcpu0-fw)
  Description:  ESOS Core0
  Created:      Sat Feb 14 17:03:06 2026
  Type:         Standalone Program
  Compression:  uncompressed
  Data Size:    384424 Bytes = 375.41 KiB = 0.37 MiB
  Architecture: RISC-V
  Load Address: 0x100200000
  Entry Point:  0x100200000
  Hash algo:    crc32
  Hash value:   98911cd3
 Image 1 (rcpu1-fw)
  Description:  ESOS Core1
  Created:      Sat Feb 14 17:03:06 2026
  Type:         Standalone Program
  Compression:  uncompressed
  Data Size:    411048 Bytes = 401.41 KiB = 0.39 MiB
  Architecture: RISC-V
  Load Address: 0x100804000
  Entry Point:  0x100804000
  Hash algo:    crc32
  Hash value:   1978deb3
 Default Configuration: 'conf_dual'
 Configuration 0 (conf_dual)
  Description:  ESOS Dual Core Configuration
  Kernel:       unavailable
  Loadables:    rcpu0-fw
                rcpu1-fw
```
最终在bsp目录下得到了镜像文件