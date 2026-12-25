# Publix P2 plant integration

29 September 2026. First target selected by Jacob: Publix P2. This record starts
the hardware-interface investigation and experimental contact connection; it does
not claim completed plant control.

The partial later-document review in `Publix-Later-Commissioning-Evidence.md`
records additional analog/bias, terminal and fault-test evidence plus an unresolved
99/120-second mains-fail timer conflict. Embedded annotations remain to be reviewed.
No site setting, protection pickup or transfer timer was changed by that review.

## Default Bench ROM and automatic site-pack bundle

Publix P2 now selects Bench ROM by default. Loading the site window starts the
captured firmware; switching the checkbox off or closing the window stops it.
Changing site configuration stops the previous firmware instance before opening
the replacement. Windows created only for inspection do not start a controller
until loaded.

`scripts/emulator/build/build-pack.ps1` invokes `scripts/emulator/build/bundle-publix-firmware.ps1` on every
Publix build, including normal and compile-only builds. The sealed
`packs/publix-new-switchgear.pspack` contains `firmware/p2/` with:

- Complete revision-4 NAND page image, compressed for storage, containing the
  original OS 1.10-5, P2 application 2.15-0/53419 and captured bench settings.
- NAND metadata and the matching P2 boot ROM.
- Native Windows QEMU executable and every DLL in its runtime manifest.
- Runtime licenses and distributed source, retained inside the pack.
- A bundle manifest with paths, original lengths and SHA-256 hashes.

The build verifies the known NAND and metadata hashes and the packaged runtime
hashes. It builds/packages the native runtime automatically when missing or
older than the native source. Missing captures or mismatched identities fail the
build rather than producing a partial pack. The current pack is approximately
199 MiB; there is no separate firmware distribution folder to assemble manually.
The original capture is still required on the build machine.

`src/XtFirmwareBundle.cs` verifies and extracts operational files into a
manifest-addressed cache under `%LOCALAPPDATA%/PowerSecure/PS-Site-Simulator/firmware`.
It decompresses the NAND there without editing the capture, verifies length and
hash before installing each file, and repairs missing or damaged cache files on
the next application launch. Temporary extraction filenames are short to avoid
Windows path limits. Licenses and source stay inside the site pack. Publix P2
starts exclusively from this bundle and does not search ancestor research
folders. The simulator executable, configuration and site packs are sufficient
to boot the copied build.

`scripts/emulator/tests/test-publix-firmware-bundle.ps1` passed with only the copied executable,
configuration and Publix pack, a fresh local cache, and system-only PATH. It
checks the default selection, guest advancement beyond 15 s, a live framebuffer,
runtime location in that cache, absence of research-directory arguments and
shutdown with the site window. This check is included in `scripts/build.ps1 -Full`.
Bundling does not change the captured bench settings or establish completed
firmware control of the physical plant; the remaining connections below still
apply.

## Contact connection implemented

The P2 Bench ROM view now sends electrical contact states through its existing
panel socket into emulated SPI expanders. The original OS, application, ReadIO
routine and input filters execute unchanged. No application variables are patched
and no C# alarm state is copied into guest memory. The host polls contacts at
100 ms; this is not yet the common instructor/electrical clock.

REV5 E211/E212 binds DI01–DI13, DI19 and DI22 to the existing physical E-stop,
selectors, auxiliary B contacts, utility-start contact, local service-disconnect
contact, breaker bell-alarm contacts, protective-relay trip, genset fault and
rupture-basin inputs. The E-stop and revised local disconnect circuits are
energized when healthy. Auxiliary B comes from the modeled auxiliary contact,
not a second calculation of breaker position. DI14–DI18, DI20–DI21 and DI23
remain unresolved: relay health, DC supply, charger, TVSS, physical 86R contact,
remote service disconnect, spare and the separate onboard generator breaker
are not independently modeled. Software Lockout is not substituted for 86R.

`native/qemu/xt-gpioexp.h` implements the recovered 0x4E/0x4F 32-bit register
framing, direction, polarity and output latch behavior. This is an experimental
MCP23S17-compatible model; the fitted component has not been independently
confirmed. Its register semantics follow Microchip DS20001952C, not inferred
site configuration. Unknown input pins retain the explicitly disclosed idle-high
placeholder. Interrupt behavior and physical bus timing remain unvalidated.

