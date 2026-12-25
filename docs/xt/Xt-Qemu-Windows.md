# Native Windows XT research machine

27 September 2026. Experimental hardware model; controller boot remains incomplete.

## Run

The self-contained output is `artifacts/xt-research/qemu/windows-portable`.
Run `Start-Publix.cmd` (P2) or `Start-Walmart.cmd` (P1). Keep the folder's DLLs
and `images` directory with the executable. Windows x64 and its built-in Windows
PowerShell are sufficient. Docker, WSL, Python, MSYS2 and a separately installed
QEMU are not runtime dependencies. The package can be moved to another directory.

For the user-authorized provisional hardware assumptions, run
`Start-Experimental-Publix.cmd` or `Start-Experimental-Walmart.cmd`.
From the portable folder, the Publix launcher uses the completed revision 4
capture at `secure/artifacts/xt-research/full-nand-r4/p2/capture-20260928-114608` when
both the pages file and `metadata.bin` are present. It does not apply the
revision-2 tag conversion. The Walmart launcher uses
the completed revision 3 capture at
`secure/artifacts/xt-research/full-nand-r3/p1/capture-20260928-070558` on the same
condition. Either selection raises the virtual budget to 180 seconds.
`Start-Xt.ps1` without `-Experimental` stays on the packaged 2368-page image
and stops at the unresolved timebase. Alternatively run
`Start-Xt.ps1 -Controller p2 -Experimental` or `-Controller p1 -Experimental`.
The ordinary launchers remain strict. The diagnostic budget defaults to 20 seconds
of virtual time; it is a research limit, not a simulated controller watchdog.

The launcher checks captured ROM and NAND size and SHA-256 before execution. The
machine prints an `XT_STOP` JSON record and exits with code 3 at an unsupported
access. This is a diagnostic boundary, not successful boot. The launcher explains
that exit code. Use the executable directly when an automation needs that code.

## Current result and limits

Both ROMs execute from `0x01000100` on QEMU's e300c4 CPU. Decoding the early
NAND loader's four-page, eight-byte interleave (RM section 23.8.3, figure 23-25)
establishes a cold-path handoff of r1=`0x30007FA0`, r2=2 and LR=`0x30000A24`.
The critical instructions match across all four redundant copies in both captures.
`xt_nand_boot.py` records the decoded copy hashes and validates those instructions.
This corrects the inherited stack seed without enlarging the documented 32 KB SRAM.
The loader is statically decoded, not yet executed from processor reset; complete
handoff state and NAND BCH correction remain unverified. One noncritical P1 byte
differs between decoded copies; the decoder preserves it rather than correcting it.

Strict mode now stops at the ROM's timebase enable at `0x80000104`, PC
`0x010001A4`, because the controller's clock configuration was not captured.

Experimental mode passes that point and the original PSC5 receive-count wait.
Both ROMs read captured NAND pages 64-66 through the native controller and its
interrupt, copy their own boot line to `0x4200`, perform PSC5 and PSC0 transfers,
initialize more board hardware, and run their autoboot countdown. The packaged
2368-page image ends with a firmware-requested hard reset (`0x80000E1C`, value 2).
Boot-print debugger tracing of that image observes a failed boot-file open, errno 2,
followed by the ROM's load-failure message. This is boot-ROM execution; the captured
kernel, application and settings are not running. The panel and parity scores are unchanged.

The completed P2 capture `secure/artifacts/xt-research/full-nand-r2/p2/capture-20260927-201442`
supplies 262144 pages (`full-nand.pages2112.bin`, SHA-256
`e24f479ca4b585910e26291d5f6eadc8439cbaff6c19506491d52aa94f69357a`) and the 64-byte
`metadata.bin`. Experimental mode with `nand-image` and `nand-metadata` serves those
pages. Command `0x90` returns the captured NFC status words `0x2CDC9095` and
`0x560000E0`. RCWL `0x07040000` and SCFR2 `0x808` match the existing clock registers;
the 200/400/50 MHz figures remain a decode. Live SCFR1 `0x0180107B` and SPCR
`0x00400010` are recorded from the running OS and stay out of the reset model
(reset SCFR1 remains `0x0180100C`, reset SPCR remains `0x10`).

