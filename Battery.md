# Battery

*Advanced > Battery. All Device scope.*

The two per-cell voltage limits share one range, 3000 to 3800 mV/cell, centered on where LiPo cutoffs actually belong rather than letting you dial in a number that would flatten a pack.

| Setting | Range | Takes effect | What it does |
|---|---|---|---|
| **Battery Type** | 3S / 4S / 5S / 6S | `Live` | Cell count of the pack you are running. Sets how the per-cell voltage settings below scale to a real cutoff, and feeds the RPM ceiling for every motor. |
| **Low V Cutoff** | 3000 to 3800 mV/cell, ±50 | `Live` | Hard cutoff. Below this per-cell voltage the blaster refuses to spin up at all, protecting the pack. Default 3300. |
| **Low V Warning** | 3000 to 3800 mV/cell, ±50 | `Live` | An earlier heads-up: the home screen blinks `LOW BATT` once you cross this, well before the hard cutoff. Does not stop you from firing. Default 3700. Set it above your cutoff so it trips first. |
| **Volt Calibration** | 0.5 to 1.5, ±0.1 | `Live` | Correction factor if the displayed battery voltage does not match a multimeter reading. The step is 0.1, so this is a coarse correction: enough for a sense-resistor tolerance, not for fine trimming. |
| **Storage Discharge** | action | `Live` | Spins all motors at a low, steady draw to bleed the pack down to a safe storage voltage, then stops automatically. Better for LiPo longevity between sessions than storing at full charge. On ESC-driver boards this skips the pusher's channel, described under [Motors and PID](Motors-and-PID). |

## Battery Type does more than set the cutoff

It is also half of the RPM ceiling calculation. Changing from 4S to 6S raises the ceiling on every RPM field, and changing down lowers it, which can leave a stored RPM target above its new ceiling until you step that field once.

See [Flywheel and RPM](Flywheel-and-RPM) for the full derivation.
