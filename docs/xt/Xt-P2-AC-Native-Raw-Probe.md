# P2 original AC execution and finite raw source diagnostic

This private diagnostic is prepared separately from the NAND-safe source. It follows raw samples through original consumer, filter, RMS, gather, generated-task and native Servlink code. It does not replace those functions, change settings, force measurement globals or supply a site voltage/current conversion. Native qualification remains pending.

The implementation follows the reviewed [probe plan](Xt-P2-AC-Native-Raw-Probe-Plan.md). Its source evidence is the [raw path](Xt-P2-AC-Raw-Path.md), [producer-edge proof](Xt-P2-AC-Producer-Edge.md), [reported measurement bindings](Xt-P2-AC-Reported-Measurements.md) and [compiled transport fixture](Xt-P2-AC-Raw-Transport-Fixture.md). The physical converter, engineering counts, terminal phase/polarity and GPT5-to-GPIO29 board route remain unresolved.

## Original identity and prepared footprint

| Source | SHA256 |
| --- | --- |
| Captured `EG3500XTP2.out` | `baff2fe04b8cf173ea73259c9486389ad08e5d5e05ef3d15af87f25bf4994f13` |
| Captured `OS/System/vxWorks` | `2770fbc023cfc6e6e233a084a0474f2dc06a885362980b300cc5239ceb126f3d` |
| Prior independently anchored `p2-profile-nand-execution-repeat-save/execution.ram` | `75ebac9d0acd659a9669ceee2c727447b8b74582b0276ae7902003d2ba7d56d0` |
| Original SID `EG3500XTP2 2.15-0_53419.sid` | `d03c7da9bf41e194d067cc69466a12b3e44e29bf224ccc9fdc6d7f3331f761dc` |
| Frozen checkpoint/schema specification | `e370ace4716b723de0abbb6e1ef2f7b91ac43ae290e2719e647666c85370a9d7` |

Application section11 is anchored at `0x0346d020`, section20 at `0x0371c00c`. The specification retains 21 original/runtime sixteen-byte checkpoints, 309 exact code/load/call anchors, 36 named object extents, three twelve-byte Global objects and 18 selected original SID/database scalars. Preparation read only 2,428 justified bytes from the prior RAM context. It did not scan or alter that RAM. An unsupported relocation, altered opcode, named-object load or installed native callback causes a failure.

The V1 tree is `artifacts/xt-research/qemu/qemu-11.1.1-p2-ac-raw-probe`; its provenance SHA is `d51714fe573f26ad1661df01d1e181b9923b225523e742c7e429dc7d0d9ad396`. The separate V2 ns tree is `qemu-11.1.1-p2-ac-raw-probe-ns`; provenance SHA is `f0f3f22a6d6b2aee8a44b11e284afb44b138b82ce76f9f2273fa4e1e3d7945f0`. These initial trees contain four changed source files, their specification and provenance. A complete source copy/build is a separate root-owned operation.

The generators prove that reversing every recorded edit restores all original bytes of `helper_regs.c`, `helper.h`, `translate.c` and `xt-machine.c`. Original PSC source/header bodies remain unchanged: SHA `c069ff31d8f8dea95194662c0996e96dd48f5e1946cc2af7099e039666fa9f31` and `f7f8d088baa9c7fd17a7103db7d3aa85f68526562e586bb991989708172e3bf0`.

## Original execution observer

`XT_P2_AC_TRACE=1` enables observation. `XT_P2_AC_TRACE_START_MS` sets the bounded observation window; it changes no clock. With the flag absent, custom hooks are disabled. Default helper flags synchronize CPU state; translation marks a legal I/O boundary before the virtual-clock read. Hooks are excluded from original `CF_MEMI_ONLY` retry translation. These choices still require complete native state equivalence gates.

| Original stage | Section11 offsets | Actual read-only observations |
| --- | --- | --- |
| Cursor | `219d58`, return `219df8` | Shared ten-byte cursor, actual arguments and original raw return |
| Raw correction/filter | `21940c`, return `219584` | Exact nine named callers, consumed raw words, current gain/flag/FPR bits and complete selected filter records |
| RMS | `21ab44`, return `21ad64`, result after store `21aef4` | Actual count, filter/state/Global objects, raw FPRs and original result fields |
| Gather | `56194`, `560b8`, `56048` | Original stored generator voltage/current and mains voltage RMS words |
| Generated tasks | Task6 `786ac/78eb4`, task11 `767e4/76888`, task15 `72b94`, task17 `21248/215b0` | Actual native selected output words, current gain words and intermediate generated state |
| Native Servlink | `27a8b4`, returns `27a944/27aa3c/27ac5c` | Selected actual handle/owner, eight raw returned bytes and uninterpreted native r3 status |

