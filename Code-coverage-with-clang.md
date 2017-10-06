```
.if defined(COVERAGE)                                  

#.if ${.CURDIR} == ${BSDSRCDIR}
.if ${.CURDIR} == "/usr/src/src"
SKIPDIR+=       lib libexec gnu regress games sys
SKIPDIR+=       usr.sbin/bind usr.sbin/nsd usr.sbin/unbound
.endif

# -fprofile-arcs -ftest-coverage
# -fprofile-instr-generate -fcoverage-mapping
CFLAGS+=        --coverage
CLEANFILES+=    *.gcov *.gcda *.gcno coverage.info

COMPILER_VERSION?="clang"

LDADD+=         -lclang_rt.profile -lc
LDFLAGS+=       -lclang_rt.profile -lc
LIBS+=          -lclang_rt.profile -lc

.if ${COMPILER_VERSION} == "clang"
LDADD+=         -lclang_rt.profile -lc
LDFLAGS+=       -lclang_rt.profile -lc
LIBS+=          -lclang_rt.profile -lc
.elif ${COMPILER_VERSION} == "gcc4" || ${COMPILER_VERSION} == "gcc3"
LDADD+=         -lgcov
LDFLAGS+=       -lgcov
LIBS+=          -lgcov
.endif

get-coverage: .PHONY
        lcov --gcov-tool ${GCOV} --capture \
            --directory ${.OBJDIR} --output-file ${.OBJDIR}/coverage.info
        genhtml coverage.info --output-directory output

.endif # COVERAGE
```


- works! - ```gcc --coverage -lgcc --coverage cat.c -o cat```
- lcov marks: LCOV_EXCL_START and LCOV_EXCL_STOP

### Clang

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
- ```mkdir build; cd build; cmake ../; make install```
- ```ln -s /usr/local/lib/openbsd/libclang_rt.profile-x86_64.a /usr/lib/libclang_rt.profile.a```
- ```cd /usr/src; COMPILER_VERSION=clang COVERAGE=1 make```
- ```gcovr -v -r . --html --html-details --gcov-executable="llvm-cov gcov" -o coverage.html```

### GCC

- continue to use gcc library: ```ln -s /usr/lib/gcc-lib/amd64-unknown-openbsd6.2/4.2.1/libgcov.a /usr/lib/libgcov.a```
- ```COMPILER_VERSION=gcc4 COVERAGE=1 make```


### Resources

- https://github.com/yaneurabeya/scratch/tree/master/coverage-with-shared-libs-freebsd
- See llvm-profdata(1) and llvm-cov(1)