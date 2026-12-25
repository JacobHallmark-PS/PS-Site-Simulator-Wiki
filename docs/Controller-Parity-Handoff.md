# Controller parity handoff

Updated 21 December 2026, build **0.71_exp**. See `docs/releases/Release-0.71-exp.md` for the `0.71_exp` release record (Control Room Rail UI across all five packs, synchroscope icon/splash, always-ready HLE framebuffers, Edged ORD live Comms, 34.5 kV MV section, scope-filtered Equipment/Instructor Console, and DA70 NGRL Remote Monitoring). Woodward **70.50%**, Beckwith **79.75%**.

## 0.63-exp generator workspace

The Walmart easYgen page is an equipment workspace around the existing faceplate: GCC selector (OFF / AUTO / ENGINE RUN), mutually exclusive breaker lamps, and inspector, measurement, communications and event readings taken from the plant. The application chrome, instructor console and other pages stay. Protection pickups and transfer timers are unchanged. Scores stay 70.50 and 77.25. Record: `docs/releases/Ui-0.63-exp.md`.

## 0.62-exp captured easYgen startup test

Experimental build. Publix and Walmart easYgen sessions boot the captured ROM that matches their OS. Both copy the captured NVRAM boot line and then wait on the PSC register at `0x800115d4`, which reads zero. The kernel is not entered. The panel remains the 0.61 replica, the application is not placed, and the settings file is not applied inside the CPU. Scores stay 70.50 and 77.25. Repair record: `docs/releases/Repairs-0.62-exp.md`.

## 0.61 captured OS per device

Publix easYgen `EG3500XTP2 2.15-0_53419` boots the 8440-2088 OS 1.10-5 / 48186 with application `EG3500XTP2.out`. Walmart easYgen `EG3500XTP1 2.15-0_53422` boots the 8440-2085 OS 1.10-4 / 43344. That OS file is byte-identical before and after the bench P1 update from 1.16 to 2.17, and the 2.15 package contains no `vxWorks` image. The application for 2.15 is the `EG3500XTP1.out` payload in `EG3500XTP1_2.15-0_53422_usb.scp`. The site settings file for the open device is recorded with the pair and is not yet applied inside the kernel. LS-6 `LS612XTP1 2.11-0_51650`, Beckwith, and Publix Old G30 firmware 5.90 do not receive an easYgen kernel. The P1 boot ROM from `artifacts/xt-research/bootloaders/P1-43344` and the P2 boot ROM from `artifacts/xt-research/bootloaders/P2-48186` are the images the 0.62-exp startup test runs. The settings file is recorded and not applied inside the CPU. Scores stay 70.50 and 77.25. Repair record: `docs/releases/Repairs-0.61.md`.

## Current verification and next action

Live-apply cost investigation: `tests/scalar-apply-cost.log` measured first scalar staging at 1728 ms, ApplyWorkingCopy at 1067 ms and three profile compile/compare/apply calls at 494/427/514 ms under regression load. Immediate application must not simply invoke full-profile compilation inside every acknowledgment or 1 ms scan. The acceptance document now records reusable binding preparation, changed-parameter dependency tracking/versioned publication, and required burst/latency/state tests. The probe confirms the earlier unrelated-manager transient is fixed on the unchanged-definition path. No new runtime behavior was changed in this investigation; full session 99231 remains the active combined verification.

Latest scalar-apply review: 36 focused checks passed, including changed-definition rejection with no partial parameter update. A new 5700 test then reproduced stale cached synchronizer voltage limits on the parameter-only path (`artifacts/0.60/tests/scalar-sync-before.log`). `SyncLimits.Refresh` and the runtime apply call are corrected in source, but **not rebuilt or verified yet**. Session 24161 has since finished successfully; rebuilt verification is now tracked in the current-run paragraph below. Immediate live application and changed-definition state preservation remain unresolved.

The extended scalar-apply probe now also proves an unrelated manager-output transient: delayed manager 7794 is true before applying a 3316 scalar edit, false immediately after rebuilding, then true on the next millisecond. `artifacts/0.60/tests/scalar-apply-probe.log` contains the successful final probe output. The first rerun was blocked by the regression's shared test-executable lock; it was rerun only after session 35957 completed. Next repair must preserve unchanged manager state while applying accepted live settings; no such runtime repair has landed yet.

Next live-settings evidence: B37580 page 129 explicitly separates immediate application from internal saving (about 20 seconds before power removal). The built probe `scripts/emulator/settings/probe-xt-scalar-apply.ps1` reproduced 3316 accepted at 301 while running managers remained at 300; only ApplyWorkingCopy changed it, replacing the manager instance. `docs/xt/Xt-Live-Settings-Acceptance.md` records the source, reproducible log, compiled-definition dependencies and required state-preservation tests. Do not fix this solely by updating the parameter dictionary: flexible-limit/alarm definitions contain copied values. No live-apply runtime change has been made during this investigation.

**Current full regression: session 99231**, log `artifacts/0.60/full-build-scalar-sync-refresh.log`. Poll this live handle; do not duplicate the build. Earlier session 24161 exited 0 (25 suites, 27 UI lifecycle checks, 11 ordering checks and pack/UI/clock gates), but predates the cached synchronizer-limit correction. Targeted synchronization session 40745 passed all 10 tests on the corrected source (`tests/sync-limits-refresh.log`). The expanded scalar suite passed 39 checks against the rebuilt application (session 98576 exited 0; `tests/scalar-sync-after.log`), including cached-limit update and retained synchronizer identity. Immediate live application and preservation across changed behavior definitions remain open.

The current source includes underfrequency reset/current-fallback behavior, overfrequency reset/equality behavior, and shared XT manager aliases. The rebuilt whole-pack verifier passed (`tests/verify-g30-overfrequency-boundary.txt`). The isolated G30 suite passed 15 checks and is now included in `-Full`. It checks all three enabled overfrequency elements below pickup, before/at pickup delay and before/at reset delay.

Other completed evidence:
- 26 shared logic tests, including original-firmware trace replays and alias state/timing.
- 588 standalone manager checks and 58 Toolkit bridge checks against the alias-corrected executable (`tests/manager-alias-review.log`, `tests/toolkit-alias-review.log`).
- 30 firmware-research unittests; bounded package/link/probe/resource coverage, not controller boot.
- 60 direct original-XML comparisons using `scripts/emulator/data-tools/verify_g30_frequency_settings.py`; frequency configuration only.

Prior completed full runs: manager-alias session 7400 and underfrequency-fallback session 10266 each passed their 24 suites plus pack/UI/clock gates. They predate the final overfrequency correction. Earlier session 40857 failed a front-panel identity join; that test was repaired and passed. All those sessions are terminal. Do not poll 10266, 7400, 1831, 69580, 40857, 86067, 99692 or 6414 again.

Continue the unresolved items below. Clock/date evidence and implementation acceptance are collected in `docs/xt/Xt-Clock-Acceptance.md`, including the matching SID's year-range discrepancy and missing clock-item security rules. No controller clock-write behavior has been implemented or physically verified.

Clock investigation preceding the year correction: `scripts/emulator/xt/verify_xt_clock_definition.py` passes 84 original-SID comparisons. `XtManagerReadback.ProcessInteger` incorrectly aliases staged fields to actual clock components and returns a full calendar year for staged 1713 despite its SID range 1–99. The acceptance document now records these concrete defects and distinguishes actual-year representation, which remains unproven. Next implementation must separate owned staging from actual/event time, retaining unresolved authorization and lifecycle behavior explicitly.

The built-runtime probe `scripts/emulator/settings/probe-xt-clock-readback.ps1` reproduced the staged-year validation failure (log `artifacts/0.60/tests/clock-readback-probe.log`). Manual page 176 explicitly distinguishes direct individual HMI clock edits from Toolkit whole-group staging/transfer; the acceptance criteria now preserve that distinction. Rechecked IMG_1744 confirms two-digit HMI year 26, without proving Toolkit actual-year wire representation.

