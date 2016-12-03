### Userspace

- add options to the /etc/mk.conf
```
$ cat << EOF > /etc/mk.conf
.if ${.CURDIR} == ${BSDSRCDIR}
SKIPDIR+= libc
SKIPDIR+= libedit
SKIPDIR+= csu
CFLAGS+= -fprofile-arcs -ftest-coverage
LDFLAGS+= --coverage
.endif
EOF
```
- follow steps [release(8)](http://man.openbsd.org/release) and build OpenBSD userspace. One note: don't do 'make obj' to place obj files in the same directory where sources
- install [gcovr](http://gcovr.com/) and gather coverage information to a single report:
```gcovr --html --html-details -o coverage.html -v -g -k -r .```

* [LibreSSL](http://www.opencoverage.net/libressl/index_html/index.html)
* [OpenSSH](http://www.opencoverage.net/openssh/index_html/index.html)

### Kernel

TODO