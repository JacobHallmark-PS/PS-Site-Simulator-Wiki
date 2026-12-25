# Build 0.42 — instructor fault catalog

The installed devices already detected more than the eight mechanical checkboxes in the instructor rail. This build makes those detections injectable from one catalog, without inventing ECU codes the site files do not contain.

## What is available

Conditions → **Fault catalog** and the instructor **Faults** expander now list every input and detection the loaded plant can actually raise:

- Utility loss, undervoltage, overvoltage, under/overfrequency, asymmetry, reverse rotation, vector shift and df/dt. Electrical presets read the loaded easYgen mains pickups (2004/2054/1904/1954/2854/2904/2954/3004) rather than guessed numbers.
- Generator electrical stages on each easYgen (OV/UV/OF/UF/OC, ground CT, asymmetry, rotation).
- Engine plant faults already modeled (start, stall, stop, e-stop, coolant, charger, rupture basin, speed/battery loss, gas train, GCB/GGB/MCB fail).
- Every easYgen DI 1–12 and AI wire-break, using the configured input names.
- Every LS-6 DI 1–12. Wired terminals (ATS Mode, 52-GT Aux B, 52-M Aux B) still come from site wiring until an override is applied.
- Beckwith IN3 and instructor force of the unwired INs plus VIN1–VIN3. IN1/IN2 remain the breaker auxiliaries unless forced.

## J1939 / ECM

The catalog follows the selected closed-transition scheme, because the two sites have different engines:

- **100 ms CTT** (Destin 1362) — Volvo D16 TWD1673GE T4F diesel
- **LTP / STP** (Walmart 5809) — PSI 32L natural-gas

The easYgen does not implement a Volvo or PSI DM1 encyclopedia. It monitors Woodward command variables and the AnalogManager SPNs that ECU actually publishes. Individual SPN/FMI pairs are **not** in either CD set, as-left file or a recovered ECU log, so they are not invented.

**Shared lamps and timeouts** (healthy = false): 05.13 red stop, 05.14 amber warning, 05.22 protect, 05.16 derating, 08.10 CAN fault, 08.37 ECU timeout, 08.38–08.40 device timeouts, 08.77 AVR timeout.

**Shared AnalogManager SPNs** both compiled programs read and both ECUs publish (default unavailable): 07.06 / 98 oil level, 07.07 / 100 oil pressure, 07.15 / 110 coolant temperature, 07.23 / 175 oil temperature, 07.30 / 513 torque.

**Destin Volvo D16 only:** 05.23 emission, 05.18–05.20 cylinder-temp, 07.04 / 94 fuel delivery pressure, 07.16 / 111 coolant level, 07.21 / 173 exhaust temperature, 07.26 / 183 diesel fuel rate, 09.08 / 1761 DEF level, 09.09 / 3031 DEF temperature.

**5809 PSI 32L only:** gas-train instructor faults (ignition, gas valve stuck). As-left 3321 remains **Diesel** on the NATGAS ECC; that is a settings fact, not engine identity. The 5809 compiled AnalogManager still references leftover VolvoT4F DEF sources 09.08 / 09.09. Those are not catalogued: the installed engines are PSI 32L and have no DEF tank. Evidence that would add a PSI (or Volvo) DM1 list: an EMS fault-code list used at that site, or a captured DM1 log from the installed ECU.

There is still no J1939 transport, message timing or stale-frame model.

## Parity

Woodward **70.50%**, Beckwith **77.25%**. Scores are unchanged: a passing simulator test does not raise a 0.75 item to 1.00, and this is still not a CANopen/J1939 stack.

## Verification

`--verify-ui` injects `g1-amber` and checks 05.14. `scripts/test-fault-catalog.ps1` covers catalog membership, lamp/timeout binding, unavailable analogs, utility UV, DI overrides and legacy `SetFault` keys.