The previous provisional 100 µs SPI burst delay allowed the driver to reconfigure
the shared bus before queued transfers completed. With that delay, recurring
reads did not reach every expander. The contact option captures GPIO selection
and SPI configuration with queued bytes and completes transfers without an
added delay. Immediate completion is a functional prototype, not measured board
timing. The option is enabled only for the P2 plant contact provider; the P1
Bench ROM path retains its previous behavior.

`tests/test_xt_p2_contacts.py` boots the hash-checked original P2 NAND, drives all
23 input pins energized and de-energized through the socket, waits for recurring
reads on both input expanders and reads back the original application's
`egxtDIStFilterSets`. Every raw and filtered input followed both vectors. The
test locates that object through the running VxWorks symbol table; allocation
addresses differ between boots. This establishes the guest input path and scan
order, not whole-controller or physical-controller parity. The standalone C
test checks framing, pin selection, polarity, direction and output latch behavior.

The normal build passed Publix/EGCP-2 verification, UI verification and clock
verification. The complete regression invocation passed its 25 parallel
suites, then failed in the existing Publix Toolkit lifecycle test: its `ShowHome`
reflection call targets a method removed by the current chrome changes. This
contact change does not restore that obsolete home-page API. Full regression
is therefore not claimed passed.

## Supplied drawing verification

The supplied 208 V and 480 V REV5 PDFs were checked visually at E211/E212;
208 V E213 was also checked visually for analog and MPU terminal polarity.
The source files are Jacob's Downloads copies:

- `[SG-EE]-PUBLIX-208V REV5.pdf`, 34 pages, SHA-256
  `4b95d32db83d0c7a6a51778aa558ce0fd55e642451f6b3a79730f4b6f81c677a`.
- `[SG-EE]-PUBLIX-480V REV5.pdf`, 34 pages, SHA-256
  `0f39267e218397cb492ea8275a2506fb4acc76d7c345b32dc77e1b8cb535a5e1`.
- `PUBLIX 2022 COMMUNICATIONS.pdf`, two pages, SHA-256
  `288535a65314007fbc4803e93925680c163165168fd880611b1cb08543b7fae0`.

The communications sheet is dated 30 June 2022 and explicitly shows a Volvo
ECM connected by CAN to WW01. The later REV5 CAT circuits show hardwired start,
speed/voltage bias, fuel and MPU connections. The older Volvo diagram does not
override this CAT configuration. No site-folder later-note override is claimed.

## Remaining required connections

Utility, bus and generator voltage/current sampling; ADC channel routing,
calibration and CT/PT polarity; MPU pulse conversion; fuel/main-kW analog
signals; firmware relay and bias outputs back into physical equipment; imported
site settings inside the guest; site Ethernet endpoints and instructor-clock
integration are still required. The captured NAND still starts with bench
settings. The existing C# sequencer still owns physical engine/breaker commands.
Do not call this firmware-controlled plant operation until those paths are
connected and sole command ownership is transferred with sequence validation.

## Control ownership

The intended loop is physical plant → site wiring → controller peripherals →
captured OS/application/settings → controller outputs → site wiring → physical
plant. The application owns metering, alarms, protection, start/stop, synchronizing,
breaker commands and bias commands. The simulator owns electrical sources, load,
engine and alternator response, relay contacts, breaker motion and the surrounding
equipment. A firmware-controlled device must have one command owner. Its existing
C# sequencer cannot continue issuing commands alongside firmware commands.

The site CD set and later-dated site corrections remain the acceptance authority.
A mismatch between a captured bench configuration and the CD set is a configuration
or integration problem to investigate, not permission to reproduce the bench
configuration as the installed site. Existing C# tests alone cannot establish
physical-controller parity.

## Evidence inspected

- Captured P2 application: `secure/artifacts/xt-research/8440-2088-p2-ftp-20260927/files/HD1/Woodward/Applications/EG3500XTP2.out`,
  SHA-256 `baff2fe04b8cf173ea73259c9486389ad08e5d5e05ef3d15af87f25bf4994f13`.
  Application 2.15-0/53419; OS 1.10-5. The real-firmware view starts the captured
  **bench settings**, not the selected Publix plant profile.
- Completed revision-4 P2 NAND: `secure/artifacts/xt-research/full-nand-r4/p2/capture-20260928-114608`.
  Page-image and metadata hashes are checked by `scripts/emulator/xt/trace-xt-plant-io.py`
  before running. Existing clock, ECC, SPI and external-input assumptions remain
  experimental.
