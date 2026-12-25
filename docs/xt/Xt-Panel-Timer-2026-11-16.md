# Native panel performance and input follow-up

The transport and an isolated native timer optimization are implemented, with
substantial measured two-panel improvement. Complete live sensing, Walmart P1
mapping and sustained full-speed acceptance remain unresolved. The profiled
candidate failed the exact-state acceptance gate and was not promoted.

This continues [the transport work](Xt-Panel-Transport-2026-11-16.md). The local
Strata model remained unloaded throughout these builds, tests and measurements.
The excluded directory and its recompilation tree were not used. Existing source
edits and firmware packages were preserved; nothing was committed or released.

## Isolated timer change

The original instruction-counted CPU path wakes every virtual timer list,
including empty lists. The retained [timer research](Xt-Empty-Timer-Research.md)
suggested a useful optimization, but its old profiled executable also contains
other source changes. Its two-panel 100.0%/100.0% result is therefore exploratory,
not evidence attributable solely to the timer filter.

`prepare-xt-panel-timer-source.py` copies the current local native source tree
into a separate tree, records every copied file's hash, and changes four files.
The filter uses the existing atomic timer-head check and original notification
callback. It applies only to the selected sole XT CPU outside record/replay.
Nonempty lists, other clocks and CPU contexts retain their notifications. Main
timer execution, insertion/rearm notifications, guest firmware, instruction
timing, contact pin mapping and control semantics remain unchanged.

The separate build is opt-in through `XT_EMPTY_TIMER_NOTIFY=1`; default is off.
The shipping executable and bundled runtime have not been replaced.
`build-xt-panel-timer.ps1` produces the separate runtime and hash manifest. It
supports ordinary, compiler-profile generation and profile-use builds of this
same source; profiling changes compiler decisions, not guest timing options.

The untrained candidate executable SHA256 is
`c44d809cf95057211f3e2ce3b700663dbcc19ff8619675ad410b3041c15d352a`.
Its build completed with three existing-source warnings: a Python escape-string
warning and missing prototypes for two translator diagnostic functions. None
is in the four changed source regions.

## Verified behavior

- `test-xt-panel-timer.py` extracts the actual notification/routing function
  bodies. They passed 10,000 ownership/list combinations, other-clock fallbacks
  and concurrent insertion after an empty-head snapshot. Queue insertion is a
  fixture stub; this is not a complete allocator or weak-memory proof.
- `verify-xt-panel-timer.py` passed six fixed twenty-guest-second runs: two
  shipping references, two candidate-disabled and two candidate-enabled runs.
  Complete `XT_STOP`, `XT_WATCHDOG`, `XT_MSCAN`, `XT_BOOT_LINE_HEX` and
  `XT_CALLCHAIN` records matched exactly without normalization. Enabled runs
  recorded both skipped empty lists and original nonempty-list notifications.
- Nine applicable native checks passed with zero skips, including MMIO,
  early ROM behavior, SPI, Ethernet reset, explicit stop, CPU handoff and both
  electrical states reaching all 23 original P2 contact filters. P1 full-app
  tests and P2 kernel-to-FTP identity tests require excluded captures and were
  not run. These checks do not establish complete controller functionality.
- Four native decrementer fixtures passed with the filter disabled/enabled,
  including a pending interrupt being delivered before the first instruction
  after enabling interrupts. All four exited at the diagnostic budget.
- The applicable full regression set passed: 26 main suites, then standalone
  P2 bundle, Toolkit lifecycle, panel write ordering, 52 transport assertions,
  scalar state, UI and clock verification. Protection, transfer and
  communications suites were included. A temporary adapter reused the existing
  engine/packs and corrected relocated test-script paths; it did not run the
  bundler. This is not a claim that the standard `build.ps1 -Full` completed.
  After the final persistence-status sentence, engine compilation/parity,
  the 52 transport checks and UI verification passed again.

Evidence is under `artifacts/xt-research/panel-transport-20261116/`, especially
`timer-validation/result.json`, `applicable-regression.log` and the fleet JSON
reports. The fixture and source receipts remain beside the separate native
build. Verification adapters record their original and adapted test identities.

## Two-controller measurements

