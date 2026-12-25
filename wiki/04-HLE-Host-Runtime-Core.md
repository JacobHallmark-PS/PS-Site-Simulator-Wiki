# 04 · HLE Host Runtime Core (`xt_hle_host.c`)

Source file: `scripts/emulator/xt/hle/xt_hle_host.c` (3,775 lines).

Provides the complete native Windows host environment for executing lifted PPC32 `.out` DLLs: guest memory map, symbol table, Win32 Fiber cooperative RTOS scheduler, MPC5125 peripheral dispatch (GPIO, PSC/SPI, GPT, eDMA TCD shadow, MSCAN), virtual filesystem with copy-on-write overlay, WindML UGL framebuffer, Winsock2 bridge, and `XtShmLink` integration.

## 1. Guest 32-Bit Address Space Map

| Range | Purpose |
| :--- | :--- |
| `0x00000000..0x0000FFFF` | `low_ram` (64 KiB; flat VxWorks kernel RAM, bootline written at `0x4200`) |
| `0x10000000..0x1FFFFFFF` | Relocated `.out` ELF code/data/bss sections (from `image.bin`) |
| `0x20000000..0x27FFFFFF` | Guest bump heap (`HEAP_BASE..HEAP_END`, 16-byte header + 16-byte alignment) |
| `0x28000000` | `ERRNO_ADDR` (4-byte VxWorks `errno` storage) |
| `0x28010000..0x280FFFFF` | Interned constant strings (`STR_BASE..STR_END`) |
| `0x28100000..0x28100300` | Synthetic WindML UGL handles (`UGL_REG_ENT`, `UGL_DEV_ID`, `UGL_GC_ID`, `UGL_RGN_ID`) |
| `0x28200000..0x2820041F` | MSCAN virtual controller state + `CAN_RX_BUF` (`0x28200400`) |
| `0x28300000..0x28300300` | Synthetic VxBus device & timer method tables (`VXB_DEV_ID..VXB_TIMER_HANDLE`) |
| `0x29000000..0x2909FFFF` | VxWorks `FILE` structs (`FILE_STRIDE = 0x40`, 128 slots) + 4 KiB stdio buffers (`FILE_BUF_BASE`) |
| `0x2A000000..0x2A0257FF` | RGB565 HMI framebuffer (`320 × 240 × 2 = 153,600` bytes) |
| `0x2FAF0000` | `ISR_STACK_TOP` (stack used for clock hook, aux clock, and CAN RX ISR calls) |
| `0x2FF00000` (descending) | Per-task guest stacks (`TASK_STACK_SIZE = 64 KiB` each, 64 tasks max) |
| `0x2FFF0000` | `STACK_TOP` (initial `tRGStart` / CLI `--call` / `--bench` stack) |
| `0x7FFF0000` | Sentinel return `LR` |
| `0x80000000..0x8002FFFF` | MPC5125 MMIO space (`gpio`, `gpt`, `psc[0..9]`, `eDMA TCD`, shadow array) |
| `0xFE000000..0xFE00EFFF` | External import thunks (4-byte stride, up to 1,024 symbols) |
| `0xFE00F000..0xFE00FFFF` | Synthetic host vtable thunks (7 callbacks) |

## 2. All `#define` Constants (55)

