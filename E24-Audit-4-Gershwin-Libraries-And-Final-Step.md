# E24 Audit 4: Gershwin-only libraries, Q6 (size), squashfs, and the final step (no FreeBSD repo file)

> Audit for the [E24 GNUstep & Gershwin requirements plan](E24-GNUstep-Gershwin-Requirements-Direction), 2026-10-24. Read-only research; nothing was changed or triggered. Written before two later decisions: the Gershwin-only repo was renamed `nextbsd-gershwin-support` (applied here) and xdotool moved into it.

Epic: [nextbsd/nextbsd#574](https://github.com/nextbsd/nextbsd/issues/574). Direction page:
[E24 GNUstep & Gershwin requirements](https://github.com/nextbsd/nextbsd-userland/wiki/E24-GNUstep-Gershwin-Requirements-Direction).
Audit date: 2026-10-24.

**Scope.** This audit covers the five libraries the direction page plans for the new `nextbsd-gershwin-support` repo
(`dbus`, `flite`, `libvncserver`, `freerdp`, `ffmpeg`), Q6 (size), the squashfs rows that move to E15, and the last
step of E24: the Gershwin NextBSD target stops using FreeBSD's pkg repo file.

**Maintainer decision folded in.** D-Bus and Avahi are unwanted. NextBSD doesn't ship either. Bonjour is
mDNSResponder (the full `dns_sd` API). IPC in GNUstep and Gershwin uses GNUstep Distributed Objects (DO), with
Mach/XPC, launchd and notifyd for system services and notifications. §2 is written to that decision. It inventories
every D-Bus and Avahi touch point and proposes a replacement for each.

**Evidence markers:** **[V]** means verified in the source or the data cited. **[I]** means an inference. **[E]**
means an estimate.

**Sources audited** (shallow clones at these heads):

| Repo | Commit (date) |
|---|---|
| gershwin-desktop/gershwin-components | `c1d9095` (2026-09-18) |
| gershwin-desktop/gershwin-developer | `0aabacd` (2026-10-12), plus the `dev` branch via the API |
| gershwin-desktop/gershwin-desktop | `71c39be` (2026-09-26), plus the `dev` branch via the API |
| gershwin-desktop/gershwin-workspace, gershwin-system, gershwin-windowmanager | heads of 2026-09-17 |
| gnustep/libs-base, libs-gui, libs-back, libs-av | HEAD. gershwin-developer pins `libs-base 5bda522`, `libs-gui 8f804fd`, `libs-av 26566e2` (checkout.sh). The configure logic quoted here hasn't changed in years **[I]** |

**Size data.** "Full" sizes come from FreeBSD's `FreeBSD:15:amd64/latest` package catalogue (`packagesite.yaml`,
fetched 2026-10-24). They're the package's `flatsize`, plus the flatsize of its whole dependency closure, which is
what `pkg install` lays down today. That's reference data only; nothing here builds from ports. "Minimal" sizes come
from a trimmed build of the pinned upstream source (flite 2.2 and FFmpeg 9.0.2, built on the audit host as Mach-O
arm64, so expect ±15% on ELF amd64/arm64) **[E]**, or from estimates where marked.

---

## 0. Summary

| Library | What in Gershwin/GNUstep uses it | Verdict | Size: minimal vs full (today) |
|---|---|---|---|
| `dbus` | Menu.app (global menu for GTK/Qt/Electron apps, a hard link-time dependency), Workspace (`org.freedesktop.FileManager1`, Unity launcher badges, optional), the image's system-bus LaunchDaemon | **Remove: unwanted** (maintainer decision). Replacements in §2 | 0 vs 0.9 MiB own / 20.8 MiB closure |
| `flite` | **libs-gui**, not Gershwin: `GSSpeechServer` + `say` (NSSpeechSynthesizer, NSTextView "Start Speaking"), reached over DO | **Keep, trimmed to one voice; move to `nextbsd-gnustep-support`** | ≈6 MiB vs 60.2 MiB |
| `libvncserver` | Only `libvncclient`: RemoteDesktop.app and BhyveAssistant, **both `.DISABLED` upstream** since 2026-07-08 | **Defer** (no built consumer). If re-enabled: client only, OpenSSL, no gcrypt | ≈0.5 MiB vs 16.9 MiB closure |
| `freerdp` | RemoteDesktop.app's RDP client (**`.DISABLED`**). The code uses the FreeRDP **2** API (direct `rdpSettings` field access) | **Defer**. FreeRDP 2 is end of life; the client must be ported to FreeRDP 3 before NextBSD builds it. Then client-common only | ≈6–8 MiB **[E]** vs 1,847 MiB closure (`freerdp` 2.11.8) / 3,811 MiB (`freerdp3`) |
| `ffmpeg` | **libs-gui** (NSMovieView/GSAudioPlayer), **libs-av** (GNUstep AVFoundation), Player.app (internet radio + local media), Whisper.app (the `ffmpeg` CLI for capture and decode; Whisper is skipped today because whisper.cpp isn't installed) | **Keep, trimmed** (decoders/demuxers/protocols listed in §1.5); **move to `nextbsd-gnustep-support`** | **6.8 MiB** (libs only), **7.5 MiB** (with the CLI) vs 40.2 MiB own / 1,760 MiB closure |

**Consequence for the repo split (Q5) [V/I].** Only `freerdp` and `libvncserver` are truly Gershwin-only, and both
consumers are disabled upstream. `flite` and `ffmpeg` are found by **libs-gui's** and **libs-av's** builds, so they
must exist before GNUstep is built, and they belong in `nextbsd-gnustep-support`. `dbus` is removed. So
**`nextbsd-gershwin-support` has no first-phase content.** I recommend not creating it until RemoteDesktop comes back
(then it holds `libvncserver` + `freerdp` + `epoll-shim`), or folding those two into `nextbsd-gnustep-support` and
keeping one support repo.

---

## 1. Per-library table

### 1.1 Overview

| | dbus | flite | libvncserver | freerdp | ffmpeg |
|---|---|---|---|---|---|
| **Upstream** | freedesktop.org dbus | festvox/flite | LibVNC/libvncserver | FreeRDP/FreeRDP | FFmpeg/FFmpeg |
| **Version to pin** | — | **v2.2** (2020-08-13; FreeBSD still ships 2.1) | **LibVNCServer-0.9.15** (2024-12-22) | **3.32.2** (2026-10-12), only after the port to 3.x; 2.11.8 is the last 2.x | **n9.0.2** (FreeBSD ships 9.0.2). The fallback is n8.1.3 if libs-gui/libs-av break on 9.x |
| **Build system** | meson | autoconf (`configure` + gmake) | CMake | CMake | its own `configure` + gmake (nasm for x86 asm) |
| **Used by** | Menu, Workspace, the image's system bus (§2) | libs-gui `Tools/speech` (`GSSpeechServer`), `Tools/say` | gershwin-components RemoteDesktop, Assistants/BhyveAssistant (both disabled) | gershwin-components RemoteDesktop (disabled) | libs-gui, libs-av, Player, Whisper |
| **Avahi/D-Bus exposure** | is D-Bus | none | none | none directly; FreeBSD's package pulls avahi + dbus **through cups** | none in FFmpeg; FreeBSD's package pulls glib/wayland |
| **Verdict** | **Remove** | **Keep (trim); gnustep-support** | **Defer** | **Defer; needs port to 3.x** | **Keep (trim); gnustep-support** |

### 1.2 dbus: remove (unwanted)

**Uses [V]:**
- gershwin-components `Menu/GNUmakefile:137` links `-ldbus-1` unconditionally (`GNUmakefile.in:137` `@DBUS_LIBS@`).
  `Menu/configure` probes only for headers, so **Menu doesn't build without libdbus today**. That's the one hard
  dependency.
- gershwin-workspace `configure.ac:58–101,155–158`: D-Bus is **optional** (`HAVE_DBUS`, `--disable-dbus`).
- gershwin-desktop `targets/nextbsd/overlays/System/Library/LaunchDaemons/org.freedesktop.dbus-system.plist` and
  `targets/nextbsd/build.sh:239–248` (the build fails if `dbus-daemon` is absent).
- gershwin-system `Library/Scripts/Gershwin.sh:33–42` runs `export $(dbus-launch)` when Menu is on `$PATH`.

Full inventory and replacements: §2. Size today: own 0.9 MiB, closure 12 packages / 20.8 MiB (expat, libxml2,
libICE/SM/X11) **[V catalogue]**.

### 1.3 flite: keep, trimmed; belongs in nextbsd-gnustep-support

**What uses it [V].** Nothing in the Gershwin repos calls flite or `NSSpeechSynthesizer` (searched
gershwin-components, -workspace, -systempreferences, -terminal, -textedit, -system, -windowmanager). Its consumer is
**libs-gui**:
- `configure.ac:607–626`: `AC_CHECK_LIB(flite, new_utterance)` + `flite/flite.h` + `flite_cmu_us_kal16`. When
  found, it builds `BUILD_SPEECH="speech say"`.
- `Tools/speech/GNUmakefile` builds `GSSpeechServer.app` with `FliteSpeechEngine.m`, linking `-lflite_cmu_us_kal16
  -lflite_usenglish -lflite_cmulex -lflite`.
- `GSSpeechServer.m:16–18` registers the DO name `GSSpeechServer`. `NSSpeechSynthesizer.m:115` connects with
  `rootProxyForConnectionWithRegisteredName:@"GSSpeechServer"`. So speech is **already DO-based**, which matches the
  maintainer's IPC direction.
- `FliteSpeechEngine.m:42,72` plays audio through flite's own `audio_open`/`audio_write`, so flite needs its **OSS**
  audio driver on NextBSD (FreeBSD `sound(4)`).
- `NSTextView.m:6094` `startSpeaking:` is the user-visible entry point.

The "Whisper speech feature" isn't flite. Whisper is speech-to-text through whisper.cpp plus the `ffmpeg` CLI (see
§1.5).

**Minimal configuration [V build].**
```
# config/nextbsd.lv  (new langvox file: only what libs-gui links)
LEXES += cmulex
LANGS += usenglish
VOXES += cmu_us_kal16

./configure --enable-shared --with-audio=oss --with-langvox=nextbsd
```
Install only `libflite{,_usenglish,_cmulex,_cmu_us_kal16}.so*` and the `flite/` headers. Skip the `flite`/`t2p`
binaries, the other five voices, the indic/grapheme lexicons and the static archives.

**Dependencies:** libc and libm only. **Size:** **≈6 MiB** (measured: the four trimmed archives total 6.1 MiB; kal16
alone is 4.0 MiB) **vs 60.2 MiB** for FreeBSD's `flite` (all voices + static libraries) **[V catalogue / E for ELF]**.

**Boundary:** libs-gui finds flite at configure time, so flite must be built **before GNUstep**. It belongs in
`nextbsd-gnustep-support`, not `nextbsd-gershwin-support`.

### 1.4 libvncserver: defer (no built consumer)

**Uses [V]:**
- `RemoteDesktop/VNCClient.m:21` and `Assistants/BhyveAssistant/VNCClient.m:22` include `<rfb/rfbclient.h>`. They use
  only the client API (`rfbGetClient`, `rfbInitClient`, `SendPointerEvent`, `SendKeyEvent`,
  `SendFramebufferUpdateRequest`, `rfbClientCleanup`).
- `RemoteDesktop/GNUmakefile:40–58` uses `libvncclient` if pkg-config finds it, optionally.
  `BhyveAssistant/GNUmakefile:31` hard-links `-lvncclient`.
- **Both directories carry `.DISABLED`.** RemoteDesktop since `28d9a75` ("Disable RemoteDesktop", 2026-07-08),
  BhyveAssistant since `547fa2a` (2026-07-08). The top-level `GNUmakefile` and `Assistants/GNUmakefile` skip
  `.DISABLED` directories. **Nothing that's built today uses libvncserver.**
- The Sharing pane (`Sharing/sharing-helper.c:375–409`) offers "Screen Sharing" by starting an **external**
  `x11vnc`/`Xvnc`. It doesn't link libvncserver, and no VNC server is installed on NextBSD (FreeBSD's `x11vnc` would
  pull `avahi-app`: closure 46 packages, 397 MiB).
