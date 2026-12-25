# Protection and reset behavior — version 0.5

## Operation

The instructor's Faults section has separate **Switchgear: acknowledge / reset**, **Generator 1: acknowledge / reset**, and **Generator 2: acknowledge / reset** buttons. **Restart exercise** is the full scenario restart. An alarm reset preserves the clock, load, fault inputs, breaker positions, and event history.

Generator acknowledgement silences the modeled alarm annunciation and clears alarms whose conditions have dropped out. An active Woodward condition remains latched. Once the condition clears, a non-self-acknowledging alarm needs another reset. A subsequent fault must satisfy its entire pickup delay again. Self-acknowledging stages observe their dropout hysteresis and reset delay. Engine-delayed monitoring uses the imported release expression (12999) and delay (3315).

Switchgear reset clears the modeled transfer targets, synchronization timeout timers and feedback alarm timer. It attempts to release the LS6 load-shed holding alarm. Persistent overload picks it up again after the configured alarm delay. The second load-shed relay's synchronization off-delay is preserved. Reset is held while both main and tie breakers are physically closed. Fault switches are never silently repaired. After a successful lockout reset, the site resumes from its actual supply topology, including qualification, synchronization and cooldown where needed.

Beckwith current-trip target reset clears the modeled global current latch and rearms its pickup timers. Leaving a CT test input above pickup produces another trip. An unresolved physical fault remains unresolved.

## Breaker inputs

| Breaker | Beckwith | LS6 |
|---|---|---|
| 52-M | Aux A → IN1, wire 11601 | Aux B → DI8/terminal 74, wire 11703 |
| 52-GT | Aux A → IN2, wire 11602 | Aux B → DI5/terminal 71, wire 11702 |

Aux A follows breaker position; Aux B is opposite. Each has its own fault state. The LS6 closed indication is the inverse of its Aux B input. The main Aux A and Aux B fault switches can be operated independently. Contact updates retain the existing assumed 15 ms auxiliary travel. The LS6 transfer sequence waits for its feedback, while the separate Beckwith watchdog observes Aux A even if the LS6 has left the transfer state. Physical energized overlap is still measured from breaker position, not inferred from auxiliary contacts.

Source: switchgear drawing 200V-A0029058, sheets 116 and 117 (PDF pages 42 and 43). Sheet 117 also includes a racked-out contact in parallel with the main B contact; racking is not simulated. The 90/140 ms watchdog settings and 1-second contact-disagreement delay remain model assumptions, not decoded LS6/Beckwith firmware timing. The complete IPS transfer graph is not yet executed. The CSV and IPS graph expose additional timing which requires integration; do not treat the current watchdog as a validated Beckwith relay model.

## Woodward generator protection

The running model reads each loaded generator's own parameters. Implemented native stages include:

- Overfrequency and underfrequency, two levels each (1900–1961).
- Overvoltage and undervoltage, two levels each (2000–2061).
- Definite overcurrent, three levels (2200–2217), maximum measured phase current.
- Inverse-time overcurrent (4030–4037), Normal/Strong/Extreme IEC curves, voltage restraint (2224–2232), and the documented 327-second recognition limit.
- Reverse/reduced power and IOP/MOP overload levels.
- Ground-current levels, calculated from three balanced-angle CT phasors or the configured additional ground CT.
- Unbalanced current, voltage asymmetry, lagging/leading PF and phase-rotation inputs.

Monitoring enable, assigned alarm class, self acknowledgement, threshold, delay, hysteresis and dropout timing determine the result. Class A/B produce warnings. D opens the GCB and applies the configured cooldown; F opens and stops immediately. C/E request modeled unloading before opening; complete OEM unloading/mode behavior is not established. Manual shutdown does not run a cooldown. Shutdown latches inhibit new closes and automatic starts until cleared.

The generator manager evaluator also scans imported flexible limits and free alarms. Unknown field/communications inputs and unimplemented fallback semantics stay unresolved. Parsed expressions are not proof that all their physical inputs and downstream actions exist. The exported coverage inventory identifies this distinction.

