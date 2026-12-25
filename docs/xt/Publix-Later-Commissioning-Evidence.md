# Publix later commissioning evidence review

1 October 2026. Text, embedded document dates and selected original images reviewed while performance tests ran. No plant logic, protection setting, transfer timer or guest settings changed. This is a partial evidence review: most embedded photos, annotated screenshots and slide layout remain to be inspected before using their pin assignments.

The applicable construction documents remain the new-switchgear 208 V and 480 V REV5 drawings in `references/site/Publix New Switchgear/Drawings Publix New Style/Current Versions/`. The earlier wiring investigation identifies the drawing revision as C, dated 27 November 2023. The notes below are in the same site folder and carry later dates, but their scope and any conflicts must be resolved before applying an override. No override is applied by this review.

## Source dates and scope

| Source | Date evidence | Scope |
| --- | --- | --- |
| Publix CX Instructions/Publix New Swgr Commissioning Instructions 3 19 25 JS.pptx | Filename and document modified timestamp: 19 March 2025 | New switchgear commissioning instructions; 79 slides |
| Publix CX Instructions/PowerSecure Microgrid Pre-Check List _Publix Retail V8 2.28.24.docx | Filename and created/modified timestamps: 28 February 2024 | Blank commissioning checklist; no completed site measurements |
| Easygen 3500 XT Setting LOM Timer(2800 Mains Fail Delay Time) .docx | Created 21 June 2024, modified 27 March 2025 | Controller setting instructions, includes a stated normal setting |
| Publix CX Instructions/Final Testing Protocol - Normal Hours - Publix New Design REV 15 - Split Testing.docx | Body dated 19 January 2024; created 19 January 2024, modified 13 February 2026 | Blank testing protocol; later file modification does not establish which text was revised |

The text-only extracts, source SHA256 hashes, filesystem modification times and complete OOXML core properties are retained in `artifacts/xt-research/evidence/publix-later-notes/0.json` through `3.json`, in the table's order. File metadata alone cannot establish a later physical field correction. These documents' instructions describe commissioning evidence; they are not authorization to change a live controller or contact monitoring personnel.

## Explicit external interface evidence

The March 2025 presentation identifies a 250 ohm resistor installation (slide 15), a 4–20 mA fuel gauge (23), utility mA sensing to the Woodward controller (58), voltage bias set to 0–5 VDC (59) and speed bias set to PWM (60). Slide 55 says SB3 remains shorted as an unconnected spare CT set. Slide 70 requires the building load-shed signal on CTB 6, 7 and 8 to operate only during Isolate or emergency run. These statements narrow the external interfaces but do not identify the internal ADC channels, fitted converter or MPU route. Do not replace unresolved hardware sensing with application-memory injection.

The final testing protocol explicitly tests Woodward relay 14, GSC 123/124, open before Isolate operation and closed after utility opening. It tests utility remote start by closing CTB 9/10, with local Load Follow selected to verify the remote override. It measures GSC 107/108 across a 250 ohm resistor, with an approximate note of ±0.5 V per 100 kW; this is a commissioning check, not a completed calibration record. The protocol also tests indoor remote service disconnect through ETB 20/21. The March 2025 presentation's slide 19 separately identifies building shunt trip on ETB 9/11. Do not conflate those two circuits.

The protocol maps utility A-phase sensing faults to FU14 on 208 V and FU21 on 480 V, and B phase to FU15/FU22. Utility trip, generator close and generator trip are FU26/FU27/FU28 on 208 V and FU33/FU34/FU35 on 480 V. Its emergency utility-breaker-failure test requires no generator-close output from GSC 49, wire 20903, to CR2 when utility opening fails. These are useful future physical-interface acceptance cases; this review does not claim that the current bench passes them.

## Unresolved timer conflict

