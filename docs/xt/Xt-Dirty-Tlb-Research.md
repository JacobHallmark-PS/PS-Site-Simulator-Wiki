# Empty memory-cache bank flush research

Status: isolated opt-in research candidate; actual page-flush comparison fixture passes. Native firmware and capacity validation are pending. No shipping change or speed acceptance.

The sampled memory profile recorded 18,908,318 page flush calls over sixty guest seconds. Its estimated inclusive cost was 4.44 host seconds; periodic sampling can alias and nested costs overlap. This is a target for measurement, not a recoverable exclusive-time promise.

QEMU's existing dirty bitmap starts at zero with empty main and victim entries. Every fill sets its bank bit under the cache lock. A full-bank flush clears the corresponding dirty bit only while flushing that bank. The source has only those three kinds of dirty writes. An unset bit consequently identifies an empty bank; the entry count alone does not establish that because evictions can populate victim entries.

`prepare-xt-dirty-tlb-source.py` creates a separate source tree from the speed candidate. With `XT_DIRTY_TLB_FLUSH=1`, the selected XT CPU intersects a page-flush request with the existing dirty bitmap inside the existing lock. Active banks retain every original entry and victim invalidation, large-page handling and entry-count update. Both code jump-cache page clears run unconditionally, including when no memory bank remains selected. Unaligned inputs, disabled operation and other CPUs retain the original path. The bitmap itself is unchanged.

`test-xt-dirty-tlb.py` extracts and compiles the actual original/candidate page-flush bodies and original matching, entry-clearing, victim and large-page dispatch helpers. It compares complete cache state over 100,000 reproducible cases covering clean and dirty banks, all access fields, main/victim entries, large pages, alignment, off/selected/other CPU, locks and both code-cache clears. It passed. The fixture supplies the surrounding table indexing, full-bank reset, clock and lock primitives; it does not establish complete-machine or physical-controller parity. Actual guest remapping and original-firmware interface checks remain required.

Build and validation artifacts remain under `artifacts/xt-research/qemu`; the packaged runtime is unchanged.

The candidate built successfully with SHA-256 `7b3f8a62ec2236fb028403158db48878da4327e83c045f7ce2d2b52c1d911a41` (`dirty-tlb-build.log`). Enabled actual guest instruction remapping, other-page execution and self-modifying-code checks passed (`dirty-tlb-remap.log`). Both requested precise-cache modes use the same policy here because that separate option is absent. Original-firmware native/contact validation is running before capacity measurement.

Original-firmware native/contact validation subsequently passed all twelve checks in 184.937 seconds (`dirty-tlb-native.log`). Seven profiler/topology tests passed. An original-timing disabled/enabled/disabled-repeat comparison is now running for one and twelve controllers, with contact updates and live Ethernet/Toolkit reads at 5 Hz (`profiles/dirty-tlb-first`). No compiler or other emulator runs overlap the capacity sweep. Fixed-state differences are retained without normalization; no capacity result is available yet.

That first sweep completed successfully: disabled one/twelve means 87.05% / 70.34%; enabled 90.78% / 75.06%; disabled repeat 84.86% / 70.01%. Enabled slowest of twelve was 73.4%, against reference 68.7% and repeat 67.8%. Every capacity stage exited zero. The enabled gain clears both disabled references in this sweep, but sustained repetition and full-function acceptance remain outstanding. Fixed-state enabled and final disabled repeats varied in call-chain/stop fields; boot-line, watchdog and CAN records matched. No normalization or strict-equivalence claim follows.

A separate `dirty-tlb-bits` refinement iterates only set bits after the same locked dirty-mask intersection. The disabled, other-CPU and unaligned paths retain the original loop. Original active-bank ordering and both code-cache clears remain. Its fixture and native/capacity validation are pending.

The active-bit refinement's actual-body comparison fixture also passed all 100,000 cases. The original candidate and this refinement retain separate source trees, build directories and test artifacts; the first measured candidate remains available for reproduction.

The first completed sweep recorded no controller or Toolkit errors in any unit of any stage. The active-bit candidate built successfully with SHA-256 `b0e327b86b5528fa68ab6e2af769036fb88aee74fd0d875f85dee13c49746a3d` (`dirty-tlb-bits-build.log`). Its enabled guest and native-firmware/contact checks are running. No gain from this refinement is assumed.

The refinement subsequently passed actual guest remapping/self-modifying-code checks and all twelve native/contact checks in 185.835 seconds (`dirty-tlb-bits-remap.log`, `dirty-tlb-bits-native.log`). Its separate original-timing one/twelve off/on/off-repeat capacity sweep is now running (`profiles/dirty-tlb-bits-first`).

The refinement sweep completed successfully: disabled one/twelve 85.1% / 69.0%; enabled 90.8% / 75.0%; disabled repeat 85.9% / 68.8%. The enabled slowest fleet instance was 73.1%, against 66.3% / 66.5% disabled references. This repeats the useful empty-bank gain but does not establish an incremental benefit over the simpler 75.1% candidate. Strict disabled state repeats again varied; enabled repeats matched each other but differed from the reference. Neither candidate is promoted or accepted as full-device equivalence.
