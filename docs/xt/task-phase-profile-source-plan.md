# Original P2 task-phase observer source plan

The fourth proposal adds an optional, bounded observer around the captured P2 application's original file-watch and sleep instructions. It records Windows host QPC brackets, current vCPU-thread cycles and current-thread CPU counters. It changes no original firmware, application, settings, task loops, timer periods or electrical I/O. This is a source proposal with constructed controls; it has not yet passed a native runtime or overhead gate.

`XT_TASK_PHASE_PROFILE=1` enables the proposal. An absent variable, `0` or `off` emits no task-phase TCG helper calls. Enabled runs must have the existing panel callback: its 200th invocation performs one bounded masked check of seven original code sites before arming. A missing callback, changed base/code or unavailable host frequency leaves the observer unavailable. No new callback, timer, CPU dispatch or guest-clock read is added.

The captured application is `EG3500XTP2.out`, SHA-256 `baff2fe04b8cf173ea73259c9486389ad08e5d5e05ef3d15af87f25bf4994f13`. Three existing SPI functions establish its captured text base of 54968352. The selected task code is:

| Original symbol | Captured PC | Bytes | Observed source instructions |
| --- | ---: | ---: | --- |
| `Watch_File` | 57354540 | 484 | Entry and all three original returns |
| `parseGUID` | 57346056 | 396 | Entry and both original returns |
| `parseSendProcessSEND_FLEX_ICON_WR1_19514` | 57157124 | 108 | Before/after the original Watch call and before/after sleep |
| `parseReceiveProcessRECEIVE_FLEX_ICON_RD1_19142` | 57157232 | 108 | Before/after the original Watch call and before/after sleep |

The two loops retain their original `li r3, 0x1388` instruction and relocated `WGOS_SleepMillisec` call. The observer selects 15 exact nonrelocated PC/opcode events after the original instruction fetch. It adds no TB termination, I/O boundary or guest-state write. A compiled source/JIT gate must establish that behavior on the new executable; the source inverse is not that gate.

The buffer has a cumulative 1024-record limit across reset epochs. One vCPU producer reserves a slot with one atomic compare/exchange against a closed/epoch/count word, without retrying or waiting. The first existing diagnostic-stop or private-NAND storage-exit callback atomically closes the reservation prefix. The dump prints only committed rows and retains a count of unfinished reserved rows. The capped-event count is an atomic snapshot. Epoch exhaustion is permanent for that process. Enabled arm/check/poll/reset/dump assert the original BQL context. The independent review binds those contexts to the existing main-loop timer, MMIO, paused reset and exit-notifier call paths.

Each row preserves the epoch, event, PC, stack, LR, R3, CTR, actual host thread ID, thread creation counter, QPC brackets, thread cycles, kernel/user CPU counters, API success mask and API errors. These are inclusive vCPU measurements. Guest preemption, interrupts, synchronization, pacing and other tasks can occur between endpoints. Stack/LR matching does not identify an OS task. Sleep-to-return counters include work by other guest tasks. CPU counters retain their actual quantum, cycles are not converted to time and endpoint costs are not subtracted. No exclusive task CPU cost, Ready/Wait attribution, physical timing calibration or speed acceptance follows from these records.

## Frozen source evidence

| Artifact | SHA-256 |
| --- | --- |
| Fourth factory `scripts/emulator/xt/experiments/prepare-xt-task-phase-profile-source-fourth.py` | `fe56b2b26e118145fa827cf641a740932a67e34d696a09133d3aa57c0ea65599` |
| Fourth source receipt `profiles/ipic-task-phase-profile-source-agent-fourth/result.json` | `da96883e37f0423276c47bdadeec6578ae4524508e5bcfa50a4915a39c803f39` |
| Fourth counter helper | `d739cc0f53bc85c5d81533755f03f8d6b815ee9c3dfebc27889b6c54ef26eeb1` |
| Raw analyzer `scripts/emulator/xt/analysis/analyze-xt-task-phase-profile.py` | `5385724d48c8b9aa789234aa83ddd0c5d7c3f5587c15dbcfd19cf49e8508299f` |
| Fourth constructed controls `profiles/ipic-task-phase-profile-source-controls-agent-second/result.json` | `eddfa272be6c8f0ba9c6649dafa8a33819ccf96b51353ef7a769f226d2f04a13` |
| Independent selected-source review `profiles/ipic-task-phase-independent-source-review-agent-first/result.json` | `e09ad48f10d76a4ee1a02ed354453141c095bd3471b1023bf9fa55f791456783` |

Profile paths above are under `artifacts/xt-research/qemu/`. The source receipt contains all four complete parent-file inverses, the complete original helper inverse, original full bounded function bytes and masks, all 15 instruction events and every generated source identity. The fourth constructed controls passed 13 positive controls, 20 rejection controls and ten producer/dump source-model interleavings. Their counter/frame numbers are constructed fixtures. They do not establish native C concurrency or overhead. Earlier receipts and helpers remain unchanged, including the first proposal's publication gap and its original output limitations.

