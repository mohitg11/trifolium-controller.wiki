# Building and Flashing

You need [VSCode](https://code.visualstudio.com/) with the **PlatformIO IDE** extension installed. Nothing else: PlatformIO downloads the RP2040 toolchain and every library the project depends on the first time you build.

## 1. Clone the repository

```bash
git clone https://github.com/mohitg11/trifolium-controller.git
```

## 2. Open the right folder

The PlatformIO project is the **`trifolium` subfolder**, not the repository root:

```
trifolium-controller/          <- do NOT open this
└── trifolium/                 <- open THIS one
    ├── platformio.ini
    └── src/
```

In VSCode use **File > Open Folder** and pick `trifolium-controller/trifolium`. If PlatformIO's toolbar does not appear, or you see "No PlatformIO project found", you have opened the parent by mistake.

## 3. Tell the firmware about your blaster

Open `src/CONFIGURATION.h`. Most settings are adjustable from the on-device menu once you are running, so there are only four things worth setting here first.

### Board revision

Near the top, set `board` to the PCB you actually have. The available names are listed in the comment right underneath:

```cpp
inline boards_t board = trifolium_v1_2_fet_driver;
```

Getting this wrong means the firmware drives the wrong pins, so check your board. Note that FET and ESC variants of the same revision are different entries: the ESC boards drive the pusher through a motor output, which has consequences covered under [Motors and PID](Motors-and-PID).

### Which motors you have, and their Kv

In `kDefaultDeviceSettings`, the `motorConfig` block has one entry per channel. Out of the box, channels 2 and 4 are enabled and channels 1 and 3 are not, which suits a two-motor cage:

```cpp
{.enabled = true, .stage = STAGE_1, .kp = 0.2f, .ki = 0.5f,
 .motorKv = 3200, .motorPolesDiv2 = 7},
```

Set `enabled` for the channels you have wired, then `motorKv` and `motorPolesDiv2` from your motor's spec sheet. `motorPolesDiv2` is half the magnet count, so a 14-pole motor is `7`.

Kv is worth getting right rather than approximately right, because it sets the limits of every RPM field. See [Flywheel and RPM](Flywheel-and-RPM).

### Battery and pusher

Still in `kDefaultDeviceSettings`:

```cpp
.batteryType = BATTERY_4S,
.pusherType = PUSHER_SOLENOID_OPENLOOP,
```

`batteryType` also feeds the RPM ceiling, so it is not only about the low-voltage cutoff.

### Everything else can wait

RPM targets, dwell and idle, solenoid timing, fire modes and select-fire wiring are all editable from the menu and saved on the blaster. There is no need to get them right at compile time. What you set in `CONFIGURATION.h` is what a **factory reset** lands on, not a fixed configuration.

> **Two things to know about this file.** It is tracked in git, so your edits will conflict the next time you pull. Commit them on a branch of your own, or keep a copy outside the repository.
>
> It also carries `CONFIG_VERSION_MAJOR` / `MINOR` / `PATCH` at the top, which must match the firmware's own version or the build stops with a clear error. That is deliberate: it catches a config from an older release that is missing settings the new firmware expects. If you hit it, start from the current `CONFIGURATION.h` and copy your values across rather than the other way round.

There are two worked examples in `example_configs/`, for a Diana and for a fencer build. Read them for reference, but copy values out of them rather than replacing your `CONFIGURATION.h` wholesale, since they are not guaranteed to track the current code.

## 4. Flash it

Connect the board over USB and press **Upload** on the PlatformIO toolbar, the right-arrow icon. From a terminal, `pio run -t upload` does the same thing.

The first build is slow, several minutes, while the toolchain and libraries download. Later builds take seconds.

**If the upload cannot find the board**, it needs to be in bootloader mode:

- **Never flashed before, or currently unresponsive:** hold the **BOOTSEL** button while plugging in the USB cable. The board appears as a USB drive, and PlatformIO can then upload to it.
- **Already running this firmware:** use **Advanced > Device > Reboot > Bootloader** from the on-device menu, which does the same thing without touching the board.

## 5. First boot

Open the serial monitor at **115200 baud** if you want to watch it come up. It reports boot progress and errors, but nothing routine: telemetry and RPM logging are both off by default, and turning them on is covered below.

Then work through the menu in this order, since each step feeds the next:

1. **Advanced > Motors & PID**, per motor: confirm `Enabled`, `Kv` and `Poles/2` match your hardware, and use **Test This Motor** to check each channel spins the wheel you expect.
2. **Advanced > Battery > Battery Type**, so the RPM ceilings and voltage cutoff are right.
3. **Advanced > Flywheel / RPM**, to set your actual RPM targets. See [Flywheel and RPM](Flywheel-and-RPM).
4. **Advanced > Solenoid / Pusher**, for extend and retract timing. See [Solenoid and Pusher](Solenoid-and-Pusher).
5. **Advanced > Select-Fire**, to build the fire modes you want. See [Select-Fire](Select-Fire).

If you want to start from a genuinely clean slate at any point, **Advanced > Device > Factory Reset All** returns both the profile and the device settings to the defaults compiled into `CONFIGURATION.h`.

## 6. The web console

Most of the blaster is configurable from the OLED menu, but a handful of settings are deliberately kept off it, and those live in the web console: `trifolium/tools/serial-config.html`.

Open that file in your browser and press **Connect**. Pick the blaster from the port list your browser offers, and that is the whole setup. It talks to the board directly over USB, so there is nothing to install and no server involved.

> **You need a supported browser.** Chrome, Edge or Opera, or Firefox 151 or newer. Safari does not support the underlying Web Serial API. Close the PlatformIO serial monitor first, since only one program can hold the port at a time.

It has three tabs:

| Tab | What it does |
|---|---|
| **Configuration** | **Dump Device** and **Dump Profile** read the current settings off the blaster as JSON. Edit them in the box, then **Load Device** or **Load Profile** writes them back. This is the only way to reach the settings listed in [Not in the Menu](Not-in-the-Menu), such as pin assignments and switch polarity. |
| **Splash Screen** | Upload a custom 128x64 boot image from a PNG, or revert to the default. Takes effect on the next boot. |
| **RPM Log & Chart** | Paste or load an RPM capture and **Chart it**. See the section below. |

**Dump before you edit.** Loading device settings reboots the blaster, and a `Load Device` writes the whole set, so start from a fresh dump rather than typing JSON from scratch. If the JSON is malformed the blaster rejects it and says so, leaving the old settings alone.

## 7. Turning on telemetry and RPM logging

Both are off out of the box, which is why a freshly flashed board looks quiet on serial. Both are device settings, so you change them from the web console's **Configuration** tab: **Dump Device**, edit the value, **Load Device**.

### Verbose telemetry

```json
"printTelemetry": true
```

Streams running state over serial, including a measured darts-per-second figure for each shot. Useful while tuning, and worth turning back off afterwards because it is a lot of output.

### RPM logging

```json
"useRpmLogging": true,
"rpmLogLength": 2000
```

`rpmLogLength` is how many samples to capture, one per millisecond, so 2000 is two seconds of data. With this on, **a capture arms automatically every time the flywheels start to rev**, and once it has collected that many samples it prints the whole thing to serial as CSV. There is no command to trigger it: rev the blaster and the capture appears.

To get one:

1. Turn on `useRpmLogging` as above.
2. Open the serial monitor, or the web console's log pane, and rev the blaster.
3. Copy the CSV block it prints.
4. Paste it into the console's **RPM Log & Chart** tab and press **Chart it**.

The chart puts flywheel RPM and pack voltage on separate axes. The [Not in the Menu](Not-in-the-Menu) page describes the column layout if you want to process a capture yourself.

Leave `useRpmLogging` off for normal use. It allocates a capture buffer on every rev, and a full dump takes a moment to print. The blaster is rebooted after the capture.
