# E42: Server.app — plan

Epic: [nextbsd/nextbsd#654](https://github.com/nextbsd/nextbsd/issues/654). App repo: [nextbsd/apps-server](https://github.com/nextbsd/apps-server) (BSD-2-Clause).

**Status: plan, 2026-11-28. Tickets not filed yet.** The design decisions are recorded on the epic ([icon](https://github.com/nextbsd/nextbsd/issues/654), [jails need wired Ethernet](https://github.com/nextbsd/nextbsd/issues/654#issuecomment-7231201657), [everything else](https://github.com/nextbsd/nextbsd/issues/654#issuecomment-7231301419)). This page turns them into pieces of work.

## Goal

**Server makes a NextBSD computer manageable by people who have never used a shell.** That covers this computer and every other NextBSD computer on the network, from one window, with nothing to type except, at most, root's password once per computer.

- **Nothing to add.** The sidebar is This computer, then every NextBSD computer Bonjour finds.
- **One way in, everywhere.** Server always connects as root over SSH, this computer included (`root@localhost`). It never asks for a user name, and it asks for root's password only when root has one and Server's key isn't there yet. NextBSD already allows SSH as root.
- **NextBSD only.** Server refuses to manage anything that isn't NextBSD.
- **Choices made for people.** One base system for jails, thin jails only, DHCP and `name.local` for every jail, pools rather than datasets. Internals appear only under Advanced.
- **Everything Server does is also a command.** `serveradmin` on each computer answers in JSON and does the work. Server is a front end to it, and Terminal users get the same tool.
- **No new daemon.**

## The two layers

```
 Server.app (apps-server, GNUstep)            on the computer you sit at
   │  ssh root@localhost        (this computer)
   │  ssh root@name.local       (every other one)
   ▼
 serveradmin (nextbsd-userland), run as root, one subcommand per request
   reads:   JSON
   changes: zfs · bectl · pkg · jail · ds* · launchctl, with fixed arguments
   updates: SettingsHelper's existing Update operations (root is an accepted caller)
```

1. **Server.app**, in [nextbsd/apps-server](https://github.com/nextbsd/apps-server): a GNUstep app in `/System/Applications`, built and shipped like the other `apps-*` repos through nextbsd-desktop. It never runs a privileged command itself; everything goes through `serveradmin` over SSH.
2. **`serveradmin`**, a new command in nextbsd-userland (`src/serveradmin`), in base on **every** NextBSD install, Desktop and Server. Examples: `serveradmin status --json`, `serveradmin pool scrub tank`, `serveradmin jail create shop`.
   - It's an ordinary command, not a daemon. SSH starts it for each request and it exits.
   - **Typed subcommands only.** Each takes fixed, validated arguments (names, sizes, disk names checked against the disks that exist) and runs fixed command lines. There is no "run this command" subcommand and no path taken from the caller.
   - It refuses to run unless it's root.
   - Updates reuse Update.app's existing SettingsHelper operations (`UpdateCheck` … `UpdateRemoveVersion`), which already accept root as a caller. Everything else, `serveradmin` does itself.
   - Its JSON carries `"os": "NextBSD"` and a `"protocol": N` number. Server refuses a computer whose protocol is newer than it knows, and offers to update that computer.

**SettingsHelper doesn't change**, and the settings apps keep their own rules.

A Server install has no desktop, so all it needs is `serveradmin` and Remote Login. Server.app runs on a Desktop install and manages it ("This computer") and the others.

## Finding and connecting

**Discovery.** Every NextBSD computer with Remote Login on advertises `_nextbsd-admin._tcp` through mDNSResponder. The TXT record carries the computer's model, NextBSD version and `serveradmin` protocol.

- The advertisement is a static service file that mDNSResponder loads, installed with Remote Login. It isn't a new daemon. If mDNSResponder can't load static services, it becomes a `dns-sd -R` line in `com.openssh.sshd`'s launchd job, so it lives and dies with Remote Login.
- Server browses with the `dns_sd` API. A computer Server has connected to stays in the sidebar when it sleeps or leaves the network; one it never opened drops off when it goes.

**Connecting.** Server uses the system's OpenSSH client, not a library. One `ControlMaster` connection per computer carries every request, and This computer is simply `localhost`. Per computer, Server keeps `~/Library/Server/keys/<name>` (ed25519) and its own `known_hosts`, and tries in order:

| Try | Succeeds when | The user sees |
|---|---|---|
| `publickey` with Server's key | the key is already in root's `authorized_keys` | nothing: it connects |
| `none` | root has no password | nothing: it connects |
| `keyboard-interactive` through an `SSH_ASKPASS` helper | root has a password | "Password for root on srv-04", once. Server then runs `serveradmin pair --add-key`, so it isn't asked again |

- **Host keys** are accepted quietly on the first connection (`StrictHostKeyChecking=accept-new`). If one changes later, Server stops and says so in plain words. There is no fingerprint step.
- **`.local` names** are used everywhere. Typing an address for a computer on another network can come later; it isn't in this version.
- **Remote Login must be on**, on this computer too. If it's off, This computer shows one line, "Turn on Remote Login to manage this computer", with a button that turns it on. That button is the only change Server makes outside `serveradmin`, and it goes through the existing settings path.

### NextBSD only

Server manages NextBSD computers and nothing else.

- **Discovery** only lists computers advertising `_nextbsd-admin._tcp`, but Server doesn't trust that alone.
- **After connecting,** Server runs `serveradmin status --json` and checks that it answers, that `os` is `NextBSD`, and that `kern.ostype` agrees. If any of these fail (FreeBSD, Linux, macOS, or a NextBSD too old to have `serveradmin`), Server disconnects and shows "srv-04 isn't a NextBSD computer. Server only manages NextBSD." The computer isn't added to the sidebar.
- **A jail** reports FreeBSD (once [nextbsd-kernel#440](https://github.com/nextbsd/nextbsd-kernel/issues/440) lands), so it can never be managed as a computer. It's managed through its host's Jails section.

## What each section needs

Every row is `serveradmin` subcommands, run as root over SSH.

| Section | Reads | Changes (what runs) | Elsewhere |
|---|---|---|---|
| **Overview** | `status`: version, model, processor and memory history, pools, accounts role, jails | none | none |
| **Users** | `users` | `users add/remove/admin`, `quota set <user> <size>` (`zfs set quota` on the user's home dataset), `directory promote/demote/join <server>/leave` (the `ds*` tools) | none |
| **Updates** | `update status`, `update versions` | `update check/download/install/restart`, `update start-version/remove-version/keep` (SettingsHelper's existing Update operations) | none |
| **Storage** | `pool list`, `disk list` (unused disks) | `pool scrub/scrub-stop`, `pool create <name> single\|mirror\|raidz <disks>`, `pool add`, `pool attach` | none |
| **Jails** | `jail list`, `jailbase status` | `jailbase setup/upgrade/revert`, `jail create/start/stop/restart/delete/security`, `jail export/import` | `org.nextbsd.jails` launchd plist (shipped disabled; starts jails at boot); kernel `ostype` jail parameter ([nextbsd-kernel#440](https://github.com/nextbsd/nextbsd-kernel/issues/440)) |
| **Logs** | `log`, `crashdumps list` | `crashdumps collect/send/delete` | `netdumpd` vendored in nextbsd-contrib ([contrib#21](https://github.com/nextbsd/nextbsd-contrib/issues/21)); `org.nextbsd.netdumpd` launchd plist |
| **Terminal, Files** | none | none | Terminal is the SSH connection. Files uses `sftp` on the same connection |
| **Drag and drop** | — | `jail export` on one computer piped to `jail import` on the other; files with `sftp` | `zfs send … \| zfs recv`, through the app's two SSH connections |

### Jails in detail

These follow the decisions on #654.

- **Base system.** `serveradmin jailbase setup` runs once per computer, with no other setup step:
  1. creates `<main pool>/jails` (`base`, `containers`);
  2. installs pkgbase `FreeBSD-set-base-jail` (decided: the full base for jails, closest to `base.txz`; every jail shares the one copy, so its size doesn't matter) and `mDNSResponder` into `base` (with `mdnsd_enable` in the base's own `rc.conf`);
  3. makes `bridge0` on the wired interface;
  4. enables `org.nextbsd.jails`.

  The version is always the FreeBSD release the running kernel is synced to, read from the kernel build, never typed in.
- **Each jail** is a dataset holding its own `/etc`, `/var`, `/usr/local` and `/home`. The base is nullfs-mounted read-only (`mount.fstab`). Each jail has one `jail.conf` in `/etc/jail.conf.d/`, with vNET, an epair on `bridge0`, DHCP, and `osrelease`/`osreldate` (plus `ostype` once #440 lands) taken from the base.
- **Upgrades** go through the base only. `jailbase upgrade`:
  1. clones the base;
  2. runs `pkg -r <clone> upgrade` on the clone;
  3. moves each jail over as it restarts, one at a time;
  4. keeps the previous base for `jailbase revert` (Go Back).

  A new FreeBSD release is offered only once the kernel has moved to it. A major release also runs `etcupdate` in each jail on its next restart.
- **Wired Ethernet rule.** `serveradmin status` reports whether there is connected wired Ethernet. Without it, Jails shows "Jails are not supported on this system", and the computer isn't offered as a destination for a jail.
- **Jails Server didn't make** (not in `/etc/jail.conf.d/`) are listed with Start and Stop only.

### Crash dumps in detail

- **The collector runs `netdumpd`**: the server half of netdump, by Mark Johnston (github.com/markjdb/netdumpd, BSD 2-Clause). It isn't in FreeBSD base, so it's vendored **unmodified** in nextbsd-contrib ([contrib#21](https://github.com/nextbsd/nextbsd-contrib/issues/21)). It links only `libcasper`, `libnv` and `libutil` from the compat base, and installs `/usr/sbin/netdumpd` and `netdumpd.8`.
- **`org.nextbsd.netdumpd`** is a launchd job in nextbsd-userland's overlay, shipped disabled, running `netdumpd -D` (foreground, as launchd needs). `serveradmin crashdumps collect` enables it only on the collecting computer; it's the only daemon E42 adds, and it runs only while collecting is on. Dumps land in `/var/crash`.
- **No Bonjour inside netdumpd.** Bonjour would mean linking `dns_sd` from nextbsd-userland, which contrib's rules forbid, and nothing needs it. `dumpon -s` takes addresses, so the sending computer's `serveradmin crashdumps send` resolves the collector's `.local` name and runs `dumpon -s <address> -c <own address> -g <gateway> <wired interface>`. A one-shot launchd job (`RunAtLoad`, not a daemon) runs it again at every boot, so a changed DHCP address is picked up.
- **The sending side is already there**: the kernel's `NETDUMP`/`DEBUGNET` options come from `GENERIC`, which `config/NEXTBSD` includes, and `dumpon(8)` is in the base.
- **Driver rule.** netdump only works through network drivers with debugnet support. `vtnet` (the VMs), `em` and `igb` have it; the Pi 5's `genet` probably doesn't, and Wi-Fi never does. `serveradmin status` reports whether the wired interface supports netdump. A computer without it isn't offered "Sends here", and keeps its dumps on its own disk through the kernel's file-backed dumper (nextbsd-kernel patch 0084, `/private/var/vm/kernelcore`).

## Phases and tickets

Each phase ends with something working on two UTM VMs on the development Mac, made with the `~/Documents/nextbsd-vm` scripts from the latest ISO.

| # | Ticket | Repo | Phase |
|---|---|---|---|
| T1 | App skeleton: window, sidebar, rack cube icon (image only), Advanced toggle, Help book; built and packaged through nextbsd-desktop | apps-server | 1 |
| T2 | `serveradmin`: root-only, typed subcommands, `status --json` with `os` and the protocol number; man page | nextbsd-userland | 1 |
| T3 | Connection layer: OpenSSH `ControlMaster`, keys, quiet `known_hosts`, the three sign-in cases, askpass helper; This computer through `root@localhost` | apps-server | 1 |
| T4 | NextBSD-only check after connecting, and the refusal message | apps-server | 1 |
| T5 | `serveradmin pair --add-key` | nextbsd-userland | 1 |
| T6 | Overview from `serveradmin status` | apps-server | 1 |
| T7 | Updates on SettingsHelper's existing Update operations, through `serveradmin update` | nextbsd-userland, apps-server | 1 |
| T8 | `_nextbsd-admin._tcp` advertisement, tied to Remote Login, without a new daemon | nextbsd-userland | 2 |
| T9 | Discovery in the sidebar (`dns_sd` browse; remember computers that were opened); Overview and Updates on another computer | apps-server | 2 |
| T10 | Users: accounts list, sharing accounts (`directory`), Limit Space… (`quota`) | nextbsd-userland, apps-server | 3 |
| T11 | Storage: pools and disks, Check for Errors, New Pool…, Add Disks… (`pool`, `disk`) | nextbsd-userland, apps-server | 3 |
| T12 | `org.nextbsd.jails` launchd plist: starts Server's jails at boot, without rc.d | nextbsd-userland | 4 |
| T13 | Jails base system: `jailbase setup/upgrade/revert`, pkgbase install | nextbsd-userland | 4 |
| T14 | Jails section: Base System panel, Create Jail (name only), jail list and actions, wired-Ethernet rule | apps-server | 4 |
| T15 | Per-jail `kern.ostype` (filed) | nextbsd-kernel | [#440](https://github.com/nextbsd/nextbsd-kernel/issues/440) |
| T16 | Move or copy a jail, and copy files, by drag and drop or the Copy to… button | nextbsd-userland, apps-server | 5 |
| T17 | Crash dumps: `netdumpd` in nextbsd-contrib ([contrib#21](https://github.com/nextbsd/nextbsd-contrib/issues/21), filed, PR [contrib#22](https://github.com/nextbsd/nextbsd-contrib/pull/22)); `org.nextbsd.netdumpd` plist; `crashdumps` subcommands; Logs panel | nextbsd-contrib, nextbsd-userland, apps-server | 5 |
| T18 | Logs and Terminal sections | apps-server | 5 |
| T19 | Help book chapters and a wiki page for each section, kept in step with the app | apps-server, nextbsd wiki | every phase |

**Critical path:** T2 → T3 → T5 → T6. Once Server can read `serveradmin status` from this computer and from another VM, over a key it installed itself, every later section is "add a subcommand, add a view".

## Testing

- **Two VMs on the development Mac.**
  - `nbtest-a`: Desktop, runs Server and manages itself through `localhost`.
  - `nbtest-b`: Server install with an extra virtual disk, for New Pool… and Add Disks….
  - `nbtest-b` is tried with root set three ways: no password, a password, and the key already installed.
  - A FreeBSD VM, and a Linux or macOS host answering SSH, must both be refused.
- **`serveradmin` has its own tests**: JSON shape per subcommand, refusal of bad arguments (unknown disks, names with path characters, sizes out of range), and refusal when not root. They run in nextbsd-userland CI.
- **The Pi 500+** is not used for development. It gets Server through packages and images once phases 1–2 work on the VMs.

## Open questions

1. **mDNSResponder inside jails** comes from FreeBSD packages, installed into the base by `pkg -r`. That matches E33's plan for FreeBSD packages living in jails, but it's the first time NextBSD itself installs a FreeBSD package anywhere.
2. **The `_nextbsd-admin._tcp` advertisement:** check whether NextBSD's mDNSResponder loads static service files. If it doesn't, the `dns-sd -R` line goes in Remote Login's launchd job (T8).

## Out of scope for this version

From the decisions on #654:
- Sharing (SMB/NFS per dataset). Remote Login (SSH) is always on.
- Backups.
- Network & Firewall.
- "Needs your attention" on Overview.
- Adding computers by address.
- Managing anything that isn't NextBSD.
- Running Server.app on macOS or Windows.
