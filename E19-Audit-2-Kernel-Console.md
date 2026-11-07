# E19 audit 2 of 5: kernel graphics-boot mode (console ownership, spinner, repoint)

> Audit for the [E19 graphical boot plan](E19-Graphical-Boot-Plan), 2026-11-07. Read-only research: nothing was changed, commented on or triggered. Where this audit disagrees with another, the plan page records which one wins.

Epic: nextbsd/nextbsd#542. Read-only audit. Revised under the coordinator's directive: design it the Darwin way, living in NextBSD's in-kernel IOKit, with vt(4) as the text backend underneath.

Sources, all under `.../scratchpad/e19/2-kernel/`:
- nextbsd/freebsd-src `releng/15.1`
- nextbsd/nextbsd-kernel `main`
- nextbsd/drm-kmod `6.12-lts` @ f783a57, the branch the graphics kexts pin (nextbsd-kernel-extensions-graphics `graphics/README.md:8`)
- apple-oss-distributions/xnu `xnu-12377.1.9`
- apple-oss-distributions/IOGraphics `IOGraphics-600`

"Verified" means I read the line. "Inferred" means a reasoned conclusion not yet tested on hardware.

## 1. Darwin mechanism (verified against xnu and IOGraphics source)

**One record describes the console.**
- `struct PE_Video` holds `v_baseAddr`, `v_rowBytes`, `v_width`, `v_height`, `v_depth`, `v_display` (text or graphics), `v_rotate` and `v_scale` (`xnu/pexpert/pexpert/pexpert.h:289-309`).
- The op values are fixed (`pexpert.h:325-333`):

| Op | Value |
|---|---|
| `kPEGraphicsMode` | 1 |
| `kPETextMode` | 2 |
| `kPETextScreen` | 3 |
| `kPEAcquireScreen` | 4 |
| `kPEReleaseScreen` | 5 |
| `kPEEnableScreen` | 6 |
| `kPEDisableScreen` | 7 |
| `kPEBaseAddressChange` | 8 |
| `kPERefreshBootGraphics` | 9 |

- The booter fills the record: `PE_init_platform` copies boot.efi's `args->Video`, including `v_display` (`pexpert/i386/pe_init.c:206-243`). `v_scale` becomes 2x when `kBootArgsFlagHiDPI` is set (`:249-256`).
- `GRAPHICS_MODE` is 1 and `FB_TEXT_MODE` is 2 (`pexpert/pexpert/i386/boot.h:108-109`). That boot.efi picks text mode for `-v`/`-s` is inferred, because boot.efi is closed source.
- `PE_create_console` turns `v_display` into `kPEGraphicsMode` or `kPETextMode` (`pe_init.c:271-279`). It is called from `i386_init.c:1002`.

**The background theme comes from the booter too.**
- `kBootArgsFlagBlack`, `kBootArgsFlagBlackBg` and `kBootArgsFlagLoginUI` are boot flags (`boot.h:139-148`).
- They set `vc_progress_white` (white spinner on black) in `video_console.c:3066-3067`, and IOFramebuffer's black-boot flags in `IOFramebuffer.cpp:4628-4629`.
- This maps exactly onto NextBSD's style 4 (black, white spinner) and style 2 (grey, dark spinner). Darwin's grey is `0xbfbfbf` (`IOFramebuffer.cpp:2337-2339`).

