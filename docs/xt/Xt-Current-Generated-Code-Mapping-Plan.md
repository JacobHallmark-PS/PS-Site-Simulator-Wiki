# Current generated-code mapping proposal

This is a source-only implementation recommendation, dated 4 October 2026. It does not change a QEMU source tree, a build selector, a guest instruction, or a performance result. It applies to the exact current two-way-cache parent below. The separate current IPIC guard build is outside this proposal.

The closed paced sampler had 1,230 addresses outside its current native/library attribution. Those addresses remain unknown. An address map produced by another executable, or by the older generation-only observer, cannot supply their guest PCs retrospectively.

## Bound current evidence

The selected parent is `artifacts/xt-research/qemu/qemu-11.1.1-two-way-jump-first`, packaged as `windows-two-way-jump-first-none`. Its executable SHA is `46e5dfe9d4a202543a450e2cace14c47e1ded2cc86a1dbd09dc182615ca40404`; its manifest SHA is `91680f1182502904e4725b487533b119ce3ff44955c5cb19baedaeb8edcf5062`.

The actual parent descriptor is `profiles/two-way-jump-actual-runtime-bindings-root-third/runtime-bindings.json`, SHA `9715ffb6fc2111dd1413b29425b9d9bdf857fe261fcd9c7d0b4e0a84f8442021`. The closed sampled result is `profiles/two-way-paced-hitch-host-sample-native-root-first/result.json`, SHA `f05b5308e16b57623fca2c77f1140e61a55b2fca1bc75a475a55cde55bd905ab`; the owned raw sampler is `cache-off-sampled-count1/unit-0/owned-paced-hitch-host-samples.json`, SHA `f589ab4cd01ad60117aaa797ff54db65bcfc159886d494c1dcbc45e3ecc14bb1`. These are historical evidence for choosing the observer, rather than acceptance of a future observer executable.

Selected parent source bytes were read and hashed directly:

| Parent-relative path | Bytes | SHA-256 |
| --- | ---: | --- |
| `accel/tcg/translate-all.c` | 21,783 | `79f04044305f362134d2bfeea0c0c10747b457480e149576dec8adc661a52b49` |
| `accel/tcg/tb-maint.c` | 35,260 | `b4b60bd2357c6213b5be6d864327174b5301360ae58380e6ae7fd650ea994d01` |
| `tcg/tcg.c` | 226,982 | `1dbcc86c7937f6b9251556cda93c53d112741d43da1e3c6f25ba8ba8f2540050` |
| `tcg/region.c` | 27,208 | `466f430bb52f1be9224d5339cc36ff6bae2769ca1f85e688ca2dfbacdf6cdc81` |
| `target/ppc/translate.c` | 209,645 | `ebabccfe1f90824927dda580a04983cb79b51452e9ae3959812ef046f16c3404` |
| `include/exec/translation-block.h` | 7,740 | `350d0314497e32a6d0ad1355751280522ee2aee91fb05cc3f8f17ee26e6e3765` |
| `hw/ppc/xt-machine.c` | 173,776 | `4eb9ba85518dcb85ee88855379e74d824d975b294332634828f7c69d2d0c5120` |
| `util/oslib-win32.c` | 21,062 | `9d6c4391188d3787fb71234bc23d4640145f214c20fd5f0147fe4e80689e51de` |

The older `scripts/emulator/xt/experiments/prepare-xt-profile-source.py` is 30,016 bytes, SHA `d82ec063009a704e802530e5ea070d7b6f25b0f607654285c5ad129187c6b14d`. It is provenance only. Its hook writes host start, guest start, QPC and size at `perf_report_code`, before the original duplicate outcome is known. Its file writes/flushes and other instrumentation are not proposed for transplantation.

## Actual source seams

`tb_gen_code` at `translate-all.c:263` completes instruction generation, search encoding and jump initialization before the region-tree insert at line 505. The temporary one-instruction return is at lines 519–521. The normal path calls `tb_link_page` at line 529. If another translation already supplied the TB, lines 533–540 rewind the code buffer, remove this region-tree entry and return the existing TB. The final return at line 541 is the accepted new TB.

