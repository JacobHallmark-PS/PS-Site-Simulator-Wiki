# XT cache research

30 September 2026. Goal remains complete original-device functionality at sustained real-time speed across available physical cores. These candidates do not complete the plant interface or establish physical parity. Original runtime, site-pack default, firmware, OS, application, settings, release version and parity scores remain unchanged.

## CPU-owned mask reads

`prepare-xt-cached-source.py` creates a separate source tree. `build-xt-speed.ps1 -Feature cached -Phase none` builds it with O3/LTO, without PGO. `XT_CACHED_READS=1` permits three aligned four-byte IPIC mask reads (`0xc20`, `0xc24`, `0xc38`) to avoid instruction-counted MMIO recompilation when the access is within a translated block. The predicate checks the exact XT memory region, instruction counting, no replay and one CPU. Normal callbacks and locking remain. Writes, fetches, other registers, other widths and other machines retain the original path. This preserves modeled CPU-owned values; it is not proof of the fitted physical controller's register timing.

Executable SHA-256: `3eed784f074951df073bbdac9b128009d8ba59496fb6a59099ef18698b9669ce`.

The synthesized PPC fixture writes two distinct values to each mask and reads them into RAM. It also reads ordinary status and checks completion. The actual candidate passed both off/on runs; the on run counted six bypasses and the off run zero. All eleven native interface regressions passed, with register-fast disabled and original pacing selected, including P1 panel pause/keys, actual Servlink, full NAND kernel loading and copied-folder startup. The original executable-manifest test is excluded for the separately hashed candidate.

`evaluate-xt-cached.py` recorded six 20-guest-second diagnostic stops and nine capacity intervals. Capacity used unchanged `shift=1`, static P2 contacts, Ethernet, drained panel connections, five read-only identity polls per second, distinct Windows-reported physical cores, readiness/warmup and 20-second measurements. Developer host is Ryzen 9 7900X; this is not Intel or full-plant acceptance. Evidence: `artifacts/xt-research/qemu/profiles/cached-mask-first` and `cached-native-tests.log`.

| Mode | One XT | Four XTs | Twelve XTs |
| --- | ---: | ---: | ---: |
| Off | 80.87% | 75.13% | 68.18% |
| On | 84.90% | 74.78% | 69.28% |
| Off repeated | 84.84% | 75.11% | 69.30% |

All capacity stages exited successfully with zero measured controller or identity-polling errors. The final off run matches the on run at one and twelve devices; four devices were slightly slower with the path on. No repeatable speed gain is demonstrated. The diagnostic on runs counted only two bypasses each: shared register-load instruction PCs acquire QEMU's existing block boundary through other MMIO accesses. The path stays disabled and is not promoted or packaged as a new user build.

Boot-line, NAND operation counts, watchdog records and CAN snapshots agreed across the diagnostic stops. Full PC/call-chain comparisons failed, including off versus itself. The strict records are retained, not relaxed into a passing equivalence gate. Full instruction-state equivalence remains unresolved.

## Precise page-cache clearing

`prepare-xt-page-cache-source.py` creates an independent candidate based on the speed source, without the mask-read or earlier event/data-TLB modifications. `XT_PRECISE_PAGE_CACHE=1` restricts jump-cache bucket clearing to entries whose stored virtual PC begins on the requested page. Existing callers still clear the previous page for crossing blocks; all hardware/software TLB invalidation, translation flags, code remapping and self-modifying-code invalidation remain in their existing paths. Unrelated virtual pages that collide in the bucket may survive. The switch defaults off and initializes through GLib's thread-safe once facility.

`test-xt-page-cache.py` extracts the actual clearing function and hash function into a controlled C fixture to check affected-page clearing, preceding-page calls, colliding unrelated pages and an absent cache. It passed off/on. `test-xt-page-remap.py` executes synthesized PPC instructions through the actual candidate: a real instruction miss populates the read-only ICMP register, a RAM handler loads instruction TLB mappings, `tlbie` invalidates a remapped page, calls verify results on that page and another colliding page, and code modification plus `icbi`/`sync`/`isync` verifies the changed instruction. Both modes passed. The first fixture attempt incorrectly tried to write ICMP and failed in off mode; the fixture was corrected to generate real misses, without changing the QEMU candidate or weakening its assertions.

All eleven native interface regressions passed. Candidate SHA-256: `e0660952266ba7c9a6a9523ce31f411d6b0e198dbb3dc1f4ea9afb20d1f5a501`. Capacity conditions match the mask-read sweep above; records are under `profiles/page-cache-first`.