The first full-capture run performed 8218 NAND page reads, covering pages 0 through
259713, with 8141 of those reads at or above filesystem page `0x940`. It then wrote FLASH_CMD2
`0x604EC001` at PC `0x010B6B2C`: command byte `0x60` and code `0x4EC0`, the MPC5125
block-erase sequence, with row `259712` (`0x3F680`, the first page of block `0xFDA`).
That row sits in the recorded `/Backup` window (disk 2, dosFs), which begins at page
`53568`. Its first page begins with the captured marker `dBBM5.00`. A block-aligned
erase returns `0xFF` for later guest reads of that block. The ROM then issues command
byte `0x70` and code `0x4808` (Read Status) and keeps the low byte of NFC `0x3F1C`
only when that byte masked with `0x41` equals `0x40`. The capture does not contain
this status byte, so the model returns `0x40` and labels it. The ROM next writes the
NFC buffer, beginning `dBBM`, and programs page 259712 with command byte `0x80`,
confirm `0x10` and code `0x7FC0`. That program stays in guest memory. The capture
file is unchanged, and BCH is not recomputed. That run then continued to the
ROM's load-failure path (`Can't load boot file!!`) and `guest-requested-reset`
at PC `0x01004124`, with `nand_reads` 8273, `nand_erases` 1 and `nand_programs` 1.
Page reads are counted in `XT_STOP` rather than printed one line each.
`controller_boot_complete` was false. A completed open of `/OS/System/vxWorks` was
not shown on that run.

The boot ROM calls `usrFlashFXDeviceInit62("/OS", 0, 0, 0, 0x5000, 0, 3, 0)`
at `0x01002ABC` immediately before loading the boot file. A debugger breakpoint at
the return instruction `0x01002AC0` recorded r3=`0xFFFFFFFF` (-1) on the first
full-NAND run. The HRFS volume initialization therefore failed before the later ios open at
`0x0114F7E8` can resolve `System/vxWorks` through an initialized `/OS` device. The
downstream errno cell still contains 2; the ios missing-device path does not write
that value, so errno 2 does not further localize the mount failure. The trace is
`artifacts/xt-research/qemu/p2-full-nand-mount-trace.json`. Two causes remain
unresolved: the placeholder ECC status does not execute BCH and
`ecc_representation_verified` remains false; the guest also erased the captured
`dBBM5.00` block and saw its other 63 pages as `0xFF` before rewriting only the
first page.

The failure was then localized without substituting a mount or file result.
`FlashFXDiskCreate` created its disk object, but media creation returned
`0x10203084`; all media-tag probes returned `0x1020E003`. The revision-2 capture
helper read every page with ECC mode 7, while the captured filesystem path uses
mode 6 (`FLASH_CONFIG` `0x47ADA612`). At filesystem page `0x940`, the capture has
tag bytes `1D B7` at page offsets 2052-2053, while the unmodified FlashFX code
requires `E2 48`, their exact bitwise inverse. `DecodeTagHwEcc` copies those two
bytes directly. This establishes a representation conversion at that boundary;
it does not establish general BCH correction.

The explicit `captured-ecc-mode7` property now inverts only offsets 2052-2053
when a captured page at or above `0x940` is served under that exact mode-6
configuration. It does not change main data, erased pages, guest-written overlays
or the capture file. The default full-P2 launcher enables the property only for
the known revision-2 capture. The completed P1 revision 3 image already stores
`E2 48` at page `0x940` offsets 2052-2053, so its launcher does not enable the
conversion. With the P2 conversion the ROM mounts `/OS` with r3=0,
the open at `0x0112B5B8` returns file descriptor 5, prints `Starting at 0x200000`,
and reaches the kernel entry at `0x00200000`. The later run reaches 172755 NAND
reads, one erase and eight programs before a subsequent kernel-path reset. Entry
alone did not prove a valid load. A debugger comparison at entry found
`00 69 32 64` at `0x0053A8B8`, where the authenticated FTP ELF contains
`94 21 FF F0`; the RAM bytes instead occur at ELF offset `0x22C8C0`. QEMU rejects
that word, the kernel enters its program-exception path at vector `0x700`, and its
fatal reboot path returns to the ROM reset routine. The mount and open are fixed,
but the revision-2 capture has not produced an intact `/vxWorks` image. Its
non-atomic acquisition and assumed-zero ECC status do not establish whether the
cause is an uncorrected page, a stale FlashFX page, or both. Substituting the FTP
file into RAM would hide that unresolved storage behavior, so the next evidence
required is a fresh revision-3 capture through the original mode-6 filesystem ECC
reader. Evidence is `artifacts/xt-research/qemu/p2-full-nand-after-tag-conversion.json`,
`p2-kernel-loaded-memory.json`, `p2-kernel-memory-samples.json`, and
`p2-qemu-interrupts.log`.

Explicit experimental assumptions, enabled only by the named machine properties:

- `experimental-clock`: RCWL/SPMR `0x07040000`. The kernel's `sysGetCsbClock`
  returns 198 MHz and reloads the decrementer with 247500 for `sysClkRate` 200.
  Jacob observed a 200 Hz system tick, which holds only for a 49.5 MHz timebase
  (CSB / 4), so the model uses 49.5 MHz; GPT periods use the 198 MHz bus over
  SCFR1 IPS_DIV. No measured oscillator. SCFR2 `0x808` is decoded from the early
  loader. Clock gating/dividers are only partially modeled.
- `-icount shift=1` (experimental launchers and the trace tool): guest time counts
  2 ns per instruction. The e300c4 instruction rate is not measured. Without it,
  host-paced time lets slow emulation overrun the application's 10 ms rate group.
  The launchers and the Real firmware view add `sleep=off` and `realtime=on`; see
  Speed and several controllers below.
- `experimental-inputs`: external GPIO inputs low; unknown NAND ID reads zero;
  unattached MDIO PHY reads `0xFFFF` unless a `switch-port` is attached (see
  Ethernet below); display configuration is stored without
  scanout. LocalPlus configuration is stored without an external device model.
  No other CAN node is attached: MSCAN synchronizes on leaving initialization
  mode and no frame is ever acknowledged or received.
- `experimental-ecc`: captured main bytes are served unchanged. When `ECC_SRAM_REQ`
  is set, the model stores status byte 0 at the SRAM address encoded in `FLASH_CONFIG`
  (this P2 run: `0x8F7`). That zero means no errors only as an assumption; BCH is not
  executed. The capture record keeps `ecc_representation_verified` false. For the
  known revision-2 full capture only, `captured-ecc-mode7` performs the two-byte
  tag conversion described above; it is not enabled for an arbitrary future image.
- `experimental-spi`: one word per provisional 100 microseconds; incoming data
  is idle-high. This is not an identified external peripheral or measured response.
  Chip-select and EOF pin timing are not modeled by this placeholder.
  `research-spi-idle-low=on` returns zero instead, for comparison runs only. Neither
  setting is used by the launchers or the simulator view.

The packaged launcher still serves the 2368-page boot image. A 262144-page image is
accepted when its length is 553648128 bytes. Optional `nand-metadata` must be the
matching 64-byte `JHND0001` record. Writes and unsupported commands stop explicitly.
A block-aligned erase is visible to the guest as `0xFF` pages and is left out of the
capture file. An unaligned erase still stops. Separate captured
OS/application files stay unavailable to the guest when they are only present on the
Windows filesystem.

The peripheral subset includes PSC FIFOs, timed experimental SPI, NAND vector 6,
FIFOC vector 40, and basic Ethernet reset, MDIO and idle-stop events. Simultaneous
modeled interrupt sources stop because programmable priority arbitration is not
implemented. Without a `switch-port` netdev, Ethernet has no packet backend and a
ready transmit descriptor stops.
Reset requests are reported instead of silently restarting an identical failed boot.
`XT_STOP` reports all assumption flags; `XT_BOOT_LINE_HEX` records guest RAM and
`XT_CALLCHAIN` records the bounded stack walk. These are diagnostic observations,
not successful boot flags.

Mapping correction: `0x80002824` is FEC1 ETH_ECNTRL, whose reset bit clears after
reset completes. DMA interrupt status registers are `0x80014020/0x80014024` and
use write-one-to-clear semantics. The earlier research note mislabeled the FEC
register. The old Unicorn harness was not changed in this native-machine work.

## Front panel (real firmware view)

The `panel=<chardev id>` machine property (requires `experimental-inputs`) connects the
booted application's display and keypad to a host program:

- Display: every 100 ms of guest time the machine reads DIU area descriptor 1
  (RM chapter 10). The captured applications program pixel format `0x18310565`
  (2 bytes per pixel, big-endian RGB565, RM figure 10-43) and 320×240 in both the
  descriptor and `DISP_SIZE`. A changed plane is sent as a 16-byte header
  (`XTFB`, width and height as big-endian u16, the format as big-endian u32, guest ms as
  big-endian u32) followed by the raw pixels. Any other format is reported once as
  `XT_PANEL {"scanout":false,...}` and nothing is sent.
- Keypad: `EGXTdrvKeyboard` drives rows GPIO1 pads 7, 8, 9 high one at a time and reads
  columns on pads 0, 1, 2, 3, 4, 6. A closed switch returns its column as 1 while
  its row is an output driven high. The host sends 4-byte messages: `K`, row 0–2,
  column 0–5, closed 0/1. `P` stops the VM, `R` resumes it.
- `display-dump=<file>` writes the bitmap on a stop, for offline inspection.

Key identities come from the application itself. `VNC_Server_Sutron::readButtonConfig`
reads `HD1/Woodward/Applications/buttonConfig.txt` (present in both bench units' FTP
copies); line *n* is a named rectangle on the VNC front image, and a pointer hit sets
`ButtonArray[n]`. At run time `ButtonArray` points at the `EGXTdrvKeyboard` state array
that `KEYBOARD_MAP` copies, and `ButtonCnt` is 18. Holding each matrix position in the
running P1 application and reading the held-key word for each index gives a one-to-one map:

| Matrix | Index | `buttonConfig.txt` name | Front-panel key |
|---|---|---|---|
| (2,5) (2,4) (2,3) | 0 1 2 | BUTTON_A, _B, _C | Left softkeys 1–3 |
| (2,2) | 3 | BUTTON_HOME | Home |
| (0,0) (0,1) (0,2) (0,3) | 4 5 6 7 | BUTTON_E, _F, _G, _H | Right softkeys 1–4 |
| (1,3) (1,2) (1,1) | 8 9 10 | BUTTON_I, _J, _K | Bottom softkeys 1–3 |
| (2,1) | 11 | BUTTON_MAN | MAN |
| (1,5) | 12 | BUTTON_AUTO | AUTO |
| (2,0) | 13 | BUTTON_YES | I (inferred from the name) |
| (1,4) | 14 | BUTTON_NO | O (inferred from the name) |
| (1,0) | 15 | BUTTON_TEST | TEST |
| (0,5) | 16 | BUTTON_STOP | STOP |
| (0,4) | 17 | BUTTON_OK | ✓ acknowledge (inferred from the name) |

The rectangles agree with the firmware's softkey positions (`staSoftkeyposition`)
offset by the configured 80-pixel screen origin. The eight softkey and Home results match the
earlier screen probes: Alarm list, Parameter, Next Page, Data 1, Data 2, and a
pixel-identical return home. The `keysLookUpTabA` formula used before this was wrong
for the other positions.

Mode, engine, acknowledge and bottom (breaker) keys reach the application logic but
changed nothing visible on either bench unit, including with a 5 s hold. The
LogicsManager keypad lock (`LOCK_KEY1`) reads 0. Every emulated input is the
experimental SPI placeholder. With the default idle-high reads, P2 reports `STOP mode`.
With the research-only `research-spi-idle-low=on` it reports breaker messages and
different alarms (Emergency Stop, GCB fail to open), so the inputs clearly steer the
operating state. Neither setting is a measured input, and why the keys are refused is
not established. The same placeholder shows as −31073 kW mains power on P2.

`artifacts/xt-research/tools/keyprobe.py` repeats the matrix measurement. It halts
the guest through the QEMU gdbstub and reads memory with `Qqemu.PhyMemMode:1`,
because the e300 software-reloaded TLB prevents virtual debug reads once VxWorks
enables the MMU.

The simulator's opt-in **Real firmware** toggle (Walmart Woodward page: bench P1;
Publix easYgen page: bench P2) starts one packaged QEMU per view with a free
localhost port. It resolves the captures relative to the package as the launcher does,
converts frames to WPF `Bgr565` by swapping bytes, and holds each replica key's
matrix switch closed while the mouse button is down. Instructor pause sends `P`/`R`;
instructor speed, advance, step and reset do not reach the guest, which runs on
`-icount shift=1,sleep=off` paced to the host clock. Plant values are not connected. The firmware and settings are the
bench units' own (P1 2.17-0/54725, not the Walmart sites' 2.15-0/53422).

## Ethernet and Toolkit

The kernel's hardware configuration has one FEC (`motfec` 0 at `0x80002800`, MII
PHY addresses 1–4) and four `micrelend` units. The `micrelend` units run over that
FEC through a Micrel switch programmed on `/tyCo/4` (PSC SPI). `usrMicrelDevInit`
checks only the SPI call results, not register values, and sets switch register
`0x0C` bit 1. `micrelEndSend` pads a frame to 60 bytes and appends the tail byte
`1 << unit`. `micrelEndRecvRtn` takes the last byte `& 3` as the ingress unit and
strips it.

Machine properties `switch-port1` … `switch-port4=<netdev id>` (require
`experimental-inputs`) attach a QEMU netdev to each switch port. With at least one
attached:

- FEC1 transmit walks the descriptor ring from `ETDSR`. The layout is big-endian
  status/length halfwords and a buffer pointer, as `m512xFecEndEncap` writes it.
  Each frame goes to every port its tail byte selects, with the tail byte removed.
  Frames for unattached ports are dropped, reported once.
- Received frames are padded to 60 bytes and given the ingress port byte and an
  Ethernet CRC, then written into `ERDSR` descriptors split at `EMRBR`. When no empty
  descriptor is available, `RDAR` clears and QEMU holds the frame until the driver
  re-arms it.
- MDIO answers at addresses 1–4 with link up, autonegotiation complete and 100 Mbit
  full duplex. The PHY identifier `0x0022/0x1450` is a placeholder. The switch's SPI
  registers, VLAN and learning are not modelled, and link is reported up on
  every port.
- A gratuitous ARP on a port prints
  `XT_ETHERNET {"port":n,"mac":...,"ip":...}`.

Observed on both bench units (`artifacts/xt-research/tools/netprobe.py`): port 1
announces 192.168.1.202 (P1 MAC 00:12:8c:02:07:83, P2 00:12:8c:03:16:56). Ports 2
and 3 announce 192.168.51.101 and 192.168.52.102 on P1, and 20.0.0.1 and 30.0.0.1
on P2. All three send UDP to 224.25.25.50:5134. Port 4 carries nothing tagged for
it. Which switch port is front-panel Ethernet A, B or C is not verified. The one
unpadded 42-byte ARP `motfec0` sends directly is read by its last byte as a tag, as
the switch would read it.

The firmware accepts TCP on Servlink port 666. A Servlink connect request
`00 00 04 1000 1000` gets `00 00 04 0400 1000` back: input buffer 1024, output 4096.

The simulator's Real firmware view attaches switch port 1 to
`-netdev user,restrict=on` on a /24 around the last address port 1 announced,
starting from the observed 192.168.1.202. It forwards `127.0.0.2:666` (P1) or
`127.0.0.3:666` (P2) to that address, so Toolkit connects over TCP/IP to 127.0.0.2
or 127.0.0.3. The simulated Toolkit bridge keeps 127.0.0.1. The firmware's own
netmask and gateway are not read. If the firmware announces a different address, for
example after settings are loaded, the status line asks for a restart of the view,
which then forwards to the new address. Loading firmware or settings through Toolkit
this way has not been tried yet.

## Speed and several controllers

The kernel's system clock is GPT6 at 20 kHz (mode `0x1504`, prescale 22, count 150,
IPS divider 3; `clkRateMax` 20000), so the guest takes an interrupt every 50 µs even
when idle. Its idle routine `vxC1StateSet` sets HID0 DOZE and MSR[POW], so QEMU halts
the CPU between ticks. With plain `-icount shift=1`, a halted CPU waits in host time,
and a busy one runs slower than real time: P1 measured 68% of real time.

`-icount shift=1,sleep=off` skips halted time, and machine property `realtime=on`
keeps guest time from getting ahead of the host clock. A 1 ms guest timer compares the
two; more than 2 ms ahead, it sleeps the vCPU thread without the BQL (the method
QEMU's CPU throttle uses). Resuming from pause resets the reference, and a unit that
falls behind catches up by at most one second. `realtime=on` without `-icount` stops
at startup. These are host-scheduling choices, not measured controller behaviour.

`scripts/emulator/xt/build/build-xt-qemu.sh` patches QEMU 11.1.1 in four places, each with a
source-text check:

- Under icount only a TB's last instruction may touch I/O; any other access rewinds
  through `cpu_io_recompile`. The rewind records the PC, and later TBs end before it.
- With `sleep=off`, the round-robin vCPU loop warps idle time and runs due timers on
  the vCPU thread. Unpatched, every 50 µs tick took two main-loop handoffs.
- e300 gets IBAT/DBAT4–7, used while HID2[HBE] (bit 13) is set. The bench kernels set
  HID2 `0x04e40000` and leave BAT4–7 zero.
- When `tlbld` replaces a 6xx DTLB way, the evicted page is also dropped from QEMU's
  softmmu TLB. Without this, the guest kept hitting translations the core no longer
  held. A later softmmu flush then produced a DTLB miss at `0x35bb30`, inside
  `windLoadContextNoContextChange` after SRR0/SRR1 are loaded. The miss overwrote
  them (SRR0 `0x35bb30`, SRR1 `0x20061030`), and `rfi` returned into the miss forever.
  The unit's guest time fell to 14% with no MMIO or interrupts. About one P2 run in
  four hit this between 14 and 131 guest seconds. After the change, ten P2 units ran
  300 s each without it. ITLB evictions are left alone, because instruction fetch runs
  through chained TBs either way.

Measured on a Ryzen 9 7900X (12 cores, 24 threads), guest time over wall time from the
panel's `XTTM` beats:

| Configuration | Real time |
|---|---|
| P1 alone, `shift=1` | 68% |
| P1 or P2 alone, `sleep=off`, `realtime=on` | 100%, about 0.7 core |
| 6 × P1 + P2, not pinned | 76–82% |
| 6 × P1 + P2, one physical core each, before the DTLB change | 100% |
| 6 × P1 + P2, one physical core each, current | 84–88% |
| 10 × P2, one physical core each, current | 70–84% |

The DTLB change costs speed because the guest now takes the software TLB reloads the
core would. The Real firmware view puts each QEMU into a kill-on-close job object and
pins it to one physical core, skipping core 0. P2 performs about 80,000 IPIC and
27,000 PSC register accesses per guest second. Those, and the TLB reload path, are
the remaining cost.

`research-irq-profile=on` prints `XT_IRQ_RATE` once per guest second: per-vector
changes, programmed GPT periods, the busiest register offsets, and CPU halt, MSR, NIP,
SRR0/SRR1, HID2 and DBATs. `io-log=off` suppresses the per-access SPI and NAND
program/erase lines. The panel stream carries a 16-byte `XTTM` header with guest
milliseconds at bytes 12–15 once per guest second. Several controllers on one Ethernet
segment and a shared CAN bus are not modelled yet.

## Build locally on Windows

The build uses a portable MSYS2 UCRT64 toolchain under
`artifacts/xt-research/toolchains/msys64`; it is used only for compilation.
Initialize an official MSYS2 base archive there and update it with `pacman -Syu`.
Install `make`, `diffutils`, `mingw-w64-ucrt-x86_64-gcc`,
`mingw-w64-ucrt-x86_64-glib2`, `mingw-w64-ucrt-x86_64-pixman`,
`mingw-w64-ucrt-x86_64-python`, `mingw-w64-ucrt-x86_64-meson`,
`mingw-w64-ucrt-x86_64-ninja` and `mingw-w64-ucrt-x86_64-pkgconf`.

Extract the official QEMU 11.1.1 source archive into
`artifacts/xt-research/qemu/qemu-11.1.1`. The archive SHA-256 and source URL are
recorded in `native/qemu/upstream.json`; the downloaded archive's signature was
not independently verified. Keep the archive beside the extracted directory.
Run `scripts/emulator/xt/build/build-xt-qemu.ps1 -Package` from Windows PowerShell. The first build
may download QEMU Python build dependencies. This is a source build, not an
offline toolchain installer. Repackaging ROMs requires the original verified
capture packages in this repository's research artifacts.

The script installs the local machine sources into the upstream source tree,
runs the standalone PSC tests, builds only the PPC system emulator, then packages
the executable, recursively resolved non-system DLLs, ROMs, manifests, notices
and QEMU/local source. It rejects an MSYS runtime dependency. Build tools stay
outside the runnable package. Bundled upstream source is for local research;
third-party library source obligations must be handled before redistribution.

## Verification

`python -B -m unittest discover -s tests -p test_xt_qemu_native.py -v` tests the
packaged executable with only Windows System32 on PATH, binary hashes, both strict
and experimental ROM runs, MMIO behavior through QEMU's bus, and the PowerShell launcher after copying
the runtime to a path containing spaces. `tests/xt_psc_test.c` tests the isolated
FIFO model, including widths, reset, overflow and unavailable responses.

These checks establish packaging and modeled behavior only. They do not establish
physical-controller parity or count as the simulator's full release regression.
See `Xt-PSC5-Boot-Evidence.md` for manual sections and the existing ROM trace.

`scripts/emulator/xt/trace-xt-qemu-boot.py --controller p2 --output <report.json>` records the
ROM's own boot-print calls via localhost QEMU debugger breakpoints, including
format strings, arguments and referenced strings. `--nand-image` and
`--nand-metadata` select a full capture, `--captured-ecc-mode7` selects the known
revision-2 tag representation, and `--mount-return-address 0x01002ac0` records r3
at that P2 return instruction. It validates packaged image hashes, the
full-capture metadata shape and the unique print-routine prologue. It changes no
guest registers or file results. Python is needed for this development diagnostic
only, not ordinary launch.

Recorded results on 27 September 2026: native build succeeded; standalone PSC
checks passed; all 21 targeted Python tests passed (three NAND-layout, eight
native-package and ten existing boot-package/OS-machine tests). Native checks
include both experimental autoboot failures, relocation with only System32 on
PATH, a bounded experimental launch, and rejection of a modified NAND image.
Both debugger traces independently record `Cannot open "/OS/System/vxWorks"`,
errno 2, and `Can't load boot file!!`; reports are under
`artifacts/xt-research/qemu/p1-autoboot-trace.json` and `p2-autoboot-trace.json`.
The Windows launcher uses .NET SHA-256 directly so hashing does not depend on
PowerShell discovering an optional module through the developer environment.