- `AndroidScreen/` is a pair of shell scripts that need an external `vncserver`.

**If it's re-enabled, minimal CMake (0.9.15 option names verified in its `CMakeLists.txt:54–78`):**
```
-DBUILD_SHARED_LIBS=ON -DWITH_EXAMPLES=OFF -DWITH_TESTS=OFF -DWITH_QT=OFF -DWITH_GTK=OFF -DWITH_SDL=OFF
-DWITH_FFMPEG=OFF -DWITH_XCB=OFF -DWITH_SYSTEMD=OFF -DWITH_LIBSSHTUNNEL=OFF -DWITH_SASL=OFF
-DWITH_GCRYPT=OFF -DWITH_GNUTLS=OFF -DWITH_OPENSSL=ON      # base libcrypto/libssl
-DWITH_LZO=OFF                                             # use the bundled miniLZO
-DWITH_ZLIB=ON -DWITH_JPEG=ON -DWITH_PNG=ON                # base zlib; jpeg-turbo/png from gnustep-support
```
Install `libvncclient.so*` and `rfb/rfbclient.h` (+ `rfbproto.h`). `libvncserver.so` is needed only if a future
NextBSD VNC server is built on it.

**Dependencies:** OpenSSL and zlib (base), jpeg-turbo and png (gnustep-support). **Size:** **≈0.5 MiB [E]** vs 0.7
MiB own / **16.9 MiB** closure (libgcrypt, libgpg-error, lzo2, …).