- Drawing text: `data/publix/reference-text/[SG-EE]-PUBLIX-480V REV5.txt`, D08,
  E209, E211, E212 and E213; and the matching 208 V REV5 text. The 480 V drawing
  lists 23 March 2023 SDS contact changes and 27 November 2023 fuse/fitment changes.
  Files in the site folder share a 12 September 2026 import timestamp. That
  timestamp does not establish their engineering revision order. This is a
  preliminary terminal inventory; a complete later-document review and graphical
  drawing check remain required before a wiring binding is accepted. No CD-set
  override is claimed or implemented by this change.
- Existing host: `src/XtFirmwarePanel.cs`. Display/keypad and instructor pause
  connect to QEMU. Plant sensing, plant outputs, instructor speed/advance/reset
  and the plant clock do not. Toolkit Ethernet forwarding reaches the captured
  controller separately from `XtToolkitLiveBridge`'s C# runtime.

## Terminal inventory from the drawing text

These are terminal labels, not an inferred expander-pin or ADC-channel map.

| Circuit | P2 terminal evidence | Required physical connection |
| --- | --- | --- |
| Utility, busbar and generator voltage | Separate L1/L2/L3/N sensing groups, E201–E203 | Three-phase source waveforms through the documented wiring and fuses |
| Generator/current sensing | CT wiring in AC three-lines | Recover the CT connections, ratio, polarity and controller sample-channel mapping before generating ADC values |
| Main kW sensing | AI03, terminals 13/14; SEL700-GT AO:301 C09/C10, E213 | SEL analog output → wiring → P2 analog input; conversion follows the actual relay/controller settings |
| Fuel sensing | AI02, terminals 11/12; fuel sender return, E213 | Sender and circuit state through the configured analog-input mode |
| Speed bias | AO01, terminals 16/17, E213 | Firmware DAC/output stage → CAT speed-bias circuit → engine response |
| Voltage bias | AO02, terminals 19/20, E213 | Firmware DAC/output stage → voltage-bias circuit → alternator response |
| Speed pickup | MPU terminals 79/80, D08 | Pickup pulses, with the configured conversion; no assumed tooth count |
| Main/generator feedback | DI07 terminal 73 / DI08 terminal 74, E211 | Actual auxiliary B contacts, including contact/circuit faults |
| Selectors and start | DI02 Off, DI03 Engine Run, DI04 Online, DI05 Load Follow, DI06 Isolate, DI09 Utility Start, E211 | Physical switch/contact combinations rather than writes into controller mode variables |
| Stop and external trips | DI01 E-stop; DI10 SDS; DI13 protective-relay trip; DI18 lockout; DI19 engine fault; DI20 remote SDS; DI22 rupture basin, E211/E212 | Documented energized/de-energized circuits; recover polarity before binding |
| Engine run/start | R04 terminal 45, E209 | Controller relay → CR1 → hardwired CAT start circuit |
| Generator breaker | R06 terminals 49/50 close; R07 51/52 trip, E209 | CR2/CR3 → breaker coils → travel → auxiliary feedback |
| Main breaker | R08 terminals 53/54 close; R09 55/56 trip, E209 | CR4/CR5 and documented interlocks → breaker coils → auxiliary feedback |

Publix CAT remains hardwired. Do not add a J1939 connection just because the
captured application initializes a CAN controller. Do not add a Comms page.
CAN/Ethernet equipment and endpoints must come from the site's communications
drawing and matching configuration, not the bench's transmitted identifiers.

## Interface evidence collected in code

`scripts/emulator/xt/trace-xt-plant-io.py --output <report.json>` runs the known P2 capture
for a bounded guest-time budget and extracts the original application's interface
symbols, data initializers, hashes and relocation references. It requires neither
disassembly dependencies nor firmware edits. Runtime addresses are not inferred
from unrelocated ELF offsets. Stored data that contain relocations are not treated
as resolved function pointers. Common/BSS symbols are explicitly unavailable as
captured initializers.

The machine's opt-in `research-spi-profile=on` observes SPI exchanges independently
of `io-log`. It records port, transfer width, transmitted word, effective SICR,
raw GPIO output registers/direction registers, count and first/last **guest
milliseconds**. The effective SICR is the existing transfer model's configuration
after its provisional EOF-bit clearing; this is not an observed hardware register
capture. GPIO records are modeled output state, not measured external input levels.
Responses remain the existing placeholder. Up to 512 distinct signatures are
retained; transfers for additional signatures are counted explicitly as unrecorded.
Existing retained signatures continue to count after that limit. The profile is
printed on a diagnostic stop, not on forced process termination.

