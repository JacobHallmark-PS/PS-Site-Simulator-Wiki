# Owned P2 output phase research seam

`scripts/emulator/xt/XtOwnedOutputPhaseLedger.cs` implements the frozen third Python
output session in C# 5, using the already compiled panel framer, original raw
output decoder and clock codec. The sole future transport coordinator creates
one instance for each actual connection after claiming its readonly clock
token. This seam owns no socket and performs no equipment command. The
coordinator must hold its combined lock across its actual readers, clock
ledger, input validator and this output ledger. Multiple independently created
ledgers for one connection are outside that contract.

The ledger requires the actual two-record stopped prefix and stopped prelaunch
recheck before clock READY. Every advance must have complete current framing,
a fresh immediately preceding same-stream service record, an exact current
XTOB witness and the separate exact XTCA stopped reply. All original contiguous
raw output records and pulse changes remain validated. A complete clock reply
alone cannot release the phase. Partial panel bytes block consumption and the
next advance. Reset, missing records, changed epochs, unexpected final records
or transport failure poison the lifetime. Shutdown requires all phases
consumed; EOF requires the complete healthy final output record.

The diagnostic proof retains immutable actual command/reply/witness bytes,
the ordered phase output records and the complete output-history SHA-256. Its
clock validation is explicitly typed as output evidence. Physical plant
authority remains false. The original 8192-record bound remains a finite
research limit; this is not yet a continuous fleet transport or physical relay
interpretation.

The frozen native source is
`profiles/p2-live-output-composition-second-wire-native-root-first/result.json`,
SHA256 `d82e6012117071d856662580627864d63884d7b913bd55f2456088c5efc32fb7`.
`prepare-xt-owned-output-phase-controls.py` verifies both complete actual panel
captures, actual EOF and joined shutdown, all four original clock requests and
replies, all same-stream witnesses, all 305 output records and every complete
history hash before emitting literal derivative fixtures. It changes no native
capture and performs no normalization.

The first test proposal attempted to pass a complete 2.49 MB captured segment
as one chunk despite the existing 2 MB receive bound. Before any compilation,
all seven exact first sources were preserved in
`profiles/p2-owned-output-phase-source-root-first/source-freeze`, with an
additional preservation receipt. The second test proposal feeds those same
literal bytes in bounded chunks. The ledger source is unchanged, SHA256
`a7206a63bb80281904f8266dc589ce5faf56f9ce4700a07a7a9c053bf3bc637b`.

The second source/fixture plan is
`profiles/p2-owned-output-phase-source-root-second/result.json`, SHA256
`15cb5c850bb91fdcc818f558a42d563ca3ea8fac116f057982180155431e4677`.
Root compiled its exact seven sources with the existing .NET Framework
compiler in C# 5 and passed 37705 actual-capture replay and constructed
rejection checks. The compiler, executable, logs and unchanged source bindings
are retained in `profiles/p2-owned-output-phase-controls-root-first/result.json`,
SHA256 `b598c6ea5edb6a5030b71b8d2ce877e0641f4e4a9be70b316c1b8a32ed1f47b0`.
Both native repeats replay with either receipt order and every initial split
from one through 111 bytes. Negative controls cover actual-owner mismatch,
duplicate capability, pending/unsolicited phases, wrong time/runstate/epoch,
nonadjacent or reused services, every witness payload byte and all partial
post-witness output extents. These controls run the C# implementation against
retained bytes; they do not launch new firmware or change the shipping source
list. Actual owned sockets, input validation, shared site time, physical
calibration and full fleet operation remain integration work.

All profile paths above are under `artifacts/xt-research/qemu/`.

Independent source review passed at
`profiles/p2-owned-output-phase-independent-source-review-agent-first/result.json`,
SHA256 `04a4ec82f7851b301d3360452e50ff6a2701debf24179773f101aef488308b53`.
It independently reconstructs both complete native panel streams from the
literal derivatives and verifies every history hash, adjacent service/witness
and exact independent clock coupling. It binds the actual compiled result
above; it performs no new compilation or guest run.
