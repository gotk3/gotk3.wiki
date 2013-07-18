Installing gotk3 on Windows will likely be a bit more involved than other Unix(-like) environments since GTK is probably not already installed.  These instructions, tested on a 64-bit Windows 7 installation, detail how to set up a build environment to install and use gotk3 from a base Windows installation.

### Install 7-zip

The first step for installing gotk3 on Windows is to install [7-zip](http://7-zip.org/download.html) as it is needed to extract the RPM packages for GTK and dependencies later.

### Install MinGW-w64

The next step is to install [MinGW-w64](http://mingw-w64.sourceforge.net/).  Download the installer from [here](http://sourceforge.net/projects/mingwbuilds/files/host-windows/releases/).  These instructions are tested with version 4.7.0, but other recent builds may work as well.

### Install git

If you haven't already, be sure to install [Git for Windows](http://git-scm.com/download/win).  The Windows version includes a bash shell and several useful Unix command line utilities, which are required.

### Install GTK and dependencies

gotk3 on Windows was tested and compiled using [Fedora Core 19 mingw64 packages](http://dl.fedoraproject.org/pub/fedora/linux/releases/19/Everything/i386/os/Packages/m/).  As gotk3 targets GTK versions 3.8 or higher, these recent packages are necessary.  The following packages must be downloaded:

* atk
* cairo
* fontconfig
* freetype
* gcc
* gdk-pixbuf
* gettext
* glib2
* gtk3
* harfbuzz
* libffi
* libpng
* pango
* pixman
* win-iconv
* zlib

Double check to be sure you have downloaded the mingw64 packages.  mingw32 packages will not work.

After each package has been downloaded, create the directory `C:\fedora\` where these files will be exracted to.  In the directory where you downloaded the above packages, right click on a RPM and select "7-Zip -> Open archive".  This will open and let you browse the RPM in 7-Zip.  Use the 7-Zip browser to navigate to 
`mingw64-pkgname-version.fc19.noarch.cpio\.\usr\x86_64-w64-mingw32\sys-root\mingw\`.  You should see several directories that look like they came from the root directory of a Unix (`bin`, `include`, `lib`, `share`, etc.).  Copy these folders to `C:\fedora\`.  Repeat this process for each RPM you downloaded.  When Windows prompts whether to merge the folders, check the box to perform this for all items, and click Yes.

### Install pkg-config

A Win64 pkg-config binary will be necessary to build gotk3.  Get this by downloading the pkg-config zip from [here](http://ftp.gnome.org/pub/gnome/binaries/win64/dependencies/).  Using 7-Zip, extract the zip and copy pkg-config.exe to `C:\fedora\bin`.

### Modify your pkg-config scripts

The default pkg-config files are written to reference the installation location for the Fedora RPM packages on Fedora, and as such, must be modified to reference their location on Windows.  Using the git bash shell, cd to `C:\fedora\lib\pkgconfig` and run the following sed command:

`
sed -i.bak 's|/usr/x86_64-w64-mingw32/sys-root/mingw|C:/fedora|g' *.pc
`

This will create backups of every pkg-config file (with a .bak suffix), and edit the files in place to use the correct paths.

Finally, the pkg-config scripts from the libpng package must be modified a bit more.  The Fedora package symlinks libpng.pc to libpng15.pc, and as Windows does not support symlinks, the libpng.pc file is broken.  To fix this, from the git bash shell, run:

`
cp libpng15.pc libpng.pc
`

### Modify your environmental variables

Several environmental variables must be set.  First of all, if `GOPATH` is not already set to something meaningful, do that first.  From the git bash shell, run:

`
mkdir -p ~/src/go
`

From the Start Menu, right click Computer, and select Properties.  Click the 'Change settings' link, and in the System Properties window that opens, select the Advanced tab.  At the bottom will be a button labeled 'Environmental Variables...'.  Click this.  If your `GOPATH` is not already set, under the user variables section, click New.  In the dialog that opens, enter `GOPATH` for the variable name, and `%USERPROFILE%\src\go` for the value.

Two additional variables must be set or modified.  Do these in the Systems Variables section below.  Set the variable `CC` to `x86_64-w64-mingw32-gcc`, and append the string `;C:\fedora\bin` to the `Path` variable (the semicolon is to delimit the path from previous paths).  Close and reopen all cmd.exe or git shell windows for the new environmental variable changes to take effect.

### Test pkg-config

If the above steps were successful, you should be able to use pkg-config from the command line to get a meaningful set of compiler flags.  From a git bash shell, run:

`
pkg-config --cflags --libs gtk+-3.0
`

![pkg-config](https://opensource.conformal.com/wiki/images/5/53/gotk3_pkg-config.png)

If the output looks correct, continue on to the next step.

### Go get gotk3

With a compiler toolchain (MinGW-w64), pkg-config, and GTK with all dependencies installed, you should finally have a working build environment to install gotk3.  From git bash, run:

`
go get github.com/conformal/gotk3/gtk
`

If the above finished without outputting any errors, the install was successful.

### Try an example

To be sure all the needed DLLs are installed, try running the examples provided as part of the gtk package.  Navigate to `$GOPATH/src/github.com/conformal/gotk3/gtk/examples/` and try building each example with `go build` and then running the generated .exe.  If all works fine, your gotk3 install should be ready for developing your own applications.

![Grid Example](https://opensource.conformal.com/wiki/images/3/3a/gotk3_grid.png)

Congratulations, you have successfully installed gotk3 on Windows.  Happy hacking!