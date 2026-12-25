# 0.71_exp release record

21 December 2026. Parity ledgers: Woodward **70.50%**, Beckwith **79.75%**.

`0.71_exp` unifies the application chrome across all five site packs (`walmart`, `walmart-wave20`, `publix`, `publix-old`, and `edged-ord`), adds the synchroscope icon and animated launch splash, keeps all Woodward XT HLE framebuffers live in the background, and expands Edged Chicago ORD (`103378`) with live Comms packet telemetry, a dedicated 34.5 kV MV switchgear view, scope-filtered navigation/instructor controls, and DA70 NGRL Remote Monitoring / PowerControl.

Walmart and Publix protection pickups and transfer timers are unchanged.

## Icon, splash and startup diagnostics

- Added multi-resolution transparent synchroscope icon (`src/AppIcon.ico`), borderless animated launch splash (`src/SplashWindow.cs`), and `AppIconLoader` / `HeaderAccentFg` (`src/Shell.cs`).
- Updated `src/SiteLauncher.cs` banner and fixed `ShutdownMode` startup ordering in `src/App.cs`, including the diagnostics log path directly in startup failure dialogs.

## Centralized Control Room Rail UI

- Unified the application chrome across all five site packs in `src/MainWindow.xaml`, `src/Chrome.xaml`, `src/Navigation.cs`, `src/ExerciseHost.cs`, and `src/EquipmentWorkspace.cs`.
- Device replicas (HMI, relay faces, easYgen displays, switchgear doors) keep their real hardware colors in both themes.
- Added `PageVisibleFilter` / `IsPageVisible(int)` on `Navigation` so site packs can filter equipment navigation dynamically by selected scope without affecting other packs.

## Always-ready HLE framebuffers

- Updated `src/XtFirmwarePanel.cs` so `Tick()` pulls HLE framebuffers whenever `Unit.UseHle || IsVisible || popoutWindow != null || MirrorActive`.
- `OrdWindow.cs` sets `panel.MirrorActive = true` across all 18 ORD panels so the RP-3000XT and other displays show live content immediately without first visiting each controller.

## Edged Chicago ORD live Comms

- Added `OrdComms.cs`, `OrdCanBridge.cs`, `OrdLiveModbusPoller.cs`, and `OrdCommsView.cs`, extending `CommsChart` / `CommsScope` in `src/CommsView.cs` with `SetBus(CommsBus)` and `SetCanBitRate(double)`.
- Models CAN 250 kbps and Modbus TCP/IP 100BASE-TX charts, scopes, and protocol decoders (verified Protocol 5016 EG3500XT and Protocol 5300 LS-612XT; Protocol 5023 GC-3400XT explicitly labeled unverified), per-block and site-wide scope filtering, collapsible 18-controller fleet map, `.pcap` / `.asc` capture export, and an Instructor Console `Communications` expander.

## Edged Chicago ORD scope, MV switchgear and DA70 Remote Monitoring

- Unified header scope selector (`MV | PB-A | PB-B | PB-C | PB-D | Admin`), removing duplicate top scope bars and duplicate `Generator 1 | Generator 2` buttons.
- Filtered the left Equipment list and 2-column Instructor Console dynamically by the active scope (`OrdPages` 0..16 across `OrdViews.cs`, `OrdWindow.cs`, `OrdDoorViews.cs`, `OrdOneLineView.cs`).
- Added interactive 34.5 kV MV switchgear view (`OrdMvView.cs`) and supporting plant/relay state (`OrdPlant.cs`, `OrdCrimsonView.cs`, `OrdRelayViews.cs`, `OrdSel751PanelView.SelectRecloser(int)`), grounded in `Sitewide Overview.pdf` SH 101, 104, 105, and 106–113 (`1_MVG_SWH_UTIL1` S1..S6, 125 VDC Bank B1, `52-UDA..52-UDD` breakers / 86 / PR trip / PR fail, DA70 Main and Admin comms-loss flags).
- Mounted DA70 NGRL Remote Monitoring / PowerControl (`OrdRemoteMonitoring.cs`) via `Host.MountRemoteMonitoring(...)`, grounded in `AWS NFL Chicago NGRL.cd32` (Site `21412`, `10.80.51.151`, RawUDP `:6887`, `NGRedLion_A..D`, `UA..UD`, `AvailableModes=0b00001111`, `460006/460011`, `2× 2 s` reset pulses, CE1.0 Open Transition `LM`/`BH` inhibition) and `AWS NFL Chicago Admin NGRL.cd32` (Site `21438`, `10.80.51.237 / 172.16.210.4`).

## Parity ledgers

Version bumped to `0.71_exp` in `scripts/build-version.txt`, `data/woodward-parity.json`, and `data/beckwith-parity.json`:

- **Woodward:** **70.50%** (unchanged).
- **Beckwith:** **79.75%** (`Programmable logic` 15.00% of 20.00%, `Inputs, outputs and profiles` 11.25% of 15.00%).

## Verification and packaging

- `scripts/build.ps1` exited `0`, building `artifacts/0.71_exp/PS-Site-Simulator.exe` (1,556,480 bytes), compiling and sealing all five site packs, staging 239 HLE runtime files, validating both parity ledgers, and passing all verification suites including ORD Comms, `.pcap`/`.asc` export, MV isolation, and `OrdRemoteMonitoring` across PB-A (`21412`), Admin (`21438`), and MV (`21412`).
- `scripts/emulator/build/build-installer.ps1 -SkipEngineBuild` exited `0`, producing `artifacts/0.71_exp/PS-Site-Simulator-Setup-0.71_exp.exe` (172,356,948 bytes, SHA-256 `ee5ecb5e6aeb8e0b6665947d14fdeb7c1942d69c50f4884b3565a7e18aed1d4c`), its `.sha256` receipt, and the companion `PS-Site-Simulator-0.71_exp-QEMU-Source.tar.xz`.
