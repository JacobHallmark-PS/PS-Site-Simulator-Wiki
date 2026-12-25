# Separate ADC transport gate

`scripts/emulator/xt/verification/verify-xt-p2-ac-cleanup-write-native.py` is a research-only adapter for the two root-built ADC plus stopped-panel WRITE-shutdown compositions. It defaults to emitting a plan. It does not build or copy QEMU and launches a guest only with explicit `--run`.

The first finite ADC attempt remains failed at `profiles/p2-ac-state-combined-three-native-root-first/result.json` (SHA256 `f84b80daaec8ef7b3e80903192460ab73840d9852efd08e01954c3284ca4861d`). That attempt observed three original Toolkit measurements and complete source data, but its panel ended with WinError 10054. The recorded 99,999–100,001 ns intervals and starts one nanosecond late also retain their independent strict cadence failure. Neither is reclassified by this adapter.

The new adapter preserves all 17 verification function/class bodies from the frozen original ADC runner byte-for-byte at the source-span level. These include the actual pipe/panel/Toolkit readers, complete 149-frame consumer and carried-state checks, original callback-to-Toolkit correlation, five literal and parsed terminal groups, complete NAND comparison, and accepted prerequisite artifact verification. The stage-zero metadata function changes only its gate-format identity. The original runner and parsers remain unchanged.

Only the source/runtime/CLI binding changes. Every case receives exact `XT_PANEL_CLEANUP_DISCONNECT=1`. No ADC, clock, source, firmware, setting or panel frame changes are introduced. A finite connected panel must produce one successful raw `XT_PANEL_CLEANUP_WRITE_SHUTDOWN` record followed by one `XT_PANEL_CLEANUP_DISCONNECT` record. These callback records supplement the existing literal peer EOF, complete-frame and joined-reader requirements; they do not replace them. A headless no-feed control must not fabricate either record.

Both actual root builds are pinned, including their full source receipts. The root creates a fresh descriptor with `--record-runtime-bindings` after reviewing the builds. Recording reads bounded existing files and launches no guest. The descriptor includes each actual build log, manifest, executable, full source receipt and all 19 packaged files, including launchers and the boot manifest. Runtime checks compare the whole descriptor and reverify actual files before and after every case. The original no-feed reference package stays fixed. An explicit descriptor path and its SHA256 are required for a native run.

Root operation order, with fresh output folders:

```text
verify-xt-p2-ac-cleanup-write-native.py --output <new-binding-folder> --record-runtime-bindings
verify-xt-p2-ac-cleanup-write-native.py --output <new-stage0-folder> --stage 0 --runtime-bindings <record> --runtime-bindings-sha256 <printed-SHA> --run
verify-xt-p2-ac-cleanup-write-native.py --output <new-finite-folder> --stage 1 --fixture combined-three --stage0-result <stage0-result.json> --runtime-bindings <record> --runtime-bindings-sha256 <printed-SHA> --run
```

Stage zero requires six complete original 60-second/exit-3 controls: reference, new MemTx parent, and new state observer off, each twice. Stage one requires the same accepted six-case result and complete raw/NAND artifacts. Each selected finite fixture has parent, state-off and state-on controls twice, using identical raw data and the same three read-only Toolkit requests. `--fixture all` selects all four fixture groups. The finite source ends at the existing 27-second boundary. The original exact 100-microsecond cadence condition remains required for an overall pass; transport success alone cannot satisfy it.

Source-only validation is recorded at `profiles/p2-ac-cleanup-write-native-host-fixture-agent-second/result.json`: nine positive checks and 44 rejected mutations. The checks include actual read-only hashes for both built packages, strict source-span preservation, old runtime/receipt/phase rejection, whole prerequisite metadata, cleanup schemas and truncated panel data. The final emit-only 30-case plan is `profiles/p2-ac-cleanup-write-native-plan-agent-fifth/plan.json`. First drafts, controlled fixtures and source refinements remain in separate earlier folders.

No native guest was run for these records. They do not establish live EOF, numerical RMS replay, physical converter fitment/calibration, site plant functionality or performance capacity. Root owns native execution and those subsequent acceptance decisions.

## Actual root execution, 3 October 2026

`profiles/p2-ac-cleanup-write-no-feed-native-root-first/result.json` passed all six original no-feed controls, with all five literal/parsed terminal groups, complete NAND equality and joined unforced exits. The connected combined-three run is retained separately in `profiles/p2-ac-cleanup-write-combined-three-native-root-first/result.json`; its overall gate remains failed.

The two MemTx-parent and two observer-off finite controls passed their individual transport and numerical checks. The first enabled observer then failed its unchanged full RMS return-to-next-entry continuity check. This time its panel received actual EOF, had no partial frame or reader error, and joined; native stdout/stderr also reached EOF and the guest joined unforced. The WRITE-shutdown records supplement that actual transport evidence.

The read-only audit in `profiles/p2-ac-state-continuity-failure-audit-root-third/result.json` replayed all 1,260 complete recorded integer filter calls: every original pair and carried word matched. It also retained 96 literal full RMS continuity differences. Seventy-three clear word offset16 from one to zero; the remaining differences include offsets8 and56. Original caller code contains additional stores, but actual selected-lane external-write witnesses remain required. The failed verifier has not been relaxed.

The finite captures do not establish native count149 coverage. The strict cadence check also still fails: 341 recorded starts are one nanosecond late. Actual EOF and matching filter arithmetic do not repair that timing failure or establish calibrated physical sensing, live plant ownership or capacity.
