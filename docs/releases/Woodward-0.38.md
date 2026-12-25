# Woodward build 0.38

Software can close remaining 0.50 items to 0.75. It cannot reach 100% until physical-controller or OEM-trace comparison is recorded, and it still has no CANopen/Modbus/Ethernet stack or pixel-level OEM display match.

## Transfer scheme selects the plant

The instructor 100 ms CTT / LTP control now loads the matching as-left plant instead of only changing overlap and labels.

**LTP** applies Walmart 5809 (project 102181) as-left G1/G2/LS6, 5809 site wiring, IN3 on and IN12 off. Ratings become 650 kW / 1300 kW LS-6 with 0.12 s response. Flag 3 is live: SCS Online and MSS Baseload select import setpoint 2. Both generators’ DI11 low-coolant N.C. contacts default healthy until the as-built senders are confirmed. 5809 AUTO is LogicsManager Flag 31 (Relay 4 / 13.04, 10 s on-delay) rather than Destin’s forced-true Flag 31; AnalogManager One Shot now evaluates so Flag 17 does not leave AUTO unresolved. LS-6 CBB dwell on 5809 is 3 s with a ±7° window, so LTP close takes longer than Destin’s 100 ms CTT overlap.

**100 ms CTT** restores Destin 1362 (project 102850) AL files, Destin wiring, IN3 off and IN12 on. Ratings return to 625 kW / 1250 kW LS-6 with 0.09 s response.

Beckwith **protection setpoints stay on Destin CSV P3**. Destin P1 is named LTP but 50ABC/51ABC pickup is 0.10 A with 0 s delay (USER2 “LTP- no coordination”); using it as the live profile trips on store load. The mode lamp follows the jumper (green LTP / red 100 ms). Import the 5809 `.sup` before live-switching to P1.

The easYgen, LS-6 and RP-3000XT panels, as-left settings grid, jumper text and ratings follow the selected site. Switching restarts the exercise. Destin remains the startup plant.

STP is not implemented. The 5809 HMI `.cd31` and Beckwith `.sup` are not loaded; Beckwith still uses the Destin CSV profiles P1 (LTP) and P3 (100 ms). Removing the LTP jumper while already paralleled on Destin files still arms the 100 ms watchdog without swapping plants.

## Parity progress

**Woodward parity progress: 70.50%.** Transfer-scheme and cross-site evidence now describe the 5809/Destin swap. No item is raised above 0.75.

Executable: `artifacts/0.38/PS-Site-Simulator.exe`  
SHA-256: `713F7819EB99A3B3553F174428BDA14EC4E02DEB8221423C6006BE454256B122`
