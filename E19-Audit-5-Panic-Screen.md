# E19 audit 5 of 5: friendly graphical kernel panic (nextbsd#410)

> Audit for the [E19 graphical boot plan](E19-Graphical-Boot-Plan), 2026-11-07. Read-only research: nothing was changed, commented on or triggered. Where this audit disagrees with another, the plan page records which one wins.

Audit date 2026-11-07. Read-only. Repos were cloned under `.../e19/5-panic/`: `freebsd-src` (`releng/15.1`, sparse), `nextbsd-kernel`, `drm-kmod` (fork, Linux 6.13 base), `nextbsd-userland`, `nextbsd`, `nextbsd-overlays`. xnu files were fetched through `gh api` from apple-oss-distributions/xnu into `xnu/`. **V** marks a claim I checked in the code. **I** marks an inference or something recalled from memory.

## Summary
1. As directed, modern Darwin behaviour is the primary design: save the panic log to `org.nextbsd.panic-info`, restart automatically, then show "restarted because of a problem" on the next boot. The image appears only in the window between the panic and the reset, with the log saved before drawing, as xnu did.
2. Drawing is reliable only on a vt-owned framebuffer. Under Xlibre, nothing drawn through vt is visible. drm-kmod's `drm_panic` is built but inert (V).
3. There is no NVRAM, crash reporter or savecore support, and no dump device is configured (V). Log persistence is therefore a separate optional chain.
4. #371 item 3 fits in: keep the unmute, and have vt drop kernel text once the panic UI has claimed the display.
5. APSL: reimplement rather than port. Never ship Apple's panic artwork.

## Darwin reference
**10.2 to 10.7 panic dialog.** Checked in xnu-1504.15.3 (10.6) and xnu-1699 (10.7). The 10.2 start date is I.
- `osfmk/console/panic_dialog.c` `draw_panic_dialog()` (line 178) blits a pre-rendered 8-bit CLUT RLE image. `panic_image.c` holds a 460x285 image with 20 reserved info lines. The only things drawn on top are digit glyphs for the version, KDP MAC and IP (lines 184-371).
- The multilingual "You need to restart your computer" wording is baked into the bitmap. The exact language list is I.
- `panic_ui/` tooling (`genimage`, `qtif2kraw`) is PowerPC-only according to its README.
- `bsd/kern/kern_panicinfo.c` provides `KERN_PANICINFO_IMAGE` (a loadable image) and `KERN_PANICINFO_TEST` (show the image without panicking).
- Flow in `osfmk/i386/AT386/model_dep.c` `Debugger()` (745-840): print the backtrace, then `packA()` + `PESavePanicInfo()` to save to NVRAM (762-815), then `draw_panic_dialog()` only if `!PE_reboot_on_panic()` (822), then reboot or halt.
- `debug` boot-arg flags (`debug.h:136-151`, parsed at model_dep.c:170-176): DB_HALT 0x1, DB_PRT 0x2 (serial), DB_LOG_PI_SCRN 0x100 (text instead of the dialog), DB_KERN_DUMP_ON_PANIC 0x400. `nvram_paniclog` defaults to on (180).
- `IODTNVRAM` exposes the log as `aapl,panic-info`. Userland cannot write it (IONVRAM.cpp:317-318, 380-381), and the save is at 554 and 671-676.

**Modern behaviour.** Checked: panic_dialog.c is gone from xnu-2050 (10.8) onward, and `DB_LOG_PI_SCRN` is marked "obsolete" in xnu-12377 `debug.h:587`.
- The machine restarts automatically. On Intel, the boot loader then shows a multilingual "Your computer restarted because of a problem" message (I), and after login a dialog offers Report… (I).
- The log is structured: `macos_panic_header` 'DEED' with stackshot and coredump flags (`debug.h:451-475`). Intel saves it to NVRAM (IOPlatformExpert.cpp:1124-1134). Apple Silicon keeps it in a DRAM panic region, 'FUNK' (406-417).
- After reboot, `DumpPanic` reads it (named in debug.h:469) and writes a `.panic` report.

