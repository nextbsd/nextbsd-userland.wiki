# E25 audit 4: Mesa without the X client libraries

Ticket: [nextbsd-mesa#9](https://github.com/nextbsd/nextbsd-mesa/issues/9). Epic: [nextbsd/nextbsd#583](https://github.com/nextbsd/nextbsd/issues/583) (E25).
Read-only audit, 2026-10-25. No code, PRs or workflow runs.

**Goal (maintainer, 2026-10-25):** installing only NextBSD-mesa pulls in NextBSD-displayserver-support, but not
NextBSD-xlibre or the X client libraries (NextBSD-xlibs). Installing NextBSD-xlibre still pulls in Mesa.
Constraints: E23 D3 (static LLVM, no lavapipe), E23 D4 (`/usr/X11` for X), the E25 layout, no Wayland, no D-Bus.

Labels used below: **[V]** means verified, with the evidence given. **[I]** means inference or estimate.

## TL;DR

- **[V]** Every X dependency in `libgallium` comes from one source file,
  `src/gallium/frontends/dri/loader_dri3_helper.c`. That file is the DRI3/Present swap code for the X11 EGL platform
  and for GLX. Mesa 24.3 moved it into libgallium (upstream commit `8cc95baf`, "dri: merge in loader_dri3",
  2024-08-19). All 54 of libgallium's undefined X symbols are referenced in that file: 48 `xcb_*` and 6 `xshmfence_*`.
  libgallium itself never calls it. It only exports `loader_dri3_*`, and `libEGL_mesa` (12 imports) and
  `libGLX_mesa` (14 imports) call those.
- **[V]** The other X users are expected ones: `libEGL_mesa.so.0` (the x11 EGL platform) and `libGLX_mesa.so.0` plus
  glvnd's `libGLX.so.0`/`libGL.so.1` (GLX). `libgbm.so.1`, `gbm/dri_gbm.so`, `dri/libdril_dri.so`, glvnd's `libEGL.so.1`,
  `libGLdispatch`, `libOpenGL`, `libGLESv1_CM`/`libGLESv2` and `libGLU` have no X DT_NEEDED. `dri_gbm.so` gets X only
  through libgallium.
- **[V]** Upstream Mesa 26.2.5 already supports an X-free option set: `-Dplatforms= -Dglx=disabled -Degl=enabled
  -Dgbm=enabled`. Every `dep_x*`/`dep_xcb*` stays `null_dep` unless `with_platform_x11`, and EGL still gets
  `drm` (GBM), `surfaceless` and `device`. Gentoo (`USE=-X`), pkgsrc (`x11` option) and NextBSD's upstream ports
  (`X11` option) all build Mesa this way.
- **[V]** No binary distro surveyed ships an X-free Mesa core alongside an X add-on. In Debian, Alpine, Fedora,
  Arch, OpenBSD and NetBSD, GBM ends up depending on libxcb through libgallium. Where X-free Mesa exists, it's
  chosen at build time.
- **Recommendation [I]:** two meson builds of the same source in nextbsd-mesa, sharing **one X-free libgallium**,
  plus one small NextBSD patch (0010) that compiles `loader_dri3_helper.c` into the X frontends instead of into
  libgallium (the layout before 24.3). It ships as **NextBSD-mesa** (core, X-free, about the same size as today)
  plus a new **NextBSD-mesa-x11** (GLX and the X11 EGL vendor, about 2 MB) that NextBSD-xlibre depends on. X
  behaviour doesn't change. The alternative with no patch (two libgallium copies) costs about 90 MB (amd64) or
  70 MB (arm64) on X installs and creates cross-libgallium hazards. Moving the xcb libraries into
  displayserver-support doesn't meet the goal.

---

## 1. What needs X (measured)

### 1.1 DT_NEEDED of the shipped artifact

**[V]** `nextbsd-mesa` release `continuous`, assets updated 2026-10-26T00:45Z (run 40249926725, commit `f305942`).
Every ELF was read with `objdump -p`/`-T`. The DT_NEEDED lists are the same on amd64 and arm64, except that libgallium
also has `libelf`/`libdrm_amdgpu` on amd64. Sizes are amd64 / arm64 bytes.

| File | Size | X-related DT_NEEDED | Other DT_NEEDED |
|---|---|---|---|
| `libgallium-26.2.5.so` | 93,424,536 / 71,255,096 | **libxcb, xcb-dri3, xcb-present, xcb-sync, xcb-xfixes, libxshmfence** | libdrm, libexpat, libz, libelf\*, libdrm_amdgpu\*, libc++, libcxxrt, libgcc_s, libthr, libm, libc |
| `libEGL_mesa.so.0` | 408,128 / 372,528 | **libX11-xcb, libX11, libxcb, xcb-randr, xcb-xfixes, xcb-shm, xcb-dri3, xcb-present** | libgallium, libgbm, libexpat, libdrm |
| `libGLX_mesa.so.0` | 441,520 / 435,640 | **libX11, libxcb-glx, libxcb, libX11-xcb, libXext, libXxf86vm, xcb-shm, xcb-dri3, xcb-present, xcb-xfixes** | libgallium, libdrm, libexpat |
| glvnd `libGLX.so.0` | 344,296 / 346,200 | **libX11** | libGLdispatch |
| glvnd `libGL.so.1` | 731,248 / 1,325,696 | (libGLX → libX11) | libGLdispatch, libGLX |
| `libgbm.so.1` | 18,472 / 20,144 | — | libdrm |
| `gbm/dri_gbm.so` | 139,968 / 79,880 | — (gets xcb through libgallium) | libgallium, libdrm, libexpat |
| `dri/libdril_dri.so` (+ 7 `*_dri.so` links on amd64) | 118,656 / 120,808 | — | **libgbm** |
| glvnd `libEGL.so.1` | 101,408 / 104,000 | — | libGLdispatch |
| glvnd `libGLdispatch`, `libOpenGL`, `libGLESv1_CM`, `libGLESv2` | — | — | libGLdispatch |
| `libGLU.so.1` | 729,472 / 625,344 | — | libOpenGL, libc++ |

Installed size: 98,080 KiB amd64, 78,392 KiB arm64 (CI log: "installed size: 98152 KiB" / "78464 KiB").
Compressed: 31.4 MB / 24.2 MB.

**Undefined-symbol counts [V]** (`objdump -T`, identical on both arches):

| File | `xcb_*` | `xshmfence_*` | Xlib | `loader_dri3_*` imported from libgallium |
|---|---|---|---|---|
| libgallium | 48 | 6 | 0 | — (exports 18 `loader_dri3*`/`dri3*`) |
| libEGL_mesa | 61 | 0 | `XOpenDisplay`, `XCloseDisplay`, `XGetXCBConnection` | 12 (+5 `kopper*`) |
| libGLX_mesa | 49 | 0 | 45 (`XCreateGC`, `XShm*`, `XF86VidMode*`, `_XReply`, …) | 14 (+4 `kopper*`) |
| dri_gbm.so | 0 | 0 | 0 | 0 |

### 1.2 Why each component needs X (Mesa 26.2.5 source)

**[V]**
- **Top-level `meson.build:2287-2380`.** All X dependencies start as `null_dep` and are filled in only inside
  `if with_platform_x11`. With `with_dri_platform == 'drm'` that block adds xcb-dri3, xcb-present, xcb-shm,
  xcb-sync and xshmfence (`:2344-2355`). `'x11' in _platforms` adds `-DHAVE_XCB_PLATFORM` (`:610-616`).
- **libgallium.** `src/gallium/targets/dri/meson.build` uses `link_whole : [libdri, …]`.
  `src/gallium/frontends/dri/meson.build:22-29` puts the xcb deps on `libdri` and adds `loader_dri3_helper.c`
  when `with_platform_x11` and the DRI platform is drm. `dri.sym.in` exports `loader_dri3*` and `dri3*`. All 54
  X imports in the shipped libgallium are referenced in `loader_dri3_helper.c` (checked one by one).
  `libloader`'s randr code (`src/loader/loader_dri_helper.c:103+`, under `HAVE_X11_PLATFORM`) is linked in but
  dropped by `--gc-sections`: libgallium imports no `xcb_randr_*`. libgallium's own code makes no
  `loader_dri3_*` calls. `dri2.c` mentions them only in comments, and `kopper.c` isn't built (no zink), so
  `kopper_stubs.c` is used.
- **libEGL_mesa.** `src/egl/meson.build:107-114` adds `platform_x11.c`, `platform_x11_dri3.c`, `libloader_x11`
  and `dep_x11_xcb, dep_xcb_xrandr, dep_xcb_xfixes, dep_xcb_shm`. `platform_device.c` and
  `platform_surfaceless.c` are always built (`:102-105`). `platform_drm.c` is built with GBM (`:116-119`).
- **libGLX_mesa.** `src/glx` is GLX, so it needs X by definition (`dri3_glx.c` calls 28 `loader_dri3_*`).
- **GBM.** `libgbm` needs libdrm only. `dri_gbm.so` includes `loader_dri_helper_screen.h`, which includes
  `<xcb/*.h>` under `HAVE_X11_PLATFORM`. That's why NextBSD's patch `0009-gbm-dri-xcb-headers` exists
  (headers only, no link). Without the x11 platform, neither the include nor the patch is needed.
- **libdril** (the shim the X server's GLX loads) needs only libgbm.

### 1.3 Is there an option set with zero X deps?

**[V]** Yes, upstream:
```
-Dplatforms= -Dglx=disabled -Degl=enabled -Dgbm=enabled -Dglvnd=enabled -Dxlib-lease=disabled
```
- `with_platform_x11 = false` keeps every `dep_x*` as `null_dep` (`meson.build:2314`).
- `-Dglx` must be `disabled`: GLX requires `with_platform_x11` (`:668-670`).
- EGL still gets `surfaceless` (always) and `drm` (GBM), plus `device` from `platform_device.c` (`:571-575`,
  `src/egl/meson.build:102-119`). The EGL native platform becomes `surfaceless` (`:599-602`).
- DRI drivers need at least one of glx/egl/gbm (`:702-706`), which this satisfies.

**[I]** The resulting libgallium should match today's minus `loader_dri3_helper.o` (about 2,400 source lines,
tens of KB of code). I haven't built it. The meson logic is clear, and Gentoo `USE=-X`, pkgsrc `-x11` and the
upstream ports `-X11` build this configuration.

### 1.4 Can an X-enabled and an X-free libgallium coexist?

- **[V] Not under one name.** Both builds produce `libgallium-26.2.5.so` (SONAME =
  filename). nextbsd-pkg's `check-ownership.sh` (Layer A) fails if two packages own one path.
- **[V] Mixing frontends and libgallium from different builds fails today.** The X frontends import 12/14
  `loader_dri3_*` symbols that an X-free libgallium wouldn't export. Lazy binding (FLAGS has no BIND_NOW) would
  let the library load and then fail at the first swap.
- **[V] ABI between builds.** Grepping all of `src/` (outside egl/glx/vulkan/va/rusticl) for
  `HAVE_X11_PLATFORM|HAVE_XCB_PLATFORM|HAVE_X11_DRM` finds only:
  - `loader_dri_helper_screen.h`: an X-only struct;
  - `vl_winsys*`: VA, off;
  - `x11/x11_dri3.c`: in `libloader_x11`, used by the frontends only;
  - `dri_drawable.h:36,100`: `VK_USE_PLATFORM_XCB_KHR` adds `xcb_special_event_t *special_event` to
    `struct dri_drawable`. It's defined only with zink/Vulkan WSI, which isn't built today.

  **[I]** So with zink off, a libgallium built without x11 has the same internal ABI as one built with x11, minus
  the `loader_dri3_*` exports. **If zink is enabled later (nextbsd-mesa#2), that struct layout differs between
  the builds.** Any shared-libgallium design then needs a CI check or a patch.
- **[V] No version handshake.** Mesa doesn't check that a frontend and libgallium come from the same build
  (no build-id or version check in `src/glx`, `src/egl`, `src/gbm`, `src/loader`). The DT_NEEDED name
  `libgallium-26.2.5.so` is the only coupling.

---

## 2. Options

Baseline [V]: the Mesa cross step takes **8 min 19 s on amd64** (2,167 ninja steps, plus about 1 min 50 s for
the host `mesa_clc`) and **1 min 44 s on arm64** (1,341 steps), with ccache (run 40249926725). The amd64 job
takes 12 min wall, arm64 4 min.

### A. Two builds, two libgallium copies (no source patch)

Core build: `-Dplatforms= -Dglx=disabled …`, which gives libgallium, libEGL_mesa, libgbm, dri_gbm and libdril.
X build: today's options, with `-Dunversion-libgallium=true` (its libgallium becomes `libgallium_dri.so`) and a
different `-Dglvnd-vendor-name`. Ship libGLX_mesa, the X EGL vendor and `libgallium_dri.so` in the X package.

| | |
|---|---|
| Size [I] | X package about **95 MB amd64 / 74 MB arm64** (a second libgallium at 93.4 / 71.3 MB, plus about 2 MB of frontends). X installs grow about 95%. Compressed about +30 / +23 MB |
| CI [I] | One more full cross build per arch: about +3–9 min amd64, +2 min arm64 with warm ccache (the 1–2 files that differ miss; preprocessor-mode hits the rest), worse the first time. Can run as a separate matrix job |
| Patches | None. `unversion-libgallium` and `glvnd-vendor-name` are upstream options |
| Runtime [V/I] | glvnd's libEGL `dlopen`s **every** vendor JSON (`__eglLoadVendors`, `RTLD_LAZY`, sorted by `strcmp`). Every EGL process on an X install maps **both** libgallium copies (2 × 90 MB of address space, duplicate globals, each resolved inside its own DAG). **Hazard:** the X vendor must not serve GBM. `platform_drm` uses the `gbm_dri_device`/`dri_screen` that `dri_gbm.so` created in the core libgallium, so a vendor with the other libgallium would mix objects from two libgalliums. The X build therefore needs `-Dgbm=disabled`. Without it, XLibre's glamor (`eglGetPlatformDisplay(GBM)`) could reach the wrong vendor |
| Verdict | Works, with no patch. Costs a lot of space and carries the vendor-ordering hazard. Fallback only |

### B. One build, X split out by patches

Two patches on today's single build:
- **B1** compiles `loader_dri3_helper.c` into a static library linked into libGLX_mesa and libEGL_mesa, instead of
  into libgallium. That makes libgallium X-free in every build.
- **B2** adds a second EGL vendor target (`libEGL_mesa_core`) built from the same sources with
  `-UHAVE_X11_PLATFORM -UHAVE_XCB_PLATFORM`, without `platform_x11*.c` and without the x11 deps, plus its own JSON.

| | |
|---|---|
| Size | Same as option C below |
| CI | About +0 (one more EGL library: a few dozen objects and a link) |
| Patches | B1 small (see C). **B2 medium and fragile:** it relies on per-target `-U` overriding the global `pre_args`. Every Mesa bump has to recheck the `HAVE_X11_PLATFORM` ifdefs in `egl_dri2.c`/`eglapi.c`/`egldisplay.c` and that `--gc-sections` drops libloader's randr code. Can't be forwarded upstream |
| Runtime | As C |
| Verdict | Viable if CI time ever matters more than patch size. Not preferred: B2 bends meson further than needed |

### C. Two builds, one shared X-free libgallium (patch B1 only) — **recommended**

- **Core build** (new options from §1.3, vendor name e.g. `mesa_core`) ships libgallium, `libEGL_mesa_core.so.0`
  + `50_mesa_core.json`, libgbm, `dri_gbm.so`, libdril and the `*_dri.so` links, and `drirc.d`.
- **X build** is **today's options unchanged** (vendor `mesa`). Only `libGLX_mesa.so.0`, `libGLX_indirect.so.0`,
  `libEGL_mesa.so.0` and `50_mesa.json` are shipped from it. Its own libgallium, libgbm and dri_gbm are
  discarded, because the core build's copies are identical in ABI once B1 is applied.
- **Patch 0010 (B1):**
  - in `src/gallium/frontends/dri/meson.build`, take `loader_dri3_helper.c` and its xcb deps out of
    `files_libdri`/`deps_for_libdri`, and build them as `libloader_dri3_helper` (static, hidden visibility);
  - link that library from `src/glx/meson.build` and `src/egl/meson.build`;
  - drop `loader_dri3*;` from `dri.sym.in` (optional; it would no longer match anything).

  The file **isn't moved**, so upstream edits to it keep applying. It has two upstream commits in October 2026
  alone: `447b8cca`, `e6298940`.

  **[V]** Everything the helper calls in libgallium is already exported by `dri.sym.in`:
  `dri_create_drawable`, `dri_create_image`, `dri_create_image_with_modifiers`, `dri_flush`,
  `dri_invalidate_drawable`, `dri_query_dma_buf_modifiers`, `dri2_blit_image`, `dri2_destroy_image`,
  `dri2_from_dma_bufs`, `dri2_from_planar`, `dri2_query_image`. The rest come from static libraries the frontends
  already link (`loader_fourcc_to_pipe_format` in libloader, `simple_mtx_*` inline in util).
  **[I]** About 30–40 lines of meson and symbol-file changes.

| | |
|---|---|
| Size [V/I] | NextBSD-mesa (core) about **98 MB amd64 / 78 MB arm64**, as today (libgallium loses about 60 KB; `libEGL_mesa_core` adds about 0.35 MB). **NextBSD-mesa-x11 about 2.0 MB amd64 / 2.5 MB arm64** (libGLX_mesa, libEGL_mesa, glvnd libGLX + libGL, GLX headers and .pc). X installs total about the same as today |
| CI [I] | As A: one more cross build per arch (+3–9 min amd64, +2 min arm64 warm). The host `mesa_clc` is built once and shared. Possible later trim: since the X build's libgallium is thrown away, it could use `-Dllvm=disabled` and a minimal driver list. **Only after** a CI symbol check proves its frontends are unchanged |
| Patch burden [I] | One small NextBSD-only patch (`Origin: NextBSD`, `Forwarded: no`), going against upstream's 2024 direction (`8cc95baf` merged the file in). Rebase risk is low because only meson.build lines are touched |
| Runtime [V/I] | One libgallium in every process, so the cross-libgallium hazard in A doesn't exist. **Without NextBSD-mesa-x11:** only `50_mesa_core.json`. EGL on GBM, surfaceless and device works, and no X library is mapped; `eglGetDisplay(EGL_DEFAULT_DISPLAY)` gives surfaceless. **With it:** glvnd sorts `50_mesa.json` before `50_mesa_core.json` (`strcmp`: `.` < `_`), so the X vendor answers first, exactly as today: `EGL_DEFAULT_DISPLAY` = X11, GBM through its `drm` platform, same libgallium. NVIDIA's `10_nvidia.json` still sorts first. GLX: the X server names vendor `mesa` (upstream xserver `glx/glxdri2.c:986-987`, `GlxVendorLibrary` option; XLibre inherits it [I]), so `libGLX_mesa.so.0` keeps its upstream name. No symlink is needed, and the NVIDIA libmap override is unchanged |
| Packaging [V] | No file is owned twice, so `check-ownership.sh` passes. pkg's automatic `shlibs_required` for NextBSD-mesa no longer names any xlibs SONAME, so pkg won't pull xlibs in by shlib either. Today that's the hidden second edge besides `deps` |
| CI checks to add [I] | (1) `needed_closure` of the core artifact resolves without nextbsd-xlibs in the sysroot. (2) `not_needed` for `libX11\|libxcb\|libxshmfence` on libgallium, `libEGL_mesa_core`, `dri_gbm.so` and libdril. (3) Every undefined symbol of the X-build frontends is exported by the **core** libgallium (diff of `llvm-readelf --dyn-syms`). (4) The X build's discarded libgallium exports exactly what the core's does. (5) Fail if `VK_USE_PLATFORM_XCB_KHR` becomes defined (zink), until §1.4 is handled |

### D. Move only the xcb libraries Mesa needs into displayserver-support

**[V] What would have to move.**
- For libgallium alone: libxcb, xcb-dri3, xcb-present, xcb-sync, xcb-xfixes, libxshmfence, plus libXau and
  libXdmcp (libxcb's DT_NEEDED). That's 0.37 MB.
- libEGL_mesa still needs libX11 (1.4 MB, plus its locale, XErrorDB and keysym data), libX11-xcb, xcb-randr and
  xcb-shm. Without those, NextBSD-mesa would still depend on xlibs.

**[I] Assessment.**
- Satisfying the dependency this way means moving the core X client libraries to `/usr`. That contradicts E23 D4,
  E25 D4 and the ticket's explicit "not … the X client libraries". The libraries would still be installed, just
  under a different package name.
- displayserver-support would also need xcb-proto, xorgproto and python for the xcb build.
- Zero Mesa patches and zero CI time, but **doesn't meet the goal.** Rejected.

### E. Others considered

- **`shlibs_required_ignore` for the X libraries in NextBSD-mesa.** **[V]** libgallium has hard DT_NEEDED on
  libxcb, so rtld refuses to load it without NextBSD-xlibs. The result is a broken package. Rejected.
- **Drop DT_NEEDED and rely on lazy binding** (link libgallium without `-lxcb`; the build already uses
  `-Db_lundef=false`). **[V]** libgallium references `xcb_present_id` and `xcb_dri3_id`, which are data objects
  resolved at load time (GLOB_DAT). `LD_BIND_NOW` would also break it. Rejected.
- **`dlopen` the xcb libraries on demand** (stub table patch): a large, invasive patch. Rejected.
- **X-free Mesa only, with GLX from elsewhere:** nothing else provides GLX for Intel/AMD/VC4. It would degrade X,
  which E25 D1 forbids. Rejected.
- **Build-time variant** (Gentoo, pkgsrc, upstream ports): NextBSD ships one binary set for both cases. That's
  what A and C do.

### Summary

| Option | Meets goal | X-install size Δ | CI Δ | Patch | Runtime risk |
|---|---|---|---|---|---|
| A two builds, two libgallium | yes | **+90 / +70 MB** | +1 build | none | vendor-order / mixed libgallium |
| B one build + B1 + B2 | yes | ≈0 | ≈0 | medium, fragile | low |
| **C two builds, one libgallium (B1)** | **yes** | **≈0** | +1 build | **small** | **low** (zink caveat) |
| D xcb → displayserver-support | no (X libs still installed) | ≈0 | 0 | none | none |

---

## 3. How other distros do it

| Distro | Packages | Depends (evidence) | Mesa without libxcb? |
|---|---|---|---|
| **Debian** sid (Mesa 26.2.5-1, glvnd 1.7.0-3) | `libgbm1`, `libegl-mesa0`, `libglx-mesa0`, `libgl1-mesa-dri`, `mesa-libgallium` | **[V]** `deb.debian.org/debian/dists/sid/main/binary-amd64/Packages.xz`: `libgbm1` → `mesa-libgallium (= 26.2.5-1)`, libdrm2, libexpat1. **`mesa-libgallium` → libx11-xcb1, libxcb-dri3-0, libxcb-present0, libxcb-randr0, libxcb-sync1, libxcb-xfixes0, libxcb1, libxshmfence1** (+ libllvm22, libsensors5, libzstd1 …). `libegl-mesa0` → libgbm1, mesa-libgallium, libx11-6, libx11-xcb1, libxcb-* (+ libwayland-client0). `libglx-mesa0` → libx11-6, libxcb-glx0, libxext6, libxxf86vm1 …. `libgl1-mesa-dri` → libgbm1. glvnd: `libegl1` → libglvnd0, libegl-mesa0. `libglx0` → libx11-6, libglx-mesa0 | **No.** The frontends are split, but GBM still pulls libgallium, which pulls xcb |
| **Alpine** edge (26.2.5-r0) | `mesa` (libgallium), `mesa-gbm`, `mesa-egl`, `mesa-gl`, `mesa-gles`, `mesa-dri-gallium` | **[V]** `APKINDEX` x86_64: `mesa` → `so:libxcb.so.1 so:libxcb-dri3/present/randr/sync/xfixes so:libxshmfence.so.1 so:libX11-xcb.so.1` …. `mesa-gbm` → `mesa=26.2.5-r0`, libdrm, expat. `mesa-egl` → libX11, libxcb-* …. No glvnd | **No** (mesa-gbm → mesa → xcb) |
| **Fedora** rawhide (26.2.5-1.fc46) | `mesa-libgbm`, `mesa-libEGL`, `mesa-libGL`, `mesa-dri-drivers` | **[V]** mdapi: `mesa-libgbm` requires libdrm, libexpat and only a *conditional* `(mesa-dri-drivers = … if mesa-dri-drivers)`. **`mesa-dri-drivers`** (which owns `libgallium-26.2.5.so` **and** `gbm/dri_gbm.so`) → libxcb, xcb-dri3/present/randr/sync/xfixes, libxshmfence, libX11-xcb. `mesa-libEGL` → libX11, libxcb-* | **Installable, not usable.** `mesa-libgbm` installs alone, but it has no backend without `mesa-dri-drivers`, which needs xcb |
| **Arch** (26.2.5-1) | one `mesa` (+ `libglvnd`) | **[V]** archlinux.org JSON: `mesa` depends on expat, libdrm, libelf, libglvnd, **libx11, libxcb, libxext, libxshmfence, libxxf86vm**, llvm-libs, lm_sensors, spirv-tools, **wayland**, zlib, zstd. `libglvnd` → libxext, mesa | **No** |
| **OpenBSD** xenocara | all in the `xbase` set, `/usr/X11R6` | **[V]** `xenocara/lib/mesa/mk` (BSD makefiles, not meson): `libgallium_dri/Makefile:207-209` links `-lxcb -lxcb-randr -lxcb-sync -lxcb-present -lxshmfence -lxcb-xfixes -lxcb-dri3 -lX11-xcb -lX11 -lxcb-dri2`. **`libgbm/Makefile:30` links `-lxcb -lxcb-randr`.** libEGL: X11 is the native platform. `distrib/sets/lists/xbase/mi` holds libgbm, libEGL, libgallium_dri and libxcb together | **No.** X sets are all or nothing, and libdrm is in X11R6 too |
| **NetBSD** base (xsrc Mesa 21.3.7) | X sets, `/usr/X11R7` | **[V]** `src/external/mit/xorg/lib/gallium/Makefile:1176-1178` `LIBDPLIBS` X11-xcb, xcb-dri2, xcb. `libEGL/Makefile:85-118`: native platform X11, links Xext, X11-xcb, xcb-* | **No** |
| NetBSD **pkgsrc** `graphics/MesaLib` (21.3.9) | one package | **[V]** `options.mk`: `PKG_SUPPORTED_OPTIONS+= … x11`. Without it, `-Dglx=disabled` and no X buildlinks | **Build-time option only** |
| **Gentoo** `media-libs/mesa` 26.2.5 | one package | **[V]** ebuild: `use X && platforms+="x11"`, `-Dglx=disabled` when `-X`, libglvnd `[X?]` | **Build-time option only** |
| Upstream ports `graphics/mesa-libs`, `mesa-dri` | two packages | **[V]** `OPTIONS_GROUP_PLATFORM= X11 WAYLAND`, default on. `-X11` gives `-Dglx=disabled`. `mesa-libs` owns libgallium | Build-time option. The official packages have X |

**Takeaway [V/I]:**
- Debian and Fedora split the *frontends* finely, but nobody splits libgallium. Everyone ships the x11 platform,
  so GBM always ends up on libxcb.
- X-free Mesa exists only as a build-time variant (Gentoo, pkgsrc, ports).
- Option C would make NextBSD the only binary distribution here with an X-free Mesa core plus an X add-on from one
  source. That's why the one patch is NextBSD's to carry.

---

## 4. NVIDIA links and `/usr/X11` vs `/usr`

### 4.1 NVIDIA (nextbsd-kernel-extensions#98, merged)

**[V]** Measured DT_NEEDED in the published `NVIDIA595.bundle`:

| File | DT_NEEDED | X? |
|---|---|---|
| `libEGL_nvidia.so.0` | libnvidia-glsi, libthr, librt, libc | no |
| `libnvidia-egl-gbm.so.1` | **libgbm.so.1**, libdrm.so.2 | no |
| `gbm/nvidia-drm_gbm.so` | libc | no |
| `libnvidia-allocator.so.1` | libc | no |
| `libnvidia-eglcore.so.1` | libnvidia-glsi, libnvidia-gpucomp | no |
| `libGLX_nvidia.so.0` | **libX11, libXext**, libnvidia-glcore/-glsi/-tls | yes (GLX) |

**Effect of the split [V/I].**
- The NVIDIA EGL/GBM path needs glvnd's `libEGL.so.1` and Mesa's `libgbm.so.1`. With option C both are in the
  X-free NextBSD-mesa, so **EGL on GBM on NVIDIA works with NextBSD-mesa alone.** Today it drags in xlibs.
- `libGLX_nvidia` needs NextBSD-xlibs, which NextBSD-xlibre pulls in.
- NextBSD-kernel-extensions' `shlibs_required_ignore` (`libX11.so.6 libXext.so.6 libdrm.so.2 libgbm.so.1`) and
  its "no Mesa/X/LLVM" guard don't change.
- **If the paths stay in `/usr/X11`, the split needs no NVIDIA change.** The link directories
  (`/usr/X11/lib`, `/usr/X11/lib/gbm`, `/usr/X11/share/glvnd/egl_vendor.d`) remain what libgbm and glvnd read.

### 4.2 Where GBM, EGL and GLVND should live

**[I]** Once Mesa's core no longer needs X, E25 D4's reasoning applies to it: libraries shared by display servers
go in `/usr`, and `/usr/X11` is for X. Note that the epic's design note deferred this "until the WindowServer's
requirements exist".

Recommended **target** layout, with the split done first and the move as a separate, coordinated step:

| What | Today | Target |
|---|---|---|
| libgallium, `libEGL_mesa_core`, libgbm, `dri/`, `gbm/dri_gbm.so`, `drirc.d` | `/usr/X11/…` | `/usr/lib`, `/usr/lib/dri`, `/usr/lib/gbm`, `/usr/share/drirc.d` (`-Ddri-drivers-path`, `-Dgbm-backends-path`) |
| glvnd `libEGL`, `libGLdispatch`, `libOpenGL`, `libGLES*`, EGL vendor dir | `/usr/X11/…` | `/usr/lib`, `/usr/share/glvnd/egl_vendor.d` (+ `/etc/glvnd/egl_vendor.d`) |
| GLU | `/usr/X11/lib` | `/usr/lib` (needs only libOpenGL) |
| glvnd `libGLX`, `libGL`; Mesa `libGLX_mesa`, `libGLX_indirect`; X `libEGL_mesa` | `/usr/X11/lib` | **stay** `/usr/X11/lib`. Moved there after one glvnd install with prefix `/usr`: they carry no compiled-in paths, and `gl.pc`/`glx.pc` get the `/usr/X11` prefix. They link `/usr/lib/libGLdispatch` |
| X vendor JSON `50_mesa.json` | `/usr/X11/share/glvnd/egl_vendor.d` | One vendor dir is simplest: install it in `/usr/share/glvnd/egl_vendor.d` with `library_path` `libEGL_mesa.so.0`, found through rtld's path. Otherwise libEGL's compiled-in list must name the `/usr/X11` dir *before* `/usr/share` to keep the X vendor first |
| `.pc` | `/usr/X11/lib/pkgconfig` | core in `/usr/libdata/pkgconfig` (E25 convention). gl/glx stay in X11 |

**NVIDIA after the move:** `nvidia-activate.sh` stops linking `lib/*` wholesale.
- The EGL/GBM pieces go to `/usr/lib`: `libEGL_nvidia*`, `libnvidia-egl-gbm`, `libnvidia-eglcore`,
  `libnvidia-allocator`, and `libnvidia-glsi`/`-tls`/`-gpucomp`, which GLX and EGL share.
- `lib/gbm` goes to `/usr/lib/gbm`, and `10_nvidia.json` to `/usr/share/glvnd/egl_vendor.d`.
- `libGLX_nvidia`, `libnvidia-glcore`, the xorg modules and `libmap.d` stay in `/usr/X11`.
- `egl_external_platform.d` is already in `/usr/share/egl`.

This is a change to the target directories only, with no kext change, as the epic's design note anticipated. It
has to ship in the same snapshot as the Mesa path move.

**Sequencing [I].**
1. Split the packages with the paths unchanged. That meets the maintainer's goal and touches nothing in NVIDIA.
2. Move the core to `/usr`, with nvidia-activate.sh, before any WindowServer or Gershwin code links the
   `/usr/X11` paths. As in E25 D4, now is the cheapest time.

---

## 5. Recommendation and dependency graph

**Recommendation:** option C.
- Two meson builds in nextbsd-mesa (core: `-Dplatforms= -Dglx=disabled -Dglvnd-vendor-name=mesa_core`; X: today's
  options), with patch `0010` keeping `loader_dri3_helper.c` out of libgallium.
- Two artifacts per arch: `nextbsd-mesa-<arch>` and `nextbsd-mesa-x11-<arch>`. nextbsd-pkg's `repkg … -a` already
  supports a second artifact name.
- A new package, **NextBSD-mesa-x11**.
- Add the five CI checks from §2 C.
- Paths stay in `/usr/X11` for step 1. The `/usr` move (§4.2) is a follow-up ticket together with
  nvidia-activate.sh.
- This supersedes E25 D8 ("Mesa builds don't change") and audit 2's "second X-less EGL vendor … not recommended".
  That objection was to a **second libgallium** (option A), which C avoids.

**Fallback:** if patch 0010 is unwanted, use option A, accepting about +90/+70 MB on X installs, and build the X
vendor with `-Dgbm=disabled` and sort it after the core vendor.

**What goes where (option C)**
- **NextBSD-mesa (core, X-free):**
  - libgallium-26.2.5.so, libEGL_mesa_core.so.0 + 50_mesa_core.json;
  - libgbm.so.1, gbm/dri_gbm.so, dri/libdril_dri.so + `*_dri.so` links, drirc.d;
  - glvnd libEGL, libGLdispatch, libOpenGL, libGLESv1_CM, libGLESv2;
  - libGLU;
  - headers: EGL, GLES*, GL/gl*.h without glx, KHR, gbm, glvnd, dri_interface;
  - .pc: egl, gbm, dri, glesv1_cm, glesv2, opengl, glu, libglvnd.
- **NextBSD-mesa-x11 (new):**
  - libGLX_mesa.so.0, libGLX_indirect.so.0, libEGL_mesa.so.0 + 50_mesa.json;
  - glvnd libGLX.so.0, libGL.so.1;
  - GL/glx.h, GL/glxext.h;
  - .pc: gl, glx.

**Package graph after the change** (`deps`; `NextBSD-` prefix dropped; ★ = changed)

```
NextBSD-everything ─► freebsd-compat, kernel, userland, contrib, pkg, [kernel-extensions]   (unchanged: no display packages)
  kernel-extensions   shlibs_required_ignore libX11/libXext/libdrm/libgbm               (unchanged)

displayserver-support ─► freebsd-compat, userland                                           (unchanged)
xlibs                 ─► freebsd-compat, displayserver-support                              (unchanged)
mesa ★                ─► freebsd-compat, displayserver-support                              (drops xlibs)
mesa-x11 ★ (new)      ─► freebsd-compat, mesa, xlibs        (displayserver-support via both)
xlibre ★              ─► freebsd-compat, displayserver-support, xlibs, mesa, mesa-x11
gnustep-support       ─► freebsd-compat, displayserver-support, xlibs                       (unchanged)
```

```
                 displayserver-support
                 ▲         ▲         ▲
                 │         │         │
               mesa      xlibs ◄─────┤
                 ▲         ▲         │
                 └── mesa-x11        │
                         ▲           │
                         └──── xlibre┘   (xlibre also → mesa, xlibs directly)
```

**Goal check**
- `pkg install NextBSD-mesa` installs displayserver-support (and compat/userland) only: no xlibs, no xlibre.
  **[V]** for `deps`. **[I]** for `shlibs_required`, which depends on CI check (1).
- `pkg install NextBSD-xlibre` brings mesa, mesa-x11 and xlibs. **[V]** XLibre needs mesa-x11:
  `libglamoregl.so` and `extensions/libglx.so` have DT_NEEDED `libGL.so.1` (measured in the
  nextbsd-xlibre `continuous` artifact). `modesetting_drv.so` and glamor need `libgbm.so.1`.
- Without xlibre, the NVIDIA, Intel and AMD kexts and KMS are unaffected, and NVIDIA EGL on GBM now works with
  NextBSD-mesa alone.

**Proposed tickets (for the maintainer to file):**
1. nextbsd-mesa: patch 0010, the core + X builds, two artifacts, and the CI checks.
2. nextbsd-pkg: NextBSD-mesa-x11, new deps for mesa and xlibre. Coordinate with the pkg#25/#26/#27 single
   swap if it's still open.
3. Later: move the core to `/usr`, together with nextbsd-kernel-extensions `nvidia-activate.sh` target directories.
4. Note on nextbsd-mesa#2 (zink): §1.4 ABI caveat.

### Open points / not verified

- I didn't build the X-free configuration or patch 0010. The zero-X result is inferred from Mesa's meson logic and
  from three build-time-variant precedents. Patch 0010's feasibility is inferred from the export list and the
  call graph.
- CI time deltas are estimates from one warm-cache run.
- XLibre's default GLX vendor name `mesa` is taken from upstream xserver `glx/glxdri2.c` and not re-read in XLibre
  25.x.
