# Capped timing and execution work

30 September 2026. Requested scope: test faster base timing with a real-time ceiling, investigate stalls, optimize high-frequency register handling, reduce pacing work, and train the native compiler on XT execution.

## Timing is a separate experiment

The original launcher uses instruction-count shift 1 (2 ns per instruction). Research profiles now accept shifts 2 and 3 (4 and 8 ns). A higher value advances virtual time with fewer guest instructions; it changes the CPU work available between device deadlines. It does not make the host execute the original instruction stream faster. No physical CPU-rate calibration has been established. Reports retain the selected shift and measured speed, without clamping a displayed percentage to 100.

The dedicated research runtime retains original device timers and executes the captured ROM, kernel, application and settings. Its deadline pacing uses a 2 ms lead threshold. Checks stay at 1 ms while near or ahead of host time and spread to at most 10 guest milliseconds while behind. A queued CPU sleep is coalesced and re-evaluates the lead when serviced. In deadline mode, a deficit larger than 10 ms rebases the pacing anchor rather than allowing a prolonged catch-up burst. This does not advance guest time or skip guest work; lag remains in measured progress. Windows scheduling can cause brief excursions, so this is a soft real-time governor, not a guaranteed hard deadline.

The timings above are experimental host-policy limits, not invented site settings or physical controller ratings. Pause/resume rebases the pacing anchor. Original timing and runtime remain available. `Open-Capped-Simulator.cmd` selects the candidate with shift 2; the UI identifies unmeasured CPU timing. Default `Open-Simulator.cmd` retains original shift 1.

## Work optimizations

The candidate adds an opt-in early read path for aligned 32-bit IPIC offsets 0xc20, 0xc24 and 0xc38. These were already direct, side-effect-free reads from the same stored register array. The handler preserves all other access widths, guards and write semantics. It reduces register dispatch work, not the icount MMIO boundary cost. The earlier event-notification and data-TLB candidates are excluded.

Profile-guided builds use the separate `qemu-11.1.1-speed` source tree and `build-windows-capped-v1` directory, with profiles under `pgo-capped-v1`. Generation and profile-use builds share object paths. Training includes original timing and the two unmeasured timing options, register paths, pacing and read-only Servlink. Training processes request a graceful QEMU quit so compiler profiles can flush; forcibly terminating an instrumented process would not reliably save that data. Instrumented training speed is not acceptance evidence.

Research tools: `prepare-xt-speed-source.py`, `build-xt-speed.ps1 -Phase generate`, `evaluate-xt-speed.py --training --candidate <generation package>`, then `build-xt-speed.ps1 -Phase use`. The comparison separates original, candidate off, register-only, deadline-only, both work changes, shift 2, shift 3, and a final original repeat.

## Failure investigation

Profiles preserve a bounded native stderr tail. A failed stage writes a separate JSON before process cleanup with PID, exit code, core, guest timestamp, heartbeat age, framebuffer count, recent native diagnostics and communications readiness errors. `--stall-diagnostics` enables original IRQ/register snapshots for an explicitly instrumented diagnosis; it is not the uninstrumented speed benchmark. That path helps distinguish lack of guest execution from a firmware/network readiness failure without converting failures to successful retries.

## Dedicated XT engine decision

A replacement engine is a larger follow-on project, not implemented by these patches. It must execute the original PPC instructions, including exception entry/return, software 6xx MMU semantics, self-modifying code and instruction/data visibility, timer/DMA/peripheral ordering, and the actual OS/application ABI. Recreating the kernel in C would move equivalence obligations into the replacement OS and would not preserve the original-kernel execution requirement.

Before selecting a replacement translator, establish reproducible CPU-synchronized state comparisons and captured physical timing/behavior traces. Then prototype the measured hot instruction/register paths with a differential runner against the original QEMU backend. A prototype that can boot or paint the display alone is not a replacement engine. No new engine is promised to solve the per-core capacity requirement until sustained, complete-device tests demonstrate it.

## Acceptance