Therefore a fresh observer must distinguish preparation, accepted normal publication, accepted temporary publication and discard. A record emitted at the earlier `perf_report_code` call alone does not establish any live TB. A prepared generation must never become attributable merely because a later outcome record exists if an intervening invalidation already closed it.

`do_tb_phys_invalidate` at `tb-maint.c:925` acquires the TB jump lock and sets `CF_INVALID` at line 936, then removes hash/cache/page/jump-list references. The observer must bracket that existing operation, beginning before the original invalid flag write and ending after the original body. It must not insert a blocking lock, allocation, file write or callback into those protected paths.

`tb_flush__exclusive_or_serial` at `tb-maint.c:771` requires a serial/exclusive context. It clears CPU jump caches, resets the QHT, removes all TB/page references at line 786 and resets the TCG regions at line 788. A flush interval closes every generation from the previous observer epoch before those original destructive operations. The new epoch can begin only after the original reset completes. `tcg_region_reset_all` also resets the region trees; reusing a host address does not preserve its old mapping.

These are observation seams. The original calls, locks, ordering, generated code, TB boundaries, I/O boundaries, jump chaining, guest TLBs and clock/interrupt behavior remain unchanged.

## Proposed recording contract

Implement the observer as a separately built default-off option. Only the original XT machine startup may enable it, with one immutable exact selector decision before guest execution. Absent, zero and other text stay disabled. Disabled startup allocates no recording arrays, opens no output file and calls no QPC routine. A finite configured event/row capacity is a recording limit, rather than a guest capacity or a calibration value.

The smallest selected existing leaves are `accel/tcg/translate-all.c`, `accel/tcg/tb-maint.c` and the startup seam in `hw/ppc/xt-machine.c`, with a new narrow declaration/helper include. Do not alter the current IPIC source proposal, its copied tree, its selector, the cache leaves, or `tcg/tcg.c` merely to get instruction callbacks. The generation helper can read the already-populated original TCG arrays.

Use these records:

1. **Prepared generation:** reserve a unique generation ID immediately before the original `tcg_tb_insert`. Capture the TB pointer, RX code start/size, executable-code extent, original guest entry PC, `cs_base`, flags, atomic cflags, icount, observer epoch, native PID/TID and native QPC entry/commit times. Copy the existing instruction-start words and end offsets once for this generated TB. This record is pending and is not an attribution interval.
2. **Accepted/discarded outcome:** carry that local generation ID to the original normal, temporary and duplicate return seams. Record the actual outcome and current cflags. The discard observation precedes the original code-buffer rewind. A normal or temporary mapping can open only after its accepted outcome is committed. A generation already invalidated, with invalid cflags, with ambiguous ordering, or without a complete outcome stays unknown.
3. **Invalidation interval:** capture the actual TB pointer, RX extent, original/current cflags, epoch, PID/TID and native QPC entry/exit around the existing invalidation. Conservatively close the corresponding generation at interval entry. Do not reopen it at invalidation exit or at a delayed accepted outcome.
4. **Global flush interval:** record old/new epoch and native QPC entry/exit around the existing serial/exclusive flush. Conservatively close all prior generations at interval entry. Reuse in the new epoch requires a new fully prepared and accepted generation.

No record stores a guessed current guest PC. No per-instruction runtime helper or per-TB execution callback is required. The observer never calls the guest virtual clock, forces guest work, writes guest memory/registers, changes opcodes, skips work or changes the pacer.

Preparation must precede publication: another thread can invalidate a TB after its QHT publication but before the generating thread returns. Recording only at the final accepted return would otherwise permit a late publication record to resurrect a mapping that an earlier invalidation closed. The pending generation ID and conservative interval model avoid that error. Original single-XT-vCPU scope still requires this complete lifetime model rather than assuming every foreign callback is absent.

Use bounded preallocated storage with atomic reservation and release/acquire commit markers. One admission gate must atomically distinguish closing from admitted in-flight writers. Records are immutable after their final commit. Hot paths do no file I/O, allocations or waiting. Native QPC frequency, API identities, PID/TID, ordering and cap/incomplete metadata belong to the dump. The native QPC API is a host timestamp, not physical controller calibration.

