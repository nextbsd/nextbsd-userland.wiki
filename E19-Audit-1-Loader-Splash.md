# E19 audit 1/5: the loader splash (Darwin model)

> Audit for the [E19 graphical boot plan](E19-Graphical-Boot-Plan), 2026-11-07. Read-only research: nothing was changed, commented on or triggered. Where this audit disagrees with another, the plan page records which one wins.

Base: `nextbsd/freebsd-src` branch `releng/15.1` (shallow clone, read 2026-11-07). Other repos: `nextbsd-kernel`, `nextbsd-overlays`, `nextbsd`, `nextbsd-ci`, `nextbsd-pkg` and `nextbsd-freebsd-compat`, all at their default-branch HEAD. All paths below are relative to those clones. **[V]** means I read the code. **[I]** means I inferred it. **[D]** means it comes from memory of Darwin, with no source checked here.

Per the coordinator's directive, **the design follows Darwin's boot.efi → xnu model**. FreeBSD's gfx_fb and preload metadata are only the plumbing used to build it.

## Summary
1. The loader takes on boot.efi's role. At entry it picks **v_display = GRAPHICS or TEXT** and acts on that one bit. GRAPHICS paints the background colour and the centred logo, and no loader text reaches the screen. TEXT is today's loader, byte for byte (`-v`, `-s`, a held key, serial in ConOut, no GOP, BIOS).
2. CI is safe by construction. CI's firmware ConOut includes the serial port, so the loader already runs in its "serial/multiple" text path (`efi_console.c:1203`). The rule "serial in ConOut ⇒ TEXT" keeps the CI stream unchanged, and the harness needs no edit.
3. The handoff is a NextBSD `boot_video` metadata record in Darwin's `Boot_Video` shape: base, width, height, rowBytes, depth, v_display, plus background colour, logo rect and spinner rect. The decoded logo itself rides in FreeBSD's existing `MODINFOMD_SPLASH` payload, so the kernel can repaint it after the DRM repoint.
4. **Correction to the brief:** the loader (`loader.efi`, `/boot/lua`) is built by **nextbsd-freebsd-compat**'s buildworld, not by nextbsd-kernel. Stand patches therefore belong in `nextbsd-freebsd-compat/patches/`. No NextBSD repo patches `stand/` today.
5. The Raspberry Pi 5 has **no loader and no UEFI**, so it gets no loader splash. Its splash has to start in the kernel, from compiled-in env plus an embedded logo. BIOS (VBE) should be TEXT-only.

## Findings

### F1. What the FreeBSD loader can already draw [V]
- PNG decode and blit: `gfx_fb_putimage()` at `stand/common/gfx_fb.c:1798`. It needs RGBA (`PNG_TRUECOLOR_ALPHA`, `:1822`), can bilinear-scale (`:1951-2026`), alpha-blends onto the existing pixels (`bitmap_cpy`, `:1384-1407`), and is a no-op on a text framebuffer (`:1816`).
- Lua bindings: `gfx.fb_putimage`, `fb_drawrect`, `fb_line`, `fb_bezier`, `fb_setpixel`, `term_putimage` and `term_drawrect` (`stand/liblua/gfx_utils.c:225-235`).
- **Gap: there is no RGB fill.** `gfx_fb_drawrect()` paints in the current teken foreground colour (`gfx_fb.c:1558`, through `gfx_fb_getcolor` `:1509-1526`), which is a 16-entry ANSI palette, so an exact grey can't be drawn. Scaling a PNG to full screen would allocate a `w*h*4` buffer (`:1930`), about 33 MB at 4K, and the EFI loader heap is 64 MB (`stand/efi/loader/efi_main.c:96`). A 1×1 PNG doesn't work either: scaling reads `offset_x+1` (`:1975,1991`), which runs past the end of the image. A tiny C binding that does a GOP `VideoFill` (as `gfx_fb.c:1561` already does) is the right primitive.
- `loader_logo` and `loader_brand` draw only inside the beastie menu (`stand/lua/drawer.lua:364-437`). NextBSD ships `beastie_disable="YES"` (`nextbsd-overlays/rootfs/boot/loader.conf.d/nextbsd.conf`), so the menu never runs (`stand/lua/loader.lua:52-59`). They are irrelevant here.
- The display mode is set to the panel's native resolution by `efi-autoresizecons` (`loader.lua:42-44` → `gop_autoresize`, `stand/efi/loader/framebuffer.c:767-806`). That runs **after** `config.load()` (`loader.lua:40`). `gop->SetMode` (`:796`) clears to black and is called even when the best mode equals the current one. **Anything painted before `loader.lua:43` is wiped.**
- EDID physical size → PPI already exists (`gfx_get_ppi`, `gfx_fb.c:2098`). It can choose between 1× and 2× logo assets, which is Darwin's UIScale.

