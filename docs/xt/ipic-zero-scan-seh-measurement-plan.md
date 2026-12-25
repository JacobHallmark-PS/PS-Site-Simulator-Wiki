# IPIC zero-scan and Win64 close: separate use-build measurements

These entries require the actual IPIC/Win64 PGO-use executable `52f32413cdeb6a44d34a159ac3fc0bc565dded9024b507352be2fa0067234ca0`. The earlier SINGLE results do not accept this executable.

`verify-xt-ipic-zero-scan-seh-use-rom.py` binds the complete second state entry, explicit actual runtime descriptor, fresh source-specific training/seal/profiles, actual compiler/use log, full runtime and original source. The ROM, operand corpus and native QTest/stdio/RAM/register comparison functions are imported unchanged. The three controls are reference, candidate off and candidate on. The only experimental environment selection is `XT_IPIC_ZERO_SCAN`.

Each native control must retain all 700,416 operand records of 64 bytes, the complete 416-byte register snapshot, full input before and after execution, stopped completion marker, original reset PC, QTest client close before execution, unforced exit 0, actual owned QMP EOF and reader/writer joins. No clock or PC normalization is permitted. The matching original-firmware state gate remains a separate requirement: ten cases, all five parsed and literal terminal groups, complete private NAND equality, actual unforced owned exit 3.

`review-xt-ipic-zero-scan-seh-use-jit.py` requires the new actual native ROM report and SHA plus the exact second runtime descriptor. It replays every original arithmetic record and uses the frozen contiguous host-byte decoder. All three controls must retain four original `tosingle` helper calls. Decoding is read-only with respect to native captures; output goes to a separate fresh directory. Complete helper/store/MMU path, spill and code-size review still requires these actual captures. The source-only controls do not establish a native result or speed gain.

`evaluate-xt-ipic-zero-scan-seh-capacity.py` uses the unchanged original Unit, wire replay, measurement, CPU counters, affinity and core-selection bodies. Only the source-specific proof bindings, experiment variable, candidate package and metadata labels differ. It requires the new descriptor and exact state, ROM and JIT report/SHA pairs. Its two orders are reference/off/on and on/off/reference. Measurements retain raw progress, lag, CPU, contact, panel and Toolkit bytes, private NAND, original pacing and owned cleanup. Available physical cores and efficiency classes come from the Windows CPU-set API. Homogeneous hosts are not relabelled as Intel P or E cores. The original 30–300 second duration, explicit count/reserve limits and no-capacity-acceptance verdict remain.

The source-only controls passed 23 positive checks and rejected 16 mutations. Both JIT and capacity adapters have complete predecessor source inverses. The arithmetic validator is byte-identical to the preceding full-ROM adapter, and its native protocol/comparison functions are imported without overrides. Mock validator checks are labelled as mocks and are not native evidence.

The retained use compiler diagnostic about an eight-byte store in a four-byte destination remains unresolved. The inherited translator source is `1382eb40bd10d34cfbd7678fe6684f744ee673bd0c211cc869fbd7c6170f17dd`. The PPC caller owns a `uint32_t` and passes `sizeof(val)`, four bytes. The first/second-page split only reduces the remaining length, so the generic eight-byte switch arm is unreachable from that source path. The controls bind all 194 actual unchanged aligned ROM instruction words and model all 4,096 four-byte page offsets; `target/ppc/cpu-param.h` declares `TARGET_PAGE_BITS 12` for the 32-bit target. These source checks and the planned native ROM fetches do not prove absence of every compiled memory defect. No diagnostic suppression or source change was made.

The frozen entry hashes are:

| Entry | SHA-256 |
| --- | --- |
| Second state | `58693a7fd5051b65af152da7b92759713def8cd5b9673689293cff130627472f` |
| ROM | `724fe6f577ca16a16b6748eb1c3bc629a36d2ac8dd2aec153137a4996d55ddbf` |
| JIT | `a7c9f8eacd1371c498e17ca52d34d6ad2cca4e966dfbe0f88d7ce32e08723a72` |
| Capacity | `774a428c07405f1a28ee384554c18f19a5646ce017e87fb8e2e60b41c0a7442e` |
| Source controls | `6e9d4992bf925962eb0474b49327e91673d7b1ccfff5c354705db00ad640ced1` |

The source-control report is `artifacts/xt-research/qemu/profiles/ipic-zero-scan-seh-measurement-source-controls-agent-first/result.json`, SHA `3156713a33076c95f4e635684ffdf65a6d3184545b4923ee92c5582807216c17`. Actual native arithmetic, JIT, interrupt-handler execution, site sensing/control ownership, physical parity, sustained speed and fleet capacity remain unaccepted by this source-only work.
