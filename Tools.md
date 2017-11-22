This page describes different techniques and tools aimed to improved OpenBSD quality. 
There is a list of tools made by 3rd parties and used in OpenBSD testing:

### Static analysis

- C:
  - GCC (```CFLAGS+= -Wall -Werror``` by default)
  - Coverity, [experience](http://marc.info/?l=openbsd-cvs&r=1&s=coverity&q=b&w=4)
  - scan-build (clang), [experience](http://marc.info/?l=openbsd-cvs&w=4&r=1&s=clang&q=b)
  - cppcheck, [experience](http://marc.info/?l=openbsd-cvs&w=4&r=1&s=cppcheck&q=b)
  - Coccinelle, [experience](http://marc.info/?l=openbsd-cvs&w=4&r=1&s=Coccinelle&q=b)
- Shell:
  - [shellcheck](http://www.shellcheck.net/)
- Makefile:
  - [SyMake](http://home.engineering.iastate.edu/~atamrawi/SYMake/SyMake-ICSE12-Demo.pdf), [checkmake](https://github.com/mrtazz/checkmake) ?

### Functional tests

* see [WIP ports](https://github.com/ligurio/openbsd-wip/blob/master/README.md#testing-tools)
* [devel/csmith](http://ports.su/devel/csmith)
* [devel/afl](http://ports.su/devel/afl), see [cvs@](https://www.marc.info/?l=openbsd-cvs&r=1&s=afl&q=b&w=2)
* [misc/vttest](http://ports.su/misc/vttest)
* [misc/zzuf](http://ports.su/misc/zzuf)
* [net/queryperf](http://ports.su/net/queryperf)
* [net/netrate](http://ports.su/net/netrate)
* [net/iperf](http://ports.su/net/iperf)
* [security/isic](http://ports.su/security/isic)
* [sysutils/memtester](http://ports.su/sysutils/memtester)
* [sysutils/memtest86+](http://ports.su/sysutils/memtest86+)
* [sysutils/stress](http://ports.su/sysutils/stress)
* [sysutils/torture](http://ports.su/sysutils/torture)
* [sysutils/fsstress](http://ports.su/sysutils/fsstress)
* [sysutils/iogen](http://ports.su/sysutils/iogen)
* [xenocara/app/x11perf](http://cvsweb.openbsd.org/cgi-bin/cvsweb/xenocara/app/x11perf/)
* [xenocara/app/glxgears](http://cvsweb.openbsd.org/cgi-bin/cvsweb/xenocara/app/glxgears/)
* [x11/rendercheck](http://ports.su/x11/rendercheck)
* [www/slowhttptest](http://ports.su/www/slowhttptest)
* https://github.com/mpieuchot/libpthread-regress
* [set of test suites for POSIX operating systems](https://sortix.org/os-test/)

### Fuzzing tests

* [A Genetic File, Syscall and Network Fuzzer](https://github.com/hbowden/nextgen)
* https://github.com/djmdjm/openssh-fuzz-cases
* [GLFuzz](http://www.imperialinnovations.co.uk/media/uploads/files/8213-GLFuzz-WP.pdf)
  * http://glslsandbox.com/
  * http://webglreport.com/
* [Triforce OpenBSD Fuzzer](https://github.com/nccgroup/TriforceOpenBSDFuzzer) is a system call fuzzer, see [tech@](https://marc.info/?l=openbsd-tech&m=147794054122294&w=2)
* https://git.2f30.org/fsfuzz/files.html
* afl-fuzz: [Undeadly: afl-fuzz - American Fuzzy Lop](https://www.undeadly.org/cgi?action=article&sid=20150121093259)

#### Hypervisor

* Unit tests
  * [VMM unit tests](vmm-unit-tests)
  * [kvm-unit-tests](https://github.com/ligurio/kvm-unit-tests)
* sysutils/memtester, sysutils/memtest86+
* Fuzzers:
  * sysutils/crashme
  * https://github.com/rcvalle/vmmfuzzer
  * https://github.com/xoreaxeaxeax/sandsifter
  * https://github.com/jrmuizel/kemufuzzer/
* QEMU disk images http://wiki.qemu-project.org/Testing/System_Images
* LTP http://wiki.qemu-project.org/Testing/LTP
* USB stack [Facedancer21](http://goodfet.sourceforge.net/hardware/facedancer21/)

#### Papers
  
- [KVM unit tests. Past, present, and future](https://events.linuxfoundation.org/sites/events/files/slides/kvmforum2015-drew-jones.pdf)
- [Testing the Xen Hypervisor and Linux Virtual Machines](https://www.kernel.org/doc/ols/2005/ols2005v1-pages-279-288.pdf)
- [When virtualization encounters AFL](https://www.blackhat.com/docs/eu-16/materials/eu-16-Li-When-Virtualization-Encounters-AFL-A-Portable-Virtual-Device-Fuzzing-Framework-With-AFL.pdf)
- [FrobOS is turning 10: What can you learn from a 10 year old?](https://labs.vmware.com/vmtj/frobos-is-turning-10-what-can-you-learn-from-a-10-year-old)
- [A Comparison of Software and Hardware Techniques for x86 Virtualization](https://www.vmware.com/pdf/asplos235_adams.pdf) - Keith Adams, Ole Agesen
- [Cardinal Pill Testing of System Virtual Machines](https://www.usenix.org/sites/default/files/conference/protected-files/sec14_slides_shi-hao.pdf)
- QTest https://www.linux-kvm.org/images/4/43/03x09-TestingQEMU.pdf
- [Model based tests generation for processor verification](https://www.aaai.org/Papers/IAAI/1994/IAAI94-010.pdf)
- [Model Based Test Generation for Microprocessor Architecture Validation](https://s3.amazonaws.com/academia.edu.documents/45593856/Model_Based_Test_Generation_for_Micropro20160513-2990-141d7jt.pdf?AWSAccessKeyId=AKIAIWOWYYGZ2Y53UL3A&Expires=1508167618&Signature=2bJ1G3kZKfQaJdUrSIrEz3DjeXY%3D&response-content-disposition=inline%3B%20filename%3DModel_Based_Test_Generation_for_Micropro.pdf)
- [Breaking the x86 ISA](https://github.com/xoreaxeaxeax/sandsifter/raw/master/references/domas_breaking_the_x86_isa_wp.pdf)
- [Automatic Generation of Microprocessor Test Programs](http://ieeexplore.ieee.org/abstract/document/1585554/)
- KEmufuzzer: [Testing CPU Emulators](http://roberto.greyhats.it/pubs/issta09.pdf)
- KEmufuzzer: [Testing system virtual machines](http://roberto.greyhats.it/pubs/issta10-kemufuzzer.pdf)
- KEmufuzzer: [A fistful of red-pills: How to automatically generate procedures to detect CPU emulators](http://roberto.greyhats.it/pubs/woot09.pdf)
- crashme: [An Empirical Study into the Security Exposure to Hosts of Hostile Virtualized Environments](http://taviso.decsystem.org/virtsec.pdf)
- Floating-Point Verification: [FPgen](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.68.7675&rep=rep1&type=pdf) and [fptest](https://hackage.haskell.org/package/fptest)
- https://github.com/LordNoteworthy/cpu-internals/blob/master/pdf/VMCS.pdf