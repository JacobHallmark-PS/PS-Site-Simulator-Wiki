# easYgen implementation — build 0.11

This build connects the generator breaker command and supervision functions to the running easYgen model. It extends build 0.10; full device/firmware parity remains unfinished.

## GCB command and feedback paths

| Function | Settings | Implemented behavior |
|---|---|---|
| Close output R6 | 3414, 3416 | Impulse output stays energized for the configured pulse duration even after the mechanical contacts close. Steady output remains asserted until an open command or shutdown removes it. Loss of the modeled steady holding output initiates physical opening. |
| Open output R7 | 3403 | N.O. energizes for opening; N.C. de-energizes. The opening state remains active until Aux B reports open. Not used leaves the relay under its manager; the parameter editor requires Steady close when the open relay is unused. |
| Automatic unlock | 3405, 5708 | An open pulse precedes each close attempt when enabled. Closing still requires synchronization after that interval. Cancelling the synchronization request cancels the pending unlock. |
| Close supervision | 2600, 2601, 3418 | Separate close pulses count as attempts. Missing close reply exhausts the configured count and issues 08.05. A closed reply lasting five seconds resets the count. Exhausted attempts remain blocked even if the alarm class is Control. Acknowledgement permits a fresh attempt cycle without changing the physical fault. |
| Open supervision | 2600, 2601, 3420 | Open-command timing and Aux B operate 08.06. Physical opening does not clear the monitor while feedback still indicates closed. An active missing reply remains latched when acknowledged. |
| GCB 50BF | 1929–1933, 1939 | Uses average phase CT current, an open indication from Aux B, threshold, uninterrupted delay, enable manager, alarm class and self acknowledgement. Values at/above the documented 320% applicability boundary are unavailable to this function. |
| Synchronization alarm | 3060–3063 | 08.30 uses the configured monitoring selection, delay, class and self acknowledgement. Manual reset starts a new synchronization interval. The native alarm appears once in device alarm lists; disabling monitoring suppresses the device alarm. |
| Immediate open | 12886 | Opens GCB without an engine-stop request and blocks reclosure while asserted. |
| MAN open / close | 12976, 12977 | Commands apply in MAN; open takes priority. Closing goes through GCB release and synchronization. |

The site's P1 settings select a 0.5-second close pulse, five closing attempts, 0.5-second open supervision, N.C. open relay and no automatic unlock. GCB monitoring is Class B. 50BF is disabled and remains disabled until enabled in an exercise.

The command variables 04.20 and 04.70 carry closing-output and opening-sequence state. 08.05, 08.06, 08.46 and 08.30 carry the native monitor results into LogicsManager. Physical relay state remains distinct from the logical N.C./N.O. opening command.

Aux B governs the controller's close response. A breaker that physically closes with Aux B stuck in its open-breaker indication can therefore receive five close pulses and a fail-to-close alarm while remaining physically closed. The simulator records one actual contact closure, not five imaginary movements. Conversely, false closed feedback blocks an initial close attempt. The existing physical phase, slip and voltage checks still govern actual closures.

## Instructor controls and reset

Open **Setup → Conditions → Generator 1/2 → Controller terminals**. **GCB fails to close** and **GCB fails to open** are independent mechanical-fault inputs, retained in saved scenarios. Use DI8 to override the wired Aux B input independently of breaker mechanics. The physical breaker cannot be repaired by alarm reset.

The generator's acknowledge/reset button clears a completed closing-attempt failure and permits another counted cycle. A persistent mechanical closing fault therefore times and relatches. For an open failure, correct the mechanical fault or feedback, allow the input scan to observe the open reply, then reset the target. 50BF uses its configured self acknowledgement or manual reset after its condition clears.

The parameter editor now accepts the supported GCB command, monitoring and synchronization settings at the required access level. Pulse/delay ranges and integral attempt counts are validated. Changes remain session-only; they do not rewrite the original .wset files or become part of a scenario's controller configuration.

## Timing and physical limits

- Pickup and relay updates use the simulator's 20 ms controller scan. Breaker movement and phase continue at 1 ms. The existing physical auxiliary travel assumption is 15 ms.
- A failed close pulse completes before another attempt can start. The model inserts a separate 20 ms output scan with the relay off, then requires fresh synchronization permission. The available manual defines pulse width, attempt count and the five-second reply reset, but does not establish the complete firmware retry cadence. This gap and the scan cadence require controller comparison.
- Steady holding, N.C. trip and automatic-unlock functions are idealized command circuits. Coil voltage, mechanical anti-pumping, stored energy, interposing-relay timing and seal-in hardware have not been reproduced. Existing cancellation of an in-flight close remains a model assumption.
- The LS6 transfer engine, linked GGB/MCB functions and sufficient-generation logic retain their earlier limitations. This build does not claim that implementing local GCB supervision completes linked breaker operation or the full CAN exchange.
- 50BF retains the simulator's existing CT inputs and balanced phase-angle assumptions. It is not a short-circuit transient or arc simulation.

## Reference basis and remaining work

Values and equations come from the supplied AL_GEN1_28MAY25 and AL_GEN2_28MAY25 files. Woodward B37580 sections 4.4.2.1.2, 4.4.3.3 and 4.5.4.1–4.5.4.3 describe the relay, GCB, 50BF and synchronization behavior. The retrieved publication 37998 is later than the site's 2.15 firmware. The separate B37581 P2 manual remains a reference, and P2 profile application is covered by regression checks; no matching physical controller has been compared.

Remaining easYgen work includes complete engine relay/ECU wiring; Gas/Off, critical and idle sequences; counters/maintenance and persistent Last startup; remaining manager sources, edge/scan behavior and flexible-limit fallback; CAN/J1939 and external-module ownership, communication loss and stale data; nonlinear senders; remaining regulator/PID-bank, derating and load-dependent functions; mains and linked breaker protection/control; and complete panel diagnostics, access behavior and controller settings persistence.

See **Verification.md** for the executed cases. The coverage inventory records source parameters referenced by code and is not a percentage of complete device functionality.
