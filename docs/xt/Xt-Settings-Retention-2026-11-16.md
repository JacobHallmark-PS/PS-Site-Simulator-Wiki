# Original Toolkit application mode and repeated-save retention

This continues the [local tester record](Xt-Local-Tester-2026-11-16.md). Private NAND storage now reaches the host, but reliable repeated Toolkit saves are **not accepted**. Both P1 and P2 retained the first change and then lost the second change in a three-process host test. A successful Save Values reply and clean native exit do not establish original firmware file synchronization. Existing source edits and captured firmware were preserved. No physical controller, excluded directory or recomp was used.

## Implemented host and isolated native storage

`prepare-xt-storage-tester-source.py` applies ten recorded persistence spans to the current machine source in a separate tree. Reversing those spans reproduces the entire current parent, not an older source snapshot. The parent SHA256 is `fedfc89008d69ebb4153751e1c9c110f8cb1f84290c72c3d7979768aa984484a`; the generated machine SHA256 is `081e9dfa9fcb36cbb0b5dff6802c94fb8d794b617a6af84fac373ec04286ae86`. The canonical native file is unchanged by this preparation. The O3/LTO executable in `artifacts/xt-research/qemu/windows-storage-tester` is `a4fb93c380b75781e49d4ddb5f2c1f829639ee6452731f283405ceea01a09a24`. Its manifest remains research-only and does not claim complete functionality.

`XtFirmwareStorage` owns an explicit per-device directory and exclusive host lease. The native backend also holds its own storage lease, validates the immutable capture lineage, and writes private page overlays through its existing asynchronous worker. The host requests QMP quit, waits for native termination and releases its lease afterward. Abnormal shutdown is reported as unverified durability. Existing state is never reseeded or removed. Default sessions remain volatile; only explicit `PS_XT_STORAGE_ROOT` enables the experiment.

Walmart keys include site project, transfer configuration and generator. Publix keys include selected voltage and transfer configuration. Changing configuration stops the old guest before switching its identity. Instructor Reset does not delete NAND. Three-argument panel constructors and parameterless process Start remain available for existing packs. The pack builder can reuse the existing Publix firmware payload while recompiling the pack; this avoids acquiring or rebuilding firmware from excluded inputs.

The isolated native format check passed two valid and nine malformed-file cases. Actual native erase/program, joined normal exit and new-process reads retained the private data and left the captured NAND unchanged. These backend checks are separate from original firmware Save Values retention.

## What Toolkit actually changed

The installed original P1 SID is `C:/ProgramData/Woodward/ToolKit/SidFileCache/EG3500XTP1 2.17-0_54725.sid`, SHA256 `d54e5d6d0b828c0651c234838c284fed6f3251f32c81b3e71b643187bf71b85c`. It binds parameter 3444, **Application mode**, to Servlink handle 2219838836, a writable 32-bit integer. Its enum maps 3 to GCB/MCB and 11 to GCB/L-GGBMCB. Parameter 3466 mirrors the selected application mode. This is a configuration change, not a firmware replacement or proof that a complete site settings file was imported.

The P1 original service accepted mode 11→3 and rated active power 625→650 kW; the latter test values come from the two site exports. A new process read both changes and the matching mode mirror. The next write restored 11 and 625, but the third process still returned 3 and 650. Original identity stayed `EG3500XTP1 2.17-0_54725` throughout.

The equivalent P2 host test changed mode 3→11 and generator rated voltage 208→480 V, using the original P2 SID handles. The first restart retained both. After restoring 3 and 208, the next restart still returned 11 and 480. Identity stayed `EG3500XTP2 2.15-0_53419`. These were private stimuli, not changes to the site exports or captured NAND.

Both tests allowed two guest seconds between writes and Save Values, then thirty guest seconds after acknowledgment. The earlier immediate P1 host attempt also failed on the second restart. The first direct application-mode probe had appeared successful, but its scalar target equaled the existing 625 kW and did not establish scalar-write retention. The corrected direct test using 650 kW reproduced the repeated-save failure outside the host. Failed artifacts are preserved.

Evidence is under `artifacts/xt-research/terminal-expectations-20261116/`: `storage-candidate-parser`, `host-p1-retention`, `host-p1-retention-settle`, `host-p2-retention-settle`, and `p1-toolkit-retention-scalar`. Host transcripts are in `tmp/xt-live-tester-20261116/host-*-retention-settle.log`. `tests/XtFirmwareStorageTests.cs` deliberately fails when the second values do not survive; that failing acceptance check must not be described as a regression pass.

## RTC investigation

The [original synchronization trace](Xt-P2-Sync-Trace.md) already proves that DirectorySync compares size and formatted modification time. Equal metadata causes a skip even when saved contents differ. Repeated startup calendar values and the original two-second DOS timestamp resolution can therefore suppress a later save. The current portable/storage build has no accepted persistent RTC calendar path.

