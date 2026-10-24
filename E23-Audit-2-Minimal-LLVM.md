# Audit 02: a minimal shared `libLLVM` for Mesa on NextBSD

> Audit for the [E23 Display server & graphics stack plan](E23-Display-Server-Graphics-Stack-Plan), 2026-10-24. Read-only research; nothing was changed or triggered.

Angle: how to give Mesa (llvmpipe, maybe radeonsi) the LLVM it needs as a small shared `libLLVM` in the NextBSD base set, built from the same LLVM source and version as FreeBSD 15.1's base, instead of the FreeBSD `llvm19` package (about 1.8 GB; nextbsd/nextbsd#388 shows a 21-package, 3 GiB cascade behind it).

Date: 2026-10-23. All `freebsd-src` references are `releng/15.1` at `95719d8a895b` unless noted. "Verified" means I read the file, ran the API call or measured a binary. **Inference** marks reasoning or estimates.

Scratch evidence (sparse fetches, extracted packages) is in a local working copy.

---

## 0. Corrections to the brief (verified)

These matter for the maintainer's preferred design (§7).

1. **`nextbsd-kernel-toolchain` does not build Clang from `contrib/llvm-project` today.** `Dockerfile.amd64` installs `clang-19` and `lld-19` from apt.llvm.org (`llvm-toolchain-noble-19`, not pinned to a point release). It then runs `make.py --cross-bindir=/usr/lib/llvm-19/bin ... kernel-toolchain`, and the comment says this is done "so make.py doesn't bootstrap its own LLVM". The only LLVM in the image is the Ubuntu-built clang-19. The E22 wiki table (`E22-Source-Split-Direction.md` lines 21 and 42) repeats the "builds Clang from contrib" description, which is out of date.
2. **NextBSD's base set currently contains no LLVM at all.** `nextbsd-freebsd-compat/.github/workflows/build.yml` builds the world with `WITHOUT_TOOLCHAIN=yes`. Through `share/mk/src.opts.mk` (the `MK_TOOLCHAIN == "no"` block) that forces `MK_CLANG`, `MK_LLD`, `MK_LLDB` and `MK_LLVM_BINUTILS` to `no`. Then `lib/Makefile` lines 170–173 skip `lib/clang`, so `libprivatellvm.so.19` (see §1) is never built. The workflow comment says enabling the base toolchain took the world build from about 20 minutes to about 1 h 51 min.
3. **`contrib/llvm-project` is a stripped vendor import and cannot be built with CMake.** `contrib/llvm-project/FREEBSD-Xlist` (1017 lines) removes `llvm/cmake/`, every `CMakeLists.txt` (283 entries under `llvm/` alone), `llvm/include/llvm/Config/` (the `.cmake` templates), `llvm/tools/llvm-config/`, `llvm/bindings/`, `llvm/test/` and others. The only build system for it is FreeBSD's bmake files under `lib/clang/`.
4. **Base LLVM is a moving target.** `releng/15.1` is on 19.1.7, but `stable/15` is already on **llvmorg-21.1.8** (`lib/clang/include/llvm/Support/VCSRevision.h@stable/15`), and `main` is on 21.1.8 with `SHLIB_MAJOR=21`. FreeBSD 15.2 will therefore almost certainly ship LLVM 21. "Same version as base" means 19 today and 21 at the next release sync. **Inference** from FreeBSD's usual practice of carrying LLVM imports into stable branches.

---

## 1. What FreeBSD 15.1 base has

### Version
- `lib/clang/include/llvm/Support/VCSRevision.h`: `LLVM_REVISION "llvmorg-19.1.7-0-gcd708029e0b2"`. Clang and LLDB carry the same revision (`lib/clang/include/VCSVersion.inc`).
- `lib/clang/include/llvm/Config/llvm-config.h` lines 173–182: `LLVM_VERSION_STRING "19.1.7"`.
- `nextbsd/freebsd-src@releng/15.1` carries the same revision (verified).
- Local changes on top of 19.1.7 in `contrib/llvm-project/llvm/lib` (commit history): two cherry-picks.
  - `959806e0a844`: llvm-objcopy `--discard-locals`.
  - `cb2887746f8b`: PowerPC TLS string-pool fix.

  Neither affects Mesa, so an upstream `llvmorg-19.1.7` tarball is functionally the same LLVM for this purpose.

### How base builds it
- `lib/clang/Makefile`: `SUBDIR=libllvm`, then `libclang` and `headers` if `MK_CLANG` or `MK_LLDB`, then `liblldb` if `MK_LLDB`.
- `lib/clang/llvm.build.mk`: the common flags.
  - `-fno-exceptions -fno-rtti -fvisibility-inlines-hidden`, `c++17`.
  - `-ffunction-sections -fdata-sections` plus `--gc-sections`.
  - `-DNDEBUG` unless `MK_LLVM_ASSERTIONS`.
  - Target enables `-DLLVM_TARGET_ENABLE_<ARCH>` from `MK_LLVM_TARGET_*`, and `LLVM_NATIVE_ARCH` (X86 or AArch64).