| Constant | Value | Line |
| :--- | :--- | ---: |
| `CAN_CTRL_BASE` | `0x28200000u` | L29 |
| `CAN_RX_BUF` | `0x28200400u` | L30 |
| `MAX_PEERS` | `64` | L31 |
| `HEAP_BASE` | `0x20000000u` | L33 |
| `HEAP_END` | `0x27FFFFFFu` | L34 |
| `ERRNO_ADDR` | `0x28000000u` | L35 |
| `STR_BASE` | `0x28010000u` | L36 |
| `STR_END` | `0x280FFFFFu` | L37 |
| `HANDLE_BASE` | `0x29000000u` | L38 |
| `FILE_STRIDE` | `0x40u` | L39 |
| `FILE_BUF_BASE` | `(HANDLE_BASE + 0x20000u)` | L40 |
| `FILE_BUF_SZ` | `4096u` | L41 |
| `STACK_TOP` | `0x2FFF0000u` | L42 |
| `MAX_EXTS` | `1024` | L44 |
| `MAX_SYMS` | `8192` | L45 |
| `MAX_FILES` | `128` | L46 |
| `MAX_DIRS` | `32` | L47 |
| `MAX_SEMS` | `256` | L48 |
| `MAX_MSGQS` | `128` | L49 |
| `MAX_TASKS` | `64` | L50 |
| `MAX_TRACE` | `4096` | L51 |
| `MAX_MMIO_TR` | `2048` | L52 |
| `MAX_CONS` | `512` | L53 |
| `MAX_SOCKS` | `64` | L54 |
| `MAX_PORTS` | `32` | L55 |
| `MAX_DMA_CH` | `32` | L56 |
| `LOW_RAM_SZ` | `65536u` | L57 |
| `TASK_STACK_TOP` | `0x2FF00000u` | L58 |
| `TASK_STACK_SIZE` | `0x00010000u` | L59 |
| `ISR_STACK_TOP` | `0x2FAF0000u` | L60 |
| `VX_EISCONN` | `0x38u` | L62 |
| `VX_EAGAIN` | `0x23u` | L63 |
| `VX_EINTR` | `0x04u` | L64 |
| `VX_ENOENT` | `0x02u` | L65 |
| `VX_S_objLib_TIMEOUT` | `0x003D0004u` | L66 |
| `UGL_WIDTH` | `320u` | L68 |
| `UGL_HEIGHT` | `240u` | L69 |
| `UGL_BPP` | `16u` | L70 |
| `UGL_STRIDE` | `(UGL_WIDTH * 2u)` | L71 |
| `UGL_FB_ADDR` | `0x2A000000u` | L72 |
| `UGL_REG_ENT` | `0x28100000u` | L73 |
| `UGL_DEV_ID` | `0x28100100u` | L74 |
| `UGL_GC_ID` | `0x28100200u` | L75 |
| `UGL_RGN_ID` | `0x28100300u` | L76 |
| `VXB_DEV_ID` | `0x28300000u` | L1320 |
| `VXB_TIMER_FUNC` | `0x28300100u` | L1321 |
| `VXB_TIMER_EXT_FN` | `0x28300200u` | L1322 |
| `VXB_TIMER_HANDLE` | `0x28300300u` | L1323 |
| `THUNK_UGL_PXGET` | `0xFE00F000u` | L1324 |
| `THUNK_UGL_PXSET` | `0xFE00F004u` | L1325 |
| `THUNK_VXB_TFNGET` | `0xFE00F010u` | L1326 |
| `THUNK_VXB_TEFNGET` | `0xFE00F014u` | L1327 |
| `THUNK_VXB_TALLOC` | `0xFE00F020u` | L1328 |
| `THUNK_VXB_TNOOP` | `0xFE00F024u` | L1329 |
| `THUNK_WGPM_GET_ACCT_LVL` | `0xFE00F030u` | L1330 |

## 3. All Top-Level Functions (57)

