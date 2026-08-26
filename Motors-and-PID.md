# Motors and PID

*Advanced > Motors & PID. All Device scope.*

Per-motor hardware configuration and PID tuning, which are wiring facts rather than something you would want to differ between profiles. Plus the flywheel control algorithm and the diagnostic tools.

## Motor 1 (2, 3, 4 identical)

| Setting | Range | Takes effect | What it does |
|---|---|---|---|
| **Enabled** | on / off | `Reboot` · `can lock` | Whether this motor channel is wired and used at all. Reboot-required because enabling a channel live could crash the firmware on a channel never set up at boot. A disabled motor is also skipped when RPM ranges are computed. Refuses on the one channel that shares its pin with the pusher, described below. |
| **Stage** | Stage 1 / Stage 2 | `Reboot` | Which flywheel stage this motor belongs to, pre-accelerate or final stage. Feeds Stage RPM Mode and the home-screen RPM readout grouping. |
| **KP / KI** | 0 to 2.00, ±0.1 | `Live` | Proportional and integral gains for this motor's speed control loop. There is no D term: it was unused at the default of 0 and was removed. |
| **Poles/2** | 1 to 10 | `Live` | Half the motor's magnetic pole count, needed to convert electrical RPM to real mechanical RPM. Check your motor's spec. Get it wrong and every RPM reading is wrong by that factor. |
| **Kv** | 500 to 5000, ±10 | `Live` | The motor's Kv rating in RPM per volt, from its spec sheet. **Load-bearing:** together with Battery Type it sets the floor and ceiling of every RPM field for this motor. See [Flywheel and RPM](Flywheel-and-RPM). |
| **Test This Motor** | action | `Live` · `can lock` | Spins just this one motor at a fixed test speed for about 2 seconds, others held off. A quick per-channel balance and wiring check without firing. Refuses on the pusher's channel, as above. |

## On ESC-driver boards, one motor channel is the pusher

Those boards drive the pusher through one of the four ESC outputs rather than a FET, so that channel's pin belongs to the pusher, not a flywheel. Commanding it as a flywheel would command the pusher instead.

On the Trifolium **v1.0 ESC**, **v1.1 ESC** and **v1.2 ESC** boards, that channel is **Motor 3**.

Its **Enabled** and **Test This Motor** rows are still listed, but selecting either one explains itself and does nothing. This is the one place where a row refuses rather than hides, because a silently missing Motor 3 would be more confusing than a row that tells you why.

- Stage, KP, KI, Poles/2 and Kv stay editable. They are harmless on a channel that cannot run.
- Storage Discharge and the other motors' tests skip the channel too.
- On FET-driver boards nothing is locked and all four motors behave identically.

If that channel somehow is enabled at startup, the firmware refuses to boot and logs `Motor conflict with solenoid drive pin` rather than driving the pusher as a flywheel. The menu lock exists so you cannot get into that state from the device.

## General

| Setting | Range | Takes effect | What it does |
|---|---|---|---|
| **Control Type** | PID / TBH | `Live` | Which control algorithm holds the flywheels at target RPM. PID is the standard choice. TBH (take-back-half) is an alternate algorithm some builds prefer. |
| **EMA Filter** | 1 to 4 | `Live` · `conditional` | Smoothing strength on RPM readings. Higher smooths out more noise but reacts more slowly to real changes. Only shown while Control Type is PID, since TBH does not use it. |
| **I Threshold** | 0 to 500, ±10 | `Live` · `conditional` | PID integral-term tuning threshold. Leave at default unless you know you need to change it. Only shown while Control Type is PID. |
| **Throttle Cap** | 0 to 2000, ±10 | `Live` · `conditional` | Extra throttle headroom TBH uses on the initial rev, before its own feedback takes over. Only shown while Control Type is TBH, since PID does not use it. |
| **Auto-Tune PID** | action | Placeholder | Still a "coming soon" screen. A full relay-based auto-tuner was built and bench-tested, but produced badly broken gains on real hardware, so it is disconnected pending a fresh design pass. Nothing runs if you select this. |
| **ESC Dashboard** | read-only | `Live` | Live per-motor voltage, current, temperature and stress from the ESCs, if your ESC firmware reports it. Rev works from this screen so you can see numbers while spinning. |

> **If your RPM readout used to sag toward zero, try again.** On an ESC sending extended telemetry, every voltage, current and temperature frame was being treated as an RPM frame and divided by the pole count again, so the displayed RPM decayed the more telemetry the ESC sent. Frames that are not RPM now leave the reading alone. Nothing to configure.
