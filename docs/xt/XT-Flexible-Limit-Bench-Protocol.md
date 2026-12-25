# P2 flexible-limit comparison protocol

Prepared 17 September 2026. **Not yet executed on hardware.** Target: bench easYgen 3500XT P2, application `EG3500XTP2 2.15-0_53419`, matching SID and WTool. This protocol resolves specific open timing/readback questions; it does not certify all flexible-limit or controller behavior.

## Evidence and unresolved distinction

The matching SID names these separate readings:

| SID ID | Name | Servlink handle | Type |
|---|---|---:|---|
| 9274 | 82.25 AM FlexLim 25 source | 3260032058 | IEEE Single |
| 9354 | 82.25 AM Flexible limit 25 | 3243254922 | Boolean8; the AnalogManager Boolean result |
| 11117 | 15.25 Flexible limit 25 | 3243256685 | Boolean8 |
| 10280 | Flexible alarm set 2 - latched | 2219845672 | 32-bit bit field; limit 25 is bit 8 |

Do not mistake 9354's Boolean AnalogManager result for either threshold qualification or retained alarm state. ID 10280 provides an explicit latched comparison: `(value & 0x100) != 0`. Compare it with 11117 through correction and acknowledgement to establish whether the latter is raw qualification or also retained.

P2 manual B37581 revision N, release 2.17-0, PDF pages 634–636 describes flexible limits and says parameter 6646's fallback counter starts at threshold crossing. The older P1 manual gives the same wording. These manuals are not exact firmware 2.15 traces. Destin GEN1/GEN2 limit 31 is named Easygen Reboot Alarm and has 20 ms pickup, 20 ms fallback, Class F, no self acknowledgement. Starting both timers simultaneously and clearing before pickup would eliminate this configured alarm, so equality ordering requires direct evidence. The current model retains post-pickup fallback while this is unresolved.

## Setup and preservation

1. Confirm the selected connection is the physical bench unit and remains disconnected from a live site. Record application identifier, hardware identity, Toolkit version and connection type with the capture.
2. Export an untouched complete settings backup and hash it. Record the current limit 25 settings and its AnalogManager fields. Do not use a site fixture as the physical unit's backup.
3. Establish logging of the four readings above, current alarm indication and monotonic host time. Group reads in one request where possible. Record request and response timestamps; transport latency bounds observation accuracy. Start with 500 ms timing so polling can distinguish cases without assuming millisecond desktop timing.
4. Configure limit 25 for an isolated bench test: Monitoring On, Enabled Always, Overrun, threshold 1, hysteresis 0.1, Class B, self acknowledgement Yes. Use its own source AnalogManager in Constant mode, initially constant 0. These are deliberate test stimuli, not site settings. Leave unrelated managers/settings unchanged. Keep all source selectors/operators preserved in the backup.
5. Change the constant from 0 to 2 as the threshold-crossing stimulus. Use the observed numeric source transition as time zero; a completed Toolkit write is not proof of the exact controller scan time. Return to 0 between runs and verify all relevant targets have cleared or been acknowledged.

## Capture matrix

| Case | Pickup / fallback | Stimulus and required observations |
|---|---|---|
| A | 0.50 s / 1.00 s | Hold source 2 for at least 2 s. Measure qualification and clearing. Clearing near crossing + 1.00 s supports concurrent timers; near qualified pickup + 1.00 s supports post-pickup fallback. Record actual times and uncertainty instead of choosing from these hypotheses in advance. |
| B | 0.50 s / 0.50 s | Hold source 2. Determine whether there is a pulse, retained target, no assertion or another result when deadlines coincide. Then repeat with 0.02 s / 0.02 s only if capture resolution can establish the result. The alarm target may reveal a pulse that polling misses. |
| C | 1.00 s / 0.50 s | Hold source 2. Determine whether fallback can expire before pickup. |
| D | 0.50 s / 1.00 s | Return to 0 before pickup, then cross again. Verify pickup restarts and capture fallback timing from the second crossing. |
| E | 0.50 s / 1.00 s | Return to 0 after pickup but before fallback expiry, then cross again. Observe reset/rearming and both retained and qualified indications. |
| F | 0.50 s / 1.00 s; self acknowledgement No | After pickup, return to 0. Compare 11117 with bit 8 of 10280, the alarm list and explicit manual acknowledgement. Then acknowledge while still above threshold and confirm whether each indication remains asserted. |
| G | 0.50 s / 1.00 s | Disable monitoring during a pending or active interval, then enable it. Record reset/rearm behavior. Source communications loss is a separate case requiring an actual supported external source; disconnecting Toolkit is not loss of a Constant manager's source. |

Capture the complete source/enable timeline, settings for each case, timestamped readings, alarm events and acknowledgement actions. Repeat timing cases sufficiently to separate polling uncertainty from controller behavior. Record unsupported readbacks or failed writes explicitly.

## Restoration and implementation gate

Restore the backed-up changed settings and verify them by a fresh read/export comparison. Preserve the original backup, per-case configuration and traces under a dated bench-reference directory with hashes. No firmware update is part of this protocol.

Use the results to decide timer origin, equal-deadline ordering and group 15 semantics. Update the shared implementation and both site/standalone tests together, preserving applicable site settings. Run `scripts/build.ps1 -Full`, the standalone manager suite and the running-host limit test. A passing synthetic test alone must not close the hardware comparison gap or raise a parity score to 1.00.