The filter entry checkpoint is entry+8: the original function has a leading `lis` before `stwu`. The cursor, RMS and native read checkpoints also observe completed stack prologues. Every paired record retains actual checkpoint PC/SP and mathematically derived entry SP, exact original frame size and entry LR. A 32-slot pool rejects ambiguous or duplicate pending entries, unmatched selected returns and incomplete endings. No terminal PC or call-chain normalization occurs.

All target calls after the requested start have complete bounded captures, independently counted by stage, with a 2,048-byte read limit and sample cap149. At most128 examples are printed; aggregate counts explicitly report examples not emitted. The limit cannot hide omitted target reads or pending calls. Original native read statuses are counted without relabeling them as success. Every selected scalar retains its original data pointer, native read count and terminal/raw packet words.

## Explicit finite raw peripheral source

The independent `XT_P2_AC_RAW_FILE` flag accepts an absolute finite input file. Source-only mode validates the same original anchors/checkpoints before the first START. It requires the existing SPI/input/linked-DMA diagnostic opt-ins and actual descriptor/port/FIFO readiness. The source supplies only explicit sixteen-bit responses through `XtExchange` and issues the existing native software START34 action. It writes no guest buffer, setting, calibration, range, code or measurement global directly.

Each frame declares nine response words for PSC2 and nine for PSC3. The native TX command sequence must be exactly `ADC4 ABC4 A9C4 A7C4 A5C4 A3C4 A1C4 0000 AFC4`. Descriptor checks retain two-byte width/stride, eighteen-byte minor transfer, exact TX command buffers, channel34's existing link to15, RX2/3 CITER/BITER10000 and 180,000-byte reload. Every completed native RX frame is read back and compared byte-for-byte with all nine explicit words. Incomplete/unavailable/unready input or exhaustion is explicit; there is no last-word repetition or invented idle level.

V1 uses strictly increasing integer millisecond deadlines (`XT_P2_RAW16_START34_V1`). It can declare at most1,000 frames/s and is transport-only. V2 uses `XT_P2_RAW16_START34_NS_V2` with absolute integer virtual-nanosecond deadlines. It preserves original guest time, millisecond communication timestamps and the existing100,000ns SPI burst scheduling. It records actual start lateness, min/max actual intervals and the actual finite END time. Native QEMU ordering at equal deadlines and readiness at100us are not established by preparation.

The finite V2 vector `profiles/ac-probe-y3j_ebv0/synthetic-raw16-2048-ns.txt` has SHA `d39e82acaf4bf5db1eace009d08fa6aa9ed59185f3c3b105404fbc3e28a57a32`. It declares2,048 frames starting at25,000,000,000ns in100,000ns steps, then END at26,000,000,000ns. Its explicit triangle-shaped raw integer words are arbitrary synthetic stimulus. They establish no engineering amplitude, physical phase mapping or accepted native frequency/RMS result. Original consumer margin20, cap149, settings and validity branches remain active.

## Fixture and validation record

`test-xt-p2-ac-raw-probe.py` and its separate ns wrapper are emit-only. They extract actual prepared observer, raw-source, native PSC/DMA and original TCG retry functions; controlled CPU/RAM/timer/bus APIs do not execute original PPC firmware. Fixture coverage includes raw boundary words, complete frame transfer, exact descriptor packing, selected object/return arms, stack pairing, native raw status retention, memory-only retry filtering, unavailable/incomplete input, pending endings and identity/bounds guards. Manual timer ordering is a fixture assumption. Root's separate runner replaces the named checksum stand-in with original bundled GLib SHA256 and binds actual input/source hashes.

| Preserved attempt | Outcome |
| --- | --- |
| `ac-probe-5l29c15e` | Stopped before compilation: Windows newline translation made fixture/vector bytes differ from manifest hashes. Emitter now writes UTF-8 bytes and hashes the written bytes. |
| `p2-ac-raw-probe-controlled-native-second` | Strict compilation failed on controlled harness DMA forward/local types and exchange callback type. Emitter-only declarations were corrected; candidate source was unchanged. |
| `p2-ac-raw-probe-controlled-native-third` | Strict compilation passed; off/retry/good cases passed. Source case failed readiness before first START. See the actual-state command issue below. |
| Fresh V1 `ac-probe-0zb5il4k` | Byte-exact emitted fixture SHA `e27a1b44e15d9161c833a5a93bbc97dd556699281167a690a1cf33387faf53a5`; third-attempt inputs. |
| Fresh V2 `ac-probe-y3j_ebv0` | Byte-exact emitted fixture SHA `7e196beb403d090035a66f31dfd844c39fd163188b4a58fd87afed089dcd2a67`; native fixture pending. |
| Pure host validator | Eight checks passed in `tests/test_xt_p2_ac_raw_probe_validation.py`, including missing timing-field rejection and separation of finite transport, declared cadence, actual cadence and exact deadlines. |

