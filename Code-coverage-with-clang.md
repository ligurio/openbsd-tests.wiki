clang(1) says you can choose runtime lib:
```
       -rtlib=<library>
              Specify the compiler runtime library to use; supported options
              are libgcc and compiler-rt. If not specified, platform default
              will be used.

       -print-libgcc-file-name
              Print the library path for the currently used compiler runtime
              library ("libgcc.a" or "libclang_rt.builtins.*.a").
```

libcompiler_rt is in OpenBSD source tree, but without libprofile - src/lib/libcompiler_rt


You can install compiler-rt yourself from https://github.com/llvm-mirror/compiler-rt: 
```
# ls -1 /usr/local/lib/openbsd/*rt*
/usr/local/lib/openbsd/libclang_rt.builtins-i386.a
/usr/local/lib/openbsd/libclang_rt.builtins-x86_64.a
```
But it is compiled without required functions. See output of ```objdump -t /usr/local/lib/openbsd/libclang_rt.builtins-x86_64.a | grep llvm_gcda```

libgcc is still in a build: /usr/lib/gcc-lib/amd64-unknown-openbsd6.2/4.2.1/libgcov.a



```
# https://github.com/yaneurabeya/scratch/tree/master/coverage-with-shared-libs-freebsd
#
.if defined(COVERAGE)

.if ${.CURDIR} == ${BSDSRCDIR}
SKIPDIR+=       lib libexec gnu regress games sys
.endif

CFLAGS+=        --coverage # the same: -fprofile-arcs -ftest-coverage
CLEANFILES+=    *.gcov *.gcda *.gcno coverage.info

COMPILER_VERSION?="clang"

.if ${COMPILER_VERSION} == "clang"
#LDADD+=/usr/lib/libprofile_rt.a
#LDADD+=/usr/lib/gcc-lib/amd64-unknown-openbsd6.2/4.2.1/libgcov.a
#LIBS+=-lclang_rt.profile -lc
LDADD+=-lclang_rt.profile -lc
LDFLAGS+=-lclang_rt.profile -lc
.elif ${COMPILER_VERSION} == "gcc4" || ${COMPILER_VERSION} == "gcc3"
LDADD+=-lgcov
#LIBS+=-lgcov
#LDADD+=/usr/lib/gcc-lib/amd64-unknown-openbsd6.2/4.2.1/libgcov.a
.endif

get-coverage: .PHONY
        lcov --gcov-tool ${GCOV} --capture \
            --directory ${.OBJDIR} --output-file ${.OBJDIR}/coverage.info
        genhtml coverage.info --output-directory output

.endif # COVERAGE
```
- see llvm-profdata(1) and llvm-cov(1)

it is works! - ```gcc --coverage -lgcc --coverage cat.c -o cat```

```cd bin/cat; CFLAGS="--coverage -g" LDADD="-lclang_rt.profile -lc" COVERAGE=1 make```

- //LCOV_EXCL_START
- //LCOV_EXCL_STOP