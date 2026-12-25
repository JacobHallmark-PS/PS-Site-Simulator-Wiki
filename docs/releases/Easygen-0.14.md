# easYgen counters and maintenance — build 0.14

This build connects the counter settings, runtime preset/apply controls, maintenance indications and counter measurements. It extends 0.13; it does not establish complete device parity.

## Counter measurements

The controller has separate internal operating hours, period-of-use hours, start count, positive active energy, positive reactive energy and negative reactive energy. Energy integrates the modeled generator measurements in MWh/Mvarh; negative reactive energy accumulates as a positive magnitude in its own counter. Negative active power does not subtract from the positive active-energy counter.

Setting **15154** selects the operating-hour source. The supplied P1 profiles use **ECU/J1939**. The previous HMI value taken directly from physical RPM elapsed time has been replaced by the selected source. An unavailable ECU-hours message produces an unavailable measurement rather than substituting internal hours.

Under **Setup → Conditions → Generator 1/2 → Controller terminals → ECU operating hours**, the instructor can set the ECU's initial hour reading or interrupt its hours message. The modeled ECU adds shaft-running time to that initial value, including time while its message is unavailable. This is a source model, not a J1939 network emulator. Message age, CAN routing, ECU reboot and the vendor's display conversion limits remain open.

AnalogManager receives operating hours at **11.55**, period of use at **11.58**, start count at **11.66**, and ECU hours at **09.13**. LogicsManager receives the 1/10/100-hour toggles at **11.08–11.10**, using the selected hours source. Missing selected hours leave these toggles unavailable.

## Maintenance and access

| Setting | Implemented behavior |
|---|---|
| 2550 / 2551 | Running-hour and elapsed-day intervals. Zero disables that interval. Changing the interval starts it again at the new value. |
| 2562 / 2563 | Reset the hour/day maintenance period independently and return the action to No. |
| 2567 | Required front-panel level for the maintenance-reset controls. |
| 2573 / 2581 | Required levels for operating-hour and period-of-use apply controls. Those apply controls are hidden below the required level. |
| 2509 / 2574 | Store an internal-hour preset, then separately apply it. Applying internal hours does not rewrite ECU hours or change source selection. |
| 2515 / 2579 | Store and separately apply period-of-use hours. |
| 2521 / 2510 | Positive active-energy preset/apply. |
| 2523 / 2511 | Positive reactive-energy preset/apply. |
| 2527 / 2513 | Negative reactive-energy preset/apply. |
| 2541 / 2542 | Start-count preset/apply. Fractional counts are rejected. |

Runtime preset/action fields absent from the settings export are added to the panel menus from the manual's counter tables. They are separate from imported settings. Merely editing a preset leaves the counter unchanged. Back cancels an uncommitted edit; a confirmed Yes applies once and returns to No. Access is checked again when committing.

**Next Page → Counters and service** displays the counter totals and both maintenance intervals. Its reset softkey opens the service reset controls. The same controller model is used by the RP panel. The configuration path is **Parameter → Configuration → Configure counters → Generator reset values / Service reset values**.

Overdue hours and days issue separate **05.10 / 05.09** indications and appear in the alarm list and protection table. ACK does not reset an overdue interval. The appropriate maintenance reset clears that service indication and begins a fresh interval; later expiry can issue it again. No other counter or physical fault is reset.

## Persistence

Counter totals and elapsed service intervals survive the simulator's Restart exercise action and are saved in scenario files. A saved scenario can restore them. Older scenario files without counter records preserve existing totals. Counter records are validated before applying a scenario. Each generator has its own state.

Closing and reopening the application without saving/loading a scenario does not yet reproduce nonvolatile controller memory. General parameter changes and runtime preset fields are also not complete nonvolatile settings emulation. These remain parity gaps.

## Explicit interpretation and limits

Reference: Woodward **B37580**, publication 37998, sections 4.10.1–4.10.2 (pages 742–747), command-variable group 11, analog data-source group 11 and maintenance messages on page 1347; supplied P1/P2 parameter metadata. The official [P1 manual](https://www.woodward.com/products/wp-content/uploads/sites/3/2024/08/37668_NEW.pdf) supplies the earlier counter definitions. The newer manual is not the exact 2.15 site firmware.

The available tables do not fully specify the internal counter trigger, overflow, fixed service-alarm class or calendar/power-off semantics. This implementation therefore keeps the following choices explicit:

- Internal hours, period of use and the running-hour service interval count while the configured firing-speed equation 12951 is known true. Unavailable feedback adds no time.
- Starts count known transitions into firing, once per successful run; unavailable feedback does not rearm that count. Failed crank attempts are not counted. The start counter saturates at 65,535. These choices require exact-revision confirmation before teaching counter-edge or rollover behavior as authoritative.
- The modeled ECU uses its own physical shaft speed compared with the configured firing threshold. Its starting hours and input loss are instructor inputs, not recovered ECU parameters.
- Maintenance days use elapsed simulation time, including stopped-engine time. Paused simulation time and time with the application closed do not advance the interval. RTC date jumps, power-off time, and daily-boundary behavior are not emulated.
- Service indications use a non-shutdown Class A indication, with no horn and automatic clearing on service reset or disable. The exact firmware's fixed-class and acknowledgement presentation remains to be verified.
- Counter-page navigation and action semantics are implemented; pixel placement of the service-reset subview has not been compared with the site's firmware.

Remaining work includes idle/critical engine functions, additional command variables, complete manager source and fallback handling, communications, external I/O, PID/derating/load-dependent operation, mains/linked-breaker functions, settings persistence and exact-revision/hardware comparison. See **Easygen-parity-closeout.md**.