Same Ryzen 9 7900X desktop and two visible offscreen P2 WPF panels as the original
observation, with separate Publix plants, live contact snapshots and remote-start
changes. Each run has 30 seconds of warmup. Native options remain
`shift=1,sleep=off,realtime=on`. No model, other simulator or regression workload
ran during these measurements.

| Native runtime / mode | Measured interval | Device 1 / 2 progress | Host CPU cores | Largest dispatcher pump gap |
| --- | --- | --- | --- | --- |
| Shipping runtime, final transport source | 30 s | 76.65% / 83.32% | 0.116 | 59 ms |
| Isolated candidate, filter off | 30 s | 78.68% / 83.34% | 0.09 | 24 ms |
| Same candidate, filter on | 30 s | 98.68% / 96.68% | 0.091 | 23 ms |
| Same candidate, filter on | 120 s | 98.51% / 100.01% | 0.090 | 24 ms |

The last run's lowest observed five-second progress ratio was 79.89%; both
devices had a framebuffer and continued contact writes. Timestamp reporting and
scheduling affect short intervals. This demonstrates a substantial bounded gain,
but does not establish both devices continuously at full speed, a busy company
laptop result, or six-controller capacity. CPU placement and the existing native
real-time pacer were preserved.

## Why inputs still appear disconnected

For Publix, the plant provider supplies 15 documented discrete inputs every
100 ms; eight remain unresolved. The queue, socket, native expander and original
input-filter paths are now exercised. A successful socket write is not an
acknowledgment that firmware consumed that particular snapshot. Existing sampling
can miss transitions shorter than its interval; no new coalescing was introduced.

AC voltage/current/frequency and auxiliary analog values have no accepted
physical converter bridge. [Physical sensing evidence](Xt-P2-Physical-Sensing-Evidence.md)
identifies original software consumers, while [response framing](Xt-P2-Auxiliary-ADC-Response-Framing.md)
still leaves the fitted converter, reference/front-end transfer, acquisition edge
and response pipeline unresolved. Software calibration is not proof of a board
transfer function. No guessed raw waveform or direct measurement-memory writes
were introduced. Firmware output ownership remains unavailable too.

Walmart constructs its P1 panel without a contact provider. The available bench
descriptor is application 2.17; Walmart's site configuration is 2.15. No matching
validated P1 pin/polarity map was established from the permitted evidence. The
P2 mapping was not copied into P1. The missing live AC/analog bridge and Walmart
mapping remain unresolved rather than being presented as fixed.

## Persistence result

`verify-xt-pack-persistence.py` tested the shipping native NAND bus in three
separate processes using the private extracted pack capture. Page 64 originally
read `0x57645772`; an erase/program changed it to `0x12345678` within that process;
reopening the base in a new process read `0x57645772` again. The base capture hash
was unchanged. Shipping firmware edits are therefore volatile, consistent with
the launcher's absent durable-NAND option and forced process termination.

The separate `windows-nand-safe-none` storage backend passed two valid and nine
invalid storage-format cases, real erase/program, joined exit and new-process
native reads. This verifies that research backend, not shipping persistence or
the firmware's complete Save Values workflow. It was not silently substituted
into the panel: stable per-device storage identity, graceful exit and original
Save Values/flush acceptance still need integration. The panel now explicitly
states that firmware-session setting changes are lost at restart.

The first shipping-persistence harness expected one qtest read response, but the
intentional stop-register read supplies a second zero response. The harness was
corrected and rerun; the successful evidence is
`persistence-verification-second/result.json`. The failed first harness output
is retained. Native storage behavior was not changed to satisfy the check.

The NAND seed remains SHA256
`629de86e968f4ba6588bd984b68994ff0094c76d9e0c68c8ca341c6526d42bd8`.
No physical-hardware parity score or internal release acceptance is claimed.

## Compiler-profile follow-up

The isolated source was also built with compiler instrumentation, then trained
by forty guest seconds of original P2 execution, recurring electrical contact
vectors and drained framebuffer traffic. It exited through its diagnostic
deadline, producing 709 profile files in 56.02 wall seconds. The private NAND
seed remained unchanged. Training is not a site-function validation.

