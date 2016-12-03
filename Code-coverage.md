### Userspace

- add configuration parameters:
```
$ cat << EOF > /etc/mk.conf
.if defined(COVERAGE)
.if ${.CURDIR} == ${BSDSRCDIR}
SKIPDIR+= lib libexec gnu regress
CFLAGS+= -fprofile-arcs -ftest-coverage
LDFLAGS+= --coverage
LIBS+= -lgcov
.endif
.endif
```
- Since version 5.9 OpenBSD includes pledge() system call. It is a useful for mitigation security attacks but also it prevents collecting of code coverage data.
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

- follow steps [release(8)](http://man.openbsd.org/release) and build OpenBSD userspace. One note: don't do 'make obj' to place obj files in the same directory where sources:
```
make COVERAGE=1 build
make install
make regress
```
- install [gcovr](http://gcovr.com/) and gather coverage information to a single report:
```gcovr --html --html-details -o coverage.html -v -g -k -r .```

* [LibreSSL](http://www.opencoverage.net/libressl/index_html/index.html)
* [OpenSSH](http://www.opencoverage.net/openssh/index_html/index.html)

### Kernel

TODO