On 28 September 2026 the packaged native tests still expect the 2368-page image to
reach `guest-requested-reset`. The separate P2 full-NAND run now reaches the same
reset after answering the erase, Read Status and one page program in guest memory.
The log of the earlier erase stop, before those commands were answered, is
`artifacts/xt-research/qemu/p2-full-nand-boot.log`. The read-only debugger trace of
that first full run records the mount return as -1 and reproduces the four
load-failure messages in order. The corrected representation run mounts `/OS`,
opens the file as descriptor 5 and enters it at `0x00200000`; the native test now
checks those three milestones directly. The same day, the completed P1 revision 3
capture mounts `/OS` with r3=0 without the mode-7 conversion, returns descriptor 5
from the open at `0x0112B57C`, and prints `Starting at 0x200000`. Words at
`0x00200000`, `0x00500000` and `0x00685DC8` match the authenticated P1 FTP ELF.
Execution then stops on a 4-byte write of value 4 to PSC1 TX FIFO size
`0x8001119C` (`nand_reads` 18639, `nand_erases` 0, `nand_programs` 11).
`controller_boot_complete` remains false. Evidence is
`artifacts/xt-research/qemu/p1-full-nand-r3-trace.json`.

Four machine corrections then carry the P1 kernel further. A PSC FIFO size write
(`0x9C` TX, `0xDC` RX) is accepted whenever that FIFO is empty; resizing a
FIFO that holds bytes still stops, because shared-SRAM relocation is not
modelled. GPT channels store MODE, COUNTER and PWM (RM chapter 15, tables 15-3 to
15-6). The permitted modes are GPIO with the counter disabled and, in experimental
mode, PWM without INTEN (`(mode & ~0x1600) == 3`). LOAD in GPT_PWM auto-clears.
A STATUS read on a PWM channel stops with `gpt-pwm-period-status-unmodeled`,
because end-of-period timing is not modelled. QEMU 11.1.1 `helper_rfi`
restored all of SRR1 on the e300, which has TGPR. 603-family TLB-miss entry
places its flags in SRR1[0-15], and the data-store miss flag landed on MSR[ILE].
The next exception then fetched in little-endian mode and `0x0000110C` decoded
as `00006138`, a program exception that took VxWorks to reboot. The 32-bit
architecture copies only SRR1[16-31] on `rfi`. `scripts/emulator/xt/build/build-xt-qemu.sh` now
patches `helper_rfi` to copy only those bits, but only on CPUs with TGPR. The
local manuals do not state this rule, so this correction rests on the PowerPC
architecture and not on a captured trace. USB1 (`0x80003000`) and USB2
(`0x80004000`) hold the registers of RM table 32-1 at their listed reset values,
in experimental mode only. The assumption is that no USB cable is attached.
USBCMD RST completes at once, USBSTS and the endpoint status registers are
write-1-to-clear, and ULPI viewport writes and wakeups complete and set ULPII.
The external ULPI PHY is not modelled. A ULPI read, a PORTSC change, an endpoint
prime and any enabled USB interrupt each stop.

