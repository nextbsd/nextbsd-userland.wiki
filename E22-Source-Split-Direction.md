# E22: splitting `freebsd-src` into NextBSD's own repos — direction

**Status: direction only.** Placeholder epic: [nextbsd/nextbsd#560](https://github.com/nextbsd/nextbsd/issues/560), no sub-issues until the audits are done. This page records the target
so that [E21 (FreeBSD module → kext conversion)](E21-FreeBSD-Module-Kext-Conversion-Plan) builds
toward it. E21's [constraints from E22](E21-FreeBSD-Module-Kext-Conversion-Plan#constraints-from-the-source-split-e22)
section lists what that means in practice. E22 starts after E21's plan is settled, with the usual
process: several audits, a plan on this wiki, then the epic and tickets.

## Every repo: today, future and action

Every repo in the `nextbsd` org, as of 2026-10-24. "Pending" marks something not decided yet.

| Repo | Today | Future | Action |
|---|---|---|---|
| **freebsd-src** | Fork of `freebsd/freebsd-src` (`releng/15.1`), synced daily; everything builds from it | — | **Goes away** (E22). Each repo syncs its own paths straight from upstream FreeBSD |
| **nextbsd-kernel** | Kernel patches, config and build workflow, applied to `freebsd-src` | The kernel source itself: core, VM, VFS, network core, compiled-in drivers, Mach and IOKit. Publishes the kernel SDK | **Publishes a kernel SDK** (E21); **imports the kernel source** (E22) |
| **nextbsd-kernel-extensions** | Builds the whole FreeBSD module tree, but ships only graphics kexts (drm-kmod, NVIDIA) plus IntelWiFi and IntelEthernet | A brand-new repo: every FreeBSD-derived kext (drivers, filesystems, protocols), one directory per kext, with each kext's source in its directory | **Renamed to `-graphics`, then re-created new** (E21); **imports module source** (E22) |
| **nextbsd-kernel-extensions-graphics** | Doesn't exist | The graphics kexts (drm-kmod), with the graphics driver source | **New, by renaming today's nextbsd-kernel-extensions** (E21); **imports graphics source** (E22) |
| **nextbsd-kernel-extensions-nvidia** | Doesn't exist (NVIDIA builds as a job in today's nextbsd-kernel-extensions) | The NVIDIA kexts, kept apart because they are proprietary | **New, split out first** (E21, before anything else): takes over the NVIDIA build, built against the published graphics kexts |
| **drm-kmod** | Fork of `freebsd/drm-kmod` | Pending | **Pending** (E22): moves into the graphics repo, or stays as its import source |
| **nextbsd-toolchain** (renamed from nextbsd-kernel-toolchain, 2026-10-24; image still `ghcr.io/nextbsd/nextbsd-kernel-toolchain`) | Containers that bake a full `freebsd-src` checkout. The compiler is **not** built from it: the image installs `clang-19`/`lld-19` from apt.llvm.org (the `llvm-toolchain-noble-19` channel, so an unpinned 19.x point release), passed to `make.py` as `CROSS_BINDIR` | `nextbsd-toolchain`: builds `llvm-project` itself at a pinned tag (matching base: `llvmorg-19.1.7` for 15.1), for every repo. The same build also produces the tiny runtime `libLLVM` for Mesa's llvmpipe | **Renamed to `nextbsd-toolchain`** (done 2026-10-24; the image name moves later, E23) |
| **nextbsd-freebsd-compat** | Scripts only (146 KB) that build the FreeBSD base set (libc, libraries, PAM, command suites) from `/usr/src` | Pending | **Pending** (E22): retired, with its source going into nextbsd-contrib (leading candidate), or renamed to hold the source itself |
| **nextbsd-contrib** | Third-party programs in base: sudo, zsh, pico, built from source | Code from other projects shipped in base: sudo, zsh, pico, pkg, and probably the FreeBSD base set | **Absorbs pkg's source** ([pkg design](https://github.com/nextbsd/nextbsd-pkg/wiki/NextBSD-pkg-only-from-NextBSD), before E21). **Pending:** the FreeBSD base set (E22, leading candidate) |
| **nextbsd-gnustep-support** | Doesn't exist | Libraries GNUstep needs: image formats, GnuTLS, cairo, sound, SQLite, flite, FFmpeg | **New** ([E24](E24-GNUstep-Gershwin-Requirements-Direction)) |
| **nextbsd-printing-support** | Doesn't exist | Apple's CUPS 2.3.4, later filters and drivers | **New** ([E24](E24-GNUstep-Gershwin-Requirements-Direction)) |
| **nextbsd-gershwin-support** | Doesn't exist | What only Gershwin uses: wget, xdotool, lcms2 | **New** ([E24](E24-GNUstep-Gershwin-Requirements-Direction)) |
| **nextbsd-pkg** | The packaging pipeline: turns the component repos' artifacts into packages and publishes the NextBSD flat repo | The same pipeline, also packaging the new FreeBSD kexts and the renamed graphics kexts, with a kernel build-ID check | **Extended** (E21); packages NextBSD's own pkg built by nextbsd-contrib. Stays a pipeline. A rename (e.g. `nextbsd-pkg-repo`) only after the repo URL stops depending on the repo name |
| **nextbsd-userland** | The Darwin system layer: Mach, launchd, configd, CoreFoundation, IOKit, kext_tools and the daemons | The same, plus kextd serving KextManager, by-name kext loading, and the filesystem kext loader | **Extended** (E21); keeps its name as the Darwin userland |
| **nextbsd** | Meta repo: issues and epics, the board, the wiki, `build.sh` (IMG and ISO assembly) | The same; `build.sh` fetches the renamed graphics kexts and the new FreeBSD kexts | **Updated** (E21): new fetch sources |
| **nextbsd-overlays** | Seed-once, admin-owned config (`/etc`, the loader fragment) | The same | Unchanged |
| **nextbsd-ci** | Shared CI: the QEMU/expect boot harness, the marker manifest, reusable boot-test actions | The same | Unchanged |
| **nextbsd-ports** | FreeBSD ports overlay: patched libdrm and Mesa for VideoCore (Raspberry Pi) | — | **Retired** (2026-10-26, [nextbsd#572](https://github.com/nextbsd/nextbsd/issues/572)): its Mesa patches are in nextbsd-mesa (0001, 0003–0008) and its libdrm patches in nextbsd-displayserver-support (libdrm 0001–0003). The rest (llvmpipe POWER8, panfrost, Vulkan Wayland WSI, libdrm `symbols-check.py`) don't apply to NextBSD. Archiving the repo is a maintainer action |
| **nextbsd-xlibs** | Doesn't exist | libdrm and the X client libraries, from pinned upstream source, in `/usr/X11` | **New** ([E23](E23-Display-Server-Graphics-Stack-Plan)) |
| **nextbsd-mesa** | Doesn't exist | Mesa (+ libglvnd) from pinned upstream source, in `/usr/X11`, with llvmpipe linked against nextbsd-toolchain's tiny LLVM | **New** ([E23](E23-Display-Server-Graphics-Stack-Plan)) |
| **nextbsd-xlibre** | Doesn't exist | The minimal XLibre server, input and video drivers, input stack, xkb and tools, in `/usr/X11` | **New** ([E23](E23-Display-Server-Graphics-Stack-Plan)) |
| **nextbsd.github.io** | The website | The same | Unchanged |

## Goal

Replace `freebsd-src` altogether. Each NextBSD repo holds only the source for its own part, unlike
FreeBSD's single tree. This is Apple's layout (`xnu`, then one project per kext, Libc, and so on),
not packaging wrappers around a FreeBSD build.

## Today

Everything flows from one fork, `nextbsd/freebsd-src` (`releng/15.1`, synced daily):

- **nextbsd-toolchain** (renamed from nextbsd-kernel-toolchain) bakes a full checkout into a container. The compiler comes from
  apt.llvm.org (`clang-19`/`lld-19`, an unpinned 19.x point release), not from `freebsd-src`. FreeBSD's
  `contrib/llvm-project` is stripped of its CMake files, so only FreeBSD's own build can compile it.
  The kernel and module builds run in that container.
- **nextbsd-kernel** patches and builds the kernel from it.
- **nextbsd-kernel-extensions** builds the modules from it (E21 changes how).
- **nextbsd-freebsd-compat** holds only scripts (146 KB). They build the FreeBSD base set (libc,
  libraries, PAM, command suites) from `/usr/src`.
- **drm-kmod** is a separate fork in the org; **nextbsd-contrib** holds sudo, zsh and pico.

## Target repos

| Repo | Holds |
|---|---|
| **nextbsd-toolchain** (renamed 2026-10-24) | The compiler toolchain for every repo, not only the kernel. Pins and builds upstream `llvm-project` at a release tag (today the compiler is an unpinned apt.llvm.org `clang-19`), holding NextBSD's patches and build files rather than all of LLVM (Apple keeps a full fork, `apple/llvm-project`; to decide in E22). Also builds the tiny runtime `libLLVM` for Mesa's llvmpipe from the same pin |
| **nextbsd-kernel** | The kernel source only: core, VM, VFS, network core, the drivers and filesystems kept compiled in, Mach and IOKit. Publishes the kernel SDK |
| **nextbsd-kernel-extensions** | The source of every FreeBSD-derived driver, filesystem and protocol shipped as a kext, one directory per kext |
| **nextbsd-kernel-extensions-graphics** | The graphics driver source. The existing `drm-kmod` fork either moves in or becomes the import source |
| **The FreeBSD base repo** (today nextbsd-freebsd-compat; leading candidate: **merge into nextbsd-contrib**) | The FreeBSD-derived base source it builds today from `/usr/src`: libc, libraries, PAM, command suites. It can't be called "userland": **nextbsd-userland** is already the Darwin userland (launchd, configd, IOKit and so on) and keeps that name. **nextbsd-contrib** fits FreeBSD's own meaning of `contrib/`, code taken from other projects and shipped in base, which is what this set is from NextBSD's point of view. It already holds sudo, zsh and pico. The alternative is a renamed nextbsd-freebsd-compat |
| ~~nextbsd/freebsd-src~~ | **Goes away.** Each repo's sync script imports straight from upstream FreeBSD (`freebsd/freebsd-src` at the pinned release tag), so there is no fork to keep |

## Upstream path ownership and syncing

- **Each repo owns a list of upstream paths,** committed as `upstream-paths.txt`:
  - nextbsd-kernel: `sys/kern`, `sys/vm`, `sys/sys`, the compiled-in drivers and so on;
  - nextbsd-kernel-extensions: the directories its kexts build from;
  - the FreeBSD base repo: `lib/...`, `bin/...`, `usr.bin/...`;
  - the toolchain: `contrib/llvm-project` or upstream `llvm-project`.
- **The lists never overlap,** so no file lives in two repos. Shared kernel headers belong to
  nextbsd-kernel and reach the others through the kernel SDK.
- **Moving a module** between "compiled into the kernel" and "kext" moves its paths from one list to
  the other.
- **Sync in two layers:**
  - **A plain sync script** fetches the pinned release tag from upstream `freebsd/freebsd-src`, takes only that
    repo's paths, and imports them as a vendor update (`git subtree` or a vendor branch), leaving the
    result on a branch. CI can run it on a schedule.
  - **A per-repo skill** runs the script, resolves conflicts where NextBSD has changed upstream code,
    checks whether the update changes an interface other repos depend on (such as the kernel SDK),
    and opens a PR describing what came in. CI as-is is the gate; agents never merge.

## Likely order

1. **Toolchain:** everything else builds with it.
2. **Kernel:** shed what it doesn't build, and own its paths.
3. **Extensions and graphics:** behind E21's SDK boundary, move each kext's source into its
   directory.
4. **FreeBSD base set:** import into the FreeBSD base repo (nextbsd-contrib, or a renamed
   nextbsd-freebsd-compat).
5. **`nextbsd/freebsd-src`:** retired once nothing builds from it, along with its daily sync.

## Open questions for E22's audits

- The FreeBSD base repo: merge into **nextbsd-contrib** (leading candidate) or rename
  nextbsd-freebsd-compat. If merged:
  - one upstream path list and sync script per source (FreeBSD, sudo, zsh, pico);
  - the packages can stay separate (`NextBSD-contrib`, `NextBSD-freebsd-compat`) even though they share a repo.

  The name must not include "userland". Also to decide: one repo, or Apple-style per-project repos.
- Toolchain: a full `llvm-project` fork, or pinned upstream plus patches. Whether the userland builds
  move onto the same toolchain image.
- How the vendor import is done (`git subtree`, vendor branches, or a scripted copy plus provenance
  file), and how history is kept.
- How security fixes are tracked across repos once they no longer share one tree.
- Prior art: how Apple and PureDarwin split their sources and track upstreams.

We should also make src packages for every project that get installed to /usr/src if installed, and have a nextbsd-everything-src or something to that effect.  
