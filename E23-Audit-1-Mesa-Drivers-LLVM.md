# Audit 01: Mesa drivers, features and LLVM needs for `nextbsd-xlibre`

> Audit for the [E23 Display server & graphics stack plan](E23-Display-Server-Graphics-Stack-Plan), 2026-10-24. Read-only research; nothing was changed or triggered.

Angle: which Mesa drivers and features NextBSD needs, and which of them need LLVM.
Date: 2026-10-23. Read-only audit. Everything below was checked against source
unless it is marked **(inference)**.

Sources read (local shallow clones, in
a local working copy):

- Mesa `mesa-26.2.5` (commit `ddaf85e3`, 2026-10-14) and `mesa-26.3.0-rc2`, from `gitlab.freedesktop.org/mesa/mesa`
- libdrm `libdrm-2.4.134` and libdrm `main` (last commit 2026-09-17)
- libglvnd `v1.7.0`
- `nextbsd/nextbsd-ports` @ `6201470`
- `nextbsd/nextbsd-kernel-extensions` (sparse checkout of `graphics/`, `.github/`)
- `nextbsd/nextbsd-kernel-extensions-nvidia` PR #1, branch `e21/547-nvidia-build`: `tools/nvidia-mkbundle.sh`, `tools/nvidia-activate.sh`
- `freebsd/freebsd-src` `releng/15.1`: `lib/clang/include/VCSVersion.inc`, `lib/libz`, `lib/libexpat`, `lib/libzstd`, `lib/libelf`, `sys/sys/errno.h`, `sys/sys/_clock_id.h`
- `freebsd/freebsd-ports` at the overlay's baseline `e22698bc` and at HEAD
- `gershwin-desktop/gershwin-desktop` `targets/nextbsd/pkglist.txt`

---

## 0. Executive summary

- **Pin Mesa 26.2.5** now, and take 26.2.6 (2026-10-28) and 26.2.7 (2026-11-11, the last 26.2 release on the calendar) as they come out. Move to **26.3.x** once 26.3.1 or later is out (about December 2026). **Pin libdrm 2.4.134**, the latest release; 26.2.5 needs at least 2.4.133 when the amdgpu drivers are built.
- **The minimal LLVM is the FreeBSD 15.1 base version, 19.1.7.** Mesa 26.2.5 accepts LLVM ≥ 15 for llvmpipe (≥ 8 with MCJIT) and ≥ 18 if AMD uses LLVM; it carries gates up to LLVM 22 and 23.
- **The only runtime LLVM consumer is llvmpipe**, which also serves as the gallium `draw` module's LLVM vertex path. radeonsi and radv can run on ACO alone (`-Damd-use-llvm=false`). iris, crocus and anv do **not** link LLVM at runtime. However, they need **clang + LLVM + SPIRV-LLVM-Translator + SPIRV-Tools at build time** to run `mesa_clc`, which precompiles their internal OpenCL shaders.
- **There is a gotcha:** even with `-Damd-use-llvm=false`, Mesa 26.2.5's `meson.build:1964` still asks llvm-config for the `amdgpu` component whenever radeonsi or radv is built and LLVM is enabled for llvmpipe. Either build LLVM with the AMDGPU target as well as the host target, or carry a one-line meson patch (§3.3).
- **Gershwin needs EGL and GBM even for software GL.** The X server's GLX loads `swrast_dri.so`, which in Mesa 26.x is a symlink to the DRIL shim `libdril_dri.so`. The shim `dlopen()`s `libEGL.so.1` and uses `EGL_PLATFORM_GBM_MESA` to enumerate GLX configs (`src/gallium/targets/dril/dril_target.c:361-383`).
- **NVIDIA needs GLVND.** Its `libGLX_nvidia`/`libEGL_nvidia` are GLVND vendor libraries, so base must ship **libglvnd** and Mesa must be built with `-Dglvnd=enabled`. NVIDIA needs nothing else from Mesa except `libgbm.so.1`. That loader depends only on libdrm, and it finds `nvidia-drm_gbm.so` through `-Dgbm-backends-path`, a colon-separated list.
- **None of the nextbsd-ports patches is upstream** in 26.2.5, 26.3.0-rc2 or libdrm `main`. All of them still apply cleanly (`patch --dry-run`).

---

## 1. Version to pin

### 1.1 Upstream state (from `git ls-remote` on gitlab.freedesktop.org, 2026-10-23)

| Line | Latest | Status (`mesa-26.3.0-rc2/docs/release-calendar.csv`) |
|---|---|---|
| 26.2 | **26.2.5** (2026-10-14) | 26.2.6 is due 2026-10-28 and 26.2.7 on 2026-11-11, the last scheduled |
| 26.3 | 26.3.0-rc2 (2026-10-21) | rc3 is due 2026-10-28; rc4 or 26.3.0 final on 2026-11-04 |
| 26.1 | 26.1.8 | out of support |

The libdrm tags top out at **2.4.134**. libdrm `main` has had no newer release; its last commit is 2026-09-17, "amdgpu: add missing marketing names".

