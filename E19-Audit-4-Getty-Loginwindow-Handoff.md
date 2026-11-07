# E19 audit 4/5: the userland end of the splash (getty, Xlibre/loginwindow, ISO and style wiring)

> Audit for the [E19 graphical boot plan](E19-Graphical-Boot-Plan), 2026-11-07. Read-only research: nothing was changed, commented on or triggered. Where this audit disagrees with another, the plan page records which one wins.

**Tags:** [V] = verified in source. [I] = inferred, needs a runtime check. [R] = from memory of Darwin, not checked against source.

**Commits read:**
- nextbsd `f5272ed`, nextbsd-userland `cb16313`, nextbsd-overlays `7df02e9`, nextbsd-xlibre `cec59af`
- pkgdemon/gershwin-desktop main `37d1215`, pkgdemon/gershwin-developer dev `9fa2939`, pkgdemon/gershwin-components dev `4b13fca`, pkgdemon/gershwin-system dev `998a2cf`
- upstream gershwin-desktop dev
- FreeBSD releng/15.1 (`fbsd/`) and XLibre 25.1.9 (`xsrc/`)
- I did not read the NextBSD kernel's vt patches. All vt citations are upstream releng/15.1.

## Summary
- **Splash release, the Darwin way.** One in-kernel `bootsplash_release(kind)` with two triggers:
  - `KD_GRAPHICS` on the splash VT (later also the first DRM master) gives RELEASE_SCREEN: keep the pixels, stop the spinner.
  - `TIOCSCTTY` on the splash VT gives TEXT_SCREEN: clear to black and reset the text buffer.
  - It must never be triggered by a plain open.
- **Xlibre:** add `vt1 -background none`. Pixel inheritance needs modesetting + glamor and a mode that matches the console. The flag goes in LoginWindow's `execl`.
- **Gershwin wiring:** the ISO assembly comes from pkgdemon/gershwin-desktop `main`; LoginWindow comes from the components' `dev` branches. LoginWindow's paint order and colours don't match style 2. The gate's colour heuristic will false-pass on the splash.
- **Style:** a package-owned single fragment (`NextBSD-bootloader-gershwin`). Base sets nothing. Black is the built-in default.
- **Loader package:** split the loader into `NextBSD-bootloader` at packaging time only, so CI is unaffected. It does nothing on the Pi.

## Findings

### F1. Who starts getty and the display server
- **getty:** `org.nextbsd.getty` (nextbsd-userland `overlay/System/Library/LaunchDaemons/org.nextbsd.getty.plist:99`) [V].
  - Serial getty when `console` contains `comconsole` or `boot_serial=YES` (this is CI).
  - Otherwise, if ttyv0 exists, it loops `sleep 60` while `io.github.gershwin-desktop.loginwindow` is loaded, then runs getty on ttyv0.
  - Autologin class `nextbsd-autologin` (`al=admin`).
  - So **no getty runs on any VT on Gershwin boots**.
- **Stale comment:** gershwin-desktop `targets/nextbsd/build.sh:283-287` says a rescue getty stays on the other VTs and calls the job `com.apple.getty.plist`. Both are wrong [V].
- **loginwindow plist** (`targets/nextbsd/overlays/.../io.github.gershwin-desktop.loginwindow.plist:9-25`) runs `/System/Library/Scripts/LoginWindow.sh` and logs to `/var/log/LoginWindow.log` [V].
- **LoginWindow.sh** (gershwin-system `Library/Scripts/LoginWindow.sh`) [V]:
  - Waits up to 10 s for card0 (`:72-78`), up to 15 s for keyboard/mouse on virtio-gpu (`:103-112`), up to 30 s for vc4 on the Pi (`:143-159`), and 2 s extra for NVIDIA (`:167-169`), then `exec LoginWindow` (`:172`).
  - It already has a plymouth handoff, `plymouth quit --retain-splash` (`:43-53`). That is the Linux version of this design and does nothing on NextBSD.
