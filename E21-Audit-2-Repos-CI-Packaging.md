# Audit 02: Repos, CI, release/packaging chain and build time for the .ko to .kext conversion

> Audit for the [E21 FreeBSD module → kext conversion plan](E21-FreeBSD-Module-Kext-Conversion-Plan), 2026-10-24. Read-only research; nothing was changed or triggered.
>
> **Superseded in part (2026-11-01): see [nextbsd-kernel#376](https://github.com/nextbsd/nextbsd-kernel/issues/376).** Every "build id" / `KERNEL-BUILD-ID` below now means the kernel ABI version (`27.0`), not an exact kernel build; see the note in section 3.

Angle: repositories, CI, release and packaging chain, build time. Date: 2026-10-23.
Method: shallow clones of 12 `nextbsd/*` repos plus the `nextbsd` and `nextbsd-userland` wikis , `gh run`/`gh api` for job and step timings, `gh release view`, `gh search issues/commits`, and streamed `tar tzv` listings of the published `continuous` assets. Nothing on GitHub was changed and no workflow was triggered.

Labels: **[V]** = verified (file:line, run id or command); **[I]** = inference.

---

## 0. Summary

- The kernel-to-kext lockstep is **broken by design today**. `nextbsd-kernel` only dispatches `kernel-updated` when its own run was a `repository_dispatch` (a toolchain bump). An ordinary kernel merge to `main` refreshes the kernel `continuous` release and never rebuilds the kexts [V: nextbsd-kernel `.github/workflows/build.yml:886-896`]. As of today the kernel `continuous` assets date from 2026-10-23 18:42Z and the kext assets from 2026-10-21 12:10Z, with about 10 kernel main pushes in between [V: `gh release view continuous`, `gh run list`]. This is the root cause behind kernel-extensions#46 and nextbsd-pkg#12.
- The kext repo builds modules against **a different source tree from the kernel's**. It re-applies `patches/series` and `config/NEXTBSD` from nextbsd-kernel **HEAD** (not the SHA in the dispatch payload, which nothing reads), and it never applies `src-overlay/`, the Linuxulator wiring, the COMPAT_MACH step or the rebrand [V: kernel-extensions `build.yml:129-141, 276-285, 2033-2041`; nextbsd-kernel `config/NEXTBSD:128-140` documents the breakage this already caused].
- CI time in the kext repo is dominated by the full module-tree build: `modules (amd64)` takes 16-22 min (build 14.9 min plus a 5.4 min artifact upload), `modules (arm64)` 10-15 min. That job only feeds two kexts. The published `nextbsd-modules-<arch>.tar.gz` assets (787 MB plus 655 MB) **have no consumer anywhere in the org** [V: grep across all clones].
- **Recommendation: option (d+).** Move the in-tree module build into `nextbsd-kernel` as a parallel job in the same run, with one data-driven wrap loop for all 343 candidates, and publish atomically with the kernel. Keep `nextbsd-kernel-extensions` as the graphics repo (drm-kmod and NVIDIA as separate workflows). Renaming it is optional; if it is renamed, never recreate the old name. Split packages by what a user installs (in-tree kexts, graphics, NVIDIA, firmware), not by repo. Do not split the in-tree modules across repos, and do not use `MODULES_OVERRIDE` subsets.

---

## 1. Current chain map

### 1.1 Trigger graph (repository_dispatch)

```
(weekly cron Mon 06:00 / upstream-updated / manual)
nextbsd-kernel-toolchain  build-toolchain.yml
   └─ notify job (main only, after BOTH arch images pushed)
        ├─ toolchain-updated {fbsd_sha} ──► nextbsd-kernel            (build-toolchain.yml:120-123)
        └─ toolchain-updated {fbsd_sha} ──► nextbsd-freebsd-compat    (:130-133)

nextbsd-kernel build.yml  (on: toolchain-updated | push paths | pull_request paths | workflow_dispatch)
   └─ publish (main) → continuous; then ONLY IF event==repository_dispatch:
        kernel-updated {fbsd_sha, sha} ──► nextbsd-kernel-extensions  (build.yml:886-896)

nextbsd-freebsd-compat  ── base-updated {fbsd_sha} ──► nextbsd-contrib, nextbsd-userland  (build.yml:199-200)

nextbsd-kernel-extensions build.yml (on: kernel-updated | push paths | pull_request paths | workflow_dispatch)
   └─ publish (main) → continuous.  Dispatches nothing.

nextbsd-pkg        workflow_dispatch + PR only (manual publish, by maintainer rule)  (build.yml:9-30)
nextbsd/nextbsd    push main / PR / workflow_dispatch; the cascade was removed in T11  (build.yml:1-22)
```

Payload facts [V]:
- `kernel-updated.client_payload.fbsd_sha` is used only to pick the toolchain image tag (`build.yml:105, 259, 2017`).
- `client_payload.sha` (the kernel commit) is sent but **never read**. Every job does `git clone --depth 1 nextbsd-kernel` (HEAD) instead.
- `client_payload.release` is checked in the dead `Create release` step (`build.yml:216-228`), but no sender ever sets it [V: grep]. It would also write `vYYYYMMDD-modules-<arch>` tags; none exist (`gh release list` shows only `continuous`).
- The kernel's push trigger has **no branch filter** (`build.yml:5-6`), so every PR runs twice: once for the branch push and once for `pull_request` (visible pairs in `gh run list`, e.g. 39977831723 and 39977826147). Neither workflow has a `concurrency:` group, and neither uses `actions/cache`.
- kernel-extensions#45 ("no push trigger") still looks open, but a paths-gated `push` trigger now exists (`build.yml:5-29`, added by PR #91, run 37363081407 was a push). [I] The issue is stale and can be closed by the maintainer.

### 1.2 Release assets produced and consumed

| Producer (tag `continuous`) | Asset | Size | Consumers [V] |
|---|---|---|---|
| nextbsd-kernel | `kernel-obj-{amd64,arm64}.tar.gz` | 255 / 363 MB | kernel-extensions `modules`, `drm-kmod`, `nvidia-build` |
| nextbsd-kernel | `nextbsd-kernel-{arch}.tar.gz` | 228 / 165 MB | nextbsd-pkg; nextbsd `build.sh:150`; userland PR lane; kext-image lane; nextbsd-ci assembly |
| nextbsd-kernel | `rpi5-kernel8-arm64.img` (+ `rpi500-` alias) | 16 MB | nextbsd (Pi lanes) |
| kernel-extensions | `graphics-kexts-amd64.tar.gz` | 60 MB | pkg `build.yml:66`; nextbsd `build.sh:160`; userland `build-arch.yml:197`; kernel PR lane `build.yml:598` (glob) |
| kernel-extensions | `graphics-kexts-arm64.tar.gz` | 0.6 MB | same as above |
| kernel-extensions | `graphics-kexts.tar.gz` (legacy, **stale since 2026-08-18**) | 60 MB | pkg fallback (`build.yml:79`), userland amd64 (`build-arch.yml:200-203`), kernel PR lane (glob) |
| kernel-extensions | `intelwifi-kext.tar.gz` | 107 MB | pkg, nextbsd, userland, kernel PR lane |
| kernel-extensions | `intelethernet-kext.tar.gz` | 0.15 MB | pkg, nextbsd, userland, kernel PR lane |
| kernel-extensions | `nvidia-kexts.tar.gz` | 283 MB | pkg, nextbsd, userland, kernel PR lane |
| kernel-extensions | `rpi5-overlays.tar.gz` | 3 KB | nextbsd `build.sh:623-625` |
| kernel-extensions | `nextbsd-modules-{amd64,arm64}.tar.gz` | **787 / 655 MB** | **none**. The release body still claims "consumed by nextbsd" (`build.yml:1973`); grep finds no reader. |

Side finding [V and I]: on amd64 the kernel PR lane (`*kext*.tar.gz` glob plus `rm *-arm64`) and the userland lane both download **both** `graphics-kexts-amd64.tar.gz` and the legacy `graphics-kexts.tar.gz`. `assemble-image.sh:120` extracts them in `ls` order, and `graphics-kexts.tar.gz` sorts last (the userland comment at `build-arch.yml:189-196` documents this ordering). So the August graphics kexts probably overwrite the current ones in those amd64 lanes [I: depends on the container locale's collation]. Pruning the legacy asset fixes it.

`nextbsd-pkg` [V: `scripts/build.sh`]: it unpacks every `art/*kext*.tar.gz` into a single stage (`:78-84`) and builds **one** package, `NextBSD-kernel-extensions` (`:106`), which depends on `NextBSD-kernel` at the run's `VER`. Every package in a run shares one `VER=0.0.0.<timestamp>` (`:22`), and `NextBSD-everything` lists them (`:145-157`). `install-test.sh:58-60` and `check-ownership.sh:15` (`comps="... kexts ..."`) hard-code the set. Nothing checks which kernel the kexts were built against (that check is nextbsd-pkg#12).

### 1.3 References to `nextbsd-kernel-extensions` / `nextbsd-kernel-modules` by name

**Files (current HEAD, 132 lines)** [V: `grep -rIc`]: kernel-extensions itself 64 (mostly `#51`/`#66` in `graphics/` source comments), nextbsd-pkg 18, nextbsd-kernel 18, nextbsd-ci 12, nextbsd 9, nextbsd-userland 5, nextbsd wiki 3, userland wiki 2, nextbsd-ports 1. The old name `nextbsd-kernel-modules` appears in no current file.

**Functional references** (these break or change behaviour if the name is repointed), 19 sites:
- nextbsd `build.sh:161, 166, 625` (fetch URLs; failures are swallowed as WARN)
- nextbsd-kernel `build.yml:598` (download, `|| true`) and `:892` (dispatch target)
- nextbsd-pkg `build.yml:66, 71, 79` (download, `|| true`)
- nextbsd-userland `build-arch.yml:197, 202` (`|| true`)
- kernel-extensions `build.yml:224` (dead release step)
- nextbsd-kernel `.claude/skills/linuxkpi-changes/SKILL.md:80` (`gh workflow run ... --repo`)
- nextbsd-ci `manifest/gen-arms.tcl:153`, `selftest/mock-guest.tcl:49`, plus the owner column in `manifest/markers.tsv` (7 rows: CAFFEINATE, EM-AUTOLOAD, IOCATALOGUE, IOKIT-LOOKUP, IOKITNOTIFY, IOREG, KEXTD-LOAD) and `tests/overlay-kext.tsv` (3 rows)

**Issue/PR text** [V: `gh search issues --owner nextbsd --include-prs`]: 124 issues/PRs mention `nextbsd-kernel-extensions` (nextbsd 39, kernel 33, kernel-extensions 26, ci 10, pkg 9, userland 5, overlays 2), and 125 mention the old name `nextbsd-kernel-modules`.

**Commit messages** [V: `gh search commits`]: 53 mention the current name and 93 the old name.

Short refs most at risk: `nextbsd-kernel-extensions#51` appears 47 times in code and `#66` 10 times. The code also cites `#185` 5 times, but that issue does not exist (the repo's highest number is 92), so those 5 refs already dangle [V].

The repo itself has 16 issues and 75 PRs, numbered up to 92 [V].

---

## 2. Build time

### 2.1 Per-job, nextbsd-kernel-extensions [V: `gh api .../runs/<id>/jobs`]

| Run | Event | modules amd64 | modules arm64 | drm-kmod amd64 | drm-kmod arm64 | nvidia | kext-image | kext-boot | publish | Wall |
|---|---|---|---|---|---|---|---|---|---|---|
| 39594045839 | dispatch | 21.5 | 15.4 | 7.3 | 5.4 | 3.1 | — | — | 6.1 | 27.6 |
| 39246358167 | dispatch | 21.8 | 13.1 | 6.0 | 5.2 | 3.0 | — | — | 8.7 | 30.6 |
| 38727271006 | dispatch | 17.1 | 9.7 | 7.5 | 4.4 | 3.0 | — | — | 6.0 | 23.3 |
| 38259771998 | dispatch | 18.7 | 14.0 | 5.4 | 5.7 | 3.2 | — | — | 4.4 | 23.2 |
| 37354430042 | PR | 21.0 | 14.2 | 4.0 | 3.0 | 3.0 | 1.6/1.7 | 1.5/1.8 | — | 21.1 |
| 37252677512 | PR | 15.9 | 12.8 | 7.3 | 5.4 | 3.0 | 1.6/1.6 | 0.9/1.5 | — | 16.0 |

Step breakdown, run 39594045839 [V]: `modules amd64` spends 14.9 min in Build modules and **5.4 min in Upload modules artifact**. `modules arm64` spends 11.9 and 2.2. In `publish`, Download all artifacts takes 1.1 min and Package per-arch assets takes **3.2 min**, almost all of it re-tarring the module trees. The kext wrap steps take 0.3-0.4 min each.

The `modules` artifact uploads all of `/usr/obj/**/modules/` [V: `build.yml:213-214`]. For amd64 that is 856 `.ko` (125.6 MB), 856 `.ko.debug` (473.5 MB), 4494 `.o` (724.4 MB) and 1318 MB of other files [V: streamed listing of `nextbsd-modules-amd64.tar.gz`]. Only about 5% of it is shippable `.ko`.

Critical path: `modules amd64` (~20 min) → `publish` (~6 min). The graphics path (`drm-kmod` → `nvidia` → `kext-image` → `kext-boot`) is about 10-14 min. **A graphics-only PR waits about 7-10 extra wall-clock minutes, and spends about 30-37 runner-minutes, on a module build that is irrelevant to it.**

### 2.2 nextbsd-kernel [V]

| Run | Event | kernel amd64 | kernel arm64 | smoke amd64 | smoke arm64 | publish | Wall |
|---|---|---|---|---|---|---|---|
| 40003589456 | push main | 4.5 (build 2.6) | 10.1 (3.9 + RPI5 3.8) | — | — | 3.4 | 13.6 |
| 40001345782 | PR | 8.9 (build 5.0) | 11.0 | 4.8 | 1.9 | — | 15.8 |
| 39977831723 | PR | 8.6 | 10.7 | 12.8 (9.2 apt install) | 1.9 | — | 23.6 |

### 2.3 Repeated or avoidable work [V for the facts, I for the estimates]

1. The full module tree is rebuilt on every kext push/PR, even when only `graphics/**` changed. The path filters are shared by all jobs.
2. 1.4 GB of `.o`, `.debug` and `.ko` is uploaded and re-tarred on every run, then published with no consumer. Uploading only `*.ko` saves about 7-8 min of the critical path [I].
3. The kernel obj tree (255-363 MB) is downloaded and the full patch series re-applied three times per run (`modules`, `drm-kmod`, `nvidia`).
4. linux-firmware is sparse-cloned twice in `publish` (iwlwifi and the GPU set), at the same `FW_TAG=20260519`. The firmware rarely changes and is a candidate for `actions/cache` keyed on `FW_TAG` [I].
5. Kernel PRs build twice because of the branch push plus `pull_request`.
6. Nothing reuses the previous module build when the kernel didn't change. Under the recommended design this question disappears: modules build only when the kernel builds.

---

## 3. Options

> **Superseded (2026-11-01): see [nextbsd-kernel#376](https://github.com/nextbsd/nextbsd-kernel/issues/376).** Kexts are no longer tied to one exact kernel build. `KERNEL-BUILD-ID` now holds the kernel ABI version, `27.0`, not a commit/run/attempt build stamp. Each kext's `Info.plist` carries `NBSDKernelABIVersion` = `27.0` (plus the legacy `NBSDKernelBuildID`), and `kextload`/`kextd` check it against the running kernel's `kern.osrelease` (27.0.0). The ABI version is bumped by hand (27.1.0, ...) when a kernel change needs kexts rebuilt. The exact kernel build is in `kern.version` (`root:nextbsd-kernel-<shortsha>~<attempt>/RELEASE_<ARCH>`). The text below is kept as written.

Common requirements for every option:
- **(R1) Lockstep:** each kext set must record the exact kernel build it was compiled against, and consumers must refuse a mismatch (nextbsd-pkg#12, kernel-extensions#46). Proposed stamp: a `KERNEL-BUILD-ID` file in each tarball holding the nextbsd-kernel SHA and the `RELEASE` timestamp from `newvers.sh`. [I] An Info.plist key such as `NBKernelBuildID` could carry it per bundle.
- **(R2) Same source tree:** out-of-tree builds must prepare `/usr/src` exactly as the kernel did. Proposal: factor the kernel job's source preparation (patches, src-overlay, rebrand, Linuxulator, COMPAT_MACH) into `ci/prepare-src.sh` in nextbsd-kernel, and have consumers run it **at the pinned SHA**. A Darwin-flavoured alternative is for the kernel to publish a `kernel-sdk-<arch>.tar.gz` (patched `sys/` headers plus `opt_*.h` plus the build id), analogous to Kernel.framework/KDK, and have out-of-tree builds use only that.
- **(R3) Dispatch on every kernel main publish**, not only on toolchain bumps, with payload `{sha, run_id, fbsd_sha, build_id}`. The receiver checks out the patches at `sha` and fails if the downloaded obj's build id differs (the continuous-overwrite race).

### (a) Split into two repos; the FreeBSD-kext repo gets a NEW name

Rename `nextbsd-kernel-extensions` to e.g. `nextbsd-kms-graphics` (redirect keeps working) and create, say, `nextbsd-freebsd-kexts` for the #179 conversion.

- Pros: no redirect breakage; graphics PRs stop paying for the module build; clear ownership; independent release cadence.
- Cons: three repos now need lockstep with the kernel (kernel, FreeBSD-kext, graphics), so R1-R3 must be done twice. The FreeBSD-kext repo still downloads the obj and re-prepares the source, keeping the R2 drift risk. One more `continuous` release and one more dispatch hop add a further skew window. Adds a third repo to nextbsd-ci's owner map.
- Migration checklist:
  1. Rename the repo; update the 19 functional sites (optional while the redirect lives, but do it anyway).
  2. Create the new repo; move the `modules` job, `ko2kext.sh`, `gen-iwlwifi`/`gen-em` and `check-kext-symbols.py` (shared, so copy or vendor it).
  3. Kernel dispatch goes to both repos.
  4. pkg: second download plus second package.
  5. nextbsd `build.sh` and the userland lane get a second fetch.
  6. Transfer FreeBSD-kext issues with `gh issue transfer`, which works within the org and leaves a redirect from the old issue URL. PRs cannot be transferred.
  7. The new repo starts its own `continuous`. Release history stays where it is: only `continuous` exists, no versioned tags.

### (b) Split; the FreeBSD-kext repo reuses `nextbsd-kernel-extensions`

- Everything in (a), plus: **creating a repo at the old name kills the redirect.** That repoints:
  - the 19 functional sites, which would silently fetch from the wrong repo. Every one of them is `|| true` or WARN, so images and packages would quietly ship **without graphics kexts** [V: `build.sh:162`, pkg `build.yml:67/72/80`, userland `:198/203`, kernel `:599`];
  - 113 non-self lines in other repos' files;
  - text in 124 issues/PRs and 53 commits mentioning `nextbsd-kernel-extensions#N`, including 47 code refs to `#51` and 10 to `#66`, which would resolve to unrelated issues in the new repo.
- [I] Links using the even older `nextbsd-kernel-modules` name (125 issues/PRs, 93 commits) most likely keep redirecting to the renamed graphics repo, because that redirect is tied to the original repo. GitHub does not document this two-hop case, so test it before relying on it.
- Verdict: **don't.** The only benefit is a nicer name, and the cost is silent breakage plus permanently ambiguous history.

### (c) One repo, two independent workflows

`kexts-freebsd.yml` (on `kernel-updated`, plus paths `tools/ko2kext*`, `kexts.tsv`) and `kexts-graphics.yml` (on `kernel-updated`, plus paths `graphics/**`, `tools/gen-*`, `tools/nvidia-*`), each with its own publish to the same `continuous` tag.

- Pros: no repo surgery and no redirect issue. Graphics PRs stop building the module tree, saving 7-10 wall-clock minutes per PR. Cheapest change.
- Cons: two publishers writing one release race unless they use distinct asset names and a `concurrency:` group. Kernel skew remains (an obj and patch handoff through the `continuous` release), so R1-R3 still apply. Mixed issue tracker.
- Checklist: split `build.yml`; add `concurrency: kext-publish`; give each workflow its own asset names; adapt pkg to the extra asset(s).

### (d) Build the in-tree modules inside nextbsd-kernel (recommended, as "d+")

A new job `modules` with `needs: kernel` and a two-arch matrix. It takes the **same run's** `kernel-obj-<arch>` artifact (already uploaded at `build.yml:520-526`, about 0.3-1 min to download), runs the same `ci/prepare-src.sh`, then `buildkernel NO_KERNEL=yes`, then the generic wrap loop (section 5), then uploads only the kexts. `publish` becomes `needs: [kernel, modules]` and publishes kernel and kexts atomically, with one build id.

- **Lockstep:** exact by construction for the in-tree set: same run, same SHA, same prepared tree. kernel-extensions#46 and nextbsd-pkg#12 are fixed for these kexts. Graphics still needs R1-R3, but now against a single upstream.
- **Kernel CI cost** [I, from measured job times]:
  - PR: `smoke-test` and `modules` both `needs: kernel`, so they run in parallel and **the smoke test is not delayed**. PR wall-clock goes from about 16-24 min to about 25-27 min (kernel arm64 ~11 plus modules ~13-16), but only if the run waits for `modules` to report. The smoke verdict arrives at the same time as today.
  - Main push: wall-clock grows from about 14 min to about 28-32 min, because publish now waits for modules. Runner time grows by about 30-37 min per run (both arches).
  - Runner limits: the org plan is `free` [V: `gh api orgs/nextbsd`] and the repos are public, so standard runners are unmetered. The concurrency cap of 20 jobs per org is what matters: a kernel PR goes from 4 to 6 concurrent jobs, or 9 if the branch-push duplicate keeps running. **Restrict `push` to `branches: [main]` in the same change**; it removes the duplicate run and more than pays for the new jobs. Add `concurrency: {group: kernel-${{ github.ref }}, cancel-in-progress: true}` for PR refs.
  - Disk: the obj tarball plus the modules build already fit on the stock runner today (the kext repo does exactly this).
- **Downstream asset changes:**
  - kernel `continuous` gains `nextbsd-kexts-<arch>.tar.gz` (in-tree set, about 60-90 MB uncompressed for 343 kexts [I: 125.6 MB for all 856 `.ko`]) and `KERNEL-BUILD-ID`.
  - Optionally, `kernel-modules-debug-<arch>.tar.gz` (`.ko.debug`, about 470 MB) as a separate asset that nothing consumes by default.
  - kernel-extensions drops `nextbsd-modules-*`, `intelwifi-kext`, `intelethernet-kext`, `graphics-kexts.tar.gz` (legacy).
  - IntelWiFi moves into the in-tree loop. IntelEthernet disappears once `device em` returns.
  - Consumers that must add a kernel-repo fetch for the kext tarball: pkg `build.yml`, nextbsd `build.sh`, userland `build-arch.yml`, kernel PR lane (`build.yml:598`), and the kext lane in the graphics repo.
- Pros: no new repo; zero handoff skew; the R2 drift goes away for the in-tree set; graphics repo PRs get about 2× faster.
- Cons: kernel main runs take about twice as long; the kernel workflow grows (mitigated by moving the wrap logic to `ci/` scripts plus `kexts.tsv`); kernel PR authors see more red when a module breaks. That is the point: today a kernel PR can break modules unseen (`config/NEXTBSD:135-140` records exactly that).
- Migration checklist:
  1. `ci/prepare-src.sh` in nextbsd-kernel; switch the kernel job to it (no behaviour change).
  2. Port `ko2kext.sh`, `check-kext-symbols.py`, the generic PNP personality generator and `kexts.tsv` into `nextbsd-kernel/ci/kexts/`.
  3. Add the `modules` job (PR plus main), then `publish needs: [kernel, modules]` plus `KERNEL-BUILD-ID`.
  4. Kernel `push` limited to main; `concurrency`.
  5. The dispatch to the graphics repo fires on **every** main publish with `{sha, run_id, fbsd_sha, build_id}`.
  6. Graphics repo: delete the `modules` job and the IntelWiFi/IntelEthernet steps; check out patches at `payload.sha`; use `ci/prepare-src.sh`; stamp and verify the build id.
  7. pkg: new download, manifest-driven split (section 4), and the #12 gate comparing build ids across all kext assets and `nextbsd-kernel-*`.
  8. nextbsd `build.sh`, userland lane, kernel PR lane: fetch the kexts from nextbsd-kernel.
  9. em: drop `nodevice em` (`config/NEXTBSD:27`); retire the EM-AUTOLOAD marker or make it moot (`nextbsd-ci/manifest/markers.tsv:34`, userland `overlay/usr/tests/nextbsd-iokit/run.sh:188-210`); remove `gen-em-personalities.sh`.
  10. Prune the legacy and unused assets from the kext `continuous` release.
  11. Update the wiki pages (`Project-Repositories.md:25`, `Contributing.md:97`, `Hardware-Support.md:211`) and the pkg README.

### (e) Maintainer's added option: category repos (at most 3) plus finer packages

**Repos by source and pace:** (1) in-tree FreeBSD kexts, (2) drm-kmod graphics, (3) NVIDIA.
- (1) belongs in nextbsd-kernel, per (d) and the analysis in section 6.
- (2) and (3) share the drm-kmod build: `nvidia-build needs: drm-kmod` because nvidia-drm's conftest inspects the built `drm.ko` (`build.yml:2009-2011`). A separate NVIDIA repo would have to rebuild or download drm-kmod output, which is one more handoff and one more lockstep point.
- Recommendation: NVIDIA becomes a **separate workflow in the graphics repo** (consuming the drm-kmod output of the same `kernel-updated` run, or rebuilding drm-kmod itself, which takes 4-7 min). Promote it to its own repo only once several driver branches (595 plus legacy 580/470) each need their own matrix and release pace, or once licensing makes separation desirable. That gives **2 repos now, 3 at most**.

**Packages by what a user installs.** Firmware is real today [V: streamed asset listings, uncompressed]:

| Bundle | code | firmware |
|---|---|---|
| IntelWiFi.kext | 1.5 MB | **266.4 MB** |
| AMDGraphics.kext | 14.1 MB | **108.0 MB** |
| NVIDIAGraphics595.kext (GSP) | 0.2 MB | **98.2 MB** |
| IntelGraphics.kext | 3.9 MB | 27.0 MB |
| RadeonGraphics.kext | 2.3 MB | 6.8 MB |
| NVIDIACore595.kext | 101.2 MB | — |
| NVIDIA595.bundle (userland) | 329.5 MB | — |
| rest of amd64 graphics stack | ~1.5 MB | — |
| arm64 graphics stack | 1.8 MB | — |

On amd64 that is about 506 MB of firmware against about 125 MB of kext code, plus 330 MB of NVIDIA userland. A VM needs about 2 MB of it (Bochs/VirtIO/VBox plus the drm core).

Suggested package set (6 kext-related, all pulled in by `NextBSD-everything`):
- `NextBSD-kexts`: in-tree, exact-version dependency on `NextBSD-kernel`.
- `NextBSD-kexts-graphics`: drm core plus all GPU kexts; depends on `NextBSD-kexts` (linuxkpi etc.).
- `NextBSD-kexts-nvidia`: kexts plus GSP firmware plus the userland bundle. The firmware stays inside this package because it is useless without it and carries the NVIDIA license. Depends on `-graphics`.
- `NextBSD-firmware-wifi`: iwlwifi, 266 MB.
- `NextBSD-firmware-gpu`: i915, amdgpu and radeon, 142 MB. Optionally split per vendor later.

Where the split stops paying [I]:
- `-net/-storage/-fs` sub-packages of the in-tree set are **not worth it**. The whole in-tree `.ko` set is 125.6 MB uncompressed for 856 modules, and most of it is small. Splitting multiplies the dependency edges (iflib, wlan, linuxkpi, crypto) and the install-test matrix for a few tens of MB.
- Per-vendor firmware beyond wifi versus GPU only pays if images for specific hardware become a goal.

**What nextbsd-pkg needs for (e):**
- Replace the single `*kext*.tar.gz` stage (`build.sh:78-84`) with a manifest `manifests/kexts.tsv` (`bundle → package`, `firmware → package`), and stage each package from it. `mkpkg` already takes an arbitrary stage dir, so this is easy.
- **Firmware lives inside the bundle** (`Contents/Resources/firmware`), so a firmware package installs files into a directory owned by another package. pkg(8) allows shared directories. `check-ownership.sh` needs the firmware paths allowlisted, and the kext auth fix-up (root:wheel, go-w, `build.sh:86-88`) must run per stage.
- Two alternatives:
  - Have the producers ship firmware as separate tarballs (`firmware-iwlwifi.tar.gz` etc., with bundle-relative paths). This is cleaner, and it lets firmware be built only when `FW_TAG` changes.
  - Move firmware out of the bundle to a `firmware_path` directory. That departs from Apple's in-bundle layout, so prefer keeping it in the bundle per "follow Darwin patterns".
- **Lockstep across packages is automatic inside one pkg run**: one `VER` for everything, and deps pinned to `VER` (`build.sh:22, 47-48`). The real gate is upstream: before packaging, compare the `KERNEL-BUILD-ID` of every kext asset with the kernel asset (#12). Under (d) the in-tree set always matches; the graphics and NVIDIA sets can lag and must be refused or held back.
- Update `NextBSD-everything` deps (`:145-157`), `install-test.sh:58-60` and `check-ownership.sh:15`.

---

## 4. The 343-module question: is it too much for the kext workflow?

Context from the maintainer's catalog: 474 modules, of which 343 are kext candidates and 131 are already built in. Today's amd64 build produces 856 `.ko` files, which includes helpers and sub-modules [V].

**Wrap time** [V, measured locally]: `ko2kext.sh` is pure `cp`/heredoc. 343 invocations on a 600 KB dummy `.ko` with `-l` and `-p` took **6.6 s** in total (macOS laptop). The CI cost is dominated by:
- personality generation: a generic `MODULE_PNP_INFO` reader parses the `modmetadata_set`/PNP linker-set entries from each `.ko` (about 0.1-0.3 s each with a stdlib ELF reader like `check-kext-symbols.py`, so about 1-2 min total) [I];
- `check-kext-symbols.py` over the whole set ("a few hundred ms" by its own docstring per set; about 1 min for 343) [I];
- firmware copies: linux-firmware sparse clone 0.3-0.4 min today [V], cacheable.

**Total extra time: about 2-4 min on top of the module build that already happens.** [I]

**Artifact and release size:**
- in-tree kexts: about 60-90 MB uncompressed for 343 (125.6 MB for all 856), about 25-40 MB compressed [I];
- if the firmware bundled today stays with them: plus 266 MB (iwlwifi);
- versus **787 + 655 MB published today** for `nextbsd-modules-*`.

So publishing 343 kexts instead of the raw obj tree makes the release about 10× **smaller**.

**What doesn't scale in today's `build.yml` (2285 lines)** [V]:
- 11 hand-written `ko2kext.sh` call sites and 33 references to 9 per-driver `gen-*-personalities.sh` scripts (73-171 lines each);
- the `drm-kmod` job alone is 1321 lines;
- per-kext `if: matrix.target == 'amd64'` steps (`:162-209`);
- per-kext publish steps (`:1849-1885`).

At 343 kexts this approach is untenable.

**Data-driven alternative:**
- one `kexts.tsv` row per kext, with columns `ko | BundleName | bundle-id | arch(es) | package | firmware-spec | personalities: pnp|none|<script> | extra deps`;
- one generic loop doing find `.ko` → derive `OSBundleLibraries` from `MODULE_DEPEND` metadata → personalities from `MODULE_PNP_INFO` (custom script only for the exceptions, e.g. e1000's symbolic ids, or drivers without PNP info) → `ko2kext.sh` → `check-kext-symbols.py` over the full set;
- the loop fails if a `kexts.tsv` row has no `.ko`, which plays the role `REQUIRED_KOS` has today.

The per-driver graphics generators stay in the graphics repo, where they are a bounded set.

**kext-boot scaling** [I]:
- Booting 343 kexts individually is impossible. Use tiers:
  1. **Static, all 343, every run:** symbol closure against kernel plus set (exists today), Info.plist lint, the dependency graph resolves with no cycles, and every PNP-capable driver has non-empty personalities.
  2. **One "everything installed" boot per arch:** all kexts in `/System/Library/Extensions`. Assert that kextd builds its cache, there is no panic, and the shell is reachable. This catches personality mismatches that autoload the wrong driver.
  3. **Device-zoo autoload asserts** for what qemu can present: e1000/em (if still a kext), virtio-net/blk/scsi, ahci, nvme, xhci plus usb-storage/hid, intel-hda, plus the existing bochs/virtio-gpu.
  4. **Optional warn-only `kextload`/`kextunload` sweep** in the booted VM over a safe allowlist, to catch load-time KBI failures that are not symbol failures.
- This fits the existing nextbsd-ci harness and marker model (`markers.tsv`). It belongs to whichever repo builds the kexts, so under (d) it becomes a kernel PR lane: the same harness as `smoke-test`, run as a second boot with the kexts laid in.

**Does this change the recommendation?** It strengthens it. The module build already happens. Adding 343 wraps costs minutes, and the data-driven loop is small. What does not work is bolting 343 kexts onto a 2285-line graphics workflow that only reaches the kernel through a stale release handoff.

---

## 5. Maintainer's three explicit questions

1. **One build of the whole in-tree tree, categories only in packaging: yes, that's the right shape.** There is one `buildkernel` pass over one patched tree and one obj. Splitting it would multiply the source prep, the obj download and the lockstep points with no gain in build time, because all categories share the KPI helpers. Packaging is where users' choices live.
2. **Moving it into nextbsd-kernel as a parallel job: recommended.** Costs and changes are in section 3(d):
   - the smoke test is not delayed (both jobs `needs: kernel`);
   - main-run wall-clock goes from about 14 to about 30 min;
   - plus about 30-37 runner-min per run, unmetered on public repos;
   - concurrency stays under the 20-job free-plan cap once the branch-push duplicate is removed;
   - downstream: kexts move to the kernel `continuous` release with a build id; 5 consumers change one fetch each;
   - `nextbsd-kernel-extensions` becomes graphics-only.
   Do **not** fold the modules into the `kernel` job itself (building without `NO_MODULES`). That serialises about 12-15 min in front of the smoke test.
3. **`MODULES_OVERRIDE` subsets per category repo: not worth it.**
   - Each repo pays the fixed overhead: container init (about 0.8 min), obj download (0.3-1 min), patch/prep, and make.py's bootstrap.
   - Shared dependencies (linuxkpi, iflib, wlan, crypto, usb) must either be rebuilt in several repos or become cross-repo kext dependencies with their own lockstep.
   - Every subset is another place for kernel drift, the same problem as #46, multiplied by the number of repos.
   - The one legitimate use is inside the single build: restricting `MODULES_OVERRIDE` to the shipped 343 plus their dependencies could trim the amd64 build somewhat [I]. Treat it as an optimisation, never as a split.

---

## 6. Recommendation and ordered migration

**Option (d+), with (c)-style workflow separation inside the graphics repo and the (e) package split.**

Repos:
- `nextbsd-kernel` builds kernel plus in-tree kexts in one run;
- `nextbsd-kernel-extensions` builds drm-kmod and NVIDIA in two workflows. It can optionally be renamed (e.g. `nextbsd-graphics-kexts`), relying on the redirect, and its old name is never recreated.
- No new repo.

Order (each step is a separate PR, gated by CI as-is; agents never merge):
1. **Lockstep fixes first.**
   - kernel: dispatch `kernel-updated` on every main publish with `{sha, run_id, fbsd_sha}`;
   - limit `push` to main; add `concurrency`;
   - kext repo: check out patches at `payload.sha`;
   - stamp `KERNEL-BUILD-ID` into every kext tarball.
   - This fixes most of #46 now, on the current layout.
2. Kernel: extract `ci/prepare-src.sh`. The kext repo uses it at the pinned SHA, which ends the src-overlay drift.
3. Kext repo: stop uploading and publishing `.o`/`.debug`/`nextbsd-modules-*`; prune `graphics-kexts.tar.gz` (legacy) from the release and its three consumers. This cuts about 7-8 min from the critical path and fixes the stale-overlay bug.
4. Kernel: add the `modules` job plus `ci/kexts/kexts.tsv` and the generic wrap loop, PR-only and non-publishing at first. Start with the existing IntelWiFi and if_em pair to prove parity.
5. Kernel: `publish needs: [kernel, modules]`; publish `nextbsd-kexts-<arch>.tar.gz` plus the build id.
6. Switch consumers (pkg, nextbsd `build.sh`, userland lane, kernel PR lane, graphics kext lane) to the kernel-hosted kexts.
7. Kext repo: delete the `modules` job and the IntelWiFi/IntelEthernet steps; split into `graphics.yml` and `nvidia.yml`; trim the path filters.
8. em back in the kernel (`config/NEXTBSD`), retire IntelEthernet and the EM-AUTOLOAD marker.
9. pkg: manifest-driven packages (`NextBSD-kexts`, `-graphics`, `-nvidia`, `NextBSD-firmware-wifi`, `-gpu`) plus the #12 build-id gate. The maintainer runs pkg manually.
10. Grow `kexts.tsv` toward the 343 (with nextbsd#179), adding the static checks and the tiered boot coverage from section 4.
11. Optional cosmetic rename of the graphics repo; update docs and wikis.

**Risks:**
- Kernel main runs take about twice as long (about 30 min). A module break now blocks the kernel `continuous` publish. Intended, but it changes the kernel developers' loop.
- Free-plan concurrency (20 jobs) under bursts of kernel PRs: mitigated by removing the duplicate branch runs and adding `cancel-in-progress`.
- The graphics and NVIDIA sets remain a cross-repo handoff. The build-id gate makes the skew visible and blocks packaging, but it doesn't prevent it. The image lanes in nextbsd and userland fetch best-effort (`|| true`) and also need the gate, or they will boot mismatched sets as today.
- Firmware split across packages writes into another package's bundle directory: `check-ownership.sh` and kext auth must handle it, or ship firmware as separate tarballs.
- Generic `MODULE_PNP_INFO` personalities for 343 drivers can autoload drivers that were never exercised. The "everything installed" boot is the guard; keep boot-critical drivers built in (the module-inventory audit's call).
- Any future attempt to recreate a repo named `nextbsd-kernel-extensions` (option b) silently breaks 19 functional fetch/dispatch sites, all of which swallow errors.