The resulting profile-use executable SHA256 is
`9bb287511dc5e54a796dc27eac2e5227e552efc8724a95bfa8310d819fe8c7ba`.
Its build reported 178 missing-profile warnings for uncollected code, no profile
coverage mismatches, two existing prototype warnings and an instruction-fetch
size warning from inlined byte-swap code. The existing translator-bounds fixture,
adapted only to the current source location and without the excluded import-path
bootstrap, passed both profile-generation and profile-use runs: all 4,096 page
offsets, 1/2/4/8-byte destination canaries, four-byte caller, endian, page-crossing
and MMIO fallback cases. This bounded test does not turn a compiler warning into
a whole-program memory-safety proof. Logs and the retained fixture identify the
exact source and compiler workload.

The first profiled-candidate verification stopped because two unchanged shipping
reference runs differed at the twenty-second stop. A second run retained all six
comparisons and completed the independent checks without weakening the gate.
It again failed exact equality: the shipping reference itself varied, as did
candidate-disabled/enabled runs. Differences were stop PC/address and call-chain
records; watchdog, MSCAN, boot-line and NAND operation counts remained equal.
The reason for this baseline variation was not established. It must not be
attributed to profiling or dismissed as harmless without further evidence.

The profiled candidate separately passed all nine native/contact checks with
zero skips and all four decrementer cases. Its overall verification result
remains `passed: false`. Both failed comparison attempts and the successful
independent checks are retained in `timer-pgo-validation/` and
`timer-pgo-validation-second/`. This also limits what can be concluded from the
earlier successful six-run untrained comparison: it is bounded evidence, not
proof of generally deterministic firmware timing.

One explicitly exploratory profile-use WPF fleet run measured 99.993%/99.243%
over 120.008 seconds after 30 seconds of warmup. Native CPU use was 0.980/0.971
core equivalents, host use 0.091, largest dispatcher pump gap 45 ms and lowest
observed five-second ratio 81.884%. Both framebuffers and contact feeds remained
present (1,333/1,332 transport writes). This does not establish a dependable extra
gain over the untrained candidate or satisfy full-speed acceptance. The failed
state gate remains failed; speed measurements do not override it. The report is
`xt-panel-fleet-timer-pgo-exploratory.json`.

## Using the bounded untrained experiment

With Qwen unloaded, from the repository root:

```powershell
./scripts/emulator/xt/experiments/start-xt-panel-timer.ps1 -VerifyOnly
./scripts/emulator/xt/experiments/start-xt-panel-timer.ps1
```

The launcher verifies manifest hashes and the recorded applicable checks, then
selects the separate untrained runtime and filter only in the child simulator's
environment. Normal launches continue using the existing bundled runtime. The
launcher currently refuses `-Mode profiled` because that candidate's overall
validation failed. Hash verification was exercised; an interactive launch through
this convenience script was not exercised. The same runtime-selection mechanism
was exercised by the WPF fleet probes.

Rebuild and verification entry points are
`scripts/emulator/xt/build/build-xt-panel-timer.ps1`,
`scripts/emulator/xt/verification/test-xt-panel-timer.py`,
`scripts/emulator/xt/verification/verify-xt-panel-timer.py` and
`scripts/emulator/tests/measure-xt-panel-fleet.ps1`. The verifier requires explicit
private capture and fresh output directories. The measurement tool accepts
`-WarmupSeconds` and `-MeasureSeconds`; report the raw intervals as well as means.

Final checks reconfirmed the unchanged private NAND seed. Qwen was actually
unloaded: Strata health returned `loaded: false` and its model processes were
absent. No simulator, QEMU or fleet-probe process was left running. No busy-laptop
or six-plus-controller acceptance was attempted. This work remains a local,
partially verified improvement, not a complete live-controller replacement.

The subsequent [site wiring review](Xt-Site-Wiring-2026-11-16.md) records the
locally available Publix and Walmart drawings, exact terminal circuits, later
commissioning evidence and retained-unit health limitation. External wiring is
documented; internal analog conversion and native P1 routing remain separate
gaps. Its current-source contact checks passed without enabling an unproved
analog feed or changing controller timing.
