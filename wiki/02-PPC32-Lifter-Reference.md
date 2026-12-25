# 02 · PPC32-to-C Static Lifter Reference (`ppc_lifter.py`)

Source file: `scripts/emulator/xt/hle/ppc_lifter.py` (1,381 lines).

Strictly read-only against original `.scp` / ELF packages. Relocates each Woodward `.out` ELF32 big-endian PowerPC module into a flat 32-bit guest address space (`RAM_BASE = 0x10000000`, `RAM_SIZE = 0x20000000` / 512 MiB), links external symbols to thunk addresses (`EXT_THUNK_BASE = 0xFE000000`), and emits chunked C sources, `xt_runtime.h`, `xt_protos.h`, `dispatch.c`, `image.bin`, and `manifest.json`. **Zero instructions are silently skipped**: any unrecognized word raises `ValueError`.

## 1. Module Constants

| Constant | Value | Meaning |
| :--- | :--- | :--- |
| `EXT_THUNK_BASE` | `0xFE000000` | Base guest address assigned to imported external symbols (4-byte stride) |
| `RAM_BASE` | `0x10000000` | Base virtual address of flat relocated module & heap/stack space |
| `RAM_SIZE` | `0x20000000` | 512 MiB flat guest RAM span (`0x10000000..0x2FFFFFFF`) |
| `MMIO_BASE` | `0x80000000` | MPC5125 IMMR peripheral register space start |
| `MMIO_END` | `0x80030000` | MPC5125 IMMR peripheral register space end |

## 2. Complete Function Inventory (14 Functions)

| Signature | Lines | Purpose |
| :--- | :--- | :--- |
| `_sx16(v)` | L36–L37 | - |
| `_sx24(v)` | L40–L41 | - |
| `_sx14(v)` | L44–L45 | - |
| `_ppc_mask(mb, me)` | L48–L51 | - |
| `_rA_expr(ra)` | L54–L55 | - |
| `_ea_imm(ra, d)` | L58–L63 | - |
| `_ea_idx(ra, rb)` | L66–L69 | - |
| `_bc_cond_expr(bo, bi)` | L72–L86 | Return (ctr_dec_stmt, cond_expr) for PPC BO/BI branch condition. |
| `_cr0_stmt(rc, reg_expr)` | L89–L90 | - |
| `_decode_word(w, pc)` | L93–L485 | Decode one 32-bit big-endian PPC32 word into (mnemonic, info_dict). |
| `_emit_insn(mnem, d, pc, fstart, fend, known_funcs, ext_addrs, bctr_targets)` | L488–L825 | Emit C statement(s) for a single decoded PPC32 instruction. |
| `extract_scp_payload(scp_path, target_label)` | L1097–L1115 | Extract ELF bytes (and all payloads) from an .scp package. |
| `verify_decode_coverage(elf_bytes, label, base)` | L1118–L1134 | Decode every 32-bit word in every allocated executable section. |
| `lift_scp_to_c(scp_path, out_dir, target_label, num_parts, base)` | L1137–L1363 | Relocate the target .out module and emit chunked C, runtime header, dispatch, image.bin, and manifest.json. |

## 3. `RUNTIME_H` (`xt_runtime.h`, L828–L1094)

### `XtCpu` Register State Struct

```c
typedef struct XtCpu {
    uint32_t r[32];      // General-purpose registers r0..r31
    double   f[32];      // Floating-point registers f0..f31 (IEEE-754 double)
    uint32_t cr;         // Condition Register (CR0..CR7, big-endian bit numbering)
    uint32_t lr;         // Link Register (SPR 8)
    uint32_t ctr;        // Count Register (SPR 9)
    uint32_t xer;        // Integer Exception Register (SPR 1; CA=bit 2, SO=bit 0)
    uint8_t *ram;        // Host pointer to flat 512 MiB guest RAM
    void    *host;       // Opaque XtHost* pointer for HLE callbacks
    uint32_t stop_flag;  // 0=OK, 2=unimpl import, 3=mem fault, 4=unmapped call, 5=max_calls
    uint32_t fault_addr; // Offending address on stop_flag != 0
    uint32_t fault_lr;   // Caller LR on stop_flag != 0
    uint32_t fpscr;      // Floating-Point Status and Control Register
} XtCpu;
```

### Callback Function Pointer Types

