# Woodward build 0.32

## Implemented

- LS6 Layer 1 and Layer 3 diagnostic pages now create an individual record for every learned or currently visible easYgen, GC, and LSx member.
- The local LSx row uses parameter 8950 as its displayed device number; the Walmart profile therefore identifies it as `LSx 33`.
- Member state follows the manual's priority: `Unit not recognized`, `Add device`, the applicable `Only NW ...` condition, then `Not installed`. Healthy recognized members show `Unit available`.
- The Windows front panel now draws the diagnostic indicator beside each member: green for available, yellow for an added member or partial redundant path, red for unrecognized, and black for not installed.
- Partial redundant-path states twinkle yellow/black at a 500 ms cadence. Loss of all selected paths for the local LSx twinkles red/black.
- System Update and update-required states remain visible during constellation teach-in and identity changes.
- A versioned parity ledger assigns fixed weights to settings, I/O, behavior, protection, panels, and validation. Its script validates that weights total 100 and that only the documented evidence levels are used. The normal application build checks that its release and ledger versions match.

## References

- `references/manuals/ls6-37914.txt`, multi-unit diagnostic state text, state priority, LED colors, and twinkling behavior.
- `data/walmart-1362/logic-program.json`, parameters 8950, 8990, 9924–9926, 9950–9953 and communication monitoring settings.
- `data/walmart-1362/ls6-panel-source.json`, LS-612XT-P1 2.11 firmware identity.

## Verification

The focused front-panel suite contains 35 checks. It verifies the loaded LSx node identity, healthy green state, partial-path yellow/twinkling state, total selected-path red/twinkling state, interface details, System Update behavior, P1/P2 menu behavior, access control and live settings application. The complete build also runs the LS6 runtime and all generator, synchronization, cabinet, protection and electrical-model suites.

## Parity progress

**Woodward parity progress: 66.25%.** See [Woodward-parity-score.md](../Woodward-parity-score.md) for the fixed rubric and area totals. This is a strict evidence score: settings-driven behavior with automated tests earns at most 75% of its weight until it has been compared with the applicable real controller or an authoritative trace.

## Remaining

Communication member identity is deterministic from learned counts and the local LSx node ID; the simulator still does not exchange actual CANopen or Ethernet frames or assign independent path failures to arbitrary remote members. Complete RP-3000XT appliance behavior, cross-site wiring import, nonvolatile parameter persistence, physical-controller timing comparison, and pixel-level P1/P2/LS6 display comparison remain open. Breaker coordination retains study-derived assumptions where trip-unit records were unavailable.
