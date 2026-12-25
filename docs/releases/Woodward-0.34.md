# Woodward build 0.34

## Site wiring as a loaded definition

LS6 discrete terminals, CBA/CBB Aux B replies, IKD module inputs, easYgen discrete/analog plant feeds, and Beckwith Aux A labels now come from `data/walmart-1362/site-wiring.json` instead of Walmart-specific index literals. The installed Walmart map is unchanged: LS6 DI1 is ATS Mode, DI5 is 52-GT Aux B, DI8 is 52-M Aux B, GEN1 AI2 is the fuel sender, and GEN2 DI11 is the rupture basin.

Controller application overlays remain firmware behavior. L-GGBMCB still receives the linked main through LS6 rather than the drawing's DI7 loop, and GCB/GGB fixed-reply terminals still follow parameter 3444.

## Portability checks

- Remounting LS6 ATS Mode and breaker replies moves those contacts off the original E117 terminals.
- Remounting the rupture-basin contact onto GEN1, and removing the GEN1 fuel map, changes generator I/O without editing controller settings.

The LS6 suite now contains 49 checks. The front-panel suite contains 36 checks. Generator I/O includes the remount case.

## Startup verification

`--verify-ui` remains valid with no report filename. `--verify-clock` shows the window with the real-time clock running and requires at least one tick before exit. The full build runs both.

## Parity progress

**Woodward parity progress: 67.75%.** Site-wiring execution raises supported-site portability from 0.50 to 0.75 and cross-site validation from 0.25 to 0.50. A second complete site profile is still required before cross-site validation can reach 0.75. Physical-controller comparison is still required for any 1.00 score.

## Remaining

Cabinet elevations, HMI macros, and WW01 Ext DI encoding remain this site's door hardware. External CANopen/Modbus/Ethernet transport, RP-3000XT appliance behavior, breaker-trip values that were inferred from the study, pixel-level display comparison, and recorded controller traces are still open.

Executable: `artifacts/0.34/PS-Site-Simulator.exe`  
SHA-256: `713170885F15D756D968CBE651521493FA233FC1ACF1383F448216758CCF5F3D`