The initial readiness predicate incorrectly requires stored PSC FIFO command values `0x81/0x85`. The original configuration proof `profiles/p2-ac-word-path-static-agent-first/result.json` SHA `bd142fb47dd761658dbd5aa23b8a9fb07762658d47315f23985731e1e25e7779` derives writes `0x81/0x85` from `PSC_Open_NoFifoSizeAddr` and the captured configuration. In the exact native `xt-psc.c` body, write bit`0x80` clears FIFO head/count and is not stored. Its command assignment retains bit masks1/4/0x100; therefore those writes produce actual stored commands1/5. This is a candidate observer/source readiness bug. The failed candidate is preserved; corrected variants use those exact modeled stored values without loosening descriptor, port or FIFO checks.

## Separate readiness-corrected variants

`prepare-xt-p2-ac-raw-ready-probe-source.py` and its separate ns wrapper preserve the initial source/template/provenance. They also correct the generated forward declaration of native `xt_dma_write` from `uint64_t` to its exact existing `uint32_t` value argument. The original native function body is unchanged. Each new lineage record binds the frozen failed parent and complete original configuration/native command handler, and proves that undoing these two changes restores the failed parent byte-for-byte. The original NAND-safe restoration proof remains exact.

| Corrected variant | Provenance SHA256 | Lineage SHA256 |
| --- | --- | --- |
| `qemu-11.1.1-p2-ac-raw-ready-probe` | `b3fa9048e422e9f562260d32a085c970a2e6d8a50ec39c93d7f4000a7fa880da` | `591d1bd66655514c95d74983817662267267217c171e363a7745c559a4551b3a` |
| `qemu-11.1.1-p2-ac-raw-ready-probe-ns` | `ed42f69edd3e0ef9ba5a421316b97016c2dcd1838dae9b0cdfe4f037df197a9e` | `e63bee3cd43d64c0530fca20bdaa5e6eca4b887f582e60b04e9d412fee907176` |

Corrected machine SHA values are `d0cac7c2f6632ef46b3df2b29792765624670b1414b12dff8e8a99fb73cfe191` and `59d36ba8f39bf4b2526fd9779660ec9503185cf12f16e45e045d673993c5d371`, respectively. The other three generated files, 21 checkpoints, 309 anchors and original schemas are identical to their respective parents.

The corrected emit-only V1 fixture is `profiles/ac-probe-m04vodac`, fixture SHA `d75caa8745e15c301d4befc53373655016dcd19b0da3401571c33d7cfdcbd312`, manifest SHA `8cec24849813289c9980a56e85e0bef95701fbb785464fba046e6168c0118bbe`. The V2 fixture is `profiles/ac-probe-dcve1evx`, fixture SHA `0a1ac25f4d3119312c37cee5144ca0f32a45be0864ce519dafbe3284fbfd81ad`, manifest SHA `7cb9cd0dd4ef436e562703147726ca2d6f7d97abf645fbd580126be17b8f551a`. Written fixture/vector bytes match both manifests. Both retain the same finite vector format and V2 2,048-frame vector SHA above.

Root compiled and executed both corrected controlled fixtures with original bundled GLib SHA256, strict compiler warnings and all11 cases. Complete/incomplete validation passed. Results are `profiles/p2-ac-raw-ready-probe-controlled-native-first/result.json` SHA `c49ada5747f309e1ba90f5ef197235d2133e078ca1ccfbece0174fbac7502224` and `profiles/p2-ac-raw-ready-ns-probe-controlled-native-first/result.json` SHA `f0f20236976974653de1e3732ad3d65223de4874dbc0824d6503cec0daacc0e1`. These are actual compiled C fixtures, with controlled CPU/RAM/timer APIs. Original PPC application execution and actual QEMU timer ordering are still untested by them.

## Preserved preparation failure and metadata guard

The first full ns preparation stopped before compilation. Its MSYS Python produced `/` separators in two `source_reports[].path` metadata fields, giving spec SHA `09a5dca1e9dc42f1335a59c9019319be9423a063bed524d51da69785a4c1e730`. Embedding that altered metadata hash changed observer/source code identities; the late lineage check rejected them. The inherited preparation had already copied/written the target. That full failed source tree is preserved as `qemu-11.1.1-p2-ac-raw-ready-probe-ns-failed-msys-first`; the root log is `profiles/p2-ac-raw-ready-ns-probe-build-first-20261002.log`.