- **LoginWindow starts Xorg itself** (`LoginWindow_main.m:497-556`) [V]:
  - It runs `execl(".../Xorg","Xorg",":0","-auth","/var/run/xauth",NULL)`.
  - It adds `vtN` only when `/proc/cmdline` shows plymouth. NextBSD has no `/proc/cmdline`, so there is **no VT argument and no `-background`** (`:553`). It then sleeps 1 s (`:579-581`).
- `org.nextbsd.xlibre` (nextbsd-xlibre `launchd/org.nextbsd.xlibre.plist`) is disabled, Aqua-only and on-demand. It is not on the boot path [V].
- **There is no IOFramebuffer/IODisplay service.** E25 maps IOFramebuffer to DRM/KMS (wiki `E25-Audit-3-Prior-Art.md:94`) [V].
- The gpu-readiness research page notes that on Darwin, WindowServer's `IOFramebuffer::open()` is itself what triggers the modeset [V, page text].

### F2. What vt does when ttyv0 is opened under a splash (upstream)
- `vtterm_splash` sets `VDF_SPLASH` (`vt_core.c:1678-1724`). While it is set, `vt_flush` draws nothing but text still collects in the buffer (`:1498`) [V].
- The splash is cleared by [V]:
  - **any first open**: `vtterm_opened` (`:2128-2139`), with no `VDF_INVALID`, so stale pixels stay [I];
  - console input via `cngetc` (`:1949-1955`);
  - kdb/panic (`:1665`).
- `tc_opened` fires from `termtty_open` (`subr_terminal.c:394-407`). That happens only on the first open of the tty, by any path including `/dev/console`: `tty.c:317-331` (`!tty_opened`) and `:2239-2258` (`ttyconsdev_open`) [V].
- **So the splash would be dropped early by:**
  - ISO `/init`'s `exec >/dev/console` (nextbsd `build.sh:1153`; gershwin-desktop `build.sh:506`);
  - Xorg's probe open of `/dev/ttyv0` (`bsd_init.c:313`).
- **getty sequence** (`fbsd/main.c`) [V]:
  1. read gettytab default then the class (`:188-192`);
  2. `chown`/`chmod`/`revoke` (`:209-212`);
  3. `opentty` = `open` + **`login_tty` (setsid + `TIOCSCTTY`)** (`:415-443`);
  4. `CL` if set (`:296`), then `/etc/issue`, then `IM` (`:318`);
  5. with `AL`, it skips the prompt and runs `login -fp` (`:332-399`).
- **Banner:** gettytab default `im=\r\n%s/%m (%h) (%t)\r\n\r\n`, `if=/etc/issue`, no `cl` (nextbsd-overlays `rootfs/private/etc/gettytab:35-37`). That prints `NextBSD/amd64 (host) (ttyv0)` [I for %s]. No `/etc/issue` is shipped. `nextbsd-autologin` is `al=admin:tc=3wire.9600` (`:219-220`) [V].
- **`TIOCSCTTY` is session-leader-only** (`tty.c:1867-1884`) [V]. On a normal boot, nobody else takes ttyv0 as a controlling terminal:
  - launchd opens `O_WRONLY|O_NOCTTY`, verbose boots only (`launchd.c:213-219`, `core.c:7395`);
  - Xorg drops its controlling terminal (`bsd_init.c:173-184`);
  - only single-user `launchctl` does (`launchctl.c:2152-2156`), and `-s` shows no splash.

### F3. Xlibre and `-background none`
- **Build:** glamor, DRM and udev_kms on; no seatd (nextbsd-xlibre `build-xlibre.sh:744-749`). The patches don't touch VT or root handling [V].
- **Pixel inheritance exists only in modesetting** [V]:
  - `driver.c:2090-2093` hooks it only when `bgNoneRoot && glamor`;
  - `drmmode_copy_fb` (`drmmode_display.c:1591-1639`) reads the CRTC's fbcon `buffer_id` with `drmModeGetFB`;
  - it requires the same depth and size (`:1566-1569`) and imports through glamor EGL (`:1577`).
- **Cases that end in one black frame:**
  - scfb or vesa;
  - glamor refusing llvmpipe (the QEMU `-vga std` gate) [I];
  - a mode change, or no DRM CRTC.
