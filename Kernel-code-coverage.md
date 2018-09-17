#### OpenBSD

Build kernel with enabled [kcov](https://man.openbsd.org/kcov) support:

```
- cd /usr/src/sys/arch
- echo 'device kcov' >> GENERIC
- config GENERIC.MP
- cd ../compile/GENERIC.MP
- make && make install
- TODO
```