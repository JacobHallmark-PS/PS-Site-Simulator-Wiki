# G30 CPU research

Status: hardware identification only. This record does not establish original-firmware execution or change protection, synchronization, breaker, or transfer behavior.

## Authority and scope

The Publix Old site evidence remains authoritative for installed behavior. The as-tested I/O report identifies a 9E CPU, and `Publix 1602 G30.xml` identifies firmware 5.90 and the installed order code. The photographs in `artifacts/G30 research/CPU` show a representative GE Multilin 9E CPU assembly; they do not by themselves establish that the photographed serial-numbered assembly is the one installed at Publix 1602.

The processor datasheet defines generic MPC860 behavior only. It does not define the G30 memory map, GE boot sequence, application scheduling, peripheral addresses, protection equations, board wiring, or site configuration. Those remain governed by site evidence and G30 documentation in the repository.

## Observed hardware

The 29 September 2026 photographs visibly establish:

- Main board silk: `UR900 64MHz CPU BOARD`, assembly drawing `842503`, P/N `12A0-0082-A3`.
- Processor marking: `MPC860PCZQ66D4` at U3. The supplied Freescale hardware specification lists this as a 66 MHz-rated, extended-temperature MPC860 PCZ package. The board silk says 64 MHz; actual fitted clock operation has not been measured.
- Separate labeled devices `Boot C 3.01` and `18A0-0197-A6`. Their underlying part numbers, contents, widths, capacities, and roles have not been established because the labels obscure the packages.
- Two large memory devices at U20 and U22 and several other parallel-bus devices are visible, but their complete markings are not reliably legible in the current photographs. Their technology and capacity remain unresolved.
- A coin cell and associated circuitry are visible. The retained state powered by it has not been established.
- An attached `GE MULTILIN IRIG-B DAUGHTER BOARD`, P/N `12A0-0073-A4`, assembly no. `827569`, is visible. Its connector and board presence do not establish the G30 firmware's time-synchronization behavior or the installed site's IRIG-B wiring.
- The main board exposes an Ethernet-style modular connector and unpopulated/header locations. Connector appearance alone is not a protocol, debug-port, or board-map identification.

No positive evidence of NAND flash is present in this set. The MPC860 hardware specification documents a boot chip-select and interfaces for DRAM, SRAM, EPROM, and Flash EPROM. That does not prove which storage devices GE fitted, and it does not rule out storage that is hidden, obscured, or located elsewhere in the relay.

## Processor facts relevant to research

The supplied MPC860 Family Hardware Specifications, Rev. 7, establishes a single-issue 32-bit PowerPC core, instruction and data MMUs/caches, an eight-bank memory controller, a reset-time boot chip-select, reset/watchdog/timer facilities, IEEE 1149.1 JTAG, and communications peripherals. It is a hardware specification rather than the full MPC860 user manual.

These facts make PowerPC firmware inspection technically plausible if an authentic G30 firmware image is obtained. They do not supply the GE board-support package, reset configuration, chip-select map, interrupt map, programmable-logic behavior, peripheral wiring, NVRAM format, or boot-ROM services needed to boot the original application faithfully.

## EnerVista firmware library

`C:/EnerVistaDoc/software/g30` contains Universal Relay firmware archives from 5.49 through 8.80 and the corresponding GE release-note library. No `urfw590`, `A09ma590`, or other exact 5.90 payload was found under `C:/EnerVistaDoc` on 29 September 2026.

The closest available image to the installed Publix 5.90 firmware is `urfw592.zip`:

- Archive SHA-256: `F264A49D724E5C0C79C191BD49B700948B402C81AAEC1038A1A706212627A881`.
- Sole entry: `A09ma592.000`, 3,361,926 bytes, SHA-256 `4F6812CAF6DD373B6889D252CDDB538B9D2709A4765BC864E5EE9BB55890ECF3`.
- The image begins with a 2012 General Electric copyright and `Universal Relay` identification. Its first executable-looking block contains instruction-aligned byte patterns consistent with big-endian PowerPC code, but this has not yet been established by a reproducible disassembly or linked to a verified board address.
- Embedded strings include `\bootrom\bootrom.vxworks`, `Modbus File Transfer`, front-panel resources, Ethernet resources, and ThreadX Blackfin BF53x identification for process-card code. This establishes a multi-component Universal Relay update image; it does not establish that the package contains every boot device or enough board state to boot the G30 independently.
- Three GIF89 resources are embedded near the end of the image. No ELF, PE, ZIP, gzip, bzip2, xz, PNG, or JPEG signature was positively identified at a validated container boundary. Incidental byte matches are not treated as embedded executables.

