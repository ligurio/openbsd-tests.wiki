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
- follow steps [release(8)](http://man.openbsd.org/release) and build OpenBSD userspace. One note: don't do 'make obj' to place obj files in the same directory where sources:
```
find . -name "*.c" | xargs grep pledge | perl -pi -w -e 's/rpath/rpath wpath/g;'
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