### F2. An existing FreeBSD splash path, and why it isn't the design [V]
- `/boot/defaults/loader.conf:31-32` sets `splash="/boot/images/freebsd-logo-rev.png"` and `shutdown_splash=` **by default**.
- On every EFI boot, `bi_load` calls `build_splash_module()` (`stand/efi/loader/bootinfo.c:416,421`, inside `#ifdef EFI`). That function decodes the PNG and copies `struct splash_info{w,h,depth}` plus the raw RGBA into kernel memory as `MODINFOMD_SPLASH` / `MODINFOMD_SHTDWNSPLASH` (`gfx_fb.c:3101-3156`; `sys/sys/splash.h:13-17`; `sys/sys/linker.h:261-262`). It also prints `"Loading splash ok"` (`gfx_fb.c:3145,3150`).
  - [I] If the PNG exists on NextBSD (stand/images installs it, and it comes in through the compat world), every UEFI boot today prints those lines and ships the FreeBSD logo to the kernel. Neither is wanted.
- Kernel consumer: `vtterm_splash()` (`sys/dev/vt/vt_core.c:1678-1724`). It blits the image centred with **no background fill** and only when `boothowto & RB_MUTE` (`:1689`). It is called at `cnprobe` (`:1929-1933`) and **repainted after a vt backend switch** (`vt_allocate`, `:3351-3353`), which is the DRM repoint hook. It is removed on the first `cngetc` (`:1949-1956`).
  - `vt_fb_init` clears the screen to black first (`sys/dev/vt/hw/fb/vt_fb.c:546-553`): one black frame in the kernel, which belongs to the kernel audit.
  - `DEV_SPLASH`: amd64 GENERIC has `device splash` (`sys/amd64/conf/GENERIC:203`). arm64 GENERIC does not, and NEXTBSD just does `include GENERIC` (`nextbsd-kernel/config/NEXTBSD:1`).
- NextBSD deliberately avoids `RB_MUTE` because it turns on this splash (`nextbsd-kernel/patches/0062-kern_cons-mute-from-cninit-for-boot_mutemsgs.patch`, commit message).
  - `vtterm_splash` gates on `RB_MUTE` alone, not on `RB_VERBOSE`, so `boot_mute` + `-v` would still draw a splash. **Gate on v_display instead.**
- Conclusion: **reuse** the `MODINFOMD_SPLASH` payload format. **Replace** its trigger (the `splash=` env, `RB_MUTE`) and its lack of geometry and background.

### F3. Where the loader's text comes from, and a single choke point [V]
In order of appearance on a NextBSD UEFI boot:
- `main.c:1356-1410` prints the banner. This is **before** loader.conf has been read.
- `"Reading loader env vars"` (`main.c:1125`) and `"Setting currdev"` (`main.c:216,285`).
- Lua prints `"Loading kernel..."` and `"Loading configured modules..."` (`stand/lua/config.lua:55-56,854,860`). The ELF loader prints `text=0x… data=0x… syms=[…]` (`stand/common/load_elf.c:643-647,772-798`; gated by `module_verbose`, `stand/common/console.c:42-45`).
- autoboot prints `"Hit [Enter]…"` and `"Booting [..] in N seconds"` (`stand/common/boot.c:216,243,254`). This path is taken because `beastie_disable=YES`.
- `bi_load` prints `"EFI framebuffer information"` (`stand/efi/loader/bootinfo.c:199-207`) and the splash lines (F2).
- `"copying staging tramp"` and `"Start @"` (`stand/efi/loader/arch/amd64/elf64_freebsd.c:174-177`).

