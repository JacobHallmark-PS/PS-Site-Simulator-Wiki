# XT live settings application — evidence and acceptance

Reviewed 27 September 2026. This records an unresolved runtime defect, not implemented parity.

## Scalar-apply state preservation implemented

Latest verification supersedes the pending notes below: the rebuilt application passed **39 scalar-state checks**, including the previously failing cached synchronizer-limit test and retained synchronizer identity (`artifacts/0.60/tests/scalar-sync-after.log`, session 98576 exited 0). The corrected source also passed 10 synchronization tests (`tests/sync-limits-refresh.log`, session 40745 exited 0). Earlier full session 24161 passed, but the combined full run is now session 99231 (`artifacts/0.60/full-build-scalar-sync-refresh.log`) and remains active. No full-pass claim for the cached-limit correction yet.

Follow-up validation: the expanded suite passed 36 checks, rejecting changed logic, analog, limit and alarm definitions without partially updating the running parameter dictionary (`tests/scalar-state-definition-guards.log`). A further test found cached synchronizer limits stayed stale on the new parameter-only path (`tests/scalar-sync-before.log`, failed at the cached-limit assertion). Source now refreshes `SyncLimits` in place after a successful parameter-only apply, preserving the synchronizer instance. This correction still needs rebuilding and verification after full session 24161 finishes; that active run compiled the earlier implementation and must not be cited as validating this correction. The expanded suite now includes the cached-limit case.

`XtManagerBench.TryApplyParameterValues` compiles a candidate from the working copy and compares complete logic, analog, flexible-limit and alarm definitions. If all are identical, it replaces only the parameter-value dictionary on the existing engine. `ApplyWorkingCopy` uses this path before rebuilding, preserving manager memory, alarm objects, process bindings and elapsed time. A changed behavior definition still falls back to the existing rebuild path; state preservation for those edits and immediate application before Save Values remain unresolved.

The focused suite `scripts/emulator/tests/test-xt-scalar-state.ps1` passed 20 checks at both an in-progress pickup (600 ms into 1250 ms) and an already asserted output (1500 ms). The scalar changes without shifting pickup or producing the reproduced transient. Log: `artifacts/0.60/tests/scalar-state-after.log`, session 19964 exited 0. Full run 24161 is active (`artifacts/0.60/full-build-scalar-state-preservation.log`). The focused test was added to future full builds after this invocation started and passed separately against its binaries.

## Authoritative behavior

Woodward B37580, printed/PDF page 129, Configuration and Rebooting (`references/manuals/woodward-37998-current.pdf.txt`, around line 4971), states that configuration/parameter changes take effect immediately and advises allowing about 20 seconds for internal saving before reboot or power removal. Runtime application and durable retention are therefore distinct requirements. Respect any parameter-specific reboot/apply instruction; do not infer that every communication-address change has identical behavior.

## Reproduced mismatch

`scripts/emulator/settings/probe-xt-scalar-apply.ps1` loads the original matching SID/WSET and the built application, without opening a listener or contacting hardware. Log: `artifacts/0.60/tests/scalar-apply-probe.log`.

- Parameter 3316 starts at 300. The controller accepts staging 301, but `Managers.ParameterNumber(3316)` still returns 300.
- Only `ApplyWorkingCopy()` updates the running manager model to 301.
- That apply replaces the entire manager instance. `XtControllerRuntime.ApplyWorkingCopy` documents that manager delay/ramp memory restarts, although it preserves elapsed clock and selected inputs.
- Extended reproduction configures unrelated manager 7794 with forced-true inputs and a 1.25-second pickup, then advances 1.5 seconds. Its output is true before applying the unrelated 3316 edit, false immediately after `ApplyWorkingCopy`, and true again after the next millisecond. Thus the rebuild causes an observable transient on an unchanged manager; preserving only the elapsed clock is insufficient. This fixture changes only an in-memory copy of the original WSET.

The new disconnected-edit repair addresses document consistency only. It does not correct this runtime application mismatch. The probe is diagnostic; successful execution is not a parity pass.

## Required implementation

### Measured application cost

The extended `scripts/emulator/settings/probe-xt-scalar-apply.ps1` records stopwatch timings in `artifacts/0.60/tests/scalar-apply-cost.log`. On this Windows host while full regression was active, first scalar staging took 1728 ms, ApplyWorkingCopy took 1067 ms, and three unchanged-definition compile/compare/apply calls took 494, 427 and 514 ms. Unchanged snapshots measured 0 ms at stopwatch millisecond resolution; this is not evidence that changed-document serialization is free. These are diagnostic observations under load, not hardware timing or a benchmark guarantee.

Consequences for the next implementation: do not call the full-profile apply path from every write acknowledgment or 1 ms scan. Prepare reusable bindings outside the communications request path; avoid constructing a second identical scalar binding table for the first panel edit. Track validated changed parameters and their compiled dependencies, or prepare a versioned candidate outside the running scan and publish it atomically without overwriting a newer edit. Test edit bursts, pending-write order, short acknowledgment latency, and manager-state continuity together. The first-stage cost also needs review in the shared editor introduced for disconnected edits.

1. Validate an edit completely before changing either stored values or applied behavior; rejected writes must preserve both state and pending-write order.
2. Apply ordinary live scalar parameters on the appropriate next controller scan without requiring a Save Values command. Both panel and Toolkit must use this path; packet acknowledgment alone is insufficient evidence.
3. Update every affected compiled representation. `ProfileCompiler` copies values into the parameter dictionary and also embeds flexible-limit and alarm values into separate definitions. Updating only `Program.Parameters` would leave thresholds, enable selectors, delays or classes stale.
4. Preserve unrelated timer/ramp/filter memory and alarm targets. Do not rebuild every manager on a scalar edit. Establish the documented or physical behavior for state affected by the changed parameter; unknown state-transition semantics must remain explicit.
5. Treat Save Values/durable retention separately from live application. The manual's approximate 20-second guidance does not by itself establish an exact flash scheduler, crash-atomic save algorithm or Save Values packet semantics.
6. Retain SID/WSET permissions, types and firmware matching. Cover direct standalone settings, live Toolkit writes, connected/disconnected panel edits and reconnect/replacement of the working document.

## Required checks

- An accepted scalar edit changes the standalone controller's readback and behavior before Save Values; an invalid or unauthorized edit changes neither.
- A timing parameter changes the appropriate behavior without restarting unrelated manager timers. Cover an edit while a different manager is partway through pickup/dropout or a ramp.
- Flexible-limit pickup/enable/delay and free-alarm settings reach their compiled definitions. Verify existing targets and unrelated alarm histories survive the edit.
- Both directions of panel/Toolkit write ordering remain correct, including queued writes, disconnect/reconnect and a replaced settings document.
- Full controller/protection regression, followed by a controlled physical before/write/behavior trace. Automated tests alone do not justify a higher parity score.
