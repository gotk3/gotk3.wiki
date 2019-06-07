### Ubuntu / Debian
Ubuntu 14.04 uses the GTK 3.10 release. Also, some required packages may be missing. You may need to install the first or all of these packages in Ubuntu before gotk3:

```bash
$ sudo apt-get install libgtk-3-dev libcairo2-dev libglib2.0-dev
```

### Fedora
```bash
# change "dnf" to "yum" for Fedora < 26
$ sudo dnf install gtk3-devel cairo-devel glib-devel
```
### Arch

There's already source codes in binary packages. So, by installing gtk3 you are also getting dev-part of it.

### Solus
```bash
$ sudo eopkg it libgtk-3-devel libcairo-devel
```
### Clear Linux
```bash
$ sudo swupd bundle-add devpkg-gtk3
```