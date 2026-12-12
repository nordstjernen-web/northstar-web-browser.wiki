Northstar Web Browser builds and runs on [Alpine Linux](https://alpinelinux.org/). This page collects the background: packaging status, how to build it yourself, and what is specific to Alpine and musl.

## Screenshots
Northstar browser running on Alpine Linux:
<img width="1278"  alt="image" src="https://github.com/user-attachments/assets/fa363cee-4fb9-4cab-9635-a1966f064a20" />

<img width="1281"  alt="image" src="https://github.com/user-attachments/assets/a6fc36ee-2169-433a-85cc-ffdd7e972af6" />


## Background

Northstar is a minimalist web browser written in C with a GTK 4 interface. It has its own engine and does not embed Gecko, WebKit or Blink: one process, one page per window, GPL-3.0-or-later.

Alpine is a good fit for it, and a useful test platform:

* **Small base, small browser.** Alpine is built around musl libc and BusyBox. Northstar's own binary is about 13 MB and its dependencies are ordinary Alpine packages (GTK 4, curl, OpenSSL, SQLite, the media decoders).
* **musl is a second C library to test against.** Alpine is the one supported platform that does not use glibc, so it catches assumptions that the other Linux builds hide. Several real bugs were found this way (see [musl-specific notes](#musl-specific-notes)).
* **It is built on every change.** A CI job builds Northstar in an `alpine:3.25` container and loads a page headlessly as a smoke test (`.github/workflows/musl.yml`, `scripts/ci-musl.sh`). The nightly builds also produce an Alpine package.

## Package status

Northstar has been proposed for the Alpine `testing` repository as `northstar-browser`:

Merge request:
https://gitlab.alpinelinux.org/alpine/aports/-/merge_requests/105875

The merge request is open and not yet merged, so `apk add northstar-browser` does not work yet. Until it lands, build from source as described below.

Upstream fetches four subprojects through meson wraps. The aport lists them as sources at the pinned revisions so the package builds fully offline:

| Subproject | Used for |
|------------|----------|
| lexbor | HTML and CSS parsing |
| QuickJS | JavaScript |
| WAMR | WebAssembly |
| Wuffs | image decoding |

## Building from source

Tested on Alpine 3.25 (x86_64). Alpine 3.21 is the oldest release expected to work, and sound needs SDL 3, which Alpine ships from 3.22.

Enable the `community` repository in `/etc/apk/repositories`, then install the build dependencies:

```sh
apk add build-base clang ccache pkgconf meson ninja git python3 \
    gtk4.0-dev curl-dev openssl-dev libpsl-dev \
    harfbuzz-dev fribidi-dev cairo-dev fontconfig-dev freetype-dev \
    sqlite-dev zlib-dev libavif-dev sdl3-dev libseccomp-dev linux-headers \
    dav1d-dev libvpx-dev openh264-dev opus-dev libthai-dev \
    opusfile-dev libvorbis-dev enchant2-dev \
    libepoxy-dev glslang-dev \
    fontconfig font-dejavu ca-certificates
```

Build as an ordinary user:

```sh
git clone --depth 1 https://github.com/nordstjernen-web/northstar-web-browser
cd northstar-web-browser
CC="ccache clang" meson setup builddir -Db_lto=false --buildtype=release
meson compile -C builddir
```

`-Db_lto=false` keeps the build short: about two minutes on six cores. Leave it out for a link-time-optimised binary, which takes considerably longer.

Run it from the build directory, or install it under `/usr/local` with a desktop entry:

```sh
./builddir/src/gtk/northstar https://example.com
doas meson install -C builddir
```

A quick check that needs no display:

```sh
./builddir/src/gtk/northstar --headless --url=https://example.com --dump=text
```

Northstar refuses to run as root. In a container where root is the only user, set `NS_ALLOW_ROOT=1`.

## A desktop to run it on

A fresh Alpine install has no graphical environment. Any desktop that can run GTK 4 applications works; XFCE is a light choice:

```sh
setup-xorg-base
apk add xfce4 xfce4-terminal lightdm-gtk-greeter dbus elogind polkit-elogind \
    adwaita-icon-theme font-dejavu font-noto
rc-update add dbus && rc-update add elogind && rc-update add lightdm
```

Install `font-noto` or another broad font set; with only DejaVu many pages show missing glyphs. Chinese, Japanese and Korean text needs `font-noto-cjk` as well, and emoji need `font-noto-emoji`; without them those characters show as empty boxes.

### In VirtualBox

* Add `virtualbox-guest-additions` and `virtualbox-guest-additions-x11`, and enable the `virtualbox-guest-additions` and `virtualbox-drm-client` services.
* Use the VMSVGA graphics controller **with 3D acceleration enabled**. Without it the guest renders but the VirtualBox window stays black.
* Do not install `xf86-video-vmware`; on Alpine 3.25 it crashes the X server at start. The kernel's `vmwgfx` driver with X's built-in modesetting driver works.
* If the login screen never appears and boot waits two minutes at "Waiting for uevents to be processed", `udevd` crashed during device detection. Running `udevadm trigger --action=add` and restarting `lightdm` recovers it.

## musl-specific notes

Things in Northstar that exist because of musl, all found on Alpine:

* **Thread stacks.** musl's default thread stack is 128 KiB, against 8 MiB on glibc. Deeply nested pages, deep JavaScript recursion in workers and deeply nested SVG images overflowed it. The engine thread and workers now get explicit large stacks, and the Linux binary asks for 2 MiB default thread stacks, which musl honours.
* **Sandbox.** The seccomp filter refuses `tkill` on glibc builds but allows it on musl, whose thread signalling needs it.
* **Full feature set.** The Alpine build has the same decoders as the other Linux builds: AV1 (dav1d), VP9 (libvpx), H.264 (OpenH264), Opus and Vorbis sound, plus Thai word breaking and spell checking through Enchant.

## Other browsers on Alpine

Firefox and Chromium are packaged in Alpine `community`. Northstar is aimed at a different spot: a browser small enough to build from source in a couple of minutes on the machine it runs on.

## Links

* Source: https://github.com/nordstjernen-web/northstar-web-browser
* Homepage: https://nordstjernen.org/northstar-browser/
* Build documentation: [docs/building.md](https://github.com/nordstjernen-web/northstar-web-browser/blob/main/docs/building.md)
* Alpine merge request: https://gitlab.alpinelinux.org/alpine/aports/-/merge_requests/105875
