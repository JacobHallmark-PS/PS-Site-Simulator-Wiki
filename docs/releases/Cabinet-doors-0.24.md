# Cabinet doors — build 0.24

Operators can stand in front of navigable AASB and GCC cabinet doors with labeled field switches, not only device screens and Conditions instructor fields.

## Drawing authority

AASB Section 2 controls door (2A) follows AAS D04 / D04.1 door-mount devices:

| Detail | Device / switch | Binding |
|---|---|---|
| A | Beckwith M-7651A | Click → Beckwith page |
| B | RP-3000XT | Click → RP page |
| C | Weintek/Maple HMI 9.7" | Click → Site HMI |
| D | EMERGENCY STOP (latching) | IKD1-1 DI01 · plant lockout |
| E | SERVICE DISCONNECT | IKD1-1 DI07 SDS:DISCONNECTED |
| F | ATS MODE Off/On | LS6 DI01 ATS MODE ON (indicated) |
| G | SYSTEM CONTROL (SCS) Auto/Off/Engine Run/Online | DI02–04 · Auto = no contact |
| H | MODE SELECT (MSS/MCS) Baseload/Load Follow/Isolate | DI05–06 · Load Follow = neither |
| — | ERMS 52-M / 52-GT | Door indication; trip circuits not fully owned |
| — | 52-M breaker face | Status display only |

GCC1 / GCC2 doors: easYgen bezel → that generator’s panel; GCS Auto/Off/Engine Run → `GeneratorControls.Selector` (DI2/DI3); generator E-stop → `EmergencyStop` (DI1); 52-G status + Aux B feedback.

## Plant state

`CabinetDoorState` on the plant and in scenario JSON:

- `SystemControlSwitch`, `ModeSelectSwitch`, `ServiceDisconnect`, `AtsModeSwitch`, `AasbEmergencyStop`, `Erms52M` / `Erms52Gt`
- SCS/MSS contact encode/decode matches the HMI macro (`sum==0` → Auto / Load Follow)
- Door SCS/MSS/SDS publish onto GEN1 (WW01) Ext DI 2–7 for the HMI macro path
- Conditions → Site → AASB cabinet door switches mirrors the door UI

## Observable plant behavior

| Door | Effect |
|---|---|
| SCS Off / SDS open / ATS Off / E-stop | Inhibit auto generator demand and auto transfer |
| SCS Engine Run | Allow gen demand; block customer transfer (tie/main sync requests) |
| SCS Online / Auto | Normal transfer when other permissives allow |
| MSS Isolate | Reject curtailment and utility-return transfer |
| MSS Baseload | Arm fixed kW override on generators |
| AASB E-stop | Latch transfer lockout (release does not clear; switchgear reset does) |

## Remaining gaps

- Full LS6 IKD ownership (IKD1-1 module as a discrete device, CAN publish timing)
- ATS Mode close/trip relay paths on LS6 (R03/R04/R10–R12) still incomplete
- ERMS maintenance trip circuits not modeled beyond door position
- 52-M door face has no manual trip/close
- True 100% WW parity remains unfinished (see Easygen-parity-closeout.md)

See [Verification.md](Verification.md).