| Signature | Line Range |
| :--- | :--- |
| `static inline int guest_ok(XtHost *h, uint32_t a, uint32_t n)` | L286–L290 |
| `static inline uint16_t gr16(XtHost *h, uint32_t a)` | L292–L296 |
| `static inline uint32_t gr32(XtHost *h, uint32_t a)` | L297–L301 |
| `static inline void gw16(XtHost *h, uint32_t a, uint16_t v)` | L303–L307 |
| `static inline void gw32(XtHost *h, uint32_t a, uint32_t v)` | L308–L312 |
| `static inline void g_read_str(XtHost *h, uint32_t a, char *out, size_t max_len)` | L313–L322 |
| `static inline void g_write_bytes(XtHost *h, uint32_t a, const void *src, uint32_t n)` | L323–L325 |
| `static inline uint32_t g_alloc(XtHost *h, uint32_t n)` | L326–L334 |
| `static inline uint32_t g_intern_str(XtHost *h, const char *s)` | L335–L342 |
| `static uint32_t lookup_sym(XtHost *h, const char *name)` | L344–L348 |
| `static const char *lookup_sym_by_addr(XtHost *h, uint32_t addr)` | L350–L354 |
| `static void cons_append(XtHost *h, const char *tag, const char *msg)` | L356–L364 |
| `static uint32_t current_tid(XtHost *h)` | L366–L371 |
| `static int find_task_idx(XtHost *h, uint32_t tid)` | L373–L377 |
| `static const char *task_state_str(TaskState st)` | L379–L390 |
| `static void sched_yield_cur(XtHost *h)` | L392–L396 |
| `static void wake_sem_waiter(XtHost *h, uint32_t sem_id, int is_mutex, int wake_all)` | L398–L417 |
| `static void wake_msgq_waiters(XtHost *h, uint32_t q_id)` | L419–L432 |
| `static void record_edma_tcd_write(XtHost *h, uint32_t addr, int size, uint32_t val)` | L434–L454 |
| `static void ensure_parent_dirs(const char *path)` | L456–L470 |
| `static int16_t shm_clamp_s16(double v)` | L477–L481 |
| `static uint32_t hle_panel_columns(XtHost *h)` | L483–L495 |
| `static void shm_apply_di(XtHost *h)` | L497–L510 |
| `static int shm_aux_adc1_exchange(XtHost *h, uint32_t tx, uint32_t *rx)` | L512–L533 |
| `static int shm_aux_bat_exchange(XtHost *h, uint32_t tx, uint32_t *rx)` | L535–L546 |
| `static bool hle_spi_exchange(void *opaque, uint32_t tx, unsigned bits, uint32_t *rx)` | L549–L568 |
| `static void shm_publish_outputs(XtHost *h)` | L570–L635 |
| `static void shm_scanout_fb(XtHost *h)` | L637–L650 |
| `static void shm_can_push_tx(XtHost *h, unsigned bus, uint32_t buf_g)` | L652–L679 |
| `static void shm_can_drain_rx(XtHost *h, XtCpu *isr_cpu)` | L681–L723 |
| `static void write_edma_citer_shadow(XtHost *h, int ch, uint16_t citer)` | L725–L731 |
| `static void advance_dma_1ms(XtHost *h)` | L733–L859 |
| `static void write_fb_ppm(XtHost *h, const char *path)` | L861–L881 |
| `static int sock_has_event(XtHost *h, SOCKET s, int want_write)` | L883–L891 |
| `static VOID WINAPI task_fiber_entry(LPVOID param)` | L893–L907 |
| `static int map_path_rw(XtHost *h, const char *gpath, char *out, size_t out_sz, int for_write, int copy_if_missing)` | L910–L956 |
| `static int map_path(XtHost *h, const char *gpath, char *out, size_t out_sz)` | L957–L959 |
| `static int ppc_vformat(XtCpu *cpu, XtHost *h, const char *fmt, int gpr_idx, int fpr_idx, uint32_t stack_arg_addr, char *out, int out_cap)` | L962–L1050 |
| `static int handle_ext_data_read(XtHost *h, XtCpu *cpu, uint32_t addr, int size, uint32_t *out)` | L1053–L1073 |
| `static uint32_t mmio_read_cb(XtCpu *cpu, uint32_t addr, int size)` | L1075–L1146 |
| `static void mmio_write_cb(XtCpu *cpu, uint32_t addr, int size, uint32_t val)` | L1148–L1217 |
| `static void record_call(XtHost *h, const char *name, XtCpu *cpu, int unimpl)` | L1220–L1229 |
| `static void fail_unimpl(XtHost *h, XtCpu *cpu, const char *name)` | L1231–L1241 |
| `static inline void fb_put_px(XtHost *h, int x, int y, uint16_t c)` | L1243–L1248 |
| `static inline uint16_t fb_get_px(XtHost *h, int x, int y)` | L1249–L1254 |
| `static void fb_draw_rect(XtHost *h, int x1, int y1, int x2, int y2, uint32_t bg, uint32_t fg)` | L1255–L1278 |
| `static void fb_draw_line(XtHost *h, int x0, int y0, int x1, int y1, uint32_t fg)` | L1279–L1318 |
| `static inline int fp_to_idx(uint32_t fa)` | L1332–L1337 |
| `static inline void invalidate_fp_buf(XtHost *h, int i, uint32_t fa)` | L1339–L1347 |
| `static void hle_dispatch(XtCpu *cpu, uint32_t ext_addr)` | L1349–L3132 |
| `static const char *parse_str(const char *p, char *out, size_t max_len)` | L3136–L3148 |
| `static const char *parse_u32(const char *p, uint32_t *out)` | L3149–L3154 |
| `static const char *find_key(const char *json, const char *key)` | L3155–L3162 |
| `static int load_manifest_and_image(XtHost *h, const char *gen_dir)` | L3164–L3229 |
| `static void run_scheduler(XtHost *h, XtCpu *main_cpu)` | L3255–L3431 |
| `static void write_trace_json(XtHost *h, XtCpu *cpu, const char *path, const char *entry, double elapsed_ms)` | L3433–L3507 |
| `int main(int argc, char **argv)` | L3509–L3775 |

