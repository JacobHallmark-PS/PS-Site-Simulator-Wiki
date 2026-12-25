# P2 AC raw RAM-read diagnostic correction

This is a separate, default-off source candidate. It corrects the diagnostic RAM-read interface after the full `p2-ac-raw-ready-ns-probe` build failed. It changes no original firmware, settings, calibration, engineering conversion, peripheral timing or physical board routing. Full QEMU compilation and original guest execution remain root-owned and pending.

## Preserved failure and actual API

`profiles/p2-ac-raw-ready-ns-probe-build-second-20261002.log` records joined build exit1 at `xt-machine.c:1145`: implicit declaration of `physical_memory_read`. The function exists at original `system/physmem.c:3478` and is declared by `include/system/physmem.h:50`. The machine did not include that declaration. The controlled fixture's private declaration masked this full-build failure. The failed source tree, log, provenance, templates and compiled fixture inputs remain unchanged.

The legacy function returns `void` and discards the underlying read status. The correction instead uses the original public API:

```c
MemTxResult address_space_read(const AddressSpace *as, hwaddr addr,
                              MemTxAttrs attrs, void *buf, hwaddr len);
```

Original `include/system/memory.h:2713` documents failed unassigned, rejected-device and IOMMU transactions. `include/exec/memattrs.h` defines `MemTxResult` as `uint32_t`; zero is success, and every nonzero result is failure. Device/decode/access error bits are1/2/4, with partial transactions combined by bitwise OR. Original `system/physmem.c` can change part of an output buffer before returning failure; that partial output must not be interpreted as successful evidence.

The existing machine already includes `hw/core/boards.h`, which includes `system/memory.h`, and `system/address-spaces.h` provides `address_space_memory`. Its original DMA read at line425 checks this same five-argument API against `MEMTX_OK` before consuming bytes.

| Original source | SHA256 |
| --- | --- |
| `include/system/memory.h` | `e18ae2d127d0e427de130a63f6437ed37b17d7d54c873c46007866064c958261` |
| `include/exec/memattrs.h` | `cf65c7334c8e9367e35ccac1a73bda5227d5aa58c1290689cc7b1f2d284fe1cf` |
| `system/physmem.c` | `3210a543353b435a146f7ae4a33608ea849aad038cd9e889ddb3a30c104c063f` |
| `hw/ppc/xt-machine.c` | `eb4944792e6daff4a242a33b6f2df0adb83308d30bc79f7ead0738b9d82d427a` |

All files are under `qemu-11.1.1-nand-safe`. A separate read-only audit independently confirmed these signatures, statuses and partial-output behavior.

## Exact separate source change

`prepare-xt-p2-ac-raw-memtx-ns-probe-source.py` prepares `qemu-11.1.1-p2-ac-raw-memtx-ns-probe`. It checks the failed parent's complete four source files, frozen specification, readiness lineage, API sources and preserved failure before copying or writing. The default writes only a four-file preview; explicit `--prepare-copy` is root-owned. Removing its five recorded substitutions restores the complete failed parent bytes exactly. The inherited preparation also reconstructs the original NAND-safe files exactly.

The substitutions add one bounded `xt_p2_raw_memory_read` function, route three existing raw captures through it, and prevent a second generic readiness failure after that helper has stopped the machine. Those captures are the18-byte TX command buffer, each existing runtime identity window, and each18-byte completed RX frame. Successful output is consumed in the same original order; transfer widths, endian decoding, descriptors, counters, deadlines and readiness conditions are unchanged.

The helper uses `address_space_read(&address_space_memory, address, MEMTXATTRS_UNSPECIFIED, out, count)`. It checks a nonnull output, positive count≤128 and the full interval within `[0,134217728)` before bus access. The original machine requires exactly128MiB RAM and mounts that RAM at physical0. Existing TX/anchor checks remain active; the same helper additionally bounds RX readback. It rejects an already stopped machine and a stop that occurs during an otherwise successful read.

A nonzero result emits `XT_P2_AC_RAW_ERROR` with the unmodified numeric `raw_memtx_result`, requested address/count and actual declared ordinal, then stops through the existing diagnostic path. It returns before command comparison, anchor comparison or RX word decoding/completion. No partial failed output is printed or counted as a completed frame. Zero-length success cannot qualify a capture.

