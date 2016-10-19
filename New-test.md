### Requirements for a new test

- it would be better to make a test for an [OpenBSD specific functionality](http://www.openbsd.org/innovations.html) and not a generic test
- please review existed tests in [src/regress](http://cvsweb.openbsd.org/cgi-bin/cvsweb/src/regress/) and avoid duplication
- it would be better to make an independent test instead of making a wrapper for a [3rd party tests from OpenBSD ports](https://github.com/ligurio/openbsd-tests/wiki/3rd-party-opensource-tests)

### Ideas for a new test

- analyze interesting cases in [bugs@](http://marc.info/?l=openbsd-bugs&r=1&w=2) and add them to regression
- analyze [upcoming functionality](http://www.openbsd.org/plus.html) and make tests for it
- review [errata](https://www.openbsd.org/errata.html) and make a tests for weak parts of OpenBSD
- review latest results of code coverage and make tests for uncovered things (see [LibreSSL](http://www.opencoverage.net/libressl/index_html/index.html), [OpenSSH](http://www.opencoverage.net/openssh/index_html/index.html))
- review OpenBSD code churn rate and detect the most often updated components 
- take a look a this list:
  - https://github.com/ligurio/openbsd-tests/tree/master/fuse
  - https://github.com/ligurio/openbsd-tests/blob/master/memtester/Makefile
  - https://github.com/OpenSMTPD/smtpscript
  - http://ports.su/www/slowhttptest
  - https://github.com/nccgroup/umap2
  - https://github.com/nccgroup/TriforceOpenBSDFuzzer
  - ACPI testing