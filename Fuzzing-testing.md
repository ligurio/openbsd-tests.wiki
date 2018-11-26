### Kernel

* syzcaller: [Fuzzing the OpenBSD Kernel](https://www.openbsd.org/papers/fuzz-slides.pdf) ([bugs found by syzcaller](https://syzkaller.appspot.com/#openbsd))

### Userspace

* TODO: describe experience with afl
* https://github.com/djmdjm/openssh-fuzz-cases
* [Triforce OpenBSD Fuzzer](https://github.com/nccgroup/TriforceOpenBSDFuzzer) is a system call fuzzer, see [tech@](https://marc.info/?l=openbsd-tech&m=147794054122294&w=2)
* [regress/usr.bin/ssh/unittests/sshkey](http://bxr.su/OpenBSD/regress/usr.bin/ssh/unittests/sshkey/)
* [regress/usr.bin/ssh/unittests/test_helper](http://bxr.su/OpenBSD/regress/usr.bin/ssh/unittests/test_helper/)
* [regress/usr.bin/ssh/unittests/sshbuf](http://bxr.su/OpenBSD/regress/usr.bin/ssh/unittests/sshbuf/)
* crashme: see patch in 2.4 - https://ftp.openbsd.org/pub/OpenBSD/patches/2.4/i386/tss.patch