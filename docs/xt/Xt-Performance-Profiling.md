# XT performance profiling

30 September 2026. The acceptance requirement is original device functionality
at real-time speed for as many devices as the user's available physical cores
can sustain. An SMT sibling is not an additional independent physical core.
Lighter simulation, HMI and communications work may use efficiency cores where
measurements show adequate capacity. No device count is accepted solely because
the CPU has that many logical processors.

## Method and scope

Reference host: Ryzen 9 7900X, Windows, 12 physical cores / 24 logical processors,
one efficiency class. The original full P1/P2 NANDs execute without firmware or
settings modifications. P2 receives the verified static contact fixture; both
receive a restricted Ethernet backend and have their panel sockets drained.
These runs still lack full AC/analog/MPU sensing, loaded output feedback, site
settings, synchronized plant time and a shared site network. They establish
costs of the present bench workload, not complete-device acceptance.

The uninstrumented runtime SHA-256 is
`111e04eb318e00946c908811dd1b869d1f24eb06f57adc90b4850751686c8342`.
Each report records the actual executable hash. Measurements start after at
least 25 wall seconds and 20 guest seconds, and last 20 wall seconds in this
sweep. Guest progress uses monotonic host time and every panel timestamp.
Minimum five-second progress and missing-beat ages are retained per device.

Windows CPU recording could not start, even outside the sandbox: WPR returned
profiling-policy error `0xc5585011`. The fallback sampler only inspects the
processes it launches. It briefly suspends each thread, reads x64 RIP with
`GetThreadContext`, and resumes in a `finally`. Randomized intervals avoid a
fixed phase relationship with the guest tick. Thread CPU time and cycle counters
are recorded. This perturbs execution and is not an acceptance run.

A separate diagnostic build emits host translation-block addresses, guest PCs,
sizes and QueryPerformanceCounter generation timestamps. Address reuse is
resolved using generation time. Symbols come from the executable's own COFF
table; system DLL names use the nearest exported symbol and are explicitly
labelled as such. Bounded guest functions come from the captured linked kernel;
assembly labels without lengths remain labelled as unbounded. Unresolved
application relocation stays unresolved.

`--application-symbols` additionally stops each P2 after its measured interval,
reads temporary guest RAM and resolves three independent application symbols.
It requires a consistent section base and verifies each anchor's non-relocated
code bytes against the captured ELF before naming application PCs. Temporary
RAM files are removed after decoding. The live single-P2 run confirmed 68 bytes
at each of the AI, AO and GPIO-expander SPI configuration anchors. Samples then
resolved to `PgxSpiSeqStep`, `LogicBooleanInput`, alarm/event functions, CAN PDO
mapping and electrical integration functions. Their small sample counts do not
justify ranking those individual application routines as dominant CPU costs.

Optional Windows stack walking stops at JIT code without unwind metadata.
The profiler does not report frames beyond that boundary as valid callers.
LTO can inline functions into their callers, so native attribution is necessarily
coarser than source-line profiling. Raw sample shares and estimates weighted by
each thread's measured CPU time are both retained. A sample at a wait endpoint
is not an exact measurement of CPU time spent waiting or spinning.

## Capacity sweep

Uninstrumented runs, existing launcher placement, original bench settings:

| Devices | P2 average / slowest | P1 average / slowest |
| ---: | ---: | ---: |
| 1 | 87.9% / 87.9% | 101.3% / 101.3% |
| 4 | 79.3% / 78.6% | 95.4% / 95.1% |
| 8 | 77.8% / 76.8% | 94.0% / 92.4% |
| 12 | 73.9% / 62.0% | 90.2% / 85.3% |

P1 is the captured 8440-2085 bench application, not proof for Walmart's selected
site application/settings. Progress slightly above 100% is bounded clock/beat
measurement behavior, not evidence of timing parity with physical hardware.
QEMU instruction counting is not cycle-accurate emulation.

P2 used approximately 1.05, 4.17, 8.37 and 12.62 aggregate CPU-core equivalents
at those counts. The existing pair allocator reserves the first physical core
and places two of twelve units on the same remaining pair. A separate baseline
using Windows-reported CPU sets, one physical core per process with none reserved,
measured 86.1%, 79.0%, 77.8% and 73.7% averages. At twelve, the slowest improved
to 70.1%. This addresses uneven placement in that run, not the aggregate deficit.

At one P2, the separate diagnostic build with collection disabled averaged
89.2%, compared with the normal build's 87.9%. Full collection averaged 85.8%.
At twelve, diagnostic-control and sampled averages were 74.3% and 71.0%.
Uninstrumented capacity is therefore reported separately from attribution.
These are sequential bounded observations and not a guarantee across other
PC loads, power limits, thermals or complete operating scenarios.

## Measured paths to investigate