The FreeBSD ports tree is still at Mesa 26.2.2 and libdrm 2.4.134 at HEAD (`graphics/mesa-dri/Makefile.common`, `graphics/libdrm/Makefile`). The nextbsd-ports overlay was branched at 26.2.2 (README, "Upstream baseline").

### 1.2 Fit with drm-kmod 6.12 (`drm_v6.12.85_3`, `nextbsd-kernel-extensions/.github/workflows/build.yml:92`)

Mesa checks kernel versions at runtime, not at build time. The minimums that matter:

| Driver | Kernel requirement in Mesa | drm-kmod 6.12 / NextBSD kext | OK? |
|---|---|---|---|
| radeonsi, radv (amdgpu) | 26.2.5: DRM 3.54, "kernel 6.6+" (`src/amd/common/ac_gpu_info.c:1471`). 26.3: `AC_AMDGPU_DRM_MINOR 59`, "kernel 6.11.2+" (`src/amd/common/amd_family.h:17`) | `KMS_DRIVER_MINOR 61` (drm-kmod `drm_v6.12.85_3` `amdgpu_drv.c:131`) | yes for both. **26.3 leaves only 2 minors of headroom**, so a future Mesa raising it to ≥ 62 breaks AMD on 6.12 |
| iris | "4.16+" (`src/gallium/drivers/iris/iris_screen.c:703`) | 6.12 | yes |
| v3dv | "kernel 6.8+": `DRM_V3D_PARAM_SUPPORTS_MULTISYNC_EXT` plus `SUPPORTS_CPU_QUEUE` (`src/broadcom/vulkan/v3dv_device.c:859-860,1477`) | the NextBSD v3d kext answers both params (`graphics/drivers/gpu/drm/v3d/v3d_drv.c:106,109`) | yes on paper; untested |
| v3d, vc4 gallium | none found | verified end to end on a Pi 500+ through the overlay (nextbsd-ports `c788944`) | yes |

**Recommendation:** Mesa **26.2.5** plus libdrm **2.4.134**. The overlay's patches were developed and verified against 26.2.x, and 26.2.5 still meets every 6.12 minimum. Re-evaluate 26.3 on 26.3.1. On every bump, re-check `AC_AMDGPU_DRM_MINOR` against 61; it is the canary for drm-kmod 6.12.

---

## 2. Driver matrix

How to read the LLVM column (from `mesa-26.2.5/meson.build`):

- **runtime LLVM**: the code links `dep_llvm` into `libgallium-26.2.5.so` or the Vulkan ICD.
- **build-time clang**: the driver is in `with_driver_using_cl` (`meson.build:955-962`), which forces `with_clc`. That requires LLVM, clang libraries, LLVMSPIRVLib and SPIRV-Tools to build the host tool `mesa_clc` (`meson.build:971-977, 2068-2131`). The tool compiles the driver's internal OpenCL C kernels to SPIR-V. Then `vtn_bindgen2` turns them into C++ that is compiled into the driver (`src/intel/shaders/meson.build:44-66`). Nothing from clang ships.
- Once LLVM is enabled for llvmpipe, **every** gallium driver gets the LLVM `draw` vertex path (`draw-use-llvm`, default true, `meson.build:242`), because all drivers live in one `libgallium`. That is runtime LLVM in the shared megadriver, not a per-driver need.

### 2.1 amd64

| Driver | Build? | LLVM | Kernel pair (NextBSD kext) | Works on FreeBSD/drm-kmod today | Notes |
|---|---|---|---|---|---|
| **iris** (gallium, Intel Gen8+) | **yes** | build-time clang (`mesa_clc`); no runtime LLVM | i915 (drm-kmod) | yes: FreeBSD's `mesa-libs` builds it by default (`graphics/mesa-libs/Makefile` GALLIUM_DRIVERS) | needs `patch-userptr` and `patch-src_intel_common_xe_intel__gem.c` (§6). glslang is not needed for iris alone; `intel/shaders` uses glslang only `if with_intel_vk` (`src/intel/shaders/meson.build:4`) |
| **crocus** (Gen4–7) | yes (cheap once iris pays the clang cost) | build-time clang | i915 | yes (FreeBSD default) | same patches |
| **radeonsi** (GCN+) | **yes** | **none with `-Damd-use-llvm=false`**: ACO handles GFX6–GFX12 (`src/amd/compiler/aco_interface.cpp:376-391`; `si_gfx_screen.c:895-905`). Still needs the `amdgpu` llvm-config component unless patched (§3.3) | amdgpu | yes (FreeBSD default) | needs libelf (`meson.build:2153-2156`; base has it) and `libdrm_amdgpu` ≥ 2.4.133 |
| **r600** (R600–NI) | yes | none (no LLVM in `src/gallium/drivers/r600/meson.build`) | radeonkms | yes (FreeBSD default) | uses only core libdrm; `radeon_surface.h` is in-tree (`src/gallium/winsys/radeon/drm/`) |
| **virgl** | yes | none | virtio-gpu (NextBSD `VirtIOGraphics.kext`; `has_virgl_3d` paths present, `virtgpu_ioctl.c:97,141`) | not on FreeBSD (drm-kmod has no virtio-gpu); on NextBSD only the kext exists, and **virgl 3D is unverified** **(inference)** | blob resources are absent (`virtgpu_vram.c` not vendored), which kills Venus, not virgl |
| **zink** | **no** (phase 2) | none itself | none (runs on a Vulkan driver) | n/a | needs Vulkan-Loader plus a Vulkan ICD; nothing in Gershwin needs it |
| **llvmpipe** | **yes** | **runtime LLVM** (`meson.build:249`) | none; also the fallback for Bochs, VirtualBox, scfb and vesa | yes | the main reason for the LLVM build |
| **softpipe** | yes (tiny; LLVM-free fallback) | none | none | yes | `swrast_dri.so` exists if either softpipe or llvmpipe is built (`with_gallium_swrast`, `meson.build:254`) |
| **anv** (Vulkan, Gen9+) | **no in phase 1**, yes in phase 2 | build-time clang plus **glslang** (`with_bvh`, `meson.build:735-744`) | i915 | yes (FreeBSD builds it) | needs Vulkan-Loader; same userptr patch |
| **radv** | no in phase 1, yes in phase 2 | none with ACO; glslang at build time (`with_bvh`) | amdgpu | yes | needs Vulkan-Loader |
| **nouveau** (gallium) | **no** | none | none: drm-kmod ships no nouveau | no | NVIDIA hardware goes through the proprietary bundle; NVK would also need Rust (`meson.build:866`) and libelf |
| i915 (gallium, Gen3) | no | runtime LLVM required (`meson.build:248`) | i915 | yes | needs `libdrm_intel` and so libpciaccess (libdrm `meson.build:100-104`); not worth it |
| svga | no | none | no vmwgfx kext | — | — |
| Bochs, VirtualBox | — | — | `bochs`, `vboxvideo` kexts, KMS-only | — | no Mesa driver: the loader falls back to `kms_swrast` (installed when `with_gallium_drisw_kms`, `meson.build:1938-1939`), i.e. llvmpipe |

