# easYgen implementation — build 0.8

This build adds controller terminal inputs and outputs to the running model. It does **not** establish 100% easYgen parity. The coverage CSV inventories every retained source setting; a referenced setting is not proof of complete functionality or firmware equivalence.

## Changes that affect an exercise

| Circuit | Settings and behavior |
|---|---|
| E-stop, DI1 | Normally closed, 20 ms, Class F, self acknowledge in the Walmart as-left files. An open circuit stops the affected generator, blocks starting while present and clears according to its settings. Existing GT supply-loss protection follows the resulting generator shutdowns. |
| Battery charger, DI9 | 60-second uninterrupted pickup, Class B, self acknowledge. A cleared contact resets the pickup timer. |
| Rupture basin, DI11 | Class B, 20 ms; wired to GEN2 only, as annotated on ECC sheet 107. GEN1 DI11 can still be tested at the terminal. |
| Generator bell alarm, DI12 | Breaker trip latch supplies the Aux A bell contact. Class D, 20 ms. Relay acknowledgement does not reset the mechanical breaker trip. |
| Spare inputs | Remain unwired by default. A terminal override goes through the loaded polarity, enable, delay, class and acknowledgement settings. DI6 retains the file's non-self-acknowledging Class F configuration despite being marked spare on the drawing. |
| GCB reply, DI8 | Uses Aux B. Energized means open; de-energized means closed. A terminal override changes the controller's reply without moving the physical breaker. Protection/load-control logic no longer substitutes Aux A. |
| DI7 / remote breakers | ECC sheet 107 connects R8 to DI7. The Walmart L-GGBMCB configuration receives the linked main and group-breaker state from the simulated LS6; it does not substitute the battery-charger input for the linked GGB. |
| Fuel sender, GEN1 AI2 | 4–20 mA maps to 0–100%; filter selection 3 gives 80 ms. GEN2 AI2 remains Off. Values are available to AnalogManager as 06.01–06.03. |
| Analog wire break | Current below 2 mA or above 20.5 mA; resistive input below 20 ohms or above 2040 ohms, accounting for offset. High/Low/Off selection, class and self acknowledgement are applied. A faulty reading is unavailable to dependent calculations. Voltage input has no wire-break monitor. |
| Relay outputs | Evaluates each assigned manager with delays. R1 is inverse: 99.01 is the logical OFF request, 13.01 is the energized relay. Other 13.xx entries show physical relay state. R6/R7 follow modeled GCB commands; their full firmware pulse/hold behavior remains unfinished. |
| AO1 / AO2 | Reads manager source, source endpoints, hardware endpoints, type and filter setting. The LCD shows the unfiltered target and filtered terminal level separately. AO1 is Off in the supplied site file. |
| AVR bias | AO2 terminal voltage now drives the simulated AVR. Changing its scale/filter, disabling it or opening the bias circuit affects generator excitation. The external AVR calibration is an instructor setting, provisionally ±3 V for ±5% voltage. This calibration is an assumption, not a verified AVR setting. |

Input state, conditioned alarm state and relay state are separate. An unavailable signal is not silently treated as a healthy measurement. General DI and wire-break alarms join the same existing alarm-class, acknowledgement, GCB trip and restart-blocking model as electrical protections.

## Controls and settings

Use **Setup → Conditions → Generator 1/2 → Controller terminals**. DI overrides are `-1` for the site wiring, `0` for de-energized and `1` for energized. Analog test values use the selected sender's terminal units. Scenario save/load retains these instructor inputs. The fuel level input sets the sender level; tank consumption and fuel transfer hardware are not modeled.

Use **Equipment → easYgen 3500XT → Next Page → Measured values → Discrete inputs/outputs** or **Analog inputs/outputs**. Scroll with the right-side keys. Protection lists the DI pickup, delay, alarm class and current state; the easYgen alarm list includes DI and wire-break alarms.