- `lib/clang/libllvm/Makefile` (2321 lines) is a hand-maintained source list.
  - **Lines 4–18:** in the cross-tools stage (`TOOLS_PREFIX`) or with `WITH_LLVM_LINK_STATIC_LIBRARIES`, it builds a static `INTERNALLIB`. Otherwise it builds **`SHLIB_CXX=llvm`, `SHLIB_MAJOR=19`, `PRIVATELIB`, with `-DLLVM_BUILD_LLVM_DYLIB`**, which installs `/usr/lib/libprivatellvm.so.19`. FreeBSD made this change on 2025-04-25 ("Convert libllvm, libclang and liblldb into private shared libraries").
  - **Lines 52–64:** sources are grouped into sets.
    - `SRCS_MIN` (1616 files): always built.
    - `SRCS_MIW`: world stage.
    - `SRCS_EXT` (235 files): `MK_CLANG_EXTRAS`, default no.
    - `SRCS_XDB`: `CLANG_EXTRAS` or `LLDB`.
    - Others: `SRCS_LLD`, `SRCS_XDW`, `SRCS_COV`, and so on.
  - **Selection** is at lines 2020–2052.
  - **JIT:**
    - `ExecutionEngine/ExecutionEngine.cpp`, `ExecutionEngineBindings.cpp`, `Interpreter/*`, `MCJIT/MCJIT.cpp`, `RuntimeDyld/*` and `Orc/TargetProcess/JITLoaderGDB.cpp` are `SRCS_XDB` (lines 706–711 and 741–794). They are present only because **lldb needs them**.
    - All of **ORC (`Orc/*`, `LLJIT`) and JITLink are `SRCS_EXT`** (lines 712–785). They are not built by default.
  - Lines 2056–2061 build `Target/*/*` with `-fvisibility=hidden` (added 2025-12-21, "Reduce number of external symbols").
- `usr.bin/clang/` builds the tools: clang, lld, lldb, lldb-server, llc, lli, opt, the llvm-* binutils and the tblgens. **There is no `llvm-config` directory**, and the upstream source for it is excluded by Xlist.
- **Targets** (`share/mk/src.opts.mk` lines 277–298):
  - `__LLVM_TARGETS` is `aarch64 arm powerpc riscv x86`.
  - The native target is default-on; the others follow `LLVM_TARGET_ALL`, which defaults to on with `CLANG`.
  - BPF and MIPS are default-off.
  - So **both amd64 and arm64 builds include AArch64, ARM, PowerPC, RISCV and X86.**
  - **AMDGPU is not buildable:** `llvm-config.h` line 65 hard-codes `LLVM_HAS_AMDGPU_TARGET 0`, and the libllvm Makefile has zero `Target/AMDGPU` sources. The vendored tree does contain `llvm/lib/Target/AMDGPU` (248 entries, 130 `.cpp` at top level, plus subdirectories).

### What is installed (measured from the official FreeBSD 15.1 pkgbase packages, amd64 `base_release_1`)

| Package | flatsize | Notes |
|---|---|---|
| `FreeBSD-clang` 15.1p2 | 164 MB | `libprivatellvm.so.19` **76.0 MB**, `libprivateclang.so.19` 65.2 MB, `libprivatelldb.so.19` 17.1 MB, binaries |
| `FreeBSD-clang-dev` 15.1p1 | 74 MB | only `clang/19/include` (compiler builtin headers) and `libclang_rt.*.a`, no LLVM headers |

`libprivatellvm.so.19`:
- `SONAME libprivatellvm.so.19`.
- `NEEDED`: `libc++.so.1`, `libcxxrt.so.1`, `libm`, `libgcc_s`, `libc`. zlib and zstd are compiled in.
- 30,551 exported dynamic symbols. It exports `LLVMCreateMCJITCompilerForModule`, `LLVMLinkInMCJIT`, `LLVMCreateExecutionEngineForModule`, `LLVMInitializeX86Target/Disassembler` and `LLVMInitializeAArch64Target`.
- It does not export `LLVMOrcCreateLLJIT` or `LLVMInitializeAMDGPUTarget`.

**Conclusion (verified):** FreeBSD base does ship a shared LLVM 19 that is functionally close to what llvmpipe on x86_64/aarch64 needs (MCJIT plus the native backend). However:
- it is a private library;
- it has no headers, `llvm-config` or CMake package;
- it has no ORC or AMDGPU;
- it is built `-fno-rtti`;
- NextBSD does not build it at all today.

---

## 2. What Mesa needs (current stable releases)

Current releases (freedesktop GitLab tags): **26.2.5** (2026-10-14) is the current stable, **26.1.8** is the previous one, and **26.3.0-rc2** came out 2026-10-23.