**Recommendation.** Copy the modern flow as primary, because it still works where the kernel cannot draw (Xlibre on NVIDIA, or i915 before a backport). Keep the save-then-draw order, baked multilingual pixels, and `-v` meaning text.

**APSL.** The files use the `APPLE_OSREFERENCE_LICENSE_HEADER` (APSL 2.0 plus a clause against creating unlicensed copies of an Apple OS). This is file-level copyleft, compatible with NextBSD, and there is precedent: 111 files in nextbsd-kernel. Reimplement anyway: the code is tiny and obsolete, and only the design ideas are worth taking. The image in `panic_image.c` is Apple artwork; do not ship it. Any verbatim xnu copy must stay a separate APSL file with its header.

## Findings with citations (V unless marked)
- **vpanic** (`kern_shutdown.c:891-975`):
  - Stops the other CPUs (917-922), sets `RB_DUMP` (932-937), unmutes (940-941), calls `cngrab` and prints (942-946).
  - Calls `kdb_backtrace` (958) and `kdb_enter` (960-961), then `kern_reboot` (974).
  - NEXTBSD is just GENERIC here (`config/NEXTBSD:1`). GENERIC has `KDB`/`KDB_TRACE` but no DDB (`GENERIC:97-98`; DDB only in `std.debug:6`). With no backend, `kdb_enter` does nothing (`subr_kdb.c:548-557`), so panics always go straight to reboot.
- **Reboot and dump:**
  - `kern_reboot` calls `doadump` (518-519) and `shutdown_final` (527).
  - `shutdown_panic` (664-693) prints "Automatic reboot in N seconds - press a key…". `panic_reboot_wait_time` defaults to 15 (104-110).
  - Patch 0084 adds a file-backed dumper, but nothing configures `dumpon`. The dump header has `panicstring[175]` (`kerneldump.h:100`).
- **Mute:**
  - Muted printf still reaches the message buffer (`subr_prf.c:419-430, 437-449, 511-514`). `cnputc`, `cngetc` and `cncheckc` drop while muted (`kern_cons.c:528, 445, 461`).
  - Patch 0062 mutes from `cninit`. `boot_mutemsgs="YES"` is set in `nextbsd-overlays/rootfs/boot/loader.conf.d/nextbsd.conf`.
- **Trap dump:**
  - amd64 `trap_diag` prints (`trap.c:955`) before `panic()` in `trap_fatal` (1011-1029).
  - arm64 does the same at `trap.c:395-396`, but #371 item 3 covers amd64 only.
- **Hook point:** in `vpanic`, after the backtrace and kdb and before `kern_reboot`, i.e. between 961 and 974.
- **EFI runtime calls at panic time:**
  - `efi_enter` takes locks (`efirt.c:300-320`), but mutexes are no-ops once the scheduler is stopped (`kern_mutex.c:383, 447`).
  - Precedent: `efi_shutdown_final` already calls `efi_reset_system` on the panic path (`efirt.c:161-171`).
- **Message buffer:** it survives a warm reboot only on a best-effort basis (`subr_msgbuf.c:84-100`).
- **vt during a panic:**
  - `vtterm_cngrab` → `vt_window_switch` → `vd_postswitch` (`vt_core.c:2079-2095, 600-608`). Output after the panic clears the splash (1653-1667).
  - `vtterm_splash` refuses to draw after a panic (1686), needs `RB_MUTE` (1689), and gets its image from loader metadata (1692; loader side in `gfx_fb.c:3101-3147`).
  - The `vt_fb` primitives write straight to framebuffer memory, which is safe in panic context (`vt_fb.c:71-103`; efifb at `efifb.c:57-61`).
- **DRM:**
  - `vt_drmfb_postswitch` (239-275) calls `fb_debug_enter`, and `drm_fb_helper_debug_enter` skips atomic drivers (`drm_fb_helper.c:164`). Under Xlibre on i915 or amdgpu, nothing is restored and anything drawn goes into a buffer that is not on screen.
  - At a getty prompt the fbdev buffer is the scanout, and damage is flushed synchronously during a panic (660-663).
