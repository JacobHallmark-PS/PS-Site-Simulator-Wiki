# 0.45 — Site launcher and Publix foundation

Normal launch presents Walmart or Publix. Walmart opens the existing simulator with its 1362/5809 and 100 ms/LTP/STP selection. Publix opens an independent, single-generator simulation, defaulting to **208 V LTP** as requested. Changing Publix voltage or transfer selection restarts that exercise and reloads its settings and SEL package.

## Selected references

All paths below are under `references/site/Publix New Switchgear`.

| Configuration | easYgen source | SEL source |
|---|---|---|
| 208 V LTP | `Programming Files Publix New Style/FIRMWARE - FILES - INSTRUCTIONS/8440-2088-J 208V REV11 Publix  ( STANDARD )2-15.wset` | `SEL FILES/Publix 208V Paralleling 3000A Main.rdb` |
| 480 V LTP | `Programming Files Publix New Style/FIRMWARE - FILES - INSTRUCTIONS/8440-2088-J 480V REV10 Publix ( STANDARD ) 2-15.wset` | `SEL FILES/Publix 480V Paralleling 2000A Main.rdb` |
| 480 V OTT | `Programming Files Publix New Style/EG 3500XT FILES/8440-2088-J 480V REV10 Publix ( OTT) 2-13-26.wset` | Same voltage's SEL package, for inspection; OTT-specific SELogic validation remains open |
| 208 V OTT | Derived from 208 V STANDARD by selecting Open Transition at 3411/3412/3413 | Same 208 V/3000 A package, for inspection |

The supplied 480 V STANDARD and OTT exports differ at exactly 3411/3412/3413. The 208 V OTT option applies that documented difference to the 208 V template; it is explicitly identified as a derived training profile, **not** a supplied as-left export. No settings from the older H/CTT or partial 86LO exports are silently merged into the J profiles.

The 208 V/4000 A RDB contains no readable settings streams in this extraction and is not selectable. The other two RDBs each expose 22 streams, including settings groups, SELogic and HMI definitions. `scripts/import_publix_sel.py` reads the compound-file structure without running vendor code and records the original SHA-256.

The equipment/wiring references are `Drawings Publix New Style/Current Versions/[SG-EE]-PUBLIX-208V REV5.pdf` and its 480 V counterpart. Door placement, 86-1, and the Georgia Power placard text are from D05 of that set (M-F 6:30–16:30, (478) 784-4336). Discrete-input names for SCS/MSS/SDS/E-stop/utility start are from the 3500XT I/O report on the same drawings.

The SEL-700GT front panel follows SEL-700G Instruction Manual `700G_IM_20260130` and Data Sheet `700G_DS_20250501` (4 × 20 LCD, TARGET RESET, ESC/arrows/ENT, ENABLED/TRIP plus programmable targets T01–T06, dual-LED operator pushbuttons). Site-specific LED equations and `FPHOME`/`FP_TO` come from the imported SET_F / SET_HMI streams, not from the factory 700GT insert card. SELogic is still not executed.

The easYgen-3500XT P2 menu tree is the imported J-revision `.wset` Parameter / Next Page structure; face layout matches the existing 3500XT replica used on Walmart. Operator mode keys remain door-commanded because 3321 is External.

The commissioning behavior reference is `Publix CX Instructions/Final Testing Protocol - Normal Hours - Publix New Design REV 15 - Split Testing.docx` (January 19, 2024). The supplied LOM timer instruction explicitly gives a normal setting of 120 seconds, consistent with the J profiles. There is no store-specific CD set in this new design package; the generic commissioning procedure and templates are not labeled as a commissioned site's as-left state.

## Implemented scope

