# XT clock/date implementation acceptance

Reviewed 20 September 2026. This is an implementation specification, not a claim of implemented or physically tested clock writes.

Staged-year readback correction: 1713 now encodes `calendar year - 2000` for 2001–2099. Other years remain unavailable under the matching SID, including 2000 where the manual/SID discrepancy is unresolved. Actual 1695 is unchanged. This fixes the demonstrated range error only; independent staging and clock transfers are still unimplemented. The added Toolkit regression covers 1999, 2000, 2001, 2026, 2099 and 2100 and failed against the prior binary. The clock-year full regression (session 18453) passed all 25 suites and pack/UI/clock gates. A later listener-lifetime change is under separate verification.

## Evidence

The matching P2 2.15 Toolkit survey in `Easygen-Photo-Review-2026-09-16.md` observed actual clock readbacks 1692/1691/1690 (hour/minute/second) and 1693/1694/1695 (day/month/year). Staged values were 1710/1709/1708 and 1711/1712/1713; transfer commands 1698 and 1699 were No. No physical transfer was performed.

B37580 pages 176–177 (`references/manuals/woodward-37998-current.pdf.txt`) establishes:
- The HMI displays actual values and permits direct changes of individual fields. Toolkit separately stages complete time/date groups. Share the underlying actual clock, but preserve these different interaction contracts; do not add Toolkit transfer controls to the photographed HMI.
- Staged time ranges: 0–23 hours, 0–59 minutes/seconds.
- Staged date ranges: day 1–31, month 1–12, year 0–99 representing 2000–2099.
- Transfer time/date are separate code-level-2 actions. Each transfers every field in its respective group, including unchanged fields.
- The staged field defaults are the real-time clock. This does not establish when staging is refreshed after a page reopen, reconnect or previous transfer.

## Current code boundary

The original `EG3500XTP2 2.15-0_53419.sid` was decoded and inspected directly. Actual fields 1690–1695 are 32-bit integers with Servlink handles 3293578906–3293578911 respectively. Staged fields 1708–1713 are 32-bit `DeviceOnlyWrite` items with handles 2756708012–2756708017. Commands 1698/1699 are 8-bit Boolean `DeviceOnlyWrite` items, handles 2169505442/2169505443, initial 0. Do not infer wire width from the small numeric ranges or parameter IDs.

Revision-specific discrepancy: staged year 1713 has SID minimum **1**, maximum 99, initial 15; B37580 allows 0–99. Other staged initial values are 0/0/0 and day/month 1/1. These static definition initial values do not prove hardware boot or page-entry defaults, which the manual describes as the RTC values. Respect matching SID validation at the Toolkit boundary and retain the year-0 conflict for physical/revision-specific resolution. Read/write security also requires inherited SID policy; absence on the item itself is not proof of unrestricted access.

Security follow-up: direct inspection found no `Security` elements on any of these items or their containing namespaces/root. Servlink uses Accounts and command-specific levels (including Save Values level 5), but these do not establish a clock item write level. The manual's front-panel CL0 staging / CL2 transfer is explicit; whether Toolkit applies identical item permissions still requires evidence. `XtServiceDefinition` currently extracts item-local rules only, so these clock WriteLevel values are unresolved rather than inherited values. Do not make them writable by treating null as level zero.

`XtControllerRuntime.Clock` is a public DateTime initialized from host time. `XtToolkitLiveBridge` copies `meters.Clock` into it; `PublixWindow` supplies DateTime.Now. Event history uses that clock. No controller-owned actual/staged RTC state or handlers for 1698/1699 were found in the reviewed runtime/writeback paths. Editing display rows alone would leave Toolkit and event timestamps inconsistent.

## Required implementation and verification

### Ownership and integration boundaries

Source review identified the following lifecycle dependencies. The listener lifetime is now repaired: Publix retains the runtime across Home/re-entry, drains pending writes when stopping, and replaces the runtime when changing configuration. The 79-check Toolkit suite passes; full verification session 31101 passed all 25 suites and pack/UI/clock gates. The remaining clock/panel dependencies below still apply. Historical failure paths are described to explain the repair:

