### Kernel

* syzcaller: [Fuzzing the OpenBSD Kernel](https://www.openbsd.org/papers/fuzz-slides.pdf) ([fixed bugs](https://github.com/google/syzkaller/blob/master/docs/openbsd/found_bugs.md), [open bugs](https://syzkaller.appspot.com/#openbsd)), [How To Setup Syzcaller With OpenBSD](https://github.com/google/syzkaller/blob/master/docs/openbsd/setup.md)
* oss-fuzz ([bugs found by oss-fuzz](https://bugs.chromium.org/p/oss-fuzz/issues/list)):
  - [expat](https://github.com/google/oss-fuzz/tree/master/projects/expat)
  - [openssh](https://github.com/google/oss-fuzz/tree/master/projects/openssh)
  - [libressl](https://github.com/google/oss-fuzz/tree/master/projects/libressl) ([story](https://blog.doyensec.com/2020/04/08/libressl-fuzzer.html))
  - [openssl fuzz code ported to libressl](https://github.com/busterb/libressl-fuzz)

### Userspace

* [Fuzzing the OpenSSH daemon using AFL](http://www.vegardno.net/2017/03/fuzzing-openssh-daemon-using-afl.html)
* LibreSSL:
  - [LibreSSL integration with oss-fuzz](https://twitter.com/nJoyneer/status/1082585884417974272)
  - https://github.com/libressl-portable/fuzz
* Fuzzing userspace with afl https://github.com/ligurio/openbsd-tests/tree/master/tests/afl-fuzz
* https://github.com/djmdjm/openssh-fuzz-cases
* [Triforce OpenBSD Fuzzer](https://github.com/nccgroup/TriforceOpenBSDFuzzer) is a system call fuzzer, see [tech@](https://marc.info/?l=openbsd-tech&m=147794054122294&w=2)
* [regress/usr.bin/ssh/unittests/sshkey](http://bxr.su/OpenBSD/regress/usr.bin/ssh/unittests/sshkey/)
* [regress/usr.bin/ssh/unittests/test_helper](http://bxr.su/OpenBSD/regress/usr.bin/ssh/unittests/test_helper/)
* [regress/usr.bin/ssh/unittests/sshbuf](http://bxr.su/OpenBSD/regress/usr.bin/ssh/unittests/sshbuf/)
* Fixed bug found by crashme - see [patch in 2.4](https://ftp.openbsd.org/pub/OpenBSD/patches/2.4/i386/tss.patch)