- **drm_panic in drm-kmod:**
  - It is built (`kconfig.mk:12-15`, `drm/Makefile:133-134`; licence GPL-2.0 or MIT).
  - It never runs: `drm_panic_register` (1018-1041) goes through `kmsg_dump_register`, which the LinuxKPI stub returns `-EINVAL` for (`linuxkpi/.../kmsg_dump.h:80-85`).
  - No driver implements `get_scanout_buffer`. When it does work, `draw_panic_plane` (919-938) draws straight into the plane's current scanout buffer.
  - Upstream Linux driver support by version is I: i915 around 6.16, amdgpu around 6.12-6.15. NVIDIA's proprietary driver has none (I).
- **Userland:**
  - No NVRAM: `PrivateLib_freebsd.c:183-190`, and `nvram(8)` is referenced in launchctl.c:4307 but not built.
  - No crash reporter. The README reserves `/Local/Library/Logs/CrashReporter` (:90).
  - The Pi has no loader: the firmware boots `kernel8.img` directly (`build.sh:764-767`).

## Proposed design
**When the panic screen is used.**
- Only on a boot muted by `boot_mutemsgs`, and not with `-v`, `-s` or `-a`.
- `debug & 0x100` or `kern.panic_ui=0` forces text.
- CI boots `-v`, so CI output is unchanged.

**Panic sequence.**
1. Keep the existing unmute, plus #371's unmute in `trap_fatal` and its arm64 equivalent. Serial and the message buffer get the full text, like Darwin's DB_PRT.
2. `panicui_claim()`, called before `trap_diag` and at the top of `vpanic`. vt then drops kernel output to the screen.
3. Save the log (see the persistence section).
4. Draw the image using the best available framebuffer.
5. Run `doadump`.
6. Restart automatically after `kern.panicui.reboot_wait_time` (default 5 s), with no "press a key" text.

**Framebuffers to draw on.**
- **P1, the vt console:** efifb, simplefb, vbefb, the Pi's bcm2835_fbd, and the DRM console (vt_drmfb) when the screen is not in graphics mode. It uses `vd_blank` and `vd_bitblt_argb`.
- **P2, the DRM scanout:** drm-kmod registers it through `get_scanout_buffer`/`panic_flush` (bypassing kmsg_dump) and draws the NextBSD image.
- P2 wins when it is available, then P1, otherwise nothing is drawn. Without P2, a panic under Xlibre leaves the frame frozen, then auto-restarts and shows the notice.

**The image.**
- Compiled into the kernel. The Pi has no loader, and the image must work after the GPU driver attaches.
- New NextBSD multilingual art, stored as RLE-compressed 8-bit indexed data in 1x and 2x copies. Use 2x on screens at least 1600 px tall.
- Blits to 16, 24 and 32 bpp.
- A host tool converts PNG to C, and an optional `kern.panicui.test` sysctl draws it without panicking.

**Saving the log.**
- Panic buffer: the message-buffer text from the claim onward, behind a NextBSD header (magic, flags, CRC), packed to at most about 4 KiB.
- Storage: one EFI variable, `org.nextbsd.panic-info`, under a new NextBSD GUID.
- At the next boot it appears as `kern.previous_panic` and is deleted only after userland acknowledges it.
- BIOS and Pi fallback: the previous boot's message buffer, or the dump file.
- `org.nextbsd.DumpPanic` writes the `.panic` report.
- getty boots show a one-line notice. loginwindow boots show a dialog after login.
- Optional amd64 loader notice at boot.

## Proposed tickets
For every ticket, existing CI passes as-is and no tests are added. Kernel work is carried as NextBSD patches.

