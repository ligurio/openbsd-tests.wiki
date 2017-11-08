## Preparation

#### Install required packages:

- cmake (to build compiler-rt)
- llvm (to build compiler-rt)
- python-2.7
- git
- py-pip (gcovr)
- pip install gcovr
- the_silver_searcher (for convenience)
- vim--no_x11 (for convenience)

```
$ cd /usr/src
$ ftp https://mirror.yandex.ru/pub/OpenBSD/6.2/src.tar.gz
$ ftp https://mirror.yandex.ru/pub/OpenBSD/6.2/sys.tar.gz
$ tar xvzf src.tar.gz
$ tar xvzf sys.tar.gz
or
CVS (https://www.openbsd.org/anoncvs.html)
or
GIT https://github.com/openbsd
```

#### /etc/mk.conf

```
COMPILER_VERSION?=clang

SKIPDIR+=       lib
SKIPDIR+=       libexec                 # there are no regress tests for these components except ld.so
SKIPDIR+=       gnu                     # code coverage of external parts is not interested
SKIPDIR+=       games                   # code coverage of games is not interested
SKIPDIR+=       sys
SKIPDIR+=       regress/lib             # added to save time on running tests
SKIPDIR+=       regress/libexec         # added to save time on running tests
SKIPDIR+=       regress/sys             # added to save time on running tests
SKIPDIR+=       usr.sbin/bind           # configure: error: C compiler cannot create executables
SKIPDIR+=       usr.sbin/nsd            # configure: error: C compiler cannot create executables
SKIPDIR+=       usr.sbin/unbound        # configure: error: C compiler cannot create executables

.if defined(COVERAGE)

CFLAGS+=        --coverage
CLEANFILES+=    *.gcov *.gcda *.gcno coverage.info

.if ${COMPILER_VERSION} == "clang"
LDADD+=         -lclang_rt.profile
LDFLAGS+=       -lclang_rt.profile
LIBS+=          -lclang_rt.profile
.elif ${COMPILER_VERSION} == "gcc4" || ${COMPILER_VERSION} == "gcc3"
LDADD+=         -lgcov
LDFLAGS+=       -lgcov
LIBS+=          -lgcov
.endif

.endif # COVERAGE

.if ${.CURDIR} == "/usr/src/regress/sbin/iked/parser" || ${.CURDIR} == "/usr/src/regress/usr.bin/mandoc/db/dbm_dump"  || ${.CURDIR} == "/usr/src/regress/lib"
LDADD+=         -lclang_rt.profile
.endif
```
#### Enhance pledge promises in a source files

Since version 5.9 OpenBSD includes pledge() system call. It is a useful for mitigation security attacks but unfortunately it prevents to collecting of code coverage data. You will get SIGABRT in a target testing binary on attempt to run tests with it:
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

To avoid such issues we need to add additional promises to each program where it absent using script [addpromise.py](https://github.com/ligurio/openbsd-tests/blob/master/tools/addpromise.py). From my experience only four promises are required: wpath, rpath, cpath and flock. We assume that ${BSDSRCDIR} is "/usr/src".
```
# find /usr/src \( -path /usr/src/gnu -o -path /usr/src/sys -o -path /usr/src/games -o -path /usr/src/regress \) -prune -o -name '*.[c,y]' -type f -exec addpromise.py {} \;
# ??? find /usr/src -name '*.[c,y]' -type f | while read i; do python addpromise.py $i; done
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

#### Clang

- unfortunately [libcompiler_rt](https://cvsweb.openbsd.org/cgi-bin/cvsweb/src/lib/libcompiler_rt/) is in OpenBSD source tree, but without required functions (libprofile)
- ```git clone https://github.com/llvm-mirror/compiler-rt```
- apply patch:
```
diff --git a/cmake/config-ix.cmake b/cmake/config-ix.cmake
index 2c395c0fe..e44e7362e 100644
--- a/cmake/config-ix.cmake
+++ b/cmake/config-ix.cmake
@@ -525,12 +525,14 @@ else()
 endif()

 if (PROFILE_SUPPORTED_ARCH AND NOT LLVM_USE_SANITIZER AND
-    OS_NAME MATCHES "Darwin|Linux|FreeBSD|Windows|Android")
+    OS_NAME MATCHES "Darwin|Linux|FreeBSD|OpenBSD|Windows|Android")
   set(COMPILER_RT_HAS_PROFILE TRUE)
 else()
   set(COMPILER_RT_HAS_PROFILE FALSE)
 endif()

+set(COMPILER_RT_HAS_PROFILE TRUE)
+
 if (COMPILER_RT_HAS_SANITIZER_COMMON AND TSAN_SUPPORTED_ARCH AND
     OS_NAME MATCHES "Darwin|Linux|FreeBSD|Android")
   set(COMPILER_RT_HAS_TSAN TRUE)
```

```
# mkdir build; cd build; cmake ../; make install
# ln -s /usr/local/lib/openbsd/libclang_rt.profile-x86_64.a /usr/lib/libclang_rt.profile.a
```

#### GCC

- create symlink for gcov library: ```ln -s /usr/lib/gcc-lib/amd64-unknown-openbsd6.2/4.2.1/libgcov.a /usr/lib/libgcov.a```
- use COMPILER_VERSION=gcc4 instead of clang

## Code coverage measurement

```
# cd /usr/src
# COVERAGE=1 COMPILER_VERSION="clang" make clean
# COVERAGE=1 COMPILER_VERSION="clang" make 2>&1 | tee build.log
# COVERAGE=1 COMPILER_VERSION="clang" make install
# ??? COVERAGE=1 COMPILER_VERSION="clang" make REGRESS_LOG=/var/log/regress-tests regress
# COVERAGE=1 COMPILER_VERSION="clang" make regression-tests 2>&1 | tee regress.log  # don't forget to install regress dependencies (https://github.com/ligurio/openbsd-tests/wiki/How-to-run-tests#how-to-run-regress-tests)
# gcovr --html --html-details --output=coverage.html --verbose --exclude-directories="regress" --print-summary --root `pwd` .
# gcovr --xml --xml-pretty --verbose --exclude-directories="regress" --print-summary --root `pwd` .
```