| Mode | One XT | Four XTs | Twelve XTs |
| --- | ---: | ---: | ---: |
| Off | 82.37% | 74.67% | 68.68% |
| On | 82.17% | 77.70% | 70.74% |
| Off repeated | 82.48% | 74.11% | 68.79% |

All nine stages exited successfully with zero measured controller or identity-polling errors. The on run improved approximately 4.1–4.8% at four devices and 2.8–3.0% at twelve; one device was unchanged/slightly slower. This is one short sequential sweep, not sustained 100% or endurance acceptance. Slowest twelve-device mean was 68.58%, with a lowest recorded five-second window of 67.32%. Full fixed-stop records matched across the first off and both on runs, but one final off repeat differed in PC/call-chain. Nondeterministic strict comparisons remain a gate. The candidate is not promoted to the standard site pack.

## Cache fallback counters

The separate diagnostic source generator now instruments the actual fast-cache/global-table lookup path when `XT_PROFILE_LOOKUP=1`. It records first-failure categories without changing the lookup result. Atomic counts are diagnostic overhead, not an acceptance executable. `profile-xt-lookup.py` retains raw logs, the executable hash and the unmodified fixed-stop state. The diagnostic package also carries the original portable launchers.

First original-timing P2 startup/20-guest-second capture, hash `f582fe1fc71d222923e534fd019af17f5536c2b5f9daea76e3fcec517a052184`, evidence `profiles/lookup-first`:

| Lookup outcome | Attempts |
| --- | ---: |
| Fast-cache hit | 155,695,683 |
| Empty entry | 14,631,268 |
| PC collision | 5,447,050 |
| Base mismatch | 0 |
| Execution flags mismatch | 2,068,512 |
| Block-control flags mismatch | 44,183 |
| Completed global-table hit | 21,684,270 |
| Completed global-table miss | 174,498 |

There were 177,886,696 fast lookups, of which 22,191,013 missed. Of those misses, approximately 65.9% were empty entries, 24.5% PC collisions and 9.3% execution flags; block-control flags contributed approximately 0.2%. These are attempt counts, not exclusive CPU-time costs. 332,245 global lookups did not reach the completion counter; an MMU exception can exit that path. Startup and active execution are combined; no steady-state attribution is asserted from this one capture.

`prepare-xt-wide-cache-source.py` creates a separate 16,384-entry candidate (14 hash bits) from the precise-page source. The previous cache has 4,096 entries (12 bits). All lookup checks, invalidation callers and page-hash grouping derive from the existing constants. The page-clear switch still defaults off. This targets measured PC collisions; it cannot fix every empty entry. No default or physical-parity change is made.

The larger-cache build passed both modes of the extracted page-clearing fixture, real PPC remapping/code-modification fixture, all eleven native interface checks and the original P2 application's 23-contact raw/filtered-storage check. SHA-256: `8dc6ddbda884a2203766de52bbcecd64e75ecbb812110f53afded011ff7515a1`. Evidence is under `profiles/wide-cache-first`; both executables used precise page clearing, original shift=1 and original pacing, with register acceleration disabled.

| Cache entries | One XT | Twelve XTs |
| --- | ---: | ---: |
| 4,096 | 81.5% | 70.5% |
| 16,384 | 82.4% | 70.7% |
| 4,096 repeated | 84.1% | 70.9% |

All fixed-stop records matched the reference in all six captures. Capacity stages exited successfully; the candidate's slowest twelve-device mean was 68.7%. The repeat reference exceeded the candidate mean at both counts, so this sweep demonstrates no repeatable improvement. The larger cache remains a research executable and is not included in the default build.

## Hardware callback costs

The separate profile build now optionally times DMA service, interrupt recomputation, MMIO reads/writes and NAND reads/writes with the Windows performance counter. `XT_PROFILE_HARDWARE=1` enables these diagnostic wrappers; they preserve callback arguments, return values and side effects. Timings are inclusive of nested callbacks and counter overhead, so they must not be summed as exclusive CPU time. Cache lookup instrumentation was disabled for this capture.

`profiles/hardware-cost-first` records a 16.0008-second wall run through startup and 20 guest seconds. The budget callback ran on the CPU thread while the CPU was halted. Raw instruction count was 5,076,328,348; guest time was exactly 20,000,000,000 ns. This single snapshot does not establish the cause of earlier strict-state variation.

