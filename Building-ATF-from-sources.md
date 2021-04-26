# Introduction

This wiki page contains instructions to download and build ARM Trusted Firmware (ATF) source code for Tegra, several parts of this wiki were based in the document: `NVIDIA Jetson Linux Developer Guide 32.4.3 Release`.

[L4T 32.4.3](https://developer.nvidia.com/embedded/linux-tegra-r32.4.3) is used by JetPack 4.4.

# Build ATF

Please follow the instructions to build the ATF.

## 1. Download and install the Toolchain

**NOTE:** NVIDIA recommends using the Linaro 7.3.1 2018.05 toolchain for L4T 32.4.3

Download the pre-built toolchain binaries from linaro website.

[ARM 64bits](http://releases.linaro.org/components/toolchain/binaries/7.3-2018.05/aarch64-linux-gnu/)
 
```
$ wget http://releases.linaro.org/components/toolchain/binaries/7.3-2018.05/aarch64-linux-gnu/gcc-linaro-7.3.1-2018.05-x86_64_aarch64-linux-gnu.tar.xz
``` 

* Extract both toolchains:

```
$ sudo tar -C /opt -xf gcc-linaro-7.3.1-2018.05-x86_64_aarch64-linux-gnu.tar.xz
```

## 2. Download ATF sources

You can download the ATF sources via git or manually. It is recommended to use git.

### 2.1. Manually via wget

```
$ wget https://github.com/ichergui/l4t-ATF/archive/refs/heads/l4t-r32.4.3.zip
```

If you get an issue, try with the following command:

```
$ wget https://github.com/ichergui/l4t-ATF/archive/refs/heads/l4t-r32.4.3.zip --no-check-certificate
```

### 2.2. Using git

```
$ git clone -b l4t-r32.4.3 https://github.com/ichergui/l4t-ATF.git
```

## 3. Compile ATF
Please follow these steps:

* If cross-compiling on a non-Jetson system, export the following environment variables:

```
$ export CROSS_COMPILE_AARCH64=/opt/gcc-linaro-7.3.1-2018.05-x86_64_aarch64-linux-gnu/bin/aarch64-linux-gnu-
```

* For Jetson TX2 only

```
$ make BUILD_BASE=./t186ref \
    CROSS_COMPILE="${CROSS_COMPILE_AARCH64}" \
    DEBUG=0 LOG_LEVEL=20 PLAT=tegra SPD=trusty TARGET_SOC=t186 V=0
```

* For Jetson's Xavier (AGX, NX, ...) 

```
$ make BUILD_BASE=./t194ref \
    CROSS_COMPILE="${CROSS_COMPILE_AARCH64}" \
    DEBUG=0 LOG_LEVEL=20 PLAT=tegra SPD=trusty TARGET_SOC=t194 V=0
```

**Note:**
The ATF image is generated as:
* For Jetson TX2 
```
./t186ref/tegra/t186/release/bl31.bin
```

* For Jetson's Xavier
```
./t194ref/tegra/t194/release/bl31.bin
```

