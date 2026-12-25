# XT runtime capacity and P2 sensing

29 September 2026. Jacob requires twelve XT devices running their original code,
settings and full equipment interfaces simultaneously at real-time speed. This
requirement is not yet met. Packaging and a live screen do not establish it.

The subsequent [performance profiling record](Xt-Performance-Profiling.md)
adds separate native/guest attribution, call stacks, P1/P2 scaling sweeps and
Windows-reported topology measurements. It preserves this earlier capacity record.

## Measured capacity

Reference host: AMD Ryzen 9 7900X, 12 cores / 24 logical processors. Measurements
use unchanged P2 NAND, OS 1.10-5 and application 2.15-0/53419 with bench settings.
`scripts/emulator/xt/benchmark-xt-runtime.py` drains each panel socket, warms up for 25 wall
seconds and measures guest-millisecond progress against a monotonic wall clock.
It records every unit, minimum five-second progress, frame count and errors.
Later reports also record executable identity and process CPU time.

Initial runs measured 20 wall seconds after warmup, without Ethernet or connected
plant inputs:

| Configuration | Devices | Slowest / average progress |
| --- | ---: | --- |
| Existing compiler build, existing paired affinity | 1 | 93.7% / 93.7% |
| Existing compiler build, existing paired affinity | 12 | 75.0% / 77.2% |
| Windows chooses placement | 12 | 54.0% / 54.3% |
| All twelve core pairs available | 12 | 72.6% / 75.4% |
| Uncapped guest execution, existing paired affinity | 1 | 93.7% / 93.7% |
| Uncapped guest execution, existing paired affinity | 12 | 64.0% / 75.7% |
| O3 + link-time optimization candidate | 1 | 99.3% / 99.3% |
| O3 + link-time optimization candidate | 12 | 79.8% / 81.7% |

Reports are under `artifacts/xt-research/qemu/p2-runtime-*.json`. These are bounded
observations, not a guarantee under different PC loads or full device operation.
The original paired-affinity allocator reserves core pair zero and reuses a pair
when twelve devices occupy eleven reserved pairs. Making all twelve available
did not establish a performance improvement in this run; the allocator is unchanged.
SMT-adjacent pairing matches the existing launcher on this host, not a portable
topology-detection implementation.

With the retained O3/LTO build, a further 30-second run enabled restricted Ethernet
and the current static contact feed. One unit averaged 90.0% and used 1.05 CPU-core
equivalents; twelve averaged 74.2%, with a 59.3% minimum and 12.6 aggregate CPU-core
equivalents. Pinning only each virtual CPU thread and freeing the I/O threads did
not help: one measured 88.7%; twelve averaged 54.7%, with a 44.7% minimum. That
scheduling change remains a benchmark option and is not applied to the launcher.
These results still exclude functional AC sensing, loaded controller outputs and
a shared communications network. They are not twelve-device acceptance.

An experimental removal of IRQ recalculation on observational PSC reads gave
92.7% for one unit and 75.0% average for twelve, with a 65.8% minimum. It was
reverted. Neither native IRQ behavior nor guest timing was changed for a cosmetic
speed result. Uncapped results indicate that pacing changes alone do not resolve
the measured deficit.

## Retained compiler improvement

The normal native build now uses `--enable-lto --extra-cflags=-O3`. It reconfigures
older build folders automatically, and runtime packaging records its actual build
profile. Publix bundling rebuilds an older runtime profile automatically. Existing
compiler hardening stays enabled. No fast-math option, application patch, timer
pickup change or instruction-count scale change is used.

Before promotion, `tests/test_xt_runtime_candidate.py` compared the existing build
and candidate at the same 20,000 ms guest deadline, with full P2 NAND and contact
peripherals enabled. Complete diagnostic stop state, boot line, call chain,
watchdog observations and CAN state matched. This demonstrates consistency for
that bounded fixture; it is not physical-controller parity or full operating-mode
validation.

