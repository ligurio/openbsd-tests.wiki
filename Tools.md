This page describes different techniques and tools aimed to improved OpenBSD quality. 
There is a list of tools made by 3rd parties and used in OpenBSD testing:

### Static analysis

- GCC (```CFLAGS+= -Wall -Werror``` by default)
- Coverity, [experience](http://marc.info/?l=openbsd-cvs&r=1&s=coverity&q=b&w=4)
- scan-build (clang), [experience](http://marc.info/?l=openbsd-cvs&w=4&r=1&s=clang&q=b)
<details> 
  <summary>scan-build script</summary>

```
#!/bin/sh
#dir_name=bulk-scan-`date "+%Y-%m-%d-%H.%M.%S"`
dir_name=/tmp/bulk-scan
mkdir ${dir_name}

doas rm -rf /usr/obj/*
cd /usr/src
make obj

for x in /usr/src/bin/!(CVS|Makefile*) \
	/usr/src/sbin/!(CVS|Makefile*) \
	/usr/src/usr.bin/!(CVS|Makefile*) \
	/usr/src/usr.sbin/!(CVS|Makefile*)
do
	cd $x
	if [[ $? -ne 0 ]]; then
		continue
	fi
	path=`echo $x | awk '{ print substr($0, 9) }'`
	make clean
	mkdir -p ${dir_name}${path}
	scan-build -disable-checker deadcode.DeadStores \
		   -disable-checker core.NullDereference \
		   -disable-checker unix.API \
		   -disable-checker security.insecureAPI.mktemp \
		   -o ${dir_name}${path} make -j2
done

find $dir_name -empty -type d | xargs rmdir
```

</details>


- cppcheck, [experience](http://marc.info/?l=openbsd-cvs&w=4&r=1&s=cppcheck&q=b)
- Coccinelle, [experience](http://marc.info/?l=openbsd-cvs&w=4&r=1&s=Coccinelle&q=b)

### Benchmarks

* See benchmarks [ported](http://ports.su/benchmarks) to OpenBSD.
* [File and Storage System Benchmarking Portal](http://fsbench.filesystems.org/)

### Functional tests

#### Network subsystem

* [net/queryperf](http://ports.su/net/queryperf)
* [net/netrate](http://ports.su/net/netrate)
* [security/isic](http://ports.su/security/isic)
* [net/iperf](http://ports.su/net/iperf)
* TODO [packetdrill](https://github.com/google/packetdrill)
* TODO https://github.com/shivrai/TCP-IP-Regression-TestSuite

* [BPF and formal verification](https://www.sccs.swarthmore.edu/users/16/mmcconv1/pl-reflection.html), [source code](https://github.com/mmcco/Verified-BPF)

#### Storage subsystem

* [sysutils/fsstress](http://ports.su/sysutils/fsstress)
* [sysutils/iogen](http://ports.su/sysutils/iogen)
* [NFS tests](http://linux-nfs.org/wiki/index.php/NFStest) [WIP](https://github.com/jasperla/openbsd-wip/blob/master/sysutils/nfstest/Makefile)
* [fsx](http://codemonkey.org.uk/projects/fsx/) [WIP](https://github.com/jasperla/openbsd-wip/tree/master/sysutils/fsx)
* [postmark](http://fsbench.filesystems.org) [WIP](https://github.com/jasperla/openbsd-wip/tree/master/sysutils/postmark)
* TODO [XFS tests](http://git.kernel.org/cgit/fs/xfs/xfstests-dev.git)
* TODO [File System Stress Testing Framework](http://code.google.com/p/file-system-stress-testing-framework/)
* TODO [fio](http://git.kernel.dk/?p=fio.git)
* SKIP [fsfuzzer](https://github.com/sughodke/fsfuzzer)
* TODO [filebench](http://sourceforge.net/projects/filebench/)
* TODO [tiobench](http://sourceforge.net/projects/tiobench/)
* TODO [ffsb](http://sourceforge.net/projects/ffsb/)
* TODO [lmbench](http://lmbench.sourceforge.net/)
* TODO [NFSometer](http://linux-nfs.org/wiki/index.php/NFSometer)

#### Graphics subsystem

* [xenocara/app/x11perf](http://cvsweb.openbsd.org/cgi-bin/cvsweb/xenocara/app/x11perf/)
* [xenocara/app/glxgears](http://cvsweb.openbsd.org/cgi-bin/cvsweb/xenocara/app/glxgears/)
* [x11/rendercheck](http://ports.su/x11/rendercheck)
* [glean](http://glean.sourceforge.net/whatis.html) [WIP](https://github.com/jasperla/openbsd-wip/tree/master/sysutils/glean)
* TODO [XTS - X Test Suite, tests for core protocol conformance](http://cgit.freedesktop.org/xorg/test/xts/)
* TODO [The SGI OpenGL conformance tests](http://www.mesa3d.org/conform.html)
* [GLFuzz](http://www.imperialinnovations.co.uk/media/uploads/files/8213-GLFuzz-WP.pdf)
  * http://glslsandbox.com/
  * http://webglreport.com/

#### Hypervisor

* [kemufuzzer](https://github.com/jrmuizel/kemufuzzer) - is a tool to test system virtual machines based on emulation or direct native execution
  * [Testing CPU Emulators](http://roberto.greyhats.it/pubs/issta09.pdf)
  * [Testing system virtual machines](http://roberto.greyhats.it/pubs/issta10-kemufuzzer.pdf)
  * [A fistful of red-pills: How to automatically generate procedures to detect CPU emulators](http://roberto.greyhats.it/pubs/woot09.pdf)
* [kvm-unit-tests](http://www.linux-kvm.org/page/KVM-unit-tests)
  * https://events.linuxfoundation.org/sites/events/files/slides/kvmforum2015-drew-jones.pdf
* sysutils/memtester, sysutils/memtest86+
* Fuzzers:
  * sysutils/crashme
  * https://github.com/rcvalle/vmmfuzzer
  * https://github.com/xoreaxeaxeax/sandsifter
* QTest https://www.linux-kvm.org/images/4/43/03x09-TestingQEMU.pdf
* QEMU disk images http://wiki.qemu-project.org/Testing/System_Images
* [Cardinal Pill Testing of System Virtual Machines](https://www.usenix.org/sites/default/files/conference/protected-files/sec14_slides_shi-hao.pdf)
* LTP http://wiki.qemu-project.org/Testing/LTP
* [Virtualization nanobenchmarks](https://www.vmware.com/pdf/asplos235_adams.pdf)
* [FrobOS is turning 10: What can you learn from a 10 year old?](https://labs.vmware.com/vmtj/frobos-is-turning-10-what-can-you-learn-from-a-10-year-old)
* USB stack [Facedancer21](http://goodfet.sourceforge.net/hardware/facedancer21/)
* [Testing the Xen Hypervisor and Linux Virtual Machines](https://www.kernel.org/doc/ols/2005/ols2005v1-pages-279-288.pdf)
* [When virtualization encounters AFL](https://www.blackhat.com/docs/eu-16/materials/eu-16-Li-When-Virtualization-Encounters-AFL-A-Portable-Virtual-Device-Fuzzing-Framework-With-AFL.pdf)

#### Common tests

* https://github.com/mpieuchot/libpthread-regress
* [devel/csmith](http://ports.su/devel/csmith)
* [devel/afl](http://ports.su/devel/afl), see [cvs@](https://www.marc.info/?l=openbsd-cvs&r=1&s=afl&q=b&w=2)
* [sysutils/memtester](http://ports.su/sysutils/memtester)
* [sysutils/memtest86+](http://ports.su/sysutils/memtest86+)
* [sysutils/stress](http://ports.su/sysutils/stress)
* [sysutils/torture](http://ports.su/sysutils/torture)
* [misc/vttest](http://ports.su/misc/vttest)
* [misc/zzuf](http://ports.su/misc/zzuf)
* [www/slowhttptest](http://ports.su/www/slowhttptest)
* [Triforce OpenBSD Fuzzer](https://github.com/nccgroup/TriforceOpenBSDFuzzer) is a system call fuzzer, see [tech@](https://marc.info/?l=openbsd-tech&m=147794054122294&w=2)


#### Useful tests not ported to OpenBSD:

* [unixbench](http://code.google.com/p/byte-unixbench/)
* [Open Posix Testsuite](http://posixtest.sourceforge.net)
* [entropy](http://www.fourmilab.ch/random/)
* [dieharder](http://www.phy.duke.edu/~rgb/General/dieharder.php)
* [wrk](https://github.com/wg/wrk)
* [httpress](https://bitbucket.org/yarosla/httpress/wiki/Home)
* [http-stress](https://bitbucket.org/vstakhov/http-stress)
* [smtpscript](https://github.com/poolpOrg/smtpscript)
* [dnsblast](https://github.com/jedisct1/dnsblast)