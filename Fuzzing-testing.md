### Kernel

* syzcaller
  - [Fuzzing the OpenBSD Kernel](https://www.openbsd.org/papers/fuzz-slides.pdf)
  - [fixed bugs](https://github.com/google/syzkaller/blob/master/docs/openbsd/found_bugs.md)
  - [open bugs](https://syzkaller.appspot.com/#openbsd)
  - [How To Setup Syzcaller With OpenBSD](https://github.com/google/syzkaller/blob/master/docs/openbsd/setup.md)

### Userspace components

* Fixed bug found by crashme - see [patch in 2.4](https://ftp.openbsd.org/pub/OpenBSD/patches/2.4/i386/tss.patch)

- GCC: no OSS Fuzz
- Awk: no OSS Fuzz
- X.org: no OSS Fuzz
- LLVM/Clang: no OSS Fuzz
- Perl: no OSS Fuzz
- NSD: no OSS Fuzz
- gdb: no OSS Fuzz
- Ncurses: no OSS Fuzz
- OpenSSH: [OSS Fuzz](https://introspector.oss-fuzz.com/project-profile?project=openssh), <img src="https://oss-fuzz-build-logs.storage.googleapis.com/badges/openssh.svg"></a>
- Unbound: [OSS Fuzz](https://introspector.oss-fuzz.com/project-profile?project=unbound), <img src="https://oss-fuzz-build-logs.storage.googleapis.com/badges/unbound.svg"></a>
- Binutils: [OSS Fuzz](https://introspector.oss-fuzz.com/project-profile?project=binutils), <img src="https://oss-fuzz-build-logs.storage.googleapis.com/badges/binutils.svg"></a>
- libfido2: [OSS Fuzz](https://introspector.oss-fuzz.com/project-profile?project=libfido2), <img src="https://oss-fuzz-build-logs.storage.googleapis.com/badges/libfido2.svg"></a>
- zlib: [OSS Fuzz](https://introspector.oss-fuzz.com/project-profile?project=zlib), <img src="https://oss-fuzz-build-logs.storage.googleapis.com/badges/zlib.svg"></a>
- LibreSSL: [OSS Fuzz](https://introspector.oss-fuzz.com/project-profile?project=libressl), <img src="https://oss-fuzz-build-logs.storage.googleapis.com/badges/libressl.svg"></a>
- tmux: [OSS Fuzz](https://introspector.oss-fuzz.com/project-profile?project=tmux), <img src="https://oss-fuzz-build-logs.storage.googleapis.com/badges/tmux.svg"></a>
- mandoc: no OSS Fuzz
- [rpki-client](https://man.openbsd.org/rpki-client): no OSS Fuzz
- [OpenSMTPD](https://www.opensmtpd.org/): no OSS Fuzz
- libexpat: [OSS Fuzz](https://introspector.oss-fuzz.com/project-profile?project=expat), <img src="https://oss-fuzz-build-logs.storage.googleapis.com/badges/expat.svg"></a>
- libedit
- libcurses
- libevent: [OSS Fuzz](https://introspector.oss-fuzz.com/project-profile?project=libevent), <img src="https://oss-fuzz-build-logs.storage.googleapis.com/badges/libevent.svg"></a>
- libpcap: [OSS Fuzz](https://introspector.oss-fuzz.com/project-profile?project=libpcap), <img src="https://oss-fuzz-build-logs.storage.googleapis.com/badges/libpcap.svg"></a>
- libunwind: [OSS Fuzz](https://introspector.oss-fuzz.com/project-profile?project=libunwind), <img src="https://oss-fuzz-build-logs.storage.googleapis.com/badges/libunwind.svg"></a>
- libcbor: [OSS Fuzz](https://introspector.oss-fuzz.com/project-profile?project=libcbor)

### Log

- Unbound: https://github.com/google/oss-fuzz/pull/16562
- https://github.com/NLnetLabs/unbound/issues/1554