`scripts/emulator/xt/build/build-xt-speed-candidate.ps1` produces a separate research candidate
without replacing the packaged runtime. The normal build retains the validated
compiler profile through `scripts/emulator/xt/build/build-xt-qemu.sh`.

For reproduction after the native package is built:

```powershell
& artifacts/xt-research/toolchains/msys64/ucrt64/bin/python.exe -B scripts/emulator/xt/benchmark-xt-runtime.py --counts 1 12 --duration 30 --warmup 25 --ethernet --contacts --output artifacts/xt-research/qemu/p2-runtime-connected-lto.json
```

`--contacts` sends a fixed Auto/LoadFollow contact fixture every 100 ms, in the same
verified terminal/pin order as the simulator. `--ethernet` attaches the restricted
Ethernet backend, without Toolkit clients or a shared site network. Neither option
adds AC waveforms, loaded outputs, changing site settings, CAN peers or plant-clock
synchronization. `--unpaced` measures uncapped capacity and cannot establish
real-time acceptance.

## CPU parallelism and GPU scope

Each XT has one emulated e300c4 CPU. Separate controller processes already execute
across host cores. QEMU's multithreaded TCG assigns threads to separate virtual
CPUs; it does not split one sequential firmware CPU across arbitrary host cores,
and instruction-counted timing excludes that mode. See the
[QEMU MTTCG design](https://www.qemu.org/docs/master/devel/multi-thread-tcg.html).

The current runtime uses TCG CPU emulation, not a GPU PowerPC backend. GPU work
would need a separate design and correctness validation; moving display rendering
does not remove the measured uncapped emulation deficit. Future electrical
waveform work can be evaluated separately once its measured cost justifies it.

## Actual sensing evidence

`scripts/emulator/xt/probe-xt-plant-peripherals.py` stops the original guest after 20 guest
seconds and reads its live symbol table, selected driver data and original
function bodies. It does not patch firmware variables or inject plant values.
Temporary RAM snapshots are removed after inspection. The report is
`artifacts/xt-research/qemu/p2-peripheral-selection.json`.

Both `PCB1_ADS816x_in_use` and `PCB2_ADS816x_in_use` were zero. Thus the newer ADC
driver's existence in the application does not establish its use in this guest.
The default AC read sequence is:

`ADC4 ABC4 A9C4 A7C4 A5C4 A3C4 A1C4 0000`.

The selected AC configuration contains words `000D0000 00000000 02000000 00000000
00EB0700`. Original `init_AC_SPI_DMA` initializes PSC2 and PSC3 and references
`DMA_RX_AC_ADC1` / `DMA_RX_AC_ADC2`. This explains why the earlier PSC0/PSC5
contact profiling does not resolve the AC sampling path. External acquisition
edges and the channel/calibration path remain required.

The command pattern is consistent with an AD7689-style configuration format.
This is a research inference, not identification of the fitted component; compare
[Analog Devices AD7682/AD7689, configuration-register tables](https://www.analog.com/media/en/technical-documentation/data-sheets/ad7682_7689.pdf).
No such converter model is wired into the plant by this change.

The captured application folder includes `CALIB_DATA.TXT`, SHA-256
`720379cdce0b8247a5eacbe2d307e6c225931a923e6c1e5930fbc5e9b4e2361c`.
It contains measured coefficients and explicit NaN rows. The probe records NaN
as unavailable, and does not assume that an internal calibration index equals a
terminal number or a physical voltage/current unit. These coefficients already
travel inside the bundled full NAND.

The existing selected-site exports provide transformer settings: `data/publix/208-ltp.json` (source `8440-2088-J 208V REV11 Publix  ( STANDARD )2-15.wset`) specifies generator CT primary 2,000 A and generator/mains PT primary and secondary 208 V; the corresponding `480-ltp.json` REV10 source specifies generator CT primary 800 A and generator/mains PT primary and secondary 480 V. These are exported configuration values, not confirmation of the fitted CTs or evidence that the captured bench guest has loaded that selected profile. The GSC's mains CT setting of 3,000 A does not establish a connected mains three-phase sensing circuit: the reviewed CD wiring routes mains CTs into the SEL relay. Board ADC channel/terminal mapping and analog conversion scale remain unresolved.

## Remaining acceptance work

The subsequent read-only AC DMA probe (`probe-xt-plant-peripherals.py --dma`) captured initialized descriptors through the stopped physical bus of the unchanged original runtime. Evidence is `artifacts/xt-research/qemu/p2-peripheral-dma-selection.json`. No input or firmware variable was written; temporary RAM/descriptor files were removed. Register formats and request mapping were checked against the local MPC5125RM Rev 3, tables 9-3/9-20 and TCD control/status definitions (printed pages 205–207, 222 and 228–229).

| Channel | Captured source → destination | Minor loop | Major count | Control |
| --- | --- | ---: | ---: | --- |
| 2 | PSC2 RX `0x800112fc` → RAM `0x03a1f9e0` | 18 bytes | 10,000 | `0x0000` |
| 3 | PSC3 RX `0x800113fc` → RAM `0x0407cf48` | 18 bytes | 10,000 | `0x0000` |
| 15 | RAM `0x038f3b4c` → PSC3 TX `0x800113bc` | 18 bytes | 1 | `0x0000` |
| 34 | RAM `0x038f3b60` → PSC2 TX `0x800112bc` | 18 bytes | 1 | `0x0f20` |

All four captured descriptors use 16-bit transfers with no modulo addressing. RX destinations advance two bytes per transfer and subtract 180,000 bytes on major completion. TX sources advance two bytes and subtract 18 bytes on completion. Both TX sequences contain nine actual words: `ADC4 ABC4 A9C4 A7C4 A5C4 A3C4 A1C4 0000 AFC4`; this supersedes using the eight-word static-symbol size as the complete programmed DMA sequence.

RM table 9-3 maps request 34 to GPIO29, not GPIO01. Captured `0x0f20` enables a major-completion link from channel 34 to channel 15. The current machine explicitly lacks GPIO request edges and linked DMA service, so this selected path cannot deliver its AC samples. The descriptors establish the programmed transport; they do not identify the external converter, GPIO29's physical source/edge timing, channel-to-terminal order or volts/amps calibration. Those remain evidence gaps. Generic linked-DMA and edge handling must follow the reference manual rather than injecting measurements into application storage.

Further static inspection records original kernel `timerPulse` and GPT driver routines alongside the application, with hashes and section-relative relocation targets. The application calls `timerPulse(5, 30, 2)` during AC DMA initialization; parameter units, pad routing and the relationship to GPIO29 require tracing the original driver before generating an edge schedule.

One protocol hypothesis now fits the command words: interpreting their first 14 serial bits against the [AD7682/AD7689 data sheet](https://www.analog.com/media/en/technical-documentation/data-sheets/ad7682_7689.pdf), tables 12–13, gives channel selections 6, 5, 4, 3, 2, 1, 0, unchanged configuration, then 7. The nonzero words request bipolar inputs relative to COM, full bandwidth, external reference with buffer disabled, manual channel selection and no configuration readback. This is an inference from the captured sequence, not identification of the fitted converter or proof of terminal routing/reference voltage. No converter or physical measurements have been fabricated from it.

The current P2 still lacks usable utility/bus/generator AC samples, analog and MPU
sensing, firmware outputs returning to physical equipment, selected as-left
settings in the guest and a shared plant/controller clock. Eight discrete inputs
also remain unresolved. The C# sequencer still owns plant commands. Its healthy
status cannot substitute for the firmware's alarms.

While Bench ROM is selected, the equipment card now marks availability as Unknown
and directs alarm inspection to the real controller display. It no longer presents
the C# panel's empty alarm list as a healthy firmware result. Mechanical plant
feedback remains visible; command ownership and sensing connections are unchanged.

Before twelve-device acceptance, resolve and verify the original sampling path,
terminal/channel mapping and calibration; apply actual site settings; close the
relay/bias/engine/breaker loop with one command owner; synchronize all device and
plant updates; then repeat long runs with utility changes, load changes, transfers,
protection, communications traffic and injected path failures. Record missed
deadlines and lag for every controller rather than hiding them with a different
time scale. Protection or control-ownership changes require full regression and
Jacob's internal-release retest.

## Verification

The optimized normal runtime passed all twelve `test_xt_qemu_native.py` checks,
including original P1/P2 startup, original-network Servlink, panel operations,
package hashes and operation from a relocated folder without MSYS dependencies.
`test_xt_p2_contacts.py` also passed: all 23 terminal positions reached the
original P2 application's raw and filtered input storage in both test states.
That fixture proves the transport and bit order, not the eight unresolved site
circuits or electrical sensing.

`scripts/build.ps1 -Full` completed successfully, including the copied Publix
firmware-bundle check, UI and clock verification, and controller regression suites.
The Toolkit lifecycle test was updated to call the current listener-stop method
after the shared chrome removed its former home method; its stop/drain/re-entry
checks remain in place. None of these results establishes physical parity or
twelve-controller real-time acceptance.
## Captured acquisition timer configuration

The read-only peripheral probe now excludes GPT status (which has unsupported/input side effects) and reads only GPT5 MODE, COUNTER and PWM at `0x80000b50`. Original P2 after twenty guest seconds reports `02101402 0016012c 00000000` (`p2-peripheral-gpt-selection.json`). MPC5125RM Rev 3 figure 15-1/table 15-3 decode TIMER_MS 2 (output compare), OCT 1 (pulse high, initial low), OCPW 2 non-prescaled IP-bus clocks, STOP_CONT 1, prescale 22 and count 300. CE is set but applies only to internal-timer modes; INTEN is clear. Pulse width overlays the next period rather than extending it. Register diagrams were rendered and reviewed in `publix-wiring-review/gpt-mode.png` and `gpt-status.png`.

This establishes the programmed output-comparison waveform in IP-bus clock units. It does not establish a measured board oscillator, GPT5-to-GPIO29 board routing or ADC sample alignment. The current native machine accepts/stores this configuration but arms only its internal-timer modes; GPT5's output-comparison events are therefore absent. An accurate OC model and proven connection to the acquisition hardware remain needed. The original linked kernel `timerPulse(5,30,2)` call must not be interpreted as a physical frequency solely from its arguments.

`native/qemu/xt-gpt-oc.h` now contains a separate, tested OC waveform primitive expressed entirely in IP-bus ticks. It decodes the captured period as 6,600 clocks and pulse width as two clocks, models pulse-high/pulse-low/toggle/forced-low output, stop/continuous operation and COMP/PIN status, and requires the manual's all-five-flags clear. Unknown toggle initial state, input pin state, zero count, reverse clock, active reconfiguration, interrupts and open-drain operation retain explicit unresolved boundaries. `tests/xt_gpt_oc_test.c` passed with the captured configuration and boundary cases. This primitive has no assumed board frequency, scheduled edge delivery or ADC/GPIO connection and is not yet included by the native XT machine. Thus it cannot establish working sensing by itself.

## Captured AC correction constants

The static peripheral probe now preserves up to sixteen exact unrelocated target bytes for stored relocation targets, with section/offset and explicit absence of inferred units. `p2-peripheral-static-constants-20261002.json` was generated without running or writing a guest. All 348 recorded references were checked against their original application section bytes and bounds; application SHA-256 remains `baff2fe04b8cf173ea73259c9486389ad08e5d5e05ef3d15af87f25bf4994f13`.

In original `AC_Filter_and_Correct_ADC`, the two `lfs` references resolve to section 22 offsets 2884 and 2888, whose big-endian binary32 words are `42800000` (64) and `43800000` (256). The following original instructions multiply incoming `f1` by those constants and use `fctiwz` before entering the sample loop. This establishes an internal correction-factor conversion in that function; it does not establish volts/amps per ADC count, converter reference voltage, the caller's physical units or terminal order. Stored zero-valued initializers for the conversion flag and DMA buffer configuration are not substituted for live values. No firmware or settings bytes were changed.
