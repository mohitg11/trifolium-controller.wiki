# Building and Flashing

Most people never need to build anything. The released firmware fits every supported board, and you tell it which board you have once, from the web console. Building from source is for changing the firmware itself, and is covered at the end.

## 1. Get the firmware

Download the latest `.uf2` from the [releases page](https://github.com/davidpyo/trifolium-controller/releases/latest). One file, the same one for every board.

You also want the web console. Open it at [davidpyo.github.io/trifolium-controller](https://davidpyo.github.io/trifolium-controller/), or download `serial-config.html` from the same release and open it by double-clicking. It is a single page with nothing to install, and the downloaded copy runs straight off your disk. See [Web Console](Web-Console).

## 2. Flash it

The console can do this over USB, so a fresh board needs no toolchain at all.

Press **Flash Firmware**, choose the `.uf2` you downloaded, and follow the prompts. It offers to save a backup of your settings first, which is worth taking.

If the board has never run this firmware, or is unresponsive, hold **BOOTSEL** while plugging in the USB cable so it comes up in bootloader mode. A board already running Trifolium can be sent there from the menu instead: **Advanced > Device > Reboot > Bootloader**.

Flashing keeps your settings. They live in the board's own storage, not in the firmware image, so they survive every later flash.

## 3. Tell it which board you have

A newly flashed board comes up **unwired**: it drives no pins at all, so no motors spin, no solenoid fires, and the screen stays dark. This is deliberate. The firmware has no idea what it is fitted to yet, and guessing wrong would drive the wrong pins.

Connect the console and it will ask. Pick your board from the list, press **Load this wiring and restart**, and that is the setup done. The board remembers, so this is once per board rather than once per flash.

If your board is not listed, choose **My board is not listed — wire it by hand**, which opens the Wiring tab with every pin unset so you can enter them one at a time. Nothing is driven until you tick **Wiring Configured** and write.

> **Pick the board you actually have.** A wrong choice drives the wrong pins on real hardware.

## 4. Set it up for your build

Everything else is editable and saved on the blaster. Work through it in this order, since each step feeds the next:

1. **Motors & PID**, per motor: confirm `Enabled`, `Kv` and `Poles/2` match your hardware, and use **Test This Motor** to check each channel spins the wheel you expect. If one spins the wrong way, **Change Direction** fixes it without rewiring.
2. **Battery > Battery Type**, so the RPM ceilings and voltage cutoff are right.
3. **Flywheel / RPM**, for your actual RPM targets. See [Flywheel and RPM](Flywheel-and-RPM).
4. **Solenoid / Pusher**, for extend and retract timing. See [Solenoid and Pusher](Solenoid-and-Pusher).
5. **Select-Fire**, to build the fire modes you want. See [Select-Fire](Select-Fire).

All of it is reachable from both the OLED menu and the console, whichever you prefer.

There are worked examples in `trifolium/example_configs/`, for a Diana and for a fencer build. Load one from the console with **Load > Full Backup** to start from a known set of values rather than from defaults. They were written by hand rather than captured from a working blaster, so check the solenoid timings and voltage cutoffs against your own hardware before firing.

## 5. First boot

Open the console's log pane, or a serial monitor at **115200 baud**, if you want to watch it come up. It reports boot progress and any faults, but nothing routine.

If something is wired in a way the chip cannot do — two things on one pin, an I2C pair that no hardware block can serve — the blaster does not refuse to start. It gives up the least important thing, keeps running, and tells you what it dropped: on the screen, in the boot log, and in the console's **Wiring** tab. Your stored settings are left exactly as you entered them, so fixing the pin is all it takes.

## Building from source

Only needed if you are changing the firmware.

You need [VSCode](https://code.visualstudio.com/) with the **PlatformIO IDE** extension. PlatformIO downloads the RP2040 toolchain and every library the first time you build.

```bash
git clone https://github.com/mohitg11/trifolium-controller.git
```

Open the **`trifolium` subfolder**, not the repository root:

```
trifolium-controller/          <- do NOT open this
└── trifolium/                 <- open THIS one
    ├── platformio.ini
    └── src/
```

In VSCode use **File > Open Folder** and pick `trifolium-controller/trifolium`. If PlatformIO's toolbar does not appear, or you see "No PlatformIO project found", you have opened the parent by mistake.

Connect the board and press **Upload** on the PlatformIO toolbar, or run `pio run -t upload`. The first build is slow, several minutes, while the toolchain downloads. Later builds take seconds.

There is nothing to edit before building. No pinout is compiled in, there is one build for every board, and `src/CONFIGURATION.h` holds only the defaults that are *not* wiring — tuning, timings and thresholds — which a factory reset lands on.
