# Overview

Bitbake is the build tool provided by Yocto; it is similar to using
make. There are many command line options available, but the most
basic usage is simply a single target. Before using any bitbake
commands, you must source (not execute!) the oe-init-build-env shell
script and be in the \<build\> directory.

The build name is arbitrary.  The machine name must be one of the following.

* _**axxiapowerpc**_ - Axxia 3000 PPC Mobile & Enterprise Processors family - Elpaso, Galveston
* _**axxiaarm**_ - Axxia 5500 ARM Mobile & Enterprise Processors family - Amarillo
* _**axxiaarm64**_ - Axxia 5600 ARM Mobile & Enterprise Processors family - X9, Lionfish
* _**axxiax86-64**_ - Axxia SNR Mobile & Enterprise Communication Processors family

NOTE: Machines are divided by architecture. By building Linux for axxiaarm 
machine (e.g.), you will build binaries for all available ARM targets. 

As described in the previous section, [[Environment|Environment]],
conf/bblayers.conf and conf/local.conf should be updated before
running bitbake.

```
$ source $YOCTO/poky/oe-init-build-env <build-name>
$ bitbake <target-name>
```

# Available Targets

<dl>
	<dt>axxia-image-small</dt>
	<dd>
		A small image used in simulation, flash, or as a ram disk.
        Should be sufficient to use the RTE.
	</dd>
	<dt>axxia-image-sim</dt>
	<dd>
		An image used in simulation.
	</dd>
	<dt>axxia-image-large</dt>
	<dd>
		A more complete image.
	</dd>
	<dt>axxia-image-large-sdk</dt>
	<dd>
		Image that includes everything within axxia-image-large plus meta-toolchain, development headers and libraries to form a standalone SDK.
	</dd>
	<dt>bitbake linux-yocto</dt>
	<dd>
		Build just the standard Linux kernel, whith no preempt options, using Yocto repository.
	</dd>
	<dt>bitbake linux-yocto-rt</dt>
	<dd>
		Build just the preempt/real-time Linux kernel, using Yocto repository.
	</dd>
	</dd>
	<dt>bitbake linux-axxia</dt>
	<dd>
		Build just the standard Linux kernel, whith no preempt options, using Github repository.
	</dd>
	<dt>bitbake linux-axxia-rt</dt>
	<dd>
		Build just the preempt/real-time Linux kernel, using Github repository.
	</dd>
</dl>

Add "-c <task> <target>" to do part of the build, "-c listtasks
<target>" will show the tasks associated with that target.  As an
example, use "bitbake -c cleanall linux-yocto" to force a full rebuild
(including re-cloning) the kernel.

"-f" will force the tasks to be run, even if they aren't necessary.

To see all tasks available for a target, run

```text
$ bitbake <target> -c listtasks
```

A more complete description of bitbake options is available as follows.

```text
$ bitbake --help
```

For even more documentation, see the following.

[Yocto Project Documentation](https://www.yoctoproject.org/documentation/current)

# Images generated:

* \<image type\>-\<machine name\>.ext2 (rootfs in EXT2 format)
* \<image type\>-\<machine name\>.tar.gz (rootfs in tar+GZIP format)
* modules-\<machine name\>.tgz (modules in tar+GZIP format)
* zImage and zImage-\<machine name\> (Linux Kernel binary, in u-boot wrapped 
format)
NOTE: For axxiaarm64, only Image files are generated, instead of zImage.
      Use mkimage to convert them to zImage format. 
* \<target name\>.dtb
* FIT images, 3 types:
	* fdt.fit-\<target name\> (DTB in fit image format)
	* linux.fit-\<target name\> (Kernel binary in fit image format)
	* multi.fit-\<target name\> (Kernel binary + DTB in fit image format)
* \<image type\>-\<machine name>.hddimg (rootfs in hddimg format - axxiaarmx86-64)
* \<image type\>-\<machine name>.wic (rootfs in wic format - axxiaarmx86-64)

# An Example

To build Linux and the file system images, and create a script to
install the tools, do the following.

```text
$ bitbake axxia-image-small ; bitbake axxia-image-small -c populate_sdk
$ bitbake axxia-image-sim ; bitbake axxia-image-sim -c populate_sdk
$ bitbake axxia-image-large ; bitbake axxia-image-large -c populate_sdk
$ bitbake axxia-image-large-sdk ; bitbake axxia-image-large-sdk -c populate_sdk
```
