# easYgen critical restore and command variables — build 0.18

This build closes the generator-side critical prior-state / emergency-exit path and publishes the engine and busbar command variables that the supplied site manager equations consume. It does not claim complete critical/LS6 parity.

## Critical linked-breaker and prior-state restore

| Path | Generator-side behavior |
|---|---|
| Critical entry | Captures `WasRequested` and `WasBreakerClosed` when critical first becomes active. |
| 4100 = No (site default, generator-side critical) | During emergency the GCB may close. When emergency ends while critical continues, the GCB is opened without unloading. |
| 4100 = Yes (busbar-side critical) | When emergency ends while critical continues, the GCB is restored toward the state captured at critical entry. |
| Dead-bus hold | If opening the GCB would leave the load bus without mains while the tie remains closed, the open is held until the plant main closes. This is cooperative only. |
| 4101 | Existing emergency-interrupt timer for 4100=No when critical starts during emergency is unchanged. |

Linked MCB/GGB open/close sequencing, open- vs closed-transition ownership, GGB fail-to-close/open monitors and the full LS6 transfer remain unfinished. The simulator commands the generator breaker; it does not implement the LS6 critical transfer state machine.

## Engine and application command variables

| Variable | Runtime source | Notes |
|---|---|---|
| 03.06 Engine released | `Requested` | Manual appendix prose for 03.06 is OCR-corrupted (horn-reset text). Modbus name and AnalogManager use match engine release. |
| 03.07 Engine delay expired | `EngineMonitoring` | Delayed engine monitoring (3315) completed. |
| 03.08 Break. delay expired | `EngineMonitoring && Fuel` | Held after monitoring until fuel drops; matches delayed-monitoring window used for GCB release. |
| 04.28 Generator unloading | `Operation.Unloading` | |
| 02.06 / 02.07 / 02.08 | Generator bus vs 5800–5803 | Dead/near-dead bus is not OK. Uses generator rated voltage/frequency (1766 / 1750). |
| 04.24 Syn. GGB active | `TieSynchronizer.Active` on GGB applications | Honest for this site’s L-GGBMCB topology. |
| 04.14 Remote acknowledge | remains false | Site acknowledge path uses DI5 / 12490. |
| 08.34 Linked GGB fail-to-close | remains false | No honest fail path yet; LS6/GGB ownership. |

Existing 04.09 / 04.15 / 04.27 / 04.60 bindings are unchanged. Panel edits were added for 5800–5803 because 02.08 and the synchronizer already consume them.

## Instructor / panel

No new instructor injections. Native menus can edit 5800–5803 together with the existing critical and idle settings that have live consumers. Profiles remain session-local.

## Reference and remaining limits

Primary reference: Woodward B37580 P1 critical mode (pp. 427–434 / recovered edition) and Group 03/02 command-variable tables. Exact firmware comparison remains necessary.

- MCB close after mains return, GGB transitions and open/closed transition mode selection stay LS6-owned.
- 08.34 / 08.35 GGB fail monitors and remote 04.14 are not invented healthy.
- Full unload/transfer across every application mode is incomplete.
- Revision-specific scan timing for restore edges and dead-bus hold needs controller comparison.

See [verification](Verification.md) and [remaining easYgen work](../Easygen-parity-closeout.md). Counts are checks of implemented behavior, not percentages of device parity.
