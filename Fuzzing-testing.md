### OpenBSD Kernel

* syzcaller
  - [Fuzzing the OpenBSD Kernel](https://www.openbsd.org/papers/fuzz-slides.pdf)
  - [fixed bugs](https://github.com/google/syzkaller/blob/master/docs/openbsd/found_bugs.md)
  - [open bugs](https://syzkaller.appspot.com/#openbsd)
  - [How To Setup Syzcaller With OpenBSD](https://github.com/google/syzkaller/blob/master/docs/openbsd/setup.md)

### OpenBSD Userspace Components

| Name | Upstream | Fuzzing | OSS Fuzz / Fuzz Introspector |
|---|---|---|---|
| GCC | https://gcc.gnu.org/ | No | — |
| Awk | https://github.com/onetrueawk/awk | No | — |
| X.org | https://x.org/ | No | — |
| LLVM/Clang | https://github.com/llvm/llvm-project | No | — |
| Perl | https://github.com/Perl/perl5 | No | — |
| NSD | https://github.com/NLnetLabs/nsd | No | — |
| GDB | https://www.sourceware.org/gdb/current/ | No | — |
| OpenSSH | https://github.com/openssh/openssh-portable | Yes | [![Fuzz Introspector](https://oss-fuzz-build-logs.storage.googleapis.com/badges/openssh.svg)](https://introspector.oss-fuzz.com/project-profile?project=openssh) |
| Unbound | https://github.com/nlnetlabs/unbound | Yes | [![Fuzz Introspector](https://oss-fuzz-build-logs.storage.googleapis.com/badges/unbound.svg)](https://introspector.oss-fuzz.com/project-profile?project=unbound) |
| Binutils | https://sourceware.org/git/binutils-gdb.git | Yes | [![Fuzz Introspector](https://oss-fuzz-build-logs.storage.googleapis.com/badges/binutils.svg)](https://introspector.oss-fuzz.com/project-profile?project=binutils) |
| libfido2 | https://github.com/yubico/libfido2 | Yes | [![Fuzz Introspector](https://oss-fuzz-build-logs.storage.googleapis.com/badges/libfido2.svg)](https://introspector.oss-fuzz.com/project-profile?project=libfido2) |
| zlib | https://github.com/madler/zlib | Yes | [![Fuzz Introspector](https://oss-fuzz-build-logs.storage.googleapis.com/badges/zlib.svg)](https://introspector.oss-fuzz.com/project-profile?project=zlib) |
| LibreSSL | https://github.com/libressl/openbsd | Yes | [![Fuzz Introspector](https://oss-fuzz-build-logs.storage.googleapis.com/badges/libressl.svg)](https://introspector.oss-fuzz.com/project-profile?project=libressl) |
| tmux | https://github.com/tmux/tmux | Yes | [![Fuzz Introspector](https://oss-fuzz-build-logs.storage.googleapis.com/badges/tmux.svg)](https://introspector.oss-fuzz.com/project-profile?project=tmux) |
| mandoc | https://mandoc.bsd.lv/anoncvs.html | Yes | — |
| rpki-client | https://github.com/rpki-client/rpki-client-openbsd | No | — |
| OpenSMTPD | https://github.com/opensmtpd/opensmtpd | No | — |
| libexpat | https://github.com/libexpat/libexpat | Yes | [![Fuzz Introspector](https://oss-fuzz-build-logs.storage.googleapis.com/badges/expat.svg)](https://introspector.oss-fuzz.com/project-profile?project=expat) |
| libedit | https://github.com/NetBSD/src/tree/trunk/lib/libedit | — | — |
| ncurses | https://invisible-island.net/ncurses/ | — | — |
| libevent | https://github.com/libevent/libevent | Yes | [![Fuzz Introspector](https://oss-fuzz-build-logs.storage.googleapis.com/badges/libevent.svg)](https://introspector.oss-fuzz.com/project-profile?project=libevent) |
| libpcap | https://github.com/the-tcpdump-group/libpcap | Yes | [![Fuzz Introspector](https://oss-fuzz-build-logs.storage.googleapis.com/badges/libpcap.svg)](https://introspector.oss-fuzz.com/project-profile?project=libpcap) |
| libunwind (LLVM) | https://github.com/llvm/llvm-project | — | — |
| libcbor | https://github.com/PJK/libcbor | Yes | [![Fuzz Introspector](https://oss-fuzz-build-logs.storage.googleapis.com/badges/libcbor.svg)](https://introspector.oss-fuzz.com/project-profile?project=libcbor) |
| pkgconf | https://github.com/pkgconf/pkgconf | Yes | — |
| libsndio | https://github.com/ratchov/sndio | No | — |
| Flex | https://github.com/westes/flex | Yes | [![Fuzz Introspector](https://oss-fuzz-build-logs.storage.googleapis.com/badges/flex.svg)](https://introspector.oss-fuzz.com/project-profile?project=flex) |
| BIND utilities (`dig`, `host`, `nslookup`) | https://gitlab.isc.org/isc-projects/bind9 | Yes | [![Fuzz Introspector](https://oss-fuzz-build-logs.storage.googleapis.com/badges/bind9.svg)](https://introspector.oss-fuzz.com/project-profile?project=bind9) |
| tcpdump | https://github.com/the-tcpdump-group/tcpdump | — | — |
| GNU Readline | https://www.gnu.org/software/readline/ | — | — |
| GNU Texinfo | https://www.gnu.org/software/texinfo/ | — | — |
| GNU CVS | https://savannah.nongnu.org/projects/cvs | — | — |
| less | https://github.com/gwsw/less | — | — |
| unifdef | https://dotat.at/prog/unifdef/ | — | — |
| libelf (elftoolchain) | https://github.com/elftoolchain/elftoolchain | — | — |
| tzcode/tzdata (`zic`, `zdump`) | https://github.com/eggert/tz | — | — |
| OpenNTPD | https://github.com/openntpd-portable/openntpd-portable | — | — |
| OpenBGPD/OpenOSPFD | https://github.com/openbgpd/openbgpd-portable | — | — |
| OpenIKED | https://github.com/openiked/openiked-portable | — | — |
| openrsync | https://github.com/kristapsdz/openrsync | — | — |

#### Legacy / strongly forked imports

| Name | Upstream | Fuzzing | OSS Fuzz / Fuzz Introspector |
|---|---|---|---|
| nvi (`vi`) | — | — | — |
| yacc / byacc | https://invisible-island.net/byacc/ | — | — |
| mkhybrid / mkisofs | https://sourceforge.net/projects/cdrtools/ | — | — |
| patch | — | — | — |
| units | — | — | — |
| indent | — | — | — |
| mg | — | — | — |
| BSD grep | https://github.com/freebsd/freebsd-src/tree/main/usr.bin/grep | — | — |
| ISC DHCP (`dhcpd`, `dhcrelay`) | https://gitlab.isc.org/isc-projects/dhcp | — | — |
| Vixie cron | https://github.com/vixie/cron | — | — |
| pppd | https://github.com/ppp-project/ppp | — | — |
| npppd | — | — | — |
| mopd | — | — | — |
| mrouted | — | — | — |
| libkeynote | — | — | — |
| libexecinfo | https://github.com/NetBSD/src/tree/trunk/lib/libexecinfo | — | — |
| libossaudio | https://github.com/NetBSD/src/tree/trunk/lib/libossaudio | — | — |

See https://man.openbsd.org/intro.3

### Log

2026 Nov

- Unbound: https://github.com/google/oss-fuzz/pull/16562
- Unbound: https://github.com/NLnetLabs/unbound/issues/1554
- LibreSSL: https://github.com/google/oss-fuzz/pull/16570
- Unbound: https://github.com/NLnetLabs/unbound/pull/1555
- OpenSMTPD: https://github.com/OpenSMTPD/OpenSMTPD/issues/1324

2026 Dec

- tmux: https://github.com/tmux/tmux/pull/5948
- tmux: https://github.com/google/oss-fuzz/pull/16723
- openssh: https://github.com/google/oss-fuzz/pull/16726
- openssh: https://github.com/openssh/openssh-portable/pull/750
- flex: https://github.com/google/oss-fuzz/pull/16849