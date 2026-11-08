# Audit 03: scutil and the SystemConfiguration SPI (E20, nextbsd-userland#428 and #429)

> Audit for the [E20 plan](E20-Networking-Gaps-Plan), 2026-11-08. Read-only research. Proposed-ticket names such as N1 are local to this audit; the plan has the final list and settles where audits differ.

> Audit for the E20 Networking gaps epic (nextbsd/nextbsd#543), 2026-11-08. Read-only: nothing was edited, commented on, labelled, closed, pushed or triggered. Downloaded source was read as data and not built or run.

Angle: `scutil --net` (#428) and `scutil --dns`, `--proxy`, `--nwi`, `--renew`, `-r` (#429), plus the SystemConfiguration SPI under them. Sibling tickets #427, #480, #425 and #430 are audited separately. They appear here only where these tickets overlap them.

| Source | Revision | How |
|---|---|---|
| `nextbsd/nextbsd-userland` | `e9ff541` (2026-11-07) | shallow clone |
| `nextbsd/nextbsd-kernel` (`config/NEXTBSD`) | `0dc5fe1` (2026-11-07) | the a1 audit's clone |
| Tickets #428, #429, #425, #427, #430, #480 | filed 2026-10-24 / 28; re-checked 2026-11-08: all open, no comments | saved bodies, `gh issue view` |
| #437 (com.apple.* rename) | open | `gh issue view` |
| Wiki `Network-Configuration.md` | clone | "Current limits", lines 456-480 |
| `apple-oss-distributions/configd` | **`configd-596.15`** | shallow clone |
| `apple-oss-distributions/configd` | `configd-596.12`, `configd-1405.120.5` | shallow clones, for comparison only |
| `apple-oss-distributions/bootp` | **`bootp-268.1`**, `bootp-298` | shallow clones |
| `apple-oss-distributions/distribution-macOS` | `os-x-109`, `os-x-1095` `release.json` | maps tags to releases |
| FreeBSD `releng/15.1` `sys/sys/sockio.h`, `sys/net/if_media.h` | `releng/15.1` | `gh api` contents |

Paths below are relative to these clones. `configd-596.15/` paths are Apple's, `src/` paths are nextbsd-userland.

**Tag verification.** [V] `os-x-109` (10.9.0) `release.json` lists `configd-596.12`, `bootp-268`, `launchd-842.1.4`. `os-x-1095` (10.9.5) lists `configd-596.15`, `bootp-268.1`, `launchd-842.92.1`. `configd-596.15` is the 10.9-era tag this report uses. [V] `diff -rq` shows `scutil.tproj` is byte-identical between 596.12 and 596.15, so the choice between them does not matter for scutil.

Labels: **[V]** verified in source, with path:line. **[I]** inference or design judgement. **[D]** Darwin behaviour from documentation or general knowledge, not source I read. Line ranges for Apple files are the 596.15 tree.

---

## 0. Findings that change the plan (read first)

1. **[V] #428 is much smaller than "port the SCNetworkConfiguration SPI": most of it already exists.** `net_*.c` at 596.15 calls 73 distinct SC functions. 43 are already in `src/libSystemConfiguration` or the scutil shim (the full SCNetworkService, SCNetworkSet and SCNetworkProtocol CRUD, plus the Bond, Bridge and VLAN objects). 30 are missing. Of those 30, 5 are only reachable from PPP, IPSec or VPN paths that should not be ported, and 4 are small helpers, leaving **21 real functions**, 7 of them shared with #427 and #480. "Port the SPI" (the ticket's first bullet) needs rewriting.

2. **[V] `SCNetworkConfigurationPrivate` is not the blocker.** `SCNetworkConfigurationPrivate.h` is pulled in by Apple's `SCPrivate.h:51`, but no function list comes with that name. The real blockers are the 21 functions, 2 of which are also #480's central dependency (`SCNetworkSetEstablishDefaultConfiguration`, `_SCNetworkInterfaceCopyAllWithPreferences`). This SPI should land as **its own prerequisite ticket** (S1 below).

3. **[V] About 40% of `net_interface.c` is VPN and dialup that cannot apply.** IPSec, Modem, PPP and VPN option blocks are lines 1266-1648, 1690-2085 and 2099-2255 (936 of 2404 lines). 5 of the 30 missing SPI functions are only reachable from those blocks or from layered-interface creation (§3), and 117 of the 180 missing constants belong to them. With those paths and the FireWire block (41 lines) dropped, the port is around 5.9k lines of plain copy plus a thin SPI, not 7k lines plus a framework.

4. **[V] #429's `--renew` claim is wrong and the Darwin path is small.** `ipconfig_set_verbose` is verbosity (slot 20005), and there is no `ipconfig_renew` in any tag. At 10.9, `do_renew` (`scutil.tproj/tests.c:851`) calls `SCNetworkInterfaceForceConfigurationRefresh`, which only does `SCDynamicStoreNotifyValue` on `State:/Network/Interface/<if>/RefreshConfiguration` (`SCNetworkInterface.c:4930-4947`). `bootp-268.1` ipconfigd watches that key (`ipconfigd.c:5852, 6435`) and fires `link_refresh()` (line 5842) → `config_method_renew`. `ipconfig_refresh_service` only appears at `bootp-298`, after 10.9. **`--renew` needs no MIG routine and no RPC.** It is the smallest feature in the bundle.

5. **[V] #429's file references are wrong.** `scutil.tproj/dns.c` and `nwi.c` do not exist at 596.15 or at 1405.120.5. `--dns`, `--proxy`, `--nwi`, `--renew` and `-r` are all in `scutil.tproj/tests.c` (`do_showDNSConfiguration:644`, `do_showProxyConfiguration`, `do_nwi:491`, `do_renew:851`, `do_checkReachability:397`). `--renew` is in `tests.c`, not `prefs.c`.

6. **[V] `scutil --dns` does not read `State:/Network/Global/DNS`.** #425's body says it will. Apple's `do_showDNSConfiguration` calls `dns_configuration_copy()` (`tests.c:649`), an XPC client of `dnsinfo_server`, which is fed by `_dns_configuration_store` from IPMonitor (`dns-configuration.c:1668` → `dnsinfo_server.c:403`). So `--dns` needs a dnsinfo store and a server, not the State key. #425 does not cover that.

7. **[V] NextBSD has no process where dnsinfo or nwi would naturally live.** Apple's server half runs inside configd, because IPMonitor is a configd plugin (`ip_plugin.c:4145`, `dns-configuration.c:1668`). NextBSD's configd has no plugin loader (`overlay/System/Library/LaunchDaemons/com.apple.IPConfiguration.plist` comment). The primary election is in ipconfigd (`src/IPConfiguration/sc_publish.c:561-634`) and only covers IPv4 (`State:/Network/Global/IPv6` is not published anywhere; grep of `src/IPConfiguration`, `src/configd` finds none). [I] The election owner, ipconfigd, should host the server half (decision D1 in §7).

8. **[V] #429's "--proxy: publish `State:/Network/Global/Proxies` (empty is fine)" is unnecessary.** `SCDynamicStoreCopyProxiesWithOptions` returns an empty dictionary when the key is absent (`SCProxies.c:402-440`), so `do_showProxyConfiguration` prints an empty dictionary and exits 0. Apple's "No proxy configuration available" only fires if `CopyProxies` returns NULL. A publisher is only needed once a real service has a `Proxies` entity.

9. **[V] `-r` is a separate, large ticket, and its dependencies are `--dns` and `--nwi`.** A PTR-only SCNetworkReachability exists for hostnamed (`src/libSystemConfiguration/SCNetworkReachability.c:16-33`, 392 lines). The full Apple file is 6771 lines and needs `dns_configuration_copy` and `nwi_state_copy` (`SCNetworkReachability.c:1839-1913`, and the `dns_configuration` path). Trimmed of the reachability server, on-demand and VPN, [I] about half of it remains. No in-tree consumer needs it except `scutil -r` itself.

10. **[I] Nothing here needs a kernel ABI change.** Reachability does not use `PF_SYSTEM` at all ([V] no `PF_SYSTEM` or `KEV_` in Apple's `SCNetworkReachability.c`; it uses `PF_ROUTE` `RTM_GET` at lines 1460-1594 and notify keys at 3532, 3989, 4528). NextBSD has `PF_SYSTEM` for configd's use ([V] `src/configd/config_link_monitor.c:896-911`). `SIOCGIFDEVMTU` is Apple-only and absent from FreeBSD's `sockio.h` ([V] grep of `releng/15.1`); recommendation is to not add it (§6).

---

## 1. Ticket table

Verdicts: **ready**, **needs edits**, **split**, **drop**.

| Ticket | Verdict | Why | Proposed result |
|---|---|---|---|
| userland#428 `--net` | **split** | The SPI half is shared with #427 and #480 and is mostly done already. The scutil port is plain vendoring. | New **S1** (SPI) + rewritten **#428** (`--net` port) |
| userland#429 five features | **split** | Five features with very different sizes and different dependencies. | **#429** rewritten as `--dns` + dnsinfo transport; new **N1** `--renew`, **N2** `--proxy`, **N3** `--nwi`, **N4** `-r`/`-W` |

Sizing (lines are Apple's, before trimming, [V] `wc -l`; the "work" column is [I]):

| Proposed ticket | Apple source | Work |
|---|---|---|
| S1 SPI | `SCNetworkService.c`, `SCNetworkSet.c` (default-config section), `LinkConfiguration.c` 1254, `NetworkConfiguration.plist` | **Medium**, about 1.2-2k lines of new code in libSC |
| #428 `--net` | `net*.c` 6852, minus about 980 dropped | **Medium**, mostly mechanical vendoring |
| #429 `--dns` + transport | `dnsinfo/*` 2858 total, `libSystemConfiguration/*` 803 | **Medium**, plus the publisher in ipconfigd |
| N3 `--nwi` | `nwi/*` 2462 total | **Medium**, mostly the publisher (IPv4 + IPv6 ifstate lists) |
| N1 `--renew` | `tests.c` `do_renew`, about 90 lines | **Small** |
| N2 `--proxy` | `SCProxies.c` 664, `tests.c` printer | **Small** |
| N4 `-r` / `-W` | `SCNetworkReachability.c` 6771, about half retained | **Large**, no in-tree consumer |

---

## 2. Are the ticket claims still true?

### #428

| Claim | Status | Evidence |
|---|---|---|
| `scutil --net` isn't ported | **true** | [V] `src/scutil/Makefile:7-8`, `src/scutil/scutil.c:53-55`, `scutil.8:31-33` |
| Without it a static address needs `--prefs` or XML | **true** | [V] wiki `Network-Configuration.md:471-472` |
| Darwin reference is `net*.c`, about 7k lines | **true** | [V] 596.15: `net.c` 1010, `net_interface.c` 2404, `net_protocol.c` 1786, `net_service.c` 982, `net_set.c` 670 = 6852 |
| Built on `SCNetworkConfigurationPrivate` SPI | **misleading** | [V] 43 of the 73 functions called are already ported; only 30 are missing, see §3 |
| "Port create, select, set and commit for sets, services, interfaces and protocols" | **stale** | [V] CRUD exists: `src/libSystemConfiguration/SCNetworkService.c:173-612`, `SCNetworkSet.c:193-622`, `SCNetworkProtocol.c:83-308`, `SCNetworkInterface.c:339-582`, plus Bond, Bridge, VLAN |
| Vendor `net_*.c` into `src/scutil` and enable `--net` | **true, needs a tag** | The existing scutil is vendored from `configd-1405.120.5` ([V] `Makefile:3`, `scutil.c:49`), not 10.9. See default X1 in §6. |

Also true: [V] `SCPreferencesApplyChanges` does not exist (`src/scutil/prefs.c:49,106`; `commands.c:184`), and `apply` is absent from scutil's command table. That is #427's item.

Inventory of what exists today:

- [V] `src/scutil`: `scutil.c` 532, `commands.c` 336, `dictionary.c` 269, `session.c` 101, `cache.c` 233, `notifications.c` 377, `prefs.c` 872, `tests.c` 133, `scutil_shim.c` 412 (Makefile:24-25). Carried options: interactive dynamic store, `-w`, `--prefs`, `--get`/`--set`, `--error` (`scutil.c:92-103`).
- [V] `src/libSystemConfiguration`: SCDynamicStore, SCNotify, SCPreferences (`SCPreferences.c`, 1369 lines, with path access, locks, commit and a Commit callback), SCNetworkInterface (582), SCNetworkService (612), SCNetworkSet (622), SCNetworkProtocol (308), SCVLANInterface, SCBondInterface, SCBridgeInterface, SCDynamicStoreKeys, a PTR-only SCNetworkReachability (392), SCDHostName, SCDConsoleUser (`Makefile:23-28`).
- [V] `SCNetworkInterfaceCopyAll` reports real interfaces only and skips loopback and `lo`, `bridge`, `vlan`, `tap`, `tun`, `gif`, `gre`, `epair`, `pflog`, `pfsync`, `ipfw`, `stf`, `faith`, `enc`, `ng`, `ovpn`, `wg`, `ipsec`, `disc`, `vmnet` (`SCNetworkInterface.c:199-203, 355-369`). Types: Ethernet, IEEE80211, FireWire (`:228-243`). Wi-Fi is detected by the `wlan` name prefix.
- [V] The Bond, Bridge and VLAN objects are prefs-only. Nothing outside the three `SC*Interface.c` files reads `/VirtualNetworkInterfaces`, so no consumer creates kernel interfaces from them.

### #429

| Claim | Status | Evidence |
|---|---|---|
| Options deferred until APIs exist | **true** | [V] `src/scutil/tests.c:39-47`, `scutil.c:53-58` |
| Darwin reference is `scutil.tproj/dns.c`, `nwi.c`, `prefs.c` | **false** | [V] Those files don't exist. All in `tests.c`, see §0.5 |
| Reachability code in `tests.c` | **true for scutil's half** | [V] `tests.c:58-411`, `do_checkReachability:397`, `do_watchReachability:571` |
| Also libSystemConfiguration's dnsinfo, nwi, SCNetworkReachability | **partly true** | [V] Apple tree has `dnsinfo/`, `nwi/`, `libSystemConfiguration/`, `SystemConfiguration.fproj/SCNetworkReachability.c`. NextBSD has none of dnsinfo or nwi (grep empty) |
| `--dns` needs a dnsinfo publisher (sibling DNS ticket) | **half true** | [V] needs dnsinfo, and #425 doesn't provide it (§0.6) |
| `--nwi` needs nwi state from the primary-service election | **true, understated** | [V] #41 election exists for IPv4 only (`sc_publish.c:561-634`); nwi publisher, server and IPv6 list all new |
| `--renew` needs an ipconfigd renew RPC (`ipconfig_set_verbose` / `ipconfig_renew`) | **false** | [V] §0.4 |
| `--proxy`: publish `State:/Network/Global/Proxies` (empty is fine) | **unnecessary** | [V] §0.8 |
| `-r` needs `SCNetworkReachability` | **true, understated** | [V] only the PTR subset exists (`SCNetworkReachability.c:16-33`); `SCNetworkReachabilityCreateWithName`, `CreateWithAddress`, `GetFlags` absent |
| These can land one at a time | **true**, but in an order | §5 |

---

## 3. Exact SPI that `net_*.c` calls

Method: every `SC*` / `_SC*` call in `net_*.c` at 596.15, compared against definitions in `src/libSystemConfiguration/*.c` and `src/scutil/scutil_shim.c`, then each "missing" confirmed by grep across `src/libSystemConfiguration`, `src/IPConfiguration`, `src/hostnamed`, `src/configd`, `src/scutil`. **[V] 73 called, 43 present, 30 missing.**

Present (43): `SCBondInterfaceGetMemberInterfaces`, `SCBridgeInterfaceGetMemberInterfaces`, `SCDynamicStoreCreate`, `SCError`, `SCErrorString`, `SCNetworkInterfaceGetBSDName`, `GetHardwareAddressString`, `GetInterface`, `GetInterfaceType`, `GetLocalizedDisplayName`, `GetSupportedInterfaceTypes`, `GetSupportedProtocolTypes`, `SCNetworkProtocolGetConfiguration`, `GetEnabled`, `GetProtocolType`, `SetConfiguration`, `SetEnabled`, `SCNetworkServiceAddProtocolType`, `CopyAll`, `CopyProtocol`, `CopyProtocols`, `Create`, `GetInterface`, `GetName`, `GetServiceID`, `Remove`, `RemoveProtocolType`, `SetName`, `SCNetworkSetAddService`, `CopyAll`, `CopyCurrent`, `CopyServices`, `Create`, `GetName`, `GetServiceOrder`, `GetSetID`, `Remove`, `SetCurrent`, `SetName`, `SetServiceOrder`, `SCPreferencesCommitChanges`, `SCPrint`, `SCVLANInterfaceGetPhysicalInterface`.

Missing (30), by what should happen:

| Group | Function | Apple location (596.15) | Called from | Needed by #427 / #480 | Disposition |
|---|---|---|---|---|---|
| Shared | `SCNetworkServiceGetEnabled` | `SCNetworkService.c:1009` | `net_service.c:975` | **#427** | Port (S1) |
| Shared | `SCNetworkServiceSetEnabled` | `SCNetworkService.c:1310` | `net_service.c:376, 407` | **#427** | Port (S1) |
| Shared | `SCPreferencesApplyChanges` | `SCPApply.c:87` | `net.c:570` | **#427** | Port (S1) |
| Shared | `SCNetworkSetEstablishDefaultConfiguration` | `SCNetworkSet.c:1653` | `net.c:939` | **#480** | Port (S1) |
| Shared | `SCNetworkServiceEstablishDefaultConfiguration` | `SCNetworkService.c:944` | `net_service.c:275` | **#480** | Port (S1) |
| Shared | `SCNetworkSetCopyAvailableInterfaces` | `SCNetworkSet.c:541` | `net_set.c:597` | [I] #480 uses the same list | Port (S1) |
| Shared | `_SCNetworkInterfaceCopyAllWithPreferences` | `SCNetworkInterface.c:3927` | `net_interface.c:53` | **#480** | Port (S1) |
| `--net` | `SCNetworkServiceGetPrimaryRank` / `SetPrimaryRank` | `SCNetworkService.c:1524, 1579` | `net_service.c:829, 712` | [I] #480 | Port (S1) |
| `--net` | `SCNetworkInterfaceSetPrimaryRank` | `SCNetworkInterface.c:6894` | `net_interface.c:1008` | | Port (S1) |
| `--net` | `_SCNetworkServiceCopyActive`, `_SCNetworkInterfaceCopyActive` | `SCNetworkService.c:618`, `SCNetworkInterface.c:6826` | `net_service.c:705`, `net_interface.c:1001` | | Port (S1) |
| `--net` | `SCNetworkInterfaceGetConfiguration`, `SetConfiguration` | `SCNetworkInterface.c:4382, 4885` | `net_interface.c:487, 1039, 2278, 2322` | | Port (S1) |
| `--net` | `SCNetworkInterfaceCopyCapability`, `SetCapability` | `LinkConfiguration.c:218, 287` | `net_interface.c:501, 1190-1200` | | Port (S1) |
| `--net` | `SCNetworkInterfaceCopyMTU` | `LinkConfiguration.c:1001` | `net_interface.c:546, 796` | | Port (S1) |
| `--net` | `SCNetworkInterfaceCopyMediaOptions`, `CopyMediaSubTypes`, `CopyMediaSubTypeOptions` | `LinkConfiguration.c:688, 763, 807` | `net_interface.c:571, 634, 643, 824, 833, 842` | | Port (S1) |
| `--net` | `_SCNetworkInterfaceIsPhysicalEthernet` | `LinkConfiguration.c:858` | `net_interface.c:715` | | Port (S1) |
| Drop | `SCNetworkInterfaceSetPassword`, `RemovePassword` | `SCNetworkInterface.c:5664, 5499` | IPSec / PPP / VPN blocks only: `net_interface.c:1311, 1331, 1415, 1436, 1787, 1808, 2143, 2164` | | **Drop** (Keychain, VPN) |
| Drop | `SCNetworkInterfaceCreateWithInterface` | `SCNetworkInterface.c:4112` | `net_interface.c:393` (layered PPP / VPN creation only) | | **Drop** |
| Drop | `SCNetworkInterfaceGetExtendedConfiguration`, `SetExtendedConfiguration` | `SCNetworkInterface.c:4421, 4904` | `net_interface.c:751, 1889, 1907` (IPSec only) | | **Drop** |
| Helper | `_SC_CFBundleGet` | | `net.c:893` | | Replace with a literal name (X6) |
| Helper | `_SC_cfstring_to_cstring` | | `net_protocol.c`, `net_set.c` | | Move from hostnamed's shim ([V] exists `src/hostnamed/freebsd-shim/shim.c`) |
| Helper | `_SC_sockaddr_to_string`, `_SC_string_to_sockaddr` | | `net_protocol.c` | | As above; [V] `_SC_string_to_sockaddr` exists in the hostnamed shim, `_SC_sockaddr_to_string` needs adding |

[V] Constants: `net_*.c` uses 202 `kSC*` names and 180 are missing from `src/libSystemConfiguration`. Of those, 117 are VPN, PPP, IPSec and Modem and go with the dropped blocks. The rest (about 60: DNS, IPv4, IPv6, Ethernet, Proxies, SMB, PrimaryRank, `kSCNetworkInterfaceLoopback`) are copies from Apple's `SCSchemaDefinitions`.

[V] Small non-SPI items in scutil: Apple's `_prefs_open` takes `(CFStringRef, CFStringRef)` (`prefs.h:46`), NextBSD's takes `(CFStringRef, const char *)` (`src/scutil/prefs.h:43`). `do_net_snapshot` (`net.c:965` area) needs `SCPreferencesInternal.h`. It is a private command, shown only with `-p` (table entry `commands.c:228`, `ctype` 2, `commands.h` "2==private"). Drop it.

[V] At `configd-1405.120.5` the same comparison is 90 called, 45 missing; the extra 15 are migration, companion prefs, QoS marking and `SC_log`. Lines 7,642 (vs 6,852). See X1.

Sizing of S1 ([I]): `SCNetworkServiceGetEnabled`/`SetEnabled` are the `__getPrefsEnabled`/`__setPrefsEnabled` pattern already used for protocols ([V] `SCNetworkProtocol.c:247-300`). `SCNetworkSet` default configuration is `SCNetworkSet.c:1653-1700` plus the helper from `__SCNetworkSetEstablishDefaultConfigurationForInterfaces`; the Thunderbolt-bridge branch and iOS orphans drop. `LinkConfiguration.c` (1254 lines) ports almost directly: `SIOCGIFCAP`, `SIOCSIFCAP`, `SIOCGIFMEDIA` and the `IFM_SUBTYPE_*_DESCRIPTIONS` macros are in FreeBSD ([V] `sockio.h:74-75, 93`, `if_media.h:435, 608, 739`).

**Overlap verdict:** the seven "Shared" rows are #427 and #480's own SPI. **S1 should land first and own them**, and #427 and #480 should consume them.

---

## 4. Darwin behaviour from source (tag `configd-596.15`, `bootp-268.1`)

- [V] `net_*.c` are present at the tag. `nwi/` and `dnsinfo/` are present at the tag as top-level directories, with their client halves plus a shared transport in `libSystemConfiguration/` (`libSystemConfiguration_client.c` 208 lines, `_server.c` 364 lines).
- [V] dnsinfo and nwi are XPC clients: `dnsinfo_copy.c:353-429` and `network_information.c:193-260`, service names `com.apple.SystemConfiguration.DNSConfiguration` and `...NetworkInformation` (`libSystemConfiguration_client.h:41, 66`). The server halves create Mach-service XPC listeners (`dnsinfo_server.c:358`, `network_information_server.c:351`), store the blob and post a notify key. Notify keys are `com.apple.system.SystemConfiguration.dns_configuration` and `...nwi` (`dnsinfo_copy.c:321`, `network_information.c:139`).
- [V] `--dns`: `_dns_configuration_print` (`dnsinfo_internal.h:148`), `No DNS configuration available` with exit 1 when `dns_configuration_copy()` returns NULL (`tests.c:649-653`). The argument form `--dns <hostname>` goes through reachability (`tests.c:655-690`).
- [V] `--proxy`: `SCDynamicStoreCopyProxiesWithOptions`, normalised (`SCProxies.c:402-440`), printed by `showProxy` (`tests.c`). Empty dict when the key is absent. `SCDynamicStoreCopyProxies`, `SCNetworkProxiesCopyMatching` are absent from NextBSD (grep). IPMonitor builds `State:/Network/Global/Proxies` from service Proxies entities (`proxy-configuration.c:632-700`, `ip_plugin.c:4167-4171`).
- [V] `--nwi`: `No network information` with exit 1 when `nwi_state_copy()` returns NULL (`tests.c:491-497`). Per-AF lists of interfaces, each with rank, address, flags `NWI_IFSTATE_FLAGS_HAS_{IPV4,IPV6,DNS}` (`network_information.h:130-134`) and reach flags, built by IPMonitor's election (`ip_plugin.c:4873-5051`, `add_candidate_to_nwi_state`).
- [V] `--renew`: `do_renew` (`tests.c:851`) finds the interface via `SCNetworkServiceCopyAll` by default, or via `SCNetworkInterfaceCopyAll` when `ATTEMPT_DHCP_RENEW_WITH_SCDYNAMICSTORE` is set, then calls `SCNetworkInterfaceForceConfigurationRefresh`. No matching interface: prints `No interface`, exit 1. In ipconfigd: `config_method_renew` for each service and `service_list_event(..., IFEventID_renew_e)` for v6 (`ipconfigd.c:5842-5868`). DHCP: `dhcp_check_link` restarts at init-reboot when the lease is still valid, init otherwise (`dhcp.c`). `manual.c` has no renew case at all (so Manual ignores it).
- [V] `-r`, `-W`: usage `[-W] -r nodename | address | local remote` (`scutil.c:329-332`). Default uses synchronous `SCNetworkReachabilityGetFlags` (`tests.c:367-380`), printing `__SCNetworkReachabilityPrintFlags` (`SCNetworkReachabilityInternal.h:342`). `-W` schedules callouts.
- [V] Reachability internals: route lookup via `PF_ROUTE`/`RTM_GET` (`SCNetworkReachability.c:1460-1594`), name resolution via `getaddrinfo` synchronous (line 5362) and asynchronous via Libinfo's `getaddrinfo_async_start` or `DNSServiceGetAddrInfo` (`USE_DNSSERVICEGETADDRINFO`, `SCNetworkReachabilityInternal.h:58`), resolver and DNS `dnsinfo` (`:3532`), notifications from `_SC_NOTIFY_NETWORK_CHANGE` and `_SC_NOTIFY_NETWORK_CHANGE_NWI` (`:3989, 4528`), nwi flags (`:1832-1913`), an optional server (`reachability/`, `HAVE_REACHABILITY_SERVER`), on-demand and VPN via SCNetworkConnection (the `SCNetworkConnectionInternal.h` and `ppp/ppp_msg.h` includes at the top of the file).
- [V] Templates come from `NetworkConfiguration.plist` loaded through a CFBundle (`SCNetworkConfigurationInternal.c:209, 244, 294`). Ethernet, IEEE80211, Bond, Bridge, VLAN, FireWire protocols: `DNS` `{}`, `IPv4` `{ConfigMethod: DHCP}`, `IPv6` `{ConfigMethod: Automatic}`, `Proxies` `{ExceptionsList: ["*.local", "169.254/16"], FTPPassive: 1}`. `Loopback` and `L2TP-IPv4` get none; `SMB` is not in any template.
- [V] `--net` commit vs apply are separate: `commit` is `SCPreferencesCommitChanges` only (`net.c`, `do_net_commit`), `apply` is `SCPreferencesApplyChanges` (`net.c:570`, table `commands.c:175, 178`). Interactive `--prefs` is the same: `do_prefs_commit` commits only and `do_prefs_apply` applies (`prefs.c:680-705`, `commands.c:279, 282`). Only `_prefs_save`, used by `--set`, does both (`prefs.c:207-235`).
- [V] Creating virtual interfaces in `--net` was never implemented at the tag: `create interface Bond/Bridge/VLAN` prints "not yet supported" (`net_interface.c:365-375`). `create interface <other>` only creates layered PPP/VPN interfaces via the dropped SPI (`:393`).

---

## 5. Dependency order and kernel ABI

```
S1 SPI ──┬─> #427 (uses Enabled/Apply; removes Commit-for-Apply workaround)
         ├─> #480 (uses EstablishDefault, CopyAllWithPreferences)
         └─> #428 --net (also wants #427, so "apply" and "disable service" take effect)

N1 --renew        (independent; ipconfigd + one scutil option; no prefs dependency)
N2 --proxy reader (independent); publisher half after #425 or with it
#425 DNS data ──> #429 --dns (lands dnsinfo + libSC_info/XPC transport) ──> N3 --nwi ──> N4 -r / -W
```

- [I] Recommended order: S1; N1 and the N2 reader; #427; #428; #425; #429; #480 (the sibling audit may place it earlier); N3; N4 last.
- [I] N3 and N4 need the transport landed by #429. N4 needs #429 and N3 because it calls `dns_configuration_copy` and `nwi_state_copy`.
- [I] #428 can land before #480: it edits preferences and ipconfigd already reads them ([V] `ipconfig_prefs.c:241-262`). `--net create service` works with S1's template, independent of #480's automatic default.
- [V] #425's body is wrong about what `--dns` reads (§0.6) and needs correcting. [I] #425 should not own dnsinfo; #429 below owns it.

**Kernel ABI: none of these tickets need a change.** [V] `PF_ROUTE` is stock; `PF_SYSTEM` already exists for configd; no new `KEV_*` is required. The only thing that would be a kernel change is adding `SIOCGIFDEVMTU`, which is not proposed.

---

## 6. Defaults for an implementing agent (every guess, with a Darwin-following answer)

| # | Question | Recommended answer | Basis |
|---|---|---|---|
| X1 | Which tag to vendor `net_*.c` from? | `configd-596.15`. Do not re-vendor the rest of scutil, which stays at 1405.120.5. | [V] 596.15 needs 30 missing functions vs 45 at 1405; the 15 extra are migration, QoS and companion prefs with no NextBSD meaning. [I] 10.9 is the project baseline. |
| X2 | Interface types `--net` offers | Ethernet and Wi-Fi (IEEE80211). Bond and Bridge stay selectable and showable (the objects exist) and the VLAN branch stays. Drop PPP, L2TP, PPTP, IPSec, VPN, Modem, Serial, IrDA, WWAN, Bluetooth, 6to4 and the FireWire option block. | [V] Pragma blocks `net_interface.c:1266, 1649, 1690, 1742, 2099`. [V] `config/NEXTBSD` has no `firewire`, `fwip`, `fwe` line. [V] No PPP or VPN stack (`scutil.c:57`, "no VPN stack"). |
| X3 | `create interface <type>` | Keep Apple's three "not yet supported" messages for Bond, Bridge, VLAN unchanged. Any other type prints "`<type>` interface creation not supported" and does nothing. Layered creation is dropped. | [V] `net_interface.c:365-375`. [I] Layered creation has no backend. |
| X4 | Protocols | Keep `DNS`, `IPv4`, `IPv6`, `Proxies`, `SMB`, as NextBSD already declares. `SMB` is editable and stored, and nothing reads it. | [V] `SCNetworkInterface.c:287-291`; [I] `SMB` is not in any template. |
| X5 | IPv4 and IPv6 methods offered | All of Apple's except `PPP`. BOOTP, INFORM and LinkLocal are accepted and stored as today (wiki limit, #426). IPv6 methods accepted (wiki limit, #423). | [V] `kSCValNetIPv4ConfigMethodPPP` only reachable from PPP; [V] wiki lines 458-466 |
| X6 | "Automatic" set name localisation | Literal `Automatic`. | [I] libSC is a `.so` with no bundle ([V] `Makefile:20`); `_SC_CFBundleGet` has no meaning. |
| X7 | Passwords and Keychain | Not ported. | [V] only IPSec, PPP, VPN call sites |
| X8 | `SCNetworkInterfaceCopyMTU` min/max | Current MTU for all three, `min` capped at `IF_MINMTU`. Do not add `SIOCGIFDEVMTU`; skip `__getMTULimits`. | [V] `LinkConfiguration.c:1001-1070`, absent from FreeBSD `sockio.h`. [I] Min/max only drive `set interface mtu` validation. |
| X9 | Media and capability ioctls | Use `SIOCGIFMEDIA`, `SIOCGIFCAP`, `SIOCSIFCAP` from FreeBSD as Apple does. | [V] `sockio.h:74-75, 93` |
| X10 | `--net` `snapshot` command | Omit. | [V] debug-only, needs internal headers |
| X11 | `commit` vs `apply` in `--net` | Follow Darwin. `commit` writes; `apply` notifies. Add a one-line wiki note that a change takes effect after `apply`. | [V] §4 |
| X12 | Templates location | Compile a static table in `libSystemConfiguration` with the values in §4 for Ethernet, IEEE80211, Bond, Bridge, VLAN, FireWire. Do not add a plist or a bundle. | [V] `Makefile:20` is a shared library, no framework; [I] |
| X13 | PrimaryRank and ServiceOrder | Port the SPI so `--net` round-trips them. Nothing reads them yet: [V] no `ServiceOrder` or `PrimaryRank` reader in `src/IPConfiguration` or `src/configd`, election is `iface_rank()` (`bound_state.h:14-23`). Track honouring them under #480 (add to #480) and add a wiki limit until then. | §7 D3 |
| X14 | `--proxy` with no publisher | Print the empty dictionary, exit 0, as Apple's does. | [V] §0.8 |
| X15 | Who publishes `State:/Network/Global/Proxies` | ipconfigd, at the same point as #41's election, copying the primary service's `Proxies` entity from preferences. Publish nothing when there is no primary or no `Proxies` entity. | [I] election owner; [V] Apple's IPMonitor does it per service |
| X16 | `--dns` with no data | "No DNS configuration available", exit 1, as Apple's. | [V] `tests.c:650-653` |
| X17 | `--dns <hostname>` argument form | Only with N4. Until then an argument prints usage. | [V] it needs reachability |
| X18 | dnsinfo and nwi server process | ipconfigd, linking `dnsinfo_server.c`, `network_information_server.c`, `libSystemConfiguration_server.c`. | D1 in §7 |
| X19 | Service names | `org.nextbsd.SystemConfiguration.DNSConfiguration` and `org.nextbsd.SystemConfiguration.NetworkInformation`, added to the ipconfigd job's `MachServices`. | [V] #437 "new work uses org.nextbsd.* from the start"; [V] existing plist has `MachServices` |
| X20 | Notify key names | Keep Apple's strings, `com.apple.system.SystemConfiguration.dns_configuration` and `...nwi`, plus the existing `_SC_NOTIFY_NETWORK_CHANGE*`. | [V] `SCPrivate.h` "do not edit them", precedent; D2 in §7 |
| X21 | XPC vs another transport | XPC, as Apple's does. [V] Listener is implemented (`src/libxpc/xpc_connection.c:120, 134, 533`) and used (`src/PowerManagement/freebsd-shims/pmconfigd_freebsd.c:192-195`). | Darwin rule |
| X22 | SHA-1 for signatures | Provide `CC_SHA1_*` as a small wrapper over FreeBSD's `libmd` (a CommonCrypto shim), since nwi and dnsinfo use it. | [V] `dnsinfo_create.c:29`, `network_information_server.c:34`, no `CommonDigest.h` in tree (`find`) |
| X23 | Resolver data for dnsinfo | One resolver from the primary DNS (servers, plus search and domain once #425 lands), with Darwin's flags and `if_index`. | [I]; [V] `dnsinfo_create.c` and `_dns_resolver_print` fields |
| X24 | nwi lists | IPv4 list from `bound_state` (rank = `iface_rank`). IPv6 list from interfaces with a usable address in `State:/Network/Interface/<if>/IPv6`, same ranks. `NWI_IFSTATE_FLAGS_HAS_DNS` on the primary. `reach_flags` = `Reachable` when a router or a direct route exists. Empty `vpn_server_address`. | [V] `network_information.h:130-134`, `sc_link_watch.c:72`; [V] no Global/IPv6 election |
| X25 | `--renew` argument lookup | Use the `SCNetworkInterfaceCopyAll` path unconditionally (Apple's env-var branch, without the env var), then the prefs path. Before #480, em0 under link-driven DHCP has no service, so the default path would print `No interface`. | [V] `tests.c:851-880` |
| X26 | `--renew` root requirement and helper path | No SCHelper. Open a store session for the notify; run as root, like other `scutil` writes. | [V] `SCDynamicStore.c:299` requires a session (no `NotifyValue(NULL,...)`) |
| X27 | `--renew` on DHCP, Manual and no-lease interfaces | DHCP: `lease_loop` breaks the T1 wait and runs its existing `dhcp_renew`. Manual: no-op, like Darwin. Unbound: no-op. Darwin's DHCP path is INIT-REBOOT through `dhcp_check_link`; [I] NextBSD's `dhcp_renew` is the existing equivalent and is close enough, since both re-confirm the same address. | [V] `manual.c` has no renew case; [V] `dhcp_check_link`; [V] `lease_loop.c:153-158` |
| X28 | `--renew` for IPv6 | Also send one Router Solicitation for the interface, reusing the sender in `ra_listen.c`. Darwin signals v6 services too. | [V] `ipconfigd.c:5868` (bootp); [V] `src/IPConfiguration/ra_listen.c:157-179` |
| X29 | `-r` flags that can be set | `Reachable`, `IsLocalAddress`, `IsDirect`, `TransientConnection` never set (no PPP), `ConnectionRequired` only from resolver-state ("no DNS, not reachable" cases), `ConnectionOnTraffic`, `ConnectionOnDemand`, `InterventionRequired`, `IsWWAN` never set. | [V] flags enum in `SCNetworkReachability.h`; [I] |
| X30 | `-r` name resolution | Synchronous `getaddrinfo` for the plain `-r` case, as Apple's sync path does. | [V] `SCNetworkReachability.c:5362` |
| X31 | `-W` async resolution | `DNSServiceGetAddrInfo` through mDNSResponder on a dispatch queue. Not `getaddrinfo_async`, which is Libinfo-only. [I] Unicast depends on mDNSResponder having parsed `/etc/resolv.conf` ([V] `mDNSPosix.c:2134`, `mDNSPosix.h:117`); it does not reload on change ([V] `mDNSPlatformSetDNSConfig` is a stub, `:948`). | [I] An implementing agent should confirm unicast works before relying on it |
| X32 | Reachability server | Not ported (`HAVE_REACHABILITY_SERVER` left undefined). | [V] guarded |
| X33 | On-demand and VPN in reachability | Not ported. | [V] no SCNetworkConnection |
| X34 | Change notification source | Notify on `_SC_NOTIFY_NETWORK_CHANGE` and the nwi key, as Apple. `PF_SYSTEM` is not used by reachability. | [V] §0.10 |
| X35 | Wiki | Each limit line comes out or narrows when its ticket closes. #428 adds `scutil --net` to the static-address recipe. | Standing rule |

---

## 7. Decisions for the maintainer

- **D1. Where does the dnsinfo and nwi server live?** Darwin runs it in configd because IPMonitor is a configd plugin. NextBSD's election is in ipconfigd and configd has no plugin loader. Recommend **ipconfigd** for now; the server code doesn't care which process hosts it, and it can move if the election ever moves into configd.
- **D2. Notify key names for dns_configuration and nwi.** Layer-3 names are open in #437. Recommend keeping Apple's strings, matching `network_change`. This only affects these new keys.
- **D3. Does the primary election honour `ServiceOrder` and `PrimaryRank`?** `scutil --net` will store them; nothing reads them (X13). Recommend adding this to #480 rather than a new ticket.
- **D4. Is `scutil -r` worth about 3k lines?** There is no in-tree consumer except scutil. Recommend keeping it as the last ticket in the epic (Follow-Darwin), but it is reasonable to park it. Everything else in the epic can land without it.

---

## 8. Proposed replacement ticket bodies

Each is written as a complete body in the existing style. "Part of E20 (nextbsd/nextbsd#543)." belongs at the top of each.

### S1 (new): libSystemConfiguration: SPI for services, sets, default configuration and link settings

**Problem.** Several planned changes need SCNetworkConfiguration SPI that doesn't exist yet. [V] `scutil --net` calls 30 SC functions that libSystemConfiguration doesn't have (`configd-596.15` `net_*.c`). #427 needs `SCNetworkServiceGetEnabled`, `SetEnabled` and `SCPreferencesApplyChanges`. #480 needs `SCNetworkSetEstablishDefaultConfiguration` and `_SCNetworkInterfaceCopyAllWithPreferences`. This ticket adds the shared SPI first so those tickets stay about behaviour.

**Darwin reference:** configd `configd-596.15` (10.9.5): `SystemConfiguration.fproj/SCNetworkService.c`, `SCNetworkSet.c`, `LinkConfiguration.c`, `SCPApply.c`, `SCNetworkInterface.c` (`_SCNetworkInterfaceCopyAllWithPreferences`, `_SCNetworkInterfaceCopyActive`), `NetworkConfiguration.plist`.

**Change.**
- Port into `src/libSystemConfiguration`:
  - `SCNetworkServiceGetEnabled`, `SCNetworkServiceSetEnabled`, `SCNetworkServiceEstablishDefaultConfiguration`, `SCNetworkServiceGetPrimaryRank`, `SCNetworkServiceSetPrimaryRank`, `_SCNetworkServiceCopyActive`.
  - `SCNetworkSetEstablishDefaultConfiguration`, `SCNetworkSetEstablishDefaultInterfaceConfiguration`, `SCNetworkSetCopyAvailableInterfaces`.
  - `_SCNetworkInterfaceCopyAllWithPreferences`, `_SCNetworkInterfaceCopyActive`, `_SCNetworkInterfaceIsPhysicalEthernet`, `SCNetworkInterfaceGetConfiguration`, `SCNetworkInterfaceSetConfiguration`, `SCNetworkInterfaceCopyCapability`, `SCNetworkInterfaceSetCapability`, `SCNetworkInterfaceCopyMTU`, `SCNetworkInterfaceCopyMediaOptions`, `SCNetworkInterfaceCopyMediaSubTypes`, `SCNetworkInterfaceCopyMediaSubTypeOptions`, `SCNetworkInterfaceSetPrimaryRank`.
  - `SCPreferencesApplyChanges`, posting `kSCPreferencesNotificationApply`.
- Move `_SC_cfstring_to_cstring`, `_SC_sockaddr_to_string` and `_SC_string_to_sockaddr` into libSystemConfiguration so hostnamed's shim and scutil share them.
- Add the missing schema constants that `net_*.c` uses (DNS, IPv4, IPv6, Ethernet, Proxies, SMB, PrimaryRank).
- [V] Do not port: `SCNetworkInterfaceSetPassword`, `RemovePassword`, `CreateWithInterface`, `Get/SetExtendedConfiguration`, migration or QoS SPI, or the Thunderbolt-bridge and iOS branches. Their only callers are PPP, IPSec and VPN paths.
- [I] `SCNetworkInterfaceCopyMTU` returns the current MTU for min, max and current when there is no device range. Do not add `SIOCGIFDEVMTU` (kernel ABI).
- [I] Keep the default protocol templates as a compiled table in libSystemConfiguration (`NetworkConfiguration.plist` values for Ethernet, IEEE80211, Bond, Bridge, VLAN, FireWire). The library has no bundle.
- Existing CI passes as-is; no new tests or markers.

**Depends on:** nothing.

**Done when:** `SCNetworkSetEstablishDefaultConfiguration` adds a default service for each configurable interface in the current set (DHCP for IPv4, Automatic for IPv6, `DNS` empty, `Proxies` with the `*.local` and `169.254/16` exceptions). `SCNetworkServiceGetEnabled` reflects `__INACTIVE__`, `SCPreferencesApplyChanges` posts an Apply notification distinct from Commit, and `SCNetworkInterfaceCopyMediaOptions` and `CopyMTU` report the live interface. Existing CI passes.

### #428 (rewritten): scutil: port --net

**Problem.** `scutil --net` isn't ported ([V] `src/scutil/Makefile:7-8`). It is Apple's interactive editor for network sets, services, interfaces and protocols. Without it, a static address has to be written with `scutil --prefs` or by hand in XML.

**Darwin reference:** configd `configd-596.15` `scutil.tproj/net.c`, `net_interface.c`, `net_protocol.c`, `net_service.c`, `net_set.c` and the `commands_net` table in `commands.c`. Note scutil's other sources are vendored from `configd-1405.120.5`; these files come from the 10.9 tag.

**Change.**
- Vendor `net_*.c` into `src/scutil` from `configd-596.15`, add the `commands_net` table and `--net` to `scutil.c` (as Apple's `:584-594`), and restore `--net` in `scutil.8` (the comments at `:31-33, 75-78, 129-139`).
- Trim to what NextBSD has: drop the IPSec, FireWire, Modem, PPP and VPN option blocks (`net_interface.c:1266-2085, 2099-2255` less VLAN), and the `snapshot` command. Remove the password and layered-interface calls and the `SCPreferencesInternal.h` include. Adapt `_prefs_open` to NextBSD's signature, or the other way around.
- Interface types offered are Ethernet and Wi-Fi. `create interface` keeps Apple's "not yet supported" for Bond, Bridge and VLAN, and prints "not supported" for anything else.
- `commit` writes and `apply` applies, as on Darwin.
- Update the Network Configuration wiki page: add `scutil --net` to the static-address section, and remove the `scutil --net` line under Current limits.

**Depends on:** S1. #427 for `apply` and `disable service` to take effect.

**Done when:** `sudo scutil --net` opens the editor, can create and select a set and an Ethernet service, set its IPv4 to Manual with an address and router, set DNS servers, commit and apply, and ipconfigd then configures the interface as with `scutil --prefs`. `disable service` / `enable service` toggle `__INACTIVE__`. Existing CI passes.

### #429 (rewritten): scutil: port --dns and the dnsinfo service

**Problem.** `scutil --dns` isn't ported ([V] `src/scutil/tests.c:43`). Unlike `State:/Network/Global/DNS`, it reads the flattened resolver configuration from the dnsinfo service, which NextBSD doesn't have.

**Darwin reference:** configd `configd-596.15`: `scutil.tproj/tests.c` (`do_showDNSConfiguration`), `dnsinfo/` (`dnsinfo_copy.c`, `dnsinfo_create.c`, `dnsinfo_server.c`, `dnsinfo_private.h`), `libSystemConfiguration/` (`libSystemConfiguration_client.c`, `_server.c`), and `Plugins/IPMonitor/dns-configuration.c` for what gets published.

**Change.**
- Port `dnsinfo/` and `libSystemConfiguration/` (client, server). Provide `CC_SHA1_*` from `libmd` (no CommonCrypto in the tree).
- Serve `org.nextbsd.SystemConfiguration.DNSConfiguration` from ipconfigd over XPC, as Apple's does, and add the name to the ipconfigd job's `MachServices`. Post `com.apple.system.SystemConfiguration.dns_configuration` on update.
- At the point where `resolv_conf_sync()` runs (after every election and renewal), build one resolver from the primary interface's DNS servers, plus search and domain once #425 provides them, with `dns_create_*` and call `_dns_configuration_store`.
- Add `--dns` to scutil with Apple's printing. No data: `No DNS configuration available`, exit 1. The `--dns <hostname>` form lands with the reachability ticket.
- Remove `--dns` from the wiki's limits.

**Depends on:** #425 (the shared primary-DNS data, and search domains).

**Done when:** `scutil --dns` prints the primary resolver in Apple's format, updates when the primary changes, and prints `No DNS configuration available` with exit 1 on a system with no primary. Existing CI passes.

### N1 (new): scutil --renew and ipconfigd's RefreshConfiguration key

**Problem.** `scutil --renew <if>` isn't ported ([V] `tests.c:44-45`). It exists to make a client renew its address at once.

**Darwin reference:** configd `configd-596.15` `scutil.tproj/tests.c:851` (`do_renew`) and `SCNetworkInterface.c:4930` (`SCNetworkInterfaceForceConfigurationRefresh`: `SCDynamicStoreNotifyValue` on `State:/Network/Interface/<if>/RefreshConfiguration`). bootp `bootp-268.1` `IPConfiguration.bproj/ipconfigd.c:5842-5868` (`link_refresh`, `config_method_renew`) and `dhcp.c` (`dhcp_check_link`). No Mach routine is involved at 10.9.

**Change.**
- Port `SCNetworkInterfaceForceConfigurationRefresh` to libSystemConfiguration, opening a dynamic-store session for the notify. Add `--renew` to scutil.
- [I] `do_renew` looks the interface up with `SCNetworkInterfaceCopyAll` (Apple's `ATTEMPT_DHCP_RENEW_WITH_SCDYNAMICSTORE` branch made the default, since an interface may have no service before #480). No such interface: `No interface`, exit 1. As with Apple's, this is not gated on having a lease.
- In ipconfigd, add the `RefreshConfiguration` pattern to `sc_link_watch.c`'s subscriptions and act on a change by waking `lease_loop`'s T1 wait so it runs `dhcp_renew` at once. Manual and unconfigured interfaces ignore it for IPv4, like Apple's. [V] Darwin also signals IPv6 services (`ipconfigd.c:5868`); [I] send one Router Solicitation for the interface, reusing `ra_listen.c`'s sender.
- Remove `--renew` from the wiki's limits.

**Depends on:** nothing. (`ipconfig.defs` and #430 are not involved.)

**Done when:** `sudo scutil --renew em0` on a DHCP interface causes an immediate renewal visible in `/var/log/ipconfigd.stderr`, a Manual interface is unaffected, and an unknown interface prints `No interface` and exits 1. Existing CI passes.

### N2 (new): scutil --proxy and State:/Network/Global/Proxies

**Problem.** `scutil --proxy` isn't ported, and `SCDynamicStoreCopyProxies` doesn't exist ([V] grep, only `curl`'s macOS-only file names it).

**Darwin reference:** configd `configd-596.15` `SystemConfiguration.fproj/SCProxies.c`, `scutil.tproj/tests.c` (`do_showProxyConfiguration`, `showProxy`), `Plugins/IPMonitor/proxy-configuration.c`, `ip_plugin.c:4167-4171`.

**Change.**
- Port `SCDynamicStoreKeyCreateProxies`, `SCDynamicStoreCopyProxies`, `SCDynamicStoreCopyProxiesWithOptions`, and `SCNetworkProxiesCopyMatching` (the `server`/`interface` arguments).
- Add `--proxy` to scutil. With no key, print an empty dictionary and exit 0 as Apple's does; do not publish a placeholder key.
- [I] In ipconfigd, at the primary-election point, publish `State:/Network/Global/Proxies` from the primary service's `Proxies` entity when one exists.
- Remove `--proxy` from the wiki's limits.

**Depends on:** nothing for the reader. The publisher needs the primary service's preferences entity (#427 for service IDs if it lands first).

**Done when:** `scutil --proxy` prints an empty dictionary on a clean system and prints a service's `Proxies` values when that service is primary and has them. Existing CI passes.

### N3 (new): scutil --nwi and network_information

**Problem.** `scutil --nwi` isn't ported and `nwi` state doesn't exist. Darwin publishes it from the primary-service election.

**Darwin reference:** configd `configd-596.15` `nwi/` (`network_information.c`, `_priv.c`, `_server.c`), `scutil.tproj/tests.c` (`do_nwi`), and `Plugins/IPMonitor/ip_plugin.c:4873-5051` for what the election writes.

**Change.**
- Port `nwi/`. Serve `org.nextbsd.SystemConfiguration.NetworkInformation` from ipconfigd over XPC, reusing the transport from the `--dns` ticket. Post `com.apple.system.SystemConfiguration.nwi` on update and `_SC_NOTIFY_NETWORK_CHANGE_NWI` as Apple's does.
- In ipconfigd, after each election, build the state and call `_nwi_state_store`. IPv4 list: bound interfaces, rank `iface_rank()`. IPv6 list: interfaces with a usable address in `State:/Network/Interface/<if>/IPv6`, same ranks. `NWI_IFSTATE_FLAGS_HAS_DNS` on the primary. Reach flags: `Reachable` when a router or direct route exists. No VPN server.
- Add `--nwi` to scutil with Apple's printing, and `__SCNetworkReachabilityPrintFlags`, which it uses. No state: `No network information`, exit 1.
- Remove `--nwi` from the wiki's limits.

**Depends on:** #429 (transport).

**Done when:** `scutil --nwi` lists the bound interfaces in rank order, with the primary first and DNS flagged on it, updates on a link change, and prints `No network information` with exit 1 when nothing is bound. Existing CI passes.

### N4 (new): SCNetworkReachability and scutil -r / -W

**Problem.** `scutil -r` needs `SCNetworkReachability`. Only a PTR-only subset exists, for hostnamed ([V] `src/libSystemConfiguration/SCNetworkReachability.c:16-33`).

**Darwin reference:** configd `configd-596.15` `SystemConfiguration.fproj/SCNetworkReachability.c`, `scutil.tproj/tests.c` (`do_checkReachability`, `do_watchReachability`), and `scutil.c:329-332` for usage.

**Change.**
- Port `SCNetworkReachabilityCreateWithName`, `CreateWithAddress`, `CreateWithAddressPair`, `CreateWithOptions`, `GetFlags`, `GetInterfaceIndex`, `SetCallback`, `ScheduleWithRunLoop`, `UnscheduleFromRunLoop` and `SetDispatchQueue` from `configd-596.15`, keeping the PTR path hostnamed uses working. Omit `HAVE_REACHABILITY_SERVER`, on-demand and VPN.
- Route lookups use `PF_ROUTE` `RTM_GET` (no `RTM_GET_SILENT` on NextBSD; Apple's fallback path handles that). Resolver state comes from `dns_configuration_copy` and reachability flags from `nwi_state_copy`. Change notification comes from `_SC_NOTIFY_NETWORK_CHANGE` and the nwi key.
- `-r`: synchronous `getaddrinfo` as Apple's sync path does. `-W`: `DNSServiceGetAddrInfo` through mDNSResponder on a dispatch queue (confirm unicast resolution works first; [V] mDNSPosix reads `/etc/resolv.conf` at start but doesn't reload).
- Flags that can be set: `Reachable`, `IsLocalAddress`, `IsDirect`, `ConnectionRequired` (resolver-state cases). `TransientConnection`, `ConnectionOnTraffic`, `ConnectionOnDemand`, `InterventionRequired` and `IsWWAN` are never set.
- Add `-r`, `-W`, and the `--dns <hostname>` form to scutil. Remove `-r` from the wiki's limits.

**Depends on:** #429, N3.

**Done when:** `scutil -r 8.8.8.8`, `scutil -r www.example.com` and `scutil -r <local address>` print correct flags, `scutil -W -r <name>` reports a change when the network goes down and comes back, and `scutil --dns <hostname>` prints the matching resolver. Existing CI passes.

---

## 9. Notes for sibling audits

- [V] #425 says `scutil --dns` reads `State:/Network/Global/DNS`. It doesn't (§0.6). #425 can stop at the State key and the resolv.conf work.
- [I] #427: the SPI bullets (`SCNetworkServiceGetEnabled`/`SetEnabled`, `SCPreferencesApplyChanges`) should move to S1, leaving #427 about ipconfigd behaviour and removing the Commit-for-Apply workaround.
- [V] #427 says "Have `scutil --prefs` `commit` apply, as Apple's does". At `configd-596.15` and `configd-1405.120.5`, `do_prefs_commit` only commits; apply is a separate `apply` command (`prefs.c:680-705`). Only `_prefs_save`, used by `--set`, does both.
- [I] #480: if the sibling audit keeps `SCNetworkSetEstablishDefaultConfiguration` in #480, drop it from S1, but #428 then needs #480's SPI too. Also consider adding `ServiceOrder`/`PrimaryRank` to the election (D3).
- [V] Bridge is compiled in and lagg is the kernel's bond ([V] `config/NEXTBSD:381, 400-401`), and there is no `device vlan` line in `config/NEXTBSD`. #480's "VLAN, bridge and bond" should check the VLAN case. I didn't check whether a kext provides it.
