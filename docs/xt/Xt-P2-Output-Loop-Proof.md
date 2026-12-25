# P2 firmware output loop proof

2 October 2026. Bounded inspection of the captured P2 application and kernel,
with explicitly anchored reads of an earlier immutable RAM snapshot. No guest,
compiler, model, settings or plant changes were made for this investigation.

The original firmware has distinct relay logic, timed logic state, final discrete
state and physical register writes. Closing the plant loop must use the last
stage; a LogicsManager result alone can bypass the firmware's test and override
branches.

| Site output | Original final path | Register or latch boundary | REV5 wiring |
| --- | --- | --- | --- |
| R04 | `_R10_TASK_52` selects the timed R04 value at `mr_b+0xf150` into discrete R04 at `mr_b+0xb230`; `_R10_iogather` passes its final byte to `SetIO(0x0805)` | Expander index 1, Port B bit 5, after the staged byte is transmitted and the output direction permits drive | GSC 45, engine run/start, CR1 |
| R06 | Final word `mr_b+0xb1dc` becomes `old_IN_6`; `MasterClockSched` passes its low byte to `SetIO(0x00160112)` | Processor GPIO 18, output register `0x80001108`, mask `0x00002000` | GSC 49/50, generator breaker close, CR2 |
| R07 | Final word `mr_b+0xb1e0` becomes `old_IN_7`; scheduler calls `SetIO(0x00170113)` | Processor GPIO 19, same register, mask `0x00001000` | GSC 51/52, generator breaker trip, CR3 |
| R08 | Final word `mr_b+0xb1e4` becomes `old_IN_8`; scheduler calls `SetIO(0x00180114)` | Processor GPIO 20, same register, mask `0x00000800` | GSC 53/54, main breaker close, CR4 |
| R09 | Final word `mr_b+0xb1e8` becomes `old_IN_9`; scheduler calls `SetIO(0x00000115)` | Processor GPIO 21, same register, mask `0x00000400` | GSC 55/56, main breaker trip, CR5 |

The timed R06/R07/R08/R09 words are respectively `mr_b+0xf198`, `+0xf1bc`,
`+0xf1e0` and `+0xf204`. The complete original `_R10_TASK_52` is retained in
the proof, including its override branches. Do not implement the table as an
unconditional copy. The original SID and installed database independently bind
IDs 11873/11875/11876/11877/11878 to these timed relay states and
10983/10985/10986/10987/10988 to the final discrete states.

`MasterClockSched` performs the direct GPIO writes after
`ExchangeAllDataGapSequencerAndRewind`. Original `init_blks` initializes these
GPIO pads as outputs. `InitIO` also changes IO-control bytes for GPIO18/19/20
using the encoded pad indices 22/23/24. GPIO21 has no additional pad index in its
encoded argument. Preserve the direction and actual pad configuration with the
raw output; a register value alone does not prove a driven terminal. The separate
GPIO31 write is controlled by `BoostCounter`; its physical relay supply or boost
role still needs board evidence.

The source sites are the 208 V and 480 V REV5 drawing sets, revision C dated
27 November 2023, sheets E209 and E213. The later-document review in
[Publix-Later-Commissioning-Evidence.md](Publix-Later-Commissioning-Evidence.md)
retains the March 2025 commissioning presentation and later testing protocol,
their provenance and unresolved conflicts. That review applies no undocumented
override. In particular, the later protocol's utility-opening-failure case
requires no generator-close output on GSC49/wire20903 to CR2; this is a useful
future physical-output acceptance case.

The selected 208-LTP export identifies AO1 as PWM from Speed bias [%], source
0–100, hardware level 10–85, with a 10 V PWM level. AO2 is V from Voltage bias
[%], source 0–100, hardware level 0–5. These exported values agree with the later
commissioning interface descriptions, but this static report has not verified
their current guest readback or a fitted board calibration.

Original PWM channel 1 uses `PWMLookUpTab` device unit 0. Its initialized native
handle calls original kernel `m5xxxGPTimerUpdate` at `0x21ada0`, with GPT register
base `0x80000b00`. `pgxWritePWMOutput` writes frequency from `f2` and duty from
`f1` multiplied by the original constant 100. The kernel computes count from
its original clock, prescale and frequency, writes duty count as
`scaledDuty × count / 10000` at GPT PWM register `base+8`, then writes COUNT and
MODE. The current native model stores these registers but provides no physical
PWM output to the plant. The GPT0 pad and terminal-conditioning route, including
the selected 10 V level, remains unresolved. This proof supplies no RPM response
law.

AO2 uses the original two-byte DAC write on PSC5 with selector `0x00100000`.
The generic original staging encoding is `(rawCode << 2) & 0x3ffc`. The
`DAC7551` symbol does not establish the fitted AO2 converter: the original
DAC7551 flag selects the alternate encoding only for channels 3–6. Its fitted
converter, output reference, code-to-voltage calibration and CAT regulator
response remain unavailable. The CD routes AO1 terminals 16/17 through ETB12/13
to speed bias and AO2 terminals 19/20 through ETB15/16 to voltage bias.

The smallest next diagnostic can observe these final output boundaries with
raw guest time, GPIO direction/pad state, the relevant expander output-direction
and latch bits, and GPT0 MODE/COUNT/PWM. Correlate that with the original final
discrete values and existing contact-feedback path. Retain the boost state and
failed/unavailable routing conditions. An observation does not authorize a
surrogate host controller to decide start or breaker actions.

Proof artifacts:

- `profiles/p2-output-loop-static-first/result.json`, SHA256 `9025f2e0506ee57224cc90e05e1b4bb69eacf908fe4d8d497cc8ace2731bce53`: original SetIO, GPIO, expander staging, DAC and sequencer functions.
- `profiles/p2-output-loop-relay-pwm-second/result.json`, SHA256 `dd37c36e00782dac51f7a69fee75f202f388d356678d04c53b69bab3f0c39297`: nine original application functions, eleven bounded source spans, 48 original SID/database bindings, initialized PWM handles and two original kernel functions. Exactly 20,324 prior RAM bytes were read; no full RAM scan was used.
- `profiles/p2-ac-toolkit-readonly-plan-first/result.json`, SHA256 `621535739e20bff2c1704afc3b145b852971b763b1d567aec7072ee2b105c1ed`: emit-only proposal for reading the 18 source-bound AC measurement handles through the actual original Servlink callback before the finite raw source ends. It leaves the existing strict cadence failure intact and allows no settings or save command.

All profile paths above are under `artifacts/xt-research/qemu/`. Application SHA256
is `baff2fe04b8cf173ea73259c9486389ad08e5d5e05ef3d15af87f25bf4994f13`;
kernel SHA256 is `2770fbc023cfc6e6e233a084a0474f2dc06a885362980b300cc5239ceb126f3d`.
