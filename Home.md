## Welcome to the OpenBSD QA wiki!

### Goals

Provide a comprehensive set of tests that can be used to assess the quality of the tree at any given point in time. A person responsible for release process should be able to confidently use the results of the test suite to vet a release (including betas and release candidates).

Provide a comprehensive set of tests that exercises a release on a given hardware configuration. System administrators should be able to use this right out of the box after deploying OpenBSD to a new machine to ensure the release works as advertised on their particular hardware/software combination. Of course, the release engineering team should also use this on reference hardware.

Asynchronously notify developers (e.g. by sending an email to a mailing list) of test failures.

### Topics

* [Static analysis](wiki/static-analysis)
* [API/ABI changes](wiki/ABI)
* [Resource leaks](wiki/Resource-leaks)
* Infrastructure
  * [Bug tracker](wiki/Bug-tracker)
  * [Testing environment](wiki/Testing-environment)
* Testing:
  * [How to run tests](wiki/How-to-run-tests)
  * [Device drivers testing](wiki/Device-drivers-testing)
  * [Fuzzing testing](wiki/Fuzzing-testing)
  * [Testing tools](wiki/Tools)
  * [Add a new test](wiki/Add-a-new-test)
  * [Ports testing](wiki/Ports-testing)
  * [Conformance testing](wiki/Conformance-testing)
* Metrics
  * [Cyclomatic complexity](wiki/Cyclomatic-complexity)
  * [Code coverage](wiki/Code-coverage)
  * [OpenBSD errata statistics](wiki/OpenBSD-errata-statistics)
* [References](wiki/References)
* [TODO](wiki/TODO)
* [Bugs](wiki/Bugs)