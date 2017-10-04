### Userspace

- Add configuration parameters:
```
$ cat << EOF > /etc/mk.conf
.if defined(COVERAGE)
.if ${.CURDIR} == ${BSDSRCDIR}
SKIPDIR+= lib libexec gnu regress games sys
CFLAGS+= -fprofile-arcs -ftest-coverage
LDFLAGS+= --coverage
LIBS+= -lgcov
LDADD+= -lgcov
CLEANFILES+= *.gcda *.gcno
.endif
.endif
```
- Since version 5.9 OpenBSD includes pledge() system call. It is a useful for mitigation security attacks but also it prevents collecting of code coverage data. You will get SIGABRT in testing program on attempt to run tests with it:
```
Testing suffix "/usr/bin/gcc" "xx"
===> bc
rm -f *.log t19
t1
Abort trap (core dumped)
*** Error 134 in target 'regress' (ignored)
Abort trap (core dumped)
*** Error 134 in bc (<bsd.regress.mk>:106 'regress': @echo usr.bin/bc/t1 | tee -a /dev/null /dev/null 2>&1 > /dev/null)
*** Error 1 in /usr/src/regress/usr.bin (<bsd.subdir.mk>:48 'all')
# dmesg | tail -2
tee(5031): syscall 5 "rpath"
tee(79812): syscall 5 "rpath"
Abort trap (core dumped)
#
```
- To avoid this we need to add additional promises to each program where it absent using script [addpromise.py](https://github.com/ligurio/openbsd-tests/blob/master/tools/addpromise.py). From my experience only three promises are required: wpath, rpath and cpath. We assume that ${BSDSRCDIR} is "/usr/src".
```
# find /usr/src \( -path /usr/src/gnu -o -path /usr/src/games -o -path /usr/src/regress -o -path /usr/src/sys \) -prune -o -name '*.c' -type f | while read i; do addpromise.py $i; done
```

For example cat(1) source file will look after this like:
```
diff --git a/bin/cat/cat.c b/bin/cat/cat.c
index ed28a7f44bf..9a1d17c4a2f 100644
--- a/bin/cat/cat.c
+++ b/bin/cat/cat.c
@@ -63,7 +63,7 @@ main(int argc, char *argv[])
 {
        int ch;

-       if (pledge("stdio rpath", NULL) == -1)
+       if (pledge("stdio rpath cpath wpath", NULL) == -1)
                err(1, "pledge");

        while ((ch = getopt(argc, argv, "benstuv")) != -1)
```


- Now we are ready to build a system from sources. All required steps are described in the [release(8)](http://man.openbsd.org/release). But there is one note: don't do 'make obj' because we should place obj files to the same directory where sources are place.
```
make COVERAGE=1
make install
make -C regress

make COVERAGE=1 -C lib
make install
make -C regress/lib

make COVERAGE=1 -C libexec
make install
make -C regress/libexec
```
- Now we are ready to gather code coverage information to the report. I found [gcovr](http://gcovr.com/) more useful than standard lcov utility. You can install it using pip. Then execute with following options:
```
gcovr --html --html-details --output=coverage.html --verbose --keep --print-summary --root `pwd` .
```

OpenBSD 6.0 code coverage results - https://ligurio.github.io/openbsd-tests/

* [LibreSSL](http://www.opencoverage.net/libressl/index_html/index.html)
* [OpenSSH](http://www.opencoverage.net/openssh/index_html/index.html)

### Kernel (WIP)

NOTE: No one project don't measure code coverage on the regular basis.

#### Linux

* Work sponsored by IBM company, see [paper](http://ltp.sourceforge.net/documentation/technical_papers/gcov-ols2003.pdf)
* [Patch](http://ltp.cvs.sourceforge.net/viewvc/ltp/utils/analysis/gcov-kernel/linux-2.4.21-gcov.patch?revision=1.1&view=markup) with code coverage support

#### FreeBSD

* Patches [made](http://unix.derkeiler.com/Mailing-Lists/FreeBSD/current/2004-02/1832.html) by Jun Su (junsu_at_delphij.net) on 2004
* Patch - https://web.archive.org/web/20040814160933/http://www.arbornet.org/~junsu/gcov.diff
* kernbb sources - http://bxr.su/DragonFly/usr.sbin/kernbb/

#### OpenBSD

The idea is simple: make a patch for OpenBSD kernel, ld.script and /etc/mk.conf, customize kernbb sources to make code coverage gathering possible. Perhaps we can implement kernbb functionality in [kgmon(8)](http://man.openbsd.org/kgmon.8).

* kgmon http://bxr.su/OpenBSD/usr.sbin/kgmon/
* http://bxr.su/FreeBSD/sys/conf/ldscript.amd64

### References

- FreeBSD: 
  - https://reviews.freebsd.org/D9168
  - https://github.com/yaneurabeya/scratch/tree/master/coverage-with-shared-libs-freebsd
- [llvm-profdata](https://llvm.org/docs/CommandGuide/llvm-profdata.html)
- [Clang 6: Source-based Code Coverage](https://clang.llvm.org/docs/SourceBasedCodeCoverage.html)
- [elf(5)](http://man.openbsd.org/man5/elf.5)
- [options(4)](http://man.openbsd.org/man4/options.4)
- [addr2line(1)](http://man.openbsd.org/man1/addr2line.1)
- [OpenBSD FAQ - Building the System from Source](https://www.openbsd.org/faq/faq5.html)
- [GNU ld](https://sourceware.org/binutils/docs/ld/Output-Section-Keywords.html#Output-Section-Keywords)
- [ld(1)](http://man.openbsd.org/ld)
- [Gcov on an embedded system](http://sysrun.haifa.il.ibm.com/hrl/greps2007/papers/gcov-on-an-embedded-system.pdf)