# The `nss_nextbsd` glibc NSS module (issue #529)

The in-chroot identity provider — the **glibc** port of the host's
`nss_directory_services` (see [Linux: user-aware chroot](Linux-users-in-chroot), §2).
This is what makes a user's uid/gid/home resolve **inside** the `/compat/linux`
(glibc) root.

**Status: implemented and validated.** Landed in `nextbsd-linux-users` (a separate
script `nextbsd-linux-bootstrap` calls last) — nextbsd/nextbsd-userland PR #324.
Built natively in the base, then validated on the box against the real `admin`
(user) plist: `getent passwd admin` resolves via the module
(`admin::5000:5000:Administrator:/Local/Users/admin:/bin/sh`), `getent group admin`
resolves via the module, and `root` (absent from the plist) still falls through to
`files`. Non-root *entry* still awaits the kernel gate (nextbsd-kernel PR #263);
root entry and the module itself work.

The blueprint below is how it was built; where the implementation settled differently
from an earlier draft, that is noted.

## Why a module (and why it's small)

The chroot runs **glibc**, whose NSS module ABI differs from FreeBSD libc — the host's
`nss_directory_services.so` cannot be dlopen'd into a glibc process (the "glibc wall").
So the chroot needs its own glibc NSS module. But it is **not** written from scratch:
the host module is already factored so the heavy lifting is portable.

**The host module is three files + a Makefile** (`nextbsd-userland/src/nss_directory_services/`):

| File | Lines | Role | Portability |
|---|---|---|---|
| `plist.c` / `plist.h` | 565 / 74 | self-contained XML plist parser (the DS plists) | **fully portable** — pure C, stdlib only |
| `dsdb.c` / `dsdb.h` | 667 / 125 | which plist is in use, cached parse, lookups, membership | **portable core** (plain libc, host-testable) — *except* the two `pack` fns (below) |
| `nss_directory_services.c` | 304 | FreeBSD libc NSS glue: `ns_mtab` + `nss_module_register` | **FreeBSD ABI only** — this is what we replace |
| `Makefile` | — | builds one `.so`; **already supports `SYSROOT=`** | reused as the pattern |

The `dsdb` core works on its **own** middle representation — `struct ds_user`
(`name`,`real`,`shell`,`hash`,`uid`,`gid`,`nopass`) and `struct ds_group`
(`name`,`gid`,`members[]`) — and the header states the intent: *"Everything here is
plain libc so it can be unit-tested on any host; the nsswitch glue lives in
nss_directory_services.c."* So we **share the core** and only swap the glue.

### The one gotcha: `struct passwd` layout differs

`dsdb.c`'s two `pack` functions (`dsdb_pack_passwd`, `dsdb_pack_group`) fill the target
`struct passwd`/`struct group`. **FreeBSD and glibc differ:**

| field | FreeBSD `struct passwd` | glibc `struct passwd` |
|---|---|---|
| home | `pw_home` | `pw_dir` |
| change date | `pw_change` | *(absent)* |
| class / comments | `pw_class`, `pw_comments` | *(absent)* |

So `dsdb_pack_passwd` (written against FreeBSD's `<pwd.h>`) will **not** compile
against glibc as-is. We do **not** touch the shared core for this: the glibc glue does
its **own** packing from the portable `ds_user`/`ds_group` (see below), and we factor
the one piece of shared logic — the home computation (`/Local|/Network/Users/<name>`,
`dsdb.c:514-518`) — into a small `dsdb_home()` helper used by both modules.

## The module

- **The glibc glue (`nss_nextbsd.c`, ~350 lines, vendored as a heredoc in
  `nextbsd-linux-users` — the separate script the bootstrap calls, *not* the bootstrap
  itself)** implementing glibc's NSS module ABI (source name `nextbsd`), each function:
  `dsdb_lock(); dsdb_refresh_*(); rec = dsdb_*_by_*(); pack rec into the caller's
  buffer; dsdb_unlock();` and return `enum nss_status`. Symbols glibc dlopens:
  - passwd: `_nss_nextbsd_getpwuid_r`, `_nss_nextbsd_getpwnam_r`,
    `_nss_nextbsd_getpwent_r`, `_nss_nextbsd_setpwent`, `_nss_nextbsd_endpwent`
  - group: `_nss_nextbsd_getgrgid_r`, `_nss_nextbsd_getgrnam_r`,
    `_nss_nextbsd_getgrent_r`, `_nss_nextbsd_setgrent`, `_nss_nextbsd_endgrent`
  - *(membership `getgrouplist` is **not** in the current build — see open items; the
    core `dsdb_membership()` it would call is already present and portable.)*
- **The portable core** (`plist.c`/`plist.h` + `dsdb.c`/`dsdb.h`) is vendored in the
  same script as heredocs — byte-for-byte the `nss_directory_services` core (one line
  differs only to fix a bad `&ps_dummy(ps)` I had introduced; it is `skip_misc(ps)`),
  carrying a "keep in sync" note.
- **Pack mapping** (the glue, per record into glibc's buffer):

  | glibc `struct passwd` | from `ds_user` |
  |---|---|
  | `pw_name` | `u->name` |
  | `pw_passwd` | `u->hash`, or `""` if `nopass`, or `"*"` if unprivileged |
  | `pw_uid` / `pw_gid` | `u->uid` / `u->gid` |
  | `pw_gecos` | `u->real` (realName; `""` if absent) |
  | `pw_dir` | the glue formats `/Local|/Network/Users/<name>` (`dsdb_users_from_network()` picks) — no shared helper |
  | `pw_shell` | `u->shell` |

  `struct group` ← `gr_name`=`g->name`, `gr_passwd`=`"x"`, `gr_gid`=`g->gid`,
  `gr_mem`=`g->members`.

  **Status values:** the glue returns the base's own `enum nss_status` names —
  `NSS_STATUS_SUCCESS/NOTFOUND/UNAVAIL/TRYAGAIN` — **directly, with no compat shim**.
  An earlier draft used an `#ifndef NSS_STATUS_*` fallback, but that cannot work: the
  values are *enumerators*, invisible to the preprocessor, so `#ifndef` always
  misfires and redefines them in terms of the absent classic `NSS_*`. Every glibc
  here is ≥2.31 (excalibur 2.36, the box is trixie/2.41), all of which name them
  `NSS_STATUS_*`, so referencing the header's enumerators directly is correct.
- **Headers needed are public** (`<pwd.h>`, `<grp.h>`, `<nss.h>`, stdlib) — the glue
  fills the struct directly, so it does **not** need glibc's *internal* `libnss.h`;
  `libc6-dev` is sufficient. No glibc source tree.

## Build + ship

**Decision: build natively inside the chroot, via a separate script the bootstrap calls
last.** The base ships no compiler and the bootstrap's base-only rule (nextbsd#527)
forbids a host `/usr/local` one, so the build happens **in the base itself**: a separate
script (`nextbsd-linux-users`) runs at the end of `nextbsd-linux-bootstrap`, and it (1)
writes the vendored module source into the chroot, (2) `apt-get install`s a compiler
**in the chroot**, (3) builds `libnss_nextbsd.so.2` **natively** (the base's own
compiler + the base's own glibc — no `--target`, no host compiler, no `#527` tension,
exactly like the bootstrap's existing `chroot … apt-get`), (4) sets the chroot's
`/etc/nsswitch.conf`, and (5) removes the compiler, leaving a minimal base with just
the `.so`. Most robust form: it never depends on a host compiler, and it is
ABI-exact by construction (built by the base's own toolchain).

*Verified end-to-end on the box* (the real `admin` user, uid/gid 5000, via the `/Local`
mount): the module builds natively, and `getent passwd admin` / `getent passwd 5000`
resolve **through the module** (a uid absent from `/etc/passwd`) to
`admin::5000:5000:Administrator:/Local/Users/admin:/bin/sh`, `getent group admin`
resolves through the module, and `root` (absent from the plist) falls through to
`files`. `nextbsd-linux` (as root) drops into zsh at the resolved home.

- **Source is owned by `nextbsd-linux-users`** (the separate script, as heredocs) —
  **no separate `src/` component**: the module is a base-provisioning artifact, not a
  host component, so its source lives with the one thing that builds it. The **base's
  own gcc** compiles it; nothing is copied into the base except the built `.so`. **It
  ships no data** — at runtime it reads the host's `Users.plist`/`Groups.plist` via the
  `/Local`+`/Network` mounts (the same plists the host uses), so the `.so` is the only
  artifact.
- **The base needs its C headers at build time**: `apt-get install gcc libc6-dev` in the
  base (`gcc` for the driver + `libgcc`, `libc6-dev` for the `<pwd.h>`/`<grp.h>`/`<nss.h>`
  /`<pthread.h>` headers — a bare `gcc` does **not** pull `libc6-dev`) → build
  `libnss_nextbsd.so.2` into the base's NSS module dir (Debian `/lib/<multiarch>/`) + the
  **unversioned** `libnss_nextbsd.so` symlink glibc `dlopen()`s → `apt-get remove
  --purge gcc` + `autoremove`. `libc6-dev` is left in place (it was already there on a
  fuller base; on the minimal one it is a small, deliberate addition that lets the module
  be rebuilt). *A `.so` pulls no executable `crt*`/`-lgcc` bits, so the compiler footprint
  is just gcc + its tool deps, all removed after.*
- **Integrate**: set the chroot's `/etc/nsswitch.conf` to `passwd/group/shadow: nextbsd
  files` (module first; stock `files` fallback for system users ≤999) — mirroring the
  host's `directory_services files`.
- The built `.so` **persists** in the base and is used every boot; (re)built only when
  the bootstrap re-provisions (which wipes + rebuilds the whole base anyway).
- *Considered, rejected:* in-base `gcc` (ships a compiler to the base); a prebuilt
  `.so`/`.deb` from CI (couples the build to the base's glibc version).

## Work breakdown

1. Vendor the **whole** module source into `nextbsd-linux-users` **as heredocs** in the
   separate script: a byte-for-byte copy of the portable core (`plist.c`/`dsdb.c` from
   `nss_directory_services`) + the new glibc glue. The vendored core carries a "keep in
   sync with `nss_directory_services`" note. (The earlier `dsdb_home()` shared-helper idea
   was dropped: the glue formats the home itself, so the host core is untouched.)
2. Write the glibc glue (`nss_nextbsd.c`): the `_nss_*` glue + the pack mapping above.
3. Build step (**in the chroot**): `apt-get install` the compiler in the base → build
   `libnss_nextbsd.so.2` **natively** into the base's NSS module dir → set the chroot
   `nsswitch.conf` → `apt-get remove` the compiler (minimal base).
4. `nextbsd-linux-bootstrap` calls the script at the end of `do_provision`.
5. Tests: reuse `dsdb`'s fixture-based unit tests (point at fixture dirs); plus a glibc
   smoke test in the base (`getent passwd <uid>`, `id`) for **both** the `/Local`
   (standalone) and `/Network` (joined) cases.

## Open items

*Settled: vendor the whole core into `nextbsd-linux-users` as heredocs; build natively
in the base; **remove the compiler after** (leave `libc6-dev`).*

- **`getgrouplist` / membership** — the current build implements the 5 passwd + 5 group
  lookup functions but not `_nss_nextbsd_getgrouplist`; a directory user's *supplementary*
  groups (from the plist `members` lists, via the existing portable `dsdb_membership()`)
  are not exposed. Primary gid is enough for the AppImage use case; add it if group-shared
  file permissions need it.
- **`dscli join` network uids** — confirm the module resolves the `/Network` identity
  (network-assigned uid, home `/Network/Users/<name>`) exactly as the host module does.
- **Plist schema drift** — the module must track the DS plist keys (`username`,
  `realName`, `shell`, `passwordHash`, `uid`, `gid`, `noPassword`; groups
  `groupname`/`gid`/`members`); keep it in lockstep with `libds` (the writer).
