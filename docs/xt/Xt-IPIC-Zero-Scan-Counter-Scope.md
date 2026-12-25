# Current IPIC counter scope

The restored IPIC zero-scan build has no existing counter for total `xt_update_irq` calls, calls with both current masks zero, or actual priority-loop bypasses. Its existing IRQ diagnostic cannot establish an exact bypass-opportunity fraction. No diagnostic was enabled during this source inspection, and the current performance comparison is still incomplete.

The inspected source is `artifacts/xt-research/qemu/qemu-11.1.1-two-way-ipic-zero-first/hw/ppc/xt-machine.c`, belonging to the separately admitted e20 build. The source inspection does not add runtime acceptance or reuse old IPIC performance acceptance.

At lines 540–594, `xt_update_irq` first services DMA and recomputes NFC, FIFO, FEC, GPT and CAN sources. It writes the owned source bits to SIPNR, computes `masked = sources & SIMSR_H` and `masked_low = low & SIMSR_L`, then skips only the sixteen-entry priority-selection loop when `XT_IPIC_ZERO_SCAN=1` and both masks are zero. The final IVEC update and `qemu_set_irq` remain on the original path. The environment choice is read once at initialization; absent, zero and other values leave this optimization off. Its startup record reports activation, not the number of calls or bypasses.

After a completed source recomputation, the corresponding owned snapshot masks are:

```
ownedMaskedH = SIPNR_H & SIMSR_H & 0x00801c1b
ownedMaskedL = SIPNR_L & SIMSR_L & 0x00fc0030
```

Raw SIPNR also preserves bits outside these owned masks. A fraction of periodic snapshots with both owned masks zero would be a snapshot statistic. It would not be a fraction of IRQ-update calls, an elapsed-time fraction, or a count of skipped priority entries.

The existing selector is the QOM machine boolean `research-irq-profile`, for example `-machine xt-mpc5125,...,research-irq-profile=on`; it defaults to false. It is not an IRQ-profile environment variable. When selected, lines 1810–1851 emit `XT_IRQ_RATE` every tenth original 100 ms panel callback, approximately once per virtual second. This is neither a host-period sampler nor an observation at every IRQ update.

`irq_counts[vector]` increments only when the selected vector is nonzero and differs from `irq_last_vector` (line 591). Repeated selection of the same pending vector is not counted. Zero selections and total calls are not counted. Counts are cleared after each diagnostic report, while `irq_last_vector` is retained. The CPU `pending_interrupts` field in the record is a separate CPU bitmap and is not the two freshly recomputed IPIC masks. The counters are unsigned 32-bit values without an overflow or saturation record. `xt_reset` does not explicitly clear these arrays or `panel_beat`.

The diagnostic adds conditional counting to every read and write through the IMMR handlers for offsets below `0x20000`, combining both directions and access sizes into `offset >> 2` bins. Each report scans the 32,768 MMIO bins up to eight times to select the top eight, prints nonzero vector counts and auxiliary values, then clears the MMIO and IRQ arrays. These bins are not counters of IRQ calls from timers, DMA, CAN or other paths, and do not provide an IRQ-call denominator.

The report also conditionally performs two `cpu_memory_rw_debug` virtual reads at the current r3 value plus `0x80` and `0x8c`, and calls `cpu_ppc_load_decr`. Its numeric r3/RAM-size check does not establish a virtual-to-physical mapping or observational non-interference. These operations, the additional clock reads, array scans and synchronous diagnostic output make this a separate diagnostic workload. It should not be treated as a clean counter-only or zero-overhead capacity run.

A new bounded total-call/zero-mask/bypass counter proposal is deferred until the completed fleet evidence justifies it. This inspection changed no code, selector, firmware, settings, guest state or timing policy.
