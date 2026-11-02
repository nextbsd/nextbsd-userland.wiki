# E16: Bluetooth — revised plan (Darwin shape)

Epic: [nextbsd/nextbsd#473](https://github.com/nextbsd/nextbsd/issues/473) · seed and decision record: [nextbsd/nextbsd#412](https://github.com/nextbsd/nextbsd/issues/412).

**Status: draft for maintainer review (2026-11-01).** No ticket has been edited, closed or filed. Wave 0 below runs after the open questions are settled.

This re-plan answers the maintainer's 2026-10-28 comment on #473: the plan moves to a Darwin shape, with no FreeBSD helper daemons, HID through a virtual-HID transport, and the kernel stack as kexts. Four read-only audits sit behind it:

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
            ├─ A2DP: runs virtual_oss / virtual_bt_speaker                     evdev ─▶ IOHIDDevice
            └─ firmware: iwmbtfw/rtlbtfw on IOUSBHostDevice arrival            (Transport=Bluetooth)
 bluetooth(8) CLI ── MIG ──▶ org.nextbsd.bluetooth          Gershwin later: IOBluetooth-shaped API
```

This is the shape macOS had up to macOS 11: the stack in the kernel, with policy in a root daemon. On current macOS, Bluetooth LE keyboards and mice are `IOHIDUserDevice`s created by a root daemon (BTLEServer), which is exactly the HID path here. Apple has never published Bluetooth source, so the code is ours and is designed against SDK headers and documentation ([Audit 2](E16-Audit-2-Darwin-Bluetooth) §0).

## What the audits found

- **NgUbt can already autoload.** Its kext has 24 USB personalities, and USB matching landed with nextbsd-kernel#329. What's left is a build guard (N8). One problem: the `0xFF/01/01` vendor-class personality has lost its vendor, so it matches too much.
- **The rest of the stack never loads.** NgUbt depends only on Netgraph, NgBluetooth and NgHCI. NgL2cap, NgBtsocket and NgSocket were loaded by devd and `rc.d/bluetooth` on FreeBSD, and nothing does it on NextBSD (Q1).
- **Firmware loaders can't be triggered.** A controller in bootloader mode has no driver, and the IORegistry publishes only devices with a driver attached. Publishing every USB device as an `IOUSBHostDevice` (N3) is the missing piece. launchd can't start a job on device arrival, so `bluetoothd` watches for the controller itself, the way wland watches its radio.
- **The HID path to X already exists.** Today evdev → IOHIDDevice (kernel#340) already maps `BUS_BLUETOOTH` to `Transport = Bluetooth`. The IOKit libudev ships, `rcpt_mask=6` is set, and kbdmux picks up hkbd before login. So #482 is answered and #483 is superseded. The one missing piece is the virtual-HID transport.
- **The transport starts as a character device.** The kernel has no IOKit user clients (`iokit_user_client_trap` is declared but not implemented, and there is no `IOServiceOpen`), so it begins as `/dev/hidresource`. Its calls map one-for-one to Darwin's six `IOHIDResourceDeviceUserClient` methods, and a libIOKit `IOHIDUserDevice` API sits on top. Attach must run on a taskqueue, because hkbd, hmt and bcm5974 issue synchronous get/set-report calls during attach, which would deadlock against `bluetoothd`. The device is root-only, and only a privileged creator may claim Transport Bluetooth ([Audit 3](E16-Audit-3-Virtual-HID-Prior-Art)).
- **The audio pieces are already in base** (virtual_oss, virtual_bt_speaker), except `voss_bt.so`, which upstream never builds. virtual_oss loads it from `/usr/local/lib` and virtual_bt_speaker from `/usr/lib`, so the speaker exits at startup today. One nextbsd-freebsd-compat patch fixes both. The pkg.FreeBSD.org route in #485 is ruled out. virtual_oss never exits when a headset drops; it retries and keeps paging the headset, so `bluetoothd` has to stop or retarget it ([Audit 4](E16-Audit-4-Audio-Firmware)).
- **AVRCP keys become HID media keys.** The AVRCP target creates a Consumer-page HID device, and Hcons autoloads on it. That replaces the `notify(3)` names in #220.
- **Several tickets break standing rules.** Some send work upstream (#215, #216, #234, #478). Some are test-only or add CI markers (#475, #480, #484, #486, `btemu` #203). Some are hand-verification runs (#477, #481).

## Decisions needed

| # | Question | Options | Recommendation |
|---|---|---|---|
| **Q1** | What loads NgL2cap, NgBtsocket and NgSocket? | (a) `bluetoothd` calls `KextManagerLoadKextWithIdentifier` when the first controller arrives. (b) Make them `OSBundleLibraries` of NgUbt, so one IOKit match loads the whole stack. | The audits split. Audit 1 prefers **(a)**: the API works, `kexts.sh` doesn't change, and the README already describes it. Audit 2 prefers **(b)**: it is closer to one Darwin family kext owning the stack, and the stack is up before any daemon runs. **My pick: (a)**, because (b) declares link dependencies that don't exist. |
| **Q2** | Is the virtual-HID transport compiled in or a kext? | (a) Compiled in from `src-overlay`. (b) `IOHIDUserDevice.kext`, loaded on request. | The audits split. Audit 1 says **(a)**: hid and hidbus are compiled in, and IOHIDFamily is always loaded on macOS. Audit 3 says **(b)**: HvHID.kext already ships a hidbus transport outside the kernel, and `hidbus_driver` is global, so no kernel patch is needed. That fits the rule that software kexts load on request. **My pick: (b)**, since the precedent exists. The cost is that CI never loads it. |
| **Q3** | Where does the Bluetooth firmware live? | (a) In `NgUbt.kext/Contents/Resources/firmware`, from the already-pinned linux-firmware (about 30 MiB before trimming to `ibt-*` and `rtl_bt`). (b) In `/usr/share/firmware/bluetooth`, fetched at image assembly as #476 says. | **(a)**: firmware ships with its driver, as IntelIwlwifi does, with nothing loose. Your call whether NgUbt's firmware is core or an optional package. |
| **Q4** | Does `bluetoothd` serve `sdpd`'s local protocol on `/var/run/sdp`? | (a) Yes, so `virtual_bt_speaker` and other libsdp registrants work unchanged. (b) No: `bluetoothd` registers every record, and #219 patches the speaker. | **(a)**: the speaker needs it, and it is a small, well-defined protocol. |
| **Q5** | Strip `hcsecd`, `bthidd`, `bthidcontrol` and `sdpd` from base (N7)? | Yes or no. | **Yes**, after #209, N5 and N6 land, so there is never a window with neither. Keep `hccontrol`, `l2ping`, `sdpcontrol`, `iwmbtfw`, `rtlbtfw`, `libbluetooth` and `libsdp`. |
| **Q6** | HFP/HSP microphone (kernel#237)? | Park, kernel spike, or full. | **Park the whole ticket in E12.** E16 ships A2DP and AVRCP only. |
| **Q7** | LE (#205, #217, #234) in this pass? | Yes, or later. | **Yes, as the last wave.** It is written without hardware and merges on green CI, but nothing in it is confirmed until someone uses LE peripherals. |

## Ticket changes (wave 0)

The full table with reasons is in [Audit 1](E16-Audit-1-Ticket-Rework) §1.

- **Keep, with small edits:**
  - userland#204 `engine.h`: HOGP feeds the transport, and the device record gains a cached HID descriptor.
  - userland#208 scan.
  - userland#213 connect and reconnect: takes on the HID reconnect model from #214.
- **Rewrite:** nextbsd#412, which gets a 10-28 decision record linking this page and is then closed.
  - **Hardware-related:**
    - #476 firmware → NgUbt bundle;
    - userland#202 firmware loaders → an IOKit match on `IOUSBHostDevice`.
  - **bluetoothd:**
    - #206 skeleton: idle until a `ubt` match, with no markers;
    - #207 adapter: IOKit match and Q1 loads instead of polling;
    - #209 security manager: no hcsecd coexistence;
    - #210 store: LTK, IRK and cached descriptors from the start;
    - #211 CLI: no sdpd/bthidd in its man pages.
  - **Audio:**
    - #485 `voss_bt.so` → nextbsd-freebsd-compat patch;
    - #218 A2DP source: stop or retarget virtual_oss on disconnect, and absorb #212's child supervisor;
    - #219 A2DP sink: Q4;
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
- **Move to E12 whole:** kernel#232 and #233 (the Pi onboard radio, needs hardware), and kernel#237 if Q6 says park.

### New tickets

| Id | Repo | Title |
|---|---|---|
| N1 | nextbsd-kernel or nextbsd-kernel-extensions (Q2) | Virtual-HID transport `/dev/hidresource`: IOHIDUserDevice-shaped hidbus devices created from userland. Attach on a taskqueue, root-only, about 800–1000 lines |
| N2 | nextbsd-userland (libIOKit) | `IOHIDUserDevice` API: `CreateWithProperties`, `HandleReport`, get/set-report callbacks, dispatch queue, cancel |
| N3 | nextbsd-kernel | IORegistry: publish every USB device as an `IOUSBHostDevice` with idVendor/idProduct, claimed or not |
| N4 | nextbsd-userland | bluetoothd SDP client: HID descriptor, PnP ID and audio/AVRCP classes into the store at pair time |
| N5 | nextbsd-userland | bluetoothd SDP server on PSM 1, plus the `/var/run/sdp` local protocol (Q4) |
| N6 | nextbsd-userland | bluetoothd Classic HID host: HIDP on PSM 0x11/0x13 into IOHIDUserDevice, working before login |
| N7 | nextbsd-freebsd-compat | Strip hcsecd, bthidd, bthidcontrol and sdpd from base (Q5) |
| N8 | nextbsd-kernel-extensions | NgUbt: `KEXT_CATEGORY=hwdriver`, `KEXT_MATCH=required`, fix the vendor-less `0xFF/01/01` personality, and (if Q1 = b) add the upper kexts as libraries |

## Waves

Each wave merges once existing CI passes. Tickets within a wave are independent. Nothing touches nextbsd-ci, and no ABI-changing kernel merge happens without the maintainer.

| Wave | Tickets | Hardware |
|---|---|---|
| 1. Foundations | N1, N3, N8, #476, #485, #206 | none needed |
| 2. Building blocks | N2, #204, #210 | none needed |
| 3. Controller | #207, #202 | radio to confirm |
| 4. Classic core | #208, #209, N4, N5 | radio to confirm |
| 5. Links and profiles | #213 → N6, #218 | radio to confirm |
| 6. Completion | #211, #220, #219, then N7 | radio to confirm (N7 none) |
| 7. LE | #205 → #217, #234 | radio to confirm |
| Not schedulable | #216 Magic devices, #232/#233 Pi radio, #237 HFP | needs a device |

Waves 1–2 are fully meaningful without a radio. Waves 3–7 can merge on green CI but stay unconfirmed until someone uses a radio. The cheapest first check after wave 3 is the ThinkPad T460s's Intel combo card: firmware loader → `ubt0` → `bluetooth status`. It is a hand check, not a ticket gate.

## Accepted debt (unchanged)

Link keys and LTKs are stored in plaintext in a 0600 file, separate from the 0644 policy plist. This is the same debt WLAN accepted, and the file is isolated for a future keychain.
