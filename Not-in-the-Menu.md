# Not in the Menu

Two different reasons a setting is not reachable from the OLED screen: it is set over Serial or the web console instead, and so is still changeable without recompiling, or it is baked in at compile time and needs a firmware rebuild.

The included web console, `trifolium/tools/serial-config.html`, wraps the Serial commands below in a UI. Open it, connect over USB, and it handles the raw protocol for you.

> **Browser support.** The console uses the Web Serial API, which needs a desktop Chromium browser (Chrome, Edge or Opera 76+) or Firefox 151 or newer. Safari does not implement Web Serial on any platform, and neither does Firefox on Android.

There is also `trifolium/tools/send_serial.py`, a one-shot CLI that speaks the same protocol for scripting. It needs Python 3 and `pyserial`, and is independent of the web console: neither one requires the other.

## Serial / web console

| Setting | How | What it does |
|---|---|---|
| **DSHOT mode** | `LOAD_DEVICE` | DSHOT300, 600 or 1200. Deliberately off the on-device menu, since it is read once at boot, the same category as Pusher Type. Reboot required. |
| **Verbose Serial print** | `LOAD_DEVICE` | Debug print output over Serial, including per-shot DPS measurements. Applies live, no reboot needed. |
| **RPM logging** | `LOAD_DEVICE` | Detailed RPM-versus-time capture for analysis. On/off and sample count are both editable without a rebuild, and the capture buffer is only allocated while a capture is actually running. Captures also record pack voltage per sample. |
| **Switch pin assignments** | `LOAD_DEVICE` | Which physical IO pin each of Trigger, Rev, Menu, Cycle and Select 0-2 is wired to. Kept off the on-device menu deliberately, since misconfiguring these could lock you out of the menu itself. Which Select pins are defined also decides how many Position rows appear under Set Selector Switch Modes. |
| **Switch polarity** | `LOAD_DEVICE` | Whether each switch is wired normally-open or normally-closed. Same lockout risk as pin assignments. |
| **Has Display** | `LOAD_DEVICE` | Whether this build has a physical OLED at all. A build without one obviously cannot offer an on-device menu to change this. |
| **Splash Screen** | `LOAD_SPLASH` / `CLEAR_SPLASH` | Custom boot-up image, 128x64 and 1-bit. The web console has an upload button for this. Takes effect on the next boot. |
| **Config schema version** | `DUMP_PROFILE` / `DUMP_DEVICE` | Every dumped file stamps a `schemaVersion`. Device settings are at version **2** and profiles at **1**. A file whose version does not match is ignored on load and that slot comes up on factory defaults. A file that *does* match but predates a new field keeps its saved values and takes the default for whatever it does not mention. |

## Reading an RPM capture

A dumped capture is CSV: an optional leading `Voltage_mv` column, then `Motor N, TargetRPM N, Throttle N, value N` repeated per enabled motor, one row per control-loop tick.

Paste it into the web console to chart it. Two things worth knowing:

- Pack voltage is plotted on its own **right-hand axis**, scaled to its own range, so a 300mV sag under load is actually visible rather than a flat line against a 16V rail.
- The horizontal axis is real **time in milliseconds** rather than a sample index, since one sample is one 1ms tick.

Older captures without the voltage column still load and chart normally.

## Compile-time only

| Setting | What it does |
|---|---|
| **Board selection** | Which physical PCB revision this build targets: Trifolium v1.0 to v1.4, Diana, Rune, Pico Zero and so on. Fixes the real GPIO numbers behind the ESC, I2C and driver pins, since those are set by PCB traces rather than user choice. This is also what decides whether the pusher shares a pin with a motor channel, described under [Motors and PID](Motors-and-PID). |
| **Factory defaults** | The stock profile and device settings a factory reset lands on, plus the 3 default profile names, all in `CONFIGURATION.h` alongside the board choice. One file to edit if you are cutting a build for someone else. The stock set: 30000 RPM on all four motors, 1000 RPM idle, 1s dwell, idle time and rev-safety timeout both off, and a 3300/3700 mV cutoff and warning pair. |
| **Fire mode list ceiling** | `MAX_FIRE_MODES`, which is 10. The menu refuses New Fire Mode and Duplicate at this many, since every slot is storage reserved whether you use it or not. |
| **RPM log length ceiling** | `MAX_RPM_LOG_LENGTH`, the hard cap the Serial-editable log length clamps to, bounding the worst-case single heap allocation regardless of what is requested over Serial. |
| **Devotion / Plasma tuning** | Both modes' shapes, meaning Devotion's 3 to 20 DPS ramp over 3s and Plasma's charge time, slot interval, pluck depth, overheat and lockout timing, are constants in `firingModeBehavior.cpp` rather than settings. They are tuned to feel a particular way rather than to be adjustable, which is why none of them reached the menu. |
| **Config/firmware version** | Internal version numbers checked against each other at compile time. Not user-facing, and unrelated to the runtime schema version above. |

> **A factory-default change is not a migration.** Editing `CONFIGURATION.h` changes what a *fresh or reset* profile lands on. A board with an existing saved profile keeps whatever is already in flash, so to pick up a new default you either reset that profile or set the value in the menu.
