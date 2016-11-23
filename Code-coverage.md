* Userspace

```
CFLAGS="-fprofile-arcs -ftest-coverage"
LDFLAGS="-lgcov --coverage"
gcovr --html --html-details -o coverage.html -v -g -k -r .
```