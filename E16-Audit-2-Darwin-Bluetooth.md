# Audit 02: how Darwin structures Bluetooth, and how it maps onto NextBSD

> Audit for the [E16 Bluetooth plan](E16-Bluetooth-Plan), 2026-11-01. This is read-only research. Nothing was changed, commented on or triggered.

Angle: the process and kext layout of Bluetooth on macOS across eras, how a Bluetooth keyboard becomes an HID device, where pairing keys live, and how the controller is matched. Each piece is then mapped onto what NextBSD has today: the in-kernel IORegistry and IOCatalogue, the E21 Bluetooth kexts, and the wland template. The audit ends with a recommended split between bluetoothd and the kernel. It works within the maintainer's 2026-10-28 direction on nextbsd/nextbsd#473: bluetoothd owns SDP, pairing and the HID host; HID goes through a kernel virtual-HID transport modelled on IOHIDUserDevice; the netgraph stack ships as 7 kexts, and NgUbt autoloads by IOKit matching.

Sources were read at these revisions:

| Source | Revision | Local copy |
|---|---|---|
| `nextbsd/nextbsd-kernel` (`src-overlay/sys/dev/iokit/*`, `sys/sys/ioregistry.h`, `iocatalogue.h`, `config/NEXTBSD`, `patches/`) | `main` `586077d` (2026-11-01) | shallow clone |
| `nextbsd/nextbsd-kernel-extensions` (`Ng*/kext.env`, `Netgraph/`, `Wlan/`, `tools/kexts.sh`, `tools/kext-meta.py`, `data/*.tsv`) | `main` `62e0303` (2026-11-01) | shallow clone |
| `nextbsd-kernel-extensions` `continuous` release, `freebsd-kexts-arm64.tar.gz` (the built `Ng*.kext/Contents/Info.plist`) | asset updated 2026-11-01T20:10Z | downloaded |
| `nextbsd/nextbsd-userland` (`src/WLAN`, `src/libIOKit`, `overlay/System/Library/LaunchDaemons`) | `main` `ebbb2b7` (2026-11-01) | sparse clone |
| FreeBSD `releng/15.1` (`sys/netgraph/bluetooth`, `sys/netgraph/ng_socket.c`, `sys/modules/netgraph/bluetooth`, `usr.sbin/bluetooth`, `sbin/devd`, `libexec/rc/rc.d/bluetooth`) | `releng/15.1` `95719d8` | sparse clone |
| Apple `IOHIDFamily` (`IOHIDUserDevice`, `IOHIDResourceUserClient.h`, `IOHIDEventService.cpp`, `IOHIDKeys.h`) | `IOHIDFamily-2238.100.59` | shallow clone |
| Apple `distribution-macOS` (all 166 release tags, project lists) | all tags, 10.0 through current | blobless clone |
| macOS SDK headers: `IOBluetooth.framework`, `CoreBluetooth.framework`, `Kernel.framework/Headers/IOKit/bluetooth` | `MacOSX27.0.sdk` (Command Line Tools) | local |
| A running Mac: launchd plists, kext `Info.plist`s, `ioreg`, `scutil`, NVRAM variable names | macOS 27.0.1 (26A434), xnu-13432.1.9, Apple silicon | local, read-only |
| Third-party documentation (BrcmPatchRAM README, link-key migration guides, Velociraptor artifact, Jamf/Hexnode `ControllerPowerState` scripts) | fetched 2026-11-01 | web |

Three labels are used throughout:

- **[V]** means verified. Either it was read in source (path and line given) or it was observed on the running macOS 27 host (marked "host"). Host observations are facts about that one system, not about every release.
- **[D]** means documented but not verified in source. This covers Apple headers and docs, plus named third-party reverse-engineering or sysadmin documentation; the source is named each time.
- **[I]** means inference or design judgement.

---

## 0. Findings that change the plan (read first)

