- [keynote(5) crash](https://marc.info/?l=openbsd-bugs&m=151241602413133&w=2)
- [multiple make(1) crashes](https://marc.info/?l=openbsd-bugs&m=151241726613504&w=2)
- [hostapd(8) crash](https://marc.info/?l=openbsd-bugs&m=151241680213384&w=2)
- [chessx](https://marc.info/?l=openbsd-bugs&m=151420944028852&w=2)
- ~~[iwm connection](https://marc.info/?l=openbsd-bugs&m=151466862312973&w=2)~~
- acme-client: invalid warning in case of wrong domains order or upper level domain is present in alternative domains list 
```
$ doas acme-client -v bronevichok.ru
acme-client: /etc/ssl/bronevichok.ru.crt: domain not listed: mx1.bronevichok.ru
acme-client: bad exit: revokeproc(72489): 1
```
- ifconfig and wpakey ```lfWSN9iV1Zs0i\$-```