- `PublixWindow.CaptureMeters` supplies `DateTime.Now`; every `Refresh` calls bridge `Sync`, which assigns that value to `controller.Clock`. A clock transfer applied only to the bridge controller would therefore be overwritten at the next refresh.
- `PublixWindow.ShowHome` disposes the bridge. Re-entering calls `TryStart`, which reloads the original WSET and constructs a new `XtControllerRuntime`. The plant/profile survives ordinary home navigation. A bridge-owned clock or staged state would be lost on navigation, and any retained plant-setting changes can diverge from the freshly loaded Toolkit document. This is a source-established ownership gap; no physical persistence policy is inferred.
- `PublixEasygenModel` edits the `PublixPlant.Profile` path, whereas Toolkit edits the bridge runtime's WSET through `XtSettingsWriteback`. Shared presentation inserts missing clock rows as read-only placeholders. Adding writable profile rows alone would not connect these separate state paths.
- `XtToolkitLiveBridge.StageLocked` routes every write through saved-document staging and queues successful scalar writes into the plant. Clock `DeviceOnlyWrite` actions need a distinct runtime dispatch path that does not write an artificial clock value into WSET or require Save Values to transfer it.

The controller instance must outlive the communications listener and be supplied to both panel and bridge. Preserve the existing host-time event contract until an explicit controller clock policy is implemented; the chrome instructor elapsed clock is a separate domain. Add lifecycle checks for home/re-entry, listener reconnect, actual clock changes surviving meter refresh, and retained settings agreement between panel and Toolkit. Device reboot/power-loss retention remains a separate evidence gap rather than being equated with UI navigation.

Follow-up source audit: `scripts/emulator/xt/verify_xt_clock_definition.py` passes 84 comparisons directly against the original SID (unique items, widths, handles, access declarations, staging ranges, command initial values and absent item/ancestor security). It verifies definition assumptions only, not runtime behavior or authorization.

Remaining runtime defect: `XtManagerReadback.ProcessInteger` derives staged fields 1708–1713 from the actual `controller.Clock` components. Consequently staging cannot retain a proposed value independently of the actual clock. The original full-calendar-year error on staged 1713 has now been corrected as described above. Actual 1695 has no SID range, so its year representation needs independent evidence before changing it. Replace the staging aliases with owned state as part of the shared implementation; do not blindly apply a modulo conversion to both IDs.

Built-runtime reproduction: `scripts/emulator/settings/probe-xt-clock-readback.ps1` uses the current application assembly, original SID and matching WSET, with no listener or physical connection. `artifacts/0.60/tests/clock-readback-probe.log` confirms staged 1713 returns 2026 and fails the production SID validator (`Value out of range`). Changing the supplied actual clock by one second changes staged 1708 from 5 to 6 without any command. This proves the present alias, not whether an untouched hardware staging field refreshes; that lifecycle remains unresolved. The probe is diagnostic and intentionally reports observations rather than counting them as parity passes.

Physical image `references/easygen-bench/2026-09-16/IMG_1744.jpg` was visually rechecked: HMI hour 17h, minute 48min, second 05s, day 16, month 09, year 26. It confirms two-digit HMI year presentation, not the raw encoding of Toolkit actual ID 1695. No physical clock edit was observed.

1. Give each controller an actual clock plus distinct staged time/date values. Specify how elapsed simulator time and instructor pause/step affect it; preserve the existing event timestamp contract until resolved rather than silently changing clock domains.
2. Route both panel and Toolkit reads/writes through shared actual state. Toolkit stages values without altering actual readbacks or event timestamps; the panel edits individual actual fields directly according to the manual. Determine the panel confirmation/access behavior before enabling edits.
3. On authorized transfer, atomically apply the entire selected group while preserving the other group. Enforce SID types/ranges and command access. Do not infer success from a staged write ACK.
4. Test no-transfer isolation, complete-group apply, date/time independence, separate controller instances, permission loss before commit, rollover, leap-day validity and event timestamps after a clock change.
5. Obtain authoritative behavior for impossible dates, automatic command reset, staged-value refresh, reboot/power-loss retention, time-zone/DST/SNTP interaction and reverse instructor stepping. Record unresolved behavior; do not invent controller policy or silently normalize an invalid date.
6. Run relevant Toolkit/manager/front-panel checks and the required full regression after implementation. Obtain a controlled physical before/stage/transfer/after trace before claiming RTC parity.
