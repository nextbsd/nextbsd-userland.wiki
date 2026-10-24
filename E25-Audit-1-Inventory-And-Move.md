# E25 audit 1: nextbsd-displayserver-support — inventory and move plan

Read-only audit, 2026-10-24. No PRs, tickets, wiki edits or workflow runs.

**Sources read** (shallow clones of `main`; citations are `repo/path:line` at these commits):

| Repo | Commit |
|---|---|
| nextbsd-displayserver-support | `5ad9e51` "Initial commit" (README only) |
| nextbsd-xlibs | `d461ddd` |
| nextbsd-mesa | `c65fcf7` |
| nextbsd-xlibre | `7682a23` |
| nextbsd-gnustep-support | `e5fd4a7` |
| nextbsd-gershwin-support | `803df2e` |
| nextbsd-printing-support | `8bc81a7` |
| nextbsd-freebsd-compat | `b410cd4` (rtld `/usr/X11/lib`, #61) |
| nextbsd-overlays | `d4c16f4` |
| nextbsd-pkg | `e22bf55` |
| nextbsd-toolchain | `main` (for on-device pkgconf) |
| nextbsd-userland.wiki | `464b529` (E23, E24, Source-Repo-Conventions) |

Also checked: the amd64 `continuous` artifacts of compat, xlibs, mesa, xlibre, gnustep-support and gershwin-support (downloaded, listed, and every ELF's `DT_NEEDED` read with `objdump -p`), the WindowServer plan (https://pkgdemon.github.io/WindowServer-Plan.html?v=20260514), and issues nextbsd-pkg#25/#26/#27 and nextbsd-xlibre#8.

**Maintainer constraints applied to this audit:**
- **XLibre stays for good.** The GNUstep WindowServer becomes the primary display server, and XLibre provides compatibility for non-GNUstep X apps (like XQuartz on macOS). The move must not degrade X in any way. The shared repo serves both servers long-term; X-only pieces stay in xlibs and xlibre.
- **No Wayland, ever.** No libwayland, no wayland-protocols, and no Wayland options in anything moved.

---

## 0. Summary of recommendations

1. **Move these 14 components** into nextbsd-displayserver-support:
   - libdrm, pixman, expat, freetype, fontconfig;
   - libxkbcommon (core only), xkeyboard-config;
   - epoll-shim, libudev-devd, linux-input-shim, libevdev, mtdev, libinput;
   - and the **gperf** host tool, which fontconfig needs.

   None of the 13 shipped libraries links any X library (§1.3). All 14 sit under both XLibre and the WindowServer plan.
2. **libxkbcommon-x11 stays in nextbsd-xlibs.** It needs libxcb. xlibs builds it from the *same* pinned libxkbcommon tarball and stages only the `-x11` files. Its version must match displayserver-support's libxkbcommon exactly (§1.4).
3. **These do *not* move.** Everything X-only stays where it is:
   - **nextbsd-xlibre:** libepoxy, libxcvt, libpciaccess, xkbcomp, the server, the drivers and the tools;
   - **nextbsd-xlibs:** libXft, libXfont2, libfontenc, libxkbfile and the X client libraries.

   libepoxy in particular needs Mesa and Xlib, and its only consumer is glamor.
4. **Keep the prefix `/usr/X11` for the moved pieces** (§2). The move then changes which repo builds them and nothing else: no soname, no `.pc` location and no compiled-in path changes. So X can't regress. It also keeps `<linux/input.h>` and `<libudev.h>` out of `/usr/include`.
5. **New CI chain:**

   ```
   compat (+ userland, once the IOKit libudev lands) → displayserver-support → xlibs → mesa → xlibre
   ```

   gnustep-support and gershwin-support stage displayserver-support and xlibs. printing-support doesn't change (§3).
6. **Migration in four merge steps**, each green on its own, with no dispatches (§4):
   1. displayserver-support builds and publishes (consumed by nobody yet).
   2. mesa, gnustep-support and gershwin-support add displayserver-support to their sysroot. While xlibs still duplicates the libraries this is harmless.
   3. xlibre drops its moved components and stages displayserver-support, in one PR.
   4. xlibs drops its moved components, last.

   Two `base_list` markers must change, or CI fails at once (§4.1).
7. **Packaging:** nextbsd-pkg#25 grows to four packages. `NextBSD-displayserver-support` sits under `NextBSD-xlibs`; `-xlibs`, `-mesa`, `-xlibre`, `-gnustep-support` and `-gershwin-support` depend on it. pkg#25 isn't implemented yet (`scripts/build.sh` has no X packages), so implementing it *after* step 4 avoids any file-ownership overlap (§5).

---

## 1. Inventory

### 1.1 Proposed components: where they are today

Versions are from `sources.lock`. File lists are from the amd64 `continuous` artifacts. All files sit under `/usr/X11`.

| Component | Today | Version | Build | Sonames | Headers / .pc / data |
|---|---|---|---|---|---|
| libdrm | xlibs (`sources.lock:16`, `build-xlibs.sh:347-394`, patches `patches/libdrm/series` ×3) | 2.4.134 | meson | `libdrm.so.2`; amd64 also `libdrm_amdgpu.so.1` and `libdrm_radeon.so.1`; arm64 only `libdrm_vc4` headers and `.pc` | `xf86drm.h`, `xf86drmMode.h`, `include/libdrm/*` (28 files); `libdrm.pc`, `libdrm_amdgpu.pc`, `libdrm_radeon.pc` (arm64: `libdrm_vc4.pc`); `share/libdrm/amdgpu.ids` |
| pixman | xlibs (`sources.lock:52`, `build-xlibs.sh:761-770`) | 0.46.4 | meson | `libpixman-1.so.0` | `include/pixman-1/`; `pixman-1.pc` |
| expat | xlibs (`sources.lock:53`, `build-xlibs.sh:775-783`) | 2.9.0 | autotools | `libexpat.so.1` | `expat.h`, `expat_external.h`, `expat_config.h`; `expat.pc`; `lib/cmake/expat-2.9.0/` |
| freetype | xlibs (`sources.lock:54`, `build-xlibs.sh:789-802`) | 2.15.0 | meson | `libfreetype.so.6` (NEEDED: base `libz.so.6` and `libbz2.so.4`; no png, harfbuzz or brotli) | `include/freetype2/`; `freetype2.pc`; `share/aclocal/freetype2.m4` |
| fontconfig | xlibs (`sources.lock:55`, `build-xlibs.sh:815-839`) | 2.18.3 | meson + host gperf | `libfontconfig.so.1` | `include/fontconfig/`; `fontconfig.pc`; `bin/fc-*` (10 tools); `etc/fonts/fonts.conf` and `conf.d/`; `share/fontconfig/conf.avail/`; `share/xml/fontconfig/fonts.dtd`; `share/gettext/its/fontconfig.*` |
| gperf (host) | xlibs (`sources.lock:64`, `build-xlibs.sh:402-417`) | 3.3 | host cc | — (never shipped) | — |
| libxkbcommon | xlibs (`sources.lock:59`, `build-xlibs.sh:882-894`) | 1.13.2 | meson | `libxkbcommon.so.0` and `libxkbcommon-x11.so.0` | `include/xkbcommon/*.h` (6, including `xkbcommon-x11.h`); `xkbcommon.pc`, `xkbcommon-x11.pc` |
| xkeyboard-config | xlibre (`sources.lock:24`, `build-xlibre.sh:476-496`) | 2.48 | meson (python3, perl) | — (data) | `share/xkeyboard-config-2/` (293 files); `share/X11/xkb` → link to it; `xkeyboard-config.pc` (data-only, no `prefix=`) |
| epoll-shim | xlibre (`sources.lock:15`, `build-xlibre.sh:374-397`) | 0.0.20240608 | CMake | `libepoll-shim.so.0`, `libepoll-shim-interpose.so.0` | `include/libepoll-shim/{sys/epoll.h, sys/signalfd.h, epoll-shim/detail/*}`; `epoll-shim.pc`, `epoll-shim-interpose.pc`; `lib/cmake/epoll-shim/` |
| libudev-devd | xlibre (`sources.lock:30`, `build-xlibre.sh:536-548`) | 0.7.0 | meson | `libudev.so.0` (NEEDED: base `libdevinfo.so.7`, `libprocstat.so.1`) | `libudev.h`; `libudev.pc` (claims 243) |
| libevdev | xlibre (`sources.lock:31`, `build-xlibre.sh:556-572`) | 1.14.0 | meson (python3) | `libevdev.so.2` | `include/libevdev-1.0/libevdev/`; `libevdev.pc`; three tools; `libevdev.3` |
| mtdev | xlibre (`sources.lock:32`, `build-xlibre.sh:585-601`) | 1.1.7 | autotools | `libmtdev.so.1` | `mtdev.h`, `mtdev-mapping.h`, `mtdev-plumbing.h`; `mtdev.pc`; `mtdev-test` |
| libinput | xlibre (`sources.lock:34`, `build-xlibre.sh:619-654`) | 1.32.0 | meson | `libinput.so.10` | `libinput.h`; `libinput.pc`; `bin/libinput`, `libexec/libinput/*` (20 helpers); `share/libinput/*.quirks` (54); man1 ×25 |
| linux-input-shim | xlibre (`build-xlibre.sh:845-868`; NextBSD's own, not in `sources.lock`) | — | headers | — | `include/linux/{input,input-event-codes,uinput}.h`, each one `#include <dev/evdev/…>` |

**Paths compiled into the binaries** (checked with `strings` on the artifacts). All of them are under `/usr/X11`:
- **libxkbcommon:**
  - `/usr/X11/share/X11/xkb`
  - `/usr/X11/etc/xkb`
  - `/usr/X11/share/X11/locale` (Compose data from libX11)
- **fontconfig:**
  - `/usr/X11/etc/fonts`
  - `/usr/X11/var/cache/fontconfig`
  - `/usr/X11/share/fontconfig/conf.avail`
  - `/System/Library/Fonts` and the other domains (`build-xlibs.sh:820-824`)
- **libdrm_amdgpu:** `/usr/X11/share/libdrm/amdgpu.ids`
- **libinput:**
  - `/usr/X11/share/libinput`
  - `/usr/X11/etc/libinput/local-overrides.quirks`
  - `/usr/X11/{etc,lib}/libinput/plugins`
- **The xkb root in its other consumers:**
  - xkbcomp (`build-xlibre.sh:505,511`)
  - Xorg (`build-xlibre.sh:756,800-802`)
  - setxkbmap (`build-xlibre.sh:1213-1217`)

### 1.2 Every consumer (DT_NEEDED across all artifacts, plus build-time use)

The runtime column comes from `objdump -p` over every ELF in the five amd64 artifacts. printing-support doesn't stage xlibs (`nextbsd-printing-support/.github/workflows/build.yml:59-77`) and links none of these.

| Library | Runtime consumers (repo: object) | Build-time-only consumers |
|---|---|---|
| `libdrm.so.2` | xlibs: `libdrm_amdgpu`, `libdrm_radeon`. mesa: `libGLX_mesa`, `libEGL_mesa`, `libgbm`, `libgallium-26.2.5`, `gbm/dri_gbm.so`. xlibre: `Xorg`, `libglamoregl.so`, `modesetting_drv.so` | Mesa's meson; the server's `-Ddrm=true` (`build-xlibre.sh:746`) |
| `libdrm_amdgpu.so.1` | mesa: `libgallium` (amd64, `build-mesa.sh:514`) | — |
| `libdrm_radeon.so.1` | **none** (r600 in Mesa 26.2 doesn't link it, and the ati DDX isn't built) | — |
| `libpixman-1.so.0` | xlibre: `Xorg`, `libglamoregl.so`, `libexa.so`, `libwfb.so`, `modesetting_drv.so`. gnustep-support: `libcairo.so.2` | cairo's check `build-gnustep-support.sh:621` |
| `libexpat.so.1` | xlibs: `libfontconfig`. mesa: `libGLX_mesa`, `libEGL_mesa`, `libgallium`, `dri_gbm.so` (driconf, `build-mesa.sh:471,516`) | — |
| `libfreetype.so.6` | xlibs: `libfontconfig`, `libXft`, `libXfont2`, `fc-validate`. gnustep-support: `libcairo`, `libcairo-script-interpreter` | — |
| `libfontconfig.so.1` | xlibs: `libXft`, all ten `fc-*`. gnustep-support: `libcairo`, `libcairo-script-interpreter` | — |
| `libxkbcommon.so.0` | xlibs: `libxkbcommon-x11`. gershwin-support: `libxdo.so.4` (`build-gershwin-support.sh:635,658`) | xdotool's `pkgconf --exists … xkbcommon` (`:637`) |
| `libxkbcommon-x11.so.0` | **none today** | — |
| xkeyboard-config (data) | Runtime: libxkbcommon, xkbcomp, Xorg, setxkbmap through `/usr/X11/share/X11/xkb` | xlibre's check of `xkeyboard-config.pc` `xkb_base` (`build-xlibre.sh:493`) |
| `libepoll-shim.so.0` | xlibre: `libinput.so.10`, `libinput-record`, `libepoll-shim-interpose`. **Xorg doesn't link it**: its NEEDED list has no epoll-shim, and patch 0004 makes `os/ospoll.c` use `poll()` (`nextbsd-xlibre/README.md:218`) | The XLibre server's meson requires `epoll-shim.pc` on FreeBSD (`build-xlibre.sh:359-360`, `README.md:134`) |
| `libudev.so.0` | xlibre: `Xorg` (udev config backend and `udev_kms`, `build-xlibre.sh:748`), `modesetting_drv.so`, `evdev_drv.so`, `libinput.so.10`, `bin/libinput` and the helpers | — |
| `libevdev.so.2` | xlibre: `libinput.so.10`, `evdev_drv.so`, `synaptics_drv.so`, the libevdev tools, `bin/libinput` and the helpers | — |
| `libmtdev.so.1` | xlibre: `libinput.so.10`, `evdev_drv.so`, `mtdev-test` | — |
| `libinput.so.10` | xlibre: `libinput_drv.so` (`build-xlibre.sh:925`), `bin/libinput` and the helpers | — |
| linux-input-shim (headers) | — | xf86-input-evdev, -libinput, -synaptics and -joystick (`build-xlibre.sh:836-844`); anything later built against `libevdev.h` or `mtdev.h` |

**The WindowServer plan needs from the same set:**
- `-ldrm -linput -lxkbcommon -ludev` (plan, libs-back `GNUmakefile.preamble`);
- GBM, EGL, GLES/GL and GLU (nextbsd-mesa);
- cairo (nextbsd-gnustep-support);
- for libs-opal: freetype, fontconfig, libpng, libjpeg, libtiff and **lcms2**.

lcms2 is in nextbsd-gershwin-support today (`nextbsd-gershwin-support/sources.lock:13`). That's out of scope here, but libs-opal will need it in nextbsd-gnustep-support (or in the shared repo) once WindowServer is built.

### 1.3 X-independence check (why the 14 can go *below* xlibs)

These are the NEEDED lists of every moved library (amd64 artifact). Only base libraries and each other appear:

```
libdrm.so.2        libc
libdrm_amdgpu/radeon libdrm, libthr, libc
libpixman-1.so.0   libm, libthr, libc
libexpat.so.1      libm, libc
libfreetype.so.6   libz.so.6, libbz2.so.4, libc        (base)
libfontconfig.so.1 libfreetype, libexpat, libthr, libc
libxkbcommon.so.0  libc
libepoll-shim.so.0 libthr, libc
libudev.so.0       libdevinfo.so.7, libprocstat.so.1, libthr, libc   (base)
libevdev.so.2      libc
libmtdev.so.1      libc
libinput.so.10     libmtdev, libudev, libevdev, libepoll-shim, libm, libc
```

The only X-linked library in the proposed set is **`libxkbcommon-x11.so.0`** (NEEDED `libxcb.so.1` and `libxcb-xkb.so.1`).

There's also one **runtime data link back to xlibs**. libxkbcommon's Compose tables are read from `/usr/X11/share/X11/locale`, which libX11 installs (189 files in the xlibs artifact; `build-xlibs.sh:888`). That's no build dependency. In practice every image with a display server has xlibs anyway, because Mesa's `libgallium`/`libEGL_mesa` link libxcb.

### 1.4 Validating the proposed list

| Question | Finding | Recommendation |
|---|---|---|
| Does libxkbcommon-x11 stay in xlibs? | Yes, it must: it needs libxcb, which is in xlibs, and displayserver-support builds before xlibs. Today it has no consumer. Upstream builds libxkbcommon-x11 from the same tree and compiles some of libxkbcommon's internal sources into it, so the two must be the **same version**. | displayserver-support builds libxkbcommon with `-Denable-x11=false` (and keeps `-Denable-wayland=false -Denable-xkbregistry=false -Denable-tools=false`). xlibs keeps a `libxkbcommon-x11` component that uses the same tarball with `-Denable-x11=true`. Before staging, it deletes the core files (`libxkbcommon.so*`, `xkbcommon.pc`, the five non-x11 headers) from `$COMP_ROOT`, so the overwrite check passes. It also fails if `pkgconf --modversion xkbcommon` from the sysroot differs from its own pin. **Alternative:** drop libxkbcommon-x11 until something needs it. I don't recommend that: it removes a published X library ("nothing may degrade X") |
| Does fontconfig's config or cache path need to change? | No, if the prefix stays `/usr/X11`: `/usr/X11/etc/fonts`, `/usr/X11/var/cache/fontconfig` (`nextbsd-xlibs/README.md:158-171`). Gershwin points `FONTCONFIG_FILE` at `/System/Library/Preferences/fonts.conf` (`README.md:170-171`), and WindowServer can do the same | No change. Moving to `/usr` would put `fonts.conf` in `/etc/fonts`, a package-owned `/etc` file, which contradicts the pkg#25 ownership rule ("ship only `/usr/X11` content: no `/etc` files", maintainer comment on pkg#25) |
| The gperf host tool? | Only fontconfig uses it. xlibs' comment mentions xcb-util-cursor only "should its pre-generated table ever be rebuilt" (`build-xlibs.sh:399-401`) | **Move gperf** (sources.lock line, `host_gperf()`, NOTICE row) with fontconfig, and delete it from xlibs. It still belongs in the toolchain image eventually (`nextbsd-xlibs/README.md:180`) |
| freetype's zlib/png dependencies? | zlib and bzip2 come from base (`libz.so.6`, `libbz2.so.4`; base has `zlib.pc` and `bzip2.pc` in `/usr/libdata/pkgconfig`). libpng is off (`build-xlibs.sh:786-788,793`), because libpng lives in gnustep-support, which builds later | Keep it as is. If WindowServer/Opal later wants colour bitmap glyphs (emoji), libpng would have to move *down* into displayserver-support (and out of gnustep-support). Not needed now |
| harfbuzz or brotli? | Off (`build-xlibs.sh:793-794`); nothing in the plan needs them | Keep off |
| epoll-shim? | Its only runtime consumer is libinput (Xorg doesn't link it, §1.2), but XLibre's meson needs its `.pc` at build time | Move it with libinput |
| linux-input-shim? | `libevdev.h` and `mtdev.h` include `<linux/input.h>`, so the shim must ship wherever those headers ship. xlibre builds it after the server (`build-xlibre.sh:845`) only because its compile check includes the libevdev and mtdev headers | Move it, and build it **before** mtdev. That also removes mtdev's private build-only shim (`build-xlibre.sh:589-594`). Run the compile check after libinput |
| libudev (later the IOKit one, nextbsd-xlibre#8) | Today libudev-devd provides `libudev.so.0`. xlibre#8 says "keep the soname or rebuild consumers in the same change". Consumers span both repos (libinput in displayserver-support; Xorg, modesetting and evdev in xlibre) | Move libudev-devd. **Transfer xlibre#8 to displayserver-support.** Pin the IOKit library to **`libudev.so.0`**, so swapping it needs no rebuild of xlibre (and pkg#26's provides list keeps one name). The IOKit library links libIOKit, so displayserver-support's sysroot will then also stage nextbsd-userland's `continuous` |
| Anything missing? | 1. **gperf** (above). 2. **libxkbcommon's build tools: bison** (already in the toolchain image, since xlibs builds it today). 3. **cross/cmake** files (epoll-shim is CMake; copy `nextbsd-xlibre/cross/cmake/`). 4. xlibre's **data-only `.pc` handling** in `stage()` (`build-xlibre.sh:313-317`), which xkeyboard-config needs; xlibs' `stage()` would reject its `.pc` (`build-xlibs.sh:268`). 5. xlibre's `no_build_rpath` and `not_needed` helpers | Copy them in the scaffold |
| Anything that should NOT move? | **libepoxy:** it needs Mesa's EGL/GL headers and Xlib (`build-xlibre.sh:423-452`), and its only consumer is glamor. **libxcvt** and **libpciaccess:** only the X server uses them. **xkbcomp:** it links libX11 and libxkbfile. **libXft, libXfont2, libfontenc:** they need freetype/fontconfig, but they're X libraries. **cairo:** built with xlib/xcb, so it can't go below xlibs | Keep each where it is |
| Wayland | Already off everywhere: libxkbcommon has `-Denable-wayland=false` (`build-xlibs.sh:886`); libinput has `-Ddebug-gui=false` (`build-xlibre.sh:624`; debug-gui is the GTK/Wayland piece); Mesa has `-Dplatforms=x11` (`build-mesa.sh:464`) with `not_needed … libwayland` (`:509-510`); the server has no Xwayland (`build-xlibre.sh:702,778`) | Carry the options over unchanged, and add `not_needed … 'libwayland'` checks on `libinput.so.10` and `libxkbcommon.so.0` in the new script. WindowServer uses EGL on **GBM**: `libEGL_mesa.so.0` already NEEDs `libgbm.so.1`, so the GBM platform is built in without any Wayland platform. Mesa's `-Dplatforms` stays `x11` only |

---

## 2. Install prefix: `/usr/X11` (recommended) vs `/usr`

### 2.1 Facts

**Base collisions.** I renamed every xlibs and xlibre artifact path from `usr/X11/` to `usr/` (and `.pc` files to `usr/libdata/pkgconfig/`) and compared the result with the compat `continuous` base list (27,508 paths). **There are no file collisions either way.** For each component:
- **expat:** base has only the private `lib/libbsdxml.so.4`, with `usr/include/bsdxml.h` and `bsdxml_external.h`. No `libexpat` and no `expat.h`.
- **zstd:** base's copy is private (`usr/include/private/zstd/zstd.h`); not relevant here.
- **libdrm, freetype, fontconfig, pixman, xkbcommon, libinput, libevdev, mtdev, epoll-shim, libudev:** none in base. Base has no `usr/include/linux/` either.
- **evdev:** base has `usr/include/dev/evdev/{input,input-event-codes}.h`, which the shim includes.
- **zlib and bzip2:** in base (`zlib.pc` and `bzip2.pc` in `usr/libdata/pkgconfig`).
- **`/usr/X11`:** no base path under it today (0 matches).

**Library search.**
- rtld's compiled-in path is now `/lib:/usr/lib:/usr/lib/system:/System/Library/Libraries:/usr/X11/lib:/usr/local/lib` (`nextbsd-freebsd-compat/.github/workflows/build.yml:65-69`, #61).
- `/etc/ld-elf.so.conf` lists `/usr/X11/lib` before `/usr/local/lib` (`nextbsd-overlays/rootfs/private/etc/ld-elf.so.conf:7-12`).
- So **both prefixes win over `/usr/local`**, and neither needs a change.

**pkgconf.**
- The on-device pkgconf searches `/usr/libdata/pkgconfig:/usr/X11/lib/pkgconfig:/usr/X11/share/pkgconfig:/usr/local/...` (`nextbsd-toolchain/ondevice/build-tools.sh:134-145`).
- The CI scripts search `$SYSROOT/usr/X11/lib/pkgconfig:$SYSROOT/usr/libdata/pkgconfig` (`build-mesa.sh:296`, `build-xlibre.sh:346`, `build-gnustep-support.sh:90`, `build-gershwin-support.sh:91`).
- **Both prefixes resolve.**
- Under `/usr`, a `.pc` file must go in `/usr/libdata/pkgconfig` (Source-Repo-Conventions:37).

**Compiled-in paths.**
- **Keeping `/usr/X11` changes none of them.**
- **Under `/usr`, every consumer must be rebuilt in lockstep:**
  - the xkb root, in libxkbcommon, xkbcomp, Xorg and setxkbmap;
  - fontconfig's config and cache;
  - libinput's quirks;
  - `amdgpu.ids`.
- Until that rebuild lands, xkbcomp and Xorg would look for `/usr/X11/share/X11/xkb` and find nothing, so X keyboards would break.
- The xkb root would also span two repos: xkbcomp, Xorg and setxkbmap are in xlibre.

**FreeBSD packages (pkg#26).**
- FreeBSD's `libdrm`, `pixman`, `expat`, `freetype2`, `fontconfig`, `libxkbcommon`, `xkeyboard-config`, `libinput`, `libevdev`, `mtdev`, `epoll-shim`, `libudev-devd` and `evdev-proto` all install under `/usr/local`, so there are no file conflicts with either prefix.
- The duplicate-stack problem is solved by pkg#26's `provides`, not by the prefix.
- The `provides` list for these sonames moves from `NextBSD-xlibs`/`-xlibre` to `NextBSD-displayserver-support` (§5).

### 2.2 Recommendation: keep `/usr/X11`

Reasons:
1. **It moves the build, not the files.** Sonames, `.pc` directory, headers and every compiled-in path stay byte-for-byte where XLibre, Mesa, cairo and xdotool expect them. X can't regress, and the migration needs no lockstep rebuild across repos (§4 depends on that).
2. **E23 D4 and the NetBSD lesson:** "`/usr/X11` is chosen once and doesn't move" (E23 wiki :131-132, NetBSD PR 54964). The move doesn't need this exception.
3. **Apple precedent:** Mac OS X's `/usr/X11`, and XQuartz's `/opt/X11` today, carry freetype, fontconfig, expat, pixman and libpng as the X world's support libraries, beside a native window server. That matches NextBSD's plan of XLibre as an XQuartz-style compatibility layer.
4. **It keeps Linux-isms out of `/usr/include`.** Under `/usr`, `/usr/include/linux/input.h` and `/usr/include/libudev.h` would be on every compile's default path. Many configure/meson checks treat `<linux/input.h>` or `libudev` as "this is Linux" or "udev exists" (FreeBSD itself keeps evdev-proto in `/usr/local`). Under `/usr/X11` they're seen only by builds that add `-I/usr/X11/include` or ask pkgconf.
5. **Config ownership stays simple.** fontconfig's `etc/fonts` and libinput's `etc/libinput` stay inside the prefix, as agreed on pkg#25 (no package-owned `/etc` files).

**The cost is cosmetic:** the WindowServer will link libraries from `/usr/X11/lib`. If the maintainer wants a neutral prefix anyway, now is the only cheap time (before pkg#25 ships packages). It would mean a coordinated rebuild of displayserver-support, xlibs (Compose path unchanged), xlibre (xkbcomp, Xorg, setxkbmap) and gnustep-support. I don't recommend it.

---

## 3. CI dependency chain after the move

```
nextbsd-freebsd-compat (continuous base)
  └─(+ nextbsd-userland, only once the IOKit libudev / xlibre#8 lands)
     nextbsd-displayserver-support   libdrm pixman expat freetype fontconfig libxkbcommon
        │                            xkeyboard-config epoll-shim libudev linux-input-shim
        │                            libevdev mtdev libinput   (+ host gperf)
     nextbsd-xlibs                   X client libs, libXft/libXfont2/libfontenc, libxkbfile,
        │                            libxkbcommon-x11 (split)
     nextbsd-mesa                    libglvnd, Mesa (GBM/EGL/GLX), libGLU
        │
     nextbsd-xlibre                  libepoxy, libxcvt, xkbcomp, libpciaccess, server, drivers, tools

  nextbsd-gnustep-support   ← compat + displayserver-support + xlibs      (cairo)
  nextbsd-gershwin-support  ← compat + displayserver-support + xlibs      (xdotool)
  nextbsd-printing-support  ← compat + userland + gnustep-support         (unchanged)
  (WindowServer, built by Gershwin on the machine, E24 D10)
                            ← displayserver-support + mesa (+ xlibs at run time) + gnustep-support (+ lcms2)
```

**Sysroot staging per repo** (the "Stage sysroot" step; current line ranges given):

| Repo | Today | After | Script changes |
|---|---|---|---|
| displayserver-support | — | compat (later compat + userland) | New. `base_list` marker: its first component's file (e.g. `usr/X11/lib/pkgconfig/libdrm.pc` absent → list the sysroot) |
| xlibs | compat (`.github/workflows/build.yml:51-60`) | compat → **displayserver-support** | **`base_list` marker must change** (§4.1). Drop the moved components and `host_gperf`; add `libxkbcommon-x11`; add a precondition that `freetype2.pc`, `xkbcommon.pc` and `libdrm.pc` are in the sysroot |
| mesa | compat → xlibs (`:73-87`) | compat → **displayserver-support** → xlibs | None needed. `base_list` keys on `x11.pc` and `libglvnd.pc` (`build-mesa.sh:235-241`), and libdrm and expat still resolve from `/usr/X11/lib/pkgconfig`. Comments only (`build-mesa.sh:29`, `sources.lock:10-13`, workflow comment `:66-72`) |
| xlibre | compat → xlibs → mesa (`:68-86`) | compat → **displayserver-support** → xlibs → mesa | **`base_list` marker must change** (§4.1). Drop the 7 moved components; the drivers find `include/linux/` and libevdev/mtdev/libudev/libinput in the sysroot; Xorg's meson finds `epoll-shim.pc` and `xkeyboard-config.pc` there |
| gnustep-support | compat → xlibs (`:57-71`) | compat → **displayserver-support** → xlibs | None needed. `base_list` keys on `gif_lib.h` (`build-gnustep-support.sh:297-303`), and cairo's precondition `x11.pc && pixman-1.pc` (`:621`) still holds. Comments only (`:29-30,593-595`) |
| gershwin-support | compat → xlibs (`:58-72`) | compat → **displayserver-support** → xlibs | None needed. The overwrite check is the per-repo `OWNED` list (`build-gershwin-support.sh:345-351`), not a marker. The xdotool comment (`:617`) changes |
| printing-support | compat → userland → gnustep-support (`:59-77`) | unchanged | — |

Extraction order matters only during the overlap (§4): the later tarball overwrites the earlier one. Put displayserver-support **before** xlibs.

---

## 4. Migration sequence (main never broken, no `repository_dispatch`)

Rule recap:
- Each PR's CI pulls the latest `continuous` of its upstreams.
- A merge to `main` publishes that repo's `continuous` and nothing else (Source-Repo-Conventions:40-43; no dispatch).

So a downstream change is safe only once the upstream artifact it needs is already published. And no repo may *drop* files a downstream needs until every downstream already gets them from somewhere else.

### 4.1 The two `base_list` traps (both fail CI immediately)

**xlibs.** `base_list` lists the base only if `$SYSROOT/usr/X11` **doesn't exist**. Otherwise it requires a cached list, and CI never has one (`build-xlibs.sh:232-240`). Staging displayserver-support creates `/usr/X11`, so xlibs fails with "`/usr/X11` already exists but … is missing".
- **Fix:** key on an xlibs-owned file, e.g. `[ ! -e "$SYSROOT$X_PREFIX/lib/pkgconfig/xproto.pc" ]`. xorgproto is the first component, and it installs `xproto.pc` (`build-xlibs.sh:312`).
- The clash message should say "the NextBSD base or nextbsd-displayserver-support".

**xlibre.** The marker is epoll-shim's header (`build-xlibre.sh:278`). Once displayserver-support provides that header, xlibre thinks its own files are already present and fails.
- **Fix:** key on the first xlibre-owned component after the move, `include/epoxy/gl.h` from libepoxy (khronos-headers is sysroot-only and skipped when Mesa is staged, `:409-412`).
- Also add a precondition that displayserver-support is staged (e.g. `libinput.pc`).

### 4.2 Steps

| # | Repo / PR | Change | Why main stays green |
|---|---|---|---|
| **1** | **displayserver-support** scaffold and components | See the component list below this table. Merge publishes `nextbsd-displayserver-support-<arch>.tar.gz` | Nobody consumes it yet |
| **2a** | **mesa** | Workflow: download and extract displayserver-support **between** compat and xlibs. Comments | The artifact exists (step 1). xlibs still ships the same pins; extracting it afterwards overwrites the duplicates with identical-version files. mesa's own clash check covers only mesa's components |
| **2b** | **gnustep-support** | Same workflow change; comments | Same |
| **2c** | **gershwin-support** | Same workflow change; comments | Same; the `OWNED` check ignores pre-existing sysroot files that aren't its own |
| **3** | **xlibre**, *one PR* | Stage displayserver-support (before xlibs); remove epoll-shim, xkeyboard-config, libudev-devd, libevdev, mtdev, libinput and linux-input-shim (build functions, `COMPONENTS`, `sources.lock`, README and NOTICE rows); new `base_list` marker (§4.1) | It must be one PR: if xlibre staged displayserver-support *and* still built epoll-shim etc., its own stage would refuse to overwrite (`build-xlibre.sh:331-332`). The server and drivers resolve everything from the sysroot. **The xlibre artifact loses those files**, but no repo stages the xlibre artifact, so nothing downstream breaks |
| **4** | **xlibs**, last | Stage displayserver-support; remove libdrm (with `patches/libdrm/`), pixman, expat, freetype, fontconfig, gperf and core libxkbcommon; add the `libxkbcommon-x11` split component with the version check; new `base_list` marker (§4.1) | Every downstream (mesa, xlibre, gnustep-support, gershwin-support) already stages displayserver-support, so it no longer needs those files from xlibs. **Prerequisite: steps 2a–2c and 3 are merged** |
| **5** | (maintainer, by hand, optional) | A manual full-chain run (displayserver-support → xlibs → mesa → xlibre → gnustep-support → gershwin-support) so every `continuous` is rebuilt against the final layout | Rebuild-chain policy: manual only. Not required for correctness, since each repo's last publish already matches |
| **6** | **nextbsd-pkg#25** | Implement with four packages (§5) | Done after step 4, so no two packages own the same path (`scripts/check-ownership.sh`) |
| **7** | Docs | Covered in "Docs to update" at the end of §5 | — |

**Step 1, the displayserver-support scaffold and components:**
- **Layout:** follow Source-Repo-Conventions:
  - `build-displayserver-support.sh`, with helpers from xlibs plus xlibre's data-only `.pc` handling, `no_build_rpath` and `not_needed`;
  - `cross/{meson,autotools,cmake}`;
  - `patches/libdrm/` (the same three patches);
  - NOTICE rows moved over.
- **`sources.lock`:** the same pins as today: libdrm 2.4.134, pixman 0.46.4, expat 2.9.0, freetype 2.15.0, fontconfig 2.18.3, libxkbcommon 1.13.2, xkeyboard-config 2.48, epoll-shim 0.0.20240608, libudev-devd 0.7.0, libevdev 1.14.0, mtdev 1.1.7, libinput 1.32.0, and gperf 3.3 (host).
- **Build options:** identical to today's, except libxkbcommon gets `-Denable-x11=false`.
- **Component order:**

  ```
  libdrm pixman expat freetype fontconfig xkeyboard-config libxkbcommon
  epoll-shim libudev-devd linux-input-shim libevdev mtdev libinput
  ```

  The shim's compile check runs after mtdev and libevdev.
- **Wayland checks:** `not_needed libwayland`.
- **Workflow:** the xlibs workflow with compat only.

**Overwrite-check implications in detail:**
- **During the overlap** (after step 1, before step 4), the same paths come from two artifacts in mesa's, gnustep-support's and gershwin-support's sysroots. That's fine:
  - `tar -x` overwrites silently;
  - each repo's `BASE_LIST`/`OWNED` is taken *after* staging, so the union counts as "base";
  - the downstream repos don't build any of the duplicated components.
- **Keep the pins identical in both repos until step 4.** Then neither extraction order changes behaviour.
- **xlibs and xlibre are the only repos whose own components overlap the new artifact.** So they must drop their copies in the **same** PR that starts staging displayserver-support (steps 3 and 4).
- **libxkbcommon-x11 in xlibs:** delete the core files from `$COMP_ROOT` before `stage`. Otherwise `comm -12` against the base list (`build-xlibs.sh:274-275`) refuses `libxkbcommon.so.0`.
- **Later IOKit libudev (xlibre#8, transferred):**
  - The library replaces libudev-devd inside displayserver-support.
  - With the soname kept at `libudev.so.0`, xlibre needs no rebuild.
  - displayserver-support's workflow adds nextbsd-userland's `continuous` (libIOKit) to its sysroot, before its own components.

---

## 5. Packaging (nextbsd-pkg#25)

pkg#25 today lists `NextBSD-xlibs`, `NextBSD-mesa` and `NextBSD-xlibre`. `scripts/build.sh` has no X packages yet; only compat, kernel, kexts, userland and contrib (`scripts/build.sh:59-137`). The dependency helpers are `dep`/`dep2` (one or two dependencies, `:48-49`), so a generic N-dependency helper is needed.

**New package `NextBSD-displayserver-support`** (per arch, from `nextbsd-displayserver-support-<arch>.tar.gz`):
- **Contents:** everything under `/usr/X11` listed in §1.1 for the 14 components (except gperf, which never ships).
- **Licences:** all permissive (MIT/X11, BSD-2, FTL). The only GPL item, gperf, is build-host only.

**Dependency order:**

```
NextBSD-freebsd-compat            (libz, libbz2, libdevinfo, libprocstat, libthr)
  └ NextBSD-displayserver-support (+ NextBSD-userland once the IOKit libudev links libIOKit)
      └ NextBSD-xlibs             deps: displayserver-support   (libfontconfig/libfreetype for libXft, libXfont2; libxkbcommon for -x11)
          └ NextBSD-mesa          deps: xlibs, displayserver-support   (libdrm, libexpat; libX11/xcb)
              └ NextBSD-xlibre    deps: mesa, xlibs, displayserver-support   (libinput, libudev, libevdev, mtdev, pixman, libdrm, xkb data)
NextBSD-gnustep-support           deps: + displayserver-support, xlibs   (cairo: pixman, freetype, fontconfig; X)
NextBSD-gershwin-support          deps: + displayserver-support, xlibs   (libxdo: libxkbcommon; X)
```

Notes for pkg#25 and pkg#26:
- **Ownership check.** Add the X packages' stage dirs to `scripts/check-ownership.sh`'s `comps`. Run nextbsd-pkg only after migration step 4, so `/usr/X11/lib/libdrm.so.2` etc. have one owner.
- **Shared directories.** `/usr/X11/share/X11/` holds displayserver-support's `xkb` link, xlibs' `locale/` and xlibre's `xorg.conf.d/`. That's a shared directory, not a shared file, so it's fine.
- **pkg#26 `provides`.** The shared-library provides for the moved sonames belong to `NextBSD-displayserver-support`: `libdrm.so.2`, `libdrm_amdgpu.so.1`, `libdrm_radeon.so.1`, `libpixman-1.so.0`, `libexpat.so.1`, `libfreetype.so.6`, `libfontconfig.so.1`, `libxkbcommon.so.0`, `libinput.so.10`, `libevdev.so.2`, `libmtdev.so.1`, `libepoll-shim.so.0`, `libepoll-shim-interpose.so.0` and `libudev.so.0`. `libxkbcommon-x11.so.0` stays with `NextBSD-xlibs`.
- **D13 / nextbsd#571.** `NextBSD-displayserver-support` goes into `NextBSD-everything` exactly when the X packages do. It's a prerequisite of both servers.
- **E24's Gershwin target list** (E24 wiki :190-199) gains a `NextBSD-displayserver-support` line above `NextBSD-xlibs`. The comment on `NextBSD-xlibs` there ("libdrm, … pixman, freetype, fontconfig, expat") moves to it.

**Docs to update** (not part of this audit):
- **E23** (wiki :48-56): the repo diagram and the P1/P3 lists (:195-221).
- **E24** (wiki :80, :157, :192): the xlibs row, Q5 and `nextbsd.txt`.
- **Source-Repo-Conventions** (wiki :3, :33): the repo list and the inputs.
- **READMEs:** the xlibs component table (`README.md:116-150`) and the xlibre component table (`README.md:134-152`).
- **pkg#25 body:** add the new package.
- **xlibre#8:** transfer it.

---

## 6. Open points for the maintainer

1. **libxkbcommon-x11:** keep it as a version-locked split component in xlibs (recommended), or drop it until something uses it?
2. **Prefix:** confirm `/usr/X11` (recommended), or take a one-time neutral-prefix change now, with the coordinated rebuild of §2.2.
3. **lcms2 placement for libs-opal:** move it from gershwin-support to gnustep-support (or here) when WindowServer work starts.
4. **libdrm_radeon:** nothing links it today. Keep it (as now) for FreeBSD programs and pkg#26, or turn it off?
