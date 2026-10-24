# Audit 03: the kext format and loading model, Darwin vs NextBSD

> Audit for the [E21 FreeBSD module → kext conversion plan](E21-FreeBSD-Module-Kext-Conversion-Plan), 2026-10-24. Read-only research; nothing was changed or triggered.

Angle: how kexts are laid out and loaded on Darwin/macOS, how each piece maps onto NextBSD's FreeBSD-15 linker (kld), and a recommended loading architecture for converting every `.ko` into a `.kext`. Covers kernel-requested loads (nextbsd-kernel#52, #236) and early loading.

Date: 2026-10-23. Sources were read at these revisions:

| Source | Revision | Local copy |
|---|---|---|
| `nextbsd/nextbsd-kernel` | `main` HEAD (shallow) | shallow clone |
| `nextbsd/nextbsd-kernel-extensions` | `main` HEAD | shallow clone |
| `nextbsd/nextbsd-userland` `src/kext_tools` | `main` HEAD (sparse) | shallow clone |
| `nextbsd/nextbsd` `build.sh` | `main` HEAD | shallow clone |
| FreeBSD `releng/15.1` (`kern_linker.c`, `module.h`, `vfs_init.c`, `subr_firmware.c`, `kldxref.c`, `stand/common/module.c`, net80211, ng_socket, linuxkpi `kmod.h`) | `releng/15.1` | shallow clone |
| Apple `xnu` `libkern/c++/OSKext.cpp`, `OSKextLib.h`, `OSKextLibPrivate.h`, `IOCatalogue.cpp`, `bootstrap.cpp`, `vfs_syscalls.c` | `xnu-12377.121.6` (current), plus `xnu-2422.115.4` (10.9) | shallow clone |
| Apple `kext_tools` `kextd_request.c`, `kextd_main.c`, `kextload_main.c` | `kext_tools-326.95.1` (10.9, the vendored IOKitUser era) | shallow clone |

Two labels are used throughout. **[V]** means verified in source, with a path and line. **[I]** means inference or design judgement. Darwin facts about kernel collections that come from Apple documentation and man pages rather than open source are marked **[D]**.

---

## 0. Findings that change the plan (read first)

1. **[V] `KextManagerLoadKextWithIdentifier()` does not work on NextBSD today.** nextbsd-userland#436, the shared filesystem kext loader, is built on this call, and so is autofs (#92 / nextbsd#537).
   - `kext.subproj/KextManager.c` is vendored but not compiled. It is not in `SRCS` of `src/kext_tools/kext.subproj/Makefile`, which lists `OSKext.c OSKextVersion.c misc_util.c printPList_new.c macho_util.c fat_util.c` plus compat.
   - The call is a MIG client of `com.apple.KernelExtensionServer` (`KextManager.c:418-431`, `kextmanager_types.h:40`). Nothing serves that name. `kextd.c` only receives its own `IOKIT_KEXTD_LOAD_MSGID` on `HOST_KEXTD_PORT` (`kextd.c:407-425`). `com.apple.kextd.plist` declares no `MachServices`.
   - So #436 first needs kextd to serve the `kextmanager` MIG subsystem (Darwin-faithful; see §5.3). The fallback is for the helper to call `OSKextLoad()` in-process as root, which is what `kextload` does today (`kextload.c:94-106`).
