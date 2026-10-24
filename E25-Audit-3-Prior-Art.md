# E25 Audit 3: Prior art for shared display-server libraries (prefixes, font config, xkb data)

Scope: where other systems install the libraries that NextBSD plans to move into `nextbsd-displayserver-support` (libdrm, pixman, expat, freetype, fontconfig, libxkbcommon, xkeyboard-config, libinput/libevdev/mtdev/epoll-shim/linux-input shim/libudev). It also covers how systems that run a native window server *and* an X server for compatibility lay these out. This is a research audit only: no PRs, tickets, wiki pushes or workflow runs.

Maintainer constraints applied:
- XLibre is permanent. Long term, the GNUstep WindowServer is primary and XLibre gives compatibility for non-GNUstep X apps.
- No Wayland in NextBSD, ever. Xwayland and wlroots appear below only as prior art for the layering and for the input stack's BSD plumbing. No recommendation depends on Wayland protocols or libraries.
- Darwin patterns come first.

Confidence markers: **[verified]** = checked against a source fetched for this audit. **[recall]** = from well-known documentation or memory and not re-fetched; check before it becomes a wiki fact.

---

## 0. TL;DR recommendation

| Item | Recommendation | Why |
|---|---|---|
| Shared non-X libs (libdrm, pixman, expat, freetype, fontconfig, libxkbcommon) | `/usr/lib`, `/usr/include`, `/usr/share`; `.pc` files in `/usr/libdata/pkgconfig` | Darwin keeps system-wide C libraries in `/usr/lib` and X-only bits in an X prefix (`/usr/X11` on 10.5–10.7, `/opt/X11` for XQuartz). The primary display server must not depend on the compatibility server's prefix. |
| Input stack (libinput, libevdev, mtdev, epoll-shim, libudev shim) | `/usr/lib`, with headers in `/usr/include`. Treat them as display-server SPI (documented as "not for third-party apps"). The `linux/input.h` shim should **not** go in `/usr/include/linux/` (see section 4.4). | Both servers link them. The macOS equivalent (IOHIDFamily/HID event system) is private to the window server, so keep the ABI promise small. |
| fontconfig config | `/etc/fonts` (`fonts.conf`, `conf.d/`), with stock snippets in `/usr/share/fontconfig/conf.avail` | Same on OpenBSD xenocara, Linux and fontconfig's upstream default. It is the path that fontconfig-aware tools and docs assume. |
| fontconfig cache | `/var/cache/fontconfig` | OpenBSD xenocara uses exactly this [verified], as do Linux distros. |
| Default font dirs in `fonts.conf` | `/System/Library/Fonts`, `/Library/Fonts`, `~/Library/Fonts` (plus `/Network/Library/Fonts` if used), then legacy X font dirs | Darwin domain layout. XQuartz does the same: its fonts.conf indexes the macOS font domains [recall]. |
| xkb data (xkeyboard-config) | `/usr/share/X11/xkb`, with admin overrides in `/etc/xkb` (libxkbcommon `xkb-config-extra-path`) | The de facto path that libxkbcommon, xkeyboard-config and XLibre all default to on Linux. The `X11` component is the dataset's name, not a prefix. |
| XLibre / X-only bits | Stay in `/usr/X11` (`libX11`, `libxcb`, `libXft`, xserver, drivers, xkbcomp, X fonts) | Matches Apple's split (X in its own prefix, bridge in system libs). |
| Framework wrapping | Do **not** wrap the C libs as `.framework`s. The GNUstep frameworks (Opal/CoreGraphics, CoreText, QuartzCore) live in `/System/Library/Frameworks` and link `/usr/lib`. A future WindowServer-private framework (SkyLight-style) goes in `/System/Library/PrivateFrameworks`. | Apple never exposes FreeType/fontconfig. It hides third-party code inside frameworks or behind `/usr/lib` SPI. |
| Mesa | Unchanged (own repo). For consistency, move it to `/usr/lib` once the shared libs move, because WindowServer needs GBM/EGL without X. | Same layering argument. Out of scope for this repo. |

---

## 1. macOS / Darwin

### 1.1 Where Apple puts the font, raster, XML and keyboard pieces