The restored ns preview has the exact frozen spec, four source hashes, provenance and lineage above. Corrected preparation now derives and compares complete spec/code/provenance before source copy or candidate writes. Only explicit report/provenance path metadata fields may differ by slash direction; every non-path field, type, code byte, schema, PC and clock value must match. It uses original frozen spec bytes and deterministic original Windows provenance rendering, with declared aliases recorded separately in `p2-ac-raw-preparation-metadata.json`.

A first bounded MSYS metadata precheck rejected `PureWindowsPath` string rendering before any candidate writes. Literal frozen path-sibling rendering corrected that host-only construction. A bounded repeat under the build's exact MSYS `PATH=/ucrt64/bin:/usr/bin; python` invocation passed without full source copy or compilation. Its platform report identifies UCRT Python3.14.7, platform `win32`, class `WindowsPath`, observed repository path with `/` separators and11 explicit metadata aliases. Native source hashes, frozen spec/provenance/lineage are unchanged.

The bounded preservation/platform report is `profiles/p2-ac-raw-preparation-platform-agent-first/result.json`, SHA `3e51f23afe2790f4fab8e53ac5f5da00d81d2272a0c14c3de266991426e032df`. It retains the initial full preparation failure and bounded precheck error alongside the actual interpreter metadata and successful source-only repeat; no rejected checksum value was invented where it was not retained.

Fourteen pure host validation checks now pass, covering finite-source accounting, raw actual lateness, missing fields, pending/unready failure, source-specific terminal reason/count/time/exit, and rejection of PC/clock/opcode/type changes during metadata rendering. This is preparation/validation evidence, not a native state gate.

## Root-owned native gate plan

`verify-xt-p2-ac-raw-native.py` defaults to emit-only. The prepared ten-case plan is `profiles/p2-ac-raw-native-plan-agent-first/plan.json`; its copied finite vector retains SHA `d39e82acaf4bf5db1eace009d08fa6aa9ed59185f3c3b105404fbc3e28a57a32`. No controller was launched to prepare this record. Explicit `--run` is root-owned after full build review, with a known immutable private NAND seed/hash and matching native manifests.

The first six runs are reference/off/on, two repeats each, with source disabled and the original60,000ms diagnostic budget, unforced exit3 and all five complete raw terminal records. Parsed records, raw terminal bytes and immutable final NAND bytes must match exactly. No complete state field is normalized. The host wrapper retains complete original terminal lines, including LF/CRLF and an absent final newline; it strips line endings only from parsed JSON/boot payloads. A bounded pure test proves equal parsed LF/CRLF records retain different literal byte streams. The pre-fix wrapper and original plan hashes are preserved in `profiles/p2-ac-raw-native-terminal-bytes-agent-first`; the original plan bytes and all native sources are unchanged. Source-only execution requires a matching accepted disabled gate.

The next four runs are repeated source-off/source-on observation modes using the same enabled, finite2048-frame input. They end at the existing declared26s source exhaustion. That is a distinct exact reason/count2048 contract; it is never mislabeled as `diagnostic-time-budget/value60000`. All five record cardinalities, raw PC/callchain/boot/CAN data, joined exit3 and actual watchdog time remain required. Declared END and actual END are retained separately; only the explicitly planned fixed-grid0..1ns excess may qualify. Raw state and final NAND bytes must match among identically stimulated runs. A source-on run is not compared for equality with a no-source baseline.

The harness retains aggregate stage counts, explicit suppression counts, generic payload nonzero counts and source-proven RMS/gather/generated/native packet scalar words separately. Cursor, flags or gain bytes cannot establish a nonzero measurement. Native Servlink hooks are passive in this first gate: missing selected reads remain missing. A later bounded original network-read diagnostic is required if the native read stage is not exercised naturally.

The existing100us SPI placeholder can queue RX-DMA completion at the same deadline as the next raw START. Actual QEMU ordering may leave the preceding frame active. That remains a real failed guard to preserve; this candidate does not retime the source, advance the guest clock or relax readiness to force success. A later source-bound wire-timing correction needs its own native source/clock evidence and candidate.

No full private AC build, six-state default-off gate, same-stimulus observer-off/on gate or original native AC execution result is accepted by this record. Required next evidence is exact no-source terminal-state preservation, then complete native raw frame→cursor→filter→RMS→generated output→selected Servlink observation. Zero/unavailable results and absent stages remain visible. Site engineering conversion, autonomous physical acquisition and multi-device speed qualification remain separate work.
