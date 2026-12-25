# PS Site Simulator — Version History

Chronological release and build notes moved from [README.md](../README.md). Current overview, goals, parity ledgers, and build instructions live in [README.md](../README.md).

## New in 0.73_exp: multi-generation GE Multilin UR firmware & virtual RS-232

- **Two-stage native GE Multilin UR firmware hosts:**
  - Stage 1 (`native/g30-mpc860/g30_mpc860.c` -> `g30\g30_mpc860.exe`): MPC860 / VxWorks 5.3.1 host verified on G30 `5.92`, `5.90`, `6.06`, and `6.09` with self-test clear (`0x00000000/0x00000000`), exact live DSP metering, `PHASE UV1`/`OF1` response, 64 KB NVRAM persistence, and shared VLAN L3 (`192.168.1.1` ARP + ICMP + TCP `502`).
  - Stage 2 (`native/ur-mpc8358/ur_mpc8358.c` -> `g30\ur_mpc8358.exe`): MPC8358E / VxWorks 6.8 (e300 + FPU) host verified on G30 `7.66` (RS-232, TCP `502` on `192.168.1.1`, live metering `Ia=99.998 A` / `Va=120.000 V` / `Vab=208.000 V` / `P3=250000.0 W` / `F=60000 mHz`, `UR83` 524,296 B restart persistence), G30/G60 `8.80` (RS-232, `LivePanel`, `UR83`), and G30 `7.01` (RS-232 `0x0000=0x4131`, `0x0002=0x02BD`).
- **Auto-detecting firmware host & seeding:** `src/G30FirmwareHost.cs` detects MPC860 (`zlib@0x01D768`) vs MPC8358E (`zlib@0x000100`), selects the matching native host, uses per-generation seeding (with `2.5 s` / `3.5 s` post-ready settle delay and `1.8 s` backoff to avoid the `7.x`/`8.x` 3-strike Modbus write lockout), and lets `ur_mpc8358.exe` manage its own `UR83` CS3 persistence file.
- **Stateful MPC8358E I2C SFP emulation:** `ur_mpc8358.c` implements Freescale MPC8358E I2C2 with PCA9539 (`0x74`, SFP `MOD_ABS` present), PCA9548A (`0x70`, channel mux), and SFF-8472 SFP EEPROM (`0x50`, LC/RJ45 connector derived from CPU order-code letter `T`/`U`/`V`).
- **Virtual RS-232 & Publix Old Switchgear wiring:** added `VirtualUsbSerialServer` (USB/IP v1.1.1 CDC-ACM COM port via `usbip-win2` / `usbser.sys`, verified as live Device Manager `COM6` with EnerVista UR Setup) and `VirtualTechSerialCable` (RS-232 straight-through / null-modem / SEL-C662 matrix), plus Publix Old Switchgear RS-485 bus and URS-grounded voltage/amp profiles moved to the launch card.
- **Installer packaging & tests:** `scripts/emulator/build/build-installer.ps1` bundles both `g30\g30_mpc860.exe` and `g30\ur_mpc8358.exe`; `tests/G30FirmwareHostTests.cs` covers `5.92`, `5.90`, `6.06`, `6.09`, `7.66`, `8.80 G60`/`G30`, `7.01`, and `5.92` shared VLAN.
- **Open UR 7.x/8.x follow-ons (unmasked):**
  - `STORAGE MEDIA ALARM` (bit 98, word 3 `0x00000004`) across `7.01`/`7.66`/`8.80` comes from `UTL_SelfTestCompactFlashDosFS` (`/ata0a`, VxWorks `ataDrv` + DosFS), which is not yet emulated.
  - `EQUIPMENT MISMATCH` (`0x0800`, word 0 bit 11) persists on `7.66` (`0xC0000801/0x00000000`) and unprogrammed `8.80` (`0xC0002801/0x00000000` at 38 s).
  - `8.80 G60`: TCP `502` handshake (`SYN -> SYN+ACK`) succeeds on `UCC1`, but `FC 0x03` reply and DSP actuals (`dsp_h=0` at `38 s` / `5.56 B` instructions) remain open.
  - `7.01`: `qefcc` Ethernet driver binding (`qefcc0Resources`) and DSP actuals remain open.

## New in 0.72_exp: Red Lion Crimson 3.2 runtime & zero-admin Wintun VLAN

- **Red Lion live firmware host:** added `RedLionFirmwareHost.cs`, `RedLionVirtualEthSwitch.cs`, and custom `native/redlion-wpcap/` (`wpcap.dll`) Ethernet bridge supporting live Red Lion Graphite (`G15`/`G07`) and `DA70` connections and project downloads from Crimson 3.2.
- **Zero-admin Wintun virtual VLAN:** added `SiteVirtualLanSwitch.cs`, `WintunHostBridge.cs`, `WintunNativeBackend.cs`, `WintunServiceProtocol.cs`, and `WintunVlanService.cs` (`PsSimVlanService.exe`) so virtual devices can be reached on their programmed site IP addresses instead of localhost port forwards.
- **1:1 physical device buildouts:** added physical device models and test suites across the five site packs (Woodward easYgen 3500XT P1/P2, GC-3400XT, LS-612XT, LS-522, RP-3000XT, IKD1, EGCP-2, Legacy 3500; Beckwith M-7651A; GE Multilin G30, VersaMax Micro/Modular, QuickPanel+; SEL-700GT, SEL-751; Red Lion Graphite/DA70; Weintek cMT; Eaton Digitrip 520; Schneider Micrologic 5.0; Siemens WL ETU776 & SCALANCE; Digi WR21; Lantronix Xpress DR+; SCADALink RIO900; ORD MV switchgear).

## New in 0.71_exp

- **App icon, animated splash & startup diagnostics:** multi-resolution transparent synchroscope `.ico` (`src/AppIcon.ico`), borderless animated launch splash (`src/SplashWindow.cs`), `AppIconLoader` / `HeaderAccentFg` (`src/Shell.cs`), startup `ShutdownMode` fix, and diagnostics log path included in startup error dialogs (`src/App.cs`).
- **Centralized Control Room Rail UI:** unified across all five site packs (`MainWindow.xaml`, `Chrome.xaml`, `Navigation.cs`, `ExerciseHost.cs`, `EquipmentWorkspace.cs`) while preserving authentic hardware device replicas.
- **Always-ready Woodward XT HLE framebuffers:** `XtFirmwarePanel.cs` polls HLE framebuffers continuously when `MirrorActive` is enabled (`OrdWindow.cs` enables it on all 18 ORD panels) so RP-3000XT and controller displays render immediately without visiting each controller first.
- **Edged Chicago ORD live Comms page:** `OrdComms.cs`, `OrdCanBridge.cs`, `OrdLiveModbusPoller.cs`, and `OrdCommsView.cs` add CAN 250 kbps and Modbus TCP/IP 100BASE-TX charts, scopes, protocol decoders (verified Protocol 5016 EG3500XT and Protocol 5300 LS-612XT; Protocol 5023 GC-3400XT labeled unverified), per-block and site-wide scope filtering, a collapsible 18-controller fleet map, and `.pcap` / `.asc` export.
- **Edged Chicago ORD unified scope, MV switchgear & DA70 Remote Monitoring:** single header scope bar (`MV | PB-A | PB-B | PB-C | PB-D | Admin`), scope-filtered left Equipment list (`Navigation.PageVisibleFilter`) and 2-column Instructor Console, interactive 34.5 kV MV switchgear view (`OrdMvView.cs`, grounded in `Sitewide Overview.pdf` SH 101/104/105/106–113), and DA70 NGRL Remote Monitoring / PowerControl panel (`OrdRemoteMonitoring.cs`, Sites `21412` and `21438`).

