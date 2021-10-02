Welcome to the my-barebones-linux wiki! Ubuntu 19.04 with 5.0.0 kernel Edition

```
Makefile:932: *** "Cannot generate ORC metadata for CONFIG_UNWINDER_ORC=y, please install libelf-dev, libelf-devel or elfutils-libelf-devel".  Stop.

```

```
sudo apt-get update
sudo apt install libelf-dev
# sudo apt-get install linux-generic
```
https://askubuntu.com/questions/1070066/how-to-install-libelf-devel-or-elfutils-libelf-devel-in-ubuntu-18-04-hp-laptop-a


### Had to replace and redownload newer kernel version with the same as the builder host.
```
naudotojas@naudotojas-N53SV:~/Documents/2021/my-barebones-linux-master$ make
cd linux-4.15 && make defconfig && make -j`nproc`
make[1]: Entering directory '/home/naudotojas/Documents/2021/my-barebones-linux-master/linux-4.15'
*** Default configuration is based on 'x86_64_defconfig'
#
# configuration written to .config
#
make[1]: Leaving directory '/home/naudotojas/Documents/2021/my-barebones-linux-master/linux-4.15'
make[1]: Entering directory '/home/naudotojas/Documents/2021/my-barebones-linux-master/linux-4.15'
scripts/kconfig/conf  --silentoldconfig Kconfig
  SYSTBL  arch/x86/include/generated/asm/syscalls_32.h
  SYSHDR  arch/x86/include/generated/asm/unistd_32_ia32.h
  SYSHDR  arch/x86/include/generated/asm/unistd_64_x32.h
  SYSTBL  arch/x86/include/generated/asm/syscalls_64.h
  SYSHDR  arch/x86/include/generated/uapi/asm/unistd_64.h
  SYSHDR  arch/x86/include/generated/uapi/asm/unistd_32.h
  CHK     include/config/kernel.release
  SYSHDR  arch/x86/include/generated/uapi/asm/unistd_x32.h
  WRAP    arch/x86/include/generated/uapi/asm/bpf_perf_event.h
  UPD     include/config/kernel.release
  CHK     include/generated/uapi/linux/version.h
  UPD     include/generated/uapi/linux/version.h
  DESCEND  objtool
  HOSTCC   /home/naudotojas/Documents/2021/my-barebones-linux-master/linux-4.15/tools/objtool/fixdep.o
  HOSTLD   /home/naudotojas/Documents/2021/my-barebones-linux-master/linux-4.15/tools/objtool/fixdep-in.o
  LINK     /home/naudotojas/Documents/2021/my-barebones-linux-master/linux-4.15/tools/objtool/fixdep
  GEN      /home/naudotojas/Documents/2021/my-barebones-linux-master/linux-4.15/tools/objtool/arch/x86/lib/inat-tables.c
  CC       /home/naudotojas/Documents/2021/my-barebones-linux-master/linux-4.15/tools/objtool/arch/x86/decode.o
  CC       /home/naudotojas/Documents/2021/my-barebones-linux-master/linux-4.15/tools/objtool/exec-cmd.o
  CC       /home/naudotojas/Documents/2021/my-barebones-linux-master/linux-4.15/tools/objtool/help.o
  CC       /home/naudotojas/Documents/2021/my-barebones-linux-master/linux-4.15/tools/objtool/builtin-check.o
  CC       /home/naudotojas/Documents/2021/my-barebones-linux-master/linux-4.15/tools/objtool/builtin-orc.o
  CC       /home/naudotojas/Documents/2021/my-barebones-linux-master/linux-4.15/tools/objtool/pager.o
  CC       /home/naudotojas/Documents/2021/my-barebones-linux-master/linux-4.15/tools/objtool/check.o
pager.c: In function ‘pager_preexec’:
pager.c:36:12: error: passing argument 2 to restrict-qualified parameter aliases with argument 4 [-Werror=restrict]
  select(1, &in, NULL, &in, NULL);
            ^~~        ~~~
cc1: all warnings being treated as errors
mv: cannot stat '/home/naudotojas/Documents/2021/my-barebones-linux-master/linux-4.15/tools/objtool/.pager.o.tmp': No such file or directory
make[5]: *** [/home/naudotojas/Documents/2021/my-barebones-linux-master/linux-4.15/tools/build/Makefile.build:97: /home/naudotojas/Documents/2021/my-barebones-linux-master/linux-4.15/tools/objtool/pager.o] Error 1
make[5]: *** Waiting for unfinished jobs....
make[4]: *** [Makefile:52: /home/naudotojas/Documents/2021/my-barebones-linux-master/linux-4.15/tools/objtool/libsubcmd-in.o] Error 2
make[3]: *** [Makefile:54: /home/naudotojas/Documents/2021/my-barebones-linux-master/linux-4.15/tools/objtool/libsubcmd.a] Error 2
make[3]: *** Waiting for unfinished jobs....
  CC       /home/naudotojas/Documents/2021/my-barebones-linux-master/linux-4.15/tools/objtool/orc_gen.o
  CC       /home/naudotojas/Documents/2021/my-barebones-linux-master/linux-4.15/tools/objtool/orc_dump.o
  CC       /home/naudotojas/Documents/2021/my-barebones-linux-master/linux-4.15/tools/objtool/elf.o
  LD       /home/naudotojas/Documents/2021/my-barebones-linux-master/linux-4.15/tools/objtool/arch/x86/objtool-in.o
  CC       /home/naudotojas/Documents/2021/my-barebones-linux-master/linux-4.15/tools/objtool/special.o
  CC       /home/naudotojas/Documents/2021/my-barebones-linux-master/linux-4.15/tools/objtool/objtool.o
  CC       /home/naudotojas/Documents/2021/my-barebones-linux-master/linux-4.15/tools/objtool/libstring.o
  CC       /home/naudotojas/Documents/2021/my-barebones-linux-master/linux-4.15/tools/objtool/str_error_r.o
../lib/str_error_r.c: In function ‘str_error_r’:
../lib/str_error_r.c:25:3: error: passing argument 1 to restrict-qualified parameter aliases with argument 5 [-Werror=restrict]
   snprintf(buf, buflen, "INTERNAL ERROR: strerror_r(%d, %p, %zd)=%d", errnum, buf, buflen, err);
   ^~~~~~~~
cc1: all warnings being treated as errors
mv: cannot stat '/home/naudotojas/Documents/2021/my-barebones-linux-master/linux-4.15/tools/objtool/.str_error_r.o.tmp': No such file or directory
make[4]: *** [Build:22: /home/naudotojas/Documents/2021/my-barebones-linux-master/linux-4.15/tools/objtool/str_error_r.o] Error 1
make[4]: *** Waiting for unfinished jobs....
  HOSTCC  arch/x86/tools/relocs_32.o
  HOSTCC  arch/x86/tools/relocs_64.o
  HOSTCC  arch/x86/tools/relocs_common.o
  WRAP    arch/x86/include/generated/asm/clkdev.h
  WRAP    arch/x86/include/generated/asm/dma-contiguous.h
  WRAP    arch/x86/include/generated/asm/early_ioremap.h
  WRAP    arch/x86/include/generated/asm/mcs_spinlock.h
  WRAP    arch/x86/include/generated/asm/mm-arch-hooks.h
  CHK     include/generated/utsrelease.h
  UPD     include/generated/utsrelease.h
  HOSTLD  arch/x86/tools/relocs
  HOSTCC  scripts/kallsyms
  CC      scripts/mod/empty.o
  HOSTCC  scripts/selinux/genheaders/genheaders
  HOSTCC  scripts/selinux/mdp/mdp
  HOSTCC  scripts/mod/mk_elfconfig
  CC      scripts/mod/devicetable-offsets.s
In file included from scripts/selinux/genheaders/genheaders.c:19:
./security/selinux/include/classmap.h:247:2: error: #error New address family defined, please update secclass_map.
 #error New address family defined, please update secclass_map.
  ^~~~~
In file included from scripts/selinux/mdp/mdp.c:49:
./security/selinux/include/classmap.h:247:2: error: #error New address family defined, please update secclass_map.
 #error New address family defined, please update secclass_map.
  ^~~~~
make[4]: *** [scripts/Makefile.host:90: scripts/selinux/genheaders/genheaders] Error 1
make[3]: *** [scripts/Makefile.build:575: scripts/selinux/genheaders] Error 2
make[3]: *** Waiting for unfinished jobs....
make[4]: *** [scripts/Makefile.host:90: scripts/selinux/mdp/mdp] Error 1
make[3]: *** [scripts/Makefile.build:575: scripts/selinux/mdp] Error 2
make[2]: *** [scripts/Makefile.build:575: scripts/selinux] Error 2
make[2]: *** Waiting for unfinished jobs....
  CC      kernel/bounds.s
  CHK     include/generated/timeconst.h
  CHK     scripts/mod/devicetable-offsets.h
  MKELF   scripts/mod/elfconfig.h
  UPD     include/generated/timeconst.h
  HOSTCC  scripts/mod/modpost.o
  UPD     scripts/mod/devicetable-offsets.h
  HOSTCC  scripts/mod/sumversion.o
  CHK     include/generated/bounds.h
  UPD     include/generated/bounds.h
  CC      arch/x86/kernel/asm-offsets.s
make[3]: *** [Makefile:46: /home/naudotojas/Documents/2021/my-barebones-linux-master/linux-4.15/tools/objtool/objtool-in.o] Error 2
make[2]: *** [Makefile:63: objtool] Error 2
make[1]: *** [Makefile:1634: tools/objtool] Error 2
make[1]: *** Waiting for unfinished jobs....
  HOSTCC  scripts/mod/file2alias.o
  CHK     include/generated/asm-offsets.h
  UPD     include/generated/asm-offsets.h
  CALL    scripts/checksyscalls.sh
  HOSTLD  scripts/mod/modpost
make[1]: *** [Makefile:556: scripts] Error 2
make[1]: Leaving directory '/home/naudotojas/Documents/2021/my-barebones-linux-master/linux-4.15'
make: *** [Makefile:11: vmlinuz] Error 2

```

