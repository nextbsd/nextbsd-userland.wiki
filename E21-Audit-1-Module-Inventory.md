# NextBSD .ko → .kext audit: module inventory and classification

> Audit for the [E21 FreeBSD module → kext conversion plan](E21-FreeBSD-Module-Kext-Conversion-Plan), 2026-10-24. Read-only research; nothing was changed or triggered.

Angle 01 of the kld→kext plan. Date: 2026-10-23. Read-only audit. Nothing was changed on GitHub.

Companion data file, one row per built `.ko`: [E21-Kext-Module-Inventory.tsv](https://raw.githubusercontent.com/wiki/nextbsd/nextbsd-userland/E21-Kext-Module-Inventory.tsv). Its columns are `ko, sys_modules_dir, arch, amd64, arm64, category, pnp_info, driver_module, vfs_set, firmware_get`.

## 0. Sources and method (what is verified and what is heuristic)

| Input | What it is | How it was obtained |
|---|---|---|
| NextBSD module build | The list of `.ko` files actually linked by the `modules` job of nextbsd-kernel-extensions, run 39594045839 (2026-10-21, main, green). Jobs 119201839592 (amd64) and 119201840137 (arm64). | `gh run view --job … --log`, then every `ld.lld … -o <name>.ko.full`. **Verified.** |
| NextBSD kernel build | Every object compiled into the NEXTBSD kernel. nextbsd-kernel run 40003589456 (2026-10-23, main, green). Jobs 120585720147 (amd64) and 120585719614 (arm64). | Every `--- <obj>.o ---` in the build log: 2250 objects on amd64, 2031 on arm64. **Verified.** |
| FreeBSD source | `releng/15.1` at `95719d8a` (the kernel workflow sets `FREEBSD_BRANCH: releng/15.1`, build.yml:15). The brief said 15.0; the build uses **15.1**. | Sparse clone of `sys/`, `sbin/`, `usr.sbin/`. |
| Config | `config/NEXTBSD` (284 lines) plus the options the workflow appends: `COMPAT_MACH` and `COMPAT_LINUX/LINPROCFS/LINSYSFS` (build.yml:117-128, 291-317). | Repo clone. |
| Maintainer catalog | `nextbsd-kld-to-kext-catalog.html?v=20260607` (474 rows) and `nextbsd-kld-to-kext-naming-plan.html` (§6a has 343 kext candidates, §6b has 131 built-in). | Fetched and parsed. |

**Release listing:** `gh release view continuous -R nextbsd/nextbsd-kernel-extensions` shows `nextbsd-modules-amd64.tar.gz` (787 MB) and `nextbsd-modules-arm64.tar.gz` (655 MB). The release has no file listing. I did not download them. The job logs gave the same list.

**"Built-in" is a heuristic.** For each module I took the `.c` files in its `sys/modules/<dir>/Makefile` and checked whether their objects appear in the kernel build. A module counts as BUILTIN when its first source is present and at least half of its sources are present. Shared helpers (`*_if.c`, `sha1.c`, `bpf_filter.c` and similar) are ignored. I spot-checked about 70 modules by hand. Known misses are corrected in the text below. Feature flags come from regex scans of each module's own sources:

- `pnp_info`: any `*_PNP_INFO`, `*_PNPINFO` or LinuxKPI `MODULE_DEVICE_TABLE`
- `driver_module`: `*DRIVER_MODULE*`
- `vfs_set`: `VFS_SET`
- `firmware_get`: `firmware_get*` or `request_firmware*`

## 1. Inventory: what the NEXTBSD config builds

| | amd64 | arm64 | union |
|---|---|---|---|
| `.ko` files linked by the modules job | **856** | **721** | **898** |
| …already compiled into the NEXTBSD kernel (redundant as modules) | **243** | **157** | 254 on at least one arch |
| …real module-only candidates | **613** | **564** | **644** |
| Built on both arches / amd64-only / arm64-only | — | — | 679 / 177 / 42 |

Notes:

- The modules job runs a plain `buildkernel NO_KERNEL=yes KERNCONF=NEXTBSD`. It sets no `MODULES_OVERRIDE` and no `WITHOUT_MODULES`. It builds the whole GENERIC module set and only removes modules for options that `config/NEXTBSD` itself names. That is why already-built-in `.ko` files such as `ufs.ko` and `tmpfs.ko` are still produced. About 28% of amd64 module build time goes to modules whose code is already in the kernel.
- The modules job copies `config/NEXTBSD` but **does not lay in `src-overlay/`**. Its kernel therefore never sees `COMPAT_MACH` or the static Linuxulator (build.yml comment at NEXTBSD:106-115). This does not change which modules get built.
- Ten modules that the plan lists as built-in are not produced at all by the 15.1 build. `if_aq`, `if_rge` and `netmap` are not wired into `sys/modules/Makefile`. `geom` and `hyperv` are umbrella directories whose `.ko` names differ.

### 1a. Verified arch gaps in the current NEXTBSD config

- **arm64 has no net80211 at all.** The arm64 kernel contains zero `ieee80211_*` objects, against 37 on amd64, because arm64 GENERIC/std.* has no `device wlan`. `sys/conf/files:4297` reads `net80211/ieee80211_xauth.c optional wlan wlan_xauth`, so NEXTBSD's `device wlan_xauth` (for #51) is **silently a no-op on arm64 and on NEXTBSD-RPI5**. `wlan`, `wlan_xauth`, `wlan_ccmp`, `wlan_tkip`, `wlan_wep`, `wlan_gcmp` and `wlan_amrr` are all modules on arm64. Any Wi-Fi kext on arm64 (for example iwlwifi or rtw88 on a PCIe board) needs net80211 from somewhere.
- All other NEXTBSD additions are present on both arches: hms, hmt, hpen, hconf, hidmap, ig4, iichid, ietp, snd_uaudio, snd_hda, GEOM_UZIP, TARFS, UNIONFS, NULLFS, FUSEFS, FDESCFS, P1003_1B_MQUEUE, pty, iic, and the Linuxulator. I checked by object presence.
- About 100 drivers are built in on amd64 but are modules on arm64: ata*, mps/mpr/mpt, most legacy NICs, if_ice, if_igc, isp, mfi, mrsas, snd_ich and others. That is expected because arm64 GENERIC is smaller. If a single per-module mapping is used, it has to be **per-arch** (see §6).

## 2. Classification (644 module-only `.ko`, union of both arches)

Counts are for modules **not** already compiled in on either arch. The full rows are in the TSV.

| Category | Count | Disposition |
|---|---|---|
| Hardware drivers (`DRIVER_MODULE`) | **264** | IOKit-matched kexts. 130 have PNP info and 134 do not (see 2b). |
| Firmware image modules (`FIRMWS`) | **57** | Fold into the owning driver kext's `Resources/` (D4; patch 0004 already searches kext bundles). |
| Netgraph nodes | **53** | Kernel-requested (`ng_socket` autoload). Bluetooth subset: see #231. |
| Network pseudo-interfaces / protocols / packet filters | **53** | On-demand kexts, requested by userland (`ifconfig`, `setkey` and so on; pf needs an explicit load). Some dropped (2e). |
| Hardware-support libraries (no device of their own) | **27** | `OSBundleLibraries` dependencies of their drivers, for example the ath_hal_* chip HALs, bhnd/bcma/siba, ucom, rtwn, sdio, smbus, snd_driver. |
| GEOM classes | **21** | Kexts loaded by `geom(8)` (`geom_<class>`). |
| Tracing / debug (dtrace*, hwpmc, ksyms, filemon, kinst…) | **21** | Developer kexts, low priority. |
| syscons-only (screen savers, splash_*, vesa) | **18** | **Drop.** NextBSD uses vt(4). |
| Test / stub / example | **14** | **Drop** (2e). |
| Kernel misc pseudo-devices (cuse, vkbd, sem, snp, speaker, cpuctl, aout…) | **13** | Case by case (2e). |
| MAC policies | **13** | Optional security kexts. |
| Filesystems and fs helpers | **12** | Loaded on demand through #436 (2c). |
| TCP congestion control / alternative stacks | **12** | Kexts, requested through `sysctl`/`setsockopt`. |
| RDMA / TOE / iSER | **10** | Kexts, low priority. |
| Storage / network target (ctl, iscsi, nvmf, kgssapi) | **8** | Kexts. |
| ABI shims (linux, imgact_binmisc, *_linux ioctl shims) | **6** | Kexts. `linux.ko` is the amd64 32-bit Linux ABI. |
| Software crypto (cryptodev, blake2, ossl, rc4) | **4** | Kexts. ossl/blake2 are nexus pseudo-drivers. |
| net80211 plugins (wlan_acl, wlan_rssadapt) | **2** amd64 (**8** arm64) | Must ship *with* wlan (§3). |
| Virtualization (vmm, nmdm) | **2** | Kexts. |

There are 254 already-built-in `.ko` files: 176 drivers, 63 kernel KPI/misc, 12 filesystems, 9 GEOM, 9 Linux ABI/LinuxKPI, 7 network, 6 net80211, and others. They need no kext unless the kernel is slimmed later.

### 2a. Keep in kernel (boot, root mount, live CD, or needed before userland exists)

Everything here is already compiled in today, so the set is verified as present. Only its boundary is a recommendation.

| Group | Members | Why |
|---|---|---|
| Root/boot filesystems | `ufs` (FFS), `tmpfs`, `cd9660`, `unionfs`, `tarfs`, `nullfs`, `devfs` (standard), `msdosfs` | Root is `ufs:/dev/ufs/ROOTFS` (ROOTDEVNAME). The live ISO stacks tmpfs+unionfs over a uzip/tarfs lower. `vfs_mount.c:1655-1657` explicitly refuses to kldload for `MNT_ROOTFS`, so a root fs **cannot** be a kext. msdosfs: the Pi boots from an mbr-fat partition, and the EFI ESP is updated from a running system. It is cheap, so I recommend keeping it. |
| Live/root block layer | `geom_uzip` (+ zlib, xz, ZSTDIO), `geom_md` (MD_ROOT), `geom_label` (`/dev/ufs/ROOTFS` label), `geom_part_gpt`/`mbr`/`bsd`/`ebr` | Needed to find and open the root provider. |
| Root storage controllers | `cam` (+da/cd/scbus), `ahci`, `nvme`/`nvd`, `virtio` + `virtio_pci`/`mmio`, `virtio_blk`, `virtio_scsi`, `xhci`/`ehci`/`usb`/`umass` (USB live stick), `mmc`/`mmcsd`/`sdhci*` (Pi SD root) | Must attach before mountroot, which runs before kextd. Several of these (nvme, xhci, sdhci_pci) match by **PCI class**, not by an ID table, so they have no PNP info to drive a kext match anyway. |
| Console and single-user input | `vt` + `efifb`/`vga`, `virtio_gpu` (#170, the only arm64 VM console), `uart`, `kbdmux`, `hid`/`hidbus`/`usbhid`, `hkbd`/`ukbd`, `evdev` | Verbose boot and single-user mode run before kextd. |
| Kernel subsystems and KPIs | `acpi`, `pci`, `cpufreq`, `random_fortuna`/`rdrand_rng`/`rdseed_rng`/`armv8_rng`, `crypto` + `aesni`/`armv8crypto`, `firmware` (subr_firmware), `netlink` (ifconfig and route talk netlink), `if_tuntap`, `if_vlan`, `if_gif`, `krpc`/`xdr`, `mqueuefs`, `pty`, `iflib`/`miibus`, `linuxkpi` (+ `_hdmi`, `_video`, `_wlan`, `lindebugfs`), `COMPAT_MACH` + IOKit catalogue/registry (NextBSD) | KPI providers that the kexts link against, so they must exist before any kext loads. They also cover anything launchd needs at PID 1. |
| Boot NIC (maintainer's direction) | `if_em` (put it back), `if_vtnet` | NFS/DHCP-early and VM networking. |
| Linux ABI | `linux64`, `linux_common`, `linprocfs`, `linsysfs`, `fdescfs` | Currently static by necessity (no static path upstream). They could become a compat kext family later. It is not boot-critical, so I list it as **keep for now** and not as a permanent keep. |

**Candidates to move *out* of the kernel** once kext loading of leaf drivers is proven:

- `wlan_xauth` (amd64)
- the HID leaves `hms`/`hmt`/`hpen`/`hconf`/`ietp`. They have HID/ACPI PNP info. Keep `hms` if the loginwindow pointer must work before kextd.
- `ig4` and `iichid` (they have PNP info)
- `snd_uaudio` (USB PNP)
- `snd_hda` (**no PNP info**: it matches by PCI class 0x0403. It needs a class personality, otherwise it stays built in.)
- the 40 GENERIC NICs/HBAs no one uses
- `fusefs` (through the #436 fs loader)

### 2b. Hardware drivers → IOKitPersonalities

There are 264 driver modules: 168 on both arches, 74 amd64-only and 15 arm64-only (aw_*, bcm283x_pwm, felix, flexspi, geni_iic, gpiokeys, rtcs, and others).

- **130 have PNP data** and can be matched mechanically. Of those: 64 drivers use `USB_PNP_HOST_INFO`, 68 use `MODULE_PNP_INFO`, plus IFLIB/HID/ACPI/SIMPLEBUS/IICBUS_FDT variants. The current personality generators (`gen-em-personalities.sh` and `gen-iwlwifi-personalities.sh`) parse driver source per driver. A single generic generator should read the compiled `MODULE_PNP_INFO` metadata out of each `.ko` (the same data `kldxref` writes into `linker.hints`) instead of the source, which removes per-driver scripts. This is a recommendation, not verified against the matcher.
- **134 have no PNP info** and **cannot auto-match** from metadata. Subgroups:
  - *Class- or identify-matched:* coretemp, acpi_video, ichwd, itwd, wbwd, viawd, amdsbwd, superio, ncthwm, nctgpio, p2sb, smb/iicsmb, tpm, ipmi, jedec_dimm, ow/ow_temp, pps, proto, vpd. These need class or "always probe" personalities, or a userland policy load.
  - *Vendor ACPI laptop extras:* acpi_asus, acpi_asus_wmi, acpi_fujitsu, acpi_hp, acpi_ibm, acpi_panasonic, acpi_sony, acpi_toshiba, acpi_sbl_wmi, chromebook_platform, aibs. They match `_HID` strings in code without `ACPI_PNP_INFO`. They need hand-written personalities or an upstream `ACPI_PNP_INFO` patch.
  - *Legacy PCI sound:* snd_als4000, atiixp, cs4281, emu10k1, envy24/ht, fm801, hdsp/hdspe, maestro3, neomagic, solo, t4dwave, via82c686, vibes. They have ID switches and no table. snd_dummy is a test.
  - *Server NICs and HBAs with ID switches:* if_cxgbe/cxgbev, if_mxge, if_qlnx*/qlxg*, sfxge, if_sume, if_vte, if_lio, mlx4en, pmspcv, hifn, safe, ccr, padlock, qat/qat_hw/qat_c2xxx.
  - *Bus or pseudo:* bhnd*, firewire/sbp/if_fwe/if_fwip, plip/lpbb/pcf/if_ic, g_* USB gadget, cfumass, udbc, ubser, umb, usfs, udl, i2ctinyusb, hidraw, gpiospi, e6000sw, ds1672/ds3231/s35390a.
  - *Binary-blob RAID (amd64 only):* hpt27xx, hptmv, hptnr, hptrr.
- **Firmware:** 18 driver modules call `firmware_get`/`request_firmware`: if_bwi, if_bwn, if_cxgb, if_cxgbe, if_iwlwifi, if_iwm, if_iwx, if_lio, if_mtw, if_mxge, if_oce, if_otus, if_rsu, if_rtw88, if_rtw89, if_run, if_upgt, qat_c2xxx. The 57 `*fw` image modules belong in those kexts' `Resources/`. Patch `0004-NextBSD-search-firmware_path-for-raw-firmware-images.patch` already makes `firmware(9)` search `Contents/Resources/firmware` of loaded kexts. iwlwifi, rtw88 and rtw89 firmware is **not** in base (sys/contrib/dev blobs are not built as modules). It comes from ports or linux-firmware, as IntelWiFi.kext already does. In 15.1 `iwmfw` no longer exists in `sys/modules`.
- **LinuxKPI drivers** (if_iwlwifi, if_rtw88, if_rtw89, mlx4) have no `DRIVER_MODULE`. Their PNP data comes from `MODULE_DEVICE_TABLE` through LinuxKPI. A generic generator must handle both forms.
- **`ng_ubt`** (Bluetooth USB) is a hardware driver with USB PNP that happens to live under netgraph/. It should be an IOKit-matched kext even if the rest of the BT stack is compiled in (#231). The same applies to `ubtbcmfw`.

### 2c. Filesystems → shared userland loader (#436)

Twelve module-only filesystem `.ko` files exist:

- `zfs` (+ `opensolaris`, which is classed as tracing because it is a dtrace/zfs support library)
- `ext2fs`
- `udf`
- `smbfs` (+ `libmchain`)
- `autofs`
- `p9fs` and `virtio_p9fs`
- `libiconv` and the iconv plugins `cd9660_iconv`, `msdosfs_iconv`, `udf_iconv`

`libiconv` is a KPI library, so it should be an `OSBundleLibraries` dependency and not a filesystem bundle.

The following filesystems are already compiled in, and the #436 loader could reclaim them later: `fusefs`, `fdescfs`, `procfs`/`pseudofs`, `linprocfs`/`linsysfs`, `mqueuefs`, `nfscl`/`nfsd`/`nfscommon`/`nfslockd`.

Requesters that must be able to find these kexts by FreeBSD module name:

- the kernel: `vfs_byname_kld` (§3)
- `mount_msdosfs.c:298` and `mount_cd9660.c:250` (`msdosfs_iconv`/`cd9660_iconv`)
- `mount_udf.c:141`
- `mount_nfs.c:451`
- `automountd.c:496`
- `libzfs_compat.c:236` (`kldload("zfs")`)
- `mdmfs.c:313`

### 2d. Kernel-requested modules (in-kernel autoload call sites, releng/15.1)

All of these funnel into `kern_kldload()` (kern/kern_linker.c:1201) or `linker_load_module()` (:2248). Those resolve a **bare module name** through `kern.module_path` (`linker_search_module`). On NextBSD that path holds no `.ko` (#52), and none of these sites go through the IOKit→kextd upcall (`iokit_kextd_send`, src-overlay/sys/compat/mach/iokit_kextd.c:49), which today is only reached by device matching.

| Call site | Trigger | What it loads | Notes |
|---|---|---|---|
| `kern/vfs_mount.c:1094` (`kernel_mount`/`nmount` path) and `:1659` (`vfs_domount`, non-root only) → `kern/vfs_init.c:155` `vfs_byname_kld()` | `mount -t X` / `nmount(2)` for an fstype that is not registered | `X.ko` (`kern_kldload(td, fstype)`): udf, ext2fs, smbfs, autofs, p9fs, zfs… | Root mounts are explicitly excluded (`vfs_mount.c:1655`). This is the in-kernel side that #436 must also cover; an app calling `nmount` bypasses a userland-only loader. |
| `contrib/openzfs/module/os/freebsd/spl/spl_vfs.c:141` | ZFS mounting a sub-fs or snapshot | `vfs_byname_kld(fstype)` | Only reachable once zfs is loaded. |
| `netgraph/ng_socket.c:293` | `NGM_MKPEER` with an unknown node type | `ng_<type>` | Feeds Bluetooth (`ng_hci`, `ng_l2cap`, `ng_btsocket` via hccontrol/rc.d/bluetooth), PPPoE (`ng_pppoe`, `ng_ether`), mpd and so on. This is #231's problem. |
| `kern/subr_firmware.c:354` (`loadimage` → `linker_reference_module(imagename)`) | `firmware_get()` by any driver | The firmware module named `imagename`, for example `iwn6000fw` or `rtwn-rtl8192cfwU` | On failure it falls back to `try_binary_file()`. Patch 0004 makes that search `firmware_path` and loaded kexts' `Resources/firmware`, so this path **already works** for kext-bundled firmware. |
| `compat/linuxkpi/common/include/linux/kmod.h:39-46` (`request_module[_nowait]` → `kern_kldload`) | LinuxKPI drivers | `dev/mlx4/mlx4_core/mlx4_main.c:1033,1035` → `mlx4en`, `mlx4ib`. `contrib/dev/broadcom/brcm80211/brcmfmac/fwvid.c:87` → `brcmfmac-<vendor>`. `contrib/dev/iwlwifi/iwl-drv.c:1912` (`request_module_nowait(op->name)`, skipped on FreeBSD per the :1917-1919 comment) | Applies to drm-kmod kexts too. drm-kmod is out of tree and not audited here. |
| `kern/kern_linker.c:2377` `linker_load_dependencies()` (called from link_elf.c:1239 and link_elf_obj.c:1246) | Any kld load with `MODULE_DEPEND` | Every unresolved dependency, by module name | This is the drm `iic`/`lindebugfs` failure class. Kext `OSBundleLibraries` must load dependencies **first**, otherwise the linker tries `module_path` and fails. |
| `kern/kern_linker.c:553-567` `linker_reference_module()` | Callers: firmware(9) only (see above) | — | — |
| `net80211/ieee80211_proto.c:476` (auth), `:523` (acl), `ieee80211_crypto.c:370` (ciphers), `ieee80211_ratectl.c:125` (rate control), `ieee80211_scan.c:191` (scanners) → `ieee80211_freebsd.c:1081` `ieee80211_load_module()` | First use of an authenticator, cipher, ratectl or scan mode | Names: `wlan_xauth`, `wlan_internal`, `wlan_acl`, `wlan_wep`/`tkip`/`ccmp`/`gcmp`/`ckip`/`aes_ocb`/`bip_cmac`/`bip_gmac`/`none`, `wlan_amrr`/`rssadapt`/`onoe`/`sample`, `wlan_scan_sta`/`ap`/`wds`/`monitor` | **Verified: in 15.1 this is a stub.** `ieee80211_freebsd.c:1085` is inside `#ifdef notyet`, and the live branch only does `printf("%s: load the %s module by hand for now.\n")`. No NextBSD patch touches it. net80211 has never autoloaded. The plugins must already be present: compiled in, or loaded together with `wlan`. The NEXTBSD config comment ("→ kldload → no such module") and #52's table describe the mechanism inaccurately. Their conclusion still holds. |

There are no in-kernel autoloads for crypto, ipfw, pf, geom, MAC or cc in 15.1. I grepped for `kern_kldload`, `linker_load_module`, `linker_reference_module`, `vfs_byname_kld`, `request_module`, `ieee80211_load_module` and `linker_load_dependencies` across `sys/`. Those subsystems are loaded from **userland** (verified call sites in releng/15.1):

- `ifconfig.c:2069` `kldload(ifkind)`: `if_<name>` on `ifconfig X create` or an unknown interface
- `geom.c:200` `geom_<class>`
- `setkey.c:112` (`ipsec`)
- `ctladm.c:4486` (`cfiscsi`)
- `binmiscctl.c:413` (`imgact_binmisc`)
- `powerd.c:469` (`nlsysevent`)
- `route_netlink.c:104` and `ndp_netlink.c:54` (`netlink`, already built in)
- `virtual_oss main.c:2554` (`cuse.ko`, see #236)
- `watch.c:325` (`snp`)
- `mdconfig.c:370` (`geom_md`)
- `nfsd`/`nfsuserd`/`nfscbd`/`rpc.lockd`/`mountd`/`nfsiod`/`rpc.tlsservd`
- `jail`/`jls`
- `hastd`
- `ggate` (`geom_gate`)
- `ccdconfig`
- `ppp`
- `pfctl` and `ping` were checked: they only call `feature_present()` and never kldload. So `pf` has **no** userland or kernel autoload in 15.1 (rc.d loads it), and its kext needs an explicit load (launchd job or pf plist).
- `devd` + `devmatch` (generic PNP autoload; replaced on NextBSD by the IOKit matcher)

These all name FreeBSD **module names**, so the kext system needs a module-name → bundle index (see §6).

### 2e. Drop or do not convert (pseudo/misc nobody on NextBSD loads, or that conflicts with the design)

- **Test, stub and example (13):** amd_ecc_inject, dtrace_test, dummymbuf, if_edsc, kern_testfrwk, krping, ktest, ktest_example, ktest_netlink_message_writer, mac_none, mac_stub, mac_test, wtap. Also the dtrace `prototype` provider template. My classifier put `tcpmd5` into this bucket by mistake. It is real TCP-MD5 support (IPSEC_SUPPORT); keep it as a net kext.
- **syscons-only (17):** beastie/blank/daemon/dragon/fade/fire/green/logo/plasma/rain/snake/star/warp_saver, splash_bmp, splash_pcx, splash_txt, vesa. NextBSD runs vt(4) and a silent boot. Keep `videomode`, which is an EDID/HDMI helper.
- **Dead or obsolete:** `aout` (a.out exec), `random_OTHER` (alternative CSPRNG, for testing), `sgx`/`sgx_linux` (Intel SGX was removed from client CPUs), `nvram` (i386 CMOS), `dcons`/`dcons_crom` (FireWire debug console), `snp` (tty snoop), `speaker`, the parallel port set (`plip`, `lpbb`, `pcf`, `if_ic`), and FireWire (`firewire`, `sbp`, `sbp_targ`, `if_fwe`, `if_fwip`). These last ones are optional, but there is no NextBSD hardware for them.
- **Binary-blob RAID (amd64):** hpt27xx, hptmv, hptnr, hptrr. They ship precompiled `.o` blobs with no PNP data and no arm64 build. Drop them.
- **Conflicts with Darwin-pattern choices** (recommendation only, per "follow Darwin patterns"):
  - `ipl` (IPFilter) is a third firewall. Darwin ships pf + dummynet, so keep `pf`/`pflog`/`pfsync`/`dummynet` and drop IPFilter.
  - `ipfw*` should be optional at most.
  - USB device-side gadgets (`g_audio`, `g_keyboard`, `g_modem`, `g_mouse`, `cfumass`, `usb_template`) are only useful on boards running as a USB device.

## 3. Cross-reference: open "compile it in" tickets

| Ticket | Asks to compile in | Recommendation |
|---|---|---|
| **#228**: UDF, LIBICONV, MSDOSFS_ICONV, CD9660_ICONV, UDF_ICONV | Optical/FAT non-ASCII mounting | **Kexts, not built in** (non-boot filesystems → #436). UDF is not used by the live ISO, which is cd9660. Proposed bundles: `udf` (fs kext), `libiconv` (library kext, `OSBundleLibraries` of the three `*_iconv` plugins), and `cd9660_iconv`/`msdosfs_iconv`/`udf_iconv` as plugins or dependents. `mount_msdosfs` does `modfind`/`kldload("msdosfs_iconv")` (`mount_msdosfs.c:298`), so the userland loader must hook these names. Compiling them in is an acceptable *stopgap* until #436 lands; it adds little size. |
| **#230**: ZFS | `options ZFS` (222 sources) | **Depends on root-on-ZFS.** If the installer offers ZFS root (the ticket says it does), ZFS is a root filesystem and must be built in or loader-preloaded: `vfs_mount.c:1655` never kldloads for `MNT_ROOTFS`. Otherwise make it a filesystem kext through #436, with `opensolaris`/`spl` as a library dependency. Kernel size and ICP crypto are open questions. |
| **#231**: netgraph, Bluetooth, vkbd, cuse | NETGRAPH core, NETGRAPH_SOCKET, the BT stack | **Split it.** Build in: `netgraph`, `ng_socket` (it registers PF_NETGRAPH and hosts the MKPEER autoload), `ng_bluetooth`, `ng_hci`, `ng_l2cap`, `ng_btsocket` (the protocol domain should exist before bluetoothd). Make `ng_ubt` + `ubtbcmfw` an **IOKit-matched kext** (USB PNP). The remaining ~45 `ng_*` should be kexts reached through ng_socket's `kern_kldload("ng_<type>")`, and that only works if the §6 module-name lookup exists. `vkbd` (bthidd) and `cuse` (webcamd, virtual_oss) have no PNP and are requested by userland. Both are small, so building them in is reasonable. |
| **#236**: kldload of a static module returns ENOENT | `kern_linker.c` patch | **Needed under any plan.** Every built-in module above, including the keep-in-kernel set, can be kldloaded by name.ko from userland (`virtual_oss`, `webcamd`). The fix belongs in the linker, not in per-module config. |
| **#52**: every lazy kldload path is dead | Umbrella | **Keep it open as the umbrella**, but correct the facts. net80211 never autoloads (stub, §2d). The real in-kernel sites are vfs_byname_kld, ng_socket, firmware(9), LinuxKPI `request_module` and MODULE_DEPEND resolution. Proposed fix: a single hook in `linker_load_module()` that, on a `module_path` miss, asks kextd to load the bundle owning that module name. That is the Darwin analogue of `OSKextLoadKextWithIdentifier` / kext requests. It covers all of these sites at once without baking more into the kernel. |
| (#51 / NEXTBSD `device wlan_xauth`) | — | Ineffective on arm64 (§1a). Either add `device wlan` + plugins on arm64, or ship an `IO80211Family`-style kext that bundles `wlan` with **all** of its plugins (xauth, ciphers, ratectl, scan, acl). Because `ieee80211_load_module` is a stub, nothing pulls the plugins in on demand. |

## 4. Reconciliation with the maintainer's catalog (2026-06-04)

- **Unit mismatch.** The catalog has 474 rows, one per `sys/modules/` top-level directory. The build produces **856 amd64 / 721 arm64 `.ko` files**. About 500 of those `.ko` names have no row of their own: `usb/*` (≈100), `sound/driver/*`, `acpi/*`, `netgraph/*`, `i2c/*`, `hid/*`, the 9 `rtwnfw` blobs, the `iwnfw` blobs, `cc/*`, `dtrace/*`, `sysvipc/*` and so on. 19 rows are `(subdir)` umbrellas with no `.ko`. A per-module mapping should be keyed on the **`.ko` name** (the `KMOD`), not the directory.
- **Built-in split is now stale.** The plan's 131 came from matching `device`/`options` tokens against NEXTBSD in June. Measured against today's kernel objects:
  - **40 plan "kext candidates" are now built in:** fdescfs, fusefs, unionfs, tarfs, nullfs, linux64, linux_common, linprocfs, linsysfs, lindebugfs, linuxkpi, linuxkpi_hdmi, linuxkpi_video, linuxkpi_wlan, mqueuefs, pty, wlan_xauth, sdhci_pci, sdhci_acpi, netlink, if_tuntap, if_vlan, if_gif, cam, miibus, mem, io, krpc, xdr, nfscommon, nfssvc, acl_nfs4, acl_posix1e, random_fortuna, rdseed_rng, x86bios, zlib, backlight, exca, ath_main. Some of these (cam, miibus, xdr, zlib, mem, io) were already built in back in June. Token matching misses code pulled in by options or dependencies, so the split should come from build objects.
  - **Plan "built-in" entries that are wrong:** `if_em` (now `nodevice em`, so a kext); `ipsec` and `sctp` (GENERIC has only `IPSEC_SUPPORT`/`SCTP_SUPPORT` hooks, so the `.ko` files are real modules); `mdio` (module on amd64); `if_ath` (the ath core is built in but the `if_ath` glue `.ko` is not). `if_aq`, `if_rge` and `netmap` produce no module in 15.1, and `geom`/`hyperv` are umbrellas.
  - The plan's §6b still lists only amd64 tokens. arm64 differs for about 100 modules (§1a).
- **Naming inconsistency (D1).** All 25 `org.nextbsd.filesystems.*` IDs are lowercase or hyphenated (`cd9660-iconv`, `fusefs`). Every other group is CamelCase (`driver` 264, `kpi` 44, `net` 45, `security` 25, `compat` 15, `crypto` 10, `firmware` 13). `org.nextbsd.kext.*` mixes both (`dcons`, `dummymbuf`, `dconsCROM`, `epochTest`). Apple itself uses lowercase for filesystems (`com.apple.filesystems.msdosfs`), so the split may be intended, but it should be a written rule. There are no duplicate bundle IDs or kext names in the catalog.
- **Aliases and KMOD≠dir rows** that the mapping must carry:
  - `ipl` (dir `ipfilter`)
  - `pmspcv` (dir `pms`)
  - `geom_md` (`md`)
  - `mqueuefs` (`mqueue`)
  - `miibus` (`mii`)
  - `ip_mroute`/`ip6_mroute` (`*_mroute_mod`)
  - `h_ertt` (`khelp`)
  - `tb` (`thunderbolt`)
  - `fdt_slicer` (`fdt`)
  - `if_em`, which also serves `igb`: if_em.c registers both drivers, and `ifconfig`'s `ifmaybeload("igb")` asks for `if_igb`
  - `if_iavf`, also known as `ixlv`
  - `hv_vmbus`/`hv_netvsc`/… (dir `hyperv`)
  - firmware names that are not identifiers (`rsu-rtl8712fw`, `rtwn-rtl8192cfwE_B`)
- **Test and stub rows** flagged in the catalog (amd_ecc_inject, dummymbuf, epoch_test, if_edsc, ktest, mac_none, mac_stub, mac_test, mmcnull, krping, kern_testfrwk, wtap) match §2e. `epoch_test` and `mmcnull` are not built by the 15.1 job at all.
- **Binary-blob RAID** (hpt27xx, hptmv, hptnr, hptrr): agree they should be excluded (§2e).

## 5. Risks and open questions

1. **Module-name resolution is the critical gap.** All kernel-requested loads (§2d) and most userland requesters (§2c, §2d) ask for FreeBSD module *names* through `kern.module_path`. Device matching already reaches kextd (`iokit_kextd_send`), but nothing maps `ng_pppoe`, `udf`, `msdosfs_iconv`, `if_wg` or `geom_eli` to a bundle. Without a linker-side hook (§3, #52), every module turned into a kext is unreachable from those callers. Each one then becomes another "compile it in" ticket.
2. **MODULE_DEPEND ordering.** `linker_load_dependencies` (`kern_linker.c:2377`) resolves dependencies itself. Kexts must declare every `MODULE_DEPEND` as `OSBundleLibraries` so that OSKext loads the dependencies first. The ko2kext step should generate these from the `.ko`'s `modmetadata` and not by hand.
3. **134 drivers with no PNP info**, plus the class-matched built-ins (nvme, xhci, sdhci_pci, snd_hda). The IOKit matcher needs class-code personalities (Darwin's `IOPCIClassMatch`) and ACPI `_HID` personalities. Otherwise these stay in the kernel or need an explicit load policy.
4. **arm64 Wi-Fi is currently impossible.** There is no net80211 in the kernel, and the net80211 plugins are never autoloaded (§1a, §2d).
5. **Per-arch divergence.** About 100 modules are built in on amd64 but are modules on arm64. Some are also NEXTBSD-RPI5-specific. The mapping and the kext job must be per-arch, and "already built in" has to be computed per kernel config, ideally from build objects as here.
6. **ZFS root** decides whether #230 is a keep-in-kernel item. The decision should come before #436's design is final.
7. **Wasted CI.** The modules job builds the whole tree (≈21 min amd64), including 243 redundant `.ko` on amd64, 57 firmware blobs and about 50 drop candidates. A `MODULES_OVERRIDE` derived from the mapping file would shorten it.
8. **Heuristic accuracy.** The built-in detection matches object basenames. A few false positives and negatives were found and corrected by hand (carp, ng_bpf, ath_dfs, random_OTHER, uacpi). Other edge cases may remain in the 898-row TSV. I did not run `config -x` on a booted NextBSD kernel; that would be the authoritative check.
9. **Not audited:** drm-kmod and nvidia modules (separate jobs), the NextBSD userland's own kldload call sites (only FreeBSD base `sbin`/`usr.sbin` was grepped), and whether `module_path` is changed at runtime by launchd or kextd.

## 6. Proposed machine-readable mapping (one row per `.ko`, per arch)

The goal is that a single generic CI step (ko2kext for every row) and the runtime module-name index both read the same file. Suggested format: `kexts/modules.tsv` (or YAML) in nextbsd-kernel-extensions, generated once from this audit's TSV and then hand-curated.

| Field | Example | Purpose |
|---|---|---|
| `ko` | `if_em` | KMOD name; becomes `CFBundleExecutable`; join key |
| `src_dir` | `em` | `sys/modules/` path, for `MODULES_OVERRIDE` |
| `arches` | `amd64,arm64` | Where it is built |
| `disposition` | `builtin` \| `kext` \| `plugin` \| `firmware` \| `drop` | Per arch if needed (`amd64:builtin;arm64:kext`) |
| `bundle_id` | `org.nextbsd.driver.IntelEthernet` | D1 naming |
| `kext_name` | `IntelEthernet` | Bundle directory name |
| `parent` | (for plugins and firmware) `org.nextbsd.driver.IntelWiFi` | Nested in `PlugIns/` or `Resources/firmware/` |
| `aliases` | `igb` | Extra module/driver names the index answers to (ifconfig `if_igb`, `ixlv`) |
| `match` | `pnp` \| `pci-class:0x0403` \| `acpi-hid:ASUS010` \| `none` | Personality source. `pnp` = generated from `.ko` PNP metadata |
| `requested_by` | `kernel:vfs_byname_kld`, `kernel:ng_socket`, `user:ifconfig`, `iokit` | Which load path must resolve it |
| `firmware` | `iwlwifi-*.ucode` (ports) or `rtwn-rtl8192cfwU` (in-tree) | Blobs to stage into `Resources/` |
| `depends` | (auto) from `MODULE_DEPEND` | Becomes `OSBundleLibraries`; generated, never hand-edited |
| `category` | `driver/network` | From the catalog |
| `notes` | free text | — |

At image-assembly time, the same file can generate the module-name → bundle-path index (the NextBSD equivalent of `linker.hints`) that the §3/#52 linker hook consults.
