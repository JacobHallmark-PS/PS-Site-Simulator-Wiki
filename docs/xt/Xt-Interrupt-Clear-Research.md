# Interrupt request clear research

Status: separate opt-in candidate rejected for promotion. Actual-body fixture and twelve native firmware/interface tests passed, but paired capacity measurements show no repeatable gain. Ordinary repeated-state comparisons also vary, including with the switch disabled. It is not promoted into the site pack.

`prepare-xt-request-clear-source.py` creates a separate source tree from the speed candidate. `XT_REQUEST_CLEAR=1` registers only the XT CPU. `ppc_maybe_interrupt` retains its original BQL guard and complete unmasked-interrupt evaluation. The interrupt-set path remains unchanged. When no interrupt is deliverable, the registered CPU avoids `cpu_reset_interrupt(HARD)` only if an atomic read observes HARD already clear. Other CPUs and the disabled case retain the original atomic clear.

The existing `cpu_reset_interrupt` body is an atomic AND with the inverse mask, with no additional callback or wakeup. QEMU's `cpu_interrupt` asserts BQL ownership, and this change observes the clear bit while the existing BQL guard is held. It does not skip the lock, read pending interrupts outside that lock or suppress evaluation based on an unsynchronized pending flag. Concurrent changes to other request bits remain intact.

`test-xt-request-clear.py` compiles the actual original/candidate recomputation bodies and actual atomic-clear body. It checks all 16-bit request masks, deliver/no-deliver, enabled/disabled and other-CPU cases, plus interleaved arrivals of other request bits. It verifies that both paths retain locking and interrupt evaluation, that non-HARD bits match, and that only redundant clear invocations differ. The fixture checks that QEMU's interrupt producer still requires the BQL. This bounded fixture passed; it does not represent a physical-controller trace.

The candidate build succeeded, SHA-256 `0ad273766fe1fd99602f46adbe179e9ab7c7d76990e6d6704854de4d5e8e6772`. All twelve native firmware/interface checks, including original-application P2 contact filtering, passed in 182.630 seconds with the switch enabled, original pacing and register fast path off (`request-clear-native.log`).

The original-timing paired sweep (`profiles/request-clear-first`) uses at least 25 seconds warmup, 30 seconds measurement, original contacts, Ethernet and 5 Hz Toolkit identity reads. All six capacity stages exited successfully.

| Switch | One XT mean | Twelve XT mean | Twelve XT slowest | Lowest fleet five-second window |
| --- | ---: | ---: | ---: | ---: |
| Off | 86.92% | 69.33% | 68.08% | 66.41% |
| On | 85.77% | 69.39% | 67.31% | 64.88% |
| Off repeated | 87.49% | 69.64% | 66.26% | 64.73% |

The difference at twelve devices is smaller than the disabled repeat variation, and one device became slower. No speed gain is accepted. Every ordinary fixed-state repeat pair varied, including both disabled pairs (`validation.json`); the strict gate is retained and no mismatch is normalized away. Successful interface tests and capacity-stage exit codes do not establish deterministic state equivalence or physical parity.

The shipping executable remains SHA-256 `111e04eb318e00946c908811dd1b869d1f24eb06f57adc90b4850751686c8342`. Firmware, application, NAND and settings are not rewritten. Real sensing/output ownership and sustained real-time capacity remain outstanding.
