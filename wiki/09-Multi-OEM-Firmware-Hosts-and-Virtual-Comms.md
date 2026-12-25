# 09 · Multi-OEM Firmware Hosts, Wintun VLAN & Virtual RS-232

This chapter documents the non-Woodward native firmware hosts and virtual communication transports added across **0.72_exp** and **0.73_exp**. See the main repository `README.md` for the high-level overview and `docs/Version-History.md` for chronological release notes.

## Architecture Overview

```mermaid
flowchart LR
    subgraph OEM["OEM Commissioning Software"]
        CR["Crimson 3.2"]
        EV["EnerVista UR Setup"]
        TK["Woodward ToolKit"]
    end

    subgraph Transports["Virtual Transports"]
        VLAN["PsSimVlanService.exe<br/>(Wintun L3 VLAN)"]
        ETH["RedLionVirtualEthSwitch<br/>(localhost TCP forward)"]
        COM["VirtualUsbSerialServer<br/>(USB/IP CDC-ACM COM port)"]
        RS485["VirtualRs485Hub<br/>(multi-drop RTU)"]
    end

    subgraph Hosts["Native Firmware Hosts"]
        RL["RedLionFirmwareHost<br/>+ wpcap.dll"]
        G860["g30_mpc860.exe<br/>(VxWorks 5.3.1 · 5.x/6.x)"]
        G8358["ur_mpc8358.exe<br/>(VxWorks 6.8 · 7.x/8.x)"]
    end

    CR <--> VLAN
    CR <--> ETH
    VLAN <--> RL
    ETH <--> RL
    EV <--> COM
    COM <--> G860
    COM <--> G8358
    VLAN <--> G860
    VLAN <--> G8358
    RS485 <--> G860
    RS485 <--> G8358
```

## Red Lion Crimson 3.2 Live Host

| File | Role |
| :--- | :--- |
| `src/RedLionFirmwareHost.cs` | Stages and runs the Red Lion Crimson 3.2 runtime for Graphite (`G15`/`G07`) and `DA70` targets |
| `src/RedLionVirtualEthSwitch.cs` | Virtual Ethernet switch with ARP/ICMP/DHCP handling and localhost TCP port forwarding |
| `native/redlion-wpcap/` | Custom `wpcap.dll` Ethernet bridge redirecting WinHost packet capture to UDP frames |
| `scripts/build-redlion-wpcap.ps1` | Builds `redlion/wpcap.dll` |
| `scripts/launch-redlion-bench.ps1` | Launches live Crimson 3.2 bench sessions (localhost or `-UseWintun`) |

Verified live discovery and database downloads in Crimson 3.2.

## Zero-Admin Wintun Virtual VLAN

| File | Role |
| :--- | :--- |
| `src/SiteVirtualLanSwitch.cs` | In-process L2/L3 VLAN switch routing host IP packets to registered device UDP ports |
| `src/WintunHostBridge.cs` / `src/WintunNativeBackend.cs` | Wintun TUN adapter integration for real programmed device IP addresses |
| `src/WintunServiceProtocol.cs` / `src/WintunVlanService.cs` | Privileged background service (`PsSimVlanService.exe`) exposing zero-admin client access |
| `scripts/install-wintun-service.ps1` / `scripts/fetch-wintun.ps1` | Service installation and Wintun DLL staging (`amd64` and `x86`) |

## Virtual RS-232 COM Port & Cable Matrix

| File | Role |
| :--- | :--- |
| `src/VirtualUsbSerialServer.cs` | USB/IP v1.1.1 CDC-ACM virtual serial server attaching via `usbip-win2` / Windows `usbser.sys` |
| `src/VirtualTechSerialCable.cs` | Physical RS-232 pinout & cable matrix: Straight-Through, Null-Modem, and SEL-C662 (DTE/DCE/+5V toggles) |
| `scripts/install-virtual-serial.ps1` | Installs `usbip-win2` driver prerequisites |

Verified as a real Windows Device Manager COM port (`COM6`) talking live Modbus RTU to GE Multilin G30 front-panel RS-232 (`SMC1` / `DUART1`) with EnerVista UR Setup.

## Multi-Generation GE Multilin UR Firmware Emulation

`src/G30FirmwareHost.cs` auto-detects the firmware generation from the `.000` / `.SFD` / `.zip` image header and dispatches to the matching static C99 PowerPC host:

- **Stage 1 — MPC860 / VxWorks 5.3.1 (`native/g30-mpc860/g30_mpc860.c` → `g30\g30_mpc860.exe`)**
  - Header signature: `zlib@0x01D768`
  - Verified firmwares: **5.92**, **5.90**, **6.06**, and **6.09**
  - Status: self-test clear (`0x00000000/0x00000000`), exact live DSP metering, `PHASE UV1`/`OF1` pickup/alarm response, 64 KB NVRAM persistence, front RS-232 (`COM6`), rear RS-485 (`VirtualRs485Hub`), TCP `502`, and shared VLAN L3 (`192.168.1.1` ARP + ICMP + TCP `502` SYN+ACK)
