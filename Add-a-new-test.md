### Recommendations for a new test

- avoid intersection with a tests in the [tree](http://cvsweb.openbsd.org/cgi-bin/cvsweb/src/regress/)
- do your best to make an independent tests instead of making a wrapper around [3rd party opensource tests](https://github.com/ligurio/openbsd-tests/wiki/3rd-party-opensource-tests), OpenBSD developers [claims](http://marc.info/?l=openbsd-ports&m=139473415510474&w=2) that it is difficult to maintain tests based on 3rd party tests.

### Ideas for a new test

- analyze a list of the [OpenBSD specific functionality](http://www.openbsd.org/innovations.html) and focus on these components instead of widespread things
- make a focus on applications where set SUID bit:
```
find / -user root -perm -4000 -print
```
- analyze interesting cases in [bugs@](http://marc.info/?l=openbsd-bugs&r=1&w=2) and add them to regression
- analyze upcoming functionality and make tests for it:
 * https://www.openbsd.org/plus.html
 * https://www.openbsd.org/faq/current.html
 * http://ftp.openbsd.org/pub/OpenBSD/`uname -r`/Changelogs/
- review [errata](https://github.com/ligurio/openbsd-tests/wiki/OpenBSD-errata-statistics) and make a tests for a less reliable parts of OpenBSD
- review [latest results of code coverage](https://github.com/ligurio/openbsd-tests/wiki/Code-coverage) and make tests for  less covered parts
- review OpenBSD code churn rate and make tests for the most often updated components