- `CreateScreenResources` doesn't program the primary GPU's hardware (`set_hw=FALSE`, `driver.c:1708`). That suggests the copy happens before scanout [I, check on i915/amdgpu/vc4].
- **VTs today: a black frame before X starts** [V]:
  - With no `vtN`, X probes ttyv0, then `VT_OPENQRY` returns the first window not already open. ttyv0 is open by X's own probe, so it returns ttyv1 (`vt_core.c:3019-3032`).
  - `VT_ACTIVATE` then switches windows and repaints (`:619-629`).
- **With `vt1`** [V]:
  - X opens ttyv0 (`bsd_init.c:377`), and `VT_ACTIVATE 1` is a no-op (`vt_core.c:600-611`).
  - `KDSETMODE KD_GRAPHICS` (`bsd_init.c:271`, `vt_core.c:2914-2930`) runs **before** DRM `SetMaster` (`driver.c:1977`).

### F4. Gershwin fork wiring
- **The workflow** `dev-nextbsd.yml` [V]:
  - runs on push to `main` or on dispatch (`:13-19`);
  - uses pkgdemon/gershwin-developer `dev` (`:34-41`);
  - sets `GERSHWIN_BRANCH=dev` (`:57-59`).

  `build.sh:34-35,250-257` clones the developer repo and runs `checkout.sh`.
- **What `GERSHWIN_BRANCH=dev` means:** `checkout.sh:25-29` takes each repo's `dev` branch where one exists. In pkgdemon/gershwin-developer dev's `Repositories.csv`:
  - fork repos built from their `dev`: gershwin-system (`:45`, pkgdemon), gershwin-components (`:52`, pkgdemon), gershwin-terminal (pkgdemon);
  - upstream repos built from their `dev`: gershwin-desktop/{workspace, windowmanager, eau-theme, systempreferences, textedit, assets, docs} [V, ls-remote].

  So **"fork = main only" holds only for gershwin-desktop, which just assembles the ISO.** LoginWindow comes from pkgdemon/gershwin-components `dev`, which is 382 commits ahead of its `main`. LoginWindow.sh comes from gershwin-system `dev`, 24 ahead [V, compare API].
- **What paints first** [V]:
  1. `main` starts X (`LoginWindow_main.m:685`);
  2. `createLoginWindow` (`LoginWindow.m:331`) builds a panel coloured 0.95 grey (`:1075`) and orders it to the front at once (`:1091`);
  3. *then* `loadDesktopBackground` (`:347`, helper `:591-607`) sets the root;
  4. the Workspace defaults: `usebackimage=YES`, "Abstract Blue.png", fallback `backcolor` ≈ `#5F6770` (gershwin-system `.../GlobalDefaults/org.gnustep.Workspace.plist:73-91`).

  Style 2 is `#8d8d92` (mockup CSS), so **nothing matches**.
- **No autologin on the ISO.** The gate types `admin` + Return (`screenshot-gate/loginwindow-test.sh:24-35`). It sends keys blind, so it only works once the greeter has focus.
- **The gate checks for "graphical" by colour count** (`identify %k > 64`, `boot-test.sh:15,21,38`). It boots non-verbose in QEMU with `-vga std` (`action.yml:64-74`). A gradient cube + anti-aliased spinner will likely exceed 64 colours, so the gate passes on the splash and types before the greeter exists [I]. The `dev` channel uses `soft-fail` (`dev-nextbsd.yml:96`).
- **The Gershwin `/init` doesn't gate its output** [V]. It runs `exec >/dev/console` and plain `echo` lines (`build.sh:506-507,517,523,535,539`), while base NextBSD gates the same lines behind `vlog` (nextbsd `build.sh:1156-1159`).
- **Prior quiet-boot work in the FreeBSD flavour** (`targets/freebsd/resources/overlays/boot/`) [V]:
  - `loader.conf:75` puts `loader.mute.d` first in `loader_conf_dirs`;
  - `loader.mute.d/loader.conf` (`:50,110-127`) uses `boot_mute`, repaints `kern.vt.color.0/7/15` grey `#bebebe` (a palette trick), and sets `splash=""`;
  - `lua/local.lua:14-20` fills the screen with `loader.fb_drawrect`, and its `s`/`v` keys turn the mute off.

  This proves the loader's Lua can paint a full-screen background with no C changes. The palette trick is not the model to copy: it hides text instead of owning the screen.
