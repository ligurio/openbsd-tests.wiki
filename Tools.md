There is a list of tools made by 3rd parties and used in OpenBSD testing:

### Fuzzing tools

- [umap2](https://github.com/nccgroup/umap2) is USB host security assessment tool, bugs reported to the [bugs@](https://marc.info/?l=openbsd-bugs&m=147015973429632&w=2)
- [Triforce OpenBSD Fuzzer](https://github.com/nccgroup/TriforceOpenBSDFuzzer) is a system call fuzzer, see [tech@](https://marc.info/?l=openbsd-tech&m=147794054122294&w=2)
- devel/afl, see [cvs@](https://www.marc.info/?l=openbsd-cvs&r=1&s=afl&q=b&w=2)

### Static analysis

- GCC (```CFLAGS+= -Wall -Werror``` by default)
- Coverity http://marc.info/?l=openbsd-cvs&r=1&s=coverity&q=b&w=4
- Clang http://marc.info/?l=openbsd-cvs&w=4&r=1&s=clang&q=b
- cppcheck http://marc.info/?l=openbsd-cvs&w=4&r=1&s=cppcheck&q=b
- Coccinelle http://marc.info/?l=openbsd-cvs&w=4&r=1&s=Coccinelle&q=b

### Functional tests

- [smtpscript](https://github.com/OpenSMTPD/smtpscript)
- see [3rd-party-opensource-tests](https://github.com/ligurio/openbsd-tests/wiki/3rd-party-opensource-tests) ported to the OpenBSD