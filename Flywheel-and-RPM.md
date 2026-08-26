# Flywheel and RPM

*Advanced > Flywheel / RPM. Mixed scope.*

How fast the flywheels spin and how they ramp, per the active profile, plus the control-loop safety limits that apply no matter which profile is loaded.

Several timing fields read in **seconds** on screen and step in whole seconds, even though they are still stored in milliseconds.

| Setting | Range | Scope | Takes effect | What it does |
|---|---|---|---|---|
| **RPM Mode** | Custom / Stage | Profile | `Reboot` | Custom: set every motor's RPM individually. Stage: set one RPM per flywheel Stage (1st or 2nd, assigned per motor under [Motors and PID](Motors-and-PID)) and every motor in that stage follows it. |
| **Per Motor RPM > Motor 1-4** | floor to ceiling*, ±500 | Profile | `Reboot` · `conditional` | Target RPM for each enabled motor directly. Only shown while RPM Mode is Custom. |
| **Per Stage RPM > 1st / 2nd Stage** | floor to ceiling*, ±500 | Profile | `Reboot` · `conditional` | One RPM per stage, applied to every enabled motor assigned to it. Limits come from the highest-Kv enabled motor in that stage. Only shown while RPM Mode is Stage. |
| **Dwell Time** | 0 to 10s, ±1s | Profile | `Reboot` | How long the flywheels hold at speed after a shot before starting to idle down. Covers rapid follow-up shots. Default 1s. |
| **Idle Time** | 0 to 60s, ±1s | Profile | `Reboot` | After Dwell Time expires with no more shots, how long the spin-down to Idle RPM takes. Default 0. |
| **Idle RPM (Custom) > Motor 1-4** | 0 to ceiling*, ±1000 | Profile | `Live` · `conditional` | Idle speed per motor, default 1000. **0 means do not idle**, so the wheels spin all the way down. Only shown while RPM Mode is Custom. Idle RPM follows the same Custom/Stage split as the main RPM targets. |
| **Idle RPM (Stage) > 1st / 2nd Stage** | 0 to ceiling*, ±100 | Profile | `Live` · `conditional` | Idle speed per stage, in finer 100 RPM steps than the per-motor rows. Only shown while RPM Mode is Stage. |
| **Spindown Speed** | 10 to 200, ±10 | Profile | `Live` | How quickly the flywheels are allowed to slow down once idling starts. Higher spins down faster. |
| **Rev Safety TO** | 0 to 60s, ±1s | Profile | `Live` | Auto-idles the flywheels if you hold Rev this long without firing a shot, guarding against leaving it spun up and forgotten. 0 disables the timeout, which is the default. Plasma manages its own rev, so this does not apply to it. |
| **Firing RPM Tol** | 0 to 10000, ±500 | Device | `Live` | How far below the target a motor may still be and count as "at speed". Smaller means it must get closer before firing, larger means it fires sooner into the spin-up. Measured against whatever RPM the mode is asking for *right now*, not the profile's full rev RPM, which is what lets Plasma fire part-way up its charge. |
| **Min Firing RPM** | 0 to ceiling*, ±1000 | Device | `Live` | A hard floor under the "at speed" point, so a low target cannot let a shot go at a uselessly low RPM. 0 removes the floor entirely and leaves Firing RPM Tol as the only gate. Its ceiling comes from the highest-Kv enabled motor. |
| **Rampup Timeout (ms)** | 100 to 5000, ±50 | Device | `Live` | If the flywheels have not reached firing speed within this long after a rev starts, the attempt aborts back to idle rather than waiting forever. Plasma is exempt, since a long charge is not a failed rev. |
| **Variable FPS** | on / off | Device | `Reboot` · `conditional` | When on and Select-Fire Type is Switch, the select switch's position at power-on picks the active profile. Hidden while Select-Fire Type is Off, where it has no effect. |

## \* Where RPM limits come from

There is no Max RPM Cap setting any more. Each RPM field takes its range from the motor it controls, using that motor's **Kv** (see [Motors and PID](Motors-and-PID)) and your **Battery Type**.

**The ceiling is the same everywhere:** what the motor could theoretically reach on a full pack, minus a margin of half a Kv per cell.

**The floor depends on what the field is for:**

| Field | Floor | Why |
|---|---|---|
| Per Motor RPM, Per Stage RPM | `2 × Kv` | A rev target the motor has to hold, set high enough that the wheels reliably start from rest. |
| Idle RPM, Min Firing RPM | `0` | Zero means something real for both: do not idle, and no minimum. |

Fields covering more than one motor (Per Stage RPM, Min Firing RPM) take their limits from the highest-Kv enabled motor in scope. A disabled motor is skipped entirely.

Both ends are pulled inward onto the field's own step size, so a 3200 Kv motor stepping by 500 bottoms out at 6500 rather than its raw 6400.

Two consequences worth knowing:

- A field you have not touched can start reading outside its own range after you change Kv or Battery Type. Step it once and it snaps onto the grid.
- If a field refuses to go as high as you expect, the number to fix is Kv, not the RPM.

## What "at speed" means

A shot only leaves once every enabled motor has cleared its at-speed threshold, which is:

```
max(current target RPM - Firing RPM Tol, Min Firing RPM)
```

The important word is *current*. For every mode except Plasma the target is the profile's full rev RPM, so this is the familiar behaviour. Plasma commands a fraction of that while charging, so its bar moves with the ramp, which is what lets a mid-charge release fire at partial power.
