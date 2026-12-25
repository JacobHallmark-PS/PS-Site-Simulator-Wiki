# Electrical model and controller bindings — 0.2

For build 0.3, these electrical relationships remain in use. `Synchronization-0.3.md` adds phase integration, GCB/LS6 acceptance, independent synchronizing control, and cooldown reconnection. It supersedes the former fixed synchronization interval. The inactive voltage-target ramp now tracks terminal voltage to avoid a stale zero-volt target after a failed start.

The model runs in fixed 20 ms electrical steps inside the existing 1 ms breaker/event clock. Physical values are shared by the HMI, overview and trends; neither the display refresh rate nor caller batch sizes determine results.

## Electrical relationships

Utility is an infinite bus: frequency is exactly 60 Hz unless an explicit frequency fault is enabled. Utility voltage follows its configured baseline and a correlated stochastic disturbance. Generator breakers connected through 52-GT and closed 52-M lock their terminal frequency and RPM to utility. Utility supplies or absorbs residual real/reactive power.

The physical governor uses native speed droop and a first-order torque response. Woodward speed bias changes the governor's speed reference within ±90 RPM. In grid-parallel operation that reference error changes mechanical kW while actual speed remains grid-locked. When isolated, net torque changes common bus frequency through an aggregate inertia equation. Rotational energy accounts for the instantaneous difference between engine mechanical power and electrical load.

Excitation follows a first-order AVR response and the Woodward ±5% rated-voltage bias. A configurable underfrequency roll-off and startup ramp affect voltage buildup. Exciter droop relates internal emf, terminal voltage and kvar. Grid-parallel terminal voltage follows utility; voltage bias changes kvar. Isolated voltage is solved from all exciters and the load's reactive requirement. Automatic control corrects frequency/voltage and load-share errors.

P, Q, apparent power and current remain linked: `S = sqrt(P²+Q²)`, `I = 1000 S / (sqrt(3) VLL)`, and signed desired generator PF determines Q direction. Site load PF is lagging. No independent current override can create a contradictory P/Q/V state.

Physical parameters are synthetic and configurable, not inferred from controller settings or asserted as measured engine/alternator constants. The constant-power aggregate and simple inertia model are intended for normal operating and moderate load-step exercises; severe collapse, stall, harmonics, per-phase faults, inrush and protection response are not validated.

## Imported generator control paths

| Path | Parameters / source |
|---|---|
| Nameplate | 1752 kW, 1758 kvar, 1766 volts, 1754 current; this site is 60 Hz / 1800 RPM |
| P and Q enabled | LogicManager 12940 / 12941: MCB closed AND own GCB closed AND GGB closed; binds auxiliary feedback |
| Frequency release | LM12909; minimum frequency 5516 and delay 5517 |
| Voltage release | LM12938 = NOT FL1; minimum voltage 5616 and delay 5617; FL1 compares generator frequency with 58 Hz |
| Frequency target | LM12918, AM5518 / AM5519; target ramp 5503 = 2 Hz/s |
| Voltage target | LM12920, AM5618 / AM5619; AM5619 incorporates generator frequency percentage; ramp 5603 = 3%/s |
| Real-power target | LM12269 / LM12998 / LM12919; AM5539 / 5540 / 5606 / 5609; mode parameters 5526 / 5527 / 5796 / 5999 |
| Default real-power mode | Import, 20 kW; per-unit target allocated across the online units |
| Real-power ramp and cap | 5522 = 3% rated kW/s; 5523 = 86.4% = 540 kW per generator |
| Reactive target | LM12921; AM5638 / 5639; mode 5743 / 5744; default Gen.PF = 1 |
| Reactive ramp | 5622 = 3% rated kvar/s |
| Reactive limits | 5792 = 80% inductive / 5793 = 50% capacitive, relative to rated kvar 1758; 5791 = 90% current relative to 1754, converted using actual terminal voltage |
| F/P/V/Q PID gains | 5510–5515 / 5610–5615; physical mapping and derivative scaling remain approximate |
| Load sharing | 5531 / 5631 On; gain 4522 = 1.5 and 4543 = 1.25; interface 9924 = CAN; fast period 9921 = 0.1 s; static segment 1723 |

Target selectors and applicable expressions are evaluated through the imported manager definitions. This is a bounded set of integrated paths, not execution of every generator manager. Site-level transfer inputs still originate in the preview sequence. Manual controls are scenario overrides and do not alter AL source records.

The load-share model samples healthy peers on the configured period and compares rated utilization. Isolate control combines frequency/voltage errors with load-share errors. In imported mains-PF mode, each unit's PF target controls its kvar independently. The model weights reference error by the configured share gain, following the manual prose; the diagram places the gain differently. Exact scaling, timing, join/load-on ramps, network failure/failover and dynamic segment selection require validation. No CAN traffic is generated.

Reactive limits constrain requested Q and flag limitation; they are not an implementation of complete overcurrent or excitation protection. Manual output overrides intentionally bypass the automatic regulator. A terminal value can briefly overshoot as physical response catches up.

## Load and measurement variation

A seeded generator drives correlated background kW, utility-voltage and load-PF disturbances. Staggered HVAC/refrigeration cycles and irregular freezer-door activity combine with a daily store-activity curve. The baseline applies at the configurable reference hour. Defaults peak in activity around 15:00; these are synthetic exercises rather than a measured retail profile. Separate smooth speed/excitation disturbances make unloaded generator readings move; they never alter infinite-bus frequency.

A scenario saves all exposed site/environment and generator-control values. Reset restarts the seed, clock, physical state and regulator memories. The last 30 minutes of 1 Hz samples can be exported; live graphs show 10 minutes. Reset clears the history. The utility frequency-fault setting is retained with other conditions.

## Reference

Woodward B37580, publication 37998, current 2.16 manual: generator reactive limitations (PDF pp. 337–340), load sharing (pp. 362–367), PID/controller settings and AnalogManager descriptions. Local reference: `woodward-37998-current.pdf`. Site firmware is 2.15; matching firmware documentation and captured controller traces are needed before equivalence claims. Source settings and drawings remain authoritative for site-specific configuration.
