arch

```
2.1 - 11
2.2 - 0
2.3 - 2
2.4 - 3
2.5 - 2
2.6 - 3
2.7 - 2
2.8 - 4
2.9 - 0
3.0 - 0
3.1 - 0
3.2 - 0
3.3 - 0
3.4 - 1
3.5 - 3
3.6 - 2
3.7 - 2
3.8 - 2
3.9 - 2
4.0 - 0
4.1 - 1
4.2 - 1
4.3 - 0
4.4 - 0
4.5 - 2
4.6 - 0
4.7 - 1
4.8 - 0
4.9 - 0
5.0 - 0
5.1 - 0
5.2 - 0
5.3 - 0
5.4 - 0
5.5 - 0
5.6 - 0
5.7 - 1
5.8 - 0
5.9 - 0
6.0 - 0
```

### 2.2 [patches](https://www.openbsd.org/errata22.html)

* ipsec.patch - src/sys/netinet
* mountd.patch - .
* named.patch - .
* nosuidcoredump.patch - kern
* ping.patch - .
* rcmd.patch - .
* rmjob.patch - common_source
* send.patch - kern
* sourceroute.patch - netinet
* uucpd.patch - .
* vm_mmap.patch - vm
* xterm-xaw.patch - 

### 2.3 [patches](https://www.openbsd.org/errata23.html)

* XFree86-3.3.2.2.patch - X11/xc
* acd.patch - .
* bootpd.patch - .
* chpass.patch - .
* fdalloc.patch - .
* immutable.patch - .
* inetd.patch - .
* ipsec.patch - sys/netinet
* kill.patch - .
* resid.patch - 
* resolver.patch - .
* tcpfix.patch - 
* unionfs.patch - .
* xterm-xaw.patch - X11/xc/programs/xterm

### 2.4 [patches](https://www.openbsd.org/errata24.html)

* accept.patch - sys
* bmap.patch - ufs/ext2fs
* bootpd.patch - .
* ipqrace.patch - .
* kvm_mkdb.patch - .
* lnpanic.patch - kern
* maxqueue.patch - .
* nfs3.patch - .
* nfs3_solaris7.patch - .
* nlink.patch - ufs/ufs
* ping.patch - .
* poll.patch - 
* rst.patch - .
* tcpfix.patch - .
* termcap.patch - libcurses
* terminfo.src.patch - 
* uio.patch - .
* userdir.patch - .

### 2.5 [patches](https://www.openbsd.org/errata25.html)

* 001_pfkey.patch - src/sys/net
* 002_bmap.patch - ufs/ext2fs
* 003_espdata.patch - 
* 004_tcpsack.patch - netinet
* 005_fts.patch - lib/libc/gen
* 006_nroff.patch - .
* 007_chflags.patch - .
* 008_rc.patch - .
* 009_ipsec_in_use.patch - 
* 010_profil.patch - 
* 011_miscfs.patch - fdesc
* 012_cron.patch - .

### 2.6 [patches](https://www.openbsd.org/errata26.html)

* 001_newsyslog.patch - usr.bin/newsyslog
* 002_ifmedia.patch - sys/net
* 003_m4.patch - usr.bin/m4
* 005_sshjumbo.patch - usr.bin/ssh
* 008_fortran.patch - include
* 009_atapi.patch - sys/dev/ata
* 010_sendmail.patch - usr.sbin/sendmail/src
* 011_poll.patch - sys/kern
* 012_3c900b.patch - 
* 013_addusery2k.patch - usr.sbin/adduser
* 015_aty2k.patch - usr.bin/at
* 016_ssl.patch - 
* 017_g2c.patch - 
* 018_procfs.patch - sys/kern
* 019_nsphy.patch - sys/dev/mii
* 020_syslog.patch - lib/libc/gen
* 022_xlockmore.patch - xlock
* 023_ipf.patch - sys/netinet
* 024_sysv_sem.patch - sys/kern

### 2.7 [patches](https://www.openbsd.org/errata27.html)

