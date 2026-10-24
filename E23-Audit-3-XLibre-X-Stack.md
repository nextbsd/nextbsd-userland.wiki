# Audit 03: XLibre and the X11 stack below the desktop, and how to cross-build it

> Audit for the [E23 Display server & graphics stack plan](E23-Display-Server-Graphics-Stack-Plan), 2026-10-24. Read-only research; nothing was changed or triggered.

*Angle: the X server, drivers, the libraries and data under them, the input stack, and how to cross-build all of it the way NextBSD builds `nextbsd-contrib`. The Mesa driver matrix, the LLVM build and prior art/layout are covered by other audits. Here Mesa shows up only as a dependency boundary.*

*Date of research: 2026-10-23/24. Read-only. Clones are in a local working copy.*

Markers: **[V]** = verified from a cited source. **[I]** = inference, not verified.

---

## 0. Scope (as revised by the maintainer)

The baseline is the **minimal X set Gershwin-on-NextBSD installs today from FreeBSD packages**. It is lines 29-37 of `gershwin-desktop/gershwin-desktop` `targets/nextbsd/pkglist.txt` **[V]**:

```
xlibre-minimal
xlibre-xf86-input-evdev     xlibre-xf86-input-joystick  xlibre-xf86-input-keyboard
xlibre-xf86-input-mouse     xlibre-xf86-input-synaptics xlibre-xf86-input-vmmouse
xlibre-xf86-video-scfb      xlibre-xf86-video-vesa
```

Four tools from the same file are added to that scope: `xdotool` (Whisper), `xset` (Energy pane), `setxkbmap` (Keyboard pane) and `xinput` (Mouse pane). `mesa-dri` (line 44) belongs to the Mesa audit.

