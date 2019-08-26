* [OpenBSD's MALLOC_STATS and memory leak detection](http://www.drijf.net/malloc/)
* [malloc.conf.5](http://man.openbsd.org/malloc.conf.5)
* [mleakdetect](https://github.com/yasuoka/mleakdetect)

### How to use malloc options

OpenBSD 6.5:
```
vm.malloc_confsysctl
sysctlvm.malloc_conf=CFGJSUX
```
Will enable system-wide malloc options, works with chroot and unveil

- MALLOC_OPTIONS environment variable
- ```char *malloc_options``` variable in program

If you can’t run them all the time, at least run them with your test suite:
```MALLOC_OPTIONS=CFGJSUX ./run-tests.sh```