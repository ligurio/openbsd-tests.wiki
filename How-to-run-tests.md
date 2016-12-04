### Setup an environment

- [setup a serial console](https://www.openbsd.org/faq/faq7.html#SerCon)
- remote power management using IPMI, PDU
- [openup](http://www.mtier.org/solutions/apps/openup/)
- setup [watchdogd(8)](http://man.openbsd.org/watchdogd.8)
- ```sysctl ddb.console=1```
- ```sysctl ddb.panic=1```
- ```sysctl ddb.log=1```
- ```ulimit -u```

or make these actions automatically with Ansible [playbook](https://github.com/ligurio/openbsd-cookbooks/blob/master/prepenv.yml):
```
# ansible exoscale -m raw -a "export PKG_PATH=http://ftp.eu.openbsd.org/pub/OpenBSD/6.0/packages/amd64/; pkg_add py-simplejson; ln -sf /usr/local/bin/python2.7 /usr/local/bin/python" -i inventory
# ansible-playbook exoscale prepenv.yml -i inventory
```

### Run tests

- git clone XXX
- ...