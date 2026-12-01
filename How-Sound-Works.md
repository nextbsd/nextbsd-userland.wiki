# How sound works

NextBSD has a **system mixer**, **audiod**. Every program that plays or records sound through the default device goes through it. You choose one **output** (where sound plays) and one **input** (where the microphone sound comes from), and they can be different devices: your monitor's speakers over HDMI with your webcam's microphone, for example. Change either one and the sound moves **while programs keep playing**. Nothing has to restart or reopen anything. This is the job macOS's Core Audio daemon (`coreaudiod`) does, built from FreeBSD parts.

Tickets: [#635](https://github.com/nextbsd/nextbsd/issues/635) (Sound.app), with [#781](https://github.com/nextbsd/nextbsd/issues/781) audiod, [#782](https://github.com/nextbsd/nextbsd/issues/782) SettingsHelper, [#783](https://github.com/nextbsd/nextbsd/issues/783) Sound.app's lists and [#784](https://github.com/nextbsd/nextbsd/issues/784) Bluetooth.

| Part | Status |
|---|---|
| audiod, the system mixer | done, [nextbsd-userland#705](https://github.com/nextbsd/nextbsd-userland/pull/705) |
| SettingsHelper `SetSoundOutput` / `SetSoundInput` | done, same PR |
| Sound.app's separate Output and Input lists | done, [apps-settings#27](https://github.com/nextbsd/apps-settings/pull/27) |
| Bluetooth headsets in the same lists | planned, #784 |
| WebKit's "Default" microphone | planned, with #783 |

---

## Using it

### In Sound.app

Open **Sound** in `/System/Applications`.

- **Output** lists every device that can play. The one in use is checked. Click another and the sound moves to it at once, including sound that's already playing.
- **Input** lists every device that can record, and works the same way. The level meter shows the chosen input.
- **HDMI and DisplayPort outputs** are named after the display connected to them. An output with no display is marked.
- **Volume and mute** apply to the output in use.

You don't need a password: the person logged in at the screen can change sound, as on a Mac.

### What happens when you unplug a device

If the output or input you chose goes away, a USB interface unplugged for example, audiod switches to the **built-in device**: the one the kernel chose at boot, usually the motherboard's audio. When the device comes back, audiod switches back to it. Your choice is remembered across reboots.

### A machine with no sound devices

- **No devices at all** (a VM without audio): audiod runs no mixer, and programs that open `/dev/dsp` get an error, as without audiod. As soon as a device appears, audiod starts the mixer.
- **A microphone but no speakers** (a webcam on a headless box): the mixer plays to `/dev/null`, so recording still works.
- **The last device unplugged while programs play:** the mixer stays and plays to and records from `/dev/null` until a device is back, so programs keep a working, silent `/dev/dsp`.

### From the command line

To see what's in use:

```sh
cat /var/run/audiod.plist        # Output and Input, and their /dev/dsp devices
cat /dev/sndstat                 # every sound device the system has
tail -f /var/log/audiod.log      # every choice, fallback and switch, as it happens
```

To choose devices without Sound.app, as root, edit the preference file and restart audiod. It reads the file when it starts. Programs that are playing get a short gap while the mixer restarts.

```sh
cat > /Local/Library/Preferences/org.nextbsd.audio.plist <<'EOF'
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Output</key>
    <string>NVIDIA (0x00a6) (HDMI/DP 8ch) #2</string>
    <key>Input</key>
    <string>vendor 0x046d Brio 100</string>
</dict>
</plist>
EOF
launchctl stop org.nextbsd.audiod     # launchd starts it again with the new choice
```

Device names are the descriptions in `/dev/sndstat` (the text between `<` and `>`). When several devices share a description, as a graphics card's four HDMI and DisplayPort outputs do, the second is `… #2`, the third `… #3`, and so on. Leave a key out to use the built-in device.

Sound.app makes the same change through SettingsHelper. That way the mixer switches live, with no gap (see *How it fits together*).

---

## How it fits together

```
 programs (Browser.app/WebKit, Video, Terminal's beep, any OSS program)
        │  open /dev/dsp
        ▼
 ┌──────────────────────────── audiod (launchd: org.nextbsd.audiod) ───────────┐
 │  virtual_oss  -d dsp  -t dsp.ctl                                            │
 │     ├─ plays to  ──────►  the chosen output   (/dev/dsp1: HDMI, …)          │
 │     └─ records from ◄────  the chosen input   (/dev/dsp6: a webcam's mic, …)│
 └──────────────────────────────────────────────────────────────────────────────┘
        ▲ reads the choice                          │ publishes what's in use
        │ org.nextbsd.audio.plist (/Local)          ▼ /var/run/audiod.plist
        │ + notify org.nextbsd.audio.prefs            + notify org.nextbsd.audio.route
        │                                           │
 SettingsHelper (SetSoundOutput/Input) ◄── Sound.app ─────────► reads the state
```

### The kernel's sound devices

FreeBSD's `sound(4)` gives each device a number: `pcm0`, `pcm1` and so on. Each `pcmN` has a `/dev/dspN` (the sound itself) and a `/dev/mixerN` (its volume). A device can play, record, or both. On the machine this was built on, for example:

```
pcm0–3: NVIDIA (0x00a6) (HDMI/DP 8ch)   (play)       the graphics card's outputs
pcm4:   Realtek ALC897 (Analog)          (play/rec)   the motherboard
pcm6:   vendor 0x046d Brio 100           (rec)        a webcam's microphone
pcm7:   Focusrite Scarlett Solo USB      (play/rec)   a USB audio interface
```

Without audiod, `/dev/dsp` is one of these, the kernel's default (`hw.snd.default_unit`), for playing **and** recording. That causes two problems:
- you can't play to HDMI (play-only) and record from the Brio (record-only) at the same time;
- changing the default only affects programs that open the device afterwards, so a video that's already playing stays where it was.

### audiod

audiod (`/usr/sbin/audiod`, `man audiod`) starts at boot and runs **virtual_oss**, FreeBSD's software mixer from the base system:

```
virtual_oss -S -C 2 -c 2 -r 48000 -b 16 -s 8ms -P <output> -R <input> -d dsp -t dsp.ctl
```

| Option | What it does |
|---|---|
| `-d dsp` | `/dev/dsp` **is** the mixer while it runs. virtual_oss turns the kernel's own default device off (`hw.snd.basename_clone`) and back on when it exits. |
| `-P` / `-R` | the device it plays to and the one it records from |
| `-S -r 48000 -c 2 -b 16` | every device is resampled to 48 kHz stereo, so devices with different native rates (a 192 kHz interface, a 48 kHz HDMI) mix freely |
| `-s 8ms` | an 8 ms buffer: low enough for calls and video |
| `-t dsp.ctl` | a control device for changing a running mixer |

**Switching:** when the choice changes, audiod tells the **running** mixer to use the new device (`virtual_oss_cmd /dev/dsp.ctl -P … -R …`). Programs keep their open `/dev/dsp` and their stream simply comes out somewhere else. If the switch fails, audiod restarts the mixer.

**Finding devices:** audiod reads `/dev/sndstat` every two seconds. A USB device plugged in or out is noticed within that time, and audiod falls back or returns as described above.

**`/dev/mixer`:** audiod moves `hw.snd.default_unit` to the output, so `/dev/mixer` (the volume programs see) is the output's volume.

**Restarts:** launchd keeps audiod running (KeepAlive). If the mixer itself exits, audiod restarts it, backing off from 0.5 s to 30 s if it keeps failing.

### SettingsHelper and Sound.app

Sound.app doesn't write system files itself. It asks **SettingsHelper**, the settings apps' privileged helper (see [Settings apps design](Settings-Apps-Design)):

| Operation | MIG id | What it does |
|---|---|---|
| `SetSoundOutput` | 32035 | writes `Output` in `org.nextbsd.audio.plist`, posts `org.nextbsd.audio.prefs` |
| `SetSoundInput` | 32036 | the same for `Input` |

The right is `org.nextbsd.settings.sound`, with rule `is-session-owner`: the console user, without a password. A site can tighten it in `/Local/Library/Security/SettingsRights.plist`, for example to `authenticate-admin`.

Sound.app knows what's in use from `/var/run/audiod.plist` and redraws when `org.nextbsd.audio.route` is posted. That includes a fallback audiod made on its own, so the checkmark is always the device you're actually hearing.

### Bluetooth headsets

*(#784; until then headsets work as described in [E16 Bluetooth](E16-Bluetooth-Plan).)*

bluetoothd runs a mixer per headset, which makes `/dev/dsp.btN`. With #784 a connected headset becomes one more entry in Sound.app's lists: audiod plays to `/dev/dsp.btN`, and the headset's hands-free microphone becomes an input. "Switch to the headset when it connects" becomes a setting that changes the output, instead of the headset taking over `/dev/dsp`.

---

## For app developers

- **Play to `/dev/dsp`** (OSS), or use GStreamer's `autoaudiosink`, which picks `oss4sink` and opens `/dev/dsp`. Your sound then follows the user's output, live. **Don't** open `/dev/dspN` unless the user picked that device in your app; a fixed device doesn't follow Sound.app.
- **Record from `/dev/dsp`** for "the user's microphone" (GStreamer `autoaudiosrc` or `osssrc device=/dev/dsp`). Offer specific devices only as an explicit choice.
- **Any format works.** The mixer converts to and from 48 kHz stereo 16-bit, so ask for whatever you have.
- **To follow the choice:** register for `org.nextbsd.audio.route` with `notify_register_dispatch` and read `/var/run/audiod.plist` (`Output`, `OutputDevice`, `Input`, `InputDevice`).
- **WebKit (Browser.app):** media plays through `autoaudiosink`, so it follows the output with no WebKit change. For microphones, pages see the devices GStreamer's OSS provider lists. With #783 the first entry becomes **"Default (<the chosen input>)"**, which is `/dev/dsp`, like macOS's "Default – …". A page that picks a specific microphone gets that device directly, as on macOS.

---

## Files

| Path | What |
|---|---|
| `/usr/sbin/audiod` | the daemon (`man audiod`) |
| `/System/Library/LaunchDaemons/org.nextbsd.audiod.plist` | its launchd job: RunAtLoad, KeepAlive |
| `/Local/Library/Preferences/org.nextbsd.audio.plist` | the choice: `Output`, `Input` |
| `/var/run/audiod.plist` | what's in use: `Output`, `OutputDevice`, `Input`, `InputDevice` |
| `/var/run/audiod.builtin` | the kernel's default unit at boot (the fallback), recorded by audiod's first start each boot |
| `/var/log/audiod.log` | the log |
| `/dev/dsp`, `/dev/dsp.ctl` | the mixer and its control device, while audiod runs |
| `/System/Library/Security/SettingsRights.plist` | `org.nextbsd.settings.sound` and the `is-session-owner` rule |

| notify(3) key | Posted by | Meaning |
|---|---|---|
| `org.nextbsd.audio.prefs` | SettingsHelper | the choice changed: audiod applies it |
| `org.nextbsd.audio.route` | audiod | what's in use changed: Sound.app and the Dock redraw |

---

## Troubleshooting

| Symptom | Check |
|---|---|
| No sound at all | `cat /var/run/audiod.plist` shows the output in use; `tail /var/log/audiod.log` shows why it was chosen. Is that device's volume up (`mixer -f /dev/mixerN`)? |
| Sound on the wrong HDMI port | A graphics card lists all its ports (`pcm0`–`pcm3`). Only the one with a display has speakers; the display's name is in `dmesg \| grep ELD`. Choose that one (`… #2` and so on). |
| A USB device isn't offered | `cat /dev/sndstat`: does it have a `pcmN`? If not, the kernel didn't attach it (`dmesg \| grep uaudio`). |
| Sound stayed on the built-in device after plugging back in | audiod checks every two seconds; the log shows the return. The name in the preferences must match `/dev/sndstat` exactly. |
| `/dev/dsp` is the kernel's device, not the mixer | `/dev/sndstat` should list `dsp: <virtual_oss device>` under "devices installed from userspace". If it doesn't, check `launchctl list \| grep audiod` and the log. |
| A program uses a fixed device | It opened `/dev/dspN` directly (`fstat -p <pid> \| grep dsp`); that device doesn't follow Sound.app. |

## audiod and Core Audio

| Core Audio (macOS) | NextBSD |
|---|---|
| **coreaudiod**: devices, the default output and input, mixing every app, format and rate conversion, following hotplug | **audiod** + `virtual_oss`: the same jobs. Bluetooth headsets join with #784 |
| **AudioToolbox**: decoding and encoding (AAC, MP3, Opus), file and stream parsing | **GStreamer**, inside each app (WebKit, Video.app) |
| **Audio Units**: effects and processing | GStreamer filters in apps. `virtual_oss` has amplification and a compressor, not exposed yet |
| **CoreMIDI** and synthesis | **Not covered yet.** FreeBSD has raw MIDI devices (`/dev/umidi*`) only |
| Aggregate and multi-output devices, per-app volume, bit-perfect playback, AirPlay | Not yet. An app can still use a device of its own by opening `/dev/dspN` |

## Why it's built this way

- **Base parts only.** `virtual_oss` is in FreeBSD's base system, and bluetoothd already uses it for headsets. There's no PulseAudio, PipeWire or JACK, and OSS programs need nothing.
- **One mixer, as on macOS.** Core Audio has one system output and one input, and switching them moves every program's sound. audiod is the same idea: a thin daemon in front of the kernel's devices, with Sound.app as its control panel.
- **Names, not numbers.** USB devices renumber `pcmN` as they come and go, so the choice is stored by name.
- **The cost:** one extra mixing and resampling step and an 8 ms buffer. That's the price of moving sound live between devices, and Core Audio pays it too.
