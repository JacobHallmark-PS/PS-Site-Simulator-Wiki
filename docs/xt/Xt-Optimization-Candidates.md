# XT optimization candidates — 30 September 2026

The three optimization paths are implemented and available for comparison. The original native runtime remains the default. Continuous full plant function at 100% speed has **not** been achieved.

## Changes

1. **Timer notifications:** a separate QEMU candidate avoids selected main-loop wakeups when the single vCPU can service the virtual timer itself. The second revision exits the current CPU execution budget when a new deadline is inserted from that CPU thread. Timer callbacks and original instruction-time scaling remain intact. External-thread notifications, other clocks, replay and other CPU configurations retain normal handling.
2. **Memory lookup:** the candidate preserves translated-block lookup entries during software 6xx data-TLB replacement. It still clears the corresponding software TLB entries. Instruction-TLB replacement, ordinary invalidation and other MMU models retain the original handling. This is experimental and requires further targeted MMU validation.
3. **Core placement:** the simulator now reads Windows CPU-set topology, assigns XT child processes to distinct available physical cores, and prefers the highest efficiency class. SMT siblings belong to one allocation; adjacent logical processor numbers are not assumed to be siblings. Exited processes release allocations. Exhausted allocations are reported, without promising exclusive ownership of cores or adequate speed.

`PS_HOST_CORE_POLICY=efficiency` additionally reserves one available core in the lowest efficiency class on a hybrid CPU and places the shared simulator host there. The host includes UI, HMI and plant work; it is not a separate scheduler for each HMI. This policy is opt-in and needs visible UI testing on Intel hardware. Default host scheduling stays with Windows. Homogeneous processors do not reserve an E-core.

## Short local measurements

Uninstrumented P2 capacity runs on the development Ryzen 9 7900X used the original bench firmware and settings, static contact feed and read-only Servlink polling. Each measurement lasted 20 seconds after warmup. These are sequential short runs, not a thermal endurance test or an Intel result. Values are mean percent of real time.

| Runtime / mode | One XT | Four XTs |
| --- | ---: | ---: |
| Original reference | 81.7 | 75.8 |
| Candidate with optimizations off | 82.8 | 76.2 |
| Timer notifications | 83.0 | 76.2 |
| Memory lookup | 62.3 | 79.2 |
| Combined | 86.3 | 79.9 |
| Original reference repeated last | 83.9 | 75.6 |

The combined candidate was approximately 3–6% faster than the final reference repeat. The one-device memory-only run had a Servlink timeout and a slow interval; its favorable four-device result does not establish a dependable improvement. The first candidate revision had inconsistent gains and was not promoted.

## Validation and limits

The fixed original guest-time stop comparison remains strict. The original reference itself produced differing program-counter/call-chain snapshots across repeats; candidate snapshots also failed full equality. Boot line, NAND/kernel diagnostics, watchdog and CAN fields matched in those comparisons. The cause of the snapshot differences remains unresolved, so no native candidate replaces the original runtime.

Eleven native machine/interface regressions passed with the combined second revision, including captured boot/kernel loading, registers, Ethernet/Servlink, display keys/pause and relocated runtime operation. The original package-manifest check was excluded from this candidate suite because it describes the original package. These checks do not establish complete plant equivalence.

The previous Home-button assertion compared an entire changing framebuffer. Saved expected and actual images both showed Home, with different live status banners and footer icons. The test now compares stable Busbar/Generator captions and the active Data 1 label, and requires the Alarm key to change that page signature. Pause timing assertions remain unchanged. Corrected page checks passed against original, memory-only and combined runtimes; the combined full native suite then passed.

The full simulator regression build passed after the host-placement change. The separate CPU-placement test also passed, checking variable-sized topology records, processor groups, nonadjacent SMT siblings, unavailable cores, actual child CPU sets and allocation reuse after exit.

The original native executable SHA-256 remains `111e04eb318e00946c908811dd1b869d1f24eb06f57adc90b4850751686c8342`. The second candidate is `084adca82382ce0a076e779b638392461cec9a3938f6305ea409f3ccb33ee450`.

AC/analog/MPU sensing, firmware-output feedback, actual site settings in the guest and shared instructor-clock control remain incomplete. Neither this benchmark nor its passing interface tests prove those paths work. No settings, timer rates or speed reporting are changed to make the percentage look higher.

## Intel test kit

`artifacts/intel-optimization-20260930.zip` is a self-contained comparison kit with the original and second candidate runtimes, original P2 bench NAND/kernel/application, Python dependencies, simulator and packs. It retains the existing `0.63-exp` version stamp.

Extract the entire archive and run `Run-Optimization-Test.cmd` on AC power with other heavy applications closed. It tests reference, off, timer, memory and combined modes at one, up to four and all available highest-class physical cores, then repeats the reference. Allow approximately 35–50 minutes. It collects per-device speed, Servlink latency, errors, system topology and CPU/memory/power telemetry, and produces a results ZIP. The fixed-stop comparisons are also retained; a completed benchmark does not mean they passed.

