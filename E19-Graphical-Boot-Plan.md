# E19: Graphical boot experience — plan (Darwin shape)

Epic: [nextbsd/nextbsd#542](https://github.com/nextbsd/nextbsd/issues/542).

**Status: implemented 2026-11-07. Every Phase 0–3 ticket is merged except the Gershwin package-list step (#616 U1/U5), which waits on nextbsd-pkg. Awaiting the maintainer's hardware tests.** User guide: [Boot Screen](https://github.com/nextbsd/nextbsd/wiki/Boot-Screen).

## Goal

A normal boot (not `-v`, not `-s`) is fully graphical, the way macOS boots:

- The loader paints the splash first: a solid background, the NextBSD cube centred, and a 12-spoke spinner.
- From the loader onward, the screen shows no text and not one black frame.
- The splash survives the GPU driver attaching. The console **repoints** to the new framebuffer instead of clearing.
- The splash ends only at one of two points:
  - **getty boots:** getty claims the console, the screen clears to black on purpose, and the login prompt appears.
  - **loginwindow boots:** the display server takes the screen with the splash still on it, and loginwindow draws over it.
- `boot -v` and `boot -s` give a plain text console, exactly as today. CI boots `-v`, so **CI passes as-is**.

There are two styles, from the [quiet-console mockups](https://pkgdemon.github.io/nextbsd-quiet-console-plan.html?v=20260704) §7:

| Style | Look | Used by |
|---|---|---|
| `black` (mockup 4) | black background, white spinner | getty boots: the regular nextbsd/nextbsd ISO and images, amd64 and Raspberry Pi |
| `grey` (mockup 2) | grey background, dark spinner | the Gershwin/loginwindow ISO, **amd64 only** |

The maintainer's direction: **do it the Darwin way and take whatever xnu offers.** FreeBSD's vt(4), gfx_fb and panic code stay only as plumbing underneath.

Five read-only audits sit behind this plan:

1. [The loader splash](E19-Audit-1-Loader-Splash): the boot.efi-shaped loader, the text choke point, the handoff record, and the CI contract.
2. [The kernel graphics console](E19-Audit-2-Kernel-Console): xnu's `PE_Video`, `PE_initialize_console` and `vc_progress`, checked against source, and their port into NextBSD's IOKit.
3. [DRM/KMS takeover, driver by driver](E19-Audit-3-DRM-Takeover): which GPUs can be truly zero-black and which can only redraw.
4. [getty and loginwindow handoff](E19-Audit-4-Getty-Loginwindow-Handoff): release triggers, Xlibre `-background none`, the Gershwin ISO wiring, and the style packages.
5. [The graphical panic screen](E19-Audit-5-Panic-Screen): the modern Darwin flow of panic log, auto-restart and "restarted because of a problem".

## How Darwin does it (verified in xnu-12377 and IOGraphics-600)

1. **One record describes the screen.** `PE_Video` holds base, geometry, `v_display` (graphics or text) and scale. The booter fills it; everything else reads it.
2. **The text console is off in graphics mode** (`gc_enable(FALSE)`). Nothing clears the screen in order to draw text.
3. **The kernel draws the spinner** (`vc_progress`). It spins only while the console is acquired in graphics mode.
4. **The handover never clears.**
   - IOBootNDRV is the "driverless" framebuffer built from `PE_Video`. The console has an owner from the first instant.
   - When the real driver starts, IOFramebuffer paints the boot image into the new VRAM. Only then does it swap the console record, atomically under the spinner's lock (`kPEReleaseScreen`, `kPEEnableScreen`, `kPERefreshBootGraphics`).
   - On Macs the GPU driver usually adopts the firmware mode, so the panel never blanks.
5. **The splash ends when someone takes the screen.**
   - WindowServer opening IOFramebuffer sends `kPEReleaseScreen`, which keeps the pixels.
   - A text console sends `kPETextScreen`.
   - Root not found shows the "no root" icon.
   - `-v` and `-s` set text mode from the booter.
6. **Panic.** Modern macOS saves the panic log, restarts by itself, and says "your computer restarted because of a problem". The old multilingual "You need to restart" bitmap was dropped in 10.8.

## Shape on NextBSD

```
 loader (boot.efi role)          kernel pexpert layer (in-kernel IOKit)           userland
 ─────────────────────           ──────────────────────────────────────           ────────
 v_display = GRAPHICS|TEXT  ──▶  PE_Video ◀─ cninit (EFI/VBE metadata; Pi: fbd)
 paints bg + cube + spinner      PE_initialize_console(op)  ops 1–9 = xnu values
 swallows all loader text        vc_progress spinner (callout, own spin lock)
 boot_video record + logo ─────▶ kernel copy of the splash (repaint source)
                                        ▲  BaseAddressChange / Disable / Enable
                                 vt(4) = text backend; vt_replace_backend reports
                                 efifb ──▶ drm fbdev (pre-filled, never blanked)
                                        │
                                 ReleaseScreen ◀── KD_GRAPHICS / first DRM master ◀── Xorg vt1 -background none
                                 TextScreen    ◀── TIOCSCTTY on the splash VT     ◀── getty (login_tty)
                                 text          ◀── mountroot/geli prompt, panic
```

## What the audits found that changes the picture

- **#272's diagnosis is partly wrong** (audits 2 and 3).
  - Aperture removal is a no-op on NextBSD: nothing registers an aperture, so efifb is never torn out. drm-kmod only *freezes* it with `FB_FLAG_NOWRITE`, which would also freeze a spinner.
  - The black frames are vt(4) habits, not hardware. `vt_fb_init` blanks, `vt_drmfb_init` blanks, base `virtio_gpu` allocates a zeroed buffer, and vt's first full redraw paints over the loader's pixels.
- **i915 (the T460s) already adopts the firmware mode** in drm-kmod 6.12: inherited state, unconditional fastset, BIOS framebuffer pinned at the same offset. Zero-black needs only console-glue patches. One `drm.debug` boot on the T460s confirms fastset.
- **The Raspberry Pi 5 has no loader and no UEFI** (`kernel8.img` is loaded directly). The kernel must paint the whole splash from a compiled-in image and compiled-in env.
  - The Pi *does* blank today: VideoCore6KMS autoloads and its bind cycles HDMI.
  - The fix is to defer that bind until something opens the display.
- **The splash can be dropped too early.** Upstream vt drops it on any first open of the tty. Both the ISO's `/init` (`exec >/dev/console`) and Xorg's ttyv0 probe would trip that. The release must key on `TIOCSCTTY` / `KD_GRAPHICS`, never on open.
- **Today LoginWindow runs Xorg with no VT argument.** X lands on ttyv1 and vt repaints to black before X starts. Adding `vt1 -background none` fixes this on modesetting + glamor at a matching mode.
- **The loader ships inside `NextBSD-freebsd-compat`** and is built by **nextbsd-freebsd-compat**, so loader C patches live there.
  - Today the stock `splash=` default probably prints "Loading splash ok" and ships the FreeBSD logo to the kernel on every UEFI boot. Retire it.
- **The loader reads `loader.conf.d` in unsorted directory order.** Exactly one file may set the style.
- **CI stays on today's path by construction.** QEMU's firmware lists the UART in ConOut, so "serial in ConOut ⇒ text" keeps the loader byte-identical. CI also boots `-v`. This is inferred from the banner reaching serial before `console=comconsole`; the first loader PR's CI log confirms it.
- **The Gershwin ISO's sources.** It is assembled from **pkgdemon/gershwin-desktop `main`** (`targets/nextbsd/`), but `GERSHWIN_BRANCH=dev` builds LoginWindow from **pkgdemon/gershwin-components `dev`** and LoginWindow.sh from pkgdemon/gershwin-system `dev`.
  - LoginWindow shows its panel *before* setting the root, and the root is "Abstract Blue", not the splash grey.
  - The gate's "more than 64 colours" test would pass on the splash itself.
  - The Gershwin `/init` has its own copy of the #599 console leak.
- **Panic drawing works today only on a vt-owned framebuffer.**
  - That covers efifb, the Pi fbd, and i915 fbdev at a getty prompt.
  - Under Xlibre nothing drawn through vt shows. drm-kmod's `drm_panic` is built but inert (the LinuxKPI `kmsg_dump` stub), and no driver has `get_scanout_buffer`.
- **Licensing.**
  - xnu's `video_console.c`, `pe_init.c` and the panic code are APSL 2.0: usable, but file-level copyleft and GPL-incompatible.
  - IOGraphics files carry APSL 1.1 headers.
  - Apple's spinner, logo and panic images are artwork and must never be copied.

## Decisions folded in

The maintainer's direction while this was groomed (2026-11-07):

- **The style is a loader variable, `bootsplash_style` = `black` | `grey`.** The kernel reads only the kenv value.
  - `loader.conf.d` stays the mechanism. It already carries `nextbsd.conf` and the ISO's `zz-live.conf`, and it works on both the live ISO (baked into the ISO's `/boot`) and disk images.
  - A Darwin-style Boot.plist doesn't fit the live CD. EFI NVRAM would persist on someone else's machine.
- **Base sets no style; unset means `black`.** This is the built-in default in the loader's Lua and in the kernel.
- **Two packages.**
  - **`NextBSD-bootloader`**: the loader split out of `NextBSD-freebsd-compat`, plus the splash assets. It is part of the core set.
  - **`NextBSD-bootloader-gershwin`**: depends on it and ships only `/boot/loader.conf.d/bootsplash.conf` with `bootsplash_style="grey"`.
  - The Gershwin ISO installs the second package, and `pkg delete` reverts to black. No path is shared, so there are no pkg conflicts.
  - On the Pi the bootloader package does nothing; the kernel's black default applies.
- **Gershwin testing happens in pkgdemon/gershwin-desktop `main`** (`targets/nextbsd/`), amd64 only. Later it moves to gershwin-desktop/gershwin-desktop `dev`, as small PRs and only when the maintainer asks.
  - Those PRs must not pull in upstream's FreeBSD pkg repo or D-Bus pieces.
- **The Pi uses the base ISO** with `black` and getty.

## Plan

### Phase 0: prerequisites (ready now)

- **nextbsd#599**: the ISO `/init` stops handing the console to launchd.
- **nextbsd-userland#494**: launchd owns the syslog sockets (the `login` line).
- **nextbsd-userland#495**: the launchd/libxpc shims stop printing to stderr.
- **nextbsd-kernel#371**: rescoped.
  - Item 1 (blank redraw at vt init) is **superseded** by K2's acquire-paint.
  - Items 2–4 become K5.
- **Measurements** (the maintainer runs these on hardware):
  - an i915 fastset log on the T460s (`drm.debug=0x4`);
  - whether NVIDIA's boot path leaves efifb scanning out;
  - whether arm64 QEMU/UTM has a GOP at all (the sources disagree).

### Phase 1: black splash from the loader to getty (amd64 VM and Pi)

| # | Ticket | Repo |
|---|---|---|
| K1 | pexpert console core: `pexpert.h` (`PE_Video`, ops 1–9 with xnu values), `iokit_platform.c` building `PE_state.video` at `cninit`, the graphics/text decision, and an `initialize_screen` state machine | nextbsd-kernel |
| K2 | `video_console`: the `vc_progress` spinner (3 alpha frames × 4 rotations, 12 steps a second, save-under, `v_flush`), the kernel splash copy plus a compiled-in cube, and the AcquireScreen paint | nextbsd-kernel |
| K7 | Pi: kernel-only splash entry (`bootsplash_style` in `rpi5.env`, `PE_Video` from `bcm2835_fbd`) | nextbsd-kernel |
| L1 | Loader boot-video mode: decide `v_display` once at entry; GRAPHICS swallows all loader text at `efi_cons_putchar` into a replay ring; Esc shows it; serial in ConOut, `-v`, `-s` or BIOS mean TEXT | nextbsd-freebsd-compat |
| L2 | Loader `gfx.fb_fill_rgb` (GOP VideoFill) and skip a redundant GOP SetMode | nextbsd-freebsd-compat |
| L3 | Loader splash painter (Lua): style table, centred cube at 1×/2×, spinner frame 0 | nextbsd-freebsd-compat |
| L4 | The `boot_video` handoff record (the `Boot_Video` shape plus splash geometry); the logo in `MODINFOMD_SPLASH`; drop "Loading splash ok" and the `splash=` trigger | nextbsd-freebsd-compat + nextbsd-kernel header |
| B1 | Split `NextBSD-bootloader` out of `NextBSD-freebsd-compat`; the base tarball and nextbsd-ci stay untouched | nextbsd-pkg |
| B2 | `NextBSD-bootloader-gershwin` (data only) | nextbsd-pkg |
| O1 | Base `nextbsd.conf`: `splash=""`, `shutdown_splash=""`, and a "never set `bootsplash_style` here" comment | nextbsd-overlays |

### Phase 2: survive the GPU driver attach

| # | Ticket | Repo |
|---|---|---|
| K3 | vt(4) as the backend. `vt_replace_backend` runs Disable → `vd_init` without blank → BaseAddressChange + repaint → postswitch (modeset) → Enable. `vt_deallocate` sends Disable and drops the pointer. Base `virtio_gpu` pre-fills | nextbsd-kernel |
| D1 | drm-kmod console contract: no blank in `vt_drmfb_init`, events by name (the `iokit_drm.c` pattern), `fb_info_print` only under `bootverbose` | nextbsd-kernel-extensions-graphics `graphics/drm-kmod-patches/` |
| D2 | Pre-fill the fbdev buffer before its first scanout; synchronous damage flush | same |
| D3 | The freeze becomes a Disable/Enable pair; i915 freezes only when it doesn't reuse the BIOS framebuffer | same |
| D4 | bochs: same-mode, `NOCLEARMEM` setmode | same (vendored `tiny/bochs.c`) |
| D5 | virtio-gpu first-frame handover (minimum 1–3 host frames black, then repaint) | same + nextbsd-kernel (`vtgpu`) |
| D6 | VideoCore6KMS defers its display bind until first open (Pi never blanks) | nextbsd-kernel-extensions-graphics |
| D7 *(dropped from E19)* | Deferred fbdev ("ADOPT"): the console stays on efifb until the first DRM master closes | same |
| — | Correct the cause text in #272 | nextbsd |

What each GPU can achieve (details in [audit 3](E19-Audit-3-DRM-Takeover)):

| GPU | Best achievable |
|---|---|
| i915 gen7+ | zero black |
| amdgpu APU with DCN ≥ 3.0 | zero black (spinner pauses 1–3 s) |
| amdgpu dGPU, older APUs | one blank, then an immediate redraw |
| radeon | must blank |
| NVIDIA | boot is zero-black; display-server start must blank |
| bochs | zero black |
| virtio-gpu | 1–3 frames |
| vboxvideo | immediate redraw |
| Pi (D6) | zero black |

### Phase 3: hand off to getty and loginwindow

| # | Ticket | Repo |
|---|---|---|
| K4 | Release triggers. `KD_GRAPHICS` on the splash VT or the first DRM master → `kPEReleaseScreen` (keep pixels, stop spinner). `TIOCSCTTY` on the splash VT → `kPETextScreen` (clear to black, reset the text buffer). A plain open never drops the splash. Serial getty / `boot_serial` → no splash | nextbsd-kernel + a drm-kmod patch |
| K5 | Text-drop and panic hooks (nextbsd-kernel#371 items 2–4 reworked): `PE_enter_text_console` before the mountroot/geli prompts; `PE_panic_console` in `vpanic` and in `trap_fatal` on amd64 **and arm64**; muted `uprintf` dropped | nextbsd-kernel (update #371) |
| K6 *(optional)* | An `IOFramebuffer` console entry in the IORegistry (`ioreg -c IOFramebuffer`) | nextbsd-kernel |
| U1 | `targets/nextbsd/pkglist.txt` lists `NextBSD-bootloader-gershwin` | **pkgdemon/gershwin-desktop `main`** |
| U2 | Gate: don't mistake the splash for the greeter | **pkgdemon/gershwin-desktop `main`** |
| U3 | `build.sh` comment fix (`org.nextbsd.getty`; no VT getty while loginwindow is loaded) | **pkgdemon/gershwin-desktop `main`** |
| U4 | Gershwin `/init`: gate `[init]` output with `vlog`, and apply the #599 stdio fix | **pkgdemon/gershwin-desktop `main`** |
| U5 | *(folded into G2)* | — |
| G1 | LoginWindow runs `Xorg … vt1 -background none -nolisten tcp` on NextBSD | pkgdemon/gershwin-components (branch: open question B) |
| G2 | LoginWindow on NextBSD paints the root solid `#5F6770` before showing the panel, never the desktop picture at the greeter (exact match with the splash) | same |
| S1 *(optional)* | A shutdown splash | nextbsd-userland + kernel |

### Phase 4: graphical panic — MOVED to its own epic, [nextbsd#620](https://github.com/nextbsd/nextbsd/issues/620) (E35, audit pending)

| # | Ticket | Repo |
|---|---|---|
| PU-1 | Panic policy (non-verbose boots only; `debug=0x100` / `kern.panic_ui=0` force text); `panicui_claim` in traps and `vpanic`; quiet auto-restart | nextbsd-kernel |
| PU-2 | NextBSD panic artwork (multilingual, 1×/2×) plus a PNG→RLE tool | nextbsd-kernel |
| PU-3 | `kern_panicui.c` renderer, vt provider, and a `kern.panicui.test` sysctl | nextbsd-kernel |
| PU-4 | drm_panic plane registration without `kmsg_dump` | drm-kmod-patches |
| PU-5 / PU-6 *(large, maybe E12)* | i915 / amdgpu `get_scanout_buffer` backports (a panic under Xlibre shows the image) | drm-kmod-patches |
| PP-1…PP-4 *(optional chain)* | `org.nextbsd.panic-info` EFI variable written before drawing; `kern.previous_panic`; `org.nextbsd.DumpPanic` report; the "restarted because of a problem" notice on getty and in loginwindow; Pi fallback | nextbsd-kernel, nextbsd-userland |

## Where the audits disagreed, and what this plan picks

- **When the splash ends for getty.**
  - Audit 2 used `vtterm_opened`. Audit 4 showed that both `/init` and Xorg's probe open ttyv0 first.
  - → `TIOCSCTTY` on the splash VT (K4).
- **Kenv unset.**
  - Audit 2 offered "unset = text". The package design needs "unset = black".
  - → black. CI is unaffected because it boots `-v` and its ConOut lists the serial port.
- **Where the splash image comes from.**
  - The loader paints from the PNG. The kernel keeps a copy, from the loader's `MODINFOMD_SPLASH` or compiled in.
  - → Both are generated from **one source asset**, so they are pixel-identical. The compiled-in copy is mandatory for the Pi and BIOS.
- **drm-kmod source.** The build pins `freebsd/drm-kmod` tag `drm_v6.12.85_3` (`build.yml:90`).
  - → Patches go in `drm-kmod-patches/` (audit 3), not into the unused `nextbsd/drm-kmod` fork.
- **#371 item 1.**
  - → Superseded by the K2 acquire-paint. It must not become a forced blank redraw.

## Decisions (maintainer, 2026-11-07)

1. **Licence: not a blocker; port from xnu where it helps.**
   - NextBSD does ship GPL kernel modules. In nextbsd-kernel-extensions-graphics, vc4 and v3d are GPL-2.0-only and bochs is GPL-2.0-or-later, alongside drm-kmod's MIT/GPL mix.
   - The only rule: APSL code lives in nextbsd-kernel (the kernel proper, which already carries APSL files) and is never copied into a GPL kext.
   - drm.ko already reaches the kernel through by-name eventhandlers (the `iokit_drm.c` contract), so the GPL kexts never link the APSL code.
   - Apple's images (spinner, logo, panic art) are still never copied.
2. **The grey matches Gershwin's loginwindow.** The exact colour is open question A.
3. **All Gershwin and component work goes in the maintainer's prototype forks only:** pkgdemon/gershwin-desktop, pkgdemon/gershwin-components and so on. No upstream PRs. The branch for components is open question B.
4. **A hang spins forever,** as on Darwin. `-v` is the diagnostic path.
5. **No keypress ever drops the splash.**
   - Base ISO and images: the only drop to the console is getty starting (TextScreen, clear to black).
   - Gershwin: the splash **never** goes to a console. It ends only when the display server takes the screen.
   - **Amended 2026-11-07 (third round):** the startup keys held at power-on are the exception, as on a Mac. Command-V (Windows-V on a PC keyboard) or V boots verbose, Command-S or S boots single-user, and Esc stops at the loader prompt. The loader reads them once at entry, before the splash is drawn, so the keys choose a text boot instead of dropping a running splash ([compat#85](https://github.com/nextbsd/nextbsd-freebsd-compat/issues/85), patch 0015).
6. **No splash when a serial console is attached** (UART in ConOut, `comconsole`, or `boot_serial`). This also keeps CI on today's path.
   - **BIOS and i386 are out of scope.** There is no i386 image and BIOS boots stay plain text, with no extra work.
7. **The panic screen (Phase 4, nextbsd#410) moved to its own epic, E35 (nextbsd#620),** until it gets its own audit and plan. [Audit 5](E19-Audit-5-Panic-Screen) is kept as input for that. E19 focuses on the graphical boot. Only the panic *hooks* in K5 stay, so a panic still drops the splash to text.

## Decisions (maintainer, 2026-11-07, second round)

- **Component branch:** LoginWindow work (G1/G2) lands on **pkgdemon/gershwin-components `dev`**, the branch the ISO builds.
- **AMD:** the 1–3 s spinner pause is acceptable *only* on amdgpu. Everywhere else the spinner keeps moving.
- **The hard requirement is no flicker:** never a black flash on screen. Where hardware forces one, it is listed below so it can be measured and attacked, not hidden.

## Still open

- **Grey = `#5F6770`, decided.** This is the solid colour LoginWindow paints over the whole screen at the greeter.
  - Source: the `desktopinfo.backcolor` (0.372, 0.403, 0.439) in gershwin-system's `org.gnustep.Workspace.plist`.
  - It is drawn by `renderDesktopBackground` (`LoginWindow.m:819-840`, pkgdemon/gershwin-components `dev`) as a 1×1 root pixmap. `XAllocColor` on TrueColor gives exactly `5F 67 70`.
  - **The transition must be an exact match.** The splash background, X's inherited frame and LoginWindow's root are the same pixels. At handoff only the cube and spinner go away, and the 400×370 login panel (`#F2F2F2`) appears, as on macOS.
  - G2 therefore becomes: on NextBSD, LoginWindow sets the root to this solid colour **before** the panel is shown, and never puts the desktop picture behind the greeter.
  - Both sides use the colour as 8-bit integers, so no rounding can drift. The plist value and the loader/kernel `grey` style must change together.

- **Where the hardware still forces a flash** (from [audit 3](E19-Audit-3-DRM-Takeover)):
  - **virtio-gpu VMs:** the spec-mandated device reset costs 1–3 host frames.
  - **Older AMD APUs and discrete AMD, and radeon:** a full modeset.
  - **NVIDIA:** once, when X starts and the NVKMS modeset runs.
  - Intel, newer AMD APUs, bochs, the Pi (after D6), and the boot phase on NVIDIA can be flash-free.

## Filed (2026-11-07)

All are sub-issues of [nextbsd#542](https://github.com/nextbsd/nextbsd/issues/542).

| Plan id | Ticket |
|---|---|
| K1 pexpert core | nextbsd/nextbsd-kernel#407 |
| K2 vc_progress spinner + splash painter | nextbsd/nextbsd-kernel#408 |
| K3 vt repoint without clearing | nextbsd/nextbsd-kernel#409 |
| K4 release triggers | nextbsd/nextbsd-kernel#410 |
| K5 text drop + panic hooks | nextbsd/nextbsd-kernel#371 (rescoped) |
| K7 Pi kernel-only splash | nextbsd/nextbsd-kernel#411 |
| L1–L4 loader | nextbsd/nextbsd-freebsd-compat#77, #78, #79, #80 |
| B1 `NextBSD-bootloader` | nextbsd/nextbsd-pkg#44 |
| B2 `NextBSD-bootloader-gershwin` | nextbsd/nextbsd-pkg#45 |
| O1 overlays | nextbsd/nextbsd-overlays#33 |
| D1–D4, D6 drm-kmod / drivers | nextbsd/nextbsd-kernel-extensions-graphics#110–#114 |
| DRM tracking (corrected cause) | nextbsd/nextbsd#272 (rescoped) |
| POC fork: U1–U5 Gershwin ISO (pkgdemon/gershwin-desktop `main`, gershwin-developer `dev`) | nextbsd/nextbsd#616 |
| POC fork: G1–G2 LoginWindow (pkgdemon/gershwin-components `dev`) | nextbsd/nextbsd#617 |
| Gershwin backport of #616 (gershwin-desktop + gershwin-developer `dev`) | nextbsd/nextbsd#618 (blocked by #616) |
| Gershwin backport of #617 (gershwin-components `dev`) | nextbsd/nextbsd#619 (blocked by #617) |
| Phase 4 panic | moved to E35 nextbsd/nextbsd#620 (with #410) |
| Prerequisites | nextbsd/nextbsd#599, nextbsd-userland#494, #495 |

D5 (virtio-gpu) and D7 (deferred fbdev) are not filed. **The first target is the drivers that can be flash-free now:** i915, amdgpu with DCN ≥ 3.0, bochs, the Pi, and the boot phase on NVIDIA. virtio-gpu, older AMD, radeon, NVIDIA at X start and vboxvideo get their own follow-up tickets after the maintainer has booted Intel and tested natively.
