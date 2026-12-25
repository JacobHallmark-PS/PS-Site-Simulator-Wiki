# XT translation-state getter research

This private candidate is disabled by default (`XT_CPU_GETTER=1` requests it). The completed clean comparison showed no useful CPU saving and a worse twelve-device lag peak. It is rejected for retention and is not in the shipping runtime. Complete site sensing, firmware output ownership and physical timing calibration remain unresolved.

The whole-episode observations in [Xt-Pacing-Cpu-Counters.md](Xt-Pacing-Cpu-Counters.md) measured 10.453125 seconds of process CPU during 10.6482787 seconds of late-phase episodes after warmup. That supports investigating execution cost in that captured bench run. It does not identify this getter as the cause of the lag.

The candidate replaces exactly three common execution calls to the immutable translation-state getter. The PPC target verifies the original getter identity and actual 32-bit field widths, then supplies addresses of its real `nip` and `hflags` fields. Common execution uses fixed-size `memcpy` loads, flags before PC as in the original getter, widens the unsigned 32-bit PC to QEMU's common address type, and zeroes the other state members. It assumes no PPC structure layout or architecture macros. Foreign CPUs and disabled, custom-getter, PPC64, or debug configurations keep the original callback. Breakpoint checks, translation flags, I/O handling, MMU operations, interrupts, firmware and clock settings are retained.

An initial implementation put PPC architecture guards into target-independent execution code. The native build rejected those poisoned macros. A second build caught a missing target CPU-operations header. Both logs are retained; neither produced an accepted candidate. The corrected interface builds successfully in `windows-cpu-getter-none`.

The actual-body fixture compares one million random PC/flag states per configuration against the original PPC getter using QEMU's real `TCGTBCPUState` and `target_long` headers. It checks implicit zero fields, custom/foreign callbacks, and debug behavior. The common hook also compiles with PPC architecture macros poisoned. The retained corrected fixture is `artifacts/xt-research/qemu/cpu-getter-test/getter-2mluyab2`.

The first successful native package (`2654b163f46ba75c9b5235b6b26e7025a7c728878061671d26ed72ecc7542d6e`) required equal target/common PC widths, so its shortcut stayed inactive on PPC32. Its 13 passing native checks establish fallback behavior only. The earlier fixture incorrectly represented PPC32 `nip` as 64 bits; the corrected fixture uses the real 32-bit target definition and tests unsigned widening. No performance result from the inactive package is accepted.

The corrected private executable SHA-256 is `018fa046efbb1aac9885e4a1d35d9a9d499ea6c2ded2de5fa3f00f4632f81957`. All 13 native controller/contact checks passed in 178.999 seconds. A truncated GPIO diagnostic caused by deliberate test shutdown is retained in the native log. All 11 TLB/BAT privilege/access, eviction and remapping checks passed. Exact firmware-state and clean capacity comparisons are still pending. Capacity reports retain and require active-getter evidence for every device.

## Completed exact-state and capacity checks

All six 20-guest-second five-tag states matched exactly, including full stop PC and call chain. Both on cases proved `active:true`; no records were normalized. All four native decrementer delivery checks passed with the getter requested. State evidence is in `profiles/cpu-getter-states-first`, interrupt evidence in `profiles/cpu-getter-dec-first`, under `artifacts/xt-research/qemu`.

The capacity comparison used 25-second warmup, 60-second untraced measurements, one/twelve devices on separate physical cores, original registers/pacing, strict phase tracking, shift 1, panel, contacts, Ethernet and Toolkit at 5 Hz. Every active-case device reported the shortcut active. Compiler/source work and other native tests did not run during measurement.

| Case | Devices | Mean speed | CPU seconds/device | Maximum lag, ms |
| --- | ---: | ---: | ---: | ---: |
| Reference | 1 | 99.9876% | 38.4375 | 125.038 |
| Reference | 12 | 99.9684% | 47.1602 | 184.961 |
| Candidate off | 1 | 100.0231% | 37.8750 | 78.666 |
| Candidate off | 12 | 99.9851% | 46.8893 | 166.901 |
| Candidate on | 1 | 99.9928% | 37.8750 | 91.999 |
| Candidate on | 12 | 100.0152% | 47.6120 | 394.520 |
| Candidate off repeat | 1 | 99.9880% | 38.8906 | 163.217 |
| Candidate off repeat | 12 | 99.9725% | 46.8708 | 254.626 |

All measured errors, clock rebases and discarded deficits were zero. The twelve-device on case used about 1.5% more CPU than either off control, and its largest lag exceeded both controls. The one-device on CPU matched the first off case and was below the noisier repeat; that does not justify retaining the shortcut. No fresh compiler-profile training is warranted for this result. Full reports, raw state logs, per-device activation and strict summaries are retained in `profiles/cpu-getter-capacity-first`. Near-100% mean speed remains insufficient for continuous-speed or full-plant acceptance.

Shipping files, site settings, protection/transfer logic, version and parity scores are unchanged. No commit was made.