Saved 30 s report: `artifacts/xt-research/qemu/p2-plant-io-profile.json`.
It records 83 interface symbols and 34,483 transfers in 503 signatures (447 on
PSC5, 56 on PSC0), with zero unrecorded transfers. The earlier run recorded 34,540
transfers in 451 signatures. Signature counts are observations of each run, not
an established repeatable controller trace. The guest reached its diagnostic
budget, serviced the watchdog 4,346 times and reported `controller_boot_complete=false`.
This flag does not turn screen activity into a physical-operation validation.

Original interface names establish useful leads:

- `Device_GPIOEXP_1` through `_6`, `frameGPIOEXP`,
  `Device_GPIOEXP_ReadIOPorts`, `Device_GPIOEXP_RewriteIOPorts`,
  `PgxSpiGPIOExp_*_CfgSpi`, and `egxtFilterDigitalInput` for discrete handling.
- `PgxSpiAO_*_CfgSpi`, `Cmd_WriteDAC_*`, `inConfig_DAC7551` for output handling.
- `PgxSpiAI_*_CfgSpi`, `DEVICE_AI_PrepareSpiConfig` for analog inputs.
- `init_AC_SPI_DMA`, `DMA_RX_AC_ADC1/2`, `AC_SPIConfig*`,
  `Read_sequence_AC_ADC*`, and `AC_Filter_and_Correct_ADC` for AC sampling.

The repeated `0x4E1280AC` writes and `0x4F120000` reads occur with several GPIO
selection states. This establishes transaction patterns only. It does not prove
which controller terminal each returned bit represents. AC driver symbols mention
ADS816x; firmware also contains alternate sampling sequences. A symbol name alone
does not identify the converter fitted to this captured board.

## Remaining work before firmware can own the plant

1. Resolve terminal → board device/pin/channel mappings from original driver
   configuration, calibration data and authoritative traces. Implement selected
   peripherals with register, chip-select, transfer and unavailable-input semantics.
   Do not substitute computed kW/voltage directly into application variables.
2. Establish the fitted AC sampling path, sample timing, DMA routing and conversion
   scale. Feed phase-resolved voltage/current and pickup signals into that path so
   the original metering and protection code receives its own measurements.
3. Apply and read back the selected Publix as-left settings through the guest's
   actual supported settings interface. Prove firmware/application/service-definition
   identity and reboot persistence in a private working image. Loading a file into
   the C# panel or shadow runtime does not configure QEMU.
4. Connect firmware relay and analog outputs through the documented external
   circuits, with breaker travel and feedback returning through input terminals.
   Disable the corresponding C# command ownership only after this loop works.
5. Synchronize firmware and plant advancement, including pause, speed, reset and
   one-cycle forward stepping. The current separate guest clock cannot support
   deterministic closed-loop operation merely by copying display timestamps.
6. Add only the installed communications endpoints, then verify actual packet
   reception, transmission and path failures. CAN currently models repeated No-ACK
   attempts; received frames, filters and shared-bus arbitration remain unresolved.
7. Validate utility loss/recovery, changing load, start failure, breaker failure,
   auxiliary-contact faults, sensing-path faults and setting changes against the
   CD sequence and controller traces. Protection/transfer/controller ownership
   changes require `scripts/build.ps1 -Full` and Jacob's internal-release retest.

## Verification of this change

The native QEMU build and standalone PSC tests passed. The new native test runs
the same P2 boot image with profiling off/on under instruction-counted time and
compares the complete `XT_STOP` result. It also checks profile structure and
completeness. Four targeted native checks passed: the profile comparison, package
hashes, machine availability and register access through the QEMU bus. Profile
overflow accounting is implemented but was not exercised in those checks. The
packaged executable/DLL hashes match the runtime manifest.
The P1 boot package was missing locally; it was regenerated from its original
double-read capture and matched the previously recorded package hash
`d12fc950f5fc0127b60a7658cfb486949a3ad70922ebf8cee1846a7b4f7e6f7d`
before completing packaging. No protection, transfer, settings, version or parity
score changes were made by this investigation. Existing uncommitted work was
preserved. No commit was made.

The subsequent optimized native runtime passed all twelve native firmware checks
and the original-application P2 contact-filter test. The full build now passes,
including copied-pack startup, UI/clock and Toolkit lifecycle verification. The
lifecycle test follows the current listener-stop method after the shared chrome
removed its former home method. This supersedes the earlier build limitation;
it does not resolve the sensing, output, settings or clock gaps above. See
[XT runtime capacity and sensing investigation](Xt-Runtime-Capacity.md) for the
measured twelve-device shortfall, retained compiler improvement and driver evidence.
