# 07 · C# Host Integration, Installer Staging & Edged ORD 18-Unit Fleet

## 1. C# Host Components

### `src/XtShmLink.cs` (384 lines)
- `XtTerminalInputs` struct: host→guest DI, keypad, 3-phase AC voltages/currents/Hz/phase, AI1–4, MPU, battery/D+.
- `XtShmCanFrame` struct: 16-byte CAN frame (`Create`, `ToBytes`, `Extended`, `Rtr`).
- `XtTerminalOutputs` struct: guest→host `RoBits`, `RoValidMask`, `Ao1PwmDuty`, `Ao2DacRaw`, `AcReady`, `HasRelay(n)`, `Relay(n)`.
- `XtShmLink` class: manages `MemoryMappedFile.CreateNew("PS_XT_SHM_<guid>", TotalBytes)`, `WriteInputs`, `ReadOutputs`, `TryReadCanTx`, `TryWriteCanRx`, `TryReadFramebuffer` (byte-swaps big-endian RGB565 → BGR565 for WPF), `PackContacts`, `SetPaused`, `RequestShutdown`, `SetCanEnabled`.

### `src/XtFirmwarePanel.cs` HLE Launch Path (L402–L560)
- `FindHleHostExe()`: checks `PS_XT_HLE_HOST`, then `<app>/runtime/xt_hle_host.exe`, then walks up for `artifacts/xt-research/hle-poc/xt_hle_host.exe`.
- `PrepareWritableHleOverlay(seedOvDir, deviceKey)`: copies seed `.ee` / `.nv` files into writable `%LOCALAPPDATA%` (or temp dir when saves disabled; `PS_XT_HLE_INPLACE_OVERLAY=1` opts into in-place).
- `StartHle(deviceKey)`: creates `XtShmLink`, pre-seeds healthy inputs (27.2 V DC default) and calls `InitialCanSeeder` before spawning so frame 0 never latches Low DC or E-Stop, launches `xt_hle_host.exe` with `--entry tRGStart --max-calls 0 --run-ms 0 --realtime --shm ... --bind-ip ... --peer-map ... --quiet`.

### Installer Staging (`scripts/emulator/build/_build-common.ps1` & `build-installer.ps1`)
- `Stage-HleRuntime` (L111–L168) stages `xt_hle_host.exe` + all 3 ORD families (`p1/xt_p1_app.dll`, `gc/xt_gc_app.dll`, `ls6-ord/xt_ls6_ord_app.dll`), their `gen/image.bin` & `gen/manifest.json`, `fs/` folders, and `ord-overlays/` into `install-image/runtime/`.

## 2. `OrdCanBridge.cs` (410 lines)
Per-PowerBlock bidirectional CAN router matching drawings `200V-A0032259-GCC` p.25 and `200V-A0032379-TCC` p.26:
- **Critical PowerBlocks (PB-A..D):** `Gen1/Gen2 CAN3 (bus 2)` ↔ `GC CAN1 (bus 0)` with automatic bus remapping.
- **Admin Block:** `Admin G1 CAN3 (bus 2)` ↔ `Admin G2 CAN3 (bus 2)`.
- **LS-6 Isolation:** AASB `LS-6 CAN1 (bus 0)` stays isolated to its local `IKD1-1` (`PS1/PS2 OK`); `LS-6 ↔ GC` uses Ethernet B/C UDP (`--peer-map`).
- **Volvo EMS2 J1939 (CAN2 / bus 1, 100 ms):** `EEC1` (`0x0CF00400`), `AT1T1I` (`0x18FE5600`), `ET1` (`0x18FEEE00`), `EFL/P1` (`0x18FEEF00`), `HOURS` (`0x18FEE500`), `LFE1` (`0x18FEF200`), `LFC` (`0x18FEE900`), `IC1` (`0x18FEF600`), `VEP1` (`0x18FEF700`), `DM1` (`0x18FECA00`), plus `SENS EnerGenius BCH1` (`0x18FD15F3`).
- **IKD1 RPDO keepalives (250 ms, mux 0 every 1,000 ms):** `WriteTccIkd`, `WriteAasbIkd`, `WriteAdminIkd`.
- **GC TPDO1 decode:** `0x181` bit 7 (`Ext DO 8`) drives `GcHleDefPumpCommanded`.

## 3. Settings Overlay Seeder (`seed_ord_settings.py`)

### Functions
| Signature | Lines | Purpose |
| :--- | :--- | :--- |
| `load_wset(path)` | L91–L96 | - |
| `build_pid_to_ee(spec)` | L99–L150 | - |
| `resolve_enum_int(sr, desc, val)` | L153–L171 | - |
| `encode_ee_value(ee_info, sr, desc, val)` | L174–L245 | - |
| `main()` | L248–L346 | - |

### Verified 18-Controller Seed Report (`ord-overlays/seed-report.json`)
Staggered LS-6 parameter `2801` (2026-01-31 override) verified: **`True`** (`1800 / 1815 / 1830 / 1845 s`).

| Controller | FW DLL | Total Settings | Applied | Not in DB | `.ee` Bytes | Param 2801 (s) | Param 9920 |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `pb_a_gen1` | `p1` | 2,987 | 2,976 | 11 | 26,776 | 0.0 | 3 |
| `pb_a_gen2` | `p1` | 2,987 | 2,976 | 11 | 26,776 | 0.0 | 3 |
| `pb_b_gen1` | `p1` | 2,987 | 2,976 | 11 | 26,776 | 0.0 | 3 |
| `pb_b_gen2` | `p1` | 2,987 | 2,976 | 11 | 26,776 | 0.0 | 3 |
| `pb_c_gen1` | `p1` | 2,987 | 2,976 | 11 | 26,776 | 0.0 | 3 |
| `pb_c_gen2` | `p1` | 2,987 | 2,976 | 11 | 26,776 | 0.0 | 3 |
| `pb_d_gen1` | `p1` | 2,987 | 2,976 | 11 | 26,776 | 0.0 | 3 |
| `pb_d_gen2` | `p1` | 2,987 | 2,976 | 11 | 26,776 | 0.0 | 3 |
| `admin_gen1` | `p1` | 2,987 | 2,976 | 11 | 26,776 | 300.0 | 3 |
| `admin_gen2` | `p1` | 2,987 | 2,976 | 11 | 26,776 | 300.0 | 3 |
| `pb_a_ls6` | `ls6-ord` | 1,507 | 1,448 | 59 | 15,457 | 1800.0 | 3 |
| `pb_b_ls6` | `ls6-ord` | 1,507 | 1,448 | 59 | 15,457 | 1815.0 | 3 |
| `pb_c_ls6` | `ls6-ord` | 1,507 | 1,448 | 59 | 15,457 | 1830.0 | 3 |
| `pb_d_ls6` | `ls6-ord` | 1,507 | 1,448 | 59 | 15,457 | 1845.0 | 3 |
| `pb_a_gc` | `gc` | 1,121 | 1,075 | 46 | 13,684 | - | 3 |
| `pb_b_gc` | `gc` | 1,121 | 1,075 | 46 | 13,684 | - | 3 |
| `pb_c_gc` | `gc` | 1,121 | 1,075 | 46 | 13,684 | - | 3 |
| `pb_d_gc` | `gc` | 1,121 | 1,075 | 46 | 13,684 | - | 3 |
