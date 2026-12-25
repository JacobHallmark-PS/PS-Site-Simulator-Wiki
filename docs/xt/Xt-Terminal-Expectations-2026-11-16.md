# What the retained NAND and drawings establish

16 November 2026. **Yes: the drawings and dumps together establish much of what
the firmware expects.** They are enough for a useful, qualified input contract.
They do not by themselves certify the electrical transfer or health of a
particular physical board. This distinction narrows the remaining work instead
of treating all sensing as an unspecified hardware gap.

This review uses only permitted workspace copies. It never reads the excluded
tree or its recomp. The [site wiring record](Xt-Site-Wiring-2026-11-16.md) retains
the CD, later-note, terminal and circuit authority. No physical bench work,
firmware patch, source settings change or new production plant authority was
introduced.

## Newly verified evidence

`scripts/emulator/xt/analysis/audit-p2-terminal-expectations.py` checks the exact
P2 NAND hash and three immutable retained source reports. It independently
decodes the original ordinary-filter call arguments and locates original
function bytes directly in NAND page main areas. Historical paths inside the
reports are provenance only and are never opened.

Final evidence is
`artifacts/xt-research/terminal-expectations-20261116/nand-audit-second/result.json`.
All **20 fragments**, covering **4,632 bytes in seven complete functions**, were
found. Every function's fragments also coincide at their original offsets in a
complete literal main-area span; fragments from unrelated locations are not
assembled into an alleged function. Each complete function has two or three
matching copies. This is byte correspondence, not filesystem reconstruction,
active-file ownership or proof that every conditional branch executed.

Three P2 ELF headers also matched the retained original header identity, at
physical pages 13057, 32464 and 50825. Straight page concatenation did not recover
their section table. Those exploratory candidates were rejected, not treated as
recovered application files. No FTL ordering or file contiguity was invented.

The seven functions are `AC_Filter_calc`, `AC_Filter_and_Correct_ADC`,
`Get_GolbalInformation_for_Filtering`, `DMA5125_LastMajorLoop`,
`AC_Integration_one_input`, `Cmd_ReadAI_1`, and `Cmd_ReadAI_2`. The auditor also
has **eight passing tests**, including missing-argument rejection, complete-span
co-location, chunk-boundary handling and rejection of excluded paths.

## P2 AC expectations

The first and last columns below come from the drawings and named software
consumers respectively. Their pairing is a defensible **inference about the
intended firmware-facing terminal function**, not a PCB trace or measured
front-end calibration. Lanes are zero-based halfword positions in the original
nine-word frames, not package pins on a fitted ADC.

| Publix terminal pair | External quantity | Original consumer | Software correction field |
| --- | --- | --- | --- |
| 30/36 | Generator L1-N voltage | ADC1 lane 1 | negative `up_r+0x30` |
| 32/36 | Generator L2-N voltage | ADC1 lane 2 | negative `up_r+0x34` |
| 34/36 | Generator L3-N voltage | ADC1 lane 3 | negative `up_r+0x38` |
| 4/3 | Generator L1 CT secondary current | ADC2 lane 1 | `up_r+0x04` |
| 6/5 | Generator L2 CT secondary current | ADC2 lane 2 | `up_r+0x08` |
| 8/7 | Generator L3 CT secondary current | ADC2 lane 3 | `up_r+0x0c` |
| 22/28 | Utility L1-N voltage | ADC1 lane 6 | negative `up_r+0x60` |
| 24/28 | Utility L2-N voltage | ADC1 lane 7 | negative `up_r+0x64` |
| 26/28 | Utility L3-N voltage | ADC1 lane 8 | negative `up_r+0x68` |

The decoded calls prove stride nine, their buffer arguments, input indices,
named filter relocations and correction operands in this original ordinary
branch. Current firmware configuration still chooses branches. The audit's JSON
leaves `terminal_to_raw_scale` null and explicitly labels every terminal pairing
as inferred. It does not silently promote those names to physical channel proof.

The retained original path further establishes PSC2/PSC3 frames of eighteen
big-endian bytes, complete DMA minor-loop consumption, the twenty-frame producer
margin and a 149-frame consumer cap. Conversion flag zero consumes signed16;
flag one applies XOR 0x8000 before signed extension. Original filters, RMS and
frequency processing, calibration and later PT/CT tasks remain in the firmware.
The [raw path](Xt-P2-AC-Raw-Path.md) and
[reported measurement proof](Xt-P2-AC-Reported-Measurements.md) retain the exact
source operations and conditional paths.

