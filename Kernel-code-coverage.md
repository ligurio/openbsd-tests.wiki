#### OpenBSD

Build kernel with enabled [kcov(4)](https://man.openbsd.org/kcov) support:

```
- cd /usr/src/sys/arch/`uname -m`/conf/
- echo 'pseudo-device      kcov' >> GENERIC
- config -p GENERIC.MP
- cd ../compile/GENERIC.MP
- make && make install && reboot
- ./sample -v | awk '{ print $2 }' | while read a; do addr2line -e /usr/src/sys/arch/amd64/compile/GENERIC.MP.kcov/bsd.gdb $a; done
/usr/src/sys/dev/pci/drm/radeon/si.c:6314
/usr/src/sys/dev/ic/rtsx.c:1011
/usr/src/sys/dev/ic/rtsx.c:757
...
```
- download lcov http://downloads.sourceforge.net/ltp/lcov-1.13.tar.gz
- create baseline coverage data file
```lcov --no-external --capture --initial --directory . --output-file kernel_base.info```
- perform tests
- create test coverage data file
```lcov --no-external --capture --directory . --output-file kernel_test.info```
- combine baseline and test coverage data
```lcov -a app_base.info -a app_test.info --output-file kernel_total.info```
- generate HTML report:
```genhtml --prefix /usr/src/sys --ignore-errors source kernel_total.info --legend --title "commit SHA1" --output-directory=coverage-html```


Example of using kcov(4) http://cvsweb.openbsd.org/cgi-bin/cvsweb/src/regress/sys/dev/kcov/kcov.c?rev=1.1&content-type=text/x-cvsweb-markup