**Verdict:** **defer.** It's cheap, so add it the day RemoteDesktop or BhyveAssistant is re-enabled. Bhyve on
NextBSD is its own question (vmm kext).

### 1.5 freerdp: defer; RemoteDesktop must move to FreeRDP 3 first

**Uses [V]:**
- `RemoteDesktop/RDPClient.m:26–31` includes `freerdp/freerdp.h`, `gdi/gdi.h`, `client/cmdline.h`,
  `channels/channels.h`, `winpr/wlog.h`.
- It calls `freerdp_new/context_new/connect/check_fds/disconnect/free`, `freerdp_input_send_{keyboard,mouse}_event`
  and `gdi_init(PIXEL_FORMAT_BGRA32)`. **It doesn't load any virtual channels:** no clipboard, sound, drive or
  dynamic channels.
- **API level:** `RDPClient.m:137–145,442–460` writes `settings->ColorDepth`, `settings->ServerHostname`,
  `settings->IgnoreCertificate` and so on directly. `rdpSettings` is opaque in FreeRDP 3 (use
  `freerdp_settings_set_*`), so **this compiles only against FreeRDP 2** **[V code / I on 3.x failure]**. The
  `GNUmakefile:60–85` probe accepts `freerdp2` or `freerdp3`, but the source doesn't.
- FreeBSD's `freerdp` package is 2.11.8, the last 2.x release.
- RemoteDesktop is `.DISABLED` (above).

**If it's re-enabled after the port to 3.x, minimal CMake** (option names from 3.32.2's `cmake/ConfigOptions.cmake`,
`CMakeLists.txt` and `winpr/CMakeLists.txt`; check at pin time):
```
-DWITH_CLIENT_COMMON=ON -DWITH_CLIENT=OFF -DWITH_CLIENT_SDL=OFF -DWITH_X11=OFF -DWITH_WAYLAND=OFF
-DWITH_SERVER=OFF -DWITH_SAMPLE=OFF -DWITH_CHANNELS=OFF            # RDPClient loads none
-DWITH_FFMPEG=OFF -DWITH_SWSCALE=OFF -DWITH_CAIRO=OFF -DWITH_JPEG=OFF -DWITH_GFX_AV1=OFF
-DWITH_CUPS=OFF -DWITH_PCSC=OFF -DWITH_PKCS11=OFF -DWITH_KRB5=OFF -DWITH_FUSE=OFF
-DWITH_ALSA=OFF -DWITH_PULSE=OFF -DWITH_OSS=OFF -DWITH_SNDIO=OFF
-DWITH_AAD=OFF -DWITH_UNICODE_BUILTIN=ON                           # no ICU/json dependency
-DWITH_WINPR_TOOLS=OFF -DWITH_MANPAGES=OFF -DWITH_LIBRESSL=OFF     # OpenSSL from base
```
That yields `libfreerdp3`, `libfreerdp-client3` and `libwinpr3`. RemoteDesktop needs `client/cmdline.h`, so client
common is required. A GFX/H.264 path (`WITH_CHANNELS` + rdpgfx + FFmpeg) is a later option, not needed for the
current bitmap/GDI client.

**Dependencies [V]:** OpenSSL and zlib (base), and **`epoll-shim`**: `cmake/PlatformDefaults.cmake:23–26` sets
`EPOLLSHIM TRUE` on FreeBSD. epoll-shim isn't planned in E23 or E24, so it's a new small library (jiixyj/epoll-shim,
CMake, ≈0.1 MiB) **[V]**.

**Size:** **≈6–8 MiB [E]** vs FreeBSD `freerdp` (2.11.8) own 5.7 MiB / **closure 128 packages, 1,847 MiB** (it pulls
gstreamer1-plugins, glib, wayland, cups→avahi-app+dbus, ffmpeg), or `freerdp3` 3.32.2 own 9.5 MiB / closure 152
packages, 3,811 MiB.

**Verdict:** **defer.** Raise the FreeRDP 3 port with the RemoteDesktop maintainers before anything is built. Don't
pin a 2.x release.

### 1.6 ffmpeg: keep, trimmed; belongs in nextbsd-gnustep-support

**Uses [V]:**

| Consumer | How | Needs |
|---|---|---|
| **libs-gui** `configure.ac:651–693` (NSMovie/NSMovieView, `GSMovieView.m`, `GSAudioPlayer.m`) | `PKG_CHECK_MODULES(libavcodec libavformat libavutil libswscale ao libswresample)`, on by default (`--disable-movie` turns it off) | avcodec, avformat, avutil, swscale, swresample (+ libao, which is in gnustep-support) |
| **libs-av** (GNUstep AVFoundation; built by gershwin-developer `install-system-domain.sh` after libs-back) | `AVFoundation/GNUmakefile.preamble:7–17`, `-DAVFOUNDATION_HAVE_FFMPEG=1`. The README lists audio aac, aif(f), caf, m4a, mp3, wav and video m4v, mov, mp4, mpeg, mpg | avformat, avcodec, avutil (FluidSynth is optional and not listed anywhere) |
| **Player.app** (`Player/GNUmakefile:79–81`, `StreamPlayer.m`) | Internet radio and URLs: HTTP/HTTPS with `reconnect`/`icy` options (`StreamPlayer.m:155–159`), `.m3u`/`.m3u8` (HLS), direct mp3/wav/ogg/flac/m4a/aac/mp4 (`PlayerController.m:1585`); "Opus, AAC, MP3" (`:3355`). Modern API (`swr_alloc_set_opts2`). Also links libs-av. YouTube goes through an external `yt-dlp` (optional; not installed, and needs Python) | avformat (+ network, TLS), avcodec, swresample, swscale |
| **Whisper.app** (`Whisper/WCapture.c:95–139`, `WAudioLoader.c:18–25`) | Runs the **`ffmpeg` CLI**: `-f oss -i <dev> -ar 16000 -ac 1 -f f32le -` for capture, and `ffmpeg -i <file> -f f32le -acodec pcm_f32le` for file decode | the `ffmpeg` program, avdevice (OSS indev), avfilter (aresample), the pcm_f32le encoder and f32le muxer |
| Phone.app | README only (baresip). **`.DISABLED`** | — |

