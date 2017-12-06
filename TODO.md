* ~~how to measure userspace code coverage with GCC~~
* ~~how to measure userspace code coverage with Clang~~
* ~~[microbenchmarks](https://github.com/ligurio/openbsd-tests/tree/master/tests/atomics)~~
* ~~setup [patchwork](https://github.com/getpatchwork/patchwork) for tech@ and run tests from it. see [example](https://patchwork.criu.org/project/criu/series/?ordering=-last_updated) (implemented by bluhm@ on http://bluhm.genua.de/regress/results/regress.html)~~
* ~~make a simple tcpdump regression test with scapy~~
* ~~describe how to run regression tests https://github.com/ligurio/openbsd-tests/wiki/How-to-run-tests~~
* ~~fuzz config parsers in daemons and other OpenBSD utilities~~
* connect missed tests to regress:
  - ~~bin/ed/test~~
  - ~~usr.bin/ctags/test~~
  - ~~lib/libssl/test~~
  - ~~lib/libkeynote/testsuite~~
  - ~~lib/libexpat/tests/~~
  - ~~usr.bin/sed/TEST~~
  - ~~usr.bin/m4/TEST~~
  - gnu/usr.bin/perl (```make -f Makefile.bsd-wrapper test```)
  - gnu/gcc/libmudflap/testsuite (Makefile.bsd-wrapper)
  - gnu/gcc/libgomp/testsuite/  (Makefile.bsd-wrapper)
  - gnu/usr.bin/binutils/gdb/testsuite  (Makefile.bsd-wrapper)
  - gnu/usr.bin/gcc/gcc/testsuite  (Makefile.bsd-wrapper)
  - lib/libstdc++/libstdc++/testsuite/  (Makefile.bsd-wrapper)
  - usr.bin/binutils-2.17/ ???
* create an config grammar generator to make config parser fuzzing more effective
* integrate with OSS-Fuzz, [results](https://oss-fuzz-build-logs.storage.googleapis.com/status.html):
  * [OpenSMTPD](https://github.com/OpenSMTPD/OpenSMTPD)
  * [LibreSSL](https://github.com/libressl-portable/portable)
  * [httpd](https://github.com/reyk/httpd)
  * [OpenNTPD](https://github.com/openntpd-portable/openntpd-openbsd)
  * [OpenIKED](https://github.com/reyk/openiked) - development of portable version is suspended
  * ~~[OpenSSH](https://github.com/google/oss-fuzz/tree/master/projects/openssh)~~
* kernel code coverage
* testenv.py: CloudStack tests executor
* check shell scripts with shellcheck
* bsd.regress.mk
  - silent mode
  - TAP support
  - PKG_REQUIRED
  - parallel mode?
  - describe missed variables in bsd.regress.mk(5): REGRESS_MAIL, REGRESS_SKIP_TARGETS
  - move staff from regress/Makefile to bsd.regress.mk