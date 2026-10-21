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

## Summary

| Ticket | Repo(s) | Status | Size | Plan |
|---|---|---|---|---|
| [userland#259](https://github.com/nextbsd/nextbsd-userland/issues/259) MACH_SEND_INVALID_DEST at boot | — | **Already fixed** by `2ad3cf8` / userland PR #331 | — | Close and link #331 |
| [userland#258](https://github.com/nextbsd/nextbsd-userland/issues/258) console NOTE_REVOKE EINVAL | userland | Valid | S | Wave 1 |
| [userland#257](https://github.com/nextbsd/nextbsd-userland/issues/257) PF_SYSTEM → PF_ROUTE | userland | Valid | S–M | Wave 1 |
| [nextbsd#322](https://github.com/nextbsd/nextbsd/issues/322) gate `[init]` output | nextbsd | Valid (ticket's sketch is wrong) | S | Wave 1 |
| [nextbsd#323](https://github.com/nextbsd/nextbsd/issues/323) miniroot single-user tty | nextbsd | Valid | S–M | Wave 2 (after #322) |
| [nextbsd#505](https://github.com/nextbsd/nextbsd/issues/505) silent normal boot | kernel, overlays | Valid; **add to the E2 board** | S (core) | Wave 1 (kernel), Wave 2 (overlays comment); split deferred parts |
| [nextbsd#281](https://github.com/nextbsd/nextbsd/issues/281) retire rc.d / `service` shim | compat, userland, overlays | Valid, about half done | M | Wave 1 (compat), Wave 2 (userland shim), then a compat rebuild |
| [nextbsd#69](https://github.com/nextbsd/nextbsd/issues/69) launchctl coverage audit | userland | Audit done (below) | S | Post the audit, close; optional cleanup PR in Wave 2 |
| [nextbsd#410](https://github.com/nextbsd/nextbsd/issues/410) friendly panic screen | kernel | Valid | S–M | **Out of E2 (maintainer, 2026-10-21).** Design kept below for later |
| [userland#243](https://github.com/nextbsd/nextbsd-userland/issues/243) WatchPaths / PathState | userland | Valid, but **no consumer left** | M | **Needs a decision**: groundwork now, or defer |
| [nextbsd#164](https://github.com/nextbsd/nextbsd/issues/164) sshd socket activation | userland (+kernel) | **Blocked**: no fd passing | L | Recommend deferring out of E2 |

## Execution waves

**Wave 1 (no decisions needed; independent PRs in parallel):**
1. userland: #258
2. userland: #257, the full PF_ROUTE port, unless the maintainer prefers only silencing the error
3. nextbsd: #322
4. nextbsd-kernel: #505 PR A (`kern_cons` mute from `cninit`)
5. nextbsd-freebsd-compat: #281 PR-A (`scripts/collisions` entry; does nothing until PR-B ships)

**Wave 2 (stacked on Wave 1):**
1. nextbsd: #323, on top of #322 (same `build.sh` heredoc)
2. nextbsd-userland: #281 PR-B, the `service` shim. Merge it after compat PR-A, then re-run
   nextbsd-freebsd-compat main. Don't dispatch nextbsd-pkg until that rebuild finishes.
3. nextbsd-overlays: #505 PR B (comment-only `nextbsd.conf`), after kernel PR A
4. nextbsd-overlays: #281 PR-C (comment-only), optional
5. nextbsd-userland: #69 cleanup PR (F1+F2+F3, `launchctl.c` only), optional

**Wave 3 (after maintainer decisions):** #243, if approved. #410 is out of E2.

**Wave 1 PRs (opened 2026-10-21, all CI green):** userland
[#335](https://github.com/nextbsd/nextbsd-userland/pull/335) (#258),
[#336](https://github.com/nextbsd/nextbsd-userland/pull/336) (#257), nextbsd
[#538](https://github.com/nextbsd/nextbsd/pull/538) (#322; also silences the `vfs.pivot` line), kernel
[#291](https://github.com/nextbsd/nextbsd-kernel/pull/291) (#505; also exempts `RB_ASKNAME`), compat
[#58](https://github.com/nextbsd/nextbsd-freebsd-compat/pull/58) (#281 PR-A).

**Kernel event socket follow-up:** #257 uses a routing socket, as configd, IPConfiguration,
mDNSResponder and WLAN already do. The maintainer wants native Darwin `PF_SYSTEM` kernel events
supported instead. Its viability study is in the nextbsd-kernel wiki
([Kernel-Event-Socket-PF_SYSTEM](https://github.com/nextbsd/nextbsd-kernel/wiki/Kernel-Event-Socket-PF_SYSTEM)).
#336 stays as the stopgap until that lands.

**Patch numbering in nextbsd-kernel:**
- #505 → `0062-kern_cons-mute-from-cninit-for-boot_mutemsgs.patch`
- #410 (out of E2) would take the next free number when it is picked up

Each patch is generated against `releng/15.1` with every earlier patch in `series` applied.

**Merge-order conflicts to watch:**
- #258, #243 and #69-F5 all touch `core.c`.
- #243 and #69-F2/F3/F6 both touch `launchctl.c`, in different regions.
- #322 and #323 edit the same heredoc in `build.sh`.

---

## Per-ticket detail

### userland#259: already fixed

- **Fix:** commit `2ad3cf8` (PR #331, merged 2026-10-21, which closed #330) wraps
  `vproc_mig_get_listener_port_rights()` and its `job_assumes_zero` in `#ifndef __FreeBSD__`
  (`src/launchd/src/core.c:4806-4826`). The assert can no longer be compiled in on NextBSD.
- **Action:** close as completed with a link to #331. The ticket's "grep console for core.c:4824"
  item is test infrastructure (won't-do), and it couldn't work anyway because stderr isn't on
  serial.

### userland#258: console NOTE_REVOKE watch

- **Root cause:** `jobmgr_init_session()` arms `EVFILT_VNODE`/`NOTE_REVOKE` on
  `fileno(launchd_console)` (`core.c:7379-7381`, opened at `launchd.c:196-201`). FreeBSD devfs ttys
  support only `EVFILT_READ`/`EVFILT_WRITE`, so the call fails with EINVAL.
- **Fix:** wrap that `kevent_mod(...)` in `#ifndef __FreeBSD__`, with a comment explaining that on
  FreeBSD getty and login revoke their own ttys. Leave the handler at `core.c:4492` as harmless dead
  code. Say in the PR that an `EVFILT_READ`/`EV_EOF` substitute was considered and rejected (the fd
  is write-only, and there's no real revoke scenario).
- **Size and risk:** about 3 lines, very low risk. Every boot runs `jobmgr_init_session(System)`.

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

### nextbsd#322: gate `[init]` output behind verbose boot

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

### nextbsd#281: retire rc.d, launchd-native `service`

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

## Decisions needed from the maintainer

Each question has a default. Wave 1 doesn't depend on any of them.

| # | Question | Default if no answer |
|---|---|---|
| 1 | #257: full PF_ROUTE port, or only silence the error (quiet skip)? | **Decided:** full port as a stopgap; native `PF_SYSTEM` is being investigated |
| 2 | #243: land as dormant groundwork, or defer/close until a consumer exists? | **Defer** (not started) |
| 3 | #243: delete `distill_fsevents()` or keep it under `#ifndef __FreeBSD__`? | Keep under `#ifndef` |
| 4 | #164: remove from E2 and file a "launchd Sockets / fd passing" ticket? | Yes, defer |
| 8 | #505: is "silent" measured from the kernel handoff (loader banner and countdown stay for CI)? | Yes |
| 9 | #505: split loader silence, `login` `LOG_CONS` and splash into new tickets? | Yes |
| 10 | #323: is `script(1)` + pty acceptable, versus a C helper for a `/dev/console` controlling tty? | `script(1)` |
| 11 | #281: keep FreeBSD `onestart`-style verbs in the shim permanently? | Yes (CI uses them) |
| 12 | #281: who runs the compat rebuild after PR-B merges? | Maintainer |
| 13 | #69: is a comment on the ticket an acceptable deliverable? Any launchctl 2.0 verb wanted (even `version`)? | Comment; no 2.0 verbs |
| 14 | Close #259 (fixed by #331) and #69 (after the audit comment)? | Maintainer closes |
