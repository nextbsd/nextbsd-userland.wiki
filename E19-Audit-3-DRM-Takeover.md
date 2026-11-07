# E19 audit 3/5: DRM/KMS driver takeover, driver by driver

> Audit for the [E19 graphical boot plan](E19-Graphical-Boot-Plan), 2026-11-07. Read-only research: nothing was changed, commented on or triggered. Where this audit disagrees with another, the plan page records which one wins.

The sources are read-only clones under `.../e19/3-drm/`:
- `drm-kmod-612`: `freebsd/drm-kmod` tag `drm_v6.12.85_3` @02692f5. This is the tag the build actually uses (`nextbsd-kernel-extensions-graphics/.github/workflows/build.yml:90,172`).
- `drm-kmod`: the nextbsd fork, master @f252a30 (Linux 6.13). Nothing in the build uses it.
- `nextbsd-kernel`, `nextbsd-kernel-extensions-graphics`, `nextbsd-kernel-extensions-nvidia`, `nextbsd-ports`.
- `freebsd-src`: releng/15.1, sparse checkout.

Path shorthands used below:
- `D612` = `drm-kmod-612/drivers/gpu/drm`
- `KEG` = `nextbsd-kernel-extensions-graphics/graphics`
- `KDRM` = `KEG/drivers/gpu/drm`

## Per-driver table

| Driver | Platform | Today | Best achievable | What to change | Effort |
|---|---|---|---|---|---|
| i915 gen9+ | amd64 | Spinner freezes at fbdev create. `vt_drmfb_init` paints the live BIOS framebuffer black. The commit is then probably a fastset (no blank). | **Zero-black** | Inherit instead of clear in the glue; console KPI; deferred fbdev. Verify fastset. | S–M |
| i915 gen7/7.5 | amd64 | Same as gen9+ | Zero-black, probably | Same; verify | S |
| amdgpu APU DCN≥3.0 | amd64 | Seamless boot is on automatically. efifb is frozen for the whole amdgpu init. The new fbdev buffer is shown black. | **Zero-black** (spinner pauses during init) | Pre-fill the buffer before the commit | M |
| amdgpu dGPU / DCN<3 APU | amd64 | Display hardware init turns the screen off, then full modeset and monitor resync | **Redraw immediately** | Pre-fill + repaint. Don't force seamless. | S |
| radeon | amd64 | Full modeset, no way to read back the firmware's display state | **Must blank**, then redraw | Pre-fill + repaint | S |
| NVIDIA 595 | amd64 | fbdev off, efifb untouched (verify). NVKMS modeset at display-server start. | Boot zero-black; display-server start **must blank** | None in the kext; verify | S |
| bochs | amd64 VM | `setmode` without `NOCLEARMEM` makes QEMU wipe VRAM, then the vt clear | **Zero-black / ≤1 host frame** | DEVIATION in `bochs.c` + pre-fill | S |
| virtio-gpu | amd64/arm64 VM | Device reset (twice on arm64: base `vtgpu`, then the kext) and a new shmem buffer | **Must blank**: 1–3 host frames, repaint in the first | Pre-fill + synchronous first flush; base `vtgpu` too | M |
| vboxvideo | amd64 VM | HGSMI re-specifies the screen to the host | **Redraw immediately** | Pre-fill (VMSVGA has no driver, so it stays on efifb) | S |
| vc4 / VideoCore6KMS | Pi 5 (Pi 4 personality also present) | Autoloads; bind turns HDMI off and on (1–3 s resync) | **Base ISO zero-black by delaying the bind**; if bound it must blank | Delay the display bind | M |

## Findings

