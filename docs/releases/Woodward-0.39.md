# Woodward build 0.39

Software can close remaining 0.50 items to 0.75. It cannot reach 100% until physical-controller or OEM-trace comparison is recorded, and it still has no CANopen/Modbus/Ethernet stack or pixel-level OEM display match.

## Transfer scheme, profile, and lamp move together

The instructor 100 ms CTT / LTP / STP control loads matching as-left files and the matching Beckwith profile.

**LTP** applies Walmart 5809 (project 102181) as-left G1/G2/LS6, 5809 site wiring, 10" Red Lion Graphite HMI identity, IN3 on, IN11 off, IN12 off, jumper PR-TB3/PR-TB4, and live Beckwith **P1**. 50ABC is 9.00 A secondary / 0.10 s definite time. 51ABC is 5.00 A, IEEE Extremely Inverse, TD 0.80. That TD is used as tested on May 12 2026 (about 7.617 s at 2× pickup); Destin P3 keeps the OEM IEEE ÷5 scale for TD 18.

**STP** keeps the 5809 plant and selects **P2 / IN11**, jumper PR-TB2/PR-TB1, amber lamp. The as-left P2 50/51 pickups remain 0.10 A. STP is not long-term parallel and does not arm the Destin 100 ms watchdog.

**100 ms CTT** restores Destin 1362 (project 102850) AL files, Destin wiring, Destin HMI/RP panels, IN12 on, jumper PR-TB1/PR-TB3, and live **P3**.

Mode lamp: P1 green, P2 amber, P3 red. Exclusive jumpers are required; an IN3 test override stacked on another scheme is reported as illegal.

G1 and G2 DI11 are independent `LowCoolantNc` contacts (healthy closed). Opening either circuit exercises that generator’s Class F low-coolant path. easYgen 05.13 follows the instructor J1939 ECU red stop lamp (healthy false).

LS-6 CBB on 5809 remains 5% voltage, ±7°, 3 s dwell, 80 ms travel, 0.5 s close pulse, 60 s sync timeout.

The 5809 operator HMI is a **10" Red Lion Graphite**. Its pages match the Destin EBPro replica already in the trainer, so that layout is reused. Destin door hardware remains the Weintek/Maple 9.7" cMT3092X. The G10 `.cd31` stays a package artifact, not the installed 5809 panel.

Destin remains the startup plant. Removing the LTP jumper while already paralleled on Destin files still arms the 100 ms watchdog without swapping plants.

## Parity progress

**Woodward parity progress: 70.50%.** No item is raised above 0.75.

Executable: `artifacts/0.39/PS-Site-Simulator.exe`  
SHA-256: `121EE1B0006190CD51C2F4CCADAE69CE4E97800D6936C078D55C8BE4F145EF55`
