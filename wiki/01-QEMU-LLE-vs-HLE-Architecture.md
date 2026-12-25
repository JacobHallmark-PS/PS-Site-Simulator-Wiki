# 01 · QEMU LLE vs. Static AOT Lifting + HLE Architecture

This chapter documents **why** running more than two full-NAND PowerPC guests inside QEMU TCG degrades badly on workstation and laptop CPUs, and **how** splitting the unmodified vendor application away from VxWorks 6.9 enables 18 simultaneous controllers at 5.58× real time.

## 1. Full-NAND QEMU Capacity Measurements (12-Core Reference Host)

Source: `docs/xt/Xt-Runtime-Capacity.md` and `docs/xt/Xt-Performance-Profiling.md`.
Reference host: AMD Ryzen 9 7900X (12 physical cores / 24 logical processors), 25 s minimum warmup, 20–30 s measurement windows against a monotonic wall clock, unchanged NAND images.

### Initial P2 Tuning Sweep (`Xt-Runtime-Capacity.md`)

| Configuration | Devices | Slowest / Average Progress |
| :--- | ---: | --- |
| Existing compiler build, paired affinity | 1 | 93.7% / 93.7% |
| Existing compiler build, paired affinity | 12 | 75.0% / 77.2% |
| Windows chooses placement | 12 | 54.0% / 54.3% |
| All 12 core pairs available | 12 | 72.6% / 75.4% |
| Uncapped guest execution, paired affinity | 1 | 93.7% / 93.7% |
| Uncapped guest execution, paired affinity | 12 | 64.0% / 75.7% |
| `-O3` + LTO candidate | 1 | 99.3% / 99.3% |
| `-O3` + LTO candidate | 12 | 79.8% / 81.7% |
| `-O3` + LTO + restricted Ethernet + static contacts (30 s) | 1 | **90.0%** (1.05 CPU cores) |
| `-O3` + LTO + restricted Ethernet + static contacts (30 s) | 12 | **59.3% min / 74.2% avg** (12.6 CPU cores) |

### Uninstrumented Scaling Sweep (`Xt-Performance-Profiling.md`)

| Devices | P2 Average / Slowest | P1 Average / Slowest | P2 Aggregate Core Equivalents |
| ---: | ---: | ---: | ---: |
| 1 | 87.9% / 87.9% | 101.3% / 101.3% | 1.05 cores |
| 4 | 79.3% / 78.6% | 95.4% / 95.1% | 4.17 cores |
| 8 | 77.8% / 76.8% | 94.0% / 92.4% | 8.37 cores |
| 12 | 73.9% / 62.0% | 90.2% / 85.3% | 12.62 cores |

> Note: On the unsampled fleet run (`Xt-Current-Runtime-Unsampled-Fleet.md`) with `panel-batching-first` and `XT_PANEL_CLEANUP_DISCONNECT=1`, 12 P2 bench units reached 100.01% mean progress (slowest window 97.62%, 48.93 s CPU per device) — still consuming essentially one full physical core per controller, with **no** live AC sensing, loaded actuator outputs, or shared site network yet attached.

## 2. Five Root-Cause Bottlenecks in Full-NAND QEMU

1. **Single-Core Ceiling & MTTCG Exclusion:** Each XT controller has one sequential `e300c4` CPU. QEMU's multithreaded TCG splits work across multiple *virtual* CPUs, not within a single sequential guest CPU, and `icount` deterministic timing disables MTTCG entirely.
2. **20 kHz VxWorks Timer & 240 kHz IPIC MMIO Storm:** Representative steady-state P2 traces recorded:
   - Vector 76 interrupts: **~19,894 / guest second** (GPT6 mode `5380`, prescale `22`, count `150`, divider `3`).
   - IPIC register accesses at offsets `0x00c24`, `0x00c20`, `0x00c38`: **~80,376**, **~79,576**, and **~79,576 / guest second** respectively (~240,000/s combined).
   - Every access exits TCG generated code into C MMIO handlers.
3. **BQL Lock Contention & Host Wakeups:** Stack samples concentrated in `cpu_exec_loop`, `hreg_store_msr`, `ppc_maybe_interrupt`, `qemu_mutex_lock_impl` (Windows SRW locks), `os_host_main_loop_wait` / `g_poll` / `WaitForMultipleObjectsEx`, and `icount_start_warp_timer` / `SetEvent`.
4. **PowerPC Software MMU / TLB Churn:** Hot symbols included `tlb_flush_page_by_mmuidx_async_0`, `helper_6xx_tlbd`, `mmu6xx_get_physical_address`, and guest `mmuPpcDataLoadMissHandler` / `mmuPpcInstMissHandler`.
5. **JIT Translation Block Lookup & Full Stack Overhead:** Paced 12-device sampling recorded `tb_htable_lookup` (61 samples), `helper_lookup_tb_ptr` (55), and `tb_tc_cmp` (27) alongside emulated NFC flash (`262,144 × 2,112 B` pages ≈ 554 MB decimal / 529 MiB), TrueFFS/DOSFs, FEC MAC/PHY, MDIO switch registers, and VxWorks END/TCP-IP.

## 3. Why QEMU LLE Still Exists

QEMU LLE (`native/qemu/xt-machine.c`) remains the **ground-truth hardware probe** for:
- Bootloader and VxWorks 6.9 kernel behavior
- Raw NAND flash programming, wear/erase, and `XTND0002` RTC+NAND checkpoint persistence
- Exact MPC5125 peripheral register semantics (GPT5 output compare, linked eDMA channels 34→15, 24-bit PSC SPI EOF tracking)
- Verifying captured firmware startup lines and physical board calibration constants

HLE is **not** a replacement for QEMU hardware research — it is the production high-speed execution engine for unmodified application binaries.

## 4. How the HLE Architecture Eliminates Every Bottleneck

| QEMU Bottleneck | HLE Solution | Result |
| :--- | :--- | :--- |
| Basic-block TCG JIT + `tb_htable_lookup` | Static PPC32 → C → GCC `-O2` shared DLL + `g_main_tbl[]` O(1) dispatch | Whole-function register allocation, zero runtime JIT, shared read-only code pages |
| Software e300c4 MMU / TLB misses | Flat 512 MiB `VirtualAlloc` (`0x10000000..0x2FFFFFFF`) + `__builtin_expect` + `__builtin_bswap32` | Single bounds check + hardware `BSWAP` instruction |
| 20 kHz IPIC/GPT6 storm & BQL locks | Cooperative single-threaded Win32 Fibers scheduler (`1 ms` virtual tick, `200 Hz` `RgSchedDoRun`) | Zero BQL locks, zero kernel IRQ emulation overhead |
| TrueFFS / DOSFs over 529 MiB NAND | Host virtual FS extracted from `.scp` + per-unit `--fs-overlay` + 4 KiB `__srget` buffer | P2 500 ms runtime dropped `864.0 → 100.2 ms` (8.6× speedup) |
| FEC MAC/PHY + guest TCP/IP | Direct Winsock2 BSD-socket shims bound to per-unit loopback IPs + UDP `--peer-map` | Native kernel TCP/UDP throughput |
| TCP/QMP panel & peripheral sockets | Lock-free Win32 shared memory (`XtShmBlock`, 528,400 bytes) + shared `xt-psc`/`xt-gpioexp` | Zero sockets on the 1 ms plant loop |
