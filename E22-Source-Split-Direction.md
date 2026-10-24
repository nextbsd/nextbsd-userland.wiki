# E22: splitting `freebsd-src` into NextBSD's own repos — direction

**Status: direction only.** Neither the audits nor the epic exist yet. This page records the target
so that [E21 (FreeBSD module → kext conversion)](E21-FreeBSD-Module-Kext-Conversion-Plan) builds
toward it. E21's [constraints from E22](E21-FreeBSD-Module-Kext-Conversion-Plan#constraints-from-the-source-split-e22)
section lists what that means in practice. E22 starts after E21's plan is settled, with the usual
process: several audits, a plan on this wiki, then the epic and tickets.

## Every repo, before and after

Every repo in the `nextbsd` org, as of 2026-10-24. **Bold** marks a change. "Pending" marks something
not decided yet.

| Repo | Today | After E21 (kext conversion) | After E22 (source split) |
|---|---|---|---|
| **nextbsd** | Meta repo: issues and epics, the board, the wiki, `build.sh` (IMG and ISO assembly) | Unchanged; `build.sh` fetches the renamed graphics kexts and the new FreeBSD kexts | Unchanged |
| **nextbsd-userland** | The Darwin system layer: Mach, launchd, configd, CoreFoundation, IOKit, kext_tools and the daemons | **kextd serves KextManager**, by-name kext loading, the filesystem kext loader | Unchanged; keeps its name as the Darwin userland |
| **nextbsd-kernel** | Kernel patches, config and build workflow, applied to `freebsd-src` | **Publishes a kernel SDK** (headers, config headers, exported symbols, build ID); em and net80211 compiled in | **Holds the kernel source itself** (core, VM, VFS, network core, compiled-in drivers, Mach and IOKit); no `freebsd-src` |
| **nextbsd-kernel-extensions** | Builds the whole FreeBSD module tree, but ships only graphics kexts (drm-kmod, NVIDIA) plus IntelWiFi and IntelEthernet | **Renamed to `nextbsd-kernel-extensions-graphics`.** Then a **brand-new `nextbsd-kernel-extensions`** builds every FreeBSD-derived kext from `freebsd-src` against the SDK, one directory per kext | **Holds the module source** (drivers, filesystems, protocols) in each kext's directory |
| **nextbsd-kernel-extensions-graphics** | Doesn't exist | **The renamed repo:** drm-kmod and NVIDIA kexts (NVIDIA as its own workflow) | **Holds the graphics driver source** |
| **drm-kmod** | Fork of `freebsd/drm-kmod` | Unchanged; the graphics repo builds from it | **Pending:** moves into the graphics repo, or stays as its import source |
| **nextbsd-freebsd-compat** | Scripts only (146 KB) that build the FreeBSD base set (libc, libraries, PAM, command suites) from `/usr/src` | Unchanged | **Pending:** its source moves into nextbsd-contrib and this repo is retired (leading candidate), or it is renamed and holds the source itself |
| **nextbsd-contrib** | Third-party programs in base: sudo, zsh, pico, built from source | **Pending:** pkg's source, if it goes here ([pkg design](https://github.com/nextbsd/nextbsd-pkg/wiki/NextBSD-pkg-only-from-NextBSD)) | **Leading candidate:** also holds the FreeBSD base set source |
| **freebsd-src** | Fork of `freebsd/freebsd-src` (`releng/15.1`), synced daily; everything builds from it | Still used (through the toolchain image) | **Goes away.** Each repo syncs its own paths from upstream FreeBSD |
| **nextbsd-kernel-toolchain** | Containers that bake a full `freebsd-src` checkout and build Clang from its `contrib/llvm-project` | Unchanged; referenced only by image tag | **Renamed to `nextbsd-toolchain`:** builds `llvm-project` itself, for every repo |
| **nextbsd-pkg** | The packaging pipeline: turns the component repos' artifacts into packages and publishes the NextBSD flat repo | **Packages the new FreeBSD kexts and the renamed graphics kexts;** kernel build-ID check. **Pending:** whether pkg's source is built here ([pkg design](https://github.com/nextbsd/nextbsd-pkg/wiki/NextBSD-pkg-only-from-NextBSD)) | Unchanged role. A rename (e.g. `nextbsd-pkg-repo`) only after the repo URL no longer depends on the repo name |
| **nextbsd-overlays** | Seed-once, admin-owned config (`/etc`, the loader fragment) | Unchanged | Unchanged |
| **nextbsd-ci** | Shared CI: the QEMU/expect boot harness, the marker manifest, reusable boot-test actions | Unchanged | Unchanged |
| **nextbsd-ports** | FreeBSD ports overlay: patched libdrm and Mesa for VideoCore (Raspberry Pi) | Unchanged | Unchanged (outside the base split) |
| **nextbsd.github.io** | The website | Unchanged | Unchanged |

## Goal

Replace `freebsd-src` altogether. Each NextBSD repo holds only the source for its own part, unlike
FreeBSD's single tree. This is Apple's layout (`xnu`, then one project per kext, Libc, and so on),
not packaging wrappers around a FreeBSD build.

## Today

Everything flows from one fork, `nextbsd/freebsd-src` (`releng/15.1`, synced daily):

- **nextbsd-kernel-toolchain** bakes a full checkout into a container and runs FreeBSD's
  `kernel-toolchain`, building Clang from `contrib/llvm-project` *inside* `freebsd-src`. The kernel
  and module builds run in that container.
- **nextbsd-kernel** patches and builds the kernel from it.
- **nextbsd-kernel-extensions** builds the modules from it (E21 changes how).
- **nextbsd-freebsd-compat** holds only scripts (146 KB). They build the FreeBSD base set (libc,
  libraries, PAM, command suites) from `/usr/src`.
- **drm-kmod** is a separate fork in the org; **nextbsd-contrib** holds sudo, zsh and pico.

## Target repos

| Repo | Holds |
|---|---|
| **nextbsd-toolchain** (renamed from nextbsd-kernel-toolchain) | The compiler toolchain for every repo, not only the kernel. Pins and builds upstream `llvm-project` at a release tag, holding NextBSD's patches and build files rather than all of LLVM (Apple keeps a full fork, `apple/llvm-project`; to decide in E22) |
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