At the required access level, supported scalar DI, linear-AI and AO settings can be changed under **Parameter → Configuration → Configure application → Configure inputs/outputs**. Enter begins/commits; Back cancels. Invalid values are rejected before changing the running model. Edits do not reset the exercise clock or repair fault inputs. They are session-only, like the existing profile edits, and are not exported to the original `.wset` or scenario JSON.

## Remaining easYgen work, in dependency order

| Area | Remaining work |
|---|---|
| Operating modes and engine sequence | Apply mode-forcing priorities and front-panel restrictions from the mode managers. Execute GCS OFF / engine-run requests, AUTO start/stop requests, start-without-load, permissives, preglow, crank/rest/retries, firing-speed logic, gas/diesel sequences and fail-to-stop. The current plant start sequence is still simplified. |
| Engine relay wiring | Complete starter, engine-run, stop, excitation-enable and heater relay circuits. Displaying an evaluated relay does not yet mean every connected load is simulated. Do not use this build to certify these circuits. |
| Breaker operation | Full breaker control modes, commanded pulse/hold duration, reply failures, local/linked combinations, close release and neutral contactor sequencing. Fixed I/O assignment is implemented for the supplied site's core paths; other application modes need dedicated tests. |
| Analog inputs | Table A/B, VDO, Pt100/Pt1000 and other nonlinear senders; exact device measurement sampling, raw error representation and fault qualification. Unsupported sender curves show unavailable and cannot be selected through the new write path. |
| Analog outputs | PWM waveform/amplitude and external output modules. V/mA/PWM levels can be calculated, but the site's connected AVR accepts V only. Exact DAC behavior and calibration need hardware traces. |
| Managers | Resolve remaining signals and establish scan ordering, stateful/edge semantics and flexible-limit 25–32 fallback behavior against the matching firmware. The manual's fallback prose is ambiguous; this build continues reporting those paths unresolved. |
| Communications | CAN/J1939 ownership, message periods, stale data, bus loss, remote flags, engine ECU data/diagnostics and IKD modules. Existing healthy sharing/link values are a synthetic network, not a protocol implementation. |
| Regulation and setpoints | All source/mode combinations, import PF/kvar, alternate PID banks, LDSS/adequate generation, minimum-load bypass, derating and limiting. Validate governor/AVR gains and dynamic response against hardware. |
| Protection | Remaining engine/mains/special monitors, voltage measurement configurations, fault memory, all class/mode interactions, interdependencies and transient measurement behavior. Existing stage regression tests cover the implemented subset only. |
| Front panel and persistence | Remaining diagnostics, write validation/ranges, manager editors, genuine access behavior, counters, profile/setting persistence and firmware-specific menu availability. |
| Final parity check | Trace each required setting to a live consumer and exercise, compare timed I/O and sequences with P1/P2 hardware, and record revision-specific differences. No hardware-in-the-loop comparison has been performed. |

## Sources

- `AL_GEN1_28MAY25.wset` and `AL_GEN2_28MAY25.wset`, imported into the repository's panel profiles and `logic-program.json`.
- `EM-200V-A0002690-Diesel-Skintight 625kW (ECC).pdf`, sheets 106–108, including the GEN2-only rupture-basin and GEN1-only fuel-sender annotations. Source project archive remains unchanged.
- Woodward B37580, sections 4.4.2.1–4.4.2.5, 4.4.5.1, 9.3.2.9/10/13/40 and 9.4.2.10, retrieved through Woodward publication 37998. The available current manual describes a later revision than the site's 2.15 firmware; exact timing and revision differences remain validation items.
- Woodward B37581 P2 manual supplied by the user. P2 imports retain their own parameters; the shared I/O implementation does not establish complete P2 behavior.

The input scan and protection work runs on the simulator's 20 ms update. That is a model time step, not a claim about the controller's internal scan scheduler. The AVR scale is a documented provisional calibration. Native display pixel-for-pixel parity and hardware timing are separate from these software regression checks.