The packaged Python and combined runtime passed a one-device smoke run with PATH restricted to Windows System32: original identity replies, 50 successful measured Servlink reads, no measured controller or polling errors. Nine pre-ready connection attempts were retained as warmup errors. Archive CRC verification passed for the 933-entry manifest. The archive is 461,729,419 bytes; this smoke check is portability evidence, not an endurance result.

After the automatic tests finish, `Open-Simulator-E-Core-Host.cmd` opens the original-runtime simulator with the optional host-placement policy for manual Intel UI testing. The automatic comparison does not run this manual host-policy test.

Preparation and reproduction: `scripts/emulator/xt/experiments/prepare-xt-optimization-source.py`, `scripts/emulator/xt/build/build-xt-optimization.ps1 -Variant optimize-v2`, `scripts/emulator/xt/evaluate-xt-optimization.py` and `scripts/emulator/performance/build-intel-performance-kit.ps1 -SkipRegression -Optimization -Name intel-optimization-20260930`. The skip switch is appropriate here only because the full host build already passed. Exact modified QEMU files are included under the kit's `optimization-source` directory.

Local evidence is retained under `artifacts/xt-research/qemu/profiles/optimization-v2`, `optimization-native-regression-final.log` and `optimization-host-full-final.log`. Do not promote the candidate until snapshot differences, the memory-only timeout, targeted MMU correctness and sustained Intel capacity are resolved.

## Returned Intel test — 20260930-155057

Source archive: `F:/20260930-155057.zip`, SHA-256 `add8612c21155650a7a3fafebd2c2a59798f290ddf787ebb47598250f2e2a1db`. Selected measurement files were retained under `artifacts/xt-research/qemu/profiles/intel-optimization-12700h-20260930`; archive content was treated as evidence, not instructions.

This was the Acer Predator PH315-55 with i7-12700H, 6 P-cores / 8 E-cores and 32 GiB RAM. All 325 power samples reported AC connected and 100% battery. Memory load ranged from 37% to 51%. Each measured stage used 60 seconds and distinct P-core allocations. Actual frequency and temperature were not recorded; thermal attribution cannot be established.

| Runtime / mode | One XT | Four XTs | Six XTs |
| --- | ---: | ---: | ---: |
| Original reference | 73.81% | 63.44% | 58.86% |
| Candidate off | 72.97% | 62.23% | 56.06% |
| Timer notifications | 73.58% | 62.89% | 58.78% |
| Memory lookup | 78.86% | 66.47% | 57.08% |
| Combined | Warmup failed | Not run | Not run |
| Original reference repeated last | 74.15% | 63.72% | 58.57% |

Timer notifications did not improve speed versus the original reference. Memory lookup improved one-device speed by approximately 6–7% and four-device speed by 4–5% relative to the two original references, but it did not pass reliability acceptance. At six devices, the controller on physical core 2 averaged 32.53%, reached a minimum five-second speed of 17.85%, completed only 94 identity reads and reported seven measured Servlink timeouts. The other five controllers averaged approximately 62.0%. That affected controller consumed 56.94 CPU seconds during the 60-second measurement; a simply idle assigned CPU does not explain the low guest progress. The current evidence does not locate the cause inside guest code, timer handling, translation, or communications.

The combined candidate exited its profiling stage with `Firmware warmup failed: [[]]`, before recording any capacity measurement. That message does not distinguish a running guest stalled below the readiness threshold from absent progress, unavailable Servlink, or an exited process. It must not be called a proven native crash or assigned a speed value. The suite continued and the final original reference completed normally. The top-level optimization stage correctly reported exit code 1.

Original, off and timer modes had no recorded measured controller/Servlink errors. Successful-read latency maxima do not include the seven failed five-second requests in the memory case. Reference speeds before and after the sweep were close; the large memory outlier and combined readiness failure preclude promotion even though the small-count memory gain is promising.

All fixed guest-time runs stopped at the requested 20,000 ms diagnostic deadline. Strict reference equality still failed, including between the two original runs, because program-counter/address and call-chain snapshots differed. NAND operation counts, watchdog, boot and CAN records matched. This unresolved diagnostic comparison cannot establish instruction-level equivalence.

The research harness now retains a bounded native stderr tail and writes a separate failure JSON before cleanup: PID, exit status, assigned core, latest guest time/heartbeat age, framebuffer count, controller errors, and all readiness-period Toolkit errors/read counts. It preserves the original warmup deadline and failure outcome; it does not retry or conceal a failure. This logging change is in source for the next kit and is not present in the archive already tested. No new native candidate or replacement kit was promoted on these results.
