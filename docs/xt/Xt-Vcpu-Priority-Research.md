# CPU-thread scheduling research

Status: opt-in host diagnostic, original QEMU executable unchanged. All six complete guest-state comparisons passed. The matched capacity measurements found no repeatable benefit; retain the inherited shipping priority. No speed claim.

The connected scope/panel diagnostics still recorded post-warmup timing lag beyond one hundred milliseconds while their recorded panel callbacks remained below one millisecond. Sparse CPU-path measurements did not capture equally large individual delays. This does not establish a cause; testing host scheduling separately avoids removing original guest work.

The profiling tool's vcpu-priority option identifies the sole emulated CPU thread through QEMU's own query-cpus-fast interface, changes only that thread's Windows base priority and reads it back. Inherit is the default and makes no priority API call. Explicit normal is zero, above-normal one and highest two. The experiment uses normal/above-normal/normal-repeat on identical process CPU sets, with original instruction shift, strict pacing, empty-list filters and corrected occupancy. It uses the retained compiler-trained runtime cdfb31a3332d95c4bfe89b2d75ebace855ea6685bea85f6ae3e83bb06e6ee754. Settings, OS, firmware, application and emulated instruction/interrupt/timer behavior remain unchanged. This does not guarantee host dispatch deadlines or physical timing calibration.

The native Windows setter checks OpenThread, SetThreadPriority and GetThreadPriority results and closes the handle. Failed or mismatched settings stop measurement. Both ten-second smoke cases requested/read back the correct value, with zero controller and measured Toolkit errors and zero discarded deficit. They are smoke checks, not capacity evidence. Evidence: artifacts/xt-research/profiles/vcpu-priority-smoke-first/{normal,above}.json.

The evaluator repeated each fixed twenty-guest-second normal/above-normal/normal-repeat state twice, using the actual priority setter while retaining the full XT_STOP, XT_WATCHDOG, XT_MSCAN, XT_BOOT_LINE_HEX and XT_CALLCHAIN records. All were identical. It then measured one and twelve devices for sixty wall seconds per case, with twenty-five-second warmup, contacts, panel, Ethernet and five requested Toolkit identity reads per second. Native compilation and intrusive sampling remained absent during these measurements. Priority readbacks and per-thread CPU statistics are retained in artifacts/xt-research/profiles/vcpu-priority-capacity-first.

| Case | Devices | Mean speed | CPU seconds/device | Maximum lag ms |
| --- | ---: | ---: | ---: | ---: |
| Normal | 1 | 99.9888% | 34.422 | 78.861 |
| Above normal | 1 | 99.9919% | 35.250 | 94.962 |
| Normal repeat | 1 | 99.9941% | 35.578 | 79.753 |
| Normal | 12 | 99.9249% | 45.155 | 307.306 |
| Above normal | 12 | 100.0258% | 44.371 | 135.939 |
| Normal repeat | 12 | 100.0309% | 44.549 | 133.025 |

All measured cases had zero controller/Toolkit errors, phase rebases and discarded deficit. Above normal improved over the first fleet control but matched the repeated normal control. That variation does not justify a priority policy change. Average real-time throughput still does not establish continuous real-time operation or complete plant functionality. These measurements used the local Ryzen host; Intel hybrid-core behavior remains unverified.