All of it goes through `printf → efi_cons_putchar` (`stand/efi/libefi/efi_console.c:1195-1209`). With no serial in ConOut it feeds teken, which draws on the GOP. With serial or multiple consoles it goes to ConOut `OutputString`. **That one function is where GRAPHICS mode can drop or buffer all loader text.** Input is separate, so key detection still works.

### F4. The CI contract [V]
- CI runs QEMU with `-display none -serial stdio` (`nextbsd-ci/harness/spawn.exp.inc:38-40`). A GOP **is** present: q35 has VGA plus virtio-gpu, and arm64 virt has virtio-gpu (`harness/qemu-arch.sh:61-70,89-98`).
- The harness needs this loader text on serial:
  - one of `Hit \[Enter\]`, `Booting`, the EFI banner `[A-Za-z]*BSD/… EFI`, or `Loading /boot/loader`, then `"OK "` (`harness/patterns.tcl:21-22`; `harness/loader.exp.inc:28-39`);
  - after `boot -v`, one of `Booting|/boot/kernel/kernel|Loading kernel|---<<`, or a silent timeout (`patterns.tcl:49`; `loader.exp.inc:73-90`).
- Then it sets `console=comconsole`, `boot_serial`, `boot_multicons`, `boot_mutemsgs=NO` and runs `boot -v` (`harness/contract.exp.inc:29-41`).
- [I, strong] The EFI banner reaches serial **before** `console=comconsole` is set. With `console=efi` (`main.c:1237`), that is only possible if `parse_uefi_con_out()` returned `RB_SERIAL|RB_MULTIPLE` (`main.c:952-1056`; `efi_console.c:961-962,1203`). In other words, OVMF/AAVMF list the UART in ConOut. **So "ConOut contains a UART ⇒ TEXT" leaves CI on today's exact path.** CI also ends in `boot -v`, which forces TEXT for the kernel too.

### F5. Coverage [V unless marked]
- **amd64 UEFI (GOP):** full support.
- **arm64 UEFI (QEMU virt):** the same code (`bootinfo.c` is shared; `MODINFOMD_EFI_FB` exists on arm64, `sys/arm64/include/metadata.h:32`). The kernel needs `device splash` or its NextBSD replacement.
- **amd64 BIOS:** the loader defaults to VGA text mode (`stand/i386/libi386/vbe.c:571`, `screen.textmode=1`). VBE graphics is opt-in through `FRAMEBUFFER_MODE` (`vidconsole.c:1009-1016`), and `build_splash_module` is EFI-only (`bootinfo.c:410-425`). The NextBSD baseline is 2012+ hardware, which is all UEFI-capable. **Recommendation: BIOS boots TEXT, silent per #371, with no splash.**
- **Raspberry Pi 5:** `nextbsd/build.sh:615-626` says it outright: "No loader(8), no UEFI"; the EEPROM firmware loads `kernel8.img` directly. Tunables come only from the compiled-in env (`nextbsd-kernel/config/rpi5.env`; `NEXTBSD-RPI5:46`). The framebuffer comes from `bcm2835_fbd` through the VideoCore mailbox (`build.sh:785-806`). The splash must start in the kernel from compiled-in env plus an embedded logo. [uncertain] Whatever the 2712 firmware shows on HDMI before the kernel is outside our control.
- **#371 item 1** (a blank redraw at vt init) conflicts with the splash. **What replaces it:** under GRAPHICS the kernel's first paint is "fill bg_color, blit the logo at logo_rect, start the spinner". It never paints black and never draws text cells. The blank redraw then applies only when v_display=TEXT and the boot is muted (BIOS, or a failed splash). The loader half of #371 ("loader printfs verbose-only") is subsumed by the choke point in F3.

