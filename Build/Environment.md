# Overview

To begin using the Yocto Project build tools, you must first setup
your work environment and verify that that you have the required host
packages installed on the system you will be using for builds. This
document describes the steps that are required to prepare your build
host.

# Instructions 

Check the
[Reference Manual](http://www.yoctoproject.org/docs/current/ref-manual/ref-manual.html#required-packages-for-the-host-development-system)
for the system you are using and verify you have the minimum required
packages installed.  Note: You may also require packages: u-boot-tools
(mkimage) and device-tree-compiler (dtc)

1. Set BRANCH to the Yocto release you want to build, one of dora,
   dizzy, jethro, or morty.
```
$ export BRANCH=morty
```

2. Create an empty build directory and verify that the partition has
   at least 50Gb of free space. Next set an environment variable,
   YOCTO, to the full path.
```
$ cd $HOME # or any other writable location
$ df -h .  # verify output shows adequate space available  
$ mkdir yocto  
$ cd yocto  
$ export YOCTO=$HOME/yocto
```  

3. Clone the Yocto Project build tools (Poky) environment.
```
$ cd $YOCTO
$ git clone git://git.yoctoproject.org/poky.git
$ cd poky
$ git checkout $BRANCH
```  

4. Clone the Axxia meta layer. This provides meta data for building
   images for the Axxia specific board types.
```
$ cd $YOCTO/poky
$ git clone https://github.com/axxia/meta-axxia.git
$ cd meta-axxia
$ git checkout $BRANCH
```

5. The Open Embedded project provides many useful layers and packages
   such as networking. Download the Open Embedded Yocto Project hosted
   repository with the following.
```
$ cd $YOCTO/poky
$ git clone https://github.com/openembedded/meta-openembedded.git
$ cd meta-openembedded
$ git checkout $BRANCH
```  

6. Provides support for building Xen, KVM, Libvirt, and associated
   packages necessary for constructing OE-based virtualized solutions.
```
$ cd $YOCTO/poky
$ git clone https://git.yoctoproject.org/git/meta-virtualization
$ cd meta-virtualization
$ git checkout $BRANCH
```

7. The meta-intel layer is only necessary to build a Yocto
   distribution for SNR.
```
$ cd $YOCTO/poky
$ git clone git://git.yoctoproject.org/meta-intel
$ cd meta-intel
$ git checkout $BRANCH
```

8. Create the build directory. The name is optional and will default
   to 'build', however it helps to choose a name that matches the board
   type. For this example, we will use axxia.
```
$ cd $YOCTO
$ source poky/meta-axxia/axxia-env
$ source poky/oe-init-build-env axxia
```  

9. Edit the conf/bblayers.conf file  
```
   $ pwd (you should be at $YOCTO/axxia)
   $ vi conf/bblayers.conf
```  
   Edit BBLAYERS variable as follows. Replace references to $YOCTO
   below with the actual value you provided in step 1. Shell variables
   cannot be used in bblayers.conf.

   As mentioned above, meta-intel is only required by SNR.
```
   BBLAYERS ?= " \
            $YOCTO/poky/meta \
            $YOCTO/poky/meta-poky \
            $YOCTO/poky/meta-yocto \
            $YOCTO/poky/meta-yocto-bsp \
            $YOCTO/poky/meta-openembedded/meta-oe \
            $YOCTO/poky/meta-openembedded/meta-networking \
            $YOCTO/poky/meta-openembedded/meta-python \
            $YOCTO/poky/meta-virtualization \
            $YOCTO/poky/meta-intel \
            $YOCTO/poky/meta-axxia \
            "
```  

10. Edit the conf/local.conf file  
    ```
    $ vi conf/local.conf
    ```

    10.1. Depending on your processor, set these two options that
          control how much parallelism BitBake should use.
    ```
    BB_NUMBER_THREADS = "12"  
    PARALLEL_MAKE = "-j 12"
    ```

    10.2. Select a specific machine to target the build with.

    Machines are divided by architecture. By building Linux for axxiaarm 
    machine (e.g.), you will build binaries for all available ARM targets.

    * Axxia 3000 PPC Mobile & Enterprise Communication Processors
      family (Galveston and Elpaso)
      ```
      MACHINE = "axxiapowerpc"
      ```

    * Axxia 5500 ARM Mobile & Enterprise Communication Processors
      family (Amarillo)
      ```
      MACHINE = "axxiaarm"
      ```

    * Axxia 5600 and 6700 ARM Mobile & Enterprise Communication Processors
      family (Victoria and Waco).
      ```
      MACHINE = "axxiaarm64"
      ```

    * Axxia SNR Mobile & Enterprise Communication Processors family.
      ```
      MACHINE = "axxiax86-64"
      ```

    10.3. Select the Kernel to use. 

    **NOTE**: _axxiapowerpc_ is available with Linux 3.14 and 4.1<br>
              _axxiaarm_ is available with Linux 4.1 and 3.14<br>
              _axxiaarm64_ is available with Linux 4.1 and 4.9<br>
	      _axxiax86-64_ is available with Linux 4.8<br>

    Meta-axxia is able to build the kernel from 2 sources:

    * [**Yocto Project Source repositories**](http://git.yoctoproject.org)

    _for standard_
      ```
    PREFERRED_PROVIDER_virtual/kernel = "linux-yocto"
      ```

    _for preempt-rt_
      ```
    PREFERRED_PROVIDER_virtual/kernel = "linux-yocto-rt"
      ```

    Will build from Yocto repos:

    3.14: http://git.yoctoproject.org/cgit/cgit.cgi/linux-yocto-3.14

    4.1:  http://git.yoctoproject.org/cgit/cgit.cgi/linux-yocto-4.1

    4.8:  http://git.yoctoproject.org/cgit/cgit.cgi/linux-yocto-4.8

    4.9:  http://git.yoctoproject.org/cgit/cgit.cgi/linux-yocto-4.9

    * [**Private Axxia Github**](https://github.com/axxia)

    _for standard_
      ```
    PREFERRED_PROVIDER_virtual/kernel = "linux-axxia"
      ```

    _for preempt-rt_
      ```
    PREFERRED_PROVIDER_virtual/kernel = "linux-axxia-rt"
      ```

    Will build kernel from GitHub private repos:  

    3.14: [git@github.com:axxia/axxia_yocto_linux_3.14_private.git](https://github.com/axxia/axxia_yocto_linux_3.14_private)

    4.1: [git@github.com:axxia/axxia_yocto_linux_4.1_private.git](https://github.com/axxia/axxia_yocto_linux_4.1_private)

    4.8: [git@github.com:axxia/axxia_yocto_linux_4.8_private.git](https://github.com/axxia/axxia_yocto_linux_4.8_private)

    4.9: [git@github.com:axxia/axxia_yocto_linux_4.9_private.git](https://github.com/axxia/axxia_yocto_linux_4.9_private)<br><br>

    10.4. Select the kernel version:

    **NOTE**: _axxiaarm_ and _axxiaarm64_ are available with linux 4.1 and 4.9<br>
              _axxiax86_64_ is available with linux 4.8 and 4.9

    for 4.1, depending on PREFERRED_PROVIDER_virtual/kernel
      ```
    PREFERRED_VERSION_<preferred-provider> = "4.1%"
      ```

    for 4.8, depending on PREFERRED_PROVIDER_virtual/kernel
      ```
    PREFERRED_VERSION_<preferred-provider> = "4.8%"
      ```

    for 4.9, depending on PREFERRED_PROVIDER_virtual/kernel
      ```
    PREFERRED_VERSION_<preferred-provider>= "4.9%"
      ```

    **NOTE**: \<preferred-provider\> can be linux-yocto, linux-yocto-rt,
              linux-axxia, linux-axxia-rt. See  10.5.<br><br>

    10.5. Customizing the Kernel .config file  

    **NOTE**: This options are available only for linux-yocto kernel.

    When building from github, fixed defconfigs are used instead.

    When building the kernel from the Yocto repositories, the final
    .config is built using configuration fragments. Otherwise, a
    pre-built defconfig is used.  Besides the options specific to the
    standard and preempt-rt kernel, you are able to add extra kernel
    fragments by setting the following options

    * Power management scheme (axxiaarm only)  
    
    to keep the core low power when is shut down (default setting)
    ```
    POWER_MANAGEMENT = "low-power"
    ```
    to complete power down the core when is shut down
    ```
    POWER_MANAGEMENT = "full-power"
    ```
    to complete power down the core and L2 cache when is shut down    
    ```
    POWER_MANAGEMENT = "full-power-L2"
    ```

    * Big-endian or little-endian (axxiaarm only)  
    
    Little-endian is the default setting.
    ```
    BIG_ENDIAN = "no"
    ```
    Kernel will be built with CONFIG_CPU_BIG_ENDIAN enabled.
    ```
    BIG_ENDIAN = "yes"
    ```

    * Debug options (default "no")
    ```    
    DBG = "yes"
    ```

    * SMP options (default "yes")
    ```    
    SMP = "no"
    ```

    * Regression testing (default "no")
    ```    
    TESTING = "yes"
    ```

    * Chip specific options (for axxiaarm64):
    ```    
    CHIPSET = "X9" -> add X9 specific kernel options
    CHIPSET = "XLF" -> add XLF specific kernel options
    ```    

    **NOTE**: CHIPSET variable is also used for fine tuning (see 8.9) 
    and to choose the proper defconfig for Github builds (see 8.7).

    10.6. Choose proper fine tuning for each CHIPSET (kernel 4.1 only)

    As long as specfic tunes are defined, user can choose the proper 
    tune using the CHIPSET variable. Features and flags for each tune
    are defined bellow:

    - for axxiaarm:
    ```
    CHIPSET = "5500" (DEFAULT) -> default tune: cortexa15-neon
    ```
    TUNE_FEATURES = "arm armv7ve vfp neon"

    CFLAGS = "arm-poky-linux-gnueabi-gcc  -march=armv7ve -mfpu=neon -mfloat-abi=softfp 

    ```
    CHIPSET = "X9" -> default tune: cortexa57_32-crypto
    ```
    TUNE_FEATURES = "arm aarch32 neon fp-armv8 callconvention-hard crypto  cortexa57" 

    CFLAGS = "arm-poky-linux-gnueabi-gcc  -mfpu=crypto-neon-fp-armv8 -mfloat-abi=hard -mcpu=cortex-a57 -mtune=cortex-a57"

    ```
    CHIPSET = "XLF" -> default tune: cortexa53_32-crypto
    ```
    TUNE_FEATURES = "arm aarch32 neon fp-armv8 callconvention-hard crypto  cortexa53" 

    CFLAGS = "arm-poky-linux-gnueabi-gcc  -mfpu=crypto-neon-fp-armv8 -mfloat-abi=hard -mcpu=cortex-a53 -mtune=cortex-a53"

    - for axxiaarm64:
    ```
    CHIPSET = "X9" (DEFAULT) -> default tune: cortexa57_64-crypto
    ```
    TUNE_FEATURES = "aarch64 crypto cortexa57" 

    CFLAGS = "aarch64-poky-linux-gcc  -march=armv8-a+crypto -mcpu=cortex-a57+crypto -mtune=cortex-a57" 

    ```
    CHIPSET = "XLF" -> default tune: cortexa53_64-crypto
    ```
    TUNE_FEATURES = "aarch64 crypto cortexa53" 

    CFLAGS = "aarch64-poky-linux-gcc  -march=armv8-a+crypto -mcpu=cortex-a53+crypto -mtune=cortex-a53"

    **NOTE**: For ARMv8, AArch64 state, other availabe tunes are for BE with and without crypto (crypto enables olso floating point and advanced SIMD). See conf/machine/include/arm/arch-armv8a.inc 
    For ARMv8, AArch32 state, default tunes include hard float, fp-armv8 floating-point, thumb and neon extensions. Crypto, thumb and BE are optional.

    10.7. Building a 32-bit RootFS for ARMv8 based boards (4.1 kernel only):
    For ARM architecture, depending on the machine selected on step 8.2, 
    specific Kernel and RootFS are built for specific boards:
    * axxiaarm: 32-bit Kernel and Rootfs for 5500 board series which have
                ARMv7 based processors (cortex-a15)
    * axxiaarm64: 64-bit Kernel and Rootfs for 5600 board series which have
                  ARMv8 based processors (cortex-a53 for XLF board or 
                  cortex-a57 for X9 board).

    But ARMv8 architecture support both 32-bit and 64-bit instruction sets. 
    To build a 32-bit Kernel and RootFS for ARMv8, you will need to set the
    following variables in local.conf:
    ```    
    MACHINE = "axxiaarm"   # for 32-bit 
    CHIPSET = "X9"         # for 5600 boards (ARMv8)
    ```    
    If CHIPSET is not set, it will default to 5500 (ARMv7).

    **NOTE**: You can boot the resulting 32-bit RootFS with the Kernel resulting
    from an axxiaarm64 build.


    10.8. Other optional settings for saving disk space and build time:
    ```   
    DL_DIR = "/<some-shared-location>/downloads"
    SSTATE_DIR = "/<some-shared-location>/sstate-cache"
    ```

## Example: append these lines to local.conf:
```
BB_NUMBER_THREADS = "4"
PARALLEL_MAKE = "-j 4"
MACHINE = "axxiaarm64"
IMAGE_FSTYPES += "ext2"
IMAGE_FSTYPES += "tar.gz"
PREFERRED_PROVIDER_virtual/bootloader = "u-boot-axxia"
PREFERRED_PROVIDER_virtual/kernel = "linux-yocto-rt"
PREFERRED_VERSION_linux-yocto-rt = "4.1%"
DBG = "yes"
TESTING = "yes"
DL_DIR = "/<some-shared-location>/downloads"
SSTATE_DIR = "/<some-shared-location>/sstate-cache"
```

## Latest for 'axxiaarm'.

```
MACHINE = "axxiaarm"
IMAGE_FSTYPES += "ext2"
IMAGE_FSTYPES += "tar.gz"
PREFERRED_PROVIDER_virtual/bootloader = "u-boot-axxia"
PREFERRED_PROVIDER_virtual/kernel = "linux-yocto"
PREFERRED_VERSION_linux-yocto = "4.1%"
DL_DIR = "/tools/AGRreleases/yocto/jjacques/downloads"
DISTRO ?= "poky"
PACKAGE_CLASSES ?= "package_rpm"
EXTRA_IMAGE_FEATURES = "debug-tweaks"
USER_CLASSES ?= "buildstats image-mklibs image-prelink"
PATCHRESOLVE = "noop"
BB_DISKMON_DIRS = "\
    STOPTASKS,${TMPDIR},1G,100K \
    STOPTASKS,${DL_DIR},1G,100K \
    STOPTASKS,${SSTATE_DIR},1G,100K \
    STOPTASKS,/tmp,100M,100K \
    ABORT,${TMPDIR},100M,1K \
    ABORT,${DL_DIR},100M,1K \
    ABORT,${SSTATE_DIR},100M,1K \
    ABORT,/tmp,10M,1K"
PACKAGECONFIG_append_pn-qemu-native = " sdl"
PACKAGECONFIG_append_pn-nativesdk-qemu = " sdl"
ASSUME_PROVIDED += "libsdl-native"
CONF_VERSION = "1"
```

## Latest...

```
# LAYER_CONF_VERSION is increased each time build/conf/bblayers.conf
# changes incompatibly
LCONF_VERSION = "6"

BBPATH = "${TOPDIR}"
BBFILES ?= ""

BBLAYERS ?= " \
  /local/kubuilds/yocto_try_latest/poky/meta \
  /local/kubuilds/yocto_try_latest/poky/meta-yocto \
  /local/kubuilds/yocto_try_latest/poky/meta-yocto-bsp \
  /local/kubuilds/yocto_try_latest/poky/meta-oe/meta-oe \
  /local/kubuilds/yocto_try_latest/poky/meta-oe/meta-networking \
  /local/kubuilds/yocto_try_latest/poky/meta-oe/meta-python \
  /local/kubuilds/yocto_try_latest/poky/meta-intel \
  /local/kubuilds/yocto_try_latest/poky/meta-axxia \
  "
BBLAYERS_NON_REMOVABLE ?= " \
  /local/kubuilds/yocto_try_latest/poky/meta \
  /local/kubuilds/yocto_try_latest/poky/meta-yocto \
  "
```

```
BB_NUMBER_THREADS = "4"
PARALLEL_MAKE = "-j 4"
MACHINE = "axxiaarm64"
PREFERRED_VERSION_linux-yocto = "4.1%"
IMAGE_FSTYPES += "ext2"
IMAGE_FSTYPES += "ext3"
IMAGE_FSTYPES += "tar.gz"
DL_DIR = "/tools/AGRreleases/yocto/kubuilds/downloads"
DISTRO ?= "poky"
PACKAGE_CLASSES ?= "package_rpm"
EXTRA_IMAGE_FEATURES = "debug-tweaks"
USER_CLASSES ?= "buildstats image-mklibs image-prelink"
PATCHRESOLVE = "noop"
BB_DISKMON_DIRS = "\
    STOPTASKS,${TMPDIR},1G,100K \
    STOPTASKS,${DL_DIR},1G,100K \
    STOPTASKS,${SSTATE_DIR},1G,100K \
    ABORT,${TMPDIR},100M,1K \
    ABORT,${DL_DIR},100M,1K \
    ABORT,${SSTATE_DIR},100M,1K"
CONF_VERSION = "1"
```
