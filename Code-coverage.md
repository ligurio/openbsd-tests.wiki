### Userspace

- Add configuration parameters:
```
$ cat << EOF > /etc/mk.conf
# http://www.vniigim.ru/~andr/openbsd/docs/howto-mkconf.html

.if defined(COVERAGE)
.if ${.CURDIR} == ${BSDSRCDIR}
SKIPDIR+= lib libexec gnu regress
CFLAGS+= -fprofile-arcs -ftest-coverage
LDFLAGS+= --coverage
LIBS+= -lgcov
DPADD+= -lgcov
LDADD+= -lgcov
# https://gcc.gnu.org/onlinedocs/gcc/Gcov-Data-Files.html
CLEANFILES+= *.gcda *.gcno
.endif
.endif

COVERAGE_SKIP_TARGETS?= lib libexec gnu regress
.if defined(COVERAGE)
.if ${.CURDIR} == ${BSDSRCDIR}
        @for entry in ${COVERAGE_SKIP_TARGETS}; do \
                set -e; if ${.CURDIR} != ${BSDSRCDIR}/$${entry}; then \
                        CFLAGS+= -fprofile-arcs -ftest-coverage \
                        FLAGS+= --coverage \
                fi; \
        done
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
- To avoid this we need to add additional promises to each program where it absent. From my experience there are three promises required: wpath, rpath and cpath. We assume that ${BSDSRCDIR} is "/usr/src".
```
# find /usr/src -name "*.c" -type f \( -path gnu -o -path lib \) -prune -o | while read i; do addpromise.py $i; done
```
- Now we are ready to build a system from sources. All required steps are described in the [release(8)](http://man.openbsd.org/release). But there is one note: don't do 'make obj' because we should place obj files to the same directory where sources are place.
```
make COVERAGE=1 build
make install
make regress
make -c usr.sbin/ssh/unittests
make -c gnu/gcc/testsuite
```
- Now we are ready to gather code coverage information to the report. I found [gcovr](http://gcovr.com/) more useful than standard lcov utility. You can install it using pip. Then execute with following options:
```
gcovr --html --html-details --output=coverage.html --verbose --keep --print-summary --root /usr/src/usr.bin/ .
```

* [LibreSSL](http://www.opencoverage.net/libressl/index_html/index.html)
* [OpenSSH](http://www.opencoverage.net/openssh/index_html/index.html)

### Kernel (WIP)

NOTE: No one project don't measure code coverage on the regular basis.

#### Linux

* Work sponsored by IBM company, see http://ltp.sourceforge.net/documentation/technical_papers/gcov-ols2003.pdf
* Patch - http://ltp.cvs.sourceforge.net/viewvc/ltp/utils/analysis/gcov-kernel/linux-2.4.21-gcov.patch?revision=1.1&view=markup

#### FreeBSD

* Patches [made](http://unix.derkeiler.com/Mailing-Lists/FreeBSD/current/2004-02/1832.html) by Jun Su (junsu_at_delphij.net) on 2004
* Patch - https://web.archive.org/web/20040814160933/http://www.arbornet.org/~junsu/gcov.diff
* http://sysrun.haifa.il.ibm.com/hrl/greps2007/papers/gcov-on-an-embedded-system.pdf
* kernbb sources - http://bxr.su/DragonFly/usr.sbin/kernbb/

#### OpenBSD

* WIP patch - https://bronevichok.ru/trash/gcov.diff
* http://stackoverflow.com/posts/19583205/revisions
* ld.script - https://sourceware.org/binutils/docs/ld/Output-Section-Keywords.html#Output-Section-Keywords

[elf(5)](http://man.openbsd.org/man5/elf.5), [options(4)](http://man.openbsd.org/man4/options.4), [addr2line(1)](http://man.openbsd.org/man1/addr2line.1)

- The idea is simple: make a patch for OpenBSD kernel, ld.script and /etc/mk.conf, customize kernbb sources to make code coverage gathering possible. Perhaps we can implement kernbb functionality in [kgmon(8)](http://man.openbsd.org/kgmon.8).
- Build a custom kernel https://www.openbsd.org/faq/faq5.html
```
$ COPTS="-fprofile-arcs -ftest-coverage -O0" make
CLAGS += ($CFLAGS $LPROF_FLAGS)
```
where LPROF_FLAGS is "-fprofile-arcs -ftest-coverage"
If you only want to gcov some file, for example, kern_proc.c. After a 
normal compiling, delete kern_proc.o. Then set the above compile option, and run make again. 