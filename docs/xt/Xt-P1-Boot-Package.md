# P1 boot package

The verified 27 September 2026 Ethernet acquisition from 8440-2085 P1, serial 22283333, is assembled into `artifacts/xt-research/bootloaders/P1-43344/boot-package.zip`. Build it with `python scripts/emulator/xt/firmware/xt_boot_package.py`; it verifies all 74 captured chunks, all 2368 repeat pairs, and the pinned acquisition hashes before packaging. Archive timestamps and ordering are fixed for reproducibility. Original captures remain unchanged.

The package contains the complete captured region in main-only, spare-only, and interleaved forms, plus two lossless main-data slices:

| Component | NAND main-data offset | Bytes | Interpretation |
|---|---:|---:|---|
| Early boot and NVRAM | `0x000000` | `0x1a0000` | Retains early boot copies, NVRAM and reserved pages; internal boundaries unresolved |
| Reserved boot ROM | `0x1a0000` | `0x300000` | OS-defined boot-ROM reservation, including padding and physical block order |

These boundaries come from the captured OS's `nfc5125ParsePart` and `sysBootromProgram`, recorded in `secure/artifacts/xt-research/raw-flash-analysis-20260927/README.md`. They are NAND offsets, not CPU addresses. The boot-ROM slice begins with the Woodward signature and Bootrom description; the captured main bytes also contain version/build text `1.10-4 43344`, consistent with the physical display. No embedded ELF is assumed from an incidental magic-string match.

`scripts/emulator/xt/firmware/xt_boot_package.py` supplies a bounded `read_page` interface for future NAND emulation. Its loader checks member names and lengths, payload hashes against the acquisition, target identity, region slicing, and unresolved execution fields. It does not extract arbitrary archive paths or relocate code.

`scripts/emulator/xt/xt_os_machine.py` attaches the verified package to the observed P1 2.17 firmware report. Every P1 OS whose hash is the captured 1.10-4 / 43344 image executes this boot ROM when the package is present. The P2 capture is a separate package and is not substituted here. The package manifest still records no CPU address: the machine accepts the placement only after the captured instructions check out.

The boot ROM header at NAND main offset `0x1a0000` begins `WdWr` / `Bootrom`. Its reset stub forms `0x01000100` and branches inside that image, so the image is placed at `0x01000000` and entered at `0x01000100`. The early NAND image sets the stack with `lis r1, 0x3000` / `ori r1, r1, 0x8000` (`0x30008000`). The boot ROM stores `0x08000000` as its memory top. The `m512xDma` device record stores register base `0x80002800`. Execution runs the captured instructions from that entry, with the matching vxWorks image resident at its ELF address. The ROM sets bit 0 of `0x80002824` and that bit is cleared when the ROM reads it back. Page commands are answered from the captured pages, and interrupt vector 6 runs this image's NAND completion handler. The ROM copies its captured NVRAM boot line to `0x4200`, then repeats a 3-byte read through `0x800115d4`, which reads zero. The kernel is not entered. `controller_boot_complete` stays false. The application is not placed, and the settings file is not applied inside the CPU. The P2 boot ROM is packaged and executed separately. See `docs/xt/Xt-P2-Boot-Package.md`.

NAND controller behavior, bad-block and ECC handling, and the rest of the peripheral map remain unmodeled. A complete captured region is not a verified hardware-programmer recovery image or a simultaneous snapshot of mutable NVRAM. The archive contains controller-specific NVRAM and stays in local research artifacts. The archive README still describes the capture itself.

Validation: `python -m unittest discover -s tests -p test_xt_boot_package.py`, plus `test_xt_os_machine.py`. Capture-dependent tests skip when the local hardware acquisition is unavailable.
