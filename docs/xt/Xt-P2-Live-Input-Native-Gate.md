# P2 stopped-window live input: source application and native gate

This is a separate integration record. The frozen ninth source preview, helper,
fixture and `Xt-P2-Live-Plant-Sensing-Bridge.md` remain unchanged. No full source
copy, application, QEMU build or original guest was performed by this work.

## Concrete controlled result

Root's `profiles/p2-ac-live-controlled-native-root-second/result.json`, SHA256
`56e1c0c124f51e1d2b27b10d5215ff890e3f61f0e7d822ad5b69383ba7f01c85`,
records an actual unsuppressed `-std=c11 -O2 -Wall -Wextra -Werror -UNDEBUG`
compile, empty compiler stderr, joined compiler/fixture exits zero, and
`XT_AC_LIVE_CONTROLLED_PASS cases=23 frame_reads=22`. The extracted fixture SHA
is `64e5bde9bbac339917e8f27d54a3d5841d6f00edca41ab7353c2497600e33f7e`.
It uses controlled clock/readiness/RAM/identity APIs and a zero-byte checksum
stub. This is no native DMA, GLib checksum, calendar, physical calibration or
cadence acceptance.

## Root-owned source application

`scripts/emulator/xt/verification/verify-xt-p2-ac-live-input-source.py` is a new entry point. Its default
is emission only. `--apply-to-existing --output <fresh-folder>` writes only the
ten exact preview files to the fixed, fresh root-copied
`qemu-11.1.1-p2-ac-live-input-probe`. It also writes the unchanged ninth receipt,
a separate applied receipt, and a completion marker. It has no copy, compiler or
guest operation. `--verify-existing` verifies the applied bytes without writes.

Before application, it requires the complete recorded parent spans, original
API files and retained provenance to equal the frozen MemTx/cleanup-write
parent. New clock/live helpers and application receipts must be absent. The
generator re-proves every full inverse and all six complete original consumer
functions, and must produce the exact frozen ninth receipt and ten preview
files. All source prerequisites are rechecked after explicit application, before
the marker is written. A failed or partial application must be preserved and
reviewed. The marker alone does not establish completion; build verification
also requires every exact source and receipt byte.

Root must create the fresh full target itself. The verifier checks the required
complete spans, not every unselected file in that externally made copy. The
original frozen path strings are copied as bytes. Native UCRT Python with
`MSYSTEM` empty is required for deterministic regeneration; the compiler retains
`MSYSTEM=UCRT64`.

The staged selector in
`profiles/p2-ac-live-input-selector-stage-agent-first/result.json` preserves
both complete current build files, including root's SEH selector. Its inverse
restores those full files exactly. It adds feature `p2-ac-live-input-probe`,
tree `qemu-11.1.1-p2-ac-live-input-probe`, build namespace
`p2-ac-live-input-probe-v1`, and runtime `windows-p2-ac-live-input-probe-none`.
This initial functional candidate rejects generate/use phases. Build preparation
calls only `--verify-existing`. The shared selectors were not edited here.

Root sequence:

1. Make a fresh full copy of the frozen parent, respecting its existing full-copy
   exclusions; record that operation separately.
2. Explicitly apply to the existing fixed target with a fresh evidence output.
3. Verify the target, apply the staged selector after checking its complete
   before-file hashes, and run the separate untrained build.
4. Verify source again after the build and bind the actual linked executable,
   complete packaged runtime manifest/files, compile command/configuration,
   build log and applied/frozen source receipts. No runtime hashes are invented
   in this pre-build plan.

The first entry emission failed because `system/cpus.c` was a complete parent
span outside the generator's dependency-row list. Its report and first entry
bytes remain in `p2-ac-live-input-source-entry-plan-agent-first`. The corrected
entry explicitly binds every `complete_parent_files` span; the successful second
emission has applied receipt SHA256
`34c91cdbd56b3e8289a63cb30ab11d9e3847b1125d09dfadc4cd6559fe520219`.
No frozen preview changed.

## Required native gates

All runs use fresh per-run private NAND copied from seed
`838fbe26beb1434c3c1a504ffa9cf9ff5a63955267f8c9b8b4971b3506bb2959`,
original P2 boot ROM `29ce1875...`, full captured NAND `629de86e...` and metadata
`89f38692...`. The actual full hashes and bytes must be bound before/after every
case, along with all packaged runtime and source dependencies. No changed
settings, guest memory, host date, time rounding or inherited `XT_*` options
may enter the gate accidentally.