Parity ledgers: Woodward **70.50%** and Beckwith **79.75%**. Walmart/Publix protection pickups and transfer timers remain unchanged. See [the 0.71_exp release record](releases/Release-0.71-exp.md).

## New in 0.63-exp: Walmart easYgen equipment workspace

The Walmart easYgen page is an equipment workspace around the existing controller face. A site tree selects the loaded generators, a GCC strip shows the door selector and one breaker pilot light, and the inspector, measurement, communications and event panes read the plant. The shared instructor console slides up as a bottom drawer and hides back into the lower edge instead of creating a second window. Selecting a site now opens the simulator directly on its supplied normal variables; the old named-exercise selector and its scheduled faults are no longer part of the launch flow. Protection pickups and transfer timers are unchanged. Woodward remains **70.50%** and Beckwith **77.25%**. See [the 0.63-exp record](releases/Ui-0.63-exp.md).

Artifact layout under `artifacts/0.63-exp/` matches 0.62-exp (`exe`, `packs/`, `toolkit/`, plus `tests/`, `tools/`, `build/`).

## New in 0.62-exp: captured easYgen startup test

Experimental build for testing captured easYgen startup beside the 0.61 panel. Publix and Walmart easYgen sessions boot the matching captured ROM and OS. Each ROM reads its captured NVRAM boot line and then waits on a serial-port register that still reads zero, so the kernel is not entered, the application is not placed, and the settings file is not applied inside the CPU. The menus and displays stay the existing replica. Protection pickups and transfer timers are unchanged. Woodward remains **70.50%** and Beckwith **77.25%**. See [the 0.62-exp repair record](releases/Repairs-0.62-exp.md).

Artifact layout under `artifacts/0.62-exp/` matches 0.61 (`exe`, `packs/`, `toolkit/`, plus `tests/`, `tools/`, `build/`).

## New in 0.61: captured controller OS per device

Publix easYgen P2 2.15-0_53419 uses the 8440-2088 OS, 1.10-5 build 48186, and that controller's application image. Walmart easYgen P1 2.15-0_53422 uses the 8440-2085 OS, 1.10-4 build 43344, which stayed byte-identical from application 1.16 through 2.17; the 2.15 package contains the application and no OS image. Each device keeps its own settings file with that pair. LS-6, Beckwith and the Publix Old G30 have no captured kernel and do not receive an easYgen OS. Boot continuation past that OS selection is the 0.62-exp startup test. The settings file is not applied inside the CPU. Woodward remains **70.50%** and Beckwith **77.25%**. Protection pickups and transfer timers are unchanged. See [the 0.61 repair record](releases/Repairs-0.61.md).

Artifact layout under `artifacts/0.61/` matches 0.60 (`exe`, `packs/`, `toolkit/`, plus `tests/`, `tools/`, `build/`).

## New in 0.60: Publix Toolkit live settings and event fidelity

While a Publix exercise is open, Toolkit on `127.0.0.1:666` (`CL05` / `CL0500`) can change Configure scalars and LogicManager equations; staged values apply into the plant profile on the next tick and stroke out without reconnecting. Event History (972) and Alarm Status (974) use a controller FIFO and Servlink ReadArray. Unresolved LM/AM browse bits answer false/0 instead of Error. Soft unload when 2839=No, measured generator PF, and Publix CSV load/PF wiring are included. Protection pickups and transfer timers are unchanged. Woodward remains **70.50%** and Beckwith **77.25%**. See [the repair record](releases/Repairs-0.60.md) and [Controller parity handoff](Controller-Parity-Handoff.md).

Artifact layout under `artifacts/0.60/` matched 0.59 (`exe`, `packs/`, `toolkit/`, plus `tests/`, `tools/`, `build/`).

## New in 0.59: diagnostics console and install-ready layout