- `typedef void (*XtFn)(XtCpu *cpu);` — lifted guest function signature
- `typedef void (*XtHleCb)(XtCpu *cpu, uint32_t ext_addr);` — HLE import dispatcher callback
- `typedef uint32_t (*XtMmioReadCb)(XtCpu *cpu, uint32_t addr, int size);`
- `typedef void (*XtMmioWriteCb)(XtCpu *cpu, uint32_t addr, int size, uint32_t val);`

### Inline Helpers in `xt_runtime.h`

| Helper | Purpose |
| :--- | :--- |
| `XT_CR_GET(cr, b)` / `XT_CR_SET(cr, b, v)` / `XT_SET_CR_FIELD(cr, bf, val4)` | Big-endian PowerPC CR bit/field manipulation (bit 0 = MSB) |
| `xt_rotl32(v, n)` | 32-bit rotate-left used by `rlwinm`, `rlwimi`, `rlwnm` |
| `xt_cntlzw(v)` | Count leading zeros via `__builtin_clz` (returns 32 for 0) |
| `xt_sraw(cpu, src, n)` | Shift right algebraic word updating `XER[CA]` per PPC ISA |
| `xt_divw(a, b)` / `xt_divwu(a, b)` | Safe 32-bit signed/unsigned divide (handles div-by-zero and `INT_MIN/-1`) |
| `xt_cr0_s` / `xt_cmp_s` / `xt_cmp_u` / `xt_fcmp` | CR field setters preserving `XER[SO]` (and NaN unordered bit `1u` for FP) |
| `xt_fneg` / `xt_fabs` / `xt_fnabs` | Sign-bit manipulation via `memcpy` preserving IEEE-754 NaN payloads |
| `xt_fctiwz(x)` | Convert double to 32-bit truncated signed integer stored in lower 32 bits with `0xFFF8000000000000` tag |
| `xt_r8` / `xt_r16` / `xt_r32` | Flat-RAM fast-path loads (`__builtin_expect` + `__builtin_bswap*`), fallback to `g_xt_mmio_r` |
| `xt_w8` / `xt_w16` / `xt_w32` | Flat-RAM fast-path stores, fallback to `g_xt_mmio_w` |
| `xt_rf32` / `xt_wf32` / `xt_rf64` / `xt_wf64` / `xt_stfiwx` | IEEE-754 big-endian single/double memory helpers |

## 4. Code Generation & Chunking Strategy (`lift_scp_to_c`, L1137–L1363)

1. Calls `extract_scp_payload(scp_path, target_label)` to parse TLV segments (`0x80000000` = ASCII label, data segment follows).
2. Builds `xt_elf_link.Module(label, elf_bytes, base)`, gathers sorted undefined global/weak symbols (`section == 0`, `binding in (1, 2)`), assigns `EXT_THUNK_BASE + idx * 4`, and runs `xt_elf_link.link()`. Aborts if `relocation_complete` is false.
3. Discovers all `STT_FUNC` symbols (`type == 2`, exec section, `size > 0`) and synthesizes `sub_xxxxxxxx` gap functions for any uncovered bytes inside allocated executable sections.
4. Functions with `size > 20,000` bytes are isolated into dedicated `mega_xxxxxxxx.c` files compiled at **`-O1`** (prevents GCC register-allocator blowups).
5. Remaining functions are greedily bin-packed largest-first by byte size into `num_parts` (default 16) balanced `part_00.c..part_15.c` files compiled at **`-O2`**.
6. Inside each function, intra-function branches emit `goto L_xxxxxxxx;` (with `if (cpu->stop_flag) return;` emitted **only** on backward edges `t <= pc`). Unlinked `bcctr` jump tables emit a C `switch (_t)` over all PCs inside the function.
7. Emits `dispatch.c` containing `static XtFn g_main_tbl[main_text_size // 4]`, `xt_app_init_dispatch`, `xt_hle_call`, `xt_fault_mem`, `xt_call_indirect` (O(1) array lookup + COMDAT `switch` fallback), and `xt_app_call_addr`.
8. Emits `image.bin` (only non-`SHT_NOBITS` sections) and `manifest.json` (`source_scp`, `module_elf_sha256`, `base`, `end`, `main_text_base`, `main_text_size`, `externals`, `sections`, `symbols`, `part_files`, `mega_files`).