Latest implementation: staged 1713 now returns calendar year minus 2000 within the matching SID's supported 2001–2099 interval; unsupported years return unavailable. Actual 1695 remains unchanged. New Toolkit tests cover 1999/2000/2001/2026/2099/2100 and failed against the prior binary (`tests/clock-year-before.log`). Rebuilt probe confirms 1713=26 and accepted SID validation (`tests/clock-readback-after-year.log`). Independent staging, writes and transfer behavior remain open. The focused Toolkit suite passed 73 checks (session 18110 exited 0; `tests/clock-year-after.log`). Session 18453 subsequently passed all 25 suites and pack/UI/clock gates.

Next architecture repair identified from current source: Publix Home/re-entry disposes/recreates the bridge-owned controller from original WSET while retaining the plant/profile. Each meter refresh also replaces controller clock with host time. Move controller ownership beyond listener lifetime and connect panel/Toolkit to the same instance before enabling transfers; otherwise edits can disappear or disagree. `docs/xt/Xt-Clock-Acceptance.md` now maps the exact integration points and lifecycle acceptance checks. The listener lifetime repair below now addresses Home/re-entry; clock refresh and shared panel state remain open.

## 20 September implementation review

### Engine manager identities

B37580 pages 235–236 (`references/manuals/woodward-37998-current.pdf.txt`) confirm 4871→87.66, 12951→87.68, 12989→87.69, 12970→87.50 and 12971→87.59. The panel compiler uses these OEM signals; the Python-generated site program retains parameter signals. The preservation test now joins by stable parameter Id while retaining equation and timing comparisons.

This revealed a runtime fault: engine protection and counters still read `P:12989` / `P:12951` after panel compilation assigned OEM signals. `WoodwardLogic` now preserves parameter aliases and the five confirmed OEM aliases, pointing to the same definition/state. Tests cover both canonical forms, changing inputs, and shared pickup/dropout timing. Original site program identifiers remain intact.

### G30 transfer and frequency timing

The intervening work added the Publix Old G30 model, panel, XML-derived settings and breaker permissives. Review corrected:
- Return to mains must wait for actual mains closure before generator unloading when G30 permission is denied.
- A removed Gen Close fuse must reach configured close-attempt limits when auxiliary feedback never arrives. The added test failed before and passed after the correction (`tests/verify-egcp2-fuse-before.txt` / `verify-egcp2-fuse-after.txt`).
- UNDERFREQUENCY 1–3 require 2.000 s reset delays; OVERFREQUENCY 1–3 require 0.500 s. Each timer now runs every scan, including when blocked. Recovering input clears interrupted dropout timing. Zero frequency does not satisfy the underfrequency comparator.

Evidence: UTF-16LE `references/site/Publix Old Switchgear/Publix 1602 G30.xml`; matching manual `references/manuals/ge-g30/GEK-113380B.pdf`, printed 5-5 (PDF 159) and visually reviewed figure 5-99, printed 5-198 (PDF 352). BLOCK disables the comparator; its false output feeds the pickup/reset timer. The complete EGCP-2/G30 verifier passed (`tests/verify-g30-frequency.txt`) before the later shared alias change; current full regression verifies their combination.

### Remaining review work

Overfrequency equality is corrected for all three enabled elements, with exact-pickup tests and the final full regression passing. Evidence: GEK-113380B figure 5-100, printed 5-199 / PDF 353, visually confirms **f >= PICKUP**. Remaining source-selection review: The figure gates the comparator with Function/Block and source frequency; it does not apply the underfrequency Min Volt/Amp setting. Section 5.7.6 (PDF 352) selects the first available signal in order: phase-A voltage, auxiliary voltage, phase-A current, ground current. Section 6.3 frequency metering (PDF 417) describes zero-crossing, low-pass and validation filtering. Source availability thresholds/validation timing are not established by the current plant model; do not reuse the underfrequency 0.10 pu threshold as evidence for these semantics. Frequency tracking's unspecified hold interval on PDF 227 is not a numeric setting to invent.

1. Automated validation is complete for this checkpoint. Continue evidence-backed implementation below; Jacob's full physical/release retest remains required before an internal release.
2. G30 underfrequency now includes the balanced plant's source-current fallback. Remaining work: independent measurement availability/VT-CT faults and authoritative waveform/physical comparisons; review overfrequency source selection separately.
3. Review other G30 protection equations and timer reset across group/block transitions against firmware 5.9x documentation. The frequency source audit does not cover all settings; PLC ladder and physical timing remain unresolved.
4. Continue the broader Toolkit, photo/menu, standalone controller and firmware work listed below. No parity score increase, complete physical equivalence, or original-firmware boot is established by these changes.

## Objective and completion standard

Deliver complete site simulators and standalone easYgen XT controllers with real settings, Toolkit interoperability and original firmware execution where technically feasible. Any XT is acceptable as the initial firmware target. The evidence-rich target is easYgen 3500XT P2, application `EG3500XTP2 2.15-0_53419`. Near-identical main boards do not establish interchangeable firmware or peripheral behavior.

Site CD sets govern installed behavior; only later-dated notes in the same site folder override them. Record both sources when that happens. Bench alarms and numbers must not become site defaults. Missing evidence stays unavailable. A passing simulator test cannot justify parity score 1.00.

