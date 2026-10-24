# E24: GNUstep & Gershwin requirements — plan

> **Repo conventions:** all new source repos in this epic follow [Source repo conventions](Source-Repo-Conventions) (the nextbsd-xlibs pattern, decided 2026-10-24).

Epic: [nextbsd/nextbsd#574](https://github.com/nextbsd/nextbsd/issues/574). **Status: tickets filed** (see "Tickets").

**Starting point:** gershwin-developer
[`Library/OSSupport/nextbsd.txt`](https://github.com/gershwin-desktop/gershwin-developer/blob/main/Library/OSSupport/nextbsd.txt).
These are the FreeBSD packages it installs for building and running GNUstep and Gershwin. Today they resolve to
**186 FreeBSD packages, 4,010 MiB** (audit 1).

**Pending change upstream:** [gershwin-developer#79](https://github.com/gershwin-desktop/gershwin-developer/pull/79)
(open) removes `ImageMagick7` and adds `pkgconf`. Both are reflected below.

**Audits** (read-only, 2026-10-24):
1. [GNUstep build model](E24-Audit-1-GNUstep-Build-Model)
2. [GNUstep support libraries](E24-Audit-2-GNUstep-Support-Libraries)
3. [Darwin and base candidates](E24-Audit-3-Darwin-And-Base-Candidates)
4. [Gershwin libraries and the final step](E24-Audit-4-Gershwin-Libraries-And-Final-Step)

**Rules** (same as [E23](E23-Display-Server-Graphics-Stack-Plan)):
- built from pinned upstream source (or Apple's source) into base, with no FreeBSD packages, ports or ports tools;
- builds run by hand, in order, after E23's repos.

## Decided

| # | Decision |
|---|---|
| D1 | **pkgconf, never freedesktop's `pkg-config`.** See the comparison below. It ships in `NextBSD-toolchain` |
| D2 | **No D-Bus, no Avahi.** GNUstep Distributed Objects, Mach/XPC, launchd and notifyd replace D-Bus; mDNSResponder replaces Avahi. See "Not wanted" |
| D3 | **No ImageMagick**, matching gershwin-developer#79 |
| D4 | **Apple's source goes in nextbsd-userland wherever Apple ships an equivalent and its license allows** (maintainer, 2026-10-24): **libxml2** (`libxml2-39.10`, 2.9.13, MIT), **libxslt** (`libxslt-21.13`, 1.1.35, MIT), **libffi** (`libffi-40`, 3.4.0-rc2, MIT), **curl** (`curl-166.0.0.0.1`, 8.7.1, curl license; built with base OpenSSL, since Apple's TLS doesn't exist on NextBSD), joining ICU (`swift-foundation-icu`, 76.1). **SQLite** has no Apple repo, so it stays upstream. **CUPS** has an Apple source but lives in nextbsd-printing-support (D9). **Caveat:** Apple's versions are older than upstream and their backported security fixes are unconfirmed, so each needs a CVE check (step 3) |
| D5 | **CUPS: Apple's `cups-522.4` (2.3.4, Apache-2.0) in its own repo, nextbsd-printing-support.** It's removed from Gershwin's list. Apple's CUPS gets TLS only from GnuTLS, which is in nextbsd-gnustep-support (built after nextbsd-userland), so it can't sit in userland. It's built with `--with-dnssd=mdnsresponder`. NextBSD's launchd needs `launch_activate_socket()` (nextbsd-userland) |
| D6 | **The Gershwin-only repo is `nextbsd/nextbsd-gershwin-support`** (decided: GitHub org `nextbsd`). Package: **`NextBSD-gershwin-support`** (default, following the `NextBSD-*` pattern) |
| D7 | **ICU is 76.1**, not 74. The `.74` names in nextbsd-userland are mislabelled |
| D8 | **wget: kept, in nextbsd-gershwin-support** (maintainer, 2026-10-24), because it is small and Gershwin tools use it (see "What wget is used for"). GNU wget 1.25.0, minimal: base OpenSSL and zlib, no NLS, no libpsl/libidn2/pcre2; about 1–2 MB (estimate). **GPLv3** (Apple avoids GPLv3, which is why macOS ships neither wget nor a newer bash), so it stays in the Gershwin-only package, not the default base |
| D9 | **git: Apple's Git, client only, in `NextBSD-toolchain`** (maintainer, 2026-10-24), exactly as Apple ships Git inside the Xcode Command Line Tools. **Source:** apple-oss-distributions `Git-155` (2025-10), which is **upstream Git 2.50.1, unmodified**. Apple adds only packaging: an Xcode/`xcrun` Makefile (we write our own build), build options, a `gitconfig` using the macOS Keychain helper (`osxkeychain`, dropped on NextBSD) with `defaultBranch = main`, and prebuilt docs. Its one patch file (CVE-2021-21300) isn't applied and has been upstream since 2.30.2. **2.50.1 predates Rust** (optional in 2.52, on by default in 2.53, mandatory in Git 3.0, expected around the end of 2026), so we follow Apple's pin and Apple's eventual Rust decision. **Client only:** `git` plus the `git-remote-http`/`https` helpers (libcurl from nextbsd-userland) and SSH via base OpenSSH. `upload-pack`/`receive-pack` are built into `git` and stay. **Left out:** `git-daemon`, `git-http-backend`, gitweb, `git-shell`, `git-instaweb`, `git-svn`/`git-cvs*`/`git-p4`, `send-email`, `gitk`/`git-gui`, and anything needing Perl, Python, Tcl or gettext. GPLv2. Why not in base itself: no BSD puts git in base (macOS ships it only with Xcode / Command Line Tools; FreeBSD/NetBSD use ports/pkgsrc; OpenBSD keeps CVS and wrote Game of Trees). `got` (ISC) reads Git repositories but has its own command line, isn't a `git` replacement, and would mean rewriting Gershwin's scripts |
| D10 | **Gershwin builds and installs itself into `/System`, including GNUstep's core libraries** (libobjc2, gnustep-make/base/gui/back), with gnustep-make's `gershwin` layout, as today (maintainer, 2026-10-24). NextBSD provides only the requirements: libraries in `/usr` and `/usr/X11`, and the optional `NextBSD-toolchain` for building on the machine. **NextBSD does not ship GNUstep**, so `nextbsd-gnustep` is dropped and `/System` has one owner for GNUstep's files |
| D11 | **`NextBSD-toolchain` (compiler, gmake, pkgconf, git; cmake and autotools as extras) is installed by default on Gershwin images only** (maintainer, 2026-10-24): it's listed in Gershwin's target `nextbsd.txt`. It isn't part of `NextBSD-everything`, so plain NextBSD installs and images stay lean (size: about 150–250 MiB for the toolchain plus about 10–20 MB for git, estimates). That's the closest fit to Apple, whose Command Line Tools aren't installed until something needs them |
| D12 | **squashfs goes in nextbsd-gershwin-support, not nextbsd-contrib** (maintainer, 2026-10-24). squashfs-tools-ng, squashfuse, libfuse3, zstd and lz4 are only needed for Gershwin's AppImage integration, so they ship in `NextBSD-gershwin-support`; this also keeps the GPLv3 squashfs tools out of the default base. Ticket: nextbsd-gershwin-support#3 (moved from nextbsd-contrib#9; the first implementation, nextbsd-contrib#10, is closed and its branch reused). **Mounting as a normal user is in scope** (maintainer, 2026-10-24): `vfs.usermount=1` is already the kernel default (nextbsd-kernel patch 0008) and FUSE is compiled in (nextbsd-kernel#60); the ticket makes libfuse call `/sbin/mount_fusefs` by absolute path and checks `/dev/fuse` access. Registering squashfs as a DiskArbitration filesystem stays with E15 |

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

In build order (all built by hand):

| Repo | Holds | Package | Status |
|---|---|---|---|
| **nextbsd-userland** | Darwin layer, plus Apple's **libxml2, libxslt, libffi, curl** (D4), ICU 76.1 with the Q2 fixes, and `launch_activate_socket()` for CUPS | `NextBSD-userland` | Exists; additions |
| **nextbsd-contrib** | nano or pico | `NextBSD-contrib` | Exists; additions |
| **nextbsd-toolchain** (renamed from nextbsd-kernel-toolchain) | Also publishes the on-machine toolchain: clang/lld 19.1.7 running *on NextBSD*, LLVM binutils, gmake, pkgconf, **Apple's Git 2.50.1 (client only)**; cmake and autotools as extras. Default on Gershwin images only (D11) | `NextBSD-toolchain` | New package (not yet in nextbsd-kernel-toolchain#10) |
| **nextbsd-xlibs** (E23) | Plus from E24: `xcb-util*`, `libXcomposite`, `libXft`, **`libXcursor`**, **pixman** (moved from xlibre), **expat**, freetype (no libpng), fontconfig | `NextBSD-xlibs` | E23 [nextbsd-xlibs#3](https://github.com/nextbsd/nextbsd-xlibs/issues/3) |
| **nextbsd-mesa** (E23) | Plus **libGLU** (mesa/glu 9.0.3): two Gershwin apps and libs-quartzcore use it | `NextBSD-mesa` | E23 [nextbsd-mesa#1](https://github.com/nextbsd/nextbsd-mesa/issues/1) |
| **nextbsd-xlibre** (E23) | Plus the `xrandr` tool | `NextBSD-xlibre` | E23 [nextbsd-xlibre#5](https://github.com/nextbsd/nextbsd-xlibre/issues/5) |
| **nextbsd-gnustep-support** (new) | What GNUstep needs: jpeg-turbo 3.2.0, libpng 1.6.59, libtiff 4.7.2, giflib 6.1.3, GnuTLS 3.8.13 (+ nettle, gmp), cairo 1.18.6, **libsndfile 1.2.2** + libao 1.2.0 (sound), sqlite 3.54.1, **flite** (trimmed) and **FFmpeg** (trimmed). About 13–15 MiB without flite/FFmpeg, against 510 MiB of FreeBSD packages | `NextBSD-gnustep-support` | New repo |
| **nextbsd-printing-support** (new) | Apple's CUPS 2.3.4 (D5), with filters and drivers later | `NextBSD-printing-support` | New repo |
| **nextbsd-gershwin-support** (new) | What only Gershwin uses: **wget** (minimal; D8), **squashfs-tools-ng + squashfuse** (AppImage integration; with libfuse3, zstd, lz4; D12), **xdotool**, **lcms2** (Color pane), **sqlite3** if only Gershwin needs it (PackageManager), and later libvncserver/FreeRDP if RemoteDesktop returns | `NextBSD-gershwin-support` | New repo |

## Every requirement in `nextbsd.txt`

| # | Today (FreeBSD package) | Decision | Repo | NextBSD package |
|---|---|---|---|---|
| 1 | `llvm` | On-machine compiler (Q1) | nextbsd-toolchain | `NextBSD-toolchain` |
| 2 | `jpeg-turbo` | Keep (3.2.0, keeps `libjpeg.so.8`) | nextbsd-gnustep-support | `NextBSD-gnustep-support` |
| 3 | `tiff` | Keep (4.7.2) | nextbsd-gnustep-support | `NextBSD-gnustep-support` |
| 4 | `png` | Keep (1.6.59) | nextbsd-gnustep-support | `NextBSD-gnustep-support` |
| 5 | `lcms2` | Keep (2.19.1); only Gershwin's Color pane uses it | nextbsd-gershwin-support | `NextBSD-gershwin-support` |
| 6 | `ImageMagick7` | **Remove** (gershwin-developer#79) | — | — |
| 7 | `libxml2` | **Apple's** (D4) | nextbsd-userland | `NextBSD-userland` |
| 8 | `libxslt` | **Apple's** (D4) | nextbsd-userland | `NextBSD-userland` |
| 9 | `gnutls` | Keep, minimal (Q3) | nextbsd-gnustep-support | `NextBSD-gnustep-support` |
| 10 | `libffi` | **Apple's** (D4) | nextbsd-userland | `NextBSD-userland` |
| 11 | `icu` | **Already in base** (76.1); Q2 fixes | nextbsd-userland | `NextBSD-userland` |
| 12 | `cairo` | Keep (1.18.6, meson, no glib) | nextbsd-gnustep-support | `NextBSD-gnustep-support` |
| 13 | `libXft` | Moved to E23 | nextbsd-xlibs | `NextBSD-xlibs` |
| 14 | `flite` | Keep, one voice (Q6); GNUstep's speech server uses it | nextbsd-gnustep-support | `NextBSD-gnustep-support` |
| 15 | `libXt` | Moved to E23 | nextbsd-xlibs | `NextBSD-xlibs` |
| 16 | `portaudio` | **Remove**: nothing links it (it only brought libsndfile in by accident) | — | — |
| 17 | `gmake` | On-machine build tool (Q1) | nextbsd-toolchain | `NextBSD-toolchain` |
| 18 | `cmake-core` | On-machine build tool, optional extra (Q1) | nextbsd-toolchain | `NextBSD-toolchain` |
| 19 | `openssl` | **Already in base**: OpenSSL 3.5.6 | nextbsd-freebsd-compat | `NextBSD-freebsd-compat` |
| 20 | `freeglut` | **Remove**: no GLUT call anywhere. Its libGLU dependency is kept (nextbsd-mesa) | — | — |
| 21 | `giflib` | Keep (6.1.3) | nextbsd-gnustep-support | `NextBSD-gnustep-support` |
| 22 | `libao` | Keep (1.2.0), with libsndfile, for NSSound | nextbsd-gnustep-support | `NextBSD-gnustep-support` |
| 23 | `dbus` | **Remove** (D2) | — | — |
| 24 | `libxcb` | Moved to E23 | nextbsd-xlibs | `NextBSD-xlibs` |
| 25 | `xcb-util-cursor` | Moved to E23 | nextbsd-xlibs | `NextBSD-xlibs` |
| 26 | `xcb-util` | Moved to E23 | nextbsd-xlibs | `NextBSD-xlibs` |
| 27 | `xcb-util-wm` | Moved to E23 | nextbsd-xlibs | `NextBSD-xlibs` |
| 28 | `xrandr` | Moved to E23 | nextbsd-xlibre | `NextBSD-xlibre` |
| 29 | `libXrandr` | Moved to E23 | nextbsd-xlibs | `NextBSD-xlibs` |
| 30 | `wget` | **Keep, minimal** (D8): Gershwin tools use it; GPLv3, so not in the default base | nextbsd-gershwin-support | `NextBSD-gershwin-support` |
| 31 | `curl` | **Apple's** (D4), with base OpenSSL | nextbsd-userland | `NextBSD-userland` |
| 32 | `cups` | **Removed from the list**; Apple's CUPS (D5) | nextbsd-printing-support | `NextBSD-printing-support` |
| 33 | `libXcomposite` | Moved to E23 | nextbsd-xlibs | `NextBSD-xlibs` |
| 34 | `squashfs-tools-ng` | AppImage integration (D12) | nextbsd-gershwin-support | `NextBSD-gershwin-support` |
| 35 | `fusefs-squashfuse` | AppImage integration (D12) | nextbsd-gershwin-support | `NextBSD-gershwin-support` |
| 36 | `autoconf` | On-machine build tool, optional extra (Q1) | nextbsd-toolchain | `NextBSD-toolchain` |
| 37 | `automake` | On-machine build tool, optional extra (Q1) | nextbsd-toolchain | `NextBSD-toolchain` |
| 38 | `libtool` | On-machine build tool, optional extra (Q1) | nextbsd-toolchain | `NextBSD-toolchain` |
| 39 | `libvncserver` | **Deferred**: RemoteDesktop disabled upstream | nextbsd-gershwin-support (later) | `NextBSD-gershwin-support` |
| 40 | `freerdp` | **Deferred**: RemoteDesktop disabled; needs a port to FreeRDP 3 | nextbsd-gershwin-support (later) | `NextBSD-gershwin-support` |
| 41 | `ffmpeg` | Keep, LGPL decoders only (Q6); libs-gui, libs-av, Player, Whisper | nextbsd-gnustep-support | `NextBSD-gnustep-support` |
| 42 | `sqlite3` | Keep (3.54.1); no Apple source | nextbsd-gnustep-support | `NextBSD-gnustep-support` |
| 43 | `xdotool` | Gershwin-only (Whisper) | nextbsd-gershwin-support | `NextBSD-gershwin-support` |
| 44 | `pkgconf` | Added by gershwin-developer#79; on-machine build tool (D1, Q1) | nextbsd-toolchain | `NextBSD-toolchain` |
| + | `libsndfile` | **Add**: gnustep-gui only builds NSSound with libsndfile and libao | nextbsd-gnustep-support | `NextBSD-gnustep-support` |
| + | `git` | **Add: Apple's Git 2.50.1 (`Git-155`), client only** (D9). Gershwin needs it to build and update from source on the machine. No Rust (it predates Rust), no server parts, no Perl/Python/Tcl/gettext; base zlib and OpenSSL, libcurl from nextbsd-userland, no expat. Installed by default on Gershwin images only (D11) | nextbsd-toolchain | `NextBSD-toolchain` |
| + | `libGLU` | **Add**: was arriving only through freeglut | nextbsd-mesa | `NextBSD-mesa` |
| + | `perl` | Build-time only (autotools); never ships | CI container | — |

**Totals (44 lines plus 4 additions):**
- 6 removed: ImageMagick7, portaudio, freeglut, dbus; openssl and icu are already in base;
- 9 moved to E23, plus libGLU added there;
- 5 to nextbsd-userland (4 Apple sources + ICU);
- 10 to nextbsd-gnustep-support (with libsndfile);
- 1 to nextbsd-printing-support;
- 6 now (with wget and squashfs) and 2 deferred to nextbsd-gershwin-support;
- 8 build tools plus git to `NextBSD-toolchain` (default on Gershwin images only).

## What the audits settled

| Q | Question | Answer | Audit |
|---|---|---|---|
| Q1 | Where GNUstep is built | **Hybrid, in two steps.** (1) An optional **`NextBSD-toolchain`** package, like Xcode's Command Line Tools: clang/lld 19.1.7, LLVM binutils, gmake and pkgconf, with cmake and autotools as an extra. Gershwin needs a compiler on the machine (its Software Update rebuilds repos, and the live image keeps `/Developer`). Base already has the headers, libc++ and runtime files; estimated 150–250 MiB, against 2,230 MiB of FreeBSD build tools today. (2) ~~A `nextbsd-gnustep` repo cross-building GNUstep's core~~: **dropped by D10**, since Gershwin builds GNUstep's core itself | 1 |
| Q2 | ICU names | Base ICU exports the standard ICU C API, but its headers rename symbols by default and there are no pkg-config files. **Fix in nextbsd-userland:** turn renaming off by default in `uconfig.h`, add a `/usr/include/icucore/unicode` link, and add `icu-uc`/`icu-i18n`/`icu-io` `.pc` files using `-licucore`. Don't add `libicuuc`/`libicui18n` names, and don't let pkg's "provides" (E23 D14) advertise ICU | 2 |
| Q3 | TLS | **Keep a minimal GnuTLS** (3.8.13, nettle 3.10.2, gmp 6.3.0, bundled libtasn1/libunistring, p11-kit and libidn2 off), trusting the same `/etc/ssl/certs` as OpenSSL. gnustep-base's TLS is GnuTLS-only; it dropped OpenSSL in 1.25.0. `NSURLSession` uses curl and base OpenSSL | 2 |
| Q4 | Apple sources | See D4 | 3 |
| Q5 | Repo boundaries | **pixman moves to nextbsd-xlibs**, so the GNUstep libraries don't depend on the X server package. nextbsd-xlibs also adds **expat** (for fontconfig), **libXcursor**, and builds **freetype without libpng**. nextbsd-gnustep-support depends only on nextbsd-xlibs; libGLU goes in nextbsd-mesa | 2 |
| Q6 | Size | **flite** trimmed to one voice (~6 MiB vs 60); **FFmpeg** LGPL, decoders only, no external libraries (~7.5 MiB vs 40, or 1.76 GB with dependencies). **libvncserver** and **FreeRDP** deferred: RemoteDesktop, their only user, has been disabled upstream since 2026-07-08, and its code needs FreeRDP 2 (end of life) | 4 |
| Q7 | Prefix | **GNUstep:** gnustep-make's `gershwin` layout, unchanged. It matches NextBSD's `/System`, `/Local`, `/Network` and `/Local/Users`, and base's dynamic linker already searches `/System/Library/Libraries`. **Support libraries:** `/usr/X11` for those that need X (cairo; pixman, freetype and fontconfig in E23), otherwise `/usr`. Never `/usr/local`. Gershwin hard-codes many `/usr/local` paths (audit 1 lists them) | 1 |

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
## Target `nextbsd.txt`: NextBSD packages only

```
# Gershwin on NextBSD: NextBSD packages only (from the NextBSD repo; no FreeBSD repo)
NextBSD-xlibs             # libdrm, X client libraries, pixman, freetype, fontconfig, expat
NextBSD-mesa              # Mesa + libglvnd + libGLU, llvmpipe
NextBSD-xlibre            # the X server, drivers, xrandr, xset, setxkbmap, xinput
NextBSD-gnustep-support   # image formats, GnuTLS, cairo, sound, SQLite, flite, FFmpeg
NextBSD-printing-support  # Apple's CUPS
NextBSD-toolchain         # on-machine clang 19.1.7, gmake, pkgconf, git (+ cmake, autotools); default on Gershwin images only (D11)
NextBSD-gershwin-support  # wget, xdotool, lcms2
```

**Not listed, because they come with the base system** (`NextBSD-everything`):
- `NextBSD-userland`: ICU, libxml2, libxslt, libffi, curl;
- `NextBSD-freebsd-compat`: OpenSSL;
- `NextBSD-contrib`: sudo, zsh, pico.

If E23's D13 puts the X packages into `NextBSD-everything`, the first three drop off this list.

## Tickets

Epic [nextbsd#574](https://github.com/nextbsd/nextbsd/issues/574) (2026-10-24). Tickets for the three new repos sit in nextbsd/nextbsd until the repos exist. Blockers are set as GitHub "blocked by" links; tickets 1–5 in nextbsd-userland and 6 in nextbsd-contrib have none.

| Step | What | Ticket |
|---|---|---|
| 1 | ICU usable by GNUstep | [nextbsd-userland#441](https://github.com/nextbsd/nextbsd-userland/issues/441) |
| 2 | Apple libxml2 + libxslt (+ CVE check) | [nextbsd-userland#442](https://github.com/nextbsd/nextbsd-userland/issues/442) |
| 2 | libxml2 uses base ICU instead of iconv (after #441, #442) | [nextbsd-userland#453](https://github.com/nextbsd/nextbsd-userland/issues/453) |
| 2 | Apple libffi (+ CVE check) | [nextbsd-userland#443](https://github.com/nextbsd/nextbsd-userland/issues/443) |
| 2 | Apple curl, base OpenSSL (+ CVE check) | [nextbsd-userland#444](https://github.com/nextbsd/nextbsd-userland/issues/444) |
| 4 | liblaunch `launch_activate_socket()` | [nextbsd-userland#445](https://github.com/nextbsd/nextbsd-userland/issues/445) |
| 6 | `NextBSD-toolchain` (clang 19.1.7, gmake, pkgconf, Apple Git) | [nextbsd-toolchain#16](https://github.com/nextbsd/nextbsd-toolchain/issues/16) |
| 7–8 | E23 additions | comments on [nextbsd-xlibs#3](https://github.com/nextbsd/nextbsd-xlibs/issues/3), [nextbsd-xlibre#1](https://github.com/nextbsd/nextbsd-xlibre/issues/1), [nextbsd-mesa#1](https://github.com/nextbsd/nextbsd-mesa/issues/1) |
| 9 | gnustep-support scaffold + core libraries | [nextbsd-gnustep-support#1](https://github.com/nextbsd/nextbsd-gnustep-support/issues/1) |
| 9 | cairo | [nextbsd-gnustep-support#2](https://github.com/nextbsd/nextbsd-gnustep-support/issues/2) |
| 9 | flite + FFmpeg | [nextbsd-gnustep-support#3](https://github.com/nextbsd/nextbsd-gnustep-support/issues/3) |
| 10 | Apple CUPS | [nextbsd-printing-support#1](https://github.com/nextbsd/nextbsd-printing-support/issues/1) |
| 11 | nextbsd-gershwin-support: wget, lcms2 | [nextbsd-gershwin-support#1](https://github.com/nextbsd/nextbsd-gershwin-support/issues/1) |
| 11 | xdotool | [nextbsd-gershwin-support#2](https://github.com/nextbsd/nextbsd-gershwin-support/issues/2) |
| 11 | squashfs tools (+ libfuse3, zstd, lz4) | [nextbsd-gershwin-support#3](https://github.com/nextbsd/nextbsd-gershwin-support/issues/3) |
| 13 | Packages | [nextbsd-pkg#27](https://github.com/nextbsd/nextbsd-pkg/issues/27) |
| 14 | Final step (Gershwin repos) | [nextbsd#581](https://github.com/nextbsd/nextbsd/issues/581) |

## Required to close this epic

Besides its own tickets, this epic closes only when this E15 ticket is done (maintainer, 2026-10-24):

- [nextbsd-userland#451](https://github.com/nextbsd/nextbsd-userland/issues/451): a `squashfs.fs` filesystem bundle, so squashfs images mount under `/Volumes` through `diskarbitrationd` and Workspace asks DiskArbitration instead of running `squashfuse` itself. It depends on the E15 DiskArbitration tickets (nextbsd-userland#192, #194, #195, #197, #198) and on nextbsd-gershwin-support#3. The epic issue lists it as a blocker.

## Phases

Each item becomes a ticket under nextbsd#574 when this plan is agreed.

**P0, base additions (nextbsd-userland, nextbsd-contrib, toolchain)**
1. **ICU (Q2):** renaming off by default, the header link, and `icu-uc`/`icu-i18n`/`icu-io` `.pc` files; fix the
   `.74` names.
2. **Apple's libxml2, libxslt, libffi and curl (D4)** vendored into nextbsd-userland; curl with base OpenSSL and a
   CA bundle owner.
3. **CVE check** of each Apple source against upstream; carry missing fixes in `patches/`.
4. **liblaunch `launch_activate_socket()`** for CUPS.
5. **nextbsd-contrib:** nano or pico.
6. **`NextBSD-toolchain`:** a clang/lld 19.1.7 that runs on NextBSD, plus LLVM binutils, gmake, pkgconf and
   **Apple's Git 2.50.1, client only** (D9: our own build in place of Apple's Xcode Makefile; no server parts),
   with cmake and autotools as extras. Published by the toolchain repo; default on Gershwin images only (D11).
   Extends nextbsd-toolchain#10.

**P1, E23 additions** (comments on the E23 tickets)
7. nextbsd-xlibs (nextbsd-xlibs#3): libXcursor, expat, pixman moved from xlibre (nextbsd-xlibre#1), freetype without libpng.
8. nextbsd-mesa (nextbsd-mesa#1): libGLU 9.0.3.

**P2, nextbsd-gnustep-support**
9. Repo scaffold (as nextbsd-xlibs), then the libraries in the audit's tier order: libffi aside (D4), giflib, jpeg,
   png, gmp, libsndfile, libao, sqlite; then libtiff, nettle; then GnuTLS; then cairo; then flite and FFmpeg
   (trimmed). Build tools: NASM and gperf in the image.

**P3, nextbsd-printing-support**
10. Apple's CUPS 2.3.4 with `--with-dnssd=mdnsresponder`, GnuTLS from P2, the `org.nextbsd.cupsd` job, the
    `_lp`/`_lpadmin` accounts, config in nextbsd-overlays, and the `lp`/`lpr` clash with base resolved.

**P4, nextbsd-gershwin-support**
11. **wget** (D8: 1.25.0, minimal), xdotool and lcms2 (and sqlite3, if only Gershwin needs
    it).

**P5, nextbsd-gnustep: dropped (D10).** Gershwin builds GNUstep's core itself.

**P6, packaging and the final step**
13. nextbsd-pkg packages for every new repo.
14. The Gershwin repo changes in "Final step" below.

## Risks

1. **The integrations go missing.** Without D-Bus, GTK, Qt and Firefox apps lose the global menu, "show in folder"
   and Dock badges; their D-Bus side lives inside those toolkits. GNUstep apps keep them through Distributed
   Objects. Users will notice.
2. **Things fail quietly.** A missing libsndfile, libao or libXcursor makes GNUstep build without that feature
   instead of failing. A missing `plmerge` gives apps incomplete Info plists.
3. **Gershwin's GNUstep build needs our libraries to keep up.** Gershwin builds GNUstep from master (about 1,300
   commits past gui 0.32.0) and moves its pins often; the support libraries must track what that needs.
4. **Gershwin's `make uninstall` keeps only known directories.** On NextBSD, gershwin-developer's `make uninstall`
   (`Makefile:53–70`) keeps `Caches`, `Extensions` and `LaunchDaemons` and deletes every other `/System/Library/*`
   directory, plus `/System/Applications`. **Today that's safe** (checked on a NextBSD install, 2026-10-24).
   NextBSD's `/System/Library` holds only those three plus `LaunchAgents`, which is empty apart from a `.keep`
   placeholder and would be restored by a package upgrade. **Future NextBSD directories** under `/System/Library`
   (the planned `Filesystems` bundles, `Fonts` from E23) need adding to that keep list (or the uninstall changed to
   keep pkg-owned directories) when they land. The vendored requirements in `/usr` and `/usr/X11` aren't
   affected.
5. **Apple sources are older.** libxml2 2.9.13, libffi 3.4.0-rc2, curl 8.7.1 and CUPS 2.3.4 date from 2020–2024,
   with unknown backports (step 3).
6. **CUPS needs GnuTLS and launchd work** (D5, step 4).
7. **GnuTLS maintenance:** each security release is a manual rebuild, and gmp cross-compiles poorly with clang.
8. **Ordering:** gnustep-gui's movie support and libs-av need FFmpeg, which is why FFmpeg sits in
   gnustep-support, not the Gershwin repo.
9. **Menu.app links libdbus unconditionally,** which needs an optional build upstream.

## Final step: drop FreeBSD's pkg repo file from the Gershwin NextBSD target

The last step of E24, once every row above is provided by a NextBSD package:

1. **gershwin-developer:** `Library/OSSupport/nextbsd.txt` is replaced by the
   [target list above](#target-nextbsdtxt-nextbsd-packages-only), and bootstrap.sh (`:134–148`) installs only from the
   NextBSD repo. Its NextBSD branch must also strip `#` comments from the list.
2. **gershwin-desktop** (audit 4 has file and line):
   - `build.sh:139–146` writes `FreeBSD.conf` into the image: delete it.
   - The chroot's `pkg install git` (`:200`) and the `pkglist.txt` install (`:223`) switch to the NextBSD repo.
   - The D-Bus setup (`:228–248`) and its plist go (D2).
   - `pkglist.txt` shrinks to the X packages (`NextBSD-xlibre`, `NextBSD-mesa`): sudo is already in base, and nano
     becomes pico (or nano is added to contrib).
   - The repo URLs still name the old `nextbsd-redux` org; update them.
3. **Check:** a Gershwin-on-NextBSD image has only `NextBSD.conf` in `/usr/local/etc/pkg/repos/`, and
   `pkg info` shows no package from the FreeBSD repo. This is the same rule as the NextBSD base image
   ([nextbsd#545](https://github.com/nextbsd/nextbsd/issues/545)).

These changes live in the Gershwin repos, so they're proposed to those projects. E24 tracks them so the epic
isn't closed until they land.