- **Upstream gershwin-desktop `dev`, `targets/nextbsd`** (for scoping the later port) [V]:
  - it uses gershwin-desktop/gershwin-developer `main` and `nextbsd-redux/*` URLs;
  - it configures a **FreeBSD pkg repo** and installs `pkglist.txt` from it;
  - it has extra `org.freedesktop.dbus-system.plist` and `io.github.gershwin-desktop.alsa-seq-server.plist` overlays and runs D-Bus uuidgen;
  - its `zz-live.conf` adds `cuse_load`;
  - it lacks the "NextBSD packages only" assertions;
  - its workflow publishes from `main` only, and its gate is identical.

  The port of E19 changes must not drag the FreeBSD-repo or D-Bus parts in. Those conflict with NextBSD rules, so E19 changes must go upstream as small separate PRs.

### F5. Style wiring, packaging and the loader split
- **Read order is unsorted.** `config.lua:684-702` iterates `lfs.dir` without sorting [V]. `zz-live.conf` works only because cd9660 sorts directory entries [I]. **Exactly one file may set the style variable**, so base `nextbsd.conf` (`nextbsd-overlays .../loader.conf.d/nextbsd.conf:45` area) must not set it.
- **The Pi has no FreeBSD loader.** The firmware boots `kernel8.img` (nextbsd `build.sh:638-660`). Anything the kernel needs comes from the compiled-in env (`:916-930`) [V]. The Pi therefore gets the kernel default, black, which is correct because Gershwin is amd64-only.
- **nextbsd-pkg can build a data-only package.** `mkpkg` packages any stage directory (`scripts/build.sh:98-121`). There is precedent for a stage written inline: `NextBSD-everything`'s `SystemVersion.plist` (`:485-505`).
  - `check-ownership.sh` covers every stage directory automatically.
  - `allowed-shared.txt` is empty and stays empty, because no path is shared.
  - Optional packages stay out of `NextBSD-everything` (`:426-437`).
  - `nextbsd-gershwin-support` is deliberately **not** packaged (`:436-437`), so it can't carry the fragment.
- **Naming.** `NextBSD-bootloader-gershwin` fits the `NextBSD-<component>-<variant>` pattern of `-kernel-extensions-nvidia` and `-mesa-x11`, where the variant depends on its base package. **Keep that name.** `NextBSD-bootsplash-gershwin` would describe the content more exactly, but it breaks the "variant of its dependency" pattern.
- **The fork's `pkglist.txt`** is installed in the chroot with `pkg install -y -r NextBSD` (`build.sh:268-273`). Each entry is asserted still installed (`:359-362`) and must be named `NextBSD-*` (`:367`). `/boot` is copied into the ISO afterwards (`:553`), so the fragment reaches both the live ISO and the rootfs [V].
- **Installed systems** get grey with `pkg install NextBSD-bootloader-gershwin` (the repository comes from nextbsd-overlays `pkg/NextBSD.conf`). `pkg delete` reverts to black.
- **Today the loader ships inside `NextBSD-freebsd-compat`**, packaged straight from `nextbsd-base-$ARCH.tar.gz` (`build.sh:162-169`) [V]. Its exact `/boot` file list was not checked: list the artifact first.
- **What the split touches:**
  - **nextbsd-pkg `build.sh` §1:** move `stage/compat/boot/*` (everything except what `NextBSD-kernel` owns) into `stage/bootloader`, then `mkpkg NextBSD-bootloader`.
  - **`NextBSD-everything` deps** (`:556-563`): add `NextBSD-bootloader`.
  - **Image and ISO builds** (nextbsd `build.sh` pkg mode `:284-286`, and Gershwin step 1): unchanged, because the files arrive through `NextBSD-everything`. The `loader.efi` checks (`build.sh:979-984`, `:1246-1250`) still pass.
  - **Artifacts mode** (nextbsd `build.sh:162-215`) and **nextbsd-ci `scripts/assemble-image.sh`** (`BASE_TGZ` = the whole rootfs, `:33`, `:169`; `loader.efi` `:376-378`): **unchanged**, as long as the base tarball still contains the loader. So **CI is untouched**.
  - **Upgrades:** files move from `NextBSD-freebsd-compat` to `NextBSD-bootloader` in one `pkg upgrade`. Verify with `install-test.sh` (Layer B).
  - **Pi:** `NextBSD-bootloader` is installed but nothing reads it, because the FAT partition holds only `kernel8.img` + DTB + config.
  - **Later:** a separate `nextbsd-bootloader` source repo, if the loader needs C changes. Lua and PNG splash assets need no rebuild of `loader.efi`.

