## Reasons to measure code coverage

#### Optimization

GCOV identifies the sections in the code that are heavy executed, using which we’ll be able to focus on optimizing the parts of the code which are executed often.

#### Identifying dead code

Any code that got compiled but never got executed on any possible scenario can be found using GCOV. Removing such code can help in reducing the memory footprint of the program. This can be vital information for programs running on embedded platforms.

#### Reliability of testing

The coverage report can help in identifying the gaps in testing. The coverage information can be used for writing test cases to exercise the uncovered area in the code.

## How-To

- [Userspace code coverage](Userspace-code-coverage)
- [Kernel code coverage](Kernel-code-coverage) (WIP)

## Results

- OpenBSD code coverage results - https://ligurio.github.io/openbsd-tests/
- [LibreSSL](http://www.opencoverage.net/libressl/index_html/index.html)
- [OpenSSH](http://www.opencoverage.net/openssh/index_html/index.html)

## TODO

- addpromise.py works wrong with breaking lines, like http://bxr.su/OpenBSD/usr.bin/ftp/main.c#470
- ~~addpromise.py should process *.y files too (usr.bin/bc)~~
- ~~don't touch promises in pledge regression tests~~
- missed applications:
  - ~~sbin/newfs~~
  - ~~sbin/ipsecctl~~
  - ~~sbin/isakmpd~~, ~~sbin/pfctl~~
  - ~~usr.bin/cap_mkdb~~
  - ~~usr.bin/ctfdump~~
  - ~~usr.bin/cvs~~
  - ~~usr.bin/ftp~~
  - ~~usr.sbin/ldapd~~
  - ~~usr.sbin/ospfd~~
  - ~~usr.sbin/snmpd~~ ("profiling: /usr/src/usr.sbin/snmpctl/agentx.gcda: cannot open: No such file or directory")
  - ~~usr.bin/sort~~
  - bin/csh
  - usr.bin/file ("profiling: /usr/src/usr.bin/file/text.gcda: cannot open: Permission denied")
  - usr.bin/gzip (?)
  - usr.bin/ssh (failed simple connect)
  - usr.sbin/acme-client ("This tests needs a domain reachable from letsencrypt.org.")
  - usr.sbin/ifstated
  - lib/csu
  - libexec/ld.so
  - usr.sbin/bind
  - usr.sbin/nsd
  - usr.sbin/unbound
- sys/ - [Kernel code coverage](Kernel-code-coverage)
- [Do not open .gcda/.gcno files in write mode unnecessarily.](http://gcc.1065356.n8.nabble.com/Do-not-open-gcda-gcno-files-in-write-mode-unnecessarily-td604371.html)
- chroot()
- privilege separation