# Mutter

Mutter is a Wayland display server and X11 window manager and compositor library.

When used as a Wayland display server, it runs on top of KMS and libinput. It
implements the compositor side of the Wayland core protocol as well as various
protocol extensions. It also has functionality related to running X11
applications using Xwayland.

When used on top of Xorg it acts as a X11 window manager and compositing manager.

It contains functionality related to, among other things, window management,
window compositing, focus tracking, workspace management, keybindings and
monitor configuration.

Internally it uses a fork of Cogl, a hardware acceleration abstraction library
used to simplify usage of OpenGL pipelines, as well as a fork af Clutter, a
scene graph and user interface toolkit.

Mutter is used by, for example, GNOME Shell, the GNOME core user interface, and
by  Gala, elementary OS's window manager. It can also be run standalone, using
the  command "mutter", but just running plain mutter is only intended for
debugging purposes.

## Contributing

To contribute, open merge requests at https://gitlab.gnome.org/GNOME/mutter.

It can be useful to look at the documentation available at the
[Wiki](https://gitlab.gnome.org/GNOME/mutter/-/wikis/home).

## Coding style and conventions

See [HACKING.md](./HACKING.md).

## Aid 8550 Ubuntu 22 build notes

This branch is based on mutter 42.9 and carries an Aid 8550 specific KMS
primary-plane selection workaround for downstream Qualcomm DRM stacks that
report every primary plane as usable with every CRTC.

Build on the target Ubuntu 22 aarch64 system:

```sh
sudo apt build-dep mutter

meson setup obj-force-gbm1 \
  -Dprofiler=false \
  -Dtests=false

ninja -C obj-force-gbm1 src/libmutter-10.so.0.0.0
```

On this target, make sure the build links against the Ubuntu system GBM library:

```text
/lib/aarch64-linux-gnu/libgbm.so.1
```

Do not link the replacement mutter library against the Qualcomm GBM library under
`/opt/qti/usr/lib`, otherwise GNOME Shell may fail during GBM/EGL
initialization.

The build output is:

```text
obj-force-gbm1/src/libmutter-10.so.0.0.0
```

To deploy manually:

```sh
sudo systemctl stop gdm

sudo cp -a /usr/lib/aarch64-linux-gnu/libmutter-10.so.0.0.0 \
  /usr/lib/aarch64-linux-gnu/libmutter-10.so.0.0.0.bak.$(date +%Y%m%d-%H%M%S)

sudo install -m 0644 obj-force-gbm1/src/libmutter-10.so.0.0.0 \
  /usr/lib/aarch64-linux-gnu/libmutter-10.so.0.0.0

sudo ldconfig
sudo systemctl restart gdm
```

For CI packaging, package the replacement file at:

```text
/usr/lib/aarch64-linux-gnu/libmutter-10.so.0.0.0
```

Use a downstream package version such as `42.9-0ubuntu1+aid8550.1` so the
installed library can be audited and rolled back with normal package tooling.

## Git messages

Commit messages should follow the [GNOME commit message
guidelines](https://wiki.gnome.org/Git/CommitMessages). We require an URL
to either an issue or a merge request in each commit. Try to always prefix
commit subjects with a relevant topic, such as `compositor:` or
`clutter/actor:`, and it's always better to write too much in the commit
message body than too little.

## Default branch

The default development branch is `main`. If you still have a local
checkout under the old name, use:
```sh
git checkout master
git branch -m master main
git fetch
git branch --unset-upstream
git branch -u origin/main
git symbolic-ref refs/remotes/origin/HEAD refs/remotes/origin/main
```

## License

Mutter is distributed under the terms of the GNU General Public License,
version 2 or later. See the [COPYING][license] file for detalis.

[bug-tracker]: https://gitlab.gnome.org/GNOME/mutter/issues
[license]: COPYING
