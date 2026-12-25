# 05 · Complete HLE Import Catalog

Total coverage in `scripts/emulator/xt/hle/xt_hle_host.c`:
- **280** unique function imports handled inside `hle_dispatch` (covering 100% of all 252–254 imports across every target ELF)
- **10** external data symbol reads handled inside `handle_ext_data_read`
- **7** synthetic host vtable thunks (`0xFE00F000..0xFE00F030`)

Any unimplemented import halts honestly via `fail_unimpl()` with `stop_flag = 2`, recording symbol name, `r3..r6`, and `lr`.

## 1. Synthetic Host Vtable Thunks (`0xFE00F000..0xFE00FFFF`)

| Address | Name | Behavior |
| :--- | :--- | :--- |
| `0xFE00F000` | `THUNK_UGL_PXGET` | Reads RGB565 pixel at `(r4[0], r4[4])` via `fb_get_px()` into `*r5` |
| `0xFE00F004` | `THUNK_UGL_PXSET` | Writes RGB565 pixel `r5` at `(r4[0], r4[4])` via `fb_put_px()`, increments `ugl_draws` |
| `0xFE00F010` | `THUNK_VXB_TFNGET` | Returns `VXB_TIMER_FUNC` (`0x28300100`) in `*r4` |
| `0xFE00F014` | `THUNK_VXB_TEFNGET` | Returns `VXB_TIMER_EXT_FN` (`0x28300200`) in `*r4` |
| `0xFE00F020` | `THUNK_VXB_TALLOC` | Returns `VXB_TIMER_HANDLE` (`0x28300300`) in `*r5` |
| `0xFE00F024` | `THUNK_VXB_TNOOP` | Returns `0` |
| `0xFE00F030` | `THUNK_WGPM_GET_ACCT_LVL` | Validates `CL01..CL05` passwords, writes access level `1..5` to `*r5`, returns `wgpm_ok_str` or `wgpm_err_str` |

## 2. External Data Symbol Reads (`handle_ext_data_read`, L1053–L1073)

| Symbol | Line | Behavior |
| :--- | ---: | :--- |
| `vxWorksVersion` | L1057 | `if (size == 4 && strcmp(nm, "vxWorksVersion") == 0) { *out = h->vxworks_ver_ptr; return 1; }` |
| `memSysPartId` | L1058 | `if (size == 4 && strcmp(nm, "memSysPartId") == 0)   { *out = HEAP_BASE; return 1; }` |
| `uglMemCalloc` | L1059 | `if (size == 4 && strcmp(nm, "uglMemCalloc") == 0)   { *out = addr; return 1; }` |
| `uglMemFree` | L1060 | `if (size == 4 && strcmp(nm, "uglMemFree") == 0)     { *out = addr; return 1; }` |
| `__ctype_toupper` | L1061 | `if (size == 4 && strcmp(nm, "__ctype_toupper") == 0){ *out = h->ctype_toupper_ptr; return 1; }` |
| `__stdin` | L1062 | `if (size == 4 && strcmp(nm, "__stdin") == 0)        { *out = h->stdin_ptr; return 1; }` |
| `__stdout` | L1063 | `if (size == 4 && strcmp(nm, "__stdout") == 0)       { *out = h->stdout_ptr; return 1; }` |
| `__stderr` | L1064 | `if (size == 4 && strcmp(nm, "__stderr") == 0)       { *out = h->stderr_ptr; return 1; }` |
| `vxbTimerFuncGet_desc` | L1065 | `if (size == 4 && (strcmp(nm, "vxbTimerFuncGet_desc") == 0 \|\| strcmp(nm, "vxbTimerExtFuncGet_desc") == 0)) {` |
| `vxbTimerExtFuncGet_desc` | L1065 | `if (size == 4 && (strcmp(nm, "vxbTimerFuncGet_desc") == 0 \|\| strcmp(nm, "vxbTimerExtFuncGet_desc") == 0)) {` |

## 3. Critical Milestone Bug Fixes (Documented in `milestone345-report.json`)

1. **VxWorks 6.9 `FILE` Struct Layout:** `FILE_STRIDE = 0x40`, self-ptr at `+0x00`, `0x66` at `+0x0a`, `_p` at `+0x10`, `_r` at `+0x14`. Fixed `HMIList`/`BITMAPLIST`/`Language` resource loading across P2, P1, and LS-6 and resolved the `0x0009fff4` crash in `vInitRegion`.
2. **4 KiB Buffered Stdio in `__srget`:** Buffer pool at `FILE_BUF_BASE = HANDLE_BASE + 0x20000` with sync/invalidation across stdio ops (`invalidate_fp_buf`). Reduced P2 `__srget` calls from **1,887,501 → 463** and 500 ms runtime from **864.0 ms → 100.2 ms**.
3. **WindML UGL `uglColorAlloc` + `THUNK_UGL_PXSET`:** Fixed argument order (`pRgbColors=r4`, `pColorIndex=r5`, `pUglColors=r6`, `numColors=r7`) and added pixel-set vtable thunk at `UGL_DEV_ID + 0x4C`, rendering 76,988–79,051 non-zero RGB565 pixels.
4. **`select()` Anti-Spin & Peer-EOF Handling:** Guards NULL/sub-ms/repeated-`{0,0}` `select()` polls to prevent cooperative fiber starvation; second consecutive 0-byte TCP `recv()` returns `-1` with VxWorks `ECONNRESET` (`0x36`).

## 4. Complete Function Import Reference (280 Imports)

### Memory / string (34 imports)