* 001_ipf.patch - sys/netinet
* 002_ef.patch - sys/dev/isa
* 003_bridge.patch - sys/net
* 004_route.patch - sys/net
* 005_ipopts.patch - sys/netinet
* 007_cd9660.patch - sys/isofs/cd9660
* 008_msdosfs.patch - sys/msdosfs
* 009_isakmpd.patch - sbin/isakmpd
* 012_dhclient.patch - 
* 013_libedit.patch - lib/libedit
* 018_mopd.patch - usr.sbin/mopd/mopd
* 019_ftpd.patch - libexec/ftpd
* 021_X11_libs.patch - X11/xc/lib/ICE
* 023_xlock.patch - X11/xc/programs/xlockmore/xlock
* 024_ipsec.patch - sys/netinet
* 025_pw_error.patch - lib/libutil
* 026_talkd.patch - libexec/talkd
* 027_curses.patch - lib/libcurses/tinfo
* 028_format_strings.patch - usr.bin/fstat
* 029_sendmail.patch - gnu/usr.sbin/sendmail/sendmail
* 030_telnetd.patch - libexec/telnetd
* 031_httpd.patch - usr.sbin/httpd/src/modules/standard
* 032_xtrans.patch - X11/xc/lib/xtrans
* 033_execsubr.patch - sys/kern
* 035_sshforwarding.patch - usr.bin/ssh
* 037_ftpd.patch - libexec/ftpd
* 038_named.patch - usr.sbin/named
* 039_sudo.patch - usr.bin/sudo
* 040_readline.patch - gnu/usr.bin/binutils/readline

### 2.8 [patches](https://www.openbsd.org/errata28.html)

* 002_sshskey.patch - usr.bin/ssh
* 004_rijndael.patch - sys/crypto
* 005_ftpd.patch - libexec/ftpd
* 008_kerberos.patch - libexec/telnetd
* 009_kerberos2.patch - kerberosIV/src/lib/krb
* 010_fastroute.patch - sys/netinet
* 011_hwcrypto.patch - sys/crypto
* 013_procfs.patch - sys/miscfs/procfs
* 014_xlock.patch - 
* 016_tl.patch - sys/dev/pci
* 017_rnd.patch - sys/dev
* 018_named.patch - usr.sbin/named
* 019_lepci.patch - sys/dev/pci
* 020_libwrap.patch - lib/libwrap
* 021_sudo.patch - usr.bin/sudo
* 023_ip_ah.patch - sys/netinet
* 024_readline.patch - gnu/usr.bin/binutils/readline
* 025_glob.patch - include
* 026_globlimit.patch - libexec/ftpd
* 027_ipf-frag.patch - sys/netinet
* 028_sendmail.patch - gnu/usr.sbin/sendmail
* 029_fts.patch - lib/libc/gen
* 030_kernexec.patch - sys/kern
* 031_sendmail.patch - gnu/usr.sbin/sendmail/sendmail
* 032_lpd.patch - usr.sbin/lpr/common_source
* 033_uucp.patch - etc

### 2.9 [patches](https://www.openbsd.org/errata29.html)

* 001_sendmail.patch - gnu/usr.sbin/sendmail
* 002_fts.patch - lib/libc/gen
* 004_isakmpd.patch - sbin/isakmpd
* 005_pwd_mkdb.patch - usr.sbin/pwd_mkdb
* 006_sshcookie.patch - .
* 007_kernexec.patch - sys/kern
* 008_twe.patch - sys/dev/ic
* 011_pkg.patch - usr.sbin/pkg
* 012_nfs.patch - sys/nfs
* 013_sendmail.patch - gnu/usr.sbin/sendmail/sendmail
* 014_lpd.patch - usr.sbin/lpr/common_source
* 015_uucp.patch - etc
* 016_recover.patch - usr.bin/vi/build
* 017_lpd.patch - usr.sbin/lpr/lpd
* 018_hifn.patch - sys/dev/pci
* 019_sudo.patch - usr.bin/sudo
* 020_ptrace.patch - sys/kern
* 021_openssh.patch - .
* 022_zlib.patch - lib/libz
* 023_mail.patch - src/usr.bin/mail
* 024_sshafs.patch - 
* 025_sudo.patch - usr.bin/sudo
* 026_fdalloc2.patch - sys/kern
* 027_resolver.patch - lib/libc/net