The inherited compiler diagnostic for `translator_ldl_end` writing eight bytes into a four-byte instruction-fetch destination remains unresolved. The original caller supplies a four-byte destination and generic clamping only reduces the requested size, which provides a source explanation for the unreachable eight-byte branch on that path. The original aligned ROM instructions and source offset models are finite evidence, not compiled memory-safety proof; the observer does not suppress or rewrite this warning.

## Required native gates

A new build needs its own complete source/profile/runtime identities and descriptor, original state/reset/ROM/JIT gates, owned unforced shutdown and actual panel/transport lifetime. The original five terminal groups and full private NAND must still match the captured reference. Parent or SINGLE-helper successes cannot substitute for these gates. Original float helpers remain required.

The frozen analyzer takes explicit case, reference and source-receipt SHA arguments. It currently accepts the original 60-second diagnostic with owned unforced exit 3. It verifies all five literal and parsed terminal groups, unchanged complete captures, the exact initial seed and complete final NAND equality before reading raw phase rows. Its function and loop pairs preserve unmatched or unavailable endpoints. QMP-quit capacity output requires a separate own exit-0 gate rather than relabeling an exit-3 report.

After those gates, compare the same new executable with the observer off and on under balanced, pinned trials. Keep host QPC, thread counters, affinity, final state, raw output and lifetime evidence. Measure observer cost directly. If active instrumentation changes correctness, timing, transport or lifetime, those observations remain unavailable for a performance conclusion.

Root subsequently copied the complete selected IPIC/SEH parent and applied the
fourth observer with the previously frozen panel WRITE cleanup. Exact receipts
are `profiles/task-phase-profile-source-copy-root-first/result.json`, SHA256
`e5b1fe2b6c0c5978fed133aea9bba70f4de02141d4b919f5095dff9d0acde6d3`,
and `profiles/task-phase-profile-source-applied-root-first/result.json`, SHA256
`1922d1caa6ca70b5c3abd0042537c3363da4e9a1579e03fed77d32619e3cb1f2`.
The separate none-only selector was explicitly applied; receipt SHA256 is
`06bac72466282001c6527d6f0a58f4c054e39368f21530c7377d85b9de704b81`.

The first complete compiler attempt stopped at step 1274 of 1289: the observer
included the absent `exec/address-spaces.h`. The actual parent provides
`system/address-spaces.h`. The failed source tree, build directory and complete
log remain preserved. Log `profiles/task-phase-profile-build-none-first-20261003.log`
has SHA256 `dde0454d6ed2a6f47f0e49baf7c0e5e0f7c996e734af32c464c66d286d1f5cbf`.
No runtime manifest, executable acceptance or native firmware run is inferred
from this attempt. The compatibility correction requires a bound source
successor and its own successful build/native evidence.

## Corrected fifth source and second build namespace

The fifth source replaces only the invalid include with explicit
`qemu/atomic.h`, `system/memory.h` and `system/address-spaces.h`. It retains
the complete fourth factory inverse and the complete original counter-helper
inverse. Actual parent-header and Windows SDK reads bind eight direct includes
and 24 declaration/include chains, including `QueryThreadCycleTime` through
`windows.h` / `winbase.h` / `realtimeapiset.h` with the parent's Windows 8 target.
This is source compatibility evidence, not a successful compiler result.

| Corrected artifact | SHA-256 |
| --- | --- |
| Fifth factory `scripts/emulator/xt/experiments/prepare-xt-task-phase-profile-source-fifth.py` | `0dd155a8044fb213a1157af25c5a6e94e039afdf1a5b0deb1d0e5e5d59c934bb` |
| Fifth source receipt `profiles/ipic-task-phase-profile-source-agent-fifth/result.json` | `3b307e9fe355fd23f5ee2fd1d48a1ce37bfe2378b494299d652964f1deb396ff` |
| Actual include audit `profiles/task-phase-profile-includes-agent-first/result.json` | `28dd2d085fa7bfea11a3e36f4dd252e0925d05635d681e67885d8741a7301772` |
| Fifth constructed controls `profiles/ipic-task-phase-profile-source-controls-agent-third/result.json` | `a0735ce200ebd37420b7312517e007d1fe173e45f6fb17292404cd5ee7d36624` |
| Second composition `profiles/task-phase-panel-source-agent-second/xt-task-phase-panel-source.json` | `cba7804745850e1b2dd2860ee0a03e5bc9f1806f609881cd5e4f3ec0da11fc3a` |
| Second source verifier `scripts/emulator/xt/verification/verify-xt-task-phase-panel-source-second.py` | `575ce7669b44dea9c68988af133ec7b0268886c2fe8e807d28fdb4ade4a7bc02` |
| Second root-copy entry `scripts/emulator/xt/experiments/copy-xt-task-phase-panel-root-second.py` | `805e376d4d07c460c033bbb50489df0470ab78169706b725ad3945901c470457` |
| Second none-selector entry `scripts/emulator/xt/experiments/prepare-xt-task-phase-panel-selector-second.py` | `70ee2296979aa0bc5d71b0f7e53b47a0187949ba6da7030b6083ebc254e34233` |
| Second native admission entry `scripts/emulator/xt/verification/verify-xt-task-phase-panel-native-second.py` | `1dc8b505f976f9cb723706322e09999a217867e7e2292997477e26ea093e929b` |