A separate diagnostic used the already built nominal RTC contract, executable SHA256 `e4a0627aa697d7039cfc28503aa14967341728a3c796421a744f3dc8594cacdd`. Three P1 processes received explicit synthetic anchors at 12:00, 12:02 and 12:04 on 16 November 2026. Both application-mode/scalar changes survived their following process, and the capture hash remained unchanged. The result is `p1-rtc-retention-diagnostic/result.json`. These anchors are declared diagnostic inputs; they are not inferred capture dates, a battery-backed clock implementation or a packaged-host fix. The same-binary fixed-anchor negative control (p1-rtc-retention-fixed-anchor) failed the second restart: it returned mode 3 and 650 kW instead of the restored 11 and 625. Its only stimulus difference was restarting with the same explicit calendar. This isolates the calendar-history dependency for these tested saves.

The next implementation needs an explicit per-device RTC lifecycle that preserves guest calendar writes and elapsed-time policy across process restarts, then repeated original Save Values verification. A hardcoded changing date, a save delay, or bypassing DirectorySync would conceal the missing peripheral. Nominal RTC consumption does not establish fitted RTC subtype, divider phase, oscillator drift or physical board parity.

## Located P1 2.15 update package

The Edinburg folder `references/site/WalMart 5809 - 102181 Edinburg TX/Review-As Shipped/WW updates` contains Ethernet and USB `EG3500XTP1_2.15-0_53422` SCP files and a ZIP containing both. Static parsing found 89 identical named payloads in the two SCP variants. The Ethernet SCP SHA256 is `6122528855304a4ac9a2e78e5b994a12ed690acd1b5ddb98255843c0c32b0381`; the USB SCP is `93a16f3f6e5c5d7168d9f5b5bdc3af5fbd74cb40b51a6c125cdaade795d52f6b`.

`EG3500XTP1.out` is a 7,971,661-byte big-endian PowerPC relocatable ELF, SHA256 `fce605f49cbffe4c7880bb9a47d78d8c890467fcdacdefd6e259cded14d4bf70`. The ELF also embeds `2.15-0` at file offset 3,003,217 and `53422` at 3,003,231, corroborating the package label. The package also contains VxService, resources and a command file directing copies into the application and OS service directories. It is not a raw NAND acquisition and contains no demonstrated matching bootable filesystem/OS composition. No update commands were executed and the runtime remains 2.17. The inspection and selected extracted files are in `p1-215-package-inspection.json` and `p1-215-static` beneath the evidence folder.

The P1 ELF exposes AC ADC1/ADC2 DMA, alternate ADS816x configuration/read sequences, RMS correction and I/O-gather symbols. Symbol names do not identify the fitted converter revision, terminal gain, selected branch or a healthy physical input. The earlier terminal/drawing evidence and analog/output blockers remain unchanged. P2 board-photo layout inferences are not applied to P1.

## Final host and performance checks

The applicable full regression runner passed all 26 suites, standalone P2 firmware boot, 27 Publix listener/configuration lifecycle checks, 11 ordered-write checks, 71 panel transport checks, 39 scalar-state checks, UI verification and clock verification. The new repeated-save acceptance test failed as recorded above and is not part of that pass. Subsequent immediate-close testing found that a 200 ms connection attempt was treated as terminal even though the native QMP listener was still starting. Retrying within the existing bounded startup window corrected that host race: the isolated close completed normally in 1,282 ms, and the final actual Walmart workspace passed 17 lifecycle checks, including independent files, preserved file paths, configuration separation and immediate close without forced termination. Final terminal-provider checks passed 158 Walmart and 56 Publix checks.

Two sequential 30-second warmups and 60-second measurements used the final host, live site contact providers and two visible offscreen native P1 panels. The machine is an AMD Ryzen 9 7900X, twelve physical cores and twenty-four logical processors. No model or competing simulator/native test ran during measurement.

| Runtime | Guest 1 progress | Guest 2 progress | Host CPU cores | Maximum dispatcher pump gap |
| --- | ---: | ---: | ---: | ---: |
| Default portable | 96.665% | 99.999% | 0.106 | 27 ms |
| Experimental private NAND | 95.002% | 100.002% | 0.116 | 26 ms |

Both guests rendered frames and each completed 814 contact transport writes over each complete observation. Native process CPU use was approximately 1.039/1.067 cores for portable and 1.118/1.148 for storage. Reports retain every five-second interval, guest endpoints, complete arguments and executable paths in `fleet-shipping-final.json` and `fleet-storage-final.json`. Heartbeat granularity limits short-window precision. These different native builds and single runs do not isolate storage overhead or establish a speedup. The first controller's deficit remains; neither two-at-full-speed on a busy company laptop nor six-plus-controller capacity is accepted. Instruction timing, firmware bytes, contact FIFO semantics and ordinary protection/transfer logic were not adjusted to improve these numbers.

The final local artifacts are `artifacts/xt-contact-tester-20261116-v2` and the optional `artifacts/xt-storage-investigation-20261116`. Each has a hash-bound launcher, manifest and usage/readiness notes. The latter explicitly reports failed repeated-save retention and is not a reliable-settings build. It does not include the RTC diagnostic or silently seed site settings. The original tester directory remains intact. There was no external distribution; firmware provenance/licensing remains a distribution-readiness issue.

Both final launchers passed `-VerifyOnly`. Final capture and canonical-source hashes and both fleet private-file checksums are recorded in `final-input-checks.json`; both original full NAND captures and the canonical native source remained byte-identical. Qwen was actually unloaded before tests, and remained unloaded throughout. The final health/process receipt is stored with the investigation evidence.