**`PE_initialize_console` and `initialize_screen`.**
- `PE_initialize_console` (`pe_init.c:68-110`) forces `v_display = GRAPHICS_MODE` on any record passed in, saves the record on Enable and BaseAddressChange, and calls `initialize_screen`. `IOPlatformExpert::setConsoleInfo` simply calls it (`IOPlatformExpert.cpp:406-416`).
- `initialize_screen` (`osfmk/console/video_console.c:2797-3050`) handles each op:
  - **Repoint:** it copies and maps the new record and swaps it in under the spinner's lock, "atomically with respect to the vc_progress task" (`:2888-2894`). BaseAddressChange keeps the geometry (`:2811`). It never clears the screen.
  - **AcquireScreen** (`:2944-2972`):
    - Acquire delay: `kProgressAcquireDelay = 0` seconds on first boot, `kProgressReacquireDelay = 12 h` after that (`:219-223`).
    - Dark or light background is chosen from `kVCDarkBackground`/`kVCLightBackground` (`video_console.h:50-54`).
    - Starts the spinner, and `gc_enable(!graphics_now)` turns the text console off while graphics are up.
  - **Disable/Enable** pause and resume the spinner through `gc_pause` (`:2752`, `:2974-2985`).
  - **TextScreen** stops the spinner and turns the text console on (`:2986-3004`).
  - **ReleaseScreen** stops the spinner and leaves the pixels to the display server (`:3006-3024`).
  - **RefreshBootGraphics** redraws the boot progress meter (`:3026-3049`).
- In text mode, `vcattach` replays the message buffer as text (`:3082-3100`). That is the `-v` path.

**The spinner (`vc_progress`).**
- `vc_progress_initialize` (`:2432-2465`) stores 1x/2x/3x frame sets, chosen by `v_scale` (`:2786-2794`), and sets up a timed `thread_call`.
- The default descriptor (`pe_images.h:51-54`, `GearImage.h:1-5`): 32×32 at 1x, centred, 200 px below centre, 6 frames at 24 fps.
- `vc_progress_set` (`:2469-2602`) keeps a save-under buffer filled with the background colour and arms the timer after the delay.
- `vc_progress_task` (`:2648-2730`) blits 8-bit alpha frames and rotates them 90° for each angle step (`kDataAlpha | angle&kDataRotate | kSave`, `:2710-2715`). Six frames make a quarter turn, so one revolution takes one second.
- What stops the spinner:
  - ReleaseScreen, when the WindowServer connects;
  - TextScreen;
  - root never appearing: the spinner stops and the "noroot" icon shows (`bsd/kern/bsd_init.c:902-903`, `IOKitBSDInit.cpp:910`);
  - DisableScreen, which pauses it.

**IOFramebuffer and IOBootNDRV.**
- IOBootNDRV is the "driverless" boot framebuffer (`IONDRVFramebuffer.cpp:128-133`). It is built only from `getConsoleInfo()`, i.e. `PE_state.video` (`:4382-4404`). So the console always has an owner from the first moment.
- When a real driver starts, `IOFramebuffer::initFB` (`:9666`) checks whether its mode matches the boot console size (`:9742-9760`). If so, `IOFramebufferBootInitFB` (`:2322`, called at `:9765`) fills the background and draws the compiled-in logo into the new VRAM, and sets `refreshBootGraphics` (`:9770`).
- `findConsole` (`:10487-10563`) builds a new record and calls Release then Enable (`:10545-10548`), then RefreshBootGraphics (`:10553-10557`). IOGraphics-600 never calls `kPEBaseAddressChange`.
- A mode change is bracketed with DisableScreen (`:9108-9110`).
- When the WindowServer opens `kIOFBServerConnectType`, `newUserClient` calls ReleaseScreen (`:4013-4019`); `close()` re-acquires the screen (`:10356-10361`).

**Why there is no black frame:**
1. One record, set by the booter and read by everyone.
2. Graphics mode turns the text console off, so nothing clears in order to draw text.
3. The new framebuffer is painted from a kernel-held image before it becomes the console, and the swap happens atomically under the spinner's lock.
4. On Macs the native driver usually keeps the firmware mode. That depends on driver and hardware.

## 2. FreeBSD releng/15.1 and NextBSD today (verified)

