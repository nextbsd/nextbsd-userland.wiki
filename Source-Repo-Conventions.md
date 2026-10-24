# Source repo conventions (pinned upstream builds)

Decided by the maintainer on 2026-10-24. The reference implementation is **nextbsd-xlibs** (nextbsd/nextbsd-xlibs#1, PR nextbsd/nextbsd-xlibs#4). Every repo that cross-builds pinned upstream source for NextBSD follows it: nextbsd-xlibs, nextbsd-mesa, nextbsd-xlibre, nextbsd-gnustep-support, nextbsd-printing-support and nextbsd-gershwin-support. nextbsd-contrib predates this and keeps its own layout.

## Layout

| Path | What |
|---|---|
| `build-<repo>.sh` | The cross-build driver. One `build_<name>()` per component and a `COMPONENTS` list in build order. `./build-<repo>.sh <name>…` builds only the named components |
| `sources.lock` | One line per component: `<name> <version> <sha256> <url>`. Upstream release tarballs or tag archives only. Bumping a version is a deliberate edit of this file |
| `patches/<name>/series` | The patches for a component, in order (`#` comments allowed). Every `*.patch` in the directory must be listed, and every patch must carry an `Origin:` header line (DEP-3 style: upstream commit or MR, nextbsd-ports, a FreeBSD port file used as a reference, or `NextBSD` for our own). The build refuses anything else |
| `cross/meson/{amd64,arm64}.ini` | Checked-in meson cross files (`system = 'freebsd'`, `c_ld = 'lld'`). A second cross file with the sysroot and LLVM paths is generated per run and passed first |
| `cross/autotools/{amd64,arm64,common}.site` | `CONFIG_SITE` files for `--host=<triple>` autotools builds. **`-fuse-ld=lld` goes in `CC`/`CXX`, not `LDFLAGS`**: older bundled libtool drops it from `LDFLAGS`, and the link then silently uses the runner's `ld` |
| `cross/cmake/{amd64,arm64}.cmake` | CMake toolchain files, where a repo has CMake components (added in nextbsd-gnustep-support#4) |
| `README.md`, `NOTICE.md`, `LICENSE` | Rules, per-component licences (checked against each tarball), and the repo's own licence |

## Build

For each component, in `COMPONENTS` order:
1. **Fetch:** download the tarball from `sources.lock` (cached under `.build/dl`), refuse it unless the SHA-256 matches, unpack under `.build/src/`. Tarballs are not committed.
2. **Patch:** apply `patches/<name>/series`.
3. **Build:** the upstream build system (meson, autotools or CMake) as it is, out of tree, with NextBSD's options, installed with `DESTDIR` into a per-component root. No hand-written replacement makefiles.
4. **Stage:** check and tidy that install, then copy it into `$SYSROOT` (so later components find it) and into `$DESTDIR` (the published artifact).

## Checks the build enforces
- Nothing installs outside the repo's prefix.
- No `.pc` file names `/usr/local` or a build path.
- Libraries carry their upstream soname and link what they should (cross `readelf -d` checks; target binaries can't run on the runner).
- pkgconf searches only the sysroot.
- Nothing staged may replace a file the base sysroot already has (added in nextbsd/nextbsd-gershwin-support#4; matters most for repos that install under `/usr`).

## Inputs and rules
- The only inputs are `sources.lock` and the NextBSD base sysroot (nextbsd-freebsd-compat's `continuous` artifact, plus earlier repos' artifacts where the chain needs them, e.g. xlibs for mesa).
- Toolchain: the `ghcr.io/nextbsd/nextbsd-kernel-toolchain` image (pinned clang/lld 19.1.7, meson, ninja, cmake, pkgconf, autotools, util-macros).
- **No FreeBSD packages, no ports tree, no ports tools, no xsrc or xenocara.** pkgconf only, never freedesktop's GPL pkg-config. No D-Bus, no Avahi.
- Upstream sonames.
- `.pc` files go in the prefix's pkgconfig directory: `/usr/X11/lib/pkgconfig` under `/usr/X11`, `/usr/libdata/pkgconfig` under `/usr`.

## CI and publishing
- The workflow builds on PRs, pushes to `main` and manual runs, for amd64 and arm64.
- It publishes `<repo>-<arch>.tar.gz` to the `continuous` release only on a push to `main` or a manual run from `main`. PRs only build.
- One artifact per architecture holds the whole install, headers and `.pc` files included; nextbsd-pkg splits runtime and development files.
- **No `repository_dispatch` to or from these repos**, and no trigger that rebuilds another repo on merge (rebuild-chain policy).
