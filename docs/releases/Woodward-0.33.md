# Woodward build 0.33

## Startup repair

The `--verify-ui` path completed its UI checks and then indexed a missing optional output argument. That generated `startup-error.txt` even though normal interactive startup could remain running. The report filename is now optional, and invoking verification with only `--verify-ui` exits successfully. Normal startup is also exercised with the real-time clock running.

## Member-specific communication faults

- Instructor controls select an `EasygenLayer1`, `LsxLayer1`, `GcLayer3`, or `LsxLayer3` member and its device number.
- CAN, Ethernet A, Ethernet B, and Ethernet C availability can be changed for that member without taking the whole interface down.
- The selected member receives `Unit available`, `Only NW ...`, or `Unit not recognized` independently from healthy peers.
- A selected-member loss on the configured load-share interface reaches native LS6 communication conditions 08.41, 08.42, 08.51, or 08.52.
- Selected-member controls are validated and preserved by scenario save/load through `SimulationOptions`.
- LSx device numbers begin at the loaded local node ID and remain deterministic for additional simulated LSx members.

## Verification

The LS6 suite now contains 48 checks, including a two-easYgen network where easYgen 1 remains available while easYgen 2 loses CAN data and asserts 08.51. The front-panel suite retains 35 checks. UI verification is run both without an output filename and through the normal launch/live-clock path.

## Parity progress

**Woodward parity progress: 66.25%.** The total is unchanged because CAN/Ethernet supervision was already at the highest evidence level available without comparison to physical equipment or an authoritative captured network trace. The new behavior strengthens that capability without changing its rubric level.

## Remaining

The simulator models the effect of a selected member's data loss but does not emit or consume real CANopen or Ethernet frames. Multiple simultaneous remote-member path faults are not yet represented as a list. Physical trace comparison, generic site wiring import, RP-3000XT appliance behavior, nonvolatile controller storage, and exact display comparison remain open.