Whisper also needs **whisper.cpp**, which isn't in any `OSSupport/*.txt`, so `Whisper/GNUmakefile:39–47` prints
"SKIPPED" and Whisper isn't built on NextBSD today **[V]**. The `ffmpeg` CLI and avdevice are therefore optional
until whisper.cpp is planned.

**Minimal configure (FFmpeg n9.0.2), LGPL, no external libraries** (built for this audit; flags in
`tools/ffmin.sh`):
```
--enable-shared --disable-static --disable-doc --disable-debug --disable-autodetect
--disable-everything --disable-programs --disable-avdevice --disable-avfilter      # profile "libs"
--enable-network --enable-openssl                                                   # base OpenSSL for https/tls
--enable-decoder=aac,aac_latm,mp3float,mp3,flac,vorbis,opus,alac,pcm_s16le,pcm_s16be,pcm_s24le,pcm_s24be,\
pcm_s32le,pcm_f32le,pcm_f32be,pcm_u8,pcm_alaw,pcm_mulaw,h264,hevc,mpeg4,mpeg1video,mpeg2video,vp8,vp9,mjpeg
--enable-demuxer=mov,mp3,aac,flac,ogg,wav,aiff,caf,hls,mpegts,mpegps,matroska,flv,ac3,pcm_f32le
--enable-parser=aac,aac_latm,mpegaudio,flac,opus,vorbis,h264,hevc,mpeg4video,mpegvideo,vp8,vp9,mjpeg
--enable-protocol=file,pipe,http,https,tcp,tls,hls,crypto,icecast,httpproxy
--enable-bsf=aac_adtstoasc,h264_mp4toannexb,hevc_mp4toannexb,vp9_superframe_split
# profile "cli" (Whisper): drop --disable-programs/avdevice/avfilter, add
#   --disable-ffplay --disable-ffprobe --enable-indev=oss --enable-encoder=pcm_f32le --enable-muxer=f32le
#   --enable-filter=aresample,aformat,anull,null,format,scale,abuffer,abuffersink,buffer,buffersink
```
Keep x86 asm on amd64 (needs `nasm` as a **build** tool in CI, so add it to nextbsd-toolchain) **[I]**. Leave out
AV1 (software AV1 needs dav1d, which is optional), every encoder except pcm_f32le, every external codec library
(x264/x265/lame/vpx/aom/…) and all hardware acceleration (VAAPI/VDPAU/Vulkan).

**Licence [I]:** without `--enable-gpl` the build is LGPL-2.1+. FFmpeg's configure treats OpenSSL as incompatible
only with `--enable-gpl` (without `--enable-nonfree`), so LGPL plus base OpenSSL is allowed. Check that against
9.0.2's `configure` at pin time.

**Dependencies:** OpenSSL and zlib (base). Nothing else.

**Size:**

| Profile | Installed size |
|---|---|
| minimal "libs" (libs-gui, libs-av, Player) | **6.8 MiB** measured [V build]: avcodec 4.19, swscale 1.16, avformat 0.71, avutil 0.69, swresample 0.10 MiB; headers +1.4 MiB. TLS wasn't compiled on the audit host (no OpenSSL headers there); adding it is a few tens of KiB [E] |
| minimal "cli" (+ the `ffmpeg` program for Whisper) | **7.5 MiB** measured: + avfilter 0.23, avdevice 0.04, `ffmpeg` 0.41 MiB |
| upstream default build with no external libraries (`--disable-autodetect`, everything else default) | **21.2 MiB** measured (avcodec 12.4, avfilter 3.7, avformat 2.5 MiB, + ffmpeg/ffprobe) |
| FreeBSD `ffmpeg` 9.0.2 (today) | own **40.2 MiB**; closure **106 packages, 1,760 MiB** (aom, dav1d, x264, x265, svt-av1, libplacebo, vulkan-loader, libva/vdpau, gnutls, libass, harfbuzz, librsvg2-rust, glib, …) **[V catalogue]** |

**Boundary:** libs-gui and libs-av find FFmpeg at their configure/build time, so FFmpeg must be built **before
GNUstep**. It belongs in `nextbsd-gnustep-support`.

---

## 2. D-Bus and Avahi: removal inventory and Darwin-pattern replacements

### 2.1 Recommendation

**Don't ship D-Bus, and don't add an `org.nextbsd.dbus` job.**
- **GNUstep apps:** global menu, file viewer, Dock badges and speech already travel over GNUstep DO. Keep those as
  the only IPC.
- **Foreign toolkit apps (GTK, Qt, Electron, Firefox/Chromium):** they speak only D-Bus for the global menu
  (`com.canonical.dbusmenu`, `org.gtk.Menus`), "show in folder" (`org.freedesktop.FileManager1`) and launcher badges
  (`com.canonical.Unity.LauncherEntry`). On NextBSD they lose those integrations:
  - their menus stay in-window;
  - "show in folder" falls back to `xdg-open` on the directory;
  - badges are absent.
- **No Darwin mechanism can stand in for those**, because the client side lives inside the foreign toolkit.
  minibus (gershwin-components `minibus/`, `.DISABLED`) is a D-Bus daemon too, so it's out under the same decision.
- **System-level events** (network change, power, disk mount, the console user) use **notifyd** (`notify_post` /
  `notify_register_*`) and launchd/XPC services, not a system bus.

### 2.2 Every D-Bus touch point

