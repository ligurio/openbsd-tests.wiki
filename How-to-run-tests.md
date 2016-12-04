### Prepare environment

#### Cloud image

- Create image with latest OpenBSD snapshot using Packer https://github.com/tmatilai/packer-openbsd
- There are several [cloud providers](https://www.packer.io/docs/templates/provisioners.html) who support custom images: CloudStack, Amazon EC2, GCE, Digital Ocean, Azure
- Upload image to the cloud

#### Hardware

- [Setup a serial console](https://www.openbsd.org/faq/faq7.html#SerCon)
- Connect hardware server to Power Distribution Unit and use IPMI if it possible. Embedded hardware [watchdog(4)](http://man.openbsd.org/OpenBSD-current/man4/watchdog.4) would be useful too.

### Setup an environment

- Install latest critical updates [openup](http://www.mtier.org/solutions/apps/openup/) (syspatch?) in case of testing OpenBSD release version
- Setup [ipmi(4)](http://man.openbsd.org/ipmi.4)
- Setup [watchdogd(8)](http://man.openbsd.org/watchdogd.8)
- Make some adjustments manually:
  - ```sysctl ddb.console=1```
  - ```sysctl ddb.panic=1```
  - ```sysctl ddb.log=1```
  - ```ulimit -u```

or automatically using Ansible [playbook](https://github.com/ligurio/openbsd-cookbooks/blob/master/prepenv.yml):
```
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
pytest --self-contained-html --html=report-`date +%Y-%m-%d`.html --junit-xml=report-`date +%Y-%m-%d`.xml --failed-first
```