| Import Symbol | Line | Dispatch Signature / Behavior |
| :--- | ---: | :--- |
| `memcpy` | L1418 | `if (strcmp(nm, "memcpy") == 0 \|\| strcmp(nm, "memmove") == 0) { uint32_t d = cpu->r[3], s = cpu->r[4], n = cpu->r[5];` |
| `memmove` | L1418 | `if (strcmp(nm, "memcpy") == 0 \|\| strcmp(nm, "memmove") == 0) { uint32_t d = cpu->r[3], s = cpu->r[4], n = cpu->r[5];` |
| `memset` | L1424 | `if (strcmp(nm, "memset") == 0) { uint32_t d = cpu->r[3], c = cpu->r[4] & 0xFFu, n = cpu->r[5];` |
| `bzero` | L1429 | `if (strcmp(nm, "bzero") == 0) { uint32_t d = cpu->r[3], n = cpu->r[4];` |
| `memcmp` | L1434 | `if (strcmp(nm, "memcmp") == 0) { uint32_t a = cpu->r[3], b = cpu->r[4], n = cpu->r[5];` |
| `memchr` | L1440 | `if (strcmp(nm, "memchr") == 0) { uint32_t a = cpu->r[3], c = cpu->r[4] & 0xFFu, n = cpu->r[5];` |
| `strlen` | L1448 | `if (strcmp(nm, "strlen") == 0) { uint32_t a = cpu->r[3], len = 0;` |
| `strcpy` | L1453 | `if (strcmp(nm, "strcpy") == 0) { uint32_t d = cpu->r[3], s = cpu->r[4], i = 0;` |
| `strncpy` | L1463 | `if (strcmp(nm, "strncpy") == 0) { uint32_t d = cpu->r[3], s = cpu->r[4], n = cpu->r[5], i = 0;` |
| `strcat` | L1474 | `if (strcmp(nm, "strcat") == 0) { uint32_t d = cpu->r[3], s = cpu->r[4], di = 0, si = 0;` |
| `strncat` | L1485 | `if (strcmp(nm, "strncat") == 0) { uint32_t d = cpu->r[3], s = cpu->r[4], n = cpu->r[5], di = 0, si = 0;` |
| `strcmp` | L1497 | `if (strcmp(nm, "strcmp") == 0) { char a[512], b[512];` |
| `strncmp` | L1503 | `if (strcmp(nm, "strncmp") == 0) { char a[512], b[512];` |
| `strchr` | L1509 | `if (strcmp(nm, "strchr") == 0) { uint32_t a = cpu->r[3]; uint8_t target = (uint8_t)cpu->r[4];` |
| `strrchr` | L1518 | `if (strcmp(nm, "strrchr") == 0) { uint32_t a = cpu->r[3], last = 0; uint8_t target = (uint8_t)cpu->r[4];` |
| `strcspn` | L1527 | `if (strcmp(nm, "strcspn") == 0) { char a[512], b[256];` |
| `atoi` | L1533 | `if (strcmp(nm, "atoi") == 0 \|\| strcmp(nm, "atol") == 0) { char s[128]; g_read_str(h, cpu->r[3], s, sizeof(s));` |
| `atol` | L1533 | `if (strcmp(nm, "atoi") == 0 \|\| strcmp(nm, "atol") == 0) { char s[128]; g_read_str(h, cpu->r[3], s, sizeof(s));` |
| `atof` | L1537 | `if (strcmp(nm, "atof") == 0 \|\| strcmp(nm, "strtod") == 0) { char s[128]; g_read_str(h, cpu->r[3], s, sizeof(s));` |
| `strtod` | L1537 | `if (strcmp(nm, "atof") == 0 \|\| strcmp(nm, "strtod") == 0) { char s[128]; g_read_str(h, cpu->r[3], s, sizeof(s));` |
| `strtol` | L1543 | `if (strcmp(nm, "strtol") == 0) { char s[128]; g_read_str(h, cpu->r[3], s, sizeof(s));` |
| `strtoul` | L1549 | `if (strcmp(nm, "strtoul") == 0) { char s[128]; g_read_str(h, cpu->r[3], s, sizeof(s));` |
| `abs` | L1555 | `if (strcmp(nm, "abs") == 0) { int32_t x = (int32_t)cpu->r[3]; cpu->r[3] = (uint32_t)(x < 0 ? -x : x); return; }` |
| `fabs` | L1556 | `if (strcmp(nm, "fabs") == 0) { cpu->f[1] = fabs(cpu->f[1]); return; }` |
| `tolower` | L1557 | `if (strcmp(nm, "tolower") == 0) { cpu->r[3] = (uint32_t)tolower((int)(cpu->r[3] & 0xFFu)); return; }` |
| `toupper` | L1558 | `if (strcmp(nm, "toupper") == 0) { cpu->r[3] = (uint32_t)toupper((int)(cpu->r[3] & 0xFFu)); return; }` |
| `sin` | L1559 | `if (strcmp(nm, "sin") == 0) { cpu->f[1] = sin(cpu->f[1]); return; }` |
| `cos` | L1560 | `if (strcmp(nm, "cos") == 0) { cpu->f[1] = cos(cpu->f[1]); return; }` |
| `asin` | L1561 | `if (strcmp(nm, "asin") == 0) { cpu->f[1] = asin(cpu->f[1]); return; }` |
| `sqrt` | L1562 | `if (strcmp(nm, "sqrt") == 0) { cpu->f[1] = sqrt(cpu->f[1]); return; }` |
| `pow` | L1563 | `if (strcmp(nm, "pow") == 0) { cpu->f[1] = pow(cpu->f[1], cpu->f[2]); return; }` |
| `ldexp` | L1564 | `if (strcmp(nm, "ldexp") == 0 \|\| strcmp(nm, "ldexpf") == 0 \|\| strcmp(nm, "ldexpl") == 0) { cpu->f[1] = ldexp(cpu->f[1], (int)cpu->r[3]); return;` |
| `ldexpf` | L1564 | `if (strcmp(nm, "ldexp") == 0 \|\| strcmp(nm, "ldexpf") == 0 \|\| strcmp(nm, "ldexpl") == 0) { cpu->f[1] = ldexp(cpu->f[1], (int)cpu->r[3]); return;` |
| `ldexpl` | L1564 | `if (strcmp(nm, "ldexp") == 0 \|\| strcmp(nm, "ldexpf") == 0 \|\| strcmp(nm, "ldexpl") == 0) { cpu->f[1] = ldexp(cpu->f[1], (int)cpu->r[3]); return;` |

### Heap (8 imports)

| Import Symbol | Line | Dispatch Signature / Behavior |
| :--- | ---: | :--- |
| `malloc` | L1569 | `if (strcmp(nm, "malloc") == 0) { cpu->r[3] = g_alloc(h, cpu->r[3]); return; }` |
| `calloc` | L1570 | `if (strcmp(nm, "calloc") == 0) { uint32_t n = cpu->r[3] * cpu->r[4];` |
| `realloc` | L1576 | `if (strcmp(nm, "realloc") == 0) { uint32_t oldp = cpu->r[3], newsz = cpu->r[4];` |
| `free` | L1586 | `if (strcmp(nm, "free") == 0) { return; } /* bump allocator PoC */` |
| `memFindMax` | L1587 | `if (strcmp(nm, "memFindMax") == 0) { cpu->r[3] = (HEAP_END - h->heap_cur); return; }` |
| `memPartInfoGet` | L1588 | `if (strcmp(nm, "memPartInfoGet") == 0) { cpu->r[3] = 0u; return; }` |
| `errnoGet` | L1589 | `if (strcmp(nm, "errnoGet") == 0) { cpu->r[3] = gr32(h, ERRNO_ADDR); return; }` |
| `__errno` | L1590 | `if (strcmp(nm, "__errno") == 0) { cpu->r[3] = ERRNO_ADDR; return; }` |

### Formatting (6 imports)

| Import Symbol | Line | Dispatch Signature / Behavior |
| :--- | ---: | :--- |
| `sprintf` | L1593 | `if (strcmp(nm, "sprintf") == 0) { char fmt[512], buf[2048];` |
| `snprintf` | L1600 | `if (strcmp(nm, "snprintf") == 0) { char fmt[512], buf[2048];` |
| `printf` | L1608 | `if (strcmp(nm, "printf") == 0 \|\| strcmp(nm, "logMsg") == 0 \|\| strcmp(nm, "WGLogMsg") == 0) { char fmt[512], buf[2048];` |
| `logMsg` | L1608 | `if (strcmp(nm, "printf") == 0 \|\| strcmp(nm, "logMsg") == 0 \|\| strcmp(nm, "WGLogMsg") == 0) { char fmt[512], buf[2048];` |
| `WGLogMsg` | L1608 | `if (strcmp(nm, "printf") == 0 \|\| strcmp(nm, "logMsg") == 0 \|\| strcmp(nm, "WGLogMsg") == 0) { char fmt[512], buf[2048];` |
| `puts` | L1615 | `if (strcmp(nm, "puts") == 0) { char s[512]; g_read_str(h, cpu->r[3], s, sizeof(s));` |

### File I/O (virtual FS rooted at fs_root) (11 imports)