| # | Where (file:line) | What it does | Replacement |
|---|---|---|---|
| D1 | gershwin-components `Menu/DBusConnection.m:88` (`dbus_bus_get(DBUS_BUS_SESSION)`), `DBusMenuImporter.m`, `GTKMenuImporter.m`, `DBusMenuParser.m`, `DBusSubmenuManager.m`, `DBusMenuActionHandler.m`, `GTKActionHandler.m`, `MenuProtocolManager.m`; link: `Menu/GNUmakefile:137,145` and `GNUmakefile.in:137` | Registers `com.canonical.AppMenu.Registrar`, imports `com.canonical.dbusmenu` and `org.gtk.Menus`/`org.gtk.Actions` menus from foreign apps; `_KDE_NET_WM_APPMENU_*` atoms locate them | **Drop the feature on NextBSD.** GNUstep apps already use `GNUStepMenuImporter.m` (NSConnection/DO). **Upstream change needed:** make D-Bus optional in Menu (`HAVE_DBUS` guard and `--disable-dbus`, as Workspace already does), because Menu won't link without libdbus today. **Blocker for the final step** |
| D2 | `Menu/AppMenuWidget.m:2354–2360`, `Menu/ActionSearch.m:1212–1214` | Menu calls `org.freedesktop.FileManager1.ShowFolders` on Workspace (for example, "Show in Workspace") | **GNUstep DO:** `[[NSWorkspace sharedWorkspace] selectFile:inFileViewerRootedAtPath:]`. libs-gui's `NSWorkspace.m:1215–1227` forwards that to the workspace application's DO proxy (`_workspaceApplication`) **[V]** |
| D3 | gershwin-workspace `Workspace/Workspace.m:100–110,1098–1110`, `FileManagerDBusInterface.{h,m}`, `DBusConnection.{h,m}` (`:109` session bus) | Serves `org.freedesktop.FileManager1` so browsers' "show in folder" opens Workspace | **Drop on NextBSD:** `./configure --disable-dbus` (`configure.ac:94–97`). GNUstep apps use NSWorkspace/DO |
| D4 | gershwin-workspace `Desktop/Dock/DockServiceDBus.{h,m}` (`HAVE_DBUS`) | Serves `com.canonical.Unity.LauncherEntry` (badges and progress for foreign apps) | **Drop on NextBSD.** The DO service `DockIcon` (`Desktop/Dock/README.md`) already covers GNUstep apps |
| D5 | gershwin-system `Library/Scripts/Gershwin.sh:33–42` | `export $(dbus-launch)` when Menu is installed, plus `GTK_MODULES=appmenu-gtk-module` | **Guard it:** run it only if `dbus-launch` exists (`command -v dbus-launch`), so NextBSD sessions start cleanly. Also drop `GTK_MODULES` when there's no bus |
| D6 | gershwin-desktop `targets/nextbsd/overlays/System/Library/LaunchDaemons/org.freedesktop.dbus-system.plist` and `targets/nextbsd/build.sh:228–248` | Starts the **system** bus from launchd; the build fails if `dbus-daemon` is missing | **Delete both.** Nothing in Gershwin connects to the system bus: the only `dbus_bus_get` calls are `DBUS_BUS_SESSION` (D1, D3) **[V]**. The plist comment says "much of the X11 stack" uses it; that's FreeBSD-package residue (avahi-daemon, cups) **[I]** |
| D7 | gershwin-components `LoginWindow/LoginWindow.m:2326` | Kills the user's leftover `dbus-daemon` at logout | Harmless; no change needed (a no-op if there's no D-Bus) |
| D8 | gershwin-developer `Library/Scripts/run-uitests.sh:360`, `uitest-session.sh:125` | CI UI tests start a session bus with `dbus-launch` | Guard as in D5. On NextBSD, `uitest` runs without a bus |
| D9 | gershwin-developer `README.md:66` ("libdbus … optional") | Documents D-Bus as optional | Note "not on NextBSD" |
| D10 | gershwin-components `Build/Resources/GNUstep.info.plist:88–96` (libs-dbuskit header map), `Blacklist.plist:16` | The Build.app catalogue (header→library hints); **DBusKit isn't checked out or built** (`checkout.sh` REPOS) | None. Never add `libs-dbuskit` |
| D11 | gershwin-components `minibus/` (`.DISABLED`) | A minimal D-Bus daemon in Objective-C | None (it stays disabled) |
| D12 | gershwin-windowmanager `xcb/services/EWMHService.m:1816` | Lists the `_KDE_NET_WM_APPMENU_*` X atoms | None (X atoms, not D-Bus) |
| D13 | **Hidden:** libs-base's Avahi backend (`GSAvahiClient.m`): avahi-client talks to avahi-daemon **over the system D-Bus** | NSNetService over Avahi | Gone when libs-base uses `mdns` (§2.3) |
| D14 | **Transitive through FreeBSD packages [V catalogue]:** `cups → dbus, avahi-app`; `portaudio → jackit → dbus`; `freerdp → cups`; `ImageMagick7 → ghostscript10 → cups` | Pulls D-Bus in without Gershwin asking | Apple's CUPS (§2.3); build portaudio **without JACK** (`-DPA_USE_JACK=OFF`, gnustep-support); FreeRDP `-DWITH_CUPS=OFF`; ImageMagick removed (gershwin-developer#79) |

**Notifications and tray [V: absent].** There's no `org.freedesktop.Notifications` server and no StatusNotifierItem
host in any Gershwin repo. If a notification centre is added, use **GNUstep's distributed notifications** (`gdnc`,
DO) for app-to-app delivery, and **notifyd** for system-originated events. Foreign apps' D-Bus notifications would
then be dropped.

### 2.3 Every place Avahi can come in, and how to point it at mDNSResponder

