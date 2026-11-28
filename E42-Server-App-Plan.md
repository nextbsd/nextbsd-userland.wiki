# E42: Server.app — plan

Epic: [nextbsd/nextbsd#654](https://github.com/nextbsd/nextbsd/issues/654). App repo: [nextbsd/apps-server](https://github.com/nextbsd/apps-server) (BSD-2-Clause).

**Status: plan, 2026-11-28. Tickets not filed yet.** The design decisions are recorded on the epic ([icon](https://github.com/nextbsd/nextbsd/issues/654), [jails need wired Ethernet](https://github.com/nextbsd/nextbsd/issues/654#issuecomment-7231201657), [everything else](https://github.com/nextbsd/nextbsd/issues/654#issuecomment-7231301419)). This page turns them into pieces of work.

## Goal

**Server makes a NextBSD computer manageable by people who have never used a shell.** That means this computer and every other NextBSD computer on the network, from one window, with nothing to type except, at most, root's password once per computer.

- **Nothing to add.** The sidebar is This computer, then every NextBSD computer Bonjour finds.
- **One sign-in rule.** Always root, never a user name. A password is asked for only when root has one and Server's key isn't on that computer yet.
- **Choices made for people.** One base system for jails, thin jails only, DHCP and `name.local` for every jail, pools rather than datasets. Internals appear only under Advanced.
- **Everything Server does is also a command.** `serveradmin` on each computer answers in JSON and does the work. Server is a front end to it, and Terminal users get the same tool.

## The three layers

```
 Server.app (apps-server, GNUstep)          on the computer you sit at
   │  this computer: Mach ──────────────────┐
   │  other computers: ssh root@name.local  │
   ▼                                        ▼
 serveradmin (nextbsd-userland)   ──Mach──► SettingsHelper (nextbsd-userland)
   reads: JSON, no privilege                  typed operations, rights, PAM
   changes: through SettingsHelper            zfs · bectl · pkg · jail · ds* · launchctl
```

1. **Server.app**, in [nextbsd/apps-server](https://github.com/nextbsd/apps-server): a GNUstep app in `/System/Applications`, built and shipped like the other `apps-*` repos through nextbsd-desktop. It never runs a privileged command itself.
2. **`serveradmin`**, a new command in nextbsd-userland (`src/serveradmin`), in base on **every** NextBSD install, Desktop and Server.
   - `serveradmin status --json`, `serveradmin pool …`, `serveradmin jail …`, and so on.
   - Reads (status, lists) need no privilege.
   - Changes are made by calling SettingsHelper's typed operations, never by running commands itself. So a change made over SSH and one made locally go through the same code and the same checks.
   - Over SSH it runs as root, which SettingsHelper already accepts as a caller.
   - Its JSON carries a `"protocol": N` number. Server refuses a computer whose protocol is newer than it knows, and offers to update that computer.
3. **SettingsHelper**, the existing privileged helper (`src/SettingsHelper`), gets new typed operations for pools, quotas, accounts sharing, jails and crash dumps. It's the same pattern as `sh_update.c`: no shell, no paths from the caller, and every argument checked.

A Server install has no desktop, so it only needs `serveradmin` and SettingsHelper. Server.app runs on a Desktop install and manages it ("This computer") and the others.

## Finding and connecting

**Discovery.** Every NextBSD computer with Remote Login on advertises `_nextbsd-admin._tcp` through mDNSResponder. The TXT record carries the computer's model, NextBSD version and `serveradmin` protocol.

- A small launchd job in nextbsd-userland registers it, and runs only while `com.openssh.sshd` is enabled.
- Server browses with the `dns_sd` API. A computer Server has connected to stays in the sidebar when it sleeps or leaves the network; one it never opened drops off when it goes.

**Connecting.** Server uses the system's OpenSSH client, not a library. One `ControlMaster` connection per computer carries every request. Per computer, Server keeps `~/Library/Server/keys/<name>` (ed25519) and its own `known_hosts`, and tries in order:

| Try | Succeeds when | The user sees |
|---|---|---|
| `publickey` with Server's key | the key is already there | nothing: it connects |
| `none` | root has no password | nothing: it connects |
| `keyboard-interactive` through an `SSH_ASKPASS` helper | root has a password | "Password for root on srv-04", once. Server then runs `serveradmin pair --add-key`, so it's never asked again |

- **Host keys** are accepted quietly on the first connection (`StrictHostKeyChecking=accept-new`). If one changes later, Server stops and says so in plain words. There is no fingerprint step.
- **`.local` names** are used everywhere. Typing an address for a computer on another network can come later; it isn't in this version.

**This computer** doesn't use SSH. Server calls SettingsHelper over Mach, and reads come from `serveradmin` run as the user. Changes ask for root's password only when root has one (see [Open questions](#open-questions)).

## What each section needs

| Section | serveradmin | SettingsHelper (new unless noted) | Elsewhere |
|---|---|---|---|
| **Overview** | `status`: version, model, processor and memory history, pools, accounts role, jails | none | none |
| **Users** | `users`, `quota` | Existing: `CreateUser`, `DeleteUser`, `SetPassword`, `SetAdmin`. New: `SetQuota` (`zfs set quota` on the user's home dataset), `DirectoryPromote`, `DirectoryDemote`, `DirectoryJoin`, `DirectoryLeave` (the `ds*` tools) | none |
| **Updates** | `update` | Existing: `UpdateCheck` … `UpdateRestart`, `UpdateStartVersion`, `UpdateRemoveVersion`, `UpdateSetKeep` (Update.app's) | none |
| **Storage** | `pool` (status, disks, unused disks) | `PoolScrub`, `PoolScrubStop`, `PoolCreate` (one disk, mirror, RAID-Z), `PoolAdd`, `PoolAttach` | Disk list from DiskArbitration |
| **Jails** | `jail`, `jailbase` | `JailBaseSetup`, `JailBaseUpgrade`, `JailBaseRevert`, `JailCreate`, `JailStart`, `JailStop`, `JailRestart`, `JailDelete`, `JailSetSecurity`, `JailExport`, `JailImport` | `org.nextbsd.jails` launchd plist (shipped disabled); kernel `ostype` jail parameter ([nextbsd-kernel#440](https://github.com/nextbsd/nextbsd-kernel/issues/440)) |
| **Logs** | `log`, `crashdumps` | `CrashDumpCollect`, `CrashDumpSend`, `CrashDumpDelete` | `org.nextbsd.netdumpd` launchd plist; `netdumpd` built from source |
| **Terminal, Files** | none | none | Terminal is the SSH connection. Files uses `sftp` on the same connection |
| **Drag and drop** | `jail export`/`import`, file copy | `JailExport`, `JailImport` | `zfs send … \| ssh … zfs recv` between the two computers' `serveradmin`s |

### Jails in detail

These follow the decisions on #654.

- **Base system.** `JailBaseSetup` runs once per computer, with no other setup step:
  1. creates `<main pool>/jails` (`base`, `containers`);
  2. installs pkgbase `FreeBSD-set-base-jail` and `mDNSResponder` into `base` (with `mdnsd_enable` in the base's own `rc.conf`);
  3. makes `bridge0` on the wired interface;
  4. enables `org.nextbsd.jails`.

  The version is always the FreeBSD release the running kernel is synced to, read from the kernel build, never typed in.
- **Each jail** is a dataset holding its own `/etc`, `/var`, `/usr/local` and `/home`. The base is nullfs-mounted read-only (`mount.fstab`). Each jail has one `jail.conf` in `/etc/jail.conf.d/`, with vNET, an epair on `bridge0`, DHCP, and `osrelease`/`osreldate` (plus `ostype` once #440 lands) taken from the base.
- **Upgrades** go through the base only. `JailBaseUpgrade`:
  1. clones the base;
  2. runs `pkg -r <clone> upgrade` on the clone;
  3. moves each jail over as it restarts, one at a time;
  4. keeps the previous base for `JailBaseRevert` (Go Back).

  A new FreeBSD release is offered only once the kernel has moved to it. A major release also runs `etcupdate` in each jail on its next restart.
- **Wired Ethernet rule.** `serveradmin status` reports whether there is connected wired Ethernet. Without it, Jails shows "Jails are not supported on this system", and the computer isn't offered as a destination for a jail.
- **Jails Server didn't make** (not in `/etc/jail.conf.d/`) are listed with Start and Stop only.

## Phases and tickets

Each phase ends with something working on two UTM VMs on the development Mac, made with the `~/Documents/nextbsd-vm` scripts from the latest ISO.

| # | Ticket | Repo | Phase |
|---|---|---|---|
| T1 | App skeleton: window, sidebar (This computer only), rack cube icon (image only), Advanced toggle, Help book; built and packaged through nextbsd-desktop | apps-server | 1 |
| T2 | `serveradmin` with `status --json` and the protocol number; man page | nextbsd-userland | 1 |
| T3 | Overview from `serveradmin status`, for this computer | apps-server | 1 |
| T4 | Updates section on Update.app's existing helper operations | apps-server | 1 |
| T5 | `_nextbsd-admin._tcp` registration job, tied to Remote Login | nextbsd-userland | 2 |
| T6 | Discovery in the sidebar (`dns_sd` browse; remember computers that were opened) | apps-server | 2 |
| T7 | Connection layer: OpenSSH `ControlMaster`, keys, quiet `known_hosts`, the three sign-in cases, askpass helper | apps-server | 2 |
| T8 | `serveradmin pair --add-key`, then Overview and Updates working on another computer | nextbsd-userland, apps-server | 2 |
| T9 | Users: accounts list, sharing accounts (`Directory*` operations), Limit Space… (`SetQuota`) | nextbsd-userland, apps-server | 3 |
| T10 | Storage: pools and disks, Check for Errors, New Pool…, Add Disks… (`Pool*` operations) | nextbsd-userland, apps-server | 3 |
| T11 | `org.nextbsd.jails` launchd plist and the jail operations' rc-free start/stop | nextbsd-userland | 4 |
| T12 | Jails base system: `JailBaseSetup`, `JailBaseUpgrade`, `JailBaseRevert`, pkgbase install | nextbsd-userland | 4 |
| T13 | Jails section: Base System panel, Create Jail (name only), jail list and actions, wired-Ethernet rule | apps-server | 4 |
| T14 | Per-jail `kern.ostype` (filed) | nextbsd-kernel | [#440](https://github.com/nextbsd/nextbsd-kernel/issues/440) |
| T15 | Move or copy a jail, and copy files, by drag and drop or the Copy to… button | nextbsd-userland, apps-server | 5 |
| T16 | Crash dumps: `netdumpd` built from its upstream source, `org.nextbsd.netdumpd` plist, `CrashDump*` operations, Logs panel | nextbsd-userland, apps-server | 5 |
| T17 | Logs and Terminal sections | apps-server | 5 |
| T18 | Help book chapters and a wiki page for each section, kept in step with the app | apps-server, nextbsd wiki | every phase |

**Critical path:** T2 → T3 → T7 → T8. Once Server can read `serveradmin status` from another VM over a key it installed itself, every later section is "add an operation, add a view".

## Testing

- **Two VMs on the development Mac.**
  - `nbtest-a`: Desktop, runs Server.
  - `nbtest-b`: Server install with an extra virtual disk, for New Pool… and Add Disks….
  - `nbtest-b` is tried with root set three ways: no password, a password, and the key already installed.
- **`serveradmin` has its own tests**: JSON shape per subcommand, and refusal of bad arguments. They run in nextbsd-userland CI.
- **SettingsHelper operations** keep the helper's rule: typed arguments, every one validated, no shell. Each new operation gets a test that feeds it bad input.
- **The Pi 500+** is not used for development. It gets Server through packages and images once phases 1–2 work on the VMs.

## Open questions

1. **Changes on this computer: which rule?** The decision on #654 is "ask for root's password only if root has one". The settings apps use `authenticate-admin` (an admin's name and password, or "Allow changes?" for a passwordless admin). Server needs either a new rule, say `authenticate-root` ("root's password, or nothing if root has none"), or to use the settings apps' rule. **Recommended:** add `authenticate-root` to SettingsRights.plist for the `org.nextbsd.server.*` rights only, so the settings apps don't change.
2. **pkgbase set:** `FreeBSD-set-base-jail` (recommended, closest to `base.txz`) or `FreeBSD-set-minimal-jail`.
3. **`netdumpd`** isn't in FreeBSD base, and NextBSD doesn't use ports. Build it from its upstream source in nextbsd-userland (recommended), or leave crash dumps for a later version.
4. **mDNSResponder inside jails** comes from FreeBSD packages, installed into the base by `pkg -r`. That matches E33's plan for FreeBSD packages living in jails, but it's the first time NextBSD itself installs a FreeBSD package anywhere.

## Out of scope for this version

From the decisions on #654:
- Sharing (SMB/NFS per dataset). Remote Login (SSH) is always on.
- Backups.
- Network & Firewall.
- "Needs your attention" on Overview.
- Adding computers by address.
- Running Server.app on macOS or Windows.