| Import Symbol | Line | Dispatch Signature / Behavior |
| :--- | ---: | :--- |
| `fopen` | L1622 | `if (strcmp(nm, "fopen") == 0) { char gp[256], mode[16], hp[1024];` |
| `fclose` | L1654 | `if (strcmp(nm, "fclose") == 0) { uint32_t a = cpu->r[3];` |
| `fread` | L1665 | `if (strcmp(nm, "fread") == 0) { uint32_t dst = cpu->r[3], sz = cpu->r[4], cnt = cpu->r[5], fa = cpu->r[6];` |
| `fwrite` | L1674 | `if (strcmp(nm, "fwrite") == 0) { uint32_t src = cpu->r[3], sz = cpu->r[4], cnt = cpu->r[5], fa = cpu->r[6];` |
| `fseek` | L1683 | `if (strcmp(nm, "fseek") == 0) { uint32_t fa = cpu->r[3];` |
| `fgets` | L1692 | `if (strcmp(nm, "fgets") == 0) { uint32_t dst = cpu->r[3]; int n = (int)cpu->r[4]; uint32_t fa = cpu->r[5];` |
| `fflush` | L1702 | `if (strcmp(nm, "fflush") == 0) { cpu->r[3] = 0u; return; }` |
| `stat` | L1703 | `if (strcmp(nm, "stat") == 0) { char gp[256], hp[1024];` |
| `ioDefPathGet` | L1718 | `if (strcmp(nm, "ioDefPathGet") == 0) { char p[260]; snprintf(p, sizeof(p), "/%s", h->cwd);` |
| `ioDefPathSet` | L1723 | `if (strcmp(nm, "ioDefPathSet") == 0 \|\| strcmp(nm, "chdir") == 0) { char gp[256]; g_read_str(h, cpu->r[3], gp, sizeof(gp));` |
| `chdir` | L1723 | `if (strcmp(nm, "ioDefPathSet") == 0 \|\| strcmp(nm, "chdir") == 0) { char gp[256]; g_read_str(h, cpu->r[3], gp, sizeof(gp));` |

### Clocks, delays, atomics (24 imports)

| Import Symbol | Line | Dispatch Signature / Behavior |
| :--- | ---: | :--- |
| `sysClkRateGet` | L1731 | `if (strcmp(nm, "sysClkRateGet") == 0) { cpu->r[3] = h->tick_rate; return; }` |
| `sysClkRateSet` | L1732 | `if (strcmp(nm, "sysClkRateSet") == 0) { if (cpu->r[3] > 0) h->tick_rate = cpu->r[3]; cpu->r[3] = 0u; return; }` |
| `sysMsToTicks` | L1733 | `if (strcmp(nm, "sysMsToTicks") == 0) { cpu->r[3] = (uint32_t)(((uint64_t)cpu->r[3] * h->tick_rate + 999u) / 1000u); return; }` |
| `sysGetCsbClock` | L1734 | `if (strcmp(nm, "sysGetCsbClock") == 0) { cpu->r[3] = 198000000u; return; }` |
| `sysTimestampFreq` | L1735 | `if (strcmp(nm, "sysTimestampFreq") == 0) { cpu->r[3] = 49500000u; return; }` |
| `sysTimestampPeriod` | L1736 | `if (strcmp(nm, "sysTimestampPeriod") == 0) { cpu->r[3] = 49500000u / h->tick_rate; return; }` |
| `sysTimestampLock` | L1737 | `if (strcmp(nm, "sysTimestampLock") == 0) { LARGE_INTEGER now; QueryPerformanceCounter(&now);` |
| `vxTimeBaseGet` | L1742 | `if (strcmp(nm, "vxTimeBaseGet") == 0) { LARGE_INTEGER now; QueryPerformanceCounter(&now);` |
| `taskDelay` | L1750 | `if (strcmp(nm, "taskDelay") == 0) { uint32_t tk = cpu->r[3];` |
| `WW_SleepMillisec` | L1766 | `if (strcmp(nm, "WW_SleepMillisec") == 0 \|\| strcmp(nm, "vxbMsDelay") == 0) { uint32_t ms = cpu->r[3];` |
| `vxbMsDelay` | L1766 | `if (strcmp(nm, "WW_SleepMillisec") == 0 \|\| strcmp(nm, "vxbMsDelay") == 0) { uint32_t ms = cpu->r[3];` |
| `WW_SleepSeconds` | L1777 | `if (strcmp(nm, "WW_SleepSeconds") == 0) { uint32_t s = cpu->r[3];` |
| `vxbUsDelay` | L1788 | `if (strcmp(nm, "vxbUsDelay") == 0) { h->ticks += 1u;` |
| `vxAtomic32Get` | L1792 | `if (strcmp(nm, "vxAtomic32Get") == 0) { cpu->r[3] = gr32(h, cpu->r[3]); return; }` |
| `vxAtomic32Set` | L1793 | `if (strcmp(nm, "vxAtomic32Set") == 0) { uint32_t old = gr32(h, cpu->r[3]); gw32(h, cpu->r[3], cpu->r[4]); cpu->r[3] = old; return; }` |
| `vxAtomic32Inc` | L1794 | `if (strcmp(nm, "vxAtomic32Inc") == 0) { uint32_t old = gr32(h, cpu->r[3]); gw32(h, cpu->r[3], old + 1u); cpu->r[3] = old; return; }` |
| `time` | L1795 | `if (strcmp(nm, "time") == 0) { uint32_t t = (uint32_t)((int64_t)time(NULL) + h->wall_time_offset);` |
| `clock_gettime` | L1800 | `if (strcmp(nm, "clock_gettime") == 0) { uint32_t sec = (uint32_t)((int64_t)time(NULL) + h->wall_time_offset);` |
| `clock_getres` | L1806 | `if (strcmp(nm, "clock_getres") == 0) { uint32_t res_ns = 1000000000u / (h->tick_rate ? h->tick_rate : 200u);` |
| `clock_setres` | L1811 | `if (strcmp(nm, "clock_setres") == 0 \|\| strcmp(nm, "clock_settime") == 0) {` |
| `clock_settime` | L1811 | `if (strcmp(nm, "clock_setres") == 0 \|\| strcmp(nm, "clock_settime") == 0) {` |
| `localtime` | L1818 | `if (strcmp(nm, "localtime") == 0 \|\| strcmp(nm, "localtime_r") == 0) { time_t t = (time_t)((cpu->r[3] && guest_ok(h, cpu->r[3], 4)) ? (int64_t)gr32(h, cpu->r[3]) : ((int64_t)time(NU` |
| `localtime_r` | L1818 | `if (strcmp(nm, "localtime") == 0 \|\| strcmp(nm, "localtime_r") == 0) { time_t t = (time_t)((cpu->r[3] && guest_ok(h, cpu->r[3], 4)) ? (int64_t)gr32(h, cpu->r[3]) : ((int64_t)time(NU` |
| `mktime` | L1838 | `if (strcmp(nm, "mktime") == 0) { if (cpu->r[3] && guest_ok(h, cpu->r[3], 36)) {` |

### VxWorks RTOS: Tasks, Semaphores, MsgQs (29 imports)