### F6. Assets and config assembly [V]
- `nextbsd-overlays/rootfs/boot/loader.conf.d/nextbsd.conf` is the single fragment. `build.sh` copies the overlay into the rootfs (`nextbsd/build.sh:306-314`), and the ISO copies `rootfs/boot/.` (`:1242`) and adds `zz-live.conf` (`:1256-1266`).
- **The loader reads `loader.conf.d/*.conf` in raw `lfs.dir` (readdir) order** (`stand/lua/config.lua:685-701`), not sorted. The `zz-` "read last, wins" convention only holds by accident of directory order. A Gershwin fragment that overrides base is not reliably ordered.
- I found **no Gershwin/loginwindow ISO build** in `nextbsd/build.sh` (one flavour; its only variant hook is `pkglist.txt`, `:377-400`) or in `nextbsd-gershwin-support`.
- Lua hook points that need no patch: `try_include("local")` (`loader.lua:50`) and `hook "config.loaded"` (`config.lua:830,913`). The C text gate is needed anyway, so the lua belongs with it in compat.

### F7. Darwin reference [D: from memory, not checked against source here]
- **xnu `Boot_Video`** (pexpert `i386/boot.h`; `arm64/boot.h` for iBoot) carries `v_baseAddr, v_display, v_rowBytes, v_width, v_height, v_depth`. Later versions have a 64-bit base (`Boot_VideoV2`) and, on arm, rotate/scale bits packed in depth. `v_display` is `GRAPHICS_MODE` (1) or `FB_TEXT_MODE` (2).
- **boot_args flags** (i386, from memory): `kBootArgsFlagBlack`, `kBootArgsFlagBlackBg`, `kBootArgsFlagLoginUI`, `kBootArgsFlagInstallUI`, `kBootArgsFlagHiDPI`. Revision-2 boot_args also have `bootProgressMeterStart/End`. I'm not quoting bit values.
- **boot.efi** reads NVRAM `boot-args` and the held keys (Cmd-V → verbose and TEXT, Cmd-S → single-user). It paints the background and the centred logo, scaled by NVRAM `UIScale`. The background colour comes from NVRAM `DefaultBackgroundColor` (Apple vendor GUID `4D1EDE05-…`; OpenCore documents it). Apple firmware itself paints the background before boot.efi, so a Mac shows no black frame even at the firmware handoff. We can't do that on third-party firmware.
- **xnu side:**
  - `PE_state.video` comes from boot_args, and the spinner (`vc_progress`) runs only when `v_display == GRAPHICS_MODE`.
  - `PE_initialize_console` takes `kPEGraphicsMode`, `kPETextMode`, `kPETextScreen`, `kPEEnableScreen`, `kPEBaseAddressChange` and so on. IOFramebuffer calls it with `kPEBaseAddressChange` when the real driver takes over (the repoint).
  - Panic or verbose switches to `kPETextMode`.
  - I'm unsure whether xnu re-blits the logo after the switch or relies on the framebuffer contents surviving.
- NextBSD mapping: `boot_video.v_display` ↔ `Video.v_display`; `bootsplash_style` ↔ `DefaultBackgroundColor` plus the black flag; held keys and boot-args ↔ Cmd-V/Cmd-S and NVRAM `boot-args`; the repaint in `vt_allocate` ↔ `kPEBaseAddressChange`.

## Proposed design (Darwin first; plumbing noted)

**D1. Decide v_display once, at loader entry.** In `efi_main` before `main.c:1356`:
- `GRAPHICS` if a GOP is found **and** `parse_uefi_con_out()==0` (no UART) **and** no key is held **and** the boot-args have no `-v`/`-s`.
- Otherwise `TEXT`.

Held keys are polled once through ConIn/ConInEx: Esc/Shift → TEXT plus prompt, `v` → verbose, `s` → single. Boot-args come through the existing `LoaderEnv`/`NextLoaderEnv` reads (`main.c:1299-1300`).

**D2. GRAPHICS swallows loader text** in `efi_cons_putchar` (`efi_console.c:1195`), writing to a RAM ring (for example 16 KB) with teken's cursor off. Lua demotes to TEXT when loader.conf sets `boot_verbose`, `boot_single` or `bootsplash_style="none"`. Keep `autoboot_delay="2"` as a silent key window: any key → clear to black, replay the ring, then the stock `Hit [Enter]` flow. comconsole output is never swallowed.

