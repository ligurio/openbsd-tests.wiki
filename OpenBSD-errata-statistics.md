https://www.openbsd.org/errata.html

| Release                                          | Subsystems/Components       |
|--------------------------------------------------|-----------------------------|
| [6.0](https://www.openbsd.org/errata60.html)     | uvm, IO::Socket::IP, relayd |

```
DEBUG https://ftp.openbsd.org/pub/OpenBSD/patches/2.0/common/ 404
2.0
DEBUG https://ftp.openbsd.org/pub/OpenBSD/patches/2.1/common/ 404
2.1
DEBUG https://ftp.openbsd.org/pub/OpenBSD/patches/2.2/common/ 200
DEBUG ipsec.patch - src/sys/netinet
DEBUG mountd.patch - .
DEBUG named.patch - .
DEBUG nosuidcoredump.patch - kern
DEBUG ping.patch - .
DEBUG rcmd.patch - .
DEBUG rmjob.patch - common_source
DEBUG send.patch - kern
DEBUG sourceroute.patch - netinet
DEBUG uucpd.patch - .
DEBUG vm_mmap.patch - vm
DEBUG xterm-xaw.patch - 
2.2 - 12
2.2
DEBUG https://ftp.openbsd.org/pub/OpenBSD/patches/2.3/common/ 200
DEBUG XFree86-3.3.2.2.patch - X11/xc
DEBUG acd.patch - .
DEBUG bootpd.patch - .
DEBUG chpass.patch - .
DEBUG fdalloc.patch - .
DEBUG immutable.patch - .
DEBUG inetd.patch - .
DEBUG ipsec.patch - sys/netinet
DEBUG kill.patch - .
DEBUG resid.patch - 
DEBUG resolver.patch - .
DEBUG tcpfix.patch - 
DEBUG unionfs.patch - .
DEBUG xterm-xaw.patch - X11/xc/programs/xterm
2.3 - 14
2.3
DEBUG https://ftp.openbsd.org/pub/OpenBSD/patches/2.4/common/ 200
DEBUG accept.patch - sys
DEBUG bmap.patch - ufs/ext2fs
DEBUG bootpd.patch - .
DEBUG ipqrace.patch - .
DEBUG kvm_mkdb.patch - .
DEBUG lnpanic.patch - kern
DEBUG maxqueue.patch - .
DEBUG nfs3.patch - .
DEBUG nfs3_solaris7.patch - .
DEBUG nlink.patch - ufs/ufs
DEBUG ping.patch - .
DEBUG poll.patch - 
DEBUG rst.patch - .
DEBUG tcpfix.patch - .
DEBUG termcap.patch - libcurses
DEBUG terminfo.src.patch - 
DEBUG uio.patch - .
DEBUG userdir.patch - .
2.4 - 18
2.4
DEBUG https://ftp.openbsd.org/pub/OpenBSD/patches/2.5/common/ 200
DEBUG 001_pfkey.patch - src/sys/net
DEBUG 002_bmap.patch - ufs/ext2fs
DEBUG 003_espdata.patch - 
DEBUG 004_tcpsack.patch - netinet
DEBUG 005_fts.patch - lib/libc/gen
DEBUG 006_nroff.patch - .
DEBUG 007_chflags.patch - .
DEBUG 008_rc.patch - .
DEBUG 009_ipsec_in_use.patch - 
DEBUG 010_profil.patch - 
DEBUG 011_miscfs.patch - fdesc
DEBUG 012_cron.patch - .
2.5 - 12
2.5
DEBUG https://ftp.openbsd.org/pub/OpenBSD/patches/2.6/common/ 200
DEBUG 001_newsyslog.patch - usr.bin/newsyslog
DEBUG 002_ifmedia.patch - sys/net
DEBUG 003_m4.patch - usr.bin/m4
DEBUG 005_sshjumbo.patch - usr.bin/ssh
DEBUG 008_fortran.patch - include
DEBUG 009_atapi.patch - sys/dev/ata
DEBUG 010_sendmail.patch - usr.sbin/sendmail/src
DEBUG 011_poll.patch - sys/kern
DEBUG 012_3c900b.patch - 
DEBUG 013_addusery2k.patch - usr.sbin/adduser
DEBUG 015_aty2k.patch - usr.bin/at
DEBUG 016_ssl.patch - 
DEBUG 017_g2c.patch - 
DEBUG 018_procfs.patch - sys/kern
DEBUG 019_nsphy.patch - sys/dev/mii
DEBUG 020_syslog.patch - lib/libc/gen
DEBUG 022_xlockmore.patch - xlock
DEBUG 023_ipf.patch - sys/netinet
DEBUG 024_sysv_sem.patch - sys/kern
2.6 - 19
2.6
DEBUG https://ftp.openbsd.org/pub/OpenBSD/patches/2.7/common/ 200
DEBUG 001_ipf.patch - sys/netinet
DEBUG 002_ef.patch - sys/dev/isa
DEBUG 003_bridge.patch - sys/net
DEBUG 004_route.patch - sys/net
DEBUG 005_ipopts.patch - sys/netinet
DEBUG 007_cd9660.patch - sys/isofs/cd9660
DEBUG 008_msdosfs.patch - sys/msdosfs
DEBUG 009_isakmpd.patch - sbin/isakmpd
DEBUG 012_dhclient.patch - 
DEBUG 013_libedit.patch - lib/libedit
DEBUG 018_mopd.patch - usr.sbin/mopd/mopd
DEBUG 019_ftpd.patch - libexec/ftpd
DEBUG 021_X11_libs.patch - X11/xc/lib/ICE
DEBUG 023_xlock.patch - X11/xc/programs/xlockmore/xlock
DEBUG 024_ipsec.patch - sys/netinet
DEBUG 025_pw_error.patch - lib/libutil
DEBUG 026_talkd.patch - libexec/talkd
DEBUG 027_curses.patch - lib/libcurses/tinfo
DEBUG 028_format_strings.patch - usr.bin/fstat
DEBUG 029_sendmail.patch - gnu/usr.sbin/sendmail/sendmail
DEBUG 030_telnetd.patch - libexec/telnetd
DEBUG 031_httpd.patch - usr.sbin/httpd/src/modules/standard
DEBUG 032_xtrans.patch - X11/xc/lib/xtrans
DEBUG 033_execsubr.patch - sys/kern
DEBUG 035_sshforwarding.patch - usr.bin/ssh
DEBUG 037_ftpd.patch - libexec/ftpd
DEBUG 038_named.patch - usr.sbin/named
DEBUG 039_sudo.patch - usr.bin/sudo
DEBUG 040_readline.patch - gnu/usr.bin/binutils/readline
2.7 - 29
2.7
DEBUG https://ftp.openbsd.org/pub/OpenBSD/patches/2.8/common/ 200
DEBUG 002_sshskey.patch - usr.bin/ssh
DEBUG 004_rijndael.patch - sys/crypto
DEBUG 005_ftpd.patch - libexec/ftpd
DEBUG 008_kerberos.patch - libexec/telnetd
DEBUG 009_kerberos2.patch - kerberosIV/src/lib/krb
DEBUG 010_fastroute.patch - sys/netinet
DEBUG 011_hwcrypto.patch - sys/crypto
DEBUG 013_procfs.patch - sys/miscfs/procfs
DEBUG 014_xlock.patch - 
DEBUG 016_tl.patch - sys/dev/pci
DEBUG 017_rnd.patch - sys/dev
DEBUG 018_named.patch - usr.sbin/named
DEBUG 019_lepci.patch - sys/dev/pci
DEBUG 020_libwrap.patch - lib/libwrap
DEBUG 021_sudo.patch - usr.bin/sudo
DEBUG 023_ip_ah.patch - sys/netinet
DEBUG 024_readline.patch - gnu/usr.bin/binutils/readline
DEBUG 025_glob.patch - include
DEBUG 026_globlimit.patch - libexec/ftpd
DEBUG 027_ipf-frag.patch - sys/netinet
DEBUG 028_sendmail.patch - gnu/usr.sbin/sendmail
DEBUG 029_fts.patch - lib/libc/gen
DEBUG 030_kernexec.patch - sys/kern
DEBUG 031_sendmail.patch - gnu/usr.sbin/sendmail/sendmail
DEBUG 032_lpd.patch - usr.sbin/lpr/common_source
DEBUG 033_uucp.patch - etc
2.8 - 26
2.8
DEBUG https://ftp.openbsd.org/pub/OpenBSD/patches/2.9/common/ 200
DEBUG 001_sendmail.patch - gnu/usr.sbin/sendmail
DEBUG 002_fts.patch - lib/libc/gen
DEBUG 004_isakmpd.patch - sbin/isakmpd
DEBUG 005_pwd_mkdb.patch - usr.sbin/pwd_mkdb
DEBUG 006_sshcookie.patch - .
DEBUG 007_kernexec.patch - sys/kern
DEBUG 008_twe.patch - sys/dev/ic
DEBUG 011_pkg.patch - usr.sbin/pkg
DEBUG 012_nfs.patch - sys/nfs
DEBUG 013_sendmail.patch - gnu/usr.sbin/sendmail/sendmail
DEBUG 014_lpd.patch - usr.sbin/lpr/common_source
DEBUG 015_uucp.patch - etc
DEBUG 016_recover.patch - usr.bin/vi/build
DEBUG 017_lpd.patch - usr.sbin/lpr/lpd
DEBUG 018_hifn.patch - sys/dev/pci
DEBUG 019_sudo.patch - usr.bin/sudo
DEBUG 020_ptrace.patch - sys/kern
DEBUG 021_openssh.patch - .
DEBUG 022_zlib.patch - lib/libz
DEBUG 023_mail.patch - src/usr.bin/mail
DEBUG 024_sshafs.patch - 
DEBUG 025_sudo.patch - usr.bin/sudo
DEBUG 026_fdalloc2.patch - sys/kern
DEBUG 027_resolver.patch - lib/libc/net
2.9 - 24
2.9
DEBUG https://ftp.openbsd.org/pub/OpenBSD/patches/3.0/common/ 200
DEBUG 002_ssh.patch - usr.bin/ssh
DEBUG 002_ssh2.patch - usr.bin/ssh
DEBUG 006_pf.patch - sys/net
DEBUG 007_recover.patch - usr.bin/vi/build
DEBUG 008_lpd.patch - usr.sbin/lpr/lpd
DEBUG 010_ipip.patch - sys/netinet
DEBUG 011_sudo.patch - usr.bin/sudo
DEBUG 012_ptrace.patch - sys/kern
DEBUG 013_syspipe.patch - sys/kern
DEBUG 014_openssh.patch - .
DEBUG 015_zlib.patch - lib/libz
DEBUG 016_approval.patch - libexec/atrun
DEBUG 017_isakmpd.patch - .
DEBUG 018_mail.patch - src/usr.bin/mail
DEBUG 019_sshafs.patch - .
DEBUG 020_sudo.patch - usr.bin/sudo
DEBUG 021_fdalloc2.patch - sys/kern
DEBUG 022_httpd.patch - usr.sbin/httpd/src/main
DEBUG 023_mod_ssl.patch - usr.sbin/httpd/src/modules/ssl
DEBUG 024_sshpreauth.patch - .
DEBUG 025_resolver.patch - lib/libc/net
DEBUG 026_ktrace.patch - sys/kern
DEBUG 027_isakmpd.patch - sbin/isakmpd
DEBUG 028_pppd.patch - usr.sbin/pppd
DEBUG 029_xdr.patch - lib/libc/rpc
DEBUG 030_ssl.patch - lib/libssl/src
DEBUG 031_scarg.patch - sys/kern
DEBUG 032_kerntime.patch - sys/kern
DEBUG 033_kadmin.patch - kerberosV/src/kadmin
DEBUG 034_smrsh.patch - gnu/usr.sbin/sendmail/smrsh
DEBUG 035_kernresource.patch - sys/kern
DEBUG 036_named.patch - usr.sbin/named
3.0 - 32
3.0
DEBUG https://ftp.openbsd.org/pub/OpenBSD/patches/3.1/common/ 200
DEBUG 001_sshafs.patch - usr.bin/ssh
DEBUG 002_sudo.patch - usr.bin/sudo
DEBUG 003_fdalloc2.patch - sys/kern
DEBUG 004_sshbsdauth.patch - usr.bin/ssh
DEBUG 005_httpd.patch - usr.sbin/httpd/src/main
DEBUG 006_sshpreauth.patch - .
DEBUG 007_resolver.patch - lib/libc/net
DEBUG 008_mod_ssl.patch - usr.sbin/httpd/src/modules/ssl
DEBUG 009_ktrace.patch - sys/kern
DEBUG 010_isakmpd.patch - sbin/isakmpd
DEBUG 011_pppd.patch - usr.sbin/pppd
DEBUG 012_xdr.patch - lib/libc/rpc
DEBUG 013_ssl.patch - lib/libssl/src
DEBUG 014_scarg.patch - sys/kern
DEBUG 015_kerntime.patch - sys/kern
DEBUG 016_kadmin.patch - kerberosV/src/kadmin
DEBUG 017_smrsh.patch - gnu/usr.sbin/sendmail/smrsh
DEBUG 018_kernresource.patch - sys/kern
DEBUG 019_named.patch - usr.sbin/named
DEBUG 020_cvs.patch - gnu/usr.bin/cvs/src
DEBUG 021_ssl.patch - lib/libssl/src/crypto
DEBUG 022_sendmail.patch - gnu/usr.sbin/sendmail/sendmail
DEBUG 023_lprm.patch - usr.sbin/lpr/common_source
DEBUG 024_blinding.patch - lib/libssl/src/crypto/rsa
DEBUG 025_kpr.patch - lib/libssl/src/ssl
DEBUG 026_kerberos.patch - kerberosV/src/kdc
DEBUG 027_sendmail.patch - gnu/usr.sbin/sendmail/cf
3.1 - 27
3.1
DEBUG https://ftp.openbsd.org/pub/OpenBSD/patches/3.2/common/ 200
DEBUG 001_kadmin.patch - kerberosV/src/kadmin
DEBUG 002_pfbridge.patch - sys/net
DEBUG 003_smrsh.patch - gnu/usr.sbin/sendmail/smrsh
DEBUG 004_pool.patch - sys/kern
DEBUG 005_named.patch - usr.sbin/named
DEBUG 006_cvs.patch - gnu/usr.bin/cvs/src
DEBUG 007_ssl.patch - lib/libssl/src/crypto
DEBUG 008_httpd.patch - usr.sbin/httpd/src/main
DEBUG 009_sendmail.patch - gnu/usr.sbin/sendmail/sendmail
DEBUG 010_lprm.patch - usr.sbin/lpr/common_source
DEBUG 011_blinding.patch - lib/libssl/src/crypto/rsa
DEBUG 012_kpr.patch - lib/libssl/src/ssl
DEBUG 013_kerberos.patch - kerberosV/src/kdc
DEBUG 014_sendmail.patch - gnu/usr.sbin/sendmail/cf
DEBUG 015_realpath.patch - lib/libc/stdlib
DEBUG 016_sendmail.patch - gnu/usr.sbin/sendmail/sendmail
DEBUG 017_sshbuffer.patch - usr.bin/ssh
DEBUG 018_sendmail.patch - gnu/usr.sbin/sendmail/sendmail
DEBUG 019_pfnorm.patch - sys/net
DEBUG 020_asn1.patch - lib/libssl/src/crypto/asn1
DEBUG 021_arp.patch - sys/net
3.2 - 21
3.2
DEBUG https://ftp.openbsd.org/pub/OpenBSD/patches/3.3/common/ 200
DEBUG 001_realpath.patch - lib/libc/stdlib
DEBUG 002_semget.patch - sys/kern
DEBUG 003_sysvsem.patch - sys/kern
DEBUG 004_sshbuffer.patch - usr.bin/ssh
DEBUG 005_sendmail.patch - gnu/usr.sbin/sendmail/sendmail
DEBUG 006_pfnorm.patch - sys/net
DEBUG 007_asn1.patch - lib/libssl/src/crypto/asn1
DEBUG 008_arp.patch - sys/net
DEBUG 009_httpd.patch - httpd/src/include
DEBUG 010_exec.patch - sys/compat/ibcs2
DEBUG 012_uvm.patch - sys/uvm
DEBUG 013_sem.patch - sys/kern
DEBUG 014_isakmpd.patch - sbin/isakmpd
DEBUG 015_sysvshm.patch - sys/kern
DEBUG 016_ip6.patch - sys/netinet6
DEBUG 017_font.patch - xc/lib/font/fontfile
DEBUG 018_tcp.patch - 
```