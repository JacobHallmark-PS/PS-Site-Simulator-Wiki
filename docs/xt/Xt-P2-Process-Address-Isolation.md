# Per-controller observed Ethernet address

The host now keeps the address announced by each running controller in its own `XtFirmwareProcess`. `XtFirmwareUnit` retains an immutable initial captured address. Two processes using the same P2 descriptor no longer change one another's address or the starting address of a third process. Existing owner checks still reject announcements from a replaced or stopped process; final diagnostics from a naturally exited current owner remain accepted until explicit Stop.

The exact source change and complete inverse are recorded in `profiles/p2-process-address-isolation-source-root-first` under `artifacts/xt-research/qemu`. The prior source and tests are retained there. UTF-8 bytes, original line endings and unchanged surrounding code are preserved. This changes host state ownership only, with no firmware settings writes or native hardware change.

The normal build passed Publix/EGCP-2, UI and clock checks. Its complete log is `profiles/p2-process-address-isolation-host-default-build-first-20261003.log`, SHA256 `d01b98abf94858992aa12d2e62f074180626784851bbb5e40c56239d6827505b`. The resulting host executable is SHA256 `7d7f0f2f9a119f9fbf63c411600f2e558f9b6959b5976f396bfc0b726cd8aa17`.

`scripts/emulator/tests/test-xt-firmware-telemetry.ps1` compiles the C# 5 reader controls and runs them with synthetic transports, without starting QEMU. `profiles/p2-process-address-isolation-host-controls-root-first/result.json` records the passed controls, unchanged source/test identities and host identity. Two actual diagnostic reader threads consume distinct announcements, natural-exit and stopped-owner events; both reach EOF and join. The existing heartbeat/framebuffer, unsigned timestamp, pause, wrap, speed baseline and replacement controls also pass.

The Toolkit listener address is still fixed in the descriptor. This change does not implement endpoint leases, private saved NAND, complete process restart ownership, live sensing, firmware control of the plant or fleet capacity. Build version and parity scores were not advanced by this change; a full regression and Jacob's retest remain required before an internal release.
