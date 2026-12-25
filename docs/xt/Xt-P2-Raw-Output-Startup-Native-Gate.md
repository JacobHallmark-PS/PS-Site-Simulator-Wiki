# P2 stopped-startup raw-output native gate

`scripts/emulator/xt/verification/verify-xt-p2-raw-outputs-startup-native.py` is a separate, default emit-only wrapper for the startup-barrier source. It preserves the earlier diagnostic wrapper and candidate. Its source lineage is `qemu-11.1.1-p2-raw-outputs-startup-probe/p2-raw-outputs-startup-provenance.json`, SHA-256 `ce6d9e8a70f76ac04eb971c71d145863fc899682263fb53ae377a881c4711212`. The unchanged schema remains `afcf9d50ab971f5030e6313684529aa51ea06fb1a04a61d5cc8d227b5f092eac`.

This wrapper launches no process unless root supplies `--run`. Emission records a twelve-run plan; it does not establish native startup, performance, controller functionality or physical plant ownership.

## Startup acceptance

Every run uses original `-S`, one retained panel socket, an active bounded reader and one host-owned QMP socket. The host first queries original QMP state and requires `status=prelaunch` with Boolean `running=false`. A compatible request uses the exact four bytes `4f010001`.

Only the enabled candidate with a compatible request waits for two complete actual XTOP packets. The witness requires initial sequence 1/kind 1/full mask 31 and service sequence 2/kind 4/mask 0. Both have guest time 0, first connection epoch 1, equal raw selected latch state, zero change/failure counters and healthy flags. The reader records the actual complete-packet receive times and rejects packets preceding the request, partial packets, unavailable flags, unexpected kinds, extra stopped output records and legacy guest-time progress.

The native initial device epoch is **2**, rather than the controlled fixture's initial test input 1. The helper initializes it to 1 during machine construction, then registers `xt_reset`. Original `system/vl.c` calls `qdev_machine_creation_done`; `hw/core/machine.c:1779` performs `qemu_system_reset(SHUTDOWN_CAUSE_NONE)`. Original `system/runstate.c` dispatches device reset, and `hw/core/reset.c` invokes the registered legacy callback. `xt_reset` calls `xt_outputs_reset`, incrementing the device epoch before the first active session. The wrapper binds the full original reset sources: machine.c `189c891714f0928cdd6648f7d2799b529029345a4c47fcf1fc92adb01a9d6e27`, reset.c `09acf2f5a3e6c7a820e5aa6fdc77acd37f84dbe9cdacabbdae3d43bd577ce04c`, plus the already-bound machine/helper/runstate/vl sources.

After receipt, the host again queries QMP and requires the same stopped prelaunch state. It revalidates the prefix and the active reader under its reader lock, records the accepted witness, and only then sends `cont`. The final complete wire must contain the exact raw and decoded startup prefix that was received while stopped.

There is one absolute 30-second host startup deadline from successful process creation across both socket connects, active reader readiness, QMP greeting/commands, the prefix wait, stopped recheck and `cont` reply. QMP's partial-line and event loops use that same deadline and process-live checks; trickled data cannot restart it. The native `write_all` still has no internal deadline and may block. Any failure before the resume request rejects the run and terminates it without sending `cont`. If `cont`'s send or reply fails, the actual request bytes and chronology are retained; the wrapper does not claim the guest remained stopped. Raw failures are retained.

The firmware-history claim depends on original `-S` behavior, both stopped queries and this host being the sole resume owner. Receipt on the retained socket proves the packets were received; no arbitrary ordering between independent channels is inferred. The claim covers firmware instructions after fresh native initialization, not construction/reset events or physical relay activation. Reporting stays raw and has no plant authority.

## Preservation and input gates

The matrix repeats six cases twice: original reference without/with capability; candidate disabled without/with capability; candidate enabled without/with capability. Disabled and unrequested controls require no XTOP packets. They receive the same stopped recheck before resume but do not invent an acknowledgement.

All twelve runs must reach the original complete 60,000 ms diagnostic boundary and native exit 3. Every run retains and validates all five terminal groups, their complete parsed values and literal raw bytes including line endings, final NAND size/hash, complete original legacy panel bytes, final output records and native output metadata. The two enabled requested output streams must be byte-identical. Ordered frames are parsed only at actual boundaries; payloads are never scanned for apparent magic bytes.

The reader must join after actual native socket EOF with no partial bytes, forced close or error. Connection reset remains an error and is never converted to EOF. The earlier diagnostic reference-no-cap run already reached exit 3 but failed this strict drain requirement with WinError 10054; that failure remains preserved under `profiles/p2-raw-outputs-native-first/reference-no-cap-0`. This new wrapper retains the same gate and does not repair or waive native shutdown behavior.

Full runtime manifests, canonical captured ROM/NAND/metadata and the immutable known initial seed are bound before and after each run. Each run gets a fresh private seed copy, reverified before use. Generated startup sources, complete predecessor/dependency identities, reset sources and retained environment/options are also verified before and after. Runtime and source identities are independent; root's actual build record establishes compilation, and the wrapper does not reconstruct executable provenance from a manifest.

## Controlled verification

`tests/test_xt_raw_outputs_startup_native_wrapper.py` has twelve bounded Python tests. They cover actual prefix structure and chronology, frame fragmentation, stopped status, owner/read failure before resume, partial-prefix timeout, a bounded third-record failure, final-wire witness binding and absolute QMP deadlines for trickled partial lines/events. These tests use bytes and fake process/socket objects; they launch no compiler, process, socket or guest. They do not establish the native initial reset or startup barrier.

The unchanged diagnostic wrapper remains SHA-256 `4ae60dd2eafe2caf989fc5bd68117f93f3c34348bae11a0ba759e2336a2582cd`. No native source/helper, shipping decoder, controller settings, instructor clock, physical polarity or engineering conversion is changed by this wrapper.
