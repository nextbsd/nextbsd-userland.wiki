# E42: Server.app — plan

Epic: [nextbsd/nextbsd#654](https://github.com/nextbsd/nextbsd/issues/654). App repo: [nextbsd/apps-server](https://github.com/nextbsd/apps-server) (BSD-2-Clause).

**Status, 2026-11-28: T1–T19 done and merged; packaging is next.** The code is in [nextbsd-userland#699](https://github.com/nextbsd/nextbsd-userland/pull/699) (serveradmin, sshd-mdns-register, launchd jobs), [apps-server#10](https://github.com/nextbsd/apps-server/pull/10) (the app), [nextbsd-kernel#441](https://github.com/nextbsd/nextbsd-kernel/pull/441) (`ostype`) and nextbsd-contrib #22/#23 (netdumpd, pkg patch 0008), and it was tested on two UTM VMs. Not done yet: nextbsd-desktop building Server.app, and images. User documentation: the [Server](https://github.com/nextbsd/nextbsd/wiki/Server) page. The design decisions are recorded on the epic ([icon](https://github.com/nextbsd/nextbsd/issues/654), [jails need wired Ethernet](https://github.com/nextbsd/nextbsd/issues/654#issuecomment-7231201657), [everything else](https://github.com/nextbsd/nextbsd/issues/654#issuecomment-7231301419)). This page turns them into pieces of work.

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
| **Jails** | `jail list`, `jailbase status` | `jailbase setup/upgrade/revert`, `jail create/start/stop/restart/delete/security`, `jail send/receive` (move or clone) | `org.nextbsd.jails` launchd plist (shipped disabled; a one-shot at boot that runs `serveradmin jail start --all`; starts jails at boot); kernel `ostype` jail parameter ([nextbsd-kernel#440](https://github.com/nextbsd/nextbsd-kernel/issues/440)) |
| **Logs** | `log`, `crashdumps list` | `crashdumps collect/send/delete` | `netdumpd` vendored in nextbsd-contrib ([contrib#21](https://github.com/nextbsd/nextbsd-contrib/issues/21)); `org.nextbsd.netdumpd` launchd plist |
| **Terminal, Files** | none | none | Terminal is the SSH connection. Files uses `sftp` on the same connection |
| **Drag and drop** | — | `jail send` on one computer piped to `jail receive` on the other; files with `sftp` | `zfs send -p … \| zfs recv`, through the app's two SSH connections |

### Jails in detail

These follow the decisions on #654.

- **Base system.** `serveradmin jailbase setup` runs once per computer, with no other setup step:
  1. creates `<main pool>/jails` (`base`, `containers`);
  2. installs pkgbase `FreeBSD-set-base-jail` into `base` (decided: the full base for jails, closest to `base.txz`; every jail shares the one copy, so its size doesn't matter), and fetches `mDNSResponder` and `mDNSResponder_nss` into pkg's cache for the jails;
  3. makes `bridge0` on the wired interface;
  4. enables `org.nextbsd.jails`.

  The version is always the FreeBSD release the running kernel is synced to, read from the kernel build, never typed in.
- **Each jail** is a dataset, `<pool>/jails/containers/<name>`, holding its own `/etc`, `/var`, `/usr/local` and `/home`. The base is nullfs-mounted read-only into it.
- **Creating a jail** makes its dataset and seeds its `/etc` from the base. Then, into the jail's own `/usr/local`, it installs `mDNSResponder` and `mDNSResponder_nss` from FreeBSD packages (decided: fine for jails), from pkg's cache, so it takes seconds. It sets `mdnsd_enable=YES` in the jail's `rc.conf` and `hosts: files mdns dns` in its `nsswitch.conf`. They live in the jail's own files, not the base, because `/usr/local` and `/etc` are per jail; the jail's `pkg upgrade` keeps them current.
- **A jail's settings are ZFS user properties on its own dataset**, not a file. There is **no `jail.conf` and no `fstab`** for Server's jails.
  - The properties are `org.nextbsd.jail:managed`, `autostart`, `raw_sockets`, `sysvipc`, and `release`: the FreeBSD release its `/etc` and packages were last brought up to.
  - **The jail's name is the dataset's name.** No property contains the name, and `name.local` comes from it.
  - `serveradmin jail start <name>` reads the properties, mounts the base, and runs `jail -c name=… path=… vnet … osrelease=… osreldate=…` with everything on the command line (`jail(8)` doesn't need a config file). It's vNET with an epair on `bridge0` and DHCP, plus `ostype` once #440 lands.
  - Under Advanced, Server shows the properties and the `jail -c` line it generates, read-only. Security writes properties. There's no Edit Config.
  - **The service** is the `org.nextbsd.jails` launchd job: a one-shot at boot (`serveradmin jail start --all`, for datasets with `autostart=on`), not a daemon.
- **Upgrades** go through the base only. `jailbase upgrade`:
  1. clones the base;
  2. runs `pkg -r <clone> upgrade` on the clone;
  3. moves each jail over as it restarts, one at a time;
  4. keeps the previous base for `jailbase revert` (Go Back).

  A new FreeBSD release is offered only once the kernel has moved to it. A major release also runs `etcupdate` in each jail on its next restart.
- **Wired Ethernet rule.** `serveradmin status` reports whether there is connected wired Ethernet. Without it, Jails shows "Jails are not supported on this system", and the computer isn't offered as a destination for a jail.
- **Jails Server didn't make** (defined in `/etc/jail.conf`, or datasets without `org.nextbsd.jail:managed`) are listed with Start and Stop only.

### Jail names and Bonjour

**A jail is its own Bonjour host.** Its mDNSResponder announces `<name>.local` through the bridge, the same way a NextBSD computer announces itself. So:
- after `pkg install nginx` in a jail named `nginx`, http://nginx.local works from any computer on the network, with no server or router configuration;
- `ping nginx.local` works the same way;
- inside a jail, `mDNSResponder_nss` resolves other `.local` names (`curl http://db.local` from `web`).

This needs no SSH in the jail and no daemon on the host. Jails run no `sshd` unless someone installs one. Server's Console reaches a jail through the host's SSH connection and `jexec`.

**One name check, for Create Jail, Clone and Move.** A name is refused, with the reason next to the field, when:

| Check | Message |
|---|---|
| it isn't 1–63 lowercase letters, digits and hyphens, starting with a letter or digit (a DNS label, which is also a valid dataset and jail name) | "Use lowercase letters, digits and hyphens." |
| this computer already has a jail with that name (the dataset exists) | "This computer already has a jail named nginx." |
| for a clone or move, the other computer already has one | "srv-04 already has a jail named nginx." |
| for a clone, it's the original jail's name | "A clone needs a new name, not nginx." |
| something on the network already answers `<name>.local` (a computer, another jail, a printer), checked with a short mDNS query | "Something on your network is already called nginx.local." |

The network check matters because Bonjour would otherwise quietly rename the newcomer to `nginx-2.local`.

**The hostname always follows the name.** No property and no file in the jail holds its hostname: `serveradmin jail start` passes `host.hostname=<dataset name>` every time, and mDNSResponder announces that. A clone received under a new name comes up with the new hostname and `name.local` with nothing rewritten. Server also removes the clone's SSH host keys and DHCP lease before its first start. Anything the user wrote into the jail's own files (an nginx `server_name`, say) is theirs and isn't touched.

### Moving and cloning jails

Thin jails here are nullfs thin jails, not ZFS clones of a template. A jail's dataset depends on nothing else, which is what makes moving it simple.

- **What's sent:** only the jail's own dataset, as `zfs send -p` (with its properties) piped to `zfs recv` on the other computer. The base system is never sent; it's a few hundred megabytes that both computers already have.
- **Move** keeps the name. The other computer must not already have a jail with that name. The jail is stopped here, received and started there, then destroyed here.
- **Clone** always takes a new name, which passes the name check above. It's received under the new dataset name, so its hostname and `name.local` follow with nothing rewritten. Before its first start, Server removes the clone's SSH host keys (so it makes its own) and its DHCP lease, so it's a separate computer on the network with its own `name.local` and address.
- **The other computer has no base system:** Server sets one up first, at that computer's own release, as for its first Create Jail.
- **The other computer's base must be the same FreeBSD release** as the jail's (`release`): 15.1 to 15.1. The patch level doesn't matter (15.1-p7 to 15.1-p9), because a jail's own files don't depend on it. **Otherwise the move or clone is refused**, in either direction:

  > **Can't move web to srv-04.** web runs FreeBSD 15.1 and srv-04's jails run 16.0. Update this computer to the same NextBSD release first; its jails are upgraded with it.

  The base always matches the release the kernel is synced to, so two computers on the same NextBSD release always match, and a mismatch means one of them is on an older or newer NextBSD. The fix is always to update it: its base upgrades (with Go Back) and its jails come along, then the move works. A jail is never upgraded as a side effect of being moved, and a computer never has a second base.
- **Moves don't destroy anything early:** the jail is only destroyed here after it has started on the other computer.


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
| [T1](https://github.com/nextbsd/apps-server/issues/1) | App skeleton: window, sidebar, rack cube icon (image only), Advanced toggle, Help book; built and packaged through nextbsd-desktop | apps-server | 1 |
| [T2](https://github.com/nextbsd/nextbsd-userland/issues/690) | `serveradmin`: root-only, typed subcommands, `status --json` with `os` and the protocol number; man page | nextbsd-userland | 1 |
| [T3](https://github.com/nextbsd/apps-server/issues/2) | Connection layer: OpenSSH `ControlMaster`, keys, quiet `known_hosts`, the three sign-in cases, askpass helper; This computer through `root@localhost` | apps-server | 1 |
| [T4](https://github.com/nextbsd/apps-server/issues/3) | NextBSD-only check after connecting, and the refusal message | apps-server | 1 |
| [T5](https://github.com/nextbsd/nextbsd-userland/issues/691) | `serveradmin pair --add-key` | nextbsd-userland | 1 |
| [T6](https://github.com/nextbsd/apps-server/issues/4) | Overview from `serveradmin status` | apps-server | 1 |
| [T7](https://github.com/nextbsd/nextbsd-userland/issues/692) | Updates on SettingsHelper's existing Update operations, through `serveradmin update` | nextbsd-userland, apps-server | 1 |
| [T8](https://github.com/nextbsd/nextbsd-userland/issues/693) | `_nextbsd-admin._tcp` advertisement, tied to Remote Login, without a new daemon | nextbsd-userland | 2 |
| [T9](https://github.com/nextbsd/apps-server/issues/5) | Discovery in the sidebar (`dns_sd` browse; remember computers that were opened); Overview and Updates on another computer | apps-server | 2 |
| [T10](https://github.com/nextbsd/nextbsd-userland/issues/694) | Users: accounts list, sharing accounts (`directory`), Limit Space… (`quota`) | nextbsd-userland, apps-server | 3 |
| [T11](https://github.com/nextbsd/nextbsd-userland/issues/695) | Storage: pools and disks, Check for Errors, New Pool…, Add Disks… (`pool`, `disk`) | nextbsd-userland, apps-server | 3 |
| [T12](https://github.com/nextbsd/nextbsd-userland/issues/696) | `org.nextbsd.jails` launchd plist: a one-shot at boot that starts Server's jails from their ZFS properties, without rc.d or `jail.conf` | nextbsd-userland | 4 |
| [T13](https://github.com/nextbsd/nextbsd-userland/issues/697) | Jails base system: `jailbase setup/upgrade/revert`, pkgbase install | nextbsd-userland | 4 |
| [T14](https://github.com/nextbsd/apps-server/issues/6) | Jails section: Base System panel, Create Jail (name only, with the name check), jail list and actions, wired-Ethernet rule; `serveradmin jail name-check` (local datasets and an mDNS query) | nextbsd-userland, apps-server | 4 |
| T15 | Per-jail `kern.ostype` (done, [#441](https://github.com/nextbsd/nextbsd-kernel/pull/441)) | nextbsd-kernel | [#440](https://github.com/nextbsd/nextbsd-kernel/issues/440) |
| [T16](https://github.com/nextbsd/apps-server/issues/7) | Move or clone a jail (clone always renamed; refused unless both bases are the same FreeBSD release), and copy files, by drag and drop or the Move or Clone to… / Copy to… buttons | nextbsd-userland, apps-server | 5 |
| [T17](https://github.com/nextbsd/nextbsd-userland/issues/698) | Crash dumps: `netdumpd` in nextbsd-contrib ([contrib#21](https://github.com/nextbsd/nextbsd-contrib/issues/21), filed, PR [contrib#22](https://github.com/nextbsd/nextbsd-contrib/pull/22)); `org.nextbsd.netdumpd` plist; `crashdumps` subcommands; Logs panel | nextbsd-contrib, nextbsd-userland, apps-server | 5 |
| [T18](https://github.com/nextbsd/apps-server/issues/8) | Logs and Terminal sections | apps-server | 5 |
| [T19](https://github.com/nextbsd/apps-server/issues/9) | Help book chapters and a wiki page for each section, kept in step with the app | apps-server, nextbsd wiki | every phase |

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

1. **The `_nextbsd-admin._tcp` advertisement:** check whether NextBSD's mDNSResponder loads static service files. If it doesn't, the `dns-sd -R` line goes in Remote Login's launchd job (T8).

## Out of scope for this version

From the decisions on #654:
- Sharing (SMB/NFS per dataset). Remote Login (SSH) is always on.
- Backups.
- Network & Firewall.
- "Needs your attention" on Overview.
- Adding computers by address.
- Managing anything that isn't NextBSD.
- Running Server.app on macOS or Windows.