With those changes the P1 revision 3 kernel passes `usrRoot`, the USB target
(serial/mass-storage) attach in `fsl5121eUsbInit`, the `splashScreenOS` PWM start,
display configuration, MDIO probing and PSC5 SPI traffic. It runs until the
180 s diagnostic budget expires (28402 reads, no erases, 16 guest-memory
programs). At expiry the CPU is in `vxC1StateSet+0x34`, the idle routine, called
from `reschedule`: every task is pended. No console text was produced. Which
tasks wait, and on what event, is not yet identified. `controller_boot_complete`
remains false and application or settings operation is not claimed.

Later on 28 September the P1 application `EG3500XTP1.out` (text at runtime base
`0x0346E020`) loads and `tRGStart` hands the watchdog to the application. That
path connects `RgSchedDoRun` through `WGClkConnect`, sets `CurrentAppState` 9 and
calls `watchdogAutonomousDisable`. After the handoff, `masterClockHandleWatchdog`
refreshes only while the rate-group slip monitor advances. With host-paced time,
the 10 ms rate group overran and `_Slip_Error(0x14)` reconnected `RgSchedDoNotRun`
("Application is NOT running"). Refreshes then stopped, which is the silent
hang reported earlier; watchdog expiry is not modelled, so the controller did not reset.
With the 49.5 MHz timebase and `-icount shift=1`, no slip occurs, and the
application configures MSCAN1-3 (RM chapter 22). Each controller is set to CANCTL1 `0x80`, CANBTR0 `0x20`,
CANBTR1 `0x1C` and M_CCR `0x50000` (SYS_CLK / 3), which gives 250 kbit/s. The
first frame is a J1939 Address Claimed from controller 2
(identifier `0x18EEFF11`, NAME `00 00 20 13 00 81 00 50`).

