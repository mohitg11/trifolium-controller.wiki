# Select-Fire

*Advanced > Select-Fire. Mixed scope.*

How the blaster switches between firing behaviours mid-session: live, not boot-locked. See [Home](Home) for how this differs from Profile.

**This is the section that changed most.** A profile's fire modes are now a list you build: 1 to 10 entries, added, duplicated and deleted from the menu, each with its own firing mode, name and timing.

| Setting | Range | Scope | Takes effect | What it does |
|---|---|---|---|---|
| **Fire Modes** | submenu | Profile | `Live` | The mode list itself. Rows "Mode 1" through however many you have, each showing that mode's name, then **New Fire Mode** at the end. |
| **Default Mode** | your mode list | Profile | `Live` · `conditional` | The fallback used when no switch position currently reads as pressed, such as a 3-way switch's middle position with only 2 pins wired, or when the position that *is* pressed has no mode assigned. Only shown for Select-Fire Type = Switch. |
| **Active Firing Mode** | your mode list | n/a | `Live` | Sets the live mode straight away, without writing to either saved file. The on-screen equivalent of flipping a physical switch. Shown for every Select-Fire Type, and also on the root menu as **Firing Mode**. |
| **Set Selector Switch Modes** | submenu | Profile | `Live` · `conditional` | Maps each switch position to a mode, described below. Only shown for Select-Fire Type = Switch. |
| **Select-Fire Type** | Off / Switch / Button / Screen | Device | `Reboot` | How the mode is chosen: a physical switch position, a momentary button that cycles through modes, the on-screen picker only, or disabled entirely. |

## Set Selector Switch Modes

*Profile scope.*

Three rows, **Position 1 / 2 / 3**, one per select pin. Each is set to a mode by name, or to **Default**, meaning that position falls through to Default Mode instead of naming a mode of its own.

A position whose select pin is not wired on your board does not appear at all. Positions are independent, so two of them can point at the same mode, and a mode can be reachable only from the menu with no switch position at all.

> **The switch wins, but the screen wins until the switch moves.** On a Switch build, picking a mode from Active Firing Mode overrides the switch. The physical position is ignored until the switch is *actually moved*, including moved to a position that grounds nothing, at which point the switch takes authority back and your override is dropped. So an on-screen pick is not sticky across a switch flick, by design.
>
> On Button builds a screen pick holds until the next button press. On Screen and Off builds nothing else touches it.
>
> One thing to know at power-on: Screen and Off builds always start on **Mode 1**, not Default Mode. Default Mode only applies to Switch builds.

## Fire Modes > Mode *n*

*Profile scope.*

One editor per mode in the list. Which rows appear depends on the firing mode you pick in the first row: a mode that fires exactly one dart has no Burst Length, one that sets its own rate has no Target DPS.

| Setting | Range | Takes effect | What it does |
|---|---|---|---|
| **Firing Mode** | 7 modes | `Live` | AUTO, BURST, BINARY, SAFE, SEMI, DEVOTION or PLASMA. What this mode does with the trigger. See [Firing Modes](Firing-Modes). |
| **Burst Length** | AUTO 1-500, BINARY 1-10, BURST 2-10 | `Live` · `conditional` | Darts per trigger pull. The range depends on the firing mode: Auto goes to 500 since it is a "keep going" number, and Burst starts at 2 because a 1-dart burst is just Semi. Hidden for Safe, Semi, Devotion and Plasma, which all fix their own count. |
| **Target DPS** | 1 to achievable max | `Live` · `conditional` | Desired darts-per-second. The firmware pads the cycle time to hit it, on top of your Solenoid/Pusher timing. Clamped to what your current timing can actually achieve, showing `N (max)` once you are at the ceiling. Hidden for Safe, Devotion and Plasma. |
| **Reversible** | on / off | `Live` · `conditional` | Turns the trigger into rev-on-press, fire-on-release: holding spins the flywheels up, letting go sends the burst. Good for a deliberate, pre-revved shot. Only offered for BURST and SEMI. |
| **Binary Timeout** | 0 to 5s, ±1s | `Live` · `conditional` | How long release-to-refire is allowed before it counts as a new, separate trigger pull. **Now per-mode**, where it used to be one profile-wide value. Only shown while this mode is BINARY. |
| **Include In Cycle** | on / off | `Live` · `conditional` | Whether the select *button* stops on this mode when cycling. Off keeps a mode in the list and reachable from the menu, but out of the button rotation, which is useful for parking a Safe or a novelty mode you do not want to tab through mid-game. Only shown for Select-Fire Type = Button. |
| **Name Override** | 14 chars | `Live` | Optional. Leave blank and this mode's display name is just its firing mode, such as `AUTO` or `PLASMA`. Type something here to override it. With several modes sharing one firing mode, naming them is what keeps the list readable. |
| **Duplicate** | action | `Live` | Appends a copy of this mode to the end of the list and returns to the list. The fastest way to make a near-identical variant. Refuses once the list holds 10. |
| **Delete** | action | `Live` | Removes this mode and closes the gap, then returns to the list. Anything pointing at it is fixed up for you: switch positions assigned to it revert to Default, and Default Mode falls back to Mode 1. Refuses to delete the last remaining mode. |

Deleting from the middle renumbers everything after it, so "Mode 3" is a position in the list, not a stable ID. If you rely on a particular row number, give the mode a name.