## 5. Complete Decoded PPC32 Opcode Table (153 Instructions)

| Primary Op | Extended XO | Mnemonic | Decoded Fields | Line |
| ---: | :--- | :--- | :--- | :--- |
| 7 | `-` | `mulli` | `rd=rd, ra=ra, simm=simm` | L111 |
| 8 | `-` | `subfic` | `rd=rd, ra=ra, simm=simm` | L113 |
| 10 | `-` | `cmplwi` | `bf=bf, ra=ra, uimm=uimm` | L116 |
| 11 | `-` | `cmpwi` | `bf=bf, ra=ra, simm=simm` | L119 |
| 12 | `-` | `addic` | `rd=rd, ra=ra, simm=simm, rc=0` | L121 |
| 13 | `-` | `addic.` | `rd=rd, ra=ra, simm=simm, rc=1` | L123 |
| 14 | `-` | `addi` | `rd=rd, ra=ra, simm=simm` | L125 |
| 15 | `-` | `addis` | `rd=rd, ra=ra, simm=simm` | L127 |
| 16 | `-` | `bc` | `bo=bo, bi=bi, target=target, lk=lk` | L135 |
| 18 | `-` | `b` | `target=target, lk=lk` | L141 |
| 19 | `xo=16` | `bclr` | `bo=rd, bi=ra, lk=rc` | L147 |
| 19 | `xo=33` | `crnor` | `bt=rd, ba=ra, bb=rb` | L149 |
| 19 | `xo=129` | `crandc` | `bt=rd, ba=ra, bb=rb` | L151 |
| 19 | `xo=193` | `crxor` | `bt=rd, ba=ra, bb=rb` | L155 |
| 19 | `xo=225` | `crnand` | `bt=rd, ba=ra, bb=rb` | L157 |
| 19 | `xo=257` | `crand` | `bt=rd, ba=ra, bb=rb` | L159 |
| 19 | `xo=289` | `creqv` | `bt=rd, ba=ra, bb=rb` | L161 |
| 19 | `xo=417` | `crorc` | `bt=rd, ba=ra, bb=rb` | L163 |
| 19 | `xo=449` | `cror` | `bt=rd, ba=ra, bb=rb` | L165 |
| 19 | `xo=528` | `bcctr` | `bo=rd, bi=ra, lk=rc` | L167 |
| 20 | `-` | `rlwimi` | `ra=ra, rs=rs, sh=sh, mb=mb, me=me, rc=rc` | L170 |
| 21 | `-` | `rlwinm` | `ra=ra, rs=rs, sh=sh, mb=mb, me=me, rc=rc` | L172 |
| 23 | `-` | `rlwnm` | `ra=ra, rs=rs, rb=rb, mb=mb, me=me, rc=rc` | L174 |
| 24 | `-` | `ori` | `ra=ra, rs=rs, uimm=uimm` | L176 |
| 25 | `-` | `oris` | `ra=ra, rs=rs, uimm=uimm` | L178 |
| 26 | `-` | `xori` | `ra=ra, rs=rs, uimm=uimm` | L180 |
| 27 | `-` | `xoris` | `ra=ra, rs=rs, uimm=uimm` | L182 |
| 28 | `-` | `andi.` | `ra=ra, rs=rs, uimm=uimm` | L184 |
| 29 | `-` | `andis.` | `ra=ra, rs=rs, uimm=uimm` | L186 |
| 31 | `xo10=11` | `mulhwu` | `rd=rd, ra=ra, rb=rb, rc=rc` | L194 |
| 31 | `xo10=19` | `mfcr` | `rd=rd` | L196 |
| 31 | `xo10=20` | `lwarx` | `rd=rd, ra=ra, rb=rb` | L198 |
| 31 | `xo10=23` | `lwzx` | `rd=rd, ra=ra, rb=rb` | L200 |
| 31 | `xo10=24` | `slw` | `ra=ra, rs=rs, rb=rb, rc=rc` | L202 |
| 31 | `xo10=26` | `cntlzw` | `ra=ra, rs=rs, rc=rc` | L204 |
| 31 | `xo10=28` | `and` | `ra=ra, rs=rs, rb=rb, rc=rc` | L206 |
| 31 | `xo10=55` | `lwzux` | `rd=rd, ra=ra, rb=rb` | L212 |
| 31 | `xo10=60` | `andc` | `ra=ra, rs=rs, rb=rb, rc=rc` | L214 |
| 31 | `xo10=75` | `mulhw` | `rd=rd, ra=ra, rb=rb, rc=rc` | L216 |
| 31 | `xo10=87` | `lbzx` | `rd=rd, ra=ra, rb=rb` | L220 |
| 31 | `xo10=119` | `lbzux` | `rd=rd, ra=ra, rb=rb` | L222 |
| 31 | `xo10=124` | `nor` | `ra=ra, rs=rs, rb=rb, rc=rc` | L224 |
| 31 | `xo10=150` | `stwcx.` | `rs=rs, ra=ra, rb=rb` | L228 |
| 31 | `xo10=151` | `stwx` | `rs=rs, ra=ra, rb=rb` | L230 |
| 31 | `xo10=183` | `stwux` | `rs=rs, ra=ra, rb=rb` | L232 |
| 31 | `xo10=215` | `stbx` | `rs=rs, ra=ra, rb=rb` | L234 |
| 31 | `xo10=247` | `stbux` | `rs=rs, ra=ra, rb=rb` | L238 |
| 31 | `xo10=279` | `lhzx` | `rd=rd, ra=ra, rb=rb` | L242 |
| 31 | `xo10=284` | `eqv` | `ra=ra, rs=rs, rb=rb, rc=rc` | L244 |
| 31 | `xo10=311` | `lhzux` | `rd=rd, ra=ra, rb=rb` | L246 |
| 31 | `xo10=316` | `xor` | `ra=ra, rs=rs, rb=rb, rc=rc` | L248 |
| 31 | `xo10=339` | `mfspr` | `rd=rd, spr=spr` | L251 |
| 31 | `xo10=343` | `lhax` | `rd=rd, ra=ra, rb=rb` | L253 |
| 31 | `xo10=371` | `mftb` | `rd=rd, tbr=tbr` | L256 |
| 31 | `xo10=375` | `lhaux` | `rd=rd, ra=ra, rb=rb` | L258 |
| 31 | `xo10=407` | `sthx` | `rs=rs, ra=ra, rb=rb` | L260 |
| 31 | `xo10=412` | `orc` | `ra=ra, rs=rs, rb=rb, rc=rc` | L262 |
| 31 | `xo10=439` | `sthux` | `rs=rs, ra=ra, rb=rb` | L264 |
| 31 | `xo10=444` | `or` | `ra=ra, rs=rs, rb=rb, rc=rc` | L266 |
| 31 | `xo10=467` | `mtspr` | `rs=rs, spr=spr` | L269 |
| 31 | `xo10=476` | `nand` | `ra=ra, rs=rs, rb=rb, rc=rc` | L271 |
| 31 | `xo10=533` | `lswx` | `rd=rd, ra=ra, rb=rb` | L275 |
| 31 | `xo10=534` | `lwbrx` | `rd=rd, ra=ra, rb=rb` | L277 |
| 31 | `xo10=535` | `lfsx` | `frd=rd, ra=ra, rb=rb` | L279 |
| 31 | `xo10=536` | `srw` | `ra=ra, rs=rs, rb=rb, rc=rc` | L281 |
| 31 | `xo10=567` | `lfsux` | `frd=rd, ra=ra, rb=rb` | L283 |
| 31 | `xo10=597` | `lswi` | `rd=rd, ra=ra, nb=rb` | L285 |
| 31 | `xo10=599` | `lfdx` | `frd=rd, ra=ra, rb=rb` | L289 |
| 31 | `xo10=631` | `lfdux` | `frd=rd, ra=ra, rb=rb` | L291 |
| 31 | `xo10=661` | `stswx` | `rs=rs, ra=ra, rb=rb` | L293 |
| 31 | `xo10=662` | `stwbrx` | `rs=rs, ra=ra, rb=rb` | L295 |
| 31 | `xo10=663` | `stfsx` | `frs=rs, ra=ra, rb=rb` | L297 |
| 31 | `xo10=695` | `stfsux` | `frs=rs, ra=ra, rb=rb` | L299 |
| 31 | `xo10=725` | `stswi` | `rs=rs, ra=ra, nb=rb` | L301 |
| 31 | `xo10=727` | `stfdx` | `frs=rs, ra=ra, rb=rb` | L303 |
| 31 | `xo10=759` | `stfdux` | `frs=rs, ra=ra, rb=rb` | L305 |
| 31 | `xo10=790` | `lhbrx` | `rd=rd, ra=ra, rb=rb` | L307 |
| 31 | `xo10=792` | `sraw` | `ra=ra, rs=rs, rb=rb, rc=rc` | L309 |
| 31 | `xo10=824` | `srawi` | `ra=ra, rs=rs, sh=sh, rc=rc` | L311 |
| 31 | `xo10=918` | `sthbrx` | `rs=rs, ra=ra, rb=rb` | L315 |
| 31 | `xo10=922` | `extsh` | `ra=ra, rs=rs, rc=rc` | L317 |
| 31 | `xo10=954` | `extsb` | `ra=ra, rs=rs, rc=rc` | L319 |
| 31 | `xo10=983` | `stfiwx` | `frs=rs, ra=ra, rb=rb` | L323 |
| 31 | `xo10=1014` | `dcbz` | `ra=ra, rb=rb` | L325 |
| 31 | `xo9=8` | `subfc` | `rd=rd, ra=ra, rb=rb, rc=rc` | L328 |
| 31 | `xo9=10` | `addc` | `rd=rd, ra=ra, rb=rb, rc=rc` | L330 |
| 31 | `xo9=40` | `subf` | `rd=rd, ra=ra, rb=rb, rc=rc` | L332 |
| 31 | `xo9=104` | `neg` | `rd=rd, ra=ra, rc=rc` | L334 |
| 31 | `xo9=136` | `subfe` | `rd=rd, ra=ra, rb=rb, rc=rc` | L336 |
| 31 | `xo9=138` | `adde` | `rd=rd, ra=ra, rb=rb, rc=rc` | L338 |
| 31 | `xo9=200` | `subfze` | `rd=rd, ra=ra, rc=rc` | L340 |
| 31 | `xo9=202` | `addze` | `rd=rd, ra=ra, rc=rc` | L342 |
| 31 | `xo9=232` | `subfme` | `rd=rd, ra=ra, rc=rc` | L344 |
| 31 | `xo9=234` | `addme` | `rd=rd, ra=ra, rc=rc` | L346 |
| 31 | `xo9=235` | `mullw` | `rd=rd, ra=ra, rb=rb, rc=rc` | L348 |
| 31 | `xo9=266` | `add` | `rd=rd, ra=ra, rb=rb, rc=rc` | L350 |
| 31 | `xo9=459` | `divwu` | `rd=rd, ra=ra, rb=rb, rc=rc` | L352 |
| 31 | `xo9=491` | `divw` | `rd=rd, ra=ra, rb=rb, rc=rc` | L354 |
| 32 | `-` | `lwz` | `rd=rd, ra=ra, d=simm` | L357 |
| 33 | `-` | `lwzu` | `rd=rd, ra=ra, d=simm` | L359 |
| 34 | `-` | `lbz` | `rd=rd, ra=ra, d=simm` | L361 |
| 35 | `-` | `lbzu` | `rd=rd, ra=ra, d=simm` | L363 |
| 36 | `-` | `stw` | `rs=rs, ra=ra, d=simm` | L365 |
| 37 | `-` | `stwu` | `rs=rs, ra=ra, d=simm` | L367 |
| 38 | `-` | `stb` | `rs=rs, ra=ra, d=simm` | L369 |
| 39 | `-` | `stbu` | `rs=rs, ra=ra, d=simm` | L371 |
| 40 | `-` | `lhz` | `rd=rd, ra=ra, d=simm` | L373 |
| 41 | `-` | `lhzu` | `rd=rd, ra=ra, d=simm` | L375 |
| 42 | `-` | `lha` | `rd=rd, ra=ra, d=simm` | L377 |
| 43 | `-` | `lhau` | `rd=rd, ra=ra, d=simm` | L379 |
| 44 | `-` | `sth` | `rs=rs, ra=ra, d=simm` | L381 |
| 45 | `-` | `sthu` | `rs=rs, ra=ra, d=simm` | L383 |
| 46 | `-` | `lmw` | `rd=rd, ra=ra, d=simm` | L385 |
| 47 | `-` | `stmw` | `rs=rs, ra=ra, d=simm` | L387 |
| 48 | `-` | `lfs` | `frd=rd, ra=ra, d=simm` | L389 |
| 49 | `-` | `lfsu` | `frd=rd, ra=ra, d=simm` | L391 |
| 50 | `-` | `lfd` | `frd=rd, ra=ra, d=simm` | L393 |
| 51 | `-` | `lfdu` | `frd=rd, ra=ra, d=simm` | L395 |
| 52 | `-` | `stfs` | `frs=rs, ra=ra, d=simm` | L397 |
| 53 | `-` | `stfsu` | `frs=rs, ra=ra, d=simm` | L399 |
| 54 | `-` | `stfd` | `frs=rs, ra=ra, d=simm` | L401 |
| 55 | `-` | `stfdu` | `frs=rs, ra=ra, d=simm` | L403 |
| 59 | `xo5=18` | `fdivs` | `frd=rd, fra=ra, frb=rb` | L408 |
| 59 | `xo5=20` | `fsubs` | `frd=rd, fra=ra, frb=rb` | L410 |
| 59 | `xo5=21` | `fadds` | `frd=rd, fra=ra, frb=rb` | L412 |
| 59 | `xo5=22` | `fsqrts` | `frd=rd, frb=rb` | L414 |
| 59 | `xo5=24` | `fres` | `frd=rd, frb=rb` | L416 |
| 59 | `xo5=25` | `fmuls` | `frd=rd, fra=ra, frc=frc` | L418 |
| 59 | `xo5=28` | `fmsubs` | `frd=rd, fra=ra, frc=frc, frb=rb` | L420 |
| 59 | `xo5=29` | `fmadds` | `frd=rd, fra=ra, frc=frc, frb=rb` | L422 |
| 59 | `xo5=30` | `fnmsubs` | `frd=rd, fra=ra, frc=frc, frb=rb` | L424 |
| 59 | `xo5=31` | `fnmadds` | `frd=rd, fra=ra, frc=frc, frb=rb` | L426 |
| 63 | `xo10=12` | `frsp` | `frd=rd, frb=rb` | L435 |
| 63 | `xo10=15` | `fctiwz` | `frd=rd, frb=rb` | L437 |
| 63 | `xo10=14` | `fctiw` | `frd=rd, frb=rb` | L439 |
| 63 | `xo10=38` | `mtfsb1` | `bt=rd, rc=rc` | L443 |
| 63 | `xo10=40` | `fneg` | `frd=rd, frb=rb` | L445 |
| 63 | `xo10=70` | `mtfsb0` | `bt=rd, rc=rc` | L449 |
| 63 | `xo10=72` | `fmr` | `frd=rd, frb=rb` | L451 |
| 63 | `xo10=136` | `fnabs` | `frd=rd, frb=rb` | L455 |
| 63 | `xo10=264` | `fabs` | `frd=rd, frb=rb` | L457 |
| 63 | `xo10=583` | `mffs` | `frd=rd, rc=rc` | L459 |
| 63 | `xo5=18` | `fdiv` | `frd=rd, fra=ra, frb=rb` | L463 |
| 63 | `xo5=20` | `fsub` | `frd=rd, fra=ra, frb=rb` | L465 |
| 63 | `xo5=21` | `fadd` | `frd=rd, fra=ra, frb=rb` | L467 |
| 63 | `xo5=22` | `fsqrt` | `frd=rd, frb=rb` | L469 |
| 63 | `xo5=23` | `fsel` | `frd=rd, fra=ra, frc=frc, frb=rb` | L471 |
| 63 | `xo5=26` | `frsqrte` | `frd=rd, frb=rb` | L473 |
| 63 | `xo5=25` | `fmul` | `frd=rd, fra=ra, frc=frc` | L475 |
| 63 | `xo5=28` | `fmsub` | `frd=rd, fra=ra, frc=frc, frb=rb` | L477 |
| 63 | `xo5=29` | `fmadd` | `frd=rd, fra=ra, frc=frc, frb=rb` | L479 |
| 63 | `xo5=30` | `fnmsub` | `frd=rd, fra=ra, frc=frc, frb=rb` | L481 |
| 63 | `xo5=31` | `fnmadd` | `frd=rd, fra=ra, frc=frc, frb=rb` | L483 |
