### OpenBSD Kernel

* syzcaller
  - [Fuzzing the OpenBSD Kernel](https://www.openbsd.org/papers/fuzz-slides.pdf)
  - [fixed bugs](https://github.com/google/syzkaller/blob/master/docs/openbsd/found_bugs.md)
  - [open bugs](https://syzkaller.appspot.com/#openbsd)
  - [How To Setup Syzcaller With OpenBSD](https://github.com/google/syzkaller/blob/master/docs/openbsd/setup.md)

### OpenBSD Userspace Components

| Name | Source | Fuzzing | OSS Fuzz / Fuzz Introspector |
|---|---|---|---|
| GCC | — | No | — |
| Awk | — | No | — |
| X.org | — | No | — |
| LLVM/Clang | — | No | — |
| Perl | — | No | — |
| NSD | — | No | — |
| gdb | — | No | — |
| Ncurses | — | No | — |
| OpenSSH | — | Yes | [Fuzz Introspector](https://introspector.oss-fuzz.com/project-profile?project=openssh) · ![badge](https://oss-fuzz-build-logs.storage.googleapis.com/badges/openssh.svg) |
| Unbound | — | Yes | [Fuzz Introspector](https://introspector.oss-fuzz.com/project-profile?project=unbound) · ![badge](https://oss-fuzz-build-logs.storage.googleapis.com/badges/unbound.svg) |
| Binutils | — | Yes | [Fuzz Introspector](https://introspector.oss-fuzz.com/project-profile?project=binutils) · ![badge](https://oss-fuzz-build-logs.storage.googleapis.com/badges/binutils.svg) |
| libfido2 | — | Yes | [Fuzz Introspector](https://introspector.oss-fuzz.com/project-profile?project=libfido2) · ![badge](https://oss-fuzz-build-logs.storage.googleapis.com/badges/libfido2.svg) |
| zlib | — | Yes | [Fuzz Introspector](https://introspector.oss-fuzz.com/project-profile?project=zlib) · ![badge](https://oss-fuzz-build-logs.storage.googleapis.com/badges/zlib.svg) |
| LibreSSL | — | Yes | [Fuzz Introspector](https://introspector.oss-fuzz.com/project-profile?project=libressl) · ![badge](https://oss-fuzz-build-logs.storage.googleapis.com/badges/libressl.svg) |
| tmux | — | Yes | [Fuzz Introspector](https://introspector.oss-fuzz.com/project-profile?project=tmux) · ![badge](https://oss-fuzz-build-logs.storage.googleapis.com/badges/tmux.svg) |
| mandoc | — | No | — |
| rpki-client | — | No | — |
| OpenSMTPD | — | No | — |
| libexpat | — | Yes | [Fuzz Introspector](https://introspector.oss-fuzz.com/project-profile?project=expat) · ![badge](https://oss-fuzz-build-logs.storage.googleapis.com/badges/expat.svg) |
| libedit | — | — | — |
| libcurses | — | — | — |
| libevent | — | Yes | [Fuzz Introspector](https://introspector.oss-fuzz.com/project-profile?project=libevent) · ![badge](https://oss-fuzz-build-logs.storage.googleapis.com/badges/libevent.svg) |
| libpcap | — | Yes | [Fuzz Introspector](https://introspector.oss-fuzz.com/project-profile?project=libpcap) · ![badge](https://oss-fuzz-build-logs.storage.googleapis.com/badges/libpcap.svg) |
| libunwind | — | Yes | [Fuzz Introspector](https://introspector.oss-fuzz.com/project-profile?project=libunwind) · ![badge](https://oss-fuzz-build-logs.storage.googleapis.com/badges/libunwind.svg) |
| libcbor | — | Yes | [Fuzz Introspector](https://introspector.oss-fuzz.com/project-profile?project=libcbor) · ![badge](https://oss-fuzz-build-logs.storage.googleapis.com/badges/libcbor.svg)  |

### Log

- Unbound: https://github.com/google/oss-fuzz/pull/16562
- https://github.com/NLnetLabs/unbound/issues/1554
- LibreSSL: https://github.com/google/oss-fuzz/pull/16570