First run two each of the accepted parent, candidate default-off and candidate
explicit inactive controls with no live source or clock session. Require actual
joined unforced native exit 3 at 60,000 ms, all five complete terminal groups
(`XT_STOP`, `XT_WATCHDOG`, three `XT_MSCAN`, `XT_BOOT_LINE_HEX`, `XT_CALLCHAIN`),
their literal line endings and parsed values, complete initial NAND equality to
the seed, and complete final NAND equality to reference. Headless controls have
no socket EOF claim. Separately test a connected live channel without BEGIN;
source activation must remain false and original state must match. That socket
case requires actual raw receive/EOF evidence.

For the actual owned-input run, use distinct per-instance panel, clock and input
channels. Begin under `-S`; retain the actual QMP prelaunch/stopped status and the
input HELLO. The HELLO is not a source-ready or complete-transfer witness.
Use original 64-byte XTCB/XTCA v1 clock BEGIN and ADVANCE packets. Every accepted
clock acknowledgement must have matching epoch/sequence/requested target,
error zero, actual physical-stop flag and actual raw clock equality. Recheck the
stopped state; an elapsed host wait or an inferred instruction count is not a
stop witness. No independent QMP continuation may bypass the clock guard.

Boot the unchanged application before input BEGIN. Actual native anchored
identity, PSC configuration/FIFO and DMA descriptor readiness must pass the
existing source guards. A premature BEGIN rejection is a failed case, not a
reason to disable guards or force readiness. Early boot sensing remains absent.
Use caller-declared synthetic test origins and raw words. Any origin translation
is an explicit test input, applied identically to its finite-source control;
neither software-calibration inversion nor host time is a physical sensor map.

For every XTAI v2 BEGIN/COMMIT, retain the complete transmitted bytes and actual
received XTAK bytes. Check fixed sizes/version/reserved fields, connection,
device and clock epochs, exact sequence, first ordinal/count, requested and
actual stopped nanoseconds, flags, and the native 32-byte SHA256 against the
complete transmitted packet. COMMIT acceptance must arrive before sending the
matching clock ADVANCE. Require both actual clock STOPPED and input boundary
acknowledgements before the next transaction. There is no ordering guarantee
between distinct sockets; matching records from both are required.

An accepted COMMIT is not completion. At every boundary retain actual accepted,
started and completed ordinals, the active-frame and already-owned due-frame
state, both original eighteen-byte RX frames and descriptor/CITER chronology.
The first bounded payload test should stay within 64 source frames, so the
parent's 128 RX-example limit can retain both ports for every frame. Keep the
live and clock trace counts within their declared limits; omissions cannot be
discarded to call a record complete. Later longer coverage requires its own
complete observation strategy, not a larger acceptance claim from sample rows.

Use identical explicit raw fixtures for finite-parent, candidate finite-source
and candidate queued-source cases, repeated twice each. Compare complete raw
wire histories, supplied words and actual RX payloads, original consumer results
and finite read-only Toolkit replies with native return chronology. Compare all
five literal/parsed terminal records and complete private NAND at the joined
boundary. Expected Toolkit values must come from the declared raw fixture and
original software path; they do not prove fitted terminal calibration.

The positive queued run must finally demonstrate actual owned drain:
`accepted_last == started_last == completed_last`, no pending frame or due
owned START, no source/raw failure, no omitted diagnostics, and actual final
record receipt. The v2 contract has no END/disable command. A zero-count COMMIT
is legal only before the next declared sample is due. If native PSC completion
cannot drain in that interval, the finite positive gate fails; neither a clock
pause, process close nor a reset makes the outstanding frame complete. This
tail/continuous-session behavior is an explicit native prerequisite.

Retain every received byte, including final records and stream suffixes, before
claiming EOF. Each socket/pipe reader needs a finite deadline, actual peer EOF,
no unread partial packet, unforced shutdown, and a joined reader. RST/WinError
10054 is not EOF. The inherited accepted WRITE-cleanup callback selects only
`xtpanel`; it does not establish graceful close for new clock/input labels.
Their actual shutdown evidence is required, and a separate source correction
would need a separate lineage if those transports reset.

Run malformed/version/reserved/length, stale owner/epoch/sequence,
replacement, reset, input/clock disconnect and unsupported configuration cases
in separate instances. Preserve rejected packet/clock replies, actual stopped
state, final diagnostic and joined lifecycle. Deliberate fault cases are not
positive original-state or drain acceptance. Separately reject corrupted ACK
hashes in the host parser; XTAI has no supplied incoming checksum field. Do not
resume a quarantined owner.

Every actual START must equal its declared raw nanoseconds. The retained earlier
one-nanosecond late STARTs and 99,999..100,001 ns intervals remain failed cadence
evidence. A full original-state match or a correct engineering read cannot
override that result. Physical GPIO29 cadence, fitted converter scaling, AI3
utility-kW sensing, firmware-owned plant actuators, rational 60 Hz coordinator,
speed and per-core capacity remain separate requirements.
