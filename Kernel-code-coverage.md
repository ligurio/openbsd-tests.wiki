#### OpenBSD

Build kernel with enabled [kcov](https://man.openbsd.org/kcov) support:

```
- cd /usr/src/sys/arch
- echo 'pseudo-device      kcov' >> GENERIC
- config -p GENERIC.MP
- cd ../compile/GENERIC.MP
- make && make install
```

Example of using kcov(4) http://cvsweb.openbsd.org/cgi-bin/cvsweb/src/regress/sys/dev/kcov/kcov.c?rev=1.1&content-type=text/x-cvsweb-markup