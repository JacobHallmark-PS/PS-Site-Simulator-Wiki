# Build 0.6: breaker protection and Beckwith panel

This build adds four trip units, a common current exercise, generator-supply loss opening of GT, and a vertical Beckwith panel. It does not complete every function in the supplied controller files.

## Generator shutdown and GT

When protective shutdowns or generator breaker trips leave no healthy generator connected to the generator bus, the simulator cancels a pending GT close and commands GT open. The assumed 40 ms opening travel still applies. A failed-to-open breaker remains physically closed and is shown as a fault.

A single generator trip leaves GT closed while the other connected generator is healthy. Correcting and resetting generator faults does not instantly reconnect GT: the generators restart as required, synchronize, and close their GCBs before GT can pick up the customer bus. The existing transfer sequence still requires both generators for initial automatic pickup.

## Trip-unit settings

The supplied 7 March 2025 coordination study is the protection basis. The user authorized defaults where current exports are unavailable. These are study values and documented assumptions, not confirmed as-left settings.

| Breaker | Trip unit / rating | Long time | Short time | Instantaneous | Ground |
|---|---|---|---|---|---|
| 52-M | Siemens ETU776 / 4,000 A | Ir 4,000 A; 20 s at 6 Ir | 24,000 A; 0.3 s, definite | 44,000 A | 1,200 A; 0.5 s |
| 52-GT | Siemens ETU776 / 3,000 A | Ir 2,010 A; 5 s at 6 Ir | 9,000 A; **assumed 0.1 s, I²t ON** | 21,000 A | 1,200 A; 0.5 s |
| 52-G1 / G2 | Micrologic 5.0 / 1,200 A | Ir 984 A; 1 s at 6 Ir | 3,936 A; 0.2 s, I²t OFF | 9,600 A | Not fitted in the 5.0 trip unit |

GT's study entry prints “1” beside a 0.1–0.4 s range, and the plotted curve does not resolve that discrepancy. **0.1 s with I²t ON is a provisional simulator assumption, not a recovered value or confirmed factory default.** The GT rating-plug photo confirms 3,000 A. Generator dial photos support the listed generator settings. Main and GT ground protection is included from the study; no generator trip-unit ground function is invented for the Micrologic 5.0 hardware.