**vt(4) init order.**
- `vtterm_cnprobe` runs at `cninit` (`vt_core.c:1861-1936`) and calls the driver's `vd_init` (`:1891`). On UEFI, `vt_efifb_init` maps the GOP framebuffer (`efifb.c:131-166`). BIOS uses `vbefb.c:141`.
- **`vt_fb_init` clears the screen to black** (or `teken.bg_color`) (`vt_fb.c:546-553`), then calls postswitch (`:556`).
- `vt_update_static` runs at `SI_SUB_KMEM` and prints the VT resolution line (`vt_core.c:274-296`). 0062 mutes it.
- At `SI_SUB_INT_CONFIG_HOOKS`, `vt_upgrade` (`:277`, `:3181-3253`) starts the 25 Hz timer.
  - `vt_change_font` forces a full redraw (`:2206-2208`), and the console already starts with `VDF_INVALID` set (`:218`).
  - So the first flush redraws every cell (`:1551-1559`) and overwrites any pixels the loader left.
- **Replacing a backend.** `vt_allocate` (`:3393-3420`; "Replacing driver" at `:3413`) calls `vt_replace_backend` (`:3276-3369`), which runs in this order:
  1. suspend the timer and mute the terminal;
  2. the new driver's `vd_init`, which blanks (`:3302-3312`);
  3. `vt_upgrade` (`:3340`);
  4. `vd_postswitch` (`:3348`), which does the DRM modeset;
  5. the splash redraw, if a splash is up (`:3351-3353`);
  6. resume the timer.
- `vt_deallocate` (`:3423-3440`) switches back. With patch 0058 it drops to no backend when there is nothing to fall back to (`patches/0058…:182-215`).

**The existing splash (`boot -m`).**
- `vtterm_splash` (`:1680-1725`) runs only with `RB_MUTE` (`:1689`), which is `boot -m` or `boot_mute` (`subr_boot.c:72`, `:163`).
- It draws the loader's ARGB image (`MODINFOMD_SPLASH`, `linker.h:261`, built by `gfx_fb.c:3101-3156`) or the compiled beastie. Only the EFI loader passes the image (`efi/loader/bootinfo.c:416`, `:421`); BIOS doesn't.
- It is drawn after the blank (`:1930-1933`), so every backend swap goes black first and then redraws.
- While the splash is up it blocks `vt_flush` (`:1498`). It is cleared by:
  - console input (`vtterm_cngetc`, `:1949-1955`);
  - any open of the tty (`vtterm_opened`, `:2126-2139`);
  - kdb or panic (`vtterm_done`, `:1665`).
- amd64 GENERIC has `device splash` (`GENERIC:203`); arm64 doesn't. 0062 deliberately avoids `RB_MUTE` because it turns this splash on.

**Mute, verbose and single-user.**
- Stock `cninit` mutes only for `RB_MUTE` (`kern_cons.c:165-168`). Patch 0062 changes it to mute for `RB_MUTE` or `RB_MUTEMSGS`, unless `RB_SINGLE`, `RB_VERBOSE` or `RB_ASKNAME` is set.
- While muted, `cngetc` returns -1 (`:445`) and `cnputc` drops output (`:528`). The console copy is dropped (`subr_prf.c:511`) but the log copy survives.
- `panic` clears the mute (`kern_shutdown.c:941`) and grabs the console (`:946`).
- The boot flags and kenv are both readable at `cninit`; `vt_fb.c:547` already reads kenv there.

**drm-kmod 6.12-lts.**
- `remove_conflicting_*` only freezes the old framebuffer (sets `FB_FLAG_NOWRITE`, `linux_fb.c:60-90`, `:153-191`), and the `vt_fb_*` draw functions honour that flag (`vt_fb.c:194/245/295/358`). The GOP pixels stay until the GPU reprograms the plane.
- `__register_framebuffer` (`linux_fb.c:195-243`) calls `vt_drmfb_attach` (`:226`), which calls `vt_allocate` at priority `GENERIC+20` (`vt_drmfb.c:94`). `fb_info_print` prints unconditionally (`:242`).
- `vt_drmfb_init` blanks the new buffer (`vt_drmfb.c:378-379`). Postswitch then queues `fb_set_par`, which is the modeset that puts that buffer on screen (`:257-266`, `linux_fb.c:102-108`).
- So the order is: blank, then modeset, then redraw. If the buffer already holds the splash when the modeset runs, the kernel never scans out a black frame (inferred).
- i915 can adopt the BIOS framebuffer (`intel_fbdev_init_bios`, `intel_fbdev.c:327`, `:683`), so the GOP pixels may survive (inferred; needs a T460s test). Other drivers start with a fresh buffer and need a repaint.

