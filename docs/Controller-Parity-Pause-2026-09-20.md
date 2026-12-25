# Controller parity checkpoint — 20 September 2026

Paused at Jacob's request after final verification passed. No verification process remains active. The overall parity objective is unfinished. Build 0.60, local uncommitted work. Preserve unrelated work and do not commit without instruction.

## Latest verification

- Final full regression **passed**, session 97244 exited 0: `artifacts/0.60/full-build-panel-write-ordering.log`. All 25 parallel suites, 21 built-Publix UI lifecycle checks, 11 panel-write ordering checks and pack/UI/clock gates passed. No source changes followed this build. Do not poll this completed session.
- Focused ordering test passed 11 checks against the rebuilt application: `artifacts/0.60/tests/panel-write-ordering-after.log`. Its prior failure is preserved in `panel-write-ordering-before.log` in that folder.
- Previous full run 30078 exited 0: 25 suites, 19 built-UI checks and pack/UI/clock gates. It predates the ordering correction. Previous controller-lifetime and clock-year runs also passed; they do not replace latest verification.

## Completed changes in this work stretch

1. Publix Old G30: hold generator unloading until mains actually closes; reach configured close retry limits with a removed close fuse; use XML-backed underfrequency/overfrequency reset delays, comparator/block ordering, balanced-source current fallback and inclusive overfrequency pickup.
2. Shared XT manager aliases: parameter IDs and documented OEM engine signals resolve to the same definition and timer state. Panel compilation no longer strands engine-protection/counter reads on obsolete names.
3. Toolkit staged year 1713: encode the documented 2000 offset within the matching SID's 1–99 range; unsupported years stay unavailable. Actual-year wire representation remains unchanged and unproven.
4. Publix controller lifetime: retain the XT instance, settings and history across Home/re-entry; restart only the listener. Drain accepted pending writes before replacing a configuration; selecting a different voltage/transfer configuration creates a new controller.
5. Live Publix panel scalar edits: validate through the existing SID/WSET settings path before updating the plant. Invalid or unauthorized edits leave both views unchanged. Successful panel writes remove older queued Toolkit writes for the same parameter under the settings lock, preserve unrelated writes, and permit later Toolkit writes to supersede them.

## Resume priorities and remaining limitations

1. **Disconnected settings ownership.** The panel's shared writer currently uses the active bridge. With no listener it falls back to local profile edits; reconcile this path with the retained controller document. Move document editing into a controller-owned service rather than relying on a disposed listener. Preserve authentication boundaries, numeric/enum validation, queued-write order and configuration replacement behavior. Extend `PublixToolkitLifecycleTests` for listener unavailable/disconnected edits and reconnect readback.
2. **Applied manager state.** The site profile applies live scalar edits, while the shadow controller managers still rebuild on Save Values. Establish one authoritative settings/apply path without silently resetting manager timers on every edit. Verify panel, Toolkit, plant behavior and controller manager readbacks together.
3. **Clock ownership and actions.** Actual/event clock still comes from host time on each meter refresh. Independent staged values and transfers are not implemented. HMI edits individual actual fields directly; Toolkit stages and transfers entire time/date groups. Implement their different interactions around one controller-owned clock. The complete evidence, IDs, wire widths, year discrepancy, access/lifecycle questions and required tests are in `Xt-Clock-Acceptance.md`. Do not invent Toolkit clock authorization, invalid-date normalization, refresh/reboot retention or time-zone behavior.
4. **Physical/menu parity.** Complete the remaining photographed editing/cursor/display behavior, brightness, apply/reboot/address actions, PID trim, alignment/System Update and physical-controller comparison protocols. Bench readings and alarms must not become installed-site defaults.
5. **Toolkit gaps.** Fresh desktop diagnostic trace after the fixes; AnalogManager structure encoding on the vendor-free live bridge; evidence-backed firmware/HMI/OS build strings; flexible-limit physical tests. The Woodward.Sid working-copy host remains a separate path, not proof of full live-bridge equivalence.
6. **G30/site behavior.** Independent VT/CT signal availability, overfrequency source selection, other protection timers/group transitions, PLC sequence evidence and physical timing remain unresolved. CD sets and later dated site corrections govern installed behavior.
7. **Standalone firmware.** Existing original-firmware work is bounded PPC leaf execution/resource analysis, not controller boot. OS/BSP, board/peripheral mapping and a complete device lifecycle remain missing. Jacob has no known full OS/BSP image or flash backup. Any XT is acceptable as an initial target, but similar boards do not prove interchangeable firmware.

## Evidence and commands

- `scripts/build.ps1 -Full` is required after controller/protection/transfer changes. The two listener-using tests run serially after parallel suites to avoid port contention.
- `scripts/emulator/tests/test-publix-toolkit-lifecycle.ps1`: actual packaged UI, pending Toolkit write, Home/re-entry, panel scalar edits, invalid/access rejection, queued older-write refresh and configuration replacement.
- `scripts/emulator/tests/test-xt-panel-write-ordering.ps1`: older/same-ID supersession, unrelated queue preservation, later Toolkit write and denied-panel behavior.
- `scripts/emulator/tests/test-xt-toolkit-live.ps1`: 79 checks at the prior focused checkpoint; rerun if its paths change.
- `scripts/emulator/xt/verify_xt_clock_definition.py`: 84 comparisons against original SID. `scripts/emulator/settings/probe-xt-clock-readback.ps1` is a diagnostic probe, not a parity test.
- `scripts/emulator/data-tools/verify_g30_frequency_settings.py`: 60 comparisons against original G30 XML. Neither definition audit establishes physical equivalence.
- Full historical evidence and earlier firmware/settings work: `Controller-Parity-Handoff.md`. Current repair narrative: `Repairs-0.60.md`.

Parity scores remain Woodward **70.50/100** and Beckwith **77.25/100**. These are weighted evidence coverage, not percent of engineering effort or firmware completion. No 100% parity claim is justified. Jacob's physical/release retest remains required before an internal release.
