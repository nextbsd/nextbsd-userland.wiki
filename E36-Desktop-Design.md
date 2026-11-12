# E36 desktop design: Dock, windows, gestures, tiling and settings

How the NextBSD desktop on WindowServer looks and behaves. These are the decisions made on 2026-11-11, written down so they're in one place. Each item links to its ticket in **E36 WindowServer desktop** ([nextbsd/nextbsd#623](https://github.com/nextbsd/nextbsd/issues/623)).

The visual design (colours, title bars, the login panel) is in the *NextBSD Desktop Theme: Implementation Plan* document. X11 apps on WindowServer are planned separately in [E37](https://github.com/nextbsd/nextbsd/issues/625).

## Principles

- **WindowServer composites and decides where windows go; apps draw their own windows.** WindowServer has no fonts or theme drawing. Anything it shows itself (minimized previews, the overview, the cube) is built from window buffers and app-supplied images.
- **The Mac way where it fits, NeXT where it's nicer:** the NeXTSTEP menu, the Dock on the right, Workspace as the top Dock tile, and macOS gestures and shortcuts.
- **Off or subtle by default, configurable by the user.** Everything has a "reduce motion / reduce transparency" path.
- **No VT switching.** WindowServer keeps the screen.

## The Dock

**The Dock is the only panel.** There's no other bar, apart from the optional Mac menu bar (see Menus). It sits on the **right edge by default** and can be moved to any edge: left, right, top or bottom ([apps-dock#11](https://github.com/nextbsd/apps-dock/issues/11)). On the right, top to bottom ([apps-dock#4](https://github.com/nextbsd/apps-dock/issues/4)):

1. **Workspace:** the permanent top tile, which can never be removed.
2. **Pinned apps.**
3. **Running apps** that aren't pinned, each with a running dot. A double-click activates the app.
4. **Minimized windows**, in tiling mode or when "Minimize into the Dock" is chosen.
5. **Status area:** Dock extras ([apps-dock#5](https://github.com/nextbsd/apps-dock/issues/5)), small plugins drawing live tiles: Wi-Fi ([#6](https://github.com/nextbsd/apps-dock/issues/6)), battery ([#7](https://github.com/nextbsd/apps-dock/issues/7)), sound ([#8](https://github.com/nextbsd/apps-dock/issues/8)), date and clock ([#9](https://github.com/nextbsd/apps-dock/issues/9)).
6. **A flexible gap** to drop new apps into.
7. **Recycler**, at the bottom.

Apps show no app icons of their own (`GSSuppressAppIcon`); the Dock shows them. loginwindow and everything else in `/System/Library/CoreServices` never appears in the Dock. Later, the Dock reads the window list from WindowServer ([apps-windowserver#1](https://github.com/nextbsd/apps-windowserver/issues/1), [apps-dock#3](https://github.com/nextbsd/apps-dock/issues/3)).

## Minimizing

WindowServer handles minimized windows ([apps-windowserver#12](https://github.com/nextbsd/apps-windowserver/issues/12), [libs-back#1](https://github.com/nextbsd/libs-back/issues/1)):

- **How it works:** the backend answers NO to `appOwnsMiniwindow`, so apps stop drawing miniwindows. The window is handed to WindowServer instead.
- **The tile:** a **live, scaled-down preview** of the window, with the app's icon in a corner and no title text. It updates whenever the app redraws.
- **Where tiles go:** the bottom row in floating mode, or the Dock (later). Double-click restores the window.

The **minimize style** is a desktop setting, with the theme setting the default and Workspace Preferences overriding it ([libs-back#10](https://github.com/nextbsd/libs-back/issues/10)):
- **NeXT miniwindows:** GNUstep draws its own icon-and-title tile, the classic way. The theme scales large icons so they never cover the title.
- **WindowServer previews:** the default.
- **Into the Dock.**

## Workspaces and the overview

- **Workspaces** (Spaces), switched with a **three-finger swipe** that turns a **desktop cube**, or with Control+Left and Control+Right ([apps-windowserver#13](https://github.com/nextbsd/apps-windowserver/issues/13)). The cube is drawn in software with pixman's projective transforms.
- **The overview** (Exposé / Mission Control) ([#14](https://github.com/nextbsd/apps-windowserver/issues/14)) shows every window as a live preview, grouped by app, with workspaces along the top.
  - **To open it:** tap Start, press Control+Up or the Mission Control key, or swipe up with three fingers.
  - **App Exposé:** Control+Down or a three-finger swipe down shows only the current app's windows.

## Gestures

The full table, with what works today, is in apps-workspace [`docs/Gestures.md`](https://github.com/nextbsd/apps-workspace/blob/main/docs/Gestures.md). In short:

- Momentum scrolling, scroll phases and two-finger secondary click ([apps-windowserver#16](https://github.com/nextbsd/apps-windowserver/issues/16)).
- Pinch, rotate, smart zoom and two-finger swipe, delivered to apps ([#17](https://github.com/nextbsd/apps-windowserver/issues/17)), and used in File Viewer ([apps-workspace#20](https://github.com/nextbsd/apps-workspace/issues/20)).
- Four-finger spread shows the desktop; a four-finger pinch opens Applications ([#18](https://github.com/nextbsd/apps-windowserver/issues/18)).

## Tiling

An optional mode ([apps-windowserver#20](https://github.com/nextbsd/apps-windowserver/issues/20)), per workspace, with Hyprland-style **dwindle** or **master-and-stack** layouts, gaps and an active border.

- WindowServer chooses window frames and tells apps (`WS_EVENT_WINDOW_FRAME`).
- Panels, menus, alerts and fixed-size windows always float.
- The tiled area is the screen minus the Dock's strip, on whichever edge the Dock is.

## Menus

Three menu styles, chosen in Workspace Preferences ([libs-back#3](https://github.com/nextbsd/libs-back/issues/3)). Each works with stacking and tiling, and the menus switch live when the setting changes:

| Style | Menus | Space tiling keeps free |
|---|---|---|
| **NeXT** (default) | Floating, vertical, with tear-off submenus | None |
| In-window (`NSWindows95InterfaceStyle`) | Each window carries its own menu | None |
| Mac menu bar (`NSMacintoshInterfaceStyle`) | One bar along the top, for the active app | The top strip |

**Every combination is allowed:** any Dock edge, stacking or tiling, and any menu style. In Mac menu bar mode the bar is at the top. If the Dock is on top as well, it sits directly below the bar.

## Transparency and animations

Hyprland/Omarchy-style translucency, blur, rounded corners, shadows and animation curves need an **audit and design doc first** ([apps-windowserver#19](https://github.com/nextbsd/apps-windowserver/issues/19)). The main open question is whether pixman can do blur fast enough, or whether WindowServer needs GPU compositing.

## Settings

Settings are **separate small apps in `/System/Applications`**, one per area, such as Displays.app and Keyboard.app. There's no single System Preferences or Settings app ([nextbsd/nextbsd#626](https://github.com/nextbsd/nextbsd/issues/626)). The areas:

- Displays, Keyboard, Mouse, Trackpad;
- Sound, Network, Bluetooth;
- Date & Time, Energy, Users & Login;
- Desktop & Dock, Printers, Appearance.

They share a settings framework, a WindowServer settings request for live settings, a privileged helper with an authentication panel, and a common look. The full design, per app, is in [Settings apps design](Settings-Apps-Design).

**Keyboard comes first:** several input layouts, switched while working (the community's English/Greek case), building on the Keyboard pane in gershwin-components#141. WindowServer already has the keymap event needed to tell X clients the layout changed.

**Workspace Preferences** ([apps-workspace#21](https://github.com/nextbsd/apps-workspace/issues/21)) holds the two desktop-wide choices:
- **Dock position:** right by default, or left, top or bottom.
- **Window mode:** stacking (default) or tiling.
- **Menu style:** NeXT floating with tear-off (default), in-window, or Mac menu bar.
- **Minimize style:** NeXT miniwindows, WindowServer previews (default), or into the Dock.

**The theme sets the defaults, and Workspace Preferences overrides them** ([nextbsd-theme#5](https://github.com/nextbsd/nextbsd-theme/issues/5)). The NextBSD theme declares Dock right, stacking and NeXT menus. Another theme can ship other defaults. Any value the user sets in Workspace Preferences wins, and every value has a "use theme default" choice. Themes that declare nothing get the built-in defaults.

## Workspace

FileViewer is now **Workspace.app** ([nextbsd/apps-workspace](https://github.com/nextbsd/apps-workspace)):

- **Names:** the app and its menu are "Workspace", and viewer windows are titled "File Viewer".
- **Icon:** the NextBSD cube.
- **Version:** 27.0.
- **About panel:** the NextBSD cube faintly behind the text (from the theme).

The menu items that still use plain text prompts or text dumps (Get Info, copy progress, rename…) are being audited, and each will be replaced with a proper window ([#19](https://github.com/nextbsd/apps-workspace/issues/19)).
