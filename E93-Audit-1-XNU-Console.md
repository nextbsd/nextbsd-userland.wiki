# E93 audit 1: XNU console and platform expert vs NextBSD

Epic: [nextbsd/nextbsd#1060](https://github.com/nextbsd/nextbsd/issues/1060). Plan: [E93 Flicker-free boot, the XNU way](E93-Flicker-Free-Boot-Plan). Read-only audit, 2026-12-25.


Sources: `apple-oss-distributions/xnu` tag **xnu-12377.121.6** , `apple-oss-distributions/IOGraphics` **IOGraphics-600** (first tag the API listed; this is the last public IOGraphics, newer macOS has not published it — *not verified as the current shipping code*), `nextbsd/nextbsd-kernel` main (patches/ + src-overlay/), `nextbsd/nextbsd-kernel-extensions-graphics` main, wiki `E19-Graphical-Boot-Plan`. All paths below are relative to those trees.

**Headline:** NextBSD already has an XNU-*named* platform-expert console layer (E19: `sys/sys/pexpert.h`, `sys/dev/iokit/iokit_platform.c`, `sys/dev/iokit/video_console.c`, ops 1–9 with XNU values). What is still FreeBSD-shaped is the *topology*: framebuffer drivers attach to vt(4), and vt(4) reports to the platform expert. In XNU the framebuffer driver (IOFramebuffer) calls the platform expert directly and there is no VT layer at all.

---

## 1. How the booter's framebuffer reaches the kernel

**Data types**
- `struct PE_Video`: `pexpert/pexpert/pexpert.h:289-307` (base, rowBytes, width, height, depth, `v_display`, pixelFormat, offset, length, rotate, scale). `PE_state_t` holds `video`, `deviceTreeHead`, `bootArgs`: `pexpert.h:338-346`.
- x86 booter record: `Boot_VideoV1` (32-bit base) `pexpert/pexpert/i386/boot.h:83-91` and `Boot_Video` (64-bit base, rotate) `boot.h:93-104`. `v_display`: `GRAPHICS_MODE 1` / `FB_TEXT_MODE 2` `boot.h:108-109`. Boot flags that steer the console: `kBootArgsFlagHiDPI`, `kBootArgsFlagBlack`, `kBootArgsFlagBlackBg`, `kBootArgsFlagLoginUI`, `kBootArgsFlagInstallUI` `boot.h:140-147`.
- arm64: `Boot_Video` in `pexpert/pexpert/arm64/boot.h:24-41`. Depth, rotation and scale are packed into `v_depth` (`kBootVideoDepth*Shift`, `boot.h:33-37`). The framebuffer comes from iBoot's boot_args, not the device tree. The device tree supplies only panic/VRAM extras.

**PE_init_platform**
- x86 `pexpert/i386/pe_init.c:206-268`: copies `args->Video` (or `VideoV1` when `Video.v_baseAddr==0`) into `PE_state.video`. The base stays **physical** (`:218`, `:239`). It swaps width/height for 90/270 rotation (`:225-233`) and sets `v_scale` from `kBootArgsFlagHiDPI` (`:248-256`).
- arm `pexpert/arm/pe_init.c:441-468`: same fill, unpacks depth/rotate/scale, and hardcodes pixel format `BBBBBBBBGGGGGGGGRRRRRRRR` (`:460`).

**PE_create_console**
- x86 `pe_init.c:271-278`, arm `pe_init.c:547-560`. It sends `kPEGraphicsMode` when the booter left graphics, else `kPETextMode`.
- Called from `osfmk/i386/i386_init.c:1003` (right after `PE_init_platform(TRUE)`, "create the console for verbose or pretty mode", `:1000`), `osfmk/arm/arm_init.c:627` and `osfmk/arm64/sptm/arm_init_sptm.c:1080`.

**PE_init_iokit** (x86 `pe_init.c:111-204`)
- Reads `BootCLUT`, `Pict-FailedBoot`, `FailedCLUT`, `FailedImage` from `/chosen/memory-map` (`:133-163`).
- Calls `vc_progress_initialize(&default_progress, gear data 1x/2x/3x, clut)` (`:181-185`), then `InitIOKit` and `StartIOKitMatching` (`:192-195`).
- The spinner descriptor `default_progress` is in `pexpert/pexpert/pe_images.h:51-54` (gear art = Apple images, must not be copied).
- `PE_init_printf(TRUE)` → `vcattach()` (`pexpert/gen/pe_gen.c:133-141`).

**Verbose vs graphical**
- Decided **by the booter**: boot.efi/iBoot set `v_display` (text for `-v`/`-s`), and the kernel just obeys it in `PE_create_console`.
- Serial: `serial=` boot-arg (`osfmk/i386/i386_init.c:924-944`) and `switch_to_serial_console()` when no framebuffer exists (`video_console.c:2854-2860`).

## 2. osfmk/console

**`video_console.c` (3303 lines), front end ("gc_")**
- A small VT100 emulator: `gc_putchar` / `gc_putc_*` state machine `:502-955`, tab stops, scroll regions, a character/attribute shadow buffer allocated in `gc_enable` (`:396-399`).
- Dispatch is through a `gc_ops` table (initialize/enable/paint_char/scroll/clear/cursor/color), filled in `initialize_screen` `:2919-2930`.
- `gc_enable(TRUE)` **clears the screen** (`:440`). That happens only when text is wanted.
- `vcputc_options` `:1231-1245` draws only when `gc_initialized && gc_enabled`, under a ticket lock (`VCPUTC_LOCK_*`, `:152-168`).

**Back end ("vc_")**
- `vc_render_char`/`vc_paint_char` with the ISO 8x16 font (`iso_font.c`), 8/16/32/30-bit blitters `vc_blit_rect*` (`:1865-1906`), and scrolling through `video_scroll.c`.

**`vinfo`**
- `struct vc_info` (`video_console.h:84-99`), global `vinfo` (`video_console.c:118`). It holds pixel geometry, `v_baseaddr` (virtual), `v_physaddr`, rows/columns, scale and rotate. It is the single record every drawing path reads.

**Progress / spinner**
- `vc_progress_initialize` `:2432-2466` sets up a `thread_call` and the period.
- `vc_progress_set(enable, delay)` `:2469-2597` allocates a save-under buffer pre-filled with CLUT entry 1 (the background colour) and arms or cancels the thread_call under `vc_progress_lock` (a simple_lock, `:1839`).
- `vc_progress_task` `:2648-2733` blits the next alpha frame (rotated by quarter turns) at the centre or at the `kVCUsePosition` fractional position, then re-arms with `clock_deadline_for_periodic_event`.
- The x86 progress *meter* (installer/FDE bar) is `vc_progressmeter_*` `:2603-2640`, `:3110-3300`.
- `vc_display_icon` `:2411-2429`, `vc_display_lzss_icon` `:2316+`, `vc_clean_boot_graphics` `:2233-2242` (fill grey `0xBF` or black).
- `PE_display_icon` is the "noroot" icon (x86 `pe_init.c:288-306`, arm `:569-574`), called from `bsd/kern/bsd_init.c:902,964` and `iokit/bsddev/IOKitBSDInit.cpp:915`.
- Userland steering: `kern.consoleoptions` and `kern.progressoptions` sysctls (`iokit/Kernel/IOPMrootDomain.cpp:1366-1393`) fill `vc_user_options` (dark reboot, immediate acquire, position, dark/light background; `video_console.h:47-62`).
- **XNU does not paint the Apple logo on x86.** boot.efi draws it, and the kernel only adds the spinner and never clears. On arm the spinner is not shown during boot and is initialised lazily on the first `kPEReleaseScreen` (`pexpert/arm/pe_init.c:245-261`).

**Serial console and console ring**
- `serial_console.c`: `cons_ops[]` = {serial, vc} `:122-129`, `cons_ops_index` (`:134-136`), and a lock-protected `console_ring` buffer `:86-96`, `:311-489`.
- `console_write` is gated by `disableConsoleOutput` (`:281`, `:526`, `:611`).
- `serial_general.c:100-140`: `console_is_serial`, `switch_to_serial_console`, `switch_to_old_console`.

**Text-mode replay**
- `vcattach` (`video_console.c:3056-3104`): on a text boot it acquires the screen and replays `msgbufp` onto the console.

**Who starts the spinner**
- `kernel_bootstrap_thread` calls `initialize_screen(NULL, kPEAcquireScreen)` "as early as possible" (`osfmk/kern/startup.c:822`).

## 3. PE_initialize_console ops: exact semantics

**Platform wrappers**
- x86 `pexpert/i386/pe_init.c:68-108`: forces `v_offset=0`, `v_length=0`, `v_display=GRAPHICS_MODE`. Disable → `initialize_screen` + switch to serial. Enable → `initialize_screen`, store the record in `PE_state.video`, restore the old console. BaseAddressChange → store the record, then `initialize_screen`.
- arm `pexpert/arm/pe_init.c:218-267` is similar and also lazily initialises the spinner on Release.
- All the real work is in `initialize_screen(PE_Video*, op)`, `osfmk/console/video_console.c:2797-3049`.

**When a record is passed**
- `new_vinfo` is built (`:2808-2833`). For **BaseAddressChange only the address changes**: geometry, depth and rotate are kept (`:2811`).
- If VM is not up, or bit 0 of the base is set (physical), the framebuffer is mapped with `ml_io_map_unmappable(phys, size, WCOMB/IO)` (`:2863-2881`).
- `vinfo` is swapped **under `vc_progress_lock`** if the spinner exists (`:2890-2896`). The old mapping is torn down with `pmap_remove(kernel_pmap…)` + `kmem_free` (`:2899-2914`).
- For any op except BaseAddressChange, `gc_ops` is (re)installed and `gc_initialize` runs (`:2917-2931`).
- No record and no framebuffer → serial mode (`:2853-2860`).

**Op behaviour**

| op | value | effect (`video_console.c`) |
|---|---|---|
| kPEGraphicsMode | 1 | `gc_graphics_boot=TRUE`, `gc_desire_text=FALSE` (`:2935-2938`) |
| kPETextMode | 2 | `gc_graphics_boot=FALSE` (`:2940-2942`) |
| kPETextScreen | 3 | if acquired and graphics: stop spinner and meter, `gc_enable(TRUE)` (clears, text on). If not yet acquired: remember `gc_desire_text` (`:2986-3004`). Sent by `bsd/dev/i386/km.c:135` on `O_POPUP` open |
| kPEAcquireScreen | 4 | once: take `vc_user_options`, pick a delay (0 / 120 s dark reboot / `vc_acquire_delay`), pick bg, `vc_progress_set(graphics_now, delay)`, `gc_enable(!graphics_now)` (`:2944-2972`) |
| kPEReleaseScreen | 5 | `gc_acquired=FALSE`, text off, spinner off, re-acquire delay = 12 h (`kProgressReacquireDelay`, `:221`), progress bg white, CLUT dropped. **Pixels are kept** (`:3006-3024`) |
| kPEEnableScreen | 6 | `gc_pause(FALSE)`: resume spinner/text (`:2980-2984`, `gc_pause` `:2752-2780`) |
| kPEDisableScreen | 7 | `gc_pause(TRUE)`: `disableConsoleOutput`, spinner paused (`:2974-2978`) |
| kPEBaseAddressChange | 8 | record swap only (above); no state change |
| kPERefreshBootGraphics | 9 | x86: redraw the progress meter into the new VRAM unless `kBootArgsFlagBlack` (`:3026-3047`) |

**Callers**
- `IOPlatformExpert::setConsoleInfo` → `PE_initialize_console` (`iokit/Kernel/IOPlatformExpert.cpp:411-416`). `getConsoleInfo` → `PE_current_console` (`:405-409`).
- In IOGraphics, `IOFramebuffer::setPlatformConsole` (`IOGraphicsFamily/IOFramebuffer.cpp:3951-3979`) wraps it and sanity-checks the VRAM map on Enable.
- **Mode change begins** (`open` path): `kPEDisableScreen` (`:9109-9110`).
- **Console chosen / mode set done**, `findConsole()` (`:10489-10563`):
  - picks the online framebuffer (the backlit one is preferred);
  - builds a `PE_Video` from the driver's VRAM (virtual address, rowBytes, size, depth, uiScale);
  - sends `kPEReleaseScreen` then `kPEEnableScreen`, plus `kPERefreshBootGraphics` if flagged.
  - The record therefore moves under the spinner lock and the screen is never cleared.
- **WindowServer opens the server connection**: `kPEReleaseScreen` (`:4017-4019`). The spinner stops, the pixels stay, and the server inherits them.
- **WindowServer closes**: `kPEAcquireScreen` (`:10359-10361`), unless the mode is accelerator-backed. The console takes the screen back. Because the re-acquire delay is now 12 h, no spinner reappears; the screen just has an owner again.
- **Suspend**: `kPEDisableScreen` (`:10874-10876`).
- `IOBootFramebuffer.cpp` reads `getConsoleInfo` (`:55,78,123,157,226`) to present the booter's framebuffer as an IOFramebuffer before any GPU driver loads. The console therefore always has an IOFramebuffer owner.

## 4. Dependencies and portability (APSL 2.0)

All `osfmk/console` and `pexpert` files carry `@APPLE_OSREFERENCE_LICENSE_HEADER` (APSL 2.0). IOGraphics files are APSL (the E19 plan says 1.1 headers). Apple's gear/noroot/logo art (`pe_images.h`, `boot_images.h`, `GearImage`) must never be copied. The maintainer already ruled APSL acceptable inside nextbsd-kernel, never in a GPL kext (E19 plan, "Decisions 2026-11-07" §1).

| XNU facility used | FreeBSD equivalent | difficulty |
|---|---|---|
| `simple_lock` `vc_progress_lock`, `lck_ticket` vcputc lock | `mtx` `MTX_SPIN` | trivial |
| `thread_call_enter_delayed`/`cancel`, `clock_*deadline*`, `mach_absolute_time` | `callout_reset_sbt`/`callout_stop` (NextBSD already does this) | trivial |
| `kalloc_data`/`kfree_data` (Z_WAITOK) | `malloc(M_WAITOK)` (care: some ops run with spin locks/early) | easy |
| `ml_io_map_unmappable`, `pmap_remove(kernel_pmap)`, `kmem_free(kernel_map)`, `kernel_map==NULL` pre-VM test | `pmap_mapdev_attr(VM_MEMATTR_WRITE_COMBINING)`/`pmap_unmapdev`; pre-VM needs the MD early-map path (amd64 DMAP, arm64 `pmap_mapdev_early`?) — **not verified** | moderate |
| `PE_state.bootArgs` flags, `SecureDTLookupEntry` | loader metadata (`MODINFOMD_*`), already `nbsd_boot_video` | NextBSD-specific |
| `cons_ops[]`, `console_ring`, `disableConsoleOutput`, `switch_to_serial_console` | FreeBSD `cn_*` CONSOLE_DRIVER list, `cn_mute` (patch 0062) | rewrite glue, not port |
| `msgbufp` replay in `vcattach` | FreeBSD `msgbufp` exists | easy |
| `km.c` tty (`/dev/console`), keyboard input through IOHIDSystem | FreeBSD tty layer + kbd/evdev; no equivalent wiring | **largest gap** |
| IOFramebuffer/IOBootFramebuffer (C++ IOService) | none: NextBSD's in-kernel IOKit is C (`sys/dev/iokit/*.c`), no IOService C++ runtime | design work, not port |

**Assessment.** The drawing core (`initialize_screen`, gc_ VT100 emulator, vc_ renderer, spinner) is about 3,000 portable lines with shallow Mach dependencies, roughly 2–3 days to compile on FreeBSD. The hard part is everything around it:
- the console tty and keyboard input;
- the framebuffer drivers (efifb, bcm2835_fbd, virtio_gpu, drm-kmod's `linux_fb`), which today register with vt(4), not with a platform expert;
- the display server's release trigger.

## 5. NextBSD today

**Already XNU-shaped (E19, nextbsd#542)**
- `src-overlay/sys/sys/pexpert.h`: `struct PE_Video` field for field, ops 1–9 with XNU values, `PE_state`, `PE_initialize_console`, `PE_current_console`, `initialize_screen`. NextBSD additions: `style`/bg/fg, the loader record, `PE_initialize_console_fb(fb_info*, op)`, `PE_late_console_fb`, `PE_graphics_console_active`, `PE_enter_text_console`, `PE_panic_console`.
- `src-overlay/sys/sys/nbsd_boot_video.h`: the loader → kernel record (`MODINFOMD_NBSD_BOOT_VIDEO` 0x2001), the boot.efi `Boot_Video` analogue, with `v_display` 1/2.
- `src-overlay/sys/dev/iokit/iokit_platform.c` (468 lines): the IOPlatformExpert console role. `PE_init_console(mode)` is called from `cninit` (patch 0094). Text is chosen for `-v/-s/-a`/serial/no framebuffer/loader TEXT. Exposes `hw.iokit.console.*` sysctls and the `pe_console_op` / `pe_drm_master` eventhandlers (`:381-415`).
- `src-overlay/sys/dev/iokit/video_console.c` (823 lines): NextBSD's own (no Apple code) `initialize_screen` state machine with XNU names (`gc_graphics_boot`, `gc_acquired`, `gc_desire_text`, `vc_progress_*`, `gc_pause`), a callout spinner under a spin mutex (`:449-562`), and a pixel-identical splash repaint (`vc_paint_boot_graphics` `:393`).
- drm-kmod patches `graphics/drm-kmod-patches/0009-0011`: `linux_fb` sends Disable → (vt switch without clear) → BaseAddressChange → Enable; `drm_set_master` reports `pe_drm_master`; RefreshBootGraphics pre-fills new fbdev buffers; the efifb freeze is a Disable/Enable pair.
- virtio_gpu: patches 0099, 0110-0112 (pre-fill, flush hook, device handoff without reset). Pi: patch 0101 (`PE_late_console_fb` from `bcm2835_fbd`, the analogue of XNU arm's video record).

**Still FreeBSD-shaped**
- **vt(4) is the console.** It owns windows/VTs, the tty (`ttyv0`), the text renderer and the backend list. The PE layer gates it (patch 0095 `vt_flush` checks `PE_graphics_console_active()`) instead of replacing it.
- **Drivers report to vt, vt reports to PE.** `vt_replace_backend` emits Disable/BaseAddressChange/Refresh/Enable (patch 0098, issue nextbsd-kernel#409, closed). In XNU the driver (IOFramebuffer) calls `setConsoleInfo` itself.
- **Release/text triggers are tty ioctls.** `KDSETMODE KD_GRAPHICS` → Release, `TIOCSCTTY` on the splash VT → TextScreen (patch 0100), KD_TEXT → black screen (patch 0123). In XNU these are IOFramebuffer open/close.
- **NextBSD's semantic deviations:**
  - `v_baseAddr` is always physical, and the mapping lives in `fb_info`.
  - BaseAddressChange also takes new geometry (XNU keeps the geometry).
  - Release paints the spinner square with the background.
  - Acquire paints the whole splash (XNU's kernel never paints a logo).
  - All are defensible, but they are not XNU semantics.
- **No IOFramebuffer/IOBootFramebuffer objects exist.** The optional K6 IORegistry entry was never done (no grep hits in src-overlay), so WindowServer cannot find a console framebuffer by IOKit matching.
- Six-plus vt(4) patches (0058, 0095, 0098, 0100, 0123, and the vt hunks of 0096) must be carried on every rebase.

## 6. Options for the console layer

**A. Port XNU `video_console.c` + `initialize_screen` + a km-style console tty wholesale, delete vt(4)**
- *Pros:* the exact XNU shape and semantics (gc_ VT100 text only in `-v`/`-s`), no VTs, and one well-understood state machine.
- *Cons:*
  - APSL code in the kernel (allowed).
  - XNU's emulator is a minimal VT100: `-s` shells lose xterm-ish features that teken offers.
  - Needs a new console tty with keyboard input (kbd/evdev → tty), and must rewire efifb/bcm2835_fbd/virtio_gpu/drm `linux_fb` off vt's backend API.
  - XLibre's FreeBSD VT code (`/dev/ttyvN`, `VT_ACTIVATE`, `KDSETMODE`) breaks without vt. Whether XLibre can run with no VT device at all was **not verified**.
  - Throws away the working NextBSD `video_console.c`.
- *Effort:* XL. *Risk:* high (console input in single-user, panic text, X compatibility).

**B. Reimplement in XNU shape: a NextBSD `gc` console (own code) replacing vt(4), reusing vt's renderer pieces (teken, `vt_fb` blitters, fonts) as a library under an XNU `gc_ops` table**
- *Pros:*
  - XNU topology: the PE owns the screen, and the text console exists only after `kPETextScreen`/text mode.
  - Keeps the BSD licence and teken's richer terminal.
  - Extends the existing `video_console.c` instead of replacing it.
  - Drivers call `PE_initialize_console_fb` directly.
- *Cons:* the same tty/keyboard/X-VT work as A. vt's renderer is entangled with `struct vt_device`/`vt_window`, so extracting it is real work.
- *Effort:* L–XL. *Risk:* medium-high.

**C. Keep vt(4) behind the XNU-shaped PE API (today's E19), but finish the XNU topology around it**
- *Changes:*
  - Drivers call PE ops directly, with vt only notified.
  - One window, VT switching locked (`kern.vt.suspendswitch`, maxwindows=1), matching the "WindowServer: no VT switching" rule.
  - Add an IOFramebuffer/IOBootFramebuffer node in the IORegistry, and make WindowServer's open of it send `kPEReleaseScreen` and its close send `kPEAcquireScreen` instead of KD_GRAPHICS/KD_TEXT.
  - Align BaseAddressChange semantics.
- *Pros:* incremental, low risk, keeps getty/`-s`/X working, and every step is shippable.
- *Cons:* vt(4) and its patch stack stay. Two "owners" of the screen remain conceptually, so this is XNU-shaped from the outside, not inside.
- *Effort:* M. *Risk:* low.

**D. Staged: C now, then demote vt(4) to a text renderer behind `gc_ops`, then remove VTs (recommended)**
1. *Stage 1 = C.* The IORegistry IOFramebuffer node and WindowServer release/acquire through it unblock #1059 and apps-windowserver#104.
2. *Stage 2.* `initialize_screen` installs a `gc_ops` table whose `paint_char`/`scroll`/`clear` call vt's renderer. vt's own flush and backend switching are no longer in the framebuffer-change path. Framebuffer drivers register with the PE (the IOFramebuffer analogue), not with `vt_allocate`.
3. *Stage 3.* Replace vt's window/tty layer with a single km-style `/dev/console` tty once XLibre/WindowServer no longer need `/dev/ttyvN`.
- *Pros:* the end state is the B/XNU shape, with risk taken one shippable step at a time, reusing NextBSD's existing XNU-named code.
- *Cons:* the longest calendar time, and an interim period with both layers.
- *Effort:* M + L + M. *Risk:* low → medium.

**Recommendation: D.**
- Do not port XNU's `video_console.c` wholesale. NextBSD already has an XNU-semantic reimplementation of its state machine, and XNU's gc_ VT100 text renderer is the weakest, least-needed part.
- What NextBSD lacks is XNU's **topology**: drivers → IOFramebuffer → `setConsoleInfo`, WindowServer open/close as release/acquire, and no VTs. That is IOKit and driver work (stages 1–2), not console-drawing work.
- Copy XNU *semantics* where they differ:
  - BaseAddressChange keeps the geometry;
  - Release keeps every pixel;
  - Acquire after Release does not restart the spinner (12 h re-acquire delay);
  - `kern.progressoptions`-style user steering.
- Keep Apple artwork out.

## Unverified / gaps
- Whether IOGraphics-600 matches current macOS behaviour (Apple stopped publishing IOGraphics).
- The pre-VM framebuffer mapping path on FreeBSD arm64 for a direct port.
- Whether XLibre runs with no vt(4) device.
- Hardware behaviour of patch 0098/drm 0009-0011 on real GPUs (the T460s and Pi results are recorded only in the tickets).