| Import Symbol | Line | Dispatch Signature / Behavior |
| :--- | ---: | :--- |
| `taskIdSelf` | L1855 | `if (strcmp(nm, "taskIdSelf") == 0) { cpu->r[3] = current_tid(h); return; }` |
| `taskName` | L1856 | `if (strcmp(nm, "taskName") == 0) { uint32_t tid = cpu->r[3] ? cpu->r[3] : current_tid(h);` |
| `taskNameToId` | L1862 | `if (strcmp(nm, "taskNameToId") == 0) { char tn[64]; g_read_str(h, cpu->r[3], tn, sizeof(tn));` |
| `taskStatusString` | L1869 | `if (strcmp(nm, "taskStatusString") == 0) { int idx = find_task_idx(h, cpu->r[3]);` |
| `taskLock` | L1875 | `if (strcmp(nm, "taskLock") == 0 \|\| strcmp(nm, "taskUnlock") == 0 \|\| strcmp(nm, "intUnlock") == 0) { cpu->r[3] = 0u; return; }` |
| `taskUnlock` | L1875 | `if (strcmp(nm, "taskLock") == 0 \|\| strcmp(nm, "taskUnlock") == 0 \|\| strcmp(nm, "intUnlock") == 0) { cpu->r[3] = 0u; return; }` |
| `intUnlock` | L1875 | `if (strcmp(nm, "taskLock") == 0 \|\| strcmp(nm, "taskUnlock") == 0 \|\| strcmp(nm, "intUnlock") == 0) { cpu->r[3] = 0u; return; }` |
| `intLock` | L1876 | `if (strcmp(nm, "intLock") == 0) { cpu->r[3] = 0u; return; }` |
| `intEnable` | L1877 | `if (strcmp(nm, "intEnable") == 0) { cpu->r[3] = 0u; return; }` |
| `taskIdVerify` | L1878 | `if (strcmp(nm, "taskIdVerify") == 0) { uint32_t tid = cpu->r[3];` |
| `taskPrioritySet` | L1882 | `if (strcmp(nm, "taskPrioritySet") == 0) { int idx = find_task_idx(h, cpu->r[3]);` |
| `taskPriorityGet` | L1887 | `if (strcmp(nm, "taskPriorityGet") == 0) { int idx = find_task_idx(h, cpu->r[3]);` |
| `taskSuspend` | L1892 | `if (strcmp(nm, "taskSuspend") == 0) { uint32_t tid = cpu->r[3] ? cpu->r[3] : current_tid(h);` |
| `taskResume` | L1902 | `if (strcmp(nm, "taskResume") == 0) { int idx = find_task_idx(h, cpu->r[3]);` |
| `taskDelete` | L1907 | `if (strcmp(nm, "taskDelete") == 0) { uint32_t tid = cpu->r[3] ? cpu->r[3] : current_tid(h);` |
| `taskIsSuspended` | L1916 | `if (strcmp(nm, "taskIsSuspended") == 0) { int idx = find_task_idx(h, cpu->r[3]);` |
| `taskSpawn` | L1920 | `if (strcmp(nm, "taskSpawn") == 0 \|\| strcmp(nm, "WW_CreateProcess") == 0) { if (h->task_count >= MAX_TASKS) { cpu->r[3] = (uint32_t)-1; return; }` |
| `WW_CreateProcess` | L1920 | `if (strcmp(nm, "taskSpawn") == 0 \|\| strcmp(nm, "WW_CreateProcess") == 0) { if (h->task_count >= MAX_TASKS) { cpu->r[3] = (uint32_t)-1; return; }` |
| `semMCreate` | L1945 | `if (strcmp(nm, "semMCreate") == 0 \|\| strcmp(nm, "semCCreate") == 0) { if (h->sem_count >= MAX_SEMS) { cpu->r[3] = 0u; return; }` |
| `semCCreate` | L1945 | `if (strcmp(nm, "semMCreate") == 0 \|\| strcmp(nm, "semCCreate") == 0) { if (h->sem_count >= MAX_SEMS) { cpu->r[3] = 0u; return; }` |
| `semTake` | L1954 | `if (strcmp(nm, "semTake") == 0) { uint32_t sid = cpu->r[3]; int timeout = (int)cpu->r[4];` |
| `semGive` | L1994 | `if (strcmp(nm, "semGive") == 0 \|\| strcmp(nm, "semFlush") == 0 \|\| strcmp(nm, "semDelete") == 0) { uint32_t sid = cpu->r[3];` |
| `semFlush` | L1994 | `if (strcmp(nm, "semGive") == 0 \|\| strcmp(nm, "semFlush") == 0 \|\| strcmp(nm, "semDelete") == 0) { uint32_t sid = cpu->r[3];` |
| `semDelete` | L1994 | `if (strcmp(nm, "semGive") == 0 \|\| strcmp(nm, "semFlush") == 0 \|\| strcmp(nm, "semDelete") == 0) { uint32_t sid = cpu->r[3];` |
| `msgQCreate` | L2010 | `if (strcmp(nm, "msgQCreate") == 0) { if (h->msgq_count >= MAX_MSGQS) { cpu->r[3] = 0u; return; }` |
| `msgQNumMsgs` | L2019 | `if (strcmp(nm, "msgQNumMsgs") == 0) { for (int i = 0; i < h->msgq_count; i++) if (h->msgqs[i].id == cpu->r[3]) { cpu->r[3] = (uint32_t)h->msgqs[i].count; return; }` |
| `msgQDelete` | L2023 | `if (strcmp(nm, "msgQDelete") == 0) { cpu->r[3] = 0u; return; }` |
| `msgQSend` | L2024 | `if (strcmp(nm, "msgQSend") == 0) { for (int i = 0; i < h->msgq_count; i++) if (h->msgqs[i].id == cpu->r[3]) {` |
| `msgQReceive` | L2036 | `if (strcmp(nm, "msgQReceive") == 0) { uint32_t qid = cpu->r[3]; uint32_t dst = cpu->r[4]; uint32_t req = cpu->r[5]; int timeout = (int)cpu->r[6];` |

### Woodward paths, symbol table, identity & BSP (31 imports)

