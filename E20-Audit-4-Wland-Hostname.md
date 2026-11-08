# Audit 04: E20 Wi-Fi daemon and live hostname (#431, #432, #433)

> Audit for the [E20 plan](E20-Networking-Gaps-Plan), 2026-11-08. Read-only research. Proposed-ticket names such as N1 are local to this audit; the plan has the final list and settles where audits differ.

> Audit for the E20 Networking gaps epic (nextbsd/nextbsd#543), 2026-11-08. Read-only: nothing was edited, commented on, triggered or SSHed into. No build or run of downloaded source.

Tickets: nextbsd-userland #431 (WPA-Enterprise), #432 (scan completion instead of a fixed sleep), #433 (`scutil --set ComputerName` needs a reboot). Sibling #427 (`SCPreferencesApplyChanges`) was read for its interaction with #433 only.

Sources were read at these revisions:

| Source | Revision | How |
|---|---|---|
| `nextbsd/nextbsd-userland` | `e9ff541` (2026-11-07) | shallow clone |
| `nextbsd/nextbsd-freebsd-compat` | main, 2026-11-08 | shallow clone (`WORLD_FLAGS`, `scripts/`) |
| FreeBSD `releng/15.1` (`usr.sbin/wpa/*`, `share/mk/src.opts.mk`, `contrib/wpa` files) | `releng/15.1` from `nextbsd/freebsd-src` | sparse clone, `gh api` raw |
| Boot test log, amd64 `ci-image-boot` | run 42403942469 job 128501619998, 2026-11-07 | `gh run view --log` (saved at `scratchpad/e20/a4/ci/boot-amd64-128501619998.log`) |
| `apple-oss-distributions/configd` | tag `configd-596.15` | shallow clone |
| `apple-oss-distributions/mDNSResponder` | tag `mDNSResponder-522.92.1` | shallow clone |
| `apple-oss-distributions/eap8021x` | tag `eap8021x-180` | shallow clone |
| Ticket bodies, wiki pages | filed 2026-10-24; wiki clone as given | saved copies |

**[I]** The three Apple tags are the last of their series before the OS X 10.10 numbers (configd 699, mDNSResponder 561/576, eap8021x 198). That matches NextBSD's launchd-842 baseline (10.9), but Apple does not publish the mapping in the repos I read.

Labels: **[V]** verified in source, with path:line. **[I]** inference or design judgement. **[D]** Darwin behaviour from documentation or general knowledge, not source I read.

---

## 0. Findings that change the plan (read first)

1. **[V] #433's steps 1 to 3 are not broken in the code CI runs, and CI shows the whole chain completing live.** On the 2026-11-07 boot test, ROUND 2 commits a ComputerName with the `hostnameprefset` fixture and, in the same second, hostnamed logs `prefs_monitor: re-publishing 'hostnamed-iter2-fixture'` and `setting hostname to "hostnamed-iter2-fixture"` (log lines 5145, 5203, 5209; timestamps 19:09:58), and `HOSTNAMED-PREFS-OK` follows. That marker is a hard gate (`tests/boot-test.sh:1534-1545`), and `hostnametest` requires the kernel hostname and both `Setup:` keys to carry the value (`src/hostnamed/hostnametest.c:165-210`). ROUND 5 shows mDNSResponder adopting a new name live (log line 5613: `hostname change -> hostlabel=… calling mDNS_SetFQDN`). `scutil --set` goes through the same API as the fixture: `SCPreferencesCreate(NULL, name, NULL)` and `SCPreferencesCommitChanges` (`src/scutil/prefs.c:72,90` vs `src/hostnamed/hostnameprefset.c:67,105`), and the commit notification is the same (`SCPreferences.c:670-673,1347-1369`). **So "one of those steps isn't happening on a live system" is not something source review can confirm for the kernel hostname or the `.local` name.** No commit has touched `src/hostnamed`, `SCNotify.c` or `SCPreferences.c`'s notification path since the ticket was filed (`gh api commits?path=…&since=2026-10-20`: hostnamed's last change is 2026-10-23, `SCPreferences.c`'s only later change is pmconfigd's 2026-11-03, which adds a `.xml`-to-`.plist` path mapping). See §3 for what remains and decision **D1**.

2. **[V] One #433 defect is real and verifiable from source: renamed Bonjour *service* names don't follow.** mDNSResponder's live path sets `m->hostlabel`/`m->nicelabel` and calls `mDNS_SetFQDN` (`src/mDNSResponder/mDNSPosix/mDNSConfigStore.c:355-380`). It never calls `mDNS_ConfigChanged`, the only caller on the Posix path being SIGHUP's `Reconfigure` (`mDNSPosix/PosixDaemon.c:121`). `mDNS_ConfigChanged` is what reaches `udsserver_handle_configchange`, which renames auto-named services (`mDNSShared/uds_daemon.c:3208-3230`, via `PosixDaemon.c:92-94`). Darwin's path does call it: `mDNSMacOSXNetworkChanged` → `mDNS_ConfigChanged` (`mDNSResponder-522.92.1/mDNSMacOSX/mDNSMacOSX.c:7855`). Result: `<name>.local` follows but every service registered with the default name keeps the old name, which is the third bullet of #433's Done-when.

3. **[V] #431's "Root-only, as PSKs are today" is false.** Known networks are written by `SCPreferencesCommitChanges`, which opens the file `0644` unconditionally (`src/libSystemConfiguration/SCPreferences.c:597`) under a `0755` directory (`SCPreferences.c:222-226`). The comment at `src/WLAN/airport.c:321-323` says "wland's caller chmods the prefs directory", but nothing under `src/WLAN` chmods anything except its own wpa_ctrl socket (`wpa_ctrl.c:94`), and `org.nextbsd.wland.plist` sets no `Umask`. `wland.8:197` states "The file is mode 0600 and root-owned", which does not match. **PSKs are world-readable today.** New ticket **N1** (§5) fixes this and #431 must build on it instead of copying the pattern.

4. **[V] `wpa_supplicant` already has EAP; no base build change is needed for #431.** `MK_WPA_SUPPLICANT_EAPOL` defaults on (`share/mk/src.opts.mk:193`), and NextBSD's `WORLD_FLAGS` do not disable it or OpenSSL (`nextbsd-freebsd-compat/.github/workflows/build.yml:34-36`). The build defines `EAP_PEAP`, `EAP_TTLS`, `EAP_TLS`, `EAP_MSCHAPv2`, `EAP_MD5`, `EAP_GTC`, `IEEE8021X_EAPOL` (`usr.sbin/wpa/Makefile.inc` `.if ${MK_WPA_SUPPLICANT_EAPOL}`; `usr.sbin/wpa/wpa_supplicant/Makefile`), with `CONFIG_TLS=openssl`, `EAP_TLS_OPENSSL` and `PKCS12_FUNCS` (`usr.sbin/wpa/Makefile.crypto`, `Makefile.inc`). PEAP/MSCHAPv2, EAP-TTLS and EAP-TLS are all in the shipped binary. wland execs `/usr/sbin/wpa_supplicant` from base (`src/WLAN/wland.c:94,288-290`). One runtime dependency: MSCHAPv2 needs MD4, which in OpenSSL 3.5.6 is a legacy-provider digest. `wpa_supplicant` loads the legacy provider itself (`contrib/wpa/src/crypto/crypto_openssl.c:193-199,322-326`), and base builds the provider (`secure/lib/libcrypto/modules/legacy`). **[I]** It should be installed at the image's `ossl-modules` path, but I could not check a built image.

5. **[V] The sleep #432 refers to is one line in the `wlan` CLI, not the daemon.** `src/WLAN/wlan.c:202`: `(void)sleep(3);`. wland already refreshes its cache on `CTRL-EVENT-SCAN-RESULTS` (`src/WLAN/supplicant.c:452-453`) and has no sleep for scans. The ticket's mention of "before wland reads results" is imprecise: wland does not wait, the CLI does. The fix is on the CLI side plus one small wland counter.

6. **[V] #431's "write the matching `network={ … }` block" contradicts wland's design.** wland starts `wpa_supplicant` with an empty config and injects every network over the control socket (`src/WLAN/wland.c:228-266`, `src/WLAN/supplicant.h:7-20`). The rewritten ticket uses `SET_NETWORK`, as `supplicant_connect` does.

7. **[V] No kernel ABI changes in any of these three tickets.** All MIG changes are additions to `wlan.defs`, whose only MIG client is `src/WLAN/wlan.c` (Gershwin shells out to the CLI, `wlan.c:33-37`). Note that `wlan.defs:10-16` and `wlan_mig_types.h:10-15` still say MIG out-of-line data is broken in this kernel; configd has used OOL since nextbsd#354 (`src/configd/configd.c:266-273`, commit 043c7ba). The comment is stale. **[I]** Stay inline for this work; message sizes fit (`mach_service.c:42` allows 8 KiB) and credentials shouldn't be in OOL pages anyway.

---

## 1. Verdicts

| Ticket | Verdict | Why | Depends on |
|---|---|---|---|
| userland#431 WPA-Enterprise | **split** into N1 (secret store, PSK fix) and a rewritten #431 | Finding 3 needs fixing first; the MIG/CLI/trust scope is large but one coherent ticket | #431 → N1 |
| userland#432 scan completion | **needs edits** | Claim true, location corrected, timeout and autojoin defaults added | — |
| userland#433 hostname live | **needs edits**, one maintainer check (D1) | Restated as cause and change: mDNS config-change call; live confirmation first | — (see §4 ordering with #427) |
| N1 (new) `wland` PSK file mode | **new** | Security fix, independently shippable | — |

---

## 2. Userland#432 — scan completion

### Claims, against current main

| Claim | Status | Evidence |
|---|---|---|
| `wlan scan` sleeps a fixed interval | True | `[V] src/WLAN/wlan.c:197-202` (`sleep(3)`) |
| A slow radio can return a short list the first time | True by construction: anything finishing after 3 s is missed | `[V] wlan.c:202-204` |
| Wiki says so | True, also `wlan.8` | `[V] Wireless-Networking.md:151-153`, `src/WLAN/wlan.8:227-230` |
| "Before wland reads results" | Imprecise | `[V] supplicant.c:452-453` already refreshes on the event; the CLI is what reads early |
| Scan request is asynchronous over MIG | True | `[V] src/WLAN/wland_mig.c:62-83`, `wlan.defs:66-76` |

### What the ticket doesn't say

- **[V]** `CTRL-EVENT-SCAN-RESULTS` exists and fires for net80211 scans: the bsd driver turns `RTM_IEEE80211_SCAN` into `EVENT_SCAN_RESULTS` (`contrib/wpa/src/drivers/driver_bsd.c:838-841`). `WPA_EVENT_SCAN_FAILED` also exists (`contrib/wpa/src/common/wpa_ctrl.h:75`), and wland doesn't handle it.
- **[V]** The driver sets no timeout of its own (`IEEE80211_IOC_SCAN_FOREVER` with `SCAN_ONCE`; `driver_bsd.c:1429-1431`). The CLI needs its own timeout.
- **[V]** `try_autojoin` has the same early-read problem: it calls `supplicant_scan` and immediately `supplicant_refresh_scan` (`src/WLAN/wland.c:423-424`), so it picks from the previous sweep. Autojoin is retried every 15 s (`wland.c:99,753-761`) so it converges, but it should reuse the event rather than stay as an unmodelled copy of the bug.
- **[V]** wland services MIG on one receive thread (`wland_mig.c:4-6`). Darwin scan-blocking isn't an option here, so the wait belongs in the CLI.

### Defaults (recommended; all Darwin-shaped where a Darwin analogue exists)

| Decision | Recommended default | Basis |
|---|---|---|
| Blocking RPC or poll | Keep `wlan_scan` asynchronous; add a `wlan_scan_generation` routine; the CLI polls it | `[V]` ticket requirement; single-threaded server `wland_mig.c:4-6`; `[I]` matches the "caller polls" contract at `wlan.defs:66-71` |
| Completion signal | A per-interface `scan_generation` counter incremented in `supplicant_pump_events` on `CTRL-EVENT-SCAN-RESULTS` (after the cache refresh) | `[V]` `supplicant.c:452-453` |
| Generation baseline | Read in the `_wlan_scan` handler, before issuing `SCAN`, and returned so the CLI waits for a strictly newer value | `[I]` avoids a scan that finished just before the request counting as ours; `FAIL-BUSY` (`supplicant.c:174-180`) means a scan already in flight satisfies the request, which is the existing behaviour |
| Poll interval | 200 ms | `[I]` |
| Timeout | 15 s, then read whatever is cached | `[I]` covers a slow full-band sweep; the current fixed wait is 3 s and there is no driver timeout |
| What timeout returns | Print the cached results (same as today), write a one-line notice to stderr, exit 0 | `[V]` today's exit is 0 and prints the cache (`wlan.c:204-213`); `[I]` the list is useful even if partial |
| `CTRL-EVENT-SCAN-FAILED` | Bump the generation and record a `last_scan_failed` flag; CLI reports `scan failed` to stderr and exits 1 | `[V]` event exists; `[I]` |
| Does CI change? | No markers, no `run.sh` | Standing rule |

**Darwin behaviour.** **[D]** Apple's Wi-Fi scan path (`airportd`, CoreWLAN) is closed source; `wland` is a NextBSD original (`wlan.defs:4-9`, `wland.8` HISTORY). There is no tag to cite. The Darwin *mechanism* for "something completed, go read it" is the event then a read, which this follows.

### Proposed replacement body

```markdown
**Problem.** `wlan scan` sleeps a fixed 3 s after requesting a scan (`src/WLAN/wlan.c:202`) and then reads wland's cache. A slow radio or a full-band sweep can return a short list on the first run. wland already refreshes its cache on `CTRL-EVENT-SCAN-RESULTS` (`src/WLAN/supplicant.c:452`), so the CLI just needs to wait for that instead of guessing.

**Darwin reference.** None usable: Apple's scan path (airportd/CoreWLAN) is closed source and wland is a NextBSD original. The change keeps the existing request-then-read shape over `org.nextbsd.wlan` MIG.

**Change.**
- wland keeps a per-interface `scan_generation`, incremented in `supplicant_pump_events` after the refresh on `CTRL-EVENT-SCAN-RESULTS`. Also handle `CTRL-EVENT-SCAN-FAILED` by bumping the generation and recording a failure flag.
- Append a `wlan_scan_generation(server, name, out generation, out last_failed, out status)` routine at the end of `wlan.defs` (existing routine ids stay the same). `_wlan_scan` keeps its reply shape; the CLI reads the generation before calling `wlan_scan`.
- `wlan scan`: replace `sleep(3)` with polling the generation every 200 ms until it is newer than the baseline, or 15 s pass. On timeout, print what is cached and a one-line notice on stderr, exit 0. On a scan-failed flag, say so on stderr and exit 1.
- `try_autojoin` (`wland.c:423-424`): pick from the cache on the event rather than reading the cache immediately after requesting the scan.
- Remove the matching limit from the wiki's Wireless Networking page and from `wlan.8`'s BUGS section.

**Depends on.** Nothing. No kernel or base change.

**Done when.** `wlan scan` returns as soon as the sweep finishes rather than after a fixed delay, a slow radio gets a complete list on the first run within the 15 s limit, a failed scan is reported as such, the Mach request stays asynchronous, and the wiki limit is gone. Existing CI passes as is.
```

---

## 3. Userland#433 — live hostname

### Working through the five investigation steps from source

| Step | Result | Evidence |
|---|---|---|
| 1. Does the cross-process commit notification arrive? | Yes, for the same API in CI | `[V]` CI log 5203; `SCPreferences.c:1347-1369` posts `SCPreferences:commit:<path>`; `prefs_monitor.c:364-371` watches it; `SC-PNOTIFY-OK` gated (`boot-test.sh:1079-1086`). Key paths agree: scutil passes `NULL` → `…/preferences.plist` (`SCPreferences.c:170`), hostnamed passes `"preferences.plist"` → same (`SCPreferences.c:193-194`, `prefs_monitor.c:328`) |
| 2. Are the keys republished? | Yes | `[V]` CI log 5203; `prefs_monitor.c:302,311,233-243` |
| 3. Does `set-hostname.c` react after boot? | Yes | `[V]` CI log 5209; watches `Setup:/System` and `Setup:/Network/HostNames` (`vendored/set-hostname.c:663-672`), `update_hostname` runs on callback, prefs tier first (`:502-506`) |
| 4. Does mDNSResponder follow? | `.local`: yes. Services: **no** | `[V]` `mDNSConfigStore.c:355-380`, CI log 5613. Services: see Finding 2 |
| 5. `HostName` and `LocalHostName` | Same path for `hostname` and `.local`; no separate defect in source | `[V]` `prefs_monitor.c:72-79,233-243`; `Setup:/System` HostName comes from HostName-else-ComputerName, `.local` from LocalHostName-else-ComputerName |

**Most likely broken step: step 4, for service names only.** This is the one step that source shows is broken today.

Why the ticket reported the kernel hostname as not moving, I can't establish from source. The two remaining hypotheses for that symptom, both unverified:
1. **[I]** An environment difference CI doesn't cover, such as the interactive `sudo` shell the ticket uses. The failure mode would be silent: `__SCPreferencesPostCommit` swallows a configd-unreachable failure (`SCPreferences.c:1343-1362`), and the file is still written, which matches "writes the preference but nothing changes". I found no evidence for it; the ticket's own investigation steps assume `scutil` reaches configd from that shell.
2. **[I]** The Bonjour-service failure above was reported together with a hostname that had in fact changed (for example a shell prompt that caches the name). Only a live run can separate these (decision D1).

Stale comments that shaped the ticket's framing: `hostname_observer.c:204-209` and `mDNSConfigStore.c:618-627` say `Setup:` notifications "are not reliably delivered". The CI log shows the callback path delivering within a second; those comments predate the notification fixes (`SCNotify.c:260-262`). They should go when this lands, and `mDNSConfigStore.c`'s `mDNSConfigStoreDebounce` comment with them.

### Depends on #427?

**[V]** No. The commit-driven path works and #433's real change is in mDNSResponder, which #427 doesn't touch. But #427 changes the signal hostnamed reacts to, so ordering matters:
- Darwin's `scutil` commits then applies (`configd-596.15/scutil.tproj/prefs.c:209,226`), and `PreferencesMonitor` republishes only on Apply (`Plugins/PreferencesMonitor/prefsmon.c:664-683`). After #427, `_prefs_save` must call Apply and `prefs_cb` should act on Apply.
- **[V]** Two existing Commit-only writers would stop working if `prefs_cb` went Apply-only without care: the CI fixture `hostnameprefset` (`hostnameprefset.c:105`) and `hostname_observer` (`hostname_observer.c:160`). **[I]** Recommendation for #427: `prefs_cb` reacts to `Apply`, and those two writers call Apply too, as Darwin's helper does (`mDNSResponder-522.92.1/mDNSMacOSX/helper.c:669-670`). Otherwise `HOSTNAMED-PREFS-OK` regresses, which would be a CI failure.
- #433 and #427 can land in either order. Whichever is second re-checks that `--set` still works live.

### Darwin behaviour (from source at the tags)

- **[V]** scutil commits then applies; `PreferencesMonitor` republishes on Apply; `set-hostname.c` watches `Setup:/System` and `Setup:/Network/HostNames` (`configd-596.15/Plugins/IPMonitor/set-hostname.c:669-679`).
- **[V]** mDNSResponder watches `Setup:/Network/HostNames` and ComputerName (`mDNSResponder-522.92.1/mDNSMacOSX/mDNSMacOSX.c:9870-9871`), rereads the labels and calls `mDNS_SetFQDN` on a LocalHostName change (`:5300-5344`), then `mDNS_ConfigChanged` (`:7855`), which fires `mStatus_ConfigChanged` (`mDNSCore/mDNS.c:14339`). That is the step NextBSD's Posix path skips.
- **[V]** On a name conflict Darwin persists the suffix only in `LocalHostName` (`mDNSMacOSX/helper.c:662-670`). NextBSD deliberately writes `ComputerName` instead (`hostname_observer.c:38-43`) and CI gates on it (`hostnametest.c:185-186`). That is a separate divergence; leave it.

### Defaults

| Decision | Recommended | Basis |
|---|---|---|
| How mDNS applies a name change | Call `mDNS_ConfigChanged(&mDNSStorage)` when `changed` | `[V]` Darwin `mDNSMacOSX.c:7855` |
| Where it runs | Queue it onto the main thread via the existing self-pipe wake, not from `g_queue` | `[V]` `mDNSConfigStore.c:74-95`: Posix locks are no-ops; `udsserver_handle_configchange` touches socket state. `[I]` also move the `mDNS_SetFQDN` call there, closing the "latent iter-1 race" the file admits |
| Static service plists (`StaticServices.c`) | Instance names come from the file, so they stay (their `SRV` target already follows `AutoTarget`, `mDNS.c` `UpdateTargetHostName`). No change | `[V]` `StaticServices.c` header; `[V]` `mDNS.c:13993-13995` |
| Debounce | None added; the 25 ms timer is dead code | `[V]` `mDNSConfigStore.c:480-484` |
| Scope of `mDNSConfigStoreRecompute` change | Only act when `changed`; no extra walk | `[I]` |
| Reset of a stale `State:/Network/HostNames` conflict name | When `Recompute` adopts a new desired name, remove the `State:/Network/HostNames` key and clear `g_published_host`, so `hostname_observer`'s startup reconcile can't reapply an old `foo-2` over the user's new name | `[V]` `hostname_observer.c:190-200,280`: reconcile runs at every hostnamed start and persists any State: name that differs from the preference; `[I]` a KeepAlive restart after a rename could otherwise stomp it |

### Proposed replacement body

```markdown
**Problem.** After `scutil --set ComputerName <name>`, Bonjour service names that were registered with the default name keep the old name until a reboot. mDNSResponder updates the host label and calls `mDNS_SetFQDN` (`src/mDNSResponder/mDNSPosix/mDNSConfigStore.c:355-380`), so `<name>.local` moves, but it never calls `mDNS_ConfigChanged`, which is what reaches `udsserver_handle_configchange` (`uds_daemon.c:3208-3230`) and re-registers auto-named services. The Posix path only calls it from SIGHUP's `Reconfigure` (`PosixDaemon.c:121`).

This ticket was first written as an investigation. The commit → `prefs_monitor` → `Setup:` keys → `set-hostname.c` → kernel chain, and the `.local` re-probe, run live on current main: the boot test proves it with the `hostnameprefset` fixture (`HOSTNAMED-PREFS-OK`), which uses the same `SCPreferencesCommitChanges` path as `scutil --set`.

**Darwin reference.** mDNSResponder-522.92.1 `mDNSMacOSX/mDNSMacOSX.c:7855` (`mDNS_ConfigChanged` from `mDNSMacOSXNetworkChanged`) and `:5300-5344` (label reread and `mDNS_SetFQDN`). configd-596.15 `Plugins/PreferencesMonitor/prefsmon.c`, `scutil.tproj/prefs.c:209,226`.

**Change.**
- In `mDNSConfigStore.c`, when a recompute changes the labels, run `mDNS_SetFQDN` and `mDNS_ConfigChanged` on the main thread through the existing self-pipe wake (not on the SCDS dispatch queue), so auto-named services re-register under the new name.
- When the desired name changes, remove `State:/Network/HostNames` and clear `g_published_host`, so a stale conflict-resolved name can't override the rename the next time hostnamed starts (its observer reconciles at startup).
- Remove the stale "`Setup:` notifications are not reliably delivered" comments in `mDNSConfigStore.c` and `hostname_observer.c`, and the dead debounce-timer code in `mDNSConfigStore.c`.
- Remove the reboot note from the wiki's Setting the Hostname page and the reboot comment in Command Reference (`sudo scutil --set ComputerName … # name the machine; reboot to apply it`).

Static service files keep their own instance names; the hostname the records resolve to already follows. `hostname_observer`'s write of conflict names into `ComputerName` is a separate, known divergence (`hostname_observer.c:38-43`).

**Depends on.** Nothing. Coordinates with #427: if #427 makes `prefs_cb` Apply-only, `_prefs_save` and the two Commit-only writers (`hostnameprefset`, `hostname_observer`) must apply too, or `--set` and CI's `HOSTNAMED-PREFS` stop working.

**Done when.** `sudo scutil --set ComputerName <name>` changes `hostname`, `<name>.local` and the advertised names of services registered with the default name within a few seconds, with no reboot or daemon restart. The same holds for `HostName` (`hostname`) and `LocalHostName` (`.local`). Existing CI passes as is.
```

---

## 4. Userland#431 — WPA-Enterprise, and new N1

### Claims, against current main

| Claim | Status | Evidence |
|---|---|---|
| `scan` lists 802.1X networks | True | `[V] supplicant.c:78-79`, `wlan.c:67` |
| `connect` only knows PSK and open | True | `[V] wlan.c:281-311`, `wland_mig.c:159-197`, `supplicant.c:305-325` (no PSK → `key_mgmt NONE`, which turns an enterprise connect into a failing open association) |
| Write a `network={ key_mgmt=WPA-EAP … }` block | Contradicts wland's design | `[V]` Finding 6; use `SET_NETWORK` |
| Store creds in known-networks plist, root-only as PSKs are | **False** | `[V]` Finding 3 |
| EAP-TLS needs cert and key paths | True | `[V]` `PKCS12_FUNCS`, `EAP_TLS_OPENSSL` in `usr.sbin/wpa/Makefile.*` |

### wpa_supplicant and the three EAP methods

| Method | Built in | Runtime dependency |
|---|---|---|
| PEAP/MSCHAPv2 | Yes (`EAP_PEAP`, `EAP_MSCHAPv2`) | `[V]` MD4 via OpenSSL legacy provider, loaded on demand by `crypto_openssl.c:193-199,322-326` |
| EAP-TTLS (MSCHAPv2, PAP, CHAP) | Yes (`EAP_TTLS`) | Same MD4 note for MSCHAP family |
| EAP-TLS | Yes (`EAP_TLS`) | OpenSSL only; PEM or PKCS#12 client credentials |

### How Darwin does it, and what NextBSD can do

- **[V]** `eapolclient` runs the EAP exchange; credentials are in the keychain, referenced by `UserPasswordKeychainItemID` (`eap8021x-180/EAP8021X.fproj/EAPClientProperties.h:47`, `EAPOLClientItemID.c:865-897`), and EAP-TLS identity by `TLSIdentityHandle` (`:210`). NextBSD has neither eapolclient nor a keychain (`wland.8:181-197`).
- **[V]** Darwin's profile shape: `AuthenticationProperties` (`EAPOLClientProfile.c:55`) holding `AcceptEAPTypes`, `UserName`, `OuterIdentity`, `TTLSInnerAuthentication`, `TLSTrustedServerNames`, `TLSVerifyServerCertificate` (`EAPClientProperties.h:45-78,159,198`).
- **[V]** Server trust is on by default (`TLSVerifyServerCertificate` default TRUE, `EAPTLSUtil.c:1630-1632`). If neither trusted certs nor trusted server names are set, Darwin allows user trust decisions (`EAPTLSUtil.c:1263-1280,1665-1676`), which on a Mac is a prompt; with them set, exceptions are off.
- **[V]** TTLS inner methods are PAP, CHAP, MSCHAP, MSCHAPv2 and EAP (`EAPClientProperties.h:198-203`, `eapttls_plugin.c:97-105`); see the defaults table for the default.
- **[V]** wpa_supplicant 2.11 accepts PEM, PKCS#12, `hash://server/sha256/...` pinning (`tls_openssl.c:536`), and reports `CTRL-EVENT-EAP-TLS-CERT-ERROR`, `CTRL-EVENT-EAP-PEER-CERT` (`wpa_ctrl.h:46,50,60`).

**Recommended Darwin-closest default that is feasible.** Keep wland as the sole author of the supplicant's networks and store configuration in a Darwin-shaped dictionary (`AuthenticationProperties` keys) inside the known-network entry; put secrets in the N1 file; verify the server by default, and because there is no UI to prompt, *fail closed* when no trust anchor is given instead of Darwin's prompt.

### Defaults

| Decision | Recommended | Basis |
|---|---|---|
| Where secrets go | N1 secrets file, `0600` under a `0700` directory, separate from the known-networks plist | `[V]` Bluetooth precedent `src/Bluetooth/keystore.h:22`; `[I]` better than `0600` after the fact, see N1 |
| Config schema | Darwin key names inside `AuthenticationProperties` | `[V]` `EAPOLClientProfile.c:55`, `EAPClientProperties.h` |
| Server certificate check | On by default, matching Darwin | `[V]` `EAPTLSUtil.c:1630-1632` |
| No trust anchor given | `wlan connect` refuses with a message naming `--ca-cert`/`--server-name`; `--no-verify-server` opts out, stored as `TLSVerifyServerCertificate=false` (decision D2) | `[I]`; Darwin would prompt (no UI here) |
| `--server-name` | Maps to `domain_suffix_match`; stored as `TLSTrustedServerNames[0]`; one value in v1 | `[V]` Darwin key; `[D]` wpa_supplicant option semantics |
| CA certificate | `ca_cert` path; PEM | `[V]` |
| Trust-on-first-use pinning | Out of scope for v1. Leave the door open: accept `--ca-cert hash://server/sha256/<hex>` as-is | `[V]` `tls_openssl.c:536`; `[I]` |
| Client cert and key | Paths to PEM, or PKCS#12 via `private_key`; refuse if the key file is group- or world-readable | `[V]` `PKCS12_FUNCS`; `[I]` |
| Inner method | PEAP: `phase2="auth=MSCHAPV2"` (only); TTLS: default `MSCHAPV2`, also `PAP`, `CHAP` selectable | `[V]` Darwin default `eapttls_plugin.c:319-321` |
| Anonymous identity | Optional `--anonymous-identity`; not set unless given (matches `OuterIdentity`) | `[V]` key exists; `[D]` Darwin omits by default |
| Key management | `key_mgmt WPA-EAP`, `proto RSN` as the supplicant picks; WPA3-Enterprise-only (`WPA-EAP-SUITE-B`) out of scope | `[I]` |
| Password on the command line | Accept `--password`, but if absent read from the terminal without echo (`readpassphrase`), or stdin when not a tty | `[I]`; Gershwin shells out, so stdin works |
| `SET_NETWORK` quoting | Existing `"%s"` is safe for embedded quotes (`common.c:644-655`), but `cmd[256]` is too short for 1 KB paths and the same buffer truncates silently (`supplicant.c:274,299,306`); use a dynamically sized buffer | `[V]` |
| MIG change | Append a new routine `wlan_connect_eap` with inline fixed arrays; leave `wlan_connect` unchanged; total ~4.5 KB inline, under `WLAN_RPC_BUFSZ` | `[V]` `mach_service.c:43`, `wlan.defs:113-119` |
| Autojoin | `try_autojoin` branches on the stored network type; `struct known_net` grows the fields | `[V]` `wland.c:437`, `airport.h:78-82` |
| Failure reporting | Add `CTRL-EVENT-EAP-FAILURE` and `-EAP-TLS-CERT-ERROR` to `supplicant_pump_events`, logged in wland.stderr | `[V]` `wpa_ctrl.h:50,60`, `supplicant.c:437-470` |
| Refuse open-fallback | `wlan connect` with no passphrase against a scanned 802.1X network returns an error instead of `key_mgmt NONE` | `[V]` `supplicant.c:319-325` |
| Does MIG affect anything else | No. Single client, `wlan.c`; bluetooth has its own `.defs` | `[V]` grep |

### N1 — proposed body (nextbsd-userland)

```markdown
**Problem.** wland's known-networks plist, which holds Wi-Fi passphrases in plaintext, is created mode `0644` (`src/libSystemConfiguration/SCPreferences.c:597`) in a `0755` directory, so any local user can read every remembered PSK. `src/WLAN/airport.c:321-323` says wland's caller tightens this, but nothing does. `wland.8` documents the file as `0600`.

**Darwin reference.** No equivalent: on Darwin these live in the keychain (eap8021x-180 `EAPClientProperties.h:47`). NextBSD has no keychain; this is the same accepted debt as Bluetooth link keys (`src/Bluetooth/keystore.h:22`).

**Change.**
- Keep non-secret known-network data (`AutoJoin`, `LastUsed`) in `org.nextbsd.wland.plist`.
- Move secrets to `/Local/Library/Preferences/SystemConfiguration/org.nextbsd.wland/keys.plist`: wland creates the directory `0700` before the first write and chmods the file `0600` after commit. (The `0700` directory means there is no window where a fresh `0644` file is readable, which the Bluetooth `chmod`-after-commit path has.)
- On first load, migrate any `PSK` values from the old plist into the new file and remove them from the old one.
- Correct the comments in `airport.c`, `airport.h`, `supplicant.h` and the wiki's Wireless Networking page and `wland.8` so they describe the real storage.

**Depends on.** Nothing.

**Done when.** After connecting to a WPA2-PSK network the passphrase isn't readable by a non-root user, existing remembered networks still autojoin after an upgrade, and the wiki and `wland.8` describe the file correctly. Existing CI passes as is.
```

### #431 — proposed body

```markdown
**Problem.** WPA-Enterprise (802.1X) networks can't be joined. `wlan scan` lists them, but `wlan connect` only knows PSK and open networks, and with no passphrase it would try an open association (`src/WLAN/supplicant.c:319-325`).

**Darwin reference.** eap8021x-180 `EAP8021X.fproj/EAPClientProperties.h` (`AcceptEAPTypes`, `UserName`, `OuterIdentity`, `TTLSInnerAuthentication`, `TLSTrustedServerNames`, `TLSVerifyServerCertificate`) and `EAPOLClientProfile.c:55` (`AuthenticationProperties`); `EAPTLSUtil.c:1263-1280,1630-1676` for trust defaults; `eapttls_plugin.c:319-321` for the TTLS default inner method. Darwin holds credentials in the keychain and runs `eapolclient`; NextBSD has neither, so wland drives `wpa_supplicant` (already built with `EAP_PEAP`, `EAP_TTLS`, `EAP_TLS`, `EAP_MSCHAPv2`) and stores secrets in the wland keys file from N1.

**Change.**
- Append a `wlan_connect_eap` routine to `wlan.defs` taking the EAP type (13 TLS, 21 TTLS, 25 PEAP), TTLS inner method, identity, anonymous identity, password, CA certificate path, trusted server name, client certificate and key paths, key passphrase, and a flag for `--no-verify-server`. `wlan_connect` is unchanged. Keep arguments inline fixed-size arrays (well under `WLAN_RPC_BUFSZ`).
- `wlan connect <ssid> --eap peap|ttls|tls [--user U] [--password P | prompt] [--anonymous-identity A] [--ttls-inner mschapv2|pap|chap] [--ca-cert path] [--server-name name] [--no-verify-server] [--client-cert path] [--private-key path] [--key-passphrase K] [<if>]`. Existing `wlan connect <ssid> [pass] [<if>]` keeps working unchanged. If `--password` is absent, read it without echo from the terminal, or from stdin when not a tty.
- Server verification is on by default. With no `--ca-cert` and no `--server-name` and no `--no-verify-server`, refuse with an error naming those options. `--server-name` maps to `domain_suffix_match`. `--ca-cert` accepts a PEM path or `hash://server/sha256/<hex>`.
- wland injects the network with `SET_NETWORK` (`key_mgmt WPA-EAP`, `eap`, `identity`, `anonymous_identity`, `password`, `phase2`, `ca_cert`, `domain_suffix_match`, `client_cert`, `private_key`, `private_key_passwd`) over the existing control socket, in place of the 256-byte `cmd` buffer. Never log password values.
- `wlan connect` refuses an 802.1X network (from the scan cache) with no `--eap` options instead of attempting an open association.
- Store each enterprise network's configuration in its known-network entry as an `AuthenticationProperties` dictionary using Darwin's key names plus `org.nextbsd.TLSCACertificatePath` / `…ClientCertificatePath` / `…PrivateKeyPath`; store the password and key passphrase in the wland keys file. `try_autojoin` rebuilds enterprise networks from these.
- Handle `CTRL-EVENT-EAP-FAILURE` and `CTRL-EVENT-EAP-TLS-CERT-ERROR` in `supplicant_pump_events` and log a clear message in `wland.stderr`.
- Refuse a private key file that is group- or world-readable.
- Update `wlan(8)`, `wland(8)`, and the wiki's Wireless Networking page; remove the WPA-Enterprise limit there.

Out of scope: EAP-FAST and EAP-AKA/SIM, trust-on-first-use prompts, and certificate enrolment or storage in any store other than files the user gives by path.

**Depends on.** N1 (secrets file). No kernel or base change: `wpa_supplicant` from base already has the EAP methods.

**Done when.** `wlan connect` can join PEAP/MSCHAPv2, EAP-TTLS and EAP-TLS networks; the network is remembered and rejoins at boot without re-entering credentials; a server that doesn't match the given CA or name is rejected; a network that has been connected once works after a reboot. Existing `wlan connect <ssid> [pass]` behaviour is unchanged. Existing CI passes as is.
```

---

## 5. Too big for one ticket, and ABI

- **#431 is split** into N1 and the rewritten #431. N1 is a security fix worth doing regardless of the 802.1X work.
- **#431's MIG and CLI are one ticket.** The two are inseparable: a routine with no CLI front-end, or the reverse, would be dead code.
- **No ticket here needs a kernel ABI change.** `wpa_supplicant`, `net80211`, MIG on a user-space service. No maintainer sign-off for ABI.

---

## 6. Decisions for the maintainer

| # | Question | Options | Recommendation |
|---|---|---|---|
| D1 | #433 reported the kernel hostname as not following. Source and CI show that part working via the same API. Can you run `sudo scutil --set ComputerName x; tail -5 /var/log/hostnamed.stderr; hostname` once on a current image? | (a) Run it. If `re-publishing`/`setting hostname` appear, the rewritten #433 is complete. If not, the log says which step, and a follow-up comes from that evidence. (b) Skip it and ship the rewritten #433 as is. | **(a)**. It's one command, and I can't do it (no SSH). If the logs and `hostname` agree, nothing else needs doing for that symptom. |
| D2 | #431: with no CA or server name given, fail, or accept like Darwin's first-use prompt? | (a) Fail closed, with `--no-verify-server` as an explicit opt-out. (b) Connect unverified, printing a warning. | **(a)**. Darwin's default is verification on, with a human prompt as the release; NextBSD has no prompt, so the safe equivalent is requiring the anchor. Accepting silently would be weaker than Darwin. |