The software chain is therefore substantially known. The missing link for live
engineering quantities is a fixed terminal waveform-to-raw conversion, including
input range, offset, polarity, saturation, latency and acquisition timing. The
existing RMS constants alone are not a complete frontend transfer. Inverting
the current editable calibration/PT/CT to obtain desired displayed values would
hide misconfiguration and is not an acceptable plant mapper.

A declared numerical firmware-input fixture is possible now, and earlier
controlled raw replay already produced approximately 120 V / 1000 A through
original reported-value routines. That run's separate transport/cadence gate
failed; it remains numerical consumption evidence, not accepted continuous live
sensing or physical calibration. No failed gate was relabeled in this review.

## Discrete mapping now proved for both captured applications

The permitted existing package
`artifacts/walmart-personal-test-20261005/` contains a complete P1 NAND copy.
Its SHA256 is
`acaaa98fe415ee6b3b2c6a70e79b1090bf27dc5a1b55abbcfcb9da1d04a31b99`.
This removes the earlier practical capture-access limitation without accessing
the excluded original location. It does not change the P1 bench application
2.17 versus Walmart as-left 2.15 distinction.

`scripts/emulator/xt/verification/verify-xt-contact-map.py` drives all-low,
one energized input at a time, and all-high vectors through the existing native
panel/SPI-expander path. At each snapshot it reads the original
`egxtDIStFilterSets`, discovered from that running guest's symbols. Both raw and
filtered fields must match for every input. It never writes firmware memory.

| Captured firmware | Proven input map | Expander pins in DI order | Final result |
| --- | --- | --- | --- |
| P1 2.17 bench | DI1-DI12, terminals 67-78 | bank 0: 7,6,8,0,1,2,3,4,5,9,10,11 | 14 vectors passed; repeated with final shared driver |
| P2 2.15 bench | DI1-DI12, terminals 67-78 | same bank-0 order | 25 vectors passed across all 23 inputs |
| P2 2.15 bench | DI13-DI23, terminals 141-151 | bank 2: 11,12,13,14,15,0,1,2,3,4,5 | same 25-vector run |

Native filter fields use `1 - energized` at this boundary. This does not define
the configured application alarm polarity. Individual vectors establish channel
order, which the earlier collective high/low test alone did not establish.

Reports are `p1-contact-map-second/result.json` and
`p2-contact-map-first/result.json` under the evidence directory above. Their
snapshots and per-vector records are retained. The original P1-only run is also
preserved. ROM, NAND, metadata and executable identities are checked; both NAND
seeds remain byte-identical afterward. The harness deliberately terminates its
owned emulator after readback; this is not a graceful-persistence acceptance
test. It retains the experimental expander's functional timing and establishes
no physical SPI timing parity or fleet speed gain.

This supports electrical input transport, but not connecting every Walmart
signal to the existing shadow controller. In particular, ECC DI7 is the native
device's own R08 contact loop. Correct live integration must preserve native
relay ownership, per-device identity and settings. It must not feed DI7 from
the C# controller's R08. AC, auxiliary analog and outputs remain separate paths.

## Auxiliary inputs and simulator-side source values

Publix AI2 11-/12+ is the documented fuel interface; AI3 13-/14+ receives utility
real power from SEL AO301. They are not AC frame lanes. The retained source
shows a distinct PSC0/PSC5 auxiliary acquisition family and original response
tag/channel checks. The two original receive functions' bytes were independently
found in this NAND audit. Logical AnalogManager handle 603 is still not a
physical converter channel number.

`PublixPlant.FuelMilliamps` supplies the existing modeled sender value and its
disconnection state, but its translation into the original auxiliary peripheral
is not established. `UtilityKw` is the physical quantity upstream of SEL; it
must pass through the selected SEL output conversion, not be copied into an
AC-current channel or the application's reported-kW variable. The existing
selected-export endpoint conflict remains unresolved. Aggregate plant voltage,
frequency, current and phase also need an explicit per-phase waveform contract.

For Walmart 1362 the drawing establishes that the engine controller's local
"mains" sensing comes from the generator bus. The current C# `GeneratorMains`
default utility value therefore cannot be reused as an unconditional native
terminal source. No P2 analog inference has been applied to P1.

## Related Library report and board health

