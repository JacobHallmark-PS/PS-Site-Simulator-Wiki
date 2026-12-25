# P2 per-device panel framing seam

3 October 2026. Isolated C#5 research sources only. No C# compilation, socket,
guest, shipping startup, default, setting or plant ownership change is accepted.

`scripts/emulator/xt/XtOwnedPanelFramer.cs` owns bounded fragments and immutable complete
XTTM, XTFB, XTOP and XTOB packets for one actual process/reader token. It checks
the original header extents, framebuffer format and reserved fields, retains
ordered packets, reports partial and queued bytes, and latches failures instead
of replacing a healthy owner or dropping accepted records. Existing
`XtRawOutputDecoder.cs` and `XtRawOutputOwner.cs` remain unchanged; drained XTOP
packets go through their semantic validation. Framing availability does not
authorize an equipment or clock command.

The independent constructed review of the second Python output owner preserved
a phase-ownership failure at
`profiles/p2-output-owner-partial-frame-independent-agent-first/result.json`,
SHA256 `b780e2b336bc158c51fff88e2f1adae484933a8c9712f3f695db2ebf2036c578`.
A partial service header received after the first witness could be completed
under the next ADVANCE. This is a host predicate failure, not an observed native
firmware failure. The isolated C# framer requires complete, consumed panel bytes
at both phase transitions. The coordinator must call `RequireFrameBoundary`
while holding its own ownership lock before consuming a complete rendezvous,
and again before arming the next ADVANCE. A failure remains unavailable; a caller
cannot complete the old fragment and continue the same session.

`tests/XtOwnedPanelFramerTests.cs` contains controlled framing, packet immutability,
same-millisecond pulse order, old-owner exclusion, malformed format/EOF and
packet/byte capacity checks. Every partial XTOP extent from 1 through 111 bytes
is tested at consumption and at the next ADVANCE seam. These are source-level
test cases awaiting the root-only compiler slot. The source plan is
`profiles/p2-owned-panel-framer-source-plan-agent-first/result.json`, SHA256
`d352ddf599165a751168c34305ed5f75cb634e3d6e3ce5771274ea578edd8c5e`.
Its four C# sources, compiler options and exact identities are explicit.

The next transport owner needs strict XTCB/XTCA v1, XTAI/XTAK v2 and XTOB semantic
codecs, one serialized writer and one outstanding phase ledger per device.
Start the private NAND process with `-S`, connect and drain all owned channels,
accept the stopped output prefix, and recheck QMP prelaunch before clock READY.
Once actual original input readiness is present, require complete raw COMMIT
admission before its matching ADVANCE. Match input conservation, contiguous
output service, XTOB and actual XTCA STOPPED before authorizing another phase.
Graceful QMP quit, literal peer EOF, joined readers/writers and storage completion
must precede process replacement. Reader threads publish diagnostics and
receipts; they do not call engine or breaker methods.

The shared instructor coordinator must publish a new plant time only when every
current device has closed its matching boundary. Requested raw nanoseconds,
actual raw nanoseconds and completed 1 ms plant ticks stay separate. The current
strict clock composition does not establish the full rational 60 Hz step or
reverse-step contract.

Current shipping `XtFirmwareProcess` still starts a free-running panel process,
sends K/D/P/R independently, and has no QMP/clock/input session or owned joins.
The new framing seam is outside its shipping source list. Physical AC phase and
terminal transfer, utility analog calibration, MPU and output conditioning
remain explicitly unavailable. Numerical raw fixtures remain labelled raw
fixtures; current firmware settings must not be inverted into a guessed physical
mapper. Native composition, physical plant control and sustained fleet speed
remain separate required evidence.

Root has now compiled the exact four planned sources with the Windows framework
compiler using C# 5, then executed the resulting controlled-byte test program.
All 2385 framing checks passed, including immutable ordered packets, malformed
input/EOF, bounded queues, stale ownership and every partial XTOP extent at both
phase transitions. All four source hashes stayed unchanged. Compiler and test
stdout/stderr plus the actual executable/compiler identities are retained in
`profiles/p2-owned-panel-framer-controls-root-first/result.json`, SHA256
`ec8402cd7093a6c11d4a5bd027b248f57ff5fabd9ccc7cd97d2d44db0fc6be59`.
This accepts compilation and constructed framing controls only. Actual socket
ownership, QMP/input/output coupling and shipping integration remain pending.
