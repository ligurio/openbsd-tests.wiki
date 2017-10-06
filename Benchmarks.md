The idea is simple - make a microbenchmarks for critical OpenBSD parts. Right now list contains only possible parts for such benchmarks.

### Possible targets

- network
   - Packet Filter
   - packet forwarding
   - proxy
   - network routing
- filesystem operations:
   - fsync (https://github.com/hostmaster/POC_fsyncperf)
   - rm/mkdir
- memory:
   - malloc
   - free
   - mmap (https://people.freebsd.org/~jkim/mmap_test.c)
   - memcached (https://github.com/s-hironobu/mcb)
- [micro libc benchmark](https://github.com/vext01/openbsd-libc-benchmarks)
- [futex test](https://git.kernel.org/cgit/linux/kernel/git/dvhart/futextest.git)
- crypto functions (openssl speed?)

### Resources

- http://bulk.fefe.de/scalability/
- [Benchmarks, Round 2](http://bulk.fefe.de/lk2006/talk.pdf) - Linux-Kongress, 2006
- [NetBSD benchmarks](http://www.feyrer.de/NetBSD/bx/blosxom.cgi/index.front?-tags=benchmark)
- [3rd party benchmarks on OpenBSD](http://openports.se/benchmarks)
- [3rd party benchmarks on FreeBSD](https://www.freebsd.org/ports/benchmarks.html)