**D3. Paint after native mode** (right after `loader.lua:43`, GRAPHICS only):
- `gfx.fb_fill_rgb(bg)` (new; GOP VideoFill);
- the logo centred, at @1x or @2x via `gfx_get_ppi`;
- spinner frame 0 at `spinner_rect`.

Skip `gop->SetMode` when the best mode equals the current mode (`framebuffer.c:795-803`). Style table: `black` = `#000000` with a white 12-spoke spinner; `grey` = the mockup grey with a dark spinner. Optional: advance spinner frames through `twiddle()` (`stand/libsa/twiddle.c:42-62`) during file reads. The kernel animates after `ExitBootServices`.

**D4. Handoff: a `MODINFOMD_NBSD_BOOT_VIDEO` record** (NextBSD-reserved type number):
```
struct nbsd_boot_video {      /* mirrors xnu Boot_Video + splash geometry */
    uint32_t version;
    uint32_t v_display;       /* 1 = GRAPHICS, 2 = TEXT (xnu values) */
    uint64_t v_baseAddr;
    uint32_t v_width, v_height, v_rowBytes, v_depth;
    uint32_t v_flags;         /* HIDPI, BLACK_THEME, LOGINUI */
    uint32_t bg_rgb, fg_rgb;
    uint32_t logo_x, logo_y, logo_w, logo_h;
    uint32_t spin_x, spin_y, spin_d;
};
```
- The logo goes as `MODINFOMD_SPLASH` (reused format), only in GRAPHICS mode, without the `"Loading splash ok"` printfs and without the `splash=` trigger.
- `MODINFOMD_EFI_FB` stays for `vt_efifb` (`bootinfo.c:185-210`).
- `bootsplash_style` reaches kenv through the normal env copy.
- In TEXT mode the loader still emits the record with `v_display=TEXT`.
- The kernel consumer (gate on `v_display`, not `RB_MUTE`; fill the background; repaint at `vt_allocate`) belongs to audits 2 and 3.

**D5. Config and assets.**
- Logos (RGBA, 1× and 2×) live in `nextbsd-overlays/rootfs/boot/images/nextbsd/`.
- `nextbsd.conf` clears `splash=""` and `shutdown_splash=""`.
- Because readdir order is unsorted, the recommended approach is: the built-in default black lives in the lua module, and the Gershwin package ships `loader.conf.d/gershwin-bootsplash.conf` with `bootsplash_style="grey"`. The alternative is to sort `lfs.dir` at `config.lua:692`.

**Plumbing reused vs replaced:**
- Reused: gfx_fb decode, blit and GOP Blt; `parse_uefi_con_out`; the LoaderEnv readers; the `MODINFOMD_SPLASH` payload; `MODINFOMD_EFI_FB`; lua hooks; the `vt_allocate` repaint site.
- Replaced or added: the v_display decision; the console text choke and replay ring; the RGB fill binding; the `boot_video` record; the style table; held-key and boot-args policy; the `RB_MUTE`/`splash=` gating and the `"Loading splash ok"` prints (dropped).

## Proposed tickets
Stand patches go in **nextbsd-freebsd-compat** `patches/` (the loader is built there; compat README lines 3-6 and 33-35). The shared header is carried in nextbsd-kernel `src-overlay/sys/sys/` with an identical copy in the compat patch.

1. **loader: Darwin boot-video mode; GRAPHICS swallows loader text**. *nextbsd-freebsd-compat*.
   - Scope: D1 and D2 (entry decision, key poll, putchar ring with replay, silent autoboot window, lua demotion; BIOS untouched).
   - Done when: a serial-less UEFI VM shows no loader text; Esc shows the replayed text and `Hit [Enter]`; CI passes as-is.
   - Deps: none. Supersedes the loader half of nextbsd-kernel#371 item 1.
2. **loader: `gfx.fb_fill_rgb` binding and skip a redundant GOP SetMode**. *nextbsd-freebsd-compat*.
   - Scope: a VideoFill binding beside `gfx_utils.c:185-203`; skip SetMode in `gop_autoresize` when the mode is unchanged.
   - Done when: lua can fill an exact RGB colour with no heap growth, and an already-native boot doesn't flash; CI as-is.
   - Deps: none.