### F6. Prerequisites and other console writers
- **nextbsd#599: prerequisite.** Its stdio leak also *opens* the console. The Gershwin ISO needs the same fix (U4).
- **nextbsd-userland#494: prerequisite for a clean prompt.** The login `LOG_CONS` line lands after the release, on the black screen.
- **nextbsd-userland#495: matters on the ISO only** (through #599).
- **Other console writers** [V]:
  - launchd writes to the console only on verbose boots;
  - `launchproxy.c:89` `LOG_CONS` is not on the boot path;
  - mDNSResponder `PlatformCommon.c:312` is hidden by `-debug`;
  - `shutdown.c:391` and `reboot.c:250-269` run at shutdown only;
  - syslogd writes to the console only for a `/dev/console` rule (`bsd_out.c:132`), and `asl.conf` has none (`:8` is commented out);
  - every other daemon has `StandardErrorPath` pointing at `/var/log`.
- **The getty plist's `sh -c` and the Gershwin gdomap/dshelper jobs** write stderr to launchd's stderr: `/dev/null` on disk, the console on the ISO until #599/U4.

### F7. Shutdown (optional)
- Upstream vt has `vt_shutdown_splash` on `shutdown_pre_sync` (`vt_core.c:1853-1857,3204-3208`), and the EFI loader builds `SPLASH_SHUTDOWN` (`efi_bootinfo.c:421`) [V].
- It runs only after launchd has stopped X/getty, so a text frame would flash first [I].
- On macOS, WindowServer owns the screen until late in shutdown. The boot spinner (`vc_progress`) is boot-only [R].

## Proposed design

**Kernel contract** (owned by audits 1-3): `bootsplash_release(RELEASE_SCREEN|TEXT_SCREEN)`, modelled on `kPEReleaseScreen`/`kPETextScreen` [R].
- **Both kinds** stop the spinner.
- **RELEASE_SCREEN** repaints the spinner cell to the background colour and keeps the pixels.
- **TEXT_SCREEN** blanks to black, resets the splash window's text buffer (dropping the copyright banner written before the mute), homes the cursor and sets `VDF_INVALID`.
- **Triggers:**
  - `KDSETMODE KD_GRAPHICS` on the splash window → RELEASE_SCREEN (Xorg with any driver: modesetting, scfb, vesa);
  - first DRM master on the console card → RELEASE_SCREEN (for a future GNUstep WindowServer that uses no VT);
  - `TIOCSCTTY` on the splash window → TEXT_SCREEN (getty);
  - panic/kdb.
- **Never release on:** a plain open (`vtterm_opened` must stop clearing the splash), `O_WRONLY|O_NOCTTY` writes, or (if the user agrees) a keypress before getty.
- **Skip the splash when the console is serial-only, or when `boot_serial`/`comconsole` is set while a screen exists.** Otherwise no `TIOCSCTTY` ever comes, because the serial getty takes the UART.
- **Fallback only:** a write-only `kern.bootsplash.release` sysctl.

**getty path (style 4, amd64 + Pi)**
1. The splash runs while launchd brings the system up. Text collects in the buffer but isn't drawn.
2. getty's `login_tty` on ttyv0 triggers TEXT_SCREEN: black screen.
3. getty prints `IM`, then `login:`, or autologins `admin`.
4. getty, gettytab, the plist and launchd stay unchanged.
5. Optional: a ttyv0-only gettytab class with `cl=\E[H\E[2J`, kept off the serial class so CI's byte stream doesn't change.