The MSCAN model covers initialization-mode register protection and reset
(RM 22.3), transmit buffer selection and priority, and TFLG/TARQ/TAAK. It also
covers CSCIF and TSTAT under the CANRIER sensitivity fields, and IPIC vectors
12, 13 (grouped) and 90, 91 (fixed levels 113 and 116). Each attempt lasts the stuffed SOF-to-CRC length plus 19 bits
(CRC delimiter, ACK slot, active error flag, error delimiter, intermission).
Once error passive, the 8-bit suspend transmission is added. With no receiver,
every attempt is an ACK error. The transmit error count rises by 8 per attempt
until 128 and then holds (the ISO 11898-1 exception), so frames retry
indefinitely. All three controllers reach TxWRN at 96 and TxERR at 128 within
about 8 ms, and the driver clears the resulting CSCIF. Reception, loopback,
filters and alternate clock sources stop explicitly.

The 180 s P1 run then reaches the diagnostic budget with no other stop:
64546 NAND reads, 312 guest-memory erases, 19989 guest-memory programs and
33857 watchdog services, with a longest gap of 478 ms. PSC5 SPI traffic
continues against the idle-high placeholder. `controller_boot_complete` stays false.
Operation matching a physical controller is not claimed: CAN peers, the SPI
peripherals and the watchdog expiry are all unmodelled.

