# easYgen implementation — build 0.10

This build adds engine and DC protection, timed/loaded TEST operation, and corrections to shutdown and alarm-reset sequencing. The loaded settings govern the implemented functions. Full P1/P2 hardware parity is not established.

## Instructor controls

Open **Setup → Conditions → Generator 1/2 → Controller terminals → Engine faults and measurements**, edit the inputs, then **Apply changes**.

- **Engine continues running after stop command** holds an already running engine on after its fuel/run request drops. The stop-malfunction monitor must complete its configured delay. Removing the fault lets the engine coast down.
- **Remove engine driving torque** models loss of engine drive. An unloaded engine loses speed; a machine still connected to a live bus can continue rotating. It does not force a connected machine's RPM to zero.
- **Override speed measurement** supplies an independent RPM input to engine monitoring and AnalogManager. **Speed measurement unavailable** propagates an unavailable input. These do not alter physical shaft speed.
- Battery voltage and charge-alternator D+ are independent instructor inputs. The default is 28 V; charger regulation and cranking voltage sag are not simulated. Battery loss makes the battery measurement unavailable.

These controls persist in saved scenarios. Alarm reset does not alter them. The easYgen engine display shows the RPM and battery measurements used by the new engine functions; an unavailable measurement displays a dash. Existing secondary electrical test inputs remain separate from normal bus/regulator meters.

## Implemented engine protection

| Function | Source settings | Behavior |
|---|---|---|
| Overspeed stages 1/2 | 2100–2111 | Independent enable, threshold, pickup delay, gate, class and self acknowledgement; 50 RPM hysteresis. |
| Underspeed stages 1/2 | 2150–2161 | Independent settings and 50 RPM hysteresis; the loaded engine-monitoring gate must release first. |
| Speed/frequency mismatch | 2450–2455, 2458; speed source 1600/15155 | Compares RPM-equivalent frequency with measured generator Hz above the activation level and checks the firing indication. Uses its own pickup delay, class and reset selection. Transport, filtering and all speed-source variants are not reproduced. |
| Stop malfunction | 2500–2503; speed detection 12989 | Starts timing when fuel/run output drops and speed remains detected. Uses the configured class and self acknowledgement. |
| Unintended stop | 2650, 2651, 2657; 12989 | Detects loss of speed after running has been detected while the run/fuel request remains asserted. It latches and resets according to its settings. |
| Battery OV stages 1/2 | 3450–3461 | Separate thresholds, delays, gates, classes and self acknowledgement. |
| Battery UV stages 1/2 | 3500–3511 | Separate settings, 0.1 V hysteresis and one-second dropout. |
| Charge alternator | 4050–4055 | Loaded monitoring/gate/class/reset/delay; 20 V threshold for a battery input above 15 V, otherwise 9 V. It is disabled in the supplied site files. |

The new alarm command variables are 05.01–05.07, 05.11 and 08.01–08.04. RPM and battery values feed AnalogManager 11.51/11.01 and 10.54/10.04 respectively. The percentage bases are rated engine RPM and 24 V. An unknown input cannot clear a latched alarm or complete an interrupted pickup/dropout timer.

An electrical frequency injection can operate both under/overfrequency and speed/frequency mismatch. The underfrequency regression disables mismatch in its isolated fixture to test the longer underfrequency delay; normal simulations retain both source functions.

## TEST and shutdown sequencing

Parameter 4672 selects no-load, loaded, timed or breaker-access TEST. The imported OFF selection disables the TEST key and forced-TEST entry. Timed variants use 4679 and return through 4680 to STOP, MAN, AUTO or the mode preceding TEST. The generator header displays remaining seconds. An expired timer cannot override a forced TEST mode; it completes when that forcing releases. Starting another TEST begins a new timer. Returning to AUTO evaluates whether any run demand remains and applies cooldown when appropriate.

Loaded TEST requests GCB synchronization/closure through the existing permissives. It does not fabricate a command to transfer the site's LS6-controlled GT breaker. Full TEST behavior for every linked/local breaker arrangement and transition mode is still incomplete. The existing emergency site demand can request connection during a no-load TEST when utility is lost.

Source-forced STOP no longer prematurely opens a GCB being unloaded by a Class C/E alarm. Class C unloads, opens and cools; Class E unloads, opens and stops. Existing Class D/F immediate-opening behavior remains. The `Cooldown w/o breaker` selection (3322) now applies to the None/GCB-open application cases described by the manual, rather than suppressing cooldown merely because a generator had not closed its breaker.

Supported engine/DC protection scalars and TEST selection/time/return settings join the live parameter editor. Writes remain session-only. Manager expression editing, saving controller changes to scenarios, and writing original .wset files are not implemented.

## Reference and remaining work

Values and equations come from the supplied AL_GEN1_28MAY25 and AL_GEN2_28MAY25 profiles; the supplied P2 profile remains separately applicable. Woodward B37580, retrieved as publication 37998, supplies engine monitoring, TEST, alarm and AnalogManager descriptions. It is later than the site's 2.15 firmware; the supplied B37581 P2 manual remains a separate reference. No physical controller or firmware runtime was compared.

The ECC drawing was also checked at sheet 109. R4 drives the ECU ignition circuit, R9 drives its stop-request circuit through a normally closed contact, and the R3 AVR excitation-disable connection is explicitly optional for run-up synchronization. R2 disables generator heaters. These are not interchangeable starter/fuel contacts. Complete relay-to-engine wiring has not been connected to the physical model; the optional AVR circuit must not be silently treated as fitted.

Remaining easYgen work includes:

- Gas/Off start-stop sequences, complete External supervision, critical/idle operation, startup Last persistence, counters and maintenance functions.
- Complete engine and breaker relay wiring, command pulses/hold modes, reply failures, local/linked breaker arrangements and neutral contactors.
- Remaining LogicsManager/AnalogManager sources, firmware scan/edge semantics and flexible-limit 25–32 fallback. The available fallback prose is ambiguous, so these paths remain reported unresolved.
- CAN/J1939/module ownership, communication loss and stale data, complete measurement sourcing, nonlinear senders and physical input sampling.
- Remaining regulator/PID-bank modes, load-dependent starting/stopping, derating/limiting, mains/special protections and mode interactions.
- Complete front-panel diagnostics/editors, password/access behavior, settings persistence and revision-matched controller comparisons.

See **Verification.md** for the executed checks. The coverage CSV records source references, not a functional-completion percentage.