At an original orderly exit seam, close admission before taking a snapshot. Do not read uncommitted payloads. If a writer is still admitted, a generation/outcome is missing, ordering is inconsistent, an epoch/sequence exhausts, a capacity overflows or output is incomplete, preserve that fact and refuse map acceptance. An incomplete observer file cannot be treated as a complete prefix with silently valid later addresses. The source proposal must explicitly bind the actual exit/paused-vCPU context or conservatively reject an in-flight dump. It must never block a TB invalidator waiting for a dump.

## Instruction attribution scope

`tcg_gen_code` at `tcg/tcg.c:6562` already records each `INDEX_op_insn_start` operand and the previous instruction's host end offset at lines 6687–6699. It records the last instruction end before slow-path/literal finalization at line 6750. `encode_search` at `translate-all.c:102` consumes those same arrays. No new instruction observer is needed.

For a sampled **current RIP**, use the raw address from the actual owned host sampler. Do not subtract `GETPC_ADJ`: `cpu_unwind_data_from_tb` uses that adjustment for a helper's return address, which has a different contract. The original offset rows define half-open host intervals ending at `gen_insn_end_off[i]`; repeated offsets have empty ranges. Validate nondecreasing offsets and exact bounds before accepting any interval.

The first row includes the TB prologue. Without a separately proven original prologue boundary, it can be labeled only as generated for the captured TB entry; it cannot be called an exact executing guest instruction. Subsequent nonempty rows can be labeled with their exact captured instruction-start operand and original target unwind context. That still is generated-code attribution rather than a read of the architectural current NIP. Addresses after the last instruction end, in slow paths, alignment, literal data, a runtime transition or the observer itself retain their original host/unknown scope.

The current PPC translator emits absolute instruction PCs at `target/ppc/translate.c:6617`. A bounded search of this target's selected source found no `CF_PCREL` emission. Nevertheless the generic flag exists. Any actual `CF_PCREL` generation must remain guest-PC unknown unless a future observer binds its actual executing mapping/current PC. Its first translation address is insufficient. Do not infer another current guest PC from an older APP load base, a host nearest COFF label, an instruction count or a latency fit.

Attribution requires an actual sample interval bounded by the sampler's context acquisition, a uniquely accepted generation covering the RX address throughout that interval, and no overlapping prepare/publish/invalidate/flush/reuse ambiguity. Use PID/TID and QPC domain equality. Matching only the observed RIP to a sorted range is insufficient. Multiple eligible generations, reordered concurrent records and address reuse without a complete closing/opening pair remain unknown. Foreign-thread records are retained rather than presumed to have the sampled vCPU's TID.

## Admission and pending validation

Before compilation, retain full whole-file inverses for every changed existing leaf, plus exact extents/inverses of `tb_gen_code`, `do_tb_phys_invalidate` and `tb_flush__exclusive_or_serial`. The new helper must have explicit default-off, atomic-close, pending-generation, invalidation-before-publish, duplicate discard, temporary TB, flush/reuse, overflow, partial/uncommitted, ordering and `CF_PCREL` controls. Do not hide failures by relaxing map parsing.

Root must build and bind a fresh actual source/build/compiler/log/package/executable descriptor; the existing 46e5 descriptor proves only this proposal's parent. Native tests must exercise actual duplicate/discard where observable, actual PPC ROM remap/self-modification/page invalidation and region flush/reuse, plus original state/full-five/private NAND/EOF. The same new executable off/on comparison must use unchanged startup/settings and paced workloads. Fresh active metadata must prove that the observer actually ran. The current IPIC guard's native admission remains independent and must not be borrowed by this observer.

Only fresh maps from that admitted executable may be paired with fresh owned sampler records. Keep raw records, all unmatched addresses and observation overhead. Compare on/off overhead separately; suspend/resume sampling and generation-time copying can perturb the workload. A successful mapping diagnostic does not accept throughput, sustained 100% speed, twelve-device capacity, site physics or physical calibration.