**loginwindow path (style 2, amd64)**
1. LoginWindow.sh's waits run under the live spinner.
2. LoginWindow runs `Xorg :0 -auth /var/run/xauth vt1 -background none -nolisten tcp`. `VT_ACTIVATE` is a no-op, `KD_GRAPHICS` triggers RELEASE_SCREEN, and `drmmode_copy_fb` carries the grey + cube across.
3. LoginWindow sets the root to style-2 grey *first*, then presents the panel. A fade needs a compositor: skip it. Spinner continuity in LoginWindow isn't worth it; the frozen splash is the continuity.
4. On scfb, vesa or VMs, one black frame is accepted and documented.

**Style wiring (supersedes the earlier "one overwritten path" idea)**
- Base sets no `bootsplash_style`. The loader's Lua and the kernel both default to `black` when it is unset.
- `NextBSD-bootloader-gershwin` (depends on `NextBSD-bootloader`) owns the only setter: `/boot/loader.conf.d/bootsplash.conf` with `bootsplash_style="grey"`.
- Values are names (`black`/`grey`), not style numbers.
- The Gershwin ISO lists it in the fork's `targets/nextbsd/pkglist.txt`. Later, gershwin-developer's `nextbsd.txt` lists it for installed systems (upstream `dev` track, only when you ask).

**Gershwin fork wiring**
- In pkgdemon/gershwin-desktop `main`: the `pkglist.txt` entry, the `/init` fix, the gate fix, the comment fix, and a background override for the greeter.
- In pkgdemon/gershwin-components, **on the branch the ISO actually builds** (open question 1): the LoginWindow Xorg flags and paint order.

## Proposed tickets

| # | Title | Repo | Scope | Done when | Deps |
|---|---|---|---|---|---|
| K1 | Splash release API on KD_GRAPHICS / TIOCSCTTY, never on open | nextbsd-kernel (owned by audits 2/3) | As in the design. Skip under serial/`boot_serial`. Default style `black` when kenv is unset. | getty: black screen then banner. Xorg on vt1: splash pixels kept, spinner stopped. `/init` doesn't drop the splash. CI passes as-is. | splash tickets |
| K2 | DRM-master release hook | nextbsd-kernel / graphics kext | First `drmSetMaster` on the console card triggers RELEASE_SCREEN. | A `drmSetMaster`-only client stops the spinner. | K1 |
| B1 | Split the loader into `NextBSD-bootloader` | nextbsd-pkg | §1: move compat's loader files (`/boot/loader*`, `lua`, `defaults`, `images`, `fonts`, boot blocks; list the artifact first) into `stage/bootloader`. `mkpkg NextBSD-bootloader`. Add it to `NextBSD-everything` deps. Base tarball and nextbsd-ci unchanged. | `check-ownership` green; `install-test.sh` green, including upgrading from the previous snapshot; image and ISO boot; CI passes as-is. | none |
| B2 | `NextBSD-bootloader-gershwin` (data only) | nextbsd-pkg | Inline stage (like `SystemVersion.plist`): `/boot/loader.conf.d/bootsplash.conf` with `bootsplash_style="grey"`. Depends on `NextBSD-bootloader`. Not in `NextBSD-everything`. Both arches. | `pkg install` puts the file in place and kenv shows `grey`. `pkg delete` removes it and the next boot is black. | B1, K1 (variable name) |
| B3 | Loader splash assets in `NextBSD-bootloader` | nextbsd-pkg (later its own repo if C changes are needed) | NextBSD splash Lua module + PNGs, painted with `fb_drawrect`/images from Lua. Reads `bootsplash_style`, defaulting to black. | The loader paints black or grey to match kenv; `-v`/`-s` give plain text. | audit 1, B1 |
| O1 | Base sets no style | nextbsd-overlays | A comment in `nextbsd.conf`: never set `bootsplash_style` here (the readdir-order rule, and the Pi uses the kernel default). | No setter in base. | B2 |
| U1 | Gershwin ISO lists the grey package | **pkgdemon/gershwin-desktop main** | Add `NextBSD-bootloader-gershwin` to `targets/nextbsd/pkglist.txt`. | ISO kenv shows `grey`; base ISO shows black. | B2 |
| U2 | Gate: don't mistake the splash for the greeter | **pkgdemon/gershwin-desktop main** | In `boot-test.sh`, require a stable frame different from the first graphical frame, or OCR the hostname title, before passing. `loginwindow-test.sh` unchanged. | No false pass in 3 runs with a splash ISO; the login gate still passes. | K1 on ISO |
| U3 | Comment fix | **pkgdemon/gershwin-desktop main** | Fix `build.sh:283-287` (`org.nextbsd.getty`; no VT getty while loginwindow is loaded). | Accurate. | none |
| U4 | Gershwin `/init`: quiet + #599 equivalent | **pkgdemon/gershwin-desktop main** | Port the `vlog` gating; `exec </dev/null >/dev/null 2>&1` before launchd. | No `[init]`/launchd text on a normal boot; `-v` still shows it. | none |
| U5 | Greeter background = style-2 grey | **pkgdemon/gershwin-desktop main** (overlay override of the Workspace GlobalDefaults, or a LoginWindow key) | Solid `#8d8d92` for the greeter root. | Greeter root matches the splash grey. | Q3 |
| G1 | LoginWindow: X on the splash VT, inherit pixels | pkgdemon/gershwin-components (**branch: Q1**); later an upstream `dev` PR when you ask | On NextBSD, add `vt1 -background none -nolisten tcp` to the `execl` at `LoginWindow_main.m:548-556`. | No black frame on i915 (video); at most one on the gate VM. | K1 |
| G2 | LoginWindow: root before panel | same as G1 | Move `loadDesktopBackground` before the panel appears (`LoginWindow.m:331-349,1091`). | Log and visual order correct. | none |
| G3 (later) | Gershwin NextBSD install pulls the grey package and the plists | gershwin-developer `dev` (upstream track) | Add `NextBSD-bootloader-gershwin` to `nextbsd.txt` and install the loginwindow/dshelper/gdomap plists. | `make install` on an installed system gives grey + loginwindow. | U1, G1, G2 |
| P1 | Prerequisites | nextbsd#599, nextbsd-userland#494, #495 | As filed. | As filed. | none |
| S1 (optional) | Shutdown splash re-engage | nextbsd-userland launchd + kernel | Re-engage the splash, without the spinner, before stopping getty/loginwindow. | No text flash on reboot; `-v` unchanged. | K1 |

