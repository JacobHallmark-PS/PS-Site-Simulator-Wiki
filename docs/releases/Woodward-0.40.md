# Build 0.40 — Beckwith M-7651A function and logic parity

Every protective element and logic circuit the exported relay package enables is now executed. `Protection` no longer lists a Beckwith function as "Not yet implemented" in any profile of either site package.

## The IPS logic netlist executes

The S-7600 export stores each profile's IPSLogic1-8 circuit as a gate list plus wires. Until this build the netlist was only drawn on the Logic tab. It now runs every scan.

`src/BeckwithIpsLogic.cs` implements the eight node types the export uses: `UserInput`, `UserOutput`, `And`, `Or`, `Not`, `Delay` with separate rise and fall times, `Latch` with reset on port 0 and set on port 1, and the `LogicBit_` constant. Profile *N* circuit *i* is the relay's IPS((N-1)×8+i) element. Profile9 is the global common-logic group COMLOGIC.1-8.

Sixteen circuits are non-trivial and identical between the Destin and Edinburg packages.

### Delay gate units

The export names its delay attributes `MillisecondsRD` and `MillisecondsFD`, but the stored values are relay processing intervals — quarter cycles. Two independent checks support that reading, and the instruction book does not document the block at all.

**Coordination.** The exported 100 ms profile has to let the LS-6 primary stage (90 ms) and the breaker (40 ms) clear before its own backup acts. A literal millisecond reading puts that backup at 34 ms, ahead of the primary, which would make a closed transition impossible. A quarter-cycle scale puts it at 142 ms.

**Setting values.** The same scale turns the netlist's raw 120 and 2400 into exactly 500 ms and 10 s. A millisecond reading produces 1202 ms, which is not a value an engineer enters.

This remains an inference. It is scored below full marks in the Beckwith ledger, and either an IPScom IPSlogic reference or a commissioning timing record would settle it.

## Profile selection comes from the relay

Profile9 carries the scheme selection, recovered rather than assumed:

| Circuit | Element | Logic | Selects |
|---|---|---|---|
| IPSLogic1 | COMLOGIC.1 | `NOT IN11 AND NOT IN12` | P1 — LTP |
| IPSLogic2 | COMLOGIC.2 | `IN11 AND NOT IN12` | P2 — STP |
| IPSLogic3 | COMLOGIC.3 | `IN12` | P3 — 100 ms CTT |

That agrees exactly with the AAS drawing note: remove jumpers for LTP, TB1+TB2 for STP, TB1+TB3 for 100 ms CTT. Build 0.39 produced the same mapping from the drawing alone; it is now driven by the relay's own logic, and the two are cross-checked in the test suite.

COMLOGIC.5 is the current-trip seal-in — a latch of every 50 and 51 trip bit, cleared by RESET, driving OUT7. That replaces the hardcoded OUT7 latch. COMLOGIC.6 is the inverse of the 27/59/81 trip bits.

Only the Edinburg package presents a selectable set. Destin is jumpered TB1+TB3, has no ICA, and its P1 and P2 are uncommissioned stubs with 0.10 A overcurrent pickups — a relay actually placed on them would trip on store load. P3 is therefore Destin's installed profile regardless of the instructor's selection, and the LTP jumper exercise runs on Edinburg.

## Backup parallel protection is now the relay's own circuit

The assumed 140 ms Aux A watchdog is superseded by the P3 circuits:

- **IPSLogic4 → OUT7.** Main closed at least 5 s, and both auxiliaries agreeing for 8.3 ms, opens 52-M.
- **IPSLogic3 → OUT8.** The mirror case opens 52-GT.
- **IPSLogic5 → OUT7 and OUT8.** A parallel persisting 142 ms trips both sources and locks the scheme out.

The first pair is directional: it opens whichever source had been established, which is the outgoing breaker in a transfer. Only the both-outputs stage is a lockout; a single-breaker circuit is the coordinated transition. Measured closed-transition overlap therefore drops from 75 ms to 60 ms, still inside the 100 ms target.

A controller bench exercise isolates the trip outputs at the test switches. The logic still runs and is reported; it cannot reach a trip coil.

## Elements added

| Element | Modeled from |
|---|---|
| 25 sync check | Angle, slip, magnitude and min/max voltage windows drive the OUT6 close permissive. It never commands a breaker open |
| 32 directional power | Per-unit base is the specification's nominal secondary VT × CT product referred to primary. A negative setpoint is a reverse-power element |
| 67P / 67N / 67Q | Definite-time sub-element with a ±90° band about the maximum torque angle and a minimum polarizing voltage |
| 27PP / 59PP | Phase-to-phase voltage, √3 × the phase measurement |

Directional elements need a current angle. A secondary injection has none unless the instructor supplies one, so 32 and 67 report "Not modeled" rather than healthy until `BeckwithTestAngle` is set. Virtual inputs VIN1-VIN19 are modeled de-asserted, because no exported logic or comms path asserts them.

On Walmart 5809 LTP the two reverse-power stages are worth noting: 32ABC.1 (−0.05 PU, 1.90 s) is blocked by IN3, which is the enabled parallel-protection input in LTP, leaving 32ABC.2 (−0.40 PU, 0.32 s) as the live export trip.

## Smart buttons

The recovered `beckwith-SmartButton.txt` assigns only `S1 SelectPhase`, `S3 ProfileSwitch` and `S9 Reset`. The remaining lower buttons are unassigned in this package rather than unimplemented, and the panel now says so.

