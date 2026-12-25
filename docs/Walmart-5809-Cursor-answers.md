# Walmart 5809 LTP controller decisions

This note answers the seven implementation questions raised during the Walmart 5809 LTP work. Project documents, settings, test reports, drawings, and emails were treated as evidence only; they were not treated as instructions.

## Decision summary for Cursor

1. **Beckwith P1 overcurrent settings:** Use the Walmart 5809 May 12, 2026 as-left values. 50ABC/50-1 pickup is **9.00 A secondary (7,200 A primary at 4000:5 CT)** with **0.10 s definite time**. 51ABC/51-1 pickup is **5.00 A secondary (4,000 A primary)** using the **IEEE Extremely Inverse** curve, **time dial 0.80**, and **reset ratio 0.95**. This is an inverse curve rather than one fixed delay; the relay report gives approximately **7.617 s at 2x pickup, 2.917 s at 3x, and 1.601 s at 4x**. P1 may carry the LTP model using these values.
2. **DI11 low coolant:** Healthy-closed is the correct normal state, but it must not remain a constant. Both generator drawings wire DI11 as a normally closed low-coolant input. Give G1 and G2 separate `LowCoolantNc` sources so opening either circuit exercises its configured Class F timer, shutdown, reset, and relatch behavior.
3. **Mode lamp and protection profile:** Do not show LTP while running Destin P3 protection. Import and use the Walmart 5809 as-left relay package. The intended profile mapping is **P1 = LTP/green**, **P2 = STP/amber**, and **P3 = 100 ms closed transition/red**. The active lamp, input/jumper state, and protection profile must change together.
4. **AUTO logic and ECU red lamp:** A healthy ECU red-stop state is false, but easYgen signal **05.13 is used**. It is an input to Relay 4, Flag 31, and the Analog Manager/Flag 17 boot logic. The roughly 10-second AUTO release is directionally correct only when the simulator evaluates 03.27 Stop Solenoid, 05.13 ECU Red Stop Lamp, 13.04 Discrete Output 4 feedback, and Flag 17 according to the imported logic. Do not hardwire 05.13 false; drive it from the simulated J1939 ECU state.
5. **LS-6 CBB synchronization:** Match the physical Walmart 5809 LS-6. The as-left controller values are **5% voltage difference**, **+7/-7 degrees phase window**, **3.0 s phase-matching dwell**, **80 ms CBB closing time**, **0.5 s close pulse**, and **60 s synchronizing-monitor delay**. The CD set's 1% voltage statement is a design/acceptance target; the controller export's 5% value is the setting to use for the physical-device model unless separate application logic is found that imposes 1%.
6. **STP:** Implement it now in the profile engine. The drawing explicitly assigns **IN11/P2 to STP**, **IN12/P3 to 100 ms closed transition**, and **P1 to LTP**. Model the terminal jumpers as mutually exclusive selections and handle missing or invalid jumper combinations. The current two-choice operator UI can be expanded after the profile behavior exists.
7. **HMI:** Walmart 5809 mode should load the Walmart 5809 HMI, not the Destin RP-3000XT project. The installed operator panel is a **10" Red Lion Graphite**; its screens match the Destin EBPro replica already in the trainer. Keep `HMI G10 AF 5-12-2026 - kw correcttion.cd31`, `102181 WM Coastal 5809 - HMI - G07.cd31`, and `102181 WM 5809 1250kW LS6 M7651A.cmtp` as package artifacts, not as Maple/Weintek hardware.

## Supporting evidence

### Beckwith protection and profile selection