Long-time uses I²t with the listed 6 Ir reference. The model uses 1.1 Ir as the recognition threshold within the trip-unit tolerance region. ETU776 short-time I²t uses 12 In as its reference; this makes the assumed GT delay 0.4 s at 18 kA and 0.1 s at or above 36 kA. Micrologic short-time I²t, when enabled for an exercise, uses 10 Ir. These references follow the [Siemens WL instructions](https://support.industry.siemens.com/cs/attachments/109807079/SIE_OP_WL_UL1066PrintUpdated.pdf) and [Schneider Micrologic instructions](https://productinfo.se.com/48049-137-06_micrologic_elec_trip_units_ib/viewer?docidentity=GeneralInformation-BA5C557D&extension=xml&lang=en&manualidentity=DocumentTypeProductCategoryRangeNam-BA589597).

Additional model assumptions: 900 s exponential thermal cooling; zero intentional instantaneous delay followed by the 20 ms scan and 40 ms mechanical opening travel; 26 kA fixed instantaneous override for the generator breaker model. Those values are not verified measurements of these breakers. Reset preserves accumulated long-time heating. Full manufacturer tolerance bands, thermal history, intermittent short-time memory, I⁴t, neutral protection, ZSI and exact interrupting times are not reproduced.

`Conditions → Breaker trip units` exposes each breaker’s settings, test currents and local reset. A switchgear relay reset does not reset a mechanically tripped breaker. Clear the source condition, reset that breaker’s trip unit, and reset the switchgear or generator targets as applicable. The settings are stored with scenario JSON.

## Common current exercise

`Conditions → Current coordination` applies specified utility and generator RMS contributions at either the customer bus or generator bus. Main, GT, each GCB and the corresponding controller CTs observe the appropriate connected contributions from one snapshot per 20 ms scan. Opening a breaker interrupts its contribution on the next scan. The earliest responding device can therefore stop a downstream timer; equal delays can operate both devices.

Clear individual controller and trip-unit test overrides first. Those overrides take precedence deliberately, for independent injection tests. Set the bus to Off to finish the common exercise.

This is a protection-current exercise. Normal voltage, power and governor/AVR feedback remain governed by the existing electrical model. It does not calculate fault impedance, voltage collapse, asymmetrical current, phase cancellation, arc energy, motor contribution, ground-return impedances or generator subtransient decay. The downstream A4BY fuse and customer protective devices in the study are not modeled, so this is not a complete site coordination study.

Residual phase current and the Beckwith sensitive-ground input remain separate. The supplied relay has the sensitive-ground hardware option, but its installed primary ground-CT path has not been established. Enabled 50GS/51GS stages therefore require the independent secondary test input; otherwise Protection shows that input as unavailable. They do not automatically receive phase residual current. Disabled ground stages remain disabled.

## Vertical Beckwith M-7651A

The **Beckwith** tab follows the installed `M-7651A Vertical Insert Template Rev 03.pdf` for the vertical button and lamp positions, and the installed `M-7651A-IB-Rev-12MC3_(06-26).pdf` for navigation. The source project identifies relay serial 6443, firmware D-0339V01.18.00 and active Profile 3, named 100ms. The reference manual is a later revision; firmware equivalence has not been established.

- From the home screen: left opens Monitor, up Setpoints, down Configuration, right Communication and ENT Utilities.
- Left/right move between adjacent menu groups. ENT/down enters a group. Data screens wrap with up/down. EXIT backs out or cancels an entry.
- Setpoints → Overcurrent → Phase ABC / Residual / Gnd (Sensitive) → Element → 50 / 51 contains the supported current settings. ENT begins an edit, arrows change the digit/value, ENT commits and EXIT cancels. Supported changes take effect in the active relay profile and remain across Restart exercise for this application session. They are **not yet included in saved scenario JSON** and never alter the original export.
- RESET starts a two-second lamp test on press. Holding it for three real seconds resets relay targets; the action does not depend on simulation speed and does not clear fault inputs. A persistent fault can time and trip again. Switchgear watchdog latches have their own reset.
- ALT SETTINGS held for at least half a second opens the profile menu. Active-profile switching is not implemented. Inactive profiles can be inspected.

Metering uses the exported phase CT ratio 800 and PT ratio 1. Power follows those relay ratios, so it differs from physical site power with the configured external 277:120 voltage transformation. A current injection without a phase angle shows power as unavailable.

The LCD is two lines of 20 characters. The supplied wake-up list is empty, so EXIT does not invent a meter rotation. Home uses identification text because the actual programmed user lines were not recovered.

LED behavior is evaluated from the supplied SUP file’s `led.eqn`, including its red target latches. Inputs include actual Aux A, active profile and implemented protection stages. The captions beside those lamps are inferred from their equations because no photo of the installed insert is available. The lower programmable-button captions use the factory insert. Unknown/unimplemented LED inputs display `?`; they are not presented as normal. The three phase indications refer to aggregate ABC stages where the simulator does not yet have individual phase elements.

The known navigation keys work. The lower programmable Trip/Close/HLT/Lock/Remote keys **do not yet operate site logic**: their complete smart-button/IPS assignments have not been recovered and executed. Configuration, Communication, unsupported curves, recording and unsupported utility functions are read-only or explicitly unavailable. This build is not a full front-panel emulator or relay firmware implementation.

## Sources retained with the project

- Coordination study: `Copy of 2025.03.07_WM1362_TCC (ENG_STUDIES - 1669469 - 1 - 0) - 1.PDF`, especially pages 3–5.
- Commissioning photographs: `gen1 breaker settings.jpg`, `gen2 breaker settings.jpg`, `GT breaker.jpg`, `PR tag.jpg`.
- Switchgear drawings: `[SG-EE] - 200V-A0029058 - WM FY23 - AAS - 4PMLG4S.pdf`, including Aux A to Beckwith IN1/IN2 and Aux B to LS6 DI8/DI5.
- `beckwith-values.json` and the original S-7600 CSV export; extracted `beckwith-led.eqn`, `beckwith-SmartButton.txt`, `beckwith-statusbits.txt` and compiled `beckwith-led-program.json`.
- `breaker-trip-settings.json` records each breaker’s basis. The settings coverage inventory remains conservative; it is not a percentage-complete claim.

## Remaining settings work

The earlier limits in `Protection-0.5.md` still apply. Full LS6 sequencing and protection, the complete Beckwith IPS graph, directional current/power, individual phase elements, all curve families, input/output conditioning, profile switching and further Woodward protection/permissive/mode behavior remain incomplete. Protection lists unsupported enabled Beckwith functions. The tests establish the implemented model’s behavior, not complete equivalence with installed equipment.
