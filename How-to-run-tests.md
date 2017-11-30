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