| Import Symbol | Line | Dispatch Signature / Behavior |
| :--- | ---: | :--- |
| `WGSymFindByName` | L2068 | `if (strcmp(nm, "WGSymFindByName") == 0) { char sname[128]; g_read_str(h, cpu->r[3], sname, sizeof(sname));` |
| `WGGetFootprintPartNumber` | L2085 | `if (strcmp(nm, "WGGetFootprintPartNumber") == 0) { const char *fp = h->footprint[0] ? h->footprint : "5418-6197";` |
| `WGGetItemNumber` | L2090 | `if (strcmp(nm, "WGGetItemNumber") == 0) { const char *it = h->item_number[0] ? h->item_number : "EG3500XTP2";` |
| `WGClkConnect` | L2095 | `if (strcmp(nm, "WGClkConnect") == 0) { h->clk_hook_fn = cpu->r[3]; h->clk_hook_arg = cpu->r[4];` |
| `WGClkDisconnect` | L2099 | `if (strcmp(nm, "WGClkDisconnect") == 0) { h->clk_hook_fn = 0; cpu->r[3] = 0u; return; }` |
| `WGRebootHookAdd` | L2100 | `if (strcmp(nm, "WGRebootHookAdd") == 0) { if (h->reboot_hook_count < 16) h->reboot_hooks[h->reboot_hook_count++] = cpu->r[3];` |
| `WGRebootHookDelete` | L2104 | `if (strcmp(nm, "WGRebootHookDelete") == 0) { cpu->r[3] = 0u; return; }` |
| `timerPulse` | L2105 | `if (strcmp(nm, "timerPulse") == 0 \|\| strcmp(nm, "Stop_AC_timer") == 0) { cpu->r[3] = 0u; return; }` |
| `Stop_AC_timer` | L2105 | `if (strcmp(nm, "timerPulse") == 0 \|\| strcmp(nm, "Stop_AC_timer") == 0) { cpu->r[3] = 0u; return; }` |
| `WWPath_GetApplicationPath` | L2106 | `if (strcmp(nm, "WWPath_GetApplicationPath") == 0) { cpu->r[3] = g_intern_str(h, "/HD1FX/Woodward/Applications/"); return; }` |
| `WWPath_GetApplicationRAMPath` | L2107 | `if (strcmp(nm, "WWPath_GetApplicationRAMPath") == 0) { cpu->r[3] = g_intern_str(h, "/RAM/"); return; }` |
| `WWPath_GetSystemFilePath` | L2108 | `if (strcmp(nm, "WWPath_GetSystemFilePath") == 0) { cpu->r[3] = g_intern_str(h, "/OS/System/"); return; }` |
| `WWPath_GetApplicationLogPath` | L2109 | `if (strcmp(nm, "WWPath_GetApplicationLogPath") == 0) { cpu->r[3] = g_intern_str(h, "/HD1FX/Woodward/Logs/"); return; }` |
| `WWPath_GetSystemLogPath` | L2110 | `if (strcmp(nm, "WWPath_GetSystemLogPath") == 0) { cpu->r[3] = g_intern_str(h, "/HD1FX/Woodward/Logs/"); return; }` |
| `WWPath_GetSystemRegistryPath` | L2111 | `if (strcmp(nm, "WWPath_GetSystemRegistryPath") == 0) { cpu->r[3] = g_intern_str(h, "/OS/System/"); return; }` |
| `WWPath_GetSystemServicePackPath` | L2112 | `if (strcmp(nm, "WWPath_GetSystemServicePackPath") == 0) { cpu->r[3] = g_intern_str(h, "/HD1FX/ServicePacks/"); return; }` |
| `WGGetTargetName` | L2113 | `if (strcmp(nm, "WGGetTargetName") == 0) { if (cpu->r[3]) g_write_bytes(h, cpu->r[3], "EG3500XT-HLE", 13);` |
| `WGGetBootFlag` | L2117 | `if (strcmp(nm, "WGGetBootFlag") == 0) { cpu->r[3] = 0u; return; }` |
| `WGSetBootFlag` | L2118 | `if (strcmp(nm, "WGSetBootFlag") == 0 \|\| strcmp(nm, "WGClearBootFlag") == 0) { cpu->r[3] = 0u; return; }` |
| `WGClearBootFlag` | L2118 | `if (strcmp(nm, "WGSetBootFlag") == 0 \|\| strcmp(nm, "WGClearBootFlag") == 0) { cpu->r[3] = 0u; return; }` |
| `watchdogAutonomousDisable` | L2119 | `if (strcmp(nm, "watchdogAutonomousDisable") == 0) { cons_append(h, "hw", "watchdogAutonomousDisable (no physical watchdog)");` |
| `watchdogAutonomousEnable` | L2123 | `if (strcmp(nm, "watchdogAutonomousEnable") == 0 \|\| strcmp(nm, "watchdogRefreshUnconditionally") == 0 \|\| strcmp(nm, "watchdogTickle") == 0 \|\|` |
| `watchdogRefreshUnconditionally` | L2124 | `strcmp(nm, "watchdogRefreshUnconditionally") == 0 \|\| strcmp(nm, "watchdogTickle") == 0 \|\| strcmp(nm, "WGFlashLed") == 0) {` |
| `watchdogTickle` | L2124 | `strcmp(nm, "watchdogRefreshUnconditionally") == 0 \|\| strcmp(nm, "watchdogTickle") == 0 \|\| strcmp(nm, "WGFlashLed") == 0) {` |
| `WGFlashLed` | L2125 | `strcmp(nm, "WGFlashLed") == 0) { cpu->r[3] = 0u; return;` |
| `WGGetTimer` | L2128 | `if (strcmp(nm, "WGGetTimer") == 0) { LARGE_INTEGER now; QueryPerformanceCounter(&now);` |
| `WGGetTime` | L2133 | `if (strcmp(nm, "WGGetTime") == 0) { time_t t = time(NULL);` |
| `WGDriveSpaceAvailable` | L2138 | `if (strcmp(nm, "WGDriveSpaceAvailable") == 0) { cpu->r[3] = 0u; return; }` |
| `WGAccountsInit` | L2139 | `if (strcmp(nm, "WGAccountsInit") == 0 \|\| strcmp(nm, "SetDefaultAccount") == 0) { cpu->r[3] = 0u; return; }` |
| `SetDefaultAccount` | L2139 | `if (strcmp(nm, "WGAccountsInit") == 0 \|\| strcmp(nm, "SetDefaultAccount") == 0) { cpu->r[3] = 0u; return; }` |
| `WGGetAccountManagement` | L2140 | `if (strcmp(nm, "WGGetAccountManagement") == 0) { cpu->r[3] = 0u; return; }` |

### Additional POSIX/VxWorks file & dir ops (23 imports)

| Import Symbol | Line | Dispatch Signature / Behavior |
| :--- | ---: | :--- |
| `pathCat` | L2143 | `if (strcmp(nm, "pathCat") == 0) { char d[256], f[256], out[512];` |
| `open` | L2156 | `if (strcmp(nm, "open") == 0 \|\| strcmp(nm, "creat") == 0) { char gp[256], hp[1024];` |
| `creat` | L2156 | `if (strcmp(nm, "open") == 0 \|\| strcmp(nm, "creat") == 0) { char gp[256], hp[1024];` |
| `close` | L2180 | `if (strcmp(nm, "close") == 0) { int fd = (int)cpu->r[3];` |
| `read` | L2190 | `if (strcmp(nm, "read") == 0) { int fd = (int)cpu->r[3]; uint32_t buf = cpu->r[4], n = cpu->r[5];` |
| `write` | L2223 | `if (strcmp(nm, "write") == 0) { int fd = (int)cpu->r[3]; uint32_t buf = cpu->r[4], n = cpu->r[5];` |
| `lseek` | L2246 | `if (strcmp(nm, "lseek") == 0) { int fd = (int)cpu->r[3];` |
| `fstat` | L2255 | `if (strcmp(nm, "fstat") == 0) { int fd = (int)cpu->r[3];` |
| `opendir` | L2268 | `if (strcmp(nm, "opendir") == 0) { char gp[256], hp[1024], pat[1040];` |
| `readdir` | L2285 | `if (strcmp(nm, "readdir") == 0) { uint32_t da = cpu->r[3];` |
| `closedir` | L2303 | `if (strcmp(nm, "closedir") == 0) { uint32_t da = cpu->r[3];` |
| `mkdir` | L2314 | `if (strcmp(nm, "mkdir") == 0) { char gp[256], hp[1024]; g_read_str(h, cpu->r[3], gp, sizeof(gp));` |
| `remove` | L2320 | `if (strcmp(nm, "remove") == 0 \|\| strcmp(nm, "rm") == 0 \|\| strcmp(nm, "xdelete") == 0) { char gp[256], hp[1024]; g_read_str(h, cpu->r[3], gp, sizeof(gp));` |
| `rm` | L2320 | `if (strcmp(nm, "remove") == 0 \|\| strcmp(nm, "rm") == 0 \|\| strcmp(nm, "xdelete") == 0) { char gp[256], hp[1024]; g_read_str(h, cpu->r[3], gp, sizeof(gp));` |
| `xdelete` | L2320 | `if (strcmp(nm, "remove") == 0 \|\| strcmp(nm, "rm") == 0 \|\| strcmp(nm, "xdelete") == 0) { char gp[256], hp[1024]; g_read_str(h, cpu->r[3], gp, sizeof(gp));` |
| `rename` | L2326 | `if (strcmp(nm, "rename") == 0 \|\| strcmp(nm, "mv") == 0) { char a[256], b[256], ha[1024], hb[1024];` |
| `mv` | L2326 | `if (strcmp(nm, "rename") == 0 \|\| strcmp(nm, "mv") == 0) { char a[256], b[256], ha[1024], hb[1024];` |
| `fgetc` | L2333 | `if (strcmp(nm, "fgetc") == 0) { uint32_t fa = cpu->r[3];` |
| `fputc` | L2342 | `if (strcmp(nm, "fputc") == 0) { uint32_t fa = cpu->r[4];` |
| `fprintf` | L2351 | `if (strcmp(nm, "fprintf") == 0) { char fmt[512], buf[2048];` |
| `ioctl` | L2363 | `if (strcmp(nm, "ioctl") == 0) { int fd = (int)cpu->r[3];` |
| `isatty` | L2382 | `if (strcmp(nm, "isatty") == 0) { cpu->r[3] = 0u; return; }` |
| `ioGlobalStdGet` | L2383 | `if (strcmp(nm, "ioGlobalStdGet") == 0) { cpu->r[3] = cpu->r[3]; return; }` |

### WindML UGL Graphics (backed by guest RGB565 framebuffer) (25 imports)

