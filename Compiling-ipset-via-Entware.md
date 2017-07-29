Entware-ng is setup for cross-compiling various packages, so I've tended to borrow from it for ipset purposes, rather than having to setup my own cross-compiling setup. I know lazy. Alternatively you can download the source of ipset from: http://ipset.netfilter.org/install.html and cross-compile it yourself.

If you haven't already got the Entware-ng build environment, you should follow this guide first:

https://github.com/Entware-ng/Entware-ng/wiki

### Building ipset

Before running the compile command for building ipset, you'll want to make a couple of changes.

Edit your `.config` and change `CONFIG_PACKAGE_ipset`:

```
CONFIG_PACKAGE_ipset=y
```

This will build ipset as a .ipk package for easy installation.

In addition, for absolute compatibility, you might want to also edit the `package/network/utils/ipset/Makefile` and change `--with-kbuild` to the DD-WRT kernel source directory based on same sources you used for the `xt_set.ko` module, rather than using the build directory within Entware-ng.

Finally, you can then compile ipset as normal.

```
make package/ipset/compile
```

Once successful, you should have an ipk available at:

```
./bin/targets/armv7soft/generic-glibc/packages
```

You can upload this to your router and install it with `opkg`.