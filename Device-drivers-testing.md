### Statistics

- 85% kernel crashes comes from drivers ([source](http://d3s.mff.cuni.cz/seminar/download/2009-12-08-Khoroshilov-LinuxDriverVerification.pdf), slide 27)
- Statistics about errors in Linux device drivers ([source](http://www.cprover.org/dissertations/thesis-Witkowski.pdf), p. 24)
- USB drivers complexity: [quirks in Linux USB drivers](https://elixir.free-electrons.com/linux/latest/source/drivers/usb/core/quirks.c), [quirks in OpenBSD USB drivers](http://bxr.su/search?&q=quirks&project=OpenBSD&sort=relevancy)
- [Thorough Static Analysis of Device Drivers](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/eurosys2006-1.pdf): "Bugs in kernel-level device drivers cause 85% of the system crashes in the Windows XP operating system" 
- statistics https://www.usenix.org/sites/default/files/conference/protected-files/usenixsecurity17_slides_spensky.pdf p. 14

### Drivers testing tools

- [Testing Drivers without Devices: SymDrive](http://research.cs.wisc.edu/sonar/projects/symdrive/)
- Hardware:
  - [The SCSI fault injection test](https://sourceforge.net/projects/scsifaultinjtst/?source=typ_redirect)
  - [Tiny SCSI emulator](https://hackaday.io/project/18974-tiny-scsi-emulator)
  - [umap2](https://github.com/nccgroup/umap2) is USB host security assessment tool, bugs reported to the [bugs@](https://marc.info/?l=openbsd-bugs&m=147015973429632&w=2)
  - USB stack [Facedancer21](http://goodfet.sourceforge.net/hardware/facedancer21/) 
- [ddverify](http://www.cprover.org/ddverify/)
- [Formal Verification of Linux Device Drivers](http://www.cprover.org/dissertations/thesis-Witkowski.pdf)
- [DR.CHECKER : A Soundy Vulnerability Detection Tool for Linux Kernel Drivers](https://github.com/ucsb-seclab/dr_checker)

### Papers

- Model Checking Concurrent Linux Device Drivers http://www.kroening.com/papers/ase2007-ddverify.pdf
- SymDrive: Testing Drivers without Devices https://www.usenix.org/system/files/conference/osdi12/osdi12-final-4.pdf