| # | Where | Today | What to do |
|---|---|---|---|
| A1 | **libs-base** `configure.ac:3785–3827` | `--with-zeroconf-api=any` by default; **if both `dns_sd.h` and `avahi-client/client.h` are found, it prefers Avahi** (`:3816–3820`). That's the trap that caused nextbsd/nextbsd#298 | gershwin-developer already passes `--with-zeroconf-api=mdns` and `LDFLAGS=-L/usr/lib/system` on NextBSD (`install-system-domain.sh:192–210`) **[V]**. **Add:** fail the build if `HAVE_MDNS` comes out 0 (for example, grep `config.status`). A silent `HAVE_MDNS=0` gives the SIGSEGV that comment describes. If NextBSD builds GNUstep itself (Q1), use the same flags |
| A2 | **Apple CUPS** (direction row 32) | FreeBSD's `cups` package pulls `avahi-app` + `dbus` | Configure Apple's CUPS with `--with-dnssd=mdnsresponder` (CUPS ≥ 2.4; older trees use `--enable-dnssd`) and **without** Avahi/D-Bus (`--disable-dbus`) **[I: confirm against the Apple CUPS tag]** |
| A3 | gershwin-components `Sharing/GSServiceDiscoveryManager.m:432–492` | Publishes through NSNetService, then also forks `avahi-publish-service`/`avahi-publish-address` so the announcement outlives the app | On NextBSD, NSNetService is backed by `dns_sd`. For persistence, use a launchd job that holds the registration (the pattern of NextBSD's own `/usr/libexec/sshd-mdns-register`, started from `sshd-keygen-wrapper`). launchd-842's `Sockets`/`Bonjour` key is parsed (`launchctl.c:1546–1553`), but it's posted as a `com.apple.bonjour.registration` LaunchEvent that **nothing in NextBSD consumes yet** **[V: the only hit for that string is launchctl.c]**. Implementing that consumer in mDNSResponder is the Darwin-native fix (a candidate userland ticket) |
| A4 | `Sharing/gershwin-sharing-mdns.sh:32–37` (+ a systemd unit) | Restores announcements after reboot with `dns-sd` or `avahi-publish-service` | `dns-sd` is preferred and works with mDNSResponder's `dns-sd` client (`src/mDNSResponder/Clients/dns-sd.c` in nextbsd-userland). On NextBSD, ship it as a launchd job, not systemd |
| A5 | `Sharing/sharing-helper.c:145–156` | `service avahi-daemon restart \|\| service mdnsd restart` after a hostname change | On NextBSD, `launchctl kickstart`-style restart of mDNSResponder isn't needed; mDNSResponder follows hostname changes through configd **[I]**. Skip it on NextBSD |
| A6 | `Phone/PreferencesController.m:255–303` (`.DISABLED`) | Runs `avahi-browse -t -r _sip._udp` | If re-enabled: NSNetServiceBrowser |
| A7 | `NetworkBrowser/GNUmakefile:43–51` | pkg-config `dns-sd`, then `avahi-compat-libdns_sd`, then `/usr/include/dns_sd.h` | It finds base `dns_sd.h` **[I]**. Optionally ship a `dns-sd.pc` in nextbsd-userland so pkg-config wins first |
| A8 | Workspace `Network/NetworkServiceManager.m`, `RemoteDesktop/RemoteDesktop.m:391–403` | NSNetServiceBrowser | Fine with A1. The `sigsetjmp` "Avahi abort" guard (`NetworkServiceManager.m:18–36`) is dead code there |
| A9 | gershwin-system `SystemPrepare.sh:653–656` | `sysrc avahi_daemon_enable` (FreeBSD path) | Not reached on NextBSD (the target writes `ID=nextbsd`) **[I]** |
| A10 | RemoteDesktop `README.md` | Tells users to install `avahi` | Documentation |
| A11 | **Libraries in this audit** | FFmpeg, flite and libvncserver have **no** zeroconf option **[V: libvncserver CMake options; I: FFmpeg/flite]**. FreeRDP has no mDNS of its own; its only Avahi path is CUPS, which `-DWITH_CUPS=OFF` removes. portaudio pulls D-Bus only through JACK | Flags as listed in §1 |
| A12 | **E23/X stack** | XLibre/Mesa have no Avahi | none |

---

## 3. squashfs (moved to E15, nextbsd/nextbsd#471)

**What they're used for [V]:**

| Tool | Gershwin consumer | Purpose |
|---|---|---|
| `squashfs-tools-ng` → **`libsquashfs`** | gershwin-workspace `AppImageIconProvider.m` (`configure.ac:104–140`, `HAVE_SQUASHFS`), gershwin-components `make_services/AppImageReader.m` (`GNUmakefile:27–36`, `HAVE_LIBSQUASHFS`) | Read **AppImage** payloads **without mounting** to get the icon and `.desktop` data, so Workspace shows real icons and make_services registers AppImages as applications. Optional at build time |
| `fusefs-squashfuse` → **`squashfuse`** | gershwin-workspace `VolumeManager.m:781–815` (double-clicking a `.squashfs` mounts it); gershwin-system `Library/Scripts/MountSystemImage.sh:19,103` (`squashfuse -o allow_other <newest *.squashfs> /System`) | Mount a squashfs image, including a squashfs-packaged `/System` (gershwin-build artifacts) |

They're **not** used for live images. NextBSD's and Gershwin's live ISOs use `mkuzip`/`geom_uzip` + unionfs
(`targets/nextbsd/build.sh:339–395`). The `mksquashfs` lines in gershwin-developer's `build.yml` are Linux/FreeBSD CI
artifacts. AppImages themselves carry a static runtime with squashfuse built in. NextBSD needs only the kernel FUSE
(compiled in per nextbsd-kernel#60) plus the Linux ABI modules to run them, so these two packages are desktop
integration, not a requirement for running AppImages **[I]**.

**What they need on NextBSD:**
- FUSE: in the kernel already (nextbsd-kernel#60).
- `squashfuse` needs **libfuse3** (libfuse/libfuse **fuse-3.18.3**, meson). FreeBSD base has only the kernel side, so
  libfuse3 has to be built too.
- Both need the zlib, xz, zstd and lz4 decompressors. Base has `libz` and `liblzma`. FreeBSD's zstd in base is
  private (`libprivatezstd`), so the public `libzstd` and `liblz4` must be built or linked statically. LZO can be
  dropped (`--without-lzo`) **[I]**.
- Pins: **squashfs-tools-ng v1.3.2** (autotools: `--without-lzo`, plus `--disable-tools` if only the library is
  wanted, or keep `rdsquashfs`/`sqfs2tar`); **squashfuse 0.6.5** (autotools: `--without-lzo`, `squashfuse` +
  `squashfuse_ll`).
- Size: FreeBSD closures are 5.4 MiB and 5.3 MiB (with lz4, lzo2, zstd and fusefs-libs3) **[V catalogue]**. A
  trimmed NextBSD build is about 3 MiB in total **[E]**.

**Placement recommendation** (superseded by D12: the maintainer put squashfs in nextbsd-gershwin-support):
- Both are third-party, non-Apple and non-FreeBSD, and E15 owns mounting. Put **libfuse3 + squashfuse +
  squashfs-tools-ng (+ zstd/lz4 if not otherwise available)** in **`nextbsd-contrib`** as part of base
  (`NextBSD-contrib`). kernel#60's goal is AppImages on NextBSD, so it fits base, and Gershwin then needs no extra
  package for rows 34–35.
- One caveat: contrib's rule 3 (links only against the compat sysroot) holds only if zstd and lz4 are vendored in
  contrib as well.
- *(Not adopted: the maintainer chose the AppImage model instead, a private temporary mount the user never sees, with no DiskArbitration or `/Volumes`; see D12.)* **Darwin pattern for E15 stage C/D:** don't let Workspace exec `squashfuse` directly. Register squashfs as a
  DiskArbitration filesystem bundle (`/Library/Filesystems/squashfs.fs`, the `hdiutil`/DiskImages model), so that
  `diskarbitrationd` mounts the image under `/Volumes` and Workspace asks DA. That's an E15 decision and is flagged
  here only.

---

## 4. Final step: the Gershwin NextBSD target stops using FreeBSD's pkg repo file

### 4.1 Where `FreeBSD.conf` / `pkg.FreeBSD.org` is written, used or depended on

Line numbers are on `main`. `dev` is offset by +24 lines in build.sh, because dev adds a base-package eviction check.

| # | File:line | What |
|---|---|---|
| F1 | gershwin-desktop `targets/nextbsd/build.sh:127–131` (comment) | "Two repos: FreeBSD ports (Gershwin's deps) + the NextBSD flat repo" |
| F2 | **`build.sh:139–146`** (`dev`: 163–170) | **Writes `$ROOTFS/usr/local/etc/pkg/repos/FreeBSD.conf`** with `url: "pkg+https://pkg.FreeBSD.org/FreeBSD:15:${ABIARCH}/latest"`, `enabled: yes`. It ships in the image |
| F3 | `build.sh:147–153` | Writes `NextBSD.conf` (keep it). Its URL is still `nextbsd-redux/nextbsd-pkg` (`:53`); update it to the `nextbsd` org |
| F4 | `build.sh:154–157` | `pkg.conf` with `ABI = FreeBSD:15:<arch>` and `IGNORE_OSVERSION`. This is the ABI string, not a repo, so keep it (the NextBSD repo uses that ABI) |
| F5 | `build.sh:189–194` (comment) | "Bootstrap.sh installs the X11/dbus/cairo/... deps from the FreeBSD repo configured in step 3" |
| F6 | **`build.sh:200`** (`dev`: 224) | `pkg install -y git` inside the chroot, which **resolves from FreeBSD.conf** |
| F7 | **`build.sh:203`** → gershwin-developer **`Library/Scripts/bootstrap.sh:134–148`** | `pkg install -y $missing` for every line of `Library/OSSupport/nextbsd.txt`, from **all enabled repos**, which in practice means FreeBSD. bootstrap.sh has no repo file of its own; it depends on whatever the image configured |
| F8 | **`build.sh:209–224`** (`dev`: 233–248) | Installs `pkglist.txt` "from the FreeBSD repo configured in step 3" |
| F9 | `build.sh:239–248` | Checks for `/usr/local/bin/dbus-daemon` (a FreeBSD package) and runs `dbus-uuidgen` |
| F10 | `targets/nextbsd/pkglist.txt:1–2` | Header: "baked into the … ISO from the FreeBSD ports repo (pkg.FreeBSD.org)" |
| F11 | `pkglist.txt:9–11` | "The X client libs (cairo, libXft, dbus, ...) are already installed … by Bootstrap.sh" |
| F12 | `overlays/.../org.freedesktop.dbus-system.plist:36` | `/usr/local/bin/dbus-{uuidgen,daemon}` (FreeBSD package paths) |
| F13 | `build.sh:268–286` | `pkg clean` + `rm -rf …/var/db/pkg/repos`: this cleans the FreeBSD catalogue (1.66 GiB on the FreeBSD flavor). With only the NextBSD repo it's still useful, so keep it |
| F14 | `.github/workflows/dev-nextbsd.yml` / `rc-nextbsd.yml` `prepare: pkg install -y git` | Runs on the **build host** VM (vmactions FreeBSD 15.1), not in the image, so it's out of scope |
| F15 | `build.sh:~513` | `fetch https://download.freebsd.org/…/src.txz` for `mkisoimages.sh`. That's a FreeBSD release artifact, not the pkg repo; the same as NextBSD's own build. Out of scope, noted only |

gershwin-developer itself contains **no** `FreeBSD.conf` or `pkg.FreeBSD.org` string **[V grep]**. Its dependency is
implicit (F7).

### 4.2 Exact changes

**gershwin-developer (proposed upstream):**
1. `Library/OSSupport/nextbsd.txt` → the direction page's target list: `NextBSD-xlibs`, `NextBSD-mesa`,
   `NextBSD-xlibre`, `NextBSD-gnustep-support`, plus `NextBSD-toolchain` if Q1 says GNUstep is built on the
   machine.
   - **Drop `NextBSD-gershwin-support`** while it has no content (see §0).
   - If D13 (E23) puts the X packages in `NextBSD-everything`, drop those three lines too.
   - Rows 34–35 come from `NextBSD-contrib` (base) if §3 is adopted, so they need no line.
   - The `dev` branch's extra `libXtst` is covered by E23 (nextbsd-xlibs, E23 Audit 3 row 14).
2. `Library/Scripts/bootstrap.sh`, `nextbsd)` branch (`:134–148`):
   - **strip comments and whitespace** the way the debian branch does (`:60–62`). The target list has `#` comments,
     and today's loop would pass them to `pkg info`;
   - install **from the NextBSD repo only:** `pkg install -y -r NextBSD $missing`;
   - optionally fail if `pkg -vv` shows any enabled repo other than `NextBSD`.
3. `Library/Scripts/install-system-domain.sh` (NextBSD branch):
   - keep `--with-zeroconf-api=mdns` and fail if `HAVE_MDNS=0` (§2.3 A1);
   - build gershwin-workspace with `--disable-dbus`;
   - build Menu without D-Bus once Menu supports it (§2.2 D1);
   - build libs-gui with flite/FFmpeg found in the support prefix (Q7 decides the paths).
4. `Library/Scripts/run-uitests.sh:360`, `uitest-session.sh:125`: guard `dbus-launch` (D8).

**gershwin-components (proposed upstream):** make D-Bus optional in Menu (`HAVE_DBUS`, `--disable-dbus`), and switch
Menu's `FileManager1` calls to NSWorkspace (D1, D2). Sharing: drop the `avahi-publish-*` fallback on NextBSD (A3–A5).

**gershwin-system (proposed upstream):** in `Gershwin.sh:33–42`, run `dbus-launch` only if it exists (D5).

**gershwin-desktop `targets/nextbsd` (proposed upstream):**
1. `build.sh:139–146`: **delete the `FreeBSD.conf` heredoc.**
2. `build.sh:127–131,189–194,209–218`: rewrite the comments to say "NextBSD repo only".
3. `build.sh:53,147–153`: change the repo URL to `github.com/nextbsd/nextbsd-pkg/releases/download/continuous-${ARCH}`
   (the org rename) and keep `NextBSD.conf` as the only file in `usr/local/etc/pkg/repos/`.
4. `build.sh:200`: `pkg install -y git` has no NextBSD source. Either clone gershwin-developer **on the build host**
   and copy it into `$ROOTFS/Developer` (the host already has git), or wait for a NextBSD git (blocker B1).
   checkout.sh also needs git in the chroot (B1).
5. `build.sh:223`: `pkg install -y -r NextBSD $EXTRA_PKGS`.
6. `build.sh:228–248` + `overlays/System/Library/LaunchDaemons/org.freedesktop.dbus-system.plist`: **delete** (D6).
7. Add the check from the direction page:
   `[ "$(ls $ROOTFS/usr/local/etc/pkg/repos)" = "NextBSD.conf" ]`, plus
   `chroot $ROOTFS pkg query '%R %n' | grep -v '^NextBSD '` must be empty (`%R` is the repository a package came
   from). The `dev` branch's `assert_pkgs_installed` is the place to add it.
8. `pkglist.txt` becomes:
   ```
   # Runtime packages for Gershwin on NextBSD, from the NextBSD repo only.
   NextBSD-xlibre     # server + evdev/joystick/keyboard/mouse/synaptics/vmmouse/scfb/vesa, xdotool, xset, setxkbmap, xinput (E23 nextbsd-xlibre#5)
   NextBSD-mesa       # replaces mesa-dri (E23)
   ```
   - Drop `git` (B1);
   - drop `sudo` (base: nextbsd-contrib);
   - drop `nano` (base has `pico` from nextbsd-contrib. Either Gershwin accepts pico, or nano is added to contrib:
     B2).
   - If D13 puts the X packages in `NextBSD-everything`, the file can go away.

### 4.3 FreeBSD packages with no NextBSD replacement planned yet (blockers)

| # | Package | Who needs it | Status in E23/E24 | Blocks |
|---|---|---|---|---|
| **B1** | **`git`** | `build.sh:200`; `pkglist.txt:19`; gershwin-developer `checkout.sh` (clones 19 repos) | **Not planned anywhere.** nextbsd-contrib has sudo, zsh, pico; FreeBSD base has no git **[V]** | The image build unless clones move to the host. Users who rebuild Gershwin on the machine (`/Developer`) |
| **B2** | `nano` | `pkglist.txt:47` (convenience) | Not planned. Base has `pico` (nextbsd-contrib) | Only if Gershwin insists on nano |
| **B3** | **Menu.app links `-ldbus-1`** | gershwin-components `Menu/GNUmakefile:137` | Upstream change needed (D1) | Building Gershwin with no `dbus` package at all |
| **B4** | Build tools (`llvm`, `gmake`, `cmake-core`, autotools, `pkgconf`) | bootstrap/`make install` on the machine | Pending Q1 (`NextBSD-toolchain`) | The whole on-machine build path |
| **B5** | Transitive libraries FreeBSD resolved silently: **libfuse3**, **zstd/lz4** (public), **epoll-shim** (FreeRDP), `nasm` (FFmpeg build), `libXtst` (dev branch, DriveUI) | §1, §3 | libXtst: in E23 (nextbsd-xlibs). The others are new items from this audit | rows 34–35, RemoteDesktop, FFmpeg asm |
| B6 | `whisper.cpp` (Whisper.app), `yt-dlp` (Player YouTube), `baresip` (Phone) | Optional | Not in any list today; Whisper is skipped upstream | Nothing now. Note them for later |
| B7 | NextBSD's own `pkg` from the NextBSD repo | `NextBSD-everything` | nextbsd/nextbsd#545 → nextbsd-pkg#19 | The check in 4.2 (target 7) on `pkg info pkg` |

Everything else in `nextbsd.txt` and `pkglist.txt` already has a planned home: E23, gnustep-support, userland
(ICU, CUPS), freebsd-compat (OpenSSL), or contrib (curl, wget, sudo).

---

## 5. Risks and open questions

1. **Menu without D-Bus is an upstream change.** Until Gershwin accepts a `--disable-dbus` Menu, the NextBSD target
   needs libdbus at build time. Avoid a NextBSD fork of Menu.
2. **Losing foreign-app integrations** (global menu for Firefox/GTK/Qt, "show in folder", badges) is user-visible.
   Say so in the release notes; it follows from the D-Bus decision.
3. **libs-base zeroconf can silently drop to "none"** if the `dns_sd` link test fails (no `-L/usr/lib/system`). That
   gives the SIGSEGV that install-system-domain.sh's own comment describes. Add a hard check. Any stray Avahi header
   in a prefix is harmless only while `mdns` is forced.
4. **FFmpeg 9.0 API vs libs-gui/libs-av at the pinned commits.** Player already uses the modern channel-layout API;
   libs-gui's `GSMovieView`/`GSAudioPlayer` and libs-av weren't compile-tested here. Fallback pin: n8.1.3.
5. **FFmpeg trim is a list of guesses about content.** Radio streams are mostly MP3/AAC/Opus over HTTP/HLS, and
   local files mostly MP4/MKV/MP3/FLAC. Missing a codec gives a "can't open" error rather than a crash, but keep the
   list in one documented place so it can grow.
6. **Licences:** an LGPL FFmpeg with base OpenSSL should be fine (check `configure` at the pin). flite is BSD-like.
   libvncserver is GPL-2.0, which matters only if it's shipped linked into GNUstep-licensed apps (fine for GPL/LGPL
   apps; flag it for the NextBSD licence audit). FreeRDP is Apache-2.0.
7. **The repo split (Q5):** this audit recommends no `nextbsd-gershwin-support` in phase one. If the maintainer keeps
   the repo anyway, it still has to build **before** GNUstep (flite and FFmpeg are configure-time inputs to
   libs-gui/libs-av), which defeats the split.
8. **RemoteDesktop/BhyveAssistant revival** needs a FreeRDP 3 port and a decision on bhyve; neither is NextBSD's to
   make. Track upstream.
9. **git (B1)** is the one gap that blocks the image build outright. Options: clone on the host, add git to
   nextbsd-contrib (a large dependency set: curl, expat, pcre2; Perl/Python optional with `NO_PERL`/`NO_PYTHON`), or
   ship Apple's git (Apple's Xcode git isn't open source as a buildable tree; upstream git is) **[I]**. Needs a
   maintainer call.
10. **launchd `Bonjour` socket key:** it's parsed but has no consumer in NextBSD (A3). Adding the
    `com.apple.bonjour.registration` event consumer to mDNSResponder would give Sharing a pure Darwin mechanism. That's
    a userland ticket candidate, not an E24 blocker.
11. **Install prefix (Q7)** affects every flag above (`pkg-config` paths for libs-gui's FFmpeg/flite probes, and the
    `-I/usr/local/include/flite` hardcoded in `libs-gui/Tools/speech/GNUmakefile`). Wherever it lands, libs-gui's
    speech makefile needs that path patched.
12. **Measured sizes are Mach-O arm64** from the audit host; ELF amd64 with x86 asm will differ by roughly ±15%.
