# P2 live stopped-window wire gate

This separate source runner preserves the frozen ninth machine/helper and all
earlier source, parser and failure records. It makes no compiler, full copy or
guest call without explicit root `--run`. Default emission reads only bounded
source, descriptor and result records. Full actual runtime, original captured
NAND, immutable private seed, all ten source files and retained six-state raw
artifacts are rechecked when execution is explicitly selected.

`verify-xt-p2-ac-live-wire-native.py` pins actual runtime descriptor
`9022e341504ec0927d9ff79bf7e86c420174ec6f3b41a265a37b8849c7fadc2f`
and the actual six-state result
`958118cd092d8e91803dd854ae02481092704bd597ab5ceea10df6a94d2e2b57`.
That prerequisite completed reference, default-off and explicit-inactive twice
with native unforced exit 3, all five literal and parsed terminal groups and
complete initial/final NAND equality. The successor original-state driver
`f16f8c38...` and ownership helper `b105d4e5...` remain unchanged. The earlier
metadata-bound failure is preserved. The full build retained its original
warnings; this work does not claim a warning-free native build.

The live gate uses two independent owners with fresh seed copies and separate
panel, clock and input loopback channels. Under `-S`, QMP stdio supplies actual
prelaunch/paused rechecks. The host sends the original clock BEGIN, advances to
the caller's declared boot boundary, admits a raw BEGIN and COMMIT, then waits
for both actual physical clock STOPPED and input boundary acknowledgements.
No QMP continuation command can bypass the guard. Input ownership comes from
the observed HELLO; the host does not assume the native reset/device epoch.

The caller must explicitly identify a JSON raw input with its complete SHA256.
It declares 64 frames, eighteen raw 16-bit words each, absolute virtual
nanoseconds and an exact 100,000 ns cadence. The final boundary follows the last
sample and precedes the next possible sample. All supplied packet bytes and
actual 112-byte XTAK/64-byte XTCA replies are retained, including native packet
SHA256, epochs, sequence, ordinal/count, actual time, raw instruction count and
flags. Admission is checked separately from completion.

The native source still decides readiness through its unchanged anchored
original code, PSC/FIFO and DMA descriptor guards. A rejected BEGIN fails the
case; the harness does not force readiness or retry a quarantined owner. The
source's zero late-START counter and exact min/max interval are required. Both
complete eighteen-byte port RX records for every ordinal, actual destination,
CITER decrement/wrap and payload are required. Thus the first gate retains all
128 native RX examples rather than treating sample rows as a whole history.
Clock due/stopped traces must match wire instruction counts and exact targets,
with no instruction between those witnesses. No nanosecond tolerance exists.

The final boundary must actually report
`accepted_last == started_last == completed_last == 64`, no active or due frame,
no raw/source error and no omitted diagnostic. The v2 native contract has no
END/disable command. A future continuously queued plant loop and its tail drain
remain separate work. If the existing SPI timing cannot drain before the next
declared source deadline, this test fails; it cannot substitute a reset, clock
pause or process termination for completion.

After drain, the bounded phase requires actual QMP quit ACK, unforced joined
exit 0, every raw socket/pipe reader joined, actual peer EOF and no partial or
unconsumed record. Readers have a shared finite deadline and nonblocking owned
pipe reads. RST/WinError 10054 remains an error. QMP quit does not execute the
original source END hook; the runner records no END rather than inventing one.
Independent source, partial original terminal and full joined NAND observations
are retained even if another transport gate fails. Repeat acceptance compares
complete RX rows, panel bytes, observed original literal/parsed records and
whole initial/final NAND. It does not compare a bounded quit to a full 60-second
firmware stop or claim missing terminal groups were observed.

Only `xtpanel` currently has the accepted WRITE-cleanup callback. Actual graceful
EOF on `xtclock` and `xtinput` is an unproven mandatory prerequisite. This source
runner makes no native cleanup change. A failure needs its own retained source
and transport correction, not EOF normalization.

The constructed control report
`profiles/p2-ac-live-wire-source-controls-agent-second/result.json` passes
14 positive contracts and 37 rejected mutations. It covers fragmented packets,
owner/epoch/sequence changes, hash/schema corruption, active/due tails, one-ns
misses, missing/wrong RX data, duplicate JSON, partial original terminal lines
and incomplete six-state prerequisites. No socket, compiler or guest was used;
this does not prove actual GLib checksums, native DMA, readiness, EOF or cadence.
Its example raw words and times are explicit synthetic test inputs, not site
calibration. The first incorrect caller-SHA emission and its before-launch
failure remain in the first plan folder. The second driver bytes are preserved
before the separate independent-check reporting correction; the third plan
binds the final driver.

Root execution, after source review and while the native/compiler slot is idle:

```
artifacts/xt-research/toolchains/msys64/ucrt64/bin/python.exe -B scripts/emulator/xt/verification/verify-xt-p2-ac-live-wire-native.py --source artifacts/xt-research/qemu/profiles/p2-ac-live-wire-source-controls-agent-second/controlled-raw-input.json --source-sha 98694c36f7e8f58373d2f05e620a3a3ab8b96028efa696dba11958162bbf39fd --output artifacts/xt-research/qemu/profiles/p2-ac-live-wire-native-root-first --run
```

The chosen example origin is an explicit raw test input; root can instead supply
another correctly bound declaration. No fitted converter scale, AI3 utility
kW, physical GPIO29 route, relay polarity, engineering-unit actuator, live C#
plant connection, dozen-device performance or complete physical parity follows
from this bounded gate. Earlier recorded one-ns cadence failures stay failed.