| ID | Repo | Scope | Done when | Deps |
|---|---|---|---|---|
| PU-1 | nextbsd-kernel | Policy predicate; `panicui_claim` in amd64/arm64 traps and `vpanic`; vt drops kernel text while claimed; #371 item 3 folded in plus arm64; quiet auto-reboot under the UI | Non-verbose amd64 VM panic: no text on screen, full text on serial, auto reboot; `-v` unchanged | none (or after #371) |
| PU-2 | nextbsd-kernel | Panic artwork (1x/2x, multilingual, theme) + PNG→RLE C tool + generated `panic_image.c` | Assets committed, kernel grows ≤ ~150 KiB, user approves art | user's wording/theme |
| PU-3 | nextbsd-kernel | `kern_panicui.c` renderer, provider registry, vt (P1) provider, `vpanic` hook, `kern.panicui.test` | Image shows and auto-reboots on amd64 efifb VM, T460s getty (i915 fbdev), Pi 500+, and the ISO before Xlibre | PU-1, PU-2, E19 spinner ticket |
| PU-4 | drm-kmod | Under `__FreeBSD__`, drm_panic registers planes as P2 providers (no kmsg_dump) and calls the NextBSD renderer | Builds and loads with no behaviour change; KPI resolves | PU-3 |
| PU-5 | drm-kmod | Backport i915 `get_scanout_buffer`/`panic_flush` (about Linux 6.16, tiled framebuffers) | Panic under Xlibre on the T460s shows the image | PU-4 (large; could go to E12) |
| PU-6 | drm-kmod | Backport amdgpu DCE + DC panic hooks | Same on an AMD box | PU-4 (optional) |
| PP-1 | nextbsd-kernel *(optional chain)* | Panic log buffer + header + packing; `efi_var_set` before drawing; `kern.previous_panic` with acknowledge; new NextBSD GUID | UEFI VM: panic → reboot → sysctl shows the log; clean reboot shows nothing; BIOS unaffected | PU-1 |
| PP-2 | nextbsd-userland | `org.nextbsd.DumpPanic` launchd one-shot → `.panic` report, acknowledges, posts `org.nextbsd.panic.reported` | Report exists after a panic and the variable is cleared | PP-1 |
| PP-3 | nextbsd-userland (+ GUI agent repo) | getty notice; loginwindow dialog via per-user LaunchAgent; optional amd64 loader notice | Shown once after a panic, never after a clean reboot | PP-2 (+ splash ticket for the loader) |
| PP-4 | nextbsd-kernel | Pi: check whether the message buffer survives a watchdog reset, else use the dump file (overlaps nextbsd-kernel#225) | User confirms `kern.previous_panic` on the Pi 500+ | PP-1 |

## Open questions for the user
1. Auto-restart (modern Darwin) with the image shown about 5 s, or the classic halt with "You need to restart"? I recommend auto-restart.
2. During the panic screen, should a keypress reveal the text, or be ignored as on Darwin?
3. Wording, languages and theme: one image, or a black theme for getty and a grey one for the ISO?
4. Is the i915 backport (PU-5) in E19 scope, or is a frozen frame plus restart and notice enough for now?
5. Report location: `/Local/Library/Logs/DiagnosticReports` (Darwin's name) or the README's `/Local/Library/Logs/CrashReporter`?
6. Should the Darwin `debug=0x100` boot-arg be the user-facing switch, or only a NextBSD sysctl?
7. Full panic text on the serial console during a non-verbose boot: confirm that's wanted.

## Risks
- **Firmware SetVariable at panic time.** Some firmware faults or bricks when NVRAM fills (Linux efi-pstore and Samsung laptops). Mitigations: one small variable overwritten in place, fault handling left on, and a `kern.panicui.nvram=0` kill switch.
- **vt_drmfb's draw path in panic context.** It goes through fb-helper code whose locks become no-ops once the scheduler stops. Tiled scanouts (i915 with glamor) make the backport hard.
- **NVIDIA proprietary** cannot be drawn on.
- **Spinner tearing.** Cosmetic only, because the UI repaints the whole background.
- **Kernel size.** Roughly 50-150 KiB.
- **Hidden diagnostics.** A muted screen hides panics from anyone debugging without serial. Mitigated by the `-v` and `debug` text paths, the saved log, and question 2.
- **APSL.** Covered by reimplementing; Apple's art is never shipped.
- **Uncertain from memory (verify before ticketing):** the 10.2 start date and language list of the old dialog, the wording of the modern boot-loader message and Report dialog, and the Linux versions in which i915 and amdgpu gained drm_panic support.
