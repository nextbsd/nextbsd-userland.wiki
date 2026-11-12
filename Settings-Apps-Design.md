# Settings apps: design

How NextBSD's settings work on the WindowServer desktop. Written for [nextbsd/nextbsd#626](https://github.com/nextbsd/nextbsd/issues/626), under **E36 WindowServer desktop** ([nextbsd/nextbsd#623](https://github.com/nextbsd/nextbsd/issues/623)). The desktop as a whole is described in [E36 desktop design](E36-Desktop-Design).

**Decided (2026-11-12):** settings are **separate small apps in `/System/Applications`**, one per area, the way Haiku does it. There's no single System Preferences or Settings app. The apps:

| App | Area |
|---|---|
| Keyboard.app | input layouts and switching, repeat, modifier keys |
| Trackpad.app | tapping, clicking, scrolling, gestures |
| Mouse.app | tracking, scrolling, buttons, double-click |
| Displays.app | resolution, scale, refresh, arrangement, mirroring |
| Sound.app | output and input device, volume, alert sound |
| Network.app | network services, Wi-Fi, DNS, computer name |
| Bluetooth.app | power, pairing, devices, audio |
| Date & Time.app | time zone, network time, clock format |
| Energy.app | sleep timers, battery |
| Users & Login.app | accounts, passwords, automatic login, login window |
| Desktop & Dock.app | Dock, window mode, menu style, minimizing, desktop picture |
| Printers.app | CUPS printers |
| Appearance.app | theme, accent colour, fonts, reduce motion |

This page designs what the apps share, then each app, then the order to build them in. Each app has its own ticket (listed at the end).

## Principles

