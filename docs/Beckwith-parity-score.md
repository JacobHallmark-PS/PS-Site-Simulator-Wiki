# Beckwith M-7651A parity progress

Current build: **0.71_exp**  
Current total: **79.75%**

The score is calculated from `data/beckwith-parity.json` using the same rubric and evidence levels as the Woodward ledger. It is not estimated from test count.

| Score | Required evidence |
|---:|---|
| 0 | Absent |
| 0.25 | UI or placeholder only |
| 0.50 | Modeled from documentation |
| 0.75 | Driven by imported settings and covered by behavioral scenarios |
| 1.00 | Compared with the applicable physical controller or an authoritative OEM trace |

Weights total 100. `scripts/emulator/build/report-parity.ps1` validates both ledgers, prints their totals and category scores, and the normal build checks that each ledger version matches the application version.

| Area | Earned | Available |
|---|---:|---:|
| Settings and import | 12.75% | 15.00% |
| Protective elements | 26.50% | 30.00% |
| Programmable logic | 15.00% | 20.00% |
| Inputs, outputs and profiles | 11.25% | 15.00% |
| Panel and display | 9.00% | 12.00% |
| Validation | 5.25% | 8.00% |
| **Total** | **79.75%** | **100.00%** |

## The commissioning measurements

The Walmart 5809 generator relay test report is an OMICRON CMC356 record of the physical M-7651A tested on 12 May 2026, on **P1**. It carries measured pickups and operate times for 25, 27, 32, 47, 50, 51, 59, 67 and 81, and its expected-value column is an independent record of what the relay was actually set to. Every one of the twenty-six imported P1 setpoints checked against it agrees.

Four items reach 1.00 on that basis:

- **Setpoint import.** Twenty-six values across nine elements match the test plan exactly.
- **Overcurrent 50/51.** The modeled IEEE Extremely Inverse curve reproduces the measured operate times on all three phases at 2×, 3× and 4× pickup, inside the relay's 2-cycle or 5% accuracy.
- **Directional power 32.** The per-unit base reproduces the currents the relay was tested at — 0.05 PU at 250 mA, 0.40 PU at 2.000 A — and both stage delays match the measured 1.919 s and 337.6 ms.
- **Frequency 81.** All four stage pickups and three operate times match.

## What would raise the remaining items

**Directional overcurrent 67 and sync check 25 (0.75).** The 67P element and every 25 voltage window are confirmed, but 67N and 67Q were never commissioned separately, the 67 inverse-time sub-element and true zero/negative-sequence polarizing quantities are not modeled, and the sync test included no frequency-difference case.

**Negative-sequence overvoltage 47 (0.75).** The pickup and delay match, but the test ramped the three phase-neutral voltages rather than applying an unbalanced quantity, so the measurement model itself is unconfirmed.

**Phase-to-phase 27PP and 59PP (bundled at 0.75).** The commissioning test used the phase-neutral stages only.

**IPS gate semantics (0.50).** The Delay gate's stored unit is inferred as a quarter-cycle processing interval from coordination and from the round values the scale produces. The instruction book does not document the block, and the commissioning test did not exercise the IPS logic at all. An IPScom IPSlogic reference or a timing record would settle it.

**Virtual and remote inputs (0.25).** Modeled de-asserted. Real behavior needs the protocol stack the simulator does not have.

**Live device or IPScom capture comparison (0).** No hardware-in-the-loop session. The commissioning report also carries no relay serial, firmware revision, active-profile record, PT ratio, or output/input assignments, so those remain unverified.

The software-only ceiling, with every remaining sub-0.75 item raised to 0.75, is about 81.25%. The rest requires the physical relay.

At the end of each future version, update the ledger evidence and score only for capabilities changed in that release, run the report script, and record the resulting total in the release document and README.