### 3.0 [patches](https://www.openbsd.org/errata30.html)

* 002_ssh.patch - usr.bin/ssh
* 002_ssh2.patch - usr.bin/ssh
* 006_pf.patch - sys/net
* 007_recover.patch - usr.bin/vi/build
* 008_lpd.patch - usr.sbin/lpr/lpd
* 010_ipip.patch - sys/netinet
* 011_sudo.patch - usr.bin/sudo
* 012_ptrace.patch - sys/kern
* 013_syspipe.patch - sys/kern
* 014_openssh.patch - .
* 015_zlib.patch - lib/libz
* 016_approval.patch - libexec/atrun
* 017_isakmpd.patch - .
* 018_mail.patch - src/usr.bin/mail
* 019_sshafs.patch - .
* 020_sudo.patch - usr.bin/sudo
* 021_fdalloc2.patch - sys/kern
* 022_httpd.patch - usr.sbin/httpd/src/main
* 023_mod_ssl.patch - usr.sbin/httpd/src/modules/ssl
* 024_sshpreauth.patch - .
* 025_resolver.patch - lib/libc/net
* 026_ktrace.patch - sys/kern
* 027_isakmpd.patch - sbin/isakmpd
* 028_pppd.patch - usr.sbin/pppd
* 029_xdr.patch - lib/libc/rpc
* 030_ssl.patch - lib/libssl/src
* 031_scarg.patch - sys/kern
* 032_kerntime.patch - sys/kern
* 033_kadmin.patch - kerberosV/src/kadmin
* 034_smrsh.patch - gnu/usr.sbin/sendmail/smrsh
* 035_kernresource.patch - sys/kern
* 036_named.patch - usr.sbin/named

### 3.1 [patches](https://www.openbsd.org/errata31.html)

* 001_sshafs.patch - usr.bin/ssh
* 002_sudo.patch - usr.bin/sudo
* 003_fdalloc2.patch - sys/kern
* 004_sshbsdauth.patch - usr.bin/ssh
* 005_httpd.patch - usr.sbin/httpd/src/main
* 006_sshpreauth.patch - .
* 007_resolver.patch - lib/libc/net
* 008_mod_ssl.patch - usr.sbin/httpd/src/modules/ssl
* 009_ktrace.patch - sys/kern
* 010_isakmpd.patch - sbin/isakmpd
* 011_pppd.patch - usr.sbin/pppd
* 012_xdr.patch - lib/libc/rpc
* 013_ssl.patch - lib/libssl/src
* 014_scarg.patch - sys/kern
* 015_kerntime.patch - sys/kern
* 016_kadmin.patch - kerberosV/src/kadmin
* 017_smrsh.patch - gnu/usr.sbin/sendmail/smrsh
* 018_kernresource.patch - sys/kern
* 019_named.patch - usr.sbin/named
* 020_cvs.patch - gnu/usr.bin/cvs/src
* 021_ssl.patch - lib/libssl/src/crypto
* 022_sendmail.patch - gnu/usr.sbin/sendmail/sendmail
* 023_lprm.patch - usr.sbin/lpr/common_source
* 024_blinding.patch - lib/libssl/src/crypto/rsa
* 025_kpr.patch - lib/libssl/src/ssl
* 026_kerberos.patch - kerberosV/src/kdc
* 027_sendmail.patch - gnu/usr.sbin/sendmail/cf

### 3.2 [patches](https://www.openbsd.org/errata32.html)