Current worktree version is **0.63-exp**, checked from `scripts/build-version.txt` and both ledgers. Build scripts emit binaries into `artifacts/0.63-exp` with an install-ready root (`exe`, `packs/`, `toolkit/`) and separated `tests/`, `tools/`, and `build/` folders. Interactive sessions open a minimized diagnostics console and log under `%LocalAppData%\PS-Site-Simulator\logs\`. Woodward remains **70.50/100**, Beckwith **77.25/100**. Remaining points are 29.50 and 22.75. These are weighted capability coverage, not percent of engineering effort or combined firmware completion. Record: `docs/releases/Ui-0.63-exp.md`. The 0.62-exp startup record remains in `docs/releases/Repairs-0.62-exp.md`.

## Latest investigation and fix (0.60 — Publix Toolkit live fidelity)

### Event History and Alarm Status Servlink path

- `XtEventHistory` owns edge FIFO (972) and Active|Latched Alarm Status snapshot (974). Plant DI1 / DI22 / mains alarms log assert and clear edges; Alarm Status retains Latched-only until ACK (ResetFaults / lockout clear); Event History survives ACK.
- Servlink `0x24` ReadArray returns 12-byte EventStatus rows (int16 ID + Flags u16 + WGTime 8); past-end result code 2. Bound through `XtToolkitLiveBridge` array tables on handles 972/974; state counters 998/999 advance with the FIFO.

### UNAVAILABLE browse flood

- Unresolved LM live results (`L:`) answer false. Uninjected CV/AM/CAN/PID bits answer false; unresolved AM floats and freestanding derating browse values answer 0. DeviceOnlyWrite setpoints (5808/5809) get browse defaults. Real alarm/limit/manager equations that lack inputs still return unavailable (bench tests preserved).
- StructureItem AnalogManager rows (e.g. 5538 / 15147) stay unavailable without Woodward.Sid encoding.

### Authenticated settings writes into the plant

- Vendor-free `XtSettingsWriteback` stages scalars and LogicManager equations from Servlink `0x25` into the live WSET (Accounts `CL05` / `CL0500`). Staged scalars queue to `PublixPlant.ApplyToolkitSetting` and drain on the UI tick so Configure pages (including 5728 Synchronization mode) update the plant profile and Settings list.
- Save Values (`0x26`, SID level 5) calls `ApplyWorkingCopy` and rebuilds manager/settings readbacks. AnalogManager structure writes remain closed on the in-app bridge; use `start-xt-working-copy.ps1` with Woodward.Sid for those.
- 5728 = Off blocks automatic Publix sync close permission.
- Write ACK fix: do not rebuild ~3400 document bindings on every scalar stage (that caused Toolkit timeout/disconnect/reconnect). Scalar stages mutate WSET in place; settings reads already re-fetch text. Settings-gate is separate from plant meter Sync. FilterSettings only when the Settings page is visible.

### Earlier in this Toolkit stretch (still in 0.60)

- Soft unload on utility fail when 2839=No; generator measured PF from P/Q for Toolkit and LCD; Publix CSV plant load/PF wiring; 4151/4158 GCB/MCB bits and HMI enums.

Validation: `scripts/emulator/tests/test-xt-toolkit-live.ps1` (**58** checks), `scripts/emulator/tests/test-xt-manager-bench.ps1` (**588** checks), value-write vector suite. Protection/transfer behavior unchanged; no parity score increase claimed.

## Latest investigation and fix (17 September — prior)

### Servlink mixed unavailable and transport interruption (17 September, continued)

Automated item-1 follow-through after the desktop Save Settings retest:

- `tests/ServlinkServiceTests.cs`: grouped multi-read with unavailable before a known value keeps later payloads unshifted; an all-unavailable multi-read is status `FF` with no manufactured zero payload (282 checks).
- `tests/ServlinkLoopbackTests.cs` `RunMixedUnavailableAndInterrupt`: native vendor `ReadValue` sequence known → unavailable → known keeps both known encodings; wire `0x28` grouped reply matches `00 <known> FF <known>`; after TCP connect, dropping the peer before the identity reply fails the in-flight read without a false success.
- Working-copy host already returns `null` (Servlink 255) for unsupplied runtime handles and after a dirty settings change; no zero-fill path was found for those live measurements.

Desktop Toolkit Save from Device remains verified earlier; a fresh diagnostic-log capture and edit/load/save/restart GUI workflows still need Jacob.

### Idle-context inspection (item 2 software)

- `ProfileCompiler` emits limit definitions only; it does not encode idle mode.
- `WoodwardLogic.EvaluateLimit` takes an external `enabled` triple-state; idle policy is the caller's responsibility.
- Site `GeneratorProtection` forces `enabled=false` for flexible limits ≥33 when `Modes.IdleMonitoringSuppressed` is true (known boolean from engine special modes).
- Standalone `XtManagerBench` still accepts instructor-supplied nullable `IdleMonitoringSuppressed` for scenarios that drive the bench alone.
- `XtControllerRuntime` now owns engine/idle mode state and derives that context automatically (see item 3).

### Controller runtime owns full start/stop engine types + GCB pulse/fail-to-close (item 3)

`src/XtControllerRuntime.cs` owns settings, managers, panel mode, emergency, External/Off/Diesel/Gas engine sequences (gas: turning → ignition → crank/ramp with RPM gates 3310–3312 and lost-firing stop), shared idle/critical evaluators, GCB impulse/steady close pulse, fail-to-close attempt counting (3418) with `08.05` and acknowledge, live `ApplyWorkingCopy`, and Class C–F actions.

### GCB synchronizer ownership on XtControllerRuntime (item 3, continued)

Standalone GCB sync is now owned on the runtime, not only on site `Plant` generators:

- `SyncLimits` accepts compiled `Func` parameter accessors so a bench WSET drives the same window/dwell/stable/timeout/dead-bus limits as site settings (`src/Synchronization.cs`).
- Runtime fields: `SyncRequest`, `AutoSyncClose`, bus voltage/frequency/phase, `Synchronizer`, `SyncFailure`, `AcknowledgeSyncFailure`.
- Each scan: `SyncStep` observes the synchronizer, latches timeout when monitoring 3060 is On (`08.30`), auto-closes when permitted, and drives `04.18` active.
- `CommandClose` requires `ClosePermitted` while `SyncRequest` is set; fail-to-close and sync-failure acknowledgements remain separate.

Validation: `scripts/emulator/tests/test-xt-manager-bench.ps1` → dead-bus auto-close, live matched bus, timeout latch/block/acknowledge, scenario Measurements/Conditions/Modes driving owned sync. 3063 minimum is 3 s per the matching 2.15 SID.

### Working-copy host mounts XtControllerRuntime (item 3, continued)

`--run-managers` on `XtWorkingCopy.Host` now constructs `XtControllerRuntime` instead of a bare `XtManagerBench`. Instructor time advances through `controller.Advance`, so idle/critical/engine/GCB sync/protection run on each Servlink read catch-up. `XtBenchInputs` accepts an owned-runtime scan callback plus optional `Measurements` (Frequency/Voltage/Phase/Bus*/Rpm), `Modes.PanelMode`, and runtime `Conditions` (Requested/SyncRequest/BreakerClosed/…). Pure-bench scenarios still use nullable `IdleMonitoringSuppressed` only. Settings-change → dirty → unavailable until save/restart is unchanged on the working-copy host (in-app bridge applies plant scalars immediately on stage).

### Toolkit home-page live readbacks (item 3, continued)

Jacob’s Toolkit session against the runtime host produced an unavailable-handle capture (HOME PAGE and other live pages). `XtManagerReadback` now binds those process values when constructed with `XtControllerRuntime`:

- Electrical floats: gen/mains/bus V/f, power, PF, current (balanced ph-ph → ph-n; power defaults 0 until scenario `Measurements` supply them)
- Mode integers: 4137 panel mode, 10298 operation-mode map from panel/sequence/sync/idle/critical
- Genset mode words 4151/4152/4158 (known bits only), latched alarm-class word 10131
- LogicManager groups **86** and **87** added to the existing manager diagnostic bindings

Still intentionally unavailable without evidence: firmware/HMI/OS **build/item number strings** (930–980), code-level displays that are not the simulator login level, PDO/configuration-error words, and DeviceOnlyWrite setpoints not owned by the runtime beyond browse defaults on the live bridge.

### Publix in-app Toolkit live bridge (superseded by 0.60 section above)

`PS-Site-Simulator.exe` hosts Servlink on `127.0.0.1:666` while a Publix exercise runs. 0.58–0.59 delivered read-only meters; **0.60** adds authenticated writes, plant profile apply, Event/Alarm FIFO, and browse false/0. Chrome subtitle shows bridge status; home / window close stops the listener. Check: `scripts/emulator/tests/test-xt-toolkit-live.ps1`. Bulk Save from Device / AnalogManager structure editing with Woodward.Sid still use `scripts/emulator/settings/start-xt-working-copy.ps1`.

## Latest investigation and fix (prior 17 September string/transport work)

User supplied `C:/Users/Jacob/Desktop/Toolkit Diagnostic Logs.txt`, SHA-256 `2DA9F4A83CD92BE0081846DEA6E70B9D4DEEF53B8D0AC94CDFAA64B70674FD74`. Jacob confirmed it was captured against the **local simulator**. The capture identifies Toolkit 7.5.390.3 and the matching P2 application/SID. It contains 765 grouped-read errors with status 255, 1,077 other grouped-read errors, 95 “Reply was longer than expected” messages and 1,292 save-settings errors. Counts include repetitions and are not unique missing parameters. The log also reports a missing Kvaser library; do not infer that explains the settings parsing failures.

Reproduced a concrete local defect using the installed Woodward native TCP client: interleaving a saved string with an integer in ReadMultipleValues corrupts the following cache value. Individual ReadValue checks had passed because end-of-message masked the missing terminator. Both `XtVendorSnapshotReader.Add` and `XtVendorSettingsWriter.Read` now use native bounded null-terminated string serialization. Numeric and manager payloads retain their existing representation. SID string size remains 39 UTF-8 bytes; the native codec omits an extra terminator at the bound.

Validation after this fix:

- `scripts/emulator/tests/test-servlink-loopback.ps1`: passed. All 3,219 saved scalars, 124 structures, 222 logic managers and derived cache views are read with Woodward's client. New checks cover **311 interleaved text/integer grouped requests per fixture** across original snapshot, edited snapshot and editable-reader paths. Edited cases include empty text, accented text, 39-byte ASCII and 39-byte UTF-8. Numeric values following strings must remain correct. The native settings loader reopens the edited fixture.
- `scripts/emulator/tests/test-servlink-working-copy.ps1`: 64 checks passed.
- `scripts/emulator/tests/test-xt-vendor-writer.ps1`: 241 checks passed.
- Both snapshot and working-copy host build scripts with `-BuildOnly`: passed, binaries in 0.58.
- `tests/test_xt_working_copy_host.py`: passed against the rebuilt 0.58 executable; native text terminator expectation corrected. Covers scalar/text/AnalogManager writes, invalid writes, save, reconnect privilege reset, restart persistence, bounded exit and original-file preservation.
- Logs: `artifacts/0.57/xt-grouped-read-before.log` (intentional reproducer failure), `xt-grouped-read-after.log` (final pass), `xt-working-copy-string-fix.log`, `xt-writer-string-fix.log`. They are historical capture locations, not evidence that current binaries are 0.57.

This fixes a settings transport defect; it does not make unavailable home-page measurements execute. Desktop Toolkit Save from Device was retested successfully on 17 September after Jacob completed the local simulator login; see the desktop retest below. Unavailable home-page measurements remain unresolved.

## Desktop Toolkit retest completed 17 September

Jacob completed authentication manually for SIM-WORKING-COPY at 127.0.0.1:666, using the matching P2 2.15 WTool. In Settings > Save from Device, Toolkit read all 4,750 settings and displayed "Device settings saved successfully." The wizard was closed normally. New file: `artifacts/0.58/desktop-toolkit-retest/toolkit-export-verified.wset`. No original file was overwritten and no physical-controller write was performed.

The exported file was decompressed and all 4,750 named entries compared through `scripts/emulator/settings/woodward_settings_reader.py`, resolving stored object references and derived fields. No missing or extra entries. 4,748 values matched exactly; the other two are one AnalogManager constant and its derived field (8270 Gen. minimum power), normalized by Toolkit from textual `100.0` to `100`. This is numerically identical, not a setting change. Complete raw differences: `artifacts/0.58/desktop-toolkit-retest/comparison.json`. Thus the full desktop settings export now passes for this fixture. No fresh diagnostic-log export was captured; do not claim every earlier log error disappeared. Home-page live measurements and operating-mode readbacks still show unavailable errors in the settings-only host.

The bounded host was started with `scripts/emulator/settings/start-xt-working-copy.ps1`, matching SID, the original Publix 208V REV11 WSET, output directory `artifacts/0.58/desktop-toolkit-retest`, SimulatorLevel 5, DurationSeconds 600 (exec session 80062). It exits automatically after ten minutes; inspect process state before reconnecting. Authentication must be completed again after a new connection. Remaining desktop acceptance includes settings edits/load/save/restart workflows and live manager/measurement pages; native-client tests are not a substitute for all GUI workflows.

## Retained alarm mask readbacks (17 September)

`XtManagerReadback` now exposes SID DataItems 10279 (flexible limits 1-16), 10280 (17-32), and 10282 (free alarms 1-16) as four-byte big-endian masks. Bit positions come from the matching 2.15 SID, whose labels explicitly say latched. Values use retained alarm targets, not raw manager or qualified-limit signals. Any unavailable constituent makes the complete mask unavailable; no unknown alarm is silently replaced by false. Constructor checks reject incompatible layouts or missing configured alarms.

Two other SID banks deliberately remain unresolved: 10281 contains Dummy9-Dummy16 whose values need evidence; 10316 labels bit 13 `88.30 LM: Free alarm 30` despite the bank title saying latched. Establish whether that is an OEM label defect or a raw-signal exception before mapping it. Upper unspecified bits in the supported banks are encoded as zero; physical comparison of the complete words remains required. Toolkit desktop display of these runtime masks is still to be tested. No parity score increase is claimed.

The desktop export host (session 80062) subsequently exited normally, with no unsaved changes persisted. The export WSET and comparison remain available. Validation: 454 standalone manager checks passed (`artifacts/0.58/xt-alarm-mask-check.log`). The rebuilt working-copy host passed `tests/test_xt_alarm_host.py`, now requesting the free-alarm mask together with raw and retained individual states in one grouped request. This verifies four-byte encoding, pickup, retention after correction, acknowledgement and whole-bank unavailability over a real loopback connection. Both source-file preservation and bounded host exit passed. Full regression passed all 24 suites, pack verification, UI and clock checks with exit code 0: `artifacts/0.58/xt-alarm-mask-full-build.log`. No test, working-copy host or application verification process remained at the final process check. Next acceptance: desktop Toolkit runtime alarm pages and physical comparison of complete masks, followed by resolving the two ambiguous SID banks.

## Original-firmware Limit Switch evidence (17 September)

New reproducible static audit: `scripts/emulator/xt/inspect-xt-function.py`; output `data/xt-p2-limit-switch-evidence.json`. Run with the original P2 SCP, module `EG3500XTP2.out`, function `analogmanager_formula_limit_switch`, and that output path. It records package/module/function hashes, all 54 instructions (216 bytes), both instruction relocations, and the incoming function-table reference. No firmware was executed by this audit; all displayed addresses are ELF section offsets, not a board map.

The function pointer is at section 32 offset 349560 within `analogmanager_formulas` (base offset 349544, size 100): slot 4 of 25 four-byte pointers. This agrees with the exact SID `ENUM_staFunction` value 4, `Limit Switch`. This identified a missing shared `WoodwardLogic` operation, subsequently implemented as described below. It is independent of the alarm-bank ambiguity.

Static findings: the routine compares two floating-point arguments; it writes their difference through one pointer, retains a Boolean word through another, and reads/writes a hysteresis float through a third. With the mode integer zero, pickup uses strictly greater than, while release uses less than or equal to the second argument minus stored hysteresis. Nonzero mode reverses this to strictly less than pickup and greater than or equal release. A branch selected by either of two integer arguments equal to 1 refreshes stored hysteresis from the magnitude of the third floating argument. The function has no calls. These are instruction-level observations, not a verified complete C ABI or controller scheduling model.

Manual corroboration: `references/manuals/woodward-p1-37668.pdf.txt`, PDF page 480 (text near line 27517), and `woodward-37998-current.pdf.txt`, PDF page 736: AnalogManager Limit Switch uses A1-A2, L1 selects underrun/overrun, C1 hysteresis, L2 resets hysteresis; release comparisons are inclusive. Do not apply this evidence automatically to the separate flexible-limit alarm evaluator.

The dispatcher was located through section-relative relocations to the function table, not only named-symbol references. `analogman_process` audit is `artifacts/0.58/xt-analogman-process.json`: it applies the two packed unary operators, passes their results in r3/r4, passes function-type change in r7, reconstructs C1 from descriptor bytes 8-11 into f3, and supplies output Boolean/analog and scratch pointers. The leaf refreshes hysteresis on L2 or function change, without clearing its Boolean target.

`scripts/emulator/xt/xt_limit_switch_probe.py` now executes the original leaf in a generic PPC32 Unicorn CPU with floating point enabled, after relocation audit. Nine calls executed 180 instructions and returned normally. Scratch access is restricted to exactly twelve bytes; other writes, unresolved data/code, external function calls and interrupts fail. The original generic read-only leaf harness is unchanged. `data/xt-p2-limit-switch-probe.json` records all arguments/results, hash, CPU mode and synthetic addresses. Vectors confirm strict pickup, inclusive release, absolute C1, retained hysteresis until L2 refresh, and refresh without target clearing. This is real firmware leaf execution, not controller boot.

`WoodwardLogic` now implements Limit Switch from these observations, using Single-precision operands/results and stored hysteresis. Unknown source or mode/reset input returns unavailable while preserving known state, an explicit simulator availability policy rather than a proven physical communications-loss response. Dedicated logic tests cover firmware boundary vectors, C1 refresh and source loss; standalone tests stage actual WSET Limit Switch fields and execute them. Remaining acceptance includes physical mode/reset/initialization comparison, full controller scheduling and desktop Toolkit runtime pages. Validation so far: 21 shared logic tests (including a direct data-driven comparison with all nine saved original-firmware probe results), 465 standalone manager checks and four synthetic writable-probe boundary tests passed. Both standalone host binaries rebuilt. Full regression completed with exit code 0: all 24 suites, pack verification and UI/clock checks passed. Log: `artifacts/0.58/xt-limit-switch-full-build.log`. Session 17713 is terminal. The later added direct firmware-vector comparison was independently run and passed in the 21-test logic suite; no simulation source changed after the full build began. The current generic read-only leaf probe intentionally rejects this routine's writes; do not weaken it globally or substitute dummy OS success returns. The two ambiguous alarm banks remain unresolved; firmware text descriptions alone did not settle them.

## Remaining AnalogManager operation inventory

`data/xt-p2-manager-function-table.json` records all 25 slots from the original application function table and the matching SID operation enumeration. All slots resolved to named firmware functions. All 25 operations now have cases in the shared evaluator; this is an implementation inventory, not 25 fully verified operations. Ramp and Toggle were the final omissions and are implemented from original-firmware leaf probes as described below. Existing operations still need systematic original-firmware/physical comparison; case presence alone is insufficient.

Current verification checkpoint (19 September 2026): `scripts/emulator/tests/test-logic.ps1` passes all 24 component tests, including the 216 Delay A/B and 90 Toggle original-firmware scan replays. The current `scripts/build.ps1 -Full` run compiled the 0.60 executable and site packs but stopped before emitting its test summary, so it is not counted as a passing full regression. The standalone manager command was also stopped after its host wait without a completed count; retain the earlier completed manager evidence below until a bounded rerun produces a terminal result.

## Ramp-function firmware execution evidence

Static audit: `artifacts/0.58/xt-ramp.json` via `scripts/emulator/xt/inspect-xt-function.py` on `analogmanager_formula_ramp` (320 bytes, function SHA-256 `cc5b6221b86758f33cdc84048a12173e11f9c830ae9366df48d205e22c40b48c`). Scratch is one float. Relocations load the section-22 zero literal used for absolute rate. Manual B37580 page 738: C1 is rate/second (absolute), L1 holds, L2 selects end A2 versus A1, Boolean true when value equals the end. The manual common-use note that L1 starts the ramp contradicts both that hold sentence and this leaf; the leaf holds when L1 is true.

`scripts/emulator/xt/xt_ramp_probe.py` executes the original leaf with the writable probe (4-byte scratch). Saved outputs: `data/xt-p2-ramp-probe.json` (9 sequences, 61 calls). Initialize writes the non-selected endpoint (L2 false → A2, L2 true → A1) with Boolean false. Out-of-range values on the end side snap to the end; on the start side they clamp to the start and, unless held, take one step toward the end. Equal endpoints snap to that value. Step is `abs(C1)*elapsed` with Single arithmetic. `WoodwardLogic` implements this policy; unknown inputs stay unavailable. The logic suite seeds mid-ramp memory through equal-endpoint initialize when a captured prior is required, then replays all 61 scans exactly.

## Toggle-function firmware execution evidence

Static audit: `artifacts/0.58/xt-toggle.json` on `analogmanager_formula_toggle` (444 bytes, function SHA-256 `ed37155b6d68460db2b855df7b6871b005d27c719c8254e38aef0353a8a460df`). Scratch is sixteen bytes: elapsed, prior elapsed, previous L2, phase/Boolean. Manual page 740 labels A1 as ms and A2 as seconds; this original 2.15 leaf treats both as seconds (absolute values). Boolean stays false for `abs(A1)` then true for `abs(A2)`; `A1==0` starts in the true phase. L1 false freezes timing and leaves prior analog/Boolean outputs unchanged. L2 rising edge restarts like initialize. Phase changes when `elapsed >= duration` using Single arithmetic before the scan increment; float equality explains asymmetric scan counts for 0.05 versus 0.03 second durations.

`scripts/emulator/xt/xt_toggle_probe.py` captures 8 sequences / 90 original-firmware leaf calls into `data/xt-p2-toggle-probe.json`. The writable probe size table now includes Ramp (4) and Toggle (16) alongside Limit Switch and Delay A/B. `WoodwardLogic` implements Toggle from these observations. The logic suite replays all 90 scans exactly.

## Delay-function firmware execution evidence

Original P2 routines `analogmanager_formula_delay_type_a` and `_b` were disassembled into `artifacts/0.58/xt-delay-a.json` and `xt-delay-b.json`. Type A uses twelve state bytes; type B uses twenty. The writable probe now allows only these explicitly audited functions plus Limit Switch, Ramp and Toggle, with an exact per-function scratch range, resolved readonly reads, no external calls, and bounded execution. Limit Switch's four boundary tests still pass. The generic read-only leaf probe remains unchanged.

`scripts/emulator/xt/xt_delay_probe.py` loads the original application, audits relocations and executes 14 sequences (216 original-firmware leaf calls). Saved outputs: `data/xt-p2-delay-probe.json`. A1=0.03, A2=0.04, C1=0.03, scan increment=0.01 seconds. Both L2 states, reset/mode edges, interrupted timing and duration changes are captured. Type A selects pickup/dropout behavior with L2; Type B performs both delays and treats a continuously high reset differently from a rising reset. The initial capture was expanded to 14 sequences / 216 calls covering reset edges, live duration shortening, interrupted pickup/dropout, negative durations and zero durations.

Timing evidence: `_R10_TASK_64` passes an `lfs` literal into `analogman_process` as f1, then the dispatcher moves it to leaf f4. Relocations at section-11 offsets 0xeac92/0xeac9e target section 22 offset 800, bytes `3c23d70a`, Single 0.009999999776482582. This corroborates seconds for this original 2.15 application path. Manual B37580 pages 739-740 has mixed second/millisecond labels and its revision history records corrections; do not copy those conflicting units blindly to code or other firmware versions.

Important probe correction: all float arguments are first quantized to Single and then placed in the floating registers as exact extended values, matching `lfs`. Injecting a Double 0.03 instead had produced a false extra scan when compared against accumulated Single state. The saved delay results are the corrected capture. The original Limit Switch vectors use exactly representable values, so their results are unaffected. Do not treat these leaf sequences as controller scheduler or full timing verification. Delay A/B are now implemented in the shared model with Single-precision elapsed state. The regular logic test directly replays all 216 saved original-firmware scans and compares the analog Single result and Boolean output exactly. Delay full regression completed with exit code 0: all suites through Simulation.Tests and the rebuilt application binary; log `artifacts/0.58/xt-delay-full-build.log` (649 lines; matches the Limit Switch full-build ending pattern). Session 99093 is terminal. After Ramp/Toggle, the logic suite reports 24 component tests.

## Existing components and their limits

| Area | Existing implementation | Remaining work / acceptance |
|---|---|---|
| Settings | `XtSettingsDocument`, `XtServiceDefinition`, `XtSettingsEditor`, `XtSettingsWindow`; matching SID types/access/ranges; scalar, logic and structure edits; graph-preserving WSET copies | Exercise all required settings and actions with desktop Toolkit and physical evidence. Keep originals intact; derived entries are not independent settings. |
| Toolkit transport | `ServlinkTcpFrame`, `ServlinkReadOnlySession`, read-only and working-copy services; native identity, read/write/save, account login/logout, reconnect | Retest desktop bulk save after string fix; verify command semantics, error recovery, read privileges and physical authentication behavior. Existing credentials are local policy. |
| Manager runtime | `XtManagerBench`, `XtManagerReadback`, `XtBenchInputs`, `XtControllerRuntime`; shared Woodward manager model; runtime-owned idle/critical, External/Off/Diesel/Gas engine, GCB synchronizer (dead/live/timeout), close pulse/fail-to-close, live settings apply, Class C–F actions; working-copy `--run-managers` hosts the runtime | Complete measurements and terminal simulation; remaining diagnostics; deterministic physical timing comparison; desktop Toolkit live pages against the hosted runtime. |
| Live settings | Accepted writes immediately update saved-setting readbacks; in-app Publix bridge mirrors staged scalars into `Plant.Profile` | Working-copy host still marks manager runtime unavailable after a changed setting until save/restart. Evidence-backed live apply with full state/timer semantics on that host remains open. AnalogManager structure Servlink writes need Woodward.Sid. |
| Front panel | 60 photos reviewed/rendered; shared Walmart/Publix presentation, captions, ordering, menus and manager diagrams | Native editing/cursors; firmware visibility; clock/date/brightness/apply/reboot/device actions; PID trim; sequencing/alignment/System Update; dynamic network diagnostics and remaining pixel differences. |
| Shared controller architecture | Site instances and standalone manager mode reuse logic/alarm classes | Extract complete per-device controller core with owned settings, terminals, clock, storage and communications; run it inside both site packs and standalone UI. A manager host is not that complete controller. |
| Site fidelity | Evidence-driven models and both capability ledgers | Verify each capability and abnormal/recovery path against applicable site evidence and controller traces. No fabricated Blackwell pack/network. |
| Original firmware | SCP inventory, relocations, dependency analysis, bounded PowerPC leaf-function probes | No booting firmware. Need verified OS service behavior, loader/runtime, board/peripheral map, scheduling, persistent storage and controller-level execution evidence. |

Manager diagnostics presently bind matching P2 groups 15, 16, 82, 88, 90, 91, 96, 98 and 99 plus six engine display values. Group 88 is raw free-alarm logic; 16 is retained free-alarm state. Group 82 is a source manager; group 15 is the qualified flexible-limit signal, separate from retained targets exposed through the bench API. Relay/transistor diagnostics represent manager outputs, not contact polarity or terminal voltage. Scenario acknowledgement is an instructor event, not a verified Toolkit command. Alarm-feedback dependencies observe the previous completed scan; hardware scheduling remains unverified.

The 17 September flexible-limit implementation uses `WoodwardLogic.EvaluateLimit` and `ProtectionAlarm` from the site model. It adds enable sources to injectable digital inputs, threshold/hysteresis/pickup/fallback evaluation and target retention. Acknowledging a flexible-limit target does not replace its qualified signal. Limits 33–40 need idle/operating context: pure `XtManagerBench` keeps nullable instructor `IdleMonitoringSuppressed` (unknown stays unavailable); `XtControllerRuntime` derives the boolean from owned idle modes. Monitoring Off or a false enable still disables the limit. Input scenarios can set/remove bench context with `"Conditions":{"IdleMonitoringSuppressed":false}` or null.

Validation: **250 standalone checks passed**, including exact threshold/hysteresis, interrupted pickup, retained targets, fallback/rearm and scenario context validation. `tests/test_xt_limit_host.py` passed against the rebuilt host through alarm, correction, loss and recovery; `tests/test_xt_alarm_host.py` also passed. Fixtures generated by the standalone suite are `artifacts/0.58/xt-flexible-limit-check.wset` plus its JSON handles, and `xt-free-alarm-check.wset` plus handles. Process tests terminated normally and preserved their source files without saving settings. The **full 0.58 build passed** all 24 regression suites, Publix/EGCP-2 verification and UI/clock checks; process exit code was zero. Log: `artifacts/0.58/xt-limit-full-build.log`. No snapshot host, working-copy host or standalone manager-test process remained at the final check.

Specific physical-verification questions: matching P2 SID DataItem **11093**, handle **3243256661**, is labeled `15.01 Flexible limit 1`, Boolean8. The adapter follows the site's qualified-signal convention, but some newer manual mapping tables use “latched”; establish exact 2.15 behavior before calling that semantic hardware-verified. Parameter 6646's manual wording says its fallback counter starts when the threshold is crossed; the existing shared model starts it after qualified pickup. Compare simultaneous pickup/fallback timing and interrupted unknown inputs on the physical revision before changing both site and standalone behavior. Relevant local text: `references/manuals/woodward-p1-37668.pdf.txt` around line 22024 and `woodward-37998-current.pdf.txt` around line 30865. Do not hide these distinctions behind passing model tests.

Follow-up evidence: the P2 PDF `references/manuals/woodward-p2-N.pdf` is B37581 revision N for **2.17-0**, not the bench's 2.15. Page 636 was rendered and inspected; extracted pages and image are `artifacts/0.58/xt-p2-limit-reference.txt` and `xt-p2-fallback-page.png`. A trial concurrent-timer change prevented the saved 20 ms/20 ms Class F reboot alarm from picking up; that timer-origin change was removed pending physical evidence. The implemented recovery fix only restarts a pending fallback interval after unknown source/enable, retaining already-expired inhibition until known in-range or explicit disable. The new component test exercises both source and enable loss. The concrete [bench protocol](xt/XT-Flexible-Limit-Bench-Protocol.md) identifies the independent latched alarm mask and includes equality, longer-pickup, correction and acknowledgement cases; it has not been executed.

Recovery-fix validation: 19 logic component tests, 255 standalone manager checks and the rebuilt running-host limit test pass. The final full regression also passed all 24 suites, Publix/EGCP-2 and UI/clock checks, exit code zero; log `artifacts/0.58/xt-fallback-recovery-full-build.log`. Execution session 41608 is complete. This is the latest full-regression result and supersedes the preceding limit build. No working-copy host, manager test or simulation/dynamics test process remained at the final check.

## Prior verified checkpoint

The 16 September full regression passed all 24 suites, Publix/EGCP-2, UI and clock checks; log `artifacts/0.57/xt-free-alarm-full-build.log`. Standalone manager suite then had 191 checks; definition/settings suite had 3,865. The fresh 17 September full 0.58 result is recorded above and supersedes this historical build result. Run `scripts/build.ps1 -Full` after controller/protection/transfer behavior changes and before sharing an internal build; Jacob separately performs the release retest.

## Reproduction paths and commands

Repository: `C:/Users/Jacob/Documents/GitHub/PS-Site-Simulator`.

Matching files:

- SID: `references/originals/woodward-firmware/EG3500XTP2 2.15-0_53419.sid`.
- WSET fixture: `references/site/Publix New Switchgear/Programming Files Publix New Style/FIRMWARE - FILES - INSTRUCTIONS/8440-2088-J 208V REV11 Publix  ( STANDARD )2-15.wset`.
- Firmware: `references/originals/woodward-firmware/EG3500XTP2_2.15-0_53419_usb.scp`.
- Installed vendor DLLs: `C:/Program Files (x86)/Woodward/ToolKit`.
- Matching WTool: `C:/Users/Jacob/Documents/Woodward/Toolkit/Applications/8440-2088/8440-2088_J_EG3500XTP2_2.15-0_53419.wtool`.
- Python: `C:/Users/Jacob/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe` (use `-B`).

From the repository in PowerShell:

```powershell
$sid = 'references/originals/woodward-firmware/EG3500XTP2 2.15-0_53419.sid'
$settings = 'references/site/Publix New Switchgear/Programming Files Publix New Style/FIRMWARE - FILES - INSTRUCTIONS/8440-2088-J 208V REV11 Publix  ( STANDARD )2-15.wset'
./scripts/emulator/tests/test-servlink-loopback.ps1
./scripts/emulator/tests/test-servlink-working-copy.ps1
./scripts/emulator/tests/test-xt-vendor-writer.ps1
./scripts/emulator/settings/start-xt-working-copy.ps1 -BuildOnly
./scripts/emulator/settings/start-xt-working-copy.ps1 -Sid $sid -Settings $settings -OutputDirectory artifacts/0.58/manual-toolkit-copies -SimulatorLevel 5 -DurationSeconds 600
```

The local host uses IPv4 loopback, default port 666; use a different port if already occupied. Current launcher account defaults are `CL05` / `CL0500` at level 5 (`CL02` / `CL0200` at level 2). P2 Save Values requires level 5. Password overrides travel on stdin. These are simulator convenience defaults, not verified physical account provisioning. Saves create new uniquely named WSET files. Do not confuse Toolkit “Save Settings” (reading/exporting settings) with the service's “Save Values” persistence command.

For manager mode add `-RunManagers` and optionally `-InputScenario <json>`. Run `scripts/emulator/tests/test-xt-manager-bench.ps1` to regenerate manager fixtures before the input/alarm process tests. Python process-test argument order is executable, vendor DLL folder, SID, then settings/output as declared by each test; inspect its `main` before invocation. Use unique test output directories.

## Next work, in order

1. Desktop Toolkit remainder (needs Jacob): capture a fresh diagnostic log on **0.60** after Configure writes and Save Settings; exercise load/save/restart GUI workflows with the matching WTool. In-app authenticated scalar/LM writes and Event/Alarm pages are in place; AnalogManager structure writes and bulk Save from Device still use the working-copy host. Automated coverage for mixed known/unavailable grouped reads, no zero-fill for unavailable values, and TCP transport interruption remains (see 17 September investigation).
2. Extend physical flexible-limit comparison per `XT-Flexible-Limit-Bench-Protocol.md` (not yet executed on hardware). Shared model qualification remains implemented; physical evidence is still required. Standalone `XtControllerRuntime` now derives idle/operating context for limits 33–40 from owned engine modes; pure `XtManagerBench` scenarios can still supply nullable instructor context.
3. Complete measurements/terminals on `XtControllerRuntime` and keep exercising desktop Toolkit live pages against the hosted runtime / in-app bridge. Engine/idle/critical/GCB sync/close, process bindings, Event/Alarm FIFO, and plant-mirrored Configure scalars are owned; AnalogManager structure Servlink encoding and DeviceOnlyWrite ownership beyond browse defaults remain open.
4. Work through each open photo/menu gap in `Easygen-Photo-Review-2026-09-16.md` and each capability in both JSON ledgers. Record expected behavior, evidence, test and unresolved details individually. Scores below 0.75 include Woodward external transports, physical display fidelity and physical comparison; Beckwith programmable gate delays/latches, virtual/remote inputs and live/IPScom comparison. Other 0.75 entries still lack the evidence needed for 1.00.
5. Firmware track: use `data/xt-p2-firmware-inspection.json`, `xt-p2-link-audit.json`, `xt-p2-cpu-probe.json` and related scripts. The SCP has three relocatable big-endian PowerPC modules with entry zero; diagnostic link bases are not verified board addresses. 5,972 unresolved relocation sites and OS/board dependencies remain in the recorded audit. Tiny successful CRC/byte-swap calls do not establish controller execution. Jacob knows of no OS/BSP/full-flash package. Do not flash hardware or claim a guessed stub OS is parity.
6. Capture physical comparisons with correct revision and controlled inputs. Verify settings read/write/save/restart and dynamic alarms/outputs/timers. Retain traces with source identity and expected-versus-observed outcomes. Finish required regression and Jacob's release gate before distributing a build.

## Operational cautions and session state

- No physical controller was accessed or modified during the 17 September log/string investigation. No original settings or firmware was overwritten.
- Manager time currently catches up to elapsed wall time when a read request arrives. Complete runtime work must address autonomous terminal/communication activity and deterministic instructor time, not assume this polling model is a complete device scheduler.
- The previous Toolkit Security Login state is historical and has not been rechecked today. Do not assume it still exists. If using Windows automation, read the current computer-use skill; authentication-dialog restrictions require user handling unless explicitly superseded by applicable instructions.
- Preserve all unrelated work, especially `src/packs/publix-old/*`, `docs/Publix-Old-EGCP2.md`, SEL/Woodward references, version changes and current account defaults.
- C# 5 / .NET Framework 4.8 only; UTF-8 without BOM. Use Isolate terminology except verbatim OEM labels. Always restore `SiteWiring` in `finally`. Do not spawn agents unless requested.
- Update this document after each substantive milestone and before ending for usage limits. Record actual completed tests and any running process handles; never describe a planned test as passed.

Detailed history: `Controller-Parity-Program.md`; settings usage: `XT-Settings-Workflow.md`; photo evidence: `Easygen-Photo-Review-2026-09-16.md`; earlier stopping point: `Controller-Parity-Checkpoint.md`.

## Capability-by-capability remaining ledger coverage

Snapshot of all entries below 1.00 on 17 September. Each needs its remaining implementation or evidence gap closed; 0.75 still requires physical or authoritative comparison. Evidence text is copied from the ledger and describes existing coverage, not acceptance of completeness.

### woodward-parity

| Area | Capability | Score | Remaining weighted points | Existing evidence |
|---|---|---:|---:|---|
| Settings and import | easYgen P1 settings import | 0.75 | 1 | P1 profile compiler and definition-count regression |
| Settings and import | easYgen P2 settings import | 0.75 | 0.75 | P2 profile application and revision-specific tests |
| Settings and import | LS-6 settings import | 0.75 | 0.75 | LS612XTP1 2.11 profile drives runtime settings |
| Settings and import | Arbitrary supported-site profile portability | 0.75 | 1.25 | Loaded site-wiring definition drives LS6/easYgen terminals; remount scenarios |
| I/O and managers | easYgen discrete and analog I/O | 0.75 | 1.25 | Terminal, polarity, delay, sender and unknown-state tests |
| I/O and managers | easYgen LogicManager and AnalogManager execution | 0.75 | 1.25 | Imported definition equivalence and runtime tests; instructor J1939 lamps 05.13/05.14/05.22/05.23 and site AM SPNs 94/98/100/110/111/173/175/183/513/1761/3031; 5809 PSI 32L DTCs from 7610017-4 drive MIL/shutdown/derate; min/max track seeds from the first A1 so a virgin 0 does not trip Always last-crank underruns |
| I/O and managers | LS-6 terminal I/O and managers | 0.75 | 1 | Loaded site-wiring terminals plus E117/E118 and programmable-input tests |
| I/O and managers | CAN and Ethernet supervision | 0.75 | 0.75 | RPDO, whole-interface and selected-member path, redundancy and alarm tests |
| I/O and managers | External CANopen, Modbus and Ethernet transport | 0 | 3 | No frame-level CANopen, Modbus or Ethernet stack; load-share mailbox is not a protocol replica |
| Operating behavior | Diesel, gas, external and off engine sequences | 0.75 | 1.25 | Settings-driven sequence suites; 5809 PSI 32L shutdown DTCs remove torque and block restart |
| Operating behavior | Dead-bus and live-bus synchronization | 0.75 | 1.25 | Phase, slip, voltage, breaker-time and retry tests |
| Operating behavior | Speed, voltage, kW, kvar and PF control | 0.75 | 1.25 | Bias limits and control-mode scenario tests |
| Operating behavior | Multi-unit load sharing and arbitration | 0.75 | 1 | 9921 mailbox, frozen last sample, three-period stale drop, CAN path loss |
| Operating behavior | LS-6 breaker transfer and unloading | 0.75 | 1 | AUTO/MAN, qualification, unloading; LTP/STP load 5809 AL with P1/P2, 100 ms restores Destin P3 |
| Operating behavior | RP-3000XT behavior | 0.75 | 0.5 | Scenario-persisted auto-connect/delay/device; link-down and reconnect tests |
| Protection and alarms | easYgen protection functions | 0.75 | 1.5 | Generator, mains, engine and breaker protection suites; as-left Enabled Always vs 87.70 engine-monitoring delay; last-crank Always underrun waits for a tracked battery |
| Protection and alarms | LS-6 protection and operating ranges | 0.75 | 1.25 | System A/B, FRT, decoupling and six range reasons |
| Protection and alarms | Alarm classes, horn, acknowledgment and reset | 0.75 | 1.25 | Class actions, relatch timers and external acknowledgment tests |
| Protection and alarms | Breaker trip-unit and relay coordination | 0.75 | 1 | Unconfirmed GT ST does not time; confirmed I²t 12In point; thermal cooling. Backup parallel protection now comes from the executed Beckwith IPS netlist instead of an assumed watchdog time |
| Panel and display | easYgen front-panel navigation | 0.75 | 1.25 | P1/P2 menu and access tests; IMG_1742–IMG_1801 physical-key and row-navigation comparison, 16 Sep 2026; see docs/Easygen-Photo-Review-2026-09-16.md for unresolved firmware visibility and unsupported actions |
| Panel and display | LS-6 and RP front-panel navigation | 0.75 | 1 | Native menu paths plus member lamp and twinkle states |
| Panel and display | Settings editing and access levels | 0.75 | 0.75 | Live validation, access and cancel/commit tests |
| Panel and display | Physical and pixel display fidelity | 0.5 | 1.5 | Functional replicas; 60 bench photos compared with rendered easYgen menus and graphical pages, 16 Sep 2026; site values retained, unavailable functions explicit; font/pixel fidelity and OEM dynamic behavior remain incomplete (docs/Easygen-Photo-Review-2026-09-16.md); site HMI GEN_STS follows easYgen 10202 and Current Alarms colours |
| Validation | Automated behavioral regression coverage | 0.75 | 0.5 | Versioned full build; parallel suites and 20 ms LS6 plant scan |
| Validation | Physical-device or authoritative trace comparison | 0 | 2 | No recorded hardware-in-the-loop comparison |
| Validation | Cross-site configuration validation | 0.75 | 0.25 | Instructor LTP/STP/100 ms swaps 5809 vs Destin G1/G2/LS6, wiring, 10-inch Red Lion Graphite HMI identity, Beckwith CSV P1/P2/P3 and IN3/IN11/IN12 |

### beckwith-parity

| Area | Capability | Score | Remaining weighted points | Existing evidence |
|---|---|---:|---:|---|
| Settings and import | LED equation program import | 0.75 | 0.75 | led.eqn compiled to beckwith-led-program.json with red target latch masks |
| Settings and import | IPS logic netlist import | 0.75 | 0.75 | Gate and wire netlist parsed for all nine profile groups from the exported XML |
| Settings and import | Multi-site package switching | 0.75 | 0.75 | UseDestin/UseEdinburg swap setpoints, LED program and netlist together with the transfer scheme |
| Protective elements | Undervoltage and overvoltage 27, 59, 27PP and 59PP | 0.75 | 1.25 | Phase stages 27-1, 27-2, 59-1 and 59-2 match measured pickups and operate times on all three phases. The phase-to-phase stages are settings-driven only; the commissioning test did not exercise them |
| Protective elements | Negative-sequence overvoltage 47 (59Q) | 0.75 | 0.75 | Imported pickup and 1.90 s delay match the measured 47-1 result, but the test ramped the three phase-neutral voltages rather than an unbalanced negative-sequence quantity, so the measurement model itself is unconfirmed |
| Protective elements | Directional overcurrent 67P, 67N and 67Q | 0.75 | 1 | 67P pickup, definite time and the plus/minus 90 degree band about MTA 135 agree with the measured boundary angles of 44.50 and -135.50 degrees. 67N and 67Q were not commissioned separately, and the inverse sub-element and true zero/negative-sequence polarizing quantities are not modeled |
| Protective elements | Sync check 25 | 0.75 | 0.5 | Undervoltage permission, angle limits, minimum and maximum sync voltage and magnitude difference all match measured boundary results. The commissioning test included no frequency-difference case, and reference-phase and dead-line/dead-bus options are not exercised |
| Programmable logic | IPS netlist execution | 0.75 | 2 | All sixteen non-trivial circuits execute each scan and drive their configured output masks; replaces the previously assumed parallel watchdog |
| Programmable logic | Gate semantics including rise/fall delay and latch | 0.5 | 2 | And, Or, Not, Latch and LogicBit reproduce the netlist. The Delay gate's stored unit is inferred as a quarter-cycle processing interval from coordination and round setting values; the instruction book does not document it. An IPScom IPSlogic reference or a commissioning timing record would settle it |
| Programmable logic | Global common logic COMLOGIC.1-8 | 0.75 | 1 | Profile9 group executes; the current-trip seal-in latch and its RESET input replace the earlier hardcoded OUT7 latch |
| Programmable logic | Profile selection by PROFSWITCH | 0.75 | 1 | Recovered IN11/IN12 logic selects P1/P2/P3 and agrees with the AAS drawing jumper note for LTP, STP and 100 ms CTT |
| Inputs, outputs and profiles | Status inputs IN1-IN12 and jumper schemes | 0.75 | 1.25 | 52-M and 52-GT Aux A on IN1/IN2 per the drawings; IN3, IN11 and IN12 follow the instructor scheme with exclusivity checking |
| Inputs, outputs and profiles | Output contacts and trip routing | 0.75 | 1 | OUT7 trips 52-M and OUT8 trips 52-GT; output feedback re-enters the netlist as UserInput bits |
| Inputs, outputs and profiles | Virtual and remote inputs | 0.25 | 2.25 | VIN1-VIN19 modeled de-asserted because no exported logic or comms path asserts them; remote inputs need the absent protocol stack |
| Inputs, outputs and profiles | Element blocking masks | 0.75 | 0.75 | Every element and logic circuit observes its configured INPUTS mask; unknown bits leave the element unresolved rather than healthy |
| Panel and display | Vertical panel navigation and menus | 0.75 | 1 | Insert template and instruction book navigation, two-line display, three-second RESET hold |
| Panel and display | LED equations and target latches | 0.75 | 1 | Recovered led.eqn evaluated with red latches; IPS lamp inputs now resolve from the executed netlist instead of returning false |
| Panel and display | Setpoint editing and access | 0.75 | 0.5 | Active-profile overcurrent edits with range and interlock validation; inactive profiles are inspection only |
| Panel and display | Programmable smart buttons | 0.75 | 0.5 | Recovered SmartButton file assigns only S1 SelectPhase, S3 ProfileSwitch and S9 Reset; the remaining lower buttons are unassigned in this package rather than unimplemented |
| Validation | Automated behavioral regression coverage | 0.75 | 0.75 | Dedicated Beckwith suite plus protection, coordination and site suites across both packages |
| Validation | Live device or IPScom capture comparison | 0 | 2 | No hardware-in-the-loop session or IPScom logic/metering capture recorded. The commissioning report contains no relay serial, firmware revision, active-profile record, PT ratio, or output/input assignment data, and did not exercise the IPS logic |

## Latest active verification

Servlink mixed-unavailable / transport-interruption checks and controller-runtime boundary tests passed: `scripts/emulator/tests/test-servlink-service.ps1` (282 checks), `scripts/emulator/tests/test-servlink-loopback.ps1` (includes native mixed + interrupt), `scripts/emulator/tests/test-xt-manager-bench.ps1` (**583** checks including GCB synchronizer ownership and scenario-driven runtime inputs). Working-copy host process suite passed after mounting `XtControllerRuntime`. Ramp/Toggle full regression remains the latest complete `-Full` result (`artifacts/0.58/xt-ramp-toggle-full-build.log`, exit 0); the current 0.60 full run compiled artifacts but did not reach its summary. Re-run `-Full` with a bounded host/test timeout before sharing after further controller-runtime or protection changes.

## Controller-listener lifetime repair

### Subsequent live panel/settings integration (full run 30078 active)

Queued-write follow-up: `scripts/emulator/tests/test-xt-panel-write-ordering.ps1` reproduced the older-Toolkit/newer-panel overwrite against the built application (`artifacts/0.60/tests/panel-write-ordering-before.log`). Source now removes older pending writes for the same ID only after a successful authorized panel stage, under the existing settings lock; other IDs and rejected-write queues are retained. **This correction is not yet rebuilt or verified.** Active full session 30078 compiled the preceding source and must finish normally; then rebuild and run the new ordering suite plus full regression. Do not cite that run as validating the ordering correction. The new test also checks a later Toolkit edit and denial of a panel edit without dropping a valid queued write.

The built UI reproduced a panel edit reporting stored and changing the plant while Toolkit retained the old delay (`tests/panel-toolkit-before.log`). `XtSettingsWriteback.StageText` now resolves a scalar binding and uses the existing SID/WSET access and value validation. The live Publix panel invokes it through the bridge settings lock before applying a validated value to the plant. The panel prechecks its own access, choices, finite numbers and permitted signs; rejected document writes leave the plant unchanged. The rebuilt UI passed 19 checks, including delay readback and rejection of NaN, negative, out-of-range and unauthorized edits (session 92701 exited 0; `artifacts/0.60/tests/panel-toolkit-after.log`).

Important next checks: an older queued Toolkit write followed by a newer panel edit may still overwrite the plant on the next refresh because the panel writer does not yet reconcile that pending queue. Reproduce and fix serialized ordering before declaring the shared edit path complete. Disconnected/no-listener panel edits still use the existing local profile path, and shadow manager application still follows Save Values; complete device ownership is not implemented by this change. Full run 30078 validates the current first integration, not these unresolved cases.

Built-UI verification also passed 10 checks (`scripts/emulator/tests/test-publix-toolkit-lifecycle.ps1`, session 37728, `artifacts/0.60/tests/publix-toolkit-lifecycle.log`). It loads the actual packaged Publix UI and exercises pending write → Home → plant update → re-entry → retained readback → 480 V configuration replacement. An initial test incorrectly checked stopped-generator measured voltage instead of configured rated voltage; that assertion was corrected before the passing run. The script is now called serially after the full build's parallel suites to avoid Toolkit-port contention. This orchestration addition followed the successful full run; the new script passed independently against the same binaries.

PublixWindow now retains the XT runtime independently of its Toolkit listener. Home stops communications without discarding settings/history; re-entry binds a new listener to the retained runtime. Switching voltage/transfer configuration first stops and drains the old listener into its old plant profile, then discards that runtime and creates the new configuration. Pending accepted scalar updates are drained after listener disposal. This does not establish hardware reboot retention or make the panel and Toolkit use one complete device model.

The focused suite passed 79 checks, including runtime identity, staged setting, event history and clock preservation across listener restart, plus denial of anonymous writes (session 96176 exited 0; `tests/controller-lifetime-toolkit.log`). Full session 31101 passed all 25 suites and pack/UI/clock gates. No controller-clock write support was added; meter refresh still supplies host time.