Ticket locations:
- In pkgdemon/gershwin-desktop main: U1–U5.
- In pkgdemon/gershwin-components: G1 and G2, on the branch you pick.
- Candidates for later upstream gershwin-desktop/gershwin-developer `dev` PRs, when you ask: G1, G2, G3, U2, U4. Each must stay free of upstream's FreeBSD-repo/D-Bus parts.

## Open questions for the user
1. The ISO builds LoginWindow from pkgdemon/gershwin-components **`dev`**, because `GERSHWIN_BRANCH=dev`. Should G1 and G2 land on that fork's `dev`, or should the workflow switch to the forks' `main`? Their `main` is 382/24 commits behind.
2. Should a keypress before getty drop the splash? macOS doesn't.
3. Greeter background: flat `#8d8d92`, or keep "Abstract Blue"?
4. Gate: fix the heuristic (U2), or keep the splash at 64 colours or fewer?
5. `boot_serial=YES` on a machine with a screen: no splash (recommended)?
6. Style values: `black`/`grey` (as you suggested), or style numbers?

## Risks
- **Pixel inheritance is unproven on drm-kmod.** VMs and NVIDIA (`nvidia_drv`) will show one black frame.
- **A mode mismatch** (HiDPI, multi-head) skips the copy.
- **Scope the `TIOCSCTTY` trigger to the splash window**, or ptys and a serial getty could fire it.
- **The gate will false-pass** once the splash reaches the ISO.
- **Upgrade path for B1:** files move between packages, so verify with `install-test.sh`.
- **The Pi has no loader**, so the kernel must draw from its first frame using compiled-in defaults.
- **Two style setters on UFS race** because of readdir order. That is why `NextBSD-bootloader-gershwin` is the only setter.
- **Darwin names are [R], and I didn't read the NextBSD kernel's vt patches.**
