# E4: Darwin kernel events (`PF_SYSTEM`) — completion plan

Epic: [nextbsd/nextbsd#437 E4 Networking & configd](https://github.com/nextbsd/nextbsd/issues/437) ·
Kernel study: [Kernel-Event-Socket-PF_SYSTEM](https://github.com/nextbsd/nextbsd-kernel/wiki/Kernel-Event-Socket-PF_SYSTEM)

Scoped 2026-10-21 against nextbsd-kernel `bec15fa`, nextbsd-userland `9ed5054`, nextbsd-freebsd-compat
`b9a8309`, FreeBSD `releng/15.1` `95719d8`, XNU `xnu-12377.1.9`, and Apple configd-1405.100.8,
bootp-534.100.6, mDNSResponder-2600.140.3 (the last release with `mDNSMacOSX/`) and launchd-842.

## Direction

NextBSD follows Darwin's patterns, not POSIX substitutes. On Darwin:
- **`PF_SYSTEM` kernel events (`KEV_*`)** are how components learn about network changes.
- **`PF_ROUTE`, the routing socket,** is used mainly to *write* routes.

Today NextBSD's kernel has no `PF_SYSTEM`. So configd, IPConfiguration, mDNSResponder (its POSIX
layer) and launchd ([userland PR #336](https://github.com/nextbsd/nextbsd-userland/pull/336)) all
*listen* on `PF_ROUTE` instead.

This plan:
1. adds `PF_SYSTEM` to the kernel;
2. moves every listener to the Darwin path;
3. restores the configd state keys and notifications that Apple components expect.

`PF_ROUTE` listening stays only as a fallback for kernels without `PF_SYSTEM`.

## Ground rules

- **The only acceptance gate is existing CI passing as-is:** the build plus the pinned
  nextbsd-ci boot smoke on amd64 and arm64.
- No new tests, no nextbsd-ci or marker changes, and no hardware verification.
- Agents open non-draft PRs and never merge.
- Prose says "NextBSD". "FreeBSD" appears only for upstream code, the `__FreeBSD__` macro, or
  "inherited from FreeBSD".
- **CI reach:** CI exercises builds, the boot path, and boot-time link and address events.
  It **cannot** produce duplicate addresses, ARP collisions or router expiry. `KEM-LINK-OK` is
  satisfied by configd's startup snapshot, so a dead event path can still pass.

## Key decisions (defaults used unless the maintainer says otherwise)

| # | Decision | Default |
|---|---|---|
| D1 | `AF_SYSTEM` number | **39 (`AF_VENDOR00`), decided by the maintainer.** Darwin's 32 is FreeBSD's `AF_NETGRAPH`, so using it would rule out netgraph, including FreeBSD's netgraph-based Bluetooth stack |
| D2 | Who owns the ABI headers | **nextbsd-kernel** owns BSD clean-room `sys/kern_event.h`, `sys/sys_domain.h` and `net/net_kev.h`. Userland copies them into its sysroot from the `.kernel` checkout its CI already makes, the way it gets the Mach `.defs` |
| D3 | Darwin structs that Darwin spreads across `if_var.h` and `in{,6}_var.h` | Fold them into `net_kev.h`, so we don't shadow FreeBSD headers |
| D4 | Kernel-only API (`kev_msg`, `kev_post_msg`) | Inside `sys/kern_event.h` under `_KERNEL` |
| D5 | Kernel wiring | A `src-overlay` + `files.kev` step in `build.yml`, like `vfs_pivot` |
| D6 | Interface rename | Report it as detach + attach |
| D7 | VNET / privilege | Deliver only within the socket's own vnet; no privilege check (same as Darwin and rtsock) |
| D8 | kern_control (`SYSPROTO_CONTROL`) | Reserve the number now; defer the protocol until a consumer exists (netstat, utun) |
| D9 | mDNSResponder | **Required** move to the Darwin pattern: a `PF_SYSTEM` link listener, with addresses taken from configd's `Interface/*` keys, as in `mDNSMacOSX` |
| D10 | configd plist building | Keep building plists by hand in the link monitor (no CoreFoundation in configd yet) |
| D11 | IPv6 router expiry | Fix in userland: ipconfigd tracks router lifetime instead of installing a static `::/0`. `KEV_INET6_DEFROUTER` only drives the notify key |

## Tickets and order

All 19 tickets were filed on 2026-10-21 as sub-issues of #437, with board Epic = E4.

### Kernel (nextbsd-kernel)

| ID | Title | Depends on | Size |
|---|---|---|---|
| **K0** [kernel#292](https://github.com/nextbsd/nextbsd-kernel/issues/292) | kernel-events: BSD clean-room ABI headers (`sys/kern_event.h`, `sys/sys_domain.h`, `net/net_kev.h`); delete the unused APSL `apple/sys/kern_event.h` and `sys_domain.h` | D1 | S |
| **K1** [kernel#293](https://github.com/nextbsd/nextbsd-kernel/issues/293) | kernel-events: `PF_SYSTEM`/`SYSPROTO_EVENT` socket and EVENTHANDLER-backed link/address events | K0 | M (~650 lines in the overlay) |
| **K2** [kernel#294](https://github.com/nextbsd/nextbsd-kernel/issues/294) | kernel-events: `KEV_DL_SIFFLAGS` and `KEV_DL_SIFMTU` via an `rt_ifmsg` hook (patch) | K1 | S |
| **K3** [kernel#295](https://github.com/nextbsd/nextbsd-kernel/issues/295) | kernel-events: DAD completion/duplicate hook → Darwin-timed `KEV_INET6_NEW_USER_ADDR` (patch) | K1 | S |
| **K4** [kernel#296](https://github.com/nextbsd/nextbsd-kernel/issues/296) | kernel-events: `KEV_INET_ARPCOLLISION` hook (patch) and `KEV_INET6_DEFROUTER` via `rib_subscribe` | K1 | S |

**Design details are in the kernel study.**
- **Line-number corrections:** the vfs_pivot step is at `build.yml:239-249`; `AF_VENDOR00` is at
  `sys/socket.h:280`.
- **More departure/arrival sites:** `ifnet_departure_event` also fires at `if.c:1164`, and on
  rename at `:3158`/`:3186`.
- **K2:** `rt_ifmsg` passes mask 0 for both link and MTU changes (`if.c:2154`, `:2756`), so
  `kev_net.c` keeps the last-seen flags and MTU itself.
- **Hook patches:**
  - Declare them in subsystem headers, not `sys/eventhandler.h`.
  - Keep them self-contained, because nextbsd-kernel-extensions applies the series without
    the overlay.
  - They are inert without subscribers.
- **Naming:** don't name a new file `kern/kern_event*.c`, because `build.yml:117` appends to
  FreeBSD's `kern/kern_event.c`.

### Userland (nextbsd-userland), can land now on `PF_ROUTE`

| ID | Title | Depends on | Size |
|---|---|---|---|
| **N1** [userland#337](https://github.com/nextbsd/nextbsd-userland/issues/337) | libSystemConfiguration: add KernelEventMonitor schema constants and `_SC_NOTIFY_NETWORK_CHANGE` | — | S |
| **N2** [userland#338](https://github.com/nextbsd/nextbsd-userland/issues/338) | configd: publish `State:/Network/Interface/<if>/IPv4` and `/IPv6` | N1 | M |
| **N3** [userland#339](https://github.com/nextbsd/nextbsd-userland/issues/339) | configd + ipconfigd: post `com.apple.system.config.network_change` | N2 (address trigger) | S |
| **N4** [userland#340](https://github.com/nextbsd/nextbsd-userland/issues/340) | hostnamed: restore the `network_change` registration and the `com.apple.system.hostname` post | N3 | S |
| **N5** [userland#341](https://github.com/nextbsd/nextbsd-userland/issues/341) | ipconfigd: tear down an interface's worker when its `Link` key is removed (**bug**) | — | S |
| **N6** [userland#342](https://github.com/nextbsd/nextbsd-userland/issues/342) | ipconfigd: check IPv6 duplicate-address detection (DAD) after a SLAAC install | — | M |
| **N7** [userland#343](https://github.com/nextbsd/nextbsd-userland/issues/343) | mDNSResponder: Darwin-pattern watch on configd's `Interface/*/{IPv4,IPv6,AirPort}` keys | N2 | S |

### Userland, needs the kernel

| ID | Title | Depends on | Size |
|---|---|---|---|
| **U0** [userland#344](https://github.com/nextbsd/nextbsd-userland/issues/344) | Install the kernel's kern_event headers into the sysroot; delete the launchd shim (also fixes its wrong `SIOCGKEVID`) | K0, #336 | S |
| **U1** [userland#345](https://github.com/nextbsd/nextbsd-userland/issues/345) | launchd: `PF_SYSTEM` first, falling back to #336's `PF_ROUTE` path | U0, K1, #336 | S |
| **U2** [userland#346](https://github.com/nextbsd/nextbsd-userland/issues/346) | configd: link monitor reads kernel events, falling back to `PF_ROUTE` | N2, U0, K1 (K2) | M |
| **U3** [userland#347](https://github.com/nextbsd/nextbsd-userland/issues/347) | mDNSResponder: Darwin `PF_SYSTEM` link listener instead of the routing socket | N7, U0, K1 | M |
| **U4** [userland#348](https://github.com/nextbsd/nextbsd-userland/issues/348) | configd: post notify keys for ARP collision, duplicated address and router expiry | U2, K3, K4 | S |
| **U5** [userland#349](https://github.com/nextbsd/nextbsd-userland/issues/349) | ipconfigd: act on duplicated-address and ARP-collision notifications | N6, U4, K3, K4 | M |
| **U6** [userland#350](https://github.com/nextbsd/nextbsd-userland/issues/350) | ipconfigd: track IPv6 router lifetime instead of installing a static `::/0` (D11) | — | M |

Also: add a note on nextbsd#116 to build `netstat -f systm` once the kernel exports
`net.systm.kevt.*`, with kern_control compiled out.

### Waves

1. **Wave A (now, in parallel):**
   - merge [#336](https://github.com/nextbsd/nextbsd-userland/pull/336);
   - K0 (after D1);
   - N1, N5, N6, U6.
2. **Wave B:**
   - K1;
   - U0 (after K0);
   - N2 → N3 → N4, N7.
3. **Wave C:**
   - K2, K3, K4 (in parallel);
   - U1, U2, U3.
4. **Wave D:** U4 → U5.

## Component summary

| Component | Today | After this plan | Fallback kept |
|---|---|---|---|
| launchd | `PF_SYSTEM` fails; #336 adds `PF_ROUTE` | Apple code as-is (U1) | `PF_ROUTE` |
| configd link monitor | `PF_ROUTE`; publishes only `Link` | Kernel events (U2) + IPv4/IPv6 keys (N2) + `network_change` (N3) + notify keys (U4) | `PF_ROUTE` |
| ipconfigd | Reads only `Link`; ignores interface departure; no DAD; static `::/0` | N5, N6, U5, U6 | n/a |
| mDNSResponder | mDNSPosix routing socket; configd global/service keys only | Darwin pattern: `PF_SYSTEM` link listener (U3) + `Interface/*` keys (N7) | `PF_ROUTE` only when `PF_SYSTEM` is missing |
| hostnamed | Skips its notifications | Restored (N4) | n/a |
| syslogd | Registers for `network_change`; nothing posts it | Works after N3, no change | n/a |
| wland, sc_link_watch | Read configd keys | No change | n/a |
| Route writers (`apply_lease*.c`) | `PF_ROUTE` | No change (Apple does the same) | n/a |

## Relation to existing E4 tickets

| Ticket | Relation |
|---|---|
| userland#40 (`resolv.conf` on renew) | Land it first or together with N3, because N3's ipconfigd post follows the rewrite |
| userland#58 (static addressing) | Touches the same `on_link_event` as N5; land N5 first |
| userland#59 (ipconfig CLI) | Independent; `getsummary` can read N2's keys |
| userland#64 (scutil) | Coordinate with N1, which edits the same library |
| nextbsd#354 (8 KiB inline limit) | Not blocking; the new values are small |
| nextbsd-kernel#55 (regdomain) | Unrelated |
| nextbsd#396 / #397 (preference panes) | Consumers of N2 |

## Open questions

1. Is K1 worth doing on its own for Apple fidelity even before K3/K4? Default: yes, because
   U1–U3 need only K1.
2. Should kernel pushes trigger a userland rebuild, or should `.kernel` be pinned to the
   kernel's `continuous` commit? It can wait; the `.defs` have the same gap.
3. hostnamed (N4): was the libnotify reply-port crash fixed on both architectures? arm64 had a
   separate `notify_post` failure (`libbootstrap.c:315-321`).
4. Should mDNSResponder also subscribe to IPv4/IPv6 address events, so it doesn't depend on
   configd being up? Default: no; match Darwin (link events only).