- **Apple does not use freetype, fontconfig, pixman or libxkbcommon in the native stack.** The equivalents are closed frameworks:
  - Font parsing: `libFontParser` inside `/System/Library/PrivateFrameworks/FontServices.framework` [recall].
  - Font registry/cache: the `fontd` daemon, with caches under `/private/var/folders/...` [recall].
  - Text layout: CoreText (`/System/Library/Frameworks/CoreText.framework`, and on older systems inside `ApplicationServices.framework`).
  - 2D rasterisation (pixman's role): CoreGraphics (Quartz 2D).
  - Image codecs: ImageIO. Historically ImageIO bundled its own `libPng.dylib`, `libJPEG.dylib`, `libTIFF.dylib` and `libGIF.dylib` in `ImageIO.framework/Versions/A/Resources/` [recall]. **This is the Darwin pattern for third-party C code: vendor it privately behind a framework.**
- **Keyboard layouts** (xkeyboard-config's role) are `.keylayout`/bundle resources under `/System/Library/Keyboard Layouts/` (for example `AppleKeyboardLayouts.bundle`). They are consumed through HIToolbox Text Input Sources and `UCKeyTranslate` [recall]. There is no libxkbcommon equivalent in `/usr/lib`.
- **System-wide open-source C libraries that Apple does export go in `/usr/lib`.** Examples are `libexpat.1.dylib`, `libxml2`, `libz`, `libiconv`, `libsqlite3` and `libcurl`. Each is built from its own opensource.apple.com project. The `/usr/lib/libexpat.1.dylib` symlink chain is visible in [MacPorts #29932](https://lists.macosforge.org/pipermail/macports-tickets/2011-June/084877.html), and macOS's exposure to expat CVEs is in [CVE-2012-1148](https://intel.intruder.io/cves/CVE-2012-1148). **Precedent: expat goes in `/usr/lib`.**
- Since Big Sur, `/usr/lib` dylibs ship only inside the dyld shared cache. That is a packaging detail and does not affect the location convention.

### 1.2 Historical `/usr/X11` (Mac OS X 10.5–10.7) and XQuartz `/opt/X11`

- 10.3–10.4 used `/usr/X11R6`. 10.5 Leopard moved to `/usr/X11` and kept `/usr/X11R6` as a symlink [recall]. It held the full X.Org client stack (`libX11`, `libxcb`, `libXft`, `libXrender`, ...), plus **freetype, fontconfig, pixman, libpng**, Mesa `libGL` (a shim over OpenGL.framework), the `Xquartz` server, xkb data under `/usr/X11/share/X11/xkb`, and X fonts [recall].
- **Leopard's fontconfig was built with `--with-confdir=/usr/X11/lib/X11/fonts`**, and `/etc/fonts` did not exist on Leopard [verified: [xquartz-dev Dec 2007](https://lists.macosforge.org/pipermail/xquartz-dev/2007-December/000158.html), [000155](https://lists.macosforge.org/pipermail/xquartz-dev/2007-December/000155.html), [000062](https://lists.macosforge.org/pipermail/xquartz-dev/2007-December/000062.html)]. The same threads report version-skew failures: system `/usr/X11` fontconfig 2.4.x advertised 2.6.0 in its `.pc`, and `libXft` needed a newer `libfontconfig` than the one the system shipped.
  - **Lesson 1:** freetype and fontconfig were in `/usr/X11` only because nothing outside X used them. Apple's own stack had its own font tech.
  - **Lesson 2:** a second copy of the same library in another prefix (XQuartz updates vs system `/usr/X11`) caused real breakage.
- 10.8 removed X11 from the OS. XQuartz 2.7.x moved to **`/opt/X11`** so it would never collide with OS-owned paths. Later, SIP made `/usr` (except `/usr/local`) read-only anyway [recall]. A `/usr/X11 -> /opt/X11` symlink was installed for compatibility [recall].
- **The bridge library stayed in the OS:** `libXplugin` (`/usr/lib/libXplugin.1.dylib`) is Apple SPI that lets the rootless X server create and update real Quartz windows. It shipped in `/usr/lib` even after X11 itself was dropped [recall]. **The compositing bridge is a system library; the X server and X client libraries are in the X prefix.**

### 1.3 XQuartz as the "native WindowServer primary, X for compatibility" model

This is the closest prior art to NextBSD's end state.

- **Rootless:** each top-level X window becomes a real WindowServer window, created and drawn via Xplugin. The X server's `miext/rootless` layer plus the AppleWM extension let `quartz-wm` cooperate with the native window manager. WindowServer composites X windows like any other window [recall].
- **launchd socket activation of DISPLAY:** a per-user LaunchAgent (`org.xquartz.startx`, previously `org.macosforge.xquartz.startx`) declares a `Sockets` entry. launchd creates a Unix socket in a per-session temp directory and exports `DISPLAY` with it, for example `/private/tmp/com.apple.launchd.XXXX/org.macosforge.xquartz:0`. The first X client to connect launches X11.app/Xquartz. A root-level `privileged_startx` job did the privileged setup (for example `/tmp/.X11-unix`) [verified: [XQuartz FAQ](https://www.xquartz.org/FAQs.html), [xquartz-dev Nov 2012](https://lists.macosforge.org/pipermail/xquartz-dev/2012-November/003706.html), [xquartz-dev Jun 2010](https://lists.macosforge.org/pipermail/xquartz-dev/2010-June/002873.html), [Apple Discussions](https://discussions.apple.com/thread/4157422)].
  - **Direct fit for NextBSD launchd-842:** an `org.nextbsd.xlibre` LaunchAgent with a `Sockets` dictionary (and `SecureSocketWithKey: DISPLAY`) gives on-demand X with no `startx`. This is launchd-842-era functionality, so it fits the baseline.
- **XQuartz fonts:** its `fonts.conf` (in the XQuartz prefix) lists `/System/Library/Fonts`, `/Library/Fonts` and `~/Library/Fonts` alongside X font dirs [recall]. **X apps see the same fonts as native apps.** NextBSD should reproduce this, and it is easier when fontconfig serves both servers from one config.

### 1.4 macOS input and display layering (what "Darwin-faithful" means)

**Input:**

```
HID device ─ IOHIDFamily (kext; DriverKit IOHIDEventService on newer macOS)
   └ IOHIDEventSystem (user space: hidd on macOS, backboardd on iOS)
        └ WindowServer (SkyLight HID→NX/CGEvent translation, event taps, routing)
             └ app's CGEvent/NSEvent queue (AppKit)
```

- Before the HID event system existed, the path was `IOHIDSystem` / `IOHIKeyboard` / `IOHIPointing` in the kernel, feeding WindowServer through a shared-memory event ring [recall].
- Sources [verified]: [IOHIDEventSystem.cpp (IOHIDFamily-700)](https://opensource.apple.com/source/IOHIDFamily/IOHIDFamily-700/IOHIDFamily/IOHIDEventSystem.cpp.auto.html), [IOHIDEventSystem.h](https://opensource.apple.com/source/IOHIDFamily/IOHIDFamily-308/IOHIDFamily/IOHIDEventSystem.h.auto.html). The IOHIDEventSystem service runs inside hidd on macOS and backboardd on iOS ([exploit-db 46298](https://www.exploit-db.com/exploits/46298)). SkyLight does the HID→NX translation ([Apple dev forums 845787](https://developer.apple.com/forums/thread/845787)) and sits between AppKit and the HID stream ([cua.ai write-up](https://cua.ai/blog/inside-macos-window-internals)).

**Display:**

- `IOGraphicsFamily`/`IOFramebuffer` on Intel; `IOMobileFramebuffer`/AppleDCP on Apple Silicon [recall].
- `CoreDisplay.framework` handles display configuration.
- `IOSurface.framework` provides shared GPU buffers between processes. It is the role played by DRM PRIME/dmabuf with GBM buffer objects.
- WindowServer composites with QuartzCore/Metal.

**Locations:**

- WindowServer: `/System/Library/PrivateFrameworks/SkyLight.framework/Resources/WindowServer` on modern macOS. On older releases it lived under `CoreGraphics.framework/Resources/` [recall; not confirmed by a fetched source].
- Its daemon plist: `/System/Library/LaunchDaemons/com.apple.WindowServer.plist`.
- Public client API lives in `CoreGraphics.framework`; private client SPI lives in `SkyLight.framework`.

**What NextBSD can mirror in names and locations (without changing the FreeBSD 15.1 kernel interfaces):**

| macOS | NextBSD analogue | Location |
|---|---|---|
| IOHIDFamily + hidd | kernel evdev(4) + libinput/libevdev/mtdev (+ udev shim over devd) | libs in `/usr/lib`; a future `hidd`-like daemon is optional. Today libinput runs in-process in the server. |
| IOFramebuffer / IOMobileFramebuffer | DRM/KMS (`/dev/dri/card*`) via libdrm | `/usr/lib/libdrm*` |
| IOSurface | GBM buffer objects + dmabuf fds | Mesa (`/usr/lib/libgbm`) |
| CoreGraphics / CoreText (public) | libs-opal, GNUstep CoreText (on cairo/pixman/freetype/fontconfig) | `/System/Library/Frameworks/*.framework` |
| SkyLight (private, hosts WindowServer) | WindowServer-private framework if one is split out | `/System/Library/PrivateFrameworks/SkyLight.framework`-style name (NextBSD naming) |
| WindowServer binary | WindowServer.app | The current plan uses `/System/Library/Services/WindowServer.app/WindowServer` ([WindowServer plan](https://pkgdemon.github.io/WindowServer-Plan.html?v=20260514)) |
| `/opt/X11` (XQuartz) / `/usr/X11` (10.5–10.7) | XLibre and X client libs | `/usr/X11` (keep) |
| `/usr/lib/libXplugin` (rootless bridge) | a future XLibre↔WindowServer rootless bridge library | `/usr/lib` or a private framework, **not** `/usr/X11` |

Note on the WindowServer plan: it lists `libeudev`/`-ludev`, libinput, libxkbcommon, freetype, fontconfig, libdrm/GBM/EGL and cairo (via libs-opal). It names no install prefixes and no font or xkb paths, and libseat is marked "NOT NEEDED" [verified: fetched plan]. The `libeudev`-vs-`-ludev` inconsistency in the plan should resolve to NextBSD's own libudev shim.

---

## 2. Other operating systems shipping X in base, plus ports and distros

### 2.1 OpenBSD xenocara (`/usr/X11R6`)

- `xenocara/lib/` contains **fontconfig, freetype, libdrm, libepoxy, libpng, mesa, pixman, libxcvt, libxkbfile**, all X client libs, and xcb-util [verified: [github.com/openbsd/xenocara/tree/master/lib](https://github.com/openbsd/xenocara/tree/master/lib)].
  - **No libxkbcommon, no expat and no libinput** in xenocara.
  - expat is in OpenBSD *base* (`/usr/lib/libexpat`), not in X [recall]. **Precedent: a BSD base puts expat in `/usr/lib` even when X is in its own prefix.**
  - libxkbcommon and xkeyboard-config: xkeyboard-config is in xenocara under `/usr/X11R6/share/X11/xkb` [recall]. libxkbcommon is a port in `/usr/local` [recall].
- **fontconfig in xenocara:** `BASECONFIGDIR = /etc/fonts`, `FC_CACHEDIR = /var/cache/fontconfig` [verified: [xenocara lib/fontconfig/Makefile.inc](https://raw.githubusercontent.com/openbsd/xenocara/master/lib/fontconfig/Makefile.inc)]. **Even with the libraries in `/usr/X11R6`, OpenBSD puts the config in `/etc/fonts` and the cache in `/var`.** See also [fc-cache(1)](https://man.openbsd.org/fc-cache).
- **Input:** wscons(4) and `xf86-input-ws`; no libinput in base.
  - For Wayland ports, OpenBSD carries `wayland/libinput-openbsd`, "a wscons(4) and kqueue(2) based port of libinput" (libopeninput) [verified: [openports.pl libinput-openbsd](https://openports.pl/path/wayland/libinput-openbsd)].
  - seatd uses a noop backend, and an EuroBSDcon 2023 talk discusses a wscons wlroots backend versus libinput [verified: [Wayland on OpenBSD](https://xenocara.org/Wayland_on_OpenBSD.html), [EuroBSDcon 2023 slides](https://openbsd.unpad.ac.id/papers/eurobsdcon2023-matthieu-wayland-openbsd.pdf)].
  - Relevance to NextBSD: OpenBSD's non-X consumers get their libinput from **ports (`/usr/local`)**, so `/usr/X11R6` was never made a shared prefix. That works because OpenBSD's native console and X do not need libinput.
- **Xenocara's mission statement** is to automate the modular X.Org build and host local changes [verified: [xenocara.org](https://xenocara.org/), [README](https://cgit.xenocara.org/xenocara/plain/README.md)]. It is the closest analogue to NextBSD's pinned-source repos, but it is X-centric by design.

### 2.2 NetBSD (`xsrc/`, `/usr/X11R7`)

- The native X build (`src/external/mit/xorg`, sources in `xsrc`) installs freetype, fontconfig, pixman, libdrm, Mesa and xkeyboard-config into `/usr/X11R7` [recall].
- NetBSD's long-standing practice is to avoid `/etc/X11`.
- In a 2003 thread, Matthieu Herrb proposed `/usr/X11R6/etc/fonts`. Others objected that fontconfig config is not host-specific, so `/etc` is wrong, and suggested `share` [verified: [tech-x11 2003-02](https://mail-index.NetBSD.org/tech-x11/2003/02/16/0005.html), [0001](https://mail-index.NetBSD.org/tech-x11/2003/02/16/0001.html)]. The current native setting was not confirmed in a fetched source. Recall is that NetBSD now uses `/etc/fonts` for native X with the cache in `/var/cache/fontconfig`; verify before citing.
- The pkgsrc fontconfig (`/usr/pkg/etc/fontconfig`) did not see `/usr/X11R7` fonts until `<dir>` entries were added [verified: [hubertf blog 2008](https://www.feyrer.de/NetBSD/bx/blosxom.cgi/nb_20080919_2039.html)]. **This is the "two fontconfigs, two configs" failure mode.**

### 2.3 FreeBSD upstream (ports, `/usr/local`)

- Everything lives in `/usr/local`:
  - `/usr/local/lib`
  - `/usr/local/etc/fonts`
  - fontconfig cache in `/var/db/fontconfig` [recall]
  - `/usr/local/share/X11/xkb`
  - `/usr/local/share/libinput` (quirks)
- **Input:** kernel `evdev(4)`; `devel/evdev-proto` supplies `linux/input.h`; `devel/libepoll-shim`; `devel/libudev-devd` is "a libudev-compatible interface for devd, intended to work with xorg-server and libinput" [verified: [FreshPorts libudev-devd](https://freshports.org/devel/libudev-devd/?branch=2024Q1), [upstream wulf7/libudev-devd](https://github.com/wulf7/libudev-devd)]. Hotplug: libudev-devd's monitor reads devd's event socket (`/var/run/devd.seqpacket.pipe`) and synthesises udev add/remove events. Enumeration scans `/dev/input/event*` and the sysctl device tree [recall].
- Upstream base already vendors expat privately as **`libbsdxml`** (renamed, to avoid clashing with the ports expat). Base also has `/usr/lib/private` for libraries without a public ABI promise [recall]. NextBSD inherits both. **Decision point:** fontconfig can link `libbsdxml` via a small shim (renamed symbols/headers). Shipping a public `libexpat` in `/usr/lib` matches Darwin but must not collide with `libbsdxml`'s header name (`bsdxml.h`), and it doesn't.

### 2.4 Linux distributions (`/usr`)

- Everything is in `/usr/lib` / `/usr/include` / `/usr/share`:
  - fontconfig: `/etc/fonts` (config), `/usr/share/fontconfig/conf.avail` (stock snippets), `/var/cache/fontconfig` (system cache), `~/.cache/fontconfig` (user cache).
  - xkb data: `/usr/share/X11/xkb`. libxkbcommon defaults its `xkb-config-root` to xkeyboard-config's install path, and `xkb-config-extra-path` defaults to `$sysconfdir/xkb` (`/etc/xkb`) [verified: [xkbcommon docs](https://xkbcommon.org/doc/current), [meson_options](https://mirrors.sustech.edu.cn/AOSP/external/libxkbcommon/meson_options.txt), [PTXdist usage](https://lore.ptxdist.org/ptxdist/20250908072413.3509744-1-m.olbrich@pengutronix.de/t)].
  - libinput quirks: `/usr/share/libinput`, plus `/etc/libinput/local-overrides.quirks`.
  - libdrm `amdgpu.ids`: `/usr/share/libdrm`.
- Since X.Org 7.0, distros have not used an `/usr/X11R6`-style prefix at all. The `X11` component survives only in data paths (`/usr/share/X11/xkb`, `/usr/share/X11/locale`).

---

## 3. Non-X display servers and what they share with X stacks

| System | Shares with X stacks | Layout and notes |
|---|---|---|
| **Haiku app_server** | freetype (font rendering in app_server's FontManager); Mesa for GL | No fontconfig: app_server indexes `/boot/system/data/fonts` itself. Input comes from the separate **input_server** process with add-ons (device/filter/method), which forwards to app_server over a port: the same split as macOS hidd → WindowServer. Libraries are in `/boot/system/lib` [recall]. **X compatibility:** **Xlibe** implements Xlib on top of the Haiku API with no X server, enough for cairo and GTK [verified: [github.com/waddlesplash/xlibe](https://github.com/waddlesplash/xlibe), [Haiku contract report Dec 2021](https://haiku-os.org/blog/waddlesplash/2022-01-10_haiku_contract_report_december_2021), [OSNews](https://www.osnews.com/story/134362/xlibe-an-xlib-x11-compatibility-layer-for-haiku/)]. |
| **SerenityOS WindowServer** | Nothing in base. LibGfx does fonts (own bitmap fonts plus TrueType/OpenType parsing); keymaps are its own JSON format; input reads kernel `/dev/input/*` devices directly | freetype and fontconfig exist only as Ports for third-party apps [recall]. Fully self-contained. |
| **Arcan** | freetype (vendored or system), libdrm/GBM/EGL (egl-dri platform), libinput **or** raw evdev, libxkbcommon in some tools; X compat via Xarcan (an X server that renders into Arcan, the same idea as XQuartz) | Installs into the normal prefix (`/usr` or `/usr/local`), with its own resource dirs for fonts and scripts. It has a native OpenBSD wscons input platform [recall]. |
| **wlroots compositors on upstream FreeBSD** (prior art only) | libinput, libevdev, mtdev, epoll-shim, libudev-devd, libxkbcommon, xkeyboard-config, libdrm, pixman, Mesa: **exactly the proposed nextbsd-displayserver-support set** | All in `/usr/local`, shared with Xorg. libseat/seatd handles VT and device-fd brokering; the hotplug path is described in 2.3. Xwayland is the rootless X compatibility server. This shows the same dependency set serving an X server and a non-X server from one prefix. |
| **Xwayland** (prior art for "rootless X feeding a non-X compositor") | Xserver core, glamor (GBM/EGL), libdrm, pixman, xkb data | The compositor launches it on demand (lazy). Each X toplevel becomes a native surface, and the compositor runs an embedded X window manager. **Placement:** the server binary is in the X prefix and the shared libs are in the system prefix. Same lesson as XQuartz. No Wayland component is proposed for NextBSD. |
| **Plan 9 / plan9port** | Native: nothing (own font and subfont format, `/dev/draw`, rio) | plan9port's `devdraw` and `fontsrv` use X11, or Cocoa on macOS, plus fontconfig/freetype on Unix to bridge host fonts [recall]. Shows that host font enumeration goes through fontconfig even for an exotic stack. |

**Pattern:**
- Systems with an X compatibility layer (macOS/XQuartz, Haiku/Xlibe, Arcan/Xarcan, the Xwayland model) keep the **compatibility layer in its own place**.
- Libraries used by the **native** server either belong to the system (`/usr/lib`, `/boot/system/lib`) or are private to the native server.
- No surveyed system puts the native server's dependencies under the X prefix. OpenBSD and Leopard put shared libs in the X prefix only because X was the only consumer.

---

## 4. Recommendation for NextBSD

### 4.1 Prefixes

- `nextbsd-displayserver-support` installs to **`/usr`**:
  - libraries → `/usr/lib`
  - headers → `/usr/include` (`/usr/include/freetype2`, `/usr/include/fontconfig`, `/usr/include/libdrm`, `/usr/include/pixman-1`, `/usr/include/xkbcommon`, `/usr/include/libinput.h`, ...)
  - data → `/usr/share` (`/usr/share/libdrm`, `/usr/share/libinput`, `/usr/share/X11/xkb`, `/usr/share/fontconfig`)
  - `.pc` files → **`/usr/libdata/pkgconfig`**, the base convention NextBSD inherits from upstream, with pkgconf's default path including it.
- **Rationale (Darwin first):**
  - Apple's exported open-source C libraries are in `/usr/lib`.
  - The X world is in its own prefix (`/usr/X11` on 10.5–10.7, `/opt/X11` for XQuartz).
  - The native WindowServer is primary and XLibre is compatibility, so the shared stack belongs to the system, not to X.
  - Keep `/usr/X11` strictly for XLibre, X client libs (`libX11`, `libxcb`, `libXft`, `libXrender`, ...), drivers, xkbcomp and X bitmap fonts.
- **Frameworks:**
  - Don't framework-wrap freetype, fontconfig, pixman or libdrm. Apple never exposes these as frameworks, and GNUstep/libs-back, libs-opal, cairo and XLibre all find them via pkg-config.
  - Darwin-style framework placement applies one layer up: Opal/CoreGraphics, CoreText and QuartzCore in `/System/Library/Frameworks`.
  - If WindowServer later grows a private client/server SPI library (window registry, event routing, the rootless bridge for XLibre), name it SkyLight-style in `/System/Library/PrivateFrameworks/` with an `org.nextbsd.*` identifier.
- **expat:**
  - Option A (Darwin-faithful): public `/usr/lib/libexpat.so.1` + `/usr/include/expat.h`. Apple and OpenBSD both do this.
  - Option B: build fontconfig against base `libbsdxml` and ship no new expat.
  - Recommend **A**. It removes a non-upstream patch from fontconfig and matches Darwin/OpenBSD. Confirm that nothing in base links both.
- **Input stack ABI posture:**
  - Install public (`/usr/lib`) because two separately built servers (XLibre's `xf86-input-libinput`, and WindowServer via libs-back) must link it.
  - Document it as display-server SPI, the analogue of IOHIDFamily/HID event system, which apps never touch. `/usr/lib/private` (an upstream base convention) was considered but rejected: pkg-config and headers for cross-repo consumers get awkward.

### 4.2 fontconfig

- `--sysconfdir=/etc` → **`/etc/fonts/fonts.conf`** + `/etc/fonts/conf.d/`, with templates in `/usr/share/fontconfig/conf.avail`.
- Cache in **`/var/cache/fontconfig`**; user cache in `~/.cache/fontconfig`. The latter could be `~/Library/Caches/fontconfig` via `<cachedir>` for Darwin flavour, which is cheap to do and matches `~/Library/Caches`.
- `FC_DEFAULT_FONTS` and `fonts.conf` `<dir>` entries:
  - `/System/Library/Fonts`
  - `/Library/Fonts`
  - `~/Library/Fonts`
  - `/Network/Library/Fonts` (optional)
  - `/usr/X11/share/fonts/{TTF,OTF,Type1}` (X bitmap/core fonts as needed by XLibre)
- XQuartz does the same: X and native apps see one font set [recall].
- Why `/etc` and not something under `/Library/Preferences`: fontconfig is a Unix library. OpenBSD (with X in its own prefix), Linux and upstream all use `/etc/fonts`, and every fontconfig doc assumes it. Darwin itself keeps Unix-library config in `/etc` (`/private/etc`).
- The `fc-cache` run belongs in a launchd job (a `RunAtLoad` or `WatchPaths` job on the font dirs, `org.nextbsd.fc-cache`) rather than a post-install script. That is the Darwin pattern standing in for fontd.

### 4.3 xkb data

- xkeyboard-config → **`/usr/share/X11/xkb`**. Build libxkbcommon with `-Dxkb-config-root=/usr/share/X11/xkb -Dxkb-config-extra-path=/etc/xkb -Dx-locale-root=/usr/X11/share/X11/locale`.
  - Keep the X locale (Compose) data where `libX11` installs it. libxkbcommon needs it for Compose; or move `libX11`'s locale data with it.
- XLibre: configure `xkb_dir=/usr/share/X11/xkb` and `xkb_output_dir=/var/db/xkb` (compiled-keymap cache). xkbcomp stays in `/usr/X11/bin`, with XLibre's `xkb_bin_dir=/usr/X11/bin`.
- Future Darwin-faithful layouts (`.keylayout`-style under `/System/Library/Keyboard Layouts`) are out of scope. A WindowServer could later translate them, but libxkbcommon plus xkeyboard-config is the shared path for now.

### 4.4 `linux/input.h` shim and libudev

- Do **not** install `/usr/include/linux/input.h`. Many configure and meson scripts test for `<linux/*.h>` to detect Linux, and a bare `/usr/include/linux/` would misdetect base and third-party software.
- Options:
  - Install as `/usr/include/evdev-shim/linux/{input.h,input-event-codes.h}` and add `-I` via its `.pc` (`Cflags`).
  - Or generate from base's `<dev/evdev/input.h>` (upstream ports' `evdev-proto` takes the same approach).
- libudev: install the shim as `libudev.so` (soname compatible with libudev-devd) + `/usr/include/libudev.h` + `libudev.pc`. Hotplug comes from devd's seqpacket socket. A later Darwin-ish refinement could feed it from a launchd-managed device-event service, but devd is fine now.

### 4.5 Cost of moving compiled-in paths (`/usr/X11` → `/usr`)

| Component | Compiled-in path | What breaks if mismatched | Mitigation |
|---|---|---|---|
| libxkbcommon | `DFLT_XKB_CONFIG_ROOT`, extra path, X locale root | Keymap compile fails, so no keyboard in WindowServer or XLibre's libinput driver path | Rebuild; `XKB_CONFIG_ROOT` env override exists; transition symlink `/usr/X11/share/X11/xkb → /usr/share/X11/xkb` |
| xkeyboard-config | `xkb_base` in `xkeyboard-config.pc` | Consumers built later pick up the wrong root | Rebuild consumers after it |
| XLibre | `XKB_BASE_DIRECTORY`, xkbcomp bin dir, xkb output dir; `-xkbdir` runtime flag exists | X keyboard init fails ("XKB: Failed to compile keymap") | Rebuild XLibre in the same chain run; `-xkbdir` as an emergency override |
| fontconfig | `CONFDIR`, `FC_CACHEDIR`, `FC_DEFAULT_FONTS`, `FONTCONFIG_PATH` default | Fonts missing (Leopard-style); stale caches are keyed by dir path and mtime | `fc-cache -f` after upgrade (launchd job); `FONTCONFIG_FILE` override; delete the old `/usr/X11/var/cache/fontconfig` |
| libdrm | `/usr/share/libdrm/amdgpu.ids` | Only marketing names for AMD GPUs are lost; harmless | Rebuild |
| libinput | quirks dir `/usr/share/libinput`, override dir `/etc/libinput` | Missing device quirks (touchpads) | Rebuild |
| Mesa | `drirc.d` path; links libdrm/expat by soname | None if sonames are unchanged and `ldconfig` sees `/usr/lib` | Keep sonames identical |
| All shared libs | DT_NEEDED is soname-only, but any **RUNPATH `/usr/X11/lib`** in consumers would keep loading old copies | Two copies of `libfreetype.so.6`/`libfontconfig.so.1` loaded in one process (the Leopard failure mode) | Remove the old copies from `/usr/X11/lib` in the same image (ObsoleteFiles-style list); audit consumers with `readelf -d` for RUNPATH |
| pkg-config | `.pc` moves from `/usr/X11/lib/pkgconfig` to `/usr/libdata/pkgconfig` | Downstream repos (xlibs, mesa, xlibre, libs-back) silently find nothing or stale `.pc` files | Update `PKG_CONFIG_PATH` in each downstream repo's build scripts |
| Third-party packages | ports in `/usr/local` may ship their own freetype/fontconfig | Duplicate libraries in mixed processes | Document that base provides them, and consider ports `USES` overrides later |

**Overall cost:**
- One coordinated rebuild of the chain: support → xlibs → mesa → xlibre → libs-back/WindowServer. There is no runtime ABI change, because sonames and symbols are identical.
- Per the rebuild-chain policy, this needs a manual full-chain run.
- The hard parts are removing stale `/usr/X11/lib` copies on upgraded systems and finding hard-coded `/usr/X11` paths in build scripts.
- Doing it now, before WindowServer ships and before third-party code links the `/usr/X11` paths, is the cheapest time it will ever be.

### 4.6 XLibre as compatibility server (from the XQuartz model)

- XLibre stays in `/usr/X11` and links the `/usr` shared libs.
- Activate it on demand with a per-user launchd agent that has a `Sockets` entry and `SecureSocketWithKey: DISPLAY`, exactly like XQuartz's `org.xquartz.startx`, but with an `org.nextbsd.*` label.
- Long term, a rootless mode would make each X toplevel a WindowServer window. That needs a bridge library analogous to `libXplugin`; put it in `/usr/lib` or `/System/Library/PrivateFrameworks`, not `/usr/X11`. The X-side backend lives in XLibre.
- No Wayland protocols or libraries are involved.

---

## Sources

Fetched or confirmed for this audit:
- WindowServer plan: https://pkgdemon.github.io/WindowServer-Plan.html?v=20260514
- Leopard fontconfig confdir: https://lists.macosforge.org/pipermail/xquartz-dev/2007-December/000158.html , .../000155.html , .../000062.html , .../000151.html , .../000153.html
- XQuartz launchd/DISPLAY: https://www.xquartz.org/FAQs.html , https://lists.macosforge.org/pipermail/xquartz-dev/2012-November/003706.html , https://lists.macosforge.org/pipermail/xquartz-dev/2010-June/002873.html , https://discussions.apple.com/thread/4157422
- IOHIDEventSystem: https://opensource.apple.com/source/IOHIDFamily/IOHIDFamily-700/IOHIDFamily/IOHIDEventSystem.cpp.auto.html , https://opensource.apple.com/source/IOHIDFamily/IOHIDFamily-308/IOHIDFamily/IOHIDEventSystem.h.auto.html , https://www.exploit-db.com/exploits/46298 , https://developer.apple.com/forums/thread/845787 , https://cua.ai/blog/inside-macos-window-internals
- macOS expat in /usr/lib: https://lists.macosforge.org/pipermail/macports-tickets/2011-June/084877.html
- Xenocara lib tree: https://github.com/openbsd/xenocara/tree/master/lib ; fontconfig paths: https://raw.githubusercontent.com/openbsd/xenocara/master/lib/fontconfig/Makefile.inc ; https://xenocara.org/ ; https://man.openbsd.org/fc-cache
- OpenBSD Wayland ports (prior art): https://xenocara.org/Wayland_on_OpenBSD.html , https://openports.pl/path/wayland/libinput-openbsd , https://openbsd.unpad.ac.id/papers/eurobsdcon2023-matthieu-wayland-openbsd.pdf
- NetBSD fontconfig: https://mail-index.NetBSD.org/tech-x11/2003/02/16/0005.html , https://mail-index.NetBSD.org/tech-x11/2003/02/16/0001.html , https://www.feyrer.de/NetBSD/bx/blosxom.cgi/nb_20080919_2039.html
- libudev-devd: https://freshports.org/devel/libudev-devd/?branch=2024Q1 , https://github.com/wulf7/libudev-devd , https://bugs.freebsd.org/bugzilla/show_bug.cgi?id=234638
- libxkbcommon options: https://xkbcommon.org/doc/current , https://lore.ptxdist.org/ptxdist/20250908072413.3509744-1-m.olbrich@pengutronix.de/t
- Haiku Xlibe: https://github.com/waddlesplash/xlibe , https://haiku-os.org/blog/waddlesplash/2022-01-10_haiku_contract_report_december_2021 , https://www.osnews.com/story/134362/xlibe-an-xlib-x11-compatibility-layer-for-haiku/

Recall-only items to verify before wiki publication:
- exact 10.5–10.7 `/usr/X11` contents
- `libXplugin` location after 10.8
- XQuartz `fonts.conf` dir list
- SkyLight `Resources/WindowServer` path
- ImageIO bundled codec dylibs
- NetBSD current native fontconfig paths
- upstream ports fontconfig cache dir (`/var/db/fontconfig`)
- libudev-devd's devd socket path
- Arcan/SerenityOS details
