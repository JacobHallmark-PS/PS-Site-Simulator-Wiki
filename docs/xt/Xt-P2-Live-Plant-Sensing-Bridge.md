# P2 live raw sensing bridge: source-only slice

3 October 2026. This slice removes the finite raw-source file as the input owner
and replaces it with a private stopped-window queue. It supplies explicit raw
words to the existing PSC2/3 exchange and RX DMA path. It does not modify the
captured boot ROM, OS, application, settings, current C# plant or any frozen
native candidate. No compiler, full source copy or native guest has run for it.

The emitted preview is
`profiles/p2-ac-live-input-source-ninth`, receipt SHA256
`6e4a79d3425f4ce742d8c87c0ca594135c72811d562ea264ff1d1d12c208fca6`.
The proposed target is the distinct `qemu-11.1.1-p2-ac-live-input-probe`.
`prepare-xt-p2-ac-live-input-source.py` emits ten files and complete inverse
bindings; its default and only operation is bounded source emission. Root must
review and separately materialize/build the candidate.

## Exact predecessors and preserved consumption

The parent is the frozen MemTx cleanup-write source, receipt
`7fa2c4be3b51d2c84a4dafe4c38502065375a1242704295656b8b17024d3f08d`.
This retains its original ADC observer, captured-runtime guards, finite source,
retired-instruction diagnostic hooks, raw nanosecond clocks and panel cleanup.
When the new option is absent, the original finite configuration runs unchanged.
The new helper does not allocate, read a clock or establish a frontend then.

The clock component reconstructs the exact clock-barrier, handoff, idle-warp
guard and configuration lineage from their frozen generators and records. It
uses strict v1: physical stop outside the vCPU, raw actual time equal to requested
target, acknowledged RR stop before idle warp, and fixed precise
`shift=1,sleep=off` with replay/qtest disabled. It adds no grid-v2 tolerance or
pause-v3 debit. Unsupported configuration is rejected. The source receipt binds
each original native API file and each complete generated file separately.

The complete original `xt_p2_raw_memory_read`, descriptor, readiness, runtime
identity, exchange and RX completion functions remain byte-identical. Those
functions still check MemTxResult, exact sixteen-bit commands, nine ordered
words, complete eighteen-byte RX payload, destination and CITER. Samples are
not written into application measurement globals. The new scheduling hooks use
the same explicitly synthetic DMA START34 and retain the original prior-frame
completion guard. GPIO29 remains unresolved.

Removing the live additions and then the clock additions restores each complete
modified ADC parent file. The recorded ADC machine inverse reconstructs the
shared original NAND-safe machine; applying the exact frozen clock generator
then reconstructs the complete clock predecessor. Original clock helper bodies
restore exactly after removing the new admission/boundary/reset hooks. All
earlier previews and failures remain separate. The first emission stopped on a
context mismatch beside an existing ADC trace call; the second stopped on the
original opaque SPI callback signature. Neither copied a tree or compiled. The
first draft driver bytes were not recorded; that limitation is explicit in its
failure report.

## Private ownership and wire contract

Activation is the explicit `XT_P2_AC_LIVE_CHANNEL` naming an existing dedicated
chardev. It requires the strict clock channel and proved DMA/SPI options. A
finite raw-source file, missing channel, clock-channel reuse and actual configured
panel-channel reuse are rejected. Each process allocates its own queue/frontend;
there is no shared input file, static C# descriptor or process-global sample pool.

The native preview uses **version 2**, separate from the preserved pure Python
version-1 reference. A socket-open event reports its actual connection and device
epochs. An input BEGIN must match the current physically stopped clock session
and actual raw time, use sequence/ordinal 1, and provide an explicit future source
origin. It activates sensing only after the original anchored runtime and actual
descriptor/PSC readiness pass. This first slice therefore does not establish
early boot sensing. It does not derive an origin from the PC, a guest task, NAND
calendar or the host clock.

All integers are big endian. Input `XTAI` has an 80-byte header:

| Offset | Field |
| --- | --- |
| 0 | Magic `XTAI` |
| 4 / 5 / 6 | Version 2 / command 1 BEGIN or 2 COMMIT / zero u16 |
| 8 / 12 | Total bytes u32 / raw frame count u32 |
| 16 / 24 / 32 / 40 | Connection / device / clock epoch / sequence, u64 |
| 48 | Claimed current stopped raw ns u64; must equal actual native time |
| 56 | BEGIN: next source deadline; COMMIT: next clock target, u64 |
| 64 | First raw ordinal u64, checked against original u32 frame capacity |
| 72 / 76 | Explicit synthetic period 100,000 ns u32 / zero u32 |

