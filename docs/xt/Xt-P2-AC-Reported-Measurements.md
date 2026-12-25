# P2 original AC software measurements

The original P2 application contains the raw-word conversion, calibration, RMS integration, transformer ratios, generated measurement filtering and native Servlink read path. The bounded proof records those original bytes and their prior runtime context. It executes no PPC function and supplies no waveform. Its zero measurement words do not validate nonzero measurements.

`scripts/emulator/xt/inspect-p2-ac-reported-measurements.py` produced `artifacts/xt-research/qemu/profiles/p2-ac-reported-path-proof-agent-second/result.json`, SHA-256 `d9b2fbb3c122b004dcbe9193f4ca0fce0f6cb18227767600b01fe73666395447`. It preserves twenty-four complete original functions, their runtime bytes, relocation records, sixteen exact checkpoint contexts, thirty actual SID/database bindings and the bounded lookup paths. It read 91,164 justified bytes from the earlier RAM file. All function bytes outside their explicitly recorded relocation instruction slots match the original. The three earlier application anchors and the original section20 AC configuration also match exactly. The first report, before adding the two upstream internal range words, remains at `p2-ac-reported-path-proof-agent-first/result.json`, SHA-256 `0c592cc744f01ca1fcd31d0e95a9c8ffd48222df003f60e0abf9408d699a5f30`.

| Source | SHA-256 |
| --- | --- |
| Original `EG3500XTP2.out` | `baff2fe04b8cf173ea73259c9486389ad08e5d5e05ef3d15af87f25bf4994f13` |
| Original matching `vxWorks` | `2770fbc023cfc6e6e233a084a0474f2dc06a885362980b300cc5239ceb126f3d` |
| Original P2 SID | `d03c7da9bf41e194d067cc69466a12b3e44e29bf224ccc9fdc6d7f3331f761dc` |
| Independently identified prior `execution.ram` | `75ebac9d0acd659a9669ceee2c727447b8b74582b0276ae7902003d2ba7d56d0` |
| Earlier raw AC proof | `bd142fb47dd761658dbd5aa23b8a9fb07762658d47315f23985731e1e25e7779` |

The RAM context is `profiles/p2-profile-nand-execution-repeat-save/execution.ram`. The helper inherits its previously established whole-file identity and rechecks only bounded original anchors and justified ranges. It performs no whole-RAM search or hash pass. Application section11 is at `0x0346d020`; section20 is at `0x0371c00c`. Addresses in this record belong to that particular capture.

## Conversion and RMS

The [raw AC path](Xt-P2-AC-Raw-Path.md) establishes full sixteen-bit words, the conditional `0x8000` transformation, signed extension and the original integer filter/gain arithmetic. In this capture, `Convert_AD_from_unsigned_to_signed` is zero. Calibration gain remains part of the original input filter; it is separate from the later RMS scale and PT/CT ratios.

`AC_Integration_one_input`, section11 `0x21ab40`, retains its original crossing, period, square accumulation and division paths. At `0x21aee8`, after the original square-root call and single-precision rounding, it loads the named Global record's first float, multiplies that float by the calculated RMS intermediate, and stores the result at measurement-state `+0x38`. Its complete function is preserved, so this evidence does not replace the original accumulation or timing by a simplified RMS expression.

The five independent named HA/LO pairs for each populated Global record agree on the following prior values:

| Original software record | Scale bits / value | Counter increment | Third word |
| --- | --- | --- | --- |
| Generator voltage | `39278075` / `0.0001597421505721286` | 1000 | 10 |
| Generator current | `362e4c8f` / `0.000002597258344394504` | 1000 | 15 |
| Mains voltage | `39278075` / `0.0001597421505721286` | 1000 | 40 |
| Optional mains current one-phase record | `00000000` / 0 | 0 | 0 |

These are original software coefficients. The optional one-phase record's zero state does not establish the source or availability of every reported mains-current measurement. No converter volts-per-count, physical channel assignment or board wiring follows from this table.

The internal selectors consumed by `AC_Filter_calc` are `up_i+0x560` for generator current, `+0x568` for generator voltage and `+0x574` for mains voltage. Each is 3 in this capture. They differ from the user measuring enum words, which the actual native database reads as zero. The original move function copies `mr_i+0xdd0/+0x3700/+0x4f6c` into those three selectors. The corresponding preparation functions select between `mr_i+0x4c` and `+0x50`, whose actual words are 3 and 2. The complete functions and copy instructions are preserved; the condition meanings remain unresolved. A user enum must not be assigned directly to an internal selector.