**Where this set came from [V].** nextbsd/nextbsd commit `1883bd8` ("pkglist: ship git + minimal XLibre X server (laptop/VM drivers)") baked it into the image. The reason given there: installing a multi-GB X set into the swapless, RAM-backed live-ISO overlay OOM-kills the system (nextbsd#326). Commit `a4d344a` added Gershwin's build deps on top. Commit `3564c03` dropped all of it ("+24 min ISO build, ~5.7 GB image"). Today nextbsd/nextbsd `pkglist.txt` contains only `pkg`. Gershwin bakes the X set into its own ISO, and the wiki's manual route is `pkg install -y xlibre git` (wiki "Installing Gershwin Desktop").

**What Gershwin's Bootstrap already brings [V].** `gershwin-developer/Library/Scripts/bootstrap.sh` installs `Library/OSSupport/nextbsd.txt` with `pkg install`. That list includes `libxcb xcb-util xcb-util-cursor xcb-util-wm libXrandr libXft libXt libXcomposite cairo freeglut dbus xrandr xdotool ...`. The comment in Gershwin's `pkglist.txt` says the only gap is "the X *server* + drivers". This boundary is discussed in §2.3 and §7, and it is one of the biggest risks: those FreeBSD packages pull their own libX11, libxcb, freetype and mesa-libs into `/usr/local`.

---

## 1. XLibre

### 1.1 Release to pin

| | Value | Source |
|---|---|---|
| Upstream | `github.com/X11Libre/xserver`. Drivers are separate repos `X11Libre/xf86-{input,video}-*`. X11Libre also mirrors fdo libraries (`mirror.fdo.*`) but hosts only the server and drivers itself | `gh api orgs/X11Libre/repos` **[V]** |
| Release branches | `release/25.0`, `release/25.1`, `release/25.2` | **[V]** |
| Newest release | **`xlibre-xserver-25.2.2`** (2026-07-23, release/25.2) | GitHub releases **[V]** |
| Also current | `xlibre-xserver-25.1.9` (2026-07-27). This is what FreeBSD ports ship (`Makefile.version`: 25 / 1.9), so it is what Gershwin runs today | **[V]** |
| Tarballs | **None.** Releases have no assets. FreeBSD ports fetch the GitHub tag archive (`USE_GITHUB`, `GH_TAGNAME=xlibre-xserver-${PORTVERSION}`). NextBSD would pin tag + SHA-256 of the archive | **[V]** |
| Module ABI dir | `lib/xorg/modules/xlibre-25/`. The loader also searches `xlibre-25.0/` and then the unversioned `lib/xorg/modules/` (`hw/xfree86/loader/loadmod.c:261-269`) | **[V]** |

**Recommendation:** pin **25.2.2**. It is the newest release, and the 25.2 branch already contains two fixes that FreeBSD ports still carry as patches (seatd `XSERVER_PLATFORM_BUS`, `SlowBcopy.c`) **[V]**. The fallback is 25.1.9, which matches what is tested on Gershwin today.

### 1.2 Build system and options

The server uses **meson** (≥ 0.61). Starting point for NextBSD, adapted from FreeBSD's `Makefile.common` (reference only, not build input) **[V]**:

```
-Dxorg=true -Dxephyr=false -Dxnest=false -Dxvfb=false -Dxwin=false -Dxquartz=false
-Dglamor=true -Dgbm=true -Ddrm=true -Dglx=true
-Dudev=<see §3> -Dudev_kms=<see §3> -Dhal=false -Dsystemd_logind=false -Dseatd_libseat=false
-Dsuid_wrapper=false -Dxselinux=false -Ddtrace=false -Ddocs=false -Ddevel-docs=false
-Dlibunwind=false -Dsha1=libmd -Dxcsecurity=true -Dfallback_input_driver=libinput
-Dlog_dir=/var/log -Ddefault_font_path=<layout-specific>,built-ins
-Dxkb_dir=<prefix>/share/X11/xkb -Dxkb_bin_dir=<prefix>/bin -Dlegacy_nvidia_padding=true(amd64)
```

FreeBSD enables `legacy_nvidia_padding`/`legacy_nvidia_340x` on amd64 for NVIDIA ABI compatibility. That matters because `NVIDIA595.bundle` ships `nvidia_drv.so` **[V]**.

### 1.3 Dependencies of the server (`meson.build` at 25.2.2) [V]

**Hard requirements:** `x11` (unconditional, line 93), `xorgproto` (all protos), `pixman-1`, `xkbfile`, `xfont2 ≥ 2.0`, `xau`, `xdmcp` (with xdmcp on), `libxcvt`, `pciaccess ≥ 0.12.901` (with `-Dpciaccess=true`, the default). On `host_machine.system() == 'freebsd'` it also needs **`epoll-shim`** (line 539). NextBSD's cross triple is `*-unknown-freebsd`, so this applies.

**For GLX, glamor and modesetting:** `gl ≥ 1.2` (`Xext/glx/meson.build`), `dri.pc` (GLX DRI), `gbm ≥ 10.2`, `epoxy`, `libdrm ≥ 2.4.89`, `xshmfence ≥ 1.1` (DRI3), `sys/eventfd.h` (FreeBSD 15 base has it).

**Optional, recommended off:** `libudev` (see §3), `libseat`/seatd, `dbus`, `libunwind`, `libselinux`, `audit`, `hal`, `systemd`.

**The shipped xlibre-server's runtime closure** (FreeBSD 15 `packagesite.yaml` `shlibs_required` for `xlibre-server-25.1.9_1`) **[V]**: `libGL libXau libXdmcp libXfont2 libdrm libepoxy libgbm libpciaccess libpixman-1 libseat libudev libunwind libxcvt libxshmfence` plus base `libc libdl libm libmd libthr`. Two FreeBSD defaults do not apply on NextBSD: `libseat` and `libunwind` are optional, and `libudev` depends on the §3 decision.

### 1.4 FreeBSD's own patches to XLibre live in the ports tree [V]

`x11-servers/xlibre-server/files/` carries 8 patches plus `20-evdev-kbd.conf`. Against 25.2.2:

| Patch | What it does | Still needed on 25.2.2? |
|---|---|---|
| `patch-config_udev.c` | kbdmux: pass the `device` option only if openable. Pick `kbd`/`mouse` drivers when `!feature_present("evdev_support")` | Yes, if udev is on **[V]** (not upstream) |
| `patch-hw_xfree86_os-support_bsd_bsd__init.c` | Puts the console in `K_RAW` and saves/restores termios on VT switch | Yes **[V]** (not upstream) |
| `patch-include_meson.build` + the meson.build hunk | `epoll_inc` include-path fix for epoll-shim, `USE_DEV_IO` on arm | Probably **[V]** (the `epoll_inc` line is still at meson.build:540) |
| `patch-os-utils.c` | `CLOCK_MONOTONIC_COARSE` → `_FAST` | Probably not. FreeBSD ≥ 13 defines `_COARSE` aliases **[I]** |
| `patch-hw_xfree86_xorg-wrapper.c`, `patch-hw_xfree86_meson.build` | suid wrapper | No, if `suid_wrapper=false` |
| `patch-..._seatd-libseat.c`, `patch-..._os-support_meson.build` (SlowBcopy) | | **Already upstream in 25.2.x [V]** |
| `20-evdev-kbd.conf` | `InputClass` that sets `XkbRules evdev` for `/dev/input/event*` keyboards | Ship an equivalent as config **[V]** |

The drivers carry FreeBSD patches too **[V]**:
- `xf86-input-mouse`: 4 patches, about **1,270 lines**. Most of it is a `bsd_mouse.c` rewrite for sysmouse, psm and evdev.
- `xf86-input-keyboard`: 4 patches, about 300 lines. They drop the vt(4) keymap query (which segfaults), set `K_RAW`, and add AT scancodes.
- `xf86-input-synaptics`: 3 small patches that enable `eventcomm` on FreeBSD.

This collides with nextbsd-contrib's rule that `dist/` is **vendored unmodified**. See risk R3.

### 1.5 Modesetting (with glamor): should it be added on top?

- It is **not a separate package**. On FreeBSD, `modesetting_drv.so` and `libglamoregl.so` are in `xlibre-server`'s own pkg-plist, so `xlibre-minimal` already ships them **[V]**.
- In XLibre's meson, `build_modesetting = libdrm_dep.found() and dri2proto_dep.found() and build_gbm` (meson.build:566) **[V]**. **Modesetting therefore exists only if the server is built against Mesa's GBM.** A Mesa-less first phase leaves only `scfb` and `vesa`.
- NextBSD already runs modesetting on its KMS kexts. nextbsd#448, #451 and #454 are modesetting/glamor logs from Intel, bochs and v3d **[V]**.

**Recommendation:** keep the maintainer's nine packages as the baseline, and build the server with `gbm`, `glamor` and `drm` on, so modesetting and glamor come along at no extra component cost. `scfb` (all arches, needed on the Pi without KMS, and for UTM/virtio per nextbsd#292) and `vesa` (amd64 BIOS-era fallback) stay as unaccelerated fallbacks.

Known caveats:
- scfb segfaults at 16bpp (nextbsd#425).
- The Pi creates a redundant 16bpp scfb screen next to KMS (nextbsd#452).

`xf86-video-*` hardware drivers (intel, amdgpu, ati, vmware) are **not needed**: modesetting covers Intel, AMD, Radeon, virtio-gpu, Bochs, VirtualBox (vboxvideo KMS) and VideoCore through the kexts. NVIDIA uses its own `nvidia_drv.so` from the bundle **[I, consistent with the kext list in the brief]**.

### 1.6 The nine packages mapped to upstream source

`xlibre-minimal` (FreeBSD `x11/xlibre-minimal`, reference only) is a metaport. It contains **`xlibre-server` + `xinit` + `xauth` + `xlibre-xf86-input-libinput` + one video driver (`VIDEO_DRIVER?=vesa`)** **[V]**. So the nine lines expand to 12 upstream projects:

| Package line | Upstream repo | Tag to pin | Build | Arch | Runtime libs (FreeBSD `shlibs_required`) [V] |
|---|---|---|---|---|---|
| xlibre-minimal → server | X11Libre/xserver | `xlibre-xserver-25.2.2` | meson | both | see §1.3 |
| xlibre-minimal → xinit | gitlab.fdo xorg/app/xinit | `xinit-1.4.4` | autotools | both | libX11 |
| xlibre-minimal → xauth | xorg/app/xauth | `xauth-1.1.5` | autotools | both | libX11 libXau libXext libXmuu |
| xlibre-minimal → input-libinput | X11Libre/xf86-input-libinput | `xlibre-xf86-input-libinput-25.0.1` | autotools (meson.build also present) | both | libinput, libm |
| xlibre-minimal → video-vesa (also its own line) | X11Libre/xf86-video-vesa | `xlibre-xf86-video-vesa-25.0.0` | autotools (git: autoreconf) | **amd64 only** | libc (needs pciaccess and the server's int10 at build) |
| input-evdev | X11Libre/xf86-input-evdev | `xlibre-xf86-input-evdev-25.0.0` | autotools | both | libevdev, libmtdev (+ libudev symbols, see §3) |
| input-joystick | X11Libre/xf86-input-joystick | `xlibre-xf86-input-joystick-25.0.0` | autotools | both | **libusbhid** (FreeBSD base) |
| input-keyboard | X11Libre/xf86-input-keyboard | `xlibre-xf86-input-keyboard-25.0.0` | autotools | both | libc (FreeBSD patches, §1.4) |
| input-mouse | X11Libre/xf86-input-mouse | `xlibre-xf86-input-mouse-25.0.0` | autotools | both | libc (FreeBSD patches, §1.4) |
| input-synaptics | X11Libre/xf86-input-synaptics | `xlibre-xf86-input-synaptics-25.0.0` | autotools | both | libX11 libXi libXtst libevdev |
| input-vmmouse | X11Libre/xf86-input-vmmouse | `xlibre-xf86-input-vmmouse-25.0.0` | autotools (gmake) | **amd64 only** (`ONLY_FOR_ARCHS`) | libc |
| video-scfb | X11Libre/xf86-video-scfb | `xlibre-xf86-video-scfb-25.0.0` | autotools | both | libc |

Notes on the driver tags:
- All driver tags are annotated tags that point at a commit. Driver repos ship **no generated `configure`**, so each build needs `autoreconf` with xorg `util-macros` and `xorg-server.m4` **[V]**.
- FreeBSD's `xlibre-xf86-input-evdev` also `RUN_DEPENDS` on `webcamd`. That is not needed for kernel evdev devices, so drop it **[V/I]**.

---

## 2. Components to ship, in build order

### 2.1 Key to the table
- **Who needs it:** S = X server/drivers, C = client tools in scope (xdotool/xset/setxkbmap/xinput/xauth/xinit), G = also something Gershwin's Bootstrap installs today from pkg, M = also needed by Mesa (Mesa audit).
- **In base?** Checked against the `nextbsd-freebsd-compat` and `nextbsd-userland` `continuous` amd64 tarballs (27,508 + 752 entries) **[V]**. **None of the X components are in base.** Base does provide: `libz`, `libbz2`, `liblzma`, `libmd`, `libusbhid`, `libdevinfo`, `libprocstat`, `libexecinfo`, `libthr`, `libbsdxml` (expat renamed, private), `libedit`, `libncursesw`, `/usr/include/dev/evdev/{input.h,input-event-codes.h,uinput.h}`, and `/usr/share/misc/pci_vendors`.
- Versions are the newest tags on gitlab.freedesktop.org / GitHub as of 2026-10-23 **[V]**. Where the newest tag is under two weeks old, an older pin is suggested.

### 2.2 Build order (54 components, plus Mesa from the Mesa audit)

| # | Component | Upstream | Pin | Build | Needs | Ships |
|---|---|---|---|---|---|---|
| **A. Build-only / headers** |
| 1 | util-macros | xorg/util/macros | 1.20.2 | autotools | build | no (host aclocal only) |
| 2 | xorgproto | xorg/proto/xorgproto | 2026.1 (2026-10-03; 2025.1 if conservative) | meson | S C M | headers + .pc only |
| 3 | xcb-proto | xorg/proto/xcbproto | 1.17.0 | autotools | build (host python `xcbgen`) | .pc/XML in sysroot only |
| 4 | xtrans | xorg/lib/libxtrans | 1.6.0 | autotools | build (S, libX11) | headers only |
| **B. Core client libraries** |
| 5 | libXau | xorg/lib/libxau | 1.0.12 | meson/autotools | S C G M | lib |
| 6 | libXdmcp | xorg/lib/libxdmcp | 1.1.5 | autotools | S C | lib |
| 7 | libxcb | xorg/lib/libxcb | 1.17.0 | autotools (python at build) | S C G M | lib |
| 8 | libX11 | xorg/lib/libx11 | 1.8.14 (2026-10-16; 1.8.13 if conservative) | autotools (host `makekeys`) | S C G M | lib + `/share/X11/locale` |
| 9 | libXext | xorg/lib/libxext | 1.3.7 | autotools | C M | lib |
| 10 | libXfixes | xorg/lib/libxfixes | 6.0.2 | autotools/meson | C M | lib |
| 11 | libXrender | xorg/lib/libxrender | 0.9.13 (0.9.12) | autotools/meson | C G | lib |
| 12 | libXrandr | xorg/lib/libxrandr | 1.5.5 | autotools/meson | C (setxkbmap, xinput) G M | lib |
| 13 | libXi | xorg/lib/libxi | 1.8.4 (1.8.3) | autotools | S (synaptics) C (xinput, xdotool) | lib |
| 14 | libXtst | xorg/lib/libxtst | 1.2.6 (1.2.5) | autotools | S (synaptics) C (xdotool) | lib |
| 15 | libXinerama | xorg/lib/libxinerama | 1.1.6 | autotools/meson | C (xdotool, xinput) | lib |
| 16 | libXxf86vm | xorg/lib/libxxf86vm | 1.1.7 | autotools | M | lib |
| 17 | libxshmfence | xorg/lib/libxshmfence | 1.3.3 | autotools | S (DRI3) M | lib |
| 18 | libICE | xorg/lib/libice | 1.1.2 | autotools | build for libXt (G uses libXt) | lib |
| 19 | libSM | xorg/lib/libsm | 1.2.6 | autotools | build for libXt | lib |
| 20 | libXt | xorg/lib/libxt | 1.3.1 | autotools | build for libXmu; G | lib |
| 21 | libXmu (+ libXmuu) | xorg/lib/libxmu | 1.3.1 | autotools | C (xset, xauth link **libXmuu**) | lib |
| 22 | libxkbfile | xorg/lib/libxkbfile | 1.2.0 | **meson** | S C (setxkbmap, xkbcomp) | lib |
| **C. Server support** |
| 23 | libpciaccess | xorg/lib/libpciaccess | 0.19 | meson | S (+ libdrm, vesa) | lib. Point `pci.ids` at base `/usr/share/misc/pci_vendors` [I] |
| 24 | libdrm | mesa/libdrm | 2.4.134 | meson | S M (Mesa audit co-owns the options) | lib |
| 25 | pixman | pixman/pixman | 0.46.4 | meson | S G (cairo) | lib |
| 26 | freetype | freetype/freetype | 2.14.3 (2.15.0 is 2026-10-11) | meson | S (libXfont2) G | lib. Build without brotli/harfbuzz/png → only base zlib/bz2 [I] |
| 27 | libfontenc | xorg/lib/libfontenc | 1.1.9 | meson/autotools | S | lib |
| 28 | libXfont2 | xorg/lib/libxfont | 2.0.9 | autotools | S | lib |
| 29 | libxcvt | xorg/lib/libxcvt | 0.1.3 | meson | S | lib + `cvt` |
| 30 | epoll-shim | github jiixyj/epoll-shim | v0.0.20240608 | **CMake** | S (meson hard-requires it on `freebsd`) + libinput | lib |
| — | **Mesa: libGL/libEGL/libgbm/dri.pc, libglvnd?** | Mesa audit | — | meson | S (GLX, glamor, modesetting) | — |
| 31 | libepoxy | github anholt/libepoxy | 1.5.10 | meson | S (glamor) | lib. Build after Mesa; `-Dglx=yes -Degl=yes -Dx11=true` |
| **D. Input stack (see §3)** |
| 32 | libudev-devd | github wulf7/libudev-devd | v0.7.0 (2026-07-30) | meson | S (udev config backend), libinput (hard) | lib |
| 33 | mtdev | bitmath.org/code/mtdev | 1.1.7 | autotools (tarball) | S (evdev), libinput | lib |
| 34 | libevdev | libevdev/libevdev | 1.13.7 (1.14.0 is 2026-10-07) | meson. Bundles `include/linux/freebsd/input.h` [V] | S (evdev, synaptics), libinput | lib |
| 35 | libinput | libinput/libinput | 1.31.x or 1.32.0 (FreeBSD ships 1.31.1) | meson. `-Dlibwacom=false -Dlua-plugins=disabled -Ddebug-gui=false -Dtests=false -Ddocumentation=false` (bundles `include/linux/freebsd`) | S (input-libinput) | lib + quirks data |
| **E. Keyboard data and compiler** |
| 36 | xkeyboard-config | xkeyboard-config/xkeyboard-config | 2.48 (2.49 is 2026-10-21) | meson (python3) | S C (+ libxkbcommon) | data `/share/X11/xkb` |
| 37 | xkbcomp | xorg/app/xkbcomp | 1.5.0 | meson/autotools (yacc) | S. **The server execs it at runtime** | bin + .pc (`xkbconfigdir`) |
| **F. Server** |
| 38 | XLibre xserver | X11Libre/xserver | 25.2.2 | meson | S | Xorg, modules (modesetting, glamoregl, glx, fbdevhw, shadow, shadowfb, int10, vgahw, wfb, exa), `protocol.txt`, man pages, SDK headers/.pc |
| **G. Drivers (the maintainer's set)** |
| 39 | xf86-input-libinput | X11Libre | 25.0.1 | autotools | S | module |
| 40 | xf86-input-evdev | X11Libre | 25.0.0 | autotools | S | module |
| 41 | xf86-input-joystick | X11Libre | 25.0.0 | autotools | S | module |
| 42 | xf86-input-keyboard | X11Libre | 25.0.0 | autotools | S | module |
| 43 | xf86-input-mouse | X11Libre | 25.0.0 | autotools | S | module |
| 44 | xf86-input-synaptics | X11Libre | 25.0.0 | autotools | S | module |
| 45 | xf86-input-vmmouse | X11Libre | 25.0.0 | autotools | S, amd64 only | module |
| 46 | xf86-video-scfb | X11Libre | 25.0.0 | autotools | S | module |
| 47 | xf86-video-vesa | X11Libre | 25.0.0 | autotools | S, amd64 only | module |
| **H. Client tools** |
| 48 | xauth | xorg/app/xauth | 1.1.5 | autotools | C (xinit) | bin |
| 49 | xinit | xorg/app/xinit | 1.4.4 | autotools | C (`startx` path; LoginWindow does not use it [I]) | bin |
| 50 | libxkbcommon | github xkbcommon/libxkbcommon | **1.13.2** (1.14.0 is still beta) | meson (bison) `-Denable-x11=false -Denable-wayland=false -Denable-xkbregistry=false -Denable-tools=false -Denable-docs=false` | C (xdotool) | lib |
| 51 | xdotool | github jordansissel/xdotool | **v4.20260303.1** | plain Makefile | C | bin + libxdo |
| 52 | xset | xorg/app/xset | 1.2.6 | meson/autotools | C | bin |
| 53 | setxkbmap | xorg/app/setxkbmap | 1.3.5 | meson/autotools | C | bin |
| 54 | xinput | xorg/app/xinput | 1.6.4 | autotools | C | bin |

**Libraries each of the four tools pulls in beyond the rest of the stack** (FreeBSD `shlibs_required` **[V]**):

| Tool | Links | Pulls in beyond the stack |
|---|---|---|
| xdotool | libX11, **libXtst, libXinerama, libxkbcommon**, libm | libXinerama, libxkbcommon (+ xkeyboard-config data at runtime). libXtst is shared with synaptics |
| xset | libX11, libXext, **libXmuu** | libXmu, which needs libXt/libSM/libICE to build |
| setxkbmap | libX11, **libxkbfile**, libXrandr | nothing new (libxkbfile is a server dependency) |
| xinput | libX11, libXext, **libXi, libXinerama, libXrandr** | libXinerama (shared with xdotool) |

**Optional extras (not in the 9+4 scope):** fontconfig 2.18.3 (client side; Gershwin's cairo/libXft bring it from pkg, and Gershwin points `FONTCONFIG_FILE` at `/System/Library/Preferences/fonts.conf` in `LoginWindow.sh` **[V]**), core X fonts (not needed, see below), mesa-demos/`glxinfo`, `xrandr` (the app; Gershwin Bootstrap installs it), libXdamage/libXcomposite/libXcursor/libXft/xcb-util* (Gershwin's client set).

**Fonts are not needed for the server.** FreeBSD's `xlibre-minimal` closure contains **no font packages** **[V]**. XLibre always appends the compiled-in `built-ins` FPE ("fixed" and "cursor", `dix/dixfonts.c:1793-1805`) **[V]**. Gershwin renders text client-side via Xft/cairo.

### 2.3 Server versus clients, and the Gershwin boundary

| Layer | Who provides it today | Who would provide it with this repo |
|---|---|---|
| Server, drivers, xkb data, xkbcomp, input stack, pixman, libXfont2/freetype, libdrm, libepoxy, Mesa | FreeBSD pkg via Gershwin's `pkglist.txt` | **Base (this repo)** |
| Libraries the server or the in-scope tools link: libX11, libxcb, libXau, libXdmcp, libXext, libXi, libXtst, libXinerama, libXrandr, libXrender, libXfixes, libXmu, libxkbfile, libxkbcommon | FreeBSD pkg (pulled in as deps) | **Base**. They are unavoidable: the server links libX11 at build and xkbcomp links it at runtime |
| Gershwin-only client libs: cairo, libXft, fontconfig, libXcomposite, libXcursor, xcb-util*, freeglut/GLU, dbus | Gershwin `bootstrap.sh` → pkg | **Stays with Gershwin** (out of scope) |

**The problem at this boundary [V/I].** `pkg` resolves FreeBSD-package dependencies **by package name/origin**, not by shared library. So `pkg install cairo libXft freeglut` will still install FreeBSD's `libX11`, `libxcb`, `freetype2`, `pixman`, `mesa-libs` and so on into `/usr/local`, even when base already has them. The system then carries two copies of each.

Which copy wins **[I]**: rtld resolves through `ld-elf.so.hints` (in ldconfig directory order) and then compat's baked default path `/lib:/usr/lib:/usr/lib/system:/System/Library/Libraries:/usr/local/lib` (compat README **[V]**). A base copy in `/usr/lib` would usually win.

The real hazards are two `libGL`/`libgbm`/DRI trees, and headers/`.pc` mixing when Gershwin compiles on the target. Two options:
- Gershwin's `nextbsd.txt` drops the X/Mesa libraries once base provides them. Its compile then needs base headers + `.pc` (ship them; see §5).
- Base installs into a prefix that does not collide, and accepts the duplication.

**The coordinator needs to decide this.**

---

## 3. Input on NextBSD

### 3.1 What exists in the kernel [V]
- `nextbsd-kernel/config/NEXTBSD` is `include GENERIC` (FreeBSD 15). GENERIC brings `options EVDEV_SUPPORT`, `device evdev`, `device uinput`, `kbdmux`, `atkbd`, `psm` and `vt` **[I: from stock GENERIC; not re-read here]**.
- NextBSD additionally **compiles in** the HID leaves `hms`, `hmt`, `hpen`, `hconf`, `hidmap`, plus `iichid`/`ig4`/`ietp` with `IICHID_SAMPLING`. The reason: there is no `.ko` tree and no devd to autoload them (nextbsd#335). So `/dev/input/event*` nodes exist for USB, I2C-HID and PS/2.
- Base installs `<dev/evdev/input.h>`, `input-event-codes.h` and `uinput.h`. libevdev and libinput bundle their own `include/linux/freebsd/input.h`. xf86-input-evdev and synaptics `#include <linux/input.h>`, which on FreeBSD comes from the **`devel/evdev-proto` port**. NextBSD needs its own replacement: a `-I` shim directory that maps `linux/input.h` → libevdev's bundled FreeBSD copy or base `dev/evdev/input.h` **[I]**.
- `kern.evdev.rcpt_mask` is not set anywhere, so the image runs the default 0xC. XLibre's FreeBSD `pkg-message` recommends 6 (KBDMUX|HW_MOUSE) or 3. Policy is open in nextbsd#482.

### 3.2 What each driver in the maintainer's set needs

| Driver | Device path | Libraries | Notes |
|---|---|---|---|
| input-libinput | `/dev/input/event*` | libinput → **libudev (hard dependency)**, libevdev, mtdev, epoll-shim. libwacom and lua can be disabled | **Gershwin's Mouse pane only sets `libinput *` xinput properties** (Natural Scrolling, Left Handed, Accel Speed, Tapping, Clickfinger, Disable While Typing; `gershwin-components/Mouse/MouseController.m:624-705`) **[V]**. So libinput is functionally required, not just a fallback |
| input-evdev | `/dev/input/event*` | libevdev, mtdev. Configure **hard-requires `libudev`** (`PKG_CHECK_MODULES(UDEV, libudev)` with no not-found branch) **[V]** | FreeBSD ports fake `UDEV_CFLAGS=" " UDEV_LIBS=" "`. That leaves `HAVE_LIBUDEV` defined, so the module has unresolved `udev_*` symbols that resolve against `Xorg`'s own libudev. **If X is built without libudev, evdev needs those vars unset plus a cache override, or it fails to load [I].** Needs the `linux/input.h` shim |
| input-synaptics | psm `/dev/psm0` (psmcomm) or `/dev/input/event*` (eventcomm) | libX11, libXi, libXtst. libevdev when `BUILD_EVENTCOMM=yes` | FreeBSD defaults to `ps2comm alpscomm psmcomm`. The port forces eventcomm with a configure.ac patch. psmcomm needs `psm` with `hw.psm.synaptics_support` **[I]** |
| input-vmmouse | VMware backdoor I/O port | none (Linux-only udev branch) | amd64 only. Needs `/dev/io` (`USE_DEV_IO`) and X running as root |
| input-mouse | `/dev/sysmouse`, `/dev/psm0`, evdev (FreeBSD patch) | none | The large FreeBSD patch is what makes it work with sysmouse and evdev |
| input-keyboard | console `/dev/ttyv*`, `/dev/kbdmux0` | none | FreeBSD patches are needed (the vt(4) keymap query segfaults) |
| input-joystick | `/dev/uhid*` | base `libusbhid` | |

### 3.3 The udev question (the hardest item)

XLibre's input autoconfiguration on FreeBSD is the **udev config backend** (`config/udev.c`), fed by **`libudev-devd`**. libudev-devd enumerates once via sysctl and devinfo, and gets **hotplug only from devd's socket**. **NextBSD retired devd** (compat strips `/sbin/devd` and `/sbin/devmatch`; wiki "How NextBSD Differs") **[V]**.

Today **X sees exactly the input nodes present at start**. Gershwin works around that in `LoginWindow.sh` by waiting for input before starting X **[V]**. The open tickets are nextbsd#482, nextbsd#483, nextbsd#225, nextbsd-kernel#175, and closed nextbsd-userland#271 (which listed three options).

The options, as they apply to this repo:

1. **Ship libudev-devd 0.7.0 unmodified (BSD-2, meson)** **[V]**. Enumeration works; hotplug doesn't. Simplest. Matches what Gershwin runs today.
2. **libudev-devd + a small `/dev/devctl` → devd-protocol relay daemon in nextbsd-userland.** The kernel already emits `DEVFS CDEV CREATE cdev=input/eventN` (nextbsd#482) **[V]**. Hotplug works; X and libinput stay unmodified.
3. **A NextBSD libudev implemented over IOKit notifications** (`/dev/ioregistry`, `iokit_notify.c`). This is the Darwin-pattern answer. But it would be NextBSD code, which belongs in nextbsd-userland, not in this repo.
4. **A NextBSD config backend inside XLibre** alongside `udev.c`, `hal.c` and `wscons.c` (the server already has a pluggable backend; `config/meson.build` **[V]**). It would talk to IOKit directly. It is a fork patch, unless X11Libre would take it upstream.
5. **No udev:** `-Dudev=false`, a static `xorg.conf` with `kbd` on `/dev/kbdmux0` and `mouse` on `/dev/sysmouse`, and `rcpt_mask` aggregation. This is why the maintainer's set includes kbd and mouse. **It breaks the Mouse pane (no libinput properties) and kills libinput**, because libinput hard-requires libudev **[V]**.

**Recommendation:** ship **option 1** in this repo now; it reproduces today's behaviour. Treat hotplug as a separate nextbsd-userland deliverable: option 2 first as the least code, option 3 if the Darwin pattern is preferred (per the "Follow Darwin patterns" rule). **The choice is an open question for the input epic (nextbsd#482 Q2).** Also carry (or upstream) the `config/udev.c` kbdmux patch.

---

## 4. The cross-build approach

### 4.1 Shape (modelled on `nextbsd-contrib/build-contrib.sh`) [V]

The model is: the same container (`ghcr.io/nextbsd/nextbsd-kernel-toolchain:<arch>-latest`, Ubuntu 24.04, `CROSS_BINDIR=/usr/lib/llvm-19/bin`), the compat `continuous` tarball as `$SYSROOT`, `T`/`TA`/`DESTDIR` variables, one `build_<name>()` per component, a `COMPONENTS` list, `needed_check` via readelf, staging into `/stage`, and publishing `<repo>-<arch>.tar.gz` to `continuous`. contrib's rule 3 says "link only against compat", and it holds here. Nothing in the X stack needs nextbsd-userland.

What is different for X: about 54 components that **build on each other**. Each one's install has to land in both:
- **`$SYSROOT`** (or a second prefix tree `$XSTAGE` overlaid on it), so later components find headers, `.pc` files and libraries;
- **`$DESTDIR`** for shipping.

```
build-xlibre.sh [component...]
  setup_cross()          # writes .build/cross-<arch>.txt (meson) + exports autotools env
  host_tools()           # util-macros, xcb-proto (python xcbgen), xorgproto -> host prefix
  for c in $COMPONENTS: build_$c → install to $XSTAGE (sysroot overlay) → copy runtime subset to $DESTDIR
  post: strip, needed_check per binary/module, fix .pc/.la, assert no /usr/local paths leaked
```

**Meson cross file** (generated per arch) **[I]**:
```ini
[binaries]
c = ['/usr/lib/llvm-19/bin/clang', '--target=x86_64-unknown-freebsd', '--sysroot=@SYSROOT@', '--ld-path=/usr/lib/llvm-19/bin/ld.lld']
cpp = [... clang++ ...]
ar = 'llvm-ar-19'   strip = 'llvm-strip-19'   pkg-config = 'pkgconf'   cmake = 'cmake'
[built-in options]
c_args = ['-O2','-pipe']   c_link_args = ['-L@XSTAGE@/usr/lib', '-Wl,-rpath-link,@XSTAGE@/usr/lib']
[properties]
sys_root = '@SYSROOT@'
pkg_config_libdir = '@XSTAGE@/<libdir>/pkgconfig:@XSTAGE@/<datadir>/pkgconfig:@SYSROOT@/usr/libdata/pkgconfig'
[host_machine]
system = 'freebsd'  cpu_family = 'x86_64'  cpu = 'x86_64'  endian = 'little'
```
Keeping `system = 'freebsd'` keeps every upstream FreeBSD code path (`USE_DEV_IO`, `bsd_init.c`, libinput's epoll-shim branch, synaptics backends), and those are the right ones for NextBSD **[I]**.

**Autotools components:**
- Use contrib's pattern: `--build=$(uname -m)-pc-linux-gnu --host=<triple>`, `CC="$CROSS_CC --sysroot=$SYSROOT"`, and `PKG_CONFIG_SYSROOT_DIR` / `PKG_CONFIG_LIBDIR` pointing at the staged tree.
- Use cache variables for run-tests, e.g. libX11/libXt `--enable-malloc0returnsnull` / `xorg_cv_malloc0_returns_null=yes` **[I]**.
- For libX11's `makekeys` and other build-host helpers, set `CC_FOR_BUILD=cc`.
- **X.Org libraries:** use the release tarballs from `xorg.freedesktop.org/releases/individual/`. They contain a generated `configure`, so no autoreconf is needed **[I]**.
- **XLibre drivers:** they exist only as git tags, so they need `autoreconf -fi -I $XSTAGE/share/aclocal`, with util-macros and the server's `xorg-server.m4`/`.pc` staged first **[V]**.
- Strip `.la` files, or fix their `libdir`, so libtool does not relink against host paths.

**CMake (epoll-shim):** use a toolchain file with the same clang/sysroot.

**xdotool:** a plain Makefile. `platform.sh` uses the host's `uname`, which is Linux, so it would pick Linux defaults. Override `LIBSUFFIX`/`VERLIBSUFFIX`/`extralibs`, or pass `uname=FreeBSD`. Use `PKG_CONFIG` against the stage. `xdotool.1` needs host `pod2man` (perl) **[V/I]**.

### 4.2 Build-time requirements (Linux container only; never shipped)

| Tool | Needed by | In the toolchain image today? [V `Dockerfile.amd64`] |
|---|---|---|
| clang-19, lld-19 | everything | yes |
| llvm-ar/ranlib/strip/readelf (llvm-19 package) | libtool builds, stripping, `needed_check` | no (contrib installs `llvm-19` in CI) |
| meson (≥ the newest component's minimum; libinput and Mesa need a recent one) + ninja | ~25 components | **no** (pip-install a pinned meson) |
| cmake | epoll-shim | **no** |
| pkgconf | everything | **no** |
| autoconf, automake, libtool | XLibre drivers (autoreconf from git), and any lib built from git | **no** |
| xorg util-macros (built on the host from the pinned source, installed into an aclocal dir) | drivers, X.Org autotools libs | n/a (build it first) |
| python3 | xcb-proto/libxcb (`xcbgen`), xkeyboard-config, libinput, Mesa | yes |
| python3-mako, (pyyaml, packaging) | Mesa only (Mesa audit) | no |
| bison/yacc, flex | xkbcomp, libxkbcommon, Mesa | yes |
| perl (`pod2man`) | xdotool man page | yes (Ubuntu base) |
| host `cc` | libX11 `makekeys`, other `CC_FOR_BUILD` helpers | yes (build-essential) |
| gperf | fontconfig only (optional, out of scope) | no |
| wayland-scanner | **not needed** by anything in this set. Mesa only, if a wayland platform is enabled | no |
| xsltproc/xmlto/doxygen | no (all docs off) | — |
| git, gh, curl, sha256sum | fetch and verify pinned sources | yes |

### 4.3 Runtime requirements (must be in the NextBSD base set)

| Requirement | Provided by | Status |
|---|---|---|
| The ~45 shipping libraries, modules and programs in §2.2, plus Mesa | this repo + Mesa | **new** |
| xkb data + `xkbcomp` at the path the server was configured with | this repo | new. **A path mismatch means no keyboard** |
| libinput quirks data (`share/libinput/*.quirks`) | this repo | new |
| `libudev` (libudev-devd or a NextBSD replacement) | this repo or nextbsd-userland | **decision, §3** |
| Base libs: `libz libbz2 libmd libusbhid libdevinfo libprocstat libexecinfo libthr libm libdl` | compat | present **[V]** |
| `/usr/share/misc/pci_vendors` (for libpciaccess names) | compat | present **[V]** |
| `ld-elf.so.hints` containing the new lib dir (if not `/usr/lib`) | nextbsd overlays (boot-time ldconfig, nextbsd#278) | **needs an entry** |
| Kernel: evdev/uinput/kbdmux/psm/vt, compiled-in HID leaves, `/dev/io` (vesa, vmmouse, int10), `/dev/pci` | nextbsd-kernel | present **[V/I]** |
| KMS: `/dev/dri/card*`, `hw.dri.N.busid` correct (nextbsd#448 fixed in kexts #71) | kernel-extensions | present |
| `kern.evdev.rcpt_mask` policy | overlays | **undecided** (nextbsd#482) |
| A hotplug event source (if libinput is to see late devices) | nextbsd-userland | **missing** |
| Writable `/var/log` (Xorg.0.log), `/tmp/.X11-unix`, `/var/db/xkb` or `<xkb>/compiled` output dir | overlays | check |
| X started as root by Gershwin LoginWindow (no suid wrapper, no seatd) | Gershwin | as today **[I]** |
| fontconfig config | Gershwin (`/System/Library/Preferences/fonts.conf`) | as today |

### 4.4 The hardest requirements, ranked

1. **libudev and input hotplug.** libinput, and therefore the Mouse pane, hard-require libudev. The only existing provider (libudev-devd) gets hotplug from devd, which NextBSD removed. Shipping something now is easy (option 1). **Meeting the requirement properly needs new NextBSD code outside this repo.**
2. **The Mesa runtime under the server.** GLX links `libGL`, and glamor and modesetting need `libgbm` + `libepoxy` + DRI drivers. Two complications:
   - FreeBSD's closure for the nine packages is **87 packages / ~2.4 GB flat**, with **llvm19 ≈ 1.8 GB** and python312 ≈ 220 MB pulled in by mesa-dri **[V packagesite]**.
   - The NVIDIA bundle **ships its own `libgbm.so.1`** and deliberately skips linking it into `/usr/local/lib`, so it doesn't collide with Mesa's (`kx/tools/nvidia-activate.sh`, `nextbsd-pkg` guard) **[V]**.

   This is the Mesa audit's subject, but the server cannot have modesetting without it.
3. **FreeBSD patches that live only in the ports tree** (server ×8, mouse ×4 ≈ 1,270 lines, keyboard ×4, synaptics ×3). Without them the keyboard and mouse drivers misbehave or segfault on vt(4). They conflict with the "vendored unmodified" rule. Ways out: upstream them to X11Libre (FreeBSD's port maintainer is xlibre@FreeBSD.org; X11Libre CI already builds on FreeBSD), or allow a reviewed `patches/` directory with provenance.
4. **Coexisting with Gershwin's FreeBSD packages.** There will be duplicate X and Mesa libraries in `/usr/local` (§2.3). `LoginWindow` hard-codes `/usr/local/bin/X` (Gershwin `targets/nextbsd/build.sh:212` comment) **[V]**. NVIDIA's `nvidia-activate.sh` links into `/usr/local/lib/xorg/modules/{drivers,extensions}` **[V]**.
5. **Cross-building about 30 autotools packages**, including git-only XLibre drivers that need autoreconf, plus libtool `.la`/sysroot leaks, `xorg-server.m4` discovery, xdotool's host-`uname` logic and libX11's host `makekeys`. This is laborious rather than hard. nextbsd-contrib proves the pattern, but at a scale of 5, not 54.
6. **epoll-shim:** a CMake component that the server's meson hard-requires on `freebsd`, plus the `epoll_inc` path patch.
7. **The two architectures differ:** vesa and vmmouse are amd64 only. arm64 (Pi 5, UTM) relies on scfb + modesetting, where scfb 16bpp crashes (nextbsd#425).

---

## 5. Install layout options (trade-offs only, no decision)

| Option | For | Against |
|---|---|---|
| **`/usr`** (FreeBSD base style: `/usr/lib`, `/usr/lib/xorg/modules`, `/usr/share/X11/xkb`, `/usr/libdata/pkgconfig`) | Already in rtld's default path and the hints; no ldconfig change. Collision-checked like the rest of base (`check-ownership.sh`) | Mixes X into the FreeBSD base namespace. **NVIDIA's activate script targets `/usr/local/lib/xorg/modules`**, so it needs a `ModulePath` or a script change. Gershwin's `/usr/local/bin/X` needs a symlink or a LoginWindow change. Base `/usr/lib/libX11.so.6` silently shadows pkg's copy (could be a pro or a con) |
| **`/usr/X11R6` or `/usr/X11`** (historic BSD / macOS ≤10.4) | Clean separation; one tree to own and remove. Easy for `pkg` ownership | Needs hints and `ldconfig` entries, `PATH`, `MANPATH`, `pkg-config` path, and a fontconfig dir. Apps that probe `/usr/local` or `/usr` miss it (Gershwin's Mouse pane does probe `/usr/X11R6/bin/xinput`) **[V]** |
| **`/opt/X11`** (XQuartz) | The Darwin-familiar location; separate from base and from pkg | Same plumbing as `/usr/X11`. `/opt` has no meaning elsewhere in NextBSD's layout |
| **`/System/Library/...`** (e.g. `/System/Library/Frameworks/X11` or `/System/Library/X11`) | Fits NextBSD's four-domain model ("System = immutable, OS-owned") and the existing `/System/Library/Libraries` entry in rtld's default path **[V compat README]** | Unprecedented for X (even Apple used `/usr/X11`). Every upstream default path (xkb, modules, `pkg-config`, `share/X11/locale`, `libinput` quirks, DRI and GBM backends, GLVND vendor dirs) has to be overridden consistently |
| **`/usr/local`** | Zero change for Gershwin and NVIDIA | **Not viable:** it collides file-for-file with FreeBSD pkg (`pkg` would deinstall or conflict, as in the libgbm eviction incident in `nvidia-activate.sh`) **[V]** |

**Paths that must agree whatever prefix is chosen:**
- X `ModulePath` (prefix/lib/xorg/modules, plus NVIDIA's dir);
- `xkb_dir`, `xkb_bin_dir` and the xkbcomp output dir;
- the `default_font_path` + `fontpath.d`;
- `share/X11/locale` (libX11 compose and locale);
- `XKeysymDB`/`XErrorDB`;
- `libinput` quirks dir;
- Mesa's `DRI_DRIVERS_PATH`, GBM backends dir, GLVND `egl_vendor.d`/`glvnd` search (`/usr/share/glvnd` vs prefix);
- `pkg-config` dirs (FreeBSD uses `libdata/pkgconfig`), so Gershwin's on-target compile finds base X;
- `ldconfig` hints;
- `MANPATH`;
- `/etc/X11/xorg.conf.d` vs `<prefix>/etc/X11` vs `/System/Library/...` for config snippets (which belong in nextbsd-overlays per contrib rule 4).

---

## 6. Packaging (nextbsd-pkg)

How nextbsd-pkg works today **[V `scripts/build.sh`]**: it runs inside a FreeBSD VM and repackages each component's `continuous` tarball **verbatim**, with `mkpkg <name> <stagedir> <comment> <deps>`. The packages are `NextBSD-freebsd-compat`, `-kernel`, `-kernel-extensions` (with a mesa/llvm-free guard), `-userland`, `-contrib`, and the meta `NextBSD-everything`. `check-ownership.sh` fails if two packages co-own a path. Publishing is manual (nextbsd-pkg#16).

The options:
- **One package, `NextBSD-xlibre`,** depending on `NextBSD-freebsd-compat`. One more `mkpkg` line and a line in `NextBSD-everything`. Simple. But every image gets the X and Mesa weight, and **the live-ISO RAM/size concern that removed X in `3564c03` comes back**.
- **Split (suggested shape) [I]:**
  - `NextBSD-x11-libs`: client libraries + xkb data. Small, and useful to Gershwin and to anything else.
  - `NextBSD-xlibre`: server + drivers + xkbcomp + input stack. Depends on x11-libs and Mesa.
  - `NextBSD-mesa`: per the Mesa audit. Lets kernel-extensions stay mesa-free and keeps the NVIDIA `libgbm` guard meaningful.
  - `NextBSD-x11-apps`: xauth, xinit, xset, setxkbmap, xinput, xdotool.
  - optional `NextBSD-x11-devel` (headers, `.pc`, `xorg-server.m4`) if Gershwin should compile against base X rather than pkg's.
- Whether X goes into **`NextBSD-everything`** or a separate `NextBSD-desktop` meta is the maintainer's call. A separate meta keeps the server image lean.
- Per-arch differences: amd64 ships vesa and vmmouse; arm64 doesn't. `mkpkg` already handles per-arch tarballs.
- Each package declares `shlibs_provided` automatically. That does **not** stop FreeBSD-package dependencies from pulling their own copies (§2.3).

---

## 7. Risks and open questions

**Risks**

- **R1 (input):** libudev hotplug has no backend. The keyboard and mouse must be present before X starts (today's state). BT HID is blocked on this (nextbsd#482/#483).
- **R2 (Mesa weight):** the server's modesetting and GLX path drags in Mesa + LLVM (~1.8 GB in the FreeBSD build). The image-size and live-ISO OOM problem (nextbsd#326) that removed X before comes back unless Mesa is trimmed (Mesa audit).
- **R3 (patch policy):** the server and kbd/mouse drivers need FreeBSD patches that exist only in ports. Either the "unmodified" rule bends or the patches go upstream first.
- **R4 (duplicate libraries):** Gershwin's pkg-installed cairo, libXft and freeglut pull FreeBSD's libX11, libxcb, freetype and **mesa-libs** into `/usr/local`. That means two `libGL`/`libgbm`/DRI trees. Wrong-DRI-path or mixed-ABI crashes are possible **[I]**.
- **R5 (NVIDIA):** module path and `libgbm` interplay with `nvidia-activate.sh`. `legacy_nvidia_padding` must match what `nvidia_drv.so` 595 expects.
- **R6 (version skew):** XLibre 25.2.2 vs the 25.1.9 that Gershwin is tested on. Drivers are 25.0.x. The module ABI tag is the same (`xlibre-25`) **[V]**.
- **R7 (scale):** about 54 sources. If vendored as `src/<name>/dist` (contrib style), the repo becomes large: Mesa plus the X libraries come to hundreds of MB of source **[I]**. Pinned-tarball fetch with SHA-256 is the alternative (prior-art audit).
- **R8 (security cadence):** X.Org libraries and XLibre get frequent CVE releases. Each bump is a manual re-pin.

**Open questions for the maintainer or coordinator**

1. libudev provider: libudev-devd unmodified now, and which hotplug route later (relay vs IOKit-native)? (§3.3)
2. Should Gershwin's `nextbsd.txt` stop installing X/Mesa libraries from pkg once base has them? If so, base must ship headers and `.pc` files.
3. Install prefix (§5), and therefore what happens to `/usr/local/bin/X` and to NVIDIA's `/usr/local/lib/xorg/modules` links.
4. Carry FreeBSD-port-derived patches in-repo, or upstream to X11Libre first?
5. Pin 25.2.2 (newest) or 25.1.9 (what FreeBSD and Gershwin run)?
6. `kern.evdev.rcpt_mask` policy (nextbsd#482 Q1). It decides whether `kbd`/`mouse` or `evdev`/`libinput` are the primary path.
7. Is GLX required at all for Gershwin? Building `-Dglx=false` would drop the `libGL` link from the server, but modesetting still needs GBM.
8. One package or a split, and in `NextBSD-everything` or a desktop meta?

---

## Sources

- nextbsd/nextbsd: `pkglist.txt`, `build.sh`, commits `1883bd8`, `a4d344a`, `3564c03`; wiki pages "Installing Gershwin Desktop", "How NextBSD Differs", "Filesystem Layout", "Installing Packages".
- nextbsd/nextbsd-contrib: `README.md`, `build-contrib.sh`, `.github/workflows/build.yml`.
- nextbsd/nextbsd-freebsd-compat `README.md`, and the `continuous` base and userland tarball listings.
- nextbsd/nextbsd-pkg `scripts/build.sh`, `allowed-shared.txt`.
- nextbsd/nextbsd-kernel `config/NEXTBSD`.
- nextbsd/nextbsd-kernel-toolchain `Dockerfile.amd64`.
- nextbsd/nextbsd-kernel-extensions `tools/nvidia-activate.sh`.
- Issues: nextbsd#326, #390, #425, #427, #448, #451, #452, #454, #482, #483, #484, #225; nextbsd-userland#271; nextbsd-kernel#175, #71.
- gershwin-desktop: `gershwin-desktop/targets/nextbsd/{pkglist.txt,build.sh}`, `gershwin-developer/Library/{Scripts/bootstrap.sh,OSSupport/nextbsd.txt}`, `gershwin-system/Library/Scripts/{LoginWindow.sh,SystemPrepare.sh}`, `gershwin-components/Mouse/MouseController.m`.
- X11Libre: `xserver` at `xlibre-xserver-25.2.2` (`meson.build`, `meson_options.txt`, `config/`, `hw/xfree86/loader/loadmod.c`, `dix/dixfonts.c`, `Xext/glx/meson.build`); the nine driver repos at their tags (`configure.ac`).
- FreeBSD ports (reference only, not build input): `x11/xlibre-minimal`, `x11/xlibre`, `x11-servers/xlibre-server/{Makefile,Makefile.common,Makefile.version,pkg-plist,files/*}`, `x11-drivers/xlibre-xf86-*/{Makefile,files/*}`, `Mk/Uses/xlibre-cat.mk`.
- `pkg.freebsd.org/FreeBSD:15:amd64/latest/packagesite.pkg`: dependency closure and `shlibs_required`.
- Upstream tags: gitlab.freedesktop.org API (xorg/*, pixman, mesa/libdrm, libinput, libevdev, xkeyboard-config, fontconfig, freetype); GitHub (xkbcommon/libxkbcommon, anholt/libepoxy, jordansissel/xdotool, wulf7/libudev-devd, jiixyj/epoll-shim); bitmath.org (mtdev).
