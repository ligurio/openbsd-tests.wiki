### How-To

- [Userspace code coverage](Userspace-code-coverage)
- [Kernel code coverage](Kernel-code-coverage)

## Results

- OpenBSD code coverage results - https://ligurio.github.io/openbsd-tests/
- [LibreSSL](http://www.opencoverage.net/libressl/index_html/index.html)
- [OpenSSH](http://www.opencoverage.net/openssh/index_html/index.html)

### TODO

- addpromise.py works wrong with breaking lines, like http://bxr.su/OpenBSD/usr.bin/ftp/main.c#470
- addpromise.py should process *.y files too (usr.bin/bc)
- missed applications:
  - bin/csh
  - ~~sbin/newfs~~, ~~sbin/ipsecctl~~, ~~sbin/isakmpd~~, ~~sbin/pfctl~~
  - ~~usr.bin/cap_mkdb~~, ~~usr.bin/ctfdump~~, ~~usr.bin/cvs~~, usr.bin/file (profiling: /usr/src/usr.bin/file/text.gcda: cannot open: Permission denied), ~~usr.bin/ftp~~, usr.bin/gzip (?), ~~usr.bin/sort~~, usr.bin/ssh (failed simple connect), usr.sbin/vmd
  - usr.sbin/acme-client (This tests needs a domain reachable from letsencrypt.org.), usr.sbin/ifstated, ~~usr.sbin/ldapd~~, ~~usr.sbin/ospfd~~, ~~usr.sbin/snmpd~~ (profiling: /usr/src/usr.sbin/snmpctl/agentx.gcda: cannot open: No such file or directory)
  - usr.sbin/bind , usr.sbin/nsd, usr.sbin/unbound
  - lib
  - gnu
  - libexec
- sys/ - [Kernel code coverage](Kernel-code-coverage)
- don't touch promises in pledge regression tests