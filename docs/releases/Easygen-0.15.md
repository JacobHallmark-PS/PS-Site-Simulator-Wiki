# easYgen idle and critical operation — build 0.15

This build connects idle and critical requests to the generator sequencer, regulator, GCB permission, protection actions and front-panel settings. It does not establish full controller parity.

## Settings and behavior

| Settings | Implemented behavior |
|---|---|
| 12570, 3328 | Automatic idle request and its startup interval. The interval starts at the first known engine-firing indication; a held request does not restart it repeatedly. |
| 12550 | Continuous idle request, inhibited by closed GCB feedback. An unknown request holds the previous idle output and prevents close release. |
| 3329 | Permits idle during emergency/critical operation when Yes; otherwise the engine returns toward rated speed. |
| 3315 | Fresh monitoring delay after leaving idle. Generator undervoltage, underfrequency, underspeed and flexible limits 33–40 resume after this delay or when measured frequency reaches rated minus 1 Hz. |
| 12220 | Critical request starts the AUTO engine independently of the ordinary AUTO start request. |
| 4100 | Critical GCB close permission for applications A03–A12. Yes uses the existing synchronization and breaker guards; No opens/inhibits the GCB except during the modeled emergency operation. |
| 4105 | Determines whether critical request changes alarm action in MAN. It does not automatically start the MAN engine. |
| 4109 | Critical postrun interval. STOP does not cancel this interval. Shutdown protection returns immediately on entering postrun. |
| 2800, 2802 | Delay and enable for the partial emergency model used by these mode interactions. See limitations below. |

Critical operation retains configured alarm classes, targets and latches. Its effective action changes C/D/E/F to B; A, B and Control remain as configured. On release, latched shutdown alarms regain their shutdown action. Neither mode cancels a mechanical breaker trip. Independent generator controllers retain separate requests, timers and bias outputs.

During idle, frequency/power control returns its speed output to the modeled initial position. Engine speed follows the separately configurable engine/ECU idle target and existing mechanical response. The GCB cannot close while idle is requested. An engine may be configured to ignore the idle command; this does not remove the controller's close inhibit. Overfrequency and other protections outside the documented idle mask remain active.

Manager indications are connected: 04.15 idle, 04.27 critical, 04.60 critical postrun, 04.09 emergency and 04.10 cooldown including critical postrun.

## Using the controls

The supplied P1 and P2 files disable both idle request equations and the critical request equation. Loading those files does not activate these modes. Configure the appropriate manager requests in a compatible settings file and import it; the simulator does not yet provide full native manager editing.

On the easYgen, use Parameter → Configuration → Configure application → Configure engine → Configure idle mode for the idle interval and emergency permission. Critical mode is under Configure operation modes. Access levels, Enter, Back/cancel and range validation apply. Settings inspection remains read-only. Panel changes remain session-local.

Setup → Conditions → Generator 1/2 → Controller terminals → Engine idle response supplies the engine's idle RPM and whether it responds to an idle command. These are physical engine assumptions, separate from easYgen settings. They are retained in saved scenarios. The default idle speed is 900 RPM and should be adjusted for the engine being trained on.

## Source and limits

Reference: Woodward B37580 easYgen-3400XT/3500XT P1 technical manual, idle operation pp. 239–241 and critical mode pp. 427–434 in the locally recovered edition. The related [official P1 manual](https://www.woodward.com/products/wp-content/uploads/sites/3/2024/08/37668_NEW.pdf) and supplied P1/P2 parameter definitions support the implementation. The reference edition is newer than the site's 2.15 firmware. The parameter table identifies postrun as 4109; inconsistent surrounding prose referring to 4102 is not used as a parameter mapping.

These parts remain partial or unverified:

- Critical linked MCB/GGB control, prior breaker-state restoration and complete transfer/unload transitions across application modes. This build controls the generator side; it does not implement the complete critical LS6/GT transfer sequence.
- Emergency qualification currently uses site utility availability, parameter 2800/2802 and LS6 main-closed feedback. Complete per-controller mains monitoring, separate sensing failures and linked application ownership remain unfinished.
- Exact idle-start edge, unavailable-input behavior, scan timing and mode interruption for each firmware. The current unknown-input hold and postrun timer suspension are explicit simulator assumptions.
- Idle recovery uses the existing 60 Hz site rating: 59 Hz ends monitoring grace. Arbitrary 50 Hz site conversion is not implemented.
- The initial speed output is currently zero bias. ECU-specific idle commands, arbitrary initial-output calibration and real relay/CAN wiring remain incomplete. Voltage response uses the existing AVR model and needs machine calibration.
- Off start/stop logic still leaves physical engine control with the external engine model. Critical demand does not override this ownership. Independent gas ignition, engine failure and mechanical trip behavior still apply.
- Imported P2 scalar settings are applied and checked, but complete P2-specific critical/application transitions and exact revision equivalence remain unverified.

The verification record covers executable model and Windows panel tests. A passing count is not a parity percentage. See [remaining device work](../Easygen-parity-closeout.md).