**arm64 and Raspberry Pi.**
- Base virtio_gpu is kept as the console (`config/NEXTBSD:102-115`).
  - Its shadow buffer is allocated zeroed (`virtio_gpu.c:324-325`), and it sets the scanout and calls `vt_allocate` (`:341-347`).
  - Every draw needs a transfer and a flush (`:139-142`).
  - ARGB blits return `EOPNOTSUPP` (`:186-193`).
- When VirtIOGraphics.kext takes the device: `vtgpu_detach` → `vt_deallocate` (`:365-371`) → the 0058 no-backend window → drm fbdev. The device reset loses all pixels, so a full repaint from a kernel copy is mandatory.
- Contradiction to resolve: the config says qemu `virt` has no GOP (`NEXTBSD:105-107`, `iokit_catalogue.c:856-862`), but the fallback-graphics plan says VirtioGpuDxe provides one.
- The Pi 5 has no loader: the env is compiled into the kernel (`config/rpi5.env:3-4`, `NEXTBSD-RPI5:14-15`). The console comes from bcm2835_fbd at attach (patches 0027, 0033, 0034). The kernel must paint the whole splash there.

**NextBSD in-kernel IOKit.**
- It is C on top of newbus. There is no IOFramebuffer or IOPlatformExpert class.
- Reusable pieces:
  - `ioreg_publish_virtual`, `ioreg_update_virtual`, `ioreg_message_entry` and serializers (`ioregistry.h:265-319`);
  - the IOPMrootDomain pattern of a virtual registry entry plus a `/dev` node (`iokit_pmroot.c:1800-1837`);
  - the contract where drm.ko calls a kernel eventhandler by name, so the GPL module links nothing from the kernel (`iokit_drm.c:13-19`, `:59-61`, `:131-138`; drm-kmod-patch 0007).
- Nothing models console ownership yet.

**Hooks available for a graphics mode.**

| Need | Hook |
|---|---|
| Never draw text or clear | gate `vt_flush` (`:1498`); skip the blank in `vt_fb.c:552-553`, `vt_drmfb.c:378-379` and the virtio_gpu attach |
| Keep loader pixels | the above, plus the efifb mapping already being in place (`efifb.c:163-166`) |
| Timer spinner on the live framebuffer | own callout; repoint between `vd_init` and `vd_postswitch` (`vt_core.c:3312` → `3348`) |
| getty starts | `vtterm_opened` (`:2126`) |
| Display server starts | `KDSETMODE KD_GRAPHICS` (`:2914-2929`); a new DRM-master eventhandler |
| Panic and prompts | `kern_shutdown.c:941`; `vfs_mountroot.c:548-549`; `g_eli.c:1426`; amd64 `trap.c:1011` (banner at `:955`) |

## 3. Proposed design

### 3.1 Shape

New files go in nextbsd-kernel `src-overlay/`, built into the kernel (not a kext, because it must exist at `cninit`):
- `sys/sys/pexpert.h`: `PE_Video`, ops 1–9 with xnu's values, the scale enum, `GRAPHICS_MODE`/`FB_TEXT_MODE`.
- `sys/dev/iokit/iokit_platform.c`: plays IOPlatformExpert's console role. It holds `PE_state.video` and provides `PE_init_console`, `PE_initialize_console` and `PE_current_console`.
- `sys/dev/iokit/video_console.c`: the `initialize_screen` state machine, the `vc_progress_*` spinner, the blitter and the boot-image painter.
- `vc_progress_data.h`: NextBSD's own spinner frames.

