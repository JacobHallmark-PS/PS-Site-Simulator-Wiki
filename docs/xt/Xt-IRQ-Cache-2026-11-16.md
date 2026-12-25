# CPU interrupt handle cache experiment

The final RTC/NAND candidate still measured only 0.96678 and 0.98511 guest seconds per wall second for two P1 controllers over 119.986 seconds. Host CPU averaged 0.10652 core; native CPU averaged 1.13112 and 1.15808 cores. Both framebuffers rendered, each contact writer completed 1,359 writes, and the maximum dispatcher pump gap was 30 ms. This desktop observation does not meet the two-controller full-speed goal or establish busy-laptop capacity.

The existing `Xt-Performance-Profiling.md` hardware-cost capture identified 20,212,383 interrupt updates totaling an estimated 1.364 inclusive seconds in its instrumented workload. Those numbers are not an exclusive cost or a predicted gain. Inspection of the current source found `xt_update_irq` still calling `qdev_get_gpio_in(DEVICE(s->cpu), PPC6xx_INPUT_INT)` on every update. QEMU's `hw/core/gpio.c` obtains the named GPIO list, checks the index and returns its input handle. The machine creates its fixed CPU with `cpu_create` before runtime device callbacks; this experiment retains that same realized input handle.

`prepare-xt-rtc-irq-cache.py` creates a separate source tree from the verified RTC/NAND parent. It adds a cached handle and an opt-in `XT_CACHE_CPU_IRQ=1` selector, binds the handle immediately after CPU creation, and selects it at the existing interrupt call. The complete interrupt-level calculation, call count, ordering, firmware bytes and guest instruction timing remain unchanged. Disabled execution retains the original lookup at every update. All three edits have an exact whole-parent inverse in the provenance record. The verified RTC parent and canonical native sources remain untouched.

The isolated O3/LTO build completed all 1,289 steps. Its executable SHA256 is `79e26df75b003e6e6b22c2ff7eb3d3af9a1c83765f907bdaa5aee15063b48ba4`. With the cache enabled, all 12 P1 inputs reached their original application filters across 14 vectors. This narrow regression does not independently qualify all P2 behavior or physical timing.

The same candidate binary then ran cache off and cache on, sequentially, with fresh independent controller state, 30 seconds warmup and 120 seconds measurement. No Qwen model or other native test ran during either measurement. Both runs rendered both displays, continued contact writes, and stopped their native owners.

| Selection | GEN1 progress | GEN2 progress | GEN1 CPU cores | GEN2 CPU cores | Host CPU cores | Maximum dispatcher gap |
|---|---:|---:|---:|---:|---:|---:|
| Off | 0.969123 | 0.991622 | 1.128204 | 1.158541 | 0.116010 | 27 ms |
| On | 0.975022 | 0.993356 | 1.140911 | 1.143646 | 0.103388 | 28 ms |

Combined native CPU consumption was effectively unchanged (2.28675 versus 2.28456 cores). The small progress differences are insufficient to establish a repeatable speedup against the preceding run variation and coarse heartbeat-based observation. The first controller remains below full speed. The cache therefore **remains default-off and is not selected by the local tester**. No guest delay, timer, contact transition, clock ratio or instruction stream was shortened to improve these numbers.

Evidence: `artifacts/xt-research/terminal-expectations-20261116/fleet-irq-cache-off.json`, `fleet-irq-cache-on.json`, and `irq-cache-p1-contacts/result.json`; source provenance is in `qemu-11.1.1-rtc-irq-cache/rtc-irq-cache-source.json`. The verified local tester retains runtime `acb77def…49640`. Further performance work needs a bounded profile of the remaining native execution/pacing cost in this exact two-device workload; these results do not justify promoting the cache or claiming busy-laptop capacity.
