### Userspace

```
cd src
CFLAGS="-fprofile-arcs -ftest-coverage"
LDFLAGS="-lgcov --coverage"
make
gcovr --html --html-details -o coverage.html -v -g -k -r .
```

see [release(8)](http://man.openbsd.org/release)

### Kernel

TODO