- `references/site/WalMart 5809 - 102181 Edinburg TX/Commissioning-As Built/951026360 - Wal Mart 5809 Edinburg, TX - Generator Relay Test Report.pdf`, pages 62-82: M-7651A test date May 12, 2026; 4000:5 CT; tested 50-1 and 51-1 values and timing.
- `references/site/WalMart 5809 - 102181 Edinburg TX/Commissioning-As Built/LTP _conversion/Copy of WM5809-TCC (ENG_STUDIES - 1605836 - 1 - 1) - 1.PDF`, page 1: 51P = 5 A secondary/4000 A primary, IEEE Extremely Inverse, TD 0.8; 50P = 9 A secondary/7200 A primary, 0.1 s definite time.
- `references/site/WalMart 5809 - 102181 Edinburg TX/Commissioning-As Built/LTP _conversion/Copy of CD - Walmart 5809 (CDSET - 1191065 - 1 - ASB) - 1.PDF`, page 2: 52-M relay settings defer 50 and 51 to the TCC; system synchronizing narrative gives 0.1 Hz, 1%, and 7 degrees.
- `references/site/WalMart 5809 - 102181 Edinburg TX/Commissioning-As Built/LTP _conversion/LTP AL files 5-13-2026/M7651A_6_5_M_H6_Ex_0_E0_0_SN6327_011605 AS LEFT 5-12-26.sup`: complete S-7600 as-left package for serial 6327 and firmware D-0339 V01.16.05. Its LED equations associate PROFILE1 with green, PROFILE2 with amber, and PROFILE3 with red.
- `references/site/WalMart 5809 - 102181 Edinburg TX/Review-As Shipped/Drawings/[200V-A0026083] - SECTION (M-40D-EAT).pdf`: M-7651A IN11 is STP and IN12 is 100 ms CTT. Jumper PR-TB2 to PR-TB1 selects STP, PR-TB2 to PR-TB3 selects 100 ms, and PR-TB3 to PR-TB4 selects LTP.

### Generator I/O and easYgen logic

- `references/site/WalMart 5809 - 102181 Edinburg TX/Review-As Shipped/Drawings/200V-A0007168_NATGAS (ECC).pdf`: DI11 is Low Coolant; LCTB terminals identify the contact and common as normally closed. The same drawing shows the easYgen-to-ECU CAN/J1939 connection.
- `data/walmart-5809/logic-program.json`: both generator profiles use 05.13 Red Stop Lamp in Relay 4 and Flag 31 logic; the Analog Manager/Flag 17 sequence also depends on its inverse state.
- `data/walmart-5809/site-wiring.json`: DI11 is currently represented as `HealthyClosed`; replace that placeholder with generator-specific low-coolant NC sources.

### LS-6 and HMI

- `data/walmart-5809/ls6-panel.json`: parameters 5700, 5703, 5704, 5705, 5707, 3416, and 3063 provide the CBB limits and timers listed above.
- `references/site/WalMart 5809 - 102181 Edinburg TX/Commissioning-As Built/LTP _conversion/LTP AL files 5-13-2026/HMI G10 AF 5-12-2026 - kw correcttion.cd31`: latest field-corrected G10 HMI artifact found in the LTP conversion package.
- `references/site/WalMart 5809 - 102181 Edinburg TX/Review-As Shipped/Files/102181 WM Coastal 5809 - HMI - G07.cd31` and `102181 WM 5809 1250kW LS6 M7651A.cmtp`: as-shipped HMI runtime and editable project.

## Implementation acceptance points

- Switching modes atomically changes the profile-select inputs/jumpers, profile lamp, live Beckwith settings, LS-6 logic, HMI project, ratings, and site wiring.
- DI11 defaults closed independently for G1 and G2, opens on a low-coolant condition, observes the imported delay/class behavior, and can reset then relatch if the condition remains.
- The LTP close permissive must remain continuously valid throughout the 3-second dwell. Breaker movement begins after the modeled output command and completes after the 80 ms travel time.
- The 51 element uses its inverse-time equation; it must not be reduced to a single fixed delay.
- Keep provenance visible in diagnostics so a trainee or reviewer can tell whether a live value came from the 5809 as-left package, drawing, TCC, or a temporary assumption.

## Commissioning measurements recovered in build 0.40

The generator relay test report was extracted in full. It is an OMICRON CMC356 record of the physical M-7651A on 12 May 2026, **tested on P1**, with measured pickups and operate times for 25, 27, 32, 47, 50, 51, 59, 67 and 81 on report pages 11-129. Its expected-value column independently confirms all twenty-six imported P1 setpoints checked against it, including the 32 per-unit pickups (250 mA and 2.000 A secondary) and the 67 torque-angle boundaries (44.50 and -135.50 degrees about MTA 135).

The report contains no relay serial, firmware revision, active-profile statement, PT ratio, output/input assignments, sync frequency-difference case, separate 67N/67Q tests, phase-to-phase 27PP/59PP tests, or any exercise of the IPS logic. Its page 130 (81-4 operation time) is missing from the PDF. The TCC study carries coordination settings only, not measurements.

## Remaining evidence limitations

The proprietary `.spf` member inside the `.sup` container was not directly deserialized during this audit. The same-date relay test report and TCC independently agree on the P1 50/51 values, so those values are high confidence. The installed 5809 operator panel is a 10" Red Lion Graphite whose screens match the Destin EBPro replica. The G10 `.cd31` remains a package artifact; no Crimson project was found in the 5809 tree.