| Import Symbol | Line | Dispatch Signature / Behavior |
| :--- | ---: | :--- |
| `uglMemCalloc` | L2386 | `if (strcmp(nm, "uglMemCalloc") == 0) { uint32_t n = cpu->r[4] * cpu->r[5];` |
| `uglMemFree` | L2392 | `if (strcmp(nm, "uglMemFree") == 0) { return; }` |
| `uglDisplayOpen` | L2393 | `if (strcmp(nm, "uglDisplayOpen") == 0) { if (!h->ugl_fb_addr) h->ugl_fb_addr = UGL_FB_ADDR;` |
| `uglDisplayClose` | L2399 | `if (strcmp(nm, "uglDisplayClose") == 0) { h->ugl_open = 0u; cpu->r[3] = 0u; return; }` |
| `uglRegistryFind` | L2400 | `if (strcmp(nm, "uglRegistryFind") == 0) { gw32(h, UGL_REG_ENT + 4u, UGL_DEV_ID);` |
| `uglGcCreate` | L2404 | `if (strcmp(nm, "uglGcCreate") == 0) { gw32(h, UGL_GC_ID + 0u, UGL_DEV_ID);` |
| `uglGcDestroy` | L2410 | `if (strcmp(nm, "uglGcDestroy") == 0) { cpu->r[3] = 0u; return; }` |
| `uglInfo` | L2411 | `if (strcmp(nm, "uglInfo") == 0) { uint32_t out = cpu->r[5];` |
| `uglColorAlloc` | L2422 | `if (strcmp(nm, "uglColorAlloc") == 0) { /* WindML UGL: uglColorAlloc(devId, pRgbColors, pColorIndex, pUglColors, numColors) */` |
| `uglBackgroundColorSet` | L2438 | `if (strcmp(nm, "uglBackgroundColorSet") == 0) { h->ugl_bg = cpu->r[4]; cpu->r[3] = 0u; return; }` |
| `uglForegroundColorSet` | L2439 | `if (strcmp(nm, "uglForegroundColorSet") == 0) { h->ugl_fg = cpu->r[4]; cpu->r[3] = 0u; return; }` |
| `uglRectangle` | L2440 | `if (strcmp(nm, "uglRectangle") == 0) { fb_draw_rect(h, (int)(int32_t)cpu->r[4], (int)(int32_t)cpu->r[5], (int)(int32_t)cpu->r[6], (int)(int32_t)cpu->r[7],` |
| `uglLine` | L2445 | `if (strcmp(nm, "uglLine") == 0) { fb_draw_line(h, (int)(int32_t)cpu->r[4], (int)(int32_t)cpu->r[5], (int)(int32_t)cpu->r[6], (int)(int32_t)cpu->r[7],` |
| `uglLineWidthSet` | L2450 | `if (strcmp(nm, "uglLineWidthSet") == 0) { uint32_t lw = cpu->r[4];` |
| `__ugl_pixel_get_vfn` | L2457 | `if (strcmp(nm, "__ugl_pixel_get_vfn") == 0) { /* (dev, &point{x,y}, &out_color) */` |
| `uglRegionCreate` | L2465 | `if (strcmp(nm, "uglRegionCreate") == 0) { cpu->r[3] = UGL_RGN_ID; return; }` |
| `uglRegionDestroy` | L2466 | `if (strcmp(nm, "uglRegionDestroy") == 0 \|\| strcmp(nm, "uglRegionRectInclude") == 0 \|\| strcmp(nm, "uglClipRegionSet") == 0 \|\| strcmp(nm, "uglBatchStart") == 0 \|\|` |
| `uglRegionRectInclude` | L2466 | `if (strcmp(nm, "uglRegionDestroy") == 0 \|\| strcmp(nm, "uglRegionRectInclude") == 0 \|\| strcmp(nm, "uglClipRegionSet") == 0 \|\| strcmp(nm, "uglBatchStart") == 0 \|\|` |
| `uglClipRegionSet` | L2467 | `strcmp(nm, "uglClipRegionSet") == 0 \|\| strcmp(nm, "uglBatchStart") == 0 \|\| strcmp(nm, "uglBatchEnd") == 0 \|\|` |
| `uglBatchStart` | L2467 | `strcmp(nm, "uglClipRegionSet") == 0 \|\| strcmp(nm, "uglBatchStart") == 0 \|\| strcmp(nm, "uglBatchEnd") == 0 \|\|` |
| `uglBatchEnd` | L2468 | `strcmp(nm, "uglBatchEnd") == 0 \|\| strcmp(nm, "uglLineStyleSet") == 0 \|\|` |
| `uglLineStyleSet` | L2469 | `strcmp(nm, "uglLineStyleSet") == 0 \|\| strcmp(nm, "drawString") == 0 \|\| strcmp(nm, "ProgressBargraph") == 0) {` |
| `drawString` | L2470 | `strcmp(nm, "drawString") == 0 \|\| strcmp(nm, "ProgressBargraph") == 0) { cpu->r[3] = 0u; return;` |
| `ProgressBargraph` | L2470 | `strcmp(nm, "drawString") == 0 \|\| strcmp(nm, "ProgressBargraph") == 0) { cpu->r[3] = 0u; return;` |
| `getScreenBuffer` | L2473 | `if (strcmp(nm, "getScreenBuffer") == 0) { cpu->r[3] = UGL_FB_ADDR; return; }` |

### MSCAN virtual CAN driver (wired to XtShmLink CAN rings when enabled) (61 imports)

