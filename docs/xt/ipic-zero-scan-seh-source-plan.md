# Separate IPIC guard and Windows close declaration candidate

The prepared candidate changes one declaration over the frozen IPIC parent. The original `qemu_close_socket_osfhandle` receives the same GCC Win64 `noinline`, `noclone` and `.text` attributes already captured in the repaired SEH source. The entire Windows file restores to the NAND-safe original when that declaration addition is removed. The close body, exception handler, wrapper, handle protection, exception macros and all following source remain unchanged.

The machine file remains byte identical to `qemu-11.1.1-ipic-zero-scan`. IPIC is disabled unless `XT_IPIC_ZERO_SCAN` is exactly `1`. Its frozen guard only bypasses the sixteen-entry priority search when both existing masked words are zero. Original NFC-before-DMA ordering, other source scans, repeated IRQ writes, reset and timer bodies remain intact. No SINGLE inline source or helper is included.

The parent now has the actual ten-repeat stopped native reset/IRQ proof, SHA `4971aef54eaa446c7b67a88c96f8d8000c219a04d4fa9c14ecb2c9c995d0ecec`. Every repeat completed all 44 operations, checked the 293 source-declared reset cells, and ended with an unforced owned exit 0, complete QMP EOF, exact original QTest close record and reader/writer joins. This proves the reported stopped CPU input/pending delivery and reset behavior of the parent. It does not prove guest handler execution, successor correctness or speed.

The preparation and verifier only emit previews and receipts by default. The verifier exposes `expected()`, `PARENT`, `TARGET` and `verify_target()` for the root copy helper. The helper retains the original complete regular-file copy algorithm; its only source changes are verifier path and SHA. The agent has not copied or applied a source tree, edited shared selectors, compiled, or started a native process.

The staged selector preserves the existing live-input and owned-cleanup selectors and the original `speed` and `none` defaults. It adds a separate `ipic-zero-scan-seh` feature for `none`, `generate` and `use`, with `build-windows-ipic-zero-scan-seh-v1`, `pgo-ipic-zero-scan-seh-v1`, and separate runtime packages. Each build explicitly verifies applied source first.

The training adapter inherits the original complete profile inventory function. The runtime and compiler functions differ by exactly one new feature or source-tree literal, with complete original inverses checked. It uses the unchanged original terminal/NAND case support and the separately validated owned helper v2. Its five cases are reference, off, on, on and off; inherited XT options are removed by the original support. Actual training requires the completed generate log and SHA, complete linked runtime, source and compiler bindings, an empty dedicated profile directory, unredirected GCOV, original five literal/parsed terminal groups, complete private NAND equality, and an owned unforced joined exit 3 for every case. No old profile directory is read or copied. The adapter seals complete generate metadata and fresh profiles before a `use` build.

Root first runs the copy helper with `--copy`, the source verifier with `--apply-to-existing`, and the selector preparation with `--apply`, each with a fresh evidence folder. Those explicit actions remain root-owned. Root then compiles the separate phases and captures the actual linked PE close scope, handler target and unsuppressed warnings. Matching original state, socket/reset/IRQ, ROM and JIT controls must pass for this exact successor before timing is accepted. Existing parent and repaired-SINGLE evidence does not accept this combination. Device functionality, physical parity and multi-device real-time capacity remain separate measured requirements.

The bounded source review passed 15 Windows inverse controls, 42 target acceptance/rejection controls, both complete selector inverses, and the three complete training-function inverses. All controls were in memory and no process was launched. These are source/harness checks, not measurements or native parity evidence.

Root has now copied the complete selected parent source, applied the separate
declaration, and compiled the generate package. The completed 1,290-step log is
`profiles/ipic-zero-scan-seh-build-generate-fourth-20261003.log`, SHA256
`1026212d6a1e2bf7cd1575c6d70761b13a0032ec03db52eb3c4fd886c1f358f2`.
The linked generate executable has SHA256
`0d6100e75db42a899063f81c6a956c0db1bcdd521150c9d406e5e5d511e25a75`;
its complete runtime manifest is
`322bfbb07d17427700476324d85a7c1358d4aa56318723ea9d778635f9703e4c`.

The first two build attempts failed when the bundled shell tried to create
already-existing parent directories. Their logs remain preserved. A complete
inverse receipt records the shared build-script guard that creates a build or
profile directory only if it does not exist. The third attempt failed before
compilation when Python tried to download missing dependencies. The fourth
used the existing local Python build packages through explicit `PYTHONPATH`
and `PIP_NO_INDEX=1`. Their complete post-build inventory is recorded in
`profiles/ipic-zero-scan-seh-offline-build-dependencies-root-first/result.json`
(SHA256 `6cb7e4a29ab2b9a442222659109b0fce1b9b974cb8001a7bee51357aba0f6e21`).
No pre-build inventory is claimed for that dependency selection.

