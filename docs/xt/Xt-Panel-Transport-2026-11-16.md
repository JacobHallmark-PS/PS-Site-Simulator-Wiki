# Native panel transport and live-input investigation

This records the first pass. The [follow-up record](Xt-Panel-Timer-2026-11-16.md)
adds isolated native timer builds, longer measurements, persistence verification
and the applicable full regression results.

16 November 2026. This change removes synchronous panel writes from the WPF
dispatcher and verifies the existing P2 discrete-input path. It does **not**
complete physical sensing or achieve two controllers at real-time speed.
Existing uncommitted work, including the earlier faceplate cache and framebuffer
copy changes, was preserved. No commit, version bump, parity-score change or
native runtime rebuild was made. `/secure` and its recomp were excluded.

## Actual live-data path

`PublixWindow.EasygenHost` supplies `PublixFirmwareWiring.Contacts(Plant)` to
`XtFirmwarePanel`. Its existing 100 ms timer produces 23 nullable electrical
contact states. Fifteen have existing site bindings and eight remain unresolved.
`XtFirmwareProcess.Contacts` encodes those into the existing D commands, including
value 2 for unavailable inputs. The panel socket feeds `xt-machine.c`, which
updates expander pin/known masks. Original guest SPI reads, ReadIO and input
filters consume the modeled expander response. The known pin mapping, polarity,
sampling interval and native peripheral implementation are unchanged.
The FIFO preserves the transitions actually sampled by that existing timer.
It does not repair the earlier gap where intermediate 20 ms plant transitions
or a large instructor advance can occur between 100 ms contact snapshots.

The Walmart P1 panel has no contact provider. Neither panel has a shipping
engineering-data-to-ADC/MPU/auxiliary-input mapper. The panel command interface
does not accept voltage, current or frequency measurements. Booting and displaying
the captured application therefore cannot establish a live electrical connection.
The separately running C# plant and Toolkit model do not supply the native
firmware's measurement inputs by themselves.

The existing [physical sensing evidence](Xt-P2-Physical-Sensing-Evidence.md),
[shipping runtime audit](Xt-P2-Shipping-Runtime-Gaps.md) and
[later commissioning evidence](Publix-Later-Commissioning-Evidence.md) identify
specific missing board transfers, converter pipeline/channel assignments,
acquisition timing and auxiliary-input routes. This change introduces no new
site interpretation, settings override or inferred calibration. AC/analog/MPU
sensing, Walmart native wiring, firmware output ownership, common plant/guest
time and site-settings readback/persistence acceptance remain unfinished.

## Changes

- `XtPanelWriter` owns a FIFO and background writer for each connection. Enqueue
  copies messages; contact, key and pause transitions are never coalesced. The
  64 KiB wire-byte limit includes the write in flight. Overflow or a write error
  faults the connection explicitly instead of silently dropping a transition.
  Network writes have a two-second timeout; this is a transport failure bound,
  not a firmware timer or electrical update change. A failed connection requires
  stopping and restarting the panel; queued commands are not replayed.
- Stop, natural process exit and reader failure close the connection and dispose
  its writer. Old-process failure callbacks cannot clear a replacement connection.
  Pause/resume state is admitted once for each newly attached connection. Queue
  admission is explicitly distinct from successful transport write and guest
  consumption; the existing wire protocol provides no guest acknowledgment.
- The reader still drains and validates every packet and updates telemetry.
  Only the latest display frame is retained. Pixel conversion runs when a visible
  panel takes that frame, avoiding conversions for hidden/superseded frames.
  Output diagnostics retain their existing semantics and grant no plant authority.
- The input status now distinguishes an absent mapping, disconnected transport,
  waiting for the first successful write and the number of supplied/unresolved
  contacts. `ContactWrites` exposes completed writes separately, so its changing
  counter does not force status text/layout updates every polling interval.
- The existing faceplate cache and one-pass byte swap remain. Their presence is
  not presented as evidence of a native speedup.

## Checks performed

Qwen `qwen3.8-flash-next-iq3_s` in local Strata reviewed the two source files
before execution checks. Its blocking-write finding was verified against source.
Its unsupported byte-swap, exception-handling and C# language claims were not
used as evidence. After its reply, `POST /v1/unload` returned `loaded: false`,
`/health` confirmed that state, and neither model process remained. No simulator
or tests ran while Qwen was loaded.