Each 44-byte frame contains its declared raw deadline u64 followed by eighteen
u16 words: PSC2's nine words then PSC3's nine. A packet has at most 512 frames and
22,608 bytes. Its complete source coverage, sequence, next ordinal and every
deadline are checked before queue mutation. No skipped ordinal, late commitment,
partial packet, missing sample, silent reuse or unknown-lane zero filling is
accepted. The supported ordinal range stops before the original u32 counter can
wrap; a reset/new session is required rather than hiding overflow.

`XTAK` is 112 bytes: magic/version/status/error u16 at 0/4/5/6;
length/count at 8/12; the corresponding epochs, sequence, actual stopped time,
target and first ordinal at 16 through 64; full input packet SHA256 at 72;
raw witness flags u64 at 104. Status 0 is socket-open, 1 BEGIN acceptance,
2 COMMIT acceptance, 3 physical boundary, and 4 rejection. Flags are 1 physical
stop, 2 all owned frames drained, 4 active frame, 8 owned unstarted frame due at
the stop, 16 sensing begun, and 32 faulted. A running/unavailable stopped-time
field is UINT64_MAX with physical-stop clear. An acceptance ACK proves queue
admission, not ADC completion or physical plant availability.

At a stop, one immutable active SPI/DMA frame and at most one already-owned START
due exactly at that stop may remain. They survive queue compaction, including
their original lanes, completion flags, RX destination and CITER. Future packet
words cannot replace them. The boundary validates actual accepted/started/
completed ordinal conservation and reports pending work truthfully. It never
counts an in-flight frame as completed. The next START still uses the parent's
prior-frame-complete guard. A fully drained final/native report remains required
for a completed history claim.

A new clock BEGIN is rejected while sensing has begun. Either input or clock
disconnect quarantines and freezes; controller reset clears queues, increments
device epoch, retains the highest clock epoch and requires a fresh clock/input
BEGIN. No last-value or zero fallback is introduced. A compatible host must keep
the connection epochs private, invalidate old readers on replacement/Stop, and
retain actual reset receipts. Unexpected reset or epoch mismatch is unavailable,
not an inferred successful reset.

The ACK writes occur only from chardev receive or the physically stopped main-loop
boundary, not from the source START/RX callbacks. They retain the existing
potentially blocking chardev API. A host must continuously drain, enforce finite
deadlines and join readers. Full peer EOF for the new dedicated input channel is
not yet proved by the existing xtpanel-only cleanup fix.

## Timing and the C# integration seam

Every original actual source START is retained without rounding. A declared
deadline mismatch rejects the boundary. The earlier 1 ns raw cadence failure
remains failed; importing the clock-grid tolerance would not establish ADC
cadence. A timer/FIFO race cannot be fixed by delaying the next source frame or
forcing an RX-ready result. The pending-frame ledger exists to preserve the
original asynchronous behavior at a legitimate physical stop.

The concrete next host change, after native acceptance, is a per-device input
owner around this channel and the existing clock barrier. It must receive a
healthy raw-output initial/service snapshot while `-S`, recheck physical stop,
and then authorize boot through the clock owner. Once actual hardware readiness
has been observed, it begins the raw source, commits a complete future window,
receives its acceptance ACK, and only then sends the matching clock ADVANCE.
It drains raw-output and input boundary records before authorizing another
window. Sending commands on separate sockets in an assumed order is insufficient.

Shipping sources show the exact remaining ownership seam:

- `PublixSimulation.cs:150` runs ordered 1 ms ticks and physical work every 20 ms.
  Its `Step` at 216 also contains C# start/transfer/protection/bias decisions.
  The physical branch around 287–317 cannot be given firmware inputs while those
  C# decisions continue issuing competing commands.
- `ExerciseHost.cs:32,55` advances from the dispatcher wall timer. Publix's
  instructor advance currently calls `Plant.Advance(10000)` at
  `PublixWindow.cs:82`; it is not a firmware 60 Hz step.
- `XtFirmwarePanel.cs` sends contacts at 100 ms and starts an independent guest
  clock. The new queue is not connected there. `CaptureMeters` at
  `PublixWindow.cs:252` feeds the shadow Toolkit; it does not feed native ADCs.

The owner split should expose physical response without the C# controller
decision branch when Bench ROM owns the controller. Physical fault/circuit and
breaker travel remain physical responses. Validated terminal commands must come
from the actual final firmware latches, not LogicsManager intermediates or shadow
meter values. Editable firmware settings must not silently change the fixed
physical engine, CT/PT wiring or sensing transfer.

