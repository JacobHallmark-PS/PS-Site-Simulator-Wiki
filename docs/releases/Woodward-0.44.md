# Build 0.44 — site HMI state and alarm enable

The operator HMI now follows the Destin Weintek project for generator state and current alarms. As-left **Enabled** gates still decide which easYgen pickups can assert while the machine is stopped.

## Launch

The home screen no longer asks for instructor or trainee. Launch is instructor. View → Instructor mode (Ctrl+I) still collapses the instructor column. A saved trainee preference is not restored. The catalog and J1939 essay notes are gone; group headers stay.

## Generator status (Overview and Status)

The Destin HMI reads `SYS_VALs_GEN_State_Display` (easYgen 10202) and maps it through the recovered GEN_STS macro onto local words LW5 / LW25. The replica now publishes that 10202 code from the running sequencer and looks up the same Weintek labels (Auto Ready, Eng Start, Preglow, Operating, Emerg Run, Start w/o Load, Sync GCB, and the rest of that table). Auto Ready is only `13253`.

Source for the labels: Woodward 10202 operation-mode list and the compiled `data/walmart-1362/hmi/project.json` EngineStates. Codes the sequencer does not reach stay unused; they are not invented.

## Current Alarms

The HMI is the site collector. Current Alarms lists every latched operator alarm, active and acknowledged. Active rows are red; acknowledged rows stay on the list in grey. Cleared-and-acked alarms still leave the page. Beckwith **25** sync-check is a permissive, not a trip, and is omitted.

## Always vs after the engine is running

The as-left Enabled field is unchanged:

- **Always** — battery OV/UV, overspeed, overvoltage, overfrequency, last-crank once a real sample exists, Destin J1939 red lamp
- **87.70** (engine monitoring delay 3315, released by 12999) — underspeed, underfrequency, undervoltage, charge-alternator D+, and the other delayed engine pickups

AnalogManager min/max track no longer starts at 0. A virgin 0 was tripping the Always **Last Crank Low DC** underrun (15 V on last-crank min battery) while both sets sat on utility. The first live A1 seeds the track; L2 starts a new window from the live battery, not from dummy A2 = 0. Generator Status lamps follow the same latched pickups, so UV/UF stay dark until monitoring releases.

## Parity

Woodward **70.50%**, Beckwith **77.25%**. Unchanged scores: a passing simulator test does not raise a 0.75 item to 1.00, and there is still no pixel-level OEM HMI comparison.

## Verification

`--verify-ui` checks idle AUTO shows Auto Ready and an isolated set shows an easYgen run state. `scripts/test-protection.ps1` checks Last Crank Low DC, underspeed, UF and UV stay clear on a stopped plant. `scripts/test-logic.ps1` checks mintrack first-sample and L2 reseeding. `scripts/test-generator-operation.ps1` checks 10202 AUTO idle, start-without-load and in-operation.