**F1. Aperture removal is a no-op; the "rip-out" is really a freeze.**
- NextBSD compiles the stock linuxkpi aperture code into the kernel (`nextbsd-kernel/src-overlay/conf/files.linuxkpi_video`, `ci/prepare-src.sh:246-250`).
- `aperture_remove_conflicting_pci_devices()` (`freebsd-src/sys/compat/linuxkpi/common/src/linux_aperture.c:353-381`) only walks a list. Only `devm_aperture_acquire_for_platform_device()` (`:239`) adds to that list, and nothing in freebsd-src, drm-kmod 6.12 or KEG calls it. `sysfb_disable` is `#ifdef __linux__` (`:296`, `:360`), and the legacy VGA removal returns 0 (`:331-336`).
- So these calls remove nothing: i915 (`D612/i915/i915_driver.c:488`), amdgpu (`amdgpu_device.c:4327`), radeon (`radeon_drv.c:310`), bochs (`KDRM/tiny/bochs.c:710`), vc4 (`KDRM/vc4/vc4_drv.c:441`).
- The real FreeBSD mechanism is `vt_freeze_main_vd()` (`D612/linux_fb.c:60-87`). It sets `FB_FLAG_NOWRITE` on efifb, and `vt_fb` then drops every draw (`freebsd-src/sys/dev/vt/hw/fb/vt_fb.c:194,245,295,358`). The spinner stops but the pixels stay.
- It is called from `register_fictitious_range()` (`D612/drm_os_freebsd.c:82-93`):
  - i915 at fbdev create (`intel_fbdev.c:277`)
  - amdgpu early in `amdgpu_device_init` (`amdgpu_device.c:4504`)
  - radeon (`radeon_fbdev.c:291`)

**F2. The black frame is a clear before the commit.**
- `linux_register_framebuffer` → `vt_drmfb_attach` → `vt_replace_backend` (`freebsd-src/sys/dev/vt/vt_core.c:3276-3367`).
- Order:
  1. `vd_init` = `vt_drmfb_init` runs "Clear the screen" with `vd_blank` (`D612/vt_drmfb.c:378-379`). This is unconditional.
  2. `vt_upgrade` redraws the text.
  3. `vd_postswitch` (`vt_drmfb.c:257-266`) queues `fb_set_par`, which is the first client commit.
  4. `vtterm_splash` runs if `VDF_SPLASH` is set (`vt_core.c:3352`).

**F3. i915 already takes over the firmware mode; only the glue blanks.**
- Steps in order, none of them `#ifdef`'d for FreeBSD:
  - `intel_modeset_setup_hw_state` (`intel_display_driver.c:473`) marks the running display `inherited` (`intel_modeset_setup.c:850`).
  - `intel_initial_plane_config` (`:477`).
  - `intel_initial_commit` (`:518`).
  - `intel_fbdev_setup` (`:561`).
- The BIOS framebuffer is pinned at the same graphics-memory (GGTT) offset (`PIN_OFFSET_FIXED`, `intel_plane_initial.c:234`), so efifb's mapping still points at the scanout.
- fbdev reuses the BIOS framebuffer (`intel_fbdev.c:334-471`) and skips its own memset (`:286`).
- `i915.fastboot` is gone in 6.12; fastset is unconditional. `intel_crtc_check_fastset` (`intel_display.c:5756-5781`) logs "fastset requirement not met, forcing full modeset" (`:5767`) when it can't. The first client commit clears `inherited` (`:6549`).
- What can still force a full modeset: a mismatch in pipe bpp, DP link, PSR, DSC or output format. Only a `drm.debug` boot on the T460s can tell.
- NextBSD needs no i915 patch unless that log shows a mismatch.
- Linux reaches the same result with fbcon deferred takeover plus Plymouth; vt(4) has no equivalent.

**F4. amdgpu.**
- `amdgpu_seamless=-1` (`amdgpu_drv.c:236,1075`). `amdgpu_device_seamless_boot_supported` (`amdgpu_device.c:1720-1742`) returns true only for APUs that don't keep stolen VGA memory and have DCE IP ≥ 3.0.0. Raven, Picasso, Renoir, Cezanne and all dGPUs are excluded.
- `drm_fbdev_ttm_setup` (`amdgpu_drv.c:2419-2421`) allocates a new buffer object, so it must be pre-filled before its first commit.
- Two hazards:
  - The early freeze (`:4504`) pauses the spinner for the whole init.
  - BAR0 resizing (ReBAR) can move efifb's physical address. The freeze must stay, and repainting the splash is safer than copying pixels.

**F5. radeon** has no way to read back the firmware's display state and does a full atombios modeset, so it must blank.

**F6. NVIDIA.**
- `nextbsd-kernel-extensions-nvidia/tools/nvidia-portpatch.sh:123-125` disables nvidia-drm fbdev.
- So nothing freezes or replaces efifb, which already matches Darwin's "don't touch the console until the WindowServer" behaviour.
- Still to verify: that RM/GSP init on Turing+ leaves the GOP surface scanning out.
- The NVKMS modeset at display-server start blanks. The best result is that the first buffer the display server commits is already grey.
- Turning fbdev on would only add a second handover. Keep it off.