From `meson.build@mesa-26.2.5`:
- **Modules** (lines 1962–1995): the base set is `bitwriter engine mcdisassembler core executionengine scalaropts transformutils instcombine`. Mesa then adds:
  - `native` (when `draw-use-llvm`, the default);
  - `mcjit`, or `orcjit` when `-Dllvm-orcjit=true` or the CPU is not in `llvm_has_mcjit`. **x86_64 and aarch64 are in the MCJIT list, so MCJIT is the default for both NextBSD arches;**
  - `amdgpu bitreader ipo` for radeonsi or radv;
  - the CLC set for OpenCL.

  `coroutines` and `lto` are optional modules.
- **Minimum versions** (lines 1998–2004): `>= 18.0.0` if radeonsi or radv use LLVM, `>= 15.0.0` for CLC or ORC, otherwise `>= 8.0.0`. 26.3.0-rc2 has the same thresholds. There is no upper bound in meson, and gallivm has version `#if`s up to at least 19 (`lp_bld_misc.cpp:372`).

  **Base's 19.1.7 satisfies every current Mesa release.** Mesa can use exactly base's version.
- **Lookup** (lines 2010–2019): `dependency('llvm', method: 'config-tool', ..., static: not _shared_llvm, fallback: ['llvm','dep_llvm'])`. On non-Windows hosts **Mesa forces the `config-tool` method**, so the CMake finder is not an option without patching Mesa. The fallback is a meson subproject named `llvm` (see §5).
- **RTTI** (lines 2032–2049): Mesa's `cpp_rtti` must match the LLVM build. The value comes from `has-rtti` via config-tool, or from the subproject's `has_rtti`.
- **Who forces LLVM on** (lines 247–251, 320–322, 976–977):
  - `llvmpipe`, `lavapipe` (swrast Vulkan), `i915` and r300 on x86 IGPs;
  - **radeonsi only when `amd-use-llvm=true`**, the default. With `-Damd-use-llvm=false`, radeonsi builds without LLVM. `src/gallium/drivers/radeonsi/meson.build` lines 90–112 always link ACO, and add the LLVM sources and `dep_llvm` only `if amd_with_llvm and with_gfx_compute`. **So radeonsi does not require the AMDGPU backend.** The driver-matrix audit should confirm there is no functional loss;
  - **CLC.** `with_driver_using_cl` covers iris, crocus, anv, hasvk, asahi, panfrost (gallium and Vulkan), rusticl, nouveau-vk, imagination and kosmickrisp (lines 956–963). It needs LLVM, **libclang** and SPIRV-LLVM-Translator, unless `-Dmesa-clc=system -Dprecomp-compiler=system` is used with prebuilt `mesa_clc` and `vtn_bindgen2` found as **native** programs (lines 965–969). For NextBSD this means Intel and panfrost support need a **build-host** clang/libclc/LLVMSPIRVLib to run `mesa_clc`. That is a second LLVM consumer, separate from the tiny runtime `libLLVM`.

---

## 3. Size reference points

