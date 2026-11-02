# Audit 04: Bluetooth audio, firmware and controller bring-up

> Audit for the [E16 Bluetooth plan](E16-Bluetooth-Plan), 2026-11-01. This is read-only research. Nothing was changed, commented on or triggered.

Angle: two areas the maintainer's 2026-10-28 direction on nextbsd/nextbsd#473 left in scope.

1. **Bluetooth audio**: virtual_oss's Bluetooth backend, A2DP source and sink, AVRCP and HFP. This covers nextbsd#485, nextbsd-userland#218, #219, #220, nextbsd-kernel#237 and nextbsd#486.
2. **Firmware and controller bring-up**: `iwmbtfw`/`rtlbtfw` on USB arrival without devd, and shipping the Intel and Realtek blobs. This covers nextbsd-userland#202 and nextbsd#476.

The audit works within the same direction:
- bluetoothd owns SDP, pairing and the HID host;
- no FreeBSD helper daemon is supervised;
- the stack ships as 7 kexts, and NgUbt autoloads by IOKit matching;
- cuse is compiled in, and nextbsd-kernel#236 is fixed (patch `0072`: kldload of a compiled-in module now returns `EEXIST`).

Sources were read at these revisions:

| Source | Revision | Local copy |
|---|---|---|
| FreeBSD `releng/15.1`: `usr.sbin/virtual_oss`, `lib/virtual_oss`, `lib/libsdp`, `usr.sbin/bluetooth/{iwmbtfw,rtlbtfw,sdpd}`, `sys/netgraph/bluetooth/drivers/ubt`, `sys/dev/usb/usb_device.c`, `sbin/devd` | `95719d8` | sparse clone |
| FreeBSD `sys/modules/netgraph/bluetooth/ubt/Makefile` | `releng/15.1` | GitHub API |
| `nextbsd/nextbsd` (`build.sh`, `pkglist.txt`, `tests/`, `PORTING.md`) | `main` `f5272ed` | shallow clone |
| `nextbsd/nextbsd-kernel` (`src-overlay/sys/dev/iokit/*`, `sys/sys/iocatalogue.h`, `config/NEXTBSD`, `patches/`) | `main` `586077d` | shallow clone |
| `nextbsd/nextbsd-kernel-extensions` (`NgUbt/`, `IntelIwlwifi/`, `tools/{kexts.sh,ko2kext.sh,kext-meta.py}`, `data/*.tsv`, `.github/workflows/build.yml`) | `main` `62e0303` | shallow clone |
| `nextbsd/nextbsd-userland` (`src/libIOKit`, `src/launchd`, `src/kext_tools/kextd`, `src/WLAN`) | `main` `ebbb2b7` | sparse clone |
| `nextbsd/nextbsd-freebsd-compat` (`README.md`, `patches/`, `scripts/superseded`, `.github/workflows/build.yml`) | `main` `fac031f` | shallow clone |
| `nextbsd/nextbsd-pkg`, `nextbsd/nextbsd-ports`, `nextbsd/nextbsd-overlays` | `68470f1`, `6201470`, `7df02e9` | shallow clones |
| `nextbsd-freebsd-compat` `continuous` release, `nextbsd-base-amd64.tar.gz` (file list only) | asset updated 2026-11-01T20:18Z | downloaded |
| `kernel-firmware/linux-firmware`, tag `20260519` (the `LINUX_FIRMWARE_TAG` nextbsd-kernel-extensions pins): `intel/ibt-*`, `rtl_bt/`, `LICENCE.ibt_firmware`, `LICENCE.rtlwifi_firmware.txt`, `WHENCE` | `d962a6a` | sparse blobless clone |
| Tickets: nextbsd#473 (and its 2026-10-28 comment), #476, #485, #486, #225; nextbsd-userland#202, #218, #219, #220; nextbsd-kernel#231, #236, #237, #329, #331 | as of 2026-11-01 | `gh` |
| Sibling audit: [E16 Audit 02, Darwin Bluetooth](E16-Audit-2-Darwin-Bluetooth) (host-verified macOS facts are cited from it) | 2026-11-01 | local |

Three labels are used throughout:

- **[V]** means verified in source or in a built artifact, with a path and line.
- **[D]** means documented but not verified in source. Apple's Bluetooth and Core Audio stacks are closed, so all macOS behaviour here is [D] unless Audit 02 verified it on a host. The source is named each time.
- **[I]** means inference or design judgement.

---

## 0. Findings that change the plan (read first)