## 4. Scheduler Execution Flow (`run_scheduler`, L3255–L3431)

1. Calls `ConvertThreadToFiber(NULL)` and creates an `isr_cpu` context.
2. Computes `tick_ms = 1000 / tick_rate` (default `tick_rate = 200`, so `tick_ms = 5 ms`).
3. **Startup settle pass (`ms = 0`):** Runs every ready task *except* `MasterClockProcess` once so rate-group tasks (`_R5.._R160`) reach their initial suspend call before the first clock tick fires.
4. **1 ms virtual-time loop:**
   - Checks `XT_SHM_CTRL_SHUTDOWN` and `XT_SHM_CTRL_PAUSE`.
   - When `--realtime` is set, sleeps via QPC pacing if `elapsed_ms + 1.0 < ms`; if host lags >1,000 ms, rebases `rt0` so it never bursts unboundedly.
   - Syncs discrete inputs (`shm_apply_di`).
   - Calls `aux_clk_fn` if enabled (`400` priming ticks on first pass to complete one SPI scan cycle before first `RgSchedDoRun`).
   - Calls `advance_dma_1ms(h)` (10 × 18-byte AC frames into eDMA ch2/ch3).
   - Drains CAN RX (`shm_can_drain_rx`).
   - Every `tick_ms`, fires `clk_hook_fn` (`RgSchedDoRun`) on `ISR_STACK_TOP` (`cur_task_idx = -2`).
   - Wakes `TASK_SLEEP`, timed-out `TASK_WAIT_SEM`/`TASK_WAIT_MSGQ`, and socket-ready `TASK_WAIT_IO` tasks.
   - Dispatches up to `256` steps per ms in strict VxWorks priority order (lowest numeric `prio` wins), capped at `4` runs per task per ms (`runs_this_ms < 4`) to prevent busy-loop starvation.
   - Publishes outputs (`shm_publish_outputs`), performs 50 Hz dirty-tracked framebuffer scanout (`ms % 20 == 0`), updates `guest_ms` and atomic `guest_seq`.
5. Cleans up fibers (`DeleteFiber`, `ConvertFiberToThread`).

## 5. CLI Modes & Flags (`main`, L3509–L3775)

- **Modes:** `--entry <sym>`, `--call <sym> [args...]`, `--bench <sym> <iters> [args...]`
- **Paths & identity:** `--gen`, `--dll`, `--fs`, `--fs-overlay`, `--item-number`, `--footprint`, `--bootline`, `--trace`, `--dump-fb`
- **Execution & I/O:** `--max-calls`, `--run-ms`, `--realtime`, `--quiet`, `--ac-sine`, `--allow-unmapped`, `--fargs`
- **Networking & SHM:** `--shm`, `--bind-ip`, `--port-offset`, `--peer-map`, `--ip-a`, `--ip-b`, `--ip-c`

