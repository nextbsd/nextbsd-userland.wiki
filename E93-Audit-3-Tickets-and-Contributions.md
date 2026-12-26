# E93 audit 3: tickets, E19 and contributed PRs

Epic: [nextbsd/nextbsd#1060](https://github.com/nextbsd/nextbsd/issues/1060). Plan: [E93 Flicker-free boot, the XNU way](E93-Flicker-Free-Boot-Plan). Read-only audit, 2026-12-25.


Read-only review, 2026-12-25. Sources: nextbsd/nextbsd#1060 body; the E93 sub-issues; E19 (#542), its merged PRs and wiki (E19-Graphical-Boot-Plan, E19-Audit-2, E19-Audit-3); probono's PRs and their diffs; apps-windowserver `server/drm.c`, `server/main.c`, `server/vt.c`; apps-loginwindow `Source/main.m`; nextbsd-kernel `src-overlay/sys/dev/iokit/`.

## Bottom line

- **E19 (27.0) is mixed in shape.** It uses XNU's names and ops: `PE_Video`, `PE_initialize_console` ops 1–9 with xnu values, the `vc_progress` spinner, and `kPEReleaseScreen`. But they sit on FreeBSD vt(4) as the backend and on Linux DRM fbdev emulation as the place where the console moves. The console moves when `__register_framebuffer` → `vt_replace_backend` runs, not when an IOFramebuffer starts. It is released on the first DRM master, not when WindowServer opens a framebuffer. There is no IOFramebuffer or IODisplay object: the `drmn` newbus node is the registry entry. K6 ("IOFramebuffer registry entry") was optional and never filed.
- **Parts of E19 carry over unchanged.** These are the pexpert/`video_console.c` core (nesting Disable/Enable, forgetting an fb on Disable, counting flushes in flight), the by-name eventhandler contract (GPL kexts never link APSL code), and the hardware fixes (bochs `NOCLEARMEM`, the virtio-gpu running-device handoff).
- **No ticket exists yet for the core of E93:** a console without vt, an IOFramebuffer base, the drm-kmod→IOFramebuffer bridge, the per-driver adoption tickets, WindowServer releasing and reacquiring the console, and the loader→kernel single-mode handoff. Today #131 and #134 describe the work as vt/fbdev patches.
- **probono's PRs:** the hardware knowledge in #146 (vc4) and #149 patch 0013 (i915) is exactly what IOFramebuffer adoption needs. #787 and #149 patch 0015 break the rules (service ordering, a timed wait). #144 fixes a real symptom in the wrong layer. #145 is a standalone fix.

---

## 1. What shipped in 27.0 (E19), by merged code

| Item (closing PR) | What it really does | Shape | Verdict for E93 |
|---|---|---|---|
| nextbsd-kernel#409 (PR #415, patches 0098/0099 + `video_console.c`) | `vt_replace_backend` brackets the backend switch with Disable → `vd_init` without blank → `kPEBaseAddressChange` + `kPERefreshBootGraphics` → postswitch → Enable. Base `virtio_gpu` pre-fills its shadow buffer and registers a polled `PE_set_console_flush`. `video_console.c`: Disable/Enable nest; Disable with an fb makes the spinner drop it and wait out in-flight flushes. | **Mixed.** XNU ops inside a vt(4) hook. | **KEEP** the `video_console.c` half: it is the PE console core that IOFramebuffer's console move calls. **REPLACE** 0098 once the console no longer runs through vt (gap G1). 0099 stays for VMs until VirtIOGraphics adopts at start. |
| graphics#110 (PR #117, drm-kmod patch 0009) | `__register_framebuffer` reads `hw.iokit.console.state`. In graphics mode it sends Disable, `vt_drmfb_attach` with inherit (no blank), then BaseAddressChange + Enable. `drm_set_master`/`drm_drop_master` → `pe_drm_master`, and the first master becomes `kPEReleaseScreen`. | **Mixed.** The by-name eventhandler contract is ours and fine. The hook sites (fbdev registration, the DRM master) are Linux/FreeBSD shape. | **KEEP** the contract. **REWRITE** the call sites: the console move fires when the driver's IOFramebuffer has adopted the scanout, and the release fires when WindowServer opens the IOFramebuffer, not on any DRM master. |
| graphics#111 (PR #118, patch 0010) | Repaints the splash into a new fbdev buffer (`kPERefreshBootGraphics`). It skips the repaint when base and stride equal the boot fb (i915 reuse). Synchronous `fb_dirty` for shadow helpers. | **Mixed.** Repainting the boot image into new VRAM is XNU (`IOFramebufferBootInitFB`); doing it at fbdev registration is not. | **FOLD** into the drm→IOFramebuffer bridge. Note probono's #149/0014 finding: on Gemini Lake the "same base, skip" assumption left an empty buffer on screen. XNU's `initFB` repaints whenever the mode matches, so drop the skip. |
| graphics#112 (PR #119, patch 0011) | Turns drm-kmod's `vt_freeze_main_vd` (`FB_FLAG_NOWRITE`) into a Disable/Enable pair; no freeze when i915 reuses the BIOS fb; amdgpu keeps a 1–3 s pause. | **FreeBSD** vt freeze with XNU op names. | **SUPERSEDED** once vt is gone. The amdgpu pause becomes the amdgpu IOFramebuffer's own Disable/Enable bracket around a BAR resize. |
| graphics#113 (PR #115) bochs | Reads back the DISPI mode, skips the disable when it matches, always sets `NOCLEARMEM`. | Hardware fix; fits any shape. | **KEEP.** The bochs IOFramebuffer needs it. |
| graphics#114 (PR #116) VideoCore6KMS | Moves `NOTIFY_DISPLAY_DONE`, HVS init, the HDMI reset and resume, disable-at-boot and fbdev to `vc5_open()` on the first open of card0. Justified by "vc4 can't adopt the firmware mode". | **Linux-ish workaround.** Any DRM client open, the fbdev client included, triggers it. | **FOLD/REWRITE** into the vc4 adoption ticket. #146 shows vc4 *can* adopt the firmware's mode, so "defer the takeover" becomes "adopt at enable". Splitting publish from enable matches IOGraphics (`start` publishes, `open` → `enableController`), but the trigger must be the IOFramebuffer open, not a card0 open. |
| apps-windowserver#106 (PR #107) | `drm_wait()`: probe `/dev/dri/card0..15` every 200 ms for up to 30 s, before `vt_open`. | **Polling + timed wait.** | **SUPERSEDED** by #1059. Keep it until #1059 lands. |
| Also: nextbsd-kernel#439 + graphics#129 (virtio handoff) | Base `vtgpu` hands the running device, virtqueues and features to VirtIOGraphics without a reset. | Adopt-the-running-device: XNU-compatible. | **KEEP.** It is the virtio adoption mechanism. |

Wiki: the E19 plan itself says "vt(4) stays the text backend" and "FreeBSD's vt(4), gfx_fb and panic code stay only as plumbing underneath". Audit 3's F10 already sketched the XNU mapping: the ADOPT/HANDOVER/DEFER-BIND driver policies, `IOFBBootFramebufferAdopted` properties on the `drmn` entry, and deferred fbdev (T4/D7, dropped). E93 is where that mapping gets built.

---

## 2. E93 sub-issues

### graphics#131: DRM attach without a flash (E19 tracking)
- **What:** the E19 tracking ticket. It lists the shipped vt/fbdev patches. What is left is the T460s `drm.debug=0x4` fastset check and "follow-ups for other drivers".
- **Shape:** written in vt/fbdev terms ("repoint the console instead of clearing" through `vt_drmfb`).
- **Status:** open, everything listed has merged; moved 27.0 → 28.0 (E50) → E93.
- **Verdict: REWRITE (or close and replace).** Make it the **drm-kmod → IOFramebuffer bridge** ticket (P4 below), or close it as "E19 tracking done" and point to the new tickets. The T460s fastset check folds into the i915 adoption ticket. #149 already shows fastset failing on Gemini Lake (infoframes, PLL fraction), so the claim "i915 already adopts" does not hold everywhere.

### graphics#133: virtio-gpu blank between the loader and the kernel
- **What:** UEFI's VirtioGpuDxe resets the GPU at ExitBootServices, leaving about 0.4 s blank on arm64 (3 s on TCG amd64). Also the splash changes size between the loader and the kernel (moved in from #735).
- **Shape:** the proposed fix, re-lighting virtio-gpu from an early SYSINIT before newbus, has no XNU counterpart and only matters on VMs.
- **Status:** open, low priority.
- **Verdict: REWRITE / split.**
  - (a) The **size change** is a real XNU-shape gap: the booter picks one mode, the kernel's `PE_Video` inherits it, and nothing changes it until WindowServer. It goes into the loader→kernel handoff ticket (P2).
  - (b) The **firmware reset blank** stays as a low-priority VM-only item, or is punted. It cannot be fixed without fighting the firmware, and real hardware keeps the GOP framebuffer.

### graphics#134: flash-free takeover for NVIDIA and AMD
- **What:** "apply the #131 console contract" to the NVIDIA and amdgpu boot paths.
- **Shape:** vt/fbdev contract (FreeBSD/Linux).
- **Verdict: REWRITE** as two adoption tickets:
  - **amdgpu IOFramebuffer:** seamless adopt on DCN ≥ 3.0 APUs. Other parts get a modeset with the boot image pre-drawn before the first scanout. A BAR resize gets a Disable/Enable bracket.
  - **NVIDIA IOFramebuffer:** nvidia-drm fbdev stays off. The boot framebuffer keeps the console until WindowServer opens the NVIDIA framebuffer, which is the XNU behaviour. The NVKMS modeset at that open is the one documented blank. The T9 check (efifb survives the GSP init) remains a prerequisite.

### nextbsd#1058: EDID once per connect, published by IOKit
- **What:** the HPD interrupt only counts the change; flaps are coalesced; one EDID read per connect with retries inside; cache for detect and get_modes; publish on the display's IOKit object; no 10 s `hw.dri.poll`.
- **Shape:** **XNU** (IODisplay `getDDCBlock` / `IODisplayEDID`, `connectChangeInterrupt` + `fConnectChange`).
- **Verdict: KEEP, broaden slightly.**
  - It is written around vc4. Scope it as a generic **IODisplay** (one per connector, a child of the IOFramebuffer, carrying `IODisplayEDID` and connect state), with vc4 as the first driver and i915/amdgpu following through the same drm-kmod hook. The iokit_drm.c interest-notification bridge already exists.
  - Add: WindowServer's `hotplug()` calls `drmModeGetConnector` (a full probe, so DDC traffic) on every event. It must read the published EDID instead, which is #1059's side.
  - Treat the ~100 ms HPD debounce as coalescing inside the work loop per the HDMI spec, not as a timer-driven wait.

### nextbsd#1059: WindowServer finds displays by IOKit notification
- **What:** replace `drm_wait()` with an IOKit matching notification, re-read modes from the published EDID on connect messages, no polling, no ordering.
- **Shape:** **XNU.**
- **Verdict: KEEP, extend.**
  - Also remove the 2 s `drm_housekeeping()` connector poll (`main.c:343`, `drm.c:475`). It exists "in case an event was missed".
  - Match on the IOFramebuffer class once it exists. In the meantime the `drmn` registry entry is already published and already receives `kIOMessageServicePropertyChange` from iokit_drm.c.
  - The line "keep the console hand-off as it is" is wrong for E93: the hand-off becomes opening and closing the framebuffer (gap G7), so take it out.
  - Depends on #1058 and the IOFramebuffer base.

### apps-windowserver#104: slow start, false start + slow touchscreen
- **What:** part 1 (exit/respawn before i915 attached) was fixed by #107, the polling `drm_wait`. Part 2 (`libinput_udev_assign_seat` opening every input device serially, with the iichid touchscreen taking 45 s) moved to E56.
- **Shape:** its "Expected" text proposes a devd/udev event or a bounded retry, which is not XNU shape.
- **Verdict: STANDALONE (E56); remove from E93.** Part 1 is covered by #1059. Part 2 is input (HID / IOKit matching for input), not display.

### apps-loginwindow#13: GPF starting X on NVIDIA, LoginWindow.sh races kextd
- **What:** the Gershwin `LoginWindow.sh` + Xorg path. The panic was traced to nvidia-drm ⇄ LinuxKPI (`vmf_insert_pfn` on a BAR1 PFN; nextbsd-kernel-extensions-nvidia#12 and nextbsd#391). The workaround in gershwin-system adds a `card0` poll plus `sleep 2` on NVIDIA. The ticket also mixes in the X input-hotplug gap (no devd, so no libudev-devd).
- **Shape:** shell polling + timed sleep, on the X/DRM path.
- **Verdict: STANDALONE; remove from E93.**
  - The X-starts-DRM-itself path is legacy now that WindowServer is primary (E36) and XLibre runs rootless on it (E37).
  - The panic belongs to the NVIDIA kext ticket. The input side belongs with the IOKit-backed libudev / E56.
  - The one idea that matters for E93, "clients wait on driver-published IOFramebuffer, not `/dev`", is already #1059.

---

## 3. probono's contributions

### nextbsd-userland#787: kextd loads display kexts first
- **What:** after pushing personalities, kextd looks up and loads the driver for each `vgapci` before serving queued requests. On a Wyse 5070 this moves the i915 attach from 5.64 s to 4.26 s.
- **Shape:** **service ordering** (FreeBSD-style priority hack). It breaks the epic's rule.
- **Adds value:** the measurement method (HDMI capture lined up with `kern.msgbuf_show_timestamp=2`), and the finding that **the kernel sends kextd one load request at a time, in device-tree order**, so one slow load (iwlwifi firmware) holds up every later one. That serialisation is a kextd/kernel catalogue issue worth its own non-E93 look: Darwin's kextd does not let one slow kext block unrelated matches.
- **Superseded:** the ordering itself. In the XNU shape the screen never depends on when the GPU kext loads.
- **Recommendation: close** in favour of E93. Optionally file "kextd serialises load requests behind slow kexts" as a standalone ticket, credited to his measurements.

### graphics#146: vc4 adopts the firmware mode (Pi 4 / Pi 5)
- **Shape:** mostly hardware/driver internals that a vc4 IOFramebuffer needs anyway. A few policy and trigger pieces are Linux shape.
- **Adds value (carry over almost verbatim):**
  - Reading the firmware's state before any reset: which output, pixelvalve timings, TMDS rate from the PHY, sync polarity. Skip the HDMI reset, mux, clock, PHY and timing setup when they match. This is IOFramebuffer adopting the current mode.
  - Pi 5 / BCM2712: the firmware runs the pixelvalves at 2 pixels per clock with halved horizontal timings, and the match accepts that encoding.
  - Do not send `NOTIFY_DISPLAY_DONE` for an adopted output: the firmware tears HDMI down even though it answers -5.
  - Keep the firmware's HVS channel and COB layout and switch only the display list. Moving the COB under a running channel stalled flips.
  - **Clear the firmware's unacknowledged vertical-start interrupt enables.** This was an ~800k/s interrupt storm, and it could merge as a standalone fix now.
  - Hold back HDMI1's block reset until HDMI1 is first enabled. It knocked HDMI0 out for two frames on the Pi 4.
  - Keep the firmware's infoframes, matching the colourspace path.
  - An aspect-ratio-only difference on an active output is not a new mode, so no modeset.
  - `framebuffer_depth=32` / `framebuffer_ignore_alpha=1` under `[pi5]` in config.txt, for a neutral grey.
- **Superseded / changes:**
  - Marking the firmware's running mode as EDID-"preferred" in the connector's mode list. In the XNU shape the driver reports its *current* mode, and the choice of mode is display policy above the driver (WindowServer / Displays), not something vc4 decides.
  - It still runs from #116's `vc4_display_start()` on the first open of card0. That trigger becomes the IOFramebuffer enable.
  - `compat.linuxkpi.vc4_kms.fastboot` (a Linux `module_param`) can stay as a debug knob but is not the design.
- **Recommendation:** the most valuable PR of the set. **Keep open for rework**, or close with an explicit carry-over list: the vc4 adoption ticket starts from its commits. The interrupt-storm and HDMI1-reset commits could be split out and merged now on their own merits.

### graphics#149: Intel splash to desktop without blanking (0013/0014/0015)
- **0013, i915 adopts the GOP's AVI infoframe and `dpll_hw_state`** for an inherited HDMI pipe at an equal port clock, so the takeover stays a fastset. **Adds value.** This is the i915 IOFramebuffer's adopt-current-mode work, and it shows the T460s check alone is not enough. Carry over.
- **0014, always repaint the splash at takeover.** **The code is superseded** because it lives at the fbdev site. **The finding stands:** shipped patch 0010's "same base, skip repaint" was wrong on Gemini Lake. In XNU terms, IOFramebuffer redraws the boot image on adoption whenever the mode matches. Fold the finding into the bridge ticket.
- **0015, the first DRM master waits up to 5 s for fbdev before releasing the splash.** **Superseded and breaks the rules** (timed wait, `taskqueue_enqueue_timeout(... 5*hz)`). The root cause, Xorg taking master before the driver finished and the release firing early, disappears by construction once the release is WindowServer's open of an IOFramebuffer that is published only after adoption.
- Also depends on LoginWindow passing `-background none` to Xorg, which is the X path, not E93.
- **Recommendation: close**, with 0013 named as carried into the i915 adoption ticket. Or keep it open only if the maintainer wants 0013 split into its own PR now.

### graphics#144: 32 bpp console after the Pi 4/5 takeover
- **What:** vc5+ fbdev console in XRGB8888 instead of RGB565. It fixes the green-tinted grey and the modesetting driver's console copy failing on a depth mismatch.
- **Shape:** fbdev setup (Linux shape).
- **Adds value:** the diagnosis. Also the companion fact from #146: the Pi 5 firmware framebuffer is 16 bpp by default, so the grey is tinted until the takeover.
- **Superseded:** in the XNU shape the console's pixel format is the adopted scanout's format, and that format comes from the booter (config.txt `framebuffer_depth=32`).
- **Recommendation: close** in favour of the vc4 adoption + loader-handoff tickets.

### graphics#145: Pi hangs on display wake
- **What:** `rpi_fw_clocks` really gates the pixel and pixel BVB firmware clocks, and the pixelvalve is written before they are re-enabled. Fix: enable once and keep them on.
- **Verdict: STANDALONE.** Review and merge on its own merits; not E93. #146 recommends merging it first.

---

## 4. How WindowServer and LoginWindow wait today

- **WindowServer** (`main.c:307`): `drm_wait(srv, 30*1000)` polls `/dev/dri/cardN` every 200 ms (`drm.c:1354-1381`) before `vt_open`. After start it uses a udev monitor (libudev backed by IOKit) **plus** a 2 s `drm_housekeeping` connector poll. It takes the screen with `vt_open` (`KDSETMODE KD_GRAPHICS`, `VT_PROCESS`, `VT_LOCKSWITCH`); the kernel turns that into `kPEReleaseScreen`. On exit `KD_TEXT` sends `kPETextScreen`, a black text console, not a seamless give-back. Every one of these is a vt/polling mechanism that E93 replaces.
- **LoginWindow** (`main.m:73-92`): `wait_for_window_server()` probes the `org.nextbsd.windowserver` Mach service with backoff (0.25 s up to 2 s) for up to 60 s. WindowServer's plist already declares that service under `MachServices`, so launchd holds the name from boot and a plain lookup and send would queue until WindowServer checks in. The probe loop is unneeded polling (gap G8).

---

## 5. Gaps: tickets the XNU design needs that don't exist

- **G1. A kernel console without vt(4) in the graphics path.** `video_console` owns `PE_Video` and draws the grey, the spinner and the `-v`/`-s` text itself, with no virtual terminals. This needs a decision: keep vt(4) as a text-only renderer under the console for now, or go straight to a single console device (serial + framebuffer text) with getty on `console`. It affects getty's TIOCSCTTY trigger, WindowServer's VT code and the E35 panic hooks. This is the biggest item and needs the audit first.
- **G2. IOFramebuffer base in kernel IOKit.** A registry class per scanout with properties for current mode, depth/format, `IOFBBootFramebufferAdopted` and console owner. open/close semantics: the first WindowServer open sends `kPEReleaseScreen`, and the last close gives the console back. Plus a **boot framebuffer entry** (IOBootNDRV's role), built from `PE_Video`, so a console framebuffer always exists. This replaces the unfiled K6.
- **G3. drm-kmod → IOFramebuffer bridge.** drm.ko, through by-name eventhandlers, registers an IOFramebuffer when the driver has adopted (inherited state or initial commit) and moves the console (Disable → BaseAddressChange → RefreshBootGraphics → Enable). This takes over from the `vt_drmfb` / `__register_framebuffer` hooks (0009–0011). fbdev emulation goes off by default in graphics mode. The release moves from `pe_drm_master` to the IOFramebuffer open.
- **G4. Per-driver adoption tickets:** i915, amdgpu, NVIDIA, vc4, VirtIOGraphics (handoff exists; adopt at start), bochs (fix exists), vmwgfx (new since #130), radeon (documented blank + redraw).
- **G5. Loader → kernel single-mode handoff.** The booter picks the mode once, `boot_video` → `PE_Video` carries it, and the kernel never changes it before WindowServer. This covers the #133 size change and the Pi firmware's `framebuffer_depth=32`.
- **G6. IODisplay, generic** (#1058 broadened).
- **G7. WindowServer releases and reacquires the console through the framebuffer.** Open the IOFramebuffer instead of `vt_open`/`KD_GRAPHICS`/`VT_PROCESS`; on exit, close it and the console takes back the same pixels (no `kPETextScreen`).
- **G8. LoginWindow relies on launchd MachServices** instead of the probe-and-backoff loop.
- **G9. Display policy for the boot mode:** WindowServer/Displays decides whether to keep the adopted mode or switch to the EDID-preferred one, and does it in one modeset at WindowServer start (from #146).
- **G10. The audit and HTML review guide** the epic names as its first step: XNU console/pexpert, IOGraphics, what the C/newbus IORegistry can host, and how drm-kmod sits under an IOFramebuffer.

---

## 6. Proposed regroomed ticket list

| # | Title | Scope | Depends on |
|---|---|---|---|
| P0 | E93 audit + HTML review guide + wiki plan | XNU console/pexpert, IOGraphics (IOFramebuffer/IODisplay/IOBootNDRV), what NextBSD's IORegistry can host, drm-kmod under an IOFramebuffer; options for G1 | — |
| P1 | Kernel console without VTs | `video_console` owns `PE_Video`, draws grey/spinner/`-v` text; vt(4) out of the graphics path (or text-only, per P0); getty and panic triggers re-keyed | P0 |
| P2 | One boot mode from booter to WindowServer | Loader picks the mode once and `boot_video` → `PE_Video`; kernel never changes it; Pi config.txt `framebuffer_depth=32`; absorbs the #133 size change | P0 |
| P3 | IOFramebuffer base + boot framebuffer entry | Registry class, mode/format/adopted properties, open/close → Release/reacquire; boot-fb entry from `PE_Video`; `ioreg -c IOFramebuffer` | P0, P1 |
| P4 | drm-kmod → IOFramebuffer bridge (rewrite of graphics#131) | Register the IOFramebuffer on adoption; console move via PE ops; always redraw the boot image on a mode match (the #149/0014 finding); fbdev off in graphics mode; retire 0009–0011 call sites | P3 |
| P5 | i915 IOFramebuffer adopts the firmware mode | Carry #149/0013 (infoframes, DPLL); T460s + Gemini Lake fastset logs | P4 |
| P6 | amdgpu IOFramebuffer (from graphics#134) | Seamless on DCN ≥ 3.0; pre-drawn modeset elsewhere; BAR-resize Disable/Enable | P4 |
| P7 | NVIDIA IOFramebuffer (from graphics#134) | fbdev stays off; boot fb keeps the console until WindowServer opens; document the NVKMS blank; T9 GSP check | P4 |
| P8 | vc4 IOFramebuffer adopts the firmware mode (Pi 4/5) | Carry #146's hardware work; replace #116's first-open deferral with adoption at enable; drop "firmware mode = preferred"; #144's format comes from P2 | P4, P2 |
| P9 | VM framebuffers: VirtIOGraphics, bochs, vmwgfx | Adopt at start through P4 (handoff and NOCLEARMEM already merged); vmwgfx new | P4 |
| P10 | IODisplay: EDID once per connect, published (nextbsd#1058, broadened) | Generic IODisplay per connector; HPD counts and coalesces; no `hw.dri.poll`; vc4 first, then i915/amdgpu | P3 |
| P11 | WindowServer finds framebuffers by IOKit notification (nextbsd#1059, extended) | Matching notification on IOFramebuffer; connect messages + published EDID; remove `drm_wait()` **and** `drm_housekeeping` | P3, P10 |
| P12 | WindowServer releases/reacquires the console via the framebuffer | Open/close the IOFramebuffer instead of `vt_open`/`KD_GRAPHICS`; exit gives the console back with no visible change | P3, P1, P11 |
| P13 | Boot-mode display policy | WindowServer/Displays keeps the adopted mode or makes one switch at start | P11 |
| P14 | LoginWindow waits on the MachService, no probe loop | Drop `wait_for_window_server()` backoff; rely on launchd queueing | — |
| P15 *(optional, low)* | virtio-gpu firmware-reset blank (rest of graphics#133) | Early re-light, VM only; candidate to punt | P9 |

**Out of E93:**
- apps-windowserver#104 → E56 (input).
- apps-loginwindow#13 → the NVIDIA kext ticket / E37.
- graphics#145 → standalone merge.
- #787 → close; optional standalone "kextd serialises load requests behind slow kexts".
- graphics#133's firmware blank → P15 or punt.
