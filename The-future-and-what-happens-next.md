## The future of the "gtk for golang" project

We need your help. So where do we go from here?

Even if it is only a language-specific interface to a great library, the user-base has grown over time. We would like to thank all the people involved. Even people who only report a bug have helped us. Unfortunately, all corners and edges are missing, we need even more support.

That's why we now have a call to record the opinions and ideas of the community and to be able to react to them.
Now the question, how does it go on?

## The big todo list:
* Work through all existing bugs and wishes from the issue tracker.
* Support the latest gtk3 version (https://developer.gnome.org/gtk3/stable/)
* The support of the upcoming gtk4 version (https://developer.gnome.org/gtk4/3.98/migrating.html)
* Maybe a switch to a generator (https://github.com/gotk3/gotk3/wiki/gotk3-without-generator)

Maybe we should also make gotk3 more flexible and modular.
The GTK team bundled it like this

**first repository**
* GTK _-> contains cairo and pixbuf_
* ATK
* GDK
* GSK

**second repository**
* GLib
* Gio

**third repository**
* Pango _-> contains also some cairo_

## The next small steps
* Completion of version 0.5 (https://github.com/gotk3/gotk3/milestone/2) with over 35 issues
* Further development to version 0.5.x with new functions / bindings without breaking changes
* Version 0.6 is expected to include major changes to support current trends and future gtk development


## What do you think of that?
Please send your suggestions and ideas to the [Issue 576](https://github.com/gotk3/gotk3/issues/576) in the issue.