Library item `libfile_81d281a79b3c8191b09192069ef0dc40`, File Service identity
`file_0000000035a881fa98c4a3d9a6f5bdfe`, is the 13 September 2026 generated report
*Investigation of Phantom Generator Voltage and Implausibly High Frequency on a
Woodward easYgen-3500XT-P2*. Its text describes an 8440-2088 **Rev H** board and
repeated 34xx/35xx/36xx components. It explicitly calls the phase association a
layout inference. Its damage diagnosis and suggested bench procedures are not
new observations or authorization to perform those procedures.

The complete report text was read. Its underlying photo pixels were **not**
available through the attempted supported routes: materialization used the
current Library helper but failed when Windows Python lacked `os.setxattr`.
The requested destination file did not exist afterward. Library page-image
access reported zero pages/no rendered images, and searches did not resolve a
separate copy of the named annotated photograph. No raw download workaround or
guessed photo URL was used.

The inspected capture/boot descriptors identify P2 firmware and ROM identities
but do not establish a matching physical Rev H label/serial. A selected settings
filename suffix is not proof of the captured board revision. Thus the photo
report cannot yet supply fitted component identity, ADC boundary or fixed
scaling for this capture. It supplies no P1 board evidence. Given Jacob's report
of damaged retained units with unspecified unit/channel, no physical nonresponse
has been used to reject a mapping.

## Next implementation steps and limits

1. Use the now-proved P1/P2 electrical maps in per-device input owners. For
   Walmart first prove the P1 native relay-to-contact path for R08 and select the
   correct application/settings identity; retain unresolved circuits explicitly.
2. Trace each selected AC range and calibration-origin branch to establish a
   fixed nominal software frontend contract. Validate nonzero samples through
   the original peripheral/DMA/filter path and demonstrate that incorrect PT/CT
   settings still produce their original incorrect readings. Keep physical
   equivalence a separate claim.
3. Resolve auxiliary descriptor/handle/response ownership and the selected SEL
   conversion conflict independently; fuel and utility kW must use that path.
4. Compose the accepted input/clock/output transport with complete timing and
   lifecycle checks before using it as a continuous live plant loop. Existing
   cadence, persistence and two-device performance limitations still apply.

Qwen was used for a focused static review. Its reply ended at the token limit
and was retained as partial advice, not authority. Its broad warnings were
checked against the original source: for example, retained evidence already
traces later PT/CT operations, so that is not an entirely unknown stage. Strata
confirmed `loaded: false` and no Qwen/llama process after unloading, **before**
all auditor and native tests. No shipping runtime, controller timing, settings,
contact transition logic or persistence implementation changed in this slice.

## Later follow-through: calendar and Library evidence

The subsequent [calendar checkpoint work](Xt-Calendar-Checkpoint-2026-11-16.md) implements and verifies combined native NAND/RTC retention, including original P1/P2 Toolkit clock writes. It also records three substantive Qwen calls, the adopted codec and independent corrections, and actual model unload before tests. This supersedes the earlier persistence blocker for the specifically tested clean-stop/save/restart sequences; it does not resolve the analog or output boundaries above.

The cited Library report `libfile_81d281a79b3c8191b09192069ef0dc40`, *Investigation of Phantom Generator Voltage and Implausibly High Frequency on a Woodward easYgen-3500XT-P2*, was read again. It identifies the photographed unit as 8440-2088 revision H, but explicitly calls the 34xx/35xx/36xx phase assignments layout inferences. It does not establish converter identity, conversion boundary or scaling. The report's embedded annotated-image reference is a prior sandbox path, not a verified local photo or reusable Library photo identifier.

The current [Library skill](skill://plugin_connector_1p_1b8ff8edfc1481918b252c8277e23125/library/SKILL.md) and its resolved-reference materialization instructions were followed with a fresh pair of helpers and an authorized `prepare_materialize` response. The helper failed on this Windows executor while applying required identity metadata: `AttributeError: module 'os' has no attribute 'setxattr'`. The required flow says, “If the helper is unavailable, stop rather than producing a local file without its Library metadata.” No replacement raw download, invented URL or untracked file was used, and no new photo-pixel inspection is claimed. The failure is a transfer compatibility problem, not an approval denial. The current attempt is retained under `tmp/library-rtc-20261116`.

Consequently this report adds no proven internal lane-to-terminal mapping, no healthy-unit response, and no license to apply P2 revision-H layout to P1. The retained units' unspecified analog faults remain a reason not to treat a physical nonresponse as mapping evidence. No new bench work was performed.
