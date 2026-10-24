# E23: Display server & graphics stack — plan

Epic: [nextbsd/nextbsd#561](https://github.com/nextbsd/nextbsd/issues/561). Tickets are listed under "Tickets" below.

Scoped 2026-10-24 against FreeBSD `releng/15.1` (LLVM `llvmorg-19.1.7`, `cd708029e0b2`), Mesa 26.2.5,
libdrm 2.4.134, libglvnd 1.7.0 and XLibre `xlibre-xserver-25.2.2`.

Audits behind this plan (read-only, 2026-10-24):
1. [Mesa drivers and LLVM](E23-Audit-1-Mesa-Drivers-LLVM)
2. [A minimal LLVM](E23-Audit-2-Minimal-LLVM)
3. [XLibre and the X stack](E23-Audit-3-XLibre-X-Stack)
4. [Prior art and install layout](E23-Audit-4-Prior-Art-Layout)

## Goal

NextBSD ships a minimal X11 graphics stack **as part of base**, built from **pinned upstream source releases**
with NextBSD's patches:
- **no FreeBSD packages, no ports tree and no ports tools;**
- the LLVM it needs comes from NextBSD's own pinned toolchain.

**Scope** is the minimal set a desktop needs, the equivalent of these FreeBSD packages:
- the server: `xlibre-minimal`;
- input drivers: `evdev`, `joystick`, `keyboard`, `mouse`, `synaptics`, `vmmouse`;
- video drivers: `scfb`, `vesa`;
- `mesa-dri`;
- tools: `xdotool`, `xset`, `setxkbmap`, `xinput`.

(Taken from gershwin-desktop `targets/nextbsd/pkglist.txt`, which installs them from FreeBSD packages today.)
Not all of XLibre.

**Why:**
- **Size:**
  - From FreeBSD packages, that set is **2,454 MiB in 87 packages** on amd64; `llvm19` alone is 1,813 MiB.
  - Built from source into base it is **about 190–260 MiB** (roughly 50–75 MB compressed), estimated in audit 4.
- **Control:** every version is pinned.
- **arm64:** `xlibre-minimal` isn't in FreeBSD's arm64 package repo today, so the package route doesn't
  work there at all.
- **One stack:** NextBSD's own patches for the Raspberry Pi 5 (today in `nextbsd-ports`) and NVIDIA's GBM
  needs both get one home.

## Repos (maintainer's layout)

Each repo has one upstream family, builds in one pass against the published output of the one before it, and
is run by hand, in order ([rebuild policy](https://github.com/nextbsd/nextbsd-userland/wiki/E21-FreeBSD-Module-Kext-Conversion-Plan): no automatic downstream rebuilds).

```
nextbsd-toolchain   clang/lld + a tiny static LLVM (host + JIT) for llvmpipe, from pinned llvmorg-19.1.7
        │
nextbsd-xlibs       libdrm + the X client libraries
        │
nextbsd-mesa        Mesa only (+ libglvnd): GLX/EGL/GBM, DRI and Gallium drivers, llvmpipe
        │
nextbsd-xlibre      the XLibre server, input/video drivers, input stack, xkb, tools
```

- **nextbsd-toolchain** is the former `nextbsd-kernel-toolchain` (renamed 2026-10-24; its image is still
  `ghcr.io/nextbsd/nextbsd-kernel-toolchain` until the staged move), planned in
  [E22](https://github.com/nextbsd/nextbsd-userland/wiki/E22-Source-Split-Direction). It builds the compiler
  from pinned source here rather than installing an unpinned `clang-19` from apt.llvm.org.
- **nextbsd-xlibs** sits under both Mesa (GLX needs the X client libraries) and the server. That avoids a
  cycle between the Mesa and XLibre repos.
- **nextbsd-ports is retired:** its libdrm and Mesa patches move into nextbsd-xlibs and nextbsd-mesa.

## Ground rules

- **Pinned upstream sources only:** release tarball (or tag archive) plus SHA-256, with a patch series in the
  repo (`patches/`, provenance noted per patch). Upstream build systems (meson, autotools, CMake) are used
  as they are, never rewritten as hand-made makefiles: NetBSD did that, and its Mesa has been frozen at 21.3.7
  since 2022.
- **Upstream, not another BSD's tree (decided).** The sources are upstream XLibre, Mesa, libdrm and the X.Org
  libraries, not NetBSD's `xsrc` or OpenBSD's `xenocara`.
  - Both replace upstream build systems with their own makefiles: NetBSD's Mesa has been stuck at 21.3.7
    since 2022.
  - Both carry X.Org rather than XLibre.
  - xenocara is tied to OpenBSD's kernel (`wscons` input, privilege separation, `pledge`/`unveil`, its own DRM
    interfaces).

  They're used as references only. See "What we take from OpenBSD and NetBSD" below.
- Cross-built on the Linux runners against the FreeBSD base sysroot, the way nextbsd-contrib builds. Build
  tools live only in the CI container and never ship.
- **The only acceptance gate is existing CI passing as-is.** No new tests or markers. Agents open PRs and
  never merge, and never trigger nextbsd-pkg or the image builds.
- Identifiers are `org.nextbsd.*`. Prose says "NextBSD".

## What we take from OpenBSD and NetBSD

Both build X as part of base, so they're the closest prior art. We take **ideas and individual fixes**, not
their source trees. Details and sources: [audit 4](E23-Audit-4-Prior-Art-Layout), sections 1.3 and 1.4.

### From OpenBSD (`xenocara`, X in base under `/usr/X11R6`)

| Take | What OpenBSD does | Where it lands here |
|---|---|---|
| **Mesa's LLVM comes from the system compiler's LLVM release** | Since 2019, a `libLLVM` built from the same LLVM as base clang, bumped in lockstep (19.1.7 in 2025-06, 21.1.6 in 2026-05) | P0, D2: the tiny LLVM is built from the same pinned `llvmorg-19.1.7` as nextbsd-toolchain's clang |
| **Trim LLVM to the native target** (AMDGPU only where needed) | Native + AMDGPU only | D3 (host target only), D8 (no AMDGPU: ACO plus a meson patch) |
| **MCJIT for llvmpipe** | `-DGALLIVM_USE_ORCJIT=0` | D3's component list (`mcjit`, no ORC) |
| **llvmpipe wherever LLVM exists; softpipe always** | llvmpipe built on every LLVM arch; softpipe/`swrast_kms` always | D6: `llvmpipe` + `softpipe` on both arches |
| **Don't ship LLVM's static archives** | Not installing them "saves ~85MB in /usr" | D3: the static LLVM lives only in the build sysroot and is linked into Mesa; nothing LLVM ships on its own |
| **One X, in base, in one prefix, with nothing else shipping a second copy** | Ports build against `/usr/X11R6`; no second libX11 or Mesa | D4 (`/usr/X11`), D14 (pkg treats base as providing the stack) |
| **Optional sets** | `xbase`, `xserv`, `xfont`, `xshare` installed separately | D13: one package per repo, which can be left off |
| **Thin wrappers around upstream builds** | Most components use their own autoconf via a small `Makefile.bsd-wrapper` | Each repo's `build-*.sh` calls upstream meson/autotools/CMake with NextBSD's options |
| **Individual fixes** | Patches in its tree where they apply to us | Candidates for `patches/`, with provenance |

**Not taken from OpenBSD:**
- **Hand-written makefiles for Mesa** (`lib/mesa/mk/`, one directory per internal library). Each Mesa merge
  costs ongoing effort; we use Mesa's meson.
- **Renumbered sonames** (`libGL.so.19.2`). They would break the FreeBSD programs NextBSD must run; we
  keep upstream's.
- **No GLVND.** NVIDIA needs GLVND, so we build it (D6).
- **OpenBSD-kernel specifics:** `wscons` input, the privilege-separated server, `pledge`/`unveil`, its DRM
  interfaces.
- **X.Org's server.** We use XLibre.

### From NetBSD (`xsrc`, X in base under `/usr/X11R7`)

| Take | What NetBSD does | Where it lands here |
|---|---|---|
| **Vendor imports: upstream unmodified, NextBSD changes separate** | Each component lands as "initial import of libX11-1.8.14", then a merge; trees sit unmodified in `dist/` | Ground rules: pinned tarball + SHA-256 in `sources.lock`, NextBSD changes only in `patches/`. The same pattern as the E22 sync script and skill |
| **Pinned by what was imported** | The version is whatever tarball was imported, no floating fetch | `sources.lock` per repo; bumping is a deliberate change |
| **Only the LLVM libraries Mesa needs, linked statically into Mesa** | `MKLLVMRT` builds core, JIT, codegen and native only, linked statically into `gallium_dri.so` | D3: the same choice |
| **X can be left out of an install** | `MKX11` and separate sets | D13 |

**Not taken from NetBSD:**
- **Reach-over makefiles** in place of upstream builds. That's the likely reason NetBSD's Mesa has been stuck
  at **21.3.7 since 2022** while its libraries are current. We never rewrite upstream build systems.
- **Its own soname numbering** (`libX11.so.7.1`, `libGL.so.3.0`). Same reason as OpenBSD.
- **Two X stacks to choose between.** pkgsrc's `X11_TYPE=native` vs `modular` has been argued over for
  years. We pick one answer, base X (D14).
- **Moving the prefix later.** A prefix change to `/usr/X11R7` broke NetBSD's native builds (PR 54964).
  `/usr/X11` is chosen once and doesn't move.

## Key decisions (defaults unless the maintainer says otherwise)

| # | Decision | Default |
|---|---|---|
| D1 | How nextbsd-toolchain builds LLVM | **Decided: CMake build of upstream `llvmorg-19.1.7`**, the exact revision FreeBSD 15.1 imported. One build gives clang/lld (replacing apt's unpinned `clang-19`) and the tiny LLVM. The alternative, FreeBSD's `make.py --bootstrap-toolchain`, is marked "experimental and not recommended" on Linux, and can't produce the tiny LLVM because FreeBSD strips LLVM's CMake files. FreeBSD's two local LLVM patches (objcopy, PowerPC) are applied if needed |
| D2 | LLVM pin | **19** (decided): `llvmorg-19.1.7` while NextBSD stays on `releng/15.1`. Newer clang comes later via nextbsd-toolchain as source |
| D3 | Shared or static LLVM | **Static, linked into Mesa's `libgallium`** (as XQuartz and NetBSD do). No `libLLVM.so` ships. Host target only, components `core bitwriter engine executionengine mcjit mcdisassembler scalaropts transformutils instcombine native`. A shared library (as OpenBSD does) only if a second Mesa library needs LLVM (lavapipe, phase 2) |
| D4 | Install prefix | **Decided: `/usr/X11`**, Apple's location when X shipped with the OS. `/usr/local` collides with FreeBSD packages. Upstream sonames are kept (`libX11.so.6`, `libGL.so.1`, `libdrm.so.2`). `/usr/X11/lib` comes before `/usr/local/lib` in ldconfig hints. Mesa's DRI, GBM and GLVND paths are absolute, so a FreeBSD Mesa in `/usr/local` can't mix in. Fonts, if any, go in `/System/Library/Fonts`; launchd jobs are `org.nextbsd.*` |
| D5 | Versions | Mesa **26.2.5**, moving to 26.3.x around 26.3.1 (26.2 ends with 26.2.7 on 2026-11-11). libdrm **2.4.134**, libglvnd **1.7.0**, XLibre **`xlibre-xserver-25.2.2`** (fallback 25.1.9, what FreeBSD runs today). Drivers at their 25.0.x tags |
| D6 | Mesa drivers, phase 1 | **amd64:** `iris`, `crocus`, `radeonsi` (ACO, `-Damd-use-llvm=false`), `r600`, `virgl`, `llvmpipe`, `softpipe`. **arm64:** `v3d`, `vc4`, `virgl`, `llvmpipe`, `softpipe`. Config: `-Dplatforms=x11 -Dglx=dri -Degl=enabled -Dgbm=enabled -Dglvnd=enabled`. No nouveau (drm-kmod has no kernel driver). Vulkan (anv, radv, v3dv), lavapipe and zink are phase 2 |
| D7 | Intel's build-time compiler needs | iris and crocus need clang, SPIRV-LLVM-Translator 19.1.x and SPIRV-Tools **on the build host** to compile Intel's internal shaders (`mesa_clc`). Nothing ships. nextbsd-toolchain provides them at the same 19.1.7 pin. If that slips, phase 1 can drop iris and crocus and Intel falls back to llvmpipe |
| D8 | radeonsi and the AMDGPU LLVM component | meson still demands LLVM's `amdgpu` component even with ACO. **Default: a one-line meson patch** (in nextbsd-mesa's `patches/`) rather than building the AMDGPU target |
| D9 | XLibre build options | **modesetting with glamor on** (it needs Mesa's GBM); `scfb` and `vesa` kept as unaccelerated fallbacks. `vesa` and `vmmouse` are amd64 only |
| D10 | Input | `libinput` is required (the Mouse settings use libinput properties), so a `libudev` provider is too. **Phase 1: ship `libudev-devd` 0.7.0 unmodified**; devices are seen when X starts, as today. **Later: hotplug through IOKit** (nextbsd#482), either a relay daemon or an IOKit-native libudev in nextbsd-userland. Also `mtdev`, `libevdev`, `libinput` (libwacom and lua off), and a `kern.evdev.rcpt_mask` policy |
| D11 | FreeBSD patches from ports | Allowed as patch files with provenance: 8 for the server, the mouse, keyboard and synaptics driver patches, and the nextbsd-ports libdrm/Mesa patches (platform bus, meson OS name, three v3d, Intel userptr fallback, `CLOCK_BOOTTIME`, RenderDoc header). The PowerPC, panfrost and Wayland ones are dropped. Each is offered upstream to X11Libre or Mesa where it makes sense |
| D12 | The `nextbsd` OS name | meson cross files declare `system = 'freebsd'`, so Mesa's and libglvnd's FreeBSD paths apply. To be confirmed in P1 |
| D13 | Packaging | One package per repo: `NextBSD-xlibs`, `NextBSD-mesa`, `NextBSD-xlibre`. **Open:** whether `NextBSD-everything` includes them. Including X brings back the image-size and live-ISO memory concerns that removed it before |
| D14 | pkg must see base as providing the stack | Otherwise any X program from a user-added FreeBSD repo installs a second stack (`libX11`, `mesa-libs`, `llvm19`) into `/usr/local`. Needs a design in nextbsd-pkg (e.g. `NextBSD-*` packages declaring `provides` for the shared libraries) |
| D15 | NVIDIA | The NVIDIA bundle stops carrying `libgbm.so.1` and depends on `NextBSD-mesa`. The GBM backend path includes NVIDIA's backend location, NVIDIA's EGL vendor JSON goes in a GLVND search directory, and `nvidia-activate.sh` targets `/usr/X11` instead of `/usr/local`. This unblocks [nextbsd#547](https://github.com/nextbsd/nextbsd/issues/547) |

## Tickets

Epic: [nextbsd/nextbsd#561](https://github.com/nextbsd/nextbsd/issues/561) (20 sub-issues, 2026-10-24). Tickets for nextbsd-xlibs,
nextbsd-mesa and nextbsd-xlibre are filed in nextbsd/nextbsd until the maintainer creates those repos, then
transferred.

| Step | What | Ticket |
|---|---|---|
| 1 | clang/lld from upstream 19.1.7 (CMake) | [nextbsd-toolchain#10](https://github.com/nextbsd/nextbsd-toolchain/issues/10) |
| 1 | Host build tools for Intel (`mesa_clc`) | [nextbsd-toolchain#11](https://github.com/nextbsd/nextbsd-toolchain/issues/11) |
| 2 | Tiny static LLVM for llvmpipe | [nextbsd-toolchain#12](https://github.com/nextbsd/nextbsd-toolchain/issues/12) |
| 3 | meson/cmake/autotools in the image | [nextbsd-toolchain#13](https://github.com/nextbsd/nextbsd-toolchain/issues/13) |
| 4 | nextbsd-xlibs scaffold | [nextbsd-xlibs#1](https://github.com/nextbsd/nextbsd-xlibs/issues/1) |
| 5 | libdrm 2.4.134 + render-node fix | [nextbsd-xlibs#2](https://github.com/nextbsd/nextbsd-xlibs/issues/2) |
| 6 | X client libraries | [nextbsd-xlibs#3](https://github.com/nextbsd/nextbsd-xlibs/issues/3) |
| 7–8 | nextbsd-mesa: libglvnd + Mesa 26.2.5 | [nextbsd-mesa#1](https://github.com/nextbsd/nextbsd-mesa/issues/1) |
| 9 | nextbsd-xlibre scaffold, server-support libs, xkb | [nextbsd-xlibre#1](https://github.com/nextbsd/nextbsd-xlibre/issues/1) |
| 10 | Input stack + evdev policy | [nextbsd-xlibre#2](https://github.com/nextbsd/nextbsd-xlibre/issues/2) (related: [nextbsd#482](https://github.com/nextbsd/nextbsd/issues/482)) |
| 11 | XLibre server 25.2.2 | [nextbsd-xlibre#3](https://github.com/nextbsd/nextbsd-xlibre/issues/3) |
| 12 | Input and video drivers | [nextbsd-xlibre#4](https://github.com/nextbsd/nextbsd-xlibre/issues/4) |
| 13 | Tools | [nextbsd-xlibre#5](https://github.com/nextbsd/nextbsd-xlibre/issues/5) |
| 14 | NextBSD-xlibs/-mesa/-xlibre packages | [nextbsd-pkg#25](https://github.com/nextbsd/nextbsd-pkg/issues/25) |
| 14 (D14) | Base provides the X stack to pkg | [nextbsd-pkg#26](https://github.com/nextbsd/nextbsd-pkg/issues/26) |
| 15 | `/usr/X11` ldconfig hints and paths | [nextbsd-overlays#22](https://github.com/nextbsd/nextbsd-overlays/issues/22) |
| 16 | NextBSD-everything decision | [nextbsd#571](https://github.com/nextbsd/nextbsd/issues/571) |
| 17 | NVIDIA drops its bundled `libgbm` | [nextbsd-kernel-extensions-nvidia#2](https://github.com/nextbsd/nextbsd-kernel-extensions-nvidia/issues/2) |
| 18 | Retire nextbsd-ports | [nextbsd#572](https://github.com/nextbsd/nextbsd/issues/572) |
| Later | Vulkan, lavapipe, zink | [nextbsd-mesa#2](https://github.com/nextbsd/nextbsd-mesa/issues/2) |

## Required to close this epic

Besides its own tickets, this epic closes only when this E15 ticket is done (maintainer, 2026-10-24):

- [nextbsd-userland#451](https://github.com/nextbsd/nextbsd-userland/issues/451): a `squashfs.fs` filesystem bundle, so squashfs images mount under `/Volumes` through `diskarbitrationd` and Workspace asks DiskArbitration instead of running `squashfuse` itself. It depends on the E15 DiskArbitration tickets (nextbsd-userland#192, #194, #195, #197, #198) and on nextbsd-gershwin-support#3. The epic issue lists it as a blocker.

## Phases

### P0 — toolchain (nextbsd-toolchain)
1. Build upstream `llvmorg-19.1.7` with CMake in the toolchain image: clang and lld as the cross compiler
   (replacing apt's unpinned `clang-19`), plus the host build tools Mesa needs (clang for `mesa_clc`;
   SPIRV-LLVM-Translator 19.1.x and SPIRV-Tools at matching pins).
2. Build the tiny static LLVM (D3) for amd64 and arm64 against the FreeBSD base sysroot, as a job after
   that sysroot is published. Publish the static libraries and headers plus a generated `llvm-config` (or
   Mesa binary-wrap description) for nextbsd-mesa to consume. Don't use LLVM's own cross-built
   `llvm-config`, which reports the Linux build.
3. Add the meson/cmake/autotools/pkgconf/util-macros build tools to the image.

### P1 — nextbsd-xlibs
4. Create the repo: a `build-xlibs.sh` modelled on nextbsd-contrib's `build-contrib.sh`, with `sources.lock`
   (URL, version, SHA-256 per component), `patches/`, the meson cross files (D12) and autotools `--host`
   builds.
5. libdrm 2.4.134 with the nextbsd-ports patches. **Fix the render-node assignment bug** found by audit 1:
   the patch gives `renderD128` to the display device instead of v3d, which is masked today only because the
   Pi 5 has one render node.
6. The X client libraries in build order (audit 3), plus `libXtst`, `libXinerama`, `libxkbcommon` and
   `libXmu`/`libXt`/`libSM`/`libICE` for the tools.
   **Added for GNUstep (E24, [nextbsd#574](https://github.com/nextbsd/nextbsd/issues/574)):** `xcb-util`,
   `xcb-util-wm`, `xcb-util-cursor`, `libXcomposite`, `libXft` (with freetype and fontconfig).

### P2 — nextbsd-mesa
7. libglvnd 1.7.0 and Mesa 26.2.5 with D6–D8 and the nextbsd-ports Mesa patches, linked statically against
   P0's LLVM, installed to `/usr/X11` (D4).
8. Check both arches: software GL (`softpipe`, `llvmpipe`) and the KMS drivers' DRI modules build. CI covers
   the build only; hardware checks are manual.

### P3 — nextbsd-xlibre
9. Server-support libraries (incl. `epoll-shim`, `pixman`, `libepoxy`, `libxcvt`), xkb data and `xkbcomp`.
10. The input stack (D10): `libudev-devd`, `mtdev`, `libevdev`, `libinput`.
11. The XLibre server 25.2.2 (modesetting + glamor, D9) with the FreeBSD server patches (D11).
12. Drivers: input `libinput`, `evdev`, `joystick`, `keyboard`, `mouse`, `synaptics`, `vmmouse` (amd64);
    video `scfb`, `vesa` (amd64). Each driver is an `autoreconf` build of its 25.0.x tag.
13. Tools: `xinit`, `xauth`, `xset`, `setxkbmap`, `xinput`, and `xrandr` (added for E24). `xdotool` moved to E24's
    nextbsd-gershwin-support, since only Gershwin uses it and it isn't an X.Org program.

### P4 — packaging and integration
14. nextbsd-pkg packages `NextBSD-xlibs`, `NextBSD-mesa` and `NextBSD-xlibre` per arch (D13), and solves D14.
15. ldconfig hints and paths for `/usr/X11` in nextbsd-overlays (or the packages), plus the evdev sysctl
    policy.
16. Decide D13's `NextBSD-everything` question with measured sizes.

### P5 — NVIDIA (unblocks nextbsd#547)
17. The NVIDIA repo drops its bundled `libgbm.so.1` and depends on `NextBSD-mesa`. Apply D15's paths, then
    resume the NVIDIA split ([E21](https://github.com/nextbsd/nextbsd-userland/wiki/E21-FreeBSD-Module-Kext-Conversion-Plan) N1–N4).

### P6 — retire nextbsd-ports
18. Once P1 and P2 carry its patches, archive `nextbsd-ports`. The E22 table marks it TBD today.

### Later (phase 2)
- Vulkan (anv, radv, v3dv) with the Vulkan loader and glslang; lavapipe and zink. These may justify a
  shared `libLLVM` (D3).
- Input hotplug through IOKit (D10, nextbsd#482).
- Mesa 26.3.x.

## Risks

1. **Input hotplug:** `libudev-devd` takes hotplug from `devd`, which NextBSD removed. Phase 1 only sees
   devices at X start. Doing it properly needs new NextBSD code.
2. **The `nextbsd` OS name** may break meson checks in Mesa and libglvnd (and their FreeBSD-only assembly
   and thread-storage choices) if the cross-file workaround (D12) doesn't hold.
3. **Intel needs clang and SPIR-V tools at build time** (D7), which ties nextbsd-mesa's build to P0's tools.
4. **About 30 autotools cross-builds**, against 5 components in nextbsd-contrib today.
5. **Duplicate stacks:** without D14, user-installed X programs bring a second `libX11` and `mesa-libs` into
   `/usr/local`, and the hard-coded `/usr/local/bin/X` and NVIDIA module links must move to `/usr/X11`.
6. **LLVM version drift:** FreeBSD `stable/15` is on LLVM 21. Staying on `releng/15.1` keeps 19 (D2); a later
   move must bump the toolchain and Mesa together.
7. **The static LLVM link and virgl 3D on the NextBSD virtio-gpu kext** are untested, and the sizes and build
   times are estimates.

## Not doing

- FreeBSD packages, the ports tree or ports tools as build input. The ports Makefiles are read only as a
  reference.
- All of XLibre. Only the minimal set above.
- Hand-written makefiles in place of upstream build systems.
- LLVM 21, or apt-provided compilers.
