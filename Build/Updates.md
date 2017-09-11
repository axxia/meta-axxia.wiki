If you already have a build and just want to rebuild to pick up the latest changes from github, follow these steps. Remember, replace \<build-name\> below with: amx5500sim, axm5500, elpaso, etc. 

```text
$ cd $YOCTO/lsi_axxia_yocto_public
$ git up
$ git checkout <latest-kernel-tag>
$ cd $YOCTO/poky
$ git up  # assuming you installed the git-up utility
$ cd meta-axxia
$ git up
$ git checkout <latest-kernel-tag>
$ cd $YOCYO
$ source poky/oe-init-build-env <build-name>
$ bitbake -c cleanall linux-yocto  # this cleans the kernel build 
$ bitbake core-image-large  # this will rebuild the kernel and the rootfs
```

***
