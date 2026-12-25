# Synchronization — build 0.3

## Behavior

GEN1 and GEN2 maintain separate phase positions while their breakers are open. Each phase advances from that generator's measured frequency. An open unit compares its terminal phase, frequency and voltage with the generator bus; its own speed and voltage regulator outputs move it toward that reference. Matching Hz alone does not permit closing an out-of-phase breaker.

One generator at a time can receive a dead-bus close command. Its actual phase establishes the bus reference when its GCB contacts close. The other generator then synchronizes to the energized bus. The existing site sequence requires both GCBs before GT can close; complete sufficient-generation/bypass logic is still outstanding.

During utility paralleling, the connected generators adjust the common bus toward utility through their individual regulators. Utility retains its configured frequency, normally exactly 60 Hz. Once connected, terminal frequency and phase follow the infinite bus, speed bias changes kW, and voltage bias changes kvar. Connected terminal phases are common; internal rotor load-angle oscillations are outside this model.

An outage during cooldown preserves engine starts, runtime, temperatures, rotor phase and regulator memory. Generator reconnection uses the same source qualification and synchronization as other closes. Pickup time therefore depends on phase, slip, voltage, regulator response and breaker travel, rather than a fixed five-second timer.

## As-left configuration

These values are read from the compiled AL GEN1, GEN2 and LS6 settings dated 28 May 2025. They are not screen-only thresholds.

| Setting | GCB 1 and 2 | LS6 GT / CBB | LS6 Main / CBA |
|---|---:|---:|---:|
| Voltage difference | ±1% | ±5% | ±3% |
| Frequency difference | −0.03 to +0.08 Hz | −0.18 to +0.18 Hz | −0.05 to +0.05 Hz |
| Phase window | ±3° | ±7° | ±3° |
| Closing lead | 40 ms | 80 ms | 80 ms |
| In-window dwell | 0 ms | 50 ms | 0 ms |
| Dead-bus close | Enabled | Enabled | Disabled |

- Parameters 5700–5707 supply GCB/CBB limits; 5710–5717 supply CBA limits. Voltage differences use nominal line-to-line voltage. LS6 nominal voltage is System B parameter 1768.
- Source voltage/frequency ranges use 5800–5803. Dead-bus voltage uses 5820, 10% of nominal at this site.
- Generator stable time 3415 is 2 seconds. LS6 response 3470 is 90 ms. The simulator applies these as continuous source qualification for each new close request; exact firmware re-arming and scan semantics require comparison with traces.
- Synchronizing mode uses 5728 and the generator LogicManager RUN path 12908 / 12906. Unknown inputs are not forced true. The normal GCB pickup path resolves; some late-joining/loaded-bus paths still depend on unimplemented flexible limits.
- Phase matching captures below 5506 = 0.1 Hz. Parameter 5505 = 3 multiplies frequency proportional action during phase matching. Integral and derivative coefficients retain their base values.
- Parameters 3063 / 3073 supply synchronizing timeout. Timeout is reported in events and HMI alarms; the complete firmware alarm-class and acknowledgement behavior is not implemented.
- Utility return qualification now also checks the configured reconnection ranges 5818/5819 and 5821/5822. An out-of-range source restarts the existing 300-second qualification period.
- Actual CBA/CBB synchronizer activity drives the LS6 load-shed synchronization expression and its 60-second off-delay. Generator-only synchronization does not substitute for LS6 bus synchronization.

## Phase and close calculation

The phase clock advances every 1 ms in a frame rotating at 60 Hz. For an open unit, `dφ = 360 × (generator Hz − 60) × dt`; the displayed angle is source minus reference, wrapped to −180…180°. Positive slip advances clockwise on the synchroscope. Governor/AVR and power-flow calculations run every 20 ms. UI refresh and simulation speed do not change these steps.

Below capture frequency, a phase-error loop requests a small slip toward the reference. Its default two-second approach parameter is adjustable under Conditions. It is a physical-response calibration, not a Woodward setting or a synchronization delay. The unit's governor and inertia produce the resulting frequency and phase motion.

A close command requires source qualification, voltage/slip/phase windows and dwell. Predicted contact angle includes measured slip multiplied by the configured closing lead. Both present and predicted angles must be in range. Actual physical travel is independently configurable per breaker and defaults to the corresponding lead setting.

At contact closure, the simulator records command/contact time, actual phase angle, slip and voltage difference. The event CSV includes the live contact measurements. GCBs and the two bus breakers all use this path. A pending close is cancelled if its permissive or active request is lost; a utility failure also cancels pending transfer closes.

This cancellation assumes an interruptible close coil throughout travel. A real mechanism may pass a point where contact closure can no longer be prevented. The model does not simulate that mechanism, out-of-phase fault torque or damage. It also has no phase-sequence reversal, transformer vector-group compensation, per-phase phasors or protective relay waveform model.

## Controls and display

The Synchronizing screen shows all four breaker comparisons and each generator's own speed/voltage bias. Conditions provides manual bias controls, initial phase positions, breaker travel and phase-response calibration. Initial phases apply on reset; other response controls apply to subsequent calculation/commands. A manual bias intentionally overrides automatic correction and can prevent synchronization.

Evidence has been replaced with a small About window. Operating screens use equipment terminology and the supplied HMI captions. Source coverage and remaining assumptions are kept in About and these notes.

## Verification and remaining validation

Ten synchronization tests cover dead-bus arbitration; phase, slip and voltage blocking; independent biases; source limits and predicted closing angle; dwell; cooldown outage without engine restart; utility loss during a pending main close; initial-phase-dependent pickup; and repeatability across different caller batch sizes. They supplement the 46 existing sequence, manager, load-shed and electrical tests.

The controlled cooldown-outage test recovered at GT contacts after 5.740 seconds with its specified phase disturbance and static environment. This is one calculated scenario, not a fixed recovery setting or a measured site timing.

Reference: local Woodward B37580/publication 37998 manual, current firmware 2.16, synchronizing and phase-control sections. Site firmware is 2.15. Controller recordings remain necessary to calibrate PID scaling, phase approach, stable-time re-arming, physical closing times and transfer behavior. Complete start, sufficient-generation, alarm and protection paths remain incomplete.
