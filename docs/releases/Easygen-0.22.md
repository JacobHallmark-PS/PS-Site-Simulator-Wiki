# easYgen MCB-failure emergency initiation — build 0.22

Audit of remaining closeout candidates against site GEN1/GEN2 settings and P1 manual selected this slice for training-visible emergency behavior.

## Choice and why

| Candidate | Site / density | Decision |
|---|---|---|
| **MCB fail emergency (3408/2620 → 08.07)** | 3408 **Yes**, 2620 **On**, 2621 **Class B**, 2802 **On** | Implemented |
| Immediate emergency MCB open (2839) | Site **No** | Skipped |
| LDSS | Enable Forced **False** | Skipped |
| Frequency derating / PID banks | Function **Off** | Skipped |
| Mains PF / import-export / active-power mismatch | Remaining Off or unfinished | Deferred |
| Neutral contactor 03.39 | Not used by this application | Skipped |
| A07 emergency segments | GCB/L-GGBMCB; segments page already diagnostic-only | Deferred |
| Active power mismatch 2920/2930 | On but separate protection cluster | Next candidate |

## Implemented behavior

| Path | Runtime |
|---|---|
| 2620 On + instructor `McbFailToClose` | Latches **08.07** “MCB fail to close” (class 2621) |
| 2620 On + `McbFailToOpen` | Latches **08.08** (no emergency start) |
| 3408 Yes/On + Class A/B + 08.07 active | Immediate emergency run (no 2800 delay); holds while inject or unacked latch |
| 3408 No or Class C–F | 08.07 may latch; emergency path gated off |
| 2620 Off | No latch, no emergency from MCB fail |
| Clear inject + ACK 08.07 | Settles on healthy mains (2801) then ends emergency when MCB reply closed |

Does not claim LS6 CBA close ownership, physical closing-attempt counters (3419), or coil/anti-pump timing.

## Instructor

Setup → Conditions → Generator terminals: **MCB fail to close (08.07 → emergency if 3408)** and **MCB fail to open (08.08)**.

## Remaining limits

- Physical MCB close-attempt / open-monitor timing (3419/3421).
- Immediate emergency MCB open (2839).
- LS6-owned MCB/GGB transfer and linked breaker ownership.
- QV/FRT/VDE; LDSS; PID/derating; power-mismatch stages; deeper multi-unit segment selection.

See [verification](Verification.md) and [remaining easYgen work](../Easygen-parity-closeout.md).