Both actual Meson sanity profiles were preserved separately before training;
the source-specific training directory then started empty. Five fresh native
training cases passed all original terminal and complete private-NAND checks,
each with the expected unforced owned exit. Training result SHA256 is
`00e1a8e4916c7245b90f40219c16a6d4a9baae234fd54f875beba2468a25e29e`,
and its complete 709-profile pre-use seal is
`1a0af975f01ce6a0886b85a6c02d56e59d3fc03a078ec0c4e50b262c6ff102fe`.
These are generate-executable controls. The separately linked use executable,
its native successor controls, live plant operation and measured speed remain
pending; the fresh training result accepts none of them.

The separate use build has now completed 967 build steps. Its retained log is
`profiles/ipic-zero-scan-seh-build-use-first-20261003.log`, SHA256
`99e3f870a8b7d51545bbfd1f0dcbc2d979fe67c6a066c160fb64b4521c16b3c9`.
The use executable is
`52f32413cdeb6a44d34a159ac3fc0bc565dded9024b507352be2fa0067234ca0`,
with runtime manifest
`f154aa13c481078dc804a5b52c64180d4b3886c2f3bd0be0ec04f1cf32b8f54d`.
Unused-stub profile warnings and the inherited translator store-size warning
remain in the log. Source inspection does not establish that every compiled
store is safe, and no diagnostic has been suppressed.

The first PE admission attempt used a nearby COFF label to identify an import
thunk and was rejected. The actual thunk instead resolves through IAT slot
5167192 to the terminated `KERNEL32.dll` import `__C_specific_handler`; the
read-only import proof is
`profiles/ipic-zero-scan-seh-use-dispatcher-import-root-first/result.json`,
SHA256 `81f706ed5c3e8af5c763e859ee0026bbe545d89b622a3882020e53b6308d4059`.
This proves the linked scope/import relationship, not execution of an exception.

The second descriptor retained four tuple-valued PE intervals that became JSON
arrays when saved, so its exact revalidation failed before native execution.
The third producer emits those intervals as explicit arrays without changing
their integers or other metadata. Its complete actual descriptor is
`profiles/ipic-zero-scan-seh-use-actual-runtime-bindings-root-third/runtime-bindings.json`,
SHA256 `02ea99eda748e76350deb2190a1625694c4be699ecc033a4f95bc860555cc5b7`.
Actual descriptor roundtrip passed. All ten original firmware state cases
passed against that descriptor. Their five groups matched all literal and
parsed terminal records and complete initial/final private NAND, with owned
unforced process cleanup. The actual result is
`profiles/ipic-zero-scan-seh-use-state-native-root-first/result.json`, SHA256
`d49b7f36d05393f8d58afcc8a097ffd620f1fad2d497dabe0839eae8e4d9daee`.
All ten stopped reset/IRQ repeats also passed: 44 operations, 293 declared reset
cells and the original IRQ trace checks per repeat, with joined unforced exits.
Result SHA256 is
`1a2fcaeaf088d6bf22d5f3161d13217177f4261599211167bb545ddcdab522d0` at
`profiles/ipic-zero-scan-seh-use-reset-irq-native-root-first/result.json`.
This checks stopped pending/input/reset behavior; guest IRQ-handler execution
is not established by that gate.

The three native ROM cases passed all original 700416-operand arithmetic and
architectural checks, including complete input, output and register snapshots.
Result SHA256 is
`22be73e65d28d4773dff8a5787179abac1483c91989ccbe7ca1de8c20e1eb70d` at
`profiles/ipic-zero-scan-seh-use-ROM-native-root-first/result.json`.
JIT review and balanced timing checks remain pending; no speed gain or fleet
capacity is accepted here.

The subsequent read-only review of the actual generated blocks passed, retaining
all original floating-point helpers. Its result is
`profiles/ipic-zero-scan-seh-use-JIT-readonly-root-first/result.json`, SHA256
`f42d2c177398e0a4a4e288331fc8fa1d4efcc954c012d4983f2c84904a1c623e`.
Six balanced, pinned single-device timing observations completed at
`profiles/ipic-zero-scan-seh-capacity-single-native-root-first/result.json`, SHA256
`c2ea1250b47fca3a747f1cf6471d0ac0775f16583746dac52530011ec9a61754`.
The enabled candidate used less CPU in both pairs, but the disabled candidate
also drifted substantially; no stable gain is accepted. Every panel ended with
a Windows connection reset rather than EOF, so transport lifetime acceptance
failed despite joined unforced process exits. The detailed observations and
limits are recorded in `Xt-IPIC-SEH-Performance-Observations.md`.