## ATS mode switch and the CD set operating modes

Two related corrections, both taken from the CD sets' sequence of operation.

**The ATS mode switch had the wrong sense.** The simulator treated ATS OFF as a blanket transfer inhibit and defaulted the switch ON. The wiring shows ATS ON selects the LS-6 backup ATS circuit for a **temporary** generator, with SCS OFF, routing its start relay to the temporary-generator terminals. **ATS OFF is the normal position for the installed-generator system** and must not block either store's transfer sequence. The switch now defaults OFF, ATS ON runs the temporary-generator relay circuit instead of the normal sequence, and the LS-6 start contact is reported separately from the installed easYgen start commands.

**Load management and load curtailment are different modes.** The 5809 CD set lists three:

| Mode | Sequence of operation |
|---|---|
| Standby | Supplies a dead, isolated feeder for the outage, with an automatic synchronized make-before-break return once service is restored |
| Load management | Synchronized **long-term parallel** operation with the utility for automatic, remote-controlled load management |
| Load curtailment | Synchronized **short-term parallel** operation **followed by the automatic opening of 52-M**, for blipless isolated operation |

The simulator previously treated any long-term-parallel transfer as sustained peak shave. Curtailment now parallels, waits for the generators to take the load, then opens 52-M and runs isolated, exactly as the CD set describes. Sustained parallel is a separate **Start load management** command, offered only in the long-term parallel scheme.

Ending load management follows the CD set's return sequence — "ramp down generator loading", then open the breakers — rather than dropping 52-GT immediately. 52-M stays closed throughout, so the store sees no interruption.

## Application shell

The app previously opened straight into the simulator, and on launch it opened into **nothing**: the tab control's custom template did not name its content presenter `PART_SelectedContentHost` and set no initial `SelectedIndex`, so no page was selected and `SelectedContent` was null. The navigation buttons still highlighted the first page, which made it read as a blank HMI. Every check navigated explicitly before asserting, so the suite never saw it. `--verify-ui` now asserts the first page selects and materialises before any navigation.

Around the simulator there is now a shell:

- **Home screen** with a library of seven exercises, each with a summary and what to watch for. Choosing one applies its scheme, load and instructor faults, then enters the simulator.
- **Session modes.** Trainee mode collapses the instructor column and hides the Conditions and Controller files pages. The exercise itself runs identically. The column carries a `MinWidth` for its splitter, so hiding it has to clear that too; `--verify-ui` now asserts the column actually reaches zero.
- **Detachable instructor console.** `View → Instructor console in a separate window` (`Ctrl+E`) moves the instructor controls into their own window. The exercise can then run on a classroom display while the instructor drives it from a screen the students cannot see. Closing the console docks it back. `--verify-ui` covers the round trip.
- **Menus** for File, View, Exercise and Help, with `Ctrl+H` home, `Ctrl+O`/`Ctrl+S` scenario load and save, `Ctrl+R` report, `Ctrl+I` instructor toggle, `Ctrl+D` theme and `F1` reference.
- **After-action report** exported as HTML: exercise setup, final breaker and bus state, lockout and protection status, and the full sequence of events.
- **In-app reference** covering the sequence of operation, door switches, relay profile selection, alarm classes and the trainer's stated limits.
- **Light and dark themes** applied through resource tokens. Device replicas are deliberately excluded — the HMI, relay face, easYgen displays and switchgear doors keep their real colours in both themes, because those are the hardware a trainee has to recognise.

## Parity

**Beckwith parity: 77.25%**, tracked in `data/beckwith-parity.json` against the same rubric.

The Walmart 5809 generator relay test report turned out to carry far more than the 51 curve. It is an OMICRON CMC356 record of the physical M-7651A on 12 May 2026, tested on **P1**, with measured pickups and operate times for 25, 27, 32, 47, 50, 51, 59, 67 and 81. Its expected-value column is an independent record of the relay's configuration, and all twenty-six imported P1 setpoints checked against it agree exactly.

Four items reach 1.00 on that evidence:

| Item | Comparison |
|---|---|
| Setpoint import | 26 values across nine elements match the test plan |
| Overcurrent 50/51 | Measured 7.653 s at 2×, 2.951 s at 3×, 1.633 s at 4× on the slowest phase, against a modeled 7.617 / 2.917 / 1.601 — inside the relay's 2-cycle or 5% accuracy |
| Directional power 32 | The per-unit base reproduces the tested currents: 0.05 PU at 250 mA, 0.40 PU at 2.000 A, with 1.919 s and 337.6 ms measured against 1.90 s and 0.32 s configured |
| Frequency 81 | All four stage pickups and three operate times match |

The 32 result is the most useful confirmation, because the per-unit base was the one part of that element modeled purely from the specification table. The 67 torque-angle band is also confirmed: the commissioning boundary angles of 44.50° and −135.50° are the ±90° edges about MTA 135.

What the report does **not** contain: relay serial, firmware revision, active-profile record, PT ratio, output/input assignments, any frequency-difference sync case, separate 67N/67Q tests, phase-to-phase 27PP/59PP tests, and any exercise of the IPS logic. The delay-unit inference above therefore stands unresolved.

**Woodward parity: 70.50%**, unchanged.

Executable: `artifacts/0.40/PS-Site-Simulator.exe`  
SHA-256: `2849C74EE97544D09199BEB760231D799BDBDB2ED293C43CD716D557AA101EEE`
