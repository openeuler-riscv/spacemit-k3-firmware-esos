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
先解压工具链(当然用自己的也可以)
``` shell
cd ~/Development/oerv-bsp/spacemit-k3-firmware-esos/tools/toolchain/
tar -xf ~/Development/oerv-bsp/spacemit-k3-firmware-esos/tools/toolchain/spacemit-toolchain-elf-newlib-x86_64-v1.0.9.tar.xz
```

然后在用户目录的.bashrc中写入
``` shell
export RTT_CC_PREFIX="riscv64-unknown-elf-"
export RTT_EXEC_PATH="~/Development/oerv-bsp/spacemit-k3-firmware-esos/tools/toolchain/spacemit-toolchain-elf-newlib-x86_64-v1.0.9/bin"
```

# 2.编译内核
## 2.1 esos-lite编译
esos的内核依赖于[esos-lite](https://github.com/openeuler-riscv/spacemit-k3-firmware-esos-lite)，这个镜像疑似是 K3 的 rt24 一个和电源管理相关的 rt-thread nano 小固件，在`/drivers/pm`目录下能看到一个`buildin.s`, esos 内核编译的时候会把 esos-lite 的内核文件一起打包进去。
``` shell
git clone https://github.com/openeuler-riscv/spacemit-k3-firmware-esos-lite.git components/esos-lite
```
然后cd进`components/esos-litert-thread/bsp/spacemit`目录，执行`scons -j$(nproc)`编译即可。这里只需要构建一次就行了：
``` shell
chuan@fedora:~/Development/oerv-bsp/spacemit-k3-firmware-esos$ cd components/esos-lite/rt-thread/bsp/spacemit/
chuan@fedora:~/Development/oerv-bsp/spacemit-k3-firmware-esos/components/esos-lite/rt-thread/bsp/spacemit$ scons -j$(nproc)
scons: Reading SConscript files ...
scons: done reading SConscript files.
scons: Building targets ...
scons: building associated VariantDir targets: build
LINK esos_lite-rt24.elf
/home/chuan/Development/oerv-bsp/spacemit-k3-firmware-esos/tools/toolchain/spacemit-toolchain-elf-newlib-x86_64-v1.0.9/bin/../lib/gcc/riscv64-unknown-elf/14.2.1/../../../../riscv64-unknown-elf/bin/ld: warning: esos_lite-rt24.elf has a LOAD segment with RWX permissions
riscv64-unknown-elf-objcopy -O binary esos_lite-rt24.elf esos_lite.bin
riscv64-unknown-elf-size esos_lite-rt24.elf
   text	   data	    bss	    dec	    hex	filename
  19032	    184	  16034	  35250	   89b2	esos_lite-rt24.elf
```
生成的固件会自动放在`esos`目录下spacemit的bsp目录的`binary`目录中：
``` shell
chuan@fedora:~/Development/oerv-bsp/spacemit-k3-firmware-esos/bsp/spacemit/binary$ ls
esos_lite.bin  esos_lite-rt24.elf
```
## 2.2 esos内核编译
K3两个rt24的实时核需要分开编译，必要的环境变量设置、设备树编译等操作已经在`SConstruct`写好了，直接编译即可：
``` shell
chuan@fedora:~/Development/oerv-bsp/spacemit-k3-firmware-esos/bsp/spacemit$ scons core0 -j$(nproc)
scons: Reading SConscript files ...
[SCons] Switch to core0...
scons: Reading SConscript files ...
[PACK] Compress: ../../../output/esos/k3_rt240_com260.dtb
[PACK] Compress: ../../../output/esos/k3_rt240_com260_kit_v02.dtb
[PACK] Compress: ../../../output/esos/k3_rt240_dc_board.dtb
[PACK] Compress: ../../../output/esos/k3_rt240_deb1.dtb
[PACK] Compress: ../../../output/esos/k3_rt240_evb.dtb
[PACK] Compress: ../../../output/esos/k3_rt240_evb2_1.dtb
[PACK] Compress: ../../../output/esos/k3_rt240_evb2_2.dtb
[PACK] Compress: ../../../output/esos/k3_rt240_gemini_c0.dtb
[PACK] Compress: ../../../output/esos/k3_rt240_gemini_c1.dtb
[PACK] Compress: ../../../output/esos/k3_rt240_pico_itx.dtb
......
==============================
Generate: ../../../output/esos/rt24_os0_rcpu.elf
[PACK] Compress: ../../../output/esos/rt24_os0_rcpu.elf
Generate: rtthread-core0.bin
[PACK] Copy: /home/chuan/Development/oerv-bsp/spacemit-k3-firmware-esos/null.spacemit -> ../../../output/esos/null.spacemit
[PACK] Compress: ../../../output/esos/null.spacemit
==============================
scons: done building targets.
```
类似的，使用`scons core1 -j$(nproc)`编译core1内核即可，脚本会自动把对应的`.config`配置文件复制到bsp目录下，供`scons`构建,包括lzo的压缩和一些奇奇怪怪设备树的编译，脚本都会完成。

这种rtt标准构建方式，最终得到了`rt24_os0_rcpu.elf`、`rtthread-core0.bin` 以及`rt24_os1_rcpu.elf`、`rtthread-core1.bin`这四个内核文件，以及若干dtb和他们的压缩产物。其中全部lzo文件和四个未压缩的dtb文件会参与最终内核打包。

# 3.打包内核
打包内核镜像依赖`esos.its`这个文件，需要先切会顶层目录，然后再执行编译：
``` shell
chuan@fedora:~/Development/oerv-bsp/spacemit-k3-firmware-esos/bsp/spacemit$ cd ../..
chuan@fedora:~/Development/oerv-bsp/spacemit-k3-firmware-esos$ mkimage -f esos_rt24.its ../output/esos_rt24.itb
FIT description: ESOS dual-core image for K3
Created:         Mon May 18 18:10:09 2026
.....
//大概有26个image
.....
 Configuration 0 (conf_dual)
  Description:  ESOS Dual Core Configuration
  Kernel:       unavailable
  Loadables:    rcpu-data-null
                rcpu0-dtb-com260
                rcpu0-dtb-deb1
                rcpu0-dtb-evb
                rcpu0-dtb-evb2_1
                rcpu0-dtb-evb2_2
                rcpu1-dtb-com260
                rcpu1-dtb-deb1
                rcpu1-dtb-evb
                rcpu1-dtb-evb2_1
                rcpu1-dtb-evb2_2
                rcpu0-dtb-dc-board
                rcpu1-dtb-dc-board
                rcpu0-dtb-com260-kit-v02
                rcpu1-dtb-com260-kit-v02
                rcpu0-dtb-gemini-c0
                rcpu1-dtb-gemini-c0
                rcpu0-dtb-gemini-c1
                rcpu1-dtb-gemini-c1
                rcpu0-dtb-pico-itx
                rcpu1-dtb-pico-itx
                rcpu0-dtb-BS01DCMA
                rcpu1-dtb-BS01DCMA
                rcpu0-dtb-com260_ifx
                rcpu1-dtb-com260_ifx
                rcpu0-fw
                rcpu1-fw

```
最终在SDK目录外面的output目录下得到了镜像文件
