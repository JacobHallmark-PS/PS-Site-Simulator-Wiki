# 08 · Verification Suite & Complete Benchmark Data

## 1. Automated Lifter Unit Tests (`tests/test_xt_hle_lifter.py`)

18 unit tests validating decode coverage, Unicorn golden-oracle equivalence, 27 extended `e300c4` opcodes, multi-task RTOS booting, live TCP loopback, build caching, and closed-loop fleet operation:

| Test Method | Line | Description |
| :--- | ---: | :--- |
| `test_decode_coverage_all_three_controllers` | L84 | - |
| `test_build_artifacts_present` | L113 | - |
| `test_oracle_swap4bytes` | L121 | - |
| `test_oracle_crc16_ccitt_next` | L129 | - |
| `test_oracle_clipvalue_fp` | L140 | - |
| `test_oracle_code2_calcroutine2_math` | L156 | - |
| `test_benchmark_vs_unicorn` | L163 | - |
| `test_trgstart_boot_trace` | L199 | - |
| `test_all_254_imports_implemented` | L229 | - |
| `test_p2_multitask_500ms_and_bootline` | L256 | - |
| `test_p2_live_tcp_loopback` | L296 | - |
| `test_p1_and_ls6_boot_and_tick` | L334 | - |
| `test_e300c4_extra_opcodes_vs_unicorn` | L359 | - |
| `test_build_cache_hit` | L489 | - |
| `test_gc_and_ls6_ord_boot_and_tick` | L499 | - |
| `test_ord_seeded_overlays_and_staggered_2801` | L520 | - |
| `test_ord_phase2_and_phase3_shm_can` | L534 | - |
| `test_ord_phase4_modbus_servlink_vnc` | L548 | - |

## 2. Verification Scripts Inventory

| Script | Key Functions | Purpose |
| :--- | :--- | :--- |
| `bench_fleet.py` | `_run_one`, `main` | Concurrent 18-controller uncapped benchmark (`6× P2 + 6× P1 + 6× LS-6`) measuring wall time, RT factor, RSS, RG+clk runs |
| `verify_ord_hle.py` | `ShmRegion`, `spawn_host`, `run_phase2/3/4`, `modbus_read_holding`, `servlink_probe`, `vnc_probe` | Closed-loop single-unit SHM AC/DI/RO, CAN, Modbus TCP, ServLink, and VNC RFB verification |
| `verify_ord_io.py` | `set_ac`, `push_ikd_tcc`, `push_ikd_aasb`, `push_j1939`, `main` | Verifies all 12 relay outputs (`ro_valid_mask == 0x0FFF`), DI03 response, and LS-6 ↔ GC relay transitions on utility loss |
| `verify_ord_fleet_rt.py` | `build_fleet`, `run_fleet_test`, `get_rss_mb`, `vnc_banner` | Simultaneous 18-controller closed-loop `--realtime` acceptance test (unique loopback IPs, standard `:502/:666/:5901`) |

## 3. Single-Unit 500 ms Verification (`milestone345-report.json`)

| Target | Wall (ms) | RT Factor | Clock Ticks | `__srget` Calls | Total HLE Calls | Tasks | Non-Zero HMI Pixels |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `p2_2_15` | 100.21 | 4.99× | 100 | 463 | 151,979 | 38 | 79,051 / 130,560 |
| `p1_2_12` | 79.27 | 6.31× | 100 | 446 | 146,840 | 34 | 79,051 / 130,560 |
| `ls6_2_11` | 66.74 | 7.49× | 100 | 307 | 144,403 | 33 | 76,988 / 130,560 |

- **`__srget` 4 KiB buffering impact (P2 500 ms):** `1,887,501 → 463` calls, wall time `864.0 ms → 100.2 ms` (**8.6× speedup**).
- **Live TCP probe (P2 2,500 ms):** VNC banner `RFB 003.003\n`, 7 bound ports, `stop_flag = 0`.
- **Milestone 2 `tRGStart` boot trace (P2):** `9.7958 ms`, `6,420` HLE calls, `77` unique imports hit, `36` tasks spawned, `3` flat low-RAM writes at `0x00000000` (uninitialized password manager ref before connect — non-trapping on MPC5121e/VxWorks 6.9).

## 4. Complete 18-Controller Uncapped Fleet Benchmark (`fleet-benchmark-18.json`)

- **Total controllers:** 18 (18 passed, 0 failed)
- **Simulated duration per controller:** 5,000 ms
- **Total fleet wall time:** **895.39 ms**
- **Fleet real-time factor:** **5.58×**
- **Total rate-group + clock runs:** **53,478**
- **Total peak RSS:** **585.09 MB** (avg **32.51 MB/controller**)

| # | Model | Wall (ms) | Sim (ms) | Clk Ticks | HLE Calls | Tasks | Ports | Peak RSS | Stop Flag |
| ---: | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | `p2` | 833.48 | 5000 | 1000 | 1,004,797 | 38 | 6 | 37.35 MB | 0 |
| 1 | `p2` | 854.90 | 5000 | 1000 | 1,004,797 | 38 | 6 | 37.36 MB | 0 |
| 2 | `p2` | 880.56 | 5000 | 1000 | 1,004,797 | 38 | 6 | 37.35 MB | 0 |
| 3 | `p2` | 854.11 | 5000 | 1000 | 1,004,797 | 38 | 6 | 37.36 MB | 0 |
| 4 | `p2` | 854.15 | 5000 | 1000 | 1,004,797 | 38 | 6 | 37.45 MB | 0 |
| 5 | `p2` | 880.16 | 5000 | 1000 | 1,004,797 | 38 | 6 | 37.44 MB | 0 |
| 6 | `p1` | 852.93 | 5000 | 1000 | 968,383 | 34 | 5 | 34.97 MB | 0 |
| 7 | `p1` | 810.48 | 5000 | 1000 | 968,383 | 34 | 5 | 34.97 MB | 0 |
| 8 | `p1` | 810.59 | 5000 | 1000 | 968,383 | 34 | 5 | 35.02 MB | 0 |
| 9 | `p1` | 829.30 | 5000 | 1000 | 968,383 | 34 | 5 | 34.92 MB | 0 |
| 10 | `p1` | 851.12 | 5000 | 1000 | 968,383 | 34 | 5 | 35.00 MB | 0 |
| 11 | `p1` | 844.20 | 5000 | 1000 | 968,383 | 34 | 5 | 34.92 MB | 0 |
| 12 | `ls6` | 676.61 | 5000 | 1000 | 834,445 | 33 | 5 | 25.20 MB | 0 |
| 13 | `ls6` | 703.57 | 5000 | 1000 | 834,445 | 33 | 5 | 25.16 MB | 0 |
| 14 | `ls6` | 667.51 | 5000 | 1000 | 834,445 | 33 | 5 | 25.19 MB | 0 |
| 15 | `ls6` | 660.83 | 5000 | 1000 | 834,445 | 33 | 5 | 25.08 MB | 0 |
| 16 | `ls6` | 688.53 | 5000 | 1000 | 834,445 | 33 | 5 | 25.20 MB | 0 |
| 17 | `ls6` | 709.99 | 5000 | 1000 | 834,445 | 33 | 5 | 25.15 MB | 0 |
