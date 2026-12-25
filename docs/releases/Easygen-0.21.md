# easYgen remote ACK, GGB fail, diagnostics and Last startup — build 0.21

Audit of remaining closeout candidates against compiled GEN1/GEN2 Walmart AL and site settings selected this slice for training-visible behavior.

## Choice and why

| Candidate | Site / density | Decision |
|---|---|---|
| Nonlinear AI curves | GEN1 AI2 **Linear** 4–20 mA; no non-Linear types | Skipped |
| Remaining J1939 09.xx | Only 09.08/09.09 used in AM (done in 0.20) | Skipped |
| PID banks / derating | PID1–3 and derating Function **Off** | Panel shows Off; no control path |
| LDSS | 12930 Forced **False** (disabled) despite diagnostic flag | Skipped |
| **04.14 Remote acknowledge** | Ext. ACK `P:12490` = 04.14; free alarm “Remote Alarm Clear” | Instructor bit |
| **08.34 GGB fail to close** | Stop req. in AUTO = (02.11 ∧ 08.34) ∨ 12.02 | Instructor bit |
| **08.35** | Zero equation refs | Left false |
| **01.08 / 01.09 / 01.10** | Warning / shutdown / centralized alarm | Bound from latched classes |
| **Panel diagnostic pages** | Interfaces, Miscellaneous, Derating, PID, etc. showed “No measurement available” | Live honest rows |
| **1795 Startup in mode Last** | Site default STOP; Last path incomplete | Persist `LastOperatingMode` across Reset |

## Implemented behavior

| Path | Runtime |
|---|---|
| 04.14 → P:12490 | `RemoteAcknowledge` Conditions input |
| 08.34 | `GgbFailToClose`; with healthy mains (02.11) asserts Stop req. in AUTO |
| 01.08 / 01.09 / 01.10 | Latched Class A/B; C–F; B–F (not Control/A) |
| 1795 = Last | Restores `Controls.LastOperatingMode` after power-up / Reset |
| ApplyPanelMode | Updates `LastOperatingMode` (STOP/AUTO/MAN/TEST) |
| Diagnostic pages | Interfaces, Miscellaneous, Derating, Setpoints PID 1-3, Emergency run segments, Diagnostic devices, Genset parameter alignment |

## Instructor

Setup → Conditions → Generator terminals: **Remote acknowledge (04.14)** and **GGB fail to close (08.34)**.

## Remaining limits

- Nonlinear sender curves if a profile selects non-Linear Type.
- Full LDSS / derating / PID banks when enabled.
- Remaining J1939 SPNs and CAN transport.
- 08.35 GGB fail-to-open; LS6-owned MCB/GGB transfer.
- QV/FRT/VDE; deeper multi-unit diagnostic pages; password/access persistence.

See [verification](Verification.md) and [remaining easYgen work](../Easygen-parity-closeout.md).
