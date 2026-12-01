# SettingsHelper

**SettingsHelper** makes the settings changes that need root, on behalf of NextBSD's settings apps (Date & Time, Users & Login, Network, Energy, Sound, Printers, Language & Region), Update.app, Installer.app and Scanner.app. The apps run as you; SettingsHelper runs as root, and each change has to pass a **right** first. It plays the role of macOS's privileged helpers, with the rules kept in Darwin's authorization database format.

- Binary: `/usr/libexec/SettingsHelper` (`man SettingsHelper`)
- Source: [nextbsd-userland `src/SettingsHelper`](https://github.com/nextbsd/nextbsd-userland/tree/main/src/SettingsHelper); the client is the NBSettings framework in [apps-settings](https://github.com/nextbsd/apps-settings/tree/main/Frameworks/NBSettings)
- Design: [Settings apps design](Settings-Apps-Design) (issue [#626](https://github.com/nextbsd/nextbsd/issues/626))

---

## How it works

```
 Date & Time.app ─┐
 Sound.app ───────┤  NBSettings framework (NBSettingsHelper, NBAuthorization,
 Users & Login ───┤  NBLockView: the padlock and the password panel)
 …                ┘
        │  typed Mach calls (MIG, settingshelper.defs), with an audit token
        ▼
 SettingsHelper (root, launchd on demand: org.nextbsd.SettingsHelper)
   1. who's asking?   only root, or a process in the console user's session
   2. which right?    org.nextbsd.settings.<area>, looked up in SettingsRights.plist
   3. allowed?        the right's rule, plus the session's cached credential
   4. do the change   with the helper's own arguments: no shell, no paths from the caller
   5. log it          /var/log/SettingsHelper.log: who, what, the result
```

- **Started on demand.** launchd starts it when an app sends a request, on the Mach service `org.nextbsd.SettingsHelper`. It exits after 30 seconds of idleness unless it holds a live credential, or an update or install job is running.
- **Typed calls only.** Every operation is a MIG routine with fixed arguments, such as a time zone name, an account name or a device name. There's no "run this command" or "write this file". The helper builds every command line and path itself.
- **Console session only.** Requests come from root or from a process in the session of the user logged in at the screen, as loginwindow records it in `/var/run/loginwindow`. A process in an SSH session gets `SH_ERR_NOT_CONSOLE`.
- **Every call returns a status:** `SH_OK` (0), or why not (see *Status codes*).

---

## Rights and rules

Each operation needs a **right**. Each right names a **rule**, which says who passes and whether they must type a password.

| Right | Used by | Rule |
|---|---|---|
| `org.nextbsd.settings.energy` | Energy.app | `authenticate-admin` |
| `org.nextbsd.settings.datetime` | Date & Time.app | `authenticate-admin` |
| `org.nextbsd.settings.users` | Users & Login.app | `authenticate-admin` |
| `org.nextbsd.settings.users.own-password` | changing your own password | `authenticate-session-owner-once` |
| `org.nextbsd.settings.printers` | Printers.app | `is-admin` |
| `org.nextbsd.settings.network` | Network.app | `authenticate-admin` |
| `org.nextbsd.settings.locale` | Language & Region.app | `is-admin` |
| `org.nextbsd.settings.sound` | Sound.app | `is-session-owner` |
| `org.nextbsd.settings.update` | Update.app: install | `authenticate-admin` |
| `org.nextbsd.settings.update.check` | Update.app: check, download | `allow` |
| `org.nextbsd.installer` | Installer.app | `authenticate-admin-once` |
| `org.nextbsd.usb.device` | Scanner.app | `is-admin` |

| Rule | Who passes |
|---|---|
| `allow` | anyone in the console session |
| `deny` | nobody |
| `is-session-owner` | the console user, without a password |
| `is-admin` | the console user, if they're in group `admin`, without a password |
| `authenticate-session-owner` | the console user, after typing their own password |
| `authenticate-admin` | any administrator's name and password |
| `…-once` | the same, but good for one change only (timeout 0) |

**Credentials.** After you authenticate, the session keeps a credential for the rule's timeout (300 seconds by default, as on macOS). For that long, more changes under the same right don't ask again. This is the padlock in the settings apps staying open. Credentials live only in the helper's memory and die with it. Passwords are checked through PAM (`/etc/pam.d/authorization`) and never stored. An administrator with no password sees "Allow changes?" with no password field.

**The files.** Rights and rules are read on every request, so edits take effect immediately:
- `/System/Library/Security/SettingsRights.plist`: NextBSD's defaults, replaced by updates.
- `/Local/Library/Security/SettingsRights.plist`: your site's own. It **wins** over the system file, right by right and rule by rule.

To require an administrator's password for sound changes on your machines, for example:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>rights</key>
    <dict>
        <key>org.nextbsd.settings.sound</key>
        <dict>
            <key>class</key>
            <string>rule</string>
            <key>rule</key>
            <string>authenticate-admin</string>
        </dict>
    </dict>
</dict>
</plist>
```

A right is either `class = rule` naming a rule, or a rule itself. A rule of `class = user` takes:
- `group`, for example `admin`;
- `session-owner` (true: the console user);
- `authenticate-user` (default true: ask for a password);
- `timeout`, in seconds.

---

## Operations

The MIG subsystem starts at 32000. configd and ipconfigd use 20000, wland 30000 and bluetoothd 31000.

| Id | Operation | Right | What it does |
|---|---|---|---|
| 32000 | RightInfo | none | what a right asks of this caller, and whether the session already holds it, so an app can draw its padlock |
| 32001 | Authorize | the right asked | checks a name and password against the right's rule and keeps a credential |
| 32002 | Deauthorize | none | forgets the session's credentials (closing the padlock) |
| 32003 | SetPMPreferences | energy | one power source's Energy Saver settings |
| 32004 | SetTimeZone | datetime | copies the zone to `/etc/localtime`, records it in `/var/db/zoneinfo`, posts `com.apple.system.timezone` |
| 32005 | SetDate | datetime | `settimeofday(2)`, posts `com.apple.system.clock_set` |
| 32006 | SetNetworkTime | datetime | turns `org.nextbsd.ntpd` on or off, sets the server in `/etc/ntp.conf` |
| 32007 | CreateUser | users | a new account, as `adduser(8)` makes one, plus its home |
| 32008 | DeleteUser | users | removes an account, never the console user or the last administrator |
| 32009 | SetPassword | users, or own-password | sets or removes a password |
| 32010 | SetAdmin | users | adds to or removes from group `admin`, never the last one |
| 32011 | SetAutoLogin | users | the account logged in at startup, or off |
| 32012 | SetLoginWindowOptions | users | name and password fields or a user list; Restart and Shut Down buttons |
| 32013 | CUPSAdmin | printers | adds or removes a driverless printer with `lpadmin(8)` |
| 32014 | CommitNetworkPreferences | network | one network service's IPv4, IPv6 and DNS, through SCPreferences |
| 32015 | SetComputerName | network | ComputerName and LocalHostName, as `scutil --set` |
| 32016 | SetSystemLocale | locale | the system's language in `/etc/login.conf`, then `cap_mkdb` |
| 32017 | UpdateStatus | none (console) | the running or last update job, with progress |
| 32018 | UpdateCheck | update.check | `pkg update`, then `pkg upgrade -n` |
| 32019 | UpdateDownload | update.check | `pkg upgrade -F` into pkg's cache |
| 32020 | UpdateInstall | update | `pkg upgrade` over the running system |
| 32021 | UpdateCancel | update.check | stops a check or download |
| 32022 | UpdateRestart | none (console) | restarts, only while an installed update waits for it |
| 32023 | UpdateStartVersion | update | makes a version the one that starts (boot environments) |
| 32024 | UpdateRemoveVersion | update | removes a version (`bectl destroy -o`) |
| 32025 | UpdateSetKeep | update | how many versions to keep |
| 32026–32029 | reserved | | kept for Update.app |
| 32030 | InstallStart | installer | erases a disk and installs NextBSD on it |
| 32031 | InstallProgress | none (that session) | how that install is going |
| 32032 | InstallRestart | none (that session) | restarts once that install is done |
| 32033 | InstallShutdown | none (that session) | powers off once that install is done |
| 32034 | UsbGrant | usb.device | gives the caller one USB device no kernel driver has (scanners), until it's unplugged |
| 32035 | SetSoundOutput | sound | the output audiod plays to; see [How sound works](How-Sound-Works) |
| 32036 | SetSoundInput | sound | the input audiod records from |

The account operations refuse on a machine joined to a directory server, whose accounts are the server's. The update operations run `pkg(8)` without a shell, with no package names: NextBSD is updated as a whole.

---

## Using it from an app

Apps use the **NBSettings** framework (apps-settings `Frameworks/NBSettings`), never raw Mach:

| Class | What it does |
|---|---|
| `NBAuthorization` | one right: `+authorizationWithRight:`, then `-isAuthorized`, `-needsAuthentication`, `-authorizeUser:password:`, `-relinquish`, `-secondsLeft`, `-consoleUser`, `-userIsAdmin`. `+messageForStatus:` turns a status into a sentence for the user. |
| `NBLockView` | the padlock: "Click the lock to make changes". It asks for a password only when the rule needs one. |
| `NBAuthorizationPanel` | the password panel, or "Allow changes?" for an administrator with no password |
| `NBSettingsHelper` | one class method per operation, taking the `NBAuthorization` for its right and returning a status |

Sound.app's call, for example (`setSoundOutput:authorization:` arrives with [#783](https://github.com/nextbsd/nextbsd/issues/783)):

```objc
NBAuthorization *auth = [NBAuthorization authorizationWithRight:
                            @"org.nextbsd.settings.sound"];
int status = [NBSettingsHelper setSoundOutput:@"NVIDIA (0x00a6) (HDMI/DP 8ch) #2"
                                authorization:auth];
if (status != NBAuthorizationOK)
  NSRunAlertPanel(@"Sound", @"%@", @"OK", nil, nil,
                  [NBAuthorization messageForStatus:status]);
```

If the right's credential has run out, a call returns "authentication needed". The apps then close the padlock and ask again (see Date & Time's `-apply:value:`).

## Status codes

| Code | Name | Meaning |
|---|---|---|
| 0 | `SH_OK` | done |
| 1 | `SH_ERR_NOT_CONSOLE` | the caller isn't in the console session |
| 2 | `SH_ERR_DENIED` | the rule refuses this caller |
| 3 | `SH_ERR_AUTH_NEEDED` | authenticate first |
| 4 | `SH_ERR_AUTH_FAILED` | wrong name or password |
| 5 | `SH_ERR_NOT_ADMIN` | authenticated, but not an administrator |
| 6 | `SH_ERR_UNKNOWN_RIGHT` | no such right |
| 7 | `SH_ERR_INVALID` | an argument out of range |
| 8 | `SH_ERR_UNSUPPORTED` | not on this machine (no printing package, say) |
| 9 | `SH_ERR_FAILED` | the change itself failed; the log says why |
| 10 | `SH_ERR_EXISTS` | an account or group of that name exists |
| 11 | `SH_ERR_LAST_ADMIN` | it would leave no administrator |
| 12 | `SH_ERR_LOGGED_IN` | the account is the console user's |
| 13 | `SH_ERR_BUSY` | another update or install is running |

---

## Adding an operation

Each app ticket that needs a new root-only change adds one operation:

1. **`settingshelper.defs`:** a routine with the next id, typed arguments (a new `type … = array[N] of char` for any string), `out status : int` and `ServerAuditToken audit : audit_token_t`. Its comment says what it does and which right it needs. A matching `SH…` typedef goes in `settingshelper_types.h`.
2. **`sh_mig.c`:** the `_sh_…` handler, which copies strings with `WIRE_STR`, gets the caller with `CALLER`, checks the right with `sh_rights_check`, calls the work function and logs the result.
3. **A work file** `sh_<area>.c`, in the Makefile's `SRCS`: no shell; use `sh_run` with fixed `argv`, `sh_read_file` and `sh_write_file` (atomic), and validate every argument.
4. **The right:** add it to `overlay/System/Library/Security/SettingsRights.plist` with a comment naming the app and operations. Add a rule if none fits.
5. **The man page:** `SettingsHelper.8`, under Operations and FILES.
6. **The client:** copy the `.defs` into apps-settings `Frameworks/NBSettings/mig`, add the call to `NBHelperClient.c` and an `NBSettingsHelper` method.
7. **This page:** add the row to the tables.

Example: SetSoundOutput and SetSoundInput, [nextbsd-userland#705](https://github.com/nextbsd/nextbsd-userland/pull/705).

## Troubleshooting

```sh
tail -f /var/log/SettingsHelper.log      # every request: pid, operation, result or refusal
launchctl list | grep SettingsHelper     # running? (it exits when idle; that's normal)
cat /var/run/loginwindow/*               # who the console user is
```

- **"refused (1)":** the app isn't in the console session. Settings apps must run in the logged-in desktop session, not over SSH.
- **"refused (3)" over and over:** the credential timed out. Click the padlock again.
- **A change seems to do nothing:** look for the operation's result in the log. `9` (`SH_ERR_FAILED`) comes with the underlying error on the line before.
