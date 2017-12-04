#### OpenBSD

```
$ cd /usr/src
$ patch -p1 < coverage.patch
$ cd /sys/arch/$(machine)/conf
$ cp GENERIC COVERAGE
$ config COVERAGE
$ cd ../compile/COVERAGE
$ make COVERAGE=1
```
####### TODO

* compile kernel with code coverage support
* fix ld.script
* support extracting of code coverage from running kernel with [kgmon(8)](http://man.openbsd.org/kgmon.8) or kernbb
* http://bxr.su/FreeBSD/sys/conf/ldscript.amd64
* https://gcc.gnu.org/onlinedocs/gcc-3.0.4/gcc/Profiling.html

#### FreeBSD

* Support was [added](http://unix.derkeiler.com/Mailing-Lists/FreeBSD/current/2004-02/1832.html) to the kernel in 2004 by Jun Su (junsu_at_delphij.net)
* Patch - https://web.archive.org/web/20040814160933/http://www.arbornet.org/~junsu/gcov.diff
* Userspace support was implemented by Poul-Henning Kamp in a [kernbb](http://bxr.su/DragonFly/usr.sbin/kernbb/)

#### Linux

* Kernel support was sponsored by IBM Linux Technology Center. See paper ["Improving the Linux Test Project with Kernel Code Coverage Analysis"](http://ltp.sourceforge.net/documentation/technical_papers/gcov-ols2003.pdf)
* [Gcov on an embedded system](http://sysrun.haifa.il.ibm.com/hrl/greps2007/papers/gcov-on-an-embedded-system.pdf)
* [Patch](http://ltp.cvs.sourceforge.net/viewvc/ltp/utils/analysis/gcov-kernel/linux-2.4.21-gcov.patch?revision=1.1&view=markup) with code coverage support in a Linux kernel