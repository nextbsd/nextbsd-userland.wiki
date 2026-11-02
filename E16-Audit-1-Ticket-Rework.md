# Audit 01: E16 ticket rework against the 2026-10-28 direction

> Audit for the [E16 Bluetooth plan](E16-Bluetooth-Plan), 2026-11-01. Read-only research; nothing was changed, commented on or triggered.

Angle: go through every open sub-issue of the E16 epic (nextbsd/nextbsd#473) and the seed issue #412, check each against the maintainer's 2026-10-28 direction and the standing rules, give a verdict, and list the new tickets the direction needs. Before calling anything missing, I checked what has already landed in the kernel, the kext repo and userland.

The 2026-10-28 direction (comment on #473) in one line: `bluetoothd` owns SDP, pairing (Classic and LE) and the HID host itself, with no `sdpd`, `bthidd` or `hcsecd`; HID devices come from a small virtual-HID transport in the kernel, modelled on `IOHIDUserDevice`, so hkbd/hms/hmt attach as usual; vkbd is dropped; the stack ships as 7 kexts, with NgUbt autoloading through IOKit matching; the firmware loaders are still needed; audio gets reviewed.

Sources were read at these revisions:

| Source | Revision | How |
|---|---|---|
| E16 sub-issues (37 open, #412 included) | 2026-11-01 | `gh api graphql` `repository.issue(473).subIssues`; bodies saved under `scratchpad/e16/a1/` |
| nextbsd/nextbsd-kernel#231, #236 (not sub-issues; referenced by many) | 2026-11-01 | `gh issue view` |
| `nextbsd/nextbsd-kernel` | `586077d` | shallow clone |
| `nextbsd/nextbsd-kernel-extensions` | `62e0303` | shallow clone |
| `nextbsd-kernel-extensions` `continuous` release, `freebsd-kexts-arm64.tar.gz` | built 2026-11-01T20:10Z | downloaded; `NgUbt`, `NgBtsocket`, `NgHCI`, `NgL2cap` `Info.plist` extracted |
| `nextbsd/nextbsd-userland` | `ebbb2b7` | shallow clone |
| `nextbsd/nextbsd` | `f5272ed` | shallow clone |
| `nextbsd/nextbsd-overlays` | `7df02e9` | shallow clone |
| `nextbsd/nextbsd-displayserver-support` | `b83dea1` | shallow clone |
| `nextbsd/nextbsd-freebsd-compat` | `fac031f` | shallow clone |
| nextbsd-kernel PR #340 (evdev → IORegistry) | merged 2026-10-24 | `gh pr view` |
| FreeBSD `releng/15.1`: `ng_ubt*.c`, `sys/dev/hid/*`, `hid_if.m`, `lib/virtual_oss/Makefile`, `usr.sbin/virtual_oss/virtual_oss/main.c` | `releng/15.1` | `gh api` contents |
| nextbsd-userland wiki (E21 plan, E21 audits) | `dcd9605` | local clone `uw/` |

Two labels are used throughout. **[V]** means verified in source, with a path and line. **[I]** means inference or design judgement. **[D]** marks a statement about macOS behaviour that comes from Apple documentation or general knowledge, not from source I read.

---

## 0. Findings that change the plan (read first)

1. **[V] NgUbt already carries its IOKit personalities, and the matcher already handles USB.** The `continuous` NgUbt.kext has 24 personalities: 22 `IOUSBHostDevice` vendor/product pairs and 2 `IOUSBHostInterface` class triples, `e0/01/01` and `ff/01/01` (`NgUbt.kext/Contents/Info.plist:21-37, 250-280`). They are generated from `ng_ubt.c`'s `USB_PNP_HOST_INFO(ubt_devs)` (FreeBSD `ng_ubt.c:2059`). The in-kernel matcher has handled `IOUSBHostDevice` and `IOUSBHostInterface` since nextbsd-kernel#329 (`src-overlay/sys/sys/iocatalogue.h:32-53`, `src-overlay/sys/dev/iokit/iokit_catalogue.c:1231-1258`). So "IOKit matching for NgUbt" is mostly done. What is left:
   - `NgUbt/kext.env:8-9` still says `KEXT_CATEGORY=netgraph`, `KEXT_MATCH=none`. The build check that a hardware kext has a personality only runs for `KEXT_MATCH=required` (`tools/kexts.sh:186-188`), so nothing stops NgUbt from silently losing its personalities. It should be `hwdriver` / `required`, per the autoload rule.
   - **[I]** Intel and Realtek combo parts are not listed by vendor/product (no `0x8087` or `0x0bda` in the plist). They match through the generic `e0/01/01` interface personality, because `ng_ubt_intel.c` and `ng_ubt_rtl.c` inherit their PNP data from `ng_ubt.c` (`ng_ubt_intel.c:275`). That loads the kext, but a part in bootloader mode still won't attach (`ng_ubt_intel.c:260-263` returns `ENXIO` unless the image type is operational). That is the firmware loader's job.

2. **[V] Loading NgUbt does not load the rest of the stack.** NgUbt's `OSBundleLibraries` are Netgraph, NgBluetooth and NgHCI only (`NgUbt.kext/Contents/Info.plist:403-410`, from `ng_ubt.c:2055-2058` `MODULE_DEPEND`). NgL2cap, NgBtsocket and NgSocket have no loader. The kext README says the upper layers load "through the future `bluetoothd`" (`nextbsd-kernel-extensions/README.md:47`). Netgraph's own `mkpeer` autoload is dead on NextBSD (E21 Audit 3, `ng_socket.c:290-310`). `KextManagerLoadKextWithIdentifier()` now works: kextd serves `org.nextbsd.KernelExtensionServer` (`src/kext_tools/kextd/kextd.c:715-725`), and `KextManager.c` is compiled (`src/kext_tools/kext.subproj/Makefile:30`). **So `bluetoothd` has to load NgSocket, NgL2cap and NgBtsocket when the first controller arrives**, or they have to become NgUbt dependencies. This is decision Q1. It also means `bluetoothd`'s v0 "stack absent" probe (#206) is wrong: `socket(PF_BLUETOOTH)` fails on every boot until something loads NgBtsocket.

3. **[V] There is no way for userland to see a USB device that no driver claimed, so the firmware loaders (#202) cannot be triggered today.** The IORegistry is a live walk of the newbus tree, plus virtual entries (`iokit_registry.c:1-30`). It records PCI ids only (`iokit_registry.c:491-497, 532-535`). An unclaimed USB interface never becomes a newbus device, and the USB nomatch path only consults the kext catalogue (`iokit_catalogue.c:1231-1258`). launchd's `HardwareMatch` is still "iter 1 only parses and stores" (`src/launchd/src/core.c:262-270`) and matches on name, class and driver only (`core.c:6044-6080`). **A new kernel ticket is needed**: publish USB devices as `IOUSBHostDevice` registry entries (`idVendor`, `idProduct`, `bcdDevice`, the interface triple, the `ugen` node). `bluetoothd` then follows them with `IOServiceAddMatchingNotification`, as wland follows `IO80211Controller` (`src/WLAN/iokit_watch.c:1-18`).

4. **[V] Most of the HID path to X that #482 and #483 were waiting on has already landed.**
   - Every evdev node is published as an `IOHIDDevice` registry entry, including `Transport = "Bluetooth"` for `BUS_BLUETOOTH` (`src-overlay/sys/dev/iokit/iokit_hid.c:1-25, 227, 293`; kernel PR #340).
   - NextBSD's IOKit libudev ships (`nextbsd-displayserver-support/sources.lock:34-38`; displayserver-support#2 closed).
   - `kern.evdev.rcpt_mask=6` is set (`nextbsd-overlays/rootfs/private/etc/sysctl.conf:23`).
   - hid, hidbus, hkbd, hms, hmt, hidmap and hconf are compiled in (`config/NEXTBSD:241-262`).

   So a hidbus device created by the virtual-HID transport gets hkbd (feeding kbdmux, so the console and the login window work) or hms (a per-device evdev node, which X's libinput sees through IOKit hotplug). No Bluetooth-specific X work is left. #482 is answered and #483 is superseded.

5. **[V] FreeBSD 15.1 has no transport that lets userland create a hidbus device.** `sys/dev/hid/` contains only the bus, the leaf drivers and `hidraw` (listing of `sys/dev/hid` at `releng/15.1`). The transports implement `hid_if.m` (`intr_setup`, `intr_start`, `get_rdesc`, `read`, `write`, `get_report`, `set_report`, `set_idle`, `set_protocol`, `ioctl`: `hid_if.m:49-183`). The virtual-HID transport is therefore new kernel code, about the size of one transport driver. The HID-match personalities from nextbsd-kernel#360 (`iocatalogue.h:55-70`) mean a device it creates also autoloads the HID kexts (Hcons, Bcm5974, and others) by vendor/product or usage.

6. **[V] Several tickets plan steps the standing rules forbid.**
   - Sending changes upstream: #234 (Phabricator review), #215 ("filed as a FreeBSD review/PR"), #216 ("upstream when stable"), #207 ("until the K ticket upstreams them"), #478 (a licence request to an upstream author).
   - New CI markers or tests: #206, #210, #211, #480, #475, #484, #486, #203, and the boot-test criteria in #218, #219 and #220.
   - Hardware gates: #477, #478, #481.
   - Packages from pkg.FreeBSD.org: #485 plans to install `virtual_oss_bluetooth` from the FreeBSD:15 repository, but `pkglist.txt` installs from the NextBSD repository only and "nothing here is ever taken from pkg.FreeBSD.org" (`nextbsd/pkglist.txt:5-9`).

7. **[V] `virtual_oss`'s Bluetooth backend is not built by base.** `lib/virtual_oss/Makefile:3-4` builds only `null` and `oss`, while `bt/` sits next to them unbuilt. virtual_oss loads `<prefix>/lib/virtual_oss/voss_<name>.so` with `dlopen` (`virtual_oss/main.c:1650-1655`). Its `kldload("cuse.ko")` (`main.c:2554`) is now harmless: cuse is compiled in (`config/NEXTBSD:344`) and patch 0072 makes `kldload` of a compiled-in module return `EEXIST`. #236 is closed. #485 can be done from source in nextbsd-freebsd-compat with no radio.

8. **[I] The FreeBSD helper daemons should leave the image when `bluetoothd` replaces them.** nextbsd-freebsd-compat strips superseded base tools from a self-checking list (`scripts/superseded:1-20`, which already lists `/sbin/devd`). Adding `hcsecd`, `bthidd`, `bthidcontrol` and `sdpd` there removes the double-responder risk that #206 and #209 tried to detect at runtime with `BT-SEC-CONFLICT`. The diagnostic tools stay: `hccontrol`, `l2ping`, `sdpcontrol`, `l2control`, `iwmbtfw`, `rtlbtfw`.

9. **[I] Almost nothing past packaging can be confirmed without a radio.** The rules mean an agent can land code once CI (build plus boot) is green. But scan, pairing, HID, audio and LE behaviour can't be exercised in qemu, which has had no Bluetooth since 2019. The only NextBSD hardware recorded in memory is `thinkpad-t460s.local` (amd64). **[I]** A T460s normally has an Intel 8260 combo card (`8087:0a2b`), which needs `iwmbtfw` firmware. That makes #476, #202 and the new USB-registry ticket the gate for any hand testing the maintainer chooses to do. §3 separates what an agent can finish from what needs a radio.

---

## 1. Ticket table

Verdicts: **keep**, **rewrite** (what changes is listed), **close** (superseded, won't-do test-only, or duplicate), **needs hardware** (can't be completed without a radio or board), **needs a decision** (the question is stated). New tickets are `N1`–`N8` (§2). "Radio" says whether a radio is needed to *write* the change (not just to confirm it): **no**, **confirm** (code can be written from spec and pass CI, but behaviour is unverified), or **yes**.

### 1.1 Seed and kernel/image

| Issue | Draft | Verdict | What changes / why | Depends on (new plan) | Radio |
|---|---|---|---|---|---|
| nextbsd#412 | seed | **rewrite**, then close | Append a 2026-10-28 decision record: point 1 changes (`sdpd`/`bthidd` are no longer supervised; `bluetoothd` owns SDP, pairing and the HID host); "everything compiled into the kernel" is replaced by the 7 kexts; vkbd is dropped. Move the ADR from "repo `docs/` or plans site" to the userland wiki page E16-Bluetooth-Plan. Drop the criterion that marks B7 as the fallback (B7 is closed below). Close once the wiki plan is posted. | wiki plan | no |
| nextbsd#475 | K2 | **close** (won't-do, test-only) | A boot-test block and a `config -x` guard are new CI checks. It also asserts compiled-in options that no longer exist (#231 closed, `nextbsd-kernel#231` comment 2026-10-28). | — | — |
| nextbsd#476 | K3 | **rewrite** + **needs a decision** (Q3) | Keep shipping the Intel `ibt-*` and Realtek `rtl_bt` firmware with licences. Change the source and location: ship it inside `NgUbt.kext/Contents/Resources/firmware/{intel,rtl_bt}` from linux-firmware at `LINUX_FIRMWARE_TAG`, the way IntelIwlwifi bundles its firmware (`IntelIwlwifi/kext.env:13`, `KEXT_FIRMWARE`). Don't use Debian `.deb`s in `build.sh`. `kexts.sh` has to accept more than one firmware path, or a file glob, because the `ibt-*` files sit at the top of `intel/` next to unrelated blobs. Drop the hardware criterion (`iwmbtfw … ubt0 attaching`). Drop the `#231` dependency. | Q3 | no |
| nextbsd-kernel#231 | K1 | (closed 2026-10-28) | Already superseded. The 7 kexts replace it; cuse is compiled in (`config/NEXTBSD:344`). | — | — |
| nextbsd-kernel#236 | A3 | (closed 2026-10-31) | Landed as patch 0072 (`patches/0072-NextBSD-kldload-foo.ko-of-a-compiled-in-module-retur.patch`). Remove it from every Depends-on footer (#218, #219, #486). | — | — |
| nextbsd-userland#202 | K4 | **rewrite** | Keep: `bluetoothd` runs `iwmbtfw`/`rtlbtfw`, with the id tables in one file that cites the two `.conf` files. Change the trigger: `IOServiceAddMatchingNotification` on `IOUSBHostDevice` with `idVendor` `0x8087` or `0x0bda` (N3), not polling and not DiskArbitration's subscription. Change the firmware path to the NgUbt bundle (#476). Drop the unit-test criterion (it's a new test). Drop the hardware rows. Drop "on `ubtN` departure, `ngctl shutdown`", which belongs in #207. Darwin-shape note: launchd can't start a job on device arrival (`core.c:262-270`), so this lives in the always-running `bluetoothd`, as wland's radio watch does. | N3, #476, #206 | confirm |
| nextbsd-userland#203 | K5 | **close** (won't-do, test-only) | `btemu` exists only to exercise CI without a radio. That is new test infrastructure. | — | — |
| nextbsd#477 | K6 | **close** (won't-do, test-only) | A hand-verification run and a hardware matrix, with no code. The rules forbid a hardware gate. If the maintainer tests by hand later, the phase-1 recipe in the body is still useful; copy it into the wiki plan as reference. | — | — |
| nextbsd-kernel#232 | K7 | **needs hardware**; move to E12 | Measurements read off a Pi 500+, with no code. Recommend parking it in E12 together with K8 (the whole ticket, per the punt rule). | Pi 500+ | yes |
| nextbsd-kernel#233 | K8 | **needs hardware**; move to E12 | Already "parked". Onboard UART Bluetooth needs three SoC drivers, an H4 transport and patchram. It doesn't fit the USB/IOKit path. Recommend moving it to E12. | #232 | yes |

### 1.2 Engine and LE

| Issue | Draft | Verdict | What changes / why | Depends on (new plan) | Radio |
|---|---|---|---|---|---|
| nextbsd-userland#204 | B2 | **keep** (small edits) | `engine.h` still fits: one bond record for Classic and LE keys is the maintainer's "one pairing store". Edits: replace "HOGP bridge (`uhid`/evdev)" with "HOGP feeds the virtual-HID transport (N2)". Add a cached HID descriptor (`HIDDescriptorList`) to the device record so a paired keyboard can reconnect before login without an SDP round trip. Depends on #206 for file placement. | #206 | no |
| nextbsd#478 | B4 | **close** (won't-do, test-only) | A hardware spike that runs an unlicensed out-of-tree prototype and sends a licence request upstream. Under the rules this is both a hardware gate and upstream contact. The LE engine (#205) is written clean-room. | — | — |
| nextbsd-kernel#234 | B5 | **rewrite** + **needs hardware** | Drop the Phabricator review and the upstream reviewers. The patch now has to land where the kexts are built: NgHCI and NgL2cap carry a `src/patches/` series, as `Wlan/src/` does (`nextbsd-kernel-extensions/README.md`, Wlan). Two items are safe without a radio: handling `LE_Enhanced_Connection_Complete` (0x0a) the same as 0x01, and replacing the `panic()` in `ng_l2cap_con_wakeup` with an error. LE buffer accounting and parameter updates are written blind; schedule them after #205 has hardware time. Drop the B4 dependency. | #205 | confirm (items 3–4: no) |
| nextbsd-userland#205 | B6 | **rewrite** + **needs hardware** | Keep the design (GAP over raw HCI, ATT/GATT on CID 4, SMP on CID 6, LTKs in the one store). Drop the B4/B5 dependencies, the Bumble fuzz criterion (test infrastructure plus a second dongle) and the FreeBSD-BLE licence path: it is clean-room only. HOGP consumption moves to #217 over N2. Pairing prompts use #209's pull model. | #204, #209, #210 | confirm |
| nextbsd-kernel#235 | B7 | **close** (won't-do) | A spike pricing a fallback (a netgraph LE tee node for NimBLE). The 10-28 direction has `bluetoothd` own LE. If the maintainer wants it kept, move it to E12 whole. | — | — |
| nextbsd#479 | B8 | **close** (superseded) | It corrects a pkgdemon.github.io page. The wiki plan page (E16-Bluetooth-Plan) records the kernel-LE facts with cites instead. The rule is that plans live in the userland wiki. | — | — |

### 1.3 bluetoothd core

| Issue | Draft | Verdict | What changes / why | Depends on (new plan) | Radio |
|---|---|---|---|---|---|
| nextbsd-userland#206 | D1 | **rewrite** | Keep: wland layout, launchd job `org.nextbsd.bluetoothd`, service `org.nextbsd.bluetooth`, MIG skeleton, `bluetooth status`. Drop: the `BT-*` markers, the `run.sh`, `wedge-check.sh` and `boot-test.sh` edits, and the `hcsecd` conflict log. Replace the "stack absent" probe with an IOKit watch: idle until a `ubt` controller appears, and load no kexts at idle (finding 2). Fix stale facts: `scutil` exists now (`src/scutil/`). | — | no |
| nextbsd-userland#207 | D2 | **rewrite** | Detect controllers with `IOServiceAddMatchingNotification` on the `ubt` newbus node (the registry class is the devclass name, `iokit_registry.c:482-484`, matched at `:788`), not a 2 s `NGM_LISTNODES` poll. On first arrival, load NgSocket, NgL2cap and NgBtsocket (Q1) before `mkpeer`. Keep the graph build, the controller init, power/discoverable and the `State:/Bluetooth/Adapter` publish. Drop "until the K ticket upstreams them": `hci_compat.h` stays as a local header. Own the teardown on detach (moved from #202). Drop the `#231` dependency. | #206, #204, Q1 | confirm |
| nextbsd-userland#208 | D3 | **keep** | No change in substance. Remove D10 from "Blocks". | #207 | confirm |
| nextbsd-userland#209 | D4 (+B3) | **rewrite** | Keep the security manager (link key/PIN, SSP, pull-model prompts). Drop `BT-SEC-CONFLICT` and the `hcsecd` process checks: N7 removes `hcsecd` from the image. Drop "keep `hcsecd.conf` compatibility for one release", since no NextBSD release ever shipped Bluetooth pairing. Drop the unit-test criterion. State that LE SMP (#205) writes to the same store and uses the same prompt RPCs. | #207, #210 | confirm |
| nextbsd-userland#210 | D5 | **rewrite** (small) | Keep the SCPreferences store with a separate 0600 key file. That is the "one pairing store": add `LongTermKeys`/`IRK` beside `LinkKeys` now rather than "reserved", plus the cached HID descriptor (see #204). Drop the `BT-PREFS-OK` test binary and its `run.sh` marker. | #206 | no |
| nextbsd-userland#211 | D6 | **rewrite** (small) | Keep the verbs and exit codes. Drop the `run.sh` assertions. Change `SEE ALSO` and `bluetoothd.8` so they no longer name `sdpd`/`bthidd` or "which children it supervises". Add HID and audio rows to `status`. | #208, #209, #210, #213 | no |
| nextbsd-userland#212 | D7 | **close** (superseded) | Supervising `sdpd` is dropped by the 10-28 direction. Replaced by N5 (the SDP server). The generic `child.c` supervisor is still useful for `virtual_oss` (#218/#219), so fold it into #218. | — | — |
| nextbsd-userland#213 | D8 | **keep** (small edits) | Remove D10 from "Blocks". Add that HID devices marked `AutoConnect` are reconnected host-first only until their first session, then by the device (the reconnect model moves here from #214). | #209, #210 | confirm |
| nextbsd#480 | D9 | **close** (won't-do, test-only) | New boot-test gates. | — | — |
| nextbsd#481 | D10 | **close** (won't-do, test-only) | A hardware bring-up run with no code. Same note as #477. | — | — |

### 1.4 HID

| Issue | Draft | Verdict | What changes / why | Depends on (new plan) | Radio |
|---|---|---|---|---|---|
| nextbsd-userland#214 | H2 | **close** (superseded) | It generates `bthidd.conf` and supervises `bthidd -u`. Replaced by N6 (the `bluetoothd` HID host) over N1/N2. | — | — |
| nextbsd-userland#215 | H3 | **close** (superseded) | A `bthidd` SIGHUP patch, with an upstream step. `bthidd` is dropped. | — | — |
| nextbsd#482 | H4 | **close** (answered) | Q1: `rcpt_mask=6` ships (`sysctl.conf:23`). Q2: hotplug comes from the IOKit libudev over `iokit_hid.c` (finding 4). Q3: answered by the same file. Q4: with N1, a Bluetooth keyboard is an `hkbd` device, so `LoginWindow.sh`'s `hkbd` grep already counts it. **[I]** Follow-up nit: the comment above `rcpt_mask` in `sysctl.conf:15-18` still says "no input hotplug yet". | — | — |
| nextbsd#483 | H5 | **close** (superseded) | A Bluetooth mouse becomes an `hms` device on a hidbus that N1 creates. From there it uses the same evdev → IOKit libudev → libinput path as a USB mouse. Nothing in it is specific to Bluetooth. | — | — |
| nextbsd-userland#216 | H6 | **rewrite** + **needs hardware** | Move the work from `bthidd` into kernel hidbus drivers, as on any other transport. (1) Add `BUS_BLUETOOTH` entries for the Magic Trackpad 1/2 to `bcm5974` (today `HID_BVPI(BUS_USB, …)` only, `bcm5974.c:407-410`) as a `src/patches/` series on the Bcm5974 kext. (2) Write a new hidbus driver for Magic Mouse 1/2 (scroll and middle click), clean-room, with Linux `hid-magicmouse` as reference only. Both autoload by HID vendor/product (#360). Drop "upstream when stable". The report formats need a device. | N6 | yes |
| nextbsd-userland#217 | H7 | **rewrite** + **needs hardware** | Turn it from scoping into implementation: HOGP in the LE engine reads the Report Map (`0x2A4B`) as the HID descriptor, creates one N2 device per bonded LE peripheral, and forwards notified input reports and written output reports. This is the same transport as Classic HID, and the shape of macOS's LE HID **[D]**. Drop the "vkbd/uinput sinks" text. | #205, N2 | confirm |
| nextbsd#484 | H8 | **close** (won't-do, test-only) | A synthetic input-path CI test, built on vkbd, which is dropped. | — | — |

### 1.5 Audio

| Issue | Draft | Verdict | What changes / why | Depends on (new plan) | Radio |
|---|---|---|---|---|---|
| nextbsd#485 | A2 | **rewrite** | The package route is closed (finding 6). Build `lib/virtual_oss/bt` in nextbsd-freebsd-compat instead: a `patches/` entry adds `bt` to `SUBDIR` (`lib/virtual_oss/Makefile:3-4`), installs `voss_bt.so` under `/usr/lib/virtual_oss/`, and makes the `dlopen` prefix `/usr` (`virtual_oss/main.c:1650-1651`). SBC only. Drop the boot-VM criterion and the `#231`/`#236` dependencies. Moves to nextbsd-freebsd-compat. | — | no |
| nextbsd-userland#218 | A4 | **rewrite** (small) | Keep the design: `bluetoothd` runs or retargets `virtual_oss` for an A2DP sink and publishes `…/Audio`. Fold in #212's child supervisor. Profile detection uses N4 (SDP client). Drop the boot-test unit-test criterion and the `#231`/`#236` dependencies. **[I]** `virtual_oss` is a stock base tool, not one of the three helpers the 10-28 comment drops, so supervising it is within the direction. That is a judgement for the audio review to confirm. | #485, #213, N4 | confirm |
| nextbsd-userland#219 | A5 | **rewrite** + **needs a decision** (Q4) | `virtual_bt_speaker` registers its own SDP record through `sdpd`'s local socket (`sdp_open_local`, per the ticket body). With no `sdpd`, either N5 serves that local protocol on `/var/run/sdp` for compatibility, or `bluetoothd` registers the record itself and runs the speaker with registration disabled (which needs a patch). Default off, as now. Drop the boot-test criterion. | N5, #207, Q4 | confirm |
| nextbsd-kernel#237 | A6 | **needs a decision** (Q6) | "Is the HFP/HSP headset microphone in E16?" The ticket recommends parking it. If parked, move the whole ticket to E12, including its "regardless: wire the `sco` hook" item (the punt rule). | — | yes |
| nextbsd-userland#220 | A7 | **rewrite** | Keep the AVRCP target on PSM 0x17. Change delivery: create an N2 consumer-control HID device per AVRCP link and send PLAY/PAUSE/NEXT/PREV/VOL± as Consumer-page usages. The Hcons kext autoloads on that usage (`Hcons/kext.env:9`, #360), so the keys arrive as ordinary media keys in evdev and X, with no new `notify` names. The SDP record comes from N5. Absolute volume stays published in `State:`. Drop the boot-test fixture criterion. | #218, N5, N2 | confirm |
| nextbsd#486 | A8 | **close** (won't-do, test-only) | A boot-test block for audio plumbing. | — | — |

Totals over the 37 sub-issues: 3 keep (#204, #208, #213; two with small edits), 16 rewrite (#412 is rewritten and then closed; #476 and #219 also need a decision; #205, #216, #217 and #234 also need hardware), 15 close, 2 move to E12 because they need hardware (#232, #233), and 1 needs a decision (#237).

---

## 2. New tickets the 10-28 direction needs

| Id | Repo | Title | Scope | Depends on | Radio |
|---|---|---|---|---|---|
| **N1** | nextbsd-kernel (`src-overlay`) | Virtual HID transport: `IOHIDUserDevice`-shaped hidbus devices created from userland | A `/dev/vhidctl` cloning cdev. `CREATE` takes a report descriptor, VendorID/ProductID/Version, bus type (`BUS_BLUETOOTH`), name and uniq (the bdaddr), and adds a `hidbus` child. `write()` delivers an input report (`hidbus_intr`). `read()` and `poll()` deliver `SET_REPORT`/`GET_REPORT`/`SET_PROTOCOL`/`SET_IDLE` requests and output reports to the owner, and a reply ioctl completes a `GET_REPORT`. Closing the fd destroys the device. Implements `hid_if.m:49-183`. hkbd, hms, hmt and hconf attach unchanged; `iokit_hid.c` publishes `Transport = Bluetooth`. Compiled in, or a kext (Q2). | — | no |
| **N2** | nextbsd-userland (`libIOKit`) | `IOHIDUserDevice` API over `/dev/vhidctl` | Darwin's calls: `IOHIDUserDeviceCreateWithProperties` (`kIOHIDReportDescriptorKey`, `VendorID`, `ProductID`, `Transport`, `SerialNumber`), `IOHIDUserDeviceHandleReport(WithTimeStamp)`, `IOHIDUserDeviceRegisterGetReportCallback`/`…SetReportCallback`, and `…SetDispatchQueue`/`…Activate`/`…Cancel`. This is the API `bluetoothd`'s HID host, HOGP and AVRCP use. | N1 | no |
| **N3** | nextbsd-kernel (`src-overlay`) | IORegistry: publish USB devices as `IOUSBHostDevice` entries | One virtual entry per USB device, claimed or not, under its `uhub` node. Properties: `idVendor`, `idProduct`, `bcdDevice`, `USB Address`, `locationID`, the first interface's class triple and `org.nextbsd.ugen` (`ugenX.Y`). Arrive on device attach and terminate on detach. This is what lets `bluetoothd` (#202) see a combo card in bootloader mode. It also serves any future firmware loader or userland USB driver. The CI VM's own USB devices exercise it. | — | no |
| **N4** | nextbsd-userland (`bluetoothd`) | SDP client: read remote service records | Uses `libsdp`'s client side, which stays in base. Reads the HID records (`0x0206` descriptor list, `0x0205`, `0x020d`, PnP ID) into the pairing store at pair time, and the AudioSink/AudioSource/AVRCP classes for `Profiles`. Replaces `bthidcontrol Query`. | #207, #210 | confirm |
| **N5** | nextbsd-userland (`bluetoothd`) | SDP server owned by `bluetoothd` | L2CAP PSM 0x0001 listener, an in-memory record database, and the `ServiceSearch`/`ServiceAttribute`/`ServiceSearchAttribute` PDUs. Records: PnP Information always; A2DP sink and AVRCP target when enabled. Optionally an `sdpd`-compatible local control socket on `/var/run/sdp` (Q4). Replaces #212. | #207 | confirm |
| **N6** | nextbsd-userland (`bluetoothd`) | Classic HID host: HIDP over L2CAP PSM 0x11/0x13 into `IOHIDUserDevice` | Host-initiated first connect after pairing, then listens on 0x11/0x13 for device-initiated reconnects (the reconnect model from #214's body). One N2 device per connected HID device, built from the cached descriptor. Interrupt-channel `DATA` input → `HandleReport`. `SetReport` (keyboard LEDs, hconf feature reports) → `SET_REPORT` on control or `DATA` output on interrupt. `GetReport` → `GET_REPORT` on control. Boot/report protocol via `SET_PROTOCOL`. Works before login (hkbd → kbdmux). Updates `State:/Bluetooth/Device/<addr>` with `Profiles=[HID]`. Replaces #214, #215, #483. | N2, N4, #209, #213 | confirm |
| **N7** | nextbsd-freebsd-compat | Strip the superseded Bluetooth helpers | Add `/usr/sbin/hcsecd`, `/usr/sbin/bthidd`, `/usr/sbin/bthidcontrol`, `/usr/sbin/sdpd` (and their `/etc/bluetooth/*.conf` if installed) to `scripts/superseded`. Keep `hccontrol`, `l2ping`, `l2control`, `sdpcontrol`, `iwmbtfw`, `rtlbtfw`, `libbluetooth` and `libsdp`. Lands after #209, N5 and N6, so there's no window with neither. Needs a decision (Q5). | #209, N5, N6, Q5 | no |
| **N8** | nextbsd-kernel-extensions | NgUbt: declare it a hardware kext | `NgUbt/kext.env`: `KEXT_CATEGORY=hwdriver`, `KEXT_MATCH=required`, so the build check (`kexts.sh:186-188`) guards its 24 personalities. If Q1 picks the library option, this ticket also adds NgL2cap, NgBtsocket and NgSocket to its `OSBundleLibraries` (a `kexts.sh` field for extra libraries). | Q1 | no |

The brief's example "`iwmbtfw`/`rtlbtfw` launched on IOKit arrival" is #202, rewritten (§1.1). It needs N3 first. Its example "IOKit matching for NgUbt" is mostly done (finding 1). N8 is the remainder.

No new ticket is needed for publishing a controller in the registry. **[I]** `ng_ubt` attaches synchronously as a newbus device named `ubtN`, which the registry already lists, so `bluetoothd` can match the class `ubt`. wland needed a virtual `IO80211Controller` only because net80211 radios attach late and asynchronously (`Wlan/src/ieee80211_ioreg.c:1-40`). If the maintainer prefers a Darwin class name, an `IOBluetoothHostController` entry could be added later. It isn't on the critical path.

---

## 3. Decisions to ask the maintainer

| # | Question | Options | Recommendation |
|---|---|---|---|
| Q1 | What loads NgSocket, NgL2cap and NgBtsocket? | (a) `bluetoothd` calls `KextManagerLoadKextWithIdentifier` on the first controller arrival. (b) They become `OSBundleLibraries` of NgUbt, so one IOKit match loads the whole stack. | **(a)**. It is what the kext README already says (`README.md:47`), the API works today, and it needs no `kexts.sh` change. (b) is closer to how one family kext owns the stack on Darwin **[D]**, but it declares link dependencies that don't exist. |
| Q2 | Is the virtual-HID transport (N1) compiled in or a kext? | (a) Compiled in from `src-overlay`, next to `iokit_hid.c`. (b) A kext that `bluetoothd` loads. | **(a)**. hid, hidbus and the leaf drivers it plugs into are compiled in (`config/NEXTBSD:241-262`). On macOS `IOHIDUserDevice` is part of `IOHIDFamily`, which is always loaded **[D]**. A kext would need its own loader and a dependency on compiled-in code, which OSKext can't express (E21 Audit 3 finding 4). |
| Q3 | Where does Bluetooth firmware live? | (a) In `NgUbt.kext/Contents/Resources/firmware`, from linux-firmware. (b) In `/usr/share/firmware/bluetooth`, from Debian `.deb`s (#476 as written). | **(a)**. Same source and pin as IntelIwlwifi, firmware stays with its driver as on Darwin, and nothing is loose in the kext tarball. |
| Q4 | Does `bluetoothd` serve `sdpd`'s local protocol on `/var/run/sdp`? | (a) Yes, so `libsdp` clients such as `virtual_bt_speaker` work unchanged. (b) No; `bluetoothd` registers every local record itself and #219 patches the speaker. | **(b)** if #219 stays low priority, since there's one owner for records. **(a)** only if other `libsdp` registrants appear. |
| Q5 | Strip `hcsecd`, `bthidd`, `bthidcontrol` and `sdpd` from base (N7)? | Yes or no. | **Yes**, once N5 and N6 land. It removes the two-responder hazard instead of detecting it. |
| Q6 | HFP/HSP microphone (#237)? | Park to E12, kernel spike, or full. | **Park the whole ticket to E12.** E16 ships A2DP and AVRCP only. |
| Q7 | Is LE (#205, #217, #234) in this re-plan's first pass? | Yes or later. | Keep it in the plan, after the Classic waves. It is written blind; the code can land with CI green, but none of it can be confirmed without LE peripherals. |

---

## 4. Ordering into waves

Each wave can merge once CI is green. Tickets inside a wave are independent of each other. "Agent alone" means the change can be written and finished with no radio; "radio to confirm" means an agent can land it on green CI, but whether it works is unknown until someone runs it on hardware; "needs hardware" can't be written without a device.

**Wave 0: issue housekeeping (maintainer, no merges)**
- Post the E16-Bluetooth-Plan wiki page; update #412's decision record.
- Close #475, #203, #477, #478, #235, #479, #480, #481, #212, #214, #215, #482, #483, #484, #486. Strip the forbidden steps (upstream, markers, hardware criteria) from the rewritten bodies.
- Move #232 and #233 to E12. Settle Q1–Q7.

**Wave 1: foundations (agent alone, all parallel)**
- N1 virtual HID transport (nextbsd-kernel)
- N3 `IOUSBHostDevice` registry entries (nextbsd-kernel)
- N8 NgUbt `KEXT_MATCH=required` (kernel-extensions)
- #476 firmware in the NgUbt bundle (kernel-extensions; Q3)
- #485 `voss_bt.so` built from source (nextbsd-freebsd-compat)
- #206 `bluetoothd` skeleton, idle until a `ubt` match (userland)

**Wave 2: userland building blocks (agent alone)**
- N2 `IOHIDUserDevice` API (needs N1 in the kernel artifact)
- #204 `engine.h`
- #210 pairing store (Classic and LE keys, cached descriptors)

**Wave 3: the controller (agent; radio to confirm)**
- #207 adapter lifecycle, including the Q1 kext loads
- #202 firmware loaders on `IOUSBHostDevice` arrival (needs N3, #476, #206)

**Wave 4: Classic core (agent; radio to confirm)**
- #208 scan, #209 security manager, N4 SDP client, N5 SDP server

**Wave 5: links and profiles (agent; radio to confirm)**
- #213 connect and auto-reconnect, then N6 HID host
- #218 A2DP source (needs #485, #213, N4)

**Wave 6: completion (agent; radio to confirm, except N7)**
- #211 full CLI, #220 AVRCP into Hcons media keys, #219 A2DP sink (Q4)
- N7 strip the helpers (agent alone, once #209, N5 and N6 have merged)

**Wave 7: LE (agent; radio to confirm)**
- #205 LE engine, then #217 HOGP over N2
- #234 LE hardening: items 3–4 agent alone, items 1–2 radio to confirm

**Needs hardware (not schedulable for an agent)**
- #216 Magic Trackpad and Magic Mouse hidbus drivers: report formats come from the device.
- #232 and #233 Pi onboard radio (E12).
- #237 HFP, if not parked.

Summary of the split. Waves 1 and 2, plus N7 and items 3–4 of #234, can be finished by an agent with no radio, and they are fully meaningful without one. Waves 3–7 can be written and merged on green CI, but everything in them is unconfirmed until a radio is used. **[I]** The cheapest first hardware check after wave 3 is the T460s's Intel combo card: firmware loader → `ubt0` → `bluetooth status`. That exercises N3, #476, #202, #207 and Q1 in one pass. The maintainer could do it by hand, without it becoming a ticket gate.
