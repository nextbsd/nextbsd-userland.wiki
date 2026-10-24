# E25 Audit 2: X-optional builds for a GNUstep WindowServer

Date: 2026-10-24. This is a research audit only. No PRs, tickets, wiki pushes or workflow runs were made.

**Question.** Can today's nextbsd-mesa, nextbsd-gnustep-support (cairo), nextbsd-xlibs and nextbsd-xlibre
builds serve both of these from one set of binaries?
1. XLibre (glamor, GLX, DRI3), which stays permanently.
2. The planned GNUstep WindowServer ([plan](https://pkgdemon.github.io/WindowServer-Plan.html?v=20260514)):
   KMS/DRM, EGL on GBM, GL for libs-quartzcore's CARenderer, cairo through libs-opal or libs-back, libinput and
   libxkbcommon. Client apps use shared memory and Distributed Objects (DO).

If so, what has to change? A later section covers how X apps would run once the WindowServer is the primary
display server. Wayland is excluded throughout: no Mesa Wayland platform, no libwayland, no Xwayland.

**Sources read** (versions as of 2026-10-24):
- nextbsd-mesa `c65fcf7`, and its green CI run
  [40131553607](https://github.com/nextbsd/nextbsd-mesa/actions/runs/40131553607) (the log was read)
- nextbsd-gnustep-support `e5fd4a7`, nextbsd-xlibs `d461ddd`, nextbsd-xlibre `7682a23`
- the Mesa 26.2.5, libglvnd 1.7.0, cairo 1.18.6, libX11 1.8.14, libxcb 1.17.0 and xlibre-xserver 25.2.2 tarballs
  (checksums match `sources.lock`)
- libepoxy 1.5.10 `dispatch_common.c`
- gnustep/libs-opal `c4502a1`, libs-quartzcore `25f73e6`, libs-back `d378734`
- nextbsd-kernel and nextbsd-userland (main)
- freebsd/drm-kmod `drm_sysfs.c`
- the E23 and E24 wiki pages

---

## Summary

| # | Topic | Verdict | Change needed | Effort |
|---|---|---|---|---|
| 1 | Mesa | **Already ready.** The GBM (`drm`) and `surfaceless` EGL platforms are built today. `EGL_KHR/MESA_platform_gbm` are exposed, and GLES2 is built. The X client libraries are loaded by any EGL+GBM process, but no X connection or server is needed. | No build-option change. Optionally add CI asserts for the GBM platform. | 0.5 day |
| 2 | cairo | **Keep the one `libcairo.so.2` with X backends.** cairo 1.18 can't split backends into separate libraries. Two cairos with the same soname would conflict. libX11/libxcb get mapped but are never used. | None now. Later, possibly drop the X backends once nothing GNUstep uses X. | 0 |
| 3 | epoxy, xkbcommon, freetype, fontconfig | No harmful X linkage, but two catches. **Packaging:** libinput, libudev-devd, libevdev, mtdev, epoll-shim, xkeyboard-config data and libepoxy ship in **NextBSD-xlibre**, so the WindowServer would depend on the X server package. **epoxy:** it dlopens `libGL.so.1` first, which pulls in libGLX and libX11; the WindowServer shouldn't use it. | Move the input stack and xkb data out of nextbsd-xlibre into a shared repo (e.g. the new empty `nextbsd-displayserver-support`, or nextbsd-xlibs). | 2–3 days |
| 4 | GNUstep | Some of what the plan assumes isn't there yet. libs-back has **no** `drm` server. `--enable-graphics=opal` is X11-only today. libs-opal links `-lX11 -lXrender` and always builds `opal-x11.m`. CARenderer needs **desktop GL** (fixed-function, `glBegin`, GLU), not GLES, plus an `NSOpenGLContext`. Our Mesa and GLU builds do provide what it needs: desktop GL on EGL/GBM, libOpenGL, libGLU. | Start with `graphics=cairo` + an image/shm surface. Write an EGL `NSOpenGLContext`. Guard opal-x11. Move lcms2 to where opal is built. | See §4 |
| 5 | Plan vs NextBSD | 14 mismatches (D-Bus, eudev, libseat check, hard-coded card0, display hotplug through udev, VT/keyboard handling, who launches whom, GLES vs GL, opal vs cairo, …). | See §5 | — |
| 6 | X apps under the WindowServer | **Recommended:** (b) XLibre on its own VT now. Then (c) launchd socket activation of `DISPLAY`. Then (a) a rootless XLibre DDX that is a WindowServer client, XQuartz-style: software first, glamor and dma-buf later. No Wayland anywhere. | See §6 | (b) 3–5 d, (c) 2–4 d, (a) 6–10 wk + 4–8 wk GPU |

**Bottom line.** The X-optional requirement is already met at the **build** level: no Mesa or cairo rebuild is
needed, and XLibre isn't touched. The real work is elsewhere:
- **packaging:** separate the input/xkb stack from the X server package;
- **GNUstep code:** a libs-back drm server, an EGL GL context, opal fixes;
- **NextBSD integration:** IOKit for input and display hotplug, vt(4), launchd.

---

## 1. Mesa

### 1.1 What is built today
`build-mesa.sh:463-473` passes `-Dplatforms=x11 -Dglx=dri -Degl=enabled -Dgbm=enabled -Dglvnd=enabled
-Dopengl=true -Dgles1=disabled -Dgles2=enabled`.

**`drm` isn't a valid `-Dplatforms` value in 26.2.** The option's choices are
`auto, x11, wayland, haiku, android, windows, macos` (`mesa-26.2.5/meson.options:11-19`). The GBM EGL platform is
added automatically:

```meson
# mesa-26.2.5/meson.build:570-575
if with_egl
  _platforms += 'surfaceless'
  if with_gbm and not with_platform_android
    _platforms += 'drm'
```

The CI log confirms it. The meson summary for the arm64 Mesa configure prints `EGL … Platforms : x11
surfaceless drm xcb` (run 40131553607, "Build Mesa into /stage", log line ~920). The compile steps build
`drivers_dri2_platform_drm.c`, `platform_surfaceless.c`, `platform_device.c`, `platform_x11.c` and
`platform_x11_dri3.c` into `libEGL_mesa.so.0`.

**So `-Dplatforms=x11,drm` isn't needed, and isn't accepted.** The build already has everything the WindowServer
needs.

| Need | Status | Evidence |
|---|---|---|
| `EGL_KHR_platform_gbm`, `EGL_MESA_platform_gbm` | Exposed (client extensions under `HAVE_DRM_PLATFORM`) | `mesa-26.2.5/src/egl/main/eglglobals.c:92-94` |
| `EGL_MESA_platform_surfaceless`, `EGL_EXT_platform_device` | Exposed (for headless or offscreen use) | `eglglobals.c:78,96` |
| libgbm + `dri_gbm.so` backend | Built and asserted | `build-mesa.sh:483,507,511` (`lib_needs libgbm.so.1 libdrm.so.2`) |
| GLES2 | **Built.** libglvnd: `-Dgles1=true -Dgles2=true` (`build-mesa.sh:335`). `libGLESv2.so.2` is asserted (`:342-343`) and `glesv2.pc` is checked (`:352`). Mesa: `-Dgles2=enabled` | CI: `pkgconf ok: glesv2 3.2` |
| GLES1 | glvnd's `libGLESv1_CM.so.1` ships, but Mesa is built with `-Dgles1=disabled`, so no vendor implements it | `build-mesa.sh:467`. Only matters for libs-quartzcore's commented-out GLES test line (`Tests/GNUmakefile:49`) |
| Desktop GL on EGL | `-Dopengl=true`; glvnd's `libOpenGL.so.0` (GL without GLX) is shipped | `build-mesa.sh:342,350` |
| `EGL_DEFAULT_DISPLAY` native platform | `egl-native-platform=auto` resolves to the first "undetectable" platform, which is **x11** (`meson.build:590-595`). **Keep it**: X programs calling `eglGetDisplay(EGL_DEFAULT_DISPLAY)` rely on it. | — |

### 1.2 Do the libraries link X? (DT_NEEDED vs dlopen)

| Library | X linkage | Evidence |
|---|---|---|
| glvnd `libEGL.so.1` | **No X DT_NEEDED.** It uses Xlib headers only (`dep_x11_headers`, a `partial_dependency`). To guess the platform, it checks whether libX11 is *already loaded* (`dlopen("libX11.so.6", RTLD_NOLOAD)`) and recognises GBM by `dladdr` on `gbm_create_device`. | `libglvnd-1.7.0/meson.build:95-99`, `src/EGL/meson.build:28,63`, `src/EGL/libegl.c:161-189` |
| glvnd `libOpenGL.so.0`, `libGLESv2.so.2`, `libGLdispatch.so.0` | No X | `src/OpenGL/meson.build:34` |
| glvnd `libGLX.so.0`, `libGL.so.1` | **libX11** (libGL → libGLX → libX11) | asserted at `build-mesa.sh:344-345` |
| `libEGL_mesa.so.0` | **DT_NEEDED libX11-xcb (→ libX11), xcb-randr, xcb-xfixes, xcb-shm**, because the x11 platform is linked in (`XGetXCBConnection`, `platform_x11.c:1062`) | `mesa-26.2.5/src/egl/meson.build:107-114` |
| `libgallium-26.2.5.so` | **DT_NEEDED libxcb, xcb-dri3, xcb-present, xcb-sync, xcb-xfixes, libxshmfence** (no libX11) | CI note `libgallium-26.2.5.so: 78660 KiB, NEEDED: … libxcb.so.1 … libxshmfence.so.1 …`; `src/gallium/frontends/dri/meson.build:22-26` |
| `libgbm.so.1` | libdrm only; it dlopens `dri_gbm.so`, which links libgallium (so xcb comes in transitively) | `build-mesa.sh:510-511`, `src/gbm/backends/dri/meson.build:22` |
| `libGLX_mesa.so.0` | libX11, xcb-dri3 (expected) | `build-mesa.sh:512` |

**Can a process use EGL+GBM with no libX11 loaded?** Not with these builds. Loading the Mesa EGL vendor maps
`libX11.so.6`, `libX11-xcb.so.1` and the libxcb family. It never opens an X connection, reads `DISPLAY`, or needs an
X server. The cost is a few MB of shared, clean mappings and some relocation time at startup. The code path is
genuinely X-free:
- `gbm_create_device(fd)`
- `eglGetPlatformDisplay(EGL_PLATFORM_GBM_KHR, gbm, NULL)`
- `eglBindAPI(EGL_OPENGL_API)`

The only alternative is a second, X-less Mesa EGL vendor: its own libgallium (~70–80 MB per arch) and a second
GLVND JSON. That duplicates the stack and invites version skew. **Not recommended.** Building Mesa without the
x11 platform would break XLibre's GLX and X clients, which rules it out.

**Guidance for the WindowServer:**
- Use `eglGetPlatformDisplay(EGL_PLATFORM_GBM_KHR, …)`, not `eglGetDisplay(gbm)`. With x11 as the native
  platform, the explicit call avoids depending on glvnd's guessing.
- Link `-lEGL -lOpenGL -lGLU` (the glvnd split), **not `-lGL`**. `-lGL` adds libGLX, which is pointless here.

### 1.3 How big is the Mesa change?
Essentially nothing: no option changes, and XLibre is untouched. Optional, about half a day:
- Add CI asserts that `libEGL_mesa.so.0` contains `EGL_KHR_platform_gbm` (a `has_string`) and that `dri_gbm.so`
  is staged.
- Add a `not_needed libEGL.so.1 'libX11'` assert, which documents the split.
- Note in the E23 D6 row that `drm` and `surfaceless` are implicit.

The [E23 plan](https://github.com/nextbsd/nextbsd-userland/wiki/E23-Display-Server-Graphics-Stack-Plan) D6 config
string needs no edit.

Driver caveat: CARenderer needs desktop GL with the compatibility profile (see §4.3).
- radeonsi, iris, crocus, llvmpipe and softpipe expose GL 4.x compat.
- v3d and vc4 expose desktop GL 2.1. Fixed-function code paths run there.
- virgl depends on the host.

---

## 2. cairo

### 2.1 Today
`build-gnustep-support.sh:619-664` builds cairo 1.18.6 into `/usr/X11` with:
- `-Dxlib=enabled -Dxcb=enabled -Dxlib-xcb=disabled`
- png, zlib, freetype, fontconfig and tee
- the PDF, PS, SVG and script surfaces

It asserts DT_NEEDED on `libX11.so.6 libXext.so.6 libXrender.so.1 libxcb.so.1 libxcb-render.so.0 libxcb-shm.so.0`
(`:637-640`).

### 2.2 Can the backends be split?
**No.** cairo 1.18's meson builds a single `library('cairo', cairo_sources, dependencies: deps …)`. Every enabled
backend's sources are appended to `cairo_sources` (`cairo-1.18.6/src/meson.build:229-253`). There is no option
for per-backend shared libraries. The `cairo-xlib.pc` and `cairo-xcb.pc` files are just pkg-config shims onto
`libcairo.so.2`.

cairo-gl is gone in 1.18: `meson.options` has no `gl` option. So cairo never needs GL, and the WindowServer
composites with GL itself.

| Option | Assessment |
|---|---|
| **A. Keep one X-enabled libcairo (recommended)** | The WindowServer and clients map libX11, libXext, libXrender and libxcb, but cairo only touches them when someone creates an xlib or xcb surface. These libraries come from NextBSD-xlibs (client libraries only, never the X server), which NextBSD-gnustep-support already depends on (E24 Q5). XLibre and X-hosted GNUstep keep working unchanged. Cost: 0. |
| B. Two cairos (X in `/usr/X11/lib`, X-less in `/usr/lib`) | Same soname `libcairo.so.2`. ldconfig order decides which one wins, and any process that loads libs-back x11 (cairo-xlib symbols) next to an X-less copy breaks. **Rejected.** |
| C. Patch cairo to split `libcairo-xlib.so` / `libcairo-xcb.so` | Possible (xlib/xcb sources plus a small private-API surface), but a permanent fork with ABI risk. Upstream won't take it. **Rejected.** |
| D. Build cairo without X | Breaks libs-back `--enable-server=x11 --enable-graphics=cairo` (XGCairo* surfaces, `configure.ac:676-679` requires cairo-xlib) and libs-opal (`opal-x11.m`). Only possible once no GNUstep code uses X, which won't happen while XLibre hosts Gershwin. **Not now.** |

### 2.3 What each GNUstep path needs from cairo
- **libs-back graphics=cairo, server=x11 (Gershwin today):**
  - cairo-xlib with XRender (`XGCairoSurface.m`, `XGCairoXImageSurface.m`, `XGCairoModernSurface.m`;
    `configure.ac:647-651,676-679`)
  - cairo-ft and fontconfig
  - PDF and PS surfaces
- **libs-back graphics=cairo, new server=drm (or a WindowServer client server):**
  - image surfaces only (`cairo_image_surface_create_for_data` over shm, as the plan's §7 shows)
  - cairo-ft and fontconfig
  - PDF and PS surfaces

  The existing `WaylandCairoShmSurface.m` has the same shape, so it's a usable *code pattern*. The Wayland server
  itself is never built.
- **libs-opal:**
  - image surfaces, cairo-ft and cairo PDF/PS
  - **plus cairo-xlib**, because `OpalGraphics/opal-x11.m:30,65` always compiles `cairo_xlib_surface_create` on
    non-mingw targets
  - `Source/GNUmakefile:25` links `-lX11 -lXrender` unconditionally
  - X-free opal needs a small patch: build `opal-x11.m` and the X link flags only when an `X11=yes` make variable
    is set. About 1 day; worth offering upstream.

**Recommendation:** Option A. Make no cairo change. Revisit D only if X ever leaves GNUstep entirely, and even
then keep a separate X-enabled cairo for XLibre-hosted apps.

---

## 3. libepoxy, libxkbcommon, freetype, fontconfig

| Library | Where built | X linkage | Issue for the WindowServer |
|---|---|---|---|
| libepoxy 1.5.10 | **nextbsd-xlibre** (`build-xlibre.sh:434-454`, `-Dglx=yes -Degl=yes -Dx11=true`) | No GL or X DT_NEEDED: it uses headers via `partial_dependency` (epoxy `meson.build:172-173`) and dlopens at run time. But for desktop GL it **dlopens `libGL.so.1` first** (pulling libGLX and libX11) and falls back to `libOpenGL.so.0` only if that fails (`src/dispatch_common.c:673-683`). | Don't use epoxy in the WindowServer: CARenderer calls GL directly with `GL_GLEXT_PROTOTYPES`. It also lives in the X server package. |
| libxkbcommon 1.13.2 | nextbsd-xlibs (`build-xlibs.sh:882-894`) | `libxkbcommon.so.0` has no X. `libxkbcommon-x11.so.0` is a separate library (xcb-xkb) (`:891`). | Fine. **But the keymap data (xkeyboard-config) is built in nextbsd-xlibre** (`build-xlibre.sh:476-490`), and `-Dxkb-config-root=/usr/X11/share/X11/xkb` points there. The WindowServer would need the NextBSD-xlibre package just for the keymaps. |
| libinput 1.32, libudev-devd, libevdev, mtdev, epoll-shim | **nextbsd-xlibre** (`build-xlibre.sh:536-548, 619-640`) | None | Same packaging problem. libinput enumerates once (no devd, so no hotplug; see §5). |
| freetype 2.15 | nextbsd-xlibs (`build-xlibs.sh:789-798`; libz and libbz2 only) | None | Fine |
| fontconfig 2.18.3 | nextbsd-xlibs (`build-xlibs.sh:815-824`; expat; font dirs `/System/Library/Fonts`, …) | None | Fine |
| pixman, libdrm | nextbsd-xlibs | None | Fine |

**Recommendation (about 2–3 days, no X behaviour change).** Move these out of nextbsd-xlibre into a package that
both XLibre and the WindowServer depend on:
- xkeyboard-config (plus `xkbcomp` only if XLibre still wants it there)
- epoll-shim, libudev-devd (later the IOKit libudev), mtdev, libevdev, libinput

The candidate is the new, empty
[nextbsd-displayserver-support](https://github.com/nextbsd/nextbsd-displayserver-support), created 2026-10-24.
Alternatively, nextbsd-xlibs. Keep the `/usr/X11` prefix so XLibre's compiled-in paths (`-Dxkb_dir`,
`build-xlibre.sh:756`) don't move. libepoxy can stay with XLibre, since only glamor uses it.

---

## 4. GNUstep side

### 4.1 libs-back (`d378734`)
**Servers.** `configure.ac:281` offers `x11, win32, wayland, headless`. There is **no `drm` server** and no
upstream branch for one. The branches include `wayland`, `gstateless-opal`, `randr` and `haiku_backend`, but
nothing DRM/KMS.

**Graphics.** `--enable-graphics=opal` (`configure.ac:738-760`) adds `-lopal -lgnustep-corebase` and is
**X11-only in practice**:
- `Source/opal/OpalSurface.m:29-32` imports `x11/XGServerWindow.h` and calls `OPX11ContextCreate(Display*,
  Drawable)` unconditionally.
- `OpalContext.m:39-41` handles `SERVER_x11` only.

`graphics=cairo` with a non-X server already works structurally. Wayland does it: `configure.ac:680-701` and
`Source/cairo/WaylandCairoShmSurface.m`.

**GL.** `NSOpenGLContext` and `NSOpenGLPixelFormat` come from the server's `-glContextClass` and
`-glPixelFormatClass`:
- x11: `XGServer.m:774-783`, GLX
- wayland: `WaylandServer.m:400-405`, EGL in `WaylandGLContext.m`

A drm server needs its own EGL-on-GBM `NSOpenGLContext`.

**What a drm server needs from our builds:**
- from nextbsd-mesa: libdrm, libgbm, libEGL, libOpenGL, libGLU
- libinput, libxkbcommon, and a libudev provider or IOKit (see §5)
- cairo image + ft (or opal)

All are built. Only the packaging in §3 needs fixing.

**Recommended order:**
1. `--enable-server=drm --enable-graphics=cairo` with an image/shm `DRMCairoSurface`. This is what the plan's §5.2
   actually describes.
2. opal later.

The plan's `--enable-graphics=opal` contradicts its own §5.2–5.3, which add the surface under `Source/cairo/`.

### 4.2 libs-opal (`c4502a1`)
- **Dependencies** (`Source/GNUmakefile:24-33`): freetype, fontconfig, **libX11, libXrender** (unconditional),
  cairo, **lcms2**, libpng, libjpeg, libtiff. It also uses libs-corebase (toll-free types,
  `GNUmakefile.preamble:3`).
- **NextBSD gaps:**
  - **lcms2** is planned for `nextbsd-gershwin-support` as "Gershwin only" (E24 direction row 5 and repo table
    row 85). If opal is built in the GNUstep layer, lcms2 has to move down to nextbsd-gnustep-support. (0.5 day)
  - **libs-corebase** is "dev only" in E24 Audit 1 (rows 6a, 39, 49) and has to become a shipped component.
  - opal's X linkage needs the guard described in §2.3. (about 1 day)
- **Needs from cairo:** image + ft today; xlib only for `opal-x11.m`.

### 4.3 libs-quartzcore (`25f73e6`)
**CARenderer is desktop OpenGL with the compatibility profile, not GLES.**
- `Source/CARenderer.m:36-45` includes `<GL/gl.h> <GL/glu.h> <GL/glext.h>`.
- It uses fixed-function and immediate-mode calls: `glBegin` ×7, `glVertex2f` ×16, `glTexCoord2f` ×16,
  `glLoadMatrixf/d`, `glMatrixMode`, `glEnableClientState`, plus some `glUseProgram` (GLSL helpers in
  `GLHelpers/`).
- GLU: `gluBuild2DMipmaps` (`GLHelpers/CAGLTexture.m:41`).

**It is driven through `NSOpenGLContext`:** `CARenderer.m:46,58,68,106-115`,
`+rendererWithNSOpenGLContext:`.

**Build.** The framework has no link flags of its own. Tests and Demo link
`-lgnustep-gui -lGL -lGLU -lopal -lQuartzCore` (`Tests/GNUmakefile:45`, `Demo/GNUmakefile:20`). A GLES1 line is
commented out (`Tests/GNUmakefile:49`), and our Mesa has no GLES1 vendor anyway.

**Do our builds satisfy it?** Yes:
- Mesa provides desktop GL via EGL/GBM (`eglBindAPI(EGL_OPENGL_API)`, compatibility context).
- glvnd provides `libOpenGL.so.0` and the GL headers.
- libGLU 9.0.3 is linked against libOpenGL (`build-mesa.sh:530-539`, CI `libGLU.so.1 -> libOpenGL.so.0`).
- Link the WindowServer with `-lOpenGL -lEGL -lGLU`, not `-lGL`.

**Work needed:**
- an EGL `NSOpenGLContext` for the drm server (2–3 days; `WaylandGLContext.m` is a code pattern), **or** a small
  CARenderer change to accept a bare EGL context
- a GLES2 port of CARenderer, only if a GLES-only GPU must be supported (2–3 weeks; not needed for any current
  NextBSD driver)

### 4.4 Summary of what the GNUstep stack needs from our libraries

| Component | cairo | Mesa | Other | Satisfied today? |
|---|---|---|---|---|
| libs-back x11+cairo (Gershwin on XLibre) | xlib, xrender, ft, pdf/ps | libGL/GLX (`configure.ac:374`) | Xft, Xrandr, Xcursor, … | Yes |
| libs-back drm+cairo (new) | image, ft, pdf/ps | EGL, GBM, OpenGL, GLU | libdrm, libinput, xkbcommon, IOKit or libudev | Libraries yes; code no; packaging §3 |
| libs-opal | image, ft (+ xlib unless patched) | — | lcms2, corebase, jpeg/png/tiff | lcms2 and corebase placement open |
| libs-quartzcore | via opal | desktop GL compat + GLU | NSOpenGLContext from back | Mesa yes; NSOpenGLContext for drm: no |

---

## 5. WindowServer plan vs NextBSD: mismatches

| # | Plan says | NextBSD reality | Recommendation | Effort |
|---|---|---|---|---|
| 1 | Devuan list (§4, "already in devuan.txt") includes **`libdbus-1-dev`** | NextBSD never ships D-Bus or Avahi (E24 "Not wanted: D-Bus, Avahi"). | Drop it from any NextBSD mapping. WindowServer IPC is DO, launchd and notifyd. | — |
| 2 | **`libeudev-dev`**; link `-ludev`; `libinput_udev_create_context()` | `libudev.so.0` today is **libudev-devd 0.7.0** in nextbsd-xlibre (`build-xlibre.sh:536-548`). It enumerates once, and its monitor listens on devd's socket, which NextBSD removed. The IOKit libudev is planned: [nextbsd-xlibre#8](https://github.com/nextbsd/nextbsd-xlibre/issues/8), which depends on [nextbsd-kernel#331](https://github.com/nextbsd/nextbsd-kernel/issues/331) (evdev nodes in the IORegistry with match/terminate notifications). | Darwin pattern: the WindowServer subscribes to IOKit itself (`IOServiceAddMatchingNotification` on the #331 evdev entries) and feeds **`libinput_path_create_context()` / `libinput_path_add_device()`**, so it doesn't need libudev at all. Until #331 lands, `libinput_udev_create_context` on libudev-devd works without hotplug. | path backend 2–3 d after #331 |
| 3 | §4 marks libseat "NOT NEEDED", but §5.3 still adds **pkg-config checks for libseat and libudev** | No libseat on NextBSD. libudev-devd's `.pc` claims `libudev 243` (`build-xlibre.sh:547`), so a `libudev` check passes. The IOKit libudev (#8) must keep shipping a `libudev.pc`. | Remove the libseat check. Make libudev optional (`--with-udev`) if (2) uses the path backend. | trivial |
| 4 | `open("/dev/dri/card0")` hard-coded | drm-kmod creates `/dev/dri/cardN` → `/dev/drm/N`. On arm64 (Raspberry Pi), v3d (render) and vc4 (display, kmsro) are separate DRM devices, so card0 may have no connectors. GPU kexts may load after launchd starts jobs. | Enumerate `/dev/dri/card*` and pick the device with `DRM_CAP_DUMB_BUFFER` and connectors (`drmModeGetResources` count > 0). Wait for the device through IOKit matching rather than assuming it exists. | 0.5–1 d |
| 5 | Display hotplug: "Monitor udev events" | drm-kmod reports connector changes with `devctl_notify("DRM","CONNECTOR","HOTPLUG", …)` (`drm-kmod/drivers/gpu/drm/drm_sysfs.c:84,100,118`). NextBSD has **no devd**, and hwregd's `/dev/devctl` watch "stays inert" (`nextbsd-kernel/src-overlay/sys/sys/mach/iokit_notify.h:12`), so **nobody receives these**. XLibre's `-Dudev_kms=true` (`build-xlibre.sh:748`) is dead the same way. | New kernel ticket, a sibling of #331: publish DRM connector-change notifications through the IORegistry (or as an interest notification on the DRM device node). The WindowServer and the IOKit libudev (for XLibre's RandR) both subscribe. Fallback: poll `drmModeGetConnectorCurrent` every 2–5 s. | kernel 3–5 d; polling 0.5 d |
| 6 | VT switching: "ioctl(fd, VT_SETMODE, …) and signals" | NextBSD vt(4) follows the BSD path XLibre already uses: `VT_SETMODE` `VT_PROCESS` with SIGUSR1, `VT_RELDISP`/`VT_ACKACQ`, `KDSETMODE KD_GRAPHICS` (`xlibre hw/xfree86/os-support/bsd/bsd_init.c:235-254`, `bsd_VTsw.c:71-98`). Extra NextBSD points: (a) stop vt(4)/getty from also consuming keys while libinput reads evdev: use `KDSKBMODE K_RAW` on the console fd and/or the `kern.evdev.rcpt_mask` policy (E23 D10); (b) the WindowServer handles Ctrl+Alt+Fn itself (`VT_ACTIVATE`); (c) on release, `drmDropMaster` + `libinput_suspend`; on acquire, `drmSetMaster` + `libinput_resume` + a full modeset. | Copy XLibre's BSD console code as the reference. | 2–3 d |
| 7 | "LoginWindow (root) launches WindowServer" | Darwin does the reverse: launchd starts WindowServer as a LaunchDaemon, and loginwindow is a *client* of it. NextBSD models launchd-842 and uses `org.nextbsd.*` job labels. Silent boot means nothing on the console before getty/loginwindow. | `org.nextbsd.WindowServer` as a LaunchDaemon (root initially; later a dedicated `_windowserver` user plus DRM/evdev device ownership). LoginWindow connects to it. stderr goes to a log file, never the console. Register the DO name through launchd/bootstrap if gnustep-base on NextBSD supports Mach ports; otherwise use gdomap as a launchd job. | 1–2 d |
| 8 | `/dev/dri` and `/dev/input` permissions implicitly root | Root works. Clients use shm only, so they need no `/dev/dri` access. A later GPU client path (NSOpenGLView in apps) needs `/dev/dri/renderD*` access through devfs rules, since there is no devd. | No action for phase 1–3. Note it for later. | — |
| 9 | Diagram: "EGL / OpenGL ES"; `libgles-dev` listed | CARenderer is **desktop GL compat + GLU** (§4.3). | `eglBindAPI(EGL_OPENGL_API)`; link `-lEGL -lOpenGL -lGLU`, not `-lGL`. GLES2 is available but unused. | — |
| 10 | `--enable-graphics=opal` while §5.2 adds `Source/cairo/DRMCairoSurface` | Contradiction. libs-back opal graphics is X11-only (§4.1). | Use graphics=cairo first and port opal later (patch `OpalSurface.m` to use its bitmap-context path without X). | opal port 1–2 wk |
| 11 | libs-opal and libs-quartzcore "add to Checkout.sh" | E24 builds GNUstep from pinned sources in NextBSD repos. lcms2 sits in gershwin-support, and corebase is dev-only. | Add opal, quartzcore and corebase as pinned components. Move lcms2 down a layer. | 1–2 d |
| 12 | Devuan packages (`libgbm-dev`, `libegl-dev`, `libgl-dev`, `libglu1-mesa-dev`, `mesa-common-dev`, `libdrm-dev`, `libinput-dev`, `libxkbcommon-dev`, `liblcms2-dev`, `libfreetype-dev`, `libfontconfig-dev`) | NextBSD equivalents: NextBSD-mesa (glvnd, Mesa, GBM, GLU), NextBSD-xlibs (libdrm, xkbcommon, freetype, fontconfig, pixman), the input stack (in NextBSD-xlibre today; see §3), and lcms2 (gershwin-support today). All in `/usr/X11`. | Write a NextBSD mapping table into the wiki plan when E25 is written. | — |
| 13 | "Run from a Linux TTY"; "Linux C libraries"; target Devuan 6 | Read "NextBSD vt(4) console". POSIX shm (`shm_open`, `SHM_ANON`/`memfd_create`) exists. kqueue instead of epoll; epoll-shim already exists for libinput. | Wording plus the NextBSD specifics above. | — |
| 14 | DO call per `flushRect` | DO round-trips per damage rectangle may be slow. Not NextBSD-specific. | Keep DO for control. For damage, use a one-way DO message or a Mach/kqueue notification over the shm ring. | design |

The plan's "Design Principle" (only hardware-level C libraries, everything else GNUstep) fits NextBSD's
"follow Darwin patterns" rule well. The two NextBSD-native substitutions are **IOKit instead of udev** (input
and display hotplug) and **launchd instead of a login-spawned process**.

---

## 6. X apps when the WindowServer is primary (XLibre as an XQuartz-like compatibility server)

Constraints from the maintainer: XLibre stays permanently, and **no Wayland**. No Mesa Wayland platform, no
libwayland, no Xwayland. Xwayland is cited below only as prior art for how a rootless X server hands buffers to a
non-X compositor. XLibre 25.2.2 has no `hw/xwayland` at all. Its DDXs are kdrive, vfb, xfree86, xnest, xquartz and
xwin (`xserver-xlibre-xserver-25.2.2/hw/`).

### (a) Rootless XLibre as a WindowServer client (the XQuartz model)
**How XQuartz does it.**
- `hw/xquartz` is a separate DDX.
- `miext/rootless` turns each top-level X window into a "frame" through a `RootlessFrameProcsRec`:
  - `CreateFrame`, `DestroyFrame`, `MoveFrame`, `ResizeFrame`, `RestackFrame`, `ReshapeFrame`, `UnmapFrame`
  - `StartDrawing` / `StopDrawing`, which return a pixel-buffer pointer
  - `UpdateRegion`, `DamageRects`
  - (`miext/rootless/rootless.h:283-308`)
- `hw/xquartz/xpr/xprFrame.c` implements the frames on Apple's private Xplugin (`xp_*`), which makes them native
  Quartz windows.
- Other pieces:
  - AppleWM extension: `applewm.c`
  - pasteboard proxy: `pbproxy`
  - input injected from Cocoa events: `darwinEvents.c`
  - GLX indirect over CGL: `hw/xquartz/GL/indirect.c`

**A WindowServer DDX ("Xws") for NextBSD would be:**
1. **Frames → WindowServer windows.** Implement `RootlessFrameProcs` against the WindowServer's DO protocol. The
   plan's §7 protocol already has create, destroy, move, resize, order, flush and shm path.
   - `StartDrawing` returns the mmap'd shm buffer for the frame.
   - `UpdateRegion` → `flushRect:forWindow:`.

   This is software rendering (`fb`), which is exactly how XQuartz works. `miext/rootless` is portable apart from
   a few `#ifdef __APPLE__` screen-origin bits (`rootlessWindow.c:47-138`). Building it only needs
   `build_rootless` enabled for the new DDX, since meson ties it to xquartz today (`meson.build:279-282,790-791`).
2. **Input.** The WindowServer owns libinput. It forwards key, pointer and scroll events for X-owned windows to
   Xws over a socket or DO. Xws injects them, as XQuartz's `DarwinSendPointerEvents` does. Keymaps come from the
   same xkb data (§3).
3. **Window management.** Server-side decorations by the WindowServer (as plan §8 already intends for GNUstep
   windows), with an AppleWM-like extension so X clients can ask for frame operations. No separate X window
   manager.
4. **Clipboard.** A pbproxy equivalent bridging X selections and NSPasteboard. XLibre has the `xpbproxy` sources
   (`meson_options.txt:150`), but they are Cocoa/AppKit; a GNUstep port is plausible.
5. **GL for X apps (software stage).** Mesa's GLX already falls back to DRI swrast/llvmpipe through
   XPutImage/MIT-SHM against any X server with GLX. **No Mesa change.**
6. **GPU stage (later).** Run glamor inside Xws on a GBM device opened on the *render node*, like Xwayland's
   glamor/GBM design but without its protocol. Each top-level pixmap is a GBM BO, exported as a dma-buf
   (`EGL_MESA_image_dma_buf_export` / `gbm_bo_get_fd`) and imported by the WindowServer with
   `EGL_EXT_image_dma_buf_import` as a texture. DRI3 + Present then give X GL clients direct rendering.
   - This needs **fd passing**, which DO doesn't do. Use an `AF_UNIX` `SCM_RIGHTS` side channel, or Mach port
     rights if NextBSD's Mach layer supports fileports (unverified).
   - XLibre's glamor and GBM pieces exist (`-Dglamor=true -Dgbm=true`, `build-xlibre.sh:746`). The combination
     glamor + rootless is new code: XQuartz never used glamor.

**Effort.**
- Software rootless (frames, input, decorations, clipboard): **6–10 weeks**.
- GPU path (glamor, dma-buf, DRI3/Present integration, fence sync): **+4–8 weeks**.

**Impact on the X-only XLibre build:** none. Xws is an additional DDX binary (`-Dxws=true`, or a separate meson
target) next to `Xorg`. Xorg's options are unchanged.

### (b) XLibre on its own VT (simple fallback)
The WindowServer and Xorg each hold DRM master on a different VT. The switch protocol is §5 #6, done on both
sides:
- `VT_PROCESS`
- `drmDropMaster`/`drmSetMaster`
- `libinput_suspend`/`resume`
- `KD_GRAPHICS`

XLibre already does its half (`bsd_init.c`, `bsd_VTsw.c`). The work is the WindowServer half, plus a launcher
(LoginWindow, a menu item or a CLI) that starts `xinit` on a free VT, e.g. through a launchd job.

**Effort: 3–5 days**, mostly the WindowServer's VT code, which it needs anyway. **No change to any build.** The
UX is poor (a full-screen switch, no shared clipboard), but it works on day one, and it's the safety net if the
WindowServer crashes.

### (c) On-demand start through launchd socket activation of `DISPLAY` (the XQuartz launch model)
**XQuartz.** A per-user LaunchAgent declares a `Sockets` entry with `SecureSocketWithKey = DISPLAY`. launchd
creates a private socket, exports its path as `DISPLAY` to every job in the session, and starts the server on
first connect. The server checks in for the fd (`hw/xquartz/mach-startup/launchd_fd.c:40-95`,
`LAUNCH_KEY_CHECKIN`) and adds it with `ListenOnOpenFD` (`bundle-main.c:285-287`).

**NextBSD already has every piece except the server's check-in:**
- **launchd-842's launchctl implements `SecureSocketWithKey`**: it creates a `mkdtemp` directory, binds the socket
  and sets the variable in `UserEnvironmentVariables` (`nextbsd-userland/src/launchd/support/launchctl.c:1438-1455`).
  It's documented in `launchd.plist.5:452`. NextBSD also adds `launch_activate_socket()`
  (`liblaunch.c:1515`, nextbsd-userland#445).
- **Clients:** libxcb 1.17 parses `DISPLAY=/path/to/socket[.screen]` unconditionally (`src/xcb_util.c:169-174`),
  and libX11 1.8 connects through xcb. nextbsd-xlibs' `--without-launchd` (`build-xlibs.sh:495`) doesn't matter,
  because libX11 1.8.14's sources don't use `HAVE_LAUNCHD` any more (only `config.h.in`).
- **Server:** XLibre's generic `ListenOnOpenFD(fd, noxauth)` (`os/connection.c:943-1000`) already handles a
  `DISPLAY` that is an absolute socket path. Only Xquartz calls it. Xorg (or Xws) needs a small patch: on start, if
  `launch_activate_socket("org.nextbsd.X11", …)` returns fds, call `ListenOnOpenFD` on each. About 50 lines,
  carried in `nextbsd-xlibre/patches` with provenance (E23 D11).
- **Job:** `org.nextbsd.X11` (`ProgramArguments` = `xinit`/`Xws`, `Sockets` → `SecureSocketWithKey: DISPLAY`).

**Open question:** NextBSD has to run this per user session, as a LaunchAgent in the loginwindow session, so that
`DISPLAY` reaches the user's GUI processes. Check that launchd-842 per-user session support works on NextBSD.

**Effort: 2–4 days** (the XLibre patch, the plist, and checking the session environment). No other build change.
It combines with (a), so X starts invisibly when the first X app runs. With (b) it would switch VTs on its own,
which is acceptable only as a fallback.

### Recommendation
1. **Now:** (b). It's free once the WindowServer's VT code exists, and it keeps Gershwin-on-XLibre (today's
   setup) fully working.
2. **With the WindowServer's phase 3 (multi-process DO):** (c) plus (a)-software. Write the Xws DDX on
   `miext/rootless` with shm frames over the same DO protocol GNUstep clients use. Socket-activate it through
   launchd. This is the XQuartz model built from Darwin mechanisms (launchd sockets, DO, a pasteboard bridge), and
   it needs **no Mesa, cairo or Wayland change**.
3. **Later:** (a)-GPU (glamor on GBM render-node BOs → dma-buf → WindowServer textures, DRI3/Present), when X GL
   performance matters.
4. Keep `Xorg` (xfree86 DDX, modesetting + glamor) built and shipped unchanged, for X-only systems and as the (b)
   fallback.

---

## 7. Recommended actions (no tickets filed)

| # | Action | Repo | Effort | Affects X? |
|---|---|---|---|---|
| R1 | Add CI asserts for the GBM EGL platform and `libEGL.so.1` having no libX11. Document that `drm` and `surfaceless` are implicit. | nextbsd-mesa | 0.5 d | No |
| R2 | Keep cairo as is (one X-enabled `libcairo.so.2`). | — | 0 | No |
| R3 | Move xkeyboard-config, epoll-shim, libudev-devd (later the IOKit libudev), mtdev, libevdev and libinput out of nextbsd-xlibre into a shared support repo (nextbsd-displayserver-support or nextbsd-xlibs). Keep the `/usr/X11` paths. | xlibre → shared | 2–3 d | No (same paths) |
| R4 | Move lcms2 to nextbsd-gnustep-support. Make libs-corebase a shipped component. Pin libs-opal and libs-quartzcore. | gnustep-support, E24 | 1–2 d | No |
| R5 | Patch libs-opal: build `opal-x11.m` and `-lX11 -lXrender` only when X is selected; offer upstream. | GNUstep build | 1 d | No |
| R6 | libs-back `--enable-server=drm --enable-graphics=cairo` (image/shm surface), an EGL-on-GBM `NSOpenGLContext`, and the BSD vt(4)/DRM-master handling. | GNUstep / Gershwin | plan phase 1: 3–6 wk | No |
| R7 | Kernel: DRM connector-hotplug notifications in the IORegistry (sibling of nextbsd-kernel#331). The WindowServer and the IOKit libudev subscribe. Polling fallback. | nextbsd-kernel, userland | 3–5 d + 0.5 d | Fixes XLibre RandR hotplug too |
| R8 | WindowServer input through IOKit + `libinput_path_*` (no libudev), after #331. | Gershwin | 2–3 d | No |
| R9 | `org.nextbsd.WindowServer` LaunchDaemon. LoginWindow becomes a client. | userland, Gershwin | 1–2 d | No |
| R10 | X compatibility: (b) now; (c) launchd `DISPLAY` socket activation with a `ListenOnOpenFD` patch; (a) the Xws rootless DDX, software then GPU. | nextbsd-xlibre (new DDX + patch) | 3–5 d; 2–4 d; 6–10 wk (+4–8 wk) | Additive DDX; Xorg unchanged |
| R11 | Fix the plan text for NextBSD: drop D-Bus, eudev and the libseat check; GL not GLES; cairo before opal; no hard-coded card0; IOKit for hotplug; launchd ownership. | E25 wiki plan | — | — |

## Unverified points
- That NextBSD's drm-kmod exports dma-bufs (PRIME) for a non-X consumer. It does for XLibre DRI3, but this audit
  didn't exercise it.
- Fileport support (for passing fds over Mach) in NextBSD's Mach layer.
- launchd-842 per-user (LaunchAgent) session support on NextBSD, needed for `DISPLAY` to reach GUI jobs in (c).
- Whether gnustep-base on NextBSD uses Mach ports (NSMachPort) for DO name registration, or gdomap.
- The exact DT_NEEDED list of `libEGL_mesa.so.0`. It's inferred from meson deps and the `XGetXCBConnection` call
  site; CI prints only libgallium's list. R1 can print it.