The target is `qemu-11.1.1-task-phase-profile-second`, feature
`task-phase-profile-second`, build `task-phase-profile-second-v1`, profile
`pgo-task-phase-profile-second-v1` and package
`windows-task-phase-profile-second-none`. The source proposal preserves the
first failed log and all earlier receipts. The separate selector retains the
first feature and all current shared-script bytes through complete inverses;
it accepts only a fresh untrained `none` build. The root-copy, source verifier
and selector were emitted without copying, applying or compiling source.

The meaningful native admission matrix uses the original real panel callback
and owned reader in every matching cleanup reference, default-off, zero, word
off and enabled case, twice each. The original 60-second diagnostic must exit
unforced with code 3, retain all five exact literal and parsed terminal groups,
match complete initial and final private NAND and produce actual panel EOF
with all reader, writer and child joins. A reset, ROM or arithmetic test using
the original panel-less command cannot exercise the observer's arming path;
its prior acceptance is only prerequisite provenance.

Enabled admission requires actual original anchor checks, raw records confined
to the 15 selected PCs, all 12 event kinds on the actual owned vCPU thread and
complete available inclusive Watch, GUID, two work-loop and two sleep-call
pairs. It preserves capped, incomplete and unmatched endpoints. It does not
require all 15 distinct return PCs to execute. The reader records literal
socket errors: Windows reset 10054 remains a failed transport, never EOF.
Only read-only original QMP capability/status/CPU queries are written; no
guest clock, CPU register, memory, pause or forced task commands are added.
The new executable, source, compiler, complete log and runtime descriptor must
be captured explicitly before this workflow can launch a guest. Source-plan
emission is not native, overhead, speed or physical parity acceptance.

Root's corrected second build completed all 1289 steps. The complete log
`profiles/task-phase-profile-second-build-none-first-20261003.log` has SHA
`9a1951e77f7366f1d3089259fa4811235b4d440231c9dd73708a1c82a32dd17c`;
the executable has SHA
`607303f594585c9029944f186bf5a830c10c11e12b820c146edc9ab893ed22d5`.
The first descriptor capture refused quoted Meson compiler arguments before
any guest launch. A separate third capture parses those actual command tokens
without changing the commands or optimization requirements. The admitted
descriptor `profiles/task-phase-profile-second-actual-runtime-bindings-root-second/runtime-bindings.json`
has SHA `445901f7e9f9a6035ca046d8bcab196ee418743055b54bd885715ab290412e06`.

The actual panel workflow joined and preserved its failed result at
`profiles/task-phase-profile-second-panel-native-root-first/result.json`, SHA
`16f6f1c2a44a49be47e8b77af364a03598ebc368fd6cfe0356dd1ee53bd15326`.
Both reference runs and all six default/zero/word-off runs passed their original
state and owned-lifetime checks. The first enabled child completed, but its
profiler metadata reported `checked=true`, `armed=false`, `mismatch_site=1`,
`used=0`, epoch 2 and QPC frequency 10000000. The remaining enabled case was
not attempted. No phase costs or overhead acceptance can be drawn from zero
records. The strict original anchor gate remains unchanged; actual read-only
code bytes and startup-address provenance must resolve this mismatch first.

The subsequent owned code-read diagnostic joined and passed all original five
literal/parsed terminal groups and complete initial/final private NAND checks.
Its result `profiles/task-phase-owned-code-read-native-root-first/result.json`
has SHA `cb44db5c0de2ed0e6ea31cb41925044c6d04208e843da5a2203582b6adf5c750`.
At actual panel markers 20000 and 59000 ms, the old physical site contained
the same different 84-byte sequence, with 64 checked byte mismatches. The
post-point physical RAM capture contains one common three-anchor base,
54972448, exactly 4096 bytes above the prior base. All seven complete masked
original functions match at their original relative offsets from that base.
The failed old observer remains unchanged and unavailable for cost analysis.

Both attempted CPU-debug `memsave` reads returned the actual invalid-address
error and produced no memory file. This does not establish the current
instruction mapping: PPC debug translation tries current data and instruction
MMU paths, and a nonresident software TLB entry can miss. The physical dump
alone likewise provides no general loader or virtual-address resolver. A
separate fixed-base observer for this exact captured startup must retain the
existing translator's exact `(pc, fetched opcode)` event guard, all original
relative offsets/opcodes and strict seven-function anchor gate. Its own actual
enabled events and original-state comparisons remain required. No guest
clock/CPU-register/memory write command, profiler-gate relaxation or timing
acceptance was added by the diagnostic.

The separately built fixed-base observer and its two enabled original-state
runs subsequently passed. The complete build, actual ten-case acceptance,
inclusive task intervals, unresolved endpoints and current-build Windows
host samples are recorded in [the fixed-base findings](task-phase-profile-fixed-base.md).
The old failed observer remains preserved. The new samples point to translated
block lookup, memory translation and interrupt handling for the next performance
experiment; neither file-task replacement nor skipped guest work is justified.
