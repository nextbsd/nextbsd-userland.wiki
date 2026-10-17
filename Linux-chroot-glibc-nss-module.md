# The `nss_nextbsd` glibc NSS module (issue #529)

Implementation blueprint for the in-chroot identity provider — the **glibc** port of
the host's `nss_directory_services` (see [Linux: user-aware chroot](Linux-users-in-chroot),
§2). This is what makes a user's uid/gid/home resolve **inside** the `/compat/linux`
(Devuan/glibc) root.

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

- **New file `src/nss_nextbsd/nss_nextbsd.c`** (~300 lines) implementing glibc's NSS
  module ABI (source name `nextbsd`), each function: `dsdb_lock(); dsdb_refresh_*();
  rec = dsdb_*_by_*(); dsdb_home(); fill the struct from the buffer; dsdb_unlock();`
  and return `enum nss_status`. Symbols glibc dlopens for `libnss_nextbsd.so.2`:
  - passwd: `_nss_nextbsd_getpwuid_r`, `_nss_nextbsd_getpwnam_r`,
    `_nss_nextbsd_getpwent_r`, `_nss_nextbsd_setpwent`, `_nss_nextbsd_endpwent`
  - group: `_nss_nextbsd_getgrgid_r`, `_nss_nextbsd_getgrnam_r`,
    `_nss_nextbsd_getgrent_r`, `_nss_nextbsd_setgrent`, `_nss_nextbsd_endgrent`
  - membership: `_nss_nextbsd_getgrouplist` (via `dsdb_membership`)
- **Copy the portable core** (`plist.c`/`plist.h` + `dsdb.c`/`dsdb.h` + the new
  `dsdb_home()` helper) into `src/nss_nextbsd/`.
- **Pack mapping** (the glue, per record into glibc's buffer):

  | glibc `struct passwd` | from `ds_user` |
  |---|---|
  | `pw_name` | `u->name` |
  | `pw_passwd` | `u->hash`, or `""` if `nopass`, or `"*"` if unprivileged |
  | `pw_uid` / `pw_gid` | `u->uid` / `u->gid` |
  | `pw_gecos` | `u->real` (realName; `""` if absent) |
  | `pw_dir` | `dsdb_home(u->name, network)` = `/Local|/Network/Users/<name>` |
  | `pw_shell` | `u->shell` |

  `struct group` ← `gr_name`=`g->name`, `gr_passwd`=`"(nil)"`, `gr_gid`=`g->gid`,
  `gr_mem`=`g->members`. `enum nss_status`: `NSS_SUCCESS`, `NSS_NOTFOUND`,
  `NSS_UNAVAIL` (let `files` answer), `NSS_TRYAGAIN` (buffer too small).
- **Headers needed are public** (`<pwd.h>`, `<grp.h>`, `<nss.h>`, stdlib) — the glue
  fills the struct directly, so it does **not** need glibc's *internal* `libnss.h`;
  `libc6-dev` is sufficient. No glibc source tree.

## Build + ship

**Decision: `nextbsd-linux-bootstrap` builds the module in the base at provision time**
(not a prebuilt artifact). Building against the base's **own** glibc guarantees the ABI
match and decouples us from the base's glibc version (a Devuan excalibur point-release
bump can't stale a CI-built `.so`). It also fits the bootstrap's existing model: it
already `apt-get`s the base, and the persistent apt cache (#528) means the toolchain
`.debs` are fetched once, not per provision.

- **Source**: `nextbsd-userland` ships the module source (`src/nss_nextbsd/`); the
  bootstrap copies it into the base, builds it, then removes the source.
- **Build**: `apt-get install gcc libc6-dev` (public headers only — no glibc source
  tree), `gcc -shared -fPIC nss_nextbsd.c dsdb.c plist.c -o libnss_nextbsd.so.2`,
  install into the base's NSS module dir (Debian `/lib/<multiarch>/`), then
  `apt-get remove --purge gcc libc6-dev && apt-get autoremove` to leave a minimal base.
  *Open: keep the toolchain instead, if we want the base compilable by default.*
- **Integrate**: set the chroot's `/etc/nsswitch.conf` to `passwd/group: nextbsd files`
  (module first; stock `files` fallback for system users ≤999) — mirroring the host's
  `directory_services files`.
- The built `.so` **persists** in the base and is used every boot; it is (re)built only
  when the bootstrap re-provisions (which wipes + rebuilds the whole base anyway).
- *Considered, rejected:* a prebuilt `.so`/`.deb` from CI — right only if the base's
  glibc were pinned, but it couples the build to the base's glibc version.

## Work breakdown

1. Copy `plist.*` + `dsdb.*` into `src/nss_nextbsd/`; add the shared `dsdb_home()`
   helper (and point the FreeBSD module at it too, so both share it).
2. Write `nss_nextbsd.c` (the `_nss_*` glue + glibc pack mapping above).
3. Makefile for the bootstrap's **in-base** build (builds against the base's own glibc;
   no `SYSROOT` / CI needed).
4. Bootstrap: `apt-get` the toolchain → build `libnss_nextbsd.so.2` in-base → install
   it + set the chroot `nsswitch.conf` → remove the toolchain.
5. Tests: reuse `dsdb`'s fixture-based unit tests (point at fixture dirs); plus a glibc
   smoke test in the base (`getent passwd <uid>`, `id`) for **both** the `/Local`
   (standalone) and `/Network` (joined) cases.

## Open items

- **Keep vs remove the toolchain** after the in-base build (remove = minimal base;
  keep = the base is compilable by default).
- **`dscli join` network uids** — confirm the module resolves the `/Network` identity
  (network-assigned uid, home `/Network/Users/<name>`) exactly as the host module does.
- **Plist schema drift** — the module must track the DS plist keys (`username`,
  `realName`, `shell`, `passwordHash`, `uid`, `gid`, `noPassword`; groups
  `groupname`/`gid`/`members`); keep it in lockstep with `libds` (the writer).