* 001_kadmin.patch - kerberosV/src/kadmin
* 002_pfbridge.patch - sys/net
* 003_smrsh.patch - gnu/usr.sbin/sendmail/smrsh
* 004_pool.patch - sys/kern
* 005_named.patch - usr.sbin/named
* 006_cvs.patch - gnu/usr.bin/cvs/src
* 007_ssl.patch - lib/libssl/src/crypto
* 008_httpd.patch - usr.sbin/httpd/src/main
* 009_sendmail.patch - gnu/usr.sbin/sendmail/sendmail
* 010_lprm.patch - usr.sbin/lpr/common_source
* 011_blinding.patch - lib/libssl/src/crypto/rsa
* 012_kpr.patch - lib/libssl/src/ssl
* 013_kerberos.patch - kerberosV/src/kdc
* 014_sendmail.patch - gnu/usr.sbin/sendmail/cf
* 015_realpath.patch - lib/libc/stdlib
* 016_sendmail.patch - gnu/usr.sbin/sendmail/sendmail
* 017_sshbuffer.patch - usr.bin/ssh
* 018_sendmail.patch - gnu/usr.sbin/sendmail/sendmail
* 019_pfnorm.patch - sys/net
* 020_asn1.patch - lib/libssl/src/crypto/asn1
* 021_arp.patch - sys/net

### 3.3 [patches](https://www.openbsd.org/errata33.html)

* 001_realpath.patch - lib/libc/stdlib
* 002_semget.patch - sys/kern
* 003_sysvsem.patch - sys/kern
* 004_sshbuffer.patch - usr.bin/ssh
* 005_sendmail.patch - gnu/usr.sbin/sendmail/sendmail
* 006_pfnorm.patch - sys/net
* 007_asn1.patch - lib/libssl/src/crypto/asn1
* 008_arp.patch - sys/net
* 009_httpd.patch - httpd/src/include
* 010_exec.patch - sys/compat/ibcs2
* 012_uvm.patch - sys/uvm
* 013_sem.patch - sys/kern
* 014_isakmpd.patch - sbin/isakmpd
* 015_sysvshm.patch - sys/kern
* 016_ip6.patch - sys/netinet6
* 017_font.patch - xc/lib/font/fontfile
* 018_tcp.patch - sys/netinet
* 019_httpd2.patch - usr.sbin/httpd/src/modules/standard
* 020_isakmpd2.patch - sbin/isakmpd
* 021_openssl.patch - lib/libssl/src/ssl
* 022_cvs.patch - gnu/usr.bin/cvs/src

### 3.4 [patches](https://www.openbsd.org/errata34.html)

* 002_asn1.patch - lib/libssl/src/crypto/asn1
* 003_arp.patch - sys/netinet
* 004_httpd.patch - usr.sbin/httpd/src/include
* 005_exec.patch - sys/compat/ibcs2
* 007_uvm.patch - sys/uvm
* 008_sem.patch - sys/kern
* 009_isakmpd.patch - sbin/isakmpd
* 010_sysvshm.patch - sys/kern
* 011_ip6.patch - sys/netinet6
* 012_font.patch - xc/lib/font/fontfile
* 013_tcp.patch - sys/netinet
* 014_httpd2.patch - usr.sbin/httpd/src/modules/standard
* 015_isakmpd2.patch - sbin/isakmpd
* 016_openssl.patch - lib/libssl/src/ssl
* 017_cvs.patch - gnu/usr.bin/cvs/src
* 018_gdt.patch - sys/dev/ic
* 019_tcp2.patch - sys/netinet
* 020_procfs.patch - sys/miscfs/procfs
* 021_cvs2.patch - gnu/usr.bin/cvs/src
* 022_kerberos.patch - kerberosV/src/kdc
* 023_cvs3.patch - gnu/usr.bin/cvs/lib
* 024_isakmpd3.patch - sbin/isakmpd
* 025_httpd3.patch - usr.sbin/httpd/src/include
* 026_rnd.patch - sys/dev
* 027_icmp.patch - sys/netinet
* 028_bridge.patch - sys/net
* 029_httpd4.patch - usr.sbin/httpd/src/modules/standard
* 030_xpm.patch - xc/extras/Xpm/lib
* 031_radius.patch - libexec/login_radius
* 032_bind.patch - usr.sbin/bind/lib/dns
* 033_pppd.patch - usr.sbin/pppd
* 034_lynx.patch - gnu/usr.bin/lynx
* 035_pfkey.patch - sys/net

### 3.5 [patches](https://www.openbsd.org/errata35.html)

