See [the official GTK instructions for macOS](https://www.gtk.org/docs/installations/macos/).

## Homebrew

If you are using [Homebrew](https://brew.sh), the following is all you need to do to get started developing:

```bash
% brew install pkg-config gtk+3 adwaita-icon-theme
% go get github.com/gotk3/gotk3/gtk
```

This will allow you to create native (Quartz) GTK apps on macOS:

![screenshot](https://i.postimg.cc/vHqfZj87/Screen-Shot-2020-03-07-at-11-14-25.png)