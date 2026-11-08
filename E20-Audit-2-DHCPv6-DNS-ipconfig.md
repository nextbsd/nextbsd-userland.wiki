# Audit 02: E20 DHCPv6, DNS and the ipconfig tool

> Audit for the [E20 plan](E20-Networking-Gaps-Plan), 2026-11-08. Read-only research. Proposed-ticket names such as N1 are local to this audit; the plan has the final list and settles where audits differ.

> Audit for epic [E20 Networking gaps](https://github.com/nextbsd/nextbsd/issues/543), 2026-11-08. Read-only research; nothing was edited, commented on or triggered.

Angle: nextbsd-userland #424 (DHCPv6 client), #425 (search domains, IPv6 resolvers, service DNS overriding DHCP), #430 (full DHCP option set, remaining `ipconfig` subcommands, `ipconfig(8)`). Siblings audited separately: #423, #427, #429, #480.

Sources were read at these revisions:

| Source | Revision | How |
|---|---|---|
| Ticket bodies #423, #424, #425, #427, #429, #430, #480 | filed 2026-10-24/28; 0 comments on #424/#425/#430 (`gh api`, 2026-11-08) | `scratchpad/e20/u<number>.md` |
| `nextbsd/nextbsd-userland` | `e9ff541` (main, 2026-11-07) | shallow clone `scratchpad/e20/a2/userland` |
| `apple-oss-distributions/bootp` | `bootp-268` | shallow clone. `bootp-268.1` also cloned; `diff -rq` shows only `Info.plist`, `Embedded-Info.plist` and `bootpd.tproj/*` differ, so every line cited here is the same in both |
| `apple-oss-distributions/configd` | `configd-596.12` | shallow clone. `configd-596.15` also cloned; `diff -rq` of `dnsinfo/` and `Plugins/IPMonitor/` shows only `IPMonitor/Info.plist` differs |
| `apple-oss-distributions/bootp` (comparison only) | `bootp-534.120.2` (latest tag) | shallow clone, to see what the tickets name that is newer than the baseline |
| FreeBSD `include/resolv.h`, `lib/libc/resolv/res_init.c` | `releng/15.1` | `gh api` contents |
| `nextbsd/nextbsd-overlays` tree listing | tree `88c9aba` | `gh api` `git/trees/HEAD?recursive=1` |
| Wiki limits | `Network-Configuration.md` in `scratchpad/wiki/nextbsd` | local clone |

Labels: **[V]** verified in source, with path and line. **[I]** inference or design judgement. **[D]** Darwin behaviour from documentation or general knowledge, not source I read. Apple paths are relative to the named tag; `bootp-268` and `configd-596.12` being "the 10.9 releases" is itself **[D]** (the tag names are what I read; I did not check them against an Apple release manifest).

---

## 0. Findings that change the plan (read first)

1. **[V] #424's central premise is false: `ra_listen` does not parse the RA flags.** `struct ra_info` has no M/O fields (`src/IPConfiguration/ra_listen.h:21-30`). `recv_one` reads only `nd_ra_router_lifetime` from the RA header (`ra_listen.c:343`), and `parse_options` looks only for prefix information options (`ra_listen.c:221-239`). The M/O flag read has to be written; it does not exist to "drive from".

2. **[V] #424 is also blocked on more than the flags: today IPv6 only starts after IPv4 binds, and only with a usable prefix.**
   - `service_run_bound()` runs after a DHCPv4 or Manual bind (`ipconfigd.c:592`, called at `ipconfigd.c:831` and `:881`). `ra_acquire` sits inside it (`ipconfigd.c:687`). A network with no DHCPv4 server never reaches RA at all.
   - `ra_acquire` returns success only for an RA carrying a prefix with L and A set. An RA with `r == 2` (no eligible prefix) keeps waiting until the 15 s timeout (`ra_listen.c:428-430`, `ipconfigd.c:731-733`). So the classic managed network, M=1 with A=0 on every prefix, gets no address, no `::/0` and no router tracking. Apple takes the router from the RA regardless of prefixes (`bootp-268 rtadv.c:214-279`).
   - That makes #423's worker split a hard prerequisite for IPv6-only networks, and `ra_acquire` must accept any valid RA.

3. **[V] Nothing in the tree asks the DHCP server for options 15 or 119, so "keep option 15" alone cannot work.** The parameter request list is exactly `{1, 3, 6, 51, 54}` (`dhcp_discover.c:417-424`). Apple's default list includes `domain_name` (15) and `domain_search` (119) (`bootp-268 dhcp.c:212-218`). RFC 2131 servers return options they were asked for **[I]**. Neither #425 nor #430 mentions this. Without it the wiki limit ("`domain_name` report not found") survives #430's stored packet.

4. **[V] #425 names the wrong consumer, and the real one, dnsinfo, has no owner.** `scutil --dns` calls `dns_configuration_copy()` (`configd-596.12 scutil.tproj/tests.c:649`), an XPC call to a dnsinfo server (`dnsinfo/dnsinfo_copy.c:380-406`). It does not read `State:/Network/Global/DNS`. #425's Change list has no dnsinfo item; #429 says "needs a `dnsinfo` publisher (sibling DNS ticket)". Neither owns it. Porting it is about 3,700 lines of Apple source (`dnsinfo/*`, `libSystemConfiguration/*`, §2.2) plus `dns-configuration.c` (1,993 lines). It needs its own ticket (**N1**, §3).

5. **[V] There is no IPMonitor here, and `Setup:/Network/Service/...` is not published.** ipconfigd is standalone because configd has no plugin loader (`ipconfigd.c:6-8`). The only `Setup:` publisher is hostnamed's `prefs_monitor.c` (hostname keys only; `src/hostnamed/prefs_monitor.c:2-13, 174`). So "merge as IPMonitor does" must be re-hosted in ipconfigd, reading SCPreferences through `ipconfig_prefs.c`, which already keys by BSD name (`ipconfig_prefs.c:259-266`). So **#425 does not need #427's service IDs**: the merge can key by BSD name now and pick up the service ID through `make_key` later.

6. **[V] RDNSS is unowned.** Apple takes IPv6 DNS servers from the RA's RDNSS option as well as DHCPv6 (`bootp-268 RTADVSocket.c:335, 379-390`, `rtadv.c:242-268`). NextBSD parses neither (`ra_listen.c:221`, `apply_lease_v6.c:19` "Deferred... RDNSS"). No ticket mentions it. It belongs with the RA changes in #424.

7. **[V] A DNS-only preference change would restart the DHCP worker if #425 is done the obvious way.** `service_reconfigure()` restarts a worker whenever `memcmp(&w->method, &method, ...)` differs (`ipconfigd.c:1140-1144`), and `table_changed()` compares the whole `ipconfig_method_info` (`ipconfig_prefs.c:338`). DNS already lives in that struct (`ipconfig_method.h:47-48`). Darwin's DNS merge never touches the lease. The DNS fields have to move out of what the method comparison covers.

8. **[V] Several ticket citations do not exist at the baseline.** `getra` and `getdhcpduid` are not at `bootp-268` (`ipconfig.tproj/client.c:989-1025` has 15 commands); they are in the latest tag (`bootp-534.120.2 client.c:1512-1513`). `getsummary`, already ported, is also newer than 10.9. "About 20 missing" is true only against the latest tag: 32 commands there, 26 missing; at `bootp-268`, 15 commands, 10 missing. `scutil.tproj/dns.c` and `nwi.c` (#429) do not exist at `configd-596.12` (the DNS code is `tests.c:644-705`). `ipconfig_renew` (#429) does not exist at `bootp-268`; `--renew` goes through a notify key (`SCNetworkInterface.c:4930-4947`; `bootp-268 ipconfigd.c:5852, 6435`).

9. **[I] No kernel ABI change is needed for any of the three tickets.** DHCPv6 uses a UDP socket, `IPV6_PKTINFO` and `SIOCAIFADDR_IN6` with lifetimes, which NextBSD already uses (`apply_lease_v6.c:249-258`). Apple's kernel-only pieces (`inet6_rtadv_enable`, `SO_TRAFFIC_CLASS`, `IN6_IFF_DADPROGRESS`) get dropped or replaced by what NextBSD's userspace RA already does. See §5.

---

## 1. Verdicts

| Ticket | Verdict | One line |
|---|---|---|
| #424 DHCPv6 | **split** into #424 (RA flags + RDNSS + stateless) and new **N2** (stateful) | ~4,000 lines of Apple source, two features; false premise about RA flags |
| #425 DNS | **needs edits** | Correct goal; PRL gap, no IPMonitor, wrong consumer, DNS-vs-method restart |
| #430 ipconfig | **needs edits** | Subcommand list rests on latest tag; depends on #425 for `domain_name`; move `getv6packet` to #424 |

New tickets proposed: **N1** dnsinfo publisher for `scutil --dns` (under #429), **N2** stateful DHCPv6 (split from #424).

Dependencies (detail in §3): #423 → #424 → N2; #425 → #424 (DNS merge path); #425 → N1; #425 → #430 for `domain_name` to appear. #425 needs neither #423 nor #427.

---

## 2. Per ticket

### 2.1 #424 DHCPv6 client

**Claim check.**

| Claim | Status |
|---|---|
| No DHCPv6 client exists | **[V]** True. `SRCS` has none (`src/IPConfiguration/Makefile:17-23`); no DHCPv6 file in the directory. Nothing landed. |
| M/O flags get no stateful address and no IPv6 DNS | **[V]** True, and understated: no IPv6 resolver of any kind reaches anything today (`apply_lease.c:266-272` writes `AF_INET` only; `sc_publish.c:350-392` publishes only the v4 lease's list). |
| "ra_listen already parses" the RA flags | **[V] False.** `ra_listen.h:21-30`, `ra_listen.c:221-239, 343`. |
| Publish to service IPv6 and DNS state | **[V]** Reachable but `sc_publish_ipv6` publishes a single address (`sc_publish.c:468-558`); Apple publishes a list of autoconf + DHCP addresses (`bootp-268 rtadv.c:373-402`, `ipconfigd.c:2289-2290`). DNS needs #425's merge. |
| Darwin ref `DHCPv6Client.c`, `DHCPv6Socket.c`, `rtadv.c` | **[V]** All at `bootp-268`: `DHCPv6Client.c` 2,151 lines, `DHCPv6Socket.c` 602. RA parse is `RTADVSocket.c:434-437`, not `rtadv.c`. Also needed: `bootplib/DHCPv6.c` (177), `DHCPv6Options.c` (840), `DHCPDUID.c` (143), `DHCPDUIDIAID.c` (349). |
| Optional `getv6packet` | **[V]** At the tag (`client.c:998`, `ipconfigd.c:3540-3575`). Overlaps #430's list; give it one owner (§2.3). |

**Darwin behaviour [V]** (`bootp-268`; `IPConfiguration.bproj/` unless noted):
- Client start: `rtadv.c:269-278`. On an RA: M → `DHCPv6ClientStart(allocate=TRUE)`; O only → stateless; neither → `DHCPv6ClientStop(FALSE)`. Stateful default on (`ipconfigd.c:448-452`). M/O is read from the **first RA only per service start**: the data event cancels pending events, which disables RA receive (`rtadv.c:255` → `:115-117`); it re-arms on link change and renew (`rtadv.c:533-566`).
- SLAAC and DHCPv6 are independent. RA-derived addresses publish with or without a DHCPv6 reply; the DHCP address is added to the same list (`rtadv.c:373-402`).
- Retransmit: Information-Request and Solicit have no retry limit; they back off to 120 s (`bootplib/DHCPv6.h:79-81, 93-95`) and stop only on a reply or link-down (`DHCPv6Client.c:937-951`, `:1690-1713`). No server: DHCPv6 keeps quietly trying. Request has a 10-try limit (`DHCPv6.h:84`, `DHCPv6Client.c:1582`). Renew 10 s/600 s, Rebind 10 s/600 s (`DHCPv6.h:89-92`, `DHCPv6Client.c:1116-1140`).
- Requested options: `DNS_SERVERS`, `DOMAIN_LIST` (`DHCPv6Client.c:166-169`).
- Stateful: T1/T2 sanity check `get_ia_na_addr` (`:332-335`), link-up uses Confirm if the lease is valid (`:1838-1842`, `:1272-1276`), Release on shutdown (`:1878-1880`). Reconfigure and rapid-commit: only listed in the option-OK switch (`:221, 233-234`), no behaviour.
- Lease and packet are in memory only; only DUID/IAID persist (no file write in `DHCPv6Client.c`).
- DUID: `DHCPDUIDGet()` loads `/var/db/dhcpclient/DUID_IA.plist` (`DHCPDUIDIAID.c:50, 217`; dir at `ipconfigd_globals.h:43`), else builds one. Default LLT (`ipconfigd.c:453`), from `en0`, else the lowest-named `IFT_ETHER`/`IFT_IEEE1394` (`DHCPDUIDIAID.c:223-251`), else any interface with a link address (LLT only, `:252-259`). Discarded if the stored `HostUUID` differs (`:148-159`). Written mode 0644 (`:101`).
- IAID: position of the interface name in the persisted `IAIDList` (`DHCPDUIDIAID.c:276-306`).

**Defaults an agent would otherwise guess** (recommended, following Darwin):

| Question | Answer |
|---|---|
| DUID source | Apple's order with NextBSD names: lowest-named `IFT_ETHER`, else any link address. There is no `en0` to prefer. wlanN reports `IFT_ETHER` here (`bound_state.h:52-58`); `em0` sorts first on a laptop and it doesn't matter once stored. **[V+I]** |
| DUID type | LLT, as `G_dhcp_duid_type` default. No `DHCPDUIDType` preference. **[V+I]** |
| DUID persistence | `/var/db/dhcpclient/DUID_IA.plist`, plist keys `DUID`, `IAIDList`, `HostUUID`, 0644. `mkdir` the directory on first write. **[V]** |
| HostUUID | From `kern.hostuuid`: NextBSD has no `gethostuuid()`, and `IOPMEnergyPrefs.c:47` already uses the sysctl. **[V]** |
| IAID | Persisted list index, one list for the machine. **[V]** |
| Threads | Keep one blocking client thread per IPv6 service, with a shared socket and one reader demuxing by `ipi6_ifindex`, as `DHCPv6Socket.c:89-91, 116, 220-241` do with one socket. The port's design is per-interface pthreads (`ipconfigd.c:153-175`), not CFRunLoop timers. **[I]** |
| What to vendor | `bootplib/DHCPv6.[ch]`, `DHCPv6Options.[ch]`, `DHCPDUID.[ch]`, `DHCPDUIDIAID.c` close to as-is; re-write the state machine in the local thread style, keeping Apple's state names and constants. **[I]** |
| No server answers | Retry to `MAX_RT` forever while link is up; never blocks `ipconfig waitall`. `Plugin:IPConfiguration` is already set on IPv4 readiness (`ipconfigd.c:671`). **[V+I]** |
| M/O changes after first RA | Sample at service start, as Apple. A later change waits for the next link or renew event. **[V]** |
| Stateful preference knobs | `DHCPv6Enabled`, `DHCPv6StatefulEnabled`, `DHCPv6RequestedOptions` (`ipconfigd.c:7011-7021`): constants only, not ported. **[I]** |
| Prefix length for an IA_NA address | Apple asks the kernel prefix list, falling back to /128 (`DHCPv6Client.c:178-189`). NextBSD learns prefixes in userspace: use an on-link (L) prefix from the RA that contains the address, else /128. **[I]** |
| Lease persistence across reboot | None, as Apple. Use Confirm only when a lease is still in memory after a link bounce. **[V]** |
| DHCPv6 DAD | Reuse `sc_v6_dad_wait` and `on_v6_duplicated` (`ipconfigd.c:703-704, 1500-1534`), extended from one address to a list, Decline on duplicate. **[I]** |
| Stateful address vs SLAAC | Independent; publish both in `Addresses`. M=1 does not stop SLAAC on A=1 prefixes. **[V]** (`rtadv.c:373-383`) |

**Split.** ~4,000 lines of source, two independently useful results. Stateless (Information-Request plus RDNSS) delivers IPv6 DNS, the common case and the simplest; stateful adds a full lease state machine. Proposed bodies below.

**Proposed replacement body: #424 (stateless)**

> **ipconfigd: read RA M/O flags and RDNSS; DHCPv6 stateless (Information-Request)**
>
> **Problem.** IPv6 resolvers never reach the system. There is no DHCPv6 client, and `ra_listen` reads neither the M/O flags nor RDNSS. An RA with no eligible prefix also times out, losing the router.
>
> **Darwin reference:** `bootp-268`: `RTADVSocket.c` (M/O and RDNSS parse), `rtadv.c:214-278` (start rules), `DHCPv6Client.c` Inform state, `DHCPv6Socket.c`, `bootplib/DHCPv6*.c`, `DHCPDUIDIAID.c`.
>
> **Change.**
> - Parse M, O and RDNSS (and a list of on-link prefixes) into `struct ra_info`. `ra_acquire` returns for any valid RA, with or without a prefix; router handling no longer depends on one.
> - Sample M/O from the first RA of a service start, as Apple does. Restart on link change. Other flag changes wait for that.
> - Add the DHCPv6 socket (one per system, demuxed by `ipi6_ifindex`), DUID and IAID per the defaults in E20 Audit 2 (`/var/db/dhcpclient/DUID_IA.plist`, LLT, `kern.hostuuid`).
> - On O=1 with M=0, send Information-Request with `DNS_SERVERS` and `DOMAIN_LIST`; retry with Apple's constants until reply or link-down; save the last reply.
> - Feed RDNSS and DHCPv6 DNS into the service's DNS through #425's merge path, IPv4 first then IPv6, de-duplicated.
> - `ipconfig getv6packet`, routine 20012, from the saved reply.
>
> **Depends on:** #423 (IPv4/IPv6 workers split, RA independent of DHCPv4), #425 (DNS merge).
>
> **Done when.** On a network with O=1, IPv6 resolvers from DHCPv6 reach `State:/Network/Service/<id>/DNS` and `/etc/resolv.conf` on the primary service, as do RDNSS resolvers on an RDNSS-only network; a network with no DHCPv6 server behaves as it does today. Existing CI passes as-is. Wiki Network-Configuration line "DHCPv6 is not supported" (`:392` and `:467`) changes when this and the stateful ticket are both closed.

**Proposed new ticket N2 (stateful)**

> **ipconfigd: stateful DHCPv6 (IA_NA) on M=1**
>
> **Problem.** A network whose RA sets M hands addresses only by DHCPv6, and NextBSD gets none.
>
> **Darwin reference:** `bootp-268` `DHCPv6Client.c` (Solicit, Request, Bound, Renew, Rebind, Confirm, Release, Decline).
>
> **Change.**
> - On M=1 run the Solicit → Request → Bound state machine in the local thread style, using Apple's constants. Keep the lease in memory only.
> - Install the address with its valid and preferred lifetimes via `SIOCAIFADDR_IN6`; hold publish for DAD; Decline on duplicate. Prefix from an on-link RA prefix, else /128.
> - Publish SLAAC and DHCPv6 addresses together in `State:/Network/Service/<id>/IPv6` and `State:/Network/Service/<id>/DHCPv6`.
> - Confirm after a link bounce with a valid in-memory lease; Release on service stop with a valid lease; no Rapid Commit or Reconfigure, as Apple.
>
> **Depends on:** #424.
>
> **Done when.** A network with M=1 gives an interface a DHCPv6 address (alongside any SLAAC one), renewed before T1 and removed on link-down or lease end. A network with no DHCPv6 server behaves as it does today. Existing CI passes as-is. Wiki limit lines `:392` and `:467` come out.

---

### 2.2 #425 DNS

**Claim check.**

| Claim | Status |
|---|---|
| Search domains never written | **[V]** True. `resolv_conf_sync` writes only `nameserver` lines (`apply_lease.c:266-272`); only `ServerAddresses` is read (`ipconfig_prefs.c:188-202`); option 15/119 aren't parsed (`dhcp_discover.c:542-595`, `dhcp_packet.h:34-46`). |
| IPv6 in `ServerAddresses` skipped | **[V]** True (`ipconfig_prefs.c:195-199`, comment `:196`). |
| A DHCP service's DNS entity is ignored | **[V]** True at use, not parse: `ipconfig_method_info_from_dict` fills `dns` for every method (`ipconfig_prefs.c:188-202`), but `dhcp_run_on_interface` never reads it (only `manual_run_on_interface` does, `ipconfigd.c:863-865`). Wiki says the same (`Network-Configuration.md:242-244, 462-464`). |
| "Keep option 15 (and 119...)" | **Incomplete.** The PRL does not ask for them. See §0.3. |
| "Merge ... as IPMonitor does" | **[V] Needs re-hosting.** No IPMonitor, no `Setup:/Network/Service`. §0.5. |
| `resolv_conf_sync` from the primary service | **[V]** Already so (`apply_lease.c:240-243`). |
| `State:/Network/Global/DNS` read by `scutil --dns` | **[V] Wrong.** `scutil --dns` reads dnsinfo. §0.4. |
| Darwin ref `ip_plugin.c`, `dnsinfo` | **[V]** Present at `configd-596.12`. The merge is `get_dns_changes` (`ip_plugin.c:2296-2476`). |

Also **[V]**: `SCSchemaDefinitions.h` has `kSCEntNetDNS` (`:75`) but not `kSCPropNetDNSSearchDomains` or `kSCPropNetDNSDomainName`; add them or spell them as `ipconfig_prefs.c:32-33` does.

**Darwin behaviour [V]** (`configd-596.12 Plugins/IPMonitor/ip_plugin.c`, `bootp-268 IPConfiguration.bproj/sysconfig.c`):
- `ServerAddresses`: Setup replaces State entirely when Setup has a usable list (`:2243-2254`, with `S_append_state` defaulting FALSE, `:351, :6430-6433`). IPv4 servers need active IPv4, IPv6 servers need active IPv6, except loopback (`:2167-2196`). Link-local v6 from Setup gets `%ifname` (`:2198-2206`); State-derived addresses don't.
- `SearchDomains`, `SortList`: Setup replaces State (`:2313-2314`, `:1948-1949`). `DomainName`, `SearchOrder`, `Options`, `ServerPort`, `ServerTimeout`: Setup if set, else State (`:2319-2327`, `:1984-1991`). Domain is not appended to the search list unless `S_append_state` (`:2450`).
- ipconfigd's service DNS merges DHCPv4 then DHCPv6/RDNSS, de-duplicated (`sysconfig.c:625-695`). DNS is omitted when there is no server, even if a domain is present (`:463-509`).
- Option 15: if option 119 is also present only the first token is used; otherwise one token is `DomainName`, several are `SearchDomains` (`sysconfig.c:365-420`).
- Global DNS: a dictionary published from the primary's merged DNS, minus `InterfaceName`, `SupplementalMatchDomains/Orders` and `ScopedQuery` (`:4074-4079`); key removed when no primary DNS (`:4060-4064`). Primary DNS is the primary IPv4 or IPv6 service by rank, IPv4 winning ties (`:5976-5986`).
- `resolv.conf`: written to `/var/run/resolv.conf` by `set_dns()`: `search` line if SearchDomains, else `domain` if DomainName, then `nameserver`s, then `sortlist` (`:3588-3657`). Unlinked when there is no DNS (`:3582-3585, 4060-4063`). `/etc/resolv.conf` is a symlink to it **[D]**.

**What #429 needs (exact shape).**
- `State:/Network/Global/DNS` **[V]**: dict with `ServerAddresses` (array of strings), optional `SearchDomains` (array), `DomainName`, `SortList`, `Options`, `ServerPort`, `ServerTimeout`, `SearchOrder`, `ServiceIdentifier`; no `InterfaceName`, `SupplementalMatch*` or scoped-query key; absent when the primary has no DNS. Nothing currently reads it; it is still right to publish.
- dnsinfo **[V]**: a `dns_config_t` blob (`dnsinfo/dnsinfo.h`, `DNSINFO_VERSION 20130402`: `resolver[]`, `scoped_resolver[]`, `generation`, `service_specific_resolver[]`, each `dns_resolver_t` carrying domain, nameservers, port, search, sortaddrs, options, timeout, search_order, if_index, flags, reach_flags, service_identifier). Served over XPC (`DNSINFO_SERVICE_NAME`, `dnsinfo_server.c:353-355`; client `dnsinfo_copy.c:380-406`), `generation` updated and `dns_configuration_notify_key` posted on change (`dnsinfo_server.c:441-445`), built by `dns_configuration_set` (`dns-configuration.c:1599` onward) from the service dict and order. A `service_order`-ordered default resolver plus a scoped resolver per interface is the minimum `scutil --dns` shape. Ownership: new ticket **N1**, §3. NextBSD's `scutil` is vendored from `configd-1405.120.5` (`src/scutil/Makefile:3`), so N1 should match the reader's tag; I did not read that tag's dnsinfo headers.

**Defaults an agent would otherwise guess.**

| Question | Answer |
|---|---|
| Where the merge lives | In ipconfigd (no IPMonitor): recompute a per-service merged DNS on bind, teardown, `prefs_changed` and #424 events, write `State:/Network/Service/<id>/DNS`, then `resolv_conf_sync`. **[I]** |
| Merge rules | Exactly Apple's, §above, no append. **[V]** |
| Per-service DNS | Merge DHCPv4 first, then DHCPv6/RDNSS; dedupe. **[V]** |
| Multiple services | `/etc/resolv.conf` and `Global/DNS` follow the **primary only** (as `update_dns` does). Other services' DNS go only into dnsinfo scoped resolvers (N1). Primary stays `iface_rank` until a real `ServiceOrder` lands (`bound_state.h:14-23`). **[V+I]** |
| Which file | Keep `/etc/resolv.conf`. It is what FreeBSD libc and mDNSPosix read (`mDNSPosix.h:117`, `res_init.c`). Darwin's symlink is unnecessary. **[V+I]** |
| Header comment | Replace "Mac OS X Notice" with a NextBSD line ("automatically generated"). **[I]** |
| resolv.conf vs dnsinfo | `resolv.conf` is the source of truth for libc consumers here; dnsinfo only backs `scutil --dns`. Keep writing both. Do not limit the file to `MAXNS`: libc honours the first 3 (`resolv.h:129`), `search` honours 6 (`:131`). **[V+I]** |
| Link-local v6 resolvers | Write `%ifname` in `/etc/resolv.conf` even for State-derived addresses, because libc parses nameservers through `getaddrinfo(AI_NUMERICHOST)` (`res_init.c:370-372`) and an unscoped link-local is unusable there. A deliberate divergence from `ip_plugin.c:2198-2206`, which leaves State-derived ones to dnsinfo's `if_index`. **[V+I]** |
| Long lists | mDNSResponder's parser reads only IPv4 `nameserver` lines (`mDNSPosix.c:1011-1013`); IPv6 lines are safely ignored. **[V]** |
| No DNS at all | Darwin removes the key and the file (`ip_plugin.c:3582-3585, 4060-4064`). NextBSD keeps a stale file on purpose (`apply_lease.c:224-226`). The stated reason, a static file shipped in the image, does not apply at this revision: no path containing `resolv` in the `nextbsd-overlays` tree. Recommended: remove the file and key, as Darwin. **[I]** |
| PRL | Extend to Apple's list where meaningful: add 15 and 119 to the existing `{1,3,6,51,54}`. 95, 252 and NetBIOS only when something consumes them. **[I]** |
| Lease fields | Add a fixed-size `domain_name` and search list to `struct dhcp_lease`; include them in `ipv4_publish_equal` (`lease_loop.c:95-110`), or a renewal that changes them never republishes. **[V+I]** |
| `ipconfig set` overrides | No Setup DNS while a `set` method is active: `method_lookup` returns the `set` entry without DNS (`ipconfigd.c:1001-1009`), matching Darwin's serviceless `ipconfig set`. **[I]** |
| DNS-only prefs edits | Must not restart the worker. Split DNS fields out of `ipconfig_method_info` or out of the `memcmp` comparisons (`ipconfig_prefs.c:338`, `ipconfigd.c:1140-1144`). **[V]** |
| `ipconfig set` / lease restart safety | `memset` already zeroes `ipconfig_method_info` before filling (`ipconfig_prefs.c:146`); keep DNS storage fixed-size, no pointers, so `memcmp` stays valid. **[V]** |

**Proposed replacement body: #425**

> **ipconfigd: DNS: search domains, IPv6 resolvers, and service DNS overriding DHCP**
>
> **Problem.** DNS configuration is only partly applied. Search domains are never written (no option 15/119, and the DHCP request doesn't ask for them). IPv6 resolvers in `DNS.ServerAddresses` are skipped. A DHCP service's `DNS` entity is parsed but ignored at use. There is no `State:/Network/Global/DNS`.
>
> **Darwin reference:** `configd-596.12` `Plugins/IPMonitor/ip_plugin.c` (`get_dns_changes`, `update_dns`, `set_dns`); `bootp-268` `dhcp.c:212-218`, `sysconfig.c:360-420, 427-514, 625-695`.
>
> **Change.**
> - Add 15 and 119 to the DHCP parameter request list. Parse them into the lease; include them in `ipv4_publish_equal`.
> - Keep a per-service merged DNS in ipconfigd with Apple's rules: Setup replaces State when Setup has a usable list; `SearchDomains` and `SortList` replace; `DomainName` picks; IPv4 servers need active IPv4, IPv6 servers need active IPv6. Service DNS merges DHCPv4, then IPv6 sources, de-duplicated.
> - Read Setup from the existing SCPreferences table, not `Setup:` keys. A DNS-only change re-merges and rewrites DNS; it does not restart the worker.
> - Publish `State:/Network/Service/<id>/DNS` for every method. Publish `State:/Network/Global/DNS` from the primary in Apple's shape, removed when the primary has no DNS.
> - `resolv_conf_sync` writes `search`, or else `domain`, then every `nameserver` (IPv4 and IPv6; link-local with `%ifname`), then `sortlist`, in Apple's order, from the primary only. When the primary has no DNS, remove the file.
> - Keep `network_change` on rewrite.
>
> **Depends on:** nothing hard. After #427, the service ID in the key comes from `make_key` as for every other key.
>
> **Done when.** Search domains from DHCP and from the service appear in `/etc/resolv.conf`. Setup `ServerAddresses` override DHCP's on a DHCP service, IPv6 servers included, without losing the lease. `State:/Network/Global/DNS` matches the primary's merged DNS and disappears with it. Existing CI passes as-is. Wiki `Network-Configuration.md` `:242-244`, `:343-344`, `:462-464` updated or removed.

---

### 2.3 #430 ipconfig

**Claim check.**

| Claim | Status |
|---|---|
| `getoption` only answers the parsed lease; `domain_name` and T1/T2 report not found | **[V]** True (`ipconfigd_mig.c:126-163`, default returns 0 → `not_found`, `:204-205`). |
| About 20 subcommands missing, including `getpacket`, `getv6packet`, `getra`, `getdhcpduid` | **[V] Only true against the latest tag.** §0.8. NextBSD has 6 (`ipconfig.c:771-779`). |
| `IPConfiguration/Makefile` builds with `MAN=` empty | **[V]** True (`Makefile:13-16`), plus `NO_MAN=yes` at `:50`. The `ipconfig` CLI itself is hand-linked in `build-userland.sh:885-900`, separate from `PROG=ipconfigd`. |
| Apple keeps the whole last packet per service | **[V]** Yes (`bootp-268 ipconfigd.c:3415-3428, 3522-3530`). |
| `ipconfig.defs` `skip;` slots | **[V]** Present; 20003 and 20012 line up (`ipconfig.defs:94, 117`). `bootp-268` `ipconfig_get_summary` (20017) does not exist at that tag, so that slot comes from newer `ipconfig.defs` (`bootp-534.120.2 bootplib/ipconfig.defs`). |
| Vendor `ipconfig.8` | **[V]** Exists at `bootp-268` (`ipconfig.tproj/ipconfig.8`, 237 lines). |
| Stale `ipconfig.c` header, MANUAL needs #58 | **[V]** True (`ipconfig.c:20-24`). |

Also **[V]**:
- The CLI's option table has 10 names (`ipconfig.c:255-271`); Apple uses `dhcptag_with_name`/`dhcptag_to_str` over its full table (`bootp-268 client.c:332, 346`; `bootplib/dhcp_options.c`, 1,572 lines).
- `S_get_option` already matches Apple's first-value-only output (`ipconfig.8:114-115`), which should stay.
- Manual services currently answer `getoption` from a synthesised lease (`ipconfigd_mig.c:187-192`); Apple answers only DHCP/BOOTP/INFORM (`ipconfigd.c:3405-3407`), so a packet-backed `getoption` makes Manual return not found, as Apple's. CI does not pin `getoption`; only `ifcount` and `getifaddr` are asserted (`overlay/usr/tests/freebsd-launchd-mach/run.sh:2751-2763`).
- `/DHCP` uses a CFString `Option_12` for hostnamed (`sc_publish.c:440-446`), where Apple uses CFData `Option_N` (`bootp-268 sysconfig.c:248-249`). Leave that entity alone here.

**Disposition of every Apple subcommand.** `268` = at `bootp-268`.

| Command | 268? | NextBSD now | Verdict |
|---|---|---|---|
| `waitall`, `getifaddr`, `ifcount`, `getoption`, `set` | yes | ported | keep |
| `getsummary` | no (latest only) | ported | keep; already shipped |
| `getpacket` | yes | missing | **port** (needs the stored ACK) |
| `getv6packet` | yes | missing | **port with #424** (owner there) |
| `getdhcpduid` | no | missing | **port with #424** if the DUID is there. Small, and useful for registering a client with a DHCPv6 server. **[I]** Recommended; decision Q2. |
| `setverbose` | yes | missing | drop for now. Apple's persists a control pref and logs to `/Library/Logs/CrashReporter` (`ipconfig.8:178-191`); NextBSD ipconfigd logs flat to `/var/log/ipconfigd.stderr`. No meaning without a verbose tier. **[I]** |
| `addService`, `setService`, `findService`, `removeServiceWithId`, `removeService` | yes | missing | **defer to #480.** Today there is one service per interface by design (`ipconfigd.c:176-213`). **[I]** |
| `netbootoption`, `netbootpacket` | yes | missing | **drop.** No BSDP client or NetBoot. **[I]** |
| `getra` | no | missing | drop; ask if wanted later. **[I]** |
| `getiflist` | no | missing | not part of baseline. **[I]** |
| `refreshService`, `isServiceValid`, `setclat46enable`, `setipv6linklocalmodifierexpires`, `setsomething`, `setawdinterfaces`, `getawdinterfaces`, `setdhcpduidtype`, `getdhcpduidtype`, `getdhcpiaid`, `forgetNetwork`, `setHideWiFiInfo`, `ipv4RouterInfo` | no | missing | **drop.** Newer than the baseline; AWD telemetry, CLAT46 and Wi-Fi privacy have no meaning here. `--renew` does not need `refreshService` at the baseline (§0.8). **[V+I]** |

**`ipconfig.8`: what survives.** Vendor `bootp-268 ipconfig.tproj/ipconfig.8`, about 60% of it. **[V for line numbers, I for judgement]**
- Keep: NAME; DESCRIPTION's opening (`:63-70`, the test-and-debug warning stays true); `getifaddr`, `ifcount`, `getoption`, `getpacket`, `set` text, `waitall` (`:92-97`, add the timeout from NextBSD's behaviour); the `getpacket` example (`:197-222`, `en0` → `em0`).
- Edit: `.Os` to NextBSD; drop "IPConfiguration agent is a program bundle that is loaded and executed by configd" (`:74-77`, here it's a daemon) and FireWire (`:74`).
- Drop until the feature exists: `setverbose` (`:178-193`, `:29-30`), `BOOTP`/`INFORM` (#426), `6TO4` (`:60-62, :167-169`), `V6` methods (`:46-58`, #423). `scselect(8)`, `bootpd(8)` from SEE ALSO: not ported. `.Sh HISTORY` keeps no value.
- Add: `getsummary` from the latest tag (`bootp-534.120.2 ipconfig.8:155`). `getv6packet` is added by #424 when it lands.
- Install: `MAN=ipconfig.8` and remove `NO_MAN=yes` (pattern: `src/configd/Makefile:20-22`).

**Proposed replacement body: #430**

> **ipconfig: whole-packet getoption/getpacket, trimmed subcommand set, and an ipconfig(8) man page**
>
> **Problem.** `getoption` only answers what the parsed lease keeps. `getpacket` is not ported. `ipconfig(8)` is not installed. The header comment is stale.
>
> **Darwin reference:** `bootp-268`: `ipconfig.tproj/client.c`, `ipconfig.8`, `bootplib/ipconfig.defs`, `bootplib/dhcp_options.c`, `IPConfiguration.bproj/ipconfigd.c:3399-3575`.
>
> **Change.**
> - Keep the last accepted DHCP packet per service, raw, outside `struct dhcp_lease`. Answer `getoption` from it (RFC 2132 wire form, including overloaded options) and from nothing else, so a Manual service reports not found, as Apple's does.
> - Add `getpacket` (routine 20003): prints the saved packet with Apple's `dhcp_packet_print`. Bring over the `dhcp_options.c` tag table so option names and printing match Apple's.
> - Do **not** add `setverbose`, the `addService` family (#480 if ever), `netbootoption`/`netbootpacket`, or anything newer than the baseline. `getv6packet` and `getdhcpduid` belong to #424.
> - Vendor `ipconfig.8` trimmed per E20 Audit 2 and install it (`MAN=ipconfig.8`, drop `NO_MAN`). Fix `ipconfig.c:20-24`.
>
> **Depends on:** #425 for `domain_name` to be requested from servers. Otherwise independent.
>
> **Done when.** `ipconfig getoption <if> domain_name` prints the domain on a network whose server sends it, and `ipconfig getpacket <if>` prints the packet. `man ipconfig` works and describes only commands that exist. Existing CI passes as-is. Wiki `Network-Configuration.md` `:75-78` and the `ipconfig` limit at `:475-477` are updated.

---

## 3. Dependencies and new tickets

| From | To | Why | Strength |
|---|---|---|---|
| #424 | #423 | RA must run without DHCPv4; workers must split (§0.2) | hard for IPv6-only; soft for dual-stack |
| #424 | #425 | DNS from DHCPv6/RDNSS needs the merge | hard, unless #424 temporarily writes directly |
| N2 | #424 | Shares socket, DUID, RA flags | hard |
| #430 | #425 | PRL for option 15/119 | soft (the code doesn't need it; the result does) |
| #430 `getv6packet` | #424 | overlap resolved by moving it to #424 | moved |
| #425 | #427 | **Not needed.** Merge keys by BSD name; `make_key` picks up the service ID later | none |
| N1 | #425 | Publisher needs the merged DNS | hard |
| #429 `--dns` | N1 | Reads dnsinfo | hard |
| #429 `--renew` | none in this angle | Needs the `RefreshConfiguration` notify key; `ipconfig_renew` does not exist at the tag | correction for #429 |

**N1 (new): dnsinfo publisher and reader for `scutil --dns`.** Port `dnsinfo/` plus the `libSC_info` XPC client and server, with a reduced `dns-configuration.c`. Depends on #425. Ship a default resolver from the primary's merged DNS and scoped resolvers per interface. Lives under #429 in spirit but is too large to sit inside it.

Suggested order: #425 → (#423 elsewhere) → #424 → N2; #430 any time after #425; N1 before #429's `--dns`.

---

## 4. Decisions that need the maintainer

- **Q1. dnsinfo (N1).** Own a dnsinfo publisher and `dns_configuration_copy` for `scutil --dns`, roughly 3,700 lines of Apple source plus a reduced `dns-configuration.c`, or drop `--dns` from #429? Recommended: N1, because Darwin's path is the project rule, but it is the largest single item in this angle and nothing but `scutil --dns` needs it today.
- **Q2. Post-10.9 subcommands.** `getsummary` is already ported from a newer tag. `getdhcpduid` and `getra` are not at the 10.9 baseline. Recommended: port `getdhcpduid` with #424 (useful and tiny), leave `getra`. Stated so an agent need not stop if you say nothing.

Everything else in §2 has a Darwin-sourced default.

---

## 5. Kernel ABI

No kernel changes needed. **[I]** Checked: `IPV6_PKTINFO` and UDP/546 are standard; `SIOCAIFADDR_IN6` with lifetimes is already used (`apply_lease_v6.c:249-258`). Apple-only pieces and their replacements:
- `inet6_rtadv_enable` (kernel autoconf toggle) → already replaced by NextBSD's userspace RA.
- `inet6_get_prefix_length` (kernel prefix list) → use the RA's on-link prefixes.
- `SO_TRAFFIC_CLASS` (`DHCPv6Socket.c:139`) → drop.
- `IN6_IFF_DADPROGRESS` (`rtadv.c:335-342`) → absent on FreeBSD, handled by Apple's `#ifdef`.

Limits to be aware of **[V]**: FreeBSD libc honours 3 nameservers (`resolv.h:129`). Scoped link-local resolvers work through `getaddrinfo` numeric parsing (`res_init.c:370-372`), though I did not exercise it. CI runs under QEMU user-mode networking (`tests/boot-test.sh:69-70, 85`) and no CI step sets up a DHCPv6 server (0 references in `overlay/usr/tests/freebsd-launchd-mach/run.sh`), so DHCPv6 and RA behaviour past RDNSS stays unexercised in CI **[I]**. Under the standing rules that is acceptable; the Done-when lines describe behaviour only.
