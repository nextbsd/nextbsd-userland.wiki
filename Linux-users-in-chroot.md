# Linux: user-aware chroot (issue #529)

## Summary

Today the single `/compat/linux` root is a **root-owned** Devuan base with no notion
of the NextBSD user, and `/Local` + `/Network` (the directory-service data areas,
#495) are not visible inside it. The goal: a **regular (non-root) user** runs their
AppImage / portable app in the chroot **as themselves** — the same uid/gid, landing in
**their own home**, reaching **their own data** — not as an anonymous root in a bare
base. This is the user-facing half of the Linux/AppImage story (E13, #461).

Three capabilities, delivered together:

1. **Identity inside the chroot** — a **glibc NSS module** resolves the user live
   (uid→name/home/shell), reading the directory-service plists.
2. **Data reachable** — `/Local` (+ `/Network` on joined machines) inside the root, at
   the same paths the user sees on the host.
3. **Non-root entry** — the user enters without `sudo chroot`, in their home.

Status: the **userland is built, validated on the box, and in PR #324** (nextbsd/
nextbsd-userland) — the `nss_nextbsd` module, the `/Local`+`/Network` data mounts
(bootstrap + `launchctl.c`), and the `nextbsd-linux` entry wrapper. The **kernel piece**
is patch **0059** (`unprivileged_chroot`); it is the one still-pending dependency, since
a *regular user* entering needs it (root entry and the module itself already work).
Decisions below are locked unless marked *open*.

## Current state (what we verified in the tree)

| Layer | State | Where |
|---|---|---|
| Single root | `nextbsd-linux-bootstrap` provisions one root-owned Devuan base under `/compat/linux`; `require_root`. No per-user notion. | `nextbsd-userland/overlay/usr/sbin/nextbsd-linux-bootstrap` |
| `chroot(2)` | Requires root by default. NextBSD added `unprivileged_chroot`: a non-root process may chroot **only if** `security.bsd.unprivileged_chroot=1` **and** the process set `PROC_NO_NEW_PRIVS`. Ships at `0`; **0059** flips it to `1`. | `fbsd-src/sys/kern/vfs_syscalls.c:967-994` |
| `chroot(1)` | Already has `-n` (sets no_new_privs, `:167`), `-u/-g/-G` (priv-drop). After chroot it execs `$SHELL -i`; lands in `/` (does **not** cd to `$HOME`). | `fbsd-src/usr.sbin/chroot/chroot.c:110-197` |
| Unprivileged VFS precedent | `0008` ships `vfs.usermount=1`(+RWTUN) so a user can self-mount an AppImage's squashfs payload; `0009` defaults `elf64.fallback_brand` to Linux so static-pie musl AppImages brand correctly. **Both note: launchd is PID 1, no rc.d → `/etc/sysctl.conf` is never read; the kernel default is the only persistent knob.** | `nextbsd-kernel/patches/0008,0009` |
| Directory service / NSS (host) | `nss_directory_services` (FreeBSD libc NSS module) reads `/Local/Library/DirectoryServices/{Users,Groups}.plist` (or `/Network/...` on a joined machine); handles `getpwuid`/`getgrgid` + membership. **No home field** — home is computed `/Local/Users/<name>` (local) or `/Network/Users/<name>` (client). | `nextbsd-userland/src/nss_directory_services/{nss_directory_services,dsdb}.c`; `libds.c` |
| The glibc wall | The chroot runs **glibc**, whose NSS module ABI differs from FreeBSD libc. The host `nss_directory_services.so` **cannot** be dlopen'd into a glibc process — so the chroot needs its **own** glibc NSS module. | design: `pkgdemon.github.io/nextbsd-linux-support-design` §4 |
| Homes | `/Local/Users/<name>` (local, real dir on root UFS) or `/Network/Users/<name>` (client, NFS of the server's `/Local/Users`). `createhomedir` makes just the dir (0755, user-owned). Regular uids **5001–65533**, admin 5000, system ≤999 in master.passwd. | `createhomedir.c:85,176`; `ds.c`; `network-mount` |
| Boot mounts | `launchctl linux_abi_mounts` (as root, once at boot): proc, sys, dev, dev/fd, dev/shm, tmp → `/compat/linux/…`. **Added (PR #324):** `linux_data_mounts` also nullfs-mounts `/Local` + `/Network` (read-write) into the root at boot. | `nextbsd-userland/src/launchd/support/launchctl.c` |
| `/Local`, `/Network` in the root | **Now mounted** (PR #324) — `launchctl.c linux_data_mounts` at boot, and `nextbsd-linux-bootstrap do_data_mounts` at provision; a domain is mounted only when it exists on the host. This is what makes the module see the plists and a user reach their home. | both files |

## Goals

1. A regular user (uid ≥ 5001) runs a command and enters `/compat/linux` **as themselves** (no `sudo`), **in their home**, as their uid/gid.
2. Their data is reachable: `/Local` (and `/Network` on joined machines) inside the chroot, at the same paths.
3. glibc resolves their identity inside the chroot (`getpwuid`/`getgrgid` → name, home, shell).
4. Isolation: a user's (possibly untrusted) app cannot write **other** users' data or system/admin areas.
5. Safe non-root chroot: no privilege escalation.

## Design

### 1. Enter as yourself — no `sudo` (the "modify chroot?" question)

**We do not modify `chroot(1)` or `chroot(2)`.** The mechanism already exists; we
enable it and wrap it.

- **Enable `security.bsd.unprivileged_chroot=1` — decided: a kernel patch (done).**
  Because launchd is PID 1 with no rc.d, `/etc/sysctl.conf` is never read (per
  0008/0009), so the kernel default is the mechanism. `nextbsd-kernel` patch **0059**
  flips the C default `0 → 1`, **kept plain `CTLFLAG_RW`** (upstream; not 0008's
  RWTUN). It is on from boot with no config; an admin who wants it off runs
  `sysctl …=0` at runtime (there is no persistent loader.conf off-switch without
  RWTUN — accepted). *Committed on `529-unprivileged-chroot` (off main); ships via a
  kernel rebuild + rollout.*
  - The safety condition is **no_new_privs** (enforced by `chroot -n`), *not* the flag
    itself: the flag alone would let a non-root process chroot into any dir it can
    traverse, which grants no new file access (chroot is view-confinement, not
    permission-confinement). no_new_privs is what blocks escalation.
- **The wrapper** (a plain, non-setuid userland script, e.g. `nextbsd-linux`):
  ```sh
  exec chroot -n "$(sysctl -n compat.linux.emul_path)" -- "${SHELL:-/bin/zsh}" -l
  ```
  - `-n` sets no_new_privs (the kernel's gate); the process **keeps the caller's uid**
    (no `-u` — the user is already themselves).
  - `-l` (login) makes the shell `cd $HOME` → lands in the home. (If the login shell
    doesn't cd on its own, add an explicit `cd "$HOME"`.)
  - No setuid binary, no `chroot` code change.

### 2. Identity inside the chroot (NSS)

**Decision: skip the generated-`/etc/passwd` v1 — ship a live glibc NSS module.**
glibc can't read the DS plists (the "glibc wall" above), so a module is the mechanism.
Full implementation blueprint: [The `nss_nextbsd` glibc NSS module](Linux-chroot-glibc-nss-module).

- **A new glibc NSS module** (e.g. `libnss_nextbsd.so`, source name `nextbsd`) — a
  **port of the host's `nss_directory_services` to glibc's NSS ABI**. It implements the
  same passwd/group set the host module does: `getpwuid_r`/`getpwnam_r`/`getpwent_r`/
  `setpwent`/`endpwent`, `getgrgid_r`/`getgrnam_r`/`getgrent_r`/`setgrent`/`endgrent`,
  and membership (cf. `nss_directory_services.c:270-304`).
- **Live, with local-vs-network detection mirroring the host** (cf. `dsdb.c:333-389`):
  prefer `/Network/Library/DirectoryServices/{Users,Groups}.plist` if a regular file,
  else `/Local/…`; reparse on inode/mtime change. **Supports both** a standalone
  machine (`/Local`) and a `dscli`-joined client (`/Network`) with one module. Being
  live, there is **no staleness** → no adduser/dsjoin refresh hooks (the v1 burden we
  are skipping).
- **Home mirrors the host**: computed `/Local/Users/<name>` (local) or
  `/Network/Users/<name>` (client) (cf. `dsdb.c:514-518`); reachable inside the chroot
  via the `/Local` / `/Network` mounts (§3). *Open: a cleaner `/home/<name>` is a
  possible later refinement (per-user mount + home rewrite).*
- **Cross-compiled on the host by `nextbsd-linux-bootstrap`, at provision time.** The
  host's `clang` builds it with `--target=…linux --sysroot=/compat/linux` — a Linux
  `.so` against the base's **own** glibc — and drops it in the base; the base receives
  only its glibc headers (`libc6-dev`) at build time, no compiler. The built `.so`
  persists and is used every boot. It sets the chroot's `/etc/nsswitch.conf` to
  `passwd/group: nextbsd files` (module first, stock `files` fallback for system users
  ≤999) — mirroring the host's `directory_services files`. Cross-compile (not in-base
  `gcc`, not a prebuilt CI artifact): builds against the base's own glibc (ABI match,
  survives a bump) without shipping a compiler to the base.

### 3. Data reachable: mount `/Local` + `/Network` (rw)

- **Root, at boot** (a `linux_data_mounts` next to `linux_abi_mounts` in launchctl):
  - `/Local` → `/compat/linux/Local` (nullfs)
  - `/Network` → `/compat/linux/Network` (nullfs of the NFS mount) — **only on joined
    machines**; (re)mount on `dsjoin`, unmount on `dsleave`.
- **rw, not ro** (decided). Isolation comes from **DAC + uid passthrough**, not the
  mount flag: the Linuxulator passes the user's uid through, and each home/area is
  owned by its user, so a user (even with `/Local` rw-mounted) can only write what they
  own. Mounting ro would break "edit my own files"; the ownership boundary already
  provides cross-user isolation.
  - *Residual:* any **world-writable** content under `/Local` (or the already-rw
    `/tmp`, `/dev/shm`) is a cross-user vector — the same exposure as on the host.
    Keep `/Local` content appropriately owned; that's a content-discipline note, not a
    mount-flag one.

### 4. End-to-end: user 5001

1. 5001 runs `nextbsd-linux`.
2. Wrapper: `chroot -n /compat/linux` (no_new_privs; **uid stays 5001**) → exec `zsh -l`.
3. glibc's `nextbsd` NSS module resolves uid 5001 ⇒ name, home `/Local/Users/5001` (live).
4. `zsh -l` cd `$HOME` → `/Local/Users/5001` (present via the `/Local` nullfs mount).
5. The user is **in their home, as themselves**, in the Linux base. Their AppImage
   (static-pie musl → branded Linux by 0009; its squashfs payload self-mounts via
   `vfs.usermount` 0008) runs there.

### 5. Security model

- **no_new_privs** (from `chroot -n`): the chrooted process cannot acquire privilege;
  setuid binaries won't escalate. This is what makes enabling the flag acceptable.
- **chroot = view confinement, not permission confinement:** you can't `cd` above `/`,
  but DAC still governs every file access — you see the same files you could already
  reach, rooted at `/compat/linux`.
- **uid passthrough + ownership** = per-user write isolation in the shared `/Local` tree.
- **Residuals:** `/proc` (linprocfs) is visible (host process list) — same as any
  chroot; the AppImage payload self-mount is the 0008-accepted exposure; both are
  bounded, neither escalates.

## Decisions (status)

1. **Persist `unprivileged_chroot`** — ✅ **kernel patch 0059** (default `0→1`, kept
   `CTLFLAG_RW`). Chosen over a launchd `sysctl -w` boot job. Needs a kernel rebuild
   + rollout to reach users.
2. **Home path in the chroot** — ✅ **mirror the host** (`/Local|/Network/Users/<name>`),
   computed by the NSS module; files are literally there via the mount.
3. **NSS** — ✅ **a live glibc NSS module** built + installed by `nextbsd-linux-users`
   (the separate script the bootstrap calls last; skip the generated-files v1);
   local-vs-network detection mirrors the host.
4. **`/Local`, `/Network`** — ✅ **rw** (DAC isolates); keep content appropriately owned.
5. **`dscli join` network uids** — *open:* confirm the Linuxulator passes
   network-assigned uids through unchanged and the module resolves them (home
   `/Network/Users/<name>`).
6. **Module build/ship** — ✅ **built natively in the base** by `nextbsd-linux-users`
   (`apt-get gcc libc6-dev` in the chroot → build `libnss_nextbsd.so.2` against the
   base's own glibc → remove the compiler; `libc6-dev` stays so it is rebuildable).
   Never depends on a host compiler (the base-only rule, #527), ABI-exact by
   construction. *The chroot `/etc/nsswitch.conf` is the base's (Debian-shipped), not
   nextbsd-overlays'.* (The earlier cross-compile-on-host draft was dropped: its link
   pulled `crt*`/`-lgcc` the base sysroot lacked — a cross-only artifact the native
   build avoids.)

## Phased plan

- **Phase 1 — the deliverable (a regular user enters as themselves):**
  - **kernel:** 0059 (`unprivileged_chroot=1`) — *done, pending rebuild/rollout*.
  - **userland:** (a) the `nextbsd` glibc NSS module (built + installed by the
    bootstrap; live; local + network); (b) `linux_data_mounts`: `/Local` (+ `/Network`
    on join/leave) → the root, rw; (c) the `nextbsd-linux` wrapper (`chroot -n … $SHELL -l`).
  - **Deliverable:** a regular user runs `nextbsd-linux` → is in their home, as their
    uid/gid, and runs their app. No `sudo`.
- **Phase 2 — polish:** decide keep-vs-remove `libc6-dev`; joined-machine
  (`/Network`) edge cases; optional `/home/<name>` mapping; optional `chroot(1)`
  auto-cd-to-home nicety.

## Repos / files touched

- **nextbsd-kernel:** `patches/0059-NextBSD-enable-unprivileged-chroot-by-default.patch`
  + `series` entry — **done** (branch `529-unprivileged-chroot`).
- **nextbsd-userland** (PR #324):
  - `overlay/usr/sbin/nextbsd-linux-users` (new) — **owns the glibc NSS module source**
    (vendored as heredocs): builds it **natively in the base** (apt-get gcc, then remove),
    sets the base `nsswitch.conf`. Called last by the bootstrap.
  - `overlay/usr/sbin/nextbsd-linux-bootstrap` (modified) — calls `nextbsd-linux-users`
    at the end of `do_provision`; adds the `/Local` + `/Network` data mounts
    (`do_data_mounts`).
  - `overlay/usr/local/bin/nextbsd-linux` (new) — the non-setuid entry wrapper
    (`chroot -n … $SHELL -l`, home resolved via the module).
  - `src/launchd/support/launchctl.c` (modified) — `linux_data_mounts` mounts `/Local` +
    `/Network` at boot.
  - The module ships no data (reads the host's plists via the mounts).
- **fbsd-src:** none — `chroot(1) -n` and the `unprivileged_chroot` sysctl already
  exist; the enablement is the out-of-tree 0059.

## Related tickets

- **#530** (`/dev/ptmx`): the merged kernel fix that makes *new ptys* work in the
  chroot — needed for interactive apps / `zpty`. Adjacent; not a blocker for Phase 1
  (a non-pty AppImage runs without it).
- **#528** (apt-cache mount): the generic boot data-mount pattern that `/Local` +
  `/Network` follow.
- **#495 / #496** (directory service, `dscli`): the identity source (plists) and the
  join/leave flow the NSS module mirrors (local-vs-network) and that drives the
  `/Network` mount.
- **#461 E13** (Linux & AppImage): the umbrella; `0008` (usermount) + `0009` (brand) +
  this doc = "run an AppImage as yourself in the root."
- **nextbsd-kernel#60**: the usermount patch's tracking context.

## Verification / gates

- A **regular user** (no sudo) runs `nextbsd-linux` → lands in `/Local/Users/<name>`;
  `id` shows their uid/gid; they can read **and write** their own files.
- Inside: `getent passwd <uid>` resolves to the expected name/home/shell **via the
  module** (not a generated file); changing the plist is reflected live.
- **Isolation:** user A cannot write to `/Local/Users/B` or `/Local/Library` (EACCES).
- **AppImage:** a static-pie musl AppImage runs, self-mounts its payload, and (if it
  opens a pty) gets one (post-#530).
- **Joined machine:** after `dsjoin`, a network user (network uid) enters and reaches
  `/Network/Users/<name>`; the module resolves the network identity.