**F7. VMs.**
- **bochs:** `bochs_hw_setmode` writes ENABLE=0, then ENABLE without `VBE_DISPI_NOCLEARMEM` (`KDRM/tiny/bochs.c:401-413`; constant at `:85`), and QEMU clears VRAM.
- **virtio-gpu:**
  - On arm64, base `vtgpu` attaches early with an `M_ZERO` buffer and sets its scanout (`freebsd-src/sys/dev/virtio/gpu/virtio_gpu.c:324-347`). The kext then detaches it and re-probes (`KEG/virtio_gpu_drm/virtio_gpu_drm_freebsd.c` takeover), which resets the device again and creates a new shmem fbdev buffer (`KDRM/virtio/virtgpu_drv.c:177`).
  - The virtio spec requires that reset, so zero-black is impossible. The minimum is set-scanout plus flush of a pre-filled buffer.
- **vboxvideo:** redraw immediately. VMSVGA (vmwgfx) is not shipped.

**F8. Pi.**
- The Pi 5 console is `bcm2835_fbd`, from patches 0027/0033/0034. The plan page saying "serial only" is out of date.
- The `VideoCore6KMS.iokitpersonalities` file matches `bcm2712d0-vc6`, `bcm2712-vc6` and `bcm2711-vc5`, so the kext autoloads (#65 closed).
- Its bind sends `NOTIFY_DISPLAY_DONE` (`vc4_drv.c:468`), runs `vc6_hvs_hw_init` (`vc4_hvs.c:1909`, called via `:2188`) and calls `vc4_crtc_disable_at_boot` (`vc4_crtc.c:554-605`, called from `vc4_drv.c:499-502`). Then fbdev_dma does a full modeset (`:512-560`).
- `enable_fbdev=0` alone doesn't help, because the other three steps still run.

**F9. Where changes belong.**
- drm-kmod glue: `KEG/drm-kmod-patches/` (build.yml:170-192: "Local fixes to drm-kmod itself… kept as patches"; 0001–0008 exist, and 0007 is the hotplug hook used by `iokit_drm.c`).
- Vendored drivers: in place, with DEVIATION comments.
- Kernel KPI and `vtgpu`: nextbsd-kernel.
- NVIDIA: `nvidia-portpatch.sh`.

**F10. Darwin mapping.**

| Darwin | NextBSD proposal |
|---|---|
| `PE_initialize_console` ops (`kPEDisableScreen`, `kPEBaseAddressChange`, `kPEEnableScreen`, `kPERefreshBootGraphics`) | A kernel console KPI called through an EventHandler by name. drm.ko keeps loading on any kernel, the same contract as `iokit_drm.c:11-19`. The kernel side is owned by the vt/spinner audit. |
| `kPEDisableScreen` | Today's freeze, raised only by drivers that disturb the boot framebuffer, and paired with an enable. |
| `kPEBaseAddressChange` | Replaces the clear in `vt_drmfb_init`. |
| IOFramebuffer adopting the firmware mode | i915 inherited state + fastset + BIOS-fb reuse; amdgpu seamless. |
| No modeset until the WindowServer | **Deferred fbdev.** The efifb console stays live, which is valid because of i915's fixed-offset pin. fbdev is registered lazily on the first DRM-master `lastclose`. NVIDIA already behaves this way. |
| IOService publish | The `drmn` device is already the IORegistry entry. Add `IOFBBootFramebufferAdopted` and current-mode properties. |

This gives three driver policies:
- **ADOPT:** i915, seamless amdgpu, NVIDIA
- **HANDOVER:** virtio, bochs, vbox, non-seamless amdgpu, radeon
- **DEFER-BIND:** vc4

**F11. Fallback simpledrm.** If it is always loaded (the plan's T1 trigger), it adds a second handover. It is not needed for E19. It fits only in the IOBootNDRV form: over the efifb memory, no new vt backend, loaded only when nothing else claims the display (T2/T3).

**F12. Xlibre handoff (for audit 4).**
- On i915, Xlibre's `SetCrtc` is a client commit. It clears `inherited` and then the fastset check decides; with the native preferred mode it is a fastset with no blank.
- amdgpu DC usually does a fast update. radeon, NVIDIA and vc4 do a full modeset.
- `-background none` depends on the modesetting driver's `drmmode_copy_fb`, which needs glamor and access to the previous framebuffer as DRM master.
  - Expected to work: i915, amdgpu, Pi v3d.
  - Expected not to work: llvmpipe VMs, NVIDIA's X driver.
  - Verify on the Xlibre version we ship.

## Proposed tickets

| # | Ticket | Repo | Scope | Done when | Depends on |
|---|---|---|---|---|---|
| T1 | DRM console handoff contract | KEG drm-kmod-patches 0009 | Inherit instead of clear in `vt_drmfb_init`; fire base-change/enable events by name; keep the clear in verbose mode and on older kernels | Non-verbose attach writes no black | Kernel KPI |
| T2 | Pre-fill fbdev before first scanout | patch 0010 | In `__register_framebuffer` (`linux_fb.c:195`): skip if same base; otherwise `REFRESH_BOOT_GRAPHICS` or copy; synchronous `fb_dirty` for shadow-buffer helpers | VMs show splash in the first post-commit frame | T1 |
| T3 | Freeze only around real disturbance, then resume | patch 0011 | Freeze becomes `DISABLE_SCREEN`/`ENABLE_SCREEN`; i915 freezes only when the BIOS fb is not reused | Spinner keeps animating through i915 attach and resumes after amdgpu | T1 |
| T4 | Deferred fbdev (ADOPT policy) | patch 0012 | Per-device policy plus IORegistry properties | T460s shows no change at attach; VT restore after X exits still works | T1, T6 |
| T5 | bochs same-mode, no-clear setmode | `KDRM/tiny/bochs.c` | Read back DISPI mode, skip disable if same, set `NOCLEARMEM` | No black frame at bochs attach | T2 |
| T6 | i915 fastset log | nextbsd (note) | `drm.debug=0x4` boot on T460s and one Haswell box (user runs it) | Logs recorded on the epic | none |
| T7 | virtio-gpu first-frame handover | `KDRM/virtio` + nextbsd-kernel patch for `vtgpu` | Pre-fill, synchronous `TRANSFER`/`FLUSH`; base `vtgpu` pre-fill | ≤1–3 black host frames per handover | T1, T2, KPI |
| T8 | VideoCore6KMS delays its display bind | KEG vc4 / personality | Option (a): gate `NOTIFY_DISPLAY_DONE`, HVS init, disable-at-boot and fbdev on first open. Option (b): don't auto-match at boot. | Pi 5 base ISO has no HDMI resync | Q3 |
| T9 | NVIDIA boot-path confirmation | nextbsd (note) | Confirm efifb and spinner survive kext load; record the blank at display-server start | Recorded | none |
| T10 | Correct #272 cause text | nextbsd | Replace with F1/F2 | Issue matches the code | none |

Suggested order: T6/T9 → kernel KPI → T1 → T2 → T3 → T5 → T7 → T8 → T4.

## Open questions for the user

1. Keep the drm-kmod glue in `drm-kmod-patches/` (recommended), or switch the build to the `nextbsd/drm-kmod` fork? The fork is on 6.13 and unused.
2. Do you want T4 (full deferred fbdev)? T1–T3 already give zero-black on i915.
3. For vc4, delay the bind in the driver or stop it auto-matching at boot? And does the Pi 4 boot via native firmware (DT, so `bcm2711-vc5` matches) or via UEFI (efifb)?
4. Does arm64 QEMU/UTM have a GOP at all? `config/NEXTBSD` says no; the fallback plan says yes. Without one, the loader cannot paint the splash on arm64 VMs.
5. Is a 1–3 s frozen (not black) spinner during amdgpu init acceptable?

## Risks

- **Fastset depends on the panel.** It is not measured yet; T6 is the gate.
- **Stale mappings.** Reading efifb after BAR resize or a virtio reset gives garbage or faults, so prefer the kernel re-rendering the splash.
- **No-backend window on arm64.** Patch 0058 leaves vt with no backend between `vtgpu` detach and the kext attach; the spinner must tolerate that.
- **Lazy fbdev** can leave a dead display after X exits if a restore path is missed (cf. KEG #55).
- **NVIDIA GSP** may reset the display at load; unverified.
- **Verbose and single-user** boots must keep the clear-and-print behaviour.
- **Rebuild chain.** Graphics and NVIDIA kexts only pick up these patches through a manual or full chain run.
