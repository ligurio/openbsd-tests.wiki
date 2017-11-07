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
- missed aplications: usr.bin/ssh, usr.sbin/vmd
- sys/ - [Kernel code coverage](Kernel-code-coverage)
- don't touch promises in pledge regression tests