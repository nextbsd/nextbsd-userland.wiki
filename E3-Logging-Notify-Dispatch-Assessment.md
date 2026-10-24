# E3: Logging, notify & the dispatch runtime — grooming assessment

Epic: [nextbsd/nextbsd#436 E3 Logging, notify & the dispatch runtime](https://github.com/nextbsd/nextbsd/issues/436) ·
Read first: [nextbsd-libxpc-libdispatch-scoping](https://pkgdemon.github.io/nextbsd-libxpc-libdispatch-scoping.html)

Assessed 2026-10-22 against nextbsd-userland `8db6c4b` (#377). E1 ([#434](https://github.com/nextbsd/nextbsd/issues/434))
and E2 ([#435](https://github.com/nextbsd/nextbsd/issues/435)) were both closed at that point. This was a
read-only review: code, git history, PRs and recent CI logs. Nothing was built or booted, and no ticket
has been changed.

## The question

The goal is to make **fully silent normal boot** ([#540](https://github.com/nextbsd/nextbsd/issues/540))
and what it depends on the priority. The other question: after E1 and E2, are any of the remaining
libdispatch, libnotify, libxpc and CoreFoundation tickets not worth the risk to the stability that took
so long to reach?

## Summary

**#540 depends only on #541, and #541 needs no libdispatch, libxpc or libnotify changes.** Every
other ticket can be closed, deferred or done separately without blocking silent boot.

Before you mark anything won't-do, note:
- **E1 removed the cause behind several of these tickets.** Since E1 we have native `EVFILT_MACHPORT`,
  port names that are not fds, and the kqueue flag-ABI fix (#369/#373).
- **The removal epics are gone.** The libxpc and libdispatch removal epics (userland#152/#153) were
  closed as not planned. Tickets written as steps toward removing them have lost their reason.

| Ticket | Area | Still applies? | Recommendation | Touches dispatch/xpc/notify internals? |
|---|---|---|---|---|
| [nextbsd#541](https://github.com/nextbsd/nextbsd/issues/541) launchd log drain | syslogd | Yes, not started | **DO (1st)** | No (~5 lines in `syslogd.c`) |
| [nextbsd#540](https://github.com/nextbsd/nextbsd/issues/540) fully silent boot | launchd | Yes, designed | **DO (2nd)** | No |
| [userland#169](https://github.com/nextbsd/nextbsd-userland/issues/169) four disabled syslogd features | syslogd | Yes; the deadlock behind it is very likely gone | **SPLIT**: klog_in + udp_in + vnode monitor **DO**; SIGHUP **DEFER** | No (re-enable flags) |
| [nextbsd#160](https://github.com/nextbsd/nextbsd/issues/160) hostnamed notify_post | hostnamed | Yes; the cause is gone, the skip is still in | **DO, re-scoped** | No |
| [userland#145](https://github.com/nextbsd/nextbsd-userland/issues/145) libnv out of libxpc | libIOKit | Yes; a real wire-format bug | **DO, re-scoped** (relink only, no split) | Light (hide libxpc's `nvlist_*`) |
| [userland#188](https://github.com/nextbsd/nextbsd-userland/issues/188) libnotify os_alloc_once | libnotify | Yes, still broken | **DEFER until after #540/#541**, then DO carefully | **Yes, the riskiest ticket in E3** |
| [nextbsd#379](https://github.com/nextbsd/nextbsd/issues/379) symbol-version base dispatch | libdispatch | Not yet (no process co-loads both) | **DEFER**: make it a prerequisite of wiring pam_launchd | Linker only |
| [userland#312](https://github.com/nextbsd/nextbsd-userland/issues/312) arm64 MACH_RCV_TIMED_OUT | libdispatch | Not seen since 2026-09-25 | **WON'T DO** (not reproducible; closed 2026-10-22) | No, and it shouldn't |
| [userland#141](https://github.com/nextbsd/nextbsd-userland/issues/141) CF run loop | CoreFoundation | Yes, but nothing shipping uses it | **DEFER** until a run-loop consumer (GNUstep) lands | No |
| [userland#149](https://github.com/nextbsd/nextbsd-userland/issues/149) IOKitNotify revert to pthread loop | libIOKit | Its premise is obsolete | **WON'T DO** | Would *undo* working Darwin-pattern code |

**#149** and **#312** are closed as won't-do. **#188, #379 and #141** are safe to park: none of them blocks
silent boot. **#188** is a real bug that keeps leaking memory, so mark it deferred rather than won't-do.

## Critical path: #541 → #540

### What prints on a normal boot today

All paths below are under `src/launchd/src/`.

| What | Where | Note |
|---|---|---|
| Every `LOG_CONSOLE` message is echoed to the console, with no verbose check | `log.c:222` | Includes "has started up" (`launchd.c:215`), `early-init:` (`launchd.c:349-362`), `root-rw:` (`launchd.c:387-494`) and about 34 sites in `core.c` |
| The console is opened unconditionally | `launchd.c:201` | |
| The "Could not open %s" line | `log.c:55` | |
| stdio of the `launchctl bootstrap -S System` job goes to `/dev/console` | `core.c:7391-7392` | |
| Verbose boot is never detected, so `launchd_verbose_boot` (`core.c:948`) is always false | `runtime.c:1547` | Reads `kern.bootargs`, which doesn't exist on NextBSD; same in `support/launchctl.c:4865` |

### Why #540 needs #541

The only place launchd's log messages ever go today is the console. Its queue (`_logmsg_add`, `log.c:~70-107`)
is never drained. If #540 gated the console before #541, the messages would just be lost.

### #541 is already mostly there

| Side | What exists | Where |
|---|---|---|
| launchd | `job_mig_log_drain` (root-only) | `core.c:8428` |
| launchd | `launchd_log_drain`: holds a send-once reply and returns `MIG_NO_REPLY` | `log.c:382` |
| launchd | `_launchd_log_uncork_pending_drain` | `log.c:276` |
| libxpc | `xpc_pipe_try_receive` already handles `MIG_NO_REPLY` | `xpc_misc.c:~557` |
| liblaunch | `_vprocmgr_log_drain`: a plain blocking MIG call, no dispatch or xpc | `libvproc.c:826` |
| syslogd | `launchd_callback` → `process_message(SOURCE_LAUNCHD)` | `daemon.c:1529` |

The only missing piece is the loop that Apple's syslog-217.1.4 `syslogd.c:695-703` had. Our modern
vendored syslogd dropped it:
```c
dispatch_async(dispatch_get_global_queue(DISPATCH_QUEUE_PRIORITY_DEFAULT, 0), ^{
    for (;;) _vprocmgr_log_drain(NULL, NULL, launchd_callback);
});
```
syslogd already uses this pattern to park `database_server` (`syslogd.c:826`). If you'd rather not depend
on the dispatch worker pool, a plain pthread like bsd_in also works.

**Risk: low to moderate.**
- **PID 1 can't block on it.** The reply goes over a send-once right, which bypasses queue limits.
- **A hang is contained** to that one syslogd thread.
- **One untested path:** the deferred-reply path has never run on NextBSD. After a syslogd restart, `os_assumes_zero(launchd_drain_reply_port)`
  (`log.c:384`) needs dead-name notification to work, which nextbsd-kernel#313 should provide.
- **Expected:** a burst of boot messages at the first drain.

### #540 plan

1. **PR A:**
   - add a `nextbsd_verbose_boot()` helper (`debug.bootverbose` / `RB_SINGLE`), used by launchd's `do_file_init` and launchctl;
   - gate `log.c:222`, `log.c:55` and the bootstrap stdio at `core.c:7391` behind it.
2. **PR B:** the getty plist change for loginwindow mode. It can land before userland#372 (Aqua/LoginWindow
   sessions, E11), but stays inert until a loginwindow job exists.

**CI risk is low:** CI boots `-v`, so every gate stays open there. Check that the smoke markers still print.

No other open ticket blocks the text-getty silent boot. nextbsd#272 (console-handoff spike) is
related, not a blocker.

## Ticket-by-ticket

### userland#169: four syslogd features disabled by the dispatch_resume deadlock

**History.** All four were turned off together in `2a8d774` (2026-05-20, task #39/#41) because
`dispatch_resume()` blocked in `mach_msg_send` on libdispatch's old HAVE_MACH registration path. Since then:
- `f9bb71b` (#261) removed the Mach polling shim;
- `79c769f` (#369) fixed the EV_UDATA_SPECIFIC/EV_VANISHED vs EV_FORCEONESHOT/EV_KEEPUDATA flag collision;
- E1 made port names separate from fds.

**Evidence the deadlock is gone.** The same kind of source now resumes fine in daemons that boot today:
- notifyd: signal sources (`notifyd.c:1514-1536`) and a vnode source (`pathwatch.c:427`);
- hostnamed: signal sources (`hostnamed.c:191-201`);
- syslogd: three of its own vnode monitors (`asl_action.c:482, 737, 838`).

This is strong circumstantial evidence, not a minimal repro.

| Feature | At HEAD | Value | Recommendation |
|---|---|---|---|
| klog_in | `syslogd.c:90` `activate_klog_in = 0`; `klog_in.c:113-116` is Apple's READ source on `/dev/klog` | **High.** With the kernel console muted (nextbsd-kernel#291) and #540 heading for silent boot, nothing persistently records kernel messages. Apple routes `Sender kernel` to system.log. | **DO.** It runs before bsd_in, so a hang would stop `/var/run/log` from being created; the existing SYSLOGD-PROC-OK and login gates catch that. Land it by itself, not in the same PR as #541. |
| udp_in | `syslogd.c:104` `= 0` | ~None. Its NetworkListener is commented out in the plist, as on Apple, so init returns early (`udp_in.c:136-141`) | **DO** as a parity one-liner alongside klog_in |
| ASL vnode delete-monitor | Only `_text_file_open` skips it (`asl_action.c:914-925`) | Low | **DO** (identical to code that already runs) |
| SIGHUP reload | `syslogd.c:737` `SIG_IGN`; the source is replaced by a comment (`:873-879`) | Low. Nothing sends syslogd SIGHUP; restarting through launchctl works | **DEFER**, split to [userland#378](https://github.com/nextbsd/nextbsd-userland/issues/378). The reset path has never run on NextBSD |

Suggested follow-up, not part of this ticket: `bsd_in.c:42` still uses the poll-thread workaround from before #373.
Apple's READ source could come back later.

### nextbsd#160: hostnamed notify_post

- **The cause is gone.** The May diagnosis blamed libnotify's lazy `mig_get_special_reply_port`; `682ae0f` (2026-06-22)
  removed that, see `notify_ipc.defs:44-47`.
- **notify_post already works elsewhere.** syslogd, a long-running dispatch daemon, calls it today
  (`daemon.c:1047`), with green NOTIFY-OK / HOSTNAMED-OK markers in CI.
- **The skips are still in place:** `notify_post` (`src/hostnamed/vendored/set-hostname.c:108-130`) and `notify_register_dispatch` (`:705-716`).
  The second prints "skipped notify_register_dispatch (bring-up workaround)" on every boot, into
  `/var/log/hostnamed.stderr`. There are also temporary debug `fprintf`s at `:644-716`.

**DO, re-scoped:** restore the vendored Apple calls exactly as written, not the `dispatch_async`
workaround in the ticket body (that isn't Apple's pattern), and remove the bring-up prints.
- **Risk is limited to hostnamed.** A crash loop would trip the HOSTNAMED-* markers.
- **Follow-up:** restore mDNSResponder's matching `notify_register_dispatch` (`mDNSPosix/mDNSConfigStore.c:85-95`).

### userland#145: libnv out of libxpc

This is no longer just tidy-up; it is a real bug. **It was found by reading the code and has not been reproduced.**

**The mismatch:**

| | Library | List header | Pair header |
|---|---|---|---|
| Packs the property data | Kernel (`iokit_registry.c:472`), base FreeBSD libnv | 19 bytes | includes `nvph_nitems` |
| Unpacks it | libIOKit, through libxpc's private copy (`src/libIOKit/Makefile:82` `-lxpc`, `IOKitMatching.c:18`) | 20 bytes, extra `nvlh_type` (`subr_nvlist.c:118`) | no `nvph_nitems` (`subr_nvpair.c:97`) |

**Effect:** `IORegistryEntryCreateCFProperties` (`IOKitMatching.c:177`) should fail on every call. That breaks:
- launchctl `bootrootProp` (`launchctl.c:4835`);
- OSKext;
- ioreg.

This same mismatch was already worked around once, for match criteria (`IOKitMatching.c:283`). CI doesn't run
`iokitmatchtest` (`build-userland.sh:626`), so it never notices.

**DO, re-scoped:**
- **Relink libIOKit** against base `-lnv` / `<sys/nv.h>`, with the 3-argument `nvlist_unpack`.
- **In the same PR, hide libxpc's exported `nvlist_*`** (or link libxpc `-Bsymbolic`), so a process that loads both
  libraries can't interpose on them.
- **Leave libxpc's own copy alone.** No split; the "libxpc removal Phase 2" reason is gone.
- Retitle the ticket. It is useful to E6 ([#439](https://github.com/nextbsd/nextbsd/issues/439)).

### userland#188: libnotify os_alloc_once

**Still broken.** `src/Libnotify/freebsd-shims/os/alloc_once_private.h` ignores the token and calls
`calloc` on every call. `notify_client.c:534` uses it, so:
- `notify_check`, `notify_get_state` and `notify_cancel` never find their tokens;
- ASL filter changes (`asl.c:546-559`, `:1002-1015`) are never seen, so `syslog -c` does nothing;
- every call leaks a globals struct, two hash tables and a notifyd port.

The copy in `src/syslog/freebsd-shims/` has no callers. PR #127 was closed unmerged on 2026-09-01; its branch
`fix/78-alloc-once` (`bddaabd`) still exists.

**Risk: the highest in E3.**
- **What went wrong before:** on #127's arm64 A/B, ASL send success fell from 75% to 25% and wedged. Re-registering
  on every call had been hiding a broken MACH_RECV delivery path.
- **That path is fixed now:** `f20893d` (EV_CLEAR on the knote) and #369 fix it.
- **Shared memory should keep sends cheap.** `notify_register_check` falls back to shared memory once `shm_attach` succeeds
  (`notify_client.c:976-998`), so the per-send cost should be a memory read. Nobody has confirmed that
  `shm_open` works at runtime on NextBSD.

**DEFER until after #540/#541, then DO carefully, alone.**
- **Rebase #127's libnotify half** (a slot table in a `.c` file) and delete the dead syslog copy.
- **Two done-when items conflict with the CI-only rule:** the new token-lifecycle boot test and the arm64
  hardware A/B. Drop them, or run the A/B manually.
- **Don't mark it won't-do:** the bug is real and leaks for as long as it stays.

### nextbsd#379: symbol-version base dispatch

**No process co-loads both dispatch libraries today.** Gershwin ships its own non-Mach libdispatch in
`/System/Library/Libraries` and doesn't use xpc, notify or bootstrap.

**A concrete trigger is coming:**
1. `pam_launchd.so.6` links `libsystem_dispatch` (`build-userland.sh:1086-1118`, "NOTHING references it yet").
2. Gershwin's LoginWindow is a GNUstep app that links `-lpam`.
3. Once pam_launchd is in its session stack, one process loads both dispatches. rtld would then bind
   pam_launchd's calls to *Gershwin's* build, the reverse of the direction the ticket expects.

**DEFER**, and make it a prerequisite of the pam.d change that adds pam_launchd. It's a version script only,
with no API change, so the risk is low. It is the nearest ELF equivalent of Darwin's two-level namespace.

### userland#312: arm64 MACH_RCV_TIMED_OUT

- **Last seen:** the only `0x10004003` / `LIBDISPATCH-MACH-FAIL` hit is run 36144827802 (2026-09-25).
- **Quiet since:** zero hits across the 200 most recent runs (to 2026-10-22). The failures in that window were the
  IPCFG flake, login failures and one panic.
- **Adjacent kernel work:** nextbsd-kernel #270/#272 (2026-10-20) touch the same wakeup path.
- **This may be test strictness, not a libdispatch bug.** The source is level-triggered (`EV_DISPATCH`, no
  `EV_CLEAR`; `event/event_kevent.c:3339-3353`), and Apple's handlers tolerate an empty receive. The test
  treats one empty receive as a failure, and its comments still describe the retired polling backend.

**WON'T DO: not reproducible** (closed 2026-10-22). Don't go looking for a barrier in libdispatch's kevent code without a
reproduction; that is how earlier instability started. Reopen it with the run link if the signature comes back.

### userland#141: CoreFoundation BSD run loop

**Both bugs are still in the code:**
- a shadowing local `timeout = {0,0}` at `CFRunLoop.c:690`;
- no `TARGET_OS_BSD` case in the Source1 arm (~`:3259`).

There's also a 16-timer cap at `:522`, which upstream says crashes once exceeded. `WARNS?=0` hides the shadowing
warning.

**But nothing that ships calls `CFRunLoopRun*`.** The only callers are libdispatch tests and scrltest;
daemons use dispatch.

**DEFER** until a run-loop consumer (GNUstep/NSRunLoop) lands. Re-scope the ticket to "pick up upstream
swift-corelibs-foundation #5188 (BSD Source1) and #5539 (FreeBSD eventfd/timerfd)". The small fix (drop the
shadowing local, add `|| TARGET_OS_BSD`) is low risk and touches only CF, if you'd rather do it now.

### userland#149: revert IOKitNotify to pthread + mach_msg

**WON'T DO.** This was a step in the libdispatch-removal plan, which was closed as not planned.
- **The current code works.** IOKitNotify uses a dispatch `MACH_RECV` source (`IOKitNotify.c:335-353`, from `05a674f` / #262),
  and nothing shows it broken.
- **It matches Apple.** Apple's IOKitUser implements `IONotificationPortSetDispatchQueue` the same way.
- **It already tolerates #312.** A timed-out receive just ends the drain loop (`IOKitNotify.c:237`).
- **Nothing left to do:** the stale header comment the ticket also lists was fixed in `c9c5207`.

If DiskArbitration's queue is ever reworked, that belongs to E15 ([#471](https://github.com/nextbsd/nextbsd/issues/471)).
Also drop the #149 cross-reference from #169's body.

## Recommended order

1. **nextbsd#541:** restore `_vprocmgr_log_drain` in syslogd.
2. **nextbsd#540 PR A:** the verbose-boot helper, then gate launchd's console echo and the bootstrap stdio behind it.
3. **userland#169:** klog_in + udp_in + the vnode monitor, in its own PR so a boot regression can be traced to it.
4. **nextbsd#540 PR B:** the getty/loginwindow plist.
5. **nextbsd#160:** hostnamed notify calls as Apple wrote them.
6. **userland#145:** relink libIOKit to base libnv and hide libxpc's nvlist symbols.
7. **Later, one at a time:** userland#188 (libnotify), userland#378 (SIGHUP), nextbsd#379 (paired with pam_launchd).
8. **Park:** userland#141 (until GNUstep).
9. **Closed as won't-do:** userland#149, userland#312.

Steps 1–4 make up the silent-boot deliverable, and none of them touches libdispatch, libxpc or libnotify internals.

## Applied 2026-10-22

- **Retitled and rescoped:**
  - nextbsd#160: Apple's notify calls as vendored
  - userland#145: link base libnv; labelled `bug`
  - userland#169: re-enable klog_in, udp_in and the vnode monitor
- **Split:** SIGHUP reload is now [userland#378](https://github.com/nextbsd/nextbsd-userland/issues/378) (`status:parked`), added to the epic.
- **`status:parked`:** userland#188, nextbsd#379, userland#141, each with a comment giving the unpark condition.
- **Closed as not planned (`wontfix`):** userland#149, userland#312.
- **Ordering and dependency comments:** nextbsd#541 and nextbsd#540.

## Completed 2026-10-22

All merged to nextbsd-userland `main`. Each one passed the existing CI as-is (build plus amd64/arm64 boot smoke).

| Ticket | PR | Note |
|---|---|---|
| nextbsd#541 launchd log drain | #379 | |
| nextbsd#540 silent boot | #380, #381 | A: verbose = `debug.bootverbose` or `RB_SINGLE` (launchctl-842's `-v`/`-s` rule); B: no video getty while Gershwin loginwindow is loaded |
| userland#169 klog_in / udp_in / vnode monitor | #383, #385 | #385: launchd no longer opens `/dev/klog` (only one reader allowed), so syslogd's klog_in can |
| userland#145 libIOKit → base libnv | #384 | libxpc's private `nvlist_*` are now hidden |
| userland#188 libnotify os_alloc_once | #386 | CI passed twice on both arches. It was also the root cause of #160's `notify_register_dispatch` failure |
| nextbsd#160 hostnamed notify | #382 | Passed only once rebased onto #386 |
| userland#378 SIGHUP reload | #387 | Apple's signal source restored |

**Still open, parked:**
- nextbsd#379: waits for pam_launchd to be wired into the PAM stack.
- userland#141: waits for a run-loop consumer (GNUstep).
- userland#388 (new): SIGHUP reset races NextBSD's inline message output. Rare: only newsyslog sends SIGHUP.

**Needs maintainer verification on hardware** (CI always boots `-v`):
- Silent normal boot.
- `boot -s`.
- loginwindow mode.
- Kernel and launchd lines appear in `/var/log/system.log`.