The next 30-second P2 stack capture, `profiles/hotpath-stack-next.json`, retains verified original kernel/application anchors and separate thread records. The CPU thread was frequently observed waiting for the BQL in `cpu_exec_loop`, `hreg_store_msr` and `ppc_maybe_interrupt`. All-frame collection suspended threads for 4.29 seconds in aggregate; its 74.6% progress is diagnostic overhead, not capacity acceptance. Endpoint wait samples are not exclusive CPU costs. Optional acquisition timers now measure that path directly in the separate profile source.

`evaluate-xt-thread-placement.py` tests original process placement, a distinct physical core for each emulated CPU with unrestricted helpers, and shared unused SMT siblings for helpers. It obtains the actual CPU thread ID from QMP and verifies its selected Windows CPU sets. Physical-core identities and processor groups come from discovered topology; spare mode prefers an available lower-class core and fails explicitly when none remains. Existing process placement stays the default.

First bounded original-binary, original-timing sweep (`profiles/thread-placement-first`, 20-second measurement, 25-second minimum warmup, contacts, Ethernet and 5 Hz identity reads):

| Thread placement | One XT | Twelve XTs |
| --- | ---: | ---: |
| Original process | 81.52% | 69.32% |
| CPU lease, unrestricted helpers | 93.87% | 52.29% |
| CPU lease, shared SMT helpers | 82.45% | 52.23% |
| Original process repeated | 84.52% | 69.14% |

All eight stages completed successfully with no measured controller errors. Separating helpers helped one device with spare host resources but substantially reduced twelve-device throughput. The new layouts are research options, not default scheduling or twelve-device acceptance. Tests cover heterogeneous cores, nonadjacent SMT siblings, processor groups and explicit exhaustion; six profiling unit checks passed.

1. **Host wakeups and synchronization.** Stack samples include
   `os_host_main_loop_wait` / `g_poll` / `WaitForMultipleObjectsEx`,
   `icount_start_warp_timer` / `SetEvent`, and `cpu_exec_loop` /
   `qemu_mutex_lock_impl` / Windows SRW-lock acquisition. This identifies the
   event/CPU handoff and lock paths for investigation. Endpoint sampling alone
   cannot assign an exact exclusive cost to the waits.
2. **Memory translation and block lookup.** Native hotspots include
   `tlb_flush_page_by_mmuidx_async_0`, `helper_6xx_tlbd`, `tb_htable_lookup`,
   `helper_lookup_tb_ptr`, and `tb_tc_cmp`. Guest hotspots reach original
   `mmuPpcDataLoadMissHandler` and `mmuPpcInstMissHandler` labels. Correct TLB
   eviction must be retained; removing invalidation to gain speed is not valid.
3. **Original kernel interrupts and register traffic.** Representative steady
   P2 intervals report vector 76 roughly 19,894 times per guest second. GPT6
   has mode 5380, prescale 22, count 150 and divider 3. Interrupt-controller
   offsets 0x00c24, 0x00c20 and 0x00c38 account for roughly 80,376, 79,576 and
   79,576 accesses per guest second. PSC and GPT status registers follow.
   Read and write counts are combined in the existing counter. Reducing the
   firmware tick or skipping observable accesses is not a valid optimization.
4. **Transport and managed host.** Ethernet is present in the capacity runs,
   but active service traffic is a separate fixture. The host harness measures
   actual plant-advance and host-refresh delegates, process CPU, GC counts and
   Dispatcher intervals for HMI, equipment, trends and one-line pages. It uses
   an offscreen window and excludes visible composition/GPU cost.

The initial Publix host run with firmware active used 0.19–0.61 process CPU
seconds per 15-second page interval, approximately 1.2–4.1% of one core. Plant
advance P99 wall durations were approximately 4.2–5.3 ms; host-refresh P99 was
0.41–0.46 ms. The nominal 50 ms Dispatcher heartbeat had P99 intervals of
69–80 ms and maxima of 79–91 ms. These are measured host scheduling gaps;
they must not be hidden by a smooth clock display. Firmware `GuestMs` in the
C# host currently updates around five wall seconds, so its short-window delta
is not used to calculate firmware capacity.

The verified firmware-off Publix run recorded zero guest-clock advancement and
used approximately 0.73%, 3.33%, 0.31% and 1.04% of one core for HMI, equipment,
trends and one-line respectively. Its plant-advance P99 wall durations were
3.35–3.53 ms and host-refresh P99 0.35–0.41 ms. Firmware-on/off CPU differences
are bounded sequential observations, not exact attribution to panel rendering.

The Walmart host-only run used approximately 8.6%, 17.7%, 14.4%, 7.8% and 32.1%
of one core for HMI, equipment, trends, one-line and communications respectively.
The communications interval recorded 164 generation-0 collections, 80
generation-1 collections and one generation-2 collection in about 15 seconds.
Its Dispatcher P99 interval was 83 ms. Source inspection finds repeated
`Children.Clear()` and reconstruction of decoder fields, I/O tiles and header
chips in `CommsView.Refresh` and its helpers; those are specific allocation
targets, not a measured exclusive attribution of all communications-page cost.
This workload is material enough that E-core placement needs measured headroom.

