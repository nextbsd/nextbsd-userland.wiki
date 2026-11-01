# E21: FreeBSD module → kext conversion — plan

Epic: [nextbsd/nextbsd#546](https://github.com/nextbsd/nextbsd/issues/546). Tickets are listed under "Tickets" below. The conversion ticket so far is [nextbsd/nextbsd#179](https://github.com/nextbsd/nextbsd/issues/179);
the maintainer's module catalog is
[nextbsd-kld-to-kext-catalog](https://pkgdemon.github.io/nextbsd-kld-to-kext-catalog.html?v=20260607).

Scoped 2026-10-24 against nextbsd-kernel `474e798`, nextbsd-kernel-extensions `a35dc83`,
nextbsd-userland `2b67a30`, FreeBSD `releng/15.1`, and Apple `xnu-12377.121.6`,
`kext_tools-326.95.1` and autofs-322.

Audits behind this plan (read-only, 2026-10-24):

1. [Module inventory and classification](E21-Audit-1-Module-Inventory) — with the data file
   [E21-Kext-Module-Inventory.tsv](https://raw.githubusercontent.com/wiki/nextbsd/nextbsd-userland/E21-Kext-Module-Inventory.tsv)
   (one row per built `.ko`, per arch).
2. [Repos, CI, packaging and build time](E21-Audit-2-Repos-CI-Packaging)
3. [Kext format and loading model vs Darwin](E21-Audit-3-Loading-Model)
4. [Prior art: ravynOS, original NextBSD, PureDarwin, Darling, FreeBSD, macOS](E21-Audit-4-Prior-Art)

## Direction

**End state (beyond this epic):** `freebsd-src` is replaced altogether. NextBSD's source lives in
its own repos, each holding only the code for its part, unlike FreeBSD's single tree:

| Repo | Holds |
|---|---|
| **nextbsd-kernel** | The kernel's own source: core, VM, VFS, network core, the boot-critical drivers and filesystems compiled in, and NextBSD's Mach and IOKit work |
| **nextbsd-kernel-extensions** | The source of every FreeBSD-derived driver, filesystem and protocol that ships as a kext, each built into its own bundle |
| **nextbsd-kernel-extensions-graphics** | The source of the graphics drivers ported from Linux (drm-kmod) |
| **nextbsd-kernel-extensions-nvidia** | The NVIDIA kexts. Proprietary, so in its own repo, apart from the other two (D3) |

This is Apple's layout (`xnu` for the kernel, separate projects for kexts), not packaging wrappers
around a FreeBSD build. The repos are split by license and origin.

**This epic does not move any source.** Today NextBSD is FreeBSD `releng/15.1` plus a patch series,
so upstream security fixes and driver updates cost a rebase. Owning hundreds of drivers' source
before there is a reason to would turn every upstream fix into manual work. ravynOS shows the cost:
once it owned its drivers, its hardware support collapsed (audit 4).

What this epic **does** do is make the split cheap later. Two requirements:
1. **The SDK boundary.** The kernel publishes a versioned kernel SDK, and the extension repos build
   *only* against it, never against the kernel's source or object tree (P2).
2. **One directory per kext.** Each kext has its own directory in nextbsd-kernel-extensions, whose
   description file names its source path. Today that points into `freebsd-src`. Later the source moves
   into the directory itself, so moving one module is a change to one directory (P4).

The source split itself is its own epic, [E22](E22-Source-Split-Direction), done module by module.
E21 has to respect it; see "Constraints from the source split (E22)".

Other principles:
- **The kext is the packaging and matching layer.** The FreeBSD driver code stays unchanged
  (prior-art lesson 1: ravynOS dropped FreeBSD drivers for XNU and is back to AHCI-on-ICH9 and an
  unaccelerated framebuffer).
- **Boot and live-CD code stays compiled into the kernel.** UFS, tmpfs, cd9660, unionfs, nullfs,
  devfs, msdosfs, geom_uzip/md/label/part, the root storage drivers, the console, and the kernel
  interfaces kexts link against. On macOS the booter loads these from the Boot Kernel Collection;
  on NextBSD they are simply part of the kernel binary. Nothing else needs early loading today
  (audit 3 §4).
- **Every kext is built for exactly one kernel build and refuses any other.**
- **Loading follows Darwin:**
  - drivers are matched by the in-kernel IOKit catalogue;
  - filesystems are loaded on demand by the program that mounts them;
  - when the kernel needs a module by name, it asks kextd, which loads the kext.

## Ground rules

- **The only acceptance gate is existing CI passing as-is.** No new tests or markers, and no
  hardware verification.
- Agents open non-draft PRs and never merge. They never trigger nextbsd-pkg or the ISO/IMG builds.
- Prose says "NextBSD". "FreeBSD" appears only for upstream code, the `__FreeBSD__` macro, or
  "inherited from FreeBSD".

## What the audits found (summary)

**Inventory** (audit 1):
- The modules job links 856 `.ko` on amd64 and 721 on arm64.
- 243 (amd64) and 157 (arm64) of those are already compiled into the kernel, so they are built for nothing.
- That leaves 644 module-only `.ko` across both arches:
  - 264 hardware drivers: 130 with PNP match data and 134 without; 18 need firmware;
  - 57 firmware images, 53 netgraph nodes, 53 network pseudo-interfaces and protocols;
  - 27 driver helper libraries, 21 GEOM classes, 12 filesystems;
  - about 50 to drop (test/stub, syscons-only, binary-blob RAID).
- About 100 drivers are compiled in on amd64 but are modules on arm64, so the mapping has to be per-arch.
- **arm64 has no 802.11 stack at all,** so `device wlan_xauth` is a no-op there and on RPI5.

**CI and lockstep** (audit 2):
- **Kexts are not rebuilt on ordinary kernel merges.** The kernel only dispatches `kernel-updated`
  on a toolchain bump. (The maintainer has decided to keep it that way and add a manual full-chain
  rebuild instead; see P0 step 1.) Today the kernel's `continuous` release is from 10-23 and the kexts' from 10-21,
  about 10 kernel merges apart. This is the root cause of
  [kernel-extensions#46](https://github.com/nextbsd/nextbsd-kernel-extensions-graphics/issues/46) and
  [nextbsd-pkg#12](https://github.com/nextbsd/nextbsd-pkg/issues/12).
- **Kexts are built from a different tree than the kernel.** The kext repo clones kernel HEAD
  (the dispatched `sha` is never read) and does not lay in `src-overlay/`.
- **Stale graphics kexts:** a legacy `graphics-kexts.tar.gz` (Aug 18) probably overwrites the current
  amd64 graphics kexts in two boot lanes.
- **About 1.4 GB of release assets nobody uses:** `nextbsd-modules-*`.
- **Kernel PRs build twice.**
- **Wrapping all 343 catalog candidates with `ko2kext.sh` took 6.6 s.** Personalities, symbol
  checks and firmware add an estimated 2–4 min. Build time is not the obstacle. The obstacle is the
  2285-line `build.yml` with hand-written steps per kext.
- **19 fetch/dispatch sites reference `nextbsd-kernel-extensions`,** and all of them swallow errors.
  Creating a new repo under that name while any of them still uses it would make images quietly ship
  without graphics kexts. So the name is reused only after every working reference points at the
  renamed repo (P1, step 8).

**Loading model** (audit 3):
- `KextManagerLoadKextWithIdentifier()` doesn't work yet. `KextManager.c` is vendored but not built,
  and kextd only listens on `HOST_KEXTD_PORT`. This blocks
  [userland#436](https://github.com/nextbsd/nextbsd-userland/issues/436) and
  [nextbsd-kernel-extensions#7](https://github.com/nextbsd/nextbsd-kernel-extensions/issues/7).
- kextd scans `/System/Library/Extensions` once, at startup.
- `ko2kext.sh` marks every kext `OSBundleRequired=Root`.
- There is no way to declare a dependency on something compiled into the kernel.
- The IOKit matcher handles PCI and device tree only, not USB or ACPI.
- **net80211 never autoloads, even upstream:** `ieee80211_load_module()` is `#ifdef notyet` in 15.1.

**Prior art** (audit 4):
- Build modules in lockstep with the kernel, with a build ID stronger than `__FreeBSD_version`.
- Generate match data from `MODULE_PNP_INFO` as `kldxref` does.
- Keep graphics and third-party modules on their own line, released in lockstep.
- Use codeless kexts that stand for the kernel (as PureDarwin does).

## Key decisions (defaults used unless the maintainer says otherwise)

| # | Decision | Default |
|---|---|---|
| D1 | Where the FreeBSD module kexts are built | **nextbsd-kernel-extensions** (maintainer's direction). It builds against a kernel SDK the kernel publishes (P2), and later holds the module source itself (E22). Audit 2 recommended building inside nextbsd-kernel, but that runs against the end state |
| D2 | Graphics repo | **Decided: rename** today's `nextbsd-kernel-extensions` (code, issues and releases unchanged) to **`nextbsd-kernel-extensions-graphics`**, and its package to `NextBSD-kernel-extensions-graphics`. Then a **brand-new** `nextbsd-kernel-extensions` repo and `NextBSD-kernel-extensions` package for the FreeBSD kexts (P1) |
| D3 | NVIDIA | **Decided: its own repo, `nextbsd-kernel-extensions-nvidia`,** and package `NextBSD-kernel-extensions-nvidia`. It is the only proprietary code, ships several driver branches side by side ([nextbsd#383](https://github.com/nextbsd/nextbsd/issues/383)), and follows NVIDIA's release schedule. **Split out first, before P0** (N1–N4), building against the published graphics kexts |
| D4 | Packages | One package per repo: `NextBSD-kernel-extensions` (all FreeBSD kexts and their firmware), `NextBSD-kernel-extensions-graphics`, and `NextBSD-kernel-extensions-nvidia`. Firmware is about 506 MB of the amd64 total against about 125 MB of kext code; splitting it out is deferred until size matters |
| D5 | Keep-in-kernel set | Audit 1 §2a. Add **em** back (retire `IntelEthernet.kext`). Compile the **net80211 core and all its plug-ins into both arches**, since they never autoload |
| D6 | The "compile it in" tickets | [kernel#228](https://github.com/nextbsd/nextbsd-kernel/issues/228) (UDF/iconv): kexts once the filesystem loader works, compiled in until then. [#230](https://github.com/nextbsd/nextbsd-kernel/issues/230) (ZFS): compile in only if ZFS root is supported. [#231](https://github.com/nextbsd/nextbsd-kernel/issues/231): netgraph core and the Bluetooth protocol stack compiled in; ng_ubt and ubtbcmfw become USB-matched kexts. [#236](https://github.com/nextbsd/nextbsd-kernel/issues/236): needed regardless |
| D7 | Bundle naming | The catalog's `org.nextbsd.<group>.<Name>` scheme, applied **uniformly** (CamelCase, including filesystems), keyed per `.ko`, with aliases listed |
| D8 | Not converted | Test and stub modules, syscons-only modules, binary-blob RAID (`hpt*`), and anything already compiled into that arch's kernel |
| D9 | Kernel-requested loads ([kernel#52](https://github.com/nextbsd/nextbsd-kernel/issues/52)) | **Revised (maintainer, 2026-10-28): none.** Kexts load from userland only, as on Darwin, where the kernel never loads filesystem kexts on its own: hardware through IOKit matching and kextd, filesystems through `KextManagerLoadKextWithIdentifier()` from the mount helpers and automount ([userland#438](https://github.com/nextbsd/nextbsd-userland/issues/438), [#436](https://github.com/nextbsd/nextbsd-userland/issues/436)). The kernel's by-name load paths (`vfs_byname_kld`, netgraph `mkpeer`, LinuxKPI `request_module`, `kldload <name>`) stay dead on purpose. The earlier `kern_kldload` pre-hook ([kernel#363](https://github.com/nextbsd/nextbsd-kernel/pull/363)) was closed unmerged |
| D10 | Kernel-originated load security | Each bundle opts in with an Info.plist key before an unprivileged action (user mount, netgraph socket) may load it |
| D11 | Darwin shape for networking (maintainer, 2026-10-28) | Physical Ethernet and Wi-Fi drivers are kexts (em included, on both arches; this supersedes D5's "add em back"), `wlan` + every plug-in + `linuxkpi_wlan` are one family kext, and `if_vtnet` stays compiled in so VMs and single-user mode have a network |
| D12 | Autoload rule (maintainer, 2026-10-28) | **A hardware driver ships as a kext only if it autoloads on the hardware it supports** (a personality the in-kernel IOCatalogue matcher handles: PCI and device tree today, USB/ACPI/PCI class with [kernel#329](https://github.com/nextbsd/nextbsd-kernel/issues/329)); otherwise it stays compiled in. Modules not compiled in today that cannot autoload are held back until their matcher lands. The kext build enforces it. Non-hardware kexts load on request from userland (#436) |
| D13 | Hardware baseline (maintainer, 2026-10-28) | About **2012 and newer**, plus current server, cloud and VM devices and the arm64 boards NextBSD targets. Pre-2010 drivers are neither converted nor kept in the kernel (amd64's kernel shrinks by roughly a third). Per-module decisions and reasons live in `data/` in nextbsd-kernel-extensions. No i386 image (FreeBSD publishes no i386 15.x release) |
| D14 | Realtek (maintainer, 2026-10-28) | Realtek's official driver (ports `net/realtek-re-kmod`, 1G to 10G) is vendored as the `re` kext and replaces base `re` (same module name), with a `MODULE_PNP_INFO` patch so it autoloads. BSD-4-clause |
| D15 | Order (maintainer, 2026-10-28) | [kernel#329](https://github.com/nextbsd/nextbsd-kernel/issues/329) (USB, ACPI `_HID`, PCI class matching) first, then the full kext conversion and the kernel trim |

## Status (2026-10-28)

**Done:**
- **USB, ACPI `_HID` and PCI-class matching:** [kernel#358](https://github.com/nextbsd/nextbsd-kernel/pull/358) and [userland#472](https://github.com/nextbsd/nextbsd-userland/pull/472).
- **The conversion:** [nextbsd-kernel-extensions#12](https://github.com/nextbsd/nextbsd-kernel-extensions/pull/12) ships **232 amd64 / 235 arm64** kexts as `freebsd-kexts-<arch>.tar.gz`, built against the kernel SDK ([#13](https://github.com/nextbsd/nextbsd-kernel-extensions/pull/13) and [#15](https://github.com/nextbsd/nextbsd-kernel-extensions/pull/15) fixed dependencies and held eight kexts kldload would refuse).
  - Every kext is a directory seeded from `data/`.
  - Personalities and `OSBundleLibraries` come from each module's own `MODULE_PNP_INFO`/`MODULE_DEPEND`.
  - The build fails if a hardware kext has no personality (D12), if any kext has a symbol kldload can't resolve, or if a `MODULE_DEPEND` is met by neither a kext nor the kernel (the SDK's `kernel.modules`, [kernel#362](https://github.com/nextbsd/nextbsd-kernel/pull/362)).
- **Renames:** `IntelWiFi` is now **`IntelIwlwifi`** (`org.nextbsd.driver.IntelIwlwifi`), and `autofs` is `AutoFS`. The graphics and NVIDIA renames are [nextbsd/nextbsd#593](https://github.com/nextbsd/nextbsd/issues/593).
- **Libraries:** these load as dependencies and carry no personality: `USBEthernet` (uether), `GPIOBus`, `SPIBus`, `Ow`, `HIDGame`, `AthkCommon`.

**Held:**
- drivers on buses the matcher doesn't handle yet (HID bus, virtio, VMBus);
- `if_cxgbe` and `qat`, which have no PNP table, together with `t4_tom`, `cxgbei`, `qat_api` and `qat_common`;
- `aq`, `ath11k`, `ath12k` and `mt76`, which don't build on releng/15.1.

The full list, with reasons, is `data/not-converted.tsv`.

**Merged:** the kernel trim, [kernel#359](https://github.com/nextbsd/nextbsd-kernel/pull/359). On amd64, em0 now autoloads from `IntelEM.kext` in the boot test. The same PR makes the IOKit matcher rematch once per personality push batch.
- the PCI NICs and net80211 leave the kernel;
- pre-2012 NICs and Wi-Fi are dropped;
- `vtnet` and the arm64 board NICs stay compiled in ([kernel#361](https://github.com/nextbsd/nextbsd-kernel/issues/361) tracks moving them).

**Follow-ups:**
- HID bus, virtio and VMBus matching: [kernel#360](https://github.com/nextbsd/nextbsd-kernel/issues/360).
- cxgbe and qat, and drivers that don't build on releng/15.1: [kernel-extensions#14](https://github.com/nextbsd/nextbsd-kernel-extensions/issues/14).
- `kgssapi_krb5` is dropped (nextbsd-kernel-extensions#16): NFS Kerberos is not supported, and its stale `MODULE_DEPEND` on `rc4`, which stays dropped, would make kldload refuse it.

## Kext loaders review (maintainer, 2026-10-28)

With D9 revised, the kernel doesn't load modules by name, so every kext needs something in userland to load it. The maintainer reviewed every group against what Darwin does. The rule that came out of it: **a kext ships only if something loads it** (IOKit matching, another kext's `OSBundleLibraries`, or a planned userland loader). What xnu builds in is compiled into NextBSD's kernel, and the rest is dropped.

- **Compiled into the kernel** ([kernel#365](https://github.com/nextbsd/nextbsd-kernel/pull/365)): bridge with STP, lagg, epair, IPsec and enc, pf and pflog, DTrace with its providers (and fasttrap on amd64), nmdm, UDF, iconv and its msdosfs/cd9660/UDF tables, and the APM and EBR partition schemes. Patch 0070 fills the gaps in FreeBSD's support for compiling DTrace in.
- **Kept as kexts:** hardware drivers and their libraries (IOKit matching and dependencies); AutoFS (loaded by automount through #436); the GEOM layers geli and gmirror (partition-type matching, [kernel#364](https://github.com/nextbsd/nextbsd-kernel/issues/364)); the Bluetooth stack's 7 kexts (NgUbt autoloads, and the rest wait for E16's re-plan).
- **Later, through tickets:** ZFS through DiskArbitration ([userland#477](https://github.com/nextbsd/nextbsd-userland/issues/477), E15); bhyve and Hypervisor.framework in their own repo (E27, [nextbsd#595](https://github.com/nextbsd/nextbsd/issues/595)); a Darwin-shaped Bluetooth re-plan without FreeBSD's helper daemons and without vkbd (E16, [nextbsd#473](https://github.com/nextbsd/nextbsd/issues/473)).
- **LaunchDaemons:** only two remain, both disabled by default ([userland#476](https://github.com/nextbsd/nextbsd-userland/issues/476)): `org.nextbsd.pfctl` and `org.nextbsd.InternetSharing`.
- **Dropped:** ipfw and its NAT, pfsync, pflow, dummynet; GRE, VXLAN, CARP, me, WireGuard and OpenVPN (userland VPNs use the built-in tun); the netgraph plumbing; RDMA and InfiniBand; server networking; iSCSI and storage targets; kgssapi (with kgssapi_krb5, so NFS Kerberos isn't supported); cpuctl; the MAC policies; TCP research; ext2fs, smbfs and p9fs; the unused crypto, GEOM classes and developer tools; leftovers (sem, cuse, opensolaris, vkbd). 150 kexts in all ([kernel-extensions#18](https://github.com/nextbsd/nextbsd-kernel-extensions/pull/18)); `data/decisions.tsv` gives each reason.

Result: **116 kexts, 82 on amd64 and 93 on arm64** (down from 232 and 235).


Epic: [nextbsd/nextbsd#546](https://github.com/nextbsd/nextbsd/issues/546) (36 sub-issues, 2026-10-24). The tickets for the new FreeBSD
kexts repo were filed in nextbsd/nextbsd and transferred there on 2026-10-28 (nextbsd#555–#559 are now
nextbsd-kernel-extensions#2–#6; the graphics repo's #92, autofs.kext, is now #7). Everything else in the old repo
followed the rename into the graphics repo.

| Step | What | Ticket(s) |
|---|---|---|
| N1–N2 | Create the NVIDIA repo; build against published graphics kexts | [nextbsd#547](https://github.com/nextbsd/nextbsd/issues/547) |
| N3 | `NextBSD-kernel-extensions-nvidia` package | [nextbsd-pkg#22](https://github.com/nextbsd/nextbsd-pkg/issues/22) |
| N4 | NVIDIA consumers point at the new repo; old job removed | [nextbsd#548](https://github.com/nextbsd/nextbsd/issues/548) |
| 1 | Chain rebuilds only on upstream change or a manual full-chain run | [nextbsd-kernel#324](https://github.com/nextbsd/nextbsd-kernel/issues/324) |
| 2 | `ci/prepare-src.sh` used by kext builds at the dispatched sha | [nextbsd-kernel#325](https://github.com/nextbsd/nextbsd-kernel/issues/325) |
| 3 | `KERNEL-BUILD-ID` stamped; nextbsd-pkg refuses a mismatch (superseded 2026-11-01: it now holds the ABI version `27.0`, [nextbsd-kernel#376](https://github.com/nextbsd/nextbsd-kernel/issues/376)) | [nextbsd-kernel#326](https://github.com/nextbsd/nextbsd-kernel/issues/326), [nextbsd-pkg#12](https://github.com/nextbsd/nextbsd-pkg/issues/12), [nextbsd-kernel-extensions#46](https://github.com/nextbsd/nextbsd-kernel-extensions-graphics/issues/46) |
| 3b | Image lanes refuse a mismatch | [nextbsd#549](https://github.com/nextbsd/nextbsd/issues/549) |
| 4 | Delete the stale `graphics-kexts.tar.gz` release asset | [nextbsd#550](https://github.com/nextbsd/nextbsd/issues/550) |
| 5 | Rename to `nextbsd-kernel-extensions-graphics` | [nextbsd#551](https://github.com/nextbsd/nextbsd/issues/551) |
| 6 | `NextBSD-kernel-extensions-graphics` package | [nextbsd-pkg#23](https://github.com/nextbsd/nextbsd-pkg/issues/23) |
| 7 | All triggers and consumers use the new name, failing loudly | [nextbsd#552](https://github.com/nextbsd/nextbsd/issues/552) |
| 8 | Gate: no working reference to the old name | [nextbsd#553](https://github.com/nextbsd/nextbsd/issues/553) |
| 9 | New `nextbsd-kernel-extensions` repo | [nextbsd#554](https://github.com/nextbsd/nextbsd/issues/554) |
| 10 | New `NextBSD-kernel-extensions` package | [nextbsd-pkg#24](https://github.com/nextbsd/nextbsd-pkg/issues/24) |
| 11 | Kernel SDK | [nextbsd-kernel#327](https://github.com/nextbsd/nextbsd-kernel/issues/327) |
| 12 | Kext repos build only against the SDK | [nextbsd-kernel-extensions#2](https://github.com/nextbsd/nextbsd-kernel-extensions/issues/2) |
| 13 | `kldload` of a built-in module returns `EEXIST` | [nextbsd-kernel#236](https://github.com/nextbsd/nextbsd-kernel/issues/236) |
| 14 | em back into the kernel; retire IntelEthernet.kext | [nextbsd-kernel#328](https://github.com/nextbsd/nextbsd-kernel/issues/328) |
| 15 | net80211 compiled into both arches | [nextbsd-kernel#53](https://github.com/nextbsd/nextbsd-kernel/issues/53) |
| 16 | Compile-in decisions (D6) | [nextbsd-kernel#228](https://github.com/nextbsd/nextbsd-kernel/issues/228), [nextbsd-kernel#230](https://github.com/nextbsd/nextbsd-kernel/issues/230), [nextbsd-kernel#231](https://github.com/nextbsd/nextbsd-kernel/issues/231) |
| 17 | One directory per kext | [nextbsd-kernel-extensions#3](https://github.com/nextbsd/nextbsd-kernel-extensions/issues/3) |
| 18 | One generic build loop | [nextbsd-kernel-extensions#4](https://github.com/nextbsd/nextbsd-kernel-extensions/issues/4) |
| 19 | Codeless `System.kext` | [nextbsd-kernel-extensions#5](https://github.com/nextbsd/nextbsd-kernel-extensions/issues/5) |
| 20 | Static checks and boot coverage | [nextbsd-kernel-extensions#6](https://github.com/nextbsd/nextbsd-kernel-extensions/issues/6) |
| 21 | Convert the full set, one category at a time | [nextbsd#179](https://github.com/nextbsd/nextbsd/issues/179) |
| 22 | kextd serves KextManager (`org.nextbsd.KernelExtensionServer`) | [nextbsd-userland#438](https://github.com/nextbsd/nextbsd-userland/issues/438) |
| 23 | kextd rescans `/System/Library/Extensions` | [nextbsd-kernel-extensions#50](https://github.com/nextbsd/nextbsd-kernel-extensions-graphics/issues/50) |
| 24 | kextd module-name index | [nextbsd-userland#439](https://github.com/nextbsd/nextbsd-userland/issues/439) |
| 25 | Matcher: PCI class, ACPI `_HID`, USB | [nextbsd-kernel#329](https://github.com/nextbsd/nextbsd-kernel/issues/329) |
| 26 | ~~Kernel-requested loads through kextd~~ dropped (D9); remaining: document the dead by-name paths | [nextbsd-kernel#52](https://github.com/nextbsd/nextbsd-kernel/issues/52) |
| 27 | Shared filesystem kext loader | [nextbsd-userland#436](https://github.com/nextbsd/nextbsd-userland/issues/436) |
| 28 | `autofs.kext` | [nextbsd-kernel-extensions#7](https://github.com/nextbsd/nextbsd-kernel-extensions/issues/7) |

## Phases and order

Each item is one PR, gated by CI as-is. The NVIDIA split (N1–N4) comes first. After it, P0 and P1 can
proceed; they don't depend on each other.

### First — split NVIDIA out (before anything else)
NVIDIA moves out of today's `nextbsd-kernel-extensions` (still under that name) into its own repo first.
It reuses no name, so it needs no gate, and every later step then has one less thing to carry.

> **Blocked (2026-10-24, maintainer decision)** pending a plan for a NextBSD-built Mesa
> (`nextbsd-xlibre`). The build pins the driver but fetches FreeBSD's patches from `freebsd-ports/main`
> and `libgbm.so.1` from the current `mesa-libs` package. If NextBSD ships its own Mesa, the NVIDIA
> bundle stops carrying `libgbm.so.1` and depends on it instead. Details on
> [nextbsd#547](https://github.com/nextbsd/nextbsd/issues/547). The rest of E21 (P0 onward) does not
> depend on this and can proceed.

N1. **Create `nextbsd-kernel-extensions-nvidia`** (D3), and move the NVIDIA build into it: the
    `nvidia build` job and its tools (`nvidia-activate.sh`, `nvidia-mkbundle.sh`, `nvidia-portpatch.sh`,
    `gen-nvidia-personalities.sh`). Transfer the NVIDIA issues.
N2. **Get `drm.ko` from the published graphics kexts, not by rebuilding drm-kmod.** `nvidia-drm` is
    built against drm-kmod's 6.12 source, and its configure step reads symbols from the built `drm.ko`
    (`CONFTEST_BSD_KMODPATHS`). Today the job takes `drm.ko` from the drm-kmod job (`needs: drm-kmod`).
    In the new repo:
    - the NVIDIA build downloads the currently published graphics kexts and takes `drm.ko` and
      `dmabuf.ko` out of `IOGraphics.kext` and `DMABuf.kext`, which wrap the unmodified `.ko`;
    - it checks the kernel build ID matches (P0), then builds.

    **No automatic trigger for now** (maintainer decision): the graphics repo does not dispatch to the
    NVIDIA repo. After new graphics kexts publish, the NVIDIA build is run by hand. At runtime the
    NVIDIA kext depends on `IOGraphics.kext` through `OSBundleLibraries`.
N3. **Package `NextBSD-kernel-extensions-nvidia`,** a dependency of `NextBSD-everything` as the NVIDIA
    kexts are today. Remove the NVIDIA kexts from today's package in the same change.
N4. **Point the consumers at the new repo,** failing loudly: nextbsd-pkg, nextbsd `build.sh`, the PR
    lanes. Then delete the NVIDIA job and tools from today's repo.

### P0 — lockstep fixes before the split (#46 and pkg#12: skew becomes visible and blocked)
Bug fixes only: no repo is renamed and no code is removed.

1. **Chain rebuilds only on an upstream change or a manual run** (maintainer decision). A merge into
   nextbsd-kernel does **not** rebuild the downstream repos. The chain (freebsd-src → toolchain →
   kernel and base → kexts, NVIDIA, contrib, userland) runs only when freebsd-src's daily sync sees
   `releng/15.1` move, as today, or when the maintainer starts it by hand. A `force` input on
   freebsd-src's `sync-fork.yml` dispatches `upstream-updated` regardless. Also limit nextbsd-kernel's
   `push` trigger to main and add `concurrency`, so PRs no longer build twice. After a kernel merge,
   the kexts are deliberately stale until the chain runs; step 3's build-ID check makes packaging and
   images refuse that mismatch instead of shipping it. (The NVIDIA build is run by hand, N2.)
2. **Kernel:** extract the source preparation (patches, `src-overlay/`, config) into
   `ci/prepare-src.sh`. The kext repo runs it at the dispatched `sha`.
3. **Kernel and kext repo:** stamp a `KERNEL-BUILD-ID` into the kernel and every kext tarball.
   nextbsd-pkg (#12) and the image lanes (nextbsd `build.sh`, the userland and kernel PR lanes)
   refuse a mismatch instead of fetching best-effort. The check carries over unchanged to the
   renamed graphics repo and the new FreeBSD kexts repo.

   > **Superseded (2026-11-01): see [nextbsd-kernel#376](https://github.com/nextbsd/nextbsd-kernel/issues/376).**
   > `KERNEL-BUILD-ID` now holds the kernel ABI version, `27.0`, not an exact build stamp, so the
   > mismatch check compares ABI versions. Kexts carry `NBSDKernelABIVersion` = `27.0` in `Info.plist`
   > (and still the legacy `NBSDKernelBuildID`), and `kextload`/`kextd` check it against the running
   > kernel's `kern.osrelease` (27.0.0). The ABI version is bumped by hand (27.1.0, ...) when a kernel
   > change needs kexts rebuilt; after any other kernel merge the existing kexts stay valid.
4. **Delete the stale `graphics-kexts.tar.gz` release asset** (dated Aug 18) and stop the three places
   that still download it. It is an old copy of the graphics kexts that sorts last and overwrites the
   current ones in two boot lanes. Only the stale release file goes; the graphics code and its current
   release assets stay.

### P1 — repo split by license (rename, then a new repo)
The order matters. GitHub redirects a renamed repo's old name only until a new repo takes that name,
and all 19 consumers swallow errors.

5. **Rename** `nextbsd-kernel-extensions` to `nextbsd-kernel-extensions-graphics`. Code, issues and
   releases stay as they are, and the old name keeps redirecting for now.
6. **Rename the package** in nextbsd-pkg to `NextBSD-kernel-extensions-graphics`, a dependency of
   `NextBSD-everything`.
7. **Point every trigger and consumer at the new name:** the kernel's `kernel-updated` dispatch,
   nextbsd-pkg, nextbsd `build.sh`, the userland and kernel PR lanes, and the docs and wikis. Make
   those fetches **fail loudly** instead of `|| true`.
8. **Gate:** an org-wide code search shows no working reference to `nextbsd-kernel-extensions` left.
9. **Create the new `nextbsd-kernel-extensions` repo,** with the workflow that builds the FreeBSD kexts
   from `freebsd-src`. The `modules` job and IntelWiFi move into it, built clean from the start:
   - it publishes only kexts, with no `.o`, `.debug` or `nextbsd-modules-*` uploads;
   - it skips modules compiled into the kernel and modules marked to drop (`MODULES_OVERRIDE`).
   Once it publishes, the graphics repo deletes its own `modules` job and the IntelWiFi and
   IntelEthernet steps. Those have moved or are retired (P3); none of the graphics code changes.
10. **Create the new `NextBSD-kernel-extensions` package** for the FreeBSD kexts, also a dependency
    of `NextBSD-everything`.

Side effects to accept:
- Links in existing issue and PR text (about 124 issues and PRs), such as
  `nextbsd-kernel-extensions#84`, will open the new repo's issue of that number. A note in the
  graphics repo's README and on the most-linked issues covers most of it.
- The package name `NextBSD-kernel-extensions` changes meaning from graphics to FreeBSD kexts. An
  upgrade from an older install must move the graphics files to the renamed package in the same
  transaction, which the `NextBSD-everything` dependency ensures. Worth one manual upgrade test
  when the maintainer runs pkg.

### P2 — kernel SDK (the first step toward separate repos)
11. The kernel publishes a **kernel SDK** artifact with each build:
   - the kernel headers;
   - the generated configuration headers (`opt_*.h`) and the config;
   - the exported-symbol list;
   - the build ID.
12. nextbsd-kernel-extensions (and the graphics repo) build **only** against the SDK, never against
   the kernel's source or object tree. Module source still comes from `freebsd-src` for now. This is
   the NextBSD analogue of building kexts against Kernel.framework, and the boundary the later
   source split relies on.

### P3 — kernel-side cleanups
13. [kernel#236](https://github.com/nextbsd/nextbsd-kernel/issues/236): `kldload` of a module that is
    already compiled in returns `EEXIST`.
14. **em** back into `config/NEXTBSD`; retire `IntelEthernet.kext` and its personality
    generator in the same change.
15. Compile net80211 and its plug-ins into both arches (`device wlan` on arm64 and RPI5).
16. Apply D6 to #228, #230 and #231.

### P4 — data-driven conversion
17. **One directory per kext** in the new nextbsd-kernel-extensions, e.g. `IntelWiFi/`, like Apple's
    one project per kext. Each holds a small description file (a plist or similar) with:
    - the module name or names it wraps, per arch;
    - bundle ID and kext name;
    - match source (`pnp`, PCI class, ACPI `_HID`, or none);
    - which load paths must find it (IOKit, `mount -t`, netgraph, kernel by name);
    - firmware, category, aliases;
    - the **source path**.

    Today the source path points into `freebsd-src`. In E22 the module's source moves into the same
    directory, so the build must not assume where it is. The directories are seeded from audit 1's
    data file and the maintainer's catalog (audit 1 §6 lists the fields). A combined table can be
    generated from them as a report, but the directories are what gets edited.
18. **One generic build loop replaces the per-kext steps.** For each kext directory it:
    - generates `OSBundleLibraries` from `MODULE_DEPEND`;
    - generates `IOKitPersonalities` from `MODULE_PNP_INFO`, using `kldxref`'s parsing;
    - records the module names it provides (for kextd's name index);
    - sets `OSBundleRequired` only when it is true;
    - stages firmware into `Resources/`.

    Start with IntelWiFi to prove parity.
19. A generated codeless **`System.kext`** describes what is compiled into the kernel, versioned per
    kernel build. It lets kexts declare dependencies on built-in code and turns the skew panic into
    a clean refusal.
20. Static checks on every kext: undefined symbols (`check-kext-symbols.py`) and every
    `MODULE_DEPEND` satisfied. Boot coverage: one boot with everything installed, plus autoload
    checks for the devices qemu presents.
21. Add kext directories until the full set is covered, one category at a time.

### P5 — kextd and the matcher
22. kextd serves the KextManager MIG interface under `org.nextbsd.KernelExtensionServer` (Apple's is `com.apple.KernelExtensionServer`; the vendored client is changed to match), with
    `KextManager.c` built into libIOKit. This unblocks #436 and #92.
23. kextd rescans `/System/Library/Extensions` on each request (or watches it), fixing
    [kernel-extensions#50](https://github.com/nextbsd/nextbsd-kernel-extensions-graphics/issues/50).
24. kextd keeps a module-name → bundle index, built from each kext's Info.plist.
25. The IOKit matcher gains PCI-class, ACPI `_HID` and USB personalities. Without them, nvme, xhci,
    sdhci, snd_hda and USB drivers can't leave the kernel.

### P6 — kernel-requested loads ([kernel#52](https://github.com/nextbsd/nextbsd-kernel/issues/52))
26. **Dropped (D9, revised).** The kernel doesn't load modules by name. What's left: for each lazy
    by-name call site, make sure the module is compiled in or loaded from userland before it's
    needed, and document the path as unreachable.

### P7 — on-demand consumers
27. The shared filesystem kext loader, [userland#436](https://github.com/nextbsd/nextbsd-userland/issues/436).
28. `autofs.kext`, [nextbsd-kernel-extensions#7](https://github.com/nextbsd/nextbsd-kernel-extensions/issues/7), for the
    automounter work in [nextbsd#537](https://github.com/nextbsd/nextbsd/issues/537).

## Constraints from the source split (E22)

The source split is its own epic, outlined in [E22 direction](E22-Source-Split-Direction).
E21 must not scaffold anything E22 would have to undo:

1. **The extension repos build only against the kernel SDK** (P2), never against the kernel's source
   or object tree. In E22 the kernel repo stops containing the module source.
2. **One directory per kext, with the source path as data** (P4). In E22 a module's source moves into
   its directory; nothing else about the kext changes.
3. **No new hard-coded `freebsd-src` paths in workflows.** The new nextbsd-kernel-extensions workflow
   reads source locations from the kext directories. The `freebsd-src` checkout it uses for now comes
   from one place: today the toolchain image. In E22 `nextbsd/freebsd-src` goes away and module source
   is imported from upstream FreeBSD into the kext directories.
4. **The toolchain is referenced by image tag only.** Today the image installs an unpinned `clang-19`
   from apt.llvm.org. In E22 it becomes nextbsd-toolchain, building `llvm-project` at a pinned tag, so
   nothing in E21 should depend on where the compiler comes from.
5. **Compiled in vs kext is also source ownership.** In E22 each repo owns a non-overlapping list of
   upstream paths. Moving a module between the kernel and a kext (P3, D5, D6) then moves its paths
   between repos, so E21's keep-in-kernel decisions should be made per module and recorded in the kext
   directory or the kernel's list, not left implicit in the kernel config.
6. **The renamed graphics repo** (P1) is the future home of the graphics source. The existing
   `drm-kmod` fork either moves in or becomes its import source (decided in E22).

## Risks

1. **Module-name resolution is the critical gap.** With no kernel-requested loads (D9), every module
   turned into a kext is unreachable by name from the kernel and from FreeBSD-derived tools. Don't
   remove a module from the kernel before something in userland loads it (IOKit matching,
   KextManager).
2. ~~Deadlock in the kernel hook.~~ No longer applies: there is no kernel hook (D9).
3. **Generated personalities for hundreds of drivers can autoload drivers no one has tested.**
   Keep boot-critical drivers compiled in, and rely on the everything-installed boot.
4. **USB and ACPI drivers won't autoload until P5 item 25.** Moving them out of the kernel before
   then looks like a regression.
5. **Reusing the `nextbsd-kernel-extensions` name** (P1). If the gate in step 8 misses a working
   reference, it silently fetches from or dispatches to the wrong repo.
6. **Graphics and NVIDIA stay cross-repo handoffs.** The build-ID gate makes skew visible and blocks
   packaging, but doesn't prevent the lag.
7. **Per-arch divergence:** about 100 modules differ between amd64 and arm64.
8. **The kernel SDK (P2) is new interface surface.** If it leaves out a generated header, module
   builds fail. Start by publishing exactly what the module job uses today.

## Not doing

- An in-kernel Mach-O `OSKext` with real kernel collections. That is the XNU rewrite path; out of
  scope per #179 and #193.
- Restoring `/boot/kernel/*.ko` "just in case". It would recreate two parallel module sets with skew.
- Splitting the in-tree modules across several repos, or building per-category subsets in separate
  jobs. They come from one source tree and build in one pass.
- Moving any source out of `freebsd-src` in this epic; that is [E22](E22-Source-Split-Direction).
