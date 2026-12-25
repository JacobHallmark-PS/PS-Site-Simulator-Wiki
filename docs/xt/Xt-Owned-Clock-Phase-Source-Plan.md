# Owned clock phase source proposal

This isolated C# 5 proposal decodes and constructs the original 64-byte XTCB v1 commands and decodes literal 64-byte XTCA v1 replies. It does not change the shipping simulator, select a firmware build, start a guest, dispatch a plant step, or accept a native transport. The current source record is `artifacts/xt-research/qemu/profiles/p2-owned-clock-phase-source-agent-second/result.json`; the first record and its frozen C# copies remain preserved. C# compilation and the constructed C# controls remain pending in both records.

The protocol authority is the frozen cleanup source's `hw/ppc/xt-clock-barrier.h`, `hw/ppc/xt-clock-barrier.c.inc` and `qapi/run-state.json`, plus `scripts/emulator/xt/xt_p2_ac_live_wire_second.py`. The record binds every file by SHA-256. The actual native states are prelaunch = 6 and paused = 4; other states remain diagnostic values. Command and reply objects keep private literal byte copies and expose copies. Rejection packets retain zero identities, unavailable UINT64_MAX fields and arbitrary raw target/runstate values rather than being silently rewritten.

`XtOwnedClockPhaseLedger` adds the stricter host ownership contract used by the third Python session. A fresh owner begins at actual stopped prelaunch, sequence 1, target 0 and a strictly newer clock epoch. An advance has the same epoch, exactly the next sequence and a strictly later even target. The 2 ns grid belongs to the frozen shift = 1, sleep = off configuration; odd target values remain valid native command syntax. One request is outstanding. A matching XTCA must report the exact target as its literal actual time, supported native stopped state, zero error, available raw instruction count and consistent pace-origin availability. There is no timing tolerance, time rebase, host pacing-origin adjustment or internal debt reset.

Arbitrary fragments of a reply stay with the current outstanding phase. A partial reply cannot finish it. Extra bytes after a complete reply, whether in that read or a later read, poison the attempt. EOF cannot forgive a pending request or partial reply. Stale reader and reset calls cannot alter a replacement owner, and the epoch high-water survives reset and EOF. Raw instruction count cannot retreat within a session. A new ledger object represents a distinct native device lifetime; the same native device must retain its ledger through reset/reconnection.

`XtDeviceConnectionToken` has a private constructor and a factory that always returns a new object. `Begin` atomically claims its clock session once. A retired token A cannot become current after A fails, B succeeds and B fails, even if the caller supplies a newer epoch or a new ledger. No historical token registry is used. The future actual coordinator must store one readonly token per actual connection and claim the clock session before exposing any endpoint. If that claim fails, it must not begin or reactivate the frozen panel framer, the input owner, their callbacks or a plant phase. The token remains an object usable with the unchanged panel framer.

`XtExternalPhaseValidation` deliberately records a trusted coordinator's assertion and immutable literal evidence. It binds the current owner by reference and the exact epoch, sequence and target. It does not independently decode or prove input admission, request hashes, input conservation, output stream prefix/history, a fresh service record, or XTOB. The coordinator must obtain those proofs through the independent input and output validators before constructing these objects. Separate input and output objects are both required to consume an advance diagnostic. A clock reply alone never releases it. Every returned `XtClockPhaseDiagnostic` reports `PhysicalPlantAuthority = false`.

The sole per-device coordinator must hold its own lock across the actual reader token, actual QMP query, input validator, third Python-equivalent output session, clock ledger and `XtOwnedPanelFramer`. It must require an empty actual panel framer before consuming a complete rendezvous and again before arming the next advance. If either validator, reader or framer fails, it invalidates the clock owner. This isolated ledger's lock covers only its own state; it is not a substitute for that combined ownership lock.

The source verifier performs a small Python reference comparison of the C# test's independent literal command vector and preserves native rejection diagnostic fields. This is a source binding check, not execution of the C# implementation. It writes fresh frozen C# copies and a root-only compile plan:

```powershell
& artifacts/xt-research/toolchains/msys64/ucrt64/bin/python.exe -B scripts/emulator/xt/verification/verify-xt-owned-clock-phase-source-second.py --output <fresh-workspace-profile>
```

Root compiles the exact bound sources with the existing .NET Framework compiler, preserving diagnostics, into a fresh controlled-test output. The source order is:

1. `scripts/emulator/xt/XtDeviceConnectionToken.cs`
2. `scripts/emulator/xt/XtClockBarrierCodec.cs`
3. `scripts/emulator/xt/XtOwnedClockPhaseLedger.cs`
4. `tests/XtOwnedClockPhaseLedgerTests.cs`

The options are `/nologo /langversion:5 /target:exe /main:XtOwnedClockPhaseLedgerTests /r:System.dll`. Root then runs that executable and retains its exit code, stdout and stderr. Its controls use declared constructed packets and opaque externally attested test evidence. They do not claim actual XTAK/XTOP/XTOB validation or original firmware acceptance.

The controls cover an independent big-endian command vector, all contact banks, immutable bytes, full-width diagnostics, the exact 2 ns grid, every split at 1 through 63 bytes for READY and STOPPED, independently ordered completions, stale/cross-device ownership, once-only consumption, epoch/sequence bounds, actual native stopped states, a 1 ns stop error, instruction-count retreat, native pace-origin bits, partial EOF, reset high-water and extra-byte rejection. They also cover A/fail/B/fail/A rejection with fresh B accepted and exactly one winner from two competing clock claims. Actual per-device input/output codecs, actual readers and EOF joins, private NAND and terminal comparisons, physical calibration and fleet shared-time publication remain required integration work.

Root subsequently compiled the four exact bound sources with C# 5 and ran all
1193 constructed controls successfully. The immutable compiler, executable,
stdout, stderr and source identities are retained in
`profiles/p2-owned-clock-phase-controls-root-first/result.json`, SHA256
`7d06a422917fb009e1e47c0d8ba903be4cd48227217cb1795cebd644fe07a9b9`.
This result executes the C# research seam; it does not launch firmware or add
the seam to the shipping application.
