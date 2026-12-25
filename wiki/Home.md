# XT Controller Runtime & Static AOT/HLE Engineering Workbook

> Exhaustive technical reference documenting **every file, struct, constant, decoded PowerPC opcode, C/Python function, HLE import handler, shared-memory offset, peripheral model, and benchmark result** powering the 18-controller real-time runtime.

## Headline Numbers (Reference 12-Core Host)

| Metric | Full-NAND QEMU (LLE) | Static AOT Lifting + HLE |
| :--- | ---: | ---: |
| **Simultaneous controllers tested** | 12 (max P2 avg 73.9% RT) | **18** (`6× P2 + 6× P1 + 6× LS-6`) |
| **Real-time speed** | 1× P2 = 87.9–93.7% RT (1.05 cores) | **5.58× real time** (`895.39 ms` wall / `5,000 ms` sim) |
| **Memory footprint** | ~529 MiB raw NAND image + guest RAM | **32.51 MB avg peak RSS** (`585.09 MB` total for 18) |
| **Application instruction fidelity** | Dynamic TCG JIT (`icount` mode) | **100% AOT-lifted C** (0 skipped instructions, GCC `-O2`) |
| **OS / BSP boundary** | Full VxWorks 6.9 kernel (~19,894 IRQs/s) | **280 function imports + 10 ext-data reads + 7 vtable thunks** |
| **Plant / CAN I/O path** | TCP/QMP sockets | Lock-free Win32 shared memory (`XtShmBlock`, 528,400 bytes) |

## End-to-End Architecture

```mermaid
flowchart TB
    subgraph BuildTime["Build-Time AOT Pipeline (Once per Firmware Version)"]
        SCP[".scp Firmware Package"] --> LIFT["ppc_lifter.py
(Decode + Relocate + Emit C)"]
        LIFT --> CHUNKS["part_00..15.c (-O2)
mega_*.c (-O1)
dispatch.c (O(1) table)"]
        CHUNKS --> GCC["GCC MSYS2 UCRT64
-shared -lm"]
        GCC --> DLL["xt_*_app.dll
(Shared read-only across fleet)"]
        LIFT --> IMG["image.bin + manifest.json"]
        SCP --> VFS["Extracted Virtual FS
(/HD1FX, /OS/System)"]
    end

    subgraph Runtime["Runtime (18 Concurrent Native Processes)"]
        HOST["C# Simulator Host
(XtFirmwarePanel + XtShmLink)"] <-->|"528 KB Win32 SHM
10 kHz AC / DI / RO / CAN / FB"| PROC["xt_hle_host.exe
(Win32 Fiber Scheduler)"]
        PROC -->|"LoadLibraryA"| DLL
        PROC -->|"Flat 512 MiB VirtualAlloc"| RAM["Guest RAM
0x10000000..0x2FFFFFFF"]
        PROC -->|"Native Winsock2"| NET["Per-Unit Loopback IPs
Modbus :502 · ServLink :666 · VNC :5901"]
        PROC -->|"Shared C Models"| PER["xt-psc.c · xt-gpioexp.h
xt-auxiliary-adc-frame.h"]
    end
```

## Workbook Table of Contents

| Chapter | Scope | Key Source Files |
| :--- | :--- | :--- |
| [01 · QEMU LLE vs. HLE Architecture](01-QEMU-LLE-vs-HLE-Architecture) | Full root-cause profiling of why >2 full NANDs stall under QEMU TCG, vs. why AOT+HLE hits 5.58× RT | `native/qemu/xt-machine.c`, `docs/xt/Xt-Runtime-Capacity.md`, `docs/xt/Xt-Performance-Profiling.md` |
| [02 · PPC32-to-C Lifter Reference](02-PPC32-Lifter-Reference) | All 14 Python functions, all **153 decoded PPC32 opcodes**, `RUNTIME_H`, `XtCpu`, and `dispatch.c` | `scripts/emulator/xt/hle/ppc_lifter.py` |
| [03 · Build Pipeline & Targets](03-Build-Pipeline-and-Targets) | `build_hle_poc.py`, SCP extraction, `command.txt` VFS, SHA-256 caching, and all 5 compiled targets | `scripts/emulator/xt/hle/build_hle_poc.py` |
| [04 · HLE Host Runtime Core](04-HLE-Host-Runtime-Core) | Memory map, all 55 constants, all 14 structs, and all **57 C functions** with line numbers | `scripts/emulator/xt/hle/xt_hle_host.c` |
| [05 · Complete HLE Import Catalog](05-HLE-Import-Catalog) | Exhaustive reference for all **280 function imports**, 10 external data symbols, and 7 vtable thunks | `scripts/emulator/xt/hle/xt_hle_host.c` (`hle_dispatch`) |
| [06 · Shared-Memory Bus & Peripherals](06-Shared-Memory-Bus-and-Peripherals) | Byte-exact `XtShmBlock` map, 10 kHz eDMA AC synthesis, CAN SPSC rings, `xt-psc.c`, `xt-gpioexp.h`, ADC framing | `native/qemu/xt-shm.h`, `xt-psc.h/.c`, `xt-gpioexp.h`, `xt-auxiliary-adc-frame.h` |
| [07 · Host Integration & 18-Unit Fleet](07-Host-Integration-and-ORD-Fleet) | `XtShmLink.cs`, `XtFirmwarePanel.cs`, `OrdCanBridge.cs`, `seed_ord_settings.py`, `Stage-HleRuntime`, fleet map | `src/XtShmLink.cs`, `src/XtFirmwarePanel.cs`, `src/packs/edged-ord/*` |
| [08 · Verification & Benchmarks](08-Verification-and-Benchmarks) | All 18 unit tests, fleet/closed-loop verifiers, `milestone2`, `milestone345`, and 18-unit benchmark tables | `tests/test_xt_hle_lifter.py`, `bench_fleet.py`, `verify_ord_*.py` |
| [09 · Multi-OEM Firmware Hosts & Virtual Comms](09-Multi-OEM-Firmware-Hosts-and-Virtual-Comms) | Red Lion Crimson 3.2 host, Wintun virtual VLAN, USB/IP virtual RS-232 COM port, and GE Multilin UR `5.x`/`6.x`/`7.x`/`8.x` | `src/RedLionFirmwareHost.cs`, `src/G30FirmwareHost.cs`, `native/g30-mpc860/`, `native/ur-mpc8358/` |

> **Terminology note:** Throughout this workbook, the operating state where generators supply the bus with the utility breaker open is consistently termed **Isolate** / **isolated** / **isolation**.
