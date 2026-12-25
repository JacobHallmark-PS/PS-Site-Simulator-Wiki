# Proposed P2 native raw AC probe

This is a review plan. No candidate source, native build or guest run is authorized by this record. The implementation would use a separate, default-off diagnostic tree and leave original code, settings, calibration, internal ranges and measurement globals untouched.

The [producer-edge proof](Xt-P2-AC-Producer-Edge.md), [raw path](Xt-P2-AC-Raw-Path.md), [compiled transport fixture](Xt-P2-AC-Raw-Transport-Fixture.md) and [native measurement bindings](Xt-P2-AC-Reported-Measurements.md) supply the source identities and prior bounded runtime anchors. They support transport and observation. They do not establish a converter component, engineering-unit ADC model or GPT5-to-GPIO29 board route.

## Controlled source

The first source should return explicit, finite sixteen-bit response words through the existing `XtExchange` callback supplied to `xt_psc_transfer(XtPsc *, XtExchange, void *)`. It should verify the selected PSC's actual sixteen-bit format, captured nine-word command sequence, FIFO configuration and descriptor fields before accepting a frame. Each source row should carry a port, nine raw words and an explicit synthetic stimulus time/ordinal. The complete input file and its hash become part of the preserved run. No input field represents utility voltage, generator voltage, current, phase angle or a physical converter frequency.

The tested native software START register at DMA byte offset `0x1e` can explicitly start channel34 and reach its existing major link to channel15. This is the smallest source-proven complete-chain stimulus. A proposed diagnostic would issue that existing peripheral action at an explicitly declared synthetic event. Its event label must say software START34; it must not say GPIO29 edge or board timer output. It would retain the native width, stride, endian conversion, FIFO alarm, ERQ and error checks. The source must not write DMA destination buffers or guest variables directly.

The exchange callback and START behavior are existing implementations extracted by the passing source-derived fixture: `native/qemu/xt-psc.h` SHA `f7f8d088baa9c7fd17a7103db7d3aa85f68526562e586bb991989708172e3bf0`, `xt-psc.c` SHA `c069ff31d8f8dea95194662c0996e96dd48f5e1946cc2af7099e039666fa9f31`, NAND-safe `xt-machine.c` SHA `eb4944792e6daff4a242a33b6f2df0adb83308d30bc79f7ead0738b9d82d427a`. The candidate must identify the actual selected base source and prove its extracted implementations match those tested bodies before reusing that fixture evidence.

Source exhaustion means unavailable input: no repeated last word, automatic neutral waveform or invented idle level. An incomplete frame must retain native unavailable/incomplete behavior. A source event must fail explicitly if initialization, FIFO space, descriptor identity or port state is unready. The current GPIO29 ERQ guard remains a separate condition; any diagnostic availability opt-in must be explicit in the run metadata and does not establish wiring. Runtime addresses come from actual programmed descriptors and validated named object loads.

A first finite transport case can supply distinct boundary/raw lane words and enough complete frames to exercise the original twenty-frame margin. A second finite vector can contain sign crossings. Its frame times and words remain synthetic. Native frequency, validity and RMS results are observations, including unavailable/zero outcomes; the vector must not be adjusted by writing controller state to force acceptance. The vector count and schedule must be bounded independently of guest execution.

## Original execution observer

Prepare exact original/runtime sixteen-byte contexts for each proposed point, using the three already proven application anchors. Reject an unsupported relocation context or opcode mismatch. Retain raw PC, SP, LR, relevant integer registers and raw FPR bits. Pointer/schema validation must use declared original extents and actual arguments. No guest writes, NIP changes or return-value substitution are permitted.