The active Servlink fixture at five requested identity reads per second per
device completed 99 reads for one P2 and 1,198 across twelve in uninstrumented
20-second intervals. Original replies identified `EG3500XTP2 2.15-0_53419` and
`G1`. There were no measurement-period errors. Progress averaged 84.7% for one
and 69.2% for twelve, with the slowest of twelve at 67.5%. Maximum reply latency
was approximately 161 ms for one and 241 ms across twelve. This establishes a
distinct active-network capacity deficit; it does not represent every Toolkit
read, authenticated setting write or site communications endpoint.

## Topology and placement

`xt_host_topology.py` queries Windows CPU sets, grouping by processor group and
physical core index. It records SMT siblings, efficiency class, parked state,
allocation state and scheduling class. Larger efficiency-class values indicate
faster, less power-efficient CPUs. A single reported class is not classified
as Intel P/E hardware. No numbering pattern is assumed.

The profiling harness supports performance, efficiency or all-core placement
through process-default CPU sets, and rejects requests exceeding distinct
available cores in the selected class. Reserved CPU sets are excluded. That
availability describes Windows allocation, not proof that a core is idle or
that background workloads cannot compete for it. A configurable reserve permits
capacity testing with cores left for host work.

The shipping launcher's affinity policy is unchanged. Intel hybrid and
multi-group layouts have parser/placement tests but still require hardware
measurements. The current shared WPF process owns HMI, plant and UI work;
individual pages cannot be assigned to E-cores independently. Future scheduling
must place actual threads/workers, maintain simulation ordering, release core
assignments when devices close, and report capacity shortfalls per device.

## Reproduce

Build the diagnostic runtime with `scripts/emulator/xt/build/build-xt-profile.ps1`. It uses a
separate source tree, build folder and `windows-profile` package and does not
replace the shipping runtime. With the bundled Python:

```powershell
& artifacts/xt-research/toolchains/msys64/ucrt64/bin/python.exe -B scripts/emulator/xt/profile-xt-runtime.py --counts 1 4 8 12 --ethernet --contacts --output artifacts/xt-research/qemu/profiles/p2-scaling.json
& artifacts/xt-research/toolchains/msys64/ucrt64/bin/python.exe -B scripts/emulator/xt/profile-xt-runtime.py --counts 1 --modes sampled --stack-every 20 --ethernet --contacts --output artifacts/xt-research/qemu/profiles/p2-stacks.json
& artifacts/xt-research/toolchains/msys64/ucrt64/bin/python.exe -B scripts/emulator/xt/profile-xt-runtime.py --counts 1 4 8 12 --modes baseline --placement performance --ethernet --contacts --output artifacts/xt-research/qemu/profiles/p2-topology.json
& scripts/emulator/performance/profile-simulator-host.ps1 -Duration 15 -Firmware on
& scripts/emulator/performance/profile-simulator-host.ps1 -Duration 15 -Firmware off -Site walmart
```

`--controller p1` selects the other captured bench; the P2 contact fixture is
rejected for P1. `--toolkit-hz 5 --ethernet` adds synthetic read-only application
and control identity requests to the original guest service, with per-device
completion counts, latency and errors. This is an explicit test workload, not
an invented site polling configuration or a complete Toolkit traffic capture.
Raw JSON reports and timestamped TB maps stay under ignored artifacts.

## Acceptance and next work

First investigate event-loop/CPU lock handoffs and memory/block-lookup costs
without changing original instructions, tick rates, protection settings or
instruction-time scale. Measure each candidate uninstrumented and compare
original guest state at fixed deadlines before promotion. Finish the actual
plant input/output and settings integration before describing full functionality.

Acceptance needs sustained, uninstrumented per-device timing with headroom and
bounded lag under complete utility/load/start/transfer/protection/communications
scenarios, plus physical or authoritative controller traces for behavior.
Include missed deadlines, maximum lag and instructor-clock agreement; a fleet
average cannot conceal a slow unit. Measure lighter worker placement on actual
Intel hybrid hardware. The current requirement remains unmet.

## Verification

Topology/parser and timestamped address-reuse tests passed. Both host harnesses
compiled and completed their measured page intervals. All measured XT sweeps
completed, including original-firmware Servlink requests. A strict native test
compares the normal and mapped diagnostic builds at a 20,000 ms guest deadline,
checks original boot/watchdog/CAN/stop/call-chain records, and validates map
records. Two runs differed in volatile guest stop state and one repeated run
matched completely. The latest mismatch was confined to stop PC/address and
call chain: one stopped in the idle path and the other at interrupt entry
0x518. Boot line, NAND counts, watchdog and CAN records matched. A
normal-build-versus-itself comparison matched in the check performed. This
timing sensitivity remains unresolved, so the successful repeat is not a
guarantee of deterministic equivalence. The strict test remains strict and
the latest comparison is saved as `profiles/fixed-deadline-comparison.json`.
The diagnostic build
is kept separate and was not promoted. The original runtime, application,
settings, version and protection behavior are unchanged by this profiling work.

