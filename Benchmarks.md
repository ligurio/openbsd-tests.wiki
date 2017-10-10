The idea is simple - make a microbenchmarks for important OpenBSD components.

### Possible targets/tests:

- CPU
   - IPI cost
- Network
   - packet forwarding
   - network routing
   - BPF packet drop
   - BPF acquisition time (per packet)
   - Packet drop ratio with read delay
   - BPF read overhead (2 cores)
   - BPF read overhead (1 core)
   - BPF perf http://repnop.org/bpf.html
- Filesystem operations:
   - fsync (https://github.com/hostmaster/POC_fsyncperf)
   - [fsx](https://codemonkey.org.uk/projects/fsx/)
   - [postmark](http://fsbench.filesystems.org/bench/postmark-1_5.c)
- Memory:
   - malloc
   - mmap (https://people.freebsd.org/~jkim/mmap_test.c)
   - [micro libc benchmark](https://github.com/vext01/openbsd-libc-benchmarks)
- crypto functions (openssl speed?)
- ftp://ftp.netbsd.org/pub/NetBSD/misc/gmcgarry/bench/
- http://repnop.org/benchmarks.html

### Resources

- https://htor.inf.ethz.ch/publications/img/atomic-bench.pdf
- [Comparing the performance of atomic, spinlock and mutex](http://demin.ws/blog/english/2012/05/05/atomic-spinlock-mutex/)
- [Linux MultiThreading Benchmarks](http://www.roylongbottom.org.uk/linux%20multithreading%20benchmarks.htm)
- [File and Storage System Benchmarking Portal](http://fsbench.filesystems.org/)
- [Benchmark Comparison of NetBSD 2.0 and FreeBSD 5.3](http://www.feyrer.de/NetBSD/gmcgarry/)  - Gregory McGarry
- [Benchmarks, Round 2](http://bulk.fefe.de/lk2006/talk.pdf) - Linux-Kongress, 2006
- [Benchmarking BSD and Linux](http://bulk.fefe.de/scalability/) - F. von Leitner 
- [feyrer.de](http://www.feyrer.de/NetBSD/bx/blosxom.cgi/index.front?-tags=benchmark)
- [3rd party benchmarks on OpenBSD](http://openports.se/benchmarks)
- [3rd party benchmarks on FreeBSD](https://www.freebsd.org/ports/benchmarks.html)
- [How not to lie with statistics: the correct way to summarize benchmark results](http://citeseerx.ist.psu.edu/viewdoc/download?rep=rep1&type=pdf&doi=10.1.1.174.8565)
- [Benchmarking network processors](http://www.da.isy.liu.se/pubs/ehliar/ehliar-ssocc2004.pdf)