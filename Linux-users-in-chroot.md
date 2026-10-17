# Linux: user-aware chroot (issue #529)

## Summary

Today the single `/compat/linux` root is a **root-owned** Devuan base with no notion
of the NextBSD user, and `/Local` + `/Network` (the directory-service data areas,
#495) are not visible inside it. The goal: a **regular (non-root) user** runs their
AppImage / portable app in the chroot **as themselves** — the same uid/gid, landing in
**their own home**, reaching **their own data** — not as an anonymous root in a bare
base. This is the user-facing half of the Linux/AppImage story (E13, #461).

Three capabilities, delivered together:

1. **Identity inside the chroot** — glibc resolves the user (uid→name/home/shell).
2. **Data reachable** — `/Local` (+ `/Network` on joined machines) inside the root, at
   the same paths the user sees on the host.
3. **Non-root entry** — the user enters without `sudo chroot`, in their home.

## Current state (what we verified in the tree)

| Layer | State | Where |
|---|---|---|
| Single root | `nextbsd-linux-bootstrap` provisions one root-owned Devuan base under `/compat/linux`; `require_root`. No per-user notion. | `nextbsd-userland/overlay/usr/sbin/nextbsd-linux-bootstrap` |
| `chroot(2)` | Requires root by default. NextBSD added `unprivileged_chroot`: a non-root process may chroot **only if** `security.bsd.unprivileged_chroot=1` **and** the process set `PROC_NO_NEW_PRIVS`. Ships at `0`. | `fbsd-src/sys/kern/vfs_syscalls.c:967-994` |
| `chroot(1)` | Already has `-n` (sets no_new_privs, `:167`), `-u/-g/-G` (priv-drop). After chroot it execs `$SHELL -i`; lands in `/` (does **not** cd to `$HOME`). | `fbsd-src/usr.sbin/chroot/chroot.c:110-197` |
| Unprivileged VFS precedent | `0008` ships `vfs.usermount=1`(+RWTUN) so a user can self-mount an AppImage's squashfs payload; `0009` defaults `elf64.fallback_brand` to Linux so static-pie musl AppImages brand correctly. **Both note: launchd is PID 1, no rc.d → `/etc/sysctl.conf` is never read; kernel default / RWTUN is the only persistent knob.** | `nextbsd-kernel/patches/0008,0009` |
| Directory service / NSS | `nss_directory_services` (FreeBSD libc NSS module) reads `/Local/Library/DirectoryServices/{Users,Groups}.plist` (or `/Network/...` on a joined machine); handles `getpwuid`/`getgrgid`. **No home field** — home is computed `/Local/Users/<name>` (local) or `/Network/Users/<name>` (client). | `nextbsd-userland/src/nss_directory_services/{nss_directory_services,dsdb}.c`; `libds.c` |
| The glibc wall | The chroot runs **glibc**, whose NSS module ABI differs from FreeBSD libc. The host `nss_directory_services.so` **cannot** be dlopen'd into a glibc process. | design: `pkgdemon.github.io/nextbsd-linux-support-design` §4 |
| Homes | `/Local/Users/<name>` (local, real dir on root UFS) or `/Network/Users/<name>` (client, NFS of the server's `/Local/Users`). `createhomedir` makes just the dir (0755, user-owned). Regular uids **5001–65533**, admin 5000, system ≤999 in master.passwd. | `createhomedir.c:85,176`; `ds.c`; `network-mount` |
| Boot mounts | `launchctl linux_abi_mounts` (as root, once at boot): proc, sys, dev, dev/fd, dev/shm, tmp → `/compat/linux/…`. Any chrooted process sees them (no per-process mount namespace). | `nextbsd-userland/src/launchd/support/launchctl.c:4148` |
| `/Local`, `/Network` in the root | **Not mounted today** (nothing in the tree does it). | — |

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

- **Enable `security.bsd.unprivileged_chroot=1`.** Because launchd is PID 1 with no
  rc.d, `/etc/sysctl.conf` is never read (per 0008/0009). Two viable persistence routes:
  - **(A, preferred — userland, no kernel rebuild):** a **launchd system boot job** that
    runs `sysctl -w security.bsd.unprivileged_chroot=1` at boot. Fits nextbsd-userland
    and sits next to the existing boot-mount path. Re-applied each boot.
  - **(B — kernel):** a nextbsd-kernel patch mirroring 0008: flip the C default to `1`
    and make it `RWTUN` (admin off-switch via `/boot/loader.conf`). More "baked in", but
    needs a kernel rebuild + rollout.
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
    doesn't cd on its own, add an explicit `cd "$HOME"`; see Phase-1 note.)
  - No setuid binary, no kernel/`chroot` code change.

### 2. Identity inside the chroot (NSS)

- **v1 (do first) — generate `/compat/linux/etc/passwd` + `/etc/group` from the
  directory service.** The Devuan base already ships an `/etc/nsswitch.conf` with
  `passwd: files`, and glibc's stock `files` source reads `/etc/passwd`/`/etc/group` —
  so **no glibc NSS module is needed**; we just populate the files.
  - A helper (e.g. `nextbsd-linux-users`) emits, for each directory-service user,
    `name:x:uid:gid:realName:/Local/Users/name:shell` (or `/Network/Users/name` on a
    client) plus the system users (≤999) and their groups. The **home path mirrors the
    host** (`/Local/Users/<name>`), so it is reachable via the `/Local` mount (§3).
  - **Refresh triggers** (bound the staleness window to "since the last account
    change"): bootstrap (provision) + post-hooks on `adduser` / `deluser` / `dsjoin` /
    `dsleave`.
- **v2 (later) — live.** A glibc NSS module, a per-name nullfs/`<file>` view, or a
  unix-socket bridge to the host's `nss_directory_services`. Removes the staleness
  window entirely (already scoped as the future path in the linux-support design §4).

### 3. Data reachable: mount `/Local` + `/Network`

- **Root, at boot** (a `linux_data_mounts` next to `linux_abi_mounts` in launchctl):
  - `/Local` → `/compat/linux/Local` (nullfs)
  - `/Network` → `/compat/linux/Network` (nullfs of the NFS mount) — **only on joined
    machines**; (re)mount on `dsjoin`, unmount on `dsleave`.
- **rw, not ro.** Isolation comes from **DAC + uid passthrough**, not the mount flag:
  the Linuxulator passes the user's uid through, and each home/area is owned by its
  user, so a user (even with `/Local` rw-mounted) can only write what they own.
  Mounting ro would break "edit my own files"; the ownership boundary already provides
  cross-user isolation.
  - *Residual:* any **world-writable** content under `/Local` (or the already-rw
    `/tmp`, `/dev/shm`) is a cross-user vector — the same exposure as on the host.
    Keep `/Local` content appropriately owned; that's a content-discipline note, not a
    mount-flag one.

### 4. End-to-end: user 5001

1. 5001 runs `nextbsd-linux`.
2. Wrapper: `chroot -n /compat/linux` (no_new_privs; **uid stays 5001**) → exec `zsh -l`.
3. glibc reads the generated `/etc/passwd` → uid 5001 ⇒ name, home `/Local/Users/5001`.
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

## Decisions needed

1. **Persist `unprivileged_chroot`** — (A) launchd boot `sysctl -w` [userland, no
   kernel rebuild] **vs** (B) kernel patch default=1+RWTUN [matches 0008, needs
   rollout]. **Recommend A first**; fall back to B if a launchd `sysctl -w` boot job
   proves awkward.
2. **Home path in the chroot** — mirror the host (`/Local/Users/<name>`: simplest, the
   files are literally there) **vs** a cleaner `/home/<name>` (needs a per-user mount
   + rewriting the generated home). **Recommend mirror for v1.**
3. **NSS v1 vs v2** — do v1 (generated files + refresh hooks) now; schedule v2 (live).
   Confirm the exact refresh hook points (`adduser`/`deluser`/`dsjoin`/`dsleave`).
4. **rw vs ro** for `/Local`, `/Network` — recommend **rw** (DAC isolates). Confirm no
   world-writable content lands in `/Local`.
5. **`dscli join` network uids** — confirm the Linuxulator passes network-assigned uids
   through unchanged and the generated passwd reflects them (home `/Network/Users/<name>`).
6. **Ship location** — `/etc/nsswitch.conf` + `/etc/zshrc` come from **nextbsd-overlays**
   (not in this checkout); confirm where the boot job and the generated in-chroot files
   are staged.

## Phased plan

- **Phase 1 (v1, userland-only):**
  - launchd system boot job: `sysctl -w security.bsd.unprivileged_chroot=1`.
  - launchctl: mount `/Local` → `/compat/linux/Local` (+ `/Network` on join/leave).
  - bootstrap + `adduser`/`deluser`/`dsjoin`/`dsleave` hooks: (re)generate
    `/compat/linux/etc/passwd` + `group` (system ≤999 + DS users, home = host path).
  - `nextbsd-linux` wrapper: `chroot -n … $SHELL -l` (land in home).
  - **Deliverable:** a regular user enters as themselves, in their home, and runs their
    app. No `sudo`, no chroot/kernel change.
- **Phase 2 (v2):** live glibc NSS (module / nullfs / socket bridge); optional
  `/home/<name>` mapping; joined-machine polish; minor `chroot(1)` UX (auto-cd to home)
  if desired.

## Repos / files touched

- **nextbsd-userland:** `launchctl.c` (`linux_data_mounts`); a new launchd system boot
  job (unprivileged_chroot); a `nextbsd-linux` wrapper; a `nextbsd-linux-users`
  generator; `nextbsd-linux-bootstrap` (in-chroot passwd/group + `/Local` mount at
  provision).
- **nextbsd-kernel** (only for option B): an `unprivileged_chroot` default=1+RWTUN
  patch (mirror 0008).
- **fbsd-src:** none — `chroot(1) -n` and the `unprivileged_chroot` sysctl already
  exist; `0008`/`0009` (usermount/brand) already landed for the AppImage side.

## Related tickets

- **#530** (`/dev/ptmx`): the merged kernel fix that makes *new ptys* work in the
  chroot — needed for interactive apps / `zpty`. Adjacent; not a blocker for Phase 1
  (a non-pty AppImage runs without it).
- **#528** (apt-cache mount): the generic boot data-mount pattern that `/Local` +
  `/Network` follow.
- **#495 / #496** (directory service, `dscli`): the identity source (plists) and the
  join/leave flow that drive the passwd regen + the `/Network` mount.
- **#461 E13** (Linux & AppImage): the umbrella; `0008` (usermount) + `0009` (brand) +
  this doc = "run an AppImage as yourself in the root."
- **nextbsd-kernel#60**: the usermount patch's tracking context.

## Verification / gates

- A **regular user** (no sudo) runs `nextbsd-linux` → lands in `/Local/Users/<name>`;
  `id` shows their uid/gid; they can read **and write** their own files.
- Inside: `getent passwd <uid>` resolves to the expected name/home/shell.
- **Isolation:** user A cannot write to `/Local/Users/B` or `/Local/Library` (EACCES).
- **AppImage:** a static-pie musl AppImage runs, self-mounts its payload, and (if it
  opens a pty) gets one (post-#530).
- **Joined machine:** after `dsjoin`, a network user (network uid) enters and reaches
  `/Network/Users/<name>`.
