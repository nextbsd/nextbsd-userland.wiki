# nextbsd-userland

Design notes for the NextBSD userland — launchd, accounts/directory service, the
single `/compat/linux` root, and the pieces that connect them. Per-feature tickets
live in the [nextbsd/nextbsd](https://github.com/nextbsd/nextbsd) meta repo; this
wiki holds the cross-cutting design that spans components.

## Design documents

- [Linux: user-aware chroot](Linux-users-in-chroot) — issue
  [#529](https://github.com/nextbsd/nextbsd/issues/529). Let a regular (non-root)
  user enter `/compat/linux` **as themselves**, landing in **their home** and reaching
  **their own data**, to run an AppImage / portable app. Directory-service NSS in the
  chroot + `/Local`/`/Network` mounts + unprivileged chroot.
- [The `nss_nextbsd` glibc NSS module](Linux-chroot-glibc-nss-module) — the in-chroot
  identity provider (a glibc port of `nss_directory_services`); the implementation
  blueprint for the NSS piece above.

- [E36 desktop design](E36-Desktop-Design): the WindowServer desktop (the Dock, minimizing,
  workspaces, gestures, tiling, menus, settings), epic
  [nextbsd/nextbsd#623](https://github.com/nextbsd/nextbsd/issues/623).
- [Settings apps design](Settings-Apps-Design): separate settings apps in `/System/Applications`
  (Keyboard, Trackpad, Mouse, Displays…), their shared framework, the WindowServer settings
  request and the privileged helper; issue [#626](https://github.com/nextbsd/nextbsd/issues/626).
- [SettingsHelper](SettingsHelper): the settings apps' privileged helper: its rights and
  rules, every operation, how apps call it and how to add one.
- [How sound works](How-Sound-Works): audiod, the system mixer behind `/dev/dsp` (separate
  output and input, switched live), Sound.app, choosing devices from the command line, and
  what app developers should do; issue [#635](https://github.com/nextbsd/nextbsd/issues/635).

## Epic plans

- [E2 Boot, init & console — completion plan](E2-Boot-Init-Console-Plan) — epic
  [nextbsd#435](https://github.com/nextbsd/nextbsd/issues/435): status, fixes, PR waves and open
  decisions for the remaining E2 tickets.
- [E4 Darwin kernel events (`PF_SYSTEM`) — completion plan](E4-Darwin-Kernel-Events-Plan): epic
  [nextbsd#437](https://github.com/nextbsd/nextbsd/issues/437). Kernel phases K0–K4 and the userland
  rework that moves configd, ipconfigd, mDNSResponder and launchd to Darwin's kernel-event path.
- [E3 Logging, notify & dispatch runtime — grooming assessment](E3-Logging-Notify-Dispatch-Assessment): epic
  [nextbsd#436](https://github.com/nextbsd/nextbsd/issues/436). Which of the 10 open tickets still apply after E1/E2,
  the #541 → #540 silent-boot path, and what to defer or close as won't-do.

- [E16 Bluetooth — revised plan (Darwin shape)](E16-Bluetooth-Plan): epic
  [nextbsd#473](https://github.com/nextbsd/nextbsd/issues/473); **approved 2026-11-01; implementation under way.** `bluetoothd` and `bluetooth(8)` are the only Bluetooth userland (every FreeBSD Bluetooth binary stripped); `bluetoothd` owns
  SDP, pairing and the HID host with no FreeBSD helper daemons; Bluetooth HID through an `IOHIDUserDevice`-shaped
  virtual-HID transport into hidbus; the netgraph stack as kexts with NgUbt matched by IOKit. Built on four audits:
  [ticket rework](E16-Audit-1-Ticket-Rework) ·
  [Darwin Bluetooth](E16-Audit-2-Darwin-Bluetooth) ·
  [virtual HID prior art](E16-Audit-3-Virtual-HID-Prior-Art) ·
  [audio & firmware](E16-Audit-4-Audio-Firmware).

- [E19 Graphical boot experience — plan (Darwin shape)](E19-Graphical-Boot-Plan): epic
  [nextbsd#542](https://github.com/nextbsd/nextbsd/issues/542); **approved 2026-11-07; tickets filed.** A normal boot is graphical from the loader to
  getty or loginwindow: a `black` or `grey` splash with a kernel `vc_progress` spinner, the console repointed (never blanked) when
  the GPU driver attaches, released by `KD_GRAPHICS`/DRM master (loginwindow) or `TIOCSCTTY` (getty); `-v`/`-s` stay text. xnu's
  `PE_Video`/`PE_initialize_console` model in the in-kernel IOKit, the `NextBSD-bootloader`/`-gershwin` style packages, and a Darwin-style
  panic flow. Built on five audits:
  [loader splash](E19-Audit-1-Loader-Splash) ·
  [kernel console](E19-Audit-2-Kernel-Console) ·
  [DRM takeover](E19-Audit-3-DRM-Takeover) ·
  [getty/loginwindow handoff](E19-Audit-4-Getty-Loginwindow-Handoff) ·
  [panic screen](E19-Audit-5-Panic-Screen).

- [E93 Flicker-free boot, the XNU way — plan](E93-Flicker-Free-Boot-Plan): epic
  [nextbsd#1060](https://github.com/nextbsd/nextbsd/issues/1060) (27.1.0); **approved 2026-12-25.** The boot mode is set once before the kernel
  (loader.efi from the EDID; the GPU firmware on the Pi), and every later stage adopts it: a C IOFramebuffer/IODisplay family in the
  kernel IOKit with Apple's names and keys, one drm-kmod → IOFramebuffer bridge with per-driver adopt hooks, EDID read once per connect,
  WindowServer finding framebuffers by notification and releasing the console by opening one, and vt(4) removed in stages. Built on three audits:
  [XNU console](E93-Audit-1-XNU-Console) ·
  [IOGraphics](E93-Audit-2-IOGraphics) ·
  [tickets and contributions](E93-Audit-3-Tickets-and-Contributions).

- [E20 Networking gaps — plan (Darwin shape)](E20-Networking-Gaps-Plan): epic
  [nextbsd#543](https://github.com/nextbsd/nextbsd/issues/543); **approved 2026-11-08; tickets rewritten.** The rest of
  IPConfiguration, DHCPv6, DNS, `scutil` and `ipconfig`, WPA-Enterprise and live hostname changes, at the 10.9.5 baseline. Built on four audits:
  [service model](E20-Audit-1-Service-Model) ·
  [DHCPv6, DNS and ipconfig](E20-Audit-2-DHCPv6-DNS-ipconfig) ·
  [scutil and SPI](E20-Audit-3-scutil-SPI) ·
  [wland and hostname](E20-Audit-4-Wland-Hostname).

- [E21 FreeBSD module → kext conversion — plan](E21-FreeBSD-Module-Kext-Conversion-Plan): epic
  [nextbsd#546](https://github.com/nextbsd/nextbsd/issues/546). Which modules stay in the kernel and which become kexts, splitting
  the graphics drivers into their own repo by license, a kernel SDK boundary, data-driven kext
  builds, kextd and by-name loading. Built on four audits:
  [module inventory](E21-Audit-1-Module-Inventory) ·
  [repos, CI & packaging](E21-Audit-2-Repos-CI-Packaging) ·
  [loading model vs Darwin](E21-Audit-3-Loading-Model) ·
  [prior art](E21-Audit-4-Prior-Art).

- [E22 Source split — direction](E22-Source-Split-Direction): placeholder epic
  [nextbsd#560](https://github.com/nextbsd/nextbsd/issues/560); **direction only, audits pending.**
  Replacing `freebsd-src` with NextBSD's own repos (toolchain, kernel, kernel extensions, graphics, and
  a FreeBSD base repo), each owning its upstream paths and syncing straight from upstream FreeBSD, with a
  sync script and skill per repo. The `nextbsd/freebsd-src` fork goes away. E21 builds toward it.

- [E23 Display server & graphics stack — plan](E23-Display-Server-Graphics-Stack-Plan): epic
  [nextbsd#561](https://github.com/nextbsd/nextbsd/issues/561). A minimal X11 stack (libdrm, X client libraries, Mesa with llvmpipe, the XLibre server and drivers)
  built from pinned upstream source into `/usr/X11`, with no FreeBSD packages or ports, in four repos
  (nextbsd-toolchain → nextbsd-xlibs → nextbsd-mesa → nextbsd-xlibre). Built on four audits:
  [Mesa drivers & LLVM](E23-Audit-1-Mesa-Drivers-LLVM) ·
  [minimal LLVM](E23-Audit-2-Minimal-LLVM) ·
  [XLibre & X stack](E23-Audit-3-XLibre-X-Stack) ·
  [prior art & layout](E23-Audit-4-Prior-Art-Layout).

- [E24 GNUstep & Gershwin requirements — plan](E24-GNUstep-Gershwin-Requirements-Direction): epic
  [nextbsd#574](https://github.com/nextbsd/nextbsd/issues/574); tickets filed. Where every
  `nextbsd.txt` requirement lands (Apple sources in nextbsd-userland, nextbsd-contrib, the E23 repos, new
  nextbsd-gnustep-support / nextbsd-printing-support / nextbsd-gershwin-support), with the
  NextBSD package for each, and the final step that drops FreeBSD's repo file. Built on four audits:
  [build model](E24-Audit-1-GNUstep-Build-Model) ·
  [support libraries](E24-Audit-2-GNUstep-Support-Libraries) ·
  [Darwin & base candidates](E24-Audit-3-Darwin-And-Base-Candidates) ·
  [Gershwin libraries & final step](E24-Audit-4-Gershwin-Libraries-And-Final-Step).

- [E25 Display server support — plan](E25-Display-Server-Support-Plan): epic
  [nextbsd#583](https://github.com/nextbsd/nextbsd/issues/583); tickets filed. A new repo,
  nextbsd-displayserver-support, holds what XLibre and the planned GNUstep WindowServer share (libdrm, pixman,
  expat, freetype, fontconfig, libxkbcommon, xkeyboard-config, the libinput stack), installed to `/usr`.
  XLibre stays as the X compatibility server; no Wayland. Built on three audits:
  [inventory & move](E25-Audit-1-Inventory-And-Move) ·
  [X-optional builds](E25-Audit-2-X-Optional-Builds) ·
  [prior art](E25-Audit-3-Prior-Art).
- [E38 GPU-composited WindowServer — plan](E38-GPU-Compositor-Plan): epic
  [nextbsd#642](https://github.com/nextbsd/nextbsd/issues/642); tickets filed. WindowServer composites with
  GBM + EGL + GLES2 wherever Mesa drives a GPU (v3d on the Pi 5, virgl, amd64), with pixman kept as the fallback and
  headless renderer. Phase 0 is measured on a Pi 500+: 4K/60 scanout through GBM on vc4, and 56 fps for a damage-only
  6-window composite. Then come damage and occlusion, zero-copy dmabuf buffers, and planes.
- [E42 Server.app — plan](E42-Server-App-Plan): epic
  [nextbsd#654](https://github.com/nextbsd/nextbsd/issues/654); tickets filed. Server.app manages this computer
  and every NextBSD computer Bonjour finds, always as root over SSH (this computer through `localhost`), and refuses
  anything that isn't NextBSD. `serveradmin`, an ordinary command run as root, does the work: no new daemon. Jails share
  one pkgbase base system and use DHCP with `name.local`; the app is in [apps-server](https://github.com/nextbsd/apps-server).

## Related

- The `/dev/ptmx` (new-pty inside the chroot) fix is designed in the
  [nextbsd-kernel wiki](https://github.com/nextbsd/nextbsd-kernel/wiki/Linux-pty-ptmx)
  (issue #530) — it makes *interactive* apps that allocate a pty work once a user is
  inside the root. It is adjacent to, and complementary with, the user-aware chroot.

- [Source repo conventions](Source-Repo-Conventions): layout and rules for repos that cross-build pinned upstream source
