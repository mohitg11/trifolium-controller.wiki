# Solenoid and Pusher

*Advanced > Solenoid / Pusher. All Device scope.*

Pusher hardware and its timing curve. One set for the whole blaster rather than per profile.

| Setting | Range | Takes effect | What it does |
|---|---|---|---|
| **Extend @ High V (ms)** | 0 to 60 | `Live` · `conditional` | How long the solenoid stays extended when the battery is at or above the High V Threshold. Only shown while Pusher Type is Solenoid. |
| **High V Threshold (mV)** | 0 to 30000, ±100 | `Live` · `conditional` | Voltage above which the High V extend time is used. Only shown while Pusher Type is Solenoid. |
| **Extend @ Low V (ms)** | 0 to 60 | `Live` · `conditional` | Longer extend time used as the battery sags, so dart push-through stays consistent as voltage, and therefore solenoid force, drops. Only shown while Pusher Type is Solenoid. |
| **Low V Threshold (mV)** | 0 to 30000, ±100 | `Live` · `conditional` | Voltage below which the Low V extend time is used. Between the two thresholds, extend time is interpolated. Only shown while Pusher Type is Solenoid. |
| **Retract Time (ms)** | 0 to 100 | `Live` | How long the pusher takes to retract before the next cycle can begin. Applies regardless of Pusher Type. Together with extend time, this sets the achievable-DPS ceiling that every mode's Target DPS clamps to. |
| **Vibration Pulse (ms)** | 0 to 20 | `Live` | Pulse width for the haptic feedback buzz Plasma uses to signal an armed dart or an overheat. 0 disables it entirely, which is the default. Keep it short: it is meant to be felt, not to move a dart. |
| **Pusher Type** | None / Solenoid | `Reboot` | Whether a solenoid's voltage-compensated timing curve, meaning the four fields above, applies at all. |
| **Reverse Direction** | on / off | `Live` | Flips pusher motor polarity, for a motor wired backwards. |
| **Debounce (ms)** | 0 to 200 | `Live` | Debounce specifically for the pusher's own cycle-detection switch. |
