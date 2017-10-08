The idea is simple - make a microbenchmarks for critical OpenBSD parts. Right now list contains only possible parts for such benchmarks.

### Possible targets/tests

- network
   - Packet Filter
   - packet forwarding
   - proxy
   - network routing
   - BPF perf http://repnop.org/bpf.html
- filesystem operations:
   - fsync (https://github.com/hostmaster/POC_fsyncperf)
   - rm/mkdir
   - [fsx](https://codemonkey.org.uk/projects/fsx/)
- memory:
   - malloc
   - free
   - mmap (https://people.freebsd.org/~jkim/mmap_test.c)
   - memcached (https://github.com/s-hironobu/mcb)
- [micro libc benchmark](https://github.com/vext01/openbsd-libc-benchmarks)
- crypto functions (openssl speed?)
- [postmark](http://fsbench.filesystems.org/bench/postmark-1_5.c)
- ftp://ftp.netbsd.org/pub/NetBSD/misc/gmcgarry/bench/
- https://github.com/google/benchmark
- http://repnop.org/benchmarks.html


### Resources

- [File and Storage System Benchmarking Portal](http://fsbench.filesystems.org/)
- [Benchmark Comparison of NetBSD 2.0 and FreeBSD 5.3](http://www.feyrer.de/NetBSD/gmcgarry/)  - Gregory McGarry
- [Benchmarks, Round 2](http://bulk.fefe.de/lk2006/talk.pdf) - Linux-Kongress, 2006
- [Benchmarking BSD and Linux](http://bulk.fefe.de/scalability/) - F. von Leitner 
- [feyrer.de](http://www.feyrer.de/NetBSD/bx/blosxom.cgi/index.front?-tags=benchmark)
- [3rd party benchmarks on OpenBSD](http://openports.se/benchmarks)
- [3rd party benchmarks on FreeBSD](https://www.freebsd.org/ports/benchmarks.html)
- [How not to lie with statistics: the correct way to summarize benchmark results](http://citeseerx.ist.psu.edu/viewdoc/download?rep=rep1&type=pdf&doi=10.1.1.174.8565)
- [Benchmarking network processors](http://www.da.isy.liu.se/pubs/ehliar/ehliar-ssocc2004.pdf)