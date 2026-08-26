# Device

*Advanced > Device. All Device scope.*

Everything else hardware-level, shared across all 3 profiles.

## Reboot

| Setting | Range | Takes effect | What it does |
|---|---|---|---|
| **Reboot** | action | `Live` | Plain restart. |
| **ESC Passthrough** | action | `Live` | Reboots straight into ESC configurator mode, so you can connect with the AM32 or BLHeli tool of your choice over USB. |
| **Bootloader** | action | `Live` | Drops into the RP2040's USB mass-storage bootloader for reflashing. There is no way back from the device itself once triggered: unplug or reflash to leave. |
| **Factory Reset All** | confirm | `Reboot` | Resets *both* the active profile and all device settings. Placed last on purpose, away from the common actions above it. |

## Display

| Setting | Range | Takes effect | What it does |
|---|---|---|---|
| **Home Screen** | Counter / Fire Mode / Both | `Live` | Counter: the original layout with a big shot counter. Fire Mode: live RPM grid and mode name on top, with the bottom zone drawn by whichever firing mode is active, meaning the dart belt, Devotion's stream or Plasma's charge bar. Both: same top zone, with a smaller shot counter in place of that animation. |
| **Show Current RPM** | on / off | `Live` | Adds a live-RPM grid to the home screen, grouped by Stage (top row is Stage 2, bottom row is Stage 1) rather than physical motor position. |
| **Show DPS** | on / off | `Live` | Adds a `<real>/<set>` darts-per-second line, where "real" is the actual measured extend-to-extend interval rather than a theoretical formula. Automatically suppressed while a mode with no set DPS is active (Safe, Devotion, Plasma), since there would be nothing to compare against. |
| **Brightness** | 5 to 255, ±5 | `Live` | Screen contrast, adjusting as you turn it. Some OLED panels show only a subtle difference, which can be the panel rather than a bug. |
| **Rotate Display** | on / off | `Live` | Flips the screen 180 degrees instantly, including the menu you are currently in, for boards mounted upside-down. |

## General

| Setting | Range | Takes effect | What it does |
|---|---|---|---|
| **Blaster Name** | 14 chars | `Live` | Shown on the home screen and the About screen. Uses the on-device text editor. |
| **LED Warning** | No Warning / Low Batt / Warning Batt | `Live` · `conditional` | What battery condition blinks the status LED, if your board has one. Hidden entirely on boards with no LED wired. |
| **Dual Stage Trigger** | on / off | `Live` · `conditional` | On: the trigger's own two contact stages replace a separate Rev switch, so a light press revs and a full press fires. Hidden when no rev pin is wired at all, since there would be nothing to disambiguate. Note that Plasma ignores the rev stage, described under [Firing Modes](Firing-Modes). |
| **Switch Debounce (ms)** | 5 to 50, ±5 | `Live` | Debounce window for Trigger, Rev, all 3 Select switches, and the Menu button. Lower reacts faster to intentional fast double-taps but is more sensitive to switch bounce, and higher is the opposite. |
| **Menu Hold Time** | 1 to 5s, ±0.5s | `Live` | How long you have to hold Menu for it to count as a hold, meaning open the menu or go back, instead of a short press. |
| **Volt Avg Window** | 1 to 20 | `Live` | How many battery readings are averaged together. Higher smooths a jittery voltage readout at the cost of reacting more slowly to a real, fast voltage drop. |
| **RPM Shot Counter** | on / off | `Live` | On: a shot only counts once a sustained RPM dip is detected. Off: a shot counts immediately whenever the solenoid extends, regardless of RPM. The two usually agree, and differ mainly on a dry-fire. |
| **Good RPM Reads** | 1 to 30 | `Live` · `conditional` | How many consecutive low readings in a row are required before a dip counts as a real shot rather than noise. Hidden while RPM Shot Counter is off. |
| **RPM Drop Thresh** | 0 to 2000, ±100 | `Live` · `conditional` | How far below target RPM a reading must fall to look like a shot in progress. Hidden while RPM Shot Counter is off. |
| **Factory Reset Device** | confirm | `Reboot` | Resets only Device Settings back to factory defaults. Your active profile is untouched. |
| **About** | read-only | `Live` | Blaster name, active profile's name, firmware version, board name. |

> **Max RPM Cap used to live here** and is gone. Nothing replaces it in the menu: RPM limits are derived per motor from Kv and Battery Type instead. See [Flywheel and RPM](Flywheel-and-RPM).

## Counting shots in rapid strings

Several shots can be waiting on their RPM dip at once, so a 3-dart burst counts as 3 rather than collapsing into 1. Detection is also paused while the flywheels are still spinning up, so a rev does not manufacture phantom counts.

If a count still looks wrong, `RPM Drop Thresh` and `Good RPM Reads` are the two knobs: a threshold too small catches noise, and one too large misses real dips.
