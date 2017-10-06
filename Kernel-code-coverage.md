NOTE: No one project don't measure code coverage on the regular basis.

#### Linux

* Work sponsored by IBM company, see [paper](http://ltp.sourceforge.net/documentation/technical_papers/gcov-ols2003.pdf)
* [Patch](http://ltp.cvs.sourceforge.net/viewvc/ltp/utils/analysis/gcov-kernel/linux-2.4.21-gcov.patch?revision=1.1&view=markup) with code coverage support

#### FreeBSD

* Patches [made](http://unix.derkeiler.com/Mailing-Lists/FreeBSD/current/2004-02/1832.html) by Jun Su (junsu_at_delphij.net) on 2004
* Patch - https://web.archive.org/web/20040814160933/http://www.arbornet.org/~junsu/gcov.diff
* kernbb sources - http://bxr.su/DragonFly/usr.sbin/kernbb/

#### OpenBSD

The idea is simple: make a patch for OpenBSD kernel, ld.script and /etc/mk.conf, customize kernbb sources to make code coverage gathering possible. Perhaps we can implement kernbb functionality in [kgmon(8)](http://man.openbsd.org/kgmon.8).

* kgmon http://bxr.su/OpenBSD/usr.sbin/kgmon/
* http://bxr.su/FreeBSD/sys/conf/ldscript.amd64

### References

- FreeBSD: 
  - https://reviews.freebsd.org/D9168
  - https://github.com/yaneurabeya/scratch/tree/master/coverage-with-shared-libs-freebsd
- [llvm-profdata](https://llvm.org/docs/CommandGuide/llvm-profdata.html)
- [Clang 6: Source-based Code Coverage](https://clang.llvm.org/docs/SourceBasedCodeCoverage.html)
- [elf(5)](http://man.openbsd.org/man5/elf.5)
- [options(4)](http://man.openbsd.org/man4/options.4)
- [addr2line(1)](http://man.openbsd.org/man1/addr2line.1)
- [OpenBSD FAQ - Building the System from Source](https://www.openbsd.org/faq/faq5.html)
- [GNU ld](https://sourceware.org/binutils/docs/ld/Output-Section-Keywords.html#Output-Section-Keywords)
- [ld(1)](http://man.openbsd.org/ld)
- [Gcov on an embedded system](http://sysrun.haifa.il.ibm.com/hrl/greps2007/papers/gcov-on-an-embedded-system.pdf)