vt(4) stays the text backend. Every framebuffer driver already goes through `vt_allocate`/`vt_deallocate`, which is the analogue of IOFramebuffer in xnu. One patch there reports framebuffer changes to the platform layer, the way `findConsole` calls `setConsoleInfo`. In graphics mode vt never blanks and never flushes.

### 3.2 Boot

- At `cninit` (a one-line hook next to 0062), build `PE_state.video` from the loader's EFI or VBE framebuffer metadata. On the Pi it is built at fbd attach instead.
- Choose text mode when any of these is set: `RB_VERBOSE`, `RB_SINGLE`, `RB_ASKNAME`, serial-only console, or no style kenv. That keeps CI and today's images byte-identical. Otherwise choose graphics mode.
- Scale: from a loader HiDPI flag; failing that, 2x when the height is at least 1440 (inferred).
- Style: read from kenv with `TUNABLE_INT_FETCH`, which picks the spinner colour and background. On the Pi it comes from `rpi5.env`.
- `kPEAcquireScreen` paints the full splash from the kernel copy, then starts the spinner with no delay. The paint is pixel-identical to what the loader drew, so it is invisible when the loader painted and wipes leftover loader text when it didn't. **This replaces nextbsd-kernel#371 item 1.**
- The kernel copy of the splash: copy the loader's splash image at `SI_SUB_KMEM`, the way `vt_init_font` copies the font (`vt_core.c:1806-1836`). Fall back to a compiled-in cube for the Pi and BIOS. Darwin's logo is compiled in.

### 3.3 Spinner

- 40 px at 1x and 80 px at 2x, matching the mockup's CSS.
- Use xnu's rotation trick: 3 alpha frames, each blitted at 4 rotations, gives 12 steps a second, one revolution per second. The frames total about 24 KB.
- Pre-render the frames from an SVG at build time and check them in.
- Alpha-blend over a save-under buffer, at 32 and 16 bpp.
- A callout with its own spin lock, which is also held when the framebuffer record is swapped.
- Draw only the spinner rectangle, then call an optional `v_flush` from the backend (virtio_gpu transfer and flush; DRM damage).
- Every tick checks for panic, release, and `FB_FLAG_NOWRITE`.

### 3.4 Repoint, in `vt_replace_backend`

1. **Disable** the screen. In `vt_deallocate`, also drop the framebuffer pointer before the driver frees it; this is the same race 0058 fixed.
2. Run the new driver's `vd_init` with no blank.
3. Before postswitch, send BaseAddressChange with the new `fb_info` and repaint everything from the kernel copy. This does the work of IOFramebuffer's `BootInitFB` and RefreshBootGraphics in one step.
4. Postswitch runs the modeset, which now shows a buffer that already holds the splash.
5. **Enable** the screen and resume the spinner.

The arm64 VM device-reset gap between base virtio_gpu and VirtIOGraphics is unavoidable.

### 3.5 Stopping

| Event | Hook | Op | Screen |
|---|---|---|---|
| loginwindow takes the GPU | DRM master eventhandler (new drm-kmod patch), or `KD_GRAPHICS` | `kPEReleaseScreen` | untouched |
| getty starts | `vtterm_opened` | `kPETextScreen` | deliberate clear to black, vtbuf reset |
| mountroot, geli or askname prompt | `PE_enter_text_console()` (unmute + `kPETextScreen`) before `cngets`; also in `vtterm_cngetc` | `kPETextScreen` | text |
| Panic or fatal trap | `PE_panic_console()` at `kern_shutdown.c:941` and in `trap_fatal`, taking no locks | text-equivalent | handed to the panic audit |
| Boot hangs | none (Darwin also spins forever); `-v` is the diagnostic path | none | spinner |

An optional `IOFramebuffer` registry entry would make the state visible in `ioreg`, but it is not the stop path.

### 3.6 0062, #371 and panic

