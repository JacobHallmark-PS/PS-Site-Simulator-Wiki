# easYgen implementation — build 0.9

This build connects operating-mode managers and diesel start/stop timing to the simulator. It does not establish full P1/P2 firmware parity. The supplied Walmart P1 controllers select Diesel; the example P2 profile selects External. Engine type is read from the applied profile rather than inferred from the P1/P2 family.

## Running an exercise

Open **Setup → Conditions → Generator 1/2 → Controller terminals**. The generator control switch has Auto, Off and EngineRun positions. Terminal overrides still take precedence over the wired switch. External DI 2/3/4 and remote start/voltage-setpoint-2 controls feed their labeled manager inputs. These external module inputs are conditioned states; IKD timing, transport and communication failure are not simulated.

The site's normal switch position forces AUTO. The front-panel mode keys display “AUTO forced by LogicsManager” when pressed. GCS OFF forces STOP. EngineRun removes the site's AUTO forcing and asserts its run-without-load input; when already in AUTO, the engine starts unloaded. During an outage, the no-load request does not prevent accepting emergency load. The original mode, DI and manager settings continue to govern these interactions.

For External start/stop profiles, expand **External engine controller**. By default the simulated external controller follows the easYgen start request. Uncheck that option to control the external engine response independently. This is an explicit plant assumption, not the unavailable external controller's firmware or settings.

The easYgen home status and event log show preglow, attempts, start pauses, ramping and engine stopping. A failed-start input no longer immediately creates a false front-panel alarm: the controller must exhaust its configured attempt sequence first. The instructor's start-fault switch remains unchanged when the alarm is reset.

## Implemented paths

| Path | Behavior and settings |
|---|---|
| Mode forcing | 12530 STOP > 12510 AUTO > 12520 MAN > 12271 TEST. Forced modes block physical mode selection; an unavailable higher-priority input does not become false. Startup 1795 is read for STOP/AUTO/MAN/TEST. |
| AUTO requests | 12120 loaded request (80 ms on-delay in the P1 site files), 12540 unloaded request, 12190 stop priority. Site/LS6 demand remains the existing simulated site sequence, not a complete CAN start-request implementation. |
| GCB release | 12887 Enable GCB, engine-monitoring delay 3315 or 12210 Undelay close GCB, no-load conditions and TEST configuration are checked before synchronization/closure. Existing phase, slip, voltage and travel-time gates remain active. |
| TEST | The supplied “Breaker access” selection (4672) starts the engine and allows manual GCB operation through synchronization. No-load TEST cannot close the GCB. Timed and automatically loaded TEST variants remain unfinished. |
| Diesel pre-start | 3300 auxiliary prerun; 3347 Off/Always/Analog preglow; 3308 preglow time; 3346 analog criterion and 3309 threshold; 12885 bypass. An unavailable analog criterion does not authorize cranking. |
| Crank and retry | 3306 crank time, 3307 pause and 3302 attempt limit are independent per generator. 12951 firing detection releases the starter. 4871 inhibit prevents cranking; 4844 timeout raises start failure. |
| Start failure | 3303 monitoring, 3304 class and 3305 self acknowledgement. Completed failure is a resettable event; a remaining mechanical fault can exhaust the next cycle and relatch. Other active shutdown conditions continue to block starting. |
| Stopping | Removing a loaded AUTO request unloads, opens the GCB and applies 3316 cooldown. 3322 controls cooldown without prior breaker operation. STOP uses 3319 and 3316; a second permitted STOP ends its cooldown. 12989 speed detection and 3326 block an immediate restart after stopping. |
| Engine signals | 03.01 auxiliary services, 03.02 starter, 03.04 preglow, 03.27 stop solenoid, 03.28 fuel/start and 03.38 crank inhibit feed the managers. 05.08 carries the start-failure latch. These are logical output functions; complete terminal-to-engine wiring is still unfinished. |
| External mode | No Woodward diesel crank/retry sequence is executed. 03.28 is the run request. A configurable external engine response drives the physical model. Its own retry, failure, protection and wiring behavior is not claimed. |
| Settings edits | Supported engine timer, attempt-count, preglow, cooldown and start-failure scalar settings join the existing live I/O edit path. Validation precedes changes. Edits are session-only and are not exported into the original .wset or scenario JSON. Instructor inputs do persist in scenarios. |

The diesel physical model uses its configured mechanical crank/ramp response once fuel/start is enabled. It does not derive starter torque or compression dynamics from Woodward settings. ECU/MPU speed inputs remain synthetic healthy measurements; ECU messages and sensor failure behavior are not reproduced. Warm outage pickup retains the already running engine's state and still requires synchronization.

## Remaining work

- Gas and Off start/stop modes; exact External mode supervision; startup “Last” persistence; fail-to-stop, critical-start-count and remaining engine monitors; full MPU/ECU measurement qualification and failure modes.
- Timed and automatically loaded TEST modes, complete mode transitions, auxiliary/preglow edge cases, hardware scan ordering and exact cooldown rules for every application.
- Complete engine relay wiring, GCB pulse/hold and reply failures, local/linked breaker combinations and neutral contactors. The linked GGB failure-to-close monitor is not implemented; its input currently represents no active alarm.
- Remaining manager inputs, state/edge semantics and flexible-limit 25–32 fallback; real CAN/J1939, external modules, stale-data detection and ownership.
- Remaining regulator modes, PID banks, load-dependent starting/stopping, limiting/derating, mains/special protections and protection-class interactions.
- Nonlinear senders, output-module/PWM behavior, complete front-panel diagnostics/editors, access behavior and controller-settings persistence.
- Revision-matched P1/P2 timing and I/O comparisons with physical controllers. No hardware comparison has been performed.

The earlier I/O implementation and its AVR calibration limitations remain documented in **Easygen-0.8.md**. The coverage CSV identifies settings referenced by code; it is not a functional-completion percentage.

## Reference basis

The imported AL_GEN1_28MAY25 and AL_GEN2_28MAY25 files and retained P2 panel profile supply the values and manager equations. Woodward B37580 sections 4.4.1 and 4.4.5 describe engine/mode behavior; section 9 describes command variables. The available current P1 manual was retrieved through Woodward publication 37998 and is later than the site's 2.15 firmware. The supplied B37581 P2 manual remains the P2 reference. Original documents and controller files are unchanged.
