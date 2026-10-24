# E24: GNUstep & Gershwin requirements — direction

Epic: [nextbsd/nextbsd#574](https://github.com/nextbsd/nextbsd/issues/574). **Status: direction only; audits pending.**
This page records where each requirement is meant to land, so the audits and later tickets start from a
shared picture.

**Starting point:** gershwin-developer
[`Library/OSSupport/nextbsd.txt`](https://github.com/gershwin-desktop/gershwin-developer/blob/main/Library/OSSupport/nextbsd.txt).
That's the 43 FreeBSD packages it installs today for building and running GNUstep and Gershwin.

**Pending change upstream:** [gershwin-developer#79](https://github.com/gershwin-desktop/gershwin-developer/pull/79)
("Stop installing ImageMagick", open). It **removes `ImageMagick7`** (nothing uses it any more; `appwrap` now
uses `svgconvert`, a small lunasvg-based tool gershwin-components builds from source,
gershwin-desktop/gershwin-components#137) and **adds `pkgconf`**. Both are reflected below, as row 6 and the
new row 44.

**Rules** (same as [E23](E23-Display-Server-Graphics-Stack-Plan)):
- built from pinned upstream source into base, with no FreeBSD packages, ports or ports tools;
- Darwin components come from Apple's sources where Apple ships them;
- builds run by hand, in order, after E23's repos.

## Decided

| # | Decision |
|---|---|
| D1 | **pkgconf, never freedesktop's `pkg-config`.** See the comparison below. Wherever a build asks for `pkg-config`, it gets pkgconf through a `pkg-config` link. It ships only if GNUstep is built on the machine (Q1); otherwise it's a build tool in the CI container (nextbsd-kernel-toolchain#13) |
| D2 | **No D-Bus, no Avahi.** GNUstep Distributed Objects, Mach/XPC, launchd and notifyd replace D-Bus; mDNSResponder replaces Avahi. See "Not wanted" below |
| D3 | **No ImageMagick**, matching gershwin-developer#79 |

**pkgconf vs pkg-config.** They do the same job: both read the same `.pc` files and take the same command-line
flags.

| | freedesktop `pkg-config` (the original) | **pkgconf** (chosen) |
|---|---|---|
| License | GPL-2.0-or-later | **ISC-style (permissive)** |
| Dependencies | Needs GLib (bundles a copy to get around the chicken-and-egg problem) | Plain C, no GLib |
| Maintenance | Effectively dormant; last release 0.29.2 (2017, to our knowledge) | Active (3.0.x in 2026) |
| Extras | Command-line tool only | Also a library, `libpkgconf`, with faster, stricter dependency resolution |
| Used by | Few now | FreeBSD ports, **OpenBSD base**, Fedora, Arch, Alpine, Debian |

**OpenBSD's history backs this up.** OpenBSD had its own ISC-licensed Perl `pkg-config` (Chris Kuethe, Jasper
Lievisse Adriaanse) and removed it on 2025-11-10 ("remove the old pkg-config. It's not coming back."). It now
ships pkgconf in base (3.0.10 as of 2026-10-19). The Perl version also needs Perl in base. OpenBSD has that
(Perl 5.42.3 under `src/gnu/`, GPL or Artistic, because its `pkg_add` tools are Perl); NextBSD doesn't and
won't.

## End state: no FreeBSD repo file

When this epic is done, **the Gershwin NextBSD target no longer ships or uses FreeBSD's pkg repo file**
(`FreeBSD.conf`, `pkg.FreeBSD.org`). Everything in `nextbsd.txt`, and in gershwin-desktop's
`targets/nextbsd/pkglist.txt`, comes from NextBSD packages built from source. This matches the base image
rule that `FreeBSD.conf` is never shipped ([nextbsd#545](https://github.com/nextbsd/nextbsd/issues/545),
[pkg design](https://github.com/nextbsd/nextbsd-pkg/wiki/NextBSD-pkg-only-from-NextBSD)). Users can still add
a FreeBSD repo themselves.

That needs changes in the Gershwin repos, which E24 tracks as its last step:
- gershwin-developer's bootstrap installs from the NextBSD repo only;
- gershwin-desktop's `targets/nextbsd/pkglist.txt` and its image build drop the FreeBSD repo file.

## Repos and packages

| Repo | Holds (for these requirements) | NextBSD package | Status |
|---|---|---|---|
| **nextbsd-xlibs** | X client libraries GNUstep needs: `libxcb`, `xcb-util*`, `libXt`, `libXrandr`, `libXcomposite`, `libXft` (+ freetype, fontconfig) | `NextBSD-xlibs` | Planned in E23 ([#564](https://github.com/nextbsd/nextbsd/issues/564)) |
| **nextbsd-xlibre** | X.Org tools: `xrandr` | `NextBSD-xlibre` | Planned in E23 ([#570](https://github.com/nextbsd/nextbsd/issues/570)) |
| **nextbsd-userland** | ICU (already: Apple's `swift-foundation-icu`, **ICU 76.1**), plus `launch_activate_socket()` in liblaunch for CUPS | `NextBSD-userland` | ICU exists |
| **nextbsd-printing-support** (new) | Apple's CUPS (`cups-522.4`, CUPS 2.3.4), with an `org.nextbsd.cupsd` launchd job, and later whatever else printing needs. On macOS, CUPS converts documents with Apple's graphics frameworks, which NextBSD doesn't have, so filters and drivers (e.g. `cups-filters`, Ghostscript, Gutenprint) are likely to follow, to be scoped in the audits. Its own repo because its TLS (GnuTLS) comes from nextbsd-gnustep-support, which builds after nextbsd-userland; printing is optional; and it updates on its own schedule. About 42 MB of source, so size isn't the reason | `NextBSD-printing-support` | New repo |
| **nextbsd-freebsd-compat** | OpenSSL (already in FreeBSD's base: `libcrypto`, `libssl`) | `NextBSD-freebsd-compat` | Exists |
| **nextbsd-contrib** | `curl` (wget proposed for dropping) | `NextBSD-contrib` | New addition |
| **nextbsd-gnustep-support** (new) | Libraries GNUstep itself needs: image formats, XML, TLS, FFI, cairo, audio, SQLite | `NextBSD-gnustep-support` | New repo |
| **gershwin-nextbsd-support** (new) | What only the Gershwin desktop uses: speech, remote desktop, media, and tools such as `xdotool`. **GitHub org and package name to be decided** (`gershwin-*` matches the gershwin-desktop org's repos; packages so far are `NextBSD-*`) | `NextBSD-gershwin-support` (name TBD) | New repo |
| **E15 filesystems** ([#471](https://github.com/nextbsd/nextbsd/issues/471)) | `squashfs-tools-ng`, squashfuse | to decide in E15 | Moved to E15 |
| **nextbsd-toolchain** | The compiler and build tools, **only if** GNUstep is built on the machine (Q1) | `NextBSD-toolchain` (only if Q1 says so) | Decision pending |

## Every requirement in `nextbsd.txt`

| # | Today (FreeBSD package) | Decision | Repo | NextBSD package |
|---|---|---|---|---|
| 1 | `llvm` | Build tool; ships only if GNUstep is built on the machine (Q1) | nextbsd-toolchain | `NextBSD-toolchain` (Q1) |
| 2 | `jpeg-turbo` | Keep | nextbsd-gnustep-support | `NextBSD-gnustep-support` |
| 3 | `tiff` | Keep | nextbsd-gnustep-support | `NextBSD-gnustep-support` |
| 4 | `png` | Keep | nextbsd-gnustep-support | `NextBSD-gnustep-support` |
| 5 | `lcms2` | Keep | nextbsd-gnustep-support | `NextBSD-gnustep-support` |
| 6 | `ImageMagick7` | **Remove**: dropped upstream by [gershwin-developer#79](https://github.com/gershwin-desktop/gershwin-developer/pull/79). Nothing uses it any more; SVG goes through `svgconvert`, built by gershwin-components | — | — |
| 7 | `libxml2` | Keep (or Apple's `libxml2`, Q4) | nextbsd-gnustep-support (or nextbsd-userland) | `NextBSD-gnustep-support` |
| 8 | `libxslt` | Keep | nextbsd-gnustep-support | `NextBSD-gnustep-support` |
| 9 | `gnutls` | Keep for gnustep-base's TLS, with its dependencies (nettle, libtasn1, p11-kit, gmp); or base OpenSSL (Q3) | nextbsd-gnustep-support | `NextBSD-gnustep-support` |
| 10 | `libffi` | Keep (or Apple's `libffi`, Q4) | nextbsd-gnustep-support (or nextbsd-userland) | `NextBSD-gnustep-support` |
| 11 | `icu` | **Already in base**: ICU 76.1 from `swift-foundation-icu`. Needs the standard names for GNUstep (Q2) | nextbsd-userland | `NextBSD-userland` |
| 12 | `cairo` | Keep. Needs pixman: E23 builds pixman in nextbsd-xlibre ([#566](https://github.com/nextbsd/nextbsd/issues/566)); move it to nextbsd-xlibs if GNUstep's libraries mustn't depend on the server repo (Q5) | nextbsd-gnustep-support | `NextBSD-gnustep-support` |
| 13 | `libXft` | Moved to E23 (needs freetype, fontconfig) | nextbsd-xlibs | `NextBSD-xlibs` |
| 14 | `flite` | Keep (speech) | gershwin-nextbsd-support | `NextBSD-gershwin-support` |
| 15 | `libXt` | Moved to E23 | nextbsd-xlibs | `NextBSD-xlibs` |
| 16 | `portaudio` | Keep (sound) | nextbsd-gnustep-support | `NextBSD-gnustep-support` |
| 17 | `gmake` | Build tool (Q1) | nextbsd-toolchain | `NextBSD-toolchain` (Q1) |
| 18 | `cmake-core` | Build tool (Q1) | nextbsd-toolchain | `NextBSD-toolchain` (Q1) |
| 19 | `openssl` | **Already in base**: FreeBSD base `libcrypto`/`libssl` | nextbsd-freebsd-compat | `NextBSD-freebsd-compat` |
| 20 | `freeglut` | **Confirm a consumer first**; it pulls in a second GL stack today. Drop if unused | nextbsd-gnustep-support (if kept) | `NextBSD-gnustep-support` |
| 21 | `giflib` | Keep | nextbsd-gnustep-support | `NextBSD-gnustep-support` |
| 22 | `libao` | Keep (sound) | nextbsd-gnustep-support | `NextBSD-gnustep-support` |
| 23 | `dbus` | **Remove (unwanted).** NextBSD already has the Darwin equivalents: Mach/XPC, launchd and notifyd for system services and notifications, and **GNUstep Distributed Objects** for GNUstep/Gershwin IPC. Whatever Gershwin uses D-Bus for moves to those | — | — |
| 24 | `libxcb` | Moved to E23 | nextbsd-xlibs | `NextBSD-xlibs` |
| 25 | `xcb-util-cursor` | Moved to E23 | nextbsd-xlibs | `NextBSD-xlibs` |
| 26 | `xcb-util` | Moved to E23 | nextbsd-xlibs | `NextBSD-xlibs` |
| 27 | `xcb-util-wm` | Moved to E23 | nextbsd-xlibs | `NextBSD-xlibs` |
| 28 | `xrandr` | Moved to E23 (tool) | nextbsd-xlibre | `NextBSD-xlibre` |
| 29 | `libXrandr` | Moved to E23 | nextbsd-xlibs | `NextBSD-xlibs` |
| 30 | `wget` | **Proposed: drop.** Nothing needs wget itself; curl (row 31) covers every use, and wget is GPLv3 (it would be nextbsd-contrib's first GPL program). See "What wget is used for" below | — | — |
| 31 | `curl` | Keep (or Apple's `curl`, Q4) | nextbsd-contrib | `NextBSD-contrib` |
| 32 | `cups` | **Removed from the list.** Apple's CUPS (`cups-522.4`, CUPS 2.3.4) is vendored instead, in its own repo. TLS: Apple's CUPS supports only Apple TLS or GnuTLS, so it builds after nextbsd-gnustep-support. NextBSD's launchd needs `launch_activate_socket()` (nextbsd-userland) | **nextbsd-printing-support** (new) | `NextBSD-printing-support` |
| 33 | `libXcomposite` | Moved to E23 | nextbsd-xlibs | `NextBSD-xlibs` |
| 34 | `squashfs-tools-ng` | Moved to E15 filesystems | to decide in E15 | to decide in E15 |
| 35 | `fusefs-squashfuse` | Moved to E15 filesystems | to decide in E15 | to decide in E15 |
| 36 | `autoconf` | Build tool (Q1) | nextbsd-toolchain | `NextBSD-toolchain` (Q1) |
| 37 | `automake` | Build tool (Q1) | nextbsd-toolchain | `NextBSD-toolchain` (Q1) |
| 38 | `libtool` | Build tool (Q1) | nextbsd-toolchain | `NextBSD-toolchain` (Q1) |
| 39 | `libvncserver` | Keep (remote desktop) | gershwin-nextbsd-support | `NextBSD-gershwin-support` |
| 40 | `freerdp` | Keep (remote desktop); trim the configuration (Q6) | gershwin-nextbsd-support | `NextBSD-gershwin-support` |
| 41 | `ffmpeg` | Keep (media); trim the configuration (Q6) | gershwin-nextbsd-support | `NextBSD-gershwin-support` |
| 42 | `sqlite3` | Keep (or Apple's SQLite, Q4) | nextbsd-gnustep-support (or nextbsd-userland) | `NextBSD-gnustep-support` |
| 43 | `xdotool` | **Gershwin-specific** (Whisper types text into windows). A separate upstream (jordansissel/xdotool, BSD-3-Clause, `v4.20260303.1`), not XLibre or X.Org. Needs `libXtst`, `libXinerama`, `libxkbcommon` from nextbsd-xlibs | gershwin-nextbsd-support | `NextBSD-gershwin-support` (name TBD) |
| 44 | `pkgconf` | Added by [gershwin-developer#79](https://github.com/gershwin-desktop/gershwin-developer/pull/79). Build tool (Q1). **pkgconf, not freedesktop's `pkg-config`**: pkgconf is an independent rewrite under an ISC-style license, while freedesktop's original is GPL-2.0-or-later. **OpenBSD made the same choice:** it removed its own ISC-licensed Perl `pkg-config` on 2025-11-10 ("It's not coming back") and ships pkgconf in base (3.0.10 as of 2026-10). The Perl one would also need Perl, which NextBSD's base doesn't have | nextbsd-toolchain | `NextBSD-toolchain` (Q1) |

**Totals:**
- 4 removed:
  - ImageMagick7, also dropped upstream in gershwin-developer#79;
  - dbus, unwanted (see "Not wanted" below);
  - openssl and icu, because base has them;
- 9 moved to E23 (xdotool moved out of E23 into gershwin-nextbsd-support);
- 2 moved to E15;
- 1 to nextbsd-contrib (curl); wget is proposed for dropping;
- 1 (cups) to a new **nextbsd-printing-support**, vendoring Apple's CUPS;
- 14 to nextbsd-gnustep-support (13 if freeglut is dropped);
- 5 to gershwin-nextbsd-support (with xdotool);
- 7 build tools pending Q1 (including `pkgconf`, added by gershwin-developer#79).

## Not wanted: D-Bus, Avahi, and freedesktop's pkg-config

NextBSD doesn't ship **D-Bus**, **Avahi** or **freedesktop's `pkg-config`**. It already has the Darwin mechanisms D-Bus and Avahi would duplicate, and uses a permissively licensed
rewrite instead of freedesktop's `pkg-config`:

| Not wanted | Use instead (already in NextBSD) |
|---|---|
| **D-Bus** (row 23) | **GNUstep Distributed Objects** for GNUstep/Gershwin inter-process communication; **Mach/XPC and launchd** for system services and on-demand activation; **notifyd** (`notify(3)`) for system-wide notifications |
| **freedesktop's `pkg-config`** (GPL-2.0-or-later) | **pkgconf**, the ISC-licensed rewrite (row 44), which OpenBSD also ships in base, having retired its Perl version in 2025. Only ships if GNUstep is built on the machine (Q1); otherwise it stays a build tool in the CI container |
| **Avahi** (not in `nextbsd.txt`, but often pulled in by GNUstep or desktop builds) | **mDNSResponder**: Apple's Bonjour, already NextBSD's mDNS/DNS-SD daemon with the full `dns_sd` API. GNUstep must be built against mDNSResponder's `dns_sd`, never Avahi. A GNUstep built against Avahi on a system whose Bonjour is mDNSResponder has crashed before ([nextbsd#298](https://github.com/nextbsd/nextbsd/issues/298)) |

Wherever Gershwin uses D-Bus today (the audits identify it), that use moves to the mechanisms above rather than
NextBSD shipping D-Bus. Any build option that pulls D-Bus or Avahi in is turned off.

## What wget is used for

Searched across the gershwin-desktop org (2026-10-24). Apart from the per-OS package lists and CI workflows,
there are five uses, and curl covers all of them:

| Where | Use | With curl |
|---|---|---|
| gershwin-components `make_appimage/test-chroot.sh` | A developer test downloads an Alpine minirootfs | `curl -fL -o` |
| gershwin-system `Library/Scripts/build-dingusppc.sh` | Downloads a Mac OS 9 CD image for DingusPPC; **already prefers curl**, wget is the fallback | No change |
| gershwin-system `Library/Scripts/vscode.sh` | Downloads VS Code for Linux x64 (`--trust-server-names`) | Linux-only script; `curl -fLOJ` |
| gershwin-terminal `Resources/ExampleServices.svcs` | An example Terminal service: `cd ~; wget %s` | `cd ~; curl -fLO %s` |
| docs `buildDocs.sh` | The docs build on Linux CI | Not part of the desktop |

NextBSD's base also has FreeBSD's `fetch(1)` for simple downloads.

## Questions for the audits

1. **Where GNUstep is built.** Gershwin's Bootstrap builds GNUstep on the machine, which needs a compiler and
   build tools in base. Base has none today (`WITHOUT_TOOLCHAIN`). The alternative is cross-building GNUstep in
   CI against the base sysroot, like every other NextBSD component, using nextbsd-toolchain's clang 19.1.7. That
   decides whether lines 1, 17, 18, 36–38 and 44 ship at all, and whether NextBSD builds GNUstep itself
   (`libobjc2`, gnustep-make/base/gui/back).
2. **ICU names.** Base ICU is `lib_FoundationICU.so`, with a `libicucore` alias. GNUstep looks for ICU via
   pkg-config `icu-uc`/`icu-i18n` (`libicuuc`, `libicui18n`). Either add compatibility names and pkg-config
   files in nextbsd-userland, or point GNUstep at `icucore`.
3. **TLS.** Keep GnuTLS (nettle, libtasn1, p11-kit, gmp) for gnustep-base, or use base OpenSSL.
4. **Darwin-pattern candidates.** Apple ships its own `libxml2`, `libffi`, `sqlite`, `curl` and `cups`. Decide
   which come from Apple into nextbsd-userland instead of the support repos (CUPS already decided).
5. **Repo boundaries.**
   - Two support repos, or one.
   - Their build order relative to E23 (they build after nextbsd-xlibs and nextbsd-mesa).
   - Whether pixman moves from nextbsd-xlibre to nextbsd-xlibs, so cairo doesn't depend on the server repo.
6. **Size.** Trim ffmpeg and freerdp to what the desktop uses.
7. **Install prefix** for the support libraries: E23 uses `/usr/X11` for the X stack.

## Target `nextbsd.txt`: NextBSD packages only

Once the repos above publish, Gershwin's `Library/OSSupport/nextbsd.txt` shrinks from 44 FreeBSD packages to
**6 NextBSD packages, or 7 if GNUstep is built on the machine (Q1)**:

```
# Gershwin on NextBSD: NextBSD packages only (from the NextBSD repo; no FreeBSD repo)
NextBSD-xlibs             # libdrm + X client libraries (libxcb, xcb-util*, libXt, libXrandr, libXcomposite, libXft, freetype, fontconfig)
NextBSD-mesa              # Mesa + libglvnd: GL/GLX/EGL/GBM, DRI drivers, llvmpipe
NextBSD-xlibre            # the X server, input/video drivers, xrandr, xset, setxkbmap, xinput
NextBSD-gnustep-support   # jpeg-turbo, png, tiff, giflib, lcms2, libxml2, libxslt, gnutls, libffi, cairo, portaudio, libao, sqlite3
NextBSD-gershwin-support  # flite, libvncserver, freerdp, ffmpeg, xdotool (repo gershwin-nextbsd-support; name TBD)
NextBSD-printing-support  # Apple's CUPS 2.3.4 (printing), unless it ends up in NextBSD-everything
NextBSD-toolchain         # only if GNUstep is built on the machine (Q1): clang 19.1.7, gmake, cmake, autotools, pkgconf
```

**Not listed, because they come with the base system** (`NextBSD-everything`):
- `NextBSD-userland`: ICU (`swift-foundation-icu`);
- `NextBSD-freebsd-compat`: OpenSSL;
- `NextBSD-contrib`: curl.

**Depends on other decisions:**
- **D13 (E23):** if the X packages (`NextBSD-xlibs`, `NextBSD-mesa`, `NextBSD-xlibre`) end up in
  `NextBSD-everything`, those three drop off this list, leaving 2 or 3.
- **E15:** the squashfs tools (rows 34–35) are added here under whatever package E15 settles on, unless that
  package is in base.

## Final step: drop FreeBSD's pkg repo file from the Gershwin NextBSD target

The last step of E24, once every row above is provided by a NextBSD package:

1. **gershwin-developer:** `Library/OSSupport/nextbsd.txt` is replaced by the
   [target list above](#target-nextbsdtxt-nextbsd-packages-only), the six or seven `NextBSD-*` packages, and
   bootstrap.sh installs them only from the NextBSD repo.
2. **gershwin-desktop:** `targets/nextbsd/pkglist.txt` switches its X and Mesa lines (`xlibre-minimal`, the input
   and video drivers, `mesa-dri`, `xdotool`, `xset`, `setxkbmap`, `xinput`) to the same `NextBSD-*` packages.
   Its image build stops writing or using `FreeBSD.conf`, and no package comes from `pkg.FreeBSD.org`.
3. **Check:** a Gershwin-on-NextBSD image has only `NextBSD.conf` in `/usr/local/etc/pkg/repos/`, and
   `pkg info` shows no package from the FreeBSD repo. This is the same rule as the NextBSD base image
   ([nextbsd#545](https://github.com/nextbsd/nextbsd/issues/545)).

These changes live in the Gershwin repos, so they're proposed to those projects. E24 tracks them so the epic
isn't closed until they land.

