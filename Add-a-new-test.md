### Requirements for a new test

- avoid intersection with tests from [src/regress](http://cvsweb.openbsd.org/cgi-bin/cvsweb/src/regress/)
- make an independent test instead of making a wrapper on [3rd party opensource tests](https://github.com/ligurio/openbsd-tests/wiki/3rd-party-opensource-tests) (see also [discussion in misc@](http://marc.info/?l=openbsd-ports&m=139473415510474&w=2))

### Ideas for a new test

- analyze a list of the [OpenBSD specific functionality](http://www.openbsd.org/innovations.html) and focus on these components instead of widespread things
- make a focus on applications where set SUID bit
- analyze interesting cases in [bugs@](http://marc.info/?l=openbsd-bugs&r=1&w=2) and add them to regression
- analyze upcoming functionality and make tests for it:
 * https://www.openbsd.org/plus.html
 * https://www.openbsd.org/faq/current.html
 * http://ftp.openbsd.org/pub/OpenBSD/`uname -r`/Changelogs/
- review [errata](https://www.openbsd.org/errata.html) and make a tests for weak parts of OpenBSD
- review latest results of code coverage and make tests for uncovered things (see [LibreSSL](http://www.opencoverage.net/libressl/index_html/index.html), [OpenSSH](http://www.opencoverage.net/openssh/index_html/index.html))
- review OpenBSD code churn rate and make tests for the most often updated components