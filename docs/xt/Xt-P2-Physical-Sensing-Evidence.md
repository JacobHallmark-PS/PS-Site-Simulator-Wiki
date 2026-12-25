# P2 physical sensing evidence

4 October 2026. This is a source and retained-capture review. It adds no engineering input mapper, guest execution, firmware write, calibration override or physical-functionality claim.

The original application proves which AC buffer words its filters consume. It does not yet prove the fitted converter's electrical transfer or response pipeline. The MPU uses a separate pair of timer capture channels. Fuel and mains real-power auxiliary analog inputs must also retain their separate original manager and peripheral paths.

## Eighteen raw AC words

The existing raw source has two nine-word frames, one for PSC2/ADC1 and one for PSC3/ADC2. Each word is a complete big-endian sixteen-bit value. Its actual transmit sequence is `ADC4 ABC4 A9C4 A7C4 A5C4 A3C4 A1C4 0000 AFC4`. The source returns declared words after checking the command and sixteen-bit width; its START34 and cadence are explicitly synthetic research actions. They do not establish a fitted converter or physical acquisition edge.

The following map comes from original `AC_Filter_calc` calls retained in the [raw path proof](Xt-P2-AC-Raw-Path.md). Vector indices are host fixture positions, not terminal or fitted ADC channel numbers. Branches remain conditional on original configuration.

| Vector index | Original buffer/lane | Ordinary named software consumer |
| --- | --- | --- |
| 0 | ADC1/0 | No consumer in the listed ordinary filters; pipeline/dummy meaning unresolved |
| 1 / 2 / 3 | ADC1/1 / 2 / 3 | Generator voltage phase 1 / 2 / 3 |
| 4 / 5 | ADC1/4 / 5 | Conditional bus voltage phase 1 / 2 |
| 6 / 7 / 8 | ADC1/6 / 7 / 8 | Mains voltage phase 1 / 2 / 3 |
| 9 | ADC2/0 | No consumer in the listed ordinary filters; pipeline/dummy meaning unresolved |
| 10 / 11 / 12 | ADC2/1 / 2 / 3 | Generator current phase 1 / 2 / 3 |
| 13 | ADC2/4 | Optional mains-current path |
| 14 | ADC2/5 | Conditional bus voltage phase 3 |
| 15 / 16 / 17 | ADC2/6 / 7 / 8 | No assignment established here; alternative and ground-current branches need their own proof |

Both `PCB1_ADS816x_in_use` and `PCB2_ADS816x_in_use` are zero in the earlier selected-path capture. Newer ADS816x routines being present does not identify the older fitted converter. AD7689-style command decoding remains a protocol hypothesis; it is not an accepted component/channel/pipeline identity.

Original `AC_Filter_and_Correct_ADC` optionally XORs `0x8000` when its conversion flag equals one, then sign extends. The independently anchored earlier flag is zero. Its constants 64 and 256, native integer truncation and subsequent shifts describe original internal arithmetic. The original RMS coefficients, calibration gains and PT/CT ratios likewise describe later software processing. None supplies the missing board input transfer by itself.

`WGReadCalibrationData` loads the original 512-byte calibration object, whose copies and selected voltage-gain moves are already traced in [reported measurements](Xt-P2-AC-Reported-Measurements.md). Explicit NaN values remain unavailable. Calibration-file indices are not connector numbers. The simulator must pass physically derived raw words through this original correction path; an inverse fit using editable application calibration would conceal a wrong hardware model.

## Separate MPU timer path

`profiles/p2-mpu-original-path-agent-third/result.json` retains exact original bytes, relocations and complete disassembly for `pgxMPUInit`, `pgxMPURawRead`, `pgxMPUCalculate` and `pgxMPUClose`, plus the original kernel input-capture methods and exact enclosing callers. Its SHA256 is `bd0238d8beb8b7e42b36c15f94afa4c3e1b944846d3e01c6632825442fd9d531`. The initial broad symbol census is navigation evidence only; incidental names containing `compute` do not identify MPU functions.

The final pointer proof is `profiles/p2-mpu-driver-bindings-second-agent-first/result.json`, SHA256 `696edbe2f763b51f44920bee0048915e5bd5ab7e7294e9b9ca66b7f18187c805`. It rechecks the original application anchors, every nonrelocated byte of six selected MPU/caller functions and all selected pointer-pair agreement. It reads 7,978 justified bytes of the earlier RAM capture; the complete RAM identity is inherited, without a whole-RAM search or hash pass. Five named objects match the independently established reported-measurement bindings, and both named MPU function pointers match their anchored code PCs. Named COMMON symbols use `st_value` as alignment; it must not be subtracted from their resolved object address.

