# P2 repeated live input windows

The original firmware has passed a finite raw-input transport check twice. This is recorded in `artifacts/xt-research/qemu/profiles/p2-ac-live-owned-cleanup-wire-native-root-first/result.json`, SHA256 `3635f515737aad85fdfd8d1786524e3a51bd13e1a6a9858b654f7e3a6479a998`. Each run accepted, started and completed 64 synthetic frames. Both original RX channels retained all 128 complete records, their raw words, destinations and CITER progression. START intervals were exactly 100,000 ns, without late starts, and the final physical stop was exactly 25,006,450,000 ns.

Every QMP, stderr, panel, clock and input reader observed actual EOF and joined. No reader required cancellation or forced closure; no partial frame or queued record remained. Each owned native process acknowledged QMP quit and exited unforced with code zero. Initial and final private NAND, complete panel bytes, complete RX history, and the retained terminal observations agreed between the repeats. The final private NAND was 5,100,220 bytes, 2,410 pages, SHA256 `298df0b5476d6c61866f4d64c69c45932ccaaa8e81a8dfec5d3edd2b3afa4147`.

The five firmware terminal groups in the bounded quit observations were empty. They do not establish the original complete 60-second terminal state. That acceptance comes from the separately bound eight-state prerequisite, SHA256 `7000fe6921acd6d03145d6b375e0b7f1ba7b102d87046550af54f8280ea1a005`. The five transport readers and five firmware terminal groups are different requirements.

## Separate finite successor

`scripts/emulator/xt/verification/verify-xt-p2-ac-live-repeated-window-native.py` is a source-only prepared successor. Its complete inverse to the frozen single-window driver is retained in `profiles/p2-ac-live-repeated-window-source-plan-agent-first/result.json`. It preserves the original protocol, readers, QMP handling, original-state prerequisite, process ownership, failure cleanup and native sources.

The next native check sends the same immutable 64 frames in three windows:

| Window | Frame ordinals | Input sequence | Clock advance sequence | Exact stopped target, ns |
| --- | --- | --- | --- | --- |
| 1 | 1–16 | 2 | 3 | 25,001,650,000 |
| 2 | 17–32 | 3 | 4 | 25,003,250,000 |
| 3 | 33–64 | 4 | 5 | 25,006,450,000 |

There is one BEGIN and one owner throughout. All 64 absolute deadlines and 1,152 raw words stay unchanged. Each next COMMIT requires the prior actual stopped target, the contiguous ordinal and sequence, an actual drained boundary ACK with flags exactly 19, and a QMP stopped recheck. No pending frame stands for a completed frame. The final target remains unchanged, and all 128 original RX records remain mandatory. The bounded diagnostic budget is therefore sufficient without hiding or sampling records.

The driver requires explicit paired path/SHA arguments for `--bindings`, `--original-state`, `--source` and `--single-window`. The single-window prerequisite must be the exact completed result cited above. Native execution additionally requires `--run`; default execution only emits the bound plan. Each successful repeated-window case must match the single-window whole NAND, complete original RX history, panel bytes, and retained terminal observations. Two repeated-window cases must also agree with each other. All five actual EOF/drain/ownership gates remain mandatory.

`scripts/emulator/xt/verification/test-xt-p2-ac-live-repeated-window-source.py` passes five constructed positive controls and 36 rejection controls. These include incorrect ownership, sequence, hash, one-nanosecond boundary error, active or due drain flags, incomplete middle-window progress and wrong raw-frame cadence. Constructed ACKs and boundary counters are explicitly fabricated test inputs. Retained parent RX data exercises the parser; it does not prove successor native execution. The bound emit-only check launches no guest.

## Remaining live contract work

The finite successor exercises repeated fully drained windows. It does not exercise retention of an active transfer or a START exactly due at the stop boundary. Those need separate exact native cases with immutable retained tail words and original lane, destination and CITER fields. The final check must drain the entire tail before quit; a transport shutdown is not a source END command.

Reset and quarantine also require separate native negative cases. The source resets the device epoch and queue, preserves the highest accepted clock epoch, and does not emit a new input HELLO from its reset callback. A malformed packet, missing input owner, or channel disconnect quarantines the source and invalidates clock admission. Reopening a socket is insufficient to accept a new owner. Recovery must be tested in the order: stop and join old host owners, reset the owned device, obtain a fresh actual HELLO and actual physical-stop time, use a clock epoch above the retained highest epoch, then revalidate original firmware/PSC/DMA readiness before BEGIN. Stale connection/device/clock packets must remain rejected. No reconnect or reset behavior is inferred from the present successful window check.

The shipping plant still needs a per-device raw producer and instructor clock coordinator, original firmware output ownership, durable settings/storage, complete communications, and sustained capacity measurements. Physical terminal-to-raw scaling, GPIO29 timing and site analog conversions remain unresolved. These tests use explicit synthetic raw words and do not invent an engineering-unit calibration. Neither the finite parent nor this source-only successor establishes a speed gain or complete continuous plant operation.

## Actual repeated-window result

After the source-only preparation above, the root-owned native run passed twice. Aggregate `profiles/p2-ac-live-repeated-window-native-root-first/result.json` has SHA256 `2e4090888e870d27512ba06f451256c3d4c984cd31197f665c77830207d95951`. Both cases used the same native executable and immutable full input/NAND/runtime prerequisites.

At each of the three exact targets in the table, accepted, started and completed counters were respectively 16, 32 and 64; no active or unstarted frame remained. Every boundary had an actual drain ACK with flags 19 and a stopped recheck. All 128 RX records and all input words were retained, with exact 100,000 ns START intervals and zero late starts or source errors.

Each case passed all six complete comparisons against the actual single-window baseline: initial NAND, final NAND, original RX history, original panel bytes, retained terminal literal bytes and parsed observations. The two repeated-window cases also passed those six comparisons against each other. Final NAND stayed at 5,100,220 bytes, 2,410 pages and the same `298df0b5…afa4147` SHA256 reported above. Each owned guest acknowledged quit and exited unforced with code zero. All five readers observed literal EOF and joined without error, forced closure, partial bytes or unconsumed records.

This establishes finite repeated fully drained raw windows through the original firmware paths. The original complete terminal groups still come from the separate eight-state prerequisite. An exact START-deadline stop with a retained due or active tail, reset/quarantine recovery, physical calibration, continuous plant operation and performance remain separate requirements.
