# E16 Audit 3: Prior art for userland-created HID devices, and a transport design for NextBSD

> Audit for the [E16 Bluetooth plan](E16-Bluetooth-Plan) re-plan (nextbsd/nextbsd#473), 2026-11-01. Read-only research. Nothing was changed, commented on, pushed or triggered.

Angle: the maintainer decided on 2026-10-28 that Bluetooth keyboards, mice and trackpads must appear as ordinary HID devices, created by `bluetoothd` through a small in-kernel virtual-HID transport modelled on Darwin's `IOHIDUserDevice`, so that FreeBSD's hidbus leaves (hkbd, hms, hmt, hcons, hsctrl) attach as they do for USB and I²C. This replaces bthidd and vkbd. This audit looks at how Darwin, Linux, NetBSD and FreeBSD let a userland process create a HID device, and turns that into a concrete design for NextBSD.

**Evidence markers.** **[V]** means verified in the source cited, at the path and line given. **[D]** means taken from documentation, a man page or well-known behaviour, and not re-checked at a line for this audit. **[I]** means my inference or recommendation.

Licensing note: Linux and BlueZ are GPL. They were read for design only. Nothing below is copied from them, and nothing should be.

---

## Findings that change the plan (read first)

1. **NextBSD has no IOKit user-client path yet, so the first transport has to be a character device.** `libIOKit` in nextbsd-userland has no `IOServiceOpen` or `IOConnectCallMethod` (`src/libIOKit/IOKit/IOKitLib.h`). In the kernel, `iokit_user_client_trap` is only declared (`src-overlay/sys/sys/mach/mach_traps.h:716-728`), with no implementation anywhere in `src-overlay`. The IORegistry itself is served through `/dev/ioregistry` ioctls (`src-overlay/sys/sys/ioregistry.h:220-227`), with Mach used only for notifications (`sys/compat/mach/iokit_notify.c`). **[V]** A `/dev` node with ioctls therefore matches how NextBSD's IOKit already works. The design below shapes its calls exactly like `IOHIDResourceDeviceUserClient`'s six methods, so a Mach user client and an `IOHIDUserDeviceCreate` library can be added later as a thin layer on top. **[I]**

2. **Leaf drivers call back into the transport synchronously while they attach, so attach must not run on the creating thread.** hmt reads three feature reports with `hid_get_report` during attach (`sys/dev/hid/hmt.c:322,343,357`). hkbd calls `hid_set_protocol`, `hid_set_idle` and an LED `hid_write` during attach (`sys/dev/hid/hkbd.c:1015,1025,1027`, write at `:1904`). bcm5974 does a get/set mode switch (`sys/dev/hid/bcm5974.c:600,615`). **[V]** If `bluetoothd`'s create call attached hidbus inline, hmt would block waiting for a GET_REPORT reply that the same thread is supposed to deliver. Linux hit the same problem and adds the device from a worker for exactly this reason (`drivers/hid/uhid.c:536-540`). Darwin answers the same way: the request goes on a queue and the kernel thread sleeps with a deadline (`IOHIDResourceUserClient.cpp:667-745`). **[V]** The NextBSD transport must therefore: return from CREATE at once; attach hidbus from a taskqueue that takes `bus_topo_lock()`; and handle the reply path without taking Giant or the topology lock. **[I]**

3. **The registry and matcher already handle a Bluetooth hidbus device. No new IOKit work is needed for Classic HID.** `iokit_hid.c` maps evdev `BUS_BLUETOOTH` to `Transport = "Bluetooth"` (`src-overlay/sys/dev/iokit/iokit_hid.c:221-232`). hkbd, hidmap (hms), hmt and bcm5974 all copy `hid_device_info.idBus` into evdev (`hkbd.c:1048`, `hidmap.c:778`, `hmt.c:389`, `bcm5974.c:737`). The evdev node is parented to the leaf's newbus node when the topology lock is held during registration (`iokit_hid.c:260-264`), and that holds if attach runs under `bus_topo_lock()` (finding 2). The IOCatalogue matcher reads vendor, product and usage from hidbus ivars whatever the transport (`iokit_catalogue.c:1164-1172`), so Hcons and Hsctrl, which are kexts, autoload for a Bluetooth keyboard's consumer and system-control collections just as they do for USB. **[V]** One gap remains: there is no value for LE. Darwin has a separate `"BluetoothLowEnergy"` transport (`IOHIDFamily/IOHIDKeys.h:94`), but evdev has a single `BUS_BLUETOOTH`. HOGP therefore needs a small change, such as having `iokit_hid` take a transport string from the vhid provider (§4.4). **[I]**

4. **Darwin forces `Transport = "Virtual"` unless the creator is privileged.** In the current IOHIDFamily, an `IOHIDUserDevice` created without the private `com.apple.hid.manager.user-access-device` entitlement gets `Transport = "Virtual"` and `HIDVirtualDevice = true`, whatever it asked for (`IOHIDUserDevice.cpp:77-91,137-150`; entitlement check at `IOHIDResourceUserClient.cpp:124-138`). The older 1035 tag passed `Transport` through unchanged (`IOHIDUserDevice.cpp:120-130` @1035.70.7). **[V]** NextBSD has no entitlement mechanism in the kernel; a search of `src-overlay` and `patches` for "entitlement" found nothing. **[V]** The equivalent gate is privilege: a root-only node plus a `priv_check`. Only a privileged creator may choose `BUS_BLUETOOTH`; anything else is forced to `BUS_VIRTUAL`. **[I]**

5. **A hidbus transport kext already exists (HvHID), but hidbus hard-codes its parents.** `hidbus.c:959-962` registers hidbus under `atopcase`, `hvhid`, `iichid` and `usbhid` only. `hidbus_driver` is a global, non-static `driver_t` (`hidbus.c:951`). **[V]** A new transport can therefore declare `DRIVER_MODULE(hidbus, vhid, hidbus_driver, ...)` in its own file, without patching `hidbus.c`. That keeps it self-contained as a kext. **[I]** HvHID.kext (`nextbsd-kernel-extensions/HvHID/kext.env`) is the precedent for a hidbus transport outside the kernel. **[V]**

6. **bthidd and vkbd do much less than people assume, and what they do is lost when they go.** bthidd parses reports itself with libusbhid (`usr.sbin/bluetooth/bthidd/hid.c:204-205`). It sends keys to vkbd as AT scancodes (`kbd.c:436-460`, `session.c:109`), mouse input to sysmouse through `CONS_MOUSECTL` (`hid.c:551,563`), and, only with `-u`, to uinput (`bthidd.c:114-116`). **[V]** It has no multitouch, no consumer-control driver and no feature-report round trip. Its one vendor special case, the Magic Mouse 1 report `0x29` (`hid.c:59,73,435`), disappears with it. vkbd is already marked "drop" (`nextbsd-kernel-extensions/data/decisions.tsv`: "only bthidd used it; E16 Bluetooth is being re-planned without it"). **[V]**

7. **Apple Magic devices over Bluetooth need a kernel leaf, not just a descriptor fixup.** bcm5974 handles the Magic Trackpad 2 over **USB** and SPI only. Its ID macros are `HID_BVPI(BUS_USB, ...)` and `HID_BUS(BUS_SPI)` (`bcm5974.c:407-419`; MT2 entry at `:493`). **[V]** A Bluetooth Magic Trackpad on vhid will therefore not attach to bcm5974, and hmt cannot read Apple's vendor finger blocks. A rewritten descriptor alone cannot make a vendor report format look like a Precision Touchpad. Something has to translate the reports. **[I]** The Darwin-shaped answer is a hidbus leaf matched on VendorID/ProductID, as Apple's multitouch drivers are matched. In practice that means adding `BUS_BLUETOOTH` entries and the Bluetooth report layout to bcm5974 as a NextBSD patch, and adding a small Magic Mouse leaf. **[I]** nextbsd-userland#216 targets the bthidd/uinput route, which is now obsolete, and its body says "upstream when stable". That breaks the never-upstream rule, so #216 needs rewriting. **[V]**

8. **CI can prove that the transport builds and that boot is unharmed, and nothing more.** No existing boot test creates a HID device from userland. If vhid is a kext, nothing loads it in CI. If it is compiled in, only its control node appears. **[I]** Under the CI rule (no new tests), "proven" means: the kernel or kext lane builds on amd64 and arm64, and the pinned smoke boot still passes.

---

## Sources

| Source | Version read | Used for |
|---|---|---|
| apple-oss-distributions/IOHIDFamily | `IOHIDFamily-2238.120.5` (newest tag) and `IOHIDFamily-1035.70.7` (older) | `IOHIDResourceUserClient.{h,cpp}`, `IOHIDUserDevice.{h,cpp}`, `IOHIDResource.cpp`, `IOHIDFamilyPrivate.cpp`, `IOHIDKeys.h`, `IOHIDDeviceTypes.h`, `Info-IOHIDFamily.plist`, `tools/*Entitlements.plist` |
| apple-oss-distributions/IOKitUser | `IOKitUser-100231.120.3` | `hid.subproj/IOHIDUserDevice.{h,c}` (the userland API) |
| nextbsd/freebsd-src | `releng/15.1` @ `95719d8a` | `sys/dev/hid/*`, `sys/dev/usb/input/usbhid.c`, `sys/dev/iicbus/iichid.c`, `sys/dev/hyperv/input/hv_hid.c`, `sys/dev/atopcase/atopcase.c`, `sys/dev/vkbd/vkbd.c`, `sys/dev/evdev/uinput.c`, `sys/dev/kbd/kbd.c`, `sys/fs/cuse/cuse.c`, `usr.sbin/bluetooth/bthidd/*`, `sys/{amd64,arm64}/conf` |
| nextbsd/nextbsd-kernel | `main` @ `586077d` (2026-11-01) | `src-overlay/sys/dev/iokit/{iokit_hid,iokit_registry,iokit_catalogue}.c`, `src-overlay/sys/sys/{ioregistry,iocatalogue}.h`, `src-overlay/sys/sys/mach/mach_traps.h`, `src-overlay/sys/compat/mach/iokit_notify.c`, `config/NEXTBSD`; issues #236, #360; PR #340 |
| nextbsd/nextbsd-kernel-extensions | HEAD (2026-11-01) | `data/decisions.tsv`, `data/not-converted.tsv`, `data/kext-catalog.tsv`, `{Hcons,Hsctrl,Bcm5974,HvHID}/kext.env` |
| nextbsd/nextbsd-userland | HEAD | `src/libIOKit/` (no user-client API); issue #216 |
| nextbsd/nextbsd | issue #473 (body and the 2026-10-28 comment) | maintainer direction |
| torvalds/linux (GPL, design only) | master | `include/uapi/linux/uhid.h`, `drivers/hid/uhid.c`; docs.kernel.org/hid/uhid.html |
| bluez/bluez (GPL, design only) | master | `profiles/input/device.c`, `profiles/input/input.conf`; file list for `src/shared/{uhid,hog}.c` |
| NetBSD/src | trunk | `sys/dev/bluetooth/{btdev.h,bthidev.c,bthub.c}`, `usr.sbin/btdevctl/btdevctl.c` |
| FreeBSD docs | man.freebsd.org, wiki.freebsd.org/uhidd, reviews.freebsd.org/D27888 | `uhidd(8)`/`uvhid`, hidbus history |

Paths below are relative to each repo's root. Line numbers are for the versions in this table.

---

## 1. Darwin: IOHIDUserDevice and IOHIDResourceDeviceUserClient

### 1.1 Object model

There are three kernel objects. **[V]**
- **`IOHIDResource`** is a singleton matched on `IOResources` with `IOResourceMatch = IOBSD`, so it comes up as soon as BSD is up and needs no hardware. Its `IOUserClientClass` is the device user client (`IOHIDFamily/Info-IOHIDFamily.plist:99-111`).
- **`IOHIDResourceDeviceUserClient`** is created by `IOServiceOpen(IOHIDResource, task, kIOHIDResourceUserClientTypeDevice)` (`IOHIDResourceUserClient.h:34-36`). There is **one user client per virtual device**.
- **`IOHIDUserDevice`** is an `IOHIDDevice` subclass whose **provider is the user client** (`IOHIDUserDevice.cpp:112-124` casts the provider to `IOHIDResourceDeviceUserClient`). Its `newReportDescriptor`, `newVendorIDNumber` and the rest read straight out of the creation dictionary (`IOHIDUserDevice.cpp:137-318`). `getReport` and `setReport` are forwarded to the user client (`:323-351`).

The registry path is `IOResources → IOHIDResource → IOHIDResourceDeviceUserClient → IOHIDUserDevice → (IOHIDInterface, event drivers)`. The rest of IOHIDFamily treats it like any other `IOHIDDevice`. **[V]** That is the property NextBSD wants from hidbus.

### 1.2 User-client methods (the wire protocol)

`IOHIDResourceUserClient.h:49-57` and the dispatch table at `IOHIDResourceUserClient.cpp:73-112` define six methods. **[V]**

| Selector | Input | What it does |
|---|---|---|
| `Create` | 1 scalar (options) + struct: the XML-serialised property dictionary | `createDevice` (`:470-560`) unserialises it, rejects restricted keys (`IOUserClientClass`, `IOClass`, `IOProviderClass`, `IOKitDebug`, DEXT entitlements, `kIOHIDDevicePrivilegedKey`; list at `IOHIDFamilyPrivate.cpp:452`), injects the privileged flag (`:512`), then `IOHIDUserDevice::withProperties` → `attach` → `start` (`:438-466`) |
| `Terminate` | none | `_device->terminate()` (`:1073-1080`) |
| `HandleReport` | 1 scalar (timestamp, 0 = now) + struct (the report) | `handleReportWithTime`, or the async variant with a completion (`:573-640`) |
| `PostReportResult` | 2 scalars (result, token) + struct (data for a GET) | completes a pending get/set by token (`:881-985`) |
| `RegisterService` | none | deferred `registerService` for `StartWhenScheduled` (option checked at `:514-516`, method at `:1094+`) |
| `ReleaseToken` | 1 scalar | frees an out-of-band oversized report (`:215-216`) |

**Kernel to user** traffic uses a shared-memory `IODataQueue` (`IOHIDResourceQueue`, `.h:114-136`). The client maps it with `clientMemoryForType`, and a Mach notification port signals "data available". Each entry has a header `{direction:in|out, type, reportFlags:8, reportID:24, length, token}` (`.h:69-89`). `direction=Out` is a SET_REPORT or output report and carries the data. `direction=In` is a GET_REPORT, and userland answers with `PostReportResult` (`IOKitUser hid.subproj/IOHIDUserDevice.c:926-1015`). **[V]**

**Get/set round trip.** `getReportGated` gives each request a token, enqueues the header, sends the notification and then `commandSleep`s until a deadline (`IOHIDResourceUserClient.cpp:667-745`). `setReportGated` is the same with the payload attached (`:771-875`). The default timeout is 1000 ms, and a `RequestTimeout` property can set it anywhere from 50 ms to 1,200,000 ms (`IOHIDDeviceTypes.h:300-302`; `IOHIDDeviceKeys.h:202`; applied at `IOHIDResourceUserClient.cpp:445-446`). Async callers get a timer instead of sleeping (`:987-1030`). Counters for timeouts and drops are published as properties (`:1205-1213`). **[V]**

### 1.3 Userland API (IOKitUser)

`hid.subproj/IOHIDUserDevice.h`. **[V]**
- `IOHIDUserDeviceCreate(allocator, properties)` and `...CreateWithOptions` (`:54,81`).
- `IOHIDUserDeviceScheduleWithRunLoop` / `...WithDispatchQueue` (`:93,131`).
- `IOHIDUserDeviceRegisterGetReportCallback`, `...WithReturnLengthCallback`, `...RegisterSetReportCallback` (`:171,185,198`).
- `IOHIDUserDeviceHandleReport`, `...HandleReportAsync`, `...HandleReportAsyncWithTimeStamp` (`:209,222,236`).

The implementation finds `IOServiceMatching("IOHIDResource")` and opens it (`IOHIDUserDevice.c:539-542`). It sends the dictionary with `IOCFSerialize` → `IOConnectCallMethod(Create)` (`:389-392`), maps the queue (`:588`), and uses `IOConnectCallMethod(HandleReport)` for each report (`:1075`). **[V]**

### 1.4 Property dictionary

These keys come from `IOHIDUserDevice.cpp:137-318` and `IOHIDKeys.h`. **[V]**
- `ReportDescriptor` (data, required).
- `VendorID`, `ProductID`, `VersionNumber`, `CountryCode`, `LocationID`, `VendorIDSource`.
- `Manufacturer`, `Product`, `SerialNumber`, `ReportInterval`.
- `Transport`, with values `"USB"`, `"Bluetooth"`, `"BluetoothLowEnergy"`, `"Virtual"` and others (`IOHIDKeys.h:92-105`).
- `RequestTimeout`.

The kernel adds `HIDVirtualDevice` and `HIDDefaultBehavior` (`IOHIDUserDevice.cpp:77-93`).

### 1.5 Entitlements and permissions

- **1035.70.7:** the only gate is the boolean entitlement `com.apple.hid.manager.user-access-device`. The old admin-privilege check is commented out (`IOHIDResourceUserClient.cpp:81-100` @1035). `Transport` is copied through as given (`IOHIDUserDevice.cpp:120-130` @1035). **[V]**
- **2238.120.5:** a public developer entitlement, `com.apple.developer.hid.virtual.device`, is added (`IOHIDResourceUserClient.cpp:32-33,124-138`). Only the private entitlement sets `_privileged`. A non-privileged device is always `Transport = "Virtual"` and `HIDVirtualDevice = true` (`IOHIDUserDevice.cpp:77-91,137-150`). **[V]**

So Darwin separates *who may create a device* from *who may claim to be real hardware*. **[I]**

### 1.6 Lifecycle when the process dies

`clientClose()` calls `terminate()` on the user client (`IOHIDResourceUserClient.cpp:429-433`). `stop()` cancels the async timer, fails every pending get/set with `kIOReturnAborted` and waits for them to drain (`cleanupPendingReports`, `:1039-1066`), releases the notification port and drops the device (`:211-235`). The provider, and so the `IOHIDUserDevice`, terminates with it. When a task dies, IOKit calls `clientDied()`, which by default calls `clientClose()`. **[D]** The device's lifetime is therefore exactly the client connection's lifetime, with no daemon-side cleanup. **[V/D]**

### 1.7 DriverKit (not chosen)

The newer tag also ships `HIDDriverKit` (`IOHIDDevice.iig`, `IOHIDInterface.iig`) and `AppleUserHIDDevice.cpp`. That is Apple's route for third-party transport drivers running as dexts. **[V]** NextBSD has no DriverKit runtime, and `IOHIDUserDevice` is the right model for a daemon that already exists. **[I]**

---

## 2. Linux uhid and BlueZ (design only)

### 2.1 /dev/uhid protocol

- **One open of `/dev/uhid` is one device.** Every `read`/`write` moves exactly one `struct uhid_event { u32 type; union {...} }` (`include/uapi/linux/uhid.h:192-198`; docs.kernel.org/hid/uhid). **[V]**
- **`UHID_CREATE2`** carries `name[128]`, `phys[64]`, `uniq[64]`, `rd_size`, `bus`, `vendor`, `product`, `version`, `country` and `rd_data[HID_MAX_DESCRIPTOR_SIZE]` (`uhid.h:45-56`). **[V]**
- The kernel adds the HID device **from a worker**, so that HID drivers can do I/O during probe (`uhid.c:536-540,68-70`). **[V]** This is the fix for the deadlock in finding 2.
- **Kernel → user events:** `START` (with numbered-report flags), `STOP`, `OPEN`/`CLOSE` (a reader exists or not, useful for power), `OUTPUT` (an interrupt-channel output report), `GET_REPORT` and `SET_REPORT` (each with an `id`). **[D]**
- **User → kernel events:** `INPUT2`, `GET_REPORT_REPLY {id, err, size, data}`, `SET_REPORT_REPLY {id, err}` and `DESTROY`. **[D]**
- Only one get/set is in flight at a time. The reply wait is 5 s (`uhid.c:196-198`). Late replies are ignored and ids are never reused. **[V/D]**
- Report payloads are capped at `UHID_DATA_MAX = 4096` (`uhid.h:68`). **[V]**
- **Closing the fd destroys the device** (`uhid_char_release` → `uhid_dev_destroy`, `uhid.c:657-669`). **[V]**
- The node is a misc device named `uhid` (`uhid.c:808-819`). Access is controlled by udev rules (root-only by default). **[V/D]**

### 2.2 How BlueZ uses it

- BlueZ's `input` plugin (Classic HID) can either hand the L2CAP sockets to the kernel's HIDP (`ioctl(HIDPCONNADD)`, `profiles/input/device.c:935,1068`) or **keep both channels in `bluetoothd` and use uhid**. uhid is the default: `UserspaceHID=true` (`profiles/input/input.conf:13-19`). A `persist` mode keeps the uhid node across reconnects, for keyboards only (`device.c:93-110,180-200`). **[V]**
- If uhid cannot be opened, BlueZ falls back to kernel HIDP (`device.c:1542-1547`). **[V]**
- HOGP (LE) **only** uses uhid: `src/shared/hog.c` builds on `src/shared/uhid.c` (code search). **[V]** BlueZ reads the descriptor from the GATT Report Map, turns notifications into `INPUT2`, and turns `GET/SET_REPORT` into ATT reads and writes of the Report characteristic. **[D]**
- Virtual-cable unplug forces the node to be destroyed (`device.c:173-195`). **[V]**

Linux has made the same choice NextBSD's maintainer made: the HID host runs in the daemon, and the kernel only provides a generic "make a HID device" transport. **[I]**

---

## 3. FreeBSD 15.1 and the other BSDs

### 3.1 What a hidbus transport implements

`sys/dev/hid/hid_if.m` defines these methods. **[V]**

| Method | Line | Meaning for a virtual transport |
|---|---|---|
| `intr_setup(dev, child, intr, ctx, rdesc)` | 49-55 | store hidbus's `hid_intr_t` callback; `rdesc->isize/osize/fsize` size the buffers |
| `intr_unsetup` | 60-63 | forget it |
| `intr_start` / `intr_stop` | 68-79 | gate delivery of input reports |
| `intr_poll` | 86-89 | used by hkbd under panic/kdb (`hkbd.c:447`); a userland-backed transport cannot poll, so it is a no-op |
| `get_rdesc` | 96-101 | copy out the descriptor; hidbus calls it at attach, sized by `hid_device_info.rdescsize` (`hidbus.c:358-367`) |
| `read` | 108-114 | "should not be used"; return `EOPNOTSUPP` |
| `write` | 120-125 | output report on the interrupt channel (hkbd LEDs) |
| `get_report` / `set_report` | 135-158 | control-channel round trip, may sleep |
| `set_idle` / `set_protocol` | 163-177 | forwarded or answered locally |
| `ioctl` | 183-188 | transport-specific; not needed |

The transport also creates a `hidbus` child and sets a `struct hid_device_info` (name, serial, idPnP, idBus, idVendor, idProduct, idVersion, rdescsize, autoQuirk; `hid.h:284-294`) as its ivars. Examples are `usbhid.c:725,842`, `iichid.c:1025,1233` and `hv_hid.c:302,439-445`. **[V]**

`hidbus_intr` broadcasts each input report to every top-level-collection child, inside the input epoch (`hidbus.c:559-588`). **[V]** If a device lacks an output pipe, the `HQ_NOWRITE` quirk turns `hid_write` into `set_report(OUTPUT)` (`hidbus.c:758-775`). **[V]**

### 3.2 Templates

- **hv_hid (Hyper-V)** is the smallest transport in the tree: 563 lines, implementing only `intr_setup/unsetup/start/stop` and `get_rdesc` (`hv_hid.c:538-548`). It already uses `BUS_VIRTUAL` (`:302`). It is the closest skeleton. **[V]**
- **usbhid** (905 lines) and **iichid** implement the full method set (`usbhid.c:875-889`, `iichid.c:1359-1373`) and show the synchronous get/set semantics. **[V]**
- **atopcase** (Apple SPI topcase) shows a transport where writes are mapped to set_report (`atopcase.c:449-458`). **[V]**

### 3.3 Does any BSD let userland create a HID device?

- **FreeBSD: no.** The only hidbus parents are the four in `hidbus.c:959-962`, and all of them are hardware. **[V]** `uinput(4)` creates **evdev** devices, not HID devices (`sys/dev/evdev/uinput.c`, node root:wheel 0600 at `:667-672`). **[V]** cuse creates character devices only and cannot create newbus devices; `cuse.c` never calls `device_add_child`. **[V]** webcamd's input path exports Linux input drivers as evdev nodes through cuse. **[D]** The `uhidd(8)` port is a libusb-based userland USB HID driver. It can publish a cuse "uvhid" node shaped like `uhid(4)` for consumers. It does not create hidbus devices. **[D]** A web search for a Phabricator review adding a userland-backed hidbus transport found only D27888, the original hidbus review. **[D, search not exhaustive]**
- **NetBSD** keeps the HID host **in the kernel**. `bthidev(4)` owns the L2CAP control and interrupt channels, with reconnect logic (`sys/dev/bluetooth/bthidev.c:97-111,248-278`). Userland `btdevctl(8)` does SDP and hands the kernel a proplib dictionary through `ioctl(BTDEV_ATTACH)` on `/dev/bthub` (`btdev.h:40-53`, `bthub.c:149-186`). That dictionary holds the descriptor, PSMs, addresses, vendor/product and link mode. **[V]** The shape (a property dictionary with the descriptor) is the same as Darwin's. Where the L2CAP channels live is the opposite of NextBSD's decision.
- **OpenBSD** removed its Bluetooth stack in 2014. **[D]**

### 3.4 How bthidd and vkbd do it today (what is being replaced)

- bthidd opens the L2CAP control and interrupt channels itself (`client.c`, `server.c`). It parses each input report with libusbhid's `hid_start_parse/hid_get_item` (`hid.c:204-205`). **[V]**
- **Keyboard:** it keeps a key bitmap and writes AT scancodes to `/dev/vkbdctl` (`session.c:108-118`, `kbd.c:340-460`). It reads LED state back from vkbd and sends it on the interrupt channel (`kbd.c:535-610`). vkbd is a cloned 0600 root:wheel node (`vkbd.c:176-193`). **[V]**
- **Mouse:** it sends `CONS_MOUSECTL` to the console, i.e. sysmouse (`hid.c:551,563`). With `-u` it also creates uinput keyboard and mouse devices (`bthidd.c:114-116`, `btuinput.c`). **[V]**
- **Not covered:** multitouch, digitizers, consumer and system control beyond what is hand-mapped, feature reports, and per-device evdev without `-u`. **[V]** (the parser handles only the pages listed in #216's research)

With vhid, all of this moves into the hidbus leaves the kernel already has. `bluetoothd` keeps only the HIDP framing. **[I]**

### 3.5 Keyboards and the console

`kbd_register()` adds every newly registered keyboard to kbdmux automatically, if kbdmux exists (`sys/dev/kbd/kbd.c:202-231`). kbdmux is in GENERIC on both arches (`amd64/conf/GENERIC:199`, `arm64/conf/std.dev:49`). **[V]** So an hkbd attached through vhid becomes a console and getty keyboard with no devd and no `kbdcontrol` step. **[I]** hkbd also sets `HIDBUS_FLAG_CAN_POLL` (`hkbd.c:977`). With no poll method on vhid, a Bluetooth keyboard will not work in ddb or at a panic. That is expected, and Darwin behaves the same way. **[I]**

---

## 4. Design proposal for NextBSD

### 4.1 Names

- **Kernel driver: `vhid`** (newbus `vhidN`, file `sys/dev/hid/vhid.c` in nextbsd-kernel `src-overlay`). The name is short, follows FreeBSD's convention, and does not collide with `uhid(4)`, FreeBSD's USB raw HID driver.
- **Control node: `/dev/hidresource`**, after Darwin's `IOHIDResource`. Each open creates one device, as each `IOServiceOpen` creates one `IOHIDResourceDeviceUserClient`.
- **Registry classes:** the parent is published as `IOHIDResource` under `IOResources`, and each `vhidN` as `IOHIDUserDevice`. That way `ioreg` shows the Darwin chain `IOResources → IOHIDResource → IOHIDUserDevice → hidbus → hkbd → eventN`.
- **Kext: `IOHIDUserDevice.kext`**, bundle id `org.nextbsd.iokit.IOHIDUserDevice` (org.nextbsd.*, never com.apple.*).
- **Userland:** later, an `IOHIDUserDeviceCreate`-compatible shim in nextbsd-userland `libIOKit`, built over the ioctls, so that `bluetoothd` and any future GNUstep or test tool use Apple's API names. **[I]**

### 4.2 Device node first, Mach user client later

Use a `/dev` node now (finding 1). Give it Darwin's six methods as ioctls, one for one, so a later `IOServiceOpen("IOHIDResource")` user client can call the same internal functions. **[I]** Event delivery uses `read(2)` plus `poll`/`kqueue`, so `bluetoothd` can drive it from a libdispatch read source. Later this can become a shared queue with a Mach notification port, as on Darwin, with no change to the protocol's semantics. **[I]**

### 4.3 Protocol

| Call | Darwin equivalent | Payload |
|---|---|---|
| `ioctl(VHIDIOCCREATE)` | `Create` | a packed **nvlist** using Apple's key names: `ReportDescriptor` (binary, ≤ 4096 B), `VendorID`, `ProductID`, `VersionNumber`, `CountryCode`, `Product`, `SerialNumber`, `Transport` (`"Bluetooth"`, `"BluetoothLowEnergy"`, `"Virtual"`), `RequestTimeout` (ms). nvlist is the format NextBSD's registry already uses (`iokit_hid.c:288-307`), and it plays the role of Darwin's serialised plist and NetBSD's proplib. Unknown or restricted keys are rejected, as in `IsIOHIDRestrictedIOKitPropertyDictionary`. Returns as soon as the device is queued for attach. |
| `write(2)` of one report, or `ioctl(VHIDIOCINPUT)` with a timestamp | `HandleReport` | an input report (report ID first when the descriptor numbers reports). Delivered through hidbus's `hid_intr_t` only between `intr_start` and `intr_stop`. Otherwise dropped and counted. |
| `read(2)` | the data queue | fixed header `{type, report_type, report_id, flags, token, length}` plus data. Types: `START`, `STOP`, `OPEN`, `CLOSE`, `OUTPUT` (from `hid_write`), `GET_REPORT`, `SET_REPORT` (with data), `SET_PROTOCOL`, `SET_IDLE`. This is the union of Darwin's queue header (`IOHIDResourceUserClient.h:82-89`) and uhid's events. |
| `ioctl(VHIDIOCREPLY)` | `PostReportResult` | `{token, error, length, data}`. Wakes the sleeping `get_report`/`set_report`. A late or unknown token returns `ESRCH` and is otherwise ignored. |
| `ioctl(VHIDIOCDESTROY)` | `Terminate` | detaches the device; the fd stays usable for a new CREATE, as with uhid |
| `close(2)` / process exit | `clientClose` / `clientDied` | the same as DESTROY (§4.5) |

Kernel-side rules. **[I]**
- **`hid_write`** (LEDs, rumble) enqueues an `OUTPUT` event and returns at once. That matches Bluetooth HIDP, where output reports are fire-and-forget DATA frames on the interrupt channel.
- **`get_report`/`set_report`** assign a token, enqueue the request, wake readers and `msleep` with a deadline. The default is 1000 ms, as on Darwin, overridable with `RequestTimeout`. Allow several requests in flight, keyed by token, as Darwin does, rather than uhid's one at a time. hmt, hconf and bcm5974 issue several at attach.
- **`set_protocol`/`set_idle`** are forwarded as events, and `bluetoothd` maps them to HIDP `SET_PROTOCOL` or replies success. SET_IDLE is deprecated for Bluetooth HID. **[D]**
- **Attach** runs from a taskqueue under `bus_topo_lock()`: `device_add_child(vhidN, "hidbus")` → `device_set_ivars(&hid_device_info)` → `device_probe_and_attach`. The reply ioctl and `write(2)` never take the topology lock (finding 2).
- **`hid_device_info`:** `idBus = BUS_BLUETOOTH` for a privileged creator that asked for Bluetooth or BLE, otherwise `BUS_VIRTUAL`. `name` and `serial` come from `Product` and `SerialNumber` (the serial should be the remote BD_ADDR, as Linux puts it in `uniq`). `rdescsize` comes from the descriptor.
- The file declares `DRIVER_MODULE(hidbus, vhid, hidbus_driver, 0, 0)` itself (finding 5), plus `MODULE_DEPEND(vhid, hid/hidbus/evdev)`.

**Report descriptor fixups.** Descriptor fixups belong in `bluetoothd`, which hands vhid a corrected `ReportDescriptor` at CREATE. Bluetooth keyboards with broken descriptors are the main case. Report-format translation, needed for Apple devices, belongs in a kernel leaf (§5.2). **[I]**

### 4.4 IORegistry and Transport

- `vhidN` and its `hidbus` child appear automatically: the registry walks the live newbus tree (`iokit_registry.c:1-30`). The parent `IOHIDResource` node can attach under `nexus`, or be published as a virtual entry under `IOResources` with `ioreg_publish_virtual()` (`ioregistry.h:238-259`). The second option matches Darwin's tree more closely. **[V/I]**
- The evdev nodes the leaves create are published by `iokit_hid.c` as `IOHIDDevice` with `Transport = "Bluetooth"`, parented to `hkbdN`/`hmsN`/`hmtN`. The only condition is the topology lock (§4.3). **[V]**
- **HOGP gap:** add one rule to `iokit_hid_transport()`. When the evdev parent chain reaches a `vhid` device, use that device's stored `Transport` string, so that `"BluetoothLowEnergy"` survives. That is about 20 lines in `iokit_hid.c` plus an accessor in vhid. **[I]**
- The IOCatalogue matcher already turns `hidbus` children into `IOHIDDevice` VendorID/ProductID and PrimaryUsage words (`iokit_catalogue.c:1164-1172`, `iocatalogue.h:55-72`), so leaf kexts such as Hcons, Hsctrl and Bcm5974 autoload for vhid devices too. **[V]**

### 4.5 Process death, permissions and abuse

- **Cleanup:** each open stores its device in `devfs_set_cdevpriv()`. The destructor runs on last close, including when the process dies. It marks the device dying, fails all pending get/set requests with `ENXIO` (the equivalent of Darwin's `cleanupPendingReports`), then detaches hidbus from the taskqueue under `bus_topo_lock()`. The leaves detach normally: hkbd unregisters from kbdmux and evdev unregisters, so `iokit_hid` retires the entry. **[I]** launchd restarting `bluetoothd` therefore makes devices disappear and reappear, which is the Darwin behaviour. A `persist` option like BlueZ's is not needed at first. **[I]**
- **Permissions:** `/dev/hidresource` is root:wheel 0600, like uinput and vkbd (`uinput.c:667-672`, `vkbd.c:191-193`). CREATE also checks a privilege before allowing `BUS_BLUETOOTH`/BLE transports; without it the device is forced to `BUS_VIRTUAL`, mirroring finding 4. `bluetoothd` runs as root under launchd. When NextBSD gains entitlements, the check can become `org.nextbsd.hid.user-access-device`. **[I]**
- **Limits:** per-fd queue bound (drop the oldest OUTPUT event and count it), descriptor ≤ 4096 B, report ≤ 4096 B, and a cap on devices per credential. Expose counters as sysctls in the style of Darwin's debug properties (`IOHIDResourceUserClient.cpp:1205-1213`). **[I]**

### 4.6 Kext or compiled in

vhid is a software device, so the kext autoload rule (hardware drivers leave the kernel only if they autoload) does not hold it in the kernel. Non-hardware kexts "load on request". **[V, memory rule]** The recommendation is **IOHIDUserDevice.kext, loaded on request by `bluetoothd`**, through kextd or `kldload` by bundle id, before the first CREATE. **[I]**
- **Source:** `src-overlay/sys/dev/hid/vhid.c` plus `sys/modules/hid/vhid/Makefile` in nextbsd-kernel. Wrapper: `IOHIDUserDevice/kext.env` in nextbsd-kernel-extensions, with `KEXT_CATEGORY` set to a non-hardware category and no personalities.
- Its dependencies (hid, hidbus, evdev, hkbd, hms, hmt, hconf) are all compiled in today (`config/NEXTBSD:242-262`; GENERIC). **[V]**
- The earlier blocker, kernel#236 (kldload of a statically linked module returning `ENOENT`), is closed. **[V]**
- The Darwin-faithful alternative is a personality on `IOResources`, as `IOHIDResource` has (`Info-IOHIDFamily.plist:99-111`). The NextBSD matcher has no IOResources provider, so that would need matcher work for little gain. **[I]**

### 4.7 Size estimate

- `vhid.c` is about 800–1000 lines. For comparison: hv_hid is 563 with no get/set; Linux `uhid.c` is 819; Darwin's user client is 1456 and its device 352. A header with ioctls and the event struct adds about 120. **[I]**
- The `iokit_hid.c` Transport tweak is about 20 lines. The module Makefile and kext wrapper are about 30. **[I]**
- An optional `libIOKit` `IOHIDUserDevice` shim is about 400 lines. **[I]**
- The HIDP host in `bluetoothd` (L2CAP PSM 0x11/0x13, handshakes, DATA framing, GET/SET_REPORT, virtual-cable unplug, reconnect) is about 800–1200 lines. That belongs to another ticket. **[I]**
- Total for the transport: about one medium kernel PR plus one small kext-repo PR. **[I]**

### 4.8 What CI can show (no new tests)

- **Build:** the kernel or kext lane compiles vhid on amd64 and arm64, so `hid_if` conformance and the `DRIVER_MODULE` wiring are build-checked. **[I]**
- **Boot:** the pinned nextbsd-ci smoke boot proves nothing regressed. As a kext, vhid is not loaded in CI at all, because nothing requests it. If compiled in instead, only `/dev/hidresource` and the `IOHIDResource` node would appear. No existing test opens it. **[I]**
- **Behaviour** (hkbd attaching, kbdmux, the registry chain, get/set round trip) is not covered by CI. Per the rules, that is accepted. It can be checked by hand on any NextBSD VM, without a radio, by a short program that opens `/dev/hidresource` and sends a standard boot-keyboard descriptor. Such a program must not be added as a CI test. **[I]**

---

## 5. Risks

### 5.1 Keyboards before login

- kbdmux pickup is automatic (§3.5), so a Bluetooth keyboard works at getty and loginwindow **once `bluetoothd` is running and the device has reconnected**. Nothing earlier works: not the loader, not single-user, not ddb. This matches Darwin, where Bluetooth keyboards depend on bluetoothd. **[I]**
- `bluetoothd` should be a boot-time launchd job (`RunAtLoad`) that reconnects bonded HID devices at startup, as BlueZ's reconnect and NetBSD's `BTHID_RECONNECT` do (`bthidev.c:102,275-278`). **[V/I]**
- Normal boot must stay silent: vhid and the leaves must not print on attach. hkbd and hms do print attach lines on non-verbose boot today for USB too, so check how the silent-boot work handles those. **[I]**

### 5.2 Apple Magic Mouse and Magic Trackpad

- **Magic Trackpad 2 (05ac:0265):** bcm5974 has the USB variant (`bcm5974.c:218,397,493`) but only USB and SPI bus IDs (`:407-419`). Add a `BUS_BLUETOOTH` entry and the Bluetooth report header, which differs from USB's. The Linux `hid-magicmouse` driver handles both. **[D]** The mode-switch feature report (`bcm5974.c:600-615`) then runs through vhid's get/set round trip. That is a NextBSD kernel patch to Bcm5974.kext, never upstreamed. **[I]**
- **Magic Trackpad 1 (05ac:030e) and Magic Mouse 1/2 (05ac:030d, 0269):** there is no FreeBSD kernel driver. A small hidbus leaf (say `hmagic`) matched on VendorID/ProductID is the Darwin shape, since Apple matches its multitouch drivers by vendor and product. It emits evdev MT type-B events, and the matcher would autoload it as a kext. **[I]**
- Translating these in `bluetoothd` (descriptor fixup plus report rewrite to a Precision Touchpad layout) would also work, but it puts device-specific parsing back in the daemon, which is what the re-plan is trying to undo. **[I]**
- nextbsd-userland#216 must be rewritten for this route, with its "upstream when stable" step removed. **[V]**

### 5.3 HOGP (LE HID)

- The same transport carries HOGP: the descriptor comes from the GATT Report Map, input from notifications, and get/set from ATT reads and writes on Report characteristics with their Report Reference IDs. BlueZ uses one uhid path for both Classic and LE. **[V/D]**
- Needed: the `"BluetoothLowEnergy"` Transport (§4.4), and a longer default `RequestTimeout` for LE, where connection intervals make ATT round trips slower than L2CAP control transactions. **[I]**
- Encryption and bonding must be in place before CREATE, or a spoofed peripheral could inject keystrokes. BlueZ limits input connections to bonded devices by default (`input.conf:26`, `ClassicBondedOnly=true`). **[V/D]**

### 5.4 Others

- **Deadlock:** a leaf calling get/set while holding the topology lock while the daemon is blocked in something that needs that lock. Mitigation: the reply path takes only vhid's own mutex, and `bluetoothd` never calls registry ioctls that take Giant from its HID-reply thread. **[I]**
- **Stuck keys** when the link drops mid-keypress: on destroy, vhid should inject an all-zero input report for each input report ID before detaching, as Linux and Darwin effectively do when they terminate the device. **[I]**
- **Timeouts during attach:** if `bluetoothd` is slow, hmt's attach-time GET_REPORTs time out (1 s each) and hmt may fall back or fail. `bluetoothd` must serve the vhid fd from a thread or queue that is not blocked on L2CAP connects. **[I]**
- **Fake keyboards:** a compromised root process can type into the console. That is no worse than uinput or vkbd today. Gating Bluetooth transports on a privilege leaves room for an entitlement later. **[I]**
- **vkbd removal:** nothing else in base uses vkbd ("only bthidd used it", `decisions.tsv`). Removing it removes the only AT-scancode injection path. **[V]**

---

## 6. Recommendation in one paragraph

Build `vhid`, a hidbus transport in nextbsd-kernel `src-overlay` shipped as `IOHIDUserDevice.kext` and loaded on request. Use hv_hid as the skeleton and Darwin's `IOHIDResourceDeviceUserClient` as the contract. It provides a root-only `/dev/hidresource` with one open per device; CREATE with an Apple-keyed nvlist; input by `write`; out, get and set events by `read`, matched by token and answered by ioctl with a 1 s default timeout; attach and detach on a taskqueue under the topology lock; and teardown on close. Classic Bluetooth HID needs nothing else in IOKit: `Transport = "Bluetooth"`, the `IOHIDDevice` entries, kbdmux pickup and leaf-kext autoload already follow from `BUS_BLUETOOTH`. LE needs a small Transport hook in `iokit_hid.c`. Apple Magic devices need kernel leaf work (Bluetooth IDs in bcm5974, plus a Magic Mouse/Trackpad 1 leaf), not a daemon-side translator. Add a Mach `IOServiceOpen` user client and an `IOHIDUserDeviceCreate` shim when NextBSD gains IOKit user clients. **[I]**
