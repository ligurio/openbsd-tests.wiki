#### Documentation

- https://patchwork-freedesktop.readthedocs.io/en/latest/installation.html
- https://patchwork.readthedocs.io/en/v1.1.0/deployment/

#### How-to

```
$ pkg_add py-gunicorn postgresql-client postgresql-server postgresql-contrib py-django
$ ftp https://github.com/getpatchwork/patchwork/archive/v2.0.1.tar.gz
$ pkg_add py3-pip
$ pip3.6 install -r requirements-[prod,dev,test].txt
$ cp patchwork/settings/production.example.py  patchwork/settings/production.py

```
