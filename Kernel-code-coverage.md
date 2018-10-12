#### How-To

- build kernel with enabled [kcov(4)](https://man.openbsd.org/kcov) support and option "-ftest-coverage"
- reboot to the new kernel and make sure it works with a sample app:
- download lcov http://downloads.sourceforge.net/ltp/lcov-1.13.tar.gz
- create baseline coverage data file:
```lcov --no-external --capture --initial --directory . --output-file kernel_base.info```
- perform regression tests
- create test coverage data file:
```./sample -v > kernel_coverage```
- ```KERNEL = $(dmesg | sed -n '2p' | cut -d':' -f2)/bsd.gdb```
- ```cat kernel_coverage | xargs -n 100 -P 10 -I % addr2line -e $KERNEL %```
- convert addr2line to test coverage data file:
```cat addr2line-output | python addr2info.py > kernel_test.info```
- combine baseline and test coverage data:
```lcov -a kernel_base.info -a kernel_test.info --output-file kernel_total.info```
- generate HTML report:
```genhtml --prefix /usr/src/sys --ignore-errors source kernel_total.info --legend --title "commit SHA1" --output-directory=coverage-html```

Example of using kcov(4) http://cvsweb.openbsd.org/cgi-bin/cvsweb/src/regress/sys/dev/kcov/kcov.c?rev=1.1&content-type=text/x-cvsweb-markup

- ```getconf ARG_MAX```
- https://gist.github.com/apsun/1e144bf7639b22ff0097171fa0f8c6b1
- __libc_start_main()