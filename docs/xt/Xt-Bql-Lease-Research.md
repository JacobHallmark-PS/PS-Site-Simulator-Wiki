# Bounded BQL ownership research

Status: isolated, opt-in candidate; repaired native checks passed, capacity comparison found no useful sustained gain. It remains disabled. The default runtime, original firmware/OS/application/settings, site pack and parity scores are unchanged.

Direct diagnostic captures found approximately 189 million additional BQL acquisitions over 60 additional guest seconds. Moving helper threads improved one controller but reduced twelve-controller throughput. The CPU-local EXITTB shortcut passed native checks but showed no repeatable gain. Those results motivate reducing repeated physical lock transitions without discarding the original guest work or hardware events; evidence is in `Xt-Cache-Research.md` and `Xt-Performance-Profiling.md`.

`prepare-xt-bql-lease-source.py` creates a separate source tree from the speed candidate. `XT_BQL_LEASE=1` enables the experiment through XT machine initialization. It does not include the cache, data-TLB, event-notification or CPU-local EXITTB experiments. Build with `build-xt-speed.ps1 -Feature bql-lease -Phase none`.

The existing round-robin CPU loop already physically owns the BQL before running a CPU. The candidate may retain that physical ownership across one CPU run while preserving its logical lock/unlock state. Calls from the owning native thread update that logical state; other threads still acquire the physical Windows lock and wait normally. On return, the CPU restores logical ownership, ends the lease and continues the existing loop. Original exception, atomic-execution, debug, timer and work-queue paths remain present.

Eligibility requires one XT CPU, icount, replay disabled, the correct native CPU thread and the standard BQL lock callback. Existing earlier guest deadlines win. The instruction budget is additionally capped at the count corresponding to 100 microseconds of guest time via `icount_round(100000)`; the guest clock shift and hardware periods are unchanged. This is a guest-time bound, not a guaranteed wall-time bound on an overloaded or suspended host. Incoming main-thread work may wait until the CPU yields physical ownership. Communication latency, fairness and event ordering therefore require explicit native/capacity/trace checks; they are not inferred from the controlled fixture.

`test-xt-bql-lease.py` extracts the actual lease, lock, unlock and condition-wait wrapper functions into a native Windows fixture. A competing thread remains physically blocked across 10,000 logical lock transitions, enters after physical release, and can enter during an existing condition wait. Ownership and logical state restore correctly after that wait. Disabled icount, replay, multiple CPUs, a different/native-thread mismatch and a custom lock callback use the original path. This fixture passed.

The initial QEMU compile found a missing icount declaration header in `system/cpus.c`. The source generator was corrected to include `exec/icount.h`; the rebuilt candidate succeeded. Initial candidate SHA-256: `676e5508f258ec42848071479a12c1f57fbe58791d2fcc48dd2bf1a758532522`. Eleven firmware/interface checks passed, including P2 raw/filtered contacts, but the relocated portable launcher repeatedly exceeded its existing ten-second timeout with a one-millisecond diagnostic budget. The capacity sweep was correctly prevented from running. Logs: `bql-lease-native-tests.log` and the repeated check recorded in the session.

`bql-lease-hang.json` is a dedicated stall capture, including sleeping endpoints rather than the capacity sampler's usual advancing-thread filter. The CPU continued executing while the main thread waited in the physical BQL acquisition; the diagnostic stop record was already emitted. This supports lock starvation, rather than a missing diagnostic deadline. Sampling percentages in this capture are not performance measurements.

The revised candidate counts pending physical BQL acquisitions. A pending waiter prevents a new lease; if one arrives during a lease, the next logical acquisition relinquishes the lease and uses the original physical lock path. The end-of-run lease cleanup permits this earlier relinquishment. Original replay-disabled eligibility remains required. The native fixture now verifies both 10,000 uncontended retained transitions and waiter-driven relinquishment, as well as condition waits and fallback eligibility. It passed. Three consecutive relocated-folder checks then passed in 4.562 seconds total with the original deadlines and assertions unchanged (`bql-lease-portable-fairness.log`). Full candidate firmware checks and off/on/off-repeat capacity measurements remain pending; the revised candidate is not promoted.

## Revised candidate measurements

The revised executable SHA-256 is `fda3f13176cde67739dc5da2a5bdda790e60b5dadd216c4406ea4b425ca2a710`. All twelve candidate firmware/contact checks passed in 183.440 seconds. The sequential comparison in `profiles/bql-lease-fairness` retained original shift 1, original pacing, register fast path off, distinct physical-core leases, contact inputs, Ethernet and five identity reads/second. Each measured stage lasted twenty seconds after readiness/warmup. No compiler or competing firmware diagnostic ran during capacity measurements.

| Mode | One XT mean | Twelve XT mean | Twelve XT slowest |
| --- | ---: | ---: | ---: |
| Off | 83.67% | 68.40% | 66.58% |
| On | 84.45% | 69.53% | 67.78% |
| Off repeated | 82.62% | 69.08% | 67.71% |

All six measured stages exited successfully with zero measured controller or identity-read errors. The on twelve-device minimum five-second window was 65.82%. These small differences are close to the reference variation and do not demonstrate a useful sustained gain. Initial off and both on fixed-deadline records matched completely; the final off repeat disagreed between its two captures, so strict equivalence remains unresolved. The experiment stays disabled and is not promoted. The portability failure and repair are retained as evidence rather than hidden by changing the test timeout.
