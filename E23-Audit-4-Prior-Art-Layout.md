# Audit 04: prior art, install layout, size, and repo-plan fit for `nextbsd-xlibre`

> Audit for the [E23 Display server & graphics stack plan](E23-Display-Server-Graphics-Stack-Plan), 2026-10-24. Read-only research; nothing was changed or triggered.

**Angle:** how other systems ship X and Mesa built from pinned source, where NextBSD should
install them, how big the base set will be, and where the repo fits in the E22 plan.
**Date:** 2026-10-24. **Status:** read-only audit. Nothing was created or changed on GitHub.

**Scope, from the maintainer (via the coordinator):** the server and drivers are the minimal set
Gershwin-on-NextBSD installs today from FreeBSD packages
([`gershwin-desktop/targets/nextbsd/pkglist.txt`](https://github.com/gershwin-desktop/gershwin-desktop/blob/main/targets/nextbsd/pkglist.txt)
lines 29–37 and 44):

- `xlibre-minimal`;
- six input drivers: evdev, joystick, keyboard, mouse, synaptics, vmmouse;
- two video drivers: scfb and vesa;
- `mesa-dri`.

It is not all of XLibre. The size section uses that set.

Notation: **[src]** is a claim checked against the linked source. **[measured]** means I computed it
from FreeBSD, NetBSD or OpenBSD package or set data downloaded during this audit (method in
Appendix A). **[inference]** is my reasoning and has not been confirmed. **[unconfirmed]** means I
looked and could not verify it.

---

## 0. Summary

- **The closest prior art is OpenBSD's xenocara and NetBSD's xsrc.** Both build X and Mesa from
  vendored upstream source as part of base. Both took the build away from the upstream build
  system, using hand-written BSD "reach-over" makefiles. Both renumber sonames. Both get Mesa's
  LLVM from the LLVM that ships in base.
  - **OpenBSD keeps Mesa current:** 25.0.7, with a shared `libLLVM.so` built from base LLVM 21.
  - **NetBSD's Mesa has stalled:** 21.3.7 since 2022, with LLVM 13 linked statically, even though
    its X libraries are current (libX11 1.8.14, merged 2026-10-18).
- **XQuartz is the closest prior art for the build method.** Every upstream is a git submodule
  pinned by hash. The upstream build systems (meson, autoconf, cmake) are driven by one
  `compile.sh`. It builds its own trimmed LLVM (`X86;AArch64`, linked statically) only for
  llvmpipe. It installs into one prefix, `/opt/X11`, under the `org.xquartz.*` identifiers.
  NextBSD should copy this method, not the reach-over makefiles.
- **Layout recommendation:** put all of X, libdrm and Mesa under one prefix, **`/usr/X11`**. That
  is where Apple put the X11 it shipped as part of the OS (10.5–10.7). Keep upstream sonames. Put
  fonts in **`/System/Library/Fonts`**, which Gershwin's `fonts.conf` already scans. Put launchd
  jobs in `/System/Library/LaunchDaemons` as `org.nextbsd.*`. Put the prefix in ldconfig's path
  **ahead of `/usr/local/lib`**.
- **Size:** the base set for the Gershwin scope is about **190–260 MiB installed**, and about
  50–75 MB as xz. FreeBSD's packages for the same set take **2,454 MiB in 87 packages** on amd64
  **[measured]**:
  - `llvm19` is 1,813 MiB of that (74 %);
  - python312, perl5 and glib add another 390 MiB, which libinput→libwacom and llvm19's scripts
    pull in.
- **Repo plan:** create a new component repo next to `nextbsd-contrib` (same vendoring rules, but
  patches are allowed). It **absorbs and retires `nextbsd-ports`**. It **consumes a target
  `libLLVM` runtime from `nextbsd-toolchain`**, built from the same pinned `llvm-project` tag as
  the compiler (the OpenBSD model). Suggested name: **`nextbsd-x11`**. Packages:
  - `NextBSD-graphics` (libdrm, Mesa, GLVND, `libLLVM`);
  - `NextBSD-x11` (client libraries and data);
  - `NextBSD-x11-server` (XLibre and the minimal drivers).

---

## 1. Prior art

### 1.1 macOS: X11.app, then XQuartz (`/usr/X11`, then `/opt/X11`)

**History [src: [Wikipedia, XQuartz](https://en.wikipedia.org/wiki/XQuartz)]**

| Release | How X11 shipped |
|---|---|
| Panther (10.3) | A standard package |
| Tiger (10.4) | An optional install on the DVD |
| Leopard to Lion (10.5–10.7) | Installed by default |
| Mountain Lion (10.8) | Apple "dropped dedicated support for X11.app" and sent users to the open-source XQuartz project |

XQuartz 2.8.6 shipped on 2026-07-14.

**Layout [src]**

- **10.5–10.7, OS-owned:** the OS-shipped X11 lived in **`/usr/X11`**. For example: "the Apple X
  server files always reside in /usr/X11" on Lion
  ([CMake list, 2012](https://cmake.org/pipermail/cmake/2012-August/051646.html)). `/usr/X11R6`
  was kept as a compatibility symlink. Jeremy Huddleston: "we symlink /usr/X11R6 to /usr/X11"
  ([X11-users, 2007](https://lists.apple.com/archives/X11-users/2007/Dec/msg00162.html)).
- **XQuartz, third-party:** installs to **`/opt/X11`**. Its `compile.sh` sets `PREFIX=/opt/X11`
  and `IDENTIFIER_PREFIX=org.xquartz`
  ([XQuartz/XQuartz compile.sh](https://github.com/XQuartz/XQuartz/blob/main/compile.sh)). The
  package's `postinstall` script does the rest
  ([pkg/scripts/postinstall](https://github.com/XQuartz/XQuartz/blob/main/pkg/scripts/postinstall)):
  - it loads `/Library/LaunchDaemons/org.xquartz.privileged_startx.plist` with `launchctl`;
  - it runs `font_cache --system`;
  - it creates `/usr/X11 → /opt/X11` and `/usr/X11R6 → /opt/X11` only if they are missing.

**Why X moved out of `/usr/X11`:** I found no official Apple statement **[unconfirmed]**. The
evidence fits an ownership split:

- once X became third-party, it moved out of the OS-owned `/usr` tree into `/opt`;
- OS upgrades then removed the `/usr/X11` symlinks. The Yosemite installer removed the symlink and
  broke builds
  ([Wireshark bug thread, 2015](https://www.wireshark.org/lists/wireshark-bugs/201505/msg00278.html));
- El Capitan's SIP "clamps down on what can be installed where" in `/usr`
  ([Wireshark](https://www.wireshark.org/lists/wireshark-bugs/201505/msg00186.html)).

**[inference]** The lesson is about who owns the files: OS-owned X goes in an OS path
(`/usr/X11`), and add-on X goes outside it (`/opt/X11`). That is the same System-vs-Local split
NextBSD already makes.

**How XQuartz builds Mesa and GL [src: XQuartz repo]**

- **Pinning:** every component is a git submodule pinned by commit hash. To update one, you "checkout
  the appropriate branch in the submodule and then commit the changed hash at the top level"
  (`compile.sh`). Patches sit beside each component as `src/<name>.patches/` and options as
  `src/<name>.confopt`.
- **LLVM:** `src/llvm-project` is a submodule, built by `src/llvm-project.confopt` with these
  settings:
  - `-DLLVM_TARGETS_TO_BUILD="X86;AArch64"`, `LLVM_ENABLE_PROJECTS=` (empty, so no clang);
  - `LLVM_BUILD_LLVM_DYLIB=OFF`;
  - no tests, utils, zlib, zstd or libxml2;
  - installed into a build-only prefix, `/opt/buildX11-llvm`. LLVM is not shipped as a library.
- **Mesa:** `src/mesa/mesa.confopt` is
  `-Degl=disabled -Dllvm=enabled -Dshared-llvm=disabled -Dgallium-drivers=softpipe,llvmpipe`. So
  LLVM is linked statically into the GL driver, and only the software rasterizers are built.
  Hardware GL on macOS goes through Apple's OpenGL.framework via Mesa's Apple GLX path
  ([Mesa macOS notes](https://kusma.pages.freedesktop.org/mesa/macos.html)).
- **Signing:** `glxgears` and `glxinfo` get an `llvmpipe-jit-entitlements.plist`, because
  "llvmpipe JITs shaders at runtime" (`compile.sh`).
- **Size:** `XQuartz-2.8.6.pkg` is **116.3 MiB** as a universal x86_64+arm64 package. It contains
  the server, libraries, Mesa with LLVM linked in, fonts, xterm and the other apps **[measured from
  the GitHub release asset]**. One architecture is roughly half of that **[inference]**.

**For NextBSD:** XQuartz is the best model for *how* to build: pinned upstream submodules, upstream
build systems, a trimmed LLVM, `org.<vendor>.*` launchd jobs and one prefix. It is the wrong model
for *where* to install, because `/opt` signals an add-on, not the OS.

### 1.2 FreeBSD: X was never built in `src`

- Up to 4.x, X (XFree86) came as **distribution sets chosen in sysinstall**, the "X-" sets,
  installed under `/usr/X11R6`
  ([4.9 Handbook, choosing a distribution](https://docs-archive.freebsd.org/doc/4.9-RELEASE/usr/share/doc/en_US.ISO8859-1/books/handbook/install-choosing.html);
  [4.7 Handbook, X install](https://docs-archive.freebsd.org/doc/4.7-RELEASE/usr/share/doc/en/books/handbook/x-install.html)).
  - The default was XFree86 3.x until 4.6 and XFree86 4.x from then on.
  - The sets came from the ports/XFree86 build, not from `/usr/src` **[inference from the
    Handbook; I could not confirm the set provenance for each release]**.
- **X.Org replaced XFree86 as the default in 5.3** (2004), switched with the ports variable
  `X_WINDOW_SYSTEM`
  ([HEADSUP, freebsd-current 2004-07](https://lists.freebsd.org/pipermail/freebsd-current/2004-July/032321.html);
  [6.1 Handbook](https://docs-archive.freebsd.org/doc/6.1-RELEASE/usr/share/doc/handbook/x-install.html)).
  The 2004 XFree86 licence change is the commonly cited reason across the BSDs. I did not fetch a
  FreeBSD primary source for it **[unconfirmed for FreeBSD specifically]**.
- **May 2007, X.Org 7.2:** modular X went into ports and `X11BASE` was folded into `LOCALBASE`.
  `/usr/X11R6` was retired and X moved to `/usr/local`
  ([cvs-ports commit](https://lists.freebsd.org/pipermail/cvs-ports/2007-May/125418.html);
  [OSNews](https://www.osnews.com/story/17947/freebsd-xorg-72-commit/)).
- **2008:** sysinstall dropped the X distribution menus, and X became packages only
  ([r186152](https://lists.freebsd.org/pipermail/svn-src-head/2008-December/001868.html)).
- **Today:** the FreeBSD 15 packages split Mesa as follows **[measured, `mesa-libs-26.2.2_1` and
  `mesa-dri-26.2.2_1` file lists]**:
  - `mesa-libs` holds `libgallium-26.2.2.so` (all gallium drivers, 43 MiB), `libEGL_mesa`,
    `libGLX_mesa`, `libgbm` and `gbm/dri_gbm.so`;
  - `mesa-dri` holds the `dri/*_dri.so` symlinks to `libdril_dri.so` and the Vulkan drivers (57 MiB);
  - both packages depend on `llvm19`, which is built with clang, lld, lldb, MLIR, Polly, OpenMP,
    static libraries and docs. That is the 1.8 GB.

**For NextBSD:** FreeBSD offers no prior art for X built in base; it never had it. It does supply
the paths that FreeBSD packages expect (`/usr/local/...`), and NextBSD has to coexist with those.

### 1.3 NetBSD: `xsrc` and the X11R7 sets, built by `build.sh` (close prior art)

**Source layout [src]**

- Upstream trees live in the separate `xsrc` module as `xsrc/external/mit/<pkg>/dist/`. The BSD
  makefiles that build them live in `src/external/mit/xorg/...` and "reach over" into `../dist`
  ([src/external/README](https://github.com/NetBSD/src/blob/trunk/external/README)).
- `build.sh` with `MKX11=yes` builds X along with base. `bsd.own.mk` sets `X11SRCDIR` to the
  sibling `../xsrc` or `/usr/xsrc`, and `X11ROOTDIR?=/usr/X11R7`
  ([share/mk/bsd.own.mk](https://github.com/NetBSD/src/blob/trunk/share/mk/bsd.own.mk), around
  lines 1865–1882).

**Pinning [src]**

- Each component is a vendor import ("initial import of …") followed by a merge into the main
  branch ("merge …"), which is the CVS vendor-branch workflow. Recent examples
  ([xsrc commits](https://github.com/NetBSD/xsrc/commits)):
  - "initial import of libX11-1.8.14" and "merge libX11 1.8.14, libXi 1.8.4…", both on 2026-10-18;
  - "initial import of mesa 21.3.7" on 2022-05-09.
- Versions are pinned by what was imported, and `HAVE_MESA_VER` picks between `MesaLib` (21) and
  `MesaLib.old` (19).

**Versions in the tree today [src]**

| Component | Version |
|---|---|
| xorg-server | 21.1.25 |
| libX11 | 1.8.14 |
| MesaLib | **21.3.7** (unchanged since 2022) |
| In-tree LLVM | **13.0.0** (`external/apache2/llvm/Makefile.inc`) |

**Mesa and LLVM [src]**

- `MKLLVMRT` ("LLVM runtime") defaults to yes on amd64, i386 and aarch64 when X is built
  (`bsd.own.mk` lines 1556–1560).
- It builds only the LLVM libraries Mesa needs (`external/apache2/llvm/librt/Makefile`):
  - core, the JIT and codegen libraries;
  - the native target;
  - AMDGPU on x86 and evbarm (`BUILD_RADEON`).
- `NOSTATICLIB=yes` is set, and the libraries are **linked statically into `gallium_dri.so`**
  through `external/apache2/llvm/link.mk`
  ([lib/gallium/Makefile](https://github.com/NetBSD/src/blob/trunk/external/mit/xorg/lib/gallium/Makefile)).
- llvmpipe and radeonsi are enabled only when `MKLLVMRT` is set.

**Sonames:** NetBSD renumbers to its own shlib versions, for example `libX11.so.7.1`,
`libGL.so.3.0` and `libdrm.so.3.8` **[measured, NetBSD 11.0 xbase list]**. Upstream uses
`libX11.so.6`, `libGL.so.1` and `libdrm.so.2`.

**Sets (NetBSD 11.0 amd64) [measured]**

| Set | xz | Installed |
|---|---|---|
| `xbase` (client libraries, libGL, libdrm, clients) | 6.5 MB | 29.4 MiB |
| `xserver` (Xorg and drivers, **plus Mesa DRI**) | 27.9 MB | 120.7 MiB |
| `xfont` | 28.9 MB | 75.4 MiB |
| `xcomp` (headers, static libraries) | 5.9 MB | — |
| `xetc` | 35 kB | — |

The Mesa DRI drivers are `xserver-*-drivers` set members
([distrib/sets/lists/xserver/mi](https://github.com/NetBSD/src/blob/trunk/distrib/sets/lists/xserver/mi)).
**`gallium_dri.so.0` alone is 87.4 MiB**, with LLVM 13 linked in, and the classic
`mesa_dri_drivers.so.0` is 17.8 MiB.

**Coexistence with packages:** pkgsrc lets the user pick either the base X (`X11_TYPE=native`) or
pkgsrc's own X (`X11_TYPE=modular`). The choice has been argued over for years. Some developers
advise `modular` for desktops, and others object that "NetBSD ships with X11, this should be the
one used by default"
([pkgsrc-users 2011](https://mail-index.netbsd.org/pkgsrc-users/2011/09/07/msg014908.html);
[tech-pkg 2012](https://mail-index.netbsd.org/tech-pkg/2012/06/02/msg009429.html)). A path change
to `/usr/X11R7` broke `native` builds
([PR 54964](https://gnats.NetBSD.org/54964)).

**For NextBSD:**

- **Good:** one prefix, sets that can be left out, LLVM limited to what Mesa needs, and LLVM
  shared with the base toolchain source.
- **Bad:** the reach-over makefiles mean every Mesa upgrade is a hand port of meson's source lists
  and generated files. That is the most likely reason NetBSD's Mesa is four years stale while its
  libraries are current **[inference; supported by the "generated files outside dist" commit
  history]**.

### 1.4 OpenBSD: xenocara, X in base under `/usr/X11R6` (close prior art)

**Structure [src]**

- `xenocara` is a separate source tree from `src`, and it builds the `xbase`, `xshare`, `xfont`
  and `xserv` sets ([xenocara README](https://cgit.xenocara.org/xenocara/plain/README.md);
  [OpenBSD Handbook X11](https://www.openbsdhandbook.com/x11/)).
- The prefix is `/usr/X11R6` (`xenocara/distrib/sets/lists/xbase/md.amd64`).
- Most components build with their own autoconf, driven by a `Makefile.bsd-wrapper`. For example,
  the xserver wrapper passes `--with-module-dir=${LIBDIR}/modules --enable-privsep …`
  ([xserver/Makefile.bsd-wrapper](https://github.com/openbsd/xenocara/blob/master/xserver/Makefile.bsd-wrapper)).
- **Mesa is the exception.** It is built from **hand-written BSD makefiles** in `lib/mesa/mk/`, one
  directory per internal library (`libllvmpipe`, `libiris_gen*`, `libradeonsi_gfx*` …), rather
  than with meson ([lib/mesa/mk](https://github.com/openbsd/xenocara/tree/master/lib/mesa/mk)).

**Versions [src]**

- Mesa is **25.0.7** ("Merge Mesa 25.0.7", 2025-06-05).
- xserver is 21.1.25 and libX11 is 1.8.14.
- Updates come in as merges onto CVS vendor branches.

**LLVM [src]**

- A shared `libLLVM` has been built in base since 2019: "Build and install a shared libLLVM,
  llvm-config and llvm includes. This is required to build the radeonsi Mesa driver" (openbsd/src
  `gnu/usr.bin/clang/libLLVM/Makefile` history, 2019-03-05).
- Its static archive is not installed, which "saves ~85MB in /usr" (2019-04-02).
- It is built from the **same LLVM as the base compiler**. Updates: "update build infrastructure
  for llvm-19.1.7" (2025-06-11), then "llvm-21.1.6" (2026-05-29).
- It contains the **native target plus AMDGPU only** (`Makefile.arch`: the target list includes
  `"${arch}" == ${LLVM_ARCH} || "${arch}" == "AMDGPU"`).
- It installs as `/usr/lib/libLLVM.so.<openbsd-major>` in the **`base`** set, not an X set
  (`distrib/sets/lists/base/md.amd64`: `./usr/lib/libLLVM.so.10.0`).

**Mesa configuration [src: `lib/mesa/mk/config.mk`]**

- `WITH_LLVM=yes` everywhere except 32-bit powerpc. It compiles with `-DLLVM_IS_SHARED=1` and
  `-DGALLIVM_USE_ORCJIT=0`, so it uses MCJIT.
- **llvmpipe is built wherever LLVM is**, and softpipe and `swrast_kms` are always built.
- radeonsi and RADV on amd64, arm64, i386, powerpc64 and riscv64.
- i915, crocus, iris and ANV on amd64 and i386.
- r300 and r600 on most architectures.
- No GLVND: `libGL.so.19.2` and `libEGL.so.2.0` are Mesa's own libraries, renumbered.

**Sets (OpenBSD 7.8 amd64) [measured]**

| Set | tgz | Installed |
|---|---|---|
| `xbase78` (libraries and Mesa) | 73.1 MB | 245.0 MiB |
| `xserv78` | 11.5 MB | 33.9 MiB |
| `xfont78` | 22.5 MB | 34.2 MiB |
| `xshare78` | 4.4 MB | — |

The largest files:

- `libOSMesa.so` 72.1 MiB, `libgallium_dri.so` 34.2 MiB;
- the Vulkan drivers, about 50 MiB together: intel 19.5, intel_hasvk 16.6, radeon 14.2 MiB;
- **`/usr/lib/libLLVM.so` 90.0 MiB**, in `base78`.

**How ports use it [inference; widely known but not checked against a primary source here]:**
OpenBSD ports build against the base X in `/usr/X11R6` and do not ship their own libX11 or Mesa,
so there is only ever one copy.

**For NextBSD:**

- **Good:** Mesa stays current, `libLLVM` comes from the same LLVM as the compiler and is trimmed
  to native+AMDGPU, llvmpipe is always available, and there is one prefix and one copy.
- **Bad:** the hand-maintained Mesa makefiles cost OpenBSD a developer's ongoing effort (jsg@) at
  every Mesa merge **[inference]**.
- **Bad:** the renumbered sonames would break the FreeBSD packages NextBSD has to keep running.

### 1.5 GhostBSD: FreeBSD-style packages from its own repo

- `ghostbsd-build` assembles the live image from packages
  ([ghostbsd-build](https://github.com/ghostbsd/ghostbsd-build)).
- The repos are `pkg.ghostbsd.org/stable/${ABI}/latest` and `.../base`
  ([pkg/GhostBSD.conf](https://github.com/ghostbsd/ghostbsd-build/blob/master/pkg/GhostBSD.conf)).
- The packages are built from `ghostbsd/ghostbsd-ports`, "FreeBSD ports with GhostBSD ports".
- Graphics come from the ports set, for example `packages/drivers`: `drm-kmod`,
  `xlibre-xf86-input-*` and `xlibre-xf86-video-{scfb,vesa,vmware,qxl}`. It also ships a `gershwin`
  desktop list.

GhostBSD does not build X in base; it uses ports and poudriere, which NextBSD's constraints rule
out. Its relevance is that **it ships XLibre and Gershwin today**, so its driver choice is a
reference point.

### 1.6 helloSystem: FreeBSD packages

The ISO is assembled from FreeBSD packages listed in `settings/packages.*`
([helloSystem/ISO](https://github.com/helloSystem/ISO)). For example, `packages.common-14` lists:

- `xorg-server`;
- `xf86-input-{evdev,keyboard,libinput,mouse,vmmouse}`;
- `xf86-video-{ati,cirrus,intel,scfb,vesa,vmware,qxl}`;
- `drm-510-kmod`, `mesa-libs` and `mesa-dri`.

So it ships the full Mesa and llvm closure. It is not prior art for building from source.

### 1.7 ravynOS: no X; its own WindowServer; libdrm inside `OpenGL.framework`

- **Earlier releases:** the "Tanuki series used a traditional X11/KDE desktop"
  ([v0.4.0pre4 release notes](https://github.com/ravynsoft/ravynos/releases/tag/v0.4.0pre4)).
  Where its X stack came from is **[unconfirmed]**. It was most likely FreeBSD packages.
- **Today (`main` and `darwin` branches) [src]:**
  - a Cocoa/Mach `CoreServices/WindowServer` on the BSD framebuffer, vendoring `libinput`,
    `libevdev` and `libxkbcommon` in-tree;
  - **no Mesa and no X server** in the tree (code search for gallium, xorg-server and libGL.so
    found nothing outside the toolchain).
- **Its `Frameworks/OpenGL` builds `libdrm` and `libpciaccess` from source and copies
  `libdrm.so.2` into `OpenGL.framework/Versions/A/`**, linked with `-Wl,-R$ORIGIN`
  ([Frameworks/OpenGL/Makefile](https://github.com/ravynsoft/ravynos/blob/main/Frameworks/OpenGL/Makefile)).
  `OpenGL.c` itself is an empty stub.

**For NextBSD:** this is the only Darwin-style "graphics libraries inside a `/System` framework"
precedent. It shows the cost: ELF has no framework search path, so it needs `$ORIGIN` rpaths, and
it was never carried as far as Mesa.

### 1.8 PureDarwin: marginal

- The 2008–2009 discussions say the Darwin DDX in xorg-server had bit-rotted. On PureDarwin people
  used an XFree86 port or MacPorts
  ([macports-dev 2009](https://lists.macosforge.org/pipermail/macports-dev/2009-February/007168.html)).
- I found no current PureDarwin X or Mesa build **[unconfirmed]**.
- It is not relevant beyond confirming that Darwin X has always been either an Apple-shipped
  `/usr/X11` or an add-on.

### 1.9 Comparison

| | XQuartz | NetBSD xsrc | OpenBSD xenocara | NextBSD proposal |
|---|---|---|---|---|
| Who owns it | Add-on | Base (optional sets) | Base | Base (optional packages) |
| Prefix | `/opt/X11` (with `/usr/X11` symlink) | `/usr/X11R7` | `/usr/X11R6` | `/usr/X11` |
| Pinning | git submodule hash | CVS vendor import | CVS vendor import | Vendored `dist/` plus `NEXTBSD.md` (contrib style) |
| Build system | **upstream** (meson, autoconf, cmake) | reach-over BSD make | autoconf wrapper; **Mesa in hand-written make** | **upstream** (meson, autoconf) |
| LLVM for Mesa | Own trimmed build, static | In-tree LLVM 13 subset, static | Base `libLLVM.so` (native+AMDGPU), shared | `nextbsd-toolchain` `libLLVM` (native+AMDGPU), shared |
| Mesa version | Current submodule | 21.3.7 (2022) | 25.0.7 (2025) | Pinned current release |
| Sonames | Upstream | Renumbered | Renumbered | **Upstream** (required for FreeBSD packages) |
| GLVND | No | No | No | Yes; the NVIDIA bundle needs it |

---

## 2. Install layout recommendation

### 2.1 Options

| Option | Fit with Darwin | ldconfig | pkg-config | Headers | Compatibility with FreeBSD packages | Removable | Verdict |
|---|---|---|---|---|---|---|---|
| **`/usr`** (libraries in `/usr/lib`, data in `/usr/share/X11`) | Darwin keeps OS Unix libraries in `/usr/lib` | Nothing to add | `/usr/libdata/pkgconfig`, already searched by FreeBSD's pkgconf **[inference]** | `/usr/include/{X11,GL,EGL,xcb,libdrm}`, **always on the compiler's search path** | Best runtime resolution, but base headers leak into every port build | Mixed in with the rest of base | Second choice |
| **`/usr/X11`** (one prefix) | **Apple's own location for OS-shipped X11 (10.5–10.7)** | Add `/usr/X11/lib` | Add `/usr/X11/lib/pkgconfig` to the default path | Separate; nothing leaks unless asked for | Good when listed before `/usr/local/lib` | Clean: a whole prefix | **Recommended** |
| `/usr/X11R7` (NetBSD) or `/usr/X11R6` (OpenBSD, old FreeBSD) | Not Darwin | Same as `/usr/X11` | Same | Same | Same; old scripts hard-code `/usr/X11R6` (pkgsrc `native` broke on R7) | Clean | Possible; the name is dated |
| `/opt/X11` (XQuartz) | Darwin's mark for **add-on** X | Same | Same | Same | Same | Clean | **No**: says third-party, not OS |
| `/System/Library/Frameworks/{OpenGL,X11}.framework` or `/System/Library/X11` | Closest to "OS-owned lives in /System" | Needs a path or `$ORIGIN` rpaths in every consumer (ravynOS) | Every `.pc` in a non-standard place | Inside a bundle; nothing finds them by default | Programs from FreeBSD packages would never find a framework without ldconfig entries anyway | Clean | No: ELF has no framework search, and every upstream build and FreeBSD package expects a Unix prefix |

### 2.2 Recommendation

**One prefix, `/usr/X11`, plus Darwin-domain locations for things the user or admin manages.**

**Under `/usr/X11`:**

| Path | Contents |
|---|---|
| `bin/` | `Xorg` (XLibre), `xinit`, `xauth`, `xkbcomp`, `setxkbmap`, `xset`, `xinput`, `xrandr`, `xrdb`, `xmodmap`, `xprop` … |
| `lib/` | libdrm, `libX11.so.6`, libxcb …, `libGL.so.1`, `libEGL.so.1`, `libGLX.so.0`, `libOpenGL.so.0` (GLVND), `libGLX_mesa.so.0`, `libEGL_mesa.so.0`, `libgallium-<ver>.so`, `libgbm.so.1`, `libLLVM.so.<N>`* |
| `lib/dri/` | Mesa DRI drivers (Mesa `-Ddri-search-path`) |
| `lib/gbm/` | GBM backends (`dri_gbm.so`; NVIDIA's `nvidia-drm_gbm.so` goes here when activated) |
| `lib/xorg/modules/` | X server modules (XLibre `module_dir`) |
| `lib/pkgconfig/` | `.pc` files |
| `include/` | Headers, ideally in a separate SDK package |
| `share/X11/xkb/` | xkeyboard-config |
| `share/glvnd/egl_vendor.d/` | `50_mesa.json` (GLVND `DATADIR`) |
| `share/egl/egl_external_platform.d/` | NVIDIA's EGL external-platform JSON when activated |
| `share/vulkan/icd.d/` | Only if Vulkan is ever shipped (it is out of the Gershwin scope) |

\* Where `libLLVM` lives depends on §4. If `nextbsd-toolchain` provides it, it could go in
`/usr/lib` (the OpenBSD model). It belongs with whatever package installs it.

**Darwin-domain locations:**

- **Fonts:** `/System/Library/Fonts` (OS-owned), `/Local/Library/Fonts` (admin) and
  `~/Library/Fonts` (user). Gershwin already ships a `fonts.conf` that scans
  `/System/Library/Fonts` and `~/Library/Fonts`
  ([gershwin-system Library/Preferences/fonts.conf](https://github.com/gershwin-desktop/gershwin-system/blob/main/Library/Preferences/fonts.conf)).
  XQuartz's font path likewise includes `/Library/Fonts`.
  - The base fontconfig's `fonts.conf` should list `/System/Library/Fonts`,
    `/Local/Library/Fonts`, `~/Library/Fonts` and **also `/usr/local/share/fonts`**, so fonts from
    FreeBSD packages are still found.
  - The base X server's core font path should point at the same tree.
- **System configuration that the admin edits:** follow NextBSD's seed-once rule. `nextbsd-overlays`
  seeds `/etc/X11/xorg.conf.d` and `/etc/fonts`; the repo itself ships no `/etc`, as
  nextbsd-contrib rule 4 requires.
- **launchd:** any jobs (a font-cache job, or a future `privileged_startx`-style helper) go in
  `/System/Library/LaunchDaemons/org.nextbsd.*.plist`, following XQuartz's
  `org.xquartz.privileged_startx`.
- **`/usr/X11R6 → /usr/X11` compatibility symlink:** optional. It is cheap, but it invites
  hard-coded paths, so it is **[inference]** best left out unless something needs it.

**Why `/usr/X11` and not `/usr`:**

1. It is Darwin's own precedent for X shipped as part of the OS.
2. It keeps `/usr/include/X11` and `/usr/include/GL` out of every FreeBSD port build. A port
   building against a newer libX11 or Mesa from `/usr/local` would otherwise pick up older base
   headers when an include path is missing.
3. A headless install leaves out one prefix.
4. The NVIDIA activation script needs exactly one set of canonical directories to wire into.

The cost is one ldconfig entry and one pkg-config path, both owned by NextBSD.

### 2.3 What each path setting has to be

| Setting | How it is set | Value | Notes |
|---|---|---|---|
| **ldconfig hints** | NextBSD's `ldconfig` shim runs `ldconfig -elf /lib /usr/lib /usr/lib/system /usr/local/lib $(cat /usr/local/libdata/ldconfig/*)` ([nextbsd-userland overlay/private/etc/rc.d/ldconfig](https://github.com/nextbsd/nextbsd-userland/blob/main/overlay/private/etc/rc.d/ldconfig)) | Add `/usr/X11/lib` **before `/usr/local/lib`**, both in the shim and in the image build's hint priming | Today the shim runs only after a pkg install; it is not a boot job (nextbsd#280/#281). The base image must ship correct hints, and the launchd-native replacement in #281 must include the path |
| **pkg-config** | pkgconf's built-in default path | Add `/usr/X11/lib/pkgconfig` after `/usr/local/libdata/pkgconfig` | For building against base X. A FreeBSD port then finds its own `.pc` files first, which is what it expects |
| **Mesa DRI search** | meson `-Ddri-search-path` | `/usr/X11/lib/dri` | Override with `LIBGL_DRIVERS_PATH` |
| **GBM backends** | Mesa's `gbm-backends-path` / libdir | `/usr/X11/lib/gbm` | Override with `GBM_BACKENDS_PATH`. **NVIDIA:** `nvidia-activate.sh` today wires into `/usr/local` ([nvidia-mkbundle.sh header](https://github.com/nextbsd/nextbsd-kernel-extensions/blob/main/tools/nvidia-mkbundle.sh)) and must target `/usr/X11/lib/gbm`, `/usr/X11/share/glvnd/egl_vendor.d`, `/usr/X11/lib/xorg/modules/{drivers,extensions}` and `/usr/X11/share/egl/egl_external_platform.d` |
| **GLVND EGL vendors** | libglvnd `DATADIR` at build time, plus `/etc/glvnd/egl_vendor.d` | `/usr/X11/share/glvnd/egl_vendor.d` | Vendor JSONs name libraries by bare soname (`"library_path" : "libEGL_mesa.so.0"`, measured in FreeBSD's `50_mesa.json`), so ldconfig order decides which copy loads |
| **GLX vendor** | GLVND picks it from the X server, with libmap for indirect | FreeBSD packages use `libmap.d`: `mesa.conf` maps `libGLX_indirect.so.0 → libGLX_mesa.so.0` (measured), and the NVIDIA bundle writes `nvidia.conf` mapping `libGLX_indirect.so.0 → libGLX_nvidia.so.0` | Base should ship the Mesa mapping in `/etc/libmap.d/`, seeded once. **Two files mapping the same name conflict**: NVIDIA activation has to replace the Mesa one |
| **X modules** | XLibre `--with-module-dir` | `/usr/X11/lib/xorg/modules` | An `xorg.conf` `ModulePath` can add `/usr/local/lib/xorg/modules` for drivers from FreeBSD packages, but the **XLibre module ABI** must match (see §2.4) |
| **xkb** | xserver `--with-xkb-path`; libxkbcommon default | `/usr/X11/share/X11/xkb`, with compiled keymaps in `/var/db/xkb` (OpenBSD's choice) | |
| **fontconfig** | `--with-default-fonts`, `--sysconfdir` | Config in `/etc/fonts`, seeded once, with the `<dir>`s from §2.2; cache in `/var/db/fontconfig` | Gershwin sets its own `FONTCONFIG_FILE`-style config under `/System/Library/Preferences` |

### 2.4 Coexistence with FreeBSD packages installed later in `/usr/local`

**Which copy does a program get?**

1. **Package dependencies are by package name, not by library.** Installing any X application from
   the FreeBSD repo will still pull in `libX11`, `mesa-libs`, `mesa-dri` and therefore `llvm19`
   **[measured: `mesa-libs` closure 35 packages, 2,227 MiB; `xlibre-server` closure 54 packages,
   2,319 MiB]**. Base X does not stop the duplicate install. It only decides which copy loads. Ways
   to soften this, none confirmed:
   - **(a)** NextBSD's own pkg (already patched for the "pkg only from NextBSD" rule, per the
     [nextbsd-pkg wiki](https://github.com/nextbsd/nextbsd-pkg/wiki/NextBSD-pkg-only-from-NextBSD))
     could treat a named set of packages as provided by base;
   - **(b)** the NextBSD repo, which has higher priority, could publish empty "provided by base"
     packages named `libX11`, `mesa-libs` and so on. Version ordering and file conflicts make that
     fragile;
   - **(c)** accept the duplicates.

   **[inference]** (a) is the cleanest and follows FreeBSD pkgbase's direction, but the policy needs
   design work.
2. **Runtime loading, with the same soname in both places** (`libX11.so.6`, `libGL.so.1`,
   `libgbm.so.1` …). FreeBSD's rtld looks in this order:
   - `DT_RPATH` (if there is no `DT_RUNPATH`);
   - `LD_LIBRARY_PATH`;
   - `DT_RUNPATH`;
   - the ldconfig hints, in directory order;
   - `/lib:/usr/lib`.

   So:
   - a FreeBSD package binary with **no runpath** (the common case for ports; **[inference]**, not
     surveyed) gets **base's copy** if `/usr/X11/lib` comes before `/usr/local/lib` in the hints;
   - a binary with **`RUNPATH=/usr/local/lib`** (many meson, cmake, gcc-built and Rust ports)
     gets **the `/usr/local` copy**;
   - within one process, rtld reuses an object already loaded under the same soname, so whichever
     copy loads first wins for everyone in that process. A GNUstep backend under `/System` that was
     linked against base libX11, loaded into a program from a package, will use the package's
     libX11 **[inference from rtld's name matching]**.
3. **Where that is safe and where it is not:**
   - **X client libraries (libX11, libxcb, libXext …) are safe.** They are backward compatible
     under one soname. Either copy works as long as it is at least as new as what the binary was
     built against. Keep base at or above FreeBSD's quarterly versions.
   - **Mesa is not safe.** It must never mix:
     - `libgallium-<exact-version>.so` is loaded by exact file name (the `nextbsd-ports` README
       says mesa-libs and mesa-dri "must always ship as a matched pair");
     - `libGLX_mesa`, `libEGL_mesa`, `dri_gbm.so` and the DRI drivers have to come from one Mesa
       build.

     Because GLVND vendor JSONs use bare sonames and ldconfig order picks the copy, a base GLVND
     can end up loading `/usr/local`'s `libEGL_mesa.so.0` with base's `libgallium`, or the other
     way round. **Mitigations:**
     - ship base's vendor JSON with an **absolute** `library_path`
       (`/usr/X11/lib/libEGL_mesa.so.0`);
     - put Mesa's `dri-search-path` and `gbm` paths under `/usr/X11` (absolute, compiled in);
     - document that installing FreeBSD's `mesa-libs` adds a second, independent GL stack that only
       its own `RUNPATH` binaries use.
   - **The X server is not safe either.** Video and input drivers from FreeBSD packages
     (`/usr/local/lib/xorg/modules`) are built against **FreeBSD's XLibre version**. Each XLibre
     release can bump its video/input module ABI **[inference; the other X-stack audit should
     confirm]**. Base should ship every driver the supported hardware needs, so `xorg.conf` never
     needs `/usr/local` modules. If base pins an XLibre that differs from FreeBSD's quarterly
     packages, FreeBSD's `xlibre-xf86-*` packages won't load.
4. **Keep upstream sonames.** This is required. NetBSD and OpenBSD renumber (`libX11.so.7`,
   `libGL.so.19.2`), which works only because their package trees build against base. NextBSD has
   to satisfy the `DT_NEEDED` entries of FreeBSD-built binaries, so `libX11.so.6`, `libGL.so.1`,
   `libdrm.so.2` and `libgbm.so.1` must be the real upstream names.
5. **Headers and `.pc` files.** With a separate `/usr/X11/include`, a port built on NextBSD with
   the ports tool (which NextBSD itself never uses, but users might) sees only `/usr/local`
   headers. That is consistent with the `/usr/local` libraries it links. This is the main reason to
   prefer a separate prefix over `/usr`.
6. **The NVIDIA bundle.** Its `libGLX_nvidia.so.0` needs `libX11.so.6` and `libXext.so.6`, and
   `libnvidia-egl-gbm.so.1` needs `libgbm.so.1` ([nextbsd#388](https://github.com/nextbsd/nextbsd/issues/388)).
   With these in base, **pkg resolves them to base** if base's package records `shlibs_provided`.
   - The bundled `libgbm.so.1` copy in `nvidia-mkbundle.sh`, the `NVBUNDLE_LIBGBM` workaround,
     can then be **removed**.
   - Base's `libgbm.so.1` is the loader alone (14 KB, no LLVM, measured in FreeBSD's package).
     LLVM is loaded only by `dri_gbm.so` → `libgallium`.

---

## 3. Size estimates

### 3.1 What FreeBSD's packages take today (Gershwin scope)

**Method:** closure over `deps` in FreeBSD's `packagesite.yaml` for `FreeBSD:15:amd64/latest`,
fetched 2026-10-24, using `flatsize` (installed) and `pkgsize` (download). The roots are the ten
packages from pkglist lines 29–37 and 44 **[measured]**.

| Group | Packages | Installed MiB | Download MiB |
|---|---|---|---|
| **`llvm19-19.1.7_4`** | 1 | **1,813.0** | 269.7 |
| python312 and `py312-*` (from libinput, libwacom, and llvm19's scripts) | 6 | 222.0 | 37.1 |
| glib (from libwacom) | 1 | 105.6 | 10.7 |
| **Mesa** (`mesa-libs` 44.0, `mesa-dri` 57.3, `libglvnd` 3.8) | 3 | **105.2** | 19.2 |
| perl5 (llvm19 dependency) | 1 | 62.4 | 16.0 |
| spirv-tools and `spirv-llvm-translator-llvm19` | 2 | 46.6 | 5.6 |
| Other dependencies (freetype, hwdata, webcamd, libinput, pcre2, libxml2, lua53/54, zstd …) | 32 | 62.8 | 12.4 |
| **X packages** (`x11*/` origins: server 4.6, libX11 5.6, libxcb 5.0, xkeyboard-config 10.2, drivers …) | 41 | **36.4** | 8.0 |
| **Total** | **87** | **2,454.1** | **378.7** |

**Findings:**

- **LLVM is 74 % of the X+Mesa install.** LLVM plus the interpreters it and libwacom pull in
  (python, perl, glib) come to 90 %.
- **The X stack itself is about 36 MiB.**
- **The server alone already pulls in everything:** `xlibre-server` depends on `mesa-dri`
  (54 packages, 2,319 MiB). Even `mesa-libs` without `mesa-dri` reaches `llvm19` through
  `spirv-llvm-translator-llvm19`.
- **Inside `llvm19` [measured from the package file list]:**
  - `libLLVM.so.19.1` (all targets) is 117.9 MiB;
  - `libclang-cpp` is 67 MiB, `libMLIR` 64 MiB and `libclang` 36 MiB;
  - the MLIR tools are hundreds of MiB, plus static archives.

  Mesa needs only `libLLVM` at run time. The other ~1.7 GiB is packaging.
- **In `mesa-dri`,** 57 MiB is Vulkan (`libvulkan_intel` 24, `radeon` 18, `lvp` 14 MiB). The
  Gershwin X path does not need Vulkan.
- **arm64:** the same roots come to 2,266 MiB in 65 packages, without vesa and vmmouse. Note that
  **`xlibre-minimal` is missing from `FreeBSD:15:aarch64/latest` today [measured]**, so the
  Gershwin pkglist cannot resolve on arm64 from the FreeBSD repo as of today.

### 3.2 Reference sizes from the BSDs that build X in base

| Item | Installed | Compressed | Source |
|---|---|---|---|
| OpenBSD 7.8 `/usr/lib/libLLVM.so` (X86+AMDGPU, LLVM 19) | **90.0 MiB** | in base78 | [measured] |
| OpenBSD 7.8 `libgallium_dri.so` (llvmpipe, softpipe, radeonsi, r300, r600, iris, crocus, i915) | 34.2 MiB | — | [measured] |
| OpenBSD 7.8 xbase / xserv / xfont | 245 / 34 / 34 MiB | 73.1 / 11.5 / 22.5 MB tgz | [measured] |
| NetBSD 11.0 `gallium_dri.so` **with LLVM 13 static** (X86+AMDGPU) | **87.4 MiB** | — | [measured] |
| NetBSD 11.0 xbase / xserver / xfont | 29 / 121 / 75 MiB | 6.5 / 27.9 / 28.9 MB xz | [measured] |
| FreeBSD `libLLVM.so.19.1`, all targets | 117.9 MiB | — | [measured] |
| FreeBSD `libLLVM` estimated with X86+AMDGPU only | ~85 MiB | — | [inference: target share of `llvm19`'s static archives (72 %) × 118 MiB; matches OpenBSD's measured 90 MiB] |
| FreeBSD `libLLVM` estimated with AArch64 only, or AArch64+AMDGPU | ~68 / ~82 MiB | — | [inference, same method] |
| XQuartz 2.8.6, whole product, universal binary | — | 116.3 MiB pkg | [measured] |

### 3.3 Estimate for NextBSD's base set (amd64, stripped, Gershwin scope)

| Component | Estimate (MiB) | Basis |
|---|---|---|
| libdrm (with the amdgpu, radeon and intel helpers) | ~1 | FreeBSD `libdrm` 1.06 |
| X client libraries (libX11, libxcb, Xext, Xrender, Xft, Xrandr, Xi, Xfixes, Xcursor, Xdamage, Xcomposite, Xinerama, Xt, Xmu, Xpm, Xaw, ICE, SM, xshmfence, Xxf86vm, Xv, xkbfile, Xfont2, fontenc, Xtst, xcb-util*) plus xorgproto, pixman, libpciaccess, libepoxy, libglvnd | 20–30 | FreeBSD flatsizes sum to 29.7, headers included; 15–20 without headers in a runtime-only package **[inference]** |
| XLibre server, the 9 drivers (plus libinput if `xlibre-minimal`'s `xf86-input-libinput` stays), xkeyboard-config, xkbcomp and the small clients | ~16 | FreeBSD flatsizes 15.9 |
| Input dependencies: libinput, libevdev, mtdev, udev-devd, epoll-shim, seatd, libdisplay-info | 3–5 | FreeBSD 2.5 without libwacom, hwdata and webcamd. **Build libinput with `-Dlibwacom=false`** to drop glib and python (~330 MiB). Whether `webcamd` is needed for evdev on NextBSD is up to the X-stack audit |
| hwdata (`pci.ids` …) | 0–10 | 10.1 in FreeBSD; libdrm and Mesa don't need it, libdisplay-info might **[inference]** |
| Text and fonts infrastructure: freetype, fontconfig, expat, png, brotli (if not already in base) | ~12 | FreeBSD flatsizes; libiconv not needed (base libc has iconv) |
| Fonts: cursor, misc-fixed, alias, encodings, plus one TrueType family (DejaVu) | 5–16 | FreeBSD flatsizes 4.6 + 11.3. Gershwin brings its own URW fonts in `/System/Library/Fonts` |
| **Mesa** (GL, EGL, GBM and DRI; gallium llvmpipe, softpipe, iris, crocus, radeonsi, r600, svga, virgl; **no Vulkan**) | 35–45 | FreeBSD `libgallium` 43 MiB with all gallium drivers; OpenBSD 34.2 MiB |
| **`libLLVM`** (native+AMDGPU, shared, no static libraries, no tools) | 80–90 | OpenBSD's measured 90 MiB; FreeBSD-derived estimate 85. Without AMDGPU (no radeonsi) ~65–70 |
| **Total, amd64** | **≈ 190–260 MiB** | |
| Total as xz (ratio 3.5–4 : 1, as in NetBSD's xserver and xbase sets) | ≈ 50–75 MB | **[inference]** |
| arm64 (v3d and vc4 instead of iris and crocus; AArch64+AMDGPU LLVM ~82 or AArch64 alone ~68) | ≈ 170–240 MiB | **[inference]** |

**Compared with FreeBSD packages:** about **2.2 GiB less installed** (about 10×) and about 300 MB
less to download.

**Ways to shrink further, with what each costs:**

| Change | Saves | Cost |
|---|---|---|
| Drop AMDGPU | ~20 MiB of LLVM (AMDGPU archives are 39 MiB of `llvm19`'s 289 MiB static set) | radeonsi |
| Link LLVM statically into `libgallium` with `--gc-sections` (the XQuartz and NetBSD model) | Possibly more | No longer one shared `libLLVM`; any other base consumer (e.g. a future WindowServer shader path) carries its own copy |
| Build Mesa with `-Dllvm=disabled` (option 2 in [nextbsd#388](https://github.com/nextbsd/nextbsd/issues/388)) | ~85 MiB | **No llvmpipe** (softpipe only) and no radeonsi |

**[inference]** The last option is not worth it. Every reference system that ships X in base keeps
llvmpipe wherever LLVM exists, and VMs and unsupported GPUs depend on it.

**The 2 GiB image cap ([nextbsd#388](https://github.com/nextbsd/nextbsd/issues/388)):** at
50–75 MB compressed, the X+Mesa set no longer threatens it.

---

## 4. Fit with the repo plan (E22)

### 4.1 Where it slots in

**A new row for the E22 table**
([E22-Source-Split-Direction](https://github.com/nextbsd/nextbsd-userland/wiki/E22-Source-Split-Direction)):

| Repo | Today | Future | Action |
|---|---|---|---|
| **nextbsd-x11** (provisionally nextbsd-xlibre) | Doesn't exist. Gershwin installs `xlibre-minimal`, drivers and `mesa-dri` from the FreeBSD repo | The graphics userland in base: libdrm, Mesa, GLVND, the X client libraries, the XLibre server and minimal drivers, fontconfig and freetype, and base fonts. Vendored from pinned upstream releases, built with the upstream build systems, cross-built for amd64 and arm64 | **New.** Absorbs `nextbsd-ports` |
| **nextbsd-ports** | FreeBSD ports overlay: patched libdrm and Mesa for VideoCore | — | **Retired** once nextbsd-x11 carries its patches. Archive it; don't delete it (it holds the hardware-validated history) |

**Why a separate repo and not `nextbsd-contrib`:**

- **Contrib's rule 2** is "vendored unmodified". This repo has to carry patches:
  - libdrm's platform-bus support in `xf86drm.c` (~170 lines);
  - Mesa's v3d/vc4 build options and its "`nextbsd` is FreeBSD-flavoured" meson patch, both from
    [nextbsd-ports](https://github.com/nextbsd/nextbsd-ports).
- **Contrib's rule 3** is "links only against the compat sysroot". This repo links against
  `libLLVM` from the toolchain, which crosses that boundary.
- **Size and cadence:** Mesa alone is a very large tree, and it updates far more often than sudo,
  zsh or pico. Contrib's README explains its own existence with "These trees are large and change
  only on a version bump. Keeping them out of `nextbsd-userland` keeps that repo's diffs, clones
  and reviews about the code that is actively worked on"; the same argument separates this repo
  from contrib.
- **Keep contrib's conventions**, though, so the two repos look alike:
  - `src/<name>/dist/` holding the upstream release tarball contents;
  - `src/<name>/NEXTBSD.md` with the version, URL and sha256, what was trimmed, and how to update;
  - `src/<name>/nextbsd-trim.sh`;
  - **add `src/<name>/patches/`**, a quilt-style series in the XQuartz `.patches/` style;
  - **add `upstream-versions.txt`** listing every pin. It is the counterpart of E22's
    `upstream-paths.txt` for a repo whose upstreams are not FreeBSD.
- The repo also gets its own sync script and a per-repo skill, as E22 already describes.
- **Build system:** drive the **upstream** meson and autoconf builds with one cross file per
  architecture (the XQuartz `compile.sh` method). Do **not** use reach-over BSD makefiles. The two
  BSDs that did are the clearest warning:
  - NetBSD's Mesa has been stuck since 2022;
  - OpenBSD keeps a large hand-written `lib/mesa/mk/` tree current at every merge.

**Relation to `nextbsd-toolchain`, which builds LLVM:**

- **Recommended (the OpenBSD model):** `nextbsd-toolchain` pins one `llvm-project` tag. Besides
  the host compiler, it publishes a **target runtime artifact**: `libLLVM.so` cross-built for each
  architecture, with only the native target and AMDGPU, no static libraries and no tools, plus
  `llvm-config` and headers for building against it.
  - nextbsd-x11 builds Mesa against that artifact, the way the kexts build against the kernel SDK.
  - The result is one LLVM version in the whole system.
  - Mesa's supported LLVM range has to include the toolchain's version. The toolchain therefore
    can't move to a new LLVM major before Mesa supports it; Mesa usually supports a new LLVM
    within a release or two **[inference]**.
- **Fallback (the XQuartz and NetBSD model):** nextbsd-x11 builds its own trimmed LLVM statically
  from the same pinned tag, as a vendored or fetched dependency. Use this if a runtime artifact
  from the toolchain is not ready when nextbsd-x11 starts. It is self-contained, but it builds LLVM
  twice and gives Mesa a private copy.
- **Build-time-only dependencies:** iris needs `intel-clc` and other Mesa build tools, which need
  libclang, libclc and SPIRV-LLVM-Translator *at build time*. They belong in the toolchain or in
  the build container, **not in base**. The Mesa and LLVM audits should confirm the exact list.

**Relation to the graphics kexts:** `nextbsd-kernel-extensions-graphics` (drm-kmod) is the kernel
half and nextbsd-x11 is the userland half.

- The libdrm in nextbsd-x11 must match the DRM uAPI headers the kexts export, which is the kernel
  SDK boundary from E21.
- `NextBSD-graphics` needs no kext at install time, but GPU acceleration does.

**Relation to the NVIDIA bundle:**

- With libX11, libXext, libgbm and libdrm in base, `NextBSD-kernel-extensions-nvidia`'s pkg
  dependencies resolve to `NextBSD-graphics` and `NextBSD-x11`.
- The bundled-`libgbm` workaround can go.
- `nvidia-activate.sh` retargets to `/usr/X11` (§2.3).

**Relation to `nextbsd-pkg`:** it packages nextbsd-x11's artifacts, like every other component;
it stays a pipeline. `NextBSD-everything` would depend on the new packages.

**Relation to `nextbsd` `build.sh`:** it fetches the new artifacts. Gershwin's `pkglist.txt`
loses lines 29–37 and 44, and the FreeBSD-repo dependency for X goes away.

### 4.2 Name

| Candidate | For | Against |
|---|---|---|
| `nextbsd-xlibre` (provisional) | Names the distinctive piece | Undersells the repo: libdrm and Mesa are not XLibre, and NextBSD's WindowServer and the NVIDIA GBM path use them with no X at all |
| **`nextbsd-x11`** | Apple's own name for the product ("X11", X11.app); parallels NetBSD's X11R7 and the `/usr/X11` prefix; covers the server and the libraries | Mesa and libdrm still aren't strictly "X11" |
| `nextbsd-graphics` | Accurate for libdrm and Mesa | Easy to confuse with `nextbsd-kernel-extensions-graphics` |

**Recommendation:** `nextbsd-x11`. If Mesa and libdrm are later needed without X (WindowServer),
they can split into `nextbsd-mesa` following the Apple per-project split E22 already favours. The
packages are already split along that line, so the split costs nothing then.

### 4.3 Packages (same `NextBSD-*` naming as `NextBSD-contrib` and `NextBSD-userland`)

| Package | Contents | Why separate |
|---|---|---|
| `NextBSD-graphics` | libdrm, Mesa (GL, EGL, GBM, DRI), GLVND, and `libLLVM` unless the toolchain package ships it | Needed by the NVIDIA bundle and by GPU compositing without X; headless servers leave it out |
| `NextBSD-x11` | X client libraries, freetype, fontconfig, xkeyboard-config, the small X clients, base fonts | Clients (GNUstep apps over ssh -X) need no server |
| `NextBSD-x11-server` | XLibre server and the minimal drivers (evdev, joystick, keyboard, mouse, synaptics, vmmouse, scfb, vesa; plus any modesetting, amdgpu or intel drivers the driver-matrix audit adds) | Mirrors OpenBSD's xserv and NetBSD's xserver |
| `NextBSD-x11-sdk` (optional) | Headers, `.pc` files, `.so` dev symlinks | Mirrors NetBSD's xcomp. Only worth it if NextBSD splits the SDK elsewhere **[unconfirmed whether other NextBSD packages ship headers]** |
| `NextBSD-x11-src` | Source package installed to `/usr/src` | Matches the E22 note "src packages for every project … installed to /usr/src" |

---

## 5. Ranked lessons for NextBSD

1. **Keep upstream sonames and install one consistent Mesa.** NextBSD has to run FreeBSD binaries,
   which NetBSD and OpenBSD don't, so renumbering is not an option. Mixing Mesa pieces from base
   and from `/usr/local` is the one real failure mode. Use absolute paths in GLVND JSONs and in the
   compiled-in DRI and GBM paths, and put base's prefix ahead of `/usr/local/lib` in ldconfig.
2. **Drive the upstream build systems; never reach-over makefiles.** NetBSD's Mesa froze at 21.3.7
   in 2022 while its libraries stayed current. OpenBSD stays current only by hand-porting Mesa's
   meson to BSD make at every merge. XQuartz stays current by running upstream meson, autoconf and
   cmake from one script with pinned submodules and per-component patch directories.
3. **One LLVM, trimmed, shared with the toolchain.** OpenBSD builds a shared `libLLVM` from the
   base compiler's LLVM with native+AMDGPU (90 MiB) and keeps llvmpipe everywhere. That one choice
   removes about 1.7 GiB of `llvm19` packaging (clang, MLIR, lldb, static libraries, python, perl).
   `nextbsd-toolchain` should publish this runtime. Static linking (XQuartz, NetBSD) is the
   fallback.
4. **Keep llvmpipe.** Every reference ships it wherever LLVM exists, and VMs and unsupported GPUs
   rely on it. LLVM-free Mesa (nextbsd#388 option 2) saves about 85 MiB but costs usable software
   GL.
5. **One prefix, `/usr/X11`, as Apple did for OS-shipped X11. Fonts and launchd go in the Darwin
   domains.** `/opt/X11` means an add-on, and `/System/...framework` fights ELF and every upstream
   build. `/System/Library/Fonts`, `/Local/Library/Fonts` and `~/Library/Fonts`, with `org.nextbsd.*`
   jobs in `/System/Library/LaunchDaemons`, give the Darwin feel where it costs nothing; Gershwin
   already uses `/System/Library/Fonts`.
6. **Pin by release tarball plus sha256 in `NEXTBSD.md`, with a patch series.** That is
   nextbsd-contrib's convention plus a `patches/` directory, and it makes absorbing the
   nextbsd-ports patches mechanical. Vendor imports (NetBSD and OpenBSD) and submodule hashes
   (XQuartz) both work. Contrib's `dist/` convention keeps NextBSD's repos uniform.
7. **Base X won't stop FreeBSD's repo from installing a second stack.** FreeBSD packages depend on
   package names. Decide early whether NextBSD's pkg treats base as providing `libX11`, `mesa-libs`
   and so on (the pkgsrc `X11_TYPE` problem, solved by policy), or whether duplicates are accepted.
8. **Drop libwacom (and with it glib and python) and Vulkan from the minimal set.** In FreeBSD's
   closure, libinput→libwacom pulls in about 330 MiB of glib and python, and `mesa-dri` is mostly
   Vulkan (57 MiB). Neither is needed for the Gershwin X path.
9. **Ship every needed X driver in base.** FreeBSD's `xlibre-xf86-*` packages are built against
   FreeBSD's XLibre and won't load into a different pinned server.
10. **Retire nextbsd-ports in the same change that lands its patches,** and move the NVIDIA bundle
    off its private `libgbm.so.1` at the same time. Both workarounds exist only because base had
    no graphics userland.

---

## Appendix A: how the measurements were made

- **FreeBSD:** `https://pkg.freebsd.org/FreeBSD:15:{amd64,aarch64}/latest/packagesite.pkg`,
  decompressed with python-zstandard. The closure walks each package's `deps` map. Sizes are the
  `flatsize` and `pkgsize` fields. `llvm19-19.1.7_4`, `mesa-libs-26.2.2_1` and `mesa-dri-26.2.2_1`
  were downloaded and their tar listings read for per-file sizes.
- **NetBSD 11.0 amd64:** `xbase`, `xserver` and `xfont` `.tar.xz` from `cdn.netbsd.org`, listed with
  `tar tvJf`.
- **OpenBSD 7.8 amd64:** `xbase78`, `xserv78`, `xfont78` and `base78` `.tgz` from `cdn.openbsd.org`,
  streamed and listed with `tar tvzf`.
- **Estimate of target LLVM size:** the share of `llvm19`'s `libLLVM*.a` bytes in the core libraries
  plus the chosen targets (X86+AMDGPU: 72.4 %; AArch64: 58 %), times the measured 117.9 MiB
  all-target `libLLVM.so`. OpenBSD's measured 90.0 MiB X86+AMDGPU `libLLVM.so` cross-checks it.
- Working files are under
  a local working copy.

## Appendix B: open items for other audits

- **X stack:** whether XLibre's module ABI changes between the release NextBSD pins and FreeBSD's
  quarterly; whether `xf86-input-libinput` stays in the minimal set; whether `webcamd` is needed
  for evdev on NextBSD.
- **Mesa driver matrix:** the final gallium list per architecture; whether iris needs `intel-clc` at
  build time (a toolchain dependency); whether the meson `nextbsd` OS patch from nextbsd-ports is
  still needed when cross-building with a `freebsd` triple.
- **LLVM:** the LLVM major supported by the pinned Mesa, against the toolchain's pin; shared vs
  static; AMDGPU on arm64.
- **Unconfirmed here:** Apple's stated reason for `/opt/X11`; how ravynOS's Tanuki-era X was
  sourced; the build provenance of FreeBSD 4.x's X sets; whether FreeBSD ports binaries mostly lack
  `RUNPATH`.
