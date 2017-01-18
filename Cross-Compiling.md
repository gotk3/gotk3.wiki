## From Linux for Windows 64 Bit
(You should be able to compile for 32 bit by replacing all occurrences of `x86_64` with `i686` or something to that effect.)

### Compilation

Get the go package:
`go get github.com/gotk3/gotk3/gtk`

Install w64-mingw32 compiler and the w64-mingw32 GTK3 libraries. This is dependent on your distribution. See [below](#library-installation-in-archlinux) for how to achieve this in Archlinux.

Build gotk3 (This might build stuff in your `/usr/x86_64-w64-mingw32` path, so try with _sudo_ if it doesn't work):
```
PKG_CONFIG_PATH=/usr/x86_64-w64-mingw32/lib/pkgconfig \
CGO_ENABLED=1 \
CC=x86_64-w64-mingw32-cc \
GOOS=windows \
GOARCH=amd64 \
go install github.com/gotk3/gotk3/gtk
```

Finally, cross-compile your app:
```
CGO_ENABLED=1 \
CC=x86_64-w64-mingw32-cc \
GOOS=windows \
GOARCH=amd64 \
go build -ldflags -H=windowsgui
```
You should now find the .exe in the project directory.

If you do need a CMD window with your app's GUI (e.g. for easier user-side debugging), remove the `-ldflags -H=windowsgui` option.


### Deployment

To package your app copy the GTK3 DLLs (and those of any other C libraries you might be using) from your _mingw32_ bin path (here: `/usr/x86_64-w64-mingw32/bin/`) to your app path:
```bash
cp /usr/x86_64-w64-mingw32/bin/{libatk-1.0-0.dll,libbz2-1.dll,libcairo-2.dll,libcairo-gobject-2.dll,libepoxy-0.dll,libexpat-1.dll,libffi-6.dll,libfontconfig-1.dll,libfreetype-6.dll,libgcc_s_seh-1.dll,libgdk-3-0.dll,libgdk_pixbuf-2.0-0.dll,libgio-2.0-0.dll,libgit2.dll,libglib-2.0-0.dll,libgmodule-2.0-0.dll,libgobject-2.0-0.dll,libgraphite2.dll,libgtk-3-0.dll,libharfbuzz-0.dll,libiconv-2.dll,libintl-8.dll,libjasper-1.dll,libjpeg-8.dll,libpango-1.0-0.dll,libpangocairo-1.0-0.dll,libpangoft2-1.0-0.dll,libpangowin32-1.0-0.dll,libpcre-1.dll,libpixman-1-0.dll,libpng16-16.dll,libstdc++-6.dll,libwinpthread-1.dll,zlib1.dll} path/to/my/app/
```

Don't forget to copy any resources as well (Glade files, configs, etc).

You should then be able to test-run your app with _wine_:
```
wine app.exe
```
If you're still getting missing-DLL errors in the shape of `err:module:import_dll Library libxyz.dll (which is needed by L"Z:\\home\\me\\path\\to\\my\\app\\libxyz.dll") not found`, then simply also copy those from your mingw32 bin path.

The resulting Windows dist folder weighs on the order of ~35MB here.

## Library installation in Archlinux
In Archlinux with an AUR-capable package manager like _yaourt_ installation of the mingw32 libs is relatively easy:

`yaourt -S --asdeps mingw-w64-cairo-bootstrap mingw-w64-freetype2-bootstrap`
(There are circular dependencies that _yaourt_ can't resolve on its own, so install the bootstrapped versions of these two packages as dependencies first)

`yaourt -S mingw-w64-gtk3`
(This pulls a lot of dependencies and it all takes a while to build. You could optionally add the `--noconfirm` flag, but this is potentially dangerous. You should always skim the PKGBUILD before installation from AUR to make sure it's not malicious.)