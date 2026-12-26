# E93: Flicker-free boot, the XNU way — plan

Epic: [nextbsd/nextbsd#1060](https://github.com/nextbsd/nextbsd/issues/1060) (NextBSD 27.1.0).

**Status: approved 2026-12-25. The maintainer took every recommendation in the review. Tickets filed and regroomed (see "Phases and tickets").**

## Goal

From power-on to the login window or desktop, the picture never blanks, flashes or changes size, whatever the GPU and however late its driver loads. `-v` and `-s` still give a text console.

E19 ([plan](E19-Graphical-Boot-Plan), 27.0) got the first part working: the loader splash, the kernel spinner, and a console that's repointed instead of cleared. It did that with XNU's names (`PE_Video`, `PE_initialize_console`, `vc_progress`) on top of FreeBSD vt(4) and Linux DRM fbdev:
- the console moves when fbdev registers;
- it's released on the first DRM master;
- WindowServer polls `/dev/dri`;
- there's no IOFramebuffer or IODisplay.

E93 builds the XNU shape itself.

**The maintainer's direction:** XNU's shape, not FreeBSD's (vt(4), efifb hand-offs, kextd load ordering) and not Linux's (fbdev, DRM connector re-probing, timed waits).

**Rules:** no polling, no timed waits, no service ordering, no one-shot LaunchDaemons.

Three read-only audits sit behind this plan:
1. [XNU console and platform expert](E93-Audit-1-XNU-Console): `PE_Video`, `initialize_screen`, the console ops and how NextBSD compares.
2. [IOGraphics](E93-Audit-2-IOGraphics): how IOFramebuffer adopts the boot mode and hands the console over, connect-change coalescing, IODisplay and the EDID, and what NextBSD's kernel IOKit can host.
3. [Tickets, E19 and contributed PRs](E93-Audit-3-Tickets-and-Contributions): a verdict per ticket, what carries over, the gaps, and the regroom.

## How XNU does it (xnu-12377, IOGraphics-600)

1. **The mode is chosen once, before the kernel.** The Mac firmware lights the display from its EDID. boot.efi draws the logo in that mode (1x or 2x) and hands the kernel a `PE_Video` record. Nothing changes the mode until WindowServer.
2. **The kernel console draws on the boot framebuffer.** It only adds the spinner, never clears the screen, and shows text only in verbose or single-user boot. There are no virtual terminals.
3. **Each GPU driver is an IOFramebuffer.** `start` publishes it without touching the hardware. The driver reports the mode the firmware left through `getCurrentDisplayMode`. If that matches the console, `initFB` repaints the boot graphics into the driver's buffer, and `findConsole` moves the console with the platform console ops. Nothing visible changes.
4. **The console hand-off follows WindowServer.** WindowServer's open (`newUserClient(kIOFBServerConnectType)`) releases the console with `kPEReleaseScreen`. Close, or WindowServer dying, gives it back with `kPEAcquireScreen`.
5. **Connect changes are counted and acknowledged, not timed.** The hotplug interrupt only increments `fConnectChange`. One `kIOMessageServiceIsSuspended` goes out at a time, WindowServer rebuilds its displays and acknowledges, and flaps that arrive in between collapse into one follow-up.
6. **IODisplay reads the EDID once per connect** (`getDDCBlock`, retrying inside the read) and publishes `IODisplayEDID`. Nothing re-reads it on a timer.
7. **WindowServer finds framebuffers by IOKit matching notification.** It doesn't care when the driver loaded.

**Not copied:** IOGraphics' own timed waits (a 15 s quiet wait, a 120 s display-wrangler wait, per-platform connect-interrupt delays, the DisplayPort timer). Apple's spinner, logo and panic artwork never come into NextBSD.

## Decisions

| # | Decision | Chosen |
|---|---|---|
| 1 | Boot mode | **Set it once, before the kernel, in our own loader.efi.** loader.efi already plays boot.efi's part (graphics or text, splash, boot-video record). It gains EDID-based mode selection, and the stock auto-resize stops. OpenCore's BSD-licensed console code is reference material; we don't adopt OpenCore itself. boot.efi has never been published and Clover is superseded. **On the Pi** the GPU firmware sets the mode before U-Boot, and U-Boot passes loader.efi only that framebuffer, so the Pi gets a config.txt baseline instead. |
| 2 | Console layer | **Staged.** (1) Wire the console through IOFramebuffer, with vt(4) only notified and VT switching locked. (2) vt(4) becomes a text renderer behind an XNU `gc_ops` table. (3) A single `/dev/console` tty and no VTs, once nothing needs `/dev/ttyvN`. We keep NextBSD's own `video_console.c`, which already follows XNU's state machine, rather than porting Apple's file: XNU's minimal VT100 renderer is its weakest part. |
| 3 | IOKit graphics family | **A minimal C family in nextbsd-kernel** (`dev/iokit/iokit_graphics.c`) with Apple's class names, registry keys, message codes and open/close semantics, so it stays **swappable**. If NextBSD ever builds a kernel C++ IOKit (a separate decision; see "Later"), IOGraphics can replace it without changing WindowServer or the driver hooks. Porting IOGraphics' C++ now would first need OSObject, IOService, workloops, IOMemoryDescriptor and IOUserClient in the kernel. |
| 4 | GPU drivers | **One generic drm-kmod → IOFramebuffer bridge in drm.ko,** plus a small `adopt_boot_mode()` hook per driver. Order: i915, then vc4 (Pi 4/5), then amdgpu, with NVIDIA best effort. VMs (virtio-gpu, bochs, vmwgfx) come through the bridge. |
| 5 | XNU semantics | **Align where NextBSD drifted:** BaseAddressChange keeps the geometry; Release keeps every pixel; a released spinner doesn't restart; the boot image is redrawn whenever an adopted mode matches, with no "same base, skip" shortcut. |
| 6 | Contributed PRs | **Held until E93 is done.** None of @probonopd's PRs (userland#787, graphics#144, #146, #149) are reviewed, closed or split while the epic is under way. Their hardware findings feed the driver tickets now (see "Contributed work"). Once E93 lands, each PR is reviewed against the result to see which behaviour fixes are still needed. graphics#145 (display-wake hang) is tracked separately as nextbsd#1061. |
| 7 | Epic scope | **Display work only.** apps-windowserver#104 goes back to E56 (input). apps-loginwindow#13 goes back to E12 (the legacy X path; the panic belongs to the NVIDIA kext ticket nextbsd-kernel-extensions-nvidia#12). graphics#133 is split: the splash size change goes into the loader boot-mode ticket, and the VM firmware blank is punted to E12. |

## Architecture

```
firmware ──► loader.efi ──► kernel console ──► IOFramebuffer ──► IODisplay ──► WindowServer
 (Pi: GPU     picks the      grey + spinner     driver adopts      EDID once      finds it by
  firmware    mode once,     on PE_Video;       the mode, moves    per connect,   notification;
  + config)   splash,        text only for      the console with   published;     open = release,
              boot-video     -v / -s;           PE ops; published  hotplug only   close = give
              record         no VTs             in the registry    counts         back
```

- **Kernel (nextbsd-kernel):**
  - `iokit_graphics.c`: IOFramebuffer and IODisplay entries in the registry.
  - A C ops table that drivers register: current mode, pixel info, aperture, modes, connection status, EDID, set mode, power.
  - The connect counter with acknowledgements.
  - An exclusive server open, where the holder's death counts as a close.
  - The boot framebuffer entry, built from `PE_Video`, so a console framebuffer always exists before any GPU driver loads.
- **drm-kmod (nextbsd-kernel-extensions-graphics):**
  - The bridge registers one IOFramebuffer per active CRTC, once the driver has adopted the boot mode or made its first commit.
  - The hotplug hook only bumps the counter.
  - fbdev emulation, `drm_kms_helper_poll` and client hotplug re-probing are off in graphics mode.
  - It talks to the kernel only through the existing by-name event handlers, so GPL kexts never link APSL-shaped code.
- **WindowServer (apps-windowserver):**
  - A matching notification on IOFramebuffer replaces `drm_wait()` and the 2 s `drm_housekeeping` poll.
  - Interest notifications carry connect changes, and modes are read from the published EDID.
  - Opening and closing the framebuffer replaces `vt_open` / `KD_GRAPHICS` / `KD_TEXT`.

## What carries over from E19

| Keep | Replace |
|---|---|
| `pexpert.h`, `video_console.c` (state machine, spinner, pixel-identical repaint) | Patch 0098: vt reports to the PE |
| The loader → kernel boot-video record and the loader splash | drm-kmod 0009–0011: console moves at fbdev registration, release on the first DRM master, efifb freeze |
| The by-name event-handler contract | Release and text triggers by tty ioctl (`KD_GRAPHICS`, `TIOCSCTTY`, `KD_TEXT`) |
| bochs `NOCLEARMEM`; the virtio-gpu handoff (kernel#439, graphics#129) | graphics#114's "defer the vc4 bind to the first card0 open", replaced by adoption at enable |
| The kernel IORegistry, matching notifications, `iokit_drm.c` | WindowServer `drm_wait()` (#107) and `drm_housekeeping`; LoginWindow's Mach-service probe loop |

## Phases and tickets

Every ticket lands with CI as-is. Hardware checks are noted per ticket and done by the maintainer (see "How it's tested").

**Phase 1: one boot mode (first deliverable)**
- **[#1062](https://github.com/nextbsd/nextbsd/issues/1062) Loader sets the boot mode (UEFI).**
  - loader.efi reads the EDID and sets the GOP mode once.
  - It draws the splash in that mode and records it in the boot-video record.
  - Nothing auto-resizes after it.
  - This takes in the splash size change from graphics#133.
  - Check: no size change on a VM, the T460s and the ROG.
- **[#1063](https://github.com/nextbsd/nextbsd/issues/1063) Pi firmware boot-mode baseline.**
  - config.txt `framebuffer_depth=32` and `framebuffer_ignore_alpha=1`, plus a policy for the firmware's mode choice.
  - The loader and kernel inherit that mode.
  - Check: neutral grey from the first frame on the Pi 500+.

**Phase 2: foundations**
- **[#1064](https://github.com/nextbsd/nextbsd/issues/1064) Binary registry properties.** Needed to publish `IODisplayEDID`.
- **[#1065](https://github.com/nextbsd/nextbsd/issues/1065) video_console matches XNU semantics** (decision 5).
- **[#1066](https://github.com/nextbsd/nextbsd/issues/1066) IOFramebuffer family and boot framebuffer entry** (`iokit_graphics.c`). Check: `ioreg -c IOFramebuffer` shows the boot framebuffer on every machine.

**Phase 3: console wiring and the bridge**
- **[#1067](https://github.com/nextbsd/nextbsd/issues/1067) Console stage 1.** Framebuffer drivers call the PE ops directly. vt(4) is only notified, has one window, and switching is locked.
- **[graphics#131](https://github.com/nextbsd/nextbsd-kernel-extensions-graphics/issues/131) drm-kmod → IOFramebuffer bridge** (rewritten).
  - It registers on adoption and redraws the boot image on a mode match.
  - fbdev, connector polling and hotplug re-probing are off.
  - 0009–0011 are retired.

**Phase 4: drivers adopt the boot mode**
- **[#1068](https://github.com/nextbsd/nextbsd/issues/1068) i915:** carries #149's 0013 (adopt the firmware's infoframes and PLL state) and keeps the firmware's HDMI link settings (graphics#150). Check: fastset logs on the T460s.
- **[#1069](https://github.com/nextbsd/nextbsd/issues/1069) vc4, Pi 4/5:** carries #146's hardware work, adopts at enable, and no longer marks the firmware mode as preferred. Check: no HDMI resync on the Pi 500+.
- **[#1070](https://github.com/nextbsd/nextbsd/issues/1070) amdgpu** (replaces part of graphics#134): seamless on DCN ≥ 3.0, and elsewhere a modeset with the boot image pre-drawn.
- **[#1071](https://github.com/nextbsd/nextbsd/issues/1071) NVIDIA** (replaces part of graphics#134):
  - the boot framebuffer keeps the console until WindowServer opens the NVIDIA framebuffer;
  - the NVKMS modeset at that open is the one documented blank;
  - it needs the check that efifb survives the GSP init.
- **[#1072](https://github.com/nextbsd/nextbsd/issues/1072) VM framebuffers** (virtio-gpu, bochs, vmwgfx): adopt at start through the bridge.

**Phase 5: displays and WindowServer**
- **[#1058](https://github.com/nextbsd/nextbsd/issues/1058) IODisplay: EDID once per connect** (broadened; also covers moving a display between the Pi 500's HDMI ports, #887):
  - generic, one per connector;
  - hotplug only counts;
  - no `hw.dri.poll`;
  - vc4 first, then i915 and amdgpu.

  Check: the MS2131 capture dongle at 1920x1080 on every boot of the Pi 500+ (#1057).
- **[#1059](https://github.com/nextbsd/nextbsd/issues/1059) WindowServer finds framebuffers by notification:**
  - `drm_wait()` and `drm_housekeeping` are removed;
  - it reads the published EDID instead of probing connectors.
- **[#1073](https://github.com/nextbsd/nextbsd/issues/1073) WindowServer releases and reacquires the console through the framebuffer.** Exiting gives back the same pixels, and power-off shows no stale splash (graphics#148).
- **[#1074](https://github.com/nextbsd/nextbsd/issues/1074) Boot-mode display policy.** WindowServer/Displays keeps the adopted mode or makes one switch at start.
- **[#1075](https://github.com/nextbsd/nextbsd/issues/1075) LoginWindow waits on the Mach service.** The probe-and-backoff loop is dropped, and it relies on launchd holding the name.

**Phase 6: no VTs**
- **[#1076](https://github.com/nextbsd/nextbsd/issues/1076) Console stages 2–3.** vt(4) becomes a text renderer behind `gc_ops`, then a single `/dev/console` tty once XLibre and WindowServer no longer need `/dev/ttyvN`.

## How it's tested

- **Development and proof of concept on UTM VMs** on the maintainer's Mac: arm64 natively (HVF) and amd64 under emulation. Every phase is made to work there first: the loader mode, the IOFramebuffer family, the bridge on virtio-gpu, IODisplay, and WindowServer's notification, release and give-back.
- **Real hardware once the VMs pass:** the ROG (NVIDIA) and the Pi 500+ (vc4, the MS2131 capture dongle). The maintainer boots each from a USB stick (ROG) or an SD card (Pi), so the installed systems aren't touched. Intel checks use the T460s when it's available.
- **Evidence:** an HDMI capture (OBS) lined up with kernel timestamps (`kern.msgbuf_show_timestamp=2`), as in @probonopd's measurements.
- **CI** keeps booting `-v`, so it passes as-is.

## Contributed work

@probonopd's PRs, measured with an HDMI capture against kernel timestamps, gave this plan most of its per-driver detail. The PRs themselves are held until E93 is done (decision 6); what follows is what the tickets take from them now.
- **graphics#146 (vc4):** carried into the vc4 adoption ticket:
  - the firmware-mode match (timings, TMDS rate, polarity);
  - the Pi 5's two-pixels-per-clock encoding;
  - skipping `NOTIFY_DISPLAY_DONE`;
  - keeping the HVS channel and COB layout;
  - the vertical-start interrupt storm;
  - the HDMI1 reset;
  - keeping the firmware's infoframes;
  - aspect-ratio-only differences not counting as a new mode.

  Marking the firmware mode as preferred is display policy and moves to the boot-mode policy ticket.
- **graphics#149 (i915):** 0013 carries into i915 adoption. 0014's finding (the "same base, skip the repaint" shortcut fails on Gemini Lake) becomes decision 5. 0015's 5 s wait is replaced by releasing on WindowServer's open.
- **graphics#144 (32 bpp console):** the console format comes from the boot mode (Phase 1).
- **userland#787 (kextd loads display kexts first):** with the console repointed, load order doesn't matter. Its finding that the kernel hands kextd one load request at a time, so one slow kext holds up the rest, is worth a ticket outside E93.

## Later, outside E93

- **A kernel C++ IOKit** (libkern OSObject/OSMetaClass, IOService, workloops, IOUserClient): research spike [#1077](https://github.com/nextbsd/nextbsd/issues/1077) in E12. It would let IOGraphics replace the C family.
- **kextd serialising load requests behind slow kexts** (from #787): [#1078](https://github.com/nextbsd/nextbsd/issues/1078) in E12.
- **The virtio-gpu firmware blank** at ExitBootServices: [graphics#133](https://github.com/nextbsd/nextbsd-kernel-extensions-graphics/issues/133), regroomed and moved to E12. VM only.

## Not verified

- Whether IOGraphics-600, the last published version, still matches current macOS.
- Whether XLibre runs with no vt(4) device. Phase 6 depends on this.
- On real hardware: amdgpu seamless boot, vc4 reading back the firmware's state on every Pi, and whether NVIDIA can adopt the EFI mode.
- Whether the VM splash size change still happens after #735, and which step causes it.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
