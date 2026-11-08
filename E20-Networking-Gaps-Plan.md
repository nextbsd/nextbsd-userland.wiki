# E20: Networking gaps — plan (Darwin shape)

Epic: [nextbsd/nextbsd#543](https://github.com/nextbsd/nextbsd/issues/543).

**Status: approved 2026-11-08. Every ticket below has been rewritten or filed, and the epic is ready for implementation.**

## Goal

Finish the networking E4 left open, following 10.9 source: the rest of IPConfiguration, DHCPv6, DNS, the missing `scutil` and `ipconfig` features, WPA-Enterprise, and live hostname changes. As each ticket closes, its line comes out of the wiki's **Current limits**.

Moved out of E20 during grooming: the pf LaunchDaemons (nextbsd-userland#476) went to E12, and brcmfmac SDIO (nextbsd-kernel#99) went to E29.

Four read-only audits sit behind this plan. Each has a complete replacement body for every ticket it covers:

1. [ipconfigd service model](E20-Audit-1-Service-Model): #427, #480, #423, #426
2. [DHCPv6, DNS and ipconfig](E20-Audit-2-DHCPv6-DNS-ipconfig): #424, #425, #430
3. [scutil and the SystemConfiguration SPI](E20-Audit-3-scutil-SPI): #428, #429
4. [wland and live hostname](E20-Audit-4-Wland-Hostname): #431, #432, #433

Baseline: 10.9.5, `configd-596.15` and `bootp-268.1`, confirmed from Apple's release manifest. Audit 2 read `bootp-268` and `configd-596.12`; between the two bootp tags only version plists changed in IPConfiguration. Audit 4's `mDNSResponder-522.92.1` and `eap8021x-180` are inferred as the 10.9 tags, not confirmed against the manifest. Replacement tickets should cite the 10.9.5 tags.

No ticket needs a kernel ABI change.

## What the audits changed

- **Most tickets have the right goal and some wrong details,** and none had "Done when" criteria that an agent could act on without guessing defaults.
- **#428 is smaller than filed.** `net_*.c` calls 73 SC functions and 43 already exist. About 21 need porting, and about 40% of `net_interface.c` is VPN and dialup that doesn't apply.
- **#424's premise is false.** `ra_listen` doesn't parse the M and O flags, and IPv6 only starts after IPv4 binds. #423 is a hard prerequisite on IPv6-only networks.
- **`scutil --dns` reads dnsinfo, not `State:/Network/Global/DNS`.** No ticket owned dnsinfo, and NextBSD has no process for it. Here, #429 owns it.
- **DHCP never asks for options 15 or 119,** so search domains can't arrive without changing the request list.
- **`--renew` needs no RPC.** At 10.9 it is a dynamic-store notify on `State:/Network/Interface/<if>/RefreshConfiguration`.
- **Apple's `scutil --prefs commit` doesn't apply.** #427 said it did. `apply` is a separate verb and only `--set` does both.
- **#480 is not a prerequisite for #423 or #426,** and link events stay under the service model. What goes is the no-service DHCP fallback and the MAC-derived ID.
- **#433 is mostly not reproducible from source.** CI shows the kernel hostname and `<name>.local` following live. The verified defect is that mDNS never calls `mDNS_ConfigChanged`, so default-named services keep the old name.

## Final ticket list

Proposed-ticket names like N1 are local to each audit, so the Source column maps them to the filed tickets.

| Ticket | Source | What | Size |
|---|---|---|---|
| [#432](https://github.com/nextbsd/nextbsd-userland/issues/432) | Audit 4 | `wlan scan` waits for completion (the sleep is `src/WLAN/wlan.c:202`) | small |
| [#433](https://github.com/nextbsd/nextbsd-userland/issues/433) | Audit 4 | mDNS follows renames, including default-named services | small |
| [#572](https://github.com/nextbsd/nextbsd-userland/issues/572) | Audit 3 N1 | `scutil --renew` | small |
| [#573](https://github.com/nextbsd/nextbsd-userland/issues/573) | Audit 3 N2 | `scutil --proxy` | small |
| [#427](https://github.com/nextbsd/nextbsd-userland/issues/427) | Audit 1 #427a | `SCPreferencesApplyChanges`, `scutil --prefs apply` | small |
| [#568](https://github.com/nextbsd/nextbsd-userland/issues/568) | Audit 1 #427b | publish under the service ID, honour `__INACTIVE__` | medium |
| [#571](https://github.com/nextbsd/nextbsd-userland/issues/571) | Audit 3 S1, trimmed | the rest of the SC SPI that #428 and #480 need | medium |
| [#423](https://github.com/nextbsd/nextbsd-userland/issues/423) | Audit 1 | worker split, per-interface IPv6 methods | medium |
| [#426](https://github.com/nextbsd/nextbsd-userland/issues/426) | Audit 1 #426a | LinkLocal, DHCP fallback, DHCP retry | medium |
| [#569](https://github.com/nextbsd/nextbsd-userland/issues/569) | Audit 1 #426b | INFORM, BOOTP, Failover | medium |
| [#425](https://github.com/nextbsd/nextbsd-userland/issues/425) | Audit 2 | DNS merge, search domains, IPv6 resolvers | medium |
| [#424](https://github.com/nextbsd/nextbsd-userland/issues/424) | Audit 2 | RA flags, RDNSS, stateless DHCPv6 | medium |
| [#576](https://github.com/nextbsd/nextbsd-userland/issues/576) | Audit 2 N2 | stateful DHCPv6 | medium |
| [#430](https://github.com/nextbsd/nextbsd-userland/issues/430) | Audit 2 | full DHCP options, the 10 subcommands missing at 10.9, `ipconfig(8)` | medium |
| [#428](https://github.com/nextbsd/nextbsd-userland/issues/428) | Audit 3 | `scutil --net`, no VPN or dialup paths | medium |
| [#429](https://github.com/nextbsd/nextbsd-userland/issues/429) | Audit 3, absorbs Audit 2 N1 | `scutil --dns` and the dnsinfo service | medium |
| [#574](https://github.com/nextbsd/nextbsd-userland/issues/574) | Audit 3 N3 | `scutil --nwi` and network_information | medium |
| [#431](https://github.com/nextbsd/nextbsd-userland/issues/431) | Audit 4 | WPA-Enterprise | medium |
| [#480](https://github.com/nextbsd/nextbsd-userland/issues/480) | Audit 1 #480a | default services and known-interface list | medium |
| [#570](https://github.com/nextbsd/nextbsd-userland/issues/570) | Audit 1 #480b | service-driven cutover | medium |
| [#575](https://github.com/nextbsd/nextbsd-userland/issues/575) | Audit 3 N4 | full SCNetworkReachability, `scutil -r` and `-W` | large |
| [#622](https://github.com/nextbsd/nextbsd/issues/622) | maintainer | update the wiki for everything that changed | last |

**Where the audits disagreed:**
- Audit 3 wanted the SPI ticket to own all shared SPI and land before #427. Here, #427 keeps `SCPreferencesApplyChanges` and `SCNetworkServiceGet/SetEnabled`, which are small, so #427 isn't held behind a medium ticket. #571 keeps the default-configuration calls so #428 doesn't wait on #480.
- Audits 2 and 3 both proposed dnsinfo. It is one piece of work, in #429.

## Order

```
Start any time:     #431 · #432 · #433 · #572 · #573

Preferences:        #427 ──> #568
                    #571 (any time)

ipconfigd methods:  #568 ──> #423 ──> #426, #569

DNS and DHCPv6:     #425 ──> #424 (also needs #423) ──> #576
                    #425 ──> #430

scutil:             #571 + #427 ──> #428
                    #425 ──> #429 ──> #574

Last:               #571 + #568 ──> #480 ──> #570
                    #574 ──> #575
                    everything ──> #622
```

## Constraints that cross tickets

- **CI order.** `boot-test.sh` expects `IPCFG-BOUND` and then `IPCFG-RA`. #423 must start IPv6 after the first IPv4 result, bound or given up, never before it.
- **Apply-only readers.** Once #427 makes hostnamed and ipconfigd act on Apply only, `hostnameprefset` and `hostname_observer` must also apply, or `HOSTNAMED-PREFS-OK` regresses.
- **Link-local must not win the primary election** unless nothing else is bound (#426).
- **DNS changes must not restart DHCP.** The DNS fields have to leave the method comparison in `service_reconfigure` (#425).
- **VLAN, bond and bridge count as Ethernet** for #570. #480's "anything else: manual only" table misreads Darwin. `config/NEXTBSD` has no `device vlan` and no VLAN kext turned up, so #480 should check what actually ships.
- **The Wi-Fi Interface entity** needs `Type Ethernet`, `Hardware AirPort`, as on Darwin, before #480 trusts types.
- **CI can't exercise DHCPv6, EAP or real Wi-Fi.** CI as-is stays the only gate, so "Done when" describes behaviour and a green run for those tickets only shows the system still boots.

## Decisions (accepted 2026-11-08)

The maintainer accepted every recommendation, and the tickets are written for them. Item 11 is a check the maintainer still has to run.

| # | Question | Recommendation |
|---|---|---|
| 1 | Build dnsinfo (about 3,700 lines of Apple source) or drop `scutil --dns`? Only `scutil --dns` uses it today. | Build it, following Darwin |
| 2 | Where do the dnsinfo and nwi servers run? | ipconfigd, which owns the election; NextBSD's configd has no plugin loader |
| 3 | Notify key names for dnsinfo and nwi | Keep Apple's strings, as `network_change` does |
| 4 | Where do PreferencesMonitor and default-service creation live? | A small standalone daemon, `org.nextbsd.PreferencesMonitor` |
| 5 | Should `scutil --prefs commit` stop applying, as on Darwin? | Yes. Each wiki recipe gains an `apply` line |
| 6 | Should services with no IPv6 entity lose IPv6 on upgrade, as on Darwin? | Yes, with a one-line note in the wiki and the PR |
| 7 | Should the election honour `ServiceOrder` and `PrimaryRank`? | Yes, as part of #480 |
| 8 | Is REACH worth about 3k lines with no in-tree consumer? | Keep it, last in the epic. Parking it is reasonable |
| 9 | Port post-10.9 `ipconfig` commands? | `getdhcpduid` with #424, leave `getra` out |
| 10 | WPA-Enterprise with no CA or server name given | Fail closed, with `--no-verify-server` as an explicit opt-out |
| 11 | #433 live check: `sudo scutil --set ComputerName x; tail -5 /var/log/hostnamed.stderr; hostname` on a current image | Run it once. The rewritten #433 stands either way, and a failure would add a follow-up |

#480 and #570 are the last code in the epic, apart from #575.

Small items to fold into the nearest ticket: `DEFEND_IP_ADDRESS_COUNT` is 5 here and 3 at `bootp-268.1`, and `src/configd/Makefile:60-61` and `wlan.defs:10-16` carry stale comments.