The supplied AL profile enables only overcurrent level 1 (300%, 120 ms) plus inverse overcurrent (Extreme, Tp 0.18 s, Ip/I-start 102%). Both Woodward ground-fault stages are OFF. Importing a compatible file changes these settings; the simulator does not enable disabled protection just because a fault was injected.

## Beckwith source and implemented stages

The S-7600 export of `M7651A_AL_28MAY25.sup` is retained in `data/walmart-1362/beckwith-setpoints.csv`. It contains 22,764 rows, including bit expansions, and 22,329 unique scalar profile/settings entries. Firmware is D-0339V01.18.00; ActiveProfile=2 selects P3, named `100ms`. `beckwith-export-source.json` records the CSV hash.

The implemented relay stage families are 50ABC, 50N, 50GS, 51ABC, 51N, 51G, 27ABC, 59ABC, 81UO and 59Q where present in the export. Each stage reads its enable, pickup, delay/curve, input block and output mask. IN1/IN2 are bound to Aux A. The complete CR1/LS6 signal driving IN3 is unresolved; IN3 can be supplied explicitly for a relay test. Unknown blocking inputs hold the affected stage unresolved. The primary-trip isolation fault is not substituted for IN3. Supported inverse curves are IEC 0/1/2 and IEEE 15/16/17 with fixed reset. Electromechanical reset, custom/recloser curves, voltage restraint and load-encroachment supervision in the Beckwith engine are not implemented. Unsupported enabled curve modes are displayed as such.

P3 enables phase 50 at 30 secondary A / 0.30 s and phase 51 at 5 secondary A, IEEE Extreme, dial 18. The Beckwith IEEE equation uses **dial / 5**, unlike the Woodward IEC curve. The phase CT ratio is 800. Normal relay voltage uses the drawing's 277:120 external VT. Current stages drive their configured output mask and the modeled global IPS69 current-trip latch (GlobalLogic 5 → OUT7). OUT7 trips 52-M; OUT8 trips 52-GT. Residual 50N/51N are disabled in this profile.

Enabled functions outside this implementation, including 25, 32 and IPS transfer circuits, appear as **Not yet implemented** in Protection. Storing their settings does not execute them. The existing synchronizer and assumed transfer watchdog remain in operation. Full discrete-input conditioning, output pulse/seal-in characteristics, profile-switch logic and the complete Beckwith relay are unfinished.

## Instructor tests and observations

Conditions → each generator → Protection test inputs supplies labeled secondary-injection exercises. These values feed the protection engine only; they do not change bus physics or AVR/governor measurement inputs. The physical meters continue to show the electrical model. Protection shows the test measurement used by each stage. Phase-current inputs allow maximum-phase and calculated residual tests; direct ground CT input is used only when that source is configured. Voltage asymmetry and phase reversal are explicit test conditions, not a simulated unbalanced network.

Conditions → Beckwith tests uses secondary amperes and volts at the relay. These inputs persist in saved scenario JSON. They remain active until cleared, including across Restart exercise. That mirrors other retained site conditions; the test-input notice identifies them.

Protection displays pickup, delay, class/output mask, measurement, disabled status, timing, active latch and unresolved/unsupported functions. Generator front-panel alarms and the corresponding original-HMI frequency/voltage/class indicators reflect the new protection state. Full OEM alarm ordering, horn audio, display timing, event timestamps on the original HMI, and complete alarm-lamp mapping remain incomplete.

## Remaining work toward every setting

This release does **not** implement every controller setting. The main remaining areas are full start/stop permissives and retries, real discrete/analog I/O conditioning and wiring, LS6 protection/sequence execution, all Beckwith protection types and IPS graph execution, communications/failure handling, generator/load-management logic, special monitoring, exact voltage/current measurement configurations and all firmware-specific alarm/mode behavior. The network remains balanced; transient fault waveforms, negative/zero-sequence dynamics and breaker trip units require separate physical models. End-to-end comparison with the installed firmware and site recordings is still required.

References: supplied AL .wset files; P1 Woodward B37580 publication 37998, generator monitoring and alarm class sections; installed Beckwith M-7651A instruction book Rev 12MC3 (06-26), functions 50/51 and Appendix C; S-7600 CSV; supplied switchgear drawings and FPL test procedure. The current manuals are newer than some site firmware; firmware equivalence is not claimed.