* 002_cvs.patch - gnu/usr.bin/cvs/src
* 003_gdt.patch - sys/dev/ic
* 004_scsi.patch - sys/dev/ic
* 005_tcp.patch - sys/netinet
* 006_procfs.patch - sys/miscfs/procfs
* 007_cvs2.patch - gnu/usr.bin/cvs/src
* 008_xdm.patch - .
* 009_kerberos.patch - kerberosV/src/kdc
* 010_fifofs.patch - sys/miscfs/fifofs
* 011_cvs3.patch - gnu/usr.bin/cvs/lib
* 012_isakmpd.patch - sbin/isakmpd
* 013_httpd.patch - usr.sbin/httpd/src/include
* 014_rnd.patch - sys/dev
* 015_icmp.patch - sys/netinet
* 016_bridge.patch - sys/net
* 017_libz.patch - lib/libz
* 018_httpd2.patch - usr.sbin/httpd/src/modules/standard
* 019_xpm.patch - xc/extras/Xpm/lib
* 020_radius.patch - libexec/login_radius
* 021_bind.patch - usr.sbin/bind/lib/dns
* 022_pppd.patch - usr.sbin/pppd
* 023_lynx.patch - gnu/usr.bin/lynx
* 024_pfkey.patch - sys/net
* 025_getcwd.patch - lib/libc/gen
* 026_httpd3.patch - usr.sbin/httpd/src/modules/standard
* 027_rtt.patch - sys/netinet
* 030_sack.patch - 
* 031_telnet.patch - usr.bin/telnet
* 032_tcp2.patch - sys/netinet
* 033_cvs4.patch - gnu/usr.bin/cvs/src

### 3.6 [patches](https://www.openbsd.org/errata36.html)

* 001_st.patch - sys/scsi
* 002_bind.patch - usr.sbin/bind/lib/dns
* 003_pppd.patch - usr.sbin/pppd
* 004_lynx.patch - gnu/usr.bin/lynx
* 005_isakmpd.patch - sbin/isakmpd
* 006_xl.patch - sys/dev/ic
* 007_pfkey.patch - sys/net
* 008_getcwd.patch - lib/libc/gen
* 009_httpd.patch - usr.sbin/httpd/src/modules/standard
* 010_rtt.patch - sys/netinet
* 013_sack.patch - 
* 014_telnet.patch - usr.bin/telnet
* 015_tcp.patch - sys/netinet
* 016_cvs.patch - gnu/usr.bin/cvs/src
* 017_getsockopt.patch - sys/netinet
* 018_sudo.patch - usr.bin/sudo
* 019_libz.patch - lib/libz
* 020_libz.patch - lib/libz

### 3.7 [patches](https://www.openbsd.org/errata37.html)

* 001_cvs.patch - gnu/usr.bin/cvs/src
* 002_getsockopt.patch - sys/netinet
* 003_sudo.patch - usr.bin/sudo
* 004_libz.patch - lib/libz
* 005_libz.patch - lib/libz
* 006_nat-t.patch - sbin/isakmpd
* 007_perl.patch - gnu/usr.bin/perl
* 008_fd.patch - sys/sys
* 011_ssh.patch - usr.bin/ssh
* 012_sendmail.patch - gnu/usr.sbin/sendmail/libsm
* 013_xorg.patch - xc/programs/Xserver/render

### 3.8 [patches](https://www.openbsd.org/errata38.html)

* 001_perl.patch - gnu/usr.bin/perl
* 002_fd.patch - sys/sys
* 005_ssh.patch - usr.bin/ssh
* 006_sendmail.patch - gnu/usr.sbin/sendmail/libsm
* 007_xorg.patch - xc/programs/Xserver/render
* 008_sendmail2.patch - gnu/usr.sbin/sendmail/sendmail
* 009_httpd.patch - usr.sbin/httpd/src/modules/standard
* 010_sendmail3.patch - gnu/usr.sbin/sendmail/sendmail
* 011_dhcpd.patch - usr.sbin/dhcpd
* 012_sem.patch - sys/kern
* 013_isakmpd.patch - sbin/isakmpd
* 014_sppp.patch - sys/net
* 015_bind.patch - usr.sbin/bind/bin/named
* 016_openssl.patch - lib/libssl/src/crypto/rsa
* 017_httpd2.patch - usr.sbin/httpd/src/main
* 018_openssl2.patch - lib/libssl/src/crypto/asn1
* 019_systrace.patch - sys/dev
* 020_ssh2.patch - usr.bin/ssh