1. **[V] virtual_oss, virtual_bt_speaker and the firmware loaders are already in NextBSD's base; only `voss_bt.so` is missing.**
   - The published `nextbsd-base-amd64.tar.gz` contains:
     - `/usr/sbin/virtual_oss`, `virtual_oss_cmd` and `virtual_bt_speaker`;
     - `/usr/lib/virtual_oss/voss_{null,oss}.so`;
     - `libsdp`, `libbluetooth` and `libcuse`;
     - `/usr/sbin/{sdpd,hcsecd,bthidd,hccontrol,iwmbtfw,rtlbtfw}`.
   - nextbsd-freebsd-compat runs a full `buildworld` with `MK_BLUETOOTH` at its default, and its strip lists do not touch any of these files.
   - `voss_bt.so` is absent because upstream `lib/virtual_oss/Makefile` builds only `SUBDIR+= null oss`.
   - virtual_oss is not in `/usr/local`, not in nextbsd-pkg and not in nextbsd-ports. nextbsd-ports carries only `graphics/{libdrm,mesa-dri,mesa-libs}`.
2. **[V] The two consumers look for `voss_bt.so` in different places.**
   - `virtual_oss` dlopens `/usr/local/lib/virtual_oss/voss_bt.so` (`usr.sbin/virtual_oss/virtual_oss/main.c:1650-1654, 1672, 1687`).
   - `virtual_bt_speaker` dlopens `/usr/lib/virtual_oss/voss_bt.so` (`virtual_bt_speaker/bt_speaker.c:490`) and calls `errx(1)` if the file is missing.
   - So nextbsd-userland#219's premise ("it does **not** need `voss_bt.so`") is wrong. The `virtual_bt_speaker` that ships today exits at startup.
   - Building `lib/virtual_oss/bt` in base installs to `${LIBDIR}/virtual_oss` = `/usr/lib/virtual_oss` (`lib/virtual_oss/Makefile.inc: SHLIBDIR=`). One nextbsd-freebsd-compat patch fixes both consumers:
     - add `SUBDIR.${MK_BLUETOOTH}+= bt`;
     - change the `bt` prefix at `main.c:1672/1687` from `/usr/local` to `/usr`.
