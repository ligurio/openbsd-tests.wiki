* Unit tests
  * [VMM unit tests](vmm-unit-tests)
  * [kvm-unit-tests](https://github.com/ligurio/kvm-unit-tests)
* sysutils/memtester, sysutils/memtest86+
* Fuzzers:
  * sysutils/crashme
  * https://github.com/rcvalle/vmmfuzzer
  * https://github.com/xoreaxeaxeax/sandsifter
  * https://github.com/jrmuizel/kemufuzzer/
* Guest OS installation tests and run ([QEMU disk images](http://wiki.qemu-project.org/Testing/System_Images), Packer?)
* OS regression testsuites ([LTP](http://wiki.qemu-project.org/Testing/LTP), FreeBSD regress)
* Operating systems quirks in hypervisor
* https://github.com/cirosantilli/x86-bare-metal-examples (https://stackoverflow.com/questions/22054578/how-to-run-a-program-without-an-operating-system)

#### References
  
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
- [Virtual machine control structure](https://github.com/LordNoteworthy/cpu-internals/blob/master/pdf/VMCS.pdf)