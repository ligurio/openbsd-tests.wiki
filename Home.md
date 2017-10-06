## Welcome to the OpenBSD QA wiki!

### Goals

Provide a comprehensive set of tests that can be used to assess the quality of the tree at any given point in time. The release engineering team should be able to confidently use the results of the test suite to vet a release (including alphas, betas and release candidates).

Provide a comprehensive set of tests that exercises a release on a given hardware configuration. System administrators should be able to use this right out of the box after deploying OpenBSD to a new machine to ensure the release works as advertised on their particular hardware/software combination. Of course, the release engineering team should also use this on reference hardware.

Asynchronously notify developers (e.g. by sending an email to a mailing list) of test failures.

### Topics

* [Add a new test](wiki/Add-a-new-test)
* [Benchmarks](wiki/Benchmarks)
* Code coverage:
  - [Userspace code coverage](wiki/Code-coverage)
  - [Userspace code coverage with Clang](wiki/Code-coverage-with-clang)
  - [Kernel code coverage](wiki/Kernel-code-coverage)
* [Device drivers testing](wiki/Device-drivers-testing)
* [How to contribute](wiki/How-to-contribute)
* [How to run tests](wiki/How-to-run-tests)
* [OpenBSD errata statistics](wiki/OpenBSD-errata-statistics)
* [Tools](wiki/Tools)
* [Resource leaks](wiki/Resource-leaks)

* [References](wiki/References)
* [TODO](wiki/TODO)