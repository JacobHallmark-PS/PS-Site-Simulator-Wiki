# 0.60 repair record

## 27 September — disconnected panel settings

The worktree was clean at resume (HEAD `59fdb3c`, build 0.60). A new built-UI test reproduced disconnected panel edits changing the plant while Toolkit restored the old value on reconnect. Scalar editing now belongs to the retained `XtControllerRuntime`, with cached bindings refreshed when the document or definition changes. The bridge uses the same controller settings lock and retains its queued-write ordering policy. Publix creates the controller independently of listener startup; offline edits use SID/WSET validation instead of bypassing the document. Missing definitions report unavailable rather than accepting an untracked local edit.

The focused UI suite passed 27 checks, including disconnected editing, access/range rejection and editing after working-copy replacement (`artifacts/0.60/tests/disconnected-panel-after.log`); the prior failure is in `disconnected-panel-before.log`. Full regression session 35957 exited 0: all 25 suites, 27 built-UI lifecycle checks, 11 ordering checks and pack/UI/clock gates passed (`artifacts/0.60/full-build-disconnected-panel.log`). Applied manager-state ownership, controller clock actions and physical parity remain unresolved; scores are unchanged.

Initial Publix live Toolkit Servlink repairs: authenticated settings writes apply into the plant profile, Event History / Alarm Status use native FIFO + ReadArray, and unresolved LM/AM browse bits answer false/0 instead of Error. Those repairs left protection pickups, transfer timers and parity scores unchanged. The later controller corrections are recorded separately below.

## Findings and corrections

- Event Status 972 / Alarm Status 974: controller FIFO + Servlink `0x24` ReadArray (12-byte EventStatus rows). Plant trips (DI1 Emergency Stop, DI22 Rupture Basin, mains alarms) assert into history; Alarm Status keeps Latched-only until ACK; Event History retains edges after clear/ACK.
- Unresolved LM live results and uninjected CV/AM/CAN/PID bits return false; unresolved AM floats and freestanding derating browse values return 0; DeviceOnlyWrite setpoints (e.g. 5808/5809) are browseable defaults. Alarm/limit/manager equations that truly lack inputs stay unavailable.
- Authenticated Toolkit writes (`CL05` / `CL0500`): vendor-free `XtSettingsWriteback` stages scalars and LogicManager equations into the live WSET; staged scalars drain into `PublixPlant.Profile` on the UI tick. Save Values applies the working copy into `XtControllerRuntime` managers. AnalogManager structure writes remain closed without Woodward.Sid.
- Write ACK latency: rebuilding all ~3400 settings bindings on every stage blocked Toolkit long enough to disconnect/reconnect. Scalar stages no longer rebuild; settings reads already re-fetch WSET text. Servlink write locking is separate from plant meter Sync / RefreshProcess. Settings-page list rebuild runs only when that page is visible.
- 5728 Synchronization mode Off blocks automatic sync close permission in Publix transfer.
- Soft unload on utility fail when 2839=No, generator measured PF from P/Q for Toolkit and LCD, and Publix CSV plant load/PF wiring landed earlier in this Toolkit stretch.
- Version is 0.60 in `scripts/build-version.txt`, both parity ledgers (scores unchanged), pack manifests, README, About, the handoff, and this record.

## 20 September controller review

- Publix Old return-to-mains now waits for actual mains breaker closure before unloading the generator when G30 permission is denied. A removed generator-close fuse now reaches the configured close-attempt limit.
- G30 frequency protection uses the original 5.90 XML reset delays: underfrequency 2 s and overfrequency 0.5 s. Blocking and interrupted reset timing follow the documented comparator/timer ordering. Underfrequency includes balanced-plant current fallback; overfrequency operates at the documented inclusive pickup boundary.
- Shared XT engine-manager parameter and OEM signal aliases now refer to the same definition and timer state, preserving protection/counter reads after panel-profile compilation.
- Validation: the combined full build exited 0 with all 25 suites and pack/UI/clock gates passing. Additional checks include 60 original-XML frequency-setting comparisons and 30 firmware-research tests. Full log: `artifacts/0.60/full-build-g30-frequency-final.log`.
- These corrections do not establish physical parity. Scores remain Woodward 70.50/100 and Beckwith 77.25/100. Remaining work and pickup instructions are in `docs/Controller-Parity-Handoff.md`; clock/date evidence is in `docs/xt/Xt-Clock-Acceptance.md`.

## Clock-year readback follow-up

- Corrected Toolkit staged year 1713 from full calendar year to the documented 2000 offset, respecting the matching P2 2.15 SID's range 1–99. Unsupported years stay unavailable; actual-year ID 1695 is unchanged pending encoding evidence.
- The new regression failed on the prior binary; the rebuilt Toolkit suite passes 73 checks. A direct probe now reads 26 for 2026 and passes the production SID validator. Logs: `artifacts/0.60/tests/clock-year-before.log`, `clock-year-after.log`, and `clock-readback-after-year.log` in the same folder.
- Full regression session 18453 passed all 25 suites and pack/UI/clock gates; log `artifacts/0.60/full-build-clock-year.log`. Independent staging and the distinct HMI direct-edit / Toolkit transfer paths remain unfinished.

## Panel/Toolkit consistency follow-up

- Live Publix panel scalar edits now validate against the shared SID/WSET path before changing the plant. The built UI reproduced the old mismatch, then passed checks for a valid delay edit and unchanged values after invalid/unauthorized edits.
- A newer successful panel edit removes older queued Toolkit writes for the same parameter under the settings lock, preserving other parameters and rejected-write queues. The regression failed before the correction and passes 11 focused checks afterward.
- Final combined validation passed in session 97244 (exit 0): all 25 suites, 21 built-UI lifecycle checks, 11 ordering checks and pack/UI/clock gates (`artifacts/0.60/full-build-panel-write-ordering.log`). Detailed stopping-point and resume instructions are in `Controller-Parity-Pause-2026-09-20.md`.

## Remaining limits

- Controller lifetime follow-up: Publix retains the XT runtime across Home/re-entry and reconnects its Toolkit listener to that instance. Accepted pending settings drain before configuration replacement; a different voltage/transfer configuration gets a new runtime. The Toolkit suite passes 79 checks including retained settings/history and anonymous-write denial. Full regression session 31101 passed all 25 suites and pack/UI/clock gates (`artifacts/0.60/full-build-controller-lifetime.log`). Shared panel state and controller-owned clock transfers remain unfinished.

- StructureItem AnalogManager Servlink writes and firmware/HMI/OS build strings (930–980) stay unavailable without evidence.
- Working-copy host (`start-xt-working-copy.ps1`) remains the path for bulk Save from Device and AnalogManager structure editing with Woodward.Sid.
- Fresh Toolkit diagnostic-log capture after this build, physical flexible-limit bench protocol, and Jacob’s release retest are still open.
- Distribute the whole share zip — executable, `.config`, `packs/`, and `toolkit/` when Toolkit live bridge is required.
