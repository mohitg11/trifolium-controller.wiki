# Not in the Menu

Two different reasons a setting is not reachable from the OLED screen: it is set over Serial or the web console instead, and so is still changeable without recompiling, or it is baked in at compile time and needs a firmware rebuild.

The included web console, `trifolium/tools/serial-config.html`, wraps the Serial commands below in a UI. Open it, connect over USB, and it handles the raw protocol for you.

> **Browser support.** The console uses the Web Serial API, which needs a desktop Chromium browser (Chrome, Edge or Opera 76+) or Firefox 151 or newer. Safari does not implement Web Serial on any platform.

## Serial / web console

| Setting | How | What it does |
|---|---|---|
| **DSHOT mode** | `LOAD_DEVICE` | DSHOT300, 600 or 1200. |
| **Verbose Serial print** | `LOAD_DEVICE` | Debug print output over Serial, including per-shot DPS measurements. |
| **RPM logging** | `LOAD_DEVICE` | Detailed RPM-versus-time capture for analysis, including pack voltage. |
| **Switch pin assignments** | `LOAD_DEVICE` | Which physical IO pin each of Trigger, Rev, Menu, Cycle and Select 0-2 is wired to. Kept off the on-device menu deliberately, since misconfiguring these could lock you out of the menu itself. Which Select pins are defined also decides how many Position rows appear under Set Selector Switch Modes. |
| **Switch polarity** | `LOAD_DEVICE` | Whether each switch is wired normally-open or normally-closed. Same lockout risk as pin assignments. |
| **Has Display** | `LOAD_DEVICE` | Whether this build has a physical OLED at all. A build without one obviously cannot offer an on-device menu to change this. |
| **Splash Screen** | `LOAD_SPLASH` / `CLEAR_SPLASH` | Custom boot-up image, 128x64 and 1-bit. The web console has an upload button for this. Takes effect on the next boot. |

## Reading an RPM capture

A dumped capture is CSV: a `Voltage_mv` column, then `Motor N, TargetRPM N, Throttle N, value N` repeated per enabled motor, one row per control-loop tick.

Paste it into the web console to chart it. Two things worth knowing:

- Pack voltage is plotted on its own **right-hand axis**, scaled to its own range, so a 300mV sag under load is actually visible rather than a flat line against a 16V rail.
- The horizontal axis is real **time in milliseconds** rather than a sample index, since one sample is one 1ms tick.

## Compile-time only

| Setting | What it does |
|---|---|
| **Board selection** | Which physical PCB revision this build targets: Trifolium v1.0 to v1.4, Diana, Rune, Pico Zero and so on. Fixes the real GPIO numbers behind the ESC, I2C and driver pins, since those are set by PCB traces rather than user choice. This is also what decides whether the pusher shares a pin with a motor channel, described under [Motors and PID](Motors-and-PID). |
| **Factory defaults** | The stock profile and device settings a factory reset lands on, plus the 3 default profile names, all in `CONFIGURATION.h` alongside the board choice. One file to edit if you are compiling a build. |
| **Fire mode list ceiling** | 10 modes per profile. The menu refuses New Fire Mode and Duplicate once you reach it. |
| **RPM log length ceiling** | The longest capture the blaster will take, whatever you ask for over Serial. |

> **A factory-default change is not a migration.** Editing `CONFIGURATION.h` changes what a *fresh or reset* profile lands on. A board with an existing saved profile keeps whatever is already in flash, so to pick up a new default you either reset that profile or set the value in the menu.
