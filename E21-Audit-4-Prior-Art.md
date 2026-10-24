# Audit 04: Prior art for kernel modules and kexts

> Audit for the [E21 FreeBSD module → kext conversion plan](E21-FreeBSD-Module-Kext-Conversion-Plan), 2026-10-24. Read-only research; nothing was changed or triggered.

Angle: how other projects shipped kernel modules or kexts, and what NextBSD should take from them for its plan to turn FreeBSD `.ko` modules into `.kext` bundles in `/System/Library/Extensions`, loaded by ported kext_tools and matched by an in-kernel IOKit matcher.

Date of research: 2026-10-23. All GitHub material was read through `gh api` with no writes. Statements marked **[inference]** are my reading and are not stated in a source. Statements marked **[unconfirmed]** could not be checked.

---

## 1. ravynOS (ravynsoft/ravynos)

ravynOS had two eras, and the second one replaced the first.

### 1a. FreeBSD era (airyxOS → ravynOS 0.4–0.6, up to late 2025)

**What it did**
- The kernel was stock FreeBSD with a thin config. `sys/amd64/conf/RAVYN` is just `include GENERIC`, `include std.nodebug`, `ident RAVYN` (ravynsoft/ravynos @ `2cc6b868` `sys/amd64/conf/RAVYN`).
- Mach was a **loadable FreeBSD module**, `sys/modules/mach/Makefile` (`KMOD= mach`, sources from `sys/compat/mach`), carried over from the 2015 NextBSD code (see §2).
- Modules stayed as `.ko` in `/boot/kernel`. Nothing was turned into a kext. The loader preloaded `nullfs.ko`, `geom_uzip.ko` and `cryptodev.ko` from `/boot/kernel` for the live image (boot log in issue ravynsoft/ravynos#358). Runtime loads came from `kld_list="cuse ig4 utouch ums asmc"` (`ISO/settings/rc.conf.common`).
- The kernel shipped as a FreeBSD-style `kernel.txz` built by ravynOS. **Graphics modules came from FreeBSD's binary package repo** (`drm-kmod` and `gpu-firmware-kmod` in `ISO/settings/packages.common-13`), not from ravynOS's own build (`ISO/build.sh` functions `base()` and `packages`).
- NVIDIA followed the helloSystem/NomadBSD `initgfx` approach: `nvidia-driver-510.60.02.pkg` was fetched from `pkg.freebsd.org` and unpacked into `/usr/local/nvidia/<ver>/`. The call was commented out ("skip nvidia driver package for now"; `ISO/build.sh` `initgfx()`).
- ravynOS kept its own copy of drm-kmod (`ravynsoft/drm-kmod`, not a GitHub fork, last commit 2024-05). It holds upstream commits such as "Bump linuxkpi required version to 60100" and "fix build for `__FreeBSD_version >= 1500015`", plus ravynOS branches (`vmware`, `virtio`, `qxl-1`).

**What happened**
- In the decision thread, the maintainer said the project once "had accelerated drivers for AMD and Intel chip sets. Nvidia was a work in progress" (ravynsoft/ravynos discussion #529, 2025-10-29). Later 0.5.x builds drew to the EFI framebuffer without acceleration. Issue #433 has the maintainer saying "there are no drivers for the virtual GPU, so no GUI" and telling users to use EFI firmware because "The framebuffer is provided by EFI".
- I found no ravynOS issue that blames a drm-kmod/kernel version mismatch. However, building the kernel locally while taking drm-kmod from FreeBSD's repo is exactly the setup that breaks when the two drift (see §4c). **[inference]**

### 1b. Darwin/XNU era ("The Great Migration", 2025-12-09 onward)

**What it did and why**
- Commit `9d813c08` ("The Great Migration - Merge Darwin branch") replaces the kernel, libraries and toolchain with XNU 12.x, dyld, ld64 and objc4 from Apple's `distribution-macOS` and from PureDarwin. The new layout is `/Kernel` = "xnu, libkern, kernel extensions (kexts)".
- The stated reason in discussion #529 (mszoek, 2025-10-29) was compatibility. The FreeBSD path still meant porting "`ld64`, the `cctools` stuff, `dyld`", and "we still have to figure out how much of Mach and what other system calls I missed". The Darwin path offers "Full Mach and all the syscalls" and an identical toolchain.
- The maintainer listed the costs: "Hardware support - much better than xnu will give us", plus ZFS and Linux binary compatibility. **The main thing ravynOS gave up by leaving FreeBSD was FreeBSD's driver base.**
- Kexts are real Darwin IOKit kexts. They come from Apple OSS (AppleAPIC, IOPCIFamily, IOStorageFamily, IOATAFamily, IOGraphics, IOHIDFamily, pthread) or are written new (`RavynAHCIPort`, `RavynXHCIPort`) (`Kernel/_PROVENANCE`, `Kernel/Extensions/`). Shared kexts with PureDarwin are planned in `ravynsoft/darwinbits`, which is currently an empty README.
- **ravynOS vendored kext_tools but did not use kextcache to build the boot image.** Its maintainer wrote `plktool`, a cut-down prelinker built from Apple's kxld code. Its header says "substantially changed to remove functionality not needed for our specific use case ... modified to compile on Linux" (`Developer/Default.xctoolchain/plktool/plktool.c`, 2026-03-02).
- `Kernel/Extensions/Makefile` target `kernelcache` prelinks a **fixed, hand-ordered list** of about 17 kexts (kernel, System.kext plus its KPI PlugIns, ACPI, APIC, PS2, PCI, corecrypto, pthread, AHCI, ATA, storage, HFS, GOP framebuffer, HID). USB/XHCI is commented out.
- On FreeBSD drivers, the maintainer pointed to LinuxKPI as a model: "Its linuxkpi module exports enough of the Linux kernel interfaces for some drivers (mostly WiFi ones)... I plan to do something similar as a kext eventually" (discussion #554, 2026-06-01). In April 2026: "My drivers only match ICH9 controllers" (#554).

**Lessons for NextBSD**
- ravynOS is the counterexample that supports NextBSD's approach. It gave up FreeBSD drivers to get a real XNU/IOKit, and within a year had AHCI for ICH9 only and an unaccelerated framebuffer. NextBSD keeps the FreeBSD kernel, so it keeps those drivers. **Wrapping FreeBSD `.ko` code in kext packaging is the one approach that does not throw the drivers away.** The design should never require a FreeBSD driver to be rewritten as an IOService subclass.
- ravynOS (and PureDarwin, §3) wrote their own small prelinker instead of running kext_tools' `kextcache` on the build host. Expect to need a **host-side tool that runs on the CI OS** to build boot-time artifacts. Do not assume the ported kext_tools will run on Linux CI.
- Building the kernel yourself while pulling drm-kmod or nvidia binaries from FreeBSD's repo is a version-drift hazard. NextBSD should not repeat it.

---

## 2. Original NextBSD (2015–2016)

The `github.com/NextBSD/NextBSD` name now resolves to today's `nextbsd/nextbsd`, created 2026-05-11. The 2015 code survives as **`pcbsd/NextBSD`** (branch `NextBSD-CURRENT`, last push 2015-10-29) and as a 2016 snapshot, `NexBSD/NextBSD`, which has no Mach in `sys/` and so looks like a stock FreeBSD import. **[inference]**

**What it did**
- Mach IPC sat in `sys/compat/mach` and built as **`mach.ko`** (`sys/modules/mach/Makefile`), with an option to compile it in (`COMPAT_MACH_STATIC` in `sys/conf/options`; about 40 `compat/mach` lines in `sys/conf/files`).
- `GENERIC` did not include Mach. The test config `sys/amd64/conf/MACHTEST` used `MODULES_OVERRIDE="zfs opensolaris sem em fdescfs procfs dtrace mach"`, which builds only the needed modules.
- **There was no kext loading and no in-kernel IOKit.** `gh search code` finds only the userland headers `include/libkern/OSKextLib.h` and `OSReturn.h` and comments in MIG `.defs`. All drivers stayed as FreeBSD `.ko` files in `/boot/kernel`.
- Public material from the time lists Mach IPC, libdispatch, notifyd, asld and launchd, and does not mention IOKit (Wikipedia "NextBSD"; OSNews "Jordan Hubbard discusses NextBSD at BAFUG"; Phoronix "NeXTBSD Is Creating Lots Of BSD Excitement"). I could not find the 2015 slide deck to check for an IOKit plan. **[unconfirmed]**

**What happened**: the project stalled around 2016 (Wikipedia lists it as abandoned in 2019). Nothing about module handling was ever tested at scale.

**Lessons for NextBSD**
- The 2015 project's only module design choice was "Mach as a module, with an option to make it static". Today's NextBSD makes Mach-dependent pieces (launchd, IPC) critical from early boot, so **anything the system needs before a kext loader is running must be built into the kernel**. A module loaded from `/boot/kernel` was workable in 2015 because that path still existed.
- There is no earlier kext design to inherit from the original NextBSD. This plan is new ground.

---

## 3. PureDarwin and Darling

### PureDarwin (PureDarwin/PureDarwin, PureDarwin/kc-tools)

- PureDarwin is real XNU with real kexts in `src/Kernel/Extensions/`: Apple OSS families, `PD*` drivers (PDE1000, PDRealtek8111, PDACPIPlatform), ravynOS drivers (RavynAHCIPort, RavynXHCIPort, RavynHDAudio), and VirtIO kexts.
- Apple's `kmutil` is closed source, so PureDarwin wrote **its own Kernel Collection / prelinked-kernel builder**. The `PureDarwin/kc-tools` README says: "My PrelinkedKernel builder / My KernelCollecton builder ... I made it to work, not to be clean".
- **The boot KC kext list is a single shared file**, `nix/lib/kc-kexts.nix`, about 45 kexts in link order. Its comment reads: "Shared so the image's KC and the guest's pd-rebuild-kc cannot drift: adding a kext in one place and not the other produces a KC that boots on one path and not the other, which is painful to diagnose."
- On-system rebuild uses `pd-rebuild-kc`, generated in `nix/pkgs/toolchain/kc-tools-guest.nix`. It distinguishes `-kext` ("real, linked kexts (code goes into the KC)") from `-codeless` ("Info.plist-only KPI kexts, present so the OSBundleLibraries dependencies of the real kexts resolve").
- **Lessons**:
  - (a) Keep the boot-set list in one place that both the image build and on-device rebuild read from.
  - (b) Codeless KPI kexts, which hold only an Info.plist, are how Darwin resolves dependencies on the kernel itself. NextBSD's FreeBSD-kernel kexts need an equivalent, for example a codeless `com.nextbsd.kpi.kernel` whose version is the kernel build.

### Darling (darlinghq/darling, darlinghq/darling-iokitd)

- Darling never loaded kexts. Before July 2022 it needed a Linux kernel module (`darling-mach`, shipped as `darling-dkms`) for Mach. Several releases existed only for kernel-version churn: "Doing a release because of LKM fixes on newer kernels" (v0.1.20200331) and "fixes for building the kernel module on newer versions of Linux" (v0.1.20200120).
- v0.1.20220704, "The darlingserver merge", removed it: "ditches the kernel module in favor of a fully-userspace-based implementation. This should make Darling much easier to build and use, as well as slightly more stable (no more kernel panics/freezes)" (GitHub releases page).
- IOKit is a **user-space daemon** (`darling-iokitd`, `iokitmig.defs`) that serves IOKit MIG calls and builds a fake registry over host facilities (`IODisplayConnectX11.mm`, `IOSurface.mm`, `PowerAssertions.mm`).
- **Lessons**:
  - (a) An out-of-tree module that has to follow someone else's kernel is a recurring cost. Darling paid it for years and then removed the module. NextBSD owns its kernel and should keep every module built from the same tree and pipeline as the kernel.
  - (b) Userland IOKit clients can be satisfied with registry entries and user clients that sit on top of non-IOKit drivers. That supports an in-kernel IOKit "matcher/registry" over FreeBSD newbus devices without rewriting drivers.

---

## 4. FreeBSD itself

### 4a. How the base system packages modules (pkgbase)
- `Makefile.inc1` `create-kernel-packages` builds **one package per kernel config** (`kernel-${INSTALLKERNEL:tl}`, plus `-dbg` and extra kernels from `INSTALLEXTRAKERNELS`). Each package holds the kernel, **all its modules** and `linker.hints`, stamped with `OSVERSION="${SRCRELDATE}"`. Modules are not split into separate packages.
- Modules built during `buildkernel` get `MODULE_TIED=yes` (`sys/conf/kern.post.mk` line 26, which becomes `-DKLD_TIED` in `sys/conf/kmod.mk`). That makes `DECLARE_MODULE` require the **exact** `__FreeBSD_version` (`sys/sys/module.h`). Per `DECLARE_MODULE(9)`, this "allows locks and other synchronization primitives to be inlined safely".
- Modules built outside the kernel build accept anything from their build version up to the end of the major branch (`MODULE_KERNEL_MAXVER = roundup(__FreeBSD_version,100000)-1`, `sys/sys/module.h`). That is a promise of KBI stability within a stable branch.

### 4b. kldxref, linker.hints, devmatch, devd
- `kldxref` runs after `make install` of any module set (`sys/conf/kmod.mk` `_kldxref`). It records `MDT_MODULE`, `MDT_VERSION`, `MDT_DEPEND` and **`MDT_PNP_INFO`** in `linker.hints` (`usr.sbin/kldxref/kldxref.c`, `parse_pnp_list`/`parse_pnp_entry`).
- Ports repeat this on package install and removal through the `@kld` keyword (`freebsd-ports/Keywords/kld.ucl` runs `/usr/sbin/kldxref ${PKG_ROOTDIR}${kmoddir}`).
- `MODULE_PNP_INFO(descr, bus, unique, table, n)` exports a driver's own match table with a small type grammar: `U16`, `V32`, `W32`, `Z`, `D`, `T`, and others (`sys/sys/module.h`; `MODULE_PNP_INFO(9)`, FreeBSD 11.0, Warner Losh).
- LinuxKPI turns `MODULE_DEVICE_TABLE(pci, …)` into `MODULE_PNP_INFO("U32:vendor;U32:device;V32:subvendor;V32:subdevice", …)` (`sys/compat/linuxkpi/common/include/linux/pci.h`). **drm-kmod and the iwlwifi/rtw drivers therefore carry PNP data too.**
- `devmatch(8)` reads every `linker.hints` on `kern.module_path` and compares the entries with unattached devices (`sbin/devmatch/devmatch.c` `read_linker_hints`). It runs at boot from `rc.d/devmatch`, and on hotplug when devd's `nomatch` rule calls `service devmatch quietstart $*` (`sbin/devd/devmatch.conf`).
- `rc.d/devmatch` has a `devmatch_blocklist` and runs `devmatch -n` because of "false positives or drivers that have symbolic links that confuse devmatch".
- The loader uses the same hints: `stand/common/module.c` has `pnpmatch`/`pnpload` and an FDT autoload loop that calls `mod_searchmodule_pnpinfo`, with `default_searchpath = "/boot/kernel;/boot/modules[;/boot/dtb]"`.

### 4c. Out-of-tree modules: drm-kmod and nvidia
- `graphics/drm-kmod` is a metaport that **chooses a DRM generation by `OSVERSION`**: `>= 1500509` selects `drm-612-kmod`, `>= 1500031` selects `drm-66-kmod`, and anything else selects `drm-61-kmod`. `drm-612-kmod` sets `IGNORE` below 1500509 because of "no kernel support" (`freebsd-ports/graphics/drm-kmod/Makefile`, `graphics/drm-612-kmod/Makefile`). drm-kmod also pins a minimum LinuxKPI version ("Bump linuxkpi required version to 60100", seen in `ravynsoft/drm-kmod` history).
- `USES=kmod` needs kernel sources (`IGNORE= requires kernel source files in SRC_BASE`). It also **adds `.${OSVERSION}` to the package version** (`_OS_SUFX` in `Mk/Uses/kmod.mk`, used for `PKGVERSION` in `Mk/bsd.port.mk`). It installs into `/boot/modules`, never `/boot/kernel`.
- **What went wrong**: kmod packages built on the oldest supported minor release (for example 14.1) broke on 14.2, even though the major-branch KBI was supposed to hold. Users reported a dead GUI after the upgrade (FreeBSD Forums, "Possible solution to the drm-kmod kernel mismatch after upgrade from Bapt", Dec 2024).
- **FreeBSD's fix** was a **separate repo built for each minor release**. `usr.sbin/pkg/FreeBSD.conf.quarterly-release` now defines `FreeBSD-ports-kmods` at `…/${ABI}/kmods_quarterly_${VERSION_MINOR}`, next to `FreeBSD-ports` and `FreeBSD-base` (`base_release_${VERSION_MINOR}`). In other words, FreeBSD itself decided that third-party kmods need their own build lane, keyed to the exact kernel release.
- For people building from source, `PORTS_MODULES` in `make.conf` rebuilds listed ports kmods on every `buildkernel` (`share/man/man5/make.conf.5`; `sys/conf/kern.post.mk`).
- NVIDIA has several legacy branches (304/340/390/470/current) that cover different GPUs. Downstream desktops handled this with a **hand-maintained PCI-ID database** and several driver versions on the image: NomadBSD's `initgfx`, used by helloSystem (`helloSystem/ISO overlays/uzip/initgfx/files/etc/rc.d/initgfx`, `initgfx_device.db`; `setup_nvidia()` loads `${path_nvidia}/${driver}/boot/modules/nvidia.ko`). This suggests `MODULE_PNP_INFO` alone was not enough to choose the right NVIDIA branch. **[inference]**

### 4d. In-kernel lazy autoload (the paths NextBSD broke by deleting `/boot/kernel`)
- The kernel searches `kern.module_path`, a tunable or sysctl defaulting to `"/boot/kernel;/boot/modules"`, using `linker.hints` (`sys/kern/kern_linker.c` lines ~1957–2190, `linker_hints_lookup`, `linker_search_module`). A version mismatch prints "KLD %s: depends on %s - not available or version mismatch".
- In-kernel callers that load modules by name:
  - `vfs_byname_kld` loads a filesystem module on `mount` (`sys/kern/vfs_init.c`, `vfs_mount.c`; OpenZFS SPL).
  - netgraph loads `ng_<type>` (`sys/netgraph/ng_socket.c`).
  - LinuxKPI `request_module` (`sys/compat/linuxkpi/common/include/linux/kmod.h`).
  - iwlwifi calls `kern_kldload` (`sys/contrib/dev/iwlwifi/iwl-drv.c`).
  - **firmware(9)** calls `linker_reference_module(imagename)` (`sys/kern/subr_firmware.c`), with a fallback to raw files in `/boot/firmware/` (`try_binary_file`).
  - net80211's crypto/auth autoload is `#ifdef notyet` and prints "load the %s module by hand" (`sys/net80211/ieee80211_freebsd.c`).
- Userland also calls `kldload` by name: `ifconfig` for `if_*`, `mount` helpers, `kldload` itself, and `rc.d/kld` for `kld_list`.

**Lessons for NextBSD from FreeBSD**
- FreeBSD already gives every module its own match table (`MODULE_PNP_INFO`) and a tool that extracts it from the ELF without loading it (`kldxref`). **Generate each kext's `IOKitPersonalities` from the same ELF metadata** with a `kldxref`-like build-time pass, rather than writing personalities by hand.
- **Keep `MODULE_TIED` for every in-tree module.** Build modules only in the same pipeline run as the kernel.
- **`kern.module_path` is a tunable.** The quickest fix for dead `/boot/kernel` lookups is to point it at the new locations and provide a `linker.hints` there. The cleaner Darwin-style fix is to send by-name lookups to a userland daemon (§5). Firmware lookups need their own answer.

---

## 5. macOS history (prelinked kernel to Kernel Collections)

- **Boot vs on-demand.** Each kext's `OSBundleRequired` (accepted values `Root`, `Local-Root`, `Network-Root`, `Safe Boot`, `Console`; validated in xnu-792 `libsa/catalogue.cpp`) decided whether it went into the boot cache (mkext, later the prelinked kernel). `kextcache(8)` flags `-l`/`-n`/`-s` pick those sets (man.cx/kextcache). Everything else stayed in `/System/Library/Extensions` and loaded on demand.
- **Who decides what loads on demand.** The kernel holds every kext's personalities and matches devices itself. When it needs a kext it does not have, it **does not read the filesystem**. `OSKext::loadKextWithIdentifier` queues a `kKextRequestPredicateRequestLoad` for the bundle ID, pings the IOKit daemon (kextd, later kernelmanagerd) and returns `kOSKextReturnDeferred`. If the daemon is not running it logs "Kext %s might not load - … is currently unavailable" (`apple-oss-distributions/xnu libkern/c++/OSKext.cpp` ~6110–6180).
- **Cache staleness.** The prelinked kernel is rebuilt by `kextcache -u`. kextd triggers rebuilds (`OSKext::considerRebuildOfPrelinkedKernel`), and timestamp files record cache state (`kextcache.8`).
- **Big Sur (11) Kernel Collections.**
  - The **Boot KC** holds the kernel plus kexts needed to boot.
  - The **System KC** holds the remaining Apple kexts, loaded after it.
  - The **Auxiliary KC** in `/Library/KernelCollections` holds third-party kexts. kernelmanagerd builds it after user approval. `kmutil` replaces kextload, kextunload and kextcache (Eclectic Light, "Managing kernel extensions", 2024-12-03; "Extensions are moving away from the kernel", 2021-07-07). On Apple silicon with Full Security there is no AKC by default.
  - **`kmutil` is not open source.** In the open-source `kext_tools-779`, `kextcache` calls `shimKextcacheArgsToKMUtilAndRun()` unless `legacyBehavior` is set (`kextcache_main.c` ~254). Porting kext_tools therefore gets the legacy prelinked-kernel path and the `kcgen`/`kctool` sources, not a working KC builder. That is why PureDarwin and ravynOS both wrote their own.
- **How third-party kexts survive kernel updates.** They do not link against the kernel directly. They link against **codeless KPI kexts** inside `System.kext/PlugIns` (`com.apple.kpi.bsd`, `.iokit`, `.libkern`, `.mach`, `.private`, `.unsupported`). Each one has `CFBundleVersion = ###KERNEL_VERSION_LONG###` and `OSBundleCompatibleVersion = 8.0.0b1` (`xnu config/System.kext/PlugIns/*/Info.plist`). A kext declaring `OSBundleLibraries` `com.apple.kpi.bsd >= 8.0` keeps loading across kernel versions, because Apple keeps those symbol sets stable. Apple's own kexts, which use private interfaces, ship in lockstep with the kernel inside the Boot/System KCs.
- **Lessons**:
  - (a) The **boot set vs on-demand split** maps onto NextBSD's choice between building into the kernel or preloading and shipping as a loadable bundle.
  - (b) Darwin's answer to in-kernel lazy loading is a **kernel → daemon request by bundle ID**, not kernel file I/O.
  - (c) Darwin can version kexts loosely only because of the stable KPI symbol sets. **FreeBSD's KBI promise is weaker** (§4c), and NextBSD patches the kernel, so NextBSD should pin everything to one exact kernel build and not copy Apple's loose `>= 8.0` versioning.

---

## 6. GhostBSD, helloSystem, MidnightBSD

- **GhostBSD** builds its own pkgbase (`GhostBSD-kernel-generic`, `GhostBSD-kernel-man` in `ghostbsd/ghostbsd-build packages/base`). It also keeps a **forked ports tree with its own drm-kmod ports** (`ghostbsd/ghostbsd-ports graphics/drm-61-kmod`, `drm-66-kmod`, `drm-612-kmod`, `nvidia-drm-kmod`, `nvidia-drm-kmod-580`) and installs a curated `packages/drivers` list (`drm-kmod`, `realtek-re-kmod`, `wifi-firmware-kmod`, `utouch-kmod`, and others). In practice it **builds third-party kmods itself against its own kernel**, so kernel and kmods come from the same build. **[inference from repo layout]**
- **helloSystem** (inherited from NomadBSD) uses `initgfx`, a boot-time script with a hand-kept PCI-ID → driver database. It `kldconfig`s and `kldload`s `i915kms.ko`/`radeonkms.ko`/`amdgpu.ko` from `/boot/modules`, or one of several NVIDIA versions from `/usr/local/nvidia/<ver>/boot/modules` (`helloSystem/ISO …/rc.d/initgfx`). It works, but it duplicates match data the modules already carry and has to be maintained by hand.
- **MidnightBSD**: not investigated in depth. **[unconfirmed]**

---

## 7. Answers to the five decision questions

1. **What to build in vs ship as a bundle.**
   - Build in, or put in a single boot set, everything needed to reach the root filesystem and start launchd: Mach/IPC, root storage path, root filesystem, console, entropy/crypto. Precedent: the 2015 `COMPAT_MACH_STATIC`; Apple's `OSBundleRequired=Root/Local-Root` and the Boot KC; PureDarwin and ravynOS fixed boot lists.
   - Keep that set in **one list** shared by image build and on-device rebuild (PureDarwin `kc-kexts.nix`).
   - Ship everything else as on-demand bundles.
2. **Version-locking to the kernel.**
   - FreeBSD's own answers are `MODULE_TIED` (exact `__FreeBSD_version`), per-minor kmods repos, and `.OSVERSION` package-version suffixes.
   - What goes wrong otherwise: drm-kmod built on 14.1 failing on 14.2; Darling's years of kernel-update releases; ravynOS mixing its own kernel with FreeBSD's kmod packages.
   - NextBSD patches the kernel without necessarily bumping `__FreeBSD_version`, so **key on something stronger, such as the kernel build ID or UUID**. Put it in a codeless KPI-kext version, the Info.plist and the package version, and have the loader refuse a mismatch. **[inference]**
3. **Separating graphics and third-party drivers.** Yes. FreeBSD (separate `FreeBSD-ports-kmods` repo for each minor release), GhostBSD (own ports fork) and helloSystem (separate NVIDIA trees) all did. NextBSD's existing `nextbsd/drm-kmod` fork and `nextbsd-kernel-extensions` repo already point that way. The rule that matters is that they are **rebuilt in the same pipeline run, against the same kernel artifact**, and released together.
4. **Match data from `MODULE_PNP_INFO`.** Generate `IOKitPersonalities` at build time from the ELF `MDT_PNP_INFO` records, reusing `kldxref`'s parser (`usr.sbin/kldxref/kldxref.c`). LinuxKPI drivers already emit PCI PNP data. Expect devmatch's known problems (false positives, several modules claiming one device, hence `devmatch_blocklist`) and NVIDIA's legacy-branch selection to need extra keys such as `IOProbeScore` or an override table.
5. **In-kernel lazy autoload.** Apple sends a request to a userland daemon by bundle ID and defers (`OSKext::loadKextWithIdentifier`). FreeBSD reads `kern.module_path` plus `linker.hints` from inside the kernel.
   - NextBSD must cover `vfs_byname_kld`, netgraph `ng_*`, LinuxKPI `request_module`, iwlwifi, and **firmware(9) `linker_reference_module`**.
   - Choose between (i) setting `kern.module_path` to the kext binary directories and generating `linker.hints` there, which is cheap and keeps FreeBSD semantics, and (ii) a Darwin-style upcall to the kext daemon, which follows Darwin patterns but needs the daemon running before the first `mount`.
   - Firmware also has the `/boot/firmware/` raw-file fallback.

---

## 8. Lessons for NextBSD, ranked

1. **Keep FreeBSD drivers unchanged and make the kext only the packaging and matching layer.** ravynOS gave up FreeBSD drivers for real IOKit and was left with ICH9-only AHCI and an unaccelerated framebuffer (#529, #554).
2. **Build every module and kext in the same pipeline run as the kernel, tied to that exact build**, with a build ID stronger than `__FreeBSD_version`. drm-kmod's minor-release breakage, Darling's LKM churn and FreeBSD's move to per-minor kmods repos all show what drift costs.
3. **Redirect the in-kernel by-name loads before deleting `/boot/kernel`.** That covers `kern.module_path` + `linker.hints`, or a kext-daemon upcall as in XNU `OSKext.cpp`, and must include firmware(9), mount, netgraph and LinuxKPI.
4. **Generate `IOKitPersonalities` from `MODULE_PNP_INFO` with a kldxref-style build step.** Do not hand-write tables the way helloSystem's `initgfx` database does.
5. **Keep a single boot-set list** used by both image build and on-device rebuild (PureDarwin `kc-kexts.nix`). Build in what is needed before the kext loader runs.
6. **Plan for a host-side boot-cache or prelink tool.** `kmutil` is closed and `kextcache` calls it. ravynOS (`plktool`) and PureDarwin (`kc-tools`) both wrote their own.
7. **Keep graphics and third-party kmods in a separate repo and package lane, released in lockstep with the kernel.** This follows FreeBSD `FreeBSD-ports-kmods`, GhostBSD's ports fork and the NVIDIA multi-version precedent.
8. **Use codeless KPI kexts** (one per kernel build) so `OSBundleLibraries` dependencies resolve the Darwin way. Do not copy Apple's loose `>= 8.0` compatibility, because FreeBSD's KBI cannot support it.

## Sources (primary)
- ravynOS: `ravynsoft/ravynos` commit `9d813c08`; branch `darwin` `Kernel/_PROVENANCE`, `Kernel/Makefile`, `Kernel/Extensions/Makefile`, `Developer/Default.xctoolchain/plktool/plktool.c`; pre-migration `2cc6b868` `sys/amd64/conf/RAVYN`, `sys/modules/mach/Makefile`, `ISO/build.sh`, `ISO/settings/*`; discussions https://github.com/ravynsoft/ravynos/discussions/529 and /554; issues #358, #433, #437; `ravynsoft/drm-kmod`; `ravynsoft/darwinbits`.
- Original NextBSD: `pcbsd/NextBSD` (branch `NextBSD-CURRENT`) `sys/modules/mach/Makefile`, `sys/conf/options`, `sys/amd64/conf/MACHTEST`; https://en.wikipedia.org/wiki/NextBSD; https://www.osnews.com/story/28807/jordan-hubbard-discusses-nextbsd-at-bafug/; https://www.phoronix.com/news/NeXTBSD-FreeBSD-X-Announced
- PureDarwin: `PureDarwin/PureDarwin` `nix/lib/kc-kexts.nix`, `nix/pkgs/toolchain/kc-tools-guest.nix`, `src/Kernel/Extensions/`; `PureDarwin/kc-tools` README.
- Darling: https://github.com/darlinghq/darling/releases (v0.1.20200120, v0.1.20200331, v0.1.20220704); `darlinghq/darling-iokitd`.
- FreeBSD src: `sys/sys/module.h`, `sys/kern/kern_linker.c`, `sys/kern/subr_firmware.c`, `sys/kern/vfs_init.c`, `sys/netgraph/ng_socket.c`, `sys/net80211/ieee80211_freebsd.c`, `sys/compat/linuxkpi/common/include/linux/{kmod.h,pci.h}`, `sys/conf/{kmod.mk,kern.post.mk}`, `usr.sbin/kldxref/kldxref.c`, `sbin/devmatch/devmatch.c`, `sbin/devd/devmatch.conf`, `libexec/rc/rc.d/devmatch`, `stand/common/module.c`, `Makefile.inc1`, `usr.sbin/pkg/FreeBSD.conf.{latest,quarterly-release}`, `share/man/man9/{DECLARE_MODULE.9,MODULE_PNP_INFO.9}`, `share/man/man5/make.conf.5`.
- FreeBSD ports: `graphics/drm-kmod/Makefile`, `graphics/drm-612-kmod/Makefile`, `Mk/Uses/kmod.mk`, `Mk/bsd.port.mk`, `Keywords/kld.ucl`; forum thread https://forums.freebsd.org/threads/possible-solution-to-the-drm-kmod-kernel-mismatch-after-upgrade-from-bapt.96058/
- Apple: `apple-oss-distributions/xnu` `libkern/c++/OSKext.cpp`, `config/System.kext/PlugIns/*/Info.plist`; `apple-oss-distributions/kext_tools` (`kextcache_main.c`, `kextcache.8`, `kcgen_main.c`); https://opensource.apple.com/source/xnu/xnu-792/libsa/catalogue.cpp.auto.html; https://man.cx/kextcache(8); https://eclecticlight.co/2024/12/03/managing-kernel-extensions/; https://eclecticlight.co/2021/07/07/extensions-are-moving-away-from-the-kernel/
- GhostBSD: `ghostbsd/ghostbsd-build packages/{base,drivers}`; `ghostbsd/ghostbsd-ports graphics/*-kmod`. helloSystem: `helloSystem/ISO overlays/uzip/initgfx/files/etc/rc.d/initgfx`.
