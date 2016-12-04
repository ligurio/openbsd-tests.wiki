### Userspace

- Add configuration parameters:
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
- To avoid this we need to add additional promises to each program where it absent. From my experience there are three promises required: wpath, rpath and cpath.
```
# find . -name "*.c" -type f | while read i; do addpromise.py $i; done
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

### Kernel

TODO