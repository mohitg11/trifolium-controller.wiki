# Trifolium Menu &amp; Settings Reference

Every setting on the on-device OLED menu: what it does, whether it takes effect immediately or needs a reboot, and when it disappears from the screen because something else made it irrelevant. Plus what is not in the menu at all, and where to change it instead.

Start with **[What Changed](What-Changed)** if you are coming from an earlier build. Some of it changes how the blaster behaves before you touch a single setting.

## Reading the tables

Every settings table on this wiki uses the same columns. The **Takes effect** column carries more than just timing:

| Tag | Meaning |
|---|---|
| `Live` | Applies as soon as you save it. |
| `Reboot` | Stored immediately, but the blaster keeps using the old value until it restarts. |
| `conditional` | The row only appears when the condition named in its description is true. Otherwise it is not on screen at all, rather than greyed out. |
| `can lock` | The row is always listed, but under the condition in its description it refuses: selecting it shows a short message and changes nothing. Used where a setting would drive the wrong piece of hardware. |

The **Scope** column says which of the two config files a setting lives in, `Profile` or `Device`. That distinction matters enough to have its own section below.

## How settings are organized

Two files live on the blaster, and mixing them up is the easiest way to get confused about why a setting did not take.

**Device Settings** describe the physical hardware in front of you. One copy, shared no matter what you are doing:

- Pins and switch polarity
- Display settings and debounce
- Per-motor KP, KI, Kv and pole count
- Solenoid extend/retract timing and vibration pulse
- Battery type, cutoffs and calibration
- Pusher type, and which select-fire hardware is wired

**Profile** describes how *this loadout* shoots. There are 3 named slots, called Low / Medium / High by default, and you can rename them to anything:

- RPM targets, dwell/idle time, idle RPM, spindown, rev safety timeout
- Its own list of 1 to 10 fire modes, each with a firing mode, burst length, target rate and display name

### The practical difference

Switching **Profile** reboots into a different flywheel tune. Switching **fire mode** is instant, mid-match, and does not touch which profile you are on. You can be on Low with a Binary mode selected, then flip to an Auto mode without ever leaving Low.

Because the mode list belongs to the profile, Low / Medium / High can each carry a different number of modes, tuned differently.

## Pages

| Page | Covers |
|---|---|
| [What Changed](What-Changed) | Behaviour differences from earlier builds, and the device-settings reset |
| [Using the Menu](Using-the-Menu) | Buttons, screen patterns, trigger-only builds, why rows vanish |
| [Root and Advanced](Root-and-Advanced) | The shortcuts on the root menu and what sits under Advanced |
| [Flywheel and RPM](Flywheel-and-RPM) | RPM targets, idle, spindown, at-speed thresholds, where RPM limits come from |
| [Motors and PID](Motors-and-PID) | Per-motor hardware config, PID tuning, ESC dashboard, the pusher channel lock |
| [Select-Fire](Select-Fire) | Building the fire mode list and mapping it to hardware |
| [Firing Modes](Firing-Modes) | What each of the 7 modes does with the trigger |
| [Solenoid and Pusher](Solenoid-and-Pusher) | Pusher hardware and its voltage-compensated timing curve |
| [Battery](Battery) | Cell count, cutoffs, calibration, storage discharge |
| [Profiles](Profiles) | Managing the 3 named slots |
| [Device](Device) | Reboot actions, display, debounce, shot counting, factory resets |
| [Not in the Menu](Not-in-the-Menu) | Serial-only settings, reading an RPM capture, compile-time constants |