| Import Symbol | Line | Dispatch Signature / Behavior |
| :--- | ---: | :--- |
| `MSCANOpenController` | L2476 | `if (strcmp(nm, "MSCANOpenController") == 0) { h->can_open_mask \|= (1 << (cpu->r[3] & 3u));` |
| `MSCANGetController` | L2480 | `if (strcmp(nm, "MSCANGetController") == 0) { cpu->r[3] = CAN_CTRL_BASE + (cpu->r[3] & 3u) * 64u; return;` |
| `MSCANTxRequestTask` | L2483 | `if (strcmp(nm, "MSCANTxRequestTask") == 0) { unsigned bus = cpu->r[3] & 3u;` |
| `MSCANCloseController` | L2489 | `if (strcmp(nm, "MSCANCloseController") == 0 \|\| strcmp(nm, "MSCANAintDisable") == 0 \|\| strcmp(nm, "MSCANAintEnable") == 0 \|\|` |
| `MSCANAintDisable` | L2490 | `strcmp(nm, "MSCANAintDisable") == 0 \|\| strcmp(nm, "MSCANAintEnable") == 0 \|\| strcmp(nm, "MSCANBintDisable") == 0 \|\| strcmp(nm, "MSCANBintEnable") == 0 \|\|` |
| `MSCANAintEnable` | L2490 | `strcmp(nm, "MSCANAintDisable") == 0 \|\| strcmp(nm, "MSCANAintEnable") == 0 \|\| strcmp(nm, "MSCANBintDisable") == 0 \|\| strcmp(nm, "MSCANBintEnable") == 0 \|\|` |
| `MSCANBintDisable` | L2491 | `strcmp(nm, "MSCANBintDisable") == 0 \|\| strcmp(nm, "MSCANBintEnable") == 0 \|\| strcmp(nm, "MSCANCintDisable") == 0 \|\| strcmp(nm, "MSCANCintEnable") == 0) {` |
| `MSCANBintEnable` | L2491 | `strcmp(nm, "MSCANBintDisable") == 0 \|\| strcmp(nm, "MSCANBintEnable") == 0 \|\| strcmp(nm, "MSCANCintDisable") == 0 \|\| strcmp(nm, "MSCANCintEnable") == 0) {` |
| `MSCANCintDisable` | L2492 | `strcmp(nm, "MSCANCintDisable") == 0 \|\| strcmp(nm, "MSCANCintEnable") == 0) { cpu->r[3] = 0u; return;` |
| `MSCANCintEnable` | L2492 | `strcmp(nm, "MSCANCintDisable") == 0 \|\| strcmp(nm, "MSCANCintEnable") == 0) { cpu->r[3] = 0u; return;` |
| `inet_addr` | L2497 | `if (strcmp(nm, "inet_addr") == 0) { char s[64]; g_read_str(h, cpu->r[3], s, sizeof(s));` |
| `inet_aton` | L2501 | `if (strcmp(nm, "inet_aton") == 0) { char s[64]; g_read_str(h, cpu->r[3], s, sizeof(s));` |
| `inet_ntoa_b` | L2508 | `if (strcmp(nm, "inet_ntoa_b") == 0) { uint32_t ip = cpu->r[3];` |
| `socket` | L2515 | `if (strcmp(nm, "socket") == 0) { if (!h->wsa_started) { WSADATA wd; WSAStartup(MAKEWORD(2,2), &wd); h->wsa_started = 1; }` |
| `setsockopt` | L2528 | `if (strcmp(nm, "setsockopt") == 0) { int fd = (int)cpu->r[3];` |
| `shutdown` | L2544 | `if (strcmp(nm, "shutdown") == 0) { int fd = (int)cpu->r[3];` |
| `gethostname` | L2552 | `if (strcmp(nm, "gethostname") == 0) { uint32_t buf = cpu->r[3], len = cpu->r[4];` |
| `hostGetByName` | L2562 | `if (strcmp(nm, "hostGetByName") == 0) { char hn[128]; g_read_str(h, cpu->r[3], hn, sizeof(hn));` |
| `bind` | L2573 | `if (strcmp(nm, "bind") == 0) { int fd = (int)cpu->r[3];` |
| `accept` | L2609 | `if (strcmp(nm, "accept") == 0) { int fd = (int)cpu->r[3];` |
| `connect` | L2644 | `if (strcmp(nm, "connect") == 0) { int fd = (int)cpu->r[3];` |
| `recv` | L2662 | `if (strcmp(nm, "recv") == 0 \|\| strcmp(nm, "recvfrom") == 0) { int fd = (int)cpu->r[3];` |
| `recvfrom` | L2662 | `if (strcmp(nm, "recv") == 0 \|\| strcmp(nm, "recvfrom") == 0) { int fd = (int)cpu->r[3];` |
| `send` | L2706 | `if (strcmp(nm, "send") == 0 \|\| strcmp(nm, "sendto") == 0) { int fd = (int)cpu->r[3];` |
| `sendto` | L2706 | `if (strcmp(nm, "send") == 0 \|\| strcmp(nm, "sendto") == 0) { int fd = (int)cpu->r[3];` |
| `select` | L2737 | `if (strcmp(nm, "select") == 0) { int nfds = (int)cpu->r[3];` |
| `listen` | L2804 | `if (strcmp(nm, "listen") == 0) { int fd = (int)cpu->r[3];` |
| `getsockname` | L2811 | `if (strcmp(nm, "getsockname") == 0) { int fd = (int)cpu->r[3];` |
| `WGIPGet` | L2832 | `if (strcmp(nm, "WGIPGet") == 0) { int iface = (int)(cpu->r[3] & 3u);` |
| `WGMaskGet` | L2839 | `if (strcmp(nm, "WGMaskGet") == 0) { if (cpu->r[4]) g_write_bytes(h, cpu->r[4], "255.255.255.0", 14); cpu->r[3] = 0u; return; }` |
| `WGGatewayGet` | L2840 | `if (strcmp(nm, "WGGatewayGet") == 0) { if (cpu->r[4]) g_write_bytes(h, cpu->r[4], "127.0.0.1", 10); cpu->r[3] = 0u; return; }` |
| `WGNetworkAddrGet` | L2841 | `if (strcmp(nm, "WGNetworkAddrGet") == 0) { int iface = (int)(cpu->r[3] & 3u);` |
| `WGNetworkMaskGet` | L2852 | `if (strcmp(nm, "WGNetworkMaskGet") == 0) { if (cpu->r[4]) gw32(h, cpu->r[4], 0xffffff00u);` |
| `WGGetEnetAddress` | L2856 | `if (strcmp(nm, "WGGetEnetAddress") == 0) { if (cpu->r[4]) { uint8_t mac[6] = {0x02,0x00,0x00,0x00,0x00,0x01}; g_write_bytes(h, cpu->r[4], mac, 6); }` |
| `WGNetworkIPString2UINT` | L2860 | `if (strcmp(nm, "WGNetworkIPString2UINT") == 0) { char s[64]; g_read_str(h, cpu->r[3], s, sizeof(s));` |
| `sysClkConnect` | L2870 | `if (strcmp(nm, "sysClkConnect") == 0 \|\| strcmp(nm, "sysClkEnable") == 0 \|\| strcmp(nm, "sysClkDisable") == 0) {` |
| `sysClkEnable` | L2870 | `if (strcmp(nm, "sysClkConnect") == 0 \|\| strcmp(nm, "sysClkEnable") == 0 \|\| strcmp(nm, "sysClkDisable") == 0) {` |
| `sysClkDisable` | L2870 | `if (strcmp(nm, "sysClkConnect") == 0 \|\| strcmp(nm, "sysClkEnable") == 0 \|\| strcmp(nm, "sysClkDisable") == 0) {` |
| `sysAuxClkConnect` | L2873 | `if (strcmp(nm, "sysAuxClkConnect") == 0) { h->aux_clk_fn = cpu->r[3]; h->aux_clk_arg = cpu->r[4]; cpu->r[3] = 0u; return;` |
| `sysAuxClkEnable` | L2876 | `if (strcmp(nm, "sysAuxClkEnable") == 0) { h->aux_clk_enabled = 1; cpu->r[3] = 0u; return;` |
| `sysAuxClkDisable` | L2879 | `if (strcmp(nm, "sysAuxClkDisable") == 0) { h->aux_clk_enabled = 0; cpu->r[3] = 0u; return;` |
| `sysAuxClkRateSet` | L2882 | `if (strcmp(nm, "sysAuxClkRateSet") == 0) { h->aux_clk_rate_hz = cpu->r[3]; cpu->r[3] = 0u; return;` |
| `WGGetSerialNumber` | L2885 | `if (strcmp(nm, "WGGetSerialNumber") == 0) { if (cpu->r[3] && guest_ok(h, cpu->r[3], 1)) gw8(h, cpu->r[3], 0u);` |
| `WGGetBootLoaderVersion` | L2890 | `if (strcmp(nm, "WGGetBootLoaderVersion") == 0) { if (cpu->r[3] && guest_ok(h, cpu->r[3], 1)) gw8(h, cpu->r[3], 0u);` |
| `WGGetFootprintVersion` | L2895 | `if (strcmp(nm, "WGGetFootprintVersion") == 0) { if (cpu->r[3] && guest_ok(h, cpu->r[3], 1)) gw8(h, cpu->r[3], 0u);` |
| `VxUserVersion` | L2900 | `if (strcmp(nm, "VxUserVersion") == 0) { if (cpu->r[3] && guest_ok(h, cpu->r[3], 1)) gw8(h, cpu->r[3], 0u);` |
| `sysSerialChanGet` | L2905 | `if (strcmp(nm, "sysSerialChanGet") == 0) { char msg[128];` |
| `WGReadCalibrationData` | L2911 | `if (strcmp(nm, "WGReadCalibrationData") == 0) { char msg[128];` |
| `WGWriteCalibrationData` | L2918 | `if (strcmp(nm, "WGWriteCalibrationData") == 0) { char msg[128];` |
| `WWSntpUserRoutineSetup` | L2925 | `if (strcmp(nm, "WWSntpUserRoutineSetup") == 0) { cons_append(h, "sntp", "WWSntpUserRoutineSetup (offline HLE: no SNTP server)");` |
| `WWSntp_UserHookDisconnect` | L2929 | `if (strcmp(nm, "WWSntp_UserHookDisconnect") == 0) { cpu->r[3] = 0u; return; }` |
| `WWSntp_ClientError` | L2930 | `if (strcmp(nm, "WWSntp_ClientError") == 0) { cpu->r[3] = 0u; return; }` |
| `WWSntp_ClientStart` | L2931 | `if (strcmp(nm, "WWSntp_ClientStart") == 0) { h->sntp_active = 0; cpu->r[3] = 0u; return; }` |
| `WWSntp_ClientStop` | L2932 | `if (strcmp(nm, "WWSntp_ClientStop") == 0) { h->sntp_active = 0; cpu->r[3] = 0u; return; }` |
| `WWSntp_ClientTaskActive` | L2933 | `if (strcmp(nm, "WWSntp_ClientTaskActive") == 0) { cpu->r[3] = (uint32_t)h->sntp_active; return; }` |
| `WWSntp_SetServerAddress` | L2934 | `if (strcmp(nm, "WWSntp_SetServerAddress") == 0) { g_read_str(h, cpu->r[3], h->sntp_server, sizeof(h->sntp_server));` |
| `WWSntp_GetServerAddress` | L2938 | `if (strcmp(nm, "WWSntp_GetServerAddress") == 0) { if (cpu->r[3]) g_write_bytes(h, cpu->r[3], h->sntp_server, (uint32_t)strlen(h->sntp_server) + 1u);` |
| `WWSntp_SetServerTimeout` | L2942 | `if (strcmp(nm, "WWSntp_SetServerTimeout") == 0) { h->sntp_timeout = cpu->r[3]; cpu->r[3] = 0u; return; }` |
| `WWSntp_GetServerTimeout` | L2943 | `if (strcmp(nm, "WWSntp_GetServerTimeout") == 0) { cpu->r[3] = h->sntp_timeout; return; }` |
| `WWSntp_SetUpdateRate` | L2944 | `if (strcmp(nm, "WWSntp_SetUpdateRate") == 0) { h->sntp_rate = cpu->r[3]; cpu->r[3] = 0u; return; }` |
| `WWSntp_GetUpdateRate` | L2945 | `if (strcmp(nm, "WWSntp_GetUpdateRate") == 0) { cpu->r[3] = h->sntp_rate; return; }` |

