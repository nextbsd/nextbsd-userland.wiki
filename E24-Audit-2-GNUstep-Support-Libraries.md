# E24 audit 2: the `nextbsd-gnustep-support` libraries, ICU (Q2), TLS (Q3), pixman (Q5) and freeglut

> Audit for the [E24 GNUstep & Gershwin requirements plan](E24-GNUstep-Gershwin-Requirements-Direction), 2026-10-24. Read-only research; nothing was changed or triggered. Written before two later decisions: the Gershwin-only repo was renamed `nextbsd-gershwin-support` (applied here) and xdotool moved into it.

Epic: nextbsd/nextbsd#574. Direction page: `E24-GNUstep-Gershwin-Requirements-Direction`. Read-only audit, 2026-10-24.

**Markers:** **[V]** = verified in source, metadata or binaries (cited). **[I]** = inference or estimate.

**Sources read:**
- **GNUstep:** shallow clones of `gnustep/libs-base` (HEAD `f336076`, 2026-10-23), `libs-gui` (`cacd5cb`), `libs-back` (`d378734`), `libs-corebase`, `libs-opal`, `libs-quartzcore`, `libs-av`, `tools-make`, `libobjc2`. Gershwin pins older commits (libs-base `5bda522` and so on, in `gershwin-developer/Library/Scripts/checkout.sh`). The configure checks quoted here are long-standing [I].
- **Gershwin:** `gershwin-developer` (main `0aabacd` plus the `dev` branch via the API), `gershwin-components`, `gershwin-desktop`, `gershwin-workspace` and the other Gershwin app repos.
- **NextBSD:** `nextbsd-userland` (`2b67a30`: `build-userland.sh`, `src/swift-foundation-icu`, `src/libCoreFoundation/Makefile`) and `nextbsd-contrib`. Also the `continuous` tarballs `nextbsd-base-amd64.tar.gz` (freebsd-compat, 27,508 entries) and `nextbsd-userland-amd64.tar.gz` (752 entries), inspected with `nm -D` and an ELF dynamic-section reader.
- **FreeBSD:** `pkg.freebsd.org/FreeBSD:15:amd64/latest/packagesite.pkg` (versions, options, dependencies, `shlibs_*`), plus the downloaded `.pkg` files of each library to split their contents into lib, dev, doc and other. They're read as reference only, never as build input.
- **Upstream release lists:** GitHub API, gitlab.freedesktop.org, gitlab.gnome.org, gitlab.com (libtiff, gnutls), ftp.gnu.org, gnupg.org, sqlite.org, downloads.xiph.org and sourceforge (giflib).

---

## 0. Summary