The coordinator keeps the existing 20 ms physics schedule and ordered 1 ms event/
communications tick. It can batch those ticks without requiring 1,000 socket
handshakes per second. A paused instructor step uses absolute rational targets
`floor(cycle*1e9/60)` from an explicit epoch; sub-ms remainder remains distinct
from completed 1 ms host ticks. The strict-v1 preview does not accept
unrepresentable 60 Hz targets: the separately proved grid/pause protocol needs
its own composition and native gate. Requested time, actual raw time and host
integer ticks must remain separately recorded. No phase reset per packet, clock
normalization or PC-based stimulus routing is permitted.

## Engineering transfer remains a specific evidence gap

The existing original software proof identifies generator-voltage lanes 1/2/3
and mains-voltage lanes 6/7/8 on ADC1, and generator-current lanes 1/2/3 on ADC2.
It proves their original integer filter, RMS/crossing/frequency, transformer and
Servlink routes. It does not independently establish fixed terminal volts/amps
per raw count, physical phase mapping, the fitted converter or GPIO29 producer.
The [raw path](Xt-P2-AC-Raw-Path.md) and
[reported measurements](Xt-P2-AC-Reported-Measurements.md) retain those limits.

The numerical inverse proposal divides requested primary values by the current
software transformer/calibration/filter factors. It is a valid declared
numerical test source, not the plant mapper: doing that for live plant values
would compensate an incorrect PT/CT/calibration setting and erase its intended
effect. The plant mapper must instead use a separately established fixed
controller-terminal hardware transfer, leaving those settings in original code.

Current `PublixPlant` exposes aggregate RMS/Hz/P/Q/relative angle. It has no
per-phase terminal waveform/fault-vector contract. A balanced waveform fixture
can use an explicit caller phase origin and declared synthetic transfer, but it
must remain labelled as such. This source supplies no waveform or plant value.

Utility real power is also a separate **AI3 4–20 mA** path from SEL AO301 to GSC
13/14. It cannot be replaced by inventing mains-current ADC sensing. Fuel AI2,
speed PWM and voltage bias likewise need their own proved peripheral transfer.
The [later commissioning review](Publix-Later-Commissioning-Evidence.md) applies
no unresolved override of the 27 November 2023 REV5 CD set; AO3's 250 ohm output
test is not an AI3 calibration. The signed SEL/controller endpoint mismatch
remains explicit. No physical value or polarity was supplied here.

## Controlled fixture and root native plan

`test-xt-p2-ac-live-input-source.py` emitted
`profiles/p2-ac-live-input-controlled-source-seventh/fixture.c`, SHA256
`64e5bde9bbac339917e8f27d54a3d5841d6f00edca41ab7353c2497600e33f7e`.
Its twenty-three planned cases extract the actual complete raw memory/exchange/RX
functions and actual new helper. They cover default-off, staged coverage,
nonzero-index active-frame compaction, active-plus-due plus 512 new frames,
partial input, epochs/reset/disconnect, unsupported channels, boundary/native
count rejection and retained late failure. Readiness, physical stop, RAM writes,
clock and checksum-call bounds are controlled APIs. The checksum fixture returns
zeros and does not prove GLib SHA correctness. The fixture has not been compiled
or executed.

Root should first compile this emitted fixture with retained diagnostics, then
review strict malformed/epoch/sequence/hash/flag/prefix parser rejection cases.
Only then materialize a new full tree and build it. Native controls must retain
complete original inputs/source/runtime manifests before and after each case:

1. Reference, new default-off and live-enabled-without-BEGIN controls: complete
   original firmware, five literal and parsed terminal groups, complete NAND,
   original panel bytes and actual joined exits. No no-feed sensing claim.
2. Replay the exact existing finite caller raw words through owned windows on a
   strict representable stop schedule, comparing original source arrays,
   eighteen-byte RX frames, consumed ordinals, read-only Toolkit replies and all
   terminal/NAND groups against equivalent finite-source controls. Preserve all
   actual source deadlines and the existing cadence failure independently.
3. Stop with an actual active RX frame and/or a due START, resume with retained
   words, prove native ordinal/CITER conservation and source/return chronology.
   Controlled API states alone do not establish that native boundary case.
4. Exercise malformed/partial input, clock/input disconnect, replacement, reset
   and final drain. Require actual received healthy ACKs, actual final records,
   peer EOF and finite reader joins. RST is not EOF.

A passing queue gate establishes continuous raw transport through the original
software pipeline. It does not establish physical calibration, full site
operation, accepted 100% speed or a controller-per-core capacity result. Those
remain separate from this concrete input-ownership slice.
