# Reduced-ratio timer conversion research

This is a separate private arithmetic candidate on the current NAND-safe QEMU source. It has not established a speed improvement and is not a shipping change. The earlier general quotient/remainder conversion failed to establish a dependable capacity gain; this candidate instead specializes the existing experimental frequency exactly.

The current XT timebase configuration uses 49,500,000 Hz. That remains an experimental timing assumption based on the original kernel's 198 MHz CSB clock and the user-observed 200 Hz tick; the physical oscillator has not been measured. This candidate changes neither that assumption nor any timer frequency, offset, rounding policy or guest time source.

For an unsigned nanosecond value `v`, the ratio `49,500,000 / 1,000,000,000` reduces exactly to `99 / 2000`. Therefore `floor(v * 49,500,000 / 1,000,000,000)` equals `floor(v * 99 / 2000)`. If `v <= floor(UINT64_MAX / 99)`, the reduced product fits in 64 bits and the latter expression needs no wide product. That bound is exactly 186,330,748,219,288,400 ns. For other frequencies or values above the bound, the unchanged original `muldiv64` helper runs. Negative signed clock arguments retain the original conversion to unsigned and take that original fallback.

`scripts/emulator/xt/experiments/prepare-xt-clock-ratio-source.py` requires the already prepared `qemu-11.1.1-nand-safe` tree and creates the separate `qemu-11.1.1-clock-ratio` tree. The flag is false by default. Only XT machine initialization requests it when `XT_CLOCK_RATIO=1`; activation prints one `XT_CLOCK_RATIO {"active":true}` record. The generator preserves raw UTF-8 source bytes, and removing only the gated helper/setter and XT activation additions restores the original timer and machine files byte for byte. Upward-rounding conversions and all remaining timer bodies are unchanged.

`scripts/emulator/xt/verification/test-xt-clock-ratio.py` compiles the actual original and candidate bodies against the current NAND-safe QEMU helper, timer and retained Windows configuration headers. The actual configuration enables `CONFIG_INT128`. Original, disabled and enabled results agree for 4,018,260 cases: signed and unsigned extremes; zero, maximum and adjacent excluded frequencies; the fast product bound and adjacent clocks; all 2000 residues at nine quotient boundaries; two million full-width random clock/frequency pairs; and two million random clocks explicitly within the fast range. The enabled checks comprise 2,021,419 fast cases and 1,996,841 fallback cases. The activation setter and prepared source identities also pass.

Latest retained fixture: `artifacts/xt-research/qemu/clock-ratio-test/ratio-u_r_9reg/result.json`. The earlier `ratio-isxzgrlz` fixture passed the same arithmetic before the generator was tightened to preserve source line endings; it remains in the evidence. Current source provenance is `qemu-11.1.1-clock-ratio/xt-clock-ratio-provenance.json`: timer SHA-256 `09e64e4a9ba5f93b9196b393bdf310eeba0fcba5a117f792df6c8c946d2093e7`, machine SHA-256 `c57761ee87a91be1983e76da0ea1d402dc7e639eb5f33a5591930aed23c51765`, generator SHA-256 `24cdcdece0df73e5e8f79458ef2d2784a87142aab2abc692b4c068e445b01d35`.

Arithmetic equality does not prove faster emulation or complete plant functionality. Native firmware state, decrementer interrupt and clean capacity comparisons remain required before promotion. Any changed-source PGO would require fresh training. Shipping files, selected settings, protection/transfer logic, build version and parity scores remain unchanged by this investigation.

The untrained native build completed with executable SHA256 `252472e326b66cb02cc47d1d8edbdc2258149811e973a17030eefa90731d250b`. `profiles/clock-ratio-states-first` passed all six 60,000 ms comparisons across the NAND-safe reference, disabled candidate and enabled candidate. All five complete original tags, including raw PC and callchain, repeat and match exactly. Every enabled run records one activation; disabled/reference runs record none. Both package manifests independently match the executables.

`profiles/clock-ratio-interrupt-first` passed four actual native e300 decrementer cases: clear or pending interrupt, with the arithmetic shortcut enabled or disabled. A pending interrupt is delivered before the first original instruction following MSR EE enable; a clear interrupt remains absent. The separately enabled native interface suite passed all twelve selected tests in 189.015 seconds, including original P1/P2 startup, CPU handoff, Ethernet, relocated portable execution and original P2 contact filters. No source PGO is reused. Clean one-controller and twelve-controller capacity comparisons remain the next performance decision.

## Capacity decision

`profiles/clock-ratio-capacity-first` completed eight clean measurements in reference/off/on/off-repeat order, with one and twelve controllers per case. Each measured 60 seconds after a 25-second warmup, with contacts, Ethernet and 5 Hz original Toolkit identity reads. No compilation, independent QEMU diagnostic or bulk scan overlapped measurement. Raw gate logs and executable hashes were revalidated before capacity; every enabled device reported activation and every disabled/reference device reported none. These runs use the captured bench without persistent storage or full sensing/plant operation.

| Case | Devices | Mean speed | CPU seconds/device | Peak interval lag |
| --- | ---: | ---: | ---: | ---: |
| Reference | 1 | 99.9961% | 38.734 | 79.262 ms |
| Disabled | 1 | 99.9983% | 39.906 | 82.675 ms |
| Enabled | 1 | 99.9996% | 38.781 | 77.234 ms |
| Disabled repeat | 1 | 99.9995% | 38.547 | 87.893 ms |
| Reference | 12 | 99.9678% | 47.577 | 204.451 ms |
| Disabled | 12 | 99.9742% | 47.840 | 166.154 ms |
| Enabled | 12 | 99.9750% | 48.017 | 205.537 ms |
| Disabled repeat | 12 | 99.9775% | 47.969 | 174.756 ms |

All eight measurements have zero native/Toolkit/census errors, deficit rebases and discarded deficit. The enabled fleet's slowest whole-run ratio is 99.9585%, minimum five-second ratio 99.2448%, with 3,588 completed Toolkit reads and 0.192972 seconds maximum request latency. Rounded 100% averages do not establish sustained 100% operation.

Enabled CPU demand, normalized by each measured wall duration, is 0.926% higher than the fleet reference, 0.371% higher than disabled and 0.101% higher than the disabled repeat. For one device it is 0.121% above reference and 0.608% above the repeat, despite appearing 2.819% better than the first disabled run. Thus this exact arithmetic shortcut shows no dependable capacity improvement and does not reduce the fleet's worst lag. **Reject promotion and new PGO training for this candidate.** Keep the source, fixture and measurements as research evidence; no shipping runtime or Intel artifact is replaced.
