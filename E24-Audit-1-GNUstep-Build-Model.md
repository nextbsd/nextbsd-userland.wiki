# E24 audit 1: the GNUstep build model (Q1 and Q7)

> Audit for the [E24 GNUstep & Gershwin requirements plan](E24-GNUstep-Gershwin-Requirements-Direction), 2026-10-24. Read-only research; nothing was changed or triggered. Written before two later decisions: the Gershwin-only repo was renamed `nextbsd-gershwin-support` (applied here) and xdotool moved into it.

Epic: [nextbsd/nextbsd#574](https://github.com/nextbsd/nextbsd/issues/574). Direction page:
[E24 GNUstep & Gershwin requirements](https://github.com/nextbsd/nextbsd-userland/wiki/E24-GNUstep-Gershwin-Requirements-Direction).
This is a read-only planning audit, done 2026-10-24. Nothing was changed on GitHub.

**Scope:** how Gershwin builds GNUstep today, where NextBSD should build it (Q1), and where it and the
support libraries should be installed (Q7). Support libraries in detail, Darwin and base candidates, and
Gershwin-only libraries are covered by the other E24 audits. They appear here only where they affect the
build model.

**Sources read (pinned):**

| Repo | Ref | Notes |
|---|---|---|
| gershwin-desktop/gershwin-developer | `main` `0aabacd` (2026-10-12), `dev` `fab776b` (2026-10-19) | The live image builds from `dev` (gershwin-desktop `dev-nextbsd.yml:34-41`) |
| gershwin-desktop/gershwin-desktop | `main` `71c39be` | `targets/nextbsd/` |
| gnustep/libobjc2 | `c9f4002` (`v2.2-82`) | Gershwin's pin |
| gnustep/tools-make | `4e31a03` (`make-2_9_3-59`) | Gershwin's pin |
| gnustep/libs-base | `5bda522` (`base-1_31_1-652`) | Gershwin's pin |
| gnustep/libs-gui | `8f804fd` (`gui-0_32_0-1294`) | Gershwin's pin |
| gnustep/libs-back | `bbcc3de` (`back-0_32_0-114`) | Gershwin's pin |
| apple/swift-corelibs-libdispatch | `95f592a` | Gershwin's pin |
| gershwin-components, -workspace, -windowmanager, -system, ... | `main` HEAD; gershwin-components `dev` HEAD | Gershwin's own repos are never pinned |
| nextbsd/nextbsd-freebsd-compat | `main` HEAD; `continuous` base artifact of 2026-10-21 | Measured the shipped amd64 base |
| nextbsd/nextbsd-userland, nextbsd-contrib, nextbsd-kernel-toolchain, nextbsd-pkg | `main` HEAD | |
| pkg.FreeBSD.org `FreeBSD:15:amd64/latest` and `base_latest` catalogues | fetched 2026-10-24 | Package sizes are `flatsize` (installed size) |

Statements marked **(inference)** were not verified by building anything.

---

## Summary

- **What the bootstrap does:** it installs 43–44 FreeBSD packages, then **builds the whole GNUstep stack and
  the desktop on the target machine, as root, straight into `/System`**. The order is libdispatch (non-Mach),
  gnustep-make, libobjc2, gnustep-base, (dev: libs-corebase), gnustep-gui, gnustep-back, libs-av, then the
  Gershwin apps. It uses clang from FreeBSD's `llvm19` package, the `ng-gnu-gnu` library combo, the
  `gnustep-2.2` runtime ABI with ARC, and gnustep-make's **`gershwin` filesystem layout**, which is upstream
  in tools-make. On the `dev` branch, Gershwin's **Software Update app rebuilds repos on the running machine**
  through the same script. So Gershwin assumes a compiler on the machine, not just at image-build time.
- **Today's cost:** the 44 entries resolve to **186 FreeBSD packages, 4,010 MiB installed**. The build tools
  alone (`llvm`, `gmake`, `cmake-core`, autotools, `pkgconf`) are **28 packages, 2,230 MiB**, of which `llvm19`
  is 1,813 MiB. The GNUstep core itself is about **40 MiB**.
- **Q1 recommendation: (c), the hybrid.**
  - A new **nextbsd-gnustep** repo cross-builds the GNUstep core in CI against the base sysroot and ships
    **`NextBSD-gnustep`**: non-Mach libdispatch, libobjc2, gnustep-make, -base, (-corebase), -gui and -back.
  - A separate, optional **`NextBSD-toolchain`** package (Darwin's Command Line Tools pattern) supports
    on-machine development and Gershwin's own components. It holds clang/lld 19.1.7, the LLVM binutils, gmake
    and pkgconf, with cmake and autotools as an optional tier.
  - Base keeps `WITHOUT_TOOLCHAIN`.
  - Ship `NextBSD-toolchain` first: it is needed in every model, and it alone removes the FreeBSD repo
    from the Gershwin target.
- **Cross-building GNUstep is feasible, with known work:**
  - libobjc2 is CMake and cross-aware.
  - gnustep-make and gnustep-base support `--host`, and base has `--with-cross-compilation-info`. GNUstep's
    own `tools-android` cross-builds libobjc2, make, base and corebase.
  - The blocker is **`plmerge`**, a gnustep-base tool that every bundle, framework and app build runs at
    build time. It needs a **host (Linux) build of libobjc2, gnustep-make and gnustep-base** in the CI
    container. FreeBSD binaries can't be run on the Linux runner.
- **Q7 recommendation:**
  - GNUstep uses the **`gershwin` layout**. It maps one-to-one onto NextBSD's domains: `/System/Library`,
    `/System/Applications`, `/Local`, `/Network`, and homes in `/Local/Users`. Base `rtld` already searches
    `/System/Library/Libraries`.
  - Support libraries that need X (cairo, with E23's pixman, freetype and fontconfig) go in **`/usr/X11`**.
  - The other support libraries go in **`/usr`**, which is where Darwin keeps libxml2, libxslt, libffi,
    sqlite and curl.
  - Never `/usr/local`, and not `/System/Library/Libraries` (that directory is for GNUstep libraries).
- **Top risks:**
  1. Coupling to Gershwin's moving pins and roughly 49 patches (dev).
  2. Gershwin's `make install`, `make uninstall` and plistupdate hook write into or delete pkg-owned
     `/System` files.
  3. Cross-build flags leaking into the installed `config.make`, `base.make` and `back.make`.
  4. Hidden transitive dependencies that `nextbsd.txt` doesn't list: libsndfile, libiconv, git, perl.
  5. Build-order cycles between nextbsd-gnustep and the support repos (libs-gui movie support and libs-av
     need ffmpeg).

---

## 1. What Gershwin's bootstrap builds, and how

### 1.1 The flow

The README (`README.md:25-32` on main) tells you to clone gershwin-developer to `/Developer`, run
`bootstrap.sh`, run `checkout.sh`, then `make install`, all as root.

1. **`Library/Scripts/bootstrap.sh`**
   - It picks `Library/OSSupport/<id>.txt` from `/etc/os-release` `ID`, falling back to `uname -s`
     (`bootstrap.sh:9-29`).
   - On NextBSD it runs `pkg install -y` for every missing line (`bootstrap.sh:134-148`). There is no version
     pinning: packages come from whatever FreeBSD repo is configured.
   - gershwin-desktop's image build writes `ID=nextbsd` precisely so that `nextbsd.txt` is chosen rather than
     `freebsd.txt` (which would install a second mDNSResponder) (`targets/nextbsd/build.sh:160-180`).
2. **`Library/Scripts/checkout.sh`**
   - It clones the source repos into `Library/Sources` (`checkout.sh:52-72`). Upstream GNUstep libraries are
     pinned to commits; Gershwin's own repos always track their branch (`checkout.sh:74-97`, `209-220`).
   - It also rewrites libdispatch's `cmake_minimum_required` (`checkout.sh:222-232`).
   - On `dev`, the list and pins move to `Library/Repositories.csv` (lines 30-52), which Software Update also
     reads.
3. **`make install`, which runs `install-system-domain.sh all`** (`Makefile:7-15`)
   - It builds and installs each component in order, directly into the live `/System`
     (`install-system-domain.sh:75-256`, `414-426` on main).
   - On `dev`, `make install` re-runs bootstrap, self-update and checkout every time (`Makefile:20-41`).
   - It is split into `build-repo` / `install-repo` per repository, so Software Update can rebuild one repo
     on the running machine (`dev install-system-domain.sh:120-131`, `749-834`;
     gershwin-components `dev` `SoftwareUpdate/Models/SWRepositoryUpdater.m:268,388` runs
     `install-system-domain.sh build-repo <name>`).
4. **Patches.** `Library/Scripts/patch.sh` applies `Library/Patches/<repo>/*.patch` with `patch -p1`.
   - On main there are 1 for libs-av, 4 for libs-back, 3 for libs-base, 5 for libs-gui, 1 for libs-opal and
     1 for libdispatch.
   - On dev there are 1, 11, 12, 21, 1 and 2, plus 1 for tools-make.

**Image build.** gershwin-desktop `targets/nextbsd/build.sh` runs in a FreeBSD 15.1 VM:
- it installs `NextBSD-everything` into a rootfs, writes `FreeBSD.conf` and `NextBSD.conf`
  (`build.sh:128-157`);
- it chroots in and runs the same bootstrap, checkout and `make install` (`build.sh:196-206`), then adds
  `pkglist.txt` (the X server and so on) (`build.sh:219-225`);
- it **keeps `/Developer` and all sources in the image** (`build.sh:288-293`). The compiler and build tools
  stay too, because nothing removes them.

### 1.2 Components, in build order

The table follows main `install-system-domain.sh` `build_corelibs` and the per-app functions. `dev` adds
libs-corebase and reorders slightly (`dev install-system-domain.sh:573-596`).

| # | Component (pin) | Build system | NextBSD-specific handling | Installs to |
|---|---|---|---|---|
| 1 | gershwin-system | plain `gmake install` (tar copy) | none | `/System/Library/{Scripts,Preferences,...}` |
| 2 | gershwin-assets | `cp -R` | none | `/System/Library` |
| 3 | swift-corelibs-libdispatch `95f592a` + patches | CMake (Unix Makefiles, run with `gmake`), clang/clang++ | **The `__has_include(<mach/mach.h>)` guards are sed'ed to 0 and `-DHAVE_MACH=OFF` is passed**. NextBSD's Mach-backend libdispatch breaks GNUstep's fd sources (`:87-106`). `-DCMAKE_SYSTEM_NAME=FreeBSD`, so the sonames get set (`:117-122`) | `/System/Library/Libraries` (libdispatch, libBlocksRuntime), `/System/Library/Headers` (`:123-135`) |
| 4 | tools-make (gnustep-make) `4e31a03` | autoconf `configure` (shipped) and gmake | `--build=<arch>-nextbsd-freebsd`, because config.guess doesn't know NextBSD (`:34-40`, `:145-155`) | `--with-layout=gershwin`, `--with-library-combo=ng-gnu-gnu`, config at `/System/Library/Preferences/GNUstep.conf`; makefiles in `/System/Library/Makefiles` |
| 5 | libobjc2 `c9f4002` | CMake (C, C++, ObjC, ASM) | `-DEMBEDDED_BLOCKS_RUNTIME=OFF`, using step 3's BlocksRuntime (`:170-177`). Runs `gnustep-config` to find the install dirs (libobjc2 `CMakeLists.txt:331-383`). **Fetches tsl-robin-map v1.4.0 from GitHub at configure time** (`CMakeLists.txt:117-126`) | `GNUSTEP_INSTALL_TYPE=SYSTEM`, so `/System/Library/{Libraries,Headers}` |
| 6 | libs-base `5bda522` + patches | `configure` (shipped) and gmake | `--with-zeroconf-api=mdns` against base's `libdns_sd` in `/usr/lib/system`, which needs `-L/usr/lib/system` (`:192-210`, with the history in #297/#298). `--with-dispatch-include=/usr/include` (base's headers) but `--with-dispatch-library=/System/Library/Libraries` (Gershwin's non-Mach library) | `/System/Library/...`, plus tools in `/System/Library/Tools` (`plmerge`, `gdomap`, `gdnc`, `defaults`, `make_strings`, ...) |
| 6a | libs-corebase `8117c09` (dev only) | `configure` and gmake | `CPPFLAGS=-I/System/Library/Headers` (`dev :457-468`) | System domain |
| 7 | libs-gui `8f804fd` + patches | `configure` and gmake | `$BUILD_FLAG` only | System domain |
| 8 | libs-back `bbcc3de` + patches | `configure` and gmake | `fonts=no`; cairo backend (`:234-239`) | System domain (a backend bundle) |
| 9 | plistupdate (from gershwin-components) | gnustep-make | **`setup-integration.sh` edits the installed `/System/Library/Makefiles/Instance/*.make`** to call `plistupdate` (`:241-246`; `plistupdate/setup-integration.sh:47-80`) | `/System/Library/Tools` |
| 10 | libs-av `26566e2` + patch | gnustep-make | uses `pkg-config` for ffmpeg (and fluidsynth if present) (`libs-av/AVFoundation/GNUmakefile:414-432`) | System domain |
| 11 | gershwin-systempreferences, -workspace, -eau-theme, -terminal, -textedit, -windowmanager, -components, DriveUI | gnustep-make; **gershwin-workspace runs `autoreconf -fi`** (`:258-274`) | `CPPFLAGS=-DGNUSTEP_INSTALL_TYPE=SYSTEM` throughout | `/System/Applications`, `/System/Library/...` |

`libs-steptalk` and `libs-opal` are pinned and checked out but not built by these scripts.
`libs-quartzcore` is mentioned as "deliberately still unpinned" (`checkout.sh:81-96`).

### 1.3 Compiler, flags and the Objective-C runtime

- **Compiler:**
  - `CC=clang`, `CXX=clang++`, `OBJC=clang` are forced (`install-system-domain.sh:16-27`); the CMake stages
    pin `-DCMAKE_C_COMPILER=clang`.
  - On NextBSD, clang comes from FreeBSD's `llvm` meta-package, which is `llvm19` 19.1.7_4
    (`LLVM_DEFAULT?=19`, ports `Mk/bsd.default-versions.mk:109`).
  - The NextBSD base has no compiler. The compat workflow says so: "Gershwin and other consumers pull clang
    from ports" (nextbsd-freebsd-compat `.github/workflows/build.yml:19-23`).
- **Runtime:**
  - The library combo is **`ng-gnu-gnu`**: the "next generation" libobjc2 runtime, gnustep-base and
    gnustep-gui.
  - gnustep-make's configure turns on **`-fobjc-runtime=gnustep-2.2 -fobjc-arc`** when clang supports it
    (tools-make `configure.ac:1271-1291`). GNUstep's own `tools-android` passes
    `--with-runtime-abi=gnustep-2.2` explicitly.
  - Blocks (`-fblocks`) come from libdispatch's BlocksRuntime, not libobjc2's embedded copy.
  - libobjc2 itself is built with `-fobjc-runtime=gnustep-2.0` (libobjc2 `CMakeLists.txt:261`). It needs a
    C++ runtime for Objective-C++ exceptions, which on FreeBSD is libc++ with libcxxrt, both in base.
- **Bootstrap order quirk.** gnustep-make is configured **before** libobjc2 exists
  (`--with-objc-lib-flag=" "` and `libobjc_LIBS=" "`), because libobjc2's CMake asks `gnustep-config` where
  to install. Any NextBSD build has to keep this order: libdispatch, then make, then objc2, then base.
- **NextBSD-specific workarounds Gershwin carries:**
  - the `--build=...-nextbsd-freebsd` triple and `CMAKE_SYSTEM_NAME=FreeBSD`, because the uname is NextBSD;
  - the non-Mach libdispatch;
  - `-L/usr/lib/system` for `libdns_sd`.

  Base already plans around these: `libdispatch` was renamed `libsystem_dispatch` so that Gershwin's copy can
  own `libdispatch.so` (nextbsd-userland `build-userland.sh:455-464`, nextbsd#378), and `rtld`'s built-in path
  includes `/System/Library/Libraries` (compat `build.yml:60-68`).

### 1.4 Build tools used, per component

| Tool | Used by | Avoidable? |
|---|---|---|
| clang / clang++ / lld | everything | no |
| GNU make (`gmake`) | every gnustep-make build (`MAKE_CMD=gmake`, `functions.sh:22-26`), and as the CMake generator | no (gnustep-make is GNU-make-only) |
| CMake | libdispatch, libobjc2 | yes, if the core comes prebuilt |
| autoconf / automake / libtool | **only gershwin-workspace (`autoreconf -fi`)**. The GNUstep libraries ship generated `configure` scripts. workspace has `configure.ac` only, with no `Makefile.am`, so automake and libtool are likely not even used **(inference)** | yes, if workspace commits its generated `configure` |
| perl | needed by autoconf and automake (FreeBSD `autoconf` depends on `perl5`). Not in `nextbsd.txt`, but pulled in | goes with autotools |
| pkgconf (`pkg-config`) | libs-back (`PKG_CHECK_MODULES` for cairo, xft, fontconfig), libs-gui (sound, movie), libs-av, and many gershwin-components makefiles (minibus, Menu, ...) | no |
| git | checkout.sh, self-update.sh, Software Update; libobjc2's FetchContent | no for the on-machine model. **Not in `nextbsd.txt`, and not in the E24 table**: it is installed by `build.sh:200` and `pkglist.txt:19` |
| patch, sed, awk, m4, bmake | patch.sh, checkout.sh | in base already (measured below) |
| `plmerge`, `pl2link`, `make_services`, `make_strings` | gnustep-make runs `plmerge` on every app, bundle and framework `Info-gnustep.plist` (`Instance/application.make:293`, `bundle.make:306,316`, `framework.make:660`). `make_services` runs for libs-gui, except when cross-compiling (`libs-gui/Tools/GNUmakefile:50-54`). `make_strings` runs only on the `strings` target | they are gnustep-base's own tools, so they are always there on the machine |

### 1.5 `nextbsd.txt`: what each entry is for, at build time and at run time

The consumers below were found by grepping includes and configure checks in the pinned sources (main plus
gershwin-components `dev`). "B" means needed at build time (headers and `.so` for linking), "R" means at run
time. Every library entry is B and R for its consumer unless noted.

| Entry | Consumer(s) | B / R | Notes |
|---|---|---|---|
| `llvm` | everything | B (and R for Software Update on dev) | 1,813 MiB with python312, perl5 and lua53 |
| `gmake`, `cmake-core`, `autoconf`, `automake`, `libtool`, `pkgconf` (#79) | §1.4 | B | |
| `libffi`, `libxml2`, `libxslt`, `gnutls`, `icu`, `curl` | libs-base (`ffi.h`, `libxml/`, `libxslt/`, `gnutls/`, `unicode/`, `curl/curl.h` for NSURLSession). gershwin-components (Help, Network, Whisper, Assistants) also use curl | B+R | FreeBSD's gnustep-base also pulls `libgcrypt` and `gmp` (see §1.6) |
| `jpeg-turbo`, `tiff`, `png`, `giflib` | libs-gui image reps | B+R | |
| `cups` | libs-gui printing, gershwin-components Printers | B+R | |
| `flite` | libs-gui speech (`AC_CHECK_LIB(flite...)`, `libs-gui/configure.ac:575-580`) | B+R | |
| `libao` | libs-gui sound, **together with libsndfile** (`libs-gui/configure.ac:547-560`), and gershwin-components Player | B+R | libsndfile isn't listed (§1.6) |
| `portaudio` | no direct consumer found. Only named in a string list in libs-av `AVMIDIPlayer.m:263` and gershwin-components `dev` `Phone/SIPManager.m:650` | R at most | In FreeBSD packages it pulls `jackit`, then `libsamplerate`, then **`libsndfile`**, which is what keeps libs-gui sound working |
| `cairo`, `libXft` | libs-back | B+R | |
| `libXrandr` | libs-back, gershwin-components (Display, Color, Assistants), windowmanager | B+R | |
| `libXt` | no consumer found in sources. FreeBSD's gnustep-gui depends on it | R? | Confirm before building |
| `libxcb`, `xcb-util`, `xcb-util-wm`, `xcb-util-cursor` | gershwin-windowmanager (`xcb/xcb_ewmh.h`, `xcb_icccm.h`, `xcb_cursor.h`) | B+R | |
| `libXcomposite` | no include found | ? | Confirm |
| `libXtst` (dev only) | windowmanager (`URSTitlebarController`), Mouse | B+R | Not on the direction page yet |
| `dbus` | workspace, Menu, Energy, Keychain, minibus | B+R | |
| `sqlite3` | workspace GWMetadata, gershwin-components PackageManager | B+R | |
| `lcms2` | gershwin-components Color, Assistants | B+R | |
| `libvncserver`, `freerdp` | gershwin-components RemoteDesktop (`HAVE_VNCCLIENT`/`HAVE_FREERDP` probe `/usr/local/lib`, `RemoteDesktop/GNUmakefile:45,74`) | B+R | |
| `ffmpeg` | libs-av; libs-gui movie (`configure.ac:625-645`, optional); gershwin-components Player | B+R | **libs-gui depends on a Gershwin-side support library** |
| `squashfs-tools-ng`, `fusefs-squashfuse` | workspace, make_appimage, DirectoryServices | B (libsquashfs, optional) + R (tools) | |
| `openssl` | gershwin-components Keychain | B+R | base |
| `freeglut` | **no consumer found** | — | Drop (agrees with row 20) |
| `xrandr`, `xdotool` | executed by Display, Menu, Whisper, UIBridge, gershwin-system scripts | R only | |
| `wget` | no build use found | R | |
| `ImageMagick7` | none (#79) | — | |

### 1.6 Hidden requirements (what `nextbsd.txt` gets from FreeBSD packages without listing)

The 44 entries (dev, with pkgconf) resolve to **186 packages, 4,010 MiB** (FreeBSD:15:amd64/latest,
2026-10-24). Things in that closure that the build relies on but doesn't list:
- **libsndfile:** needed for libs-gui `NSSound`. It arrives only through `portaudio`, then `jackit`, then
  `libsamplerate`. Dropping portaudio silently disables sound.
- **GNU libiconv:** gershwin-terminal links `-liconv` on FreeBSD (`GNUmakefile.preamble:29-31`). Base has
  iconv in libc but no `libiconv.so`. Either patch it out or provide the library.
- **git:** see §1.4.
- **perl:** for autotools. **python312 and lua53:** for llvm19 only.
- **libgcrypt and gmp:** FreeBSD's gnustep-base package depends on them. libs-base's TLS code references
  gcrypt (`Source/GSTLS.m`, `config/pathtls.m4`). This is for the TLS audit (Q3).
- **tsl-robin-map:** a network fetch inside libobjc2's configure; needs a pinned copy in any NextBSD build.
- **freetype and fontconfig:** used by libs-back through Xft and cairo (E23 xlibs already plans them).

### 1.7 What the NextBSD base already provides for compiling

Measured from compat's `continuous` `nextbsd-base-amd64.tar.gz` (2026-10-21, 339 MiB unpacked). Base is
built `WITHOUT_TOOLCHAIN=yes` (compat `build.yml:29-32`). In FreeBSD 15.1 that only turns off `CLANG`, `LLD`,
`LLDB` and `LLVM_BINUTILS` (`share/mk/src.opts.mk:501-506`). So:

- **Present:**
  - `/usr/include`: 25 MiB, 3,245 entries, including libc++ headers in `/usr/include/c++/v1`;
  - **183 static libraries (89 MiB)**;
  - `crt*.o`, `libc++`, `libcxxrt`, `libgcc_s`, `libgcc_eh`, and `libcompiler_rt.a` (with `libgcc.a`);
  - `bmake`, `m4`, `patch`, `awk`, `sed`;
  - empty `/usr/lib/clang/19/{include,lib/freebsd}` directories.
- **Absent:** `cc`, `clang`, `ld`, `ar`, `nm`, `strip`, `objcopy`, `readelf`, `yacc`/`lex`, the clang
  resource headers, gmake, pkgconf, git and perl.

**So base is already a complete FreeBSD sysroot except for the compiler driver and binutils.** That matters
for both models: a toolchain package doesn't need to bring a libc or C++ sysroot, and the CI sysroot is the
same tree.

---

## 2. Q1: where GNUstep is built

### (a) On the machine, as today

**What base, or a package, must ship:**
- **The compiler:** clang, clang++, lld, the LLVM binutils, and the clang resource headers. The libc,
  libc++ and crt sysroot is already in base (§1.7).
- **Build tools:** gmake, cmake, pkgconf, git; autoconf and automake with perl, for gershwin-workspace only.
- **Every support library's headers, `.pc` files and unversioned `.so` links.** These go in the support
  packages either way (the libraries need them for their own consumers), so there is no extra cost.

**Size:**

| Set | Size |
|---|---|
| Today's FreeBSD-package toolchain closure | **2,230 MiB / 28 packages**: llvm19 1,813; cmake-core 53; perl5 62; python312; and more |
| A source-built NextBSD-toolchain, clang + lld + binutils, host target only | **about 150–250 MiB (inference)**. For reference, FreeBSD's own pkgbase `FreeBSD-clang` is 140.5 MiB, `FreeBSD-lld` 2.9 MiB and `FreeBSD-toolchain` 1.4 MiB (`base_latest` catalogue; that is stable/15, so not necessarily LLVM 19) |
| gmake + pkgconf | 2.6 MiB (FreeBSD package sizes) |
| cmake | ~50 MiB |
| autotools + perl | ~70 MiB |
| git | ~60 MiB (FreeBSD `git-lite` is 61 MiB) |

**Darwin precedent:**
- macOS ships **no compiler in the OS**.
- **Xcode Command Line Tools** are a separate, optional install under `/Library/Developer/CommandLineTools`;
  `/usr/bin/clang`, `make`, `git` and so on are `xcrun` stubs that offer to install them.
- The CLT bundle includes clang/ld, GNU make 3.81 (as `/usr/bin/make`), git, m4, bison and flex. It does
  **not** include cmake, autotools or pkg-config; on a Mac those come from Homebrew or MacPorts.
- Since 10.14 the headers aren't in `/usr/include` either; they live in the CLT SDK.
- NeXTSTEP and early macOS used `/NextDeveloper` and `/Developer` for dev tools. Gershwin reuses
  `/Developer` for its own checkout, so NextBSD must not put the toolchain there.

**Pros:**
- No change to Gershwin's model.
- Gershwin's pins and patches always match what is installed.
- Software Update keeps working.

**Cons:**
- Every machine carries the compiler, unless the toolchain package is optional.
- The GNUstep core is not pinned or reproducible per machine: it is built from whatever pins that checkout
  has, which goes against "built from pinned upstream source into the NextBSD base".
- Nothing in `/System` is pkg-owned.
- The rootfs keeps a build tree of sources and objects (`build.sh:288-293`).
- A 20–60 minute native build is part of every image build and every user install.

### (b) Cross-built in CI as `nextbsd-gnustep`, shipping `NextBSD-gnustep`

Feasibility, per component:

| Component | Cross support | Work needed |
|---|---|---|
| non-Mach libdispatch | CMake. NextBSD already cross-builds libdispatch this way (nextbsd-userland `build-userland.sh:422-454`) | A second configuration with `-DHAVE_MACH=OFF` and the `__has_include` guards off, installed as Gershwin does (`libdispatch.so`, `libBlocksRuntime.so` in `/System/Library/Libraries`) |
| libobjc2 | CMake, C/C++/ObjC/ASM. Handles `CMAKE_*_COMPILER_TARGET` for its assembly and the EH trampoline (`CMakeLists.txt:150-240`). No `try_run` | Pass the install dirs instead of calling `gnustep-config`, or use a host `gnustep-config` that reads the target `GNUstep.conf`. Pin robin-map in `sources.lock` and point `FETCHCONTENT_SOURCE_DIR_ROBINMAP` at it |
| gnustep-make | Autoconf with `AC_CANONICAL_TARGET`. Cross is handled in `configure.ac:217-237`. Its `AC_RUN_IFELSE` thread checks have cross defaults (`:1159-1219`). Nothing is compiled; it installs makefiles and scripts | Use the gershwin layout. **Ship a copy configured for native use.** The installed `config.make` records `CC`, `CPPFLAGS` and `LDFLAGS` (`config.make.in:68-129`), so a cross-configured copy would break on-machine builds (inference). Configure the shipped copy with `CC=clang` and no `--sysroot`, and drive the CI build with a cross wrapper or overrides |
| gnustep-base | `--with-cross-compilation-info=<file>` replaces its 26 `AC_RUN_IFELSE` probes (`configure.ac:167-187`; the defaults are in `cross.config`). **The stock `cross.config` is wrong for libobjc2 on FreeBSD** (`cross_objc2_runtime=0`, `cross_non_fragile=no`, `cross_have_poll=no`) | A NextBSD `cross.config`, captured once from a native configure on NextBSD or FreeBSD, the same way nextbsd-contrib pre-seeds cache variables (`build-contrib.sh:9-15`). Prior art: gnustep `tools-android` `phases/30-gnustep-base.sh` passes `--host`, `--with-cross-compilation-info` and `--disable-tls` |
| libs-corebase | autoconf | Same pattern (tools-android has `40-gnustep-corebase.sh`) |
| gnustep-gui | autoconf. `make_services` is skipped when cross (`Tools/GNUmakefile:50-54`). **Its bundles run `plmerge`** | Host `plmerge` |
| gnustep-back | autoconf, pkg-config. Its backend bundle runs `plmerge` | Host `plmerge`; a pkg-config wrapper with `PKG_CONFIG_SYSROOT_DIR` |
| libs-av | gnustep-make with pkg-config ffmpeg | Needs ffmpeg in the sysroot (nextbsd-gershwin-support) |

**The build-time tools problem:**
- gnustep-make calls `plmerge` by name on every app, bundle and framework (§1.4). For bundles and
  frameworks, a failure **fails the build**. For apps the call is prefixed with `-`, so a failure is
  **silently ignored and the app gets an incomplete `Info-gnustep.plist`** (`application.make:292-294`).
- The target binaries can't be run on the Linux runner: `qemu-user` has no FreeBSD-target mode on Linux.
- So **nextbsd-gnustep needs a host stage**: build libobjc2, gnustep-make and a minimal gnustep-base (TLS,
  ICU and XML off) natively for Linux in the CI container, from the same pins, into a private prefix such as
  `/opt/gnustep-host`. Put its `Tools` first on `PATH`. It never ships, as with FreeBSD's bootstrap tools.
  (Inference: plmerge needs only the core property-list code, not libxml2.)
- `make_strings` and `autogsdoc` are needed only for the `strings` and doc targets: build with `doc=no`.

**Absolute paths:**
- gnustep-make's configuration and Gershwin's makefiles use absolute `/System/Library/...` include and
  library paths (for example gershwin-components `Menu/GNUmakefile:138-175`, about 30 such lines).
- `--sysroot` doesn't remap explicit `-I` or `-L` paths.
- The simplest correct setup **(inference)**: in the throwaway CI container, make `/System` a symlink to the
  sysroot's `/System`, which holds target files only, so absolute paths resolve to target headers and
  libraries. Install with `DESTDIR` (gnustep-make supports it) into the stage. Then strip the stage paths
  from `config.make`, `base.make` and `back.make`, which record `@CPPFLAGS@` and `@LDFLAGS@`
  (`libs-base/base.make.in:33-35`, `libs-back/back.make.in:34-35`). Otherwise they leak into every
  on-machine app build.

**Sysroot and build order:**
- The sysroot is compat base + nextbsd-userland (dispatch headers, `libdns_sd`, ICU, CUPS) + nextbsd-xlibs +
  nextbsd-mesa + nextbsd-gnustep-support.
- If libs-gui movie support and libs-av are kept, it also needs **nextbsd-gershwin-support (ffmpeg)**.
- So nextbsd-gnustep builds last, or libs-gui is built `--disable-movie` and libs-av stays with Gershwin.

**Size:** the FreeBSD packages are gnustep-base 10.5, gnustep-gui 26.3, gnustep-back 1.0, gnustep-make 0.9,
libobjc2 0.3 and libdispatch 0.6 MiB. So **`NextBSD-gnustep` is about 40–60 MiB with headers (inference)**.

**Pros:**
- It fits every NextBSD rule: pinned, CI-built, cross on the Linux runners, run by hand in order.
- It is pkg-owned in `/System`.
- No compiler is needed to *run* GNUstep apps.
- One build serves both arches. Today arm64 has no Gershwin CI and depends on FreeBSD's arm64 packages.

**Cons:**
- It doesn't cover Gershwin's own components. They are unpinned and move daily, and **Software Update
  rebuilds them on the machine** (§1.1). Cross-building them in NextBSD CI would make NextBSD Gershwin's
  build farm.
- Pure (b) also leaves Gershwin developers with no compiler.
- Coupling: NextBSD has to carry Gershwin's pins and patches, or Gershwin's apps will be built against a
  different GNUstep than the one Gershwin tests (§5).

### (c) Hybrid: core libraries cross-built in base, plus an optional developer-tools package

- **`NextBSD-gnustep`** from nextbsd-gnustep, built as in (b): libdispatch (non-Mach), libobjc2,
  gnustep-make, -base, -corebase, -gui, -back.
- **`NextBSD-toolchain`**, the Command Line Tools equivalent: optional and not in `NextBSD-everything`. It
  holds clang/clang++/lld 19.1.7 and the LLVM binutils, built for the FreeBSD target by nextbsd-toolchain
  (the same pin as the CI cross compiler), plus gmake and pkgconf.
  - **Optional tier:** cmake, autoconf/automake with perl, git. Better: drop autotools by having
    gershwin-workspace commit its generated `configure` (a proposal to Gershwin). git could also go in
    nextbsd-contrib, since it is used outside development too.
  - **Building it:** clang/lld for a FreeBSD *host* is a Canadian-cross CMake build (build Linux, host and
    target FreeBSD), using the host `llvm-tblgen`/`clang-tblgen` from the same 19.1.7 build
    (`LLVM_NATIVE_TOOL_DIR`). FreeBSD's buildworld does the same thing. This is extra work on
    nextbsd-kernel-toolchain#10 **(inference: not yet scoped in E23)**.
- **Gershwin's components** are built by Gershwin, on the machine or in the image chroot, against
  `NextBSD-gnustep`, with `NextBSD-toolchain` installed.

**Pros:**
- It meets the rules for everything NextBSD ships, and base stays compiler-free.
- It follows the Darwin pattern: the OS frameworks ship prebuilt and the dev tools are a separate optional
  install.
- Gershwin's develop-and-Software-Update model still works.
- About 2 GiB comes off the Gershwin image (2,230 MiB of build tools against an estimated 150–250 MiB).

**Cons:**
- It needs Gershwin changes:
  - a "system GNUstep present" mode that skips `corelibs`;
  - plistupdate integrated without editing pkg-owned makefiles;
  - `make uninstall` must stop deleting `/System/Library/*` (§5).
- NextBSD maintains two things (the cross build and the toolchain package).

### Comparison

| | (a) on machine | (b) CI only | (c) hybrid |
|---|---|---|---|
| Fits "pinned source, CI, into base" | no for GNUstep | yes | yes for everything NextBSD ships |
| Compiler on every machine | yes, unless the toolchain package is optional | no | only if `NextBSD-toolchain` is installed |
| Gershwin dev / Software Update | works | **broken** | works |
| `/System` pkg-owned | no | yes | the core yes; Gershwin apps no (they are Gershwin's) |
| NextBSD effort | toolchain package only | cross GNUstep + host stage, and Gershwin's apps | cross GNUstep + host stage + toolchain package |
| Gershwin effort | `nextbsd.txt` only | large (stop building on the machine) | moderate (skip corelibs, plistupdate, uninstall) |
| Image size (build tools) | ~150–250 MiB est. | 0 | ~150–250 MiB est. on Gershwin images; 0 on plain NextBSD |

### Recommendation: (c), delivered in two steps

1. **`NextBSD-toolchain` first.** It is required by both (a) and (c).
   - On its own, with the support repos, it is enough for the E24 end state: no FreeBSD repo, with Gershwin
     still building GNUstep on the machine.
   - Package it as an optional package, never in `NextBSD-everything`, the way Darwin's CLT is separate.
   - Install it at FreeBSD's `WITH_TOOLCHAIN` paths (`/usr/bin/{cc,c++,clang,clang++,ld,ld.lld}`,
     `/usr/lib/clang/19/...`). Base already has the empty resource directories, and the FreeBSD clang
     driver then finds base's headers, crt and libc++ with no configuration. A Darwin-style
     `CommandLineTools` root with `xcrun` stubs can come later if wanted. It is not needed for function.
     **(Maintainer's call.)**
2. **nextbsd-gnustep (`NextBSD-gnustep`) second.** It is cross-built after the support repos, at
   **Gershwin's pins with Gershwin's core patches vendored into `patches/`** (with provenance), and refreshed
   by hand when Gershwin moves its pins. Gershwin then switches to "use the system GNUstep" on NextBSD.

**Why not (a) alone:** it leaves the GNUstep core outside NextBSD's pinned, CI-built, pkg-owned model, which
is the rule the epic sets. **Why not (b) alone:** it breaks Gershwin's development and Software Update
model, which needs a compiler on the machine.

---

## 3. Q7: install prefix and layout

### 3.1 GNUstep's filesystem layouts

From tools-make `FilesystemLayouts/` at `4e31a03`:

| Layout | Prefix | System apps / libs / headers | Local | Network | Homes and user dirs | Fit for NextBSD |
|---|---|---|---|---|---|---|
| **`gershwin`** (upstream since tools-make `d7e6270`, 2026-02-14) | `/` | `/System/Applications`, `/System/Library/Libraries`, `/System/Library/Headers`; tools `/System/Library/Tools`; makefiles `/System/Library/Makefiles` | `/Local/Applications`, `/Local/Library` | `/Network/Applications`, `/Network/Library` | `/Local/Users`, `/Network/Users`, `/System/Users`; `~/Library`, `~/Library/Preferences/GNUstep.conf` | **Exact**: matches NextBSD's four domains, `/Local/Users` homes (wiki "User Management": homes are `/Local/Users/<name>`, or `/Network/Users`) and base `rtld`'s `/System/Library/Libraries` |
| `gnustep` | `/usr/GNUstep` | `/usr/GNUstep/System/{Applications,Library,Tools}` | `/usr/GNUstep/Local` | aliased to Local | `/home`, `~/GNUstep` | No: hides the domains under `/usr` and uses `/home` |
| `fhs` | `/usr/local` | `/usr/local/{bin,lib,include}`, `lib/GNUstep` | same | same | `/home` | **No**: collides with FreeBSD packages in `/usr/local` |
| `fhs-system` | `/usr` | `/usr/{bin,lib,include}`, `/usr/lib/GNUstep` | `/usr/local/...` | same | `/home` | No: mixes with base and has no domains |
| `apple` | `/` | `/Applications`, `/Library`; libs and headers in `/usr/local` | `/Library` | `/Library` | `/Users` | No: it is for the Apple Foundation combo; bare `/Library` and `/usr/local` |
| `mac` | `/` | `/Applications`, `/System/Library/{Libraries,Headers}`, tools `/usr/local/bin` | `/Library`, `/Applications` | same | `/Users` | No: bare `/Library` (which NextBSD rejects, wiki "Filesystem Layout") and `/usr/local/bin` |
| `next` | `/` | `/GNUApps`, `/GNULibrary`, `/GNUDeveloper` | `/LocalApps`, `/LocalLibrary` | `/Network/Apps` | `/Users` | No: NeXT names, not Darwin domains |

### 3.2 Recommendation

1. **GNUstep core and Gershwin: the `gershwin` layout, unchanged.**
   - `GNUstep.conf` stays at `/System/Library/Preferences/GNUstep.conf`, as Gershwin configures it
     (`install-system-domain.sh:147-155`).
   - The System domain is OS-owned on NextBSD ("upgrades replace it"), which matches `NextBSD-gnustep`
     owning `/System/Library/{Libraries,Headers,Makefiles,Tools,Bundles,Frameworks,...}`. Local stays for
     admin-installed GNUstep apps, Network stays reserved, and User is `~/Library`.
   - No NextBSD-specific layout is needed, and none should be invented.
2. **X-dependent support libraries in `/usr/X11`:** cairo, and with E23, pixman, freetype and fontconfig.
   - This keeps one X prefix (E23 D4), and matches Apple's own X11, which shipped cairo, pixman, freetype,
     fontconfig and libpng in `/usr/X11/lib`.
   - `.pc` files go in `/usr/X11/lib/pkgconfig`.
3. **Non-X support libraries in `/usr`** (`/usr/lib`, `/usr/include`, `.pc` in `/usr/libdata/pkgconfig`, the
   FreeBSD base location that base already uses for 29 files). That covers libffi, libxml2, libxslt,
   jpeg-turbo, png, tiff, giflib, lcms2, sqlite3, the GnuTLS stack, libao, libsndfile, flite, dbus and so on.
   - Darwin keeps exactly these in `/usr/lib` (libxml2, libxslt, libffi, sqlite3, curl, libiconv).
   - There is no collision with base's privatised copies, which use `libprivate*` names
     (`libprivatesqlite3.so.0` in the measured base).
   - Keep upstream sonames, as in E23.
4. **Never `/usr/local`.** It belongs to FreeBSD packages a user adds. Reuse E23 D14, so pkg sees the base
   copies as providers, for these libraries too. Otherwise a FreeBSD GNUstep or GTK package brings second
   copies.
5. **Not `/System/Library/Libraries` for the support libraries.** That directory is GNUstep's
   `GNUSTEP_SYSTEM_LIBRARIES`. Plain C libraries there would not be found by non-GNUstep consumers
   through pkg-config.
6. **Developer tools (`NextBSD-toolchain`)** at `/usr/bin` and `/usr/lib/clang` (§2). Not `/Developer`,
   which is Gershwin's checkout.

**Open sub-question:** libpng is needed by freetype (in nextbsd-xlibs, optional PNG glyphs) and by cairo.
If png builds in nextbsd-gnustep-support (`/usr`), after xlibs, then freetype is built without PNG. Either
move png down into nextbsd-xlibs (into `/usr/X11`, as Apple did) or accept the loss. This is for the
repo-boundary audit (Q5).

### 3.3 Gershwin's path assumptions

The Gershwin sources hard-code FreeBSD-package locations. They keep working only while those packages sit
in `/usr/local`. Each needs a Gershwin-side change, a search path, or a NextBSD compatibility link once the
stack moves to `/usr/X11` and `/usr`.

| Assumption | Where (gershwin-components `dev` unless noted) |
|---|---|
| X server at `/usr/local/bin/X`, `/usr/local/bin/Xorg` | `LoginWindow/LoginWindow_main.m:370,546,549`; `LoginWindow/LoginWindow.m:2987` |
| `setxkbmap`, `xinput`, `xbacklight` in `/usr/local/bin` | `LoginWindow/KeyboardManager.m:453`, `Keyboard/KeyboardBackend.m:9`, `Mouse/MouseBackend.m:48`, `Energy/EnergyBackend.m:282-317` |
| xkb rules at `/usr/local/share/X11/xkb/rules/base.lst` | `Keyboard/KeyboardController.m:377` |
| fontconfig and DRI drop-ins under `/usr/local/etc/fonts/conf.d` and `/usr/local/share/drirc.d` | `fontconfig/GNUmakefile:11`, `initgfx/GNUmakefile:11` |
| ldconfig hint written to `/usr/local/libdata/ldconfig/gershwin` | `DirectoryServices/nss_gershwin/GNUmakefile:36-37` |
| rc.d script to `/usr/local/etc/rc.d/dshelper` | `DirectoryServices/dshelper/GNUmakefile:28-29` (unused under launchd) |
| Library probes at `/usr/local/lib/libvncclient.so`, `libfreerdp2.so`, `/usr/local/include/dns_sd.h` | `RemoteDesktop/GNUmakefile:45,74`, `NetworkBrowser/GNUmakefile:58,68` |
| `-I/usr/local/include -L/usr/local/lib` | minibus, BhyveAssistant, CreateLiveMediaAssistant makefiles |
| D-Bus at `/usr/local/bin/dbus-daemon` and `dbus-uuidgen` | gershwin-desktop `targets/nextbsd/build.sh:245,248`, and the overlay `org.freedesktop.dbus-system.plist` |
| GNUstep in the **System** domain everywhere | `-DGNUSTEP_INSTALL_TYPE=SYSTEM` in every app build; `GNUSTEP_INSTALLATION_DOMAIN=SYSTEM` |
| GNUstep tools on `PATH` from `/System/Library/Tools` | `gershwin-components/GNUmakefile:7-9` |
| Homes in `/Local/Users` | `dscli init`; `build.sh:258-259`. **This matches NextBSD.** |

---

## 4. What NextBSD must provide for (c)

| # | Item | Lands in |
|---|---|---|
| 1 | clang/clang++/lld 19.1.7 + LLVM binutils (`ar`, `nm`, `ranlib`, `strip`, `objcopy`, `readelf`, `objdump`) + clang resource headers, **built to run on NextBSD**, at `/usr/bin` and `/usr/lib/clang/19` | `NextBSD-toolchain` (optional), built in nextbsd-toolchain |
| 2 | GNU make, pkgconf (with `/usr/libdata/pkgconfig:/usr/X11/lib/pkgconfig` in its default path) | `NextBSD-toolchain` |
| 3 | Optional tier: cmake; autoconf and automake with perl (or a Gershwin change that removes the need) | `NextBSD-toolchain` (or a separate `-extras` package) |
| 4 | git | `NextBSD-contrib` (base tool) or `NextBSD-toolchain` |
| 5 | The host build tools in the CI image: the 19.1.7 cross clang (E23 #10) and the build tools (E23 #13). **New:** a host GNUstep stage (libobjc2, gnustep-make, minimal gnustep-base) for `plmerge`. Never ships | nextbsd-toolchain image, or a nextbsd-gnustep CI stage |
| 6 | Non-Mach libdispatch and BlocksRuntime (`/System/Library/Libraries`), libobjc2, gnustep-make (configured for native use, `gershwin` layout), gnustep-base (with a NextBSD `cross.config`, mDNS via base `libdns_sd`), libs-corebase, gnustep-gui, gnustep-back (cairo), at Gershwin's pins plus its core patches; the GNUstep daemons' launchd jobs (`gdomap`, `gdnc` if wanted) | `NextBSD-gnustep`, from the new nextbsd-gnustep repo |
| 7 | Support libraries with headers and `.pc` files: X-dependent ones in `/usr/X11`, the rest in `/usr`; **plus libsndfile** (and libiconv, or a terminal patch) | `NextBSD-xlibs` and `NextBSD-gnustep-support` (other audits) |
| 8 | ffmpeg in the sysroot before nextbsd-gnustep, if libs-gui movie support is kept | `NextBSD-gershwin-support` (build-order change) |
| 9 | pkg: base provides these libraries (E23 D14, extended) | nextbsd-pkg |

## 5. Risks and open questions

1. **Gershwin coupling (biggest).**
   - Gershwin builds GNUstep from master-branch commits, 1,294 commits past gui-0.32.0, with about 49 core
     patches on dev, and moves its pins often.
   - If `NextBSD-gnustep` lags, Gershwin's apps are built against a different GNUstep than the one Gershwin
     tests.
   - Need agreement on: who owns the pins (NextBSD follows Gershwin's `Repositories.csv`); main or dev; and
     whether Gershwin's `make install` and Software Update skip the core when the OS provides it.
2. **Writing into pkg-owned `/System`.**
   - Gershwin's `make install` reinstalls the core over `/System`.
   - `plistupdate/setup-integration.sh` edits `/System/Library/Makefiles/Instance/*.make` in place (pkg
     checksums will then fail). It needs to become a tools-make patch carried in nextbsd-gnustep, or go
     upstream.
   - Gershwin's `make uninstall` on NextBSD deletes **every** `/System/Library/*` except `Caches`,
     `Extensions` and `LaunchDaemons` (`Makefile:53-70` on main). That includes `LaunchAgents`, which
     nextbsd-userland ships today, and would include `NextBSD-gnustep`'s files. **This is a live hazard
     today**, independent of E24.
3. **Cross-build leakage.** `config.make`, `base.make` and `back.make` record the build-time `CC`,
   `CPPFLAGS` and `LDFLAGS`. Sysroot or stage paths left in the shipped files break on-machine development.
   It needs a post-install check: grep the staged makefiles for the stage path and fail.
4. **`plmerge` failures are silent for apps.** The `-` prefix in `application.make:293` means a missing host
   `plmerge` yields apps with incomplete `Info-gnustep.plist` and no build error. CI should check that
   `plmerge` is on `PATH` before building.
5. **Two libdispatch copies.**
   - Base's Mach-backend libdispatch is broken for GNUstep's fd sources
     (`install-system-domain.sh:87-98`: the `EV_FORCEONESHOT` and udata identity issue).
   - The Darwin pattern is one libdispatch. Fixing the Mach backend on FreeBSD kqueue would let GNUstep use
     `libsystem_dispatch` and drop the second copy.
   - Open: keep two, as today, or fix. That is a nextbsd-userland question.
6. **Hidden dependencies.** libsndfile (only through portaudio), libiconv (terminal), git, perl and robin-map
   are not on the direction page. libXt, libXcomposite and portaudio have no consumer in the sources:
   confirm each before building.
7. **Build-order cycles.** libs-gui (movie) and libs-av need ffmpeg from nextbsd-gershwin-support. libs-av
   and Gershwin's apps are also Gershwin territory. Open: build nextbsd-gnustep after gershwin-support, or
   disable movie support and leave libs-av to Gershwin.
8. **The toolchain package is a Canadian cross** (built on Linux, running on FreeBSD), which E23 #10 doesn't
   scope yet. Its size, about 150–250 MiB, is an estimate. Check whether `LLVM_LINK_LLVM_DYLIB` beats
   static linking.
9. **The uname is NextBSD.** Every on-machine configure needs `--build=<arch>-nextbsd-freebsd` and CMake
   `CMAKE_SYSTEM_NAME=FreeBSD`. Shipping `config.guess`/`config.sub` and CMake platform support for
   `NextBSD` (or a `uname -s` compatibility shim for builds) would remove those Gershwin workarounds. Open.
10. **Headers and static libraries in base.** Base ships 25 MiB of headers and 89 MiB of static libraries
    that only matter for compiling. On Darwin these live in the CLT SDK. Moving them into
    `NextBSD-toolchain`, a `-dev` split, would save about 115 MiB on every non-developer install. Open, for
    compat; CI's sysroot keeps them either way.
11. **arm64.** gershwin-developer has no arm64 or NextBSD CI job (`.github/workflows/build.yml`). The live
    image is amd64 only. (c) gives arm64 a prebuilt GNUstep for the first time, but Gershwin's apps would
    still be built natively on arm64 with `NextBSD-toolchain`.
12. **Main vs dev drift.** Today the image builds from gershwin-developer `dev`. dev's `nextbsd.txt` still
    lists ImageMagick7 and adds libXtst, and #79 targets main. The direction page should track dev's list
    too.