- **Stage 2 — MPC8358E / VxWorks 6.8 e300+FPU (`native/ur-mpc8358/ur_mpc8358.c` → `g30\ur_mpc8358.exe`)**
  - Header signature: `zlib@0x000100`
  - Persistence format: `UR83` CS3 flash settings file (`524,296 B`)
  - Stateful **I2C2** (`0xE0003100`) peripheral with `i2c_rx_dummy` / `i2c_rx_pending` timing and three slaves:
    - `0x74` PCA9539 GPIO expander (SFP `MOD_ABS=0`, cages present)
    - `0x70` PCA9548A channel mux (`0x02`/`0x04`/`0x08`)
    - `0x50` SFF-8472 SFP EEPROM (LC `0x07` / RJ45 `0x22` connector mapped from CPU order-code letter `T`/`U`/`V`)
  - Per-generation seeding in `G30FirmwareHost.cs`: `2.5 s` (`7.x`) / `3.5 s` (`8.x`) post-ready settle wait and `1.8 s` retry backoff on `0x90 0x01` to avoid the 3-strike Modbus write lockout.
  - Verified results:
    - **7.66**: RS-232 (`0x0000=0x414B`, `0x0002=0x02FE`, `0x43E0=1`, `0x4480=4000`), TCP `502` on `192.168.1.1`, live metering (`Ia=99.998 A`, `Va=120.000 V`, `Vab=208.000 V`, `P3=250000.0 W`, `F=60000 mHz`), `UR83` restart persistence
    - **8.80 G60 / G30**: RS-232 (`0x1DB7=1`, `0x20CB=4000`, `0x2288=60`, `0x1DF6=254`), `LivePanel` LCD (`G60/G30 Generator Relay Revision 8.80`), `UR83` persistence file
    - **7.01**: RS-232 (`0x0000=0x4131`, `0x0002=0x02BD`, `0x43E0=1`)
  - Open follow-ons (unmasked real firmware flags):
    - `STORAGE MEDIA ALARM` (bit `98`, word 3 `0x00000004`) across `7.01`/`7.66`/`8.80` from `UTL_SelfTestCompactFlashDosFS` (`/ata0a`, VxWorks `ataDrv` + DosFS)
    - `EQUIPMENT MISMATCH` (`0x0800`, word 0 bit 11) on `7.66` (`0xC0000801/0x00000000`) and unprogrammed `8.80` (`0xC0002801/0x00000000` at `38 s`)
    - `8.80 G60`: TCP `502` handshake (`SYN -> SYN+ACK`) succeeds on `UCC1`, while `FC 0x03` reply and DSP actuals (`dsp_h=0` at `38 s`) remain open
    - `7.01`: `qefcc` Ethernet driver binding (`qefcc0Resources`) and DSP actuals remain open

## Key Verification Scripts

| Script | Coverage |
| :--- | :--- |
| `scripts/emulator/tests/test-g30.ps1` | G30 protection curves, FlexLogic VM, events, Modbus TCP |
| `scripts/emulator/tests/test-g30-physical-device.ps1` | Static & live `GeMultilinG30Device` checks |
| `scripts/emulator/tests/test-publix-old-rs485.ps1` | `VirtualRs485Hub` + live G30 `5.92` RS-485 RTU + Red Lion `G07` |
| `scripts/emulator/tests/test-virtual-serial.ps1 -Live` | RS-232/SEL-C662 matrix + USB/IP CDC-ACM + live Device Manager COM port |
| `scripts/emulator/tests/test-g30-firmware-host.ps1` | Multi-gen live suite (`5.92`, `5.90`, `6.06`, `6.09`, `7.66`, `8.80 G60`/`G30`, `7.01`, VLAN L3) |
| `scripts/emulator/tests/test-redlion-firmware-host.ps1` | Live Red Lion firmware host checks |
| `scripts/emulator/tests/test-site-virtual-lan.ps1` / `test-wintun-service.ps1` | Virtual VLAN & Wintun service checks |
| `scripts/emulator/build/build-installer.ps1` + `test-installer-migration.ps1` | Full installer packaging (bundles `g30_mpc860.exe`, `ur_mpc8358.exe`, `wpcap.dll`, `PsSimVlanService.exe`, `usbip-win2-x64.exe`) and migration checks |

> **Note:** Vendor firmware zips and captures are never committed to Git; they are staged strictly outside the repository under `%LOCALAPPDATA%\PS-Site-Simulator\`.