## 6. All Data Structures & Enums (14)

### `SymEntry` (L81–L81)
```c
typedef struct { char name[128]; uint32_t addr; } SymEntry;
```

### `SemEntry` (L82–L82)
```c
typedef struct { uint32_t id; int kind; int count; int owner; int flushed_before_sched; } SemEntry;
```

### `MsgQEntry` (L83–L86)
```c
typedef struct {
    uint32_t id; int max_msgs; int msg_len;
    uint8_t *buf; int head, tail, count;
} MsgQEntry;
```

### `TaskState` (L87–L96)
```c
typedef enum {
    TASK_FREE = 0,
    TASK_READY,
    TASK_SLEEP,
    TASK_WAIT_SEM,
    TASK_WAIT_MSGQ,
    TASK_WAIT_IO,
    TASK_SUSPENDED,
    TASK_DEAD
} TaskState;
```

### `TaskEntry` (L99–L117)
```c
typedef struct {
    uint32_t id; char name[64]; uint32_t prio; uint32_t opts;
    uint32_t stack_sz; uint32_t entry; uint32_t args[10];
    TaskState state;
    uint64_t wake_ms;
    uint32_t wait_id;
    int      wait_timed_out;
    int      wait_flushed;
    uint32_t stack_top;
    XtCpu    cpu;
    LPVOID   fiber;
    int      started;
    uint32_t runs;
    uint32_t yields;
    uint32_t runs_this_ms;
    uint64_t last_select_ms;
    uint32_t select_zeros_this_ms;
    struct XtHostTag *host;
} TaskEntry;
```

### `FileEntry` (L118–L120)
```c
typedef struct {
    int used; int is_fp; FILE *fp; int fd_is_sock; SOCKET sock; int recv_eof_count; int nonblock; char path[512];
} FileEntry;
```

### `DirEntry` (L121–L123)
```c
typedef struct {
    int used; HANDLE hfind; WIN32_FIND_DATAA fd; int first_pending; uint32_t dirent_addr;
} DirEntry;
```

### `TraceCall` (L124–L126)
```c
typedef struct {
    char name[128]; uint32_t r3, r4, r5, r6, lr; int unimpl;
} TraceCall;
```

### `MmioEvent` (L127–L129)
```c
typedef struct {
    uint32_t addr; uint32_t val; int is_write; int size; uint32_t lr; int is_ext_data; int is_low_ram;
} MmioEvent;
```

### `DmaCh` (L130–L139)
```c
typedef struct {
    uint32_t saddr, daddr;
    uint16_t soff, doff;
    uint32_t nbytes;
    uint16_t citer, biter;
    int32_t  slast, dlast_sga;
    uint32_t cur_idx;
    uint32_t frames_delivered;
    int      active;
} DmaCh;
```

### `BoundPort` (L140–L142)
```c
typedef struct {
    int fd; uint16_t req_port; uint16_t bound_port; int is_tcp;
} BoundPort;
```

### `PeerRule` (L143–L145)
```c
typedef struct {
    uint32_t match_ip; uint16_t match_port; uint32_t dst_ip; uint16_t dst_port;
} PeerRule;
```