## Transformer ratios and calibration

The native database stores the original user PT/CT values in `mr_r`: generator PT secondary `+0x88` and primary `+0x90` are both 208; mains PT secondary `+0x98` and primary `+0xa0` are both 208; generator CT primary `+0xa8` is 2000 and mains CT primary `+0xac` is 3000. Original SID selectors 1830/1832 both read 1; their actual enumeration labels are `1A=0`, `5A=1`.

Original `_R160_TASK_2` copies the generator PT secondary into `mr_r+0x84`, divides primary by that nonzero secondary at `0x166808`, and stores the PT ratio at `+0x44`. It divides generator CT primary by the original derived secondary word at `+0x34`, storing `+0x38`. `_R160_TASK_3` similarly stores mains PT ratio at `+0x7c` and mains CT ratio at `+0x70`. The original exceptional denominator branches remain preserved.

| Prior field | Actual value | Original move into consumer |
| --- | --- | --- |
| Generator PT ratio `mr_r+0x44` | 1.0 | `up_r+0x54`, store section11 `0x196d8` |
| Mains PT ratio `mr_r+0x7c` | 1.0 | `up_r+0x8c`, store `0x19968` |
| Generator CT ratio `mr_r+0x38` | 400.0 | `up_r+0x9c`, store `0x19a98` |
| Mains CT ratio `mr_r+0x70` | 600.0 | `up_r+0xa4`, store `0x19b44` |

Both derived secondary current words are actually 5.0. The static proof does not yet trace every user-selector-to-derived-secondary branch. The observed ratios agree with those original numerator and denominator words.

The same original move function copies generator voltage calibration `mr_r+0x124/+0x128/+0x12c` into `up_r+0x30/+0x34/+0x38`. Their actual values are `1.0009759664535522`, `1.0012890100479126`, `1.0012400150299072`. Mains voltage calibration `+0x138/+0x13c/+0x140` copies into `up_r+0x60/+0x64/+0x68`, with actual values `1.0010789632797241`, `1.0013940334320068`, `1.0012919902801514`. These retain the original filter's sign handling described in the raw-path record.

Original voltage tasks multiply their selected inputs by `up_r+0x54` or `+0x8c`. Original current tasks multiply by `up_r+0x9c` or `+0xa4`. Their subsequent smoothing, finite checks, availability, topology, alternate-source and intertask copy branches remain original. This record does not collapse those tasks into a single multiplier or infer which branch executes for a future waveform.

## Native reported values

The actual original `ServlinkClassicDescriptor` points at `ReadValForHandle` in its `+60` callback slot. Its original relocation and actual pointer both identify section11 `0x27a8b0`. The selected original float handles use the database branch: low twenty bits supply the ID to `GetDatabaseEntryPosition`; `GetDatabaseElement_Data_fromPosition` follows the installed sixteen-byte entry, descriptor pointer and scalar pointer. The actual type-four jump-table entry reaches the original float arm at section11 `0x22d3f4`, which reads the scalar float through that pointer chain.

`TheDatabase` is named and independently bound at `0x038f1bc0`; its actual entry array has 7,225 entries. Bounded original binary lookup paths identify these selected measurement outputs:

| Original SID measurement | ID | Native `mr_r` output offset |
| --- | --- | --- |
| Generator L1-L2 voltage | 108 | `0x82e8` |
| Generator L1-N voltage | 114 | `0x843c` |
| Generator L1 current | 111 | `0xbf68` |
| Mains L1-L2 voltage | 118 | `0x9a24` |
| Mains L1-N voltage | 121 | `0x9abc` |
| Mains L1 current | 134 | `0x9868` |

The report retains all three software phase outputs for generator/mains voltage and current, original SID definitions and actual scalar bytes. Their generated task stores and earlier smoothing state are preserved. These names are original software measurement labels; they do not establish the physical converter lane-to-terminal mapping. Pointer binding proves the native communication path's storage identity; it does not claim that a particular live Servlink read or nonzero sample was executed in this inspection.

The justified next step is controlled raw-word transport through the existing [source-derived transport fixture](Xt-P2-AC-Raw-Transport-Fixture.md), followed by a native observation of the original consumer, RMS state and these exact reported outputs. The original producer edge and physical converter/channel identity must be resolved independently. Guest measurement globals, range selectors and calibration words must not be written to make that test appear complete.