- 0062 stays exactly as it is. Its mute is the analogue of Darwin's `disableConsoleOutput`; graphics mode is the analogue of `gc_enable(FALSE)`. Both use the same exemptions.
- #371 item 1 is replaced by the AcquireScreen paint.
  - Discrepancy: by my reading, `vt_fb_init` already blanks efifb at cnprobe, so #371's "loader text stays until vt takes over" may be the BIOS text console. Not tested.
- #371 items 2 and 3 become calls to `PE_enter_text_console` and `PE_panic_console`.
- For item 4, `kPETextScreen` must reset the console window's terminal, or text buffered during boot appears when getty starts.

### 3.7 Licensing

- xnu's `video_console.c`, `pe_init.c` and `pexpert.h` are APSL 2.0 (`video_console.c:1-26`).
  - APSL 2.0 is free and OSI-approved, with file-level copyleft: modified files keep the header and notices and their source must be published.
  - It can be combined with BSD code, but it is incompatible with the GPL. APSL code must never go into a GPL kext.
- IOGraphics files carry an APSL 1.1 header (`IOFramebuffer.cpp:4-20`), even though the repo ships an APSL 2.0 licence file. Don't port IOGraphics code.
- `GearImage.h` and the `gAppleLogo*` data are Apple artwork with no licence header. Never copy them.
- Precedent: nextbsd-kernel already carries 115 APSL files, all of them headers, and no APSL `.c` files.
- Recommendation: a BSD-2-Clause reimplementation that keeps xnu's names, op values, state and algorithm. The reusable part is about 300 lines; most of `video_console.c` is a VT100 text console vt(4) already has.
  - A literal APSL port in its own file is possible if you'd rather. This is not legal advice; check APSL §2.2 and §12 before taking that route.

## 4. Proposed tickets

None of these adds tests or changes CI. Every new path is inert under `-v`.

**K1 — pexpert console core.** Repo: nextbsd-kernel.
- Scope:
  - `pexpert.h`;
  - `iokit_platform.c`, building `PE_state.video` at `cninit` from the EFI/VBE metadata and choosing text or graphics from the boot flags and kenv;
  - the `PE_*` entry points;
  - an `initialize_screen` state machine that draws nothing yet;
  - a one-line `cninit` hook and a conf fragment.
- Done when:
  - it builds for amd64, arm64 and RPI5;
  - `-v` boots are byte-identical and CI passes;
  - the mode and geometry can be read on a normal boot.
- Depends on: none. Agree the kenv name with the loader audit.

**K2 — `video_console`: spinner and boot-image painter.** Repo: nextbsd-kernel.
- Scope:
  - the op semantics in §1;
  - the callout spinner (3 frames × 4 rotations, save-under alpha blit, `v_flush`, safe under panic and `NOWRITE`);
  - the kernel copy of the splash, with a compiled-in fallback cube;
  - SVG-generated frames at 1x and 2x;
  - the AcquireScreen paint, which supersedes #371 item 1.
- Done when:
  - an amd64 UEFI base ISO shows the splash and a white 12-spoke spinner from the loader handoff to getty, with no loader text;
  - style 2 shows grey with a dark spinner;
  - `-v` and `-s` are unchanged and CI passes.
- Depends on: K1, and the loader audit's variables.

**K3 — vt(4) as the backend.** Repo: nextbsd-kernel (patch to `vt_core.c`, `vt_fb.c` and `virtio_gpu.c`).
- Scope:
  - `vt_replace_backend` runs Disable → `vd_init` without blank → BaseAddressChange and repaint → postswitch → Enable;
  - `vt_deallocate` sends Disable and drops the pointer;
  - `vt_fb_init` skips the blank;
  - `vt_flush` and `vtterm_splash` are gated while acquired;
  - virtio_gpu registers a `v_flush`.
- Done when:
  - amd64 bochs/qemu shows no black frame across "Replacing efifb with drmfb" (screen recording);
  - arm64 qemu repaints fully after VirtIOGraphics takes over;
  - the Pi 500+ shows the splash when fbd attaches;
  - CI passes.
