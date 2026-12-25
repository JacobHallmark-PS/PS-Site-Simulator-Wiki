# easYgen implementation — build 0.13

This build adds the Gas start/stop sequence and separates gas-engine combustion from starter motion, shaft rotation and excitation. It extends build 0.12. It does not establish complete easYgen or engine-system parity.

## Settings and command sequence

| Setting / signal | Behavior |
|---|---|
| 3321 Gas | Selects a separate sequence. Diesel preglow is skipped. The existing mode requests, start permissives, auxiliary prerun and protection actions remain in force. |
| 3300 | Auxiliary services precede starter engagement. |
| 3310 | Ignition delay begins when the starter engages. The panel status is Turning. |
| 3312 | The configured RPM measurement must reach the minimum before ignition is enabled. Physical shaft rotation cannot substitute for an unavailable or low controller RPM input. |
| 3311 | Gas-valve delay begins at ignition. RPM is checked again before opening the valve. The panel status is Ignition during this interval. |
| 3306 | The gas-open cranking interval begins after both preceding delays. It does not expire during the purge/ignition periods. |
| 12951 / 3313 | Firing-speed detection disengages the starter. Gas and ignition remain commanded during ramp/run. |
| 12999 / 3315 | The imported monitoring equation and delay still release the speed-dependent protection functions. |
| 3302, 3307, 3303–3305 | Failed attempts pause, count, and issue the native start-failure alarm at the configured limit, with its configured class and acknowledgement behavior. Reset preserves the physical failure. |
| 12989, 3326 | Engine-stopped feedback and engine blocking time govern restart. An outstanding ignition post-burn also prevents a new purge/start. |
| 3301 / 3316 | Existing auxiliary postrun and cooldown behavior remains in force. |
| 03.02 | Starter command; distinct from whether the starter actually turns the engine. |
| 03.04 | Ignition command in Gas mode; preglow command in Diesel mode. |
| 03.28 | Gas-valve command in Gas mode; distinct from actual valve position and combustion. |

The commands bind into LogicsManager and the existing relay evaluator. This does not rewire the supplied site's diesel relay assignments into a gas-engine circuit.

Stopping closes the gas command first. Ignition remains active until the speed-detection equation reports stopped and five further seconds have elapsed. An unavailable stopped indication does not count toward that interval. DI1's configured emergency-stop indication removes ignition without repairing a stuck gas valve. Full independent hardware safety-chain behavior is not modeled.

Loss of firing while a run is requested closes gas and starts stopping. The native unintended-stop alarm follows loss of speed detection; it is not issued merely because a paralleled engine loses combustion while the bus keeps its shaft turning. Existing stop-failure monitoring also detects continued rotation after the gas command is removed.

## Physical engine inputs

**Setup → Conditions → Generator 1/2 → Controller terminals → Gas engine and starter** contains:

- Starter cranking speed, default 220 RPM, and starter failure.
- Ignition failure: the controller can command ignition while the engine has no spark.
- Gas valve stuck closed or stuck open. Contradictory positions are rejected.
- Motoring demand at rated speed, default 15 kW.

These inputs are retained in scenarios. The Conditions readout shows Turning/ Ignition/Start and the starter, ignition and gas commands separately. A setting change or alarm reset does not repair any of the physical inputs.

Starter motion approaches the configured cranking RPM through the existing mechanical response time. Combustion acceleration begins only when gas and spark are available and the shaft is turning. The existing configurable combustion delay/ramp is used. The 220 RPM default is an explicit simulator assumption, not a value recovered from the settings or site drawings.

After a Gas unit has reached operating speed, its exciter remains driven by shaft rotation. Loss of spark alone does not turn off excitation. On a connected bus, the generator can motor with negative kW and retain synchronous RPM; utility remains at exactly 60 Hz in the absence of a utility-frequency fault. Motoring demand is applied as a shaft load, scaled with speed squared. The default 15 kW and this speed dependence are configurable-model assumptions, not manufacturer engine data. Mechanical friction, compression, gas mixture, ignition advance, field decay and torsional behavior are not detailed engine models.

The reverse-power stages act on resulting measurements and their loaded settings. Tests use 90 kW motoring demand to exceed the supplied second-stage threshold on a reduced-load isolate, allowing the healthy second generator to carry the site after the first GCB opens. A separate 15 kW utility-parallel case verifies negative kW, retained field and 1800 RPM without inventing an engine-stop indication. Neither case is a measured site trace.

## Profiles and panel

The supplied P1 files remain Diesel, and the supplied P2 example remains External. No original controller file is modified.

**Parameter → Configuration → Configure application → Configure engine → Configure general engine** now accepts Gas and its ignition delay, gas delay and minimum RPM settings at the required access level. The existing stopped-engine/open-GCB configuration guard remains in force for changing engine mode. This is a simulator guard, not an asserted firmware interlock.

The supplied P2 example has its MPU off and uses an internal speed source. Changing only its engine type to Gas therefore does not provide the RPM measurement needed for ignition. The P2 regression first verifies this block, then explicitly enables the MPU in its test profile and verifies operation. Tests never silently modify the supplied P2 file to make it run.

## Reference interpretation and remaining limits

Reference: supplied P1/P2 settings and panel metadata; Woodward B37580, sections 4.4.1.1–4.4.1.2 and Figures 150/151, pages 217–232 in publication 37998; command-variable group 03; and engine unintended-stop monitoring section 4.5.2.6. The earlier official [B37580 P1 manual](https://www.woodward.com/products/wp-content/uploads/sites/3/2024/08/37668_NEW.pdf) also describes the gas delay and minimum-RPM parameters. The available current publication is newer than the site's 2.15 firmware.

The sequence treats failure to meet minimum RPM at the end of an ignition/gas delay as a failed attempt, consistent with the illustrated failed-start sequence. An unavailable RPM source also aborts that attempt without opening gas. The exact firmware treatment of missing speed data, zero ignition delay from a stationary start, very short restart pauses and interrupted post-burn requires revision-specific comparison. A new attempt waits for both the configured pause and any outstanding post-burn; this is an explicit model choice where those intervals overlap.

Local relay assignments still evaluate the imported manager equations. The physical starter/spark/valve component model follows the corresponding controller command variables directly; detailed relay coils, gas trains, ECU control, redundant valves, gas-pressure permissives, purge hardware and independent safety circuits have not been reconstructed from a gas-site drawing set. The supplied ECC drawing set describes diesel equipment.

Other unfinished areas include critical/idle engine functions, counters/service, persistent startup state, remaining logic/analog source and fallback behavior, CAN/J1939/module faults and stale data, nonlinear senders, remaining PID-bank/derating/load-dependent controls, mains and linked breaker operation, complete panel diagnostics/access, and controller settings persistence. See **Easygen-parity-closeout.md** for the work still required before calling the device complete.
