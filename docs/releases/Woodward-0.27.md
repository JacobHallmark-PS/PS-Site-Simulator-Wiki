# Woodward runtime - build 0.27

This release extends the LS6 runtime and its RP-3000XT interface. It does not establish full Woodward device parity.

## Executed alarm paths

All 16 imported LS6 free alarms and 40 flexible-limit definitions are now evaluated. Monitoring, enable expressions, manager delays, alarm pickup delays, hysteresis, fallback, self-acknowledgment and alarm class feed the device alarm state. Missing source values remain unresolved; losing a source does not erase a previously latched target.

The RP alarm list displays actual LS6 targets. Class A produces a message without centralized alarm indication or horn; Control produces no alarm-list entry. Native acknowledgment marks an active alarm seen and clears a corrected target. Instructor switchgear reset separately rearms pickup timers, retaining physical faults.

For the existing dual-breaker model, Class D opens and blocks CBA (52-M), and Class F opens and blocks CBB (52-GT). Classes C/E are recognized and block close requests, but their complete power-unloading circuits remain unfinished.

## Selector sequence

The imported System Isolate expression (88.04 → 16.04) now requests generator transfer through the existing synchronization and breaker sequence. No instructor curtailment click is required. In the shipped profile, SCS ONLINE asserts this expression; MSS ISOLATE alone with SCS AUTO does not. This follows the expression rather than inferring behavior from a placard.

The request holds generator supply while utility is healthy. Releasing it starts utility qualification and synchronized return. Reasserting it during qualification or before main closure cancels that return. Withdrawing it before transfer cancels the pending transfer and begins cooldown.

The overall site sequence, qualification/cooldown constants and some physical interlocks remain plant-level behavior. This change does not yet replace all of them with LS6 device logic.

## Native configuration

RP/LS6 free-alarm Delay and Self acknowledge parameters can be edited at their configured write level. Commit updates the active alarm definition and parameter value. Delay validation follows B37914: 0.02–99999.99 seconds, hundredth-second resolution. Other LS6 parameters retain their existing edit restrictions.

## References

- references/manuals/ls6-37914.txt and .pdf: alarm display/acknowledgment (section 4), free alarms (parameter 8236 and associated table), alarm classes (§9.6.4).
- references/analysis/walmart-text/FPL_LS6-BW_100ms ATS Test Procedure 01302025.docx.txt: transfer to isolated generation and return.
- Shipped AAS drawing 200V-A0029058, E114/E117: breaker output circuits and selector inputs.
- data/walmart-1362/logic-program.json: LS6 15.xx/16.xx, 88.04 and related manager expressions.

## Verification and open work

Tests cover selector-driven synchronized transfer and qualified return, alarm pickup/reset/unknown input, an additional flexible limit beyond the load-shed pair, Class A/Control indication, Class D main trip, native settings access/validation, and native versus instructor reset behavior. Existing load-shed, synchronization, protection and panel regressions remain required.

Open Woodward work includes complete LS6 relay/ATS ownership and source qualification; full unloading application coverage; remaining protection and input sources; communications and stale-data behavior; configuration persistence; easYgen functions listed in Easygen-parity-closeout.md; and exact P1/P2 firmware comparison against controller traces. Passing tests are not a device-parity percentage.

## LS6 unloading follow-up

Class C (CBA) and Class E (CBB) now execute opening sequences instead of only inhibiting closure. B37914 sections 4.4.2.2.4 and 4.5.3.3/4.5.3.6 supply the rules: skip unloading outside Parallel mode or when the other breaker is open; otherwise wait for measured power below the configured trip level. Parameters 1752/1748 supply the ratings, 8819/3125 the percentages, and 8835/3123 the timeout. Timeout opens the breaker and produces 08.36/08.46 using the configured class, enable and acknowledgment settings. Class D/F supersede unloading immediately.

During permitted parallel unloading, each connected easYgen retains its own ramp and speed regulator. CBA unloading requests the site demand from generators; CBB unloading requests zero generator active power. Instructor reset restarts the sequence timers without clearing the physical fault. Native acknowledgment retains present targets.

Validation covers trip boundary, reverse flow near zero, timeout, acknowledgment and retry, immediate-trip priority, nonparallel/open-peer cases, and Class C/E assignment. Door/selector regression checks also pass.

Remaining: complete LS6 source qualification and LM open/close ownership, single-breaker application modes, network arbitration, and measured controller traces for the unloading dynamics. An unknown transition selection is retained as unknown and does not grant an unloading operation. These changes do not establish full Woodward parity.