- Depends on: K2.

**K4 — drm-kmod patches.** Repo: nextbsd-kernel-extensions-graphics (`graphics/drm-kmod-patches`).
- Scope:
  - `vt_drmfb_init` skips the blank in graphics mode;
  - a `drm_master_set` eventhandler called by name, which the kernel turns into ReleaseScreen;
  - a damage-based `v_flush` for shadow-buffered fbdevs;
  - `fb_info_print` only under `bootverbose`.
- Done when:
  - on the T460s, the splash and spinner survive i915kms attach and stop without a black frame when loginwindow draws;
  - on amdgpu or bochs the fresh buffer is repainted before the modeset;
  - CI passes.
- Depends on: K3.

**K5 — text-drop and panic hooks.** Repo: nextbsd-kernel. This reframes nextbsd-kernel#371 items 2–4; update #371 rather than filing a duplicate.
- Scope:
  - `PE_enter_text_console` before the mountroot and geli prompts and in `vtterm_cngetc`;
  - `PE_panic_console` at `kern_shutdown.c:941` and in `trap_fatal`;
  - `vtterm_opened` → TextScreen; `KD_GRAPHICS` → ReleaseScreen;
  - drop `uprintf` output to the console while muted.
- Done when:
  - a bad root drops from the splash to a visible `mountroot>` prompt;
  - `debug.kdb.panic=1` leaves the splash;
  - getty appears on a clean black screen;
  - CI passes.
- Depends on: K1. It can land before K2.

**K6 (optional) — IORegistry `IOFramebuffer` console entry.** Repo: nextbsd-kernel.
- Scope: a virtual entry with `IOFBConsole`, geometry, scale and acquired state, posting property-change messages.
- Done when: `ioreg -c IOFramebuffer -l` shows the entry, and its state flips at loginwindow or getty.
- Depends on: K1, K5.

Order: K1 → K2 → K3 → K4. K5 can run in parallel after K1, and K6 comes last.

## 5. Open questions for you

1. Reimplement under BSD (my recommendation), or port the xnu functions literally under APSL 2.0?
2. Where should the splash image come from: the loader, compiled into the kernel (required for the Pi and BIOS), or both? Both means two copies that must match pixel for pixel.
3. What kenv name, and what does a normal boot do with it unset: text (today's behaviour) or style 4?
4. Grey for style 2: the mockup's `#8d8d92`, or Darwin's `0xbfbfbf`?
5. HiDPI: should the loader pass a 2x flag, or should the kernel use a height threshold?
6. Does "arm64 Raspberry Pi" mean only the Pi 5 route with no loader, or also a UEFI route?
7. Does the arm64 ISO's firmware provide a GOP?
8. Is a spinner forever acceptable when boot hangs, or should it time out to text?

## 6. Risks

- **Use-after-free on teardown.** The layer holds a framebuffer pointer, the same hazard 0058 fixed. Disable must run before the driver frees it, and the callout must be drained outside the lock.
- **Writing into a frozen aperture.** After DRM freezes efifb, that memory may be reused, so the spinner must check `FB_FLAG_NOWRITE` on every tick.
- **Modeset blanking is hardware.** Pipe-off or link retraining can blank the panel no matter what the kernel paints. "Not one black frame" holds for frames software can see, not for a monitor resync.
- **Shadow-buffered fbdevs** need damage or flush calls, or the repaint never reaches the screen. This is inferred and has to be checked per driver in K4.
- **Lock order.** Painting happens with `VT_LOCK` dropped (`vt_core.c:3338`). The spinner must never take `VT_LOCK`, and the panic path must take no locks at all.
- **Stale buffered text** shows up at getty unless TextScreen resets the console window.
- **CI never runs the graphics path,** because it boots `-v`. Validation is manual, and a wrong text/graphics decision could blank CI. Keep that decision a single expression next to 0062's.
- **Licence leakage.** Keep APSL code out of GPL kexts and copy no Apple images.
