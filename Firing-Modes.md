# Firing Modes

Every fire mode in your list is one of these seven behaviours. The first five are the familiar ones. **Devotion** and **Plasma** both control the flywheels themselves rather than just counting darts.

| Mode | Trigger behaviour | Home screen |
|---|---|---|
| **AUTO** | Fires continuously while held, up to Burst Length. Releasing stops after the shot in flight. | Dart belt, one dart per shot in the burst. |
| **BURST** | A fixed number of darts per pull. With Reversible on, press revs and release fires. | Dart belt. |
| **BINARY** | Fires on press and again on release, as long as the release lands inside Binary Timeout. | Dart belt in two groups, press and release, split by a wider gap. |
| **SEMI** | Exactly 1 dart per pull, not adjustable. With Reversible on, press revs and release fires the single shot. | A single dart. |
| **SAFE** | Ignores the trigger entirely. A physical safety, not a firing style. | Empty belt. |
| **DEVOTION** | Fires continuously like Auto, but the *rate* climbs the longer you hold. It starts around 3 DPS and ramps to about 20 DPS over roughly 3 seconds of held trigger, then stays there. Release and the rate resets for the next pull. Neither Burst Length nor Target DPS applies, since it sets its own rate. | A stream of darts that visibly tightens up as the rate climbs. |
| **PLASMA** | A charge-up shot. See below. | A charge bar with 3 slots filling as they arm, and a blinking `OVERHEAT!` banner if you hold too long. |

## Plasma in detail

Holding the trigger spins the flywheels up along a deliberately uneven ramp.

| Held for | State |
|---|---|
| 0 to ~1.6s | Charging. No slots armed yet. |
| ~1.6s | First dart arms. |
| ~2.3s | Second dart arms. |
| ~3.0s | Third dart arms. This is the maximum. |
| ~4.0s | **Overheat.** |

**Releasing while armed** fires however many darts have armed, 1 to 3, at full power.

**Releasing before the first slot arms** fires a single dart at whatever the ramp has reached, so a short pull is a weak shot rather than a wasted one. The exception is if the wheels have not cleared [Min Firing RPM](Flywheel-and-RPM) yet, in which case nothing fires. That gives a clean continuum: charge length sets power below the first slot, and dart count above it.

**Overheating** discards pending shots, stops the wheels, and locks the trigger out for 2 seconds.

### Plasma owns the flywheels

Plasma drives its own rev and spin-down, which has three consequences:

- **Rampup Timeout** does not apply while it is charging. A long charge is not a failed rev.
- **Rev Safety TO** does not apply either.
- **The Rev switch is ignored entirely.** This matters most on a dual-stage trigger, where the rev stage would otherwise spin straight to full RPM and then drop back as the charge ramp took over.

Every other mode uses the Rev switch exactly as before.

### Haptic feedback

> **Plasma can buzz the pusher as a feedback cue.** Set [Vibration Pulse](Solenoid-and-Pusher) above 0 and the solenoid fires a short pulse train when a dart slot arms (a short buzz) and when the blaster overheats (a longer one), so you can feel the charge state without watching the screen.
>
> It is off by default, never runs while a real shot is in progress, and needs a solenoid, since there is nothing else to buzz with.

## How the new modes interact with other settings

Both Devotion and Plasma ignore Target DPS and Burst Length by design, so the home screen also drops its DPS line for them. There is no "set" figure to compare against.

Their timing is not adjustable from the menu. See [Not in the Menu](Not-in-the-Menu) for what lives in the firmware as a constant and why.
