If you have completed the steps in [[Environment|Environment]] then
follow these steps for your first build. Your build directory should
only contain the conf/* files.

```text
$ cd $YOCTO
$ source poky/oe-init-build-env <build-name>
$ bitbake axxia-image-large
```

After the build completes, the images will be here:
```text
    $YOCTO/axxia/tmp/deploy/images/<MACHINE>

	axxia-image-large-axxiaarm64-*.ext2
	axxia-image-large-axxiaarm64-*.tar.gz
	linux.fit-*
	multi.fit-*
	fdt.fit-*
	*.dtb
```

***