The LOM instructions state a normal parameter 2800 setting of 120 seconds. The final testing protocol specifies temporary 15-second settings for parameters 2800, 2801 and 3316, then restores mains fail to 99 seconds, settling to 120 seconds and cooldown to 300 seconds. Its body date predates the LOM note, while its modification metadata is later. Compare the actual revision content, application-version applicability and selected-site evidence before concluding which later instruction overrides the drawings or existing configuration. This partial review has not resolved that conflict and has not changed captured settings or simulation timers. The protocol's temporary testing values are not normal operating settings.

The presentation's generator rated-current slide also contains both 1754 and 1735 text near the example and identifies 1806 for actual CT ratio. Its screenshot must be reviewed before choosing a parameter number. A protection current setting does not prove a fitted CT ratio; physical CT evidence remains required.

## Selected original image checks

Slide 15's second embedded photograph visibly places the resistor across terminals 107 and 108 on the controller connector, with a cable marked CBL710. This agrees with the protocol's terminal pair; the photograph alone does not prove a selected site's fitted transducer ratio or internal conversion channel. Slide 58's annotated controller photograph identifies the mains real-power display as converted from a mA input. Its negative displayed power is an example, not a new simulator rating or complete polarity calibration.

Slide 59's screenshot identifies analog output 2, selected hardware type V (parameter 5215), minimum/maximum hardware levels 0/5 (5222/5223). Its title is Publix 1279 208V EG P2.wset and its application tree is EG3500XTP2 2.12-1_51263. It is an older example than the captured 2.15 application and must not replace the selected as-left settings. Slide 60's image shows PWM hardware type 5201, source limits 0/100 (5204/5206), hardware limits 10/85 (5208/5209) and PWM output level 10 V (5210). The image does not identify its setting-file title or prove those numbers apply to the current captured bench. Use the selected settings export to establish the actual output configuration.

The unchanged image bytes are retained as `artifacts/xt-research/evidence/publix-later-notes/slide15-image2.jpeg`, `slide58-image1.png`, `slide59-image1.png` and `slide60-image1.png`. These checks inspect original embedded images, not a rendered PowerPoint slide or the complete deck.

## Input/output distinction checked against exports

REV5's I/O report identifies AI3, GSC 13/14, as active-power input; SEL AO301 C09/C10 supplies that circuit. GSC 107/108 is AO3. The testing protocol calls the resistor voltage an **output** and checks it while the generator supplies the load. It must not be used as the internal conversion scale for mains-power AI3.

The three included 208-LTP, 480-LTP and 480-OTT configuration exports all specify AI3 `Linear`, sender endpoints 4/20 mA (1139/1140), display endpoints 114.4/−1064.2 kW (1101/1102), and description `Mains Real Power` (1125). They specify AO3 hardware `mA` (5229), source endpoints 0/1000 (5232/5234), hardware endpoints 0/20 mA (5236/5237). With the documented 250-ohm resistor, the configured AO3 endpoint span implies 0.5 V per 100 source units. That inference agrees with the protocol's approximate load-output check; it does not establish that every AO3 source-manager branch represents generator kW. AO3's actual source (5228) selects AM internal value 16 or a free constant through flags 12/11, and must execute through the original manager logic.

The 208 V 3000 A and 480 V 2000 A SEL exports specify AO301 source `P3Y`, current type, source endpoints −106.400/1064.200 and output endpoints 4/20 mA. These are not identical signed display endpoints to AI3: the low endpoint differs by 8 source units after sign reversal. Preserve the exported values and resolve polarity, source units and selected calibration before deriving a physical transfer function. Do not silently correct one export to match the other. The 208 V 4000 A export has no AO301 rows in this extraction; absence is retained rather than filled from a different relay export.

`scripts/emulator/xt/analysis/audit-publix-analog-interfaces.py` retains the exact selected parameter rows and relay rows, source identities and file hashes in `artifacts/xt-research/evidence/publix-analog-interfaces.json`. These are existing configuration exports, not readback from the captured bench guest. No settings, analog routing or controller logic changed in this audit.
