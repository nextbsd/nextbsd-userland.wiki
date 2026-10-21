# E2 Boot, init & console — completion plan

Epic: [nextbsd/nextbsd#435](https://github.com/nextbsd/nextbsd/issues/435) ·
Board: [NextBSD Roadmap](https://github.com/orgs/nextbsd/projects/1), field **Epic = E2** ·
Read first: [freebsd-launchd-mach-plan](https://pkgdemon.github.io/freebsd-launchd-mach-plan.html)

Scoped on 2026-10-21 against: nextbsd `f198b6c`, nextbsd-userland `9ed5054`,
nextbsd-kernel `bec15fa`, nextbsd-freebsd-compat `b9a8309`, nextbsd-overlays `fc31a9b`,
nextbsd-ci `v0.3.5` (pinned), FreeBSD `releng/15.1`.

## Ground rules

- **The only acceptance gate is that existing CI passes as-is.** That means the build plus the
  pinned nextbsd-ci boot smoke on amd64 and arm64.
- No new tests, no test infrastructure, no nextbsd-ci marker or pin changes, and no hardware
  verification. Acceptance items in a ticket that need a test or hardware are dropped, and
  test-only tickets are closed as won't-do.
- Agents open non-draft PRs and never merge. The maintainer merges, usually by squash.
- An amd64 `boot banner not seen` failure, or a hang at `boot v`, is the known loader/expect race:
  cancel the run and rerun it, don't investigate.

### What CI as-is actually watches

These facts constrain several of the tickets below.

- **The harness always boots verbose and un-muted.** `harness/contract.exp.inc:29-41` sets
  `console=comconsole`, `boot_multicons=YES`, `boot_mutemsgs=NO` and runs `boot -v`. Anything
  hidden only on non-verbose boots is therefore invisible to CI.
- **It needs these strings before the kernel:** the loader banner, `Hit [Enter]` or `Booting`,
  and an interruptible autoboot with an `OK` prompt.
- **It needs these strings after the kernel:**
  - the **getty banner** `<ostype>/<arch> (<host>) (console)`;
  - a login signal: `Welcome to NextBSD!`, `login:` or `login on console as …`;
  - a shell prompt;
  - the panic patterns and the shutdown lines.
- **It matches nothing on** `[init]` lines, the pivot text or the copyright banner.
- **launchd's `os_assumes` output never reaches the serial console.** It goes to launchd's stderr,
  so CI can show that a launchd fix doesn't break boot, but not that a log line has gone.
- **CI never boots `-s`, never panics, and never uses sshd.**
- **Must-pass marker `SERVICE-LDCONFIG`** (`nextbsd-ci/manifest/markers.tsv:98`) runs
  `service ldconfig onestart` on the image.

## Scope

**E2's scope is the sub-issues of #435.** Five of them are open: #69, #505, userland#257,
userland#258 and userland#259. The maintainer added #505 to E2 on 2026-10-21.

> **Correction (2026-10-21).** The first version of this plan also took every Roadmap board
> item whose **Epic** field says "E2 Boot & init". That field is stale. #410, #322, #323, #281,
> #164 and userland#243 still carry it, but they are sub-issues of
> [#445 E12 Research & deferred](https://github.com/nextbsd/nextbsd/issues/445). #505 has no
> parent epic (it has since been added to E2). The other six tickets are **not E2 work**. Their scoping is kept at the bottom of this page
> for reference only, under "Out of E2".

## Summary (E2)

| Ticket | Repo | Status | Size | Plan |
|---|---|---|---|---|
| [userland#259](https://github.com/nextbsd/nextbsd-userland/issues/259) MACH_SEND_INVALID_DEST at boot | — | **Already fixed** by `2ad3cf8` / userland PR #331 | — | Close and link #331 |
| [nextbsd#539](https://github.com/nextbsd/nextbsd/issues/539) restore Apple's listener-port-rights RPC + Mach importance donation | userland, kernel | **New 2026-10-21.** Replaces the NextBSD skip that #331 used to fix #259 (now closed) | L | Scope first; the launchd-side stall fix can land before the kernel importance work |
| [userland#258](https://github.com/nextbsd/nextbsd-userland/issues/258) console NOTE_REVOKE EINVAL | **kernel** | **Redirected 2026-10-21 to the Darwin path:** a kernel patch makes devfs support `EVFILT_VNODE`, so Apple's launchd code works unchanged. The launchd-side skip (#335) was closed unmerged | S | Kernel PR |
| [userland#257](https://github.com/nextbsd/nextbsd-userland/issues/257) PF_SYSTEM → PF_ROUTE | userland | PR [#336](https://github.com/nextbsd/nextbsd-userland/pull/336) | S–M | Merge as a stopgap; native `PF_SYSTEM` is being studied (below) |
| [nextbsd#505](https://github.com/nextbsd/nextbsd/issues/505) silent normal boot | kernel | **Closed (done)** by [nextbsd-kernel#291](https://github.com/nextbsd/nextbsd-kernel/pull/291). The loader and `login` parts and the splash are out of scope | S | — |
| [nextbsd#69](https://github.com/nextbsd/nextbsd/issues/69) launchctl coverage audit | userland | Audit done (below) | S | Post the audit and close; optional cleanup PR (F1–F3) |

**Status (2026-10-21, late):**
- **Merged:** #336 (#257); kernel #291 (#505, closed).
- **Closed:** #259 → follow-up #539. #69, with its audit posted and follow-ups filed.
- **Open:** #258 → kernel PR [#297](https://github.com/nextbsd/nextbsd-kernel/pull/297) (devfs `EVFILT_VNODE`, Darwin path).

**New E2 tickets (Darwin / launchd-842 parity), not started:**

| Ticket | Repo | Topic | Size |
|---|---|---|---|
| [nextbsd#539](https://github.com/nextbsd/nextbsd/issues/539) | userland + kernel | Restore listener-port-rights RPC and Mach importance donation | L |
| [kernel#298](https://github.com/nextbsd/nextbsd-kernel/issues/298) | kernel | `task_for_pid` in `compat/mach` | M |
| [userland#351](https://github.com/nextbsd/nextbsd-userland/issues/351) | userland | `bsexec`/`bslist <PID>` fail cleanly | S |
| [userland#352](https://github.com/nextbsd/nextbsd-userland/issues/352) | userland | `limit maxproc` as PID 1 | S |
| [userland#353](https://github.com/nextbsd/nextbsd-userland/issues/353) | userland | `debug` / START_SUSPENDED | S–M |
| [userland#354](https://github.com/nextbsd/nextbsd-userland/issues/354) | userland | Per-user launchd sessions | L |
| [userland#355](https://github.com/nextbsd/nextbsd-userland/issues/355) | userland | launchctl cleanups | S |
| [kernel#300](https://github.com/nextbsd/nextbsd-kernel/issues/300) | kernel | `convert_port_to_task()` real lookup + task refcounts (affects every Mach task call; riskiest item) | M |
| [userland#359](https://github.com/nextbsd/nextbsd-userland/issues/359) | userland | Drop the `task_for_pid` stand-in; call the real trap (needs kernel#299 and #300) | S |

**Wave 1 PRs (2026-10-21, all green):**
- userland [#356](https://github.com/nextbsd/nextbsd-userland/pull/356) (#355)
- userland [#357](https://github.com/nextbsd/nextbsd-userland/pull/357) (#351)
- userland [#358](https://github.com/nextbsd/nextbsd-userland/pull/358) (#352)
- kernel [#299](https://github.com/nextbsd/nextbsd-kernel/pull/299) (#298)

Baseline for launchd work: **launchd-842**, the vendored version. Newer launchd (launchctl 2.0) is out of scope.

**Kernel event socket follow-up.** #257 uses a routing socket, as configd, IPConfiguration,
mDNSResponder and WLAN already do. The maintainer wants native Darwin `PF_SYSTEM` kernel events
supported. Its viability study is in the nextbsd-kernel wiki
([Kernel-Event-Socket-PF_SYSTEM](https://github.com/nextbsd/nextbsd-kernel/wiki/Kernel-Event-Socket-PF_SYSTEM)).
#336 stays as the stopgap until that lands.

**Maintainer decisions on the out-of-E2 work (2026-10-21):**
- #322 moved to [E8 Live media, images & installer](https://github.com/nextbsd/nextbsd/issues/441).
  Its PR [nextbsd#538](https://github.com/nextbsd/nextbsd/pull/538) is kept.
- #281 **closed as won't do**: NextBSD keeps FreeBSD's `service(8)`. compat PR #58 was closed
  unmerged.
- #505 added to E2. Its PR [nextbsd-kernel#291](https://github.com/nextbsd/nextbsd-kernel/pull/291)
  is kept.

## Per-ticket detail

### userland#259: already fixed

- **Fix:** commit `2ad3cf8` (PR #331, merged 2026-10-21, which closed #330) wraps
  `vproc_mig_get_listener_port_rights()` and its `job_assumes_zero` in `#ifndef __FreeBSD__`
  (`src/launchd/src/core.c:4806-4826`). The assert can no longer be compiled in on NextBSD.
- **Action:** close as completed with a link to #331. The ticket's "grep console for core.c:4824"
  item is test infrastructure (won't-do), and it couldn't work anyway because stderr isn't on
  serial.

### userland#258: console NOTE_REVOKE watch (Darwin path, kernel fix)

- **Root cause (inherited from FreeBSD):**
  - `devfs_kqfilter_f()` (`sys/fs/devfs/devfs_vnops.c:1004-1017`) sends every kqueue registration on a device to the driver.
  - The tty driver (`sys/kern/tty.c:768-790`) accepts only READ/WRITE and returns EINVAL for anything else.
  - The vnode layer already supports `EVFILT_VNODE`/`NOTE_REVOKE` (`vfs_subr.c:6251,6667-6683`); devfs just never routes there.
- **Fix:** a nextbsd-kernel patch routes `EVFILT_VNODE` on devfs files to the vnode layer, as Darwin does. launchd's Apple code (`core.c:7379-7381`) stays unchanged.
- **Superseded:** the launchd-side `#ifndef __FreeBSD__` skip (#335) was closed unmerged.
- **CI coverage:** CI exercises the registration (launchd arms the watch on every boot), not an actual revoke.

### userland#257: monitor_networking_state() → PF_ROUTE

- **Root cause:** `launchd.c:831-853` opens `socket(PF_SYSTEM, …)`. The shim defines `PF_SYSTEM`
  as 32 (`freebsd-shims/sys/kern_event.h:23-24`), so the call fails with EAFNOSUPPORT and
  `os_assumes_zero` fires at `:839`. `network_up` is never updated. Its only reader is the
  KeepAlive `NetworkState` semaphore (`core.c:6490-6496`), and no shipped plist uses it.
- **Fix:**
  - `#include <net/route.h>` under `#ifdef __FreeBSD__`.
  - Open `socket(PF_ROUTE, SOCK_RAW, AF_UNSPEC)`.
  - No `ROUTE_MSGFILTER`: FreeBSD doesn't provide it (corrected during implementation, PR #336).
    The callback filters on `rtm_type` instead.
  - Register with `kevent_mod(pfs, EVFILT_READ, EV_ADD, 0, 0, &kqpfsystem_callback)`.
  - Drop `SIOCSKEVFILT`.
  - On failure, log quietly at `LOG_DEBUG`.
  - Reuse `pfsystem_callback`, ignoring `rtm_type` values other than `RTM_IFINFO|RTM_NEWADDR|RTM_DELADDR`.
  - Update the shim comment.
  - Keep the Darwin branch unchanged.
- **Size and risk:** about 30-40 lines, low to medium risk. CI exercises it, because DHCP (the
  IPCFG markers) generates `RTM_NEWADDR`/`RTM_IFINFO` in PID 1 during boot.
- **Acceptance:** drop the "unplug/replug Ethernet" check (it's hardware).

### nextbsd#69: launchctl subcommand coverage audit

- **Premise:** `version`, `print`, `kickstart`, `enable`/`disable` and `bootout` are launchctl 2.0
  (macOS 10.10+). Its source was never released, so they're absent from launchd-842 rather than
  unwired.
- **Ticket's Tier 1:** load/unload `-w`, list and `bootstrap -S System` all work and are
  CI-proven. The planned consumers (#281 shim, #397 Sharing pane) need only those plus start/stop.
- **Done =** post the table below on #69 and close it as completed. No repo doc file, no tests.

| Subcommand | Class | Note |
|---|---|---|
| load / unload (`-w -F -D`) | working | CI NTP/NFS/IPCFG markers |
| bootstrap `-S System` | working | every boot |
| list | working | LAUNCHCTL-LIST, DAEMON-STATE |
| list `<label>`/`-x`, start, stop, remove, submit, setenv, unsetenv, getenv, export, getrusage, log, umask, shutdown, managerpid/uid/name, bstree, bslist | wired, untested | same transports CI proves |
| limit (show) | works, cosmetic bug | FreeBSD rlimits ≥9 print "(null)" (`launchctl.c:3266-3276`) |
| limit maxproc (set) | broken on FreeBSD | `kern.maxproc` is read-only (`ipc.c:502-525`) |
| debug | silent no-op | START_SUSPENDED ignored by the `execve` path |
| bsexec / bslist `<PID>` | broken | `task_for_pid` stubbed; `str2bsport` returns `1` as a port |
| asuser, `-S Aqua/LoginWindow/Background`, `-D user` | unverified | needs per-user launchd |
| stdout, stderr, singleuser | stubbed upstream | |
| reload | missing upstream | |
| version, print, kickstart, enable, disable, bootout, kill, blame, … | missing | launchctl 2.0 |

- **Optional cleanup PR (userland, Wave 2):**
  - F1: fix stale comments in `support/Makefile:44-53` and `launchctl_freebsd_compat.h:9-11`.
  - F2: add FreeBSD rlimit names to `limlookup[]`, each under `#ifdef`.
  - F3: make `str2bsport` return `MACH_PORT_NULL` with an "unsupported" message.
- **Follow-up tickets (not E2):**
  - F4: `limit maxproc` as PID 1.
  - F5: `debug` support or a clear rejection (after #259's area settles).
- **Won't-do unless a consumer appears:** launchctl 2.0 verbs, per-user sessions, real
  `task_for_pid`.

### nextbsd#505: silent normal boot

- **Board:** belongs to E2 but has no project item. Add it with Epic = E2.
- **Current state:**
  - The `boot_mutemsgs` mute (#363) starts at the copyright-banner SYSINIT (`kern_cons.c:142-151`),
    so earlier kernel output and `-- Muting boot messages --` still print.
  - It doesn't exempt `RB_SINGLE`.
- **PR A, nextbsd-kernel `0062-kern_cons-mute-from-cninit-for-boot_mutemsgs.patch`:**
  - In `cninit()`:
    `cn_mute = (boothowto & (RB_MUTE|RB_MUTEMSGS)) != 0 && (boothowto & (RB_SINGLE|RB_VERBOSE|RB_ASKNAME)) == 0;`
  - In `mute_console()`: add `RB_SINGLE` to the exemption mask.
  - Panic still unmutes. No config change is needed.
  - **Don't** switch to `boot_mute=YES`: `RB_MUTE` enables the vt splash and blocks text drawing,
    which breaks `boot -v` on a framebuffer.
- **PR B, nextbsd-overlays:** comment-only update of `rootfs/boot/loader.conf.d/nextbsd.conf:36-44`.
  Leave `autoboot_delay` alone.
- **Split into new tickets (not CI-safe as-is):**
  - loader silence (CI needs the loader banner, countdown and `OK` prompt);
  - dropping `LOG_CONS` from `login` (needs a compat patch mechanism, and removes a secondary CI
    login signal);
  - an optional splash image.
- **The getty banner must stay;** CI requires it.
- **Size and risk:** PR A is about 5 lines. CI exercises only the exempt (verbose) branch; a wrong
  mask would mute CI and fail loudly.

---

## Out of E2: reference scoping only

These tickets belong to E12 (#445) or to no epic. Their scoping is kept so that whoever picks them up
later can start from it.

### nextbsd#322: gate `[init]` output behind verbose boot (now E8; PR #538)

- **Correction to the ticket:** stock `start_init()` only ever passes `-s` to init, never `-v`.
  Matching `-v` in `$*` would silence the trace on verbose boots too, including CI. The live-ISO
  init is now `build.sh:1003-1093`; the ticket's ~3158 is stale.
- **Fix (`build.sh`):**
  - After `exec >/dev/console` (`:1023-1025`), set
    `VERBOSE=; [ "$(sysctl -n debug.bootverbose 2>/dev/null)" != 0 ] && VERBOSE=1`. `sysctl` is
    already in the miniroot (`:960`).
  - Also set `VERBOSE=1` when `-s` is in `$*`.
  - Add `vlog() { [ -n "$VERBOSE" ] && echo "[init] $*"; return 0; }`.
  - Route the routine lines through `vlog`: `:1028, 1037, 1040, 1041, 1051, 1053, 1074, 1083`.
  - Always print: the MISSING/ABSENT/EMPTY cases, the single-user banner and resume line, the FATAL
    line, and `mount` errors.
- **Size and risk:** small, low risk. CI boots `-v`, so it runs the verbose path.

### nextbsd#323: single-user miniroot shell

- **Scope:** live-ISO miniroot only. Disk-image single-user goes through launchd.
- **Root cause:**
  - no `termcap.db` in the miniroot (`build.sh:960`) and no `TERM`;
  - the shell is started as `/bin/sh </dev/console >/dev/console 2>&1` (`:1066`) from the PID 1
    script, which can't call `setsid`, so it has no controlling tty.
- **Fix (`build.sh`, rebased on #322):**
  - Copy `$RF/usr/share/misc/termcap.db` into `$MFS/usr/share/misc/`, with a WARN if it's missing.
  - Add `usr/bin/script` to the tools list.
  - Start the shell as `TERM=xterm script -q /dev/null /bin/sh </dev/console >/dev/console 2>&1`.
    FreeBSD `script(1)` calls `openpty` + `login_tty`, which gives the shell `setsid`, `TIOCSCTTY`
    and a controlling tty.
  - Keep plain `/bin/sh` as a fallback if `script` is absent.
  - Don't leak `TERM` into launchd's environment.
- **Check first:** the implementer confirms that `termcap.db` and `script` exist in the compat
  rootfs. Base FreeBSD has no `setsid(1)`.
- **Size and risk:** S–M, low risk. CI never boots `-s`, so it only shows that the ISO still builds
  and boots normally.

### nextbsd#281: retire rc.d, launchd-native `service` (closed, won't do)

- **Already done:** `/etc/defaults/rc.conf` is gone. The compat build deletes base `/etc`
  (`nextbsd-freebsd-compat/.github/workflows/build.yml:125-130`).
- **Remaining:** `/usr/sbin/service` (from base), `overlay/private/etc/rc.subr` (vendored, 2882
  lines) and `overlay/private/etc/rc.d/ldconfig`.
- **CI dependency:** `overlay/usr/tests/freebsd-launchd-mach/run.sh:2040-2060` runs
  `service ldconfig onestart` (must-pass `SERVICE-LDCONFIG`).
- **PR-A, nextbsd-freebsd-compat:** add `/usr/sbin/service` to `scripts/collisions`. It does nothing
  until the userland ships that path. **Not** `scripts/superseded`, which would strip `service`
  before the shim exists.
- **PR-B, nextbsd-userland:** add `overlay/usr/sbin/service` (mode 0755, `/bin/sh`):
  - Accept and ignore `-e -v -j -E -R -r -l -q`.
  - For `ldconfig` with any of `start|restart|onestart|onerestart|forcestart|forcerestart|quietstart|reload`:
    run the exact command from `rc.d/ldconfig:23-24`. `onestart` is mandatory.
  - For `<name> start|stop|restart`: find the LaunchDaemon whose Label is `<name>` or ends in
    `.<name>` and run `launchctl start` or `stop` with it.
  - Everything else: `exit 0`.
  - Delete `rc.subr` and `rc.d/ldconfig`.
  - Update comments only in `run.sh:2040-2046`, `tests/boot-test.sh:909` and `build-arch.yml:128`.
    No logic or marker changes.
- **PR-C, nextbsd-overlays (optional):** reword the comments in `ld-elf.so.conf:3` and
  `login.conf:66`.
- **After PR-B merges:** re-run nextbsd-freebsd-compat main (workflow_dispatch) so the base strips
  `service`. Until then, don't dispatch nextbsd-pkg, because `check-ownership.sh` would see a
  path owned by two packages.
- **Size and risk:** M, risk medium but contained. PR-B's own boot smoke runs the shim through
  SERVICE-LDCONFIG.

### nextbsd#410: friendly kernel panic screen (out of E2)

> Moved out of E2 by the maintainer on 2026-10-21. The design below is kept for whichever epic picks it up.

- **Asks for:** on a non-verbose panic, show an image (modelled on the Mac OS X 10.0 restart box)
  instead of text.
- **Design:** one kernel patch, `0063-vt-friendly-panic-screen.patch`. It changes only how vt(4)
  draws to the screen; serial output, `msgbuf`, crash dumps, kdb and `shutdown_panic` are untouched.
  - **`vt.h`:** add `VDF_PANICSCREEN 0x200`. No struct layout change, so the drm-kmod KBI is safe.
  - **`vt_core.c`:**
    - add the `kern.vt.panic_screen` tunable (default 1);
    - add a predicate `vt_panicscreen_wanted()`, true only when all of: panicked, `!kdb_active`, not
      `RB_VERBOSE|RB_SINGLE`, not text mode, and the driver has `vd_bitblt_bmp`;
    - in the panic branch of `vtterm_done()`, blank the screen, blit the centred bitmap and set the
      flag;
    - make `vt_flush()` return early on the flag.
    - If a debugger is entered, the full text buffer is repainted.
  - **New `sys/dev/vt/logo/logo_panic.c`:** a 1-bpp bitmap.
  - **`sys/conf/files`:** `dev/vt/logo/logo_panic.c optional vt`, not gated on `splash`, because
    arm64 has no `device splash`.
  - Everything arrives through the patch, because nextbsd-kernel-extensions doesn't lay in
    `src-overlay/`.
- **Size and risk:** S–M, low CI risk. It's build-only from CI's point of view: CI boots `-v` and
  never panics. The PR must state that rendering isn't exercised by CI.
- **Open when picked up:** the wording and languages, the artwork, and default-on vs opt-in.

### userland#243: native WatchPaths / KeepAlive.PathState

- **State today:**
  - `launchctl.c:1376` → `distill_fsevents()` (`:1616-1650`) rewrites these keys into
    `com.apple.fsevents.matching` LaunchEvents, which nothing delivers, so they're silently inert.
  - `core.c` lacks the `PATH_*` and `DIR_NOT_EMPTY` semaphores, vnode watches and the poll
    fallback.
- **The ticket's motivations are stale:**
  - #278 is closed, solved by prebuilt hints;
  - the getty plist was merged and uses `test -c`;
  - #54 was decided "manual mounts".
  - No shipped plist uses these keys.
- **If approved, one userland PR (M, about 400-450 lines):**
  - Port the launchd-392.39 (`apple-oss-distributions/launchd`) semaphore watch code into
    `core.c`.
  - Use `O_PATH|O_CLOEXEC|O_NONBLOCK|O_NOCTTY` locally. Don't change the shared `O_EVTONLY`
    shim.
  - Fall back to polling on `ENOTSUP|EINVAL|EOPNOTSUPP`.
  - Stop calling `distill_fsevents()` on FreeBSD.
  - Convert **no** plists.
  - Land it after #258.
- **Risk:** low, because the code is dormant with no consumer. CI only compiles it and runs the
  ordinary import paths.

### nextbsd#164: sshd socket activation

- **Blocked:**
  1. `fileport_makeport` and `fileport_makefd` are ENOSYS stubs
     (`freebsd-shims/System/sys/fileport.h:25-41`), so no plist `Sockets` entry can reach launchd.
  2. `launchproxy` (needed for `inetdCompatibility`) isn't built or installed
     (`build-userland.sh:523-541`), and it needs an `audit_session` shim.
- **Current setup:** `com.openssh.sshd.plist` runs `sshd-keygen-wrapper` → `sshd -D`. CI never
  touches sshd, so CI as-is can neither break nor validate this ticket.
- **Recommendation:** remove from E2, or mark it blocked on a new "launchd `Sockets` / fd passing"
  ticket. Standalone `sshd -D` is the better shape for a rescue daemon anyway.
- **Later work, once unblocked:** (1) fd passing (kernel fileports or an `SCM_RIGHTS` fallback);
  (2) build `launchproxy`; (3) the plist with `Sockets` + `sshd -i`, plus a separate keygen
  one-shot job.

---

## Decisions needed from the maintainer (E2)

| # | Question | Default if no answer |
|---|---|---|
| 1 | #257: full PF_ROUTE port now? | **Decided:** yes, as a stopgap; native `PF_SYSTEM` is being studied |
| 2 | #69: is a comment on the ticket an acceptable deliverable? Any launchctl 2.0 verb wanted (even `version`)? | Comment; no 2.0 verbs |
| 3 | Close #259 (fixed by #331) and #69 (after the audit comment)? | Maintainer closes |
| 4 | Fix the stale board Epic field on #410, #323, #164 and userland#243 to E12? | Maintainer |
| 5 | #505: is "silent" measured from the kernel handoff (the loader banner and countdown stay for CI)? Split loader silence, `login` `LOG_CONS` and splash into new tickets? | Yes; yes |
