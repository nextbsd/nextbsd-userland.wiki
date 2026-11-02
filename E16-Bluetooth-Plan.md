# E16: Bluetooth — revised plan (Darwin shape)

Epic: [nextbsd/nextbsd#473](https://github.com/nextbsd/nextbsd/issues/473) · seed and decision record: [nextbsd/nextbsd#412](https://github.com/nextbsd/nextbsd/issues/412).

**Status: approved 2026-11-01; implementation under way.**

This re-plan answers the maintainer's 2026-10-28 comment on #473: the plan moves to a Darwin shape, with no FreeBSD helper daemons, HID through a virtual-HID transport, and the kernel stack as kexts. On 2026-11-01 the maintainer extended this: **every FreeBSD Bluetooth binary is stripped** (see [Bluetooth userland](#bluetooth-userland-bluetoothd-and-bluetooth8-only)). Four read-only audits sit behind it:

1. [Ticket rework against the 10-28 direction](E16-Audit-1-Ticket-Rework): a verdict per ticket, the new tickets, and the waves.
2. [How Darwin structures Bluetooth](E16-Audit-2-Darwin-Bluetooth): processes, kexts, the HID path, the pairing store and controller matching, mapped onto NextBSD.
3. [Prior art for userland-created HID devices](E16-Audit-3-Virtual-HID-Prior-Art): IOHIDUserDevice, Linux uhid, FreeBSD hidbus, and a design for NextBSD's transport.
4. [Audio and firmware](E16-Audit-4-Audio-Firmware): virtual_oss, A2DP and AVRCP, HFP, and the `iwmbtfw`/`rtlbtfw` loaders under IOKit.

## Shape

```
 USB adapter ──IOKit match──▶ NgUbt.kext (+ Netgraph, NgBluetooth, NgHCI)
                              NgL2cap, NgBtsocket, NgSocket  ◀── loaded for bluetoothd (Q1)
                                      │  raw HCI / L2CAP sockets
                                      ▼
 launchd ─▶ bluetoothd  (job org.nextbsd.bluetoothd, Mach service org.nextbsd.bluetooth)
            ├─ adapter lifecycle, power, State:/Bluetooth/Adapter
            ├─ security manager: link keys, PIN, SSP, LE SMP — one pairing store
            ├─ SDP server + SDP client (no sdpd)
            ├─ Classic HID host on PSM 0x11/0x13 ──┐
            ├─ LE engine: GAP, ATT/GATT, HOGP ─────┤──▶ /dev/hidresource ──▶ hidbus
            ├─ AVRCP target (keys as Consumer HID)─┘     (IOHIDUserDevice)    hkbd/hms/hmt/hcons
            ├─ A2DP source: runs virtual_oss with voss_bt.so                   evdev ─▶ IOHIDDevice
            ├─ A2DP sink: AVDTP + SBC decode in-process                        (Transport=Bluetooth)
            └─ firmware: Intel/Realtek download in-process on IOUSBHostDevice arrival
 bluetooth(8) CLI ── MIG ──▶ org.nextbsd.bluetooth          Gershwin later: IOBluetooth-shaped API
```

## Bluetooth userland: `bluetoothd` and `bluetooth(8)` only

`bluetoothd` and the `bluetooth(8)` CLI are the only Bluetooth programs on the system, as on macOS. Every FreeBSD Bluetooth binary is removed from base (N7), each one once its replacement has landed:

| FreeBSD binary | What replaces it |
|---|---|
| `hcsecd` | `bluetoothd` security manager (#209) |
| `sdpd` | `bluetoothd` SDP server (N5) |
| `bthidd`, `bthidcontrol` | `bluetoothd` HID host (N6) over the virtual-HID transport; SDP queries by N4 |
| `iwmbtfw`, `rtlbtfw` | `bluetoothd` firmware download, ported in-process (#202) |
| `ath3kfw`, `bcmfw` | none: Atheros AR3011 and Broadcom BCM2033, below the 2012 hardware baseline |
| `virtual_bt_speaker` | `bluetoothd` A2DP sink (#219) |
| `hccontrol`, `l2control`, `l2ping`, `sdpcontrol`, `bthost`, `btsockstat` | `bluetooth(8)` (#211) |
| `btpand`, `rfcomm_sppd`, `rfcomm_pppd` | none: PAN and serial-over-Bluetooth are out of scope |
| `bluetooth-config` | `bluetooth(8)` |
| rc.d `bluetooth`, `bthidd`, `hcsecd`, `sdpd`, `ubthidhci`; `/etc/bluetooth/*`; their man pages | launchd job `org.nextbsd.bluetoothd`; SCPreferences |

**What stays:**
- **The kernel stack**, as kexts. It is the engine, and Apple never published one.
- **`libbluetooth` and `libsdp`.** They are libraries, not programs. `voss_bt.so` links both (`LIBADD= bluetooth sdp`), and `bluetoothd` may use `libbluetooth`'s socket and address helpers.
- **`virtual_oss` and its `voss_bt.so` backend.** `virtual_oss` is NextBSD's base audio mixer, the role coreaudiod has on macOS; it isn't a Bluetooth helper.

Because nothing registers SDP records over `/var/run/sdp` any more, `bluetoothd` doesn't serve that local protocol. It registers its own records (PnP, A2DP sink, AVRCP target) in-process.

## Darwin precedent

This is the shape macOS had up to macOS 11: the stack in the kernel, with policy in a root daemon. On current macOS, Bluetooth LE keyboards and mice are `IOHIDUserDevice`s created by a root daemon (BTLEServer), which is exactly the HID path here. Apple has never published Bluetooth source, so the code is ours and is designed against SDK headers and documentation ([Audit 2](E16-Audit-2-Darwin-Bluetooth) §0).

## What the audits found

- **NgUbt can already autoload.** Its kext has 24 USB personalities, and USB matching landed with nextbsd-kernel#329. What's left is a build guard (N8). One problem: the `0xFF/01/01` vendor-class personality has lost its vendor, so it matches too much.
- **The rest of the stack never loads.** NgUbt depends only on Netgraph, NgBluetooth and NgHCI. NgL2cap, NgBtsocket and NgSocket were loaded by devd and `rc.d/bluetooth` on FreeBSD, and nothing does it on NextBSD (Q1).
- **Firmware loaders can't be triggered.** A controller in bootloader mode has no driver, and the IORegistry publishes only devices with a driver attached. Publishing every USB device as an `IOUSBHostDevice` (N3) is the missing piece. launchd can't start a job on device arrival, so `bluetoothd` watches for the controller itself, the way wland watches its radio.
- **The HID path to X already exists.** Today evdev → IOHIDDevice (kernel#340) already maps `BUS_BLUETOOTH` to `Transport = Bluetooth`. The IOKit libudev ships, `rcpt_mask=6` is set, and kbdmux picks up hkbd before login. So #482 is answered and #483 is superseded. The one missing piece is the virtual-HID transport.
- **The transport starts as a character device.** The kernel has no IOKit user clients (`iokit_user_client_trap` is declared but not implemented, and there is no `IOServiceOpen`), so it begins as `/dev/hidresource`. Its calls map one-for-one to Darwin's six `IOHIDResourceDeviceUserClient` methods, and a libIOKit `IOHIDUserDevice` API sits on top. Attach must run on a taskqueue, because hkbd, hmt and bcm5974 issue synchronous get/set-report calls during attach, which would deadlock against `bluetoothd`. The device is root-only, and only a privileged creator may claim Transport Bluetooth ([Audit 3](E16-Audit-3-Virtual-HID-Prior-Art)).
- **The audio pieces are already in base** (virtual_oss), except `voss_bt.so`, which upstream never builds. virtual_oss loads it from `/usr/local/lib`, so a nextbsd-freebsd-compat patch builds it and moves the path to `/usr/lib`. The pkg.FreeBSD.org route in #485 is ruled out. virtual_oss never exits when a headset drops; it retries and keeps paging the headset, so `bluetoothd` has to stop or retarget it ([Audit 4](E16-Audit-4-Audio-Firmware)).
- **AVRCP keys become HID media keys.** The AVRCP target creates a Consumer-page HID device, and Hcons autoloads on it. That replaces the `notify(3)` names in #220.
- **Several tickets break standing rules.** Some send work upstream (#215, #216, #234, #478). Some are test-only or add CI markers (#475, #480, #484, #486, `btemu` #203). Some are hand-verification runs (#477, #481).

## Decisions (settled 2026-11-01)

| # | Question | Decision |
|---|---|---|
| Q1 | What loads NgL2cap, NgBtsocket and NgSocket? | `bluetoothd` calls `KextManagerLoadKextWithIdentifier` when the first controller arrives. |
| Q2 | Virtual-HID transport compiled in or a kext? | `IOHIDUserDevice.kext` in nextbsd-kernel-extensions, loaded on request by `bluetoothd`, following HvHID. |
| Q3 | Where does the Bluetooth firmware live? | `NgUbt.kext/Contents/Resources/firmware`, from the pinned linux-firmware, trimmed to `ibt-*` and `rtl_bt`. Core, so a laptop's built-in controller works out of the box. |
| Q4 | HFP/HSP headset microphone? | **In E16**, after A2DP and AVRCP. A Bluetooth headset's microphone in a call (for example Jitsi in the browser) needs it. Kernel side is kernel#237, rewritten: wire the `sco` hook, fix `ng_ubt`'s voice alternate setting, add eSCO, as patch series on the NgHCI/NgUbt kexts. `bluetoothd` side is N9: the HFP Audio Gateway, with the microphone exposed through `virtual_oss`. CVSD narrowband first, then mSBC wideband. |
| Q5 | LE in this pass? | **Yes.** Most keyboards and mice since about 2018 are LE-only, so HOGP is needed for them to pair at all. |
| — | `/var/run/sdp` compatibility | None. Every FreeBSD Bluetooth binary is stripped. |

## Ticket changes

The full table with reasons is in [Audit 1](E16-Audit-1-Ticket-Rework) §1.

- **Keep, with small edits:**
  - userland#204 `engine.h`: HOGP feeds the transport, and the device record gains a cached HID descriptor.
  - userland#208 scan.
  - userland#213 connect and reconnect: takes on the HID reconnect model from #214.
- **Rewrite:** nextbsd#412, which gets a 10-28 decision record linking this page and is then closed.
  - **Hardware-related:**
    - #476 firmware → NgUbt bundle;
    - userland#202 firmware loaders → `bluetoothd` downloads Intel and Realtek firmware itself, porting the `iwmbtfw`/`rtlbtfw` protocol code in-process (BSD-licensed), triggered by an IOKit match on `IOUSBHostDevice`.
  - **bluetoothd:**
    - #206 skeleton: idle until a `ubt` match, with no markers;
    - #207 adapter: IOKit match and Q1 loads instead of polling;
    - #209 security manager: no hcsecd coexistence;
    - #210 store: LTK, IRK and cached descriptors from the start;
    - #211 CLI: no sdpd/bthidd in its man pages, and it absorbs the diagnostics the stripped tools gave (controller info, ping, remote SDP browse).
  - **Audio:**
    - #485 `voss_bt.so` → nextbsd-freebsd-compat patch;
    - #218 A2DP source: stop or retarget virtual_oss on disconnect, and absorb #212's child supervisor;
    - #219 A2DP sink → implemented in `bluetoothd` (AVDTP sink, SBC decode, playback through virtual_oss), replacing `virtual_bt_speaker`;
    - #220 AVRCP → Consumer HID.
  - **LE:**
    - #205 LE engine: clean-room;
    - #217 HOGP → implementation over the transport;
    - kernel#234 LE hardening: lands as a patch series on the NgHCI/NgL2cap kexts, with no upstreaming;
    - userland#216 Magic Mouse/Trackpad → kernel hidbus leaf drivers (`BUS_BLUETOOTH` IDs in bcm5974, plus a new Magic Mouse driver), needs hardware.
- **Close:**
  - **Test-only, won't do:** #475, #477, #478, #480, #481, #484, #486, userland#203.
  - **Superseded:**
    - userland#212 sdpd supervision → N5;
    - userland#214 bthidd.conf → N6;
    - userland#215 bthidd SIGHUP;
    - #483 uinput → N1/N6;
    - #479 plans-page fix → this page.
  - **Answered:** #482.
  - **Won't do:** kernel#235, the NimBLE tee-node spike.
- **Move to E12 whole:** kernel#232 and #233 (the Pi onboard radio, needs hardware).

### New tickets

| Id | Repo | Title |
|---|---|---|
| N1 | nextbsd-kernel-extensions | Virtual-HID transport `/dev/hidresource`: IOHIDUserDevice-shaped hidbus devices created from userland. Attach on a taskqueue, root-only, about 800–1000 lines |
| N2 | nextbsd-userland (libIOKit) | `IOHIDUserDevice` API: `CreateWithProperties`, `HandleReport`, get/set-report callbacks, dispatch queue, cancel |
| N3 | nextbsd-kernel | IORegistry: publish every USB device as an `IOUSBHostDevice` with idVendor/idProduct, claimed or not |
| N4 | nextbsd-userland | bluetoothd SDP client: HID descriptor, PnP ID and audio/AVRCP classes into the store at pair time |
| N5 | nextbsd-userland | bluetoothd SDP server on PSM 1, with its own records registered in-process |
| N6 | nextbsd-userland | bluetoothd Classic HID host: HIDP on PSM 0x11/0x13 into IOHIDUserDevice, working before login |
| N7 | nextbsd-freebsd-compat | Strip every FreeBSD Bluetooth binary, rc script, config and man page from base (the table above); keep `libbluetooth`, `libsdp`, `virtual_oss` and `voss_bt.so` |
| N9 | nextbsd-userland | bluetoothd HFP Audio Gateway: AT command layer, CVSD then mSBC, A2DP↔HFP switching, headset microphone as a `virtual_oss` input |
| N8 | nextbsd-kernel-extensions | NgUbt: `KEXT_CATEGORY=hwdriver`, `KEXT_MATCH=required`, fix the vendor-less `0xFF/01/01` personality, and (if Q1 = b) add the upper kexts as libraries |

## Execution order

No waves. Each PR merges as soon as existing CI passes, and the next one that depends on it starts straight away. Tracks in different repos run side by side. Order is HID first (keyboard and mouse, Classic and LE), then audio. Nothing touches nextbsd-ci, and no change to an existing kernel struct or SDK header merges without the maintainer.

| Track | Order |
|---|---|
| nextbsd-kernel | N3 `IOUSBHostDevice` entries |
| nextbsd-kernel-extensions | N8 NgUbt hardware-kext guard + #476 firmware in NgUbt → N1 `IOHIDUserDevice.kext` → #234 LE hardening → kernel#237 SCO/eSCO |
| nextbsd-freebsd-compat | #485 `voss_bt.so` → (last) N7 strip every FreeBSD Bluetooth binary |
| nextbsd-userland: libIOKit | N2 `IOHIDUserDevice` API |
| nextbsd-userland: `bluetoothd` | #206 skeleton → #204 engine → #210 store → #207 adapter → #202 firmware → #209 security → #208 scan → N4 SDP client → N5 SDP server → #213 connect → N6 Classic HID host → #205 LE engine → #217 HOGP → #211 full CLI → #218 A2DP source → #220 AVRCP → #219 A2DP sink → N9 HFP gateway |

When everything has merged, the full chain runs once (freebsd-src sync-fork `force`, then nvidia), and the maintainer rebuilds nextbsd-pkg and tests on a ThinkPad T460s (Intel 8260 combo card) with a Logitech keyboard and mouse and Beats Studio headphones.

**Not scheduled** (needs a device to write): #216 Apple Magic Mouse/Trackpad leaf drivers; #232/#233 Pi onboard radio (E12).

## Accepted debt (unchanged)

Link keys and LTKs are stored in plaintext in a 0600 file, separate from the 0644 policy plist. This is the same debt WLAN accepted, and the file is isolated for a future keychain.
