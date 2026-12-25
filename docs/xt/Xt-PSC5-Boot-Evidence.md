# XT PSC5 boot evidence

27 September 2026. Research only; no runtime or parity change.

## Local manual

Source: `artifacts/xt-research/CPU/MPC5125RM.pdf`, revision 3, October 2011.
Printed page numbers differ from PDF page numbers by 27.

- Chapter 2 maps PSC5 at internal-register offset `0x11500`.
- Figure 25-38 and Table 25-26, printed pages 688-690 (PDF 715-717), define SICR at PSC base + `0x50`. The captured ROM writes `0x0F80D000`: SIM=15, GenClk=1, SPI=1, MSTR=1, CPHA=1, UseEOF=0. This selects the 32-bit codec format with SPI master operation.
- Section 26.2.1.6, printed page 725 (PDF 752), defines RX_COUNT at PSC base + `0xD4`. It is read-only and reports the number of bytes in the FIFO; reset is zero.
- Section 26.2.1.9, printed page 726 (PDF 753), defines FIFO data access at TX + `0xBC` and RX + `0xFC`. Access width, serial word format and software request length must be handled separately. A software request for three bytes does not prove that only 24 serial clocks occur.

With the captured internal-register base `0x80000000`, these are `0x80011550`, `0x800115D4`, `0x800115BC` and `0x800115FC`.

The relevant manual pages were extracted and visually inspected. The Tower board manual describes a reference board; its wiring is not evidence of easYgen wiring.

## Captured ROM execution

Read-only Unicorn hooks were added in a separate Python process around the existing `Machine.run_bootrom` invocation. No MMIO values, branches or firmware bytes were changed. Both images still stop at `peripheral-wait` and report `controller_boot_complete=false`.

| Observation | P2 / OS 1.10-5 | P1 / OS 1.10-4 |
| --- | --- | --- |
| RX_COUNT read instruction | `0x0100E280` | `0x0100E260` |
| Requested byte count, r5 | 3 | 3 |
| Return address from FIFO read | `0x0100E920` | `0x0100E900` |
| Saved return address of enclosing exchange | `0x0100EA1C` | `0x0100E9FC` |
| TX FIFO store | 32-bit `0x4E000000` | 32-bit `0x4E000000` |

The read routine compares the requested length with RX_COUNT and returns -2 when insufficient data is present. The enclosing exchange retries until the read returns zero. It then restores its stack and registers and returns without inspecting the received payload. This conclusion was checked in both ROMs.

P2 static disassembly shows subsequent calls through the same write/exchange routine with words `0x4E12FF00`, `0x4E010000`, and `0x4E130000`, followed by PSC0 setup and further exchanges. These are statically decoded instructions, not transactions observed past the current stop.

A neighboring P2 routine at `0x0100E874` does consume a received byte (stack offset `0x0A`). Therefore the payload-discard observation applies to the identified write/exchange routine, not all SPI operations.

The captured OS symbol catalog contains `csexpander_psc5_init` and `csexpander_psc5_set_val`. This is a lead for identifying board-connected hardware, not proof of the identity of the device selected by the current ROM transaction. No external device part number or response value is established here.

## Implication for emulation

The immediate wait is a missing SPI transfer/FIFO event. A single real-world snapshot of RX_COUNT is not sufficient or necessarily needed to implement it. The processor manual establishes generic register behavior; board evidence is still needed for external device behavior.

Implement clocks, enable/reset behavior, transfer width, TX consumption, RX production, count updates and FIFO reads consistently. Keep unavailable incoming data explicitly unresolved. The fact that this caller discards data is not permission to install a globally fabricated response. Do not force RX_COUNT to three, skip the loop, or branch directly to the kernel.

The current broad internal-register bit-0 clearing hook remains a separate unverified assumption. It should be replaced by device-specific behavior rather than carried into a new machine model.

## QEMU assessment

Upstream source inspected on 27 September 2026:

- `target/ppc/cpu-models.c` explicitly registers `e300c4`: https://github.com/qemu/qemu/blob/master/target/ppc/cpu-models.c
- `hw/ppc/meson.build` contains no MPC5125 board entry: https://github.com/qemu/qemu/blob/master/hw/ppc/meson.build
- `hw/ssi/ssi.c` provides bus transfers and chip-select dispatch to attached peripheral models: https://github.com/qemu/qemu/blob/master/hw/ssi/ssi.c

This establishes useful CPU and bus infrastructure, not a ready-made easYgen machine. These were web-served master source views, not a pinned local checkout or a compiled QEMU verification. A custom board and the required MPC5125 peripherals still need implementation and comparison with authoritative evidence.

Recommended architecture: retain the existing harness for tracing; build explicit peripheral models from this evidence; use QEMU for the prospective full-system runtime after reproducing the existing ROM/NAND milestones. No QEMU installation, runtime migration or native settings execution was performed in this investigation.

## Subsequent native implementation on 27 September

Following that initial assessment, QEMU 11.1.1 was built natively for Windows
with a custom `xt-mpc5125` machine. See `Xt-Qemu-Windows.md` for the portable
package, tests and current limits. This supersedes the initial no-build status
above; no native settings execution or simulator runtime migration has occurred.

Correction after checking the chapter 2 address map: `0x80002824` is FEC1
ETH_ECNTRL, not DMAINTL. Its bit 0 starts Ethernet reset and clears on completion
(chapter 14). DMA is at `0x80014000`; DMAINTL is `0x80014024`, with
write-one-to-clear semantics (section 9.2.1.13). The native model now separates
these behaviors. The earlier DMA interpretation was incorrect.

Section 2.2.5.1.7 and chapter 30 identify 32 KB SRAM within the reserved SRAM
address window. Initially, with that size and strict unmapped access handling, both ROMs
stopped at `0x01002CC8` writing `0x30008004`. The inherited entry stack seed was
`0x30008000`; its early-loader byte pattern occurs at capture offsets `0xCB8`
and `0x1098`, repeated in the boot area. Those matches do not prove the actual
ROM handoff stack. No complete executed loader path or SRAM alias is established.
Subsequent decoding using section 23.8.3's four-page bootstrap layout recovered
the intervening stack allocation and cold branch. The native manifest now records
r1=`0x30007FA0`, r2=2, LR=`0x30000A24`; critical instruction words match all four
copies in both captures. This is static handoff evidence, not execution of the
entire early loader. See `xt_nand_boot.py` and `Xt-Qemu-Windows.md`.

After the user authorized provisional assumptions, an explicitly experimental
mode connected timed SPI transfers with idle-high placeholder responses. Both
ROMs now pass the original PSC5 wait and reach their autoboot file-load attempt.
Their own load path fails to open the boot file and requests reset. The strict
mode still stops where clock evidence is missing; physical parity is not claimed.
