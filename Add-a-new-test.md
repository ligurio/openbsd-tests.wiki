### Requirements for a new test

- avoid intersection with tests from [src/regress](http://cvsweb.openbsd.org/cgi-bin/cvsweb/src/regress/)
- make an independent test instead of making a wrapper on [3rd party opensource tests](https://github.com/ligurio/openbsd-tests/wiki/3rd-party-opensource-tests)

### Ideas for a new test

- analyze a list of the [OpenBSD specific functionality](http://www.openbsd.org/innovations.html) and focus on these components instead of widespread things
- analyze interesting cases in [bugs@](http://marc.info/?l=openbsd-bugs&r=1&w=2) and add them to regression
- analyze [upcoming functionality](http://www.openbsd.org/plus.html) and make tests for it
- review [errata](https://www.openbsd.org/errata.html) and make a tests for weak parts of OpenBSD
- review latest results of code coverage and make tests for uncovered things (see [LibreSSL](http://www.opencoverage.net/libressl/index_html/index.html), [OpenSSH](http://www.opencoverage.net/openssh/index_html/index.html))
- review OpenBSD code churn rate and make tests for the most often updated components 
- take a look a this list:
  - fusexmp.c
  - https://github.com/OpenSMTPD/smtpscript
  - http://ports.su/www/slowhttptest
  - https://github.com/nccgroup/umap2
  - https://github.com/nccgroup/TriforceOpenBSDFuzzer
  - ACPI testing