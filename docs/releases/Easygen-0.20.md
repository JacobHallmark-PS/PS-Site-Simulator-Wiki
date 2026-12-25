# easYgen manager measurements and flex-limit fallback — build 0.20

QV/FRT/VDE remain Off in the supplied Walmart files. This build closes the densest remaining measurement/manager gaps that compiled GEN1/GEN2 equations and flexible limits actually consume.

## Choice and why

| Candidate | Site state | Decision |
|---|---|---|
| J1939 AM 09.08 / 09.09 (DEF tank level/temp) | Heavy AM/customer-screen use | Instructor ECU analogs; **default unavailable** (not fake-healthy) |
| AM 10.64 / 10.65 Ext mains LS-5 P/Q | Ext mains AM 5780/5794 | Plant `UtilityKw` / `UtilityKvar` × 1000 |
| AM 10.56 calc ground [A], 10.66 system Q | Customer screens / plant totals | Calculated residual A; Σ generator kvar × 1000 |
| Flexible-limit FallbackMs (limits 25–32) | 16 GEN1+GEN2 limits; load-shed 15.25 | Implemented per manual (assert → fallback disable → rearm in-range) |
| Remote bits 04.45+ | Not referenced | Skipped |
| Nonlinear AI sender curves | Site AI2 Linear 4–20 mA | Skipped |
| Derating / load-dependent start-stop | Settings Off | Skipped |
| Full J1939 bank / 04.14 / 08.34 | Incomplete ownership | Remain unknown / false |

LM discrete group 09 (DI alarms) stays separate from AM J1939 analogs on `AnalogInputs`.

## Implemented behavior

| Source / path | Runtime |
|---|---|
| 09.08 / 09.09 | `EcuDefTank*` Conditions; null while unavailable |
| 10.64 / 10.65 | Utility active/reactive watts and vars when utility available |
| 10.66 | Σ generator kvar × 1000 |
| 10.56 | Phasor residual ground current (A) |
| Flex-limit fallback | After DelayMs assert, continuous assertion for FallbackMs forces false until hysteretic return in-range |
| Forced-False AM Timer | Starts at post-boot elapsed (site reboot underrun 15.31 would otherwise Class-F latch on every exercise start) |

## Instructor

Setup → Conditions → Generator 1/2 → Controller terminals → **J1939 aftertreatment (AM 09.xx)** publishes or withholds DEF tank level/temperature.

## Remaining limits

- Remaining J1939 SPNs and CAN transport timing/staleness.
- 04.14 remote ack, 08.34/08.35 GGB fail, 10.90 PV group power, PID setpoints 05.75–05.77.
- QV/FRT/VDE when enabled for training; LS6-owned MCB/GGB transfer.
- Nonlinear sender curves if a profile selects non-linear AI.
- Exact firmware confirmation of fallback edge cases (Delay == Fallback).
- Power-cycle reboot-alarm training (Forced-False timer reset / Class F ACK after restart).

See [verification](Verification.md) and [remaining easYgen work](../Easygen-parity-closeout.md).