3. **loader: bootsplash painter** (style table, centred logo with @2x pick, spinner frame 0, optional twiddle animation). *nextbsd-freebsd-compat*.
   - Done when: the screen goes from firmware straight to bg+logo+spinner with no text and no extra black frame; CI as-is.
   - Deps: #1, #2, #5.
4. **loader→kernel `boot_video` handoff**. *nextbsd-freebsd-compat* (emit, at `bootinfo.c` near `:209`) plus *nextbsd-kernel* (header and parsing stub).
   - Scope: drop `gfx_fb.c:3145,3150` and the `splash=` trigger; emit `MODINFOMD_SPLASH` only in GRAPHICS mode from the NextBSD logo.
   - Done when: the kernel can `MD_FETCH` the record and image on amd64 and arm64 UEFI (logged under `bootverbose`); CI as-is.
   - Deps: #1. The kernel consumer is tracked by audits 2/3.
5. **overlays: NextBSD logo assets and retire FreeBSD splash vars**. *nextbsd-overlays*.
   - Scope: `rootfs/boot/images/nextbsd/logo{,@2x}.png`; `splash=""` and `shutdown_splash=""` in `nextbsd.conf` (plus `bootsplash_style="black"` if open question 2 goes that way).
   - Done when: no FreeBSD logo reaches the kernel; CI as-is.
   - Deps: none.
6. **Gershwin flavour: grey style fragment**. Repo TBD.
   - Scope: `loader.conf.d/gershwin-bootsplash.conf` with `bootsplash_style="grey"`, and optionally sort `lfs.dir` in `config.lua:692` (compat patch).
   - Done when: the Gershwin ISO boots grey and the base ISO boots black.
   - Deps: #3, #5.
7. **Pi 5: kernel-only splash entry**. *nextbsd-kernel*.
   - Scope: `bootsplash_style` in `rpi5.env`; the kernel synthesises `boot_video` (GRAPHICS unless `-v`/`-s`) from `bcm2835_fbd`, with an embedded logo.
   - Done when: the Pi boots firmware → black + logo + spinner → getty with no text.
   - Deps: the kernel consumer ticket.

## Open questions for the user
1. Which repo or script assembles the Gershwin/loginwindow (grey) ISO? It isn't in `nextbsd/build.sh` or `nextbsd-gershwin-support`.
2. Should the default black live in the lua module, with only Gershwin setting `bootsplash_style`? Or do we sort `loader.conf.d` so that base sets black and Gershwin overrides it?
3. Held keys: Esc/Shift → text plus prompt, `v`, `s`. Keep the 2-second silent window, or only check keys held at loader entry (most Mac-like, but harder on late USB keyboards)?
4. Should NextBSD keep Darwin-style `boot-args` and `DefaultBackgroundColor` in an `org.nextbsd` EFI variable, so the right colour can be painted before loader.conf is readable? Now or later?
5. "Serial in ConOut ⇒ TEXT" also makes servers with IPMI or AMT serial redirection boot as text. Acceptable?
6. Confirm BIOS = TEXT only.

## Risks
- **CI depends on an inference** (F4). If an EDK2 update dropped the UART from ConOut, CI would enter GRAPHICS mode and lose `Hit [Enter]`. Check the first PR's CI log. Optionally also treat "no keyboard in ConIn" (`main.c:1278`) as TEXT.
- **Header drift** between the compat world and the kernel. The struct needs a `version` field and one canonical copy.
- **Heap.** Logo blits allocate `w*h*4` (`gfx_fb.c:1930`). Keep logos ≤512 px at @2x and never scale to full screen.
- **Firmware black frame.** A GOP SetMode away from the firmware's mode clears the screen, so one black frame after the vendor logo is unavoidable there.
- **Escape hatch on loader failure.** Every loader error path (`interact()`, no kernel found, panic) must demote to TEXT and replay the ring, or failures become a silent screen.
- **arm64 lacks `device splash`.** The kernel needs it, or a NextBSD replacement, before anything shows after `ExitBootServices`.
- **Rate limit.** GitHub code search hit its rate limit mid-audit. The Gershwin ISO builder wasn't searched beyond the cloned repos.
