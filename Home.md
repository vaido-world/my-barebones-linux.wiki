Welcome to the my-barebones-linux wiki!

```
Makefile:932: *** "Cannot generate ORC metadata for CONFIG_UNWINDER_ORC=y, please install libelf-dev, libelf-devel or elfutils-libelf-devel".  Stop.

```

```
sudo apt-get update
sudo apt install libelf-dev
# sudo apt-get install linux-generic
```
https://askubuntu.com/questions/1070066/how-to-install-libelf-devel-or-elfutils-libelf-devel-in-ubuntu-18-04-hp-laptop-a

```
make[1]: Entering directory '/home/naudotojas/Documents/2021/my-barebones-linux-master/linux-5.0.1'
  HOSTCC  scripts/basic/fixdep
  HOSTCC  scripts/kconfig/conf.o
  HOSTCC  scripts/kconfig/confdata.o
  HOSTCC  scripts/kconfig/expr.o
  HOSTCC  scripts/kconfig/symbol.o
  HOSTCC  scripts/kconfig/preprocess.o
  LEX     scripts/kconfig/zconf.lex.c
/bin/sh: 1: flex: not found
make[2]: *** [scripts/Makefile.lib:193: scripts/kconfig/zconf.lex.c] Error 127
make[1]: *** [Makefile:538: defconfig] Error 2
make[1]: Leaving directory '/home/naudotojas/Documents/2021/my-barebones-linux-master/linux-5.0.1'

```
```
sudo apt-get install flex

```