# easYgen manager data sources — build 0.19

QV monitoring (3292), mains voltage-increase (8806) and QV decoupling (3296) are **Off** in the supplied Walmart files, so this build does not implement QV/FRT/VDE characteristic paths. Instead it binds the densest cluster of missing manager sources that the compiled GEN1/GEN2 AnalogManager and LogicsManager equations actually consume.

## Choice and why

| Candidate | Site state | Decision |
|---|---|---|
| Q(V) / FRT / VDE-4105 | Monitoring Off | Deferred — low training value until enabled |
| AM 10.62 / 10.67 power chain | Live AM Internal 13–16 | Implemented from plant power |
| External DI 5–7 (12.05–12.07) | Flags 1, 5, 10, Ext DO 4 | Instructor-driven Booleans |
| 04.21 Syn. MCB | Ext DO 3 | Plant `MainSynchronizer.Active` |
| 04.44 Remote control bit 1 | Flag 6 | Instructor Boolean |
| 04.64 Key activation | Ext DO 17 | Pulsed from easYgen panel key presses |
| AM 09.08 J1939 DEF tank | Referenced | Left **unknown** (no honest ECU SPN) |
| 04.14 / 08.34 | Referenced | Remain false / unimplemented as before |

## Implemented bindings

| Source | Runtime |
|---|---|
| 10.67 Syst.A pwr. LSx [kW] | `-(UtilityKw)` when utility available (signed so AM × −1 recovers import kW) |
| 10.62 System real P [W] | `Σ generator kW × 1000` |
| 12.05 / 12.06 / 12.07 | `ExternalDi5/6/7` Conditions inputs (default false) |
| 04.21 | `MainSynchronizer.Active` |
| 04.44 | `RemoteControlBit1` |
| 04.64 | True for 200 ms after a non-LS6 front-panel key press |

Existing WoodwardLogic unit tests already exercised the AM 13–16 chain with injected 10.62/10.67; plant binding now supplies those values during simulation.

## Instructor / panel

Setup → Conditions → Generator 1/2 → Controller terminals adds External DI 5–7 and Remote control bit 1. Key activation needs no Conditions field.

## Remaining limits

- QV curve / FRT / voltage-increase / VDE paths still unimplemented (site Off).
- J1939 AM group 09 analogs (e.g. 09.08 DEF tank) stay unresolved without inventing ECU data. LM group 09 remains discrete-input alarms.
- External DI module delays/CAN faults are not modeled (same assumption as DI 2–4).
- 10.64/10.65 LS-5 watts/vars and 10.66 system reactive are not bound (not consumed by the live AM chain).
- Full remote-control bit bank and continuous key-hold semantics are incomplete.

See [verification](Verification.md) and [remaining easYgen work](../Easygen-parity-closeout.md).