Interactive runs open a minimized diagnostics console and write a session log under `%LocalAppData%\PS-Site-Simulator\logs\` (falls back to `logs\` beside the exe). Dispatcher and unhandled faults are recorded there; Publix Toolkit bridge warnings use the same channel. Automated `--verify*` / `--render*` runs log to file only (no console).

Artifact layout under `artifacts/0.59/` is install-oriented:

| Path | Contents |
|---|---|
| `PS-Site-Simulator.exe` (+ `.config`) | Application |
| `packs/` | Site packs |
| `toolkit/` | SID + Publix WSETs for the live Servlink bridge |
| `tests/` | Regression binaries and verify outputs (not for install; may hold a copy of the exe for CLR references) |
| `tools/` | Toolkit hosts and settings utilities (dev only; same engine copy when referenced) |
| `build/` | Pack staging caches |

Site packs, protection pickups and transfer timers are unchanged from 0.58. Woodward remains **70.50%** and Beckwith **77.25%**.

## New in 0.58: standalone easYgen XT controller runtime

Work landed on **0.58** (`scripts/build-version.txt`). Site packs, protection pickups and transfer timers are unchanged from 0.57. Woodward remains **70.50%** and Beckwith **77.25%**; simulator tests do not raise 0.75 items to 1.00.

Standalone controller work targets matching P2 application `EG3500XTP2 2.15-0_53419` and the Publix 208 V REV11 WSET. `XtControllerRuntime` owns settings, managers, panel mode, emergency, External/Off/Diesel/Gas engine sequences, shared idle/critical evaluators (limits ≥33 follow owned idle suppression), live `ApplyWorkingCopy`, Class C–F actions, GCB impulse/steady close with fail-to-close (`08.05`), and GCB synchronizer (dead-bus / live-bus / timeout latch on `08.30`, close gated while sync is requested). `SyncLimits` can read compiled bench parameters as well as site settings.

**Publix live Toolkit bridge (as of 0.58):** while a Publix exercise is open, `PS-Site-Simulator.exe` listens on `127.0.0.1:666` and feeds plant meters into Toolkit HOME/live process handles (Accounts login `CL05` / `CL0500`). Settings writes were rejected until 0.60. Requires `artifacts/<ver>/toolkit/` SID + voltage-matched WSET copies (staged by `scripts/build.ps1`). Bulk Save from Device and AnalogManager structure editing with Woodward.Sid still use `scripts/emulator/settings/start-xt-working-copy.ps1`.

The Toolkit working-copy host (`scripts/emulator/settings/start-xt-working-copy.ps1 -RunManagers`) mounts that runtime: instructor time advances through a full controller scan, and input scenarios can set `Measurements`, runtime `Conditions` and `Modes.PanelMode`. Settings-change still makes manager readbacks unavailable until save and process restart. Desktop Save from Device on the settings host was verified 17 September (export comparison in `artifacts/0.58/desktop-toolkit-retest/`). Servlink mixed known/unavailable grouped reads and TCP interrupt coverage are in place. AnalogManager Limit Switch, Ramp, Toggle and Delay A/B follow original-firmware leaf probes. Latched alarm masks 10279/10280/10282 are exposed; banks 10281 and 10316 stay unresolved pending evidence.

Validation so far: `scripts/emulator/tests/test-xt-manager-bench.ps1` and `scripts/emulator/tests/test-xt-toolkit-live.ps1`, working-copy host process suite (alarm/limit/input/save-restart), and the prior Ramp/Toggle full regression. Entry point for continuation: [Controller parity handoff](Controller-Parity-Handoff.md). Flexible-limit hardware protocol: [XT-Flexible-Limit-Bench-Protocol.md](xt/XT-Flexible-Limit-Bench-Protocol.md) (not yet run on the bench).

Still open without Jacob: fresh Toolkit diagnostic-log capture on 0.60; physical flexible-limit captures per the protocol; physical mask-word comparison; and the usual release retest before sharing a build. Desktop Save from Device already succeeded on the settings host (`Desktop\test.wset`, matching `EG3500XTP2 2.15-0_53419`, 4750 entries). Firmware build/item strings (930–980) stay unavailable until we have evidence of those values — do not invent them.


## New in 0.57: shareable home libraries

Destin names the 8 Sep economic run **LMM Run**. Publix launches on its own six-row home library from the 27 May 2026 analog and alarm export. Store numbers stay off trainee chrome. Protection pickups and transfer timers are unchanged. See [the repair record](releases/Repairs-0.57.md).

## New in 0.56: Destin 1362 telemetry exercises

Home library is the Destin-measured exercises plus five Edinburg 5809 rows from the 10 Sep 2026 exports: overnight 669 kW, LTP load management at 788 kW (52-M stayed closed), 21 Sep 2025 analog collapse at 846 kW, G1 fail-to-start 14 Jul 2026, and GGB fail-to-open 23 May 2026. Generic 900/950 kW walk-throughs are not listed. Publix has a separate six-row home library from the 27 May 2026 analog and alarm export: overnight 181 kW, isolated supply, 52-M fail-to-open, 86 lockout, rupture basin, and engine failure. See [Destin telemetry 0.56](releases/Destin-telemetry-0.56.md), [Edinburg telemetry 0.56](releases/Edinburg-telemetry-0.56.md), [Publix telemetry 0.56](releases/Publix-telemetry-0.56.md) and [the repair record](releases/Repairs-0.56.md).

## New in 0.55: Trends follows the chrome theme

Site → Trends measurement charts use PanelBg, TextFg, MutedFg, SubtleBg and PanelBorder instead of a hardcoded light page, so dark mode is readable. Series colours stay distinct. No simulation behavior changed. See [the repair record](releases/Repairs-0.55.md).

## New in 0.54: per-device comms faults

Instructor path faults on drawing 102850 take individual Destin Ethernet and CAN drops. HMI RJ45 / Modbus master or IES-AAS-1 SCALANCE loss marks every Network lamp OFFLINE, holds last-good HMI meters, and writes **Aggregator Comms Loss** on the chrome sequence-of-events list only — not on easYgen, LS6 or Beckwith. A single RJ45 isolates that slave. CAN2 / IKD1-1 / IKD1-2 drops No-ACK that node and freeze load-share or Ext DI. Drawings 102850 and 102181 both have two IKD modules. See [Comms 0.54](releases/Comms-0.54.md).

## New in 0.53: recovery and SEL panel corrections

The application and both site packs build together. Publix uses the two-line SEL-700GT face with D05 site labels and verified QuickSet front-panel settings. Generator-failure recovery and mains-alarm sequencing have additional regression coverage. Keep the `packs` folder beside the executable. See [the repair record](releases/Repairs-0.53.md).

## Added in 0.46: Publix operator panels

The Publix control compartment follows the REV5 D04/D05 arrangement, with rotary switch positions, a two-line SEL-700GT panel, and a Weintek housing around the live HMI. SEL navigation includes sixteen-character scrolling and the documented main-menu order. See [the UI changes and remaining limits](releases/Publix-0.46.md).

## Added in 0.45: Walmart / Publix launch selection

Choose Walmart to open the existing 100 ms/LTP/STP trainer, or Publix for a separate CAT C15 single-generator simulation. Publix defaults to 208 V LTP, with 480 V and OTT choices, imported easYgen P2 settings, hardwired controls, and an SEL QuickSet settings browser. The 208 V OTT profile is derived from the supplied transfer-selector difference. Publix is an initial sequence model; complete P2/SEL protection, native panels and HMI parity remain open. See [the implementation and evidence record](releases/Publix-0.45.md).

## Cursor handoff and reference library

Current controller-parity continuation record: [Controller-Parity-Handoff.md](Controller-Parity-Handoff.md). Older snapshot handoff: [references/CURSOR-HANDOFF.md](../references/CURSOR-HANDOFF.md). The [reference library](../references/README.md) contains the source documents, manuals, settings, HMI material, analysis and verification records collected for this project, with provenance and checksums.

## New in 0.44: HMI state and alarm enable

Overview and Generator Status show the easYgen **10202** operation mode through the Destin Weintek GEN_STS map — Auto Ready only when the controller is actually `13253`. Current Alarms lists every latched operator alarm: **active is red**, **acknowledged stays grey**. Beckwith 25 sync-check is omitted (permissive, not a trip). Launch is instructor; View → Instructor mode is still there.

As-left **Enabled** is unchanged: Always pickups can assert anytime a real analog exists; **87.70** pickups wait for engine monitoring. AnalogManager min/max track no longer starts at 0 V, so Last Crank Low DC does not appear on a stopped set. See [the 0.44 record](releases/Woodward-0.44.md).

## New in 0.43: site ECM DTCs change that engine

On LTP/STP the Fault catalog lists the PSI 32L diagnostic trouble codes from [manual 7610017-4](https://psiengines.com/wp-content/uploads/2024/12/7610017-4-32L-Diagnostic-Manual.pdf). On 100 ms it lists the Volvo D16 J1939 SPN/FMI pairs from the site fault-code spreadsheet. An active shutdown or derate code kills that engine, ignores speed bias, and asserts **05.13 Red stop lamp**. Loaded **J1939 Red alarm 15115** is Class F / 0 s, so that easYgen trips GCB before the dead engine is motorized. Derate also asserts 05.16. MIL-only codes light the amber lamp. Each site omits the other engine's list. See [the 0.43 record](releases/Woodward-0.43.md).

## New in 0.42: every detectable fault is injectable

Instructor **Faults** and Conditions → **Fault catalog** now list the detections the loaded devices actually have: utility loss and quality, generator electrical and engine faults, every easYgen and LS-6 discrete input, Beckwith IN/VIN overrides, Woodward J1939 lamps and timeouts, and the AnalogManager SPNs the selected site's ECU publishes. Destin (100 ms) ECMs are Volvo D16 TWD1673GE. 5809 (LTP/STP) ECMs are PSI 32L — DEF and Volvo T4F aftertreatment stay on Destin only. Individual DM1 SPN/FMI codes are not in the site evidence, so they are not invented. J1939 analogs stay unavailable until the instructor publishes a value. See [the 0.42 record](releases/Woodward-0.42.md).

## New in 0.41: preferences that persist

The app now keeps per-user preferences in `%APPDATA%\PS Site Simulator\settings.json`, read on launch and written on close. It remembers the theme, the main window's size, position and maximised state, the session mode, and whether the instructor drawer was open. The default theme is **Match Windows**, following the system light/dark setting; `View -> Theme` can pin it to Light or Dark instead.

Saved placement is checked against the current displays before it is used, so unplugging a monitor cannot strand the window off screen. No simulation behavior changed; parity is unchanged. See [the 0.41 record](releases/Woodward-0.41.md).
## New in 0.40: the Beckwith runs its own logic

Every function the M-7651A export enables is now executed. The relay's **IPS logic netlist runs** instead of only being drawn: all sixteen circuits, with And/Or/Not/Latch gates and rise-fall delays. That replaces two pieces of guesswork. The **profile is now selected by the relay's own recovered logic** — no jumper selects P1/LTP, IN11 selects P2/STP, IN12 selects P3/100 ms CTT — which matches the AAS drawing note exactly. And the **backup parallel protection is the relay's own circuit**, not an assumed watchdog time: the established source is opened as soon as both auxiliaries agree, and both sources trip if the parallel persists. Closed-transition overlap is now 60 ms rather than 75 ms as a result.

Six element families that were enabled in the files but never executed now run: **25** sync check, **32** directional power, **67P/67N/67Q** directional overcurrent, and **27PP/59PP** phase-to-phase voltage. Directional elements need a current angle, so a secondary injection reports them unresolved until the instructor supplies one.

The app now opens on a **home screen** with a library of exercises rather than dropping straight into the simulator — which had been opening on an empty page because of a tab-template defect. There are **menus and keyboard shortcuts**, an **instructor/trainee session mode**, a **detachable instructor console** that can drive the exercise from a second screen, an **HTML after-action report**, an **in-app reference**, and **light and dark themes**. Device replicas keep their real colours in both themes.

Two sequence-of-operation corrections came out of the CD sets. The **ATS mode switch** had the wrong sense: ATS ON selects the LS-6 backup circuit for a *temporary* generator, so ATS OFF is the normal installed-generator position and no longer blocks either store's transfer. And **load management and load curtailment are now distinct**, as the CD set defines them — load management is sustained long-term parallel, while curtailment parallels and then automatically opens 52-M for blipless isolated operation. Ending load management ramps the generators down before opening 52-GT, with 52-M held closed throughout.

Beckwith parity is tracked separately from Woodward for the first time, at **77.25%**, scored against the same rubric. The 12 May 2026 commissioning report measured the physical relay across nine elements, and all twenty-six imported P1 setpoints match it, so setpoint import, overcurrent 50/51, directional power 32 and frequency 81 are compared against hardware rather than against the simulator itself. Woodward parity remains **70.50%**. See [the 0.40 behavior record](releases/Woodward-0.40.md) and [the Beckwith parity score](Beckwith-parity-score.md).

## New in 0.39: 5809 Beckwith P1/P2/P3, STP, coolant DI11, Red Lion HMI

Selecting **LTP**, **STP**, or **100 ms CTT** now changes jumpers, lamps, and live Beckwith setpoints together. LTP and STP load Walmart 5809 as-left G1/G2/LS-6, wiring, and the May 12 5809 M-7651A CSV: **P1 green / IN3**, **P2 amber / IN11**, **P3 red / IN12**. LTP P1 50ABC is 9.00 A / 0.10 s; 51ABC is 5.00 A IEEE Extremely Inverse TD 0.80 as tested. 100 ms restores Destin P3. G1/G2 DI11 are independent NC low-coolant contacts. ECU red stop lamp 05.13 follows the instructor J1939 state. The 5809 operator HMI is a **10" Red Lion Graphite** with the same pages as the Destin EBPro replica; Destin RP/HMI files are not shown in 5809 mode. Destin remains the startup plant.

Woodward parity progress remains **70.50%**. Simulator tests cannot raise 0.75 items to 1.00; physical-controller comparison is still required for 100%. See [the 0.39 behavior record](releases/Woodward-0.39.md).

## New in 0.38: LTP loads Walmart 5809, 100 ms restores Destin

Selecting **LTP** now applies the Edinburg 5809 as-left plant: 650 kW G1/G2, 1300 kW LS-6, 0.12 s response, live Flag 3, 5809 wiring, Beckwith IN3 on (jumper PR-TB3/PR-TB4). Selecting **100 ms CTT** restores Destin 1362: 625 kW, 0.09 s, Forced-False Flag 3, Destin fuel AI, IN3 off (jumper PR-TB1/PR-TB3). The easYgen, LS-6 and RP panels follow the selected site. Destin P1 50/51 setpoints are 0.10 A / 0 s, so live protection stays on Destin P3 until the 5809 `.sup` is imported. Destin remains the startup plant. STP is not implemented. The 5809 HMI project is not loaded.

Woodward parity progress remains **70.50%**. Simulator tests cannot raise 0.75 items to 1.00; physical-controller comparison is still required for 100%. See [the 0.38 behavior record](releases/Woodward-0.38.md).

## New in 0.37: load-share mailbox, unconfirmed GT ST, RP reconnect

easYgen kW/kvar sharing now uses a 9921 mailbox: a lost CAN peer freezes, then drops after three periods. 52-GT short-time no longer times until the instructor confirms the study value. The RP-3000XT keeps auto-connect settings in the scenario and reconnects after a link-down.

Woodward parity progress is **70.50%**. Simulator tests cannot raise 0.75 items to 1.00; physical-controller comparison is still required for 100%. See [the 0.37 behavior record](releases/Woodward-0.37.md).

## New in 0.36: faster tests and instructor LTP vs 100 ms CTT

Regression no longer has to run every suite one after another: independent test processes run in parallel, and idle LS6 scans follow the 20 ms event timer instead of every millisecond. Contact overlap and breaker travel still use 1 ms ticks. A GPU would not speed this discrete model.

Instructors can select **100 ms closed transition** (Destin default) or **long-term parallel** from Utility & transfer. LTP keeps 52-M and 52-GT closed for peak shave and for return from isolate, and it blocks the 100 ms Beckwith parallel trip. System Isolate still opens the main. Destin remains the installed plant; this is not a 5809 profile apply.

Woodward parity progress remains **68.00%**. See [the 0.36 behavior record](releases/Woodward-0.36.md).

## New in 0.35: Walmart 5809 LTP comparison

The Edinburg commissioning package is now a second executable profile: 650 kW G1/G2 as-left files, 1300 kW LS-6, 0.12 s tie response, and live Flag 3 load-setpoint selection when SCS is Online and MSS is Baseload. LDSS enable stays Forced False on both sites. Applying 5809 G1 onto Destin wiring latches GEN1 DI11 as Class F low coolant. Destin remains the installed plant.

Woodward parity progress is **68.00%**. See [the 0.35 behavior record](releases/Woodward-0.35.md).

## New in 0.34: loaded site wiring

LS6 and easYgen plant terminals now follow `data/walmart-1362/site-wiring.json` rather than Walmart index literals. The installed Destin map is unchanged, and remounting that map is covered by LS6, generator I/O, and front-panel checks. Window identity labels also come from the wiring file.

Woodward parity progress is **67.75%**. See [the 0.34 behavior record](releases/Woodward-0.34.md).

## New in 0.33: startup repair and member-specific communication faults

The UI verification launch no longer fails when its optional report filename is omitted. Normal startup and the live-clock path are verified separately. LS6 communication exercises can now select an easYgen, GC, or LSx device number and independently remove its CAN, Ethernet A, Ethernet B, or Ethernet C data while other members remain healthy. The selected-member state reaches the native load-share fault signal and the member-specific diagnostic lamp.

Woodward parity progress remains **66.25%**. This work expands the already settings-driven communication-supervision capability but does not move it above the rubric's 0.75 ceiling without a physical controller or authoritative network trace. See [the 0.33 behavior record](releases/Woodward-0.33.md).

## New in 0.32: LS6 member diagnostics and parity score

The LS6 multi-unit diagnostic screens now list the individual easYgen, GC, and LSx members. Each row reproduces the controller state priority and uses green, yellow, red, or black indication, including yellow/black and red/black twinkling for the applicable communication failures. The local LSx uses its loaded CAN node ID.

Woodward parity progress is **66.25%** under the versioned evidence rubric. Run `scripts/emulator/build/report-parity.ps1` to recalculate the total and category scores from `data/woodward-parity.json`. The full build rejects a stale scorecard version or invalid weights. See [the score method](Woodward-parity-score.md) and [the 0.32 behavior record](releases/Woodward-0.32.md).

## New in 0.31: LS6 interface supervision

The LS6 now models independent CAN 1 and Ethernet A/B/C communication paths. The native CANopen alarm uses settings 3150–3154 and supervises only the receive PDOs enabled by the loaded profile. Ethernet broadcast-storm protection uses 3174–3178, while redundant CAN/Ethernet A and Ethernet B/C targets use 5017–5021 after a completed System Update. The interface page reports the selected load-share network, active/missing RPDOs, path data state, and Ethernet address mismatch. Native 2.11 firmware signal numbers now separate load-share diagnostics from operating-range reasons.

See [implemented behavior and remaining work](releases/Woodward-0.31.md).

## New in 0.30: LS6 communication management and dead-bus arbitration

The LS6 now performs the documented 30-second System Update teach-in, tracks saved and valid easYgen, LSx and GC member counts, and publishes the native Layer 1/Layer 3 missing-member and added-device targets. Its diagnostic screens show the live constellation, update timer and common 08.17 mismatch. Dead-bus arbitration gives easYgen requests first priority, then the lowest-numbered LSx, and gives CBA priority over a simultaneous local CBB request. Instructor controls can reproduce membership changes and competing close requests. The Windows app continues to start with the AASB ATS Mode selector OFF.

See [the 0.30 behavior record](releases/Woodward-0.30.md).

## New in 0.27: Woodward LS6 execution

The imported System Isolate request now drives synchronized generator transfer, hold, and qualified utility return. LS6 free alarms and flexible limits execute with device targets, native RP acknowledgement, Class D/F breaker actions, and live free-alarm delay/self-acknowledgement editing.

See [Woodward behavior, verification and remaining work](releases/Woodward-0.27.md). Complete Woodward parity remains unverified.

## New in 0.26: cabinet-door fidelity and controls

The AASB and GCC cabinet pages now follow the shipped elevations more closely: a live M-7651A UPR face, separate 2C 52-M compartment, corrected selector legends, and complete, functional easYgen-3500XT buttons. SCS, MSS/MCS, SDS, ATS Mode, E-stop and GCS positions are preserved in scenarios and wired to their modeled WW01 / generator DI paths. Full LS6/IKD ownership and ERMS trip circuits remain incomplete.

See [implemented behavior and limits](releases/Cabinet-doors-0.26.md).

## New in 0.23: active power mismatch and 08.35

Generator (2920 → 06.29) and mains (2930 → 07.16) active-power mismatch against load setpoints when power control / Import-Export apply; instructor GGB fail-to-open 08.35. Import/export limit stages and mains PF remain Off.

See [implemented behavior and limits](releases/Easygen-0.23.md).

## New in 0.22: MCB-failure emergency initiation

Instructor MCB fail-to-close (08.07) starts emergency when 3408/2620 allow Class A/B; 08.08 fail-to-open latches without start. Holds until ACK then settles. Physical close-attempt counters and 2839 remain deferred.

See [implemented behavior and limits](releases/Easygen-0.22.md).

## New in 0.21: remote ACK, GGB fail, diagnostics and Last startup

Instructor remote acknowledge (04.14 → Ext. ACK) and GGB fail-to-close (08.34), centralized alarm bits 01.08–01.10, panel diagnostic pages that previously showed “No measurement available”, and Startup-in-mode Last persistence across Reset. Nonlinear AI, LDSS and PID/derating control remain deferred (site Off / Forced False / Linear-only).

See [implemented behavior and limits](releases/Easygen-0.21.md).

## New in 0.20: J1939 DEF analogs, LS-5 power and flex-limit fallback

Instructor ECU/J1939 DEF tank level/temperature (AM 09.08/09.09) default unavailable; plant binds 10.56/10.64–10.66; flexible limits 25–32 honor FallbackMs. Nonlinear AI, derating and unused remote bits stay deferred.

See [implemented behavior and limits](releases/Easygen-0.20.md).

## New in 0.19: manager data sources for site equations

QV/FRT/VDE monitoring is Off in the supplied files, so this build binds the densest live manager sources instead: system power analogs 10.62/10.67 for the AM load chain, External DI 5-7, Syn. MCB 04.21, remote control bit 04.44 and key activation 04.64. J1939 tank-level 09.08 stays unknown.

See [implemented behavior and limits](releases/Easygen-0.19.md).

## New in 0.18: critical restore and command variables

Critical mode now restores generator-side GCB state when emergency ends while critical continues (4100=No opens without unload; 4100=Yes restores the captured prior state), with a cooperative dead-bus hold. Engine/busbar command variables 03.06-03.08, 02.06-02.08, 04.24 and 04.28 are bound from plant state. 04.14 and 08.34 stay false where no honest path exists.

LS6-owned MCB/GGB transfer and GGB fail monitors remain open; see [implemented behavior and limits](releases/Easygen-0.18.md).

## New in 0.17: mains alarm and decoupling

Each easYgen now runs mains over/under voltage and frequency alarm stages, phase-shift and df/dt monitors, and the 07.25 decoupling aggregator with configurable GCB/MCB ownership. Conditions adds phase-shift and df/dt injection; Diagnostic -> Mains decoupling shows the live status.

QV, FRT, VDE-4105 and linked-breaker ownership remain open; see [implemented behavior and limits](releases/Easygen-0.17.md).

## New in 0.16: mains qualification and emergency operation

Each easYgen now uses its own mains voltage/frequency limits, hysteresis, selected voltage phases, failure delay, inhibit logic and settling timer. Conditions includes independent mains sensing inputs, and the native Mains page shows the individual measurements. Critical setting 4101 interrupts existing emergency loading for its configured interval, then the GCB must synchronize again.

The new emergency and mains scalar settings are editable through their native menus. Local sensing remains separate from LS6 and physical utility power. Full linked-breaker ownership and mains protection remain open; see [implemented behavior and limits](releases/Easygen-0.16.md).

## New in 0.15: idle and critical operation

Idle requests now control engine speed, hold the speed bias at its initial position, inhibit GCB closing and apply the documented low-protection masking and recovery delay. Critical operation uses its own request and postrun timer, preserves original alarm targets and restores shutdown action when postrun begins. The engine's idle speed and command response are configurable in Conditions.

Native idle and critical scalar settings are editable with the required code level. The supplied files leave their manager requests disabled. Complete linked-breaker transitions and revision-specific validation remain open; see [behavior and limits](releases/Easygen-0.15.md) and [remaining easYgen work](Easygen-parity-closeout.md).

## New in 0.14: counters and maintenance

The easYgen counter page now shows operating hours from the configured Internal or ECU/J1939 source, period of use, starts and energy. Presets require a separate apply action. Maintenance hours and days have separate countdowns and resets; alarm acknowledgement does not reset an overdue interval.

ECU hours and message loss are configurable under Conditions. Counter totals survive exercise resets and scenario save/load. See [behavior and remaining limitations](releases/Easygen-0.14.md); exact counter triggers, RTC/nonvolatile behavior and firmware comparison remain open.

## New in 0.13: gas-engine sequence and motoring

Gas mode now executes starter turning, ignition delay, minimum ignition RPM, gas-valve delay, firing-speed release, failed attempts, restart blocking and ignition post-burn. Commands 03.02, 03.04 and 03.28 remain separate from mechanical starter, spark and valve faults.

**Setup -> Conditions -> Generator 1/2 -> Controller terminals -> Gas engine and starter** contains the new physical inputs. Starter cranking speed and motoring demand are configurable plant assumptions. A gas generator can remain rotating and excited after losing combustion while paralleled; its negative kW reaches the existing reverse-power protection settings.

The supplied profiles remain Diesel/External. Gas operation requires the appropriate RPM source and controller configuration. See [implemented behavior, assumptions and remaining work](releases/Easygen-0.13.md). Full easYgen parity remains unfinished.

## New in 0.12: external engine operation with start/stop logic Off

Off mode keeps the external engine drive separate from the easYgen operational request. The configured start request controls loading/unloading; monitoring feedback and its timer control speed-related protection. Local starter, fuel and stop outputs remain disabled, and easYgen STOP does not stop the external engine.

The instructor's **Run external engine independently** input drives this mode. The original diesel manager equations are preserved: changing the mode alone does not invent the PLC feedback needed by an Off configuration. Start/stop mode can be changed through the panel while the engine is stopped and GCB is open. See [behavior and limitations](releases/Easygen-0.12.md).

## New in 0.11: easYgen breaker controls

GCB close pulses, steady output, automatic unlock, closing-attempt limits and open-feedback supervision now read the controller settings. Aux B remains independent of actual breaker position. Native 50BF and synchronization alarms follow their enable, timing, class and reset settings; 50BF remains disabled in the supplied site files.

**Setup -> Conditions -> Generator 1/2 -> Controller terminals** includes independent GCB fail-to-close and fail-to-open controls. Reset preserves the physical faults. The manual and immediate-open LogicsManager commands also operate the GCB through its release and synchronization checks.

See [implemented behavior, assumptions and remaining work](releases/Easygen-0.11.md). Full easYgen parity remains unfinished.

## New in 0.10: engine protection and TEST operation

Each easYgen now applies its overspeed, underspeed, speed/frequency mismatch, failed-shutdown, unintended-stop, battery and charge-alternator protection settings. Instructor controls provide separate physical engine faults, RPM measurement faults and DC inputs. Fault reset preserves those inputs.

Timed TEST uses its configured duration and return mode; loaded TEST requests synchronized GCB closure. Class C/E shutdowns finish unloading before the site-forced STOP opens the breaker. Missing measurements interrupt both pickup and dropout timing.

Open **Setup -> Conditions -> Generator 1/2 -> Controller terminals -> Engine faults and measurements**. See [implemented behavior and remaining work](releases/Easygen-0.10.md). Full easYgen parity is not established.

## New in 0.9: easYgen operating modes and engine sequence

**Setup -> Conditions -> Generator 1/2 -> Controller terminals** includes the generator control switch and external run/stop inputs. Loaded LogicsManager equations determine forced mode and start requests. A forced mode blocks the panel mode keys. TEST “Breaker access” allows manual, synchronized GCB operation.

Diesel starting now uses each controller's auxiliary prerun, preglow, firing-speed detection, crank time, rest time, attempt count and start-failure settings. Resetting a start-failure alarm permits another timed cycle; it does not repair the injected fault. Engine-monitoring delay and the Enable GCB manager gate closure. Stopping and restart blocking use the loaded timers.

The P2 example selects External start/stop. Its simulated external engine is separate from the Woodward diesel sequence and has its own instructor controls. Complete external engine-controller behavior is not established.

Supported engine timing and I/O scalar settings can be edited for the current session at the required access level. See [implemented behavior and remaining work](releases/Easygen-0.9.md). Full easYgen parity is not established.

## Navigation and RP1

| Group | Pages |
|---|---|
| Site | Site HMI, One-line, Trends |
| Equipment | RP-3000XT, easYgen 3500XT, Beckwith M-7651A |
| Diagnostics | Synchronizing, Protection, Transfer status, Woodward logic, Beckwith logic |
| Setup | Conditions, Controller files, As-left settings |

The instructor controls remain visible. Groups remember the last page. Generator settings-file actions have moved to **Setup -> Controller files**.

**Equipment -> RP-3000XT** opens RP1 connected to the LS6. Touch its blue LCD keys to navigate; Home returns to the device home screen. The lower-left arrow opens the device list, where GEN1 and GEN2 are also available. Their menus and edits are shared with the local easYgen panel. LS6 setting writes and manual operation remain unavailable. See `releases/Remote-panel-and-navigation-0.7.md` for the verified scope.

## New in 0.6

- GT opens after protective trips remove all healthy connected generator supply. A healthy remaining generator keeps GT connected.
- Study-based Main, GT and generator trip units time the same current contributions as the controllers. Each has a local trip reset and retains long-time heating.
- The vertical Beckwith panel has native navigation, active-profile overcurrent edits, timed RESET and custom LED equations.

Start with `Conditions -> Breaker trip units`, `Conditions -> Current coordination`, or the **Beckwith** tab. GT short-time uses the provisional assumption **0.1 s, I²t ON** because the study's printed delay is inconsistent. The full settings and panel implementation is still incomplete. See `releases/Coordination-and-Beckwith-0.6.md` for sources, controls and limits.

## Fault reset and protection

Faults now has separate **Switchgear: acknowledge / reset** and generator reset buttons. They preserve the exercise clock, fault inputs and event history. Correct the fault and reset its target to resume operation. Persistent switchgear conditions time and trip again. Active Woodward conditions remain acknowledged and latched until they drop out; non-self-acknowledging alarms then require another reset.

**Protection** shows generator and Beckwith stage measurements, pickup, delay, action and status. **Conditions** includes protection test inputs for each generator and Beckwith secondary-injection exercises. Test values feed protection only and remain set until cleared, including across Restart exercise. The normal physical meters continue to follow the electrical model.

Aux A follows breaker position; Aux B is opposite. Beckwith reads Aux A, while the LS6 reads Aux B according to the drawings. Their fault switches operate independently. See `releases/Protection-0.5.md` for implemented functions, source settings, reset behavior and remaining limitations.

## Run

Extract the release ZIP and open `PS-Site-Simulator.exe`. Keep `PS-Site-Simulator.exe.config` beside it. Windows with .NET Framework 4.8 is required. The application is self-contained with respect to site data and artwork: EBPro, ToolKit, IPScom, virtual COM drivers, network adapters, a server and internet access are not required. It does not communicate with equipment. The build is unsigned; company application policies still apply.

## Woodward panel and controller files

The **Woodward** tab has the easYgen-3500XT physical keys and a live LCD. Choose Generator 1 or Generator 2; each keeps its own menu location. Use the bezel keys to select Parameter, Next Page, customer screens and alarms. Home returns directly to the main screen.

**Load .wset** detects P1/P2, reads the file's firmware identity and opens its settings for inspection. **P2 example** opens the supplied Publix 480 V controller file. **Use on this generator** installs a compatible controller configuration and restarts the simulation. Ratings, the supported LogicManager/AnalogManager paths, regulator settings, synchronizing windows and the home display then come from that file. **Restore site settings** returns both generators to the Walmart P1 files.

Loading a controller does not replace the site wiring or LS6 configuration. Nominal voltage must match the current 480 V site. Imported files and panel edits last for this application session; scenario JSON does not yet save controller replacements.

The instructor sidebar now has collapsible Clock, Transfer, Load, Load Shed and Fault sections. Most settings are readable at code level 0. For supported front-panel edits, Parameter -> Password accepts the simulator commissioning code **0003** through Enter, the bottom +/− keys and Enter again. Up/Down selects a parameter; Enter starts/commits editing; Back cancels it. **0001** provides basic access. Temporary access algorithms are not implemented.

Configuration frequency/voltage targets and home display options are editable. Native setpoint trims are available on Next Page -> Setpoints -> Setpoints generator when the configured control source permits them. Unimplemented parameter writes remain read-only.

See `releases/Front-panel-0.4.md` for the verified navigation paths, file-import scope, mode behavior and remaining screen differences.

## Synchronizing

Each generator retains its own phase position and uses its own governor and AVR bias to match the live bus. The first generator can establish a dead bus; the second must meet its configured phase, slip-frequency and voltage limits. GT and the utility main have separate LS6 limits. Closing commands include the configured breaker lead time, and the contacts take a finite time to close.

An outage during cooldown leaves the engines running. Their phase positions, temperatures, runtime and regulator states continue from before the outage. They must reconnect and synchronize before GT restores load. Recovery time depends on their actual state; there is no fixed synchronizing countdown.

The **Synchronizing** tab shows the two GCBs, GT and main: phase angle, slip, source/reference voltage and frequency, individual generator biases and close limits. **Conditions -> Synchronizing** sets initial phase positions, physical breaker closing times and phase-response calibration. Initial phase changes take effect on reset. The sequence-of-events CSV includes phase, slip and voltage difference at live contact closure.

To reproduce a cooldown outage: fail utility, wait for isolate supply, restore utility, wait for qualification and return transfer, then fail utility again while the engines are cooling. Watch the GCBs and GT on the synchronizing screen. A manual speed bias on one unloaded engine during cooldown creates a larger phase difference; clear that override to let automatic synchronizing resume.

## Operating controls

1. Start on **Site HMI**. This reproduces the Walmart EBPro overview and generator pages using native text, meters and wiring, with the project's breaker icons and help artwork. Click a generator or use the original bottom navigation.
2. Open **Conditions -> Site & utility**, enter **860** for the load baseline, and select **Apply changes**. The included `Scenarios/860-kW-store.json` sets this up through **Load scenario**. Utility voltage and load now vary. Utility frequency remains exactly **60 Hz** unless **Enable utility frequency fault** is checked.
3. **Load patterns** configures the clock, reference hour, daily activity, HVAC and refrigeration cycles, freezer-door events, background variation and power factor variation. The baseline is the center of demand at the reference hour, not a guaranteed instantaneous reading. Choose **60×** to explore a day faster. Pattern seed plus reset makes comparisons repeatable.
4. Select **Run unloaded** to watch generator RPM and voltage rise. On each generator's Conditions page, set desired frequency/voltage, or enable manual speed and voltage bias. Bias limits are **±90 RPM** and **±5% of rated voltage**, and can be reduced in **Engine response**.
5. Select **Run with utility** for a sustained controller exercise. RPM/frequency follow the infinite bus. Speed bias changes real power; excitation bias changes reactive power. Default imported control targets approximately **20 kW utility import** and **unity generator PF**, within the configured limits. Enter generator kW overrides, desired kvar, or signed PF targets; select the target mode and apply. Positive kvar/PF is lagging, negative kvar/PF is leading. Measured PF is displayed as a magnitude; kvar carries the direction.
6. Select **Run isolated**. Engine/governor and AVR response regulate the common frequency and voltage; generators supply and share the load's required kW/kvar. A grid-mode desired kvar setting cannot remove the isolated bus reactive load requirement. Step the load and inspect the recovery.
7. **Trends** shows the last ten simulated minutes of load, voltage, frequency, kvar and both biases. **Export measurements** saves up to thirty minutes of one-second samples. All meter values derive from the same balanced three-phase model; current is calculated from voltage and complex power rather than independently forced.
8. **Save scenario** saves entered conditions and generator controls. **Load scenario** applies them live. **Restart exercise** clears injected mechanical faults/lockout and restarts the pattern, retaining configured conditions and generator targets. Clear manual overrides before comparing automatic control. The utility frequency fault is a saved condition and remains enabled until explicitly unchecked.

The three **Run…** buttons reset and hold an instructor-selected connection for controller exercises. They suspend the site's transfer sequence and parallel watchdog; generator and relay measurement protections remain active, and they do not imply that the actual retail ATS remains paralleled indefinitely. **Restart exercise** returns to the site sequence.

## Site sequence and load shedding

Use **Fail utility**, **Restore utility**, **Start curtailment**, and **Return to utility** for the site sequence. Test breaker opening failures and stuck auxiliary feedback with the instructor controls. **Export CSV** below the tabs saves events.

Load shedding now executes the imported **LS6** expressions and output ownership. Utility loss alone does not shed load. Relay 1 follows the configured overload alarm and GCB-dependent holding latch; relay 2 follows synchronization with its configured off-delay. **Woodward logic** shows the live path. Set the actual demand assigned to each shed relay; the default is zero, and there is no assumed 20% reduction.

## Settings used by the running model

The exported Beckwith setpoints supply 22,329 scalar entries across global settings and five profiles. Active P3/100ms supplies the implemented relay protections. Stored inactive profiles are not executed.

`data/walmart-1362/setting-coverage.csv` inventories all 33,577 Woodward, Beckwith and breaker entries with conservative coverage labels. A stored setting or parsed manager expression is not proof of a working controller function. Regenerate the inventory with `scripts/emulator/data-tools/export-coverage.py`.

- AL GEN1, GEN2 and LS6 files supply 11,207 searchable setting rows and compiled LogicManager/AnalogManager definitions.
- The generator model evaluates imported P/Q enable logic, F/V release logic and thresholds, target selectors and analog expressions, F/V/P/Q target ramps, PID gains, active-power limit, and reactive/current target limits.
- Active/reactive load-share enable settings, CAN period, static segment and gains influence the sharing model. Each unit's own voltage and speed regulators drive the electrical model.
- GCB and LS6 synchronizing read the configured phase/slip/voltage windows, source ranges, dead-bus permissions, dwell, closing lead and timeout. Generator phase control uses the configured capture frequency and proportional-gain multiplier.
- Source-defined ratings and thresholds are separate from adjustable physical assumptions: governor/AVR response, inertia, native engine/exciter droop, acceleration, thermal response and synthetic disturbances.
- `Settings` retains the full source snapshot for inspection. Scenario overrides do not modify the original settings files. `IPS logic` renders the Beckwith source diagrams as read-only references.

## Accuracy boundary

Complete Woodward and Beckwith controller equivalence has not been established. Exact PID scaling, synchronizer dynamics and load-share gain placement need comparison with the site's firmware and recordings. The current Woodward manual's load-sharing diagram and prose differ in gain placement; this model follows the prose weighting and records that assumption.

Full start permissives, conditioned external I/O, sufficient-generation/bypass logic, LS6 protection, Beckwith directional-power/IPS logic, profile switching and portions of generator alarm behavior remain incomplete. The both-generators requirement and breaker-failure watchdogs remain assumptions. Physical closing times are configurable and default to the controller's configured lead times; the model assumes the close coil can be cancelled if its permissive is lost. Extreme faults, voltage collapse, harmonics, phase imbalance, relay coordination and motor inrush are not validated. Gray HMI alarm lamps do not prove a healthy protection function.

See `releases/Front-panel-0.4.md`, `releases/Synchronization-0.3.md`, `releases/Settings-fidelity-0.2.md`, `releases/Electrical-model-0.2.md`, `Verification.md`, and **About** for source details and coverage. The HMI is a reconstruction of the supplied project. ToolKit navigation is not replicated. The Woodward front-panel implementation covers the documented main navigation and settings hierarchy; deep-menu ordering, specialized diagnostics and complete mode/alarm behavior still require validation against the exact controller revision.

## Build

Run `scripts/build.ps1` in PowerShell. The installed .NET Framework 4.8 compiler builds the app in the versioned `artifacts` folder, checks the parity ledgers, and runs `--verify-ui` and `--verify-clock`. Use `-Full` before sharing an internal build or after protection/transfer/controller-logic changes; `-SkipTests` compiles only. Site packs land beside the executable under `packs`. If `settings.json` changes, regenerate with `scripts/emulator/data-tools/compile_logic_profile.py` first.

To package a Windows installer (`artifacts/<ver>/PS-Site-Simulator-Setup-<ver>.exe`, `.sha256` receipt, and companion QEMU source archive), run `scripts/emulator/build/build-installer.ps1` (pass `-SkipEngineBuild` when `PS-Site-Simulator.exe` is already built and verified, or `-QualificationOnly` to verify the qualified P1/P2 seed overlays).

Publix P2 opens with **Bench ROM** selected. Every Publix pack build includes the complete captured P2 NAND (OS, application and bench settings), metadata, boot ROM, Windows runtime and DLLs, plus runtime licenses and source. Copy the simulator executable, its configuration and `packs` folder together; no separate firmware packaging is required. First launch verifies and extracts the operational files into the user's local firmware cache. The build requires the original capture and automatically builds/packages the native runtime when missing or stale. Missing or mismatched capture files fail the build. `scripts/emulator/tests/test-publix-firmware-bundle.ps1` checks boot from a copied build with a fresh cache and system-only PATH; `-Full` includes this check. See [integration status and bundle contents](xt/Publix-P2-Plant-Integration.md).

The bundled native runtime uses compiler and link-time optimization. Twelve fully
functional XT controllers at continuous real-time speed remain an unmet requirement;
the P2 still needs electrical sensing, firmware outputs, site settings and a shared
plant clock connected. See [measured capacity and sensing evidence](xt/Xt-Runtime-Capacity.md).

[Performance profiling](xt/Xt-Performance-Profiling.md) records native/guest
hotspots, P1/P2 scaling, active Servlink latency, managed host costs and physical
core topology. Diagnostic collection stays separate from uninstrumented speed
measurements and the packaged runtime.

Standalone XT Toolkit host (settings and optional manager/runtime mode):

```powershell
./scripts/emulator/settings/start-xt-working-copy.ps1 -BuildOnly
./scripts/emulator/settings/start-xt-working-copy.ps1 -Sid <matching-2.15.sid> -Settings <publix-208-wset> -OutputDirectory artifacts/0.58/manual-toolkit-copies -SimulatorLevel 5 -DurationSeconds 600 -RunManagers
```

Default Accounts login is `CL05` / `CL0500` at level 5. Manager-runtime fixtures: `scripts/emulator/tests/test-xt-manager-bench.ps1`.

`PS-Site-Simulator.exe --verify-ui <result.txt>` exercises the actual WPF window off screen. `--render <image.png> parallel <tab-index>` captures a three-minute utility-parallel exercise; `panel-menu`, `panel-values`, `panel-p2`, `panel-setpoints`, `outage`, `synchronizing` `warm-outage` `beckwith`, `remote`, `remote-menu`, `remote-list` and `protection` run the corresponding scenarios. Tabs: HMI 0, overview 1, Woodward 2, synchronizing 3, LS6 4, Woodward logic 5, settings 6, IPS 7, conditions 8, trends 9, protection 10, Beckwith 11, RP1 12, controller files 13. `--render-hmi <image.png> <page-index> outage` captures original-size HMI pages.

The original site files remain under ignored `private-source/`. Derived site data and graphics are embedded in the executable or site packs. The Publix pack also bundles the captured P2 firmware and its native runtime. No licensing checks were modified. No repository push or external hosting was performed.