### 3.9 [patches](https://www.openbsd.org/errata39.html)

* 001_sendmail.patch - gnu/usr.sbin/sendmail/libsm
* 002_xorg.patch - xc/programs/Xserver/render
* 003_sendmail2.patch - gnu/usr.sbin/sendmail/sendmail
* 004_httpd.patch - usr.sbin/httpd/src/modules/standard
* 005_sendmail3.patch - gnu/usr.sbin/sendmail/sendmail
* 006_dhcpd.patch - usr.sbin/dhcpd
* 007_sem.patch - sys/kern
* 008_isakmpd.patch - sbin/isakmpd
* 009_sppp.patch - sys/net
* 010_bind.patch - usr.sbin/bind/bin/named
* 011_openssl.patch - lib/libssl/src/crypto/rsa
* 012_httpd2.patch - usr.sbin/httpd/src/main
* 013_openssl2.patch - lib/libssl/src/crypto/asn1
* 014_systrace.patch - sys/dev
* 015_ssh.patch - usr.bin/ssh
* 016_ldso.patch - libexec/ld.so
* 018_icmp6.patch - sys/netinet6
* 019_timezone.patch - share/zoneinfo/datfiles
* 020_m_dup1.patch - sys/kern
* 021_xorg.patch - xc/extras/freetype2/src/bdf
* 022_route6.patch - sys/netinet6

### 4.0 [patches](https://www.openbsd.org/errata40.html)

* 001_httpd.patch - usr.sbin/httpd/src/main
* 002_openssl.patch - lib/libssl/src/crypto/asn1
* 003_systrace.patch - sys/dev
* 004_arc.patch - sys/dev/pci
* 005_ldso.patch - libexec/ld.so
* 008_icmp6.patch - sys/netinet6
* 009_timezone.patch - share/zoneinfo/datfiles
* 010_m_dup1.patch - sys/kern
* 011_xorg.patch - xc/extras/freetype2/src/bdf
* 012_route6.patch - sys/netinet6
* 014_xorg.patch - xc/programs/Xserver/fb
* 015_file.patch - usr.bin/file
* 016_dhcpd.patch - usr.sbin/dhcpd
* 017_openssl.patch - lib/libssl/src/ssl

### 4.1 [patches](https://www.openbsd.org/errata41.html)

* 001_mbuf.patch - sys/kern
* 002_splnet.patch - sys/kern
* 003_spamd.patch - libexec/spamd
* 004_xorg.patch - xc/extras/freetype2/src/bdf
* 005_route6.patch - sys/netinet6
* 007_kroute.patch - usr.sbin/ospfd
* 008_xorg.patch - xc/programs/Xserver/fb
* 009_file.patch - usr.bin/file
* 010_dhcpd.patch - usr.sbin/dhcpd
* 011_openssl.patch - lib/libssl/src/ssl
* 012_xorg.patch - xc/lib/font/bitmap
* 013_tcprespond.patch - sys/netinet
* 014_ppp.patch - usr.sbin/ppp/ppp
* 015_openssh.patch - usr.bin/ssh
* 016_openssh2.patch - usr.bin/ssh

### 4.2 [patches](https://www.openbsd.org/errata42.html)

* 001_dhcpd.patch - usr.sbin/dhcpd
* 002_openssl.patch - lib/libssl/src/ssl
* 003_cdboot.patch - 
* 004_pf.patch - sys/net
* 005_ifrtlabel.patch - sys/net
* 006_xorg.patch - lib/libXfont/src/bitmap
* 007_tcprespond.patch - sys/netinet
* 008_ip6rthdr.patch - sys/netinet6
* 009_ppp.patch - usr.sbin/ppp/ppp
* 010_openssh.patch - usr.bin/ssh
* 011_openssh2.patch - usr.bin/ssh
* 012_xorg2.patch - xserver/Xext
* 013_bind.patch - usr.sbin/bind
* 014_pcb.patch - sys/netinet
* 015_ndp.patch - sys/netinet6