Record separate results for unchanged timing and timing experiments. Native boot/register/panel/communications checks, visible manual tests, controller missed-deadline behavior and sustained multi-device tests remain gates. Complete plant sensing, output feedback, selected site settings and shared instructor time remain unfinished. A capped guest clock does not establish full functionality or physical parity.

## First local comparison

Ryzen 9 7900X, one P2, ten-second measurements after readiness/warmup, static contacts and five read-only identity requests per second. These are short sequential observations, not endurance or Intel acceptance.

| Case | Mean speed | Lowest five-second speed |
| --- | ---: | ---: |
| Original | 82.29% | 84.16% |
| Profile-guided candidate, options off | 87.66% | 88.71% |
| Register path | 86.83% | 87.76% |
| Deadline pacing | 86.49% | 86.96% |
| Register + deadline, original timing | 86.92% | 87.73% |
| Both changes, 4 ns instruction time | 85.56% | 83.02% |
| Both changes, 8 ns instruction time | 73.55% | 70.43% |
| Original repeated last | 81.75% | 83.42% |

The five-second metric uses completed heartbeat windows and can exceed the whole-interval mean; it does not cover every tail interval. All eight cases completed 50 measured identity reads without reported controller or polling errors. The profile-guided candidate measured approximately 6.5–7.2% above the two original means; register/deadline options did not add a dependable gain in this short run. Higher instruction-time settings did not improve capacity. Original timing remains the default; the timing changes remain explicit experiments.

The candidate emitted observed maximum pacing leads of approximately 3–8.2 ms across these runs, including startup/warmup. The 2 ms threshold initiates correction, not a guaranteed maximum excursion. No instantaneous host deadline guarantee is claimed. Fewer pacing checks also produced more sleep requests in this workload; that is retained as evidence rather than called an unqualified improvement.

The full host regression passed. Ten native interface checks passed in the initial suite; relocation failed because candidate staging omitted `Start-Xt.ps1`. After copying the original launchers and correcting the build script, the relocation check passed. The original manifest check is excluded because the candidate executable has its own hash: `64d4fb39341fabaae186422aca37ba53c558d72fa18dfcb36ba5e6ef7331ed4e`. The governor's actual C callbacks passed controlled clock tests for lead correction, coalescing, lag rebase, spacing and resume.

Training completed six cases and saved 646 compiler profile files (1,341,012 bytes). The use build reported no coverage mismatches and found profile data for the machine and icount code. It reported missing profiles for unexercised objects and an upstream translator inlining warning about an 8-byte case through a 4-byte instruction-load caller. That source was not modified; the translator selects stores by the remaining read length. The warning remains in the build log and passing regressions are not exhaustive memory-safety proof.

Evidence: `artifacts/xt-research/qemu/profiles/capped-comparison`, `capped-training.log`, `capped-use-build.log`, `capped-native-regression.log`, and `speed-host-full.log`. The original shipping executable remains unchanged. Strict fixed-stop PC/call-chain equivalence remains unresolved from the earlier candidate investigation; this build is not promoted to normal firmware packs.

A separate four-device check measured 75.23% mean / 73.67% slowest for the original, 79.02% / 78.26% for register + deadline with original timing, and 75.56% / 73.43% for the final original repeat. No measured polling errors were reported. This is approximately a 4.6–5.0% aggregate gain in a short development-host run, not sustained 100% capacity. Evidence is under `profiles/capped-four`.

The self-contained Intel comparison kit is `artifacts/intel-capped-timing-20260930.zip`. Its CRC check passed; it is 461,940,771 bytes with 1,579 manifest entries, including compiler profiles and the exact modified machine source. Run `Run-Capped-Timing-Test.cmd` on AC power and return the results ZIP. `Open-Optimized-Simulator.cmd` uses original timing with the candidate. `Open-Capped-Simulator.cmd` explicitly selects the unmeasured 4 ns experiment. `Open-Optimized-E-Core-Host.cmd` tests reserved E-core host placement. `Open-Simulator.cmd` retains the original runtime. Automated and manual runs should be separate.

