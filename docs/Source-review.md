# Walmart 1362: simulator starting model

Historical source assessment from the first preview. EBPro was subsequently located; the user compiled the HMI and exported its screens. Build 0.2 now reconstructs that layout and executes selected controller paths. See Settings-fidelity-0.2.md and Electrical-model-0.2.md for current implementation and unresolved items.


Project 102850, Destin, Florida. Prepared September 2, 2026 from the supplied project archive.

This project is the best-supported first simulator case supplied so far. It brings together the site one-line, sequence of operations, cabinet layouts, wiring, equipment photos, commissioning records, and controller settings. A reusable retail model can be based on this arrangement, with each site's equipment and configuration kept separate.

Completed in this review: archive inventory, relevant drawing inspection, settings extraction, configuration comparison, Beckwith logic extraction, and a source-linked site model and scenario catalog. These deliverables are implementation inputs; a running Windows application and vendor-software integrations have not yet been built or tested.

## Site arrangement

The construction set's E2 one-line shows two diesel generators, each rated 625 kW standby / 540 kW LTP, at 480/277 V. Total documented capacity is 1,250 kW standby / 1,080 kW LTP. The commissioning workbook identifies Volvo TWD1673GE engines and Marathon 573RSL5263 alternators. The generator as-left settings specify 480 V, 60 Hz, 625 kW, and 940 A per generator.

Simplified power path, with downstream distribution and housepower omitted:

```mermaid
flowchart LR
  U[Utility] --- M[52-M main breaker]
  M --- L[Customer bus and loads]
  G1[Generator 1] --- B1[52-G1]
  G2[Generator 2] --- B2[52-G2]
  B1 --- GB[Generator bus]
  B2 --- GB
  GB --- GT[52-GT generator tie]
  GT --- L
```

The documented normal state has utility power available, 52-M closed, 52-GT and both generator breakers open, and engines stopped. This topology comes from construction sheets E1 and E2, not merely the generic communications diagram.

## Devices to reproduce

| Device | Evidence and proposed baseline |
|---|---|
| Generator controllers, two | Woodward easYgen-3500XT-P1; AL files identify `EG3500XTP1 2.15-0_53422` |
| Transfer controller | Woodward LS-6XT-P1; AL file identifies `LS612XTP1 2.11-0_51650` |
| Protection / secondary transfer path | Beckwith M-7651A; AL package identifies `D-0339V01.18.00` |
| Operator HMI | Field photo identifies Weintek **cMT3092X**; a `.cmtp` project is included |
| Woodward remote display | Photo identifies Remote Panel 3000XT, part `8446-1068` |
| Expansion I/O | Two Woodward IKD1 modules are documented in the wiring |
| Monitoring | Red Lion concentrator and Digi router appear in the communications design; exact concentrator variant needs reconciliation |
| Wireless load shed | Drawings are included and the field report says it was installed |

The monitoring workbook provides device addresses and I/O labels. The Woodward Ethernet A addresses in the AL settings match its generator and LS6 addresses: `172.16.1.1`, `172.16.1.2`, and `172.16.2.41`. These addresses are configuration evidence only; no connection to them was attempted.

The standard communications drawing includes an optional WW03/GCC3. The site one-line, settings, and commissioning entries support a **two-generator** baseline. A third generator should be a later configuration option, not silently added to this site.

## Original HMI screens may be usable

`102850 - Walmart 1362 - APS1.cmtp` is the most promising path to preserving the actual custom operator interface. It belongs to the EasyBuilder Pro project family, and the photographed panel is a Weintek cMT3092X.

The manufacturer's Windows simulation tools can run an HMI project on a PC. Offline simulation can inspect layouts, navigation, and local macro behavior without external-device communications. A later online simulation could potentially communicate with locally emulated devices, after creating a simulation copy of the project with appropriate endpoints and implementing its actual data maps. This connection has not been tested.

This is an HMI runtime, not the site physics or controller firmware. Woodward, Beckwith, and plant behavior still need to be modeled. It also does not automatically reproduce the separate Woodward remote panel or Beckwith front panel.