The P2 revision 4 capture `secure/artifacts/xt-research/full-nand-r4/p2/capture-20260928-114608`
(pages SHA-256 `629de86e968f4ba6588bd984b68994ff0094c76d9e0c68c8ca341c6526d42bd8`,
metadata SHA-256 `89f38692fbbb4197097c34a45c21ddaa21ae85ab3c3af6be8cc6e7fb90b7bb43`)
covers all 262144 pages. Repeated reads were equal. It uses the boot helper below
page `0x940` and the OEM filesystem ECC read from `0x940`. Page `0x940` holds
`E2 48` at offsets 2052-2053. `atomic_filesystem_snapshot` and
`ecc_representation_verified` stay false. Without the mode-7 conversion, the ROM
mounts `/OS` with r3=0 and opens `vxWorks` as descriptor 5. At entry, words at
`0x00200000`, `0x00500000` and `0x0053A8B8` match the authenticated P2 FTP ELF;
revision 2 had `00 69 32 64` at the last of these. The 180 s run reaches the
diagnostic budget with no other stop: 51762 NAND reads, 89 erases and 5714 programs
(guest memory only), and 34350 watchdog services with a longest gap of 464 ms.
MSCAN1-3 use the same 250 kbit/s configuration as P1. The first frames are
11-bit identifiers `0x701` (controllers 1 and 3) and `0x707` (controller 2), each
with one data byte. All three reach error passive by 11.5 s. The native test
`test_full_nand_loads_kernel_matching_ftp_image` now checks the mount, open and
loaded word against this capture with a 20 s budget. `controller_boot_complete` stays false.