### Remaining Woodward BSP / OS / libc / libgcc imports (254/254 coverage) (28 imports)

| Import Symbol | Line | Dispatch Signature / Behavior |
| :--- | ---: | :--- |
| `VxDirectorySyncActive` | L2948 | `if (strcmp(nm, "VxDirectorySyncActive") == 0) { cpu->r[3] = 0u; return; }` |
| `WGIPSet` | L2949 | `if (strcmp(nm, "WGIPSet") == 0 \|\| strcmp(nm, "WGMaskSet") == 0 \|\| strcmp(nm, "WGGatewaySet") == 0 \|\| strcmp(nm, "WGSetTargetName") == 0 \|\|` |
| `WGMaskSet` | L2949 | `if (strcmp(nm, "WGIPSet") == 0 \|\| strcmp(nm, "WGMaskSet") == 0 \|\| strcmp(nm, "WGGatewaySet") == 0 \|\| strcmp(nm, "WGSetTargetName") == 0 \|\|` |
| `WGGatewaySet` | L2950 | `strcmp(nm, "WGGatewaySet") == 0 \|\| strcmp(nm, "WGSetTargetName") == 0 \|\| strcmp(nm, "WGPMChangePassword") == 0 \|\| strcmp(nm, "WGLogPMMsg") == 0) {` |
| `WGSetTargetName` | L2950 | `strcmp(nm, "WGGatewaySet") == 0 \|\| strcmp(nm, "WGSetTargetName") == 0 \|\| strcmp(nm, "WGPMChangePassword") == 0 \|\| strcmp(nm, "WGLogPMMsg") == 0) {` |
| `WGPMChangePassword` | L2951 | `strcmp(nm, "WGPMChangePassword") == 0 \|\| strcmp(nm, "WGLogPMMsg") == 0) { cpu->r[3] = 0u; return;` |
| `WGLogPMMsg` | L2951 | `strcmp(nm, "WGPMChangePassword") == 0 \|\| strcmp(nm, "WGLogPMMsg") == 0) { cpu->r[3] = 0u; return;` |
| `WGGetIdentitySerialNumber` | L2954 | `if (strcmp(nm, "WGGetIdentitySerialNumber") == 0) { if (cpu->r[3] && guest_ok(h, cpu->r[3], 1)) gw8(h, cpu->r[3], 0u);` |
| `WGRTCSetTime` | L2958 | `if (strcmp(nm, "WGRTCSetTime") == 0) { cpu->r[3] = 0u; return; }` |
| `WGgetTimeSyncState` | L2959 | `if (strcmp(nm, "WGgetTimeSyncState") == 0) { cpu->r[3] = (uint32_t)h->time_sync_state; return; }` |
| `WGsetTimeSyncState` | L2960 | `if (strcmp(nm, "WGsetTimeSyncState") == 0) { h->time_sync_state = (int)cpu->r[3]; cpu->r[3] = 0u; return; }` |
| `WGReboot` | L2961 | `if (strcmp(nm, "WGReboot") == 0 \|\| strcmp(nm, "reboot") == 0) { h->reboot_requested = 1;` |
| `reboot` | L2961 | `if (strcmp(nm, "WGReboot") == 0 \|\| strcmp(nm, "reboot") == 0) { h->reboot_requested = 1;` |
| `exit` | L2966 | `if (strcmp(nm, "exit") == 0) { h->exit_requested = 1;` |
| `_ZdlPv` | L2976 | `if (strcmp(nm, "_ZdlPv") == 0) { return; }` |
| `perror` | L2977 | `if (strcmp(nm, "perror") == 0) { char s[128]; g_read_str(h, cpu->r[3], s, sizeof(s));` |
| `copy` | L2982 | `if (strcmp(nm, "copy") == 0) { char a[256], b[256], ha[1024], hb[1024];` |
| `__srget` | L2988 | `if (strcmp(nm, "__srget") == 0) { uint32_t fa = cpu->r[3];` |
| `fpTypeGet` | L3015 | `if (strcmp(nm, "fpTypeGet") == 0) { double d = cpu->f[1];` |
| `__divdi3` | L3023 | `if (strcmp(nm, "__divdi3") == 0) { int64_t a = (int64_t)(((uint64_t)cpu->r[3] << 32) \| cpu->r[4]);` |
| `__floatdidf` | L3031 | `if (strcmp(nm, "__floatdidf") == 0) { int64_t a = (int64_t)(((uint64_t)cpu->r[3] << 32) \| cpu->r[4]);` |
| `bsearch` | L3036 | `if (strcmp(nm, "bsearch") == 0) { uint32_t key = cpu->r[3], base = cpu->r[4], nmemb = cpu->r[5], sz = cpu->r[6], cmp_fn = cpu->r[7];` |
| `sscanf` | L3055 | `if (strcmp(nm, "sscanf") == 0) { char src[512], fmt[256];` |
| `vxbInstByNameFind` | L3117 | `if (strcmp(nm, "vxbInstByNameFind") == 0) { cpu->r[3] = VXB_DEV_ID; return; }` |
| `vxbDevMethodGet` | L3118 | `if (strcmp(nm, "vxbDevMethodGet") == 0) { uint32_t desc = cpu->r[4];` |
| `symAdd` | L3127 | `if (strcmp(nm, "symAdd") == 0) { cpu->r[3] = 0u; return; }` |
| `logFdAdd` | L3128 | `if (strcmp(nm, "logFdAdd") == 0 \|\| strcmp(nm, "logFdDelete") == 0) { cpu->r[3] = 0u; return; }` |
| `logFdDelete` | L3128 | `if (strcmp(nm, "logFdAdd") == 0 \|\| strcmp(nm, "logFdDelete") == 0) { cpu->r[3] = 0u; return; }` |
