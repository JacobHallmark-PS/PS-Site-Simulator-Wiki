# easYgen mains qualification and emergency run — build 0.16

Each easYgen now qualifies its own mains sensing from the loaded operating limits. Its emergency run no longer depends solely on the site's utility-available flag. This closes part of the mode/measurement path; it is not complete mains protection or full device parity.

## Implemented paths

| Settings / source | Runtime behavior |
|---|---|
| 1768, 1750 | Mains voltage and frequency references for percentage comparisons. The machine/site model remains the existing 480 V, 60 Hz system. |
| 1771, 1853 | Phase-phase, phase-neutral or All voltage selection. Three-phase four-wire supports both voltage sets; three-phase three-wire monitors line voltages. Other measurement wiring remains unavailable. |
| 5810–5817 | Independent upper/lower voltage and frequency comparators with configured pickup and hysteresis. All selected voltage phases must qualify. |
| 2800 | Continuous mains-failure delay, starting only in AUTO with emergency run enabled and supported application/known control requests. |
| 2802, 12200, 12190 | Emergency enable, emergency inhibit and AUTO stop priority. Inhibiting an owned run withdraws its request and uses the existing GCB unload/open/cooldown path. |
| 2801 | Uninterrupted mains settling. A new out-of-range or unavailable measurement restarts qualification. Emergency status remains until settling completes and the applicable main auxiliary reply is closed. |
| 4101 | When critical mode starts during an existing emergency, and 4100 is No, interrupts GCB loading for this interval. The engine continues. On expiry, closure uses the existing synchronization and travel checks. Zero skips the interruption; 4100 Yes preserves busbar supply. |
| 02.09, 02.10, 02.11 digital | Local easYgen voltage, frequency and combined operating-range states. These are local measurements, separate from LS6. |
| 04.09, 04.11 digital | Emergency and mains-settling state. |
| Analog 02.01–02.09, 02.51–02.59 | Neutral/line voltage averages and individual phases, in percent and volts; aggregate frequency in percent and Hz. Analog and digital signal namespaces remain separate. |

Actual analog bindings are 02.01–02.09 and 02.51–02.59. Separate per-phase frequency variables 02.10–02.12 and 02.60–02.62 are still unavailable. Unknown measurements propagate through the bound analog and digital inputs. Comparator memory survives unavailable readings, but elapsed qualification time does not. During an already active emergency, an unknown measurement holds the engine/GCB operating state and prevents a new close release; it does not invent an unload command.

Local emergency behavior is connected for the modeled GCB/MCB, GCB/GGB/MCB and linked-MCB application strings A04, A06, A08, A09, A11 and A12. A07 segment selection and A13 GC ownership remain unimplemented and are not replaced with an assumed local mains request.

The general operating range is distinct from the tighter reconnection range. The model calculates the local reconnection indication from 5818/5819/5821/5822, but complete per-controller decoupling/reconnection ownership is unfinished. These are not newly editable parameters in this build.

## Instructor and panel controls

Setup → Conditions → Generator 1/2 → easYgen mains sensing provides independent primary voltage values for L1–L2, L2–L3, L3–L1 and each phase-neutral channel, aggregate frequency, and unavailable-measurement inputs. These controls affect that easYgen's local sensing. They do not change physical utility power or LS6 sensing. An actual system voltage/frequency disturbance still uses the site controls.

The original mains configuration menus now allow editing the supported scalar values at the required code level: General mains settings, Operating ranges and General emergency run. Physical Enter commits; access and range checks apply. The Mains measurement page shows individual phases, frequency and settling status. Profiles remain session-local; imported files are unchanged. The supplied P2 profile is checked with its own voltage limit, selection and failure delay.

Emergency run Off or Inhibit emergency run blocks the controller's own emergency request. A separate external AUTO request or site transfer request can still run the generator. AUTO stop retains its ordinary priority; critical mode retains its documented priority over ordinary AUTO requests.

## Reference and remaining limits

Primary reference: Woodward B37580 P1 technical manual, locally recovered edition, emergency operation pp. 459–461, general mains monitoring/ranges pp. 528–532, digital command variables pp. 1232 and 1237 and AnalogManager mains variables pp. 1300–1301. The [official P1 manual](https://www.woodward.com/products/wp-content/uploads/sites/3/2024/08/37668_NEW.pdf) is the reference family; the recovered edition is newer than the site's 2.15 firmware. Exact firmware comparison remains necessary.

- Full local/linked MCB and GGB command paths, transfer-mode restoration, mains-decoupling coordination and LS6/GC ownership are not complete. This build does not give an easYgen direct ownership of the site's LS6-operated main/tie breakers.
- MCB-failure emergency initiation (3408/2620), immediate emergency MCB opening (2839), phase-rotation recovery, segment selection and GC/CAN transports remain open.
- Mains over/under voltage/frequency alarm stages, df/dt, phase shift, Q(V), FRT and the complete disable/decoupling chain are separate functions and are not implemented by these operating-range comparators.
- Mains test inputs are primary engineering values, not a CT/PT wiring or measurement-ADC simulation. Frequency-channel selection, phase-angle errors, voltage-transformer faults and additional wiring types remain unfinished. Test voltages and frequency can be set independently for a sensing exercise.
- Unknown-input hold, comparator boundary equality and exact scan timing require comparison with the installed revision. Current scans follow the existing 20 ms controller update.
- The site's transfer sequencer still has earlier documented assumptions, including independent site requests and shared return timing. Its behavior is not evidence that every emergency/transition setting is complete.

See [verification](Verification.md) and [remaining easYgen work](../Easygen-parity-closeout.md). Counts are checks of implemented behavior, not percentages of device parity.
