# What Changed

If you are updating from an earlier build, these are the changes that will make the blaster behave differently before you touch a single setting. Each one is expanded on in its own page.

> **Device settings reset when the format changes.** Device config is now at schema version 2. Coming from a build that wrote version 1, the old file is discarded rather than partly re-read: pins, motor gains, solenoid timing and battery calibration all return to factory defaults. Dump your device config over Serial *before* flashing if you want a record of what you had. Profiles are unaffected, since the profile format still reads as version 1, and fields that did not exist before simply take their default.

## Structural changes

| Change | What it means for you |
|---|---|
| **Fire modes are a list** | A profile now holds between 1 and 10 fire modes that you add, duplicate and delete yourself, instead of exactly 3 fixed slots. See [Select-Fire](Select-Fire). |
| **Two new firing modes** | **DEVOTION** ramps its rate of fire up the longer you hold, and **PLASMA** charges while held and fires 1 to 3 darts on release. Both are selectable now. See [Firing Modes](Firing-Modes). |
| **Max RPM Cap is gone** | RPM fields no longer clamp to one shared ceiling you set. Each field's range is computed from that motor's **Kv** and your battery type, so Kv is now a limit that bites rather than just a display detail. See [Flywheel and RPM](Flywheel-and-RPM). |
| **Selector switch is mapped, not hardwired** | Each of the 3 switch positions is assigned to whichever fire mode you want, or left on Default, rather than position 1/2/3 meaning mode 1/2/3. |
| **Ranges and steps retuned** | Nearly every numeric field got a tighter range and a coarser step, so reaching a usable value takes far fewer clicks. Several time fields now read in seconds instead of milliseconds. |

## Behaviour changes

| Change | What it means for you |
|---|---|
| **Numbers land on round values** | Every numeric field now steps to the next multiple of its own step size, instead of adding that step to whatever odd number was stored. A Kv-derived RPM range no longer drags an offset through every value you can reach: a field stepping by 500 gives you `x000` and `x500`, not `x400` and `x900`. |
| **Idle RPM and Min Firing RPM go to 0** | Both used to inherit the `2 × Kv` floor meant for rev targets, which put their whole low end out of reach. Zero means something real for both, no idle and no minimum, so both now bottom out there. Default idle RPM is 1000. |
| **Plasma ignores the Rev switch** | Plasma drives its own rev, so pulling Rev no longer spins the wheels behind its charge ramp. On a dual-stage trigger this was very visible: the rev stage jumped to full RPM, then dropped back as the charge took over. |
| **Plasma fires mid-charge** | Releasing before the first dart arms now fires a single dart at whatever the ramp has reached, as long as the wheels are past Min Firing RPM. Charge length sets power below the first slot and dart count above it, instead of a short pull doing nothing. |
| **Pusher channel is locked out** | On ESC-driver boards the pusher shares a pin with one flywheel channel. That motor's **Enabled** and **Test This Motor** rows now refuse instead of driving the pusher. See [Motors and PID](Motors-and-PID). |
| **RPM editors wrap sensibly** | On a trigger-only build, running an RPM field past its top used to wrap around to 0. It now wraps to that motor's usable floor. |
| **RPM readings fixed on EDT ESCs** | An ESC sending extended telemetry (voltage, current, temperature) used to corrupt the RPM reading each time a non-RPM frame arrived, making the readout collapse toward zero. Non-RPM frames now hold the last good value. |
| **Rapid strings count properly** | Several shots can be waiting on their RPM dip at once, instead of only the most recent one. A 3-dart burst counts as 3. |
| **Battery voltage in RPM logs** | RPM captures now include a `Voltage_mv` column, and the web console charts it on its own right-hand axis against a real time axis in ms. See [Not in the Menu](Not-in-the-Menu). |
