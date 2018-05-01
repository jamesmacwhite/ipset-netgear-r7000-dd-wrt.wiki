In order to compile the `xt_set.ko` module yourself. You'll need to have the DD-WRT source tree on a Unix/Linux based operating system and a compatible toolchain for your router. In this guide it is assumed you are interested in compiling for the Netgear R7000.

Before obtaining the DD-WRT source tree, you should install the following packages in order to compile kernel sources:

## Prerequisites 

You can adapt this for other Linux distributions such as Fedora, Arch Linux, openSUSE etc. I build on Ubuntu, so here are the Debian/Ubuntu packages required:

```
build-essential libssl-dev libncurses5-dev tar unzip gawk zlib1g-dev subversion binutils patch bzip2 flex bison gettext libc6 ccache bc
```

## Obtaining the DD-WRT source tree

Next you'll need to checkout the DD-WRT source tree via SVN to a location on your machine:

```
svn co svn://svn.dd-wrt.com/DD-WRT dd-wrt
```

This will create a folder called `dd-wrt` which will contain all the source tree of the DD-WRT project. This will checkout EVERYTHING, including kernel sources for all targets. If you want to be more selective about what kernel sources you checkout, [see this script](https://www.dd-wrt.com/wiki/index.php/Ddwrt_selective_co.sh).

## Toolchains

You'll need to have a compatible toolchain when compiling modules, so they'll be able to be loaded onto your router without an problems. Here we'll obtain the DD-WRT toolchains used for various routers and builds. We'll write and extract this to the /opt directory

```
cd /opt
wget ftp://ftp.dd-wrt.com/toolchains/toolchains.tar.xz
tar xvf toolchains.tar.xz
```

Once the toolchains have been extracted, you'll want to add the appropriate toolchain to your $PATH variable. This toolchain should work for the R7000. Adjust this if you compiling for an alternative target.

```
PATH=$PATH:/opt/toolchains/toolchain-arm_cortex-a9_gcc-6.1.0_musl-1.1.15_eabi/bin
```

## Kernel sources

Now its time to compile the `xt_set.ko` module. The kernel source you use needs to match the firmware build of your router. This can be determined by running `uname -r` via telnet or SSH or alternatively going to: `http://routerip/Status_Router.asp` and looking at the "kernel version" information. Based on this you'll need to build the module against the matching kernel source. Newer builds for the Netgear R7000 will use the `linux-4.4` kernel source, if you run an older build before the 4.4 kernel, you'll need to find the matching kernel source within `src/linux/universal`.

Assuming you'll be using the `linux-4.4` sources, follow these steps:

```
cd src/linux/universal/linux-4.4
```

Copy the `cp .config_northstar_smp` file to `.config`

```
cp .config_northstar_smp .config
```

Now edit `.config` and find `CONFIG_NETFILTER_XT_SET` and change its value to `m`. This means build as a module.

```
CONFIG_NETFILTER_XT_SET=m
```

Now you'll want to compile the module itself, to save time you can shortcut the make process and target the specific directory the source for this module is placed in:

```
make ARCH=arm modules SUBDIRS=net/netfilter
```

The `ARCH` parameter should be always be `arm` for the Netgear R7000, if you compiling for another architecture, switch this accordingly e.g. `mips` or `x86` as other examples. 

This will only compile sources within the sub directory specified, you should see output similar to this:

```
CC [M]  net/netfilter/xt_set.o
Building modules, stage 2.
LD [M]  net/netfilter/xt_set.ko
```

Once the module has been compiled you can find it at `./net/netfilter/xt_set.ko`. Copy this to a location which will allow you to upload it to your router whether that's via SCP or otherwise.

## Loading the xt_set.ko module

Once you have your custom compiled module on your router you can test it out to see if it loads into the kernel successfully.

This can be achieved via `insmod`. For testing you can store the `xt_set.ko` module on /tmp, but for actually wanting to load this module on startup i.e. permanently you will need either JFFS2 or USB storage available, [more details on this can be found here](https://github.com/jamesmacwhite/ipset-r7000-dd-wrt/blob/master/README.md)