2. **[V] The net80211 "lazy autoload" sites in #52 are not kernel autoloads even upstream.** In `releng/15.1`, `ieee80211_load_module()` reads `#ifdef notyet (void)kern_kldload(...) #else printf("load the %s module by hand for now.") #endif` (`sys/net80211/ieee80211_freebsd.c:1081-1089`). Removing `/boot/kernel/*.ko` therefore broke nothing in net80211; those modules were never autoloaded. The fix for net80211 is to compile the plug-ins in (`wlan_xauth` already is, `config/NEXTBSD:166`), or to make them dependencies of a WLAN family kext. No kernel upcall is needed. The real in-kernel `kern_kldload` callers are listed in §3.1.
3. **[V] `ko2kext.sh` stamps `OSBundleRequired=Root` on every kext** (`tools/ko2kext.sh:142-143`). On Darwin that value means "may be needed to mount root; the booter or startup cache must include it" (`compat/System/libkern/OSKextLib.h:294-313, 405-411`). If an early-load path keyed on `OSBundleRequired` is ever built, every kext would qualify. The converter should emit the key only when it is true.
4. **[V] OSKext cannot express a dependency on a module compiled into the kernel.** No kernel-resource kexts exist (no `OSKernelResource` bundles in any NextBSD repo's tree), so the build omits those dependencies by hand ("linuxkpi is baked in the kernel … so it needs no OSBundleLibraries", `nextbsd-kernel-extensions/.github/workflows/build.yml:1179-1180`). Darwin solves this with codeless `OSKernelResource` kexts (`System.kext/PlugIns/*`). §2.5 proposes the NextBSD equivalent, which also gives a clean answer to version skew (#46).
5. **[V] kextd only knows the kexts that were present when it started.** It opens the repository once at startup (`kextd.c:381`) and serves loads from that set (`load_bundle()`, `kextd.c:315-325`). Apple's kextd calls `readExtensions()` before every kernel request (`326_kextd_request.c` in `kextdProcessKernelLoadRequest`), and it watches volumes (`kextd_watchvol.c`). Kexts installed after boot are invisible to autoload until kextd restarts. This is the daemon-side twin of the stale cache in #50.
6. **[V] The kernel→kextd channel is one-way and fire-and-forget.** `iokit_kextd_send()` returns as soon as the message is queued (`src-overlay/sys/compat/mach/iokit_kextd.c:48-101`), with no reply or completion path. That is enough for device matching, because newbus re-probes after `kldload`. A synchronous caller such as `mount` or netgraph `mkpeer` needs a completion signal; §3.3 adds one.

---

## 1. How Darwin/macOS does it

### 1.1 Bundle layout and Info.plist keys

```
Foo.kext/Contents/
  Info.plist
  MacOS/Foo            Mach-O kext executable (absent in a "codeless" kext)
  Resources/           localized strings, firmware, etc. (OSKextRequestResource)
  PlugIns/Bar.kext     nested kexts (e.g. System.kext/PlugIns/*.kext)
  _CodeSignature/      (10.9+, enforced from 10.10/SIP)
```

Keys (definitions verified in the vendored `src/kext_tools/compat/System/libkern/OSKextLib.h` [V]):

| Key | Meaning |
|---|---|
| `CFBundleIdentifier` / `CFBundleVersion` / `CFBundleExecutable` | Identity, version (vers format `####.##.##s`), and executable name. |
| `OSBundleCompatibleVersion` | (`:263-268`) On a *library* kext, the oldest version it is backward-compatible with. A dependent that asks for version V links only if `compatible <= V <= CFBundleVersion`. Without it, a kext cannot be a library. |
| `OSBundleLibraries` | (`:287-291`) A dict of `bundle-id → minimum version`. These are link dependencies, resolved and loaded dependencies-first by OSKext. |
| `OSBundleRequired` | (`:294-313`, values `:405-445`) One of `Root`, `Local-Root`, `Network-Root`, `Console`, `Safe Boot`. It says in which startups the kext must be available *before kextd runs*, so the booter or startup cache must include it. Absent means "never early" and not in safe boot. |
| `OSKernelResource` | (`:329-333`) "Kext represents a built-in component of the kernel." These are the codeless `com.apple.kpi.*` and `com.apple.kernel` plug-ins of `System.kext`. They are always "loaded", and their versions track the kernel, so they are how a kext declares a KPI/kernel-version dependency. |
| `OSBundleAllowUserLoad` | (`:316-326`) Lets kextd honour a non-root `KextManagerLoadKextWithIdentifier`. |
| `IOKitPersonalities` | Matching dictionaries, published to the in-kernel IOCatalogue. They drive matching-triggered loads (§1.3). |

### 1.2 Startup images: mkext, prelinked kernel, kernel collections

- **[D] 10.4–10.5: `Extensions.mkext`.** The booter loaded the kernel, the mkext, or the individual `OSBundleRequired` kexts. The kernel then loaded those itself before kextd started.
- **[D] 10.6–10.15: prelinked kernel.** `kextcache -prelinked-kernel` linked the kernel and the startup-relevant kexts into one image (`/System/Library/PrelinkedKernels/prelinkedkernel`). kextd/kextcache rebuilt it when `/S/L/E` changed (`kextd_watchvol.c`, `bootcaches.plist` in `kext_tools-326.95.1` [V], file list). Staleness of that cache was a perennial Darwin problem, the same class as NextBSD #50.
- **[D] 11+: kernel collections (KCs), built by `kmutil`.**
  - The **Boot KC** holds the kernel plus boot-essential kexts, is signed, and is loaded by the booter.
  - The **System KC** holds the rest of Apple's kexts and is loaded after boot from the sealed system volume.
  - The **Auxiliary KC** holds approved third-party kexts. `kernelmanagerd` builds it and loads it after boot, and it requires a reboot to change.
  - `kmutil` replaced `kextcache`/`kextload`, and `kernelmanagerd` replaced `kextd`.
  - [V] These names exist in xnu: `KCKindPrimary`, `KCKindPageable`, `KCKindAuxiliary` (`OSKext-xnu-12377.121.6.cpp:2270-2283`); `kIOKitDaemonName "kernelmanagerd"` (`OSKextLibPrivate.h:69`); request predicates `LoadFileSetKC`, `MissingAuxKCBundles`, `AuxKCBundleAvailable` (grep of `OSKext-xnu-12377.121.6.cpp`).
- Load mechanics differ by era. Before 11, the kernel's own OSKext linked Mach-O kexts (kxld) handed to it by kextd through `kext_request`. From 11 on, a non-KC kext cannot be loaded at all: every kext lives in a collection, and a "load" activates a kext that is already linked.

### 1.3 How the kernel asks for a kext

[V] `OSKext::loadKextWithIdentifier()` (`OSKext-xnu-12377.121.6.cpp:6091-6200`) works like this:

- If the kext is already known to the kernel (in `sKextsByID`, i.e. in a KC/prelinked kernel), it loads it synchronously.
- Otherwise, if deferral is allowed, it appends `{Predicate: RequestLoad, Arguments: {CFBundleIdentifier}}` to `sKernelRequests`, deduplicated by `sPostedKextLoadIdentifiers`. It then calls `pingIOKitDaemon()` and **returns `kOSKextReturnDeferred`**.
- `pingIOKitDaemon()` (`:1555-1590`) gets `HOST_KEXTD_PORT` via `host_get_kextd_port` and sends the MIG simpleroutine `kextd_ping`.

The daemon pulls the queue. [V] `svc_kextd_ping` → `kextd_process_kernel_requests()` → `_OSKextCopyKernelRequests()` (a `kext_request` with predicate `GetKernelRequests`; kernel side at `OSKext-xnu-12377.121.6.cpp:10653-10663`, which swaps out `sKernelRequests`). It loops until the queue is empty (`326_kextd_request.c:286-330`). For each `RequestLoad` it calls `readExtensions()`, then `OSKextGetKextWithIdentifier`, then loads (`:452-…`). It handles `RequestResource` similarly, by reading the file out of the bundle and sending it back (`:630-…`).

Documented semantics. [V] `OSKextLib.h:687-710` says the request is asynchronous, and *"There is no general notification or callback mechanism for load requests."*

Who calls it in the kernel? [V] The only significant caller is IOCatalogue matching. `IOCatalogue::isModuleLoaded()` (`IOCatalogue.cpp:634-648`) calls `loadKextWithIdentifier(moduleName)`. On `Deferred` it returns false ("stall"), and matching re-runs when the kext's load notification arrives. `libsa/bootstrap.cpp:551,582,657` loads security and kernel-component kexts at boot with `allowDefer=false`. There is **no** by-name autoload for filesystems, protocols or ciphers.

### 1.4 Dependency resolution

[V] Dependencies are resolved entirely in userland OSKext (IOKitUser `kext.subproj/OSKext.c`) from `OSBundleLibraries` plus versions. The load list goes to the kernel dependencies-first. In the kernel, OSKext re-checks versions against loaded kexts. Kernel and KPI dependencies resolve against the `OSKernelResource` kexts.

### 1.5 Filesystems and network protocols on demand

- **[V] Filesystems: never loaded by the kernel.** `mount()` with an unknown type returns `ENODEV` (`bsd/vfs/vfs_syscalls.c:1342-1345`, xnu-12377). The mount helper (`mount_<fs>`, run by diskarbitrationd from `/System/Library/Filesystems/<fs>.fs`) or `automount` loads the kext first, via `KextManagerLoadKextWithIdentifier` or `kextload`. Root filesystems come from the Boot KC (APFS).
- **[I] Network protocols and 802.11 crypto: not loaded on demand.** They are part of the kernel or of a family kext (IO80211Family carries all ciphers and authenticators), and they arrive through `OSBundleLibraries` link dependencies of the driver that needs them. Darwin has no lazy protocol plug-in mechanism.

---

## 2. Mapping onto the FreeBSD linker

### 2.1 What the module metadata gives us

[V] All of the following lives in the ELF `modmetadata_set` linker set (`sys/sys/module.h:35-41`). `kldxref` reads it out (`usr.sbin/kldxref/kldxref.c:583-626`).

| FreeBSD metadata | Meaning | Kext mapping |
|---|---|---|
| `DECLARE_MODULE(name,…)` → `MDT_MODULE` | A module (event handler) named `name`. One `.ko` can contain many (e.g. `if_iwlwifi`). It always embeds `MODULE_DEPEND(name, kernel, __FreeBSD_version, __FreeBSD_version, maxver)` (`module.h:137-143`). | Feeds the **module-name → bundle-id index** (§3), many-to-one. The `kernel` dependency maps to the kernel-resource kext (§2.5). |
| `MODULE_VERSION(name, int)` → `MDT_VERSION` | An interface that the file provides, with an integer version. | Library identity. The bundle becomes a library (`OSBundleCompatibleVersion` set) if any other bundle depends on one of its versions. |
| `MODULE_DEPEND(m, dep, min, pref, max)` → `MDT_DEPEND` | Needs interface `dep` with a version in `[min,max]`. | `OSBundleLibraries[ bundle-of(dep) ] = <bundle version>`. If `dep` is compiled into the kernel, the dependency goes to the kernel-resource bundle instead. |
| `MODULE_PNP_INFO(desc, bus, …)` → `MDT_PNP_INFO` | Device-ID tables for `devmatch`. | `IOKitPersonalities`. PCI `vendor/device` → `IOPCIPrimaryMatch`; FDT `compat` → `IONameMatch`/`IOPlatformDevice`. **[V] The in-kernel catalogue only has PCI and FDT providers** (`src-overlay/sys/sys/iocatalogue.h`, `IOCAT_PROVIDER_*`). USB (`idVendor`/`idProduct`), ACPI `_HID`, HID, and others cannot autoload yet. |

Versions. [I] FreeBSD's integer interface versions don't carry Darwin semantics well, and every module is KBI-tied to the exact kernel build anyway (#46). Recommendation:

- Set `CFBundleVersion` = `OSBundleCompatibleVersion` = the **kernel build version** (e.g. `15.1.<build-serial>`) for every in-tree kext.
- Set each `OSBundleLibraries` value to that same version.
- Leave the fine-grained integer checks to `MODULE_DEPEND`, which the kernel still enforces at `kldload` time (`kern_linker.c:2317-2386`).

This is how Apple versions its own kexts: they track the OS build. Third-party kexts outside the tree (nvidia, drm-kmod) get their own versions but still depend on the kernel-resource version.

[V] **`OSBundleLibraries` is no longer decorative.** nextbsd#179 said it was. NextBSD's `OSKextLoad()` now `kldload`s the dependency-ordered list, so it decides load order (`OSKext.c:8634-8680`). Because the kernel resolves each `.ko`'s `MODULE_DEPEND` only against already-loaded modules, or by searching `kern.module_path` (`kern_linker.c:2369-2378`, `1919`), the following invariant holds: **a kext's `OSBundleLibraries` must cover every non-static `MODULE_DEPEND`, or `kldload` fails with "depends on X - not available".** Today those lists are hand-written `-l` flags (`build.yml:1179-1330`). They must be generated from `MDT_DEPEND`.

### 2.2 `linker.hints` / kldxref: do we need an equivalent?

[V] `linker.hints` is a per-directory binary index of records `MDT_VERSION{modname, ver, kldname}` and `MDT_MODULE{modname, kldname}`, plus PNP records (`kldxref.c:583-626`). The kernel uses it when `kldload` is given a bare module name and when resolving `MODULE_DEPEND` (`linker_hints_lookup`, `kern_linker.c:1993-2124`, searched across `kern.module_path`, default `/boot/kernel;/boot/modules`, `:1919`). The loader uses it the same way (`stand/common/module.c:1696+`, `file_load_dependencies` `:596-640`).

The Darwin counterparts are kextd's identifier cache (`KextIdentifiers.plist.gz`, the cache in #50) and OSKext's `bundle-id → URL` map.

Answer: **yes, NextBSD needs a module-name → bundle index**, because three things resolve by *module name*, not bundle id:
- the in-kernel `kern_kldload(name)` callers (§3.1);
- userland `kldload("foo.ko")` and `kldload("if_foo")` callers (virtual_oss, ifconfig `ifmaybeload`, geom(8), etc.);
- `MODULE_DEPEND` itself.

It should be a **kextd-owned index built from the bundles**, the Darwin shape, not a `linker.hints` file. Each bundle carries its module names in a NextBSD-private Info.plist key, e.g. `NextBSDKernelModules = [{Name, Version}]`, emitted by the converter from `MDT_MODULE`/`MDT_VERSION`. Don't use the `OS…` prefix, which is Apple's namespace. kextd builds `modname → bundle-id` at repository scan.

[I] A real `linker.hints` is still possible as a cheap fallback, and it needs no kernel patch. The kernel concatenates `path + "/" + kldname` (`linker_lookup_file`, `kern_linker.c:1938-1985`), and the kldname length is one byte. So a generated `/System/Library/Extensions/linker.hints` whose kldnames are relative paths (`Foo.kext/Contents/MacOS/Foo`), with `/System/Library/Extensions` added to `kern.module_path`, would make every by-name load and `MODULE_DEPEND` resolve straight from bundles. Stock `kldxref` cannot write this format (it records basenames in one directory), so it would need a small generator. §3.2 option A weighs it.

### 2.3 Firmware

- **[V] NextBSD substitute today.** Patch `0004-NextBSD-search-firmware_path-for-raw-firmware-images.patch` makes `firmware(9)` search the `firmware_path` kenv, then every loaded linker file whose pathname contains `/Contents/MacOS/`, for `<bundle>/Contents/Resources/firmware/<image>`. It uses an in-kernel `vn_open` under `kld_sx` in the firmware taskqueue. `ko2kext.sh -f` bundles the blobs (`ko2kext.sh:72-87`).
- **[V] FreeBSD's other path, firmware-as-module,** `linker_reference_module(imagename)` (`subr_firmware.c:354`), is dead for the same reason as #52. The patch falls through to the raw-file search, so this is harmless.
- **[V] Darwin.** `OSKextRequestResource()` posts `RequestResource{bundle-id, name}`, kextd reads `Contents/Resources/<name>` and sends the bytes back (`326_kextd_request.c:630-…`). It is asynchronous with a callback.
- **[I] Verdict.** Keep patch 0004; the reason is stated below. FreeBSD drivers call `firmware_get()` synchronously from attach or taskqueue context and cannot take an async callback without being rewritten. The bundle layout (`Contents/Resources/`) is already Darwin's. Only the transport differs (in-kernel VFS read instead of a kextd round trip). Document this as a deliberate substitute.
- **Gap.** Firmware for a kext preloaded before root mount (§4) cannot be read from VFS. It would have to be preloaded too (loader `type=firmware`).

### 2.4 Bundle-id and name conventions

[I] Choose one namespace and derive it mechanically from the module name: `org.nextbsd.driver.*`, `org.nextbsd.filesystems.*` (matching `com.apple.filesystems.*`, as #92 proposes), `org.nextbsd.kpi.*`, `org.nextbsd.kext.*`. All are in use today (`ko2kext.sh` usage text, `build.yml`). The module-name index (§2.2) makes the bundle id free-form, so readable Apple-style names (`IntelWiFi`, `IOGraphics`) remain possible.

### 2.5 Kernel-resource kexts (`System.kext` equivalent)

[I] Generate at kernel build time a codeless `System.kext` with `PlugIns/`:

- `org.nextbsd.kernel`: `OSKernelResource=true`, `CFBundleVersion` = `OSBundleCompatibleVersion` = the kernel build version, listing every module compiled into the kernel (from `kldstat -m`-equivalent data or the kernel's own `modmetadata_set`) in `NextBSDKernelModules`.
- Optionally finer `org.nextbsd.kpi.linuxkpi`, `org.nextbsd.kpi.net80211` and similar, for the large built-in KPIs.

What this gives:
- (a) Kexts can declare dependencies on compiled-in components. This closes finding 4.
- (b) Every kext gets `OSBundleLibraries{org.nextbsd.kernel = <exact build>}`, so OSKext **refuses to load a kext built against a different kernel**. The silent panic and reset loop of #46 becomes a load error naming the mismatch. Darwin does exactly this with `com.apple.kernel`.
- (c) It answers #236 in userland: OSKext knows `cuse` is built in.

[V] OSKext already treats kernel components specially (`OSKextIsKernelComponent`, `OSKext.c:4982`, used at `:6463, 6605, 7383`). Codeless bundles are skipped by the `kldload` loop (`:8657-8661`). [I] One check is needed: OSKext must consider kernel-component kexts "loaded" (Darwin does). NextBSD's `OSKextIsLoaded()` returns false for anything without an executable (`OSKext.c:10050-10068`), and dependency resolution "based on loaded kexts" must not then reject them. Smoke-test this when implementing.

[I] For enforcement even when `kldload` is called directly, the build can also force-include a `MODULE_DEPEND(<mod>, nextbsd_kbi, N, N, N)` into every module, against a `MODULE_VERSION(nextbsd_kbi, N)` in the kernel, where N is the build serial. That makes the kernel itself refuse skewed modules. This is a FreeBSD-native belt to OSKext's braces.

---

## 3. Kernel-requested loads (nextbsd-kernel#52, #236)

### 3.1 What actually asks the linker for a module by name (releng/15.1)

| Call site | Path | Status on NextBSD |
|---|---|---|
| `vfs_byname_kld()` `sys/kern/vfs_init.c:145-173` | `kern_kldload(td, fstype)` when `nmount` names an unknown fs | Dead (ENOENT→ENODEV). Also gets **EPERM for unprivileged mounts** (`kern_kldload` `priv_check(PRIV_KLD_LOAD)`, `kern_linker.c:1210`), which matters because patch 0008 enables `vfs.usermount`. |
| `ngc_send()` `sys/netgraph/ng_socket.c:290-310` | `kern_kldload("ng_<type>")` on `mkpeer` | Dead. Relevant to the Bluetooth stack (netgraph `ng_hci`/`ng_l2cap`/`ng_btsocket`, epic nextbsd#473). |
| LinuxKPI `request_module()` `compat/linuxkpi/common/include/linux/kmod.h:40-46` | `kern_kldload(name)` | Dead. Used by `brcmfmac/fwvid.c`. iwlwifi skips it on FreeBSD because it "will hang hard" when called from inside a kldload (`iwl-drv.c:1911-1922`), a live demonstration of the lock constraint below. |
| `firmware_get()` → `loadimage()` `subr_firmware.c:354` | `linker_reference_module(imagename)` | Dead. Covered by patch 0004's bundle search. |
| `linker_load_dependencies()` `kern_linker.c:2317-2386` | `MODULE_DEPEND` for a module not yet loaded | Works only if OSKext loaded the dependency first (§2.1 invariant). |
| net80211 `ieee80211_load_module()` | `#ifdef notyet`, only prints (`ieee80211_freebsd.c:1081-1089`) | **Not a kernel load, upstream either.** Compile in (§0.2). |
| userland `kldload(2)` by bare name or `foo.ko` (virtual_oss, ifconfig, geom, …) | `kern_kldload` | Dead, or the wrong errno for static modules (#236). |

### 3.2 Design options

**Option A: FreeBSD substitute, kernel resolves names from bundles itself.**
- Generate `/System/Library/Extensions/linker.hints` with relative bundle paths (§2.2) and set `kern.module_path=/System/Library/Extensions;/boot/kernel`.
- Pros: zero kernel code, synchronous, covers every row of §3.1 including `MODULE_DEPEND`.
- Cons: bypasses OSKext and kextd entirely (no `OSBundleLibraries` or version policy, no logging, and no kernel-resource or skew check except the `nextbsd_kbi` belt). It brings back a FreeBSD index file that nextbsd#193 meant to retire. The non-root `EPERM` remains. **Not Darwin-shaped.** Use it only as a stopgap or fallback.

**Option B: Darwin-shaped, kernel asks kextd (recommended for the residual cases).**
This mirrors `OSKext::loadKextWithIdentifier` → `RequestLoad` → kextd. It reuses the #216/#217 channel.

1. **Hook point.** `kern_kldload()` (`kern_linker.c:1201-1249`), *before* `linker_kldload_busy()`. All in-kernel by-name callers and the userland syscall pass through here. Add a helper `linker_request_kext(const char *name)`:
   - Normalise the name: a bare module name, or `foo.ko` / `foo` with the `.ko` stripped. A name containing `/` is a path and bypasses the hook.
   - Return `EEXIST` at once if `modlist_lookup2(name, NULL)` finds it. **This is the #236 fix**, generalised.
   - Otherwise send the request and wait (step 3), then fall through to the normal `linker_load_module()`, which now finds the module present (`EEXIST`), which callers already treat as success (`vfs_init.c:157`, `ng_socket.c:295`).
2. **Message.** Reuse `iokit_kextd_send()`'s transport (`src-overlay/sys/compat/mach/iokit_kextd.c`) with a second msgid, e.g. `IOKIT_KEXTD_LOADMOD_MSGID`. Put the module name in the `device` field, or add a field, keeping the struct a fixed-size inline message. Add a 32-bit request id. kextd resolves `modname → bundle-id` with its `NextBSDKernelModules` index and runs the same `load_bundle()` (`kextd.c:315`). Have kextd resolve the name, rather than pushing the map into the kernel, to keep the kernel ABI small.
   - Alternative: push the map with an `IOCATIOCADDMOD` ioctl, so the kernel can send a real bundle id and fail fast on unknown names. That is closer to "kernel decides" and to Darwin's `sKextsByID`, at the cost of another ABI struct. Either is defensible.
3. **Completion.** Darwin returns `Deferred` and has no callback, but FreeBSD callers are synchronous. So, with **no locks held**, `tsleep` on the request id with a bounded timeout (5–30 s). kextd reports `{request id, errno}` through a new `IOCATIOCLOADDONE` ioctl on `/dev/iocatalogue`, the channel it already holds open (`kextd.c:492`).
   - Belt: also wake on the `kld_load` eventhandler (`kern_linker.c` `EVENTHANDLER_INVOKE(kld_load, lf)`, in `linker_load_file`), then re-check `modlist_lookup2`.
   - Deduplicate concurrent requests per name, as Darwin's `sPostedKextLoadIdentifiers` does.
4. **Lock and context rules** [V constraints, I design]:
   - Never upcall while holding `kld_sx`, or while this thread is the `kld_busy` owner (`kern_linker.c:1146-1199`). kextd's own `kldload(2)` would sleep on `kld_busy` forever. Concretely, skip the upcall and return `ENOENT` if `sx_xlocked(&kld_sx) || kld_busy_owner == curthread`. That covers calls from a module's SYSINIT or attach during a load, the iwlwifi case.
   - **Never upcall for `linker_load_dependencies()`**, which runs under the lock. Dependencies are OSKext's job (Darwin-faithful) via generated `OSBundleLibraries`.
   - Skip if `curproc` is kextd itself (self-deadlock), if `HOST_KEXTD_PORT` is not registered (`iokit_kextd_send` already returns `ENXIO`), when `cold`, or before root is mounted (`linker_root_mounted()`, `kern_linker.c:2229`).
   - The privilege check stays where it is for *userland* `kldload(2)`. For *kernel-originated* requests, kextd (root) performs the load, so an unprivileged `mount -t <fs>` can trigger loading of an **installed** filesystem kext, as Darwin does for matching. Restrict this with a policy: honour kernel-originated by-name requests only for bundles flagged as such, e.g. `OSBundleAllowUserLoad` or a NextBSD key.
   - `firmware_get` → `linker_reference_module()` takes `kld_sx` directly (`kern_linker.c:553-570`). Do not hook it; patch 0004 already covers firmware.
5. **Where the request goes on Darwin vs here.** Darwin pulls (ping, then `kext_request GetKernelRequests`); NextBSD pushes the payload inline. That is fine, and the docstring in `iokit_kextd.h` already says so. Keep push.

**Option C: compile the specific modules in.** This is right for the small, always-wanted plug-ins: net80211 crypto, authenticators and ratectl (including `wlan_gcmp`, `wlan_rssadapt` and `wlan_acl`, which #52 notes are masked or missing), and `cuse` if audio needs it everywhere. It is the closest thing to Darwin, where these live inside the family kext or the kernel. It is wrong for large or optional subsystems (filesystems, netgraph node types, drm).

### 3.3 Recommendation for #52 and #236

- **net80211: Option C.** Compile in all net80211 crypto, auth and ratectl plug-ins, and add the CI grep #52 asks for. No kernel request is needed, because upstream never auto-loads them.
- **Filesystems: Darwin path first.** Use the userland helper (#436), which needs the KextManager server (§0.1). Add Option B's hook as a backstop so FreeBSD-derived `mount -t` and `nmount` callers keep working. Darwin's kernel would answer `ENODEV` here; the backstop is a declared deviation.
- **netgraph and LinuxKPI `request_module`: Option B.**
- **#236: the `EEXIST` short-circuit in step B1.** Land it first, standalone, since it is independent of kextd. The ticket's proposed patch in `linker_load_module` (`modname == NULL` branch, `kern_linker.c:2259-2266`) is equivalent. Placing it in `kern_kldload` before the busy lock lets one helper serve both #236 and Option B.
- **Option A:** keep it in reserve as a no-kernel-patch stopgap. It should not be the end state.

---

## 4. Early loading

**What Darwin needs early.** Darwin needs whatever must run before kextd can read `/S/L/E` from root: root storage plus filesystem (`Root`, `Local-Root`), network root (`Network-Root`), console (`Console`), and what single-user and safe boot need. On macOS 11+ that set is the Boot KC.

**What NextBSD needs early, verified against the build:**
- Root is UFS by label, compiled in (`config/NEXTBSD:15` `ROOTDEVNAME`).
- The live ISO preloads only `mfsroot` and then uses compiled-in `GEOM_UZIP`, `UNIONFS`, `TARFS` and `NULLFS` (`config/NEXTBSD:81-84`; `nb/build.sh:1142-1149`).
- Storage controllers, vt/efifb and USB HID come from GENERIC.
- kextd does not run in single-user mode (#46 comment), so `Console`-class kexts can only ever be built-in there.

**Verdict.** [I] Nothing beyond "compiled into the kernel" is needed today. The NextBSD kernel binary *is* the Boot KC analogue, and that is a sound, Darwin-faithful reading: a boot-time set that is fixed, signed or versioned with the kernel, and loaded by the booter. Keep UFS, tmpfs, md, uzip, unionfs, cd9660 and the root storage drivers compiled in.

**When it would be needed.** Three cases would require more:
- (a) A root on something not built in. ZFS root is the big one, then out-of-tree HBA/RAID drivers or NFS root on a non-GENERIC NIC.
- (b) Wanting to *shrink* the kernel by moving GENERIC drivers out while some of them back root on some machines.
- (c) Third-party boot-critical kexts.

**The option, if needed: a loader-preload "Boot KC".**
- An install-time tool, a `kextcache`/`kmutil` analogue (e.g. `kextcache -u /` writing `/boot/loader.conf.d/50-kexts.conf`), selects bundles whose `OSBundleRequired ∈ {Root, Local-Root, Network-Root, Console}`. It orders them by `OSBundleLibraries` and emits `<id>_load="YES"`, `<id>_name="/System/Library/Extensions/X.kext/Contents/MacOS/X"`, plus `type=firmware` entries for `Resources/firmware` blobs.
- [V] The loader accepts `_name` paths and loads `MODULE_DEPEND`s via `module_path` hints or already-loaded files (`stand/common/module.c:596-640`), so dependency-first ordering is enough.
- [V] Preloaded files keep their full path, so patch 0004's bundle-firmware search and `OSKextIsLoaded()` (`kldfind(execName)`) both still work.

Trade-offs of that option:
- **Live ISO.** The loader sees only the ISO's cd9660 `/boot` and `mfsroot`, not `rootfs.uzip` (`build.sh:1124-1149`). Preloaded kexts would have to be copied into the ISO's `/boot`, a second copy of the bundle.
- **Staleness.** This is exactly the prelinked-kernel and #50 problem. The conf must be regenerated whenever `/S/L/E` or the kernel changes. That means a pkg post-install hook, and later a kextd watch.
- **Skew.** A preloaded kext built against another kernel panics before anything can report it (#46). The `nextbsd_kbi` `MODULE_DEPEND` (§2.5) is the only check that runs at loader or link time.
- **Unload and replace.** Preloaded files can be unloaded but not replaced without a reboot. Darwin's Boot KC has the same property.
- **Pi/arm64.** The loader must be able to read the UFS root. It does today via loader.efi, but this was not verified on every board.

**Prerequisite either way:** fix `ko2kext.sh` to stop emitting `OSBundleRequired=Root` by default (§0.3). Only bundles that actually back root, network root or console should carry it.

---

## 5. Recommended loading architecture

### 5.1 By role

| Role | Examples | Mechanism | Darwin-faithful? |
|---|---|---|---|
| **Boot-critical** | UFS, tmpfs, md, geom_uzip, unionfs, cd9660, root storage (nvme/ahci/virtio_blk), vt/efifb, USB HID, net80211 plug-ins | Compiled into the kernel; described by the codeless `System.kext` kernel-resource bundle (§2.5). Future option: loader preload generated from `OSBundleRequired` (§4). | Yes in shape: the kernel binary is the Boot KC and `OSKernelResource` describes it. The preload option is a FreeBSD-loader substitute for a booter-loaded KC, because there is no Mach-O KC linker. |
| **Hardware driver** | if_em, iwlwifi, drm/GPU, vc4 | `IOKitPersonalities` (generated from `MODULE_PNP_INFO`) pushed by kextd into the in-kernel IOCatalogue. Kernel matcher, then `HOST_KEXTD_PORT` request by bundle id, then kextd `OSKextLoad`, then `kldload` dependencies-first, then newbus re-probe. (Exists: #211–#217, #185.) Extend providers to USB, ACPI and HID. | Yes. One deviation: push instead of ping/pull, which is harmless. |
| **Filesystem** | autofs, msdosfs, exfat, ntfs, ext2fs, fusefs plug-ins, nfs client (if not built in) | The mount helper, `automount` or diskarbitrationd calls `getvfsbyname()` and then `KextManagerLoadKextWithIdentifier()` (#436). The fs-type → bundle mapping lives in `/System/Library/Filesystems/<fs>.fs`. **Requires the kextd KextManager MIG server (§5.3).** Backstop: Option B kernel hook for `nmount` from FreeBSD-derived callers. | Yes for the primary path. The backstop is a declared deviation, kept because FreeBSD `mount(8)` and `nmount` callers expect the kernel to load. |
| **Kernel-requested by name** | netgraph `ng_*`, LinuxKPI `request_module`, userland `kldload("foo.ko")` | Option B: a `kern_kldload` pre-hook, then kextd resolves module → bundle and runs `OSKextLoad`, then completion ioctl, then the existing `EEXIST` path. Static modules return `EEXIST` (#236). | Shape is Darwin's (kernel asks kextd by identity, kextd loads). The synchronous wait is a deviation, needed because FreeBSD callers are synchronous. |
| **Library / KPI** | LinuxKPI-wlan, IOGraphics (drm), DMABuf, TTM | Loaded only as `OSBundleLibraries` dependencies (generated from `MODULE_DEPEND`). | Yes. |
| **Firmware** | iwlwifi, GPU, Pi | `Contents/Resources/firmware`, read in-kernel by patch 0004. | Layout yes. Transport is a substitute (sync VFS read instead of `OSKextRequestResource`), because `firmware_get()` is synchronous. |

### 5.2 Converter outputs per `.ko` (feeds the other audits)

- `Info.plist` gets:
  - `CFBundleVersion` and `OSBundleCompatibleVersion` set to the kernel build version;
  - `OSBundleLibraries` generated from `MDT_DEPEND` through the module index, plus `org.nextbsd.kernel = <build>`;
  - `IOKitPersonalities` from `MDT_PNP_INFO`;
  - `NextBSDKernelModules` from `MDT_MODULE`/`MDT_VERSION`;
  - `OSBundleRequired` only when true.
- Exclude any module that is compiled into `NEXTBSD`; it belongs in `System.kext`. Otherwise `kldload` fails with "interface … already present" (`kern_linker.c:2338-2347`).
- Validate with the existing `check-kext-symbols.py` (undefined symbols) plus a new check: every `MDT_DEPEND` must be satisfied by `OSBundleLibraries` or the kernel.

### 5.3 kextd work items implied

1. Serve the `kextmanager` MIG subsystem (`kextmanager_mig.defs` is already vendored) under `com.apple.KernelExtensionServer`, via `MachServices` in `com.apple.kextd.plist`. Build `KextManager.c` into a library (Darwin: libIOKit). Honour `OSBundleAllowUserLoad` for non-root callers. This unblocks #436 and #92.
2. Re-read the repository on each request (Darwin `readExtensions()`), or watch `/S/L/E` with kqueue. Fix the #50 stale-cache fallback.
3. Build the module-name index; handle the `LOADMOD` message and the completion ioctl.
4. Move from a single-threaded blocking `mach_msg` loop to a run loop or dispatch source if KextManager requests and kernel requests must interleave. A long `kldload`, such as a GPU kext with firmware, would otherwise stall everything.

### 5.4 Not recommended

- An in-kernel Mach-O/XNU `OSKext` with real kernel collections. Out of scope per nextbsd#179 and #193.
- Restoring `/boot/kernel/*.ko` "just in case". It would recreate two parallel module sets with skew.
- Relying on `linker.hints` as the end state (Option A).

---

## 6. Risks

1. **#436/#92 are blocked on a missing kextd MIG server** (§0.1). Easy to miss, because `KextManager.c` exists in the tree.
2. **Deadlock in the kernel hook** if the lock and context rules in §3.2 B4 are not enforced. A request made under `kld_sx` or `kld_busy` waits forever for a kextd `kldload` that waits for it. The iwlwifi comment shows this hang is real.
3. **Version skew** (#46) stays a panic, not an error, until kernel-resource versioning and/or `nextbsd_kbi` exist. Preloading (§4) makes it worse, because it runs before anything can log.
4. **Generated `OSBundleLibraries` drift.** A missing dependency means `kldload` ENOENT at runtime on the user's machine, since `/boot/kernel` is gone. It must be generated and CI-checked, not hand-maintained.
5. **Static vs kext duplication.** A module compiled in *and* shipped as a kext fails to load with `EEXIST`. Kexts that depend on it break unless `System.kext` lists it.
6. **Security surface of kernel-originated loads.** An unprivileged action (user mount, netgraph socket) can load any installed kext it names. Gate this with a per-bundle opt-in.
7. **Stale caches and the kextd snapshot** (§0.5, #50). New or updated kexts are not autoloadable until kextd restarts.
8. **Matching coverage.** The IOCatalogue matches PCI and FDT only. USB, ACPI and HID drivers converted to kexts will not autoload, and would look like regressions versus GENERIC's compiled-in drivers.
9. **Timeouts.** A synchronous wait in `mount` or `mkpeer` that hits a slow or absent kextd (early boot, single-user) must fail fast (`ENXIO` when the port is unregistered) rather than hang the caller.

## 7. Verification gaps

- I did not boot-test anything. All behaviour claims about the hook are design inference against `releng/15.1` source.
- I did not verify where `/boot/kernel/*.ko` is deleted today. #52 cites `ci/assemble-image.sh:168`; that path is not in `nextbsd-kernel` HEAD (`ci/` has only MIG scripts), and `nextbsd/build.sh` HEAD has no such line. It is likely in nextbsd-pkg or moved.
- Kernel-collection details (§1.2) are from Apple documentation and man pages, except the names cross-checked in xnu.
- OSKext's treatment of codeless `OSKernelResource` dependencies under NextBSD's `kldfind`-based `OSKextIsLoaded()` needs a smoke test (§2.5).
