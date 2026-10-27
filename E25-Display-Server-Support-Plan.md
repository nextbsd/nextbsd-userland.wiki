# E25: Display server support — plan

> **Repo conventions:** the new repo follows [Source repo conventions](Source-Repo-Conventions) (the nextbsd-xlibs pattern).

Epic: [nextbsd/nextbsd#583](https://github.com/nextbsd/nextbsd/issues/583). **Status: complete** (2026-10-26). Requirements are in place for developing the WindowServer; deferred items are in E12 (hardware Vulkan, nextbsd-mesa#2). The design notes on the epic (rootless display server; core Mesa, GBM and EGL to `/usr`) wait for the WindowServer design.

**Goal:** give NextBSD the base libraries and packages a GNUstep-native **WindowServer** needs, alongside XLibre,
so the maintainer can develop it ([WindowServer plan](https://pkgdemon.github.io/WindowServer-Plan.html)).
The WindowServer itself, and the GNUstep libraries it builds on (libs-back, libs-opal, libs-quartzcore,
libs-corebase), are **built by Gershwin, not by NextBSD** (maintainer, 2026-10-24; same rule as
[E24](E24-GNUstep-Gershwin-Requirements-Direction) D10).

**Audits** (read-only, 2026-10-24):
1. [Inventory and move](E25-Audit-1-Inventory-And-Move)
2. [X-optional builds, the WindowServer plan vs NextBSD, X compatibility](E25-Audit-2-X-Optional-Builds)
3. [Prior art: prefixes, font config, xkb data](E25-Audit-3-Prior-Art)
4. [Mesa without the X client libraries](E25-Audit-4-Mesa-Without-X) (2026-10-25)

Input hotplug design: [nextbsd-kernel#331 audit](https://github.com/nextbsd/nextbsd-kernel/issues/331#issuecomment-6389977596).

## Decided

| # | Decision |
|---|---|
| D1 | **The GNUstep WindowServer becomes the primary display server later; XLibre is kept permanently** as the compatibility server for non-GNUstep X apps, an XQuartz-like role (maintainer, 2026-10-24). Nothing in this epic may degrade X |
| D2 | **No Wayland, ever:** no libwayland, wayland-protocols, Mesa Wayland platform or Xwayland (maintainer, 2026-10-24). Xwayland appears in the audits as prior art only |
| D3 | **New repo `nextbsd/nextbsd-displayserver-support`** holds what both display servers share. X-only pieces stay in nextbsd-xlibs and nextbsd-xlibre; Mesa stays in nextbsd-mesa |
| D4 | **The shared libraries install to `/usr`, not `/usr/X11`** (maintainer, 2026-10-24). Every system in audit 3 keeps the native display server's libraries out of the X prefix (macOS, XQuartz, OpenBSD, Haiku); `/usr/X11` is for XLibre, its drivers and tools, and the X client libraries. Now is the cheapest time: nothing outside these repos links the `/usr/X11` paths yet |
| D5 | **libxkbcommon-x11 stays in nextbsd-xlibs** (it needs libxcb), built from the same pinned tarball and version-locked to the shared libxkbcommon |
| D6 | **libdrm_radeon is kept** on amd64 |
| D7 | **Input through IOKit, not devd** (nextbsd/nextbsd#482): the kernel publishes evdev nodes as `IOHIDDevice` entries (nextbsd-kernel#331, K1–K4) and an IOKit libudev replaces libudev-devd. A WindowServer can also skip libudev and feed libinput's path backend from IOKit notifications itself |
| D8 | **Revised (maintainer, 2026-10-25, [audit 4](E25-Audit-4-Mesa-Without-X), option C): Mesa splits into an X-free core and Mesa's X parts.** Installing only **NextBSD-mesa** pulls in NextBSD-displayserver-support but not NextBSD-xlibs or NextBSD-xlibre. Installing **NextBSD-xlibre** pulls in Mesa and the new **NextBSD-mesa-x11** (GLX, the X11 EGL vendor, glvnd `libGL`/`libGLX`, about 2 MB). Two Mesa builds share one X-free libgallium (patch 0010 moves `loader_dri3_helper.c` into the X frontends). With both installed, the X vendor `50_mesa.json` sorts before `50_mesa_core.json`, so X behaves as before, and GBM is served by the same libgallium. Paths stay in `/usr/X11` for now; moving the core (GBM, EGL, libgallium, glvnd's EGL side) to `/usr` with D4 is a later step, together with the NVIDIA link targets (nextbsd-kernel-extensions-graphics#98). The earlier D8 ("Mesa and cairo builds don't change") still holds for cairo |

## What moves

From audit 1. None of these links an X library.

| Component | Version | From | Installs (D4) |
|---|---|---|---|
| libdrm (+ amdgpu, radeon; vc4 headers on arm64) | 2.4.134, with the platform-bus and render-node patches | xlibs | `/usr/lib/libdrm*.so.*`, `/usr/include/libdrm`, `/usr/share/libdrm/amdgpu.ids` |
| pixman | 0.46.4 | xlibs | `/usr/lib/libpixman-1.so.0` |
| expat | 2.9.0 | xlibs | public `/usr/lib/libexpat.so.1` (base's private `libbsdxml` is unaffected) |
| freetype | 2.15.0 | xlibs | `/usr/lib/libfreetype.so.6` |
| fontconfig (+ gperf host tool) | 2.18.3 | xlibs | `/usr/lib/libfontconfig.so.1`, config `/etc/fonts`, cache `/var/cache/fontconfig`, fonts from `/System/Library/Fonts`, `/Local/Library/Fonts`, `/Network/Library/Fonts`, `~/Library/Fonts`, then `/usr/X11/share/fonts` |
| libxkbcommon (core) | 1.13.2 | xlibs | `/usr/lib/libxkbcommon.so.0`; xkb root `/usr/share/X11/xkb`, extra path `/etc/xkb`, X locale root stays `/usr/X11/share/X11/locale` |
| xkeyboard-config | 2.48 | xlibre | `/usr/share/X11/xkb` |
| epoll-shim | 0.0.20240608 | xlibre | `/usr/lib/libepoll-shim*.so.0` |
| libudev-devd → IOKit libudev | 0.7.0 → own | xlibre | `/usr/lib/libudev.so.0`, `/usr/include/libudev.h` |
| libevdev | 1.14.0 | xlibre | `/usr/lib/libevdev.so.2` |
| mtdev | 1.1.7 | xlibre | `/usr/lib/libmtdev.so.1` |
| libinput | 1.32.0 | xlibre | `/usr/lib/libinput.so.10`, quirks `/usr/share/libinput`, overrides `/etc/libinput` |
| `<linux/input.h>` shim | own | xlibre | **not** `/usr/include/linux` (build scripts read that as "this is Linux"): its own include directory, added through its `.pc` file |

`.pc` files go in `/usr/libdata/pkgconfig`. Library names don't change, so nothing's ABI changes. Builds check
that libinput and libxkbcommon don't link libwayland.

**Stays:** xlibs keeps the X client libraries, libXft, libXfont2, libfontenc and libxkbcommon-x11. xlibre keeps
libepoxy, libxcvt, libpciaccess, xkbcomp (`/usr/X11/bin`), the server, drivers and tools. XLibre is rebuilt with
`xkb_dir=/usr/share/X11/xkb` and compiled keymaps in `/var/db/xkb`.

## Build order and migration

New order: nextbsd-freebsd-compat (and nextbsd-userland, once the IOKit libudev links libIOKit) →
**nextbsd-displayserver-support** → nextbsd-xlibs → nextbsd-mesa → nextbsd-xlibre; gnustep-support and
gershwin-support stage displayserver-support before xlibs. printing-support is unaffected.

Each step keeps `main` green and needs no downstream dispatch (rebuild policy):
1. **displayserver-support** builds the 14 components at today's pins and publishes to `continuous`.
2. **mesa, gnustep-support, gershwin-support** stage displayserver-support before xlibs. Harmless while xlibs
   still ships duplicates (same versions).
3. **xlibre** drops its copies, stages the new repo and moves its xkb paths, in one PR so its overwrite check
   doesn't refuse the files. Its "already staged" test keys on epoll-shim's header (`build-xlibre.sh:278`) and
   must key on libepoxy's.
4. **xlibs** drops its copies last, keeps libxkbcommon-x11, and stages the new repo. Its "base already has X"
   test keys on `/usr/X11` existing (`build-xlibs.sh:235`) and must key on `xproto.pc` instead.
5. The maintainer runs the full chain by hand. Images must **remove the old `/usr/X11` copies in the same
   update**: two copies of freetype or fontconfig in one process is the Mac OS X 10.5 failure (audit 3).

**Config files** live in nextbsd-overlays, which owns `/etc` (nextbsd-pkg#25 decision): `/etc/fonts` and an
`org.nextbsd.fc-cache` launchd job that builds the font cache instead of a post-install script.

**Packages** (nextbsd-pkg#25): a new `NextBSD-displayserver-support`, which NextBSD-xlibs, -mesa, -xlibre,
-gnustep-support and -gershwin-support depend on.

## Kernel and system pieces for the WindowServer

- **Input hotplug:** nextbsd-kernel#331 (K1–K4) → the IOKit libudev (moved from nextbsd-xlibre#8).
- **Display hotplug:** drm-kmod reports connector changes through devctl, which nothing on NextBSD reads. A
  kernel ticket publishes them through the IORegistry; this also fixes XLibre's RandR hotplug (`udev_kms`).
- **Mesa CI checks:** that the GBM EGL platform is present and that glvnd's `libEGL.so.1` doesn't link libX11.

## Notes for the WindowServer (Gershwin side, no NextBSD tickets)

From audit 2, section 5. The plan's design principle fits NextBSD; these are the NextBSD specifics:
- **No D-Bus, no eudev, no libseat:** drop them from the dependency list and configure checks. Use IOKit (or
  libinput's path backend fed from IOKit) for input.
- **launchd owns the WindowServer:** `org.nextbsd.WindowServer` as a LaunchDaemon, with loginwindow as its
  client (Darwin order), output to a log file, never the console (silent boot).
- **Don't hard-code `/dev/dri/card0`:** on a Raspberry Pi the display (vc4) and render (v3d) devices are
  separate; pick the card with connectors.
- **Desktop GL, not GLES:** CARenderer is desktop OpenGL plus GLU. Use `eglGetPlatformDisplay(EGL_PLATFORM_GBM_KHR, …)`,
  `eglBindAPI(EGL_OPENGL_API)` and link `-lEGL -lOpenGL -lGLU`, not `-lGL`.
- **VT switching:** follow XLibre's BSD console code (`VT_PROCESS`, `KD_GRAPHICS`), drop and set DRM master
  around switches, and keep the console from also reading keystrokes.
- **libs-opal** always links X11 today (about a day to make it optional); libs-back's opal graphics is
  X11-only, so start with cairo image surfaces.

NextBSD equivalents of the plan's Devuan packages: NextBSD-mesa (GBM, EGL, GL, GLES2, GLU),
NextBSD-displayserver-support (libdrm, libinput, libxkbcommon, freetype, fontconfig, pixman, libudev),
NextBSD-gnustep-support (cairo, image libraries), NextBSD-gershwin-support (lcms2).

## X apps when the WindowServer is primary

From audit 2, section 6. No Wayland in any of them.
1. **XLibre on its own VT:** works as soon as the WindowServer handles VT switching. Nothing to build.
2. **XLibre started on demand:** a launchd socket for `DISPLAY` starts XLibre when an X app connects, as
   XQuartz does. About a 50-line XLibre patch to take the socket from launchd.
3. **Rootless XLibre inside the WindowServer:** a new XLibre server variant on XLibre's rootless code, drawing
   X windows into shared-memory buffers the WindowServer composites (6–10 weeks), GPU later (4–8 weeks).

The normal `Xorg` stays built and unchanged throughout.

## Tickets

All are sub-issues of the epic. Order follows the migration.

| Ticket | What | Waits on |
|---|---|---|
| [nextbsd-displayserver-support#1](https://github.com/nextbsd/nextbsd-displayserver-support/issues/1) | Scaffold and the 14 components into /usr | — |
| [nextbsd-mesa#4](https://github.com/nextbsd/nextbsd-mesa/issues/4) | Stage the new repo; GBM EGL and no-libX11 checks | #1 |
| [nextbsd-gnustep-support#7](https://github.com/nextbsd/nextbsd-gnustep-support/issues/7) | Stage the new repo | #1 |
| [nextbsd-gershwin-support#8](https://github.com/nextbsd/nextbsd-gershwin-support/issues/8) | Stage the new repo | #1 |
| [nextbsd-xlibre#12](https://github.com/nextbsd/nextbsd-xlibre/issues/12) | Drop moved components; xkb paths to /usr/share/X11/xkb | #1 |
| [nextbsd-xlibs#9](https://github.com/nextbsd/nextbsd-xlibs/issues/9) | Drop moved components (last); keep libxkbcommon-x11 | #1 and the four above |
| [nextbsd-overlays#26](https://github.com/nextbsd/nextbsd-overlays/issues/26) | /etc/fonts, /etc/xkb, /etc/libinput, `org.nextbsd.fc-cache` | #1 |
| [nextbsd-displayserver-support#2](https://github.com/nextbsd/nextbsd-displayserver-support/issues/2) | IOKit libudev (moved from nextbsd-xlibre#8) | #1, nextbsd-kernel#331 (K1–K4: #332–#335) |
| [nextbsd-kernel#338](https://github.com/nextbsd/nextbsd-kernel/issues/338) | DRM connector hotplug through the IORegistry | — |
| [nextbsd-xlibre#13](https://github.com/nextbsd/nextbsd-xlibre/issues/13) | XLibre started on demand through launchd (later) | — |
| [nextbsd-xlibre#14](https://github.com/nextbsd/nextbsd-xlibre/issues/14) | Rootless XLibre inside the WindowServer (parked) | the WindowServer |
| [nextbsd-mesa#9](https://github.com/nextbsd/nextbsd-mesa/issues/9) | Audit 4: Mesa without the X client libraries | — |
| [nextbsd-mesa#10](https://github.com/nextbsd/nextbsd-mesa/issues/10) | Split Mesa: X-free core plus X parts (D8, option C) | #9 |
| [nextbsd-pkg#34](https://github.com/nextbsd/nextbsd-pkg/issues/34) | NextBSD-mesa-x11 package; NextBSD-mesa drops xlibs; xlibre depends on mesa-x11 | nextbsd-mesa#10 |
| [nextbsd-mesa#2](https://github.com/nextbsd/nextbsd-mesa/issues/2) | Hardware Vulkan, no lavapipe (moved from E23) | later; zink needs the D8 shared-libgallium check |
| [nextbsd#572](https://github.com/nextbsd/nextbsd/issues/572) | Retire nextbsd-ports (moved from E23) | Pi 5 hardware check |

Packages: noted on [nextbsd-pkg#25](https://github.com/nextbsd/nextbsd-pkg/issues/25) (a fifth package,
`NextBSD-displayserver-support`).
