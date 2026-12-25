# Woodward parity progress

Current build: **0.71_exp**  
Current total: **70.50%**

The score is calculated from `data/woodward-parity.json`; it is not estimated from test count. Each capability has a fixed percentage weight and one of these evidence levels:

| Score | Required evidence |
|---:|---|
| 0 | Absent |
| 0.25 | UI or placeholder only |
| 0.50 | Modeled from documentation |
| 0.75 | Driven by imported settings and covered by behavioral scenarios |
| 1.00 | Compared with the applicable physical controller or an authoritative OEM trace |

The total is the sum of `weight × score` for every capability. Weights must total 100. `scripts/emulator/build/report-parity.ps1` validates the ledger, prints the total and category scores, and the normal build checks that the ledger version matches the application version.

| Area | Earned | Available |
|---|---:|---:|
| Settings and import | 11.25% | 15.00% |
| I/O and managers | 12.75% | 20.00% |
| Operating behavior | 18.75% | 25.00% |
| Protection and alarms | 15.00% | 20.00% |
| Panel and display | 10.50% | 15.00% |
| Validation | 2.25% | 5.00% |
| **Total** | **70.50%** | **100.00%** |

Software-only ceiling with remaining 0/0.50 items filled to 0.75 is about 73.50% (pixel 0.50→0.75 and transport 0→0.75). The last ~26.5 points require physical-controller traces, including the 2-point hardware-comparison item and every 0.75→1.00 step. A passing simulator test does not satisfy 1.00.

At the end of each future version, update the ledger evidence and score only for capabilities changed in that release, run the report script, and record the resulting total in the release document and README.