| Stage | Proposed original section11 points | Read-only evidence |
| --- | --- | --- |
| Producer and DMA | Existing PSC exchange and native channel2/3 minor-loop completion | Command/response words, RX count/alarm, actual descriptor source/destination/width/stride, CITER before/after, completed eighteen-byte destination frame |
| Shared consumer cursor | `Get_GolbalInformation_for_Filtering+4` at `0x219d58`, then its actual return at `0x219df8` | Raw channel argument, actual descriptor CITER/BITER and original cursor's start/count/raw/end before/after; twenty-frame margin and 149 cap |
| Raw correction/filter | After its actual `stwu`, at `0x21940c`; return `0x219584` | Actual r3 buffer, r4 lane, r5 buffer-byte extent, r6 stride, r7 filter object and raw f1 bits; bounded consumed words and filter state/output before/after |
| Integration/RMS | `AC_Integration_one_input+4` at `0x21ab44`, actual return `0x21ad64`, plus scale/result point `0x21aee8` | Actual r4 filtered input, r5 measurement state, r6 count, r7 Global record; source records, period/validity fields, actual scale bits and resulting state `+0x38` |
| Gather and generated values | Exact already recorded gather stores and selected generated task store points | Original validity decision, gather RMS bytes, actual PT/CT gain bits, smoothing state and final native database output bytes |
| Native communication read | `ReadValForHandle+4` at `0x27a8b4`, all three actual returns `0x27a944/0x27aa3c/0x27ac5c` | Selected actual SID handle, bounded output buffer, raw native status and returned scalar bits; no surrogate service reads |

The raw-filter prologue has a leading `lis` before its `stwu`; `entry+4` would observe the stack store itself. Its proposed point is therefore `entry+8`. The original function also has no proven scalar status contract; its raw r3 at return must not be labeled success/failure. Integration has its own original validity fields. Raw return registers must retain their actual values and meanings.

For every paired function, use exact original frame sizes and a bounded attempt pool keyed by actual task/frame identity. Record the post-prologue checkpoint SP separately from the mathematically derived entry SP. Match every actual original return arm. Fail on ambiguous matching, duplicate pending entry, unmatched selected return or pool overflow. Check the original TCG `CF_MEMI_ONLY` retry path, and avoid emitting custom pre-instruction hooks in its memory-only retry translation; no repeated-event collapsing is allowed.

Each stage needs complete aggregate counts after the explicit source start, independent counters for skipped/pre-start/unselected calls, bounded positive examples and terminal pending/omitted accounting. A maximum of 128 examples is a diagnostic policy, not a reason to hide an incomplete trace. Useful examples include one unchanged boundary frame, one selected consumed frame, one nonzero filtered record, one original RMS update and one actual selected native read. Absence at a stage remains a reported failure or unresolved observation.

A function hook must not call the virtual clock outside a legal I/O boundary. Any `translator_io_start` annotation is an execution-boundary change and needs the complete native state gates below. Record actual terminal native state independently of the host's last panel/heartbeat sample.

## Acceptance order

1. Review and freeze the original checkpoint/schema specification and controlled-source format. Prepare a separate source-derived observer fixture covering actual post-prologue frames, all returns, retry flags, signed/raw word boundaries, pointer extents, pending/omitted failures and source exhaustion. Root owns compilation and native execution.
2. Run reference/off/on full native state gates with the source disabled. All five complete terminal records must remain exact across the six runs. Preserve every first failure and its cause assessment; no terminal-PC/call-chain normalization is allowed.
3. Run the same finite raw source with the observer disabled and enabled. Compare identical stimulus plans, native terminal states, transport counts and errors. Original settings/NAND inputs remain private immutable copies. A change caused by the raw input is not compared against a no-input run as if the input were absent.
4. Require complete native descriptor/frame/cursor/filter/RMS/generated-output evidence. Read the selected original SID measurements over native Servlink, retaining status and scalar bits. Use the original declared settings/gains and record unavailable branches.
5. Only after those observations explain the complete path, design the site engineering-unit converter layer from physical converter/channel and CD/setting evidence. Performance and multi-device capacity qualification remain separate native work after correctness.

Unknown board routing, converter pipeline, command timing, physical lane-to-terminal phase/polarity and engineering counts must stay unresolved. A successful controlled raw probe establishes execution through original software and peripherals; it does not certify site voltage/current realism or autonomous physical acquisition.
