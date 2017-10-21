«If you can’t measure it, you can’t improve it» — Peter Drucker 

«Faster crap is still crap.» — [Ingo Molnar](https://lwn.net/Articles/372579/)


The idea is simple - make a set of microbenchmarks for critical OpenBSD parts.

### Possible targets/tests:

- [fsx](https://codemonkey.org.uk/projects/fsx/)
- [postmark](http://fsbench.filesystems.org/bench/postmark-1_5.c)
- ftp://ftp.netbsd.org/pub/NetBSD/misc/gmcgarry/bench/
- https://github.com/linux-test-project/ltp/tree/master/testcases/open_posix_testsuite/conformance/interfaces/mmap
- https://github.com/linux-test-project/ltp/blob/master/testcases/kernel/sched/tool/time-schedule.c
- https://github.com/linux-test-project/ltp/blob/master/testcases/open_posix_testsuite/conformance/interfaces/pthread_rwlock_init/1-1.c
- https://git.musl-libc.org/cgit/libc-bench/
- https://git.musl-libc.org/cgit/libc-testsuite/

### Resources

- [Linux MultiThreading Benchmarks](http://www.roylongbottom.org.uk/linux%20multithreading%20benchmarks.htm)
- [File and Storage System Benchmarking Portal](http://fsbench.filesystems.org/)
- [Benchmark Comparison of NetBSD 2.0 and FreeBSD 5.3](http://www.feyrer.de/NetBSD/gmcgarry/)  - Gregory McGarry
- [Benchmarks, Round 2](http://bulk.fefe.de/lk2006/talk.pdf) - Linux-Kongress, 2006
- [Benchmarking BSD and Linux](http://bulk.fefe.de/scalability/) - F. von Leitner 
- [feyrer.de](http://www.feyrer.de/NetBSD/bx/blosxom.cgi/index.front?-tags=benchmark) - posts with tag 'benchmark'
- [3rd party benchmarks on OpenBSD](http://openports.se/benchmarks)
- [3rd party benchmarks on FreeBSD](https://www.freebsd.org/ports/benchmarks.html)
- [How not to lie with statistics: the correct way to summarize benchmark results](http://citeseerx.ist.psu.edu/viewdoc/download?rep=rep1&type=pdf&doi=10.1.1.174.8565)