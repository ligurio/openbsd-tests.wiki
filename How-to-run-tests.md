![OpenBSD testing pipeline](https://github.com/ligurio/openbsd-tests/blob/master/tools/process_diagram.svg)

### Where to run the tests?

OpenBSD supports [many](https://www.openbsd.org/plat.html) hardware platforms. There are two types of environment: physical hardware and virtual instance. There are some pros at contras for each of them. Definitely physical hardware is better because it is an environment used by the most part of OpenBSD users and with physical hardware you avoid bugs and side effects brought to you by virtualization. But not everyone are ready to buy and have [machine room](http://miod.online.fr/machineroom/index.html) for testing purpose. So using virtualization is a tradeoff here.

#### Virtual instance in a cloud

There are many cloud providers which allows to use your own images: Amazon EC2, Google Cloud Engine, Digital Ocean, Azure and providers using CloudStack (for example Exoscale, I use it personally).
Regular testing requires rebuilding image with OpenBSD and there are few ways for this. First one is using [Packer](https://www.packer.io/). It allows to build image in a proper format for any of [cloud providers](https://www.packer.io/docs/templates/provisioners.html). Example of Packer config for the OpenBSD is in the repository. Feel free to use it. Second one is building AWS image using [script](https://github.com/ajacoutot/aws-openbsd) from ajacoutot@.

Building of virtual appliance is possible with:

* Packer (VirtualBox, VMware, QEMU and [others](https://www.packer.io/docs/builders/index.html))
* [aws-openbsd](https://github.com/ajacoutot/aws-openbsd) script:  Amazon AWS
* [Microsoft Azure](https://docs.microsoft.com/en-us/azure/virtual-machines/linux/create-upload-openbsd)


#### Physical hardware

Using physical hardware requires some resources from you: power energy, free space. You should have infrastructure to allow install and upgrade OpenBSD in unattended mode on your hardware. Learn [autoinstall(8)](http://man.openbsd.org/autoinstall) for details. Using [serial console](https://www.openbsd.org/faq/faq7.html#SerCon) connected to system under test is highly recommended.

Paid access to hardware:

- x86_64 - many
- MIPS - [Oracle](https://cloud.oracle.com/tryit?intcmp=ocom-cloud)
- Power - [SoftLayer](https://www.ibm.com/cloud-computing/bluemix/power-servers)
- ARM - [Scaleway](https://community.online.net/t/openbsd-on-a-vc1/1933)

### Tuning OpenBSD before testing

It is recommended to tune OpenBSD no matter where you will run it. Steps below helps you to investigate problems in case of bugs.
- IPMI in hardware may help you to get remote access to the display and keyboard when operating system is unaccessible. Learn manpage [ipmi(4)](http://man.openbsd.org/ipmi.4) to know how to setup it.
- hardware watchdog help machines automatically recover from system hangs. Watchdog is useful when IPMI device is not available in your hardware. Learn [watchdogd(8)](http://man.openbsd.org/watchdogd.8) for the details.
- steps below helps to gather required information before [sending bug report](https://www.openbsd.org/report.html).
  - ```sysctl ddb.console=1```
  - ```sysctl ddb.panic=1```
  - ```sysctl ddb.log=1```
  - ```ulimit -u```

or automatically using Ansible [playbook](https://github.com/ligurio/openbsd-cookbooks/blob/master/prepenv.yml):
```
# cat inventory 
exoscale ansible_host=xxx.xxx.xxx.xxx ansible_user=root ansible_python_interpreter=/usr/local/bin/python
# ansible exoscale -m raw -a "export PKG_PATH=http://ftp.eu.openbsd.org/pub/OpenBSD/6.0/packages/amd64/; pkg_add py-simplejson; ln -sf /usr/local/bin/python2.7 /usr/local/bin/python" -i inventory
# ansible-playbook exoscale prepenv.yml -i inventory
```

### Run tests

- Install PyTest extension, it allows to produce HTML-based reports:
```
pip install pytest-html
```
- Checkout latest version of testsuite:
```
git clone https://github.com/ligurio/openbsd-tests/
```
- And finally execute tests:
```
pytest --self-contained-html --html=report-`date +%Y-%m-%d`.html --junit-xml=report-`date +%Y-%m-%d`.xml
```

### How to run regress tests

- python-2.7
- scapy (sys/net, sys/netinet, sys/netinet6)
- py-libdnet (sys/net, sys/netinet, sys/netinet6)
- p5-Net-Flow (sys/net/pflow)
- p5-BSD-Socket-Splice (sys/kern/sosplice)
- p5-IO-Socket-INET6 (usr.sbin/{syslogd,relayd})
- p5-Socket6 (usr.bin/relayd)
- p5-File-Slurp (sys/fileops)
- p5-BSD-Resource (usr.sbin/syslogd)
- p5-IO-Socket-SSL (usr.sbin/{syslogd,relayd})
- p5-ldap (usr.sbin/ldapd)
- openldap-client (usr.sbin/ldapd)
- p5-AnyEvent (usr.sbin/ospfd)
- p5-Hash-Merge (usr.sbin/ospfd)
- p5-YAML-1.19 (usr.sbin/ospfd)
- p5-NetPacket (usr.sbin/switchd)
- p5-Net-Pcap (usr.sbin/switchd)
- p5-Crypt-Random (usr.sbin/switchd)
- net-snmp (usr.sbin/snmpd)

```
single line: pkg_add net-snmp scapy py-libdnet p5-Net-Flow p5-BSD-Socket-Splice p5-IO-Socket-INET6 p5-Socket6 p5-File-Slurp p5-BSD-Resource p5-IO-Socket-SSL p5-ldap openldap-client-- p5-AnyEvent p5-Hash-Merge p5-YAML-1.19  p5-NetPacket  p5-Net-Pcap p5-Crypt-Random
```

```
$ cd /usr/src
$ make regress
$ cd bin/ed/test; make
$ cd usr.bin/ctags/test; make
$ cd lib/libssl/test; make
$ cd gnu/usr.bin/binutils/gdb/testsuite; make
$ cd gnu/usr.bin/gcc/gcc/testsuite; make
$ cd lib/libkeynote/testsuite
$ lib/libkeynote/testsuite
$ lib/libexpat/tests/runtests.c
$ usr.bin/sed/TEST
$ usr.bin/m4/TEST

```