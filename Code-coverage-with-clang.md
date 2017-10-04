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