- Separate `PublixPlant`; no Walmart plant remount, second generator, LS-6, Beckwith relay, or CAT CAN/J1939 connection.
- CAT C15, 500 kW, 1800 rpm; 208/480 V P2 profiles, with 3,565 imported parameters each.
- External start/stop contact, generator/mains breakers, auxiliary A/B contacts, phase/slip/voltage synchronization checks, and breaker travel from the P2 settings.
- Source qualification uses P2 5810–5813. Mains-fail 2800 = 120 s, mains-settling 2801 = 120 s, cooldown 3316 = 300 s. Live timer edits are available for training.
- OFF/AUTO/ENGINE RUN/ONLINE; Load Follow/Baseload/Isolate; utility remote start; LTP return unloads onto utility before opening 52-G. OTT closes only after opening the outgoing breaker.
- Load Follow uses the imported 40 kW import target; Baseload uses the 100 kW second target; active-power ramp 3%/s and limit 90% come from the selected template.
- Hardwired CAT engine-fault, emergency stop, service disconnect and SEL-trip exercises; corrected fault reset; independent start, speed-bias, voltage-bias and fuel-sender circuit faults.
- 4–20 mA fuel indication, changing store load, physical response using the existing simulator's configurable engine/AVR response constants.
- Interactive Site / Equipment / Diagnostics / Setup navigation matching the Walmart trainer layout. Device pages sit in always-present host grids (Walmart `SiteHmiHost` pattern) so the 800 × 480 HMI paints on the first layout pass.
- Voltage-specific 800 × 480 operator HMI from the Weintek Rev 5 exports (Overview, Generator Status with fuel, Communications, Current Alarms, Help).
- Live easYgen-3500XT P2 face with the imported Parameter / Next Page menus, Home Generator/Mains layout, and hardwired I/O status. Mode keys report that the SCS door switch commands this plant (3321 External).
- Live SEL-700GT UPR face from SEL-700G Instruction Manual 700G_IM_20260130, the site UPR photograph and imported SET_F / SET_HMI: 4 × 20 LCD, TARGET RESET / ESC / arrows / ENT, ENABLED/TRIP plus T01–T06, dual-LED operator PBs (PB1A/B = NOT IN101 / IN101). MAIN MENU, Meter, Events, Set/Show, Control, Status, Breaker and Other. `FPHOME=home`, `FP_TO=15 s`. Group 1 is the active Publix package (SS1). SELogic is shown, not executed.
- Gen-section door from drawing D05: 86-1 handle, Georgia Power placard (red/white, M-F 6:30–16:30, (478) 784-4336), HMI, SEL under the HMI, easYgen, SCS (OFF/AUTO/ENGINE RUN/ONLINE), MSS (Load Follow / Baseload / Isolate), SDS, E-stop and utility start. ERMS maintenance-mode switches on the breaker doors are shown as a gap — they are not in the sequence model.
- Instructor column matches the Walmart controls: Clock (Pause/Resume, 1×/10×/60×, Advance 10 s, Restart), Utility & transfer (Fail/Restore utility, configuration), Customer load sliders, door-switch fields that stay in sync, and Faults including 52-M/52-G fail-to-open/close. Ctrl+I hides the column.

## Limits — do not claim Publix equipment parity

The existing Woodward and Beckwith parity numbers describe the Walmart baseline; they are unchanged and do not apply to this new plant.

The new runtime is an initial sequence model. It loads the complete P2 profile and evaluates manager definitions for inspection, but does not yet connect every manager source/output, protection stage, DI alarm class/timer, relay circuit, or analog conversion to physical behavior. Fuel-alarm contacts and rupture-basin inputs currently provide indication, not complete imported alarm handling. CAT transient response uses the existing training model and needs CAT/field trace calibration. The full protection package and breaker trip units are not implemented here.

SEL data is imported for the front-panel menus; SEL protection/SELogic is not executed. Instructor SEL-trip contact injection remains the trip boundary. The HMI is a live drawing of the Rev 5 print export, not a pixel-compared OEM panel. CAT oil/coolant remain unavailable (no CAN). The easYgen Parameter tree is the imported P2 file; only the existing live timer/setpoint IDs write into the sequence model.

Before extending parity claims, trace the drawings' ETB start/stop, bias, engine alarm, fuel and on-board breaker contacts through all P2 inputs and outputs, and implement/test the selected SEL package. Do not replace missing evidence with Walmart values.

## Validation

`--verify-publix` checks all four voltage/mode combinations: ratings and external engine mode; interrupted failure qualification; outage pickup; utility return and unload; no OTT overlap; online LTP; hardwired shutdown, persistent/corrected reset; unavailable sender; easYgen Parameter/Version menus; SEL MAIN MENU, Group 1 RID (208 V #1279, 480 V #1525) and Breaker; HMI 800 × 480 and reselect; instructor utility/load and 86 reset; and window/launcher construction. The build runs this check and writes `verify-publix.txt`.

`scripts/build.ps1 -Full` runs the existing Walmart suites, UI and clock checks as required by AGENTS.md. Screenshots can be generated with `--render-launcher` or `--render-publix`, followed by the output PNG path.

Verification result: all 22 existing regression suites passed, followed by the Walmart UI and live-clock checks. The Publix verification passed for all four combinations. The launcher and default Publix window were rendered and inspected. Woodward remains 70.50%; Beckwith remains 77.25%; no Publix parity percentage is claimed.
