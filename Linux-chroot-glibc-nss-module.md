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

- **The glibc glue (`nss_nextbsd.c`, ~300 lines, vendored in `nextbsd-linux-bootstrap`)**
  implementing glibc's NSS module ABI (source name `nextbsd`), each function:
  `dsdb_lock(); dsdb_refresh_*(); rec = dsdb_*_by_*(); dsdb_home(); fill the struct from
  the buffer; dsdb_unlock();`
  and return `enum nss_status`. Symbols glibc dlopens for `libnss_nextbsd.so.2`:
  - passwd: `_nss_nextbsd_getpwuid_r`, `_nss_nextbsd_getpwnam_r`,
    `_nss_nextbsd_getpwent_r`, `_nss_nextbsd_setpwent`, `_nss_nextbsd_endpwent`
  - group: `_nss_nextbsd_getgrgid_r`, `_nss_nextbsd_getgrnam_r`,
    `_nss_nextbsd_getgrent_r`, `_nss_nextbsd_setgrent`, `_nss_nextbsd_endgrent`
  - membership: `_nss_nextbsd_getgrouplist` (via `dsdb_membership`)
- **The portable core** (`plist.c`/`plist.h` + `dsdb.c`/`dsdb.h` + the `dsdb_home()`
  helper) is vendored in the bootstrap too — a copy of `nss_directory_services`' core
  (see the open vendor-whole-vs-share note in *Build + ship*).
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

*Verified end-to-end on the box:* install a compiler in the chroot, build a minimal
`libnss_nextbsd`, point `nsswitch` at it — `getent passwd 5000` resolved **via the
module** (a uid absent from `/etc/passwd`) while `root` still fell through to `files`.
One finding: this base's glibc names the enum values `NSS_STATUS_*` (not the classic
`NSS_*`); the module uses whatever its own `<nss.h>` defines, so it is self-consistent
by construction.

- **Source is owned by `nextbsd-linux-bootstrap`** (vendored there) — **no separate
  `src/` component**: the module is a base-provisioning artifact, not a host component,
  so its source lives with the one thing that builds it. The host clang compiles it into
  the base; nothing is copied into the base except the built `.so`. **It ships no data**
  — at runtime it reads the host's `Users.plist`/`Groups.plist` via the `/Local`+`/Network`
  mounts (the same plists the host uses), so the `.so` is the only artifact.
- **The base needs only its glibc headers at build time**: `apt-get install libc6-dev`
  in the base (the `--sysroot` headers + the `libc.so` linker symlink) → build
  `libnss_nextbsd.so.2` into the base's NSS module dir (Debian `/lib/<multiarch>/`) →
  `apt-get remove --purge libc6-dev`. *A `.so` needs only the headers + `libc.so`; the
  executable-only `crt*`/`-lgcc` bits are not pulled.* *Open: keep `libc6-dev` (headers)
  instead, if we want the base to carry C headers by default.*
- **Integrate**: set the chroot's `/etc/nsswitch.conf` to `passwd/group: nextbsd files`
  (module first; stock `files` fallback for system users ≤999) — mirroring the host's
  `directory_services files`.
- The built `.so` **persists** in the base and is used every boot; (re)built only when
  the bootstrap re-provisions (which wipes + rebuilds the whole base anyway).
- *Considered, rejected:* in-base `gcc` (ships a compiler to the base); a prebuilt
  `.so`/`.deb` from CI (couples the build to the base's glibc version).

## Work breakdown

1. Vendor the **whole** module source into `nextbsd-linux-bootstrap` **as heredocs** in
   the script (both decided): a copy of the portable core (`plist.c`/`dsdb.c` from
   `nss_directory_services`, + the `dsdb_home()` helper) and the glibc glue. The 2nd copy
   of the core carries a "keep in sync with `nss_directory_services`" note.
2. Write the glibc glue (`nss_nextbsd.c`): the `_nss_*` glue + the pack mapping above.
3. Build step (**in the chroot**): `apt-get install` the compiler in the base → build
   `libnss_nextbsd.so.2` **natively** into the base's NSS module dir → set the chroot
   `nsswitch.conf` → `apt-get remove` the compiler (minimal base).
4. `nextbsd-linux-bootstrap` calls the script at the end of `do_provision`.
5. Tests: reuse `dsdb`'s fixture-based unit tests (point at fixture dirs); plus a glibc
   smoke test in the base (`getent passwd <uid>`, `id`) for **both** the `/Local`
   (standalone) and `/Network` (joined) cases.

## Open items

*(Build decisions settled: **vendor the whole core** into the bootstrap, as **heredocs**
in the script.)*

- **Keep vs remove the in-chroot compiler** after the build (remove = minimal base;
  keep = the base is compilable by default).
- **`dscli join` network uids** — confirm the module resolves the `/Network` identity
  (network-assigned uid, home `/Network/Users/<name>`) exactly as the host module does.
- **Plist schema drift** — the module must track the DS plist keys (`username`,
  `realName`, `shell`, `passwordHash`, `uid`, `gid`, `noPassword`; groups
  `groupname`/`gid`/`members`); keep it in lockstep with `libds` (the writer).
