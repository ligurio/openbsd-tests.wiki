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
| Awk | https://github.com/onetrueawk/awk | No | — |
| X.org | — | No | — |
| LLVM/Clang | — | No | — |
| Perl | https://github.com/Perl/perl5 | No | — |
| NSD | https://github.com/nlnetlabs/nsd | No | — |
| GDB | https://www.sourceware.org/gdb/current/ | No | — |
| OpenSSH | https://github.com/openssh/openssh-portable | Yes | [Fuzz Introspector](https://introspector.oss-fuzz.com/project-profile?project=openssh) · ![badge](https://oss-fuzz-build-logs.storage.googleapis.com/badges/openssh.svg) |
| Unbound | https://github.com/nlnetlabs/unbound | Yes | [Fuzz Introspector](https://introspector.oss-fuzz.com/project-profile?project=unbound) · ![badge](https://oss-fuzz-build-logs.storage.googleapis.com/badges/unbound.svg) |
| Binutils | — | Yes | [Fuzz Introspector](https://introspector.oss-fuzz.com/project-profile?project=binutils) · ![badge](https://oss-fuzz-build-logs.storage.googleapis.com/badges/binutils.svg) |
| libfido2 | https://github.com/yubico/libfido2 | Yes | [Fuzz Introspector](https://introspector.oss-fuzz.com/project-profile?project=libfido2) · ![badge](https://oss-fuzz-build-logs.storage.googleapis.com/badges/libfido2.svg) |
| zlib | https://github.com/madler/zlib | Yes | [Fuzz Introspector](https://introspector.oss-fuzz.com/project-profile?project=zlib) · ![badge](https://oss-fuzz-build-logs.storage.googleapis.com/badges/zlib.svg) |
| LibreSSL | https://github.com/libressl/openbsd | Yes | [Fuzz Introspector](https://introspector.oss-fuzz.com/project-profile?project=libressl) · ![badge](https://oss-fuzz-build-logs.storage.googleapis.com/badges/libressl.svg) |
| tmux | https://github.com/tmux/tmux | Yes | [Fuzz Introspector](https://introspector.oss-fuzz.com/project-profile?project=tmux) · ![badge](https://oss-fuzz-build-logs.storage.googleapis.com/badges/tmux.svg) |
| mandoc | https://mandoc.bsd.lv/anoncvs.html | Yes | — |
| rpki-client | https://github.com/rpki-client/rpki-client-openbsd | No | — |
| OpenSMTPD | https://github.com/opensmtpd/opensmtpd | No | — |
| libexpat | https://github.com/libexpat/libexpat | Yes | [Fuzz Introspector](https://introspector.oss-fuzz.com/project-profile?project=expat) · ![badge](https://oss-fuzz-build-logs.storage.googleapis.com/badges/expat.svg) |
| libedit | — | — | — |
| libcurses | — | — | — |
| libevent | https://github.com/libevent/libevent | Yes | [Fuzz Introspector](https://introspector.oss-fuzz.com/project-profile?project=libevent) · ![badge](https://oss-fuzz-build-logs.storage.googleapis.com/badges/libevent.svg) |
| libpcap | https://github.com/the-tcpdump-group/libpcap | Yes | [Fuzz Introspector](https://introspector.oss-fuzz.com/project-profile?project=libpcap) · ![badge](https://oss-fuzz-build-logs.storage.googleapis.com/badges/libpcap.svg) |
| libunwind | https://github.com/libunwind/libunwind | Yes | [Fuzz Introspector](https://introspector.oss-fuzz.com/project-profile?project=libunwind) · ![badge](https://oss-fuzz-build-logs.storage.googleapis.com/badges/libunwind.svg) |
| libcbor | https://github.com/PJK/libcbor | Yes | [Fuzz Introspector](https://introspector.oss-fuzz.com/project-profile?project=libcbor) · ![badge](https://oss-fuzz-build-logs.storage.googleapis.com/badges/libcbor.svg)  |
| pkgconf | https://github.com/pkgconf/pkgconf | Yes |  |

### Log

- Unbound: https://github.com/google/oss-fuzz/pull/16562
- https://github.com/NLnetLabs/unbound/issues/1554
- LibreSSL: https://github.com/google/oss-fuzz/pull/16570