### 4.3 [patches](https://www.openbsd.org/errata43.html)

* 001_openssh.patch - usr.bin/ssh
* 002_openssh2.patch - usr.bin/ssh
* 003_xorg.patch - xserver/Xext
* 004_bind.patch - usr.sbin/bind/bin/named
* 005_pcb.patch - sys/netinet
* 006_ndp.patch - sys/netinet6
* 007_openssl.patch - lib/libssl/src/apps
* 008_bind.patch - usr.sbin/bind/lib/dns
* 009_bgpd.patch - usr.sbin/bgpd
* 010_bgpd.patch - usr.sbin/bgpd
* 011_sudo.patch - usr.bin/sudo
* 012_openssl.patch - lib/libssl/src/crypto/asn1
* 013_pf.patch - 

### 4.4 [patches](https://www.openbsd.org/errata44.html)

* 001_ndp.patch - sys/netinet6
* 002_vr.patch - sys/dev/pci
* 003_tcpinput.patch - sys/netinet
* 004_httpd.patch - usr.sbin/httpd/src/ap
* 005_pglistalloc.patch - sys/uvm
* 006_dhcpd.patch - usr.sbin/dhcpd
* 007_openssl.patch - lib/libssl/src/apps
* 008_bind.patch - usr.sbin/bind/lib/dns
* 009_bgpd.patch - usr.sbin/bgpd
* 010_bgpd.patch - usr.sbin/bgpd
* 011_sudo.patch - usr.bin/sudo
* 012_openssl.patch - lib/libssl/src/crypto/asn1
* 013_pf.patch - 
* 014_bind.patch - usr.sbin/bind/bin/named
* 016_getsockopt.patch - sys/netinet

### 4.5 [patches](https://www.openbsd.org/errata45.html)

* 001_openssl.patch - lib/libssl/src/crypto/asn1
* 002_pf.patch - sys/net
* 004_aucat.patch - usr.bin/aucat
* 005_audio.patch - sys/dev
* 006_perl_zlib.patch - gnu/usr.bin/perl/ext/Compress/Raw/Zlib
* 007_bind.patch - usr.sbin/bind/bin/named
* 009_getsockopt.patch - sys/netinet
* 010_openssl.patch - lib/libssl/src/ssl
* 011_ptrace.patch - sys/compat/hpux
* 012_openssl.patch - lib/libssl/src//crypto/bn
* 013_ftpd.patch - libexec/ftpd
* 014_kerberos.patch - kerberosV/src/lib/krb5
* 015_mpi.patch - sys/dev/ic
* 016_openssl.patch - lib/libssl/src/ssl

### 4.6 [patches](https://www.openbsd.org/errata46.html)

* 001_bind.patch - usr.sbin/bind/bin/named
* 003_getsockopt.patch - sys/netinet
* 004_openssl.patch - lib/libssl/src/ssl
* 005_ptrace.patch - sys/compat/hpux
* 006_openssl.patch - lib/libssl/src//crypto/bn
* 007_ftpd.patch - libexec/ftpd
* 008_kerberos.patch - kerberosV/src/lib/krb5
* 009_mpi.patch - sys/dev/ic
* 010_openssl.patch - lib/libssl/src/ssl
* 011_pfsync.patch - sys/net
* 012_trunklacp.patch - sys/net

### 4.7 [patches](https://www.openbsd.org/errata47.html)

* 001_kerberos.patch - kerberosV/src/lib/krb5
* 002_mpi.patch - sys/dev/ic
* 003_openssl.patch - lib/libssl/src/ssl
* 004_pfsync.patch - sys/net
* 005_pfsync.patch - sys/net
* 006_scsi.patch - sys/scsi
* 007_scsi.patch - sys/scsi
* 008_openssl.patch - lib/libssl/src/ssl
* 009_pf.patch - sys/net
* 010_cbc.patch - sys/arch/amd64/amd64
* 011_rtsock.patch - sys/net
* 012_openssl.patch - lib/libssl/src/ssl
* 013_pf.patch - sys/net