| Build | Targets / content | Installed size | Source |
|---|---|---|---|
| FreeBSD port/pkg `llvm19` | full toolchain, all components | **~1.8 GB** (cascade 3 GiB) | nextbsd/nextbsd#388 |
| Arch `llvm19-libs` 19.1.7 | libLLVM (all targets) + libLTO + LLVMgold + libRemarks | **145 MB** | archlinux.org package JSON |
| Debian trixie `libllvm19` amd64 | libLLVM-19.so, all targets | **~127 MB** (113–163 MB across arches) | packages.debian.org |
| Alpine 3.22 `llvm19-libs` x86_64 | all targets | **153.5 MiB** | pkgs.alpinelinux.org |
| Yocto libLLVM 20.1, before → after | all → host+AMDGPU+BPF+NVPTX+SPIRV | **131 MB → 93 MB** | [oe-core patch](https://patchwork.yoctoproject.org/project/oe-core/patch/20250507162611.1139258-2-raj.khem@gmail.com) |
| Arch 3.9 (2017) | all → AMDGPU+X86+BPF | 47.4 → 31.7 MiB pkg | [FS#52021](https://bugs.archlinux.org/task/52021) |
| **FreeBSD 15.1 `libprivatellvm.so.19`** | AArch64+ARM+PPC+RISCV+X86, MCJIT, no ORC/AMDGPU, no-RTTI, gc-sections | **76.0 MB** (measured) | pkgbase `FreeBSD-clang` |

**Estimates (inference)** for a Mesa-only `libLLVM.so.19`:
- **Host backend only**, MCJIT (+ORC), `LLVM_DYLIB_COMPONENTS` limited to what Mesa links, `-ffunction-sections` + `--gc-sections`, stripped: **~40–55 MB**. That is 76 MB minus four backends of roughly 4–10 MB each, minus clang/lld/lldb-only libraries such as ObjCopy, DebugInfo/PDB, LTO, Frontend/OpenMP, Coverage and DWP.
- **Host + AMDGPU: ~70–85 MB.** AMDGPU is the largest backend, about 25–30 MB, consistent with the Yocto figure.
- Headers plus the generated `.inc` files add about 25–35 MB. They are needed only in the build sysroot, not on the installed system.

That is about 1/35 of the `llvm19` package with host backend only, and about 1/22 with AMDGPU.

---

## 4. Options

### (a) Extend FreeBSD's bmake `lib/clang/libllvm` build (NextBSD patch)
- **What:** build `lib/clang/libllvm` in the world without clang, lld or lldb, and add a knob that selects `SRCS_XDB` (MCJIT/RuntimeDyld/ExecutionEngine) and optionally `SRCS_EXT` (ORC). Then:
  - set `MK_LLVM_TARGET_*` to host only;
  - rename or alias the library so it is not "private" (`libLLVM-19.so`, or keep `libprivatellvm` and point `llvm-config --libs` at it);
  - add install rules for `contrib/llvm-project/llvm/include`, `lib/clang/include/llvm/Config/*` and the tablegen-generated headers from the objdir (`Attributes.inc`, `IntrinsicEnums.inc`, `Intrinsics*.h`, `GenVT.inc`, and so on);
  - write a hand-made `llvm-config` stand-in or meson wrap.
- **Feasibility:** medium for host-only and MCJIT. The library already builds as a shared DSO with the right exports (§1). Adding **AMDGPU** means about 170+ sources and about 25 tablegen rules in a 2321-line hand-kept list. FreeBSD does not maintain that, so NextBSD would have to redo it on every LLVM import. **High cost; not recommended.**
- **Gating today:** `WITHOUT_TOOLCHAIN` also forces `LLVM_BINUTILS=no` (`src.opts.mk`), and `lib/Makefile:170` only enters `lib/clang` for CLANG, LLD, LLDB or LLVM_BINUTILS, so a patch to `src.opts.mk` and `lib/Makefile` is needed in any case.
- **Size:** ~45–60 MB (inference: the 76 MB figure minus four backends, keeping the base-required `SRCS_MIN` set, which includes much that Mesa does not use).
- **Build time:** part of buildworld. Per the compat workflow comment, the full clang+lld+lldb set costs about 90 extra minutes; libllvm with one target is perhaps 35–50 minutes (inference).
- **Maintenance:**
  - the patch lives in `nextbsd/freebsd-src`, a daily-synced fork, so it must be rebased;
  - the headers and `llvm-config` stand-in are fully hand-made;
  - `-fno-rtti` is fixed, so Mesa needs `cpp_rtti=false`;
  - **it disappears under E22**, when `freebsd-src` stops being the source.

### (b) Minimal CMake build of upstream `llvm-project` 19.1.7 (recommended mechanism)
- **Source:** the upstream release tarball `llvm-project-19.1.7.src.tar.xz`, or the `llvmorg-19.1.7` tag. It is the same revision as base, `cd708029e0b2`, and the FreeBSD-local cherry-picks are irrelevant to Mesa (§1). `contrib/llvm-project` **cannot** be used because it lacks the CMake files (§0.3).
- **Configuration** (per arch, cross from the Linux container):

  ```
  cmake -G Ninja -S llvm -B build-$T \
    -DCMAKE_TOOLCHAIN_FILE=cross-$T.cmake      # same shape as nextbsd-userland/cmake/cross-*.cmake
    -DCMAKE_BUILD_TYPE=Release -DLLVM_ENABLE_ASSERTIONS=OFF
    -DLLVM_ENABLE_PROJECTS= -DLLVM_ENABLE_RUNTIMES=
    -DLLVM_TARGETS_TO_BUILD=X86                 # AArch64 on arm64; append ;AMDGPU only if wanted
    -DLLVM_HOST_TRIPLE=x86_64-unknown-freebsd15.1   # aarch64-unknown-freebsd15.1
    -DLLVM_DEFAULT_TARGET_TRIPLE=<same>
    -DLLVM_BUILD_LLVM_DYLIB=ON -DLLVM_LINK_LLVM_DYLIB=ON
    -DLLVM_DYLIB_COMPONENTS="core;executionengine;mcjit;orcjit;native;mcdisassembler;bitwriter;bitreader;scalaropts;transformutils;instcombine;ipo;coroutines;passes"   # plus amdgpu
    -DLLVM_BUILD_TOOLS=OFF -DLLVM_BUILD_UTILS=OFF -DLLVM_INCLUDE_TESTS=OFF \
    -DLLVM_INCLUDE_BENCHMARKS=OFF -DLLVM_INCLUDE_EXAMPLES=OFF -DLLVM_INCLUDE_DOCS=OFF
    -DLLVM_ENABLE_RTTI=ON                       # avoids forcing cpp_rtti=false on Mesa; or OFF to match base
    -DLLVM_ENABLE_ZLIB=ON -DLLVM_ENABLE_ZSTD=ON  # against sysroot libz/libzstd; or OFF
    -DLLVM_ENABLE_LIBXML2=OFF -DLLVM_ENABLE_TERMINFO=OFF -DLLVM_ENABLE_LIBEDIT=OFF
    -DLLVM_ENABLE_LIBCXX=ON
    -DLLVM_NATIVE_TOOL_DIR=<host tblgen dir>     # or let CMake do its NATIVE sub-build
    -DLLVM_DISTRIBUTION_COMPONENTS="LLVM;llvm-headers;cmake-exports;llvm-config"
  ninja install-distribution
  ```

  `LLVM_DYLIB_COMPONENTS` is the knob that really shrinks the library. With `all`, the default, every library is linked even when only one target is built. The `ORC` component is cheap; including it lets `-Dllvm-orcjit=true` remain an option.
- **Host tablegen:** `llvm-tblgen` and `llvm-min-tblgen` must be **exactly 19.1.7**. The apt.llvm.org `llvm-19` tablegen is a 19.1.x snapshot and is not pinned, so the safer route is CMake's automatic `NATIVE` sub-build, which costs a few minutes. Alternatively, build the 19.1.7 tablegens once in the toolchain image and pass `LLVM_NATIVE_TOOL_DIR`.
- **Feasibility:** high. This is the standard distribution recipe used by Yocto, Buildroot, Alpine and others. Cross-compiling LLVM is well supported. The NextBSD sysroot supplies libc++/libcxxrt.
- **Size:** ~40–55 MB host-only; ~70–85 MB with AMDGPU (§3).
- **Build time (inference):** with one target and no tools, about 1,300–1,500 C++ files plus about 150 for the native tablegen. On a 4-vCPU GitHub `ubuntu-24.04` runner that is roughly **35–60 min cold per arch**, and both arches can run in parallel jobs. With AMDGPU add about 15–20 min. Rebuilds happen only when the LLVM pin changes; with Docker layer cache or ccache they are minutes.
- **Maintenance:** low. It is a version pin plus one CMake invocation, the same recipe for both arches. Bumping LLVM changes the SONAME (`libLLVM.so.19` → `.21`) and requires a Mesa rebuild, which is normal.

### (c) Static LLVM subset linked into Mesa
- `-Dshared-llvm=disabled`: Mesa asks llvm-config for `--link-static` libraries and links `libLLVM*.a` into the Mesa DSOs.
- **Pros:**
  - nothing LLVM-shaped ships separately;
  - gc-sections keeps only the used objects;
  - LLVM symbols stay inside Mesa, so there is no clash with another LLVM in the same process (the classic `CommandLine Error: Option ... registered more than once`).
- **Cons:**
  - every Mesa DSO that uses LLVM carries its own copy. Mesa 24.2+ folds the gallium drivers into one `libgallium-<ver>.so`, but lavapipe (`libvulkan_lvp.so`) and any CLC users would each carry another (inference). This roughly doubles the cost if lavapipe ships;
  - the static `.a` set (hundreds of MB) is still needed at build time.
- **Size:** about +30–45 MB on libgallium and the same again on lavapipe (inference).
- **Build time:** as (b), building `LLVM_BUILD_LLVM_DYLIB=OFF`.
- **Maintenance:** the same build as (b) with a different artifact. It is a reasonable fallback if a shared `libLLVM` in base turns out to be undesirable. It is not better than (b) for a base-system library.

### (d) No LLVM (`-Dllvm=disabled`)
- **Lost:**
  - **llvmpipe**, the only usable software GL;
  - **lavapipe** (software Vulkan);
  - **i915** gallium (it needs LLVM draw for vertex shaders);
  - LLVM draw for r300 IGPs, which becomes slow;
  - radeonsi's LLVM path, but ACO remains with `amd-use-llvm=false`;
  - OpenCL (rusticl);
  - CLC-built drivers unless a native `mesa_clc` is supplied (§2).
- **softpipe** remains. It is a reference rasterizer, many times slower than llvmpipe and not a practical desktop fallback in VMs or on GPU-less machines (inference, consistent with #388's assessment).
- **Size:** 0. **Maintenance:** none. This is viable only if NextBSD decides it never needs a software rasterizer, which is the decision #388 left open.

---

## 5. Cross-compiling and how meson finds LLVM

Mesa uses the `config-tool` method, and meson **executes** `llvm-config`. A target (FreeBSD ELF) `llvm-config` cannot run on the Linux runner.

Known pitfalls:
1. **LLVM's own `NATIVE/bin/llvm-config`.** `tools/llvm-config/CMakeLists.txt` builds one in cross builds. It describes the **native** configuration: host targets and Linux paths. For arm64 it reports X86. Do not hand it to meson.
2. **`[binaries] llvm-config = ...` in the meson cross file** is the documented hook (`docs/meson.rst` lines 331–349), but what it points at must run on the build host and answer for the target. Either:
   - **A shell stand-in**, generated at LLVM install time and installed as `$SYSROOT/usr/bin/llvm-config-nextbsd` or kept in the build tree. It must answer:
     - `--version` (`19.1.7`), `--prefix`, `--includedir`, `--libdir`;
     - `--cppflags`/`--cxxflags` (`-I$SYSROOT/usr/include -D__STDC_*`), `--ldflags`;
     - `--libs`/`--link-shared --libs` (`-lLLVM-19`), `--libfiles`, `--libnames`, `--system-libs`;
     - `--shared-mode` (`shared`), `--components`, `--targets-built`, `--has-rtti`, `--build-mode`, `--assertion-mode`.

     Yocto and Buildroot use this pattern (a host llvm-config wrapper that rewrites prefixes into the sysroot; recalled from memory, **not re-verified here**). Meson validates requested modules against `--components`, so the list must include everything in §2.
   - **Mesa's documented "binary wrap"** (`docs/meson.rst` lines 354–403). Put `subprojects/llvm/meson.build` in the Mesa tree declaring `dep_llvm = declare_dependency(include_directories: <sysroot include>, link_args: ['-L<sysroot lib>','-lLLVM-19'], version: '19.1.7')` and `has_rtti = true/false`, then configure with `--force-fallback-for=llvm`. Nothing is executed, so there is no cross problem. The dependency type is `internal`, and the RTTI check reads `has_rtti` (`meson.build` line 2039). Caveat: `dep_llvm.get_variable(configtool: 'libdir')` (line 2103) is used only on the CLC path, so keep CLC off or add `variables:`.
3. **Prefix and sysroot:** `--cppflags` must point into `$SYSROOT/usr/include`, and the `.so` that the link resolves must be the sysroot copy. Do not let `/usr/lib/llvm-19` (Ubuntu) leak in. The cross file should not inherit host `PKG_CONFIG_PATH` or `CMAKE_PREFIX_PATH`.
4. **RTTI mismatch:** pick `LLVM_ENABLE_RTTI` once and set Mesa's `cpp_rtti` to match. Mesa errors out otherwise.
5. **C++ runtime:** libLLVM is built against libc++/libcxxrt from the sysroot, so Mesa's C++ must use the same (`-stdlib=libc++`, the clang default for a FreeBSD triple).
6. **Two LLVMs in one process:** if NextBSD ever re-enables base clang, `libprivatellvm.so.19` and `libLLVM.so.19` could be loaded together, for example by a debugger or tool dlopening Mesa. Different SONAMEs avoid symbol interposition only with `-Bsymbolic` and version scripts, which upstream's dylib build uses (`LLVM_LINK_LLVM_DYLIB`, symbol versioning on ELF). Keep this in mind; do not ship both by accident.
7. **Native `mesa_clc`** (Intel, panfrost and others): this is a separate build-host need for clang 19 + libclc + LLVMSPIRVLib 19.1. apt.llvm.org Ubuntu packages are not FreeBSD packages, so the constraint holds, but they are unpinned. It could also be built in the toolchain repo (see §7).

---

## 6. Fit with E22 (`nextbsd-toolchain` building `llvm-project`)

E22 (`E22-Source-Split-Direction.md` line 55): `nextbsd-toolchain` "pins and builds upstream `llvm-project` at a release tag".
- That is exactly option (b)'s source. One pinned `llvm-project` checkout in one repo can produce:
  1. **Stage A (host, Linux):** clang, lld and the 19.1.7 tablegens, replacing apt.llvm.org's unpinned clang-19;
  2. **Stage B (target, cross ×2):** the tiny `libLLVM.so.19`, headers, cmake exports and an `llvm-config` stand-in, using Stage A as the compiler and as `LLVM_NATIVE_TOOL_DIR`;
  3. optionally, a native `mesa_clc` toolchain (clang + libclc + SPIRV-LLVM-Translator) for Mesa's CLC drivers.
- A **single CMake build directory** cannot produce both a host toolchain and a target runtime library, because they are different host OSes. One **pipeline from one source pin** can, and the same tablegens serve both stages.
- Option (a) does not carry forward: it is a patch against `freebsd-src`'s bmake files, which E22 retires. Option (b) is the E22 shape now, and starting it in the toolchain repo means it carries forward with no rework.

---

## 7. The maintainer's preferred design, evaluated

**Proposal:** the toolchain repo also produces a tiny shared `libLLVM` (host + JIT) from "that same `llvm-project` source and version", plus a target `llvm-config` or meson description, for amd64 and arm64. A separate `nextbsd-mesa` repo builds only Mesa against it. libLLVM ships in the base set, and clang remains a build tool.

**Verdict:** it holds up, with one correction to how it is built. The toolchain container does not build clang from `contrib` (§0.1), and `contrib/llvm-project` has no CMake files (§0.3). "Same source" therefore has to mean **the same upstream tag** (`llvmorg-19.1.7`, the exact revision in `contrib`, §1), fetched as a pinned tarball, not the files under `/usr/src/contrib`.

1. **How to build it inside the toolchain container.**
   - **Realistic: CMake on upstream `llvm-project-19.1.7.src.tar.xz`** (checksum-pinned), as a new layer or job in `nextbsd-kernel-toolchain`. Use the configuration in §4(b) and cross files of the same shape as `nextbsd-userland/cmake/cross-{amd64,arm64}.cmake`, with triple, sysroot and lld. The Dockerfile installs no cmake or ninja today, so add `cmake ninja-build`.
   - **The sysroot problem:** the libLLVM cross build needs a FreeBSD sysroot (libc, libc++, libcxxrt, libm, libthr, libz). The toolchain image does not have one today; compat's buildworld produces it **after** the toolchain image exists, from that image. Options:
     - build libLLVM as a later job in the toolchain repo, triggered after compat publishes the sysroot. This adds a dependency edge toolchain → compat → toolchain-libLLVM;
     - or build it in its own small job or repo between compat and `nextbsd-mesa`;
     - or use the kernel-toolchain `WORLDTMP` plus a `_includes _libraries` (libc and libc++ only) stage in the image. That makes the image heavier.

     The least circular choice is a **separate job** (in the toolchain repo or `nextbsd-mesa`) that consumes the compat sysroot. The recipe and the source pin still live with the toolchain.
   - **Alternative: extend `lib/clang/libllvm` (bmake).** Workable for host + MCJIT, because `libprivatellvm.so.19` already exports the right API (§1). But it needs a patch in the daily-synced `freebsd-src` fork, hand-built header install, a hand-written `llvm-config`, and `-fno-rtti`. AMDGPU is practically out of reach, and the work is discarded under E22. **Less realistic as the long-term path**, though it is the only way to use the literal `contrib` files, including the two irrelevant cherry-picks.
2. **Cross-compiling, and how Mesa finds it.** Cross-compile once per arch (`LLVM_TARGETS_TO_BUILD=X86` and `AArch64` respectively), with tablegens from a native 19.1.7 build. Publish per arch:
   - `usr/lib/libLLVM.so.19.1` and `libLLVM-19.so`, plus `usr/include/llvm{,-c}` and `usr/lib/cmake/llvm` (sysroot or dev part only);
   - a generated **host-runnable `llvm-config` stand-in script** and/or a ready-made **`subprojects/llvm/meson.build` binary wrap**.

   `nextbsd-mesa` then uses a cross file with `[binaries] llvm-config = '/path/llvm-config-nextbsd-$T'` (§5.2), or `--force-fallback-for=llvm` with the wrap. **The wrap is the most robust**, since nothing runs, and Mesa documents it. **Do not** use LLVM's native `NATIVE/bin/llvm-config` (§5.1).
3. **Size and build time.**
   - Installed size: **~40–55 MB** (host + MCJIT/ORC, `LLVM_DYLIB_COMPONENTS` limited), against ~1.8 GB for `llvm19` and 76 MB for base's 5-target `libprivatellvm.so.19`. Adding AMDGPU costs about +25–30 MB.
   - Added build time: **~35–60 min cold per arch** on a 4-vCPU runner, parallel across arches, plus a few minutes for native tablegen. It rebuilds only when the pin changes (inference).
   - **radeonsi does not need AMDGPU** with `-Damd-use-llvm=false`, which builds with ACO only (§2). So host-only is enough unless the driver-matrix audit finds a feature that needs the LLVM path.
4. **Carrying forward to E22.** The same pinned-tag CMake recipe becomes Stage B of `nextbsd-toolchain`, and Stage A (host clang/lld from the same tag) replaces apt.llvm.org clang-19. Then compiler, tablegen and runtime libLLVM all come from one pin (§6). When FreeBSD 15.2 moves base to LLVM 21 (§0.4), bump the single pin; `libLLVM.so.21` and the Mesa rebuild follow.

---

## 8. Recommendation

1. Adopt the maintainer's shape with **option (b)** as the mechanism. Build a minimal shared `libLLVM.so.19` from **upstream `llvmorg-19.1.7`** (the same revision as `releng/15.1` base) using CMake: one target per arch, MCJIT plus ORC, a restricted `LLVM_DYLIB_COMPONENTS`, no tools or tests, cross-compiled against the compat sysroot. Keep the recipe and the pin in `nextbsd-kernel-toolchain` (→ `nextbsd-toolchain`), and run the cross step as a job that consumes compat's sysroot.
2. Ship only `libLLVM.so.19*` in the base image. Keep headers, cmake files and the llvm-config stand-in in a sysroot or dev artifact.
3. In `nextbsd-mesa`, use a **Mesa binary wrap** (`subprojects/llvm`) or a generated llvm-config stand-in in the cross file.
   - `-Dllvm=enabled -Dshared-llvm=enabled -Damd-use-llvm=false`;
   - leave `-Dllvm-orcjit` at its default (MCJIT on both arches);
   - set `cpp_rtti` to match.
4. Start without AMDGPU. Add it later as `;AMDGPU` plus the `amdgpu` component if a radeonsi or radv LLVM path proves necessary.
5. Do not pursue (a) except as a stop-gap. Keep (c) as a fallback. Choose (d) only if NextBSD decides it needs no software rasterizer.

## 9. Risks

- **Base LLVM moves to 21** with FreeBSD 15.2 (`stable/15` is already on 21.1.8). Either keep libLLVM on 19 (fine for Mesa, but no longer "same as base") or bump together; the SONAME changes and Mesa must be rebuilt.
- **Bootstrap ordering:** the toolchain image has no FreeBSD sysroot, so the libLLVM cross build has to follow compat. Avoid a cycle in the dispatch chain.
- **Toolchain not pinned today:** apt.llvm.org clang-19 and tablegen are unpinned 19.1.x snapshots. Use a native 19.1.7 tablegen for the libLLVM build.
- **CLC drivers** (Intel iris/anv, panfrost, nouveau-vk, asahi, rusticl) need a build-host clang + libclc + SPIRV-LLVM-Translator to run `mesa_clc` and `vtn_bindgen2`. The tiny libLLVM does not cover that. Coordinate with the driver-matrix audit.
- **llvm-config stand-in drift:** it is hand-generated, so a missing `--components` entry or a wrong path breaks meson in confusing ways. The binary wrap avoids most of this.
- **RTTI and C++ runtime mismatch** between libLLVM and Mesa causes a configure error or ABI breakage. Fix both in one place.
- **Mesa raising its LLVM minimum** above 19 in a future release. The current requirement is ≥18 (AMD) or ≥15 (ORC/CLC), and 26.3-rc2 is unchanged, so the risk is low for 2026–27, but track it.
- **Duplicate LLVM in a process** if base clang is ever re-enabled (§5.6).
- **Build-time estimates are inferences**; measure on the first CI run.

## Sources
- freebsd/freebsd-src@releng/15.1: `lib/clang/{Makefile,llvm.build.mk,llvm.pre.mk}`, `lib/clang/libllvm/Makefile` (lines 4–18, 52–64, 706–794, 2020–2061), `lib/clang/include/llvm/{Config/llvm-config.h,Support/VCSRevision.h}`, `share/mk/src.opts.mk` (lines 199–232, 277–311, 501–512), `lib/Makefile` (lines 170–173), `contrib/llvm-project/FREEBSD-Xlist`, `tools/build/options/WITH_LLVM_LINK_STATIC_LIBRARIES`; `@stable/15` and `@main` `VCSRevision.h`.
- FreeBSD pkgbase `https://pkg.freebsd.org/FreeBSD:15:amd64/base_release_1/` (`FreeBSD-clang-15.1p2`, `FreeBSD-clang-dev-15.1p1`; extracted and measured).
- nextbsd: `nextbsd-kernel-toolchain/Dockerfile.amd64`, `nextbsd-freebsd-compat/.github/workflows/build.yml`, `nextbsd-contrib/build-contrib.sh` and workflow, `nextbsd-userland/build-userland.sh` and `cmake/cross-arm64.cmake`, nextbsd-userland wiki `E22-Source-Split-Direction.md`, nextbsd/nextbsd#388.
- Mesa (gitlab.freedesktop.org): tags list; `meson.build@mesa-26.2.5` (lines 56–57, 242–251, 320–322, 950–977, 1962–2066), `@mesa-26.3.0-rc2`, `@mesa-25.3.6`; `meson.options@mesa-26.2.5`; `docs/meson.rst` (lines 297–403); `src/gallium/drivers/radeonsi/meson.build`; `src/gallium/auxiliary/gallivm/lp_bld_misc.cpp`.
- Sizes: [Arch llvm19-libs](https://archlinux.org/packages/search/json/?name=llvm19-libs), [Debian libllvm19](https://packages.debian.org/trixie/libllvm19), [Alpine llvm19-libs](https://pkgs.alpinelinux.org/package/v3.22/main/x86_64/llvm19-libs), [Yocto oe-core patch](https://patchwork.yoctoproject.org/project/oe-core/patch/20250507162611.1139258-2-raj.khem@gmail.com), [Arch FS#52021](https://bugs.archlinux.org/task/52021), [Arch FS#77644](https://bugs.archlinux.org/task/77644).