The standard build invokes the Publix firmware bundler, which reads the excluded
directory. Instead, `tmp/xt-panel-compile.ps1` executes the engine compilation and
parity-check portion of the build with the same source/resource arguments. The
existing installed packs were used without rebundling. This is not a successful
default or `-Full` build claim.

Passed:

- Engine compilation and parity-ledger version checks; C# 5 compilation of the
  new test/probe sources. Source remains UTF-8 without BOM; existing middle dots
  were preserved.
- `test-xt-panel-transport.ps1`: 52 checks covering a blocked writer alongside a
  progressing second writer, immutable FIFO data, contact/key/pause ordering,
  bounded overflow, failed writes, disposal, exact RGB565 conversion, malformed
  framing, newest-frame delivery, live socket contact encoding, reconnection,
  stale callbacks and natural process exit.
- Existing `PublixFirmwareBundle.Tests.exe --telemetry-only` checks: guest time,
  speed baseline, wrap, packet decoding and per-controller diagnostic isolation.
- `test-xt-cpu-placement.ps1`, `--verify-ui` and `--verify-clock`.
- `test-publix-firmware-bundle.ps1`: boot from the existing standalone pack with
  system-only PATH, 15 live contacts supplied while the equipment page is hidden,
  firmware framebuffer displayed after navigating to the equipment page, and
  shutdown with the site. Its original hidden-page painting assertion failed
  after lazy display consumption; it now opens the equipment page before
  asserting display output, while separately checking the hidden input feed.
- Original P2 native contact-filter test: both electrical states reached all 23
  original application filters. The temporary copy `tmp/test_xt_pack_contacts.py`
  uses the installed pack's extracted private runtime/capture, removes the old
  import-path bootstrap, and changes only data locations. It contains no excluded
  path references. This is a peripheral/input-filter test, not validation of all
  23 site bindings or physical hardware parity.

The private NAND and metadata still match their original test identities:
`629de86e968f4ba6588bd984b68994ff0094c76d9e0c68c8ca341c6526d42bd8`
and `89f38692fbbb4197097c34a45c21ddaa21ae85ab3c3af6be8cc6e7fb90b7bb43`.
No settings/persistence writes were exercised. Native firmware, clock options,
contact pin mapping, protection pickups and transfer timers were not modified.

## Two-controller observation

`measure-xt-panel-fleet.ps1` compiles `XtPanelFleetProbe.cs` against an engine and
uses an existing pack with a separate cache. It opens two offscreen but visible
P2 panels, each with its own Publix plant/contact provider and Toolkit address,
advances those plant models, and changes remote-start state every five seconds.
Each run warms for 30 seconds and measures for 30 seconds. It records per-device
guest progress, five-second progress samples, CPU time, framebuffer availability
and dispatcher pump gaps. This is a bounded bench workload, not busy-laptop or
complete-device acceptance.

The measurement host is an AMD Ryzen 9 7900X, 12 physical cores and 24 logical
processors. The baseline is the working source saved at task start, including the previously
uncommitted display changes. Both runs use native executable SHA-256
`f0a0e680593fcf30c80aa7b92d4ba6f9fd766fc0f51c5474b3dd9fac17e05edc`
and unchanged `shift=1,sleep=off,realtime=on`.

| Run | Device 1 / 2 progress | Host CPU cores | Largest dispatcher pump gap |
| --- | --- | --- | --- |
| Saved pre-change source | 80.01% / 80.01% | 0.094 | 24 ms |
| First transport-change measurement | 78.67% / 80.00% | 0.110 | 24 ms |
| Final source, repeat measurement | 76.65% / 83.32% | 0.116 | 59 ms |

The second run predates removal of the changing contact-write counter from the
status text. The final repeat also establishes no speedup. Latest guest timestamps are sampled, so these short-window ratios include timestamp/reporting granularity and scheduling variation. Native processes
used about 1.04 and 1.07 CPU-core equivalents; the two-at-full-speed objective
remains unmet. No six-device or busy-company-laptop run was attempted.

Raw reports are retained in `artifacts/xt-research/panel-transport-20261116/`.
The new test and measurement scripts are reusable without rebuilding a pack.
Full regression, physical sensing parity, persistence-write verification and
internal release acceptance remain outstanding; this is not an internal release.
The final Strata health check again returned `loaded: false`; no Strata model,
vision, QEMU, simulator or fleet-probe process remained running.
