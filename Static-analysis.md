These static analyzers used in OpenBSD:

- C:
  - GCC (```CFLAGS+= -Wall -Werror``` enabled by default)
  - Coverity, [fixes](http://marc.info/?l=openbsd-cvs&r=1&s=coverity&q=b&w=4)
    - https://scan.coverity.com/projects/openbsd-userland
    - https://scan.coverity.com/projects/openbsd-kernel
  - scan-build (clang), [fixes](http://marc.info/?l=openbsd-cvs&w=4&r=1&s=clang&q=b)
  - cppcheck, [fixes](http://marc.info/?l=openbsd-cvs&w=4&r=1&s=cppcheck&q=b)
  - Coccinelle, [fixes](http://marc.info/?l=openbsd-cvs&w=4&r=1&s=Coccinelle&q=b)
  - Splint [fixes](https://marc.info/?l=openbsd-tech&w=2&r=1&s=splint&q=b)
  - FlexLint?
  - PVS Studio? (Discussion: https://marc.info/?l=openbsd-misc&m=153824260611795&w=2)
- Shell:
  - [shellcheck](http://www.shellcheck.net/)
- Makefile:
  - [SyMake](http://home.engineering.iastate.edu/~atamrawi/SYMake/SyMake-ICSE12-Demo.pdf), [checkmake](https://github.com/mrtazz/checkmake) ?