Running of OpenBSD regression testsuite is not difficult. But you should know some tricks about the process.
OpenBSD testsuite have external requirements and many of regression tests doesn't install it before running.
So it would be easily for you to install all these requirements manually before running tests.
The whole list of required packages:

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

and all these requirements can be easily installed from packages:

```
$ pkg_add net-snmp scapy py-libdnet p5-Net-Flow p5-BSD-Socket-Splice p5-IO-Socket-INET6 p5-Socket6 p5-File-Slurp p5-BSD-Resource p5-IO-Socket-SSL p5-ldap openldap-client-- p5-AnyEvent p5-Hash-Merge p5-YAML-1.19  p5-NetPacket  p5-Net-Pcap p5-Crypt-Random
```
Command below will start tests placed in regress directory where each directory contains tests for appropriate component:

```
$ cd /usr/src/
$ make regress
```

But some tests in the source tree are not connected to Makefiles and placed in a separate directory.
You can run these tests manually:

```
$ cd bin/ed/test # connected to Makefile, may be move to regress?
$ make                                                           
building test scripts for ../ed ...                                        
testing ../ed ...                                  
*** The script =.red exited abnormally  ***               
*** The script a1.red exited abnormally  ***       
*** The script i1.red exited abnormally  ***       
*** The script i3.red exited abnormally  ***                    
*** The script k1.red exited abnormally  ***            
*** The script nl.red exited abnormally  ***        
*** The script r1.red exited abnormally  ***         
*** The script s2.red exited abnormally  ***       
*** The script =.red exited abnormally  ***        
*** The script a1.red exited abnormally  ***         
*** The script i1.red exited abnormally  ***       
*** The script i3.red exited abnormally  ***         
*** The script k1.red exited abnormally  ***         
*** The script nl.red exited abnormally  ***      
*** The script r1.red exited abnormally  ***      
*** The script s2.red exited abnormally  ***     
$ cd usr.bin/ctags/test
$ cd lib/libssl/test
$ cd lib/libkeynote/testsuite
$ cd lib/libexpat/tests/runtests.c # requires external unit testing framework
$ cd usr.bin/sed/TEST # the same tests are present in regress
$ cd usr.bin/m4/TEST
$ cd gnu/usr.bin/binutils/gdb/testsuite; pkg_add dejagnu; sh ./configure; make; make check # many fails
...
# of expected passes            5811
# of unexpected failures        273
...
$ cd gnu/usr.bin/gcc/gcc/testsuite
```