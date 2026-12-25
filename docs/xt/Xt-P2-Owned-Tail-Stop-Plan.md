# Exact-deadline P2 owned-tail stop

The next finite check stops at the existing 16th sample deadline, 25,001,600,000 ns. It sends the same first 16 frames, then appends the remaining 48 with first ordinal 17 and input sequence 3, through the existing final target 25,006,450,000 ns. All 64 absolute sample deadlines and 1,152 raw words remain unchanged. There is no native source or protocol change.

The frozen source explicitly permits an owned tail at this boundary. `xt_live_boundary` requires `started_last + due == accepted_last` and `completed_last + (active_frame ? 1 : 0) == started_last`. There can be at most one unstarted frame, and it must be due exactly at the actual stopped time. `xt_live_decode` keeps the current active frame and the one due frame before appending the new payload. It leaves their original lane/completion/destination/CITER state intact.

These are the permitted first-boundary states. The checker preserves the actual state rather than choosing one in advance:

| Actual state | Accepted | Started | Completed | Active | Owned due | ACK flags |
| --- | --- | --- | --- | --- | --- | --- |
| All 16 completed | 16 | 16 | 16 | No | 0 | 19 |
| 16th transfer active | 16 | 16 | 15 | Yes | 0 | 21 |
| 16th START due | 16 | 15 | 15 | No | 1 | 25 |
| Previous transfer active and 16th START due | 16 | 15 | 14 | Yes | 1 | 29 |

Flags 19 at this exact target do not prove tail carry. The native execution path retains that ACK and continues to final drain, but the post-capture tail checker rejects the result as “this run did not exercise owned-tail carry.” It never changes completed counters or forces a drain flag at the due boundary.

The next COMMIT must preserve the actual started, completed and active fields. Its unstarted count must be 48 plus the retained due count; its ACK must keep the corresponding active/due flags. The native stderr chronology must also match the first boundary: every fully completed frame has both original RX records before the boundary, an active transfer has at most one completed RX lane, and a due 16th frame has no prior RX completion. Missing tail RX is not inferred from acceptance. All remaining complete RX records must appear at or after the actual first boundary.

The final boundary must drain all 64 frames, reach the exact requested time, retain exact 100,000 ns START cadence and produce all 128 original RX records. The completed case must match the actual single-window full RX history, whole initial/final private NAND, complete panel bytes, and retained terminal observations. Two repetitions must also match each other. If a permitted active-tail state changes an actual RX timestamp, the whole-history baseline comparison stays failed; structural ownership alone does not override it. All five actual EOF/drain/ownership gates remain mandatory.

The separate driver is `scripts/emulator/xt/verification/verify-xt-p2-ac-live-owned-tail-native.py`, SHA256 `a046063984ce29900ca3dc98523aeb68daa14b8896cb73914b06e178d6cda710`. Its source preparation preserves a complete inverse to the frozen repeated-window driver and byte-identical readers, QMP handling, original-state prerequisite, cleanup, private-NAND comparison and failure joins. It uses the same explicit runtime/eight-state/raw-input/single-window path and SHA arguments. Default execution only emits the plan; root-owned `--run` is required for native evidence.

Source-only controls pass six positive cases and 38 rejections, including due, active, partial-lane and active-plus-due constructions. They reject false drain, stale owner/epoch/ordinal/hash, premature completion, dropped retained due frames, missing RX lanes and altered raw words. All ACKs, progress counters, clock counts and reordered RX chronology in these controls are constructed inputs. They are not evidence of actual successor native behavior. A fully bound emit-only invocation launched no guest.

Native execution of this candidate is still pending. Reset/quarantine recovery, engineering-unit calibration, GPIO29 timing, continuous plant operation and sustained speed remain separate requirements.

## Actual exact-boundary observation

The first root-owned native run is preserved as failed under `profiles/p2-ac-live-owned-tail-native-root-first`. Aggregate result SHA256 is `7a3087d5088d8ca6f0b1343bd4913a1f78444efc845542df5334beec7f6c3963`; the `owned-tail-0/result.json` SHA256 is `6d9c693be70eb74a6a8ca2da0e07ced087ed7993d749e9f5a0007dea5dbe3d41`. Its exact rejection was: “Exact boundary completed every owned frame; this run did not exercise owned-tail carry.” No second repetition ran and this gate remains failed.

At 25,001,600,000 ns the actual counters were accepted 16, started 16 and completed 16, with no active frame or unstarted frame. Its actual ACK flags were 19. Native stderr recorded the clock's due trace, then both ordinal-16 RX completions at that same exact virtual time, then the physical stopped boundary. The native timer work completed the whole transfer before the stopped completion callback. This is useful actual behavior; it supplies no partial-transfer carry evidence.

The subsequent 48-frame COMMIT retained started/completed counters at 16 and completed the final 64-frame source at exactly 25,006,450,000 ns. Both boundary observations had zero source error or late START, and min/max START intervals were exactly 100,000 ns. Independent read-only comparison of all 128 retained RX records, complete initial/final private NAND and complete panel bytes matched the actual single-window baseline. Final NAND remained 5,100,220 bytes, 2,410 pages, SHA256 `298df0b5476d6c61866f4d64c69c45932ccaaa8e81a8dfec5d3edd2b3afa4147`.

The owned guest acknowledged QMP quit and exited unforced with code zero. QMP, stderr, panel, clock and input all reached literal EOF and joined without errors, forced closes, partial bytes or unconsumed records. Observed terminal, owned cleanup and joined storage checks passed independently. The harness exited with code one because the required tail was absent. These clean independent paths do not relabel the tail gate. Carry remains source-only until a legitimate partial-transfer condition exists; no DMA or timer state is forced to manufacture one.
