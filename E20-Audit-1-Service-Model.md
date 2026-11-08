# Audit 01: E20 ipconfigd service model (#427, #480, #423, #426)

> Audit for the [E20 plan](E20-Networking-Gaps-Plan), 2026-11-08. Read-only research. Proposed-ticket names such as N1 are local to this audit; the plan has the final list and settles where audits differ.

> Audit for the E20 Networking gaps epic (nextbsd/nextbsd#543), 2026-11-08. Read-only research. Nothing was changed, commented on or triggered, and no machine was contacted.

Angle: the ipconfigd service model. For each ticket: is every claim still true against current nextbsd-userland main, what does Darwin do at its 10.9-era source, what would an implementing agent otherwise have to guess, and what order should they land in.

Sources were read at these revisions:

| Source | Revision | How |
|---|---|---|
| `nextbsd/nextbsd-userland` | `e9ff541` (2026-11-07) | shallow clone |
| `nextbsd/nextbsd-kernel` | `0dc5fe1` (2026-11-07) | shallow clone; grep only |
| `nextbsd/nextbsd`, `nextbsd/nextbsd-overlays`, `nextbsd/nextbsd-ci` | `2adf5a5`, `88c9aba`, `ad41861` | shallow clones |
| Apple `bootp` (IPConfiguration, `ipconfig`) | tag `bootp-268.1` | shallow clone. `IPConfiguration.bproj/Info.plist:9-10` says 13.0.1 (Darwin 13) |
| Apple `configd` (SystemConfiguration, PreferencesMonitor, InterfaceNamer, SCMonitor, scutil) | tag `configd-596.15` | shallow clone. `SystemConfiguration.fproj/Info.plist:19-24` says 1.13.1 |
| Apple `xnu` (`bsd/net/if_vlan.c`, `if_bond.c`, `if_bridge.c`) | tag `xnu-2422.115.4` | `gh api` contents |
| FreeBSD `releng/15.1` (`sys/netinet/if_ether.c`, `sys/netinet6/nd6.h`, `sys/net/if_vlan.c`, `if_bridge.c`, `if_lagg.c`) | `releng/15.1` | `gh api` contents |
| Ticket bodies, wiki `Network-Configuration.md` | scratchpad copies | local |

**[V]** verified in source, with a path and line. **[I]** inference or design judgement. **[D]** Darwin behaviour from documentation or general knowledge, not source I read. Tag-to-release mapping (268.1 and 596.15 are 10.9-era; xnu-2422 is 10.9) is **[D]**, the Info.plist versions above are the only in-source anchor. Darwin citations are `bootp-268.1` or `configd-596.15`. Citation shorthand: `src/...` and NextBSD-only file names (`ipconfig_prefs.c`, `sc_publish.c`, `bound_state.c`, `ipconfig.c`, `dhcp_discover.c`) are nextbsd-userland; a bare `ipconfigd.c:N` is `bootp-268.1/IPConfiguration.bproj/ipconfigd.c`, and NextBSD's is always written `src/IPConfiguration/ipconfigd.c:N`.

Tickets are numbered as in the issue tracker; proposed children are `#427a/b`, `#426a/b`, `#480a/b`.

---

## 0. Findings that change the plan (read first)

1. **[V] `#480` is not a prerequisite for `#423` or `#426`, and it does not remove "the link-driven start path".** The link events stay under the service model: on Darwin link status still starts and stops a service (`dhcp_check_link`, `IFEventID_link_status_changed_e`, `dhcp.c:1757-1772`; `linklocal.c:587-604`; `failover.c:344-361`). What #480 really removes is the **no-service fallback to DHCP** at `src/IPConfiguration/ipconfigd.c:1012-1015` (`method_lookup`) and the MAC-derived ID. `#423` and `#426` need neither gone. They collide with #480 only in `ipconfigd.c`. Recommendation: leave #480 parked, last (see §2).

2. **[V] `#427` ticket text is wrong about Apple's `scutil --prefs`.** The ticket says `commit` should apply "as Apple's does". It does not. `do_prefs_commit` is commit-only (`configd-596.15/scutil.tproj/prefs.c:683-693`), there is a separate `apply` command (`scutil.tproj/commands.c:279-282`, `do_prefs_apply`, `prefs.c:697-703`), and `_prefs_save()`, used by `scutil --set`, is commit plus apply (`prefs.c:207-233`). So NextBSD's wiki recipe, which ends in a bare `commit` and expects the address to change at once (`Network-Configuration.md:164-165, 192, 207-209`), relies on the workaround. Following Darwin means `--prefs` gets an `apply` verb and the wiki recipes gain one line. §3 Q2.

3. **[V] `#480`'s per-type table misreads VLAN, bond and bridge.** The `config_method_start` default branch ("can't do ARP") only hits non-Ethernet link types (`ipconfigd.c:3668-3678`). On Darwin a configured VLAN, bond or bridge reports `IFT_ETHER`, so all methods including DHCP apply (`xnu-2422.115.4 if_vlan.c:1420`, `if_bond.c:2092-2093`, `if_bridge.c:1290-1291`; Darwin's `if_link_type` is the raw `ifi_type`, `bootplib/interfaces.c:225-229, 608-611`). On NextBSD those are `IFT_L2VLAN`, `IFT_BRIDGE`, `IFT_IEEE8023ADLAG` (FreeBSD `if_vlan.c:1180-1187`, `if_bridge.c:889`, `if_lagg.c:770`). A literal port would make `vlan0` manual-only, which is the opposite of Darwin. The rule must be "treat those three types as Ethernet class", not "manual only".

4. **[V] The new-interface default service on 10.9 is not done by PreferencesMonitor or InterfaceNamer in the normal case.** InterfaceNamer only runs `updateNetworkConfiguration` when `/usr/libexec/UserEventAgent` is missing, i.e. the Recovery OS (`Plugins/InterfaceNamer/ifnamer.c:1840-1849`). The regular path is SCMonitor, a UserEventAgent plugin, whose default action is a **prompt**, with auto-configure only when the action key says `Configure` or the session already holds admin rights (`SCMonitor/monitor.c:55-63, 536-630`). PreferencesMonitor only creates the initial set when none exists (`Plugins/PreferencesMonitor/prefsmon.c:120-205`). NextBSD has no UserEventAgent and no GUI session, so the daemon-level equivalent is the "Configure" action (§4 row 6).

5. **[V] DHCP failure is terminal today, and it also kills IPv6.** On no lease, `dhcp_run_on_interface` returns (`src/IPConfiguration/ipconfigd.c:807-813`), the worker loop exits (`src/IPConfiguration/ipconfigd.c:928-929`) and nothing retries until the next link event. `service_run_bound` is the only caller of `bring_v6_up` (`src/IPConfiguration/ipconfigd.c:686`), so an interface with no DHCP gets no IPv6 either, despite the wiki's "IPv6 runs alongside IPv4" (`Network-Configuration.md:389`). Darwin retries the INIT state 60 s after no-server, forever (`dhcp.c:3220-3232`) and IPv6 is an independent service (`ipconfigd.c:1379-1436`). #426's link-local fallback and #423's worker split both have to fix this.

6. **[V] CI imposes an ordering constraint on `#423`.** `boot-test.sh` expects `IPCFG-BOUND` then later `IPCFG-RA` as sequential `expect` blocks (`tests/boot-test.sh:1230-1240, 1289-1297`), run against the same log. `IPCFG-RA` is `must-pass` with `t=fail` (`nextbsd-ci/manifest/markers.tsv:55`). Making IPv6 start before IPv4 binds would print `IPCFG-RA-OK` first, and the `IPCFG-BOUND` expect discards it [I]. The worker split must start the IPv6 service after the first IPv4 result (bound or given up), never earlier. CI is the only gate, so this is a hard constraint.

7. **[V] `ipconfig set` priority differs from Darwin.** NextBSD makes a `set` method win over preferences until the next `set` or a restart (`src/IPConfiguration/ipconfigd.c:234-240, 996-1009`, wiki `:250-253`). On Darwin a `set_if` service has a generated `<Method>-<if>` ID and is not `is_dynamic` (`ipconfigd.c:3793-3825, 975-991`), so the next configuration change frees it (`ServiceConfigListFreeInactiveServices`, `:5131-5157`, skips only `is_dynamic` services). This is behaviour #480 inherits and #427b must not hard-code. §3 Q3.

8. **[V] No kernel ABI change is needed for any of the four tickets.** Darwin's `SIOCARPIPLL`, `SIOCPROTOATTACH*`, `SIOCLL_START/STOP`, `SIOCAUTOCONF_*` have no NextBSD counterpart and are not needed: `SIOCARPIPLL` only toggles Darwin's link-local ARP gate (`bootp-268.1 linklocal.c:107-148`) and FreeBSD 15.1 already broadcasts link-local ARP replies (`sys/netinet/if_ether.c:1073-1083`); the IPv6 attach/detach and autoconf ioctls map to `ND6_IFF_IFDISABLED`, `ND6_IFF_AUTO_LINKLOCAL`, `ND6_IFF_ACCEPT_RTADV` (FreeBSD `nd6.h:81-92`, already used at `apply_lease_v6.c:166-170`). None of `SIOCARPIPLL`/`SIOCPROTOATTACH`/`SIOCLL_START` appear in `nextbsd-kernel` (grep, no hits). Nothing here needs maintainer sign-off on ABI.

9. **[I] Link-local must not win the primary election.** `iface_rank` ranks by name, wired above wireless (`bound_state.c:86-100`), and any `bound_state_set` interface is electable (`bound_state.c:49-63, 179`). If a DHCP-failed `em0` gets a 169.254 address through the same `service_run_bound` path, it outranks a healthy `wlan0` and `State:/Network/Global/IPv4` points at an interface with no router. #426a has to keep link-local out of the election unless nothing else is bound. Darwin handles this through service order and the Router-based IPMonitor election **[D]**.

10. **[V] Small corrections to record.** `DEFEND_IP_ADDRESS_COUNT` is 5 (`src/IPConfiguration/ipconfigd.c:227`, wiki `:400`), but `bootp-268.1` is 3 (`ipconfigd.c:360`, `Info.plist:45-46`); the code comment calling it "Darwin's default" is stale against this tag. Not in scope here, recorded for a separate fix. `src/libSystemConfiguration/SCNetworkInterface.c:479-482` writes `Type = Hardware = interface_type`, so a Wi-Fi service gets `Type IEEE80211`; on Darwin Wi-Fi entities are `Type Ethernet`, `Hardware AirPort` (`configd-596.15/SystemConfiguration.fproj/SCNetworkInterface.c:281, 883`). The bridge/VLAN/Wi-Fi Interface entity needs aligning before `#480` trusts types. `Makefile:60-61` in `src/configd` claims libSystemConfiguration installs after configd; `build-userland.sh:619-626` installs it before configd (`:813-816`), so that comment is stale.

---

## 1. Ticket table

| Ticket | Verdict | Why |
|---|---|---|
| **#427** | **split** into `#427a` (Apply) and `#427b` (service ID, `__INACTIVE__`) | The two halves touch different code and have different CI risk. All claims true except `scutil --prefs commit` applying (finding 2). Rewrite Darwin reference with tags. |
| **#480** | **split** into `#480a` (default services) and `#480b` (service-driven cutover); keep **parked**, needs-audit cleared | Too big for one ticket; finding 1, 3, 4. Depends on `#427b`. Not a prerequisite for `#423`/`#426`. |
| **#423** | **needs edits** | Claims hold, but the ticket misses the CI ordering (finding 6), the `RouterAdvertisement` method, absent-entity semantics, and the upgrade effect. Stays one ticket, two commits. |
| **#426** | **split** into `#426a` (LinkLocal and DHCP fallback) and `#426b` (INFORM, BOOTP, Failover) | Fallback needs a DHCP retry loop and primary-election work the methods do not. Failover parse is also wrong today. |

### Claim check

**#427**
- MAC-derived UUID: **true**. `format_service_uuid` (`sc_publish.c:110-134`), `make_key` (`:216-225`), cached per interface (`:177-188`) [V].
- `__INACTIVE__` ignored, `SCNetworkServiceGetEnabled` not ported: **true**. No such function in `SCNetworkService.c`; `prefs_read` checks only the protocol (`ipconfig_prefs.c:218, 283`) [V]. `kSCResvInactive` exists but only the protocol path honours it (`SCNetworkConfigurationInternal.h:33`, `SCNetworkProtocol.c:190`) [V].
- `SCPreferencesApplyChanges` doesn't exist, writers only commit, readers accept Commit: **true**. Absent from `SCPreferences.c`; the enum exists (`SCPreferences.h:52-53`); `prefsNotify` always posts Commit (`SCPreferences.c:1220-1222`); `ipconfig_prefs.c:371-376` accepts either; `scutil/prefs.c:106-109` and `commands.c:184-187` say so [V]. hostnamed has **no filter at all** rather than a workaround: `prefs_cb` never inspects the type (no `kSCPreferencesNotification` in `src/hostnamed`) [V].
- "Have `scutil --prefs commit` apply, as Apple's does": **false**, finding 2.
- Already landed since filing: nothing on this ticket.

**#480**
- Link-driven DHCP on any Ethernet: **true**, `on_link_event` plus `evaluate_interface` Ethernet gate (`sc_link_watch.c:482-484`, `src/IPConfiguration/ipconfigd.c:1469`), no-service DHCP at `src/IPConfiguration/ipconfigd.c:1012-1015` [V].
- Per-type rules: true as `config_method_start` reads (`ipconfigd.c:3646-3679`) but **wrong in effect for VLAN/bond/bridge**, finding 3 [V]. Also a type filter exists at the Interface entity: only `Ethernet`, `FireWire`, `Loopback` (and `6to4` for IPv6) get services (`ipconfigd.c:4556-4561, 4587-4593`) [V].
- "Apply Apple's rules; that also allows manual on VLAN/bridge/bond": partly already possible. Nothing enforces a type rule on the prefs or `ipconfig set` paths today: `on_prefs_changed` → `service_reconfigure` → `service_start` → `dhcp_worker_start` has no type check, so DHCP could be started on a VLAN by a commit, but `evaluate_interface` filters the link path (`src/IPConfiguration/ipconfigd.c:1099-1117, 1162-1168`; `sc_link_watch.c:482`) [V].
- Darwin reference "PreferencesMonitor/InterfaceNamer create the default service": **partly wrong**, finding 4 [V].
- Remove MAC identity "once every configured interface has a service": sound; also `ipconfig set` needs an ID then (Darwin `<Method>-<if>`, `ipconfigd.c:975-991`) [V].

**#423**
- IPv6 entity ignored: **true**, `prefs_read` reads IPv4 and DNS only (`ipconfig_prefs.c:283-284`); `kIPCfgEntIPv6` is used only to reject (`ipconfigd_mig.c:37, 269-277`) [V].
- "Every interface with a link runs RA/SLAAC": **true only after IPv4 binds** (`src/IPConfiguration/ipconfigd.c:686-687`; finding 5) [V]. Scope the problem statement.
- `ipconfig set` answers `operation not supported` because one worker does both: **true** (`ipconfigd_mig.c:270-277`, client side builds the requests at `ipconfig.c:715-724`) [V].
- Darwin methods: true, plus `RouterAdvertisement` (`ipconfigd.c:4306`, mapped with Automatic at `:3601-3611`) [V]. Reference file is `ipconfig.tproj/client.c:680-691`, not "`client.c` `S_set`" as a bootp path [V].
- Nothing landed yet.

**#426**
- Parsed but unserved, `not supported`, no fallback: **true** (`ipconfig_prefs.c:67-74, 88-92, 306-310`; `src/IPConfiguration/ipconfigd.c:1188-1190`) [V].
- Bug not in the ticket: `Failover` is parsed with **no address** (`ipconfig_prefs.c:172-173` covers only Manual and INFORM), though Darwin treats it as manual-shaped (`ipconfigd.c:4168, 4246-4259`, `ipconfigd_types.h:107-115`) [V].
- `ipconfig set` already builds a Failover request with address, mask and timeout (`ipconfig.c:542-556`), though Apple's usage list omits it (`client.c:73`) [V].
- Nothing landed yet.

---

## 2. Dependency order

Collisions [V, from the code paths above]:

| File | #427a | #427b | #423 | #426a | #426b | #480a | #480b |
|---|---|---|---|---|---|---|---|
| `src/IPConfiguration/ipconfigd.c` | | ✓ | ✓✓ | ✓✓ | ✓ | | ✓✓ |
| `src/IPConfiguration/ipconfig_prefs.c` | ✓ | ✓ | ✓ | | ✓ | | ✓ |
| `src/IPConfiguration/ipconfig_method.h` | | ✓ | ✓ | | ✓ | | ✓ |
| `src/IPConfiguration/sc_publish.c` | | ✓ | ✓ | ✓ | | | ✓ |
| `src/IPConfiguration/sc_link_watch.c` | | | | | | | ✓ |
| `src/IPConfiguration/ipconfigd_mig.c` | | ✓ | ✓ | ✓ | ✓ | | ✓ |
| `src/IPConfiguration/dhcp_discover.c` | | | | ✓ | ✓ | | |
| `src/IPConfiguration/bound_state.c` | | | ✓ | ✓ | | | ✓ |
| `src/libSystemConfiguration/SCPreferences.{c,h}` | ✓ | | | | | | |
| `src/libSystemConfiguration/SCNetworkService.c`, `SCNetworkSet.c`, `SCNetworkInterface.c` | | ✓ | | | | ✓ | ✓ |
| `src/scutil/prefs.c`, `commands.c` | ✓ | | | | | | |
| `src/hostnamed/prefs_monitor.c`, `hostnameprefset.c`, `hostname_observer.c` | ✓ | | | | | | |

**Recommended order:**

```
#427a  (Apply)                  standalone
#427b  (service ID, __INACTIVE__)   after #427a
#423   (worker split, IPv6 methods)  after #427b
#426a  (LinkLocal + DHCP fallback)   after #423
#426b  (INFORM, BOOTP, Failover)     after #423; order vs #426a free
#480a  (default services, known list)   after #427b
#480b  (service-driven cutover)   after #480a, last
```

Answers to the question asked:

- **Should #427 and #480 land before #423 and #426?** #427 yes, #480 no.
- **#480 prerequisite?** No, finding 1. It stays parked and last. Land it only when the maintainer wants the default-service behaviour; it can wait until the rest of E20 is done.
- **#423 before #426:** yes [I], both rework `dhcp_worker_main` / `service_run_bound`, and #426a's failure path is easier once the worker can run IPv4 and IPv6 independently.

---

## 3. Decisions that need the maintainer

**Q1. Where does "PreferencesMonitor + default service" live (`#480a`)?** Darwin runs these inside configd as plugins [V, `prefsmon.c`, `ifnamer.c`]. NextBSD's configd deliberately has no CF and no SC link (`src/configd/Makefile:77-83`; it hand-builds XML, `config_link_monitor.c:169`) and ipconfigd and hostnamed each read SCPreferences themselves (`ipconfig_prefs.h:8-12`).
Options: (a) a small standalone daemon `org.nextbsd.PreferencesMonitor`, the shape KernelEventMonitor started in; (b) a thread inside configd, linking CF and SC; (c) keep it in ipconfigd, which is the least Darwin-shaped.
**Recommendation: (a)**, flattening only `Sets/<current>/Network` to `Setup:/Network/*` and leaving `/System` to hostnamed for now, so the existing `Setup:/System` publisher in `prefs_monitor.c` does not double-write. The tickets are written for (a).

**Q2. `scutil --prefs commit` follows Darwin?** Darwin: commit does not apply; a separate `apply` exists (finding 2). **Recommendation: follow Darwin**: `commit` commits, `apply` applies, `--set` does both; update the wiki recipes (one added line each). Alternative: keep `commit` applying for convenience, as today.

**Q3. Existing services with no IPv6 entity on upgrade (`#423`).** Darwin: absent entity means no IPv6 service and IPv6 detached (`ipconfigd.c:4596-4602, 1341`) [V]. Wiki-recipe services have only `IPv4` and `DNS` (`Network-Configuration.md:151-160`), so they lose IPv6 when this lands; today they get SLAAC. **Recommendation: follow Darwin (absent = off)**, and put the one-line "add an `IPv6` entity with `ConfigMethod Automatic`" note in the wiki and the PR. NextBSD has few installs. Alternative: treat absent as Automatic until #480 lands. (`ipconfig set` priority, finding 7, is a smaller question: recommended default in §4 row 9.)

---

## 4. Defaults (every value an agent would otherwise guess)

Darwin source is `bootp-268.1` / `configd-596.15` unless stated. Recommendation follows Darwin unless noted.

| # | Default question | Darwin behaviour | Recommended answer for NextBSD | Ticket |
|---|---|---|---|---|
| 1 | Link-local fallback on by default for DHCP? | **On.** `DHCP_FAILURE_CONFIGURES_LINKLOCAL TRUE` (`ipconfigd.c:357`, `Info.plist:51-52`) [V] | On, per DHCP service, only when the service has no IP | #426a |
| 2 | Fallback timeout? | At DHCP try ≥ 5 (`dhcp.c:2021`, retry count 4, `ipconfigd.c:355`, `Info.plist:43-44`) with ladder 1, 2, 4, 8 s (`Info.plist:81-86`) so about **15 s** [V] | Adopt Darwin's ladder 1,2,4,8,8… (`RetryCount 9`, `Info.plist:89-90`) for INIT; LL at try 5 | #426a |
| 3 | DHCP keeps running while link-local is up, and after? | Yes; no-server retries INIT after 60 s, forever (`dhcp.c:3224-3232`) [V]. On DHCP success: `LINKLOCAL_NO_ALLOCATE`, address removed (`dhcp.c:2917-2918, 3162-3163`, `DHCP_SUCCESS_DECONFIGURES_LINKLOCAL`) [V]. | Same: a worker that gets no lease loops DHCP every 60 s, keeps the 169.254 address, and swaps it for the lease on success. | #426a |
| 4 | Link-local address selection | 169.254.1.0–169.254.254.255, keep a previous one, max 10 tries then 30 s back-off (`linklocal.c:79-95, 324-333, 396-405`). Keeps address across restart via interface scan (`:175-190`) [V] | Same. `arp_probe` reused; probes count as collisions as on Darwin (`linklocal.c:494`) | #426a |
| 5 | `Setup:` vs direct SCPreferences; `__INACTIVE__` | PreferencesMonitor's flatten drops inactive dictionaries; ipconfigd sees only `Setup:` (`prefsmon.c:399-402`, `ipconfigd.c:4693-4728`) [V] | `#427b`: `SCNetworkServiceGetEnabled` in `prefs_read`. Later `#480a` flattens to `Setup:`; `#480b` reads `Setup:`. | #427b |
| 6 | New-interface default service | First boot (no CurrentSet): "Automatic" set, default service per interface (`prefsmon.c:161-189`) [V]. New hot-plug: SCMonitor, default action Prompt, or Configure (`monitor.c:55-63, 588-615`) [V]. | First boot: as Darwin. New interface: **Configure** (no GUI). Interface gets a service only if it has none. Wired and Wi-Fi only; virtual interfaces are not auto-served, they are configured by hand. Persist the known interfaces in `NetworkInterfaces.plist` (`ifnamer.c:240`) so a deleted service stays deleted. | #480a |
| 7 | Default service content | `IPv4 ConfigMethod DHCP`, `IPv6 ConfigMethod Automatic`, `DNS {}`, `Proxies` (`NetworkConfiguration.plist` `Protocol/Ethernet`, read with plistlib) [V]. Name from interface, set name "Automatic". | Same. Leave Proxies out until something reads it [I]. Port `SCNetworkServiceEstablishDefaultConfiguration` and `SCNetworkSetEstablishDefault*`. | #480a |
| 8 | Upgrade of existing installs | Darwin has no equivalent; one-time logic exists for "no CurrentSet" only [V, `prefsmon.c:120-205`]. | One-shot migration when `NetworkInterfaces.plist` is absent: for every present Ethernet/Wi-Fi interface lacking a service, add a default one; record all as known. Existing services and `/System` keys untouched. Matches today's "no service → DHCP". | #480a |
| 9 | `ipconfig set` identity and priority | `set_if` service ID `<Method>-<if>`, freed by the next configuration change (`ipconfigd.c:975-991, 5131-5157`; finding 7) [V] | Keep today's "set wins until restart" for now: no behaviour change in #427b. If the maintainer wants Darwin priority, it goes in #480b. IDs: use `<Method>-<if>` from #427b. | #427b |
| 10 | MAC-derived service ID | No MAC IDs exist on Darwin; service ID from prefs, or `<Method>-<if>` [V] | Keep MAC ID only for no-service interfaces until #480b. Removed in #480b, where every configured interface has a service. | #427b, #480b |
| 11 | IDs when a service's interface moves | `S_set_service` stops the old, starts on new, by serviceID (`ipconfigd.c:5183-5195`) [V] | Worker keyed by ifname today, so changing `service_id` for an ifname unwinds and restarts it (`src/IPConfiguration/ipconfigd.c:1140`, memcmp currently misses it). | #427b |
| 12 | Service with no `Interface` or no `DeviceName` | Skipped (`ipconfigd.c:4760-4774`) [V] | Already the case (`ipconfig_prefs.c:261-266`). | — |
| 13 | Multiple services per interface | Supported, deduped by method (`ipconfigd.c:5076-5090`) [V] | Stay one-per-interface as today (`ipconfig_prefs.c:268-276`). Design keys so this stays possible; not in these tickets [I]. | — |
| 14 | IPv6 method names and shape | `Automatic`, `Manual` (`Addresses`, `PrefixLength`), `LinkLocal`, `RouterAdvertisement`, `6to4` (`ipconfigd.c:4295-4319, 4366-4426`). `Manual` rejects fe80::/10 (`:4387-4392`) [V] | Same. `RouterAdvertisement` behaves as `Automatic`. `6to4` remains unsupported, as in the ticket. | #423 |
| 15 | IPv6 "off" | No IPv6 service; `inet6_linklocal_stop`, then detach (`ipconfigd.c:1331-1343`) [V] | Set `ND6_IFF_IFDISABLED` and remove the interface's IPv6 addresses. Clear `ND6_IFF_ACCEPT_RTADV` on non-Automatic. | #423 |
| 16 | IPv6 start order | Independent of IPv4 (`ipconfigd.c:1379-1408`) [V] | Independent in code, but **starts only after the first IPv4 result** on this interface (bound, given up, or IPv4 method NONE), for CI ordering (finding 6). Non-gating for the IPv4 "ready" that `ipconfig waitall` sees. | #423 |
| 17 | Link-local fallback vs primary | Service-order election [D]. | Link-local-only interfaces are never elected primary while any other interface holds a routable address; never get a default route. | #426a |
| 18 | 169.254/16 subnet route without an address | Darwin keeps a no-address link-local child with a subnet route so peers stay reachable (`linklocal.c:235-305`, `ipconfigd.c:2692-2700`) [V] | Out of scope for #426a, filed as a follow-up if wanted [I]. | #426a |
| 19 | INFORM semantics | Probe address, install; DHCPINFORM with ciaddr; address stays even with no reply (`dhcp.c:736, 750, 640-666`); mask from reply only if none set; router from reply (`:645-655`) [V] | Same. | #426b |
| 20 | BOOTP semantics | BOOTP request/reply, no lease; retry ladder; after RetryCount fail and retry in 2 min (`bootp.c:262-275, 394-395`) [V] | Same. DHCP does not accept BOOTP replies (`DHCPAcceptsBOOTP` false, `Info.plist:41-42`) [V]. | #426b |
| 21 | Failover semantics | Manual-shaped, no router (`failover.c:179-182`), optional `FailoverAddressTimeout` seconds, 0 means forever (`:185-191`, `ipconfigd.c:4246-4259`); random 0-4 s start, conflict → retry 10 s (`failover.c:125, 163-167`); ARP collision → restart (`:328-341`) [V] | Same. | #426b |
| 22 | `Setup:` write of read-only filesystem | `EROFS` commit tolerated, still applies (`prefsmon.c` EROFS path) [V] | Same. | #480a |

---

## 5. Proposed replacement ticket bodies

### #427a. SCPreferences: port `SCPreferencesApplyChanges`

**Problem.** `SCPreferencesApplyChanges` doesn't exist, so `kSCPreferencesNotificationApply` is never delivered. [V] `SCPreferences.h:52-53`, `SCPreferences.c:1220-1222`. Readers accept Commit in place of Apply (`src/IPConfiguration/ipconfig_prefs.c:371-376`), and `scutil --prefs` works around it (`src/scutil/commands.c:184-187`, `prefs.c:106-109`) [V].

**Darwin reference** (`configd-596.15`).
- `SystemConfiguration.fproj/SCPApply.c:87-125`: Apply posts a separate key from Commit (`sessionKeyApply`, `SCPOpen.c:835-840`, delivered `:771-777`) [V].
- `scutil.tproj/prefs.c`: `_prefs_save` (used by `--set`) commits and applies, `:207-233`; `do_prefs_commit` is commit-only, `:683-693`; `do_prefs_apply`, `:697-703`; `commands.c:279-282` [V].

**Change.**
- Add `SCPreferencesApplyChanges`, posting a new `SCPreferences:apply:<prefsID>` key next to the commit key, and deliver `kSCPreferencesNotificationApply` to watchers. [I, mirrors `SCPApply.c`]
- `src/scutil`: add `apply` to `--prefs`; `_prefs_save` commits and applies; `commit` remains commit-only (§3 Q2 of the audit).
- `ipconfigd` (`ipconfig_prefs.c`) acts on Apply only. `hostnamed` (`prefs_monitor.c`) filters on Apply too. Make `hostnameprefset.c:78,105` and `hostname_observer.c:160` call Apply after commit, so the existing CI rounds still see changes [V for the call sites].
- Other writers need no change. Each one uses its own preference file with no watcher (`src/WLAN/airport.c:287`, `src/Bluetooth/btcf.c:194`, `pmconfigd`) [V].

**Depends on.** Nothing.

**Done when.** `scutil --prefs` has `apply`. `commit` writes the file without triggering ipconfigd. `apply` triggers it. `scutil --set` both commits and applies. Existing CI passes as-is. Wiki: `Network-Configuration.md` recipes gain `apply`.

---

### #427b. ipconfigd: publish under the service ID; honour `__INACTIVE__`

**Problem.** Published state keys use a MAC-derived UUID (`src/IPConfiguration/sc_publish.c:110-134, 216-225`) [V], so `Setup:` and `State:` keys for the same service don't line up. A service's `__INACTIVE__` flag is ignored: only a disabled protocol counts (`ipconfig_prefs.c:218, 283`) and `SCNetworkServiceGetEnabled` is not ported [V].

**Darwin reference.** `configd-596.15`: `SystemConfiguration.fproj/SCNetworkService.c:1009-1025` (`SCNetworkServiceGetEnabled`); `Plugins/PreferencesMonitor/prefsmon.c:399-402` (inactive dropped) [V]. `bootp-268.1`: `IPConfiguration.bproj/ipconfigd.c:5091-5095, 5167-5195` (service keyed by ID); `:975-991` (no-prefs ID is `<Method>-<if>`) [V].

**Change.**
- Port `SCNetworkServiceGetEnabled` and `SCNetworkServiceSetEnabled`. `prefs_read` skips disabled services. [I]
- `struct prefs_entry` carries the service ID. `sc_publish` uses it for `State:/Network/Service/<serviceID>/…` when there is one, else the MAC-derived ID for an interface with no service. Service with `ipconfig set`: `<Method>-<if>` [V, Darwin].
- `service_reconfigure` compares the service ID too, so a commit that only changes the ID restarts the worker (`src/IPConfiguration/ipconfigd.c:1140`, currently memcmp of method only) [V].
- `State:/Network/Global/IPv4 PrimaryService` follows the same ID (`sc_publish.c:607`) [V].

**Depends on.** #427a recommended first, not strictly.

**Done when.** For a service in the current set, `show State:/Network/Service/<serviceID>/IPv4` works with the preferences' service ID. A service marked `__INACTIVE__` is left alone: no address, no published state. Existing CI passes as-is. Wiki line for #427 comes out (`Network-Configuration.md:468-470`).

---

### #423. ipconfigd: per-interface IPv6 ConfigMethod

**Problem.** ipconfigd ignores the service's IPv6 entity (`src/IPConfiguration/ipconfig_prefs.c:283-284`) [V]. SLAAC runs only after IPv4 binds (`src/IPConfiguration/ipconfigd.c:686-687`) [V], so an interface with no IPv4 result gets no IPv6 either. `ipconfig set` builds the `-V6` and `NONE-*` requests (`ipconfig.c:715-724`) but ipconfigd answers `operation not supported`, because one worker runs DHCPv4 and SLAAC together (`ipconfigd_mig.c:270-277`) [V].

**Darwin reference** (`bootp-268.1`).
- `IPConfiguration.bproj/ipconfigd.c:4295-4319, 4340-4490` (methods and fields), `:3601-3627` (method to thread), `:1331-1343, 1379-1408` (attach, link-local, detach) [V].
- `manual_v6.c` (`manual_v6_start`, `manual_v6_address_changed`: publish after DAD, conflict removes the address), `linklocal_v6.c:48-76`, `rtadv.c` [V].
- `ipconfig.tproj/client.c:680-691` (NONE-V4 and NONE-V6 as an empty sub-dictionary) [V].

**Change.**
- `ipconfig_prefs.c`: parse `IPv6.ConfigMethod`: `Automatic`, `RouterAdvertisement` (as Automatic), `Manual` with `Addresses`, `PrefixLength`, `LinkLocal`. Reject a fe80::/10 Manual address (`ipconfigd.c:4387-4392`). Absent or disabled entity means off (Darwin; §3 Q3).
- Interfaces with no service: IPv6 stays `Automatic`, as today (until #480).
- Split the worker into IPv4 and IPv6 services that start and stop independently. Start the IPv6 service only after the interface's first IPv4 result (bound, given up, or IPv4 NONE). IPv4's "ready" (`ipconfig waitall`) does not wait for IPv6.
- `Manual`: install with infinite lifetimes via the existing `install_v6_address`, publish `State:/Network/Service/<id>/IPv6` after DAD passes, reuse #407/#349 for duplicates.
- `LinkLocal`: fe80:: only. `Off`: set `ND6_IFF_IFDISABLED`, remove the interface's IPv6 addresses (FreeBSD `nd6.h:81-92`; `apply_lease_v6.c:166-170` is the existing pattern) [V].
- `_ipconfig_set`: serve `MANUAL-V6`, `AUTOMATIC-V6`, `NONE-V6`, `NONE-V4` (`client.c:680-691`). `6TO4` stays unsupported.

**Depends on.** #427b (so IPv6 keys land under the service ID).

**Done when.** A service's `IPv6` entity sets Automatic (SLAAC as now), Manual (`fe80::` rejected), link-local-only, or off. `ipconfig set <if> MANUAL-V6|AUTOMATIC-V6|NONE-V6|NONE-V4` work and change only that family. Existing CI passes as-is, with `IPCFG-RA` after `IPCFG-BOUND`. Wiki IPv6 limit line (`Network-Configuration.md:465-466`) and the `:389-392` text come out.

---

### #426a. ipconfigd: LinkLocal method and DHCP→link-local fallback

**Problem.** `LinkLocal` is parsed but unserved (`ipconfig_prefs.c:72, 88-92`) [V]. DHCP failure is terminal: the worker exits and nothing retries until the next link event (`src/IPConfiguration/ipconfigd.c:807-813, 928-929`) [V]. There is no 169.254 fallback.

**Darwin reference** (`bootp-268.1`, `IPConfiguration.bproj`).
- `linklocal.c:79-95, 307-428`; `:494` probes count as collisions [V].
- `dhcp.c:2013-2025, 2279-2284, 2916-2918, 3162-3163, 3224-3232` (fallback at try 5, removed on lease, 60 s INIT retry) [V].
- `ipconfigd.c:2503-2532, 2596-2700, 348-358, 6931-6947`, `Info.plist:43-44, 51-52, 81-90` [V].

**Change.**
- Serve `LinkLocal`: RFC 3927 address per `linklocal.c`, `arp_probe` with probes as collisions, ARP defend as for other methods, mask 255.255.0.0, no router.
- A DHCP service that has no lease runs Darwin's ladder (`Info.plist` 1, 2, 4, 8 s, `RetryCount 9`) and retries INIT every 60 s instead of exiting.
- At DHCP try 5 (about 15 s), the DHCP service installs a link-local address, keeps it while DHCP retries, and removes it when a lease binds. `IPCFG-BOUND-OK` is emitted only for a real lease; `IPCFG-BOUND-FAIL` is emitted once per acquire, not on every 60 s retry, as today. No `IPCFG-*` marker changes.
- `bound_state` flags link-local bindings and excludes them from primary election unless nothing else is bound.
- Add `LinkLocal` to `ipconfig_method_is_served()` and `_ipconfig_set`.
- No `SIOCARPIPLL`: FreeBSD already broadcasts link-local ARP replies (`if_ether.c:1073-1083`) [V].

**Depends on.** #423.

**Done when.** A service set to `LinkLocal` gets a 169.254 address. A DHCP interface with no server gets a 169.254 address after about 15 s, keeps retrying, and swaps to a lease when one arrives, with the primary and DNS unaffected on other interfaces. Existing CI passes as-is. Wiki limit line for #426 (`Network-Configuration.md:458-461`) is updated, link-local part removed.

---

### #426b. ipconfigd: INFORM, BOOTP and Failover

**Problem.** These are parsed but unserved (`ipconfig_prefs.c:69-73, 88-92`) [V]. `Failover` is parsed without its address (`ipconfig_prefs.c:172-173`) [V].

**Darwin reference** (`bootp-268.1`).
- `IPConfiguration.bproj/dhcp.c:700-790, 640-666, 943-1010` (INFORM). `bootp.c:245-275, 380-430` (BOOTP). `failover.c:113-199, 246, 289-343`. `ipconfigd.c:4168-4259` (parsing, `FailoverAddressTimeout`), `ipconfigd_types.h:107-115` [V].

**Change.**
- Parse `Failover` like Manual, plus `FailoverAddressTimeout` seconds. Add a `FailoverAddressTimeout` field in `ipconfig_method_info`.
- INFORM: reuse `manual_run_on_interface`'s probe and install, send DHCPINFORM with ciaddr, take mask and router from the reply, keep the address on no reply.
- BOOTP: BOOTREQUEST/BOOTREPLY via the DHCP BPF path, no lease, 2 min retry after retries are exhausted. Accept no BOOTP reply on a `DHCP` service.
- Failover: Manual with no router, a random 0-4 s start, `FailoverAddressTimeout` timer (0 = forever), 10 s retry on conflict, restart on ARP collision.
- Add each to `ipconfig_method_is_served()` and `_ipconfig_set`.

**Depends on.** #423.

**Done when.** A service or `ipconfig set` configured `INFORM`, `BOOTP` or `Failover` behaves as above. Existing CI passes as-is. Wiki limit line `Network-Configuration.md:458-461` comes out.

---

### #480a. Default network services for new interfaces

**Problem.** Interfaces with no network service only work because of ipconfigd's DHCP fallback (`src/IPConfiguration/ipconfigd.c:1012-1015`) [V]. Nothing creates a default set or service, and `SCNetworkServiceEstablishDefaultConfiguration` / `SCNetworkSetEstablishDefault*` are not ported [V].

**Darwin reference.** `configd-596.15`: `Plugins/PreferencesMonitor/prefsmon.c:120-214, 371-466` (first-boot set, `Setup:` flatten, EROFS tolerated); `SCMonitor/monitor.c:55-63, 536-630` (hot-plug); `Plugins/InterfaceNamer/ifnamer.c:240, 1743-1790` (NetworkInterfaces.plist, default service); `SystemConfiguration.fproj/SCNetworkSet.c:1373-1650`, `SCNetworkService.c:944`, `NetworkConfiguration.plist` (`Protocol/Ethernet`) [V].

**Change** (implementation location per §3 Q1, recommended a daemon `org.nextbsd.PreferencesMonitor`).
- Port `SCNetworkServiceEstablishDefaultConfiguration` and `SCNetworkSetEstablishDefaultConfiguration` / `…InterfaceConfiguration`. Default service content: `IPv4 ConfigMethod DHCP`, `IPv6 ConfigMethod Automatic`, `DNS {}`, name from the interface. Set the Interface entity as on Darwin: `Type Ethernet`, `Hardware AirPort` for Wi-Fi.
- First boot with no CurrentSet: create set "Automatic", default service per present Ethernet and Wi-Fi interface, Commit + Apply.
- New interface: add a default service (the "Configure" action; no GUI prompt) if it has none.
- Persist known interfaces in `/Local/Library/Preferences/SystemConfiguration/NetworkInterfaces.plist` so a deleted service stays deleted across reboots.
- One-shot migration when that file is absent: every present Ethernet/Wi-Fi interface without a service gets a default service; existing services and `/System` keys are untouched.
- Flatten the current set's `Network/*` to `Setup:/Network/*`, dropping `__INACTIVE__`. Leave `/System` to hostnamed. Commit failure with `EROFS` still applies.

**Depends on.** #427a, #427b. Maintainer decision §3 Q1.

**Done when.** A fresh system has an "Automatic" set with a DHCP service per wired and Wi-Fi interface. Plugging a new NIC adds a service. Deleting a service stops it coming back after reboot. Existing CI passes as-is.

---

### #480b. ipconfigd: configure services, not links

**Problem.** Without a service ipconfigd still configures an interface, by DHCP (`src/IPConfiguration/ipconfigd.c:1012-1015`) [V]; type checks are only on the link-event path (`sc_link_watch.c:482-484`) [V].

**Darwin reference** (`bootp-268.1`). `IPConfiguration.bproj/ipconfigd.c:3635-3685` (per-type rules), `:4556-4593` (service `Type` filter), `:5198-5236` (per-service reconcile), `:4693-4728` (reads `Setup:`). `xnu-2422.115.4`: `if_vlan.c:1420`, `if_bond.c:2092-2093`, `if_bridge.c:1290-1291` [V].

**Change.**
- ipconfigd reads services from `Setup:/Network/Service/*` and reconciles per service on Apply. Remove the `dhcp_pick_interface` startup bring-up and the no-service DHCP fallback. Bring an interface up (`IFF_UP`) only when a service exists for it (as `inet_attach_interface`, `ifutil.c:125-146`, does) [V].
- Link events stay: they drive a running service's start and stop; `ipconfig set` keeps working.
- Per-type rules at service start. `IFT_ETHER`, plus `IFT_L2VLAN`, `IFT_BRIDGE` and `IFT_IEEE8023ADLAG` (Darwin reports these as `IFT_ETHER` when configured): all methods. Other link types: manual methods only, with DHCP, BOOTP, INFORM and LinkLocal refused. Loopback: Manual only.
- Remove MAC-derived IDs. Keep `<Method>-<if>` for `ipconfig set` services.
- `ipconfig waitall` waits for configured services, as `configure_from_cache` does (`ipconfigd.c:5285-5310`).

**Depends on.** #480a, #427b. Land after #423 and #426, since they rework the same worker.

**Done when.** A new Ethernet interface is configured through its default service and not otherwise. Disabling or removing the service stops configuration. A manual service on a VLAN or bridge is applied. DHCP works on `vlan0`. Existing CI passes as-is. Wiki line "An interface that no service names stays on DHCP" (`Network-Configuration.md:345-347`) comes out.