| Identity | SHA256 |
| --- | --- |
| Frozen failed parent provenance | `ed42f69edd3e0ef9ba5a421316b97016c2dcd1838dae9b0cdfe4f037df197a9e` |
| Frozen failed parent readiness lineage | `e63bee3cd43d64c0530fca20bdaa5e6eca4b887f582e60b04e9d412fee907176` |
| Corrected provenance | `6901347dd7bb85844bb52af925116b869b41e136921738efbf8991ebeb775a7b` |
| Corrected memory-read lineage | `8c74c27b339739b780e260f04a5a62978117e93945027706e777c734ea259ad3` |
| Corrected machine source | `6835c938c4afe855bcdf424f03a9803cc1c2bdf3ffe42fc474c93433ed043200` |

The other three generated source files remain byte-identical. The frozen specification SHA remains `e370ace4716b723de0abbb6e1ef2f7b91ac43ae290e2719e647666c85370a9d7`; its actual arrays contain21 checkpoints and309 anchors. No original point, opcode, object schema, sample count, clock or selected native value is changed.

## Emit-only fixture and host binding

`test-xt-p2-ac-raw-memtx-ns-probe.py` extracts the corrected source and existing native PSC/DMA/retry bodies. The controlled bus now uses the original public argument/result types, with the complete original `MemTxAttrs`/result header bound to its actual hash. Its RAM/bus/CPU/timers are still controlled fixtures, not original PPC execution or QEMU scheduler qualification.

Fresh fixture `profiles/ac-probe-qeedij36` has source SHA `48cb23e0d66144338734065562136386c5602d9e3d6f788cda74e0f4ce7c1591`. The existing11-case root runner can consume it with `--tree qemu-11.1.1-p2-ac-raw-memtx-ns-probe`. Its expanded `unready` case additionally exercises:

- Success0 preserving all18 output bytes; nonzero1/2/4/3/7 rejecting a partially written output without data consumption.
- Zero/oversized/end-of-RAM/out-of-RAM requests rejected before any controlled bus read.
- Error exits at the actual command, identity and RX-completion call sites, with no command acceptance, validation acceptance or RX example/count promotion.
- A stopped machine after status0 rejected before interpretation.

These assertions were subsequently compiled and executed by root; the actual controlled-fixture result is recorded below. The preliminary emitted fixture `ac-probe-d97y7xfl` is also preserved. Its controlled write adapter was corrected to the original `const AddressSpace *` signature before the fresh fixture was frozen; no candidate source changed for that adjustment.

`verify-xt-p2-ac-raw-memtx-native.py` is a distinct copy of the literal-byte-preserving host wrapper. It binds the corrected provenance/lineage, preserved parent readiness lineage and actual API source hashes; it retains exact LF/CRLF/final-newline terminal bytes and unchanged strict ending checks. Default package is `windows-p2-ac-raw-memtx-ns-probe-none`.

The emit-only ten-case plan is `profiles/p2-ac-raw-memtx-native-plan-agent-repeat/plan.json`. Its finite2048-frame vector remains SHA `d39e82acaf4bf5db1eace009d08fa6aa9ed59185f3c3b105404fbc3e28a57a32`, copied from the matching fresh fixture. An initial emit-only attempt could not read the older preserved vector due to its host file permissions; `p2-ac-raw-memtx-native-plan-agent-first` is retained. It launched no controller. The fresh matching vector allowed the repeated preparation.

Required acceptance remains the unchanged six-run complete no-source gate, followed by repeated observer-off/on states under identical finite raw input. Actual native cadence, scalar measurements, selected Servlink reads and missing stages remain separate evidence. The source stops honestly on any real readiness or memory-read failure. No full functionality, physical conversion or performance claim follows from this source-only correction.

Root's first access attempt stopped before compilation: native OSAccessDenied reading the frozen `ac-probe-qeedij36/provenance.json`, including escalated/GetContent/GetAcl reads. The folder remains preserved; no ACL change, copied fixture or permission bypass was used. Root ran the exact emitter again, producing `ac-probe-wczsh6no` with identical fixture source SHA `48cb23e0d66144338734065562136386c5602d9e3d6f788cda74e0f4ce7c1591`.

Root then compiled that fresh input with strict warnings and original bundled GLib SHA256. All11 case groups passed, including the expanded memory-status checks; strict validation accepted complete evidence and rejected pending/unready/width/incomplete endings. Report `profiles/p2-ac-raw-memtx-ns-controlled-native-second/result.json` has SHA `31aa9586c936b4e654b0dac67cd479bd4c68ab8f9361cda7dc9018167348ccee`; compilation exited0, immutable inputs were preserved and `native_guest_run=false`. This is a controlled C fixture, not original PPC execution or a full QEMU state gate.

The distinct native wrapper now accepts `--vector-file` for the root-emitted `ac-probe-wczsh6no/synthetic-raw16-2048-ns.txt`. It still requires the exact existing finite vector SHA and frame/ns/END contract. The original wrapper, earlier plan and all native source bytes remain unchanged.

