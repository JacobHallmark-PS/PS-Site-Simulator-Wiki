# Build 0.43 — site ECM diagnostic trouble codes

5809 (LTP/STP) engines are PSI 32L. Destin (100 ms) engines are Volvo D16 TWD1673GE. The instructor catalog lists each site's DTC list, and an active code changes that engine from that list only.

## PSI 32L source (5809)

https://psiengines.com/wp-content/uploads/2024/12/7610017-4-32L-Diagnostic-Manual.pdf

Revision 4, 9 December 2024. The published DTC chart supplies description, DTC number, SPN and FMI. Each code’s “Conditions for Setting” / fault-description bullets supply the action. Codes whose chart line omitted SPN/FMI (relay 685–687, max-govern 726, CAN3 1647/1649/1653) are still listed; those pairs are not invented.

These DTCs do not appear on the Destin catalog.

## Volvo D16 source (Destin)

The site Volvo fault-code spreadsheet (`Volvo Fault Code Spreadsheet.xls`, Diagnostic Trouble Code List). The sheet is Volvo Confidential and is not copied into the repository. Rows with a J1939 SPN/FMI are catalogued as `gN-vol-{SPN}-{FMI}`. Duplicate SPN+FMI pairs keep the most severe action. Rows without a J1939 SPN are omitted. Marine-only seawater pressure (SPN 520193) and Penta starter-output rows are omitted. Boost pressure labelled “(penta)” stays — it is SPN 106 on the land D16.

The sheet’s condition column is map formulas (`ep_OIL_PRES_LO_MAP`), not numeric pickups. Analog overlays are not invented from those formulas.

Actions come from the sheet’s own fields:

- iDTC suffixes **CLO / CHI / SHUTDOWN / SEVERE**, plus engine-stop switch `IDTC_ENGSTOPSW_NK` (SPN 970 FMI 11) → emergency-gen shutdown and MIL
- suffixes **DERATE / DERCHI / DERMHI** → 05.16, treated as shutdown
- **WrnOn J1939 = 1** → MIL (05.14)
- **WrnOn J1939 = 0** and no critical/derate suffix → stored DTC, no lamp

These DTCs do not appear on the 5809 catalog.

## Engine action when a code is active

Only actions stated in that site's list are applied. Adaptive-learn inhibit is not modeled. Volvo analog pickups are not invented from map formulas.

- **MIL** → easYgen amber warning 05.14.
- **Engine shutdown** / will not start or run → remove driving torque, ignore easYgen speed bias, block restart, and assert command variable **05.13 Red stop lamp**. Loaded monitor **15115 J1939 Red alarm** is Class F / 0 s, so the easYgen trips that generator breaker before the dead engine is motorized. The plant does not open GCB itself.
- **Load limiting / derate** (DTC 186, instructor 05.16) → 05.16 still asserts, but these are emergency generators and cannot run derated. The plant treats any generator derate as a shutdown (torque removed, bias ignored, restart blocked, 05.13 / Class F). No guessed kW cap.
- **CAN Tx/Rx/address** → CAN fault J1939 08.10 plus MIL.

Documented analog pickups overlay the site AnalogManager sources while the code is active:

- DTC 116: coolant 220 °F (104.4 °C) on 07.15
- DTC 217: coolant 230 °F (110 °C) on 07.15
- DTC 520: oil 15 psi (103.4 kPa) on 07.07
- DTC 524: oil 8 psi (55.2 kPa) on 07.07
- DTC 1439: oil temperature 235 °F (112.8 °C) on 07.23

Clearing the code removes the ECM action. Instructor lamp/stall checkboxes still OR with these effects.

There is still no J1939 transport, DM1 frame, or slave-ECM model. DTC 1625 is the manual’s “master received a shutdown request” bit, not a networked slave.

## Parity

Woodward **70.50%**, Beckwith **77.25%**. Unchanged scores: a passing simulator test does not raise a 0.75 item to 1.00.

## Verification

`scripts/test-fault-catalog.ps1` checks Destin lists Volvo SPN 100 FMI 1 and omits PSI DTCs, LTP lists PSI and omits Volvo DTCs, DTC 520/186 shut a running 5809 generator, Volvo oil CLO / coolant DERMHI shut a running Destin generator, instructor 05.16 derate shuts a Destin emergency generator, and an ECM shutdown on a paralleled Destin machine asserts 05.13 / Class F and opens that GCB before motoring.