- **The Darwin way, done small.** Settings live in defaults domains named `org.nextbsd.*`. Changes are announced with notify(3) and distributed notifications. Root-only changes go through an authorization prompt and a privileged helper that launchd starts. NextBSD never uses D-Bus or polkit.
- **Changes apply immediately, as on macOS and Haiku.** There's no Apply button. Each app has **Defaults** and **Revert** buttons, the Haiku way: Revert goes back to the values from when the app opened.
- **The theme sets the defaults and the user overrides them.** This is the `NB*` rule from [nextbsd-theme's `NBDesktopSettings.h`](https://github.com/nextbsd/nextbsd-theme/blob/main/NBDesktopSettings.h), applied to every setting. Every value can go back to "use the default".
- **The apps hold no state of their own.** Each one is a view onto a daemon or a defaults domain. Quitting an app loses nothing, and two apps changing the same thing (Sound.app and the Dock's sound extra, for example) stay consistent, because both follow the same notification.
- **One app, one window.** A crash takes down one area, not all of the settings.

## What the apps can talk to today

Surveyed on 2026-11-12.

### WindowServer ([apps-windowserver](https://github.com/nextbsd/apps-windowserver))

WindowServer's settings are in `server/config.c`. They're read once at startup: built-in defaults, then `/System/Library/Preferences/org.nextbsd.WindowServer.plist`, then `WS_<Key>` environment variables, then the command line. Nothing is per user. **Nothing can change while it runs:** there's no request for it, and SIGHUP shuts the server down.

If the in-memory settings could change, here is how much work each group needs to take effect:

| Settings | What a change needs |
|---|---|
| `PointerSpeed` (libinput accel), `ScrollSpeed`, `NaturalScrolling`, `MomentumScrolling`, `ClickThrough`, `RaiseOnClick` | `ScrollSpeed`, `NaturalScrolling`, `MomentumScrolling`, `ClickThrough` and `RaiseOnClick` are read on every event, so they're **live as soon as the value changes**. `PointerSpeed` is set per device when the device is added. |
| `TapToClick`, `TapToDrag`, `ThreeFingerDrag`, `SecondaryClick` | Set per libinput device when the device is added (`input.c`). A change needs a loop that applies them again to every device. |
| `KeyboardLayout`, `KeyboardVariant`, `KeyboardOptions`, `KeyboardModel`, `KeyRepeatDelay`, `KeyRepeatInterval` | Compiled into the xkb keymap at startup (`keyboard.c`). A change needs the keymap rebuilt and `WS_EVENT_KEYMAP` sent again. The protocol already says it's resent "if the server's keymap changes", and it carries the repeat values. |
| `MinimizeIntoDock`, `ReduceMotion`, `StartKeyShowsOverview` | Server-wide only. Making minimize-into-Dock per user is [apps-windowserver#27](https://github.com/nextbsd/apps-windowserver/issues/27). |
| Display mode | There's no mode setting at all: `drm.c` takes the first connected connector and its preferred mode. Multiple outputs and `WS_EVENT_SCREEN_CHANGED` are [apps-windowserver#10](https://github.com/nextbsd/apps-windowserver/issues/10). |

**Several layouts already work in principle.** xkbcommon handles a layout list like `us,gr` together with a `grp:` switching option, so a system plist with `KeyboardLayout = us,gr` and `KeyboardOptions = grp:alt_shift_toggle` should switch layouts today, after a restart. Key events reach the `nextbsd` backend as keysyms, so GNUstep apps follow the active layout without changes. What's missing:

- applying a change live;
- a per-user layout list;
- a request to choose a layout, and an event saying which layout is active, so an Input menu can show and set it.

**Checking who is asking.** WindowServer already checks the caller's identity: `dock_may_list()` in `dock.c` uses the Mach audit trailer and `console_user()`. The settings request reuses that check.

### NextBSD daemons ([nextbsd-userland](https://github.com/nextbsd/nextbsd-userland))

| Area | Interface today | Root? | Change notification | Gaps |
|---|---|---|---|---|
| Network | `libSystemConfiguration`: SCDynamicStore, SCPreferences, SCNetworkSet/Service/Interface/Protocol, `SCPreferencesSetComputerName`/`SetLocalHostName`. Settings are stored in `/Local/Library/Preferences/SystemConfiguration/preferences.plist`. | Reading is open. `SCPreferencesCommitChanges` writes a root-owned directory. | SCDynamicStore keys; `com.apple.system.config.network_change`; `com.apple.system.hostname` | none for the app |
| Wi-Fi | Mach service `org.nextbsd.wlan`, MIG `src/WLAN/wlan.defs`: scan, scan entries, connect (including EAP), disconnect, status. State is published in `State:/Network/Interface/<if>/AirPort`. The Dock's Wi-Fi extra uses wlan(8). | No caller check at all. | SCDynamicStore | No call to list or forget known networks. |
| Bluetooth | Mach service `org.nextbsd.bluetooth`, MIG `src/Bluetooth/bluetooth.defs`: power, discoverable, scan, pair, confirm pairing, unpair, connect, disconnect, autoconnect, audio route, volume and policy. | Only raw HCI commands need root. | `org.nextbsd.bluetooth.{adapter,scan,pairing,device,firmware,audio}`; `State:/Bluetooth/...` | Check whether the MIG client stubs and header are installed for apps. |
| Energy | libIOKit `IOPMCopyPMPreferences` / `IOPMSetPMPreferences`, IOPowerSources (served by powerd); `pmset` | Setting needs root (`kIOReturnNotPrivileged`). | `kIOPMPrefsChangeNotify`; `com.apple.system.powersources.*` | Hibernation and Low Power Mode aren't built. |
| Accounts | libds (`src/libds`): user and group create, change and delete over `/Local/Library/DirectoryServices/{Users,Groups}.plist`; adduser, pw, rmuser, passwd, chpass | Yes | none | libds is internal (not installed). There's no automatic-login setting: `autologin-user` only logs in a single passwordless `admin`, once per boot. |
| Time | `tzsetup <zone>` (writes `/etc/localtime` and `/var/db/zoneinfo`); ntpd is `org.nextbsd.ntpd`, shipped disabled | Yes | none posted | No time-zone change notification. |
| Sound | The OSS mixer (`/dev/mixer` ioctls) and `hw.snd.default_unit`, as the Dock's sound extra does. Bluetooth headsets appear as `virtual_oss` devices. | Volume no; choosing the output (the sysctl) yes | none: the Dock polls | No audio daemon. |
| Printers | Apple CUPS 2.3.4 ([nextbsd-printing-support](https://github.com/nextbsd/nextbsd-printing-support)): `libcups`, `lpadmin`, `org.nextbsd.cupsd`, DNS-SD through mDNSResponder | Admin operations need the `_lpadmin` or `admin` group. | CUPS notifications / polling | Filters and drivers aren't finished. Printing is an optional package. |
| Notifications | `libnotify` in `/usr/lib/system`. NextBSD names are `org.nextbsd.<subsystem>.<event>`. | none | none | `notify_register_file_descriptor` fails on NextBSD today. The Dock's extras work around it with a dispatch queue and a pipe (`DockExtraNotify.h`). |
| Authorization | **None.** There's no Security framework, no authd, no `AuthorizationCreate` and no SMJobBless. Daemons that check identity read the Mach audit token, as configd's `session_has_root_access` and bluetoothd do. | | | All of it is designed below. |

### Prior art and licences

- **gershwin-components panes** ([gershwin-desktop/gershwin-components](https://github.com/gershwin-desktop/gershwin-components)):
  - **Licence:** all 14 `.prefPane` bundles (Keyboard, Mouse, Display, Sound, Energy, Network, Printers, Bluetooth and others) and `SudoAskPass` are **BSD-2-Clause** (© Simon Peter). They can be reused with the copyright notice kept.
  - **How they work:** they build their UI in code and apply settings through X11 tools (`setxkbmap`, `xinput`, XRandR) and `sudo -A` with a GUI askpass.
  - **What NextBSD keeps:** the UI layout and the lists. NextBSD replaces both mechanisms: WindowServer takes the place of the X11 tools, and the helper below takes the place of sudo.
- **gershwin-components#141** (athpanos, multiple keyboard layouts):
  - **Status:** closed unmerged. Gershwin chose one layout matching the printed keys.
  - **What it has:** an Input Sources list with + and −, an add sheet with a filter field listing every layout and variant from `base.lst`, a limit of 4 (the XKB group limit), comma-joined `layout`/`variant`, and a change notification. It has no Input menu and no switching shortcut.
  - **Licence:** BSD-2-Clause, adding "© 2026 Παναγιώτης Ἀθανασιάδης". It can be reused with both copyright lines kept. **This is Keyboard.app's starting point.**
- **GNUstep SystemPreferences:**
  - **Licence:** the app is GPL-2.0+, and Gershwin's `gershwin-systempreferences` is a copy of it. The PreferencePanes framework (`NSPreferencePane`) is LGPL-2.1+.
  - **Not used:** separate apps need no pane host or pane API, so none of it is needed.
  - **If pane bundles are ever wanted** (for third parties), NextBSD would reimplement the small `NSPreferencePane` API under BSD-2.
- **Haiku:** each preference is its own app in `/boot/system/preferences`. It writes its own settings file and talks to a server (`input_server`, `app_server`, `media_server`) with messages. Changes apply immediately, and every app has Revert and Defaults. **This is the model.**
- **macOS System Settings:**
  - **Grouping:** Network, Wi-Fi, Bluetooth / Sound, Displays, Energy / Keyboard, Mouse, Trackpad, Printers / Desktop & Dock, Appearance / Users & Groups, Lock Screen, Date & Time (under General). The apps above follow it, one app per macOS sidebar area that applies.
  - **Privilege:** the UI is unprivileged, and Authorization Services checks rights from the authorization database (`system.preferences.*` and others). The lock icon is `SFAuthorizationView`. The work is done by a root helper launched by launchd and reached over IPC, which checks the authorization again.
- **Code NextBSD can't use:** the Dock ([apps-dock](https://github.com/nextbsd/apps-dock)) is GPL-3.0, so the settings apps don't include its headers. Desktop & Dock.app talks to the Dock only through defaults and notifications.

## The shared pieces

### 1. NBSettings.framework

A small Objective-C framework that every settings app links. Its licence is BSD-2-Clause.

**Reading and writing settings.** `NBSettings` reads and writes `org.nextbsd.*` defaults with the theme-default/user-override rule, extending `NBDesktopSetting()` from one key to any key:

1. **The user's value:** the app's domain in the user's defaults (`org.nextbsd.Keyboard`, `org.nextbsd.WindowServer`…), or `NSGlobalDomain` for the existing `NB*` desktop keys.
2. **The theme's default:** the same key in the active GSTheme's `Info.plist`.
3. **The system default:** `/Local/Library/Preferences/<domain>.plist`, then `/System/Library/Preferences/<domain>.plist`.
4. **The built-in default:** compiled in.

Values are checked against an allowed list or range, so a bad value falls through to the next level. `-resetToDefault:` deletes the user's value, which is what "use theme default" and the Defaults button do.

**Announcing changes.** After every write, `NBSettings` posts:

- **for daemons and anything without GNUstep:** notify(3) `org.nextbsd.SettingsChanged`, and `org.nextbsd.SettingsChanged.<domain>`, with the state set to a generation number;
- **for GNUstep apps:** the distributed notification `org.nextbsd.SettingsChanged`, whose userInfo has `domain` and `keys`;
- **for the four desktop keys:** the existing `org.nextbsd.DesktopSettingsChanged`, unchanged, so the Dock, Workspace and libs-back keep working.

**Listening for changes.** `NBSettingsObserver` delivers both kinds on the main run loop. It uses the dispatch-queue-and-pipe trick from `DockExtraNotify.h` until `notify_register_file_descriptor` works.

**Talking to WindowServer.** `NBWindowServerSettings` wraps the settings request (part 2) and its reply.

**Privilege.** `NBAuthorization` and `NBAuthorizationPanel` are the client side of the helper (part 3). Apps never ask for privilege any other way.

**The common look.** `NBSettingsApp`, `NBSettingsWindow` and `NBSettingsSection` provide the shared look (below). `NBSettingsApp` is the shared app delegate: standard menus, one window, Defaults and Revert, and opening on a given section.

### 2. A WindowServer "settings changed" request

Ticketed in [apps-windowserver](https://github.com/nextbsd/apps-windowserver).

- **The request:** `WS_MSG_SET_SETTINGS`, a list of `(key, typed value)` pairs using the key names WindowServer already has.
  - **Accepted from** the console user's session only: the same audit-trailer check as `dock_may_list()`, plus root and WindowServer's own uid.
  - **Refused:** server-only keys (`DRMDevice`, `User`, `Group`, `SocketPath`, `AllowTerminate`…) get `EPERM`. Unknown keys get `EINVAL`.
- **The layers:** WindowServer keeps the system plist values as its base and the session's values on top. At logout (when the console user changes) it drops the session's values and goes back to the base, so the login panel always uses the system keyboard and pointer settings.
- **Applying a change:**
  - Settings read per event just update the in-memory config.
  - The libinput settings are applied again to every device.
  - Keyboard settings rebuild the keymap. WindowServer resends `WS_EVENT_KEYMAP` (which also carries the repeat values) to `WS_CONNECT_XKB` clients and swaps the state the server uses for its own key translation.
- **Who sends the user's settings:**
  - **At login:** the session sends the user's `org.nextbsd.WindowServer` defaults once. That's a step in loginwindow's session start, or a small LaunchAgent; the ticket decides which.
  - **Afterwards:** the settings apps send each change.
- **Layout selection:** `WS_MSG_SET_KEYBOARD_LAYOUT` (an index into the layout list), and `WS_EVENT_KEYBOARD_LAYOUT` to Dock connections and tools whenever the active group changes (including through the `grp:` key). The Input menu needs both.
- **Reading back:** `WS_MSG_GET_SETTINGS`, so apps show what's in effect, not only what's saved.
- **Saving system-wide:** writing the system plist ("use for the login window too") isn't part of this request. It goes through the helper, and the request then applies the result.

Key names stay identical across the system plist, the `WS_` environment variables, the request and the user's `org.nextbsd.WindowServer` domain. That way one setting has one name everywhere.

New WindowServer keys the apps need are listed per app below and in each app's ticket. Examples: left-handed buttons, accel profile, separate mouse and trackpad speed, and the display mode.

### 3. The privileged helper and authentication panel

This follows Darwin's shape: Authorization Services plus a launchd-run helper. It's sized to what NextBSD has: launchd, Mach audit tokens, PAM and libds. There is **no polkit, no D-Bus and no sudo.**

**The helper.** `org.nextbsd.SettingsHelper` is a launchd daemon running as root, with a `MachServices` entry, started on demand and exiting when idle.

- **Operations:** its MIG interface offers **typed operations only, never a shell command or a path to write.** Examples:
  - set the time zone, set the date, turn network time on or off;
  - commit SystemConfiguration preferences;
  - set the power-management preferences;
  - set the sound output;
  - create, change or delete a user; set automatic login;
  - write the WindowServer system plist;
  - CUPS admin.
- **Who may call:** each operation reads the caller's audit token. The caller has to be in the console user's audit session, or be root.
- **Rights:** each operation names a **right**, `org.nextbsd.settings.<area>`. The rules are in `/System/Library/Security/SettingsRights.plist`, which a site can override in `/Local/Library/Security/`. It has the shape of Darwin's authorization database:

  | Rule | Meaning |
  |---|---|
  | `allow` | anyone in the console session |
  | `is-admin` | the console user is in group `admin` |
  | `authenticate-admin` | an admin's name and password, checked with PAM |
  | `authenticate-session-owner` | the user's own password |

  Each rule has a `timeout`; the default is 300 seconds, as on macOS. A credential is cached per audit session for that long, so one unlock covers several changes.
- **Passwords:** the helper checks them with PAM, service `authorization`, as on Darwin (`/etc/pam.d/authorization`). It never stores them.

**The panel.** `NBAuthorizationPanel` is the lock button and prompt.

- **The lock:** each window that has root-only controls shows a lock at its bottom left: "Click the lock to make changes." Locked controls are disabled.
- **Unlocking:** the app asks the helper for the right. If the rule says authenticate, the panel asks for name and password, the same panel loginwindow uses, styled by the theme, and sends them to the helper over Mach. The helper answers yes or no, and the lock opens for the rule's timeout.
- **Passwordless accounts:** the default `admin` account has no password. For an admin with no password, the panel shows "Allow changes?" with **Allow** and **Cancel** instead of a password field. This needs a decision (see Open questions).

**Later, the full Darwin version.** The helper's rights checks and the panel can move into a system `authd` with a separate SecurityAgent process, so the password never passes through the app, and an `AuthorizationCreate`/`AuthorizationCopyRights` API. Apps call only `NBAuthorization`, so that move doesn't change them. It isn't needed for the first apps.

**Changes users can make without the helper:** volume, Bluetooth pairing, joining a Wi-Fi network, display modes (through WindowServer) and every per-user setting.

**Not the settings apps' job:** wland and bluetoothd currently accept changes from any local user. Limiting them to the console user (an audit-token check like configd's) belongs in the daemons. It's noted as an open question, not a settings ticket.

### The common look

- **One window per app:**
  - **Title:** the app's name.
  - **Size:** fixed. The window grows only if a section needs it.
  - **Layout:** no toolbar and no sidebar. Grouped boxes, NeXT style, are laid out by `NBSettingsSection`.
  - **Tabs:** an app with more than one area (Keyboard: Input Sources, Keyboard, Shortcuts) uses a plain tab view, nothing more.
- **The bottom row:** the lock (only when needed) at the left; **Defaults** and **Revert** at the right.
- **The NextBSD theme:** the apps draw nothing custom, so another theme restyles them too. The icons come from the theme, one per app, the way macOS gives each pane an icon.
- **Menus:** the standard GNUstep menus (Info, Edit, Windows, Services, Hide, Quit), and no Document menu. The window opens at launch, and closing it quits the app. Each app shows in the Dock while running, like any app.
- **Opening a section:** each app takes `-NBSettingsSection <name>` on the command line and `openURL:` with `x-nextbsd-settings://keyboard/input-sources`. That lets the Dock extras and Workspace Help open the right place.

## Discovery: how users find the apps

| Where | What |
|---|---|
| **`/System/Applications`** | All 13 apps. Workspace's Applications view shows them. Each `Info.plist` carries `NBSettingsApp = YES` and an `NBSettingsGroup` (Hardware, Network, System, Personal). |
| **Workspace "Settings" menu** | A submenu of Workspace's Info menu (and its Mac-menu-bar equivalent) built from the apps with `NBSettingsApp`, grouped by `NBSettingsGroup`. It's the one-click list a single Settings app would have given, without the app. Third-party settings apps appear there by setting the same key. |
| **Dock extras** | Each status extra's menu ends with "*Area* Settings…": Wi-Fi → Network.app (Wi-Fi section), Sound → Sound.app, battery → Energy.app, clock → Date & Time.app, and later Bluetooth and the Input menu → Keyboard.app. A double-click on an extra opens the same app (`-dockExtraOpen:`, which the DockExtra API already has). |
| **The Dock's own menu** | "Dock Settings…" opens Desktop & Dock.app. |
| **Workspace Preferences** | Keeps file-viewer options and gets a "Desktop & Dock…" button (see that app). |
| **Workspace Help** | A "Settings" page listing each app and what it covers, linked from the Help menu. Each app's Help item opens its section there. |
| **Terminal** | `open -a Keyboard` works like any app. |

Spotlight-style search over settings is out of scope. If it comes later, it can index the `NBSettingsSection` names that each app lists in its `Info.plist` (`NBSettingsSections`).

## The apps

**Legend:** **Live** means it takes effect immediately. **Restart** means it takes effect next time the thing restarts. **Priv** means the helper right needed.

### Keyboard.app (first)

- **Input Sources:**
  - **The list:** from #141, with + and −, the add sheet with search over `base.lst`/`evdev.xml` from xkeyboard-config, and drag to reorder. At most 4 (the XKB group limit).
  - **Switching:** the switching shortcut is a choice of XKB `grp:` options (Control+Space, Alt+Shift, Caps Lock, Win+Space); the default proposal is Control+Space, as on macOS.
  - **"Show Input menu in Dock":** the **Input menu** is a Dock extra, `Input.dockextra`, in apps-dock. It shows the active layout's short name (EN, ΕΛ) and lists the layouts to choose from.
  - **"Use these layouts at the login window too"** (Priv).
- **Keyboard:** key repeat rate and delay; Caps Lock behaviour (Control, Escape, off, normal); swap Command and Option for PC keyboards (`altwin:swap_alt_win`). These are XKB options added to the list.
- **Shortcuts:** later, once GNUstep key bindings and WindowServer's own shortcuts (overview, workspaces) are configurable. It lists them read-only at first.
- **Data:** the user's `org.nextbsd.WindowServer` domain: `KeyboardLayout` (`us,gr`), `KeyboardVariant` (`,`), `KeyboardOptions`, `KeyRepeatDelay` and `KeyRepeatInterval`. Display names go in `org.nextbsd.Keyboard` `InputSources`. WindowServer's system plist is the default.
- **Mechanism:** `WS_MSG_SET_SETTINGS`, then `WS_MSG_SET_KEYBOARD_LAYOUT` and `WS_EVENT_KEYBOARD_LAYOUT` for the menu.
- **Live:** everything.
- **Priv:** only the login-window copy.
- **Needs:** the framework; the WindowServer request; the Input extra in apps-dock.
- **X11 apps:** they follow through the keymap event apps-windowserver#5 already sends, plus E37.
- **Licence:** #141's code is reused under BSD-2, keeping the Simon Peter and athpanos copyright lines.

### Trackpad.app

- **Point & Click:**
  - tap to click; tap and drag; three-finger drag;
  - secondary click (two fingers, bottom-right corner or off);
  - tracking speed.
- **Scroll & Zoom:** natural scrolling, momentum, scroll speed; pinch and smart zoom once [apps-windowserver#17](https://github.com/nextbsd/apps-windowserver/issues/17) lands.
- **More Gestures:** workspaces (three-finger swipe, [#13](https://github.com/nextbsd/apps-windowserver/issues/13)), the overview (three fingers up), show desktop and Applications ([#18](https://github.com/nextbsd/apps-windowserver/issues/18)). Each has an on/off switch, added as each gesture lands.
- **Data:** the existing WindowServer keys `TapToClick`, `TapToDrag`, `ThreeFingerDrag`, `SecondaryClick`, `NaturalScrolling`, `MomentumScrolling`, `ScrollSpeed` and `PointerSpeed`. New keys:
  - per-class speed: `TrackpadSpeed`, separate from the mouse;
  - one switch per gesture.
- **Live:** everything.
- **Priv:** none.
- **Needs:** the framework and the WindowServer request. A device query (is there a touchpad?) lets the app say "No trackpad found" instead of showing dead controls. That's a small addition to the WindowServer ticket.

### Mouse.app

- **Settings:**
  - tracking speed; pointer acceleration (on, or flat);
  - scroll direction (natural) and speed;
  - primary button (left or right handed);
  - double-click speed.
- **Data:** WindowServer `PointerSpeed`, `ScrollSpeed` and `NaturalScrolling` exist. New WindowServer keys are `MouseSpeed`, `MouseAccelProfile` (libinput `adaptive`/`flat`) and `LeftHanded` (libinput left-handed). Double-click speed is a GNUstep default in `NSGlobalDomain`, read by the backend and AppKit.
- **Natural scrolling:** shared between mouse and trackpad, as on macOS, since WindowServer has one key. Splitting it would need a second key.
- **Live:** everything. Double-click speed takes effect in newly launched apps, unless the backend rereads it on `org.nextbsd.SettingsChanged`, which it should.
- **Priv:** none.
- **Needs:** the framework, the WindowServer request and the three new keys.

### Desktop & Dock.app

- **Desktop:**
  - window mode (stacking or tiling, with the tiling layout, gaps and border once [apps-windowserver#20](https://github.com/nextbsd/apps-windowserver/issues/20) lands);
  - menu style (NeXT, in-window, Mac menu bar);
  - the desktop picture (InnerSpace's defaults).
- **Dock:**
  - position (right, left, top, bottom);
  - size;
  - minimize style (NeXT miniwindows, WindowServer previews, into the Dock);
  - show and order the status extras;
  - Start key shows the overview.
- **Data:** the `NB*` keys in `NSGlobalDomain` (`NBDockPosition`, `NBWindowMode`, `NBMenuStyle`, `NBMinimizeStyle`), the Dock's own domain for size and extras, InnerSpace's domain, and `StartKeyShowsOverview` through the WindowServer request. Each has a "Use theme default" choice.
- **Live:** everything. The Dock, Workspace and libs-back already follow `org.nextbsd.DesktopSettingsChanged`. Minimize-into-Dock per user needs [apps-windowserver#27](https://github.com/nextbsd/apps-windowserver/issues/27).
- **Priv:** none.
- **Overlap with Workspace Preferences** ([apps-workspace#21](https://github.com/nextbsd/apps-workspace/issues/21)). It already writes the four `NB*` keys. **Proposal:** Desktop & Dock.app becomes their home, and Workspace Preferences keeps its section, rewired to a "Desktop & Dock…" button so there's one place to set them. Both read the same keys with the same rule, so nothing breaks while both exist.
- **Name:** the app is named "Desktop & Dock", not "Dock", because the Dock process is already an app, and the settings app covers more than the Dock.
- **Licence:** the app must not include the Dock's GPL headers. It uses only defaults keys and notifications.

### Appearance.app

- **Settings:**
  - the theme (GSTheme from `Library/Themes` in each domain);
  - accent and highlight colour;
  - fonts: system, bold, fixed-pitch, and their size;
  - reduce motion; reduce transparency (once [apps-windowserver#19](https://github.com/nextbsd/apps-windowserver/issues/19) adds transparency);
  - a dark appearance later, if the theme gets one.
- **Data:** GNUstep's `GSTheme`, `NSFont*` and `NSUserFontSize` keys in `NSGlobalDomain`; NextBSD keys `NBAccentColor` and `NBReduceTransparency`; WindowServer `ReduceMotion` through the request (per user).
- **Live:** reduce motion is live. The theme and fonts apply to newly launched apps. Running apps would need GNUstep's theme switching on `SettingsChanged`, and the ticket tests whether that's reliable before promising it.
- **Priv:** none.
- **Needs:** the framework. The accent colour needs nextbsd-theme support, a separate small ticket when this app is picked up.

### Date & Time.app

- **Date & Time:** set automatically (network time on or off), the server, and the date and time by hand when automatic is off.
- **Time Zone:** a searchable list from `/usr/share/zoneinfo`. A map can come later.
- **Clock:** 24-hour, seconds, date in the Dock's clock extra (the clock extra's defaults).
- **Mechanism:** helper operations `SetTimeZone` (the `tzsetup` logic, then post Darwin's `com.apple.system.timezone`), `SetNetworkTime` (enable or disable `org.nextbsd.ntpd` through launchd and write the server to `ntp.conf`), and `SetDate` (`settimeofday`, then post `com.apple.system.clock_set`).
- **Live:** everything. Apps follow the time-zone notification; GNUstep's NSTimeZone needs `+resetSystemTimeZone` on it, and the framework's observer does that.
- **Priv:** `org.nextbsd.settings.datetime` (`authenticate-admin`). The clock format needs none.
- **Needs:** the framework, the helper, and the Dock clock extra reading its format keys live.

### Sound.app

- **Output:** the device list (`pcmN` and `virtual_oss` Bluetooth devices), volume and mute.
- **Input:** device and level.
- **Sound Effects:** alert sound and alert volume; "show volume in Dock".
- **Mechanism:**
  - volume and mute: `/dev/mixer` ioctls, as user, the way the Dock's sound extra does it;
  - choosing the output: helper `SetSoundOutput` (`hw.snd.default_unit`), then post `org.nextbsd.sound.output`;
  - the alert sound: an `NSGlobalDomain` key the backend's `NSBeep` reads.
- **Live:** yes. The Dock's sound extra still polls the mixer, since OSS posts no level changes.
- **Priv:** `org.nextbsd.settings.sound` (proposed `is-admin`, no password: it's a desktop machine's own speakers) for the output device only.
- **Needs:** the framework and the helper. There's no audio daemon. A coreaudiod-style service is a separate, later question and not needed for this app.

### Energy.app

- **Settings:**
  - turn the display off after;
  - sleep after (on battery and on power adapter);
  - wake for network access, if supported;
  - battery status and health (IOPowerSources);
  - "show battery in Dock";
  - scheduled start and wake later (AutoWake).
- **Mechanism:**
  - reading: `IOPMCopyPMPreferences` and IOPowerSources as user;
  - writing: helper `SetPMPreferences` (`IOPMSetPMPreferences` as root); powerd follows `kIOPMPrefsChangeNotify`.
- **Live:** yes.
- **Priv:** `org.nextbsd.settings.energy` (`authenticate-admin`).
- **Needs:** the framework and the helper. Hibernation and Low Power Mode stay hidden until they're built.

### Bluetooth.app

- **Settings:**
  - Bluetooth on or off; discoverable while the window is open;
  - the device list (paired and nearby) with Connect, Disconnect and Remove;
  - pairing, with the PIN or passkey confirmation sheet;
  - audio route and autoconnect per headset.
- **Mechanism:** bluetoothd's existing MIG API and its `org.nextbsd.bluetooth.*` notifications. **bluetoothd already has the API this needs**; nothing has to be added for a first version.
- **Live:** yes.
- **Priv:** none today, since bluetoothd lets any user pair. See Open questions.
- **Needs:**
  - the framework;
  - the bluetoothd MIG client stubs and header installed for apps, if they aren't;
  - a Bluetooth Dock extra later.

### Network.app

- **The services list:** Ethernet, Wi-Fi, and others, with status lights.
- **Per service:**
  - IPv4: DHCP or manual;
  - IPv6: automatic or manual;
  - DNS servers and search domains;
  - the hardware address.
- **Wi-Fi:** on or off, the current network, join another network (including WPA Enterprise), and the known networks.
- **Computer name:** ComputerName and LocalHostName.
- **Mechanism:**
  - **reading:** `SCPreferences` and `SCDynamicStore` as user;
  - **changing services:** edit an SCPreferences copy, then helper `CommitNetworkPreferences` (commit and apply as root);
  - **Wi-Fi joins:** through `org.nextbsd.wlan` directly, as the Dock extra does;
  - **the names:** helper `SetComputerName`.
- **Live:** yes, through configd.
- **Priv:** `org.nextbsd.settings.network` (`authenticate-admin`) for services and names. Joining Wi-Fi needs none.
- **Needs:**
  - the framework and the helper;
  - **wland list and forget calls** for known networks (a nextbsd-userland ticket when this app starts; until then the section is left out);
  - the MIG client stubs installed for apps.

### Users & Login.app

- **Users:** the list with name, full name and admin, plus picture later. Add a user (full name, short name, password or none, admin), delete (keep or delete the home in `/Local/Users/<name>`), change a password, and make or unmake an admin.
- **Login Options:** automatic login (off or a user), the login window showing a list or name and password fields, and Restart and Shut Down buttons on the login window.
- **Mechanism:** helper operations backed by libds (`CreateUser`, `DeleteUser`, `SetPassword`, `SetAdmin`, `SetAutoLogin`, `SetLoginWindowOptions`). libds stays internal, and the helper links it. A user changing their own password uses PAM with `authenticate-session-owner`.
- **Live:** the users are. Login options apply at the next login window.
- **Priv:** `org.nextbsd.settings.users` (`authenticate-admin`).
- **Needs:**
  - the framework and the helper;
  - **an automatic-login setting**: today `autologin-user` only logs in a single passwordless `admin`. The setting would be a key in `org.nextbsd.loginwindow.plist` read by autologin-user and loginwindow (a nextbsd-userland plus apps-loginwindow ticket);
  - loginwindow options keys;
  - the user-accounts work in E18 for anything beyond local accounts.

### Printers.app

- **Settings:**
  - the printer list with status and queue;
  - add a printer: nearby DNS-SD/IPP Everywhere printers, or by address;
  - remove a printer; set the default printer;
  - options: paper size, two-sided.
- **Mechanism:**
  - libcups (`cupsGetDests2`, IPP requests to `cupsd`, browsing through mDNSResponder);
  - add and remove through helper `CUPSAdmin` (IPP as root);
  - the default printer is per user (`lpoptions`), with no helper.
- **Live:** yes.
- **Priv:** `org.nextbsd.settings.printers` (`is-admin`; CUPS's own rule is the `_lpadmin`/`admin` group).
- **Needs:** the framework, the helper, and the filters and drivers in nextbsd-printing-support for anything but driverless printers.
- **Packaging:** Printers.app ships with the optional printing package, not with the desktop's core, since printing is optional.

### Displays.app (last)

- **Settings:**
  - resolution (as "Larger text … More space" plus a full list), scale (1×, 2×, and fractional later) and refresh rate, per display;
  - the arrangement of several displays; the main display; mirroring;
  - Night Shift-style colour temperature later;
  - the "Keep these settings?" countdown that reverts after 15 seconds.
- **Data:** WindowServer stores per-display settings keyed by EDID, in its own file (`/Local/Library/Preferences/org.nextbsd.WindowServer.Displays.plist`, as macOS keeps a WindowServer displays plist).
- **Live:** yes, once WindowServer can do it.
- **Priv:** none. The console user may change displays, and WindowServer (root/`_windowserver`) saves the file.
- **Blocked on WindowServer:**
  - mode listing and mode setting (`WS_MSG_DISPLAY_LIST`, `WS_MSG_DISPLAY_SET_MODE`);
  - multiple outputs;
  - `WS_EVENT_SCREEN_CHANGED` to clients, with the backend resizing its screen ([apps-windowserver#10](https://github.com/nextbsd/apps-windowserver/issues/10));
  - a backing scale factor in the `nextbsd` backend for 2×.

## Order

1. **Shared:** NBSettings.framework and the WindowServer settings request, in parallel.
2. **Keyboard.app**, with the Input menu extra. That's the English/Greek case from [discussion #614](https://github.com/orgs/nextbsd/discussions/614).
3. **Trackpad.app, then Mouse.app.** Both are almost entirely WindowServer keys that exist today.
4. **Desktop & Dock.app and Appearance.app.** These are pure defaults with no new mechanism.
5. **The privileged helper and authentication panel**, then **Date & Time.app** and **Sound.app**, the cheapest users of the helper.
6. **Energy.app, Bluetooth.app, Network.app.** Their daemons exist; Network also needs wland's known-networks calls.
7. **Users & Login.app** (needs the automatic-login setting), **Printers.app** (needs CUPS filters) and **Displays.app** (needs WindowServer mode setting), last.

## Where the code lives

**Recommended: one repo, [`nextbsd/apps-settings`](https://github.com/nextbsd/apps-settings)** (not created yet). It would hold:

- `Frameworks/NBSettings`;
- `Helper/` (SettingsHelper and its launchd plist and rights file);
- one directory per app.

Its licence is BSD-2-Clause. It's one package for the core apps, with Printers.app split into the printing package. This is how gershwin-components holds its panes.

- **For one repo:**
  - the framework, the helper's MIG interface and 13 small apps change together, so one pull request can add a helper operation and the app that uses it;
  - one CI and one package;
  - the same look everywhere, with no version skew between framework and apps;
  - small apps don't each pay for a repo, CI workflow and release.
- **For one repo per app** (`apps-keyboard`, `apps-displays`…): each app ships on its own schedule, which matters little here, since they all ship with the desktop. The cost is 13 repos plus one for the framework, and coordinated releases whenever the framework or helper changes.
- **The name** follows the existing `apps-*` repos (apps-windowserver, apps-dock, apps-workspace, apps-loginwindow).

Until the repo is chosen, the tickets are in nextbsd/nextbsd.

## Tickets

All are sub-issues of E36 ([nextbsd/nextbsd#623](https://github.com/nextbsd/nextbsd/issues/623)), from [#626](https://github.com/nextbsd/nextbsd/issues/626).

**Shared:**
- [nextbsd/nextbsd#627](https://github.com/nextbsd/nextbsd/issues/627): NBSettings framework and the settings repo
- [nextbsd/apps-windowserver#28](https://github.com/nextbsd/apps-windowserver/issues/28): settings request, live and per user, plus layout switching
- [nextbsd/nextbsd#628](https://github.com/nextbsd/nextbsd/issues/628): privileged helper and authentication panel

**Apps, in build order:**
1. [#629](https://github.com/nextbsd/nextbsd/issues/629) Keyboard.app
2. [#630](https://github.com/nextbsd/nextbsd/issues/630) Trackpad.app
3. [#631](https://github.com/nextbsd/nextbsd/issues/631) Mouse.app
4. [#632](https://github.com/nextbsd/nextbsd/issues/632) Desktop & Dock.app
5. [#633](https://github.com/nextbsd/nextbsd/issues/633) Appearance.app
6. [#634](https://github.com/nextbsd/nextbsd/issues/634) Date & Time.app
7. [#635](https://github.com/nextbsd/nextbsd/issues/635) Sound.app
8. [#636](https://github.com/nextbsd/nextbsd/issues/636) Energy.app
9. [#637](https://github.com/nextbsd/nextbsd/issues/637) Bluetooth.app
10. [#638](https://github.com/nextbsd/nextbsd/issues/638) Network.app
11. [#639](https://github.com/nextbsd/nextbsd/issues/639) Users & Login.app
12. [#640](https://github.com/nextbsd/nextbsd/issues/640) Printers.app
13. [#641](https://github.com/nextbsd/nextbsd/issues/641) Displays.app

## Open questions

1. **Repo:** `nextbsd/apps-settings` monorepo (recommended) or one repo per app?
2. **Passwordless admin:** with the default no-password `admin`, should the lock ask "Allow changes?" with no password, or should root-only settings require setting a password first?
3. **Rights for Wi-Fi and Bluetooth:** wland and bluetoothd accept changes from any local user today. Limit them to the console user, as configd and WindowServer do?
4. **Workspace Preferences:** move the four desktop keys to Desktop & Dock.app and leave a button in Workspace (proposed), or keep them in both?
5. **App file names:** `Date & Time.app` and `Users & Login.app` have spaces and `&` in the bundle name. Keep them exactly, with gnustep-make's `APP_NAME` handling to be checked, or use `DateTime.app` with the display name "Date & Time"?
6. **Layout switching shortcut default:** Control+Space (macOS), Alt+Shift (common on PC keyboards), or Win+Space?
7. **Login window keyboard:** should the login panel use the system layouts only, or remember the last user's layout list?
