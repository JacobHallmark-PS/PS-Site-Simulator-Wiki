# Private function-return register-clearing cost probe

QEMU 11.1.1 `meson.build` lines 700–709 enable `-fzero-call-used-regs=used-gpr` when the compiler supports it. The upstream comment explains that clearing used general-purpose registers on function return impedes host return-oriented programming gadgets. This is compiler hardening, not emulated PPC register behavior.

The private `call-regs` build uses exactly the retained corrected-occupancy source with `-fzero-call-used-regs=skip` appended to the compiler arguments. It retains upstream stack-variable and padding initialization, original firmware, memory/interrupt semantics and guest timing. The purpose is to measure this compiler feature's cost, not to assume it causes the observed lag. It reduces one host hardening measure and is not approved for shipping. Build phase must be `none`; reusing compiler-training profiles is refused.

The manifest explicitly records that tradeoff. Native/controller, memory and interrupt checks, exact original five-tag state comparisons and repeated clean capacity controls are required. A passing benchmark would not alone justify changing the shipping compiler policy.

The first private build completed. Executable SHA-256: `ae6b00cd860075a2a31d03d8450335996ed459243e9c1ec217d49a100e0c9365`. `scripts/emulator/xt/validate-xt-call-regs-build.py` checks the actual system-execution, PPC register-helper, CPU-class and XT-machine compile commands: `skip` is the last return-register policy, and stack/padding initialization remain present. Evidence is retained in `windows-call-regs-none/compiler-policy-evidence.json` under `artifacts/xt-research/qemu`.

The first evidence checker stopped because the compilation database also lists an unused user-emulation object for the common execution source. The corrected checker selects the actual `libsystem.a.p` object, then verifies the compiler flags. This was an evidence-selection error, not a failed guest run. Both checker logs are retained.

All 13 native controller/contact checks passed in 176.980 seconds. All 11 memory mapping, privilege/access, eviction and remapping checks passed. All four native decrementer interrupt-delivery checks passed. Logs are `call-regs-native-first.log`, `call-regs-mapping-first.log` and `call-regs-dec-first.log`; detailed mapping/interrupt fixtures are in their corresponding `profiles/call-regs-*-first` directories. All four 20-guest-second exact five-tag states matched, including full PC/call chain, in `profiles/call-regs-states-first`.

## Completed clean comparison

Measurements used 25-second warmup, 60-second untraced windows, one/twelve devices on physical cores, original registers/pacing, strict phase tracking, shift 1, panel, contacts, Ethernet and Toolkit at 5 Hz. No builds or other native tests ran during measurement.

| Case | Devices | Mean speed | CPU seconds/device | Maximum lag, ms |
| --- | ---: | ---: | ---: | ---: |
| Reference | 1 | 100.0309% | 36.5938 | 81.409 |
| Reference | 12 | 99.9767% | 47.1406 | 234.911 |
| Compiler probe | 1 | 99.9998% | 36.0313 | 75.207 |
| Compiler probe | 12 | 99.9817% | 46.2396 | 125.580 |
| Reference repeat | 1 | 99.9979% | 36.7656 | 70.584 |
| Reference repeat | 12 | 99.9835% | 46.6419 | 140.634 |

All measured errors, clock rebases and discarded deficits were zero. CPU savings were approximately 1.5–2.0% for one device and 0.9–1.9% for twelve. The one-device probe lag exceeded the repeated reference; the twelve-device improvement versus that repeat was much smaller than versus the first reference. The result shows a modest cost in this workload, not elimination of the hitches or continuous-speed acceptance. Full raw reports and summary are retained in `profiles/call-regs-capacity-first`.

The hardening reduction is not retained for shipping. Targeted elimination of equivalent helper calls while keeping upstream hardening is the next candidate. Shipping files, site/controller settings, version and parity scores are unchanged; no commit was made.