3. **[V] #485's preferred route no longer exists.**
   - `pkglist.txt` is empty by policy: "nothing here is ever taken from pkg.FreeBSD.org" (nextbsd#545, nextbsd-kernel#376).
   - NextBSD has no FreeBSD repo config to install `audio/virtual_oss_bluetooth` from.
   - The fallback in #485 (build it in base) is the only route. Under the never-upstream rule it must be a nextbsd-freebsd-compat patch.
4. **[V] virtual_oss never exits when a Bluetooth sink goes away. It re-pages the headset every 2 seconds.**
   - When a backend `open()` fails, the main loop sets `need_delay`, sleeps 2 s and tries again, indefinitely (`virtual_oss/virtual_oss.c:264-271, 307-320`).
   - For the bt backend, each attempt is an outbound SDP connect followed by an L2CAP connect (`lib/virtual_oss/bt/bt.c:327, 497-513`). Each attempt pages the radio.
   - #218 assumes the opposite: "child exits non-zero, is retried with backoff".
   - bluetoothd must therefore stop the child, or retarget it to `/dev/null`, when the ACL link drops. Supervising it with restart-on-exit is not enough.
5. **[V] Neither A2DP path needs `sdpd`, `hcsecd` or `bthidd` as processes. Both need services that bluetoothd now owns.**
   - **Source (`voss_bt.so`).** It runs a **remote** SDP query (`sdp_open(&laddr, &raddr)`, `bt.c:327`) to find the peer's AVDTP PSM. No local SDP server is involved. Link-key and PIN requests during the L2CAP connect go to whichever process answers HCI security events. Today that is hcsecd; under the new plan it is bluetoothd's security manager.
   - **Sink (`virtual_bt_speaker`).** It registers an `AUDIO_SINK` record through `sdp_open_local()` (`bt_speaker.c:84-95`). That call connects to the `AF_UNIX` socket `/var/run/sdp` (`lib/libsdp/session.c:109-131`, `sdp.h:550`) and sends libsdp's private register, unregister and change PDUs `0x81`/`0x82`/`0x83` (`lib/libsdp/service.c:68, 132, 176`; served by `sdpd/server.c:450`).
     - If registration fails, it unwinds, sleeps 5 s and loops (`bt_speaker.c:501-535`). It never serves.
     - So bluetoothd's SDP server must accept that local protocol on `/var/run/sdp`, or `virtual_bt_speaker` needs a patch.
6. **[D] AVRCP in #220 has the absolute-volume roles backwards.**
   - In AVRCP 1.4+, the A2DP **source** is the controller (CT) for absolute volume. It sends `SetAbsoluteVolume` to the headset, which is the target (TG), and registers for `EVENT_VOLUME_CHANGED` to follow the headset's rocker.
   - The headset is the CT only for play, pause and track keys (PASSTHROUGH).
   - NextBSD as a source therefore needs a TG (category 1, for the keys) **and** a CT (category 2, for volume), not just a TG that "accepts `SetAbsoluteVolume`".
   - Source: Bluetooth SIG AVRCP 1.4/1.6 specification, absolute-volume sections. Not checked against a copy in this audit.
7. **[I] Under the new HID direction, AVRCP keys should leave bluetoothd as HID consumer-page usages, not as `notify(3)` names.**
   - The maintainer wants a kernel virtual-HID transport modelled on `IOHIDUserDevice` (see Audit 03).
   - bluetoothd can create one Consumer Control top-level collection per connected headset: usage page `0x0C`, with Play/Pause `0xCD`, Scan Next `0xB5`, Scan Previous `0xB6`, Stop `0xB7`, Volume Up `0xE9` and Volume Down `0xEA`.
   - hkbd/evdev then deliver these as ordinary media keys, as a USB keyboard's keys are delivered, and X already maps them to `XF86Audio*`.
   - This matches macOS, where headset buttons arrive as media keys [D, §1.2]. It also drops the "Gershwin sibling ticket" that #220 needs today.
8. **[V] A Bluetooth controller in bootloader mode is visible to the kernel matcher, but not to anything a userland helper can subscribe to.**
   - **Kernel.** Neither ng_ubt driver claims the device (`ng_ubt.c:431-442` ignores the Intel IDs; `ng_ubt_intel.c:193-270` returns `ENXIO` unless the operational firmware is running). The interface therefore reaches `device_nomatch`. `iocat_device_nomatch()` captures its VID, PID and class triple (`iokit_catalogue.c:1231-1255`). The only thing it does with them is ask kextd to load a bundle (`iocat_request_load`, `:490-506`).
   - **Registry.** The IORegistry publishes only attached newbus devices and virtual entries. It carries PCI IDs, not USB IDs (`iokit_registry.c:493-535`). The watch criteria are `name`/`class`/`driver`/`pci_*` only (`:780-800`).
   - **libIOKit.** It translates only `IOProviderClass`/`IOClass` and `IONameMatch` (`src/libIOKit/IOKitMatching.c:8-11`).
   - **launchd.** `HardwareMatch` is parsed and stored but never dispatched (`src/launchd/src/core.c:262-270, 6044-6077`).
   - So the IOKit half of #202 ("libIOKit `IOKitNotify`, the same registry subscription diskarbitrationd uses") cannot see the device today.
   - #202's other premise, "the in-kernel IOCatalogue matches PCI and FDT only", is stale. nextbsd-kernel#329 added USB personalities, and it closed on 2026-10-28.
   - The fix is a kernel ticket that publishes an `IOUSBHostDevice` registry entry for every USB device (§3.3). Audit 02 §5.1 recommends the same entry.
9. **[V] The firmware should not be "fetched at assembly like the Pi DTBs".**
   - The Pi DTBs are fetched at image build only because they go on the FAT firmware partition, "which no package can write" (`nextbsd/build.sh:724-727`).
   - Bluetooth firmware lives in the UFS root, so it belongs in a package.
   - nextbsd-kernel-extensions already has the right pipeline:
     - a pinned linux-firmware checkout (`LINUX_FIRMWARE_TAG: "20260519"`, `.github/workflows/build.yml:37-38`; `tools/kexts.sh:155-197`);
     - the licence copied beside the blobs;
     - firmware bundled into `Contents/Resources/firmware` (`tools/ko2kext.sh:88-103`), as `IntelIwlwifi` does (`IntelIwlwifi/kext.env:13`).
   - The tag holds `intel/ibt-*`, 88 files (29 MiB), and `rtl_bt/`, 34 files (1.5 MiB), together with `LICENCE.ibt_firmware` and `LICENCE.rtlwifi_firmware.txt`.
   - The Debian `.deb` route in #476 duplicates that pipeline with a second pin.
10. **[V] No `ng_ubt` detach step is needed before running a loader, and both loaders are idempotent.**
    - Both loaders call `libusb_kernel_driver_active(hdl, 0)`. If a driver (ng_ubt) is attached, they log "Firmware has already been downloaded" and exit 0 (`iwmbtfw/main.c:784-795`, `rtlbtfw/main.c:388-397`).
    - Running the loader on every arrival of a candidate device is therefore safe.
    - The kernel side already refuses to attach in bootloader mode (`ng_ubt_intel.c:33-37, 193-270`; `ng_ubt_rtl.c:220-252`).

---

## 1. How macOS does it

### 1.1 Audio

- **[V, host via Audit 02 §1.2] There is no separate Bluetooth audio daemon.** bluetoothd vends `com.apple.BTAudioHALPlugin.xpc`, and a Core Audio HAL plug-in loaded into `coreaudiod` talks to it.
  - A connected headset is an ordinary Core Audio device next to built-in output.
  - The plug-in owns sample transport. bluetoothd owns the link, AVDTP signalling and the codec negotiation. That split is inferred [I] from the service name.
- **[D] In the 10.x era**, Audit 02 lists `BluetoothAudioAgent` as the per-user agent (third-party sources). Either way, the audio *device* belongs to the audio system and the *connection* belongs to the Bluetooth daemon.
- **[D] Output switching** is an audio-system policy: Sound preferences, and the automatic switch to a newly connected headset. Bluetooth does not set it.

The NextBSD mapping that follows [I]:

| macOS | NextBSD today | Gap |
|---|---|---|
| `coreaudiod`, the system audio server | Nothing. No launchd job runs a system `virtual_oss` (none in nextbsd-userland or nextbsd-overlays [V]). Apps open `/dev/dsp` on the HDA/uaudio pcm directly. | The future audio epic. #218 calls it out of scope. |
| Bluetooth HAL plug-in, in-process in coreaudiod | `voss_bt.so`, in-process in `virtual_oss` (`dlopen`, `main.c:1650`) | Not built (§0.1) |
| bluetoothd's connection-to-plug-in handoff (`BTAudioHALPlugin.xpc`) | `virtual_oss_cmd <ctl> -P /dev/bluetooth/<addr>` retargets a running mixer live (`main.c:2205-2217`) | Usable as the interim seam |

Note that `/dev/bluetooth/<addr>` is not a device node. It is a string prefix that selects the backend (`main.c:1671, 1686`; `bt.c:375-390`). The address part is a BD_ADDR or a name from `/etc/bluetooth/hosts` (`bt_gethostbyname`). NextBSD ships no `/etc` from world (`installworld` only, per nextbsd-freebsd-compat's README), so bluetoothd must pass numeric addresses.

### 1.2 AVRCP → media keys

- **[D]** On macOS, headset play/pause/next arrive as the same media-key events as the keyboard's media keys. On 10.x, `rcd` (Remote Control Daemon) routed them to iTunes, later to the "Now Playing" app. Source: Apple support articles and the long-standing `rcd` launchd job. Not checked in source.
- **[D]** Headset volume and system volume are tied through AVRCP absolute volume (§0.6).
- **[I]** The NextBSD equivalent is the consumer-page virtual HID device in §0.7. Absolute volume maps onto the output gain of the `virtual_oss` instance that feeds the headset, and later onto the audio epic's device volume.

### 1.3 Firmware

- **[D] (Audit 02 §1.4)** Apple's own controllers keep firmware in ROM or flash. From macOS 12, controller bring-up is userland (`BlueTool`, a launchd daemon). Third-party in-kernel uploaders (BrcmPatchRAM) sequence themselves through `IOProbeScore`.
- **[D]** Userland reacts to device arrival through `IOServiceAddMatchingNotification` on `IOUSBHostDevice` with `idVendor`/`idProduct`. Every USB device has that nub in the registry whether or not a driver matched.
- **[I]** The Darwin shape for #202 is therefore a userland tool driven by an IOKit matching notification on the USB device nub. That is what #202 proposes, once the nub exists.

---

## 2. Bluetooth audio, in detail

### 2.1 The virtual_oss bt backend [V]

- **Build.** `lib/virtual_oss/bt/Makefile` builds `SHLIB_NAME= voss_bt.so` from `bt.c avdtp.c sbc_encode.c` with `LIBADD= bluetooth sdp`. AAC is compiled in only with `HAVE_LIBAV` (ffmpeg's `libavcodec`, from `/usr/local`).
  - SBC is the only codec without ffmpeg. `grep -ri ldac` over `lib/virtual_oss` and `usr.sbin/virtual_oss` finds nothing, so there is no LDAC or aptX.
- **Play (A2DP source).** `bt_play_open` calls `bt_open(..., SDP_SERVICE_CLASS_AUDIO_SINK, ...)`. It:
  1. queries the peer's SDP for the AVDTP PSM (`bt_query`, `:316-358`);
  2. opens the signalling L2CAP `SOCK_SEQPACKET` socket and connects (`:497-513`);
  3. runs AVDTP discover/config/open (`avdtpDiscoverAndConfig`, `avdtpOpen`);
  4. opens the media L2CAP channel (`:525-542`);
  5. encodes SBC (`bt_play_sbc_transfer`, `:771`).
- **Record (pull from an A2DP source).** `bt_rec_open` does the same against `SDP_SERVICE_CLASS_AUDIO_SOURCE` (`:616-629`).
- **Initiator only.** Both directions are initiator only: the backend always connects out and never listens.
  - [I] When a headset powers on and pages the host itself (most do), nothing in this backend answers on PSM `0x19`. bluetoothd must notice the incoming ACL link and then start or retarget `virtual_oss`.
- **Failure handling.** A missing `.so` is fatal (`errx`, `main.c:1655`), even on a live `virtual_oss_cmd -P` retarget, because the refresh dlopens on the control path (`main.c:2205-2217`).
  - #486 step 4 ("the daemon survives a bad BT target") is true only when the `.so` is present. When it is, the connection failure goes into the 2 s retry loop (§0.4).
- **cuse.** virtual_oss calls `kldload("cuse.ko")` and accepts `EEXIST` (`main.c:2554`). With cuse compiled in (`config/NEXTBSD`, nextbsd-kernel#343) and patch `0072`, that path is fine today [V].

### 2.2 virtual_bt_speaker (A2DP sink) [V]

- It listens on the AVDTP PSM on any local adapter (`bt_speaker.c:116-130`; the bind address is zero).
- It registers an `AUDIO_SINK` record over `/var/run/sdp` (§0.5). `-p` overrides the socket path.
- It handles the acceptor side through `avdtpACPHandlePacket`/`bt_receive`, which it **dlsyms from `voss_bt.so`** (`:490-498`), and writes PCM to an OSS device (`-d`).
- It is one long-running process that loops forever (`:500-535`).
- [I] **Conflict with #218.** If the A2DP sink is enabled while the machine is also an A2DP source, a headset that opens AVDTP to the host lands in `virtual_bt_speaker`, which is a sink, and the session fails. bluetoothd should own the decision of which role answers PSM `0x19`.
  - The simplest rule is that A5 runs only while no paired `AUDIO_SINK` device is connected.
  - The alternative is for bluetoothd to own the PSM `0x19` listener and hand accepted sockets over. That needs a patch to `virtual_bt_speaker`.

### 2.3 What A2DP actually needs from bluetoothd [I, built on the [V] facts above]

| Need | Source (#218) | Sink (#219) |
|---|---|---|
| Link keys, SSP and PIN answered during L2CAP connect | Yes (security manager, D4/#209) | Yes |
| Local SDP record | Not strictly. Some sinks that page the host browse its SDP for `AudioSource` `0x110A` before connecting [D, profile spec], so bluetoothd should publish it. | Yes, `AudioSink` `0x110B`, registered by `virtual_bt_speaker` through the `/var/run/sdp` protocol |
| Remote SDP browse to classify a device as `AUDIO_SINK`/`AUDIO_SOURCE` | Yes. bluetoothd's own SDP client, which voss repeats internally. | No |
| Class of Device (Audio, Rendering) and discoverable/connectable scan enable | No | Yes, or phones will not list the machine as a speaker |
| Starting, retargeting and stopping the mixer on ACL up and down | Yes, and it must stop the child on disconnect (§0.4) | Start or stop with the preference and the adapter |
| AVRCP | Yes, for the keys and absolute volume (§0.6, §0.7) | Optional (CT, so the machine can pause the phone) |
| `voss_bt.so` at `/usr/lib/virtual_oss` | Yes | Yes |

### 2.4 HFP/HSP (nextbsd-kernel#237)

The ticket's kernel analysis is consistent with `releng/15.1`. I spot-checked `ng_ubt.c` isoc alt selection and the absence of `Setup_Synchronous_Connection`.

- Under the new direction, the "regardless" item (connect the `sco` hook at stack bring-up) is part of bluetoothd's graph assembly, D2/#207.
- [I] HFP needs RFCOMM AT handling, eSCO in ng_hci and an SCO-to-cuse bridge. That is XL with no prior art, and it sits on an audio system that does not exist yet.
- The Darwin-shaped home for a headset microphone is the audio epic's device model, as an input device of the HAL. It does not belong in the Bluetooth epic.
- Recommendation: record the decision as **park**, file nothing further in E16, and close.

---

## 3. Firmware and controller bring-up, in detail

### 3.1 What FreeBSD 15.1 does [V]

| | `iwmbtfw` | `rtlbtfw` |
|---|---|---|
| IDs | VID `0x8087`, PIDs `0x07dc 0x0a2a 0x0aa7` (7260), `0x0a2b 0x0aaa 0x0025 0x0026 0x0029` (8260/8265 and AX200/AX201 class), `0x0032 0x0033 0x0035 0x0036` (9260/9560/AX210/AX211 class) (`main.c:72-87`). The same 12 are in `ng_ubt_intel.c:89-106` and the `ng_ubt.c:431-442` ignore list. | Any VID `0x0bda` device whose interface 0 is `e0/01/01` (`rtlbtfw.conf` first rule; `main.c:247`), plus about 40 OEM VID/PIDs (`main.c:67-118`; 41 `notify` blocks in the 365-line `.conf`). The kernel's `ubt_rtl_devs` (`ng_ubt_rtl.c:69+`) is the matching list. |
| devd trigger | `system USB`, `subsystem DEVICE`, `type ATTACH`, vendor and product | `system USB`, `subsystem INTERFACE` (generic rule) or `DEVICE` (OEM IDs) |
| Action | `/usr/sbin/iwmbtfw -d $cdev -f /usr/local/share/iwmbt-firmware` | `/usr/sbin/rtlbtfw -d $cdev -f /usr/local/share/rtlbt-firmware` |
| Default `-f` when omitted | `/usr/share/firmware/intel` (`main.c:50`) | `/usr/share/firmware/rtlbt` (`main.c:49`) |
| Already-loaded check | Exits 0 when ng_ubt is attached (`main.c:784-795`) or on per-generation checks (`:466, 546, 633`) | Exits 0 when ng_ubt is attached (`main.c:388-397`). Resets the device after upload (`:519`). |
| Size | 1,862 lines of C | 1,395 lines of C |

- `$cdev` is `ugenX.Y`. The loaders find the device by bus and address through libusb (`parse_ugen_name`).
- After upload the device resets and re-enumerates. Then `ng_ubt_intel`/`ng_ubt_rtl` probe succeeds, `ubtN` attaches, and the stock `sbin/devd/bluetooth.conf` would run `service bluetooth quietstart ubtN`.
- The three drivers are one module: `KMOD= ng_ubt`, `SRCS= ng_ubt.c ng_ubt_intel.c ng_ubt_rtl.c` (`sys/modules/netgraph/bluetooth/ubt/Makefile`), so they are one kext, `NgUbt`.
- Only `ubt_devs` exports PNP info (`ng_ubt.c:2059`). It includes the generic `e0/01/01` interface class (`:450-455`), which also covers Intel and Realtek bootloader-mode interfaces.
- The devd `ATTACH` events come from `usb_notify_addq("ATTACH"/"DETACH")` at device enumeration (`usb_device.c:2105, 2304`). They are independent of any driver attaching.

### 3.2 What NextBSD can see today [V]

| Layer | Bootloader-mode Intel or Realtek controller |
|---|---|
| IOCatalogue (kernel) | Interface reaches `device_nomatch`, and VID/PID/class are captured (`iokit_catalogue.c:1231-1255`). Once NgUbt has personalities it matches NgUbt by class and asks kextd to load it, which is harmless. NgUbt has `KEXT_MATCH=none` and `KEXT_PERSONALITIES=""` today (`NgUbt/kext.env`), so even that does not happen yet. |
| IORegistry | No entry: no driver attached, and no USB virtual entry exists |
| Matching notifications | Impossible: no USB ID criteria in the kernel or in libIOKit |
| launchd `HardwareMatch` | Parse-only |
| `/dev/devctl` | Still emitted, but no NextBSD consumer remains (nextbsd#225), and devd is forbidden |

### 3.3 Design options under IOKit

| Option | Shape | Verdict |
|---|---|---|
| **A. `IOUSBHostDevice` nub in the registry, and bluetoothd subscribes** | Kernel: on USB device enumeration and departure (the `usb_notify_addq` sites, via an eventhandler patch like `0068` for evdev), `ioreg_publish_virtual()` an `IOUSBHostDevice` entry under the `uhub` with `idVendor`, `idProduct`, `bcdDevice`, `locationID` and the ugen name, plus each interface's class triple. Add `usb_vendor`/`usb_product` to `struct ioreg_criteria`. libIOKit: map `idVendor`/`idProduct` in `IOKitMatching.c`. bluetoothd: `IOServiceAddMatchingNotification(kIOFirstMatchNotification, {IOProviderClass=IOUSBHostDevice, idVendor=0x8087})`, plus `0x0bda` and the OEM table, then `posix_spawn` the loader with `-d ugenX.Y` and a timeout. | **Recommended.** It is Darwin-faithful (§1.3). It reuses the virtual-entry machinery that `iokit_hid.c:313` already uses. The same nub is what a devd-free webcam service needs (rule "No devd, use IOKit"), so it is not Bluetooth-only. |
| B. A kext personality that launches a user-space helper | Darwin does this only with DriverKit dexts (`IOUserServer`), which are well past the launchd-842 and 10.9 baseline. NextBSD's matcher has exactly one action, "kextd loads bundle X" (`iocat_request_load`). | Reject. It needs a new kernel-to-launchd launch path for one use. |
| C. An in-kernel firmware loader (BrcmPatchRAM style), porting iwmbtfw/rtlbtfw into `ng_ubt_*` with `firmware(9)` and kext `Resources` | Around 3,200 lines of USB control-transfer sequencing (Intel secure-boot TLV, DDC) move into the kernel. The current probe already sends HCI commands from `probe`. | Reject for E16. It is a large kernel port of working userland tools, and the never-upstream rule means NextBSD would carry it alone. |
| D. launchd `LaunchEvents`/`com.apple.iokit.matching` starts a one-shot job | It needs launchd IOKit event plumbing that is not in the launchd-842 baseline here (`HardwareMatch` is iteration 1). | Not now. Revisit if launchd gains IOKit LaunchEvents. Option A does not preclude it. |
| E. Interim, no kernel change: bluetoothd enumerates with libusb at start, matches the tables and runs the loaders | It covers the common case, a laptop's internal Intel combo card present at boot, because the device sits in bootloader mode until loaded. It misses a Realtek dongle hot-plugged after boot. | **Acceptable as stage 1 of #202** if option A's kernel ticket lags. Re-scan when `ubtN` departs, because a firmware crash re-enters bootloader mode. |

[I] bluetoothd should own this, not a separate `org.nextbsd.btfw` job:
- the loaders are one-shot tools;
- bluetoothd needs the outcome to publish `firmware-failed`;
- Audit 02 §6.1 reaches the same conclusion.

After the reset, the operational controller attaches as `ubtN`. bluetoothd's normal adapter path (D2/#207) then sees it through the existing registry matching on the attached newbus node.

### 3.4 Where the firmware ships (#476)

- **[V] Precedent: firmware for a driver ships inside the driver kext**, in `NextBSD-kernel-extensions`, a core package. Wi-Fi firmware for the same Intel combo cards ships that way (`IntelIwlwifi`, `KEXT_FIRMWARE="intel/iwlwifi LICENCE.iwlwifi_firmware"`; nextbsd-pkg `README.md:116`).
- **[I] Recommendation: bundle it in `NgUbt.kext/Contents/Resources/firmware`** through `KEXT_FIRMWARE`. bluetoothd then passes `-f /System/Library/Extensions/NgUbt.kext/Contents/Resources/firmware`.
  - This keeps the firmware versioned with the driver that refuses to attach without it.
  - It is Darwin-shaped (kext `Resources`).
  - It respects "no loose files in kext tarballs".
  - Two tooling changes are needed:
    1. `KEXT_FIRMWARE` takes one directory today (`tools/kexts.sh:190-197`), and `intel/` holds far more than Bluetooth, so `kexts.sh` must accept a glob (`intel/ibt-*`) or a list of entries.
    2. Both licences must ship.
  - `ko2kext.sh` copies everything flat into one `firmware/` directory (`:93-101`). The `ibt-*` and `rtl*` names do not collide, and both loaders accept the same `-f` directory.
- **Size.** Bundling adds about 30.5 MiB to a core package on both arches.
  - Intel Bluetooth only ships on M.2 combo cards, so it is effectively amd64-only. `IntelIwlwifi` is `KEXT_ARCHES="amd64"`. The `ibt-*` half could be amd64-only, which needs a per-arch `KEXT_FIRMWARE`.
  - #476's trimming idea (keep only the `ibt-<variant>-<revision>` families the 12 PIDs can select) still applies.
- **Optional-base-package rule.** Under that rule, the alternative is an optional `NextBSD-bluetooth-firmware` package installed by name.
  - [I] Its cost: a live ISO on an Intel laptop has no Bluetooth until the user installs it, and the IntelIwlwifi precedent goes the other way.
  - This is a maintainer decision. The audit leans towards the kext `Resources`, trimmed, because it matches existing precedent.
- **Not** `/boot/firmware` (#392). Not image assembly (§0.9). Not Debian `.deb`s.

---

## 4. Per-ticket verdicts

| Ticket | Verdict | What changes |
|---|---|---|
| nextbsd#485 (A2) ship `voss_bt.so` | **Rewrite**, and move to nextbsd-freebsd-compat | Drop the pkglist route (§0.3). Add a `patches/` entry: `lib/virtual_oss/Makefile` `SUBDIR.${MK_BLUETOOTH}+= bt`, and `virtual_oss/main.c:1672,1687` prefix `/usr` (`sndio` stays `/usr/local`). This fixes both consumers (§0.2). SBC only; no `HAVE_LIBAV`. Strike the boot-VM acceptance item; acceptance is the file in the base tarball plus the existing CI. Never upstream. |
| nextbsd-userland#218 (A4) A2DP source | **Rewrite** | Drop the sdpd and hcsecd assumptions; pairing comes from #209, and SDP records and browsing from bluetoothd's SDP. On ACL down, kill the child or retarget to `/dev/null`, not restart-with-backoff (§0.4). Handle headset-initiated connects by starting the mixer from the ACL-up event (§2.1). Keep "standalone" as the only mode until an audio daemon exists; "cooperative" has nothing to cooperate with today. Pass numeric BD_ADDRs. Remove the boot-test unit-test acceptance item. |
| nextbsd-userland#219 (A5) A2DP sink | **Rewrite, low priority** | Correct the `voss_bt.so` dependency (§0.2; blocked by #485). Name the SDP prerequisite: bluetoothd serves libsdp's local register protocol on `/var/run/sdp` (§0.5), or `virtual_bt_speaker` gets a patch. Add Class of Device and discoverability. Add the PSM `0x19` role rule against #218 (§2.2). Drop the no-radio boot-test acceptance item. |
| nextbsd-userland#220 (A7) AVRCP | **Rewrite** | TG for PASSTHROUGH keys, delivered as a consumer-page device through the virtual HID transport (§0.7), and so dependent on that ticket rather than `notify(3)` plus a Gershwin sibling. CT for absolute volume (`SetAbsoluteVolume` out, `EVENT_VOLUME_CHANGED` in) (§0.6). SDP `0x110C`/`0x110E` records published by bluetoothd; the sdpd profile-table discussion goes. Drop the hex-fixture unit-test acceptance item. |
| nextbsd-kernel#237 (A6) HFP/HSP decision | **Close** with the decision "park" recorded on the epic | Move the "connect the `sco` hook" line into #207, or drop it. HFP belongs to the future audio epic (§2.4). |
| nextbsd#486 (A8) audio boot-test | **Close, won't do (test-only)** | The only gate is existing CI. #485's acceptance covers the shipped-file check by inspection. |
| nextbsd-userland#202 (K4) loaders on USB arrival | **Rewrite**, and block on a new kernel ticket | Correct the stale IOCatalogue claim (§0.8). Specify option A (§3.3): an `IOUSBHostDevice` matching notification, then `posix_spawn` the loader with `-d ugenX.Y -f <NgUbt Resources>`. Stage 1 may be option E (libusb scan at start and on `ubt` departure). No ng_ubt detach (§0.10). Keep the ID tables in one file with a re-diff note. Drop the "unit test that every PID is present" item. |
| nextbsd#476 (K3) firmware | **Rewrite**, and move to nextbsd-kernel-extensions | Ship from the pinned linux-firmware (`20260519`) as `NgUbt` `KEXT_FIRMWARE` (glob support; both licences; optionally amd64-only `ibt-*`; trimmed). Drop "fetched at assembly like the Pi DTBs" and the Debian `.deb`s (§0.9, §3.4). Core versus optional package is a maintainer call. |

New ticket implied, nextbsd-kernel plus a small libIOKit change:
- **Publish every USB device as an `IOUSBHostDevice` registry entry**, with `idVendor`/`idProduct`/`bcdDevice`/`locationID`/ugen properties.
- **Add USB ID matching criteria** in the kernel watch and in libIOKit's `IOKitMatching.c`.
- This is a prerequisite of #202. Audit 02 §5.1 recommends the same.
- Shape it like nextbsd-kernel#331, which published evdev nodes as virtual entries (patch `0068` plus `iokit_hid.c`).

Requirement to fold into the bluetoothd SDP ticket (Audit 01):
- bluetoothd's SDP server must accept libsdp's local `0x81`/`0x82`/`0x83` PDUs on `/var/run/sdp`, so that `virtual_bt_speaker` (and any other libsdp client) works unmodified.
- The alternative is a NextBSD patch to `virtual_bt_speaker`.

---

## 5. Risks

1. **The A2DP sink and source fight over PSM `0x19`** if both run (§2.2).
2. **A connection storm from an orphaned virtual_oss** if bluetoothd only reaps on exit (§0.4). A pairing prompt or page every 2 s also drains headset batteries.
3. **SBC only.** Users who expect AAC or LDAC quality will notice. Enabling AAC would pull ffmpeg into base, which conflicts with optional-package minimalism.
4. **Firmware size in a core package** (about 30 MiB) if it is not trimmed and not split by arch.
5. **Firmware-name drift.** iwmbtfw's file-naming logic (`iwmbt_fw.c:124-188`) must keep finding names in newer linux-firmware tags. A `LINUX_FIRMWARE_TAG` bump can silently drop a file iwmbtfw asks for. The kexts.sh step should check that each `ibt-*` family is still present.
6. **The base ships `sdpd`, `hcsecd` and `bthidd`, which the new plan never runs.** They are dead weight. Their presence also tempts a "just start sdpd" shortcut for #219. Whether to strip them is out of scope here (Audit 01).

## 6. Verification gaps

- Nothing was booted or run. The behaviour claims about virtual_oss retries, loader idempotence and nomatch capture come from reading `releng/15.1` and NextBSD source.
- The AVRCP role split (§0.6) and the "sinks browse the source's SDP" note are from my reading of Bluetooth SIG profiles, not from a spec copy checked here.
- The macOS audio and media-key facts are [D], except the `BTAudioHALPlugin.xpc` service, which Audit 02 saw on a macOS 27 host.
- I checked the arm64 base tarball only by symmetry; only the amd64 file list was downloaded.
- The 29 MiB and 1.5 MiB firmware sizes are for `linux-firmware` `20260519` before any trimming. I did not work out which `ibt-*` files the 12 PIDs can actually select.
- I did not check whether a USB nomatch fires once per interface on every re-probe (each `BUS_DRIVER_ADDED`). Option A hooks enumeration, not nomatch, so the nub would not depend on it.
