# Controller parity stopping checkpoint

User requested a stopping point after the standalone free-alarm lifecycle work. Version remains 0.57; changes are saved locally and uncommitted. This is not an internal release or a claim of full parity.

## Verified state

- Current weighted ledgers: Woodward 70.50/100; Beckwith 77.25/100. Remaining ledger gaps are 29.50 and 22.75 points respectively. These are evidence-weighted capability scores, not estimates of remaining engineering time. There is no justified combined percentage for site parity, standalone integration and original-firmware execution.
- All 60 supplied menu photographs have a review record and simulator rendering. Many captions, row orders, navigation paths, softkey locations and diagrams were corrected. Dynamic behavior, some firmware-dependent visibility and pixel fidelity remain incomplete.
- Matching P2 SID/settings support includes preserved WSET round trips, validated scalar/UTF-8/manager/structure edits, access checks and save-to-new-copy behavior.
- The standalone loopback host supports native Toolkit-client identity, simulator authentication, supported read/write/save, reconnect and saved-copy restart. Desktop Toolkit reached Connected in an earlier check; its authenticated write/save workflow remains unverified.
- Optional manager execution uses the shared model with independent clocks, typed timed inputs, documented diagnostic readbacks, relay/transistor manager aliases and free-alarm pickup/latching/self-reset/scenario acknowledgement. This executes modeled behavior, not original firmware.
- Latest standalone manager suite: 191 checks. Native-client working-copy suite: 64 checks. Vendor writer suite: 241 checks. Definition/settings suite: 3,865 checks. Running-host persistence, input-loss and alarm-lifecycle tests passed at their recorded checkpoints.
- Latest full build passed Publix/EGCP-2 verification, all 24 regression suites and UI/clock checks. Log: artifacts/0.57/xt-free-alarm-full-build.log. Jacob's internal-release retest is still separate.

## Remaining work

1. Physical comparison: capture read/write/save/restart and dynamic input/output traces using the matching controller and Toolkit. Software tests do not substitute for this evidence.
2. Site completeness: finish the remaining ledger capabilities and abnormal/recovery cases against each site's CD set and later amendments. Photo gaps include native manager editing, PID trim/source behavior, clock/apply/reboot actions, sequencing/alignment/System Update and remaining visibility/graphics differences.
3. Standalone completeness: integrate a complete controller runtime and usable controls; implement flexible-limit alarm execution, engine/breaker alarm actions, remaining measurements/actions/communications, and live settings application. Manager mode currently invalidates runtime results after settings changes and requires save/restart. Scenario acknowledgement is not a verified Toolkit acknowledgement command.
4. Original firmware: the inspected P2 SCP provides relocatable PowerPC application modules, not an established bootable OS/BSP image. Package parsing, relocation analysis and bounded instruction probes do not establish a booting controller. OS services, board/peripheral behavior and full execution remain unresolved. The user knows of no OS/BSP/full-flash package.

## Resume conditions

Toolkit is currently blocked by a SIM-WORKING-COPY Security Login dialog reporting a lost connection to the stopped local host. A user action is needed to dismiss that authentication dialog and reconnect to the physical controller. The computer-use skill prohibits automating authentication dialogs. No action is required while work is stopped.

No standalone host or manager-test process was found at the stopping check. No firmware was flashed and no original site settings file was overwritten by the standalone tests. Do not increase parity scores merely because the software tests pass.

Detailed records: Controller-Parity-Program.md, XT-Settings-Workflow.md and Easygen-Photo-Review-2026-09-16.md in this folder.