### Flex is missing on the system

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

### Bison is missing on the system

```
  LEX     scripts/kconfig/zconf.lex.c
  YACC    scripts/kconfig/zconf.tab.h
/bin/sh: 1: bison: not found
make[2]: *** [scripts/Makefile.lib:207: scripts/kconfig/zconf.tab.h] Error 127
make[1]: *** [Makefile:538: defconfig] Error 2
make[1]: Leaving directory '/home/naudotojas/Documents/2021/my-barebones-linux-master/linux-5.0.1'

```
```
sudo apt-get install bison
```
### libssl-dev  is missing on the system

```
scripts/extract-cert.c:21:10: fatal error: openssl/bio.h: No such file or directory
 #include <openssl/bio.h>

```
```
sudo apt-get install libssl-dev 

```

### xorriso is missing on the system
```
grub-mkrescue: warning: Your xorriso doesn't support `--grub2-boot-info'. Some features are disabled. Please use xorriso 1.2.9 or later..
sudo apt-get install xorriso

```

### Remember to install QEMU x86 Emulator
```
sudo apt install qemu-system-x86
```

### Initramfs is currently not generated properly (Init not found)
```
 qemu-system-x86_64 -m 2048 -kernel vmlinuz -initrd initramfs

```
# Initramfs build targets
initramfs: initfs initfs/init
	cd initfs/ && find . | cpio -o --format=newc > ../initramfs

```

```

https://landley.net/writing/rootfs-howto.html


```
cat <<EOF > helloworld.c
#include <stdio.h>

int main(int argc, char *argv[])
{
  while (1){
    printf("Hello world\n");
    sleep(1);
  }
}
EOF
```

```
gcc -static helloworld.c -o init
```


```
cd initfs/ && find . | cpio --create --format="newc" > ../initramfs

```

```
qemu-system-x86_64 -m 2048 -kernel vmlinuz -initrd initramfs

```


### 
```
grub-mkrescue: error: `mformat` invocation failed

```
sudo apt install mtools