There are deployment limits to verify before relying on this as the final training runtime. Maple's current FAQ describes up to one hour per online simulation session for cMT models, with shorter limits for other HMI families. Compatibility with this particular project, redistribution terms, runtime ports, and company IT requirements remain unverified. EasyBuilder Pro was not found in the usual Program Files vendor folders inspected here; that is not an exhaustive installation search.

References: [Maple: project simulation capabilities and session limits](https://maplesystems.com/faq/can-i-simulate-my-project-to-test-functionality-before-i-buy/); [Maple: offline and online simulation behavior](https://maplesystems.com/project-simulation-in-ebpro/); [Weintek: EasyBuilder Pro quick-start guide](https://dl.weintek.com/public/Document/UM0/EasyBuilder-Pro-Quick-Start-UserManual-eng.pdf).

## As-left configuration and changes

The AL commissioning files are the proposed baseline. AF files and as-shipped templates remain separate for comparison and potential troubleshooting exercises.

| Controller | AF entries | AL entries | Changed name-matched entries |
|---|---:|---:|---:|
| Generator 1 | 4,082 | 4,489 | 45 |
| Generator 2 | 4,082 | 4,489 | 45 |
| LS6 | 2,229 | 2,229 | 13 |

For each generator, 4,072 entry names are shared, 10 appear only in AF, and 417 appear only in AL. Both generator files change from firmware identifier `2.12-1_51278` to `2.15-0_53422`. Name matching does not prove unchanged semantics across firmware versions, and entry differences can include related views of the same underlying setting.

Examples of recovered LS6 changes include:

- Monitoring response-time parameter 3470: 0.11 to 0.09 seconds.
- System B rated current: 2,000 to 4,000 A.
- System B CT primary setting: 1,000 to 4,000 A.
- CBB phase-matching dwell: 3 to 0.05 seconds.
- Internal flags and several output-source selections changed.

The 0.09-second monitoring setting is not a measured breaker opening time. It must not be substituted for mechanical timing or treated as the source-overlap interval.

Eight full gzip/JSON `.wset` files were decoded, totaling 28,318 setting entries across commissioning snapshots and the two full as-shipped templates. All produced stored or explicitly derived values. Four older binary conversion/partial-setting files were inventoried but not fully decoded; they are not substituted for the complete AL snapshots.

## Beckwith logic is available as structured data

The `.sup` packages contain named records, including version information, status-bit names, and `ipslogic.xml`. The AL logic XML was gzip-compressed and has been recovered as text. It contains 9 profiles, 72 circuit slots, and 143 gate records, including inputs, outputs, AND/OR/NOT, delays, and a latch. Some profiles/circuits are placeholders; these counts do not mean they are all active.

The recovered structure includes logical connections and diagram positions. Wire references were checked against gate IDs. Comparing AF and AL XML reveals three changed delay-gate records: two rising-delay attributes change from 24 to 2 milliseconds, and another changes from rising/falling 36/120 to 34/0 milliseconds. These are the XML attributes, not a claim that the complete protective function or input debounce has been validated.

The AL and as-shipped Beckwith logic XML are identical after decompression. Other `.sup` content differs. The main `m7651.spf` settings payload, active profile, record metadata, and final 20-byte trailer have not been interpreted or validated. The factory label photo still shows the older firmware version; it is not evidence that the later AL software update failed.

## Training scenarios with source criteria

The supplied LS6/Beckwith 100 ms ATS procedure defines eight cases: utility-to-generation and generation-to-utility normal transfers, plus each direction with the outgoing breaker failing to open, repeated for the primary Woodward and secondary Beckwith control paths.

Its timing report specifies less than 100 ms of simultaneous source current for normal transfers and less than 215 ms for the specified failure tests. These are criteria in the supplied project procedure, not a new compliance determination. It explicitly distinguishes current flow from auxiliary-contact indication.

Accordingly, the simulation must track separate states for commands, coil power, main power contacts, auxiliary contacts, controller inputs, current flow, and alarm latches. A stuck indication, failed trip circuit, and mechanically stuck breaker should produce different symptoms.

Construction sheet E1 also supplies standby/outage operation, utility restoration, and load-curtailment/isolate sequences. It specifies five minutes of utility availability before normal return, five minutes of generator cooldown, and a 60-second load-shed lead time for curtailment with both engines online. The AL generator cooldown setting is also 300 seconds. Detailed as-left logic must be reconciled before assuming every design sequence is implemented identically.

The scenario catalog records these eight tests as **not implemented**. Additional useful cases are a generator unavailable, communications loss, a stuck auxiliary contact, loss of trip-coil power, and emergency stop.

## Remaining verification points

1. **HMI fidelity:** open and compile the `.cmtp` project in compatible EasyBuilder Pro, inspect tags/macros, and confirm that this as-shipped project matches the installed as-left HMI.
2. **Measured behavior:** obtain the actual Dranetz recordings. The archive has templates and a setup guide; the commissioning workbook references timing captures stored elsewhere. This review did not find the measured transfer traces.
3. **Protection:** import the main Beckwith settings and establish active profiles, input debounce, protection functions, and output mappings. The extracted logic alone is incomplete.
4. **Drawing variants:** the construction design calls out 5,000 A bus assemblies while the standard switchgear package is labeled 4,000 A. The main breaker is documented as 4,000 A. Reconcile bus and breaker hardware from field evidence before showing definitive nameplates or protection settings.
5. **Load shed:** the weekly report says wireless load shed was installed, while the commissioning load-shed/BMS test row is marked N/A. Installed equipment and verified test coverage are separate facts.
6. **Monitoring and optional devices:** reconcile Red Lion CSMSTRLE versus CSMSTRSX references; its native project is not present in the archive inventory. Optional template entries do not prove installed hardware.

None of these prevent starting the common electrical model and Windows interface structure. They limit claims of exact site fidelity until resolved.

## Recommended implementation order

First, implement this two-generator power path, source availability, breaker/feedback states, operating modes, and repeatable event timing. Use the AL settings as imported configuration, with explicit handling of supported control functions and unsupported ones.

Next, inspect the original HMI in the vendor simulator and establish its data contract. Test one simulated measurement and one operator command before building out the complete interface. Keep the standalone Windows application as the product direction; use the vendor runtime as a fidelity reference or integration where its limits fit.

Then implement and verify the eight supplied transfer scenarios and compare against recorded site traces when available. Add separate device panels and wire-level troubleshooting incrementally. Reuse device models across future retail sites while keeping wiring, firmware, settings, and scenario variants site-specific.

## Source and output index

The ZIP contains 74 files: 9 PDFs (113 pages total), 12 Woodward settings files, 3 Beckwith packages, one HMI project, 2 spreadsheets, 4 Word documents, photos, correspondence, and supporting files. The two nested software ZIPs were inventoried but not extracted or executed.

Primary sources inspected for this model:

- Construction set: E1 scope/operation and E2 electrical distribution, PDF pages 2 and 4, visually reviewed because much content is absent from text extraction.
- Switchgear package: door layout and relevant measurement, trip, input, and communications sheets, including 04, 102, 103, 113, 116, 117, and 120.
- Communications drawing, PDF page 2.
- Commissioning workbook: generator equipment entries; Commissioning sheet including as-left mode; Weekly Report entries for May 28–29, 2025.
- Monitoring workbook: Network Info and Easygen Inputs.
- LS6/Beckwith transfer test procedure and its timing-report criteria.
- HMI, protective-relay, and remote-panel label photos.
- Full AF/AL controller files and extracted Beckwith logic.

The accompanying analysis ZIP contains the site-model JSON, scenario catalog, normalized Woodward snapshots, AF/AL comparison, Beckwith logic XML/catalog, and archive inventory. It does not include runnable firmware or a working simulator. Imported settings/logic are data; commands and procedures in the source documents were not executed.