### `XtHost` (L147–L283)
```c
typedef struct XtHostTag {
    uint8_t *ram;
    uint32_t ram_base, ram_size;
    uint32_t ext_base;
    int      ext_count;
    char     ext_names[MAX_EXTS][128];
    int      ext_hits[MAX_EXTS];

    /* Guest addresses for verified external data symbols */
    uint32_t vxworks_ver_ptr;
    uint32_t ctype_toupper_ptr;
    uint32_t stdin_ptr, stdout_ptr, stderr_ptr;

    int      sym_count;
    SymEntry syms[MAX_SYMS];

    uint32_t heap_cur;
    uint32_t str_cur;
    uint32_t tick_rate;
    uint64_t ticks;
    uint64_t virtual_ms;
    uint64_t clk_isr_ticks;
    uint64_t start_qpc;
    uint64_t qpc_freq;

    /* Scheduler & config */
    int      sched_active;
    int      cur_task_idx; /* -1 main, -2 ISR, >=0 task */
    LPVOID   sched_fiber;
    CallAddrFn call_fn;
    uint32_t next_stack_top;
    int      run_ms;
    int      realtime;
    int      quiet;
    int      ac_sine;
    int      allow_unmapped;
    uint16_t port_offset;
    uint32_t bind_ip;
    char     item_number[64];
    char     footprint[64];
    char     bootline[256];
    char     dump_fb_path[512];
    int      reboot_requested;
    int      exit_requested;

    /* SNTP offline state */
    char     sntp_server[64];
    uint32_t sntp_timeout;
    uint32_t sntp_rate;
    int      sntp_active;
    int      time_sync_state;
    int64_t  wall_time_offset;

    uint32_t clk_hook_fn;
    uint32_t clk_hook_arg;
    uint32_t aux_clk_fn;
    uint32_t aux_clk_arg;
    uint32_t aux_clk_rate_hz;
    int      aux_clk_enabled;
    int      aux_clk_primed;
    uint32_t reboot_hooks[16];
    int      reboot_hook_count;

    uint32_t ugl_open;
    uint32_t ugl_fb_addr;
    uint32_t ugl_fg;
    uint32_t ugl_bg;
    uint32_t ugl_line_width;
    uint32_t ugl_pixel_get_vfn_addr;
    uint32_t wgpm_ok_str;
    uint32_t wgpm_err_str;
    uint32_t ugl_draws;
    int      wsa_started;

    /* Bound loopback ports */
    BoundPort bound_ports[MAX_PORTS];
    int       bound_port_count;

    /* MPC5121e eDMA TCD shadow state (0x80015000..0x800157FF) */
    DmaCh     dma_ch[MAX_DMA_CH];

    char     fs_root[512];
    char     fs_overlay[512];
    char     cwd[256];

    /* XtShmLink zero-socket plant I/O & CAN bus */
    HANDLE       shm_handle;
    XtShmBlock  *shm;
    char         shm_name[128];
    int          shm_ac_ready;
    uint64_t     shm_ac_frames;
    double       shm_gen_phase, shm_mains_phase, shm_bus_phase;
    XtGpioExp    expanders[6];
    XtPsc        psc[10];
    uint32_t     spi_select[10][4096];
    uint32_t     gpio[2][7];
    uint32_t     gpt_mode[16], gpt_counter[16], gpt_pwm[16], gpt_status[16];
    uint32_t     ao2_dac_raw;
    int          ao2_valid;
    uint16_t     ai1_prev_cfg;
    int          ai1_has_prev;
    uint32_t     last_published_ugl_draws;
    uint64_t     can_tx_count, can_rx_count;
    int          can_open_mask;
    PeerRule     peers[MAX_PEERS];
    int          peer_count;
    char         ip_iface[3][32];

    FileEntry files[MAX_FILES];
    DirEntry  dirs[MAX_DIRS];
    SemEntry  sems[MAX_SEMS];
    int       sem_count;
    MsgQEntry msgqs[MAX_MSGQS];
    int       msgq_count;
    TaskEntry tasks[MAX_TASKS];
    int       task_count;

    uint8_t   mmio_shadow[0x30000];
    uint8_t   low_ram[LOW_RAM_SZ];
    uint32_t  low_ram_accesses;
    int       mmio_log_count;
    MmioEvent mmio_log[MAX_MMIO_TR];

    int       trace_enabled;
    int       trace_calls_total;
    int       max_calls;
    int       trace_log_count;
    TraceCall trace_log[MAX_TRACE];
    int       cons_count;
    char      cons_log[MAX_CONS][256];
    char      stop_reason[256];
    char      unimpl_sym[128];
    uint32_t  unimpl_args[4];
    uint32_t  unimpl_lr;

    FILE     *console;
} XtHost;
```

### `HleSpiCtx` (L548–L548)
```c
typedef struct { XtHost *h; unsigned port; } HleSpiCtx;
```
