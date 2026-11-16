### Kernel

* syzcaller
  - [Fuzzing the OpenBSD Kernel](https://www.openbsd.org/papers/fuzz-slides.pdf)
  - [fixed bugs](https://github.com/google/syzkaller/blob/master/docs/openbsd/found_bugs.md)
  - [open bugs](https://syzkaller.appspot.com/#openbsd)
  - [How To Setup Syzcaller With OpenBSD](https://github.com/google/syzkaller/blob/master/docs/openbsd/setup.md)

### Userspace

#### 

* [Triforce OpenBSD Fuzzer](https://github.com/nccgroup/TriforceOpenBSDFuzzer) is a system call fuzzer, see [tech@](https://marc.info/?l=openbsd-tech&m=147794054122294&w=2)
* Fixed bug found by crashme - see [patch in 2.4](https://ftp.openbsd.org/pub/OpenBSD/patches/2.4/i386/tss.patch)

#### Third-party components

- GCC: no OSS Fuzz
- Awk: no OSS Fuzz
- X.org: no OSS Fuzz
- LLVM/Clang: no OSS Fuzz
- Perl: no OSS Fuzz
- NSD: no OSS Fuzz
- gdb: no OSS Fuzz
- Ncurses: no OSS Fuzz
- OpenSSH: [OSS Fuzz](https://introspector.oss-fuzz.com/project-profile?project=openssh), [source](https://github.com/google/oss-fuzz/tree/master/projects/openssh)
  * [regress/usr.bin/ssh/unittests/sshkey](http://bxr.su/OpenBSD/regress/usr.bin/ssh/unittests/sshkey/)
  * [regress/usr.bin/ssh/unittests/test_helper](http://bxr.su/OpenBSD/regress/usr.bin/ssh/unittests/test_helper/)
  * [regress/usr.bin/ssh/unittests/sshbuf](http://bxr.su/OpenBSD/regress/usr.bin/ssh/unittests/sshbuf/)
- Unbound: [OSS Fuzz](https://introspector.oss-fuzz.com/project-profile?project=unbound)
- Binutils: [OSS Fuzz](https://introspector.oss-fuzz.com/project-profile?project=binutils)
- libfido2: [OSS Fuzz](https://introspector.oss-fuzz.com/project-profile?project=libfido2), [source](https://github.com/google/oss-fuzz/tree/master/projects/libfido2)
- Expat: [OSS Fuzz](https://introspector.oss-fuzz.com/project-profile?project=expat), [source](https://github.com/google/oss-fuzz/tree/master/projects/expat)
- zlib: [OSS Fuzz](https://introspector.oss-fuzz.com/project-profile?project=zlib)
- LibreSSL: [OSS Fuzz](https://introspector.oss-fuzz.com/project-profile?project=libressl), [source](https://github.com/google/oss-fuzz/tree/master/projects/libressl)
- tmux: [OSS Fuzz](https://introspector.oss-fuzz.com/project-profile?project=tmux)