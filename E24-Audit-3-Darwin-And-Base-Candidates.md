# E24 audit 03: Darwin-source candidates (Q4) and the base, userland and contrib items

> Audit for the [E24 GNUstep & Gershwin requirements plan](E24-GNUstep-Gershwin-Requirements-Direction), 2026-10-24. Read-only research; nothing was changed or triggered. Written before two later decisions: the Gershwin-only repo was renamed `nextbsd-gershwin-support` (applied here) and xdotool moved into it.

Epic: [nextbsd/nextbsd#574](https://github.com/nextbsd/nextbsd/issues/574).
Direction page: [E24-GNUstep-Gershwin-Requirements-Direction](https://github.com/nextbsd/nextbsd-userland/wiki/E24-GNUstep-Gershwin-Requirements-Direction).
Audit date: 2026-10-24. Read-only; nothing was changed on GitHub.

**Scope:** Q4 (which of Apple's `libxml2`, `libffi`, SQLite, `curl` should come from Apple's
sources into nextbsd-userland), Apple's CUPS, curl and wget for nextbsd-contrib, base OpenSSL and
base ICU. GNUstep's build model, the support libraries and the Gershwin-only libraries are covered
by other audits.

**Method:**
- `gh api` against `apple-oss-distributions/*`, `freebsd/freebsd-src@releng/15.1` and upstream projects.
- Shallow clones of Apple's `libxml2-39.10`, `libffi-40`, `curl-166.0.0.0.1` and `cups-522.4`, and of
  `nextbsd-userland`, `nextbsd-contrib`, `nextbsd-freebsd-compat`, `gershwin-developer` and
  `gershwin-components`.
- A diff of Apple's curl against the curl-8.7.1 release tarball.
- Statements marked *(inference)* were not checked directly.

---

## Summary of verdicts

| Item | Verdict | Where | Effort |
|---|---|---|---|
| libxml2 (+ libxslt) | **Apple's** `libxml2-39.10` and `libxslt-21.13`, with conditions (below). Fallback: upstream 2.15.x | nextbsd-userland → `NextBSD-userland` | M |
| libffi | **Upstream** libffi. Apple's adds nothing on NextBSD | nextbsd-gnustep-support | S |
| SQLite | **Upstream** (Apple doesn't publish it in apple-oss-distributions) | nextbsd-gnustep-support (or userland, see Q5) | S |
| curl | **Upstream** curl 8.23.0. Apple's is 8.7.1 and its Darwin parts are Security.framework only | nextbsd-contrib → `NextBSD-contrib` | M |
| wget | Upstream GNU wget 1.25.0 *if kept*. It's GPLv3, and nothing at runtime in Gershwin needs it | nextbsd-contrib | S (plus a licence decision) |
| CUPS | **Apple's** `cups-522.4` (CUPS 2.3.4 fork), as already decided | nextbsd-userland → `NextBSD-userland` | **L** |
| OpenSSL | Confirmed in base: **OpenSSL 3.5.6**, `libcrypto.so.35`/`libssl.so.35`, headers and `.pc` files | nextbsd-freebsd-compat | none |
| ICU | Confirmed in base, but it is **ICU 76.1, not 74** | nextbsd-userland | none (S to fix the names) |

---

## 1. Q4 candidates

### 1.1 libxml2

| Field | Apple | Upstream |
|---|---|---|
| Repo | [apple-oss-distributions/libxml2](https://github.com/apple-oss-distributions/libxml2) | [GNOME/libxml2](https://gitlab.gnome.org/GNOME/libxml2) |
| Latest tag | `libxml2-39.10` (pushed 2026-03-03) | `v2.15.4` (current 2.15 series); 2.14.6 is the previous series |
| Upstream carried | **2.9.13** (`libxml2.plist` `OpenSourceVersion`; `configure.ac` 2.9.13) | — |
| Companion | [apple-oss-distributions/libxslt](https://github.com/apple-oss-distributions/libxslt) `libxslt-21.13` = libxslt **1.1.35** | libxslt 1.1.x |
| NextBSD repo/package | nextbsd-userland → `NextBSD-userland` | nextbsd-gnustep-support → `NextBSD-gnustep-support` |
| Dependencies | ICU (`--with-icu=yes`, `--with-iconv=no` in Apple's `Makefile`); zlib (base) | zlib; iconv (FreeBSD libc) or ICU |
| Effort | **M** | S |

**What Apple changes:**
- 2.9.13 plus Apple's security backports.
- A new `xmlversion.c`/`xmlversionInternal.h` (author ddkilzer@apple.com) that gates **stricter
  behaviour** on `dyld_program_sdk_at_least()` / `dyld_program_minos_at_least()`, using
  `<mach-o/dyld_priv.h>`, `dispatch_once` and `os_log`. Examples are XPointer locations disabled at
  runtime and the "2024 E releases" parser changes.
- An Xcode project and pregenerated `config.h`/`xmlversion.h`.
- All Darwin code sits under `#ifdef __APPLE__`.

**On NextBSD:**
- NextBSD's target is `*-freebsd`, so `__APPLE__` is undefined and both `linkedOnOrAfter*()`
  functions **return `false`**. The build compiles, but Apple's *hardened* behaviour is switched off
  and you get the legacy 2.9.13 behaviour.
- The NextBSD port should change those two functions to return `true`. That is one small local
  patch, recorded in `VENDORED.md`.
- There is **no generated `configure`** in Apple's tree; only `configure.ac`/`Makefile.am` are
  present. The trim/vendor step has to run `autoreconf` once on the vendor host and commit the
  result, or the project needs a bsd.lib.mk/CMake shim. nextbsd-userland has no autoconf component
  today: every component is bsd.lib.mk, bsd.prog.mk or CMake.

**Recommendation: Apple's libxml2 and libxslt into nextbsd-userland.**
- This follows the Darwin pattern: macOS ships both as system libraries, and both are on
  apple-oss-distributions.
- Apple's build links ICU, which NextBSD's userland already has (subject to Q2's names).
- GNUstep-base has built against 2.9.x for years *(inference: not rebuilt here)*.
- **Condition:** if the maintainer won't accept a pinned 2.9.13 with Apple-only backports, the
  fallback is upstream 2.15.x in nextbsd-gnustep-support. The reason would be Apple's fork staying
  on a 2022 base. This is the single closest call in Q4.

### 1.2 libffi

| Field | Apple | Upstream |
|---|---|---|
| Repo | [apple-oss-distributions/libffi](https://github.com/apple-oss-distributions/libffi) | [libffi/libffi](https://github.com/libffi/libffi) |
| Latest tag | `libffi-40` (pushed 2025-05-07) | **v3.8.0** (2026-08-08); 3.7.1 (2026-07) |
| Upstream carried | **3.4.0-rc2** (`configure.ac` `AC_INIT`), a pre-release snapshot | — |
| NextBSD repo/package | — | nextbsd-gnustep-support → `NextBSD-gnustep-support` |
| Dependencies | none | none |
| Effort | — | **S** |

**What Apple changes:**
- arm64e pointer authentication (`HAVE_PTRAUTH`, `<ptrauth.h>`).
- The Darwin arm64 calling-convention variants (`#if defined(__APPLE__)` throughout
  `src/aarch64/ffi.c`).
- Hand-maintained `darwin/include` headers (see `darwin/README`), with Go closures off and the
  legacy closure API on.
- An Xcode project.

**On NextBSD:**
- None of these apply on NextBSD. It is ELF, not arm64e, and doesn't define `__APPLE__`.
- What is left is an old **rc** of upstream with no generated `configure`.

**Recommendation: upstream libffi** (pin v3.8.0, or the newest 3.x at ticket time). Apple's source
offers no Darwin mechanism that would survive on NextBSD, so the fallback reason is "Apple's changes
are arm64e/Mach-O ABI only".

### 1.3 SQLite

| Field | Apple | Upstream |
|---|---|---|
| Repo | **None.** `apple-oss-distributions/SQLite`, `sqlite` and `sqlite3` all return 404, and the 509-repo org listing has no SQLite repo | [sqlite.org](https://www.sqlite.org/download.html) (`sqlite-autoconf-3540100`); GitHub mirror `sqlite/sqlite` tag `version-3.54.1` |
| Version to pin | — | **3.54.1** |
| FreeBSD base | `contrib/sqlite3` **3.50.4**, built `PRIVATELIB=yes` (`libprivatesqlite3`, no public headers). GNUstep and Gershwin can't use it | — |
| NextBSD repo/package | — | nextbsd-gnustep-support (or nextbsd-userland if Q5 wants macOS-like `/usr/lib/libsqlite3`) |
| Dependencies | — | none (zlib optional) |
| Effort | — | **S** (amalgamation plus autoconf) |

**Consumer:** Gershwin's `PackageManager` links `-lsqlite3` (`gershwin-components/PackageManager/GNUmakefile`).

*(Inference: Apple published SQLite tarballs on opensource.apple.com in the past. This was not
verified; the releases page is script-rendered, and a web search didn't find it.)*

**Recommendation: upstream.** There is no Apple source to take.

### 1.4 curl (Q4) — see §3 for the contrib details

| Field | Apple | Upstream |
|---|---|---|
| Repo | [apple-oss-distributions/curl](https://github.com/apple-oss-distributions/curl) | [curl/curl](https://github.com/curl/curl) |
| Latest tag | `curl-166.0.0.0.1` (pushed 2026-06-18) | **curl-8_23_0** (2026-10-14) |
| Upstream carried | **8.7.1** (`curl.plist`, `curlver.h`); `README.APPLE` still says 8.1.2 | — |

**What Apple changes:**
- MultiSSL build: LibreSSL (`--with-ssl=/usr/local/libressl`) plus `--with-secure-transport`.
- `have_openssl()` probes libssl/libcrypto with `dlsym(RTLD_NEXT, …)` and falls back to
  Secure Transport (`vtls.c`, `openssl.c`, under `__APPLE__ && TARGET_OS_OSX`).
- GSS-API/Kerberos and nghttp2 at a private path.
- An Xcode build with hand-edited `curl_config.h`.
- `diff -r` against the curl-8.7.1 tarball: about 460 changed lines in `lib/`, in `cookie.c`,
  `hsts.c`, `curl_gssapi.c`, `curl_sasl.c`, `http_aws_sigv4.c`, `ldap.c`, `vtls/{openssl,sectransp,vtls,x509asn1}`.
  These are security backports plus the TLS selection logic.

**On NextBSD:** there is no Security.framework or Secure Transport, so only the OpenSSL path
compiles. (Upstream removed the Secure Transport backend in curl 8.15 *(inference from upstream
changelog knowledge)*.) What is left is 8.7.1, 16 releases behind.

**Recommendation: upstream curl** in nextbsd-contrib. The fallback reason is that "Apple's Darwin
changes are all Security.framework TLS, which NextBSD lacks". nextbsd-contrib's rule 1 *would* allow
Apple's tree, as it does for sudo, but here it gains nothing.

---

## 2. CUPS from Apple

### 2.1 Table

| Field | Value |
|---|---|
| Source | Apple: [apple-oss-distributions/cups](https://github.com/apple-oss-distributions/cups) |
| Version to pin | **`cups-522.4`** (pushed 2026-06-18). `cups.plist` says OpenSource 2.3.3; `configure.ac` says **2.3.4**; `CHANGES.md` says "2.3.4 (IN PROGRESS)" with an embargoed CVE placeholder |
| Compare | `apple/cups` last release v2.3.3 (2020). OpenPrinting/cups **v2.4.20** (2026-10-05) is the maintained non-Apple line |
| NextBSD repo/package | nextbsd-userland → `NextBSD-userland` |
| Effort | **L** |

**What the repo contains:**
- `cups/`: a full autoconf CUPS tree with a **generated `configure`**: libcups, cupsd (`scheduler/`),
  backends, filters, ppdc, berkeley/systemv commands, cgi-bin and the web UI.
- Apple's B&I `Makefile`: on macOS `--with-components=all`, `--enable-gssapi`,
  `--with-adminkey=system.print.admin`, `--with-pam-module=opendirectory`.
- Module maps, entitlements, `usb-darwin`, and fuzzing.

**Dependencies** (from `config-scripts/*.m4`) and what NextBSD has:

| Need | NextBSD has it? |
|---|---|
| zlib | Yes, base zlib 1.3.2 with `zlib.pc` |
| pthreads, iconv | Yes, base libc |
| PAM | Yes, base OpenPAM (`security/pam_appl.h`). Apple's `pam.opendirectory` doesn't apply, so use `--with-pam-module=unix` or write a NextBSD `/etc/pam.d/cups` in nextbsd-overlays |
| GSSAPI/Kerberos | Yes. Compat builds `MK_KERBEROS=yes`; base is MIT krb5 **1.22.2** |
| DNS-SD | Yes. nextbsd-userland's mDNSResponder installs `/usr/include/dns_sd.h` and `libdns_sd.so.1` (bsd.lib.mk, `-ldns_sd`). Configure's non-Darwin probe needs `kDNSServiceFlagsShareConnection` and `TXTRecordGetValuePtr`, both in Apple's `dns_sd.h` |
| libusb (USB backend on non-Darwin) | Yes, base `libusb` with `libusb-1.0.pc` |
| **TLS** | **Problem.** CUPS 2.3's `cups-ssl.m4` knows only CDSA (Security.framework, Darwin host only) and **GnuTLS**. There is **no OpenSSL backend** in Apple's tree (`cups/tls-darwin.c`, `tls-gnutls.c`, `tls-sspi.c` only). OpenPrinting added `tls-openssl.c` in 2.4.x |
| launchd | **Partly.** See §2.3 |
| Darwin extras | `IOKit`, `ApplicationServices`, `CoreFoundation`, `Security`, `SystemConfiguration`, `notify_post`, the Sandbox and Authorization Services are all probed **only when `host_os_name` is `darwin`**. On a `*-freebsd` host they are skipped and CUPS builds its generic POSIX path. About 50 source files have `__APPLE__` blocks; the largest are `scheduler/main.c`, `cups/dest.c`, `scheduler/dirsvc.c`, `cups/usersys.c` and `cups/language.c` |

### 2.2 What GNUstep and Gershwin use CUPS for

- **gnustep-gui `Printing/GSCUPS` bundle:** the print panel and printers.
  - Calls `cupsGetDests`, `cupsGetDest`, `cupsSetDests`, `cupsFreeDests`, `cupsGetPPD` and
    `cupsPrintFile`, plus PPD (`ppdFile`/`ppdPath`) handling.
  - Found through `cups-config --cflags/--ldflags/--libs/--datadir` (`libs-gui/configure.ac`
    lines 696-720), so the port **must install `cups-config`**.
  - `cupsGetPPD` and the PPD API are deprecated but present in 2.3.
- **Gershwin `Printers` preference pane:** printer management.
  - Lives in `gershwin-components/Printers`, links `-lcups`.
  - Calls `cupsGetDevices`, `httpConnect2`, `cupsServer`, `ippPort`, `cupsEncryption`,
    `cupsGetDests`, `cupsGetOption`, and IPP admin requests.
  - Picks the admin group by `uname` sysname: `cups` on FreeBSD, `_lpadmin` on Darwin, `lpadmin`
    otherwise.

### 2.3 Running under NextBSD's launchd (`org.nextbsd.cupsd`)

- CUPS's on-demand mode (`cupsd -l`, `HAVE_LAUNCHD`/`HAVE_ONDEMAND`) is enabled **only if
  `launch_activate_socket()` exists** (`cups-startup.m4`). The scheduler calls
  `launch_activate_socket("Listeners", …)` in `service_checkin()`.
- **NextBSD's vendored launchd-842 liblaunch has no `launch_activate_socket`.** It is declared in
  `src/libxpc/launch.h` but not implemented anywhere. `src/launchd/liblaunch` offers only the old
  `launch_msg(LAUNCH_KEY_CHECKIN)` / `launch_socket_service_check_in()`.
- Apple's `org.cups.cupsd.plist` uses `KeepAlive` → `PathState`
  (`/private/var/spool/cups/cache/org.cups.cupsd`).
  - In launchd-842, `launchctl.c` rewrites `PathState` into a `com.apple.fsevents.matching`
    LaunchEvent.
  - `core.c`'s semaphore types have no path kinds.
  - NextBSD has **no fsevents provider**, so `PathState` would be silently inert.
- **Options**, in Darwin-pattern order:
  1. **Add `launch_activate_socket()` to NextBSD's liblaunch**, as a thin wrapper over
     `LAUNCH_KEY_CHECKIN` that returns the named socket array's fds. That is about 50 lines of NextBSD
     code, and it keeps cupsd's code unmodified. Check this against the
     [launchd-842 baseline] rule: it's a 10.10-era liblaunch API, not a launchctl 2.0 feature, but
     the maintainer should confirm. *(inference: Apple's own implementation is shaped like this)*
  2. Patch cupsd's `service_checkin()` to use `launch_msg(LAUNCH_KEY_CHECKIN)`, as CUPS 1.x did.
     This is a local edit to Apple's source.
  3. No on-demand: `--disable-launchd`, run `cupsd -f`, job `KeepAlive=true`, and `Listen`
     directives in `cupsd.conf`. This is the simplest, but loses socket activation.
- **The job:** `/System/Library/LaunchDaemons/org.nextbsd.cupsd.plist`, in the nextbsd-userland
  overlay.
  - Keep `Sockets.Listeners` (`SockPathName=/private/var/run/cupsd`, mode 49663 = 0140777),
    `EnableTransactions`, `ExitTimeOut` and `ProgramArguments=/usr/sbin/cupsd -l`.
  - Drop `PathState` and drop the `CUPS_DEBUG_*` environment.
  - Add a TCP `Listeners` entry for `localhost:631` if the Printers pane and web UI should reach
    cupsd over IPP/TCP.
  - Optionally add `org.nextbsd.cups-lpd`.
- **Identifiers:**
  - Do not use upstream `org.cups.*` or `com.apple.*` labels.
  - If `notify_post` is wired to NextBSD's Libnotify (optional), its names
    (`com.apple.printerListChange`, `com.apple.printerHistoryChange`, `com.apple.jobChange` in
    `scheduler/main.c`) must become `org.nextbsd.*`. Alternatively, leave `HAVE_NOTIFY_POST` off;
    on a non-darwin host it is off by default.

### 2.4 Port outline (steps)

1. **Vendor.**
   - Copy `src/cups/` from `apple-oss-distributions/cups@cups-522.4`, keeping only `cups/`.
   - Leave out Xcode, `vcnet`, fuzzing, `makedarwinup`, `submitcups` and the entitlements.
   - Write `src/cups/VENDORED.md` in the mDNSResponder/syslog style: upstream, tag, commit, what was
     left out, and the local edits.
   - Add a row to `NOTICE.md` (Apache-2.0 with CUPS exceptions).
2. **Decide TLS** (a blocker; see Risks):
   - (a) `--disable-ssl`, local printing only, no IPPS. This is the fastest.
   - (b) Back-port OpenPrinting 2.4's `cups/tls-openssl.c` and the `--with-tls=openssl` configure
     logic onto base OpenSSL 3.5.6. This is a substantial local patch.
   - (c) GnuTLS. That makes nextbsd-userland depend on nextbsd-gnustep-support, which inverts the
     build order. Reject.
3. **Decide launchd check-in:**
   - Implement `launch_activate_socket()` in `src/launchd/liblaunch` (with its own ticket and the
     maintainer's OK on the 842 baseline), or
   - patch `service_checkin()` to use `LAUNCH_KEY_CHECKIN`.
4. **Add a configure-shaped component** to `build-userland.sh`. It would be the first in that repo;
   reuse `nextbsd-contrib/build-contrib.sh`'s pattern.
   - Out-of-tree `configure --host=<arch>-unknown-freebsd` with the cross clang, `--sysroot`, and
     `PKG_CONFIG_LIBDIR=$SYSROOT/usr/libdata/pkgconfig`.
   - Cache variables for any run-tests.
   - Flags:
     - `--prefix=/usr --sysconfdir=/private/etc --localstatedir=/private/var`
     - `--with-cups-build=cups-522.4`
     - `--enable-gssapi`
     - `--with-dnssd-libs=$SYSROOT/usr/lib/system`
     - `--disable-avahi --disable-systemd --disable-dbus`
     - `--with-pam-module=unix`
     - `--with-components=all`
     - `--with-cups-user=_lp --with-cups-group=_lp --with-system-groups=admin` *(Darwin-style
       names; see open questions)*
   - Place it after mDNSResponder/libdns_sd and pam_launchd.
   - `needed_check` that cupsd links `libdns_sd`, `libgssapi_krb5` and `libpam`.
5. **Install and stage.**
   - Install `/usr/lib/libcups.so.2`, `libcupsimage.so.2` (if still built), `/usr/include/cups/*`,
     `/usr/bin/cups-config`, `/usr/sbin/cupsd`, `/usr/libexec/cups/{backend,filter,cgi-bin,…}`,
     `/usr/share/cups` and the lp*/lpstat/lpadmin commands.
   - **Check FreeBSD base for collisions:** `/usr/bin/lp*`, `lpr`, `lpq`, `lprm`, `/usr/sbin/lpc`
     and `lpd` from FreeBSD's `usr.sbin/lpr`. Add them to compat's `scripts/superseded` (CUPS's
     berkeley commands replace them) or `collisions`.
6. **Configuration in nextbsd-overlays:** `cupsd.conf`, `cups-files.conf`, `/etc/pam.d/cups`. Apple
   generates these from `.in` templates at install; NextBSD's base ships no `/etc`.
7. **Accounts.** Create the `_lp` user and the `_lp`/`_lpadmin` groups through NextBSD's
   DirectoryServices plists (`/Local/Library/DirectoryServices`) so `nss_directory_services` resolves
   them.
8. **launchd job.** Add `overlay/System/Library/LaunchDaemons/org.nextbsd.cupsd.plist` (§2.3), plus
   `/private/var/spool/cups` and `/private/var/run` permissions.
9. **Boot test.** Use the existing harness (`overlay/usr/tests/freebsd-launchd-mach/run.sh`) to check
   that the socket is present, that `lpstat -r` connects (which triggers on-demand launch), and that
   `cups-config --libs` works. *Per the PR rules: CI as-is is the gate, with no new hardware.*
10. **Downstream.**
    - Rebuild gnustep-gui so it finds `cups-config` in the sysroot and builds GSCUPS.
    - Gershwin's Printers pane needs a "NextBSD" (or Darwin-style `_lpadmin`) branch in
      `getAdminGroupName`, depending on what `uname -s` reports. This is an upstream Gershwin change.

**Effort: L.** Expected work:
- a new build shape in nextbsd-userland;
- a TLS decision and possibly a TLS backport;
- a liblaunch addition;
- accounts, overlay configuration and base-path collisions;
- no Darwin-framework integration, which is all compiled out on non-darwin hosts.

---

## 3. curl and wget for nextbsd-contrib

### 3.1 curl

| Field | Value |
|---|---|
| Source | Upstream [curl/curl](https://github.com/curl/curl), release tarball `curl-8.23.0.tar.xz` (2026-10-14) |
| Version to pin | **8.23.0** |
| NextBSD repo/package | nextbsd-contrib → `NextBSD-contrib` (`src/curl/dist/`, `nextbsd-trim.sh`, `NEXTBSD.md`) |
| TLS backend | Base OpenSSL 3.5.6 (`--with-openssl=$SYSROOT/usr`) |
| Required deps (all in base) | OpenSSL, zlib 1.3.2, MIT krb5 1.22.2 GSSAPI (`--with-gssapi`, as Apple does), libc threaded resolver (`--enable-threaded-resolver`) |
| Not in base: decide each | nghttp2 (HTTP/2; latest v1.70.0, which would be a second vendored project); libpsl (`--without-libpsl`); libidn2; brotli; zstd (base's libzstd is private); libssh2 (base has only OpenSSH's private libssh) |
| CA trust | `--with-ca-bundle=/etc/ssl/cert.pem --with-ca-path=/etc/ssl/certs`. Base ships `certctl` and `/usr/share/certs`, but compat strips `/etc`, so something (an overlay or image step running `certctl rehash`) must create these. Alternatively `--with-ca-fallback` (OpenSSL default store) |
| Installs | `/usr/bin/curl`, `/usr/lib/libcurl.so.4`, `/usr/include/curl/`, `/usr/bin/curl-config`, `libcurl.pc` (in `/usr/libdata/pkgconfig` to match FreeBSD's base `.pc` location), man pages |
| Effort | **M**: autoconf cross build is routine; the extra work is installing a library and headers, the CA path and the nghttp2 decision |

**Fit with the contrib rules:**
- Rule 1: upstream is neither Apple nor FreeBSD. Satisfied.
- Rule 2: vendored unmodified; ship the release tarball's `configure`. Satisfied.
- Rule 3: links only the compat sysroot. Satisfied if nghttp2/libpsl are off, or vendored in contrib too.
- Rule 4: no `/etc`. Satisfied.

**New for contrib:** curl would be its first **shared library with public headers** that other repos
link.
- Consumers:
  - gnustep-base's `NSURLSession` (needs libcurl ≥ 7.61, `libs-base/configure.ac` ~line 3998);
  - Gershwin `NetworkBackend`, `CreateLiveMediaAssistant`, `Help` and `Whisper`, which use
    `pkg-config libcurl` or `curl-config`;
  - `/usr/bin/curl`, called by `Books`, `PackageManager` and `Build`.
- So nextbsd-gnustep-support and the GNUstep build need **contrib's artifact in their sysroot**,
  which adds a build-order edge (contrib before gnustep-support).

### 3.2 wget

| Field | Value |
|---|---|
| Source | GNU wget, `wget-1.25.0.tar.gz` (ftp.gnu.org; newest 1.x). wget2 2.3.0 also exists |
| Version to pin | **1.25.0** |
| NextBSD repo/package | nextbsd-contrib → `NextBSD-contrib` |
| TLS | `--with-ssl=openssl` (base OpenSSL; upstream default is GnuTLS) |
| Deps | OpenSSL, zlib. Disable with `--without-libpsl --without-libidn --without-metalink --without-gpgme --disable-pcre --disable-pcre2 --disable-nls` |
| Licence | **GPL-3.0-or-later.** It would be the first GPL program in contrib. The zsh import even dropped four GPL completions (README), which suggests a no-GPL stance |
| Gershwin use | **Only `gershwin-components/make_appimage/test-chroot.sh`** (a developer test script). No runtime component calls wget; they call curl |
| Effort | S to build; the licence needs a maintainer decision |

**Recommendation:** ask whether to drop `wget` from `nextbsd.txt`. curl, and FreeBSD's base
`fetch(1)`, cover the one script. If it's kept, pin 1.25.0 with OpenSSL.

---

## 4. OpenSSL in base (nextbsd-freebsd-compat)

| Field | Value (source) |
|---|---|
| FreeBSD branch | `releng/15.1` (`nextbsd-freebsd-compat/.github/workflows/build.yml`, `FREEBSD_BRANCH`) |
| Version | **OpenSSL 3.5.6**, release date 7 Apr 2026 (`crypto/openssl/VERSION.dat`); the 3.5 LTS line |
| Libraries | `libcrypto.so.35`, `libssl.so.35` (`SHLIB_MAJOR= 35` in `secure/lib/libcrypto/Makefile` and `secure/lib/libssl/Makefile`) |
| pkg-config | `libcrypto.pc` (libcrypto `PCFILES`); `libssl.pc` and `openssl.pc` (libssl `PCFILES`), installed to FreeBSD's `/usr/libdata/pkgconfig` *(location inferred from FreeBSD convention)* |
| Headers | `/usr/include/openssl/*`. Installed by `installworld`; the build's `_includes` step also stages them into the cross sysroot (`build-userland.sh` header) |
| Stripped? | No. `scripts/superseded` and `scripts/collisions` list nothing under OpenSSL |
| Related base libs | zlib 1.3.2 (`zlib.pc`); MIT krb5 1.22.2 (`MK_KERBEROS=yes`, which compat turns back on because FreeBSD 15 defaults it off); libusb with `.pc` |

**Beyond base OpenSSL:**
- **gnustep-base** TLS (`GSTLS`, NSStream SSL) supports **only GnuTLS** (`libs-base/configure.ac`
  ~3706-3739). Base OpenSSL does **not** satisfy it without an upstream GNUstep change. This is Q3,
  covered by another audit.
- **curl** needs nothing more from OpenSSL. It needs a CA bundle/path to exist (§3.1).
- **CUPS (Apple 2.3.4)** can't use OpenSSL at all without a backport (§2.1).
- **pkg-config in cross builds:** set `PKG_CONFIG_LIBDIR=$SYSROOT/usr/libdata/pkgconfig` (plus
  `PKG_CONFIG_SYSROOT_DIR`) so `.pc` files resolve inside the sysroot.

---

## 5. ICU in base (nextbsd-userland `src/swift-foundation-icu`)

| Field | Value (source) |
|---|---|
| Upstream | `swiftlang/swift-foundation-icu` (`NOTICE.md` still says `apple/swift-foundation-icu`). No `VENDORED.md`, and **no pinned tag or commit recorded** |
| ICU version | **76.1**: `icuSources/include/_foundation_unicode/uvernum.h` (`U_ICU_VERSION "76.1"`, `U_ICU_VERSION_MAJOR_NUM 76`). Upstream `main` is also 76.1 |
| Build | `build-userland.sh` 519-539: host CMake/Ninja cross with `CMAKE_INSTALL_LIBDIR=lib/system`, `CMAKE_INSTALL_INCLUDEDIR=include`, Release |
| Library | **One combined library**, `lib_FoundationICU.so` (common + i18n + io; `U_COMBINED_IMPLEMENTATION`), with the ICU data built in (`USE_PACKAGE_DATA=1`, data symbol `icudt76_dat` through the `freebsd_icu_packaged_data` incbin). Installed to `/usr/lib/system/` |
| Aliases | Symlinks `libicucore.so`, **`libicucore.so.74`** and **`lib_FoundationICU.so.74`** → `lib_FoundationICU.so` |
| Headers | `/usr/include/_foundation_unicode/` (212 headers). **Not** `/usr/include/unicode/` |
| Symbols | `U_DISABLE_RENAMING=1`, forced by a NextBSD patch: plain `ucol_open`, etc., with no `_76` suffix. Also `APPLE_ICU_CHANGES=1`, `U_PLATFORM_IS_DARWIN_BASED=0`, `U_SHOW_INTERNAL_API=1` |
| pkg-config | None installed (`icu-uc`/`icu-i18n`/`icu-io` absent) |

**Findings:**
- The direction page and the build script both say "ICU 74". The vendored source is **ICU 76**, so
  the `.74` symlink names are wrong. The `CMakeLists.txt` comment also says `icu_74_ucol_open`.
- Any compatibility names added for Q2 should use 76 (`libicuuc.so.76`, `libicui18n.so.76`) and
  derive the number from `uvernum.h` rather than hard-code it.
- GNUstep's `#include <unicode/…>` won't find `_foundation_unicode/` without a compatibility
  include tree (Q2, another agent).
- Recording the swift-foundation-icu commit in a `VENDORED.md` is worth a small ticket.

---

## 6. Risks

1. **Apple CUPS has no OpenSSL TLS.** Its options are CDSA or GnuTLS only. GnuTLS would make
   nextbsd-userland depend on nextbsd-gnustep-support, which inverts the build order. The real
   choices are `--disable-ssl` or a local backport of OpenPrinting's `tls-openssl.c`.
2. **launchd-842 lacks `launch_activate_socket()`**, and `PathState` is inert (fsevents rewrite, no
   provider). On-demand cupsd needs either a liblaunch addition or a cupsd patch. Both need the
   maintainer to rule on the launchd-842 baseline.
3. **Apple CUPS is a 2.3.4 fork** (Apple-maintained, 2020 base), while OpenPrinting is at 2.4.20.
   Which CVEs fixed in 2.4.x (for example the 2023-2024 `cupsd`/libcups advisories) Apple has
   back-ported is unknown, because `CHANGES.md` isn't maintained (it has a `TODO rdar` placeholder).
   *(inference)* Taking Apple's source means relying on Apple's back-ports.
4. **Apple libxml2 is 2.9.13**, and its hardening is keyed to `dyld` SDK checks that evaluate false
   on NextBSD. Without a local patch, NextBSD gets the *less strict* legacy behaviour.
5. **Base-path collisions:** CUPS's `lp`, `lpr`, `lpq`, `lprm`, `lpc` and `lpstat` against FreeBSD
   base `usr.sbin/lpr`. Compat's collision check would fail the build until entries are recorded.
6. **New build shapes:**
   - CUPS (and Apple libxml2/libxslt, which need `autoreconf` once) bring autoconf into
     nextbsd-userland.
   - curl brings a shared library with headers into nextbsd-contrib, which adds a contrib → GNUstep
     build-order edge.
7. **wget's GPLv3** licence is a policy question. Gershwin barely uses wget.
8. **The CA bundle for curl** has no owner while base ships no `/etc`.
9. **ICU version drift** (74 in the docs and symlinks, 76 in the code) could mislead the Q2 work.

## 7. Open questions

1. libxml2/libxslt: Apple 2.9.13 with the linked-on-or-after patch (Darwin pattern), or upstream
   2.15 (current)? This audit leans Apple, but weakly.
2. CUPS TLS: `--disable-ssl` first, then a backport? Or accept OpenPrinting 2.4.20 (has OpenSSL) as
   the fallback, with "Apple's fork lacks OpenSSL TLS" as the stated reason?
3. May liblaunch gain `launch_activate_socket()` (a 10.10-era API) under the launchd-842 baseline?
4. CUPS account and group names on NextBSD: Darwin's `_lp`/`_lpadmin`, or FreeBSD's `cups`? What
   does `uname -s` report, which decides the Gershwin Printers pane's branch?
5. Should curl include HTTP/2 (vendor nghttp2 in contrib)? Should libcurl's `.pc` go in
   `/usr/libdata/pkgconfig`?
6. Who creates `/etc/ssl/cert.pem` and `/etc/ssl/certs`: nextbsd-overlays, or an image `certctl rehash`?
7. Is `wget` kept at all?
8. SQLite placement: gnustep-support (direction page), or userland so `/usr/lib/libsqlite3` sits as
   it does on macOS (Q5)?

## Sources

- Apple repos and tags, via `gh api`:
  - [libxml2](https://github.com/apple-oss-distributions/libxml2/tree/libxml2-39.10)
  - [libxslt](https://github.com/apple-oss-distributions/libxslt/tree/libxslt-21.13)
  - [libffi](https://github.com/apple-oss-distributions/libffi/tree/libffi-40)
  - [curl](https://github.com/apple-oss-distributions/curl/tree/curl-166.0.0.0.1)
  - [cups](https://github.com/apple-oss-distributions/cups/tree/cups-522.4)
- Upstream:
  - [libffi releases](https://github.com/libffi/libffi/releases)
  - [curl releases](https://github.com/curl/curl/releases) and [curl downloads](https://curl.se/download/)
  - [OpenPrinting/cups](https://github.com/OpenPrinting/cups/releases)
  - [apple/cups](https://github.com/apple/cups/releases)
  - [sqlite download](https://www.sqlite.org/download.html)
  - [GNOME libxml2 sources](https://download.gnome.org/sources/libxml2/)
  - [GNU wget](https://ftp.gnu.org/gnu/wget/)
  - [nghttp2](https://github.com/nghttp2/nghttp2/releases)
  - [swiftlang/swift-foundation-icu](https://github.com/swiftlang/swift-foundation-icu)
- FreeBSD `releng/15.1`: `crypto/openssl/VERSION.dat`, `secure/lib/lib{crypto,ssl}/Makefile`,
  `crypto/krb5/src/patchlevel.h`, `contrib/sqlite3/sqlite3.h`, `lib/libsqlite3/Makefile`,
  `lib/libz/Makefile`, `lib/libusb/Makefile`.
- NextBSD:
  - `nextbsd-userland`: `build-userland.sh`, `NOTICE.md`, `src/*/VENDORED.md`,
    `src/swift-foundation-icu`, `src/launchd`, `src/libxpc/launch.h`, `overlay/`;
  - `nextbsd-contrib`: `README.md`, `build-contrib.sh`, `src/sudo/NEXTBSD.md`;
  - `nextbsd-freebsd-compat`: `README.md`, `build.yml`, `scripts/`.
- GNUstep and Gershwin:
  - `gnustep/libs-gui` (`configure.ac`, `Printing/GSCUPS`);
  - `gnustep/libs-base` `configure.ac`;
  - `gershwin-components` (`Printers`, `Libraries/NetworkBackend`, `PackageManager`, `Help`,
    `Whisper`, `make_appimage/test-chroot.sh`);
  - `gershwin-developer/Library/OSSupport/nextbsd.txt`.
- Web search for Apple SQLite source (no Apple result):
  [gitee.com/OpenSourceNice/sqlite](https://gitee.com/OpenSourceNice/sqlite),
  [sqlite.org docsrc](https://www.sqlite.org/docsrc/info/899c36f139dc56f6).