The adjacent archives demonstrate two distribution forms. `urfw592.zip` directly contains the `.000` image. `urfw584.zip` and `urfw609.zip` contain an `.SFD` file that is itself a ZIP containing the corresponding `.000` image and a 256-byte `.VRC` record. The role and verification algorithm of `.VRC` remain unresolved.

### Release-note constraints

GE publication GER-4467 rev. 2 states that 5.92 applies to the G30, supports UR hardware revision 4.00 and higher, and requires EnerVista UR Setup 5.9x or higher. It also contains the preceding 5.90 and 5.91 release details. Those notes are version evidence, not permission to substitute the 5.92 binary for the site's recorded 5.90 firmware.

The following 5.90 facts affect the Publix evidence review:

- Firmware 5.91 corrected a 5.90-only daylight-saving-time issue: generating dozens of events within one protection pass could lengthen the pass, create discrepancies between internal and communications timestamps, and allow protection/control elements to operate outside specification. The Publix 5.90 export has `DST Function = Enabled`. The current simulator has no evidence-backed event-load threshold or firmware pass scheduler, so this condition remains recorded rather than approximated.
- Firmware 5.90 introduced thermal overload elements, but both thermal elements are disabled in the Publix export.
- The 5.90 breaker/switch changes do not drive the site model because all exported breaker and switch elements are disabled. Physical 52-M and 52-G behavior continues to come from the CD set, G30 FlexLogic, auxiliary contacts, and bulletin fuses.
- The 5.90 phase-to-phase V/Hz enhancement does not drive the site model because both exported Volts per Hertz elements are disabled and configured for phase-to-ground voltage.
- The 5.90 IEEE Very Inverse correction concerns pickup values below 0.1 pu. Both active Publix PHASE TOC1 elements use 1.000 pu pickup, so that documented defect boundary does not apply to them.
- The release notes also document real-time-clock/DST power-cycle handling, contact-output Test Mode behavior, communications changes, and event/oscillography additions. These are useful future parity targets but do not change the currently implemented site trip path without additional site or trace evidence.

## Simulator impact

The existing G30 behavioral model remains the correct implementation path unless stronger evidence changes it. It is currently grounded in the site XML, the as-tested I/O report, the front-panel report, the 5.9x manual, and the later G60 conversion bulletin where that bulletin documents physical retrofit evidence.

CPU and firmware research can later improve or validate:

- power-up, self-test, watchdog, and relay-fail behavior;
- event and alarm ordering and timestamp resolution;
- front-panel navigation and display refresh behavior;
- Modbus and EnerVista communication behavior;
- FlexLogic evaluation order, setting-group transitions, timer reset semantics, and protection edge cases;
- persistent-setting storage and reset/default behavior.

It must not be used to invent missing site wiring, protection pickups, breaker travel, PLC ladder behavior, or transfer sequencing.

## Highest-value next evidence

1. An exact 5.90 G30/UR firmware package, if one can be located, preserved exactly as obtained with its installer, release notes, filename, and version metadata. The adjacent 5.92 image is useful comparative evidence but is not a substitute.
2. Straight-on, in-focus photographs of both sides of the main board with the IRIG-B daughter board removed, plus close-ups of every large memory/program device, oscillator, programmable-logic device, and header. Preserve labels in a separate photograph before moving or removing anything.
3. A cold-start video showing the complete display/LED sequence and timing, followed by the firmware and order-code screens.
4. EnerVista communication captures, event records, oscillography, and controlled pickup/reset timing traces tied to known settings and input waveforms.
5. If a non-destructive service method becomes available, boot/program-memory captures and the reset/configuration state. A NAND dump should not be assumed to be the relevant capture format for this board.

## File integrity

SHA-256 hashes recorded 29 September 2026:

| File | SHA-256 |
| --- | --- |
| `9E Board Wide Shot 2.jpg` | `E927667DDDE91A19D67423960E3ADFB6B252599B3B179D5133F36342D4205F2C` |
| `9E Board Wide Shot.jpg` | `5C2F4F12499275AAA2CB93B67093393535F606775591B1FF1D34168D54D0B995` |
| `G30 9E CPU Board Labels.jpg` | `0758371AFC68EB8C0984988EDEEE82D84D2AE7E0AB2FFF8DA65BCDE1DD92F72C` |
| `MCP860PCZQ66D4 Chip.jpg` | `027DAE64BFBE1F0A5B78A4E11F4895D32DBC3D24F34500BF05BF37B289DBD942` |
| `MPC860.PDF` | `3658EC5C96CF8CDEE56C06429FEBCCD8B775BFEC4F245F4517775521CDEF22D9` |
