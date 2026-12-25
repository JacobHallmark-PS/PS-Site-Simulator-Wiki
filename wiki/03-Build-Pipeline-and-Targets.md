# 03 · Build Pipeline & Compiled Targets (`build_hle_poc.py`)

Source file: `scripts/emulator/xt/hle/build_hle_poc.py` (238 lines).

Automates lifting an `.scp` firmware package (plain or `.zip`) into a native x86-64 DLL, populating the virtual filesystem from the package's own `command.txt`, compiling `xt_hle_host.exe` (linking `native/qemu/xt-psc.c`, `-lws2_32`, `-lm`), and writing `build-report.json`.

## 1. Function Inventory (4 Functions)

| Signature | Lines | Purpose |
| :--- | :--- | :--- |
| `_sha256(path)` | L52–L57 | - |
| `_populate_virtual_fs(scp_path, fs_root)` | L60–L85 | Extract SCP payload files into fs_root according to command.txt. |
| `_compile_unit(args)` | L88–L100 | - |
| `build(scp_path, out_root, module, dll_name, parts, workers, force, skip_host)` | L103–L215 | - |

## 2. Configured Targets (`TARGETS` dict, L18–L49)

| Target Key | Module ELF | Output Directory | DLL Name |
| :--- | :--- | :--- | :--- |
| `p2` | `EG3500XTP2.out` (v2.15-0/53419) | `artifacts/xt-research/hle-poc` | `xt_p2_app.dll` |
| `p1` | `EG3500XTP1.out` (v2.12-1/51278) | `artifacts/xt-research/hle-poc/p1` | `xt_p1_app.dll` |
| `ls6` | `LS612XTP1.out` (v2.11-0/51650) | `artifacts/xt-research/hle-poc/ls6` | `xt_ls6_app.dll` |
| `gc` | `GC3400XTP1.out` (v2.14-0/54100) | `artifacts/xt-research/hle-poc/gc` | `xt_gc_app.dll` |
| `ls6-ord` | `LS612XTP1.out` (v2.10-1/50322) | `artifacts/xt-research/hle-poc/ls6-ord` | `xt_ls6_ord_app.dll` |

## 3. Exact Build Metrics (From `build-report.json`)

| Target | Module | Functions | Instructions | Externals | VFS Files | Lift (s) | Compile (s) | Link (s) | Total (s) | DLL Size |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `p2` | `EG3500XTP2.out` | 3,178 | 703,483 | 254 | 87 | 2.331 | 97.955 | 0.299 | 102.331 | 27.79 MB |
| `p1` | `EG3500XTP1.out` | 3,087 | 674,085 | 254 | 86 | 2.315 | 74.499 | 0.304 | 77.452 | 25.10 MB |
| `ls6` | `LS612XTP1.out` | 2,398 | 367,704 | 252 | 18 | 1.238 | 31.300 | 0.212 | 32.901 | 13.12 MB |
| `gc` | `GC3400XTP1.out` | 2,710 | 379,519 | 254 | 2 | 1.363 | 44.359 | 0.229 | 46.059 | 11.96 MB |
| `ls6-ord` | `LS612XTP1.out` | 2,375 | 359,252 | 252 | 18 | 1.328 | 57.574 | 0.238 | 59.289 | 12.89 MB |

## 4. Virtual FS Population (`_populate_virtual_fs`)

Parses every `C <src> <dst>` copy directive inside the `.scp`'s `command.txt`, rejects `..` traversal or drive colons (`:`), writes payload bytes under `fs_root`, and ensures empty runtime directories exist:
- `RAM`
- `OS/System`
- `HD1FX/Woodward/Applications`
- `HD1FX/Woodward/Logs`
- `HD1FX/Backup`

## 5. Compiler Flags & SHA-256 Caching

- Toolchain: `artifacts/xt-research/toolchains/msys64/ucrt64/bin/gcc.exe`
- Per-unit flags: `opt` (`-O2` for `part_*.c` & `dispatch.c`, `-O1` for `mega_*.c`), `-fno-strict-aliasing`, `-Wall`, `-Wno-unused-label`, `-Wno-unused-function`, `-Wno-unused-variable`
- Parallel compilation: `ThreadPoolExecutor(max_workers=8)`
- DLL link: `gcc -shared -o <dll_path> <obj_paths...> -lm`
- Host link: `gcc -O2 -Wall -Wextra -Wno-unused-parameter -I <gen_dir> -I native/qemu xt_hle_host.c native/qemu/xt-psc.c -o xt_hle_host.exe -lws2_32 -lm`
- **Cache hit rule:** Skips lift + compile if `build-report.json` and the DLL exist and both `module_elf_sha256` and `lifter_sha256` match. Use `--force` to rebuild unconditionally.

## 6. CLI Arguments

`--target {gc,ls6,ls6-ord,p1,p2}`, `--scp <path>`, `--out <dir>`, `--module <name>`, `--dll-name <name>`, `--parts <int>` (default 16), `--workers <int>` (default 8), `--force`, `--skip-host`.