References: [QEMU instruction counting](https://www.qemu.org/docs/master/devel/tcg-icount.html),
[QEMU threading](https://www.qemu.org/docs/master/devel/multi-thread-tcg.html),
[Windows CPU-set structure](https://learn.microsoft.com/en-us/windows/win32/api/winnt/ns-winnt-system_cpu_set_information),
[Windows CPU sets](https://learn.microsoft.com/en-us/windows/win32/procthread/cpu-sets).

The dedicated Intel test kit is built with `scripts/emulator/performance/build-intel-performance-kit.ps1`
and staged at `artifacts/intel-performance-20260930.zip`. It includes the simulator,
Publix and Walmart packs, original P2 NAND/metadata/ROM/application/kernel, both
separate QEMU builds, bundled Python/native-symbol tools, licenses and the existing
QEMU source bundle. Extract it completely and run `Run-Performance-Test.cmd`.
The default 60-second measurements compare one, up to four and all available
distinct physical cores for each Windows-reported performance/efficiency class
and the complete core set. No Intel logical-processor numbering is assumed.
The runner performs the workloads sequentially, samples system CPU/memory/power
status, records system information where Windows permits it, and packages the
top-level JSON/CSV/text logs into a results ZIP. Session firmware caches are
excluded from results. `--quick` uses ten-second measurements. Neither duration
establishes a sustained full-functionality acceptance result. The existing
0.63-exp product stamp is retained. The separate diagnostic build retains the
unresolved fixed-deadline comparison limitation described above.

Portable validation on the AMD development host passed baseline, diagnostic-control,
sampled/native-stack/live-application-symbol P2 runs and a four-page firmware-off
Publix host run. A second sampled run passed from an extracted folder containing
spaces with system-only PATH. Real Intel hybrid placement must be measured on
Jacob's target machine; these checks cannot establish its performance.

Jacob's first target-machine run, `20260930-084621.zip`, was reviewed on
30 September 2026. Raw results are retained under the ignored research output
`profiles/intel-12700h-ac-20260930`. Windows reported an Acer Predator PH315-55,
i7-12700H, 14 physical cores / 20 logical processors, 32 GiB installed memory,
six efficiency-class-1 cores with SMT and eight efficiency-class-0 cores without
SMT. The active power plan was Balanced. All 366 five-second power observations
reported AC connected. All ten runner stages exited successfully; measured native
and Servlink error lists were empty. Warmup connection retries occurred while the
original guest service was starting and are recorded separately.

Uninstrumented P2 results, with the same static contact and 5 Hz read-only
Servlink identity fixture:

| Placement | Devices | Mean real-time speed | Slowest device | Lowest five-second window |
|---|---:|---:|---:|---:|
| Performance | 1 | 72.5% | 72.5% | 62.9% |
| Performance | 4 | 62.6% | 59.1% | 56.0% |
| Performance | 6 | 50.2% | 42.0% | 31.3% |
| Efficiency | 1 | 58.4% | 58.4% | 55.1% |
| Efficiency | 4 | 37.2% | 28.6% | 19.9% |
| Efficiency | 8 | 27.0% | 16.5% | 13.2% |
| All | 1 | 78.0% | 78.0% | 70.5% |
| All | 4 | 64.3% | 62.1% | 60.4% |
| All | 14 | 39.1% | 29.9% | 27.7% |

The all-core one/four-device tests selected the first performance cores; these
are sequential repeat measurements, not a different one-device processor class.
At fourteen devices, the six performance-core units ran at 49.2–51.4% and the
eight efficiency-core units at 29.9–31.2%. Native CPU consumption totaled 13.64
core equivalents during that sixty-second interval. Available physical memory
never fell below 18.66 GB over the complete sweep; memory capacity does not
appear exhausted, although this does not measure memory-bandwidth pressure.
The maximum measured Servlink read latency was 474 ms at fourteen devices and
1.143 seconds with eight efficiency-core devices. Successful identity replies
are not evidence of timely plant operation or complete communications behavior.

The single-device diagnostic-control run achieved 55.9%, while the later sampled
run achieved 72.5%. This variability prevents using these sequential runs as a
clean profiling-overhead estimate or attributing the gap to laptop thermals.
No dynamic clock, temperature or package-power recording was collected. The
sampled estimates again identify block lookup/translation, memory translation
and host event/scheduling calls as optimization targets; endpoint observations
are not exclusive CPU-time accounting. All three original application code
anchors were verified on the target machine.

Host-only shared-process tests used about 10.5–18.4% of one core for Publix
pages and 18.1–42.9% for Walmart pages. Walmart Communications cost 40.3% on
the selected performance core and 42.9% on the selected efficiency core;
its refresh P99 was 5.50 ms and 8.80 ms respectively. These offscreen results
support investigating efficiency cores for lighter host work, but do not
establish visible rendering performance or simultaneous host-plus-fleet capacity.
The full-functionality/full-speed requirement remains unmet, including with a
single P2 device. The battery comparison is pending and should use the same kit
and fixture without changing test settings between runs.

The battery comparison, `20260930-091727 - On Battery.zip`, is retained under
`profiles/intel-12700h-battery-20260930`. All ten stages exited successfully,
all 367 power observations reported battery operation, and sampled battery charge
fell from 98% to 64%. Both runs reported the same Balanced power-plan GUID,
the same topology and matching executable hashes for corresponding native tests.
Baseline measurements were sixty seconds in both runs. Measured runtime and
Servlink error lists were empty in the battery baseline tests.

| Placement | Devices | Charger mean | Battery mean | Battery slowest device |
|---|---:|---:|---:|---:|
| Performance | 1 | 72.5% | 60.9% | 60.9% |
| Performance | 4 | 62.6% | 59.5% | 56.9% |
| Performance | 6 | 50.2% | 30.0% | 28.2% |
| Efficiency | 1 | 58.4% | 62.9% | 62.9% |
| Efficiency | 4 | 37.2% | 44.8% | 42.5% |
| Efficiency | 8 | 27.0% | 23.5% | 15.1% |
| All | 1 | 78.0% | 66.8% | 66.8% |
| All | 4 | 64.3% | 60.3% | 58.2% |
| All | 14 | 39.1% | 32.2% | 21.9% |

Six performance-core units lost about 40% of their mean guest throughput on
battery relative to the charger run; fourteen units lost about 18%. At fourteen
devices, performance/efficiency core means were 43.1%/24.1% on battery versus
50.1%/30.8% on AC. The lowest five-second window on battery at fourteen devices
was 20.2%. Maximum Servlink read latency in that test increased from 474 ms
to 633 ms. Native CPU consumption remained high at 13.42 core equivalents;
this does not imply equivalent frequency, useful guest progress or available
physical-core headroom. Available physical memory stayed above 19.39 GB.

The small efficiency-core tests improved on battery, and the sampled diagnostic
run reached 92.1% versus 72.5% on AC. That sampled result must not be substituted
for baseline capacity: instrumentation changes the workload and run-to-run
variation is substantial. The sampler recorded three failed thread suspensions.
The two runs alone cannot separate power policy, dynamic clock changes, thermal
limits, background activity and measurement perturbation. No temperature or
package-power measurements were collected. Block lookup/translation and memory
translation remain prominent sampled targets in both reports.

Walmart's offscreen Communications host cost rose to 53.2% of the selected
performance core and 52.2% of the selected efficiency core on battery, from
40.3%/42.9% on AC. Other host pages also generally consumed more CPU time;
these measurements still do not verify visible graphics or simultaneous
host-plus-fleet deadlines. Both runs fail the continuous 100% speed requirement
for the current original P2 bench workload, before complete plant integration.

The work-laptop run, `20260930-095805.zip`, is retained under
`profiles/work-laptop-20260930`. Windows reported a Dell Precision 7780,
i7-13850HX, 64 GiB installed memory, eight performance cores with SMT and
twelve efficiency cores without SMT (20 physical / 28 logical processors).
Balanced was the active power plan. All 385 power observations reported AC
connected with 100% battery charge. Available physical memory stayed above
37.42 GB. Corresponding baseline executable hashes match the personal-laptop
runs. All baseline and host stages passed, with no measured native or Servlink
errors in baseline intervals.

| Placement | Devices | Mean real-time speed | Slowest device | Lowest five-second window |
|---|---:|---:|---:|---:|
| Performance | 1 | 86.2% | 86.2% | 74.7% |
| Performance | 4 | 69.1% | 67.9% | 62.8% |
| Performance | 8 | 54.0% | 51.8% | 33.3% |
| Efficiency | 1 | 76.5% | 76.5% | 65.6% |
| Efficiency | 4 | 38.5% | 33.7% | 31.0% |
| Efficiency | 12 | 33.0% | 27.0% | 23.0% |
| All | 1 | 83.9% | 83.9% | 72.5% |
| All | 4 | 66.1% | 64.8% | 57.4% |
| All | 20 | 35.5% | 22.5% | 20.0% |

At matched performance-core counts, the work laptop exceeds the personal
laptop AC result: 86.2% versus 72.5% for one device and 69.1% versus 62.6% for
four. Full-class/fleet tests use different device counts and must not be treated
as matched comparisons. In the twenty-device test, performance-core devices
averaged 53.1% and efficiency-core devices 23.8%; CPU consumption totaled
19.24 core equivalents, and maximum measured identity-read latency was 797 ms.
The full-speed requirement remains unmet even at one P2 device.

The detailed profiling stage exited with an error after its diagnostic-control
measurement (77.4%). During sampled module discovery, the DLL export reader
raised `ValueError: PE RVA outside sections`; the offending module path was not
recorded in the original traceback. The sampled result was not saved and cannot
be used for hotspot comparison. This is a profiling-tool failure, not evidence
that the baseline firmware process failed. The source parser now accepts export
tables without named exports and records unreadable/unsupported module symbol
tables as unavailable rather than aborting sampling. Tests cover both cases;
all five profiling unit tests pass. The exact offending DLL and this fix have
not been validated on the work laptop; the original distributed kit still has
the previous parser until it is rebuilt.

Offscreen Walmart Communications host CPU cost was 37.7% of the selected
performance core and 43.6% of the selected efficiency core, with refresh P99
4.66 ms and 8.64 ms. Publix host-only pages used 9.4–19.2% of the selected
core across both classes. This supports continued investigation of lighter
host work on efficiency cores without establishing combined-fleet deadlines
or visible rendering equivalence.
# Additional JIT-buffer inspection

`probe-xt-jit.py` reads QEMU's own `info jit` through QMP at requested guest checkpoints. It preserves original firmware/timing and uses discovered CPU sets. The readings are translator occupancy/flush counters, not a throughput comparison. The first attempt used the wrong QMP argument spelling; the corrected query uses `command-line`. A subsequent console encoding failure occurred after the first JSON checkpoint was saved; UTF-8 output was then set explicitly and all three checkpoints completed. No test assertion was weakened.

Evidence: `artifacts/xt-research/qemu/profiles/jit-buffer-first.json`, original executable SHA-256 `111e04eb318e00946c908811dd1b869d1f24eb06f57adc90b4850751686c8342`.

| Requested guest checkpoint | Generated code bytes / capacity | Resident TB count |
| --- | ---: | ---: |
| 20,000 ms | 98,837,119 / 1,073,736,704 | 134,920 |
| 40,000 ms | 120,508,111 / 1,073,736,704 | 158,106 |
| 60,000 ms | 136,186,991 / 1,073,736,704 | 173,914 |

All three checkpoints report zero TB full flushes, 19,043 TB invalidations, zero TLB full flushes, four partial flushes and 188 elided flushes. Thus this minute-long workload does not demonstrate code-buffer exhaustion; enlarging the buffer is not justified by these counters. This does not establish indefinite endurance or remove the measured capacity deficit. Generated blocks average 474–522 host bytes for 32–34 guest bytes; direct-jump counts rise from 55% to 59% of resident blocks. Those are structural counts, not an execution-weighted distribution.

The diagnostic mapping now optionally writes companion `.tbflags` records (virtual PC, CPU flags, compile flags, guest instruction count, guest byte count and guest generation timestamp) when `XT_PROFILE_TB_FLAGS=1`. The original 32-byte `.tbmap` format remains unchanged. `profile-xt-translations.py` validates PPC byte/instruction counts and groups generated variants by ten-second guest phase. It does not treat generation frequency as execution frequency. The first build needed the timer declaration header in `translate-all.c`; adding it repaired the diagnostic build.

The first sixty-guest-second capture (`profiles/translation-variants-first`, diagnostic SHA-256 `5f8f1041fc637c9d72a82aaa070b3c4205abfc3b6b3982937f4679a40bb7597a`) recorded 171,258 generated blocks. Successive ten-second phases generated 56,521, 76,517, 13,130, 9,595, 8,086 and 7,409 blocks. Normal `0xff002000` blocks dominate startup; instruction-budget variants `0xff002001`, `...002`, `...003` are frequent among later generation. Some PC/CPU-flag pairs have dozens of compile-count variants. These counts motivate timing generation itself before choosing a cache/translation optimization; they do not establish a CPU-time bottleneck.

The next diagnostic option, `XT_PROFILE_TRANSLATION_COST=1` (`profile-xt-lookup.py --generation`), times returned `tb_gen_code` calls by ten-second start guest phase, preserving the original body and every returned result. Attempts exited through a guest exception are counted without claiming a completed elapsed time. The final overflow bucket covers start times at or beyond 160 guest seconds. Mapping output is disabled for this timing capture. The build and strict original-versus-diagnostic twenty-guest-second state/map comparison passed (29.863 seconds). This one passing pair does not resolve previously recorded strict-state variability.

`profiles/generation-cost-first/generation.json`, diagnostic SHA-256 `66df4dd2bb40d204b3c899e3278704c8f492edec04c9757c17b9ee902d89446e`, records sixty guest seconds in 43.9853 host seconds. Successive phase generation times are 0.2536, 0.6508, 0.1674, 0.1310, 0.1138 and 0.1042 seconds; all attempts returned. The total is about 1.4208 seconds, 3.2% of this diagnostic run's wall time. These inclusive timings include measurement overhead and nested waits/work. They do not justify expecting translation-generation optimization alone to eliminate the capacity deficit. No shipping runtime changed.

`XT_PROFILE_MSR=1` (`profile-xt-lookup.py --msr`) observes unchanged translation flags after the original computation and times every 1021st complete MSR-store call. The first capture recorded 52,362,531 stores, 29,642,215 unchanged flag values and an estimated 3.8914 inclusive seconds in 43.7736 host seconds. Periodic sampling may alias; this is not exclusive CPU time or the cost of flag calculation alone. The exact measurements and separate opt-in calculation fixture are in [Xt-E300-Flags-Research.md](Xt-E300-Flags-Research.md).

## Active execution measurements

The installed Windows Performance Toolkit includes `xperf` 10.0.19041. `profile-xt-etw.ps1` reserves a fresh workspace output directory, starts the kernel SysProf group, runs one diagnostic firmware instance, and stops only a session it successfully started. It does not stop a pre-existing logger after a start failure. `profile-xt-runtime.py --modes etw` writes the existing TB maps without thread suspension and records the measurement interval in QPC ticks for future ETW alignment. It is an instrumented diagnostic, not a capacity mode.

The initial named/flag invocations returned invalid-flags errors (`profiles/etw-first`, `etw-second`). The documented SysProf group then returned Access Denied (`profiles/etw-sysprof`). This session is not an administrator. Launching the bounded helper through Windows elevation was canceled; it was not retried. No ETW CPU trace or performance conclusion is available from those attempts.

The alternative `XT_PROFILE_EXECUTION=<fresh file>` diagnostic emits per-generated-block entry counters after the original icount/exit-request check. It retains counter storage across code-cache invalidations. A vCPU-thread timer clears counts at 20,000 guest milliseconds and logs that actual boundary; the requested budget subsequently dumps six 64-bit fields per record: PC, CPU flags, compile flags, translated instruction count, guest byte count and entries. `profile-xt-execution.py` requires the recorded reset boundary and validates the PPC32 metadata before ranking entered blocks. A guest exception may stop a block before completion, so these counts cannot be called retired instructions or CPU-time percentages. The added host instructions and timer may affect diagnostic behavior. The first build required the `system/cpus.h` declaration header; the source was repaired.

`profiles/execution-first` passed the capture/metadata checks: 173,296 generated records, 919,509,420 entries at 71,240 PCs during guest milliseconds 20,000–60,000. The complete sixty-guest-second run took 45.1867 host seconds; diagnostic SHA-256 `637d52ad98d3db9b7ab39eb0641fa7516b0319615ea81bdb3699268af71e2564`. This initially used bounded kernel symbols only and left approximately 40.6% of entries unresolved.

The next build adds `XT_PROFILE_EXECUTION_RAM=<fresh file>`: a read-only snapshot of the machine's 128 MiB RAM at the diagnostic deadline, after execution counts are captured. It is not a plant injection or a firmware rewrite. `profiles/execution-anchored-first` passed capture/metadata and live application-anchor checks: 173,123 generated records, 919,472,971 entries at 71,159 PCs, the same guest window, and 45.3856 host seconds for the complete run. Diagnostic SHA-256 `9086a18efc32df5f6d71185b39b515bf3547eee4e0207deaa216e4aff99612ae`. Three independently located application SPI functions agree on text-section base 54,968,352; each matches 68 original non-relocation bytes. The remaining unresolved entry share is 13.53%.

| Resolved function | Share of entered blocks |
| --- | ---: |
| `semMGive` | 6.74% |
| `vxbDelayCommon` | 4.91% |
| `ppcDecTimerCountGet` | 3.95% |
| `semMTake` | 3.53% |
| `tErrorAction_PefromrOperationOnType_Alarm` (verbatim captured symbol) | 2.74% |
| `vxbWrite32` / `vxbRead32` | 2.47% / 2.45% |
| `LogicBooleanInput` | 2.04% |
| `vxDecGet` | 1.97% |
| `quiccIntrDeMux` | 1.93% |

These shares describe block-entry frequency, not function calls, elapsed work, retired instructions or speed acceptance. They establish active kernel/application paths for subsequent timing or translation analysis. No shipping executable, settings or site-controller ownership changed.

The updated diagnostic's ordinary default-off twenty-guest-second strict state/TB-map test passed in 29.587 seconds (`profile-execution-default-strict.log`). This one passing pair does not resolve previously documented variability, and it does not verify the enabled execution-counter window. A scan of the anchored snapshot/counters found no entered PPC single-instruction self `bdnz` loops (including its ignored prediction-hint bit); a shortcut for that pattern is therefore not justified by this workload.

An additional original-versus-enabled-counter sixty-guest-second comparison subsequently matched every existing strict state record (`execution-anchored-first/strict-state-comparison.json`). The first comparison command lacked the research-script module search path and failed before running QEMU; that command was corrected, preserving the failure log. This one passing complete comparison does not resolve earlier ordinary-test variability or establish physical-controller parity.

The thread-placement harness now has two additional opt-in research cases. `local-smt` confines each controller's helpers to that controller's own discovered SMT siblings rather than pooling siblings across all leased cores. It rejects any selected core without a sibling. `efficiency` uses all available cores in Windows' lowest reported efficiency class, excluding controller leases; it rejects uniform-class machines and a missing available helper pool. Per-controller CPU-set assignments and the helper pool are recorded in the existing runtime JSON. Seven profiling/topology tests passed, including nonadjacent SMT siblings, processor groups, reserved cores and disjoint helper/controller assignments. The Ryzen test host cannot establish Intel E-core performance. Defaults are unchanged.

The original-binary, original-timing local-SMT comparison completed (`profiles/thread-placement-local-first`, minimum 25-second warmup, 30-second measurement, contacts, Ethernet and 5 Hz Toolkit identity reads). All six stages exited successfully.

| Placement | One XT mean | Twelve XT mean | Twelve XT slowest | Lowest fleet five-second window |
| --- | ---: | ---: | ---: | ---: |
| Original process | 86.85% | 69.87% | 68.10% | 67.00% |
| Own SMT sibling helpers | 84.49% | 68.98% | 66.77% | 64.94% |
| Original process repeated | 87.02% | 68.95% | 66.86% | 65.42% |

There is no repeatable improvement, so local-SMT placement is not promoted. Intel helper-pool throughput remains unmeasured.

`XT_PROFILE_MEMORY=1` (`profile-xt-lookup.py --memory`) samples every 1021st unchanged software-TLB check, complete software-MMU translation and software-TLB load body. Attempted and returned samples are counted separately. The check is nested inside the translation, so their inclusive costs overlap and cannot be added. Timing includes QPC overhead and possible waits, and periodic sampling may alias. This separate diagnostic does not modify mappings, permissions, accessed/changed flags, TLB replacement or invalidation.

The first capture (`profiles/memory-cost-first/memory.json`, diagnostic SHA-256 `9da04410eac2fe37645c4cbde84a2da01fb7c5864f171c49dca4625d2856e091`) completed sixty guest seconds in 43.8822 host seconds. It recorded 41,997,813 software-TLB checks (estimated inclusive 1.5002 seconds), 42,355,551 complete software-MMU translations (2.1834 seconds) and 20,661,665 software-TLB loads (3.6321 seconds). All sampled calls returned. The default-off ordinary twenty-guest-second strict state/TB-map comparison passed in 29.450 seconds (`profile-memory-default-strict.log`). This one passing pair does not resolve earlier strict-state variability.

The expanded capture (`profiles/memory-flush-cost-first/memory.json`, diagnostic SHA-256 `f07292f1ef8f2e0e761ec592bcfe551b9802fd96ba3c2a97e25e05d95c0c656d`) completed sixty guest seconds in 44.3581 host seconds. Estimated inclusive times: software-TLB check 1.6384 seconds, translation 2.3846 seconds, load 4.1234 seconds, host page flush 4.4398 seconds, jump-cache clearing 1.4363 seconds. It recorded 18,908,318 page flushes and exactly twice that number of cache clears. All samples returned. The page-flush estimate exceeds the load estimate despite their nesting; different periodic samples, differing callers and instrumentation prevent subtraction or exclusive attribution. The default-off strict state/TB-map comparison passed in 29.168 seconds (`profile-memory-flush-default-strict.log`). These captures identify active native loops, not a guaranteed recoverable speed gain.

The current-base execution refresh completed with corrected TLB occupancy, the retained empty timer/idle filters, original register handling and strict pacing (`profiles/execution-current-first`). The private diagnostic SHA-256 is `f88404efed3d85ace475bf2012789339bddc5db41e6ed0a60a7b05592ff8081f`. It recorded 181,972 generated records and 929,185,455 block entries in guest milliseconds 20,000-60,000; the complete sixty-guest-second instrumented run took 35.990 host seconds. Reference/off/on match all five complete original state tags, including PC and call chain. Record storage now fails explicitly at 1,048,576 records instead of growing without a bound.

The refreshed frequency ranking remains led by semMGive (6.66%), vxbDelayCommon (4.86%), ppcDecTimerCountGet (3.90%) and semMTake (3.49%); vxDecGet contributes 1.95%. These are entry shares, not exclusive CPU costs or function-call counts. Unresolved entries are 14.53%. The diagnostic prologue and hooks add overhead, so this run establishes neither capacity nor physical-controller timing. It motivates exact timer conversion research without modifying firmware delays or selected frequencies.

Current-base cost refreshes use the same diagnostic SHA-256 and all original reference-state tags. `profiles/memory-cost-current-first` passed complete state equality: software-MMU translation estimates 2.352 inclusive seconds, its nested TLB check 1.531, TLB load 0.935, page flush 0.676 and jump-cache page clear 0.396 during a 33.692-second instrumented run. Periodic sampling may alias; nested estimates must not be summed or treated as exclusive CPU time.

`profiles/msr-cost-current-first` failed the complete state gate: XT_STOP PC/address and XT_CALLCHAIN differ, while other retained tags match. Its raw timing is retained but excluded from accepted profiling evidence; no normalization or optimization conclusion is based on it.

`profiles/hardware-cost-current-first` passed complete state equality. During a 35.195-second instrumented run, 20,212,383 interrupt-update calls total 1.364 inclusive seconds, DMA service 0.458, MMIO read 0.529, MMIO write 1.446, NAND read 0.165 and NAND write 0.095. Every callback is timed, instrumentation adds overhead, and nested costs overlap. These observations motivate caching the already-realized CPU GPIO input handle while retaining every original interrupt-line call; no shipping change or capacity acceptance follows from this diagnostic.