The staged kit passed a 4 ns one-device smoke run with PATH restricted to Windows System32: 85.8% measured speed, 50 completed identity reads, no measured controller or polling errors. This validates the packaged dependencies and selected mode, not sustained capacity or complete plant operation.

## Returned full sweep — 20260930-191117

Archive: `artifacts/intel-capped-timing-20260930/results/20260930-191117.zip`, SHA-256 `c3d737d887f874d67f07f24a5145a43291872b4a2a14eb0f8f97558f54b5510a`. CRC verification passed. Flat measurement files were retained under `artifacts/xt-research/qemu/profiles/capped-returned-7900x-20260930-191117`; archive contents were treated as evidence, not instructions.

Despite the kit name, this is the Ryzen 9 7900X desktop with 12 physical cores / 24 logical processors, 64 GiB RAM and Balanced power plan, not an Intel run. All 411 power samples reported AC; memory load was 31–37%. The sweep lasted approximately 34 minutes; each of the 24 capacity measurements lasted 60 seconds after readiness/warmup. Frequency and temperature under load were not recorded. All stages exited successfully and no measured controller or identity-polling errors were reported. This does not establish full plant functionality or an endurance run of any one configuration.

| Case | One XT | Four XTs | Twelve XTs |
| --- | ---: | ---: | ---: |
| Original | 84.00% | 77.82% | 70.85% |
| Profile-guided candidate, options off | 90.31% | 81.66% | 74.38% |
| Register path | 90.92% | 81.17% | 74.35% |
| Deadline pacing | 88.28% | 80.55% | 74.57% |
| Register + deadline, original timing | 88.28% | 80.84% | 74.41% |
| Both changes, 4 ns instruction time | 86.80% | 78.85% | 72.85% |
| Both changes, 8 ns instruction time | 78.49% | 72.27% | 66.37% |
| Original repeated last | 85.22% | 77.61% | 70.74% |

The options-off profile-guided candidate improved approximately 6.0–7.5% at one device, 4.9–5.2% at four, and 5.0–5.1% at twelve relative to the two original references. The register path's small single-device advantage did not repeat at four or twelve. Deadline pacing and combining options did not add a dependable aggregate gain over the options-off candidate. Therefore the data supports retaining compiler optimization as the strongest measured path, not automatically enabling every option. The options-off candidate still includes the revised sleep callback/coalescing and pacing telemetry; it is not a pure compiler-only A/B build.

The 4 ns mode was slower than the optimized original-timing modes. The 8 ns mode was slower even than the original executable at all counts, with the worst five-second interval at twelve devices reaching 56.90%. Instruction-time adjustments do not resolve this workload's execution cost. No mean reached 100%.

At twelve devices, the deadline-only candidate averaged 74.57%, its slowest device averaged 72.55%, and the lowest recorded five-second window was 71.01%. The options-off candidate's corresponding figures were 74.38%, 70.01% and 68.31%. These observations suggest less uneven progress in that particular deadline run, but do not establish a repeatable fairness improvement. None approaches full-speed capacity.

Successful polling latency maxima ranged up to 260.5 ms across the sweep. The 4 ns twelve-device run's maximum was 168.0 ms despite lower guest throughput; latency and execution speed must be evaluated separately. Original and candidate twelve-device runs consumed roughly 12.65–12.82 CPU-time seconds per wall second. That is logical CPU-time accounting across all process threads, not 12.8 independent physical cores; SMT siblings share execution resources.

Observed lifetime pacing lead maxima, including warmup, were approximately 3 ms with options off/register-only, up to 5.1 ms with deadline pacing, up to 7.6 ms at 4 ns and 8.7 ms at 8 ns. The governor corrects a lead but does not impose a hard 2 ms maximum on a general Windows host. These lead figures are not the same as sustained overspeed.

This return supports another Intel comparison of the compiler candidate at original timing and targeted investigation of CPU translation/register-access cost. It does not justify promoting faster instruction-time settings, modifying firmware timers, claiming physical parity, or replacing the original runtime in the standard site pack. Existing full-plant and strict snapshot-equivalence gaps remain.