## Original native observations and retained cadence failure

The complete MemTx QEMU build succeeds. All ten native attempts finish unforced with exit3 at `profiles/p2-ac-raw-memtx-native-first`. The six no-source runs match on all five complete parsed terminal groups, literal terminal bytes and complete final NAND. The four identical-source runs also match each other on those complete outputs. Each source run completes2048 declared starts and4096 native receive frames, without pending frames or source/observer errors. The separate26-second source ending remains distinct from the60-second no-source diagnostic ending.

The overall strict gate fails and remains failed:724 starts occur one nanosecond after their declared deadlines, giving actual intervals99999..100001ns. Maximum lateness is1ns, the last start is25204700001ns, and the final END is exactly26000000000ns. These same values repeat in all four source runs. Declared100us cadence is true; exact actual100us cadence and exact declared start timestamps are false. No interval, PC, timestamp, source deadline, guard or ending is normalized or changed to pass this check.

Both enabled observers capture original cursor/filter/RMS/gather/database activity and thirteen nonzero measurement-scalar examples. Those counts refer to specifically decoded scalar words rather than generic nonzero metadata. The original selected measurement objects also contain nonzero scalar words at the terminal snapshot. No original Servlink read occurs in this passive harness, so that stage remains missing; there is no completed reporting-path, physical voltage/current scaling or autonomous GPIO29 trigger acceptance.

`analyze-xt-p2-ac-native.py` independently rereads every native log, all five literal record groups, full NAND snapshots, source/observer records, actual runtime manifests and source identities. Its report at `profiles/p2-ac-raw-memtx-native-inspection-first/result.json` passes reinspection while explicitly preserving the original failed exact-cadence gate. Native controlled-input transport and original scalar computation are useful observations; they do not establish the full site loop or its performance.

## Original Toolkit consumption

`probe-p2-ac-toolkit-readonly.py` adds a bounded original-client experiment without changing the native source, original application/settings, finite2048-frame stimulus, declared100us cadence or26-second END. It permits only original connect, identity54, control52, discovery01 and eighteen selected read23 requests. It sends no login, setting write or Save. Original callback success is source-bound by `p2-ac-servlink-status-proof-first`; original Toolkit decoder IL proves that discovery is one result byte followed by literal command bytes, with read23 present, as retained in `p2-toolkit-discovery01-agent`.

The first native attempt completes its original60-second control stop but its client policy fails before any measurement read: actual `XTTM` progress arrives on one-second heartbeats and skips the proposed25100..25400ms host scheduling window. Its complete failed report, raw logs and pre-correction wrapper remain at `profiles/p2-ac-toolkit-readonly-native-first`. No source timing or parser bound was changed to disguise this failure.

The separate second policy requests its single measurement round on the observed25000ms heartbeat. Every original return must independently lie within25000..25400ms. All four native sessions pass at `profiles/p2-ac-toolkit-readonly-native-second`: two no-source controls and two finite-source runs, each starting from its own immutable seed. Each of the eighteen host replies exactly matches its complete original `ReadValForHandle` callback handle, raw successful r3, packet scalar bytes and per-handle return count. Actual native returns span25000..25286ms in three runs and25000..25296ms in the second stimulus run. Both controls have zero nonzero measurements; both stimuli have ten. All six original stage kinds appear under the stimulus, including native Servlink return. Controls lack the gather-write example and are reported separately.

The source runs still fail exact actual100us cadence:710 and133 starts are1ns late, respectively; intervals remain99999..100001ns and both ENDs are exactly26000000000ns. The earlier ten-run strict gate stays failed. External original-client traffic can alter actual scheduling, so these complete raw terminal records/NAND snapshots are retained without claiming full repeat equivalence or normalizing any PC, timestamp or payload.

`verify-p2-ac-toolkit-consumption.py` independently rereads the complete runtime/source/input identities, raw logs, all five literal terminal groups, full post-join NAND snapshots, eighteen actual callback/host packets per run, original stage/parser checks and finite-source endings. It passes at `profiles/p2-ac-toolkit-consumption-verification-second`, binding source report SHA256 `0d11872588490b887a239436d457d88cdf7729fd397fa7e75f78405b71d787fc`. Its first attempt records an OS access-denied read at the ordinary tool access level; the second uses the same native-artifact access level as the producing process, with no permission changes. This establishes an observed original raw-input computation/reporting path, not physical ADC calibration, the GPT5/GPIO29 board route, output ownership or complete site performance.
