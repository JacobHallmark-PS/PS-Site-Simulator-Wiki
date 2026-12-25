# Continuous P2 output phase research seam

`scripts/emulator/xt/XtContinuousOutputPhaseLedger.cs` is a separate successor to the
compiled bounded output ledger. It retains the original decoder's strict
sequence, counter, raw-state, pulse, connection and lifecycle validation.
Completed phase records are retired after consumption. The 8192-record limit
applies to one outstanding phase rather than the entire connection.

One incremental SHA-256 consumes every literal XTOP record in order. Its full
canonical stream digest becomes available only after the complete healthy
final record and actual owned EOF. A phase proof instead retains its literal
records, first/last sequence and explicitly named phase digest. Its cumulative
stream hash is unavailable until final EOF. A phase digest never substitutes
for the original complete stream digest. Cryptographic state is disposed on
failure, final EOF or explicit disposal of an unfinished owner.

Source identity is SHA256
`6c0c54e3a6649ad32cbccfb46bc0e921612b8454e5af4242c63fb630a861e5f8`.
The exact seven-source controls plan is
`profiles/p2-continuous-output-phase-controls-source-agent-first/result.json`,
SHA256 `9b18740910af672f127ef62b65f181a12815ac9d02843e93de163941b3361a7d`.
Independent source review is
`profiles/p2-continuous-output-independent-source-review-agent-first/result.json`,
SHA256 `307b0539031c6b6a21c4a48820e5e799ac0eba20abe327da26909005990755ed`.
That review is a bounded source inspection, not an executed lifetime test.

Root compiled the exact C# 5 controls and passed 287515 native-capture replay
and constructed continuous checks. Both actual 305-record native captures
replay unchanged, with strict framing and rejection controls. An additional
10000 constructed phases retain three original pulse/service records while
pending and zero after consumption, across 30003 total output records. The
final canonical digest matches an independent full-stream SHA-256. These
constructed phases are expressly distinct from the actual firmware captures.
Actual compiler/executable/log identities and unchanged bindings are retained
in `profiles/p2-continuous-output-phase-controls-root-first/result.json`, SHA256
`f1d6b77fb6f85f33cb7827b3fcd6618ddc05b66b05518be03091ea4b095de9bf`.

No new firmware, socket or physical output ran through these controls. The
shipping application and the separately authored bounded device coordinator
still use their original source lists. Actual transport ownership, continuous
input/output operation, per-core capacity, physical conversion and plant-time
publication remain required integration work. Every proof retains physical
plant authority as false.

All profile paths above are under `artifacts/xt-research/qemu/`.
