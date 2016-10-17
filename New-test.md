### Requirements for a new test

- it should be not a generic tests but test for an OpenBSD specific functionality (see http://www.openbsd.org/innovations.html)
- there is no intersection with tests from [regress tests](http://cvsweb.openbsd.org/cgi-bin/cvsweb/src/regress/)
- it would be better to make an independent test instead of making a wrapper for a 3rd party tests from OpenBSD ports

### Ideas for a new test

- analyze interesting cases in [bugs@](http://marc.info/?l=openbsd-bugs&r=1&w=2) and add them to regression
- analyze [upcoming functionality](http://www.openbsd.org/plus.html) and make tests for it