| Item | Verdict |
|---|---|
| The set | 13 libraries, **after two corrections**:<br>• **drop `portaudio`**: nothing links it;<br>• **add `libsndfile`**: gnustep-gui's NSSound needs it together with libao, and today it arrives only by accident through portaudio → jackit → libsamplerate. |
| GnuTLS | Built minimal: **nettle + gmp** are the only new dependencies. libtasn1 and libunistring use GnuTLS's bundled copies; p11-kit, libidn2 and tpm are off. |
| freeglut | **Drop it.** No GLUT symbol is used anywhere. But **`libGLU` must be kept** (ItemFlow, Player and libs-quartzcore call `gluPerspective`/`gluBuild2DMipmaps`). It is pulled in today only through freeglut. Put it in nextbsd-mesa (mesa/glu 9.0.3). |
| Build order | Depends **only on nextbsd-xlibs** (if pixman moves there). Not on nextbsd-mesa, not on nextbsd-xlibre. |
| **Q2 ICU** | swift-foundation-icu as NextBSD builds it **exports the standard, unprefixed, unversioned ICU C API** (it's built with `U_DISABLE_RENAMING=1`). The fix is small, in nextbsd-userland:<br>• `icu-uc`/`icu-i18n`/`icu-io` `.pc` files;<br>• a `unicode/` compat include directory;<br>• `U_DISABLE_RENAMING=1` made the installed headers' default.<br>No `libicuuc`/`libicui18n` names. **Also: the library is actually ICU 76.1, not 74.** |
| **Q3 TLS** | **Keep GnuTLS** (minimal). gnustep-base's TLS (`GSTLS`, which NSURLConnection/NSStream/NSFileHandle use for https) is GnuTLS-only. The OpenSSL bundle was removed in 1.25.0, and Gershwin uses NSURLConnection heavily. Base OpenSSL keeps serving curl (NSURLSession). |
| **Q5 pixman** | **Move pixman to nextbsd-xlibs.** Also needed in xlibs: an expat answer for fontconfig, freetype built without libpng, and `libXcursor` (libs-back uses it, and it isn't in nextbsd-xlibs#3's list). |

---

## 1. Per library

### 1.1 Pins, build systems and consumers

**Sonames:** keep FreeBSD's sonames (from `shlibs_provided` [V]) so FreeBSD binaries keep working, the same rule as E23 D4.

| Library | Upstream (pin) | Build | Soname | Consumer (required / optional) |
|---|---|---|---|---|
| **libjpeg-turbo** | github libjpeg-turbo, **3.2.0** (2026-06-30; FreeBSD has 3.1.4.1, which is the fallback) | CMake. `-DWITH_JPEG8=ON` to keep `libjpeg.so.8` [V FreeBSD soname]; `-DWITH_TURBOJPEG=OFF`. **amd64 SIMD needs NASM/Yasm on the build host**; arm64 Neon uses intrinsics [I] | `libjpeg.so.8` | **gnustep-gui: required**<br>• `configure.ac:275` `AC_MSG_ERROR([libjpeg not found.])` unless `--disable-jpeg`;<br>• pkg-config `libjpeg` [V].<br>libtiff (JPEG codec); libs-opal `-ljpeg` [V] |
| **libpng** | pnggroup/libpng **1.6.59** | CMake or autotools (generated `configure` in the tarball). zlib from base | `libpng16.so.16` | **gnustep-gui: required** (`configure.ac:393` `libpng not found`, pkg-config `libpng` [V]). **cairo: required** (PNG surfaces). Gershwin Phone `-lpng`, libs-opal |
| **libtiff** | gitlab.com libtiff **4.7.2** (2026-06-27) | CMake (or autotools):<br>• on: `-Djpeg=ON -Dzlib=ON -Dlzma=ON`;<br>• off: `-Djbig=OFF -Dlerc=OFF -Dlibdeflate=OFF -Dzstd=OFF -Dwebp=OFF -Dcxx=OFF -Dtiff-tools=OFF -Dtiff-docs=OFF -Dtiff-tests=OFF`.<br>FreeBSD's package pulls jbigkit, lerc, libdeflate and zstd [V], which aren't needed | `libtiff.so.6` | **gnustep-gui: required**: `configure.ac:343` "gnustep-gui will not compile without tiff"; pkg-config `libtiff-4` [V]. Gershwin Menu; libs-opal |
| **giflib** | sourceforge giflib **6.1.3** | Plain GNU Makefile (`make CC=… PREFIX=…`). Build only the library targets: the doc targets may want `xmlto` [I] | `libgif.so.7` | gnustep-gui: **optional** (`--disable-libgif`, `AC_CHECK_LIB(gif, DGifOpen)` [V]); used by NSBitmapImageRep's GIF support |
| **lcms2** | github mm2/Little-CMS **2.19.1** | autotools or meson. `--without-jpeg --without-tiff`: those only feed the `jpgicc`/`tificc` tools, which is why FreeBSD's package depends on jpeg and tiff [V] | `liblcms2.so.2` | **Gershwin only:** Color pane and ColorAssistant (`-llcms2`; Color skips its build if lcms2 is missing [V `Color/GNUmakefile:5-6`]). libs-opal (not built today). **Not used by base, gui or back** [V grep] |
| **libxml2** | GNOME libxml2 **2.15.4** (2026-09-01) | autotools, CMake or meson.<br>• on: `zlib`, `iconv` (libc);<br>• off: `-Dpython=disabled -Dreadline=disabled -Dhttp=disabled -Dicu=disabled -Dhistory=disabled -Ddocs=disabled`.<br>2.15 has no lzma option [V `meson_options.txt`] | `libxml2.so.16` | **gnustep-base: required** (`PKG_CHECK_MODULES([XML], [libxml-2.0 >= 2.3.0])`, else `AC_MSG_ERROR` unless `--disable-xml` [V]). GSXML, NSXMLDocument. Gershwin Help (GSXML) |
| **libxslt** | GNOME libxslt **1.1.45** (2025-11-30) | autotools or CMake (no meson file at v1.1.45 [V]). `--without-crypto` (drops libgcrypt and libgpg-error, which FreeBSD's package pulls in [V]), `--without-python`, `--without-plugins` | `libxslt.so.1`, `libexslt.so.0` | gnustep-base: **optional** (`PKG_CHECK_MODULES([XSLT], [libxslt >= 1.0])`, warning only [V]). **Used:** gershwin-workspace metadata extractors call `-[GSXMLDocument xsltTransform:]` (XmlExtractor, OpenOfficeExtractor, AbiwordExtractor) [V] |
| **gnutls** | gitlab.com gnutls **3.8.13** (2026-04-29). (`ftp.gnu.org/gnu/gnutls`'s "5.0.x" files are guile-gnutls, not GnuTLS [V].) | autotools. See §4.3 for the minimal configure | `libgnutls.so.30` | **gnustep-base: required unless `--disable-tls`** (§4.1) |
| ↳ **nettle** (+hogweed) | ftp.gnu.org **3.10.2**. **Not 4.0**: GnuTLS 3.8.13 asks for `nettle >= 3.10` [V `m4/hooks.m4:71`]; whether it builds against 4.0's changed API is unverified [I] | autotools, `--enable-fat` on amd64 and arm64 [I], `--disable-documentation`. Its `libcrypto` link is only for the benchmark tool [I] | `libnettle.so.8`, `libhogweed.so.6` | GnuTLS (required) |
| ↳ **gmp** | gmplib **6.3.0** (2023; still the latest) | autotools, `--enable-fat` (amd64), `--disable-cxx`, `CC_FOR_BUILD=cc` | `libgmp.so.10` | hogweed and GnuTLS (required; `AC_CHECK_LIB(gmp, __gmpz_cmp)` [V]). The `--with-nettle-mini` alternative uses mini-gmp, which isn't side-channel hardened; not recommended [I] |
| ↳ libtasn1 | **bundled**: `--with-included-libtasn1` [V `hooks.m4:111`]. (Standalone would be 4.21.0.) | — | — | GnuTLS |
| ↳ libunistring | **bundled**: `--with-included-unistring` [V `configure.ac:513`]. (Standalone 1.5.) | — | — | GnuTLS |
| ↳ p11-kit | **dropped**: `--without-p11-kit` [V `configure.ac:930`] | — | — | (PKCS#11 tokens and p11-kit trust; not needed) |
| ↳ libidn2 | **dropped**: `--without-idn` [V `configure.ac:733`] | — | — | (IDNA2008 host names in certificates; §7) |
| **libffi** | github libffi **3.8.0** (2026-08-08; FreeBSD has the same) | autotools | `libffi.so.8` | **gnustep-base: required** for NSInvocation/forwarding (`configure.ac:3362` `AC_MSG_ERROR … libffi does not appear to be working` [V]). Cross-building needs `cross_ffi_ok` (the run test, `configure.ac:3354`) [V] |
| **cairo** | freedesktop cairo **1.18.6** (2026-09-20; FreeBSD 1.18.2) | **meson only**:<br>• on: `-Dxlib=enabled -Dxcb=enabled -Dfreetype=enabled -Dfontconfig=enabled -Dpng=enabled -Dzlib=enabled`;<br>• off: `-Dglib=disabled -Dlzo=disabled -Dspectre=disabled -Dsymbol-lookup=disabled -Dtests=disabled -Dgtk_doc=false -Dxlib-xcb=disabled -Dtee=disabled`.<br>The options are verified in 1.18.6's `meson.options` [V]. FreeBSD's package pulls glib and lzo2 [V], which aren't needed | `libcairo.so.2` | **gnustep-back: its default backend**. `BUILD_GRAPHICS=cairo` (`configure.ac:274`) needs `cairo`, `cairo-ft`, `cairo-xlib` and `fontconfig` [V `:496-501`]. Without cairo, back falls back to `xlib`/`art`. Also libs-opal and gershwin-desktop |
| **libsndfile** (**new**, not in `nextbsd.txt`) | github libsndfile **1.2.2** (2023) | CMake, `-DENABLE_EXTERNAL_LIBS=OFF -DENABLE_MPEG=OFF -DBUILD_PROGRAMS=OFF -DBUILD_EXAMPLES=OFF -DBUILD_TESTING=OFF`. Gives WAV/AIFF/AU/CAF etc.; no FLAC, Vorbis, Opus or MP3 [I] | `libsndfile.so.1` | **gnustep-gui NSSound**: it builds the `Sndfile`/`AudioOutput` bundles **only if both `sndfile.h` and `ao/ao.h` are found** (`configure.ac:588-597`) [V]. Silently skipped otherwise |
| **libao** | xiph **1.2.0** (2014; the last release tarball. The `1.2.2` tag from 2016 has no tarball on downloads.xiph.org [V 404]) | autotools; OSS plugin only, `--disable-pulse --disable-esd --disable-arts --disable-nas` [I] | `libao.so.4` | gnustep-gui NSSound `AudioOutput` bundle (`-lao`) [V]. Gershwin Player (`pkg-config --libs ao`) [V] |
| **sqlite3** | sqlite.org **3.54.1** (`sqlite-autoconf-3540100`) | autosetup `configure` (3.49+; cross support to confirm [I]). `--disable-readline --enable-fts5 --enable-rtree --disable-tcl` | `libsqlite3.so.0` | **Gershwin only:** PackageManager (`pkg-config --libs sqlite3`) [V]. Not used by any GNUstep library [V grep]. Base has only FreeBSD's **private** `libprivatesqlite3.so.0` (`/usr/include/private/sqlite3`) [V], which shouldn't be exposed |
| ~~portaudio~~ | (v19.7.0, 2021) | — | — | **Nothing links it** [V grep of every GNUstep and Gershwin repo]:<br>• gnustep-gui moved from portaudio (ReleaseNotes 0.10.1) to libsndfile + libao;<br>• `Phone/SIPManager.m` and `libs-av/AVMIDIPlayer.m` only name "portaudio" as a runtime driver string for baresip and fluidsynth. **Drop it** |
| ~~freeglut~~ | (3.8.0) | — | — | **No GLUT use** (§6). **Drop it**, but keep **libGLU** (§6) |

### 1.2 Dependencies, and where each one comes from

Where they come from:
- **Base** = FreeBSD/NextBSD base, checked in the `nextbsd-base-amd64` tarball [V]. Base has:
  - `libz` (`zlib.pc`), `libbz2` (`bzip2.pc`), `liblzma` (`liblzma.pc`), `libcrypto`/`libssl` (`openssl.pc`) and `iconv` in libc;
  - `libbsdxml.so.4`, which is expat 2.7.5 under the name `bsdxml.h`, with standard `XML_*` symbols;
  - `libzstd` and `sqlite3` only as **private** libraries (`libprivatezstd`, `libprivatesqlite3`, with headers under `/usr/include/private/`).
- **E23** = nextbsd-xlibs (the plan, and nextbsd-xlibs#3).
- **here** = nextbsd-gnustep-support.

| Library | Dependencies |
|---|---|
| libjpeg-turbo | libc. **Build tool:** NASM (amd64 SIMD) |
| libpng | zlib (base), libm |
| libtiff | jpeg (here), zlib, liblzma (base) |
| giflib | libc |
| lcms2 | libm, libthr |
| libxml2 | zlib (base), iconv (libc) |
| libxslt | libxml2 (here) |
| gmp | libc |
| nettle | gmp (here) |
| gnutls | nettle, hogweed, gmp (here); zlib (base); bundled libtasn1 and libunistring |
| libffi | libc |
| libsndfile | libc, libm |
| libao | libthr; OSS (`/dev/dsp`) at runtime |
| sqlite3 | libm, libthr, zlib (base) |
| cairo | **from E23 (xlibs):** X11, Xext, Xrender ≥ 0.6, xcb, xcb-render, xcb-shm, freetype2 ≥ 2.10, fontconfig ≥ 2.13 [V cairo `meson.build`]. **pixman-1** is E23 too (xlibre today, xlibs after Q5). **Here:** libpng. **Base:** zlib |

### 1.3 Installed size

How the sizes are measured:
- **Runtime** is the `lib/*.so*` content of FreeBSD 15's amd64 package [V, measured from the downloaded `.pkg` files].
- **Dev** is headers, `.pc`, `.a` and cmake files.
- The trimmed configurations above should come in at or below these figures [I].

| Library | Runtime MiB | Dev MiB | FreeBSD package closure (pkgs / MiB) [V] |
|---|---|---|---|
| jpeg-turbo | 0.72 (≈0.5 without turbojpeg [I]) | 1.19 | 1 / 2.5 |
| libpng | 0.23 | 0.72 | 1 / 1.1 |
| libtiff | 0.57 | 0.10 | 7 / 13.6 |
| giflib | 0.04 | 0.07 | 1 / 0.9 |
| lcms2 | 0.47 | 0.96 | 8 / 17.6 |
| libxml2 | 1.27 | 2.36 | 3 / 6.8 |
| libxslt | 0.31 | 0.64 | 7 / 20.0 |
| gnutls | 2.50 (incl. the `-openssl` and `xx` libs, which we drop) | 0.36 | 13 / 34.3 |
| nettle | 2.42 | 3.79 | (in gnutls) |
| gmp | 0.51 | 1.43 | (in gnutls) |
| libffi | 0.04 | 0.10 | 1 / 0.2 |
| cairo | 1.53 (incl. gobject and script-interpreter, which we drop) | 0.17 | 25 / 374.7 |
| libsndfile | 0.57 | 0.05 | 7 (codecs) |
| libao | 0.04 | 0.06 | 1 / 0.2 |
| sqlite3 | ≈1.5–3.6 [I; FreeBSD's lib dir 3.63] | 0.70 | 2 / 7.1 |
| *(dropped)* portaudio | 0.37 | 0.39 | **46 / 438.9** (jackit → python, dbus …) |
| *(dropped)* freeglut | 0.35 | 0.70 | 15 / 19.4 |
| *(moved to mesa)* libGLU | 0.59 | 0.02 | — |

**Estimated `NextBSD-gnustep-support` package [I]:**
- about **13–15 MiB of runtime libraries**;
- about **12 MiB more of dev files**, if headers and `.pc` ship. That's needed only if GNUstep is built on the machine (Q1).

**For comparison, from FreeBSD packages [V]:**
- the current 14-item set's closure is **75 packages, 510 MiB**;
- the corrected set (with libsndfile, without portaudio, freeglut or cairo) is 36 packages, 100 MiB;
- the whole `nextbsd.txt` closure today is 185 packages, 4,010 MiB.

---

## 2. Build order

**Inside `nextbsd-gnustep-support`** (one `build_<name>()` per component, `build-contrib.sh` style). Each install goes into a sysroot overlay, so later components find it, and the runtime subset goes into `DESTDIR` (as E23 audit 3 §4.1 describes).

```
tier 0 (base only)   libffi  giflib  jpeg-turbo  libpng  gmp  libsndfile  libao  sqlite3  libxml2
tier 1               libtiff (jpeg)   lcms2   libxslt (libxml2)   nettle (gmp)
tier 2               gnutls (nettle, hogweed, gmp)
tier 3               cairo (pixman, freetype, fontconfig, X11/Xext/Xrender/xcb* from nextbsd-xlibs; libpng)
```

**Against E23's repos (after Q5):**

```
nextbsd-toolchain ─► nextbsd-xlibs ─┬─► nextbsd-mesa ─► nextbsd-xlibre
                                     │        └─► (libGLU, recommended here, §6)
                                     └─► nextbsd-gnustep-support ─► nextbsd-gershwin-support ─► GNUstep/Gershwin
```

- **nextbsd-gnustep-support needs only nextbsd-xlibs** (for cairo), and only if pixman moves there.
  - It doesn't need nextbsd-mesa: cairo 1.18 has no GL backend [I].
  - It doesn't need nextbsd-xlibre.
  - Tiers 0–2 could even build before xlibs.
- **GNUstep itself** (libs-back) additionally needs Mesa's `libGL` for its GLX check (`configure.ac:374` `AC_CHECK_LIB(GL, glXMakeContextCurrent)`) [V]. So the GNUstep build, not this repo, comes after nextbsd-mesa.
- **nextbsd-gershwin-support** should build after this repo: ffmpeg, freerdp and libvncserver can use its jpeg, png and libxml2 [I; another audit's scope].

---

## 3. Q2: ICU naming

### 3.1 What GNUstep expects [V]

| Component | Check | Fallback |
|---|---|---|
| **gnustep-base** `configure.ac:3860-3874` | `PKG_CHECK_MODULES([ICU_I18N], [icu-i18n > 49.0])` plus 15 `unicode/*.h` headers. Then `PKG_CHECK_MODULES([ICU_UC], [icu-uc > 49.0])` plus `unicode/utext.h` | None: `AC_MSG_ERROR([No useable ICU installation found])` unless `--disable-icu` (MinGW's `icu.h` only). (Note the upstream typo `HAVE_ICU_I81N` in the failure branch.) |
| **gnustep-gui** `configure.ac:513-555` | `AC_CHECK_ICU` (icu-config), then pkg-config `icu-i18n > 49.0` | Link test `-licui18n -licuuc -licudata`. Warning only: gui builds without ICU |
| **libs-corebase** (built by gershwin-developer's `dev` branch) `configure.ac:124` | `PKG_CHECK_MODULES([ICU], [icu-i18n > 49.0])`, **required** | — |

- No component asks for `icu-io`.
- Sources include `<unicode/xxx.h>` (about 30 includes across base, gui and corebase) or `<icu.h>` (Windows only) [V].
- About 130 distinct ICU C functions are used. **All of them exist in swift-foundation-icu** [V, symbol grep]. They cover `ucol`, `udat`, `udatpg`, `unum`, `ucal`, `uregex`, `usearch`, `ubrk`, `utext`, `ucnv`, `utrans`, `ulocdata`, `ucurr`, `unorm2` and `uset`.

### 3.2 What NextBSD's swift-foundation-icu provides [V]

**Library:**
- `/usr/lib/system/lib_FoundationICU.so` (40.8 MB), **SONAME `lib_FoundationICU.so`** (no version);
- RUNPATH `$ORIGIN`; NEEDED `libc++`, `libcxxrt`, `libm`, `libgcc_s`, `libc`;
- symlinks `libicucore.so`, `libicucore.so.74` and `lib_FoundationICU.so.74` (`build-userland.sh:534-538`).

**Symbols:**
- **Standard, unprefixed, unversioned C API:** `ucol_open`, `udat_open`, `u_strlen`, `ucnv_open`, `utrans_open`, `u_fopen` (io) and so on. There are 5,925 dynamic symbols, with **0 `swift_*` and 0 `*_74`/`*_76`**.
- The C++ API is in the unversioned namespace `icu::` (`_ZN3icu…`, 2,288 symbols).
- This is because NextBSD's vendored `CMakeLists.txt:55-61` forces `U_DISABLE_RENAMING=1`. Upstream swift-foundation-icu sets it to 1 only on Darwin; elsewhere it exports `swift_`-prefixed names.

**Headers:**
- 211 headers in **`/usr/include/_foundation_unicode/`**. There's no `unicode/` directory, and they include each other as `<_foundation_unicode/…>`.
- No `.pc` files are installed (the userland tarball's only `.pc` is `libsystem_kernel.pc`).

**Version: it is ICU 76.1, not 74.**
- `uvernum.h` says `U_ICU_VERSION "76.1"`, `U_ICU_VERSION_MAJOR_NUM 76`, Unicode 16.0.
- The embedded data package is `icudt76l`, decoded from `icu_packaged_main_data.0.inc.h`. It holds 4,855 items, including **197 converter tables (`.cnv`)**, the break iterators and the dictionaries. So the data is full ICU data, not trimmed.
- "74" comes from the upstream README's version matrix (`0.0.10 and above → 74.0`) and the vendoring note. Both are stale.

**Consumer trap:**
- The installed `uconfig.h` defaults `U_DISABLE_RENAMING` to **0** on non-Apple platforms (`uconfig.h:101-110`).
- So any consumer that doesn't pass `-DU_DISABLE_RENAMING=1` gets `ucol_open` → `swift_ucol_open` or `ucol_open_76` from `urename.h`, and **fails to link**.
- libCoreFoundation works only because its Makefile adds `-DU_DISABLE_RENAMING=1` (`src/libCoreFoundation/Makefile:172-183`).
- Apple's additions under `APPLE_ICU_CHANGES` use explicit enum values (e.g. `UNUM_FORMAT_WITH_FULL_PRECISION = 48`, `UADAT_CYCLIC_ZODIAC_NAMES = 128`). So consumers that don't define `APPLE_ICU_CHANGES` stay ABI-compatible [V spot-check, I in general].

### 3.3 Recommendation

**Fix it in nextbsd-userland. Don't add `libicuuc`/`libicui18n` names, and don't patch GNUstep's configure.**

1. **Make the headers safe by default.** Patch the vendored `uconfig.h` (with a `freebsd-launchd-mach patch` comment, as the other vendored patches have) so that `U_DISABLE_RENAMING` defaults to `1`, matching how the library is built. This is what Apple does for `__APPLE__`. Every consumer then works without a special flag.
2. **Add a `unicode/` include path without polluting `/usr/include`.** Install `/usr/include/icucore/unicode` as a symlink to `../_foundation_unicode`. The names are a suggestion.
   - Don't add a global `/usr/include/unicode`. It would shadow FreeBSD-package ICU headers for third-party builds that forget `-I/usr/local/include`, and those builds would then link versioned pkg symbols against unversioned headers [I].
3. **Install `icu-uc.pc`, `icu-i18n.pc` and `icu-io.pc`** in `/usr/libdata/pkgconfig` (FreeBSD's base `.pc` directory):
   ```
   prefix=/usr
   libdir=${prefix}/lib/system
   includedir=${prefix}/include/icucore
   Name: icu-i18n
   Description: ICU (Apple swift-foundation-icu, libicucore)
   Version: 76.1
   Cflags: -I${includedir} -DU_DISABLE_RENAMING=1
   Libs: -L${libdir} -licucore
   ```
   - `-licucore` is the Darwin name. It resolves to `DT_NEEDED lib_FoundationICU.so` through the SONAME.
   - `-L/usr/lib/system` is needed: that directory isn't on the default link path (gershwin-developer documents the same problem for `libdns_sd`).
   - `-DU_DISABLE_RENAMING=1` is belt-and-braces alongside step 1.
4. **Fix the version labels.** Change `libicucore.so.74` and `lib_FoundationICU.so.74` to `.76` (or drop them: nothing can link to them, because the SONAME carries no version). Correct "ICU 74" in `PORTING_README.md` and on the E24 direction page.
5. **Don't create `libicuuc.so`/`libicui18n.so`/`libicudata.so`.**
   - Only gnustep-gui's last-resort fallback uses them, and the `.pc` files make that unreachable.
   - They would also suggest that base satisfies FreeBSD packages linked against `libicuuc.so.76`, which it can't: those want the `_76` symbols [I].
   - pkg's provides list (D14-style) must **not** advertise ICU.
6. **If nextbsd-userland can't change in time:** GNUstep can be configured with `ICU_I18N_CFLAGS`/`ICU_I18N_LIBS`/`ICU_UC_CFLAGS`/`ICU_UC_LIBS` (base), `ICU_CFLAGS`/`ICU_LIBS` (gui and corebase). Setting both variables of a `PKG_CHECK_MODULES` pair skips pkg-config. A compat `unicode/` directory is still needed, so this is a workaround only.

---

## 4. Q3: TLS

### 4.1 What gnustep-base uses TLS for [V]

- **GnuTLS only.**
  - `configure.ac:3714-3770`: `--disable-tls`, "Disable use of GNUTLS". It's pkg-config `gnutls` or `AM_PATH_TLS(1.4.0)`; libgcrypt is needed only for GnuTLS older than 2.12.
  - **Without GnuTLS, configure fails** unless `--disable-tls` is given. It warns that this "will disable SSL/TLS/HTTPS in NSStream, NSFileHandle, NSURLHandle and NSURLConnection".
- **Code:**
  - `Source/GSTLS.m`: the GnuTLS wrapper, session and credential handling, and `gnutls_certificate_set_x509_system_trust`;
  - its users: `GSSocketStream.m` (NSStream TLS), `NSFileHandle.m` (`sslClass`), `GSHTTPURLHandle.m`, `NSURLProtocol.m` (the HTTP/HTTPS protocol behind **NSURLConnection**), `NSSocketPort.m` (TLS Distributed Objects) and `externs.m`.
- **No OpenSSL option.**
  - NEWS for 1.25.0: "OpenSSL bundle removed since it didn't match GNUTLS support".
  - The remaining "OpenSSL" mentions are stale comments (`GSHTTPURLHandle.m:160`, `NSFileHandle.h:272`), plus `SSL_CERT_FILE` honoured as a CA-file variable (`GSTLS.m:244-249`).
- **NSURLSession** is separate. It uses **libcurl** (`configure.ac:3998-4070`, pkg-config `libcurl ≥ 7.61`), so its TLS is whatever curl uses. That's base OpenSSL with nextbsd-contrib's curl.
- **Gershwin depends on the GnuTLS path:**
  - `gershwin-components` has **70 `NSURLConnection` references** and one `NSURLSession` [V]. These include the Assistants that download images from GitHub over https and `GSNetworkUtilities`.
  - A few components call libcurl directly or exec `curl`.
- **The trust store** is GnuTLS's compiled-in system trust. It can be overridden by the `GSTLSCAFile` default, `GS_TLS_CA_FILE` or `SSL_CERT_FILE`.

### 4.2 Options

| | Keep GnuTLS (minimal) | Use base OpenSSL |
|---|---|---|
| Work | Three autotools builds (gmp, nettle, gnutls) | A **new OpenSSL backend for GSTLS** in gnustep-base: rewrite about 2,000 lines of `GSTLS.m` and its stream glue, carried as a NextBSD patch or upstreamed. GNUstep removed the last one in 2017 |
| New libraries | nettle, hogweed, gmp (libtasn1 and libunistring bundled; p11-kit and libidn2 off) | none |
| Size [I] | About 5.5 MiB runtime: gnutls ≈2.0–2.5, nettle and hogweed ≤2.4, gmp 0.5, from the FreeBSD measurements. FreeBSD's full GnuTLS closure is 13 packages, 34 MiB [V] | 0 |
| Behaviour | Upstream-supported, what every GNUstep distribution ships | Diverges from upstream; NextBSD owns a TLS implementation |
| Cost | Two TLS stacks in the OS. GnuTLS has security releases several times a year, and each one is a manual rebuild (rebuild policy) | Maintenance of security-critical new code |
| Darwin pattern | Neither. Apple's answer is Security.framework/SecureTransport, which NextBSD doesn't have | Neither |

### 4.3 Recommendation: keep GnuTLS, minimal

Configure line:

```
./configure --host=<triple> --prefix=<Q7> \
  --with-included-libtasn1 --with-included-unistring \
  --without-p11-kit --without-idn --without-tpm --without-tpm2 \
  --disable-libdane --without-brotli --without-zstd --with-zlib=link \
  --disable-cxx --disable-openssl-compatibility --disable-doc --disable-manpages \
  --disable-nls --disable-tests --disable-tools \
  --with-default-trust-store-dir=/etc/ssl/certs
```

- The flags are from 3.8.13's `configure.ac` and `m4/hooks.m4` [V]. The exact spelling of `--disable-tools` and `--disable-manpages` should be checked against `./configure --help` [I].
- **Trust store:** `--with-default-trust-store-dir=/etc/ssl/certs` points at the hashed directory that base `certctl` maintains [I]. `/usr/share/certs/trusted/*.pem` ships in base [V]; `/etc/ssl` itself is created at install time. Using it gives NSURLConnection (GnuTLS) and NSURLSession/curl (OpenSSL) the same CA set.
- **No `libgnutls-openssl`:** it's off so there's no OpenSSL-lookalike API next to the real one.
- **Don't spread GnuTLS:** base OpenSSL stays the TLS for curl, wget and everything else. nextbsd-gershwin-support's freerdp, libvncserver and ffmpeg should use OpenSSL, not GnuTLS [I; that audit's call].
- **An OpenSSL backend for GSTLS** is the long-term option if two TLS stacks become a burden. It's worth raising upstream in GNUstep, not doing in E24.

---

## 5. Q5: pixman, and the other cross-repo dependencies

**Recommendation: move pixman from nextbsd-xlibre (nextbsd-xlibre#1) to nextbsd-xlibs (nextbsd-xlibs#3).**

**Why:**
- pixman has no X dependency at all (`libc`, `libm`, `libthr`) [V FreeBSD shlibs].
- It's needed by a **client** library (cairo) as well as by the server.
- E23's own principle puts nextbsd-xlibs under everything that both sides share, to avoid cross-repo cycles.
- If pixman stays in xlibre:
  - the GNUstep support build depends on the server repo;
  - at runtime, **`NextBSD-gnustep-support` would require `NextBSD-xlibre`** (the X server package) just for `libpixman-1.so.0`. That's wrong if X ever becomes optional (D13).
- **Cost:** none. It's one meson component (0.46.4) moved earlier in the order. xlibre still builds after xlibs and sees it.

**Other cross-repo dependencies to settle in nextbsd-xlibs (nextbsd-xlibs#3):**

| Need | From | Note |
|---|---|---|
| X11, Xext, Xrender, xcb (with the render and shm libraries, which libxcb builds by default) | xlibs | already planned |
| **freetype ≥ 2.10** | xlibs | Build it **without libpng**, as E23 audit 3 says, so xlibs doesn't need this repo's libpng (that would be a cycle). Cost: colour bitmap glyphs (CBDT/sbix emoji) don't render [I]. If they're ever wanted, move **libpng** into xlibs as well (it needs only base zlib). |
| **fontconfig ≥ 2.13** (2.18.3 planned) | xlibs | It **needs an XML parser**: 2.18.3 has `-Dxml-backend` (`auto`, `expat` or `libxml2`) [V `meson.options:20`]. libxml2 lives here, which would be a cycle. Options:<br>(a) a build-only shim in the xlibs sysroot: `expat.h` → `#include <bsdxml.h>`, plus `expat.pc` → `-lbsdxml`. Base `libbsdxml.so.4` is expat 2.7.5 with standard `XML_*` names [V], but `libbsdxml(3)` says it's for base use only [I];<br>(b) build upstream **expat** in xlibs (small, CMake/autotools).<br>**Recommend (b)**, the cleaner of the two. Also needs `gperf` on the build host (audit 3). |
| **libXcursor** | xlibs | **Missing from nextbsd-xlibs#3's list.** libs-back uses it for colour cursors (`AC_CHECK_LIB(Xcursor, XcursorImageCreate)`; optional and silent) [V]. Add it to nextbsd-xlibs#3 |
| libXmu, libXt, libXfixes, libXrandr, libXft | xlibs | libs-back checks for all of them [V]; all already planned |
| pixman | xlibs | this section |
| libGL/GLX | mesa | libs-back's GLX (a GNUstep build need, not this repo's) [V] |
| **libGLU** | mesa (recommended) | §6 |
| curl (≥ 7.61, OpenSSL) | nextbsd-contrib | gnustep-base NSURLSession [V]. Not a dependency of this repo |
| ICU `.pc` and compat headers | nextbsd-userland | §3; for GNUstep, not this repo |
| zlib, liblzma, libbz2, OpenSSL, iconv | base | present [V] |

---

## 6. freeglut and libGLU

**GLUT:** no `glut*` symbol and no `<GL/glut.h>` appear anywhere in libs-base, libs-gui, libs-back, libs-opal, libs-quartzcore, libs-corebase, libs-av, libs-steptalk or any Gershwin repo [V grep of `*.m`, `*.h`, `*.c` and makefiles]. **Drop freeglut.**

**libGLU is used** [V]:
- gershwin-components `ItemFlow/GNUmakefile:13` and `ItemFlow/Demo` link `-lGL -lGLU`; `ItemFlowView.m:240` calls `gluPerspective`;
- `Player/GNUmakefile:72` links `-lItemFlow -lGL -lGLU`;
- `Books` links `-lGL` only;
- libs-quartzcore (`CAGLTexture.m` `gluBuild2DMipmaps`, `CARenderer.m`, `<GL/glu.h>`) uses it, though Gershwin doesn't build quartzcore today.

**Today `libGLU` arrives only as freeglut's dependency** (`freeglut` → `libGLU`) [V packagesite]. So removing freeglut without adding GLU breaks the ItemFlow and Player builds.

**Recommendation:** build **mesa/glu 9.0.3** (meson, `-Dgl_provider=glvnd`, about 0.6 MiB, `libGLU.so.1`) in **nextbsd-mesa**:
- it's the same upstream family (freedesktop `mesa/glu`);
- it needs libglvnd's `libOpenGL`;
- it isn't a GNUstep-library dependency.

The fallback is nextbsd-gnustep-support, but that would make this repo depend on nextbsd-mesa.

---

## 7. Risks and open questions

1. **Silent feature loss.** gnustep-gui sound and libs-back Xcursor are both optional checks. Missing libsndfile, libao or libXcursor gives no error, just a quieter build.
   - **libsndfile**, in particular, is in no list today. It arrives through portaudio → jackit → libsamplerate [V].
   - Ticket it explicitly, and check the GNUstep configure summary in CI logs. Use the existing logs: no new tests.
2. **ICU:**
   - (a) Consumers must see `U_DISABLE_RENAMING=1` (§3.3, steps 1 and 3), or they fail to link.
   - (b) The "74" labels are wrong (it's 76.1).
   - (c) Base ICU can never satisfy FreeBSD-package ICU consumers, because their symbols are versioned. D14's "provides" must exclude ICU.
   - (d) libs-base's `Additions/Unicode.m` and libs-corebase's `CFStringEncoding.c` use `ucnv_*`. The converter data is present [V], so this is fine.
3. **GnuTLS:**
   - **Nettle 4.0** isn't known to work with GnuTLS 3.8.13. Pin 3.10.2 [I].
   - **GMP** cross-builds with clang need `CC_FOR_BUILD`, and `--enable-fat` on amd64. GMP's configure is touchy [I].
   - **Without p11-kit**, nothing reads PKCS#11 trust modules. **Without libidn2**, IDN host names in certificates are compared without IDNA2008 conversion [I].
   - **Every GnuTLS CVE** is a manual rebuild and republish of this package.
4. **Build-host tools:**
   - **NASM** (libjpeg-turbo SIMD, amd64) isn't yet in the nextbsd-toolchain image list (E23 P0 step 3). The alternative is `-DWITH_SIMD=OFF`, at about 2–4× slower JPEG decoding [I].
   - **gperf** (fontconfig) is needed on the build host too.
5. **Awkward upstream build systems:**
   - giflib's plain Makefile;
   - sqlite's newer autosetup `configure`, which hasn't been tried in a cross-build here [I];
   - libffi's run-test cache variable for cross builds (`cross_ffi_ok`, gnustep-base).
6. **Dormant or thin upstreams:**
   - libao's last release tarball is 1.2.0 (2014);
   - libsndfile's is 1.2.2 (2023);
   - libxslt has had one release since 2025-03; its last commit (2026-08) only removed its former maintainer from AUTHORS [V].
   - Expect to carry patches in `patches/`, with provenance. FreeBSD port patches can be read as reference.
7. **Repo boundary:** lcms2 and sqlite3 are **Gershwin-only** [V]. libao is shared by gnustep-gui and Gershwin's Player. Moving lcms2 and sqlite3 to nextbsd-gershwin-support is cleaner.
   - sqlite3 is also a Q4 candidate (Apple's SQLite), and libxml2 and libffi are Q4 candidates too.
   - If Q4 moves any of them to nextbsd-userland, this repo's tier 0 shrinks, but nothing else changes.
8. **portaudio drop:** confirm with the Gershwin maintainers. Phone/baresip lists portaudio as a possible audio driver name [V]. If baresip is ever packaged, its portaudio module would need it back. OSS works without it.
9. **Prefix (Q7) is still open.** cairo's `.pc` depends on X `.pc` files under `/usr/X11`. Whatever prefix this repo uses, GNUstep's build needs `PKG_CONFIG_LIBDIR` covering:
   - `/usr/libdata/pkgconfig` (base and ICU);
   - `/usr/X11/lib/pkgconfig`;
   - this repo's directory.

   It also needs the matching ldconfig hints (nextbsd-overlays#22 territory).
10. **Duplicate stacks (D14):** without `provides`, a user-added FreeBSD package that needs `libjpeg.so.8`, `libpng16.so.16` or `libcairo.so.2` installs second copies into `/usr/local`. Keeping FreeBSD's sonames (§1.1) is what makes a `provides` design possible.
11. **Open:** does cairo 1.18.6 cross-build cleanly with `-Dsymbol-lookup=disabled` and no glib? (It should [I].) (fontconfig 2.18.3 still accepts expat, confirmed [V].)
