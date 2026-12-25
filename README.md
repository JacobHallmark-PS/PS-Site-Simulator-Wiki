# PS Site Simulator

Internal Windows training simulator for PowerSecure switchgear and paralleling systems, grounded in site construction-document (CD) sets, as-left settings exports, and real OEM controller firmware/HLE. Keep the project, source data, and builds within the organization.

## Goals

- **True 1:1 hardware and controller fidelity:** run authentic OEM controller firmware where available and faithful HLE where required, with real device faceplates and hardware colours in every theme.
- **Live OEM commissioning software interoperability:** connect real engineering tools (Woodward ToolKit, Red Lion Crimson 3.2, GE EnerVista UR Setup, Beckwith IPScom, SEL acSELerator QuickSet) over virtual Ethernet VLANs, Device Manager RS-232 COM ports, virtual RS-485, and CAN.
- **Shared shell, modular site packs:** host every site inside one application chrome (`MainWindow.xaml`, `Chrome.xaml`, header clock, sequence of events, instructor console, fault catalog, themes) without duplicating window shells or inventing unverified ratings/setpoints.

## Current Progress

Build version is tracked in [scripts/build-version.txt](scripts/build-version.txt) (currently `0.73_exp`). Parity ledgers: **Woodward 70.50%** ([data/woodward-parity.json](data/woodward-parity.json)) and **Beckwith 79.75%** ([data/beckwith-parity.json](data/beckwith-parity.json)).

### Site Packs

| Pack | Site / System | Primary Equipment |
|---|---|---|
| `walmart` | Walmart #1362 / #5809 (100 ms CTT, LTP, STP) | Woodward easYgen-3500XT P1, LS-612XT, RP-3000XT, IKD1, Beckwith M-7651A, Weintek / Red Lion Graphite HMI, Volvo D16 / PSI 32L ECM |
| `walmart-wave20` | Walmart Wave 20 (#5172) | Site pack using shared simulator chrome |
| `publix` | Publix New Switchgear (208 V / 480 V LTP & OTT) | Woodward easYgen-3500XT P2 (live ToolKit Servlink bridge), SEL-700GT, Weintek HMI |
| `publix-old` | Publix Old Switchgear (Store #1602 & URS profiles) | GE Multilin G30 (5.x/6.x/7.x/8.x), EGCP-2, GE VersaMax Micro PLC, GE QuickPanel+ / Red Lion G07 RS-485 HMI |
| `edged-ord` | Edged Chicago ORD 103378 | 18 Woodward XT controllers, 34.5 kV MV switchgear, live CAN/Modbus Comms view, Red Lion DA70 Remote Monitoring |

### Firmware Hosts & Virtual Comms

| Component | Status | Notes |
|---|---|---|
| Woodward XT HLE (`xt_hle_host.exe`) | Working | Bundled in installer with 6 family DLLs and 27 overlays; live ToolKit Servlink bridge on XT devices |
| Red Lion Crimson 3.2 (`RedLionFirmwareHost` + `wpcap.dll`) | Working | Verified live Graphite `G15` / `DA70` discovery and database downloads in Crimson 3.2 |
| GE Multilin UR `5.x`/`6.x` (`g30_mpc860.exe`) | Verified | `5.92`, `5.90`, `6.06`, `6.09`: self-test clear, live DSP metering, `PHASE UV1`/`OF1`, NVRAM, RS-232, RS-485, TCP `502`, shared VLAN L3 |
| GE Multilin UR `7.x`/`8.x` (`ur_mpc8358.exe`) | In progress | `7.66` verified (RS-232, TCP `502`, live metering, `UR83` persistence); `8.80 G60`/`G30` and `7.01` boot with RS-232/panel; stateful I2C2 SFP emulation implemented. Open: `/ata0a` CompactFlash DosFS (`STORAGE MEDIA ALARM`), `EQUIPMENT MISMATCH` (`0x0800`), `8.80` TCP `502` reply & DSP actuals, `7.01` `qefcc` Ethernet & DSP |
| Virtual VLAN (`PsSimVlanService.exe` / Wintun) | Working | Zero-admin client access to programmed device IP addresses over `SiteVirtualLanSwitch` |
| Virtual RS-232 (`VirtualUsbSerialServer` + `VirtualTechSerialCable`) | Verified | USB/IP CDC-ACM COM port via `usbip-win2` / `usbser.sys` with straight-through / null-modem / SEL-C662 matrix |
| Virtual RS-485 & CAN (`VirtualRs485Bus`, `OrdCanBridge`) | Working | Multi-drop RS-485 hub and 250 kbps CAN bridge with decoders and `.pcap` / `.asc` export |

## Build, Test & Packaging

Requires Windows with .NET Framework 4.8 (`csc.exe`). Native C hosts build via MinGW-w64 (`gcc`).

```powershell
# Default build: compile, parity check, --verify-ui, --verify-clock
.\scripts\build.ps1

# Full regression suite (required before internal releases or after protection/controller changes)
.\scripts\build.ps1 -Full

# Compile only
.\scripts\build.ps1 -SkipTests

# Native firmware/comms hosts
.\scripts\build-g30-host.ps1
.\scripts\build-ur8358-host.ps1
.\scripts\build-redlion-wpcap.ps1

# Windows installer package (artifacts\<ver>\PS-Site-Simulator-Setup-<ver>.exe)
.\scripts\emulator\build\build-installer.ps1 -SkipEngineBuild
```

## Documentation

- [Version History](docs/Version-History.md) — full chronological release notes from `0.6` through `0.73_exp`.
- [Controller Parity Handoff](docs/Controller-Parity-Handoff.md) — continuation guide for controller parity work.
- [Release Records](docs/releases/) — detailed per-release engineering notes.
- [Reference Library](references/README.md) — source documents, manuals, settings exports, and provenance.
- [Woodward Parity Score](docs/Woodward-parity-score.md) · [Beckwith Parity Score](docs/Beckwith-parity-score.md) — rubric and scoring method.

Original site source files stay under ignored `private-source/`. Vendor firmware zips are staged strictly outside git under `%LOCALAPPDATA%\PS-Site-Simulator\`.