### 2.2 arm64

| Driver | Build? | LLVM | Kernel pair | Works today | Notes |
|---|---|---|---|---|---|
| **vc4** (gallium) | **yes** | none | `vc4_kms` kext (display) | not in FreeBSD ports on aarch64; **NextBSD verified on a Pi 500+** through the overlay | on BCM2712 vc4 is display-only and renders through v3d in renderonly mode, so both drivers are required (overlay `mesa-libs/Makefile` comment) |
| **v3d** (gallium) | **yes** | none (`with_driver_using_cl` does not list v3d; FreeBSD's `v3d_BUILD_DEPENDS=libclc` is stale) | `v3d` kext (nextbsd-kernel-extensions #69 merged; #66 is open for the Mesa half) | NextBSD: yes, with three local patches (§6) | — |
| **v3dv** (Vulkan) | no in phase 1 | none; glslang is not in `with_bvh` for broadcom | v3d kext | untested | not in Mesa's aarch64 `auto` list (`meson.build:276`); needs Vulkan-Loader |
| **virgl** | yes | none | virtio-gpu kext | unverified **(inference)** | QEMU/UTM `virtio-gpu-gl` |
| **zink** | no | — | — | — | as on amd64 |
| **llvmpipe** + **softpipe** | **yes** | llvmpipe: runtime LLVM; MCJIT is available on aarch64 (`meson.build:1989`) | none | yes | — |
| panfrost, etc. | no | — | no kext | — | dropping panfrost also drops the need for `patch-src_panfrost_perf_pan__perf.h` |

### 2.3 Smallest configurations for Gershwin (coordinator's scope note)

What the XLibre server needs from Mesa:

- `glx/` loads `<driver>_dri.so` from `dridriverdir`, which comes from Mesa's `dri.pc` (`src/gallium/frontends/dri/meson.build:76-80`).
- glamor and modesetting need `gbm` ≥ 10.2 and libepoxy (XLibre `meson.build:89,388-391,570`).
- In Mesa 26.2 every `<driver>_dri.so` is a symlink to `libdril_dri.so` (`src/gallium/targets/dril/meson.build`). That shim exports `__driDriverGetExtensions_swrast`, `_kms_swrast` and the per-driver entry points. It builds the server's GLX configs by `dlopen("libEGL.so.1")` + `gbm_create_device()` + `eglGetPlatformDisplayEXT(EGL_PLATFORM_GBM_MESA, …)` (`dril_target.c:351-420, 612-642`).
- So **the X server's GLX needs libEGL and libgbm even for swrast**. That explains the Gershwin pkglist comment, "GLX: no usable GL providers" without `mesa-dri`.
- DRI2 client support is gone (`legacy-x11` has no choices, `meson.options:822-829`). Clients use DRI3, which needs modesetting + glamor, or DRISW (XPutImage/XShm).

**A. Software only (scfb, vesa, Bochs, VirtualBox), with no LLVM at all:**
```
-Dgallium-drivers=softpipe -Dvulkan-drivers= -Dllvm=disabled
-Dplatforms=x11 -Dglx=dri -Degl=enabled -Dgbm=enabled -Dglvnd=enabled
-Dopengl=true -Dgles1=disabled -Dgles2=enabled
```
This installs `libGLX_mesa.so.0`, `libEGL_mesa.so.0` + `50_mesa.json`, `libgbm.so.1`, `gbm/dri_gbm.so`, `libgallium-26.2.5.so`, and `dri/{swrast,kms_swrast}_dri.so` → `libdril_dri.so`. libglvnd supplies `libGL.so.1`, `libGLX.so.0`, `libEGL.so.1`, `libGLESv2.so.2`, `libOpenGL.so.0` and `libGLdispatch.so.0`.

softpipe works, but it is slow enough that a compositing desktop will feel it **(inference)**.

**B. Recommended software (same as A, with llvmpipe):** `-Dgallium-drivers=llvmpipe,softpipe -Dllvm=enabled -Dshared-llvm=disabled -Ddraw-use-llvm=true`.

**C. Hardware (phase 1):**

- amd64: `-Dgallium-drivers=iris,crocus,radeonsi,r600,virgl,llvmpipe,softpipe -Damd-use-llvm=false -Dvulkan-drivers=`
- arm64: `-Dgallium-drivers=v3d,vc4,virgl,llvmpipe,softpipe -Dvulkan-drivers=`
- plus the platform and API flags from A.

This gives modesetting + glamor (EGL on GBM) on i915, amdgpu, radeon, vc4/v3d and virtio-gpu, and DRI3 clients. Bochs and VirtualBox get modesetting on `kms_swrast` (llvmpipe). glamor on llvmpipe is slow, so `AccelMethod "none"` there may be better **(inference)**.

If clang at build time is unacceptable, drop `iris,crocus`. Intel then falls back to llvmpipe, which is a serious regression on the most common laptop GPU.

**Phase 2:** add `-Dvulkan-drivers=intel,amd[,broadcom][,swrast]`, `zink`, Vulkan-Loader and glslang.

---

## 3. Minimal LLVM

### 3.1 Version

FreeBSD `releng/15.1` base LLVM is **19.1.7**: `lib/clang/include/VCSVersion.inc` reads `LLVM_REVISION "llvmorg-19.1.7-0-gcd708029e0b2"`. FreeBSD ports' `mesa-libs` also uses llvm19.

Mesa 26.2.5's accepted range (`meson.build:1998-2004`):

- `>= 18.0.0` if radeonsi or radv is built **and** `amd-use-llvm` is true;
- `>= 15.0.0` with clc or ORCJIT;
- `>= 8.0.0` otherwise (MCJIT).

There is no upper bound in meson. Gallivm carries `LLVM_VERSION_MAJOR >= 21/22` gates (`lp_bld_init_orc.cpp:344`, `lp_bld_gather.c:649-697`, `lp_bld_coro.c:92`), and clc handles ≥ 22 and ≥ 23 (`meson.build:1972, 2123`). **19.1.7 is well inside the range.**

FreeBSD base ships only the toolchain binaries. It installs no `llvm-config`, no LLVM headers and no `libLLVM` **(inference: none of these is in `lib/clang` install lists; another agent covers the LLVM build)**. So `nextbsd-xlibre` builds its own LLVM 19.1.7 from `llvm-project-19.1.7.src.tar.xz`.

### 3.2 Components Mesa asks llvm-config for (`meson.build:1962-1996`)

| Condition | Required modules | Optional |
|---|---|---|
| always (when LLVM is on) | `bitwriter engine mcdisassembler core executionengine scalaropts transformutils instcombine` | `coroutines` |
| `draw_with_llvm` (llvmpipe) | `native` | `lto` |
| amd64 / arm64 default | `mcjit` (both are in `llvm_has_mcjit`; ORCJIT only with `-Dllvm-orcjit=true`) | — |
| radeonsi or radv built | `amdgpu bitreader ipo` (**even if `amd-use-llvm=false`**) | — |
| `with_clc` (Intel drivers, build tool only) | `coverage target linker irreader option libdriver lto` + clang libs (`clangBasic … clangAPINotes` for 19.x, `meson.build:2108-2130`) + LLVMSPIRVLib `>= 19.1, < 19.2` (`meson.build:2076-2084`) | `all-targets windowsdriver frontendhlsl frontenddriver` |

Note: gallivm calls `LLVMRunPasses` (`lp_bld_passmgr.c:37,151`), which lives in `LLVMPasses`. That library is reached only through the optional `lto` (and `ipo`) dependency closure **(inference from llvm-config dependency rules; verify with `llvm-config --libs` on the built tree)**. A stock LLVM build always builds every library. Component lists only choose what gets linked, so this is safe as long as the build is not stripped with `LLVM_DISTRIBUTION_COMPONENTS`.

**The recommended runtime LLVM build** (the LLVM agent owns the details):

- `LLVM_TARGETS_TO_BUILD="X86"` on amd64 and `"AArch64"` on arm64 (the "host backend")
- plus `AMDGPU` on amd64 only if the §3.3 patch is not carried
- `LLVM_ENABLE_PROJECTS=""` (no clang) for the runtime library
- no tools, tests or examples; RTTI off (Mesa then has to match: `-Dcpp_rtti=false`, `meson.build:2033-2050`)
- static libraries, with Mesa linking them **statically** into `libgallium` (`-Dshared-llvm=disabled`, `meson.build:2006-2017`)

This way **no `libLLVM.so` ships in base**: LLVM becomes a build-only dependency, and llvmpipe's JIT ends up inside `libgallium-26.2.5.so`. Mesa's version scripts hide the symbols. The cost is a larger `libgallium`, with each GL process mapping it. That is still far smaller than the 1.8 GB `llvm19` package **(inference; measure)**.

**The build-only toolchain for the Intel drivers:**

- LLVM 19.1.7 **with clang** (static clang libraries, or `libclang-cpp`)
- SPIRV-LLVM-Translator **v19.1.x** (latest tag v19.1.23)
- SPIRV-Tools ≥ 2024.1 (latest v2026.4) plus SPIRV-Headers

There are two ways to arrange it:

- (a) one Mesa build with `with_clc` on; `mesa_clc` is built and used in-tree, and also links SPIRV-Tools into `libvtn` (`src/compiler/spirv/meson.build:58,63`, so build SPIRV-Tools static);
- (b) a host-tools stage that builds only `mesa_clc` + `vtn_bindgen2` (`-Dinstall-mesa-clc=true`), then the target Mesa build with `-Dmesa-clc=system`. In that case `with_clc` stays false (`meson.build:965-969`), and neither clang nor SPIRV-Tools is needed by the target build.

Option (b) also suits cross builds.

### 3.3 The `amdgpu` component gotcha

`mesa-26.2.5/meson.build:1964` (and `26.3.0-rc2/meson.build:1962`):
```meson
if with_amd_vk or with_gallium_radeonsi
  llvm_modules += ['amdgpu', 'bitreader', 'ipo']
```
This is not gated on `amd_with_llvm`. With `-Damd-use-llvm=false`, `src/amd/llvm` is not built (`src/amd/meson.build:13-16`) and `AMD_LLVM_AVAILABLE=0` (`meson.build:2065`). Nothing links the AMDGPU backend, yet meson still demands the component.

There are two options:

1. Build LLVM with `X86;AMDGPU`. This is the simplest, and it keeps `AMD_DEBUG=usellvm` possible.
2. Carry the patch `if (with_amd_vk or with_gallium_radeonsi) and amd_with_llvm` (keep `ipo`/`bitreader` unconditional if wanted). It is small, plausibly upstreamable, and needs build verification **(inference)**.

---

## 4. API and platform choices

| Setting | Value | Why |
|---|---|---|
| `-Dplatforms` | `x11` | Gershwin is X11. Leaving out `wayland` drops the wayland, wayland-protocols and wayland-scanner deps and the `patch-src_vulkan_wsi_wsi__common__wayland.c` patch. EGL adds `surfaceless`, and `drm` when GBM is on, automatically (`meson.build:571-575`) |
| `-Dglx` | `dri` | the X server's AIGLX and client direct rendering. `xlib` conflicts with any DRI driver and with EGL (`meson.build:563, 670-678`) |
| `-Degl` | `enabled` | needed by glamor, the DRIL shim, and NVIDIA's GBM platform |
| `-Dgbm` | `enabled` | needs `system_has_kms_drm`, so the OS-name fix is mandatory (§6, `meson.build:162, 552-555`) |
| `-Dglvnd` | `enabled`, plus vendored **libglvnd 1.7.0** | the NVIDIA bundle ships `libGLX_nvidia.so.0`/`libEGL_nvidia.so.0`, which are GLVND vendors (`nvidia-mkbundle.sh:59-62,142,148`). Without GLVND, Mesa's own `libGL.so.1`/`libEGL.so.1` would collide with them. Requires libglvnd ≥ 1.3.2 (`meson.build:690`) |
| `-Dopengl` / `-Dgles2` / `-Dgles1` | true / enabled / disabled | glamor uses GL or GLES2; nothing in Gershwin uses GLES1 **(inference)** |
| `-Dglx-direct` | true (default) | needs `xxf86vm` |
| `-Dxlib-lease` | disabled | only for Vulkan; avoids the `xrandr` dependency |
| `-Dvulkan-drivers` | empty (phase 1) | — |
| `-Dgallium-va`, `-Dgallium-rusticl`, `-Dmicrosoft-clc`, `-Dvalgrind`, `-Dlibunwind`, `-Dlmsensors`, `-Ddisplay-info`, `-Dtools` | disabled / false / empty | there is no `gallium-vdpau` in 26.2 |
| `-Dzstd` | disabled at first (zlib from base gives shader-cache compression, `meson.build:1813-1817`), or vendor zstd | base `libzstd` is a `PRIVATELIB` (`lib/libzstd/Makefile:49`) |
| `-Dgbm-backends-path` | e.g. `/usr/lib/gbm:/usr/local/lib/gbm` | see 4.1 |
| `-Dglvnd-vendor-name` | `mesa` (default) | — |

### 4.1 What NVIDIA needs, and where it must live

- **From Mesa it needs only `libgbm.so.1`.** That library NEEDs only libdrm, libthr and libc (measured in `nvidia-mkbundle.sh:81-86`), and in 26.2.5 it links only `libloader`, `dep_libdrm` and `xmlconfig` (`src/gbm/meson.build:24-34`). It picks a backend by `GBM_BACKEND`, then by the DRM driver name, then falls back to `dri` (`src/gbm/main/backend.c:146-164`). It loads `<name>_gbm.so` from `$GBM_BACKENDS_PATH` or the compiled `DEFAULT_BACKENDS_PATH`. That path is a colon-separated list (`src/loader/loader.c:874-892`) and defaults to `$prefix/$libdir/gbm` (`meson.build:147-150`).
- On nvidia-drm, the backend name is `nvidia-drm`, and the bundle provides `lib/gbm/nvidia-drm_gbm.so` → `libnvidia-allocator.so.1` (`nvidia-mkbundle.sh:69-70`). Mesa's LLVM-bearing `dri_gbm.so` → `libgallium` is never loaded on NVIDIA.
- **Layout conflict:** `nvidia-activate.sh:26,57-61` links into `/usr/local/lib/gbm`, `/usr/local/share/glvnd/egl_vendor.d`, `/usr/local/share/egl/egl_external_platform.d` and `/usr/local/etc/libmap.d`. If Mesa and libglvnd install to `/usr`:
  - GBM: set `-Dgbm-backends-path=/usr/lib/gbm:/usr/local/lib/gbm`, or change the activator to link into `/usr/lib/gbm`.
  - GLVND EGL vendor JSONs: libglvnd searches only `$sysconfdir/glvnd/egl_vendor.d:$datadir/glvnd/egl_vendor.d` (`libglvnd/src/EGL/meson.build:42-44`), i.e. `/etc/glvnd/egl_vendor.d:/usr/share/glvnd/egl_vendor.d` for a `/usr` build. **The activator must write `10_nvidia.json` to `/etc/glvnd/egl_vendor.d`**, or libglvnd needs a patch adding `/usr/local/share/glvnd/egl_vendor.d`. `__EGL_VENDOR_LIBRARY_DIRS` works but is an env var.
  - GLX vendor selection: libGLX asks the server for `GLX_VENDOR_NAMES_EXT`, then `__GLX_VENDOR_LIBRARY_NAME`, then falls back to `indirect` (`libglvnd/src/GLX/libglxmapping.c:556-589`). Ship `libGLX_indirect.so.0` → `libGLX_mesa.so.0` (FreeBSD does this with libmap, `mesa-libs/Makefile` post-install). NVIDIA overrides it through its own libmap entry (`nvidia-mkbundle.sh:148`).
  - `egl_external_platform.d` (`15_nvidia_gbm.json`) is read by NVIDIA's closed `libEGL_nvidia`, not by Mesa or GLVND. Its compiled-in search path on FreeBSD builds is **unknown** (open question).
- Once base has `/usr/lib/libgbm.so.1`, the bundle can drop its private copy, and `libnvidia-egl-gbm.so.1`'s `DT_NEEDED libgbm.so.1` resolves to base. The bundle's own "LLVM-free" check (`nvidia-mkbundle.sh:127-135`) remains a good regression test for base `libgbm`.

---

## 5. Dependencies for the recommended configuration

| Dependency | Status | Notes |
|---|---|---|
| libdrm 2.4.134 | **vendor** (same repo) | build `-Damdgpu=enabled` (amd64), `-Dradeon`/`-Dvc4` optional (Mesa needs neither: r600 uses core libdrm, broadcom uapi is in `include/drm-uapi/`), `-Dintel=disabled` (only gallium i915 needs `libdrm_intel`, which pulls libpciaccess), nouveau, vmwgfx, freedreno, etnaviv, omap, exynos and tegra disabled. Carry the 3 patches (§6) |
| libglvnd 1.7.0 | **vendor** | needed for NVIDIA coexistence; **hits the OS-name problem too** (§7) |
| expat | **vendor**, or shim base | Mesa needs `expat` for driconf/xmlconfig (`meson.build:1838-1855`). Base has expat only as `libbsdxml` with `bsdxml.h` (`lib/libexpat/Makefile:4,8`); a `expat.pc` + `expat.h` shim over bsdxml would probably work **(inference)**. Do not rely on meson's wrap fallback (`subprojects/expat.wrap`), which downloads |
| zlib | **base** | `lib/libz` installs `zlib.pc` (`lib/libz/Makefile:78`) |
| zstd | base copy is private, so disable or vendor | — |
| libelf | **base** (elftoolchain, `libelf.h`/`gelf.h`, `lib/libelf/Makefile:72`) | radeonsi requires it (`meson.build:2148-2156`); found by `cc.find_library('elf')` if no `.pc` |
| threads, dl, rt | base | — |
| X client libs | **vendor** (X-client agent) | `x11`, `xext`, `x11-xcb`, `xcb` (+ `-randr -glx ≥1.8.1 -shm -dri3 ≥1.13 -present ≥1.13 -sync -xfixes`), `xshmfence ≥1.1`, `xxf86vm`, `glproto ≥1.4.14` (xorgproto); `xcb-keysyms` optional (`meson.build:2297-2380`) |
| wayland | **not needed** | — |
| LLVM 19.1.7 (host target ± AMDGPU) | **build-only** if statically linked | §3 |
| clang 19.1.7 libs, SPIRV-LLVM-Translator 19.1.x, SPIRV-Tools + SPIRV-Headers | **build-only, Intel drivers only** | §3.2 |
| glslang | build-only, **phase 2 only** (anv, radv, lavapipe BVH; `meson.build:735-744`) | latest 16.6.0 |
| libclc | **not needed** (only rusticl and microsoft-clc, `meson.build:984-991`) | FreeBSD's `libclc` build-deps on iris, crocus and v3d are stale for 26.2 |
| Vulkan-Loader | phase 2 | also what NVIDIA's `nvidia_icd.json` would need |
| Python ≥ 3.10 + mako ≥ 0.8 + PyYAML + packaging | build-only | `meson.build:1089-1146`. `ply` is not used in 26.2.5 (no `import ply` in the tree), even though FreeBSD ports lists it |
| meson ≥ 1.4.0, ninja, pkgconf | build-only | 1.7.0 only if Rust is enabled (not here) |
| bison + flex | build-only | `needs_flex_bison` (`meson.build:2189`); FreeBSD ports uses `USES=bison` |
| libdisplay-info, libva, libudev, valgrind, libunwind, lm_sensors, lua | not needed | disable |
| libepoxy | not Mesa's; XLibre needs it for glamor | X-server agent |

---

## 6. Inventory of nextbsd-ports patches

Dry-run results: **every patch below applies cleanly to Mesa 26.2.5 and 26.3.0-rc2 and to libdrm 2.4.134 and `main`**. None is upstream. "Origin" says whether it was inherited from FreeBSD ports at `e22698bc` or added by NextBSD.

### libdrm

| Patch | Origin | What it does | Keep? |
|---|---|---|---|
| `patch-xf86drm.c` (~170 lines) | **NextBSD** | adds platform-bus support on FreeBSD: a `get_sysctl_busid()` helper; `drmParseSubsystemType()` returns `DRM_BUS_PLATFORM` for a `platform:` busid; FreeBSD branches for `drmParseOFBusInfo`/`drmParseOFDeviceInfo` that read `hw.dri.N.busid` and `dev.<drv>.<unit>.%pnpinfo` `compat=` | **yes, mandatory for vc4/v3d** (otherwise `drmGetDevices2()` returns 0 and EGL/GBM fall back to llvmpipe). The **known defect** (renderD128 grouped under card0/vc4 by `id -= 128`) now matters: the Pi 5 has `card0`(vc4), `card1`(v3d) and `renderD128` (nextbsd-kernel-extensions#66 comment). Upstreamable after fixing that |
| `patch-libsync.h` | FreeBSD | `#define ETIME ETIMEDOUT` (FreeBSD has no `ETIME`; `sys/sys/errno.h` has only `ETIMEDOUT` 60) | yes |
| `patch-symbols-check.py` | FreeBSD | treats `FreeBSD` like Linux in the symbol test and ignores `__cxa_finalize` | yes, only for `meson test`; note that `platform.system()` returns `NextBSD`, so it needs `'NextBSD'` added too, or the OS-name decision from §7 |

### Mesa

| Patch | Origin | What it does | Needed for the recommended config? |
|---|---|---|---|
| `patch-meson.build`: `nextbsd` hunks (4 sites: `system_has_kms_drm`, `-mtls-dialect` skip, `_GNU_SOURCE`, `-Werror=thread-safety` skip) | **NextBSD** | makes meson treat `host_machine.system()=='nextbsd'` like `freebsd`. Without it, DRM/KMS is silently off and the build fails with "GBM only supports DRM/KMS platforms" | **yes**, or replace it with the machine-file approach in §7 |
| `patch-meson.build`: ppc64 `__builtin_altivec_vgbbd` hunk | FreeBSD | POWER8 probe fix | no (ppc only) |
| `patch-src_gallium_drivers_v3d_v3d__bufmgr.c` | **NextBSD** (`85c0450`, nextbsd#451) | turns `abort()` on a `V3D_MMAP_BO` or `mmap` failure into `return NULL`, because a renderonly scanout BO belongs to vc4 and modesetting with TearFree CPU-maps it | yes (arm64). Upstreamable in some form, but upstream may prefer a fix in the renderonly or modesetting path |
| `patch-src_gallium_drivers_v3d_v3d__resource.c` | **NextBSD** | handles a NULL map in `v3d_texture_subdata` | yes (companion to the one above) |
| `patch-src_gallium_drivers_v3d_v3d__screen.c` | **NextBSD** (`6201470`) | `caps->texture_barrier = false`, because on a tiler the barrier is a full flush and glamor's window-to-window CopyArea took 11.3 GPU jobs per copy (1690/s vs 13800/s) | yes (arm64). A policy change; upstream might prefer a glamor-side fix |
| `patch-userptr` (crocus, iris, hasvk, anv) | FreeBSD (FreeBSDDesktop/kms-drm#197) | retries `I915_GEM_USERPTR` with `I915_USERPTR_UNSYNCHRONIZED` on ENODEV, because drm-kmod's i915 lacks MMU-notifier userptr | yes (amd64 Intel). The upstream MR mesa!13162 is **closed, not merged** (gitlab API, updated 2026-04-22), so this is carried indefinitely |
| `patch-src_intel_common_xe_intel__gem.c` | FreeBSD | avoids a duplicate `case`, because FreeBSD has `CLOCK_BOOTTIME == CLOCK_MONOTONIC` (`sys/sys/_clock_id.h:85`) | yes: the xe backend is compiled into iris and anv regardless |
| `patch-include_renderdoc__app.h` | FreeBSD | defines `RENDERDOC_CC` on FreeBSD | yes (harmless build fix) |
| `patch-src_panfrost_perf_pan__perf.h` | FreeBSD | `CLOCK_MONOTONIC_RAW` → `_FAST` | no (panfrost not built) |
| `patch-src_vulkan_wsi_wsi__common__wayland.c` | FreeBSD | the same clock alias for Wayland WSI | no (no wayland) |
| `patch-src_gallium_drivers_llvmpipe_lp__rast__tri.c` | FreeBSD | `bool` vs altivec | no (ppc only) |
| `files/01-freebsd.conf` (driconf) | FreeBSD | disables `GLX_EXT_buffer_age` for `kwin_x11` on iris and crocus | optional; irrelevant to Gershwin |
| Makefile-level: add `v3d vc4` to the gallium list on aarch64 | **NextBSD** | — | becomes the `-Dgallium-drivers` list in §2.3 |

The README in nextbsd-ports lists only the first three NextBSD changes. The three v3d source patches came later (commits `85c0450` and `6201470`, 2026-09-12) and are not in `patches/overlay-vs-upstream.diff` (`grep '^+++'` shows only Makefiles, `patch-meson.build` and `pkg-plist`).

---

## 7. Risks and open questions

1. **The OS name is the biggest cross-cutting risk.** `uname -s` = `NextBSD` makes meson's `host_machine.system()` return `nextbsd`. Mesa has 55 `host_machine.system()` uses. **libglvnd 1.7.0 is affected too**: its x86_64 asm and TLS selection are `freebsd`-gated (`libglvnd/meson.build:49-56,149`), so it would take the error or `tsd` path on amd64. libdrm only rejects windows and darwin.
   - **Option A:** carry per-project patches. This is the approach the nextbsd-ports README calls "a long tail … forever".
   - **Option B (inference, needs testing):** drive every meson build in `nextbsd-xlibre` with a meson **cross file** that declares `[host_machine] system = 'freebsd'` (cpu_family per arch), even for native builds. That removes the Mesa meson patch and fixes libglvnd and every other meson project in the repo in one place.
   - **Option C:** make `uname -s` report FreeBSD, which is outside this repo.
2. **The Intel build-time toolchain.** iris and crocus are the most common hardware path, but they force clang + LLVMSPIRVLib + SPIRV-Tools into the build. Decide on approach (a) or (b) in §3.2. Option (b), a host-tools stage, keeps the target build lean.
3. **AMDGPU llvm-config component (§3.3).** Either build the AMDGPU target or carry the meson patch.
4. **Static LLVM in `libgallium`.** Verify RTTI matching (`-Dcpp_rtti=false`), that `LLVMRunPasses` resolves (the Passes library is reached via `lto`/`ipo`), and the final size. If a static link proves fragile, the fallback is a shared `libLLVM-19.so` in base, which is minimal but still a new base library.
5. **The amdgpu kernel floor.** 26.3 requires DRM 3.59; the drm-kmod 6.12 kext reports 3.61. Watch this on every Mesa bump. The same applies to iris and xe changes over time.
6. **The libdrm render-node mapping bug** (`id -= 128`) is masked today by a single render node. A second render-capable device (eGPU, virtio + vc4, or v3d + something) will mis-group nodes. Fix it before upstreaming.
7. **NVIDIA layout:** where `libEGL_nvidia` looks for `egl_external_platform.d` on FreeBSD builds is unverified. GLVND's vendor-JSON dirs are fixed at build time, so the activator must target base paths (§4.1). Decide whether base Mesa and GLVND live in `/usr` (base) and whether the activator changes to match.
8. **virgl 3D on the NextBSD virtio-gpu kext is untested.** The kext keeps `has_virgl_3d` paths but drops blob resources. Test it on QEMU `virtio-gpu-gl` before advertising it.
9. **v3d patches are policy.** `texture_barrier=false` and NULL-on-map-failure may be rejected upstream, so plan to carry them.
10. **There is no base toolchain on NextBSD** (nextbsd-ports README, "Building"). The Mesa build needs clang/C++17, Python + mako + PyYAML, meson, ninja, bison and flex on the build host. The CI host should presumably be FreeBSD 15.1 or a cross setup, not a NextBSD install. Deferred to the LLVM and layout agents.
11. **Vulkan (phase 2)** needs Vulkan-Loader and glslang. Zink, lavapipe and NVIDIA's Vulkan ICD all depend on that loader too.
12. **26.2 end of life.** 26.2.7 (2026-11-11) is the last release on the calendar, so expect to move to 26.3.x within about two months of standing up the repo.