The evidence establishes:

- Original `MPUProperties` chooses timer units 3 and 4 with sixteen-bit prescalers **1 and 4096**, respectively. The latter is `0x1000`, not 16. Kernel resource records associate them with `0x80000b30` and `0x80000b40` and timer mode 4, which the original input-capture methods require.
- The original registered driver name is `m5xxxGPTimerDev`; the same literal is reached by the earlier linked application's driver-name pointer. The pointer's initialization writer was not traced by this review.
- `m5xxxGPTimerICGetCounts` reads the selected timer's STATUS and COUNTER through original bus methods. When STATUS bit zero is set, it supplies their upper halfwords and marks a new capture, then clears status with `0x1f`. Without that bit, it marks no new capture. `pgxMPURawRead` preserves both timer results in separate four-byte fields and flags.
- `pgxMPUCalculate` requires both capture flags before the interval calculation. It combines a corrected coarse capture shifted twelve bits with the fine capture, then applies original single-precision divisions using the stored timer-frequency field multiplied by 60 and the configured tooth-count field. The exact rollover/correction instructions remain authoritative; the description is not replacement C code.
- The earlier snapshot stores timer-frequency field 66,000,000, task-period byte 20, a state flag of one from its invalid-configuration branch, and zero capture/count fields. These are that snapshot's software values, not a measured oscillator or functioning physical MPU trace.
- Its caller reads `up_i+0xbde` and `up_i+0xbe2`; the earlier values are 118 and 1800. The three selected site exports separately identify parameter 1602 `Fly wheel teeth` as 118, parameter 1600 `Speed input` as `Off`, and parameter 15155 `Engine speed source` as `Internal`. Exported tooth count is configuration evidence, not proof of the fitted gear or an enabled speed input. The original call is additionally conditional on `up_b+0x13a8`; this review does not equate that internal flag to a parameter solely from its nearby name.

The older driver-binding record `c7ae42d1…` preserves the same original timer and literal bytes but subtracts named symbol values incorrectly in its general pointer summary. It is superseded for named-address interpretation by the final `696edbe2…` proof. The failed bounded diagnostic attempts remain retained. No current-device or active-MPU acceptance follows from the final static proof.

## Construction documents and remaining physical gaps

REV5 remains the external circuit authority, subject to a proven later-dated correction in the same site folder. Existing [plant integration](Publix-P2-Plant-Integration.md) and [later commissioning review](Publix-Later-Commissioning-Evidence.md) retain the drawing identities, dates and inspected original images. They establish external voltage and CT circuits and MPU terminals 79/80, but do not identify the controller PCB trace to the converter or SoC pads.

The later documents narrow fuel to a 4–20 mA interface, speed bias to PWM and voltage bias to 0–5 VDC. These are separate interfaces. AI3 at GSC 13/14 is mains real-power input from SEL AO301 C09/C10. GSC 107/108 with the 250-ohm resistor is **AO3**, a load-output check; it must not become the AI3 conversion scale. The selected controller and relay source endpoints have a documented signed mismatch, which remains unresolved rather than silently corrected.

The missing facts for an engineering mapper are specific:

1. Fitted AC converter identity, reference/common mode and its command-to-response latency, channel order and valid acquisition edge.
2. Terminal-to-front-end-to-converter assignment, gains, offsets, saturation, polarity and selected fitted CT/PT ratio evidence, including the split bus-voltage third phase.
3. The physical GPT5/acquisition-producer route to GPIO29 and PSC sampling, oscillator calibration and sample alignment. An original software clock equation or a synthetic 100,000 ns cadence is insufficient.
4. MPU terminals 79/80 through their conditioner to the two capture channels, capture edge polarity, waveform thresholds and fitted tooth-count evidence. Preserve the selected original disabled-input configuration unless authoritative settings change it.
5. Original auxiliary analog descriptor and manager routes for fuel and mains real power, sender electrical modes and installed calibration. They must not be assigned to the eighteen AC words by convenience.

A useful next read-only diagnostic should retain original configured descriptors, exact peripheral writes, raw capture/sample records and original consumer results under one admitted process lifetime. It must observe the hardware path without writing corrected application measurements or using calibration to fit a desired answer. Physical acceptance still requires authoritative hardware traces or verified board/component evidence for the gaps above.
