# E93 audit 2: IOGraphics as the model

Epic: [nextbsd/nextbsd#1060](https://github.com/nextbsd/nextbsd/issues/1060). Plan: [E93 Flicker-free boot, the XNU way](E93-Flicker-Free-Boot-Plan). Read-only audit, 2026-12-25.


Sources read:
- IOGraphics: apple-oss-distributions/IOGraphics, tag IOGraphics-600. Paths below are relative to `IOGraphicsFamily/`.
- xnu: `xnu` (xnu-12377.121.6).
- `nextbsd-kernel` @034a2a6 (2026-12-24).
- `nextbsd-kernel-extensions-graphics` @8a99c82 (2026-12-21).
- `apps-windowserver` @c62d7f3.

Anything marked **[unverified]** comes from memory and was not checked in source.

---

## 1. IOFramebuffer lifecycle and the console

**start() does not touch the hardware.** `IOFramebuffer::start` (IOFramebuffer.cpp:4761-4865) only does setup:
- allocates the private state
- creates or looks up the IOFBController for its dependent ID (`copyController(kDepIDCreate)`, :4813)
- joins the PM tree
- adds itself, sorted by path, to `gStartedFramebuffers`
- calls `registerService()` (:4859)

No mode is set and the console does not move.

**IOBootFramebuffer is the stand-in, scored to lose.** It probes only a provider that has `AAPL,boot-display` and a non-zero `PE_Video` base (IOBootFramebuffer.cpp:42-68). It sets `*score = 0`, so any vendor driver on the same nub wins. All of its methods report the single mode the booter left, read from `getPlatform()->getConsoleInfo()` (:72-240). Its `isConsoleDevice()` is simply "my provider has `AAPL,boot-display`" (:243-248).

**The framebuffer is opened only by WindowServer.** `open()` has two callers:
- `newUserClient(kIOFBServerConnectType)` (:4012-4026)
- the open-all-dependents loop inside `open()` itself (:9345, then `postOpen` at :9366)

The kernel never opens a framebuffer by itself. Until WindowServer connects, the console stays on the booter's framebuffer, and no connect interrupt is even registered.

**Order of events when WindowServer connects:**
1. `waitQuietController()` (:3883-3948) waits up to 15 s for the parent IOPCIDevice to go quiet, and only before the controller's first open (:3901-3906).
2. If this is the console framebuffer, or there is none yet: `setPlatformConsole(0, kPEReleaseScreen)` (:4017-4019).
3. `open()` (:8940-9330):
   - `isConsoleDevice()` makes this the console fb (:9107-9108), then `kPEDisableScreen` (:9109-9110). This pauses the console; it does not clear it.
   - `enableController()`, the vendor hook (:9128-9140).
   - registers the VBL interrupt (:9203-9208), the connect interrupt (`connectChangeInterrupt`, :9254-9258) and the DP interrupt.
   - adds `deferredSpeedChangeEvent` to the workloop (:9303-9306).
   - `updateOnline()`, then `displaysOnline(true)`, which creates IODisplayConnect (:9311-9327).
4. `postOpen()` (:9793) calls `initFB()` (:9666-9790).

**How the boot mode is inherited.** The family never calls `setDisplayMode` on open. It does this instead:
- `initFB` and `doSetup` (:10670-10857) ask the driver `getCurrentDisplayMode()` → `getPixelInformation()` → `getApertureRangeWithLength()`, and map that memory.
- The vendor driver therefore has to report the mode the firmware left running. This is a driver duty; the family has no generic readout.
- If the driver's geometry equals the platform console's `PE_Video` (:9746-9759), the family repaints the boot gray and logo into the new mapping (`IOFramebufferBootInitFB`, :2322, called at :9763-9770). The gray is `0xbfbfbf`, i.e. `kIOFBBootGrayValue` (IOGraphicsPrivate.h:175); it is black for black-boot (:4631).
- It then sets `refreshBootGraphics`.
- `kIOFBNeedsRefreshKey` and `needsInit` (:9799-9809) decide whether to repaint at all. A value of 2 means "WindowServer said the contents are good; skip".
- Finally `doSetup` → `findConsole()` (:10487-10563) picks the console fb (backlit display first) and sends:
  - `kPEReleaseScreen` + `kPEEnableScreen` with the new `PE_Video` (:10545-10548)
  - `kPERefreshBootGraphics` (:10556)

  The xnu console now draws into the new VRAM with the same pixels on screen.

**`setDisplayMode` is called in only these places:**
- `matchFramebuffer` (:7979), for mux/alias rematch
- the offline mode in `processConnectChange` (:7741)
- WindowServer's `extSetDisplayMode` (:10900ff → :10981)

**`getStartupDisplayMode`** is a driver virtual (IOFramebuffer.h:673). The family itself never calls it (:12861-12866 is the default stub). It is only exposed through `extSetStartupDisplayMode` (:2714), which userland uses to persist the boot mode for EFI. It is not part of the handoff.

**`checkDeferredCLUTSet`** (:3672-3743) flushes a CLUT write that was deferred to VBL. It is called from `suspend()` and the VBL path. This is legacy.

**What the xnu console does with each op** (osfmk/console/video_console.c:2797-3050):

| Op | What it does |
|---|---|
| `kPEReleaseScreen` (:3006-3020) | `gc_acquired=FALSE`, text off, progress stopped. WindowServer owns the pixels. |
| `kPEAcquireScreen` (:2944-2972) | Restarts progress/text after a delay of `vc_acquire_delay`. After a release this is `kProgressReacquireDelay` = 12 h (:221), so effectively never. |
| `kPEDisableScreen` / `kPEEnableScreen` (:2974-2984) | `gc_pause()` around a framebuffer swap. |
| `kPERefreshBootGraphics` (:3026-3047) | Redraws the progress meter. |

**When WindowServer exits or crashes:**
1. `IOFramebufferUserClient::clientClose` → `terminate()` (IOFramebufferUserClient.cpp:165-173).
2. `extClose` (:10244) → `closeWork` on the system workloop → `close()` (:10264-10386).
3. `close()` sets `fWsWait`, `kIOFBNeedsRefreshKey`, and on some Intel/NVIDIA configurations fills the screen black (:10290-10350).
4. If this is the console fb, is powered, and is not accelerator-backed, it sends `setPlatformConsole(0, kPEAcquireScreen)` (:10356-10361).
5. `fServerConnect = NULL` (:10385). A new WindowServer can then connect, and the console stays off.

---

## 2. Connect-change path and how flaps are coalesced

The design is a counter plus an acknowledgement. There is no debounce timer.

1. **Interrupt.** The driver calls the `connectChangeInterrupt` proc it registered (:8878). `connectChangeInterruptImpl` does `OSIncrementAtomic(&controller->fConnectChange)` and `startThread()` (:8860-8876). Nothing else runs in interrupt context.
2. **System work.** `IOFBController::computeState` (:1520-1615) sets `fNeedsWork` when `fConnectChange` is non-zero. `checkConnectionWork` (:1762-1867):
   - forces a DP retrain if the display is captured
   - otherwise calls `messageConnectionChange()` (:1869-1932)
3. **Message.** `messageConnectionChange` sends `kIOMessageServiceIsSuspended` (args: regID, count) to fb0's interest clients only when all three hold (:1885):
   - `lastMessagedChange != fConnectChange`
   - no message is already outstanding (`fFbs[0]->messaged`)
   - `fWsWait == 0`, i.e. WindowServer has said `kIOFBWSStartAttribute` (:11342-11365)

   It then records `fLastMessagedChange = connectChange`.
4. **WindowServer processes.** WindowServer calls `extProcessConnectionChange` (:7530-7637):
   - if `lastProcessedChange != fConnectChange`: `destroyDisplayConnects()` (:7608), then `processConnectChange(fg)` (:7640ff)
   - that runs `suspend(true)`, then `getAttributeForConnection(kConnectionChanged)` (the driver re-probes), then `updateOnline()`, then `displaysOnline(true)` → `IODisplayWrangler::makeDisplayConnects` (:7840-7856)
5. **WindowServer acks.** WindowServer calls `extEndConnectionChange` (:7476-7527), which clears `messaged`, sets `fLastFinishedChange = fLastMessagedChange` and calls `startThread()`. If more interrupts arrived meanwhile, the counter has moved, so exactly one more message is sent.

**Coalescing:** any number of flaps while one message is outstanding collapse into a single follow-up message. Before WindowServer exists, `fWsWait` stops all messages.

**IODisplayWrangler** (IODisplayWrangler.cpp):
- `makeDisplayConnects` (:236-256) creates one IODisplayConnect (connection 0) and calls `registerService(kIOServiceSynchronous)`.
- `destroyDisplayConnects` (:259-289) calls `PMstop` on each IODisplay and `terminate`s it synchronously.
- Matching IODisplay subclasses (AppleDisplay, AppleBacklightDisplay) is ordinary IOKit personality matching on `IODisplayConnect` (Info-IOGraphicsFamily.plist:29-50).

**Timed parts that NextBSD should not copy:**
- `kIOFBConnectInterruptDelayKey` (:9243-9258): a per-platform interrupt delay
- the DP `IOTimerEventSource` (:9259-9263)
- the 15 s `waitQuiet`
- `IODisplayWrangler::serverStart` → `waitForService` with 120 s (:184-202)
- clamshell probe delays

---

## 3. IODisplay, EDID and modes

**`IODisplay::start`** (IODisplay.cpp:533ff):
- reads `kConnectionFlags` into `IODisplayConnectFlags` (:562-567)
- if `IODisplayEDID` is not already set, calls `readFramebufferEDID()` once (:569-574)
- parses only vendor, product and serial (:576-616)
- writes the EDID to NVRAM for fast boot (`IODisplayUpdateNVRAM`, :325-339)

**`readFramebufferEDID`** (:844-913):
1. requires `kConnectionSupportsHLDDCSense` and `hasDDCConnect()`
2. `getDDCBlock(conn, 1, kIODDCBlockTypeEDID)`, then one call per extension block; it stops if a block repeats block 0
3. `setProperty(kIODisplayEDIDKey, OSData)`

There are no retries in IODisplay. The default `IOFramebuffer::getDDCBlock` (:13512-13570) bit-bangs I2C with up to 2 timeouts and 4 bad checksums. Vendor drivers override it.

Because a connect change destroys and recreates IODisplay, the EDID is read exactly once per connect.

**Display parameters.** `IOFramebufferParameterHandler` is set as `IODisplayParameters` on the fb (:9321-9323). IODisplay merges handlers (`searchParameterHandlers` :346, `addParameterHandler` :738, `doIntegerSet` :1427). These cover brightness, overscan and similar.

**Modes are built in userland, not the kernel.** IOKit's IOGraphicsLib parses `IODisplayEDID`, builds timings and pushes them back in two ways:
- `setDetailedTimings` (driver virtual, IOFramebuffer.h:759)
- the `IOFBConfig` / `IOFBModes` property through `setProperties` (IOFramebuffer.cpp:11670-11690; read back by `getConfigMode`, :10579)

**[unverified]** IOGraphicsLib (`IOFBGetDisplayModes`, the EDID parser) lives in IOKitUser, not in this repo; `tools/modelist.c`/`ceamodes.c` are only test tools.

For NextBSD, drm_edid.c already parses EDID in the kernel, so the mode list can simply be published as a property.

---

## 4. Minimum subset NextBSD needs

| Need | Classes / entries | Methods / behaviour | Properties / messages |
|---|---|---|---|
| Boot-mode adoption | IOFramebuffer (one per CRTC/connector head), provider = GPU nub | driver `getCurrentDisplayMode` reports the live mode; `getPixelInformation`, `getApertureRange`; family maps it and repaints boot graphics only if geometry ≠ PE console or contents unknown | `IOFBNeedsRefresh`, `IOFBCurrentPixelCount`-style current mode, `IOFBIsConsole`-style boolean (name TBD) |
| Console handoff | platform expert (exists) | open: Release + Disable; adopt: Enable/BaseAddressChange + RefreshBootGraphics; close/death: Acquire | – |
| WindowServer open/close | exclusive "server connect" per fb; death of the holder = close | `open()` refuses a second holder (`kIOReturnExclusiveAccess`); close on port death | – |
| EDID publication | IODisplayConnect + IODisplay child per connected connector | EDID read once at connect; destroy/recreate on change | `IODisplayEDID` (binary), `IODisplayConnectFlags`, vendor/product/serial, `IOFBModes`-like mode list |
| Notifications | IOKit publish/terminate on IOFramebuffer and IODisplay; interest on fb | counter + message + ack (`kIOMessageServiceIsSuspended`, process, end) | `kIOMessageServiceIsSuspended` with (regID, count) |
| Coalescing | IODisplayWrangler role (one per system) | counter/ack; no timers | – |

**Legacy; skip all of it:**
- CLUT and deferred CLUT (`checkDeferredCLUTSet`, `setCLUTWithEntries`)
- gamma sync
- hardware cursor shmem / evScreen (`StdFBShmem_t`, :4867ff)
- DDC bit-bang (`setDDCClock`/`readDDCData`, IOI2CInterface)
- `getAppleSense`, `connectFlags` sense codes
- NDRV and all of `IONDRVSupport/`
- PowerPC/OpenFirmware `AAPL,*` gray-page
- mux/alias GPU switching (`fAliasID`, `matchFramebuffer`)
- AppleGraphicsControl
- clamshell, preview/hibernate images
- the kdebug/GTrace instrumentation
- WSAA attributes
- `IOFBController` multi-dependent linking (keep only the counter part)

---

## 5. How a driver plugs in, and a DRM bridge

**A subclass must implement these pure virtuals** (IOFramebuffer.h:516-584):
- `getApertureRange`
- `getPixelFormats`
- `getDisplayModeCount`
- `getDisplayModes`

**In practice it also implements:**
- `getInformationForDisplayMode`, `getPixelFormatsForDisplayMode`, `getPixelInformation`
- `getCurrentDisplayMode`, `setDisplayMode`
- `enableController`, `isConsoleDevice`
- `getAttribute`/`setAttribute` (power, hardware cursor)
- `getConnectionCount`
- `getAttributeForConnection`/`setAttributeForConnection`: `kConnectionEnable`, `kConnectionFlags`, `kConnectionChanged` (the re-probe), `kConnectionSupportsHLDDCSense`
- `hasDDCConnect`, `getDDCBlock`
- `registerForInterruptType` (connect, VBL), `unregisterInterrupt`, `setInterruptState`
- `getTimingInfoForDisplayMode`, `validateDetailedTiming`, `setDetailedTimings`
- optionally `setGammaTable` (IOFramebuffer.h:594-967)

**Mapping drm-kmod state onto those methods.** The mechanics are standard Linux DRM; the per-driver details are marked.

| IOFramebuffer | DRM source |
|---|---|
| `getCurrentDisplayMode` | `crtc->state->active` + `crtc->state->mode` after hardware-state readout, matched to an entry in `connector->modes` |
| `getPixelInformation` | primary `plane->state->fb`: `format->format`, `pitches[0]`, width/height |
| `getApertureRange` | physical address of the scanout BO, which must be CPU-linear and contiguous:<br>• i915: stolen/GGTT BIOS fb<br>• amdgpu: VRAM BAR<br>• vc4: CMA |
| `getDisplayModeCount/Modes`, `getInformationForDisplayMode` | `connector->modes` (from `drm_helper_probe_single_connector_modes`) |
| `setDisplayMode` | an atomic commit (`mode_blob` + crtc/plane/connector) |
| `getAttributeForConnection(kConnectionEnable/Changed)` | `connector->status`; Changed = `drm_helper_probe_detect` |
| `getDDCBlock` / `hasDDCConnect` | the cached `connector->edid_blob_ptr` (or `drm_edid` read once through `connector->ddc`), never a second I2C read |
| connect interrupt | the existing `drm_connector_hotplug` eventhandler (drm-kmod patch 0007), or a hook in `drm_kms_helper_hotplug_event`; this does only `fConnectChange++` |
| VBL interrupt | `drm_crtc_handle_vblank` |
| `setGammaTable` | `GAMMA_LUT` (optional) |
| WindowServer "open" | equivalent to `drm_set_master` (drm-kmod 0009 already raises `pe_drm_master`) |

**Per-driver boot-mode adoption:**
- **i915:** hardware-state readout plus `intel_initial_plane_config` (BIOS fb inherit), with fastboot on by default on newer generations **[unverified per generation]**. This is the best case.
- **amdgpu:** DC "seamless boot" exists only for some APUs/eDP **[unverified]**. Otherwise it reprograms, so a repaint of the splash is needed (what drm-kmod 0010 does today).
- **vc4 (Pi 5):** the Linux vc4 driver does not read back the firmware HVS state **[unverified]**, so a full modeset at attach is expected. It needs a firmware-mode adopt hook, or it must accept a repaint into an equal-geometry buffer.
- **nvidia-drm:** modesetting lives in the closed nvidia-modeset. Its adoption of the EFI mode is **unknown**.

**DRM behaviour to suppress:**
1. fbdev emulation and the vt takeover (`linux_fb.c` registration, `vt_drmfb`, `vt_freeze_main_vd`). The IOFramebuffer bridge owns the console move.
2. `drm_kms_helper_poll` (`drm_kms_helper_poll_init`, roughly a 10 s output poll for connectors without hotplug detect) **[unverified period]**: poll=0.
3. The in-kernel client re-probe and modeset on hotplug (`drm_client_dev_hotplug` → the fb_helper hotplug event). Without fbdev there is no client.
4. EDID re-reads on every probe. Probe once per counter step, inside the WindowServer-driven process step.
5. `drm_aperture_remove_conflicting_*` killing efifb before adoption.
6. The devctl `HOTPLUG` notifies (already unused).

---

## 6. NextBSD kernel IOKit today

**What exists. All of it is C, and none of it is C++ or libkern.**

- **`src-overlay/sys/dev/iokit/iokit_registry.c` (K1)**
  - a read-only IORegistry view over newbus, plus "virtual entries" (`ioreg_publish_virtual` / `ioreg_retire_virtual` / `ioreg_update_virtual`; ioregistry.h:263-301)
  - ARRIVE/DEPART/MATCHED watch notifications sent over Mach (compat/mach/iokit_notify.c), coalesced until quiesce (iokit_registry.c:1660-1710, 2017-2070)
  - interest messages (`ioreg_message_entry`/`_device`)
  - computed properties
- **`iokit_catalogue.c` (K2/K3):** personalities pushed from kextd; on `device_nomatch` it finds and loads the kext. The kexts are FreeBSD `.ko` drivers whose personalities are match tables, e.g. `graphics/vc4_kms/VideoCore6KMS.iokitpersonalities`.
- **`iokit_platform.c` + `video_console.c` (E19):**
  - `PE_initialize_console` and `initialize_screen` with xnu op names and semantics (iokit_platform.c:69-90; video_console.c:694)
  - the `pe_console_op` / `pe_drm_master` eventhandlers that drm.ko calls by name (iokit_platform.c:381-418)
  - the first DRM master turns into `kPEReleaseScreen` (:401-407)
- **`iokit_drm.c`:** `drm_connector_hotplug` → `kIOMessageServicePropertyChange` on the `drmn` newbus entry, through a bounded taskqueue (iokit_drm.c:79-136). It does no counting and no ack.
- **`iokit_pmroot.c`, `iokit_hid.c`, `iokit_usb.c`, `iokit_powersource.c`:** other publishers that follow the same virtual-entry pattern.
- **drm-kmod patches** (`nextbsd-kernel-extensions-graphics/graphics/drm-kmod-patches`):
  - 0007: hotplug eventhandler
  - 0009: console handoff, done at fbdev registration through the vt backend switch
  - 0010: repaint the splash into a new fbdev buffer
  - 0011: freeze becomes a Disable/Enable pair; i915 BIOS fb stays live
  - 0012: minor eventhandlers

  These patches drive the console move from the FreeBSD vt/fbdev path, using Darwin op names. That is the shape E93 is meant to replace.
- **WindowServer** still polls `/dev/dri/card*` every 200 ms until a connected display appears (apps-windowserver server/drm.c, around :1340-1385, `usleep(200*1000)`), then calls `drmSetMaster` (:1413).

**What is missing:**
- No libkern C++ runtime (OSObject/OSMetaClass/OSDictionary), IOService class hierarchy, in-kernel matching of C++ drivers, IOWorkLoop/IOCommandGate/event sources, IOMemoryDescriptor, or IOUserClient/`io_connect_method`. A grep for OSMetaClass/IOWorkLoop/IOUserClient in nextbsd-kernel returns nothing; the only hits in the org are userland kext_tools headers.
- Registry properties support only string, number and bool (iokit_registry.c:423-431). There is **no binary/OSData type**, so `IODisplayEDID` cannot be published yet.
- No IOFramebuffer, IODisplayConnect or IODisplay entries; no exclusive open with close-on-death; no connect counter/ack protocol; no driver-facing framebuffer ops interface.

---

## 7. Options

### Option A: port IOGraphics C++ onto a real libkern/IOKit in the kernel
- **Pros:** the actual XNU code, and future Apple-shaped drivers fit.
- **Cons:**
  - needs a C++ kernel runtime plus OSObject collections, IOService matching/termination, workloops and gates, IOMemoryDescriptor, IOUserClient + MIG, and the IOPM tree
  - IOFramebuffer.cpp alone is 15.4k lines, tied to IOPCIDevice, AppleGraphicsControl, NVRAM, cursor shmem and kdebug
  - APSL-licensed code inside the kernel (licence review needed)
  - it duplicates the C IORegistry already shipped
- **Effort / risk:** XL+; very high risk.

### Option B: a minimal IOFramebuffer/IODisplay family in C inside nextbsd-kernel (`dev/iokit/iokit_graphics.c`)
- **What it contains:**
  - virtual entries with the same class names and keys (`IOFramebuffer`, `IODisplayConnect`, `AppleDisplay`/`IODisplay`, `IODisplayEDID`, `IODisplayConnectFlags`, `IOFBNeedsRefresh`)
  - a `struct iofb_ops` C vtable that kexts register: current_mode, pixel_info, aperture, modes, connection_status, edid, set_mode, power
  - an `fConnectChange` counter, an `IODisplayWrangler`-role message, and process/end acks driven from a per-GPU taskqueue
  - an exclusive "server open" (ioctl on `/dev/iofbN` or a Mach call); holder death = close → `kPEAcquireScreen`
  - console moves through the existing `PE_initialize_console`
- **Prerequisite:** binary properties in the registry.
- **Pros:**
  - builds on K1/K2 and E19 code that already works
  - it is the same pattern as pmroot/hid/usb
  - WindowServer uses the existing `IOServiceAddMatchingNotification` path
  - no polling
- **Cons:** not Apple's code, so the semantics must be written down carefully.
- **Effort / risk:** M-L; medium risk.

### Option C: driver binding, one per driver (IntelGraphics, AMDGraphics, VideoCore6KMS, NVIDIA)
Each kext implements `iofb_ops` against its own driver internals.
- **Pros:** best boot-mode adoption, since it can use i915's initial plane config or vc4 firmware state directly.
- **Cons:** four codebases, and nvidia-drm is closed, so its adoption is limited.
- **Effort / risk:** L per driver.

### Option D: one generic drm→IOFramebuffer bridge inside drm.ko (a drm-kmod patch)
- **What it does:**
  - one IOFramebuffer per active CRTC, built from atomic state and connector helpers
  - EDID taken from `connector->edid_blob_ptr`
  - the hotplug hook only increments the counter
  - fbdev, poll and client hotplug are disabled
  - each driver supplies only an optional `adopt_boot_mode()` hook
- **Pros:** one place, covers bochs/virtio/vmwgfx for free, and replaces patches 0009-0011.
- **Cons:** the quality of adoption still depends on each driver's hardware-state readout.
- **Effort / risk:** M plus S per adopt hook.

### Recommendation
Do **B + D**. Use C only as per-driver adopt hooks: i915 first, then vc4 (Pi 5), then amdgpu. nvidia-drm is best-effort with a repaint fallback.

Order of work:
1. binary registry properties
2. `iokit_graphics.c` (family, counter/ack, exclusive open)
3. drm.ko bridge, retiring the fbdev/vt console path (drm-kmod 0009-0011)
4. WindowServer switches from the 200 ms poll to a matching notification on `IOFramebuffer` plus interest on `kIOMessageServiceIsSuspended`

Reject A.