### 4.8 [patches](https://www.openbsd.org/errata48.html)

* 001_bgpd.patch - usr.sbin/bgpd
* 002_pci.patch - sys/dev/pci
* 003_vr.patch - sys/dev/pci
* 004_openssl.patch - lib/libssl/src/ssl
* 005_pf.patch - sys/net
* 006_cbc.patch - sys/arch/amd64/amd64
* 007_rtsock.patch - sys/net
* 008_openssl.patch - lib/libssl/src/ssl
* 009_pf.patch - sys/net
* 010_sis.patch - sys/dev/pci

### 4.9 [patches](https://www.openbsd.org/errata49.html)

* 001_bind.patch - usr.sbin/bind/bin/named

### 5.0 [patches](https://www.openbsd.org/errata50.html)

* 001_bind.patch - usr.sbin/bind/bin/named
* 002_libcrypto.patch - lib/libssl/src/crypto

### 5.1 [patches](https://www.openbsd.org/errata51.html)

* 001_libcrypto.patch - lib/libssl/src/crypto

### 5.2 [patches](https://www.openbsd.org/errata52.html)

* 001_bgpd.patch - usr.sbin/bgpd
* 002_bgpd.patch - usr.sbin/bgpd
* 003_tftpd.patch - usr.sbin/tftpd
* 004_nginx.patch - usr.sbin/nginx/src/http/modules
* 005_in6.patch - sys/netinet6

### 5.3 [patches](https://www.openbsd.org/errata53.html)

* 001_bgpd.patch - usr.sbin/bgpd
* 002_vr.patch - sys/dev/pci
* 003_nginx.patch - usr.sbin/nginx/src/http/modules
* 004_route.patch - sys/net
* 005_in6.patch - sys/netinet6
* 006_tftpd.patch - usr.sbin/tftpd
* 007_vio.patch - sys/dev/pci
* 008_pflow.patch - sys/net
* 009_sshgcm.patch - usr.bin/ssh
* 010_vnode.patch - sys/kern
* 011_nginx.patch - usr.sbin/nginx/src/http
* 012_sha512.patch - lib/libssl/src/crypto/sha
* 013_libXfont.patch - lib/libXfont/src/bitmap
* 014_openssl.patch - lib/libssl/src/ssl
* 015_openssl.patch - lib/libssl/src/ssl

### 5.4 [patches](https://www.openbsd.org/errata54.html)

* 001_pflow.patch - sys/net
* 002_sshgcm.patch - usr.bin/ssh
* 003_vnode.patch - sys/kern
* 004_nginx.patch - usr.sbin/nginx/src/http
* 005_sha512.patch - lib/libssl/src/crypto/sha
* 006_libXfont.patch - lib/libXfont/src/bitmap
* 007_openssl.patch - lib/libssl/src/ssl
* 008_openssl.patch - lib/libssl/src/ssl
* 009_openssl.patch - lib/libssl/src/ssl
* 010_libXfont.patch - lib/libXfont/src/fc
* 011_sendmail.patch - gnu/usr.sbin/sendmail/sendmail
* 012_openssl.patch - lib/libssl/src/ssl
* 013_dhcp.patch - sbin/dhclient
* 014_openssl.patch - lib/libssl/src/crypto/asn1
* 015_nginx.patch - usr.sbin/nginx/src/event
* 016_openssl.patch - lib/libssl/src/ssl
* 017_kernexec.patch - sys/kern

```
2.2 - 12
2.3 - 14
2.4 - 18
2.5 - 12
2.6 - 19
2.7 - 29
2.8 - 26
2.9 - 24
3.0 - 32
3.1 - 27
3.2 - 21
3.3 - 21
3.4 - 33
3.5 - 30
3.6 - 18
3.7 - 11
3.8 - 18
3.9 - 21
4.0 - 14
4.1 - 15
4.2 - 15
4.3 - 13
4.4 - 15
4.5 - 14
4.6 - 11
4.7 - 13
4.8 - 10
4.9 - 1
5.0 - 2
5.1 - 1
5.2 - 5
5.3 - 15
5.4 - 17
```