| Callback | Calls | Inclusive seconds |
| --- | ---: | ---: |
| DMA service | 4,058,919 | 0.09274 |
| Interrupt recomputation | 4,058,919 | 0.29037 |
| MMIO read | 2,465,219 | 0.10221 |
| MMIO write | 2,939,755 | 0.31223 |
| NAND read | 10,741,779 | 0.16745 |
| NAND write | 3,621,513 | 0.09887 |

The direct machine callback bodies account for a small part of this wall run, even with their measurement overhead. These counts do not include the surrounding QEMU I/O dispatch, translation, block exits or scheduling. Optimizing the small callback bodies alone cannot cover the measured aggregate speed deficit. Executable SHA-256: `de1aaac89a348023ad1982c7ec19de597a5fcbcf746c5326d3569598695f5d7e`; no shipping binary changed.

## Shared-lock acquisition costs

The next diagnostic build times BQL acquisitions by caller and counts actual MSR writes, without altering interrupt masks or delivery. `XT_PROFILE_LOCKS=1` enables it; all counters and timers remain diagnostic overhead. Acquisition elapsed time includes blocking, counter overhead and lock acquisition; it is not exclusive CPU time. Evidence is under `profiles/lock-cost-first` and `profiles/lock-cost-long`, executable SHA-256 `d6a1fd3d8832dd60ae72161a829b478839c9d1557d327b009a606c51bc6a2e53`.

| Caller | First 20 guest seconds: calls / acquisition seconds | First 80 guest seconds: calls / acquisition seconds |
| --- | ---: | ---: |
| CPU execution | 11,885,273 / 0.4013 | 59,505,221 / 2.4198 |
| MSR store | 11,784,436 / 0.3515 | 59,224,255 / 2.0604 |
| Interrupt recomputation | 16,046,110 / 0.4646 | 70,309,950 / 2.5328 |
| Other CPU callers | 20,698,723 / 0.6369 | 58,780,019 / 2.9280 |
| Main/helper callers | 230,546 / 0.0875 | 1,762,798 / 0.7231 |

Wall elapsed times were 17.6647 and 69.7991 seconds. The two independent runs differ by about 188.94 million acquisitions across 60 additional guest seconds; this is recurring work, not only boot loading. MSR writes were 16,046,111 (65,279 unchanged) and 70,309,951 (468,041 unchanged). Skipping identical writes alone cannot address the deficit: they represent approximately 0.4–0.7% of writes. The next diagnostic records actual interrupt-request flags at the CPU execution lock site before choosing a candidate; the request type must be measured rather than inferred from the acquisition count.

The request-type capture (`profiles/interrupt-request-first`, diagnostic SHA-256 recorded in `locks.json`) counted 5,991,278 EXITTB-only requests, 100,720 hardware-only requests and 141,311 combined requests, with no other combinations at that measurement site. This records the pre-lock atomic snapshot, not a claim that no request could arrive concurrently afterward.

`prepare-xt-local-exit-source.py` creates an independent candidate from the speed source. `XT_LOCAL_EXIT_TB=1` enables it only through XT machine initialization. At the existing CPU interrupt-check boundary, a single icount CPU with replay disabled can clear an EXITTB-only request using QEMU's existing atomic `cpu_reset_interrupt` and set the previous block pointer to null. The original interrupt check immediately follows; concurrently raised other bits survive the atomic clear. Hardware, combined requests, debugger/reset/halt flags, replay, multiple CPUs and non-icount execution retain the existing path. The switch defaults off; no guest clock, mask or application storage changes.

The extracted helper fixture tests every combination of request bits through `0x3fff`, both enabled states, replay modes, multiple CPUs, a different CPU and disabled icount. It also injects each other interrupt bit between the observed request and atomic clear and verifies that the bit survives. This fixture passed; real firmware/native checks and capacity measurements remain required before considering promotion.

The candidate subsequently passed all twelve native/contact checks in 184.195 seconds. Candidate SHA-256: `a69ca730c9651b61e411570f9248adb2115491bd707bcfa5174c18764d94fcfd`. At one/twelve devices, off measured 81.49%/69.44%, on 80.37%/69.59%, and repeated off 82.40%/69.61%. All stages completed with zero measured controller or identity-poll errors. No repeatable gain is demonstrated, so it remains disabled. Strict stop snapshots differed in PC/call-chain in both on captures and one final off capture; NAND, watchdog, boot and CAN records matched. The strict gate remains unresolved.