1. **[V] NgUbt already carries IOKit personalities and can autoload today. Nothing else in the Bluetooth stack loads with it.**
   - The built `NgUbt.kext` (continuous release, arm64) has 24 personalities: 22 `IOUSBHostDevice` vendor/product pairs and 2 `IOUSBHostInterface` class triples, `0xE0/0x01/0x01` and `0xFF/0x01/0x01`. They are generated from `USB_PNP_HOST_INFO(ubt_devs)` (`ng_ubt.c:2059`) by `tools/kext-meta.py:175-186`, even though `NgUbt/kext.env` says `KEXT_MATCH=none`.
   - The in-kernel matcher handles both provider classes (`iokit_catalogue.c:578-583`, `:1231-1255`; nextbsd-kernel#329 closed 2026-10-28). The autoload half of the decision is therefore done in code; it is not yet boot-verified.
   - **But `OSBundleLibraries` is only `Netgraph`, `NgBluetooth` and `NgHCI`** (from `MODULE_DEPEND`, `ng_ubt.c:2055-2058`). Matching an adapter loads no `NgL2cap`, `NgBtsocket` or `NgSocket`.
   - On FreeBSD those three came from devd running `service bluetooth start ubt0` (`sbin/devd/bluetooth.conf:1-9`; `required_modules="ng_bluetooth ng_hci ng_l2cap ng_btsocket"`, `rc.d/bluetooth:39`). `ngctl mkpeer … l2cap` would also have autoloaded `ng_l2cap` through `kern_kldload("ng_%s")` (`ng_socket.c:291-293`).
   - On NextBSD neither path exists. There is no devd, and the kernel never loads modules by name (E21 D9 revised, nextbsd-kernel#52 closing comment). Section 5.2 gives the fix.
2. **[V] The 0xFF/0x01/0x01 personality is over-broad.** FreeBSD pairs that triple with a vendor (Broadcom, Apple, Foxconn; `ng_ubt.c:461-477`). `kext-meta.py:180-186` drops the vendor when a class flag is present, so any vendor-specific RF interface with that triple loads NgUbt. The kext is then refused by `ubt_probe`, so this is harmless but wasteful. It is a small generator fix (emit `idVendor` alongside the class keys; Darwin's `IOUSBHostInterface` matching allows both).
3. **[V] Firmware loading has no IOKit trigger today, and the registry cannot express one.**
   - Intel and some Realtek/MediaTek controllers boot in a bootloader mode that `ng_ubt` deliberately ignores (`ubt_ignore_devs`, `ng_ubt.c:392-447`). Nothing attaches until `iwmbtfw`/`rtlbtfw` loads firmware over ugen. FreeBSD triggers this from devd by USB vendor/product (`usr.sbin/bluetooth/iwmbtfw/iwmbtfw.conf`).
   - The NextBSD IORegistry publishes newbus nodes with name, devclass, driver, path and **PCI** ids only (`iokit_registry.c:516-540`; criteria `ioregistry.h:44-53`). It has no `IOUSBHostDevice` entries and no `idVendor`/`idProduct`, so bluetoothd cannot `IOServiceAddMatchingNotification` for an unclaimed 8087:0032.
   - nextbsd-userland#202 (still open) needs a kernel prerequisite: publish USB devices as `IOUSBHostDevice` with `idVendor`, `idProduct`, `bcdDevice`, `locationID` and the ugen node. That is the Darwin-shaped way to find them.
4. **[V, host] Modern macOS is two Darwin shapes, not one, and NextBSD's decision matches the older one.**
   - On macOS 27, `IOBluetoothFamily.kext` has no transport plug-ins. Its only driver personality is a singleton `IOBluetoothHCIController` on `IOResources`. For Apple's USB Bluetooth controllers it only merges `UsbUserClientEntitlementRequired = com.apple.bluetooth.control` onto the `IOUSBHostDevice`, meaning a userland process with that entitlement drives the USB device directly.
   - A third-party source documents that macOS 12 moved parts of the Bluetooth stack "from kernel-space to user-space" (BrcmPatchRAM README) [D].
   - Up to macOS 11 the HCI transport and L2CAP lived in the kernel (`IOBluetoothFamily` plus `IOBluetoothHostController*Transport` kexts) [D].
   - The 2026-10-28 decision (netgraph in the kernel, NgUbt matched by IOKit) is the ≤ 11 Darwin shape. It is a legitimate Darwin shape and should not be reopened, but the plan should say which era it models so later reviews do not mistake it for a deviation.
5. **[V, host] On current macOS, Bluetooth HID devices are `IOHIDUserDevice`s created by a userland daemon. This confirms the virtual-HID direction.**
   - On the host, a Bluetooth LE keyboard and mouse appear as `IOHIDResource → IOHIDResourceDeviceUserClient → IOHIDUserDevice → IOHIDInterface → AppleUserHIDEventDriver`. The user client's creator is `pid 691, BTLEServer` (root), and `Transport = "Bluetooth Low Energy"`.
   - IOHIDFamily's own source says so too: "bluetooth does not set the kIOHIDSupportsIOFastPathKey on the user device" (`IOHIDEventService.cpp:259-262`).
   - Classic HID still has an in-kernel driver: `IOBluetoothHIDDriver : public IOHIDDevice` holds the control and interrupt `IOBluetoothL2CAPChannel`s (`Kernel.framework/…/IOBluetoothHIDDriver.h:38,47-48`) and matches `IOBluetoothL2CAPChannel` with `PSM = 17` (host kext personality).
   - NextBSD's plan, where bluetoothd runs L2CAP PSM 17/19 (Classic) and HOGP (LE) in userland and feeds a kernel virtual-HID transport, matches the modern LE path for both. **[I]** That is the right call, because one HID path is simpler than two.
6. **[V] Most of the HID downstream already exists.**
   - `iokit_hid.c` publishes every evdev node as an `IOHIDDevice` and already maps `BUS_BLUETOOTH` to `Transport = "Bluetooth"` (`iokit_hid.c:221-232, 288-307`).
   - The IOCatalogue matches `hidbus` children by HID vendor/product and usage (`iokit_catalogue.c:1256-1262`, `IOCAT_PROVIDER_IOHIDDEVICE`/`IOHIDUSAGE`).
   - `hkbd`, `hms`, `hmt` and `iichid` are compiled in (`config/NEXTBSD:242-274`).
   - The only missing piece is the transport itself: a hidbus parent whose report I/O is a character device that bluetoothd drives. FreeBSD 15.1 has no such thing. `vkbd` is keyboard-only and is dropped (`data/not-converted.tsv:643`), and `uinput` is evdev-level, which bypasses hidbus and the HID drivers.
7. **[V, host] Darwin does publish Bluetooth power in SCDynamicStore, and announces Bluetooth through launchd events and notifications.** On the host, `scutil` shows a key `com.apple.MobileBluetooth` with `Powered`, and `com.apple.bluetoothd.plist` declares `PublishesEvents` `com.apple.bluetooth.connections` and `com.apple.bluetooth.discovery`. The existing plan's `State:/Bluetooth/Adapter` and `State:/Bluetooth/Device` keys (nextbsd-userland#207, #213) are therefore Darwin-consistent in kind. Section 6.4 suggests the names.
8. **[V] No Apple Bluetooth source was ever published.** None of the 166 tags of `apple-oss-distributions/distribution-macOS` (10.0 to current) contains a Bluetooth project, while every one carries `IOHIDFamily`. `opensource.apple.com/source/IOBluetoothFamily/` and `/tarballs/IOBluetoothFamily/` return 404. The only Apple-published Bluetooth code artefacts are SDK headers: `IOBluetooth.framework`, `CoreBluetooth.framework`, and `Kernel.framework/Headers/IOKit/bluetooth/{Bluetooth.h, BluetoothAssignedNumbers.h, IOBluetoothHIDDriver.h, IOBluetoothHIDDriverTypes.h, IOBluetoothTypes.h}`. Everything bluetoothd does is NextBSD-original, as wland is.

---

## 1. How macOS lays out Bluetooth

### 1.1 Eras

| Era | Kernel | System daemon | Per-user / helpers | Pairing keys |
|---|---|---|---|---|
| 10.2 – 10.12 | `IOBluetoothFamily.kext` with transport plug-ins (USB, UART, later PCIe), `IOBluetoothHIDDriver.kext` [D] | `/usr/sbin/blued`, job `com.apple.blued` [D: Apple Discussions thread 2619301; launchctl recipes] | `BluetoothUIServer`, `BluetoothAudioAgent` [D] | `/private/var/root/Library/Preferences/blued.plist`, key `LinkKeys` [D: Soorma07 README, "up to Sierra"] |
| 10.13 – 11 | same family, plus `BroadcomBluetoothHostControllerUSBTransport` [D: BrcmPatchRAM README] | `/usr/sbin/bluetoothd`, job `com.apple.bluetoothd` [D] | as above | `/private/var/root/Library/Preferences/com.apple.bluetoothd.plist`, `LinkKeys` [D: Soorma07 README, BT-LinkkeySync #18] |
| 12 – 15 | parts of the stack moved to userland; `BlueToolFixup` needed for non-Apple USB controllers [D: BrcmPatchRAM] | `bluetoothd`, plus `BTLEServer` (LE profiles, ported from iOS's MobileBluetooth stack) [I] | `bluetoothuserd` (LaunchAgent) | System keychain items named `MobileBluetooth` holding `LinkKey` [D: Matebook-X-Pro wiki]; device database under `/Library/Bluetooth` (`…/com.apple.MobileBluetooth.devices.plist`) [D: Velociraptor] |
| 27 (host) | `IOBluetoothFamily.kext` 9.0.0 with no plug-ins; one `IOBluetoothHCIController` on `IOResources`; `IOBluetoothHIDDriver.kext`; on Apple silicon the controller sits behind `AppleConvergedIPCOLYBTControl`/`AppleBTM` [V, host] | `bluetoothd`, `BTLEServer`, `BlueTool` (all root) [V, host] | `bluetoothuserd`, `BTLEServerAgent`, `BluetoothUIServer`, `com.apple.btsa` (agents) [V, host] | `/Library/Bluetooth` exists and is SIP-protected; `/Library/Preferences/com.apple.Bluetooth.plist` holds only policy keys [V, host] |

iOS's `BTServer` is the ancestor of macOS's `BTLEServer` and of the `MobileBluetooth` naming. macOS never shipped a process called `BTServer`; it ships `BTServer.le` (job label) / `BTLEServer` (binary) [V, host for the names; I for the lineage].

### 1.2 launchd jobs and Mach services on the host [V, host]

| Job (plist) | Binary | Runs as | Mach services (abridged) | Notes |
|---|---|---|---|---|
| `com.apple.bluetoothd` (LaunchDaemons) | `/usr/sbin/bluetoothd` | root | `com.apple.server.bluetooth`, `com.apple.server.bluetooth.classic.xpc`, `.general.xpc`, `.le.att.xpc`, `.le.pipe.xpc`, `com.apple.bluetooth.xpc`, `com.apple.BTAudioHALPlugin.xpc`, `com.apple.bluetooth.BTPacketLogger` | `RunAtLoad`, `KeepAlive{SuccessfulExit=false}`, `PublishesEvents` `com.apple.bluetooth.connections`/`.discovery` |
| `com.apple.BTServer.le` (LaunchDaemons) | `/usr/sbin/BTLEServer` | root | `com.apple.BTServer.le`, `com.apple.BTLEAudioController.xpc` | Creates the LE HID `IOHIDUserDevice`s (§2) |
| `com.apple.BlueTool` (LaunchDaemons) | `/usr/sbin/BlueTool -R` | root | `com.apple.BlueTool` | Controller bring-up and firmware tool. A third-party report says it checks `/etc/bluetool/SkipBluetoothAutomaticFirmwareUpdate` [D, low confidence] |
| `com.apple.bluetoothuserd` (LaunchAgents) | `/usr/libexec/bluetoothuserd` | user | `com.apple.bluetoothuser.xpc` | iCloud/KVS device sync; launched on notify `com.apple.bluetooth.daemonStarted` |
| `com.apple.BTServer.le.agent` (LaunchAgents) | `/usr/sbin/BTLEServerAgent` | user | `com.apple.BTServer.le.agent` | |
| `com.apple.bluetoothUIServer` (LaunchAgents) | `BluetoothUIServer.app` | user | `com.apple.bluetoothUIServer` | Pairing prompts. The daemon asks the console user's agent to show them |
| `com.apple.hidd` | `/usr/libexec/hidd` | `_hidd` | | Its entitlements include `com.apple.bluetooth.system` (`IOHIDFamily/hidd/hidd-Entitlements.plist:33-35`) [V] |

Audio does not go through a separate system daemon. bluetoothd vends `com.apple.BTAudioHALPlugin.xpc`, and a CoreAudio HAL plug-in in `coreaudiod` connects to it [V, host for the service; I for the consumer].

### 1.3 Frameworks (API surface) [D, SDK headers]

- **`IOBluetooth.framework`** (Classic, plus host-controller access), Objective-C:
  - `IOBluetoothHostController`: `+defaultController`, `powerState`, `addressAsString` (`IOBluetoothHostController.h:53-87`).
  - `IOBluetoothDeviceInquiry`: `-start`, `-stop`, `-foundDevices`, `setSearchCriteria:`, and delegate callbacks `deviceInquiryDeviceFound:` etc. (`IOBluetoothDeviceInquiry.h:79-217`).
  - `IOBluetoothDevicePair`: `+pairWithDevice:`, `-start`, `replyPINCode:`, `replyUserConfirmation:`. Its delegate gets `devicePairingPINCodeRequest:`, `devicePairingUserConfirmationRequest:numericValue:`, `devicePairingUserPasskeyNotification:passkey:` and `devicePairingFinished:error:` (`IOBluetoothDevicePair.h:16-207`).
  - `IOBluetoothDevice`: `+pairedDevices` ("currently NOT stored per user, so this is all devices paired by any user", `IOBluetoothDevice.h:872-882`), `openConnection…`, `performSDPQuery:`, `openL2CAPChannelSync:withPSM:delegate:` and `+registerForConnectNotifications:selector:`.
  - SDP: `IOBluetoothSDPServiceRecord`, `IOBluetoothSDPServiceAttribute`, `IOBluetoothSDPDataElement`, `IOBluetoothSDPUUID`.
  - Channels: `IOBluetoothL2CAPChannel`, `IOBluetoothRFCOMMChannel`; OBEX; HandsFree.
  - The C API `IOBluetoothUserLib.h` is largely deprecated since 10.6/10.9.
  - Every call is a client of bluetoothd. Apps never touch HCI.
- **`CoreBluetooth.framework`** (LE): `CBCentralManager`, `CBPeripheral`, `CBService`, `CBCharacteristic`, `CBDescriptor`, `CBPeripheralManager`, `CBL2CAPChannel`, `CBUUID`. It talks to bluetoothd's `com.apple.server.bluetooth.le.*` services [I from service names].
- **`IOBluetoothUI.framework`**: device selector and pairing panels. It is the Gershwin-level equivalent of a preference pane.

### 1.4 How the controller is matched

- **[D] ≤ 11, USB.** Transport kexts matched `IOUSBHostInterface`/`IOUSBDevice` on class `0xE0/0x01/0x01` (Wireless / RF / Bluetooth), plus vendor-specific personalities such as Broadcom's `0xFF/0x01/0x01` through `BroadcomBluetoothHostControllerUSBTransport`. The transport then registered with the family. BrcmPatchRAM's injector deliberately sets "a slightly lower `IOProbeScore`" so Apple's Broadcom transport probes only after its firmware upload, which shows that matching order is the firmware sequencing mechanism.
- **[D] Firmware.** Apple's own Broadcom controllers boot with firmware in ROM or flash. Apple never shipped a RAM-patch uploader for third-party dongles ("not supported out of the box", BrcmPatchRAM). From 12 on, firmware and bring-up are userland: `BlueTool` is a launchd daemon. Darwin therefore has a userland firmware loader driven by device presence, which is the shape nextbsd-userland#202 wants.
- **[V, host] macOS 27.** `IOBluetoothHCIController` matches `IOResources` (`IOResourceMatch = IOKit`), so it is a singleton that exists with or without a radio. Apple USB Bluetooth devices (`idVendor 1452`, products `0x820C…0x8296`) get `IOProviderMergeProperties {UsbUserClientEntitlementRequired = com.apple.bluetooth.control}`, which means userland (bluetoothd) opens the USB device.
- **[V, host] NVRAM.** The host has `bluetoothInternalControllerInfo`, `BluetoothInfo`, `BluetoothUHEDevices` and `bluetoothExternalDongleFailed`. **[I]** `BluetoothUHEDevices` is the list of devices for Broadcom "USB HID emulation" (HID proxy), the mode in which the controller presents paired keyboards to firmware as USB HID before the OS runs. That is how Intel Macs supported a Bluetooth keyboard at the boot picker and FileVault unlock. FreeBSD's `ubthidhci` rc knob is the inverse switch (proxy to HCI).

---

## 2. Bluetooth HID on Darwin

- **[V] In-kernel Classic HID (all eras, still shipping).** `IOBluetoothHIDDriver` is an `IOHIDDevice` subclass (`IOBluetoothHIDDriver.h:38`). Its provider is an `IOBluetoothL2CAPChannel`, matched by `PSM = 17` (HID Control), with per-device quirk personalities (`SuppressSetProtocol` for some mice) and a gamepad subclass [V, host personality].
  - It opens the interrupt channel (PSM 19) itself (`interruptChannelOpeningWL`, `:236`) and implements `getReport`/`setReport` over HIDP handshakes (`:194-210`).
  - The `IOHIDDevice` it publishes is matched by the generic HID event driver like any USB keyboard.
- **[V, host] Userland LE HID (12+, and the only path observed on the host).** BTLEServer (root) opens `IOHIDResourceDeviceUserClient` and creates one `IOHIDUserDevice` per HOGP device, with `Transport = "Bluetooth Low Energy"`.
  - The user-client methods are Create, Terminate, HandleReport, PostReportResponse (answering get/set-report), RegisterService and ReleaseToken (`IOHIDResourceUserClient.h:41-55`).
  - Transport strings are `kIOHIDTransportBluetoothValue "Bluetooth"` and `kIOHIDTransportBluetoothLowEnergyValue "BluetoothLowEnergy"` (`IOHIDKeys.h:93-94`). IOHIDFamily treats both specially in matching (`IOHIDDevice.cpp:915-925`) and gives them a fixed report interval (`:1721-1722`).
- **How pairing hands off to HID.**
  - [I from the structure, D from the API] Pairing never touches HID. bluetoothd pairs (link key or LTK stored), then on connection opens or accepts the HID L2CAP channels (Classic) or discovers the HID service over GATT (LE).
  - For Classic ≤ 11, the in-kernel L2CAP channel object being published is what makes `IOBluetoothHIDDriver` match. The daemon only allows the connection.
  - For LE, the daemon creates the user device itself.
  - Reconnection is device-initiated for Classic HID (the keyboard pages the host on PSM 17/19), so the host must be page-scannable and listening even with no user logged in.
- **Pre-login keyboards.**
  - [D] Pairings are system-wide (the `pairedDevices` note above) and the daemon runs as root at boot, so a paired keyboard works at loginwindow.
  - [D] When no keyboard is present, macOS shows the Bluetooth Setup Assistant at boot, which lets a keyboard be paired before login.
  - [I] Before the OS boots, the HID-proxy mode (NVRAM `BluetoothUHEDevices`) covers the boot picker and FileVault. NextBSD has no equivalent and should not plan one; a USB keyboard covers loader and geli prompts.

---

## 3. Pairing store and power state

- **[D] `/Library/Preferences/com.apple.Bluetooth.plist`.** This is world-readable policy and cache. It historically held `ControllerPowerState` (`1` on, `0` off; read at daemon start, and the classic recipe was `defaults write … ControllerPowerState -int 0` then restart blued), plus `DeviceCache` and `PairedDevices` (Hexnode script, Jamf threads).
  - Third-party reports say the recipe stopped working reliably on Apple silicon (Jamf, TechEarl).
  - [V, host] On macOS 27 this file holds only six policy keys (`PersistentPorts`, game-controller and spatial-audio switches). The device cache has moved under `/Library/Bluetooth`.
  - [V, host] The power state is published live as `com.apple.MobileBluetooth { Powered }` in SCDynamicStore.
- **[D] Secrets were always kept out of the world-readable file.**
  - `blued.plist` and later `com.apple.bluetoothd.plist` live under root's home, `/private/var/root/Library/Preferences`, which only root can read. They hold `LinkKeys` as a dictionary keyed by controller address and then device address, with byte-reversed 16-byte keys; LE keys sit beside them (Soorma07; the Arch-wiki dual-boot section, quoted by third parties).
  - From 12, keys are System-keychain items named `MobileBluetooth` (`LinkKey`, no byte reversal).
  - The pattern across three migrations: **a public preferences file for policy and device metadata, plus a separately protected key store whose backend changed**. That is the shape the E16 accepted debt already describes.

---

## 4. Mapping onto NextBSD

### 4.1 What exists today

- **Kernel IORegistry** (`iokit_registry.c`). Live newbus nodes are addressed by devclass name. Virtual entries can be added with `ioreg_publish_virtual()` (used by `iokit_hid.c` and by `Wlan.kext`'s `IO80211Controller`, nextbsd-kernel-extensions#23). Properties are name, class, driver and path, with PCI ids only (`:516-540`).
  - **[V]** A `ubt0` node exists with class `ubt` (`ng_ubt.c:2048`) as soon as NgUbt attaches, so bluetoothd can match it today with zero kernel change.
- **IOCatalogue matcher** (`iokit_catalogue.c`):
  - PCI, PCI class, FDT, ACPI `_HID`, USB device (`idVendor`/`idProduct`), USB interface (class triple, masked), HID (vendor/product, usage), virtio, VMBus and IOMedia.
  - USB matching works from `device_nomatch` on a `uhub` child (`:1231-1255`), with vendor/product taking precedence over class (`:578-583`). nextbsd-kernel#329 is closed.
- **evdev → IOHIDDevice** (`iokit_hid.c`, PR #340 merged 2026-10-24). Transport is mapped from the evdev bus type, including Bluetooth.
- **Kexts.** Netgraph, NgBluetooth, NgHCI, NgL2cap, NgBtsocket, NgSocket and NgUbt are all built on both arches. All are `OSBundleRequired = Safe Boot` (README §rules), which matches macOS, where `IOBluetoothFamily` and `IOBluetoothHIDDriver` are both `Safe Boot` [V, host]. NgUbt has generated USB personalities (§0.1).
- **kextd** serves `org.nextbsd.KernelExtensionServer` (`com.apple.kextd.plist` `MachServices`), so `KextManagerLoadKextWithIdentifier()` is available to a root daemon (nextbsd-userland#436 closed).
- **wland**, the template:
  - job `org.nextbsd.wland`, Mach service `org.nextbsd.wlan` (`wland.c:5-6`, plist), MIG `wlan.defs`, raw `mach_msg` loop (`mach_service.c`);
  - IOKit watch on one class with first-match and terminated notifications on a dispatch queue (`iokit_watch.c:1-32`);
  - publishes `State:/Network/Interface/<if>/AirPort` (`airport.c:124`);
  - known networks in SCPreferences app `org.nextbsd.wland` under `/Local/Library/Preferences/SystemConfiguration/` (`airport.c:27-30`), with plaintext PSK and the directory chmodded because SCPreferences writes 0644 (`airport.c:316-322`);
  - C plus CoreFoundation only, with the Objective-C API "above the Mach line, in Gershwin" (`wland.c:7-12`).
- **FreeBSD stack facts that bluetoothd inherits:**
  - **[V]** The graph is not self-assembling: `rc.d/bluetooth:99-126` does `mkpeer ubt0: hci`, `mkpeer hci: l2cap`, and connects `btsock_hci_raw`, `btsock_l2c_raw` and `btsock_l2c`, then runs a dozen `hccontrol` init commands (`:132-214`).
  - **[V]** `ng_hci` defines the SSP events and replies (IO capability, user confirmation; `ng_hci.h:254-277, 865-898`), which `hcsecd` never implemented.
  - **[V]** FreeBSD 15.1 has only the USB transport (`drivers/ubt`, `drivers/ubtbcmfw`); there is no H4/UART driver.

### 4.2 Piece-by-piece table

| Darwin piece | NextBSD equivalent | Exists today? | Gap |
|---|---|---|---|
| `IOBluetoothHostControllerUSBTransport` (≤ 11 kext) | `NgUbt.kext` (`ng_ubt`, `_intel`, `_rtl` in one module) | **Yes, with 24 personalities** | Boot-verify autoload. Restore the vendor constraint on `0xFF/01/01` (§0.2) |
| `BroadcomBluetoothHostControllerUSBTransport` (vendor transport) | same `NgUbt` (vendor entries in `ubt_devs`) | Yes | None |
| `IOBluetoothHostControllerUARTTransport` | none (no H4 in 15.1) | No | Parked with the Pi CYW43455 (K7→K8). It would be a new kext, not a port |
| `IOBluetoothFamily` (HCI, L2CAP, channel objects) | `NgHCI`, `NgL2cap`, `NgBtsocket`, `NgSocket`, `Netgraph`, `NgBluetooth` | Built | **Not loaded on adapter match** (§0.1). Graph wiring and HCI init are done by nobody |
| `IOBluetoothHCIController` registry entry | newbus `ubt0` (class `ubt`) | Yes, as a newbus node | Darwin-named virtual entry not published. Optional (§5.3) |
| Firmware bring-up (`BlueTool`; ≤ 11 in-transport) | `iwmbtfw`, `rtlbtfw` run by bluetoothd (nextbsd-userland#202) | Tools exist in base | **No registry entry for an unclaimed USB device**, so nothing to match on (§0.3) |
| `blued`/`bluetoothd` | `bluetoothd`, job `org.nextbsd.bluetoothd` | No | Everything in §6.5 |
| `BTLEServer` (LE profiles, HOGP) | inside bluetoothd (LE engine, nextbsd-userland#205) | No | See §6.1 on whether to split |
| `bluetoothuserd`, `BluetoothUIServer` (per-user agents) | Gershwin agent later; `bluetooth` CLI now | No | Pairing-prompt callback contract (§6.2) |
| `IOBluetoothHIDDriver` (in-kernel Classic HID) | not replicated; Classic HID goes through the virtual transport | n/a | Deliberate: one HID path |
| `IOHIDResource`/`IOHIDUserDevice` | **new kernel virtual-HID transport** (hidbus parent driven by bluetoothd) | **No** | New kernel work. Audit 3 covers prior art |
| `IOHIDDevice` publication, `Transport` key | `iokit_hid.c` (`BUS_BLUETOOTH → "Bluetooth"`) | Yes | Add `"BluetoothLowEnergy"` once the transport can say LE (evdev has one bus type for both) |
| HID event drivers | `hkbd`, `hms`, `hmt` (compiled in) | Yes | None |
| `com.apple.Bluetooth.plist` (policy, power) | SCPreferences `org.nextbsd.bluetoothd` (nextbsd-userland#210) | No | §6.3 |
| `LinkKeys` in root-only plist, then keychain | separate 0600 key file (accepted debt) | No | §6.3 |
| `com.apple.MobileBluetooth {Powered}` in SCDynamicStore; `PublishesEvents` | `State:/Bluetooth/…` (nextbsd-userland#207, #213); notifyd keys | No | §6.4. launchd LaunchEvents are not available yet (wland plist note) |
| `IOBluetooth.framework` | Gershwin Objective-C over MIG `org.nextbsd.bluetooth` | No | §6.6 |
| `CoreBluetooth.framework` | none in v1 | No | Needs a GATT client RPC surface. Later |
| `BTAudioHALPlugin.xpc` to CoreAudio | `virtual_oss` with `voss_bt.so` (#485, #218) | No | Substitute, because there is no CoreAudio |
| NVRAM HID proxy (`BluetoothUHEDevices`) | none | No | Out of scope |

---

## 5. Kernel-side recommendations

### 5.1 Matching

- **[I] Keep NgUbt matched by its generated personalities.** Fix `kext-meta.py` so a `USB_VENDOR`-plus-class entry emits `idVendor` together with `bInterfaceClass`/`SubClass`/`Protocol`, then check that the catalogue's `IOUSBHostInterface` path honours a vendor key. It is masked on the class word only today (`iokit_catalogue.c:219-221, 404-405`, words `0x00<class><sub><proto>`). If it does not, add a vendor field to the USB interface record rather than keeping the over-broad personality.
- **[I] Publish USB devices as `IOUSBHostDevice` entries** (virtual entries under their `uhub` parent, or properties on the existing newbus node): `idVendor`, `idProduct`, `bcdDevice`, `locationID`, `USB Product Name`, and `org.nextbsd.ugen` (the `/dev/ugenX.Y` node). This unblocks #202 the Darwin way (`IOServiceAddMatchingNotification` on `{IOProviderClass=IOUSBHostDevice, idVendor=0x8087}`) and is useful well beyond Bluetooth. It is a nextbsd-kernel ticket and a prerequisite of #202.

### 5.2 Loading the rest of the stack

Two Darwin-consistent options exist:

- **(a) Dependencies (recommended).** Give `NgUbt` hand-added `OSBundleLibraries` on `org.nextbsd.net.NgL2cap`, `org.nextbsd.net.NgBtsocket` and `org.nextbsd.net.NgSocket` (through a `kext.env` override merged with the generated list).
  - On Darwin a transport kext depends on its family and the family carries HCI and L2CAP, so loading the transport brings in the whole stack. This reproduces that.
  - Loading `ng_btsocket` creates the `btsock_*` nodes at module init, so the graph's endpoints exist before bluetoothd starts wiring.
  - Cost: a few unneeded modules on a machine that has an adapter but never uses Bluetooth. That is the same trade Darwin makes.
- **(b) bluetoothd loads them** with `KextManagerLoadKextWithIdentifier()` when it first sees a `ubt` node. This works today, but it spreads "what the stack is" into a daemon and leaves a window where `mkpeer … l2cap` fails with `ENOENT` (the kernel will not load by name).

Either way, bluetoothd must treat `ngctl mkpeer` type autoload as unavailable and must check that the node types exist before wiring.

### 5.3 Controller entry (optional, for shape)

- **[I]** A small NgHCI patch, modelled exactly on `Wlan/src/patches/0001-net80211-publish-IO80211Controller.patch` (deferred publish on `taskqueue_thread`, retire on shutdown), would publish an `IOBluetoothHCIController` virtual entry per HCI node. Properties: `org.nextbsd.bluetooth.Node` (`ubt0hci`), `…Transport` (`USB`), and `BD_ADDR` once read.
- This gives bluetoothd one class to match regardless of transport, which matters when a UART transport arrives. **v0 can match newbus class `ubt` instead, with no kernel change.**

### 5.4 Virtual HID transport (new)

- **[I]** A hidbus parent driver with a cloning character device (for example `/dev/hiduser`), shaped after `IOHIDResourceDeviceUserClient`'s six methods:
  - **create** takes a report descriptor, VendorID, ProductID, version, serial, transport (`Bluetooth` or `BluetoothLowEnergy`) and country code;
  - **handle report** passes an input report up;
  - **pending-request read** delivers get, set and output reports to the daemon;
  - **post-report-response** answers them;
  - **terminate** removes the device.
- It must set the `hid_device_info` bus type to `BUS_BLUETOOTH` so the existing `iokit_hid.c` mapping and IOCatalogue HID personalities work unchanged.
- Closing the fd destroys the device, which is IOHIDUserDevice's lifetime rule and avoids leaked keyboards when bluetoothd crashes.
- Only root (bluetoothd) may open it.

---

## 6. bluetoothd recommendations

### 6.1 Process split

- **[I] One system daemon, `bluetoothd`**, job `org.nextbsd.bluetoothd`, root, `RunAtLoad` plus `KeepAlive`, logging to `/var/log/bluetoothd.stderr`. It is silent on the console (silent-boot rule).
  - It owns HCI (sole raw-HCI user), SDP server and client, Classic and LE pairing with one store, the HID host (Classic L2CAP 17/19 and LE HOGP), and firmware orchestration.
  - Inside, keep Darwin's seam as a module boundary, not a process boundary: a core (HCI, security, store, Classic) and an LE engine (ATT/GATT/SMP, HOGP), mirroring bluetoothd versus BTLEServer. Splitting into two processes now would need a second owner of the HCI socket and of the key store, which is exactly what #473 removes.
- No `sdpd`, `hcsecd`, `bthidd` or `vkbd`. Tickets #212, #214 and #215 close; #216 (Magic Mouse/Trackpad vendor reports) becomes a report-descriptor fix-up inside bluetoothd's HID host feeding the virtual transport, and `hmt` attaches.
- **Firmware loaders** (`iwmbtfw`, `rtlbtfw`) remain one-shot programs that bluetoothd `posix_spawn`s on an `IOUSBHostDevice` match. They are tools, not daemons. Darwin's `BlueTool` is a separate root job, but a launchd job per firmware family buys nothing until launchd IOKit LaunchEvents exist.
- **Per-user agent: none in v1.** Pairing prompts are pulled by the CLI or Gershwin client (§6.2). A Gershwin `BluetoothUIServer`-like agent comes later, outside userland.

### 6.2 Mach services

- **[I]** Keep the plan's names: `org.nextbsd.bluetoothd` (job) and **`org.nextbsd.bluetooth`** (MIG subsystem, `bluetooth.defs`).
  - Apple's `com.apple.server.bluetooth` is a contract only Apple's closed frameworks look up, so the wland reasoning applies: both ends are ours (`mach_service.c:10-22`).
  - One subsystem with routine groups is enough: controller (power, discoverable, name), devices (list, info, inquiry, connect, disconnect), pairing (pair, unpair, reply), SDP (query), and LE (scan, connect) later.
- **Pairing prompts.**
  - A client registers a send right (`bt_register_agent(port)`), and bluetoothd sends `pin_request`, `confirm_request(numeric)`, `passkey_notify` and `pairing_finished` as simpleroutines. These are the `IOBluetoothDevicePairDelegate` callbacks one to one.
  - Replies come back as `bt_reply_pin`/`bt_reply_confirm`.
  - With no registered agent, bluetoothd falls back to "Just Works" only for devices with `NoInputNoOutput` and refuses otherwise.
  - This keeps the CLI's `--no-prompt` pull model (#209, #211) as a special case.
- Notifications through notifyd: `org.nextbsd.bluetooth.power`, `org.nextbsd.bluetooth.devices` and `org.nextbsd.bluetooth.connections`. These are the analogue of Apple's `PublishesEvents` `com.apple.bluetooth.connections`, until launchd LaunchEvents exist.

### 6.3 Store layout

- **[I] Policy and metadata** go in SCPreferences app `org.nextbsd.bluetoothd` at `/Local/Library/Preferences/SystemConfiguration/org.nextbsd.bluetoothd.plist` (0644, like `com.apple.Bluetooth.plist`). Keys:
  - `ControllerPowerState` (int; Apple's name), `Discoverable`, `LocalName`;
  - `PairedDevices`, a dictionary keyed by `XX-XX-XX-XX-XX-XX`, each entry holding `Name`, `ClassOfDevice`, `AddressType` (public/random), `Services` (UUID list from the SDP or GATT cache), `HIDDescriptor` (cached so reconnect needs no SDP), `VendorID`/`ProductID`, `LastConnected` and `AutoReconnect`.
- **[I] Secrets** go in a separate file, `/Local/Library/Preferences/SystemConfiguration/org.nextbsd.bluetoothd.keys.plist`, mode 0600, root:wheel.
  - Contents: `LinkKeys` keyed by controller address and then device address (`Key`, `Type`, `Authenticated`), and `LEKeys` (`LTK`, `EDIV`, `Rand`, `IRK`, `CSRK`, `KeySize`).
  - It is written only by one `keystore.c` with `get`/`set`/`remove`/`list` by (controller, peer, kind). When a keychain lands, that file is the only thing that changes. This repeats the Darwin pattern of §3 and the wland debt (`airport.c:316-322`).
  - Store keys in HCI byte order and document it, because Darwin's ≤ 11 byte reversal is the classic dual-boot import trap.
- Power state is applied when a controller matches and is persisted on every change. Apple's "write the plist, then restart the daemon" recipe should be unnecessary; `bluetooth power off` goes through MIG.

### 6.4 State publishing

- **[I]** Publish `State:/Bluetooth/Controller/<node>` with `Powered`, `Address`, `Discoverable` and `Name`, and `State:/Bluetooth/Device/<addr>` with `Connected`, `Name`, `Services` and `HID`. The existing plan's `State:/Bluetooth/Adapter` should be renamed to "Controller", to use Darwin's term (`IOBluetoothHostController`, `ControllerPowerState`).
- Darwin's own store key (`com.apple.MobileBluetooth`) does not need to be copied: nothing Apple-derived reads it on NextBSD.

### 6.5 What bluetoothd does versus the kernel

| Kernel (kexts and IOKit) | bluetoothd |
|---|---|
| Match the adapter and load NgUbt plus its stack (§5.1, §5.2) | Match `ubt` (later `IOBluetoothHCIController`) and `IOUSBHostDevice` firmware candidates with IOKit notifications |
| HCI command/event transport, ACL/SCO, connection handles (`ng_hci`) | Wire the graph over NgSocket (`mkpeer hci`, `mkpeer l2cap`, `connect btsock_*`), which replaces `rc.d/bluetooth` |
| L2CAP signalling, Classic and LE fixed channels (`ng_l2cap`) | HCI init: reset, read address/features/buffers, scan enable, class of device, local name, `Write_Simple_Pairing_Mode`, LE event mask, LE address |
| `PF_BLUETOOTH` sockets (`ng_btsocket`) | Security manager: Link Key Request/Notification, IO Capability, User Confirmation/Passkey (SSP), PIN (legacy), LE SMP over CID 6, and the key store |
| Virtual HID transport, `hidbus`, `hkbd`/`hms`/`hmt`, evdev → `IOHIDDevice` | SDP server on PSM 1 (records for whatever the host offers) and SDP client (device HID descriptor and services) |
| Firmware loading over ugen (by the tools) | HID host: L2CAP PSM 17/19 as client and as listening server (device-initiated reconnect), HIDP framing, and LE HOGP over GATT. Feeds the virtual HID transport |
| | Reconnect policy at boot, power persistence, Mach API, notifications, SCDynamicStore |
| | Audio orchestration of `virtual_oss`/`voss_bt` (#218); A2DP and AVRCP signalling stay in userland |

### 6.6 Which API Gershwin sits on

- **[I]** Gershwin gets an **IOBluetooth-shaped Objective-C library** above the Mach line, as with CoreWLAN over `wlan`:
  - `IOBluetoothHostController` (`defaultController`, `powerState`, `addressAsString`);
  - `IOBluetoothDeviceInquiry` (with its delegate);
  - `IOBluetoothDevice` (`pairedDevices`, `name`, `addressString`, `isConnected`, `openConnection`, `closeConnection`, `performSDPQuery:`, `services`, `registerForConnectNotifications:selector:`);
  - `IOBluetoothDevicePair` (with `IOBluetoothDevicePairDelegate`), and the SDP value classes.
- Each method is one MIG routine, and the delegate callbacks are the agent messages of §6.2. The MIG surface should therefore be designed against these class signatures now, so the Gershwin layer is a thin wrapper.
- Channels (`openL2CAPChannel…`, RFCOMM) and `CoreBluetooth` are out of v1: apps get no raw L2CAP or GATT. They can be added later as further MIG routine groups.
- Per the standing wiki rule, Gershwin is only the consumer here; no preference-pane text goes into the plan.

---

## 7. Risks

1. **Silent failure after autoload.** If §5.2 is not done, NgUbt and NgHCI load on plug-in, `ubt0` attaches and looks healthy, and the first `mkpeer l2cap` fails because the kernel will not load by name.
2. **The firmware path is blocked on a kernel ticket** (§5.1). Intel AX2xx controllers are the most common laptop Bluetooth chips, and they do nothing until it lands.
3. **One HID path is now on the boot-critical side for some users.** A Bluetooth-only keyboard depends on bluetoothd, the virtual transport and key persistence all working before login. Keep a USB keyboard as the documented fallback for loader and geli prompts (Darwin needed NVRAM HID proxy for the same reason).
4. **Ownership of the raw HCI socket.** Any root process can open `btsock_hci_raw` and answer link-key requests. bluetoothd should be the only listener, and the boot test should assert that no other process holds the socket.
5. **Evdev has one Bluetooth bus type**, so `Transport` cannot distinguish LE from Classic without an extra property from the transport (`org.nextbsd.hid.Transport`).

## 8. Verification gaps

- Nothing was boot-tested. NgUbt autoload on a real dongle (`device_nomatch` on the `uhub` child, then a kextd load, then a reprobe) is inferred from code, not observed.
- Era boundaries for blued → bluetoothd (10.13) and plist → keychain (12) come from third-party sources, not Apple. The macOS 27 facts are from one Apple-silicon host and may differ on Intel Macs, which still had USB transports.
- Whether Classic HID on macOS 12+ still uses the in-kernel `IOBluetoothHIDDriver` or a userland `IOHIDUserDevice` was not observed; the host had only LE HID devices.
- The catalogue's handling of a vendor key on an `IOUSBHostInterface` personality (§5.1) was not traced end to end.
- `BlueTool`'s exact role (firmware versus general bring-up) is from a low-confidence forum source.

Web sources: [BrcmPatchRAM README](https://github.com/acidanthera/BrcmPatchRAM/blob/master/README.md) · [BrcmPatchRAM releases](https://github.com/acidanthera/BrcmPatchRAM/releases) · [acidanthera bugtracker #1669](https://github.com/acidanthera/bugtracker/issues/1669) · [Soorma07 pairing-key README](https://github.com/Soorma07/OS-X-Bluetooth-Pairing-Value-To-Windows-Value/blob/master/README.md) · [BT-LinkkeySync #18](https://github.com/digitalbirdo/BT-LinkkeySync/issues/18) · [Matebook-X-Pro wiki, dual-boot pairing](https://github-wiki-see.page/m/profzei/Matebook-X-Pro-2018/wiki/Keep-Bluetooth-devices-paired-on-macOS-and-Windows) · [Velociraptor macOS.Network.Bluetooth](https://docs.velociraptor.app/exchange/artifacts/pages/macos.network.bluetooth) · [Hexnode Bluetooth script](https://www.hexnode.com/mobile-device-management/help/script-for-bluetooth-control-in-macos-devices/) · [Jamf: enabling Bluetooth via Terminal](https://community.jamf.com/general-discussions-2/enabling-bluetooth-via-terminal-46632) · [TechEarl: Mac Bluetooth command line](https://techearl.com/mac-bluetooth-command-line) · [Apple Discussions 2619301](https://discussions.apple.com/thread/2619301) · [Apple IOBluetooth docs](https://developer.apple.com/documentation/iobluetooth) · [AppleBluetooth reverse-engineering org](https://github.com/AppleBluetooth)
